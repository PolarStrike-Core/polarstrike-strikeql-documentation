---
description: "Aggregate rows into groups with stats, choose output names, and know how grouping keys and compound aggregates behave."
tags: [StrikeQL, Commands, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# stats

`stats` collapses the rows into one row per group and computes aggregates for each group. Without `BY` it returns one row for all input rows.

## Syntax

{% code title="Syntax" %}
```strikeql
| stats <aggregate> [AS <name>] [, <aggregate> [AS <name>] ...] [BY <field> [, <field> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<aggregate>` | Yes, one or more | An aggregate function call such as `count`, `dc(src_endpoint.ip)` or `perc95(traffic.bytes)`, or a `defagg` compound aggregate. See [Aggregate functions](../functions/aggregate.md). |
| `AS <name>` | No | Output column name. Without it, the column is named after the call text, for example `dc(src_endpoint.ip)`. |
| `BY <fields>` | No | Grouping fields, separated by commas or spaces |

## Output

One row per distinct combination of `BY` values, with the `BY` columns first and then one column per aggregate. Group keys keep their native type: the string `"4624"`, the integer `4624`, `true` and null are four different groups. Rows that lack a `BY` field form a group whose key is null. Group order is not significant; add `sort` for a defined order.

## Rules

* An aggregate argument must be a plain field. A nested expression such as `sum(round(traffic.bytes))` is an error; compute it first with `eval`.
* A scalar function in aggregate position is error `SQL3008`. An unknown aggregate is error `SQL1002`.
* `BY` must come after every aggregate (error `SQL1012`).
* `defagg` compound aggregates are supported only in `stats`.
* Execution profile: distributed when reducible. Exact and mergeable aggregates (`count`, `sum`, `min`, `max`, `avg`, `dc`, `estdc`, `estperc`, variance) merge across Indexers.

## Examples

{% code title="Windows Data View | brute force per account (from the shipped Detection Rule)" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count AS failures, dc(src_endpoint.ip) AS sources, values(src_endpoint.ip) AS source_addresses, values(device.hostname) AS reporting_hosts by actor.user.name
| where failures >= 10
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | bytes per destination port" %}
```strikeql
asa.message_id IN (302014, 302016)
| stats count AS connections, sum(traffic.bytes) AS bytes, perc95(traffic.bytes) AS p95_bytes by dst_endpoint.port
| sort -bytes
| head 20
```
{% endcode %}

{% code title="Linux auditd Data View | executions per host and user" %}
```strikeql
audit.type = "SYSCALL" AND audit.syscall_name IN ("execve", "execveat")
| stats count AS executions, dc(process.file.path) AS binaries by device.hostname, actor.user.name
| sort -executions
```
{% endcode %}

## Related

* [Aggregate functions](../functions/aggregate.md)
* [eventstats](eventstats.md)
* [timechart](timechart.md)
* [defagg](defagg.md)
