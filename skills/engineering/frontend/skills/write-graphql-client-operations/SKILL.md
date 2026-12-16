---
name: write-graphql-client-operations
description: Use when writing GraphQL queries, mutations, or subscriptions in a client app — operations are anonymous, interpolate values into query strings, over-fetch whole objects, duplicate field selections across files, omit id so the normalized cache cannot update, or reference fields the schema does not define.
source: GraphQL Specification (October 2021) — operations, variables, fragments, directives; GraphQL Foundation, "Queries" (graphql.org/learn/queries); Relay documentation, "Thinking in Relay" (fragment colocation); Apollo Client documentation, "Caching" (normalization by __typename and id); apollographql/skills graphql-operations (MIT)
tags: [graphql, frontend, data-fetching, fragments, client-cache, code-generation]
related: [design-graphql-schema, apply-graphql-security, design-caching-strategy]
---

# Write GraphQL Client Operations

Write named, variable-driven GraphQL operations that request only what each component renders, colocate fragments with the components that use them, and include identifiers the client cache needs.

## Why This Is Best Practice

**Adopted by:** Relay is built on colocated fragments and named operations; Apollo Client and urql normalize their caches by `__typename` + `id`; GraphQL Code Generator and persisted-query systems require named, static operations.
**Impact:** Inline values defeat server-side query caching, persisted queries, and safe parameterization; over-fetching wastes bandwidth and resolver work; missing `id` fields cause stale UI after mutations because the cache cannot match the updated object.
**Why best:** Static, named operations with variables are analyzable at build time (type generation, linting, allowlisting). Fragment colocation makes each component declare its own data needs, so removing a component removes its fields instead of leaving dead selections in a shared query.

Sources: GraphQL Spec (2021); graphql.org/learn/queries; Relay docs, "Thinking in Relay"; Apollo Client docs, "Caching in Apollo Client"; apollographql/skills graphql-operations

## Steps

### 1. Read the schema first

Find the schema the client is generated against (`codegen.ts`, `graphql.config.*`, `*.graphql` SDL, or introspection). Use only fields, arguments, and enum values it defines. Never guess field names from examples.

### 2. Name every operation by purpose

`query GetOrderDetails`, `mutation CancelOrder`, `subscription OnOrderStatusChanged`. Names appear in server logs, tracing, and devtools; anonymous operations are untraceable.

### 3. Pass dynamic values as variables

```graphql
query GetOrderDetails($id: ID!, $includeItems: Boolean! = false) {
  order(id: $id) {
    id
    status
    items @include(if: $includeItems) { id quantity }
  }
}
```

Never build the query string with interpolation; it breaks caching and persisted queries and invites injection into string arguments.

### 4. Select only what is rendered

For each field, confirm a component displays or uses it. Drop "just in case" fields and deep nested lists. Use `@include`/`@skip` for conditional fields instead of separate near-duplicate operations.

### 5. Colocate fragments with components

Each component defines a fragment on the type it renders (`fragment OrderSummary_order on Order { id total status }`); parent queries spread the children's fragments. Shared selections live in exactly one fragment, not copied across files.

### 6. Always include id (and let __typename flow)

Select `id` on every object type that has one, including inside mutation payloads, so the normalized cache updates existing entries after a mutation instead of showing stale data.

### 7. Generate types and lint

Run code generation so operation results are typed, and add GraphQL linting (unknown fields, unused fragments, deprecated fields) to CI.

## Rules

- ALWAYS name operations and use variables for every dynamic value.
- ALWAYS select `id` on cacheable types, including in mutation results.
- NEVER interpolate values into the operation string.
- NEVER duplicate the same field selection across files — use a fragment.
- PREFER one operation per screen composed from component fragments over many small parallel queries.
- Leave the server schema unchanged unless a schema change is explicitly requested.

## Examples

**Interpolated anonymous query fixed:** `` gql`{ user(id: "${id}") { id name email bio posts { ... } } }` `` became `query GetUserHeader($id: ID!) { user(id: $id) { ...UserHeader_user } }`, with `UserHeader_user` selecting only `id name avatarUrl`. Payload dropped substantially and the operation became eligible for persisted queries.

**Stale UI after mutation:** `RenameProject` returned `{ success }`, so the sidebar kept the old name. Returning `project { id name }` let the cache update the existing `Project:42` entry automatically.

## Common Mistakes

- **Copying fields from another screen's query** instead of spreading that component's fragment.
- **Omitting `id`** in nested objects or mutation payloads, causing cache misses and stale data.
- **Using deprecated fields** because they appear in old examples — check the schema's `@deprecated` markers.
- **Separate near-identical operations** for each flag combination instead of `@include`/`@skip`.
- **Fetching whole connections** without `first`, relying on server defaults.

## When NOT to Use

- Designing or changing the server schema — use `design-graphql-schema`.
- Protecting the server from expensive or malicious queries — use `apply-graphql-security`.
- One-off exploration in GraphiQL where the operation will not be committed.
