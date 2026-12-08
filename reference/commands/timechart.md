---
description: "Sum up rows in fixed time buckets with the StrikeQL timechart command, for charts over time."
tags: [StrikeQL, Commands, timechart]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# timechart

`timechart` puts rows into time buckets of a fixed size by their time, computes aggregates for each bucket, and returns one row per bucket in time order. With `BY`, each value of the split field gets its own column. Charts over time on dashboards use it.

## Syntax

{% code title="Syntax | the timechart command" %}
```strikeql
| timechart [span=<duration>] <aggregate> [AS <name>] [, ...] [BY <field>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `span=` | No | `60`, one minute | The size of each bucket: a number of seconds above 0, or a number with `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`. Months and years are refused. |
| `<aggregate>` | Yes | | Any [aggregate function](../functions/aggregate.md) except those you define with `defagg` |
| `AS <name>` | No | The call | The name of the aggregate's column |
| `BY <field>` | No | | One field to split by. A second field is refused. |

## Output

| Case | Columns |
| --- | --- |
| No `BY` | `_time`, then one column for each aggregate |
| `BY` and one aggregate | `_time`, then one column for each split value |
| `BY` and several aggregates | `_time`, then `<value>:<aggregate name>` for each pair |

* `_time` is the start of the bucket, in UTC. Buckets line up with whole spans counted from 1 January 1970.
* Split columns are sorted by name. A null split value is named `(null)`, and empty text `(empty)`.
* A bucket with no rows for a split value has an empty cell.
* The time comes from `@timestamp` on Atlas Indexes.

## Limits

The result can have at most 256 columns. More is refused as over a limit.

## Examples

{% code title="Windows Data View | events per hour by channel" %}
```strikeql
winlog.channel IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by winlog.channel
```
{% endcode %}

{% code title="Metrics Data View | average CPU per Node every 15 minutes" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| timechart span=15m avg(host.cpu_percent) by instance
```
{% endcode %}

{% code title="Metrics Data View | records taken in and the slowest query, per hour" %}
```strikeql
data_stream = "polarstrike.indexer.metrics"
| timechart span=1h increase(ingest.records_total) AS records, max(query.duration_max_ms) AS slowest_query_ms
```
{% endcode %}

## Next steps

* [chart](chart.md)
* [bin](bin.md)
* [Time ranges](../syntax/time-ranges.md)
* [Write queries for dashboards and reports](../../guides/dashboards-and-reports.md)
