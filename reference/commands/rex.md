---
description: "Extract new columns from text at search time with rex and named regular expression capture groups."
tags: [StrikeQL, Commands, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# rex

`rex` applies a regular expression to a text field and writes every named capture group to a column of the same name. Rows where the pattern does not match keep null in those columns.

## Syntax

{% code title="Syntax" %}
```strikeql
| rex [field=<field>] "<regex with (?<name>...) groups>"
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `field=` | No | `_message` (version 2), `message` (version 1) | The input field. May appear once. |
| pattern | Yes | | One quoted string, last on the stage, in double or single quotes. It must contain at least one named group `(?<name>...)`. |

{% hint style="warning" %}
The pattern must be quoted. A slash-delimited `/.../` literal is not accepted by `rex`. Inside the quotes, `\"` and `\\` are decoded and every other escape reaches the regex engine unchanged, so `"\d+"` works as written.
{% endhint %}

## Behavior

* Each group name must be a valid field name; it becomes the output column.
* Captured values are strings. Convert them with `tonumber()` or `convert` when you need numbers.
* Execution profile: distributed per row.

## Examples

{% code title="Windows Data View | command and arguments of new scheduled tasks (from the Windows persistence dashboard)" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4698, 4702)
| rex field=task.content "<Command>(?<task_command>[^<]+)</Command>"
| rex field=task.content "<Arguments>(?<task_arguments>[^<]+)</Arguments>"
| fields @timestamp, device.hostname, task.name, task_command, task_arguments
```
{% endcode %}

{% code title="Windows Data View | RDP sessions from the raw event XML (from the Windows remote access dashboard)" %}
```strikeql
winlog.channel = "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational" AND winlog.event_id IN (21, 24, 25)
| rex field=event.original "<User>(?<session_user>[^<]+)</User>"
| rex field=event.original "<Address>(?<session_address>[^<]+)</Address>"
| stats count AS events by device.hostname, session_user, session_address
```
{% endcode %}

## Related

* [grok](grok.md)
* [dissect](dissect.md)
* [regex](regex.md)
