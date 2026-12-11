# Release

A release ships the stories accepted since the last one. This page takes you through what Cadence shows, the version it asks for, and the release branch, the merge and the tag.

```text
/cadence:cad-release
```

You run it when you decide to. `/cadence:cad-next` never starts a release. The record is the release branch's, so Cadence switches to the release branch first if you're elsewhere, and asks and writes nothing if git refuses. [Start the agile path](start.md) describes the setup question that records the release branch's name.

It runs on the agile path only. On a project that isn't on it, the run stops and points to `/cadence:cad-milestone`. When nothing has been accepted since the last release, Cadence says so and ends, having asked nothing.

## What it shows

Cadence lists the stories by epic, with the stories on no epic last. Each story has its ID, what it delivers and the IDs of the requirements it covers. Then it lists the requirements that ship and the requirements that are still open. Open requirements stop nothing.

## The version

Cadence asks for the version once, in plain prose:

```text
Which version is this release? It is used exactly as you type it, as the release's folder and its tag.
```

Cadence suggests none and derives none from a tag, a manifest or an earlier release. A version with a space or a single quote in it, or no text at all, is refused, and Cadence asks again.

A version git won't take as a tag, or one that is already a tag or a folder under `.planning/agile/releases/`, is refused too, and then the run ends with nothing written. A version starts with a letter or a digit, holds only letters, digits and `.`, `_`, `+` and `-`, is at most 64 characters long, holds no `..`, and doesn't end in `.` or `.lock`.

`/cadence:cad-release` doesn't change `.claude-plugin/plugin.json`, `package.json` or `CHANGELOG.md`. Set the version and write the changelog entry yourself, and commit them on the release branch before you run it.

## The release branch, the merge and the tag

The release happens in this order:

1. The release's record is written under `.planning/agile/releases/<version>/` and committed on the release branch as `docs: release <version>`, unless records are kept local.
2. Cadence switches to main and merges the release branch into it.
3. It tags the merge commit with the version you typed.
4. It starts the release branch again from main.

Main is the first branch `git.protected_branches` names, `main` unless you've changed it. When that setting names no branch, the run ends before the merge, and the next `/cadence:cad-release` finishes the release once it names one.

When a stopped release is finished and the release branch changed after its record was cut, the record is cut again, once, before the merge.

## Where it ends

HEAD is on main. The release branch now starts from main. Nothing is pushed, and `/cadence:cad-land` pushes, as [Finish and publish](../working/publish.md) describes. No epic is closed.

The run reports the version, how many stories shipped, the merge commit, the tag, and the requirements that are still open.

## A release that stopped partway

A refused commit, a switch to main git refuses, a merge that conflicts, a failed tag or a failed restart of the release branch each end the run. Cadence names the next `/cadence:cad-release` as what finishes it. A conflicting merge lists its files, and nothing is merged.

The next `/cadence:cad-release` asks for no version. It says which version was stopped and which step comes next, commits the record if it was written and never committed, and finishes the release from the merge, the tag or the restart of the release branch, whichever is next.

After a release the project stays on the agile path, and the next `/cadence:cad-next` continues from the backlog.
