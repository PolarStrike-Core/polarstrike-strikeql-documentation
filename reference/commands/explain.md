---
description: "Return the planning and pruning profile of a query instead of its rows with explain."
tags: [StrikeQL, Commands, Planning]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# explain

`explain` returns how the Indexers would run the query, its planning and pruning profile, instead of executing it. Use it to check whether a filter narrows the scan before you run an expensive query.

## Syntax

{% code title="Syntax" %}
```strikeql
<query> | explain
```
{% endcode %}

## Rules

| Rule | Error |
| --- | --- |
| `explain` is the last stage | `SQL1012` |
| It appears in the top-level query only, never in a subsearch | `SQL3013` |
| It cannot be combined with `collect` or `outputlookup` | `SQL4005` |

`explain` takes no arguments. Execution profile: single execution owner.

## Examples

{% code title="Windows Data View | profile a brute-force query before running it" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count AS failures by actor.user.name
| where failures >= 10
| explain
```
{% endcode %}

{% code title="Everything Data View | check which Indexes a source head selects" %}
```strikeql
from index=windows, index=auditd earliest=now-1h * | stats count by _index | explain
```
{% endcode %}

## Related

* [Performance](../../guides/performance.md)
* [Pipelines](../syntax/pipelines.md)
* [Limits](../limits.md)
