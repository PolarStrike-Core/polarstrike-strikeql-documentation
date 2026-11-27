---
description: "Replace one exact value with another in a column with replace old WITH new IN field."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# replace

`replace` substitutes one exact value with another in one column. It compares whole values, not substrings. For pattern-based rewriting use the `replace()` function in `eval`.

## Syntax

{% code title="Syntax" %}
```strikeql
| replace <old> WITH <new> IN <field>
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<old>` | Yes | The value to find. A quoted value is a string; unquoted `true`, `false`, `null` and numbers keep their type. |
| `WITH <new>` | Yes | The replacement, typed the same way |
| `IN <field>` | Yes | The target column |

Quoted values may contain the words `WITH` and `IN`.

## Examples

{% code title="Linux SSH authentication Data View | display label for accepted logins" %}
```strikeql
ssh.event IN ("accepted", "failed")
| replace "accepted" WITH "success" IN ssh.event
| stats count by ssh.event
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | merge two dispositions into one label" %}
```strikeql
log_type = "traffic"
| replace "dropped" WITH "denied" IN disposition
| stats count by disposition
```
{% endcode %}

## Related

* [String functions](../functions/string.md)
* [eval](eval.md)
* [fillnull](fillnull.md)
