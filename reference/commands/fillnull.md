---
description: "Replace null and missing values with a typed value in named columns or in every column with fillnull."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# fillnull

`fillnull` replaces null and missing values. With no fields listed, it fills every visible column.

## Syntax

{% code title="Syntax" %}
```strikeql
| fillnull [value=<literal>] [<field> ...]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `value=` | No | `0` | The replacement. A quoted value is a string; unquoted `true`, `false`, `null` and numbers keep their type. May appear once. |
| `<field>` | No | every visible column | Columns to fill. Any other `name=value` option is an error. |

## Examples

{% code title="Windows Data View | zero for hosts with no failures in a timechart" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| timechart span=1h count by device.hostname
| fillnull value=0
```
{% endcode %}

{% code title="Linux SSH authentication Data View | label missing authentication methods" %}
```strikeql
ssh.event IN ("accepted", "failed")
| fillnull value="unknown" auth_method
| stats count by auth_method, ssh.event
```
{% endcode %}

## Related

* [Data types](../data-types.md#null)
* [Conditional functions](../functions/conditional.md)
* [timechart](timechart.md)
