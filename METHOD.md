# How Cadence works under the hood

The `/cad-*` commands are the surface. This document is what runs inside them:
the rules the planner, executor, verifier and reviewers actually follow, and why
each one is written the way it is.

Most of it is not configurable, because most of it is not a preference. A
verification that cannot fail is not a verification whether or not you asked for
one. What follows is the working method, and where in the tree it is enforced.

The short version of every section below: **an absent check must never read as a
passing one.** That single idea shapes the planner's task format, the executor's
commit gate, the verifier's scoring, the review subsystem's degradation
handling, and the tool's lint of its own prose.

---

## Planning works backward from the goal

`skills/cad-planner-contract/SKILL.md`

"What should we build?" produces plausible tasks. "What must be TRUE for the
goal to hold?" produces requirements the tasks have to satisfy. The planner is
required to take the second route, in a fixed order:

1. State the goal, outcome-shaped ("working chat interface"), never task-shaped
   ("build chat components").
2. Derive 3 to 7 observable truths that must hold from the user's perspective.
3. For each truth, derive what must exist.
4. For each artifact, derive what must be connected.
5. Write tasks that create the artifacts *and* the wiring.

Step 4 is the one that earns its place. Artifacts that exist but are never wired
are the most common silent failure in generated code, and the derivation catches
them before a line is written.

Tasks are ordered skeleton-first. The earliest tasks produce a minimal
end-to-end path through every layer the goal touches, stubbed thin but wired and
runnable, and later tasks add depth to a spine that already works. A phase should
have a working skeleton by commit 2 or 3, never a pile of polished but
unconnected parts awaiting a final wiring task. Silent failures live in the
seams; the skeleton makes every seam fail loudly on day one.

Before writing any task the planner must read the actual files it will touch,
never plan from filenames or from memory of similar codebases, and read each file
once rather than re-reading it.

### Every task has exactly three fields

- **Files** — exact paths. `src/auth/login.rs`, never "the auth files".
- **Action** — what must become true, the constraints that bind it, and what to
  avoid with the reason. Directive prose, no code blocks. It names symbols that
  already exist and never invents an identifier, signature or call path for code
  the task has yet to write, because the planner cannot know those.
- **Verify** — how to prove it is done. A command whose output settles it, or an
  observable behavior check. "Running X shows Y", never "X works". This is the
  task's authority: any implementation that satisfies it is authorized.

Atomic means one concern, independently verifiable, leaving the repo
committable. A task whose title needs "and" or a comma to describe it is that
many tasks, and one touching more than about five files is usually two.

If proving a task needs a tool the execution environment does not have, the
planner writes the Verify as a `human-verify` instruction naming the tool and
what to observe. It never writes a command the executor cannot run, because that
turns into a mid-task deferral that later masquerades as a pass.

Under an accepted testing policy (`testing.scope` set), a test that needs a
service the local machine lacks names a required job that runs it in GitHub
Actions instead of a `human-verify`, since every required test runs unattended.
The testing scope, the checks a task adds and where testing stops, is a short
statement inside `Verify:`, with no separate field, table or per-test approval.

### Scope reduction is treated as a defect

Prohibited in task actions: "v1", "simplified", "for now", "placeholder",
"future enhancement", or any phrasing that delivers less than the locked
decision states. There are exactly three legitimate reasons to leave something
out, and each is an explicit `## PHASE TOO BIG` return rather than a silent cut:
the phase cannot be executed well even as several plans, a required detail
exists in no source artifact, or it depends on a phase that has not shipped.

### Decomposition has named axes

When two responsibilities differ on trigger, size, lifecycle, failure-resume,
freshness, or ownership, they get separate tasks or artifacts. This is a nudge to
weigh, not a rule that forces a split: a genuinely single-concern phase stays one
task, and combining responsibilities that share all six axes is correct rather
than lazy.

### The plan is checked before any code exists

`skills/cad-plan-checker-contract/SKILL.md`, opt-in via `workflow.plan_check`

The checker derives the must-be-true statements from the goal *itself, first,
before it is allowed to open the plan*, then checks the plan against its own
derivation rather than against the plan's claims about itself. That ordering is
deliberate: reading the plan first anchors you to its framing.

It checks six dimensions — requirement coverage, task completeness, sequencing,
goal-backward truths, scope sanity, and proportionality, which asks separately
from the goal whether this is the smallest plan that reaches it and whether it
sits inside the `workflow.max_plan_tasks` ceiling — and every finding carries a
severity. A
truth that no task makes true is a BLOCKER. A task that no truth needs is a
WARNING, because that is scope creep. Findings without a severity are invalid
output, and softening a blocker to be agreeable is called out explicitly.

---

## Execution predicts before it runs

`skills/cad-executor-contract/SKILL.md`

For each task: implement, verify, commit. The verification step has a rule that
does most of the work.

**Before running the Verify command, state the exact output you expect.** Then
run it and compare. A surprise result, *even a passing one*, is evidence about
the plan's assumptions: it gets recorded as `[deviation] expected X, observed Y`
and only then acted on. Never rationalize an unexpected result after the fact
into what you "really" expected. "It should work" is not verification.

This is generalized from Andrej Karpathy's "A Recipe for Training Neural
Networks" — make no assumptions, failures are silent, verify, don't trust. There
is no switch for it.

### A deviation is one thing, with a circuit breaker

The executor's authority is the task's Verify. Any implementation that satisfies
it is authorized, so choosing a shape the Action did not picture is ordinary
engineering — not a deviation, and not recorded. Sorting departures by how
architectural they looked was the older rule, and it asked the wrong question:
it let an invented parsing pass through as "trivial" while a plan's guessed
field name became a finding someone had to defend.

So a deviation is exactly one thing: **an acceptance criterion or a locked
decision turned out wrong or unachievable.** The task's Verify, the plan's
`## Must be true when done`, or a CONTEXT `D-NN` says something reality
contradicts. That is rare, and a report carrying a dozen is evidence the plan
was authored above its knowledge.

The executor stops instead of proceeding when the Verify cannot be met as
written, when a locked decision is contradicted, or when meeting it needs a file
outside the plan's lease. Everything else found along the way is either part of
the task or an open item.

Unsure? Stop and ask.

The circuit breaker is three fix attempts per task, then record it as an open
item and move on, or checkpoint if it blocks the task. Thrashing is a failure
mode with a counter, not a judgment call.

### A failed package install is never auto-fixed

If an install fails, the executor does not retry with a similar name and does not
substitute an alternative. A failed install can mean a hallucinated or squatted
package, so it returns a `blocked` checkpoint for a human to verify the package
is legitimate. This is the one deviation class with no inline path at all.

### Commit protocol

