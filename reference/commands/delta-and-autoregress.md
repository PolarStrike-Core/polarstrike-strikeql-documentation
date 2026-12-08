---
description: "Compare each row with a row before it using the StrikeQL delta and autoregress commands."
tags: [StrikeQL, Commands, delta, autoregress]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# delta and autoregress

`delta` writes the difference between a field's value and its value some rows earlier. `autoregress` copies the value from some rows earlier into a new column. Both work in the current row order.

## Syntax

{% code title="Syntax | the delta and autoregress commands" %}
```strikeql
| delta <field> [AS <output>] [p=<n>]
| autoregress <field> [AS <output>] [p=<n>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `<field>` | Yes | | One field |
| `AS <output>` | No | `delta_<field>` for `delta`, `<field>_p<n>` for `autoregress` | The column to write. Can appear once. |
| `p=` | No | `1` | How many rows back, at least 1. Can appear once. |

## How it works

The first `p` rows get an empty value, because there is no row that far back. Sort the rows first.

## Examples

{% code title="Windows Data View | the change in System events from hour to hour" %}
```strikeql
winlog.channel = "System"
| timechart span=1h count AS events
| delta events AS change
```
{% endcode %}

{% code title="Metrics Data View | each Indexer's records next to the hour before" %}
```strikeql
data_stream = "polarstrike.indexer.metrics"
| timechart span=1h increase(ingest.records_total) AS records
| autoregress records p=1
| eval growth = records - records_p1
```
{% endcode %}

## Next steps

* [streamstats](streamstats.md)
* [trendline](trendline.md)
* [timechart](timechart.md)
