# Switch or convert a project

This page covers two moves onto the agile path: switching a project planned in phases, and converting a project the agile path of Cadence 4.5.0 to 4.7.0 made. It takes each through what the run shows, what it moves and what it leaves where it is.

```text
/cadence:cad-agile
```

Run it in the project's directory. In a folder with nothing from an earlier Cadence there's nothing to move, and [Start the agile path](start.md) takes it from there.

This Cadence keeps records in its database and doesn't work from records kept in files. Both moves still write the open work as files under `.planning/agile/`. When one puts work in the backlog, or converting makes an epic, this Cadence's commands refuse the project as still in files and say to go on with it in Cadence 6.

Until a project planned in phases is moved, the commands that work from its records, such as `/cadence:cad-next` and `/cadence:cad-task`, refuse it and point to `/cadence:cad-agile`.

## What can stop the switch

Unfinished work doesn't. The project moves over with a cycle still open, a release that hasn't landed or review findings nobody has ruled on.

The run refuses and writes nothing when something is in the way of the move. It says what it is and how to clear it:

- **`.planning/_archive-old-path/` is already there.** That is where the old files go. Move that folder aside and run it again. The exception is a switch that stopped partway, which the next run finishes by itself.
- **A file the copy writes is already in `.planning/agile/`.** Move it out of that folder and run it again.
- **The records folder, the state file or a file the copy reads is damaged or can't be read.** Put it back from git or your backup and run it again.

## What the run shows

Before it moves anything, the run lists what it will do. A line is left out when its list is empty:

```text
Archived into .planning/_archive-old-path/: <what moves>
Left where it is: <what stays>
Copied into .planning/agile/:
  <each thing copied>
```

Then it asks once and recommends neither answer:

```text
Move this project to the agile path? Unfinished phases become backlog items.
```

The answers are **Switch - move them as listed** and **Stop - nothing is written**. Stop ends the run with nothing changed.

After you answer Switch, any setup question the project hasn't answered is asked before anything moves, as [Start the agile path](start.md) describes.

## What is archived

The phase project's own files and folders move into `.planning/_archive-old-path/`, with their names and layout unchanged:

- The project file, the requirements file, the roadmap and the state file, and the `phases/` folder.
- The capture file and the archive file.
- The `tasks/`, `spikes/`, `debug/` and `research/` folders.
- The review, adjudication and deferred findings files that reviews leave at the top of the planning folder, and the `_archive-*` folders earlier archives made.
- The run and read logs.
- Everything in `records/` except `codemap`.

The state file is replaced by a marker that says the project is on the agile path, and the old state's copy goes to the archive.

## What is copied

Six of those files, and any review findings nobody ruled on, carry open work, and the switch copies it into `.planning/agile/`. The copied files are archived as well, so the archive stays whole.

- **The project file.** Its sections, What This Is, Core Value, Out of Scope, Constraints and Key Decisions, go to `.planning/agile/project.md`.
- **The requirements file.** The open requirements go to `.planning/agile/REQUIREMENTS.md`, with the highest ID of each prefix the old file used, so a new requirement's ID counts past it.
- **The roadmap.** Each phase that isn't checked off becomes an item in the backlog. The item takes the phase's name, its description becomes the outcome, and its success criteria become the done-when lines.
- **Review findings nobody ruled on.** Those in the old deferred queue become one item in the backlog. Its outcome names each archived file that holds them, and its done-when line is that each finding in those files is fixed, filed or declined.
- **The capture file.** Each open capture becomes an item in the backlog. The item is named by the todo's first sentence, with a leading `(backlog)` tag dropped and a long name cut near 100 characters, and the todo's whole text becomes the item's outcome, which refinement reads.
- **The declined ledger.** `records/DECLINED.md` is copied to `.planning/agile/declined.md`.
- **The filed ledger.** `records/FILED.md` is copied to `.planning/agile/filed.md`.

In the backlog the unfinished phases come first, then the findings item, then the captures.

## What stays

`config.json`, `seldon/` and `records/codemap` stay, and so does anything at the top of `.planning/` whose name isn't one of the above. The switch goes by name and place, so a file you put in `records/`, or gave one of those names, moves with the rest. The list it shows first is where you'd see that.

## What the run leaves

- The old files in the archive, and the open work copied into `.planning/agile/`.
- No commit of them. Git shows the files it tracked at the old places as changed, and committing them is yours to do. A testing policy that setup wrote is committed. Nothing is pushed.
- A report of how many paths were archived and how many things were copied.

A switch stopped partway is finished by the next `/cadence:cad-agile`.

`/cadence:cad-why` still reads the archive, so the history stays answerable. The run then says how many items the backlog holds and asks whether you want to add an epic now. When work was carried over, answer no and go on in Cadence 6.

## Convert a project the 4.5.0 to 4.7.0 agile path made

A project the agile path of Cadence 4.5.0 to 4.7.0 made isn't planned in phases, so the switch above doesn't apply to it. The commands that work from its records refuse it until it is converted, and `/cadence:cad-agile` offers that.

The run says in one line what converting does, then asks once and recommends neither answer:

```text
Convert this project to the agile path of this Cadence? Its other commands refuse it until you do.
```

The answers are **Convert - as described** and **Stop - nothing is written**. Stop ends the run with nothing changed. After you answer Convert, any setup question the project hasn't answered is asked before anything is written, as [Start the agile path](start.md) describes.

Converting makes this:

- The open release becomes one epic. With none open, no epic is made.
- Each unfinished story becomes an item in the backlog.
- Each unfinished epic that isn't yet cut into stories becomes an item in the backlog.
- Each open capture in the old capture file, `.planning/agile/backlog.md`, becomes an item in the backlog, named and given an outcome as a switch does.
- A new `.planning/agile/REQUIREMENTS.md` holds the requirements still open, with the highest ID of each prefix the project used, so a new requirement's ID counts past it.
- The 4.5.0 to 4.7.0 files are archived at `.planning/agile/_archive-4.5/`, with names and layout unchanged: `epics/`, `releases/`, `release.md`, `project.md`, the old capture file `backlog.md` and the old `REQUIREMENTS.md`.

No new `project.md` is written. `tasks/`, `filed.md` and `declined.md` stay where they are.

If `.planning/agile/_archive-4.5/` is already there, or a record can't be read, the run refuses, names it and writes nothing. Clear that and run it again.

Converting commits none of this. Git shows the files it tracked at the old places as changed, and committing them is yours to do. Nothing is pushed. The run reports the epic it made, how many backlog items it made and how many paths it archived. It then asks whether to add an epic now, as after a switch.

A conversion stopped partway is finished by the next `/cadence:cad-agile`. When it stopped before the project was marked as on the agile path, that run asks the Convert question again first, and Convert finishes it.
