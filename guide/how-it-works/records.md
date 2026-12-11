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

A project switched from the old path has its old files in `.planning/_archive-old-path/`, with their names and layout unchanged, and the open work copied into the agile files above. [Switch or convert a project](../agile/switching.md) covers what moves. A project converted from the agile path of Cadence 4.5.0 to 4.7.0 keeps its finished work in `.planning/agile/_archive-4.5/`.

Two records are shared. The run records, `.planning/records/trace.jsonl` and `.planning/records/reads.jsonl`, are written on both paths, as [run evidence](#run-evidence) describes. The state file, `.planning/records/state.json`, holds no phase status on an agile project, only a marker that the project is on the agile path, and the old path's commands refuse a project that carries it.

## The project and phase files

This section, and the next, describe the old path.

| Record | Purpose |
|---|---|
| `.planning/PROJECT.md` | Project purpose, constraints and current direction. |
| `.planning/REQUIREMENTS.md` | Requirements and their traceability. |
| `.planning/ROADMAP.md` | Phases and the goals they serve. |
| `.planning/STATE.md` | A cursor pointing at current work; a hint that progress checks against other evidence. |
| A phase's `CONTEXT.md` | Settled decisions and acceptance criteria. |
| Its `PLAN.md` or numbered plans | The tasks and checks to execute. |
| Its executor reports, under `records/reports/` | Completed tasks, commits and remaining work. |
| Its `SUMMARY.md` | What the execution run delivered, deviations and open items. |
| Its `UAT.md` | Verification results, including pending CI and recorded CI verification. |

A person's documents sit at the top of `.planning/` and of each phase. What scripts and gates keep sits under a `records/` folder at both levels: at the top, the run and read records, the ledgers, the deferred queue carried out of closed phases, the carried risk rulings and the code map; in a phase, the executor reports, the review, adjudication and deferred files and the findings files.

Phase, plan and requirement status, the cursor and whether a cycle is open live in one state file, `.planning/records/state.json`, and only Cadence's scripts write it. Three things are generated from it: the `## Phases` list in `ROADMAP.md`, the `## Traceability` table in `REQUIREMENTS.md`, and `STATE.md`. Don't edit those by hand, because the next state write overwrites them. If the state file stops parsing, run `/cadence:cad-progress`, which rebuilds it from the project's files.

When you upgrade from v4.1 or earlier, the first Cadence command you run converts the project once. Records move under `records/`, the state file is written, and if you commit planning documents, one commit of `.planning/` follows. A converted project is never converted again. The conversion waits, changing nothing, when the roadmap can't be read, a review workflow is running, or a plan worktree is still live. Fix what it names and run the command again.

A summary says a run finished reporting. It doesn't by itself prove that the phase passed, or that a gap plan written later has been executed.

## Records have different jobs

On the old path, the workflows assign ownership of updates. Executors report task work; the coordinator writes the phase summary and updates the cursor. Verification records acceptance results and updates completion state. Progress derives status and can reconcile a stale cursor.

That separation matters when files disagree. The answer is to examine the underlying plans, reports, checks and commits, not to pick whichever status looks most complete.

## Run evidence

`.planning/records/trace.jsonl` records dispatch and workflow events, including the information used for cost and review-outcome reporting. `.planning/records/reads.jsonl` records file paths read by tools, not file contents. Each agent a review starts through a workflow appears in the run record as one bracket with its own tokens, turns and duration. If the host's run file can't be read, the run appears as one bracket with the totals from its completion notice. These are local records, not telemetry sent to Cadence's author.

`/cadence:cad-report` reads the run record. `/cadence:cad-suggest` uses it to propose changes that the evidence supports. A missing or incomplete record limits what either can establish.

Deferred reviews have a durable queue because landing must still find them after a session ends. They don't become resolved because a conversation or a local trace disappeared.

See [project-record settings](../configuration/records.md) for committing planning documents, capture limits and recall, and [permissions and data](../reference/permissions.md) for where information is read or written.
