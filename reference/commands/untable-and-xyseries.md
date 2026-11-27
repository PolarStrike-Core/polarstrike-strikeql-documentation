---
description: "Unpivot a wide table into row, name and value triples with untable, and pivot triples back into a matrix with xyseries."
tags: [StrikeQL, Commands, Reshaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# untable and xyseries

`untable` turns a wide table into a long one: one row per non-null cell, as `(row, name, value)` triples. `xyseries` does the reverse: it pivots triples into a matrix. The two commands are inverses.

## Syntax

{% code title="Syntax" %}
```strikeql
| untable <row field> <name field> <value field>
| xyseries <row field> <column field> <value field>
```
{% endcode %}

## Arguments

Both commands take exactly three field names; any other number is an error.

| Command | Argument 1 | Argument 2 | Argument 3 |
| --- | --- | --- | --- |
| `untable` | Existing column that identifies each row, kept as is | New column that receives the old column names | New column that receives the cell values |
| `xyseries` | Column whose values become rows | Column whose values become column names | Column whose values fill the cells |

## Behavior

* `untable` skips null cells, so a sparse `timechart` result unpivots cleanly.
* `xyseries` keeps rows in first-seen order and sorts the new columns by label. Two input rows with the same row and column values are an error: aggregate them first.
* `xyseries` produces at most 256 columns (`SQL5002`).
* Execution profile: global coordinator stage.

## Examples

{% code title="Windows Data View | long form of an hourly per-host timechart" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| timechart span=1h count by device.hostname
| untable _time host failures
| where failures > 0
```
{% endcode %}

{% code title="Linux sudo Data View | matrix of users by sudo event" %}
```strikeql
sudo.event IN ("elevate", "auth_failure", "denied")
| stats count AS events by actor.user.name, sudo.event
| xyseries actor.user.name sudo.event events
```
{% endcode %}

## Related

* [timechart](timechart.md)
* [chart](chart.md)
* [transpose](transpose.md)
