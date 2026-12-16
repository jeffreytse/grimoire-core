---
name: design-landing-page-structure
description: Use when laying out a marketing or product landing page — SaaS, app, event, waitlist, pricing, lead magnet — and sections are stacked without a plan, the call to action is buried or repeated inconsistently, proof is missing, or the page pattern doesn't fit the visitor's intent and traffic source.
source: Nielsen Norman Group — "Scrolling and Attention" (2010, updated 2018) and landing-page usability research; Unbounce, Conversion Benchmark Report (2020–2024); Oli Gardner, "The Conversion-Centered Design" principles (attention ratio); Google web.dev — Core Web Vitals; ui-ux-pro-max-skill landing patterns (nextlevelbuilder), MIT
tags: [landing-page, conversion-rate-optimization, page-structure, call-to-action, web-design, marketing-pages]
related: [design-landing-page-copy, design-visual-hierarchy, design-button-hierarchy, run-growth-experiment, optimize-frontend-asset-loading]
---

# Design Landing Page Structure

Pick a page pattern that matches the visitor's intent and traffic source, order sections so each answers the next question a visitor has, keep one primary call to action repeated at decision points, place proof near claims, and keep the first screen fast and clear.

## Why This Is Best Practice

**Adopted by:** Conversion-centered design (Unbounce/Gardner) and landing-page patterns — hero + features + CTA, social-proof-led, demo-first, pricing-focused, waitlist — are standard in SaaS and growth teams. NN/g's eye-tracking research informs placing key messages above the fold while designing for scrolling.
**Impact:** NN/g found users spend about 57% of viewing time above the fold (2018 update), so the first screen must state the value and action — but users do scroll when content is relevant. Unbounce benchmark data shows pages with fewer competing links and a single focused goal tend to convert better; slow pages lose visitors as load time increases.
**Why best:** The alternatives — homepage-style pages with many goals, or sections ordered by what the company wants to say — split attention and leave objections unanswered. Intent-matched patterns with one goal guide visitors to a decision.

Sources: NN/g, "Scrolling and Attention" (2018); Unbounce Conversion Benchmark Reports; Gardner, conversion-centered design principles; web.dev Core Web Vitals; nextlevelbuilder/ui-ux-pro-max-skill landing pattern catalog

## Steps

### 1. Define visitor intent and the single goal

Traffic source (ad, search, email, referral), awareness level, and one conversion goal (sign up, book demo, join waitlist).

### 2. Choose a page pattern

| Situation | Pattern |
|-----------|---------|
| Clear, known product category | Hero → features → proof → CTA |
| Skeptical or high-consideration buyers | Hero → proof/testimonials → features → FAQ → CTA |
| Visual or interactive product | Demo/video-first → features → CTA |
| Price-sensitive comparison | Pricing table → comparison → FAQ → CTA |
| Pre-launch | Waitlist: value, form, social proof |

### 3. Order sections by visitor questions

What is it? Is it for me? Does it work (proof)? How does it work? What does it cost? What if…(FAQ/objections)? What do I do now?

### 4. Design the first screen

Headline matching the ad/source message, subhead with the outcome, one primary CTA, a product visual; fast to load.

### 5. Repeat the CTA at decision points

Same label and style after major sections and at the end; secondary actions visually subordinate; minimize navigation links (attention ratio).

### 6. Measure and test

Track conversion and scroll depth; A/B test headline, proof placement, and CTA (`run-growth-experiment`).

## Rules

- One page, one goal.
- Match the headline to the traffic source.
- Proof next to claims.
- Same primary CTA, repeated at decision points.
- First screen: value + action, fast.
- Test changes; don't redesign by opinion.

## Examples

**B2B SaaS demo page:** Ad promises "cut invoice processing time by 70%." Page: matching headline, product screenshot, "Book a demo" CTA; logos and a quantified case study next; three features; security/compliance FAQ; CTA repeated. Top navigation removed. Demo bookings rise in A/B test.

## Common Mistakes

- **Multiple competing goals.**
- **Message mismatch** with the ad.
- **Proof buried at the bottom or missing.**
- **Different CTA labels** for the same action.
- **Heavy hero media** slowing the first screen.

## When NOT to Use

- Writing the copy itself — use `design-landing-page-copy`.
- Multi-purpose homepages and app UIs.
- Performance tuning — use `optimize-frontend-asset-loading`.
