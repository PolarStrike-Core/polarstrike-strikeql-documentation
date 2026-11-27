---
description: "Branch and test values in StrikeQL expressions with if, case, coalesce, nullif, isnull, isnotnull, in, match and like."
tags: [StrikeQL, Functions, Conditional]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Conditional functions

Conditional functions choose between values and test conditions. `if` and `case` evaluate only the branch they select. `if`, `case`, `coalesce`, `nullif`, `isnull`, `isnotnull` and `in` accept null arguments and evaluate them instead of returning null.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `if(condition: bool, then: any, else: any)` | any | `then` when the condition is true, otherwise `else` (null and false choose `else`) | `if(ssh.event = "accepted", "Success", "Failure")` |
| `case(condition: bool, value: any, ..., default?: any)` | any | The value of the first true condition. Pass conditions and values in pairs; pass the fallback as the named argument `default`. Without a match and without `default`, null. | `case(logon_type_id = "2", "Interactive", logon_type_id = "10", "RemoteInteractive", default = "Other")` |
| `coalesce(value: any, ...)` | any | The first non-null argument | `coalesce(winlog.event_data.MemberSid, winlog.event_data.TargetSid)` |
| `nullif(value: any, other: any)` | any | Null when the two values are equal, otherwise `value` | `nullif(src_endpoint.ip, "-")` |
| `isnull(value: any)` | bool | True when the value is null or the field is missing. Alias `is_null`. | `isnull(src_endpoint.ip)` |
| `isnotnull(value: any)` | bool | True when the value is present and not null. Alias `is_not_null`. | `isnotnull(process.parent_process.file.path)` |
| `in(value: any, candidate: any, ...)` | bool | True when the value equals any candidate, with the typed equality of `=` | `in(winlog.event_id, "4728", "4732", "4756")` |
| `match(value: any, pattern: string)` | bool | True when the regular expression matches anywhere in the text. Case-sensitive unless the pattern starts with `(?i)`. An invalid pattern gives null. | `match(process.cmd_line, "(?i)-enc(odedcommand)?\s")` |
| `like(value: any, pattern: string)` | bool | SQL pattern match: `%` is any run, `_` is one character; anchored and case-insensitive | `like(process.file.path, "%\\powershell.exe")` |

{% hint style="info" %}
In version 2, `case` takes its fallback only as `default = value`. A trailing unpaired positional argument is an arity error.
{% endhint %}

{% hint style="warning" %}
Inside a function call, `name = value` binds a named parameter when `name` is one the function declares (`default` for `case`, `precision` for `round`). Write comparisons inside calls with `==`, as in `case(logon_type_id == "2", "Interactive", default = "Other")`, so a field that shares a parameter's name is never read as that parameter.
{% endhint %}

## Examples

{% code title="Windows Data View | label logon types with case" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| eval logon_kind = case(logon_type_id == "2", "Interactive", logon_type_id == "3", "Network", logon_type_id == "10", "RemoteInteractive", default = "Other")
| stats count by logon_kind
```
{% endcode %}

{% code title="Windows Data View | normalize missing source addresses (from the SOC Starter app)" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| where isnotnull(src_endpoint.ip) AND NOT in(src_endpoint.ip, "-", "127.0.0.1", "::1")
| stats count AS failures by src_endpoint.ip
```
{% endcode %}

{% code title="Windows Data View | encoded PowerShell with match" %}
```strikeql
((winlog.channel = "Security" AND winlog.event_id = 4688) OR (winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1))
| where match(process.cmd_line, "(?i)\s-e(nc|ncodedcommand)?\s")
| fields @timestamp, device.hostname, process.parent_process.file.path, process.cmd_line
```
{% endcode %}

## Related

* [Expressions](../syntax/expressions.md)
* [where](../commands/where.md)
* [Multivalue functions](multivalue.md)
