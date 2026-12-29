# Release

A release takes what's finished on the branch you're on into your main branch under a version, and publishes it.

```text
/cadence:cad-release v7.0.0
```

You run it when you decide to. `/cadence:cad-next` never starts a release. Typed without a version, it asks for one, and that's the only thing it asks.

## What ships

The finished items of the epics that work on the branch you're on, which haven't shipped yet. What has shipped is never in a later release. A repository inside the project, such as `tests/`, isn't released with it, and the question names it.

## Before it starts

It stops before it asks anything when:

- nothing on this branch is finished;
- a Cadence agent or another session is still working;
- something is uncommitted, or a merge is open, in the project;
- the remote can't be reached;
- your main branch has commits that aren't on the remote;
- Cadence can't tell which branch is your main one. Set `git.base_branch`.

The version has to be a name git can use as a tag, and no tag or branch may have it already.

## What it does

1. With `git.release_files` on, sets the version in your files and commits them on your branch. See [Git and publishing](../configuration/git.md).
2. Brings your main branch up to the remote's and merges your branch into it, as one merge commit called "Release v7.0.0".
3. Tags that commit. The tag lists the items under their epics.
4. Pushes the main branch, then the tag. Without a remote it stops after the tag.

You're back on your own branch as soon as it's merged and tagged, and the branch stays. When git refuses the merge, the tag or the commit with the new version, your branch, your files, the items and the tag are as they were.

## A main branch that only takes requests

Going through a request works on GitHub only for now, with `gh` installed and signed in. Cadence pushes the release to `cadence/publish-v7.0.0`, opens a request called "Release v7.0.0", waits for the required checks, merges it with a merge commit and then pushes the tag. Your main branch gets two merge commits: the tagged one and GitHub's own.

On another host, open the request yourself, merge it with a merge commit, and run `/cadence:cad-release` again to push the tag. A repository that takes no merge commits can't be released this way, because a squash or a rebase leaves the tagged commit off the main branch.

## While it's on its way

In the terminal a panel shows how far it is: the checks, the merge, the tag and the release job, which is a GitHub workflow that starts on tags. You can keep working in the chat, and closing the panel doesn't stop the release. Quitting the session does, and running the command again goes on. From your phone or in a headless run there's no panel, and Claude makes the calls.

When a required check fails, Claude says why and asks whether to fix it. After your yes it commits the fix on the released branch and runs the release again. When the release job fails, the tag stays on the remote, and you get the link to rerun it.

## A release that stops partway

Run `/cadence:cad-release` again, from any branch. It goes on with the release that isn't published yet, under its version. It merges again only when the released branch has something new or someone else's commits reached the main branch first, and takes along what you've finished since. Another version is refused until that one is out.

## Next

Urgent fixes between releases go through `/cadence:cad-task`, which works from the main branch. [Finish and publish](../working/publish.md) covers everything that isn't a release.
