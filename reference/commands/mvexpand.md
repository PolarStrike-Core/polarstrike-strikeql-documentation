---
description: "Make one row for each item of a list with the StrikeQL mvexpand command."
tags: [StrikeQL, Commands, mvexpand, Multivalue]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# mvexpand

`mvexpand` replaces each row with one row for each item of a list field. The other columns are copied onto every new row.

## Syntax

{% code title="Syntax | the mvexpand command" %}
```strikeql
| mvexpand <field>
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<field>` | Yes | One list field |

## How it works

* A list, or a list stored as JSON text, gives one row for each item.
* A single value passes through as one row.
* A row whose list is empty is removed.

## Examples

{% code title="Metrics Data View | the Nodes that run each kind of input" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| eval input_kind = collector.inputs[*].kind
| mvexpand input_kind
| stats dc(instance) AS nodes by input_kind
| sort -nodes
```
{% endcode %}

{% code title="Any Data View | one row for each port in a list" %}
```strikeql
*
| makeresults
| eval port = split("443,80,3389", ",")
| mvexpand port
| eval port_number = tonumber(port)
| fields port, port_number
```
{% endcode %}

## Next steps

* [makemv and nomv](makemv-and-nomv.md)
* [Multivalue functions](../functions/multivalue.md)
* [stats](stats.md)
