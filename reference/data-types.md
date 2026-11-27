---
description: "Understand StrikeQL types, literals, null handling, numeric exactness and time units."
tags: [StrikeQL, Types, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Data types

StrikeQL keeps the native type of every value from storage to the result. A string never silently becomes a number, and a JSON integer stays an exact integer.

## Types

| Type | Aliases | Values | Result format |
| --- | --- | --- | --- |
| `bool` | `boolean` | `true`, `false` | JSON boolean |
| `int` | `integer` | Exact signed or unsigned integers | JSON integer |
| `float` | | Finite IEEE 754 numbers | JSON number |
| `number` | | `int` or `float` | JSON number |
| `string` | | UTF-8 text | JSON string |
| `multivalue` | `array` | An ordered list of values | JSON array |
| `object` | | A structured JSON object | JSON object |
| `timestamp` | | A UTC instant | RFC 3339 string in UTC, for example `2026-11-17T08:02:11.5512345Z` |
| `duration` | | A signed elapsed time | Number of seconds |
| `ip` | `ipaddr` | An IPv4 or IPv6 address | JSON string |
| `null` | | A missing or invalid value | JSON `null` |

Function signatures also use `any` for a parameter that accepts every type, and `array<T>` for a multivalue whose elements have type `T`.

## How types are decided

* A field declared by the Index model has the declared type. The metadata fields have fixed types; see [Fields](fields.md#metadata-fields-of-atlas-indexes).
* An undeclared document field is typed by its stored JSON value at run time. The compiler treats it as `any`.
* When values of different types meet, for example in `values()` or a `case()` result, the compiler joins them: `int` and `float` give `number`; other mixes give `any`.
* `typeof(x)` returns the compiler's type name when it is known, otherwise the run-time type: `int`, `float`, `bool`, `string`, `object`, `multivalue` or `null`.

{% code title="Windows Data View | inspect run-time types" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| head 1
| eval t_event = typeof(winlog.event_id), t_time = typeof(@timestamp), t_ip = typeof(src_endpoint.ip)
| fields t_event, t_time, t_ip
```
{% endcode %}

## Numbers

* Integer literals and stored JSON integers are exact. `sum()` and `range()` over integers return exact integers, and an exact result that leaves the JSON integer range is an error, not a rounded value.
* Arithmetic on two integers (`+`, `-`, `*`, `//`) stays exact; `/` always returns a float.
* A result that is not finite (overflow, `0 / 0`, `ln(0)`) is null.

## Multivalue

A multivalue is a field whose value is a JSON array, or the result of `values()`, `list()`, `split()`, `mvappend()` and other multivalue functions. A scalar passed to a multivalue function acts as a one-element multivalue. A JSON array stored as text is also understood as a multivalue by the multivalue functions. Multivalue functions return at most 100,000 elements; a larger result is null.

## Null

Null means the field is missing or the value is invalid.

| Situation | Behavior |
| --- | --- |
| Field missing from a row | The value is null |
| Comparison or arithmetic with null (version 2) | Null; see [Expressions](syntax/expressions.md#null-and-three-valued-logic) |
| `where` predicate is null | The row is dropped |
| Function argument is null | Most functions return null. `if`, `case`, `coalesce`, `nullif`, `isnull`, `isnotnull`, `in`, `to_json`, `isjson`, `typeof`, `mvfilter`, `any` and `all` accept null and evaluate it. |
| Aggregates | Null values are skipped: `count(field)` counts non-null values, `sum()` and `avg()` ignore nulls, `values()` and `list()` omit them |
| `sort` (version 2) | Nulls sort last ascending and first descending, unless you add `NULLS_FIRST` or `NULLS_LAST` |
| Replace nulls | `fillnull`, `coalesce()` |

## Time units

| Context | Units |
| --- | --- |
| Spans in `timechart`, `bin`, `transaction` and `sequence` | `ns`, `us`, `ms`, `s`, `m`, `h`, `d`, `w`; a bare number is seconds. The span must be positive and a whole number of nanoseconds. |
| Time range expressions (`earliest=`, `latest=`, the time picker) | `s`, `m`, `h` or `H`, `d`, `w`, `M` (month), `y` (year) |
| `relative_time()` modifiers | `s`, `m`, `h`, `d`, `w` and the calendar units `mon`, `q`, `y`, with long forms such as `minutes` and `months` |

An invalid duration is error `SQL1009`. An invalid time expression is error `SQL1010`.

## Type conversion

| Need | Use |
| --- | --- |
| Text to number, timestamp or duration to seconds | `tonumber()` |
| Any value to text, with optional number formats | `tostring()`, `printf()` |
| Text or number to boolean | `tobool()` |
| RFC 3339 text or epoch seconds to timestamp | `totimestamp()` |
| Text with a custom format to timestamp | `strptime()` |
| Convert several columns in place | `convert` |

## Related

* [Fields](fields.md)
* [Expressions](syntax/expressions.md)
* [Conversion functions](functions/conversion.md)
* [convert](commands/convert.md)
