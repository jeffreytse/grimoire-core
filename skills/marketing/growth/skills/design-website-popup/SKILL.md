---
name: design-website-popup
description: Use when adding or fixing website popups, modals, slide-ins, sticky bars, or announcement banners for email capture, discounts, lead magnets, or exit intent — deciding the trigger, timing, frequency, and mobile behavior, or when a popup hurts bounce rate, annoys visitors, or risks search penalties and privacy-law problems.
source: Google Search Central, "Avoid intrusive interstitials and dialogs" (page experience guidance); Nielsen Norman Group, "Modal & Nonmodal Dialogs" and research on popup annoyance; W3C WAI-ARIA Authoring Practices, "Dialog (Modal) Pattern"; WCAG 2.2 (focus, keyboard, dismissal); EU GDPR Art. 7 (conditions for consent); coreyhaines31/marketingskills popups (MIT)
tags: [popups, email-capture, exit-intent, modal-dialogs, conversion-rate-optimization, accessibility]
related: [design-lead-magnet, prevent-dark-patterns, design-landing-page-structure, run-ab-test, design-email-marketing-campaign]
---

# Design Website Popup

Show a popup only when it offers something clearly valuable to the visitor at a moment of demonstrated interest, keep it easy to dismiss and accessible, cap how often it appears, and measure its effect on the whole session — not just sign-ups.

## Why This Is Best Practice

**Adopted by:** Google's page-experience guidance warns that intrusive interstitials which cover main content, especially on mobile right after arriving from search, can hurt how pages perform in Search. Nielsen Norman Group research consistently finds immediate, unrequested popups among the most disliked web patterns. WAI-ARIA defines how accessible modal dialogs must behave.
**Impact:** A well-timed, relevant offer can be a site's largest email-capture source; a badly timed one raises bounce rates, hurts search visibility, and excludes keyboard and screen-reader users.
**Why best:** Behavioral triggers (scroll depth, exit intent, a click) align the ask with interest, while frequency caps and easy dismissal protect the experience for everyone who says no.

Sources: Google Search Central interstitials guidance; Nielsen Norman Group dialog research; WAI-ARIA APG Dialog Pattern; WCAG 2.2; GDPR Art. 7; coreyhaines31/marketingskills popups (MIT)

## Steps

### 1. Define one purpose and offer

Pick one goal per popup (email capture, lead magnet, discount, announcement, exit save). The offer must be worth the interruption — "subscribe to our newsletter" rarely is; a specific checklist, discount, or relevant guide often is.

### 2. Choose a behavioral trigger

- **Click-triggered** — user asks for it (highest intent, never intrusive).
- **Scroll depth** — after the reader has engaged with content (for example halfway down an article).
- **Exit intent** — desktop cursor leaving the viewport; use for a last relevant offer.
- **Time on page** — only after meaningful engagement, never in the first seconds.
- **Page count or behavior** — returning visitor, viewed pricing, cart value.

### 3. Pick the least intrusive format that works

Slide-ins and banners for content pages; centered modals only for high-value offers or explicit clicks. On mobile, avoid full-screen overlays on landing from search; use a bottom banner or inline offer instead.

### 4. Write and design for fast decisions

Benefit headline, one supporting line, minimal fields (email alone by default), one clear button, and a visible close control plus a plain-text decline ("No thanks"). No guilt-trip decline copy.

### 5. Make it accessible

Follow the WAI-ARIA modal pattern: `role="dialog"` with an accessible name, focus moved into the dialog and trapped while open, Esc and the close button dismiss it, focus returns to the trigger afterwards, sufficient contrast and touch target sizes.

### 6. Set rules for audience and frequency

Exclude existing subscribers and customers, suppress after a dismissal for a period, show at most one popup per session, and exclude checkout, signup, and support pages.

### 7. Handle consent and privacy

State what the visitor will receive and how often; for marketing consent in GDPR jurisdictions use an unticked, specific opt-in and keep consent records; link the privacy notice.

### 8. Measure session-level impact

Track view-to-submit rate, but also bounce rate, pages per session, and downstream conversion for exposed vs unexposed visitors with a holdout group.

## Rules

- Never interrupt before the visitor has shown interest.
- Dismissal is always one obvious click or Esc.
- One popup per session; respect prior dismissals.
- Mobile visitors from search get no content-covering interstitial.
- Judge popups by their effect on the whole visit, not sign-ups alone.

## Examples

**Blog with a 5-second modal:** Sign-ups were high but bounce rose and mobile search traffic dipped. Switching to a slide-in at 50% scroll offering an article-specific template kept most sign-ups and recovered engagement.

**E-commerce exit offer:** An exit-intent popup on product pages offering free shipping, shown once per week and excluded for returning customers, lifted completed orders in a holdout test.

## Common Mistakes

- **Instant popups** on arrival.
- **Hidden or tiny close buttons**, guilt-trip "No, I hate saving money" copy.
- **Full-screen mobile interstitials** over search landing pages.
- **Stacking several popups** in one session.
- **Keyboard traps** or dialogs screen readers cannot perceive.
- **Measuring sign-ups only** and missing the bounce cost.

## When NOT to Use

- Forms embedded in pages — use `design-landing-page-structure` and form-design practices.
- In-product upgrade prompts — use `design-in-app-paywall`.
- Cookie-consent banners — those follow privacy-law requirements, not conversion goals.
