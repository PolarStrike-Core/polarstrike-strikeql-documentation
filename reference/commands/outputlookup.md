---
description: "Write the result of a query into a lookup table with outputlookup, for example to build an indicator list from a hunt."
tags: [StrikeQL, Commands, Enrichment, Writes]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# outputlookup

`outputlookup` writes the rows of the result into a lookup table. The rows pass through unchanged, so you still see the result. Use it to turn a hunt into a list that later queries use with `lookup` or `IN lookup(...)`.

## Syntax

{% code title="Syntax" %}
```strikeql
| outputlookup <table> [key=<column>]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<table>` | Yes | Target table name; it must be a safe lookup identifier |
| `key=` | No | The column to use as the table key. May appear once and must name a column. |

## Rules

* Exactly one write command per query, as the last stage, never inside a subsearch and never with `explain` (`SQL4005`).
* A macro cannot add or change it (`SQL1028`).
* The Indexer setting `lookups.allow_outputlookup` must allow writes, and your role must be allowed to write (`SQL4002`).
* Determinism: effect. Execution profile: single execution owner.

{% hint style="warning" %}
`outputlookup` changes shared reference data: every later query, Detection Rule and dashboard that uses the table sees the written rows. The write runs once, under one owner, and returns a durable receipt; retrying the same operation does not write twice.
{% endhint %}

## Examples

{% code title="Linux SSH authentication Data View | external brute-force sources as a lookup" %}
```strikeql
ssh.event = "failed"
| where NOT is_internal_ip(src_endpoint.ip)
| stats count AS failures by src_endpoint.ip
| where failures >= 50
| outputlookup ssh_bruteforce_sources key=src_endpoint.ip
```
{% endcode %}

{% code title="Windows Data View | use the list in a later search" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND src_endpoint.ip IN lookup("ssh_bruteforce_sources")
```
{% endcode %}

## Related

* [lookup](lookup.md)
* [collect](collect.md)
* [Operators](../syntax/operators.md#membership-from-a-lookup)
