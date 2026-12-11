# Build the sprint

A planned sprint becomes built stories here. This page takes you through the build: how its runs go, how a story is built and checked, and where it stops.

```text
/cadence:cad-next
```

`/cadence:cad-next` takes the build while a sprint is planned or building. The first build moves a planned sprint to building. Cadence runs on the sprint's own branch and switches to it first if you're elsewhere. If git refuses the switch, Cadence prints what git said and ends. A merge left open on the sprint's branch stops the run before anything is written: Cadence names the unmerged paths and ends.

## The runs

A run that plans a story ends without building it. The plan is checked and reviewed and saved in the story's record, and the next `/cadence:cad-next` builds it. A run that reports a story planned and built nothing is the expected result. Run `/cadence:cad-next` again.

Cadence asks for the stories the sprint can build now. They are the ready stories that build on nothing unfinished, aren't held and share no file with each other. How the run goes from there depends on how they are built, as the section on building them describes.

- **One at a time.** A run plans the next story and ends. The next run builds that story, then plans the story after it and ends, and so on until every story is done.
- **Side by side.** A run plans every story of the set and ends. The next run builds the planned stories together.

A story that is already planned is never planned again, and the sprint's stories are never all planned up front: each is planned just before it is built.

## Plan a story

Cadence plans the story from what it delivers, its acceptance lines and its files. The plan is checked when `workflow.plan_check` is true, and reviewed at the plan review's gate. A plan that comes out over `workflow.max_plan_tasks` holds the story.

A plan can need a file the story's `files` doesn't hold. Cadence prints each file with why and asks once:

- **Add them.** The story takes these files and its plan goes on.
- **Hold the story.** It isn't built, and the sprint's review is where its files are settled.

Nothing is written until you answer.

## Build and check a story

An executor agent builds the story from its plan, on the sprint's branch. After it, the risk review runs over what it committed. A story that touches a risky area you answered at setup gets a blocking risk review whatever your settings say, and it isn't checked while that review refuses.

A diff review fires for each story too, at its own gate and before its check, unless `review.triggers.diff.when` is `phase_end`. Then no story gets one in the build, and the sprint's review runs one over the whole sprint. [Review findings](../working/reviews.md) describes the reviews themselves.

Then the story's acceptance lines are checked, and the story is done when each one passes. When a line fails, the story gets one fix round in the same run: the executor fixes those lines only, and the story is checked again. A story that still fails stays in progress. The run builds nothing more, names the story with its failing lines and ends. The next run takes that story again before any story starts.

## One at a time or side by side

A set of stories is built side by side, each in its own worktree off the sprint branch's head, only when all of these hold:

- The set holds two or more stories, and all of them are ready.
- `parallelization.enabled` and `parallelization.use_worktrees` are both true.
- The session has the `Workflow` tool.
- No story's files reach a nested repository, a git repository inside the project that the project ignores. A worktree holds no ignored clone, so such a story builds in the main tree.
- The host forks a worktree from HEAD.

When one is missing, Cadence prints one line naming it, and the stories are built one at a time in the main tree. A set of one always is.

Side by side, the run before the build plans every story. In the next run Cadence builds them together, merges each story's branch into the sprint's branch one at a time, and runs the suite once. The reviews and checks then run in the main tree, as above. When fewer than two planned stories are left, they are built one at a time.

A merge conflict stops the run. Cadence names the story and the conflicting paths and asks you. It never aborts or settles the merge. Once it is settled, the next `/cadence:cad-next` takes the sprint up again.

## A held story

A held story isn't built. Cadence names it with why, and the sprint's review is where it goes back to be split. When the fix needs no split, such as a file added to its `files` with `story edit`, lift the hold:

```text
agile.mjs story unhold --id <story>
```

The next `/cadence:cad-next` then plans it. When every story left is held or builds on a held one, Cadence says nothing more builds in this sprint and that the sprint's review is next.

## A run that stops

A story a stopped run left in progress or in review is unfinished. The next `/cadence:cad-next` finishes unfinished stories before it starts any new story, and no ready story starts while one waits. If an earlier build of a story never came back, Cadence first asks whether another session is still building it. Unless you say plainly that none is, the run ends with nothing changed.

## What the run leaves

The story's commits on the sprint's branch, and a records commit of the sprint's and the stories' records, unless records are kept local.

The report names the sprint and its branch, and each story of the run as done, failed with its failing lines, or not built with why. A story this run planned is named with its plan checked and reviewed, and its build is what `/cadence:cad-next` does next. Stories left out are named with their reasons. The report ends with what is next.

## Next

Run `/cadence:cad-next` again while a story that isn't held is still to be built. The [sprint's review](review.md) comes once every story is done, and `/cadence:cad-next` takes it.
