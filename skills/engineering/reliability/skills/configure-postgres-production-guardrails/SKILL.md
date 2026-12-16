---
name: configure-postgres-production-guardrails
description: Use when preparing a PostgreSQL cluster for production or reviewing an existing one after an incident — setting statement, idle-transaction, and lock timeouts per role, connection pooling, replication-slot WAL limits, data checksums, backup and point-in-time-recovery drills, and the alerts that catch runaway sessions or disk exhaustion before users notice.
source: PostgreSQL Global Development Group, PostgreSQL 17/18 Documentation (Client Connection Defaults — statement_timeout, idle_in_transaction_session_timeout, transaction_timeout, lock_timeout; Replication — max_slot_wal_keep_size; Backup and Restore — Continuous Archiving and PITR; initdb --data-checksums); PgBouncer documentation; pgBackRest User Guide; postgres-ai/postgresai postgres-operations (Apache-2.0)
tags: [postgresql, database-operations, timeouts, connection-pooling, backup-restore, pitr, reliability]
related: [diagnose-postgres-vacuum-and-bloat, plan-zero-downtime-postgres-migration, design-application-observability, write-sre-runbook, calculate-capacity-plan]
---

# Configure Postgres Production Guardrails

Put hard limits around the failure modes that take PostgreSQL down — runaway or idle transactions, lock queues, connection storms, unbounded WAL retention, silent corruption, and untested backups — so one bad client cannot exhaust the cluster.

## Why This Is Best Practice

**Adopted by:** Managed PostgreSQL providers (Amazon RDS/Aurora, Google Cloud SQL, Azure, Supabase, Neon) enable checksums or equivalent integrity checks, continuous WAL archiving with PITR, and recommend connection poolers; PgBouncer and pgBackRest are the de-facto community tools for pooling and backups.
**Impact:** PostgreSQL uses one OS process per connection, so connection spikes exhaust memory and `max_connections`. A transaction left open blocks vacuum cluster-wide; a disconnected replication slot retains WAL until the disk fills and the primary stops. A backup never restored is an untested hypothesis.
**Why best:** Defaults favor compatibility, not safety: no statement timeout, no idle-transaction timeout, unlimited slot retention. Setting limits per role keeps OLTP strict while letting batch and maintenance jobs opt out explicitly.

Sources: PostgreSQL Documentation §19.11 (Client Connection Defaults), §19.6 (Replication), §25.3 (Continuous Archiving and PITR), §30 (Reliability and the WAL); PgBouncer docs; pgBackRest User Guide; postgres-ai/postgresai

## Steps

### 1. Set timeouts per role

```sql
ALTER ROLE app_rw SET statement_timeout = '5s';
ALTER ROLE app_rw SET idle_in_transaction_session_timeout = '30s';
ALTER ROLE app_rw SET transaction_timeout = '60s';   -- PG 17+
ALTER ROLE batch SET statement_timeout = '0';         -- explicit opt-out
```
Migrations use `lock_timeout` (e.g. `2s`–`5s`) with retries; keep it above `deadlock_timeout`.

### 2. Pool connections

Put PgBouncer (or the platform pooler) in front of OLTP apps; size pools per `(database, user)` from measured concurrency, not from `max_connections`. Transaction pooling gives the most reuse but breaks session state (session `SET`, advisory locks, `LISTEN`); prepared statements need a pooler version that supports them. Route migrations and `CREATE INDEX CONCURRENTLY` through a direct or session-pooled connection.

### 3. Bound WAL retention

Set `max_slot_wal_keep_size` so a dead subscriber invalidates its slot instead of filling disk (and `idle_replication_slot_timeout` on PG 18+). Alert on inactive slots and on `pg_wal` size.

### 4. Turn on data checksums

Initialize new clusters with `--data-checksums` (the default from PG 18). Converting an existing cluster with `pg_checksums` requires downtime — do it cleanly offline, rebuild standbys, and take a fresh base backup.

### 5. Back up continuously and drill restores

Use base backups plus WAL archiving (pgBackRest, WAL-G, or the provider's PITR). Schedule restore drills to an isolated host: restore to a specific timestamp, start it, run sanity queries, and record time-to-restore against the RTO. Verify archives continuously (`archive` failures in `pg_stat_archiver`).

### 6. Keep autovacuum on and observable

Never disable autovacuum globally; tune per table. Monitor oldest-transaction age and `datfrozenxid` age (see `diagnose-postgres-vacuum-and-bloat`).

### 7. Alert on leading indicators

Minimum set: connections vs limit, oldest transaction / `idle in transaction` age, lock waits, replication lag and inactive slots, disk and `pg_wal` usage, archive failures, XID age, checkpoint frequency warnings.

### 8. Audit effective settings

Check `pg_settings` / `pg_file_settings` for overrides and pending-restart settings after each change, and keep configuration in version control.

## Rules

- Every application role has a statement timeout and an idle-in-transaction timeout.
- Long-running work uses a separate role that opts out explicitly.
- OLTP traffic goes through a pooler; DDL doesn't go through transaction pooling.
- Replication slots have a WAL retention cap and an inactivity alert.
- Checksums on; backups verified by scheduled restore drills.
- Autovacuum stays enabled.

## Examples

**Disk-full outage prevented.** A logical-replication consumer was decommissioned without dropping its slot; `pg_wal` grew steadily. With `max_slot_wal_keep_size = 100GB` the slot was invalidated at the cap and the inactive-slot alert paged on-call before disk exhaustion.

**Connection storm.** An autoscaling deploy doubled app pods; each opened 20 direct connections and hit `max_connections`. Moving to PgBouncer transaction pooling with 40 server connections per database absorbed the spike.

## Common Mistakes

- **Global `statement_timeout`** that kills nightly maintenance and backups — scope per role.
- **Huge `max_connections`** instead of pooling — memory per backend adds up.
- **Running `CREATE INDEX CONCURRENTLY` through a transaction pooler** — it fails or gets stuck.
- **Backups never restored** — discovered broken during the incident.
- **Alerting on CPU only** — misses idle-transaction and slot problems that cause outages hours later.

## When NOT to Use

- Fully managed serverless Postgres where the provider controls these settings — verify what the provider exposes instead.
- Diagnosing an active bloat or wraparound incident — use `diagnose-postgres-vacuum-and-bloat`.
- Ephemeral test databases.
