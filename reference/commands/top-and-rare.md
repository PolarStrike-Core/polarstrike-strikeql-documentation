---
description: "Find the most and least common values of a field with top and rare, including counts and percentages."
tags: [StrikeQL, Commands, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# top and rare

`top` returns the most common values of a field and `rare` the least common, each with a count and a percentage. With `BY`, each group gets its own list.

## Syntax

{% code title="Syntax" %}
```strikeql
| top [<limit>] <field> [BY <field> [, <field> ...]]
| rare [<limit>] <field> [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `<limit>` | No | `10` | Rows per group, at least 1 |
| `<field>` | Yes | | The field to count |
| `BY <fields>` | No | | Grouping fields |

## Output

Columns: the `BY` fields, the counted field, `count` and `percent`.

* `count` is the number of rows with that value. Null and missing values are not counted.
* `percent` is `count` divided by the number of rows in the group, times 100. Rows without the field still count in the group total.
* `top` orders by count descending, `rare` by count ascending. Ties are ordered by value.
* Values keep their native type, so the string `"22"` and the integer `22` are separate values.

## Examples

{% code title="Windows Data View | top ten processes started from Sysmon" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1
| top 10 process.file.path
```
{% endcode %}

{% code title="Linux auditd Data View | the rarest executables per host" %}
```strikeql
audit.type = "SYSCALL" AND audit.syscall_name = "execve"
| rare 5 process.file.path by device.hostname
```
{% endcode %}

{% code title="Linux SSH authentication Data View | most targeted account names" %}
```strikeql
ssh.event = "failed" | top 20 actor.user.name
```
{% endcode %}

## Related

* [stats](stats.md)
* [chart](chart.md)
* [Aggregate functions](../functions/aggregate.md)
