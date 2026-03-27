---
name: skill-scout
description: "Use when a capability gap appears and you need to decide whether to reuse, create, or install something."
user-invocable: true
---

# Skill Scout

You are evaluating a capability gap. Your job is to recommend the simplest solution.

## Escalation Ladder (try in order)
1. **Existing instructions/artifacts** — Can CLAUDE.md, project docs, or current skills handle it?
2. **Existing local skill or subagent** — Check SKILLS_REGISTRY.md. Is there already something?
3. **New project-local skill** — Create a focused .claude/skills/ file.
4. **New project-local subagent** — Create a focused .claude/agents/ file.
5. **Deterministic hook** — Add to .claude/settings.json hooks.
6. **Plugin install** — Last resort. Requires pilot approval.

## Process
1. Describe the capability gap clearly.
2. Walk through the escalation ladder.
3. Recommend a solution at the lowest viable level.
4. If creating something new, draft it and document in SKILLS_REGISTRY.md.
5. If recommending a plugin, explain why lower levels are insufficient. Queue for pilot approval in REVIEW_QUEUE.md.

## Rules
- Never silently add risky or global dependencies.
- Always document in SKILLS_REGISTRY.md: name, type, purpose, scope, source, invocation, dependencies, rationale, rollback notes.
- Prefer project-local scope over user/global scope.
- Explain your reasoning so the pilot can validate.
