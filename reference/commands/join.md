---
description: "Join the current rows with a subsearch on one key field with join, as an inner or left join."
tags: [StrikeQL, Commands, Correlation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# join

`join` runs a subsearch, then matches its rows to the current rows on one key field and adds the subsearch's other columns. An inner join keeps only matched rows; a left join keeps every current row.

## Syntax

{% code title="Syntax" %}
```strikeql
| join [type=inner|left] <field> [ <subsearch> ]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `type=` | No | `inner` | `inner`, or `left` (`outer` is accepted as `left`). May appear once. |
| `<field>` | Yes | | Exactly one key field. The subsearch result must contain a column with the same name. |
| `[ <subsearch> ]` | Yes | | A complete query in brackets. Nothing may follow the closing bracket. |

## Behavior

* Keys compare with their native types, so a number key matches the same number.
* The subsearch must have at most one row per key. Duplicate keys are an error: aggregate or deduplicate the subsearch, for example with `stats ... by <field>`.
* The subsearch must stay within `query.subsearch_max_rows` (default 10,000, error `SQL5005`).
* Execution profile: single execution owner.

## Examples

{% code title="Windows Data View | successful logons from addresses with many failures" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| stats count AS logons, values(actor.user.name) AS accounts by src_endpoint.ip
| join src_endpoint.ip [ winlog.channel = "Security" AND winlog.event_id = 4625 | stats count AS failures by src_endpoint.ip | where failures >= 20 ]
| sort -failures
```
{% endcode %}

{% code title="Everything Data View | SSH and sudo activity per user, keeping users without sudo" %}
```strikeql
from index=linux_auth ssh.event = "accepted"
| stats count AS ssh_logins by actor.user.name
| join type=left actor.user.name [ from index=linux_sudo sudo.event = "elevate" | stats count AS elevations by actor.user.name ]
| fillnull value=0 elevations
```
{% endcode %}

## Related

* [append and appendcols](append-and-appendcols.md)
* [lookup](lookup.md)
* [Pipelines](../syntax/pipelines.md#subsearches)
