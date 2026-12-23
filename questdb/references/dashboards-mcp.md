# Dashboards in the QuestDB Web Console (MCP)

The preferred way to build QuestDB dashboards is a **Web Console notebook**,
authored by the agent through the QuestDB MCP server. Notebooks combine SQL,
markdown, charts and dashboard panels, refresh live per cell, take variables
that a click on a chart can set, and need no extra service (no Grafana, no
datasource, no plugin). Use Grafana only when the user asks for it (see
`grafana.md`).

This file describes the console shipped with QuestDB 10.3 and later. If your tool list
has no `set_cell_visual`, the console is older: only the preset chart types
up to `candlestick` exist, and there are no panels, formats, click filters
or chart sync.

Docs: `https://questdb.com/docs/getting-started/web-console/mcp-server.md`,
`.../web-console/notebooks/overview.md` (also `cells`, `charts`, `variables`,
`live-dashboards`, `manage-share`).

---

## Setup and Pairing

Install once (Node.js required). The wizard detects Claude Code, Codex,
Cursor, OpenCode and Gemini CLI and writes their MCP config:

```bash
npx @questdb/mcp-server-questdb@latest setup
```

The console's MCP status pill shows the version to pin
(`@questdb/mcp-server-questdb@<version>`); prefer it over `@latest`. The old
package name `@questdb/mcp-bridge` is obsolete. Manual config (`.mcp.json` in
the project root):

```json
{"mcpServers":{"questdb":{"command":"npx","args":["-y","@questdb/mcp-server-questdb@latest"]}}}
```

The console URL defaults to `http://127.0.0.1:9000` (override with the
`CONSOLE_ORIGIN` env var; `MCP_BRIDGE_PORT` fixes the bridge port). Pairing
opens the console in the default browser if needed. Every session:

1. Call `get_pairing_credentials`.
2. Show its `userMessage` to the user **verbatim** (deep link plus ws_url and
   token). Never skip this.
3. In the same turn call `wait_for_pairing`; it blocks up to 50 s. Retry on
   `timeout` up to about 10 times.

Unpaired tools return `BRIDGE_NOT_PAIRED`. The user picks a permission level
in the console:

| Level | Schema tools | `run_query` returns rows | DDL/DML |
|-------|--------------|--------------------------|---------|
| None | no | no | no |
| Schema access | yes | no | no |
| Read | yes | yes | no |
| Write | yes | yes | yes (only via `run_cell`, after user consent) |

Notebook authoring works at every level. Drawing or running DQL cells never
needs `read`: the user sees the data, the agent does not. If a tool returns
`PERMISSION_DENIED`, tell the user which scope to grant.

---

## Tools You Will Use

Discover data: `get_tables`, `get_table_schema`, `get_table_details`,
`validate_query` (validate every query before putting it in a cell),
`get_questdb_toc` / `get_questdb_documentation`, `run_query` (returns rows,
needs `read`).

Workspace and notebooks: `get_workspace_state` (call first in every notebook
turn; a freshness gate applies), `create_notebook(label)` (always opens in the
background), `activate_notebook` / `activate_tab` (only after the user agrees),
`duplicate_notebook`, `get_notebook_state`, `list_cells`, `get_cell`.

Tabs: `rename_tab`, `archive_tab` (close, reversible), `restore_tab`,
`delete_tab` (permanent, only when the user asks). Older consoles have
`delete_notebook` instead. Use whichever your tool list shows.

Cells: `add_cell`, `update_cell`, `delete_cell`, `move_cell_up/down`,
`duplicate_cell`, `run_cell`, `set_cell_name` (also the chart title),
`set_cell_mode` (`run` = table, `draw` = chart), `set_cell_chart_config`,
`set_cell_visual` (panels), `set_cell_custom_chart` (raw ECharts),
`set_cell_formats`, `set_cell_interactions` (click to filter),
`set_cell_highlight_config`, `set_cell_autorefresh`,
`set_notebook_autorefresh`, `set_notebook_chart_sync`, `set_notebook_mode`,
`set_layout_mode`, `set_cell_layout`, `set_cell_dimensions`,
`set_cell_maximized`, `get_cell_image` (PNG of a drawn cell plus a
`render_report`; needs `read`).

