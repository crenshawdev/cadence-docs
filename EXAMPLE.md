# A worked example

**One small CLI tool, from the first question to the end, on each supported path.**

Cadence has two supported paths, the old path of phases and the agile path of
epics, stories and sprints, so there is one example for each. They follow the
same small CLI tool, and a project runs on one of them at a time.

On either path you `/clear` between commands and never run `/compact`, because
Cadence is meant to run lean. `/compact` keeps a summary of the old conversation
as spend, and the old-path example below says why a clear costs nothing.

## The old path, in phases

Say you're starting a small CLI tool. You run `/cad-new-project` and answer the
questions, what it is, why it exists, who it's for, what done looks like.
Cadence writes `PROJECT.md`, `REQUIREMENTS.md`, and a phased `ROADMAP.md` into
`.planning/`, and sets a state cursor at phase 1. Nothing is in the conversation
that isn't also on disk.

Then you work one phase at a time:

```
/cad-context 1     # lock the decisions and acceptance criteria for phase 1
/cad-plan 1        # turn phase 1 into a checkable PLAN.md; the plan review fires here
/cad-execute 1     # build it, one atomic commit per task
/cad-verify 1      # confirm phase 1 delivered what it promised, recorded in UAT.md
```

Between commands you `/clear`, every one, not just the phase boundaries. The
window empties and you lose nothing, because each command reads `.planning/` and
git back into context, and a window carried across commands is spend without
information. Even a review still in flight survives the cut: an advisory
reviewer writes its own findings file and its own trace line, so the session
that fired it can end freely. The first external project run went through the
whole cycle one command per session. Run `/cad-progress` after a clear and it
tells you that phase 1 is verified and phase 2 is next, then you plan phase 2
the same way. When you hit a wall mid-build, `/cad-debug` runs the scientific
method with hypotheses that survive a clear, and `/cad-capture` parks a stray
todo or idea without derailing the phase you're in.

When the phases that make up a release are done, `/cad-milestone` audits that
nothing was silently dropped, bumps the version, prunes the completed phases
from the live roadmap, and evolves the docs for the next cycle. It also reads
the run record back at you: `/cad-suggest` turns the whole live trace, every milestone
still in it, into evidence-backed retune suggestions, a gate whose fires kept coming back empty, a
role whose retries kept climbing the ladder, each named with its config key, the value
in force, the direction to move it and the target value where the record can
price one, and it ends by offering to route the tweaks you accept to
`/cad-config` rather than writing any of them itself. To publish, `/cad-land`
asks how you want to ship, push, MR or PR, tag, or leave it local, with no
preselected default, and does exactly that. Before it asks, it names the issues
this branch's commits reference and which of them are still open on the forge
you picked when the project was set up, so you decide to ship knowing what the
work did and did not answer; it closes nothing, and `git.issue_check: false` turns the report
off.

That's the whole shape of the old path: define once, then loop `context -> plan
-> execute -> verify` per phase, clearing aggressively, until the milestone is
ready to cut.

## The agile path, in sprints

Say you're starting the same small CLI tool on the agile path. You run
`/cad-agile` in the project's directory. The first run asks the setup questions
once, which outside models review, where the repository is hosted, which risky
areas get an extra review, the release branch's name, your git name and email,
and the testing policy. Then it asks for the epic's name and what it achieves,
and for its rough items one at a time, each with what must be true when it's
done. Cadence writes the epic and its items into the backlog under
`.planning/agile/` and commits them. The items can stay rough, because
refinement cuts them into stories later.

Then `/cad-next` takes each step in turn:

```
/cad-agile         # add the epic and its rough items to the backlog
/cad-backlog       # see the backlog and order it, one move at a time
/cad-next          # refine the top entries into stories you approve
/cad-next          # plan a sprint from a pick of the ready stories
/cad-next          # build the sprint on its own branch; run it again until every story is done
/cad-next          # the sprint review: accepted, or something isn't right
/cad-next          # the retrospective
/cad-release       # ship what was accepted: merge into main, and tag it
```

The first `/cad-next` refines. It makes the release branch from main and
switches to it, says how many entries at the top it will refine, reads each one
and the code it touches, and proposes stories: what each delivers, its
acceptance lines, the files it will change and a size of S, M or L. You approve
the sizes, a story sized L is split before it's written, and the approved stories
move to ready. The next `/cad-next` plans the sprint. It lists the ready stories
and suggests a set, and you take the set or pick stories by their IDs.

After that `/cad-next` builds on the sprint's own branch. A run that plans a
story ends without building it, and the next run builds it. Each story's
acceptance lines are checked, and a story that still fails after its one fix
round stays in progress for the next run to take again. Once every story that can be built is
done, `/cad-next` takes the sprint review. It prints the sprint from its records
and asks once, with no answer recommended, whether the sprint is accepted. An
accepted sprint is merged into the release branch. If something isn't right you
either send it back, which lands the stories you're satisfied with and returns
the rest to the backlog as ready, or fix it inside the sprint with a fix story.

The retrospective is next. Cadence shows the evidence from the sprint's records,
drafts what went well, what could be better and what to change next, and asks
whether to write it as shown. Each change-next line joins the backlog as an
item, so what you'd change goes into the queue instead of staying a wish. To
publish, `/cad-release` runs when you decide to, and `/cad-next` never starts it.
It lists the stories accepted since the last release, asks which version it is
with no suggestion, merges the release branch into main, tags the merge with the
version you typed and starts the release branch again from main. Nothing is
pushed; `/cad-land` does that.

That's the whole shape of the agile path: add an epic once, then `/cad-next`
takes refinement, sprint planning, the build, the review and the retrospective
in turn, and `/cad-release` cuts the version when you say so.
