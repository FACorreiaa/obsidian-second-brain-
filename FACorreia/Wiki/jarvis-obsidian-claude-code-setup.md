# JARVIS: Obsidian + Claude Code Personal Intelligence System

## Definition
A full personal AI system built inside Obsidian and powered by Claude Code that captures raw thinking, auto-connects ideas across the vault, generates content briefs, and writes in the user's exact voice — functioning like Tony Stark's JARVIS but for knowledge and content work.

## Sources
- raw/AI/How to Build a JARVIS Inside Obsidian With Claude Code — The Full Setup From Scratch.md

## Key Components

**Vault architecture:**
```
JARVIS/
├── 00-INBOX/               ← raw captures, zero organization
├── 01-CAPTURES/
│   ├── observations/
│   ├── reactions/
│   ├── patterns/
│   ├── questions/
│   └── numbers/
├── 02-CONNECTIONS/         ← synthesized insights from 2+ captures
├── 03-BRIEFS/              ← production-ready content briefs
├── 04-PUBLISHED/           ← archived content + performance data
└── 05-CLAUDE/
    ├── CLAUDE.md
    ├── skills/
    └── context/
```

**Key architectural insight:** Organize by *note type*, not by topic. This lets Claude find unexpected cross-domain connections (e.g., an AI note and a psychology note both land in `patterns/` and get linked automatically).

**Four core skills:**
1. **Process Inbox** — reads raw captures, sharpens them to one punchy sentence, files by type, adds 3 tags
2. **Weekly Connections** — finds non-obvious links across 7 days of captures (4 types: same principle in different domains, contradictions, multi-note patterns, questions answered by other notes)
3. **Generate Brief** — turns a strong connection into a structured content brief (ONE THING, PROOF, READER TRANSFORMATION, THREE HOOKS, THREE CLOSERS)
4. **Write Content** — produces finished posts in the user's exact voice from approved briefs

**Daily ritual (20 min):**
- Min 1–5: Dump raw captures to INBOX
- Min 6–10: Run Process Inbox skill
- Min 11–15: Ask for connections to last 14 days
- Min 16–20: Generate a brief from the most surprising connection

**Performance loop:** File impression + bookmark data to `04-PUBLISHED/`. Monthly: ask Claude to identify which topic/format combos drive the most bookmarks per impression.

## Backlinks
- [[claude-code-obsidian-second-brain]]
- [[llm-wiki]]
- [[obsidian-skills-for-claude]]
