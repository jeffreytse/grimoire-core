---
name: review-website-launch-readiness
description: Use when a landing page, marketing site, or small web app is about to go live — especially one built quickly or by an AI agent — and nobody has checked the unglamorous pieces that make it feel finished and legal — footer legal links, a real 404, meta and social sharing tags, favicon, alt text, skip link, form validation, dead links, cookie consent, and a narrow-phone check.
source: W3C WCAG 2.2 — SC 1.1.1 Non-text Content, 2.4.1 Bypass Blocks, 1.4.10 Reflow (320 CSS px), 3.3.1 Error Identification; WHATWG HTML Living Standard (sectioning elements); Google Search Central — title links, meta descriptions, soft 404s; The Open Graph protocol (ogp.me); EU GDPR and ePrivacy Directive cookie consent, California CCPA/CPRA notice requirements; elayadesign/ai-design-skills landing-page-design skill (MIT)
tags: [launch-checklist, web-accessibility, seo-basics, social-sharing, legal-compliance, quality-assurance]
related: [review-ui-before-delivery, apply-skip-navigation, apply-text-alternatives, write-meta-tags, design-form-validation, plan-production-launch, design-landing-page-structure]
---

# Review Website Launch Readiness

Before a site goes live, run a short checklist across legal, navigation, metadata, accessibility, forms, and small screens, fix every failure, and record what was checked so nothing that makes a site feel unfinished or noncompliant reaches visitors.

## Why This Is Best Practice

**Adopted by:** Launch checklists are standard at agencies and web teams; WCAG 2.2 is the reference for EU accessibility law (European Accessibility Act, in force June 2025) and US ADA litigation; Google documents titles, descriptions, and proper 404 handling; social platforms read Open Graph tags for link previews; EU and California law require privacy notices and, in the EU, consent before non-essential cookies.
**Impact:** Missing legal links and consent banners create regulatory exposure; a missing `og:image` or title makes every share look broken; soft 404s and dead `#` links waste crawl budget and frustrate users; a missing skip link or alt text excludes keyboard and screen reader users. These are cheap to fix before launch and costly after.
**Why best:** The alternatives — launching when the page "looks done", or a full audit for a one-page site — either ship visible gaps or stall. A focused checklist catches the predictable omissions in under an hour.

Sources: WCAG 2.2; WHATWG HTML; Google Search Central; ogp.me; GDPR/ePrivacy, CCPA/CPRA; elayadesign/ai-design-skills (MIT)

## Steps

### 1. Legal and trust

Privacy policy and terms linked in the footer; cookie consent where non-essential cookies or trackers run in consent jurisdictions; company contact details; no unverified claims (`apply-realistic-prototype-content`).

### 2. Navigation integrity

No dead links or `href="#"` buttons — each is linked or visibly disabled; current page indicated in nav; a way back from every page; a branded 404 that returns HTTP 404 (not 200) and links home.

### 3. Metadata and sharing

Unique `<title>` and meta description, canonical URL, `og:title`/`og:description`/`og:image` (and Twitter/X card tags), branded favicon and touch icon; `noindex` on ad-only or time-bound pages (`write-meta-tags`).

### 4. Accessibility basics

Skip-to-content link (`apply-skip-navigation`); semantic landmarks (`header`, `nav`, `main`, `footer`); alt text on meaningful images, empty alt on decorative; visible focus; reduced-motion respected.

### 5. Forms

Labels, required-field and email-format validation on the client and server, specific inline errors (`design-form-validation`), a success state, spam protection.

### 6. Small screens and performance

Check at 320 CSS px (WCAG reflow) and a common phone width (~390px): no horizontal scroll, button text fits, primary action visible in the first screen. Spot-check load speed and image sizes.

### 7. Record and fix

Log pass/fail per item, fix failures, re-check, and keep the list for the next launch.

## Rules

- Legal links and required consent before launch, not after.
- 404 returns a real 404 status.
- Every page has title, description, and social preview tags.
- Skip link, landmarks, and alt text on every page.
- No dead links.
- Test at 320px and a real phone.

## Examples

**Waitlist page built in a day:** Checklist found no privacy link (the form collects emails), `og:image` missing (shares showed a blank card), the logo link pointed at `#`, the 404 returned 200, and the CTA fell below the fold at 390px. All fixed in 40 minutes before launch.

## Common Mistakes

- **Collecting emails without a privacy policy.**
- **Soft 404s** that return 200.
- **Forgetting social preview images.**
- **Testing only on a desktop browser.**
- **Placeholder links left as `#`.**

## When NOT to Use

- Full application releases with backend and infrastructure — use `plan-production-launch`.
- Detailed UI polish of one screen — use `review-ui-before-delivery`.
- Legal advice on which consent regime applies — consult counsel.
