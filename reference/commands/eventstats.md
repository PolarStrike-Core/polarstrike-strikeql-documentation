---
description: "Add group totals and averages to every row with the StrikeQL eventstats command, without removing rows."
tags: [StrikeQL, Commands, eventstats]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# eventstats

`eventstats` computes aggregates for each group like `stats`, then writes the results of each group onto every row of that group. It removes no rows and keeps their order. Use it to compare each row with its group, for example as a share of a total.

## Syntax

{% code title="Syntax | the eventstats command" %}
```strikeql
| eventstats <aggregate> [AS <name>] [, ...] [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<aggregate>` | Yes | Any [aggregate function](../functions/aggregate.md). Aggregates you define with `defagg` do not work here. |
| `AS <name>` | No | The name of the result column. Without it, the column is named after the call. |
| `BY <fields>` | No | The fields to group by. Without `BY`, all rows form one group. |

## Output

The same rows, each with one more column for each aggregate. A column that already has that name is replaced.

## Examples

{% code title="Windows Data View | the share of each channel in all events" %}
```strikeql
*
| stats count AS events by winlog.channel
| eventstats sum(events) AS all_events
| eval share_percent = round(100 * events / all_events, 1)
| sort -events
```
{% endcode %}

{% code title="Metrics Data View | CPU readings well above the Node's own average" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| eventstats avg(host.cpu_percent) AS node_avg by instance
| where host.cpu_percent > node_avg * 2
| fields @timestamp, instance, host.cpu_percent, node_avg
```
{% endcode %}

## Next steps

* [stats](stats.md)
* [streamstats](streamstats.md)
* [Aggregate functions](../functions/aggregate.md)
