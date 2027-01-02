# Plan and build an item

Pick a ready story or bug and Cadence plans it, asks you about what the plan had to decide, and builds it on a branch of its own. This page covers that far. [Review, check and merge](review.md) covers the rest.

```text
/cadence:cad-next 12
```

One run takes one item all the way. A story you've just refined goes straight on. After an epic is broken into stories you're asked which one to start, and "None for now" ends the run.

## The design

When an item needs a new class, or a change in what a class holds, what you can ask of it or how that can end, the planner writes a design before any tasks. It has the problem, how it can end, the solution with a class diagram that marks what's new and changed, and what you notice. When the item needs none of those, the tasks are written right away.

The design opens in a window of its own. The panel asks its open questions, each with what Claude picked, why, the downside and the sentence of the design that has the pick. After them it asks "Is this how you'd do it?".

- Say yes and take every pick, and the design is agreed as you saw it. The planner writes the tasks from it.
- Say yes with another answer to one of the questions, and the planner puts it in the text. You see the design again.
- Say no, or type your own words, and the design changes and you see it again, as often as you like.

What you've answered is in the text, so it isn't asked again.

Closing the panel saves no answer, and `/cadence:cad-next 12` shows the design and asks again. When the window can't open, the run stops and says why. The design is still saved, and the next `/cadence:cad-next 12` shows it.

On your phone you get the design's text in the chat, without the diagram and with a line that says where it is. The window opens on your computer too, and when it can't, the run on your phone stops as well. In a `claude -p` run or another session without the panel you get the same text, and no window opens.

A design that turns out wrong, while it's planned or built, comes back to you with the reason. When there's a plan already, it waits. After your yes you read "Changing the plan of item 12.", and the planner changes the plan there was, with your answers in it and with what still had to be fixed. When the design changes before there's a plan, you read "Planning item 12." and the planner writes its first one, with your answers kept. What's built stays built and on the item's branch, and what has to change in it becomes a new task.

You're only asked what's new. What you've answered about the design, the plan or the build isn't asked again, and what you left as it is isn't brought up again. Where the design you said yes to settles something another way than you did before, the design counts. When an old answer can't work with the new design, a new question names it and says what's wrong with it. The report at the end also has what you left and what was dropped as rare before the design changed.

An item whose tasks were saved before Cadence kept the plan is planned from scratch once more. What you decided and left stays.

With designs turned off in setup, there's no design to see. The planner writes the tasks right away, and a builder that can't go on always asks you.

## The plan

The planner reads the code on the epic's branch, or on the patch branch for a bug that goes in a [patch](release.md#patch-releases), and writes the tasks. Each says what has to become true, in which files, which existing code to use and how to tell that it's done. When the story is too big for one plan, Claude splits it and shows you the parts, as in refinement. Say yes and the first part is planned. Say no to the first part and the run ends, and the next one plans the story as one.

## Your choices

Whatever the story and the code don't settle is a choice, and it's yours to rule on unless it's about a rare case. You're asked as soon as the planner is done, before anybody checks the plan. With nothing to ask, the check starts by itself.

When the case would hardly ever happen in normal use, the planner's pick counts and you aren't asked, also for a choice the plan checker added. You see a line for each of those before the build: "Rare case, so the planner's pick counts: ...". You're still asked about a rare choice when it's about losing work or about security, or when there's no pick.

The panel shows one choice at a time, with what Claude picked, why, and the downside. Take it, take another, or say what you want in your own words. When an answer isn't the pick, the planner changes the plan to match, and a new question that brings up is asked right away. When you take every pick, the plan goes to the check as it is.

Nothing is built until every choice you're asked about has a ruling. Closing the panel loses the answers since the last Done, and `/cadence:cad-next 12` asks again.

## The check

The plan that's checked has your answers in it. The plan checker and Claude's reviewer read it, and so do the outside models you turned on. Another reviewer then tries to prove each finding wrong, the plan checker's too, and says how rare its case is. An outside model that doesn't answer is named, and the review goes on without it.

