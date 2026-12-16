# Release

A release ships the stories accepted since the last one.

```text
/cadence:cad-release
```

You run it when you decide to. `/cadence:cad-next` never starts a release.

## The version

Every release gets a branch of its own, `release/<version>`. The first `/cadence:cad-next` that needs it asks:

```text
What version is the next release? Type v then the number, such as v1.2.0.
```

Cadence suggests none. Use letters, digits, `.`, `_` and `-`, up to 64 characters. A version that's already a tag is refused.

`/cadence:cad-release` ships under that version and asks nothing about it, so the branch, the record and the tag always agree. By default it doesn't change `package.json`, a plugin manifest or your changelog. Commit those on the release's branch before you run it.

With `git.release_files` set to `true` in the repository's own config, it does that for you. It puts the number, without its `v`, in `.claude-plugin/plugin.json` and `package.json`, whichever exist, and moves the entries under `## [Unreleased]` in `CHANGELOG.md` under a heading for the number and today's date, leaving an empty `## [Unreleased]` above it. It commits those files on the release's branch before it writes the record, so the merge and the tag hold them. Write the changelog's entries and commit them first: an empty Unreleased section stops the release before anything is written, unless the changelog already has a section for this version holding the entries, as it does when you run the release again after one that stopped. Uncommitted changes in one of those files stop it too, as does a file you deleted without committing the deletion and a file that isn't valid UTF-8 and would need changing. A file that doesn't exist, and that the branch doesn't hold, is skipped. See [Git and publishing](../configuration/git.md).

## What it shows

- Each epic with the stories that ship under it, and the stories with no epic last.
- The requirements that ship and the ones still open. A requirement ships once every story that names it has landed. Open ones stop nothing.
- Commits that aren't part of it. Work in a repository inside the project, such as `tests/`, stays on the branch it's on there, and the tag doesn't cover it.

When nothing was accepted since the last release, it says so and ends.

## What it does

1. With `git.release_files` on, sets the version in the manifests and dates the changelog, and commits those files on the release's branch.
2. Writes the release's record, `.planning/agile/releases/<version>/release.json`, and commits it unless you keep records local.
3. Merges the release's branch into the main branch, as one merge commit.
4. Tags that commit, with notes made from the stories as the tag's message.
5. Deletes the release's branch, here and on its remote. A branch holding a commit the tag doesn't have is kept, and Cadence says so.

The main branch is `git.base_branch`, or the first of `git.protected_branches` when that isn't set.

If the release's branch changed after the record was written, the files and the record are made again, once, before the merge.

## Publish it

The main branch and the tag are only on your machine until `/cadence:cad-land` publishes them:

- It offers to push the main branch, or to open a request from a branch at the release's commit. With a testing policy or `git.auto_close`, it has to be a request.
- Merge that request with a merge commit. A squash or a rebase leaves the tagged commit off the main branch.
- Once the remote has the release, run `/cadence:cad-land` again and it asks about the tag. Pushing the tag can start a release job, which is why it goes last.

## A release that stops partway

Run `/cadence:cad-release` again and it goes on from the step that's next. When something has to be settled first, such as an extra commit on the release's branch, it says what.

## Next

The next `/cadence:cad-next` that needs a branch asks for the next version. Urgent fixes in between go through `/cadence:cad-task`, which works from the main branch.
