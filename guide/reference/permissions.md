# Permissions and data

Cadence sends no telemetry and keeps its record in your repository. Optional cross-model reviews use provider APIs; forge operations and publishing use your own forge CLI and git. Everything else it touches outside the project is listed here, so you don't have to find it by reading the scripts.

## Cross-model reviewers

They're off by default. The shipped reviewer is the Claude subagent, which needs no key and sends nothing your session isn't already sending. A provider runs only when your user-global config's `review.reviewers` names it as well as the project's, so a repository's committed `review.reviewers` can't send your code to a provider on your key by itself, and cloning a repo that lists `openai` changes nothing until you've named `openai` yourself. Naming a provider there authorizes it for every repository whose own config names it too, and `/cadence:cad-config --review` asks before it writes that.

| Provider | Host | Key |
|---|---|---|
| OpenAI | `https://api.openai.com` | `OPENAI_API_KEY` |
| Gemini | `https://generativelanguage.googleapis.com` | `GEMINI_API_KEY` |
| DeepSeek | `https://api.deepseek.com` | `DEEPSEEK_API_KEY` |
| DeepInfra | `https://api.deepinfra.com/v1/openai` | `DEEPINFRA_API_KEY` |

The key comes from the environment first. When the variable isn't set, `cadence-core/bin/review-provider.mjs` reads it from `~/.config/cadence/providers.env` (under `$XDG_CONFIG_HOME` when that's set), or from the file `review.key_file` names in your user-global config. That's a script reading a credential off your machine, which is what the plugin directory flags, and it stays that way on purpose: a plugin `userConfig` secret only reaches hooks and MCP servers, and the review calls run through Bash. The key is never written to a config file or printed, and each key goes only to its own provider's host.

`review-provider.mjs` makes three calls, each to that host with that key:

- `review` sends the review instruction and the artifact under review, a plan or a diff, after credential redaction. It runs when a review gate fires with that provider in the reviewer set, and at `/cadence:cad-decision-review`.
- `consult` sends a short description of a dead end, the goal, what was tried and the exact failing signal, after the same redaction. It runs only with `review.consult.enabled` true, and only after you say yes to an offer that names the provider and model. `/cadence:cad-debug`, `/cadence:cad-execute` and `/cadence:cad-plan` make that offer.
- `detect-models` sends no project content, only the key as the request's credential, to list the provider's models. It runs when you run `/cadence:cad-config --review` or take the offer of provider setup from that command's menu or walk, which detects all four providers, and in `/cadence:cad-agile`'s setup when no config layer has answered `review.reviewers` yet, which detects `openai`, `gemini` and `deepseek` to offer the Reviewers question.

Redaction catches a credential by its shape, not by a list of known prefixes, and it picks its rules by file. In a diff, a config file (a name starting `.env`, `*.yml`, `*.yaml`, `*.toml`, `*.ini`, `*.cfg`, `*.conf`, `*.properties`, `.npmrc`, `.netrc`, `Dockerfile` or `*.sh`) loses every credential-shaped name and value, its YAML `env:` spelling and a `|` block under a credential name included, and a quoted value that spans lines goes as one mark. Every other file, and the review instruction or consult text, loses four shapes, each on one line: an env assignment like `OPENAI_API_KEY=...` with a literal value, a URL's userinfo, an `Authorization: Bearer` header, and a quoted `"api_key"` pair. Everything else, ordinary code included, goes out as written. A bare key sitting in a diff with nothing naming it goes out as written too, so don't point a reviewer at a secrets file.

## Your forge

Every forge write goes through your own `tea`, `gh` or `glab`, signed in as you:

- `repo create --private`, once, at `/cadence:cad-new-project` or in the setup of `/cadence:cad-agile`, after you confirm the owner and name;
- `issue create`, with an `issue list` first to find a duplicate, when you send a review finding to the tracker instead of fixing it now;
- PR or MR create at `/cadence:cad-land`, when you pick that arm, and create and merge unattended when `git.auto_close` is true in both the repository's config and your user-global config. On GitHub and GitLab the unattended merge also deletes the request's source branch on the forge (`gh pr merge --delete-branch`, `glab mr merge --remove-source-branch`).
- under an accepted testing policy, `gh api` reads the check runs of one commit, and `/cadence:cad-verify` pushes a non-protected branch so those jobs can run, only when `cadence.publishForVerification` is true in the repository's `.git/config`.

