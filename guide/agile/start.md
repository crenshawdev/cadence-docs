# Start the agile path

The agile path takes work from an epic, through a backlog of stories, to planned sprints, a review and a release. One command starts it and adds each epic.

```text
/cadence:cad-agile
```

Run it in the project's directory. You can run it again later to add another epic, even while other work is open.

## The setup questions

The first run asks for the settings a project can't do without. It asks only what isn't saved yet, and when there's only one possible answer it says what it chose and goes on. Every question comes before anything is written. They cover:

- **Reviewers.** Claude reviews your work by default. Cadence looks for keys for OpenAI, Gemini, DeepSeek and DeepInfra, and offers the ones that answered as a second opinion. An outside model is sent the plan or the change it reviews, so it reviews here only once your own config names it too, and `/cadence:cad-config --review` does that.
- **Where the repository is hosted.** GitHub, GitLab, Forgejo or Gitea. With no `origin`, Cadence offers to create a private repository, or goes on without one.
- **Risky areas.** Which kinds of change always get a review: logins, database changes, money, concurrency, destructive operations, secrets, public APIs and untrusted input. Cadence scans the project and says what it found, and recommends all eight, because an area it didn't find can still matter.
- **Git name and email,** when Git doesn't have them. They're saved in this repository's Git config.
- **Records.** Asked when Git ignores `.planning/` while records are set to be committed. Keep them local, or stop and change what Git ignores.
- **Testing policy.** Cadence recommends one, and you accept or adjust it, as [Agree on a policy](../testing/policy.md) describes. A project with no code yet is asked what stack it will use first. If your CI has no coverage job, an item to build one goes to the top of the backlog.

A run that stops partway keeps what it wrote, and the next one asks only what's still open.

Setup doesn't ask about a version. The first `/cadence:cad-next` that needs the release's branch asks for that.

## Add an epic from questions

With no argument, Cadence asks what the epic is called and what it should achieve. Then it asks for rough items one at a time, each with what must be true when it's done, until you say that's all. Refinement cuts them into stories later, so they can stay rough.

## Add an epic from a Seldon design

If you've already worked the idea through in Seldon, start from the design instead:

```text
/cadence:cad-agile --brief <design folder>
```

The folder is the one holding `brief.md`, `prd.md`, `spine.md` and `epics.md`. The design's title becomes the epic's name and the brief's Solution its outcome. Each section of `epics.md` becomes a backlog item in the same order, with its boundaries, what it depends on, its done-when lines, its requirements and the decisions that apply to it. Cadence refuses a design with a problem in it, or one that was added before, and says what to change.

## Where the items go

When the backlog already holds something, Cadence asks whether the new items go at the top or the bottom, and recommends neither. Pick the top when the epic matters more than what's there.

## What the run leaves

- The epic, in `.planning/agile/epics/<epic>/epic.json`.
- Its items, in `.planning/agile/backlog.json`.
- A commit for the epic, and on the first run one before it for the setup, unless you keep records local. Nothing is pushed.

On a protected branch such as `main`, Cadence asks before it commits there. When a commit is refused, what was written stays, and the next run commits it without adding the epic twice.

`/cadence:cad-next` is next. The items are still rough, so it usually starts by [refining them into stories](backlog.md).
