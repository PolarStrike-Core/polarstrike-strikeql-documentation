---
description: "Define a reusable pipeline fragment with defpipe and expand it later with a single call stage."
tags: [StrikeQL, Commands, Definitions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# defpipe

`defpipe` defines a named pipeline fragment. A later stage `| name(arguments)` expands to the fragment's stages, with each parameter replaced by the argument text.

## Syntax

{% code title="Syntax" %}
```strikeql
| defpipe <name>(<parameter>[, <parameter> ...]) = [ <stage> | <stage> ... ]
| <name>(<argument>[, <argument> ...])
```
{% endcode %}

## Rules

| Rule | Error |
| --- | --- |
| The body is a non-empty pipeline in brackets, without an empty stage | `SQL1015` |
| The name cannot shadow a built-in command | `SQL2101` |
| Parameters are unique | `SQL2102` |
| A definition cannot call itself, directly or through another definition | `SQL2103` |
| An argument cannot contain a top-level `\|`; wrap a subsearch argument in `[ ]` | `SQL2110` |
| A call passes exactly as many arguments as the definition declares | compile error |
| Expansion nests at most 8 levels | `SQL2106` |

Parameters are replaced only where they appear as identifiers, never inside strings or regular expressions. Expanded stages count toward the 256-command limit. Execution profile: compile time.

## Examples

{% code title="Windows Data View | a reusable top-N failure report" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| defpipe top_failures(f) = [ stats count AS failures by f | sort -failures | head 10 ]
| top_failures(actor.user.name)
```
{% endcode %}

{% code title="Linux SSH authentication Data View | the same fragment on another field" %}
```strikeql
ssh.event = "failed"
| defpipe top_failures(f) = [ stats count AS failures by f | sort -failures | head 10 ]
| top_failures(src_endpoint.ip)
```
{% endcode %}

## Related

* [let](let.md)
* [Macros](../syntax/macros.md)
* [Pipelines](../syntax/pipelines.md)
