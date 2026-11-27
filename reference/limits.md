---
description: "Know every StrikeQL size, depth, row, column and resource limit and the error each one returns."
tags: [StrikeQL, Limits, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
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
| Candidate rows one query may examine | 10,000,000 | `SQL5003` |
| Rows held by a pipeline at once | 250,000 | `SQL5002` |
| Pipeline working set | 64 MiB | `SQL5002` |
| Columns in a pipeline result | 256 | `SQL5002` |
| Nesting depth of one cell value | 64 | `SQL5002` |
| `streamstats` aggregate evaluations per stage | 16,777,216 | `SQL5002` |
| `timechart` and `chart` pivot cells | 16,777,216 | `SQL5002` |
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

These defaults come from the Indexer configuration that the Control Plane delivers. An operator can change them.

| Setting | Default | Effect when exceeded |
| --- | --- | --- |
| `query.query_timeout_seconds` | 30 seconds | `SQL5004`; run the query as a background job instead |
| `query.max_interactive` | 256 concurrent interactive queries | `SQL5001` |
| `query.max_analytical` | 8 concurrent analytical queries | `SQL5001` |
| `query.memory_budget_mb` | 1,024 MiB shared by running queries | `SQL5002` |
| `query.realm_max_concurrent` | 0 (no per-realm cap) | `SQL5001` |
| `query.allow_collect` | `false` | `collect` is refused |

## Related

* [Error codes](error-codes.md)
* [Pipelines](syntax/pipelines.md)
* [Performance](../guides/performance.md)
* [Errors and limits](../guides/errors-and-limits.md)
