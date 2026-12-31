# Release

A release takes what's finished on the branch you're on into your main branch under a version, and publishes it.

```text
/cadence:cad-release v7.0.0
```

You run it when you decide to. `/cadence:cad-next` never starts a release. Typed without a version, it asks for one. After a [patch](#patch-releases) it also asks whether to bring the patch into your working branch.

## What ships

On an epic's branch, the finished items of the epics that work on it, without the spikes and the bugs that go in a patch. On a patch branch, the finished bugs that go in that patch. Neither ships what has shipped before. A repository inside the project, such as `tests/`, isn't released with it, and the question names it.

## Before it starts

It stops before it asks anything when:

- nothing on this branch is finished. A patch branch that has been released and has nothing new is different: the command asks whether to bring the patch into the working branch for as long as that one doesn't have it, and only stops here once it has it;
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

## Patch releases

A bug that can't wait goes in a patch release. [`/cadence:cad-next` asks](backlog.md#pick-what-to-start-and-refine-it) which release a bug goes in, and the bugs for a patch collect on a patch branch off your main branch.

`/cadence:cad-release` on the patch branch ships the finished bugs on it as one version, and a release of the epic's branch leaves them out. A bug that's still open stays on that branch and ships the next time it's released. The repositories inside the project get the branch too, and you merge and push those yourself.

Once the patch is out, you're asked whether to bring what shipped into your working branch, the branch of an epic that still has something to ship. A release whose release job failed is out too, because the tag is on the remote by then. With more than one working branch, the question names each that doesn't have the patch, and a yes does them all. You aren't asked about one that has it already.

Say yes and the patch is merged in, and you're back on the branch you were on. A fix merged into the patch branch after the release waits for its own release. When the merge can't happen now, because an agent is at work, a merge is open, something isn't committed or Git refuses, you're told which, and nothing changes there. A branch that took the patch before Git refused another keeps it.

After "Not now", or when you close the panel, the working branch stays as it is. `/cadence:cad-release` on the patch branch asks again for as long as it doesn't have the patch. When something new is finished on the patch branch by then, you're asked once that version is out.

When the two clash, you see which files. The merge is undone before you're asked what to do:

- **Have Claude settle it.** Claude opens the merge again, keeps what both sides changed, commits it and puts you back on the branch you were on. Nobody reviews that merge, so look it over yourself.
- **I'll settle it myself.** The merge is opened again and left open on the working branch. Settle the files and commit, and it's in.
- **Not now.** Nothing more is merged.

With two working branches that clash, you're asked about the first. The other stays without the patch until you run `/cadence:cad-release` on the patch branch again.

## Next

A bug in the backlog that can't wait goes out as a [patch release](#patch-releases). [Finish and publish](../working/publish.md) covers everything that isn't a release.
