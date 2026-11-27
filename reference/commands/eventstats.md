---
description: "Add group aggregates to every row with eventstats, keeping all rows and their order."
tags: [StrikeQL, Commands, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# eventstats

`eventstats` computes aggregates per group like `stats`, then writes each group's results onto every row of that group. No rows are removed and the row order is kept. Use it to compare each row with its group, such as a share of a total.

## Syntax

{% code title="Syntax" %}
```strikeql
| eventstats <aggregate> [AS <name>] [, ...] [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<aggregate>` | Yes | Any [aggregate function](../functions/aggregate.md). Compound `defagg` aggregates are not supported here. |
| `AS <name>` | No | Output column name; defaults to the call text |
| `BY <fields>` | No | Grouping fields; without `BY`, one group holds every row |

## Output

The input rows, each with one added column per aggregate. An existing column with the same name is overwritten.

## Examples

{% code title="Alerts Data View | share of alerts per Detection Rule (from Atlas Essentials)" %}
```strikeql
data_stream = "polarstrike.detection.alerts"
| stats count AS alerts by rule.name
| eventstats sum(alerts) AS all_alerts
| eval share_pct = round(100 * alerts / all_alerts, 1)
| sort -alerts
```
{% endcode %}

{% code title="Linux SSH authentication Data View | failures per source compared with the host average" %}
```strikeql
ssh.event = "failed"
| stats count AS failures by device.hostname, src_endpoint.ip
| eventstats avg(failures) AS host_avg by device.hostname
| where failures > host_avg * 5
```
{% endcode %}

## Related

* [stats](stats.md)
* [streamstats](streamstats.md)
* [Aggregate functions](../functions/aggregate.md)
