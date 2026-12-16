---
name: design-api-schema-variants
description: Use when one model class is used for create requests, partial updates, API responses, and stored records alike — clients can set server-owned fields like id or createdAt, PATCH requests overwrite fields with null, internal fields such as passwordHash or docType leak into responses, or wire-format casing fights language naming conventions.
source: Pydantic v2 documentation (Models, Fields and aliases, Serialization — model_dump exclude_unset); FastAPI documentation, "Extra Models" and "Body - Updates" (partial updates with exclude_unset); RFC 7396 JSON Merge Patch; OWASP API Security Top 10 2023 API3 (Broken Object Property Level Authorization); microsoft/skills pydantic-models-py and azure-cosmos-db-py (MIT)
tags: [api-schema, dto, request-response-models, partial-update, pydantic, data-validation]
related: [prevent-mass-assignment, design-restful-api, apply-boundary-validation, validate-external-input, write-openapi-spec, apply-illegal-states-unrepresentable]
---

# Design API Schema Variants

Define a separate schema per direction and operation — shared base, create input, partial-update input, public response, and internal stored record — so each contract states exactly which fields a caller may send and which they will receive.

## Why This Is Best Practice

**Adopted by:** FastAPI's official tutorial ("Extra Models") prescribes `UserIn` / `UserOut` / `UserInDB` variants and partial updates via `exclude_unset`; Pydantic, Django REST Framework serializers, NestJS DTOs, and ASP.NET Core request/response records all teach the same split. OWASP API3:2023 names exposing or accepting object properties the caller should not touch as a top API risk.
**Impact:** A single shared model is the root cause of two common bug classes — mass assignment (clients writing `id`, `role`, `ownerId`) and excessive data exposure (responses leaking hashes, internal flags, storage metadata). Separate variants also make OpenAPI docs accurate, because each endpoint advertises its real shape.
**Why best:** Hand-written field filtering in each handler is easy to forget and drifts. Encoding the contract in types lets the framework reject unknown or forbidden fields at the boundary and makes the allowed surface reviewable in one file.

Sources: Pydantic v2 docs; FastAPI docs "Extra Models", "Body - Updates"; RFC 7396; OWASP API Security Top 10 (2023)

## Steps

### 1. List the fields and who owns each

For the resource, mark every field as client-settable on create, client-mutable on update, server-generated (id, timestamps, version/etag), server-internal (hashes, tenant key, storage type discriminator), or derived. This table drives every variant.

### 2. Write a Base with only the shared, client-visible fields

`ProjectBase` holds fields that appear in both input and output with the same validation (`name`, `description`). Keep server-owned and secret fields out of it.

### 3. Write the Create variant

`ProjectCreate(ProjectBase)` adds create-only inputs (e.g. the parent `workspaceId`) and marks required fields required. Configure it to reject unknown fields (`extra="forbid"` in Pydantic, `whitelist`/`forbidNonWhitelisted` in class-validator) so a client cannot sneak in `id` or `role`.

### 4. Write the Update variant as all-optional — and track "unset" vs "null"

`ProjectUpdate` declares every mutable field optional with no default meaning. When applying it, serialize with `model_dump(exclude_unset=True)` (or the equivalent) so omitted fields are left alone and an explicit `null` clears a field — the semantics of RFC 7396 merge patch. Do not inherit from Create if that would make required fields required again.

### 5. Write the Response variant

`Project(ProjectBase)` adds server-generated read-only fields (`id`, `createdAt`, `updatedAt`). Use it as the declared response type so the framework filters output to this shape even if the handler returns a richer object.

### 6. Write the stored-record variant separately

`ProjectInDB(Project)` adds persistence-only fields (`docType`, `passwordHash`, partition key, `_etag`). Never return it directly; convert through the Response type.

### 7. Handle wire casing with aliases, not renamed attributes

Keep language-idiomatic attribute names (`created_at`) and map to the wire format with aliases (`alias="createdAt"`, `populate_by_name=True`, or an alias generator). Serialize responses `by_alias`.

### 8. Centralize conversions

Put `to_model(doc)` / `to_doc(model)` in one place (service or repository layer) so the mapping between storage and API shapes is tested once.

## Rules

- One schema per direction and operation; never reuse the stored record as request or response.
- Server-owned fields never appear in Create or Update.
- Update inputs are fully optional and applied with "only fields the client actually sent".
- Request schemas reject unknown fields.
- Declare the response type on the endpoint so output is filtered by the framework.
- Validation constraints live on the field once (Base) and are inherited, not copied.

## Examples

**FastAPI + Pydantic v2:**

```python
class ProjectBase(BaseModel):
    model_config = ConfigDict(populate_by_name=True)
    name: str = Field(min_length=1, max_length=200)
    description: str | None = None

class ProjectCreate(ProjectBase):
    model_config = ConfigDict(extra="forbid", populate_by_name=True)
    workspace_id: str = Field(alias="workspaceId")

class ProjectUpdate(BaseModel):
    model_config = ConfigDict(extra="forbid", populate_by_name=True)
    name: str | None = Field(None, min_length=1, max_length=200)
    description: str | None = None

class Project(ProjectBase):
    id: str
    created_at: datetime = Field(alias="createdAt")

class ProjectInDB(Project):
    doc_type: str = "project"

@router.patch("/projects/{id}", response_model=Project)
async def update(id: str, patch: ProjectUpdate) -> Project:
    changes = patch.model_dump(exclude_unset=True)   # {} if nothing sent
    return await service.apply(id, changes)
```

A PATCH body `{"description": null}` clears the description and leaves `name` untouched; `{"id": "x"}` is rejected with 422.

**TypeScript (zod):** `const ProjectCreate = ProjectBase.extend({ workspaceId: z.string() }).strict(); const ProjectUpdate = ProjectBase.partial().strict();`

## Common Mistakes

- Using `Optional[str] = None` on Update and then dumping all fields — every omitted field is written as null.
- Inheriting Update from Create, which re-imposes required fields or create-only fields.
- Returning the ORM/document object without a declared response type, leaking internal fields.
- Copying validation constraints into each variant so they drift.
- Renaming Python attributes to camelCase instead of using aliases.
- Adding a variant per endpoint even when two endpoints genuinely share a contract — split by contract, not by route.

## When NOT to Use

- Internal scripts or single-process code where no untrusted caller crosses a boundary.
- Event or message schemas that are append-only facts with no create/update distinction — version the event schema instead.
- GraphQL, where input types and output types are already separate by spec; apply only the "unset vs null" rule.
