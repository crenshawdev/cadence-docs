# State and records

Cadence keeps enough on disk for a new session to work out what the project intended, what changed and what remains. Git history preserves earlier versions of that record, unless you keep records local.

## The agile path's files

An agile project keeps its records under `.planning/agile/`:

| Record | Purpose |
|---|---|
| `.planning/agile/project.md`, `REQUIREMENTS.md` | What the project is, its constraints and its open requirements, on a project that came from an earlier Cadence. |
| `.planning/agile/backlog.json` | The one ordered backlog and its rough items. |
| `.planning/agile/epics/<epic>/epic.json` | An epic's record. |
| `.planning/agile/stories/<story>.json` | A story: what it delivers, its files, its plan, its commits, how its check went and why it's held. `<story>.json.records/` beside it holds its reviews. |
| `.planning/agile/sprints/<N>/sprint.json` | A sprint's record. |
| `landing.json` and `landing-suite.log`, beside `sprint.json` | A landing's working file and what the last run of its test command printed. Git ignores both. |
| `retro.json`, beside `sprint.json` | The sprint's retrospective, written once. |
| `sprint.json.records/`, beside `sprint.json` | The reviews of the whole sprint. A finding that's still open stays here, and the next review of the whole sprint replaces it. |
| `.planning/agile/rules.json` | The standing rules. Only a retrospective's promotion writes it. |
| `.planning/agile/releases/<version>/release.json` | A release's record, which its notes are made from. |
| `.planning/agile/declined.md` | The findings the project's reviews raised and you said no to. |
| `.planning/agile/filed.md` | The findings the project's reviews filed as issues. |
| `.planning/agile/tasks/` | Each task's own folder. On an agile project every `/cadence:cad-task` is an urgent fix. |
| `.planning/agile/spikes/<slug>/SPIKE.md` | A `/cadence:cad-spike` experiment's question, criteria, observed results, verdict and recommendation. |
| `.planning/agile/debug/<slug>.md` | A `/cadence:cad-debug` investigation's symptom, hypotheses, observations and resolution, which a resume after `/clear` reads. |
| `.planning/agile/pending.json` | The journal a write that spans several files keeps while it runs. When the write is interrupted, the next agile call finishes it before anything else. |

Order the backlog through `/cadence:cad-backlog` and never edit `backlog.json` by hand. The [agile section](../agile/start.md) says which step writes each record, and [release](../agile/release.md) covers the release records.

A project that `/cadence:cad-agile` moved over has its old files in `.planning/_archive-old-path/`, with their names and layout unchanged, and the open work copied into the agile files above. [Switch or convert a project](../agile/switching.md) covers what moves. A project converted from the agile path of Cadence 4.5.0 to 4.7.0 keeps its finished work in `.planning/agile/_archive-4.5/`.

Some things sit outside that folder. The project's settings are in its section of your one config file, not in a file here. `.planning/records/state.json` says that the project is on the agile path. `.planning/records/trace.jsonl` is the run record, below. The open release's branch is in the repository's own Git config, as `cadence.releaseBranch`.

## Run evidence

`.planning/records/trace.jsonl` records the outcomes the gates read: risk checks, the ones that weren't needed, and how each review was settled. It holds no token counts, which are in Claude Code's own session logs. Git ignores it, and nothing is sent to Cadence's author. At 1 MiB it starts a new file and keeps the last one.

## How a review survives a stop

A review that has to be settled is written to a file before anything is fixed or asked. It's named for the commits or the plan it read. Once the serious findings are fixed or overridden, a second file records how each finding was ruled. If a run stops in between, the next one finds the first file without the second and goes on from there. It doesn't pay for the review twice.

See [project-record settings](../configuration/records.md) for committing planning documents and recall, and [permissions and data](../reference/permissions.md) for where information is read or written.