A finding that holds up is dropped when it would hardly ever happen in normal use. It isn't dropped when somebody would lose work, when it's about security, when it goes against the page on how to write code, or when it would leave an acceptance criterion unmet. Once the item is finished you see a line for each finding that was dropped: "Dropped, because it would hardly ever happen: ...".

When the check leaves nothing to change, the tasks are saved, each with your rulings and the picks that count under it, and the build starts. Otherwise the planner fixes what held up and wasn't dropped and adds the choices it had left out, and only the plan checker looks once more. It has the whole plan, but it only checks what changed since the first check and what that affects in the rest of the plan.

A plan is never checked a third time, unless its design changes. What's still open after the second check, you're asked together:

- Choices that came up since the first check.
- An answer of yours that the first check showed can't work or leaves a criterion unmet, with what's wrong with it.
- What the plan checker still finds wrong. Take what Claude would do, leave it as it is, or say what you want in your own words.

Once the planner has worked your answers in, the tasks are saved and the build starts without another check. A new question that comes up then is asked first. With nothing open after the second check, the build starts right away.

New text for the item means a new plan, with two checks of its own.

When the design changes after the plan had its first check, only the plan checker looks at the changed plan, once, also when it had been checked twice. It goes through the whole plan then, because the first check compared the plan with the old design. A first design that only comes after that check counts as a change too. What it still finds, you're asked about. A plan nobody had checked yet gets its normal checks.

## The branch

The item is built on `cadence/12`, made off the epic's branch right before the build. A repository inside the project gets the same branch, when the project ignores its folder, as it might a separate `tests/` clone. There the branch comes off the branch with the epic's branch name. Without one it comes off the branch that repository stands on, unless that's main or master or it's on none: then a branch with the epic's branch name is made first.

For a bug that goes in a patch, the patch branch takes the epic's branch's place in all of this. `cadence/12` comes off the patch branch, which comes off main in the project and in each repository inside it, and it's merged back there and not into its epic's branch.

Building needs a Git repository with a commit. When `cadence/12` is there already and the item was never started, nothing starts and you're told to rename or delete it.

## The build

One agent at a time builds the tasks in order, one commit for each in every repository it touches, such as `feat(12): export to CSV`. A task is closed once its commit is made. A new file that wasn't committed stops that report until it's committed, deleted or left out as not the item's, and you see the ones left out at the end.

Then it runs the project's whole test suite: `workflow.test_command` from your settings, or else the project's own test script. With tests turned off in setup, it writes none, and an existing suite still runs.

When the agent reports a task, has tasks left and is at 25% of its context window or more, it stops and a fresh one builds the tasks that are left. You aren't asked anything. You see again how many tasks are done, such as "Building item 12: 3 of 9 tasks are done." The fixes and the test suite stay with the agent that's on them, however full it is.

When it can't go on, you're asked about that one thing: what Claude would do and the downside. Take that or say what to do instead. You can also leave the task or the fix it's stuck on. At a clash, or with uncommitted changes that aren't its own, you can stop there instead, and everything stays as it is.

The design is the exception. When the builder finds that the design itself can't work, you aren't asked that way. The item goes back to the planner, and you see the changed design with what was wrong. After your yes the planner changes the plan, and the build goes on with the tasks that are left, such as "Building item 12: 2 of 5 tasks are done."

## Who's at work

In a terminal, each of Cadence's agents at work has a row right above the prompt: its name, what the builder is doing, and a bar and a percent for how full its context window is. This is one during the build:

```text
Builder     task 3 of 9  ████░░░░░░  32%
```

And these are three during the review:

```text
Reviewer                 ██░░░░░░░░  14%
Code rules               █░░░░░░░░░   9%
Verifier                 ███░░░░░░░  27%
```

The bar and the percent are green below 50%, yellow from 50% and red from 75%. They come with an agent's first answer.

The builder's row is right within a second after each of its reports. When the builder isn't on a task, it says `fixing`, `settling a clash`, `committing what was left` or `test suite` in its place. After its last report it has only its name, the bar and the percent until it's gone.

