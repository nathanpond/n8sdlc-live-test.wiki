# linkring

A tiny TypeScript CLI that manages a personal bookmarks file. Bookmarks live in a single versioned JSON file at `~/.linkring.json` (overridable via the `LINKRING_FILE` env var). Four commands, human-readable tables by default, `--json` everywhere for scripting:

```
linkring add <url> [--tags a,b] [--json]
linkring list [--tag x] [--json]
linkring search <text> [--json]
linkring rm <id> [--json]
```

It has **zero runtime dependencies** — that's a project invariant, enforced by a test. v1 deliberately excludes import/export, browser integration, sync, and any network calls.

- [Getting Started](Getting-Started) — install, build, run, test
- [Architecture](Architecture) — how it's put together and why

## Project status

Released: **v0.1.0** (2026-08-27) — the first release. All three milestones are closed:

| Milestone | What it delivered | State |
|---|---|---|
| M0: Infrastructure & CI | Repo plumbing; GitHub Actions gate on every PR (typecheck, lint with warnings-as-errors, tests); the zero-dependency guard test; tag-triggered release workflow | closed |
| M1: Core commands | `add`, `list`, `search`, `rm` end to end against the versioned JSON store, each with tests; backward-compat fixture harness for the storage format | closed |
| M2: Audit | Audit pass over the finished CLI; three findings fixed and regression-tested (#17 corrupt-store validation, #18 clean write-failure errors, #19 control-character URL rejection) | closed |

Test suite: 65 tests, all passing at v0.1.0. Nothing is currently in progress; there is no planned next milestone.

## Known limitations and rough edges

- The `list`/`search` table doesn't account for terminal width — a URL longer than the terminal wraps and misaligns that row (open, untriaged: #22).
- If `LINKRING_FILE` points into a directory that doesn't exist, commands fail with a clean error rather than creating the directory — investigated and kept as designed behavior (#23); the default path's parent is your home directory, which always exists.
- URLs are not normalized: `add` treats `https://x.com` and `https://x.com/` as different bookmarks (a deliberate decision — exact-string comparison, no magic).
- `search` takes exactly one term; quote multi-word searches.
- Not installed on your PATH by any packaged means — v0.1.0 ships as a GitHub release tarball you run with `node dist/cli.js` (no npm publish in v1).
