# Review, check and merge

What was built is reviewed and checked before it reaches the epic's branch, or the patch branch for a bug that goes in a [patch](release.md#patch-releases). This is the same `/cadence:cad-next` run, after [the build](build.md).

## The first look

Claude's reviewer looks for bugs in everything on the item's branch, and so do the outside models you turned on. A second reviewer reads the same code against one page on how to write code, `cadence-core/references/how-to-write-the-code.md`, and raises only what will cost whoever changes it next. Another agent checks each acceptance criterion by running it or looking at it, and a criterion it can neither run nor look at isn't met. Then one more reviewer tries to prove each finding wrong.

After a build, Cadence also compares the item's code with the rest of the project and gives that second reviewer the places that look alike. The other place can be in code the item never touched, and a few lines inside a longer function are enough. The reviewer decides which ones are real copies: there has to be a change you'd have to make in both. This happens once for each build, and not again after the fixes.

It works for JavaScript, TypeScript, Python, Java, Kotlin, Scala, C#, Go, Rust, C, C++, PHP, Ruby, Swift and Clojure. JavaScript is compared with TypeScript and C with C++, and every other language only with itself. Tests are left out. In Rust that includes the ones in the same file as the code, and in other languages only whole test files.

The reviewer that tries to prove findings wrong also says how rare each case is. A finding that holds up but would hardly ever happen in normal use is dropped, unless somebody would lose work, it's about security, or it goes against the page on how to write code. A criterion that isn't met is never dropped.

What holds up and isn't dropped, every criterion that isn't met and every failing test then go to the builder once, together, without asking you. It fixes them and runs the suite again.

## The second look

The check goes through all the criteria again. Claude's reviewer looks too when there are new commits or a bug was to be fixed, at what was fixed and at anything the fixes broke. The code isn't read against the page again, and nobody checks whether those findings were fixed. The outside models don't look again, because every look costs money there. A rare finding from this look is dropped too, with the same exceptions, and a criterion that isn't met is never dropped.

## What's left

What's still wrong is yours, one thing at a time, with what Claude would do and the downside. Take that, leave it as it is, or say in your own words what to do instead. A criterion that isn't met can't be left. You fix it or change it: the old one is shown above, you type the whole new one, and it's saved as typed and checked again. You aren't asked about a finding that was dropped.

After an answer that changes something, the work is looked at again, and new things are asked again. What you left stays left. The questions are saved with the item, so `/cadence:cad-next 12` comes back to them.

## The merge

When nothing is left, `cadence/12` is merged into the epic's branch as a merge commit, `Merge item 12: <title>`, in the repositories inside the project first. The item is closed, the merged branches are deleted and you're on the epic's branch. A bug that goes in a patch is merged into the patch branch in place of its epic's, and that's where you are afterwards. The last lines say where it went, what the check saw for each criterion, what you left as it is, what was dropped and any new files that weren't committed. There's a line for each dropped finding, from the plan and from the code: "Dropped, because it would hardly ever happen: ...". None of them goes on the backlog.

When Git or a hook refuses the merge in one repository, it's undone in the others too and you see what Git said. The next `/cadence:cad-next 12` only merges.

## Next

Finished items collect on the epic's branch, and the finished bugs of a patch on the patch branch. [Release](release.md) covers releasing them, which publishes the release by itself, through a request on GitHub only for now. [Finish and publish](../working/publish.md) covers everything else.
