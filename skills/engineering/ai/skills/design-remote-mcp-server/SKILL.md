---
name: design-remote-mcp-server
description: Use when building or reviewing a remote (HTTP-hosted) Model Context Protocol server that AI clients connect to over the network — deciding transport, OAuth authorization, token validation, session handling, and how to shape tools so agents use them correctly — rather than a local stdio server on the user's machine.
source: Model Context Protocol specification (2025-06-18 and later) — Transports and Authorization; MCP "Security Best Practices"; IETF RFC 9728 OAuth 2.0 Protected Resource Metadata (2025); IETF RFC 8707 Resource Indicators for OAuth 2.0 (2020); OAuth 2.1 (draft-ietf-oauth-v2-1); Anthropic Engineering, "Writing effective tools for agents" (2025); Cloudflare, "Code Mode" (2025); cloudflare/skills agents-sdk mcp and codemode (Apache-2.0)
tags: [model-context-protocol, mcp-server, oauth, tool-design, ai-agents, api-security]
related: [design-llm-plugin-security, design-llm-action-boundaries, apply-oauth2-security, design-prompt-injection-defense, apply-api-rate-limiting, apply-edge-function-runtime-patterns]
---

# Design Remote MCP Server

Build a network-hosted MCP server as an OAuth-protected resource server over Streamable HTTP, validate every token's audience, never pass client tokens through to upstream APIs, keep sessions non-authoritative, and expose a small set of outcome-oriented tools with tight schemas.

## Why This Is Best Practice

**Adopted by:** The MCP specification defines Streamable HTTP as the remote transport and, for HTTP transports, makes servers OAuth 2.1 resource servers that publish Protected Resource Metadata (RFC 9728) and accept only tokens issued for them (RFC 8707 resource indicators). The spec's Security Best Practices explicitly forbid token passthrough and warn about confused-deputy and session-hijacking attacks. Anthropic's tool-writing guidance and Cloudflare's Code Mode both push toward fewer, higher-level tools with clear contracts.
**Impact:** A remote MCP server is an API reachable by any client and driven by a model that can be prompt-injected. Accepting tokens minted for another service, or forwarding the client's token upstream, lets one compromised client act with privileges the user never granted this server. Dozens of thin CRUD tools inflate context and cause wrong-tool calls.
**Why best:** Treating the server as a standard OAuth resource server reuses mature identity infrastructure instead of inventing API-key schemes; designing tools for an LLM caller reduces errors more than prompt tweaks on the client.

Sources: modelcontextprotocol.io specification — Transports, Authorization, Security Best Practices; RFC 9728; RFC 8707; OAuth 2.1 draft; Anthropic Engineering (2025); Cloudflare blog "Code Mode" (2025)

## Steps

### 1. Use Streamable HTTP and prefer stateless handling

Serve one HTTP endpoint per the current spec's Streamable HTTP transport; keep the deprecated HTTP+SSE transport only for legacy clients. Handle each request statelessly where possible; if you keep session state, store it outside the process (actor, database) so any instance can serve it.

### 2. Act as an OAuth 2.1 resource server

Publish Protected Resource Metadata naming your authorization server(s); return `401` with a `WWW-Authenticate` header pointing to it. Use an established authorization server (your IdP or a hosted one) with PKCE; support dynamic client registration if your clients need it.

### 3. Validate every token's audience and scope

Accept only access tokens issued for this server (audience/resource matches your canonical URI), unexpired, with required scopes. Reject tokens minted for other resources even if signed by the same IdP. Check authorization per tool call, not only at connect.

### 4. Never pass client tokens through

When a tool calls an upstream API, obtain a separate token for that API (token exchange, or the server's own OAuth client with per-user consent). Forwarding the MCP client's token upstream bypasses audience checks and audit trails.

### 5. Prevent confused-deputy consent

If your server proxies a third-party OAuth provider with a static client id, obtain explicit user consent for each dynamically registered client before redirecting, and validate redirect URIs exactly.

### 6. Treat session ids as routing, not authentication

Generate session ids with a secure random source, bind them to the authenticated user, and still authenticate every request. Validate the `Origin` header on HTTP requests to block DNS-rebinding against servers reachable from browsers.

### 7. Design tools for an LLM caller

Expose a few outcome-oriented tools (`schedule_meeting`) over many low-level ones (`list_users`, `list_events`, `create_event`). Write descriptions that state when to use the tool and what it returns. Use strict input schemas with enums and bounds. Return concise, high-signal results with pagination and filters; return actionable error messages. For complex multi-tool orchestration, consider exposing a typed API the model writes code against, executed in a sandbox with no outbound network.

### 8. Bound and observe

Rate-limit per user and per tool, cap result sizes, set timeouts on upstream calls, mark destructive tools so clients require confirmation, and log tool calls with user, client, and arguments (minus secrets).

## Rules

- Remote servers authenticate with OAuth; no static shared API keys for user data.
- Accept only tokens whose audience is this server.
- No token passthrough to upstream services.
- Authorize each tool call, not just the connection.
- Session ids are never credentials.
- Tool output is untrusted input for the model — do not embed instructions in it.
- Fewer, well-described tools beat exhaustive endpoint mirrors.

## Examples

**Audience check:** A server at `https://mcp.example.com` receives a valid JWT from the company IdP with `aud: https://api.example.com`. It rejects it with `401` — the token was issued for a different resource.

**Token exchange, not passthrough:** The `create_issue` tool needs the user's GitHub access. The server runs its own GitHub OAuth flow per user, stores the GitHub token server-side keyed by the MCP user, and never sends the MCP access token to GitHub.

**Tool consolidation:** A server mirroring a REST API exposed one tool per endpoint, and agents often picked the wrong one or chained five calls for one task. Replacing them with a handful of task-level tools with enum-typed inputs shrinks the tool list in context and leaves the model fewer wrong choices.

## Common Mistakes

- **Accepting any token signed by the IdP** without checking audience.
- **Forwarding the client's bearer token** to downstream APIs.
- **Auth only at session start**, then trusting the session id.
- **One tool per REST endpoint**, with vague descriptions.
- **Unbounded results** that flood the model's context.

## When NOT to Use

- Local stdio MCP servers running as the user — authorization comes from the OS process boundary.
- General tool/plugin threat modelling for LLMs — use `design-llm-plugin-security`.
- Deciding which agent actions need human approval — use `design-llm-action-boundaries`.
