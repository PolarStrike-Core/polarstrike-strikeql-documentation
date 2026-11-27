---
description: "Chain StrikeQL commands with the pipe, write subsearches, and follow the placement rules for source, declaration and write commands."
tags: [StrikeQL, Syntax, Pipeline]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Pipelines

A pipeline is stage 0 followed by commands separated by `|`. Each command receives the table that the previous stage produced (columns and rows) and returns a new table.

{% code title="Syntax" %}
```strikeql
<stage 0 filter> | <command> <arguments> | <command> <arguments> ...
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | denied traffic, top sources" %}
```strikeql
log_type = "traffic" AND disposition IN ("denied", "dropped")
| stats count AS denials, dc(dst_endpoint.port) AS ports by src_endpoint.ip
| where ports >= 20
| sort -denials
| head 25
```
{% endcode %}

## Stage framing

* Only a top-level `|` separates stages. A `|` inside a string, a quoted identifier, a regular expression, parentheses or brackets is data. `||` is the boolean OR.
* Stage 0 is always a filter. Write `*` when you only want to aggregate. Its optional `from`, `search` or `retrieve` source head and `earliest=` and `latest=` bounds belong to stage 0.
* A stage with nothing after `|` is error `SQL1015`.
* Command names and their aliases are case-insensitive. An unknown command is error `SQL1001`.
* A command's top-level commas separate its operands. An empty operand, as in `fields a,,b`, is error `SQL1018`.

## Rows and columns

Rows start as the matched records. Each record's fields become columns, including metadata fields that the Data View displays. Commands then add columns (`eval`, `rex`, `lookup`), remove them (`fields -`), aggregate rows (`stats`, `timechart`), or reorder them (`sort`).

* A field that a row does not have is null in that row.
* A multivalue cell holds an ordered array of values. See [Data types](../data-types.md#multivalue).
* A pipeline result has at most 256 columns. See [Limits](../limits.md).

## Command clauses

Some commands own keyword clauses such as `BY`, `AS`, `OVER`, `OUTPUT`, `WITH`, `IN`, `THEN`, `UNTIL`, `WITHIN` and `KEEP`. The compiler checks every clause shell before the command runs:

| Rule | Error |
| --- | --- |
| A required clause is missing, such as `OVER` in `chart` | `SQL1013` |
| A clause that may appear once appears twice | `SQL1012` |
| A prefix clause is not first, such as `BY` in `transaction` | `SQL1012` |
| Clauses are out of order, such as `BY` before `AS` in `stats` | `SQL1012` |
| A clause the command does not have | `SQL2004` |

## Placement rules

| Command | Rule | Error |
| --- | --- | --- |
| `from`, `search`, `retrieve` | Only as the first stage of a query or subsearch | `SQL1017` |
| `set version=N` | Any stage after stage 0, at most once per query | `SQL2003` |
| `let`, `defagg`, `defpipe` | Before the stages that use the definition | Compile error; `SQL1002` for a `let` function called too early |
| `explain` | The last stage (`SQL1012` otherwise), in the top-level query only (`SQL3013` inside a subsearch) | `SQL1012`, `SQL3013` |
| `collect`, `outputlookup` | Exactly one, as the last stage, never inside a subsearch, never together with `explain` | Compile error; `SQL4005` with `explain` |

## Subsearches

A subsearch is a complete query in square brackets, with its own stage 0 and pipeline. These constructs take one:

| Construct | Example |
| --- | --- |
| `join` | `join actor.user.name [ ... ]` |
| `append` | `append [ ... ]` |
| `appendcols` | `appendcols [ ... ]` |
| Subsearch membership | `src_endpoint.ip IN [ ... ]` |

* A subsearch inherits the query's language version and model snapshot.
* A subsearch result larger than the Indexer setting `query.subsearch_max_rows` (default 10,000) is an error. StrikeQL never uses a truncated subsearch.
* Nesting is bounded: a query's tree of subsearches may be at most 8 levels deep (error `SQL5011`) and 256 nodes in total (error `SQL5012`).

{% code title="Windows Data View | successful logons from addresses with many failures" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| stats count AS logons, values(actor.user.name) AS accounts by src_endpoint.ip
| join src_endpoint.ip [ winlog.channel = "Security" AND winlog.event_id = 4625 | stats count AS failures by src_endpoint.ip | where failures >= 20 ]
| sort -failures
```
{% endcode %}

## Limits

| Limit | Value | Error |
| --- | --- | --- |
| Authored query size | 4,096 UTF-8 bytes | `SQL1023` |
| Query size after macro expansion | 65,536 UTF-8 bytes | `SQL1026` |
| Tokens in the whole query | 256 | `SQL1027` |
| Commands after macro and `defpipe` expansion | 256 | `SQL5007` |

## Related

* [Commands](../commands/README.md)
* [Expressions](expressions.md)
* [Limits](../limits.md)
* [Pipelines in practice](../../guides/pipelines-in-practice.md)
