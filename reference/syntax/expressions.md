---
description: "Write eval and where expressions: literals, field references, arithmetic, comparison, function calls, typing and null logic."
tags: [StrikeQL, Syntax, Expressions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Expressions

Expressions compute values row by row. You write them in `eval`, `where`, `let` definitions, the `startswith=` and `endswith=` predicates of `transaction`, the stages of `sequence`, `foreach` templates and function arguments.

{% code title="Windows Data View | classify logon outcomes with an expression" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625)
| eval outcome = if(winlog.event_id = "4624", "Success", "Failure"), remote = logon_type_id = "10"
| stats count by outcome, remote
```
{% endcode %}

## Literals

| Literal | Examples | Notes |
| --- | --- | --- |
| Integer | `0`, `4625`, `-1` | Exact up to the unsigned 64-bit range; unary minus reaches the full signed 64-bit range. Larger is error `SQL1008`. |
| Float | `0.5`, `.25`, `1e3`, `2.5E-4` | Must be finite (error `SQL1008` otherwise) |
| String | `"Security"`, `"\d+"` | `\"` and `\\` are decoded; other escapes are kept for regular expressions |
| Boolean | `true`, `false` | Case-insensitive |
| Null | `null` | Case-insensitive |

## Field references

An unquoted identifier that is not followed by `(` is a field. Identifiers contain letters, digits, `_`, `.` and `@`, with optional path steps:

| Form | Example | Meaning |
| --- | --- | --- |
| Dotted path | `actor.user.name` | Key `name` inside `user` inside `actor` |
| Array index | `mitre.techniques[0]` | First element |
| Array wildcard | `mitre.techniques[*]` | Every element, as a multivalue |
| Quoted key step | `winlog.user_data['Param1']` | A key given as a quoted identifier |
| Quoted identifier | `'kb_generation'` | A document field named exactly as written |
| Metadata | `@timestamp`, `_index`, `_message` | A field from the record envelope |

{% hint style="info" %}
`-` is subtraction in expressions. A field whose name contains `-` must be a quoted identifier, otherwise `field-name` is read as `field - name`.
{% endhint %}

## Operators

| Precedence (loose to tight) | Operators | Notes |
| --- | --- | --- |
| 1 | `OR` | Kleene logic in version 2 |
| 2 | `AND` | Kleene logic in version 2 |
| 3 | `NOT` | Prefix |
| 4 | `=`, `==`, `!=`, `<>`, `<`, `<=`, `>`, `>=` | One comparison per operand: `a < b < c` is error `SQL1016` |
| 5 | `+`, `-` | Numbers; timestamps with durations |
| 6 | `*`, `/`, `//` | `/` is floating-point division; `//` is floor division |
| 7 | `-` (unary) | Negation |
| 8 | function call, parentheses, literal, field | |

The filter-only operators `:`, `IN`, `LIKE`, `=~`, `STARTSWITH`, `ENDSWITH`, `CONTAINS`, `BETWEEN` and `_exists_` do not exist in expressions. Use the functions `in()`, `like()`, `match()`, `cidrmatch()` and `isnotnull()`.

### Arithmetic

* Two integers give an exact integer for `+`, `-`, `*` and `//`. An integer result outside the exact range is null.
* `/` always divides as floating point. Division by zero and any other non-finite result is null, never `NaN` or infinity.
* `//` floors the quotient: `-7 // 2` is `-4`.

### Comparison

* Numbers compare by value: `4624 = 4624.0` is true.
* Strings compare exactly and case-sensitively in version 2. A string value is never converted to a number for comparison: a field that holds the string `"4624"` is not equal to the literal `4624`. Use `lower()` on both sides for a case-insensitive comparison.
* IP addresses compare as addresses when either side is typed `ip`.
* `<`, `<=`, `>`, `>=` order numbers, timestamps, durations and strings. Mixed incompatible types are error `SQL3006` when the compiler knows both types.

{% hint style="warning" %}
Fields that a pack parses from text, such as `winlog.event_id` and `logon_type_id` from the Windows pack, hold strings. In expressions compare them with string literals, as the shipped Detection Rules do (`winlog.event_id = "4720"`), or convert them first with `tonumber()`. The filter grammar compares numeric-looking values by value, so `winlog.event_id = 4720` works in stage 0.
{% endhint %}

### Time arithmetic

| Expression | Result |
| --- | --- |
| `timestamp + duration`, `timestamp - duration` | timestamp |
| `timestamp + number`, `timestamp - number` | timestamp, the number is seconds |
| `timestamp - timestamp` | seconds as a float |

Anything else, such as adding two timestamps, is error `SQL3011`.

{% code title="Windows Data View | seconds between the event time and ingestion" %}
```strikeql
winlog.channel = "Security"
| eval delay_seconds = _ingest_at - @timestamp
| stats avg(delay_seconds) AS avg_delay, max(delay_seconds) AS max_delay by device.hostname
```
{% endcode %}

## Function calls

`name(arg, ...)` calls a scalar function or a `let` function. Arguments may be positional or named (`name = value`); positional arguments come first (error `SQL3004` otherwise). An unknown function is error `SQL1002`; an aggregate such as `count()` outside `stats` is error `SQL3007`. See [Functions](../functions/README.md).

{% code title="Linux SSH authentication Data View | named argument" %}
```strikeql
ssh.event = "failed"
| stats count AS failures by src_endpoint.ip
| eventstats sum(failures) AS total
| eval share_pct = round(100 * failures / total, precision = 1)
```
{% endcode %}

## Null and three-valued logic

StrikeQL version 2 evaluates expressions with three-valued logic:

| Expression | Result when an operand is null |
| --- | --- |
| `a = b`, `a < b` and other comparisons | null |
| `a + b` and other arithmetic | null |
| `true OR null` | true |
| `false AND null` | false |
| `true AND null`, `false OR null`, `NOT null` | null |

`where` keeps a row only when its predicate is true, so null rows are dropped. Test for null explicitly with `isnull()`, `isnotnull()` or `coalesce()`.

{% code title="Windows Data View | keep logons without a source address" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| where isnull(src_endpoint.ip)
| stats count by logon_type_id
```
{% endcode %}

## Multivalue comparison

In version 2, comparing a multivalue with a scalar is existential: `values = "x"` is true when any element equals `"x"`. Use `all(field, condition)` for a universal test and `any(field, condition)` to make the existential intent explicit. See [Multivalue functions](../functions/multivalue.md).

## Type checking

In version 2 the compiler types every expression against the Index model before execution:

* A `where` predicate must be boolean (error `SQL3005`).
* A function argument of the wrong type is error `SQL3003`; a wrong named argument type is error `SQL3004`.
* An expression can nest at most 32 levels and contain at most 4,096 nodes (error `SQL5008`).

Version 1 reports many of these as warnings instead. See [Language versions](../versions.md).

## Related

* [Functions](../functions/README.md)
* [eval](../commands/eval.md)
* [where](../commands/where.md)
* [Data types](../data-types.md)
