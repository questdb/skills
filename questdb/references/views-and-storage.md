# Views, Retention, Deduplication and Storage

Docs: `https://questdb.com/docs/concepts/materialized-views.md`,
`.../concepts/live-views.md`, `.../concepts/views.md`,
`.../concepts/expire-rows.md`, `.../concepts/deduplication.md`,
`.../concepts/ttl.md`, `.../concepts/storage-policy.md`,
`.../concepts/parquet.md`, `.../concepts/cold-storage.md`.

## Which View?

| Need | Use |
|------|-----|
| Reusable query, always computed on read, parameters | **View** (`CREATE VIEW`) |
| Incremental time-bucketed rollups (candles, hourly stats) | **Materialized view** with `SAMPLE BY` |
| A live copy of some rows or columns of one table | **Passthrough materialized view** (no `SAMPLE BY`) |
| Keep only the latest row per key, top-N, or recent rows | Materialized view + `EXPIRE ROWS` |
| Rolling window functions kept up to date per row (moving averages, Bollinger, session VWAP) | **Live view** (beta) |

---

## Regular Views

```sql
CREATE [OR REPLACE] VIEW [IF NOT EXISTS] viewName AS ( query ) [WITH AUDIT] [OWNED BY owner];
ALTER VIEW viewName AS ( query );
COMPILE VIEW viewName;     -- recompile after schema changes
DROP VIEW viewName;
```

Parameters are `DECLARE` variables. They are fixed unless marked
`OVERRIDABLE`:

```sql
CREATE VIEW trades_for AS (
  DECLARE OVERRIDABLE @symbols := ('BTC-USDT', 'ETH-USDT'),
          OVERRIDABLE @window  := '$now-1h..$now'
  SELECT timestamp, symbol, price, amount FROM trades
  WHERE symbol IN @symbols AND timestamp IN @window
);

DECLARE @symbols := ('SOL-USDT',) SELECT * FROM trades_for;   -- one-item list needs a trailing comma
```

`WITH AUDIT` (Enterprise) records each read and its `AUDITED` parameter values
in `sys.view_audit`.

---

## Materialized Views

```sql
CREATE MATERIALIZED VIEW [IF NOT EXISTS] viewName
[(col type [, ...])]                   -- 10.4.0+: column list
[WITH BASE baseTable]
[REFRESH (IMMEDIATE | MANUAL | EVERY interval) [DEFERRED]
         [START ts] [TIME ZONE tz]
         [PERIOD (LENGTH len [TIME ZONE tz] [DELAY d])] [PERIOD (SAMPLE BY INTERVAL)]]
AS ( query )
[TIMESTAMP(col)]
[PARTITION BY YEAR|MONTH|WEEK|DAY|HOUR|{5|10|15|20|30} MINUTES [TTL n unit]]
[EXPIRE ROWS policy [CLEANUP EVERY duration]]
[OWNED BY owner];
```

- The `REFRESH` clause goes **before** `AS`. Default is `IMMEDIATE`
  (incremental on every base commit). `EVERY` minimum is `1m`. `DEFERRED`
  skips the initial full refresh. `PERIOD` needs `SAMPLE BY`.
- Wrap the query in parentheses when any clause follows it.
- `WITH BASE` is required when the query JOINs. Only the base table triggers
  refresh.
- Default partitioning follows `SAMPLE BY`: over 1h gives YEAR, over 1m gives
  MONTH, 1m or less gives DAY.
- Aggregating queries may use `WHERE` and `JOIN`. Not supported: `FILL`,
  `FROM-TO`, `ALIGN TO FIRST OBSERVATION`, `GROUPING SETS`/`ROLLUP`/`CUBE`,
  non-deterministic functions such as `now()`.
- **Since 10.2.0:** the part of the query that reads the base table (including
  subqueries on it) cannot use `LIMIT` or a window function anywhere in a
  column (`row_number() OVER (...) + 1`). Existing views keep refreshing, but
  recreating one needs the query reworked.
- Every computed column needs an alias and zero-argument functions need
  parentheses: `column 'avg(px)' requires an explicit alias`, `count is not a
  column; write count() to call the function`. Since 10.4.0, constants and
  repeated column names need an alias too, and `SAMPLE BY` must bucket the
  base table's designated timestamp, not another column via `TIMESTAMP(ts2)`.
