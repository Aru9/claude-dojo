# Docs Rework Implementation Plan (Hub & Spokes)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Consolidate claude-dojo's 11 root markdown files into a hub-and-spokes layout (README + 4 guides), rewritten in plain second-person prose with no decorative emoji, no hype, and one home per concept.

**Architecture:** README becomes the single required read; optional material moves to `guides/` via `git mv` (history preserved); GETTING-STARTED.md is absorbed into README and deleted; ROADMAP/PROGRESS/STATS are rewritten in place; CLAUDE.md and two skill files get reference updates only. Curriculum content, XP values, stage thresholds, and CI logic are unchanged.

**Tech Stack:** Markdown, git, grep. No code, no tests — verification is greps and link checks defined in the spec (`docs/superpowers/specs/2026-06-12-docs-rework-design.md`).

**Working directory for all commands:** `C:\Users\Aru\Documents\GitHub\claude-dojo` (use Git Bash syntax).

**Prose rules (apply to every file in this plan):** second person addressed to someone who just cloned the repo; paragraphs explain, bullets/tables only for genuinely list-shaped content; no decorative emoji in headings or prose (functional symbols stay: stage icons in STATS table rows, badge icons in badge rows, checkboxes in PROGRESS); no hype language; keep existing dry humor where genuine. The file contents below already follow these rules — **write them exactly as given**.

---

### Task 1: Move files into `guides/` and `docs/archive/`

**Files:**
- Move: `ADHD-MODE.md` → `guides/pacing.md`
- Move: `MEMORY.md` → `guides/remembering.md`
- Move: `SIDE-QUESTS.md` → `guides/side-quests.md`
- Move: `DOCS.md` → `guides/resources.md`
- Move: `ROADMAP-v1-archive.md` → `docs/archive/roadmap-v1.md`

Contents are rewritten in later tasks; this task only moves, so git records the rename and preserves history.

- [ ] **Step 1: Create target directories and move with git mv**

```bash
mkdir -p guides docs/archive
git mv ADHD-MODE.md guides/pacing.md
git mv MEMORY.md guides/remembering.md
git mv SIDE-QUESTS.md guides/side-quests.md
git mv DOCS.md guides/resources.md
git mv ROADMAP-v1-archive.md docs/archive/roadmap-v1.md
```

- [ ] **Step 2: Verify git sees renames, not delete+add**

Run: `git status --short`
Expected: five lines starting with `R ` (renamed), e.g. `R  ADHD-MODE.md -> guides/pacing.md`. No `D`/`??` pairs.

- [ ] **Step 3: Commit**

```bash
git commit -m "docs: move optional guides into guides/, archive v1 roadmap"
```

---

### Task 2: Rewrite README.md and delete GETTING-STARTED.md

**Files:**
- Modify: `README.md` (full replacement)
- Delete: `GETTING-STARTED.md` (content absorbed into README)

- [ ] **Step 1: Replace README.md with exactly this content**

````markdown
# Claude Dojo

