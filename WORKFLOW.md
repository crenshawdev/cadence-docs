# Cadence: the loop

**Two supported paths, and every place either one can stop you.**

A Cadence project runs on one of two paths. The old path works in phases: one
phase, four commands. The agile path works in epics, stories and sprints. Both
are supported, and each has its own section below. Cadence is a loop with
brakes. The commands are the easy part; what makes it a method is the set of
gates between them, the effort ladder that decides how hard each subagent
thinks, and the rule that no agent ever grades its own work.

On either path, run `/clear` between commands and never run `/compact`. Cadence
is meant to run lean. Each command reads `.planning/` and git back into context,
so a cleared window loses nothing, while `/compact` keeps a summary of the old
conversation and carries it forward as spend.

---

## 1. The old path

The old path is a project of phases, defined once with `/cad-new-project` and
then run with the four commands below. It is supported in full, and the agile
path follows it as its own section.

### 1.1 The phase loop

Define the project once with `/cad-new-project`. After that every phase runs the
same four steps, and you clear context between them. The loop closes at
`/cad-verify`: more phases send you back to `/cad-context`, the last one sends
you to `/cad-milestone`.

![The Cadence phase loop: new-project feeds context, plan, execute and verify in sequence; a decision gate sits under each command, and verify loops back to context for the next phase or exits to milestone.](figures/phase-loop.svg)

*Four commands, four gates. Every gate has a way through and a way out; the only
path that returns to the top is a phase the walk actually passed.*

Reading the figure: a solid arrow is the path when a gate passes, a dashed rust
arrow is the branch when it does not, a diamond is a decision that can stop you,
and the blue line is the loop closing.

---

### 1.2 Every decision point, and where each branch lands

Fig. 1 shows four gates because four is what fits. The table lists fifteen, and
there are more, such as the ask before `/cad-context` buys an analyzer pass. Some
are yours to answer, some the system answers from evidence; none of them silently
pick the convenient branch.