- **Column list (10.4.0+):** `CREATE MATERIALIZED VIEW v (ts TIMESTAMP, symbol
  SYMBOL CAPACITY 1024 INDEX, avg_price FLOAT) AS (...)` sets the view's
  columns and types. Each maps to the query column **of the same name** (not
  by position, unlike PostgreSQL); unlisted query columns are ignored, listed
  ones the query lacks stay `NULL`. It must include the designated timestamp.
- If the base table has DEDUP, non-aggregate columns must be a subset of the
  DEDUP keys.
- Retention: `TTL` on the view, independent of the base table. Storage
  policies are not allowed on materialized views, even on Enterprise.

```sql
-- Candle cascade: trades -> 1s -> 1m -> 1h
CREATE MATERIALIZED VIEW IF NOT EXISTS trades_ohlc_1s AS (
  SELECT timestamp, symbol,
         first(price) AS open, max(price) AS high, min(price) AS low,
         last(price) AS close, sum(amount) AS volume
  FROM trades SAMPLE BY 1s
) PARTITION BY DAY TTL 7 DAYS;

CREATE MATERIALIZED VIEW IF NOT EXISTS trades_ohlc_1m AS (
  SELECT timestamp, symbol,
         first(open) AS open, max(high) AS high, min(low) AS low,
         last(close) AS close, sum(volume) AS volume
  FROM trades_ohlc_1s SAMPLE BY 1m
) PARTITION BY DAY TTL 90 DAYS;

-- Joined rollup
CREATE MATERIALIZED VIEW trades_with_meta WITH BASE trades AS
SELECT t.timestamp, t.symbol, m.description, avg(t.price) AS avg_price
FROM trades t JOIN instruments m ON t.symbol = m.symbol
SAMPLE BY 1h;

-- Daily bars that wait for late data
CREATE MATERIALIZED VIEW trades_daily
REFRESH PERIOD (LENGTH 1d TIME ZONE 'Europe/London' DELAY 2h) AS
SELECT timestamp, symbol, avg(price) AS avg_price FROM trades SAMPLE BY 1d;
```

Operations:

```sql
REFRESH MATERIALIZED VIEW v [FULL | INCREMENTAL | RANGE FROM ts TO ts];   -- async
ALTER MATERIALIZED VIEW v SET REFRESH EVERY 15m;
ALTER MATERIALIZED VIEW v SET TTL 30 DAYS;
ALTER MATERIALIZED VIEW v SET REFRESH LIMIT 1 WEEK;
ALTER MATERIALIZED VIEW v RESUME WAL;
DROP MATERIALIZED VIEW v;                     -- never DROP TABLE a view
SELECT view_name, view_status, invalidation_reason FROM materialized_views();
```

Write to the base table, not the view (`cannot modify materialized view`).
Before 10.4.0 (Enterprise 4.2.x), a view becomes invalid after base
`TRUNCATE`/`UPDATE`, dropped columns or partitions, or a base rename.
Invalidation sticks: fix it with `REFRESH ... FULL`.

**Since 10.4.0, and Enterprise 5.0**, views change in place and tolerate base
changes (`materialized_views()` has a `backfill_max_ts` column where this
works):

```sql
-- Same SAMPLE BY interval, time zone, offset and designated timestamp; keeps
-- rows, refresh settings, TTL, indexes and grants. Columns map by name.
-- Add the column first: until the view has it, refresh ignores the query column.
ALTER MATERIALIZED VIEW v ADD COLUMN peak_rms DOUBLE;     -- one column per statement
ALTER MATERIALIZED VIEW v AS (SELECT ts, symbol, avg(rms) AS avg_rms, max(rms) AS peak_rms
                              FROM vibration SAMPLE BY 1h);
ALTER MATERIALIZED VIEW v DROP COLUMN peak_rms;
ALTER MATERIALIZED VIEW v DROP PARTITION LIST '2025-01-01';
REFRESH MATERIALIZED VIEW v RESUME;   -- revalidate, keeps rows (sync); or RESUME SKIP BACKLOG
REFRESH MATERIALIZED VIEW v RANGE FROM '2025-01-01' TO '2025-02-01';  -- recompute old rows
```

- Rows already in the view keep what the old query computed until a
  `RANGE` refresh, which only works where the base still has the rows.
