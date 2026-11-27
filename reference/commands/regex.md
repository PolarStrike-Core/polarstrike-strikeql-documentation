---
description: "Keep or drop rows by matching a field against a regular expression with the regex command."
tags: [StrikeQL, Commands, Filtering]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# regex

`regex` keeps the rows whose field matches a regular expression. With `!=`, it keeps the rows that do not match. Use it on columns that exist only after earlier pipeline stages; in stage 0, `field =~ /pattern/` is cheaper.

## Syntax

{% code title="Syntax" %}
```strikeql
| regex <field>=/<pattern>/[flags]
| regex <field>!=/<pattern>/[flags]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<field>` | Yes | The field to test |
| `/<pattern>/` | Yes | The regular expression. `\/` is a literal slash. The pattern may also be written without slashes. |
| flags | No | `i`, `m`, `s`, each at most once. Any other flag is error `SQL1012`. |

An invalid pattern is a compile error. Matching is case-sensitive unless you add `i`.

## Examples

{% code title="Windows Data View | task actions that run from a user-writable folder" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4698, 4702)
| rex field=task.content "<Command>(?<task_command>[^<]+)</Command>"
| regex task_command=/\\(Users\\Public|AppData|Temp)\\/i
| fields @timestamp, device.hostname, task.name, task_command
```
{% endcode %}

{% code title="Linux sudo Data View | exclude package manager commands" %}
```strikeql
sudo.event = "elevate"
| regex process.cmd_line!=/^\/usr\/bin\/(apt|apt-get|dnf|yum)\b/
| stats count by actor.user.name, process.cmd_line
```
{% endcode %}

## Related

* [rex](rex.md)
* [Operators](../syntax/operators.md#regular-expressions)
* [where](where.md)
