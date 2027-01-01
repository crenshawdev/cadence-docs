# Test and lint commands

An item's builder runs your project's checks while it works. Without these settings it uses what the project itself has. They can be different for each project, and the value goes into the builder's order as you typed it.

```text
/cadence:cad-config workflow.test_command=cargo test --locked
```

Set `workflow.test_command` if you can. It's the suite the builder runs after its last task and after fixes.

## Settings

### `workflow.test_command`

**Default:** not set · **Takes:** any command on one line · **Scope:** one project or all projects.

The command that runs the whole suite. While it isn't set, the builder runs the project's own test script.

### `workflow.lint_command`

**Default:** not set · **Takes:** any command on one line · **Scope:** one project or all projects.

The lint command the builder runs before each commit. While it isn't set, it runs the project's own lint and typecheck. An error on a line the task changed has to be fixed before the commit, and one anywhere else is left.
