# Git and publishing

Branch choices and authorization are related, but they answer different questions. Choosing a forge or a release branch doesn't authorize unattended publishing.

## The publishing permission

`git.auto_close` lets `/cadence:cad-land` open a request, merge it and clean up without asking. It counts only when the repository's file and your own both set it to `true`, and they have to be two different files. The checks before the merge and Claude Code's own permissions still apply, and a tag is never pushed without asking.

## The agile path's branches

An agile project runs on these branches:

- **The main branch.** `git.base_branch`. When that isn't set, `/cadence:cad-release` and `/cadence:cad-next` take the remote's default branch, else `main` or `master`, and the other commands take the first of `git.protected_branches`. Releases are merged into it.
- **The epic's branch.** The first time you pick something from an epic with `/cadence:cad-next`, it asks which branch the epic's work goes on: the one you're on, another that exists, or a new one made from your local main. It's saved with the epic, and Cadence switches to it each time it drafts for that epic. It doesn't switch to it for a bug that goes in a patch.
- **The patch branch.** Where the bugs for a [patch release](../agile/release.md#patch-releases) collect. The first bug you pick for a patch asks what it's called, and it's made off your main branch, which is brought up to date from the remote first, in the project and in each repository inside it.
- **The released branch.** `/cadence:cad-release` releases the branch you're on and keeps it. On an epic's branch it ships the finished items of the epics that work on it, without the spikes and the bugs that go in a patch, and on a patch branch the finished bugs that go in that patch. Neither ships what has shipped before. A project an earlier Cadence set up can still hold a `release/<version>` branch, named in the repository's own Git config as `cadence.releaseBranch`, where every worktree sees it and no commit carries it.
- **An item's branch.** `cadence/<item>`, made from the epic's branch, or from the patch branch for a bug that goes in a patch. The item is built, reviewed and checked on it, then merged back where it came from and deleted. [Plan and build](../agile/build.md) and [Review, check and merge](../agile/review.md) describe what's merged and when.
- **An urgent fix.** `cadence/fix-<slug>`, made by `/cadence:cad-task` from the first protected branch. It's merged back after you say yes, then pulled into the open release's branch. If the merge is refused, the fix stays on its branch. For a bug that's in the backlog, there's also a [patch release](../agile/release.md#patch-releases).
- **A release's request.** `cadence/publish-<version>`, on the remote only, when the main branch only takes a request. `/cadence:cad-release` removes it once the tag is there. That works on GitHub only for now.

**Repositories inside the project.** When a project holds another repository, such as a separate `tests/` clone that the project ignores, `/cadence:cad-next` builds on the item's branch there too and merges it with the rest, when the project ignores that folder. The other commands commit there on whatever branch is checked out, never merge or tag that work, and say where the commits are.

## Branch and forge choices

Worktree starting points remain a separate host setting, explained under [execution](execution.md).

Forge setup records the provider and the repository it should address. For Forgejo, the host is the web/API host, optionally with its port; an SSH endpoint may be different. `git.forge_repo` is repository-only because a global repository identity would point unrelated projects at the same target.

## Settings

### `git.protected_branches`

**Default:** `["main", "master"]` · **Type:** list of strings · **Scope:** repository or user-global.

Branches where `git.on_protected` decides about commits and merges. An empty list protects nothing. Unattended publishing never pushes to one of them, whatever that setting says.

### `git.on_protected`

**Default:** `"ask"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"ask"`, `"refuse"`, `"allow"`.

`ask` requests a decision for a protected-branch commit, `refuse` blocks it and `allow` permits it. This does not authorize publishing.

### `git.auto_branch`

**Default:** `"ask"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"ask"`, `"auto"`, `"off"`.

Whether Cadence switches to the open release's branch by itself when work belongs there. `ask` asks first, `auto` switches, and `off` reads as `ask`. It can't open a release: that takes a version, and only you can give one.

### `git.base_branch`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

The main branch: `/cadence:cad-release` merges into it, `/cadence:cad-next` keeps work off it and makes a patch branch off it, and `/cadence:cad-land` returns to it. With `null`, `/cadence:cad-release` and `/cadence:cad-next` take the remote's default branch, else `main` or `master`, and the other commands take the first protected branch. A repository inside the project goes by its own remote.

### `git.create_tag`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Make a tag after `/cadence:cad-land` has landed a merge, named from the version in the project's manifest and spelled like its earlier tags. `/cadence:cad-release` always tags, under the version you give it, whatever this says.

### `git.on_land_cleanup`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

After a merge, switch to the base branch, pull, and delete the merged branch here. The copy on the remote is left to the host. With this off, the branch and your checkout stay as they are, and no tag is made.

### `git.issue_check`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

At the start of landing, say which issues this branch's commits name and which are still open. It closes nothing.

### `git.forge_provider`

**Default:** `null` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"forgejo"`, `"github"`, `"gitlab"`, `null`.

The forge selected at setup. `null` means it has not been answered. The configured provider is used instead of inferring it anew from the remote.

### `git.forge_repo`

**Default:** `null` · **Type:** string or null · **Scope:** repository only.

**Format:** two or more slash-separated segments containing letters, digits, `.`, `_` or `-`. No segment may begin with `-` or equal `.` or `..`. `null` leaves it unset.

The repository identity used for forge calls, such as `owner/name`; nested GitLab groups are supported. `null` means it has not been answered. Setup takes it from the remote.

### `git.forge_host`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

**Format:** a hostname with an optional decimal port from 1–65535 (no leading zero). Host labels contain letters, digits and internal hyphens. `null` leaves it unset.

The confirmed Forgejo web/API hostname, optionally with a port. It is asked separately from the SSH remote. Leave it `null` for GitHub and GitLab.

### `git.guard_bypass`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Turn off the git-guard hook's push and commit rails. The hook still asks before a pull or merge request is opened or merged with `gh`, `glab` or `tea`, and a merge into a protected branch still follows `git.on_protected`. It counts only when the top of your config file and the project's section both set it to `true`; with either one unset the hook works as before. `/cadence:cad-agile` doesn't set the project's half on a new project, so set it there yourself.

### `git.auto_close`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Authorize unattended landing only when explicitly true at the top of your config file and in the project's section. Surviving blocker/high risk-surface findings and other required gates can still stop it.

### `git.release_files`

**Default:** `false` · **Type:** boolean · **Scope:** repository only.

Have `/cadence:cad-release` set the release's version and date its changelog, and commit those files on the released branch before the merge. The version goes into `.claude-plugin/plugin.json` and `package.json`, without its `v`; only the value of the top-level `version` changes. In `CHANGELOG.md`, the entries under `## [Unreleased]` move under `## [<version>] - <date>`, the date being today's in UTC, and an empty `## [Unreleased]` stays above it. Only files git tracks are changed, and `package-lock.json` isn't touched.

The release stops before anything is written when a manifest isn't valid JSON or has no top-level `version`; when Unreleased has no entries and the version has none either; when the version already has a section and Unreleased still holds entries; and when a file it would change isn't valid UTF-8. An empty Unreleased with the entries already under the version's section stops nothing. Only the repository's own file turns it on. A value in your own file does nothing, and `config.mjs set --global` refuses it.
