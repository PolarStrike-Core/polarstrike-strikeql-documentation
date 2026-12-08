---
description: "Add simple, weighted or exponential moving averages to a result with the StrikeQL trendline command."
tags: [StrikeQL, Commands, trendline]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# trendline

`trendline` computes a moving average of a number field in the current row order, and writes it to a new column.

## Syntax

{% code title="Syntax | the trendline command" %}
```strikeql
| trendline <sma|ema|wma><window>(<field>) [AS <output>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `sma`, `ema`, `wma` | Yes | | Simple, exponential or weighted moving average |
| `<window>` | Yes | | How many rows to average, at least 1, written right after the type: `sma5` |
| `<field>` | Yes | | One number field |
| `AS <output>` | No | `<type><window>_<field>`, such as `sma5_events` | The column to write |

## How it works

| Type | Calculation |
| --- | --- |
| `sma` | The average of the last `window` values. Empty until there are `window` values. |
| `wma` | An average where the newest value counts most, with weights from 1 to `window`. Empty until there are `window` values. |
| `ema` | An average where older values count less and less, by a factor of 2 / (`window` + 1). It starts from the first number. |

Sort the rows first.

## Examples

{% code title="Windows Data View | a six-hour moving average of System events" %}
```strikeql
winlog.channel = "System"
| timechart span=1h count AS events
| trendline sma6(events) AS events_trend
```
{% endcode %}

{% code title="Metrics Data View | smoothed CPU use of the Nodes" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| timechart span=15m avg(host.cpu_percent) AS cpu
| trendline ema4(cpu)
```
{% endcode %}

## Next steps

* [delta and autoregress](delta-and-autoregress.md)
* [streamstats](streamstats.md)
* [timechart](timechart.md)
