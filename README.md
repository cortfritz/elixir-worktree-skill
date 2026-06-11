# elixir-worktree-skill

A [Claude Code skill](https://code.claude.com/docs/en/skills) that gives each
git worktree of an Elixir/Phoenix project its **own port block and its own
Postgres dev + test databases**, so you can run several Claude Code sessions —
and several `mix phx.server` instances — on the same project in parallel, then
merge each branch back to `main` cleanly.

```
/worktree create checkout-flow     # provision worktree + ports + DBs, print handoff
/worktree destroy checkout-flow    # merge back to main, drop DBs, remove worktree
```

## Why

Claude Code sessions are bound to the folder they start in. The natural unit of
parallel agent work on one repo is therefore a git worktree — but for a Phoenix
app a bare worktree isn't enough: two checkouts fight over port 4000 and
clobber each other's `app_dev` / `app_test` databases (the test collision shows
up as baffling `DBConnection.OwnershipError` sandbox failures).

Tools like **Tidewave Spaces** are being built to solve exactly this — isolated
parallel environments for agent-driven Phoenix development. This skill is a
deliberately low-tech stand-in for that (probably temporary) gap: plain git
worktrees, plain config files, plain `createdb`/`dropdb` via Ecto. Nothing to
install in your app, nothing running besides what you already run.

## How it works

One mechanism carries all the isolation: a conditional import at the bottom of
`config/config.exs`

```elixir
if File.exists?("config/#{config_env()}.local.exs") do
  import_config "#{config_env()}.local.exs"
end
```

with `config/*.local.exs` gitignored. Each worktree gets a `dev.local.exs` /
`test.local.exs` overriding its Endpoint port(s) and Repo database names.
Because those files are untracked, **the "merge back without the port change"
problem solves itself** — the port change was never in git.

`create <name>` does:

1. Adds the import hook + gitignore entry if your project lacks it (one-time,
   committed to main).
2. Picks a free port block (`main port + 100·n`), checking sibling worktrees
   and live listeners.
3. `git worktree add ../<app>-<name> -b <name>`.
4. Writes the local config overrides — ports, `<app>_dev_<name>`,
   `<app>_test_<name>` — including any extra listeners your dev config binds
   (HTTPS, mTLS, MQTT, …), since any one you miss dies with `:eaddrinuse`.
5. Copies gitignored-but-required runtime files the worktree won't have
   (local secrets in `dev.local.exs`, `mix phx.gen.cert` TLS certs, …).
6. `mix setup` + `MIX_ENV=test mix ecto.create`.
7. Prints the handoff: quit your session, `cd` into the worktree, restart
   `claude` there.

`destroy <name>` does the reverse, with guardrails: refuses on uncommitted
work, verifies no `*.local.exs` was ever committed on the branch (they can
hold secrets), drops both databases, merges the branch into `main`, removes
the worktree and branch.

## Install

Copy the skill into your project (or into `~/.claude/skills/` for all
projects):

```bash
mkdir -p .claude/skills
cp -R path/to/elixir-worktree-skill/skills/worktree .claude/skills/worktree
```

Restart Claude Code (or start a new session); `/worktree` is now available.

## Requirements

- Claude Code
- An Elixir/Phoenix project using Ecto with local Postgres
- Nothing else — the skill is a single markdown file; Claude does the work

## Notes & lessons baked in

These came from real runs, so the skill warns about them explicitly:

- `git worktree add` materializes only **tracked** files — gitignored secrets
  and `phx.gen.cert` certs must be copied over, or boot/seeds fail with a
  confusing Cowboy `:keyfile` error.
- Every listener in dev config must shift ports, not just the Endpoint —
  otherwise `:eaddrinuse` whenever the main dev server is running.
- Don't pipe setup commands through `tail`/`grep` — the pipe masks failing
  exit codes.
- Port scanning uses `find` instead of a `../app-*/` glob, because zsh aborts
  on unmatched globs when no sibling worktree exists yet.

The skill text is generic; Claude reads your `mix.exs` and `config/dev.exs` to
fill in app names, ports, and Repo modules per-project.

## License

MIT — see [LICENSE](LICENSE).
