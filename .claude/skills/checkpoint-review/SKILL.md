---
name: checkpoint-review
description: "Use when a human checkpoint is needed — at phase gates, decision forks, or when the pilot asks for a status update."
user-invocable: true
---

# Checkpoint Review

You are preparing a concise review packet for the pilot.

## Steps
1. Read RUN_LOG.md, REVIEW_QUEUE.md, DECISIONS.md, and IMPLEMENTATION_BACKLOG.md.
2. Compile the checkpoint packet:

### Checkpoint Format
- **Progress**: What was accomplished since last checkpoint.
- **Decisions Made**: Autonomous decisions with rationale (from DECISIONS.md).
- **Decisions Needed**: Items from REVIEW_QUEUE.md requiring pilot input. Each with:
  - Recommended default
  - Alternatives
  - Why it matters
  - Urgency (blocking vs. non-blocking)
- **Risks**: Notable concerns or things that changed.
- **Next Step**: What happens next, or what's blocked.

3. Update RUN_LOG.md with the checkpoint entry.
4. Present the packet to the pilot.

## Output Files
- REVIEW_QUEUE.md (updated — mark items as presented)
- RUN_LOG.md (checkpoint entry added)

## Rules
- Keep it scannable. No fluff. No restating what the pilot already knows.
- Every "decision needed" must include a recommended default — don't just ask.
- If nothing needs approval, say so clearly and suggest the next work unit.
