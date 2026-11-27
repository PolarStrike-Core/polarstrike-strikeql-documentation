---
description: "Persist the rows of a query result into an Index with collect, for summary indexing."
tags: [StrikeQL, Commands, Writes]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# collect

`collect` writes the result rows into an Index through the normal ingest path. Use it to keep a compact summary, such as daily counts, that later queries read faster than the raw events.

## Syntax

{% code title="Syntax" %}
```strikeql
| collect index=<name>
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `index=` | Yes | Exactly one option: the target Index. The name must be a valid Index name; quotes are allowed and removed. |

## Rules

* The Indexer setting `query.allow_collect` must be `true`. It is `false` by default.
* Your role must be allowed to write (`SQL4002`).
* Exactly one write command per query, as the last stage, never inside a subsearch and never with `explain` (`SQL4005`). A macro cannot add it (`SQL1028`).
* The write runs once, under one owner, and returns a durable receipt. Determinism: effect.

{% hint style="warning" %}
Every run of the query writes its result rows into the Index again. Running a collecting query on a schedule adds one set of summary rows per run.
{% endhint %}

## Examples

{% code title="Windows Data View | hourly failed logon summary" %}
```strikeql
earliest=now-1h/h latest=now/h winlog.channel = "Security" AND winlog.event_id = 4625
| stats count AS failures, dc(src_endpoint.ip) AS sources by actor.user.name, device.hostname
| collect index=security
```
{% endcode %}

{% code title="Everything Data View | read the summary back" %}
```strikeql
_index = "security" AND _exists_:failures | stats sum(failures) AS failures by actor.user.name | sort -failures
```
{% endcode %}

## Related

* [outputlookup](outputlookup.md)
* [stats](stats.md)
* [Limits](../limits.md)
