# Finish and publish

`/cadence:cad-release` merges a release into your main branch and tags it, on your machine. `/cadence:cad-land` publishes work. They're separate steps.

```text
/cadence:cad-land
```

It first shows where things stand: the branch, what's committed and not pushed, what isn't committed, and the issues the commits name. It closes no issue, and it doesn't review anything.

If you have uncommitted changes it asks what to do with them: commit them, leave them out, or stop.

## A release that isn't published

When `/cadence:cad-release` has cut a release the remote doesn't have yet, that comes first. Cadence offers to push the main branch, or to open a request from a branch at the release's commit. With a testing policy or `git.auto_close` it has to be a request.

Merge that request with a merge commit, then run `/cadence:cad-land` again. Once the remote has the release, it asks whether to push the tag.

## Choose how to publish

For any other branch you pick, and nothing is recommended:

| Choice | What happens |
|---|---|
| Push the branch | The branch goes to its remote. |
| Open a pull or merge request | You see the title and summary first. The branch is pushed and the request opened. Needs `gh`, `glab` or `tea`, signed in. |
| Tag a release | Makes a tag, then asks whether to push it. Only on the base branch, and not on the agile path, where `/cadence:cad-release` makes the tag. |
| Leave it local | Nothing is published. |

You see only the ones that apply. With a testing policy, pushing straight to the base branch isn't offered, because the required jobs couldn't pass first.

## Unattended

With `git.auto_close` true in both this project's config and your own, `/cadence:cad-land` opens the request, merges it and cleans up without asking. It still asks before it pushes a tag. It stops, and says why, when:

- A serious risk finding on this branch isn't fixed, or a risk review was never settled. A finding you overrode is shown and doesn't stop it.
- The open request goes to another branch, or isn't at this commit.
- The testing policy disagrees with what's committed, or was weakened.
- A required job failed or hasn't finished. Run it again later and it goes on waiting.

Cadence reads CI results on GitHub only. With a testing policy on GitLab, Forgejo or Gitea, it opens the request and leaves the merge to you.

## After the merge

Cadence switches to the base branch, pulls it, and deletes the merged branch on your machine. The host's copy is left to the host. `git.on_land_cleanup` turns this off.

If the request is merged later, run `/cadence:cad-land` again on the same branch and it picks up from here.

See [Git and publishing](../configuration/git.md) for the settings.
