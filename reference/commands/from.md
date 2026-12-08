---
description: "Name the Indexes and Data Views a StrikeQL query reads with from, or its other name search."
tags: [StrikeQL, Commands, from, search]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# from and search

`from` names the Indexes a query reads, at the start of the first stage. `search` is another name for it and works the same way. `from` can only narrow what the Data View or the product already allows. It never widens it.

## Syntax

{% code title="Syntax | the from and search commands" %}
```strikeql
from index=<name> [, index=<name> ...] [view=<name> ...] [earliest=<time>] [latest=<time>] [<filter>]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `index=<name>` | No, can repeat | One Index by its exact name. The Index must be one the search is allowed to read, and the name cannot be a pattern. |
| `view=<name>` | No, can repeat | A Data View by name. The Control Plane puts the Data View's Indexes in its place before the search runs. |
| `earliest=`, `latest=` | No | The time range. See [Time ranges](../syntax/time-ranges.md). |
| `<filter>` | No | The search terms of the first stage. Leaving it out reads every record. |

Separate the selectors with spaces or commas. Each selector can appear once. The filter starts at the first word that is not an `index=` or `view=` selector.

## Rules

* `from` can only start a query or a subsearch. Anywhere else it is refused.
* An Index outside what the search may read is refused with a message that names it.

## Examples

{% code title="Everything Data View | service events from the windows Index only" %}
```strikeql
from index=windows winlog.channel = "System" AND winlog.event_id IN (7036, 7040)
| stats count by winlog.event_id
```
{% endcode %}

{% code title="Everything Data View | two Indexes with their own time range" %}
```strikeql
search index=metrics, index=audit earliest=now-24h *
| stats count by _index, data_stream
| sort -count
```
{% endcode %}

{% code title="Everything Data View | a from in a subsearch" %}
```strikeql
from index=metrics data_stream = "polarstrike.node.metrics"
| stats count AS node_samples
| appendcols [
    from index=audit *
    | stats count AS audit_events
  ]
```
{% endcode %}

## Next steps

* [Sources](../syntax/sources.md)
* [Time ranges](../syntax/time-ranges.md)
* [retrieve](retrieve.md)
