# Project records

Cadence keeps each project's records in a database so another session can continue from them. These settings control which folder holds the database, and recall. [State and records](../how-it-works/records.md) says what's in it.

The testing policy's committed `.github/cadence/coverage-policy.json` is separate. Cadence rewrites it whenever a testing setting changes, and CI needs it.

## Settings

### `database.folder`

**Default:** `null`, which means `~/.claude/cadence/` · **Type:** string or null · **Scope:** user-global only.

The full path of the folder that holds the database, `cadence.db`. The folder has to exist already, and it can be on another drive. When it isn't there, Cadence stops and says so. On a removable drive, name a folder inside the drive, because the drive's own empty mount folder can stay behind when it's unplugged. A project's settings can't set it.

Cadence doesn't move an existing database. Pick a folder with no `cadence.db` in it, because moving yours there would replace that one and lose its records. To keep yours, close your other Claude Code sessions, move `cadence.db` and any file beside it whose name starts with `cadence.db` to the new folder, then change the setting:

```sh
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" set --global database.folder=/full/path/to/folder
```

A save from another session in between would start a new database in the old folder.

### `memory.backend`

**Default:** `"builtin"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"none"`, `"builtin"`.

`builtin` lets `/cadence:cad-debug` search the backlog, past tasks and filed findings for earlier work on the same thing. `none` turns that off.
