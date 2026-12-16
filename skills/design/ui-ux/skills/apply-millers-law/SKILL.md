---
name: apply-millers-law
description: Use when users must hold information in mind while using an interface — long flat menus, ungrouped form fields, unformatted codes and numbers, multi-step wizards, comparison screens — or when someone proposes a "max 7 items" rule and you need the correct, chunking-based reading of working-memory limits.
source: George A. Miller, "The Magical Number Seven, Plus or Minus Two", Psychological Review 63 (1956); Nelson Cowan, "The Magical Number 4 in Short-Term Memory", Behavioral and Brain Sciences 24 (2001); Chase & Simon, "Perception in Chess", Cognitive Psychology (1973) — expertise and chunk size; John Sweller, "Cognitive Load During Problem Solving", Cognitive Science (1988); Nielsen Norman Group, "How Chunking Helps Content Processing"; Jon Yablonski, "Laws of UX" (O'Reilly, 2nd ed. 2024); owl-listener/designer-skills millers-law (MIT)
tags: [chunking, working-memory, cognitive-load, information-grouping, form-design, navigation-design]
related: [design-cognitive-load-reduction, apply-gestalt-principles, apply-hicks-law, apply-progressive-disclosure, design-form-layout]
---

# Apply Miller's Law

Reduce what users must hold in working memory by grouping information into a few meaningful, labeled chunks and by keeping needed information visible — rather than by enforcing an arbitrary item count.

## Why This Is Best Practice

**Adopted by:** Miller (1956) observed that immediate memory spans cluster around "seven, plus or minus two" chunks and that recoding into chunks extends what people can handle. Cowan (2001) reviewed later evidence and placed the limit for unrehearsed chunks nearer four. Chunking is standard in interface conventions: formatted phone and card numbers, grouped settings, sectioned forms, and phased progress steps.
**Impact:** When an interface requires users to remember codes, compare options across screens, or scan long undifferentiated lists, errors and abandonment rise; chunked, visible information lowers that load.
**Why best:** The durable insight is chunking plus recognition over recall, not a magic number. Misusing "7 ± 2" as a menu cap is widely criticized (NN/g); grouping by meaning helps regardless of the exact capacity and scales with user expertise (Chase & Simon).

Sources: Miller (1956); Cowan (2001); Chase & Simon (1973); Sweller (1988); NN/g; Yablonski, *Laws of UX* (2024)

## Steps

### 1. Find where users must remember, not just see

Trace the task and mark points where information must be carried across time or screens: codes from email, options compared across tabs, earlier choices needed later.

### 2. Eliminate the memory requirement first

Keep needed information visible (show the order summary while paying, let codes be pasted or auto-filled, show comparisons side by side). Recognition beats recall.

### 3. Chunk what remains

Group related items into a small number of labeled sets — aim for few groups of few items, guided by meaning rather than counts:
- Format strings: `4821 9930 1207 5582`, `ABC-123-XYZ`.
- Group form fields under headings (Contact, Shipping, Payment).
- Group menu items by category with headings or dividers.

### 4. Make chunks visible

Use proximity, whitespace, headings, and containers so the grouping is perceived (see `apply-gestalt-principles`).

### 5. Sequence across steps when needed

Split long processes into a few named phases, each completable as a unit, with progress shown by phase rather than by raw step count.

### 6. Calibrate to expertise

Experts chunk larger units; dense dashboards for professionals can hold more per group than consumer onboarding. Confirm with task-based testing.

## Rules

- Remove recall before optimizing recall.
- Group by meaning; never truncate to hit a number.
- Label every chunk.
- Format long numbers and codes into short groups.
- Do not cite "7 items" as a design limit.

## Examples

**Verification code:** A 9-character code was displayed as one string and users mistyped it. Displayed as `482-993-120`, with paste and one-time-code autofill supported.

**Settings page:** 28 toggles in one list. Regrouped into 5 labeled sections (Notifications, Privacy, Appearance, Accounts, Advanced), with Advanced collapsed.

## Common Mistakes

- **Capping menus at seven** and hiding needed items to comply.
- **Applying the limit to visible items** — scanning a visible list is not a memory task.
- **Arbitrary chunks** (splitting by count, not meaning) that add load.
- **Requiring cross-screen memory** that a summary panel would remove.

## When NOT to Use

- Reducing the number of choices to speed decisions — use `apply-hicks-law`.
- Deferring rarely-used options — use `apply-progressive-disclosure`.
- Instructional or learning material design — use `design-cognitive-load-reduction`.
