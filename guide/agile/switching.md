# Switch or convert a project

This page takes an old-path project over to the agile path: what the switch waits for, what it shows, what it moves, what it copies and what it leaves where it is.

```text
/cadence:cad-agile
```

Run it in the project's directory. In a folder with no old-path files there's nothing to move, and the run marks the project as on the agile path. [Start the agile path](start.md) takes it from there.

## What the switch waits for

The old release has to have landed. While it hasn't, the run refuses and writes nothing. It says what is in the way and names the command that clears it:

- **A cycle is open.** `/cadence:cad-milestone` closes it.
- **Deferred findings are waiting for a ruling.** The old release left deferred finding files nobody ruled on, or ones that can't be read. `/cadence:cad-land` rules them.
- **Risk rulings are carried for a land that hasn't run.** `/cadence:cad-land` lands the release.

If you landed that release by hand, remove the leftover files, or the folder of carried risk rulings, and run it again.

The run also refuses when `.planning/_archive-old-path/` is already there, since that is where the old files go. Move that folder aside and run it again.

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
Move this project to the agile path? The old path's commands stop working here.
```

The answers are **Switch - move them as listed** and **Stop - nothing is written**. Stop ends the run with nothing changed.

After you answer Switch, any setup question the project hasn't answered is asked before anything moves, as [Start the agile path](start.md) describes.

## What is archived

The old path's own files and folders move into `.planning/_archive-old-path/`, with their names and layout unchanged:

- The project file, the requirements file, the roadmap and the state file, and the `phases/` folder.
- The capture file and the archive file.
- The `tasks/`, `spikes/`, `debug/` and `research/` folders.
- The review, adjudication and deferred findings files that reviews leave at the top of the planning folder, and the `_archive-*` folders earlier archives made.
- The run and read logs.
- Everything in `records/` except `codemap`.

The state file is replaced by a marker that says the project is on the agile path, and the old state's copy goes to the archive.

## What is copied

Five of those files carry open work, and the switch copies it into `.planning/agile/`. The copied files are archived as well, so the archive stays whole.

- **The project file.** Its sections, What This Is, Core Value, Out of Scope, Constraints and Key Decisions, go to `.planning/agile/project.md`.
- **The requirements file.** The open requirements go to `.planning/agile/REQUIREMENTS.md`, with the highest ID of each prefix the old file used, so a new requirement's ID counts past it.
- **The capture file.** Each open capture becomes an item in the backlog.
- **The declined ledger.** `records/DECLINED.md` is copied to `.planning/agile/declined.md`.
- **The filed ledger.** `records/FILED.md` is copied to `.planning/agile/filed.md`.

## What stays

`records/codemap` stays, and so does any name Cadence's old path didn't write. That includes `config.json` and `seldon/`. The switch never sweeps up a file of your own.

## What the run leaves

- The old files in the archive, and the open work copied into `.planning/agile/`.
- A commit, `docs: move to the agile path`, holding the marker, the records ignore file and what moved and was copied. It takes nothing else you staged. No commit is made when records are kept local, and nothing is pushed.
- A report of how many paths were archived and how many things were copied.

A switch stopped partway is finished by the next `/cadence:cad-agile`.

The old path's commands refuse the project from then on, and only `/cadence:cad-why` reads the archive. The run goes on to add the project's first epic, as [Start the agile path](start.md) describes.
