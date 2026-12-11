# The sprint review

The sprint review shows what the sprint delivered and asks you whether it is accepted. This page takes you through what the run shows, what it asks and the three ways a review ends.

```text
/cadence:cad-next
```

`/cadence:cad-next` takes the review once every story that can be built is done. That includes a sprint whose only stories left are held or build on a held one. The run is on the sprint's branch and switches to it first if you're elsewhere. It moves a building sprint to in-review, once.

With `review.triggers.diff.when` at `phase_end`, one diff review runs over the sprint's branch first, before anything is shown. At any other value the build already reviewed each story, and nothing runs here, unless a setting changed after the build and left a done story with commits and no diff review of this sprint, with the gate at `deferred`, `blocking` or `adjudicated`. Then the run fires one over the whole sprint, as at `phase_end`, and says which stories had none. The risk reviews stay with each story's build. [Review findings](../working/reviews.md) describes the reviews themselves. Under a `blocking` gate a failing review holds the sprint, and under an `adjudicated` gate so do the findings you pick to fix. The run makes no fix itself: a fix is a fix story, as the section on fixing inside the sprint describes.

## What the run shows

Before it asks, Cadence prints the sprint from its records:

- The sprint's number, its status and its review outcome.
- The done-when lines, each under the backlog item it belongs to.
- Each story with what it delivers and its status. Under it come its acceptance lines, each with its ruling and what its check showed, and its hold reason when it is held.
- The stories that aren't done, named together as what the sprint doesn't deliver as it stands.
- The review findings of each story and of the sprint, each with its file and line, its severity, its claim and its mark. A finding a fix closed reads fixed, with the commit that closed it. A finding the sprint's review holds reads deferred and is printed as open. An advisory review's findings are printed as raised and not ruled on. A review that ran with no recorded outcome is printed as one that ran and was never settled. A story with no review record is said to have none, never that it had no findings.

## The question

Cadence asks once, with no answer recommended:

```text
Review: Is sprint <N> accepted, or is something not right? Nothing more is written until you answer.
```

- **Accepted.** The sprint is what you wanted.
- **Something isn't right.** You'll say what.

The question isn't asked when the sprint can't be accepted as it stands. That is the case when any story isn't done, and when the sprint's diff review holds findings under a `blocking` or `adjudicated` gate. Cadence names the stories or findings, says sprint N can't be accepted while they stand, and goes to "Something isn't right". Under a `blocking` or `adjudicated` gate, when the sprint's diff review settled but its record can't be read, Cadence names the file, says the sprint can't be accepted yet and ends with nothing written. Repair or remove the file, and the next run fires the review again. At `deferred`, `advisory` and `off` the question is still asked.

## Accepted

Cadence records the outcome and commits it on the sprint's branch as `docs: review sprint <N>`, unless records are kept local. It switches to the release branch and merges the sprint's branch into it. The sprint's branch is not deleted. The run reports the sprint, the release branch and the merge commit, names any backlog item the merge renumbered as `BL-<old> is now BL-<new>`, and says the retrospective is next.

When the merge collides with the release branch, the run asks nothing. It switches back to the sprint's branch and brings the release branch in. It settles the backlog itself and stages it, so don't edit the backlog. It names the files that are left. Settle them, stage them and run `git commit`, and `/cadence:cad-next` takes the sprint up again.

## Something isn't right

You say what isn't right in your own words, and Cadence decides nothing from them. It then asks once, with no answer recommended, every time:

```text
Not right: Send sprint <N> back, or fix it inside the sprint? Nothing is written until you answer.
```

- **Send it back.** The stories you're satisfied with land on the release branch, the rest return to the backlog as ready, and the sprint ends.
- **Fix it inside the sprint.** A fix story is added, and the sprint stays open until it's accepted.

A held story is named in this question: it can't be built in this sprint while it is held, `agile.mjs story unhold --id <story>` lifts a hold whose fix needs no split once that fix is made, and only a send-back takes it out of the sprint. Both options are still offered.

### Send it back

Cadence asks which stories aren't right, by their IDs from what it showed. Every story that isn't done goes back whatever you answer, and so does any story that builds on one you named. An ID the sprint doesn't list is named back to you and asked for again, and nothing is written until the list stands.

Cadence records the outcome, commits it as `docs: review sprint <N>` unless records are kept local, and lands the stories that stay on a landing branch. It runs the suite there, merges the landing branch into the release branch and commits the records as `docs: send sprint <N> back`, unless records are kept local. The suite is the command `workflow.test_command` names, which only your user-global config can set and which has no default. While it's unset, the landing stops before the suite runs, and once you set it `/cadence:cad-next` takes the landing up. The report names the stories that landed and the merge commit, and the stories that went back, which wait at the top of the backlog as ready. A held story is named as held, and refinement is where its hold is settled. The sprint's branch is deleted, and the sprint stays in review as sent back.

Two things can stop the landing, and each puts one question to you:

- **A collision.** The landing's picks and the release branch both changed the same lines. Cadence prints the files and asks who fixes it. An agent cherry-picks the picks, settles those files and commits, and its fix is reviewed before the landing goes on in the same run. Or you fix it, and Cadence prints the git lines that redo the picks by hand. When you fix it, or when the agent's run ends on a pick left open, a review that holds the landing or a refusal, `/cadence:cad-next` takes the landing up once it is settled.
- **A failed suite.** Cadence prints the end of the suite's output and asks whether to run the suite again or drop the landing. Dropping it removes the landing branch and asks you to choose again between sending stories back and fixing inside the sprint.

When the release branch or the sprint's branch changed under the landing, Cadence drops it and starts it again. A sprint's branch that gained commits you never saw in review is asked about first, with "Start again" and "Stop".

### Fix it inside the sprint

Cadence drafts a fix story from what you said and from the findings the sprint's diff review holds. It shows each story with what it delivers, its acceptance lines, its files, the stories it builds on and a size of S or M. Work that would be L is proposed as more than one story. A fix story is standalone: it names no epic. Cadence asks once whether to write the stories at those sizes or change them, and nothing is written until you approve.

On approval the sprint goes back to building with the fix stories last, and its outcome is cleared. Done stories aren't reopened. The records are committed as `docs: review sprint <N>`, unless records are kept local. The sprint stays open until it is accepted, and the build is the next step.

## A run that stops

A run that stops partway is taken up by the next `/cadence:cad-next` from where it stopped. A sprint accepted whose merge didn't finish is merged without asking again, and a sent-back sprint whose landing didn't finish goes on from its next landing step without asking which choice again, unless its landing was dropped or never started, which asks both choices again. A sprint whose review has finished is told so, and the run ends.

## Next

`/cadence:cad-next` takes the next step, and which step it is depends on how the review ended:

- **Accepted** or **sent back**: the [retrospective](retrospective.md).
- **Fixed inside**: the [build](build.md). The sprint comes to its review again once its fix stories are done.
