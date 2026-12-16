---
name: write-go-no-go-screening-memo
description: Use when an opportunity, bid, vendor, site, deal, or candidate needs a fast first-pass decision — pursue, dig deeper, or drop — from public data before committing serious time or money, and past screens have been either endless research or gut calls with no record of why.
source: Robert G. Cooper, "Winning at New Products" (Stage-Gate, 5th ed. 2017) — gate criteria and kill decisions; Annie Duke, "Quit" (2022) — kill criteria; Gary Klein, "Performing a Project Premortem" (Harvard Business Review, 2007); Daniel Kahneman, "Thinking, Fast and Slow" (2011) — what you see is all there is; firecrawl/skills alexandria un-tender-go-or-no-go-with-past-winners, parcel-zoning-and-hazard-feasibility-screen, planting-window-go-or-wait, trucking-carrier-safety-vetting (ISC)
tags: [go-no-go, screening, stage-gate, decision-memo, kill-criteria, due-diligence]
related: [audit-market-entry-decision, calculate-decision-expected-value, apply-narrative-memo-discipline, run-public-records-due-diligence, run-cited-desk-research]
---

# Write Go/No-Go Screening Memo

Set the kill criteria before looking, check only the facts that could change the call, and write a one-page memo that states the decision, the two or three facts that decide it, what would flip it, and what could not be checked.

## Why This Is Best Practice

**Adopted by:** Stage-Gate product development, used by a large share of product-developing firms, makes go/kill decisions at gates against pre-set criteria; public-sector bid teams run bid/no-bid screens before writing proposals; lenders, insurers, and logistics firms screen counterparties before full underwriting.
**Impact:** Cheap screens kill weak options early and concentrate expensive diligence on the survivors; pre-committed criteria stop sunk-cost drift; recording the deciding facts makes decisions reviewable and reruns comparable.
**Why best:** Without a screen, teams either research every option exhaustively or decide on narrative. Kahneman's "what you see is all there is" warns that an unchecked gap feels like a clean result unless the memo names it.

Sources: Cooper (2017); Duke (2022); Klein (2007); Kahneman (2011); firecrawl/skills

## Steps

### 1. State the decision and the screen's limits

One line: "Should we bid on tender X?" Add: "This is a screen, not full diligence; a go means proceed to [next step]."

### 2. Write kill criteria first

Before collecting data, list the conditions that end the opportunity: zoning prohibits the use; an entrenched incumbent won the last three awards; safety rating below threshold; payback beyond N years. Duke: set them in advance, when you are not yet attached.

### 3. Resolve the subject to an identifier

Anchor everything to one key — parcel number, tender ID, registration number, VIN, ticker — so every source describes the same thing.

### 4. Gather only decision-relevant facts

For each kill criterion and each major upside, find the one or two sources that test it. Add context (competitors, price signal, operating risk) only where it changes the call. Record value, source, and date.

### 5. Separate unknown from negative

A registry that does not cover the subject is not a clean record; a missing field is not zero; a reporting exception is not "no parent". List what could not be checked and why.

### 6. Make the call with three outcomes

**Go**, **dig deeper** (name the specific question and owner), or **stop**. Give the two or three facts that decide it.

### 7. Add flip conditions and a recheck date

What evidence would reverse the call? For time-sensitive screens (weather, market, deadlines), when should it be re-run? A quick premortem: "If this goes wrong, what is the likeliest reason?"

### 8. Use the one-page format

```markdown
## Decision: GO / DIG DEEPER / STOP
Deciding facts: 1. … 2. … 3. …
Kill criteria checked: [criterion → result, source]
Evidence table: [fact | value | source | date]
Could not check: [item → why, what would resolve it]
Would flip the call: …
Recheck: [date or trigger]
```

## Rules

- Kill criteria before evidence.
- One identifier keys every lookup.
- Only facts that could change the decision.
- Not found ≠ negative; list gaps explicitly.
- Three outcomes; "dig deeper" names the question.
- Every fact cited with source and date.
- State flip conditions and a recheck trigger.

## Examples

**UN tender screen:** Kill criteria — incumbent won three straight awards; budget below our minimum; travel advisory level 4 in delivery regions. Past awards show two different winners in three years, award values $400k–$650k, advisory level 2. Decision: GO, team with a local partner. Deciding facts: no entrenched incumbent; price range fits. Could not check: evaluation weighting (not published). Would flip: clarification showing local-content requirement we cannot meet.

**Site screen:** Parcel zoned commercial-general, flood zone X, wildfire risk low; zoning code text not yet read. Decision: DIG DEEPER — confirm permitted use in the code text (planning team, by Friday).

## Common Mistakes

- **Collecting everything, then deciding** — turns a screen into diligence.
- **Criteria written after seeing the data.**
- **Reading silence as safety** — an empty search treated as a clean record.
- **Binary go/no-go** when the honest answer is one open question.
- **No deciding facts** — a pile of data with a verdict attached.

## When NOT to Use

- Full diligence after a go — use `run-public-records-due-diligence`, `run-contract-due-diligence`, or `audit-market-entry-decision`.
- Comparing several survivors quantitatively — use `calculate-decision-expected-value`.
