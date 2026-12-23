# How Cadence works, and why

The commands are what you see. This page is about the rules underneath them: what the agents are told to do, what the scripts refuse, and the reason for each. The exact wording lives in the files named under each heading, and those are what runs.

One idea sits under most of it. A check that never happened must not look like a check that passed. The two are easy to confuse, because both leave you with no bad news, so wherever Cadence can't tell, it says so.

## Planning

`skills/cad-planner-contract/SKILL.md`, `cadence-core/templates/PLAN.md`

A story comes with acceptance lines, and the planner's job is a plan that meets them. It takes the lines one at a time and follows each through the code: what sets it off, what it passes through, and where the result shows. Along the way it notes what's already there, what's missing, and every place a new piece has to be joined to an old one. Generated work usually fails at those joints. The pieces all exist and nothing calls them. So each joint belongs to a task, and to a check.

The first task or two make the thinnest version that runs from end to end, and the later ones fill it in. The builder is then always working on something that runs.

Every task names its files, says what has to become true, and says how to tell that it's done. That last part carries the weight, because the builder may build the task any way that passes it. It has to be able to fail, so the planner runs it once before returning the plan, and a check that already passes gets rewritten. A task can also name where to start reading, the decisions it carries out, and the existing tests that hold the behavior it changes.

A plan can't quietly deliver less than was decided. "A simple version for now" is work left out without telling anyone. When a story can't be planned whole, the planner says it's too big, and why, and the story goes back to be split.

The plan checker is optional (`workflow.plan_check`). It works out what the story needs before it opens the plan, so it compares the plan with its own answer and not with the plan's account of itself. A blocker gets one revision and one more check. After that it comes to you, because a loop that runs until two models agree mostly buys agreement.

## Building

`skills/cad-executor-contract/SKILL.md`, `cadence-core/workflows/build.md`

A fresh agent builds each story from its plan, one commit for each task.

Before it runs a task's check, it writes down what the check should print. Then it runs it and compares. A surprise counts even when the check passes, because it means something the plan assumed was wrong. Writing the prediction first is what stops a model from deciding afterwards that it expected exactly what it got. The habit comes from Andrej Karpathy's "A Recipe for Training Neural Networks".

Building a task another way than the plan pictured is ordinary work and isn't recorded. A deviation is when the plan itself turns out wrong: a check or a decision says something that's false or impossible. The agent records those, and stops when one changes what the story delivers.

When a task needs a file its story didn't list, the agent adds the file, says why in its report, and carries on. It waits only when another story being built at the same time has that file.

It stops after three failed attempts at the same check. It also stops when a package won't install, and never tries a similar name, because the name may be invented, or registered by someone counting on the mistake.

The whole suite runs once, after the last task. A red suite gets one repair. If it's still red, the agent lists the tests it thinks were already failing, and you decide about those.

Stories with no file in common can be built at the same time, each in its own worktree. Cadence does that only when every condition holds, and says which one didn't when it builds them one at a time instead.

## Checking a story

`skills/cad-verifier-contract/SKILL.md`, `cadence-core/workflows/build-check.md`

Another agent checks the built story against its acceptance lines, by running it or looking at it. It first makes sure it's looking at what was built, with no uncommitted files that could make a line pass. A line passes when the agent has seen it hold. One it can neither run nor look at fails.

The script records the result and moves the story. Nothing else can mark a story done, the agent that built it included.

A story that fails gets one repair and one more check. If it fails again it's held, the stories that don't depend on it carry on, and the sprint's review is where you decide what happens to it.

## Reviews

`cadence-core/references/review-triggers.md`, `skills/cad-reviewer-contract/SKILL.md`

Every automatic review goes through one procedure, whoever does the reviewing.

| Review | Reads | When nobody set a gate |
|---|---|---|
| `plan` | a story's plan, before any code | `advisory`: reported, and nothing waits |
| `diff` | a story's commits, or the whole sprint's | `off` |
| `risk_surface` | commits that touch a risky area | always `blocking` |

A plan is the cheapest place to find a mistake, so that review is on. A story whose files touch a risky area gets a blocking plan review, unless you set that gate yourself.

A finding has to name a line and the failure it causes. A different way of building the same thing isn't a finding.

Under a gate that waits, each finding is checked against the code before you see it, on its own evidence, and a reviewer never rules on its own findings. A finding the evidence can't settle is marked as suspected, with the check that would settle it, and is never played down. Two reviewers raising the same problem independently is worth something, and it still gets checked.

A serious finding ends fixed or overridden by you, with your reason on record. The fix is reviewed once more, and only once.

When a review couldn't run, the gate reports that it has no answer, and asks. It doesn't count as a pass.

### Risky areas

`cadence-core/references/risk-surface.md`

There are eight: logins and permissions, database changes, money, concurrency, destructive operations, secrets, public APIs, and parsing input you don't control. You pick which ones a project watches. A script scans the finished commits, so a range where nothing matched leaves a record too, and a match always gets its review. Whether the match is harmless is the reviewer's call, with the code in front of it.

### Asking a second model

`cadence-core/references/consult.md`

A review criticizes work on a schedule. A consult is help when the work is stuck, and it's off until you turn it on. It's offered after something countable, such as three failed fixes, and never because a model says it feels stuck. You say yes each time, and what comes back is ideas to check. Claude isn't offered as its own second opinion.

## Where you decide

`cadence-core/prompts/review-show.md`, `cadence-core/references/seam-ask-user.md`

Accepting a sprint is your decision, so Cadence shows what it delivered, asks, and recommends nothing. It also recommends nothing when you choose how to publish, or when work would land on a protected branch.

Everywhere else it asks only when there's more than one possible answer. A question that can go one way isn't a question, so it says what it did instead.

Work you send back isn't lost. The stories you're happy with are copied onto the release's branch, tested there and merged, and the rest go back to the backlog.

## Lessons

`cadence-core/prompts/retrospective.md`

After each sprint Cadence shows the evidence and drafts what to change. Each change becomes a backlog item, so it has to compete with the rest of the work. When the same lesson turns up in a second sprint, and you confirm that it's the same one, it becomes a standing rule that every later plan and build is given. Once is an incident.

## Records

`cadence-core/references/conventions.md`

Plans, results and decisions are records in a database on your machine, and only scripts save them. A refused call saves nothing. A new session reads them instead of relying on a conversation, which is why you can run `/clear` between steps. Git holds the code and its history, and no record is committed. [State and records](guide/how-it-works/records.md) says where the database is.

Every `/cad-next` takes one step, which a script names from the records. A run that stops partway is picked up by the next one.

## Git

`cadence-core/references/git-guard.md`, `cadence-core/bin/git-guard.mjs`

One change is one commit, with its files staged by name. Two commands publish: `/cad-land`, which does what you pick, and `/cad-release`, which removes its own merged branch from the remote. A hook also asks before a push that could reach a protected branch. It guards against drift and misses some shapes on purpose. [INTERNALS.md](INTERNALS.md) lists them.

## The prompts are checked too

`cadence-core/bin/self-verify.mjs`

CI reads Cadence's own prompts and docs against its code. A setting, a script call or a file path that doesn't exist fails the build, and so does a prompt that grows past its recorded size, because every byte of it is paid for on every run. This catches what's wrong. It can't catch what's missing, and that still takes a person.
