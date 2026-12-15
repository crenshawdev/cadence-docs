# Cadence: the loop

**The steps a project goes through, and every place one can stop you.**

Cadence works in epics, stories and sprints. It is a loop with
brakes. The commands are the easy part; what makes it a method is the set of
gates between them, the effort ladder that decides how hard each subagent
thinks, and the rule that no agent ever grades its own work.

Run `/clear` between commands and never run `/compact`. Cadence
is meant to run lean. Each command reads `.planning/` and git back into context,
so a cleared window loses nothing, while `/compact` keeps a summary of the old
conversation and carries it forward as spend.

---

## 1. The agile path

The agile path takes work from an epic, through a backlog of stories, to planned
sprints, a review, a retrospective and a release. The detail of each step lives
in the guide page linked from it.

Four commands run it. `/cad-agile` adds an epic, and on its first run asks the
setup questions. `/cad-backlog` shows the backlog and orders it. `/cad-next`
takes each next step: refinement, sprint planning, the build, the sprint review
and the retrospective. `/cad-release` ships what was accepted, and runs only when
you decide to; `/cad-next` never starts a release.

| Step | Command | Runs on | Where it stops for you |
|---|---|---|---|
| [Start](guide/agile/start.md) | `/cad-agile` | No branch. | First, on a project an earlier Cadence made, whether to switch or convert it. Then the setup questions the project hasn't answered, then the epic's name, what it achieves and its rough items. On a protected branch, by default, whether to commit there or on a new branch. |
| [The backlog](guide/agile/backlog.md) | `/cad-backlog` | No branch. | You name the move, one per run. An argument that isn't one move or one drop is asked about once, and on a protected branch, by default, the commit asks whether to commit there or on a new branch. |
| [Refinement](guide/agile/backlog.md) | `/cad-next` | The release branch, `release/<version>`. With no release open, it asks for the next version and makes the branch from the main branch. | The next release's version, when no release is open. How many top entries to refine, then the story sizes. Nothing is written before you approve them. |
| [Sprint planning](guide/agile/sprint-planning.md) | `/cad-next` | The release branch. | Your pick of ready stories: the suggested set, or IDs from the listing. Nothing is written before it. |
| [The build](guide/agile/build.md) | `/cad-next` | The sprint's branch. | A plan that needs a file its story doesn't hold: add the files or hold the story. A plan checker that returns nothing usable, or a blocker left after its one revision. A review that fails at `blocking`, or the findings an `adjudicated` review gives you to pick. Whether another session is still building a story that holds an open range. A merge conflict between stories built side by side. |
| [The sprint review](guide/agile/review.md) | `/cad-next` | The sprint's branch; an accepted sprint is merged into the release branch. | Whether the sprint is accepted, with no answer recommended. |
| [The retrospective](guide/agile/retrospective.md) | `/cad-next` | The release branch. | Whether to write it as shown. Its Change next lines join the backlog as items. |
| [The release](guide/agile/release.md) | `/cad-release` | The release branch, then main for the merge and the tag; the release branch is then deleted here and on its remote. | Nothing: the version is the release branch's. |

A story the build holds isn't built, and the sprint's review is where it goes
back to be split. A sprint you say isn't right is either sent back or fixed
inside. Sent back, the stories you're satisfied with land on the release branch
and the rest return to the backlog as ready. Fixed inside, a fix story is added
and the sprint stays open until it is accepted.

[Switch or convert a project](guide/agile/switching.md) says how `/cad-agile`
brings an existing Cadence project onto this path.

---

### 1.1 Decision points inside the build and the land

Some are yours to answer, some the system answers from evidence; none of them
silently pick the convenient branch.

