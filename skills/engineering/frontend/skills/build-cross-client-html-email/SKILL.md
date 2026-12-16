---
name: build-cross-client-html-email
description: Use when coding or reviewing an HTML email (transactional, newsletter, or a template exported from a builder, MJML, or React Email) and it breaks in classic Outlook, gets clipped in Gmail, loses its styles, turns unreadable in dark mode, or nobody has checked it outside one browser.
source: caniemail.com client support tables; Litmus and Email on Acid email development guides; Microsoft documentation on Word-based HTML rendering in Outlook for Windows; RFC 2046 (multipart/alternative); WCAG 2.2; hyper-elements/hyper-elements email-testing (MIT)
tags: [html-email, email-rendering, outlook, gmail, dark-mode, email-accessibility]
related: [design-email-marketing-campaign, write-semantic-html-structure, apply-accessible-color, audit-accessibility]
---

# Build Cross-Client HTML Email

Code email HTML for the weakest rendering engine it will meet, keep it under client size limits, and verify it in previews of each target client (light and dark) before sending.

## Why This Is Best Practice

**Adopted by:** Email service providers and email frameworks (MJML, Foundation for Emails, React Email) all compile to table-based layouts with inlined styles for the same reason; Litmus and Email on Acid exist because browser previews are not representative.
**Impact:** Email clients are not browsers. Classic Outlook for Windows renders HTML with Microsoft Word's engine, which ignores much of modern CSS; Gmail clips messages larger than about 102 KB behind a "View entire message" link, which can hide the footer and unsubscribe link; several clients strip or rewrite `<style>` blocks, block images by default, or invert colors in dark mode.
**Why best:** You cannot patch an email after it is sent. Coding to the lowest common denominator and testing per client is the only way to know what recipients will actually see.

Sources: caniemail.com; Litmus, "Ultimate Guide to Dark Mode for Email"; RFC 2046; WCAG 2.2

## Steps

### 1. List the target clients

Use your audience's open data if you have it. A typical floor: classic Outlook (Windows), Outlook.com, Gmail web and apps, Apple Mail (macOS/iOS), Yahoo. Check each feature you plan to use on caniemail.com.

### 2. Lay out with tables

Use nested `<table role="presentation">` with `width` attributes for structure; a single centered column around 600 px wide, fluid down to mobile. Avoid flexbox, grid, `position`, and floats for layout.

### 3. Inline the critical CSS

Inline styles on elements (use your framework's inliner). Keep a `<style>` block only for progressive enhancements — media queries, dark-mode rules — that may be stripped without breaking the layout.

### 4. Build Outlook-safe components

Bulletproof buttons (padded table cell with a link, or VML for rounded corners), explicit image `width`/`height`, `mso-` conditional comments only where needed. Do not rely on `background-image` or `margin` in Outlook.

### 5. Keep it small

Stay well under Gmail's ~102 KB clip threshold: minify, drop unused CSS, avoid inlined base64 images, and keep tracking parameters short.

### 6. Design for images off and dark mode

Every image needs meaningful `alt` (empty `alt=""` for decorative ones); the message must make sense with images blocked. Test dark mode in clients that force or partially invert colors; avoid text baked into images and transparent PNG logos that vanish on dark backgrounds.

### 7. Make it accessible

Set `lang` and `dir` on `<html>`, a real `<title>`, semantic headings, link text that names the destination, 4.5:1 text contrast, and body text around 14–16 px.

### 8. Send a plain-text part

Send `multipart/alternative` with a real text version, not an empty or auto-garbled one.

### 9. Preview per client before every send

Use a client-emulation tool (Litmus, Email on Acid, or an open-source previewer) and a seed list of real inboxes. Fix and re-check until every target client passes; run a linter/checker in CI for templates.

## Rules

- Tables for layout, inline styles for anything structural.
- Enhancements in `<style>` must degrade gracefully when stripped.
- Under ~102 KB of HTML, always.
- Never ship text only inside images.
- `lang`, alt text, contrast, and a plain-text part on every send.
- A browser preview is not a client test.

## Examples

**Clipped receipt:** A Gmail user never sees the unsubscribe footer. The HTML is 140 KB because of a large inlined CSS framework. Purging unused CSS brings it to 45 KB and the clip disappears.

**Outlook button:** A CSS `border-radius` button renders as plain underlined text in classic Outlook. Replacing it with a padded table-cell button keeps it clickable and visible everywhere.

**Dark mode logo:** A black transparent PNG logo disappears on a dark background in Apple Mail. Adding a light stroke or a `prefers-color-scheme` swap fixes it.

## Common Mistakes

- Testing only in the browser or the builder's preview pane.
- Relying on `<style>` and classes for layout.
- Forgetting `alt` text, so image-blocked emails are blank.
- Copying web components (flex/grid, web fonts without fallbacks) into email.
- Sending without a plain-text alternative.

## When NOT to Use

- Plain-text-only notifications.
- In-app or web-rendered messages that never pass through an email client.
- Campaign strategy, segmentation, and copy — use an email marketing skill.
