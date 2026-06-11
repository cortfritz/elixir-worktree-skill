---
name: worktree
description: Create or destroy an isolated dev worktree for an Elixir/Phoenix project — its own git worktree, branch, port block, and dev/test Postgres databases — so parallel Claude Code sessions can each run the app. Use when the user says "/worktree", "new worktree", "spin up a worktree for X", "tear down / merge back the worktree". Modes — create <name>: provision everything and print session-restart instructions; destroy <name>: merge the branch back to main (port/DB overrides are gitignored so they never merge), drop the DBs, remove the worktree.
---

# Elixir Worktree Lifecycle

Provision or tear down a fully isolated parallel dev environment for an
Elixir/Phoenix app. The trick: per-worktree port + database overrides live in
**gitignored** `config/{env}.local.exs` files imported *after* the tracked
config — so they can never leak into a merge, and "merge back minus the port
change" is automatic.

Arguments: `$ARGUMENTS` = `create <name>` or `destroy <name>`.
Derive: `SLUG` = name kebab-cased; `DBSLUG` = SLUG with `-` → `_`;
`APP` = the otp app name from `mix.exs`; worktree path `../<APP>-<SLUG>`;
branch `<SLUG>`. Main checkout = the repo's primary working directory.

## Mode: create

### 0. Discover the project shape (read, don't assume)

- `APP` and the Repo module from `mix.exs` / `config/dev.exs`.
- Dev DB name and Endpoint HTTP port from `config/dev.exs`
  (call the port `MAINPORT`, commonly 4000).
- Whether `config/config.exs` already imports `{env}.local.exs` files.

### 1. Ensure the local-override hook exists (one-time, tracked)

If `config/config.exs` does NOT already conditionally import local config,
append this at the very bottom (it must come after
`import_config "#{config_env()}.exs"`):

```elixir
if File.exists?("config/#{config_env()}.local.exs") do
  import_config "#{config_env()}.local.exs"
end
```

…and add `config/*.local.exs` to `.gitignore`. Commit this on main before
creating the worktree so every worktree shares the hook. Skip if present.

### 2. Pick a free port block

Each worktree gets `BASE = MAINPORT + 100*n` for n = 1, 2, 3… Pick the first
block that no sibling worktree claims and nothing is listening on:

```bash
used=$(find .. -maxdepth 3 -path '*/config/dev.local.exs' -exec grep -h "port:" {} + 2>/dev/null)
for n in 1 2 3 4; do
  base=$((MAINPORT + n*100))
  if ! echo "$used" | grep -q "port: ${base}" && ! lsof -i ":${base}" -sTCP:LISTEN >/dev/null 2>&1; then
    echo "BASE=${base}"; break
  fi
done
```

(Use `find`, not a `../<APP>-*/` glob — zsh aborts on unmatched globs when no
sibling worktree exists yet.)

### 3. Create the worktree + branch

```bash
git worktree add ../<APP>-<SLUG> -b <SLUG>
```

### 4. Seed local config (gitignored — may carry secrets AND the overrides)

If the main checkout has a `config/dev.local.exs` (commonly holds local
secrets), copy it into the worktree first — gitignored files don't come along
with `git worktree add`. Then append the overrides:

```bash
[ -f config/dev.local.exs ] && cp config/dev.local.exs ../<APP>-<SLUG>/config/dev.local.exs
cat >> ../<APP>-<SLUG>/config/dev.local.exs <<EOF

# --- worktree '<SLUG>' overrides (gitignored; never merged back) ---
config :<APP>, <APP_WEB>.Endpoint, http: [port: BASE]
config :<APP>, <REPO_MODULE>, database: "<APP>_dev_<DBSLUG>"
EOF
```

(Substitute real values. Keyword configs deep-merge, so `http: [port: ...]`
keeps the `ip:` from `dev.exs`.)

