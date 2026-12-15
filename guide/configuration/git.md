# Git and publishing

Branch choices and authorization are related, but they answer different questions. Choosing a forge or a release branch doesn't authorize unattended publishing.

## The publishing permission

`git.auto_close` authorizes the unattended landing path only when both the repository and user-global configuration set it to `true`. Either layer alone is insufficient. Required checks and the host's command permissions still apply.

## The agile path's branches

A 5.0 agile project runs on four kinds of branch. To move a project onto them, see [Switch or convert a project](../agile/switching.md).

- **Main.** It is the first branch in `git.protected_branches`, and it holds releases and urgent fixes. `/cadence:cad-release` merges the release branch into it and tags the merge. Main and the tag aren't pushed until `/cadence:cad-land`.
- **The release branch.** Every release gets its own, `release/<version>`, such as `release/v1.2.0`, and none is reused. When no release is open, the first `/cadence:cad-next` that needs one asks for the next version, makes the branch from main and records it in `git.release_branch_name`. Refinement, sprint planning and the retrospective run on it, and each accepted sprint merges into it. `/cadence:cad-release` ships under its version, then deletes it here and on its remote and clears the setting. It isn't a protected branch.
- **A sprint's branch.** It is `cadence/sprint-<N>`, made at the release branch's commit. The build and the review run on it, and an accepted sprint merges into the release branch. [Build the sprint](../agile/build.md) and [The sprint review](../agile/review.md) describe the per-story and landing branches.
- **An urgent fix.** On an agile project a `/cadence:cad-task` is an urgent fix. Its branch is `cadence/fix-<slug>`, made at main's commit. When the task is done and committed, it merges into main. When a release is open, main is then pulled into its branch, whether or not that merge happened. Between releases there is no release branch, and the next one is made from main with the fix in it. When the two collide, Cadence lists the files and asks who settles it, an agent or you. Work that isn't urgent goes to `/cadence:cad-capture`.

## Branch and forge choices

Worktree starting points remain a separate host setting, explained under [execution](execution.md).

Forge setup records the provider and the repository it should address. For Forgejo, the host is the web/API host, optionally with its port; an SSH endpoint may be different. `git.forge_repo` is repository-only because a global repository identity would point unrelated projects at the same target.

## Settings

### `git.protected_branches`

**Default:** `["main", "master"]` · **Type:** list of strings · **Scope:** repository or user-global.

Branch names governed by `git.on_protected` for direct commits. Unattended publishing refuses protected branches regardless of that commit setting.

### `git.on_protected`

**Default:** `"ask"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"ask"`, `"refuse"`, `"allow"`.

`ask` requests a decision for a protected-branch commit, `refuse` blocks it and `allow` permits it. This does not authorize publishing.

### `git.auto_branch`

**Default:** `"ask"` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"ask"`, `"auto"`, `"off"`.

How the release branch is made when a commit needs it. `ask` prompts before creating or switching to it. `auto` does so without that prompt. `off` reads as `ask`, so it doesn't exempt the release branch.

### `git.release_branch_name`

**Default:** `null` · **Type:** string or null · **Scope:** repository only.

**Format:** letters, digits, `.`, `_`, `-` and `/`, starting with a letter or digit. No `..`, no trailing `/` or `.`, no `.lock` ending and no path part starting with a dot. `null` means no release is open.

The open release's branch, `release/<version>` with the version `v` then the number, such as `release/v1.2.0`. You don't set it. When no release is open, the first `/cad-next` step that needs the branch, refinement or sprint planning, asks for the next version, makes the branch from the first protected branch and records its name here. `/cad-release` ships under that version, deletes the branch on its remote and here, and removes this setting, so the next release is asked for again and gets a branch of its own. A version that is already tagged is refused, so a released branch is never made again. A name that is a protected branch, starts with `cadence/sprint-` or `cadence/fix-`, or is `cadence` itself counts as unset. A new branch is refused while the agile records are tracked on the current branch and not on the first protected branch, so merge the setup there first. User-global config cannot set it, because that value would name every repository's release branch.

### `git.base_branch`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

Base branch for new work. `null` uses the current branch.

### `git.create_tag`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Create the release tag at landing, on the pulled base after the merge is confirmed. It does not govern manifest version bumps. On an agile project this setting doesn't govern the tag: `/cadence:cad-release` makes it, on main's merge commit, and landing makes no release tag of its own. Landing's Tag a release option, offered when HEAD is the base, still makes a tag you name.

### `git.on_land_cleanup`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

After a successful merge, return to the base branch, pull and remove the merged release branch, only when git lists it as merged into the base.

### `git.issue_check`

**Default:** `true` · **Type:** boolean · **Scope:** repository or user-global.

Show the read-only issue report at the start of landing: issues referenced by this branch and which remain open. This setting does not close or modify issues.

### `git.forge_provider`

**Default:** `null` · **Type:** enum · **Scope:** repository or user-global.

**Allowed values:** `"forgejo"`, `"github"`, `"gitlab"`, `null`.

The forge selected at setup. `null` means it has not been answered. The configured provider is used instead of inferring it anew from the remote.

### `git.forge_repo`

**Default:** `null` · **Type:** string or null · **Scope:** repository only.

**Format:** two or more slash-separated segments containing letters, digits, `.`, `_` or `-`. No segment may begin with `-` or equal `.` or `..`. `null` leaves it unset.

The repository identity used for forge calls, such as `owner/name`; nested GitLab groups are supported. `null` means it has not been answered. Setup offers a remote-derived value for confirmation.

### `git.forge_host`

**Default:** `null` · **Type:** string or null · **Scope:** repository or user-global.

**Format:** a hostname with an optional decimal port from 1–65535 (no leading zero). Host labels contain letters, digits and internal hyphens. `null` leaves it unset.

The confirmed Forgejo web/API hostname, optionally with a port. It is asked separately from the SSH remote. Leave it `null` for GitHub and GitLab.

### `git.guard_bypass`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Turn off the git-guard hook's push and commit rails. The hook still asks before a pull or merge request is opened or merged with `gh`, `glab` or `tea`, and a merge into a protected branch still follows `git.on_protected`. It counts only when both the repository and user-global configuration set it to `true`; with either one unset the hook works as before. `/cadence:cad-agile` doesn't set the repository half on a new project, so set it there yourself.

### `git.auto_close`

**Default:** `false` · **Type:** boolean · **Scope:** repository or user-global.

Authorize unattended landing only when explicitly true in both configuration layers. Surviving blocker/high risk-surface findings and other required gates can still stop it.
