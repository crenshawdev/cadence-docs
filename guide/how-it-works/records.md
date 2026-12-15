# State and records

Cadence keeps enough on disk for a new session to work out what the project intended, what changed and what remains. Git history preserves earlier versions of that record.

## The agile path's files

An agile project keeps its records under `.planning/agile/`:

| Record | Purpose |
|---|---|
| `.planning/agile/project.md` | What the project is and its constraints. |
| `.planning/agile/REQUIREMENTS.md` | The release's requirements and the deferred ones. |
| `.planning/agile/backlog.json` | The one ordered backlog and its rough items. |
| `.planning/agile/epics/<epic>/epic.json` | An epic's record. |
| `.planning/agile/stories/<story>.json` | A story's record, one file each, whether or not it belongs to an epic. A `.records` folder beside it holds what the reviews of that story leave. |
| `.planning/agile/sprints/<N>/sprint.json` | A sprint's record. |
| `landing.json` and `landing-suite.log`, beside `sprint.json` | A landing's working file and what the last run of its test command printed. Git ignores both. |
| `retro.json`, beside `sprint.json` | The sprint's retrospective, written once. |
| `sprint.json.records/`, beside `sprint.json` | What the reviews of the whole sprint leave, such as the diff review at the sprint's review. |
| `sprint.json.left-behind/`, beside `sprint.json` | The sprint's own held findings and their review files, which a send-back moves here because they were about the sprint's branch, which is gone. No queue read lists them. |
| `.planning/agile/rules.json` | The standing rules. Only a retrospective's promotion writes it. |
| `.planning/agile/releases/<version>/` | A release's record, which its notes are rendered from. One folder per version. |
| `.planning/agile/declined.md` | The findings the project's reviews raised and you said no to. |
| `.planning/agile/filed.md` | The findings the project's reviews filed as issues. |
| `.planning/agile/tasks/` | Each task's own folder. On an agile project every `/cadence:cad-task` is an urgent fix. |
| `.planning/agile/spikes/<slug>/SPIKE.md` | A `/cadence:cad-spike` experiment's question, criteria, observed results, verdict and recommendation. |
| `.planning/agile/debug/<slug>.md` | A `/cadence:cad-debug` investigation's symptom, hypotheses, observations and resolution, which a resume after `/clear` reads. |
| `.planning/agile/pending.json` | The journal a write that spans several files keeps while it runs. When the write is interrupted, the next agile call finishes it before anything else. |

Order the backlog through `/cadence:cad-backlog` and never edit `backlog.json` by hand. The [agile section](../agile/start.md) says which step writes each record, and [release](../agile/release.md) covers the release records.

A project that `/cadence:cad-agile` moved over has its old files in `.planning/_archive-old-path/`, with their names and layout unchanged, and the open work copied into the agile files above. [Switch or convert a project](../agile/switching.md) covers what moves. A project converted from the agile path of Cadence 4.5.0 to 4.7.0 keeps its finished work in `.planning/agile/_archive-4.5/`.

Two records sit outside that folder. The run record is `.planning/records/trace.jsonl`, as [run evidence](#run-evidence) describes. The state file, `.planning/records/state.json`, holds only a marker that the project is on the agile path.

## Run evidence

`.planning/records/trace.jsonl` records the outcomes the gates read: risk checks and their skips, review settles and re-arms, deferrals, and the anchors that mark where a run starts. It holds no per-agent cost figures; Claude Code's own session logs hold token use. These are local records, not telemetry sent to Cadence's author.

Deferred reviews have a durable queue because landing must still find them after a session ends. They don't become resolved because a conversation or a local trace disappeared.

See [project-record settings](../configuration/records.md) for committing planning documents and recall, and [permissions and data](../reference/permissions.md) for where information is read or written.
