---
name: apply-agent-database-query-guardrails
description: Use when an AI agent or LLM tool will query a production or analytical database (SQL warehouse, ClickHouse, Postgres, MongoDB) — the agent guesses table and column names, runs SELECT * on large tables, issues queries with no LIMIT, timeout, or scan cap, or a single generated query could saturate the cluster.
source: ClickHouse/agent-skills clickhouse-best-practices — rules agent-discovery-schema and agent-query-safety (Apache-2.0); ClickHouse docs, "Restrictions on Query Complexity" (max_rows_to_read, max_execution_time); PostgreSQL docs, statement_timeout and default_transaction_read_only; OWASP Top 10 for LLM Applications (2025), LLM06 Excessive Agency
tags: [ai-agents, database-safety, query-limits, schema-discovery, least-privilege, llm-tools]
related: [prevent-destructive-agent-commands, design-llm-action-boundaries, design-agent-tool-interface, configure-postgres-production-guardrails, optimize-warehouse-query-cost]
---

# Apply Agent Database Query Guardrails

Make every agent database session discover the schema before querying and run only read-only, bounded queries — capped rows, capped scan size, and a wall-clock timeout — enforced by the database, not just requested in the prompt.

## Why This Is Best Practice

**Adopted by:** ClickHouse's official agent skill marks schema discovery and per-query safety limits as critical, non-negotiable rules for agents; OWASP's LLM Top 10 lists excessive agency (tools with more power than the task needs) as a core LLM application risk.
**Impact:** Agents write plausible SQL against guessed names, and a `LIMIT` alone does not stop a full scan — the database may read billions of rows to return 100. One unbounded aggregation or cross join can exhaust memory or I/O for every other user of a shared cluster.
**Why best:** Prompt instructions are probabilistic; database-enforced limits are deterministic. Combining a discovery workflow (so queries hit sort keys and indexes) with server-side caps and a read-only role makes the failure mode "query aborted, agent narrows filters" instead of "cluster degraded".

Sources: ClickHouse/agent-skills (agent-discovery-schema, agent-query-safety); ClickHouse docs, query complexity settings; PostgreSQL docs, Client Connection Defaults; OWASP Top 10 for LLM Applications 2025

## Steps

### 1. Give the agent a dedicated read-only identity

Create a database user/role for the agent with SELECT-only grants on the schemas it needs, no DDL/DML, and its own resource profile or quota. Prefer a read replica or a separate compute group for analytical stores.

### 2. Enforce limits server-side

Attach limits to the agent's role or profile so they apply even if the agent omits them:

- Row and byte scan caps (ClickHouse `max_rows_to_read`, `max_bytes_to_read`; warehouse "maximum bytes billed").
- Wall-clock timeout (ClickHouse `max_execution_time`; Postgres `statement_timeout`).
- Result size cap (`max_result_rows`, or a tool-side row cap).
- Memory cap and concurrency limit per user.

### 3. Require a discovery sequence before the first query

The agent's tool instructions (or a dedicated tool) walk: databases → tables with row counts and sizes → columns, types, and comments → sort/primary keys, partition keys, and indexes → a small sample (`LIMIT 5`). Never let it assume table or column names.

### 4. Plan queries against keys

Filter on the sort key, partition key, or indexed columns, and add an explicit time range on large fact tables. Run `EXPLAIN` on anything touching a large table to check estimated rows before executing.

### 5. Explore progressively

Start with counts and small samples, then widen. Always include `LIMIT`; never `SELECT *` on wide or large tables — name the columns needed.

### 6. Recover by narrowing, not retrying bigger

On timeout or limit errors the agent tightens filters (shorter time window, extra predicate, pre-aggregation) instead of raising limits. Raising a limit is a human decision.

### 7. Log and review

Log every agent-issued query with its user, duration, and rows/bytes read. Review the heaviest queries to tune tool instructions and limits.

## Rules

- NEVER give an agent credentials that can write, alter, or drop.
- NEVER rely on prompt text alone for limits — enforce them in the database role or tool wrapper.
- ALWAYS discover schema and keys before the first query on an unfamiliar database.
- ALWAYS include LIMIT and a time-bounded filter on large tables.
- `LIMIT` caps output, not work — also cap rows/bytes scanned and execution time.

## Examples

**Unbounded analytics question:** "How many users churned last quarter?" produced `SELECT * FROM events WHERE type = 'cancel'` on a multi-billion-row table. With guardrails: discovery showed `ORDER BY (type, toDate(ts))`; the agent issued `SELECT count(DISTINCT user_id) FROM events WHERE type = 'cancel' AND ts >= '2026-07-01' AND ts < '2026-10-01'`, under a role with a 30-second timeout and a scan cap.

**Postgres support agent:** Role `agent_ro` with `default_transaction_read_only = on` and `statement_timeout = '15s'`, granted SELECT on a reporting schema of views that exclude PII columns.

## Common Mistakes

- **Treating `LIMIT 100` as a safety cap** — the scan still reads the whole table.
- **Reusing the application's read-write connection string** for the agent tool.
- **Limits only in the system prompt**, silently dropped by the model on a long task.
- **Auto-retrying a timed-out query** with a higher timeout.
- **Letting the agent read raw PII tables** when a curated view would answer the question.

## When NOT to Use

- Agents that must write data — design explicit, narrow write tools with human approval instead (see `design-llm-action-boundaries`).
- Preventing destructive shell or git commands — use `prevent-destructive-agent-commands`.
- Tuning human analysts' warehouse spend — use `optimize-warehouse-query-cost`.