- Base `TRUNCATE`, `UPDATE`, dropped partitions, TTL, `ALTER COLUMN TYPE` and
  unread columns keep the view valid, and the view keeps its rows: remove
  them with `ALTER MATERIALIZED VIEW v DROP PARTITION`. Dropping or renaming a
  column the query reads invalidates it at the next refresh, not at the
  `ALTER`; dropping or renaming the base table invalidates it.
- On an invalid view, `REFRESH ... INCREMENTAL` and `RANGE` now fail instead
  of doing nothing: run `RESUME` (or `FULL`) first. `materialized_views()`
  also reports `last_refresh_error`, `unmapped_view_columns` and
  `ignored_query_columns`.
- **No downgrade** below 10.4.0 (or 5.0) once a view went through
  `ADD COLUMN`, `DROP COLUMN`, a column-changing `ALTER ... AS`, or has a
  column list that differs from its query's columns: older versions map columns by position and write wrong values.
  On Enterprise, upgrade every replica before the primary runs
  `ALTER ... AS` or `DROP PARTITION` on a view.
- **Backfill:** on a view with a `REFRESH LIMIT`, `INSERT` (or QWP, ILP)
  rows older than `backfill_max_ts` from `materialized_views()`, e.g. years
  of bars from a system the view replaces. A row at or past it fails the
  commit. Rows are appended, not upserted.
- `REFRESH LIMIT` counts back from the base table's newest row (or the
  current time, if earlier), not always the clock
  (`cairo.mat.view.refresh.limit.wall.clock.enabled=true` restores the
  old behavior); `FULL` keeps rows older than the limit. Period views refuse a
  limit shorter than their `PERIOD`.
- Enterprise permissions: `ALTER MATERIALIZED VIEW` (granted on upgrade to
  holders of `DROP MATERIALIZED VIEW`), `INSERT INTO MATERIALIZED VIEW` plus
  `INSERT` for backfill.

### Passthrough Views (10.2.0)

A materialized view without `SAMPLE BY` copies base rows one-for-one: a live
subset of one table's columns or rows.

```sql
CREATE MATERIALIZED VIEW trades_btc AS (
  SELECT timestamp, symbol, price, amount FROM trades WHERE symbol = 'BTC-USDT'
);
```

- Allowed: `SELECT *`, column subsets, aliases, row-local expressions, `WHERE`.
- Rejected: `DISTINCT`, `LATEST ON`, `JOIN`, `UNION`, window functions,
  `LIMIT`, `ORDER BY` a non-timestamp column. `REFRESH PERIOD` is rejected.
- Must keep the designated timestamp. Inherits partitioning and symbol indexes.
- Columns are fixed at creation (`SELECT *` is expanded). Columns added to the
  base later never reach the view; recreate it (since 10.4.0 and on
  Enterprise 5.0: `ALTER MATERIALIZED VIEW v ADD COLUMN c type`).

### EXPIRE ROWS (10.2.0)

Keeps only some rows of a materialized view. Queries hide expired rows
immediately; a background job reclaims space when the policy allows it.

```sql
EXPIRE ROWS
  { WHEN predicate
  | KEEP LATEST [ON timestampColumn] PARTITION BY col [, ...]
  | KEEP [N] (HIGHEST | LOWEST) ON col [PARTITION BY col [, ...]] }
  [CLEANUP EVERY duration]          -- default 1h

-- Latest reading per sensor
CREATE MATERIALIZED VIEW sensor_latest AS (
  SELECT timestamp, sensor_id, value FROM readings
) EXPIRE ROWS KEEP LATEST ON timestamp PARTITION BY sensor_id;

-- Rolling 7-day mirror
ALTER MATERIALIZED VIEW trades_mirror
  SET EXPIRE ROWS WHEN timestamp < dateadd('d', -7, now()) CLEANUP EVERY 30m;

-- Top 10 trades by size per symbol
... ) EXPIRE ROWS KEEP 10 HIGHEST ON amount PARTITION BY symbol;

ALTER MATERIALIZED VIEW v DROP EXPIRE;
SELECT view_name, expire_enforcement FROM materialized_views();
```

- Only a plain `WHEN` frees disk (`FILTER_AND_RECLAIM`). `KEEP` modes and
  window conditions only hide rows (`FILTER_ONLY`).
