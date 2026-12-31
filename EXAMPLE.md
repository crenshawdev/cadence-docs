# A worked example

**One small CLI tool, from the first question to a story that is built and merged.**

Run `/clear` between commands. Each command reads the records and Git back in, so a cleared window loses nothing, and a conversation carried from one command to the next costs tokens on every turn. The report at the end of a step says when it's safe.

Say you're starting a small CLI tool. You run `/cad-agile` in its folder. The first run asks for what the project needs: which models review, where the repository is hosted, whether Cadence should write tests and whether you want to see designs. Anything it can work out by itself it doesn't ask. Then it asks what the epic is called, what it should achieve, whether it's a catch-all and whether it's part of an initiative.

With the epic saved, `/cad-backlog add --story Print the result as JSON` puts work in it, one line for each item.

`/cad-next` reads what those two commands save. It shows what you can start, gets what you pick refined and builds it. A spike is a question, so nothing gets built for it: Claude finds the answer, and the item is closed with it.

```
/cad-agile         # add the epic
/cad-backlog add   # add an item to it
/cad-backlog       # see the backlog, or change its order
/cad-next          # see what you can start
/cad-next 1        # approve the story, rule on the plan, and have it built
```

**Refinement.** The first time you pick a story from an epic, Cadence asks which branch the epic's work goes on, and switches to it. Claude reads the code the item touches, asks what it can't find out, and drafts the stories: what each delivers and how you'd check it. You answer each story with a yes, a no or what to change. Only the ones you said yes to are saved.

**The build.** When the story needs a new class or changes what one does, you first see the design in a window and say whether it's how you'd do it. The planner writes the tasks. You're asked about what the story and the code don't settle, such as which format the output takes. For a rare case that puts no work and no security at risk, the planner's pick counts. Then the item is built on a branch of its own, `cadence/1`, reviewed and checked against what you approved, and merged into the epic's branch. When something is still wrong after one round of fixes, you're asked about it, unless it's a rare finding that gets dropped.

**The release.** `/cad-release` releases the branch you're on and publishes it by itself. It asks for the version, merges the finished items into main, tags them and pushes both. Where main only takes a request, it opens one, waits for the checks and merges it, which works on GitHub only for now. `/cad-land` publishes everything else.

Two commands are there when you need them. `/cad-debug` looks for a bug's cause before it changes anything, and saves its notes. `/cad-backlog add` puts a stray idea in the backlog without pulling you off what you're doing.
