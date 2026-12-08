---
description: "Define your own exact aggregate for stats from sums, counts, minimums and maximums with the StrikeQL defagg command."
tags: [StrikeQL, Commands, defagg]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# defagg

`defagg` defines your own aggregate as a calculation on `sum`, `count`, `min` and `max` of its parameters. Each Indexer works out those parts exactly, and the calculation runs after the parts are combined. The result is exact however many Indexers hold the data. Use the definition in a later `stats` stage.

## Syntax

{% code title="Syntax | the defagg command" %}
```strikeql
| defagg <name>(<parameter>[, <parameter> ...]) = <calculation on sum(), count(), min() and max() of the parameters>
```
{% endcode %}

## Rules

* The body can combine `sum`, `count`, `min` and `max` of its parameters with arithmetic. Any other aggregate or field is refused.
* The name cannot be the name of a built-in function, and each parameter name is used once.
* Your aggregate works only in `stats`. In `eventstats`, `streamstats`, `timechart` and `chart` it is refused.
* In `stats`, call it with field names as arguments, and an optional `AS` name.

## Examples

{% code title="Windows Data View | the exact share of error events per channel" %}
```strikeql
winlog.channel IN ("System", "Application")
| eval is_error = if(winlog.level = "2", 1, 0), one = 1
| defagg share(part, all) = sum(part) / sum(all)
| stats share(is_error, one) AS error_share, count AS events by winlog.channel
| sort -error_share
```
{% endcode %}

{% code title="Metrics Data View | the spread of CPU readings per Node" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| defagg spread(v) = max(v) - min(v)
| stats spread(host.cpu_percent) AS cpu_spread, count AS readings by instance
| sort -cpu_spread
```
{% endcode %}

## Next steps

* [stats](stats.md)
* [let](let.md)
* [Aggregate functions](../functions/aggregate.md)
