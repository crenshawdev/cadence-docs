# Plan a sprint

Ready stories become a sprint when you pick them. Sprint planning suggests a set and you decide, and nothing is written until you do.

```text
/cadence:cad-next
```

`/cadence:cad-next` runs sprint planning when no sprint is open and a ready story can be planned: the story isn't held, and every story it builds on is done or can be planned too. When none can, refinement runs instead. Like refinement, it runs on the release branch, and Cadence switches to it first if you're elsewhere.

## The listing

Cadence lists every ready story that isn't held, in backlog order. Each line gives the story's ID, what it delivers, its size, its epic or that it is standalone, the stories it builds on and any dependency problem it has.

## The suggestion

Cadence marks a suggested set of stories in the listing and says why. The set follows two rules:

- The stories that name an epic all name the same one.
- No story builds on one that is neither done nor in the set.

A story with a dependency problem is left out. The set's size is stated as its count of S stories and its count of M stories, with no total and no score. No limit applies to how many stories a set holds.

## Your pick

Cadence asks once. Take the suggested set, or pick stories by their IDs from the listing. A pick that names an ID the listing doesn't hold writes nothing.

Before the sprint is made, your pick is checked against the same two rules. A pick that breaks one is refused and nothing is written.

## What the run leaves

A planned sprint, recorded under `.planning/agile/sprints/<N>/`, and a commit, unless records are kept local. The run reports the sprint's number, its stories with their sizes and the count of S and M stories, and ends there.

## Next

The [build](build.md) is the next step, and `/cadence:cad-next` takes it.
