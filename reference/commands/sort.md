---
description: "Put rows in order by one or more columns, and choose where empty values go, with the StrikeQL sort command."
tags: [StrikeQL, Commands, sort]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# sort

`sort` puts the rows in order by one or more keys. Each key has a direction, and you can choose where its empty values go.

## Syntax

{% code title="Syntax | the sort command" %}
```strikeql
| sort [+|-]<field> [ASC|DESC] [NULLS_FIRST|NULLS_LAST] [, ...]
```
{% endcode %}

## Arguments

| Part | Default | What it does |
| --- | --- | --- |
| `<field>` | | A key to sort by. Separate keys with commas or spaces. A key listed twice is refused. |
| `-` before the field, or `DESC` after it | Up | Sorts down, largest first. Use the sign or the word, not both. |
| `+` before the field, or `ASC` after it | Up | Sorts up, smallest first |
| `NULLS_FIRST`, `NULLS_LAST` | See below | Where empty values of this key go |

A word such as `DESC` before any field, or used twice for one key, is refused.

## How rows are ordered

* Numbers compare by value, times by moment, and text character by character.
* Without `NULLS_FIRST` or `NULLS_LAST`, empty values come last when sorting up and first when sorting down.
* Rows with equal keys keep the order they had.

## Examples

{% code title="Windows Data View | the busiest channels first" %}
```strikeql
*
| stats count AS events by winlog.channel
| sort -events
| head 10
```
{% endcode %}

{% code title="Windows Data View | several keys, with empty values last" %}
```strikeql
winlog.channel = "Application"
| stats count AS events by device.hostname, application.name
| sort device.hostname ASC, events DESC NULLS_LAST
```
{% endcode %}

## Next steps

* [head and tail](head-and-tail.md)
* [Data types](../data-types.md#null)
* [dedup](dedup.md)
