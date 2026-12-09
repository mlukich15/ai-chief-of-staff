# AI Chief of Staff: the framework

> A way to organize your notes, your plans, and your days so an AI can work inside them the way a great chief of staff would. This repo is the framework. It runs on [Obsidian](https://obsidian.md/) and a tool like [Claude Code](https://claude.com/claude-code).

Big-company CEOs usually have a chief of staff. The rest of us don't, even though our calendars look a lot like theirs. For most of a year, my days were back-to-back meetings, and my own work waited until evening. So I built a system for myself. It has run my planning and my notes every day since.

This repo explains how that system is put together: the frameworks it stands on, how they connect, and the folders that hold it. It's the map. The working system (the skills, the rules, the templates, and the setup around how you think) is something I build with people one at a time. More on that at the end.

---

## Why most systems fall apart

Most personal systems fail in one of three ways:

1. **You capture everything and never go back to it.** The system becomes a junk drawer.
2. **You file things perfectly and can't find them again.**
3. **The system was built around someone else's way of working,** so you spend more time maintaining it than using it.

This one is set up to avoid all three. Capture is kept separate from organizing, so what you capture gets processed. Finding something is a first-class job: you ask, and the AI pulls it up. And the whole thing is built around how you think, which is why there's no `setup.sh` here. Building your version is part of the work.

---

## The five frameworks

The system is five frameworks that share one set of folders. Each does one job, and each feeds the others.

### 1. PARA: file by what you'll do with it

Notes are filed by actionability, not by topic. The idea is Tiago Forte's.

| Folder | The test |
|---|---|
| **Projects** | Does it have an outcome and a deadline? |
| **Areas** | Is it an ongoing responsibility with no end date? |
| **Resources** | Is it reference material or an interest, not tied to active work? |
| **Archive** | Is it finished or dropped? |

When in doubt: a deadline makes it a Project, an ongoing responsibility makes it an Area, and everything else is a Resource.

### 2. CODER: how information moves

Five steps take something from the moment it reaches you to the moment you use it.

- **Capture.** Get it into the Inbox with as little friction as you can. Capturing and organizing are different kinds of thinking, so they're kept apart.
- **Organize.** File it by actionability. If it doesn't fit anywhere, it may not be worth keeping.
- **Distill.** Put the idea in your own words. Why did it land? What does it connect to?
- **Express.** Use it. Connected notes let you make things no single note held.
- **Retrieve.** Find it again: a known item ("where's my note on X?"), browsing from a starting point, or exploring what connects to a topic that you hadn't considered.

When you can't find something, the break is usually earlier in the chain. Either it was never captured, or it was captured and never distilled.

### 3. Planning: from the long view down to today

A long-term picture of the life you want sits at the top. Under it are five tiers: the year, the quarter, the month, the week, and the day. Each tier takes its direction from the one above and hands the next one down something concrete to do.

Reviews are the feedback loop. At the end of each period you look back, then plan the next one. Reviews run from the bottom up, and plans run from the top down. One question gets asked at every review:

> Was this bad luck or bad process?

Bad luck means you leave a working system alone. Bad process means you change the system.

I wrote about the tiers and the questions I use to stress-test a plan in [Achieve Your Goals in 2025](https://www.stoicsystemsthinker.com/p/202412-achieve-your-goals-in-2025). The system here has come a long way since that essay, but the shape is the same.

### 4. Tasks: one list

Every task you're tracking lives in one place, tied to the project or the area it serves, and the plans draw from it. That's all I'll say here. I got the task rules wrong the first time, and they took the longest to get right.

### 5. People: a place for who you work with

Each person you work with gets a note. Over time it holds what you've talked about, what you owe them, and what they owe you. It's a personal CRM, not a directory.

### How they connect

Something reaches you and lands in the Inbox (CODER). It gets filed against a project or an area (PARA). If it's something to do, it becomes a task. Tasks and projects feed the week's plan, and the week's plan feeds tomorrow's. A meeting updates the notes for the people in it. And each review looks at what happened and adjusts the tier above.

The AI's job is to keep all of that moving, so you don't have to hold it in your head.

---

## The skills

In the working system, the AI runs a set of skills on top of these frameworks. Their source isn't in this repo. Here is what they do, in the order of a day:

- A brief before each meeting
- Meeting notes and follow-ups from your transcripts
- What you owe and what you're owed
- A morning plan and an evening shutdown
- A weekly review that plans the week ahead
- A weekly update, drafted for you
- Monthly, quarterly, and yearly reviews
- Inbox processing, so what you capture gets filed
- Summaries of what you don't have time to read or watch
- Ask your notes: find anything you've captured by asking for it
- Connections across your notes that you hadn't spotted
- Turning what you read into notes in your own words (optional)

---

## You stay in charge

An AI that works inside your notes needs to know where your judgment stays in charge and where it can act on its own. That line is different for everyone. Some people want the AI to draft everything. I write my own notes on what I read, and the AI never writes one for me.

So the working system keeps a file that records how you think: what you believe, how you make decisions, what the AI should never do, and what it may do without asking. Every skill reads it. This repo doesn't set those answers for you, because they're yours.

---

## The folders

```
vault/
├── CLAUDE.md          ← a short set of ground rules for the AI
├── 00 - Inbox/        ← where everything lands first
├── 01 - Projects/     ← an outcome and a deadline
├── 02 - Areas/        ← ongoing responsibilities
├── 03 - Resources/    ← reference material and interests
├── 04 - Archive/      ← finished or dropped
├── 05 - People/       ← a note per person you work with
├── 06 - Planning/     ← the year, the quarter, the month, the week, and the day
├── 07 - Tasks/        ← the one task list
└── 08 - Sources/      ← notes on books, videos, and articles
```

Each folder has a short README that says what belongs in it. The numbers keep them in order. Everything is plain Markdown on your own computer: you own the files, and you can open them in any text editor.

## What's here, and what isn't

**Here:** this README, the folder skeleton, a short `CLAUDE.md` with general ground rules, and the license.

**Not here:** the skills, the filing rules, the note formats and templates, the planning rules for each tier, the task system, the Obsidian setup, and the files the AI personalizes from. Those are the working system.

If you're comfortable in a tool like Claude Code, you can build your own version from this map, and I hope you do. If you'd rather have it built around how you work, [reach out](#license).

---

## Influences

The thinkers who shaped the design:

- **Tiago Forte:** PARA and *Building a Second Brain*.
- **Niklas Luhmann:** the original Zettelkasten.
- **Sönke Ahrens:** *How to Take Smart Notes*, which translated Luhmann for a modern audience.
- **Cal Newport:** deep work and time blocking.
- **David Allen:** *Getting Things Done* and the discipline of capturing and clarifying.
- **Marcus Aurelius, Epictetus, and Seneca:** the focus on inputs over outcomes.
- **Donella Meadows:** *Thinking in Systems* and its leverage points.
- **Derek and Laura Cabrera:** DSRP, the four operations under systems thinking.
- **Daniel Kahneman:** System 1 and System 2.

Builds that shaped this one:

- [Andrej Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): a hand-written knowledge base structured so an AI can read it directly. Letting the ground-rules file do the work traces back to it.
- [alipilehvar/second-brain](https://github.com/alipilehvar/second-brain): another vault built as a system. It has a different shape and the same instinct.

---

## License

MIT. Take what's useful, and leave the rest.

If you build something on top of this, a link back is appreciated but not required. If you'd rather have someone build a version with you, reach out: **mike@lukich.io**. I set these systems up with people one at a time, around how they actually live and work.

---

## A note from the author

This is one person's system. It works for me because every part of it has earned its place through use, and regular reviews keep reshaping it.

If you copy this structure as it is and it doesn't fit your life, that's expected. I'm not publishing it to give you my system. I'm publishing it so you can build yours.

---

*Built with [Obsidian](https://obsidian.md/) and [Claude Code](https://claude.com/claude-code).*
