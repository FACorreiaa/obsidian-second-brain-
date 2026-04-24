# Karpathy Claude Code Guidelines

## Definition
A single CLAUDE.md file derived from Andrej Karpathy's observations on LLM coding pitfalls, implementing four principles that directly address the most common failure modes in AI-assisted development: wrong assumptions, overcomplication, orthogonal edits, and weak success criteria.

## Sources
- raw/AI/forrestchangandrej-karpathy-skills CLAUDE.md file.md

## The Four Principles

### 1. Think Before Coding
Don't assume. Don't hide confusion. Surface tradeoffs.
- State assumptions explicitly — ask rather than guess
- Present multiple interpretations when ambiguity exists
- Push back when a simpler approach exists
- Stop when confused; name what's unclear

### 2. Simplicity First
Minimum code that solves the problem. Nothing speculative.
- No features beyond what was asked
- No abstractions for single-use code
- No "flexibility" that wasn't requested
- If 200 lines could be 50, rewrite it

**Test:** Would a senior engineer say this is overcomplicated? If yes, simplify.

### 3. Surgical Changes
Touch only what you must. Clean up only your own mess.
- Don't "improve" adjacent code, comments, or formatting
- Match existing style even if you'd do it differently
- If you notice unrelated dead code, mention it — don't delete it
- Remove imports/variables/functions that *your* changes made unused

**Test:** Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution
Define success criteria. Loop until verified.
- Transform "Add validation" → "Write tests for invalid inputs, then make them pass"
- Transform "Fix the bug" → "Write a test that reproduces it, then make it pass"
- State a brief plan for multi-step tasks with verifiable steps

**Key insight from Karpathy:** "LLMs are exceptionally good at looping until they meet specific goals. Don't tell it what to do, give it success criteria and watch it go."

## Install
```bash
# As Claude Code plugin (recommended)
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills

# Or per-project CLAUDE.md
curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md
```

## Backlinks
- [[claude-code-obsidian-second-brain]]
- [[agent-skills-addyosmani]]
- [[superpowers-plugin-claude-code]]