**Build a whole dashboard with one `apply_notebook_state` call.** It is a full
PUT of the notebook: cells, names, modes, chart configs, visuals, formats,
interactions, highlight rules, grid positions, per-cell refresh, variables,
the refresh default, `chart_sync` and `notebook_mode`.

### Rules That Bite

- `apply_notebook_state.cells` is the COMPLETE list. Existing cells you omit
  are deleted. Omitting `chart_config` removes a chart; `name: null` clears a
  name. Use `preserve_value: true` for cells whose SQL you are not changing.
- Never write back a truncated value (`get_cell` caps at 4 KB unless
  `get_full_content: true`; previews are 120 chars).
- `chart_config.queries` must have exactly one entry per `;`-separated
  statement in the cell, or the call is rejected.
- Candlesticks need an explicit `ohlc: {open, high, low, close}` mapping.
- Draw cells auto-execute. Do not call `run_cell` after setting draw mode.
  In a background tab they render when the user opens it: `runs[]` lists only
  run-mode cells, and draw cells report `last_run_status: "none"` until then.
  Validate chart SQL with `run_query` (one statement per call; a cell's
  `;`-separated statements one at a time) before applying.
- DDL/DML is never auto-run or auto-refreshed. Create tables and views with
  `run_query` (write scope) or a cell the user runs, not in a dashboard cell.
- **Nothing polls until a refresh value is set.** Set
  `auto_refresh_default` (or `set_notebook_autorefresh`) on every live
  dashboard.
- After drawing, `get_cell` returns a `render_report` (drawing problems,
  per-statement `ok|empty|error`); read it instead of assuming the chart works.
- Grid layout is 12 columns: `grid: {x, y, w}` with `w` 1-12. Height comes
  from `editor_height` / `result_height` (preset charts need
  `result_height` >= 296; panels, custom charts and tables >= 100). Use
  `view: "result"` to hide editors on a dashboard; never send
  `view: "editor"` to an existing cell, it discards its result.
- Markdown cells: `type: "markdown"`, the value is markdown, `mode` and
  `chart_config` must be null. `editor_height: 86` gives a clean title cell.
- Limits: 200 cells per notebook, 100 tabs, 10,000 rows per statement.

---

## Charts

A draw-mode cell shows one of three things: a **preset chart**
(`set_cell_chart_config`), a **panel** (`set_cell_visual`) or a **custom
ECharts option** (`set_cell_custom_chart`). Setting one replaces the others.

### Preset Charts

A cell can hold several `;`-separated SELECTs. They **combine into one
chart** sharing the first query's x-axis (all temporal: merged by time; all
categorical: merged by category). Each query has its own config. The schema
is strict: send every key, null when unused (`type, y_columns, ohlc,
partition_by_column, axis, enabled, name, heatmap, color_scale,
series_colors, category_colors, role_colors, band, range, box,
percent_stack, pie_shape, scatter`):

```json
{"type": "candlestick", "y_columns": null,
 "ohlc": {"open": "open", "high": "high", "low": "low", "close": "close"},
 "partition_by_column": null, "axis": null, "enabled": null, "name": "OHLC 15m",
 "heatmap": null, "color_scale": null, "series_colors": null, "category_colors": null,
 "role_colors": null, "band": null, "range": null, "box": null,
 "percent_stack": null, "pie_shape": null, "scatter": null}
```

| `type` | Columns | Notes |
|--------|---------|-------|
| `line`, `area`, `stepLine`, `stepArea`, `bar` | `y_columns` (null = all numeric) | `percent_stack` on area/stepArea |
| `stackedBar` | `y_columns` | `percent_stack: true` for 100% |
| `scatter` | `y_columns`; `scatter: {size, color}` numeric columns | bubbles |
| `candlestick` | `ohlc: {open, high, low, close}` (required) | volume: a second `bar` query on `axis: "right"` |
| `band` | `band: {lower, upper}`; `y_columns` draw inside | confidence or Bollinger bands |
| `rangeBar` | `range: {start, end}` | timestamp start/end gives a Gantt, one lane per x value |
| `heatmap` | `heatmap: {y, value}`, x is `x_column`; `color_scale` | |
| `boxplot` | `box: {min, q1, median, q3, max}` computed in SQL | |
| `pie` | value in `y_columns`; `pie_shape`: `pie`, `donut` or `halfDonut` | default donut |

