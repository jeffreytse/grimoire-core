---
name: apply-concise-agent-output
description: Use when an AI agent's or LLM's responses are padded with pleasantries, restatements, hedging, and filler — inflating token cost, latency, and reading time — and you want shorter output that keeps every technical fact, while staying fully clear for warnings, irreversible actions, and step-by-step instructions.
source: Matthew Renze & Erhan Guven, "The Benefits of a Concise Chain of Thought on Problem-Solving in Large Language Models" (arXiv 2401.05618, 2024); Anthropic, prompt engineering documentation — controlling output length and format; US Plain Writing Act (2010) and plainlanguage.gov guidelines; caveman agent skills (JuliusBrussee/caveman), MIT
tags: [concise-output, token-efficiency, llm-verbosity, ai-agents, plain-language, cost-optimization]
related: [design-agent-context, design-prompt, write-agent-instructions, apply-technical-writing-style, apply-ai-writing-tell-removal, review-pull-request]
---

# Apply Concise Agent Output

Instruct agents to drop filler — pleasantries, restating the question, hedging, recaps — and answer in the fewest words that keep all technical substance, while switching back to full sentences where brevity could cause misunderstanding.

## Why This Is Best Practice

**Adopted by:** Model providers document verbosity control as a standard prompting technique (Anthropic's prompt engineering guidance on output length and format; OpenAI's guidance to specify desired length), and coding agents expose concise or terse output modes. The caveman agent-skill collection popularized terse "caveman" output for coding agents. Plain-language standards (US Plain Writing Act, plainlanguage.gov) have long required cutting unnecessary words in professional writing.
**Impact:** Renze and Guven (2024) found that asking GPT-3.5 and GPT-4 for concise chain-of-thought reduced average response length by roughly half with negligible effect on problem-solving accuracy for most tasks (with some drop on math for GPT-3.5). Output tokens are typically billed at higher rates than input tokens and generated sequentially, so shorter outputs cut both cost and latency; the caveman project reports output-token reductions of around 75% on its benchmarks.
**Why best:** The alternatives — default verbose responses, or ad-hoc "be brief" requests — either waste money and reading time or cut substance inconsistently. Explicit rules about what to drop, what to keep, and when to expand keep accuracy and clarity while reducing length.

Sources: Renze & Guven, arXiv:2401.05618 (2024); Anthropic documentation, "Prompt engineering overview" and output-control guidance; plainlanguage.gov, "Federal Plain Language Guidelines"; JuliusBrussee/caveman README and benchmarks

## Steps

### 1. State the output rules in the instructions

Put concise-output rules in the system prompt or always-on instructions (`write-agent-instructions`), not repeated per message.

### 2. List what to drop

| Drop | Example |
|------|---------|
| Pleasantries and sign-offs | "Sure! Happy to help." |
| Restating the question or plan | "You asked me to fix the login bug, so I will…" |
| Hedging | "It seems like maybe this might be…" |
| Filler words | "basically," "actually," "just" |
| Recaps of what was just done | Long summaries repeating the diff |

### 3. List what to keep

Exact technical terms, names, numbers, file paths and line numbers, commands, error messages quoted verbatim, code blocks unchanged, and the reasoning behind decisions when it isn't obvious.

### 4. Define when to expand

Use full, unambiguous sentences for security warnings, irreversible or destructive actions, multi-step instructions where order matters, and when the user asks for clarification or seems confused.

### 5. Match format to content

Lead with the answer; use short lists or tables for parallel items; avoid headings for short replies. Ask for structured output (JSON, fixed fields) when another program or agent consumes it.

### 6. Measure and calibrate

Compare output length, cost and task accuracy before and after on representative tasks; loosen the rules where accuracy or user understanding drops.

## Rules

- Drop filler; never drop facts.
- Keep code, commands, errors and identifiers exact.
- Lead with the answer.
- Expand for warnings, irreversible actions and ordered steps.
- Put the rules in always-on instructions.
- Verify accuracy is unchanged after tightening.

## Examples

**Verbose (69 tokens):** "Sure! I'd be happy to help you with that. The issue you're experiencing is most likely caused by the authentication middleware, which appears to be checking the token expiry using a less-than comparison rather than less-than-or-equal…" **Concise (19 tokens):** "Bug in auth middleware: token expiry check uses `<` not `<=`. Fix:" followed by the code. **Expanded where needed:** "Warning: this command permanently deletes all rows in `users`. Back up first."

## Common Mistakes

- **Cutting substance:** dropping the reason, the edge case, or the exact error.
- **Terse warnings:** ambiguous phrasing before destructive actions.
- **Compressing code or quotes:** altering what must stay exact.
- **No measurement:** accuracy loss goes unnoticed.
- **Over-terse for novices:** users can't follow fragments.

## When NOT to Use

- User-facing content where tone and warmth matter (customer support, coaching).
- Teaching or explanations for beginners — clarity outranks brevity.
- Formal documents — use `apply-technical-writing-style`.
