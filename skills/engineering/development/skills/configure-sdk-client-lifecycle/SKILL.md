---
name: configure-sdk-client-lifecycle
description: Use when code constructs HTTP, database, or cloud SDK clients inside request handlers or loops, sees socket or port exhaustion, too many open files, rising connection latency, repeated token fetches, unclosed-session warnings at shutdown, or mixes sync and async clients — and you need to decide where a client is created, shared, and closed.
source: Azure SDK Design Guidelines (general — service clients are immutable and thread-safe and should be reused); Microsoft Learn, "Use IHttpClientFactory" and HttpClient guidelines (socket exhaustion, PooledConnectionLifetime); AWS SDK documentation (reuse clients, create once and share); HTTPX documentation, "Clients" (use a Client instance for connection pooling, close it); FastAPI documentation, "Lifespan Events"; microsoft/skills azure-cosmos-db-py and azure-identity-py (MIT)
tags: [sdk-clients, connection-pooling, resource-lifecycle, dependency-injection, context-managers, credentials]
related: [prevent-event-loop-blocking, configure-redis-client-connections, apply-singleton-pattern, design-cloud-workload-identity, apply-api-client-security]
---

# Configure SDK Client Lifecycle

Create each network client once per process (or per configured target), share it through dependency injection, and close it deterministically at shutdown, so connections, TLS sessions, and credential token caches are reused instead of rebuilt on every call.

## Why This Is Best Practice

**Adopted by:** The Azure SDK design guidelines make service clients thread-safe specifically so applications reuse one instance; AWS SDK docs advise creating clients once and sharing them; Microsoft's .NET guidance introduced `IHttpClientFactory` because `new HttpClient()` per request exhausts sockets; HTTPX and aiohttp docs tell you to hold a client/session instead of using one-shot top-level calls in production.
**Impact:** A per-request client pays DNS, TCP, TLS, and often an auth token request every time, and leaves sockets in TIME_WAIT — producing latency regressions and, under load, port exhaustion. Never closing a client leaks file descriptors and drops buffered telemetry at shutdown.
**Why best:** A shared, long-lived client gets connection pooling, keep-alive, and token caching for free. Explicit lifecycle management (context manager or app lifespan) is the only way to guarantee clean shutdown.

Sources: azure.github.io/azure-sdk/general_implementation; learn.microsoft.com "IHttpClientFactory" and "HttpClient guidelines for .NET"; python-httpx.org/advanced/clients; FastAPI "Lifespan Events"

## Steps

### 1. Inventory client construction sites

Grep for constructors of HTTP clients, DB drivers, cloud SDK clients, and credential objects. Flag any created inside a request handler, loop body, or frequently called function.

### 2. Decide the scope of each client

- **Process-wide:** thread-safe clients for a fixed endpoint (most cloud SDK clients, HTTP clients, connection pools).
- **Per-target cache:** one client per tenant/region/account when endpoints vary — keyed cache with a bound.
- **Per-request:** only lightweight, non-thread-safe objects (e.g. a DB session/unit of work borrowed from a shared pool).

### 3. Create in the app lifecycle, not at import time

Build clients in the framework's startup hook (FastAPI/Starlette `lifespan`, ASP.NET DI container, Spring `@Bean`, Node module init with explicit shutdown). Avoid import-time globals that read config before it exists and cannot be replaced in tests.

### 4. Share one credential object

Create one credential (e.g. a managed-identity or default credential chain) and pass it to every client so its token cache is reused. In production, pin the chain to the expected credential type rather than letting it probe developer credentials.

### 5. Inject, don't import

Expose clients through dependency injection (`Depends(get_container)`, constructor injection). Tests then substitute fakes without monkeypatching module globals.

### 6. Close deterministically

Use `with` / `async with` (Python), `using` / `await using` (.NET, TS), or try-with-resources (Java) for short-lived scopes; for app-wide clients, close them in the shutdown half of the lifespan. Async credentials need closing too.

### 7. Stay in one mode

Use the sync client in sync code and the async client in async code; do not share one across modes or event loops.

### 8. Tune the pool once

Set pool size, keep-alive, connection lifetime (so DNS changes are picked up), and timeouts on the shared client. Defaults are rarely right for high-concurrency services.

## Rules

- No client construction inside request handlers or loops.
- One credential instance feeds all clients.
- Every client has an owner responsible for closing it.
- Clients are injected, never reached via hidden globals in business code.
- Sync and async clients are never mixed in one call path.

## Examples

**FastAPI with async SDK and shared credential:**

```python
@asynccontextmanager
async def lifespan(app: FastAPI):
    async with DefaultAzureCredential() as cred, \
               CosmosClient(settings.endpoint, credential=cred) as client, \
               httpx.AsyncClient(timeout=10) as http:
        app.state.container = client.get_database_client(DB).get_container_client(C)
        app.state.http = http
        yield                      # clients close automatically on shutdown

def get_container(request: Request):
    return request.app.state.container
```

**.NET:** register `services.AddHttpClient<GitHubClient>()` instead of `new HttpClient()` in the method; register SDK clients as singletons via `AddAzureClients`.

**Local vs cloud auth:** the same lifespan picks a key credential only for a local emulator endpoint and a managed identity everywhere else — the decision is made once at startup, not per call.

## Common Mistakes

- `async with httpx.AsyncClient() as c:` inside every request — correct closing, wrong scope.
- Disposing a shared `HttpClient` in a `using` block per call.
- Constructing a new credential per client, multiplying token requests.
- Module-level client created at import, impossible to close or fake.
- Forgetting the async credential needs `async with`/`close()` as well as the client.
- Caching per-tenant clients without a bound, leaking connections.

## When NOT to Use

- One-shot CLI commands or scripts that make a single call and exit.
- Serverless handlers — still create clients outside the handler for warm-start reuse, but shutdown hooks may not exist; rely on the platform.
- Clients documented as non-thread-safe; share their underlying pool, not the client.
