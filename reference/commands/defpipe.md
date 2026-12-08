---
description: "Define a pipeline piece you can reuse in the same query with the StrikeQL defpipe command."
tags: [StrikeQL, Commands, defpipe]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# defpipe

`defpipe` defines a named piece of pipeline. A later stage `| name(arguments)` is replaced by the stages of the piece, with each parameter replaced by the text of its argument.

## Syntax

{% code title="Syntax | the defpipe command" %}
```strikeql
| defpipe <name>(<parameter>[, <parameter> ...]) = [ <stage> | <stage> ... ]
| <name>(<argument>[, <argument> ...])
```
{% endcode %}

## Rules

* The body is a pipeline in square brackets, with no empty stage.
* The name cannot be the name of a built-in command.
* Each parameter name is used once.
* A piece cannot call itself, either directly or through another piece.
* An argument cannot contain a `|` of its own. Put a subsearch argument in `[ ]`.
* A call passes exactly as many arguments as the definition has parameters.
* Pieces can call other pieces at most 8 levels deep.

A parameter is replaced only where it stands as a name, never inside text in quotes or inside a regular expression. The stages of a piece count toward the limit of 256 commands. See [Limits](../limits.md).

## Examples

{% code title="Windows Data View | a reusable top 10 report" %}
```strikeql
winlog.channel = "System"
| defpipe top_ten(f) = [
    stats count AS events by f
    | sort -events
    | head 10
  ]
| top_ten(metadata.product.name)
```
{% endcode %}

{% code title="Windows Data View | the same piece on another field" %}
```strikeql
winlog.channel = "Application"
| defpipe top_ten(f) = [
    stats count AS events by f
    | sort -events
    | head 10
  ]
| top_ten(application.name)
```
{% endcode %}

## Next steps

* [let](let.md)
* [Macros](../syntax/macros.md)
* [Pipelines](../syntax/pipelines.md)
