# A worked example

**One small CLI tool, from the first question to the first release.**

Run `/clear` between commands. Each command reads the records and Git back in, so a cleared window loses nothing, and a conversation carried from one command to the next costs tokens on every turn. The report at the end of a step says when it's safe.

Say you're starting a small CLI tool. You run `/cad-agile` in its folder. The first run asks for what the project needs: which models review, where the repository is hosted, which risky areas to watch, what stack you'll use and how it should be tested. Anything it can work out by itself it tells you instead. Then it asks what the epic is called and what it should achieve, and for its rough items one at a time, each with what must be true when it's done. They can stay rough.

After that, `/cad-next` takes each step in turn:

```
/cad-agile         # add the epic and its rough items to the backlog
/cad-backlog       # see the backlog, or change its order
/cad-next          # cut the top of it into stories you approve
/cad-next          # plan a sprint from the ready stories
/cad-next          # build it, one run to plan and one to build, until nothing is left to build
/cad-next          # the sprint's review: accepted, or something isn't right
/cad-next          # the retrospective
/cad-release       # merge what was accepted into main, and tag it
/cad-land          # publish it
```

**Refinement.** The first `/cad-next` asks which version you're working toward and makes a branch for it. It lists what in the backlog needs refining, and you pick which to take. Then it reads the code those touch and proposes stories: what each delivers, how you'd check it, which files it changes and how big it is. You approve them in one answer, or say what to change.

**Sprint planning.** The next run lists the ready stories and suggests a set. Take it, or name your own.

**The build.** It runs on the sprint's own branch. One run plans stories and stops, and the next builds them, so you can clear in between. Every story is checked against its acceptance lines by an agent that didn't build it. One that fails gets a repair. If it fails again it's held for you to look at, and the others carry on.

**The review.** When there's nothing left to build, you see what the sprint delivered and say whether you accept it. Cadence doesn't recommend an answer. An accepted sprint is merged into the release's branch. If something isn't right, you send the sprint back, and the stories you're happy with still land, or you have it fixed inside the sprint.

**The retrospective.** Cadence shows the evidence and drafts what to change. You approve it, and each change joins the backlog, so what you'd do differently has a place in the queue.

**The release.** You decide when. `/cad-release` merges the release's branch into main and tags it, all on your machine. `/cad-land` publishes it: it pushes main or opens a request, then asks about the tag once the remote has the release.

Two commands are there when you need them. `/cad-debug` looks for a bug's cause before it changes anything, and saves its notes. `/cad-backlog add` puts a stray idea in the backlog without pulling you off what you're doing.
