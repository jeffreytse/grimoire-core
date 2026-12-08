---
name: design-business-capability-map
description: Use when the organization needs a stable, shared picture of what the business does — to plan investments, rationalize systems, assign ownership, or plan a merger or transformation — and current views are org charts, process lists, or system inventories that change with every reorganization.
source: Business Architecture Guild, BIZBOK Guide (capability mapping); The Open Group, TOGAF Standard (Business Capabilities guide); Gartner business capability modeling guidance
tags: [capability-map, business-capability, business-architecture, investment-planning, application-rationalization, heat-map]
related: [design-business-architecture, apply-mece, apply-value-chain-analysis, design-organizational-structure, design-system-architecture]
---

# Design Business Capability Map

Describe what the business does as a leveled, non-overlapping set of capabilities — named by outcome, free of org and system names — then heat-map them to decide where to invest.

## Why This Is Best Practice

**Adopted by:** Capability mapping is a core technique in the BIZBOK Guide and TOGAF's Business Capabilities guide, and is standard practice in enterprise architecture teams at large banks, insurers, governments and telecoms. Enterprise architecture tools (LeanIX, Ardoq, BiZZdesign, ServiceNow APM) build their portfolio analysis around capability maps, and Gartner recommends business capability modeling for strategic planning.
**Impact:** Because capabilities are defined by what is done rather than by who or how, a capability map stays largely stable through reorganizations and system replacements, so it can be reused across years of planning. Mapping applications to capabilities routinely exposes several systems serving the same capability — a direct basis for rationalization and cost reduction.
**Why best:** Org charts change with each reorganization, process models change with each improvement, and system inventories change with each project. A capability map is the stable layer underneath, so investment, ownership and system decisions made against it don't need redoing every time the organization changes.

Sources: Business Architecture Guild, BIZBOK Guide; The Open Group, TOGAF Series Guide "Business Capabilities"; Gartner, business capability modeling guidance

## Steps

### 1. Set scope and purpose

Decide the scope (whole enterprise, one business unit) and the decision the map will support (investment planning, application rationalization, M&A integration). The purpose sets how deep to go.

### 2. Name capabilities correctly

| Rule | Good | Bad |
|------|------|-----|
| Noun-based, describes *what* | Customer Onboarding | Onboard customers via portal (how) |
| No org names | Payment Processing | Finance Ops Team |
| No system names | Inventory Management | SAP MM |
| Stable over time | Product Pricing | 2025 Pricing Project |
| Has a clear outcome | Claim Settlement | Claims Stuff |

Write a one-sentence definition for each capability.

### 3. Build levels top-down

- **Level 1 (10–20):** broad areas, often grouped as strategic, core (customer-facing, value-creating) and supporting.
- **Level 2 (3–10 per L1):** main capabilities within each area.
- **Level 3:** only where a decision needs that detail.

Use a reference model for your industry (BIZBOK industry maps, BIAN for banking, eTOM for telecoms) as a starting point, then adapt.

### 4. Check MECE at each level

Children of a capability must together cover it fully, with no overlaps between siblings (`apply-mece`). Every capability appears once.

### 5. Validate with the business

Walk through the map with business leaders: "Is there anything we do that isn't on this map? Is anything here something we don't do?" Fix gaps and duplicates.

### 6. Heat-map for decisions

Rate each capability on strategic importance (differentiating / core / commodity) and current maturity or performance (1–5). Color the map.

| Importance × maturity | Action |
|-----------------------|--------|
| High importance, low maturity | Invest — top priority |
| High importance, high maturity | Protect and sustain |
| Low importance, low maturity | Fix cheaply or outsource |
| Low importance, high maturity | Avoid over-investing |

### 7. Link and maintain

Map applications, owners and costs to capabilities. Assign a map owner and review it annually or at major strategy changes.

## Rules

- Capabilities describe what, never how, who, or which system.
- Every capability has a one-sentence definition.
- Siblings are mutually exclusive and collectively exhaustive.
- Go to level 3 only where a decision needs it.
- Use the heat-map to drive decisions, not as decoration.

## Examples

**Retail bank, application rationalization:** Level-1 "Payments" splits into Payment Initiation, Payment Processing, Payment Clearing and Settlement, and Payment Investigation. Mapping applications shows four systems supporting Payment Investigation across regions. The capability is rated core, maturity 2. Decision: consolidate on one platform, saving licensing and support costs.

## Common Mistakes

- **Mirroring the org chart:** the map breaks at the next reorganization.
- **Process steps as capabilities:** "Receive order, check stock, ship" are steps of how, not what.
- **Too deep too early:** level-4 maps nobody maintains.
- **Overlapping capabilities:** the same work appears twice and gets funded twice.
- **No heat-map:** a pretty picture that drives no decision.

## When NOT to Use

- Describing how work flows step by step — use `design-business-process-model`.
- Small organizations where everyone knows what everyone does.
- Designing team structure — the capability map informs it, but use `design-organizational-structure` for the design.
