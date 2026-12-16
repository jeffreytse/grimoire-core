---
name: plan-developer-community-launch
description: Use when launching a developer tool, open-source project or technical product on Hacker News (Show HN), Product Hunt, Reddit or niche developer communities — especially when the draft post reads like marketing copy, the team hopes to "go viral," is tempted to rally upvotes, or is unsure whether the product is ready for a public launch.
source: Y Combinator, "Show HN guidelines" (news.ycombinator.com/showhn.html) and Hacker News guidelines; Product Hunt launch guide (help.producthunt.com); Reddit content policy and moderator self-promotion rules; Adam Frankl, "The Developer-Facing Startup" (2023); Jakub Czakon, markepear.dev developer-marketing guides; fmerian/awesome-product-hunt; AIDevGTM/gtm-cofounder launch-it (MIT)
tags: [developer-marketing, product-launch, show-hn, product-hunt, community-launch, devtools-gtm, open-source-launch]
related: [plan-tiered-product-launch, plan-phased-launch-campaign, audit-developer-experience, write-positioning-statement, design-community-management-process, design-growth-loop]
---

# Plan Developer Community Launch

Launch to developer communities as an engineer sharing real work — plain technical title, a first comment explaining why, how and what is still rough, a founder present to answer every reply — and only once a stranger can reach first value from the docs alone.

## Why This Is Best Practice

**Adopted by:** Hacker News's Show HN guidelines require something people can try, ban vote solicitation and favour plain titles; Product Hunt's launch guide stresses maker presence and honest descriptions; subreddit rules widely restrict self-promotion. Developer-marketing practitioners (Frankl, Czakon) build launch playbooks on the same norms.
**Impact:** Developer audiences test claims, read the code and flag hype; a credible launch can bring first users, contributors and press, while astroturfing gets posts flagged, accounts banned and the story told publicly. A launch before the product is usable converts attention into churn and burns the channel.
**Why best:** Community launches are one-shot moments per venue. Matching the community's norms is the only reliable way to keep the thread alive long enough for the product to be tried.

Sources: Show HN guidelines; HN guidelines; Product Hunt launch guide; Reddit rules; Frankl (2023); Czakon (markepear.dev); fmerian/awesome-product-hunt

## Steps

### 1. Pass the readiness gate

Can a stranger reach a real result from the docs alone, without contacting you, in about an hour? Is there a free way to try it (no sales call, no waitlist for Show HN)? If not, fix onboarding first — launch traffic that bounces does not come back.

### 2. Pick the rooms by evidence

Study how comparable tools launched: which venues, which posts did well, what commenters criticised. Choose the two or three communities where your users actually are (HN, a specific subreddit, a language or framework forum, a newsletter) rather than every venue.

### 3. Write the Show HN (or equivalent) post

- **Title:** plain and specific, no hype, no emoji: "Show HN: Online schema migrations for large Postgres tables."
- **First comment, posted immediately by the maker:** why you built it (ideally your own pain), how it works technically, what is hard or limited today, and the fastest way to try it.

### 4. Adapt for Product Hunt

Short descriptive tagline without superlatives, real product screenshots (no stock imagery), a maker first comment (reuse the technical story), and a team ready to reply throughout launch day.

### 5. Adapt for Reddit and niche communities

Be a genuine participant before posting. Read each community's self-promotion rules and skip those that forbid it. Frame as "I built this to solve X — feedback welcome," tailored to that room, never the same copy pasted everywhere.

### 6. Schedule one coordinated moment

Pick a day when you can be present for hours (many teams pick a weekday morning US time for HN). Tell your own network and users on the same day — share the link, never ask for upvotes.

### 7. Be present and non-defensive

Answer every comment, especially critical ones: thank, concede fair points, say what you will fix. The comment thread is the launch.

### 8. Capture and follow through

Log feedback, issues and feature requests; reply to them in public as you ship fixes. Track signups → activated users, not upvotes.

## Rules

- Never solicit or coordinate votes; no sock puppets.
- Plain, specific titles; no superlatives or emoji.
- Disclose limitations up front.
- Something people can try now, without friction.
- Follow each community's rules; tailor per room.
- The maker stays in the thread for hours after posting.

## Examples

**Before:** "🚀 Introducing DBShift — the future of database migrations is HERE!"
**After:** "Show HN: DBShift — online schema changes for large Postgres tables." First comment: built after a 40-minute lock during a migration at a previous job; uses shadow tables and triggers; doesn't support partitioned tables yet; `brew install dbshift` and a 5-minute quickstart.

**Not ready:** Signup required a sales demo. Decision: ship a self-serve sandbox first, launch three weeks later.

## Common Mistakes

- **Marketing-copy titles** that get flagged.
- **Posting and leaving** — unanswered threads die.
- **Arguing with critics** instead of acknowledging and fixing.
- **Asking friends to upvote** — detectable and bannable.
- **Launching before the docs work**, amplifying the weakest moment.
- **Blasting identical posts** to many communities.

## When NOT to Use

- Multi-tier launches of features to an existing customer base — use `plan-tiered-product-launch`.
- Paid or multi-phase marketing campaigns — use `plan-phased-launch-campaign`.
- Fixing onboarding friction itself — use `audit-developer-experience`.
