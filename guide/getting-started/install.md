# Install

Cadence runs inside Claude Code. You'll need Claude Code with plugin support, Node.js and Git on your path, plus the CLI for the forge that hosts your repository:

| Forge | CLI |
|---|---|
| GitHub | `gh` |
| GitLab | `glab` |
| Forgejo or Gitea | `tea` |

Sign in through your chosen CLI before setting up a project. Cadence uses that identity for forge operations.

Two things depend on what you have. Planning a story needs Claude Code's `Workflow` tool, and without it Cadence can build what's already planned but can't plan anything new. Cadence reads CI results on GitHub Actions only, so with a testing policy on GitLab, Forgejo or Gitea, an unattended land opens the request and leaves the merge to you.

## Add the plugin

Run these commands in Claude Code:

```text
/plugin marketplace add https://github.com/crenshawdev/foundation.git
/plugin install cadence@foundation
```

Cadence's scripts have no runtime package dependencies. Installing Cadence doesn't require an `npm install`. The project you build with it will still need its own tools and dependencies.

To see the commands:

```text
/cadence:cad-help
```

This guide writes the full `/cadence:cad-` names so you can use the examples directly.

## Permissions

Cadence's shell commands go through Claude Code's permission checks. Your permission mode and allowed-command rules determine when it asks. An unattended workflow still needs permission to run its commands.

`/cadence:cad-land` publishes your work. Two other commands can change a remote: setup can create a private repository after you say yes, and `/cadence:cad-release` deletes the branch it has merged.

Before Cadence asks you something it sends one push notification, when Claude Code offers the tool for it, saying which command is waiting and what for.

The [permissions and data reference](../reference/permissions.md) describes provider calls, credentials and files outside your project.

## Update or remove

```text
/plugin update cadence@foundation
```

After an update, two kinds of older project need one run of `/cadence:cad-agile`: one planned in phases, and one the agile path of Cadence 4.5.0 to 4.7.0 made. Until then the commands that work from their records stop and say so. [Switch or convert a project](../agile/switching.md) describes it. A newer version can also have a setup question yours hasn't answered, and `/cadence:cad-next` names it.

```text
/plugin uninstall cadence@foundation
```

If you installed Cadence from its own repository before it moved to the Foundation marketplace, switch over once:

```text
/plugin uninstall cadence@cadence
/plugin marketplace add https://github.com/crenshawdev/foundation.git
/plugin install cadence@foundation
```

Once installed, [start the agile path](../agile/start.md).
