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
