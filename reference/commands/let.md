---
description: "Define your own function for the rest of a query with the StrikeQL let command."
tags: [StrikeQL, Commands, let]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# let

`let` defines your own function for the rest of the query. Before the query runs, a later call such as `level_name(winlog.level)` is replaced by the body of the function, with the arguments put in place of the parameters. `let` itself changes no rows.

## Syntax

{% code title="Syntax | the let command" %}
```strikeql
| let <name>(<parameter>[, <parameter> ...]) = <expression>
```
{% endcode %}

## Rules

* The name and the parameters start with a letter or `_`, and then use letters, digits and `_`. Names ignore letter case.
* The name cannot be the name of a built-in function.
* Each parameter name is used once.
* The body can use only its parameters, values and functions. Any other field name is refused.
* A name is defined once in a query.
* A call passes exactly as many arguments as the definition has parameters.
* The definition comes before the stages that call it.

## Examples

{% code title="Windows Data View | name the levels once and use the function twice" %}
```strikeql
winlog.channel IN ("System", "Application")
| let level_name(l) = case(l == "1", "Critical", l == "2", "Error", l == "3", "Warning", default = "Information")
| eval level = level_name(winlog.level)
| stats count by winlog.channel, level
```
{% endcode %}

{% code title="Metrics Data View | a percentage helper" %}
```strikeql
data_stream = "polarstrike.node.metrics" AND host.disk_total_bytes > 0
| let percent(part, whole) = round(100 * part / whole, 1)
| eval disk_used = percent(host.disk_bytes, host.disk_total_bytes)
| stats latest(disk_used) AS disk_used by instance
```
{% endcode %}

## Next steps

* [defagg](defagg.md)
* [defpipe](defpipe.md)
* [Expressions](../syntax/expressions.md)
