# Why the spawn-agent seam is shaped this way

Companion to `cadence-core/references/seam-spawn-agent.md`. **Not read at
runtime** - no workflow, skill or agent loads this file, and it is outside every
budgeted prose surface.

Read it before EDITING that seam's turn bound.

## Why a dispatch records no figures

The seam used to open a record before each dispatch and close it with the
tokens, tool uses and duration copied by hand off the host's `Done (N tool uses
- X tokens - Ys)` line, with a `SubagentStop` hook closing any record the caller
missed and six per-role dispatch-token ceilings read against the result.
All of it is gone. Only reports read those figures, every close was a main-session
turn paid for on every dispatch, and Claude Code's own session logs already hold
each agent's token use without anything copied by hand. The one gate that read
the records, `risk-check status`, now counts agile stories by their recorded
ranges and old-path plans by the ranges recorded in
`phases/<N>/records/ranges.json`. `maxTurns: 200` is
still the seam's only bound.

## The one dispatch with no turn bound

`/cad-new-project`'s research pass is the only dispatch Cadence makes with no
`maxTurns` bound. `maxTurns` is per-file frontmatter, and that pass dispatches a
generic host agent, which Cadence owns no file for, so there is nowhere to set
it. Bounding it would take a new rung file plus its row in the
`cadence-core/bin/lib/rung-agent.mjs` map, held to both directions of
self-verify's rung checks, all for one optional pass. This was chosen, not
overlooked: the pass is opt-in (`workflow.research`, default false) and advisory,
never a gate, so leaving it unbounded costs less than carrying that file.
