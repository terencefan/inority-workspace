# Superset Backend

Use this reference after `$create-dashboard` routes the task to Apache Superset.

## Discovery

Discover rather than assume:

- Superset version, namespace, Deployment, Service, Ingress, and canonical URL
- SSO or local authentication path and an authorized dashboard owner
- metadata database and persistence model
- target database, schema, table, SQLAlchemy driver, and network path
- existing Database, Dataset, Chart, and Dashboard objects with matching identity

Inspect Secret key names without printing values. Keep datasource credentials
separate from Superset's own metadata database credentials.

## Read-Only Datasource Contract

Use a dedicated login role for Superset queries. Store its connection material
in a Secret owned by the Superset namespace or deployment authority. Do not use
the pipeline or ingestion RW role.

Verify through the exact Superset Database connection:

- `current_user` equals the intended reader role
- `SELECT=true` on every exposed relation
- `INSERT`, `UPDATE`, and `DELETE` are false
- database or schema `CREATE` is false

Superset stores an encrypted connection URI in its metadata database. Creating
or rotating a Kubernetes Secret does not automatically update that URI. Update the Superset Database object through GitLab CI and revalidate it
when the credential changes.

## Mutation Path

Locate the owning GitLab repository, versioned asset bundle or deployment
code, and deployment job. Change the dashboard and any affected databases,
datasets, charts, and permissions there. The GitLab CI job applies the changes
through supported REST APIs or an idempotent application-context command when
required by the deployment. Verify live objects against the deployed commit.

When the GitLab CI job uses application context:

- pass the SQLAlchemy URI through stdin or a mounted Secret, never argv
- create or reuse objects idempotently by stable name and identity
- bind the intended owner explicitly
- call dataset metadata discovery and inspect the resulting columns
- commit only after all required objects and relationships are valid
- do not write Superset metadata tables with raw SQL

## Dataset and Chart Contract

Prefer physical columns when the source table already exposes the dimension.
Use dataset-level calculated columns for stable reusable dimensions such as a
year extraction or star bucket. Keep expressions compatible with the actual
database dialect and test them through Superset.

Persist both chart `params` and `query_context`. A chart that exists in metadata
but lacks a valid QueryContext may appear saved while remaining impossible to
validate or render consistently.

In 6.1, the REST chart payload must carry `viz_type` as a top-level field.
Sending it only inside `params` silently stores NULL: explore falls back to
table and the dashboard shows a blank mount with no error. Verify the stored
`viz_type` after every POST/PUT, not just the probe result.

Creating a dataset does not auto-discover physical columns in 6.1. Declare the
column list explicitly on creation; a later columns PUT rejects entries that
overlap existing columns — update them with their dataset column `id`
(upsert), never blind-POST.

6.x REST APIs require an authenticated cookie session plus the CSRF token;
bearer-only JWT calls fail with 400. API responses mask `sqlalchemy_uri`, so
identify a shared Database object by its unique backend candidate instead of
reading the URI back.

For an adhoc row-count metric, use a backend-valid representation. In Superset
5.0, a `SIMPLE` metric with `column=null` can fail server-side processing. Use
an existing COUNT metric or a validated SQL metric such as `COUNT(*)`.

Bound high-cardinality distributions such as repositories with an explicit row
limit and deterministic ordering. Use explicit buckets for wide numeric ranges
when that communicates the distribution more clearly than raw values.

## Dashboard Layout Contract

Derive the layout schema from the live Superset version or a working dashboard.
For Superset 5.0 v2 layouts:

- `ROOT_ID` owns `GRID_ID`
- GRID owns ROW components
- each ROW has `meta.background`, normally `BACKGROUND_TRANSPARENT`
- each CHART component binds `chartId`, `sliceName`, UUID, height, and width
- the Dashboard-to-Slice relationship contains every rendered chart
- remove orphan components that are not reachable from ROOT

Missing `ROW.meta.background` can crash the browser with
`Cannot read properties of undefined (reading 'background')` even when every
chart query succeeds. Treat this as a required layout invariant.

