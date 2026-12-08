---
description: "Read, write and shift times in StrikeQL with now, strftime, strptime and relative_time."
tags: [StrikeQL, Functions, Time]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Time functions

Time functions read and return times in UTC. Where a function takes a time, you can also give a number of seconds since 1970. Each query takes one moment as its "now" when it starts, so `now()` returns the same time in every row and on every Indexer.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `now()` | timestamp | The moment the query started | `now()` |
| `strftime(timestamp: timestamp\|number, format: string)` | string | Writes a time as text in UTC, with directives such as `%Y-%m-%d %H:%M:%S`, `%A` for the weekday or `%H` for the hour. An invalid format gives null. | `strftime(@timestamp, "%Y-%m-%d")` |
| `strptime(value: string, format: string)` | timestamp | Reads text as a time, with the same directives. Text without an offset is read as UTC. A final `Z` is accepted where the format asks for `%z` or `%:z`. | `strptime(winlog.time_created, "%Y-%m-%dT%H:%M:%S%.f%:z")` |
| `relative_time(timestamp: timestamp\|number, modifier: string)` | timestamp | Moves a time by the offsets in the modifier, and can then round it down to the start of a unit | `relative_time(now(), "-7d@d")` |

## relative_time modifiers

A modifier is zero or more offsets with a sign, then an optional `@` and a unit to round down to: `-1d`, `+2h`, `-1mon@mon`, `@w`, `-7d@d`.

| Unit | Spellings | Kind |
| --- | --- | --- |
| Second | `s`, `sec`, `secs`, `second`, `seconds` | Fixed length |
| Minute | `m`, `min`, `mins`, `minute`, `minutes` | Fixed length |
| Hour | `h`, `hr`, `hrs`, `hour`, `hours` | Fixed length |
| Day | `d`, `day`, `days` | Fixed length |
| Week | `w`, `week`, `weeks` | Fixed length. `@w` goes back to the start of the week. |
| Month | `mon`, `month`, `months` | Calendar |
| Quarter | `q`, `quarter`, `quarters` | Calendar |
| Year | `y`, `yr`, `yrs`, `year`, `years` | Calendar |

An invalid modifier gives null. `@` always rounds down to the start of the unit, in UTC.

## Time arithmetic

You can also subtract one time from another and add durations to a time. See [Expressions](../syntax/expressions.md#time-arithmetic).

## Examples

{% code title="Windows Data View | System events per weekday and hour" %}
```strikeql
winlog.channel = "System"
| eval weekday = strftime(@timestamp, "%A"), hour = tonumber(strftime(@timestamp, "%H"))
| stats count by weekday, hour
| sort weekday, hour
```
{% endcode %}

{% code title="Windows Data View | services that changed start type since midnight UTC" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| where @timestamp >= relative_time(now(), "@d")
| stats count AS changes, latest(@timestamp) AS last_change by winlog.event_data.param1
```
{% endcode %}

{% code title="Windows Data View | how old each update event is, in minutes" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Microsoft-Windows-WindowsUpdateClient"
| eval age_minutes = round((now() - @timestamp) / 60, 0)
| fields @timestamp, winlog.event_id, winlog.event_data.updateTitle, age_minutes
```
{% endcode %}

## Next steps

* [Time ranges](../syntax/time-ranges.md)
* [Data types](../data-types.md#time-units)
* [Conversion functions](conversion.md)
