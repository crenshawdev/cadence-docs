# Roles and context

A long conversation is a poor place to keep the only copy of a project decision. Cadence puts that decision in a file and gives each role the context it needs for its part of the work.

The main session coordinates. Subagents do bounded jobs and return results that the main session can inspect and route.

| Role | Responsibility |
|---|---|
| Planner | Turn a story into an executable plan. |
| Plan checker | Check a plan against its story when that optional pass is enabled. |
| Executor | Implement a plan, run checks and record task commits. |
| Reviewer | Challenge a plan, diff or decision with findings tied to evidence. |
| Verifier | Check a built item against its acceptance criteria. |

The planner, plan checker, executor and verifier each take one item at a time. An executor also carries out a planned `/cadence:cad-task`, and settles the clash when an item's branch can't take in its epic's by itself, or for a bug in a patch, the patch branch.

These are separate contexts, not a guarantee that the judgments will be independent or correct. A fresh reviewer can miss a defect or repeat an assumption. Its findings still need grounding in the code, and behavioral claims still need evidence.

## A continuation reads the record

A paused or interrupted executor doesn't need its old conversation restored. A fresh one reads the tasks and which are done from the database, with Git history establishing what was committed. An executor on a `/cadence:cad-task` plan reads the plan and its report, which it rewrites after every commit.

## Model and effort are separate choices

Each role has a model setting and a starting effort setting. In Cadence's dispatch design, model selection is passed with the dispatch; effort comes from the selected agent file's frontmatter. The files share a role contract so a different effort level doesn't introduce a different set of instructions.

Those settings govern Cadence's subagents. Your main session's model and effort remain Claude Code choices. Outside reviewers have their own model tiers and effort settings.
Use the [role configuration](../configuration/roles.md) to choose them. Raising every role's effort isn't a substitute for a clear plan or a useful assertion.
