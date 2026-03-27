# Operator Guide

---

## What This System Is

This is a **reusable Website Project Factory** -- a structured system for building websites from brief through launch using agentic workflows. It provides templates, subagents, skills, and checkpoints that ensure consistent quality across any website project.

The factory is project-agnostic. It does not contain a website. It contains the machinery to build one.

---

## How to Start a New Website Project

1. **Fill out `PROJECT_BRIEF.md`** -- This is the intake document. Provide as much detail as possible about the business, audience, goals, and constraints.
2. **Run `/project-intake`** or start a new session and reference the brief. The system will process the brief and begin populating downstream documents.
3. The intake process will generate initial drafts of the Website Constitution, Audience and Intent, Sitemap, and other planning documents based on the brief.

---

## What Docs to Fill In First

The documents have a natural dependency order:

1. **`PROJECT_BRIEF.md`** -- Always first. Everything flows from this.
2. **`WEBSITE_CONSTITUTION.md`** -- Establishes the rules and philosophy the site must follow.
3. **`AUDIENCE_AND_INTENT.md`** -- Defines who visits and why.
4. **`SITEMAP_AND_PAGE_ROLES.md`** -- Maps the site structure.
5. **`MESSAGING_SYSTEM.md`** and **`VISUAL_GRAMMAR.md`** -- Define how the site communicates.

The remaining documents are populated as the project progresses through phases.

---

## How Checkpoints Work

Checkpoints are risk-based reviews that occur at phase transitions. They verify that:

- Documents are complete and internally consistent
- Decisions are recorded in `DECISIONS.md`
- No critical gaps exist before moving to the next phase
- The `REVIEW_QUEUE.md` is clear of blocking items

Checkpoint severity scales with project phase -- early checkpoints are lighter; pre-launch checkpoints are thorough.

See `CLAUDE.md` for checkpoint configuration and thresholds.

---

## Available Skills

| Skill | Purpose |
|-------|---------|
| `/project-intake` | Process a new project brief and scaffold planning docs |
| `/checkpoint-review` | Run a phase-transition review |
| `/launch-audit` | Pre-launch quality and completeness audit |

See `SKILLS_REGISTRY.md` for the full list as skills are added.

---

## How to Run a Review Checkpoint

```
/checkpoint-review
```

This will:
- Scan all project documents for completeness
- Flag [TODO] items that should be resolved for the current phase
- Check `DECISIONS.md` for undocumented choices
- Produce a summary with pass/fail/warning status

---

## How to Start Implementation

Complete phases 1 through 4 before writing code:

1. **Phase 1 -- Intake**: `PROJECT_BRIEF.md` filled and reviewed
2. **Phase 2 -- Strategy**: `WEBSITE_CONSTITUTION.md`, `AUDIENCE_AND_INTENT.md`, `MESSAGING_SYSTEM.md` complete
3. **Phase 3 -- Structure**: `SITEMAP_AND_PAGE_ROLES.md`, `USER_FLOWS.md`, `CONTENT_MODEL.md` complete
4. **Phase 4 -- Design**: `VISUAL_GRAMMAR.md`, `COMPONENT_LIBRARY.md`, `WIREFRAME_NOTES.md` complete

Only after these are reviewed and approved should implementation tasks be added to `IMPLEMENTATION_BACKLOG.md`.

---

## How to Run a Launch Audit

```
/launch-audit
```

This will:
- Walk through every item in `LAUNCH_CHECKLIST.md`
- Verify content, accessibility, performance, SEO, and legal requirements
- Flag any incomplete items as blockers or warnings
- Produce a go/no-go recommendation
