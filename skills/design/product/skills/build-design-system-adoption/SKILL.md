---
name: build-design-system-adoption
description: Use when a design system exists but product teams keep building their own buttons, modals, and colors — usage is low or uneven, teams say the system "doesn't fit" or "slows us down," and leadership asks why the investment isn't paying off.
source: Everett M. Rogers, "Diffusion of Innovations" (5th ed., 2003) — perceived attributes of innovations; Nathan Curtis (EightShapes), "Design Systems Adoption" essays (2016–2019); Alla Kholmatova, "Design Systems" (Smashing, 2017); Dan Mall, "Design That Scales" (Rosenfeld, 2023); owl-listener/designer-skills design-system-adoption (MIT)
tags: [design-system, adoption, enablement, diffusion-of-innovations, developer-experience, design-ops]
related: [build-design-system-governance, audit-design-token-usage, design-component-api, write-design-system-token]
---

# Build Design System Adoption

Treat the design system as a product whose users are designers and engineers: find out why teams don't use it, remove those barriers, make the right path the easiest path, and measure adoption so you know whether it is working.

## Why This Is Best Practice

**Adopted by:** Mature system teams (Shopify Polaris, IBM Carbon, Atlassian, GOV.UK) run office hours, migration support, usage tracking, and contribution programs rather than relying on mandates. Rogers' diffusion research is the standard model for why people take up a new practice.
**Impact:** A system no one adopts costs as much as one everyone adopts but returns none of the consistency, accessibility, or speed benefits. Adoption, not component count, is the measure of a system's value.
**Why best:** Mandates produce shallow compliance and local overrides. Rogers found uptake depends on perceived relative advantage, compatibility with existing work, low complexity, trialability, and observability — all things a system team can design for.

Sources: Rogers (2003); Curtis (EightShapes); Kholmatova (2017); Mall (2023)

## Steps

### 1. Diagnose the barrier per team

Interview a few non-adopting teams and inspect their code. Sort reasons into Rogers' attributes:
- **Relative advantage** — "ours is faster to build" (system is missing features or slower).
- **Compatibility** — wrong framework, version conflicts, doesn't match their product's needs.
- **Complexity** — hard to install, docs unclear, API awkward.
- **Trialability** — no way to try it on one screen without a full migration.
- **Observability** — teams can't see others succeeding with it.

### 2. Baseline adoption

Measure, per product: share of UI built from system components, system version in use, number of local overrides or forks, and hard-coded tokens. Code scanning beats surveys.

### 3. Fix the product before marketing it

Close the gaps the diagnosis found: missing variants, framework support, performance, docs with copy-paste examples, a starter template. A clear API and good defaults outweigh any launch campaign.

### 4. Lower the cost of starting

Offer incremental paths: tokens first, then primitives, then composites; codemods for migrations; pairing sessions where the system team migrates one screen with the product team.

### 5. Make success visible

Showcase teams that shipped faster, publish adoption dashboards, celebrate contributions back. Recruit an advocate inside each product team.

### 6. Create feedback and contribution loops

Office hours, a request channel with response-time targets, and a path for teams to contribute what they built so "doesn't fit" becomes "we added it."

### 7. Re-measure and iterate

Track adoption over time and per team; investigate laggards rather than averaging them away.

## Rules

- Diagnose before you promote — adoption problems are usually product problems.
- Measure adoption from code, not self-report.
- Offer incremental adoption; never require a big-bang migration.
- Every team has a named contact on the system team.
- Mandates come last, if at all, and only after the system meets teams' needs.

## Examples

**Compatibility barrier:** Mobile teams ignore the web-only library. Shipping the token layer as platform outputs (iOS, Android) gives them colors and spacing immediately; adoption of tokens rises before any components exist for them.

**Complexity barrier:** Engineers copy old modals because the system modal needs five props to open. A simpler default API plus a docs example ends most new copies.

## Common Mistakes

- **Launch-and-hope** — a big announcement with no migration support.
- **Mandating usage** of a system that lacks what teams need, driving overrides.
- **Counting components shipped** instead of components used.
- **Ignoring the loudest critics** — they usually name the real gaps.
- **No contribution path**, so teams that extend the system do it in private forks.

## When NOT to Use

- There is no system yet — build the foundations first.
- The problem is decision rights and versioning — use `build-design-system-governance`.
- You need a one-off inventory of hard-coded values — use `audit-design-token-usage`.
