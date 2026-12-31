# How settings resolve

You don't need to tune every setting to start using Cadence. Setup asks about the choices the project needs, and saves them in the database, which the other commands don't read yet. `/cadence:cad-config` changes the settings they do read. This reference covers every setting, including the ones the menu and the walk leave out.

## Choose the right entry point

| Command | Use it for |
|---|---|
| `/cadence:cad-config` | With the menu on, open on six groups of settings, with what this project's section and the top of your file set. Reply with a number to list a group, or say what you want to change. With it off, the default, this opens the full walk. |
| `/cadence:cad-config --walk` | Go through the settings that have a question, up to four at a time, and stop whenever you like. Only what you change is saved. |
| `/cadence:cad-config --roles` | Choose each role's model and effort. The first time, or with `--global`, the answers go to the top of your file and hold for every project. After that they're saved in this project's section. |
| `/cadence:cad-config --review` | Set up outside reviewers and find their models. Add `redetect` to look for newer ones. |
| `/cadence:cad-config --surfaces` | Revisit the project's risk surfaces. |
| `/cadence:cad-config make reviews cheaper` | With the menu on, say what you want in a sentence. Cadence finds the settings you mean, shows each one's current value, new value and file, and writes only after you say yes. |
| `/cadence:cad-config parallelization.enabled=false` | Set one or more settings directly. |

## Turn the menu on

The menu is off until you turn it on:

```
/cadence:cad-config workflow.config_menu=true
```

With it off, `/cadence:cad-config` opens the walk, and a sentence is answered with how to turn the menu on. Everything else works the same either way.

## What the menu shows

`/cadence:cad-config` opens on six groups. Each line says how many settings the group holds and how many the top of your file and this project's section set. Reply with a number to list that group's settings, or with a sentence.

