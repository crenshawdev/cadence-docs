# Plan a sprint

Ready stories become a sprint when you pick them. Cadence suggests a set, and you decide.

```text
/cadence:cad-next
```

`/cadence:cad-next` plans a sprint when none is open and at least one ready story can be planned. It runs on the release's branch, and asks for the version first when no release is open.

## The listing

Cadence lists the ready stories in backlog order, with each one's size, its epic, what it builds on, and what stands in its way. A story can be waiting for something several steps back, and the listing follows the whole chain. When everything waits on a held story, Cadence says which one and how to lift the hold once its reason is settled.

## The suggestion

The suggested set follows two rules:

- Stories that have an epic are all from the same one.
- No story builds on one that's neither done nor in the set.

Its size is the number of S stories and the number of M stories. There's no score, and no limit on how many you take.

## Your pick

Take the suggested set, or name stories by their IDs. A pick that breaks one of the rules, or names a story that isn't listed, is explained and you pick again. Pick none and the run ends with no sprint made.

## What the run leaves

The sprint, in `.planning/agile/sprints/<N>/sprint.json`, with its stories in backlog order and a copy of the done-when lines of the items they came from. It's committed unless you keep records local.

## Next

The [build](build.md) is next, and `/cadence:cad-next` takes it.
