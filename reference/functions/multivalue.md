---
description: "Work with lists of values in StrikeQL with mvcount, mvindex, mvjoin, mvfilter, mvmap, any, all and the other multivalue functions."
tags: [StrikeQL, Functions, Multivalue]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Multivalue functions

A multivalue is an ordered list of values: a field that holds a list, or the result of `values()`, `list()`, `split()` and the functions on this page. A single value acts as a list of one, and a list stored as JSON text is read as a list. A result with more than 100,000 items is null.

## Reference

In the examples, `ports` is a list of port numbers as text, such as the result of `split(winlog.event_data.LocalPorts, ",")`.

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `mvcount(value: any)` | int | The number of items | `mvcount(ports)` |
| `mvindex(value: any, index: int)` | any | The item at a position counted from 0. A negative position counts from the end, so `-1` is the last item. | `mvindex(ports, 0)` |
| `mvjoin(value: any, delimiter: string)` | string | Joins the text of the items with the delimiter | `mvjoin(hosts, ", ")` |
| `mvdedup(value: any)` | `array<any>` | Removes repeated items and keeps the first of each | `mvdedup(ports)` |
| `mvsort(value: any)` | `array<any>` | Sorts the items by their text | `mvsort(hosts)` |
| `mvappend(value: any, ...)` | `array<any>` | Joins values and lists into one list | `mvappend(ports, "3389")` |
| `mvrange(start: number, end: number, step: number = 1)` | `array<number>` | Numbers from `start` up to, but not including, `end`. `step` must be above 0. | `mvrange(0, 24, 6)` |
| `mvzip(left: any, right: any, delimiter: string = ",")` | `array<string>` | Pairs items by position as `left<delimiter>right`, and stops at the end of the shorter list | `mvzip(names, ports, ":")` |
| `mvfind(value: any, pattern: string)` | int | The position, counted from 0, of the first item that matches the regular expression. No match gives null. | `mvfind(ports, "^44")` |
| `mvfilter(condition: any)` | `array<any>` | Keeps the items for which the condition is true. The condition must name exactly one multivalue field, which stands for each item in turn. | `mvfilter(tonumber(ports) < 1024)` |
| `mvmap(value: any, expression: any)` | `array<any>` | Works out the expression for each item. The field named in `value` stands for the item. | `mvmap(ports, tonumber(ports))` |
| `any(field: any, condition: bool)` | bool | True when the condition is true for at least one item | `any(ports, ports = "443")` |
| `all(field: any, condition: bool)` | bool | True when the condition is true for every item. An empty list gives true. | `all(ports, tonumber(ports) < 1024)` |

{% hint style="info" %}
A comparison on a multivalue is already true when any item matches: `where ports = "443"` keeps a row when one of its ports is 443. `any()` says the same thing in so many words, and `all()` asks for every item.
{% endhint %}

## Examples

{% code title="Any Data View | try the functions on a known list" %}
```strikeql
*
| makeresults
| eval ports = split("443,80,3389,80", ",")
| eval port_count = mvcount(ports), first_port = mvindex(ports, 0), unique_ports = mvjoin(mvdedup(ports), ", "), low_ports = mvfilter(tonumber(ports) < 1024), has_rdp = any(ports, ports = "3389")
| fields port_count, first_port, unique_ports, low_ports, has_rdp
```
{% endcode %}

{% code title="Windows Data View | the event IDs and hosts of each Application provider" %}
```strikeql
winlog.channel = "Application"
| stats values(winlog.event_id) AS event_ids, values(device.hostname) AS hosts by metadata.product.name
| eval id_count = mvcount(event_ids), id_list = mvjoin(event_ids, ", ")
| sort -id_count
| fields metadata.product.name, id_count, id_list, hosts
| head 10
```
{% endcode %}

## Next steps

* [mvexpand](../commands/mvexpand.md)
* [makemv and nomv](../commands/makemv-and-nomv.md)
* [Expressions](../syntax/expressions.md#comparisons-with-several-values)
