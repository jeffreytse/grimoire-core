---
name: plan-product-sunset
description: Use when someone says "we should probably kill this" about a product, feature, plan, or SKU that customers still use — to decide whether retirement is right now, size the effort, sequence the internal and customer conversations, and run the phased end-of-life without stranding customers or surprising sales, support, or partners.
source: Cisco, "End-of-Life Policy" (End-of-Sale, End of SW Maintenance, Last Date of Support milestones); Microsoft, "Microsoft Lifecycle Policy" (Fixed and Modern policies); Google Cloud, "Deprecation policy" in the Google Cloud Platform Terms; Philip Kotler, "Phasing Out Weak Products", HBR 1965; deanpeters/Product-Manager-Skills eol-process, eol-readiness-advisor, eol-stakeholder-sequence, eol-checklist, eol-internal-enablement (CC BY-NC-SA 4.0)
tags: [product-sunset, end-of-life, deprecation, stakeholder-sequencing, product-manager, customer-retention, lifecycle-gates]
related: [write-product-sunset-announcement, plan-product-lifecycle-play, plan-api-deprecation, apply-sunk-cost-discipline, apply-graceful-withdrawal, apply-raci-matrix]
---

# Plan a Product Sunset

Decide whether to retire now, size the effort, talk to the people who can kill the plan before those who must execute it, then run phased end-of-life gates with an owner on every item.

## Why This Is Best Practice

**Adopted by:** Phased, published end-of-life milestones are standard at Cisco, Microsoft, Oracle, and Google Cloud, which commit to advance notice and separate dates for end of sale, end of maintenance, and end of support. Kotler's "Phasing Out Weak Products" (HBR 1965) established systematic product-pruning review as a marketing discipline.
**Impact:** Separate gates spread the customer impact and avoid the "I thought it still worked" support wave; early legal, finance, and sales conversations surface contractual obligations and field promises before they become public liabilities.
**Why best:** Ad-hoc sunsets either never happen (zombie products drain support and engineering) or happen abruptly (customer churn, contract breaches, reputational damage). A decision gate plus right-sized process avoids both.

Sources: Cisco EoL policy; Microsoft Lifecycle Policy; Google Cloud deprecation policy; Kotler, HBR (Mar–Apr 1965)

## Steps

### 1. Decide — is retirement right, and right now?

Check retire signals (two or more strongly present is a real case):
1. **Financial** — cost to carry exceeds contribution; support load disproportionate.
2. **Strategic** — conflicts with direction or a market you are exiting.
3. **Replaced** — an internal successor supersedes it.
4. **Irrelevant** — the need moved or the technology is obsolete.

Then check hold signals that argue against *now*:
1. **Obligation lock** — contracts, SLAs, regulatory or "lifetime" promises still running.
2. **Strategic hostage** — small revenue, but inside your most important accounts.
3. **No landing place** — no successor and no viable alternative.
4. **Exit costs exceed carry costs** — the sunset costs more than another year of quiet maintenance.

Verdict: go, go-later (with date and condition), or don't. Ignore sunk cost (`apply-sunk-cost-discipline`). If the real question is extend vs replace vs retire, run `plan-product-lifecycle-play` first.

### 2. Right-size the effort

| Level | Typical | Effort |
|-------|---------|--------|
| 1 — Light | Few users, no contracts, internal feature | Changelog, support macro, short notice |
| 2 — Standard | Paying customers, a migration path | Sequenced conversations, phased gates, enablement |
| 3 — Heavy | Revenue at scale, contracts, partners, regulators | Executive approval, key-account plans, all gates |

Default to Level 2 and argue up or down. Over-preparing is a cheap mistake; under-preparing is not.

### 3. Define where customers land

Replacement (another of your products), migration (same family, different tier/platform), or graceful exit (nothing replaces it — provide data export and name real alternatives, including competitors). Do not announce without a landing place.

### 4. Sequence the conversations

Rule: talk to people who can kill the plan before people who must execute it. Typical order:
1. Legal (contracts, regulatory exposure) → 2. Finance (revenue, forecast) → 3. Sales (pipeline, bundles, promises made in the field but never written down) → 4. Marketing (spend in flight) → 5. Customer success → 6. Your most demanding customers (they know the edge cases you forgot) → 7. Engineering and support (dependencies, operations) → Level 3 adds executives, channel partners, regulators, key accounts.

For each stop, write what you need FROM them and what you owe TO them. Mark which stops can run in parallel.

### 5. Set the lifecycle gates

Pick the gates that apply and give each a date and a definition in customer terms:

| Gate | Meaning |
|------|---------|
| Notice | Decision communicated; planning begins |
| End of sale | No new customers |
| End of expansion / renewal | No added seats; contracts not renewed |
| End of maintenance | No fixes or patches |
| End of life / service | Product off; support obligations end |

Gaps between gates must exceed the longest contractual notice period and the realistic migration time.

### 6. Build the phase-gated checklist

Group items by phase (decide, align, plan, prepare, announce, close). Every item has one named owner and a due date. Include: billing and pricing changes, removal from sales tools and website, data export and retention, contract notices, partner inventory, monitoring of migration progress, final shutdown and data deletion.

### 7. Enable customer-facing teams before announcement

Support FAQ, sales talking points, objection handling, escalation path, and retention offers (if any) — all ready and rehearsed before the first customer hears.

### 8. Announce, track, close

Announce (`write-product-sunset-announcement`); track migration rate per segment weekly; contact laggards personally before each gate; run a short retrospective after the final gate.

## Rules

- Make the retire/hold call explicitly before planning.
- No announcement without a landing place and enabled support/sales.
- Talk to blockers (legal, finance, sales) before executors.
- Separate gates, each defined in customer terms.
- Every checklist item has a named owner.

## Examples

**Legacy reporting module, 600 accounts, replacement exists:** Retire signals financial + replaced; hold signal "strategic hostage" (three top accounts use it) → go, Level 2, with key-account plans for those three. Gates: end of sale now, end of maintenance +6 months, end of life +12 months. Sales review surfaced a verbal promise to one account; fixed with a custom migration before announce.

**Hardware gateway with five-year support contracts:** Obligation lock → go-later; end of sale set immediately, end of support aligned with the last contract expiry.

## Common Mistakes

- **Announcing before asking** — sales and legal learn from customers.
- **One date** — collapsing all gates causes a support spike and broken contracts.
- **Skipping the difficult customers** — they surface the integration you forgot, publicly.
- **Zombie products** — never making the call because nobody owns it.
- **Retention offers invented on the fly by support.**

## When NOT to Use

- Retiring an API or code module others call — use `plan-api-deprecation`.
- Choosing between extending, replacing, or retiring — use `plan-product-lifecycle-play`.
- Writing the customer-facing message itself — use `write-product-sunset-announcement`.
