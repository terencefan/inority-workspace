# Grafana Backend

Use this reference after `$create-dashboard` routes the task to Grafana. It owns
Grafana-specific authoring, persistence, API, folder, permission, datasource,
PromQL, and rendering rules.

## When To Use

- A dashboard JSON must be created, edited, imported, or removed.
- Grafana is running in Kubernetes and dashboard state should persist in PostgreSQL.
- GitLab CI deploys the versioned dashboard definition.
- A dashboard needs to be recovered from JSON or from Grafana resource storage.

## Cluster Contract Discovery

Discover these values from the target environment instead of embedding one
organization's infrastructure in the skill:

- Grafana namespace, Deployment, Service, and external endpoint
- PostgreSQL Service and authentication Secret when Grafana uses PostgreSQL
- Grafana API credential Secret or credential-memory key
- the explicit kubeconfig or Kubernetes context for the target cluster

When configured, PostgreSQL persists runtime state for:

- dashboard metadata
- users
- preferences
- datasource metadata

Do not rely on old `grafana.db` or `emptyDir` data surviving pod restarts.

## GitLab CI Workflow

Find the owning GitLab project, dashboard definition, folder mapping, and
deployment job by UID. Preserve UID, folder, and permissions in the versioned
definition. Deploy through the project's CI provisioning or supported API
integration. Compare live metadata with the deployed commit. For public
dashboards, verify anonymous access to both the UID and search endpoints.

## Preserve Folder and Permissions

Treat folder placement as part of an existing dashboard's identity. Grafana's
`POST /api/dashboards/db` defaults to General when `folderUid` is omitted. An
overwrite can therefore move a dashboard out of its original folder and change
its inherited access even though no permission API was called.

For every update to an existing dashboard:

1. Read `GET /api/dashboards/uid/<uid>` and record
   `meta.folderUid`, `meta.folderTitle`, and the current version.
2. Read `GET /api/dashboards/uid/<uid>/permissions` as a baseline when access
   matters.
3. Send the recorded non-empty `folderUid` in the import payload:

   ```json
   {
     "dashboard": {},
     "folderUid": "the-existing-folder-uid",
     "overwrite": true
   }
   ```

4. If the existing dashboard is in General, preserve that intentionally. Never
   infer General merely because folder discovery failed.
5. After import, assert that `meta.folderUid` is unchanged and compare the
   permission baseline.

Never call a dashboard or folder permission mutation endpoint unless the user
explicitly requests an ACL change. Moving a dashboard back to its recorded
folder is recovery of the existing inheritance relationship, not an
authorization to redesign permissions.

An API response with `status=success` is insufficient when `folderUid` in the
response is empty unexpectedly. Restore the recorded folder through GitLab CI before
claiming success.

## Dashboard Authoring Rules

Use Grafana field units for display semantics instead of baking units into panel titles or PromQL unless the user explicitly asks for a fixed unit conversion.

- Dynamic values and attribution:
  - Do not add hardcoded variables, constants, replica counts, node names, GPU counts, IPs, run IDs, deployment names, or resource identities unless the dashboard's fixed scope or an external contract requires them.
  - Prefer live metric labels, Grafana template variables, service discovery, and dynamic PromQL joins.
  - Hardcode only stable scope selectors that define the dashboard itself, such as `application="unipercept"` on a dashboard dedicated to that application.
  - Verify that a dynamic join preserves the required attribution granularity. A node-level join must not be presented as exact per-GPU or per-replica attribution.
  - Do not replace missing dynamic data with a guessed constant. Render `N/A`, omit the candidate panel, or add an explicit data-availability explanation.
  - Every fallback branch must preserve the primary metric's semantics. For example, do not use the existence of replica telemetry as a fallback for replica health.
- Stat panels:
  - Operational overview rows should be compact groups of related live metrics,
    not oversized single-number posters. A useful starting point is four
    groups across the row, height 4–5, title size 13 and value size 24–29.
    Keep each value's label, unit, and sparkline readable at 1440px.
  - Default to `stat + sparkline` for user-facing stat cards.
  - Treat plain `stat` without a trend as the exception; only use it when the user explicitly asks for a static card or when a trend would be misleading.
  - In Grafana terms this means `type: stat` with `options.graphMode: area`.
  - The query should support trend rendering:
    - Prefer a range query with the panel reducer showing the latest value.
    - Keep the displayed value and trend on the same semantic series. If a
      range expression is awkward, fix its window or timestamp semantics;
      do not add a second visible instant series for the same metric.
  - Keep pressure / usage / throughput / rate cards visually consistent within the same row. Do not mix some cards with sparklines and some without unless the difference is intentional.
  - A reference row's grouping can be reused without copying its plain-stat
    presentation: every metric cell still needs its own real trend. Setting
    `graphMode: area` on an instant query or a one-row SQL aggregate does not
    create a sparkline. Use range data with multiple timestamped samples.
  - Label the live aggregation window explicitly. For example, a rolling 1h
    success rate is recomputed over the preceding hour at every plotted time;
    it is not a selected-range total paired with an unrelated 5m rate curve.
    Do not generalize a page-specific 1h window to every dashboard.
  - Grouped stats may mix units only with per-field unit/display-name overrides.
    Do not accidentally render an instant value and its range companion as
    two separate metric cells. Verify the final cell count in the browser.
  - Do not manufacture historical waiting/building states from today's status.
    Reconstruct only states supported by lifecycle timestamps, or collect
    snapshots before adding their history. Missing history stays missing.