## Optional MCP tool

Context7 is used when it's installed and skipped when it's not, and Cadence doesn't install it. The planner agents list its tools under both names, `mcp__plugin_context7_context7__*` for the plugin install and `mcp__context7__*` for a standalone server, and a planner launches with its other tools when neither is installed. Without Context7 the planner checks a task's claims about an outside tool against the tool's docs page or its `--help`, and `/cadence:cad-decision-review` checks library and API claims against the installed package source, the lockfile or vendored docs, and lists every claim it couldn't check.

## The hook that watches

`git-guard` runs before each Bash call, inside a Cadence project only. It reads the project's config, your user-global config and the repository's git settings, and writes nothing. What it asks about or refuses is under "Shell commands" below.

## The hook that says hello

`welcome` runs when a session starts or resumes, in every project. It prints `cadence-core/welcome.txt` to you, and not to Claude, the first time that text is new to your install, and it saves the text it showed in the plugin's data folder so it doesn't repeat. It makes no network calls and reads nothing in your project.

## The Workflow tool

`/cadence:cad-plan`, `/cadence:cad-plan-review`, `/cadence:cad-execute`, `/cadence:cad-verify`, `/cadence:cad-task`, `/cadence:cad-debug` and `/cadence:cad-next` list `Workflow` in `allowed-tools`. It runs the review panel as a workflow for every adjudicated review and every blocking risk review, whenever the tool is available in the session. When it runs, Cadence reads the host's run file for that workflow, `workflows/<run id>.json` under the session directory, read-only, to take the result. It also reads the run's journal beside the run file, `subagents/workflows/<run id>/journal.jsonl` under the session directory, read-only: the findings and rulings are read from it, it holds the full text each reviewer and checker returned, and it stays on this machine.

`/cadence:cad-execute` can also start a workflow, `cadence:execute-wave`, whose agents are executors that edit files and commit code, each in its own worktree when a wave holds more than one plan. It runs for any wave of more than one plan, whenever the tool is available and the plans can run in their own worktrees. Its run file is read the same way, to take each executor's outcome.

`/cadence:cad-next` starts the `cadence:build-wave` workflow when it builds a sprint's wave side by side, each story's executor in its own worktree. Its other agents run in the main tree: a clerk agent that runs Cadence's own merge, range, risk, move and result calls and returns their output, an advisory `diff` reviewer and a verifier for each story it clears. That needs two or more stories in the wave, every one ready, `parallelization.enabled` and `parallelization.use_worktrees` on, the tool in the session, no story whose files reach a nested repository, a git repository inside the project that the project ignores, and a host that forks a worktree from HEAD. Otherwise the wave builds one story at a time in the main tree and no workflow starts. Its return names each story as done or handed back with a reason, and the build goes on from there.

`/cadence:cad-next` plans every story through the `cadence:plan-wave` workflow, side by side or one at a time. Its agents run in the main tree: the planner, which writes the story's plan to a file in the run's scratch directory, a clerk agent that runs Cadence's own plan, size, brief, resolve, review and mark calls and returns their output, the plan checker when `workflow.plan_check` is true, and an advisory plan reviewer. None of them commits code. Its return names each story as planned or handed back with a reason, and the build goes on from there.

`/cadence:cad-plan` plans every phase through the `cadence:plan-phase` workflow. Its agents run in the main tree: the planner, which writes the phase's plan files, a clerk agent that runs Cadence's own size, brief, census, count, resolve, review, seed, position and commit calls and returns their output, the plan checker when `workflow.plan_check` is true, and an advisory plan reviewer. With `planning.commit_docs` on, the clerk's commit call commits the plan files, `STATE.md`, `.planning/records/state.json` and, when rows were added, `.planning/REQUIREMENTS.md`, as `docs: plan phase <N> - <name>`; on a protected branch it commits only after you said to. Its return names the phase as planned or handed back with a reason.

`/cadence:cad-map` also lists `Workflow`, to run the code map's readers. It runs only with `planning.code_map` on and only after you type a yes to a prompt that names the readers it would start, so a repository's committed setting alone can't start one.

