---
description: "Add a per-row total of every numeric column with addtotals."
tags: [StrikeQL, Commands, Analytics]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# addtotals

`addtotals` sums the numeric values of each row and writes the total to a new column.

## Syntax

{% code title="Syntax" %}
```strikeql
| addtotals [<output>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `<output>` | No | `Total` | At most one output column name |

## Behavior

* Every visible column except the output column is summed when its value is a number. Text is skipped, including text that looks numeric (version 2).
* When every summed value is an integer, the total is an exact integer.
* A row with no numeric value gets a null total.
* Execution profile: distributed per row.

## Examples

{% code title="Windows Data View | total failed logons per hour across hosts" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| timechart span=1h count by device.hostname
| fillnull value=0
| addtotals all_hosts
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | bytes in plus bytes out per connection" %}
```strikeql
_exists_:traffic.bytes_in
| fields src_endpoint.ip, dst_endpoint.ip, traffic.bytes_in, traffic.bytes_out
| addtotals total_bytes
```
{% endcode %}

## Related

* [foreach](foreach.md)
* [timechart](timechart.md)
* [chart](chart.md)
