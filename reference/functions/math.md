---
description: "Calculate with numbers in StrikeQL with abs, ceil, floor, round, sqrt, pow, log, ln, exp, mod, floordiv and pi."
tags: [StrikeQL, Functions, Math]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Math functions

Math functions take numbers. They do not read text as a number: text such as `"42"` gives null, so convert a text field with `tonumber()` first. A result that is not a finite number, such as `sqrt(-1)` or `ln(0)`, is null.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `abs(value: number)` | number | The value without its sign. Whole numbers stay exact. | `abs(change)` |
| `ceil(value: number)` | number | Rounds up. A whole number comes back unchanged. | `ceil(host.cpu_percent)` |
| `floor(value: number)` | number | Rounds down. A whole number comes back unchanged. | `floor(host.memory_percent)` |
| `round(value: number, precision: int = 0)` | number | Rounds to `precision` decimals, from -308 to 308. A half rounds away from zero. A whole number with precision 0 comes back unchanged. | `round(host.cpu_percent, 1)` |
| `sqrt(value: number)` | number | The square root | `sqrt(variance)` |
| `pow(base: number, exponent: number)` | number | `base` to the power `exponent` | `pow(1024, 3)` |
| `log(value: number, base?: number)` | number | The logarithm, base 10 when you leave out `base` | `log(host.disk_bytes, 2)` |
| `ln(value: number)` | number | The natural logarithm | `ln(host.disk_bytes)` |
| `exp(value: number)` | number | e to the power `value` | `exp(1)` |
| `mod(value: number, divisor: number)` | number | The remainder. Whole numbers stay exact. A divisor of 0 gives null. | `mod(tonumber(winlog.record_id), 2)` |
| `floordiv(value: number, divisor: number)` | number | Divides and rounds down, the same as `value // divisor`. A divisor of 0 gives null. | `floordiv(host.disk_bytes, 1073741824)` |
| `pi()` | number | The number pi | `pi()` |

## Examples

{% code title="Metrics Data View | disk use of each Node in gigabytes and percent" %}
```strikeql
data_stream = "polarstrike.node.metrics" AND host.disk_total_bytes > 0
| eval used_gb = round(host.disk_bytes / pow(1024, 3), 1), used_percent = round(100 * host.disk_bytes / host.disk_total_bytes, 1)
| stats latest(used_gb) AS used_gb, latest(used_percent) AS used_percent by instance
```
{% endcode %}

{% code title="Metrics Data View | CPU readings in steps of 10 percent" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| eval cpu_step = floor(host.cpu_percent / 10) * 10
| stats count by cpu_step
| sort cpu_step
```
{% endcode %}

## Next steps

* [Expressions](../syntax/expressions.md#arithmetic)
* [Conversion functions](conversion.md)
* [Aggregate functions](aggregate.md)