The names are Planner, Plan checker, Builder, Reviewer, Code rules, Judge and Verifier. Reviewer looks for bugs, Code rules holds the code against the page on how to write code, and Judge tries to prove the findings wrong.

A row goes within a second once its agent is done. To fold the rows away, click the `[-]` at the right end or press ctrl+x ctrl+a.

When your phone is connected to a session in the terminal, the rows show there too. A session in VS Code or `claude -p` doesn't have them.

The line under the prompt is only there for a release whose panel can't be drawn. Your own status line stays as it is.

## Stopping and going on

Every step is saved, so a run can stop anywhere.

- `/cadence:cad-next 12` goes on with item 12. A plain `/cadence:cad-next` carries on with the one item that's started, and with two or more it shows the list with those marked `▶`.
- It says no while a Cadence agent is working in this session, while another session in the project's folder is busy and an item is started, and when there are uncommitted changes, which it lists. On the item's own branch, what's uncommitted is the builder's, and it carries on.
- When you come back, the epic's branch, or the patch branch for a bug in a patch, is merged into the item's branch first. A cut-off build's uncommitted work is committed before that. If the two clash, the builder settles it, keeping both sides' changes.
- An agent gets all its instructions before it starts. When Cadence can't give it those, because the database is locked for example, the agent doesn't start and you see why. Agents that were started along with it finish first, and then the run stops. `/cadence:cad-next 12` goes on from there.
- Cadence's agents work on [a copy of your database](../reference/permissions.md#outside-the-project), and none starts without one. When the copy can't be made, or an agent can't be pointed at it, you see why, and `/cadence:cad-next 12` tries again.
- An agent of Cadence's that's done can be woken up with a message. After a restart of Claude Code it isn't, because Cadence doesn't know its copy anymore. You see that in the chat, and `/cadence:cad-next 12` carries on.
- Agents of two items can't be at work at the same time. While one is, a message doesn't wake up an agent of another item, and you send it again once the first one is done. It's the same the other way around: while you have an agent of another item awake, a run's next agent doesn't start, and `/cadence:cad-next 12` goes on once that one is done.

In a terminal the agents run in the background, so each step ends Claude's turn and the next starts when they're back. In a `claude -p` run it waits for them, and the questions are printed.

## Clearing the session

A long run fills the session, and everything it needs is saved. So Cadence clears the session by itself at these places:

- after your stories are saved and you picked one to start
- after the tasks are saved
- after the build, before its review
- after a merge or a spike's answer

It clears from 20% of the model's whole context window. Below that the run goes straight on.

You see "The session was 34% full, so Cadence cleared it.", then the lines of the step again, and then `/cadence:cad-next 12` going on. After a merge or a spike's answer you see the report again and nothing starts.

It doesn't clear when you typed something in the chat during the step, in the terminal or on your phone, when you pressed Escape, or when Claude's last answer never came. Then you read why and which command carries on. Answers in the panel or the question box don't count as typing, and neither does a message from a channel you connected, such as Discord.

The run also goes straight on, however full the session is, while a Cadence agent works, with one of Cadence's panels or the backlog's window open, with a release on its way, and in a `claude -p` run.

## The reminder to clear

From 33% a message says how full the session is and suggests a `/clear`: "The session is 35% full. Consider /clear to start fresh." The next one comes each time the session is at least 10 points fuller than at the last one. It stays up for 15 seconds and never becomes part of the conversation.

It comes at the end of Claude's answer, in every session that has Cadence, also in a folder without a Cadence project. After you pressed Escape, or when Claude's answer never came, it waits for the next answer.

After a clear the reminders start over at 33%. They also do when the session gets back under 33% any other way, such as when Claude Code compacts it.

While a Cadence agent works, the reminder waits. It comes at the end of Claude's first answer with none working anymore. When Cadence is about to clear the session itself, it doesn't come.

With Headroom installed too, Cadence keeps Headroom's messages and its auto-clear from doing anything. The exception is a Headroom that your organization requires. Cadence can't switch that one off, so there you get both reminders, and its auto-clear still works when it's on.

## Next

[Review, check and merge](review.md).
