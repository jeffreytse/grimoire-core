---
name: write-progress-plans-problems-update
description: Use when a team owes leadership or neighboring teams a recurring (usually weekly) status update and the current updates are long activity logs, take minutes to read, bury blockers at the bottom, or vary in shape every week so readers can't scan them.
source: Progress-Plans-Problems (PPP) status reporting method, popularized by team-reporting tools such as Weekdone; US Army Regulation 25-50, "Preparing and Managing Correspondence" — bottom line up front; Barbara Minto, "The Pyramid Principle" (1987); Andrew Grove, "High Output Management" (1983) — reports as a discipline; anthropics/skills internal-comms (Apache-2.0)
tags: [status-update, weekly-update, ppp, internal-communication, stakeholder-updates, team-reporting, leadership-updates]
related: [apply-pyramid-principle, apply-narrative-memo-discipline, run-operational-review, design-kpi-dashboard, apply-distributed-team-practices, write-internal-newsletter]
---

# Write Progress Plans Problems Update

Report a team's week in three fixed, one-to-three-sentence sections — Progress (what shipped), Plans (what's next), Problems (what's blocking) — so an executive with limited context can read it in under a minute and spot where help is needed.

## Why This Is Best Practice

**Adopted by:** The PPP format is a long-standing team-reporting method used by many technology companies and built into status tools; it applies the military BLUF rule and Minto's pyramid (conclusion first) to recurring updates. Anthropic's internal-comms skill uses the 3P format for team updates to leadership.
**Impact:** A fixed shape makes many teams' updates scannable side by side; a mandatory Problems section surfaces blockers weekly instead of at the deadline. Grove noted that writing the report is itself valuable because it forces the writer to decide what mattered.
**Why best:** Free-form updates drift toward activity lists ("met with X, worked on Y") that don't say what changed or what's stuck. Three bounded sections force prioritization and outcome language.

Sources: PPP method (Weekdone and others); AR 25-50 (BLUF); Minto (1987); Grove (1983); anthropics/skills internal-comms

## Steps

### 1. Fix scope

Confirm team name and period — typically Progress and Problems cover the past week, Plans the coming week. Altitude scales with team size: a squad reports "shipped CSV export"; the whole company reports "closed 10 enterprise deals."

### 2. Gather evidence, not memory

Pull from where work is recorded: merged PRs, closed tickets, launch announcements, high-engagement team threads, key meeting notes, metric dashboards. If you lack access, ask the team owner for the 3–5 things that mattered.

### 3. Write Progress as outcomes

Things shipped, milestones hit, measurable movement. Use numbers where they exist ("p95 checkout latency 820→410 ms"). Not activities.

### 4. Write Plans as priorities

The top one to three commitments for next period — what the team will be judged on, not every task.

### 5. Write Problems honestly

Anything slowing the team: staffing gaps, dependencies, bugs, slipped deals, decisions needed. Name the ask and the owner when someone outside the team can help. "None" is allowed only if true.

### 6. Format strictly

```
[emoji] [Team] ([dates])
Progress: [1–3 sentences]
Plans: [1–3 sentences]
Problems: [1–3 sentences]
```

Keep the same shape every week. Matter-of-fact tone; no preamble, no sign-off.

### 7. Read-time check

Read it aloud: under 30–60 seconds? Could someone outside the team act on the Problems line? Cut anything that only insiders understand.

## Rules

- Three sections, always, in this order.
- One to three sentences each.
- Outcomes and numbers over activities.
- Problems state the blocker and the ask.
- Same format every period so updates compare.

## Examples

**Before:** "This week the team had a productive sprint. We held design reviews, worked on the export feature, fixed some bugs, and met with the data team about the pipeline. Next week we'll continue on export. Some delays due to on-call."

**After:**
🚚 Logistics Platform (Mar 3–7)
Progress: Shipped CSV export to all customers; 1,240 exports in the first 3 days. Fixed the duplicate-shipment bug (0 recurrences since Tuesday).
Plans: Start carrier-rate caching to cut quote latency below 300 ms; finish SOC 2 evidence for the audit on Mar 21.
Problems: Rate caching blocked on read access to the pricing DB — need approval from Data Platform (ask: @data-lead by Wed).

## Common Mistakes

- **Activity logs** instead of outcomes.
- **Empty or softened Problems** — blockers surface too late.
- **Plans listing every ticket** rather than priorities.
- **Changing the format** week to week.
- **Insider jargon** readers outside the team can't parse.

## When NOT to Use

- Incident communication during an outage — use incident-response comms (`design-incident-response`).
- Company-wide news roundups — use `write-internal-newsletter`.
- Deep quarterly reviews — use `run-operational-review` or a narrative memo.
