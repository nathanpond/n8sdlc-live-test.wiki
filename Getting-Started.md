# Getting Started

## Prerequisites

- Node.js 22 or newer (`engines` requires `>=22`)
- npm

No runtime dependencies — `npm ci` installs dev tooling only (TypeScript, ESLint, Vitest).

## From source

```bash
git clone https://github.com/nathanpond/n8sdlc-live-test.git
cd n8sdlc-live-test
npm ci
npm run build        # tsc -> dist/
node dist/cli.js --help
```

There's no npm package and no installer in v1. If you want a `linkring` command on your PATH, `npm link` works because `package.json` declares the `bin`, but we don't test that path — `node dist/cli.js` is the supported invocation.

## From a release

Each release (currently v0.1.0) has a `linkring-<tag>.tar.gz` attached containing `dist/` and `package.json`. Untar it and run `node dist/cli.js`.

## Usage

```bash
node dist/cli.js add https://example.com/a --tags docs,ref
node dist/cli.js list                # table: ID, URL, TAGS, ADDED
node dist/cli.js list --tag docs     # exact (case-insensitive) tag match
node dist/cli.js search example      # case-insensitive substring over url + tags
node dist/cli.js rm 1                # by id; ids are never reused
```

Every command takes `--json` for machine output. Exit codes are 0 (success) or 1 (any error) — nothing else.

Bookmarks are stored in `~/.linkring.json`. Set `LINKRING_FILE=/path/to/file.json` to use a different file (this is how the tests isolate themselves). The parent directory must already exist — linkring won't create it.

## Development

```bash
npm run typecheck    # tsc --noEmit
npm run lint         # eslint . --max-warnings 0  (warnings are errors — invariant)
npm test             # vitest run (65 tests)
```

CI runs those same three gates on every PR (`.github/workflows/ci.yml`); the release workflow re-uses the identical gate before building the tarball. Direct pushes to `main` are blocked by a ruleset — changes go through a PR.