- Not allowed on tables. With `TTL`, TTL comes first in the statement and acts first.
- No `--` comments inside the clause. A NULL constant threshold is rejected.
- No materialized or live view can read a view that has an active policy.

---

## Live Views (beta)

A live view stores the incrementally maintained result of a **window-function
query over one WAL table**: one output row per base row, queryable like a
table, updated as rows arrive.

```sql
CREATE LIVE VIEW [IF NOT EXISTS] viewName
FLUSH EVERY duration              -- required, first; 100ms .. 60m
[IN MEMORY duration]              -- >= FLUSH EVERY
[PARTITION BY YEAR|MONTH|WEEK|DAY|HOUR|{5|10|15|20|30} MINUTES]
START FROM { NOW | BEGINNING | 'timestamp' }
AS { query | ( query ) [OWNED BY owner] };
```

Durations are single tokens: `500ms`, `1s`, `5m`.

```sql
-- Rolling Bollinger inputs, per symbol
CREATE LIVE VIEW trades_bollinger
FLUSH EVERY 1s
START FROM NOW
AS
SELECT timestamp, symbol, price,
       avg(price) OVER w AS sma20,
       sqrt(greatest(avg(price * price) OVER w - avg(price) OVER w * avg(price) OVER w, 0)) AS stddev20
FROM trades
WINDOW w AS (PARTITION BY symbol ORDER BY timestamp ROWS 19 PRECEDING);

SELECT timestamp, symbol, sma20 - 2 * stddev20 AS lower_band, sma20 + 2 * stddev20 AS upper_band
FROM trades_bollinger WHERE symbol = 'BTC-USDT' LIMIT -10;
```

**Anchored windows** reset at a session boundary (session VWAP, intraday
stats). They must be named windows:

```sql
WINDOW s AS (
  PARTITION BY symbol ORDER BY timestamp
  ANCHOR DAILY '09:30' 'America/New_York'      -- or ANCHOR EXPRESSION expr
)
```

Function support:

| Function | Bounded ROWS | Bounded RANGE | Anchored |
|----------|--------------|---------------|----------|
| `avg`, `count`, `sum`, `min`, `max`, `first_value`, `nth_value`, `lag` | yes | yes | yes |
| `ksum` | yes | no | yes |
| `last_value` | yes | yes | yes (not with IGNORE NULLS) |
| `row_number`, `rank`, `dense_rank` | no | no | yes |
| `stddev*`, `var*`, `corr`, `covar*` | no | no | yes |
| EMA / VWEMA `avg(value, kind, param [, volume])` | no | no | yes |

Rules:
- One WAL base table: no JOINs, subqueries, CTEs, views or other live views.
  A materialized view can be the base.
- Project the designated timestamp plainly under its own name. No `SELECT *`.
- No `SAMPLE BY`, `GROUP BY`, `LATEST ON`, `DISTINCT`, `LIMIT`, no `WHERE` on
  the designated timestamp, no non-deterministic functions or bind variables.
  Type NULL outputs (`NULL::DOUBLE`).
- `PARTITION BY` is required in every window. VARCHAR/UUID/DECIMAL/array keys
  are rejected; cast with `venue::symbol`. No `UNBOUNDED PRECEDING` unless
  anchored. `lead`, `percent_rank`, `cume_dist`, `ntile` are rejected.
- Rolling stddev over a bounded frame is rejected: use the
  `sqrt(avg(x*x) - avg(x)^2)` formula above.
- Freshness: reads see refreshed rows before the flush, except `LATEST ON`,
  bases with DEDUP, and replicas (up to one `FLUSH EVERY` behind).
  Out-of-order base rows rewrite rows already emitted.

```sql
DROP LIVE VIEW [IF EXISTS] v;
ALTER LIVE VIEW v SUSPEND WAL;      -- pause (10.3+), not kept across restarts
ALTER LIVE VIEW v RESUME WAL;
SHOW CREATE LIVE VIEW v;
SELECT view_name, base_table_name, view_status, lag_seqtxn, lag_micros,
       checkpoint_recovery_phase FROM live_views();
```

No TTL, no INSERT/UPDATE. An invalid live view is permanent: save its
`SHOW CREATE LIVE VIEW` output and recreate it. Since 10.3 a rebuild that
would delete rows (base rows removed by TTL, dropped partitions or
`TRUNCATE`) stops the view instead: `view_status = 'invalid'` with
`checkpoint_recovery_phase = 'rebuild_blocked'`. Recreate it, or set
`cairo.live.view.rebuild.restatement.guard.enabled=false` and restart.