## Outside the project

What Cadence writes outside your repository:

- `~/.claude/cadence/config.json`, or the file `CADENCE_GLOBAL_CONFIG` names, when a setup interview or `/cadence:cad-config` saves a machine-wide answer;
- `CAPTURE.md` beside that config, from `/cadence:cad-capture --cadence`;
- the `worktree.baseRef` key, merged into `.claude/settings.json` or `~/.claude/settings.json`, only after you pick the file at `/cadence:cad-config`;
- `welcome-shown.txt` in the plugin's data folder under `~/.claude/plugins/data/`, the last welcome message you were shown;
- scratch directories from `mktemp` under `TMPDIR`, or `/tmp` when it's unset;
- scratch directories the scripts make under the system temp directory and remove when done: `config.mjs preview` copies your repository and user-global configs into one to try a change on, and, when your commits are signed, `/cadence:cad-agile`'s check that git can sign here makes another;
- a temporary file beside each write to your user-global config or to `CAPTURE.md`, renamed into place, and a `CAPTURE.md.lock` file beside the queue while `/cadence:cad-capture --cadence` appends.

What it reads outside it: the plugin's own files under `CLAUDE_PLUGIN_ROOT`, your user-global config, the host's workflow run file under the session directory and, for a review workflow, the run's journal beside it (`subagents/workflows/<run id>/journal.jsonl`, the findings and rulings with the full text each reviewer and checker returned, read-only and kept on this machine), `providers.env` or the `review.key_file` file during a provider call, and `~/.claude/settings.json` and the platform's `managed-settings.json` to learn `worktree.baseRef` before running plans in parallel worktrees, and an executor's brief from a scratch directory the run made.

## Shell commands

No Cadence command lists `Bash` in `allowed-tools`, so every shell command a workflow runs goes through Claude Code's own permission check, and your permission mode and your `permissions.allow` rules decide whether it asks first. What the workflows run:

- Cadence's own scripts, as `node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/<script>.mjs"`;
- `git`, and in `/cadence:cad-land` the forge CLI, `gh`, `glab` or `tea`;
- scratch lines that make a directory with `mktemp -d` and read it back with `node -e`;
- `workflow.test_command` or a detected test runner during execution, task work, coverage and verification, experiment code in `/cadence:cad-spike`, and reproductions in `/cadence:cad-debug`;
- `workflow.test_command` again at a sprint's landing in `/cadence:cad-next`, where `agile.mjs sprint landing-suite` starts it through the platform's shell from the repository's top, inside that one `node` call.

To stop the prompts, add rules for the commands you trust with `/permissions`. The unattended `/cadence:cad-milestone` into `/cadence:cad-land` chain stops at the first command your settings don't approve, so set those rules before you turn on `git.auto_close`.

git-guard, a hook that only asks or refuses and never approves, asks before a push that can reach a protected branch (`git.protected_branches`) or that it can't rule clear of one, such as a refspec with a quote or a glob in it, a push after a `git switch` in the same command, or one whose destination your git config picks. A push of your own branch or a tag goes through. A commit on a protected branch, or a merge into one, follows `git.on_protected`: `ask`, the default, asks first, `refuse` refuses and `allow` lets it through. It also asks before a pull or merge request is opened or merged with `gh`, `glab` or `tea`. `git.guard_bypass`, set in both configs, turns off the push and commit checks and leaves the merge and request checks as they are. What it never sees is the unattended close above, whose push, open and merge run through `git-publish.mjs`, the verification publish, which a repository authorizes for itself in `.git/config`, and `/cadence:cad-release`'s merge of the release branch into main, which runs inside `agile.mjs release merge`. The only thing `/cadence:cad-release` asks you before that merge is the version, and a run that finishes a stopped release asks nothing.

## Privacy

No telemetry, no analytics, no phoning home. Provider calls use the APIs described above. Forge and push traffic goes through your own `tea`, `gh`, `glab` and `git`. Commands that build, test or install project dependencies can also use the network under the host's permissions. The planning record, the run trace and the reads log stay in `.planning/` in your repository and go wherever you push it. Cadence runs inside Claude Code, so what your session sees goes wherever Claude Code sends it, which is the host's policy and not this plugin's.

[Back to the guide](../index.md)
