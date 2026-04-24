# Claude Code + Obsidian Second Brain

## Definition
A workflow pattern where Obsidian serves as a persistent, local-first markdown vault and Claude Code acts as the AI agent that reads, writes, and maintains it — turning stateless chat sessions into a compounding knowledge system that grows smarter with every session.

## Sources
- raw/AI/Andrej Karpathy Method Claude Skills + Obsidian Explained.md
- raw/AI/How to Build an AI Second Brain with Claude Code and Obsidian.md
- raw/AI/LLM Wiki.md
- raw/AI/Claude + Obsidian have to be illegal.md
- raw/AI/How to Build a JARVIS Inside Obsidian With Claude Code — The Full Setup From Scratch.md
- raw/AI/I used Obsidian as a persistent brain for Claude Code and built a full open source tool over a weekend.md
- raw/AI/Obsidian Brain.md

## Key Concepts

**The core problem:** Every new Claude session starts from zero. You re-explain your architecture, decisions, file structure — every time. Standard AI usage is stateless.

**The solution:** Use Obsidian's plain-markdown vault as a persistent brain. Claude Code has direct filesystem access, so it reads and writes your `.md` files natively — no API, no special integration. Sessions compound instead of reset.

**Folder architecture (recommended):**
```
vault/
├── raw/          ← immutable source documents (clips, transcripts, notes)
├── wiki/         ← LLM-compiled structured knowledge pages
├── reports/      ← query outputs, analyses, essays
└── CLAUDE.md     ← session context & conventions
```

**Three operations:**
1. **Ingest** — drop a source into `raw/`, Claude reads it and updates wiki pages + index
2. **Query** — ask questions; Claude reads wiki, answers, and files the output in `reports/`
3. **Lint** — weekly healthcheck for contradictions, orphan pages, missing cross-references

**The CLAUDE.md file** is the most critical piece — it gives Claude persistent context about who you are, vault structure, naming conventions, and recurring tasks.

**Why this beats RAG:** RAG re-derives knowledge on every query. The wiki pre-compiles and maintains synthesis — cross-references are already there, contradictions already flagged.

## Backlinks
- [[llm-wiki]]
- [[andrej-karpathy-method-claude-skills-obsidian-explained]]
- [[claude-mem-plugin]]
- [[jarvis-obsidian-claude-code-setup]]
- [[obsidian-skills-for-claude]]
- [[karpathy-claude-code-guidelines]]
