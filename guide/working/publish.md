# Finish and publish

`/cadence:cad-release` merges the release branch into main and tags it, as [Release](../agile/release.md) describes. Landing publishes the work. They are separate steps.

## Choose how to publish

```text
/cadence:cad-land
```

Landing first reports the branch, commits ahead, unpushed work and working-tree changes. When enabled, the issue report shows which referenced issues remain open; that report doesn't modify them.

If there are uncommitted changes, Cadence asks you to choose Commit them first, Leave them out or Stop. It doesn't silently bundle them into the land.

The default publishing choices have no preselected answer:

| Choice | Action |
|---|---|
| Push the branch | Publish the current branch to its remote. |
| Open a pull or merge request | Publish the branch as needed and open the forge's review request. |
| Tag a release | Create an annotated tag, then ask separately whether to push it. |
| Leave it local | Do no further publishing. |

Available choices depend on the remote and forge setup. Under an accepted testing policy, pushing onto the base branch isn't offered: that would land the work before its required jobs could pass. Use a separate branch and PR.

## What can stop landing

Deferred reviews must be settled before publishing. A queue that can't be read doesn't count as an empty queue.

With a testing policy, landing compares the policy with the base and reports weakening. The unattended path stops on policy disagreement or reported weakening. On GitHub, its merge requires the configured jobs to succeed for the branch head; an earlier commit's green checks aren't enough. A timeout leaves the work unmerged.

Opening a PR and merging it are different outcomes. Cadence shouldn't report a completed merge when it has only opened the request or enabled an auto-merge that is still waiting.

## Unattended closing

`git.auto_close` must be explicitly true in both your user-global configuration and this repository's configuration. When both authorize it, `/cadence:cad-land` opens the request and merges it without the publishing question, and asks once, before the tag push. Required gates and host permissions still apply, and surviving blocker or high risk-surface findings stop the path.

See [Git and publishing settings](../configuration/git.md) for the settings behind it.

After a confirmed merge, the configured cleanup can return to the base branch, pull and remove the merged release branch.
