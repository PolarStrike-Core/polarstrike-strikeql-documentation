---
description: "Split text into columns by literal delimiters with dissect, the fastest search-time extraction."
tags: [StrikeQL, Commands, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# dissect

`dissect` splits a text field on the literal text between `%{name}` placeholders. It uses no regular expressions, which makes it the cheapest extraction when the format is fixed. It shares its compiler with the ingest pipelines.

## Syntax

{% code title="Syntax" %}
```strikeql
| dissect [field=<field>] "<template>"
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `field=` | No | `_message` (version 2), `message` (version 1) | The input field. At most one option. |
| template | Yes | | One quoted template, last on the stage. `%{name}` captures text up to the next literal delimiter, `%{}` skips text, and the last placeholder takes the rest of the input. A template without a named placeholder is an error. |

## Behavior

* Captured values are strings.
* Rows that do not fit the template keep null in the capture columns.
* Execution profile: distributed per row.

## Examples

{% code title="Linux auditd Data View | record type and audit stamp" %}
```strikeql
audit.type = "EXECVE"
| dissect field=_message "type=%{record_type} msg=audit(%{audit_stamp}): %{}"
| stats count by record_type
```
{% endcode %}

{% code title="Linux auditd Data View | split the audit stamp into time and serial" %}
```strikeql
audit.type = "SYSCALL"
| dissect field=_message "type=%{} msg=audit(%{audit_epoch}:%{audit_serial}): %{}"
| eval audit_time = totimestamp(tonumber(audit_epoch))
| fields audit_time, audit_serial, device.hostname
```
{% endcode %}

## Related

* [grok](grok.md)
* [rex](rex.md)
* [extract and kv](extract.md)
