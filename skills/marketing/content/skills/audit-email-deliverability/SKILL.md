---
name: audit-email-deliverability
description: Use when marketing or lifecycle email lands in spam, opens or clicks drop suddenly, Gmail, Yahoo or Outlook start deferring or rejecting mail, bounce or complaint rates climb, or before a DNS change, new sending domain, warm-up, or switch of email service provider.
source: Google, "Email sender guidelines" (support.google.com/mail/answer/81126); Yahoo Sender Hub, "Sender Best Practices" (senders.yahooinc.com); Microsoft, Outlook.com requirements for high-volume senders (2025); RFC 7208 (SPF), RFC 6376 (DKIM), RFC 7489 (DMARC) and its DMARCbis successor, RFC 8058 (one-click unsubscribe), RFC 7505 (null MX); M3AAWG Sender Best Common Practices; CosmoBlk/email-marketing-bible deliverability reference (MIT)
tags: [email-deliverability, spf-dkim-dmarc, sender-reputation, inbox-placement, bulk-sender-requirements, list-hygiene, email-warm-up]
related: [design-email-marketing-campaign, write-cold-outbound-email, write-email-subject-line, design-customer-lifecycle-segmentation]
---

# Audit Email Deliverability

Diagnose why permission-based email is not reaching the inbox by walking a fixed path — authentication, reputation, provider feedback, bounce logs, sending patterns, then content — and fix the root cause before any broad send.

## Why This Is Best Practice

**Adopted by:** Gmail and Yahoo made SPF, DKIM, aligned DMARC, one-click unsubscribe and a spam-rate ceiling mandatory for bulk senders in 2024; Outlook.com followed for high-volume senders in 2025. M3AAWG's sender best practices and every major ESP's onboarding encode the same separation, warm-up and list-hygiene rules.
**Impact:** Mailbox providers now reject non-compliant bulk mail outright instead of filtering it, and "delivered" (accepted by the server) routinely overstates "inboxed" — so campaign metrics can look healthy while a large share of mail sits in spam. Authentication gaps also let attackers spoof the domain.
**Why best:** Teams that start by rewriting copy or swapping "spammy words" fix the least likely cause. Providers weight authentication, domain reputation and recipient engagement far above content, so a fixed diagnosis order finds the real fault first.

Sources: Google sender guidelines; Yahoo Sender Hub; RFC 7208 / 6376 / 7489 / 8058 / 7505; M3AAWG; CosmoBlk/email-marketing-bible

## Steps

### 1. Gather the facts before touching anything

Sending domain and subdomains, ESP(s), daily volume, bounce rate, complaint rate, which providers are affected, and every change in the last 30 days (DNS host, new tool sending "as" the domain, list import, volume jump). Read live DNS records yourself (`dig TXT example.com`, `dig TXT _dmarc.example.com`) — never diagnose from a screenshot.

### 2. Audit authentication and alignment

- **SPF:** exactly one record per name, under the 10-DNS-lookup limit. On sending domains end with `~all` and let DMARC decide; `-all` can cause SMTP rejection before DMARC runs. Use `v=spf1 -all` only on domains that never send.
- **DKIM:** 2048-bit keys, signed with a domain aligned to the visible From domain; rotate periodically.
- **DMARC:** exactly one record at `_dmarc`; `p=none` with reporting (`rua=`) is the minimum providers accept. Move sending subdomains to `quarantine` then `reject` only after aggregate reports show every legitimate sender aligned. Check that no CNAME and TXT coexist at `_dmarc`.
- **Every tool that sends as the domain** (CRM, helpdesk, billing, ESP) must be aligned via its own DKIM key or SPF include. Test each one to an outside mailbox.
- **Parked domains:** null MX, `v=spf1 -all`, DMARC `p=reject` so they cannot be spoofed.

### 3. Check the bulk-sender rules

Marketing mail carries RFC 8058 one-click unsubscribe (`List-Unsubscribe` + `List-Unsubscribe-Post`) that works with no login, honoured within two days. User-reported spam rate stays below Google's stated 0.3% ceiling, and should normally sit well under it. No deceptive "Re:"/"Fwd:" subjects or display names implying an existing thread.

### 4. Read provider feedback

Gmail Postmaster Tools (compliance status, spam rate), Microsoft SNDS/JMRP, Yahoo complaint feedback loop. Confirm a test complaint from each provider actually reaches suppression — feedback loops break silently after format or portal changes.

### 5. Check blocklists and bounce logs

Look up the sending domain and IPs on major blocklists (Spamhaus, etc.). Read SMTP bounce codes by provider: 5.7.x policy rejections point to authentication or reputation; 4xx deferrals mean slow down — back off, never fast-retry.

### 6. Check sending patterns and list health

- Separate marketing and transactional mail onto different subdomains (and streams) so a promotion cannot sink password resets.
- Sunset chronically unengaged contacts on engagement, not on bounces — a non-bouncing address is not proof anyone reads it.
- Verify addresses not mailed in months before re-sending; verification is not consent.
- Volume spikes from a cold domain or IP look like spam; ramp gradually.

### 7. Only then look at content

Broken HTML, link shorteners, mismatched link domains, image-only mail, hidden text and invisible Unicode characters. Content rarely causes a reputation problem on its own.

### 8. Warm up and migrate safely

New domain, IP or ESP: start with the most engaged recipients, increase daily volume step by step, and pause on rising complaints or deferrals. Never use synthetic "warming networks." When switching ESPs, import suppressions (unsubscribed, bounced, complained) from the old ESP before any send, cut over transactional mail last, and sync unsubscribes both ways during overlap.

### 9. Fix the root cause and monitor

Change one thing at a time, confirm with seed/placement tests rather than "delivered" counts, and monitor provider dashboards for 2–4 weeks.

## Rules

- No broad send while authentication fails or spam rate is near the provider ceiling.
- One SPF and one DMARC record per name — replace, never add a second.
- Never weaken DMARC to make a third-party tool pass; align the tool instead.
- Diagnose in order: auth → blocklists → provider feedback → bounces → patterns → content.
- Separate marketing from transactional sending.
- Unsubscribe must be one click, no login.

## Examples

**Sudden Gmail drop after a CRM rollout:** Clicks fell only at Gmail. Live DNS showed the new CRM sending as the apex domain without its own DKIM; DMARC `p=quarantine` sent its mail to spam and Postmaster spam rate rose. Fix: add the CRM's DKIM key, re-test to an outside Gmail account, then resume.

**ESP migration:** The team exported a subscriber CSV that dropped unsubscribes and complaints. Corrected plan: pull suppressions via the old ESP's API first, send to 30-day engaged contacts first, ramp over two weeks, transactional cutover last.

## Common Mistakes

- **Rewriting copy first** while authentication or reputation is the real fault.
- **Two DMARC or SPF records** after a one-click DNS wizard — providers ignore or error on duplicates.
- **Trusting "delivered" rate** as inbox placement.
- **Same domain for promotions and receipts**, so one bad campaign hurts critical mail.
- **Mailing old lists in bulk** without verification, suppression import, or warm-up.
- **Reading an open-rate drop as a deliverability problem** when it is a measurement change (privacy proxies, tracking blocks) — check clicks first.

## When NOT to Use

- Writing campaign strategy or sequences — use `design-email-marketing-campaign`.
- Cold B2B outreach setup and copy — use `write-cold-outbound-email`.
- Subject-line wording only — use `write-email-subject-line`.
