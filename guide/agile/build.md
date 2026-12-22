# Build the sprint

A planned sprint becomes built stories here. This page covers how the runs go, how a story is built and checked, and where it stops for you.

```text
/cadence:cad-next
```

The build runs on the sprint's own branch, `cadence/sprint-<N>`, made from the release's branch. If a merge was left open there, Cadence names the files and ends, and you settle and commit them before running it again.

## The runs

A run either plans stories or builds them. Planning a story and stopping is a normal result: the plan is saved, it's safe to `/clear`, and the next `/cadence:cad-next` builds it.

Cadence works out which stories can be built now: the ready ones that build on nothing unfinished, aren't held, and share no file with each other. When there are two or more it plans them all in one run and builds them together in the next. Otherwise it goes one story at a time. Stories an earlier run left half done are always finished first.

## Plan a story

The planner reads the story, the code it touches, the decisions that apply to it and the project's standing rules. It writes a plan of small tasks, each with a check that can fail.

A plan can need files the story didn't list. They're added to the story when the plan is saved, and you aren't asked.

Two things can look at a plan before it's built:

- **The plan checker,** when `workflow.plan_check` is on. It's off by default. A blocker it finds gets one revision and one more check. If it still stands, you choose to build it anyway or leave the story out.
- **The plan review,** at the gate `review.triggers.plan.gate` sets. The default is `advisory`, which saves the findings and waits for nobody. When a story touches a risky area and you haven't set that gate, its plan review becomes `blocking`.

A plan with more tasks than `workflow.max_plan_tasks`, 8 by default, holds the story so it can be split.

Planning needs Claude Code's `Workflow` tool.

## Build and check a story

An agent builds the story from its plan, one commit for each task. If it finds it needs another file, it adds the file to the story, says why in its report, and goes on. It waits only when another story being built has that file.

What it committed then goes through:

1. **The risk check.** A script scans the commits for the risky areas you picked at setup. A match gets a blocking review, whatever your settings say.
2. **The diff review,** when `review.triggers.diff.gate` is on. It's off by default. With `review.triggers.diff.when` at `phase_end`, the sprint's review does one over the whole sprint instead.
3. **The story check.** Another agent checks each acceptance line by running it or looking at it, and the story is done when all of them pass. A line it can neither run nor look at fails, unless the plan gave it to a named CI job.

A fix that a review asks for is reviewed once more, and [Review findings](../working/reviews.md) describes that.

When a line fails, the story gets one repair of just those lines and is checked again. If it fails a second time the story is held, with the numbers of the lines that failed. The other stories carry on, and the sprint's review is where you decide about it.

**Files nobody committed.** Before it rules anything, the check compares your working tree with how it was when the story started. A file the build made and didn't commit could make a line pass, so one stops the check. Your own changes from before don't. Neither does anything Git ignores. If your editor keeps rewriting a file, commit it, ignore it or move it out of the way.

## One at a time or side by side

Two or more stories are built side by side, each in its own worktree, when all of these hold:

- `parallelization.enabled` and `parallelization.use_worktrees` are on, which they are by default.
- The session has the `Workflow` tool.
- None of the stories touches a repository inside the project, such as a separate `tests/` clone, and none of their plans has to run outside a worktree.
- Claude Code's `worktree.baseRef` is `head`. `/cadence:cad-config` offers to set it, as [Execution and parallelism](../configuration/execution.md) describes.

When one doesn't, Cadence says which and builds them one at a time.

Side by side, each finished story is merged into the sprint's branch and the suite runs once over all of them, using `workflow.test_command` from your own config. If it's red, none of them is done. Cadence makes one repair and runs it again, and if it's still red it asks you about the tests that fail.

If two stories conflict when they merge, Cadence leaves the merge open, names the files and stops. Settle them, commit, and run `/cadence:cad-next` again.

## Where it stops for you

- **The plan can't be carried out.** The agent says what it found and what it would do instead. You approve that, change it or stop the story.
- **Somebody has to look,** or a command would reach outside the repository, or three tries at a check failed, or a package won't install.
- **Tests that were already failing.** When the suite is still red after a repair, the agent lists the tests it thinks were red before it started. You accept them or have them fixed.
- **Another session.** When a story looks like it's still being built somewhere else, Cadence asks, and changes nothing unless you say it isn't.
- **A run that got no further.** A build that's cut off goes on by itself. It asks only when a second try commits nothing new.

## A held story

A held story isn't planned or built while it's held. Cadence says why, and usually the sprint's review sends it back to be split.

When the reason has been settled and there's nothing to split, lift the hold yourself. With `CLAUDE_PLUGIN_ROOT` pointing to your installed Cadence plugin, run this from the project directory:

```sh
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/agile.mjs" story unhold --id <story>
```

A story that had failed its check gets a fresh repair on the next run.

## What the run leaves

The story's commits on the sprint's branch. The records are saved in the database, so there's no commit for them. A story's commits in a repository inside the project stay on the branch that's checked out there.

The report names each story as done, failed or not built, with the reason, any files that were added to it and why, and where its review findings are.

## Next

Run `/cadence:cad-next` again while there's a story to build. When every story is done, or the only ones left are held or wait on a held one, it opens the [sprint's review](review.md).
