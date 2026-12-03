---
description: "Know every StrikeQL size, depth, row, column and resource limit and the error each one returns."
tags: [StrikeQL, Limits, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Limits

Every StrikeQL query runs inside fixed limits. A query that exceeds one fails with an `SQL` error code. StrikeQL never truncates a result silently to stay inside a limit.

## Query text

| Limit | Value | Error |
| --- | --- | --- |
| Authored query | 4,096 UTF-8 bytes | `SQL1023` |
| Query after macro expansion | 65,536 UTF-8 bytes | `SQL1026` |
| Tokens in the whole query, all stages | 256 | `SQL1027` |
| Commands after `defpipe` and macro expansion | 256 | `SQL5007` |
| Filter nesting (parentheses and `NOT`) | 64 levels | `SQL5008` |
| Expression nesting | 32 levels | `SQL5008` |
| Expression size | 4,096 nodes | `SQL5008` |
| Subsearch tree depth | 8 levels | `SQL5011` |
| Subsearch tree size | 256 nodes | `SQL5012` |
| `defpipe` expansion depth | 8 levels | `SQL2106` |
| Time expression | 512 bytes | `SQL1010` |
| Diagnostics in one validation response | 256 diagnostics, 64 KiB of text | `SQL1024` |

## Execution

| Limit | Value | Error |
| --- | --- | --- |
| Candidate rows one query may examine | No ceiling; the query deadline bounds a scan | `SQL5004` |
| Rows and bytes a pipeline holds | No fixed ceiling; charged to the Indexer's query memory, and moved to encrypted spill files on the Indexer's disk when memory is short | |
| Rows passed between Indexers for one pipeline (reduced rows for merging, or input gathered in one place) | 250,000 rows, 64 MiB | `SQL5002` |
| Columns in a pipeline result | 256 | `SQL5002` |
| Nesting depth of one cell value | 64 | |
| `streamstats` aggregate evaluations per stage | 16,777,216 | `SQL5002` |
| Warnings in one result | 256 | |
| Subsearch rows (`join`, `append`, `appendcols`, `IN [ ]`) | Indexer setting `query.subsearch_max_rows`, default 10,000, range 1 to 10,000,000 | `SQL5005` |
| `makeresults count=` | 1 to 10,000 | `SQL1012` |
| `retrieve k=` | 1 to 1,000 | `SQL3004` |
| `retrieve nprobe=` | 1 to 256 | `SQL3004` |

## Functions

| Limit | Value |
| --- | --- |
| Text returned by one scalar function | 8 MiB; longer results are null |
| Elements in a multivalue result | 100,000; larger results are null |
| `printf` precision | 1,024 |
| `spath` path | 64 KiB, 256 steps |
| JSON nodes parsed by `parse_json` and `spath` | 100,000 |
| `like()` pattern | 64 KiB |

## Indexer query settings

The Control Plane delivers these settings to each Indexer from its Indexer Policy. An operator changes them on the policy, in **Query & Ingest**. See [Manage Indexers](/docs/atlas/data-management/indexers.md).

A full lane, a realm at its cap or query memory in use never refuses a search: the search waits its turn, and the wait counts toward the query deadline.

| Policy setting | Default | Effect |
| --- | --- | --- |
| **Query timeout (ms)** (`query_timeout_ms`) | 30,000 ms | The query deadline, including the time a search waits to start. Past it, `SQL5004`; run the query as a background job instead. |
| **Job timeout (s)** (`query_job_timeout_seconds`) | 600 seconds | The deadline of a background job |
| **Max interactive** (`query_max_interactive`) | 16 concurrent interactive queries per Indexer | A search beyond it waits for a slot |
| **Max analytical** (`query_max_analytical`) | 4 concurrent analytical queries per Indexer | A search beyond it waits for a slot |
| **Memory budget (bytes, 0 = size from the Indexer's host)** (`query_mem_budget_bytes`) | `0`: sized from the Indexer's host, a quarter of its physical memory and at most half of what was free when the Indexer started, at least 256 MiB | Searches wait for memory, and spillable work moves to disk |
| **Tenant query cap (0=off)** (`query_realm_max_concurrent`) | `0`, no per-realm cap | A realm at its cap waits for one of its own queries to finish while other realms proceed |
| **Subsearch max rows** (`query_subsearch_max_rows`) | 10,000 | `SQL5005` |
| **Allow collect to write query results** (`query_allow_collect`) | Off | `collect` is refused |

## Related

* [Error codes](error-codes.md)
* [Pipelines](syntax/pipelines.md)
* [Performance](../guides/performance.md)
* [Errors and limits](../guides/errors-and-limits.md)
