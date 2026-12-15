# Permissions and data

The complete disclosures now live in the [Cadence guide](guide/reference/permissions.md).

The `Workflow` tool is listed in `allowed-tools` by the commands that fire reviews (`/cadence:cad-plan-review`, `/cadence:cad-task`, `/cadence:cad-debug`, `/cadence:cad-next`). Those commands start a workflow for every adjudicated review and every blocking risk review, whenever the tool is available in the session.

`/cadence:cad-next` starts `cadence:build-wave` for a wave of two or more planned stories: each executor in its own worktree, then a clerk agent that runs Cadence's own merge, range, risk, move and result calls in the main tree, an advisory `diff` reviewer and a verifier per story it clears. It plans every story through `cadence:plan-wave`: the planner, a clerk agent that runs Cadence's own plan, size, brief, resolve, review and mark calls, the plan checker when `workflow.plan_check` is true, and an advisory plan reviewer, none of which commits code.
