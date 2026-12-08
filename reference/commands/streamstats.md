---
description: "Add running counts, sums and averages in row order with the StrikeQL streamstats command."
tags: [StrikeQL, Commands, streamstats]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# streamstats

`streamstats` walks the rows in their current order and adds running aggregates to each row. With `BY`, each group keeps its own running values. Sort the rows first, so that "running" follows the order you mean.

## Syntax

{% code title="Syntax | the streamstats command" %}
```strikeql
| streamstats [window=<n>] [current=<bool>] <aggregate> [AS <name>] [, ...] [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `window=` | No | `0` | How many earlier rows of the group to include. `0` means every earlier row. |
| `current=` | No | `true` | `false` leaves the row itself out of its own aggregate. Takes `true`, `false`, `t`, `f`, `1`, `0`, `yes` or `no`. |
| `<aggregate>` | Yes | | Any [aggregate function](../functions/aggregate.md) except those you define with `defagg` |
| `AS <name>` | No | The call | The name of the result column |
| `BY <fields>` | No | | The fields to group by |

Each option can appear once.

## Output

The same rows in the same order, each with one more column for each aggregate. A value that `streamstats` adds is never used by another aggregate in the same stage.

## Limits

One `streamstats` stage can make at most 16,777,216 calculations, which is the rows times the window size. More is refused as over a limit.

## Examples

{% code title="Windows Data View | number each service change in time order" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| sort @timestamp
| streamstats count AS change_number by winlog.event_data.param1
| fields @timestamp, winlog.event_data.param1, winlog.event_data.param3, change_number
```
{% endcode %}

{% code title="Metrics Data View | CPU readings above the average of the five before them" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| sort @timestamp
| streamstats window=5 current=false avg(host.cpu_percent) AS previous_five by instance
| where host.cpu_percent > previous_five * 2
| fields @timestamp, instance, host.cpu_percent, previous_five
```
{% endcode %}

## Next steps

* [eventstats](eventstats.md)
* [delta and autoregress](delta-and-autoregress.md)
* [trendline](trendline.md)
