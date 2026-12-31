# Cadence internals

The README tells you what Cadence does. This tells you how the parts worth knowing about actually work, the handful of decisions that took more than one try to get right. You don't need to read the source to follow any of it. Every section ends with where the code lives, for when you do.

## Model routing

Cadence hands the heavy work to fresh-context subagents. Which model each one runs on, and how hard it thinks, is the routing problem, and it has a catch worth explaining.

In a plugin built on SKILL.md agents you can override a subagent's model at dispatch time. The resolution order is environment, then the per-invocation parameter, then frontmatter, then the session. You cannot override its reasoning effort. Effort is frozen in the agent's frontmatter when the file is written. I verified that in July 2026 before betting the design on it, because the whole routing story turns on it.

So model is a live lever and effort is not. Effort still varies, it is just paid for in files: a rung is an agent file whose frontmatter carries that effort, and dispatching a role harder means dispatching a different file. `cad-plan-checker-medium` and `cad-plan-checker-high` are the same contract at two depths, and 25 files cover the five roles - every one of the five offers every one of the five rungs, so choosing a role's depth is one uniform question rather than a per-role subset. `cadence-core/bin/lib/rung-agent.mjs` says which file carries which rung, stated per role rather than derived, because no naming convention is true of all 25 (the plan checker's unsuffixed file is its `low` rung, while every other role's is `high`). Every rung costs a file, and every registered agent's name and description ride in your main session prompt, so the reachable rungs are exactly the ones the rung map names. `cadence-core/bin/route.mjs` picks each one and hands it back already carrying the plugin's prefix, read from the name in `.claude-plugin/plugin.json`, and the skill dispatches that name. Three things keep the price honest: CI refuses a rung the map names with no file, and the stale reverse, a rung-suffixed file the map files for no role; it refuses a rung file that carries any instruction of its own, because the contract lives exactly once, in the skill every rung file of that role preloads; and it refuses a rung file whose frontmatter effort is not the rung the map filed it under. That last one closes the link the other two leave open. A dispatch names the file, the prompt and at most a model, so the effort in that file is the depth that actually runs, and if it disagreed with the rung the map filed it under then the resolver and the transcript would both report a rung nothing ran at, with no observable anywhere to contradict them.

None of the 25 files is written by hand. They are generated from that same table in `cadence-core/bin/lib/rung-agent.mjs`, which states per role the tools, the denied tools, the color and the description beside the rung map, and `node cadence-core/bin/agent-files.mjs` rewrites every file the table names. So to change an agent file, change its role's row and run that command. A hand edit to a table-named file fails self-verify, because its bytes no longer match what the table renders, and the failure names the file and the command. An agent file the table doesn't name is yours to write, and neither the script nor the check touches it.

If you don't want to think about any of that, ten questions think it through with you. `/cad-config --roles` asks, for each role in turn, which model it runs on and which effort rung it starts at. Every question says what that role does and what a stronger or weaker answer buys there, which is why there is no level to learn first: the ten `roles.<role>.model` and `roles.<role>.effort` keys ARE the answer, and nothing derives one role's from another's. A model key left unset is not a default model, it sends no model parameter at all, so that dispatch runs on your own session's model; a name this host does not accept is named in the resolve's warnings with the parameter dropped rather than silently redirecting your spend. The effort keys carry real defaults instead - `high` for the planner, the executor and the verifier, `medium` for the reviewer, `low` for the plan checker.

One thing people miss: routing governs the subagents Cadence dispatches, not your main session. Cadence cannot set your orchestrator's model or effort, that stays yours to set in Claude Code. Run it on the strongest model at high effort. The context discipline is what makes that affordable, the orchestrator stays lean and reads its own prefix from cache while the expensive file reading happens out in the routed subagents.

