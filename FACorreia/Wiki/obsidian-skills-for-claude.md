# Obsidian Skills for Claude (kepano)

## Definition
An official collection of Claude agent skills (SKILL.md files) created by Obsidian's creator (kepano) that teach Claude Code to expertly handle Obsidian-specific file formats and vault management tasks.

## Sources
- raw/AI/Obsidian Skills for Claude.md
- raw/AI/kepanoobsidian-skills Agent skills for Obsidian (multiple files)

## Capabilities
- Editing Obsidian Flavored Markdown (wikilinks, callouts, embeds, properties)
- Working with Obsidian Bases (`.base` files)
- Creating/editing JSON Canvas (`.canvas` files)
- Using the Obsidian CLI for vault management and plugins
- Tools like Defuddle for clean web-to-markdown extraction

**GitHub:** github.com/kepano/obsidian-skills

## iOS App Concept (from conversation)
A proposed SwiftUI + Hummingbird iOS app that replicates the Obsidian + Claude skills experience natively on iPhone:
- **Core features:** Markdown vault, screenshot → OCR → structured MD note, AI diary/memories via Claude/OpenAI API, on-device vector store for RAG
- **Stack:** SwiftUI (local-first, iCloud sync) + Hummingbird (lightweight Swift backend for auth/subscriptions)
- **Business model:** 14-day free trial → subscription (~$5–10/month)
- **Privacy edge:** User provides their own API keys; notes never leave device unless synced
- **Vault size concern:** Not an issue — plain MD files are tiny; 10,000 notes ≈ a few hundred MB at most; vector embeddings for RAG add ~60MB for 10k chunks

**Hummingbird vs Vapor:** Hummingbird is lighter, faster (2x req/sec in benchmarks), more modular, ideal for lean backends. Vapor is more batteries-included but heavier. Both are Swift server-side frameworks.

## Backlinks
- [[claude-code-obsidian-second-brain]]
- [[jarvis-obsidian-claude-code-setup]]
- [[swift-ios-app-ideas]]