Stage the specific files you changed, individually. Never `git add -A`, never
`git add .`. Commit as `{type}({scope}): {description}`, and take a post-commit
glance for unexpected file deletions and for generated files left untracked.

Executors never push, never force-push, never write `STATE.md`, `ROADMAP.md` or
`SUMMARY.md`, and never spawn their own reviewer. A checkpoint means stop: never
fabricate the answer, never guess and proceed.

### Parallelism is offered only when arithmetic proves it safe

`cadence-core/workflows/execute.md`

Sequential is the default. The parallel path opens only when every condition
holds, and the load-bearing one is not a judgment call: the seam intersects the
plans' declared file lists pairwise, and any overlap forces sequential. A plan
that declares no files also forces sequential, because a plan declaring nothing
cannot be proven independent, and a check that could not run forces it too.
Unproven independence is never treated as independence.

Because per-plan reviews each see one plan's diff in isolation, a bug in the
interaction of two merged plans is invisible to them until pre-ship. That is
what the opt-in `phase_diff` trigger exists to catch, and it is parallel-path
only: on the sequential path each diff review already sees a tree holding every
prior plan's work.

### Worktree safety

In parallel mode the executor verifies it is on its assigned branch before every
commit and halts on a mismatch rather than repairing refs itself. `git stash` is
forbidden because the stash is shared across worktrees; so are `git clean`,
blanket `git reset --hard`, and `git restore .`.

---

## Verification climbs four levels

`skills/cad-verifier-contract/SKILL.md`

The core principle is that task completion is not goal achievement. "Create login
handler" is complete the moment the file exists. The goal "users can log in"
needs that handler to be real, reachable, and working.

So every derived truth is checked at four levels:

1. **Exists** — the artifact files are present.
2. **Substantive** — real implementation, not a stub. A stub satisfies existence.
3. **Wired** — reachable from an entry point: registered, imported *and* called,
   route mounted, UI element invoking it. Orphaned code fails here.
4. **Behaves** — for truths hinging on runtime behavior, presence plus wiring is
   not proof. Code can be present and wired and still leak state on exactly the
   path the invariant covers.

Each truth ends as VERIFIED with cited evidence, FAILED with the file and what is
wrong, or UNCERTAIN when only a human can settle it. **UNCERTAIN counts toward
neither side of the score**, so ambiguity can never be laundered into success. A
clean score means every behavior claim rests on behavior actually observed.

The verifier starts from the stance that the goal was NOT achieved until code
evidence proves it, and `SUMMARY.md` is treated as claims to falsify rather than
as evidence. That is why the executor's goal-check paragraph in
`cadence-core/workflows/execute-close.md` requires a `file:line` or command output
behind every concrete claim: an evidenced claim closes the loop, an unevidenced
one is a guess wearing a verdict.

### The failure modes of verification itself are named

The agent carries an explicit "how verifiers go soft" list: trusting SUMMARY
bullets without reading the files, accepting "file exists" as "works", marking
UNCERTAIN when absence is observable (that is FAILED), and letting early passes
buy later truths less scrutiny.

### Anti-pattern scan

On the files the phase touched: debt markers (TODO, FIXME, XXX, HACK,
"placeholder", "not implemented") with no issue reference, empty implementations
and `todo!()`, hardcoded values where data should flow, and log-only handlers.
A match counts as a gap only when it sits on the goal path — test fixtures and
deliberate follow-up markers carrying a ticket reference are not gaps. A
`CADENCE-DEBT` marker is exempt under that same clause: its required ceiling and
trigger fields ARE the reference, and the harvest is what carries it forward.

### Spot-checks are bounded on purpose

Two to four checks, each under about ten seconds, no servers started, no state
mutated, no network. Never run the full suite per truth: prove a test *exists* by
enumeration (`cargo test -- --list`, `pytest --collect-only -q`) and prove one
passes by running it by name. At most one full-suite run per verification.

---

## What counts as test coverage

`cadence-core/workflows/coverage.md`

The whole command turns on one definition:

> **Covered** = there exists a test whose failure would signal that this
> requirement regressed. A test that imports or runs the code but would still
> pass if the behavior were wrong is NOT coverage.

Everything follows from that. The audit reads the assertions rather than counting
test files, because the presence of a test file is not enough. Generated tests
prefer a RED check where feasible, to confirm the test pins the behavior and is
not a tautology. The test kind is chosen from what the code is rather than from a
default, written in the project's own framework and conventions.

A gap that genuinely needs a heavy new dependency gets flagged to you rather than
pulled in silently, the plan is approved before anything is written, and a red
test is never committed as coverage — either the test was miswritten and gets
fixed, or it found a real defect and gets handed to `/cad-debug`.

---

## Review: how a claim earns trust

This is the largest subsystem and the one that most shapes the output quality.

`cadence-core/references/review-triggers.md`

### One procedure, no local reviewer loops

Every second opinion goes through a single procedure, `fire(trigger)`. No skill
embeds its own reviewer loop; that rule lives in
`cadence-core/references/conventions.md`. It is why gates are configurable at all
rather than scattered across twenty workflows.

### Four triggers, four consequences, three combination modes

| Trigger | Fired by | On | Default gate |
|---|---|---|---|
| `plan` | `/cad-plan` | after PLAN.md is written | advisory |
| `diff` | `/cad-execute` | at plan completion | off |
| `risk_surface` | execute, debug, task, verify | on detection match, once per plan or task on the committed range (execute, task), once per staged fix (debug, verify) | blocking |
| `phase_diff` | `/cad-execute` parallel path | after worktree batches merge | off |

Two of the four run out of the box: the plan review, on every plan, and
`risk_surface`, on a detection match. `diff` is off,
because an advisory review gates nothing and the last plan of a phase has no next
dispatch to overlap it with, so it is a wait bought for findings that stop
nothing - `risk_surface` already blocked on that same range. `phase_diff` is off for the other half of the same
argument: its findings files were read by nobody, referenced by no SUMMARY and
no CONTEXT, so the dispatch bought findings that changed nothing. `plan` was cut
to `off` on that same evidence and came back, because the measurement
condemned the gate it had rather than the review: a plan is the cheapest thing
in the pipeline to halt on, no code exists yet, and a gate that stops something
cannot be a findings file nobody reads. It is advisory until a detected risk
surface makes it blocking. Setting
`review.triggers.<t>.gate` writes any of them to any of the five values, and
that is then what fires. `phase_diff` only ever
fires on the parallel path, which most projects never run. The gate (`off`, `advisory`, `deferred`, `blocking`,
`adjudicated`) decides the consequence - at `deferred` the reviewer still runs, what it found is queued and the
run finishes, so the LAND is what stops - `review.mode` (`single`, `panel`, `adjudicated`) decides how multiple
reviewers combine, and where they disagree the gate wins, because it is the stronger signal.