| Where | The decision | What each branch does |
|---|---|---|
| `/cad-context` | How big is this phase? | Asked once, as one structured question. **Right-sized**, one plan. **Big**, `/cad-plan` splits it into PLAN-1, PLAN-2 in the same phase. **Too big**, the split is captured in the same exchange and the deferred slice is recorded under `Deferred`, for you to add later with `/cad-phase`. |
| `/cad-context` | Did the analyzer come back? | A failed or timed-out assumptions analyzer falls back to a plain conversational pass, and says so out loud. There is no silent degradation. |
| `/cad-plan` | What did the planner return? | `PLANNING COMPLETE`, on to the check. `PHASE TOO BIG`, a consult is offered when one is configured, then you pick: split into PLAN-1, PLAN-2 inside this phase (recommended), split into phases with `/cad-phase add`, or plan the full scope anyway with one more dispatch. Nothing returned, plans on disk win, otherwise it stops. |
| `/cad-plan` | Does the plan survive `plan_check`? | Opt-in (`workflow.plan_check`, off by default - the `plan` review trigger is the standing second opinion; `--skip-check` bypasses). **Passed**, continue. **Warnings only**, fold the worthwhile ones in and continue; warnings never buy a re-check. **Any blocker**, exactly one revision: a *fresh* planner at `--attempt 2`, then one re-check. Still blocked, and it goes to you. There is no third round. |
| `/cad-plan` | The `plan` review trigger | Fires once the plan is written. **advisory**, report and carry on. **blocking**, a FAIL halts. **adjudicated**, a numbered survivor list where **None of them** is the default. It never re-enters the checker loop; this is the second opinion, not another iteration. |
| `/cad-execute` | Parallel or sequential? | The workflow path comes first. It takes the `Workflow` tool, a clean `plan-overlap` answer with no undeclared file, `parallelization.enabled` and `parallelization.use_worktrees` both on, a wave holding more than one plan, and a worktree base that reports itself parallel-safe. It runs the plans wave by wave, so plans that overlap never share a wave, and it doesn't read `parallelization.min_plans_for_parallel`. Without it, parallel only when *all* of these hold: parallelization enabled, enough plans, no plan consuming another's output, declared `files:` lists that provably do not overlap, worktrees on, and a worktree base that reports itself parallel-safe. Any overlap, any undeclared file, any seam returning not-ok: sequential. Unproven never parallelizes. |
| `/cad-execute` | What did the executor return? | `PLAN COMPLETE`, collect the report. **Checkpoint**, route it, then dispatch a fresh continuation. `PLAN PARTIAL`, hashes confirmed against the git log, then you choose: continue from task *k*, or stop and let the rest become open items. **Silence**, inspect the log and ask. A plan is never re-run on top of its own partial commits. |
| `/cad-execute` | What kind of checkpoint? | **Structural**, a consult is offered when one is configured, then you approve, adjust, or stop the phase - it fires when a task's Verify cannot be met, a locked decision is contradicted, or a fix needs a file outside the plan's lease. **Human-verify, decision, blocked**: relayed to you verbatim. **Suite-red**, the full suite still red after the executor's one repair round: no ask, and the continuation takes the regression as its first task. Every continuation is a new executor. A risky diff is not a checkpoint: `risk_surface` fires once per plan on the committed range. |
| `/cad-execute` | The goal check | Deliberately *not* a gate. It runs inline, every claim carrying a `file:line` or command output, and any gap it finds becomes an open item in the phase SUMMARY rather than a fix loop. |
| `/cad-verify` | Run the deep pass? | Yes on `--deep`, or on the first UAT session for the phase when routing says `verify: on`. `workflow.verifier: false` is the off switch, and an off state is stated in one line rather than skipped quietly. A failed deep pass never blocks the human walk; it is an accelerator, not a gate. |
| `/cad-verify` | Did this item pass? | The model first runs every item it can and records each with its evidence. For an item left for you, the result is inferred from your own words: pass, skipped, blocked or fail, with severity inferred too (crash reads as blocker, "wrong" as major, "a bit slow" as minor). You are never shown pass/fail buttons and never asked to rate severity. |
| `/cad-verify` | What to do with a failure | Diagnosed inline, fix proposed, then your call. **Apply now**, one atomic commit, guard and `risk_surface` fire at commit time, item back to pending for a retest. **Re-plan**, the item stays failed and you take it to `/cad-plan` yourself; it is never auto-run. **Leave open**, recorded, move on. No silent batch-fixing, no fix-retest-fix without you between rounds. |
| `/cad-audit` | PASS or FAIL | **PASS** only with zero broken traces and zero coverage breaks. **FAIL** on any requirement untraced, unplanned, unverified, dropped or drifted, or on any coverage break at all, or when the planning docs name a version the repository has already tagged while its cycle is open (`version_drift`). Frontmatter noise and scope-creep orphans are reported but do not move the verdict. There is no PASS-with-warnings. |
| `/cad-milestone` | The audit gate | Runs `/cad-audit` first. FAIL stops the milestone unless you explicitly override. The version bump has its own halts - a downgrade or a non-upgrade stops the close - and the release tag is not cut here at all: /cad-land cuts it on the pulled base after the merge confirms. |
| `/cad-land` | How to publish | The publish question, with **no option preselected**: **Push the branch**, absent when a `testing.scope` policy is set and HEAD is the base branch; **Open a pull or merge request**, offered when there's a remote, and on Forgejo or Gitea a `tea` login; **Tag a release**, offered only when HEAD is the base branch; or **Leave it local**. `/cad-land` fires no review of its own - a fourth pass over work three passes already cleared, at the one point where acting on a finding means committing on top of what is being published. With `git.auto_close: true` in both the repository's `.planning/config.json` and the user-global config, the ask is skipped and a surviving blocker or high `risk_surface` finding from this branch's own fires is a hard halt instead. Either one alone still gets the publish question. |

> **The loop that was deliberately not built**
>
> Review, revise, review again until it converges. Cadence refuses it
> everywhere: the checker gets one revision, a blocking gate re-arms at most
> once and reports rather than re-triaging, and an adjudicated review grounds its
> findings once and hands off. Convergence loops burn tokens to agree with
> themselves.

---

### 1.3 Out of the loop: milestone, then land

Publishing is not part of the per-phase loop. When the last phase in a milestone
passes its walk, the traceability audit runs before anything is tagged, and the
publish mechanism is always asked rather than assumed.

![The milestone exit: cad-milestone runs cad-audit, which stops everything on FAIL; cad-land halts while a deferred finding is still queued, then forks publishing into four options with no preselected default.](figures/milestone-land.svg)

*One gate stands between finished phases and a published branch, and what comes
after it asks how you want to publish rather than choosing for you.*

---

## 2. The agile path

