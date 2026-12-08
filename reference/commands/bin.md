---
description: "Round numbers and times down to a step with the StrikeQL bin command, to group them before stats."
tags: [StrikeQL, Commands, bin, bucket]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# bin

`bin`, also written `bucket`, rounds a field down to a whole number of steps and writes the result to the same field or to a new one. Use it to group numbers or times before `stats`.

## Syntax

{% code title="Syntax | the bin command" %}
```strikeql
| bin <field> [span=<span>] [AS <output>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `<field>` | Yes | | One number, time or duration field |
| `span=` | No | `1` | The step: a number above 0, or a duration with `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w` |
| `AS <output>` | No | The field itself | The column to write |

## How it works

* A number becomes `floor(value / span) * span`.
* A time becomes the start of its step, in UTC. Steps line up with whole spans counted from 1 January 1970.
* A row whose value is not a number or a time is left as it is.

## Examples

{% code title="Windows Data View | in how many 5-minute slots the start type of each service changed" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND winlog.event_id = 7040
| bin @timestamp span=5m AS slot
| stats count AS changes, dc(slot) AS active_slots by winlog.event_data.param1
| sort -active_slots
| head 10
```
{% endcode %}

{% code title="Metrics Data View | how often memory use falls in each 5 percent band" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| bin host.memory_percent span=5 AS memory_band
| stats count by memory_band
| sort memory_band
```
{% endcode %}

## Next steps

* [timechart](timechart.md)
* [stats](stats.md)
* [Time ranges](../syntax/time-ranges.md)
