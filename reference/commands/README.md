---
description: "Find every StrikeQL command, its other names and what it does, grouped by job."
tags: [StrikeQL, Commands, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Commands

A command is one stage of a pipeline. Its name comes first, then its arguments: `| stats count by device.hostname`. Command names ignore letter case. As you type, the StrikeQL editor suggests command names and shows the arguments of the command under the cursor. See [Write queries in the editor](../../guides/query-editor.md).

## Sources

| Command | Also written | What it does |
| --- | --- | --- |
| [from](from.md) | `search` | Picks the Indexes to read, as the first stage only |
| [retrieve](retrieve.md) | | Finds the records closest to a text or vector, as the first stage only |
| [makeresults](makeresults.md) | | Replaces the rows with rows made up for testing |
| [inputlookup](inputlookup.md) | | Replaces the rows with the rows of a lookup table |

## Summaries and reports

| Command | Also written | What it does |
| --- | --- | --- |
| [stats](stats.md) | | Sums up rows into groups |
| [eventstats](eventstats.md) | | Adds group summaries to every row |
| [streamstats](streamstats.md) | | Adds running summaries in row order |
| [timechart](timechart.md) | | Sums up rows in fixed time buckets |
| [chart](chart.md) | | Sums up rows into a table of one field against another |
| [top and rare](top-and-rare.md) | | The most and least common values, with counts and shares |
| [bin](bin.md) | `bucket` | Rounds a number or time down to a step |

## Filter and shape

| Command | Also written | What it does |
| --- | --- | --- |
| [where](where.md) | | Keeps the rows where a condition is true |
| [eval](eval.md) | | Computes columns |
| [fields](fields.md) | `table` | Keeps or removes columns |
| [rename](rename.md) | | Renames columns |
| [sort](sort.md) | | Puts rows in order |
| [head and tail](head-and-tail.md) | `limit` for `head` | Keeps the first or last rows |
| [dedup](dedup.md) | | Removes rows with a repeated key |
| [fillnull](fillnull.md) | | Fills in missing values |
| [convert](convert.md) | | Changes the type of columns |
| [replace](replace.md) | | Replaces exact values in columns |
| [regex](regex.md) | | Keeps rows where a field matches, or does not match, a regular expression |

## Extract fields

| Command | Also written | What it does |
| --- | --- | --- |
| [rex](rex.md) | | Extracts the named groups of a regular expression |
| [grok](grok.md) | | Extracts fields with named patterns |
| [dissect](dissect.md) | | Extracts fields between fixed pieces of text |
| [extract](extract.md) | `kv` | Extracts `key=value` pairs |

## Lists of values

| Command | Also written | What it does |
| --- | --- | --- |
| [mvexpand](mvexpand.md) | | Makes one row for each item of a list |
| [makemv and nomv](makemv-and-nomv.md) | | Splits text into a list, or joins a list into text |

## Combine and correlate

| Command | Also written | What it does |
| --- | --- | --- |
| [transaction](transaction.md) | | Groups related events into sessions |
| [sequence](sequence.md) | | Finds events that happen in a set order for the same key |
| [join](join.md) | | Adds the columns of a subsearch on a shared key |
| [append and appendcols](append-and-appendcols.md) | | Adds the rows, or the columns, of a subsearch |

## Enrich and write

| Command | Also written | What it does |
| --- | --- | --- |
| [lookup](lookup.md) | | Adds columns from a lookup table |
| [iplocation](iplocation.md) | | Adds the country of an IPv4 address |
| [outputlookup](outputlookup.md) | | Writes the result into a lookup table |
| [collect](collect.md) | | Writes the result into an Index |

## Row calculations and report shapes

| Command | Also written | What it does |
| --- | --- | --- |
| [delta and autoregress](delta-and-autoregress.md) | | The change from, or a copy of, a value some rows earlier |
| [trendline](trendline.md) | | Moving averages |
| [foreach](foreach.md) | | Runs one `eval` for every matching column |
| [addtotals](addtotals.md) | | Adds a total of the number columns to each row |
| [transpose](transpose.md) | | Turns rows into columns |
| [untable and xyseries](untable-and-xyseries.md) | | Turns a table into rows of three, or rows of three into a table |

## Definitions and query control

| Command | Also written | What it does |
| --- | --- | --- |
| [let](let.md) | | Defines your own function |
| [defagg](defagg.md) | | Defines your own aggregate for `stats` |
| [defpipe](defpipe.md) | | Defines a pipeline piece you can reuse |
| [explain](explain.md) | | Returns the plan of the query instead of running it |
| `set` | | Picks the language version. See [Pipelines](../syntax/pipelines.md#language-version). |

## Where each command runs

A search can read from several Indexers at once. Each command runs in one of these ways:

| How it runs | What that means | Commands |
| --- | --- | --- |
| Reads the source | Starts the search on every Indexer that holds the data | `from`, `retrieve` |
| Changes the query only | Changes what the rest of the query means. No rows change. | `let`, `defagg`, `defpipe`, `set` |
| On each Indexer, row by row | Each Indexer works on its own rows | `where`, `eval`, `bin`, `regex`, `rex`, `grok`, `dissect`, `extract`, `mvexpand`, `makemv`, `nomv`, `addtotals`, `fields`, `rename`, `convert`, `replace`, `lookup`, `iplocation` |
| In one place | Needs every row together | `sort`, `head`, `tail`, `dedup`, `top`, `rare`, `delta`, `autoregress`, `trendline`, `transpose`, `untable`, `xyseries` |
| Split when it can be | Each Indexer works out part of the answer and the parts are combined, when the aggregates allow it | `stats`, `timechart`, `chart`, `eventstats`, `streamstats`, `transaction`, `fillnull`, `foreach` |
| By one owner | Runs as one piece of work | `sequence`, `join`, `append`, `appendcols`, `outputlookup`, `collect`, `inputlookup`, `makeresults`, `explain` |

Put the commands that run on each Indexer before the ones that run in one place, so each Indexer narrows its own rows first. See [Keep queries fast](../../guides/performance.md).

## Next steps

* [Pipelines](../syntax/pipelines.md)
* [Functions](../functions/README.md)
* [Expressions](../syntax/expressions.md)