| Where | The decision | What each branch does |
|---|---|---|
| `/cad-next`, the build | Does the plan survive `plan_check`? | Opt-in (`workflow.plan_check`, off by default - the `plan` review trigger is the standing second opinion). **Passed**, continue. **Warnings only**, fold the worthwhile ones in and continue; warnings never buy a re-check. **Any blocker**, exactly one revision: a *fresh* planner at `--attempt 2`, then one re-check. Still blocked, and it goes to you. There is no third round. |
| `/cad-next`, the build | The `plan` review trigger | Fires once the plan is written. **advisory**, report and carry on. **blocking**, a FAIL halts. **adjudicated**, a numbered survivor list where **None of them** is the default. It never re-enters the checker loop; this is the second opinion, not another iteration. |
| `/cad-next`, the build | What did the executor return? | `PLAN COMPLETE`, on to the reviews and the check. **Checkpoint**, route it, then dispatch a fresh continuation. `PLAN PARTIAL`, hashes confirmed against the git log, then you choose: run the rest, or stop and leave the story unfinished for the next run. **Silence**, read the report, confirm it against the log and ask. A plan is never re-run on top of its own partial commits. |
| `/cad-next`, the build | What kind of checkpoint? | **Structural**, a consult is offered when one is configured, then you approve, adjust, or stop the story - it fires when a locked decision is contradicted, or a fix needs a file outside the story's lease. **Human-verify, decision, blocked**: relayed to you verbatim. **Suite-red**, the full suite still red after the executor's one repair round: no ask, and the continuation takes the regression as its first task, unless the executor lists tests it believes were already failing, which you accept or have fixed. Every continuation is a new executor. A risky diff is not a checkpoint: `risk_surface` fires once per dispatch on the committed range. |
| `/cad-land` | How to publish | The publish question, with **no option preselected**: **Push the branch**, absent when a `testing.scope` policy is set and HEAD is the base branch; **Open a pull or merge request**, offered when there's a remote, and on Forgejo or Gitea a `tea` login; **Tag a release**, offered only when HEAD is the base branch; or **Leave it local**. `/cad-land` fires no review of its own - a fourth pass over work three passes already cleared, at the one point where acting on a finding means committing on top of what is being published. With `git.auto_close: true` in both the repository's `.planning/config.json` and the user-global config, the ask is skipped and a surviving blocker or high `risk_surface` finding from this branch's own fires is a hard halt instead. Either one alone still gets the publish question. |

> **The loop that was deliberately not built**
>
> Review, revise, review again until it converges. Cadence refuses it
> everywhere: the checker gets one revision, a blocking gate re-arms at most
> once and reports rather than re-triaging, and an adjudicated review grounds its
> findings once and hands off. Convergence loops burn tokens to agree with
> themselves.

---

## 2. The ladder: how hard a subagent thinks

Model is overridable at dispatch time. Reasoning effort is not; it is frozen in
the agent file's own frontmatter. That single constraint is why the ladder
exists as **twenty-five files across five roles** rather than a parameter:
dispatching a role harder means dispatching a different file.

| Rung | Where it sits |
|---|---|
| `low` | where `cad-plan-checker` starts by default |
| `medium` | where `cad-reviewer` starts by default |
| `high` | where most spine work sits |
| `xhigh` | set by `roles.<role>.effort`, or reached by an escalated retry |
| `max` | the top rung, where an escalated retry holds |

![Escalation: a plan check starts at the low rung, which dispatches the cad-plan-checker file; with model.escalate_on_failure turned on, attempt two after a failure climbs to the medium rung, which is a different file, cad-plan-checker-medium.](figures/effort-ladder.svg)

*Escalation is opt-in: `model.escalate_on_failure` is `false` by default,
because a retry is usually a narrower job than the pass that failed it. Turned
on it fires whenever `attempt > 1`, climbs exactly one rung, and holds at the
top rung. CI refuses any rung file whose declared effort disagrees with the slot
it is filed under.*

### Where each role starts

Each role has two keys, `roles.<role>.model` and `roles.<role>.effort`.
`/cad-config --roles` asks about all ten, then asks one question about the
risk floor. Nothing derives one role's answer from another's.

| Role | Model when the key is unset | Starting rung, by default |
|---|---|---|
| `cad-planner` | your own session's model | `high` |
| `cad-plan-checker` | your own session's model | `low` |
| `cad-executor` | your own session's model | `high` |
| `cad-reviewer` | your own session's model | `medium` |
| `cad-verifier` | your own session's model | `high` |

An unset model key sends no model parameter at all, which is not the same as
naming a default. Any of the five rungs is reachable for any of the five roles.
The model key is a free string, so a name this host does not accept still
resolves: the parameter is dropped and the string comes back in `warnings[]`,
never a silent redirect of spend. A bundle the resolver cannot assemble at all
returns not-ok, and the caller falls back to the base agent at the session
default rather than dispatching a half-resolved one.

## 3. Who spawns what

Five routable roles, each with a contract that lives in exactly one place and is
preloaded into every rung file for that role. The fan-out is deliberately
narrow: one planner, not a committee.

![The /cad-next build spawns a planner, an executor and a verifier per story, plus a plan checker when workflow.plan_check is on. The review seam fire(trigger) runs the selected local and cross-model reviewers in one message or, on the Workflow path, one reviewer per voice and one checker per voice that raised findings.](figures/spawn-map.svg)

*Twenty-five agent files, five roles, one contract per role. The rung files are
pointer-only stubs so the behaviour is written down exactly once.*

---

## 4. Review: one function, three triggers

No command embeds its own reviewer loop. There is a single `fire(trigger)`
defined in one place, and every triggered review is a call to it. The two
on-demand reviews, `/cad-decision-review` and `/cad-minimalism-review`, dispatch
`cad-reviewer` themselves.

