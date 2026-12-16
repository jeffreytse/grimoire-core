---
name: triage-production-errors
description: Use when reviewing an error-tracking tool (Sentry, Rollbar, Bugsnag, Honeybadger, Datadog Error Tracking) or a crash dashboard after a release or on a routine sweep, and there are dozens of unresolved error groups with no clear order — so you need to decide which to fix now, which to assign, and which to ignore, using impact evidence rather than whichever is newest or loudest.
source: Betsy Beyer et al., "Site Reliability Engineering" (O'Reilly, 2016) — ch. 12 "Effective Troubleshooting" and ch. 4 "Service Level Objectives"; Sentry documentation — issue grouping, fingerprinting, regressions, and release health; Google Play Console / Firebase Crashlytics documentation — crash-free users and stability metrics; openai/skills sentry (Apache-2.0)
tags: [error-tracking, production-errors, crash-triage, release-health, prioritization, incident-prevention]
related: [triage-bug-report, design-incident-response, design-application-observability, design-slo, diagnose-software-bug, write-regression-test]
---

# Triage Production Errors

Sweep unresolved error groups for a defined environment and time window, rank them by user impact and novelty (new, regressed, release-correlated), inspect representative events for root-cause clues, and turn each top item into an owned action — fix, ticket, alert tune, or explicit ignore.

## Why This Is Best Practice

**Adopted by:** Error-tracking platforms (Sentry, Crashlytics, Rollbar, Bugsnag) all group events into issues and expose users affected, first/last seen, regression state, and release association precisely so teams can triage by impact; Google SRE ties prioritization to user-facing reliability targets rather than raw error counts.
**Impact:** Ranking by affected users and release correlation surfaces the few issues that matter — a new crash in the latest release hitting checkout — ahead of a noisy but harmless error that fires millions of times for one bot. Regular sweeps catch regressions before they turn into incidents.
**Why best:** Fixing the most recent or most frequent error first wastes effort on noise; ignoring the inbox lets real regressions hide among thousands of stale groups; marking everything "resolved" to clear the list destroys the regression signal.

Sources: Beyer et al., *Site Reliability Engineering* (2016); Sentry docs; Firebase Crashlytics docs

## Steps

### 1. Scope the sweep

Pick environment (usually production), time window (24h after a release, 7 days for a routine sweep), and project/service. Filter to unresolved issues. Exclude known bots and synthetic traffic if they are tagged.

### 2. Pull the signals per issue

For each group: title and culprit (top frame), event count, **users affected**, first seen, last seen, trend, release(s) where it appears, environment, and top tags (browser, OS, region, endpoint, tenant).

### 3. Rank by impact and novelty

| Priority | Signals |
|----------|---------|
| Now (possible incident) | New or regressed in the latest release; many users or a critical path (auth, checkout, data loss); rising trend |
| Soon | Steady, moderate users affected on an important flow; long-standing but growing |
| Backlog | Few users, non-critical path, stable |
| Ignore / tune | Expected errors (client aborts, user input validation), third-party noise, bot traffic |

Users affected beats event count. Release correlation beats recency. If an issue threatens an SLO, treat it as reliability work, and if it is actively hurting users at scale, start incident response.

### 4. Inspect representative events

Open the latest event and one from first-seen: stack trace with in-app frames, breadcrumbs (what happened before), request/route, release and commit, and tags that cluster (one browser? one tenant? one region?). Form a root-cause hypothesis; check whether the culprit code changed in the suspect release.

### 5. Check grouping quality

Merge duplicates split by dynamic values in messages; split groups that lump different causes under one generic frame (e.g., a shared HTTP helper). Fix fingerprinting so future triage stays meaningful.

### 6. Decide and assign

Each top issue gets exactly one outcome: fix now (link PR), ticket with owner and priority (link issue), roll back the release, tune (downgrade expected errors to warnings or stop reporting them), or ignore with a reason and an "alert if it worsens" condition. Never resolve without a fix — the regression detector depends on it.

### 7. Close the loop

When a fix ships, mark resolved *in the release that contains the fix* so reappearance is flagged as a regression. Add a regression test for the triggering input. Record a short sweep summary: top issues, decisions, owners.

### 8. Protect data

Redact PII (emails, IPs, tokens) when sharing event details in tickets or chat; never paste auth tokens or raw request bodies with personal data.

## Rules

- Rank by users affected and release correlation, not by raw count or recency.
- Every top issue leaves the sweep with an owner and an outcome.
- Resolve only with a shipped fix, tied to a release.
- Fix grouping when it is wrong — triage depends on it.
- Expected errors are tuned out, not left as noise.
- Redact personal data in anything shared.

## Examples

**Post-release sweep:** 41 unresolved issues in 24h after v3.18. Top: `TypeError: cannot read 'id' of undefined` in `CartSummary` — first seen in v3.18, 2,300 users, iOS Safari only, culprit file changed in this release → rollback flag for the new cart, hotfix PR, regression test. Second: `ECONNRESET` from the payment SDK — 9 users, steady for months → ticket, backlog. Third: 180k events of `AbortError` from navigation cancels → downgraded to non-reporting. Summary posted with owners.

## Common Mistakes

- **Sorting by event count** — one noisy client outranks a crash affecting thousands.
- **Bulk-resolving to clear the inbox** — kills regression detection.
- **Ignoring grouping problems** — duplicate or lumped issues distort impact.
- **Reading only the latest event** — first-seen often shows the trigger.
- **Pasting raw events with personal data** into tickets.

## When NOT to Use

- An active outage — use `design-incident-response`.
- A single user-reported bug — use `triage-bug-report`.
- Setting up logging, metrics, and tracing — use `design-application-observability`.
