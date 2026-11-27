---
description: "Turn key=value text into columns at search time with extract and its alias kv."
tags: [StrikeQL, Commands, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# extract and kv

`extract` (alias `kv`) reads `key=value` pairs from a text field and writes each pair to a column named after the key.

## Syntax

{% code title="Syntax" %}
```strikeql
| extract [field=<field>] [pairdelim=<text>] [kvdelim=<text>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `field=` | No | `_message` (version 2), `message` (version 1) | The input field |
| `pairdelim=` | No | a space | Text between pairs. Quote it to use a space, comma or semicolon. |
| `kvdelim=` | No | `=` | Text between a key and its value |

Each option may appear once, and both delimiters must be non-empty. Any other option is an error.

## Behavior

* The input is split on `pairdelim`, each piece is split once on `kvdelim`, and pieces without `kvdelim` are skipped.
* Values are trimmed and surrounding double quotes are removed. Values are strings.
* Execution profile: distributed per row.

## Examples

{% code title="Linux auditd Data View | every key of a SYSCALL record" %}
```strikeql
audit.type = "SYSCALL"
| extract field=_message
| stats count by syscall, success, exit
```
{% endcode %}

{% code title="Linux sudo Data View | the semicolon-separated sudo fields" %}
```strikeql
sudo.event = "elevate"
| kv field=_message pairdelim=" ; " kvdelim="="
| stats count by USER, PWD
```
{% endcode %}

## Related

* [rex](rex.md)
* [dissect](dissect.md)
* [grok](grok.md)
