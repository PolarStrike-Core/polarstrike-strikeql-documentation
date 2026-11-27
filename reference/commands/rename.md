---
description: "Rename one or more result columns with rename src AS dst."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# rename

`rename` moves the values of a column to a new name. The new name takes the old column's position.

## Syntax

{% code title="Syntax" %}
```strikeql
| rename <source> AS <target> [, <source> AS <target> ...]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<source> AS <target>` | Yes, one or more | Comma-separated pairs. Both names must be non-empty. `AS` is required (error `SQL1013` without it). |

## Behavior

* If `<source>` is not a visible column, `<target>` is appended as a new column.
* Execution profile: distributed per row.

## Examples

{% code title="Linux sudo Data View | friendlier column names for a report" %}
```strikeql
sudo.event = "elevate"
| stats count AS elevations by actor.user.name, sudo.target_user
| rename actor.user.name AS invoking_user, sudo.target_user AS run_as
```
{% endcode %}

{% code title="Windows Data View | name the Defender columns for a table panel" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Defender/Operational" AND winlog.event_id IN (1006, 1116)
| stats count AS detections by threat.name, device.hostname
| rename threat.name AS threat, device.hostname AS host
```
{% endcode %}

## Related

* [fields and table](fields.md)
* [eval](eval.md)
