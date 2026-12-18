# Grafana

Grafana can read the DangerNoodle database directly through its
PostgreSQL data source. This suits tables and lists, such as which
checks are failing or which certificates expire next, where
[LibreNMS](librenms.md) suits counts to graph and alert on over time.

An example dashboard is in [grafana/dashboard.json](grafana/dashboard.json).

## A Read-Only Role

Give Grafana a role of its own that can only read. Run these as the
PostgreSQL superuser, `pgsql` instead of `postgres` with PostgreSQL
older than 16 from FreeBSD ports.

```
su postgres -c "createuser --pwprompt dangernoodle_ro"
```

```
su postgres -c "psql -d dangernoodle" <<'EOF'
GRANT CONNECT ON DATABASE dangernoodle TO dangernoodle_ro;
GRANT USAGE ON SCHEMA public TO dangernoodle_ro;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dangernoodle_ro;
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO dangernoodle_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE dangernoodle IN SCHEMA public
    GRANT SELECT ON TABLES TO dangernoodle_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE dangernoodle IN SCHEMA public
    GRANT SELECT ON SEQUENCES TO dangernoodle_ro;
REVOKE SELECT ON secret_values FROM dangernoodle_ro;
EOF
```

- Default privileges :: The daemon makes tables as it runs, through
  migrations and inventory tables, see
  [Inventory](inventory.md). Without the `ALTER DEFAULT PRIVILEGES`
  lines those are not readable. They must say `FOR ROLE dangernoodle`,
  the role making the tables.
- `secret_values` :: Already encrypted, see [Secrets](secrets.md), but
  Grafana has no need for them. `registration_keys` and `user_keys` may
  deserve the same, depending on who can see Grafana.
- `pg_read_all_data` :: On PostgreSQL 14 and newer, granting this does
  much the same in one line, but for every database in the cluster.

If Grafana runs on another host, allow the role in `pg_hba.conf` and
reload PostgreSQL.

```
host  dangernoodle  dangernoodle_ro  192.0.2.10/32  scram-sha-256
```

## The Data Source

In Grafana, under Connections, Data sources, add a PostgreSQL one.

- Host URL :: The database host and port, such as `db.example.org:5432`.
- Database name :: `dangernoodle`.
- Username, Password :: `dangernoodle_ro` and its password.
- TLS/SSL Mode :: `require` or better across a network.
- Version :: The PostgreSQL version running.

## The Example Dashboard

Under Dashboards, New, Import, upload
[grafana/dashboard.json](grafana/dashboard.json), then pick the data
source above in the `Data source` drop down at the top.

It has a `Slug` drop down, all by default, that limits every panel
about instances to those slugs. The time range only affects the jobs
and tasks panels, the rest showing things as they are now.

### Instances

- Instance status :: Online, offline, never, and paused counts, as
  described in [Instances](instances.md#online-offline-and-never).
- Offline and never seen instances :: Those never seen first, then
  those silent longest, with their group and agent version.

### Sneck

- Instances alerting :: Those with a sneck check in warning, critical,
  or unknown, and those without.
- Check states :: Sneck checks across the fleet by state.
- Stale sneck reports :: Online instances whose sneck results are older
  than `sneck_stale`, which usually means sneck stopped running there.
- Failing checks :: Every check not ok, worst first, with its output.

See [Sneck and Compliance](sneck-and-compliance.md).

### SSL Certificates

These come from the `certificates` inventory type, see
[Inventory Types](inventory-types.md).

- Certificate expiry :: Certificates expired, expiring within 7 days,
  and within 30 days.
- Unreadable certificates :: Files a service names that are missing or
  hold no certificate.
- Certificates by expiry :: Every certificate, the soonest to expire
  first, so expired ones lead. `days_left` is red once expired, orange
  under 7, yellow under 30.

CA bundles are left out. Drop `NOT c.ca` from the queries to include
them.

### Jobs and Tasks

- Jobs in flight :: Pending and in progress jobs, and of those how
  many are halted or awaiting signatures.
- Task outcomes :: Finished tasks per hour by state.
- Recent jobs, problems first :: Jobs made in the time range, those
  with failed, errored, timed out, or lost tasks first.
- Failed tasks :: Tasks that failed, errored, timed out, or were lost,
  newest first.

See [Jobs](jobs.md) and [Output and Listing](jobs/output.md).

### Adjusting It

- `offline_after`, `sneck_stale` :: The queries use the defaults, 600
  and 90000 seconds. If [Configuration](configuration.md) sets others,
  change `600 seconds` and `90000 seconds` in the queries to match.
- `invarea_certificates` :: The certificate panels need that table,
  which `dangernoodle migrate` makes, the daemon running it at start.
  `dangernoodle inventory tables` shows it as `created` once it exists.
- Older Grafana :: The data source drop down looks for
  `grafana-postgresql-datasource`, PostgreSQL's plugin ID from Grafana
  10.3 on. For older ones, replace it with `postgres` throughout the
  file.

## Writing Your Own Panels

Everything is in the `public` schema. The tables most worth knowing:

- `instances` :: One row per instance. `lastseen` is the last poll,
  null if never, and `slug_id` and `group_id` join to `slugs` and
  `groups`.
- `sneck_status` :: One row per instance, the latest sneck counts and
  `alert`, with `received_at` when they came in.
- `sneck_checks` :: One row per check per instance, its `state`,
  `output`, and `last_seen`.
- `jobs`, `tasks` :: A job and one task per instance it went to. A job
  keeps counts of its tasks by state, such as `ok_tasks` and
  `failed_tasks`.
- `invarea_SECTION` :: One table per inventory section, a column per
  field, such as `invarea_certificates`.

Some things to keep in mind:

- `present` :: Rows of checks and inventory are kept when they go away,
  `present` false and `removed_at` set. Filter on `present` for what is
  there now.
- States :: `state` columns are enums, `check_state`, `job_state`, and
  `task_state`. `enum_range(NULL::check_state)` lists them in order,
  which sorts by severity.
- Times :: All are `timestamptz`. Grafana's `$__timeFilter` and
  `$__timeGroupAlias` macros work on them as they are.

For example, online and offline instances per slug, for a bar chart:

```
SELECT s.name AS slug,
  count(*) FILTER (WHERE i.lastseen >= now() - interval '600 seconds') AS online,
  count(*) FILTER (WHERE i.lastseen IS NULL
                      OR i.lastseen < now() - interval '600 seconds') AS offline
FROM instances i
JOIN slugs s ON s.id = i.slug_id
GROUP BY s.name
ORDER BY s.name
```
