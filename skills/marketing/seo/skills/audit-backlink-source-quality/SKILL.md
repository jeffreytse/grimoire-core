---
name: audit-backlink-source-quality
description: Use when deciding whether to submit a site to a directory, awesome list, launch site or guest-post outlet, when someone offers a paid or "high-DA" backlink, when a bought backlink list needs vetting, or when reviewing a site's own backlink profile for patterns that look like link spam.
source: Google Search Central, "Spam policies for Google web search" — link spam (developers.google.com/search/docs/essentials/spam-policies); Google Search Central, "Qualify your outbound links" (rel="sponsored", "ugc", "nofollow"); Google Search Central, "Disavow links to your site" guidance; Google SpamBrain and link spam update announcements (2022); zhuyansen/backlink-guard backlink-guard (MIT)
tags: [backlink-vetting, link-spam, directory-submission, google-spam-policies, link-building, off-page-seo, paid-links]
related: [design-link-building-strategy, audit-on-page-seo, design-technical-seo-audit, optimize-content-for-ai-search-citation]
---

# Audit Backlink Source Quality

Vet every link source against Google's link-spam policies and against real audience reach before submitting, verify the link after it goes live, and periodically review your own profile — so link building earns visitors and credit instead of a pattern Google ignores or penalises.

## Why This Is Best Practice

**Adopted by:** Google's published spam policies define link schemes (buying or selling links that pass ranking credit, excessive link exchanges, automated link creation, low-quality directory and bookmark links) and require `rel="sponsored"` or `nofollow` on paid links. Reputable SEO agencies vet placements for traffic and topical fit rather than third-party authority scores alone.
**Impact:** Google's SpamBrain neutralises most manipulative links, so money spent on them buys nothing; in clear cases sites receive manual actions that remove rankings. Meanwhile a genuinely relevant list or directory with real visitors sends referral traffic regardless of ranking credit.
**Why best:** Authority metrics (DA, DR) can be inflated by link networks; checking reach, topical fit, operator networks and policy signals catches the sources that look strong on paper and deliver nothing.

Sources: Google Search Central spam policies; Google "Qualify your outbound links"; Google disavow guidance; zhuyansen/backlink-guard

## Steps

### 1. Start from where your searchers already land

List the pages ranking for your target queries that are not yours: lists, directories, articles, videos, community threads. These are earned-link candidates with proven audience. Competitors' early referring domains (what linked to them in their first weeks) show which launch channels still accept new sites.

### 2. Vet each source before submitting

For every candidate, record:
- **Reach:** does it get real visitors and is it still indexed by Google? A high authority score with almost no traffic means the rating was built with links.
- **Topical fit:** does it rank for, or write about, your subject?
- **Policy signals:** sells followed links; requires a link or badge back; thousands of pages with almost none ranking (scaled low-value content); sharp, lasting loss of search traffic; links out to gambling/pharma/adult spam.
- **Operator networks:** several "different" sites sharing one template or one analytics/ads account are one source at most.

### 3. Decide per source

- **Avoid:** parked, deindexed, link sellers, network template sites, spam outbound links.
- **Free only:** valuable audience but sells followed links — take the free listing, never pay for a followed link, never link back as a condition.
- **Submit:** relevant, real audience, clean signals.
- **Caution:** one ambiguous finding — show the evidence and let the owner decide.

### 4. Submit like a human, at a human pace

Only your own project, only where it fits the list's subject and contribution rules, one submission per list, a handful per week. Vary anchors (brand, bare URL, plain description). Never use bulk or automated link-creation tools — Google names them as link spam.

### 5. Verify after it goes live

Check the live link: followed, or qualified (`nofollow`, `sponsored`, `ugc`), or behind a redirect; and whether the page is `noindex` or canonicalised elsewhere. Log date, URL, anchor and status.

### 6. Review your own profile periodically

Look for velocity spikes, one keyword anchor dominating, site-wide footer links counted as many, clusters of referrers sharing an owner, spam anchors injected by others, and links pointing at your 404 pages (redirect them to the closest live page with a 301).

### 7. Disavow only with a manual action

Google ignores most junk links. Use the disavow tool only when Search Console shows a manual action for unnatural links, or you knowingly bought links at scale.

## Rules

- Never pay for a link that passes ranking credit; paid links carry `rel="sponsored"` or `nofollow`.
- Judge sources by real reach and fit, not by an authority score.
- Treat sites sharing an operator as one source.
- Nothing is submitted on someone's behalf without their explicit approval of the exact text and destination.
- Report counts of referring domains, not just total links.

## Examples

**"DR 70 directory" offering a followed link for $99:** Traffic estimate near zero, same template as six other directories, outbound links to casino sites. Verdict: avoid.

**Curated GitHub awesome list in your niche:** Ranks for your target query, active maintainers, contribution guide. Verdict: submit one pull request following the guide, plain description anchor.

**Own-profile review:** 40% of new links in one week from footer links on a single partner site. Note it as one source; no disavow needed.

## Common Mistakes

- **Buying from "high-DA backlink lists"** — those lists collect exactly the sources Google discounts.
- **Exact-match keyword anchors** on every submission.
- **Bulk submitting to hundreds of directories** in a week.
- **Disavowing preemptively** without a manual action.
- **Counting a site-wide footer link as hundreds of links.**

## When NOT to Use

- Designing the overall link-acquisition strategy and content assets — use `design-link-building-strategy`.
- On-page or technical SEO problems — use `audit-on-page-seo` or `design-technical-seo-audit`.
