---
name: audit-ecommerce-product-page
description: Use when reviewing or designing an online store's product detail page — visitors view the product but rarely add to cart, the page lists every variant in one grid, sold-out options are hidden, copy piles up many claims, or the team wants a prioritized, evidence-backed list of merchandising fixes.
source: Shu & Carlson, "When three charms but four alarms", Journal of Marketing (2014); Duke & Amir, "The importance of selling formats", Marketing Science (2023); Das, Spence & Agarwal, "Social selling cues", International Journal of Research in Marketing (2021); Tian, Chen & Xu, proportion of sold-out options, International Journal of Research in Marketing (2022); Barone, Coulter & Li, "The upside of down", Journal of Retailing (2020); Iyengar & Lepper, "When choice is demotivating", Journal of Personality and Social Psychology (2000); Woolley, Kupor & Liu, company size and quality inferences, Journal of Marketing Research (2022); Baymard Institute product-page usability research; checkout-page/ecommerce-skills product-page (MIT)
tags: [product-page, ecommerce-conversion, merchandising, social-proof, choice-overload, product-copy, add-to-cart-rate]
related: [optimize-ecommerce-checkout, design-discount-price-display, run-ab-test, audit-marketing-funnel, design-landing-page-copy, apply-framing-effect-awareness]
---

# Audit Ecommerce Product Page

Walk a product detail page against research-backed merchandising rules — social proof, option structure, buying format, price placement, claims and trust — and return a ranked list of changes with the study context behind each.

## Why This Is Best Practice

**Adopted by:** Baymard Institute's product-page benchmarks, Amazon's and Shopify's PDP conventions (purchase counts, visible variant states, quantity selectors) and conversion teams at large retailers. Each rule below rests on a peer-reviewed experiment or field study.
**Impact:** Product pages are where intent is formed; experiments show that changes as small as a quantity-based buy button (Duke & Amir, 2023), showing purchase or view counts (Das et al., 2021) or keeping some sold-out options visible (Tian et al., 2022) measurably change purchase likelihood. Persuasion research finds three claims convince more than four (Shu & Carlson, 2014).
**Why best:** Opinion-driven PDP redesigns ("make it cleaner") change many things at once and cannot be attributed. A rule-by-rule audit yields small, testable changes ordered by expected effect.

Sources: Shu & Carlson (2014); Duke & Amir (2023); Das et al. (2021); Tian et al. (2022); Barone et al. (2020); Iyengar & Lepper (2000); Woolley et al. (2022); Baymard Institute

## Steps

### 1. Capture the page

Mobile and desktop screenshots, the variant structure, social-proof elements, price position, copy, imagery, warranty/returns and trust elements. Note the product type: routine or considered, single-unit or multi-unit, utilitarian or hedonic.

### 2. Social proof numbers

Show a count of views or purchases. Small numbers read well as views; once views run into the thousands, switch to purchases, which are easier to process. Never fabricate counts.

### 3. Sold-out variants

Keep sold-out options visible and clearly marked rather than hiding them — scarcity signals popularity to shoppers who have not settled on a variant. If a large share of options is sold out, restock or hide some; a mostly unavailable grid frustrates.

### 4. Buying format for multi-unit products

For products people buy in multiples (consumables, socks, filters), replace a single "Add to cart" with quantity buttons ("Buy 1 / Buy 2 / Buy 3") so the purchase and quantity decisions merge.

### 5. Partition big choice sets

Many options in one grid causes choice overload. Present them in steps of a few similar options — important or technical attributes first, aesthetic last — and group long single-attribute lists (e.g. colours into warm / cool / neutral).

### 6. Price and add-ons

Place the price below the product image rather than above it where layout allows (lower positions were judged cheaper in Barone et al.). Keep add-on prices round and with the same ending as the base price; avoid stacked service fees.

### 7. Copy

Lead with the best two or three claims — adding a weaker fourth claim makes shoppers more sceptical. Use intuitive units ("about 15 cups") over technical ones ("250 g"). Plain language; technical detail in a spec table.

### 8. Trust signals

Clear returns and warranty near the buy button. A strong warranty helps a little-known brand in a familiar category. For low-tech goods, small or independent makers can say so — buyers infer care; for high-tech goods, size signals competence instead.

### 9. Rank and test

Score each gap by expected effect × distance from the rule × effort. Ship the top few, A/B test them, and keep cart/payment issues for `optimize-ecommerce-checkout`.

## Rules

- Every recommendation names its evidence and the context it was measured in.
- Change what social proof counts; do not remove it.
- Never invent counts, stock levels or reviews.
- Three strong claims beat a long benefit list.
- Keep checkout issues out of a product-page audit.

## Examples

**Coffee pods page:** One "Add to cart" button, 14 flavours in one grid, five benefit bullets. Changes: Buy 1 / Buy 3 / Buy 6 buttons; flavours grouped into mild / medium / intense; top three benefits kept, rest moved to details.

**Fashion item:** Sold-out sizes were hidden, so popular items looked thin. Change: show all sizes, greyed and labelled "sold out", with back-in-stock signup.

| # | Gap | Change | Evidence (context) |
|---|---|---|---|
| 1 | Single add-to-cart on consumable | Quantity buttons | Duke & Amir 2023 (field + lab) |
| 2 | Five claims | Best three | Shu & Carlson 2014 |

## Common Mistakes

- **Redesigning everything at once**, so no change can be attributed.
- **Hiding sold-out variants** to look tidy.
- **Feature dumps** in place of the strongest few claims.
- **Fake urgency** (invented low-stock counters).
- **Treating study effect sizes as forecasts** for this store.

## When NOT to Use

- Cart, checkout and payment friction — use `optimize-ecommerce-checkout`.
- Wording and sizing of discounts — use `design-discount-price-display`.
- Long-form landing pages for a single offer — use `design-landing-page-copy`.
