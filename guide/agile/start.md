# Start the agile path

The agile path takes work from an epic, through a backlog, to planned sprints, a review and a release. One command starts it and adds each epic.

```text
/cadence:cad-agile
```

Run it in the project's directory. You can run it again later to add another epic, even while other work is open. Text after the command is the new epic's title, as in `/cadence:cad-agile Export to CSV`.

What it saves goes in Cadence's database. For now only `/cadence:cad-agile` and `/cadence:cad-backlog` read it. The other commands don't see it yet, and for now `/cadence:cad-next` and `/cadence:cad-release` need a project that Cadence 6 set up.

## The setup questions

The first run asks what the project needs, once:

- **Reviewers.** Which outside models review your work beside Claude. Cadence looks for keys for OpenAI, Gemini, DeepSeek and DeepInfra, offers the ones that work with the models it would use, and says why another can't review. Without a key there's no question, and Claude reviews alone.
- **Code host.** GitHub, GitLab, Forgejo or none. It's asked only when the repository's address doesn't say GitHub or GitLab. Forgejo also needs the address you browse to.
- **Risky areas.** Which kinds of change get an extra review: logins, database changes, billing, concurrency, destructive operations, secrets, public APIs, untrusted input and memory handled by hand. Pick any of them, or none. Every match costs tokens.
- **Git name and email,** when Git doesn't have them. They're saved in this repository's Git config.
- **Tests.** Whether Cadence should write tests.

An answer that can't be used is asked for again, with the reason. The answers are saved when you press Done, before the questions about the epic.

## Add an epic

Cadence asks what the epic is called, what it should achieve, whether it's a catch-all, and whether it's part of an initiative. A catch-all is an epic that never finishes on its own, such as small fixes, so it needs a review date. An initiative is really large work that takes in several epics. Pick one you already have, or make a new one there.

The epic is saved after the last answer, by itself. To put work in it, [add items to the backlog](backlog.md#add-an-item).

## Change an epic

```text
/cadence:cad-agile edit <epic> [--initiative <number or none>] [--catch-all <yes or no>] [--review <date or none>] [<what should change>]
```

The flags are saved at once. A date looks like `2027-03-01`. A flag without a value, or with one Cadence can't use, asks its question, and so does a catch-all that would have no review date. `--initiative` without a number is also how you make a new initiative for the epic.

For the title or the description, say what you want in your own words after the flags. Claude writes the new text, and you see the old and the new. Nothing is saved until you say yes. With nothing after the number, Claude asks what should change.

## Where the questions appear

- **In the terminal** they open in a panel, and code runs the whole command without Claude. Escape closes the panel and saves nothing from the questions on screen.
- **On your phone,** or where the panel can't open, Claude asks them in Claude Code's question box and passes your answers along. When you send a message from your phone while the panel is open, it closes and the questions move there.
- **In a `claude -p` run** they're printed. Resume the session with your answers to go on.

While the panel is open, `/cadence:cad-agile` and `/cadence:cad-backlog` ask you to finish or close it before anything that needs a question. A line that needs none still works.
