---
description: "Run the same eval on every column whose name matches a pattern with the StrikeQL foreach command."
tags: [StrikeQL, Commands, foreach]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# foreach

`foreach` runs one `eval` for each column whose name matches a pattern. In the `eval`, `<<FIELD>>` stands for the name of the column. Use it after `chart` or `timechart`, where the column names come from the data.

## Syntax

{% code title="Syntax | the foreach command" %}
```strikeql
| foreach <pattern> [, <pattern> ...] [ eval <assignments that use <<FIELD>>> ]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<pattern>` | Yes, at least one | A column name, where `*` matches any characters. Separate patterns with commas or spaces. A pattern in single quotes is one exact column name. |
| `[ eval ... ]` | Yes | The `eval` in square brackets. Nothing can follow the closing bracket. |

## How it works

* `<<FIELD>>` becomes the column name in single quotes, so names with spaces, dots or other characters work.
* The `eval` is checked when you write the query. Anything other than `eval` is refused, so no other command can run once per column.

## Examples

{% code title="Windows Data View | the share of each level per channel, in percent" %}
```strikeql
winlog.channel IN ("System", "Application")
| chart count over winlog.channel by winlog.level
| fillnull value=0
| addtotals total
| foreach 2, 3, 4 [ eval <<FIELD>> = round(100 * <<FIELD>> / total, 1) ]
```
{% endcode %}

{% code title="Metrics Data View | round every average" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| stats avg(host.cpu_percent) AS avg_cpu, avg(host.memory_percent) AS avg_memory by instance
| foreach avg_* [ eval <<FIELD>> = round(<<FIELD>>, 1) ]
```
{% endcode %}

## Next steps

* [eval](eval.md)
* [timechart](timechart.md)
* [addtotals](addtotals.md)
