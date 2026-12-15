# Build the sprint

A planned sprint becomes built stories here. This page takes you through the build: how its runs go, how a story is built and checked, and where it stops.

```text
/cadence:cad-next
```

`/cadence:cad-next` takes the build while a sprint is planned or building. The first build moves a planned sprint to building. Cadence runs on the sprint's own branch and switches to it first if you're elsewhere. If git refuses the switch, Cadence prints what git said and ends. A merge left open on the sprint's branch stops the run before anything is written: Cadence names the unmerged paths and ends.

## The runs

A run that plans a story ends without building it. The plan is saved in the story's record, and the next `/cadence:cad-next` builds it. A run that reports a story planned and built nothing is the expected result. Run `/cadence:cad-next` again.

Cadence asks for the stories the sprint can build now. They are the ready stories that build on nothing unfinished, aren't held and share no file with each other. How the run goes from there depends on how they are built, as the section on building them describes.

- **One at a time.** A run plans the next story and ends. The next run builds that story, then plans the next story of the set and ends, and so on until every story is done. When the next story builds on the one just built or shares a file with it, it isn't in that set: the run ends once the build is checked, and the run after it plans that story.
- **Side by side.** A run plans every story of the set and ends. The next run builds the planned stories together.

A story that is already planned is never planned again, and the sprint's stories are never all planned up front: each is planned just before it is built.

## Plan a story

The planner agent plans the story from what it delivers, its acceptance lines and its files. The plan is checked when `workflow.plan_check` is true, which it isn't by default, and reviewed at the plan review's gate, `review.triggers.plan.gate`. Its default, `advisory`, fires the review and doesn't wait for it. A plan that comes out over `workflow.max_plan_tasks` holds the story.

Every story's planning runs as one workflow, `cadence:plan-wave`, whether the stories are planned side by side or one at a time: the planner, the plan written into the story's record and sized, the executor's brief checked with one revision if it's refused, the checker with one revision and a narrowed re-check on a blocker, and the plan review. The session makes one call to start it and one to read where each story stands. A story comes back to the session only when it needs you or a step the workflow doesn't take: files to add, a plan too big or over the task ceiling, a blocker still standing after the re-check, a plan review gate other than `advisory` with the Claude reviewer alone, or an agent that returned nothing usable. Once you settle it, that story goes back into the workflow from the step that follows. Planning needs the `Workflow` tool, and without it no story is planned.

A plan can need a file the story's `files` doesn't hold. Cadence adds each file to the story's `files`, prints one line naming the files and why, and the plan goes on. The story is held only when that edit is refused. When an added file is already in another story of the same wave, the story planned later in sprint order waits for a later wave.

## Build and check a story

An executor agent builds the story from its plan, on the sprint's branch. After every executor dispatch, a risk check runs over what that dispatch committed, and a risk review fires only when the check finds a risky area you answered at setup or can't rule one out. A story that touches a risky area you answered at setup gets a blocking risk review whatever your settings say, and it isn't checked while that review refuses.

Each story can get a diff review too, before its check, at the diff review's gate, `review.triggers.diff.gate`. Its default, `off`, fires nothing, so by default no story gets one. When `review.triggers.diff.when` is `phase_end`, no story gets one in the build, and the sprint's review runs one over the whole sprint instead, at the same gate, so `off` fires nothing there either. [Review findings](../working/reviews.md) describes the reviews themselves.

Then the story's acceptance lines are checked, and the story is done when each one passes. When a line fails, the story gets one fix round in the same run: the executor fixes those lines only, and the story is checked again. A story that still fails stays in progress. The run builds nothing more, names the story with its failing lines and ends. The next run takes that story again before any story starts.

Before it rules any line, the check looks at the working tree outside `.planning/`. A changed tracked file or an untracked file git doesn't ignore stops it, since a file the executor made and never committed could make a line pass. Your own work doesn't stop it: when a story moves to in progress, Cadence records what was already changed or untracked there, and the check passes a path that is still as it was then. That record lives in git's own folder, in `cadence/<story>-tree.snapshot` under `git rev-parse --git-common-dir`, so every worktree of the repository reads it and it never gets committed. It's taken once: a resumed build keeps the first one. With no record, every change outside `.planning/` stops the check. A path the build changed, or one that appeared after it started, still stops it. So does a file your editor keeps rewriting, such as one under `.idea/`. Commit it, ignore it or move it out of the way.

## One at a time or side by side

A set of stories is built side by side, each in its own worktree off the sprint branch's head, only when all of these hold:

- The set holds two or more stories, and all of them are ready.
- `parallelization.enabled` and `parallelization.use_worktrees` are both true.
- The session has the `Workflow` tool.
- No story's files reach a nested repository, a git repository inside the project that the project ignores. A worktree holds no ignored clone, so such a story builds in the main tree.
- No story's plan sets `main_tree: true`. The planner and the plan reviewer are told whether the story builds in a worktree, where a command that leaves it or a write into the main checkout is refused, and the planner sets the field only when a task truly must work outside the worktree.
- Claude Code's `worktree.baseRef` setting is `head`, so the host forks each worktree from HEAD. Unset, it means `fresh`, which doesn't count. `/cadence:cad-config` offers to set it, as [Execution and parallelism](../configuration/execution.md) describes.

When one is missing, Cadence prints one line naming it, and the stories are built one at a time in the main tree. A set of one always is.

Side by side, the run before the build plans every story. In the next run one workflow builds them together, merges each story's branch into the sprint's branch one at a time, runs the suite once, and runs each story's risk check, advisory review and check in the main tree, as above. A story that needs you, or a review gate other than advisory, comes back to the session and goes on from there one step at a time. When fewer than two planned stories are left, they are built one at a time.

A merge conflict stops the run. Cadence names the story and the conflicting paths and asks you. It never aborts or settles the merge. Once it is settled, the next `/cadence:cad-next` takes the sprint up again.

## A held story

A held story isn't built. Cadence names it with why, and the sprint's review is where it goes back to be split. When the fix needs no split, such as a file its `files` lacks, give the story its whole `files` list with that file added, then lift the hold. With `CLAUDE_PLUGIN_ROOT` pointing to your installed Cadence plugin, run from the project directory:

```sh
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/agile.mjs" story edit --id <story> --payload <file>
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/agile.mjs" story unhold --id <story>
```

`<file>` is a JSON file holding one object, such as `{"files": ["src/app.mjs", "src/app.test.mjs"]}`. Its `files` list replaces the story's whole list.

The next `/cadence:cad-next` then plans it. When every story left is held or builds on a held one, Cadence says nothing more builds in this sprint and that the sprint's review is next.

## A run that stops

A story a stopped run left in progress or in review is unfinished. The next `/cadence:cad-next` finishes unfinished stories before it starts any new story, and no ready story starts while one waits. If an earlier build of a story never came back, Cadence first asks whether another session is still building it. Unless you say plainly that none is, the run ends with nothing changed. A finished story's diff review isn't run again over a range it already covered: the review's file in the story's records folder is named by that range, and Cadence looks for it first.

## What the run leaves

The story's commits on the sprint's branch, and a records commit of the sprint's and the stories' records, unless records are kept local.

The report names the sprint and its branch, and each story of the run as done, failed with its failing lines, or not built with why. A story this run planned is named with its plan saved, and its build is what `/cadence:cad-next` does next. Stories left out are named with their reasons. The report ends with what is next.

## Next

Run `/cadence:cad-next` again while a story that isn't held is still to be built. The [sprint's review](review.md) comes once every story is done, held or builds on a held one, and `/cadence:cad-next` takes it.
