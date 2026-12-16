---
name: design-competitor-change-tracking
description: Use when a team needs to keep track of what named competitors are doing over time — pricing, packaging, features, positioning, hiring, ads — rather than a one-off landscape analysis, and changes are currently noticed late, by accident, or without evidence of what exactly changed.
source: Strategic and Competitive Intelligence Professionals (SCIP) Code of Ethics; Ben Gilad, "Early Warning" (2003); Larry Kahaner, "Competitive Intelligence" (1996); Paul Samuelson, revealed preference (1938); firecrawl/skills firecrawl-competitive-intel, firecrawl-monitor; firecrawl/skills alexandria competitor-team-build-out-tracker, earnings-claims-vs-hiring-check, winning-funnel-teardown (ISC)
tags: [competitive-intelligence, competitor-monitoring, pricing-intelligence, early-warning, market-signals]
related: [run-competitive-analysis, design-competitive-analysis, design-intelligence-network, design-web-change-monitoring, audit-say-versus-do-claims]
---

# Design Competitor Change Tracking

Set up a repeatable, ethical watch on each competitor's public signals, store each run as a baseline you can diff, alert only on material changes, and interpret what the changes reveal about strategy.

## Why This Is Best Practice

**Adopted by:** Product-marketing and strategy teams at software and consumer companies maintain standing competitor trackers (pricing pages, changelogs, job boards, ad libraries); Gilad's early-warning model and SCIP practice both treat CI as a continuous process with defined intelligence topics rather than ad-hoc research.
**Impact:** Changes are caught with dates and evidence, sales gets accurate battlecards, and leading indicators (hiring, ad spend, new subprocessors) reveal moves months before launch announcements.
**Why best:** One-off competitive analyses go stale within a quarter; screenshots in a slide deck cannot be diffed; unstructured "keep an eye on them" produces anecdotes, not intelligence.

Sources: SCIP Code of Ethics; Gilad (2003); Kahaner (1996); Samuelson (1938); firecrawl/skills

## Steps

### 1. Define intelligence topics tied to decisions

List what you need to know and why: "Will they undercut our mid tier?" (pricing), "Are they entering healthcare?" (positioning, hiring), "What do they ship next?" (changelog, docs). Topics without a decision owner are dropped.

### 2. Map each topic to public signals

| Signal | Source | Reveals |
|--------|--------|---------|
| Pricing and packaging | Pricing page (both monthly and annual toggles), plan limits | Monetisation moves |
| Product | Changelog, release notes, docs, status page | Shipping velocity, direction |
| Positioning | Homepage, category pages, comparison pages | Target segment |
| Hiring | Careers page by team and location | Where money goes next |
| Go-to-market | Ad libraries, landing pages, traffic channel mix | Which messages and channels work |
| Corporate | Filings, earnings calls, press releases, funding | Resources and stated strategy |

### 3. Stay within ethical and legal bounds

Use public sources and access you legitimately hold. Do not misrepresent identity, pose as a buyer under false pretences, induce employees to breach confidentiality, or scrape against terms (SCIP Code of Ethics; see `apply-responsible-web-scraping`).

### 4. Capture a structured baseline

For each competitor record real plan names, prices, limits, feature lists, open-role counts by team, and dates — with source URLs. Note "contact sales" or gated details as gated instead of guessing.

### 5. Re-run on a cadence and diff

Choose cadence per signal (pricing weekly, hiring monthly, filings quarterly). Diff each run against the baseline at field level; implement with `design-web-change-monitoring`. Save each run so trends emerge across quarters.

### 6. Separate alerts from noise

Alert on material changes only: price or limit changes, new or removed tiers, new product lines, a team doubling its openings, a new market in positioning. Wording tweaks go into the log, not the alert channel.

### 7. Interpret: what does the change reveal

Read changes as revealed strategy — what they spend on beats what they say. Compare stated priorities with hiring and shipping (see `audit-say-versus-do-claims`). State the implication and confidence, and what would confirm it.

### 8. Deliver in the format the decision owner uses

A short alert feed for urgent changes; a monthly digest with per-competitor breakdown, cross-competitor pricing table and feature matrix, interpretations, and next things to watch; updated battlecards for sales.

## Rules

- Every tracked signal maps to a decision.
- Public or legitimately accessed sources only; no pretexting.
- Real names, numbers, and dates; gated details marked as gated.
- Keep every run; diff fields, not screenshots.
- Alerts for material changes only.
- Interpret changes; do not just list them.

## Examples

**B2B SaaS tracker:** Four competitors; weekly pricing diff, monthly careers count by department. Month three shows one competitor's open security-engineering roles tripling while its homepage adds "for regulated industries". Interpretation: likely compliance push (moderate confidence); confirm by watching for SOC 2 / HIPAA pages and a trust centre launch. Sales is briefed before the announcement.

## Common Mistakes

- **Tracking everything** — no topic list, so nothing is acted on.
- **Only reading the monthly price** — missing the annual toggle and limit changes.
- **Guessing gated prices.**
- **Overwriting the previous snapshot** — no history, no trend.
- **Reporting changes without implications.**
- **Grey-zone collection** such as fake demo requests.

## When NOT to Use

- A one-time landscape or positioning study — use `run-competitive-analysis` or `design-competitive-analysis`.
- Preparing for a specific negotiation or launch with human sources — use `design-intelligence-network`.
- The technical setup of the monitors — use `design-web-change-monitoring`.
