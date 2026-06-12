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

Walk this route mentally once after Phase 1, again after Phase 3, and again on Day 30. Three walks is usually enough to make it stick. The interactive version is `../mindmaps/palace.html` — open it in any browser.

## Active recall

Before opening notes or docs, try to answer from memory first. At the start of a session, spend two minutes writing yesterday's three key points from a blank page, then check your log — the struggle to retrieve is the learning, and checking first ruins it. After reading a doc page, close it and explain the concept aloud as if teaching a junior dev; reopen only to fill gaps. `/daily` offers this warmup at the start of each lesson — say "skip" anytime.

## Spaced recall

Re-test a topic at roughly 1, 3, 7, 14, and 30 days after you first learn it. You don't track this by hand: `/quiz` reads `logs/quiz-history.md`, finds topics due for review, and opens with a due question before whatever you asked for. To go further, export `flashcards/stable-concepts.md` into Anki — it's formatted as Q/A pairs.

## The generation effect

The "What I learned (in my own words)" section of your daily log is the whole point of the log. Paraphrasing forces encoding; copy-pasting docs into it gives you nothing. The CI placeholder check exists partly for this reason.
