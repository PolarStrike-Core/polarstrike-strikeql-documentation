---
description: "Apply one eval template to every column that matches a wildcard pattern with foreach."
tags: [StrikeQL, Commands, Analytics]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# foreach

`foreach` runs an `eval` template once for each column whose name matches a pattern. In the template, `<<FIELD>>` stands for the matched column name. Use it on pivoted results, where column names come from data.

## Syntax

{% code title="Syntax" %}
```strikeql
| foreach <pattern> [, <pattern> ...] [ eval <assignments using <<FIELD>>> ]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<pattern>` | Yes, at least one | A column name with `*` wildcards, separated by commas or spaces. A single-quoted pattern is a literal column name. |
| `[ eval ... ]` | Yes | The template in brackets. It must be an `eval` stage; nothing may follow the closing bracket. |

## Behavior

* `<<FIELD>>` is replaced by the matched column name written as a quoted identifier, so names with spaces, dots or punctuation work.
* The template is checked when the query is compiled, against a probe column. A template that is not `eval` is an error, so a command with side effects can never run once per column.
* Execution profile: distributed when reducible.

## Examples

{% code title="Windows Data View | logon outcomes per host as percentages" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625)
| eval outcome = if(winlog.event_id = "4624", "success", "failure")
| chart count over device.hostname by outcome
| fillnull value=0
| addtotals total
| foreach success, failure [ eval <<FIELD>> = round(100 * <<FIELD>> / total, 1) ]
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | round every byte statistic" %}
```strikeql
asa.message_id IN (302014, 302016)
| stats avg(traffic.bytes) AS avg_bytes, stdev(traffic.bytes) AS stdev_bytes by dst_endpoint.port
| foreach *_bytes [ eval <<FIELD>> = round(<<FIELD>>, 0) ]
```
{% endcode %}

## Related

* [eval](eval.md)
* [timechart](timechart.md)
* [addtotals](addtotals.md)
