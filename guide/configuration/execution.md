# Execution and parallelism

These settings control planning, execution and reporting. Some are limits the workflow works within; others report measurements after the work. A setting named a ceiling isn't necessarily an execution cutoff.

For example, to build stories one at a time:

```text
/cadence:cad-config parallelization.enabled=false
```

## Parallel work needs independent stories

Enabling parallelization doesn't force a parallel run. Stories must be independent, with non-overlapping declared files, and the host must support the required worktree behavior. If Cadence can't establish that, it runs sequentially. `/cadence:cad-next` builds a sprint's wave of stories side by side under two more conditions: the wave holds two or more ready stories, and no story's files reach a nested repository.

The host's `worktree.baseRef` setting must resolve to `head` for this path. It belongs in Claude Code's settings, outside Cadence's schema. `/cadence:cad-config` offers to configure it when worktrees are enabled and asks which settings file to update. Disabling worktrees leaves parallel execution unavailable.

Files your `.gitignore` excludes, such as installed dependencies, aren't in a worktree. They reach one only through Claude Code's own `worktree.symlinkDirectories` setting or a `.worktreeinclude` file, and Cadence never writes either. A suite that needs those files fails in a worktree until you set one up.

## Reported limits

`workflow.max_plan_bytes` reports the size of a plan's declared files; exceeding it doesn't itself refuse planning or execution.

## Local commands

`workflow.test_command` and `workflow.lint_command` are user-global only. Repository values are ignored. When no override is configured, the workflows use their documented project-manifest detection or fallback. The lint override covers lint, not a separately configurable typecheck command.

## Settings

### `workflow.plan_check`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Add the optional plan-checker pass before implementation. This is separate from the standing plan-review trigger.

### `workflow.max_plan_tasks`

**Default:** `8` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Maximum tasks per plan. A story is one plan: a plan over the ceiling holds the story, and the sprint review is where it's split.

### `workflow.max_plan_bytes`

**Default:** `675000` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Reporting threshold for the summed on-disk sizes of a single plan's declared files. A crossing is reported by plan-size; it does not block dispatch or execution.

### `workflow.test_command`

**Default:** `null` · **Type:** string or null · **Scope:** user-global only.

Override the local test command. `null` means no override; the executor and verifier use their project-manifest fallback. Set this in the user-global layer.

### `workflow.lint_command`

**Default:** `null` · **Type:** string or null · **Scope:** user-global only.

Override the executor's pre-commit lint command. With no override, command detection reads the project manifests. There is no companion typecheck setting.

### `workflow.config_menu`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Turn on the new `/cadence:cad-config` menu. With it on, no arguments opens six groups of settings, and you can pick a setting by number or say what you want to change in a sentence. Each change is previewed and written only after you say yes. With it off, no arguments opens the full walk as it did before the menu, and a sentence is answered with the command that turns this on. `--walk`, `key=value` and the guided flags work either way.

### `parallelization.enabled`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Allow independent stories to be built concurrently when the worktree and independence checks pass. Otherwise execution remains sequential.

### `parallelization.max_concurrent_agents`

**Default:** `3` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Maximum simultaneous agents for parallel execution.

### `parallelization.use_worktrees`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Use separate Git worktrees for parallel writes. Turning this off prevents the parallel path from establishing the isolation it requires.
