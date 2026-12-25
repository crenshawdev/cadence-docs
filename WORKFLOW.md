# Cadence: the loop

**The steps a project goes through, and every place one can stop you.**

[The guide](guide/agile/start.md) explains each step. This page is the overview: what runs where, what it asks, and which agent does the work. [METHOD.md](METHOD.md) has the reasons.

Run `/clear` between commands. Each one reads the records and Git back in, so a cleared window loses nothing.

## 1. The steps

| Step | Command | Runs on | Where it stops for you |
|---|---|---|---|
| [Start](guide/agile/start.md) | `/cad-agile` | The branch you're on. | The setup questions in a new project, then the epic's. A yes before new text is saved. |
| [The backlog](guide/agile/backlog.md) | `/cad-backlog` | The branch you're on. | What you left out when you add an item. A yes before an item is dropped or new text is saved. |
| [Refinement](guide/agile/backlog.md) | `/cad-next` | The release's branch, `release/<version>`. | The version, when no release is open. Then your pick of the entries, and one approval for the stories and their sizes. |
| [Sprint planning](guide/agile/sprint-planning.md) | `/cad-next` | The release's branch. | Which stories go in. |
| [The build](guide/agile/build.md) | `/cad-next` | The sprint's branch. | As below. |
| [The sprint's review](guide/agile/review.md) | `/cad-next` | The sprint's branch. An accepted sprint is merged into the release's. | Whether you accept it. If not, whether to send it back or fix it inside. |
| [The retrospective](guide/agile/retrospective.md) | `/cad-next` | The release's branch. | Whether to write it as shown, and whether a lesson repeats an earlier one. |
| [The release](guide/agile/release.md) | `/cad-release` | The release's branch, then the main one. | Nothing. |
| [Publishing](guide/working/publish.md) | `/cad-land` | The branch you want to publish. | How to publish. And always before a tag is pushed. |

The first two save in Cadence's database, which the other commands don't read yet. For now `/cad-next` and `/cad-release` need a project that Cadence 6 set up.

On a protected branch, Cadence asks before it commits there, unless you've set `git.on_protected` otherwise.

### Inside a build

| What happened | What Cadence does |
|---|---|
| A plan or a task needs a file its story didn't list | Adds it, says why, and goes on. When another story being built has that file, it waits for that story. |
| The plan checker finds a blocker | One revision and one more check. If it still stands, you choose to build anyway or leave the story out. |
| A plan has too many tasks | Holds the story, so it can be split. |
| The agent is cut off | Goes on from the next task. It asks only when a second try commits nothing new. |
| The plan can't be carried out | Stops and asks: approve the change, adjust it, or stop the story. |
| Somebody has to look or decide, or three tries failed | Stops and asks. |
| The suite is still red after a repair | Goes on repairing, unless the agent thinks tests were red before it started. Then it asks. |
| A risky area was touched | A blocking review, whatever the settings say. |
| A story fails its check | One repair and one more check. If it fails again it's held for the sprint's review, and the others carry on. |
| Two stories conflict when they're merged | Leaves the merge open and names the files. You settle and commit them. |

> **The loop that was deliberately not built**
>
> Review, revise, review again until it converges. Cadence refuses it everywhere. The plan checker gets one revision, and a fix gets one more review. After that it's your call. Loops like that burn tokens on getting two models to agree.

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

![The /cad-next build starts a planner, an executor and a verifier for each story, plus a plan checker when workflow.plan_check is on. A review runs Claude's reviewer and any outside model you turned on.](figures/spawn-map.svg)

*Five roles in twenty-five files. The instructions for a role are written once, and every file of that role loads them.*

Planning runs as one workflow and building side by side as another. Both use a small agent that does nothing but run Cadence's scripts, so the records are saved the same way however a story is built.

## 4. Reviews

| Review | When | What it reads | Gate when you haven't set one |
|---|---|---|---|
| `plan` | after a story is planned, and `/cad-plan-review` | the plan, against what it was made from | `advisory`, or `blocking` when the story touches a risky area |
| `diff` | after each story, or once for the sprint when `review.triggers.diff.when` is `phase_end` | the commits | `off` |
| `risk_surface` | after a build, a task or a debug fix that touches a risky area | the commits | always `blocking` |

`advisory` saves the findings as they were raised. `blocking` and `adjudicated` check each one against the code first. Under `blocking` the serious ones are fixed, or overridden by you with a reason. Under `adjudicated` you decide about each. [Review findings](guide/working/reviews.md) goes further, and [Reviews](guide/configuration/reviews.md) has the settings.

## 5. Asking a second model

When `/cad-debug` or a build is stuck, it can offer to ask an outside model for ideas. That's off until you set `review.consult.enabled`, it asks every time, and it needs a model your own config turns on. What comes back is ideas to check. Claude isn't offered as its own second opinion.
