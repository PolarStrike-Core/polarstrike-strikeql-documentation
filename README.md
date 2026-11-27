---
description: "Learn what StrikeQL is, where you write it, and the order to read this space in."
tags: [StrikeQL, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# StrikeQL

StrikeQL is the query language of the PolarStrike Indexer. You write a filter that selects records, then add `|` pipeline commands that aggregate, reshape and enrich them. Security analysts use it in Atlas **Discover**, in dashboard panels, in Detection Rules and in saved searches. Other products, such as Forecast and Polaris, send StrikeQL to the same Indexers. The Control Plane validates every query with the same compiler the Indexers run, so the editor, the validator and execution always agree.

## Start here

1. [Before you begin](before-you-begin.md): check that you have an Index with data and the permission to search it.
2. [Run your first query](guides/getting-started.md): write, run and refine a query in **Discover**.
3. [Search syntax](reference/syntax/search.md): free text, `field:value`, operators and boolean logic.
4. [Fields](reference/fields.md): metadata fields such as `_index` and `@timestamp` versus document fields such as `winlog.event_id`.
5. [Search patterns](guides/search-patterns.md): the queries analysts write every day.

## Prerequisites

You need access to a product that runs StrikeQL (see [StrikeQL across products](products.md)), at least one Index that receives data, and the `discover:read` permission to search it. [Before you begin](before-you-begin.md) lists each requirement with a link to the page that documents it.

## How a query runs

<figure><picture><source srcset=".gitbook/assets/strikeql-query-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/strikeql-query-flow.svg" alt="Flow from query text through preprocessing, version selection and stage splitting to stage 0, field binding, planning on the Indexers and the pipeline commands that produce the result"></picture><figcaption><p>The compiler turns the query text into a plan. The Indexers scan only the records that can match, and the pipeline commands shape the result.</p></figcaption></figure>

{% code title="Windows Data View | accounts with ten or more failed logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count AS failures, dc(src_endpoint.ip) AS sources by actor.user.name
| where failures >= 10
| sort -failures
```
{% endcode %}

A query has two parts:

| Part | What it does | Reference |
| --- | --- | --- |
| Stage 0 | Selects records: an optional `from` or `retrieve` source, optional `earliest=` and `latest=` time bounds, and a filter expression. | [Search syntax](reference/syntax/search.md), [Sources](reference/syntax/sources.md), [Time ranges](reference/syntax/time-ranges.md) |
| Pipeline | Each `\|` stage runs one command on the rows that the previous stage produced. | [Pipelines](reference/syntax/pipelines.md), [Commands](reference/commands/README.md) |

## Related

* [StrikeQL reference](reference/README.md)
* [How StrikeQL works](guides/how-strikeql-works.md)
* [Language versions](reference/versions.md)
* [Error codes](reference/error-codes.md)
