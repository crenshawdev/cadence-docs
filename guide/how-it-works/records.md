# State and records

Cadence keeps enough for a new session to work out what the project intended, what changed and what remains. It keeps it in a database on your machine, not in your repository.

## Where the records are

Every project's records are in one SQLite database, `cadence.db`. It's in `~/.claude/cadence/`. When it can't be read, Cadence stops and says so.

A project is known by its main folder, and a git worktree uses the same records as the main checkout.

Only Cadence's scripts save records. Claude reads them through the `records` server the plugin starts, which can't save.

No record is committed, so a branch or a clone doesn't carry them. Backing up the database is your job.

## The records

| Record | Purpose |
|---|---|
| Project note | What the project is and its constraints. |
| Requirements | The open requirements. |
| Settings | What you set with `/cadence:cad-config`, for one project or for all of them. |
| Backlog | The one ordered backlog and its items. |
| Epics | An epic's record. |
| Items | What each one says, its acceptance criteria, its tasks, the version it shipped in, the answer to a spike and, while it's started, its design and what's left to settle. |
| Reviews | Each review's findings, the ruling on each and its write-up. |
| Answers to findings | The findings you said no to, and the ones filed as issues. |

Add to the backlog and order it through `/cadence:cad-backlog`. The [agile section](../agile/start.md) says which step saves each record.

## What is still a file

- The keys of the outside reviewers, in `~/.config/cadence/providers.env` or the file [`review.key_file`](../configuration/reviews.md#reviewkey_file) names.
- A started item's design, in `~/.claude/cadence/designs/item-12.md`. The database has the design, and this copy is only there for the window. It goes when the item is finished or dropped.
- The copy of the database that a started item's agents work on, in `~/.claude/cadence/agents/item-12`. What an agent tries out with Cadence's commands is only saved there. It's made new each time the item's agents start, and it goes when the item is finished or dropped.

See [permissions and data](../reference/permissions.md) for where information is read or written.
