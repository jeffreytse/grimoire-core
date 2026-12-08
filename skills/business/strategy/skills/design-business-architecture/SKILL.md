---
name: design-business-architecture
description: Use when strategy exists on slides but nobody can trace it to which capabilities, processes, data, and teams must change — or when IT, data, and application roadmaps are built without a shared map of how the business creates value, so investments don't line up with goals.
source: The Open Group, TOGAF Standard (ADM Phase B — Business Architecture); Business Architecture Guild, "A Guide to the Business Architecture Body of Knowledge" (BIZBOK Guide)
tags: [business-architecture, enterprise-architecture, togaf, strategy-execution, capability-mapping, business-it-alignment]
related: [design-business-capability-map, apply-value-chain-analysis, design-business-process-model, apply-business-model-canvas, apply-swot-analysis, design-organizational-structure, design-data-model, design-system-architecture]
---

# Design Business Architecture

Turn strategy into a structured map of the business — value, capabilities, processes, information and organization — and use the cross-links between them to drive data, application and technology architecture and investment priorities.

## Why This Is Best Practice

**Adopted by:** TOGAF, the most widely used enterprise architecture framework, places Business Architecture (ADM Phase B) before Data, Application and Technology Architecture, so business needs drive technology. The Business Architecture Guild's BIZBOK Guide codifies capability maps, value streams and their cross-mappings, and is used by enterprise architecture teams in banking, insurance, government and telecoms. Gartner identifies business architecture as a core practice for linking strategy to execution.
**Impact:** Without a business architecture, technology investments are justified project by project, so organizations commonly end up with duplicate systems supporting the same capability and strategic goals with no owning capability or funded change. Mapping goals to capabilities and capabilities to systems exposes those gaps and duplicates before money is spent.
**Why best:** The alternatives — going straight from strategy to a list of IT projects, or drawing system diagrams first — skip the stable description of what the business does. Capabilities change far more slowly than org charts, processes and systems, so anchoring on them gives a map that survives reorganizations and lets every architecture layer below trace back to strategy.

Sources: The Open Group, TOGAF Standard, 10th Edition — ADM Phase B; Business Architecture Guild, BIZBOK Guide

## Steps

### 1. Capture strategy as traceable goals

Write the direction (vision), 3–7 strategic goals and their measures, using inputs from `apply-swot-analysis`, `design-competitive-analysis` (five forces) and `apply-business-model-canvas`. Each goal must be measurable so later steps can trace to it.

### 2. Map how value is created and delivered

Model the value chain (`apply-value-chain-analysis`) and the main value streams: end-to-end sequences of stages that deliver a result to a stakeholder (e.g., "Acquire customer," "Fulfil order," "Resolve claim"). Name each stage by the value it delivers.

### 3. Build the capability map

Describe what the business does — independent of who or how — as a leveled capability map (`design-business-capability-map`). This is the backbone the other views link to.

### 4. Model the key processes

For the value-stream stages tied to strategic goals, model how work flows (`design-business-process-model`). Don't model every process — only those that change or matter for the goals.

### 5. Define the business information concepts

List the core business objects (customer, order, product, policy, claim…) with their definitions, owners and relationships. This becomes the input to the conceptual data model (`design-data-model`).

### 6. Map the organization

Map business units, roles and external partners to the capabilities they perform (`design-organizational-structure`, `design-raci-matrix`). Note where one capability is split across many units or has no owner.

### 7. Cross-map the views

| Matrix | Reveals |
|--------|---------|
| Goal × capability | Which capabilities must improve for each goal |
| Capability × value-stream stage | Which capabilities enable each stage |
| Capability × organization | Ownership gaps and overlaps |
| Capability × information | Which data each capability creates and uses |
| Capability × application | Duplicate systems, unsupported capabilities |

### 8. Prioritize and hand off

Heat-map capabilities by strategic importance and current maturity. Capabilities that are important and weak get investment. Hand these priorities to data, application and technology architecture (`design-system-architecture`) as requirements, and maintain the maps as the shared reference.

## Rules

- Every capability, process change or system investment traces to a strategic goal.
- Capabilities describe what the business does, never who does it or which system.
- Model processes only where they matter for the goals.
- Business architecture comes before data, application and technology architecture.
- Keep the maps maintained and owned; a one-time diagram decays.

## Examples

**Insurer with a "digital claims" goal:** Goal: settle 60% of simple claims within 24 hours. Value stream "Resolve claim" shows stages notify → assess → decide → pay. The capability map highlights "Claim Assessment" as high importance, low maturity. Capability × application shows three separate assessment tools across regions; capability × organization shows no single owner. Result: one owner appointed, one assessment platform funded, data architecture tasked with a shared claim data model.

## Common Mistakes

- **Starting with systems:** the map mirrors today's applications, not the business.
- **Org chart as capability map:** it breaks at the next reorganization.
- **Modeling everything:** months of diagrams nobody uses.
- **No traceability to goals:** the architecture can't justify any investment.
- **Shelfware:** maps built once and never updated or used in funding decisions.

## When NOT to Use

- Small businesses with one team and a handful of tools — a business model canvas and a simple process list are enough.
- Designing a single application's internal structure — use `design-system-architecture` and `apply-domain-driven-design`.
- Pure strategy formation — business architecture translates strategy; it doesn't create it.
