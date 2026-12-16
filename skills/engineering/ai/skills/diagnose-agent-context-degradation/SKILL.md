---
name: diagnose-agent-context-degradation
description: Use when an LLM agent or long chat gets worse as the session grows — ignoring facts that are present in its context, repeating a hallucination after being corrected, using tools or constraints from an earlier task, picking one of two conflicting sources silently, or degrading well before the advertised context limit — and you need to name the failure before choosing a fix.
source: Nelson F. Liu et al., "Lost in the Middle — How Language Models Use Long Contexts" (TACL 2024); Cheng-Ping Hsieh et al., "RULER — What's the Real Context Size of Your Long-Context Language Models?" (COLM 2024); Freda Shi et al., "Large Language Models Can Be Easily Distracted by Irrelevant Context" (ICML 2023); Drew Breunig, "How Long Contexts Fail" (2025); Anthropic, "Effective context engineering for AI agents" (2025); muratcankoylan/Agent-Skills-for-Context-Engineering context-degradation, context-fundamentals (MIT)
tags: [context-degradation, lost-in-the-middle, context-poisoning, ai-agents, llm-debugging, context-window, reliability]
related: [design-agent-context, design-agent-context-compaction, design-agent-filesystem-context, diagnose-agent-failure-from-traces, design-multi-agent-architecture]
---

# Diagnose Agent Context Degradation

Classify a long-context failure as lost-in-the-middle, poisoning, distraction, confusion, or clash — each has a different cause and a different fix — and confirm it with a controlled test instead of guessing.

## Why This Is Best Practice

**Adopted by:** Anthropic's context-engineering guidance treats context as a finite "attention budget" that degrades as it grows ("context rot"); Breunig's taxonomy (poisoning, distraction, confusion, clash) is widely cited by agent builders; long-context benchmarks like RULER are now standard in model evaluation because advertised windows overstate usable length.
**Impact:** Liu et al. showed accuracy drops when the needed fact sits in the middle of a long context versus the start or end. Shi et al. showed a single irrelevant passage measurably lowers reasoning accuracy. RULER found many models fall well short of their claimed context length on tasks harder than needle retrieval.
**Why best:** The common reflex — add more instructions or a correction message — feeds the problem: poisoning and clash get worse with more text. Naming the failure mode first points to the right remedy (remove, isolate, reorder, resolve) and avoids blaming the model or the prompt for a context problem.

Sources: Liu et al. (2024); Hsieh et al. (2024); Shi et al. (2023); Breunig (2025); Anthropic (2025)

## Steps

### 1. Rule out non-context causes

Re-run the same task in a fresh, short context. If it still fails, the problem is the prompt, tool, or model — not degradation. Compare several runs; one bad output is variance, not a pattern.

### 2. Measure context composition at the failure point

How full is the window? What share is system prompt, tool definitions, tool outputs, retrieved documents, history? Where does the critical information sit?

### 3. Match symptoms to a mode

| Mode | Symptom | Cause |
|------|---------|-------|
| Lost in the middle | Fact is in context but ignored | Critical info buried mid-context |
| Poisoning | Wrong claim persists after correction; plan built on a false fact | Hallucination, bad tool output, or bad summary entered context and gets re-referenced |
| Distraction | Quality drops when irrelevant docs/outputs are present | Too much low-relevance material |
| Confusion | Uses tools, constraints, or format from another task | Several tasks or tool sets mixed in one context |
| Clash | Picks one of two contradictory sources without saying so | Conflicting versions or sources with no priority rule |

### 4. Confirm with a controlled change

Change one variable and re-run: move the fact to the start/end (lost-in-middle), delete the suspect message (poisoning), drop the irrelevant documents (distraction), split the tasks (confusion), remove one source (clash). The mode whose fix restores behavior is the diagnosis.

### 5. Apply the matching fix

- **Lost in the middle:** put goals, constraints, and the key evidence at the start or end; add headings; restate critical constraints near the action.
- **Poisoning:** remove the bad content — truncate to before it or restart with only verified state. Don't stack corrections on top.
- **Distraction:** filter before loading; retrieve just-in-time; mask stale tool outputs.
- **Confusion:** one task per context; load only that task's tools; use subagents for side tasks.
- **Clash:** filter outdated versions before loading; state a source-priority rule; ask the model to flag conflicts explicitly.

### 6. Set a working budget

Find where quality falls off for your model and workload with progressively longer contexts, then trigger compaction or a fresh context before that point — usually well under the advertised maximum.

## Rules

- Diagnose before fixing; confirm with a one-variable change.
- Remove poisoned content; never correct it in place.
- Treat the advertised context window as an upper bound, not a working budget.
- Benchmark degradation on your own workload; published thresholds go stale with each model release.
- Needle-in-a-haystack success does not prove multi-fact reasoning works at that length.

## Examples

**Poisoning:** A coding agent misread a test log early on and recorded "auth tests are flaky, skip them" in its plan. Every later step skipped auth tests, even after the user said they were real failures. Adding more corrections didn't help; restarting with a handoff that omitted the false claim did.

**Confusion:** An agent doing a database migration and a UI tweak in one session started applying SQL naming conventions to React props. Splitting into two sessions fixed it.

## Common Mistakes

- **Blaming the model** and switching vendors when the context is the problem.
- **Appending "IMPORTANT: ignore the above"** instead of removing poisoned content.
- **Assuming a 1M-token window means 1M usable tokens.**
- **Loading "just in case" documents** that act as distractors.
- **Diagnosing from a single run.**

## When NOT to Use

- Designing context layout from scratch for a new agent — use `design-agent-context`.
- The mode is known and you need a compaction strategy — use `design-agent-context-compaction`.
- Failures happen in short, fresh contexts — debug the prompt or tools (`diagnose-agent-failure-from-traces`).
