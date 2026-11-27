---
description: "Extract typed columns at search time with grok and the same named pattern library as ingest pipelines."
tags: [StrikeQL, Commands, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# grok

`grok` matches a text field against a grok pattern and writes each named capture to a column. It uses the same grok compiler and pattern library as the ingest pipelines, so a pattern that works in a pack pipeline works here.

## Syntax

{% code title="Syntax" %}
```strikeql
| grok [field=<field>] "<pattern>"
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `field=` | No | `_message` (version 2), `message` (version 1) | The input field. At most one option. |
| pattern | Yes | | One quoted pattern, last on the stage. `%{PATTERN:name}` captures into `name`; `%{PATTERN:name:int}` and `%{PATTERN:name:float}` convert the capture. A pattern without any capture is an error. |

## Behavior

* Captures with `:int` or `:float` are numbers; other captures are strings.
* Rows where the pattern does not match keep null in the capture columns.
* Execution profile: distributed per row.

## Examples

{% code title="Linux auditd Data View | record type and serial from the raw audit line" %}
```strikeql
audit.type = "SYSCALL"
| grok field=_message "type=%{WORD:record_type} msg=audit\(%{NUMBER:audit_time}:%{INT:audit_serial:int}\)"
| stats count, max(audit_serial) AS last_serial by device.hostname, record_type
```
{% endcode %}

{% code title="Linux auditd Data View | syscall number and result" %}
```strikeql
audit.type = "SYSCALL"
| grok field=_message "syscall=%{INT:syscall_number:int} success=%{WORD:syscall_success}"
| stats count by syscall_number, syscall_success
```
{% endcode %}

## Related

* [rex](rex.md)
* [dissect](dissect.md)
* [extract and kv](extract.md)