Read the code: `cadence-core/bin/route.mjs` (the resolver), `cadence-core/config.schema.json` (where the cross-model reviewer's tiers and efforts take their defaults - editable data, no code change to retune), `cadence-core/bin/lib/rung-agent.mjs` (which file carries which rung, and what each file says), and `route.test.mjs`, which is in the cadence-tests repository (https://github.com/crenshawdev/cadence-tests), mounted at tests/. Design record: `docs/history/DESIGN.md`, "Model routing."

## The push guard: the parser I deleted, and the tokenizer I wrote

Cadence guards git with a PreToolUse hook. A `git push` the model runs through Bash with `git` as the command word stops and asks you first when it can reach a protected branch, or when the hook can't rule that out. That is the entire point of it, and the wrapped shapes it cannot see are written down further on.

Then I wanted an opt-in autonomous close, `auto_close`, that could open a PR and merge it without me sitting there, and on GitHub that needs exactly one push to publish the branch. The obvious move is to teach the guard to recognize a safe push and let that one through. I built it. A predicate called `isPlainPush` that parsed the git command and waved a plain push past the gate.

It does not hold, and it can't. A command-string whitelist is a parser, and a parser standing between an attacker and a shell is a game you lose. `git -c core.sshCommand=...` turns a push into arbitrary command execution. An environment prefix does the same. Redirects, aliases, a bare push with the remote set elsewhere, every round of review turned up another shape that strolled through the gate. Four adversarial risk-surface review rounds, four bypasses.

So I deleted it. The whole predicate, gone, and git-guard went back to asking on every push, unconditionally, with no clever exception to defend. The unattended push happened somewhere the Bash hook couldn't see it, a separate subprocess script that ran git with an argument vector and never a shell string, with a `--` end-of-options separator and strict validation on the branch and remote names. It refused unless both the repo and the user's own global config opted into `auto_close` and HEAD was a non-protected branch. That script and the unattended close have since gone, with the command that used them. From then on every push the hook could see asked, and the only ones that skipped the ask were the ones that never touch the surface the hook watches.

The rule I took out of it: don't try to out-parse an attacker, delete the thing you would have had to parse.

Then v1.4.0 made me draw the line more carefully, because the guard was going blind in the other direction. `git -C "my repo" push origin main` was silent. So were `git add -A & git push`, a push inside `$(...)`, inside backticks, inside a subshell, behind an escaped quote, and `bash -c "git push origin main"`. Seven shapes, all real pushes, all reaching the network with no prompt, because the old reader stripped quoted spans and split on whitespace, and stripping loses exactly the word boundaries the shapes hide behind.

The distinction I drew then: an *allow-list predicate* has to be RIGHT to let a command through, and one shape you did not think of is a bypass, which is why `isPlainPush` stays deleted. A *detection widener* only ever decides whether to ASK, so being wrong costs a prompt. Those are opposite bets, and only the first is unwinnable. That reasoning is still correct, and I used it to justify the wrong thing: a widener may be *safe* to get wrong, but that does not make it *cheap* to get wrong. So I built a tokenizer that carried quote and escape state, descended into substitutions and subshells, walked `env`'s option region and re-tokenized the operands of a stated wrapper set, and then a policy module over git's own option grammar beside it. 2,251 lines with the tests.

v2.2.0 deleted all of it, which is the rule I took out of the first deletion (don't try to out-parse an attacker, delete the thing you would have had to parse) applied to my own code a milestone late. What broke the tie was not another bypass, it was the bill. The escape surface behind `bash -c`, `$(...)`, `${...}`, aliases and `ssh` is unbounded, so every review round found another hole and every patch bought grammar to close it: three consecutive blocking panels in one phase, and the reader still went silent on `git switch -f main`. Then the measurement that ended it. The scan was O(K x N) in memory, 3.1GB at 224KB of input and a V8 abort at 280KB, in a hook every Bash call goes through, and one that fails OPEN. The most sophisticated reader in the plugin could be switched off by a long enough command line, and a real `git push` in that command would then run unprompted. A widener that expensive stops being a widener.

What replaced it is `cadence-core/bin/lib/git-segments.mjs`, eighty-five lines when v2.2.0 replaced the parser with it: a segment counts only when its command word is `git`, and the verb is its first non-flag word. It is total and linear, and the 336KB input that aborted the old hook decides in milliseconds. It also deleted a whole second rule. Detection used to be any-position, which meant `rg -t sh "git commit"` was seen as a commit, which meant refusal had to be narrowed back to command position by an enumerated prefix set that three review rounds kept finding new members of. Anchoring detection to the command word makes those silent up front: one rule where there were two, and nothing to enumerate. The cost is that a wrapped, substituted or prefixed invocation is now genuinely invisible, and that list is written down [below](#what-the-guard-doesnt-see), in the `docs/history/CHANGELOG-v1-v2.md` entry that removed the parser, and as a pinned test row apiece. A gap you have written down and pinned is not the same animal as a gap you have not noticed.

Every check reads that one function, so they always agree on what a command is. A commit on a protected branch, or a merge into one, follows `git.on_protected`. A push that could reach one asks. Opening or merging a request with `gh`, `glab` or `tea` asks too, and that one stays on even when `git.guard_bypass` turns the others off. Segments split on `;`, a newline, `|`, `||`, `&&` and `&`. The seven git global options that take a separate argument (`-C`, `-c`, `--git-dir`, `--work-tree`, `--namespace`, `--exec-path`, `--config-env`) are skipped together with that argument, which is the only reason the scan looks past a flag at all. The commit, merge and push rails keep the `-C` argument: a literal path is followed the way git follows it, the command is judged in that repository, and the rail stays silent when that repository is not a Cadence project. For a commit or a merge the path can be bare or in one pair of quotes, and a value nobody can know until the shell expands it (`$`, a backtick, `~`) keeps the session directory, with the hook saying which `-C` it could not follow. The push rail follows only a bare plain path, and any other `-C`, a quoted one included, keeps the session directory and asks. A release's merge and pushes run inside Cadence's own program, so they never reach the hook.

The push ask is narrower now: a push asks when it can reach a protected branch (`git.protected_branches`). That's a refspec naming one (bare, as `heads/<name>` or as `refs/heads/<name>`, after a `:` or `+` or alone, or `HEAD` or `@` with one checked out), `--all`, `--branches` or `--mirror` or any prefix git takes for them, or no refspec while one is checked out. Reading a push's words is the bet `isPlainPush` lost, so this reading stays quiet only when what it read is what git will run. A word the shell can change (a quote, `$`, a glob, `~`) asks. A global option other than a plain `-C` path asks, `-c` and `--git-dir` included. A command earlier in the same call asks too, unless it's git `add`, `commit`, `status`, `diff`, `log`, `show`, `tag`, `fetch` or `pull`, because `git switch main && git push` is judged before the switch runs. Git config picks the destination of a push with no refspec, or with one that has no `:dst`, and there any `remote.<name>.push` or `remote.<name>.mirror`, or a `push.default` other than `simple`, `current` or `nothing`, asks; the hook runs `git config` to find out. A torn config layer asks on every push. It still has to be right to stay quiet, so a shape I didn't think of is a push that reaches Claude Code's own permission check without the hook asking, the same cost the anchored reader already pays for `bash -c` and `sudo`. Each reading has a pinned row in `git-guard.test.mjs`.

### What the guard doesn't see

| Shape | Why it's silent |
|---|---|
| `bash -c "git push"`, `sh -c`, `eval` | The command word is the wrapper, and what's inside isn't read again. |
| `$(git push)`, `` `git push` ``, `(git push)` | The first word isn't `git` with the bracket on it. |
| `sudo git push`, `timeout 60 git push`, `xargs git push`, `VAR=x git push`, `env -S "git push"` | The command word is the prefix. Every prefix has options of its own, and a list of them never closed. |
| `git -C "my repo" push` | Quotes aren't tracked, so the path's second half reads as the verb. |
| `git \` and `push` on the next line | The newline splits it in two. |
| `ssh host "git push"` | The command word is `ssh`, and it's another machine anyway. |
| Aliases, functions, variables, heredocs | Nothing is expanded. |

Read the code: `cadence-core/bin/git-guard.mjs` (the hook), `cadence-core/bin/lib/git-segments.mjs` (the anchored reader), `git-segments.test.mjs` (its stated behavior, silent rows included), tests in `git-guard.test.mjs`. Both test files are in the cadence-tests repository (https://github.com/crenshawdev/cadence-tests), mounted at tests/. Design record: `docs/history/DESIGN.md`, reversal R2.

## Live model detection

Cross-model review can call OpenAI, Gemini, DeepSeek or DeepInfra for a second opinion. The naive way to wire that is to hardcode the model ids, which go stale the week a provider ships a new one, and a wrong id is a hard error thrown in your face mid-review.

Cadence does it the other way around. In a project's setup it asks each provider you have a key for what that key can actually reach, OpenAI's models endpoint, Gemini's ListModels, DeepSeek's models endpoint or DeepInfra's public one. That list is the truth. It intersects the list with a small shipped hint table that tags known ids with a tier and whether they support high effort. A model the table doesn't know isn't picked, and nothing errors.

It takes the first model it knows for each tier, a flagship that takes high effort when there is one, and you pick which providers review. A provider call that fails during a review drops that reviewer and names it. No model ids ship as defaults. A provider with no key, or with no model Cadence knows, isn't offered, and setup never blocks on a call that might fail. The hint table is the one artifact that can age, and its aging is soft, an unknown id is left unpicked, never a crash.

Read the code: `cadence-core/bin/review-provider.mjs`, `cadence-core/references/model-hints.json` (the soft hint table). Design record: `docs/history/DESIGN.md`, "Provider model selection + live detection."

## Review is a pure function

Adversarial review is a pure function, an artifact goes in and structured findings come out, file, line, severity, claim, failure scenario. Nothing about that job wants an agent harness driving it.

That is why the cross-model reviewers are direct API calls and not a CLI subprocess. Two of the four providers enforce the output shape server-side (OpenAI's Responses API `text.format` carrying a strict `json_schema`, Gemini's `responseSchema`). DeepSeek and DeepInfra only take `json_object`, which has no schema, so for those two the schema rides the prompt. Either way the reply comes back as JSON from the API and is checked against the findings schema before anything reads it, no scraping stdout, no `jq` fallback, no stripping telemetry out of the answer, the whole class of fragile parsing that comes with shelling out to a coding CLI is simply not there. Whoever checks the findings does the grounding and kills the false positives, the main session or a checking agent for each reviewer, so a reviewer's ability to wander off and investigate on its own is dead weight here anyway.

The program asks the outside models itself. It puts the request together from the reviewer brief, the item and the plan or the diff, and calls every provider at once through `cadence-core/bin/review-provider.mjs`, which takes out the credentials it recognizes and refuses a request over the size limit. [Permissions and data](guide/reference/permissions.md) says what that means for what leaves your machine.

Read the code: `database/src/agents.rs` (what an outside model is asked), `database/src/setup.rs` (the calls of the script), `cadence-core/bin/review-provider.mjs` (what's different about each provider). Design record: `docs/history/DESIGN.md`, "Adversarial review."

## Pure core, thin seam

The scripts that make a decision mostly split in two. The decision is a pure function with no I/O, it takes the state and returns a verdict, and it carries a unit test for every branch it can take. The seam wrapped around it is thin, read the files, call the pure core, print one line of JSON, exit.

That split is why the invariants hold. The judgment that is easy to get wrong is the part that never touches the disk and is tested to death, and the part that touches the disk is too small to hide a bug in. Prose keeps the judgment, the scripts keep the invariants, and the scripts are boring on purpose.

Records are read and saved by the program in `database/`, which is the only thing that opens the database.

A script that writes a file under `.planning/` does it through `cadence-core/bin/lib/planning-store.mjs`.

Read the code: pure cores such as `cadence-core/bin/lib/git-segments.mjs` and `cadence-core/bin/lib/protected-branches.mjs`, and their tests (`git-segments.test.mjs`, `protected-branches.test.mjs`), which are in the cadence-tests repository (https://github.com/crenshawdev/cadence-tests), mounted at tests/.

## What a command carries

A per-file byte budget tells you no command's weight. It tells you what one file costs, and a command is a bundle, so the question that actually decides whether a command is expensive, which files ride together into one context, went unanswered by the very check built to watch prose bloat.

There are two answers and the plugin reports both. Eager bytes are what the host injects before the command's first turn: the skill file plus everything it preloads with an `@`-include. Those bytes ride every remaining turn of the run, so they are the ones you pay for repeatedly. Reachable bytes are eager plus every reference the prose can pull in mid-run, one hop out, what the command could pull in from the files it starts with.

The two rank the commands differently, and that is the point rather than a wart. Publishing one number alone would have let me claim or lose the result by choosing which spreadsheet to show. So both go in the record, and a drop in reachable is never quoted as a saving on its own: one hop is measured from the eager set, so de-preloading a file moves that file's own citations out of the count while the model still reads them at the step.

Dispatch weight is the third number and it never sums with the other two. An agent file plus the contract skills it preloads lands in a fresh subagent context, not in the main thread's, so adding them together would produce a total that grows with plan count and reproduces from nothing.

Ask it yourself, on any tree:

`node cadence-core/bin/weight.mjs resident --root <repo root>`

Read the code: `cadence-core/bin/lib/resident-weight.mjs` (the composition, and the reason reachable is one hop rather than a transitive closure), `weight.test.mjs` (the shape, the determinism, and the fixtures that pin each definition), which is in the cadence-tests repository (https://github.com/crenshawdev/cadence-tests), mounted at tests/.
