---
name: audit-web-interface-code
description: Use when reviewing web UI source code (JSX, HTML, CSS, Tailwind) line by line for interface-quality defects — clickable divs, icon buttons without labels, removed focus outlines, inputs missing autocomplete or type, blocked paste, transition all, images without dimensions, hardcoded date formats, state not reflected in the URL, unguarded hydration-sensitive values — and need terse file-and-line findings.
source: Vercel, "Web Interface Guidelines" (vercel-labs/web-interface-guidelines); W3C WCAG 2.2 and WAI-ARIA Authoring Practices Guide; MDN — autocomplete attribute, inputmode, touch-action, overscroll-behavior, Intl, prefers-reduced-motion, color-scheme; WHATWG HTML Living Standard; web.dev — Optimize CLS, Sign-in form best practices; vercel-labs/agent-skills web-design-guidelines (MIT)
tags: [code-review, web-accessibility, forms, focus-states, interface-guidelines, frontend-quality, i18n]
related: [review-ui-before-delivery, design-accessibility-standards, apply-accessible-forms, apply-reduced-motion, optimize-frontend-asset-loading]
---

# Audit Web Interface Code

Read UI source against a fixed checklist of interface rules — semantics, focus, forms, motion, typography, content resilience, images, navigation state, touch, theming, locale, and hydration — and report each violation as one terse `file:line — problem → fix` finding.

## Why This Is Best Practice

**Adopted by:** Vercel publishes its Web Interface Guidelines as a reviewable checklist for humans and agents; the rules restate WCAG 2.2 success criteria, WAI-ARIA Authoring Practices, the HTML standard's autofill tokens, and web.dev form and layout-stability guidance. Code-level checklists complement device testing because many defects (missing `autocomplete`, `transition: all`, `div onClick`) are visible only in source.
**Impact:** WebAIM's annual Million analysis repeatedly finds missing form labels, missing alt text, and empty buttons among the most common detectable accessibility failures — each a one-line source fix. Missing `autocomplete` and wrong input `type` make forms slower on mobile; images without dimensions cause layout shift.
**Why best:** Visual QA catches what it renders on one device; linting catches only machine-checkable rules. A rules-based read of the code catches the semantic and UX defects between them, at the cheapest moment to fix.

Sources: vercel-labs/web-interface-guidelines; W3C WCAG 2.2; WAI-ARIA APG; WHATWG HTML (autofill); MDN; web.dev — Optimize CLS, Sign-in form best practices; WebAIM Million (annual)

## Steps

### 1. Scope the files

Take the files or glob given; if none, ask. Read each file fully before reporting.

### 2. Check semantics and accessibility

- `<button>` for actions, `<a>`/`Link` for navigation — flag `div`/`span` with `onClick`.
- Icon-only buttons have `aria-label`; decorative icons `aria-hidden="true"`; images have `alt` (`""` if decorative).
- Form controls have a `<label>` (clickable via `htmlFor` or wrapping) or `aria-label`.
- Async status (toasts, validation) is announced via `aria-live="polite"`.
- Headings are hierarchical; a skip link exists; anchored headings use `scroll-margin-top`.

### 3. Check focus

Visible focus on every interactive element using `:focus-visible`; no `outline: none` without a replacement; `:focus-within` for compound controls; sticky headers don't cover focused elements.

### 4. Check forms

Correct `type` and `inputmode`; meaningful `name` and `autocomplete`; never block paste; `spellCheck={false}` on emails, codes, usernames; submit stays enabled until the request starts, then shows progress; errors inline and the first error focused on submit; warn on unsaved changes.

### 5. Check motion

Honor `prefers-reduced-motion`; animate only `transform`/`opacity`; list properties instead of `transition: all`; animations interruptible; autoplaying motion over five seconds has pause controls.

### 6. Check typography and content resilience

Ellipsis `…`, curly quotes, non-breaking spaces in units and shortcuts; `tabular-nums` for number columns; `text-wrap: balance` on headings. Text containers truncate or wrap; flex children that truncate have `min-width: 0`; empty strings and arrays render an empty state, not broken UI.

### 7. Check images and performance

`<img>` has `width`/`height`; below-the-fold images lazy; the LCP image prioritized; lists over roughly 50 items virtualized or use `content-visibility`; no layout reads during render; controlled inputs cheap per keystroke.

### 8. Check navigation, touch, theming, locale, hydration

- Filters, tabs, pagination, and open panels are reflected in the URL; destructive actions confirm or offer undo.
- `touch-action: manipulation`; `overscroll-behavior: contain` in modals and sheets; gesture actions have tap and keyboard alternatives; zoom is never disabled.
- Full-bleed layouts respect `env(safe-area-inset-*)`; dark themes set `color-scheme` and a matching `theme-color`.
- Dates and numbers via `Intl.*`, not hardcoded formats; brand names and code use `translate="no"`.
- Inputs with `value` have `onChange`; date/time rendering guarded against server/client mismatch.

### 9. Check copy

Active voice, specific button labels ("Save API Key", not "Continue"), error messages that say how to fix, consistent title or sentence case per the product's style.

### 10. Report

Group by file; one line per finding in `path:line — issue → fix` form; mark clean files `✓ pass`. No preamble; explain only when the fix is non-obvious. Order severe accessibility and data-loss issues first.

## Rules

- Report only what the code shows — no speculative findings.
- One finding per line, with location and fix.
- Accessibility and data-loss findings before polish.
- Never suggest disabling zoom, blocking paste, or removing focus indicators.
- Apply the product's own style guide when it conflicts with a generic copy rule.

## Examples

```text
## src/components/SearchBar.tsx
src/components/SearchBar.tsx:14 — icon button missing aria-label → aria-label="Search"
src/components/SearchBar.tsx:22 — outline-none with no focus-visible style → add focus-visible ring
src/components/SearchBar.tsx:31 — transition: all → transition: opacity 150ms, transform 150ms

## src/app/signup/page.tsx
src/app/signup/page.tsx:40 — email input type="text", no autocomplete → type="email" autocomplete="email"
src/app/signup/page.tsx:58 — onPaste preventDefault on password → remove

## src/components/Card.tsx
✓ pass
```

## Common Mistakes

- **Long explanations per finding** that bury the list.
- **Flagging ARIA where semantic HTML is the fix** (`role="button"` on a `div` instead of using `<button>`).
- **Reporting lint-level style nits** alongside real defects.
- **Skipping states** — empty, long-text, and error branches hide most content-resilience bugs.

## When NOT to Use

- Testing a running UI on devices, dark mode, and large text — use `review-ui-before-delivery`.
- A full WCAG conformance audit — use `design-accessibility-standards` and assistive-technology testing.
- Native mobile code (SwiftUI, Compose, React Native) — the web-specific rules don't apply.
