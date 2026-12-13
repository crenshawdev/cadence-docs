# The backlog and refinement

An epic leaves rough items in the backlog. This page takes you from there to stories that are ready for a sprint: see and order the backlog, add to it, and refine its top entries.

## See and order the backlog

```text
/cadence:cad-backlog
```

The backlog shows in order, one numbered line per entry, with the top as 1. An entry is an item or a story. An item shows its ID, its name and its epic, or that it is standalone. A story shows its ID, what it delivers, its status, its size and its epic, or that it is standalone.

To change the order, name one entry and one placement:

```text
/cadence:cad-backlog <entry> to top
/cadence:cad-backlog <entry> to <position>
/cadence:cad-backlog <entry> before <entry>
/cadence:cad-backlog <entry> after <entry>
```

A run makes one move, then shows the new order. To take an item out of the order, drop it:

```text
/cadence:cad-backlog drop <item>
```

A drop takes one item, never a story. The dropped item's ID is never used again.

A move or a drop is committed, unless records are kept local, and on a protected branch Cadence asks first, as it does for [the epic's commit](start.md#what-the-run-leaves). Order the backlog through this command and never edit `.planning/agile/backlog.json` by hand.

## Add an item

```text
/cadence:cad-capture <text>
```

On an agile project, your sentence becomes one item at the bottom of the backlog. The old path's todo, seed and note kinds and `--phase` don't apply here. Capturing parks the idea and doesn't start work on it. Move the item up with `/cadence:cad-backlog` when you want it sooner.

## Change an item's done-when lines

```text
/cadence:cad-backlog edit <item> <done-when lines>
```

Name one item, never a story, and its new done-when lines, the whole new list. Cadence writes them to a file and calls `agile.mjs backlog edit --id <item> --payload <file>`, where the file holds `{"done_when": ["...", "..."]}`. Sprint planning copies an item's lines into the sprint, so the same call rewrites that copy in every open sprint that holds one, and an empty list takes the copy out. A closed sprint keeps its copy, the lines it was judged against. Nothing else on the item changes, and the edit is committed as a move is.

## Refine the top entries into stories

```text
/cadence:cad-next
```

`/cadence:cad-next` takes the agile path's next step. It runs refinement when no sprint is open, no story is ready for sprint planning to offer, and the backlog holds work that isn't cut into stories yet. While a sprint is planned, building or in review, it takes that sprint's next step instead.

Refinement runs on the release branch. The first time, Cadence makes that branch from the main branch and switches to it. Then:

1. It says how many entries at the top it will refine and why, and lets you keep that number or give another.
2. It reads each entry and the code it touches, then proposes its stories. Each story carries what it delivers, its acceptance lines, the files it will change, the stories it builds on and a size of S, M or L.
3. When an acceptance line needs a paid model run to check, such as `claude -p` or a live eval run, it says so and how many runs one check takes. Then it asks you to approve the sizes, with every story and its size in the question itself. Nothing is written before you do.
4. A story sized L is split before it is written.
5. The approved stories move to ready and are committed, unless records are kept local. The run ends there.

A story the build held stays ready, with the reason it was held on its record, and sprint planning doesn't offer it. Once its sprint's review sends it back, a later refinement takes it up: it splits the story, or, when only its `files` fell short, adds the missing files and lifts the hold. A hold whose fix needs no split can also be lifted during the sprint, as [Build the sprint](build.md#a-held-story) describes.

## Next

The stories are ready. The next `/cadence:cad-next` plans the sprint, as [sprint planning](sprint-planning.md) describes.
