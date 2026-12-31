# Git and publishing

## The agile path's branches

An agile project runs on these branches:

- **The main branch.** `git.base_branch`. When that isn't set, `/cadence:cad-release` and `/cadence:cad-next` take the remote's default branch, else `main` or `master`. Releases are merged into it.
- **The epic's branch.** The first time you pick something from an epic with `/cadence:cad-next`, it asks which branch the epic's work goes on: the one you're on, another that exists, or a new one made from your local main. It's saved with the epic, and Cadence switches to it each time it drafts for that epic. It doesn't switch to it for a bug that goes in a patch.
- **The patch branch.** Where the bugs for a [patch release](../agile/release.md#patch-releases) collect. The first bug you pick for a patch asks what it's called, and it's made off your main branch, which is brought up to date from the remote first, in the project and in each repository inside it.
- **The released branch.** `/cadence:cad-release` releases the branch you're on and keeps it. On an epic's branch it ships the finished items of the epics that work on it, without the spikes and the bugs that go in a patch, and on a patch branch the finished bugs that go in that patch. Neither ships what has shipped before.
- **An item's branch.** `cadence/<item>`, made from the epic's branch, or from the patch branch for a bug that goes in a patch. The item is built, reviewed and checked on it, then merged back where it came from and deleted. [Plan and build](../agile/build.md) and [Review, check and merge](../agile/review.md) describe what's merged and when.
- **A release's request.** `cadence/publish-<version>`, on the remote only, when the main branch only takes a request. `/cadence:cad-release` removes it once the tag is there. That works on GitHub only for now.

**Repositories inside the project.** When a project holds another repository, such as a separate `tests/` clone that the project ignores, `/cadence:cad-next` builds on the item's branch there too and merges it with the rest, when the project ignores that folder.

## Branch choices

Worktree starting points remain a separate host setting, explained under [execution](execution.md).

## Settings

### `git.protected_branches`

**Default:** `["main", "master"]` · **Type:** list of strings · **Scope:** repository or user-global.

Branches where `git.on_protected` decides about commits and merges, and which a push asks about, in the project and in the repositories inside it. An empty list protects nothing.

### `git.on_protected`

**Default:** `"ask"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"ask"`, `"refuse"`, `"allow"`.

`ask` requests a decision for a protected-branch commit, `refuse` blocks it and `allow` permits it. This does not authorize publishing.

### `git.base_branch`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The main branch: `/cadence:cad-release` merges into it, and `/cadence:cad-next` keeps work off it and makes a patch branch off it. With `null`, they take the remote's default branch, else `main` or `master`. A repository inside the project goes by its own remote.

### `git.guard_bypass`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Turn off the git-guard hook's push and commit rails. The hook still asks before a pull or merge request is opened or merged with `gh`, `glab` or `tea`, and a merge into a protected branch still follows `git.on_protected`. It counts only when the top of your config file and the project's section both set it to `true`; with either one unset the hook works as before. The project's setting counts for pushes from the repositories inside it too. `/cadence:cad-agile` doesn't set the project's half on a new project, so set it there yourself.

### `git.release_files`

**Default:** `false` · **Type:** boolean · **Scope:** repository only.

Have `/cadence:cad-release` set the release's version and date its changelog, and commit those files on the released branch before the merge. The version goes into `.claude-plugin/plugin.json` and `package.json`, without its `v`; only the value of the top-level `version` changes. In `CHANGELOG.md`, the entries under `## [Unreleased]` move under `## [<version>] - <date>`, the date being today's in UTC, and an empty `## [Unreleased]` stays above it. Only files git tracks are changed, and `package-lock.json` isn't touched.

The release stops before anything is written when a manifest isn't valid JSON or has no top-level `version`; when Unreleased has no entries and the version has none either; when the version already has a section and Unreleased still holds entries; and when a file it would change isn't valid UTF-8. An empty Unreleased with the entries already under the version's section stops nothing. Only the repository's own file turns it on. A value in your own file does nothing, and `config.mjs set --global` refuses it.
