---
description: "Count, rank, compute, chart and enrich records with StrikeQL pipelines in Discover, and put lookups where their columns exist."
tags: [StrikeQL, Pipelines, Lookups, Discover]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Build tables and charts with pipelines

A pipeline is a filter followed by commands, each after a `|`. Each command takes the rows of the stage before it and passes its own rows on. This page builds the tables and charts that the Windows pack dashboards use, in **Discover** with the **Windows** Data View.

| You want to | Read |
| --- | --- |
| Count records per group | [Count and group with stats](#count-and-group-with-stats) |
| Draw counts over time | [Chart over time](#chart-over-time) |
| Add names and meanings from a lookup table | [Enrich rows with lookups](#enrich-rows-with-lookups) |
| See the most common values as a chart | [Rank values with top and rare](#rank-values-with-top-and-rare) |
| Compute new columns, thresholds and outliers | [Compute columns and filter on them](#compute-columns-and-filter-on-them) |

## Count and group with stats

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-stats-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-stats.webp" alt="A stats pipeline in Discover with the Statistics view, the line that says how many rows the pipeline returned, and a table with one row for each kind of error report"></picture><figcaption><p>stats turns records into one row per group.</p></figcaption></figure>

{% code title="Windows Data View | the most frequent Windows error reports" %}
```strikeql
winlog.channel = "Application" AND metadata.product.name = "Windows Error Reporting" AND winlog.event_id = 1001
| stats count AS reports, latest(@timestamp) AS last_seen by winlog.event_data.EventName
| sort -reports
| head 10
```
{% endcode %}

1. **Statistics** shows the result as a table, with one column for each group field and each result.
2. **N output rows** says how many rows the pipeline returned. **Complete input coverage** says that every data shard answered.
3. Each row is one group: here one kind of report, with its count and the time of the latest one.

Name each result with `AS`. Without it, the column is named after the function, such as `count` or `latest(@timestamp)`. `stats` keeps only its results and its `by` fields: every other field is gone after it. See [stats](../reference/commands/stats.md) and [Aggregate functions](../reference/functions/aggregate.md).

### Shape the table

| Command | Use it to | Example |
| --- | --- | --- |
| `table`, `fields` | Keep the named columns, in order. `fields - a, b` removes columns. | `table @timestamp, device.hostname, winlog.event_id` |
| `rename` | Give a column a readable name | `rename winlog.event_data.EventName AS report` |
| `sort` | Order rows. `-` sorts from highest to lowest. | `sort -reports` |
| `head`, `tail` | Keep the first or last N rows | `head 10` |
| `dedup` | Keep the first row for each value | `dedup winlog.event_data.param1` |
| `fillnull` | Replace missing values | `fillnull value=0 reports` |

## Chart over time

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-timechart-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-timechart.webp" alt="A timechart pipeline in Discover drawn as a line chart with one series for each Windows log that received error events"></picture><figcaption><p>timechart counts per time bucket, with one series for each value of its by field.</p></figcaption></figure>

{% code title="Windows Data View | error events per hour, by Windows log" %}
```strikeql
winlog.level IN (1, 2)
| timechart span=1h count by winlog.channel
```
{% endcode %}

1. **Visualization** draws the result. A result with a `_time` column and number columns is drawn as lines.
2. Each series is one value of the `by` field, here one Windows log.
3. **Statistics** shows the same numbers as a table, with a `_time` column for the start of each hour.

The **Application errors over time** panel of the **Windows | Applications** dashboard uses the same shape, with `winlog.channel = "Application"` in the filter and `by metadata.product.name`. `timechart` counts by `@timestamp`, the time field of Atlas Indexes. It takes one `by` field. To count by time and two fields, bucket the time with `bin` and group with `stats`:

{% code title="Windows Data View | errors per hour, by log and provider" %}
```strikeql
winlog.channel IN ("System", "Application") AND winlog.level IN (1, 2)
| bin @timestamp span=1h AS hour
| stats count AS errors by hour, winlog.channel, metadata.product.name
```
{% endcode %}

A `by` field with hundreds of values gives hundreds of series. Use `timechart` for a few series, and `stats ... by` for many groups. See [timechart](../reference/commands/timechart.md).

## Enrich rows with lookups

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-lookup-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-lookup.webp" alt="A pipeline result in Discover where an event_name column, added by the automatic lookup of the Windows pack, names each System event ID"></picture><figcaption><p>The Windows pack names each event with an automatic lookup.</p></figcaption></figure>

{% code title="Windows Data View | System events with their names" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager"
| stats count AS events by winlog.event_id, event_name, event_outcome
| sort -events
```
{% endcode %}

1. **winlog.event_id** comes from the event.
2. **event_name** and **event_outcome** come from the `windows_event_codes` lookup table, which the Windows pack applies to every pipeline on the `windows` Index.

A lookup table adds columns to rows whose field value matches the table's key column. The Windows pack installs these tables:

| Table | Key | Columns it adds | Applied |
| --- | --- | --- | --- |
| `windows_event_codes` | `winlog.event_key` | `event_name`, `event_category`, `event_log`, `event_outcome` | Automatically |
| `windows_logon_types` | `logon_type_id` | `logon_type`, `logon_type_description` | Automatically, `logon_type` only |
| `windows_kerberos_encryption_types` | `winlog.event_data.TicketEncryptionType` | `kerberos_encryption`, `kerberos_encryption_strength` | Automatically |
| `windows_logon_failure_codes` | `code` | `failure_reason` | With the `lookup` command |
| `windows_laps_password_properties` | `property_key` | `laps_password_attribute` | With the `lookup` command |

### Automatic lookup columns

An automatic lookup runs before the first command of every pipeline on its Index. Its columns exist from the first `|` on, but not in the filter, and not in the **Documents** tab of a search without a pipeline. Filter on them in a stage:

{% code title="Windows Data View | events the Windows pack marks as failures" %}
```strikeql
winlog.channel = "System"
| where event_outcome = "failure"
| stats count AS failures by metadata.product.name, event_name
| sort -failures
```
{% endcode %}

`event_outcome = "failure"` before the first `|` matches nothing, because the lookup has not run yet.

### Add a lookup yourself

`lookup <table> <field>` matches the field against the table's key column. `OUTPUT` picks the columns to add, and `AS` renames them. You need it when the key is not in the row the automatic lookup sees, for example after `stats`, which keeps only its groups:

{% code title="Windows Data View | name the events after counting them" %}
```strikeql
winlog.channel = "System"
| stats count AS events by winlog.event_key
| lookup windows_event_codes winlog.event_key OUTPUT event_name AS name, event_category AS category
| where isnotnull(name)
| table name, category, events
| sort -events
```
{% endcode %}

A column that a lookup adds does not exist in the stages before the lookup. Put `where name = ...` after the `lookup` stage, never before it. See [lookup](../reference/commands/lookup.md).

## Rank values with top and rare

<figure><picture><source srcset="../.gitbook/assets/strikeql-pipelines-top-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-pipelines-top.webp" alt="A top pipeline in Discover drawn as a bar chart of the Windows components that write the most System events"></picture><figcaption><p>A ranking is drawn as bars, one for each value.</p></figcaption></figure>

{% code title="Windows Data View | the Windows components that write the most System events" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Microsoft-Windows-*"
| top 8 metadata.product.name
```
{% endcode %}

1. **Visualization** picks the chart from the shape of the result. `top` returns one text column and two number columns, `count` and `percent`, so the result is drawn as bars.
2. Each bar is one value, with its count and its share of the matching records.

`rare 8 metadata.product.name` returns the least frequent values in the same shape, a quick way to find unusual sources.

| Result shape | Chart |
| --- | --- |
| A `_time` column and at least one number column | Lines |
| One row with one number and no text column | One large number |
| One text column and one number column, 12 rows or fewer | Donut |
| One text column and number columns otherwise | Bars |
| Any other shape | The table only |

## Compute columns and filter on them

`eval` adds a column to each row. `where` keeps the rows for which an expression is true. A `where` after `stats` works as a threshold.

{% code title="Windows Data View | applications that crashed three times or more" %}
```strikeql
winlog.channel = "Application" AND metadata.product.name = "Application Error" AND winlog.event_id = 1000
| stats count AS crashes, values(application.faulting_module) AS modules by application.name
| where crashes >= 3
| sort -crashes
```
{% endcode %}

{% hint style="info" %}
After the first `|`, text comparisons are exact and case-sensitive, unlike `=` in the filter. Use `lower(field) = "value"` to ignore case, `like(field, "svc-%")` for SQL wildcards and `match(field, "^svc[-_]")` for a regular expression. A quoted `*` is not a wildcard in `where`.
{% endhint %}

`eventstats` adds group results to every row without collapsing them. This compares each hour with all hours:

{% code title="Windows Data View | hours with far more Application events than usual" %}
```strikeql
winlog.channel = "Application"
| bin @timestamp span=1h AS hour
| stats count AS events by hour
| eventstats avg(events) AS mean, stdev(events) AS spread
| where events > mean + 2 * spread
| sort -events
```
{% endcode %}

Each remaining row is an hour with more than two standard deviations above the mean. See [eventstats](../reference/commands/eventstats.md) and [Expressions](../reference/syntax/expressions.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The pipeline returned no output rows** | A stage, often `where`, removed every row | Remove stages from the end until rows come back |
| A column is empty after `stats` | `stats` keeps only its results and its `by` fields | Add the field to `by`, or aggregate it with `values()` or `latest()` |
| A lookup column is empty in `where` | The `where` runs before the lookup stage | Move the `lookup` stage before the `where` |
| **The final table reached the 1,000-row interactive limit.** | **Discover** returns at most 1,000 pipeline rows | Aggregate, or end with `sort` and `head` |

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Write queries for dashboards and reports](dashboards-and-reports.md)
* [Commands](../reference/commands/README.md)
* [Keep queries fast](performance.md)
