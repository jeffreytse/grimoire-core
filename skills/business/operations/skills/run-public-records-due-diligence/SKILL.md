---
name: run-public-records-due-diligence
description: Use when about to sign with, pay, lend to, lease to, sub-award to, or onboard a specific counterparty — supplier, tenant, carrier, subrecipient, bank, practitioner — and you need a background screen from public records (identity, ownership chain, sanctions and exclusions, standing, litigation, regulator actions) before committing.
source: FATF Recommendations 10 and 24 (customer due diligence and beneficial ownership, 2012 as amended); US Treasury OFAC, "Revised Guidance on Entities Owned by Persons Whose Property and Interests in Property Are Blocked" (50 Percent Rule, 2014); ISO 17442 Legal Entity Identifier and GLEIF Level 2 parent data; US 2 CFR 200.332 pass-through entity risk assessment; SAM.gov exclusions; firecrawl/skills alexandria foreign-supplier-ownership-and-sanctions-screen, commercial-tenant-credit-check-before-signing, subrecipient-risk-check-before-a-pass-through-award, trucking-carrier-safety-vetting, bank-counterparty-check, referral-specialist-vetting (ISC)
tags: [due-diligence, kyc, sanctions-screening, beneficial-ownership, counterparty-screening, public-records, third-party-risk]
related: [design-vendor-risk-assessment, design-sanctions-compliance-program, audit-counterparty-credit-risk, run-contract-due-diligence, write-go-no-go-screening-memo]
---

# Run Public-Records Due Diligence

Resolve the counterparty to an authoritative identifier, climb its ownership chain, screen every name in the chain against sanctions and exclusion lists, check legal standing, litigation, and regulator actions, then assign a risk tier with specific conditions.

## Why This Is Best Practice

**Adopted by:** Banks and regulated firms under FATF-based AML rules perform customer due diligence including beneficial ownership; US federal pass-through entities must assess subrecipient risk under 2 CFR 200.332; shippers vet carriers against regulator safety records; credentialing teams verify licences at the issuing board.
**Impact:** Screening only the trading name misses the parent — OFAC's 50 Percent Rule makes an entity blocked when sanctioned persons own 50% or more of it, even if it is not listed itself. Resolving to a registry identifier prevents false matches and missed matches on common names.
**Why best:** A name search on a search engine produces false positives, misses parents, and leaves no audit trail. A structured screen produces a defensible record of what was checked and what was found.

Sources: FATF Recommendations; OFAC 50 Percent Rule guidance (2014); ISO 17442 / GLEIF; 2 CFR 200.332; SAM.gov; firecrawl/skills

## Steps

### 1. Pin down the legal entity

Get the exact legal name, jurisdiction, and address from the contract or application. Resolve to an authoritative identifier — LEI (GLEIF), company registry number, tax or federal ID (UEI, CIK, USDOT, NPI, FDIC CERT) — choosing the candidate whose registered address matches. Every later step keys on this identifier, not the trading name.

### 2. Map the ownership chain

Find direct and ultimate parents (GLEIF Level 2, registry filings, annual reports) and significant beneficial owners where registers exist. A reporting exception or "not available" is recorded with its reason — never treated as "no parent".

### 3. Screen every name in the chain

Run the entity, parents, directors, and key principals against: consolidated sanctions lists (OFAC SDN, UN, EU, UK), politically exposed persons data, and government exclusion/debarment lists (SAM.gov, health-programme exclusions). For each hit, record match score, list, programme, and whether identifiers (date of birth, address, registration number) confirm or refute it. Aggregate ownership by sanctioned persons for the 50% test.

### 4. Confirm standing and age

Registry status (active, dissolved, struck off), incorporation date, overdue filings, insolvency notices, registered agent. Newly formed entities, or entities sharing agents or principals with the other party, are flags.

### 5. Check litigation and regulator record

Search court dockets by legal and trade names for bankruptcy, fraud, contract, and false-claims cases. Search regulator enforcement releases and licence boards relevant to the sector (safety records for carriers, licence discipline for clinicians, enforcement orders for banks).

### 6. Read performance and reputation evidence

Sector-specific: financial filings and going-concern language; prior award performance (terminations, de-obligations); out-of-service rates; complaint patterns and review themes. Note coverage limits — a registry that does not include the subject is "not covered", not "clean".

### 7. Tier the risk and set conditions

Assign low, medium, or high with the three facts that set it. Tie conditions to findings: parent guarantee, larger deposit or letter of credit, reimbursement-only payments, insurance minimums, enhanced monitoring, or escalation to compliance/legal. Blocks on confirmed sanctions are not a business judgment — escalate.

### 8. Write the record

Entity and identifier, chain, lists screened with dates and results (including "no hit"), dockets, regulator actions, coverage gaps, tier, conditions, and a re-screen date.

## Rules

- Identifier first; the trading name is never the key.
- Screen the whole chain, not just the counterparty.
- Each list hit is confirmed or refuted on identifiers, not name similarity.
- "Not covered" and "reporting exception" are recorded, never read as clean.
- Every finding cites its record ID and date.
- Indicators are leads, not findings of wrongdoing.
- Re-screen on a schedule; lists change daily.

## Examples

**Foreign supplier:** Trading name screens clean. GLEIF shows the supplier's parent is a holding company whose ultimate parent appears on an EU sanctions list with a confirming registration number. Decision: block and escalate to compliance; record dated screen results.

**Pass-through subaward:** Applicant UEI shows two prior grants, one with repeated de-obligations; no SAM exclusion; state registry active, formed four years ago; no dockets. Tier: medium. Conditions: reimbursement-only payments and quarterly reporting for year one.

## Common Mistakes

- **Name-only searches** — false hits on common names, misses on transliterations.
- **Stopping at the direct entity** and missing a sanctioned parent.
- **Treating an empty search as a clean record.**
- **Generic conditions** unrelated to what was found.
- **One-time screening** of a long-running relationship.

## When NOT to Use

- Designing an ongoing third-party risk programme — use `design-vendor-risk-assessment`.
- Building a sanctions compliance function — use `design-sanctions-compliance-program`.
- Assessing a counterparty's ability to pay a financial obligation — use `audit-counterparty-credit-risk`.

This is educational content, not legal advice; consult compliance or legal counsel on sanctions and regulatory obligations.
