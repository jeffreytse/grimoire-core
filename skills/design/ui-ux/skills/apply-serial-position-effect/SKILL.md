---
name: apply-serial-position-effect
description: Use when ordering items users scan or must remember — navigation menus, tab bars, feature lists, pricing tiers, onboarding steps, carousels, search results — and important items sit in the middle where they get overlooked, or users later recall only the first and last things they saw.
source: Hermann Ebbinghaus, "Über das Gedächtnis" (1885); Bennet Murdock, "The Serial Position Effect of Free Recall", Journal of Experimental Psychology 64 (1962); Glanzer & Cunitz, "Two Storage Mechanisms in Free Recall", Journal of Verbal Learning and Verbal Behavior (1966); Nielsen Norman Group, "Serial Position Effect" and F-shaped scanning research; Jon Yablonski, "Laws of UX" (O'Reilly, 2nd ed. 2024); owl-listener/designer-skills serial-position-effect (MIT)
tags: [primacy-effect, recency-effect, list-ordering, navigation-design, memory, information-architecture]
related: [design-navigation-patterns, apply-hicks-law, apply-millers-law, apply-peak-end-experience-design, design-visual-hierarchy]
---

# Apply Serial Position Effect

Put the items users most need to notice or remember at the start and end of a sequence, put routine items in the middle, and when middle items matter, break the sequence or add emphasis so they escape the low-recall valley.

## Why This Is Best Practice

**Adopted by:** The serial position curve — better recall for early items (primacy) and recent items (recency) than for middle items — is one of the most replicated findings in memory research, from Ebbinghaus through Murdock (1962) and Glanzer & Cunitz (1966). Product conventions reflect it: primary destinations first in navigation, account/settings last; mobile tab bars place Home first and Profile last; NN/g eye-tracking shows scanning attention concentrates at the start of lists and lines.
**Impact:** In long menus, feature lists, and carousels, middle items get less attention and are recalled less, so placing a key action there reduces its discovery and use.
**Why best:** Ordering is a free design lever — no new UI, only placement — and it aligns layout with how attention and memory already work.

Sources: Ebbinghaus (1885); Murdock (1962); Glanzer & Cunitz (1966); NN/g research articles; Yablonski, *Laws of UX* (2024)

## Steps

### 1. Rank the items by importance to the user

Use task frequency, business priority, and research, not internal org structure. Identify the one or two items users must notice or remember.

### 2. Anchor the ends

Place the most important item first. Place the second most important or the conventional "exit/self" item (account, settings, checkout, summary) last.

### 3. Fill the middle with routine items

Put lower-priority or easily searchable items in the middle. Keep the middle short — the valley deepens as lists grow.

### 4. Break long sequences into groups

If more than a handful of items matter, split into labeled groups; each group gets its own beginning and end (see `apply-millers-law`).

### 5. Rescue middle items that must stay there

When convention or logic forces an important item into the middle (alphabetical lists, chronological feeds), add distinctive emphasis, a pinned/favorite slot, or search rather than relying on position.

### 6. Sequence flows for memorable ends

In multi-step flows, open with the value proposition and close with a clear resolution and summary. Required administrative steps go in the middle.

### 7. Verify with behavior

Check click-through by position, or run a recall/first-click study, to confirm key items are noticed after reordering.

## Rules

- Most important first; second-most important or conventional anchor last.
- Never bury a primary action in the middle of a long list.
- Respect established conventions (logout last) over clever reordering.
- Long lists get grouped, not just reordered.
- Reorder deliberately and rarely — constant reshuffling breaks spatial memory.

## Examples

**Mobile tab bar:** Five tabs had "Create" in position 3 by accident of development order. Usage data showed it was the core action; it was made a distinct center button (emphasis rescues the middle position), with Home first and Profile last.

**Pricing feature list:** Each tier listed 12 features with the differentiators in the middle. Reordered so differentiators lead each list and the support/guarantee line closes it; commodity features moved to a collapsible "All features" section.

## Common Mistakes

- **Ordering by internal priority or build order** rather than user importance.
- **Dynamic reordering** (most-used first) that destroys spatial memory for frequent users.
- **Over-reading the effect** in short lists of 3–4 items, where position matters little.
- **Ignoring scanning direction** in right-to-left locales, where the "start" is on the right.

## When NOT to Use

- Lists with an inherent order users expect — alphabetical directories, dates, numbered steps — keep the order; use search or emphasis.
- Reducing how many options appear at all — use `apply-hicks-law`.
- Designing the emotional high and ending of an experience — use `apply-peak-end-experience-design`.
