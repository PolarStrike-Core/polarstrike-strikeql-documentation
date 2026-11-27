---
description: "Keep only the rows whose expression is true with where, using the full expression grammar."
tags: [StrikeQL, Commands, Filtering]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# where

`where` evaluates a boolean expression for each row and keeps the rows where it is true. Unlike stage 0, it can compare two columns, use functions and test computed values.

## Syntax

{% code title="Syntax" %}
```strikeql
| where <predicate>
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<predicate>` | Yes | An [expression](../syntax/expressions.md) of type `bool`. In version 2, a predicate of another type is error `SQL3005`. |

## Behavior

* A row is kept only when the predicate is true. False and null both drop the row (three-valued logic in version 2).
* `where` uses the expression grammar: `AND`, `OR`, `NOT`, `=`, `!=`, `<`, `>`, functions. The filter operators `:`, `IN (...)`, `LIKE` and `=~` are not available; use `in()`, `like()` and `match()`.
* Filter as much as you can in stage 0. Stage 0 predicates prune data on the Indexers before any row is read; `where` runs on rows already read.
* Execution profile: distributed per row.

## Examples

{% code title="Windows Data View | addresses that targeted five or more unknown account names (from the shipped Detection Rule)" %}
```strikeql
winlog.channel = "Security" AND ((winlog.event_id = 4625 AND winlog.event_data.SubStatus = "0xc0000064") OR (winlog.event_id = 4768 AND winlog.event_data.Status = "0x6"))
| stats dc(actor.user.name) AS unknown_names, count AS attempts by src_endpoint.ip
| where unknown_names >= 5
```
{% endcode %}

{% code title="Linux SSH authentication Data View | external sources only" %}
```strikeql
ssh.event = "failed"
| where isnotnull(src_endpoint.ip) AND NOT is_internal_ip(src_endpoint.ip)
| stats count AS failures by src_endpoint.ip
```
{% endcode %}

{% code title="Windows Data View | command lines that match a pattern list" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1
| where like(process.cmd_line, "%-enc%") OR match(process.cmd_line, "(?i)frombase64string|downloadstring")
| fields @timestamp, device.hostname, process.file.path, process.cmd_line
```
{% endcode %}

## Related

* [Expressions](../syntax/expressions.md)
* [eval](eval.md)
* [Conditional functions](../functions/conditional.md)
