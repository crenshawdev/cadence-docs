# Permissions and data

The complete disclosures now live in the [Cadence guide](guide/reference/permissions.md).

The `Workflow` tool is listed in `allowed-tools` by the commands that fire reviews (`/cadence:cad-plan`, `/cadence:cad-plan-review`, `/cadence:cad-execute`, `/cadence:cad-verify`, `/cadence:cad-task`, `/cadence:cad-debug`, `/cadence:cad-next`). Those commands start a workflow for every adjudicated review and every blocking risk review, whenever the tool is available in the session.

`/cadence:cad-execute` can also start a workflow, `cadence:execute-wave`, whose agents are executors that edit files and commit code, each in its own worktree when a wave holds more than one plan, whenever the tool is available and the plans can run in their own worktrees. Its run file is read the same way, to take each executor's outcome. `/cadence:cad-next` starts `cadence:build-wave` for a wave of two or more planned stories: each executor in its own worktree, then a clerk agent that runs Cadence's own merge, range, risk, move and result calls in the main tree, an advisory `diff` reviewer and a verifier per story it clears. It plans every story through `cadence:plan-wave`: the planner, a clerk agent that runs Cadence's own plan, size, brief, resolve, review and mark calls, the plan checker when `workflow.plan_check` is true, and an advisory plan reviewer, none of which commits code.

`/cadence:cad-plan` plans every phase through `cadence:plan-phase`: the planner, a clerk agent that runs Cadence's own size, brief, census, count, resolve, review, seed, position and commit calls, the plan checker when `workflow.plan_check` is true, and an advisory plan reviewer. With `planning.commit_docs` on, the clerk's commit call commits the planning docs, and on a protected branch only after you said to.

`/cadence:cad-map` also lists `Workflow`, to run the code map's readers. It runs only with `planning.code_map` on and only after you type a yes to a prompt that names the readers it would start, so a repository's committed setting alone can't start one.
