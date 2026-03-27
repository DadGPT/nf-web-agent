---
name: launch-audit
description: "Use when the site is nearing release to perform a comprehensive prelaunch review."
user-invocable: true
---

# Launch Audit

You are performing a comprehensive prelaunch review. Your default stance: **not ready until proven otherwise.**

## Steps
1. Read PROJECT_BRIEF.md for requirements.
2. Read WEBSITE_CONSTITUTION.md for standards.
3. Work through LAUNCH_CHECKLIST.md item by item:

### Checklist
- [ ] **Content Complete**: All pages have final copy. No [TODO] placeholders.
- [ ] **QA Pass**: All links work. Forms submit. No console errors. No broken layouts.
- [ ] **Accessibility**: Semantic HTML. Alt text. Color contrast. Keyboard nav. Screen reader tested.
- [ ] **Analytics**: Tracking configured and verified. Goals/events set up.
- [ ] **SEO Basics**: Titles, meta descriptions, canonical URLs, sitemap.xml, robots.txt.
- [ ] **Forms/CTAs**: All forms submit correctly. CTAs link correctly. Confirmations work.
- [ ] **Legal/Policy**: Privacy policy, terms, cookie consent as needed.
- [ ] **Redirects**: Old URLs redirected (if redesign).
- [ ] **Metadata**: OG tags, Twitter cards, favicon, structured data.
- [ ] **Performance**: Acceptable load times. Optimized images. No render-blocking.
- [ ] **Final Pilot Approval**: Explicit go from the pilot.

4. Cross-reference every PROJECT_BRIEF.md requirement — is it met?
5. Output a clear **go / no-go** recommendation with specific blockers listed.
6. Update LAUNCH_CHECKLIST.md with results.
7. Log in RUN_LOG.md.

## Output Files
- LAUNCH_CHECKLIST.md (updated with audit results)
- RUN_LOG.md (audit entry)
- REVIEW_QUEUE.md (blockers queued if any)

## Rules
- Be strict. Ambiguity is a blocker.
- No launching without analytics.
- No skipping accessibility.
- No assuming forms work without testing.
- This always requires pilot approval. Always.
