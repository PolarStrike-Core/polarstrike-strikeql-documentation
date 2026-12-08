---
description: "Summarize groups of rows in StrikeQL with count, sum, avg, percentiles, rate, latest, values and the other aggregate functions."
tags: [StrikeQL, Functions, Aggregate]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Aggregate functions

Aggregate functions compute one value for each group in `stats`, `eventstats`, `streamstats`, `timechart` and `chart`, and inside `defagg`. The argument must be a field. To aggregate a calculation, compute it with `eval` first.

{% hint style="warning" %}
The number aggregates (`sum`, `avg`, `min`, `max`, `range`, percentiles, variance, `rate`, `increase`) use only number values. A field that holds numbers as text, such as `winlog.event_id`, adds nothing. Convert it first: `eval event_number = tonumber(winlog.event_id)`.
{% endhint %}

## Counting

| Signature | Returns | What it does |
| --- | --- | --- |
| `count`, `count()` | int | The rows in the group. Also `c`. |
| `count(field)` | int | The rows where the field has a value that is not null |
| `dc(field)` | int | The exact number of different values that are not null. Values of different types count as different. Also `distinct_count`. |
| `estdc(field)` | int | An estimate of the number of different values, with an error of about 0.8% and a fixed memory use. Also `estcount` and `estdistinct_count`. |

## Sums and extremes

| Signature | Returns | What it does |
| --- | --- | --- |
| `sum(field: number)` | number | The total. Whole numbers give an exact whole number. A total too large to keep exact is an error. |
| `avg(field: number)` | number | The average. Also `mean`. |
| `min(field: number)` | number | The smallest number |
| `max(field: number)` | number | The largest number |
| `range(field: number)` | number | `max` minus `min` |

## Percentiles and spread

| Signature | Returns | What it does |
| --- | --- | --- |
| `median(field: number)` | number | The exact middle value, the 50th percentile |
| `perc<N>(field: number)` | number | The exact Nth percentile, with `N` from 0 to 100, such as `perc95` or `perc99.9`. Between two values it takes a point on the line between them. Also `p<N>` and `percentile<N>`. |
| `estperc<N>(field: number)` | number | An estimate of the Nth percentile, with a fixed memory use |
| `estmedian(field: number)` | number | An estimate of the median, with a fixed memory use |
| `stdev(field: number)` | number | The sample standard deviation, which divides by the count minus 1. One value gives 0. Also `stddev`. |
| `stdevp(field: number)` | number | The population standard deviation. Also `stddevp`. |
| `var(field: number)` | number | The sample variance. Also `variance`. |
| `varp(field: number)` | number | The population variance |

## Counters

A counter is a number that only goes up, such as the records an Indexer has taken in since it started.

| Signature | Returns | What it does |
| --- | --- | --- |
| `rate(field: number)` | number | How much the counter grows per second over the time of the group. A drop counts as a restart of the counter. Null with fewer than two values or no time between them. |
| `increase(field: number)` | number | How much the counter grew in total, with the same handling of restarts. Null with fewer than two values. |

Counter values must not be negative, and each row needs a valid time.

## Order and choice

| Signature | Returns | What it does |
| --- | --- | --- |
| `first(field)` | any | The first value that is not null, in row order |
| `last(field)` | any | The last value that is not null, in row order |
| `earliest(field)` | any | The value from the row with the earliest time, `@timestamp` on Atlas Indexes |
| `latest(field)` | any | The value from the row with the latest time |
| `mode(field)` | any | The most frequent value. A tie always gives the same value. |

## Lists of values

| Signature | Returns | What it does |
| --- | --- | --- |
| `values(field)` | `array<any>` | The different values that are not null, sorted, as a multivalue |
| `list(field)` | `array<any>` | Every value that is not null, in row order, repeats included |

## Examples

{% code title="Windows Data View | error events per program, with hosts and last time" %}
```strikeql
winlog.channel = "Application" AND winlog.level = 2
| stats count AS errors, dc(device.hostname) AS host_count, latest(@timestamp) AS last_error, values(winlog.event_id) AS event_ids by metadata.product.name
| sort -errors
| head 10
```
{% endcode %}

{% code title="Metrics Data View | CPU spread per Node" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| stats count, avg(host.cpu_percent) AS avg_cpu, median(host.cpu_percent) AS median_cpu, perc95(host.cpu_percent) AS p95_cpu, max(host.cpu_percent) AS max_cpu, stdev(host.cpu_percent) AS stdev_cpu by instance
```
{% endcode %}

{% code title="Metrics Data View | records each Indexer takes in per second" %}
```strikeql
data_stream = "polarstrike.indexer.metrics"
| stats rate(ingest.records_total) AS records_per_second, increase(ingest.records_total) AS records by instance
```
{% endcode %}

## Next steps

* [stats](../commands/stats.md)
* [defagg](../commands/defagg.md)
* [timechart](../commands/timechart.md)
