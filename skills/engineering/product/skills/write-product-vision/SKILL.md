---
name: write-product-vision
description: Use when a product team lacks a shared picture of the future it is building toward — roadmap debates keep reopening, teams optimize local features, new hires cannot say why the product exists — or when an existing vision statement is a slogan ("be the best platform for X") that nobody uses to make decisions.
source: Marty Cagan, "Inspired" (2nd ed., 2017) and "Empowered" (2020) — product vision and its principles; Roman Pichler, "Strategize" (2nd ed., 2022) — vision vs strategy; Geoffrey Moore, "Crossing the Chasm" (3rd ed., 2014) — vision/positioning distinction; Amazon working-backwards press release practice; phuryn/pm-skills product-vision (MIT)
tags: [product-vision, product-strategy, alignment, vision-statement, product-management, team-motivation]
related: [design-strategy-kernel, write-prfaq, design-north-star-metric, write-okrs, apply-jobs-to-be-done, write-positioning-statement]
---

# Write Product Vision

Describe the future you are trying to create for customers — 3 to 10 years out, grounded in a real customer problem, specific enough to say no with — and pair it with a few vision principles, so teams can make aligned decisions without asking permission.

## Why This Is Best Practice

**Adopted by:** Cagan (SVPG) treats the product vision as one of the two core inputs (with strategy) every empowered product team needs; Pichler's product strategy model starts from the vision; Amazon's working-backwards press release is a vision artifact written from the customer's future point of view.
**Impact:** A usable vision lets teams resolve trade-offs locally, gives recruits a reason to join, and anchors strategy and OKRs to one direction. Without it, roadmaps become stakeholder request lists and each team optimizes its own metric.
**Why best:** Mission statements are too abstract to decide anything, and roadmaps are too concrete to inspire or survive learning. A vision sits between: concrete about the customer outcome, silent about the solution details.

Sources: Cagan, *Inspired* (2017), *Empowered* (2020); Pichler, *Strategize* (2022); Moore, *Crossing the Chasm* (2014); Bryar & Carr, *Working Backwards* (2021)

## Steps

### 1. Start from the customer problem, not the product

Write who the customer is and what is painful or impossible for them today. Use research evidence (interviews, data), not internal assumptions. If you cannot name the problem, run discovery first.

### 2. Describe the future state from the customer's side

Answer: "When we succeed, what is different in this customer's life or work?" Describe outcomes the customer would notice ("Small clinics close their books in one hour a month"), not features ("AI-powered ledger").

### 3. Pick a horizon

Typically 3–10 years — far enough that it needs several releases and some invention, near enough that the team believes it. A vision achievable next quarter is a roadmap item; one that needs a miracle is a fantasy.

### 4. Draft 3–5 versions and test each

Write one-sentence variants. Test each against:

| Test | Question |
|------|----------|
| Customer-centric | Is the customer, not the company, the subject? |
| Inspiring | Would an engineer leave a good job to work on this? |
| Decidable | Can it rule out an attractive but off-vision idea? |
| Solution-agnostic | Could several different products fulfill it? |
| Credible | Do we have a plausible reason to believe we can get there? |

### 5. Add vision principles

Write 3–7 principles that encode beliefs and trade-offs: "When privacy and convenience conflict, we choose privacy." Principles turn the vision into a decision tool.

### 6. Make it tangible

Support the sentence with a short narrative, a future press release, or a storyboard/visiontype of the customer experience. People align on concrete pictures, not adjectives.

### 7. Connect it downstream and revisit

Show how strategy (where to focus next), the north star metric, and OKRs ladder up to the vision. Revisit when strategy changes materially — the vision should change rarely; strategy and roadmap often.

## Rules

- Customer outcome in the sentence; no feature names, no technology buzzwords.
- One sentence a new hire can repeat; the supporting narrative carries detail.
- Every vision is paired with principles that state real trade-offs.
- Vision is not strategy: it says where, strategy says which path and what not to do.
- Evangelize continuously — a vision shown once in a slide deck does nothing.

## Examples

**Weak:** "Be the leading AI-powered platform for finance teams." — company-centric, generic, rules nothing out.
**Strong:** "Every small business owner knows exactly where their money is and what to do next — without an accountant on call." Principles: "Explain every number in plain language"; "Never require the owner to learn accounting terms"; "Accuracy beats speed when they conflict." An idea to add a complex multi-entity consolidation module for enterprises is now visibly off-vision.

**Making it tangible:** The team writes a 1-page future press release dated four years out, quoting a bakery owner who stopped dreading month-end. Engineering uses it to justify investing in data-import reliability before new reports.

## Common Mistakes

- **Mission in disguise:** "Empower people everywhere" — true of every company, guides nothing.
- **Roadmap in disguise:** a list of features with a date.
- **Company-centric:** "Become a $1B business" is a goal, not a vision customers care about.
- **No principles:** without trade-offs, every idea can claim to fit.
- **Written by one executive in isolation** and announced, so nobody owns it.

## When NOT to Use

- You need the plan to get there — use `design-strategy-kernel` and then a roadmap.
- You need a market-facing message — use `write-positioning-statement`.
- Early-stage idea with no validated customer problem — do discovery (`apply-jobs-to-be-done`) first.
