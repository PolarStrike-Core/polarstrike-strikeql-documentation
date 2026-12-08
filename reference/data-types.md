---
description: "Understand StrikeQL types, values, missing values, exact numbers and time units."
tags: [StrikeQL, Types, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Data types

StrikeQL keeps the type of every value from storage to the result. Text never turns into a number on its own, and a whole number stays exact.

## Types

| Type | Also written | Values | How the result shows it |
| --- | --- | --- | --- |
| `bool` | `boolean` | `true`, `false` | `true` or `false` |
| `int` | `integer` | Exact whole numbers | A whole number |
| `float` | | Finite decimal numbers | A number |
| `number` | | `int` or `float` | A number |
| `string` | | UTF-8 text | Text |
| `multivalue` | `array` | An ordered list of values | A list |
| `object` | | A structured value with named keys | An object |
| `timestamp` | | A moment in UTC | An RFC 3339 time in UTC, such as `2026-12-04T08:02:11.5512345Z` |
| `duration` | | An elapsed time, positive or negative | A number of seconds |
| `ip` | `ipaddr` | An IPv4 or IPv6 address | Text |
| `null` | | A missing or invalid value | Empty |

Function descriptions also use `any` for an argument that accepts every type, and `array<T>` for a list whose items have type `T`.

## How a value gets its type

* A record field has a fixed type. See [Fields](fields.md#record-fields-of-atlas-indexes).
* A document field takes the type of the stored value when the query runs. The editor treats it as `any` while you write.
* When values of different types meet, for example in `values()` or in the results of `case()`, `int` and `float` give `number`, and other mixes give `any`.
* `typeof(x)` returns the type name: `int`, `float`, `bool`, `string`, `object`, `multivalue` or `null`.

{% code title="Windows Data View | see the types of three fields" %}
```strikeql
winlog.channel = "System"
| head 1
| eval t_event = typeof(winlog.event_id), t_time = typeof(@timestamp), t_record = typeof(winlog.record_id)
| fields t_event, t_time, t_record
```
{% endcode %}

## Numbers

* Whole numbers in a query and whole numbers stored in records are exact. `sum()` and `range()` over whole numbers return exact whole numbers. An exact result too large to show is an error, never a rounded value.
* `+`, `-`, `*` and `//` on two whole numbers stay exact; `/` always returns a decimal.
* A result that is not a finite number, such as `0 / 0` or `ln(0)`, is null.

## Multivalue

A multivalue is a field that holds a list, or the result of `values()`, `list()`, `split()`, `mvappend()` and the other multivalue functions. A single value given to a multivalue function acts as a list of one. A list stored as JSON text is read as a list by the multivalue functions. A multivalue function returns at most 100,000 items; a larger result is null.

## Null

Null means the field is missing or the value is not valid.

| Situation | What happens |
| --- | --- |
| A row lacks the field | The value is null |
| A comparison or arithmetic with null | The result is null. See [Expressions](syntax/expressions.md#missing-values-and-three-valued-logic) |
| The condition of `where` is null | The row is dropped |
| A function receives null | Most functions return null. `if`, `case`, `coalesce`, `nullif`, `isnull`, `isnotnull`, `in`, `to_json`, `isjson`, `typeof`, `mvfilter`, `any` and `all` accept null and work with it. |
| Aggregates | Null values are skipped: `count(field)` counts values that are not null, `sum()` and `avg()` ignore nulls, `values()` and `list()` leave them out |
| `sort` | Nulls come last when sorting up and first when sorting down, unless you add `NULLS_FIRST` or `NULLS_LAST` |
| Replace nulls | `fillnull`, `coalesce()` |

## Time units

| Where | Units |
| --- | --- |
| Spans in `timechart`, `bin`, `transaction` and `sequence` | `ns`, `us`, `ms`, `s`, `m`, `h`, `d`, `w`; a number alone is seconds. The span must be positive. |
| Time ranges (`earliest=`, `latest=`, the time picker) | `s`, `m`, `h` or `H`, `d`, `w`, `M` (month), `y` (year) |
| `relative_time()` | `s`, `m`, `h`, `d`, `w` and the calendar units `mon`, `q`, `y`, also written out, such as `minutes` and `months` |

A wrong span or duration is refused with "invalid duration literal". A wrong time expression is refused with "invalid earliest time expression" or a similar message.

## Convert between types

| You need | Use |
| --- | --- |
| Text to a number, or a time or duration to seconds | `tonumber()` |
| Any value to text, with an optional number format | `tostring()`, `printf()` |
| Text or a number to true or false | `tobool()` |
| RFC 3339 text or seconds since 1970 to a time | `totimestamp()` |
| Text in your own format to a time | `strptime()` |
| Several columns at once | `convert` |

## Next steps

* [Fields](fields.md)
* [Expressions](syntax/expressions.md)
* [Conversion functions](functions/conversion.md)
* [convert](commands/convert.md)
