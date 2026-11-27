---
description: "Compute with numbers in StrikeQL using abs, ceil, floor, round, sqrt, pow, log, ln, exp, mod, floordiv and pi."
tags: [StrikeQL, Functions, Math]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Math functions

Math functions take numbers. In version 2 they do not convert text: a string argument such as `"42"` gives null, so convert text fields with `tonumber()` first. A result that is not finite (for example `sqrt(-1)` or `ln(0)`) is null.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `abs(value: number)` | number | Absolute value; integers stay exact | `abs(delta_failures)` |
| `ceil(value: number)` | number | Round up; integers are returned unchanged | `ceil(avg_bytes)` |
| `floor(value: number)` | number | Round down; integers are returned unchanged | `floor(duration / 60)` |
| `round(value: number, precision: int = 0)` | number | Round half away from zero to `precision` decimals (`-308` to `308`); an integer with precision 0 is unchanged | `round(100 * failures / total, 1)` |
| `sqrt(value: number)` | number | Square root | `sqrt(var_bytes)` |
| `pow(base: number, exponent: number)` | number | `base` to the power `exponent` | `pow(2, 10)` |
| `log(value: number, base?: number)` | number | Logarithm; base 10 when `base` is omitted | `log(traffic.bytes)` |
| `ln(value: number)` | number | Natural logarithm | `ln(traffic.bytes)` |
| `exp(value: number)` | number | e to the power `value` | `exp(1)` |
| `mod(value: number, divisor: number)` | number | Remainder; integers stay exact; divisor 0 gives null | `mod(dst_endpoint.port, 1000)` |
| `floordiv(value: number, divisor: number)` | number | Floored quotient, the same as `value // divisor`; divisor 0 gives null | `floordiv(traffic.bytes, 1048576)` |
| `pi()` | number | The constant pi | `pi()` |

## Examples

{% code title="Cisco ASA firewall Data View | megabytes per connection, rounded" %}
```strikeql
asa.message_id IN (302014, 302016)
| eval megabytes = round(traffic.bytes / 1048576, 2)
| stats sum(megabytes) AS total_mb, max(megabytes) AS largest_mb by src_endpoint.ip
| sort -total_mb
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | size order of magnitude" %}
```strikeql
asa.message_id IN (302014, 302016) AND traffic.bytes > 0
| eval magnitude = floor(log(traffic.bytes))
| stats count by magnitude
| sort magnitude
```
{% endcode %}

## Related

* [Expressions](../syntax/expressions.md#arithmetic)
* [Conversion functions](conversion.md)
* [Aggregate functions](aggregate.md)
