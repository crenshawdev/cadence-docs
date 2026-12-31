# Cadence: the loop

**The steps a project goes through, and every place one can stop you.**

[The guide](guide/agile/start.md) explains each step. This page is the overview: what runs where, what it asks, and which agent does the work. [METHOD.md](METHOD.md) has the reasons.

Run `/clear` between commands. Each one reads the records and Git back in, so a cleared window loses nothing.

## 1. The steps

| Step | Command | Runs on | Where it stops for you |
|---|---|---|---|
| [Start](guide/agile/start.md) | `/cad-agile` | The branch you're on. | The setup questions in a new project, then the epic's. A yes before new text is saved. |
| [The backlog](guide/agile/backlog.md) | `/cad-backlog` | The branch you're on. | What you left out when you add an item. A yes before an item is dropped or new text is saved. |
| [Refinement](guide/agile/backlog.md) | `/cad-next` | The epic's branch, or the patch branch for a bug in a patch. | What to start, for each bug whether it goes in a patch release, a new patch branch's name, the epic's branch the first time, and a yes for each drafted story. |
| [Plan and build](guide/agile/build.md) | `/cad-next` | The epic's branch, or the patch branch for a bug in a patch, then the item's. | Whether the design is how you'd do it, the choices the plan leaves open, and whatever the builder is stuck on. For a rare case that puts no work and no security at risk, the planner's pick counts. |
| [Review, check and merge](guide/agile/review.md) | `/cad-next` | The item's branch, then the epic's, or the patch branch for a bug in a patch. | Only what's still wrong after one round of fixes. |
| [The release](guide/agile/release.md) | `/cad-release` | The branch you release, then the main one. | The version, a yes before a failed check is fixed, and after a patch whether to bring it into the working branch. |
| [Publishing](guide/working/publish.md) | `/cad-land` | The branch you want to publish. | How to publish. And always before a tag is pushed. |

All but the last use Cadence's database. A spike picked in `/cad-next` isn't planned or built: Claude says what it'll try, finds out after your yes and closes it with the answer. `/cad-release` publishes a release by itself, through a request on GitHub only for now, and `/cad-land` publishes everything else.

On a protected branch, Cadence asks before it commits there, unless you've set `git.on_protected` otherwise.

### Inside an item

| What happened | What Cadence does |
|---|---|
| The story is too big for one plan | Splits it and shows you the parts. |
| A finding in the plan or the code holds up | Fixes it, without asking. A rare one is dropped, unless it's about losing work or security, or goes against the page on how to write code. |
| An outside model doesn't answer | Names it and goes on. |
| The agent is cut off | The next run goes on from the first task that isn't done. |
| The builder can't go on | Asks you about that one thing. |
| A test still fails, a criterion isn't met or a finding stands after the fixes | Asks you, one thing at a time. A criterion can't be left. A rare finding from a later look is dropped without asking, with the same exceptions as above. |
| The epic's branch moved on, or the patch branch for a bug in a patch | Merges it into the item's branch first. The builder settles a clash. |
| Git or a hook refuses the merge | Undoes it everywhere and shows what Git said. |

> **The loop that was deliberately not built**
>
> Review, revise, review again until it converges. Cadence refuses it everywhere. Code is fixed once and looked at once more. After that it's your call. Loops like that burn tokens on getting two models to agree.

## 2. How hard an agent thinks

Claude Code lets a command choose an agent's model when it starts one. It doesn't let it choose the effort, which is fixed in the agent's file. So each role has five files, one for each effort, and running a role harder means starting a different file.

| Role | Model, unless you set one | Effort it starts at |
|---|---|---|
| `cad-planner` | your session's | `high` |
| `cad-plan-checker` | your session's | `low` |
| `cad-executor` | your session's | `high` |
| `cad-reviewer` | your session's | `medium` |
| `cad-verifier` | your session's | `high` |

The five efforts are `low`, `medium`, `high`, `xhigh` and `max`. `/cad-config --roles` sets both for each role. A model name Claude Code doesn't take is dropped with a warning, and the agent runs on your session's model.

![Escalation: a plan check starts at the low rung, which dispatches the cad-plan-checker file; with model.escalate_on_failure turned on, attempt two climbs to the medium rung, which is a different file, cad-plan-checker-medium.](figures/effort-ladder.svg)

*With `model.escalate_on_failure` on, a second attempt runs one step above where the role starts. It's off by default, because a second attempt is usually a smaller job than the first.*

## 3. Who starts what

![/cad-next starts a planner for the plan, a plan checker and a reviewer to look at it, an executor to build it, and two reviewers and a verifier to look at what was built. Outside models you turned on review beside Claude's reviewer.](figures/spawn-map.svg)

*Five roles in twenty-five files. The instructions for a role are written once, and every file of that role loads them.*

`/cad-next` starts these one step at a time. Code says which agent is next, each agent gets its order from the database, and hands its result back to it.

## 4. Reviews

`/cad-next` reviews every plan and every build, whatever the gates say. These are the other commands' reviews:

| Review | When | What it reads | Gate when you haven't set one |
|---|---|---|---|
| `plan` | `/cad-plan-review` | the plan, against what it was made from | `advisory`, or `blocking` when the plan touches a risky area |
| `diff` | after a task | the commits | `off` |
| `risk_surface` | after a task or a debug fix that touches a risky area | the commits | always `blocking` |

`advisory` saves the findings as they were raised. `blocking` and `adjudicated` check each one against the code first. Under `blocking` the serious ones are fixed, or overridden by you with a reason. Under `adjudicated` you decide about each. [Review findings](guide/working/reviews.md) goes further, and [Reviews](guide/configuration/reviews.md) has the settings.

## 5. Asking a second model

When `/cad-debug` is stuck, it can offer to ask an outside model for ideas. That's off until you set `review.consult.enabled`, it asks every time, and it needs a model your own config turns on. What comes back is ideas to check. Claude isn't offered as its own second opinion.
