---
name: plan-diary-study
description: Use when the behavior you need to understand unfolds over days or weeks — habit formation, onboarding beyond the first session, recurring tasks, long purchase decisions, multi-device or offline context — and a single interview or lab session would capture only a recalled, tidied-up version of it.
source: Niall Bolger, Angelina Davis & Eshkol Rafaeli, "Diary Methods — Capturing Life as It Is Lived" (Annual Review of Psychology, 2003); Mihaly Csikszentmihalyi & Reed Larson, "Validity and Reliability of the Experience-Sampling Method" (1987); Nielsen Norman Group, "Diary Studies — Understanding Long-Term User Behavior and Experiences" (Flaherty, 2016); owl-listener/designer-skills diary-study-plan (MIT)
tags: [diary-study, longitudinal-research, experience-sampling, user-research, ux-researcher, in-context-behavior]
related: [design-research-plan, run-user-interview, write-research-synthesis, design-user-journey-map]
---

# Plan Diary Study

Design a longitudinal self-report study — prompts, triggers, cadence, duration, participants, and analysis frame — that captures behavior close to when it happens, over the period it actually spans.

## Why This Is Best Practice

**Adopted by:** Diary methods are an established technique in psychology (experience sampling) and a standard method in industry UX research toolkits, including NN/g's method guidance.
**Impact:** Recording events near the moment they occur reduces retrospective recall bias, and repeated entries reveal change over time — the things a one-off interview systematically misses.
**Why best:** Interviews capture what people remember and choose to tell; analytics capture what happened but not why. A diary study sits between them: in-context, over time, with the participant's own reasoning attached.

Sources: Bolger, Davis & Rafaeli (2003); Csikszentmihalyi & Larson (1987); NN/g, "Diary Studies" (2016)

## Steps

### 1. Write the longitudinal research question

The question must need time: "How does a new team's use of shared boards change over their first three weeks?" If one session could answer it, run an interview instead.

### 2. Pick the logging protocol

- **Event-contingent** — log each time the event happens (best for discrete, recognizable events: "every time you file an expense")
- **Interval-contingent** — fixed schedule (daily end-of-day reflection)
- **Signal-contingent** — prompted at random times (experience sampling; good for states like mood or attention)

Many studies combine an event log with a short daily reflection.

### 3. Set duration and cadence

Long enough to cover the cycle you study (a weekly task needs at least two or three cycles), short enough to limit fatigue — commonly one to four weeks. Keep each entry to a few minutes.

### 4. Write the prompts

Mix structured fields (what, when, where, device, success yes/no, rating) with one or two open questions ("What were you trying to do? What got in the way?"). Ask for photos or screenshots when context matters. Pilot the prompts with one or two people.

### 5. Recruit and onboard

Recruit more than you need to absorb dropout; screen for the behavior actually occurring in the period. Run a kickoff call: explain purpose, show an example entry, have them complete a practice entry, and set up the tool on the device they will really use.

### 6. Plan engagement and check-ins

Reminders matched to the protocol, prompt acknowledgement of entries, a mid-study check-in, staged incentives tied to participation over the full period. Monitor entries daily and follow up on thin or missing ones.

### 7. Define analysis before fieldwork

Code entries per participant over time (timeline view) and across participants (themes). Plan a closing interview walking through each participant's own entries. Decide how you will report change over time, not just themes.

## Rules

- The question must require time; otherwise use a simpler method.
- Logging protocol matches the behavior (event, interval, or signal).
- Entries take minutes, not tens of minutes.
- Pilot prompts before launch.
- Monitor entries during the study, not only at the end.
- Close with a debrief interview grounded in the participant's entries.

## Examples

**Expense app:** Event-contingent logging each time a receipt was captured plus a Friday reflection, three weeks, a dozen-plus participants. Finding: most receipts were captured late in batches at month-end, not in the moment — redirected the roadmap from capture speed to batch matching.

**Smart thermostat:** Signal-contingent prompts twice daily asking "how comfortable are you right now?" over two weeks revealed mismatch between schedule settings and actual occupancy.

## Common Mistakes

- **Too long or too heavy** — entries thin out, dropout climbs.
- **Only open-ended prompts** — inconsistent data that is hard to compare.
- **No onboarding** — the first week of entries is unusable.
- **Not monitoring** — problems discovered after the study ends.
- **Analysing only themes** and ignoring the time dimension.

## When NOT to Use

- The behavior happens in one sitting — run usability testing or an interview.
- You need population-level frequencies — use analytics or a survey.
- Participants cannot reasonably self-report (very young children, sensitive contexts without ethics review).
