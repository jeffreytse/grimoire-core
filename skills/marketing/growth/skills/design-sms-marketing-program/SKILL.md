---
name: design-sms-marketing-program
description: Use when starting or fixing SMS, MMS, or WhatsApp marketing — collecting phone opt-ins, writing abandoned-cart, win-back, or promotional texts, deciding whether texting is worth its cost versus email, or checking whether a message, send time, or consent flow is legal under the TCPA, carrier A2P 10DLC rules, GDPR/PECR, or CASL.
source: Telephone Consumer Protection Act (47 U.S.C. §227) and FCC implementing rules (47 CFR §64.1200); CTIA, "Messaging Principles and Best Practices"; The Campaign Registry / US carrier A2P 10DLC registration requirements; EU GDPR and ePrivacy Directive 2002/58/EC; UK PECR; Canada's Anti-Spam Legislation (CASL); Meta, WhatsApp Business Platform policy and template documentation; coreyhaines31/marketingskills sms (MIT)
tags: [sms-marketing, text-message-marketing, tcpa-compliance, whatsapp-business, opt-in-consent, retention-marketing]
related: [design-email-marketing-campaign, design-customer-lifecycle-segmentation, design-website-popup, design-promotional-campaign, prevent-dark-patterns]
---

# Design SMS Marketing Program

Build a texting program on documented, explicit consent, send only short messages that are worth an interruption — triggered by behavior where possible — identify the sender every time, honor STOP instantly, and measure revenue per message against its real cost.

## Why This Is Best Practice

**Adopted by:** US carriers require A2P 10DLC brand and campaign registration for business texting on standard numbers; the CTIA Messaging Principles define opt-in, opt-out, and content expectations that carriers enforce; the TCPA requires prior express written consent for marketing texts sent with automated systems and creates statutory damages per message. E-commerce and retail brands commonly run SMS alongside email for time-sensitive, high-intent messages.
**Impact:** Texts are read quickly and drive immediate action, but each message costs money, interrupts personally, and carries legal exposure. A careless program generates opt-outs, carrier filtering, and lawsuits.
**Why best:** Treating the opt-in list as the asset — consent first, relevance second, frequency discipline third — keeps both performance and compliance.

Sources: TCPA (47 U.S.C. §227) and 47 CFR §64.1200; CTIA Messaging Principles and Best Practices; A2P 10DLC registration requirements; GDPR, ePrivacy, PECR, CASL; WhatsApp Business Platform policy; coreyhaines31/marketingskills sms (MIT)

## Steps

### 1. Decide whether SMS fits

SMS suits urgent, short, high-intent moments: cart abandonment, back-in-stock, delivery updates, appointment reminders, short-window offers. If messages are long, informational, or not time-sensitive, use email.

### 2. Build compliant opt-in

- Unticked, separate consent for marketing texts; never a condition of purchase.
- Disclosure at the point of opt-in: program name, message purpose, expected frequency, "Msg & data rates may apply", how to get help and stop, and links to terms and privacy.
- Confirm with a welcome message restating these terms (double opt-in where required or prudent).
- Store consent records: number, timestamp, source, and the exact disclosure text.

### 3. Register and configure sending

Register the brand and campaign for A2P 10DLC (US) or use toll-free verification or short codes as appropriate; outside the US, follow local sender-ID and consent rules. For WhatsApp, use approved templates outside the customer-service window and respect quality ratings.

### 4. Design triggered flows first

Welcome → abandoned cart (one or two messages) → browse abandonment (sparingly) → post-purchase (shipping, review request) → win-back. Triggered messages are more relevant than broadcasts and justify their cost.

### 5. Write each message

Start with the sender name ("Acme:"), give the reason in the first words, one specific value, one call to action with one short link, and opt-out language where required. Keep to a single segment where possible to control cost.

### 6. Set frequency and timing rules

Cap marketing sends per subscriber per week; send only within quiet-hour limits in the recipient's local time (federal and stricter state rules); suppress recent purchasers from irrelevant promos.

### 7. Honor STOP and HELP

Process all standard opt-out keywords (STOP, END, CANCEL, UNSUBSCRIBE, QUIT) immediately, confirm once, and sync across all tools. Answer HELP with brand name, support contact, and opt-out instructions.

### 8. Measure against cost

Track delivery rate, click rate, revenue per message, opt-out rate per send, and complaints. Cut message types whose revenue does not cover cost or whose opt-outs spike.

## Rules

- No marketing text without documented express written consent.
- Sender identified in every message.
- STOP is honored instantly, everywhere.
- Quiet hours follow the strictest applicable rule.
- Transactional and marketing messages are kept separate.

## Examples

**Apparel store:** Weekly blast texts produced rising opt-outs. Shifting to a welcome message, a two-step abandoned-cart flow, and back-in-stock alerts, with promos capped at two per month, raised revenue per message and cut opt-outs.

**Consent gap found:** A popup collected phone numbers with a pre-ticked box. The team switched to an unticked box with full disclosure, re-confirmed existing subscribers, and stored disclosure text with each record.

## Common Mistakes

- **Buying or importing numbers** without consent.
- **Pre-ticked or bundled consent.**
- **Texting at night** in the recipient's time zone.
- **Long messages** split into many billed segments.
- **Missing sender ID** or opt-out handling.
- **Treating SMS like email** with frequent broadcasts.

## When NOT to Use

- Email programs — use `design-email-marketing-campaign`.
- Purely transactional notifications (OTP, receipts) — follow security and transactional messaging rules.
- Legal advice for a specific dispute — consult counsel; this skill sets practice, not legal opinion.
