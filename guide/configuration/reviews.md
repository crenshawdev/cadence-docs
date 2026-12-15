# Reviews

Two choices shape a review: who does it, and what happens to what it finds.

```text
/cadence:cad-config --review
```

That looks for models from OpenAI, Gemini, DeepSeek and DeepInfra, using the keys on your machine, and helps you pick one for each tier. Without any of them, a Claude agent with a fresh context does the reviewing and needs no key.

## Outside reviewers

An outside model is sent the plan, the changes or the document it reviews, with the files it's checked against. [Permissions and data](../reference/permissions.md#what-an-outside-model-is-sent) lists exactly what. Because of that, two lists have to name it: the one in force for the project, and the one in your own file. A repository can leave one out, and it can't add one. A project with no list of its own uses yours, so adding a model to your file lets it review there too.

It also needs a model at the tier the review asks for, and a key. One that lacks either is dropped with a line saying why. When none is left, Claude reviews alone.

Put model names and the path of the key file in your settings, never a key. Keys come from the environment first, then from `~/.config/cadence/providers.env`, or the file `review.key_file` names. It has one `NAME=value` on a line.

Tiers and efforts under `review.triggers` are for outside models. Claude's reviewer uses its [role settings](roles.md). Some models don't take an effort, and Cadence leaves it out for those. Gemini, DeepSeek and DeepInfra have no `xhigh` and get `high`, and DeepSeek and DeepInfra get `low` for `minimal`.

## What a gate does

| Gate | What happens |
|---|---|
| `off` | No review. |
| `advisory` | The findings are saved and shown as they were raised. Nobody checks them and nothing waits. |
| `blocking` | Each finding is checked. The serious ones that stand are fixed, or you override them with a reason, before the work goes on. |
| `adjudicated` | Each finding is checked, then you decide. You're asked about each serious one, and pick from the rest. |

**The risk review always blocks,** whatever its gate says, `off` included. That holds in a build, in `/cadence:cad-task` and in `/cadence:cad-debug`.

Each reviewer's findings are checked on their own before duplicates are merged. With Claude Code's `Workflow` tool, the risk review and the `adjudicated` gate run as a workflow, with one checking agent for each reviewer that raised something. Otherwise your session does the checking. A workflow uses tokens faster.

A finding the evidence can't settle is called suspected. Its severity stays, and the check that would settle it is named and run first.

A fix for a serious finding is reviewed once more, and only once. If a serious finding survives that, you stop and fix it by hand, or go on with your reason recorded. When nothing that was raised could be checked because no reviewer ran, Cadence says so and asks. It never counts that as a pass.

When findings are left unfixed, you can file them as issues. The ones you don't pick are recorded as declined.

[Review findings](../working/reviews.md) has the rest from the reader's side.

## Risky areas

`/cadence:cad-config --surfaces` picks which of the eight areas Cadence watches. It scans the project and shows what it found for areas you left out.

A story whose files touch one gets a `blocking` plan review when you haven't set `review.triggers.plan.gate`. If you did set it, your setting wins, `advisory` included. `waive_routing_floor` leaves out areas that shouldn't do that. It never turns off the review of the actual change.

## Settings

### `review.reviewers`

**Default:** `["claude-subagent"]` · **Type:** list of allowed values · **Scope:** repository or user-global.

**Allowed items:** `"claude-subagent"`, `"openai"`, `"gemini"`, `"deepseek"`, `"deepinfra"`.

Who reviews. A repository's list replaces yours, and an outside model has to be in yours too. An empty list means Claude.

### `review.key_file`

**Default:** `null` · **Type:** string or null · **Scope:** user-global only.

Override the provider credential env-file path, never the key itself. `null` uses `providers.env` under the Cadence XDG config directory, normally `~/.config/cadence/providers.env`. Environment credentials take precedence.

### `review.request_timeout_ms`

**Default:** `540000` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1–600000.

How long a request to an outside model may go without an answer, in milliseconds.

### `review.max_prompt_tokens`

**Default:** `120000` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

The most an outside model is sent, estimated as characters divided by four. A request over it is refused before anything is sent, never cut short.

The twelve model settings below are filled in by `--review`. A model name is one part, or two around a single `/`, up to 128 characters: letters, digits, `.`, `_`, `:` and `-`, with each part starting with a letter or digit.

### `review.providers.openai.tiers.flagship`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The OpenAI model used at the `flagship` tier. `null` leaves that tier without one.

### `review.providers.openai.tiers.balanced`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The OpenAI model used at the `balanced` tier. `null` leaves that tier without one.

### `review.providers.openai.tiers.cheap`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The OpenAI model used at the `cheap` tier. `null` leaves that tier without one.

### `review.providers.gemini.tiers.flagship`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The Gemini model used at the `flagship` tier. `null` leaves that tier without one.

### `review.providers.gemini.tiers.balanced`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The Gemini model used at the `balanced` tier. `null` leaves that tier without one.

### `review.providers.gemini.tiers.cheap`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The Gemini model used at the `cheap` tier. `null` leaves that tier without one.

