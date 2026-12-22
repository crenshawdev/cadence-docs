# Commands

Use the full `/cadence:cad-` name in Claude Code. Square brackets mean an optional argument, and angle brackets name a value you supply.

`/cadence:cad-task`, `/cadence:cad-debug`, `/cadence:cad-spike`, the reviews and `/cadence:cad-land` also work in a repository with no Cadence project.

Builds and fixes commit code. No command commits a planning record: they're saved in [the database](../how-it-works/records.md). Only `/cadence:cad-land` publishes your work. The read-only ones say so below.

## The agile path

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-agile` | `[--brief <design folder>]` | Adds an epic and its rough items, from a Seldon design or from your answers. The first run in a project asks the setup questions that aren't answered yet. It also brings over a project from an earlier Cadence: one planned in phases, or one made by 4.5.0 to 4.7.0. It shows what it will move and asks first, and the unfinished work becomes backlog items. [Start the agile path](../agile/start.md) and [Switch or convert a project](../agile/switching.md) have the detail. |
| `/cadence:cad-backlog` | `[<entry> to top]`, `[<entry> to <position>]`, `[<entry> before <entry>]`, `[<entry> after <entry>]`, `[drop <item>]` or `[edit <item> <done-when lines>]` | Shows the backlog in order. With an argument it makes that one change and shows the new order. Only an item can be dropped or edited, never a story. An edit replaces all of the item's done-when lines, in any open sprint too. |
| `/cadence:cad-next` | | Takes the project's next step, which a script works out from the records: [refinement](../agile/backlog.md), [sprint planning](../agile/sprint-planning.md), a [build](../agile/build.md), the [sprint's review](../agile/review.md) or the [retrospective](../agile/retrospective.md). One step a run. It says so when nothing is waiting, and points to `/cadence:cad-agile` while setup is unanswered. |
| `/cadence:cad-release` | | Cuts a [release](../agile/release.md) when you decide to. It ships the stories accepted since the last one under the version their branch was named for, merges that branch into the main branch, tags the merge with notes made from the stories, and deletes the branch here and on its remote. `/cadence:cad-land` publishes the result. |

## Work outside a sprint

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-task` | `[task description] [--plan]` | Does one small piece of work now, committed and checked. `--plan` writes a plan first, and Cadence also chooses that when the order of the steps matters. Work the size of a feature is refused. On an agile project a task is an urgent fix: it branches off the main branch, merges into it after you say yes, and is pulled into the open release's branch. If that pull collides, it lists the files and offers an agent or leaves them to you. Work that isn't urgent goes to `/cadence:cad-capture`. It pushes nothing. |
| `/cadence:cad-spike` | `<question>` | Answers one question with a throwaway experiment. You agree on what would settle it and on a limit, in time or in tries. The verdict is saved with the spike's note. |

## Review and investigate

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-plan-review` | `<path or task name>` | Reviews a plan before anyone builds from it: one written by hand, imported or just edited, or a saved task's. It follows the plan review's gate, so it does nothing while `review.triggers.plan.gate` is `off`. |
| `/cadence:cad-decision-review` | `[path]` | Tries to prove one decision wrong, and checks each objection against the code and the documentation. With no objection, it checks what the decision rests on. Changes nothing. |
| `/cadence:cad-minimalism-review` | `[path or directory]` | Lists code that works and doesn't need to exist, the biggest saving first. Changes nothing. |
| `/cadence:cad-debug` | `<symptom> [--diagnose]`, `list`, `status <slug>` or `continue <slug>` | Finds a bug's cause before changing anything, and saves what it learned, so a `/clear` loses nothing. It asks before each fix, and commits one that works. `--diagnose` stops at the cause. |
| `/cadence:cad-docs-verify` | `[path or glob]` | Checks what the docs claim about paths, commands, names and settings against the code. With no path it takes the README, the other user pages and `docs/`. Changes nothing. |
| `/cadence:cad-why` | `<path>[:<line>]` | Says why a file or a line is the way it is: the commits behind it, with the story, task, decision and review each belongs to. Read-only. |

[Review findings](../working/reviews.md) says what the gates do with what a review finds.

## Publish

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-land` | `[base branch]` | Shows where the work stands and the issues its commits name, then publishes it the way you pick: push, open a request, tag, or leave it local. A release that isn't published yet comes first. With `git.auto_close` on at the top of your config file and in the project's section, it opens the request, merges it and cleans up by itself. It always asks before it pushes a tag. |

See [finish and publish](../working/publish.md) before using it.

## Capture and configure

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-capture` | `<text>`, or `--cadence [todo, seed or note] <text>` | Adds the text as an item at the bottom of the backlog, and the work you were doing goes on. `--cadence` is for something about Cadence itself, and saves it to a list beside your own config. |
| `/cadence:cad-config` | `[<key>=<value> ...]`, `<a sentence>`, `--walk`, `--review [redetect]`, `--surfaces`, `--testing` or `--roles [--global]` | Shows and changes the settings, and shows each change before it saves. With the menu on (`workflow.config_menu=true`, off by default), no argument opens six groups, and a sentence finds the settings you mean. With it off, no argument opens the walk through every setting. `--review` sets up outside models, `--surfaces` picks the risky areas, `--testing` sets the testing policy, and `--roles` sets the model and effort of each agent. See the [configuration reference](../configuration/index.md). |
| `/cadence:cad-help` | `[command name]` | Shows a short command reference in the session, or one command's entry. Read-only. |
