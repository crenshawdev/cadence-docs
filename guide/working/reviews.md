# Review findings

A review is a second opinion about a particular plan, change or decision. What it's worth depends on whether its findings survive contact with the code.

## When reviews run

| Review | What it reads | When you haven't set a gate |
|---|---|---|
| Plan | A written plan, before any code. | Advisory, or blocking when the story touches a risky area. |
| Diff | Each story's commits, or the whole sprint's. | Off. |
| Risk | Commits that touch one of the project's risky areas. | Always blocking. |

Claude reviews with a fresh context. Models you've turned on can review the same work beside it, as [Reviews](../configuration/reviews.md) describes.

**Advisory findings haven't been checked.** They're saved as they were raised, and nothing waits for them. Look at them with that in mind.

**At a blocking or adjudicated gate, each one is checked against the code first.** You're told how many were raised and how many stood. The outcome is one of these:

- It stands, at its own severity or a lower one.
- It's refuted, with the code that contradicts it.
- It's suspected: the evidence doesn't settle it. The check that would is named, and it keeps its severity until then.

Two reviewers finding the same thing on their own is worth something. It still gets checked.

## Decide what earns work

At a blocking gate the serious findings that stand are fixed without asking you first. You can say at any point that one may stand, with your reason. At an adjudicated gate you're asked about each serious one, and you pick from the others. None is the first choice there, and nothing is picked for you.

When you decide, look for the behavior it affects, the evidence, and what happens if you leave it. A finding that sounds plausible still needs those.

A fix for a serious finding is reviewed once more. If it still isn't right, you take it from there.

Findings you leave unfixed don't quietly turn into tasks. Cadence asks which ones to file as issues and records the rest as declined. It asks again before a risk finding goes to a public tracker, and it doesn't file one that quotes a secret.

Findings about tests follow the [same completion rule](../testing/scope.md#know-when-to-finish) as the rest of the work. Once the agreed checks pass, another failure somebody can imagine isn't enough to start testing again.

## Ask for a review

| Command | Use it when |
|---|---|
| `/cadence:cad-plan-review <path to a plan>` | You wrote, imported or edited a plan. Only the findings you pick are fixed. |
| `/cadence:cad-decision-review .planning/agile/project.md` | One decision matters enough to have somebody try to prove it wrong. |
| `/cadence:cad-minimalism-review src/` | You want to know what could be deleted. |

A consult is different. It asks another model for ideas when the work is stuck, it's off until you turn it on, and you say yes each time.

If no reviewer could run, Cadence says so and asks what to do. That isn't a clean review.
