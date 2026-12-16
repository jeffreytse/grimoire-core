---
name: run-social-outlier-post-analysis
description: Use when researching which social posts, videos, reels, shorts or threads from a creator, competitor or your own account actually overperformed, building a swipe file of hooks and formats, or explaining why some content took off — especially when the team is ranking posts by raw views and accounts of different sizes are being compared directly.
source: Paddy Galloway and YouTube strategy practice of outlier analysis (views relative to a channel's typical performance); YouTube Studio "Typical performance" benchmarks; robust statistics — median as a baseline resistant to outliers (Tukey, "Exploratory Data Analysis", 1977); ScrapeCreators/social-media-research-skills outlier-post-finder (MIT)
tags: [outlier-analysis, content-research, social-media-analytics, competitor-research, hook-analysis, swipe-file, content-strategy]
related: [design-social-media-strategy, design-content-calendar, write-ad-angle-variations, design-ad-creative-testing, run-customer-review-mining]
---

# Run Social Outlier Post Analysis

Find the posts that beat an account's own normal performance — not just the biggest numbers — then explain the repeatable patterns behind them, so content decisions copy what works for that audience rather than what a large account can afford.

## Why This Is Best Practice

**Adopted by:** YouTube strategists and creator agencies judge videos against the channel's typical performance (YouTube Studio itself shows performance relative to a channel's typical range); social teams use the same lift-over-baseline logic to mine competitors.
**Impact:** Raw view rankings are dominated by account size and platform distribution swings; normalising by the account's median isolates the posts where topic, hook or format genuinely made the difference. That is the signal worth replicating.
**Why best:** Mean baselines are distorted by the very viral posts you are looking for; median baselines and minimum sample sizes keep conclusions honest and directional rather than anecdotal.

Sources: YouTube Studio typical-performance benchmark; Galloway outlier method; Tukey (1977); ScrapeCreators/social-media-research-skills

## Steps

### 1. Fix the scope

Accounts or handles, platforms, time window, and whether comments and transcripts will be analysed. Use public data only and keep source URLs for every post.

### 2. Collect enough posts

At least 20 recent posts per account where available; fewer than 10 means low confidence. Keep raw metrics: views/plays, likes, comments, shares/reposts, saves, post date and format.

### 3. Choose the primary metric per platform

Video-first platforms (TikTok, Reels, Shorts, YouTube): views/plays. Text-first platforms (X, LinkedIn, Threads): engagements (likes + comments + reposts). Preserve raw metrics before building any combined score.

### 4. Compute baselines with the median

Per account, per platform, and per format where mixed (reel vs carousel, short vs long video). Do not pool accounts or platforms.

### 5. Score lift and label

`lift = post_metric / account_median`. Label: huge outlier ≥ 5×, strong 2–5×, mild 1.5–2×. Also note under-performers (≤ 0.5×) — they show what to stop. Account for post age: very recent posts have not finished accumulating.

### 6. Enrich the winners

For the top outliers, pull captions, transcripts (first 3 seconds / first line especially) and a sample of comments.

### 7. Explain why they worked

Code each outlier on: hook style, topic, format and length, emotional trigger, novelty or timeliness, proof or authority, controversy, and what comments reveal (confusion, desire, buying intent). Look for patterns that recur across several outliers — a single outlier may be luck or algorithmic distribution.

### 8. Turn patterns into tests

Write the patterns as hypotheses ("contrarian hook + before/after format"), propose content ideas built on them for your own audience, and track their lift against your own median.

## Rules

- Rank by lift over the account's own median, never by raw views across accounts.
- Use the median, not the mean, for the baseline.
- Segment by platform and format before scoring.
- State sample size and confidence; under 10 posts is directional only.
- Learn the pattern, do not copy the post — originality and attribution still apply.

## Examples

**Competitor with 2M followers vs one with 20k:** Raw views put every big-account post on top. By lift, the small account's 7× carousel on "pricing mistakes" was the strongest signal — the topic, not the reach, drove it.

**Report skeleton:**

| Rank | Post | Platform | Metric | Lift | Likely reason |
|---:|---|---|---:|---:|---|
| 1 | "I tested 5 ..." | TikTok | 820k views | 8.4× | Curiosity hook + list format |

Then: repeatable patterns, hooks worth adapting, content ideas, caveats.

## Common Mistakes

- **Sorting by views** and concluding "big accounts do X."
- **Mixing formats** so reels and static posts share one baseline.
- **Mean baselines** inflated by one viral post.
- **Drawing patterns from one outlier.**
- **Ignoring post age** and comparing yesterday's post with last month's.

## When NOT to Use

- Building an overall social strategy or channel mix — use `design-social-media-strategy`.
- Mining reviews for customer language — use `run-customer-review-mining`.
- Paid ad creative testing with controlled budgets — use `design-ad-creative-testing`.
