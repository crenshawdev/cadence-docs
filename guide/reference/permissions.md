# Permissions and data

Cadence sends no telemetry and keeps its records in a database on your machine. Outside reviewers are off until you turn them on. A release is published with your own Git, and on GitHub with `gh`, signed in as you. Everything else it touches outside the project is listed here, so you don't have to read the scripts to find out.

## Outside reviewers

The reviewer that ships is a Claude agent in your session. It needs no key.

An outside model reviews a project only once you've picked it in the questions the project is asked at its start.

| Provider | Host | Key |
|---|---|---|
| OpenAI | `https://api.openai.com` | `OPENAI_API_KEY` |
| Gemini | `https://generativelanguage.googleapis.com` | `GEMINI_API_KEY` |
| DeepSeek | `https://api.deepseek.com` | `DEEPSEEK_API_KEY` |
| DeepInfra | `https://api.deepinfra.com` | `DEEPINFRA_API_KEY` |

A key comes from the environment first, then from `~/.config/cadence/providers.env` (under `$XDG_CONFIG_HOME` when that's set), or the file `review.key_file` names in your settings. That means a script reads a credential off your machine. It's never printed or written to a config file, and it goes only to its own provider. If other users can read the key file, Cadence warns you.

### What an outside model is sent

Once a model is turned on, `/cadence:cad-next` has it review each plan and each build. You aren't asked each time.

| When | What it's sent |
|---|---|
| `/cadence:cad-next` reviews a plan | The item's title, description and criteria, the agreed design when there is one, and the plan's tasks and choices, with your answers to those choices. |
| `/cadence:cad-next` reviews a build | A review of its own for each repository that changed, the ones inside the project too. Each has the same item, the agreed design when there is one, the tasks, and the diff of what was built in that repository. A deleted file goes out by name only, without what was in it. |
| Setup, when nobody has picked reviewers yet | Nothing from the project. The key lists the models it can use. |

Every review also carries Cadence's reviewer instructions, and says which files and lines it's looking at.

### What is taken out first, and what isn't

Cadence removes credentials it can recognize by their shape before anything is sent:

- **In a diff of a config file** (`.env*`, `.yml`, `.yaml`, `.toml`, `.ini`, `.cfg`, `.conf`, `.properties`, `.sh`, `.npmrc`, `.netrc`, `Dockerfile`): values under a credential-like name, in most spellings.
- **Everywhere else:** an assignment such as `OPENAI_API_KEY=...`, a user and password in a URL, an `Authorization: Bearer` header, and a quoted `"api_key": "..."` pair.

Everything else goes out as written. That includes a key with nothing naming it, a password in ordinary code, people's names and data, and anything you'd call confidential. A count of what was removed doesn't mean everything was found. If a change holds something that mustn't leave your machine, don't have an outside model review it.

What Cadence keeps on your own machine isn't filtered this way: the plans, the diffs it copies to scratch folders and the replies it saves.

### Limits

| | |
|---|---|
| Size of a request | `review.max_prompt_tokens`, 120,000 by default, estimated as characters divided by four. A bigger one is refused before it's sent, never cut short. |
| Waiting for an answer | `review.request_timeout_ms`, nine minutes by default and ten at most. |
| Size of a reply | 4 MiB. |
| Findings in one review | 100. |

## Your forge

Only `gh` is run, signed in as you, and only for a release of a project on GitHub:

- **`/cadence:cad-release`** opens a release's request where main only takes one, and merges it once the required checks pass.
- **Reading only:** the state of a release's request, what its main branch requires, its checks and its release job.

And these go through `git`:

- `/cadence:cad-release` publishes a release by itself. Once you've given the version, it pushes the main branch and the tag without asking again. For a request it pushes a branch `cadence/publish-<version>`, and removes it once the tag is there.
- `/cadence:cad-next` fetches your main branch before it makes a patch branch, in the project and in each repository inside it, and pushes nothing.

Any other push is your own.

## The hooks

**`git-guard`** runs before each Bash call and acts in every project Cadence knows, whether that's from its database or from a `.planning` folder. It asks or refuses, and never approves:

- It asks before a push that could reach a protected branch, or that it can't rule clear of one.
- A commit on a protected branch, or a merge into one, follows `git.on_protected`.
- It asks before a request is opened or merged with `gh`, `glab` or `tea`.

Its settings come from Cadence's program, which reads them from the database. In a repository inside the project, such as a separate `tests/` clone, it goes by the project's settings and only asks before a push that could reach a protected branch. When that repository has a `.planning` folder of its own, it follows the project's settings for a commit and a merge there too.

Sometimes it can't find out whether it's in a project or what's set there, because Cadence's program isn't there, takes too long or can't read the database. Then it asks about a push and a request and says why. In a folder with a `.planning` folder it asks about a commit or a merge too. Anywhere else those go through with a line that says they weren't checked, since it can't tell which folders are projects.

`git.guard_bypass`, set for the project, turns off the push and commit checks there. A merge into a protected branch and a request still ask. The hook sees only what's typed into Bash. Git that runs inside Cadence's own program and scripts doesn't go through it: a release's merge and pushes, the merge that brings a released patch into a working branch, and the branches and merges `/cadence:cad-next` makes. Nor does a `git` hidden inside another command. [INTERNALS.md](https://github.com/crenshawdev/cadence-docs/blob/main/INTERNALS.md) lists the shapes it misses.

**`welcome`** runs when a session starts or resumes. It shows you `cadence-core/welcome.txt` once for each new text, and remembers the last one in the plugin's data folder. It makes no network calls.

Cadence also sends one push notification before it asks you something, when Claude Code has the tool for it. It names the command and what's needed.

## Context7

Cadence uses Context7 when you have it, to look up how a library behaves. It doesn't install it. Without it, the planner reads the tool's own docs page or `--help`.

## Outside the project

Cadence writes here, outside your repository's files:

- The database, `cadence.db`, in `~/.claude/cadence/`. It holds every project's records and your settings, for one project and for all of them.
- `designs/item-12.md` in `~/.claude/cadence/`, the copy of a started item's design that its window reads. It's deleted when the item is finished or dropped.
- `welcome-shown.txt` in the plugin's data folder.
- The repository's own Git config: your name and email, when setup asked for them.
- Scratch folders each run makes for itself with `mktemp -d`, in your temp folder, with copies of plans, diffs, prompts, reports and test output. Your system clears them.

It also reads the plugin's own files and your key file during a provider call.

## Shell commands

`/cadence:cad-next`, `/cadence:cad-backlog` and `/cadence:cad-config` run Cadence's own program. It runs `git` to read the repositories, make and switch branches and merge, `claude agents --json` to see whether another session is busy in the project, `node` for the outside reviews and for a release's files when `git.release_files` is on, and itself again for the window that shows a design. Claude Code's permission check doesn't see those.

No Cadence command pre-approves `Bash`, so each shell command goes through Claude Code's permission check, and your rules decide whether it asks. Claude Code sees the command Cadence runs, such as one of its scripts, and not each command that script runs inside. What they run:

- Cadence's scripts, as `node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/<script>.mjs"`.
- `git`, and `gh`, signed in as you, for a release on GitHub.
- Your project's tests, lint and typecheck: `workflow.test_command` and `workflow.lint_command` from your settings, or the scripts your project's manifests name.
- The check each planned task names.
- For a spike you said yes to, whatever Claude runs to find the answer. It picks the commands, and they can run your project's code.

To stop the prompts, add rules for the commands you trust with `/permissions`.

## Privacy

No telemetry and no analytics. Planning records stay in the database on your machine. No record is committed, so pushing your repository doesn't send them. Records an earlier Cadence committed are still in your repository's history, and pushing that history sends them. Commands that build, test or install your project can use the network. Cadence runs inside Claude Code, so what your session sees goes wherever Claude Code sends it, under the host's policy and not this plugin's.

[Back to the guide](../index.md)
