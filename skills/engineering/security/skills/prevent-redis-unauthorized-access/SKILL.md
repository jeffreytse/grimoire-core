---
name: prevent-redis-unauthorized-access
description: Use when deploying Redis (or a compatible server such as Valkey) to any shared or production network, when a scanner reports Redis exposed without authentication, when several services share one Redis password, or when reviewing a Redis instance's ACLs, TLS, bind address, and dangerous-command exposure.
source: Redis documentation — "Redis security", "ACL", "TLS", protected mode and bind configuration; CIS-style hardening guidance for Redis; OWASP, "Principle of Least Privilege"; redis/agent-skills redis-security (MIT)
tags: [redis, database-security, access-control, acl, tls, network-security, least-privilege]
related: [design-redis-key-schema, apply-key-management, apply-authorization-control, configure-redis-client-connections, prevent-sql-injection]
---

# Prevent Redis Unauthorized Access

Layer network restriction, authentication with per-application ACL users, TLS, and command restrictions so that neither an exposed port nor one leaked credential gives an attacker the whole Redis instance.

## Why This Is Best Practice

**Adopted by:** The Redis security documentation states Redis is designed to be accessed by trusted clients in trusted environments and must not be exposed directly to the internet; protected mode (default since Redis 3.2) and ACLs (Redis 6+) exist because internet-exposed, unauthenticated instances were widely compromised. Managed services (ElastiCache, Azure Cache, Redis Cloud) default to private networking, auth, and TLS.
**Impact:** An unauthenticated Redis lets anyone read or wipe all data and, through commands like `CONFIG SET` and module loading, has historically been used to write files to disk and gain code execution on the host. A single shared password means any compromised service can `FLUSHALL`.
**Why best:** Any one control alone leaves a gap — a firewall misconfiguration exposes an auth-less server; a password without ACLs grants full admin; auth without TLS leaks the password on the wire. Defense in depth closes all three.

Sources: redis.io/docs — Security, ACL, TLS; OWASP Least Privilege; redis/agent-skills

## Steps

### 1. Restrict the network first

- Bind only to private interfaces (`bind 10.0.1.5 127.0.0.1`); never `bind 0.0.0.0` with `protected-mode no`.
- Allow port 6379/TLS port only from application subnets via security groups or firewall rules.
- Keep `protected-mode yes`.

### 2. Require authentication for everyone

Disable or lock down the `default` user (`ACL SETUSER default off` once named users exist). Store passwords in a secrets manager, rotate them, and never commit them.

### 3. Give each application its own least-privilege ACL user

Restrict both commands and key patterns:
```
ACL SETUSER cache_reader on >${PW} ~cache:* +@read
ACL SETUSER orders_svc   on >${PW} ~orders:* +@read +@write -@dangerous
ACL SETUSER ops_admin    on >${PW} ~* +@all        # humans only, audited
```
Use categories (`+@read`, `+@write`, `-@dangerous`, `-@admin`) and add individual commands as needed. Persist ACLs in an `aclfile` under version control.

### 4. Encrypt in transit

Enable TLS (`tls-port`, certificates) for any traffic crossing hosts, and require certificate verification in clients. Use TLS for replication and cluster bus traffic where supported.

### 5. Remove dangerous command access

Deny `FLUSHALL`, `FLUSHDB`, `CONFIG`, `DEBUG`, `KEYS`, `MODULE`, `SHUTDOWN` to application users via ACLs (preferred over the legacy `rename-command`). Disable `MODULE LOAD` at runtime where the server version supports it.

### 6. Run with minimal OS privileges

Run Redis as a dedicated unprivileged user, with its data directory writable only by that user, so a compromised instance cannot write elsewhere on the host.

### 7. Audit regularly

Review `ACL LIST` and `ACL LOG` (denied attempts), scan for open Redis ports from outside the network, and alert on authentication failures.

## Rules

- No Redis reachable from the internet.
- No unauthenticated access; `default` user disabled or restricted.
- One ACL user per application, scoped by key pattern and command category.
- TLS for any cross-host connection.
- Application users cannot run `FLUSHALL`, `CONFIG`, `DEBUG`, or `MODULE`.
- Credentials live in a secrets manager and are rotated.

## Examples

**Shared-password cleanup.** Five services used one `requirepass`. Replaced with five ACL users scoped to their key prefixes (`~billing:*`, `~cache:*`...), `-@dangerous` for all, and the `default` user turned off after clients migrated. A later leaked cache credential could only read `cache:*` keys.

**Scanner finding.** External scan found 6379 open on a VM. Fix: security group restricted to the app subnet, `bind` set to the private IP, protected mode verified, ACL users added, TLS enabled; re-scan confirmed closure.

## Common Mistakes

- **Relying on obscurity** (non-default port) instead of network rules.
- **`+@all ~*` for application users** — a credential leak becomes full admin.
- **TLS without certificate verification** in clients — vulnerable to interception.
- **`rename-command` as the only control** — easy to miss in replicas and config drift; ACLs are explicit.
- **Passwords in connection strings committed to git.**

## When NOT to Use

- Purely local development on a loopback-only instance with throwaway data.
- Managed Redis services where network, auth, and TLS are enforced by the provider — still apply ACL scoping and secret management that the service exposes.
- Application-level authorization of end users — use `apply-authorization-control`.
