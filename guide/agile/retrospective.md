# The retrospective

The retrospective looks back at the sprint and turns what you'd change into backlog items.

```text
/cadence:cad-next
```

It comes when a sprint's review has finished. It runs on the release's branch, and asks for the next version first when a release was cut in the meantime.

## The evidence

Cadence first shows what the sprint's records say, and no figure that isn't in them:

- Each story's acceptance lines with how they were ruled, its number of commits and its findings. Advisory findings were never checked, so they're counted apart.
- The stories that went back, and which were held.
- The sprint's own findings, and anything that couldn't be read.

It also lists the lessons of earlier sprints.

## The draft

Cadence drafts three lists: what went well, what could be better, and what to change next. Each change is one change to how the work is done, because it becomes a backlog item. The list can be empty.

When a change looks like a lesson an earlier sprint already had, Cadence asks whether it's the same one:

```text
Is "<the change>" the same lesson as sprint <n>'s "<the earlier line>"? If it is, it becomes a standing rule that every later story is planned and built by.
```

And it asks whether to write the retrospective as shown. Say what to change and you see it again. Nothing is written until you say so, and once it's written it can't be rewritten.

## The write

The retrospective is saved as `.planning/agile/sprints/<N>/retro.json`, and each change joins the bottom of the backlog.

A lesson you confirmed becomes a standing rule when a commit of this sprint shows it. Rules are kept in `.planning/agile/rules.json` and every later plan and build is given them. When no commit shows it, it stays a backlog item, and that doesn't hold up the close.

Then the sprint is closed. Both steps are committed, unless you keep records local.

## A run that stops

The next `/cadence:cad-next` goes on from there and writes nothing twice.

## Next

Cadence goes back to [refinement](backlog.md) or [sprint planning](sprint-planning.md) when there's work for them. A [release](release.md) is cut whenever you decide to.
