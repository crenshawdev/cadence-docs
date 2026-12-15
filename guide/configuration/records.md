# Project records

Cadence keeps project state on disk so another session can continue from it. These settings control whether planning documents are committed, and recall.

Committing planning documents makes that record available wherever the repository goes. Turning it off changes what Cadence commits; it doesn't erase existing history or make already tracked files private. Review what is tracked before publishing.

The testing policy's committed `.github/cadence/coverage-policy.json` is separate from `.planning/`. CI needs that policy even when planning documents aren't committed.

## Settings

### `planning.commit_docs`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Commit planning documents alongside code. `false` tells Cadence not to commit them; it does not remove files from previous commits.

### `memory.backend`

**Default:** `"builtin"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"none"`, `"builtin"`.

`builtin` uses the built-in BM25 recall over `.planning/`. `none` disables recall.
