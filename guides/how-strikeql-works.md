---
description: "Understand how a StrikeQL query is checked, planned and run across Indexers, and what a result says about its own completeness."
tags: [StrikeQL, Concepts, Indexers]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# How StrikeQL works

StrikeQL has one set of language rules. The Indexers run queries with them, the Control Plane checks queries with them before they run, and the StrikeQL editors take their suggestions and checks from them. This page explains how a query is checked, how it runs across several Indexers, and what the result tells you about how complete it is.

## Before a record is read

A query goes through these steps first:

1. **Comments and macros.** Comments are removed and macros are replaced by their text. As written, a query can be up to 4,096 bytes long. See [Comments](../reference/syntax/comments.md) and [Macros](../reference/syntax/macros.md).
2. **Stages.** Each `|` that is not inside quotes or brackets starts a new stage. The first stage picks records. Every later stage is one command.
3. **Names and types.** Each field is matched to the fields of its Index, and each function and command is checked for the number and types of its arguments.

The checks are strict:

* A function with too many, too few or wrong arguments is refused before the query runs.
* A comparison with a missing value is neither true nor false, so `where` drops the row. See [Expressions](../reference/syntax/expressions.md#missing-values-and-three-valued-logic).
* A name that starts with `_` or `@` is a record field, a dotted name is a path into the event, and a name in single quotes is one key of the event. See [Fields](../reference/fields.md).
* A comparison with a list field is true when any item matches.

## Records and fields

The Indexer keeps each record as two parts: what the Indexer knows about it, and the event itself. What the Indexer knows is in record fields, such as its Index, time, message, severity, sender and Node. The event is in document fields, as the pack parsed it.

On Atlas Indexes, `@timestamp` is the time field: the time range, `timechart`, `earliest()` and `latest()` use it. Free text searches `_message`, `_severity` and every document field. An Index outside Atlas uses `_ingest_at` as its time field. A record field that an Index does not have is refused.

## How a query runs across Indexers

An Index is kept in data shards, and the shards can sit on several Indexers.

1. **The Control Plane plans the query.** It checks the query, turns a Data View into its Indexes, and fixes one "now" for the whole query. Every relative time, such as `now-24h`, uses that moment, so all Indexers read the same window.
2. **Each Indexer admits the query.** A busy Indexer makes the query wait its turn rather than refuse it. The wait counts toward the **Query timeout (ms)** of the Indexer Policy. See [Limits](../reference/limits.md#indexer-policy-query-settings).
3. **Each Indexer narrows what it reads.** It skips data outside the time range, then data that cannot match the filter. Your role's limits on records and fields apply before the filter.
4. **Each Indexer runs the query.** It runs the first stage, adds automatic lookup columns, and runs the commands it can run on its own records.
5. **The Control Plane combines the answers.** In **Discover**, the line above a pipeline result names how:

| **Discover** shows | What happened |
| --- | --- |
| **Single contributor result** | One Indexer held all the data and returned the final result |
| **Globally ordered row merge** | The rows of every Indexer were combined, ordered and finished by the Control Plane |
| **Global aggregate merge** | Each Indexer returned part of each group, such as its counts for a `stats`. The Control Plane combined the groups and ran the last stages. |
| **Global materialized execution** | The pipeline needed all records in one place. Every data shard sent its records, and one Indexer ran the whole pipeline on all of them. |
| **Verified snapshot result** | Every Indexer worked on the same fixed copy of the data, and the Control Plane checked that their results matched before keeping one |
| **Zero stored input** | No stored records were in range |

## How complete a result is

Each result says how much of the data it is based on. **Discover** shows this above the result:

* **N of M data shards answered.**, with the number that failed.
* **Complete input coverage** or **Partial input coverage** for a pipeline. A partial result is still exact for the data shards that answered, but a missing group does not prove a count of zero.
* **Frozen data is excluded.** when records in frozen storage were not read.
* **The pipeline returned no output rows. This does not by itself mean that no input records matched.** when a pipeline returns nothing, for example because a `where` dropped every group.

Automatic work never acts on part of the data. A Detection Rule run or a baseline that does not get every data shard fails, instead of acting on a partial result.

## Estimates

`estdc`, `estmedian` and the `estperc` aggregates give an estimate with a fixed memory use. A result that used one of them shows **Calculated values are approximate.** All other aggregates are exact. See [Aggregate functions](../reference/functions/aggregate.md).

## Pages of a search

When you run a search without a pipeline, the Indexers remember the exact set of records it matched. Later pages of the same search read that set, so records that arrive meanwhile do not move your pages. The set is kept for up to 15 minutes. A pipeline does not have pages: it returns its whole result, up to 1,000 rows in **Discover** and on dashboards.

## Next steps

* [Keep queries fast](performance.md)
* [Fields](../reference/fields.md)
* [Fix query errors and refusals](errors-and-limits.md)
