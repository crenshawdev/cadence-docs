# How Cadence works, and why

The commands are what you see. This page is about the rules underneath them: what the agents are told to do, what the scripts refuse, and the reason for each. The exact wording lives in the files named under each heading, and those are what runs.

One idea sits under most of it. A check that never happened must not look like a check that passed. The two are easy to confuse, because both leave you with no bad news, so wherever Cadence can't tell, it says so.

## Planning

`skills/cad-planner-contract/SKILL.md`, `database/src/run.rs`

A story comes with acceptance criteria, and the planner's job is tasks that meet them and add nothing. It follows each criterion through the code, so it knows what's already there, what's missing and where a new piece joins an old one. Generated work usually fails at those joints. The pieces all exist and nothing calls them.

Every task says what has to become true, in which files, which existing code to use and how to tell that it's done. No check needs a person.

Anything the story and the code don't settle is a choice, and it's yours, unless it's about a rare case. There the planner's pick counts, when there is one and it isn't about losing work or security. The plan checker adds the choices the planner left out. Code refuses to save the tasks, and so to build, while a choice that's yours has no ruling.

## Building

`skills/cad-executor-contract/SKILL.md`, `database/src/branch.rs`

Each item is built on a branch of its own, so the epic's branch only ever holds finished items. One agent builds the tasks in order, one commit for each.

Before it runs a task's check, it writes down what the check should print. Then it runs it and compares. A surprise counts even when the check passes, because it means something the plan assumed was wrong. Writing the prediction first is what stops a model from deciding afterwards that it expected exactly what it got. The habit comes from Andrej Karpathy's "A Recipe for Training Neural Networks".

The program takes a finished task only when the repositories are on the item's branch and everything is committed. The whole suite runs after the last task, and again after fixes.

It stops after three failed attempts at the same check. It also stops when a package won't install, and never tries a similar name, because the name may be invented, or registered by someone counting on the mistake.

## Review and check

`skills/cad-verifier-contract/SKILL.md`, `skills/cad-reviewer-contract/SKILL.md`, `cadence-core/references/how-to-write-the-code.md`

The plan and the code go through the same steps. Reviewers look. Another agent tries to prove each finding wrong, and one that can't be settled holds. One that holds but would hardly ever happen is dropped, unless it's about losing work or security, or goes against the page on how to write code. What's left is fixed once without asking you, and what's still wrong after that is yours to rule on, one thing at a time. A loop that runs until two models agree mostly buys agreement.

The code is also read once against the page on how to write code, by a reviewer that does nothing else. Code that works can still cost whoever changes it next, and a look for bugs doesn't raise that. What holds up goes to the builder with the rest, and nobody checks whether it was fixed.

The code also gets a check of each acceptance criterion, by running it or looking at it. A criterion passes when the agent has seen it hold, and one that isn't met is never dropped. Code merges the item only when the check was made on exactly the commits and criteria being merged.

The other commands' reviews follow the gates you set:

`cadence-core/references/review-triggers.md`

| Review | Reads | When nobody set a gate |
|---|---|---|
| `plan` | a plan, before any code | `advisory`: reported, and nothing waits |
| `diff` | a task's commits | `off` |
| `risk_surface` | commits that touch a risky area | always `blocking` |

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

Cadence recommends nothing when you choose how to publish, or when work would land on a protected branch.

Everywhere else it asks only when there's more than one possible answer. A question that can go one way isn't a question, so it says what it did instead.

## Records

`cadence-core/references/conventions.md`

Plans, results and decisions are records in a database on your machine, and only scripts save them. A refused call saves nothing. A new session reads them instead of relying on a conversation, which is why you can run `/clear` between steps. Git holds the code and its history, and no record is committed. [State and records](guide/how-it-works/records.md) says where the database is.

`/cad-next` shows what you can start, as code reads it from the database, and you pick. What you've said yes to is saved, so a run that stops partway loses none of it. A spike is the exception: only its answer is saved, so one that stops partway starts over.

## Git

`cadence-core/references/git-guard.md`, `cadence-core/bin/git-guard.mjs`

One change is one commit, with its files staged by name. Two commands publish: `/cad-release`, which publishes a release by itself and goes through a request on GitHub only for now, and `/cad-land`, which publishes everything else the way you pick. A hook also asks before a push that could reach a protected branch. It guards against drift and misses some shapes on purpose. [INTERNALS.md](INTERNALS.md) lists them.

## The prompts are checked too

`cadence-core/bin/self-verify.mjs`

CI reads Cadence's own prompts and docs against its code. A setting, a script call or a file path that doesn't exist fails the build, and so does a prompt that grows past its recorded size, because every byte of it is paid for on every run. This catches what's wrong. It can't catch what's missing, and that still takes a person.
