---
description: "Work with timestamps in StrikeQL expressions using now, strftime, strptime and relative_time."
tags: [StrikeQL, Functions, Time]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Time functions

Time functions read and produce UTC timestamps. A timestamp argument may also be a number of epoch seconds. Every query captures one evaluation time, so `now()` returns the same instant in every row and on every Indexer.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `now()` | timestamp | The query's captured evaluation time | `now()` |
| `strftime(timestamp: timestamp\|number, format: string)` | string | Format a timestamp in UTC with `strftime` directives such as `%Y-%m-%d %H:%M:%S`, `%A` (weekday) or `%H` (hour). An invalid format gives null. | `strftime(@timestamp, "%Y-%m-%d")` |
| `strptime(value: string, format: string)` | timestamp | Parse text with a format. Text without an offset is read as UTC. A trailing `Z` is accepted where the format asks for `%z` or `%:z`. | `strptime(winlog.time_created, "%Y-%m-%dT%H:%M:%S%.f%:z")` |
| `relative_time(timestamp: timestamp\|number, modifier: string)` | timestamp | Shift a timestamp by offsets and optionally snap it down to a unit start | `relative_time(now(), "-7d@d")` |

## relative_time modifiers

A modifier is zero or more signed offsets, then an optional `@` and a snap unit: `-1d`, `+2h`, `-1mon@mon`, `@w`, `-7d@d`.

| Unit | Spellings | Kind |
| --- | --- | --- |
| Second | `s`, `sec`, `secs`, `second`, `seconds` | Fixed |
| Minute | `m`, `min`, `mins`, `minute`, `minutes` | Fixed |
| Hour | `h`, `hr`, `hrs`, `hour`, `hours` | Fixed |
| Day | `d`, `day`, `days` | Fixed |
| Week | `w`, `week`, `weeks` | Fixed; snapping goes back to the start of the week |
| Month | `mon`, `month`, `months` | Calendar |
| Quarter | `q`, `quarter`, `quarters` | Calendar |
| Year | `y`, `yr`, `yrs`, `year`, `years` | Calendar |

An invalid modifier gives null. Snapping always goes down to the start of the unit, in UTC.

## Time arithmetic

You can also subtract timestamps and add durations directly. See [Expressions](../syntax/expressions.md#time-arithmetic).

## Examples

{% code title="Windows Data View | failed logons outside office hours" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| eval hour = tonumber(strftime(@timestamp, "%H")), weekday = strftime(@timestamp, "%A")
| where hour < 7 OR hour >= 19 OR weekday = "Saturday" OR weekday = "Sunday"
| stats count by actor.user.name, weekday
```
{% endcode %}

{% code title="Windows Data View | accounts locked out since midnight UTC" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4740
| where @timestamp >= relative_time(now(), "@d")
| stats count AS lockouts, latest(device.hostname) AS last_reporter by actor.user.name
```
{% endcode %}

{% code title="Windows Data View | event age in minutes" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4720
| eval age_minutes = round((now() - @timestamp) / 60, 0)
| fields @timestamp, actor.user.name, age_minutes
```
{% endcode %}

## Related

* [Time ranges](../syntax/time-ranges.md)
* [Data types](../data-types.md#time-units)
* [Conversion functions](conversion.md)
