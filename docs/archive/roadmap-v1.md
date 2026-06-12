# 🗺 28-Day Claude Code Roadmap

Each day = one focused topic + a hands-on exercise. Adjust pace freely — the point is consistency, not speed.

---

## Phase 1 · Days 1–8 — CLI Foundations + CLAUDE.md

**Goal:** Get Claude Code running and thinking the way you need it to.

- **Day 1 — Install & first session.** Install Claude Code, run `claude` in a small project, ask it to explain the codebase. Try `/help`.
- **Day 2 — Core commands.** Learn `/clear`, `/compact`, `/permissions`, `/init`. Note what each does in your log.
- **Day 3 — CLAUDE.md basics.** Run `/init` to generate a starter CLAUDE.md. Read it. Understand: Claude reads this file at the start of every conversation.
- **Day 4 — CLAUDE.md tuning.** Add your code style rules, common bash commands, and workflow notes. Test that Claude follows them.
- **Day 5 — File references.** Use `@file` / `@folder` syntax to point Claude at specific context. Pipe data in: `cat error.log | claude`.
- **Day 6 — Permission modes.** Explore auto-accept vs. manual approval. Use `/permissions` to allowlist safe commands/domains.
- **Day 7 — Mini-project #1.** Build a small CLI tool or script entirely via Claude Code. Save it in `projects/`.
- **Day 8 — Review & refactor.** Re-read your CLAUDE.md, clean it up, write a "what I'd tell day-1 me" log entry.

## Phase 2 · Days 9–13 — Plan Mode & Loops

**Goal:** Make Claude think before it acts.

- **Day 9 — Plan Mode intro.** Trigger plan mode (Shift+Tab or as documented). Ask for a plan, review it, reject it, ask for a revision.
- **Day 10 — Plan → execute workflow.** Take a real feature request: plan first, approve, then let Claude implement against the plan.
- **Day 11 — Extended thinking.** Use "think hard" style prompts for an architectural decision or tricky bug. Compare output quality vs. normal prompts.
- **Day 12 — Iteration loops.** Practice the loop: implement → run tests → feed failures back → fix. Let Claude self-correct.
- **Day 13 — Mini-project #2.** Plan and build a feature end-to-end using plan mode only. Document the plan in your log.

## Phase 3 · Days 14–22 — MCP Servers + Parallel Subagents

**Goal:** Connect Claude to real tools and run multiple AI workers at once.

- **Day 14 — What is MCP?** Read the MCP section of the docs. Understand servers vs. clients vs. tools.
- **Day 15 — Add your first MCP server.** Connect a simple one (e.g., filesystem or a docs server). Verify Claude can call it.
- **Day 16 — A practical MCP server.** Connect something you'd actually use (database, browser, GitHub). Test a real task.
- **Day 17 — MCP hygiene.** Learn when *not* to keep servers always-on (token cost). Configure per-project.
- **Day 18 — Subagents intro.** Ask Claude to spawn a subagent for an isolated task. Understand: subagents get their own context window.
- **Day 19 — Parallel subagents.** Run multiple tasks in parallel (e.g., write tests + write docs simultaneously).
- **Day 20 — Custom agents & skills.** Explore custom slash commands / skills in `.claude/`. Create one for a repetitive task you do.
- **Day 21 — Hooks.** Set up a hook (e.g., auto-run linter after edits). Document the config.
- **Day 22 — Mini-project #3.** Combine MCP + subagents on one task. Write up what worked and what was overkill.

## Phase 4 · Days 23–28 — Git Integration

**Goal:** Version-control your projects and deliver like a real dev.

- **Day 23 — Conversational git.** Let Claude stage, diff, and commit with good messages. Compare its commit messages to yours.
- **Day 24 — Branching workflow.** Have Claude create a feature branch, implement, and merge.
- **Day 25 — PR workflow.** Use Claude to open a pull request (GitHub CLI / MCP), write the description, and respond to review comments.
- **Day 26 — Fixing history.** Practice: amend, interactive rebase, resolving a merge conflict — all driven through Claude.
- **Day 27 — CI awareness.** Ask Claude to read failing CI logs and fix the build.
- **Day 28 — Capstone.** Ship a small but complete project: plan mode → implementation → tests → PR → merge. Write a final retrospective log.

---

## After Day 28

- Re-run a self-assessment (e.g., `/self-assessment` from the claude-howto repo)
- Pick one weak area and do a 7-day deep-dive
- Keep the daily-commit habit going on a real project
