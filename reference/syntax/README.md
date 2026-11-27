---
description: "Understand the two StrikeQL grammars, filter and expression, and how operator precedence works in each."
tags: [StrikeQL, Syntax, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Syntax

A StrikeQL query is a filter followed by zero or more `|` pipeline stages. Two grammars share one lexer:

* The **filter grammar** is stage 0. It selects records with `field:value` clauses, comparison operators, ranges, lists, regular expressions, CIDR blocks and free text.
* The **expression grammar** is used inside commands: `eval`, `where`, the predicates of `transaction`, `sequence` and `foreach`, and function arguments. It has arithmetic, typed literals and function calls.

{% code title="Linux auditd Data View | filter grammar, then expression grammar" %}
```strikeql
audit.type = "SYSCALL" AND audit.syscall_name IN ("execve", "execveat")
| eval binary = lower(process.file.path)
| where binary = "/usr/bin/curl" OR binary = "/usr/bin/wget"
| stats count AS executions by device.hostname, actor.user.name
```
{% endcode %}

## Differences between the grammars

| Aspect | Filter grammar (stage 0) | Expression grammar (`eval`, `where`, predicates) |
| --- | --- | --- |
| Unquoted word characters | Letters, digits and `_ . - @ * ? % / \ +`, so IP addresses, CIDR blocks, paths and wildcard patterns are one word | Letters, digits and `_ . @` |
| `+ - * / //` | Part of a word | Arithmetic operators |
| Numbers | Words, compared by value when both sides are numeric | Typed `int` or `float` literals, including `1e3` |
| `"..."` escapes | JSON escapes; an unknown escape is error `SQL1007` | `\"` and `\\` are decoded; every other backslash sequence is kept, so regex escapes such as `\d` survive |
| `/.../` | A regex literal after `=~` or `!~` | Division |
| `:` `[ ]` `{ }` | Field match, ranges | Not allowed (error `SQL1012`) |
| Boolean operators | `AND`, `OR`, `NOT`, `&&`, `\|\|`, `!` | `AND`, `OR`, `NOT` only |
| Membership | `IN (...)`, `IN [ subsearch ]`, `IN lookup(...)` | The `in()` function |

## Operator precedence

Binding goes from loosest to tightest. Parentheses override it in both grammars.

| Level | Operators | Associativity |
| --- | --- | --- |
| 1 | `OR`, `\|\|` | left |
| 2 | `AND`, `&&`, implicit AND between adjacent filter clauses | left |
| 3 | `NOT`, `!` (prefix) | right |
| 4 | `:`, `=`, `==`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `=~`, `!~`, `IN`, `LIKE`, `STARTSWITH`, `ENDSWITH`, `CONTAINS`, `BETWEEN`, `[a TO b]` | none (one comparison per operand) |
| 5 | `+`, `-` (expression grammar) | left |
| 6 | `*`, `/`, `//` (expression grammar) | left |
| 7 | unary `-` (expression grammar) | right |
| 8 | `_exists_:` (filter grammar, prefix) | right |

{% hint style="info" %}
`a:1 OR b:2 AND NOT c:3` means `a:1 OR (b:2 AND (NOT c:3))`. The compiler checks this exact binding when the Indexer starts, so the published precedence and the parser cannot drift apart.
{% endhint %}

## Pages in this section

| Page | Covers |
| --- | --- |
| [Search](search.md) | Free text, `field:value`, exact match and the match-all `*` |
| [Operators](operators.md) | Every filter operator with its matching rules |
| [Boolean logic](boolean-logic.md) | `AND`, `OR`, `NOT`, implicit AND, grouping and missing fields |
| [Values and quoting](values-and-quoting.md) | Strings, quoted identifiers, escapes, wildcards and case sensitivity |
| [Time ranges](time-ranges.md) | The time picker, `earliest=` and `latest=`, date math and time fields |
| [Sources](sources.md) | Data Views, Indexes and the `from` and `search` source head |
| [Pipelines](pipelines.md) | Stages, subsearches and command placement rules |
| [Expressions](expressions.md) | The `eval` and `where` grammar, typing and null logic |
| [Comments](comments.md) | Triple-backtick comments |
| [Macros](macros.md) | Backtick macro invocations |

## Related

* [Commands](../commands/README.md)
* [Functions](../functions/README.md)
* [Fields](../fields.md)
