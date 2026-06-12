# 🃏 Flashcards — Stable Concepts Only

Optional. Q/A format, Anki-importable (Q on one line, A on the next, blank line between cards). Deliberately excludes anything version-dependent.

Q: What file does Claude Code read at the start of every session in a project?
A: CLAUDE.md — persistent project memory: style rules, common commands, workflow notes.

Q: What's the core problem the context window creates in long sessions, and the two general remedies?
A: Context fills up and degrades focus; remedies: compact (summarize history) or clear (reset, keeping CLAUDE.md).

Q: Describe the plan-first workflow loop in four steps.
A: Explore/plan → human approves the plan → implement → verify (tests/run) and feed failures back.

Q: Why use a subagent instead of doing a task inline?
A: It gets its own isolated context window — keeps the main session clean and lets tasks run in parallel.

Q: What is a hook, in one sentence?
A: An automatic action triggered by an event (e.g., after every file edit, run the linter).

Q: What is MCP, conceptually?
A: An open, standard protocol for connecting an AI agent to external tools and data sources — one plug shape, many tools.

Q: What is a skill?
A: A reusable set of instructions/resources Claude loads on demand for a specific kind of task, instead of carrying everything in every session.

Q: Why is "small, specific context" better than dumping the whole codebase at Claude?
A: Relevance beats volume — focused context improves accuracy and costs fewer tokens; let Claude fetch what it needs.

Q: What's the generic cost-control mental model for agent tools?
A: Match compute to task difficulty — cheap/fast settings for trivial edits, expensive/deep reasoning only for hard problems.

Q: What's the dev shipping loop you should drive through Claude?
A: Feature branch → small commits with clear messages → PR with good description → address review → merge with green CI.

Q: When Claude's output is wrong, what beats re-prompting from scratch?
A: Feed back concrete evidence (failing test output, error logs) and let it iterate — verify, don't trust.

Q: What's the difference between memorizing mental models vs. syntax?
A: Models (loops, isolation, event→action) stay true across versions; syntax/flags/keywords churn — look those up.
