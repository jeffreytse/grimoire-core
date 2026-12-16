---
name: optimize-app-store-listing
description: Use when a mobile app gets few organic installs or a low page-view-to-install rate on the Apple App Store or Google Play — choosing the title, subtitle, keyword field, or short description, deciding which screenshots and preview video to show, responding to ratings, or comparing a listing against competitors (App Store Optimization, ASO).
source: Apple, "App Store Connect Help" (app information, keywords, product page, custom product pages, product page optimization) and "App Store Review Guidelines"; Apple Developer Documentation, SKStoreReviewController / requesting reviews; Google Play Console Help (store listing, metadata policy, store listing experiments, custom store listings, Android vitals); coreyhaines31/marketingskills aso (MIT)
tags: [app-store-optimization, aso, mobile-growth, app-store, google-play, conversion-rate]
related: [optimize-marketplace-listing, design-keyword-strategy, run-ab-test, design-landing-page-copy, apply-social-proof-principles]
---

# Optimize App Store Listing

Improve an app's discoverability and install conversion by putting the right keywords in the fields each store actually indexes, making the first screenshots sell the core value, building rating volume and recency, and testing changes with the stores' native experiments.

## Why This Is Best Practice

**Adopted by:** Apple and Google both document which metadata fields feed search and provide native A/B tools (Apple Product Page Optimization, Google Play Store Listing Experiments) and audience-specific pages (Custom Product Pages, Custom Store Listings). Mobile growth teams at app publishers treat ASO as a standing discipline alongside paid user acquisition.
**Impact:** Store search is a major source of installs for most apps, and every paid campaign also lands on the product page — so conversion gains multiply across all traffic.
**Why best:** The stores index different fields; generic web-SEO habits (keyword-stuffed descriptions on iOS, repeated words) waste scarce characters. Following each store's documented rules and testing natively beats guesswork.

Sources: Apple App Store Connect Help and App Store Review Guidelines; Apple SKStoreReviewController documentation; Google Play Console Help and metadata policy; coreyhaines31/marketingskills aso (MIT)

## Steps

### 1. Benchmark the listing and competitors

Record current impressions, product-page views, conversion rate, top search terms, rating, and review count from App Store Connect / Play Console. Compare titles, first three screenshots, and ratings of the top apps for your main keywords.

### 2. Research keywords per store

List terms users type for the job your app does (not your internal feature names). Weigh relevance, volume, and competition; favor terms where you can realistically rank, then broaden.

### 3. Fill the indexed fields correctly

- **Apple:** title (30 characters), subtitle (30), and the hidden keyword field (100, comma-separated, no spaces) are indexed. Do not repeat a word across these fields; the long description is not used for search — write it for conversion. Promotional text is editable without a release but does not affect search.
- **Google Play:** title (30), short description (80), and full description (up to 4,000) are indexed; there is no keyword field, so terms must appear naturally in visible text. Policy forbids ranking claims, emoji, and calls to action like "free" or "#1" in titles.

### 4. Design screenshots and video to convert

The first two or three screenshots appear in search results — make them carry the core value with a short benefit caption each, ordered by what matters most to new users. Show real UI, readable on a phone. Make any preview video clear without sound.

### 5. Build ratings volume and recency

Ask for a rating after a success moment using the platform's native prompt (Apple limits the system prompt to three displays per user per 365 days). Reply to negative reviews with specifics, fix the issues they surface, and note fixes in release notes.

### 6. Tailor pages to audiences

Use Custom Product Pages (Apple) or Custom Store Listings (Google) to match screenshots and copy to specific ad campaigns, keywords, countries, or segments. Localize metadata for markets you actually serve.

### 7. Test and iterate

Run one variable at a time (icon, first screenshot, or video) with native experiments for at least a full week to cover weekday cycles. Keep app quality signals healthy — Google Play reduces visibility for apps with poor Android vitals (crash and ANR rates).

## Rules

- Write for each store's indexing rules, not a single shared copy deck.
- Never waste characters repeating words across Apple's indexed fields.
- The first screenshots are the pitch; lead with the outcome, not the login screen.
- Ask for ratings only after a positive moment, via the native API.
- No misleading claims or competitor trademarks in metadata — both break store policy.

## Examples

**Habit tracker with low conversion:** Screenshots opened with onboarding screens. Reordering to "see your streak", "daily reminders", and "progress charts", each with a five-word caption, and testing it via Product Page Optimization raised conversion on search traffic.

**Utility app invisible on Play:** The full description was a short paragraph. Rewriting it to explain each use case in the words users search, while keeping it readable, broadened the terms the app ranked for.

## Common Mistakes

- **Keyword-stuffing the iOS description**, which is not indexed.
- **Brand-only titles** for an unknown app that needs category terms.
- **Generic screenshots** of menus and settings.
- **Prompting for ratings on launch** or after an error.
- **Changing several elements at once** so no result is attributable.
- **Ignoring stability** while polishing metadata.

## When NOT to Use

- Product listings on e-commerce marketplaces (Amazon, Shopee) — use `optimize-marketplace-listing`.
- Web landing pages that drive installs — use `design-landing-page-copy`.
- Retention problems after install — the listing is not the bottleneck.
