---
description: "Write the filter of a StrikeQL query: exact values, parts of values, wildcards, regular expressions, fields that exist, exclusions and time bounds."
tags: [StrikeQL, Search, Filters]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Filter records with search patterns

The filter is the part of a query before the first `|`. It decides which records the Indexers read, so a precise filter returns the right records and keeps the query fast. The examples use the Windows pack and the **Windows** Data View.

| You want to | Read |
| --- | --- |
| Match whole values, such as a channel and an event ID | [Match exact values](#match-exact-values) |
| Match part of a value, with wildcards or a regular expression | [Match part of a value](#match-part-of-a-value) |
| Keep only records that have a field | [Find records that have a field](#find-records-that-have-a-field) |
| Pick the right operator | [Choose the operator](#choose-the-operator) |
| Limit the time in the query itself | [Bound time in the query](#bound-time-in-the-query) |

## Match exact values

<figure><picture><source srcset="../.gitbook/assets/strikeql-patterns-exact-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-patterns-exact.webp" alt="Discover with a search for one channel, one provider and one event ID in the search bar, and the matching service records under the Documents tab"></picture><figcaption><p>A channel, a provider and an event ID pick one kind of event.</p></figcaption></figure>

1. **Search query**: each `field = value` term compares the whole value and ignores letter case. `AND` keeps the records that match every term.
2. **Documents** lists the matching records and their number.
3. Select a record to see all its fields. The field names are the ones you use in the query.

{% code title="Windows Data View | services whose start type changed" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND winlog.event_id = 7040
```
{% endcode %}

### Pair an event ID with its source

Windows event IDs repeat across logs and programs. Event `1000` is an application crash from **Application Error**, but other programs write event `1000` to the Application log too. Name the channel and the provider with the event ID, as the Windows pack does:

{% code title="Windows Data View | application crashes only" %}
```strikeql
winlog.channel = "Application" AND metadata.product.name = "Application Error" AND winlog.event_id = 1000
```
{% endcode %}

`IN` matches any value of a list:

{% code title="Windows Data View | PowerShell engines that started or stopped" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id IN (400, 403)
```
{% endcode %}

### Leave out what you do not want

`NOT` removes the records that match the term after it. Use brackets when `NOT` applies to several terms.

{% code title="Windows Data View | Application errors, without crashes and error reports" %}
```strikeql
winlog.channel = "Application" AND winlog.level IN (1, 2)
  AND NOT metadata.product.name IN ("Application Error", "Windows Error Reporting")
```
{% endcode %}

`winlog.level` holds the Windows level of the event: `1` is critical, `2` error, `3` warning and `4` information.

## Match part of a value

<figure><picture><source srcset="../.gitbook/assets/strikeql-patterns-wildcard-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-patterns-wildcard.webp" alt="Discover with a wildcard search for kernel providers, and the top values of the provider field that show each provider the wildcard matched"></picture><figcaption><p>A wildcard matches every provider whose name fits the pattern.</p></figcaption></figure>

1. **Search query**: `*` in the quoted value matches any run of characters, so `"Microsoft-Windows-Kernel-*"` matches every kernel provider.
2. The top values of `metadata.product.name` show which providers the pattern matched. Select a field under **Available fields** to see them.

{% code title="Windows Data View | events from every kernel provider" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Microsoft-Windows-Kernel-*"
```
{% endcode %}

### Wildcards

`*` matches any run of characters and `?` matches one character. They work in any quoted value used with `=`, `:` or `IN`. The pattern covers the whole value and ignores letter case.

{% code title="Windows Data View | every PowerShell log" %}
```strikeql
winlog.channel IN ("Windows PowerShell", "Microsoft-Windows-PowerShell/*")
```
{% endcode %}

{% hint style="warning" %}
In any quoted StrikeQL value, `*` and `?` are always wildcards, and they cannot be escaped. A value that contains a real `*` or `?` still matches as a pattern. To match such a value exactly, use a regular expression, where `\*` and `\?` are literal.
{% endhint %}

A backslash starts an escape sequence in a quoted value, so write a Windows path separator as `\\`. See [Values and quoting](../reference/syntax/values-and-quoting.md).

### Contains, starts with and ends with

`field:"text"` matches when the value contains the text. `STARTSWITH`, `ENDSWITH` and `CONTAINS` say the same thing in words. All of them ignore letter case.

{% code title="Windows Data View | PowerShell engines started by a script host" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id = 400
  AND winlog.event_data.HostApplication:"powershell.exe"
```
{% endcode %}

{% code title="Windows Data View | System events from providers outside Windows" %}
```strikeql
winlog.channel = "System" AND NOT metadata.product.name STARTSWITH "Microsoft-Windows-"
```
{% endcode %}

### Regular expressions

`=~` matches a regular expression anywhere in the value, unless you anchor it with `^` and `$`. A regular expression is case-sensitive unless you add the `i` flag. `!~` keeps the values that do not match.

{% code title="Windows Data View | script blocks that read processes or services" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
  AND winlog.event_data.ScriptBlockText =~ /get-(process|service)/i
```
{% endcode %}

See [Operators](../reference/syntax/operators.md#regular-expressions) for the rules of the pattern.

## Find records that have a field

<figure><picture><source srcset="../.gitbook/assets/strikeql-patterns-exists-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-patterns-exists.webp" alt="The field list in Discover with the pointer on a field, showing the buttons that add the field as a column and filter on whether the field exists"></picture><figcaption><p>Point to a field to filter on whether records have it.</p></figcaption></figure>

Point to a field under **Available fields**:

1. **Filter where field exists** adds `field:*` to your query with `AND`, and runs the search again.
2. **Filter where field is missing** adds the same term inside `NOT ( )`.
3. **Add as column** shows the field as a column of the **Documents** table, without changing the query.

{% code title="Windows Data View | records that carry PowerShell script text" %}
```strikeql
winlog.event_data.ScriptBlockText:*
```
{% endcode %}

A field that a record does not have is missing, not empty. `NOT field:*` finds those records. See [Expressions](../reference/syntax/expressions.md#missing-values-and-three-valued-logic) for how missing values behave after the first `|`.

## Choose the operator

| Pattern | Meaning | Example |
| --- | --- | --- |
| `field = value` | The whole value equals; text ignores letter case | `winlog.channel = "System"` |
| `field:value` | Text contains the value; numbers match exactly | `winlog.event_data.HostApplication:"powershell.exe"` |
| `field IN (a, b)` | Any of the listed values | `winlog.event_id IN (400, 403)` |
| `field STARTSWITH "x"` | Text starts with the value; also `ENDSWITH` and `CONTAINS` | `metadata.product.name STARTSWITH "Microsoft-Windows-"` |
| `field =~ /pattern/i` | A regular expression; `i` ignores letter case | `winlog.event_data.ScriptBlockText =~ /get-process/i` |
| `field >= n`, `field:[a TO b]` | A number or time range | `severity_id >= 4` |
| `field:*` | The field exists | `winlog.event_data.ScriptBlockText:*` |
| `field:10.0.0.0/8` | An address in a CIDR block | `winlog.event_data.RemoteAddresses:10.0.0.0/8` |
| `NOT`, `AND`, `OR`, `( )` | Combine terms | `NOT metadata.product.name = "EventLog"` |
| A bare word | Free text across the message and every field | `SecurityCenter` |

A bare word searches `_message`, `_severity` and every field of the event. It reads more than any other term, so use it to explore, then replace it with a field term once you know which field holds the value. See [Keep queries fast](performance.md).

Every record also has record fields that the Indexer writes, such as `_index`, `@timestamp` and `_message`. The **Windows** Data View already limits the search to the `windows` Index. `_index = "windows"` matters when you search several Indexes, and in Detection Rules: the Windows pack rules start with it. See [Fields](../reference/fields.md).

See [Operators](../reference/syntax/operators.md), [Boolean logic](../reference/syntax/boolean-logic.md) and [Values and quoting](../reference/syntax/values-and-quoting.md) for the full rules.

## Bound time in the query

The time range in **Discover** sets the window. `earliest=` and `latest=` at the start of the query narrow it further, and the query reads the overlap of both.

{% code title="Windows Data View | System errors in the last 4 hours" %}
```strikeql
earliest=now-4h winlog.channel = "System" AND winlog.level IN (1, 2)
```
{% endcode %}

Write relative times from `now`, such as `now-4h`, or `now/d` for the start of today. `earliest=-4h` is refused. See [Time ranges](../reference/syntax/time-ranges.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No events match this search** | No record matches every term in the time range | Remove terms one at a time, or pick a longer time range |
| A wildcard value matches too much | `*` and `?` in a quoted value are always wildcards | Use a regular expression with `\*` or `\?` for a literal character |
| invalid escape in string | A single `\` before a letter, as in a Windows path | Double the backslash: `"\\"` |
| An event ID matches events from other programs | Event IDs repeat across logs and providers | Add `winlog.channel` and `metadata.product.name` terms |

## Next steps

* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Search](../reference/syntax/search.md)
* [Fields](../reference/fields.md)
