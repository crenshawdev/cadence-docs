# The backlog and refinement

An epic leaves rough items in the backlog. This page takes you from there to stories that are ready for a sprint.

## See and order the backlog

```text
/cadence:cad-backlog
```

It shows one numbered line for each entry, with the top as 1. An item shows its ID, name and epic. A story also shows its status and size.

To change it, name one change:

```text
/cadence:cad-backlog <entry> to top
/cadence:cad-backlog <entry> to <position>
/cadence:cad-backlog <entry> before <entry>
/cadence:cad-backlog <entry> after <entry>
/cadence:cad-backlog drop <item>
/cadence:cad-backlog edit <item> <done-when lines>
```

Only an item can be dropped or edited, never a story. A dropped item's ID is never used again. An edit replaces all of the item's done-when lines, in the backlog and in any open sprint that has work from that item. A closed sprint keeps the lines it was judged by.

Each change is saved, and the new order is shown.

## Add an item

```text
/cadence:cad-backlog add <text>
```

Your sentence becomes one item at the bottom of the backlog, and the work you were doing goes on.

## Refine the top entries into stories

```text
/cadence:cad-next
```

`/cadence:cad-next` takes the project's next step. It refines when no sprint is open, no ready story can be planned, and the backlog holds something that needs refining: an item that hasn't been cut, or a story that was held or sent back.

Refinement runs on the release's branch. When no release is open, Cadence asks which version is next and makes `release/<version>` from the main branch.

Then it lists the entries that need refining, suggests enough for a sprint, and you pick which to take. It reads the code those touch and proposes stories. Each story says what it delivers and has its own acceptance lines, the files it will change, the stories it builds on, the requirements it delivers and a size of S, M or L. Size is the amount of work, never hours, and anything that comes out as an L is split.

Next you get one question, with all the stories in it. If checking an acceptance line costs money, such as running a model, the question says so and how many runs one check takes. Approve the stories, or say what to change. Nothing is written before you approve. The stories are then saved as ready.

A story that was held comes back here with the reason. One that was too big, or that failed its check twice, is usually split. When what held it has been settled since, the hold is lifted.

## Next

Cadence says what comes next. With ready stories that's usually [sprint planning](sprint-planning.md).
