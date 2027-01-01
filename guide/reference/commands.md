# Commands

Use the full `/cadence:cad-` name in Claude Code. Square brackets mean an optional argument, and angle brackets name a value you supply.

Builds and fixes commit code. No command commits a planning record: they're saved in [the database](../how-it-works/records.md). `/cadence:cad-release` publishes a release, and any other push is your own.

## The agile path

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-agile` | `[title]`, or `edit <epic> [--initiative <number or none>] [--catch-all <yes or no>] [--review <date or none>] [--branch <name>] [<what should change>]` | Adds an epic from your answers: its title, what it should achieve, whether it's a catch-all and when to review it, and whether it's part of an initiative. `edit` changes one. The flags are saved at once, and for a new title or description Claude writes the text and you say yes to it. The first run in a project asks the setup questions once. `/cadence:cad-backlog` and `/cadence:cad-next` read what it saves. [Start the agile path](../agile/start.md) has the detail. |
| `/cadence:cad-backlog` | none, `add [--story, --bug or --spike] [--epic <number>] <line>`, `<item> to top`, `<item> to <place>`, `<item> before <item>`, `<item> after <item>`, `drop <item>`, or `edit <item> [--story, --bug or --spike] [--epic <number>] [<what should change>]` | Shows the backlog in order, in a full window where you move and drop items from the keyboard, or printed where the window can't open. With an argument it adds, moves, drops or changes one item. It asks before it drops one, and for new text Claude writes it and you say yes to it. [The backlog](../agile/backlog.md) has the detail. |
| `/cadence:cad-next` | none, `<item>`, or `epic <number>` | Shows what you can start: the backlog with what's ready marked, and the open epics with no stories yet, in a window where the window can open. For an item that isn't ready, or an epic with no stories, Claude drafts the stories and only the ones you say yes to are saved. Picking a bug asks first, once, whether it goes in this release or in a patch release. The first bug for a patch asks what the patch branch should be called, and the next ones go onto it until it's released. The first pick from an epic asks which branch its work goes on and switches to it, unless it's a bug that goes in a patch. When a ready story or bug needs a new class or changes what one does, you see the design in a window first and say whether it's how you'd do it. Then it's planned, you rule on the plan's choices (for a rare case that puts no work and no security at risk, the planner's pick counts), and it's built on a branch of its own, reviewed, checked and merged into the epic's branch, or into the patch branch for a bug in a patch. For a [spike](../agile/backlog.md#run-a-spike), Claude shows what it'll try, finds out after your yes, and the item is closed with the answer. [Plan and build](../agile/build.md) has the detail. |
| `/cadence:cad-release` | `[<version>]` | Cuts a [release](../agile/release.md) when you decide to, and publishes it by itself. It merges the finished items of the branch you're on into the main branch, tags the merge with a list of them and pushes both. Where main only takes a request, it opens one and merges it once the checks pass, which works on GitHub only for now. It asks for the version when you don't type it. After a patch release it asks whether to bring the patch into your working branch. |

## Configure

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-config` | none, or `[--global] <setting>=<value>` | Without an argument, shows every setting with the value that counts and where that comes from. With one, saves that setting for this project, or for all projects with `--global`, and takes it out again when nothing follows the `=`. It saves right away. See the [configuration reference](../configuration/index.md). |