### `review.providers.deepseek.tiers.flagship`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The DeepSeek model used at the `flagship` tier. `null` leaves that tier without one.

### `review.providers.deepseek.tiers.balanced`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The DeepSeek model used at the `balanced` tier. `null` leaves that tier without one.

### `review.providers.deepseek.tiers.cheap`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The DeepSeek model used at the `cheap` tier. `null` leaves that tier without one.

### `review.providers.deepinfra.tiers.flagship`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The DeepInfra model used at the `flagship` tier. `null` leaves that tier without one.

### `review.providers.deepinfra.tiers.balanced`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The DeepInfra model used at the `balanced` tier. `null` leaves that tier without one.

### `review.providers.deepinfra.tiers.cheap`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The DeepInfra model used at the `cheap` tier. `null` leaves that tier without one.

### `review.triggers.plan.gate`

**Default:** `"advisory"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"off"`, `"advisory"`, `"blocking"`, `"adjudicated"`.

What the review of a written plan does with its findings. The gates are explained above.

### `review.triggers.plan.tier`

**Default:** `"cheap"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"flagship"`, `"balanced"`, `"cheap"`.

External-provider model tier for reviewing a written plan. The Claude subagent uses its own role model.

### `review.triggers.plan.effort`

**Default:** `"low"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`.

Requested external-provider reasoning effort for reviewing a written plan. The Claude subagent uses its agent file's effort.

### `review.triggers.diff.gate`

**Default:** `"off"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"off"`, `"advisory"`, `"blocking"`, `"adjudicated"`.

What the review of a story's or a sprint's changes does with its findings.

### `review.triggers.diff.when`

**Default:** `"per_plan"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"per_plan"`, `"phase_end"`.

When the diff review runs, while its gate is on. `per_plan` reviews each story after it's built. `phase_end` reviews everything the sprint changed once, at the sprint's review. Any other value means `per_plan`.

### `review.triggers.diff.tier`

**Default:** `"cheap"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"flagship"`, `"balanced"`, `"cheap"`.

External-provider model tier for reviewing a story's committed diff. The Claude subagent uses its own role model.

### `review.triggers.diff.effort`

**Default:** `"minimal"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`.

Requested external-provider reasoning effort for reviewing a story's committed diff. The Claude subagent uses its agent file's effort.

### `review.triggers.risk_surface.gate`

**Default:** `"blocking"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"off"`, `"advisory"`, `"blocking"`, `"adjudicated"`.

Kept for configs that hold it. The risk review is `blocking` whatever this says.

### `review.triggers.risk_surface.tier`

**Default:** `"cheap"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"flagship"`, `"balanced"`, `"cheap"`.

External-provider model tier for reviewing a detected risk-surface match. The Claude subagent uses its own role model.

### `review.triggers.risk_surface.effort`

**Default:** `"low"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`.

Requested external-provider reasoning effort for reviewing a detected risk-surface match. The Claude subagent uses its agent file's effort.

### `review.triggers.risk_surface.surfaces`

**Default:** `null` · **Type:** list of allowed values · **Scope:** repository or user-global.

**Allowed items:** `"auth"`, `"migrations"`, `"billing"`, `"concurrency"`, `"destructive"`, `"secrets"`, `"api_contract"`, `"untrusted_input"`. `null` is also accepted as the unanswered state.

The risky areas Cadence watches. `null` means nobody has answered, and all eight are watched until you do. Use `--surfaces` to change it.

### `review.triggers.risk_surface.waive_routing_floor`

**Default:** `null` · **Type:** list of allowed values · **Scope:** repository or user-global.

**Allowed items:** `"auth"`, `"migrations"`, `"billing"`, `"concurrency"`, `"destructive"`, `"secrets"`, `"api_contract"`, `"untrusted_input"`. `null` is also accepted as the unanswered state.

Areas that don't make a story's plan review `blocking`. The `--roles` interview asks about it. The review of the actual change still runs.

### `review.consult.enabled`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Let `/cadence:cad-debug` and a build offer to ask a second model when they're stuck. You say yes each time, and it's sent a description of the problem. Only a model your own file turns on is offered.

### `review.consult.tier`

**Default:** `"flagship"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"flagship"`, `"balanced"`, `"cheap"`.

Provider model tier for a consult.

### `review.consult.effort`

**Default:** `"high"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`.

Requested provider reasoning effort for a consult.

### `review.consult.attempt_threshold`

**Default:** `3` · **Type:** integer · **Scope:** repository or user-global.

**Range:** 1 or greater.

Failed fixes on one bug before `/cadence:cad-debug` offers a consult. It also offers one when it has no idea left to try.

### `review.decision_review.tier`

**Default:** `"flagship"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"flagship"`, `"balanced"`, `"cheap"`.

Provider model tier for `/cad-decision-review`. It affects external reviewers only; that command's Claude-subagent path uses the session model.

### `review.decision_review.effort`

**Default:** `"high"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`.

Requested provider reasoning effort for `/cad-decision-review`. It does not override the Claude reviewer agent file's effort.
