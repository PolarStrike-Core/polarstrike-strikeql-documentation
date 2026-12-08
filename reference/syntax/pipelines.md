---
description: "Chain StrikeQL commands with the pipe, write subsearches, and follow the rules for where source, definition and write commands may stand."
tags: [StrikeQL, Syntax, Pipeline]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Pipelines

A pipeline is a filter followed by commands, each after a `|`. Each command receives the table the stage before it produced, columns and rows, and returns a new table.

{% code title="Syntax | a filter, then one command per stage" %}
```strikeql
<filter>
| <command> <arguments>
| <command> <arguments> ...
```
{% endcode %}

{% code title="Windows Data View | Application log providers with ten or more errors" %}
```strikeql
winlog.channel = "Application" AND winlog.level IN (1, 2)
| stats count AS errors, dc(winlog.event_id) AS event_ids by metadata.product.name
| where errors >= 10
| sort -errors
| head 25
```
{% endcode %}

## Stages

* Only a `|` outside strings, quoted names, regular expressions, parentheses and brackets starts a new stage. `||` is the boolean OR.
* The first stage is always a filter. Write `*` when you only want to summarize. An optional `from`, `search` or `retrieve` source and the `earliest=` and `latest=` bounds belong to the first stage.
* A stage with nothing after its `|` is refused.
* Command names ignore letter case. An unknown command is refused, with a suggestion when a command has a similar name.
* Commas separate the parts of a command. An empty part, as in `fields a,,b`, is refused.

## Rows and columns

Rows start as the matched records. The fields of each record become columns, including the record fields that the Data View shows. Commands then add columns (`eval`, `rex`, `lookup`), remove them (`fields -`), summarize rows (`stats`, `timechart`) or reorder them (`sort`).

* A field that a row does not have is empty (null) in that row.
* A cell can hold several values, in order. See [Data types](../data-types.md#multivalue).
* A pipeline result has at most 256 columns. See [Limits](../limits.md).

## Command clauses

Some commands have keyword clauses, such as `BY`, `AS`, `OVER`, `OUTPUT`, `WITH`, `IN`, `THEN`, `UNTIL`, `WITHIN` and `KEEP`. Each command page lists its clauses. The editor refuses a query when:

* a required clause is missing, such as `OVER` in `chart`,
* a clause that may appear once appears twice,
* a clause that must come first does not, such as `BY` in `transaction`,
* clauses are out of order, such as `BY` before `AS` in `stats`,
* a clause does not belong to the command.

## Where commands may stand

| Command | Rule |
| --- | --- |
| `from`, `search`, `retrieve` | Only at the start of a query or of a subsearch |
| `let`, `defagg`, `defpipe` | Before the stages that use what they define |
| `explain` | Only as the last stage, and only in the main query, not in a subsearch |
| `collect`, `outputlookup` | At most one, as the last stage, never inside a subsearch and never together with `explain` |
| `set version=N` | Any stage; it changes no rows |

## Subsearches

A subsearch is a complete query in square brackets, with its own filter and pipeline. These commands and operators take one:

| Construct | Example |
| --- | --- |
| `join` | `join device.hostname [ ... ]` |
| `append` | `append [ ... ]` |
| `appendcols` | `appendcols [ ... ]` |
| Subsearch membership | `device.hostname IN [ ... ]` |

* A subsearch reads the same Data View as the main query, unless it starts with `from`.
* StrikeQL never uses a cut-short subsearch. `join`, `append` and `appendcols` use the complete result of their subsearch, and its rows count against the query memory. The values of an `IN [ ]` subsearch can total at most 64 KiB; see [Operators](operators.md#membership-from-a-subsearch).
* Subsearches can nest up to 8 levels deep, with at most 256 subsearches in one query.

{% code title="Windows Data View | hosts with application crashes, next to their System errors" %}
```strikeql
winlog.channel = "Application" AND winlog.event_id = 1000
| stats count AS crashes by device.hostname
| join device.hostname [
    winlog.channel = "System" AND winlog.level IN (1, 2)
    | stats count AS system_errors by device.hostname
  ]
| sort -crashes
```
{% endcode %}

## Language version

A query runs with the current version of StrikeQL. A stage `set version=N` pins the version a saved query was written for. Under an older version, commands and functions added later are refused with "is not available in this query". You do not need `set` for new queries.

## Limits

| Limit | Value |
| --- | --- |
| Query as written | 4,096 bytes of UTF-8 text |
| Query after macros are expanded | 65,536 bytes |
| Tokens in the whole query | 256 |
| Commands after macros and `defpipe` are expanded | 256 |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| unknown pipeline command 'hed' | A command name is misspelled | Use the name the hint suggests, here `head` |
| empty pipeline stage | The query ends with `\|`, or has `\| \|` | Remove the extra `\|`, or add a command after it |
| A message that the source head must be the first stage | `from` or `retrieve` stands after a `\|` | Move it to the start of the query or of the subsearch |
| A message that `explain` must be the last stage | A command follows `explain` | Move `explain` to the end |
| A message that the subsearch returned too many rows | The subsearch found more rows than the Indexer allows | Narrow or summarize the subsearch |

## Next steps

* [Commands](../commands/README.md)
* [Expressions](expressions.md)
* [Limits](../limits.md)
* [Build tables and charts with pipelines](../../guides/pipelines-in-practice.md)