A 30-lesson course on [Claude Code](https://code.claude.com/docs), Anthropic's agentic coding CLI — taught by Claude itself, from inside this repo. Clone it, open Claude Code in the folder, and the repo becomes your instructor: it runs lessons one step at a time, quizzes you on what you actually did, and won't mark a day complete until you've built something real.

The course covers the full arc in five phases: CLI basics and project memory, plan mode and cost control, skills and hooks and plugins, MCP servers and subagents, and finally git, CI, and a capstone. Every lesson is hands-on. There's nothing to watch and nothing to read passively — you learn the tool by using the tool, with the tool checking your work.

## Quick start

```bash
# Install Claude Code (see https://code.claude.com/docs for current options)
npm install -g @anthropic-ai/claude-code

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

Verified proofs earn XP, and XP advances you through stages — from Unsouled at zero through Copper, Iron, Jade, and Truegold to Underlord on Day 30. The full rules, stage table, and badges live in [STATS.md](STATS.md). The stage names are a fan homage to Will Wight's *Cradle* series (more in the acknowledgments). If the game layer does nothing for you, ignore it — the course doesn't depend on it.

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
````

- [ ] **Step 2: Delete GETTING-STARTED.md**

```bash
git rm GETTING-STARTED.md
```

- [ ] **Step 3: Verify every link in the new README resolves**

```bash
ls ROADMAP.md PROGRESS.md STATS.md guides/pacing.md guides/remembering.md guides/side-quests.md guides/resources.md mindmaps/concepts.md mindmaps/palace.html flashcards/stable-concepts.md logs/TEMPLATE.md
```
Expected: all 11 paths listed, no "No such file" errors.

- [ ] **Step 4: Commit**

```bash
git add README.md
git commit -m "docs: rewrite README as the single hub; absorb GETTING-STARTED"
```

---

### Task 3: Rewrite guides/pacing.md

**Files:**
- Modify: `guides/pacing.md` (full replacement)

Same modes as the old ADHD-MODE.md; reframed as pacing options for everyone, ADHD origin acknowledged in one line.

- [ ] **Step 1: Replace guides/pacing.md with exactly this content**

````markdown
# Pacing

This course bends to how you actually work, not the other way around. These modes started as ADHD accommodations and turned out to be good defaults for everyone. Nothing needs configuring — every mode is built into `/daily`; you just ask for it.

## Binge mode

"30 days" really means 30 lessons. If you want to tear through a phase in an afternoon, do it — `/daily` will run lesson after lesson in one sitting, and proofs are still required, so the quality gate stays up at speed.

The catch with binging is retention, and the repo handles that for you: spaced recall anchors to when you completed each topic, not to calendar days. Finish everything in two days and `/quiz` will still pull topics back on schedule after the binge (the schedule itself is in [remembering.md](remembering.md)). The learning sprint can be fast; the remembering schedule can't be.

Boss battles are the one rate limit: one per sitting. They're the integration test for a whole phase, and cramming two back-to-back measures nothing.

## The 2-minute door

Can't start? The entry cost of any lesson is deliberately tiny: open the terminal, type `claude`, type `/daily`. Claude drives from there, one small step at a time. If even that feels heavy, the micro-version of today's lesson is: type `/daily`, then decide. Quitting after two minutes is allowed and gets logged as a win, without commentary.

## Interest-driven order

Within the current phase, days are a menu, not a queue. Bored by Day 6's permissions lesson? Ask `/daily` for any other unstarted day in the phase and it will reorder without comment. The only locks are phase gates — Phase 3 builds on Phases 1 and 2 — and the boss battle at each gate.

## Body-double mode

Say "body double" in any session and Claude switches to quiet co-working: it states the next micro-step, waits, acknowledges in a line or less, and states the next. No essays, no tangents, no "great question!" — just steady forward motion with someone in the room.

## Pomodoro

Ask `/daily` for "pomodoro" and it will chunk the lesson into 25-minute blocks and tell you when to stand up. Boss battles already have timers built in — externalized time pressure is the fun kind.

## No-shame re-entry

Coming back after a gap gets you "welcome back" and the next step — never a recap of what you missed, never a guilt summary. The missed-day protocol in [ROADMAP.md](../ROADMAP.md) handles the mechanics. Streaks reset; XP never does. The number only goes up.

## Externalize everything

Working memory is expensive — spend none of it on the course itself. Where am I? The first unchecked box in [PROGRESS.md](../PROGRESS.md). What did I learn? Your logs, and the mind map `/review` grows from them. What's due for review? `/quiz` decides; you never track it. What's worth remembering forever? The flashcards and the palace walk in `mindmaps/palace.html`.

XP lands the moment a proof verifies, and stage-ups are immediate. [Side quests](side-quests.md) exist for the "I don't want the next lesson, I want *something*" moments — order-free, +15 XP each.
````

- [ ] **Step 2: Commit**

```bash
git add guides/pacing.md
git commit -m "docs: rewrite pacing guide in plain prose, reframed for everyone"
```

---

### Task 4: Rewrite guides/remembering.md

**Files:**
- Modify: `guides/remembering.md` (full replacement)

This is the single home for spaced recall. The stable/volatile table and the palace-walk route stay as table/list (genuinely list-shaped).

- [ ] **Step 1: Replace guides/remembering.md with exactly this content**

````markdown
# Remembering what you learn

Everything in this guide is optional. The course works without it; this is for making what you learn survive past Day 30. Use what clicks, skip what doesn't.

## What's worth memorizing, and what isn't

The rule of thumb: memorize mental models, look up syntax. Claude Code changes monthly — flags, keywords, and menu locations go stale fast, but the concepts underneath don't. `/quiz` enforces the same split: stable concepts are graded closed-book and strictly, volatile facts open-book and leniently.

| Stable — worth long-term memory | Volatile — look up, don't memorize |
|---|---|
| CLAUDE.md is read at the start of every session | Exact thinking keywords (`ultrathink` etc.) |
| Context window fills up; compact/clear to manage it | Effort level names and which models support them |
| Plan → approve → execute → verify loop | Specific flags, shortcuts, menu locations |
| Subagent = isolated task with its own context | Agent team limits and syntax |
| Hook = "when X event happens, run Y automatically" | Plugin install commands |
| MCP = standard protocol connecting Claude to external tools | Which MCP servers exist or are popular |
| Skill = reusable instructions loaded on demand | Marketplace contents |
| Small focused context beats giant dumped context | Token prices, model names |
| Git: branch → commit small → PR → review → merge | gh CLI flag details |

## The mind palace

Walk through a house you know well and place each stable concept somewhere vivid:

1. **Front door** — a note taped to it that you must read before entering → **CLAUDE.md** (read at the start of every single session, no exceptions)
2. **Hallway closet** — stuffed completely full, door barely closes → **context window** (finite; `/compact` is vacuum-packing the clothes, `/clear` is emptying the closet)
3. **Study with a whiteboard** — nobody touches tools until the whiteboard plan is approved → **Plan Mode** (think → approve → only then act)
4. **Workshop wall of labeled drawers** — each drawer opens only when you need that tool → **Skills** (loaded on demand, not all at once)
5. **Doorbell wired to the lights** — ring it and something happens automatically → **Hooks** (event → automatic action)
6. **Mailroom with standard-size letterboxes** — any outside service can plug in if it fits the slot → **MCP** (one standard protocol, many external tools)
7. **Garage with workers in separate soundproof booths** — each gets one job and can't hear the others → **Subagents** (isolated context per task)
8. **Shipping dock** — nothing leaves without a labeled box and a signed slip → **Git workflow** (small commits, PR, review, merge)

Walk this route mentally once after Phase 1, again after Phase 3, and again on Day 30. Three walks is usually enough to make it stick. The interactive version is `mindmaps/palace.html` — open it in any browser.

## Active recall

Before opening notes or docs, try to answer from memory first. At the start of a session, spend two minutes writing yesterday's three key points from a blank page, then check your log — the struggle to retrieve is the learning, and checking first ruins it. After reading a doc page, close it and explain the concept aloud as if teaching a junior dev; reopen only to fill gaps. `/daily` offers this warmup at the start of each lesson — say "skip" anytime.

## Spaced recall

Re-test a topic at roughly 1, 3, 7, 14, and 30 days after you first learn it. You don't track this by hand: `/quiz` reads `logs/quiz-history.md`, finds topics due for review, and opens with a due question before whatever you asked for. To go further, export `flashcards/stable-concepts.md` into Anki — it's formatted as Q/A pairs.

## The generation effect

The "What I learned (in my own words)" section of your daily log is the whole point of the log. Paraphrasing forces encoding; copy-pasting docs into it gives you nothing. The CI placeholder check exists partly for this reason.
````

- [ ] **Step 2: Commit**

```bash
git add guides/remembering.md
git commit -m "docs: rewrite remembering guide; single home for spaced recall"
```

---

### Task 5: Rewrite guides/side-quests.md

**Files:**
- Modify: `guides/side-quests.md` (full replacement)

Content is genuinely list-shaped; changes are the heading, an intro sentence, and emoji removal.

- [ ] **Step 1: Replace guides/side-quests.md with exactly this content**

````markdown
# Side quests

Ten optional challenges, +15 XP each. Do them whenever, or never — they exist for the moments when you don't want the next lesson but you do want something.

1. **Speedrun** — redo Day 1's "explain this codebase" on a repo you've never seen. Under 5 minutes to a correct summary.
2. **Rule lawyer** — write a CLAUDE.md rule so ambiguous Claude misinterprets it, then fix it. Document both versions.
3. **The intern test** — have Claude explain your own build project back to you; find one thing it got wrong.
4. **Token detective** — find your single most expensive session this week and explain why.
5. **Hook of evil** — write a hook that blocks commits containing `console.log`/`print` debugging leftovers.
6. **Reverse quiz** — run `/quiz reverse`: Claude plays a confused junior making subtle mistakes; you catch and correct them.
7. **Cold open** — start a session with `/clear` and complete a task using only what your CLAUDE.md provides. Grade your CLAUDE.md by how much it carried.
8. **One-shot PR** — a whole tiny feature, plan to merged PR, in a single session.
9. **Teach-back** — record or write a 5-minute explanation of MCP for a friend. Teaching is the final boss of recall.
10. **Archaeologist** — read the official changelog for the last 2 months; post 3 things that changed to your log. (Also counts toward the Cartographer badge if the roadmap needs fixing.)
````

- [ ] **Step 2: Commit**

```bash
git add guides/side-quests.md
git commit -m "docs: rewrite side quests under plain-prose rules"
```

---

### Task 6: Rewrite guides/resources.md

**Files:**
- Modify: `guides/resources.md` (full replacement)

Link lists stay as lists; headings and warning lose emoji and gain plain phrasing.

- [ ] **Step 1: Replace guides/resources.md with exactly this content**

````markdown
# Resources

Star counts are snapshots from mid-2026 and will drift. For feature behavior, always prefer the official docs — community posts about flags and keywords go stale within months.

## Official (check these first)

- Claude Code docs: https://code.claude.com/docs (the Best Practices page especially)
- Claude Code repo and changelog: https://github.com/anthropics/claude-code (~132k stars)
- Agent Skills: https://github.com/anthropics/skills (~149k stars)
- Official plugin directory: claude-plugins-official (~30k stars)
- Anthropic cookbooks: https://github.com/anthropics/claude-cookbooks (~45k stars)

## Learning paths and courses (free)

- luongnv89/claude-howto — 10 modules, `/self-assessment` and `/lesson-quiz` skills, personalized roadmap
- delbaoliveira/learn-claude-code — interactive course inside Claude Code; build a dungeon game across 11 lessons
- FlorianBruniaux/claude-code-ultimate-guide — beginner to power user, 48 diagrams, 271-question quiz, security focus
- wesammustafa/Claude-Code-Everything-You-Need-to-Know — setup to multi-agent, hooks, MCP, agent teams

## Community frameworks worth studying (don't blindly install)

- obra/superpowers — agentic skills framework and dev methodology (TDD/YAGNI); in Anthropic's plugin marketplace
- Everything Claude Code (ECC) (~163k stars) — 48 agents, 183 skills, hooks, cross-tool
- hesreallyhim/awesome-claude-code (~44k stars) — the curated index; revisit monthly
- rohitg00/awesome-claude-code-toolkit — catalog of agents, skills, commands, hooks, and MCP configs

## Utilities worth knowing

- ccusage and similar token-tracking CLIs — analyze local Claude Code usage and cost leaks
- Context7 (MCP) — live library docs lookup
- Playwright / Chrome DevTools MCP — browser automation for testing

## A warning about volatile features

Thinking keywords (`think`, `ultrathink`), effort levels (`/effort`), and agent teams have all changed behavior across 2025–2026 releases — ultrathink was deprecated and then re-introduced, and effort levels vary by model. Never trust a blog post over `claude --help`, `/help`, and the changelog for your installed version.
````

- [ ] **Step 2: Commit**

```bash
git add guides/resources.md
git commit -m "docs: rewrite resources guide under plain-prose rules"
```

---

### Task 7: Rewrite ROADMAP.md

**Files:**
- Modify: `ROADMAP.md` (full replacement)

Intro becomes prose; the 31 day entries and phase structure are **unchanged curriculum content** — copy them exactly as given below (only the two moved-file references and the memory-boost note links differ from the current file).

- [ ] **Step 1: Replace ROADMAP.md with exactly this content**

````markdown
# Roadmap

Every day below has a topic, a hands-on exercise, and a proof — a committed artifact. How a day closes out (proof → log → tick → commit) is covered in the README; the short version is no proof, no completion. Run `/daily` inside Claude Code in this repo to be taught interactively, `/quiz` to be tested, and `/review` at phase ends.

From Day 5 onward, exercises apply to one continuous project you build in `projects/main/` — pick something you care about: a CLI tool, a small web app, a bot. Learning features in a vacuum doesn't stick; using them to ship does.

Missed a day? One day: just continue. Two to four: one 10-minute compressed catch-up. Five or more: re-quiz the last phase and repeat only the weak days. Phases are gates; calendar days are suggestions. Never restart from zero.

Claude Code changes monthly. Before each phase, skim the changelog and official docs (links in [guides/resources.md](guides/resources.md)). If a day's instructions have gone stale, fix this file and commit that too — that's also learning, and STATS.md pays XP for it.

The optional memory boosts in the phase notes below are explained in [guides/remembering.md](guides/remembering.md). Skip them freely.

---

## Day 0 — Baseline
Install Claude Code. Clone `luongnv89/claude-howto` and run its `/self-assessment` to get a scored skill profile.
**Proof:** `logs/day-00.md` with your baseline scores. You'll re-run this on Day 30.

## Phase 1 · Days 1–7 — CLI Foundations + CLAUDE.md

*Optional memory boost: after Day 4, do your first mind-palace walk (front door = CLAUDE.md, closet = context window — see [guides/remembering.md](guides/remembering.md)). These two concepts are stable and worth keeping forever.*

- **Day 1 — First session.** Run `claude` in a real repo, ask it to explain the codebase, try `/help`. **Proof:** log listing 5 commands you discovered and what they do.
- **Day 2 — Context management.** `/clear`, `/compact`, `@file` references, piping (`cat error.log | claude`). **Proof:** log describing when you'd use each.
- **Day 3 — CLAUDE.md.** Run `/init`, read what it generated, understand it loads every session. **Proof:** commit the generated CLAUDE.md.
- **Day 4 — CLAUDE.md tuning.** Add 5 real rules (style, commands, workflow). Test that Claude follows each one. **Proof:** commit the diff + log noting which rules it obeyed/ignored.
- **Day 5 — Start the build project.** Scaffold `projects/main/` with its own CLAUDE.md. **Proof:** committed scaffold.
- **Day 6 — Permissions & safety.** `/permissions`, allowlists, sandbox behavior, when to use auto-accept. **Proof:** log of your permission policy and why.
- **Day 7 — Quiz + review.** Run `/quiz phase 1` and `/review`. **Proof:** quiz score in `logs/quiz-history.md`.

## Phase 2 · Days 8–12 — Plan Mode, Thinking & Effort

*Optional memory boost: the plan→approve→execute→verify loop is stable — active-recall it by explaining it aloud before Day 10. Do NOT memorize thinking keywords or effort names; they churn. Know where to look them up instead.*

- **Day 8 — Plan Mode.** Enter plan mode, request a plan for a real feature, reject it once, refine, approve. **Proof:** the approved plan saved in your log.
- **Day 9 — Thinking & effort levels.** Research the CURRENT state first (this area churns: thinking keywords like `ultrathink` have been deprecated and re-introduced; effort levels like `/effort` exist on recent versions). Test what your installed version supports. **Proof:** log comparing the same hard prompt at default vs. max effort/thinking.
- **Day 10 — Plan → execute → verify loop.** Implement yesterday's planned feature; make Claude run tests and self-correct. **Proof:** committed feature + passing test.
- **Day 11 — Cost awareness.** Check usage (`/usage` or a tool like `ccusage`). Find your most expensive habit. **Proof:** log with numbers + one cost rule added to CLAUDE.md.
- **Day 12 — Quiz.** `/quiz phase 2`. **Proof:** score logged.

## Phase 3 · Days 13–19 — Skills, Commands, Hooks, Plugins

*Optional memory boost: add three palace rooms — drawers = skills, doorbell = hooks, mailroom = MCP. The event→action model of hooks is stable; plugin install syntax is not.*

- **Day 13 — Custom slash commands.** Create one in `.claude/commands/` for something you repeat. **Proof:** committed command file.
- **Day 14 — Skills.** Study this repo's `.claude/skills/` (you're already using them!). Write your own skill for the build project. **Proof:** committed SKILL.md that works.
- **Day 15 — Hooks.** Add a hook (e.g., run linter/tests after edits, block dangerous commands). **Proof:** committed hook config + log of it firing.
- **Day 16 — Plugins & marketplace.** Browse the official plugin marketplace, install one useful plugin, understand plugins = bundles of skills/agents/hooks/MCP. **Proof:** log reviewing the plugin you installed.
- **Day 17 — Study a top community framework.** Skim ONE of: `obra/superpowers`, `affaan-m/everything-claude-code`. Don't install everything — steal one idea. **Proof:** log: the one idea + how you applied it.
- **Day 18 — Build with it.** Ship a feature in the build project using your command + skill + hook together. **Proof:** committed feature.
- **Day 19 — Quiz + review.** **Proof:** scores logged.

## Phase 4 · Days 20–25 — MCP + Subagents + Agent Teams

*Optional memory boost: "subagent = soundproof booth with its own context" is the durable idea. Team sizes/limits are volatile — look up, don't memorize. Day 21 is a natural 7-day spaced-recall point for Phase 1 topics; /quiz handles this automatically.*

- **Day 20 — MCP concepts + first server.** Connect one MCP server (filesystem, GitHub, or docs). **Proof:** working config committed (secrets excluded!) + log.
- **Day 21 — Practical MCP.** Connect something with real value for your project (DB, browser/Playwright, Context7). **Proof:** log of a real task it enabled.
- **Day 22 — MCP hygiene.** Measure token overhead of always-on servers; scope per project. **Proof:** before/after notes in log.
- **Day 23 — Subagents.** Spawn subagents for isolated tasks; understand separate context windows. **Proof:** log of a task done via subagent vs. inline.
- **Day 24 — Parallel agents / agent teams.** Try parallel subagents or agent teams (if your version supports them — verify first; teams are session-scoped, ~3–5 is the sweet spot). **Proof:** log of a parallel run, incl. token cost.
- **Day 25 — Quiz.** **Proof:** score logged.

## Phase 5 · Days 26–30 — Git, CI & Capstone

*Optional memory boost: on Day 30, do the full mind-palace walk end-to-end and skim flashcards/stable-concepts.md once. That's the 30-day spaced-recall pass — the last one needed for long-term retention.*

- **Day 26 — Conversational git.** Claude stages, diffs, commits with good messages; branch + merge workflow. **Proof:** a branch merged by Claude.
- **Day 27 — PR workflow.** Claude opens a PR (gh CLI or GitHub MCP), writes the description, addresses a review comment. **Proof:** merged PR link in log.
- **Day 28 — CI + history surgery.** Claude reads failing CI logs and fixes the build; practice amend/rebase/conflict resolution. **Proof:** green CI run.
- **Day 29 — Capstone.** One complete feature: plan mode → implement → tests → hooks fire → PR → merge. Timebox 90 min. **Proof:** the PR.
- **Day 30 — Re-assessment + retro.** Re-run Day 0's `/self-assessment`. Compare scores. Run `/review`. **Proof:** before/after scores + final retrospective.

---

## After Day 30

Take the weakest area from your re-assessment and run a 7-day focused loop on just that. Keep the `/daily` habit alive on a real project — one improvement to your Claude setup per week. And contribute one fix or example back to a community repo you used: teaching is the final retrieval test.
````

- [ ] **Step 2: Commit**

```bash
git add ROADMAP.md
git commit -m "docs: rewrite ROADMAP intro as prose; update guide links"
```

---

### Task 8: Rewrite PROGRESS.md

**Files:**
- Modify: `PROGRESS.md` (full replacement)

Checkboxes stay (functional); trailing decorative emoji on day lines go; day names and order unchanged.

- [ ] **Step 1: Replace PROGRESS.md with exactly this content**

````markdown
# Progress

Write the day's log before ticking the box — CI enforces the order.

- [ ] Day 0 — Baseline self-assessment

## Phase 1 — CLI + CLAUDE.md
- [ ] Day 1 — First session
- [ ] Day 2 — Context management
- [ ] Day 3 — CLAUDE.md
- [ ] Day 4 — CLAUDE.md tuning
- [ ] Day 5 — Start build project
- [ ] Day 6 — Permissions & safety
- [ ] Day 7 — Quiz + review

## Phase 2 — Plan Mode, Thinking & Effort
- [ ] Day 8 — Plan Mode
- [ ] Day 9 — Thinking & effort levels
- [ ] Day 10 — Plan → execute → verify
- [ ] Day 11 — Cost awareness
- [ ] Day 12 — Quiz

## Phase 3 — Skills, Commands, Hooks, Plugins
- [ ] Day 13 — Custom slash commands
- [ ] Day 14 — Skills
- [ ] Day 15 — Hooks
- [ ] Day 16 — Plugins & marketplace
- [ ] Day 17 — Study a top framework
- [ ] Day 18 — Build with it
- [ ] Day 19 — Quiz + review

## Phase 4 — MCP + Subagents + Agent Teams
- [ ] Day 20 — MCP first server
- [ ] Day 21 — Practical MCP
- [ ] Day 22 — MCP hygiene
- [ ] Day 23 — Subagents
- [ ] Day 24 — Parallel agents / teams
- [ ] Day 25 — Quiz

## Phase 5 — Git, CI & Capstone
- [ ] Day 26 — Conversational git
- [ ] Day 27 — PR workflow
- [ ] Day 28 — CI + history surgery
- [ ] Day 29 — Capstone
- [ ] Day 30 — Re-assessment + retro

---
**Streak:** 0 · **Longest:** 0 · Never miss two in a row.
````

- [ ] **Step 2: Verify CI compatibility — day-line format unchanged**

The workflow `.github/workflows/daily-check.yml` counts ticked boxes vs. logs. Confirm the checkbox pattern is identical to before (only trailing emoji removed):

Run: `grep -c '^- \[ \] Day' PROGRESS.md`
Expected: `31`

- [ ] **Step 3: Commit**

```bash
git add PROGRESS.md
git commit -m "docs: strip decorative emoji from PROGRESS; plain heading"
```

---

### Task 9: Rewrite STATS.md

**Files:**
- Modify: `STATS.md` (full replacement)

Stage icons in table rows and badge icons in badge rows are functional and stay. XP values, thresholds, and rules are unchanged. The dry-humor line stays.

- [ ] **Step 1: Replace STATS.md with exactly this content**

````markdown
# Stats

> Updated by `/daily`, `/quiz`, and `/boss`. Hand-editing is cheating yourself, but hey, it's your repo.

**XP:** 0
**Advancement:** ⬜ Unsouled
**Streak:** 0 · **Longest:** 0

## Advancement stages

Stage names are a fan homage to the Cradle series by Will Wight (Hidden Gnome Publishing) — unofficial, not affiliated with or endorsed by the author. Names only; no text from the books is reproduced.

| XP | Stage | You can now… |
|----|-------|--------------|
| 0 | ⬜ Unsouled | …open a terminal. Everyone starts here. |
| 25 | 🪨 Foundation | …run a session without fear (Day 0 + Day 1). |
| 100 | 🟤 Copper | …*see* the system — context, CLAUDE.md, commands (Phase 1). |
| 250 | ⚙️ Iron | …your workflow is remade: plan before act, verify after (Phase 2). |
| 450 | 🟢 Jade | …sense and shape: skills, hooks, commands of your own (Phase 3). |
| 700 | 🟡 Truegold | …command constructs — subagents and tools working in parallel (Phase 4). |
| 1000 | 🔥 Underlord | …ship end-to-end; you know what you actually want from the tool (Day 30). |

### Beyond the course

Post-Day-30 stages, self-awarded honestly.

| Stage | Earned by |
|-------|-----------|
| 🟣 Overlord | 30 more days of `/daily` habit on a real project |
| 🏔 Archlord | A community contribution merged (fix/example/skill to a repo you used) |
| 📖 Sage | You wrote/taught a guide someone else learned from |
| 👑 Monarch | Someone forked YOUR learning repo and finished it |

## XP rules

- Daily proof verified: **+20**
- Quiz: **+5 per point** (max 25)
- Boss battle won: **+50** (first try) / +30 (retry)
- Side quest: **+15**
- Spaced-review question answered correctly when due: **+5**
- Fixing stale ROADMAP content against current docs: **+10** (you're maintaining the course now)

## Badges

- [ ] 🗺 **Cartographer** — corrected the roadmap when docs changed
- [ ] 🔥 **Unbroken** — 7-day streak
- [ ] 🧠 **Palace Keeper** — completed all 3 mind-palace walks (optional path)
- [ ] 🎯 **Sniper** — 5/5 on any closed-book quiz
- [ ] 🐛 **Exterminator** — Claude fixed a failing CI run you fed it
- [ ] 🤹 **Conductor** — ran 3+ parallel subagents on one task
- [ ] 🏆 **Boss Rush** — beat all 5 boss battles
````

- [ ] **Step 2: Commit**

```bash
git add STATS.md
git commit -m "docs: rewrite STATS heading and framing; values unchanged"
```

---

### Task 10: Update references in CLAUDE.md and skill files

**Files:**
- Modify: `CLAUDE.md` (2 lines)
- Modify: `.claude/skills/daily/SKILL.md` (2 lines)
- Modify: `.claude/skills/quiz/SKILL.md` (2 lines)

Use the Edit tool with these exact old/new pairs (each old string is unique in its file).

- [ ] **Step 1: Edit CLAUDE.md — two replacements**

Replacement 1:
```
old: - Mention SIDE-QUESTS.md at most once per phase, only when relevant to what they just built.
new: - Mention guides/side-quests.md at most once per phase, only when relevant to what they just built.
```

Replacement 2:
```
old: - Memory techniques (MEMORY.md) are offered once, never pushed.
new: - Memory techniques (guides/remembering.md) are offered once, never pushed.
```

- [ ] **Step 2: Edit .claude/skills/daily/SKILL.md — two replacements**

Replacement 1:
```
old: if today introduced a STABLE concept (per MEMORY.md table)
new: if today introduced a STABLE concept (per the table in guides/remembering.md)
```

Replacement 2:
```
old: ## ADHD / pacing modes (see ADHD-MODE.md — honor these instantly, no questions)
new: ## Pacing modes (see guides/pacing.md — honor these instantly, no questions)
```

- [ ] **Step 3: Edit .claude/skills/quiz/SKILL.md — two replacements**

Replacement 1:
```
old: suggest a MEMORY.md technique matching their weakest answer
new: suggest a technique from guides/remembering.md matching their weakest answer
```

Replacement 2:
```
old: - **Stable concepts** (see the table in MEMORY.md): closed-book.
new: - **Stable concepts** (see the table in guides/remembering.md): closed-book.
```

- [ ] **Step 4: Commit**

```bash
git add CLAUDE.md .claude/skills/daily/SKILL.md .claude/skills/quiz/SKILL.md
git commit -m "docs: point CLAUDE.md and skills at new guides/ paths"
```

---

### Task 11: Spec verification and push

**Files:** none modified — verification only.

- [ ] **Step 1: Grep for dangling references (spec verification #1)**

```bash
grep -rEn 'ADHD-MODE|MEMORY\.md|SIDE-QUESTS|DOCS\.md|GETTING-STARTED|ROADMAP-v1-archive' \
  --include='*.md' --include='*.yml' --include='*.html' . \
  | grep -vE 'docs/superpowers|docs/archive'
```
Expected: **no output** (exit code 1 from the final grep is success here).

- [ ] **Step 2: Confirm root markdown files (spec verification #2)**

Run: `ls *.md`
Expected output, exactly these five: `CLAUDE.md  PROGRESS.md  README.md  ROADMAP.md  STATS.md`

- [ ] **Step 3: Read README.md top to bottom as a stranger (spec verification #3)**

Read the full file and check: every relative link target exists (re-run the `ls` from Task 2 Step 3 if unsure); no concept is explained twice (proof artifacts only in "How a day works"; spaced recall mechanics only in guides/remembering.md — README may *mention* it in one clause, not explain it).

- [ ] **Step 4: Confirm no decorative emoji remain in prose/headings**

```bash
grep -rEn '^#.*[🥋📅🤖🎮⚡🗺🧠🔁🛠📚🗂🙏⏱✅🎯🧍🍅🧯🚄🐜✍️📖🏅]' --include='*.md' . | grep -vE 'docs/superpowers|docs/archive|logs/'
```
Expected: no output. (Stage/badge icons inside table rows and badge list items are allowed; this checks headings only.)

- [ ] **Step 5: Push**

```bash
git push
```
Expected: push succeeds to `origin/main`.
