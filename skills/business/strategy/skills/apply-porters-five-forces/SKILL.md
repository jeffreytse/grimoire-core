---
name: apply-porters-five-forces
description: Use when deciding whether to enter, stay in, or partner within an industry, when margins across a whole category are eroding and nobody can say why, or when a strategy deck shows a five-forces diagram whose ratings have no evidence behind them.
source: Michael E. Porter, "How Competitive Forces Shape Strategy", Harvard Business Review (1979); Porter, "Competitive Strategy" (Free Press, 1980); Porter, "The Five Competitive Forces That Shape Strategy", HBR (January 2008); deanpeters/Product-Manager-Skills porters-five-forces (CC BY-NC-SA 4.0)
tags: [industry-analysis, five-forces, market-entry, profit-pool, strategist, pricing-power, competitive-strategy]
related: [apply-generic-competitive-strategy, apply-swot-analysis, apply-pestel-analysis, audit-market-entry-decision, apply-value-chain-analysis, design-competitive-analysis]
---

# Apply Porter's Five Forces

Read an industry's structure through its five competitive forces, rate each one on documented signals, and conclude where the profit pool sits and who is squeezing it.

## Why This Is Best Practice

**Adopted by:** Core curriculum at Harvard Business School and virtually every MBA strategy course; standard industry-analysis lens in McKinsey, BCG, and Bain engagements and in equity research initiation reports.
**Impact:** Explains why average profitability differs persistently between industries — structure, not management effort, sets the ceiling on pricing power — so entry, pricing, and partnership decisions are made against the real constraint rather than against the nearest rival.
**Why best:** SWOT and competitor matrices describe one firm or a list of rivals; five forces describes what the structure does to everyone who plays, including threats from outside the current competitor set (entrants, substitutes, powerful suppliers). Porter's 2008 restatement also corrects the common misuses (treating it as a static checklist, adding "government" as a sixth force).

Sources: Porter, HBR 1979 and HBR 2008; Porter, *Competitive Strategy* (1980); Magretta, *Understanding Michael Porter* (HBR Press, 2012)

## Steps

### 1. Fix the boundary and the decision

Name the industry precisely — product scope and geography ("mid-market field-service software, North America", not "software"). Write the decision the analysis must support (enter, exit, price, partner, acquire). An industry boundary drawn too wide averages away the structure; too narrow, and substitutes look like "other markets".

### 2. Plan the evidence before rating

For each force, list the signals you will look for and where: filings and annual reports (margins, concentration), analyst and trade coverage, pricing pages, funding and M&A databases, customer reviews, procurement practices. Separate what is documented (fact) from what you conclude (inference) from what you assume.

### 3. Rate each force with signals

Rate each weak / moderate / strong, with 2–4 documented signals per rating:

| Force | Signals that make it strong |
|-------|------------------------------|
| Rivalry among existing competitors | Many similar-size players, slow growth, high fixed costs, low differentiation, high exit barriers, price wars |
| Threat of new entrants | Low scale economies, low switching costs, easy channel access, little brand or regulatory moat, recent entrants that survived |
| Threat of substitutes | A different product doing the same job at a better price-performance (include AI and do-it-yourself / do-nothing alternatives) |
| Buyer power | Concentrated buyers, standardized product, low switching cost, buyers able to integrate backward, purchase is a large share of buyer cost |
| Supplier power | Concentrated suppliers, unique inputs, high switching cost to change supplier, suppliers able to integrate forward (cloud, model, platform, and app-store dependencies count) |

A rating that cannot answer "how do you know?" is not a rating — mark it as an assumption.

### 4. Trace the profit pool

State where margin accrues in the value chain and which forces are extracting it: "Two hyperscalers (supplier power) and procurement-led enterprise buyers (buyer power) squeeze vendor gross margin; rivalry is moderate." This is the conclusion the whole analysis exists to reach.

### 5. Read the trend, not just the snapshot

For each force, note the direction over the next 2–3 years and the driver (consolidation, regulation, a technology shift). Use `apply-pestel-analysis` for the macro drivers feeding these shifts.

### 6. Translate into strategic options

For the decision named in step 1, list the moves the structure allows: position where forces are weakest, reshape a force (raise switching costs, build a channel, multi-source suppliers), or stay out. Hand off to `apply-generic-competitive-strategy` for positioning choices.

## Rules

- Analyze the industry, not your company — firm strengths and weaknesses belong in `apply-swot-analysis`.
- Every rating cites signals; never invent market shares, margins, or entrant names.
- Include substitutes from outside the category, including "do nothing" and in-house builds.
- Complements, government, and technology are factors that act through the five forces, not extra forces (Porter, 2008).
- End with the profit-pool conclusion and the decision implication — a diagram alone is not the output.

## Examples

**Market entry:** A workflow vendor considers entering clinical data management. Signals show three incumbents with long validation cycles (high switching cost, strong buyer lock-in to incumbents), regulatory qualification as an entry barrier, and moderate rivalry. Conclusion: entry threat to incumbents is weak, so a new entrant faces the same barrier — recommendation shifts from "enter" to "partner with an incumbent as an integration layer".

**Margin erosion:** A SaaS category's prices fell 30% in two years. Five forces shows the cause is a substitute (general-purpose AI assistants doing the core job) rather than rivalry, so cutting price further against named rivals would not restore margin; repositioning to the workflow the substitute cannot do would.

## Common Mistakes

- **Vibes ratings** — "buyer power: high" with no concentration or switching-cost evidence.
- **Boundary drift** — mixing consumer and enterprise segments whose structures differ.
- **Only counting direct rivals** — missing substitutes and powerful suppliers, the forces that usually surprise.
- **Static snapshot** — no view on which forces are strengthening.
- **Stopping at the chart** — no statement of where profit goes or what to do.

## When NOT to Use

- Nascent categories with no stable structure — map the landscape first and revisit when players and buyers settle.
- Assessing one company's position — use `apply-swot-analysis` or `apply-vrio`.
- Comparing named competitors feature by feature — use `design-competitive-analysis`.
