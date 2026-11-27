---
description: "Quote values and field names correctly, use escapes and wildcards, and know which parts of StrikeQL are case-sensitive."
tags: [StrikeQL, Syntax, Quoting, Wildcards]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Values and quoting

StrikeQL has two kinds of quotes with different meanings. Double quotes make a string value. Single quotes make a field name.

| Form | Meaning | Example |
| --- | --- | --- |
| `"text"` | String value | `winlog.channel = "Security"` |
| `'name'` | Field name (quoted identifier) | `NOT 'kb_generation':*`, as the knowledge base retrieval query writes it |
| unquoted word | Value or field name, by position | `winlog.event_id:4625` |

## Unquoted values in the filter grammar

An unquoted filter word can contain letters, digits and `_ . - @ * ? % / \ +`. IP addresses, CIDR blocks, file paths, wildcard patterns and hyphenated host names are therefore one word with no quotes: `src_endpoint.ip:10.0.0.0/8`, `process.file.path:*\cmd.exe`. Quote a value that contains a space, `:`, `(`, `)`, `,`, `"` or a keyword.

## Double-quoted strings

| Context | Escapes | Unknown escape |
| --- | --- | --- |
| Filter grammar (stage 0) | `\"` `\\` `\/` `\b` `\f` `\n` `\r` `\t` `\uXXXX` (with surrogate pairs) | Error `SQL1007` |
| Expression grammar (`eval`, `where`) and quoted command arguments | `\"` and `\\` are decoded | Kept as written, so `"\d+"` reaches the regex engine as `\d+` |

An unescaped control character inside a string is error `SQL1007`. A string without its closing quote is error `SQL1004`.

{% code title="Windows Data View | a Windows path in a filter needs doubled backslashes" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND process.file.path = "C:\\Windows\\System32\\rundll32.exe"
```
{% endcode %}

{% code title="Windows Data View | a regex in an expression keeps single backslashes" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4688
| where match(process.cmd_line, "\\\\Users\\\\Public\\\\")
```
{% endcode %}

In the second example the expression string `"\\\\Users\\\\Public\\\\"` decodes to `\\Users\\Public\\`, which the regex engine reads as the literal text `\Users\Public\`.

## Quoted identifiers

A single-quoted name always refers to a document field. Inside it, `\'` is a quote and `\\` is a backslash. Any other escape is error `SQL1007`, and a missing closing quote is error `SQL1005`.

* Use one to name a key that contains characters a path cannot, such as a space or a dot that is part of the key: `'a.b'` is the top-level key `a.b`, while `a.b` is key `b` inside object `a`.
* In StrikeQL version 2, a quoted identifier is always a document field, even when it starts with `_` or `@`. `'_severity'` is a document key named `_severity`; `_severity` unquoted is the metadata field.
* A quoted identifier needs an operator after it (error `SQL1013` otherwise) and can never be a value (error `SQL1012`).
* In version 2, a double-quoted string cannot name a field (error `SQL1019`). Version 1 accepted it.

## Wildcards

`*` matches any run of characters and `?` matches exactly one. Wildcard matching is anchored at both ends and case-insensitive.

| Where | Wildcards apply |
| --- | --- |
| `field:value`, `field = value`, `field != value` | Yes |
| Items of `field IN (...)` and values from `IN lookup(...)` | Yes |
| `field LIKE "..."` | No: use `%` and `_` |
| `STARTSWITH`, `ENDSWITH`, `CONTAINS` | No: the operand is literal |
| Regular expressions | No: regex syntax applies |

{% hint style="warning" %}
`*` and `?` are wildcards inside quoted values too, and there is no escape for them. `winlog.event_data.ObjectDN = "*CN=AdminSDHolder*"` is a pattern. To match a literal `*` or `?`, use `CONTAINS`, `STARTSWITH`, `ENDSWITH` or a regular expression with `\*` or `\?`.
{% endhint %}

{% code title="Windows Data View | wildcard list items" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4728, 4732, 4756) AND winlog.event_data.TargetSid IN ("S-1-5-32-544", "S-1-5-21-*-512", "S-1-5-21-*-519")
```
{% endcode %}

## Case sensitivity

| Element | Case-sensitive |
| --- | --- |
| Keywords (`AND`, `BY`, `AS`, `TO`), command names, function names, named options such as `span=` | No |
| Field names, metadata and document | Yes: `winlog.event_data.SubStatus` and `winlog.event_data.substatus` are different fields |
| `:`, `=`, `!=`, `IN`, `LIKE`, `STARTSWITH`, `ENDSWITH`, `CONTAINS`, free text | No |
| `=~`, `!~`, `match()`, `replace()`, `rex` | Yes, unless the pattern uses the `i` flag or `(?i)` |
| `==` and `!=` in `eval` and `where` | See [Expressions](expressions.md#comparison) |

## Related

* [Operators](operators.md)
* [Fields](../fields.md)
* [Data types](../data-types.md)
