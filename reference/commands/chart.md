---
description: "Sum up rows into a table of one field against another with the StrikeQL chart command."
tags: [StrikeQL, Commands, chart]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# chart

`chart` builds a table of one field against another, without time. Each value of the `OVER` field becomes a row. Each value of the optional `BY` field becomes a column.

## Syntax

{% code title="Syntax | the chart command" %}
```strikeql
| chart <aggregate> [AS <name>] [, ...] OVER <field> [BY <field>]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<aggregate>` | Yes | Any [aggregate function](../functions/aggregate.md) except those you define with `defagg` |
| `AS <name>` | No | The name of the aggregate's column |
| `OVER <field>` | Yes | One field for the rows. Leaving out `OVER` is refused. |
| `BY <field>` | No | At most one field for the columns |

Put `OVER` before `BY`. `BY` directly after the aggregates is refused.

## Output

The `OVER` field comes first. The other columns follow the same layout as in [timechart](timechart.md#output): one column for each aggregate without `BY`, one column for each split value with one aggregate, and `<value>:<aggregate name>` columns with several aggregates. Split columns are sorted by name, and missing cells are empty.

## Examples

{% code title="Windows Data View | event levels per channel" %}
```strikeql
winlog.channel IN ("System", "Application")
| chart count over winlog.channel by winlog.level
```
{% endcode %}

{% code title="Windows Data View | firewall events per event ID and host" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
| chart count AS events over winlog.event_id by device.hostname
```
{% endcode %}

## Next steps

* [timechart](timechart.md)
* [untable and xyseries](untable-and-xyseries.md)
* [stats](stats.md)