That column is each key's own default in `config.schema.json`, not a row of a
table keyed on something else. There is no project-wide level: a gate is that
default until a config layer writes one, and what a layer writes is what fires,
as long as it is one of the five values above; a typo loses to the default and is
named in the warnings rather than silently disabling a review. One thing moves a
gate after the config is read, and it moves exactly one gate - the plan-time risk
floor below, which makes an advisory `plan` review blocking.

The defaults encode an opinion about where scrutiny pays: heavy before code
exists, heavy before publishing, blocking on risk, merely advisory on an ordinary
diff.

### Reviewers are merged blind

The default reviewer is a fresh-context Claude subagent needing no API key.
Configure an OpenAI, Gemini or DeepSeek key and the identical job runs as a direct
API call. OpenAI and Gemini enforce the output schema server-side; DeepSeek has no
server-side schema, so its adapter injects the schema into the prompt and asserts
the shape of the answer on return.

Every backend returns the same shape:

```
{ findings: [ { file, line, severity: blocker|high|medium|low, claim, failure_scenario } ] }
```

That is a bias control, not a convenience. Because the shape is identical, the
adjudicator merges findings without knowing which reviewer produced which, so a
finding cannot be discounted for having come from the free local reviewer rather
than the expensive external one.

### The reviewer's stance

`skills/cad-reviewer-contract/SKILL.md`

The artifact is handed over to be refuted, not blessed. Assume it is wrong until
the evidence clears it; find the input, state or sequence under which it produces
a wrong result, crashes, corrupts data, or misses its goal.

- A finding must tie to a specific line and a concrete failure. Anything else is
  not a finding.
- **Approach differences are not findings.** Review against the goal, not against
  how you would have written it. This kills the most common way code review
  degrades into taste.
- No severity inflation to seem thorough, and no softening a real blocker to seem
  agreeable.
- An empty result is valid, but only after a genuine attempt to falsify.

### Adjudication inverts the hierarchy

Under `adjudicated`, all reviewers run independently and then each finding is
checked against the cited code: confirm or kill it, drop false positives and
overstatements, and re-rank by grounded severity. One checker agent per
reviewer does that checking, and the main session merges what comes back,
groups findings that share a root cause, runs the triage and owns the record.
When the `Workflow` tool isn't available, the main session does the checking
itself. With the `Workflow` tool there, the checker agents also rule on a
`risk_surface` fire at `blocking` and on `/cad-verify`'s fire, which has no
resolved gate. Either way reviewers critique and something other than the reviewer
grounds the finding, which is the claim this section makes.

The one signal treated as strong is convergence. A defect found independently by
more than one reviewer is high confidence, and that is the entire justification
in this system for paying for more voices.

What survives is not a work order. The survivors are presented as a numbered
list, each with what breaks, why it matters, what is still uncertain and a
recommendation (the review file also holds what triggers it and what proves it,
and the session answers those on request). The session asks which of them to
act on, with none as the default, so the model that just spent four voices on
the artifact does not also get to decide what happens next. One gate ends this way whatever is configured: the fix
list in `/cad-verify`, which has no resolved gate and is always triaged. Three
more end this way wherever their gate resolves adjudicated: the plan review in
`/cad-plan`, advisory by default and blocking under a detected risk surface;
`/cad-execute`'s per-plan diff review, `off` by default; and its
`phase_diff` review, `off` by default. Each of the three is that value until a
config layer writes another. The one exception is the
opt-in unattended close in `/cad-land`, where nothing is acted on at all - it
fires no review of its own, reads only the `risk_surface` findings this branch
already settled, and a surviving blocker or high finding halts the merge
instead of being triaged.

### Decision review rules three ways, and grounds itself

`cadence-core/workflows/decision-review.md`, invoked by `/cad-decision-review`

A single load-bearing decision can be stress-tested on demand. It never
auto-fires: choosing which decision deserves the pass is a human's call, not a
mechanical handoff.

Each objection is ruled `survives`, `partial`, or `refuted`, refusing the binary.
A `refuted` ruling must state the grounding that killed it, so the ruling itself
is falsifiable rather than asserted.

Grounding is mandatory and typed: library and API claims are verified against
documentation rather than training data, live through Context7 when its tools
are available and otherwise against the installed package source, the lockfile
or vendored docs, with every claim no documentation could check named as
unchecked, factual claims are verified against the real repo rather than the
objection's paraphrase, and every run must ground at least one of each kind or
say explicitly that the claim set contained none.

When refutation returns nothing, that requirement does not lapse — it retargets
onto the decision's own load-bearing claims, so a clean pass still rests on
checked facts. A clean pass is never reported as a bare "no findings", because
that reads identically to a review that never ran.

Cost is reported qualitatively, never as a token or dollar figure, because the
runtime does not expose one and a fabricated number is worse than none.

### Risk detection is deliberately calibrated

A match on any of these fires the blocking `risk_surface` trigger: auth and
authorization and sessions, DB schema and migrations, money and billing and
pricing, concurrency and async and locking, destructive operations, secrets and
crypto and keys, public API and wire contracts, and untrusted-input parsing.

It fires once, against the plan's completed commit range, never against a staged
index mid-plan. Halting the executor at each risky commit showed the reviewer a
half-built change and cost a fresh-context re-dispatch per match, whose only job
was writing code no plan task authorized - itself new risk surface, and the next
halt. Blocking on the finished range keeps the gate and drops the loop.

The plan-time floor moves two things and nothing else. It reads
the phase's own declared `files:` before any code is written - the same
anchored construct patterns and whole-path segments the commit-time
`risk_surface` gate fires on, scanned over each declared file's current body
and scoped to the surfaces the project answered, with a document contributing
its path alone and never its prose. A matched phase gets a blocking plan
review and the deep-verify pass, and every role's model and every role's rung
stay exactly where you set them. What a phase is worth reviewing and what a
role is worth dispatching are two questions, and the answer to one no longer
edits the other: moving the spend too is the tax the old floor
died of. This is a different detector reading a different input from the one
that came before it. The dispatch-time detector that read a phase's declared
paths by NAME - one path token in one declared file was enough to put six
roles on their top rung for the rest of the phase - and the eight
`risk.override.<surface>` waivers that existed to lower what it raised, were
both cut in v2.7.0 and stay cut: the eight keys are still retired. It fails
CLOSED - a plan Cadence cannot read raises the floor rather than refusing,
because a scope nobody could read has proved nothing - and withholding the
raise for one surface takes the waiver key inside
`review.triggers.risk_surface` naming that surface, which withholds those two
effects alone and can never disable the blocking review. What these
surfaces also drive, unconditionally, is that same `risk_surface` review:
fired once on the completed commit range, blocking unless that trigger's own
gate key says otherwise, and out of the waiver's reach either way.

