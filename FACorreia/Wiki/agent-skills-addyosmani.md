# Agent Skills (addyosmani)

## Definition
A collection of production-grade engineering skill files (SKILL.md) for AI coding agents, created by Addy Osmani, covering the full software development lifecycle from spec to deploy — designed to be loaded selectively into any agent's context to enforce disciplined, verifiable workflows.

## Sources
- raw/addyosmaniagent-skills Production-grade engineering skills for AI coding agents..md

## Skill Categories

**Core (load always):**
- `spec-driven-development` — define what to build before building
- `test-driven-development` — prove it works with tests
- `code-review-and-quality` — verify quality before merge

**Full lifecycle:**
```
Starting:    spec-driven-development → planning-and-task-breakdown
Developing:  incremental-implementation + test-driven-development
Pre-merge:   code-review-and-quality + security-and-hardening
Pre-deploy:  shipping-and-launch
```

**Specialist skills:** `frontend-ui-engineering`, `debugging-and-error-recovery`, `ci-cd-and-automation`, `performance-optimization`, `security-and-hardening`

## Skill anatomy (every SKILL.md contains)
- Overview, When to Use, Core Process, Examples, Common Rationalizations, Red Flags, Verification checklist

## Agent personas (in `agents/` dir)
- `code-reviewer.md` — five-axis code review
- `test-engineer.md` — test strategy and writing
- `security-auditor.md` — vulnerability detection

## Claude Code slash commands
`/spec`, `/plan`, `/build`, `/test`, `/review`, `/ship`

## Key principle
Don't load all skills at once — wastes context. Load skills relevant to the current task type only.

## Backlinks
- [[karpathy-claude-code-guidelines]]
- [[superpowers-plugin-claude-code]]
- [[claude-code-obsidian-second-brain]]