- `events` only keeps saved Events queries working; for new markers use
  `references` (below).
- `pie`, `heatmap`, `boxplot` and a Gantt `rangeBar` draw alone; every other
  type combines with the cell's other queries. To draw one statement of a
  multi-statement cell on its own, set chart-level `single_query` (0-based).
- `partition_by_column`: one series per value of a categorical column
  (e.g. one line per table or symbol) without pivoting in SQL.
- `axis: "right"` puts the query on the shared secondary axis;
  `left_axis` / `right_axis: {name, min, max}` pin titles and ranges.
- Chart level: `horizontal: true` lays bars down (bar, stackedBar or numeric
  rangeBar only); `references: [{type: "line"|"band", value | from/to,
  axis: "x"|"left"|"right", label, color}]` draws guide lines and bands.
- A **numeric** `x_column` (not a timestamp) gives a continuous value axis,
  used for depth charts and histograms.
- Colors everywhere: `blue, red, amber, purple, olive, pink, green, orange,
  teal, lime`.

### Panels (`set_cell_visual`)

`visual: {type, source, columns: {...}, ...}`. `columns` maps roles to
result columns (send every role key, null when unused); `source` picks the
statement (0-based, null = first). `visual: null` removes the panel.

| Group | `type` | Main roles and options |
|-------|--------|------------------------|
| Panels | `stat` | one tile per row: `value`, `label`, `caption`, `change` (a fraction, 0.012 = +1.2%), `sparkline` (an array column). Or per series: `stat_series: {calculation, show_sparkline, show_change}` (calculation `latest`, `mean`, `min` or `max`) with `value`, `label` (splits tiles), `time` |
| | `gauge` | first row: `value`, `label`; `min`/`max` |
| | `bullet` | per row: `label`, `value`, `target` |
| | `stateTimeline`, `uptime` | `time`, `state`, optional `lane`, `end`; `state_mappings: [{value, color, label, counts_as}]` (`up`, `down` or `exclude`) |
| Hierarchies, flows | `treemap`, `sunburst` | `path: [group, subgroup]`, `value` |
| | `graph`, `sankey`, `chord` | `from`, `to`, `value` |
| | `map` | `map_mode: "countries"` with `region`, `value`; or `"points"` with `lat`, `lon` |
| Market data | `orderBook` | `price`, `size`; `order_book: {side, ask_value, bid_value}` |
| | `liquidityHeatmap` | `time`, `price`, `value` (bucket in SQL); optional `line` |
| | `volumeProfile` | `price`, `value`, optional `group`; `price_interval` |
| | `footprint` | trades: `time`, `price`, `value`, `group` (side) with `footprint_trades: {bar_seconds, buy_value, sell_value}`; or pre-aggregated `time`, `price`, `buy`, `sell` |
| Plans | `planTree` | the statement is `EXPLAIN <query>` |

### Formats and Custom Charts

- `set_cell_formats(formats)`: per column `{column, kind:
  number|percent|price|bytes|duration|text, decimals, compact, prefix,
  suffix, thresholds: [{value, tone}]}`. `percent` takes a fraction and
  `duration` milliseconds. Formats drive grid text, tooltips, axis labels and
  the colors of stat, gauge and bullet panels.
- `set_cell_custom_chart(option_json)`: an ECharts option as a JSON
  **string** for anything the presets lack. Statement N is dataset `"qN"`
  (`{"datasetId": "q0", "encode": {...}}`). Colors only as `"$blue"` or
  `"$red:0.3"`; no JS functions (formatters are templates).

### Highlight Rules (run-mode grids)

