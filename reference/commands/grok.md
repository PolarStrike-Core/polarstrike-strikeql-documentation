---
description: "Pull typed columns out of text while a query runs, with the StrikeQL grok command and its named patterns."
tags: [StrikeQL, Commands, grok, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# grok

`grok` matches a text field against a pattern built from named building blocks, such as `%{INT}` or `%{IP}`, and writes each capture to a column. It can turn a capture into a number as it extracts it. Ingest pipelines use the same patterns, so a pattern that works in a pack pipeline works here.

## Syntax

{% code title="Syntax | the grok command" %}
```strikeql
| grok [field=<field>] "<pattern>"
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `field=<field>` | No | The text to read. `_message` by default. It is the only option. |
| The pattern | Yes | One quoted pattern, last in the stage. It needs at least one capture. |

In the pattern:

| You write | It means |
| --- | --- |
| `%{NAME}` | Match the building block `NAME`, without keeping it |
| `%{NAME:column}` | Match it and keep it in `column`, as text |
| `%{NAME:column:int}` | Keep it as a whole number. `:float` keeps a decimal number, `:string` keeps text. |
| Any other text | A regular expression, matched as written |

## Building blocks

| Kind | Names |
| --- | --- |
| Text | `WORD`, `NOTSPACE`, `SPACE`, `DATA` (as little as possible), `GREEDYDATA` (as much as possible), `QUOTEDSTRING`, `QS`, `UUID`, `USERNAME`, `USER`, `LOGLEVEL` |
| Numbers | `INT`, `POSINT`, `NONNEGINT`, `BASE10NUM`, `NUMBER` |
| Network | `IPV4`, `IPV6`, `IP`, `HOSTNAME`, `IPORHOST`, `PORT`, `MAC` |
| Paths and addresses | `PATH`, `URIPATH`, `URIPARAM`, `URIPATHPARAM`, `URIPROTO`, `URIHOST`, `URI`, `EMAILLOCALPART`, `EMAILADDRESS` |
| Time | `YEAR`, `MONTHNUM`, `MONTHDAY`, `HOUR`, `MINUTE`, `SECOND`, `TIME`, `TIMESTAMP_ISO8601`, `HTTPDATE` |
| Web | `HTTPMETHOD`, `HTTPVERSION`, `COMMONAPACHELOG`, `COMBINEDAPACHELOG` |

An unknown name, or a type other than `int`, `float` or `string`, is refused.

## Behavior

* The pattern matches anywhere in the text unless it starts with `^` or ends with `$`.
* A row whose text does not match keeps its columns as they were. A new column stays empty in that row.
* `grok` runs on each Indexer, row by row.

## Examples

{% code title="Windows Data View | the range of record numbers in each Windows log" %}
```strikeql
winlog.channel IN ("System", "Application")
| grok field=event.original "<EventRecordID>%{INT:record_number:int}</EventRecordID>"
| stats min(record_number) AS first_record, max(record_number) AS last_record, count AS records by winlog.channel
```
{% endcode %}

{% code title="Windows Data View | the highest PowerShell sequence number on each host" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id = 400
| grok field=winlog.event_data.param3 "SequenceNumber=%{INT:sequence:int}"
| stats max(sequence) AS highest_sequence, count AS engines by device.hostname
```
{% endcode %}

## Next steps

* [rex](rex.md)
* [dissect](dissect.md)
* [extract](extract.md)
