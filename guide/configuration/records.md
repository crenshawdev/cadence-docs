# Project records

Cadence keeps project state on disk so another session can continue from it. These settings control whether planning documents are committed, and recall.

Committing planning documents makes that record available wherever the repository goes. Turning it off changes what Cadence commits; it doesn't erase existing history or make already tracked files private. Review what is tracked before publishing.

Some of it is never committed, whatever you choose: the run trace under `.planning/records/`, a landing that isn't finished, a debug session's notes, and the open release's branch name, which is in the repository's Git config. A plan's reviews and results sit in a folder beside the story or the sprint they belong to.

The testing policy's committed `.github/cadence/coverage-policy.json` is separate from `.planning/`. Cadence rewrites it whenever a testing setting changes, and CI needs it even when planning documents aren't committed.

## Settings

### `planning.commit_docs`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Commit planning documents, in commits of their own. `false` tells Cadence not to; it doesn't remove files from earlier commits. If Git ignores `.planning/`, setup asks you to choose one or the other.

### `memory.backend`

**Default:** `"builtin"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"none"`, `"builtin"`.

`builtin` lets `/cadence:cad-debug` search the backlog, past tasks and filed findings for earlier work on the same thing. `none` turns that off.
