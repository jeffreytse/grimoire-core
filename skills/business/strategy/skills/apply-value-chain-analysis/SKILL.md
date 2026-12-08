---
name: apply-value-chain-analysis
description: Use when trying to understand where a business actually creates value or margin — before a cost-cutting program, outsourcing decision, differentiation strategy, or supply-chain change — and the analysis needs to go below company-level profit to the individual activities that drive cost and customer value.
source: Michael E. Porter, "Competitive Advantage — Creating and Sustaining Superior Performance" (Free Press, 1985)
tags: [value-chain, competitive-advantage, cost-drivers, differentiation, outsourcing-decision, porter]
related: [design-business-architecture, design-competitive-analysis, apply-swot-analysis, apply-vertical-integration-strategy, design-business-capability-map]
---

# Apply Value Chain Analysis

Break the business into Porter's primary and support activities, find the cost and differentiation drivers in each, and use the linkages between them to decide where to build advantage.

## Why This Is Best Practice

**Adopted by:** Porter's value chain is a standard framework in strategy education (taught in MBA strategy courses at Harvard, INSEAD, Wharton and others) and in consulting practice at McKinsey, BCG and Bain for cost and differentiation analysis. It underpins supply-chain and outsourcing decisions and is referenced by TOGAF and the BIZBOK Guide for value-based business architecture.
**Impact:** Porter showed that competitive advantage comes from performing specific activities either at lower cost or in a way that creates more buyer value than competitors — and that company-level averages hide which activities do this. Analyzing activities separately is what lets a firm cut cost where it doesn't affect customers and invest where it does.
**Why best:** The alternative — cutting costs or investing across the board — treats every activity as equally important. Activity-level analysis exposes where margin is actually earned, what to keep in-house versus outsource, and the linkages (e.g., better procurement reducing service costs) that a department-by-department view misses.

Sources: Porter, "Competitive Advantage" (1985), chapters 2–4

## Steps

### 1. Define the business unit and its customer

Analyze one business unit with one competitive position; a diversified company has several value chains. State who the buyer is and what they value.

### 2. List the activities

| Primary activities | Support activities |
|--------------------|--------------------|
| Inbound logistics — receiving, storing inputs | Firm infrastructure — finance, legal, planning, quality |
| Operations — turning inputs into product/service | Human resource management |
| Outbound logistics — delivering to buyers | Technology development — R&D, process and IT improvement |
| Marketing and sales | Procurement — buying inputs |
| Service — support after the sale | |

Adapt names to the industry (a software firm's "operations" is development and hosting). Split activities that differ in economics.

### 3. Assign costs and assets to each activity

Estimate each activity's share of total cost and assets. Precision matters less than relative size; use management accounts or activity-based costing where available.

### 4. Find the cost drivers

For each major activity, identify what drives its cost: scale, utilization, learning, location, linkages, policy choices, timing. Compare with the best competitor where possible.

### 5. Find the differentiation drivers

For each activity, ask how it affects what the buyer values (quality, speed, reliability, convenience, brand). Mark the activities that buyers actually notice and pay for.

### 6. Map the linkages

Identify where one activity affects another's cost or value — e.g., higher-quality components (procurement) lower warranty costs (service); faster design (technology) shortens time to market (marketing). Linkages are often the hardest advantage for competitors to copy.

### 7. Decide where to act

| Finding | Action |
|---------|--------|
| High cost, low buyer value | Simplify, automate, or outsource |
| High buyer value, competitive edge | Invest and protect |
| Strong linkage | Coordinate across departments; don't optimize one side alone |
| Activity weaker than best competitor and not differentiating | Benchmark and fix, or buy in |

## Rules

- One value chain per business unit with a distinct competitive position.
- Analyze activities, not departments or the whole firm.
- Every activity gets a cost driver and a differentiation assessment.
- Look for linkages before cutting any activity.
- Decide based on cost and buyer value together.

## Examples

**Furniture retailer:** Outbound logistics (home delivery and assembly) is 18% of cost but drives most negative reviews. Customers value delivery speed and assembly. Procurement's flat-pack sourcing links to logistics cost. Decisions: keep delivery in-house and invest in route planning (differentiating), outsource back-office payroll (no buyer value), and change packaging specs with suppliers to reduce damage in delivery (linkage).

## Common Mistakes

- **Using the org chart:** departments mix activities with different economics.
- **Cost only:** ignoring which activities create buyer value leads to cutting the wrong ones.
- **Ignoring linkages:** cheaper inputs that raise service costs.
- **One chain for a diversified firm:** averages hide each unit's position.
- **Stopping at the diagram:** the value is in decisions, not the boxes.

## When NOT to Use

- Mapping what the business does for architecture purposes — use `design-business-capability-map`.
- Analyzing industry attractiveness — use five forces in `design-competitive-analysis`.
- Platform or network businesses where value comes mostly from interactions between users — value-network models fit better.