---

## Deduplication: UPSERT or SKIP

```sql
CREATE TABLE ... DEDUP UPSERT KEYS(timestamp, symbol);   -- latest write wins
CREATE TABLE ... DEDUP SKIP KEYS(timestamp, symbol);     -- first write wins (10.2.0)

ALTER TABLE trades DEDUP ENABLE UPSERT KEYS(timestamp, symbol);
ALTER TABLE trades DEDUP ENABLE SKIP KEYS(timestamp, symbol);   -- switch mode, no disable needed
ALTER TABLE trades DEDUP DISABLE;
```

| | UPSERT | SKIP |
|---|---|---|
| New row matches a stored row | replaces it | is discarded |
| Duplicates within one commit | last kept | first kept |
| PostgreSQL equivalent | `ON CONFLICT DO UPDATE` | `ON CONFLICT DO NOTHING` |

- WAL tables only. Keys must include the designated timestamp; arrays cannot
  be keys.
- Use SKIP for immutable event logs where a replay must not overwrite the
  original; UPSERT for corrections and snapshots.
- Versions before 10.2.0 treat a SKIP table as UPSERT and suspend on a logged
  `DEDUP ENABLE SKIP`: upgrade replicas first.

---

## Retention and Storage Tiers

### TTL (open source and Enterprise tables, and materialized views)

```sql
CREATE TABLE ... TIMESTAMP(ts) PARTITION BY DAY TTL 30 DAYS;
ALTER TABLE trades SET TTL 4 WEEKS;
ALTER TABLE trades SET TTL 0h;            -- remove
SELECT table_name, ttlValue, ttlUnit FROM tables();
```

TTL drops whole partitions and must be a whole multiple of the partition size.
On Enterprise, a table TTL becomes `STORAGE POLICY(DROP LOCAL ...)`; use
storage policies there.

### Storage Policy (Enterprise)

```sql
CREATE TABLE ... TIMESTAMP(ts) PARTITION BY DAY
  STORAGE POLICY(TO PARQUET 3d, DROP LOCAL 1M);

ALTER TABLE trades SET STORAGE POLICY(
  TO PARQUET 7 DAYS, TO REMOTE 14 DAYS, DROP LOCAL 30 DAYS, DROP REMOTE 7 YEARS);
ALTER TABLE trades ENABLE | DISABLE | DROP STORAGE POLICY;
SELECT * FROM storage_policies;
```

- `TO PARQUET`: convert locally, remove native files.
- `TO REMOTE`: upload a copy to cold storage; local stays writable.
- `DROP LOCAL`: remove the local copy; reads move to remote if `TO REMOTE` is
  set, otherwise the data is gone. With `TO REMOTE` on 5.0, the partition
  keeps taking late rows (below); otherwise it is sealed read-only.
- `DROP REMOTE`: delete from the object store after a grace period.
- Order: `TO PARQUET <= DROP LOCAL`, `TO REMOTE <= DROP LOCAL <= DROP REMOTE`.
  `SET` replaces the whole policy. Mutually exclusive with TTL (clear it with
  `SET TTL 0 HOURS`). Not allowed on materialized views.

**Cold storage** (Enterprise): partitions in S3, GCS, Azure Blob or a
filesystem store, as Parquet, still queried with normal SQL. Needs
`cold.storage.enabled=true` on every instance and a WAL table. The store must
honor conditional requests (`If-Match`, `If-None-Match`). See
`https://questdb.com/docs/concepts/cold-storage.md`.

**Late rows in cold storage** (Enterprise 5.0, on by default; setting
`cold.storage.delta.enabled`): at `DROP LOCAL`, a partition with a
`TO REMOTE` copy becomes a **Delta partition** instead of being sealed.
Partitions sealed before the upgrade switch too. During a rolling upgrade,
set `cold.storage.delta.enabled=false` until every instance runs 5.0. The
Parquet base stays in the object store, late rows stay on local disk, and
queries read both. On a DEDUP table a
correction is a plain `INSERT` with the same keys.

- No `UPDATE` (`cannot update table with delta partitions`): correct rows
  through DEDUP. No `ADD COLUMN ... INDEX` while Delta partitions exist.
