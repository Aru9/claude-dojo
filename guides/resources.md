# 📚 DOCS.md — Canonical Sources & Starred Repos

Star counts are snapshots (mid-2026) and will drift. Always prefer official docs for feature behavior — community posts about flags/keywords go stale within months.

## Official (always check these first)
- Claude Code docs: https://code.claude.com/docs (Best Practices page especially)
- Claude Code repo & changelog: https://github.com/anthropics/claude-code (~132k★)
- Agent Skills (official): https://github.com/anthropics/skills (~149k★)
- Official plugin directory: claude-plugins-official (~30k★)
- Anthropic cookbooks: https://github.com/anthropics/claude-cookbooks (~45k★)

## Learning paths & courses (free)
- luongnv89/claude-howto — 10 modules, `/self-assessment` + `/lesson-quiz` skills, personalized roadmap
- delbaoliveira/learn-claude-code — interactive course inside Claude Code; build a dungeon game across 11 lessons
- FlorianBruniaux/claude-code-ultimate-guide — beginner→power user, 48 diagrams, 271-question quiz, security focus
- wesammustafa/Claude-Code-Everything-You-Need-to-Know — setup→multi-agent, hooks, MCP, agent teams

## Heavily-starred ecosystems (study, don't blindly install)
- obra/superpowers (~94–200k★ depending on snapshot) — agentic skills framework + dev methodology (TDD/YAGNI); accepted into Anthropic's plugin marketplace
- Everything Claude Code (ECC) (~163k★) — 48 agents, 183 skills, hooks, cross-tool (Claude Code/Cursor/Codex)
- hesreallyhim/awesome-claude-code (~44k★) — the curated index; revisit monthly
- rohitg00/awesome-claude-code-toolkit — agents/skills/commands/hooks/MCP configs catalog

## Utilities worth knowing
- ccusage / token-tracking CLIs — analyze local Claude Code usage & cost leaks
- Context7 (MCP) — live library docs lookup
- Playwright / Chrome DevTools MCP — browser automation for testing

## Volatile-feature warning ⚠️
Thinking keywords (`think` / `ultrathink`), effort levels (`/effort`), and agent teams have all changed behavior across 2025–2026 releases (ultrathink was deprecated, then re-introduced; effort levels vary by model). **Never trust a blog post over `claude --help`, `/help`, and the changelog for your installed version.**
