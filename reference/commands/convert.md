---
description: "Change the type of columns to number, text, true or false, or time with the StrikeQL convert command."
tags: [StrikeQL, Commands, convert]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# convert

`convert` changes the type of one or more columns. A value that cannot be converted becomes null. The command never guesses.

## Syntax

{% code title="Syntax | the convert command" %}
```strikeql
| convert <function>(<field>) [AS <output>] [, <function>(<field>) [AS <output>] ...]
```
{% endcode %}

## Conversions

| Write | Result |
| --- | --- |
| `number`, `num` or `tonumber` | A number. The text must be a valid number. |
| `string`, `str` or `tostring` | Text |
| `bool`, `boolean` or `tobool` | True or false |
| `timestamp`, `time` or `datetime` | A time in UTC, from RFC 3339 text or seconds since 1970 |

Each conversion takes one field. Without `AS`, the result replaces the field. Any other name is refused.

## Examples

{% code title="Windows Data View | event IDs as numbers, for a range" %}
```strikeql
winlog.channel = "System"
| convert number(winlog.event_id) AS event_number
| where event_number >= 7000 AND event_number < 8000
| stats count by event_number
```
{% endcode %}

{% code title="Windows Data View | the time Windows wrote each event, as a time" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id = 400
| convert timestamp(winlog.time_created) AS created
| eval delay_seconds = tonumber(@timestamp - created)
| fields @timestamp, created, delay_seconds
| head 20
```
{% endcode %}

## Next steps

* [Conversion functions](../functions/conversion.md)
* [Data types](../data-types.md)
* [eval](eval.md)
