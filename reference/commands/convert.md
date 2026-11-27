---
description: "Convert columns to number, string, boolean or canonical UTC timestamp values with convert."
tags: [StrikeQL, Commands, Types]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# convert

`convert` changes the type of one or more columns. A value that cannot be converted becomes null; the command never guesses.

## Syntax

{% code title="Syntax" %}
```strikeql
| convert <function>(<field>) [AS <output>] [, <function>(<field>) [AS <output>] ...]
```
{% endcode %}

## Conversion functions

| Function names | Result |
| --- | --- |
| `number`, `num`, `tonumber` | Number. Text must be a valid number. |
| `string`, `str`, `tostring` | String |
| `bool`, `boolean`, `tobool` | Boolean |
| `timestamp`, `time`, `datetime` | Canonical UTC timestamp from RFC 3339 text or epoch seconds |

Each function takes exactly one field. Without `AS`, the result replaces the field. Any other function name is an error.

## Examples

{% code title="Cisco ASA firewall Data View | message IDs as numbers for range logic" %}
```strikeql
log_type = "traffic"
| convert number(asa.message_id) AS message_number
| where message_number >= 302013 AND message_number <= 302016
| stats count by message_number
```
{% endcode %}

{% code title="Windows Data View | logon type as a number" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| convert number(logon_type_id) AS logon_type
| where logon_type = 10
| stats count by device.hostname
```
{% endcode %}

## Related

* [Conversion functions](../functions/conversion.md)
* [Data types](../data-types.md)
* [eval](eval.md)
