# Execution and parallelism

These settings control planning, execution and reporting. Some are limits the workflow works within; others report measurements after the work. A setting named a ceiling isn't necessarily an execution cutoff.

For example, to build stories one at a time:

```text
/cadence:cad-config parallelization.enabled=false
```

## Parallel work needs independent stories

Turning parallelization on doesn't force a parallel build. Cadence builds two or more ready stories side by side when they build on nothing unfinished, share no file, touch no repository inside the project, and the host supports the worktrees it needs. Otherwise it says which condition failed and builds them one at a time. [Build the sprint](../agile/build.md#one-at-a-time-or-side-by-side) has the full list.

A plan can name files its story didn't list. They're added to the story when the plan is saved, so two stories that turn out to share one aren't built together.

Planning always needs Claude Code's `Workflow` tool, even for one story.

Claude Code's own `worktree.baseRef` setting has to be `head`. Unset, it starts a worktree from the remote's default branch, which doesn't have your sprint's commits. `/cadence:cad-config` offers to set it and asks which settings file to use, and `/cadence:cad-config worktree.baseRef=head` goes straight there. Disabling worktrees leaves parallel execution unavailable.

Files your `.gitignore` excludes, such as installed dependencies, aren't in a worktree. They reach one only through Claude Code's own `worktree.symlinkDirectories` setting or a `.worktreeinclude` file, and Cadence never writes either. A suite that needs those files fails in a worktree until you set one up.

## Reported limits

`workflow.max_plan_bytes` reports the size of a plan's declared files; exceeding it doesn't itself refuse planning or execution.

## Local commands

`workflow.test_command` and `workflow.lint_command` are user-global only, because a repository shouldn't choose a command that runs on your machine. Without them an agent uses the test, lint and typecheck scripts the project's manifests name.

Set `workflow.test_command` if you can. Two things depend on it: the suite that runs once after stories built side by side are merged, and the suite that tests a sprint's landing when you send part of it back. The landing stops without it.

## Settings

### `workflow.plan_check`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Have another agent check each plan before it's built. A blocker it finds gets one revision and one more check, and if it still stands you decide. This is separate from the plan review.

### `workflow.max_plan_tasks`

**Default:** `8` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Maximum tasks per plan. A story is one plan: a plan over the ceiling holds the story. The sprint's review sends it back, and refinement splits it.

### `workflow.max_plan_bytes`

**Default:** `675000` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

The total size of a story's files above which Cadence says so. It stops nothing.

### `workflow.test_command`

**Default:** `null` · **Type:** string or null · **Scope:** user-global only.

The command that runs the whole suite. `null` leaves an agent to use the project's own test script.

### `workflow.lint_command`

**Default:** `null` · **Type:** string or null · **Scope:** user-global only.

The lint command an agent runs before each commit. `null` uses the project's own lint and typecheck scripts. An error on a line the task changed has to be fixed before the commit, and one anywhere else is reported.

### `workflow.config_menu`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Turn on the `/cadence:cad-config` menu. With it on, no arguments opens six groups of settings, and you can pick a setting by number or say what you want to change in a sentence. With it off, no arguments opens the walk, and a sentence is answered with the command that turns this on. `--walk`, `key=value` and the guided flags work either way.

### `parallelization.enabled`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Allow independent stories to be built concurrently when the worktree and independence checks pass. Otherwise execution remains sequential.

### `parallelization.max_concurrent_agents`

**Default:** `3` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

How many stories are planned or built at once. The reviewers and checkers of those stories run on top of it.

### `parallelization.use_worktrees`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Use separate Git worktrees for parallel writes. Turning this off prevents the parallel path from establishing the isolation it requires.
