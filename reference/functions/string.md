---
description: "Transform and inspect text in StrikeQL with lower, upper, trim, substr, len, replace, split, strcat and the URL and Base64 codecs."
tags: [StrikeQL, Functions, String]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# String functions

String functions accept any value and work on its text form. They count and slice by Unicode characters, not bytes. A result longer than 8 MiB is null.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `lower(value: any)` | string | Lowercase | `lower(actor.user.name)` |
| `upper(value: any)` | string | Uppercase | `upper(device.hostname)` |
| `trim(value: any)` | string | Remove leading and trailing whitespace | `trim(winlog.event_data.SubjectUserName)` |
| `ltrim(value: any)` | string | Remove leading whitespace | `ltrim(process.cmd_line)` |
| `rtrim(value: any)` | string | Remove trailing whitespace | `rtrim(process.cmd_line)` |
| `substr(value: any, start: int, length?: int)` | string | Characters from `start`, which is 1-based; a negative `start` counts from the end. Without `length`, to the end. | `substr(winlog.event_data.TargetSid, 1, 8)` |
| `len(value: any)` | int | Number of characters | `len(dns.question.name)` |
| `replace(value: any, pattern: string, replacement: string)` | string | Replace every regular expression match. The replacement can refer to capture groups as `$1` or `${name}`. An invalid pattern gives null. | `replace(actor.user.name, "^.*\\\\", "")` |
| `split(value: any, delimiter: string)` | `array<string>` | Split on the literal delimiter into a multivalue | `split(winlog.event_data.LocalPorts, ",")` |
| `strcat(value: any, ...)` | string | Concatenate the text of all arguments | `strcat(actor.user.domain, "\\", actor.user.name)` |
| `urlencode(value: any)` | string | Percent-encode every byte except letters, digits and `- _ . ~` | `urlencode(dns.question.name)` |
| `urldecode(value: any)` | string | Decode percent-encoding; invalid input gives null | `urldecode(process.cmd_line)` |
| `base64encode(value: any)` | string | Standard Base64 of the UTF-8 text | `base64encode(actor.user.name)` |
| `base64decode(value: any)` | string | Decode standard Base64 to UTF-8 text; invalid Base64 or non-UTF-8 output gives null | `base64decode(encoded)` |

## Examples

{% code title="Windows Data View | account names without a domain prefix" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| eval account = lower(replace(actor.user.name, "^.*\\\\", ""))
| stats count by account
```
{% endcode %}

{% code title="Windows Data View | decode the payload of an encoded PowerShell command" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1 AND process.cmd_line CONTAINS " -enc "
| rex field=process.cmd_line "-enc (?<encoded>[A-Za-z0-9+/=]+)"
| eval decoded = base64decode(encoded)
| fields @timestamp, device.hostname, encoded, decoded
```
{% endcode %}

PowerShell encodes `-enc` payloads as UTF-16LE, so the decoded text has a NUL character after each letter. The command line and the decoded value still show what ran.

{% code title="Windows Data View | long DNS names" %}
```strikeql
winlog.channel = "Microsoft-Windows-DNS-Client/Operational"
| eval name_length = len(dns.question.name)
| where name_length > 60
| stats count by dns.question.name, name_length
```
{% endcode %}

## Related

* [Conditional functions](conditional.md)
* [Structured data functions](structured-data.md)
* [rex](../commands/rex.md)
