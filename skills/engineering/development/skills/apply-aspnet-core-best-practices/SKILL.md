---
name: apply-aspnet-core-best-practices
description: Use when building, reviewing, or refactoring an ASP.NET Core application (Minimal APIs, controllers, Razor Pages, MVC, Blazor, SignalR, gRPC) and the code shows outdated Startup/WebHost patterns, misordered middleware, business logic in handlers, `new HttpClient()` per request, scoped services captured by singletons, ad hoc error JSON, or secrets in appsettings.
source: Microsoft Learn — ASP.NET Core fundamentals (WebApplication, middleware, dependency injection, configuration, options pattern, logging), "Make HTTP requests using IHttpClientFactory", "Handle errors in ASP.NET Core APIs" (ProblemDetails), "Integration tests in ASP.NET Core", and "Safe storage of app secrets in development"; RFC 9457 Problem Details for HTTP APIs; openai/skills aspnet-core (Apache-2.0)
tags: [aspnet-core, dotnet, csharp, web-api, middleware, dependency-injection, backend]
related: [apply-controller-pattern, apply-secure-defaults, prevent-csrf, design-error-handling, design-application-observability, write-openapi-spec]
---

# Apply ASP.NET Core Best Practices

Use the current hosting model, keep the middleware pipeline in Microsoft's documented order, choose DI lifetimes deliberately, keep handlers thin, use the framework's built-in options, HTTP, error, security, and testing features before third-party ones, and respect the app model the codebase already uses.

## Why This Is Best Practice

**Adopted by:** These are Microsoft's documented defaults in the official ASP.NET Core docs and project templates (`dotnet new webapi`, `webapp`, `blazor`), followed by the .NET team's reference apps such as eShop.
**Impact:** Middleware order determines whether authentication, CORS, and exception handling actually apply; wrong DI lifetimes cause cross-request data leaks and threading bugs; per-request `HttpClient` instances can exhaust sockets; ProblemDetails gives clients one predictable error shape. Built-in features are maintained, documented, and upgraded with the framework.
**Why best:** Outdated patterns (Startup/WebHost in new code), hand-rolled infrastructure, and fat controllers make upgrades expensive and bugs subtle. The framework's defaults encode years of production lessons and stay consistent across teams.

Sources: Microsoft Learn ASP.NET Core documentation; RFC 9457; dotnet/eShop reference application

## Steps

### 1. Confirm the target and the app model

Read the `.csproj` target framework and SDK (`global.json`). Identify the app model in use — Minimal APIs, controllers, Razor Pages, MVC, Blazor — and keep it. Don't rewrite controllers to Minimal APIs (or vice versa) without a concrete reason. For "latest" features, verify against current Microsoft Learn docs rather than memory.

### 2. Use the modern hosting shape

`WebApplication.CreateBuilder(args)` → register services → `Build()` → configure middleware → map endpoints → `Run()`. Keep `Program.cs` readable; extract feature registration into extension methods (`builder.Services.AddBilling()`). Use `Startup`/`WebHost` only in existing code or migrations.

### 3. Order middleware deliberately

Typical order: forwarded headers (behind a proxy) → exception handler / HSTS (non-dev) → HTTPS redirection → static files → routing (if explicit) → CORS → authentication → authorization → endpoint-specific middleware (rate limiting, session, output caching) → endpoint mapping. Authentication always before authorization; proxy headers before anything scheme- or IP-sensitive.

### 4. Register services with intentional lifetimes

Constructor injection by default. Singleton for stateless/shared infrastructure, scoped for request-bound work (including `DbContext`), transient for lightweight stateless services. Never resolve a scoped service from a singleton; use `IServiceScopeFactory` or `IDbContextFactory` in background services and long-lived Blazor components.

### 5. Keep handlers thin; separate contracts

Route handlers, controllers, and page models validate input, call a service, and shape the response. Business logic lives in services. Keep request/response DTOs separate from EF entities. Organize by feature (vertical slices) when the app grows.

### 6. Use built-in building blocks

- **Configuration:** bind sections to options classes with `ValidateOnStart()`; no raw config keys scattered through code.
- **Outbound HTTP:** `IHttpClientFactory` with named or typed clients; resilience via handlers.
- **Errors:** centralized exception handling and ProblemDetails (RFC 9457) for API errors; developer exception page in development only.
- **APIs:** `TypedResults` and route groups for Minimal APIs; `[ApiController]` with attribute routing for controllers; built-in OpenAPI.
- **Ops:** health checks, rate limiting, output caching, response compression, `ILogger<T>` with structured message templates.

### 7. Apply security at the boundary

Authorization on endpoints, route groups, controllers, or pages (`RequireAuthorization`, `[Authorize]`, policies) — not only inside services; `AllowAnonymous` sparingly. Antiforgery for cookie-authenticated forms; never `AllowAnyOrigin` with credentials; CORS is not authorization. Secrets via Secret Manager in development and a vault in production — never in `appsettings.json`. Persist data-protection keys when running multiple instances.

### 8. Test in layers

Unit tests for services; integration tests with `WebApplicationFactory<Program>` to exercise the real pipeline, DI, auth, and serialization; swap external dependencies with test doubles; prefer SQLite in-memory over the EF Core in-memory provider for realistic data tests; browser tests (e.g., Playwright) for end-to-end UI flows.

## Rules

- Respect the existing app model and target framework.
- Middleware in documented order; authN before authZ.
- No scoped services captured by singletons.
- Thin handlers, separate DTOs from entities.
- `IHttpClientFactory`, options validation, ProblemDetails, structured logging.
- Authorization at the endpoint boundary; secrets never in source.

## Examples

**Minimal API fix:** A handler did `new HttpClient()` per call, read `builder.Configuration["Stripe:Key"]` inline, returned `{ "error": "..." }` on failure, and called `UseAuthorization()` before `UseAuthentication()`. Fix: typed `StripeClient` via `AddHttpClient<StripeClient>()`, `StripeOptions` bound with `ValidateOnStart()` and key from user-secrets/vault, `Results.Problem(...)` for failures, middleware reordered, and `MapGroup("/billing").RequireAuthorization()`. Integration test with `WebApplicationFactory` asserts 401 without a token and a ProblemDetails body on provider failure.

## Common Mistakes

- **Middleware in arbitrary order** — auth or CORS silently not applied.
- **Captive dependencies** — scoped `DbContext` inside a singleton.
- **Fat controllers** — logic untestable without HTTP.
- **Returning EF entities from APIs** — leaks fields and couples schema to contract.
- **Secrets in appsettings committed to git.**
- **EF in-memory provider for integration tests** — hides relational behavior.

## When NOT to Use

- Generic controller layering questions in other frameworks — use `apply-controller-pattern`.
- Framework-agnostic API contract design — use `write-openapi-spec`.
- Non-ASP.NET .NET apps (desktop, console) — the hosting and pipeline guidance does not apply.
