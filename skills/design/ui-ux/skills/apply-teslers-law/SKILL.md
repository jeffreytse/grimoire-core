---
name: apply-teslers-law
description: Use when a team wants to "simplify" a flow, form, or settings screen and the debate is about hiding fields or removing options — or when users must do work the system could do for them (reformatting input, re-entering known data, interpreting errors) — and someone needs to decide who should carry the complexity that cannot be removed.
source: Larry Tesler, "law of conservation of complexity" (Xerox PARC/Apple, mid-1980s), as recounted in Dan Saffer, "Designing for Interaction" (2nd ed., 2009); Fred Brooks, "No Silver Bullet — Essence and Accident in Software Engineering" (1986) — essential vs. accidental complexity; Jon Yablonski, "Laws of UX" (O'Reilly, 2nd ed. 2024); Don Norman, "Living with Complexity" (MIT Press, 2010); owl-listener/designer-skills teslers-law (MIT)
tags: [conservation-of-complexity, simplification, smart-defaults, interaction-design, product-design, user-effort]
related: [apply-progressive-disclosure, apply-hicks-law, design-form-layout, design-form-validation, design-cognitive-load-reduction]
---

# Apply Tesler's Law

Separate a task's irreducible complexity from the complexity the design adds, remove the added kind, and then deliberately assign the irreducible kind to the system wherever the system can carry it more reliably than the user.

## Why This Is Best Practice

**Adopted by:** Larry Tesler's principle — every application has an inherent amount of complexity that cannot be removed, only moved between the user, the application, and the developer — is a standard reference in interaction-design texts (Saffer; Yablonski's *Laws of UX*). It mirrors Brooks's split between essential and accidental complexity, and Norman's argument that complexity is acceptable when it is well-structured.
**Impact:** Treating "simple" as "fewer visible controls" often pushes work onto users: they reformat data, recover from bad defaults, or hunt for hidden options. Asking "who absorbs this?" turns vague simplification debates into concrete engineering and design decisions.
**Why best:** It prevents both failure modes — clutter (exposing complexity the system could handle) and false simplicity (hiding complexity the user actually needs to control).

Sources: Saffer, *Designing for Interaction* (2009); Brooks (1986); Yablonski, *Laws of UX* (2024); Norman, *Living with Complexity* (2010)

## Steps

### 1. Write down the task's essential decisions

List what must be known or decided for the task to succeed (e.g. for a transfer: payee, amount, date, source account). Everything else on the screen is a candidate for removal or automation.

### 2. Tag each burden as essential or added

For every field, step, rule, and error, ask: would this exist if the design were perfect? Format rules, duplicate entry, jargon, and unclear sequencing are added complexity — remove them outright.

### 3. Assign essential complexity to the best carrier

For each essential decision, decide who carries it:
- **System** — when it can infer reliably (detect card type, look up address, default currency from locale, parse many date formats).
- **User** — when the decision expresses intent or carries consequences only they can judge (amount, recipient, consent).
- **Developer/ops** — when it is configuration that should never reach users.

### 4. Use defaults that preserve control

Pre-fill with the most likely value, keep it visible and editable, and never default consequential choices (consent, payments, deletion) silently.

### 5. Check where hidden complexity went

After simplifying, trace downstream: support tickets, error rates, workarounds, power-user time. If they rose, the complexity moved onto users — bring the control back or absorb it in the system.

## Rules

- Remove added complexity; relocate essential complexity — never pretend it vanished.
- The system absorbs whatever it can determine more reliably than the user.
- Users keep control over intent and consequence.
- Every default stays visible and reversible.
- Validate a simplification by downstream effort, not by screen count.

## Examples

**Phone number field:** Users were rejected for spaces and dashes. The system now accepts any format and normalizes it — complexity moved from user to code.

**Settings cleanup:** A redesign hid all export options behind a single "Export" button with fixed defaults. Analysts then exported twice and edited files by hand. Restored a collapsed "Options" section with remembered last-used values.

## Common Mistakes

- **Equating fewer controls with less complexity** — the work reappears as errors and workarounds.
- **Over-automation** of decisions that express user intent.
- **Silent defaults** on consequential choices.
- **Ignoring expert users**, whose legitimate complexity gets buried.
- **Citing the law to justify clutter** — it says complexity moves, not that every option must be shown.

## When NOT to Use

- Reducing the number of simultaneous options on one screen — use `apply-hicks-law`.
- Staging rarely-needed options behind disclosure — use `apply-progressive-disclosure`.
- Fixing inline validation behavior — use `design-form-validation`.
