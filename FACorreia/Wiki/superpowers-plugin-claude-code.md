# Superpowers Plugin for Claude Code

## Definition
An open-source Claude Code plugin by Jesse Vincent that introduces a structured 5-phase development workflow (clarify → design → plan → code → verify) to reduce token usage, prevent overengineering, and improve code quality on medium-to-complex projects.

## Sources
- raw/AI/Why Developers Are Adding the Open-Source Superpowers Plugin to Claude Code.md

## Key Features
- **Brainstorming tools:** Visual dashboards and checklists to align objectives
- **Hyper-detailed planning:** File paths, task breakdowns, timelines
- **Parallel task execution:** Sub-agent-driven development with safety stops
- **Test-driven development:** Systematic debugging and verification
- **14 specialized skills** invoked dynamically by the central "Using Superpowers" skill

## Performance (12 controlled test runs)
- **9% cost reduction** for medium/complex tasks
- **14% fewer tokens** used
- Better code correctness, structure, and test coverage
- **Caveat:** Overengineers simple tasks — not suitable for straightforward one-liners

## Install
Available via Claude Code marketplace. Can be set to run automatically or invoked manually per task.

## When to use
✅ Medium to complex projects requiring detailed planning  
✅ Iterative human-in-the-loop development  
✅ Overview generation, visual development, systematic debugging  
❌ Simple, single-step tasks (adds unnecessary overhead)

## Backlinks
- [[karpathy-claude-code-guidelines]]
- [[agent-skills-addyosmani]]
- [[claude-code-obsidian-second-brain]]
