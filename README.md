---
description: "Learn what StrikeQL is, where you write it, how a query runs, and where to start reading."
tags: [StrikeQL, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# StrikeQL

StrikeQL is the query language of PolarStrike. You write a filter that picks records, then add `|` stages that count, reshape and enrich them. You write it in Atlas **Discover**, in dashboard panels, in Detection Rules and in saved searches, and other products send it to the same Indexers.

The editor marks mistakes as you type. When you run the query, the Control Plane works out its Data View and time range, the Indexers skip the data that cannot match, and each `|` stage works on the rows the one before it returns.

## Where to start

| You want to | Read |
| --- | --- |
| Check that you can search | [Before you begin](before-you-begin.md) |
| Run your first queries in Discover | [Quickstart](guides/getting-started.md) |
| Use the editor: suggestions, checks and the large editor | [Write queries in the editor](guides/query-editor.md) |
| Filter records with words, fields and wildcards | [Filter records with search patterns](guides/search-patterns.md) |
| Count, group and chart with pipelines | [Build tables and charts with pipelines](guides/pipelines-in-practice.md) |
| Write a Detection Rule or a hunting query | [Write Detection Rule and hunting queries](guides/detections-and-hunting.md) |
| Build dashboard panels and reports | [Write queries for dashboards and reports](guides/dashboards-and-reports.md) |
| Make a slow query fast | [Keep queries fast](guides/performance.md) |
| Fix a query that is refused | [Fix query errors and refusals](guides/errors-and-limits.md) |
| Look up a command, function or rule | [StrikeQL reference](reference/README.md) |

## A query in two parts

{% code title="Windows Data View | the busiest System event IDs" %}
```strikeql
winlog.channel = "System"
| stats count AS events, dc(device.hostname) AS hosts by winlog.event_id
| sort -events
| head 10
```
{% endcode %}

| Part | What it does | Reference |
| --- | --- | --- |
| The first stage | Picks records: an optional `from` or `retrieve`, an optional `earliest=` and `latest=`, and search terms | [Search](reference/syntax/search.md), [Sources](reference/syntax/sources.md), [Time ranges](reference/syntax/time-ranges.md) |
| The pipeline | Each `\|` stage runs one command on the rows of the stage before it | [Pipelines](reference/syntax/pipelines.md), [Commands](reference/commands/README.md) |

## Next steps

* [Before you begin](before-you-begin.md)
* [Quickstart](guides/getting-started.md)
* [How StrikeQL works](guides/how-strikeql-works.md)
