# 🧠 MEMORY.md — Optional Retention Techniques

Everything here is **optional**. Use what clicks, skip what doesn't. The repo works fine without any of it.

## What's safe to memorize vs. what isn't

| ✅ STABLE — worth committing to long-term memory | ⚠️ VOLATILE — look up, don't memorize |
|---|---|
| CLAUDE.md is read at the start of every session | Exact thinking keywords (`ultrathink` etc.) |
| Context window fills up; compact/clear to manage it | Effort level names & which models support them |
| Plan → approve → execute → verify loop | Specific flags, shortcuts, menu locations |
| Subagent = isolated task with its own context | Agent team limits & syntax |
| Hook = "when X event happens, run Y automatically" | Plugin install commands |
| MCP = standard protocol connecting Claude to external tools | Which MCP servers exist / are popular |
| Skill = reusable instructions loaded on demand | Marketplace contents |
| Small focused context beats giant dumped context | Token prices, model names |
| Git: branch → commit small → PR → review → merge | gh CLI flag details |

Rule of thumb: **memorize mental models, look up syntax.** Quizzes grade volatile facts leniently (open-book) and stable concepts strictly (closed-book).

## 🏠 Optional: The Mind Palace (method of loci)

Walk through a house you know well. Place each *stable* concept somewhere vivid:

1. **Front door** — a note taped to it that you MUST read before entering → **CLAUDE.md** (read at the start of every single session, no exceptions)
2. **Hallway closet** — stuffed completely full, door barely closes → **context window** (finite; `/compact` = vacuum-packing the clothes, `/clear` = emptying the closet)
3. **Study with a whiteboard** — nobody touches tools until the whiteboard plan is approved → **Plan Mode** (think → approve → only then act)
4. **Workshop wall of labeled drawers** — each drawer opens only when you need that tool → **Skills** (loaded on demand, not all at once)
5. **Doorbell wired to the lights** — ring it and something happens automatically → **Hooks** (event → automatic action)
6. **Mailroom with standard-size letterboxes** — any outside service can plug in if it fits the slot → **MCP** (one standard protocol, many external tools)
7. **Garage with workers in separate soundproof booths** — each gets one job and can't hear the others → **Subagents** (isolated context per task)
8. **Shipping dock** — nothing leaves without a labeled box and a signed slip → **Git workflow** (small commits, PR, review, merge)

Walk this route mentally once after Phase 1, again after Phase 3, again on Day 30. Three walks ≈ it sticks.

## 🔁 Optional: Active recall

Before opening notes or docs, *first* try to answer from memory:
- **Start of each session (2 min):** blank-page brain dump of yesterday's 3 key points, *then* check your log. The struggle to retrieve IS the learning — checking first ruins it.
- **After reading a doc page:** close it and explain the concept aloud as if teaching a junior dev. Reopen only to fill gaps.
- `/daily` will offer this warmup; say "skip" anytime.

## 📅 Optional: Spaced recall schedule

Re-test a topic at roughly **1, 3, 7, 14, and 30 days** after first learning it. You don't track this by hand — `/quiz` reads `logs/quiz-history.md`, finds topics due for review, and opens with one due question. To go further, export `flashcards/stable-concepts.md` into Anki (it's formatted as Q/A pairs).

## ✍️ Optional: Generation effect

In your daily log, the "What I learned (in my own words)" section is the whole point — paraphrasing forces encoding. Copy-pasting docs into it gives you nothing. The CI placeholder check exists partly for this reason.