Now scan `config/dev.exs` AND the copied `dev.local.exs` for every OTHER
port-bearing or self-referential config and override each in the same block,
shifted by the same offset: an `https:` listener (BASE+1), mTLS/cert-auth
listeners, extra TCP/MQTT/metrics listeners, and any URL strings that embed
MAINPORT (e.g. a self-calling `api_url`). Any listener you miss makes the
worktree app fail at boot with `:eaddrinuse` whenever the main dev server is
running — and the failure surfaces confusingly, e.g. as a seeds error.

### 5. Copy gitignored-but-required runtime assets

`git worktree add` only materializes *tracked* files. Anything gitignored that
the app needs at boot must be copied from the main checkout — the classic one
is the `mix phx.gen.cert` self-signed TLS cert (`priv/cert/*`), which makes
app startup (and therefore seeds) fail with a confusing Cowboy `:keyfile`
error. Grep the dev config for `priv/` file paths, check each exists in the
worktree, and copy what's missing:

```bash
mkdir -p ../<APP>-<SLUG>/priv/cert
cp priv/cert/* ../<APP>-<SLUG>/priv/cert/ 2>/dev/null || true
```

(Copy file contents into existing dirs — `cp -R priv/cert ...` silently nests
a `cert/cert/` subdir when the target dir already exists.)

### 6. Give tests their own DB (avoids shared sandbox collisions)

```bash
cat > ../<APP>-<SLUG>/config/test.local.exs <<EOF
import Config
config :<APP>, <REPO_MODULE>, database: "<APP>_test_<DBSLUG>"
EOF
```

### 7. Build and create the databases

Run inside the worktree:

```bash
cd ../<APP>-<SLUG>
mix setup                      # or: mix deps.get && mix ecto.setup && mix assets.setup
MIX_ENV=test mix ecto.create   # test DB (name comes from test.local.exs)
```

Check each command's exit status directly — do NOT pipe through `tail`/`grep`
(the pipe masks a failing exit code and a seeds failure will read as success).

### 8. Print handoff instructions (final output to user)

```
Worktree ready: ../<APP>-<SLUG>  (branch <SLUG>)
  HTTP  : http://localhost:BASE
  Dev DB: <APP>_dev_<DBSLUG>   Test DB: <APP>_test_<DBSLUG>

Claude Code sessions are bound to their start folder, so:
  1. Quit this session (Ctrl+C twice or /exit)
  2. cd ../<APP>-<SLUG>
  3. claude
  4. mix phx.server  → http://localhost:BASE

When done: from a session in the MAIN checkout, run /worktree destroy <SLUG>
```

## Mode: destroy

Must run from the **main checkout**, never from inside the worktree being
destroyed (a session there would be deleting its own cwd). If the current
directory IS the target worktree, stop and tell the user to quit and restart
in the main checkout first.

### 1. Safety checks — stop and ask the user if any fail

```bash
git -C ../<APP>-<SLUG> status --porcelain        # must be empty (uncommitted work)
git diff main...<SLUG> --name-only | grep 'config/.*\.local\.exs'  # must be empty
```

If the second check hits, a secrets/port override file was committed on the
branch — surface it and resolve with the user before merging.

### 2. Drop the databases (while the worktree's config still exists)

```bash
(cd ../<APP>-<SLUG> && mix ecto.drop && MIX_ENV=test mix ecto.drop)
```

Fallback if mix is broken there: `dropdb --if-exists <APP>_dev_<DBSLUG>` (and
the `<APP>_test_<DBSLUG>` twin) using the credentials from `config/dev.exs`.

### 3. Merge back to main

```bash
git merge <SLUG>
```

The port/DB changes live only in gitignored `*.local.exs` files, so they are
excluded automatically — nothing to revert. Do not push or deploy unless the
user asks.

### 4. Remove worktree and branch

```bash
git worktree remove ../<APP>-<SLUG>   # refuses if dirty — do not --force without asking
git branch -d <SLUG>
```

Confirm to the user: merged, DBs dropped, worktree and branch removed.
