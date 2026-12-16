---
name: plan-web-analytics-migration
description: Use when replacing or consolidating a website's analytics tool — moving off Universal Analytics, GA4, Plausible, Matomo, PostHog or similar — or when several analytics scripts have piled up and the team needs to remove some without losing historical data, breaking conversion tracking, or distorting bounce and engagement metrics.
source: Google Analytics Help, "Migrate to Google Analytics 4" and the Universal Analytics sunset (2023–2024) guidance to run properties in parallel; Martin Fowler, "Parallel Change" (2014) and Strangler Fig pattern; Simo Ahava, analytics implementation and tag governance writing (simoahava.com); A7s-AI/a7s a7s-analytics (CC-BY-4.0)
tags: [analytics-migration, dual-tracking, parity-check, event-tracking, tag-governance, ga4, data-continuity]
related: [design-event-tracking-plan, audit-ad-conversion-tracking, validate-data-migration-parity, design-marketing-attribution-model, audit-marketing-funnel]
---

# Plan Web Analytics Migration

Move a site from one analytics platform to another in two gated stages — inventory and dual-track first, verify parity, then remove the old tool — so reporting, conversions and history survive the switch.

## Why This Is Best Practice

**Adopted by:** Google's own UA-to-GA4 guidance told teams to run both properties side by side before the cutover; analytics consultancies treat dual-tagging plus reconciliation as standard; it is the analytics form of Fowler's parallel change (expand, migrate, contract).
**Impact:** Big-bang swaps leave a gap or step-change in every trend line, silently drop conversion events feeding ad platforms, and make year-over-year comparison impossible. A parity window exposes definitional differences (sessions, visitors, bot filtering) while both numbers still exist.
**Why best:** The cost is a short period of double tagging; the alternative is discovering months later that the new tool counted differently and no baseline remains.

Sources: Google Analytics GA4 migration guidance; Fowler, "ParallelChange" (2014); Ahava (simoahava.com); A7s-AI/a7s

## Steps

### 1. Inventory what exists

Search the codebase and tag manager for every analytics SDK, script tag, tag-manager container, pixel and custom-event call. Record file/line or tag name, provider, event name, properties sent, and which reports, dashboards, ad platforms or teams consume each event.

### 2. Classify every event

- **Interactive** — clicks, signups, form submits, purchases. Mirror these to the new tool.
- **Passive** — viewport impressions, scroll pings, heartbeats, component-mount events. Do not send these as interaction events in tools that treat any event as engagement — doing so artificially lowers bounce rate and inflates engagement.
- **Dead** — events nobody consumes. Drop them now rather than migrate them.
Strip PII from every property; never carry an email or name into event payloads.

### 3. Define the mapping and metric definitions

Write a table: old event → new event name and properties; note how each tool defines sessions, visitors, bounce/engagement and bot filtering. Decide up front which differences are expected.

### 4. Plan historical data

Export or import history where the new tool supports it, with a clear cutover date so imported and live data do not overlap. Where import is impossible, archive raw exports (warehouse, CSV) and record the baseline numbers you will compare against.

### 5. Stage 1 — dual-track

Add the new tool once in the shared layout alongside the old one. Wrap new calls so a failure in one tool cannot break the page or the other tool. Keep secrets out of the repository (public site keys only). Respect consent: both tools sit behind the same consent mechanism. Build and deploy, then **stop**.

### 6. Verify parity

Run both for long enough to cover normal weekly cycles (at least several days; longer for low-traffic sites). Compare pageviews, visitors, top pages, referrers and every mirrored conversion. Explain each gap by a known definitional difference or fix it. Confirm ad-platform conversion imports still fire.

### 7. Stage 2 — remove the old tool (explicit approval only)

After the owner approves the parity results, remove legacy scripts, packages, event calls, tag-manager tags and unused environment variables. Re-run the inventory to confirm zero legacy references. Annotate the cutover date in every dashboard.

## Rules

- Never remove the old tool before a parity check is reviewed and approved.
- Mirror interactive events only; passive pings distort engagement metrics.
- No PII in event properties; secrets never in the repo.
- One source of truth per metric after cutover, with the switch date annotated.
- Keep conversion feeds to ad platforms working throughout.

## Examples

**GA4 → privacy-first tool:** Inventory found 38 event calls; 9 were scroll/impression pings (not mirrored), 6 were unused (deleted), 23 mirrored. A week of dual tracking showed visitors 12% lower in the new tool — traced to bot filtering differences, documented, accepted. Old tag removed after sign-off.

**Tool sprawl:** A site loaded three analytics scripts plus two pixels. Consolidation followed the same stages; page weight dropped and consent handling simplified.

## Common Mistakes

- **Big-bang swap** with no overlap period.
- **Mirroring every event**, including passive ones, so bounce rate collapses overnight.
- **Forgetting downstream consumers** — ad conversion imports, CRM, finance dashboards.
- **Expecting identical numbers** between tools with different session and bot definitions.
- **Leaving dead legacy code** that still loads or still sends data.

## When NOT to Use

- Designing an event taxonomy from scratch — use `design-event-tracking-plan`.
- Fixing broken ad conversion tracking without a platform change — use `audit-ad-conversion-tracking`.
- Migrating application databases — use `validate-data-migration-parity`.
