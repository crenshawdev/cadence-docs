# Commands

Use the full `/cadence:cad-` name in Claude Code. Square brackets mean an optional argument, and angle brackets name a value you supply.

`/cadence:cad-task`, `/cadence:cad-debug`, `/cadence:cad-spike`, the reviews and `/cadence:cad-land` also work in a repository with no Cadence project.

Builds and fixes commit code. No command commits a planning record: they're saved in [the database](../how-it-works/records.md). Only `/cadence:cad-land` publishes your work. The read-only ones say so below.

## The agile path

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-agile` | `[title]`, or `edit <epic> [--initiative <number or none>] [--catch-all <yes or no>] [--review <date or none>] [--branch <name>] [<what should change>]` | Adds an epic from your answers: its title, what it should achieve, whether it's a catch-all and when to review it, and whether it's part of an initiative. `edit` changes one. The flags are saved at once, and for a new title or description Claude writes the text and you say yes to it. The first run in a project asks the setup questions once. `/cadence:cad-backlog` and `/cadence:cad-next` read what it saves. [Start the agile path](../agile/start.md) has the detail. |
| `/cadence:cad-backlog` | none, `add [--story, --bug or --spike] [--epic <number>] <line>`, `<item> to top`, `<item> to <place>`, `<item> before <item>`, `<item> after <item>`, `drop <item>`, or `edit <item> [--story, --bug or --spike] [--epic <number>] [<what should change>]` | Shows the backlog in order, in a full window where you move and drop items from the keyboard, or printed where the window can't open. With an argument it adds, moves, drops or changes one item. It asks before it drops one, and for new text Claude writes it and you say yes to it. [The backlog](../agile/backlog.md) has the detail. |
| `/cadence:cad-next` | none, `<item>`, or `epic <number>` | Shows what you can start: the backlog with what's ready marked, and the open epics with no stories yet, in a window where the window can open. For an item that isn't ready, or an epic with no stories, Claude drafts the stories and only the ones you say yes to are saved. Picking a bug asks first, once, whether it goes in this release or in a patch release. The first bug for a patch asks what the patch branch should be called, and the next ones go onto it until it's released. The first pick from an epic asks which branch its work goes on and switches to it, unless it's a bug that goes in a patch. When a ready story or bug needs a new class or changes what one does, you see the design in a window first and say whether it's how you'd do it. Then it's planned, you rule on the plan's choices (for a rare case that puts no work and no security at risk, the planner's pick counts), and it's built on a branch of its own, reviewed, checked and merged into the epic's branch, or into the patch branch for a bug in a patch. A spike can't run yet. [Plan and build](../agile/build.md) has the detail. |
| `/cadence:cad-release` | `[<version>]` | Cuts a [release](../agile/release.md) when you decide to, and publishes it by itself. It merges the finished items of the branch you're on into the main branch, tags the merge with a list of them and pushes both. Where main only takes a request, it opens one and merges it once the checks pass, which works on GitHub only for now. It asks for the version when you don't type it. After a patch release it asks whether to bring the patch into your working branch. |

## Work outside the agile path

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-task` | `[task description] [--plan]` | Does one small piece of work now, committed and checked. `--plan` writes a plan first, and Cadence also chooses that when the order of the steps matters. Work the size of a feature is refused. On an agile project a task is an urgent fix: it branches off the main branch, merges into it after you say yes, and is pulled into the open release's branch. If that pull collides, it lists the files and offers an agent or leaves them to you. Work that isn't urgent goes to `/cadence:cad-backlog add`. It pushes nothing. |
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
| `/cadence:cad-land` | `[base branch]` | Shows where the work stands and the issues its commits name, then publishes it the way you pick: push, open a request, tag, or leave it local. It publishes everything but releases, which `/cadence:cad-release` publishes itself. With `git.auto_close` on at the top of your config file and in the project's section, it opens the request, merges it and cleans up by itself. It always asks before it pushes a tag. |

See [finish and publish](../working/publish.md) before using it.

## Configure and get help

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-config` | `[<key>=<value> ...]`, `<a sentence>`, `--walk`, `--review [redetect]`, `--surfaces`, `--testing` or `--roles [--global]` | Shows and changes the settings, and shows each change before it saves. With the menu on (`workflow.config_menu=true`, off by default), no argument opens six groups, and a sentence finds the settings you mean. With it off, no argument opens the walk through every setting. `--review` sets up outside models, `--surfaces` picks the risky areas, `--testing` sets the testing policy, and `--roles` sets the model and effort of each agent. See the [configuration reference](../configuration/index.md). |
| `/cadence:cad-help` | `[command name]` | Shows a short command reference in the session, or one command's entry. Read-only. |
