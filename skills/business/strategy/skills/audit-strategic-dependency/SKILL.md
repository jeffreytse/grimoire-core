---
name: audit-strategic-dependency
description: Use when a business, team, or product relies on outside parties — a single supplier, platform, cloud vendor, channel, investor, or key partner — for capabilities central to its success, and you need to decide what must be built and controlled internally versus what can safely be sourced.
source: Mao Zedong — 独立自主、自力更生 (independence and self-reliance, outside help as a supplement), e.g. "We Must Learn to Do Economic Work" (1945); C.K. Prahalad & Gary Hamel, "The Core Competence of the Corporation," HBR (1990); Peter Kraljic, "Purchasing Must Become Supply Management," HBR (1983); Jeffrey Pfeffer & Gerald Salancik, "The External Control of Organizations" (1978)
tags: [strategic-dependency, self-reliance, core-competence, supplier-risk, platform-risk, make-or-buy]
related: [apply-dependency-trap, design-vendor-risk-assessment, apply-power-mapping, design-alliance-strategy, apply-swot-analysis]
---

# Audit Strategic Dependency

Map every outside party your success depends on, rate how critical and how replaceable each is, keep core capabilities under your own control, and treat external help as a supplement with a fallback — not a foundation.

## Why This Is Best Practice

**Adopted by:** Resource dependence theory (Pfeffer & Salancik) shows that organizations depending on scarce external resources lose control to their providers. Prahalad & Hamel's core competence concept guides firms to keep the capabilities that differentiate them in-house; the Kraljic matrix is standard in procurement for classifying strategic vs routine supplies. Mao's principle of independence and self-reliance (独立自主、自力更生) — rely mainly on your own efforts, seek outside help as a supplement — framed China's development strategy.
**Impact:** Single points of external dependency have repeatedly caused failures: firms built on one platform's API or algorithm lost most traffic overnight when policies changed, and semiconductor shortages in 2021 halted auto production. Firms that keep core capabilities and multiple sources recover faster and negotiate from strength.
**Why best:** The alternatives — outsource everything to the cheapest provider, or build everything in-house — either surrender control of what matters or waste resources on commodities. A dependency audit targets independence where it matters.

Sources: Pfeffer & Salancik, *The External Control of Organizations* (1978); Prahalad & Hamel, HBR (May–June 1990); Kraljic, HBR (Sept 1983)

## Steps

### 1. List all external dependencies

Suppliers, platforms (app stores, marketplaces, search, social), cloud and SaaS vendors, distribution channels, funding sources, key partners, and key individuals.

### 2. Rate criticality and replaceability

| Dependency | Criticality (impact if lost) | Replaceability (time, cost to switch) | Leverage they hold |
|-----------|------------------------------|----------------------------------------|--------------------|
| Marketplace X (70% sales) | High | Low (12+ months) | High |
| Payment processor | High | Medium (4 weeks) | Medium |
| Office cleaning | Low | High | Low |

### 3. Identify your core capabilities

Which capabilities differentiate you or determine survival? These must be owned or controlled — skills, data, customer relationships, key IP.

### 4. Classify each dependency

- **Core + irreplaceable:** high risk → build internal capability or multi-source.
- **Critical but replaceable:** keep a tested fallback and exit plan.
- **Non-core commodity:** outsource freely.

### 5. Plan to reduce dangerous dependencies

Own the customer relationship (email list, direct channel), add second suppliers, abstract vendor-specific interfaces, develop in-house skills, and build cash buffers to reduce funder leverage.

### 6. Use outside help without surrendering control

Accept partners, investors and vendors for speed — with contracts, data portability and exit clauses that keep decision rights with you. Review the map yearly.

## Rules

- Rely mainly on your own capabilities for what's core.
- No single external party should be able to end the business.
- Every critical dependency has a tested fallback.
- Own the customer relationship and key data.
- Outsource commodities; keep differentiators.

## Examples

**Marketplace seller:** A brand gets 70% of sales from one marketplace. Audit rates it critical and hard to replace. Plan: build a direct-to-consumer site, collect customer emails with consent, list on a second marketplace, and target under 40% from any one channel within 18 months.

**Startup AI feature:** A product depends on one model API. Fallback: abstract the provider interface, test a second provider quarterly, and keep evaluation data in-house.

## Common Mistakes

- **Autarky:** building commodities in-house at high cost.
- **Ignoring platforms:** treating channel owners as neutral.
- **Paper fallbacks:** backup suppliers never tested.
- **Giving away the customer:** platform owns all contact.
- **One-time audit:** dependencies shift as the business grows.

## When NOT to Use

- Very early experiments where speed matters more than resilience.
- Detailed vendor due diligence — use `design-vendor-risk-assessment`.
- Deliberately creating dependency in others — see `apply-dependency-trap`.
