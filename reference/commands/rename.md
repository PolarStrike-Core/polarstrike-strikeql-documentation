---
description: "Give columns new names with the StrikeQL rename command."
tags: [StrikeQL, Commands, rename]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# rename

`rename` moves the values of a column to a new name. The new column keeps the place of the old one.

## Syntax

{% code title="Syntax | the rename command" %}
```strikeql
| rename <source> AS <target> [, <source> AS <target> ...]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<source> AS <target>` | Yes, one or more | Pairs separated by commas. Both names are needed, and so is `AS`. |

## How it works

When `<source>` is not a column of the result, `<target>` is added as a new, empty column at the end.

## Examples

{% code title="Windows Data View | friendlier column names for a report" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| stats count AS changes by winlog.event_data.param1, winlog.event_data.param3
| rename winlog.event_data.param1 AS service, winlog.event_data.param3 AS new_start_type
```
{% endcode %}

{% code title="Metrics Data View | short names for a table panel" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| stats latest(host.cpu_percent) AS cpu, latest(host.memory_percent) AS memory by instance
| rename instance AS node
```
{% endcode %}

## Next steps

* [fields and table](fields.md)
* [eval](eval.md)
