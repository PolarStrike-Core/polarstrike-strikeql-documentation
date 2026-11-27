---
description: "Select the StrikeQL language version of a query with the set version pragma."
tags: [StrikeQL, Commands, Versions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# set

`set version=N` selects the language version for the whole query, including its subsearches. It is a pragma: the compiler reads it before parsing any other stage, and it produces no rows.

## Syntax

{% code title="Syntax" %}
```strikeql
| set version=<1|2>
```
{% endcode %}

## Rules

| Rule | Error |
| --- | --- |
| Only `version` can be set | `SQL2004` |
| The value is `1` or `2` | `SQL2012` |
| The form is exactly `set version=<n>` | `SQL1012` |
| At most one pragma per query | `SQL2003` |
| The pragma agrees with the version the request sends | `SQL2012` |
| It is a stage after stage 0; it can be anywhere in the pipeline | |

A pragma inside a comment or a string is ignored. Execution profile: compile time.

## Examples

{% code title="Windows Data View | pin a query to version 2" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 | stats count by _severity | set version=2
```
{% endcode %}

{% code title="Windows Data View | keep a version 1 query running while you migrate it" %}
```strikeql
winlog.channel = "Security" | stats count by severity, index | set version=1
```
{% endcode %}

## Related

* [Language versions](../versions.md)
* [Pipelines](../syntax/pipelines.md)
