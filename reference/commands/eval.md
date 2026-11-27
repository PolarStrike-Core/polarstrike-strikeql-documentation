---
description: "Compute new or replacement columns with eval, one or several assignments per stage."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# eval

`eval` computes one or more columns from expressions. Each assignment writes its result to the named column, creating it or replacing an existing one.

## Syntax

{% code title="Syntax" %}
```strikeql
| eval <field> = <expression> [, <field> = <expression> ...]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<field>` | Yes | Target column. A dotted path or a quoted identifier is allowed. |
| `<expression>` | Yes | Any [expression](../syntax/expressions.md) |

## Behavior

* Assignments are separated by top-level commas. Commas inside function calls stay with the call.
* Assignments run left to right, so a later assignment can use a column an earlier one created.
* A missing `=` is error `SQL1020`; a missing target or expression is error `SQL3001`.
* Execution profile: distributed per row.

## Examples

{% code title="Windows Data View | effective failure reason (from the Windows authentication dashboard)" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| eval reason_code = if(winlog.event_data.SubStatus = "0x0", winlog.event_data.Status, winlog.event_data.SubStatus)
| stats count AS failures, dc(actor.user.name) AS accounts by reason_code
| lookup windows_logon_failure_codes reason_code
| sort -failures
```
{% endcode %}

{% code title="Windows Data View | several assignments in one stage" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4720, 4728, 4732, 4756)
| eval account_sid = coalesce(winlog.event_data.MemberSid, winlog.event_data.TargetSid), created = if(winlog.event_id = "4720", 1, 0), added = 1 - created
| stats sum(created) AS creations, sum(added) AS group_additions by account_sid
| where creations >= 1 AND group_additions >= 1
```
{% endcode %}

{% code title="Alerts Data View | normalize severity text" %}
```strikeql
data_stream = "polarstrike.detection.alerts"
| eval alert_severity = lower(_severity)
| timechart span=1h count by alert_severity
```
{% endcode %}

## Related

* [Expressions](../syntax/expressions.md)
* [Functions](../functions/README.md)
* [where](where.md)
* [foreach](foreach.md)
