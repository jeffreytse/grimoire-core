---
name: apply-realistic-prototype-content
description: Use when filling a mockup, prototype, landing page, or demo — by hand or with an AI agent — with sample content, and it ends up as lorem ipsum, "Your headline here", John Doe and Acme Inc, round numbers, hype words, or, worse, invented prices, statistics, testimonials, and customer logos presented as facts about a real product.
source: Jeffrey Zeldman, "Content precedes design" (2008); Kristina Halvorson & Melissa Rach, "Content Strategy for the Web" (2nd ed., 2012); US FTC Guides Concerning the Use of Endorsements and Testimonials (16 CFR Part 255, revised 2023) and Trade Regulation Rule on the Use of Consumer Reviews and Testimonials (16 CFR Part 465, 2024); EU Unfair Commercial Practices Directive (2005/29/EC) Annex I; elayadesign/ai-design-skills landing-page-design skill (MIT)
tags: [prototype-content, content-first-design, placeholder-content, ux-writing, ai-generated-content, truthful-marketing]
related: [prevent-generic-ai-ui-aesthetic, write-microcopy, design-text-overflow-behavior, design-landing-page-copy, apply-defensive-copy, design-empty-states]
---

# Apply Realistic Prototype Content

Write real draft copy in the product's voice, use plausible and varied names and numbers for fictional demos, and never invent facts about a real product — mark every missing price, statistic, testimonial, or logo with an explicit placeholder until the owner supplies it.

## Why This Is Best Practice

**Adopted by:** Content-first design (Zeldman, Halvorson) is standard in content strategy and UX practice; usability teams test prototypes with realistic content because participants react to what the words say. Regulators treat fabricated endorsements as deceptive: the FTC's 2024 rule bans fake reviews and testimonials, and the EU UCPD blacklists falsely claiming endorsements.
**Impact:** Lorem ipsum hides real problems — headlines that wrap to four lines, names that overflow, tables that look empty at real data volumes — and lets layouts pass review that real copy breaks. Round, repeated numbers and stock names make demos read as fake. Invented facts that slip from a draft into production create legal and trust risk.
**Why best:** The alternatives — placeholder text, or "realistic" content that is quietly made up — either hide design problems or create false claims. Real draft copy plus marked placeholders for facts gives realism without fabrication.

Sources: Zeldman (2008); Halvorson & Rach (2012); FTC 16 CFR 255 and 465; EU Directive 2005/29/EC; elayadesign/ai-design-skills (MIT)

## Steps

### 1. Decide: real product or fictional demo

Real product page → facts come only from the owner or a cited source. Fictional demo, template, or prototype → invented names and data are fine if they're plausible and clearly not claims about a real business.

### 2. Draft the copy for real

Headlines, body, buttons, and errors in the product's voice. Say what the product does in plain terms; avoid hype ("revolutionize", "supercharge", "cutting edge", "effortless", "world class", "take it to the next level"). Sentence case for headings and buttons.

### 3. Mark missing facts explicitly

Use visible tokens — `{{price}}`, `{{customer_count}}`, `{{testimonial: name, role}}`, `{{logo}}` — never a guessed value. List the placeholders for the owner.

### 4. Make fictional data plausible

- Names: full, specific, varied, and fitting the audience and region; one face per person.
- Brands: names that sound like the product's industry.
- Numbers: not all round ($47/mo, 2.8%, 1,284 users); dates and amounts vary across lists.
- Volumes: realistic lengths and counts, including long names, empty values, and many rows.

### 5. Write system messages that are calm and specific

"Invoice sent to Dana Ruiz." "Upload failed. The file is over 20 MB." No cute interjections or exclamation marks; errors say what failed and what to do.

### 6. Stress the layout

Swap in the longest realistic strings and translations (`design-text-overflow-behavior`) and the empty case (`design-empty-states`).

## Rules

- No lorem ipsum or "headline here" in anything reviewed.
- Never invent facts about a real product; mark placeholders.
- Fictional data is plausible, varied, and specific.
- Plain claims, no hype vocabulary.
- Test with longest, shortest, and empty content.

## Examples

**Agent-built SaaS page:** First draft claimed "Trusted by 10,000+ teams" with six invented logos and a 5-star quote from "Sarah J." for a real startup. Replaced with `{{customer_count}}`, `{{logo x6}}`, `{{testimonial}}` and a list for the founder; hero copy rewritten from "Supercharge your workflow" to "Turn support tickets into a weekly bug report."

**Fictional dashboard demo:** Customers renamed from "Acme 1–5" to freight-industry names; revenue values changed from $10,000 multiples to varied figures; one 48-character company name revealed a truncation bug in the table.

## Common Mistakes

- **Lorem ipsum in usability tests.**
- **Fabricated testimonials or stats** "just for now" that ship.
- **Same stock face for two people.**
- **Every number round**, every date identical.
- **Hype words in place of specifics.**

## When NOT to Use

- Wireframes deliberately kept abstract to discuss structure only (label blocks instead).
- Writing final marketing copy — use `design-landing-page-copy`.
- Interface microcopy standards — use `write-microcopy`.
