---
description: "Keep the first or last rows of a result with the StrikeQL head and tail commands."
tags: [StrikeQL, Commands, head, tail, limit]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# head and tail

`head` keeps the first rows and `tail` keeps the last rows, in their current order. `limit` is another name for `head`.

## Syntax

{% code title="Syntax | the head and tail commands" %}
```strikeql
| head <n>
| tail <n>
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<n>` | Yes | How many rows to keep: one whole number, 0 or more. Anything else is refused. |

## How it works

Both depend on the order of the rows they receive. Put `sort` before them to get the same result every time.

## Examples

{% code title="Windows Data View | the ten Application providers with the most errors" %}
```strikeql
winlog.channel = "Application" AND winlog.level = 2
| stats count AS errors by metadata.product.name
| sort -errors
| head 10
```
{% endcode %}

{% code title="Audit Data View | the 50 newest audit events" %}
```strikeql
*
| sort -@timestamp
| limit 50
| fields @timestamp, event.action, event.outcome
```
{% endcode %}

{% code title="Windows Data View | the five oldest PowerShell engine starts in the time range" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id = 400
| sort -@timestamp
| tail 5
```
{% endcode %}

## Next steps

* [sort](sort.md)
* [dedup](dedup.md)
