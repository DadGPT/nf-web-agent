# Skills Registry

| Name | Type | Purpose | Scope | Source | Invocation | Dependencies | Why It Exists | Rollback Notes |
|------|------|---------|-------|--------|------------|--------------|---------------|----------------|
| project-intake | skill | Parse rough briefs into structured PROJECT_BRIEF.md and WEBSITE_CONSTITUTION.md | project | bootstrap | `/project-intake` | None | Entry point for every new website project | Delete `.claude/skills/project-intake.md` |
| skill-scout | skill | Evaluate capability gaps and recommend lowest-complexity solution | project | bootstrap | `/skill-scout` | None | Governance for capability growth | Delete `.claude/skills/skill-scout.md` |
| sitemap-plan | skill | Define/revise site architecture and page roles | project | bootstrap | `/sitemap-plan` | PROJECT_BRIEF.md filled | Core IA workflow | Delete `.claude/skills/sitemap-plan.md` |
| content-model | skill | Define structured content entities and reusable blocks | project | bootstrap | `/content-model` | SITEMAP filled | Content structure for CMS/editorial | Delete `.claude/skills/content-model.md` |
| messaging-system | skill | Build messaging hierarchy, headlines, CTAs, objection handling | project | bootstrap | `/messaging-system` | AUDIENCE_AND_INTENT filled | Core copy architecture | Delete `.claude/skills/messaging-system.md` |
| visual-grammar | skill | Define design language, motion, interaction boundaries | project | bootstrap | `/visual-grammar` | MESSAGING_SYSTEM filled | Visual direction before implementation | Delete `.claude/skills/visual-grammar.md` |
| wireframe-flow | skill | Plan page rhythm and section structure | project | bootstrap | `/wireframe-flow` | VISUAL_GRAMMAR filled | Bridge between design and implementation | Delete `.claude/skills/wireframe-flow.md` |
| easter-eggs | skill | Evaluate and propose tasteful delight mechanisms | project | bootstrap | `/easter-eggs` | WEBSITE_CONSTITUTION filled | Optional delight, justified only | Delete `.claude/skills/easter-eggs.md` |
| expansion-opportunities | skill | Map post-launch growth opportunities | project | bootstrap | `/expansion-opportunities` | PROJECT_BRIEF filled | Future planning without scope creep | Delete `.claude/skills/expansion-opportunities.md` |
| checkpoint-review | skill | Prepare concise human checkpoint packets | project | bootstrap | `/checkpoint-review` | None | Pilot outreach at phase gates | Delete `.claude/skills/checkpoint-review.md` |
| launch-audit | skill | Comprehensive prelaunch review | project | bootstrap | `/launch-audit` | Implementation complete | Final quality gate before go-live | Delete `.claude/skills/launch-audit.md` |
| website-orchestrator | subagent | Main conductor — steers phases, manages cadence, routes work | project | bootstrap | Default agent | All project docs | Central coordination | Delete `.claude/agents/website-orchestrator.md` |
| website-strategist | subagent | Clarifies objectives, audience, positioning, proof strategy | project | bootstrap | Auto-delegated | PROJECT_BRIEF | Strategy sharpening | Delete `.claude/agents/website-strategist.md` |
| website-information-architect | subagent | Creates sitemap, flows, content structure | project | bootstrap | Auto-delegated | Strategy docs | IA specialization | Delete `.claude/agents/website-information-architect.md` |
| website-copy-architect | subagent | Builds messaging hierarchy and copy systems | project | bootstrap | Auto-delegated | AUDIENCE_AND_INTENT | Copy architecture | Delete `.claude/agents/website-copy-architect.md` |
| website-experience-critic | subagent | Critiques UX, visual coherence, genericness | project | bootstrap | Auto-delegated | Visual/wireframe docs | Quality critique | Delete `.claude/agents/website-experience-critic.md` |
| website-launch-auditor | subagent | Prelaunch completeness and readiness review | project | bootstrap | Auto-delegated | Implementation done | Launch quality gate | Delete `.claude/agents/website-launch-auditor.md` |
