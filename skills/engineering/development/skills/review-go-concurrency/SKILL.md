---
name: review-go-concurrency
description: Use when writing or reviewing Go code that starts goroutines, uses channels, mutexes, atomics, or context — or when a Go service shows growing goroutine counts, data races reported by -race, deadlocks, hangs on shutdown, or panics in background workers that take down the process.
source: The Go Memory Model (go.dev/ref/mem); Effective Go — Concurrency; Go Code Review Comments — Goroutine Lifetimes, Contexts; Sameer Ajmani, "Go Concurrency Patterns — Pipelines and cancellation" (Go blog, 2014); Uber Go Style Guide; golang.org/x/sync/errgroup documentation; eduardo-sl/go-agent-skills go-concurrency-review (MIT)
tags: [go, golang, concurrency, goroutine-leak, data-race, context-cancellation]
related: [diagnose-memory-leak, apply-idiomatic-code, apply-fail-fast]
---

# Review Go Concurrency

Check that every goroutine has an owner and a termination path, every shared value has a single protection mechanism, every channel has one closer, and every blocking call honors context cancellation — then prove it with the race detector.

## Why This Is Best Practice

**Adopted by:** The Go team's Code Review Comments require documenting goroutine lifetimes and passing `context.Context` as the first parameter; the Uber Go Style Guide codifies channel sizing and mutex rules; `go test -race` is standard in Go CI.
**Impact:** Goroutine leaks grow memory until the process is killed; data races produce rare, unreproducible corruption; a panic in any goroutine terminates the whole program, and recovery in HTTP middleware does not cover goroutines a handler starts.
**Why best:** Go makes starting concurrency a one-word statement, so the cost is in lifecycle and ownership. A structured review over four independent passes catches what a linear read misses.

Sources: go.dev/ref/mem; Effective Go; Go Code Review Comments; Go blog (2014); Uber Go Style Guide

## Steps

### 1. Pass 1 — goroutine lifecycle

Find every `go` statement. For each, name what stops it: context cancellation, a closed input channel, or a bounded unit of work awaited by `WaitGroup`/`errgroup`. Fire-and-forget is a finding. Constructors that secretly start goroutines are a finding — the caller should start and own them.

### 2. Pass 2 — shared state

Find package-level variables and struct fields touched from more than one goroutine. Each needs exactly one mechanism: owned by one goroutine (communicate via channels), guarded by a mutex declared directly above the fields it protects, or an `atomic` type. Flag mutable globals; inject dependencies instead.

### 3. Pass 3 — channel topology

Map producers and consumers per channel. The producer owns and closes it, exactly once (`defer close(ch)`); no send can happen after close. Buffers are 0 or 1 unless a comment justifies the size. Every send and receive that can block sits in a `select` with `<-ctx.Done()`.

### 4. Pass 4 — context propagation

`ctx` is the first parameter, never stored in a struct. Each external call gets a derived context with a timeout and an immediate `defer cancel()`. Long-running loops return on `ctx.Done()`.

### 5. Choose the right primitive

| Need | Use |
|---|---|
| Wait, no errors | `sync.WaitGroup` |
| First error matters / cancels the rest | `errgroup.Group` / `errgroup.WithContext` |
| Bounded fan-out | `errgroup` with `SetLimit(n)` |
| Counter or flag | `atomic.Int64`, `atomic.Bool` |
| Compute once | `sync.Once` / `sync.OnceValue` |
| Collapse duplicate concurrent calls | `singleflight.Group` |

### 6. Check mutex hygiene

Zero-value mutex fields, never pointers to mutexes; never copy a struct containing a mutex (`go vet` copylocks); keep critical sections short — no network calls or second locks while holding one.

### 7. Recover at goroutine boundaries that run untrusted work

Workers processing input-dependent or third-party code recover in their own `defer`, log the stack, and convert the panic to an error. Don't recover to hide bugs in your own code.

### 8. Prove it

Run `go test -race ./...` in CI, add a goroutine-leak check (e.g. `go.uber.org/goleak`) to tests of components that start goroutines, and cite `file.go:line` for every finding.

## Rules

- Every goroutine: an owner and a termination path.
- One protection mechanism per shared value.
- Only the producer closes a channel, exactly once.
- Every blocking operation selects on `ctx.Done()`.
- Channel buffer size 0 or 1 unless justified in a comment.
- `-race` runs in CI.

## Examples

**Leak:** A handler starts `go func(){ ch <- result }()` and returns early on timeout; the unbuffered send blocks forever. Fix: `select { case ch <- result: case <-ctx.Done(): }` or a buffer of 1.

**Unbounded fan-out:** Looping `go fetch(url)` over 50,000 URLs exhausted file descriptors. Fix: `g.SetLimit(32)` with `errgroup.WithContext`.

**Copied lock:** `c2 := *c1` copied a struct holding a locked mutex, deadlocking later; `go vet` flagged it.

## Common Mistakes

- Assuming middleware `recover` covers goroutines started by the handler.
- Closing a channel from the consumer side.
- Storing `context.Context` in a struct field.
- Arbitrary buffer sizes (`make(chan T, 100)`) to "fix" a deadlock.
- Holding a mutex across an HTTP or database call.

## When NOT to Use

- Purely sequential Go code with no goroutines or shared state.
- General Go style and naming review.
- Concurrency in other languages — the primitives and memory model differ.
