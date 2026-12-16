---
name: audit-say-versus-do-claims
description: Use when judging how far to trust what a company or its management says — earnings-call strategy claims, guidance, investor decks, a short-seller report, product or label claims — by testing each statement against behavioural and record evidence such as hiring, spending, segment results, filings, and past guidance accuracy.
source: Paul Samuelson, revealed preference theory (1938); Hirst, Koonce & Venkataraman, "Management Earnings Forecasts — A Review and Framework" (Accounting Horizons, 2008); Philip Fisher, "Common Stocks and Uncommon Profits" (1958) — scuttlebutt; US SEC EDGAR full-text search; firecrawl/skills alexandria earnings-claims-vs-hiring-check, guidance-hit-rate-scorecard, short-seller-report-triage, supplement-claim-evidence-check (ISC)
tags: [claim-verification, revealed-preference, management-credibility, guidance-tracking, due-diligence, evidence-triangulation]
related: [apply-adversarial-verification, apply-evidence-hierarchy, apply-forensic-accounting-short-thesis, apply-scuttlebutt-research, design-competitor-change-tracking, design-fact-checking-process]
---

# Audit Say-Versus-Do Claims

Break the statements into atomic claims, route each to the record that can actually test it, compare what was said with what was done, and score the speaker's track record so future statements can be weighted accordingly.

## Why This Is Best Practice

**Adopted by:** Equity analysts track management guidance accuracy and discount habitual sandbaggers or over-promisers; activist and short-side researchers test narrative claims against filings, receivables, and insider trades; procurement and regulatory teams compare product claims with registered labels and trial evidence.
**Impact:** Behaviour that costs money — hiring, capital spending, segment investment — is a costlier and therefore more credible signal than statements; a scored track record turns vague trust into an explicit haircut.
**Why best:** Reading claims in isolation rewards eloquence; reading only the critics' claims (a short report) rewards the other side's eloquence. Routing every claim to an independent test treats both the same way.

Sources: Samuelson (1938); Hirst, Koonce & Venkataraman (2008); Fisher (1958); SEC EDGAR; firecrawl/skills

## Steps

### 1. Extract atomic claims verbatim

Quote each claim with speaker, date, and location (transcript line, page). Split compound statements: "We're investing heavily in AI and expanding in Europe" is two claims.

### 2. Type each claim and pick its test

| Claim type | Independent test |
|------------|------------------|
| Strategic investment ("investing in X") | Open roles by team and keyword; capex or R&D lines; segment results |
| Geographic expansion | Hiring by location; local entity registrations; office leases |
| Quantified guidance | Reported actual for the same period and metric |
| Disclosure claim ("we disclosed / they hid") | Full-text search of filings — distinguish disclosed-but-buried from undisclosed |
| Revenue quality | Receivables vs revenue trend (days sales outstanding) over several quarters |
| Insider confidence | Insider transaction filings around the claim date |
| Product efficacy or label claim | Registered label or spec, then the strongest controlled studies at the same dose or condition |
| Litigation or regulatory | Court dockets, regulator enforcement releases |

### 3. Gather evidence for the same period

Align periods: guidance for Q3 against Q3 actuals; hiring claims against openings in the months after the statement. Record each figure with source and date.

### 4. Score each claim

Use a fixed scale: **backed**, **thin**, **contradicted**, or **unverifiable**, with the deciding evidence. Unverifiable is a result, not a failure — list what record would settle it.

### 5. Score the track record

For quantified guidance over the last six to eight periods: guided range, actual, beat/miss, distance from midpoint. Classify the pattern — reliable, sandbagging (consistent beats near the top), or drifting (misses growing). Apply the pattern to the current guide as an explicit haircut or confidence level.

### 6. Look for the unsaid

Note heavy spending or hiring the speaker did not mention, and claims already present in older filings (not new news).

### 7. Write the say-versus-do table

Claim, quote, evidence, verdict, source — then the overall read, track-record pattern, and one question for management per thin, contradicted, or unverifiable claim.

## Rules

- Quote claims verbatim with source and date.
- Every claim gets an independent test from a different record type.
- Match periods and definitions before comparing.
- Unverifiable is reported, never silently dropped or assumed true.
- Apply the same tests to critics' claims as to management's.
- Indicators are not proof — say so in the write-up.

## Examples

**Earnings-call check:** CEO: "AI is our top investment priority" and "expanding across APAC". Careers data: 4 of 310 open roles mention AI; 61 roles in Singapore and Sydney. Segment data: APAC revenue up for three quarters. Verdict: AI claim thin, APAC claim backed. Guidance record: beat the top of the range in 7 of 8 quarters — sandbagging pattern, so the current guide is treated as a floor.

**Short-report triage:** Five claims typed. Related-party claim — the entity appears in a 10-K footnote (disclosed but buried). DSO rose from 48 to 71 days over eight quarters (backed). Undisclosed lawsuit — docket found, also mentioned in a 10-Q (contradicted). Output lists two questions for management.

## Common Mistakes

- **Testing a claim with the speaker's own materials.**
- **Comparing mismatched periods** or GAAP versus adjusted figures.
- **Summing overlapping categories** (job categories that double-count).
- **Treating a short report as truth or as noise** wholesale instead of claim by claim.
- **No track-record step** — each quarter judged fresh.

## When NOT to Use

- Verifying a public claim for publication — use `design-fact-checking-process`.
- Testing a counterparty who may be deliberately deceiving you in a negotiation — use `apply-adversarial-verification`.
- Deep accounting manipulation analysis — use `apply-forensic-accounting-short-thesis`.

This is educational content, not financial advice. Consult a licensed financial advisor for personal decisions.
