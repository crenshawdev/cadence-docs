# Commands

Use the full `/cadence:cad-` name in Claude Code. Square brackets below mean an optional argument; angle brackets name a value you supply. `N` is a phase number. Commands that accept an optional phase use the current phase when they can resolve one, or ask when they can't.

Each table's Path column says which path a command belongs to:

- **Agile:** the command belongs to the agile path.
- **Old:** the command runs on an old-path project and stops on an agile one.
- **Both:** the command runs on either.

The commands do different kinds of work. Execution, task work, fixes, pausing and rollback can make commits. Setup and planning can commit project records. Landing publishes only through its chosen or explicitly authorized path. A slash command isn't inherently read-only.

## The agile path

A project is on this path or on the old path, one or the other. The tables below this one list the old path's commands and the ones that run on both, and each table's Path column says which.

| Command | Path | Arguments | What it does |
|---|---|---|---|
| `/cadence:cad-agile` | Agile | `[--brief <design folder>]` | Adds an epic from a Seldon design, or from its own questions, while other work is open, and refuses a design already added. The first run asks the setup questions once. On an old-path project it waits until the release has landed: no cycle open (`/cadence:cad-milestone` closes one), no deferred finding waiting for a ruling and no carried risk rulings, which `/cadence:cad-land` clears. Then it lists what it moves into `.planning/_archive-old-path/`, what it leaves and what it copies, asks first, moves the files with their names and layout unchanged, and commits. The copy keeps the open work: open captures become backlog items, the open requirements and the highest number of each prefix go to the agile path's requirements file, and the project file and the two ledgers of what was declined and filed are copied. `config.json`, `records/codemap`, `seldon/` and any file Cadence didn't write stay where they are. In a folder with no old-path files it marks the project as on the agile path. After either, the old path's commands refuse the project, and only `/cadence:cad-why` reads the archive. On a project the agile path of Cadence 4.5.0 to 4.7.0 made, it offers to convert it, and the old path's commands and `/cadence:cad-release` refuse that project until then; converting makes the open release one epic, turns each unfinished story, and each unfinished epic not yet cut into stories, into a backlog item, and archives finished work inside `.planning/agile/`. |
| `/cadence:cad-backlog` | Agile | `[<entry> to top]`, `[<entry> to <position>]`, `[<entry> before <entry>]`, `[<entry> after <entry>]`, or `[drop <item>]` | Shows the backlog in order, one numbered line per entry. With one move or one drop it makes that change, commits `.planning/agile/backlog.json` unless `planning.commit_docs` is false, and shows the new order. A drop takes one item, never a story, and its ID is never used again. |
| `/cadence:cad-next` | Agile | | Takes the agile path's next step. When refinement is next, it runs on the release branch, which the first run makes from the main branch, and says how many entries at the top of the backlog it will refine and why, and lets you change the number. It proposes each story with its acceptance lines, files, builds-on and size, asks you to approve the sizes, splits an L, then moves the stories to ready, commits and stops. Sprint planning lists the ready stories with their sizes, marks the set it suggests and why, and your pick becomes a planned sprint. A build works the next wave of the sprint's stories on the sprint's branch, each planned just before it's built and done only when its acceptance lines pass, and one run builds one wave. A run that plans stories ends once their plans are saved, without building them, and the next run builds them. When the review is next, it shows what the sprint delivered and asks whether you accept it: an accepted sprint lands on the release branch, and when something isn't right you choose between sending it back and fixing it inside the sprint. When the retrospective is next, it runs on the release branch once the review has finished: it shows the sprint's evidence, drafts what went well, what could be better and what to change next for you to approve, puts each change in the backlog, makes a lesson a standing rule only once it has happened in two sprints and shows in a commit, and closes the sprint. It refuses while setup is unanswered and points to `/cadence:cad-agile`. |
| `/cadence:cad-release` | Agile | | Cuts a release when you decide to. It ships everything accepted since the last release under the version its release branch was named for, and shows the stories by epic and which requirements ship and which are still open without stopping for the open ones. It writes the notes from the stories, commits them on the release branch, merges the release branch into main as one merge commit naming the version, and tags that commit with the notes as the tag's message. Then it deletes the release branch here and on its remote, so the next `/cadence:cad-next` asks for the next version and makes a new branch. Unfinished epics stay open and nothing is closed. The remote branch's delete is its only push, and `/cadence:cad-land` pushes main and the tag. A run stopped partway is finished by the next one. |

## Start and build

| Command | Path | Arguments | What it does |
|---|---|---|---|
| `/cadence:cad-new-project` | Old | `[--research] [--brief <file or design folder>]` | Establish the project, requirements and roadmap. `--research` requests research; `--brief` starts from decisions already written down. A Seldon design folder after `--brief` starts the project from the design. |
| `/cadence:cad-adopt` | Old | None | Read an existing repository and establish its project record and remaining-work roadmap. |
| `/cadence:cad-context` | Old | `[N]` | Settle phase decisions and acceptance criteria. Writes `CONTEXT.md`; optional before planning. |
| `/cadence:cad-plan` | Old | `[N] [--skip-check] [--inline] [--gaps]` | Create executable plans. `--skip-check` bypasses the optional checker, `--inline` is retired and only prints that the planner writes every plan, and `--gaps` plans outstanding verification gaps. Plan review is separate. |
| `/cadence:cad-map` | Both | None | Build or refresh the code map: what the code is, what touches what and which tests pin it. Runs only with `planning.code_map` on, and starts nothing until you type a yes, on a refresh too. To cut the modules afresh, remove the stored list with `rm .planning/records/codemap/index.json`. |
| `/cadence:cad-execute` | Old | `[N] [--rerun]` | Execute plans, run checks and commit tasks. Normally it checks for already completed work; `--rerun` explicitly requests replay. |
| `/cadence:cad-verify` | Old | `[N] [--sweep] [--deep]` | Verify acceptance criteria and record results. With a testing policy, required checks are automated and CI-only work stays pending. `--deep` requests the goal-backward pass; `--sweep` checks across phases. |
| `/cadence:cad-task` | Both | `[task description] [--plan]` | Implement a small off-roadmap task with commits. `--plan` asks for a plan for multi-step work. On an agile project every task is an urgent fix: it branches off main, merges into main, then pulls main into the release branch. When the two collide it lists the conflicted files and offers an agent or you to fix them. Work that isn't urgent goes to `/cadence:cad-capture`. It pushes nothing. |
| `/cadence:cad-spike` | Both | `<question or hypothesis>` | Run a time-boxed experiment and record a verdict in `SPIKE.md`. Its throwaway code is exempt from the project testing policy. |

