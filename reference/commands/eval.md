---
description: "Compute new columns, or change existing ones, from expressions with the StrikeQL eval command."
tags: [StrikeQL, Commands, eval]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# eval

`eval` computes one or more columns from expressions. Each assignment writes its result to the named column, and creates the column or replaces it.

## Syntax

{% code title="Syntax | the eval command" %}
```strikeql
| eval <field> = <expression> [, <field> = <expression> ...]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<field>` | Yes | The column to write. A dotted path or a name in single quotes is allowed. |
| `<expression>` | Yes | Any [expression](../syntax/expressions.md) |

## How it works

* Separate assignments with commas. Commas inside a function call belong to the call.
* Assignments run from left to right, so a later one can use a column an earlier one created.
* An assignment without `=`, without a column or without an expression is refused.

## Examples

{% code title="Windows Data View | name the level of each Application event" %}
```strikeql
winlog.channel = "Application"
| eval level_name = case(winlog.level == "2", "Error", winlog.level == "3", "Warning", default = "Information")
| stats count by level_name, metadata.product.name
| sort -count
```
{% endcode %}

{% code title="Windows Data View | several assignments in one stage" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| eval service = winlog.event_data.param1, disabled = if(winlog.event_data.param3 = "disabled", 1, 0), enabled = 1 - disabled
| stats sum(disabled) AS times_disabled, sum(enabled) AS other_changes by service
| sort -times_disabled
```
{% endcode %}

{% code title="Metrics Data View | free disk space per Node in gigabytes" %}
```strikeql
data_stream = "polarstrike.node.metrics" AND host.disk_total_bytes > 0
| eval free_gb = round((host.disk_total_bytes - host.disk_bytes) / 1073741824, 1)
| stats latest(free_gb) AS free_gb by instance
```
{% endcode %}

## Next steps

* [Expressions](../syntax/expressions.md)
* [Functions](../functions/README.md)
* [where](where.md)
* [foreach](foreach.md)