Keep `native_filter_configuration` consistent with actual filter components.
Do not leave a native filter referencing a removed dataset, column, or chart.
Test both the canonical URL and URLs carrying native filter state.

### Native filter keys are version-specific (6.1)

The filter component is resolved through the frontend chart registry, and the
registry keys changed across major versions. In 6.1 the registered keys are
the `FilterPlugins` enum (`superset-frontend/src/constants.ts`):

- `filter_select`, `filter_range`, `filter_time`, `filter_timecolumn`,
  `filter_timegrain`

Older keys such as `FILTER_CATEGORICAL` / `FILTER_NUMERIC` do not exist in the
6.1 registry: every filter card renders
`ERROR chartType="FILTER_CATEGORICAL" — Item with key ... is not registered`
while all chart queries still pass. Derive filter keys from the live
deployment's own frontend bundle (grep the served assets for the enum literal)
or its source tag — never copy them from blog posts or older dashboards.

### Dashboard-role access requires DASHBOARD_RBAC

Binding roles to a dashboard (`dashboard.roles`) participates in
`raise_for_access` only when the `DASHBOARD_RBAC` feature flag is enabled.
Without it, REGULAR RBAC applies: a user needs access to at least one dataset
the dashboard uses, so a role-bound dashboard stays invisible to users whose
roles were granted on it. Also note role mapping
(`AUTH_ROLES_MAPPING` + `AUTH_ROLES_SYNC_AT_LOGIN`) syncs at login: mapping
changes require users to log out and back in before their roles update.

## Verification Gates

Run all gates independently:

1. **Datasource identity**: verify the effective database user and RO grants.
2. **Dataset metadata**: verify required physical and calculated columns.
3. **Query execution**: execute every Chart QueryContext as the real dashboard
   owner through an authenticated request context and require success.
4. **Dashboard binding**: verify owner, published state, slice IDs, and layout
   reachability.
5. **Layout invariants**: validate ROW background metadata, CHART bindings, and
   absence of orphan components. Run
   `scripts/superset/validate-layout.py <dashboard-or-position-json>` against an
   exported artifact before browser validation.
6. **Browser rendering**: load the dashboard after SSO, inspect console errors,
   and confirm every required visualization renders. Native filters are part
   of this gate: a filter registry error renders as an ERROR card while every
   chart query still passes, so API-level probes alone cannot fail the run.
7. **External path**: verify the canonical URL reaches the expected SSO or
   anonymous flow. Distinguish service reachability from a caller missing the
   organization's internal CA.

Do not declare success from QueryContext results alone. Query execution cannot
detect malformed browser layout metadata.

## Failure Modes

- `g.user` missing in CLI validation: execute inside an authenticated Flask
  request context as the intended owner rather than bypassing RBAC.
- QueryContext is null: persist the backend-version-compatible context generated
  from chart form data before server-side replay.
- COUNT metric fails on a null column: replace it with a valid stored metric or
  validated `COUNT(*)` SQL metric.
- Chart blank in dashboard with no query error: inspect the stored `viz_type`
  — a REST write with `viz_type` only inside `params` stores NULL and explore
  silently falls back to table.
- `Item with key "<FILTER_...>" is not registered` on every filter card: the
  dashboard's filter type keys come from a different Superset generation than
  the live frontend. Rewrite the config with the live version's registered
  keys and re-render; chart-level probes cannot catch this, only the browser.
- `400 Not a valid rison/json argument` on list APIs: Rison filters must be
  URL-encoded, and each `filters` array element needs its own parens
  (`(filters:!((col:slug,opr:eq,value:x)))`).
- Browser reads `background` from undefined: inspect every ROW component and
  compare the whole layout against a working live dashboard.
- Dashboard redirects to login: verify the SSO path before treating the redirect
  as a dashboard failure.
- TLS verification fails only from an unmanaged CLI: verify the internal CA
  chain separately. Do not disable certificate validation in production clients.