See [plan and execute](../working/plan-execute.md) and [verify results](../working/verify.md) for the normal sequence. A request for `--deep` still respects `workflow.verifier=false`.

## Review and investigate

| Command | Path | Arguments | What it does |
|---|---|---|---|
| `/cadence:cad-plan-review` | Both | `[N or path to PLAN.md]` | Review an existing, edited or imported plan through the plan-review trigger. On an agile project it takes a plan's path, not a phase number. |
| `/cadence:cad-decision-review` | Both | `[path to decision document]` | Examine a consequential decision against the code and available evidence. |
| `/cadence:cad-minimalism-review` | Both | `[path, directory or N]` | Produce a ranked list of unnecessary code and abstractions. Applies none of its suggestions. |
| `/cadence:cad-debug` | Both | `[symptom]`, `list`, `status <slug>`, `continue <slug>`, or `--diagnose` | Investigate a defect with persistent hypotheses and reproduction evidence. `--diagnose` stops at diagnosis; the fixing path can change code and commit. |
| `/cadence:cad-coverage` | Old | `[N]` | Find requirements without meaningful regression coverage and address the gaps. Under a policy, it follows the agreed scope and stopping rule and includes the required coverage job's result. |
| `/cadence:cad-docs-verify` | Both | `[path or glob]` | Check documentation claims against code. Defaults to the README and `docs/`. Reports findings without rewriting the docs. |
| `/cadence:cad-audit` | Old | `[milestone]` | Trace active requirements through phases, plans and verification. Broken traces or coverage breaks fail the audit. |
| `/cadence:cad-why` | Both | `<path>[:<line>]` | Read the Git and planning history behind a file or line. Read-only. |

[Review findings](../working/reviews.md) explains the difference between a report, a blocking gate and work you choose to accept.

## Manage the cycle

| Command | Path | Arguments | What it does |
|---|---|---|---|
| `/cadence:cad-phase` | Old | `add [description]`, `add --brief <design folder>`, `insert <N>`, `remove <N>`, or `edit <N>` | Change the roadmap, maintaining phase numbering and references. `add --brief` adds a Seldon design's requirements and phases to a project that already exists. |
| `/cadence:cad-milestone` | Old | `[version or next-milestone name]` | Audit and close a cycle, update the live project record and handle applicable release preparation. With unattended closing authorized, it can continue into landing. |
| `/cadence:cad-land` | Both | `[base branch]` | Report Git state and publish through your selected mechanism or the authorized unattended path. It can push, create a PR/MR, merge, tag and clean up, depending on that path. |
| `/cadence:cad-undo` | Old | `<N> [--no-commit]` | Revert the phase commits identified from its summary, after showing the scope and checking for dirty state. `--no-commit` leaves the combined revert uncommitted. |
| `/cadence:cad-pause` | Old | `[resume note]` | Preserve work with a WIP commit when needed and commit a paused state cursor. Resume through progress. |

See [finish and publish](../working/publish.md) before using the closing commands. Pausing and undoing also change repository state; they aren't status queries.

## Find your place and configure

| Command | Path | Arguments | What it does |
|---|---|---|---|
| `/cadence:cad-progress` | Old | `[--stats]` | Derive the project state and offer the next action. The normal path can reconcile the cursor; `--stats` is a read-only view. |
| `/cadence:cad-report` | Old | None | Deprecated. Prints one line saying so and reads nothing. |
| `/cadence:cad-suggest` | Old | None | Deprecated. Prints one line saying so and reads nothing. |
| `/cadence:cad-capture` | Both | `[todo, seed or note] <text> [--phase N] [--cadence]` | Save an idea without changing the current task's scope. On an agile project it adds the text as an item at the bottom of the backlog, and the kinds and `--phase` don't apply. `--cadence` writes to the Cadence-wide queue beside your global configuration. |
| `/cadence:cad-config` | Both | `[key=value ...]`, `<a sentence>`, `--walk`, `--review [redetect]`, `--surfaces`, `--testing`, or `--roles [--global]` | Configure the project through the full `--walk`, a direct setting or a guided setup. With the menu on (`workflow.config_menu=true`, off by default), no arguments opens six groups of settings and a sentence says what to change; with it off, no arguments opens the walk. See the [configuration reference](../configuration/index.md). |
| `/cadence:cad-health` | Old | None | Report structural problems in `.planning/`, configuration and the active testing-policy setup. |
| `/cadence:cad-help` | Both | `[command name]` | Show the command reference inside a session, or help for one command. |

Provider consultation and automatic review triggers are capabilities used by these commands, not additional standalone commands.
