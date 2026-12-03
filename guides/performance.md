---
description: "Keep StrikeQL queries fast and inside their limits: narrow the time range, filter in stage 0, name fields before wide stages, and choose exact or approximate aggregation."
tags: [StrikeQL, Performance, Limits]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Keep queries fast

A query's cost is decided mostly before any command runs: by how many segments the Indexers open, how many records they scan, and how many columns and rows the pipeline holds in memory. This page shows how to keep each of those small, and how to read the cost before you run a query.

## Before you begin

* Access to Atlas **Discover** and the `discover:read` permission. See the [Atlas documentation](/docs/atlas) and the [Platform documentation](/docs/platform).
* Data in an Index, such as the `windows` Index of the Windows pack. See the [Atlas documentation](/docs/atlas).
* An understanding of stage 0 and pipeline stages. See [How StrikeQL works](how-strikeql-works.md).

## Read the cost first

For a filter search, open **Search actions** in **Discover** and select **Explain query (cost preview)**. The preview shows:

* **Segments to read** and **Records to scan**, estimated from segment manifests.
* **Workload**: the admission lane the query runs in, and when it stops.
* **How the search narrows**: segments left **In the time window**, **After field filters** and **After message terms**.

<figure><picture><source srcset="../.gitbook/assets/strikeql-explain-plan-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-explain-plan.png" alt="The cost preview of a Windows Security failed logon search, showing segments to read, records to scan, the workload lane and how the search narrows"></picture><figcaption><p>Explain query (cost preview) for a filter search on the windows Index.</p></figcaption></figure>

A pipeline returns its planning profile when you add the `explain` command as the last stage:

{% code title="Windows Data View | planning profile of a pipeline" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| stats count by device.hostname
| explain
```
{% endcode %}

`explain` returns the planning profile instead of rows. It cannot be combined with `collect` or `outputlookup`.

## Narrow the time range

The time window is the first thing an Indexer uses to skip segments. It also decides the admission lane:

| Lane | When | Default limit of concurrent queries per Indexer |
| --- | --- | --- |
| Interactive | A window of 2 hours or less over named Indexes | 16 |
| Analytical | A window wider than 2 hours, an open-ended window, or a wildcard Index selection | 4 |

The limits are the Indexer Policy defaults. A query that finds its lane full waits its turn; it is not refused. The wait counts toward the query deadline (30 seconds by default), and a query that has not finished by then fails with `SQL5004`. For long hunts, select **Run as background job** in **Search actions**. A background job runs the same query under the longer job deadline, and you collect the result when it finishes.

## Filter in stage 0, not in where

Clauses before the first `|` let the Indexers skip segments and records. A `where` clause runs only after the records are read.

{% code title="Slower | the filter work happens after the scan" %}
```strikeql
winlog.channel = "Security"
| where winlog.event_id = "4625"
| stats count AS failures by device.hostname
```
{% endcode %}

{% code title="Faster | stage 0 selects the failed logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| stats count AS failures by device.hostname
```
{% endcode %}

Not every clause can skip a segment. Exact values (`=`, `IN` without wildcards), contains (`:` without wildcards) and number ranges on document fields can, when the segment keeps statistics for that field. `NOT`, wildcards, regular expressions, CIDR blocks and free text never skip a segment: the Indexer reads it and tests each record. Put at least one exact clause, such as the channel and event ID, beside them.

## Name your fields before wide stages

A pipeline holds its rows in a table of at most 256 columns. How many columns the table starts with depends on the commands:

* When the pipeline contains a command that builds a new table from named inputs, the Indexer loads only the fields the pipeline names, plus the display fields of the Index (`@timestamp`, `_severity`, `_message` and `_index` on Atlas Indexes). These commands are `stats`, `timechart`, `chart`, `top`, `rare`, `xyseries`, `transaction`, `sequence`, `table` or `fields` with a list of names, `makeresults` and `inputlookup`.
* Otherwise the table starts with every field that the matching records carry. Windows events carry many different `winlog.event_data.*` fields, so the union across thousands of events can pass 256 columns.

A pipeline that returns whole rows, such as `| head 20`, keeps every field. So does a pipeline in which one of these stages comes before the first table-building command: `fields -` (removing columns), `fillnull` without a field list, `addtotals`, `transpose`, `untable`, a wildcard in `fields`, `rename` or `foreach`, or `rename` to a name nothing else uses.

When the table would pass 256 columns, the query fails with `SQL5002` and the message tells you to name the fields you need with `fields` or `table`, or to aggregate with `stats`, before any stage that reads whole rows.

{% code title="May exceed 256 columns | whole rows of every Security event" %}
```strikeql
winlog.channel = "Security"
| head 20
```
{% endcode %}

{% code title="Stays small | only the named fields are loaded" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| table @timestamp, device.hostname, actor.user.name, logon_type_id, src_endpoint.ip
| head 20
```
{% endcode %}

For browsing whole records, run the filter alone. The **Documents** tab pages through records and does not build a pipeline table.

## Keep groups and rows bounded

* A scan has no row ceiling and a pipeline's working set has no fixed size: the Indexer charges it to its query memory and moves it to encrypted spill files on its disk when memory is short. What bounds a large query is the query deadline (`SQL5004`). A pipeline whose rows pass between Indexers is held to 250,000 rows and 64 MiB on the way (`SQL5002`). A query never returns a silently cut result.
* `timechart ... by field` creates one column per value. A `by` field with hundreds of values, such as `process.file.path`, passes the column limit. Use `stats ... by` for many groups and `timechart` for a few series.
* Discover and dashboard pipelines return at most 1,000 output rows. End wide results with `sort` and `head`.
* A subsearch in `IN [ ... ]` returns at most 10,000 rows by default, and a membership list expands to at most 64 KiB. Over either limit, the query fails with `SQL5005` or `SQL5006`.

## Choose exact or approximate aggregation

Exact functions keep every distinct value in memory. Their approximate counterparts use fixed memory:

| Exact | Approximate | Method |
| --- | --- | --- |
| `dc(field)` | `estdc(field)` | HyperLogLog |
| `median(field)` | `estmedian(field)` | t-digest |
| `perc95(field)` | `estperc95(field)` | t-digest |

{% code title="Windows Data View | approximate distinct sources per account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| stats estdc(src_endpoint.ip) AS sources by actor.user.name
```
{% endcode %}

A result that used an approximate function is marked approximate, and Discover shows **Calculated values are approximate.** Keep exact functions in Detection Rules, where a threshold must count exactly.

## Use rollups for long time charts

When rollups are configured for an Index, a match-all `| timechart span=<seconds> count` (also `dc`, `min` or `max`, with no `by` and no filter) can be served from pre-aggregated buckets instead of raw records. The cost preview shows **Rollups** as **Can be used** when routing is on.

## Next steps

* [Fix query errors and refusals](errors-and-limits.md)
* [Limits](../reference/limits.md)
* [How StrikeQL works](how-strikeql-works.md)
* [explain](../reference/commands/explain.md)