- Capacity / storage values:
  - Keep PromQL in raw bytes metrics such as `sum(ceph_cluster_total_bytes)`.
  - Set `fieldConfig.defaults.unit` to `decbytes`.
  - Let Grafana put `GB` / `TB` after the rendered value.
  - Panel titles should be semantic, e.g. `Raw Total`, `Raw Used`, `Used Capacity Trend`; do not write `Bytes`, `GB`, or `TB` in the title.
- Ratios that are naturally `0..1`:
  - Keep PromQL as a ratio, e.g. `used / total`.
  - Set `fieldConfig.defaults.unit` to `percentunit`.
  - Set decimals explicitly, usually `2`, when the card is user-facing.
- Throughput counters:
  - Use live verified `_total` counter names in `rate(...)`.
  - Do not use unverified short names such as `ceph_pool_rd`, `ceph_pool_wr`, `ceph_pool_rd_bytes`, or `ceph_pool_wr_bytes`.
- GPU power:
  - Use absolute watt thresholds for inference-service GPU power panels.
  - Treat values below `200 W` as near-idle / almost no active task and render them with Grafana color `dark-red`.
  - Use the standard threshold steps `dark-red` below `200 W`, `red` from `200 W`, `yellow` from `320 W`, `light-green` from `352 W`, `green` from `480 W`, and `dark-green` from `600 W`.
- Candidate panels:
  - If a metric name is not yet verified in the live datasource, mark the panel as candidate or omit it from required acceptance.
  - Never fake a MON/MGR/PG state panel with static text while treating it as a verified metric panel.

Before declaring a dashboard done, verify:

- dashboard API returns the target uid and expected title
- an updated dashboard remains in its original `folderUid`
- the permission baseline is unchanged unless the user explicitly requested an ACL change
- dashboard JSON contains the required row/panel titles
- all required PromQL expressions return `status=success` through the real datasource proxy
- required panels and the full dashboard pass a rendering smoke test
- anonymous viewer access works when required
- `/api/search` can find the dashboard

## Compact Layout and Overview Hierarchy

Use these workspace defaults for Grafana operational dashboards unless the user
specifies another layout:

- Prefer four standard panels per row on Grafana's 24-column grid (`w: 6`).
  Treat layout as information design: group related metrics, align heights,
  shorten titles, and keep units, legends, and semantic colors consistent.
- Fill each content row across all 24 columns. Reorder related panels first;
  for a remaining three, two, or one panels, use widths `8+8+8`, `12+12`, or
  `24`. Never fill space with duplicate metrics, invented data, or empty panels.
- Respect deliberate asymmetric layouts. A confirmed inference-service overview
  pattern is first row throughput / TTFT / TPOT / concurrency (`6+6+6+6`),
  followed by cache / per-GPU power heatmap (`6+18`). This is a reusable example,
  not a requirement for unrelated dashboards.
- GPU power is a core service-overview metric for GPU inference services.
  Put its per-device heatmap near throughput and latency rather than burying it
  only in resource diagnostics. Preserve device attribution and watt units.
  Missing devices/samples remain missing, not zero; expose incomplete coverage
  and suppress complete-fleet power summaries when coverage is incomplete.
- Give heatmaps enough width and height to read device labels and time bins.
  Place explanatory text in short full-width rows or panel descriptions, not
  as filler beside unrelated charts.
- Compute placement row by row. All panels in a row share a top edge and height;
  the next row starts at the previous row's maximum bottom edge. Handle expanded
  and collapsed Grafana rows explicitly so mixed panel heights cannot overlap.
- Before publishing, validate row widths total 24 and panels do not overlap.
  Render at 1440px and 1920px desktop widths, expand diagnostic sections, and
  inspect titles, legends, device labels, empty states, and incomplete-device
  states. Metadata validation alone does not establish readable layout.

## Verification

