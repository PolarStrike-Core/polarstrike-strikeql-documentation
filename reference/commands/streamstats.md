---
description: "Compute running aggregates in row order with streamstats, with optional windows and current-row exclusion."
tags: [StrikeQL, Commands, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# streamstats

`streamstats` walks the rows in their current order and adds running aggregates to each row. With `BY`, each group keeps its own running state. Sort the rows first so that "running" means what you intend.

## Syntax

{% code title="Syntax" %}
```strikeql
| streamstats [window=<n>] [current=<bool>] <aggregate> [AS <name>] [, ...] [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `window=` | No | `0` | Number of trailing rows per group to aggregate; `0` means every earlier row |
| `current=` | No | `true` | `false` excludes the current row from its own aggregate. Accepts `true`, `false`, `t`, `f`, `1`, `0`, `yes`, `no`. |
| `<aggregate>` | Yes | | Any [aggregate function](../functions/aggregate.md) except `defagg` compound aggregates |
| `AS <name>` | No | call text | Output column name |
| `BY <fields>` | No | | Grouping fields |

Each option may appear once.

## Output

The input rows in the same order, each with one added column per aggregate. Values computed by `streamstats` never feed later aggregates in the same stage.

## Limits

One `streamstats` stage may perform at most 16,777,216 aggregate evaluations (rows times window members); more is error `SQL5002`. Order requirement: input order.

## Examples

{% code title="Windows Data View | running count of failed logons per account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| sort @timestamp
| streamstats count AS failures_so_far by actor.user.name
| where failures_so_far = 10
| fields @timestamp, actor.user.name, src_endpoint.ip, failures_so_far
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | moving sum of bytes over the previous five teardowns" %}
```strikeql
asa.message_id IN (302014, 302016)
| sort @timestamp
| streamstats window=5 current=false sum(traffic.bytes) AS previous_five_bytes by src_endpoint.ip
| where traffic.bytes > previous_five_bytes
```
{% endcode %}

## Related

* [eventstats](eventstats.md)
* [delta and autoregress](delta-and-autoregress.md)
* [trendline](trendline.md)
