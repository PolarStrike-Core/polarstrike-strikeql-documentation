---
description: "Sum up rows into groups with the StrikeQL stats command: counts, totals, percentiles and lists per group."
tags: [StrikeQL, Commands, stats]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# stats

`stats` turns the rows into one row for each group, and computes aggregates for each group. Without `BY` it returns one row for all the rows.

## Syntax

{% code title="Syntax | the stats command" %}
```strikeql
| stats <aggregate> [AS <name>] [, <aggregate> [AS <name>] ...] [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<aggregate>` | Yes, one or more | An aggregate such as `count`, `dc(device.hostname)` or `perc95(host.cpu_percent)`, or one you defined with `defagg`. See [Aggregate functions](../functions/aggregate.md). |
| `AS <name>` | No | The name of the result column. Without it, the column is named after the call, such as `dc(device.hostname)`. |
| `BY <fields>` | No | The fields to group by, separated by commas or spaces |

## Output

One row for each different set of `BY` values, with the `BY` columns first and then one column for each aggregate. Group values keep their type: the text `"7040"`, the number `7040`, `true` and null make four different groups. Rows without a `BY` field make one group whose value is null. The groups come in no set order, so add `sort` when order matters.

## Rules

* An aggregate takes a field, not a calculation. `sum(round(host.cpu_percent))` is refused. Compute the value with `eval` first.
* A scalar function in place of an aggregate is refused, and so is an unknown aggregate.
* `BY` comes after all the aggregates.
* Aggregates you define with `defagg` work only in `stats`.
* Each Indexer computes its part of `count`, `sum`, `min`, `max`, `avg`, `dc`, `estdc`, `estperc` and the variances, and the parts are combined. That keeps large searches fast.

## Examples

{% code title="Windows Data View | events per channel, with hosts and event IDs" %}
```strikeql
*
| stats count AS events, dc(device.hostname) AS host_count, dc(winlog.event_id) AS event_ids by winlog.channel
| sort -events
```
{% endcode %}

{% code title="Windows Data View | services that changed start type, with the programs that changed them" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| stats count AS changes, values(winlog.event_data.param2) AS from_type, values(winlog.event_data.param3) AS to_type by winlog.event_data.param1
| sort -changes
```
{% endcode %}

{% code title="Metrics Data View | memory use per Node" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| stats avg(host.memory_percent) AS avg_memory, perc95(host.memory_percent) AS p95_memory, max(host.memory_percent) AS max_memory by instance
| sort -p95_memory
```
{% endcode %}

## Next steps

* [Aggregate functions](../functions/aggregate.md)
* [eventstats](eventstats.md)
* [timechart](timechart.md)
* [defagg](defagg.md)
