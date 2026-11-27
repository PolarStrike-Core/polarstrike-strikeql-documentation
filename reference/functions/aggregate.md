---
description: "Look up every StrikeQL aggregate function: counts, sums, distinct counts, percentiles, variance, counters, ordering and multivalue collectors."
tags: [StrikeQL, Functions, Aggregation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Aggregate functions

Aggregate functions compute one value per group in `stats`, `eventstats`, `streamstats`, `timechart` and `chart`, and inside `defagg` definitions. The argument must be a plain field; compute expressions with `eval` first.

{% hint style="warning" %}
In version 2, numeric aggregates (`sum`, `avg`, `min`, `max`, `range`, percentiles, variance, `rate`, `increase`) use only numeric values. A field that holds numbers as text, such as `winlog.event_id` or `asa.message_id`, contributes nothing. Convert it first: `eval n = tonumber(asa.message_id)`.
{% endhint %}

## Counting and distinct values

| Signature | Returns | Description |
| --- | --- | --- |
| `count`, `count()` | int | Rows in the group. Alias `c`. |
| `count(field)` | int | Rows where the field is present and not null |
| `dc(field)` | int | Exact number of distinct non-null values, compared with their native types. Alias `distinct_count`. |
| `estdc(field)` | int | Approximate distinct count with a HyperLogLog sketch: bounded memory, about 0.8% error. Aliases `estcount`, `estdistinct_count`. |

## Sums and extremes

| Signature | Returns | Description |
| --- | --- | --- |
| `sum(field: number)` | number | Sum. Integer inputs give an exact integer; a sum outside the exact integer range is an error. |
| `avg(field: number)` | number | Mean. Alias `mean`. |
| `min(field: number)` | number | Smallest numeric value |
| `max(field: number)` | number | Largest numeric value |
| `range(field: number)` | number | `max - min` |

## Percentiles and dispersion

| Signature | Returns | Description |
| --- | --- | --- |
| `median(field: number)` | number | Exact 50th percentile |
| `perc<N>(field: number)` | number | Exact Nth percentile with linear interpolation, `N` from 0 to 100, for example `perc95`, `perc99.9`. Also spelled `p<N>` and `percentile<N>`. |
| `estperc<N>(field: number)` | number | Approximate Nth percentile with a t-digest sketch: bounded memory |
| `estmedian(field: number)` | number | Approximate median with a t-digest sketch |
| `stdev(field: number)` | number | Sample standard deviation (divides by n - 1; 0 for one value). Alias `stddev`. |
| `stdevp(field: number)` | number | Population standard deviation. Alias `stddevp`. |
| `var(field: number)` | number | Sample variance. Alias `variance`. |
| `varp(field: number)` | number | Population variance |

## Counters

| Signature | Returns | Description |
| --- | --- | --- |
| `rate(field: number)` | number | Per-second rate of a monotonic counter over the group's primary time span. A decrease counts as a counter reset. Null with fewer than two samples or a zero time span. |
| `increase(field: number)` | number | Total increase of a monotonic counter, with the same reset handling. Null with fewer than two samples. |

Counter values must be non-negative, and every contributing row needs a valid primary time.

## Order and selection

| Signature | Returns | Description |
| --- | --- | --- |
| `first(field)` | any | First non-null value in row order |
| `last(field)` | any | Last non-null value in row order |
| `earliest(field)` | any | Value from the row with the earliest primary time (`@timestamp` on Atlas Indexes) |
| `latest(field)` | any | Value from the row with the latest primary time |
| `mode(field)` | any | Most frequent value; ties resolve to the same value every time |

## Multivalue collectors

| Signature | Returns | Description |
| --- | --- | --- |
| `values(field)` | `array<any>` | Distinct non-null values, sorted, as a multivalue |
| `list(field)` | `array<any>` | Every non-null value in row order, with duplicates |

## Examples

{% code title="Windows Data View | latest failure time and distinct sources per account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| stats count AS failures, dc(src_endpoint.ip) AS sources, latest(@timestamp) AS last_failure, values(device.hostname) AS hosts by actor.user.name
| sort -failures
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | connection size distribution per port" %}
```strikeql
asa.message_id IN (302014, 302016)
| stats count, median(traffic.bytes) AS median_bytes, perc95(traffic.bytes) AS p95_bytes, estperc99(traffic.bytes) AS approx_p99_bytes, stdev(traffic.bytes) AS stdev_bytes by dst_endpoint.port
| where count >= 50
```
{% endcode %}

{% code title="Alerts Data View | alert volume per rule with average risk (from Atlas Essentials)" %}
```strikeql
data_stream = "polarstrike.detection.alerts"
| stats count AS alerts, avg(risk.score) AS avg_risk, values(_severity) AS severity, latest(_ingest_at) AS last_alert by rule.name
| sort -alerts
```
{% endcode %}

## Related

* [stats](../commands/stats.md)
* [defagg](../commands/defagg.md)
* [timechart](../commands/timechart.md)