![The fire(trigger) pipeline: resolve the gate, build the payload, resolve the reviewer set, run every reviewer in one message, combine the findings, then apply the gate's consequence.](figures/review-pipeline.svg)

*Every reviewer, the local fresh-context subagent and each cross-model
provider, returns the same finding shape. At the `adjudicated` gate, and at the `blocking` gate under the default `review.mode`,
every finding is ruled per raising voice before anything merges, and the record
keeps which voice raised which, so each reviewer's hit rate stays countable. With
the `Workflow` tool present, the `adjudicated` gate and a
`blocking` `risk_surface` fire get one checker agent per raising voice to rule;
otherwise the main session rules. A `deferred` fire rules nothing when it fires:
it queues its findings, and they're ruled at `/cad-land`. An `advisory` review,
the `plan` gate's default, reports its findings as raised and nothing rules them.*

![The review panel: one plan or diff goes to every reviewer in one message, a fresh-context Claude subagent plus any of OpenAI, Gemini, DeepSeek and DeepInfra that the user-global config's review.reviewers names, and the repository's list too when it sets one, and that has a model and a key, each returning the same finding shape. At the blocking and adjudicated gates, under review.mode adjudicated, the default, each finding is ruled against the cited code, by one checker agent per raising voice when the Workflow tool is present at the adjudicated gate or a blocking risk_surface fire, and by the main session otherwise, and the survivors merge with convergence ranked first; an adjudicated gate then hands you a numbered multi-select whose default is none. A deferred fire queues its findings, to be ruled at /cad-land. An advisory review, the plan gate's default, reports its findings as raised and nothing rules them.](figures/review-panel.svg)

*Under the default `review.mode`, the `blocking` and `adjudicated` gates rule on every voice before anything merges, and a `deferred`
fire's findings are ruled later, at `/cad-land`. An `advisory` review, the `plan` gate's default, reports its findings as raised.
Only an adjudicated gate asks you to pick, and nothing you did not name is applied.*

### Which trigger fires where, and what it can do to you

| Trigger | Fired by | What gets reviewed | Default gate |
|---|---|---|---|
| `plan` | `/cad-next`'s build per story, and `/cad-plan-review` on demand | the story's plan, before any code | advisory |
| `diff` | `/cad-next`'s build per story, or the sprint review when `review.triggers.diff.when` is `phase_end` | the diff for one completed story; at `phase_end`, the sprint's branch | off |
| `risk_surface` | `/cad-next`'s build, `/cad-task`, `/cad-debug` | the matching diff - once per story range in `/cad-next`, once per task in `/cad-task`, once per staged fix in `/cad-debug` | blocking |

In `/cad-next`'s build the `risk_surface` fire is `blocking` whatever
`review.triggers.risk_surface.gate` holds.

> **Two risk detectors, reading different things**
>
> **At plan time**, before any code is written, a floor reads the story's own
> declared `files:` - their paths and their current bodies, scanned for the
> same anchored constructs the commit-time gate below fires on - and does
> exactly one thing on a match: an advisory `plan` review that no config layer
> set becomes blocking. It moves no role's model and no role's
> rung. **Once the build has committed**, `planning.mjs risk-check run` scans
> the story's whole committed range, and a match or an `inconclusive` answer fires
> `risk_surface` - once, never per commit mid-plan - deciding whether the
> blocking review runs.
> One decides how hard a plan is reviewed, the other decides whether a review
> runs at all, and neither substitutes for the other. A dispatch-time path
> match that judged a file by its NAME was cut in
> v2.7.0; what reads the declared files now is a different detector matching
> constructs in their current bodies, with a document contributing its path
> alone.
>
> A match in the resolved `surfaces` set always fires. Nothing drops it first on a judgment that it is
> harmless: whether a gitignored build output or a placeholder in a template is
> safe is the reviewer's call.

---

## 5. Consult is not review

One more agent-shaped thing, deliberately kept outside the loop. A consult is
decision support at a dead end, never delegation. It is offered only when
`review.consult.enabled` is true and a provider has a model at
`review.consult.tier`, so the default config makes no offer. It is always gated
on your approval, triggered by an observable counter rather than by a model deciding it
feels stuck: three failed attempts in `/cad-debug`, or a structural stop in
`/cad-next`'s build. One consult per dead end.

There is no local-subagent consult. A second Claude is not a second opinion.

---

Drawn from Cadence's own `docs/METHOD.md`, `docs/INTERNALS.md`, `cadence-core/config.schema.json`
and the workflow definitions. Some figures draw a gate or rung that is off by
default, and several gates have no config key of their own.