`set_cell_highlight_config` colors live tables:
- `kind: "previous"` + `identity_columns: ["symbol"]` flashes cells that moved
  up (`op: "gt"`, `color: "green"`) or down (`op: "lt"`, `color: "red"`).
- `kind: "value"`, `op: "between"`, `fill: "gradient"`, `value`/`to` null:
  shade a column across its current min..max.
  The gradient is linear, so on heavy-tailed columns (trade notional, order
  size) one outlier takes the far color and every other cell looks the same.
- `kind: "steps"`: thresholds, e.g. book level 1 green, 2-3 amber, 4+ red.
  Prefer steps for skewed values (notional `1000` / `10000` / `100000`).
- `kind: "newRow"`: paint rows that just appeared.
- Colors: red, teal, amber, lime, orange, purple, green, pink, blue, olive.

---

## Variables and Click to Filter

Notebook variables are declared for every SELECT, `WITH`, `EXPLAIN` and
`INSERT ... SELECT` in the notebook (a cell's own `DECLARE` wins for its
names). Reference them as `@name`. They do not reach `INSERT ... VALUES`,
`UPDATE`, `CREATE TABLE AS` or view definitions: declare inside those
statements instead (`CREATE TABLE t AS (DECLARE @x := ... SELECT ...)`).

```json
"variables": [
  {"name": "symbol", "value": "'EURUSD'", "authored": true},
  {"name": "asof",   "value": "now()",    "authored": true}
]
```

- Names have no `@`. Values are raw SQL expressions: quote strings yourself
  (`"'EURUSD'"`), `now()`, `dateadd('d', -7, now())`, `'$now-1h..$now'`.
  `authored: true` marks a value you wrote; `value: null` keeps the current
  one (clicked values come back as null, read them from
  `current_variable_values`).
- Order matters: a variable may reference earlier ones.
- A value list works with `IN`: `{"name": "syms", "value": "('EURUSD','GBPUSD')"}`
  then `WHERE symbol IN @syms`.
- Drive time ranges with plain variables (`@asof`, `@lookback`) as in the FX
  example below; there is no separate notebook time range.
- On a 10.2 console, variables are skipped when the console's own parser
  rejects the cell, giving `Invalid column: @name`. There, avoid SQL keywords
  as CTE names or aliases (`lt`, `asof`, `sample`, `horizon`, `window`) and
  subqueries on the right of a HORIZON JOIN (filter in `ON` instead). 10.3
  sends variables to the server separately, and both work.

**Click to filter.** `set_cell_interactions(click: {variable, column})`, or
per cell `interactions: {click: {variable: "symbol", column: "symbol"}}` in
apply. A click on a bar, slice, point, tile, order book level or grid row sets
`@symbol` to that row's value (quoted if text), and every cell using
`@symbol` refreshes. Declare the variable with a default so dependent cells
run before the first click. In a grid, `column: null` takes the clicked
cell's column. Not on `bullet` or `planTree`.

**Linked charts and presentation.** `chart_sync: {crosshair: "off" | "line" |
"tooltip", zoom: true}` (or `set_notebook_chart_sync`) shares crosshair and
zoom across time charts ("Link time charts"). `notebook_mode: "preview"` (or
`set_notebook_mode`) hides the editing controls and keeps refreshing.

---

## Refresh Per Cell

Give each cell the cadence its data deserves, and set a notebook default:

| Cell | Refresh |
|------|---------|
| Order book depth, top of book | `200ms`-`250ms` |
| 1-minute candles on 1s bars, spread table | `500ms` |
| Hourly indicators, intraday VWAP/RSI | `30s` |
| Instance metrics (`sys.metrics`) | `15s`-`1m` |

Values: `true` (adaptive), `false` (off), or `"<n>ms|s|m"` from 50ms to 60m.
Charts poll only while visible and the tab is in the foreground.

---

## Reference Dashboards (complete, working exports)

Two full notebook exports ship with this skill. Read them when building a
similar dashboard, and copy their SQL, chart configs, refresh intervals and
layout:

- `examples/fx-live-dashboard.json`: live FX order book dashboard for the
  `demo.questdb.io` dataset (depth chart, OHLC + volume overlay, indicators,
  highlighted live tables).
