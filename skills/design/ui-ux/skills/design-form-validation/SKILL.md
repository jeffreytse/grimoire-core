---
name: design-form-validation
description: Use when designing or reviewing how a form checks input and reports problems — when errors appear too early or too late, vanish, clear the user's data, leave the submit button mysteriously disabled, reject harmless formatting, or don't tell users how to fix the problem.
source: GOV.UK Design System — Validation, Error summary, Error message components; Baymard Institute, inline form validation and checkout usability research; Nielsen Norman Group, "Error-Message Guidelines" (2001, updated); W3C WCAG 2.2 SC 3.3.1, 3.3.3, 3.3.7, 3.3.8 and WAI-ARIA Authoring Practices; Vercel Web Interface Guidelines; ui-ux-pro-max-skill (nextlevelbuilder), MIT
tags: [form-validation, error-messages, inline-validation, form-ux, accessibility, data-entry]
related: [apply-accessible-forms, design-form-layout, apply-error-prevention, write-microcopy, apply-ime-composition-handling]
---

# Design Form Validation

Validate at the right moment (on leaving a field, then live once in error), accept forgiving input formats, keep everything the user typed, show a specific fix-it message next to each field plus a linked summary after a failed submit, and keep the submit button enabled.

## Why This Is Best Practice

**Adopted by:** The GOV.UK Design System (used across UK government services) defines validation timing, error summaries, and message wording. Baymard's large-scale checkout studies and NN/g error-message guidelines are standard references in e-commerce and SaaS. WCAG 2.2 requires errors to be identified in text, with suggestions, and adds Redundant Entry (3.3.7) and Accessible Authentication (3.3.8).
**Impact:** Baymard reports a significant share of e-commerce sites fail to provide adequate inline validation, and that form usability problems are a leading cause of checkout abandonment. Premature errors ("invalid email" after one keystroke) and cleared fields on error increase frustration and abandonment; specific, located messages let users fix problems in one pass.
**Why best:** The alternatives — validate only on server and list errors at the top, validate every keystroke, or disable submit until valid — either hide what's wrong or nag users mid-typing. Timed, specific, preserved validation is fastest for users and accessible.

Sources: GOV.UK Design System; Baymard Institute checkout research; NN/g error-message guidelines; WCAG 2.2; WAI-ARIA APG; Vercel Web Interface Guidelines; nextlevelbuilder/ui-ux-pro-max-skill quick reference §8

## Steps

### 1. Prevent errors with input design

Visible labels, helper text for formats, correct input types (`email`, `tel`, `inputmode="numeric"`), `autocomplete` attributes, and don't ask again for data already given (`apply-error-prevention`).

### 2. Accept forgiving formats

Trim whitespace; ignore spaces, hyphens, and brackets in phone numbers, card numbers, and codes; accept accents and apostrophes in names; never block paste (including passwords and one-time codes).

### 3. Time validation correctly

- Don't flag a field before the user has typed and left it.
- Validate on blur; once a field shows an error, re-check on each input and clear the error as soon as it's valid.
- Report empty required fields on submit.

### 4. Write specific, located messages

Below the field, linked with `aria-describedby` and `aria-invalid`: state the problem and the fix ("Enter a date in the past, like 27 3 2007"), not "Invalid input" (`write-microcopy`).

### 5. Handle failed submits

Keep every entered value. Show a focusable error summary at the top linking to each field, move focus to it, and keep inline errors. Keep submit enabled — disable it only while the request is in flight, with an idempotency key to avoid duplicates.

### 6. Protect work

Autosave long forms; warn before leaving with unsaved changes (only when something changed); show timeouts with a retry.

## Rules

- No errors before the user finishes a field.
- Errors say what's wrong and how to fix it, next to the field.
- Never clear the user's input on error.
- Submit stays enabled except during submission.
- Accept harmless format variation; never block paste.
- Errors persist until fixed — no auto-dismissing error toasts.

## Examples

**Sign-up form:** Email shows no error while typing; after leaving with "anna@", it shows "Enter an email address in the correct format, like name@example.com." Phone accepts "+65 9123-4567." On submit with two errors, a summary appears at the top, focus moves there, each link jumps to its field, and all values remain.

## Common Mistakes

- **Keystroke validation** that yells mid-typing.
- **Generic messages:** "Error" or "Invalid."
- **Disabled submit** with no explanation.
- **Clearing the form** after a server error.
- **Errors only at the top**, far from the field.
- **Color-only errors** without text or icons.

## When NOT to Use

- Overall form structure and field order — use `design-form-layout`.
- Accessibility markup for forms in general — use `apply-accessible-forms`.
- Enter-key shortcuts in multilingual input — use `apply-ime-composition-handling`.
