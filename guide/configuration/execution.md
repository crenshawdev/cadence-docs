# Execution and parallelism

These settings control planning, execution and reporting. Some are limits the workflow works within; others report measurements after the work. A setting named a ceiling isn't necessarily an execution cutoff.

`/cadence:cad-next` builds one item at a time, one task after another, so most of what's on this page has nothing to set for it. The settings only the old build read are still accepted, and each says below that nothing reads it now.

## Local commands

`workflow.test_command` and `workflow.lint_command` are user-global only, because a repository shouldn't choose a command that runs on your machine. Without them an agent uses the test, lint and typecheck scripts the project's manifests name.

Set `workflow.test_command` if you can. It's the suite an item's builder runs after its last task and after fixes.

## Settings

### `workflow.plan_check`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Nothing reads it now. `/cadence:cad-next` has every plan checked.


### `workflow.max_plan_tasks`

**Default:** `8` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Nothing reads it now. The planner says when a story is too big for one plan.


### `workflow.max_plan_bytes`

**Default:** `675000` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Nothing reads it now.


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

Nothing reads it now.


### `parallelization.max_concurrent_agents`

**Default:** `3` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Nothing reads it now.


### `parallelization.use_worktrees`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

No build uses worktrees now. With this on, `/cadence:cad-config` still looks at Claude Code's `worktree.baseRef` setting.
