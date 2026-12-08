---
description: "Pull new columns out of text while a query runs, with the StrikeQL rex command and named groups in a regular expression."
tags: [StrikeQL, Commands, rex, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# rex

`rex` matches a regular expression against a text field and writes each named group to a column of the same name. Use it to pull a value out of a message or raw event that the pack did not parse into its own field.

## Syntax

{% code title="Syntax | the rex command" %}
```strikeql
| rex [field=<field>] "<regular expression with (?<name>...) groups>"
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `field=<field>` | No | The text to read. `_message` by default. It can appear once. |
| The pattern | Yes | One quoted regular expression, last in the stage. It needs at least one named group, `(?<name>...)`. Each group name becomes a column, so it must be a valid field name. |

Write the pattern in double or single quotes. A pattern between slashes, `/.../`, is refused here. Inside the quotes, only `\"` and `\\` are read as escapes: every other backslash reaches the regular expression as written, so `"\d+"` and `"\S+"` work. To match one literal backslash, write `\\\\`.

## Behavior

* The pattern matches anywhere in the text unless you anchor it with `^` or `$`. Letter case matters unless the pattern starts with `(?i)`.
* Only the first match in each row is used.
* A row whose text does not match keeps its columns as they were. A new column stays empty in that row.
* Captured values are text. Convert them with `tonumber()` or [convert](convert.md) to compare them as numbers.
* `rex` runs on each Indexer, row by row.

## Examples

{% code title="Windows Data View | why WMI operations failed, from the raw event" %}
```strikeql
winlog.channel = "Microsoft-Windows-WMI-Activity/Operational" AND winlog.event_id = 5858
| rex field=event.original "<ResultCode>(?<result_code>[^<]+)</ResultCode>"
| stats count AS failures by result_code
| sort -failures
```
{% endcode %}

{% code title="Windows Data View | PowerShell hosts and engine versions" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id = 400
| rex field=winlog.event_data.param3 "HostName=(?<host_name>\S+)"
| rex field=winlog.event_data.param3 "EngineVersion=(?<engine_version>\S+)"
| stats count AS engines by host_name, engine_version
```
{% endcode %}

{% code title="Windows Data View | application names from the program path of firewall events" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" AND winlog.event_id = 2097
| rex field=winlog.event_data.ApplicationPath "(?i)\\\\(?<program>[^\\\\]+\.exe)$"
| stats count AS rules by program
| sort -rules
```
{% endcode %}

## Next steps

* [grok](grok.md)
* [dissect](dissect.md)
* [regex](regex.md)
* [String functions](../functions/string.md)
