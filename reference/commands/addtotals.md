---
description: "Add the total of the number columns of each row with the StrikeQL addtotals command."
tags: [StrikeQL, Commands, addtotals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# addtotals

`addtotals` adds up the number values of each row and writes the total to a new column.

## Syntax

{% code title="Syntax | the addtotals command" %}
```strikeql
| addtotals [<output>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `<output>` | No | `Total` | The name of the total column. At most one. |

## How it works

* Every column except the total column is added when its value is a number. Text is skipped, even text that looks like a number.
* When every value is a whole number, the total is an exact whole number.
* A row with no number value gets an empty total.

## Examples

{% code title="Windows Data View | events per hour across the three main channels" %}
```strikeql
winlog.channel IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by winlog.channel
| fillnull value=0
| addtotals all_channels
```
{% endcode %}

{% code title="Metrics Data View | buffered and dropped Telemetry together, per Node" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| stats max(pipeline.telemetry_buffered) AS buffered, max(pipeline.telemetry_dropped) AS dropped by instance
| addtotals not_delivered
```
{% endcode %}

## Next steps

* [foreach](foreach.md)
* [timechart](timechart.md)
* [chart](chart.md)
