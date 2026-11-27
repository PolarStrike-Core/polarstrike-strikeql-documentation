---
description: "Turn each element of a multivalue field into its own row with mvexpand."
tags: [StrikeQL, Commands, Multivalue]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# mvexpand

`mvexpand` replaces each row with one row per element of a multivalue field. The other columns are copied onto every new row.

## Syntax

{% code title="Syntax" %}
```strikeql
| mvexpand <field>
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<field>` | Yes | Exactly one multivalue field |

## Behavior

* A JSON array or a JSON array stored as text expands to one row per element.
* A scalar value passes through as one row.
* A row whose array is empty is removed.
* Execution profile: distributed per row.

## Examples

{% code title="Alerts Data View | alerts per MITRE ATT&CK technique (from Atlas Essentials)" %}
```strikeql
data_stream = "polarstrike.detection.alerts"
| mvexpand mitre.techniques
| stats count AS alerts, dc(rule.name) AS rules by mitre.techniques
| sort -alerts
| head 30
```
{% endcode %}

{% code title="Windows Data View | one row per DNS answer" %}
```strikeql
winlog.channel = "Microsoft-Windows-DNS-Client/Operational" AND _exists_:dns.answers
| eval answer = split(dns.answers, ";")
| mvexpand answer
| where answer != ""
| stats dc(device.hostname) AS hosts by dns.question.name, answer
```
{% endcode %}

## Related

* [makemv and nomv](makemv-and-nomv.md)
* [Multivalue functions](../functions/multivalue.md)
* [stats](stats.md)
