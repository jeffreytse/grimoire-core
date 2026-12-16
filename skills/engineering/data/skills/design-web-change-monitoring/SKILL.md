---
name: design-web-change-monitoring
description: Use when someone wants to be alerted when third-party web content changes — a competitor's pricing page, a regulator's notice list, job postings, docs, status pages, or new search results on a topic — and repeated manual checks or one-off scrapes are producing missed changes or noisy false alarms.
source: Manning, Raghavan & Schütze, "Introduction to Information Retrieval" (2008) — precision and recall; IETF RFC 9110 HTTP Semantics (ETag, conditional requests); RFC 6902 JSON Patch (field-level diffs); Google SRE, "Site Reliability Engineering" (2016) — actionable alerting; firecrawl/skills firecrawl-monitor and its goals and json-tracking references (ISC)
tags: [change-detection, web-monitoring, alerting, diffing, competitive-intelligence, precision-recall]
related: [apply-responsible-web-scraping, design-web-structured-extraction, design-competitor-change-tracking, design-application-observability]
---

# Design Web Change Monitoring

Turn "tell me when it changes" into an explicit goal, pick the target mode, diff the fields that matter rather than the whole page, tune recall and precision separately, and smoke-test the monitor before trusting it.

## Why This Is Best Practice

**Adopted by:** Change-tracking services, search-engine recrawl schedulers, and competitive-intelligence teams all diff stored snapshots rather than re-reading pages by hand; the SRE principle that every alert must be actionable applies equally to content alerts.
**Impact:** A monitor checks on a schedule and records history, so changes are caught with timestamps and evidence; field-level diffs ("Pro plan $19 → $24") are directly actionable where a raw page diff of timestamps and ad slots is not.
**Why best:** Ad-hoc re-scraping forgets the previous state, cannot say what changed, and either misses changes or floods people with cosmetic noise until alerts are ignored.

Sources: Manning et al. (2008); RFC 9110; RFC 6902; Beyer et al., *Site Reliability Engineering* (2016); firecrawl/skills

## Steps

### 1. Write the goal as an alert condition

Convert the request into one to three sentences that start "Alert when ...". Restate the user's scope (top 10, a region, a role type, a price). Add an "Ignore ..." sentence only for exclusions specific to this intent.

| Request | Goal |
|---------|------|
| "pricing changes" | Alert when prices, plan names, billing periods, tiers, limits, or included features change. Ignore marketing copy. |
| "new engineering roles" | Alert when an engineering role is added or removed. Ignore other company-page updates. |
| "track this page" | Alert when substantive visible content changes. |

### 2. Pick the target mode

| Watching | Mode |
|----------|------|
| One known URL | Single page |
| A known list of URLs | URL batch |
| Every page in a section | Scoped crawl, diffed per page |
| The web for new items on a topic | Recurring search plus a goal; alert only on results not seen before |

### 3. Choose text diff or field diff

Use a text diff for prose (policies, docs). When the user cares about specific values, extract a schema each check (see `design-web-structured-extraction`) and diff keyed fields: `plans[1].price: "$19" → "$24"`. Field diffs ignore layout churn and feed straight into messages and dashboards.

### 4. Tune recall and precision separately

For search-based monitors, **queries control recall** (what gets retrieved) and **the goal controls precision** (what alerts). Write queries as keywords, not sentences; one query per distinct subject; restrict domains with filters rather than stuffing queries. If off-goal results dominate, tighten queries. If nothing appears for long stretches, widen queries or the recency window. If users dismiss alerts, sharpen the goal.

### 5. Suppress generic noise mechanically

Strip timestamps, session IDs, cache-busters, tracking parameters, rotating ads, and counters before diffing, so the goal only has to express intent-specific exclusions.

### 6. Set schedule and retention to the decision speed

Check as often as someone would act — hourly for a launch-day price watch, daily for job posts, weekly for policy pages. Keep enough snapshot history to explain each change; shorten retention for high-frequency checks.

### 7. Label every check outcome

Classify each page per check as `same`, `new`, `changed`, `removed`, or `error`. Report `error` separately — a fetch failure is not "no change", and a removed page is a change.

### 8. Smoke-test, then route alerts

Trigger a check immediately after creation; confirm target, extracted fields, and notification delivery. Each alert carries the diff, URL, and check time. On rate limits, back off once and report rather than retrying in a loop. Pause monitors that are temporarily unneeded; delete ones that are finished.

## Rules

- Goal first, phrased as "Alert when ..."; exclusions only when intent-specific.
- One monitor instead of repeated one-off scrapes.
- Field diffs for values, text diffs for prose.
- Queries tune recall; the goal tunes precision.
- Errors and removals are reported, never folded into "same".
- Every alert includes evidence: before, after, URL, time.
- Smoke-test every new monitor.

## Examples

**Competitor pricing:** Daily monitor on three pricing pages, JSON field mode extracting plan name, price, billing period, and feature list. Alert reads: "Acme Pro annual price $490 → $540 (pricing page, checked 09:00 UTC)". Cookie-banner text changes no longer alert.

**Regulatory watch:** Search monitor with queries `"FDA warning letter" <company>` and `<company> recall`, seven-day window, goal "Alert when a regulator issues a warning letter, recall, or enforcement action naming the company. Ignore opinion articles." Most checks return zero new results; the first real alert arrives with the source link.

## Common Mistakes

- **Diffing whole-page markdown for a price watch** — every timestamp becomes an alert.
- **Vague goals** ("monitor this") on noisy pages — alert fatigue.
- **Many narrow queries** splitting the result budget without adding coverage.
- **Treating fetch errors as no change.**
- **Never test-firing the monitor** — first real change goes nowhere.
- **Polling minutes apart for a decision made weekly.**

## When NOT to Use

- A one-time snapshot or comparison — fetch once (see `apply-responsible-web-scraping`).
- Monitoring your own services' health — use `design-application-observability`.
- Deciding what competitive signals matter — use `design-competitor-change-tracking`, then implement them here.
