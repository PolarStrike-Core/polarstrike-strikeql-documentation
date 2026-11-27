---
description: "Floor a numeric, timestamp or duration field to a span with bin, for histograms and time slots."
tags: [StrikeQL, Commands, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# bin

`bin` (alias `bucket`) rounds a field down to a multiple of a span and writes the result to the same field or to a new one. Use it to group continuous values before `stats`.

## Syntax

{% code title="Syntax" %}
```strikeql
| bin <field> [span=<span>] [AS <output>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `<field>` | Yes | | One numeric, timestamp or duration field |
| `span=` | No | `1` | A positive number, or a duration with `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w` |
| `AS <output>` | No | the field itself | Output column |

## Behavior

* Numbers: `floor(value / span) * span`.
* Timestamps (version 2): the bucket start as an RFC 3339 UTC timestamp, aligned to the Unix epoch. Version 1 works on epoch seconds.
* Rows whose value is not a number or timestamp are left unchanged.

## Examples

{% code title="Cisco ASA firewall Data View | beaconing check with five-minute slots (from the shipped Detection Rule)" %}
```strikeql
asa.message_id IN (302014, 302016, 302021) AND NOT dst_endpoint.port IN (53, 123, 853)
| where is_internal_ip(src_endpoint.ip) AND NOT is_internal_ip(dst_endpoint.ip)
| bin @timestamp span=5m AS slot
| stats count AS connections, dc(slot) AS active_slots by src_endpoint.ip, dst_endpoint.ip, dst_endpoint.port
| where active_slots >= 10
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | connection size histogram" %}
```strikeql
asa.message_id IN (302014, 302016)
| bin traffic.bytes span=100000 AS size_bucket
| stats count by size_bucket
| sort size_bucket
```
{% endcode %}

## Related

* [timechart](timechart.md)
* [stats](stats.md)
* [Time ranges](../syntax/time-ranges.md)
