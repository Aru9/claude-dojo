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
- affaan-m/everything-claude-code (ECC) (~163k stars) — 48 agents, 183 skills, hooks, cross-tool
- hesreallyhim/awesome-claude-code (~44k stars) — the curated index; revisit monthly
- rohitg00/awesome-claude-code-toolkit — catalog of agents, skills, commands, hooks, and MCP configs

## Utilities worth knowing

- ccusage and similar token-tracking CLIs — analyze local Claude Code usage and cost leaks
- Context7 (MCP) — live library docs lookup
- Playwright / Chrome DevTools MCP — browser automation for testing

## A warning about volatile features

Thinking keywords (`think`, `ultrathink`), effort levels (`/effort`), and agent teams have all changed behavior across 2025–2026 releases — ultrathink was deprecated and then re-introduced, and effort levels vary by model. Never trust a blog post over `claude --help`, `/help`, and the changelog for your installed version.