The agile path takes work from an epic, through a backlog of stories, to planned
sprints, a review, a retrospective and a release. It is supported beside the
old path, with its own commands, and the detail of each step lives in the guide
page linked from it.

Four commands run it. `/cad-agile` adds an epic, and on its first run asks the
setup questions. `/cad-backlog` shows the backlog and orders it. `/cad-next`
takes each next step: refinement, sprint planning, the build, the sprint review
and the retrospective. `/cad-release` ships what was accepted, and runs only when
you decide to; `/cad-next` never starts a release.

| Step | Command | Runs on | Where it stops for you |
|---|---|---|---|
| [Start](guide/agile/start.md) | `/cad-agile` | No branch. | First, on an old-path project whether to switch, or on a 4.5.0 to 4.7.0 agile project whether to convert. Then the setup questions the project hasn't answered, then the epic's name, what it achieves and its rough items. On a protected branch, by default, whether to commit there or on a new branch. |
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

A project is on one path at a time. `/cad-agile` moves an old-path project over
only after its release has landed, and only after asking you. From then on the
old path's commands refuse that project, and only `/cad-why` reads what the old
path left. [Switch or convert a project](guide/agile/switching.md) has the
detail.

---

## 3. The ladder: how hard a subagent thinks

Model is overridable at dispatch time. Reasoning effort is not; it is frozen in
the agent file's own frontmatter. That single constraint is why the ladder
exists as **thirty-five files across seven roles** rather than a parameter:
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

Fourteen keys, two per role: `roles.<role>.model` and `roles.<role>.effort`. The
thirteen-question interview behind `/cad-config --roles` is where a project
answers them for the first six roles, and nothing derives one role's answer from
another's. `cad-mapper` is asked nothing: its two keys apply only while
`planning.code_map` is on.

| Role | Model when the key is unset | Starting rung, by default |
|---|---|---|
| `cad-planner` | your own session's model | `high` |
| `cad-assumptions-analyzer` | your own session's model | `high` |
| `cad-plan-checker` | your own session's model | `low` |
| `cad-executor` | your own session's model | `high` |
| `cad-reviewer` | your own session's model | `medium` |
| `cad-verifier` | your own session's model | `high` |
| `cad-mapper` | your own session's model | `high` |

An unset model key sends no model parameter at all, which is not the same as
naming a default. Any of the five rungs is reachable for any of the seven roles.
The model key is a free string, so a name this host does not accept still
resolves: the parameter is dropped and the string comes back in `warnings[]`,
never a silent redirect of spend. A bundle the resolver cannot assemble at all
returns not-ok, and the caller falls back to the base agent at the session
default rather than dispatching a half-resolved one.

## 4. Who spawns what

Seven routable roles, each with a contract that lives in exactly one place and is
preloaded into every rung file for that role. The fan-out is deliberately
narrow: one planner, not a committee.

