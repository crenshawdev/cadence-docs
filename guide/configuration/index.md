# How settings resolve

You don't need to tune every setting to start using Cadence. Setup asks about the choices the project needs, and `/cadence:cad-config` lets you revisit them. This reference covers every setting, including the ones the menu and the walk leave out.

## Choose the right entry point

| Command | Use it for |
|---|---|
| `/cadence:cad-config` | With the menu on, open on six groups of settings, with what this repo and your global config set. Reply with a number to list a group, or say what you want to change. With it off, the default, this opens the full walk. |
| `/cadence:cad-config --walk` | Go through the settings that have a question, up to four at a time, and stop whenever you like. Only what you change is saved. |
| `/cadence:cad-config --roles` | Choose each role's model and effort. The first time, or with `--global`, the answers go to your own file and hold for every project. After that they're saved for this one. |
| `/cadence:cad-config --review` | Set up outside reviewers and find their models. Add `redetect` to look for newer ones. |
| `/cadence:cad-config --surfaces` | Revisit the project's risk surfaces. |
| `/cadence:cad-config --testing` | Accept or adjust the testing policy. |
| `/cadence:cad-config make reviews cheaper` | With the menu on, say what you want in a sentence. Cadence finds the settings you mean, shows each one's current value, new value and file, and writes only after you say yes. |
| `/cadence:cad-config parallelization.enabled=false` | Set one or more settings directly. |

## Turn the menu on

The menu is off until you turn it on:

```
/cadence:cad-config workflow.config_menu=true
```

With it off, `/cadence:cad-config` opens the walk, and a sentence is answered with how to turn the menu on. Everything else works the same either way.

## What the menu shows

`/cadence:cad-config` opens on six groups. Each line says how many settings the group holds and how many your global config and this repo set. Reply with a number to list that group's settings, or with a sentence.

Pick a setting and the menu shows its value in each layer (the default, your global config and this repo) and which one wins. A setting that has no effect right now, such as a review tier when its gate is off, says so and why. You can still set it ahead of time. [Scope and authorization exceptions](#scope-and-authorization-exceptions) lists the settings that follow their own layer rules.

Every change goes through the same preview before it's saved: the file it goes to, the value before and after, and which settings start or stop applying.

A group that holds settings the menu doesn't ask about ends with an Advanced entry, and a group with none shows no such entry. Those settings show what they do instead of a question. Provider model settings in Advanced use their guided setup (`--review`) rather than being typed.

## Repository, user-global, then defaults

The normal read order is:

1. The repository's `.planning/config.json`.
2. Your user-global `~/.claude/cadence/config.json`.
3. The built-in default for that key.

`CADENCE_GLOBAL_CONFIG` can relocate the user-global file. If either file is damaged, `/cadence:cad-config` names it and stops before it asks anything. Dotted names such as `parallelization.enabled` are how you write a setting on the command line. In the files they're nested objects, which merge by key. Lists replace the lower layer's list in full; they aren't appended.

An absent setting can inherit a value. An explicit `null` replaces the lower layer's value and has the meaning documented for that key. It isn't a general synonym for removing the setting.

## Scope and authorization exceptions

| Setting | Rule |
|---|---|
| `workflow.test_command`, `workflow.lint_command`, `review.key_file` | Honored only from your user-global configuration. `/cadence:cad-config` saves them there by itself, and a repository's value is ignored, because it would choose a command to run or a key file to read on your machine. |
| `testing.*` | Repository-only. A change also rewrites `.github/cadence/coverage-policy.json`, which has to be committed for CI to see it. |
| `git.forge_repo` | Must be set for this repository. A global value is refused. |
| `git.release_files` | Counts only when this repository's own file sets it. `config.mjs set --global` refuses it, and a value you write in your own file does nothing. |
| `git.auto_close` | Must be true in both files to authorize unattended landing. `/cadence:cad-config` offers to set the second one. |
| `git.guard_bypass` | Must be explicitly true in both layers to turn off the git-guard hook's push and commit rails. |
| Outside models in `review.reviewers` | Must also be in your user-global list. Adding one there lets it review every project that lists it, and every project with no list of its own. |
| `worktree.baseRef` | Claude Code host setting, outside the schema. Governs where subagent worktrees start. |

The pages below use **repository or user-global** for ordinary settings, **repository only** for project-bound settings and **user-global only** for machine-owned settings. The publishing and provider checks above still apply after values have been merged.

## Retired settings

A config that still holds a retired setting keeps working. `set` refuses to write one and says what replaced it.

- `release_branch_name` under `git`: the open release's branch is kept in the repository's own Git config, as `cadence.releaseBranch`.
- `mode` under `review`: each reviewer's findings are always checked separately.
- `gate` under `review.triggers.risk_surface`: the risk review always blocks, so there's nothing to choose.
- `deferred` as a review gate: it runs as `blocking`, with one warning.
- `stakes`: `/cadence:cad-config` offers to turn it into the role settings it stood for, and removes it.

## Inspect and change values

Cadence's `config.mjs` command is the validated interface. In the examples below, `CLAUDE_PLUGIN_ROOT` must point to your installed Cadence plugin; run from the project directory.

```sh
# Read effective values, including inherited settings.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" get parallelization.enabled

# Check a proposed change without writing it.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" check parallelization.enabled=false

# Set a machine-wide default.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" set --global parallelization.enabled=false

# Remove a repository override so inheritance applies again.
node "${CLAUDE_PLUGIN_ROOT}/cadence-core/bin/config.mjs" unset parallelization.enabled
```

`set` validates all supplied pairs before writing them together. `unset` removes keys from one layer; it doesn't erase an inherited value. Add `--global` when removing a user-global setting. `keys` lists the settings, `validate` checks a configuration file, and `preview <key>=<value>` shows what a change would do without writing it.

For a simple inheritance example, suppose your global setting disables parallelization and this repository enables it. The repository runs with `true`. Removing its override exposes the global `false`; removing both returns to the built-in `true`. Execution still checks whether the stories can safely run in parallel.

## Find a setting

- [Roles and models](roles.md)
- [Reviews](reviews.md)
- [Testing](testing.md)
- [Execution and parallelism](execution.md)
- [Git and publishing](git.md)
- [Project records](records.md)
