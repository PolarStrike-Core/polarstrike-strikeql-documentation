---
description: "Turn a wide table into rows of three with the StrikeQL untable command, or rows of three into a table with xyseries."
tags: [StrikeQL, Commands, untable, xyseries]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# untable and xyseries

`untable` turns a wide table into a long one: one row for each cell that has a value, as a row name, a column name and a value. `xyseries` does the opposite: it turns rows of three into a table. Each undoes the other.

## Syntax

{% code title="Syntax | the untable and xyseries commands" %}
```strikeql
| untable <row field> <name field> <value field>
| xyseries <row field> <column field> <value field>
```
{% endcode %}

## Arguments

Both commands take exactly three field names. Any other number is refused.

| Command | First | Second | Third |
| --- | --- | --- | --- |
| `untable` | A column that names each row, kept as it is | A new column that gets the old column names | A new column that gets the cell values |
| `xyseries` | The column whose values become rows | The column whose values become column names | The column whose values fill the cells |

## How it works

* `untable` skips empty cells, so a `timechart` with gaps turns into rows cleanly.
* `xyseries` keeps the rows in the order it first meets them, and sorts the new columns by name. Two rows with the same row and column values are refused, so sum them up first.
* `xyseries` makes at most 256 columns.

## Examples

{% code title="Windows Data View | an hourly timechart per channel, as one row per hour and channel" %}
```strikeql
winlog.channel IN ("System", "Application", "Windows PowerShell")
| timechart span=1h count by winlog.channel
| untable _time channel events
| where events > 0
```
{% endcode %}

{% code title="Windows Data View | a table of hosts by channel" %}
```strikeql
*
| stats count AS events by device.hostname, winlog.channel
| xyseries device.hostname winlog.channel events
```
{% endcode %}

## Next steps

* [timechart](timechart.md)
* [chart](chart.md)
* [transpose](transpose.md)
