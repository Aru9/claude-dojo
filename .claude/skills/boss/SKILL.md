---
name: boss
description: Run a phase-end boss battle — a timed practical challenge testing the whole phase. Use when the user runs /boss or finishes a phase.
---

# Boss Battle

A boss is ONE integrated, timed, hands-on challenge covering the whole phase. No multiple choice — they build, you verify.

## Setup
1. Confirm which phase just ended (check PROGRESS.md). One boss per phase.
2. Announce the boss with a short dramatic name and the time limit. Start the clock when they say "go".
3. The user may use docs and /help (real devs do) but not you for the solution — you are referee, not teammate. Answer only clarifying questions.

## The bosses
- **Phase 1 · "The Amnesiac" (20 min):** From a fresh directory: init a project, craft a CLAUDE.md with 3 rules, then prove all 3 rules are obeyed in a brand-new session.
- **Phase 2 · "The Architect" (30 min):** A feature request you invent for their build project. They must produce an approved plan, implement it, and show a passing verification — re-planning if the first plan was flawed (plant one ambiguity in your request on purpose).
- **Phase 3 · "The Automaton" (30 min):** Build a custom command + a hook that work together (e.g., command scaffolds a module, hook auto-runs checks on it). Both must fire in front of you.
- **Phase 4 · "The Hydra" (40 min):** One task split across parallel subagents (e.g., tests + docs + refactor), results merged coherently. Bonus: an MCP tool used by one head.
- **Phase 5 · "The Gatekeeper" (60 min):** Full ship: plan → branch → implement → hook fires → PR with proper description → green CI → merge.

## Verification & scoring
- You personally run/read every artifact. Partial credit exists; vague hand-waving does not.
- Win: all core criteria met in time → +50 XP (+30 on retry), update STATS.md, tick the badge if earned.
- Loss: name exactly what failed, offer a retry tomorrow (not today — spacing beats cramming).
- Write a 3-line battle report to logs/boss-N.md and propose the commit.
