---
description: "Turn key=value text into columns while a query runs, with the StrikeQL extract command and its other name kv."
tags: [StrikeQL, Commands, extract, kv, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# extract

`extract`, also written `kv`, reads `key=value` pairs from a text field and writes each pair to a column named after its key.

## Syntax

{% code title="Syntax | the extract command" %}
```strikeql
| extract [field=<field>] [pairdelim=<text>] [kvdelim=<text>]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `field=<field>` | No | The text to read. `_message` by default. |
| `pairdelim=<text>` | No | The text between two pairs. One space by default. Quote it to use a space, a comma or a semicolon. |
| `kvdelim=<text>` | No | The text between a key and its value. `=` by default. |

Each option can appear once, and neither delimiter can be empty. Any other option is refused.

## Behavior

* The text is split at each `pairdelim`. Each piece is split once, at its first `kvdelim`. A piece without `kvdelim` is skipped.
* Keys and values are trimmed, and double quotes around a value are removed. Values are text.
* A value that itself contains `pairdelim` is cut there. With the default space, a value with spaces keeps only its first word.
* A column whose name is a key gets the value. A key that matches an existing column replaces its value in that row.
* `extract` runs on each Indexer, row by row.

## Examples

{% code title="Windows Data View | every key of the PowerShell engine details" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id = 400
| eval pairs = replace(winlog.event_data.param3, "\s+", " ")
| extract field=pairs
| stats count AS engines by HostName, EngineVersion
```
{% endcode %}

The engine details hold one `key=value` pair per line. The `eval` stage turns line breaks and tabs into spaces, so the default `pairdelim` finds each pair.

{% code title="Any Data View | pairs separated by semicolons" %}
```strikeql
*
| makeresults
| eval text = "user=svc-backup; role=operator; site=north"
| kv field=text pairdelim=";" kvdelim="="
| table user, role, site
```
{% endcode %}

## Next steps

* [rex](rex.md)
* [dissect](dissect.md)
* [grok](grok.md)
