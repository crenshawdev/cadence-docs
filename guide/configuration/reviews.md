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

**Default:** not set · **Takes:** a full path, or one that starts with `~/` · **Scope:** one project or all projects.

Where the file with the providers' keys is, never a key itself. While it isn't set, that's `providers.env` under the Cadence XDG config directory, normally `~/.config/cadence/providers.env`. Keys in the environment come first.

### `review.request_timeout_ms`

**Default:** `540000` · **Takes:** a number from 1 to 600000 · **Scope:** one project or all projects.

How long a request to an outside model may go without an answer, in milliseconds.

### `review.max_prompt_tokens`

**Default:** `120000` · **Takes:** a number from 1 up · **Scope:** one project or all projects.

The most an outside model is sent, estimated as characters divided by four. A request over it is refused before anything is sent, never cut short.

### `review.triggers.plan.tier`

**Default:** `balanced` · **Takes:** `flagship`, `balanced` or `cheap` · **Scope:** one project or all projects.

Which of an outside provider's models reviews a written plan. Claude's reviewer uses its own role's model.

### `review.triggers.plan.effort`

**Default:** `medium` · **Takes:** `minimal`, `low`, `medium`, `high` or `xhigh` · **Scope:** one project or all projects.

How hard an outside model thinks about a written plan. Claude's reviewer uses its own role's effort.

### `review.triggers.diff.tier`

**Default:** `balanced` · **Takes:** `flagship`, `balanced` or `cheap` · **Scope:** one project or all projects.

Which of an outside provider's models reviews what was built. Claude's reviewer uses its own role's model.

### `review.triggers.diff.effort`

**Default:** `medium` · **Takes:** `minimal`, `low`, `medium`, `high` or `xhigh` · **Scope:** one project or all projects.

How hard an outside model thinks about what was built. Claude's reviewer uses its own role's effort.
