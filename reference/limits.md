---
description: "Know every StrikeQL size, depth, row, column and time limit, and what happens when a query reaches one."
tags: [StrikeQL, Limits, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Limits

Every StrikeQL query runs inside fixed limits. A query that goes over one is refused, with a message that names the limit. StrikeQL never cuts a result short to stay inside a limit without telling you. [Error codes](error-codes.md) lists the code each limit reports in **Copy error details**.

## Query text

| Limit | Value |
| --- | --- |
| Query as written | 4,096 bytes of UTF-8 text |
| Query after macros are expanded | 65,536 bytes |
| Tokens in the whole query, all stages | 256 |
| Commands after macros and `defpipe` are expanded | 256 |
| Nesting of parentheses and `NOT` in a filter | 64 levels |
| Nesting of an expression | 32 levels |
| Parts of one expression | 4,096 |
| Depth of nested subsearches | 8 levels |
| Subsearches in one query | 256 |
| Depth of nested `defpipe` calls | 8 levels |
| One time expression | 512 bytes |
| Messages in one check of the query | 256 messages, 64 KiB of text |

The StrikeQL editor shows the size of the query once it comes close to 4,096 bytes, and stops accepting text at the limit.

## Running a query

| Limit | Value |
| --- | --- |
| Records one query may read | No fixed limit. The query timeout bounds how long it reads. |
| Rows and bytes a pipeline holds | No fixed limit. The Indexer counts them against its query memory and moves them to encrypted files on its own disk when memory is short. |
| Rows passed between Indexers for one pipeline | 250,000 rows and 64 MiB |
| Columns in a pipeline result | 256 |
| Nesting inside one cell | 64 levels |
| `streamstats` calculations in one stage | 16,777,216 |
| Warnings in one result | 256 |
| Rows from one `join`, `append` or `appendcols` subsearch | No fixed limit. They count against the query memory, like the rows of the pipeline. |
| Values from one `IN [ ]` subsearch or one `IN lookup()` | 64 KiB, counted on every row before repeated values are removed, each value as its length plus 2 bytes |
| Rows that **Discover**, dashboard panels and Detection Rules receive from a pipeline | 1,000 |
| `makeresults count=` | 1 to 10,000 |
| `retrieve k=` | 1 to 1,000 |
| `retrieve nprobe=` | 1 to 256 |

## Functions

| Limit | Value |
| --- | --- |
| Text that one function returns | 8 MiB; a longer result is null |
| Items in a multivalue result | 100,000; a larger result is null |
| `printf` precision | 1,024 |
| `spath` path | 64 KiB and 256 steps |
| JSON parts that `parse_json` and `spath` read | 100,000 |
| `like()` pattern | 64 KiB |

## Indexer Policy query settings

Each Indexer receives these settings from its Indexer Policy. An operator changes them under **Query & Ingest** on the policy. See [Manage Indexers](/docs/atlas/data-management/indexers.md).

A busy Indexer never refuses a search for want of a slot or memory. The search waits its turn, and the wait counts toward the query timeout.

| Setting | Default | Effect |
| --- | --- | --- |
| **Query timeout (ms)** | 30,000 | How long a search may wait and run. Past it the search ends with "The query ran out of time"; run it as a background job instead. |
| **Job timeout (s)** | 600 | How long a background job may run |
| **Max interactive** | 16 | Short searches that run at the same time on one Indexer. Others wait. |
| **Max analytical** | 4 | Long searches that run at the same time on one Indexer. Others wait. |
| **Memory budget (bytes, 0 = size from the Indexer's host)** | 0: a quarter of the host's memory, at most half of what was free when the Indexer started, and at least 256 MiB | Searches wait for memory, and large work moves to disk |
| **Tenant query cap (0=off)** | 0: no cap | A realm at its cap waits for one of its own searches to finish, while other realms go ahead |
| **Subsearch max rows** | 10,000 | A size hint the Indexer uses to plan subsearches. It does not cut short or refuse a subsearch. |
| **Allow collect to write query results** | Off | While off, `collect` is refused |

A search counts as short (interactive) when it reads 2 hours or less from named Indexes. A longer window, an open window or a wildcard Index makes it long (analytical).

## Next steps

* [Error codes](error-codes.md)
* [Pipelines](syntax/pipelines.md)
* [Keep queries fast](../guides/performance.md)
* [Fix query errors and refusals](../guides/errors-and-limits.md)