Pick a setting and the menu shows its value in each layer (the default, the top of your file and this project's section) and which one wins. A setting that has no effect right now, such as a review tier when its gate is off, says so and why. You can still set it ahead of time. [Scope and authorization exceptions](#scope-and-authorization-exceptions) lists the settings that follow their own layer rules.

Every change goes through the same preview before it's saved: the file it goes to, the value before and after, and which settings start or stop applying.

A group that holds settings the menu doesn't ask about ends with an Advanced entry, and a group with none shows no such entry. Those settings show what they do instead of a question. Provider model settings in Advanced use their guided setup (`--review`) rather than being typed.

## One file, with a section for each project

All of your settings are in one file, `~/.claude/cadence/config.json`, or the file `CADENCE_GLOBAL_CONFIG` names. What's at its top applies to every project. A project that differs has its own section under `projects`, holding only what is different:

```json
{
  "workflow": { "max_plan_tasks": 6 },
  "git": { "guard_bypass": true },
  "projects": {
    "github.com/octo/toolshed": {
      "workflow": { "max_plan_tasks": 3 },
      "git": { "guard_bypass": true }
    }
  }
}
```

A setting is read in this order, and the first one that has it wins:

1. The project's section.
2. The top of the file.
3. The built-in default for that key.

Lists replace the lower one in full; they aren't appended. An absent setting inherits. An explicit `null` replaces the lower value and has the meaning documented for that key. It isn't a general synonym for removing the setting. Dotted names such as `parallelization.enabled` are how you write a setting on the command line; in the file they're nested objects. If the file is damaged, `/cadence:cad-config` names it and stops before it asks anything.

### How a project is matched

A project with an `origin` remote is named `host/owner/name`, such as `github.com/octo/toolshed`, the same for an https and an ssh address, whatever the letter case and with or without `.git`. The owner and host are in the name so that a clone of somebody else's repository with the same short name can't pick up your settings. The section follows the repository when its folder moves.

A project with no `origin`, or one whose address has no host and owner (a local path), is named by its folder's real path, such as `/home/you/toolshed`. Moving that folder loses the match: rename the section in the file to the new path. A linked worktree uses the main worktree's path, and a project in a subfolder of its repository has that subfolder in its name, so two projects in one repository stay apart.

### Converting an old project file

Cadence moves a project's settings out of `.planning/config.json` into its section. The first Cadence command you run in a project does it, once:

- The settings go into the section, only where leaving one out would change what's in effect. What equals your top or the default isn't copied.
- The original is kept beside itself as `config.json.bak`, and the old file is removed. When git tracks it, the removal is left for you to commit, because Cadence's merges refuse uncommitted changes. The new section is in your own file, so before you commit that removal, tell everybody else who works on the project, and run a Cadence command in the project on your other machines. Anyone who pulls the commit before running a command has neither the old file nor a section, and their project falls back to their top and the defaults. The old file is still in git's history for one who pulled first.
- The answer names what it dropped because Cadence no longer uses it: retired and unknown settings.
- Every setting answers what it answered before. If one wouldn't, nothing is converted.

A conversion that can't finish leaves your files as they were, and the command goes on reading the old file. A project that's a linked worktree is left alone, since its copy belongs to its branch. So is one whose `.planning` folder is a symlink, or otherwise isn't the project's own folder, such as a link to another project's: converting it would store that project's settings under this project's name and delete its file, so its old file is read where it is. A project reached through a symlink higher up, such as a symlinked home folder, still converts. Nothing is converted when the old file or your file can't be parsed. The project's settings are in one place at a time: its section when it has one, otherwise its old file. An old file that comes back later, from a pull or a checkout, isn't read once a section exists, with one exception: a `false` in it for `git.guard_bypass` keeps that setting off in that checkout. Nothing else in it is read, and a `true` there turns nothing on. A warning names each setting whose value in the old file differs from the one in effect, and says when a no there is keeping one off. When nothing differs, it says the file can be deleted. An old file that is there but can't be read, can't be parsed or isn't a JSON object may hold that no, so it keeps the setting off in that checkout, and the warning names it and says to repair or delete it. Only a file that isn't there counts as no old file.

### The two-yes rule

`git.guard_bypass` is on only when the top of the file and the project's section both say yes, so a repository can't turn it on for you by bringing its own file. Converting keeps that: a project's yes is kept when the top also said yes, and a yes that did nothing is left out, so a yes you add to the top later doesn't turn it on. While an old project file that says no to it is still in a checkout, that setting stays off in that checkout even when the section and the top say yes: delete the file, or change its no, to turn it on there. An outside reviewer in `review.reviewers` still has to be in the top's own list.

## Scope and authorization exceptions

| Setting | Rule |
|---|---|
| `workflow.test_command`, `workflow.lint_command`, `review.key_file` | Honored only from the top of your file. `/cadence:cad-config` saves them there by itself, and a project section's value is ignored, because it would choose a command to run or a key file to read on your machine. |
| `database.folder` | Honored only from the top of your file, so a cloned repository can't choose where your records are kept. |
| `git.release_files` | Counts only when the project's own section (or its old file) sets it. `config.mjs set --global` refuses it, and a value at the top of your file does nothing. |
| `git.guard_bypass` | Must be explicitly true at the top and in the project's section to turn off the git-guard hook's push and commit rails. |
| Outside models in `review.reviewers` | Must also be in the top's own list. Adding one there lets it review every project that lists it, and every project with no list of its own. |
| `worktree.baseRef` | Claude Code host setting, outside the schema. Governs where subagent worktrees start. |

The pages below use **repository or user-global** for ordinary settings, **repository only** for project-bound settings and **user-global only** for machine-owned settings. The checks above still apply after values have been merged.

## Retired settings

A config that still holds a retired setting keeps working. `set` refuses to write one and says what replaced it.

- `commit_docs` under `planning`: Cadence commits no planning record.
- `release_branch_name` under `git`: Cadence no longer keeps a release branch name.
- `mode` under `review`: each reviewer's findings are always checked separately.
- `gate` under `review.triggers.risk_surface`: the risky code review is gone.
- `stakes`: `/cadence:cad-config` offers to turn it into the role settings it stood for, and removes it.
- `scope`, `strong_areas`, `required_jobs` and `coverage` with its `lines`, `branches`, `statements`, `include`, `exclude` and `commands`, under `testing`: Cadence has no testing policy anymore.
- `forge_provider`, `forge_repo` and `forge_host` under `git`: Cadence takes the code host from the project's setup.
- `escalate_on_failure` under `model`: a failed try isn't retried at a harder effort anymore.
- `auto_branch`, `create_tag`, `on_land_cleanup`, `issue_check` and `auto_close` under `git`: they went with the commands that landed work.
- `backend` under `memory`: the search of old planning notes is gone.
- `gate` under `review.triggers.plan` and `review.triggers.diff`, and `when` under `review.triggers.diff`: `/cadence:cad-next` decides when its reviews run and what happens to what they find.
- `tier` and `effort` under `review.triggers.risk_surface`: the risky code review is gone.
- `enabled`, `tier`, `effort` and `attempt_threshold` of the consult, under `review`: the second-model consult is gone.
- `tier` and `effort` of the decision review, under `review`: the decision review is gone.

A config file that still holds a setting that went in version 7 gets a warning from `/cadence:cad-config` and `/cadence:cad-next` until it's taken out with `config.mjs unset <key>`, with `--global` for the top of the file. Cadence leaves a project's `.github/cadence/coverage-policy.json` and the CI job built from it alone: both are the project's own and go on working.

## Inspect and change values

Cadence's `config.mjs` command is the validated interface. In the examples below, `CLAUDE_PLUGIN_ROOT` must point to your installed Cadence plugin; run from the project directory.

```sh
# Read effective values, including inherited settings.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" get parallelization.enabled

# Check a proposed change without writing it.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" check parallelization.enabled=false

# Set a machine-wide default.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" set --global parallelization.enabled=false

# Remove this project's override so inheritance applies again.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" unset parallelization.enabled
```

`set` validates all supplied pairs before writing them together. `unset` removes keys from one layer; it doesn't erase an inherited value. Add `--global` when removing a setting from the top of your file. `keys` lists the settings, `validate` checks the configuration, and `preview <key>=<value>` shows what a change would do without writing it.

For a simple inheritance example, suppose the top of your file disables parallelization and this project's section enables it. The project runs with `true`. Removing its override exposes the global `false`; removing both returns to the built-in `true`. Execution still checks whether the stories can safely run in parallel.

## Find a setting

- [Roles and models](roles.md)
- [Reviews](reviews.md)
- [Execution and parallelism](execution.md)
- [Git and publishing](git.md)
- [Project records](records.md)
