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
| Backlog | The one ordered backlog and its rough items. |
| Epics | An epic's record. |
| Stories | What each delivers, its files, its plan, its commits, how its check went and why it's held. |
| Sprints | A sprint's record. |
| Landings | A landing in progress, and what each run of its test command printed. |
| Retrospectives | One for each sprint, written once. |
| Standing rules | Only a retrospective's promotion writes them. |
| Releases | A release's record, which its notes are made from. |
| Reviews | Each review's findings, the ruling on each and its write-up. |
| Answers to findings | The findings you said no to, and the ones filed as issues. |
| Risk checks | What the scan for risky areas found in a range of commits. |
| Snapshots | How the working tree looked when a story's build started. |
| Notes | Tasks, spikes and debug investigations. A resume after `/clear` reads them. |

Order the backlog through `/cadence:cad-backlog`. The [agile section](../agile/start.md) says which step saves each record, and [release](../agile/release.md) covers the release records.

## What is still a file

- Your settings, in `~/.claude/cadence/config.json`.
- The testing policy, in `.github/cadence/coverage-policy.json`, which you commit.
- `.planning/records/state.json`, which says that the project is on the agile path.
- The archives. A project that `/cadence:cad-agile` moved over has its old files in `.planning/_archive-old-path/`, and one converted from the agile path of Cadence 4.5.0 to 4.7.0 has them in `.planning/agile/_archive-4.5/`. [Switch or convert a project](../agile/switching.md) covers what moves.

The open release's branch is in the repository's own Git config, as `cadence.releaseBranch`.

## How a review survives a stop

A review that has to be settled is saved before anything is fixed or asked. It's kept under the commits or the plan it read. Once the serious findings are fixed or overridden, the ruling on each finding is saved with it. If a run stops in between, the next one finds the review unsettled and goes on from there. It doesn't pay for the review twice.

See [project-record settings](../configuration/records.md) for the database folder and recall, and [permissions and data](../reference/permissions.md) for where information is read or written.
