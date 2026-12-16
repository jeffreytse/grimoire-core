---
name: build-design-system-governance
description: Use when several teams depend on or contribute to a shared design system and nobody can say who approves a new component, how a breaking change is announced, or when a deprecated pattern is removed — so teams fork components, the library and product drift apart, and upgrades break screens without warning.
source: Nathan Curtis (EightShapes), "Team Models for Scaling a Design System" (2015) and "Defining Design System Contributions" (2017); Alla Kholmatova, "Design Systems" (Smashing, 2017); Brad Frost, "Atomic Design" (2016); Tom Preston-Werner, Semantic Versioning 2.0.0 (semver.org); owl-listener/designer-skills design-system-governance, version-control-strategy (MIT)
tags: [design-system, governance, contribution-model, semantic-versioning, deprecation, design-ops, consistency]
related: [build-design-system-adoption, audit-design-token-usage, write-design-system-token, design-component-state-matrix, write-changelog, design-contribution-standard]
---

# Build Design System Governance

Decide who owns the system, how changes are proposed and accepted, how releases are versioned, and how things are deprecated, then publish those rules so every consuming team can depend on the system without fear.

## Why This Is Best Practice

**Adopted by:** Large public systems — Salesforce Lightning, IBM Carbon, Shopify Polaris, GOV.UK Design System, Atlassian — publish contribution guides, semver releases, and changelogs. Nathan Curtis's solitary / centralized / federated team models are the common vocabulary for ownership.
**Impact:** Without governance, the system becomes either a bottleneck (one team approves everything slowly) or a free-for-all (near-duplicate components). Both push product teams to fork, and forks are where consistency and accessibility fixes stop reaching users.
**Why best:** A design system is a product with internal customers. Explicit decision rights and a versioning contract let consumers plan upgrades and let contributors know their work will be accepted — the alternative is informal favors and surprise breakage.

Sources: Curtis (2015, 2017); Kholmatova (2017); Frost (2016); semver.org; GOV.UK Design System contribution criteria

## Steps

### 1. Pick an ownership model

- **Centralized** — a dedicated team builds everything; high consistency, risk of bottleneck.
- **Federated** — product teams contribute, a small council reviews; fast, needs strong review standards.
- **Hybrid** — core team owns foundations (tokens, primitives); product teams own domain components in an "extended" tier.

Write down which tier each existing component belongs to and who its owner is.

### 2. Define the contribution path

Proposal (use case, screens where it appears, why existing parts don't fit) → triage (is it generalizable? does something similar exist?) → design and spec (states, variants, tokens, accessibility) → review (design, accessibility, engineering) → build and document → release → announce. Publish acceptance criteria so contributors can self-check before proposing — e.g. "used in at least two products."

### 3. Set a versioning contract

Use semantic versioning for code and libraries: patch = fixes, minor = additive and backward compatible, major = breaking (renamed props, removed components, changed behavior). Tag every release, keep a human-readable changelog, and version the design library in step with the code library so a component means the same thing in both.

### 4. Write the deprecation policy

Announce deprecation in the release that ships the replacement; give a migration guide; keep the deprecated item working for at least one minor cycle; surface warnings where consumers work (console warnings, library annotations); state the removal version and date.

### 5. Define decision rights for disagreements

Who can say no to a contribution, who breaks ties, and how a product team can ship a local exception (a "snowflake") without forking — usually: allowed, labelled, and reviewed for promotion later.

### 6. Run a regular cadence

Hold a recurring triage/review session, publish a roadmap, and review governance itself periodically. Track signals like open request age, number of local overrides, and version spread across consumers.

## Rules

- Every component has a named owner.
- No breaking change ships outside a major version.
- Nothing is removed without a deprecation period and a migration path.
- Acceptance criteria are written down before a contribution is reviewed.
- Design library and code library releases share version numbers and changelog.

## Examples

**Federated contribution:** The payments team needs a card-number input. They file a proposal showing it appears in checkout and billing. Triage finds the existing text field plus a mask covers it, so the outcome is a new variant (minor release) rather than a new component.

**Breaking change done right:** Renaming `Button` prop `kind` to `variant` ships in 4.0 with a codemod, a deprecation warning added in 3.6, and a changelog entry: "Deprecated in 3.6, removed in 4.0 (Q3)."

## Common Mistakes

- **Governance by gatekeeping** — every change waits on one overloaded team, so product teams fork.
- **Silent breaking changes** in minor releases.
- **Deprecating without a replacement** or migration guide.
- **Design files and code on different versions**, so designers spec components engineering no longer has.
- **Rules nobody published** — governance that lives in one person's head.

## When NOT to Use

- A single team owns both the system and the only product — lightweight conventions suffice.
- You need to increase usage of an already-governed system — use `build-design-system-adoption`.
- You are naming or structuring tokens themselves — use `write-design-system-token`.
