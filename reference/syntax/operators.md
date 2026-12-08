---
description: "Look up every StrikeQL filter operator, how to write it and exactly what it matches."
tags: [StrikeQL, Syntax, Operators]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Operators

A filter operator compares one field with a value, a range, a list, a pattern or the result of another query. Every operator on this page works in the filter, before the first `|`, and in every editor that takes a filter only, such as a dashboard panel filter. Expressions in `eval` and `where` use the operators on the [Expressions](expressions.md) page instead.

## Operator table

| Operator | How to write it | Matches when | Notes |
| --- | --- | --- | --- |
| Field match | `field:value` | Text contains the value, ignoring case; numbers are equal by value; a value with `*` or `?` is a wildcard pattern over the whole value | See [Search](search.md#field-match-with-a-colon) |
| Exact | `field = value`, `field == value` | The whole value is equal, ignoring case; numbers by value; `*` and `?` are wildcards | |
| Not equal | `field != value`, `field <> value` | The value is not equal, or the field is missing | The same as `NOT field = value` |
| Comparison | `field >= v`, `field <= v`, `field > v`, `field < v` | Number, duration or time order | `v` must be a finite number or an RFC 3339 time. Stored text that is not a number never matches. |
| Range | `field:[a TO b]`, `field:{a TO b}`, `field:[a TO b}`, `field:{a TO b]` | The value lies between `a` and `b` | `[` and `]` include the bound, `{` and `}` exclude it, `*` leaves a side open |
| Between | `field BETWEEN a AND b` | `a <= value <= b` | The same as `field:[a TO b]` |
| List | `field IN (v1, v2, ...)` | The value equals any item | Ignores case, numbers by value, each item may be a wildcard pattern; the list cannot be empty |
| Subsearch membership | `field IN [ <query> ]` | The value is one of the values another query returns | See [Membership from a subsearch](#membership-from-a-subsearch) |
| Lookup membership | `field IN lookup("table")`, `field IN lookup("table", "column")` | The value is in the key column, or in the named column, of a lookup table | See [Membership from a lookup](#membership-from-a-lookup) |
| LIKE | `field LIKE "pattern"` | `%` is any run of characters, `_` is one character | Covers the whole value, ignores case |
| Starts, ends, contains | `field STARTSWITH "x"`, `field ENDSWITH "x"`, `field CONTAINS "x"` | The value starts with, ends with or contains the literal text | Ignores case; `*` and `?` are ordinary characters here |
| Regular expression | `field =~ /pattern/flags` | The regular expression matches | Letter case matters unless you add the `i` flag. See [Regular expressions](#regular-expressions) |
| Not a regular expression | `field !~ /pattern/flags` | The regular expression does not match | The same as `NOT field =~ /pattern/` |
| CIDR | `field:203.0.113.0/24`, `field:"2001:db8::/32"` | The IP address is inside the block | Quote an IPv6 block, because it contains `:`. A block such as `10.0.0.0/33` is refused. |
| Exists | `_exists_:field`, `field:*` | The field is present | |

## Comparison, ranges and lists

{% code title="Windows Data View | two Service Control Manager events, by list" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND winlog.event_id IN (7036, 7040)
```
{% endcode %}

{% code title="Windows Data View | every System event ID from 7000 to 7999, by range" %}
```strikeql
winlog.channel = "System" AND winlog.event_id:[7000 TO 7999]
| stats count by winlog.event_id
```
{% endcode %}

{% code title="Metrics Data View | Node samples with high processor use" %}
```strikeql
data_stream = "polarstrike.node.metrics" AND host.cpu_percent >= 50
```
{% endcode %}

Quote a time value in the filter, because it contains `:`:

{% code title="Windows Data View | System events after a fixed time" %}
```strikeql
winlog.channel = "System" AND @timestamp >= "2026-12-04T00:00:00Z"
```
{% endcode %}

## LIKE, STARTSWITH, ENDSWITH and CONTAINS

{% code title="Windows Data View | firewall rules for programs under the Windows folder" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
  AND winlog.event_data.ApplicationPath LIKE "C:\\Windows\\%"
```
{% endcode %}

A backslash inside a double-quoted filter value starts an escape, so a Windows path needs `\\` for each `\`. See [Values and quoting](values-and-quoting.md#windows-paths).

{% code title="Windows Data View | System providers outside the Microsoft-Windows family" %}
```strikeql
winlog.channel = "System" AND NOT metadata.product.name STARTSWITH "Microsoft-Windows-"
| stats count by metadata.product.name
```
{% endcode %}

## Regular expressions

Write the pattern after `=~` or `!~`, between slashes, as a double-quoted string or as one word without quotes.

* Flags go after the closing slash: `i` ignores letter case, `m` makes `^` and `$` match at each line, and `s` lets `.` match a line break. Each flag may appear once.
* Inside slashes, `\/` is a slash. Every other backslash sequence goes to the regular expression unchanged.
* The pattern is checked before the query runs. An invalid pattern is refused, never a silent no-match.
* A regular expression matches anywhere in the value unless you anchor it with `^` and `$`.

{% code title="Windows Data View | script blocks that read processes or services, any letter case" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
  AND winlog.event_data.ScriptBlockText =~ /get-(process|service)/i
```
{% endcode %}

{% code title="Windows Data View | System providers whose names do not start with Microsoft-Windows-" %}
```strikeql
winlog.channel = "System" AND metadata.product.name !~ /^Microsoft-Windows-/
| stats count by metadata.product.name
```
{% endcode %}

## Membership from a subsearch

`field IN [ <query> ]` runs the query in brackets first, then matches records whose field value is in its result. The query in brackets is a complete query, with its own filter and pipeline.

* The subsearch must return a column with the same name as the field, or exactly one column.
* A cell that holds several values adds each of them.
* The values the subsearch returns can total at most 64 KiB. Every row counts, before repeated values are removed, and each value counts as its length plus 2 bytes. A larger set is refused, never cut short. Reduce the subsearch to one row for each value with `stats count by <field>`, as in the example below.
* A subsearch with no rows matches nothing.
* Your data access restrictions apply inside the subsearch too.

{% code title="Windows Data View | System errors on hosts where an application crashed" %}
```strikeql
winlog.channel = "System" AND winlog.level IN (1, 2)
  AND device.hostname IN [
      winlog.channel = "Application" AND winlog.event_id = 1000
      | stats count by device.hostname
      | fields device.hostname
    ]
```
{% endcode %}

## Membership from a lookup

`field IN lookup("table")` matches values in the key column of a lookup table. `field IN lookup("table", "column")` matches values in the named column. A table value that contains `*` or `?` keeps its wildcard meaning, so a lookup table can hold patterns. The values of the column can total at most 64 KiB, counted the same way as for a subsearch. A larger table is refused: look it up with the `lookup` command instead.

{% code title="Windows Data View | System events whose event ID the event code table describes" %}
```strikeql
winlog.channel = "System" AND winlog.event_id IN lookup("windows_event_codes", "event_id")
| stats count by winlog.event_id
```
{% endcode %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| unknown lookup table | The table name is wrong, or the table is not installed | Use the table name, such as `windows_event_codes`, not the pack file name |
| A message that the lookup column does not exist | The table has no column with that name | Use a column the table declares |
| A message that the CIDR block is invalid | The prefix length is too long, such as `/33` for IPv4 | Use a prefix from 0 to 32 for IPv4, or 0 to 128 for IPv6 |
| A message that a list is empty | `IN ()` has no items | Add at least one value |
| **Some of what you entered was not accepted** after a search with `IN [ ]` or `IN lookup()` | The values from the subsearch or the lookup column total more than 64 KiB | Reduce the subsearch to one row for each value with `stats count by <field>`, or narrow it. For a large lookup table, use the `lookup` command. |

## Next steps

* [Search](search.md)
* [Boolean logic](boolean-logic.md)
* [Values and quoting](values-and-quoting.md)
* [lookup](../commands/lookup.md)
