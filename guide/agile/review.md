# The sprint review

The sprint review shows what the sprint delivered and asks you whether it's accepted.

```text
/cadence:cad-next
```

It comes once every story is done, or the only ones left are held or wait on a held one.

## The whole sprint's diff review

With `review.triggers.diff.when` at `phase_end`, and the diff gate on, one review reads everything the sprint changed before you see it. A repository inside the project, such as `tests/`, gets a review of its own. At any other setting the build has already reviewed each story, and a sprint review is made only for stories that missed theirs because the setting changed.

Nothing is fixed here. A fix to a finished sprint is a story, so that it's planned, checked and reviewed like the rest.

## What the run shows

- The sprint's number and status, and the done-when lines of the items its stories came from.
- Each story: what it delivers, its status, and each acceptance line with how it was ruled and what the check showed.
- The review findings of each story and of the sprint, each marked as open, fixed or overridden. Findings from an advisory review were never checked, and they're shown as raised.
- Anything that couldn't be read, and why.

## The question

```text
Is sprint <N> accepted, or is something not right? Nothing more is written until you answer.
```

Cadence recommends neither answer. It doesn't ask while the sprint can't be accepted: a story isn't done, or a serious finding of the sprint's own review is still open. Then it names what stands in the way and asks what else isn't right, which can be nothing.

## Accepted

The sprint's branch is merged into the release's branch, and the retrospective is next. The sprint's branch is kept. If the merge renumbers a backlog item, the report says so.

When both branches changed the same lines, Cadence settles the backlog itself, names the files that are left and stops. Settle those, commit, and run `/cadence:cad-next` again. When both changed the same record differently, such as an item's done-when lines, you say which side is right.

## Something isn't right

Say what, in your own words. Then Cadence asks one more question, again with nothing recommended:

```text
Send sprint <N> back, or fix it inside the sprint? Nothing is written until you answer.
```

- **Send it back.** The stories you're satisfied with land on the release's branch, the rest go back to the backlog as ready, and the sprint ends.
- **Fix it inside the sprint.** A fix story is added, and the sprint stays open until it's accepted.

### Send it back

Cadence asks which of the finished stories aren't right. Every story that isn't done goes back too, and so does any that builds on one going back. If a story that would land has a serious finding open in one of its files, you choose: send it back as well, let the finding stand with a reason, or stop.

The commits of the stories that stay are copied, one for one, onto a landing branch made from the release's branch. The suite runs there, with `workflow.test_command` from your own config, and then the branch is merged. The stories that went back wait at the top of the backlog, and the sprint's branch is deleted.

Three things can stop it and ask you:

- **A collision.** The copies and the release's branch changed the same lines. An agent settles it and its work is reviewed, or you do it with the Git commands Cadence prints.
- **A suite that didn't pass.** The result is saved, so a later run asks again and doesn't just try its luck. Run it again, or drop the landing and choose again.
- **New commits on the sprint's branch** that you never saw in review. They're listed, and kept on another branch if you start again.

**Repositories inside the project.** Sending a story back doesn't undo what it committed in a repository such as `tests/`, and landing one doesn't copy it. Those commits stay on the branch they're on there. Cadence lists them by repository and story, so you can take back the ones you don't want.

### Fix it inside the sprint

Cadence drafts the fix from what you said and the findings still open, as one story or a few, and asks you to approve their sizes. The sprint goes back to building. Finished stories aren't reopened, and the next review looks at the whole sprint again.

When the only stories left are held ones, there's nothing to draft. Cadence names them and the command that lifts a hold, and nothing builds until one is lifted.

## A run that stops

The next `/cadence:cad-next` goes on from where it stopped. It doesn't ask again what you've already answered.

## Next

After an accepted or sent-back sprint, the [retrospective](retrospective.md). After a fix inside it, the [build](build.md).
