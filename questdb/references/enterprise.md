# QuestDB Enterprise

Skip this for QuestDB Open Source. Enterprise adds authentication and RBAC,
an ACL audit log, replication with in-place failover, multi-host client
failover, storage policies and cold storage (with late rows since 5.0),
resource groups, audited views, OIDC, and exchange calendars in TICK.

Docs: `https://questdb.com/docs/security/rbac.md`,
`.../security/oidc.md`, `.../high-availability/overview.md`,
`.../high-availability/failover.md`, `.../concepts/storage-policy.md`,
`.../concepts/resource-groups.md`, `.../query/sql/acl/grant.md`.

## Principals and Grants

```sql
CREATE USER analyst WITH PASSWORD secret;    -- humans, Web Console, BI tools
CREATE SERVICE ACCOUNT ingestor;             -- applications and pipelines
CREATE GROUP traders;
ADD USER analyst TO traders;

-- Endpoint permissions (required to connect)
GRANT HTTP, PGWIRE TO analyst;   -- HTTP covers REST, Web Console, QWP clients and ILP/HTTP
GRANT HTTP TO ingestor;          -- QWP ingestion and queries
GRANT ILP TO legacy_feed;        -- only for ILP over TCP (9009)

-- Database permissions
GRANT CREATE TABLE TO ingestor;              -- creator gets all permissions on its tables
GRANT INSERT ON trades TO other_writer;
GRANT SELECT ON trades TO analyst;
GRANT SELECT ON trades(* EXCLUDE (counterparty)) TO analyst;   -- column-level
GRANT CREATE MATERIALIZED VIEW TO analyst;
```

- Principals only see objects they hold some permission on (4.1+).
  `active_permissions()` and `active_grants()` list effective permissions.
- Every access control change is logged in `sys.acl_audit_log` (4.2.1+):
  `change_id` (timestamp), `session_principal`, `effective_principal`,
  `is_external`, `statement_kind`, `statement_text` (secrets masked). Readers
  need `LIST USERS`, `USER DETAILS` and `SELECT` on it.
- Audit tables (`sys.acl_audit_log`, `sys.view_audit`) are system-managed:
  nobody writes their rows, and only the built-in admin can truncate them or
  change their retention.
- `SHOW CREATE DATABASE` dumps schema plus users, groups and grants (needs
  `LIST USERS` and `USER DETAILS`); `INCLUDE (SCHEMA)` or `INCLUDE (ACL)`
  picks one. Credentials, memory limits and resource groups are not dumped,
  and no `SHOW CREATE` emits `OWNED BY`.
- Use a service account per application; never hand out the built-in admin.
- Per-principal memory limits: `ALTER USER u SET MEMORY LIMIT 512M`. Workload
  isolation: `CREATE RESOURCE GROUP`, `ALTER USER u SET RESOURCE GROUP g`.

## Tokens

```sql
-- Bearer token for QWP clients and the REST API
ALTER SERVICE ACCOUNT ingestor CREATE TOKEN TYPE REST WITH TTL '3650d';
-- add REFRESH to extend expiry on each login (primary node only)

-- JWK key, only for legacy ILP over TCP
ALTER SERVICE ACCOUNT legacy_feed CREATE TOKEN TYPE JWK;
-- returns public_key_x, public_key_y and private_key (not stored: capture it)
```

TTL units: `s`, `m`, `h`, `d` (1 minute to 10 years). OIDC (Entra ID, Okta,
...) can issue tokens instead; the Java client renews them with
`token_provider=azure`. An OIDC user that lets QWP create tables or columns
must name one of its groups as owner, `owned_by=<group>;` in the connect
string (4.2.2+, Java client 1.3.13+); without it the first auto-create fails
with `SECURITY_ERROR`. Local users and service accounts may also use
`owned_by` to give ownership to themselves or one of their groups.

## Connecting

```python
import os, questdb

# QWP: token auth, TLS, failover across nodes, disk-backed store-and-forward
conf = ("wss::addr=db-a.example.com:9000,db-b.example.com:9000;"
        f"token={os.environ['QDB_TOKEN']};"
        "sf_dir=/var/spool/questdb;sender_id=ingest-01;")
with questdb.connect(conf) as db:
    ...
```

- Read tokens from the environment or a secret store, never from source.
- `tls_verify=unsafe_off` only for self-signed certificates in development,
  and only after asking the user. Prefer `tls_roots=/path/ca.pem` or
  `tls_ca=os_roots`.
