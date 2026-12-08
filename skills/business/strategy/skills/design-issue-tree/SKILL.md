---
name: design-issue-tree
description: Use when a problem or goal is too big to tackle directly — "why is revenue down?", "how do we cut costs 15%?", "should we enter this market?" — and the team needs to break it into smaller parts with no gaps and no overlaps, see how the parts relate, and decide which ones to analyze.
source: Barbara Minto, "The Pyramid Principle" (1987); Charles Conn & Robert McLean, "Bulletproof Problem Solving" (Wiley, 2018); Ethan Rasiel, "The McKinsey Way" (1999)
tags: [issue-tree, logic-tree, mece, problem-decomposition, hypothesis-tree, structured-thinking]
related: [apply-seven-step-problem-solving, apply-mece, apply-pareto-prioritization, apply-pyramid-principle, diagnose-ecommerce-sales-decline]
---

# Design Issue Tree

Break a problem into a tree of mutually exclusive, collectively exhaustive branches — by formula, by question, or by hypothesis — until each leaf can be answered by a specific analysis.

## Why This Is Best Practice

**Adopted by:** Issue trees (also called logic trees) are standard practice at McKinsey, BCG and Bain and are documented in Minto's "The Pyramid Principle," Rasiel's "The McKinsey Way" and Conn & McLean's "Bulletproof Problem Solving." They are taught in consulting case-interview preparation and MBA problem-solving courses, and the driver-tree form is standard in corporate finance and performance management.
**Impact:** A MECE tree guarantees that every possible cause or lever is covered once — nothing is missed, nothing is analyzed twice — and makes the 80/20 cut visible, so teams spend analysis only on the branches that matter. Formula-based (driver) trees also let teams quantify each branch's contribution directly.
**Why best:** The alternative — brainstorming a flat list of ideas — produces overlapping items, misses whole categories, and gives no way to see which part of the problem dominates. A tree shows structure, relationships and size, which is what prioritization needs.

Sources: Minto, "The Pyramid Principle" (1987); Rasiel, "The McKinsey Way" (1999); Conn & McLean, "Bulletproof Problem Solving" (2018)

## Steps

### 1. Write the root question

One specific question at the top: "Why did online sales fall 18% in Q3?" or "How can we cut operating costs 15% by year-end?" A vague root produces a vague tree.

### 2. Choose the tree type

| Type | Branches are | Use when | Example first split |
|------|--------------|----------|---------------------|
| Driver (formula) | Math components | The outcome is a number | Profit = revenue − cost |
| Diagnostic (why) | Possible causes | Finding the cause of a problem | Demand fell / supply fell / measurement changed |
| Solution (how) | Options or levers | Finding ways to reach a goal | Cut volume / cut price / cut waste |
| Hypothesis | Conditions that must be true | Testing a proposed answer early | Market large enough / we can win share / it's profitable |

### 3. Split each level MECE

Each node's children must together fully cover it (collectively exhaustive) and must not overlap (mutually exclusive). Reliable splits: formula, process steps, segments (customer, region, product), internal vs external, or opposites. Check with `apply-mece`.

### 4. Go deep enough, no deeper

Keep splitting until each leaf is specific enough to answer with one analysis or data source ("Has mobile checkout conversion fallen?"). Usually 3–4 levels; 2–5 children per node.

### 5. Size and prioritize branches

Put numbers on branches where possible (driver trees) or estimate impact and ease. Mark the few branches to analyze (`apply-pareto-prioritization`) and cross out the rest with a reason.

### 6. Attach analyses and update

For each priority leaf, note the analysis, data source and owner. As results arrive, prune branches that are ruled out and expand ones that turn out to matter.

## Rules

- One specific question at the root.
- Children of every node are MECE.
- Use one splitting logic per level.
- Stop when each leaf can be answered by a specific analysis.
- Prune branches explicitly, with a reason.

## Examples

**Driver tree — "Why did online sales fall 18%?"**
```
Sales
├── Sessions (flat)
├── Conversion rate (−20%)  ← priority
│   ├── Desktop (flat)
│   └── Mobile (−35%)
│       ├── Product → cart (flat)
│       └── Cart → purchase (−50%)  ← analyze checkout change
└── Average order value (+2%)
```
The tree locates the problem in mobile checkout before any solution is discussed.

## Common Mistakes

- **Overlapping branches:** "marketing" and "social media" at the same level.
- **Missing a branch:** splitting causes into "price" and "product" and forgetting distribution.
- **Mixed logic at one level:** "Asia, Europe, online" mixes geography and channel.
- **Too deep:** leaves so small no one will analyze them.
- **Building the tree after deciding the answer:** branches chosen to confirm a preference.

## When NOT to Use

- Problems with a known, single obvious cause — fix it.
- Creative ideation where structure too early limits options — brainstorm first, then organize ideas into a tree.
- Systems with strong feedback loops where parts can't be separated cleanly — use `design-feedback-loops`.
