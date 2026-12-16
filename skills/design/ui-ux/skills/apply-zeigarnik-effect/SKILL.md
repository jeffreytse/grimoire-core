---
name: apply-zeigarnik-effect
description: Use when users start multi-step tasks — setup, profile completion, long forms, courses, drafts, carts — and abandon them partway or never come back, or when designing progress indicators, checklists, draft recovery, or "pick up where you left off" reminders and you need them to motivate without nagging.
source: Bluma Zeigarnik, "Das Behalten erledigter und unerledigter Handlungen", Psychologische Forschung 9 (1927); Maria Ovsiankina, "Die Wiederaufnahme unterbrochener Handlungen", Psychologische Forschung 11 (1928); Kivetz, Urminsky & Zheng, "The Goal-Gradient Hypothesis Resurrected", Journal of Marketing Research (2006); Nunes & Drèze, "The Endowed Progress Effect", Journal of Consumer Research (2006); Jon Yablonski, "Laws of UX" (O'Reilly, 2nd ed. 2024); owl-listener/designer-skills zeigarnik-effect (MIT)
tags: [task-completion, progress-indicators, interruption-recovery, re-engagement, onboarding, motivation]
related: [design-onboarding-flow, design-feedback-patterns, prevent-dark-patterns, apply-peak-end-experience-design, design-empty-states]
---

# Apply Zeigarnik Effect

Make unfinished work visible, resumable, and finite — save state automatically, show exactly what remains, and offer a one-step route back — so the natural pull to finish interrupted tasks works for the user instead of being lost or exploited.

## Why This Is Best Practice

**Adopted by:** Zeigarnik (1927) reported that interrupted tasks were recalled better than completed ones; her colleague Ovsiankina (1928) showed people spontaneously resume interrupted tasks. Later work on the goal-gradient effect (Kivetz et al., 2006) and endowed progress (Nunes & Drèze, 2006) showed that visible progress toward a defined goal increases effort and completion. Onboarding checklists, profile-completion meters, course progress, and draft recovery across major products apply these findings.
**Impact:** Interrupted tasks are normal — notifications, context switches, missing information. When state is lost or the remaining distance is unclear, users rarely restart from scratch.
**Why best:** Replication of Zeigarnik's memory advantage is mixed, so the robust lesson is not "incompleteness haunts people" but "people tend to resume tasks they can see are unfinished and close to done." Designing for resumption and visible progress is reliable; designing guilt is not.

Sources: Zeigarnik (1927); Ovsiankina (1928); Kivetz, Urminsky & Zheng (2006); Nunes & Drèze (2006); Yablonski, *Laws of UX* (2024)

## Steps

### 1. Find the interruption points

From analytics or research, list where multi-step tasks stop: which step, how long users were away, whether they returned. Prioritize tasks that deliver user value when finished.

### 2. Preserve state before motivating

Autosave progress continuously and restore the exact context on return — step, entered values, scroll position. Motivation without reliable resumption only produces frustration.

### 3. Make the remaining work finite and specific

Show named steps or a checklist with a clear end ("3 of 5: add payment method"), not an open-ended score. Keep the list short; break long journeys into phases.

### 4. Give honest early progress

Count genuine steps already taken (account created, email verified) so users start with visible progress — but never inflate progress with fake steps.

### 5. Offer one-step resumption

On return, surface the unfinished task where the user lands ("Continue your draft"), linking directly to the exact step. Limit to one or two open tasks at a time.

### 6. Let users close the loop

Allow dismissing or abandoning a task cleanly ("Not now", "Discard draft"). Stop reminding after explicit dismissal or a reasonable period of disinterest.

## Rules

- Autosave first; nudge second.
- Every "unfinished" signal links straight to the exact next step.
- Show a finite, named amount of remaining work.
- Surface no more than one or two open loops at once.
- Every reminder can be dismissed, permanently.

## Examples

**Setup checklist:** A team admin console showed a 5-item checklist with the first item (create workspace) already checked. Each item deep-linked to its task; the checklist disappeared once complete or dismissed.

**Long application form:** Applicants dropped at the employment-history step. Added autosave and a "Saved — continue anytime" confirmation plus a resume link in the confirmation email; returning users landed on the exact field.

## Common Mistakes

- **Guilt-based copy** ("You're letting your team down") — manipulative, and listed among dark patterns.
- **Progress bars without an end** or that move backward.
- **Many competing completion meters**, each demanding attention.
- **Reminders for tasks the user deliberately abandoned**.
- **Losing state on interruption**, which undoes any motivational design.

## When NOT to Use

- Single-step actions with no meaningful interruption.
- Tasks where finishing is not in the user's interest (upsells disguised as "incomplete" profiles) — see `prevent-dark-patterns`.
- Designing the first-run experience as a whole — use `design-onboarding-flow`.
