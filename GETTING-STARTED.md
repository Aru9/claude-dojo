# 🥋 Getting Started with Claude Dojo

Everything you need to begin. Total reading time: ~3 minutes.

## ⏱ 5-minute quick start

```bash
# 1. Install Claude Code (see https://code.claude.com/docs for current instructions)
npm install -g @anthropic-ai/claude-code

# 2. Open this folder and start Claude Code
cd claude-dojo
claude
```

Then type:

```
/daily
```

That's it. Claude becomes your instructor and runs today's lesson interactively — one step at a time, starting with Day 0 (a baseline self-assessment you'll repeat on Day 30 to measure how far you've come).

## 🛠 The built-in skills, in plain language

This repo teaches itself through four skills Claude picks up automatically when you open it here:

| Command | What it does |
|---------|--------------|
| `/daily` | Runs today's lesson interactively. Won't mark a day complete without that day's **proof artifact** — a real, committed thing you made. |
| `/quiz` | 5-question quiz with honest grading. Tracks spaced repetition in `logs/quiz-history.md` and automatically re-tests old topics at 1/3/7/14/30-day intervals. |
| `/review` | Weekly retrospective: what you learned (in your own words), weak spots, plus an adversarial critique of your CLAUDE.md. |
| `/boss` | Timed, hands-on boss battle at the end of each phase. No multiple choice — you build, Claude verifies. |

## ✅ What "done" means each day

Every lesson ends the same way, and the order matters (CI checks it):

1. **Make the proof artifact** — each day in [ROADMAP.md](ROADMAP.md) defines one (a committed file, a log entry, a working config).
2. **Write the log** — copy `logs/TEMPLATE.md` → `logs/day-XX.md` and fill it in. The "in my own words" section is the whole point.
3. **Tick the box** in [PROGRESS.md](PROGRESS.md) — only after the log exists.
4. **Commit & push:** `git add . && git commit -m "Day XX: <topic>" && git push`

No proof → day not complete. `/daily` is friendly but firm about this, and a GitHub Action fails the build if ticked boxes outnumber logs.

## 🗺 Reading map (what to read, and when)

You don't need to read anything else to start — `/daily` drives. When you want more:

- [ROADMAP.md](ROADMAP.md) — the full 30-lesson, 5-phase plan
- [ADHD-MODE.md](ADHD-MODE.md) — if you want binge mode, the 2-minute door, body-double mode, or pomodoro
- [MEMORY.md](MEMORY.md) + [flashcards/](flashcards/stable-concepts.md) — optional retention layer (mind palace, spaced recall); the course works fine without it
- [STATS.md](STATS.md) / [SIDE-QUESTS.md](SIDE-QUESTS.md) — the XP system and optional challenges, if the game layer motivates you