- `examples/monitoring-dashboard.json`: instance health from `sys.metrics`
  and `sys.telemetry_wal` (25 cells).

Structure: `data.data[0].rows[0]` is the tab (`label`), and
`notebookViewState` holds `cells[]` (`value` = SQL or markdown, `name`,
`type`, `mode`, `chartConfig`, `highlightConfig`, `autoRefresh`) and
`settings` (`layout[]` grid positions keyed by cell id, `variables[]`,
`autoRefreshDefault`). The export uses camelCase (`xColumn`, `yColumns`,
`rightAxis`, `partitionByColumn`); the MCP tools take the same fields in
snake_case (`x_column`, `y_columns`, `right_axis`, `partition_by_column`).
The user can also import either file directly: tab bar menu > **Import tabs**.

## Pattern: Live FX Dashboard (demo dataset)

Works against `demo.questdb.io` tables `market_data` (2D `bids`/`asks`
arrays), `core_price`, `bbo_1s`, `bbo_1h`, `market_data_ohlc_1m`,
`market_data_ohlc_15m`. Variables: `symbol := 'EURUSD'`, `asof := now()`.
Setting `asof` to a past timestamp replays the whole dashboard at that moment,
which is why the filters are written relative to `@asof`
(`timestamp >= dateadd('m', -1, @asof) AND timestamp <= @asof`) instead of
`$now`.

Grid layout (w=6 halves), notebook default `250ms`.

**1. Market depth, constant width (stepArea, numeric x, 200ms).** Cumulative
depth for 7 levels per side, x in pips from mid. Two extra points at
`±edge` (10 level spacings) carrying the level-7 depth keep the x-range
fixed, so the chart does not jump in width on every refresh.

```sql
WITH book AS (
  SELECT bids, asks FROM market_data
  WHERE symbol = @symbol AND timestamp >= dateadd('m', -10, @asof) AND timestamp <= @asof
  LATEST ON timestamp PARTITION BY symbol
), m0 AS (
  SELECT (bids[1][1] + asks[1][1]) / 2 AS mid,
         CASE WHEN @symbol LIKE '%JPY' THEN 0.01 WHEN @symbol = 'XAGUSD' THEN 0.001
              WHEN @symbol LIKE 'X%' THEN 0.01 ELSE 0.0001 END AS pip,
         bids[1][1] - bids[1][2] AS spacing,
         array_cum_sum(bids[2])[7] AS bid7, array_cum_sum(asks[2])[7] AS ask7
  FROM book
), m AS (
  SELECT mid, pip, round(10 * spacing / pip) AS edge, bid7, ask7 FROM m0
)
SELECT round((u.price - m.mid) / m.pip, 1) AS pips_from_mid, u.depth AS bid_depth, NULL::double AS ask_depth
FROM book b CROSS JOIN m, UNNEST(b.bids[1], array_cum_sum(b.bids[2])) WITH ORDINALITY u(price, depth, lvl)
WHERE u.lvl <= 7
UNION ALL
SELECT round((u.price - m.mid) / m.pip, 1), NULL::double, u.depth
FROM book b CROSS JOIN m, UNNEST(b.asks[1], array_cum_sum(b.asks[2])) WITH ORDINALITY u(price, depth, lvl)
WHERE u.lvl <= 7
UNION ALL SELECT -edge, bid7, NULL::double FROM m
UNION ALL SELECT edge, NULL::double, ask7 FROM m
ORDER BY pips_from_mid
```
`chart_config`: `x_column: "pips_from_mid"`, one query
`{type: "stepArea", y_columns: ["bid_depth", "ask_depth"]}`.

**2. OHLC with a volume overlay that does not swamp the candles (500ms).**
Two statements: candles on the left axis, volume bars on the right axis.
Volume is normalised to 0.1..1 and the right axis is pinned to `0..4`, so the
bars use the bottom quarter of the chart.

