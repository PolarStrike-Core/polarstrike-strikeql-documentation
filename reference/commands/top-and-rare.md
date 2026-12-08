---
description: "List the most and least common values of a field, with counts and shares, with the StrikeQL top and rare commands."
tags: [StrikeQL, Commands, top, rare]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# top and rare

`top` returns the most common values of a field, and `rare` the least common, each with a count and a share. With `BY`, each group gets its own list.

## Syntax

{% code title="Syntax | the top and rare commands" %}
```strikeql
| top [<limit>] <field> [BY <field> [, <field> ...]]
| rare [<limit>] <field> [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `<limit>` | No | `10` | How many rows for each group, at least 1 |
| `<field>` | Yes | | The field to count |
| `BY <fields>` | No | | The fields to group by |

## Output

The columns are the `BY` fields, the counted field, `count` and `percent`.

* `count` is the number of rows with that value. Null and missing values are not counted.
* `percent` is `count` divided by the rows in the group, times 100. Rows without the field still count in the group's total.
* `top` puts the highest count first, and `rare` the lowest. Equal counts are ordered by value.
* Values keep their type, so the text `"22"` and the number `22` are two values.

## Examples

{% code title="Windows Data View | the ten most common System event IDs" %}
```strikeql
winlog.channel = "System"
| top 10 winlog.event_id
```
{% endcode %}

{% code title="Windows Data View | the rarest Application providers on each host" %}
```strikeql
winlog.channel = "Application"
| rare 5 metadata.product.name by device.hostname
```
{% endcode %}

{% code title="Windows Data View | the services whose start type changes most often" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND winlog.event_id = 7040
| top 20 winlog.event_data.param1
```
{% endcode %}

## Next steps

* [stats](stats.md)
* [chart](chart.md)
* [Aggregate functions](../functions/aggregate.md)
