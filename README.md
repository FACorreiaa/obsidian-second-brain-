# Obsidian Second Brain

Personal knowledge management system built on Obsidian, connected to Claude Code as an AI memory and context layer.

## What this is

Two Obsidian vaults used as a second brain — capturing notes, ideas, daily logs, and structured knowledge. Claude Code connects directly to the vaults via the `agent-client` plugin, allowing it to read and write notes, use vault content as context, and persist information across sessions.

## Vaults

| Vault | Description |
|-------|-------------|
| `FACorreia/` | Primary personal vault |
| `Norviq/` | Secondary vault |

## How the Claude Code connection works

The `agent-client` community plugin exposes the vault to Claude Code. Once active, Claude Code can:

- Read and search notes as memory/context
- Create and update notes during sessions
- Use the vault as a persistent knowledge store across conversations

## Setup

Clone and open — no manual config needed. All plugin settings and vault configuration are tracked in `.obsidian/`.

```bash
git clone <repo-url>
```

Then open either vault folder (`FACorreia/` or `Norviq/`) in Obsidian. BRAT will handle installing `agent-client` automatically.

## Requirements

- [Obsidian](https://obsidian.md)
- [Claude Code](https://claude.ai/code)
- [BRAT plugin](https://github.com/TfTHacker/obsidian42-brat) (pre-configured, installs automatically)
