---
name: audit-ad-conversion-tracking
description: Use when setting up, auditing, or fixing conversions sent to ad platforms (Google Ads, Meta, LinkedIn, TikTok) or GA4 — conversions are missing, doubled, or wildly different between the platform and analytics or the CRM; a tag fires on the submit click; server-side or offline conversion imports are being considered; or someone asks whether tracking "is working".
source: Google Ads Help (conversion tracking, enhanced conversions, offline conversion imports, conversion delay); Meta Business Help Center (Pixel, Conversions API, event deduplication, Test Events); Google Tag Manager and GA4 DebugView documentation; IAB Tech Lab measurement guidance; coreyhaines31/marketingskills conversion-tracking (MIT)
tags: [conversion-tracking, ad-measurement, server-side-tracking, conversions-api, tag-management, data-quality]
related: [design-event-tracking-plan, design-marketing-attribution-model, calculate-roas-target, design-ppc-campaign, audit-marketing-funnel]
---

# Audit Ad Conversion Tracking

Make every ad-platform conversion fire on confirmed success, arrive exactly once at its destination, and be verified by evidence — diagnosing discrepancies by lining up definitions before declaring anything broken.

## Why This Is Best Practice

**Adopted by:** Google and Meta both document conversion deduplication, server-side sending (Enhanced Conversions, Conversions API), and test tools (Tag Assistant, GA4 DebugView, Meta Test Events), and warn that conversions post with delay. Ad-platform bidding algorithms optimize toward whatever conversions you send, so measurement errors become spending errors.
**Impact:** Firing on clicks instead of successes, or double counting browser and server events, inflates reported performance and trains bidding on the wrong signal; missing conversions make good campaigns look like failures and get them cut.
**Why best:** Separating "the tag fired" from "the platform received it", and recording how each finding is known, prevents both false alarms and false confidence.

Sources: Google Ads Help (conversion tracking, enhanced conversions, offline imports); Meta Business Help Center (Pixel, CAPI, deduplication); GTM and GA4 documentation; IAB Tech Lab; coreyhaines31/marketingskills conversion-tracking (MIT)

## Steps

### 1. Define each conversion precisely

For each conversion action write: the business event (lead submitted and accepted, purchase completed), the destination(s), the count rule (one per user or every), value and currency, and attribution window. One definition per business event across platforms.

### 2. Fire on confirmed success

Trigger on the server's success response, a confirmation page guarded against reloads, or a data-layer event pushed after success — never on button clicks, which count failed validation and bots.

### 3. Choose browser, server, or both

Check for a native platform integration first (e-commerce platforms often provide one). Browser tags are simple but lose signals to blockers and cookie limits; server-side sending (Conversions API, Enhanced Conversions, offline imports from the CRM) recovers them and can send qualified outcomes like SQLs or closed deals. When using both, send a shared event ID so the platform deduplicates.

### 4. Verify in two separate stages

- **Fired:** the data-layer event appears once; the tag fires once in preview mode; the network request leaves the page.
- **Arrived:** the destination's test tool shows the event received with the right parameters and match quality. Use a marked test entry you can find and remove later.

### 5. Diagnose discrepancies by alignment first

Before comparing two numbers, align conversion action, date basis (click date vs conversion date), time zone, attribution window and model, and campaign scope. Some gap between ad platforms and analytics is normal because they count and attribute differently; investigate large gaps, sudden changes in a stable gap, direction flips, or zeros. Ignore the most recent few days, which are incomplete due to conversion delay.

### 6. Label evidence

Mark every finding as observed (you saw it), reported (someone told you), or inferred. "No fault visible" is the most a static page check can conclude; absence of a browser tag is not absence of tracking (server-side sends leave no page trace).

### 7. Propose the smallest fix and confirm

Recommend the minimal reversible change, get approval before touching live accounts, then re-verify both fired and arrived. Close with a status: built, firing confirmed, arrival confirmed, or arrival pending with the check that will close it.

## Rules

- Conversions fire on confirmed success, never on attempt.
- "Fired" and "arrived" are verified separately.
- Browser and server events share an ID for deduplication.
- Align definitions and windows before calling a discrepancy a bug.
- Do not change a live account or site without explicit approval.

## Examples

**Doubled purchases:** Meta reported twice the orders of the store. Both pixel and Conversions API sent purchases without a shared event ID. Adding the order ID as the event ID resolved it; bidding stabilized after the learning period.

**"Google Ads lost half its leads":** The gap came from comparing Ads (by click date, 30-day window) with the CRM (by creation date) over the last three days. After alignment the remaining gap was normal; no change was made.

## Common Mistakes

- **Click-triggered conversions** that count failures.
- **No deduplication** when running browser plus server.
- **Declaring tracking healthy** from preview mode alone.
- **Comparing unaligned reports** and "fixing" a non-problem.
- **Judging the last few days** before conversions post.
- **Optimizing to shallow events** when qualified outcomes can be imported.

## When NOT to Use

- Designing the overall event taxonomy and UTMs — use `design-event-tracking-plan`.
- Deciding how credit is shared across channels — use `design-marketing-attribution-model`.
- Campaign performance problems when tracking is verified healthy — use `diagnose-paid-campaign-performance`.
