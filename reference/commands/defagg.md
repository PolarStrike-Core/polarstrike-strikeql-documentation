---
description: "Define a compound aggregate that stays exact across Indexers with defagg, and use it in stats."
tags: [StrikeQL, Commands, Definitions, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# defagg

`defagg` defines a compound aggregate: arithmetic over `sum`, `count`, `min` and `max` of its parameters. Because those parts merge exactly across Indexers, the compound result is computed after the merge and is exact no matter how many Indexers hold the data. Use the definition in a later `stats` stage.

## Syntax

{% code title="Syntax" %}
```strikeql
| defagg <name>(<parameter>[, <parameter> ...]) = <arithmetic over sum(), count(), min(), max() of the parameters>
```
{% endcode %}

## Rules

* The body may combine `sum`, `count`, `min` and `max` of its parameters with arithmetic. Any other aggregate or field is an error (`SQL2105` for an undeclared field).
* The name cannot be a built-in function (`SQL2101`), and parameters must be unique (`SQL2102`).
* A compound aggregate works only in `stats`. In `eventstats`, `streamstats`, `timechart` and `chart` it is an error.
* In `stats`, call it with field names as arguments and an optional `AS` name. Its hidden component columns, named `__psagg_<n>`, never appear in the result.
* Execution profile: compile time.

## Examples

{% code title="Windows Data View | exact failure rate per host" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625)
| eval failed = if(winlog.event_id = "4625", 1, 0), succeeded = if(winlog.event_id = "4624", 1, 0)
| defagg failure_rate(bad, good) = sum(bad) / (sum(bad) + sum(good))
| stats failure_rate(failed, succeeded) AS failure_rate, count AS logons by device.hostname
| sort -failure_rate
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | spread of connection sizes per port" %}
```strikeql
asa.message_id IN (302014, 302016)
| defagg size_spread(b) = max(b) - min(b)
| stats size_spread(traffic.bytes) AS spread, count AS connections by dst_endpoint.port
| where connections >= 100
```
{% endcode %}

## Related

* [stats](stats.md)
* [let](let.md)
* [Aggregate functions](../functions/aggregate.md)
