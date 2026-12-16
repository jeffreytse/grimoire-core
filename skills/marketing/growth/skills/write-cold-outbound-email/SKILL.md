---
name: write-cold-outbound-email
description: Use when writing or running B2B cold email outreach — first-touch emails, follow-up sequences, subject lines, or the sending setup — especially when replies are near zero, emails land in spam, the copy reads like a vendor template, or the team is unsure what is legally allowed in the recipient's country.
source: Google, "Email sender guidelines" (2024 bulk-sender requirements — SPF, DKIM, DMARC, one-click unsubscribe, spam-rate threshold) and Yahoo sender best practices; FTC, "CAN-SPAM Act — A Compliance Guide for Business"; EU ePrivacy Directive 2002/58/EC Art. 13 and national implementations; UK PECR and ICO guidance on B2B marketing; Canada's Anti-Spam Legislation (CASL); Neil Rackham, "SPIN Selling" (1988); coreyhaines31/marketingskills cold-email and prospecting (MIT)
tags: [cold-email, outbound-sales, email-deliverability, prospecting, sales-copywriting, anti-spam-compliance]
related: [apply-account-based-marketing, design-data-enrichment-waterfall, design-lead-lifecycle-handoff, write-email-subject-line, run-ab-test]
---

# Write Cold Outbound Email

Write short, peer-to-peer emails that open with something true about the recipient's situation, connect it to a problem you solve, offer one piece of relevant proof, and make one low-friction ask — sent from a properly authenticated setup, to verified addresses, within the law of the recipient's country.

## Why This Is Best Practice

**Adopted by:** B2B sales teams and outbound agencies converge on short, relevant, single-ask emails; Google and Yahoo's 2024 sender requirements made authentication, easy unsubscribe, and low spam complaint rates mandatory for bulk senders; CAN-SPAM, PECR, the ePrivacy Directive, and CASL set the legal floor. Problem-centred selling (Rackham) shows buyers respond to their own problems, not product features.
**Impact:** Relevance drives replies; deliverability decides whether the email is seen at all. Poor practice burns the sending domain and can damage the main company domain's reputation.
**Why best:** Mass-personalized templates ("I saw you're the VP of Sales at {company}") are recognized instantly. Specific observations tied to a real problem, sent at modest volume, outperform them and protect the brand.

Sources: Google Email sender guidelines (2024); Yahoo sender best practices; FTC CAN-SPAM guide; EU ePrivacy Directive Art. 13; UK PECR / ICO; CASL; Rackham, *SPIN Selling* (1988); coreyhaines31/marketingskills cold-email and prospecting (MIT)

## Steps

### 1. Check the law for each recipient country

CAN-SPAM (US) allows cold commercial email with accurate headers, a physical address, and a working opt-out. UK PECR allows B2B email to corporate addresses (not sole traders) with an opt-out; several EU member states require prior consent even for B2B; Canada's CASL requires consent with narrow exceptions. When in doubt, segment out countries that require consent.

### 2. Set up sending infrastructure

Send from a separate, similar domain (not the primary company domain), authenticate with SPF, DKIM, and DMARC, warm up new mailboxes gradually, keep per-mailbox volume modest, include a simple opt-out, and verify every list immediately before sending to keep bounces very low. Turn off open and click tracking — tracking pixels and rewritten links hurt deliverability, and opens are unreliable anyway.

### 3. Research a real reason to write

For each account or segment, find a trigger: a hiring spree, funding, a new market, a tool change, a public post, a regulatory change. The reason must connect to the problem you solve.

### 4. Write the first email

- **Subject:** 2–5 plain words that look internal ("onboarding backlog"), no clickbait or fake "Re:".
- **Opening:** the observation about them, in one line.
- **Problem:** what that usually causes, in their words.
- **Proof:** one result from a similar company.
- **Ask:** one low-friction question ("Worth a look?" / "Open to a 15-minute call next week?").
Keep it under about 100 words, plain text, no attachments, no images.

### 5. Write the follow-ups

Two to four follow-ups spaced several days apart, each adding something new (a different angle, a short resource, a relevant example) — never "just bumping this". End with a brief close-the-loop message. Stop all channels the moment someone replies or opts out.

### 6. Tailor by segment, not by mail merge

Within a list, vary the problem, the proof, and the size of the ask by role: an executive gets the business outcome and a one-line question; an operator gets the workflow pain and a concrete offer.

### 7. Measure the right outcome and test properly

Track positive replies and meetings booked per contact, not opens or total replies. Keep one variable per test and accept that small campaigns can screen lists and messages but cannot prove small differences.

## Rules

- Every email has a true, specific reason to write to this person.
- One ask per email.
- Never send from the primary company domain or to unverified lists.
- Honor opt-outs immediately and across all channels.
- Follow the strictest applicable law for the recipient.

## Examples

**Before:** "Hi {first_name}, I hope this finds you well! Acme is the leading AI-powered platform that helps companies like {company} 10x their productivity. Do you have 30 minutes this week for a demo?"

**After:** "Saw you're hiring four support agents in Lisbon. Teams scaling support that fast usually hit a wall on onboarding new agents to the knowledge base. Helpdesk Co cut ramp time from six weeks to three with us. Worth a short look?"

## Common Mistakes

- **Talking about yourself** in the first line.
- **Fake personalization** that only swaps name and company.
- **Several asks** or a 30-minute demo as the first request.
- **Tracking pixels, links, and images** that trigger filters.
- **Sending from the main domain** and damaging company email.
- **Ignoring country rules** on consent.

## When NOT to Use

- Emails to people who opted in — use `design-email-marketing-campaign`.
- Building or enriching the prospect list — use `design-data-enrichment-waterfall`.
- Named-account programs coordinated across channels — use `apply-account-based-marketing`.
