# What Cadence leaves out

Cadence started with GSD. I forked it, then I put the fork down, because the part I wanted was a good loop buried under seventy-one skills and over a million words, and trimming wasn't going to get me there. So in July 2026 I opened an empty repo and wrote my own simplified version. I took the idea, and I'm not too proud to say so.

Then it stopped being that too. The first Cadence still cut a project into phases and took each one through discuss, plan, execute and verify, which is how GSD works. It wasn't how I worked, or how I ran teams. So I looked around and went with a hybrid of Agile, with BMAD as the inspiration. Now there's a backlog, stories cut from it, sprints that build them, a review where you say yes or no, a retrospective, and a release when you decide it's time. The phases are gone, and the prompts have been written again from nothing. Sixteen commands and five agent roles, and I can tell you why each one is there.

Every feature you ship is a thing that can fail, every path through the code is a path a mistake can walk down, and the surface you never build is the only surface that never betrays you. A tool that cannot say no to a feature cannot say yes to being correct.

Cadence says no out loud and on purpose. It only runs on Claude Code, so there is no shim for other hosts and no glue pasted into the top of every workflow. I am one person, so there is no team tooling and no multi-author machinery. There is no AI-product track, no UI auditor, no research fan-out and no memory palace, because a working developer already has a memory and a graph and does not need the tool to sprout its own.

I have watched software rot the other way. Somebody has an idea, it gets set down on the shelf next to the last one, and nobody in the room ever says no. What you end up with is not a product with a vision, it is a shelf.

What is here, I tuned like it costs money, because it does. Tokens are a budget, every dispatch is a bet on whether the answer is worth what it burns. You can send a heavy model to the judgment and a cheap one to the rote work and the same allowance goes further. The gates are real gates, not suggestions. A change that touches a risk surface hits a review before it lands. A commit onto a protected branch stops and asks. I spent a full day once measuring cache reads on documentation instead of writing any, which is either discipline or a sickness, and the measurement talked me out of half the changes I had my heart set on, which is the entire reason you measure.

And it is mine, all the way down. The repo is the truth. Other people will have good ideas and I will take them one at a time, by hand, on the day I decide they have earned it. I have shipped through enough of other people's gates to know that the day the rules change, or the mood does, everyone standing on that gate with you is the one who falls through.

So the question I ask is not what else Cadence could hold. It is what it can put down and still deliver.