A match in the resolved `surfaces` set always fires. Nothing drops it first on a judgment that it is harmless:
whether a gitignored build output or a placeholder in a template is safe is the
reviewer's call, made with the diff in front of it.

### Nothing reviews itself

The executor never stops for a risk surface and never runs its own review: it
writes to the surfaces the project answered, and once it returns the
orchestrator runs `planning.mjs risk-check run` over the plan's committed range
and fires `risk_surface` once on a match or an inconclusive answer. Fresh
context is the point, because a reviewer
that helped write the code has already accepted its assumptions.

### Consult is not review

`cadence-core/references/consult.md`

Review is scheduled critique of an artifact. Consult is reactive help when the
primary model is stuck, and the distinction is enforced by five rules:

1. **Always user-approval-gated.** Review can fire automatically; consult always
   asks, because it spends a second model's tokens on a judgment call.
2. **Decision support, never delegation.** It returns hypotheses and angles; the
   main model grounds each against the real code and the *user* decides.
3. **Triggered by observable state, not self-assessment.** Never "the model feels
   stuck", which is the least reliable signal available — the feature meant to
   fight thrashing would otherwise cause it. It fires on counters the system can
   see, such as `review.consult.attempt_threshold` failed fix attempts.
4. **Bounded.** One consult per dead end unless genuinely new information appears.
5. **Opportunistic.** There is no local-subagent consult, on the stated grounds
   that a second Claude is not a second opinion. With no provider wired the offer
   is simply never made, and the loop is never blocked by its absence.

### What was deliberately not built

Adjudicated review grounds once and hands off. It does **not** iterate
review → revise → review on its own. That convergence loop was considered and cut,
and the restraint is as load-bearing as the feature.

---

## The agile path shares the contracts and changes what runs around them

`cadence-core/workflows/next.md`

The agile path takes work through a backlog, stories cut from it, sprints that
build the stories, and a review, a retrospective and a release that close them.
The sections from here to the next rule say what its commands enforce. They do
not describe a second set of contracts, because the path has none.

**Both paths share the contracts.** The build plans a story under the planner's
rules, dispatches the same `cad-executor` and `cad-verifier`, and fires the same
review triggers that the sections above describe, so none of those rules is
written twice. The agile path's own rules sit around them: what a sprint is
made of, how the next step is chosen, who writes the records, and where a human
decides.

**Only the agile path has these rules:**

- **`/cad-next` takes one step a run.** Each agile workflow ends its run and
  starts no other step, so every step stops with its records written, and the
  next `/cad-next` reads them again.
- **One read-only call names the step.** `cadence-core/bin/agile.mjs` answers
  `step` from the records, the config layers and git, and the run acts on the
  answer and never on its own reading of them. Git says whether an identity is
  set, which is a setup question, and whether a sprint's review has finished,
  from the sprint branch's tip, the sprint's record as that commit holds it and
  whether the release branch holds that tip. An open sprint comes first, the lowest number when
  several are open, and it answers build, review or retrospective by where the
  sprint stands. With none open, a ready story that can be planned answers
  sprint planning, and an item, a backlog story or a ready story that can't be
  planned answers refinement. Otherwise nothing is waiting. A project with a
  setup question unanswered is refused instead, naming each, since no step after
  the setup asks one.
- **A script makes every write to the agile records.** The model edits no agile
  file itself: it hands the script a payload and prints what the answer says.
  A refused call wrote nothing, so a stopped run leaves records that are whole,
  which is the one-writer rule of the State section applied to a longer cast of
  files. `sprint landing-finish` is the exception: it can refuse after its merge
  is made and some stories have moved, and running it again finishes the rest.
- **Each step has a branch.** Refinement, sprint planning and the retrospective
  run on the release branch, which the script makes from main the first time
  and reuses after. The build and the review run on the sprint's branch.

---

## Refinement cuts where something is unknown

`cadence-core/workflows/refine.md`

Refinement turns the entries at the top of the backlog into stories in `ready`,
and the run ends there. The entries it takes are the ones at the top that aren't
ready: items not yet cut into stories, stories still in backlog status, and a
ready story whose `held` reason is not empty. The build held that story and a
sent-back sprint returned it, and sprint planning doesn't offer a held story, so
refinement is the one step that settles it. Before anything is refined the run
says how many entries it will take and why, and asks once, since no number is
fixed in advance.

**A story is cut where something is unknown.** The rule is to cut there, never
to reach a count, and to stop when the next cut would leave a half not worth
accepting. A count would produce stories that deliver nothing alone, and a rule
about unknowns produces stories each of which can be accepted by itself.

**Size is the work held.** A story is S, M or L by the work it holds, never by
hours or days, and L means split. A story sized L is split by the rule before
anything is written.

**Nothing is written before the user approves the sizes.** Every proposed story
is shown with its size and the run asks once, so a size in a record is always
one the user approved.

**A split never cuts a dependency silently.** For a story already in the
backlog that is being split, the run shows its `built_on_by` stories beside the
proposed parts, and the user says which of the new parts each needs. The split
is made with the `rev` of a `story show` taken right before it. When that
record differs from the one the user approved against, the parts are drafted
again and the question is asked again, because a split over a changed story
would cut a dependency nobody saw.

**A held story is settled from its reason, never from the hold alone.** The
`held` reason says why the build stopped it, and what it needs follows from
that:

- One the build found too big is split by the rule above, and the reason says
  where.
- One that needs work no story delivers is split into that work and the story as
  it was, which builds on it.
- One whose `files` fell short with nothing else wrong isn't split: `story edit`
  gives it its whole `files` list with the missing paths added, and
  `story unhold` lifts the hold. It is ready already, so it makes no move.

**A refused call doesn't lose the run.** The stories already written stay, the
run commits what its earlier calls wrote, and the next `/cad-next` picks up the
rest from the top. The commit is `docs: refine the backlog`, unless
`planning.commit_docs` is false.

---

## Sprint planning suggests a set and checks it twice

`cadence-core/workflows/sprint-planning.md`

Sprint planning is the step when a ready story can be planned and no sprint is
open. It lists the ready stories with their sizes, suggests a set and lets the
user pick the sprint, and the run ends at a planned sprint.

**The model reads no story record.** The `sprint ready` listing is all it has,
so a suggestion rests on what the script computed, a dependency problem
included. A story with a dependency problem is left out of the set.

**The suggested set obeys two rules.** The stories that name an epic all name
the same one, and no story builds on one that is neither done nor in the set.
No limit applies to how many stories the set holds.

