# Claude Dojo

A 30-lesson course on [Claude Code](https://code.claude.com/docs), Anthropic's agentic coding CLI — taught by Claude itself, from inside this repo. Clone it, open Claude Code in the folder, and the repo becomes your instructor: it runs lessons one step at a time, quizzes you on what you actually did, and won't mark a day complete until you've built something real.

The course covers the full arc in five phases: CLI basics and project memory, plan mode and cost control, skills and hooks and plugins, MCP servers and subagents, and finally git, CI, and a capstone. Every lesson is hands-on. There's nothing to watch and nothing to read passively — you learn the tool by using the tool, with the tool checking your work.

## Quick start

```bash
# Install Claude Code (see https://code.claude.com/docs for current options)
npm install -g @anthropic-ai/claude-code

git clone https://github.com/Aru9/claude-dojo.git
cd claude-dojo
claude
```

Then type `/daily`. Claude runs Day 0 — a baseline self-assessment you'll repeat on Day 30 to measure the difference. That's the whole setup.

## How a day works

Every lesson ends the same way, and the order matters because CI checks it.

Each day in [ROADMAP.md](ROADMAP.md) defines a **proof artifact** — a committed file, a working config, a log entry with real numbers in it. Something that exists and can be checked. `/daily` won't mark a day complete without it; that's the line between doing the course and reading about it.

Once the proof exists, write the day's log: copy `logs/TEMPLATE.md` to `logs/day-XX.md` and fill it in. The "in my own words" section is the point of the exercise — paraphrasing in your own words is what makes it stick, which is why CI rejects placeholder text. Then tick the day's box in [PROGRESS.md](PROGRESS.md) — log first, tick second; a GitHub Action fails the build if ticked boxes outnumber logs. Finally, commit and push:

```bash
git add . && git commit -m "Day XX: <topic>" && git push
```

## The four skills

The repo ships with four skills Claude picks up automatically when you open it here:

- `/daily` runs today's lesson interactively — one question at a time, your prediction before every command, no completion without the proof. It also honors pacing requests on the spot; see [guides/pacing.md](guides/pacing.md).
- `/quiz` asks five questions and grades them honestly. It reads `logs/quiz-history.md` and re-tests old topics when they come due, so spaced repetition happens without you tracking anything.
- `/boss` is a timed practical at the end of each phase. You build, Claude verifies. No multiple choice.
- `/review` is a weekly retrospective in your own words, plus an adversarial critique of your CLAUDE.md.

## The game, briefly

Verified proofs earn XP, and XP advances you through stages — from Unsouled at zero through Foundation, Copper, Iron, Jade, and Truegold to Underlord on Day 30. The full rules, stage table, and badges live in [STATS.md](STATS.md). The stage names are a fan homage to Will Wight's *Cradle* series (more in the acknowledgments). If the game layer does nothing for you, ignore it — the course doesn't depend on it.

## The plan

| Phase | Days | Focus |
|-------|------|-------|
| 0 | 0 | Baseline self-assessment (repeated on Day 30) |
| 1 | 1–7 | CLI foundations and CLAUDE.md project memory |
| 2 | 8–12 | Plan Mode, thinking and effort levels, cost control |
| 3 | 13–19 | Skills, slash commands, hooks, plugins |
| 4 | 20–25 | MCP servers, subagents, agent teams |
| 5 | 26–30 | Git, PRs, CI, capstone, re-assessment |

The day-by-day breakdown, with each day's proof, is in [ROADMAP.md](ROADMAP.md).

## Going further

Nothing here is required — `/daily` drives, and the course works if you never open another file.

- [guides/pacing.md](guides/pacing.md) — binge mode, the 2-minute door, body-double mode, pomodoro, and no-shame re-entry.
- [guides/remembering.md](guides/remembering.md) — retention techniques mapped onto the concepts worth keeping: mind palace, active recall, spaced recall.
- [guides/side-quests.md](guides/side-quests.md) — ten optional challenges, +15 XP each.
- [guides/resources.md](guides/resources.md) — official docs, community courses, and a warning about which features go stale.

There are also two mind maps: [mindmaps/concepts.md](mindmaps/concepts.md) is a Mermaid map that `/review` regrows from your logs, and [mindmaps/palace.html](mindmaps/palace.html) is an interactive mind-palace floorplan you can open in any browser. `flashcards/stable-concepts.md` is importable into Anki.

## Repo structure

```
├── README.md            the course hub — start here
├── ROADMAP.md           the 30 lessons, day by day
├── PROGRESS.md          checkbox tracker
├── STATS.md             XP, stages, badges
├── CLAUDE.md            the instructor persona (also the Day 3–4 worked example)
├── guides/              optional reading: pacing, remembering, side quests, resources
├── .claude/skills/      /daily, /quiz, /boss, /review
├── .github/workflows/   CI: log-before-tick enforcement
├── docs/                design specs and archived material
├── flashcards/          Anki-importable stable concepts
├── mindmaps/            Mermaid concept map and the palace walk
├── logs/                one markdown log per day (copy TEMPLATE.md)
└── projects/            what you build along the way
```

## Acknowledgments

The advancement stages are a nod to Will Wight's *Cradle* series (Hidden Gnome Publishing) — twelve books about a kid with no talent who out-works everyone anyway, which is roughly the energy a 30-lesson course requires. This is an unofficial fan homage: names only, no text from the books, not affiliated with or endorsed by the author. If the names mean nothing to you, start with *Unsouled*: https://www.willwight.com

Thanks to the open-source Claude Code community whose free guides shaped this roadmap — credits in [guides/resources.md](guides/resources.md).

MIT licensed.
