---
name: design-agent-tool-interface
description: Use when building an MCP server, function-calling tools, or any API surface that an LLM agent will call — and agents pick the wrong tool, pass malformed arguments, flood their context with huge responses, loop on vague errors, or can't tell which tools are safe to call without confirmation.
source: Model Context Protocol specification (modelcontextprotocol.io — tools, tool annotations, pagination); Anthropic Engineering, "Writing effective tools for agents — with agents" (2025); Anthropic tool-use documentation, tool definition best practices; anthropics/skills mcp-builder (Apache-2.0)
tags: [mcp, tool-design, function-calling, ai-agents, api-design, error-messages, pagination, tool-annotations]
related: [design-llm-plugin-security, design-llm-action-boundaries, design-prompt, design-agent-context, design-restful-api, apply-concise-agent-output, write-agent-tool-evaluation]
---

# Design Agent Tool Interface

Design tools for a reader with no context and a limited context window — namespaced action names, narrow descriptions that match behavior exactly, validated and documented inputs, paginated and filterable outputs, actionable errors, and honest behavior annotations.

## Why This Is Best Practice

**Adopted by:** The Model Context Protocol (supported by Claude, ChatGPT, VS Code/Copilot, Cursor and others) standardizes tool schemas, annotations, and pagination; Anthropic's tool-use docs and engineering guidance on writing tools for agents, and OpenAI's function-calling guide, all converge on the same rules — clear names, detailed descriptions, constrained schemas, concise responses.
**Impact:** The tool definition is the only documentation the model sees. Vague names cause wrong-tool selection when several servers are loaded together; unbounded list responses consume the context the agent needs to reason; opaque errors make agents retry blindly or give up.
**Why best:** Wrapping every REST endpoint one-to-one with its raw JSON is the default, and it optimizes for the API author, not the agent. Designing for the agent's selection, argument-filling, and context budget is what makes the same backend usable.

Sources: MCP specification; Anthropic, "Writing effective tools for agents" (2025); Anthropic tool-use docs; anthropics/skills mcp-builder

## Steps

### 1. Choose coverage versus workflow tools

List what users will actually ask agents to do. Cover the common operations of the underlying API so agents can compose them; add higher-level workflow tools only where a task always chains the same calls. When unsure, prefer broad, composable coverage.

### 2. Name tools for discovery

- `snake_case`, verb first, with a service prefix: `github_create_issue`, `slack_search_messages` — not `create_issue`, which collides when several servers are loaded.
- One consistent verb vocabulary (`list`, `get`, `search`, `create`, `update`, `delete`).
- Server name general and versionless (`slack-mcp-server`).

### 3. Write descriptions that match behavior exactly

State what the tool does, when to use it versus its neighbors, what it returns, and side effects. Describe each parameter with format, constraints, and an example (`"ISO 8601 date, e.g. 2025-03-01"`). If the description promises something the code doesn't do, the agent will rely on it.

### 4. Constrain inputs with schemas

Use Zod/Pydantic/JSON Schema for types, enums, ranges, and required fields. Prefer enums and human-meaningful identifiers (names, emails) over opaque IDs the agent must look up first. Validate and sanitize everything server-side (paths, URLs, sizes).

### 5. Budget the response

- Paginate every list: respect `limit`, default to a modest page (20–50 items), return `has_more` plus `next_cursor`/`next_offset` and a total when cheap.
- Offer filters so agents narrow server-side instead of reading everything.
- Return only fields that help the next decision; offer a `response_format` (concise Markdown vs. detailed JSON) or `detail` level when both audiences exist.
- Show display names with IDs in parentheses; human-readable timestamps.
- Truncate oversized output with an explicit note and how to narrow it.
- Provide `outputSchema`/structured content where the client supports it.

### 6. Make errors actionable

Return tool errors inside the result (`isError: true`), not as protocol failures, and tell the agent what to do next: `"No channel named 'eng-oncall'. Use slack_list_channels with query='oncall' to find the exact name."` Don't leak stack traces, secrets, or internal hostnames.

### 7. Declare behavior with annotations

Set `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint` truthfully so clients can decide what needs confirmation. Annotations are hints, not security — enforce authorization server-side.

### 8. Handle transport and auth basics

stdio for local single-user servers (log to stderr, never stdout); streamable HTTP for remote/multi-client. Secrets from environment, never code. For local HTTP servers, bind to `127.0.0.1` and validate `Origin`.

### 9. Test with a real agent

Inspect the tool list as the model sees it (e.g. MCP Inspector), then run realistic multi-step tasks and read transcripts for wrong-tool choices, malformed arguments, and wasted tokens. Fix descriptions and responses, re-run. Build a formal question set with `write-agent-tool-evaluation`.

## Rules

- The tool definition is the documentation — write it for a reader with zero context.
- Prefix names with the service; verbs first.
- Descriptions must match behavior exactly.
- Every list paginates; every large response is filterable or truncated with guidance.
- Errors state the cause and the next step.
- Annotations are truthful; security is enforced in code.

## Examples

**Before:** `search(q)` returns 2,000 raw message objects (40 fields each, epoch timestamps). Error: `500 Internal Server Error`.

**After:** `slack_search_messages(query, channel?, after?, before?, limit=20, cursor?, response_format="markdown")` returns 20 messages as `"2025-03-04 14:02 — Dana Lee (U02AB): Deploy is green"` with `has_more: true, next_cursor`. Invalid date error: `"'after' must be ISO 8601 (e.g. 2025-03-01); got '3/1'."` Annotations `readOnlyHint: true, openWorldHint: true`.

**Destructive tool:** `github_delete_branch` carries `destructiveHint: true, idempotentHint: true`; its description says it cannot delete the default branch and suggests `github_list_branches` to confirm the name.

## Common Mistakes

- **One tool per endpoint, raw JSON passthrough** — agent drowns in fields it doesn't need.
- **Generic names** (`search`, `get_data`) that collide across servers.
- **No pagination** or ignoring `limit`.
- **Errors that only say "failed"** or leak internals.
- **Descriptions that oversell** — the agent trusts them.
- **Logging to stdout** in a stdio server, corrupting the protocol stream.
- **Treating annotations as access control.**

## When NOT to Use

- Securing what an agent is allowed to do and validating invocations — use `design-llm-plugin-security` and `design-llm-action-boundaries`.
- Public HTTP APIs consumed by human-written clients — use `design-restful-api`.
- Writing the prompts and system instructions around the tools — use `design-prompt`.
