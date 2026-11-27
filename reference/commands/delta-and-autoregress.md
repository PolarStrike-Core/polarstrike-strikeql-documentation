---
description: "Compare each row with a row N positions earlier: the difference with delta, or a copy of the earlier value with autoregress."
tags: [StrikeQL, Commands, Analytics]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# delta and autoregress

`delta` writes the difference between a field's value and its value `p` rows earlier. `autoregress` copies the value from `p` rows earlier into a lag column. Both work in the current row order.

## Syntax

{% code title="Syntax" %}
```strikeql
| delta <field> [AS <output>] [p=<n>]
| autoregress <field> [AS <output>] [p=<n>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `<field>` | Yes | | Exactly one field |
| `AS <output>` | No | `delta_<field>` for `delta`, `<field>_p<n>` for `autoregress` | Output column. May appear once. |
| `p=` | No | `1` | How many rows back, at least 1. May appear once. |

## Behavior

* The first `p` rows have a null output, because there is no earlier row.
* Order requirement: input order. Sort first. Execution profile: global coordinator stage.

## Examples

{% code title="Windows Data View | hour-over-hour change in failed logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| timechart span=1h count AS failures
| delta failures AS change
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | previous hour's denials beside the current hour" %}
```strikeql
log_type = "traffic" AND disposition IN ("denied", "dropped")
| timechart span=1h count AS denials
| autoregress denials p=1
| eval growth = denials - denials_p1
```
{% endcode %}

## Related

* [streamstats](streamstats.md)
* [trendline](trendline.md)
* [timechart](timechart.md)
