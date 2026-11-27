---
description: "Remove duplicate rows by one or more key fields with dedup, keeping the first N rows per key."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# dedup

`dedup` keeps the first rows for each distinct combination of key fields and drops the rest. Kept rows stay in their input order.

## Syntax

{% code title="Syntax" %}
```strikeql
| dedup <field> [, <field> ...] [KEEP <n>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `<field>` | Yes | | Key fields, separated by commas or spaces. A field listed twice is an error. |
| `KEEP <n>` | No | `1` | Rows to keep per key, at least 1 |

## Behavior

* Keys compare with their native types; a missing value is its own key.
* Order requirement: input order. Execution profile: global coordinator stage.

## Examples

{% code title="Windows Data View | the latest logon per account and host" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| sort -@timestamp
| dedup actor.user.name, device.hostname
| fields @timestamp, actor.user.name, device.hostname, src_endpoint.ip, logon_type_id
```
{% endcode %}

{% code title="Linux SSH authentication Data View | the three most recent failures per source" %}
```strikeql
ssh.event = "failed"
| sort -@timestamp
| dedup src_endpoint.ip KEEP 3
```
{% endcode %}

## Related

* [sort](sort.md)
* [head and tail](head-and-tail.md)
* [stats](stats.md)
