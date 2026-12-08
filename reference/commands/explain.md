---
description: "See how the Indexers would run a query, without running it, with the StrikeQL explain command."
tags: [StrikeQL, Commands, explain, Performance]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# explain

`explain` returns the plan of the query, how the Indexers would run it and how much data they could skip, instead of running it. Use it to check that your filter narrows the search before you run a costly query.

## Syntax

{% code title="Syntax | the explain command" %}
```strikeql
<query>
| explain
```
{% endcode %}

## Rules

* `explain` is the last stage.
* It can only be in the main query, never in a subsearch.
* It cannot be used with `collect` or `outputlookup`.
* It takes no arguments.

In **Discover**, **Search actions** also has **Explain query**, which shows the plan of a search without a pipeline. For a pipeline, the plan is in the details above its result. See [Keep queries fast](../../guides/performance.md).

## Examples

{% code title="Windows Data View | see the plan of a summary before running it" %}
```strikeql
winlog.channel = "System" AND winlog.event_id IN (7036, 7040)
| stats count AS changes by winlog.event_data.param1
| where changes >= 10
| explain
```
{% endcode %}

{% code title="Everything Data View | check which Indexes a from reads" %}
```strikeql
from index=windows, index=metrics earliest=now-1h *
| stats count by _index
| explain
```
{% endcode %}

## Next steps

* [Keep queries fast](../../guides/performance.md)
* [Pipelines](../syntax/pipelines.md)
* [Limits](../limits.md)
