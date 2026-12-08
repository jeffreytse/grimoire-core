---
name: apply-kano-model
description: Use when deciding which features, services, or improvements to prioritize and the team can't tell which ones users merely expect, which ones increase satisfaction the more you deliver, and which ones would delight — for example, separating pain points, "nice to have" wishes, and wow moments in a roadmap.
source: Noriaki Kano, Nobuhiku Seraku, Fumio Takahashi & Shinichi Tsuji, "Attractive Quality and Must-Be Quality," Journal of the Japanese Society for Quality Control (1984); Center for Quantitative Management (CQM), "Kano's Methods for Understanding Customer-Defined Quality" (1993)
tags: [kano-model, feature-prioritization, customer-satisfaction, user-needs, product-roadmap, delight]
related: [design-voice-of-customer-program, write-prd, run-user-interview, design-user-persona, apply-product-simplicity]
---

# Apply Kano Model

Classify features by how they affect satisfaction — must-be, performance, attractive, indifferent, reverse — using a paired-question survey, then prioritize must-bes first, invest in performance, and add a few delighters.

## Why This Is Best Practice

**Adopted by:** The Kano model is a standard tool in quality management and product management — taught in Six Sigma and Quality Function Deployment training, used by automotive and electronics manufacturers for requirements prioritization, and built into product tools and practice guides (Productboard, Atlassian, Nielsen Norman Group). It originated in Japanese quality management with Kano's 1984 paper.
**Impact:** Kano's research showed that satisfaction is not linear in quality: missing a basic expectation causes strong dissatisfaction, but delivering it produces no extra satisfaction, while attractive features delight when present and aren't missed when absent. Classifying features this way prevents over-investing in basics beyond "good enough" and under-investing in what users actually reward.
**Why best:** The alternatives — asking users to rank features, or prioritizing by request volume — treat all requests as one kind of need. Users rarely ask for delighters and take basics for granted, so request counts miss both. Kano's paired questions reveal the category, which tells you how much to invest.

Sources: Kano et al., "Attractive Quality and Must-Be Quality," Hinshitsu 14(2) (1984); CQM, "Kano's Methods for Understanding Customer-Defined Quality," Center for Quality of Management Journal 2(4) (1993)

## Steps

### 1. List candidate features

Write 10–25 features or service attributes as user-understandable statements ("Export reports to Excel," "Same-day delivery").

### 2. Ask the paired questions

For each feature, ask target users two questions, each with five answers (I like it / I expect it / I'm neutral / I can tolerate it / I dislike it):
- **Functional:** "How would you feel if the product had this?"
- **Dysfunctional:** "How would you feel if the product did not have this?"

Survey at least 20–30 users per segment; segments often classify features differently.

### 3. Classify each answer pair

| Category | Typical answer pattern | Meaning |
|----------|------------------------|---------|
| Must-be (basic) | Expect it / dislike its absence | Absence causes dissatisfaction; presence goes unnoticed — the pain point |
| Performance (one-dimensional) | Like it / dislike its absence | More is better, linearly — speed, price, capacity |
| Attractive (delighter) | Like it / neutral about absence | Delights when present; not missed if absent — the wow moment |
| Indifferent | Neutral / neutral | Doesn't matter to users |
| Reverse | Dislike it / like its absence | Users prefer it absent |
| Questionable | Like / like, or dislike / dislike | Contradictory — question misunderstood |

Use the standard Kano evaluation table; assign each feature its most frequent category.

### 4. Prioritize

1. Fix must-be gaps first — every missing basic loses users.
2. Invest in performance features where you can beat competitors.
3. Add one or two attractive features to differentiate.
4. Drop indifferent and reverse features.

### 5. Revisit regularly

Categories drift: today's delighter becomes tomorrow's expectation (as with mobile apps or free shipping). Re-survey every 12–18 months or when the market shifts.

## Rules

- Ask both functional and dysfunctional questions for every feature.
- Classify by segment; don't average different users together.
- Meet all must-be needs before investing in delighters.
- Don't over-invest in must-bes beyond "fully meets expectation."
- Re-survey periodically; categories decay over time.

## Examples

**Banking app roadmap:** Survey of 120 users. Must-be: secure login, accurate balance. Performance: transfer speed, low fees. Attractive: automatic spending insights. Indifferent: custom app themes. Roadmap: fix the occasional balance delay (must-be gap), speed up transfers, build spending insights; cancel themes.

## Common Mistakes

- **Only asking "would you like it?":** everything looks attractive.
- **Mixing segments:** power users' must-bes averaged with novices' indifference.
- **Chasing delighters while basics fail:** wow features don't compensate for broken basics.
- **Treating categories as permanent:** yesterday's delighter is now expected.
- **Too many features in one survey:** respondents tire and answer randomly.

## When NOT to Use

- Very early discovery when you don't yet know what features to test — run generative interviews first (`run-user-interview`).
- Highly technical infrastructure work users never see.
- Decisions driven by regulation or strategy rather than satisfaction.
