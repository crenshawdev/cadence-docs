# Reviews

`/cadence:cad-next` reviews every plan and every build. A Claude agent with a fresh context does it and needs no key. OpenAI, Gemini, DeepSeek and DeepInfra models review too, on your own key, once you pick them in the questions a project is asked at its start. They're asked once for the plan and once for the code.

## Outside reviewers

The project's setup is where you pick them, and it saves them with the project's records. It offers the providers that have a key on your machine and a model Cadence knows, and says why another can't review.

An outside model is sent the plan or the changes it reviews. [Permissions and data](../reference/permissions.md#what-an-outside-model-is-sent) lists exactly what. One that doesn't answer is named, and the review goes on without it.

## Keys

Put the path of the key file in your settings, never a key. Keys come from the environment first, then from `~/.config/cadence/providers.env`, or the file `review.key_file` names. It has one `NAME=value` on a line.

## Tiers and efforts

The tiers and efforts under `review.triggers` are for outside models. The tier says which of a provider's models is asked, and another of them is asked when it has none at that tier. The effort says how hard the model thinks. Claude's reviewer uses its [role settings](roles.md). Some models don't take an effort, and Cadence leaves it out for those. Gemini, DeepSeek and DeepInfra have no `xhigh` and get `high`, and DeepSeek and DeepInfra get `low` for `minimal`.

## Settings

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
