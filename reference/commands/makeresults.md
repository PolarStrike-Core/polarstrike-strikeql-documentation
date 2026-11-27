---
description: "Generate synthetic rows with makeresults to test eval expressions and functions without reading an Index."
tags: [StrikeQL, Commands, Sources]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# makeresults

`makeresults` replaces the current rows with `count` synthetic rows. Each row has one column, `_time`, set to the query's captured evaluation time. Use it to try expressions and functions on known values.

## Syntax

{% code title="Syntax" %}
```strikeql
| makeresults [count=<n>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `count=` | No | `1` | Number of rows, 1 to 10,000. Any other option or value is error `SQL1012`. |

## Behavior

* `makeresults` is an ordinary pipeline stage, so it follows a stage 0 filter. Write `*` as stage 0.
* It discards the rows of earlier stages.
* Its output depends on the evaluation time (determinism: contextual). Execution profile: single execution owner.

## Examples

{% code title="Any Data View | test a regular expression on a real Sysmon command line" %}
```strikeql
* | makeresults
| eval cmd = "powershell.exe -nop -w hidden -enc SQBFAFgA"
| eval encoded = match(cmd, "(?i)\\s-enc(odedcommand)?\\s")
```
{% endcode %}

{% code title="Any Data View | try relative_time snapping" %}
```strikeql
* | makeresults count=3
| eval start_of_day = relative_time(_time, "@d"), week_ago = relative_time(_time, "-7d@d")
```
{% endcode %}

## Related

* [eval](eval.md)
* [Functions](../functions/README.md)
* [Time functions](../functions/time.md)
