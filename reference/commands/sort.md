---
description: "Order rows by one or more columns with sort, with direction and null placement per key."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# sort

`sort` orders the rows by one or more keys. Each key has a direction and an optional null placement.

## Syntax

{% code title="Syntax" %}
```strikeql
| sort [+|-]<field> [ASC|DESC] [NULLS_FIRST|NULLS_LAST] [, ...]
```
{% endcode %}

## Arguments

| Part | Default | Description |
| --- | --- | --- |
| `<field>` | | Sort key. Keys are separated by commas or spaces. A key listed twice is an error. |
| `-` prefix or `DESC` | ascending | Descending order. Use either the prefix or the keyword, not both. |
| `+` prefix or `ASC` | ascending | Ascending order |
| `NULLS_FIRST`, `NULLS_LAST` | see below | Null placement for this key |

A modifier before any field, or a duplicated modifier, is an error.

## Ordering rules

* Numbers compare by value, timestamps by instant, strings by code point.
* In version 2, without a null modifier, nulls come last in ascending order and first in descending order.
* Rows with equal keys keep their relative order.
* Execution profile: global coordinator stage.

## Examples

{% code title="Cisco ASA firewall Data View | busiest sources first" %}
```strikeql
log_type = "traffic" | stats sum(traffic.bytes) AS bytes by src_endpoint.ip | sort -bytes | head 20
```
{% endcode %}

{% code title="Windows Data View | several keys with explicit null placement" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| stats count AS logons by device.hostname, src_endpoint.ip
| sort device.hostname ASC, logons DESC NULLS_LAST
```
{% endcode %}

## Related

* [head and tail](head-and-tail.md)
* [Data types](../data-types.md#null)
* [dedup](dedup.md)
