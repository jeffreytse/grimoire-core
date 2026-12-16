---
name: prevent-event-loop-blocking
description: Use when an async web service (FastAPI, Starlette, aiohttp, Node.js) has latency that spikes for all requests while one slow request runs, throughput collapses under modest load, health checks time out, or async handlers call synchronous database drivers, SDK clients, requests, time.sleep, file I/O, or CPU-heavy code.
source: Python documentation, asyncio "Developing with asyncio" (debug mode, running blocking code via run_in_executor) and asyncio.to_thread; FastAPI documentation, "Concurrency and async / await" and "Lifespan Events"; Starlette run_in_threadpool; Node.js documentation, "Don't Block the Event Loop (or the Worker Pool)"; microsoft/skills fastapi-router-py and azure-cosmos-db-py (MIT)
tags: [async, event-loop, concurrency, python, fastapi, nodejs, latency]
related: [prevent-async-request-waterfalls, configure-sdk-client-lifecycle, run-load-test, audit-performance, diagnose-network-latency]
---

# Prevent Event Loop Blocking

Keep every `async` code path free of blocking calls — use async-native libraries, or explicitly offload blocking and CPU-bound work to a thread or process pool — so one slow operation cannot stall every other request on the same event loop.

## Why This Is Best Practice

**Adopted by:** The Python asyncio docs warn that blocking (CPU-bound) code "should not be called directly" and point to executors; FastAPI's concurrency guide tells you to declare a path operation with plain `def` when it uses blocking libraries so it runs in a threadpool; the Node.js project's guide "Don't Block the Event Loop" makes the same point for JavaScript servers.
**Impact:** An event loop is single-threaded. A 200 ms synchronous DB call inside `async def` freezes every concurrent request, websocket, and health check for 200 ms. The symptom is p99 latency that tracks the slowest request rather than load, and timeouts that appear "random".
**Why best:** Scaling out workers only hides the problem by multiplying loops. Fixing the call site restores the concurrency model the framework is built on, at no infrastructure cost.

Sources: docs.python.org asyncio-dev; fastapi.tiangolo.com/async; nodejs.org/en/learn "Don't Block the Event Loop"

## Steps

### 1. Pick sync or async per call path, deliberately

For each handler decide: does it await async I/O? If yes, `async def` and use only async libraries inside. If it calls blocking libraries, declare it as plain `def` (FastAPI/Starlette run it in a threadpool). Do not mix a library's sync and async clients in one call path.

### 2. Inventory blocking calls inside async code

Search `async def` bodies for: `requests.`, sync DB drivers (`psycopg2`, `pymongo`, sync ORM sessions), sync cloud SDK clients, `time.sleep`, `open()`/large file reads, `subprocess.run`, password hashing, image/PDF processing, large JSON parsing, and regexes on big inputs. In Node, look for `fs.*Sync`, `crypto.*Sync`, `JSON.parse` on huge payloads, and synchronous loops over large arrays.

### 3. Detect at runtime

Run with `PYTHONASYNCIODEBUG=1` or `asyncio.run(..., debug=True)`; asyncio logs callbacks slower than `loop.slow_callback_duration` (default 0.1 s). In Node, measure event-loop delay with `perf_hooks.monitorEventLoopDelay()`. Load-test with concurrent slow and fast requests and confirm fast ones stay fast.

### 4. Replace with async-native libraries where available

`httpx.AsyncClient` / `aiohttp` instead of `requests`; `asyncpg` / async SQLAlchemy; the SDK's `.aio` async client; `asyncio.sleep`; `aiofiles` or offloaded file I/O.

### 5. Offload what has no async version

- Blocking I/O: `await asyncio.to_thread(fn, *args)` or Starlette's `await run_in_threadpool(fn, ...)`.
- CPU-bound work: a `ProcessPoolExecutor` (Python GIL) or worker threads in Node; for heavy jobs, a background queue.
- Size the pools; the default threadpool is finite and saturating it re-creates the stall.

### 6. Manage long-lived clients in lifespan

Create pools and clients once in the app lifespan, inject them via dependencies, and close them on shutdown. Creating a client per request adds connection setup latency to every call (see `configure-sdk-client-lifecycle`).

### 7. Bound every await

Wrap outbound awaits in timeouts (`asyncio.timeout`, client timeouts) so a hung dependency holds one task, not a growing pile.

## Rules

- No blocking call in an `async def` without an explicit offload.
- One mode (sync or async) per call path; never call a sync SDK client from async code "just this once".
- CPU-bound work goes to processes or workers, not the loop.
- Long-lived clients are created in lifespan, not per request.
- Run with asyncio debug mode in development and CI.

## Examples

**Before (stalls all requests):**

```python
@app.get("/report/{id}")
async def report(id: str):
    row = container.read_item(id, partition_key=id)   # sync SDK call
    pdf = render_pdf(row)                             # CPU-heavy
    return Response(pdf, media_type="application/pdf")
```

**After:**

```python
@app.get("/report/{id}")
async def report(id: str, container = Depends(get_async_container)):
    row = await container.read_item(id, partition_key=id)    # async client
    pdf = await asyncio.get_running_loop().run_in_executor(process_pool, render_pdf, row)
    return Response(pdf, media_type="application/pdf")
```

**Simplest fix when the library is sync-only:** change `async def report` to `def report` — FastAPI then runs it in the threadpool.

## Common Mistakes

- Marking every handler `async def` by default, then calling sync libraries inside.
- Wrapping a sync call in `async def` helper and assuming `await` makes it non-blocking.
- Offloading CPU-bound Python to threads and expecting parallelism under the GIL.
- Creating an `httpx.AsyncClient()` or SDK client inside each request.
- Fixing symptoms by adding workers instead of fixing the call site.

## When NOT to Use

- Fully synchronous frameworks (Django sync views, Flask under a threaded/WSGI server) where each request already has its own thread.
- Short CLI scripts or batch jobs where concurrency is not a goal.
- Truly trivial in-memory work (microseconds) — offloading costs more than it saves.
