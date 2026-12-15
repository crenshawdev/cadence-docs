# Commands

Use the full `/cadence:cad-` name in Claude Code. Square brackets below mean an optional argument; angle brackets name a value you supply.

`/cadence:cad-task`, `/cadence:cad-debug`, `/cadence:cad-spike`, the reviews and `/cadence:cad-land` also work in a repository with no Cadence project.

The commands do different kinds of work. A build, task work and fixes can make commits. Setup and planning can commit project records. Landing publishes only through its chosen or explicitly authorized path. A slash command isn't inherently read-only.

## The agile path

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-agile` | `[--brief <design folder>]` | Adds an epic from a Seldon design, or from its own questions, while other work is open, and refuses a design already added. The first run asks the setup questions once. On a project planned in phases it lists what it moves into `.planning/_archive-old-path/`, what it leaves and what it copies, asks first, moves the files with their names and layout unchanged, and commits. The copy keeps the open work: each unfinished phase becomes a backlog item with its success criteria as its done-when lines, review findings nobody ruled on become one backlog item naming the archived files, open captures become backlog items, the open requirements and the highest number of each prefix go to the agile path's requirements file, and the project file and the two ledgers of what was declined and filed are copied. `config.json`, `records/codemap`, `seldon/` and any file Cadence didn't write stay where they are. In a folder with no phase files it marks the project as on the agile path. Only `/cadence:cad-why` reads the archive. On a project the agile path of Cadence 4.5.0 to 4.7.0 made, it offers to convert it, and its other commands refuse that project until then; converting makes the open release one epic, turns each unfinished story, and each unfinished epic not yet cut into stories, into a backlog item, and archives finished work inside `.planning/agile/`. |
| `/cadence:cad-backlog` | `[<entry> to top]`, `[<entry> to <position>]`, `[<entry> before <entry>]`, `[<entry> after <entry>]`, or `[drop <item>]` | Shows the backlog in order, one numbered line per entry. With one move or one drop it makes that change, commits `.planning/agile/backlog.json` unless `planning.commit_docs` is false, and shows the new order. A drop takes one item, never a story, and its ID is never used again. |
| `/cadence:cad-next` | | Takes the agile path's next step. When refinement is next, it runs on the release branch, which the first run makes from the main branch, and says how many entries at the top of the backlog it will refine and why, and lets you change the number. It proposes each story with its acceptance lines, files, builds-on and size, asks you to approve the sizes, splits an L, then moves the stories to ready, commits and stops. Sprint planning lists the ready stories with their sizes, marks the set it suggests and why, and your pick becomes a planned sprint. A build works the next wave of the sprint's stories on the sprint's branch, each planned just before it's built and done only when its acceptance lines pass, and one run builds one wave. A run that plans stories ends once their plans are saved, without building them, and the next run builds them. When the review is next, it shows what the sprint delivered and asks whether you accept it: an accepted sprint lands on the release branch, and when something isn't right you choose between sending it back and fixing it inside the sprint. When the retrospective is next, it runs on the release branch once the review has finished: it shows the sprint's evidence, drafts what went well, what could be better and what to change next for you to approve, puts each change in the backlog, makes a lesson a standing rule only once it has happened in two sprints and shows in a commit, and closes the sprint. It refuses while setup is unanswered and points to `/cadence:cad-agile`. |
| `/cadence:cad-release` | | Cuts a release when you decide to. It ships everything accepted since the last release under the version its release branch was named for, and shows the stories by epic and which requirements ship and which are still open without stopping for the open ones. It writes the notes from the stories, commits them on the release branch, merges the release branch into main as one merge commit naming the version, and tags that commit with the notes as the tag's message. Then it deletes the release branch here and on its remote, so the next `/cadence:cad-next` asks for the next version and makes a new branch. Unfinished epics stay open and nothing is closed. The remote branch's delete is its only push, and `/cadence:cad-land` pushes main and the tag. A run stopped partway is finished by the next one. |

## Work outside a sprint

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-task` | `[task description] [--plan]` | Implement a small task with commits. `--plan` asks for a plan for multi-step work. On an agile project every task is an urgent fix: it branches off main, merges into main, then pulls main into the release branch. When the two collide it lists the conflicted files and offers an agent or you to fix them. Work that isn't urgent goes to `/cadence:cad-capture`. It pushes nothing. |
| `/cadence:cad-spike` | `<question or hypothesis>` | Run a time-boxed experiment and record a verdict in `SPIKE.md`. Its throwaway code is exempt from the project testing policy. |

## Review and investigate

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-plan-review` | `<path to PLAN.md>` | Review an existing, edited or imported plan through the plan-review trigger. |
| `/cadence:cad-decision-review` | `[path to decision document]` | Examine a consequential decision against the code and available evidence. |
| `/cadence:cad-minimalism-review` | `[path or directory]` | Produce a ranked list of unnecessary code and abstractions. Applies none of its suggestions. |
| `/cadence:cad-debug` | `[symptom]`, `list`, `status <slug>`, `continue <slug>`, or `--diagnose` | Investigate a defect with persistent hypotheses and reproduction evidence. `--diagnose` stops at diagnosis; the fixing path can change code and commit. |
| `/cadence:cad-docs-verify` | `[path or glob]` | Check documentation claims against code. Defaults to the README and `docs/`. Reports findings without rewriting the docs. |
| `/cadence:cad-why` | `<path>[:<line>]` | Read the Git and planning history behind a file or line. Read-only. |

[Review findings](../working/reviews.md) explains the difference between a report, a blocking gate and work you choose to accept.

## Publish

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-land` | `[base branch]` | Report Git state and publish through your selected mechanism or the authorized unattended path. It can push, create a PR/MR, merge, tag and clean up, depending on that path. |

See [finish and publish](../working/publish.md) before using it.

## Capture and configure

| Command | Arguments | What it does |
|---|---|---|
| `/cadence:cad-capture` | `<text>`, or `--cadence [todo, seed or note] <text>` | Save an idea without changing the current task's scope. It adds the text as an item at the bottom of the backlog. `--cadence` writes to the Cadence-wide queue beside your global configuration. |
| `/cadence:cad-config` | `[key=value ...]`, `<a sentence>`, `--walk`, `--review [redetect]`, `--surfaces`, `--testing`, or `--roles [--global]` | Configure the project through the full `--walk`, a direct setting or a guided setup. With the menu on (`workflow.config_menu=true`, off by default), no arguments opens six groups of settings and a sentence says what to change; with it off, no arguments opens the walk. See the [configuration reference](../configuration/index.md). |
| `/cadence:cad-help` | `[command name]` | Show the command reference inside a session, or help for one command. |

Provider consultation and automatic review triggers are capabilities used by these commands, not additional standalone commands.
