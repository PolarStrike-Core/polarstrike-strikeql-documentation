---
description: "Keep only the first rows for each key with the StrikeQL dedup command."
tags: [StrikeQL, Commands, dedup]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# dedup

`dedup` keeps the first rows for each different set of key values, and drops the rest. The rows it keeps stay in their order.

## Syntax

{% code title="Syntax | the dedup command" %}
```strikeql
| dedup <field> [, <field> ...] [KEEP <n>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `<field>` | Yes | | The key fields, separated by commas or spaces. A field listed twice is refused. |
| `KEEP <n>` | No | `1` | How many rows to keep for each key, at least 1 |

## How it works

Keys compare with their types, so the text `"7040"` and the number `7040` are different keys. A missing value is a key of its own.

## Examples

{% code title="Windows Data View | the latest start type change of each service" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| sort -@timestamp
| dedup winlog.event_data.param1
| fields @timestamp, device.hostname, winlog.event_data.param1, winlog.event_data.param2, winlog.event_data.param3
```
{% endcode %}

{% code title="Metrics Data View | the three newest readings of each Node" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| sort -@timestamp
| dedup instance KEEP 3
| fields @timestamp, instance, host.cpu_percent, host.memory_percent
```
{% endcode %}

## Next steps

* [sort](sort.md)
* [head and tail](head-and-tail.md)
* [stats](stats.md)
