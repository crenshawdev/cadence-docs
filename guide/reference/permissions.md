# Permissions and data

Cadence sends no telemetry and keeps its records in a database on your machine. Outside reviewers are off until you turn them on. Publishing goes through your own Git and forge CLI. Everything else it touches outside the project is listed here, so you don't have to read the scripts to find out.

## Outside reviewers

The reviewer that ships is a Claude agent in your session. It needs no key.

An outside model reviews here only when two lists name it: the one in force for the project, and the one in your own config. A repository's list can't turn one on by itself, so cloning a repo that lists `openai` changes nothing until you've added `openai` yourself. Adding it to your file lets it review every project that lists it, and every project with no list of its own. `/cadence:cad-config --review` says that before it asks.

| Provider | Host | Key |
|---|---|---|
| OpenAI | `https://api.openai.com` | `OPENAI_API_KEY` |
| Gemini | `https://generativelanguage.googleapis.com` | `GEMINI_API_KEY` |
| DeepSeek | `https://api.deepseek.com` | `DEEPSEEK_API_KEY` |
| DeepInfra | `https://api.deepinfra.com` | `DEEPINFRA_API_KEY` |

A key comes from the environment first, then from `~/.config/cadence/providers.env` (under `$XDG_CONFIG_HOME` when that's set), or the file `review.key_file` names in your own config. That means a script reads a credential off your machine. It's never printed or written to a config file, and it goes only to its own provider. If other users can read the key file, Cadence warns you.

### What an outside model is sent

Once a model is turned on, its reviews run when their gate says so. You aren't asked each time.

| When | What it's sent |
|---|---|
| `/cadence:cad-next` reviews a plan | The item's title, description and criteria, the agreed design when there is one, and the plan's tasks and choices. |
| `/cadence:cad-next` reviews a build | The same item, the agreed design when there is one, the tasks, and the diff of everything built for it, in the repositories inside the project too. |
| `/cadence:cad-plan-review` | The whole plan, the project note and requirements when they're saved, and the sources the plan names. |
| A task or a debug fix is reviewed | The complete diff of the commits under review, with file names, removed lines and context. A risk review sends the whole range, not only the lines that matched. |
| A fix is reviewed again | The diff of the fix, or the changed plan, with the findings it was for. |
| `/cadence:cad-decision-review` | The whole document that holds the decision. |
| You say yes to a consult | A description of the problem: the goal, what was tried, what each try showed and the exact failure. No files. |
| `/cadence:cad-config --review`, or setup when nobody has picked reviewers yet | Nothing from the project. The key lists the models it can use. |

Every review also carries Cadence's reviewer instructions, and says which files and lines it's looking at. `/cadence:cad-minimalism-review` never uses an outside model.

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
| Findings in one review | 100. A consult gives at most 10 ideas. |

## Your forge

These go through your own `gh`, `glab` or `tea`, signed in as you:

- **Unfixed findings** can become issues, the ones you pick. Cadence looks for a duplicate first, takes out the credentials it recognizes, and asks again before a risk finding goes to a public tracker.
- **`/cadence:cad-land`** opens a request when you choose that, or a whole request, merge and cleanup by itself when `git.auto_close` is on at the top of your config file and in the project's section. It doesn't delete the branch on the host.
- **`/cadence:cad-release`** opens a release's request where main only takes one, and merges it once the required checks pass. That works on GitHub only for now.
- **Reading only:** the issues your commits name, the state of a request, the CI results of one commit on GitHub, what a release's main branch requires, and its release job.

And these go through `git`:

- `/cadence:cad-release` publishes a release by itself. Once you've given the version, it pushes the main branch and the tag without asking again. For a request it pushes a branch `cadence/publish-<version>`, and removes it once the tag is there.
- `/cadence:cad-land` pushes everything else, the way you chose. It asks before it pushes a tag.
- `/cadence:cad-next` fetches your main branch before it makes a patch branch, in the project and in each repository inside it, and pushes nothing.

## The hooks

**`git-guard`** runs before each Bash call and acts only in a Cadence project. It asks or refuses, and never approves:

- It asks before a push that could reach a protected branch, or that it can't rule clear of one.
- A commit on a protected branch, or a merge into one, follows `git.on_protected`.
- It asks before a request is opened or merged with `gh`, `glab` or `tea`.
- If a config file is damaged it asks about every push and commit.

`git.guard_bypass`, set at the top of your config file and in the project's section, turns off the first two. The hook sees only what's typed into Bash. Git that runs inside Cadence's own program and scripts doesn't go through it: the unattended land, a release's merge and pushes, the merge that brings a released patch into a working branch, and the branches and merges `/cadence:cad-next` makes. Nor does a `git` hidden inside another command. [INTERNALS.md](https://github.com/crenshawdev/cadence-docs/blob/main/INTERNALS.md) lists the shapes it misses.

**`welcome`** runs when a session starts or resumes. It shows you `cadence-core/welcome.txt` once for each new text, and remembers the last one in the plugin's data folder. It makes no network calls.

Cadence also sends one push notification before it asks you something, when Claude Code has the tool for it. It names the command and what's needed.

## Context7

Cadence uses Context7 when you have it, to look up how a library behaves. It doesn't install it. Without it, the planner reads the tool's own docs page or `--help`, and a decision review checks the installed source and says what it couldn't check.

## Workflows

Some commands start a Claude Code workflow, which runs several agents at once:

- `cadence:review-panel` runs the risk review and any `adjudicated` review, with a checking agent for each reviewer that raised something.

Their agents run Cadence's own scripts, and may call the outside models you turned on. After a review, Cadence reads that run's file and journal from Claude Code's session folder to collect the findings. It changes neither.

## Outside the project

Cadence writes here, outside your repository's files:

- The database, `cadence.db`, in `~/.claude/cadence/` or the folder `database.folder` names. It holds every project's records.
- `~/.claude/cadence/config.json`, or the file `CADENCE_GLOBAL_CONFIG` names, when you save a setting, yours or a project's, and when the first command in a project converts its old `.planning/config.json` into a section of it.
- `designs/item-12.md` in `~/.claude/cadence/`, the copy of a started item's design that its window reads. It's deleted when the item is finished or dropped.
- `worktree.baseRef` in a Claude Code settings file you pick.
- `welcome-shown.txt` in the plugin's data folder.
- The repository's own Git config: your name and email when setup asked for them, and `cadence.releaseBranch`.
- Scratch folders each run makes for itself with `mktemp -d`, in your temp folder, with copies of plans, diffs, prompts, reports and test output. Your system clears them.
- The file `HEADROOM_CLEAR_POINT` names, when the Headroom plugin asks for it.

It also reads the plugin's own files, your key file during a provider call, and Claude Code's settings files to learn where worktrees start.

## Shell commands

`/cadence:cad-next` and `/cadence:cad-backlog` run Cadence's own program. It runs `git` to read the repositories, make and switch branches and merge, `claude agents --json` to see whether another session is busy in the project, `node` for the outside reviews and to choose each agent's model, and itself again for the window that shows a design. Claude Code's permission check doesn't see those.

No Cadence command pre-approves `Bash`, so each shell command goes through Claude Code's permission check, and your rules decide whether it asks. Claude Code sees the command Cadence runs, such as one of its scripts, and not each command that script runs inside. What they run:

- Cadence's scripts, as `node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/<script>.mjs"`.
- `git`, and your forge CLI.
- Your project's tests, lint and typecheck: `workflow.test_command` and `workflow.lint_command` from your own config, or the scripts your project's manifests name.
- The check each planned task names.
- For a spike you said yes to, whatever Claude runs to find the answer. It picks the commands, and they can run your project's code.

To stop the prompts, add rules for the commands you trust with `/permissions`. An unattended `/cadence:cad-land` stops at the first command your settings don't approve, so set those before you turn on `git.auto_close`.

## Privacy

No telemetry and no analytics. Planning records stay in the database on your machine. No record is committed, so pushing your repository doesn't send them. Records an earlier Cadence committed are still in your repository's history, and pushing that history sends them. Commands that build, test or install your project can use the network. Cadence runs inside Claude Code, so what your session sees goes wherever Claude Code sends it, under the host's policy and not this plugin's.

[Back to the guide](../index.md)