**A set is checked by the script before anyone sees it.** `sprint ready --set`
refuses a set that breaks either rule, and the run changes the set to meet what
the refusal names and checks again. Nothing is shown as suggested until a set
passes, and when none does the run says why and ends with nothing written. The
check is made a second time on the pick before the sprint is written, whichever
option the user took, so a free pick gets the scrutiny a suggestion got. The
epic written is the one that second answer names, never the suggestion's.

**A set's size is a count.** It is how many S stories and how many M stories the
set holds, with no total and no score, so no figure stands in for how much work
the sprint is.

**The free pick takes only IDs the listing holds.** An ID outside it is named,
the run says it isn't in the listing, and it ends with nothing written. A pick
of zero stories ends the run the same way. Nothing is written until the user
answers, and then `sprint add` makes the sprint and the run commits
`docs: plan sprint N`, unless `planning.commit_docs` is false.

---

## The build runs one wave, and no commit reaches a check unreviewed

`cadence-core/workflows/build.md`

The build is the body of `/cad-next`'s `build` arm. It is handed the sprint's
number, plans, builds and checks each story of one wave, commits the records and
ends. Its steps that a run doesn't always make sit in five section files,
`build-wave.md`, `build-unfinished.md`, `build-plan.md`, `build-review.md` and
`build-check.md`, and each is Read only by the step that sends the run to it.

### One wave a run, from the script's answer

The run switches to the sprint's branch, asks the script for the wave and moves
a planned sprint to building. The model reads no record to pick or group
stories: the answer is all it has. A run builds one wave and starts no second
wave and no review, so what comes next is always the next `/cad-next`, decided
again from the records.

### Planning is per story, and a plan is made once

Each story is planned just before it is built and never the whole sprint up
front, except side by side, where every story of the wave is planned first. A
story the wave lists with `planned: true` was planned, checked and
reviewed by an earlier run, and is never planned again. The run that plans a
story ends without building it, so a host that clears on its own can clear
between the plan and the build. The plan lives in the story's record, written by
the script and never as a PLAN.md, and the next `/cad-next` builds it.

The planner agent plans every story. It writes the plan to a file the run names,
and the script copies that file into the story's record, so the session never
retypes a plan. The story's `size` decides no step: it is only an estimate of the
work, and no step of the build reads it.

A plan over `workflow.max_plan_tasks` holds the story and doesn't split it. A
story is one plan, so nothing is dispatched again to split one, and the sprint's
review is where a held story goes back, for refinement to split. A plan over the
byte ceiling is said and let through.

### Before any code, the plan is checked and reviewed

The plan checker runs for every story when `workflow.plan_check` is true and for
none when it is false, and the plan review fires for every story as its gate
resolves, after the checker. Neither reads a field of the story, so no story
gets less scrutiny for being labelled small. Every change either one causes goes
back through the one script call that writes plans, and the size call runs again
after it, so a plan that a fix pushed over the ceiling is held and not built.

### The range rule ties every commit to a story

Every `cad-executor` dispatch made for a story in the main tree has a
`story range --start` before it and a close after it, whatever the executor
returned. A story built side by side gets no range call at its dispatch: after
its merge, `story range --first` with the pre-wave HEAD and `--last` with its
branch's tip record its range as a pair. The range is kept per repository. The
start's answer lists `repos`, the ignored nested clones the story's `files`
reach, and each gets the same start and close with `--repo <dir>`, where `HEAD`
is the clone's. A close the script refuses leaves the story `in-progress` with its range open, and a story never
moves to `review` on an open range, so no commit made for a story is left out
of its record. The script keeps the start a stopped
build left and drops a start no commit followed, so the run never notes a commit
itself. A close that took in an `unmarked` commit, one whose subject doesn't
carry the story's commit scope, names it and goes on. The commit is named and
not hidden because a sent-back sprint's landing would pick it with the story.

### The risk rule: no commit reaches a check without its risk step

Every dispatch made for a story in the main tree whose close recorded a commit is
followed by the risk step before the story's next check. That covers the build's
dispatch, a continuation, a fix an adjudicated review asked for and the fix
round, so no commit made for a story skips it. The risk review fires on a match
or an inconclusive answer, and it is blocking whatever
`review.triggers.risk_surface.gate` says: this is the one place the build leaves
that setting. The step runs in each repository the story's range holds an entry
for, a clone's with `risk-check run` and `risk-check status` given `--repo <dir>`,
and a story whose risk status still refuses in any of them is not moved to
`review`. The `diff` review follows the same dispatches for every story as its
gate resolves, unless `review.triggers.diff.when` is `phase_end`, which leaves it
to the sprint's review. `review.triggers.diff.gate` is `off` until a config layer
writes another value, and at `off` it fires nothing. A clone's entry gets its own
`diff` fire, over that entry's ends. A build never fires the sprint's review itself.

### Side by side only when every condition holds

A wave builds in worktrees only when all five conditions hold: two or more
stories that are all `ready`, `parallelization.enabled` and
`parallelization.use_worktrees` both true, the `Workflow` tool in the session, no
story whose files reach a nested repository (a worktree holds no ignored clone,
and the wave call marks such a story `main_tree`), and a host that forks a
worktree from HEAD. A missing condition is named in one line, with no question
asked about the host's setting, and the wave builds one at a time in the main
tree. A host answer that could not be read is a missing condition, which is the
rule of the Parallelism section applied here: unproven is never treated as
proven, so the sequential path is always where doubt lands. That section holds
the arithmetic, and this one adds only the conditions the build brings.

### Every built story is checked, and a failure gets one fix round

`cad-verifier` checks every story, and the old path's `workflow.verifier` and the
resolve's `verify` answer are not read here. The run opens no verifier input. It
hands the verifier's result file to the result call exactly as it was written,
and the script records the result and moves the story, because the build's files
hold no move to `done`: the result call is the only way there. An unusable
check, an empty return, a `blocked:` return, a missing file or a refused result
call reads as no pass. The story stays in `review`, the run names it and goes to
the records, and the next wave call answers it first. This is the document's
thesis applied to a story: an absent check never reads as a passing one.

When stories build one at a time, each is checked before the next is planned, so
nothing is built on a story that failed. Side by side, every story of the wave
is planned first, so that ordering does not hold there. A story that fails gets
one fix round in the run that checked it: `cad-executor` once more, under the
range rule and the risk step, with the verifier's lines as the lines to fix and
nothing else. The second result replaces the first. A story that still fails has
no second round, and a wave's run plans and builds no further story. A run that
resumes what an earlier run left works its other stories all the same, and the
next run gives the failed story its round again.

### Stops, resumes and held stories

An open merge on the sprint's branch ends the run before the wave call. It makes
no script call after that test and no records commit, because a commit would
conclude the merge, and an executor dispatched into conflict markers would build
on them.

