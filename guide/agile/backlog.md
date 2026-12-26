# The backlog and refinement

The backlog is one ordered list of stories, bugs and spikes for the whole project. This page covers the list, and then how its top becomes stories that are ready for a sprint.

## See the backlog

```text
/cadence:cad-backlog
```

It opens the open items in a full window, top first. Each line has the item's number, whether it's a story, a bug or a spike, its title, and its epic's number and title. The selected item's description is beside the list, or under it when the terminal has fewer than 130 columns.

| Key | What it does |
|---|---|
| `↑` `↓` `PgUp` `PgDn` `Home` `End` | Select an item, or carry the one you picked up. |
| `m` or `Enter` | Picks the item up. Press it again to keep it where it is. |
| `u` | Puts the item you carry back where it was. |
| `t` | Sends the item to the top. While you carry it, `Enter` still has to keep it there. |
| `Shift` with an arrow | Moves the item one place. |
| `d` | Asks before it drops the item. `y` drops it, and any other key keeps it. |
| `Esc` | Closes the window. An item you carry stays where it was. |

Every change is saved at once, without Claude. When a save fails, the item goes back and the bottom line says why.

The window needs Claude Code's fullscreen layout. Without it, on your phone and in a `claude -p` run, the same list is printed.

## Move or drop an item with one line

```text
/cadence:cad-backlog 12 to top
/cadence:cad-backlog 12 to 5
/cadence:cad-backlog 12 before 9
/cadence:cad-backlog 12 after 9
/cadence:cad-backlog drop 12
```

The place counts from 1. A move is saved at once. `drop` shows the title and asks first, because it deletes the item. An item with tasks can't be dropped. A line Cadence can't read changes nothing and shows the lines that work.

## Add an item

```text
/cadence:cad-backlog add [--story | --bug | --spike] [--epic <number>] <line>
```

Your line becomes the item's title, exactly as you typed it. A bug goes to the top of the backlog, and a story or a spike to the bottom. Cadence asks only for what you left out. With one open epic the item goes there without a question.

When the project has no open epic, the same run asks for one, with [the questions `/cadence:cad-agile` asks](start.md#add-an-epic), and saves the epic and the item together. In a new project it asks the setup questions first.

## Change an item

```text
/cadence:cad-backlog edit <item> [--story | --bug | --spike] [--epic <number>] [<what should change>]
```

The type and the epic are saved at once. For the title, the description or the acceptance criteria, say what you want in your own words. Claude writes the new text, you see the old and the new, and nothing is saved until you say yes. When the text was changed somewhere else in the meantime, you see both versions again.

An acceptance criterion that stays word for word the same keeps whether it's been met. A changed one counts as not met.

## Refine the top entries into stories

```text
/cadence:cad-next
```

For now this works only in a project that Cadence 6 set up, on the backlog that project already has. It doesn't see the items you add with `/cadence:cad-backlog`.

`/cadence:cad-next` takes the project's next step. It refines when no sprint is open, no ready story can be planned, and the backlog holds something that needs refining: an item that hasn't been cut, or a story that was held or sent back.

Refinement runs on the release's branch. When no release is open, Cadence asks which version is next and makes `release/<version>` from the main branch.

Then it lists the entries that need refining, suggests enough for a sprint, and you pick which to take. It reads the code those touch and proposes stories. Each story says what it delivers and has its own acceptance lines, the files it will change, the stories it builds on, the requirements it delivers and a size of S, M or L. Size is the amount of work, never hours, and anything that comes out as an L is split.

Next you get one question, with all the stories in it. If checking an acceptance line costs money, such as running a model, the question says so and how many runs one check takes. Approve the stories, or say what to change. Nothing is written before you approve. The stories are then saved as ready.

A story that was held comes back here with the reason. One that was too big, or that failed its check twice, is usually split. When what held it has been settled since, the hold is lifted.

## Next

Cadence says what comes next. With ready stories that's usually [sprint planning](sprint-planning.md).