Use the canonical Grafana endpoint for read-only UID, folder, permission, and
search checks. Verify the dashboard renders in the intended browser session.
Use an explicit kubeconfig or context for cluster inspection.

For panel-level verification, do not stop at "dashboard imported successfully". Also verify the actual datasource behavior:

```bash
kubectl exec -n <grafana-namespace> deploy/<grafana-deployment> -- \
  curl -sS -u <verified-user>:<verified-pass> -G \
    <grafana-api-base>/api/datasources/proxy/uid/<datasource-uid>/api/v1/query \
    --data-urlencode 'query=<promql>'
```

Use this when a panel is blank but other dashboards still have data. It helps separate:

- broken dashboard PromQL
- empty series in the selected time range
- bad variable interpolation
- datasource/backend failures

## Cleanup Rules

Identify the dashboard by UID using read-only search. Remove its versioned
definition and run the owning pipeline's deletion mechanism. After deployment,
verify absence from the live API and search.

## Failure Modes

- `Access denied` from `/api/dashboards/db`: the authenticated user is not allowed to create dashboards.
- `Unauthorized` from `/api/user`: the password may be correct but the username is wrong for the persisted Grafana database state.
- Dashboard exists in PostgreSQL resource tables but is invisible in UI: it was inserted in the wrong format or bypassed the supported API path.
- Search returns empty after import attempt: verify authenticated `/api/user`, then inspect Grafana logs and the `dashboard` table.
- Pod restart loses a dashboard: Grafana is still using SQLite or `emptyDir` instead of PostgreSQL.

## Dashboard Lessons

### Verify live metric names before trusting the spec

Do not assume the histogram or counter name in the spec still matches live data. In this cluster a dashboard used `api_request_duration_bucket`, but the live metric was `api_request_duration_milliseconds_bucket`. The result was that every P95 panel looked blank even though request data existed.

Before debugging panel layout, verify the live datasource has the metric:

```bash
kubectl exec -n <grafana-namespace> deploy/<grafana-deployment> -- \
  curl -sS -u <verified-user>:<verified-pass> \
    <grafana-api-base>/api/datasources/proxy/uid/<datasource-uid>/api/v1/label/__name__/values
```

If needed, query the exact candidate metrics directly and compare results.

### Treat blank panels as a query-semantics problem first

When a panel is blank, check whether the PromQL returns:

- a real series with values
- an empty vector
- `NaN`

These behave differently in Grafana and require different fixes:

- empty vector: often needs `or on() vector(0)` or a join against an existing base series
- `NaN`: often means the histogram/rate window has insufficient samples
- real series but blank panel: check panel options, transformations, or variable state

### For success-rate trends, empty error series can erase the whole line

If success rate is modeled as `1 - error_rate`, a naive query like:

```promql
1 - sum by (caller) (rate(error_metric[5m])) / sum by (caller) (rate(total_metric[5m]))
```

can disappear entirely when the error side has no series. In that case, join a zero-valued base derived from the total series so callers with no errors still render as `1`.

### Rendering a dashboard behind self-signed TLS + SSO-only login

`--screenshot` alone fails on two walls in this cluster, and both look like
"the dashboard is broken" when you read the PNG:

1. The Grafana endpoint may serve a fallback certificate on some paths, so headless
   Chrome stops at `ERR_CERT_AUTHORITY_INVALID` and screenshots the interstitial.
   Pass `--ignore-certificate-errors`.
2. `/login` returns `400 auth.client.notConfigured` because form login is
   disabled (Keycloak-only). There is no session cookie to inject. Basic auth
   still works on the API, so inject it on **every** request through CDP:
   `Network.setExtraHTTPHeaders {"Authorization": "Basic <b64>"}`.

Also: `--header=` is not a Chrome flag and is silently ignored; and
`captureBeyondViewport: true` on a 12k-pixel-tall dashboard yields lazily
unrendered panels (a blank page). Capture the viewport, navigate with
`from=now-30m`, and set `deviceScaleFactor` for legible text.

Assert on DOM text, not on the image: pull the panel titles and values with
`Runtime.evaluate` and check that the expected series names appear and that
switching a dashboard variable actually changes the numbers. A screenshot only
proves something was painted.

### Toggling one stat tile between two query variants

Grafana stat panels have no per-panel expression switch. A custom dashboard
variable (`query: "15m 平滑 : 1,实时 : 0"`, value 1/0) plus one target with two
mutually-exclusive guarded branches works and keeps a single rendered row:

```promql
(<smoothed expr>) and on() (vector($smooth) >  vector(0))
or
(<realtime expr>) and on() (vector($smooth) <= vector(0))
```

