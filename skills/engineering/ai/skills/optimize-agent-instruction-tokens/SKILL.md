---
name: optimize-agent-instruction-tokens
description: Use when always-loaded agent files — CLAUDE.md, AGENTS.md, rules files, memory notes, system prompts — have grown wordy and consume a large share of the context window on every turn, and you want to cut their input tokens without losing any rule, command, path, or code they contain.
source: Huiqiang Jiang et al., "LLMLingua — Compressing Prompts for Accelerated Inference of Large Language Models," EMNLP (2023); Anthropic, Claude Code memory documentation (keep memory files concise); caveman agent skills (caveman-compress, JuliusBrussee/caveman), MIT
tags: [prompt-compression, token-optimization, agent-instructions, context-window, claude-md, cost-reduction]
related: [write-agent-instructions, design-agent-context, design-agent-memory, apply-concise-agent-output, profile-agent-token-usage]
---

# Optimize Agent Instruction Tokens

Compress always-loaded agent instruction and memory files by removing filler while preserving every technical element and the document's structure — then verify nothing protected changed and keep the original as a backup.

## Why This Is Best Practice

**Adopted by:** Anthropic's Claude Code guidance recommends keeping memory files concise because they load into every session; prompt-compression research (LLMLingua and follow-ups from Microsoft Research) and tools are used to reduce prompt size in production. The caveman skills provide a compression tool for agent memory files that preserves code and structure.
**Impact:** Jiang et al. (2023) showed that prompts could be compressed substantially (up to about 20× on some benchmarks) with little loss in task performance, because natural-language prompts contain much redundancy. Since always-loaded files are paid for on every turn, trimming them reduces cost and frees context for the actual task; the caveman project reports around 46% fewer input tokens from compressing memory files.
**Why best:** The alternatives — leaving instructions verbose, or deleting content to save space — either waste context every turn or lose rules. Compression that removes only redundant wording keeps every instruction while shrinking the cost.

Sources: Jiang, Wu, Lin, Yang & Qiu, "LLMLingua," EMNLP (2023); Anthropic documentation, "Manage Claude's memory"; JuliusBrussee/caveman `caveman-compress`

## Steps

### 1. Measure first

Count the tokens of each always-loaded file and its share of a typical context (`profile-agent-token-usage`). Prioritize the largest files loaded most often.

### 2. Prune before compressing

Delete outdated, duplicated or never-used instructions, and move detailed material behind on-demand pointers (`write-agent-instructions`). Compression should not preserve dead content.

### 3. Remove redundant wording

| Remove | Example |
|--------|---------|
| Filler and pleasantries | "basically," "please make sure to" |
| Hedging | "it might be worth considering" |
| Redundant phrases | "in order to" → "to"; "the reason is because" → "because" |
| Duplicate examples | Keep one example per pattern |
| Connective fluff | "furthermore," "additionally" |

State actions directly: "Run tests before commit."

### 4. Preserve exactly

Code blocks and inline code, URLs, file paths, commands, environment variables, version numbers, numeric values, proper nouns, technical terms, headings, list nesting, tables, and YAML frontmatter.

### 5. Verify the result

Diff protected elements between original and compressed versions (code blocks, URLs, paths, commands must be identical); re-read for meaning changes; run a few representative agent tasks to confirm behavior is unchanged.

### 6. Keep a backup and a human-readable source

Save the original (e.g., `CLAUDE.original.md`) or keep the readable version in version control, so humans can edit and recompress.

## Rules

- Measure tokens before and after.
- Prune obsolete content before compressing.
- Remove wording, never rules.
- Preserve code, paths, URLs, commands, numbers and structure exactly.
- Verify protected elements are byte-identical.
- Keep the readable original.

## Examples

**CLAUDE.md, 3,100 tokens:** Pruning removes an outdated deployment section and moves API conventions to `docs/api.md` behind a pointer (now 2,000 tokens). Compression removes filler ("You should always make sure that you run…" → "Run…") to 1,250 tokens. A script confirms all 14 code blocks, 9 paths and 6 URLs are identical. Three sample tasks behave the same; the original is kept as `CLAUDE.original.md`.

## Common Mistakes

- **Compressing dead content:** shorter but still useless.
- **Altering code or commands:** broken instructions.
- **Dropping conditions:** "unless" clauses lost in shortening.
- **No backup:** humans can't edit the compressed file comfortably.
- **No behavior check:** subtle meaning changes unnoticed.

## When NOT to Use

- Human-facing documentation — readability matters more than tokens.
- Files loaded rarely — savings are negligible.
- Legal or compliance text where exact wording must be kept.
