# Hooks Guide

> Hooks should only be configured after environment details are known. This document describes recommended hooks to consider for a website project factory.

---

## Notification Hooks

**Purpose:** Ping the pilot (project owner) on phase transitions so they can review before the system proceeds.

- **Phase transition notifications** -- When the system completes a phase and is ready for checkpoint review, notify the pilot via their preferred channel.
- **Decision logging alerts** -- When a significant decision is added to `DECISIONS.md`, alert the pilot if it is marked as approval-gated.
- **Blocking item alerts** -- When a new blocking item is added to `REVIEW_QUEUE.md`, notify immediately.

**Safety:** Safe to enable. These are read-only notifications with no side effects.

---

## Protected-File Hooks

**Purpose:** Prevent accidental overwrites of foundational documents that should only change deliberately.

Recommended protected files:
- `WEBSITE_CONSTITUTION.md` -- Should only change via explicit decision
- `PROJECT_BRIEF.md` -- Should only change if scope changes are approved
- `DECISIONS.md` -- Append-only; existing rows should not be modified

**Implementation:** A pre-commit or pre-write hook that warns or blocks when these files are modified, requiring explicit confirmation.

**Safety:** Safe to enable. Worst case is a false positive that requires manual override.

---

## Optional Lint / Format Hooks

**Purpose:** Keep project documents consistent and well-formed.

- **Markdown lint** -- Ensure all `.md` files in `project/` follow consistent formatting
- **TODO scanner** -- On checkpoint, scan for remaining `[TODO]` markers and report count per file
- **Table validation** -- Verify that markdown tables in structured documents have consistent column counts

**Safety:** Safe to enable. These are non-destructive validation checks.

---

## Hooks to Approach with Caution

- **Auto-commit hooks** -- Do not enable automatic commits without pilot awareness. The project factory should commit only when instructed.
- **Auto-push hooks** -- Same caution as auto-commit. Pushing should be deliberate.
- **File-generation hooks** -- Hooks that auto-generate files based on triggers can cause unexpected scaffolding. Prefer explicit skill invocation.

---

## When to Configure

1. After the deployment environment is known (Vercel, Render, etc.)
2. After the pilot's notification preferences are established
3. After the first project is loaded and Phase 1 is underway

Do not configure hooks speculatively. Wait for real project context.
