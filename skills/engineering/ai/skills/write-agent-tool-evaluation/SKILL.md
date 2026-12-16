---
name: write-agent-tool-evaluation
description: Use when you have built an MCP server or tool set for LLM agents and need to know whether agents can actually accomplish real tasks with it — not just whether each tool returns 200 — and you have no question set that exercises multi-step tool use with answers you can check automatically.
source: Anthropic Engineering, "Writing effective tools for agents — with agents" (2025); Anthropic, "Define success criteria and build evaluations" (Claude docs); Model Context Protocol specification (modelcontextprotocol.io); anthropics/skills mcp-builder reference/evaluation.md (Apache-2.0)
tags: [mcp, agent-evaluation, tool-use, llm-evals, eval-design, ai-agents]
related: [design-agent-tool-interface, write-eval-suite, apply-evaluation-driven-development, plan-preregistered-model-eval]
---

# Write Agent Tool Evaluation

Measure a tool server by whether a context-free agent can answer realistic, multi-hop, read-only questions with it — each question independent, stable over time, and answerable with a single value checked by exact string comparison.

## Why This Is Best Practice

**Adopted by:** Anthropic's guidance on building tools for agents makes evaluation-driven iteration on realistic tasks the core loop, and its MCP server guide prescribes this question format; agent benchmarks such as tool-use suites follow the same "task + verifiable final answer" design.
**Impact:** Unit tests prove a tool executes; they say nothing about whether its name, description, schema, and response shape let a model choose it, call it correctly, and stay within context across a dozen calls. Task-level evals expose exactly those failures and give a number to compare after each change.
**Why best:** Free-form or LLM-judged answers are noisy and expensive; questions that mutate state can't be re-run; questions about live counts drift. Read-only, stable, single-value questions are cheap, repeatable, and unambiguous.

Sources: Anthropic, "Writing effective tools for agents" (2025); Anthropic evaluation docs; MCP specification; anthropics/skills mcp-builder

## Steps

### 1. Inspect the tools and the data

List the tools as the agent sees them. Using read-only calls only, explore the real dataset — find closed projects, ended threads, archived records whose facts will not change.

### 2. Draft about ten questions from real use cases

Each should be something a person assisted by an agent would genuinely ask. Aim for questions that need several sequential calls, paging, or combining records ("multi-hop").

### 3. Make each question hard in the right ways

- Avoid copying keywords from the target content — paraphrase so plain keyword search isn't enough.
- Require reading across data types: names and IDs, timestamps, file metadata, URLs.
- Include some that tempt wrong tool choices or large responses.
- Don't restrict questions to what you think the tools can do — failures are findings.

### 4. Enforce the constraints

| Property | Test |
|---|---|
| Independent | Answerable without any other question's result |
| Read-only | No create/update/delete needed |
| Stable | Answer won't change — no reaction counts, member counts, "latest" |
| Single value | One name, date, number, ID, URL, True/False, or A–D |
| Verifiable | Exact string match; specify format in the question ("Use YYYY-MM-DD.") |
| Human-readable | Prefer names and dates over opaque IDs |

### 5. Solve every question yourself

Work through each with the tools and record the answer. Drop or fix any with ambiguous or multiple valid answers.

### 6. Store in a machine-readable file

```xml
<evaluation>
  <qa_pair>
    <question>Which engineer approved the rollback of the March 2024 payments migration? Answer with their full name.</question>
    <answer>Priya Raman</answer>
  </qa_pair>
</evaluation>
```

### 7. Run, read transcripts, iterate

Run an agent with only the tool server on each question. Score accuracy, and record tool calls and tokens per question. Read failing transcripts: wrong tool, malformed arguments, truncated context, unhelpful errors. Fix the tool interface, re-run the same set, compare.

## Rules

- Evaluate task success with a context-free agent, not tool execution.
- Read-only, independent, stable, single-value, exactly verifiable.
- Specify the answer format inside the question.
- Verify every answer by hand before using it.
- Keep the set fixed between iterations so results are comparable.

## Examples

**Weak:** "How many reactions does the launch announcement have?" — changes over time. "List all channels." — not a single value.

**Strong:** "In the incident channel, a postmortem from Q3 2023 names a root cause in a third-party dependency. What was that dependency's package name?" — multi-hop, paraphrased, stable, one string.

**Illustrative finding:** Agents fail 4/10 because `search_messages` returns 500 results unpaginated and context overflows; after adding `limit`, `cursor`, and a date filter, 9/10 pass with 40% fewer tokens.

## Common Mistakes

- **Easy keyword lookups** that a single call answers — they test nothing.
- **Questions with drifting answers** (counts, "most recent").
- **Answers as lists or prose** that can't be string-matched.
- **Questions requiring writes**, which can't be re-run safely.
- **Not solving them yourself**, shipping questions with wrong keys.
- **Changing the question set each iteration**, making scores incomparable.

## When NOT to Use

- Evaluating model or prompt quality without tools — use `write-eval-suite`.
- Correctness of individual tool implementations — write ordinary unit and integration tests.
- Pre-registered comparisons of models for publication — use `plan-preregistered-model-eval`.
