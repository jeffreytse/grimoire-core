---
name: design-operational-checklist
description: Use when a recurring critical procedure — a launch, handover, deployment, month-end close, onboarding, travel prep, or safety step — keeps failing because people forget steps under pressure or skip them from habit, and you need a short checklist that catches the critical omissions.
source: Atul Gawande, "The Checklist Manifesto" (2009); Alex Haynes et al., "A Surgical Safety Checklist to Reduce Morbidity and Mortality in a Global Population," New England Journal of Medicine (2009); Asaf Degani & Earl Wiener, "Human Factors of Flight-Deck Checklists — The Normal Checklist," NASA Contractor Report 177549 (1990); Peter Pronovost et al., NEJM (2006)
tags: [checklists, error-prevention, procedures, human-factors, quality, operations]
related: [design-sop, audit-single-points-of-failure, apply-pdca, run-after-action-review, plan-production-launch]
---

# Design Operational Checklist

Write a short checklist of the critical, commonly missed steps for a recurring procedure, choose read-do or do-confirm format, attach it to a clear pause point, test it with users, and revise it after each failure.

## Why This Is Best Practice

**Adopted by:** Aviation has used checklists since the 1930s (after the Boeing B-17 prototype crash); the WHO Surgical Safety Checklist is used in hospitals worldwide. Pronovost's ICU checklist was adopted across Michigan hospitals. Gawande's *Checklist Manifesto* spread the practice to construction, finance, and software.
**Impact:** Haynes et al. (2009) found the WHO checklist reduced major complications from 11% to 7% and deaths from 1.5% to 0.8% across eight hospitals. Pronovost et al. (2006) reported a 66% reduction in catheter-related bloodstream infections. Degani & Wiener's NASA study set design principles: short, at natural pause points, for critical items.
**Why best:** The alternatives — relying on memory and expertise, or long manuals — fail under stress and routine. A short, well-designed checklist catches the few critical errors experts still make.

Sources: Gawande (2009); Haynes et al., NEJM 360 (2009); Pronovost et al., NEJM 355 (2006); Degani & Wiener, NASA CR-177549 (1990)

## Steps

### 1. Choose the procedure and its failures

Pick a recurring procedure where omissions cause real harm. Gather past failures and near misses.

### 2. Select only critical items

Include steps that are critical and easily missed — not every step. Aim for 5–9 items per pause point.

### 3. Pick the format

- **Read-do:** follow each item as you read it (unfamiliar or rare tasks).
- **Do-confirm:** do the work from memory, then pause and confirm (experienced teams).

### 4. Define pause points and who reads

Attach to natural pauses: "before deploy," "before leaving for the airport." Name who reads it aloud or checks it.

### 5. Write clearly and test

Simple wording, one action per line, fits on one page. Test in real use, time it (ideally under 60–90 seconds), and fix confusion.

### 6. Revise after incidents

After a failure or near miss, ask whether an item would have caught it (`run-after-action-review`). Remove items that never matter.

## Rules

- Short: critical, easily missed items only.
- Tied to a specific pause point.
- Clear format (read-do or do-confirm).
- Tested with real users before rollout.
- Updated after failures; pruned regularly.

## Examples

**Software deployment do-confirm checklist (before deploy):**
- [ ] Migration tested on staging copy
- [ ] Rollback command verified
- [ ] Feature flag default OFF
- [ ] On-call engineer informed
- [ ] Monitoring dashboard open

Deployment incidents from forgotten rollbacks drop to zero over the next quarter.

**Travel:** Passport, visa, charger, medication, insurance details — checked at the door.

## Common Mistakes

- **Too long:** people skip it.
- **Obvious items:** "turn on computer."
- **No pause point:** checklist never used.
- **Ticking without checking:** box-checking theater.
- **Never revised:** stale items.

## When NOT to Use

- Novel, creative work where steps aren't predictable.
- Full procedure documentation — use `design-sop`.
- Situations needing judgment rather than verification.
