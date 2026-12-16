---
name: design-semantic-intent-router
description: Use when an agent or chatbot decides where a message goes using brittle keyword if/else chains, regex tables, or an extra LLM call that only picks a route, and you want embedding-based intent routing with example phrasings, a confidence threshold, and an explicit fallback for unmatched messages.
source: Redis documentation — RedisVL "Semantic Router" and Redis Iris Intent Router; aurelio-labs/semantic-router project documentation; Rasa documentation on intent classification and fallback (NLU fallback threshold); redis/agent-skills add-intent-router (MIT)
tags: [intent-routing, embeddings, agents, chatbots, classification, fallback]
related: [design-semantic-llm-cache, write-eval-suite, design-rag-system, design-agent-memory, apply-evaluation-driven-development]
---

# Design Semantic Intent Router

Map each incoming message to a defined intent by nearest-neighbor similarity against curated example phrasings, accept matches only above a tuned threshold, and send everything else down an explicit fallback path — replacing keyword rules or a routing-only LLM call with a faster, cheaper, testable component.

## Why This Is Best Practice

**Adopted by:** Conversational AI frameworks have long used example-trained intent classification with a confidence-threshold fallback (Rasa's fallback classifier, Dialogflow's no-match intent); embedding-based routers such as RedisVL's Semantic Router and the open-source `semantic-router` library apply the same pattern to LLM agents.
**Impact:** A routing-only LLM call adds a full model round trip and token cost to every message; keyword rules miss paraphrases and misfire on substrings. An embedding lookup is one embedding call plus a vector search, and its behavior is inspectable: you can see which example matched and with what score.
**Why best:** Routes defined as data (intents with example phrasings and targets) are reviewable and testable like configuration; a threshold plus fallback makes "I don't know" an explicit outcome instead of a forced wrong route.

Sources: RedisVL Semantic Router docs; Redis Iris Intent Router docs; aurelio-labs/semantic-router; Rasa docs "Fallback and Human Handoff"; redis/agent-skills

## Steps

### 1. Inventory the current routes

Find where the agent decides today (if/else, regex, classifier prompt, graph conditional edges). List every route and what it dispatches to: a tool, a sub-agent, a prompt, or a direct answer.

### 2. Collect real example phrasings

For each intent gather several (start with 3–5, grow from logs) real, varied user phrasings — from logs, test fixtures, existing keywords, and classifier-prompt examples. Include short and long forms and common misspellings. An intent with no examples cannot match.

### 3. Store routes as reviewed configuration

Keep intents in a versioned file: name, description, examples, dispatch target, optional per-intent threshold. Review changes like code.

### 4. Define the no-match behavior first

Decide what happens below threshold: fall back to the general agent, ask a clarifying question, or hand off to a human. A router must be allowed to return "no match".

### 5. Tune thresholds on a labeled test set

Hold out labeled messages (including out-of-scope ones). Measure per-intent precision and recall and the out-of-scope false-accept rate across thresholds; raise thresholds for intents with costly side effects (refunds, deletions), lower for cheap ones.

### 6. Handle ambiguity

When the top two intents are close in score, treat it as ambiguous — ask, or route to the general agent — rather than picking arbitrarily. Allow multi-intent results if the agent can act on several.

### 7. Wire in and log

Replace the old routing code with the router call at the same decision point. Log message, top intents, scores, and chosen path; review misroutes and add them as examples or new intents.

### 8. Re-evaluate on change

Re-run the test set when examples, thresholds, or the embedding model change; changing the embedding model requires re-embedding all examples.

## Rules

- Routes are data: versioned, reviewed, tested.
- Every intent has real example phrasings.
- No-match is a first-class outcome with a defined fallback.
- Thresholds come from labeled evaluation, stricter for high-impact actions.
- Log scores for every decision; feed misroutes back as examples.
- Same embedding model for examples and queries.

## Examples

**Support agent.** A classifier prompt routed to `track_order`, `refund`, `tech_support`, adding ~800 ms per message. Replaced with an embedding router of ~40 examples per intent; `refund` uses a stricter threshold because it triggers a workflow; below-threshold messages go to the general agent. Labeled test set of 500 messages gates config changes in CI.

**Keyword misfire fixed.** Rule `if "cancel" in text → cancel_subscription` caught "can I cancel the meeting invite?". With semantic routing and an out-of-scope test set, the message falls below threshold and reaches the general agent.

## Common Mistakes

- **Forcing a route for every message** — no fallback means confident wrong actions.
- **Synthetic-only examples** that don't resemble real user language.
- **One global threshold** for intents with very different risk.
- **Overlapping intents** with near-identical examples — merge or disambiguate them.
- **Never revisiting examples** after launch despite logged misroutes.

## When NOT to Use

- Routing that depends on structured state (user plan, account status) — use deterministic rules on that state.
- Tasks needing multi-step reasoning to choose an action — let the LLM plan with tool calling.
- Very few, unambiguous commands (slash commands, buttons) — exact matching suffices.