A held story is never planned again in a build: the wave leaves it out and says
why. It goes back through the sprint's review, whose send-back returns it to the
backlog for refinement, or when its fix needs no split, such as a file `story edit` adds to its `files`, `story unhold` lifts the hold and
the next `/cad-next` plans it. When every story left is held or builds on a held
one, the run says nothing more builds in this sprint and that the review is next.

An answer of `unfinished` holds the stories an earlier run left `in-progress` or
in `review`, and no `ready` story beside them, so none is planned or built until
they are settled. The session that built them is gone, so no start names a base
for what they left, and the ranges in their records do. Each closed range gets
its risk status and the `diff` review it still owes before the story is checked.
An open range, or an `in-progress` story with an empty range and no failed
line, may be a build still running in another session, so the run asks and ends with nothing changed unless
the user says plainly that none is.

### The records go in one commit, made last

The run commits the sprint's folder and the stories folder as
`docs: build sprint <N>`, unless `planning.commit_docs` is false. It is the run's
last commit, made after every story commit and every `story range` call, so no
recorded range holds it. Before it, each story this run started a range for and
never closed gets the close, since an open start would stay under the records
commit and the story's next close would take that commit as its work. A clone's
open range gets the same close with its `--repo`.

---

## The sprint review asks the human once and recommends nothing

`cadence-core/workflows/review.md`

The Review section above covers the reviewers. This one covers the human's
acceptance of a sprint, which is a decision and not a review: the run shows what
the sprint delivered, asks whether it is accepted, and carries out the answer. It
is the body of `/cad-next`'s `review` arm, handed the sprint's number, and every
call runs in the main tree. The run starts on the sprint's branch and switches as
the outcome is carried out: `sprint merge-back` and `sprint landing-finish` run on
the release branch, and `sprint landing-pick` and `sprint landing-suite` on the
landing branch.

### The run asks where the review stands first

Its first call is `sprint standing`, and the run acts on the answer and never on
its own reading of a record, a branch or the landing file. A run that stopped
after the outcome was recorded is taken up from where it stopped: an accepted
sprint whose merge didn't finish is merged without asking again, and a sent-back
sprint whose landing didn't finish goes on from the call the answer names. The
user already chose, so the acceptance isn't asked again. When the answer names
`landing-start`, no landing is under way, whether none was started or one was
dropped, and the run asks again whether to send the sprint back or fix it inside,
and on a send-back which stories go. One rule answers this for both
this call and the `step` call, so `/cad-next` and the review never disagree about
whether a sprint is in review or ready for its retrospective.

### The sprint's diff review fires once, or not at all

With `review.triggers.diff.when` at `phase_end`, one `diff` review fires over the
sprint's branch as its gate resolves, before anything is shown, so what the human
sees already carries it. At `off`, the default of `review.triggers.diff.gate`, it
fires nothing. At any other value of the `when` key, `null` included, the sprint
review fires nothing, because at `per_plan` each story's review was the build's
to fire. The one exception is
a key changed after the build: with `review.triggers.diff.gate` at `deferred`,
`blocking` or `adjudicated`, a done story with commits and no `diff` fire of this
sprint was built at `phase_end` and has no review of its own, so the sprint's
review covers it and says which stories had none. A review that already settled
over the same range is not fired again. Risk reviews are not fired here, since
they stay per story in the build.

The run makes no fix. A blocking fire that fails, or findings the user picks to
fix under `adjudicated`, hold the sprint, and the findings are written to the
sprint's records as a queue member and not as an adjudication record, because
that record refuses a surviving `blocker` or `high` with no fix commit and no fix
commit exists until a fix story is built. A later fire that settles without
holding the sprint rules the earlier members under a `blocking` or `adjudicated`
gate, so a finding a fix story closed
reads as fixed with its commit.

### What is shown comes from one read-only call

The sprint is printed from the answer of `sprint review` alone, and the model
opens no record and works nothing out from the backlog or the story files. A
story with no review record is said to have none, never that it had no findings,
and a record that could not be read is printed as one that could not be read.
This is the document's thesis in the human's view: an absent check must never
read as a passing one.

### The acceptance question is asked once, with no answer recommended

The run puts the question, accepted or something isn't right, once and
recommends neither, as the Review section's triage leaves none as the default: the
model that did the work does not also get to decide what happens next. It
isn't asked when the sprint can't be accepted as it stands: a story isn't done,
or a `blocking` or `adjudicated` gate holds findings, or, under either gate, the
settled review of the range has a record that can't be read. The run names what stands in the way and goes on to what isn't right,
except for the unreadable record, where there is nothing to send back or fix and
the run ends with nothing written until the file is repaired or removed.

**Accepted.** The outcome is recorded and committed on the sprint's branch
(unless `planning.commit_docs` is false), the
run switches to the release branch, and the script merges the sprint's branch
into it. The sprint's branch is not deleted. A merge-back that collides puts no
question to the user: it is settled on the sprint's branch, where the script
supplies the backlog, and the run settles no file itself.

**Something isn't right.** What isn't right is the user's to say in their own
words, and the run takes those words and decides nothing from them. A second
question, with no recommendation again and asked every time, chooses between
sending the sprint back and fixing inside it. No setting, earlier answer or
default answers for the user, even when their words seem to name one. A held
story is named in the question, with what lifts its hold.

### Send it back lands what stays and returns the rest

The user names the stories that aren't right, every story that isn't done goes
back whatever they answer, and the script adds any that build on a named one. A
landing branch takes the picks of the stories that stay, the suite runs on it,
and the finish merges it into the release branch, with the sprint's branch
deleted after. The run moves no story and edits no record itself, since the
finish does both.

Three of the landing's own stops put a question to the user. A pick that collides asks who fixes it, an
agent or the user, and offers no third option such as sending the colliding story
back. An agent's fix gets a `diff` review before the landing goes on, fired as its
gate resolves, so at `off` none fires. A
suite that fails asks whether to run it again or to drop the landing and choose
again between the two ways. A finish that finds the sprint's branch moved since the
landing started asks whether to start the landing again or to stop, with neither
recommended, because the moved commits are ones the user never saw in review.
After a failed suite the run commits nothing on the landing branch and fixes
nothing there, because a correction made there would land outside every story.

### Fix it inside adds a fix story and reopens nothing

The run drafts the fix stories from what the user said and from the findings the
sprint's review holds, each S or M, with work that would be an L proposed as more
than one. A fix story is standalone: it names no epic and comes from no backlog
item. The user approves the sizes before anything is written, so a size in a
record is always one the user approved, and one call writes the whole set and
moves the sprint back to building, which clears its outcome. A run that stops
during it leaves no fix story or all of them. Done stories are not reopened,
edited or moved, and the sprint's done-when lines are not touched.

The run makes no fix itself. A fix is a fix story, built and checked like any
other, so a repair is never made inside the review that found the problem.

---

