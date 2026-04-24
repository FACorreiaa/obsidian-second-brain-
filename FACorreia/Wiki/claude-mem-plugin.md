# Claude-Mem Plugin

## Definition
An open-source Claude Code plugin that provides persistent memory across sessions by automatically loading context from previous sessions at session start and saving context at session end, using a local SQLite database and background worker service.

## Sources
- raw/AI/Installation.md

## Key Details

**Install (recommended):**
```bash
npx claude-mem install
# or via plugin marketplace:
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

**Do NOT** use `npm install -g claude-mem` — that installs the SDK only, not the hooks or worker.

**System requirements:** Node.js 18+, Claude Code (latest), Bun (auto-installed), SQLite 3

**How it works:**
- SessionStart hook: auto-injects context from previous sessions
- SessionEnd hook: saves session context to `~/.claude-mem/claude-mem.db`
- Background worker manages the database and context retrieval
- Skill-based search (v5.4.0+) replaces MCP tools — saves ~2,250 tokens per session

**Data stored at:** `~/.claude-mem/` (database, logs, settings)

**Key versions:**
- v7.1.0: PM2 replaced with native Bun process management
- v7.0.0+: 11 configuration settings, dual-tag privacy system
- v5.4.0+: Skill-based search

## Backlinks
- [[claude-code-obsidian-second-brain]]
- [[llm-wiki]]
