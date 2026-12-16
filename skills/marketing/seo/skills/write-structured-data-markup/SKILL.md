---
name: write-structured-data-markup
description: Use when adding, fixing, or reviewing schema.org structured data (JSON-LD) on a website — choosing which type fits a page (Organization, Product, Article, BreadcrumbList, LocalBusiness, Event), chasing a rich result, resolving Search Console structured-data errors, or deciding whether a markup pattern is allowed.
source: Google Search Central, "Introduction to structured data markup" and "General structured data guidelines" and the Search Gallery of supported features; schema.org vocabulary documentation; W3C JSON-LD 1.1 Recommendation (2020); coreyhaines31/marketingskills schema (MIT)
tags: [structured-data, schema-org, json-ld, rich-results, technical-seo, search-console]
related: [design-technical-seo-audit, audit-on-page-seo, write-meta-tags, design-programmatic-seo-pages, optimize-content-for-ai-search-citation]
---

# Write Structured Data Markup

Describe each page's main entity in accurate JSON-LD, using only types and properties that match visible content, checking current search-engine feature support before promising a rich result, and validating every template before and after release.

## Why This Is Best Practice

**Adopted by:** Google, Bing, Yahoo, and Yandex co-founded schema.org; Google recommends JSON-LD as the preferred format and documents which types produce search features. Major CMSs and e-commerce platforms emit JSON-LD by default.
**Impact:** Correct markup makes pages eligible for rich results (product price and availability, breadcrumbs, review snippets, events) and helps search and AI systems understand entities. Markup that misrepresents content can trigger a manual action that removes rich results site-wide.
**Why best:** JSON-LD keeps data separate from presentation (no fragile inline attributes), can be generated from the same source as the page, and is easy to validate. Tying markup to visible content avoids the most common policy violation.

Sources: Google Search Central structured data documentation and guidelines; schema.org; W3C JSON-LD 1.1; coreyhaines31/marketingskills schema (MIT)

## Steps

### 1. Identify the page's primary entity

Ask "what is this page about?" — a product, an article, an organization, a local business, an event, a recipe, a software application. One primary type per page, plus supporting types (BreadcrumbList, Organization as publisher).

### 2. Check current feature support

Look up the type in Google's Search Gallery and the relevant engine's docs. Search features change: HowTo rich results were retired in 2023, FAQ rich results were restricted to authoritative government and health sites in 2023 and have since been further reduced, and the sitelinks search box was retired in 2024. Markup for unsupported features can still describe entities, but do not promise a visual result.

### 3. Map properties to visible content

For each required and recommended property, point to the on-page element that shows it (price, rating, author, date). If the value is not visible to users, leave it out. Never mark up reviews you did not display, aggregate ratings you cannot substantiate, or availability that is not true.

### 4. Write JSON-LD from the page's data source

Generate the block server-side from the same data that renders the page, so price, stock, and dates never drift. Use `@id` URLs to connect entities (the Organization referenced by every Article), absolute URLs, ISO 8601 dates, and ISO currency codes.

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Trail Runner 2",
  "image": ["https://example.com/img/trail-runner-2.jpg"],
  "brand": {"@type": "Brand", "name": "Example"},
  "offers": {
    "@type": "Offer",
    "price": "129.00",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock",
    "url": "https://example.com/p/trail-runner-2"
  }
}
```

### 5. Validate before release

Run the Rich Results Test for engine feature eligibility and the schema.org validator for vocabulary correctness, on every template (not only one sample URL). Test pages rendered by JavaScript as the crawler sees them.

### 6. Monitor after release

Watch Search Console enhancement reports for errors and warnings, re-validate after template or CMS changes, and add a check in CI or monitoring for missing or malformed blocks on key templates.

## Rules

- Markup describes visible content — nothing hidden, nothing exaggerated.
- One primary entity per page; support it with connected types via `@id`.
- Generate from the source of truth, never hand-maintain duplicated values.
- Verify feature support in current documentation before promising rich results.
- Validate every template, and re-validate after every template change.

## Examples

**E-commerce price drift:** Product markup was hard-coded at launch, so sale prices on the page disagreed with markup and Google showed stale prices. Moving JSON-LD generation into the product template fixed the mismatch and cleared Search Console warnings.

**Blog with FAQ markup everywhere:** A SaaS blog added FAQPage to every post expecting expanded snippets. After checking current support, the team removed it from posts without a real FAQ, kept Article and BreadcrumbList, and connected all articles to one Organization `@id`.

## Common Mistakes

- **Marking up content users cannot see** (hidden reviews, invented ratings).
- **Chasing retired features** such as HowTo snippets.
- **Hand-coded values** that drift from the page.
- **Validating one URL** instead of every template.
- **Relative URLs, missing currency, or non-ISO dates.**
- **Conflicting duplicate blocks** from a plugin and a theme.

## When NOT to Use

- Broad crawl, index, or speed problems — start with `design-technical-seo-audit`.
- Writing titles and meta descriptions — use `write-meta-tags`.
- Pages whose content itself is thin — fix the content first; markup does not create value.
