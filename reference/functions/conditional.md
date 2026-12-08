---
description: "Choose values and test conditions in StrikeQL expressions with if, case, coalesce, nullif, isnull, isnotnull, in, match and like."
tags: [StrikeQL, Functions, Conditional]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Conditional functions

Conditional functions choose between values and test conditions. `if` and `case` work out only the branch they choose. `if`, `case`, `coalesce`, `nullif`, `isnull`, `isnotnull` and `in` accept null and work with it, instead of returning null.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `if(condition: bool, then: any, else: any)` | any | `then` when the condition is true, otherwise `else`. Null and false both choose `else`. | `if(winlog.level = "2", "Error", "Other")` |
| `case(condition: bool, value: any, ..., default?: any)` | any | The value after the first true condition. Give conditions and values in pairs, and the fallback as `default = value`. With no match and no `default`, null. | `case(winlog.level == "2", "Error", winlog.level == "3", "Warning", default = "Other")` |
| `coalesce(value: any, ...)` | any | The first argument that is not null | `coalesce(application.name, metadata.product.name)` |
| `nullif(value: any, other: any)` | any | Null when the two values are equal, otherwise `value` | `nullif(winlog.event_data.HostName, "")` |
| `isnull(value: any)` | bool | True when the value is null or the field is missing. Also `is_null`. | `isnull(application.name)` |
| `isnotnull(value: any)` | bool | True when the value is present and not null. Also `is_not_null`. | `isnotnull(winlog.event_data.ScriptBlockText)` |
| `in(value: any, candidate: any, ...)` | bool | True when the value equals any candidate, compared like `=` in an expression | `in(winlog.event_id, "7036", "7040")` |
| `match(value: any, pattern: string)` | bool | True when the regular expression matches anywhere in the text. Letter case matters unless the pattern starts with `(?i)`. An invalid pattern gives null. | `match(winlog.event_data.ScriptBlockText, "(?i)get-process")` |
| `like(value: any, pattern: string)` | bool | `%` is any run of characters and `_` is one character. Covers the whole value and ignores letter case. | `like(application.name, "ms%.exe")` |

{% hint style="info" %}
`case` takes its fallback only as `default = value`. A last value without a condition is refused, because the arguments no longer come in pairs.
{% endhint %}

{% hint style="warning" %}
Inside a function call, `name = value` gives the argument called `name` when the function has one (`default` for `case`, `precision` for `round`). Write comparisons inside a call with `==`, as in `case(winlog.level == "2", "Error", default = "Other")`. Then a field that shares a name with an argument is never read as that argument.
{% endhint %}

## Examples

{% code title="Windows Data View | name the event levels with case" %}
```strikeql
winlog.channel IN ("System", "Application")
| eval level_name = case(winlog.level == "1", "Critical", winlog.level == "2", "Error", winlog.level == "3", "Warning", default = "Information")
| stats count by winlog.channel, level_name
```
{% endcode %}

{% code title="Windows Data View | one name per Application record with coalesce" %}
```strikeql
winlog.channel = "Application" AND winlog.level IN (1, 2)
| eval source_name = coalesce(application.name, metadata.product.name)
| stats count by source_name
| sort -count
| head 10
```
{% endcode %}

{% code title="Windows Data View | script blocks that read processes, found with match" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
| where match(winlog.event_data.ScriptBlockText, "(?i)get-(process|service)")
| fields @timestamp, device.hostname, winlog.event_data.ScriptBlockText
```
{% endcode %}

## Next steps

* [Expressions](../syntax/expressions.md)
* [where](../commands/where.md)
* [Multivalue functions](multivalue.md)