- REST: `curl -H "Authorization: Bearer $QDB_TOKEN" -G --data-urlencode "query=..." https://host:9000/api/v1/sql/execute`.
- PGWire: `user=... password=... host=... port=8812 dbname=qdb`.
- Legacy ILP: `https::addr=host:9000;token=<REST token>;` or
  `tcps::addr=host:9009;username=<name>;token=<private_key>;token_x=<x>;token_y=<y>;protocol_version=2;`.
  ILP over TCP does not report errors back to the client.
- Open-source `http.user` / `http.password` settings make Enterprise fail to
  start; remove them.

## High Availability

- Replication: a primary uploads WAL to an object store; replicas replay it.
  `SELECT node_role()` reports the role.
- In-place failover (4.0+): `SWITCH ROLE TO PRIMARY` / `TO REPLICA` with the
  `SWITCH ROLE` permission, or `POST /lifecycle/switch` on port 9003.
- Clients fail over when given several `addr` hosts. Tables behind failover
  **must** have DEDUP keys, because replay after a switch can resend rows.
- `request_durable_ack` makes acks wait for durability: `replicated` (in the
  object store; `on` is the old name, the only one 4.1 accepts), `local` (on
  the primary's disk; needs `cairo.commit.mode=adaptive`, also in open source
  10.2+), or `local,replicated`. Tiers other than `on` need Java after 1.3.11
  or C/C++/Rust after 7.2.1.
- **Adaptive durability** (`cairo.commit.mode=adaptive`, 4.2.1+, on every
  node that can become primary): protects acknowledged WAL commits from an OS
  crash or power loss for much less than `sync`. Not for non-WAL tables.
- S3-compatible object stores must support or ignore `If-Match` /
  `If-None-Match` on `PutObject` (4.2.1+); otherwise the primary will not
  start and backups fail. AWS, Azure and GCS are fine.
- Point-in-time recovery and backups: `.../operations/backup.md`,
  `.../operations/point-in-time-recovery.md`.

## Storage Tiers

Use `STORAGE POLICY` on Enterprise tables (TTL becomes a policy and
`ALTER TABLE SET TTL` is rejected). Materialized views still use TTL.
Details in `views-and-storage.md`.

```sql
ALTER TABLE trades SET STORAGE POLICY(
  TO PARQUET 7 DAYS, TO REMOTE 14 DAYS, DROP LOCAL 30 DAYS, DROP REMOTE 7 YEARS);
```

`TO REMOTE` / `DROP REMOTE` need cold storage (`cold.storage.enabled=true`)
on every instance and a WAL table. Since 5.0, partitions past `DROP LOCAL`
keep taking late rows and corrections (Delta partitions; no `UPDATE`, correct
through DEDUP). Details and compaction in `views-and-storage.md`.

## Other Enterprise Features

- **Exchange calendars in TICK:** `WHERE ts IN '[2025-01]#XNYS'`. 5.0 adds
  24 more (CME Globex product groups, CBOE options, EUREX bonds, SIFMA, IEX).
- **Audited views:** `CREATE VIEW v AS (...) WITH AUDIT`; reads land in `sys.view_audit`.
- **Editable materialized views** (5.0, and open source 10.4.0):
  `ALTER MATERIALIZED VIEW v AS (...)`, `ADD COLUMN`, backfill below
  `backfill_max_ts`. Enterprise adds the `ALTER MATERIALIZED VIEW` and
  `INSERT INTO MATERIALIZED VIEW` permissions; the upgrade grants the first to
  holders of `DROP MATERIALIZED VIEW`, nothing grants the second. Upgrade
  replicas before the primary alters a view. See `views-and-storage.md`.
- **Arrays in Parquet** (5.0): new Parquet partitions and cold storage store
  arrays as standard Parquet `LIST` columns (readable by DuckDB, Spark,
  Iceberg), slower inside QuestDB.
  `cairo.partition.encoder.parquet.raw.array.encoding.enabled=true` keeps the
  native encoding.
- **Post-quantum TLS** (5.0): `X25519MLKEM768` on incoming TLS 1.3 and to
  object stores, used only when the client offers it. If a proxy rejects the
  larger handshake to a store, add `tls_post_quantum=false;` to that store's
  connection string.
- **Views over other tables** (5.0): a view filtering with a subquery no longer
  needs readers to hold grants on the subquery's table, once re-saved with
  `ALTER VIEW ... AS`.
- **Kubernetes Operator:** `.../enterprise-kubernetes-operator/` docs.
- **Databento connector:** streams market data straight into QuestDB
  (`.../connect/connectors/databento.md`).
