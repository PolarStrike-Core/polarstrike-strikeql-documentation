---
description: "Smooth a series with simple, exponential or weighted moving averages using trendline."
tags: [StrikeQL, Commands, Analytics]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# trendline

`trendline` computes a moving average of a numeric field over the current row order and writes it to a new column.

## Syntax

{% code title="Syntax" %}
```strikeql
| trendline <sma|ema|wma><window>(<field>) [AS <output>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `sma`, `ema`, `wma` | Yes | | Simple, exponential or weighted moving average |
| `<window>` | Yes | | Window size in rows, at least 1, written directly after the type: `sma5` |
| `<field>` | Yes | | Exactly one numeric field |
| `AS <output>` | No | `<type><window>_<field>`, for example `sma5_failures` | Output column |

## Behavior

| Type | Calculation |
| --- | --- |
| `sma` | Mean of the last `window` values; null until the window is full |
| `wma` | Weighted mean with weights 1 to `window`, newest heaviest; null until the window is full |
| `ema` | Exponential average with smoothing factor 2 / (`window` + 1), seeded on the first numeric value |

Order requirement: input order. Execution profile: global coordinator stage.

## Examples

{% code title="Windows Data View | six-hour moving average of failed logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| timechart span=1h count AS failures
| trendline sma6(failures) AS failures_trend
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | smoothed outbound bytes" %}
```strikeql
asa.message_id IN (302014, 302016)
| timechart span=15m sum(traffic.bytes) AS bytes
| trendline ema4(bytes)
```
{% endcode %}

## Related

* [delta and autoregress](delta-and-autoregress.md)
* [streamstats](streamstats.md)
* [timechart](timechart.md)
