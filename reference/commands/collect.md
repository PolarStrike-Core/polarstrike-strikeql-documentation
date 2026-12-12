---
description: "Write the result of a query into an Index with the StrikeQL collect command, for summaries that later queries read fast."
tags: [StrikeQL, Commands, collect, Writes]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# collect

`collect` writes the rows of the result into an Index, the same way new events come in. Use it to keep a short summary, such as counts per hour, that later queries read faster than the raw events.

## Syntax

{% code title="Syntax | the collect command" %}
```strikeql
| collect index=<name>
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `index=` | Yes | The one option: the Index to write. The name can be in quotes. |

## Rules

* The Indexer Policy must have **Allow collect to write query results** turned on. It is off by default.
* You need the `indexes:manage` permission.
* A query can have one writing command, as its last stage. It cannot be in a subsearch, in a macro or with `explain`.
* Before it runs, **Discover** asks you to confirm in **Run this terminal StrikeQL write?**. **Cancel** stops it.
* The write happens once. If the connection drops and the Console tries again, it does not write twice.

{% hint style="warning" %}
Every run writes its rows into the Index again. A scheduled query that ends in `collect` adds one set of summary rows each time it runs.
{% endhint %}

## Who can do what

| You want to | Permission |
| --- | --- |
| Run a query that ends in `collect` | `indexes:manage` |
| Change the Indexer Policy setting | `indexer_policies:manage` |

## Examples

{% code title="Windows Data View | an hourly summary of service changes" %}
```strikeql
earliest=now-1h/h latest=now/h winlog.channel = "System" AND winlog.event_id IN (7036, 7040)
| stats count AS service_events by device.hostname, winlog.event_id
| collect index=service_summary
```
{% endcode %}

{% code title="Everything Data View | read the summary back" %}
```strikeql
_index = "service_summary" AND _exists_:service_events
| stats sum(service_events) AS service_events by device.hostname
| sort -service_events
```
{% endcode %}

## Next steps

* [outputlookup](outputlookup.md)
* [stats](stats.md)
* [Limits](../limits.md)