## The retrospective is written once and promotes only what recurs

`cadence-core/workflows/retrospective.md`

The retrospective is the step when a sprint's review has finished and the sprint
isn't closed. It works on the release branch, since the sprint's branch is merged
or deleted by now. After a switch to it the run asks the `step` call again, and
when the answer isn't the retrospective of this sprint, it says what the answer
is and ends with nothing written.

**The Evidence is the script's.** The run reads it from the `sprint retro` answer
alone: it opens no record and no run-record file, and prints no figure the answer
doesn't hold. The script works the Evidence out and stores it with the write, so
it never rides the payload, and a figure in a retrospective is always one the
script worked out.

**The run reads first, so a retrospective is never written twice.** When an
earlier run wrote it, the run prints what was written, drafts nothing and makes
no write call. The user is told in the question that it is never rewritten, so
the draft they approve is the one that stays.

**The user settles the three sections.** What went well, What could we do better
and Change next are drafted from the Evidence, shown, and nothing is written
until the user says to write them. Each Change next line is one change to how the
work is done, worded to stand alone as a backlog item's name, because each joins
the backlog as an item. No line at all is a valid draft.

**A repeated lesson is a match the user confirms.** The run reads the other
sprints' lessons and may propose that a Change next line repeats one of them,
naming its sprint and position. Every proposed match is asked before anything is
written, and only one the user confirms rides the payload as a link. The model
proposes and never decides that two lessons are the same.

**A linked lesson is promoted to a rule by the script's test.** For each lesson
with a confirmed link the run names a commit of the sprint whose diff shows it,
and `sprint promote` decides. The user isn't asked to confirm the diff, the model
never edits the rules file, and a lesson with no link gets no call. A promotion
the script refuses leaves the lesson a backlog item and never stops the close.

**The sprint closes only after the retrospective is written.** The close call
refuses before that, for an accepted sprint and a sent-back one alike, so a
sprint can't end without having been looked back on. The call looks for the
retrospective file and checks no commit, so the records being committed first is
the workflow's order and not a refusal: it commits them, and then it closes. The
sprint is still in review until the close, which is what lets a stopped run be
taken up by the next `/cad-next`: `step` still answers the retrospective, the
write is skipped, and the commit runs again. Unless `planning.commit_docs` is
false, the records are committed as `docs: retrospective for sprint <N>`, with
the rules file when one exists so a rule lands while the sprint is still in
review. The close is the run's last write, and the closed record is committed
alone. The run starts no refinement and no sprint planning.

---

## The release is the user's decision and ships what was accepted

`cadence-core/workflows/release.md`

**Only the user starts a release.** `/cad-release` is run when they decide to,
and `/cad-next` has no release arm: its answers are refinement, sprint planning,
the build, the review, the retrospective and nothing, so no step the records
chose ever starts a release.

**It ships every story accepted since the last release.** The run shows them by
epic, the stories on no epic last, with the requirements each covers, and then a
requirements report of what shipped and what is still open. Open requirements
stop nothing, and the report says so, because the release ships what was
accepted and the report only says what is left. With no story accepted since the
last release the run says so and asks nothing.

**Every release gets a branch of its own, named for its version.** When no
release is open, the first `/cad-next` step that needs the branch asks for the
next version, `v` then the number, and makes `release/<version>` from main.
Cadence suggests none, so the version is the user's word and no file's, and a
version already tagged is refused, so a released branch never comes back. The
release ships under the branch's version, so the branch, the release's folder
and its tag always agree, and `/cad-release` asks nothing about it.

**The release is made in order, and each call can be finished by the next
run.** The script writes the record, and the run commits it on the release
branch before the merge. Then, with HEAD on main, the release branch is merged
into main, the merge commit is tagged, and the release branch is deleted on its
remote and here and its name cleared, so no release branch is ever reused. A refusal after the write ends the run and says the next `/cad-release`
finishes the release. When `git.protected_branches` names no
main, the run stops before the merge.

**A run that stopped after the write is resumed, never restarted.** The gather
names the version it wrote and the call that comes next, `merge`, `tag` or
`forward`, and the run asks for no version. It commits the record again when it
was never committed, switches to the main the gather names and not one of its
own, and goes on from that call. When the merge is refused `release-changed`,
the release branch changed after the record was cut, so the run switches back,
cuts the record again once and goes on. A second `release-changed` ends the run.

**Nothing is pushed, and no epic is closed.** The release merges and tags
locally and leaves the publish to `/cad-land`, so publishing stays behind the
single sanctioned seam the Git section describes and a release adds no second
route to it.

---

## Nothing silently passes

The thread connecting every subsystem above.

- A reviewer that could not run never silently passes a gate. The gate reports
  that it could not be evaluated and asks.
- A dropped reviewer emits a visible line naming the reason and, for a missing
  key, where to set it.
- An empty reviewer set falls back to the local subagent rather than skipping.
- A verification that cannot fail is not coverage.
- An unevidenced claim in a goal check is a guess, not a verdict.
- A clean decision review reports what it grounded, not "no findings".
- A test file that exists proves nothing; a named test that passes proves one
  thing.

The failure this guards against is the one that looks like success: a check that
did not happen and a check that passed are indistinguishable unless the tool
makes them distinguishable.

---

## Traceability runs both directions

`cadence-core/workflows/audit.md`

Before a milestone ships, every requirement is traced requirement → phase → plan
→ verified, and the joins are computed by the planning seam rather than assembled
by hand. Each break carries a code: `no-phase` and `no-plan` mean nothing was ever
committed to deliver it, which is the silent drop the audit exists to catch;
`unpicked` is that same drop one step earlier, a requirement the milestone
declared that no phase picked up, so it never even reached the traceability
table (the partially-planned state the gate used to be blind to);
`phase-missing` points at a phase not in the roadmap; `not-verified` is expected
mid-cycle and a defect at ship time; `drift` means the two status sources
contradict each other, so the status cannot be trusted until reconciled.

The reverse direction matters too. Plan frontmatter referencing unknown
requirement IDs is reported as an orphan, weighed more lightly than a dropped
requirement because it is scope creep rather than missing work.

---

## Debugging keeps hypotheses, not guesses

`cadence-core/workflows/debug.md`

The investigation lives in a file, so a `/clear` never loses it. The loop:

1. **Hypothesize** — 2 to 5 candidate causes ranked most-likely-first, but tested
   risk-first when a cheap test can eliminate a whole class. Never jump to a fix
   before a cause is confirmed by evidence.
2. **Predict and test** — state what you would observe if the top hypothesis were
   true, then run the *cheapest discriminating check*. One variable at a time.
3. **Record** — append the observation, mark the hypothesis confirmed or refuted,
   and rewrite the state file immediately. This is the clear-survival point.
