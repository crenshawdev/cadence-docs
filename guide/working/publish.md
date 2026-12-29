# Finish and publish

`/cadence:cad-release` publishes a release by itself. `/cadence:cad-land` publishes everything else.

```text
/cadence:cad-land
```

It first shows where things stand: the branch, what's committed and not pushed, what isn't committed, and the issues the commits name. It closes no issue, and it doesn't review anything.

If you have uncommitted changes it asks what to do with them: commit them, leave them out, or stop.

## Releases

A [release](../agile/release.md) doesn't need this command. `/cadence:cad-release` merges it, tags it and pushes it, and running it again picks up one that stopped. Where the main branch only takes a request, it opens and merges one, which works on GitHub only for now.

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
