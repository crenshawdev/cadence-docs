# Release

A release ships the stories accepted since the last one. This page takes you through what Cadence shows, the version, and the merge, the tag and the release branch's delete.

```text
/cadence:cad-release
```

You run it when you decide to. `/cadence:cad-next` never starts a release. The record is the release branch's, so Cadence switches to the release branch first if you're elsewhere, and asks and writes nothing if git refuses. When no release is open, Cadence says there is nothing to release and ends.

It runs on the agile path only. On a project that isn't on it, the run stops and points to `/cadence:cad-milestone`. When nothing has been accepted since the last release, Cadence says so and ends, having asked nothing.

## What it shows

Cadence lists the stories by epic, with the stories on no epic last. Each story has its ID, what it delivers and the IDs of the requirements it covers. Then it lists the requirements that ship and the requirements that are still open. Open requirements stop nothing.

## The version

Every release gets a branch of its own, `release/<version>`, such as `release/v1.2.0`. When no release is open, the first `/cadence:cad-next` step that needs the branch, refinement or sprint planning, asks for the next version:

```text
What version is the next release? Type v then the number, such as v1.2.0.
```

Cadence suggests none. A version that doesn't start with `v` and a digit, or that git won't take as a tag, or that is already a tag, is refused, and Cadence asks again. A version holds only letters, digits and `.`, `_`, `+` and `-`, is at most 64 characters long, holds no `..`, and doesn't end in `.` or `.lock`.

`/cadence:cad-release` asks for no version. It ships under the version the release branch was made for, so the branch, the release's folder and its tag always agree.

`/cadence:cad-release` doesn't change `.claude-plugin/plugin.json`, `package.json` or `CHANGELOG.md`. Set the version and write the changelog entry yourself, and commit them on the release branch before you run it.

## The merge, the tag and the release branch

The release happens in this order:

1. The release's record is written under `.planning/agile/releases/<version>/` and committed on the release branch as `docs: release <version>`, unless records are kept local.
2. Cadence switches to main and merges the release branch into it.
3. It tags the merge commit with the version.
4. It deletes the release branch on its remote and here, and clears its name. A branch holding a commit the tag doesn't is kept, and the run says so, so no work is lost with it.

Urgent fixes between releases branch off main and merge into main. With no release branch, there is nothing to pull main into, and the next release's branch starts from main with the fixes in it.

Main is the first branch `git.protected_branches` names, `main` unless you've changed it. When that setting names no branch, the run ends before the merge, and the next `/cadence:cad-release` finishes the release once it names one.

When a stopped release is finished and the release branch changed after its record was cut, the record is cut again, once, before the merge.

## Where it ends

HEAD is on main. The release branch is gone here and on its remote, and the next `/cadence:cad-next` that needs one asks for the next version. Main and the tag aren't pushed, and `/cadence:cad-land` pushes them, as [Finish and publish](../working/publish.md) describes. No epic is closed.

The run reports the version, how many stories shipped, the merge commit, the tag, and the requirements that are still open.

## A release that stopped partway

A refused commit, a switch to main git refuses, a merge that conflicts, a failed tag or a failed delete of the release branch each end the run. Cadence names the next `/cadence:cad-release` as what finishes it. A conflicting merge lists its files, and nothing is merged.

The next `/cadence:cad-release` says which version was stopped and which step comes next, commits the record if it was written and never committed, and finishes the release from the merge, the tag or the release branch's delete, whichever is next.

After a release the project stays on the agile path, and the next `/cadence:cad-next` continues from the backlog.
