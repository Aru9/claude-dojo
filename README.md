# 🥋 Claude Dojo — Learn Claude Code in 30 Lessons

> **New here? Start with [GETTING-STARTED.md](GETTING-STARTED.md)** — 5 minutes and you're in your first lesson.

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) · Open source · Fan homage, unofficial
A self-paced, hands-on plan to learn [Claude Code](https://code.claude.com/docs) — Anthropic's agentic coding CLI — with daily commits to track progress and build a public learning streak.

> **Why this repo?** Committing every day keeps me accountable, builds a green GitHub graph, and creates a searchable record of what I learned.

## 📅 The Plan

| Phase | Days | Focus |
|-------|------|-------|
| 0️⃣ Baseline | 0 | Scored self-assessment (repeated Day 30) |
| 1️⃣ Foundations | 1–7 | CLI + CLAUDE.md project memory |
| 2️⃣ Reasoning | 8–12 | Plan Mode, thinking/effort levels, cost control |
| 3️⃣ Extending | 13–19 | Skills, slash commands, hooks, plugins |
| 4️⃣ Orchestration | 20–25 | MCP servers, subagents, agent teams |
| 5️⃣ Shipping | 26–30 | Git, PRs, CI, capstone, re-assessment |

## 🤖 This repo teaches itself

Open Claude Code **inside this repo** and use the built-in skills:

- `/daily` — runs today's lesson interactively and won't mark it done without the day's **proof artifact**
- `/quiz` — 5-question quiz with honest grading + spaced repetition (`logs/quiz-history.md`)
- `/review` — weekly retrospective + adversarial critique of your CLAUDE.md

A GitHub Action (`daily-check.yml`) fails the build if you tick progress boxes without writing the matching log.

## 🎮 Engagement layer

This isn't a reading list — the repo plays back:
- **Socratic + predict-then-verify teaching**: the repo's own `CLAUDE.md` makes Claude ask before telling and demand your prediction before every command runs (and that file doubles as your Day 3–4 worked example).
- **XP & advancement stages** in [STATS.md](STATS.md) — Unsouled ⬜ → Copper → Iron → Jade → Truegold → Underlord 🔥, with post-course paths to Sage and Monarch. (Stage names are a fan homage to Will Wight's *Cradle* series — unofficial, names only, see STATS.md.)
- **Boss battles**: `/boss` at each phase end — one timed, integrated practical. Claude referees and verifies; no multiple choice.
- **Side quests**: [SIDE-QUESTS.md](SIDE-QUESTS.md), +15 XP each, including *reverse quiz* mode where Claude plays a junior dev making planted mistakes you must catch.

## ⚡ ADHD-friendly by design

See [ADHD-MODE.md](ADHD-MODE.md). Highlights: **binge mode** (30 days = 30 lessons; hyperfocus through them in 2 days if you want — spaced recall re-anchors to completion dates so retention still happens on schedule), the **2-minute door** (lowest possible start cost, quitting after 2 min counts as a win), **interest-driven order** within phases, **body-double mode**, optional pomodoro, and no-shame re-entry. Streaks reset; XP never does.

## 🗺 Mind maps (interactive)

- [mindmaps/concepts.md](mindmaps/concepts.md) — a Mermaid mind map GitHub renders right in the repo. `/review` regrows it from YOUR logs, replacing 🌱 seeds as you learn — it becomes a portrait of your understanding.
- [mindmaps/palace.html](mindmaps/palace.html) — the mind palace as an interactive floorplan walk: click room to room, **guess before revealing** (recall-first), quiz-walk 🎲 mode for random-room drills. Open locally in any browser; keyboard-friendly; saves nothing on purpose.

## 🧠 Optional memory layer

Built for *remembering*, not just completing: [MEMORY.md](MEMORY.md) maps mind palace, active recall, and spaced recall onto the **stable** concepts only (mental models that survive version churn) and explicitly tells you what NOT to memorize (flags, keywords, syntax). `flashcards/stable-concepts.md` is Anki-importable. `/quiz` runs dated spaced repetition (1/3/7/14/30-day intervals) automatically. All of it optional — the plan works without it.

Full day-by-day breakdown: [ROADMAP.md](ROADMAP.md)
Progress checklist: [PROGRESS.md](PROGRESS.md)

## 🔁 Daily Routine (15–60 min)

1. `cd` into this repo, run `claude`, then type `/daily`
2. Do the hands-on exercise in Claude Code
3. Copy `logs/TEMPLATE.md` → `logs/day-XX.md` and fill it in
4. Tick the box in [PROGRESS.md](PROGRESS.md)
5. Commit & push:
   ```bash
   git add . && git commit -m "Day XX: <topic>" && git push
   ```

## 🛠 Setup

```bash
# Install Claude Code (see https://code.claude.com/docs for current instructions)
npm install -g @anthropic-ai/claude-code

# Start it in any project folder
claude
```

## 📚 Resources

Full list with star counts and a volatile-feature warning: [DOCS.md](DOCS.md)

<details><summary>Quick picks</summary>

- **Official docs** — https://code.claude.com/docs (start with Best Practices)
- **luongnv89/claude-howto** — visual guide with 10 modules, self-assessment quizzes, and a learning roadmap
- **delbaoliveira/learn-claude-code** — interactive course taught *inside* Claude Code (you build a text-adventure game)
- **FlorianBruniaux/claude-code-ultimate-guide** — beginner → power user, diagrams, 271-question quiz
- **wesammustafa/Claude-Code-Everything-You-Need-to-Know** — setup, hooks, MCP, multi-agent workflows
- **Anthropic engineering blog** — "Claude Code: Best practices for agentic coding"

## 🗂 Repo Structure

```
├── README.md            ← you are here
├── GETTING-STARTED.md   ← 5-minute quick start
├── ROADMAP.md           ← lesson-by-lesson plan
├── PROGRESS.md          ← checkbox tracker
├── STATS.md             ← XP, advancement stages, badges
├── SIDE-QUESTS.md       ← optional +15 XP challenges
├── ADHD-MODE.md         ← pacing modes (binge, 2-minute door, body double)
├── MEMORY.md            ← optional retention techniques
├── DOCS.md              ← canonical sources & starred repos
├── CLAUDE.md            ← instructor persona (doubles as the Day 3–4 example)
├── .claude/skills/      ← the built-in skills: /daily /quiz /boss /review
├── .github/workflows/   ← CI: log-before-tick enforcement
├── flashcards/          ← Anki-importable stable concepts
├── mindmaps/            ← Mermaid concept map + palace.html walk
├── logs/                ← one markdown log per day
│   └── TEMPLATE.md
└── projects/            ← mini-projects built along the way
```

---
*Started: ____ · Target finish: ____*

## 🙏 Acknowledgments

The advancement stages in this repo are a loving nod to **Will Wight** and his *Cradle* series (Hidden Gnome Publishing) — twelve books about a kid with no talent who out-works everyone anyway, which is roughly the energy a 30-day learning streak requires. This project is an unofficial fan homage: not affiliated with or endorsed by the author, names only, no text from the books. If the stage names mean nothing to you, fix that — start with *Unsouled*: https://www.willwight.com

Thanks also to the open-source Claude Code community whose free guides shaped this roadmap (see [DOCS.md](DOCS.md)).