![Command to agent map: cad-context spawns one assumptions analyzer, cad-plan spawns one planner and one plan checker, cad-execute spawns one executor per plan, cad-verify spawns one verifier, cad-next's build spawns an executor and a verifier per story, plus a planner and a plan checker when the settings call for them, and the review seam fire spawns one subagent plus any cross-model reviewers, or on the workflow path one reviewer per voice and one checker per voice that raised findings.](figures/spawn-map.svg)

*Thirty-five agent files, seven roles, one contract per role. The rung files are
pointer-only stubs so the behaviour is written down exactly once.*

---

## 5. Review: one function, four triggers

No command embeds its own reviewer loop. There is a single `fire(trigger)`
defined in one place, and every triggered review is a call to it. The two
on-demand reviews, `/cad-decision-review` and `/cad-minimalism-review`, dispatch
`cad-reviewer` themselves.

![The fire(trigger) pipeline: resolve the gate, build the payload, resolve the reviewer set, run every reviewer in one message, combine the findings, then apply the gate's consequence.](figures/review-pipeline.svg)

*Every reviewer, the local fresh-context subagent and each cross-model
provider, returns the same finding shape. At the `adjudicated` gate and at
`/cad-verify`'s fire, and at the `blocking` gate under the default `review.mode`,
every finding is ruled per raising voice before anything merges, and the record
keeps which voice raised which, so each reviewer's hit rate stays countable. With
the `Workflow` tool present, the `adjudicated` gate, `/cad-verify`'s fire and a
`blocking` `risk_surface` fire get one checker agent per raising voice to rule;
otherwise the main session rules. A `deferred` fire rules nothing when it fires:
it queues its findings, and they're ruled at `/cad-land`. An `advisory` review,
the `plan` gate's default, reports its findings as raised and nothing rules them.*

![The review panel: one plan or diff goes to every reviewer in one message, a fresh-context Claude subagent plus any of OpenAI, Gemini, DeepSeek and DeepInfra that the user-global config's review.reviewers names, and the repository's list too when it sets one, and that has a model and a key, each returning the same finding shape. At the blocking and adjudicated gates and at /cad-verify's fire, under review.mode adjudicated, the default, each finding is ruled against the cited code, by one checker agent per raising voice when the Workflow tool is present at the adjudicated gate, /cad-verify's fire or a blocking risk_surface fire, and by the main session otherwise, and the survivors merge with convergence ranked first; an adjudicated gate then hands you a numbered multi-select whose default is none. A deferred fire queues its findings, to be ruled at /cad-land. An advisory review, the plan gate's default, reports its findings as raised and nothing rules them.](figures/review-panel.svg)

*Under the default `review.mode`, the `blocking` and `adjudicated` gates and
`/cad-verify`'s fire rule on every voice before anything merges, and a `deferred`
fire's findings are ruled later, at `/cad-land`. An `advisory` review, the `plan` gate's default, reports its findings as raised.
Only an adjudicated gate asks you to pick, and nothing you did not name is applied.*

### Which trigger fires where, and what it can do to you

| Trigger | Fired by | What gets reviewed | Default gate |
|---|---|---|---|
| `plan` | `/cad-plan`, `/cad-plan-review` on demand, and `/cad-next`'s build per story | the phase plan or the story's plan, before any code | advisory |
| `diff` | `/cad-execute`; on the agile path `/cad-next`'s build per story, or the sprint review when `review.triggers.diff.when` is `phase_end` | the diff for one completed plan or story; at `phase_end`, the whole phase or the sprint's branch | off |
| `risk_surface` | `/cad-execute`, `/cad-debug`, `/cad-task`, `/cad-verify`, `/cad-next`'s build | the matching diff - once per plan on the committed range in `/cad-execute`, once per task in `/cad-task`, once per story range in `/cad-next`, once per staged fix in `/cad-debug` and `/cad-verify` | blocking |
| `phase_diff` | `/cad-execute`, parallel path only | the whole phase, once worktrees merge | off |

In `/cad-next`'s build the `risk_surface` fire is `blocking` whatever
`review.triggers.risk_surface.gate` holds.

> **Two risk detectors, reading different things**
>
> **At plan time**, before any code is written, a floor reads the phase's own
> declared `files:` - their paths and their current bodies, scanned for the
> same anchored constructs the commit-time gate below fires on - and does
> exactly two things on a match: an advisory `plan` review that no config layer
set becomes blocking,
> and the deep-verify pass turns on. It moves no role's model and no role's
> rung. **At plan completion**, `planning.mjs risk-check run` scans
> the plan's whole committed range, and a match or an `inconclusive` answer fires
> `risk_surface` - once, never per commit mid-plan - deciding whether the
> blocking review runs.
> One decides how hard a plan is reviewed, the other decides whether a review
> runs at all, and neither substitutes for the other. A dispatch-time path
> match that judged a file by its NAME - one token put a whole phase on its top
> rung - was cut in
> v2.7.0; what reads the declared files now is a different detector matching
> constructs in their current bodies, with a document contributing its path
> alone.
>
> A match in the resolved `surfaces` set always fires. Nothing drops it first on a judgment that it is
> harmless: whether a gitignored build output or a placeholder in a template is
> safe is the reviewer's call.

---

## 6. Consult is not review

One more agent-shaped thing, deliberately kept outside the loop. A consult is
decision support at a dead end, never delegation. It is offered only when
`review.consult.enabled` is true and a provider has a model at
`review.consult.tier`, so the default config makes no offer. It is always gated
on your approval, triggered by an observable counter rather than by a model deciding it
feels stuck: three failed attempts in `/cad-debug`, a structural stop in
`/cad-execute`, a plan that came back too big. One consult per dead end.

There is no local-subagent consult. A second Claude is not a second opinion.

---

Drawn from Cadence's own `docs/METHOD.md`, `docs/INTERNALS.md`, `cadence-core/config.schema.json`
and the workflow definitions. Some figures draw a gate or rung that is off by
default, and several gates have no config key of their own.
