---
description: "See what a StrikeQL search will read before you run it, read how a pipeline ran, and write queries that read less and finish sooner."
tags: [StrikeQL, Performance, Explain]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Keep queries fast

Most of a query's cost is decided before any command runs: how much stored data the Indexers open, how many records they read, and how many columns the pipeline keeps. This page shows how to see that cost, and how to keep it small.

| You want to | Read |
| --- | --- |
| See what a search will read before you run it | [Preview what a search reads](#preview-what-a-search-reads) |
| See how a pipeline ran across the Indexers | [Read how a pipeline ran](#read-how-a-pipeline-ran) |
| Make the Indexers skip data | [Filter before the first stage](#filter-before-the-first-stage) |
| Avoid the 256-column limit | [Name the fields you need](#name-the-fields-you-need) |
| Run a search that needs more time | [Give long searches more time](#give-long-searches-more-time) |

## Preview what a search reads

<figure><picture><source srcset="../.gitbook/assets/strikeql-performance-explain-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-performance-explain.webp" alt="The Explain query sheet for a search of System errors and warnings, with the stored segments and records the search reads, its workload, how the search narrows step by step and the query as it runs"></picture><figcaption><p>Explain query shows what a search will read, without running it.</p></figcaption></figure>

Run a search without a pipeline, open **Search actions** and select **Explain query**.

1. **What the search reads**: **Segments to read** and **Records to scan**, estimated from what each Indexer knows about its stored data.
2. **Workload**: the queue the search waits in, short or long, and when it stops.
3. **How the search narrows**: the stored segments left after each step, from **Stored** to **In the time window**, **After field filters** and **After message terms**. The fewer that remain, the faster the search.
4. **Query**: the search as the Indexer runs it, after the Data View and your role's limits are added.

**Explain query** works on a search without a pipeline. For a pipeline, read the details above its result, or end the pipeline with `| explain`, which returns the plan instead of rows. See [explain](../reference/commands/explain.md).

## Read how a pipeline ran

<figure><picture><source srcset="../.gitbook/assets/strikeql-performance-pipeline-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-performance-pipeline.webp" alt="The details above a pipeline result in Discover, with the number of output rows, the input coverage, how the answers were combined and how many data shards answered"></picture><figcaption><p>The details above a pipeline result say how complete it is and how it was combined.</p></figcaption></figure>

1. **N output rows**: how many rows the pipeline returned.
2. **Complete input coverage** or **Partial input coverage**: whether every data shard the query needed answered.
3. How the Control Plane combined the answers of the Indexers, such as **Single contributor result** or **Global aggregate merge**. See [How StrikeQL works](how-strikeql-works.md#how-a-query-runs-across-indexers).
4. **N of M data shards answered.** A missing shard makes the result partial.

## Filter before the first stage

Terms before the first `|` let the Indexers skip stored data and records. A `where` runs only after the records are read.

{% code title="Windows Data View | slower: the event ID is tested after every System record is read" %}
```strikeql
winlog.channel = "System"
| where winlog.event_id = "7040"
| stats count AS changes by winlog.event_data.param1
```
{% endcode %}

{% code title="Windows Data View | faster: the filter picks the records first" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| stats count AS changes by winlog.event_data.param1
```
{% endcode %}

Not every term can skip data. Exact values (`=` and `IN` without wildcards), contains without wildcards (`:`) and number ranges can. `NOT`, wildcards, regular expressions, CIDR blocks and free text cannot: the Indexer reads every record and tests it. Put at least one exact term, such as the channel and the event ID, beside them.

Pick the shortest time range that answers the question. The time range is the first thing an Indexer uses to skip data, and it also picks the queue:

| Queue | When | Searches that run at the same time on one Indexer |
| --- | --- | --- |
| Short | 2 hours or less, over named Indexes | 16 by default |
| Long | More than 2 hours, an open time range, or a wildcard Index | 4 by default |

A search that finds its queue full waits its turn. The wait counts toward the query timeout. See [Limits](../reference/limits.md#indexer-policy-query-settings).

## Name the fields you need

A pipeline keeps its rows in a table of at most 256 columns. How many columns it starts with depends on its commands:

* When the pipeline builds a new table from named fields, the Indexer loads only the fields it names, plus `@timestamp`, `_severity`, `_message` and `_index`. These commands build a new table: `stats`, `timechart`, `chart`, `top`, `rare`, `xyseries`, `transaction`, `sequence`, `table` or `fields` with a list of names, `makeresults` and `inputlookup`.
* Otherwise the table starts with every field the matching records carry. Windows events carry many different `winlog.event_data` fields, so thousands of events can carry more than 256.

A pipeline that keeps whole records, such as one that ends with `| head 20`, keeps every field. So does a pipeline where one of these stages comes before the first table-building command: `fields -`, `fillnull` without a field list, `addtotals`, `transpose`, `untable`, a wildcard in `fields`, `rename` or `foreach`, or `rename` to a name nothing else uses.

{% code title="Windows Data View | may pass 256 columns: whole records of every System event" %}
```strikeql
winlog.channel = "System"
| head 20
```
{% endcode %}

{% code title="Windows Data View | stays small: only the named fields are loaded" %}
```strikeql
winlog.channel = "System"
| table @timestamp, device.hostname, metadata.product.name, winlog.event_id, _message
| head 20
```
{% endcode %}

To browse whole records, run the filter alone. The **Documents** tab pages through records and builds no pipeline table.

## Give long searches more time

A search that does not finish within the query timeout, 30 seconds by default, stops with **The query ran out of time**. Before you give it more time, narrow it:

* Shorten the time range, or add exact terms before the first `|`.
* Group many values with `stats ... by`, and keep `timechart ... by` for a few series. Each `by` value of `timechart` is a column.
* End wide results with `sort` and `head`. **Discover** and dashboards return at most 1,000 pipeline rows.

When the search really needs more time, select **Run as background job** in **Search actions**. A background job runs the same query under the job timeout, 600 seconds by default, and you open its result when it finishes.

### Exact or approximate counts

Exact functions keep every distinct value in memory. Their approximate forms use a fixed amount of memory:

| Exact | Approximate |
| --- | --- |
| `dc(field)` | `estdc(field)` |
| `median(field)` | `estmedian(field)` |
| `perc95(field)` | `estperc95(field)` |

{% code title="Windows Data View | approximate number of distinct script blocks per hour" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
| timechart span=1h estdc(winlog.event_data.ScriptBlockId) AS script_blocks
```
{% endcode %}

A result that used an approximate function shows **Calculated values are approximate.** Keep exact functions in Detection Rules, where a threshold must count exactly.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The query ran out of time** | The search read more than it could within the query timeout | Narrow the time range or the filter, or use **Run as background job** |
| pipeline working set exceeds 256 columns | A stage keeps whole records with more than 256 different fields | Name the fields with `table` or `fields`, or aggregate with `stats`, before that stage |
| **Pipeline cost plans are available in the pipeline execution details; search explain accepts filter documents only.** | **Explain query** was selected for a pipeline | Read the details above the pipeline result, or end the pipeline with `\| explain` |
| **Partial input coverage** | A data shard did not answer | Check the Indexers, then run the query again |

## Next steps

* [How StrikeQL works](how-strikeql-works.md)
* [Fix query errors and refusals](errors-and-limits.md)
* [Limits](../reference/limits.md)
* [explain](../reference/commands/explain.md)
