---
description: "Build a two-dimensional pivot with chart: rows from one field, optional columns from another."
tags: [StrikeQL, Commands, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# chart

`chart` is the non-time pivot. Each distinct value of the `OVER` field becomes a row; each distinct value of the optional `BY` field becomes a column.

## Syntax

{% code title="Syntax" %}
```strikeql
| chart <aggregate> [AS <name>] [, ...] OVER <field> [BY <field>]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<aggregate>` | Yes | Any [aggregate function](../functions/aggregate.md) except `defagg` compound aggregates |
| `AS <name>` | No | Output name of the aggregate |
| `OVER <field>` | Yes | Exactly one row field. Missing `OVER` is error `SQL1013`. |
| `BY <field>` | No | At most one split field |

`BY` after the aggregates and before `OVER` is an error: the row field goes after `OVER` and the split field after `BY`.

## Output

The `OVER` field as the first column, then the same column layout as [timechart](timechart.md#output): one column per aggregate without `BY`, one column per split value with one aggregate, and `<value>:<aggregate name>` columns with several aggregates. Split columns are sorted by label; missing cells are null.

## Examples

{% code title="Cisco ASA firewall Data View | denials by destination port and protocol" %}
```strikeql
log_type = "traffic" AND disposition IN ("denied", "dropped")
| chart count over dst_endpoint.port by network.protocol
```
{% endcode %}

{% code title="Linux sudo Data View | elevations and failures per user" %}
```strikeql
sudo.event IN ("elevate", "auth_failure", "denied")
| chart count AS events over actor.user.name by sudo.event
```
{% endcode %}

## Related

* [timechart](timechart.md)
* [untable and xyseries](untable-and-xyseries.md)
* [stats](stats.md)
