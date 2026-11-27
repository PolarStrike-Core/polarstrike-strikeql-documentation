---
description: "Convert and format values in StrikeQL with tonumber, tostring, printf, tobool, totimestamp and typeof."
tags: [StrikeQL, Functions, Conversion]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Conversion functions

Conversion functions change a value's type or format it as text. A value that cannot be converted gives null.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `tonumber(value: any)` | number | Parse text as a number. A timestamp or duration becomes seconds. Invalid text gives null. | `tonumber(asa.message_id)` |
| `tostring(value: any, mode?: string)` | string | Text form of a value. With a mode, format a number: `"commas"` (thousands separators, two decimals for fractions), `"duration"` (seconds as `HH:MM:SS`, or `D+HH:MM:SS` past a day) or `"hex"` (`0x` and upper-case hex). An unknown mode or a non-number gives null. | `tostring(traffic.bytes, "commas")` |
| `printf(format: string, value: any, ...)` | string | C-style formatting: `%s`, `%d`, `%x`, `%X`, `%o`, `%f` with optional `.N` precision (default 6, at most 1,024), and `%%`. A malformed format or a missing or mistyped argument gives null. | `printf("%s logged on %d times", actor.user.name, logons)` |
| `tobool(value: any)` | bool | `true`, `1`, `yes`, `on` are true; `false`, `0`, `no`, `off` and empty text are false (case-insensitive). Numbers: non-zero is true. Anything else gives null. | `tobool(winlog.event_data.Signed)` |
| `totimestamp(value: timestamp\|number\|string)` | timestamp | RFC 3339 text or epoch seconds as a canonical UTC timestamp. Alias `todatetime`. | `totimestamp(winlog.time_created)` |
| `typeof(value: any)` | string | The compiler's type name when known, otherwise the run-time type: `int`, `float`, `bool`, `string`, `object`, `multivalue` or `null`. Accepts null. | `typeof(winlog.event_id)` |

## Examples

{% code title="Windows Data View | session lengths as readable durations" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4634)
| transaction BY actor.user.name maxpause=8h
| eval session_length = tostring(duration, "duration")
| fields _time, actor.user.name, eventcount, session_length
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | a one-line summary per source" %}
```strikeql
asa.message_id IN (302014, 302016)
| stats count AS connections, sum(traffic.bytes) AS bytes by src_endpoint.ip
| eval summary = printf("%s: %d connections, %.1f MB", src_endpoint.ip, connections, bytes / 1048576)
| sort -bytes
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | numeric message IDs" %}
```strikeql
log_type = "traffic"
| eval message_number = tonumber(asa.message_id)
| where message_number >= 302013 AND message_number <= 302016
| stats count by message_number
```
{% endcode %}

## Related

* [convert](../commands/convert.md)
* [Data types](../data-types.md)
* [Time functions](time.md)