- Batch the writes: each transaction adds a run that queries merge until
  compaction. WAL apply pauses at 16,384 runs per partition.
- Background compaction folds late rows into a new Parquet base (at 128 MiB
  and 25% of the base). By hand: `ALTER TABLE t COMPACT [BASE | RESIDUAL]
  PARTITION LIST '2025-08-14'` (async, needs `VACUUM TABLE`);
  `SELECT * FROM cold_storage_compactions()` to watch it.
- `count()` is exact, but row counts in `tables()` and `table_partitions()`
  include replaced rows until compaction.
- One way: earlier releases cannot open the table; the only way back is a
  `BACKUP DATABASE` taken on 5.0 before late rows were enabled.
- Without late rows (or on a sealed partition), rows for a read-only partition
  are dropped, and on a DEDUP table the transaction suspends the table.
- `table_cold_partitions()` states are `pending|active|deleting|unknown`
  (`live` and `sealed` are gone). `SWITCH COLD STORAGE ROLE|STATUS` needs the
  `SWITCH ROLE` permission.

### Parquet

```sql
-- Store new partitions as Parquet (partitioned WAL tables only)
CREATE TABLE sensors (ts TIMESTAMP, id SYMBOL, temp DOUBLE)
  TIMESTAMP(ts) PARTITION BY DAY FORMAT PARQUET;
ALTER TABLE sensors SET FORMAT NATIVE;           -- affects partitions written afterwards

-- Manual conversion (open source): older partitions, async
ALTER TABLE trades CONVERT PARTITION TO PARQUET WHERE timestamp < '2025-08-31';
ALTER TABLE trades CONVERT PARTITION TO PARQUET WHERE timestamp < '2025-08-31'
  WITH (bloom_filter_columns = 'symbol,side', bloom_filter_fpp = 0.01);
ALTER TABLE trades CONVERT PARTITION TO NATIVE WHERE timestamp < '2025-08-31';
SHOW PARTITIONS FROM trades;                     -- isParquet, parquetFileSize

-- Per-column encoding
temperature DOUBLE PARQUET(rle_dictionary, zstd(3))

-- Read external Parquet; TIMESTAMP() makes SAMPLE BY / ASOF work
SELECT timestamp, avg(price) FROM read_parquet('trades.parquet') TIMESTAMP(timestamp) SAMPLE BY 1h;
CREATE TABLE trades2 AS (SELECT * FROM read_parquet('trades.parquet'))
  TIMESTAMP(timestamp) PARTITION BY DAY;
```

- The active (latest) partition is never converted.
- A table with any Parquet partition rejects every `UPDATE`, even on native
  partitions (`cannot update table with parquet partitions`); DEDUP upserts
  work.
- Out-of-order writes into Parquet partitions are more expensive.
- Parquet partitions are the recommended way to compress data (instead of ZFS).
- Export: `GET /exp?query=...&fmt=parquet`.

### Merge-Append Partitions (default since 10.3)

When late rows land in a partition already on disk, QuestDB appends the
affected time range as a new piece instead of rewriting the partition, and a
background job compacts the pieces once the partition is idle (30 minutes to
1 hour). It is on for every partitioned WAL table.

- Costs extra disk until compaction; `SHOW PARTITIONS` reports `pieceCount`
  and `deadRows`. Tables that only get in-order rows gain nothing: turn it off
  with `cairo.o3.partition.merge.append.enabled=false` and a restart.
- `ALTER TABLE t SQUASH PARTITIONS` converts to the standard layout. Needed
  before `SET TYPE BYPASS WAL` (with the setting off) and before going back
  to a release older than 10.1.

---

## Indexes

There is no `CREATE INDEX`. SYMBOL columns are **not** indexed by default.
Add an index only for selective filters on a high-cardinality symbol:

```sql
symbol SYMBOL INDEX                                         -- bitmap, in CREATE TABLE
symbol SYMBOL INDEX TYPE POSTING INCLUDE (price, amount)    -- posting + covering
ALTER TABLE trades ALTER COLUMN symbol ADD INDEX TYPE POSTING INCLUDE (price);
ALTER TABLE trades ALTER COLUMN symbol DROP INDEX;
```

Posting indexes are about 13x smaller than bitmap and read faster; covering
columns let a filtered query skip the column files. Opt out per query with
`/*+ no_covering */` or `/*+ no_index */`.
