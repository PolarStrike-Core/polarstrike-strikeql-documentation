---
description: "Count, index, join, sort, filter and map multivalue fields in StrikeQL expressions."
tags: [StrikeQL, Functions, Multivalue]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Multivalue functions

A multivalue is an ordered list of values: a JSON array field, or the result of `values()`, `list()`, `split()` and the functions on this page. A scalar acts as a one-element multivalue, and a JSON array stored as text is read as a multivalue. A result with more than 100,000 elements is null.

## Reference

In the examples, `answers` is the Windows DNS client answer list split into a multivalue: `eval answers = split(dns.answers, ";")`.

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `mvcount(value: any)` | int | Number of elements | `mvcount(answers)` |
| `mvindex(value: any, index: int)` | any | Element at a zero-based index; a negative index counts from the end (`-1` is the last) | `mvindex(answers, 0)` |
| `mvjoin(value: any, delimiter: string)` | string | Join the elements' text with the delimiter | `mvjoin(hosts, ", ")` |
| `mvdedup(value: any)` | `array<any>` | Remove duplicate elements, keeping the first of each | `mvdedup(sources)` |
| `mvsort(value: any)` | `array<any>` | Sort elements by their text | `mvsort(hosts)` |
| `mvappend(value: any, ...)` | `array<any>` | Concatenate values and multivalues | `mvappend(src_endpoint.ip, dst_endpoint.ip)` |
| `mvrange(start: number, end: number, step: number = 1)` | `array<number>` | Numbers from `start` up to but not including `end`; `step` must be positive | `mvrange(0, 24, 6)` |
| `mvzip(left: any, right: any, delimiter: string = ",")` | `array<string>` | Pair elements by position as `left<delimiter>right`; stops at the shorter list | `mvzip(users, hosts, "@")` |
| `mvfind(value: any, pattern: string)` | int | Zero-based index of the first element that matches the regular expression; no match gives null | `mvfind(answers, "^::ffff:10\\.")` |
| `mvfilter(predicate: any)` | `array<any>` | Keep the elements for which the predicate is true. The predicate must reference exactly one multivalue field, which stands for each element in turn. | `mvfilter(is_internal_ip(answers))` |
| `mvmap(value: any, expression: any)` | `array<any>` | Evaluate the expression for each element; the field named in `value` stands for the element | `mvmap(answers, replace(answers, "^::ffff:", ""))` |
| `any(field: any, condition: bool)` | bool | True when the condition holds for at least one element | `any(answers, is_internal_ip(answers))` |
| `all(field: any, condition: bool)` | bool | True when the condition holds for every element; an empty multivalue gives true | `all(answers, is_internal_ip(answers))` |

{% hint style="info" %}
In version 2, a plain comparison on a multivalue is already existential: `where answers = "198.51.100.7"` is true when any answer matches. `any()` states that intent explicitly; `all()` is the universal form.
{% endhint %}

## Examples

{% code title="Windows Data View | DNS lookups that resolved to an internal address" %}
```strikeql
winlog.channel = "Microsoft-Windows-DNS-Client/Operational" AND _exists_:dns.answers
| eval answers = split(dns.answers, ";")
| eval answers = mvmap(answers, replace(answers, "^::ffff:", ""))
| where any(answers, is_internal_ip(answers))
| eval internal_answers = mvfilter(is_internal_ip(answers)), answer_count = mvcount(answers)
| fields @timestamp, device.hostname, dns.question.name, internal_answers, answer_count
```
{% endcode %}

The DNS client writes IPv4 answers as IPv4-mapped IPv6 text (`::ffff:10.1.2.3`), so the second stage removes that prefix before the address tests.

{% code title="Linux SSH authentication Data View | accounts tried from many sources" %}
```strikeql
ssh.event = "failed"
| stats values(src_endpoint.ip) AS sources by actor.user.name
| eval source_count = mvcount(sources), first_source = mvindex(sources, 0), all_sources = mvjoin(sources, ", ")
| where source_count >= 5
| sort -source_count
```
{% endcode %}

## Related

* [mvexpand](../commands/mvexpand.md)
* [makemv and nomv](../commands/makemv-and-nomv.md)
* [Expressions](../syntax/expressions.md#multivalue-comparison)