```sql
SELECT timestamp, first(bids[1,1]) AS open, max(bids[1,1]) AS high,
       min(bids[1,1]) AS low, last(bids[1,1]) AS close
FROM market_data
WHERE timestamp >= dateadd('m', -1, @asof) AND timestamp <= @asof AND symbol = @symbol
SAMPLE BY 1s;
SELECT timestamp,
  0.1 + 0.9 * (total_volume - min(total_volume) OVER ())
      / NULLIF(max(total_volume) OVER () - min(total_volume) OVER (), 0) AS volume
FROM (
  SELECT timestamp, sum(bids[2,1]) AS total_volume FROM market_data
  WHERE timestamp >= dateadd('m', -1, @asof) AND timestamp <= @asof AND symbol = @symbol
  SAMPLE BY 1s
)
```
`queries`: `[{type: "candlestick", ohlc: {...}}, {type: "bar", y_columns: ["volume"], axis: "right", name: "Volume"}]`,
`right_axis: {name: "Volume (relative)", min: 0, max: 4}`. The 10.3 console
draws the bars translucent, behind the candles.

**3. Indicators on one chart (30s).** Four statements: 15m candles,
cumulative VWAP from 1m candles (left axis), RSI (right axis pinned 0..100),
Bollinger bands (left axis). Intraday range:
`timestamp >= timestamp_floor('d', @asof) AND timestamp <= @asof`.
`right_axis: {name: "RSI %", min: 0, max: 100}`.

**4. Live tables with highlight rules (250-500ms).** Last 6 seconds of spread
and notional (`SAMPLE BY 1s ORDER BY ts DESC LIMIT 6`) with gradient fills;
top-of-book vs core price (`LIMIT -6` for the last rows, then
`ASOF JOIN market_data ON symbol` and `insertion_point(bids[2], bid_volume)`
to find the book level a quote's size reaches), with step colors on `Level`.

**5. BBO and mirrored volume (30s).** `bbo_1s` bid/ask/mid lines on the left;
`SAMPLE BY 30s` bid notional and **negated** ask notional on the right, so
buy and sell pressure sit above and below zero.

---

## Pattern: Instance Monitoring Dashboard

Built on `sys.metrics` and `sys.telemetry_wal` (see `monitoring.md` for
the columns and queries). Layout: a full-width markdown cell explaining how to
read the panels, then w=6 chart pairs. Default refresh `30s`, `15s` for the
most important, `1m` for slow gauges. Techniques:

- Counters become rates with `lag()` deltas, guarded against restarts:
  `sum(CASE WHEN d >= 0 THEN d ELSE 0 END) / nullif(sum(seconds), 0)`.
- One line per table with `partition_by_column: "table_name"` after
  `JOIN tables() t ON s.tableId = t.id`; exclude views with `NOT t.matView`.
- "Hot tables only": a CTE picks the top 5 by p95 over the last 5 minutes and
  joins back to the 2-hour series.
- Units in the cell name ("· p95 ms", "(GiB)", "/min"), conversions in SQL
  (`/1073741824.0`).

---

## Dashboard Checklist

1. `get_workspace_state`, then `get_tables` / `get_table_schema` for real column names.
2. `validate_query` every statement.
3. `create_notebook(label)`, then one `apply_notebook_state` with
   `layout_mode: "grid"`, `auto_refresh_default`, `variables`, and every cell
   (name, value, mode, chart_config, grid, view `"result"`, per-cell `auto_refresh`).
4. Check the `runs[]` in the response and fix any `ERROR:` statements
   (draw cells are not in `runs[]`; test their SQL with `run_query` first,
   then read each draw cell's `render_report` with `get_cell`, or look at it
   with `get_cell_image`, which needs the notebook open and returns no
   picture for HTML panels such as `stat`, `bullet`, `orderBook`, `uptime`
   and `planTree`).
5. Use panels where they read better than a chart (`stat` tiles for KPIs,
   `orderBook`, `volumeProfile`), and wire clicks to the variables other cells
   filter on.
6. Tell the user the notebook is ready in a background tab and offer to open it
   (`activate_notebook` only if they say yes).
7. Mention they can export it (tab menu > Export) to share it as JSON.
