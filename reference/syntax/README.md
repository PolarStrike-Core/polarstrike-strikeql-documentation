---
description: "Understand the two parts of StrikeQL syntax, the filter and the expressions inside commands, and how operator precedence works in each."
tags: [StrikeQL, Syntax, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Syntax

A StrikeQL query is a filter followed by zero or more pipeline stages, each after a `|`. The two parts have slightly different rules:

* The **filter** is the first stage. It selects records with `field:value` clauses, comparisons, ranges, lists, regular expressions, CIDR blocks and free text.
* **Expressions** are used inside commands: in `eval`, `where`, the conditions of `transaction`, `sequence` and `foreach`, and in function arguments. They have arithmetic, typed values and function calls.

{% code title="Windows Data View | a filter, then expressions" %}
```strikeql
winlog.channel = "Application" AND winlog.event_id = 1000
| eval program = lower(application.name)
| where program = "msedge.exe" OR program = "explorer.exe"
| stats count AS crashes by device.hostname, program
```
{% endcode %}

## How the filter and expressions differ

| Aspect | Filter (first stage) | Expressions (`eval`, `where`, conditions) |
| --- | --- | --- |
| Characters in a word without quotes | Letters, digits and `_ . - @ * ? % / \ +`, so IP addresses, CIDR blocks, paths and wildcard patterns are one word | Letters, digits and `_ . @` |
| `+ - * / //` | Part of a word | Arithmetic |
| Numbers | Words, compared by value when both sides are numbers | Typed whole or decimal numbers, including `1e3` |
| Backslashes in `"..."` | JSON escapes only; any other is refused | `\"` and `\\` are decoded; every other backslash sequence is kept, so `\d` reaches a regular expression |
| `/.../` | A regular expression after `=~` or `!~` | Division |
| `:` `[ ]` `{ }` | Field match and ranges | Not allowed |
| Boolean operators | `AND`, `OR`, `NOT`, `&&`, `\|\|`, `!` | `AND`, `OR`, `NOT` only |
| Letter case in `=` | Ignored | Matters |
| `*` and `?` in a quoted value | Wildcards, always | Ordinary characters |
| Membership | `IN (...)`, `IN [ subsearch ]`, `IN lookup(...)` | The `in()` function |

## Operator precedence

Operators are listed from the loosest binding to the tightest. Parentheses override the order in both parts.

| Level | Operators | Grouping |
| --- | --- | --- |
| 1 | `OR`, `\|\|` | Left to right |
| 2 | `AND`, `&&`, two filter clauses side by side | Left to right |
| 3 | `NOT`, `!` | Right to left |
| 4 | `:`, `=`, `==`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `=~`, `!~`, `IN`, `LIKE`, `STARTSWITH`, `ENDSWITH`, `CONTAINS`, `BETWEEN`, `[a TO b]` | One comparison at a time |
| 5 | `+`, `-` (expressions) | Left to right |
| 6 | `*`, `/`, `//` (expressions) | Left to right |
| 7 | `-` before a value (expressions) | Right to left |
| 8 | `_exists_:` (filter) | Right to left |

{% hint style="info" %}
`a:1 OR b:2 AND NOT c:3` means `a:1 OR (b:2 AND (NOT c:3))`. When in doubt, add parentheses: they cost nothing and make the query easier to read.
{% endhint %}

## Pages in this section

| Page | Covers |
| --- | --- |
| [Search](search.md) | Free text, `field:value`, exact matches and the match-all `*` |
| [Operators](operators.md) | Every filter operator and what it matches |
| [Boolean logic](boolean-logic.md) | `AND`, `OR`, `NOT`, grouping and records that lack a field |
| [Values and quoting](values-and-quoting.md) | Values, quoted field names, backslashes, wildcards and letter case |
| [Time ranges](time-ranges.md) | The time picker, `earliest=` and `latest=`, relative times and time fields |
| [Sources](sources.md) | Data Views, Indexes and the `from` and `search` source head |
| [Pipelines](pipelines.md) | Stages, subsearches and where each command may stand |
| [Expressions](expressions.md) | `eval` and `where` expressions, types and missing values |
| [Comments](comments.md) | Triple-backtick comments |
| [Macros](macros.md) | Backtick macros |

## Next steps

* [Commands](../commands/README.md)
* [Functions](../functions/README.md)
* [Fields](../fields.md)
