---
description: "Add the columns of a subsearch to the rows that share a key with the StrikeQL join command."
tags: [StrikeQL, Commands, join, Subsearch]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# join

`join` runs a subsearch, matches its rows to the current rows on one key field, and adds the other columns of the subsearch. An inner join keeps only the rows that found a match. A left join keeps every current row.

## Syntax

{% code title="Syntax | the join command" %}
```strikeql
| join [type=inner|left] <field> [ <subsearch> ]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `type=` | No | `inner` | `inner` or `left`. `outer` is taken as `left`. Can appear once. |
| `<field>` | Yes | | One key field. The subsearch result must have a column with the same name. |
| `[ <subsearch> ]` | Yes | | A whole query in square brackets. Nothing can follow the closing bracket. |

## How it works

* Keys compare with their types, so a number key matches the same number, not the same text.
* The subsearch can have only one row for each key. Repeated keys are refused, so sum up the subsearch first, for example with `stats ... by <field>`.
* `join` uses the complete result of the subsearch, never a cut-short one. Its rows count against the query memory. See [Limits](../limits.md).

## Examples

{% code title="Windows Data View | hosts with both service changes and PowerShell script blocks" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| stats count AS service_changes by device.hostname
| join device.hostname [
    winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
    | stats count AS script_blocks by device.hostname
  ]
| sort -script_blocks
```
{% endcode %}

{% code title="Everything Data View | Node CPU next to the audit events, keeping Nodes without events" %}
```strikeql
from index=metrics data_stream = "polarstrike.node.metrics"
| stats avg(host.cpu_percent) AS avg_cpu by _realm_id
| join type=left _realm_id [
    from index=audit *
    | stats count AS audit_events by _realm_id
  ]
| fillnull value=0 audit_events
```
{% endcode %}

## Next steps

* [append and appendcols](append-and-appendcols.md)
* [lookup](lookup.md)
* [Pipelines](../syntax/pipelines.md#subsearches)
