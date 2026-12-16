---
name: apply-von-restorff-effect
description: Use when one element on a screen must be noticed or remembered — a recommended plan, a critical warning, the primary call to action, an unread badge — but it blends in, or when so many elements are highlighted, badged, or colored that users have started ignoring all of them.
source: Hedwig von Restorff, "Über die Wirkung von Bereichsbildungen im Spurenfeld", Psychologische Forschung 18 (1933); Hunt, "The Subtlety of Distinctiveness", Psychonomic Bulletin & Review (1995); Anne Treisman & Garry Gelade, "A Feature-Integration Theory of Attention", Cognitive Psychology (1980) — pop-out; W3C, WCAG 2.2 Success Criterion 1.4.1 Use of Color; Jon Yablonski, "Laws of UX" (O'Reilly, 2nd ed. 2024); owl-listener/designer-skills von-restorff-effect (MIT)
tags: [isolation-effect, visual-emphasis, call-to-action, attention, banner-blindness, visual-hierarchy]
related: [design-visual-hierarchy, design-button-hierarchy, apply-gestalt-principles, apply-accessible-color, apply-serial-position-effect]
---

# Apply Von Restorff Effect

Make the single item that most needs attention differ from an otherwise consistent context in more than one visual property, and ration that distinctiveness so it keeps working.

## Why This Is Best Practice

**Adopted by:** Von Restorff (1933) showed that an item isolated from a homogeneous list is recalled better than the same item among similar ones; Treisman's feature-integration research explains why a single distinct feature "pops out" pre-attentively. Design systems encode this as one primary button per view, a single "recommended" pricing tier, and reserved alert colors; WCAG 1.4.1 requires that the distinction not rely on color alone.
**Impact:** A correctly isolated element is found faster and recalled later. Over-used emphasis produces the opposite: users learn to ignore highlighted regions (banner blindness, badge fatigue).
**Why best:** Isolation works only by contrast with context, so it is a scarce resource. Treating emphasis as a budget prevents the gradual inflation where every team's feature gets a highlight and none stand out.

Sources: von Restorff (1933); Hunt (1995); Treisman & Gelade (1980); WCAG 2.2 SC 1.4.1; Yablonski, *Laws of UX* (2024)

## Steps

### 1. Name the one item per view

For each screen or section, decide the single element that must be noticed or remembered. If stakeholders name several, rank them; only the top one gets isolation.

### 2. Make the context consistent

Isolation needs a uniform background: align sibling buttons, cards, or rows to the same style so the deviation is legible. Remove decorative variation that competes.

### 3. Differ on two or more properties

Combine color with at least one non-color cue — size, weight, shape, fill, border, icon, position, or whitespace. This keeps the effect for color-blind users and in grayscale.

### 4. Keep the difference meaningful

The isolated treatment must match what it signals: recommended, primary, urgent, or new. Reserve alert colors for alerts and accent badges for actionable items.

### 5. Ration emphasis across the product

Document which emphasis treatments exist and their allowed frequency (e.g. one primary button per view, one "recommended" per comparison). Audit periodically for highlight inflation and remove stale "New" badges.

### 6. Check with a squint or blur test

Blur the screen or view it in grayscale at a distance: the intended item should still stand out first. Confirm with a first-click or 5-second test for critical cases.

## Rules

- One isolated element per view or group.
- Distinctiveness never relies on color alone.
- Emphasis must carry meaning, not decoration.
- Remove highlights when they expire ("New" is temporary).
- Consistency of the surroundings is what makes isolation work.

## Examples

**Pricing page:** Three tiers had equal styling plus a small "Popular" label. The recommended tier got a filled header, slightly larger card, a border, and a ribbon label, while the others were unified to a quiet outline style.

**Notification badges:** Seven navigation items carried red dots for promotions, updates, and tips, and users ignored them. Badges were restricted to items needing user action; promotional dots were removed.

## Common Mistakes

- **Highlighting several items** so none stands out.
- **Color-only emphasis**, invisible to color-blind users and failing WCAG 1.4.1.
- **Decorative pops of color** that train users to ignore accents.
- **Isolating ads or upsells** where users expect content — triggers banner blindness.
- **Permanent "New" badges** that stop meaning anything.

## When NOT to Use

- Establishing the full reading order of a page — use `design-visual-hierarchy`.
- Ranking primary, secondary, and tertiary actions — use `design-button-hierarchy`.
- Grouping related elements — use `apply-gestalt-principles`.
