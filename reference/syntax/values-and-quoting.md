---
description: "Quote values and field names correctly, write backslashes in Windows paths, use wildcards, and know which parts of StrikeQL ignore letter case."
tags: [StrikeQL, Syntax, Quoting, Wildcards]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Values and quoting

StrikeQL has two kinds of quotes, and they mean different things. Double quotes make a value. Single quotes make a field name. This page also explains backslashes, wildcards and letter case.

| Form | Meaning | Example |
| --- | --- | --- |
| `"text"` | A value | `winlog.channel = "System"` |
| `'name'` | A field name | `'event.original':*` |
| A word without quotes | A value or a field name, depending on where it stands | `winlog.event_id:7040` |

## Values without quotes

In the filter (the part before the first `|`), a word without quotes can contain letters, digits and `_ . - @ * ? % / \ +`. IP addresses, CIDR blocks, file paths, wildcard patterns and host names with hyphens are therefore one word: `winlog.event_id:4104`, `metadata.product.name:Microsoft-Windows-*`.

Put a value in double quotes when it contains a space, `:`, `(`, `)`, `,`, `"` or a keyword such as `AND`.

## Double-quoted values

A backslash inside double quotes starts an escape. Which escapes work depends on where the value stands.

| Where | Escapes that work | Any other backslash |
| --- | --- | --- |
| The filter, before the first `\|` | `\"` `\\` `\/` `\b` `\f` `\n` `\r` `\t` `\uXXXX` | The query is refused: "invalid escape" |
| Expressions in `eval` and `where`, and quoted command arguments | `\"` and `\\` | Kept as written, so `"\d+"` reaches a regular expression as `\d+` |

A value without its closing double quote is refused with "unterminated string literal". A control character typed inside a value, such as a tab, is refused as an invalid escape.

### Windows paths

In the filter, write each backslash of a Windows path as `\\`. A single `\` before a letter is an escape, and most letters are not valid escapes.

{% code title="Windows Data View | applications that a firewall rule names, under Program Files" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
  AND winlog.event_data.ApplicationPath = "C:\\Program Files\\*"
```
{% endcode %}

A word without quotes has no escapes, so a path such as `*\powershell.exe` needs no doubling there. A word without quotes cannot contain `:`, though, so quote any path that has a drive letter.

In an expression, a regular expression needs its own backslash for every literal backslash, and the string needs one more for each of those:

{% code title="Windows Data View | the same paths matched with a regular expression in where" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
| where match(winlog.event_data.ApplicationPath, "(?i)^C:\\\\Program Files\\\\")
| stats count by winlog.event_data.ApplicationPath
```
{% endcode %}

The string `"(?i)^C:\\\\Program Files\\\\"` becomes `(?i)^C:\\Program Files\\`, which the regular expression reads as the literal text `C:\Program Files\` at the start of the value.

## Quoted field names

A name in single quotes always means a document field. Inside it, `\'` is a quote and `\\` is a backslash.

* Use single quotes for a key that a dotted path cannot express. `'a.b'` is one top-level key named `a.b`, while `a.b` is the key `b` inside the object `a`.
* A quoted name is always a document field, even when it starts with `_` or `@`. `'_severity'` is a document key named `_severity`; `_severity` without quotes is the record's severity.
* A quoted name needs an operator after it, and it can never be a value.
* A double-quoted string can never name a field.

## Wildcards

`*` matches any run of characters, including none. `?` matches exactly one character. A wildcard pattern always covers the whole value, and it ignores letter case.

| Where | Wildcards apply |
| --- | --- |
| `field:value`, `field = value`, `field != value` | Yes |
| Each item of `field IN (...)`, and each value that `IN lookup(...)` reads from a table | Yes |
| `field LIKE "..."` | No: use `%` for any run and `_` for one character |
| `STARTSWITH`, `ENDSWITH`, `CONTAINS` | No: the value is taken literally |
| Regular expressions | No: regular expression rules apply |
| Comparisons in `eval` and `where` | No: `*` is an ordinary character there |

{% hint style="warning" %}
In any quoted StrikeQL value, `*` and `?` are always wildcards, and they cannot be escaped. Quotes do not make them literal, and `\*` is refused as an invalid escape. To match a literal `*` or `?`, use `CONTAINS`, `STARTSWITH` or `ENDSWITH`, or a regular expression with `\*` or `\?`. A value that comes from somewhere else, such as an indicator or a lookup table row, keeps the same rule: a `*` or `?` in it matches as a pattern.
{% endhint %}

{% code title="Windows Data View | System events from every provider whose name starts with Microsoft-Windows-Kernel" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Microsoft-Windows-Kernel-*"
| stats count by metadata.product.name
```
{% endcode %}

{% code title="Windows Data View | wildcard items in a list" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
  AND winlog.event_data.ScriptBlockText IN ("*Get-*", "*Set-*")
```
{% endcode %}

{% code title="Windows Data View | a literal question mark, matched with CONTAINS" %}
```strikeql
winlog.channel = "Microsoft-Windows-Bits-Client/Operational" AND winlog.event_id = 59
  AND winlog.event_data.url CONTAINS "?"
```
{% endcode %}

## Letter case

| Element | Letter case matters |
| --- | --- |
| Keywords (`AND`, `BY`, `AS`, `TO`), command names, function names and options such as `span=` | No |
| Field names | Yes: `winlog.event_data.ScriptBlockText` and `winlog.event_data.scriptblocktext` are different fields |
| `:`, `=`, `!=`, `IN`, `LIKE`, `STARTSWITH`, `ENDSWITH`, `CONTAINS` and free text in the filter | No |
| `=~`, `!~`, `match()`, `replace()` and `rex` | Yes, unless the pattern uses the `i` flag or starts with `(?i)` |
| `=`, `==` and `!=` in `eval` and `where` | Yes. See [Expressions](expressions.md#comparison) |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| invalid escape | A single backslash in a double-quoted filter value, such as `"C:\Program Files"` | Double each backslash: `"C:\\Program Files"` |
| unterminated string literal | A double quote is missing at the end of a value | Add the closing `"` |
| unterminated quoted identifier | A single quote is missing at the end of a field name | Add the closing `'` |
| A wildcard search matches more than you expected | `*` and `?` in a quoted value are always wildcards | Use `CONTAINS`, `STARTSWITH`, `ENDSWITH` or a regular expression for a literal `*` or `?` |

## Next steps

* [Operators](operators.md)
* [Fields](../fields.md)
* [Data types](../data-types.md)
