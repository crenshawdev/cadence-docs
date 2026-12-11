# The retrospective

The retrospective looks back at the sprint and turns what you'd change into backlog items. This page takes you through what Cadence shows, what it drafts, what it asks and what it writes.

```text
/cadence:cad-next
```

`/cadence:cad-next` takes the retrospective when a sprint's review has finished and the sprint isn't closed. It runs on the release branch, because the sprint's branch is merged or deleted by now, and Cadence switches to the release branch first if you're elsewhere.

## The evidence

Before it drafts anything, Cadence shows the evidence it worked out from the sprint's records. It prints no figure the records don't hold.

- Each story's acceptance lines with their rulings and what each check showed, its marks, its commit count and its findings.
- The stories that went back and the stories that were held, when the sprint was sent back.
- The sprint's own findings, and anything that couldn't be read.
- The dispatch figures, with what the records say when a run record is absent, capped, rotated or cut.

It also shows the lessons of earlier sprints' retrospectives, each with its sprint, its position and its line.

## The draft

Cadence drafts three sections from the evidence:

- **What went well.** A list of lines.
- **What could we do better.** A list of lines.
- **Change next.** Each line is one change to how the work is done, worded to stand alone as a backlog item's name. A draft with no Change next line is a valid draft.

For each Change next line, Cadence proposes which earlier lesson the line repeats, naming that lesson's sprint and position, or proposes none. You confirm or decline each match, one yes or no for each, and only a confirmed match counts.

## The question

Cadence shows the draft with its proposed matches and asks once:

```text
Retrospective: Write the retrospective as shown? Its Change next lines join the backlog as items, and it is never rewritten.
```

- **Write it as shown.** Cadence writes the retrospective and its items. This option is the recommended one.
- **Change.** You say what to change. Cadence applies it, shows the draft again and asks the same question.

Nothing is written until you say to write it. A written retrospective is never rewritten: a run that finds one already written prints it, says an earlier run wrote it, and drafts nothing and asks nothing.

## The write

Each Change next line joins the backlog as an item. The run prints each item it made with its ID.

A lesson you confirmed as a repeat is then promoted to a rule when a commit of the sprint shows it. Cadence names the commit, and the script's own test decides whether the lesson is promoted, so you aren't asked to confirm the diff. Rules are kept in `.planning/agile/rules.json`. When no commit of the sprint shows the lesson, or the promotion is refused, the lesson stays a backlog item. A refused promotion never stops the close.

## What the run leaves

The backlog, the sprint's retrospective and any rule it promoted are committed on the release branch, unless records are kept local. Cadence then closes the sprint and commits its closed record the same way.

The run reports the sprint's number, that it is closed, the items the Change next lines became with their IDs, the rules promoted, and the lessons whose promotion was refused or had no commit to cite. It ends there, and starts no refinement and no sprint planning.

A run that stops partway is taken up by the next `/cadence:cad-next`, which writes nothing a second time. It skips the write, finishes the commit and closes the sprint.

## Next

The next `/cadence:cad-next` goes back to [refinement](backlog.md) or to [sprint planning](sprint-planning.md).

A release is cut whenever you decide to, with `/cadence:cad-release`, as the [release page](release.md) describes.
