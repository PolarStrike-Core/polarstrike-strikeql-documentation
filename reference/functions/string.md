---
description: "Change and inspect text in StrikeQL with lower, upper, trim, substr, len, replace, split, strcat and the URL and Base64 functions."
tags: [StrikeQL, Functions, String]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# String functions

String functions accept any value and work on its text. They count and cut by characters, not bytes. A result longer than 8 MiB is null.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `lower(value: any)` | string | The text in lowercase | `lower(application.name)` |
| `upper(value: any)` | string | The text in uppercase | `upper(device.hostname)` |
| `trim(value: any)` | string | Removes spaces, tabs and line breaks at both ends | `trim(winlog.event_data.ScriptBlockText)` |
| `ltrim(value: any)` | string | Removes them at the start | `ltrim(process.cmd_line)` |
| `rtrim(value: any)` | string | Removes them at the end | `rtrim(process.cmd_line)` |
| `substr(value: any, start: int, length?: int)` | string | The characters from `start`, counted from 1. A negative `start` counts from the end. Without `length`, up to the end. | `substr(winlog.event_data.ScriptBlockText, 1, 80)` |
| `len(value: any)` | int | The number of characters | `len(winlog.event_data.ScriptBlockText)` |
| `replace(value: any, pattern: string, replacement: string)` | string | Replaces every match of a regular expression. The replacement can use a captured group as `$1` or `${name}`. An invalid pattern gives null. | `replace(winlog.event_data.ApplicationPath, "^.*\\\\", "")` |
| `split(value: any, delimiter: string)` | `array<string>` | Splits the text at each copy of the delimiter, taken as plain text, into a multivalue | `split(winlog.event_data.LocalPorts, ",")` |
| `strcat(value: any, ...)` | string | Joins the text of all arguments | `strcat(winlog.channel, ":", winlog.event_id)` |
| `urlencode(value: any)` | string | Percent-encodes every byte except letters, digits and `- _ . ~` | `urlencode(winlog.event_data.url)` |
| `urldecode(value: any)` | string | Decodes percent-encoding. Invalid input gives null. | `urldecode(winlog.event_data.url)` |
| `base64encode(value: any)` | string | The standard Base64 form of the text | `base64encode(application.name)` |
| `base64decode(value: any)` | string | Decodes standard Base64 into text. Text that is not Base64, or that does not decode to UTF-8 text, gives null. | `base64decode(encoded)` |

{% hint style="info" %}
In a quoted pattern, a backslash needs a second backslash, so `\\\\` in the query is one backslash in the regular expression, which matches one backslash in the value. See [Values and quoting](../syntax/values-and-quoting.md#windows-paths).
{% endhint %}

## Examples

{% code title="Windows Data View | program names from firewall paths" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" AND isnotnull(winlog.event_data.ApplicationPath)
| eval program = lower(replace(winlog.event_data.ApplicationPath, "^.*\\\\", ""))
| stats count by program
| sort -count
| head 10
```
{% endcode %}

{% code title="Windows Data View | the longest PowerShell script blocks" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
| eval block_length = len(winlog.event_data.ScriptBlockText), first_line = substr(winlog.event_data.ScriptBlockText, 1, 80)
| sort -block_length
| fields @timestamp, device.hostname, block_length, first_line
| head 10
```
{% endcode %}

{% code title="Any Data View | encode and decode a value" %}
```strikeql
*
| makeresults
| eval encoded = base64encode("Get-Service"), decoded = base64decode(encoded), escaped = urlencode("a b&c")
```
{% endcode %}

## Next steps

* [Conditional functions](conditional.md)
* [Structured data functions](structured-data.md)
* [rex](../commands/rex.md)
