---
description: "Aggregate rows into fixed time buckets with timechart, optionally split into one column per value."
tags: [StrikeQL, Commands, Aggregation, Time]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# timechart

`timechart` buckets rows by their primary time field into fixed spans, computes aggregates per bucket, and returns one row per bucket in time order. With `BY`, it pivots each split value into its own column. Dashboard time-series panels use it.

## Syntax

{% code title="Syntax" %}
```strikeql
| timechart [span=<duration>] <aggregate> [AS <name>] [, ...] [BY <field>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `span=` | No | `60` (one minute) | Bucket width. A positive number of seconds, or a number with `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`. Calendar units are not allowed (`SQL1009`). |
| `<aggregate>` | Yes | | Any [aggregate function](../functions/aggregate.md) except `defagg` compound aggregates |
| `AS <name>` | No | call text | Output name of the aggregate |
| `BY <field>` | No | | One split field. A second field is an error. |

## Output

| Case | Columns |
| --- | --- |
| No `BY` | `_time`, then one column per aggregate |
| `BY` with one aggregate | `_time`, then one column per split value |
| `BY` with several aggregates | `_time`, then `<value>:<aggregate name>` for each pair |

* `_time` is the bucket start as an RFC 3339 UTC timestamp. Buckets are aligned to the Unix epoch.
* Split columns are sorted by their label. A null split value is labeled `(null)` and an empty string `(empty)`.
* A bucket that has no rows for a split value has a null cell.
* The time comes from the Index model's primary time field: `@timestamp` on Atlas Indexes.

## Limits

A pivot may produce at most 256 columns (`SQL5002`). The number of cells it visits (buckets times split values) has no fixed ceiling; it is charged to the Indexer's query memory.

## Examples

{% code title="Windows Data View | failed logons per hour by outcome (from the Windows authentication dashboard)" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625) AND NOT actor.user.name = "*$" AND NOT logon_type_id IN (0, 5)
| eval outcome = if(winlog.event_id = "4624", "Success", "Failure")
| timechart span=1h count by outcome
```
{% endcode %}

{% code title="Linux SSH authentication Data View | failed SSH logins per host every 15 minutes" %}
```strikeql
ssh.event = "failed" | timechart span=15m count by device.hostname
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | traffic volume and connections per 5 minutes" %}
```strikeql
asa.message_id IN (302014, 302016)
| timechart span=5m sum(traffic.bytes) AS bytes, count AS connections
```
{% endcode %}

## Related

* [chart](chart.md)
* [bin](bin.md)
* [Time ranges](../syntax/time-ranges.md)
* [Dashboards and reports](../../guides/dashboards-and-reports.md)
