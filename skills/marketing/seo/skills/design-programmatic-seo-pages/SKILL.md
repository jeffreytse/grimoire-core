---
name: design-programmatic-seo-pages
description: Use when planning to generate hundreds or thousands of search landing pages from a template and a dataset — "[service] in [city]", "[tool A] + [tool B] integration", "[X] vs [Y]", "best [category] for [audience]", glossary or directory pages — or when an existing templated page set is indexed poorly, flagged as thin, or cannibalizing itself.
source: Google Search Central, "Spam policies for Google web search" (scaled content abuse, doorway pages) and "Creating helpful, reliable, people-first content"; Google, "Large site owner's guide to managing your crawl budget"; coreyhaines31/marketingskills programmatic-seo (MIT)
tags: [programmatic-seo, templated-pages, scaled-content, search-intent, internal-linking, indexation]
related: [design-keyword-strategy, design-website-url-hierarchy, write-structured-data-markup, design-technical-seo-audit, audit-on-page-seo]
---

# Design Programmatic SEO Pages

Build a templated page set only where a repeatable search pattern meets a dataset that makes every page genuinely different and useful — then launch in batches, link the set into the site, and prune pages that do not earn traffic.

## Why This Is Best Practice

**Adopted by:** Large marketplaces and SaaS companies (travel, real estate, job, integration, and template directories) grow organic traffic with data-driven page sets. Google's spam policies explicitly target the failure mode: "scaled content abuse" and doorway pages that exist only to rank for variations of a query.
**Impact:** A sound page set captures long-tail demand no team could write by hand; a thin one can drag down how search engines assess the whole site and waste crawl budget.
**Why best:** The deciding factor is unique value per page. Swapping a city name into identical copy fails both users and search policy; pages built on proprietary or well-structured data, matched to a real query pattern, succeed.

Sources: Google Search Central spam policies (scaled content abuse, doorway abuse); Google helpful-content guidance; Google crawl budget guide for large sites; coreyhaines31/marketingskills programmatic-seo (MIT)

## Steps

### 1. Find a repeatable query pattern with real demand

Express the pattern as `head term + modifier` (for example "invoice template for [industry]"). Validate with keyword data that many modifier values have search volume and that the intent is the same across them. If only a handful of variants have demand, write those pages by hand instead.

### 2. Confirm you have the data that makes each page different

List the fields each page will show and where they come from. Rank data sources by defensibility: proprietary (your usage data, benchmarks, inventory) > curated or enriched public data > raw public data anyone can scrape. If the only thing that varies is the modifier word, stop.

### 3. Match the template to the intent

Search the pattern yourself and study what ranks: tables, listings, calculators, step lists, reviews. Design a template whose main content answers that intent above the fold, with conditional sections that appear only when data exists (no empty "N/A" blocks).

### 4. Set a per-page quality bar

Before generating, define minimums: required fields present, a minimum count of unique data points, original summary text that references this page's data, and no near-duplicate of another page. Pages that miss the bar are not published (or are `noindex`).

### 5. Plan URLs and internal links

Use one clean, consistent URL pattern (`/integrations/slack/`, not query strings). Create hub pages that list and link the set, link sibling pages to each other by meaningful relationships (same category, nearby city), and link the set from relevant core pages so it is not orphaned.

### 6. Plan indexation and launch in batches

Publish a first batch (for example the highest-demand slice), submit a segmented sitemap for the set, and watch indexing and impressions in Search Console before scaling. Avoid publishing tens of thousands of URLs at once on a young domain.

### 7. Monitor, improve, and prune

Track per-segment indexed rate, impressions, clicks, and conversions. Improve templates where pages are indexed but not ranking; consolidate or remove pages with no impressions after a reasonable window; fix cannibalization where two pages target the same query.

## Rules

- Every page must be useful to a visitor who lands on it from search, with no other context.
- One query intent per URL; never let two generated pages target the same term.
- Data quality is the product — stale or wrong data is worse than no page.
- Publish in batches and expand only on evidence.
- No doorway patterns: pages that funnel users to the same destination with no distinct value.

## Examples

**Integration directory:** A workflow SaaS generated one page per supported app pair, pulling real trigger/action lists, setup steps, and usage counts from its own product data. Pairs with no real integration were excluded. The set became its largest organic entry point.

**Failed local pages:** An agency generated 2,000 "[service] in [town]" pages with identical copy. Most were never indexed and overall site visibility fell. Rebuilding around 60 cities with real case studies, local pricing, and team members recovered the traffic.

## Common Mistakes

- **Thin content** — only the modifier changes.
- **Over-generation** — pages for combinations nobody searches.
- **Keyword cannibalization** between near-identical variants.
- **Orphaned sets** reachable only through the sitemap.
- **Launching everything at once** and having no way to tell what works.
- **Never pruning** — dead pages dilute crawl and quality signals.

## When NOT to Use

- Fewer than a few dozen viable variants — hand-write them.
- No dataset that differs per page — invest in editorial content instead (`design-content-marketing-strategy`).
- Diagnosing an existing site-wide technical problem — use `design-technical-seo-audit`.
