---
name: design-conversational-interface
description: Use when designing a chatbot, AI assistant, voice assistant, IVR, or in-app conversational flow — or fixing one where users get stuck in "Sorry, I didn't understand" loops, can't tell what the bot can do, get wrong actions from misheard input, or can't reach a human.
source: Google, "Conversation Design" guidelines (developers.google.com/assistant/conversation-design); Cathy Pearl, "Designing Voice User Interfaces" (O'Reilly, 2016); Erika Hall, "Conversational Design" (A Book Apart, 2018); H. Paul Grice, "Logic and Conversation" (1975) — cooperative principle and maxims; Amershi et al., "Guidelines for Human-AI Interaction", CHI 2019; Amazon, "Alexa Design Guide"; owl-listener/designer-skills conversational-ux (MIT)
tags: [conversation-design, chatbot, voice-ui, ai-assistant, error-recovery, dialog-flow]
related: [write-microcopy, design-feedback-patterns, design-semantic-intent-router, apply-error-prevention, run-usability-testing]
---

# Design Conversational Interface

Script a conversational interface as a set of turns — what the system says, what users might say back, and how every gap is repaired — so users always know what they can do, what the system understood, and how to get out.

## Why This Is Best Practice

**Adopted by:** Google's conversation design guidelines, Amazon's Alexa Design Guide, and Pearl's *Designing Voice User Interfaces* share the same core: sample dialogs before flows, cooperative turn-taking (Grice's maxims of quantity, quality, relation, manner), explicit vs. implicit confirmation, and escalating error reprompts. Microsoft's Guidelines for Human-AI Interaction (Amershi et al., 2019) add requirements for AI systems: make clear what the system can do and how well, support efficient correction, and scope services when in doubt.
**Impact:** Most conversational failures happen in the gaps — no input, misrecognition, out-of-scope requests — not on the happy path. Loops of identical error prompts and missing escape routes are a leading cause of abandonment and channel switching.
**Why best:** Designing the repair strategy and scope signaling up front produces predictable, trustworthy behavior whether the understanding engine is rule-based or an LLM.

Sources: Google Conversation Design; Pearl (2016); Hall (2018); Grice (1975); Amershi et al., CHI 2019; Alexa Design Guide

## Steps

### 1. Define scope and persona

List the jobs the assistant handles, the ones it explicitly does not, and the fallback (human, form, help page). Define a persona in a few adjectives that govern tone; it must never claim to be human.

### 2. Write sample dialogs first

Before flowcharts, write short realistic scripts for the happy path and for two or three messy paths (vague request, correction mid-flow, off-topic question). Read them aloud — awkward lines reveal themselves.

### 3. Design each turn

Each system turn: acknowledge, give one piece of information, then ask one clear question that signals the expected response ("Which day works — today or tomorrow?"). Put the question last. Offer quick-reply chips in text UIs for constrained answers.

### 4. Choose confirmation by risk

- **Explicit** ("Transfer $500 to Alex — confirm?") for irreversible, financial, or easily misheard inputs.
- **Implicit** ("Okay, booking for Tuesday…") for low-stakes, correctable actions.
- Allow correction at any time ("No, Wednesday").

### 5. Build the repair ladder

For no-input, no-match, and out-of-scope: first reprompt rephrases with more context; second offers examples or choices; third hands off gracefully (human, alternative channel). Never repeat the same error prompt verbatim; never pretend to understand.

### 6. Signal capability and uncertainty

Open with what the assistant can do (examples, not an exhaustive list). For AI assistants, show sources or confidence where answers may be wrong, and make it easy to rephrase, retry, or edit.

### 7. Adapt to the modality

Voice: short sentences, at most about three options per prompt, no visual references, spell out abbreviations, handle barge-in. Text: scannable messages, persistent chips, visible conversation history, typing/streaming indicators.

### 8. Test with real utterances

Run Wizard-of-Oz or transcript reviews; collect what users actually say and expand intents and repairs from those logs.

## Rules

- One question per turn, placed at the end.
- Confirmation strength matches consequence.
- Every error reprompt adds information; the third offers an exit.
- A human or alternative route is always reachable.
- The bot states what it can do and never claims to be human.

## Examples

**Appointment bot:** Users stalled after "How can I help?" Changed to "I can book, move, or cancel appointments. What would you like to do?" with three chips; no-match responses now list those three options, and a third miss offers a callback.

**Voice banking:** "Pay 50 to Sam" was sometimes misheard as 15. Added explicit confirmation stating amount and payee for all payments, with "No, change the amount" handled directly.

## Common Mistakes

- **Open-ended greetings** that hide scope.
- **Identical "Sorry, I didn't get that" loops**.
- **No escalation path** to a person.
- **Long monologues** and multiple questions in one turn.
- **Screen-thinking in voice** ("click below", long menus read aloud).
- **Overconfident AI answers** with no way to check or correct.

## When NOT to Use

- Routing user messages to intents or models technically — use `design-semantic-intent-router`.
- Writing button and error copy in graphical UIs — use `write-microcopy`.
- Tasks better served by a form or direct manipulation (dense data entry, comparing many options) — don't force them into chat.
