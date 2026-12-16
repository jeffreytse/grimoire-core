---
name: design-website-url-hierarchy
description: Use when planning a new marketing website, restructuring or migrating an existing one, or untangling a site where pages are hard to find — inconsistent URL patterns, important pages buried four or more clicks deep, orphan pages, an overloaded header menu, or no agreement on where a new page belongs.
source: Google Search Central, "SEO Starter Guide" (URL structure, site hierarchy, internal links) and "Site moves with URL changes"; Tim Berners-Lee, "Cool URIs don't change" (W3C, 1998); Rosenfeld, Morville & Arango, "Information Architecture" (4th ed., O'Reilly, 2015); Nielsen Norman Group, research on navigation and breadcrumbs; coreyhaines31/marketingskills site-architecture (MIT)
tags: [site-architecture, url-structure, internal-linking, navigation, site-migration, information-architecture]
related: [design-information-architecture-product, design-navigation-patterns, design-technical-seo-audit, design-programmatic-seo-pages, write-structured-data-markup]
---

# Design Website URL Hierarchy

Plan a marketing site's page hierarchy, URL patterns, navigation, and internal links together — so every important page is shallow, every URL is readable and permanent, and every page has a clear parent and inbound links.

## Why This Is Best Practice

**Adopted by:** Google's SEO Starter Guide recommends descriptive URLs, a logical directory structure, and internal links so crawlers and people understand how pages relate. The information-architecture discipline (Rosenfeld & Morville) and Nielsen Norman Group usability research treat clear hierarchy, consistent navigation, and breadcrumbs as foundations of findability. "Cool URIs don't change" set the norm that URLs are permanent commitments.
**Impact:** Shallow, well-linked pages are crawled and ranked more reliably and found faster by visitors; ad-hoc structures produce orphan pages, duplicate URLs, and painful migrations that lose accumulated link equity.
**Why best:** Designing hierarchy, URLs, nav, and links as one model avoids the common drift where menus, paths, and breadcrumbs each tell a different story.

Sources: Google SEO Starter Guide and site-move documentation; Berners-Lee (W3C, 1998); Rosenfeld, Morville & Arango (2015); Nielsen Norman Group; coreyhaines31/marketingskills site-architecture (MIT)

## Steps

### 1. Inventory pages and goals

List every existing and planned page with its purpose, primary audience, and traffic or conversion role. Mark the pages the business most needs found (pricing, core product, signup, top use cases).

### 2. Draw the hierarchy

Group pages into a small set of top-level sections (for example Product, Solutions, Resources, Company). Keep it broad and shallow: priority pages within roughly three clicks of the homepage. Draw it as a tree and check that each page has exactly one natural parent.

### 3. Define URL patterns per page type

- Readable, lowercase, hyphen-separated slugs: `/features/reporting`.
- Paths mirror the hierarchy, but stay short — avoid five-level nesting.
- No dates, IDs, or session parameters for content pages; no file extensions.
- One trailing-slash policy, one hostname (www or apex), HTTPS only, enforced with redirects.
- Pick one parent per concept — do not mix `/features/x` and `/product/y`.

### 4. Design navigation from the hierarchy

Header: a short list of top-level sections ordered by importance, with the primary call to action set apart. Footer: grouped utility links (product, resources, company, legal). Breadcrumbs that match the URL path on deep pages, marked up with BreadcrumbList.

### 5. Plan internal links

Hub pages link to every child; children link back to their hub and to related siblings; high-authority pages (homepage, popular posts) link to priority pages with descriptive anchor text. Run a crawl to find orphan pages and pages deeper than the target depth.

### 6. Protect URLs during changes

For any restructure, produce a complete old-URL to new-URL map, implement permanent (301/308) redirects one-to-one to the most relevant new page, avoid redirect chains, update internal links and sitemaps to the new URLs, and monitor 404s and Search Console coverage after launch.

## Rules

- Priority pages are shallow and linked from the homepage or a top-level hub.
- URLs are readable, consistent, and treated as permanent.
- Navigation, breadcrumbs, and URL paths describe the same hierarchy.
- No page is published without a parent and at least one contextual inbound link.
- Never change a URL without a one-to-one permanent redirect.

## Examples

**SaaS site with sprawl:** Features lived under `/product/`, `/features/`, and `/platform/`, and use-case pages were linked only from ads. The team consolidated to `/features/` and `/solutions/`, mapped 140 old URLs to new ones with 301s, added hub pages, and surfaced solutions in the header.

**Blog migration:** Moving from `/blog/2021/04/12/title` to `/blog/title` was done with a generated redirect map and an internal-link rewrite, so rankings held through the move.

## Common Mistakes

- **Deep nesting** that mirrors the org chart instead of user tasks.
- **Changing URLs without redirects**, or redirecting everything to the homepage.
- **Redirect chains** left from successive migrations.
- **Menus with every page** — the header becomes unusable.
- **Orphan pages** reachable only through ads or sitemaps.
- **Breadcrumbs that disagree** with the URL path.

## When NOT to Use

- In-product navigation and feature hierarchies — use `design-information-architecture-product`.
- Diagnosing crawl, rendering, or speed issues — use `design-technical-seo-audit`.
- Templated page sets at scale — use `design-programmatic-seo-pages` (and this skill for where the set lives).
