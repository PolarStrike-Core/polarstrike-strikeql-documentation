---
description: "Keep only the columns you list, or remove columns, with fields and its alias table."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# fields and table

`fields` (alias `table`) projects the result to the listed columns, in the listed order. With a leading `-`, it removes the listed columns and keeps the rest.

## Syntax

{% code title="Syntax" %}
```strikeql
| fields [+] <field> [, <field> ...]
| fields - <field> [, <field> ...]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `+` | No | Explicit keep mode; same as no prefix |
| `-` | No | Remove mode |
| `<field>` | Yes, at least one | Columns separated by commas or spaces. A name listed twice is an error. |

## Behavior

* A listed column that no row has is still part of the result, with null values.
* Execution profile: distributed per row.

## Examples

{% code title="Windows Data View | newest service installations (from the Windows persistence dashboard)" %}
```strikeql
(winlog.channel = "System" AND winlog.event_id = 7045) OR (winlog.channel = "Security" AND winlog.event_id = 4697)
| fields winlog.time_created, device.hostname, service.name, service.image_path, service.type, service.start_type, service.account
| sort -winlog.time_created
| head 100
```
{% endcode %}

{% code title="Linux auditd Data View | drop the raw event from the result" %}
```strikeql
audit.type = "EXECVE" | fields - event.original, input, source
```
{% endcode %}

## Related

* [rename](rename.md)
* [sort](sort.md)
* [eval](eval.md)
