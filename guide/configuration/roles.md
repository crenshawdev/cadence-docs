# Roles and models

Choose the model and starting reasoning effort for each role. You don't need to make every role equally expensive: planning, implementation and review do different jobs.

```text
/cadence:cad-config --roles
```

The interview explains each role before asking what it should use. The first time, its answers go to your own file and hold for every project. After that they're saved for this project only, unless you add `--global`. It ends with one more question, about which risky areas should not make a story's plan review blocking.

## How the choices resolve

For a model, Cadence uses `roles.<role>.model`. If it is unset, Cadence sends no model parameter and the role uses the session's model. An unsupported model name warns and also uses the session's model; it doesn't quietly select a replacement.

The resolver recognizes `opus`, `sonnet`, `haiku` and `fable`. The configuration accepts a string, but a string outside that set isn't dispatched as a model. Availability still depends on your Claude Code environment. Fable needs 30-day data retention and refuses some security review work, so check that before you give it the reviewer's job.

| Role | Job | Default effort |
|---|---|---|
| `cad-planner` | Turn a story into an executable plan. | `high` |
| `cad-executor` | Implement a plan and run its checks. | `high` |
| `cad-reviewer` | Review a plan, diff or decision. | `medium` |
| `cad-verifier` | Check a built story against its acceptance lines. | `high` |
| `cad-plan-checker` | Check a plan against its story before implementation. | `low` |

For effort, the order is `roles.<role>.effort`, then the role's schema default. Setting the key to `null` sends it back to that default, even when your own file holds another answer. To let your own file's answer through again, remove the key with `unset`.

The five effort levels are `low`, `medium`, `high`, `xhigh` and `max`. A role's effort selects an agent file carrying that effort. The effort of an outside reviewer is a separate setting on the [reviews page](reviews.md).

`/cadence:cad-decision-review` and `/cadence:cad-minimalism-review` don't use the reviewer's settings. They run the reviewer at high effort on your session's model.

All settings on this page can be set in either configuration layer. The older per-role model and effort keys are retired; a config that still holds one warns and names its `roles.*` replacement.

## Settings

### `roles.cad-planner.model`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

Model for `cad-planner`. With it unset, use the session model.

### `roles.cad-verifier.model`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

Model for `cad-verifier`. With it unset, use the session model.

### `roles.cad-reviewer.model`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

Model for `cad-reviewer`. With it unset, use the session model.

### `roles.cad-executor.model`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

Model for `cad-executor`. With it unset, use the session model.

### `roles.cad-plan-checker.model`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

Model for `cad-plan-checker`. With it unset, use the session model.

### `roles.cad-planner.effort`

**Default:** `"high"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, `null`.

Starting effort for `cad-planner`. See the resolution order above for `null`.

### `roles.cad-verifier.effort`

**Default:** `"high"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, `null`.

Starting effort for `cad-verifier`. See the resolution order above for `null`.

### `roles.cad-reviewer.effort`

**Default:** `"medium"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, `null`.

Starting effort for `cad-reviewer`. See the resolution order above for `null`.

### `roles.cad-executor.effort`

**Default:** `"high"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, `null`.

Starting effort for `cad-executor`. See the resolution order above for `null`.

### `roles.cad-plan-checker.effort`

**Default:** `"low"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, `null`.

Starting effort for `cad-plan-checker`. See the resolution order above for `null`.

### `model.escalate_on_failure`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

On a second attempt, run the role one effort level above where it starts. Today that covers a plan's revision and its second check. With this off, a second attempt keeps the starting effort.
