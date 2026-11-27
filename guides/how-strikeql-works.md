---
description: "Understand how StrikeQL is compiled, versioned and bound to Index models, how a query runs across Indexers, and what coverage, approximate results and read views mean."
tags: [StrikeQL, Concepts, Indexer]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# How StrikeQL works

StrikeQL has one compiler. The Indexers run it, the Control Plane embeds the same compiler to check queries before they run, and the Console editor takes its commands, functions and error codes from that compiler's catalog. This page explains how a query is compiled, how it reads records through an Index model, how it runs across Indexers, and what the result tells you about its own completeness.

## Before you begin

* Run a filter search and a pipeline in **Discover** once, so the result views on this page are familiar. See [Run your first query](getting-started.md).
* Know where your Indexers and Indexes are. See the [Platform documentation](/docs/platform) for Indexers and the [Atlas documentation](/docs/atlas) for Indexes and Data Views.

## The compiler and its versions

A query passes through these steps before any record is read:

1. **Preprocess.** The compiler removes ```` ``` ```` comments and expands `` `macro` `` invocations. A query is at most 4,096 UTF-8 bytes as written.
2. **Select the version.** Version 2 is the default. `set version=1` in the query, or `version: 1` on an API request, selects version 1.
3. **Split the stages.** Top-level `|` characters separate the stages. Stage 0 is the source and filter; every later stage is one command.
4. **Bind and type-check.** Each field is bound to the model of its Index, and each function and command is checked for argument count and types.

Version 2 is strict:

* Function arguments are checked for count and type at compile time (`SQL3001` to `SQL3013`).
* Comparisons use three-valued logic: a comparison with a missing value is unknown, so `where` drops the row.
* Field names follow the formal namespace: names that start with `_` or `@` are metadata, dotted names are document paths, and `'quoted'` names are literal document keys.
* A comparison with a multivalue field is true when any element matches.

Version 1 accepts looser flat names and resolves them through the Index model. Detection Rules and other automation require version 2. See [Language versions](../reference/versions.md) for every difference.

## Models and the envelope

The Indexer stores each record as an **envelope** plus a **document**. The envelope holds what the Indexer knows about the record: its Index, time, message, severity, sender and Node. The document holds the fields the pack parsed.

A **model** bound to each Index decides how names resolve. Atlas binds its Indexes, including every pack Index such as `windows`, to the `telemetry` model:

| Model setting | `telemetry` |
| --- | --- |
| Metadata fields | `@timestamp`, `_index`, `_message`, `_severity`, `_source_id`, `_source_type`, `_node_id`, `_node_role`, `_realm_id`, plus `_ingest_at` and `_record_id` from the base model |
| Primary time field | `@timestamp`, used by the time range, `timechart`, `earliest()` and `latest()` |
| Display fields | `@timestamp`, `_severity`, `_message`, `_index` |
| Free text searches | `_message`, `_severity` and every document field |

An Index with no binding uses the `document` model, whose primary time field is `_ingest_at`. A metadata name the model does not declare is error `SQL2013`. See [Fields](../reference/fields.md).

## How a query runs across Indexers

An Index is stored in data shards, and the shards can sit on several Indexers.

<figure><picture><source srcset="../.gitbook/assets/strikeql-distributed-execution-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-distributed-execution.svg" alt="The Console sends a query to the Control Plane, which compiles it and routes the plan to two Indexers; each Indexer admits, prunes, scans and runs the query; the Control Plane combines the results and returns rows with coverage evidence"></picture><figcaption><p>The Control Plane plans once, every Indexer that holds a data shard contributes, and the Control Plane combines the contributions.</p></figcaption></figure>

1. **The Control Plane prepares the request.** It compiles the query, resolves a Data View to its concrete Indexes, and fixes one evaluation clock. Every relative time such as `now-24h` resolves against that clock, so all Indexers read the same absolute window.
2. **Each Indexer admits the query.** It places the query in the interactive or analytical lane and reserves memory. A full lane or exhausted memory refuses the query with `SQL5001` or `SQL5002`.
3. **Each Indexer narrows the read.** It skips segments outside the time window, then segments whose field statistics show no possible match, then segments without the message terms. Row-level and field-level access rules of your role apply before the filter.
4. **Each Indexer runs the query.** It evaluates stage 0, adds automatic lookup columns, and runs the commands it can run on its own records.
5. **The Control Plane combines the contributions.** **Discover** names the method above a pipeline result:

| Method | What happened |
| --- | --- |
| **Single contributor result** | One Indexer held all the data and returned the final result. |
| **Globally ordered row merge** | Rows from every contributor were combined, ordered and finished by the Control Plane. |
| **Global aggregate merge** | Each contributor returned partial groups, such as the counts of a `stats`. The Control Plane combined the groups and ran the remaining stages. |
| **Global materialized execution** | The pipeline needs all records in one place. Every shard sent its access-checked input, and one Indexer ran the complete pipeline over the union. This is refused above 250,000 records or 64 MiB, and when a shard is missing. |
| **Verified snapshot result** | Every contributor evaluated the same immutable snapshot, and the Control Plane checked that the results were identical before keeping one. |

## Coverage and partial results

A result reports how much of the requested input it is based on. **Discover** shows this above the result:

* **N of M data shards answered**, with the number that failed.
* **Complete input coverage** or **Partial input coverage** for a pipeline. A partial result is still exact for the shards that answered, but a missing group does not prove a zero count.
* **Frozen data is excluded.** when records in frozen storage were not read.
* For a search, a total shown with `+` is a lower bound: the page filled before counting finished.

Automation refuses incomplete input. A Detection Rule run, a baseline or a derived metric fails with a message such as "pipeline inputs are incomplete; derived metrics, baselines and detection results were not published" instead of acting on a partial result.

## Approximate results

`estdc`, `estmedian` and the `estperc` functions trade exactness for fixed memory. A result that used one of them is marked approximate, and **Discover** shows **Calculated values are approximate.** Field statistics in **Discover** are sampled, and their heading reads **Approximate top N values** when the counts are estimates. All other aggregations are exact. See [Keep queries fast](performance.md).

## Read views

When you run a filter search, the Indexers capture a read view: the exact set of records the search matched at its evaluation time. Later pages of the same search read that captured view, so records that arrive in the meantime do not shift your pages. A completed read view expires within 15 minutes. A pipeline does not page: it returns its whole result, up to 1,000 rows in **Discover** and dashboards, in one response.

## Next steps

* [Keep queries fast](performance.md)
* [Language versions](../reference/versions.md)
* [Fields](../reference/fields.md)
* [Fix query errors and refusals](errors-and-limits.md)
