---
description: "Keep only the rows where a condition is true with the StrikeQL where command."
tags: [StrikeQL, Commands, where]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# where

`where` works out a condition for each row and keeps the rows where it is true. Unlike the search terms of the first stage, it can compare two columns, call functions and test values that earlier stages computed.

## Syntax

{% code title="Syntax | the where command" %}
```strikeql
| where <condition>
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<condition>` | Yes | An [expression](../syntax/expressions.md) that gives true or false. A condition of another type is refused. |

## How it works

* A row stays only when the condition is true. False and null both drop the row.
* `where` uses expressions: `AND`, `OR`, `NOT`, `=`, `!=`, `<`, `>` and functions. The search operators `:`, `IN (...)`, `LIKE` and `=~` do not work here. Use `in()`, `like()` and `match()` instead.
* An expression compares types exactly. A text field such as `winlog.event_id` equals `"7040"`, not `7040`. See [Expressions](../syntax/expressions.md#comparison).
* Filter as much as you can in the first stage. The Indexers use the first stage to skip data before they read any row, while `where` runs on rows already read.

## Examples

{% code title="Windows Data View | channels with more than 1,000 events" %}
```strikeql
*
| stats count AS events, dc(winlog.event_id) AS event_ids by winlog.channel
| where events > 1000
| sort -events
```
{% endcode %}

{% code title="Windows Data View | Application errors without a program name" %}
```strikeql
winlog.channel = "Application" AND winlog.level = 2
| where isnull(application.name) AND winlog.event_id != "1000"
| stats count by metadata.product.name, winlog.event_id
```
{% endcode %}

{% code title="Windows Data View | script blocks that match a list of patterns" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
| where like(winlog.event_data.ScriptBlockText, "%Get-%") OR match(winlog.event_data.ScriptBlockText, "(?i)invoke-|new-object")
| fields @timestamp, device.hostname, winlog.event_data.ScriptBlockText
```
{% endcode %}

## Next steps

* [Expressions](../syntax/expressions.md)
* [eval](eval.md)
* [Conditional functions](../functions/conditional.md)
