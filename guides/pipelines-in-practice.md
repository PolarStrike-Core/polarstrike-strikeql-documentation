---
description: "Aggregate, rank, compute, chart and enrich Telemetry with StrikeQL pipeline commands, and place lookups where their columns exist."
tags: [StrikeQL, Pipelines, Lookups]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Build tables and charts with pipelines

A pipeline is a filter followed by commands separated by `|`. Each command receives the rows of the stage before it and passes its own rows on. This page builds the tables and charts that the Windows pack dashboards use, and shows where lookups must go so that their columns exist when you need them.

## Before you begin

* Access to Atlas **Discover** and the `discover:read` permission. See the [Atlas documentation](/docs/atlas) and the [Platform documentation](/docs/platform).
* The Windows pack installed, with data in the `windows` Index and the **Windows** Data View selected. See the [Atlas documentation](/docs/atlas).
* A filter that selects the records you want. See [Filter records with search patterns](search-patterns.md).

## Count and group with stats

`stats` replaces the rows with one row per group. Name each result with `AS`.

{% code title="Windows Data View | failed logons per account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625 AND NOT actor.user.name = "*$"
| stats count AS failures, dc(src_endpoint.ip) AS sources by actor.user.name
| sort -failures
| head 10
```
{% endcode %}

The result has the columns `actor.user.name`, `failures` and `sources`, one row per account, at most 10 rows. Without `AS`, the column is named after the function, such as `count`.

## Rank values with top and rare

{% code title="Windows Data View | the ten most frequent Sysmon process images" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1
| top 10 process.file.path
```
{% endcode %}

`top` returns `process.file.path`, `count` and `percent`. `rare 10 process.parent_process.file.path` returns the least frequent values in the same shape, which is a quick way to find unusual parent processes.

## Compute columns and filter on them

`eval` adds a column per row. `where` keeps the rows for which an expression is true. A `where` after `stats` works as a threshold.

{% code title="Windows Data View | failure ratio by account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625) AND NOT actor.user.name = "*$" AND NOT logon_type_id IN (0, 5)
| eval failed = if(winlog.event_id = "4625", 1, 0)
| stats count AS attempts, sum(failed) AS failures, dc(src_endpoint.ip) AS sources by actor.user.name
| where failures > 0
| eval failure_pct = round(100 * failures / attempts, 1)
| sort -failures
| head 25
```
{% endcode %}

This is the **Failure ratio by account** panel of the **Windows | Authentication** dashboard. Each row shows an account's attempts, failures, distinct sources and failure percentage.

{% hint style="info" %}
Text comparisons in `eval` and `where` are exact and case-sensitive, unlike `=` in the filter. Use `lower(actor.user.name) = "administrator"` to ignore case, `like(actor.user.name, "adm-%")` for SQL wildcards and `match(actor.user.name, "^svc[-_]")` for a regular expression. Quoted `*` is not a wildcard in `where`.
{% endhint %}

## Chart over time

`timechart` buckets records by the primary time field, `@timestamp` on Atlas Indexes, and creates one column per value of its `by` field.

{% code title="Windows Data View | Defender detections per hour by severity" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Defender/Operational" AND winlog.event_id IN (1006, 1015, 1116)
| timechart span=1h count by threat.severity
```
{% endcode %}

The result has a `_time` column and one column per `threat.severity` value. `timechart` accepts one `by` field. To group time by two fields, bucket with `bin` and group with `stats`:

{% code title="Windows Data View | failed logons per hour and host" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| bin @timestamp span=1h AS hour
| stats count AS failures by hour, device.hostname
```
{% endcode %}

## Shape the table

| Command | Use it to | Example |
| --- | --- | --- |
| `table`, `fields` | Keep only the named columns, in order; `fields - a, b` removes columns | `table @timestamp, device.hostname, actor.user.name` |
| `rename` | Give a column a readable name | `rename actor.user.name AS account` |
| `sort` | Order rows; `-` for descending, `NULLS_LAST` to move empty values down | `sort -failures NULLS_LAST` |
| `head`, `tail` | Keep the first or last N rows | `head 25` |
| `dedup` | Keep the first row for each combination of values | `dedup actor.user.name, src_endpoint.ip` |
| `fillnull` | Replace empty values | `fillnull value=0 failures` |

{% code title="Windows Data View | latest Remote Desktop logons as a table" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND logon_type_id IN (10, 12)
| table @timestamp, device.hostname, actor.user.name, src_endpoint.ip
| sort -@timestamp
| head 50
```
{% endcode %}

## Compare each group with the whole

`eventstats` adds group-wide aggregates to every row without collapsing them. The ML detector pack uses this to flag outliers.

{% code title="Windows Data View | hosts with an unusual number of successful logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| stats count AS logons by device.hostname
| eventstats avg(logons) AS mean, stdev(logons) AS spread
| where logons > mean + 3 * spread
| sort -logons
```
{% endcode %}

Each remaining row is a host whose logon count is more than three standard deviations above the mean of all hosts.

## Enrich rows with lookups

A lookup table adds columns to rows whose field value matches the table's key column. The Windows pack installs four tables:

| Table | Key | Columns it adds | Applied |
| --- | --- | --- | --- |
| `windows_event_codes` | `winlog.event_key` | `event_name`, `event_category`, `event_log`, `event_outcome` | Automatically |
| `windows_logon_types` | `logon_type_id` | `logon_type` | Automatically |
| `windows_kerberos_encryption_types` | `winlog.event_data.TicketEncryptionType` | `kerberos_encryption`, `kerberos_encryption_strength` | Automatically |
| `windows_logon_failure_codes` | `code` | `failure_reason` | With the `lookup` command |

### Explicit lookups

`lookup <table> <field>` matches `<field>` against the table's key column. Add `OUTPUT` to choose the columns.

{% code title="Windows Data View | why logons fail" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| eval reason_code = if(winlog.event_data.SubStatus = "0x0", winlog.event_data.Status, winlog.event_data.SubStatus)
| stats count AS failures, dc(actor.user.name) AS accounts by reason_code
| lookup windows_logon_failure_codes reason_code
| sort -failures
```
{% endcode %}

Each row gains `failure_reason`, such as `Wrong password` for `0xc000006a`.

### A lookup column exists only after its lookup stage

A column that a lookup adds does not exist in the stages before the lookup. This query returns no rows, because `where` runs before `failure_reason` exists:

{% code title="Wrong order | where runs before the lookup" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| eval reason_code = if(winlog.event_data.SubStatus = "0x0", winlog.event_data.Status, winlog.event_data.SubStatus)
| stats count AS failures by reason_code
| where failure_reason = "Wrong password"
| lookup windows_logon_failure_codes reason_code
```
{% endcode %}

Move the `lookup` before the `where`:

{% code title="Right order | the lookup runs first" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| eval reason_code = if(winlog.event_data.SubStatus = "0x0", winlog.event_data.Status, winlog.event_data.SubStatus)
| stats count AS failures by reason_code
| lookup windows_logon_failure_codes reason_code
| where failure_reason = "Wrong password"
```
{% endcode %}

### Automatic lookups

An automatic lookup runs as an invisible first command of every pipeline on its Index. Its columns exist from the first `|` on, but not in the filter. On the `windows` Index:

{% code title="Windows Data View | Security events by event name" %}
```strikeql
winlog.channel = "Security"
| stats count AS events by winlog.event_id, event_name
| sort -events
| head 20
```
{% endcode %}

The result names each event ID, such as `Failed logon` for `4625`. A filter such as `event_name = "Failed logon"` before the first `|` matches nothing, because the enrichment has not run yet. Filter on it in a pipeline stage instead: `winlog.channel = "Security" | where event_name = "Failed logon"`.

Automatic lookups apply only to pipelines:

* The **Documents** tab of a plain search never shows lookup columns.
* A dashboard **Custom visualization** panel takes a filter and runs as an aggregation, so its buckets cannot use lookup columns. Use a **StrikeQL pipeline** panel for them. See [Write queries for dashboards and reports](dashboards-and-reports.md).

## How Discover draws a pipeline result

**Visualization** picks a chart from the shape of the result. **Statistics** always shows the table.

| Result shape | Chart |
| --- | --- |
| A `_time` column and at least one number column | Line |
| One row with one number and no text column | Single value |
| One text column and one number column, at most 12 rows | Donut |
| One text column and number columns otherwise | Bar |
| Any other shape | Table only |

An interactive pipeline returns at most 1,000 output rows. When a result reaches that limit, Discover says so. Add `sort` and `head` to choose which rows you see.

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Write queries for dashboards and reports](dashboards-and-reports.md)
* [lookup](../reference/commands/lookup.md)
* [stats](../reference/commands/stats.md)
* [Keep queries fast](performance.md)
