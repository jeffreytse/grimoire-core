---
name: design-data-enrichment-waterfall
description: Use when enriching or refreshing a list of people or accounts — work emails, titles, firmographics, headcount, funding — from several third-party data providers, or when CRM records have gone stale and you need to fill gaps without paying for duplicate lookups, guessing values, or overwriting good data with bad.
source: DAMA International, "DAMA-DMBOK" 2nd ed. (2017) — data quality and lineage; W3C PROV-O provenance model; GDPR Art. 5, 6(1)(f), and 14; US CAN-SPAM Act; firecrawl/skills firecrawl-lead-research; firecrawl/skills alexandria work-email-waterfall, account-firmographic-waterfall, crm-account-data-refresh, stale-contact-refresh, domain-list-to-firmographics (ISC)
tags: [data-enrichment, waterfall-enrichment, crm-hygiene, data-provenance, b2b-data, revops]
related: [design-lead-scoring-model, apply-account-based-marketing, design-data-quality-framework, design-web-structured-extraction]
---

# Design Data Enrichment Waterfall

Query providers in cost or quality order, run each step only for rows and fields still empty, accept values only above a confidence bar, keep the source of every field, surface conflicts instead of overwriting, and deliver changes as a reviewable change set.

## Why This Is Best Practice

**Adopted by:** Revenue-operations teams commonly chain multiple B2B data vendors in "waterfall" order because no single provider covers every market or segment; data-management practice (DAMA-DMBOK) treats lineage and source-of-record as core data-quality controls.
**Impact:** Coverage rises because each provider fills the previous one's gaps; cost falls because expensive lookups run only on remaining rows; per-field provenance makes bad values traceable to the vendor that supplied them.
**Why best:** Single-vendor enrichment leaves gaps; querying every vendor for every row pays several times for the same fact; pattern-guessed emails bounce and damage sender reputation; blind overwrites destroy fields that sales corrected by hand.

Sources: DAMA-DMBOK (2017); W3C PROV-O; GDPR; CAN-SPAM; firecrawl/skills

## Steps

### 1. Define fields, keys, and the confidence bar

List requested fields only. Pick match keys per record type: domain or registry ID for accounts; profile URL, or name plus company domain, for people. Set a minimum confidence per field (e.g. accept emails only with a deliverable/verified status).

### 2. Resolve identity before enriching

Confirm each person currently works at the stated company before looking up contact data. People who moved go to a "movers" list with their new employer rather than being enriched at the old one.

### 3. Order the providers

Rank by cost per hit and measured accuracy for your segment (region, company size). Cheap broad sources first; premium sources only for remaining gaps or priority-tier accounts. Use bulk endpoints for large lists.

### 4. Run the waterfall per field

Each step runs only on rows whose target fields are still empty or below the confidence bar. Stop at the first confident hit. Check every item in a batch response — an individual item can fail while the request succeeds.

### 5. Reject non-data

Never invent or pattern-guess emails, profile URLs, or domains. Masked values, placeholders, and "email exists" flags are not data. Return work emails only when requested and verified; do not request personal emails or personal phone numbers unless you have a documented lawful basis.

### 6. Record provenance and conflicts

For each field store value, source, retrieval date, and confidence. When providers disagree, keep both values and flag for review instead of choosing silently.

### 7. Preserve the input

Keep every input column, row, and row order. Add the new fields plus `match_status` (`matched`, `not_found`, `error`) and `sources`. Unmatched rows get a likely reason (parked domain, rebrand, subsidiary, acquired).

### 8. Deliver refreshes as a change set

For CRM refreshes output: record, field, current value, new value, source. Do not overwrite fields that sources disagree on or that a human edited recently. Report coverage: found per source and share still missing.

### 9. Respect privacy and outreach law

Document the lawful basis (often legitimate interest under GDPR Art. 6(1)(f), with a balancing test), honour suppression and opt-out lists, provide notice where Art. 14 requires it, and follow CAN-SPAM or local rules for any outreach.

## Rules

- Resolve identity before enrichment.
- Cheapest adequate source first; premium only for gaps or priority rows.
- Run each step only on remaining gaps.
- Confidence bar per field; below it counts as empty.
- No guessed or masked values, ever.
- Source, date, and confidence on every field.
- Conflicts flagged, not overwritten.
- Input rows and order preserved; match status on every row.

## Examples

**Work-email waterfall for 1,000 event attendees:** Step 1 confirms 870 still at their company (130 movers listed). Provider A returns verified emails for 610; Provider B fills 140 of the remaining 260; Provider C fills 45 with work-domain addresses only. Coverage report: 795 of 870 (91%), 75 missing, each field tagged with its source.

**Quarterly CRM account refresh:** 4,200 domains re-enriched in bulk. Change set: 380 headcount changes, 52 industry reclassifications, 61 domains unmatched (mostly acquired). 27 accounts where two providers disagree on headcount band are routed to ops instead of auto-updated.

## Common Mistakes

- **Enriching movers at their old employer.**
- **Querying every provider for every row** — paying repeatedly for the same fact.
- **firstname.lastname@ guesses** — bounces and blocklisting.
- **Overwriting hand-corrected CRM fields.**
- **Dropping unmatched rows** so the list silently shrinks.
- **No per-field source** — impossible to audit a vendor's accuracy.

## When NOT to Use

- Prioritising the enriched list — use `design-lead-scoring-model`.
- Selecting target accounts strategically — use `apply-account-based-marketing`.
- Enterprise data-quality programmes beyond CRM — use `design-data-quality-framework`.
