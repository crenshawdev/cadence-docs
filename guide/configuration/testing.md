# Testing settings

Accept or adjust the project's policy through:

```text
/cadence:cad-config --testing
```

The [testing chapter](../testing/policy.md) explains the decisions behind these settings. All nine `testing.*` keys are repository-only. A user-global write is refused, and a testing section in your own config file, at the top or in a project's section, is ignored.

The policy lives in one file, `.github/cadence/coverage-policy.json` under the project root, and in no config file. CI reads that same file, so it has to be committed. `/cadence:cad-config --testing` and `config.mjs set testing.*` write it and nothing else, and a project's own settings never hold a copy. A policy file that is there but isn't a JSON object stops `test-policy check` and a release; it is never read as "no policy accepted".

Defaults alone don't activate the policy: `testing.scope` must name an accepted scope. Policy acceptance records the source scope, thresholds, commands and required jobs together. Change them through that policy discussion rather than treating a failing gate as permission to loosen them. Any change rewrites the policy file with the defaults filled in.

The accepted coverage commands describe what CI runs. Cadence compares them as text against workflow files; they are separate from `workflow.test_command`, the user-global command for local test execution.

## Policy settings

### `testing.scope`

**Default:** `null` · **Type:** enum · **Scope:** repository only.

**Allowed values:** `"focused"`, `"integrated"`, `"thorough"`, `null`.

Accept a project policy: `focused` covers units/components and necessary interactions; `integrated` adds main-path integration; `thorough` adds justified deeper failure/limit checks. `null` leaves the policy inactive.

### `testing.coverage.lines`

**Default:** `85` · **Type:** integer · **Scope:** repository only.

**Range:** 0–100.

Aggregate line-coverage threshold. `0` explicitly disables this metric; it is never reported as satisfied by that choice.

### `testing.coverage.branches`

**Default:** `85` · **Type:** integer · **Scope:** repository only.

**Range:** 0–100.

Aggregate branch-coverage threshold, checked separately from lines. `0` disables enforcement. A valid zero-branch measurement is a different outcome.

### `testing.coverage.statements`

**Default:** `0` · **Type:** integer · **Scope:** repository only.

**Range:** 0–100.

Separate statement-coverage threshold for tools such as Go. It is not used as a line threshold. `0` disables it.

### `testing.coverage.include`

**Default:** `[]` · **Type:** list of strings · **Scope:** repository only.

Globs naming the production files to measure. Each one has to match a file Git tracks. An empty list leaves selection to the accepted command's defaults; review that scope during acceptance.

### `testing.coverage.exclude`

**Default:** `[]` · **Type:** list of strings · **Scope:** repository only.

Accepted exclusions from measurement, such as generated code, bundled output and test code. Expanding this list is a policy adjustment.

### `testing.coverage.commands`

**Default:** `[]` · **Type:** list of strings · **Scope:** repository only.

Accepted CI coverage commands. Threshold placeholders are `{lines}`, `{branches}` and `{statements}`. The policy check matches filled-in commands against workflow text; it does not execute them.

### `testing.strong_areas`

**Default:** `[]` · **Type:** list of strings · **Scope:** repository only.

Project paths that justify deeper testing because of a concrete requirement or plausible consequential defect. They get deeper tests at every scope, and so do the risky areas you picked at setup. The stopping rule still applies.

### `testing.required_jobs`

**Default:** `[]` · **Type:** list of strings · **Scope:** repository only.

GitHub Actions job names that must succeed before unattended landing merges. The active policy needs at least one required job; `[]` cannot establish a CI pass.
