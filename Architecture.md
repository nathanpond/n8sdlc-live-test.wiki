# Architecture (as built)

Small on purpose: four source modules, hand-rolled arg parsing, no framework.

```
src/
  cli.ts        entry point: dispatch, error mapping (StorageError/usage -> stderr + exit 1)
  args.ts       hand-rolled arg parsing — a pure function with no process access, unit-testable
  output.ts     shared renderers: space-padded table and pretty-printed JSON (--json)
  storage.ts    versioned JSON store: load/validate, atomic save, id allocation
  commands/     one module per command (add, list, search, rm)
```

Every command routes output through `output.ts`, so `--json` behaves identically everywhere.

## Storage

On-disk format, version 1:

```json
{ "version": 1, "bookmarks": [ { "id": 1, "url": "...", "tags": ["..."], "added": "ISO-8601" } ], "nextId": 3 }
```

- **Versioned, backward-compatible** (invariant): `loadStore` refuses files written by a *newer* format version, and a fixture harness (`test/storage-compat.test.ts`) loads every frozen fixture in `test/fixtures/storage/` through the production loader — a format change must add a fixture, never edit one.
- **Atomic writes:** `saveStore` writes `<path>.tmp` in the same directory, then renames. A failed write leaves no partial state.
- **Refuse, don't guess:** corrupt input (invalid JSON, malformed entries, duplicate ids, stale `nextId`) is a typed `StorageError` and exit 1, never a repair attempt (audit finding #17 hardened this).
- **Ids are never reused**, even after deleting the highest id — an optional `nextId` counter in the envelope carries that; files without it fall back to max(id)+1 (still format version 1).
- Missing store file = empty store; that's how first run works with no init step.

## Decisions worth knowing (and their whys)

These come from the project's decision log; the code matches each one:

- **Zero runtime dependencies** — user-set invariant, guarded by a test that asserts `dependencies` (and `peerDependencies`) stay empty.
- **No URL normalization** — `add`'s duplicate check compares the exact stored string (`https://x.com` ≠ `https://x.com/`). Least surprise, zero magic. This is also why audit finding #19 (control characters in URLs) was fixed by *rejecting* them rather than canonicalizing through `new URL().href`, which would have normalized.
- **Errors are one line, exit 1** — every environmental failure (unreadable file, unwritable destination, corrupt store) maps to `linkring: <message>` on stderr with no stack trace (#18 closed the last gap).
- **Exit codes are 0/1 only.**
- **CI is one job with sequential steps** (typecheck → lint → test), exposed via `workflow_call` so the release workflow reuses the identical gate — the gate can't drift from what releases are checked against. Lint runs `--max-warnings 0` in the workflow itself, not just in a package script, so the gate can't be softened by a script edit alone.
- **Releases:** pushing a tag runs the CI gate, builds, and creates the GitHub release with `linkring-<tag>.tar.gz` attached. The release is created by the workflow, not by hand.

## Testing

65 tests (Vitest) at v0.1.0: per-command behavior through the CLI, storage validation and compat fixtures, the dependency-invariant guard, and regression tests for all three audit findings. There is no separate integration environment — `LINKRING_FILE` pointed at a temp path is the isolation mechanism.
