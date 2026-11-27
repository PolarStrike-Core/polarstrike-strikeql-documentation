---
description: "Define a reusable scalar function inside a query with let, and call it in later eval, where and sort stages."
tags: [StrikeQL, Commands, Definitions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# let

`let` defines a scalar function for the rest of the query. A later call such as `is_remote(logon_type_id)` is replaced by the function body with the arguments substituted, before the query runs. `let` itself changes no rows.

## Syntax

{% code title="Syntax" %}
```strikeql
| let <name>(<parameter>[, <parameter> ...]) = <expression>
```
{% endcode %}

## Rules

| Rule | Error |
| --- | --- |
| The name and parameters start with a letter or `_` and contain letters, digits and `_`. Names are case-insensitive. | `SQL1012` |
| The name cannot be a built-in scalar or aggregate function. | `SQL2101` |
| Parameter names are unique. | `SQL2102` |
| The body uses only its parameters, literals and functions. Any other field name is an error. | `SQL2105` |
| A name is defined once per scope. | `SQL2109` |
| Calls pass exactly as many arguments as the definition declares. | `SQL3001`, `SQL3002` |
| The definition comes before the stages that call it. | `SQL1002` |

Execution profile: compile time.

## Examples

{% code title="Windows Data View | name a condition once and reuse it" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| let is_remote(t) = t = "10" OR t = "3"
| eval remote = is_remote(logon_type_id)
| stats count by remote, device.hostname
```
{% endcode %}

{% code title="Linux SSH authentication Data View | a percentage helper" %}
```strikeql
ssh.event IN ("accepted", "failed")
| eval failed = if(ssh.event = "failed", 1, 0)
| stats sum(failed) AS failures, count AS attempts by src_endpoint.ip
| let pct(part, whole) = round(100 * part / whole, 1)
| eval failure_pct = pct(failures, attempts)
| where failure_pct >= 90
```
{% endcode %}

## Related

* [defagg](defagg.md)
* [defpipe](defpipe.md)
* [Expressions](../syntax/expressions.md)
