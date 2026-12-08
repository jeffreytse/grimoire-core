---
name: diagnose-ecommerce-sales-decline
description: Use when online store sales (GMV or revenue) dropped or missed target and the team is about to react — discounting, buying ads, redesigning — before knowing whether the cause is fewer visitors, a lower conversion rate, or smaller orders, and in which channel, device, or category.
source: Google Analytics ecommerce reporting guidance; Baymard Institute checkout and cart-abandonment research; standard retail KPI-tree (driver tree) practice used in management consulting
tags: [ecommerce-analytics, gmv-decomposition, conversion-rate, sales-decline, kpi-tree, root-cause]
related: [audit-marketing-funnel, optimize-marketplace-listing, apply-five-whys, run-ab-test, apply-mece]
---

# Diagnose E-commerce Sales Decline

Break sales into traffic × conversion rate × average order value, find which factor moved and where, then fix that cause.

## Why This Is Best Practice

**Adopted by:** Decomposing revenue into traffic, conversion and order value is the standard e-commerce KPI tree — it is how Google Analytics, Shopify and Adobe Analytics structure their ecommerce reports, how marketplace seller dashboards (Amazon, Tmall 生意参谋) present store performance, and how consulting firms build driver trees for retail clients.
**Impact:** Baymard Institute's aggregation of cart-abandonment studies puts the average documented online cart abandonment rate at around 70%, so small changes in checkout conversion move revenue substantially — but only if the decline is actually in conversion. Locating the factor first prevents the common waste of buying traffic when the real problem is a broken checkout, or discounting when the problem is fewer visitors.
**Why best:** The alternative — reacting to the top-line number — treats every drop the same way. Because revenue is a product of factors, each factor points to different owners and fixes (marketing for traffic, product/UX for conversion, merchandising for order value); decomposing first sends the problem to the right place.

Sources: Google Analytics ecommerce reporting documentation; Baymard Institute, cart abandonment rate statistics and checkout usability research; retail driver-tree practice

## Steps

### 1. Confirm the drop is real

Compare against the same period last year and the prior period, checking for seasonality, holidays, campaign timing and tracking changes (tag broken, consent banner change, currency or attribution change). A tracking break is the most common "decline."

### 2. Decompose sales into its factors

**Sales = Sessions × Conversion rate × Average order value**

Compute each for the decline period and the baseline. Express each factor's change as a percentage; the largest contributor is where to dig. (Optionally split conversion further: product view rate → add-to-cart rate → checkout start → purchase.)

### 3. Drill into the factor that moved

| Factor moved | Slice by | Typical causes |
|--------------|----------|----------------|
| Traffic | Channel (organic, paid, social, email, marketplace search), campaign, landing page | Ad budget cut, ranking loss, algorithm change, ended campaign, email deliverability |
| Conversion | Device, browser, funnel step, new vs returning, landing page, payment method | Checkout bug, slow page, out-of-stock, price increase, shipping cost/time, payment outage |
| Order value | Category, product mix, discount usage, items per order | Mix shift to cheap items, bundle removed, free-shipping threshold changed |

Keep slicing until the drop concentrates in a specific segment (e.g., "iOS Safari checkout step 3, since the release on the 14th").

### 4. Check external factors

Competitor promotions or price cuts, platform rule or algorithm changes, market demand (search trends), and stock outs. Rule them in or out with evidence.

### 5. State the cause and verify it

Write one sentence: "Sales fell 12% because mobile checkout conversion dropped from 2.1% to 1.4% after the payment form change on the 14th." Confirm by checking timing matches and, where possible, by reversing the change or testing a fix (`run-ab-test`).

### 6. Act on that cause and monitor

Assign the fix to the owner of that factor. Track the specific segment metric daily until it recovers, then the top line.

## Rules

- Rule out tracking and seasonality before investigating.
- Always decompose into traffic, conversion and order value before acting.
- Drill until the drop sits in a specific segment and time.
- Name one cause with evidence, then verify it.
- Fix the cause, not the top-line number (no reflex discounts or ad spend).

## Examples

**Apparel store, sales down 18% month over month:** Sessions flat, AOV flat, conversion down from 2.4% to 1.9%. Slicing by device: desktop unchanged, mobile down sharply. By funnel step: drop at shipping-options step. Cause: a new shipping-rate plugin showed delivery cost only after address entry on mobile. Fix rolled back; mobile conversion recovered within a week.

## Common Mistakes

- **Discounting first:** cuts margin when the problem was traffic or a bug.
- **Buying traffic into a broken funnel:** more visitors, same failure.
- **Stopping at the top level:** "conversion is down" is not a cause.
- **Ignoring tracking changes:** chasing a decline that is a measurement artifact.
- **Blaming seasonality without checking last year.**

## When NOT to Use

- Ongoing funnel improvement without a specific drop — use `audit-marketing-funnel`.
- Improving a single marketplace listing whose problem is already known — use `optimize-marketplace-listing`.
- Long-term strategic decline (category shrinking, brand erosion) — needs market and competitive analysis, not just a metric drill-down.
