---
name: design-event-tracking-plan
description: Use when setting up or cleaning up product and marketing analytics — deciding which events and properties to track, naming them consistently, defining UTM conventions, or fixing a setup where event names are inconsistent, dashboards disagree, the same source appears under several spellings, or nobody trusts the numbers enough to make decisions.
source: Segment (Twilio), "Analytics Academy" and Tracking Plan documentation (object–action naming); Google Analytics 4 documentation (recommended events, event parameters, campaign URL builder, PII policy); Amplitude and Mixpanel taxonomy guides; Avinash Kaushik, "Web Analytics 2.0" (2009); coreyhaines31/marketingskills analytics (MIT)
tags: [tracking-plan, event-taxonomy, product-analytics, utm-parameters, data-governance, instrumentation]
related: [design-marketing-attribution-model, audit-ad-conversion-tracking, audit-marketing-funnel, design-north-star-metric, design-kpi-dashboard]
---

# Design Event Tracking Plan

Start from the decisions the data must support, derive a small set of events and properties from them, name everything with one consistent convention, document it in a shared tracking plan, and validate implementation before trusting any report.

## Why This Is Best Practice

**Adopted by:** Customer-data and analytics vendors (Segment, Amplitude, Mixpanel) all recommend a written tracking plan and a consistent object–action naming convention; GA4 provides recommended event names and requires that no personally identifiable information be sent. Kaushik's "Web Analytics 2.0" popularized tying measurement to business questions rather than collecting everything.
**Impact:** A clean taxonomy lets anyone answer funnel and retention questions without an analyst decoding events; an ad-hoc one produces duplicate events, split traffic sources, and dashboards that contradict each other.
**Why best:** "Track everything" creates noise and privacy risk; "track what we need to decide" stays small, trustworthy, and cheap to maintain.

Sources: Segment Analytics Academy and tracking-plan docs; GA4 documentation; Amplitude and Mixpanel taxonomy guides; Kaushik, *Web Analytics 2.0* (2009); coreyhaines31/marketingskills analytics (MIT)

## Steps

### 1. List the decisions and questions

Write 5–15 questions the business must answer ("Which channels bring users who activate?", "Where do trials drop before first project?"). Each event must serve at least one question.

### 2. Map the journey and key events

Identify the steps from first visit to value to revenue: page/screen views, signup started and completed, key activation actions, purchase or upgrade, cancellation. Prefer the platform's recommended event names where they fit.

### 3. Adopt one naming convention

Object–action in one consistent case, for example `project_created`, `invite_sent`, `checkout_completed` (or Title Case "Project Created" — pick one). Past tense for completed actions. No synonyms for the same thing (`signup` vs `register`).

### 4. Define properties

For each event, list properties with name, type, allowed values, and example (`plan: "pro" | "team"`). Define global properties once (user ID, account ID, platform, app version). Never put emails, names, phone numbers, or other personal data in event properties or URLs sent to analytics tools.

### 5. Set UTM conventions

Lowercase everything, one separator (hyphens), one spelling per source (`linkedin`, never also `LinkedIn` or `li`), a controlled list of mediums, campaign names that roll up (`2026-q1-launch`), and one link per placement. Keep allowed values in a shared sheet or link builder. Add a custom channel grouping for mediums the default grouping does not recognize.

### 6. Write the tracking plan

A shared document or schema registry listing every event: name, description, trigger (exactly when it fires), properties, platforms, owner, and status. Changes go through review like code.

### 7. Implement and validate

Instrument through a data layer or SDK, not scattered snippets. Validate in debug views before release: each event fires exactly once at the right moment, with correct properties. Add automated schema checks where your tooling supports them.

### 8. Govern over time

Audit quarterly: remove unused events, fix drift, and update the plan. Compare like with like — same date ranges, time zones, and completed observation windows — before drawing conclusions.

## Rules

- Every event answers a documented question.
- One naming convention, enforced in review.
- No personal data in events, properties, or UTMs.
- The tracking plan is the source of truth; implementation follows it.
- Validate before trusting; findings are observations, causes are hypotheses.

## Examples

**SaaS with 400 events:** Events like `click_btn_2` and duplicates across web and mobile made funnels impossible. The team defined 35 events from 12 business questions, renamed with object–action, deprecated the rest, and rebuilt dashboards everyone used.

**Split traffic sources:** "Facebook", "facebook", and "fb" appeared as three sources. A shared UTM builder with allowed values and a lowercase rule fixed future data, and a channel grouping mapped historical variants.

## Common Mistakes

- **Tracking everything** and analyzing nothing.
- **Inconsistent names** across platforms and teams.
- **PII in URLs or properties.**
- **Undocumented triggers** — nobody knows when an event fires.
- **Comparing incomplete periods** and reading noise as change.

## When NOT to Use

- Sending conversions to ad platforms and proving they arrive — use `audit-ad-conversion-tracking`.
- Choosing how to credit channels — use `design-marketing-attribution-model`.
- Choosing the one metric to steer by — use `design-north-star-metric`.
