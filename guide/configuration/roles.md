# Roles and models

Choose the model and the reasoning effort for each role. You don't need to make every role equally expensive: planning, implementation and review do different jobs.

```text
/cadence:cad-config --global roles.cad-planner.model=opus
/cadence:cad-config roles.cad-planner.effort=xhigh
```

The first line counts in all your projects, and the second only in this one. [How settings resolve](index.md) has the rest.

## Models

`roles.<role>.model` takes `opus`, `sonnet`, `haiku`, `fable` or `session`. `session` is the word for the model your session runs on, and it's the default. A project needs the word when you've set another model for all projects and want your session's in this one.

A model Claude Code doesn't have is refused when you type it. Whether you can use the ones it has still depends on your Claude Code environment. Fable needs 30-day data retention and refuses some security review work, so check that before you give it the reviewer's job.

## Efforts

`roles.<role>.effort` takes `low`, `medium`, `high`, `xhigh` or `max`. It picks an agent file that carries that effort. The effort of an outside reviewer is a separate setting on the [reviews page](reviews.md).

| Role | Job | Default effort |
|---|---|---|
| `cad-planner` | Turn a story into an executable plan. | `high` |
| `cad-plan-checker` | Check a plan against its story before implementation. | `high` |
| `cad-executor` | Implement a plan and run its checks. | `medium` |
| `cad-reviewer` | Review a plan or a diff, and try to prove findings wrong. | `high` |
| `cad-verifier` | Check a built story against its acceptance lines. | `high` |

## Settings

### `roles.cad-planner.model`

**Default:** `session` · **Takes:** `opus`, `sonnet`, `haiku`, `fable` or `session` · **Scope:** one project or all projects.

The model `cad-planner` runs on.

### `roles.cad-planner.effort`

**Default:** `high` · **Takes:** `low`, `medium`, `high`, `xhigh` or `max` · **Scope:** one project or all projects.

How hard `cad-planner` thinks.

### `roles.cad-plan-checker.model`

**Default:** `session` · **Takes:** `opus`, `sonnet`, `haiku`, `fable` or `session` · **Scope:** one project or all projects.

The model `cad-plan-checker` runs on.

### `roles.cad-plan-checker.effort`

**Default:** `high` · **Takes:** `low`, `medium`, `high`, `xhigh` or `max` · **Scope:** one project or all projects.

How hard `cad-plan-checker` thinks.

### `roles.cad-executor.model`

**Default:** `session` · **Takes:** `opus`, `sonnet`, `haiku`, `fable` or `session` · **Scope:** one project or all projects.

The model `cad-executor` runs on.

### `roles.cad-executor.effort`

**Default:** `medium` · **Takes:** `low`, `medium`, `high`, `xhigh` or `max` · **Scope:** one project or all projects.

How hard `cad-executor` thinks.

### `roles.cad-reviewer.model`

**Default:** `session` · **Takes:** `opus`, `sonnet`, `haiku`, `fable` or `session` · **Scope:** one project or all projects.

The model `cad-reviewer` runs on.

### `roles.cad-reviewer.effort`

**Default:** `high` · **Takes:** `low`, `medium`, `high`, `xhigh` or `max` · **Scope:** one project or all projects.

How hard `cad-reviewer` thinks.

### `roles.cad-verifier.model`

**Default:** `session` · **Takes:** `opus`, `sonnet`, `haiku`, `fable` or `session` · **Scope:** one project or all projects.

The model `cad-verifier` runs on.

### `roles.cad-verifier.effort`

**Default:** `high` · **Takes:** `low`, `medium`, `high`, `xhigh` or `max` · **Scope:** one project or all projects.

How hard `cad-verifier` thinks.