4. **Branch** — confirmed cause goes to resolve; all-refuted forms the next set
   from what the observations now rule in.

When `memory.backend` is `builtin`, the hypothesize step recalls past deviations
and UAT findings from the project's own history, because hypothesizing is the
judgment moment where past experience should shape the candidate set.

---

## Git is guarded by the harness, not by intentions

`cadence-core/references/git-guard.md`

The protected-branch guard is a PreToolUse hook, enforced by the harness rather
than by a paragraph of instructions the model can rationalize away. Before the
first commit of any task or phase, the guard checks `git.protected_branches` and
applies `git.on_protected`, and base integrity is checked in the same pass so
work cannot drift onto an unrelated line.

What it reads is deliberately small: a command counts when its first word is
`git`, and the verb is the first non-flag word after it. A wrapped or
substituted invocation (`bash -c "git commit"`, `$(git commit)`, `sudo git
commit`) is invisible to it. That is a stated limit, not a gap - v2.2.0 deleted
the 2,251-line reader that tried to close it, because the escape surface behind
a shell is unbounded and the parser could be switched off by its own input.
The guard is a rail against drift, not a boundary against an adversary, and
`cadence-core/references/git-publish.md` rail 3 lists exactly what it misses.

Two decisions are marked in `cadence-core/references/seam-ask-user.md` as
deliberately undefaulted, meaning they are presented with no recommended
option and no reordering toward one: the publish mechanism in `/cad-land`, and
the protected-branch guard when work would land on a protected branch. A nudge
there is a bug, not a convenience.

Work runs on two tiers. A per-milestone integration branch is what parallel
worktree branches merge back into - where a worktree forks FROM is the host's
`worktree.baseRef` setting, which the parallel path requires at `head` -
created at cycle start per `git.auto_branch` and
named by `git.integration_branch` (`milestone` by default, with a `trunk`
escape hatch). After a successful land, `git.on_land_cleanup` returns to the
base branch, pulls, and reaps the merged integration branch.

Everything else is atomic: one conventional commit per task, specific files
staged individually. Publishing flows through a single sanctioned seam, which
exists because a command-string push whitelist was built, defeated four ways by
adversarial review, and then deleted rather than patched. `/cad-land` asks how you
want to publish and does exactly that, with two ways past that ask. If you opted
into the end-to-end `git.auto_close`, the publish chain (PR -> merge -> tag) runs
unattended, asks once, before the tag push, and halts on a surviving blocker or
high `risk_surface` finding; `/cad-milestone`'s own questions come before it.
`/cad-land`'s already-merged arm finishes a request the forge already merged at
the branch tip.

---

## State lives in files, with one writer each

`cadence-core/references/conventions.md`

`STATE.md` is a cursor of four lines plus an optional `Plan:` line, overwritten in place and never appended. The
only correct writer is the seam, which derives the phase name and total from the
roadmap, validates the status against a fixed lifecycle, stamps the date, and
writes atomically. Hand-editing it is out of bounds.

There are no audit logs, no activity tables, and no session narratives, because
git history is the log and views can be derived from it on demand.

Config is read only through the config seam, one call for every key a workflow
needs. A raw file read sees at most one layer and therefore lies about the rest.

---

## The tool checks its own prose

`cadence-core/bin/self-verify.mjs`

CI lints the documentation against the code. Every config key, script
invocation, and file path named in the workflows must actually exist or the build
fails. Agent prose reaching for a tool its frontmatter never declared fails the
build too. A block that claims a set of dispatches is concurrent has to issue
that set in one message, and every sentence in it that ISSUES the set - an
imperative, or the colon that introduces a list - fails the build when it
serializes, hedges on what the host allows, or hands the set out concurrently
without saying "in one message". A sentence that explains the rule, forbids the
serial shape, or describes dispatch already arranged carries the same words in a
different mood, and is left alone.

It also weighs five surface sets against a byte budget in
`cadence-core/bin/weight-budgets.json` - every agent file, every SKILL.md,
every workflow, and every file under `cadence-core/references/` and
`cadence-core/templates/` - and fails when one EXCEEDS its entry. That ratchet
makes prose growth a conscious act rather than a drift: the budget is raised
only when the growth is intentional and accepted, which is a deliberate step
someone has to take rather than a number that quietly rises.

The budget is a CEILING, not an equality. Exactness was tried, and it taxed a
cut at the rate it taxed growth: every prose removal, however obviously good,
turned CI red until its row was re-pinned in the same commit. Growth is the
risk the budget exists to catch, and a surface sitting under its entry is a
surface that got smaller.

The honest limit is worth stating. These checks catch claims that are *wrong*.
They cannot catch a claim that is true but incomplete, and they cannot catch a
missing paragraph. `/cad-docs-verify` checks factual claims against the live
codebase; omissions still need a human.

---

## Where each rule lives

| Practice | Enforced in |
|---|---|
| Goal-backward derivation, skeleton-first ordering | `skills/cad-planner-contract/SKILL.md` |
| Independent derivation before reading the plan | `skills/cad-plan-checker-contract/SKILL.md` |
| Prediction-first verification, the deviation rule | `skills/cad-executor-contract/SKILL.md` |
| Four-level verification, anti-pattern scan | `skills/cad-verifier-contract/SKILL.md` |
| Refute-don't-bless, finding schema | `skills/cad-reviewer-contract/SKILL.md` |
| Gates, adjudication, risk detection | `cadence-core/references/review-triggers.md` |
| Consult rules | `cadence-core/references/consult.md` |
| Coverage definition | `cadence-core/workflows/coverage.md` |
| Traceability and orphan detection | `cadence-core/workflows/audit.md` |
| Scientific-method debugging | `cadence-core/workflows/debug.md` |
| Branch guard and publish seam | `cadence-core/references/git-guard.md` and `cadence-core/references/git-publish.md` |
| State, config, reporting conventions | `cadence-core/references/conventions.md` |
| Prose-against-code lint and byte budgets | `cadence-core/bin/self-verify.mjs` |
| Refinement: the splitting rule, approved sizes, held stories | `cadence-core/workflows/refine.md` |
| Sprint planning: the suggested set and its two checks | `cadence-core/workflows/sprint-planning.md` |
| The build: one wave, the range rule, the risk rule, the story check | `cadence-core/workflows/build.md`, with `build-wave.md`, `build-unfinished.md`, `build-plan.md`, `build-review.md` and `build-check.md` read only by the step that sends the run to them |
| The sprint review: where it stands, the diff review, the one question, send back or fix inside | `cadence-core/workflows/review.md` |
| The retrospective: script-owned Evidence, confirmed lessons, the close | `cadence-core/workflows/retrospective.md` |
| The release: the user's version, the ordered merge and tag, resume | `cadence-core/workflows/release.md` |
