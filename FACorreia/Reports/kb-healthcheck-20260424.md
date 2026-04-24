# KB Healthcheck Report
- **Date:** 2026-04-24
- **Wiki pages checked:** 26 (excluding index.md and log.md)
- **New pages since last check:** 14 (compiled 2026-04-24)
- **Legacy pages from 2026-04-11:** 12

---

## ✅ Summary

| Check | Result |
|---|---|
| Duplicate titles | 0 |
| Near-duplicate definitions | 2 pairs (see below) |
| Potential conflicts | 1 (see below) |
| Orphan pages (no inbound backlinks) | 12 (all legacy pages) |
| Missing Definition sections | 2 |
| Stub pages (definition is a bare URL or image) | 4 |
| Pages needing enrichment | 6 |

---

## 🔴 Critical Issues

### 1. Duplicate / Near-Duplicate Content: Swift Cross-Compilation

**Pages:**
- `cross-compilation-swift-software.md` ← legacy, definition is a raw paste of the source
- `swift-cross-compilation-linux.md` ← new, properly structured

**Problem:** Both pages cover the same topic (cross-compiling Swift to Linux containers). The legacy page has a raw definition dump with no backlinks; the new page is properly compiled with structure and backlinks.

**Fix:** Merge. Replace `cross-compilation-swift-software.md` with a redirect stub pointing to `swift-cross-compilation-linux.md`, or delete the legacy page and update `index.md`.

---

### 2. Duplicate / Near-Duplicate Content: LLM Wiki Pattern

**Pages:**
- `llm-wiki.md` ← legacy, one-line definition ("A pattern for building personal knowledge bases using LLMs"), no backlinks
- `claude-code-obsidian-second-brain.md` ← new, comprehensive, 7 sources merged

**Problem:** The legacy `llm-wiki.md` is now a stub overshadowed by the more comprehensive new page. The core concept (LLM-maintained persistent wiki) is the same.

**Fix:** Enrich `llm-wiki.md` to specifically cover the abstract pattern document (Karpathy's original LLM Wiki idea as a standalone concept), and ensure `claude-code-obsidian-second-brain.md` links to it as the foundational pattern. They can coexist if scoped correctly: `llm-wiki.md` = the abstract pattern, `claude-code-obsidian-second-brain.md` = the concrete Obsidian implementation.

---

### 3. Potential Conflict: SwiftLint — Two Pages, Different Scope

**Pages:**
- `swift-lint.md` — definition is `https://github.com/realm/SwiftLint` (stub only)
- `by-default-swiftlint-uses-a-set-of-sensible-default-rules-...md` — has a real definition about SwiftLint's style enforcement approach

**Problem:** Two pages about SwiftLint with no cross-references to each other. The long-filename page has useful content; the `swift-lint.md` is a bare stub. No backlink connects them.

**Fix:** Consolidate into a single `swiftlint.md` page. The long-filename page should be merged into it and the stub removed. Update `index.md` and add a backlink from `swift-cross-compilation-linux.md`.

---

## 🟡 Orphan Pages (No Inbound Backlinks)

All 12 legacy pages have `Backlinks: None` and are not referenced by any new page. These pages were compiled before the backlink system was established.

| Page | Status | Recommended action |
|---|---|---|
| `andrej-karpathy-method-claude-skills-obsidian-explained.md` | Stub (image only as definition) | Enrich + link from `claude-code-obsidian-second-brain.md` |
| `business-model.md` | Stub (bare URL) | Enrich + link from `software-engineering-career-2026.md` |
| `by-default-swiftlint-uses-a-set-of-sensible-default-rules-...md` | Has content | Merge into `swiftlint.md` |
| `cross-compilation-swift-software.md` | Raw dump | Merge into `swift-cross-compilation-linux.md` |
| `llm-wiki.md` | Stub definition | Enrich + link from `claude-code-obsidian-second-brain.md` |
| `moby-dick-or-the-whale.md` | Has content (personal note) | No action needed; isolated topic |
| `obsidian-brain.md` | Stub (bare URLs) | Enrich or fold into `claude-code-obsidian-second-brain.md` as a sources list |
| `swift-exercise.md` | Has content (raw paste) | Add backlink from `software-engineering-career-2026.md` |
| `swift-lint.md` | Stub (bare URL) | Merge into `swiftlint.md` |
| `swift-wasm.md` | Stub (bare URL) | Enrich when more content available |
| `thread-by-coreyganim.md` | Stub (author + date only) | Low value; archive or delete |
| `thread-by-joannisorlandos.md` | Stub (author + date only) | Low value; archive or delete |

---

## 🟡 Stub Pages (Definition is a Bare URL or Image)

These pages have essentially no informational content in their Definition section:

1. `andrej-karpathy-method-claude-skills-obsidian-explained.md` — definition is an image embed
2. `obsidian-brain.md` — definition is a raw URL
3. `swift-lint.md` — definition is a GitHub URL
4. `swift-wasm.md` — definition is a tweet URL

**Fix:** Either enrich these from the raw source files, or consolidate their content into the relevant comprehensive pages and remove the stubs.

---

## 🟢 Healthy Pages (No Issues)

These pages have proper definitions, backlinks, and no conflicts:

- `aduro-hydro-chemolytic-technology.md`
- `agent-skills-addyosmani.md`
- `beef-season-2.md`
- `claude-code-obsidian-second-brain.md`
- `claude-mem-plugin.md`
- `ios-app-ai-second-brain.md`
- `jarvis-obsidian-claude-code-setup.md`
- `karpathy-claude-code-guidelines.md`
- `moby-dick-or-the-whale.md`
- `obsidian-skills-for-claude.md`
- `project-hail-mary-film.md`
- `software-engineering-career-2026.md`
- `superpowers-plugin-claude-code.md`
- `swift-cross-compilation-linux.md`
- `visceral-fat-walking-timeline.md`

---

## 📋 Recommended Fix Queue (Priority Order)

1. **Merge** `cross-compilation-swift-software.md` → `swift-cross-compilation-linux.md` (delete legacy)
2. **Merge** `swift-lint.md` + `by-default-swiftlint-uses-...md` → new `swiftlint.md`
3. **Enrich** `llm-wiki.md` to cover the abstract pattern; add backlink to/from `claude-code-obsidian-second-brain.md`
4. **Enrich** `andrej-karpathy-method-claude-skills-obsidian-explained.md` with actual content from raw source; add to backlinks of `claude-code-obsidian-second-brain.md`
5. **Enrich or fold** `obsidian-brain.md` into `claude-code-obsidian-second-brain.md`
6. **Enrich** `business-model.md`; link from `software-engineering-career-2026.md`
7. **Add backlink** in `software-engineering-career-2026.md` → `swift-exercise.md`
8. **Archive or delete** `thread-by-coreyganim.md` and `thread-by-joannisorlandos.md` (no content)
9. **Enrich** `swift-wasm.md` when more content is available

---

## 🔍 Missing Concepts (Mentioned But No Dedicated Page)

These topics appear as backlink targets in new pages but have no wiki page yet:

| Missing page | Mentioned in |
|---|---|
| `swift-hummingbird.md` | `ios-app-ai-second-brain.md` |
| `swiftlint.md` | `swift-cross-compilation-linux.md`, `karpathy-claude-code-guidelines.md` |
| `stocks.md` (index page) | `aduro-hydro-chemolytic-technology.md` |
| `tv-movies.md` (index page) | `project-hail-mary-film.md`, `beef-season-2.md` |

---

*Report generated: 2026-04-24 | Tool: kb-healthcheck*
