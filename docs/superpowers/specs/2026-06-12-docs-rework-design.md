# Claude Dojo — Documentation Rework Design

**Date:** 2026-06-12
**Status:** Design approved verbally; spec pending user review.

## Problem

The user's verdict on the current docs: not intuitive, looks AI-generated, doesn't flow. All four diagnosed symptoms confirmed via questioning:

1. **Emoji and hype overload** — decorated headings, marketing language ("engagement layer", "the repo plays back").
2. **Too many files, no path** — 11 markdown files at the repo root with no reading order.
3. **Choppy bullet-fragment style** — bold-label bullets and tables everywhere; nothing reads like a person explaining something.
4. **Repetition across files** — proof artifacts, spaced recall, and XP re-explained in README, ROADMAP, MEMORY, ADHD-MODE, and GETTING-STARTED.

## Decisions (via AskUserQuestion)

- **Audience:** anyone who clones the repo. Second person throughout; drop the personal-journal framing ("keeps me accountable").
- **Structure:** consolidate properly — merge/move files and update every reference, rather than rewriting in place.
- **Topology:** hub & spokes. README is the single required read; four short guides live in `guides/`.

## Design

### 1. Voice and prose rules (every file)

- Second person, addressed to someone who just cloned the repo.
- Paragraphs explain; bullets/tables only for genuinely list-shaped content (XP rules, phase table, file tree).
- No decorative emoji; headings are plain text. Functional symbols stay: stage icons inside the STATS table rows, checkboxes in PROGRESS.
- No hype. Same facts, plain statement. Keep the repo's existing dry humor where genuine (e.g., STATS' "Hand-editing is cheating yourself, but hey, it's your repo").
- **One home per concept.** Proof artifacts are explained once, in README's "how a day works". Spaced recall is explained once, in `guides/remembering.md`. ROADMAP's per-day "Proof:" lines stay terse. Everything else links instead of re-explaining.

### 2. File moves and merges (use `git mv` to preserve history)

| Current | Becomes |
|---|---|
| `GETTING-STARTED.md` | deleted — content absorbed into README (quick start + how a day works) |
| `ADHD-MODE.md` | `guides/pacing.md` — same modes (binge, 2-minute door, body double, pomodoro, no-shame re-entry), framed as pacing options for everyone; ADHD origin acknowledged in one line, not the branding |
| `MEMORY.md` | `guides/remembering.md` |
| `SIDE-QUESTS.md` | `guides/side-quests.md` |
| `DOCS.md` | `guides/resources.md` |
| `ROADMAP-v1-archive.md` | `docs/archive/roadmap-v1.md` |

Root afterward: `README.md`, `ROADMAP.md`, `PROGRESS.md`, `STATS.md`, `CLAUDE.md` (+ LICENSE, .gitignore).

### 3. New README outline (the one required read)

1. What this is — two honest paragraphs (a Claude Code course taught by Claude, inside the repo).
2. Quick start — install, `claude`, `/daily`.
3. How a day works — lesson → proof → log → tick PROGRESS → commit; CI enforces log-before-tick. This is the single home for "proof artifact".
4. The four skills — `/daily`, `/quiz`, `/boss`, `/review`, in plain language.
5. The game in brief — XP and stages exist; link STATS.md for rules.
6. The plan — five-phase table; link ROADMAP.md.
7. Going further — `guides/`, mind maps, flashcards; all explicitly optional.
8. Acknowledgments — Cradle homage kept, toned down; community credits.

### 4. Rewrites in place

`ROADMAP.md`, `PROGRESS.md`, `STATS.md` rewritten under the same prose rules — curriculum content, XP values, stage thresholds, and lesson structure unchanged. `CLAUDE.md` keeps the instructor persona; only its file references change.

### 5. Reference updates

Files that point at moved docs and must be updated: `CLAUDE.md` (STATS, SIDE-QUESTS, MEMORY refs), `.claude/skills/daily/SKILL.md` (MEMORY, ADHD-MODE refs), `.claude/skills/quiz/SKILL.md` (MEMORY refs), `.claude/skills/review/SKILL.md` (no moved refs — verify), `.claude/skills/boss/SKILL.md` (no moved refs — verify), `mindmaps/concepts.md` (palace link unchanged — verify), `flashcards/stable-concepts.md` (verify). CI workflow untouched: it reads only `PROGRESS.md` and `logs/`, which don't move.

### 6. Not changing

Curriculum content and day numbering, skill behavior and XP mechanics, `mindmaps/palace.html`, flashcard content, `logs/TEMPLATE.md`, CI logic.

## Verification

1. After all moves and rewrites, grep the repo for `ADHD-MODE|MEMORY\.md|SIDE-QUESTS|DOCS\.md|GETTING-STARTED|ROADMAP-v1-archive` — zero hits outside `docs/superpowers/specs/` and `docs/archive/` means no dangling references.
2. Confirm root contains exactly the five intended markdown files plus LICENSE.
3. Read the new README top to bottom once as a stranger: every link resolves, no concept is explained twice.
