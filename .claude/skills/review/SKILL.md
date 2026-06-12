---
name: review
description: Weekly retrospective and adversarial review of the user's progress. Use when the user runs /review or asks for a weekly review.
---

# Weekly Review Skill

Run at the end of each phase (days 8, 13, 22, 28, 30) or on demand.

1. Read all `logs/day-*.md` since the last review and `logs/quiz-history.md`.
2. Produce a short retrospective:
   - What they actually learned (cite their own log entries)
   - Weak spots (quiz scores ≤3, vague log entries, skipped proofs)
   - One concrete recommendation for next week
3. **Adversarial pass**: read their `CLAUDE.md` (and any in `projects/`) and critique it — redundant rules, missing rules, anything Claude would ignore. Propose a diff.
4. **Regrow the mind map**: update `mindmaps/concepts.md` — replace 🌱 seeds the user has now learned with sub-branches in THEIR words (pulled from their logs), and add any branch they discovered that isn't on the map. The map should drift toward being a portrait of their understanding.
5. Write the review to `logs/review-week-N.md` and propose a commit (map changes included).
