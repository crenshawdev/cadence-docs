# Start the agile path

The agile path takes work from an epic, through a backlog of stories, to planned sprints. One command starts it and adds each epic.

```text
/cadence:cad-agile
```

Run it in the project's directory. You can run it again later to add another epic, even while other work is open. An old-path project is asked before anything is moved.

## The setup questions

The first run asks the setup questions once, all of them before anything is written, and asks only those the project hasn't answered. They come in this order:

1. **Reviewers.** Which outside models review your work beside Claude, or Claude alone. A model you pick reviews here only while your user-wide settings name it too, and `/cadence:cad-config --review` does that.
2. **Forge.** Where the repository is hosted, and whether Cadence should create it when `origin` names nothing. Setup needs `gh`, `glab` or `tea` on PATH, and without one it stops before the first question, with nothing written. Picking "None of these" stops it with nothing written too.
3. **Risky areas.** Which kinds of risky change get an extra review. Cadence scans the project first and recommends a set.
4. **Release branch.** The release branch's name. This records the name and doesn't create the branch. A protected branch's name, `cadence`, or a name that starts with `cadence/sprint-` or `cadence/fix-` is recorded but doesn't count as an answer, so `/cadence:cad-next` refuses with setup still open and the next `/cadence:cad-agile` asks again.
5. **Git name and email.** The identity your commits in this project carry. Both are written to this repository's git config and nowhere else.
6. **Records.** Asked only when git ignores the planning folder while records are set to be committed. You keep the records local, so Cadence commits none of them, or you stop and change what git ignores.
7. **Testing policy.** Last. Cadence recommends one and you accept or adjust it, as [Start or adopt a project](../getting-started/start.md) describes.

A run stopped partway keeps what it wrote. The next run asks only what is still open.

## Add an epic from questions

With no argument, Cadence asks for the epic's name and what it achieves. It then asks for the epic's rough items one at a time, each with what must be true when it is done, until you say that's all.

An item can be rough. Refinement cuts it into stories later.

## Add an epic from a Seldon design

If you've already worked the idea through in Seldon, start from the design instead:

```text
/cadence:cad-agile --brief <design folder>
```

The folder is the one holding `brief.md`, `prd.md`, `spine.md` and `epics.md`. The design's title becomes the epic's name, and each section of `epics.md` becomes an item in the backlog. A design that is already added is refused, and nothing is written.

## Where the items go

Before it adds the epic, Cadence asks once whether its items go at the top or the bottom of the backlog, and recommends neither. Pick the top when the epic matters more than what the backlog already holds, such as todos a switch carried in.

## What the run leaves

- The epic's record, under `.planning/agile/epics/`.
- Its items in `.planning/agile/backlog.json`.
- Unless records are kept local, a commit that adds the epic, and on the first run a commit before it that starts the agile path. Nothing is pushed.

By default, Cadence asks before each commit on a protected branch, such as `main`. At the epic's commit you choose: make the release branch and commit there, commit here anyway, or stop. On a branch that is neither protected nor the release branch, it commits without asking, and after a first run there the next `/cadence:cad-next` refuses until you merge that branch into main.

The run ends by naming `/cadence:cad-next` as the next step. The items are still rough, so that step is to [order the backlog and refine the top of it into stories](backlog.md).
