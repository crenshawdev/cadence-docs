# Reviews

```text
/cadence:cad-config --review
```

That looks for models from OpenAI, Gemini, DeepSeek and DeepInfra, using the keys on your machine, and helps you pick one for each tier. Without any of them, a Claude agent with a fresh context does the reviewing and needs no key.

`/cadence:cad-next` reviews every plan and every build. It asks the outside models picked in the project's setup, once for the plan and once for the code. Of the settings on this page it takes the tier and the effort of the plan and diff reviews, and a model saved for another tier when none is saved for that one.

## Outside reviewers

An outside model is sent the plan, the changes or the document it reviews, with the files it's checked against. [Permissions and data](../reference/permissions.md#what-an-outside-model-is-sent) lists exactly what. Because of that, two lists have to name it: the one in force for the project, and the one in your own file. A repository can leave one out, and it can't add one. A project with no list of its own uses yours, so adding a model to your file lets it review there too.

It also needs a model at the tier the review asks for, and a key. One that lacks either is dropped with a line saying why. When none is left, Claude reviews alone.

Put model names and the path of the key file in your settings, never a key. Keys come from the environment first, then from `~/.config/cadence/providers.env`, or the file `review.key_file` names. It has one `NAME=value` on a line.

Tiers and efforts under `review.triggers` are for outside models. Claude's reviewer uses its [role settings](roles.md). Some models don't take an effort, and Cadence leaves it out for those. Gemini, DeepSeek and DeepInfra have no `xhigh` and get `high`, and DeepSeek and DeepInfra get `low` for `minimal`.

## Risky areas

`/cadence:cad-config --surfaces` picks which of the eight areas Cadence watches. It scans the project and shows what it found for areas you left out.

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

### `review.triggers.plan.tier`

**Default:** `"cheap"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"flagship"`, `"balanced"`, `"cheap"`.

External-provider model tier for reviewing a written plan. The Claude subagent uses its own role model.

### `review.triggers.plan.effort`

**Default:** `"low"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`.

Requested external-provider reasoning effort for reviewing a written plan. The Claude subagent uses its agent file's effort.

### `review.triggers.diff.tier`

**Default:** `"cheap"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"flagship"`, `"balanced"`, `"cheap"`.

External-provider model tier for reviewing a story's committed diff. The Claude subagent uses its own role model.

### `review.triggers.diff.effort`

**Default:** `"minimal"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`.

Requested external-provider reasoning effort for reviewing a story's committed diff. The Claude subagent uses its agent file's effort.

### `review.triggers.risk_surface.surfaces`

**Default:** `null` · **Type:** list of allowed values · **Scope:** repository or user-global.

**Allowed items:** `"auth"`, `"migrations"`, `"billing"`, `"concurrency"`, `"destructive"`, `"secrets"`, `"api_contract"`, `"untrusted_input"`. `null` is also accepted as the unanswered state.

The risky areas Cadence watches. `null` means nobody has answered, and all eight are watched until you do. Use `--surfaces` to change it.

### `review.triggers.risk_surface.waive_routing_floor`

**Default:** `null` · **Type:** list of allowed values · **Scope:** repository or user-global.

**Allowed items:** `"auth"`, `"migrations"`, `"billing"`, `"concurrency"`, `"destructive"`, `"secrets"`, `"api_contract"`, `"untrusted_input"`. `null` is also accepted as the unanswered state.

Areas that don't make a story's plan review `blocking`. The `--roles` interview asks about it. The review of the actual change still runs.
