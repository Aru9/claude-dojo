# Claude Dojo — Rename & Documentation Design

**Date:** 2026-06-12
**Status:** ✅ Implemented 2026-06-12 — user confirmed "implement as written" (no further changes). Folder renamed to `claude-dojo`, branch renamed `master` → `main` (fixes the daily-check.yml trigger mismatch), titles updated, GETTING-STARTED.md created, README tree fixed.

## Background

This repo was extracted from a zip (double-nested; cleaned up 2026-06-12). It is a self-paced "learn Claude Code in 30 lessons" learning repo with built-in skills (`/daily`, `/quiz`, `/boss`, `/review`), an XP/advancement system (STATS.md), and a CI check (`.github/workflows/daily-check.yml`).

## Decisions made (via AskUserQuestion)

1. **New name: `claude-dojo`.** User renames the folder on disk themselves (this session ran inside the old folder `claude-code-30-days`).
2. **Docs gap = "all of the above":** quick-start guide + clearer structure/entry point + plain-language explanation of the built-in skills.
3. **Approach A chosen:** one new `GETTING-STARTED.md` + targeted edits. No files move on disk, because the built-in skills and the GitHub Action hardcode paths (`PROGRESS.md`, `STATS.md`, `logs/`).
4. **git init: approved.** Initialize the repo with an initial commit; user connects to GitHub later under the new name.

## Approved design (pending the user's unspecified changes)

### 1. Rename (docs only)
- `README.md` title → `# 🥋 Claude Dojo — Learn Claude Code in 30 Lessons`
- `ROADMAP.md` title → `# 🗺 Claude Dojo — 30-Lesson Roadmap (v2)`
- "30 days = 30 lessons" concept references stay wherever they describe the plan itself.

### 2. New `GETTING-STARTED.md` — four short sections
- **5-minute quick start** — install Claude Code (`npm install -g @anthropic-ai/claude-code`), open the folder, run `claude`, type `/daily`.
- **The skills, in plain language** — table: `/daily` (today's lesson, requires proof artifact), `/quiz` (5 questions + spaced repetition via `logs/quiz-history.md`), `/review` (weekly retro + CLAUDE.md critique), `/boss` (timed phase-end practical).
- **What "done" means each day** — proof artifact → log file from `logs/TEMPLATE.md` → tick `PROGRESS.md` → commit.
- **Reading map** — nothing else needed to start; `ROADMAP.md` for the full plan, `ADHD-MODE.md` if relevant, `MEMORY.md`/flashcards optional.

### 3. README tweaks
- "New here? Start with GETTING-STARTED.md" line at the top.
- Fix the repo-structure tree (currently omits `flashcards/`, `mindmaps/`, `STATS.md`, etc.).

## Resume checklist
1. Ask the user what changes they wanted to the design ("Mostly, with changes" was their answer; changes never given).
2. Revise design, get approval.
3. Implement per superpowers flow (writing-plans → implementation).
4. Repo was `git init`-ed with an initial commit at pause time — verify `git status` is clean before changes.
