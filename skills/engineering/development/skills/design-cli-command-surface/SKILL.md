---
name: design-cli-command-surface
description: Use when building a command-line tool that people, scripts, or AI agents will call repeatedly — wrapping an API, internal service, or existing script — and you need to decide commands, output format, exit codes, auth, and write safety so it composes in pipelines instead of becoming a one-off script with unparseable output.
source: Aanand Prasad, Ben Firshman, Carl Tashian & Eva Parish, "Command Line Interface Guidelines" (clig.dev, 2020); IEEE Std 1003.1 (POSIX) — Utility Conventions; GNU Coding Standards — "Standards for Command Line Interfaces"; Eric S. Raymond, "The Art of Unix Programming" (2003) — Rule of Composition and Silence; The Twelve-Factor App — III. Config; openai/skills cli-creator (Apache-2.0)
tags: [cli-design, command-line, developer-tools, json-output, exit-codes, ai-agent-tools, composability]
related: [write-openapi-spec, write-readme, prevent-destructive-agent-commands, design-error-handling, write-agent-instructions]
---

# Design CLI Command Surface

Sketch the command contract before coding: consistent noun-verb commands that discover, resolve, read, and then write; machine-readable output on stdout with diagnostics on stderr; meaningful exit codes; environment-first auth; a `doctor` self-check; and previewable, narrowly scoped write commands.

## Why This Is Best Practice

**Adopted by:** The patterns below are shared by widely used CLIs such as `git`, `gh`, `kubectl`, `aws`, and `stripe` (noun-verb subcommands, `--json`/`-o json` output, environment-based credentials, `--dry-run`), and codified in clig.dev, POSIX utility conventions, and the GNU coding standards.
**Impact:** A stable, parseable contract lets the same tool serve humans, shell scripts, CI, and AI agents. Separating stdout from stderr and using exit codes correctly makes failures detectable in pipelines; narrow write commands with previews prevent accidental destructive actions.
**Why best:** The common alternatives — one "do everything" command, prose output that changes between versions, exit 0 on failure, tokens passed as flags — break automation silently and leak secrets into shell history and process listings.

Sources: clig.dev; POSIX Utility Conventions; GNU Coding Standards; Raymond, *The Art of Unix Programming*; Twelve-Factor App

## Steps

### 1. Name the jobs and the binary

List the literal jobs the tool must do ("list failed builds", "download job logs", "create draft post"). Pick a short, unused binary name (check `command -v <name>`). If a script in the current repo solves it once, write the script instead — a CLI is for durable, repeated use.

### 2. Lay out the command shape

Use one consistent grammar, usually `tool <noun> <verb>` with product vocabulary: `tool projects list`, `tool builds get <id>`, `tool logs download <build-url>`. Plan commands in this order:

1. **Discover** containers (accounts, projects, repos, channels).
2. **Resolve** human input (names, URLs, slugs) into stable IDs.
3. **Read** exact objects and bounded lists (`--limit`, cursor).
4. **Context** around an anchor (surrounding log lines, parent thread).
5. **Write** — one named action per command (`create`, `update`, `retry`, `delete`).
6. **Raw escape hatch** (`tool api get /path`) using the same auth and error handling — a repair tool, not the main interface.

### 3. Define the output contract

- Human-readable output by default; `--json` (or `-o json`) on every command something will parse.
- Data to **stdout** only; progress, warnings, and logs to **stderr**.
- Document success and error JSON shapes; errors under `--json` are JSON too.
- Downloads write under a user-given `--out` path and report the file path.
- Paginated reads start shallow and return the next cursor.

### 4. Use exit codes meaningfully

0 for success (including an empty result); non-zero for invalid usage, auth failure, network/API error, parse failure, or partial upload/download. Use distinct codes for usage errors vs. runtime errors so scripts can branch.

### 5. Handle auth and config the boring way

Precedence: flag (one-off testing only) > standard environment variable (e.g., `GITHUB_TOKEN`) > user config file (`~/.config/<tool>/config.toml`). Prefer env/config for normal use — flags leak into shell history and `ps`. Never print full tokens; redact secrets from all output, including errors.

### 6. Add a `doctor` command

`tool doctor --json` reports version, config path, auth source category (env/config/missing — not the token), endpoint reachability, and the next setup step. It must work, and report clearly, when auth is missing.

### 7. Make writes safe

Each write targets the narrowest stable ID, supports `--dry-run` or a draft/preview mode when the service allows, and requires explicit confirmation (or `--yes`) for destructive actions when interactive. Never hide writes inside broad commands like `fix`, `sync`, or `auto`. Raw non-GET requests count as writes.

### 8. Write help for a reader with only the binary

`tool --help` lists every capability; each subcommand has a one-line description, flags named in product terms, and an example. Treat help text as interface.

### 9. Install and smoke-test from elsewhere

Install onto `PATH`, then from a different directory run `command -v tool`, `tool --help`, `tool doctor --json`, and one read-only call. Unit-test request builders, pagination, and error mapping.

## Rules

- One grammar, product nouns, stable IDs.
- stdout is data; stderr is everything else.
- Non-zero exit on any failure; zero on empty success.
- `--json` wherever output will be parsed, with documented shapes.
- Secrets from env/config, never echoed.
- Writes are narrow, named, and previewable.

## Examples

**CI log tool:** `ci-logs builds list --branch main --failed --limit 10 --json`, `ci-logs builds resolve <url>` → `{ "build_id": "8812" }`, `ci-logs logs download 8812 --failed-jobs --out ./logs --json` → `{ "files": ["./logs/test-3.log"], "bytes": 48213 }`, `ci-logs builds retry 8812 --dry-run`. `ci-logs doctor --json` → `{ "auth": "env", "endpoint_reachable": true }`. Exit 3 on auth failure, 2 on bad usage.

## Common Mistakes

- **A single `run`/`fix` command** — opaque, uncomposable, hides writes.
- **Progress messages on stdout** — corrupt `| jq` pipelines.
- **Exit 0 on API errors** — scripts continue on failure.
- **Tokens as required flags** — leak via history and process lists.
- **Unbounded list commands** — dump thousands of rows by default.
- **Only a generic `request` command** — forces every caller to rediscover the API.

## When NOT to Use

- One-off automation inside a single repo — write a script.
- HTTP API design — use `write-openapi-spec`.
- Interactive full-screen TUIs, where the concerns are layout and input handling.
