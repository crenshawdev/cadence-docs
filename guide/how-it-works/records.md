# State and records

Cadence keeps enough for a new session to work out what the project intended, what changed and what remains. It keeps it in a database on your machine, not in your repository.

## Where the records are

Every project's records are in one SQLite database, `cadence.db`. It's in `~/.claude/cadence/`, or in the folder [`database.folder`](../configuration/records.md#databasefolder) names. When that folder isn't there, such as when the drive is unplugged, Cadence stops and says so. It never starts an empty database somewhere else.

A project is known by its main folder, and a git worktree uses the same records as the main checkout.

Only Cadence's scripts save records. Claude reads them through the `records` server the plugin starts, which can't save.

No record is committed, so a branch or a clone doesn't carry them. Backing up the database is your job.

## The records

| Record | Purpose |
|---|---|
| Project note | What the project is and its constraints. |
| Requirements | The open requirements. |
| Backlog | The one ordered backlog and its items. |
| Epics | An epic's record. |
| Items | What each one says, its acceptance criteria, its tasks, the version it shipped in, the answer to a spike and, while it's started, its design and what's left to settle. |
| Reviews | Each review's findings, the ruling on each and its write-up. |
| Answers to findings | The findings you said no to, and the ones filed as issues. |

Add to the backlog and order it through `/cadence:cad-backlog`. The [agile section](../agile/start.md) says which step saves each record.

## What is still a file

- Your settings, in `~/.claude/cadence/config.json`.
- A started item's design, in `~/.claude/cadence/designs/item-12.md`. The database has the design, and this copy is only there for the window. It goes when the item is finished or dropped.

See [project-record settings](../configuration/records.md) for the database folder, and [permissions and data](../reference/permissions.md) for where information is read or written.
