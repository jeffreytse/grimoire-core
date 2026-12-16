---
name: design-graphql-schema
description: Use when creating or changing GraphQL SDL (schema.graphql, typeDefs) — adding types, fields, arguments, or mutations, deciding nullability, modeling pagination or expected errors, or reviewing a schema that mirrors database tables, returns unbounded lists, or breaks existing clients on deploy.
source: GraphQL Specification (graphql.org/spec, October 2021 edition); GraphQL Foundation, "Best Practices" (graphql.org/learn/best-practices); Relay, "GraphQL Cursor Connections Specification"; Principled GraphQL (Apollo); apollographql/skills graphql-schema (MIT)
tags: [graphql, api-design, schema-design, nullability, pagination, schema-evolution]
related: [apply-graphql-security, design-restful-api, design-api-versioning-strategy, design-contract-testing, write-graphql-client-operations]
---

# Design GraphQL Schema

Design a GraphQL schema around client use cases and business operations, with intentional nullability, bounded lists, typed expected errors, and additive-only evolution, so it stays usable and never breaks deployed clients.

## Why This Is Best Practice

**Adopted by:** The GraphQL Foundation's published best practices recommend versionless, continuously evolved schemas; the Relay connection specification is the de facto pagination contract used by GitHub, Shopify, and most public GraphQL APIs; Apollo's Principled GraphQL and its official schema skill codify the same rules.
**Impact:** A GraphQL schema is a public contract that mobile and third-party clients pin for months or years. Because GraphQL APIs are usually versionless, a careless rename, a new required argument, or a list that grows without limit becomes either a breaking change or a production performance incident that cannot be fixed by bumping a version.
**Why best:** Schemas that mirror database tables leak internals and force awkward client queries; schemas designed from client queries and domain operations stay stable while storage changes underneath. Explicit nullability and typed error results make client behavior predictable instead of relying on parsing the top-level `errors` array.

Sources: GraphQL Spec (2021); graphql.org/learn/best-practices; Relay Cursor Connections Spec; Apollo, Principled GraphQL; apollographql/skills graphql-schema

## Steps

### 1. Start from client queries, not tables

List the screens or integrations that will consume the API and write the queries they need first. Name types after domain concepts (`Order`, `Shipment`), not storage (`order_rows`, `tbl_user`). Expose capabilities, not joins or foreign keys.

### 2. Decide nullability field by field

- Mark a field non-null (`!`) only when the server can always produce it — a non-null field that fails nulls out its nearest nullable parent.
- Use `[Item!]!` for lists: an empty list instead of `null`, and no null items.
- Fields backed by another service or an expensive lookup often stay nullable so one failure does not blank the whole response.

### 3. Use the right type tools

- `ID` for identifiers; custom scalars for domain values (`DateTime`, `URL`, `EmailAddress`).
- Enums for closed value sets instead of free strings.
- Interfaces for shared fields (`Node { id: ID! }` for refetchable objects); unions for mutually exclusive results (`SearchResult = User | Post`).
- Globally unique, opaque IDs so clients can refetch any `Node`.

### 4. Paginate anything that can grow

Every list that can grow without limit (`Query.users`, `Post.comments`) returns a connection (`edges { cursor node }`, `pageInfo { hasNextPage endCursor }`) with `first`/`after` arguments and a default and maximum page size. Bounded, small lists (a user's three addresses) can stay plain lists.

### 5. Model mutations as business operations

- One input argument: `placeOrder(input: PlaceOrderInput!)`.
- Name by intent (`cancelSubscription`, `publishPost`), not CRUD on tables.
- Return a payload that includes the affected objects so clients can update caches.

### 6. Type the expected errors

Use the top-level `errors` array for unexpected failures, authentication, and authorization. Model expected business outcomes (validation failure, out of stock, payment declined) as a result union:

```graphql
union PlaceOrderResult = PlaceOrderSuccess | ValidationError | InsufficientInventory
```

Clients then handle each case with `__typename` and inline fragments, and new error types can be added without breaking them.

### 7. Describe every type and field

Add `"""descriptions"""` to all types, fields, arguments, and enum values. They are the documentation clients see in introspection and IDE tooling.

### 8. Evolve additively

- New arguments and input fields must be nullable or have a default; existing clients do not send them.
- Rename by adding the new field and marking the old one `@deprecated(reason: "Use fullName")`; remove only after usage telemetry shows no callers.
- Run schema diff checks in CI against the published schema to catch breaking changes before deploy.

## Rules

- ALWAYS describe types and fields; ALWAYS use `[Type!]!` for lists.
- ALWAYS paginate unbounded lists with a default and maximum page size.
- NEVER expose database internals (table names, join keys, raw column types).
- NEVER add a required argument or input field without a default.
- NEVER remove or rename a field without a deprecation period.
- PREFER a single input object over many scalar arguments, and enums over strings.

## Examples

**Table-shaped to use-case-shaped:** A schema exposed `user_orders(user_id: Int)` returning `[OrderRow]`. Redesigned as `User.orders(first: Int = 20, after: String): OrderConnection!` with `Order.status: OrderStatus!` (enum) and `Order.total: Money!` (custom type). Clients stopped joining three queries client-side.

**Typed errors:** `createAccount` previously returned `Account` and put "email already taken" in `errors[0].message`, which clients parsed with string matching. Changed to `CreateAccountResult = CreateAccountSuccess | EmailTaken | ValidationError`; each error type carries structured fields (`field`, `suggestion`).

**Safe rename:** `User.name` split into `displayName` and `legalName`. Both new fields were added, `name` deprecated with a reason, and removed two releases later once field-usage metrics hit zero.

## Common Mistakes

- **Everything non-null** — one resolver error wipes out the whole parent object or the entire response.
- **Plain lists for growing collections** — fine with ten rows, an outage with ten million.
- **Errors only as strings** in the `errors` array for expected outcomes, forcing clients to parse messages.
- **CRUD mutations** (`updateOrder(status:)`) that let clients put objects into invalid states instead of named operations.
- **Adding a required argument** to an existing field and breaking every deployed client.
- **Versioning the endpoint** (`/graphql/v2`) instead of evolving with deprecation.

## When NOT to Use

- Writing client-side queries and fragments against an existing schema — use `write-graphql-client-operations`.
- Hardening a GraphQL endpoint against abusive queries (depth, cost, introspection) — use `apply-graphql-security`.
- A simple resource-oriented API with few clients where REST fits better — use `design-restful-api`.
