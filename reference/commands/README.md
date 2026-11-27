---
description: "Find every StrikeQL pipeline command by purpose, with its aliases and execution profile."
tags: [StrikeQL, Commands, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Commands

A command is one pipeline stage. Its name comes first, then its arguments: `| stats count by device.hostname`. Names and aliases are case-insensitive. This list matches the compiler's command registry; the Console reads the same registry for completion and signature help.

## Sources

| Command | Aliases | Summary |
| --- | --- | --- |
| [from](from.md) | `search` | Select authorized Indexes as the query source (stage 0 only) |
| [retrieve](retrieve.md) | | Rank vector, keyword or hybrid candidates as the source (stage 0 only, version 2) |
| [makeresults](makeresults.md) | | Replace the rows with synthetic rows for testing expressions |
| [inputlookup](inputlookup.md) | | Replace the rows with the rows of a lookup table |

## Aggregation and reporting

| Command | Aliases | Summary |
| --- | --- | --- |
| [stats](stats.md) | | Aggregate rows into groups |
| [eventstats](eventstats.md) | | Add group aggregates to every row |
| [streamstats](streamstats.md) | | Running aggregates in row order |
| [timechart](timechart.md) | | Aggregate over fixed time buckets |
| [chart](chart.md) | | Two-dimensional pivot over a field |
| [top and rare](top-and-rare.md) | | Most and least common values with counts and percentages |
| [bin](bin.md) | `bucket` | Floor a number or timestamp to a span |

## Filtering and shaping

| Command | Aliases | Summary |
| --- | --- | --- |
| [where](where.md) | | Keep rows whose predicate is true |
| [eval](eval.md) | | Compute columns |
| [fields](fields.md) | `table` | Keep or remove columns |
| [rename](rename.md) | | Rename columns |
| [sort](sort.md) | | Order rows |
| [head and tail](head-and-tail.md) | `limit` (for `head`) | Keep the first or last rows |
| [dedup](dedup.md) | | Remove duplicate rows by key |
| [fillnull](fillnull.md) | | Replace null values |
| [convert](convert.md) | | Convert columns to number, string, boolean or timestamp |
| [replace](replace.md) | | Replace one exact value in a column |
| [regex](regex.md) | | Keep rows whose field matches, or does not match, a regular expression |

## Extraction

| Command | Aliases | Summary |
| --- | --- | --- |
| [rex](rex.md) | | Extract named regex capture groups |
| [grok](grok.md) | | Extract fields with named grok patterns |
| [dissect](dissect.md) | | Extract fields by literal delimiters |
| [extract](extract.md) | `kv` | Extract `key=value` pairs |

## Multivalue

| Command | Aliases | Summary |
| --- | --- | --- |
| [mvexpand](mvexpand.md) | | One row per element of a multivalue |
| [makemv and nomv](makemv-and-nomv.md) | | Split text into a multivalue, or join a multivalue into text |

## Correlation and combination

| Command | Aliases | Summary |
| --- | --- | --- |
| [transaction](transaction.md) | | Group related events into sessions |
| [sequence](sequence.md) | | Detect an ordered chain of events per key |
| [join](join.md) | | Join a subsearch on a key |
| [append and appendcols](append-and-appendcols.md) | | Stack subsearch rows, or attach subsearch columns by position |

## Enrichment and writes

| Command | Aliases | Summary |
| --- | --- | --- |
| [lookup](lookup.md) | | Enrich rows from a lookup table |
| [iplocation](iplocation.md) | | Add country columns for an IPv4 field |
| [outputlookup](outputlookup.md) | | Write the result into a lookup table |
| [collect](collect.md) | | Write the result into an Index |

## Row analytics and report shapes

| Command | Aliases | Summary |
| --- | --- | --- |
| [delta and autoregress](delta-and-autoregress.md) | | Difference from, or copy of, a value N rows earlier |
| [trendline](trendline.md) | | Moving averages |
| [foreach](foreach.md) | | Run an `eval` template for every matching column |
| [addtotals](addtotals.md) | | Per-row total of numeric columns |
| [transpose](transpose.md) | | Turn rows into columns |
| [untable and xyseries](untable-and-xyseries.md) | | Unpivot a matrix, or pivot triples into a matrix |

## Definitions and query control

| Command | Aliases | Summary |
| --- | --- | --- |
| [let](let.md) | | Define a scalar function |
| [defagg](defagg.md) | | Define a compound aggregate for `stats` |
| [defpipe](defpipe.md) | | Define a reusable pipeline fragment |
| [set](set.md) | | Select the language version |
| [explain](explain.md) | | Return the plan instead of executing |

## Execution profiles

The registry also publishes how each command runs across several Indexers. The editor shows this as a label.

| Profile | Meaning | Commands |
| --- | --- | --- |
| Distributed source | Establishes the input | `from`, `retrieve` |
| Compile time | Changes compiler scope only; no rows change | `let`, `defagg`, `defpipe`, `set` |
| Distributed per row | Each Indexer evaluates its own rows | `where`, `eval`, `bin`, `regex`, `rex`, `grok`, `dissect`, `extract`, `mvexpand`, `makemv`, `nomv`, `addtotals`, `fields`, `rename`, `convert`, `replace`, `lookup`, `iplocation` |
| Global coordinator stage | Needs all rows in one place | `sort`, `head`, `tail`, `dedup`, `top`, `rare`, `delta`, `autoregress`, `trendline`, `transpose`, `untable`, `xyseries` |
| Distributed when reducible | Each Indexer computes partial state that a coordinator merges, when the aggregates allow it | `stats`, `timechart`, `chart`, `eventstats`, `streamstats`, `transaction`, `fillnull`, `foreach` |
| Single execution owner | Runs under one owner | `sequence`, `join`, `append`, `appendcols`, `outputlookup`, `collect`, `inputlookup`, `makeresults`, `explain` |

## Related

* [Pipelines](../syntax/pipelines.md)
* [Functions](../functions/README.md)
* [Expressions](../syntax/expressions.md)
