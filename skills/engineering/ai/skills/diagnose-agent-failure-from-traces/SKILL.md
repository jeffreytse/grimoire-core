---
name: diagnose-agent-failure-from-traces
description: Use when an LLM agent fails, loops, or behaves inconsistently and the team is guessing at prompt fixes — it repeats the same tool call, misreads tool results, drifts from instructions, abandons the goal, or declares success early — and full traces (reasoning, tool calls, tool results) exist or can be captured but nobody has read them systematically.
source: Hamel Husain, "A Field Guide to Rapidly Improving AI Products" (2025) and "Your AI Product Needs Evals" (2024); Shreya Shankar et al., "Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences" (UIST 2024); Mert Cemri et al., "Why Do Multi-Agent LLM Systems Fail?" (2025); Anselm Strauss & Juliet Corbin, "Basics of Qualitative Research" (1990) — open and axial coding; OpenTelemetry, Semantic Conventions for Generative AI; muratcankoylan/Agent-Skills-for-Context-Engineering interleaved-thinking reasoning-trace-optimizer (MIT)
tags: [agent-debugging, error-analysis, llm-observability, trace-analysis, ai-agents, failure-taxonomy]
related: [diagnose-agent-context-degradation, apply-evaluation-driven-development, write-eval-suite, design-agent-tool-interface, run-agent-skill-eval-loop]
---

# Diagnose Agent Failure from Traces

Read full agent traces, label the first point where each run went wrong, group those labels into a small failure taxonomy, count them, and fix the most frequent upstream cause — instead of patching prompts based on the last bad output you happened to see.

## Why This Is Best Practice

**Adopted by:** Error analysis on real traces is the core loop Husain and Shankar teach for LLM products, borrowed from qualitative research (open coding, then axial coding into categories). Agent observability tools (LangSmith, Langfuse, Arize Phoenix, Braintrust) exist to capture traces for exactly this; OpenTelemetry now defines GenAI semantic conventions for them. Cemri et al. built their multi-agent failure taxonomy the same way, from annotated traces.
**Impact:** The final output shows *that* an agent failed, not *why*. Traces show the step where it chose the wrong tool, misread a result, or dropped a constraint — and counting reveals that a few root causes explain most failures, so effort goes where it pays.
**Why best:** Guess-and-patch fixes the symptom of one run and often breaks others. Taxonomy-driven fixes are prioritized by frequency, testable against the same traces, and turn directly into eval cases.

Sources: Husain (2024, 2025); Shankar et al. (2024); Cemri et al. (2025); Strauss & Corbin (1990); OpenTelemetry GenAI conventions

## Steps

### 1. Capture complete traces

For each run: system prompt version, user input, every model turn (including reasoning, when the API exposes it), every tool call with arguments, every tool result, and the final outcome. Missing tool results make diagnosis guesswork.

### 2. Sample enough runs

Collect a mix of failures and successes (dozens, not two). Include successes — they show what "right" looks like and catch lucky passes.

### 3. Open-code the first error in each failing trace

Read the trace and write a short free-text note at the *first* step that went wrong ("called `search` with the user's whole message as query"; "ignored 404 in tool result and continued"). Downstream errors are usually consequences.

### 4. Group notes into a taxonomy

Cluster notes into 5–10 categories. Common ones:

| Category | Looks like |
|----------|-----------|
| Tool confusion | Wrong tool, malformed arguments, misread result |
| Instruction drift | Constraint followed early, dropped later |
| Goal abandonment / premature success | Stops with partial work, claims done |
| Looping | Same action repeated without new information |
| Context degradation | Ignores facts present earlier in context |
| Missing capability or information | No tool or data could have succeeded |

### 5. Count and prioritize

Tally categories. Fix the largest one first. Look at what is upstream: a vague tool description, a missing error message, an ambiguous instruction, a missing tool.

### 6. Fix and re-run on the same traces' inputs

Change one thing; re-run the failing inputs plus a sample of passing ones. Confirm the category count drops without new failures.

### 7. Promote to evals

Each confirmed failure category becomes eval cases (and, where possible, a code check or judge criterion) so it can't silently return.

## Rules

- Read traces, not just final outputs.
- Label the first error, not every downstream symptom.
- Let categories emerge from the notes; don't start from a fixed checklist.
- Prioritize by frequency and impact, not by the most recent or vivid failure.
- Re-test fixes on the same inputs and on passing cases.

## Examples

**Research agent loops:** 40 traces, 14 failures. Open coding showed 9 of 14 failed the same way: the search tool returned "no results" with no hint, and the agent retried the same query. Changing the tool's empty response to suggest broadening terms fixed most loops — a tool fix, not a prompt fix.

**Premature success:** A coding agent often reported "all tests pass" after running only one test file. Traces showed the instruction to run the full suite appeared once at the top of a long system prompt. Moving the completion check into the task template and requiring the test command output in the final report resolved it.

## Common Mistakes

- **Patching the prompt from one bad output.**
- **Reading only final answers** without tool calls and results.
- **Labeling cascades** instead of the root step.
- **Generic categories** ("hallucination") that don't point to a fix.
- **Not re-checking successes** after a fix.

## When NOT to Use

- The failure is a known long-context pattern — use `diagnose-agent-context-degradation`.
- Building the eval suite itself — use `write-eval-suite`.
- Designing tools from scratch — use `design-agent-tool-interface`.
