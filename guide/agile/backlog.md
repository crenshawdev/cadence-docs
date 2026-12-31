# The backlog and refinement

The backlog is one ordered list of stories, bugs and spikes for the whole project. This page covers the list, and then how what's on it becomes stories that are ready to build.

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
| `d` | Asks before it drops the item, and says when its tasks go too. `y` drops it, and any other key keeps it. |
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

The place counts from 1. A move is saved at once. `drop` shows the title and asks first, because it deletes the item. When the item is planned or partly built, the question says so, and its tasks go with it. Its Git branch stays. It can't be dropped while it's being built. Dropping the only bug of a [patch](release.md#patch-releases) also puts the repositories inside the project back on the branch they were on before. A line Cadence can't read changes nothing and shows the lines that work.

## Add an item

```text
/cadence:cad-backlog add [--story | --bug | --spike] [--epic <number>] <line>
```

Your line becomes the item's title, exactly as you typed it. A bug goes to the top of the backlog, and a story or a spike to the bottom. Cadence asks only for what you left out. With one open epic the item goes there without a question. A bug whose cause you don't know yet can go in as a [spike](#run-a-spike), and the answer is then the cause.

When the project has no open epic, the same run asks for one, with [the questions `/cadence:cad-agile` asks](start.md#add-an-epic), and saves the epic and the item together. In a new project it asks the setup questions first.

## Change an item

```text
/cadence:cad-backlog edit <item> [--story | --bug | --spike] [--epic <number>] [<what should change>]
```

The type and the epic are saved at once. For the title, the description or the acceptance criteria, say what you want in your own words. Claude writes the new text, you see the old and the new, and nothing is saved until you say yes. When the text was changed somewhere else in the meantime, you see both versions again.

An acceptance criterion that stays word for word the same keeps whether it's been met. A changed one counts as not met.

New text for the description or the criteria of a planned item deletes its design, its tasks and your rulings on its plan, and the question says so. The next `/cadence:cad-next` plans it again from the code on its branch. A new title, type or epic leaves the plan alone. While the item is being built, its text can't be changed.

## Pick what to start and refine it

```text
/cadence:cad-next
/cadence:cad-next 12
/cadence:cad-next epic 3
```

`/cadence:cad-next` shows what you can start: the backlog in your order, with `✓` on what's ready and `▶` on what's started, and below it the open epics that have no stories yet. An item is ready once it has an acceptance criterion, and a spike always counts as ready. The top one is recommended, because it's first in your backlog. With one item started, `/cadence:cad-next` carries on with it, and with two or more the highest of those is recommended. In the terminal this opens the backlog's window, where `c` starts the selected line and the other keys work as above. Elsewhere the list is printed.

Pick an item that isn't ready, or an epic with no stories, and Claude drafts it. Pick a ready story or bug and it's [planned and built](build.md). Pick a spike and Claude [finds the answer](#run-a-spike). Anything else says why it can't start. An epic that has stories names its open ones, and a catch-all takes its items one at a time with `/cadence:cad-backlog add`.

Picking a bug asks first whether it goes in this release or in a patch release, once for each bug. "This release" builds it on its epic's branch with everything else. "A patch release" builds it on a patch branch off your main branch, so it can [go out on its own](release.md#patch-releases). The first bug for a patch asks what that branch should be called, which can't be a name an earlier patch had or an open epic's branch, and the next ones go onto it until it's released. The answer stays with the bug. To change it, drop the bug and add it again. A bug that's already being planned or built isn't asked about.

Before a patch branch is made, main is brought up to date from the remote, in the project and in each repository inside it. No patch branch is made when a remote can't be reached, a main has commits that aren't on the remote, or a main can't be found. You're told which, nothing is saved, and the next pick asks again.

The first time you pick something from an epic, Cadence asks which branch the epic's work goes on: the one you're on, another that exists, or a new one. It's saved with the epic, and you're on it before Claude reads the code. When that branch is gone, you're asked again. [`/cadence:cad-agile edit <epic> --branch <name>`](start.md#change-an-epic) changes it. A bug that goes in a patch doesn't ask for the epic's branch, because its work goes on the patch branch.

Claude reads the code and asks only what the epic, your words and the code don't answer. Then you see each story in full: its title, description and acceptance criteria. Work too big for one story is split. Say yes to save a story, no to leave it out, or say what to change and you see it again. Nothing is saved until every story has an answer.

The first part of a split item keeps its number, place and type, and the others come right after it. An epic's stories go to the bottom of the backlog, in the order they have to be built.

## Run a spike

A spike is a question on your backlog. It skips refinement and is never planned or built, so it also runs in a folder without a Git repository. Pick one like any other item. In a repository you're put on the epic's branch first.

Claude reads the question, the epic and the code, and shows what it'll try: what comes first, what each outcome would tell you and when it gives up. You're asked "Should Claude try this?":

- **Yes.** Claude finds out in your session. The answer is saved with the item, the item is closed and you read the whole answer.
- **No.** Nothing is saved, and the spike stays where it was in your backlog.
- **Your own words.** Claude writes what it'll try again, and you're asked again.

Only the answer is kept. When the session stops halfway, nothing was saved, not even your yes. Claude is told to leave the project as it was, but Cadence doesn't check that. A file left changed has to be committed or stashed before you can pick anything, and Cadence says nothing about a new one.

When Claude can't find out, nothing is saved and the spike stays open. You see what it saw and what it would try next, and you're asked about that. When the spike's text changes in the meantime, you're asked again before an answer is saved. When somebody closes it, drops it or turns it into a story or a bug, the answer isn't saved and you're told why. An item that was planned or built before it became a spike can't run. Turn it back with `/cadence:cad-backlog edit <item> --story` or `--bug`.

From then on Claude gets the answer when it drafts and plans the epic's other items. An item that's planned already keeps its plan.

`/cadence:cad-next` with a closed spike's number shows the answer again. A closed spike is gone from the backlog and never shows up in a release. When the answer is the cause of a bug, add the fix yourself with `/cadence:cad-backlog add --bug`.

## Next

Once a story's text is in, the same run goes on to [plan and build it](build.md). After an epic is broken into stories, you're asked which one to start.
