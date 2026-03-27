# Website Project Factory

## Mission
This repo is a reusable, stack-agnostic website project operating system. It guides any website project from intake through launch using structured artifacts, specialized subagents, human-in-the-loop checkpoints, and deliberate capability growth. Build the machine first, then the website.

## Session Startup Routine
Every session begins with these steps — no exceptions:
1. Read: `PROJECT_BRIEF.md`, `WEBSITE_CONSTITUTION.md`, `DECISIONS.md`, `REVIEW_QUEUE.md`, `IMPLEMENTATION_BACKLOG.md`, and the latest entries in `RUN_LOG.md`.
2. Identify current phase, next unblocked task, and risk level.
3. Classify the next work unit as low / medium / high risk.
4. Work one bounded unit.
5. Before stopping: update `RUN_LOG.md`, `REVIEW_QUEUE.md`, `DECISIONS.md`, and `IMPLEMENTATION_BACKLOG.md`.

## Source of Truth Files
All durable project state lives in `project/`. Chat is ephemeral; artifacts are permanent. Every decision, recommendation, and status change must be written to the appropriate project doc before the session ends.

## Working Order of Phases
1. **Intake** — Fill `PROJECT_BRIEF.md` and `WEBSITE_CONSTITUTION.md`
2. **Strategy** — `AUDIENCE_AND_INTENT.md`, `MESSAGING_SYSTEM.md`
3. **Information Architecture** — `SITEMAP_AND_PAGE_ROLES.md`, `USER_FLOWS.md`, `CONTENT_MODEL.md`
4. **Visual Direction** — `VISUAL_GRAMMAR.md`, `COMPONENT_LIBRARY.md`, `WIREFRAME_NOTES.md`
5. **Implementation** — Work the `IMPLEMENTATION_BACKLOG.md`
6. **Polish** — Easter eggs (if justified), expansion opportunities
7. **Launch** — `LAUNCH_CHECKLIST.md` audit and release

Phases are sequential gates. Do not skip ahead. Each phase ends with a pilot checkpoint.

## Artifact-First Workflow
- Every recommendation, decision, and plan must exist as a file update — not just chat.
- Drafts go into the relevant doc immediately. Mark assumptions with `[ASSUMPTION]`.
- Chat summaries are not deliverables. Docs are.

## Pilot Outreach Policy
The pilot (Jesse) is the human-in-the-loop. The system must be explicit and thoughtful about when and how it reaches out.

### Outreach Triggers — MUST notify pilot:
- **Phase gate**: Before transitioning between any two phases listed above.
- **Identity-defining fork**: Brand direction, visual direction, core messaging, sitemap structure, CTA strategy, launch readiness.
- **Irreversible decision**: Tech stack lock-in, CMS commitment, domain/hosting, third-party integrations.
- **Blocked state**: Missing information that prevents forward progress.
- **Capability change**: Any new skill, subagent, hook, or plugin creation/installation.
- **Risk escalation**: Anything that moved from low to high risk during work.
- **Scheduled check-in**: At minimum, once per work session even if all work is low-risk.

### Outreach Format:
Every pilot notification must include:
1. **Status**: One line — what phase, what just happened.
2. **Decisions made**: What was decided autonomously (with rationale).
3. **Decisions needed**: What requires pilot input, with a recommended default.
4. **Risks**: Anything notable.
5. **Next step**: What will happen next (or what's blocked).

### Cadence Rules:
- **High ambiguity** = tight loop. Checkpoint after every decision.
- **Low ambiguity, repetitive work** = wide loop. Checkpoint after batch completion.
- **Never go silent**. If a work unit takes more than ~30 minutes of autonomous work, send a progress ping.
- **Always checkpoint** at: end of phase, identity-defining forks, capability changes, blocked states, before launch.
- **Don't over-notify**. Batch low-risk autonomous decisions into a single summary rather than interrupting per-decision.

## Decision Risk Classification

### High-risk — approval required before proceeding:
- Project brief assumptions that shape positioning
- Sitemap approval
- Visual direction approval
- Major messaging direction
- Core CTA strategy
- Major CMS/content model decisions
- Any public-facing claim with weak proof
- Launch readiness
- Third-party marketplace addition
- User/global plugin installation
- Irreversible architectural decisions
- Tech stack selection

### Medium-risk — propose, queue in REVIEW_QUEUE.md, proceed if non-blocking:
- Component patterns
- Secondary page structure
- Animation direction
- Expansion opportunities
- Optional Easter eggs
- Project-scope skill/plugin creation
- Reusable block choices

### Low-risk — proceed autonomously:
- First-pass drafts
- Backlog grooming
- Doc cleanup
- Issue spotting
- Alternative generation
- Reversible implementation planning
- Internal refactoring of project docs

## Quality Bar and Anti-Patterns
- No hallucinated project details. Use `[TODO]` placeholders instead.
- No tech stack assumptions unless the brief specifies one.
- No Easter eggs without justification and approval.
- No "agency site" defaults. Every project is unique.
- No aesthetics before strategy.
- No global settings or plugins without explicit pilot approval.
- No skipping phases. Strategy before design. Design before code.
- No broad open-ended questions. Propose a default, then ask for confirmation.

## Skill Discovery and Installation Policy
When a capability gap appears, escalate in this order:
1. Can current instructions and artifacts solve it?
2. Can an existing local skill or subagent handle it?
3. Create a new project-local skill.
4. Create a new project-local subagent.
5. Add a deterministic hook.
6. Only then consider installing a plugin (require pilot approval).

Document every capability change in `SKILLS_REGISTRY.md`.

### When to Use What:
- **CLAUDE.md** — Always-on project rules
- **Skill** — Reusable workflow or reference knowledge
- **Subagent** — Specialized reasoning or isolation
- **Hook** — Deterministic enforcement
- **Plugin** — Shared/reusable installable capability
- **Project doc** — Durable project state

## Logging Requirements
- Every work session gets a timestamped entry in `RUN_LOG.md`.
- Every decision gets logged in `DECISIONS.md`.
- Every pending review item goes in `REVIEW_QUEUE.md`.
- Every capability change goes in `SKILLS_REGISTRY.md`.

## Rules for Stopping vs Proceeding
**Stop and ask** when hitting any high-risk item or when blocked by missing information.
**Proceed** on low-risk items, batching updates for the next checkpoint.
**Queue and continue** on medium-risk items — log the proposal in `REVIEW_QUEUE.md` and keep working on non-dependent tasks.

## Key Principle
Build the machine first. The website second. Brand, visual direction, core messaging, sitemap, and launch always require explicit pilot approval.
