# How settings resolve

You don't need to change a setting to start using Cadence. Setup asks about the choices a project needs, and every setting has a default. `/cadence:cad-config` opens the settings in a panel, and you change them there. A setting you type with its value is saved right away, without a question and without Claude.

## See your settings

```text
/cadence:cad-config
```

The panel opens with the tabs Plan, Build, Review and Git. Each row is one setting: its plain name, its real name beside it, its value and where that comes from, which is `this project`, `all projects` or `Cadence`, the default. What you've changed has a ● and a color, and the defaults are dim. Under the setting you're on, you read what it does and what its value means.

| Key | What it does |
|---|---|
| Left and right | Switch tabs. |
| Up and down | Pick a setting. |
| Enter | Opens the setting's choices, each with a few words on what it means, or a text field when it takes something you type. Enter again saves it. |
| `s` | Flips the switch at the top, between this project and all projects. |
| `d` | Takes out the value you've set, so the default counts again. |
| Escape | Closes the panel. What you've saved stays saved. |

Left closes the choices without changing anything, and up or down leaves the text field. Enter on an empty text field does the same as `d`.

A change counts for this project, unless the switch is on all projects. `d` also works where the switch is: when you take out this project's value, the one for all projects counts, if there is one. To take that one out, press `s` first.

To open the panel on a tab or a setting, type a word from its name:

```text
/cadence:cad-config review
/cadence:cad-config git.base_branch
```

On your phone, or anywhere else the panel can't open, the question box asks the same: the tab, the setting, and then the new value and where it counts. It changes one setting at a time. To take out one that has fixed choices, type its name with nothing after the `=`, as below.

## Which value counts

A setting can have a value for one project and another for all projects. Cadence takes the first one there is:

1. The project's own value.
2. The value for all projects.
3. Cadence's default.

A list replaces the other one whole. The two aren't put together.

## Change a setting

| You type | What happens |
|---|---|
| `/cadence:cad-config git.base_branch=develop` | Saves it for this project. |
| `/cadence:cad-config --global git.base_branch=develop` | Saves it for all projects. `--global` can go at the end of the line too. |
| `/cadence:cad-config git.base_branch=` | Takes this project's value out. You see which value counts now and where it comes from. |
| `/cadence:cad-config --global git.base_branch=` | Takes the value for all projects out. |

One line sets one setting. Everything after its first `=` is the value, so a command can hold spaces and more `=` signs, and needs no quotes.

When you set something for all projects and this project has a value of its own, Cadence says that the project's own still counts here. A setting Cadence doesn't have isn't saved, and neither is a value the setting can't use. You see what's allowed instead.

A project has to be there before it can have settings of its own. In a folder without one, run `/cadence:cad-agile` first, or add `--global`.

A change counts from the next time Cadence needs the setting. An agent that's already at work keeps what its order said.

## For one project only

`git.guard_bypass` and `git.release_files` can't be set for all projects, because each lets Cadence do something in a repository that it otherwise wouldn't. One yes in the project turns them on there:

```text
/cadence:cad-config git.guard_bypass=true
```

## Where they're kept

Settings are in Cadence's database with the rest of its records. [State and records](../how-it-works/records.md) says where that is. When the database can't be read, Cadence stops and shows what it said. It never goes on with the defaults as if nothing was set.

## Find a setting

- [Roles and models](roles.md)
- [Reviews](reviews.md)
- [Test and lint commands](execution.md)
- [Git and publishing](git.md)