Do **not** add a second target for the realtime variant — a stat panel renders
one row per series, so the tile shows both the value and a `—`. Derive the
realtime branch mechanically from the smoothed one (drop the
`avg_over_time(...[15m:15s])` wrapper, swap `[15m]` → `[1m]`) rather than
hand-writing a second expression, and verify both states against the live
datasource before shipping.

### For stat cards, match query mode to the intended visual

There are now two supported `Stat` patterns:

- default: `stat + sparkline`
- exception: plain `stat` without trend

Guidance:

- For `stat + sparkline`, use a range query with multiple samples so the panel
  shows the latest value and the matching trend. If the latest sample is
  explicitly missing, prefer `last` over `lastNotNull` when the latter would
  silently display a stale successful value.
- For plain `stat`, prefer:
  - `instant: true`
  - `range: false`
- If a range query goes blank, inspect the actual series and latest sample.
  Setting `graphMode: area` cannot turn an instant or one-row result into a
  trend; a second instant target can also create an unwanted extra stat cell.

Do not keep a plain stat card only because it is easier to query. The default visual for user-facing stats is still `stat + sparkline`.

### Avoid variable dependency cycles

Do not create mutual dependencies between variables such as:

- `api` filtered by `$method`
- `method` filtered by `$api`

This can cause one variable to resolve to empty first and blank the whole dashboard. Keep variable dependencies one-directional whenever possible.

### Display-name variables must still align with metric label values

If Prometheus stores `caller` as a stable ID, the Grafana variable value must still be that ID even if the dropdown text shows a human-friendly display name. Use:

- `__value` = stable ID used in metrics
- `__text` = display name shown in the UI

If the variable value is switched to display name while the metric label still stores ID, every panel filtered by `caller=~"$caller"` will go blank.

### When some callers show `NaN` in P95, it does not always mean the dashboard is broken

For histogram-based P95 panels, `NaN` usually means that caller had insufficient samples in the current rate window. Distinguish this from:

- no histogram metric at all
- wrong metric name
- broken label filters

Use direct datasource queries before changing the dashboard.

## Collapsed rows: children go inside `row.panels`, but nested rows do not work

A collapsed row keeps its children in `row.panels` (not at the top level), and the
row itself stays `h: 1`. That part behaves as documented.

A row placed *inside* `row.panels` does **not** become a nested collapsible
section. Verified on Grafana 12.3 against a live dashboard:

- the nested row renders as a plain panel header (`div.*-panel-header` >
  `div.*-panel-title` > `h2`), roughly 140px wide
- clicking it changes neither `document.body.scrollHeight` nor the panel count
- every panel under it is unreachable — they never appear in the DOM at all

So a dashboard that looks correct in JSON can silently hide an entire subsection
in the browser. Keep row nesting flat: put the panels directly in the parent
row's `panels` array and disambiguate them with a title prefix (e.g.
`RDMA · 各 rail 接收 / 发送速率`). The gain from a sub-heading is far smaller than
the cost of the panels disappearing.

Encode the rule as a validator assertion so it cannot regress:

```python
for row in panels:
    for child in row.get('panels') or []:
        if child.get('type') == 'row':
            raise ValueError(f'row {child["id"]} nested inside row {row["id"]}')
```

## Verifying collapsed sections needs scrolling, not just a screenshot

Panels inside an expanded collapsed row are lazily rendered. A probe that only
counts `[data-testid^="data-testid Panel "]` right after clicking the row will
under-report, and a screenshot of the first viewport will not show them at all.

After clicking the row, scroll through the whole page in steps and re-probe:

```js
for (let i = 1; i <= 14; i++) {
  window.scrollTo(0, document.body.scrollHeight * i / 14);
  await new Promise(r => setTimeout(r, 2500));
}
```

Only then compare panel counts and titles. A "missing panel" verdict without this
scroll pass is unreliable in both directions — it can hide a real nesting bug or
invent one.

## Audit which panels a branch actually changed

Before attributing a suspicious panel to your change, diff panel JSON with
`gridPos` removed:

```python
a.pop('gridPos'); b.pop('gridPos')
if a != b: report(pid, sorted({k for k in a if a[k] != b.get(k)}))
```

Layout-only refactors should show nothing but `gridPos`; anything else is a real
content change and needs its own justification. This is also how to prove a
pre-existing oddity (an axis that already ran to 10000%) is not your regression.

## Percentile placement and colors

- When P50 and P95 appear together, keep P50 on the left and P95 on the right, including overview stat values and chart legends. Order queries and SQL fields P50 then P95; never sort these fields by their current values.
- Pin P50 to green and P95 to yellow with explicit field color overrides. Do not rely on palette position, which changes when a series is missing. Preserve each stat value’s sparkline.
