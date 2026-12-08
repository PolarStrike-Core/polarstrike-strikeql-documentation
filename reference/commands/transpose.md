---
description: "Turn rows into columns with the StrikeQL transpose command."
tags: [StrikeQL, Commands, transpose]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# transpose

`transpose` turns the first rows into columns. Each column of the input becomes a row.

## Syntax

{% code title="Syntax | the transpose command" %}
```strikeql
| transpose [<limit>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `<limit>` | No | `5` | How many rows become columns |

## Output

A `column` column with the names of the input columns, then one column for each row, named `row 1`, `row 2` and so on.

## Examples

{% code title="Windows Data View | a one-row summary, shown top to bottom" %}
```strikeql
winlog.channel = "System"
| stats count AS events, dc(winlog.event_id) AS event_ids, dc(metadata.product.name) AS providers, dc(device.hostname) AS hosts
| transpose
```
{% endcode %}

{% code title="Windows Data View | the three busiest channels side by side" %}
```strikeql
*
| stats count AS events, dc(winlog.event_id) AS event_ids, dc(metadata.product.name) AS providers by winlog.channel
| sort -events
| transpose 3
```
{% endcode %}

## Next steps

* [untable and xyseries](untable-and-xyseries.md)
* [fields and table](fields.md)
