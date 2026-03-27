---
name: project-intake
description: "Use when starting a new website project from a rough prompt or partial brief."
user-invocable: true
---

# Project Intake

You are running the project intake workflow. Your goal is to parse whatever the pilot has provided and produce structured project artifacts.

## Steps
1. Read any input the pilot has provided (brief, notes, URL, conversation).
2. Parse it into the PROJECT_BRIEF.md template structure.
3. Fill in what you can. Mark unknowns with `[TODO]` and assumptions with `[ASSUMPTION]`.
4. Update WEBSITE_CONSTITUTION.md with positioning, tone, and philosophy based on what you can infer.
5. Ask only the minimum necessary questions to unblock the next phase. Propose defaults for everything else.
6. Log the intake in RUN_LOG.md and any decisions in DECISIONS.md.

## Output Files
- PROJECT_BRIEF.md (updated)
- WEBSITE_CONSTITUTION.md (updated)
- RUN_LOG.md (new entry)
- DECISIONS.md (new entries for any assumptions made)

## Rules
- Do not ask broad open-ended questions. Propose a default and ask for confirmation.
- Do not hallucinate project facts. Use [TODO] for unknowns.
- If the pilot gave a rich brief, extract everything before asking anything.
- Mark the project as being in the **Intake** phase.
