# iOS App Idea: AI Second Brain (SwiftUI + Hummingbird)

## Definition
A proposed iOS application that brings the Obsidian + Claude Code second-brain workflow natively to iPhone — combining Markdown-first local storage, screenshot-to-note capture, and an LLM-powered diary/memory system that learns from everything the user adds.

## Sources
- raw/AI/Obsidian Skills for Claude.md (Grok conversation)
- raw/Business/Business Model.md

## Core Concept
Most Obsidian + Claude power users lack a polished mobile-native experience. This app fills that gap:
- **Markdown vault** — local `.md` files in iCloud (user-owned, portable, no lock-in)
- **Screenshot capture** — Share Sheet → Apple Vision OCR → structured Markdown note with AI tagging
- **AI memory layer** — RAG over local vault via on-device vector store; Claude/OpenAI API for synthesis
- **Diary + memories** — AI learns from accumulation; auto daily summaries, mood trends, queryable history

## Tech Stack
- **Frontend:** SwiftUI + SwiftData (or FileManager for raw `.md`)
- **Backend:** Hummingbird (lightweight Swift server) for auth, subscriptions, optional encrypted sync
- **AI:** User provides their own Claude/OpenAI API keys (no vendor billing; full privacy)
- **On-device:** Apple Vision (OCR), CoreML/Apple Intelligence (lightweight summaries)
- **Vector store:** Local SQLite + vector extension, or lightweight on-device lib

## Business Model
- **Free tier:** Basic Markdown notes, screenshots → text, local storage, limited AI
- **Pro:** $4.99–$9.99/month or $49–$89/year — unlimited AI, full memory graph, auto-insights, templates
- **14-day free trial** — long enough to build a habit and feel the "it's learning me" magic
- **Revenue model mirrors:** Reflect Notes (~$10/month), Mem.ai (~$12–15/month)

## Competitive Positioning
| App | Markdown-first | Local files | User API key | Screenshot→MD |
|---|---|---|---|---|
| Reflect | ✅ | ✅ | ❌ | ❌ |
| Mem.ai | ❌ | ❌ | ❌ | ❌ |
| This app | ✅ | ✅ | ✅ | ✅ |

## Vault Size Concern
Not an issue for realistic personal use. Plain `.md` files are tiny (5–50KB each). Even 10,000 notes + embeddings stays under a few GB. Vector embeddings (~6KB each) for 10k chunks ≈ 60MB.

## Backlinks
- [[obsidian-skills-for-claude]]
- [[claude-code-obsidian-second-brain]]
- [[swift-hummingbird]]
- [[business-model]]
