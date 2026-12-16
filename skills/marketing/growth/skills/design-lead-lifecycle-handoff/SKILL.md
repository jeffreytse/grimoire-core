---
name: design-lead-lifecycle-handoff
description: Use when marketing and sales argue about lead quality, leads sit untouched for days after a demo request, nobody agrees what MQL, SQL, or opportunity means, rejected leads disappear instead of returning to nurture, or the CRM shows stages that reps skip or never update — and the team needs shared lifecycle definitions, a handoff service-level agreement, and recycle rules.
source: SiriusDecisions (Forrester) Demand Waterfall; James Oldroyd, Kristina McElheran & David Elkington, "The Short Life of Online Sales Leads" (Harvard Business Review, March 2011); Aaron Ross & Marylou Tyler, "Predictable Revenue" (2011); HubSpot and Salesforce documentation on lifecycle stages and lead status; coreyhaines31/marketingskills revops (MIT)
tags: [revops, lead-lifecycle, sales-marketing-alignment, lead-handoff, speed-to-lead, pipeline-hygiene]
related: [design-lead-scoring-model, apply-account-based-marketing, design-email-marketing-campaign, audit-marketing-funnel, design-customer-lifecycle-segmentation]
---

# Design Lead Lifecycle Handoff

Agree in writing what each lead and pipeline stage means, who owns it, how fast the next owner must act, and where rejected leads go — then enforce it with CRM automation and report conversion and speed at every handoff.

## Why This Is Best Practice

**Adopted by:** The SiriusDecisions Demand Waterfall made shared stage definitions (inquiry, MQL, SAL, SQL, opportunity) the standard language of B2B revenue teams; CRM and marketing-automation platforms build lifecycle stages and lead status into their data models; "Predictable Revenue" popularized specialized roles with explicit handoffs. HBR research on online sales leads found that firms responding within an hour were far more likely to qualify a lead than those responding later, yet many responded slowly or never.
**Impact:** Without definitions, every leak looks like the other team's fault. With them, you can see exactly where leads stall and fix it.
**Why best:** Definitions before automation prevents encoding disagreement into the CRM; SLAs make responsiveness measurable; recycle paths keep not-yet-ready leads from being thrown away.

Sources: SiriusDecisions/Forrester Demand Waterfall; Oldroyd, McElheran & Elkington, HBR (2011); Ross & Tyler, *Predictable Revenue* (2011); HubSpot and Salesforce lifecycle documentation; coreyhaines31/marketingskills revops (MIT)

## Steps

### 1. Map the current motion

Product-led, sales-led, or hybrid? Average deal size and cycle length? List every path a lead can take today (form, demo request, product signup, event, outbound) and who touches it.

### 2. Define stages with entry and exit criteria

For example: Subscriber → Lead → MQL (meets fit and engagement threshold, or hand-raise) → SAL (sales accepted, contact attempted) → SQL (qualified on agreed criteria such as need, authority, timing) → Opportunity → Customer. Write each definition as an observable rule, not a feeling. Treat explicit hand-raises (demo request, contact sales) as a fast lane straight to sales.

### 3. Assign ownership and the SLA for each handoff

- Marketing commits to a volume and quality of MQLs.
- Sales commits to first contact within an agreed window (hours for hand-raisers), a number of attempts over a set period, and an accept-or-reject decision with a reason.
Write it as a one-page agreement both leaders sign.

### 4. Route leads deterministically

Define routing by territory, segment, account ownership, and round-robin for the rest; existing account owners always get their accounts' leads. Make the routing reason visible on the record.

### 5. Build recycle and disqualification paths

Rejected or "not now" leads return to nurture with a reason code and a re-entry trigger; true disqualifications (student, competitor, spam) are closed with a reason. Nothing sits in a stage forever.

### 6. Enforce pipeline hygiene

Required fields per stage, alerts when deals sit beyond a multiple of the average stage duration, detection of skipped stages, and a reason for every close-date push.

### 7. Automate after agreement

Automate stage changes, rep notifications with lead context, task creation, and SLA breach alerts to managers — only once definitions are agreed.

### 8. Report every transition

Monthly: volume and conversion rate between each stage, time in stage, SLA compliance, rejection reasons, and recycle-to-reconvert rate. Review in a joint marketing–sales meeting and adjust thresholds together.

## Rules

- Every stage has a written, observable entry criterion and an owner.
- Hand-raisers skip scoring and go straight to sales.
- Every rejection carries a reason and a destination.
- Define first, automate second.
- One CRM record is the source of truth for stage and owner.

## Examples

**Demo requests ignored:** Demo requests waited an average of two days because they entered the same queue as webinar attendees. A fast lane with a one-hour SLA and manager alerts raised meetings booked from the same request volume.

**"Bad MQLs" dispute:** Sales rejected half of MQLs with no reason. Adding mandatory rejection codes showed most were students and small companies; marketing tightened the fit criterion and the rejection rate dropped.

## Common Mistakes

- **Automating before agreeing definitions.**
- **One queue for hand-raisers and content downloads.**
- **No SLA**, or an SLA nobody measures.
- **Black-hole rejections** with no recycle path.
- **Stage definitions that differ by team** or region.

## When NOT to Use

- Building the scoring model itself — use `design-lead-scoring-model`.
- Account-based programs for a named list — use `apply-account-based-marketing`.
- Pure self-serve products with no sales team.
