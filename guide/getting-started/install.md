# Install

Cadence runs inside Claude Code. You'll need Claude Code with plugin support, Node.js and Git on your path. To publish a release of a project on GitHub you also need `gh`, installed and signed in.

## Add the plugin

Run these commands in Claude Code:

```text
/plugin marketplace add https://github.com/crenshawdev/foundation.git
/plugin install cadence@foundation
```

Cadence's scripts have no runtime package dependencies. Installing Cadence doesn't require an `npm install`. The project you build with it will still need its own tools and dependencies.

The [command reference](../reference/commands.md) lists the commands. This guide writes the full `/cadence:cad-` names so you can use the examples directly.

## Permissions

Cadence's shell commands go through Claude Code's permission checks. Your permission mode and allowed-command rules determine when it asks.

`/cadence:cad-release` publishes a release by itself, through a request on GitHub only for now. Any other push is your own.

Before Cadence asks you something it sends one push notification, when Claude Code offers the tool for it, saying which command is waiting and what for.

The [permissions and data reference](../reference/permissions.md) describes provider calls, credentials and files outside your project.

## Update or remove

```text
/plugin update cadence@foundation
```

Cadence 7 starts fresh. It doesn't bring over a project that was planned in phases or made by the agile path of Cadence 4.5.0 to 4.7.0.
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
