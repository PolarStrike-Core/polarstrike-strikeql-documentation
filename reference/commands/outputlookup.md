---
description: "Replace the content of a lookup table with the result of a query, using the StrikeQL outputlookup command."
tags: [StrikeQL, Commands, outputlookup, Writes]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# outputlookup

`outputlookup` replaces the content of a lookup table with the rows of the result, in one step. The rows also pass through, so you still see the result. Use it to turn a hunt into a list that later queries read with `lookup` or `IN lookup(...)`.

## Syntax

{% code title="Syntax | the outputlookup command" %}
```strikeql
| outputlookup <table> [key=<column>]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<table>` | Yes | The table to write. The name can use letters, digits and `_`. |
| `key=` | No | The column to use as the table's key. Can appear once, and must name a column. |

## Rules

* A query can have one writing command, as its last stage. It cannot be in a subsearch, in a macro or with `explain`.
* The Indexer Policy must have **Allow outputlookup to replace lookup tables** turned on. It is off by default.
* You need the `indexes:manage` permission.
* Before it runs, **Discover** asks you to confirm in **Run this terminal StrikeQL write?**. **Cancel** stops it.
* The write happens once. If the connection drops and the Console tries again, it does not write twice.

{% hint style="warning" %}
`outputlookup` replaces the whole table, not just some rows. Every later query, Detection Rule and dashboard that uses the table sees the new content.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Run a query that ends in `outputlookup` | `indexes:manage` |
| Change the Indexer Policy setting | `indexer_policies:manage` |

## Examples

{% code title="Windows Data View | hosts with service start type changes, kept as a lookup" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| stats count AS changes by device.hostname
| outputlookup windows_hosts_with_service_changes key=device.hostname
```
{% endcode %}

{% code title="Windows Data View | use the list in a later search" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND device.hostname IN lookup("windows_hosts_with_service_changes")
```
{% endcode %}

## Next steps

* [lookup](lookup.md)
* [collect](collect.md)
* [Operators](../syntax/operators.md#membership-from-a-lookup)
