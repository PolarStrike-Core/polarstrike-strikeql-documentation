---
description: "Make test rows to try expressions and functions on known values with the StrikeQL makeresults command."
tags: [StrikeQL, Commands, makeresults]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# makeresults

`makeresults` replaces the current rows with `count` made-up rows. Each row has one column, `_time`, set to the moment the query started. Use it to try expressions and functions on values you choose.

## Syntax

{% code title="Syntax | the makeresults command" %}
```strikeql
| makeresults [count=<n>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `count=` | No | `1` | How many rows, from 1 to 10,000. Any other option or value is refused. |

## How it works

* `makeresults` is a normal stage, so it comes after the first stage. Write `*` there.
* It drops the rows of the stages before it.
* `_time` is the same in every row: the moment the query started.

## Examples

{% code title="Any Data View | test a regular expression on a sample command line" %}
```strikeql
*
| makeresults
| eval cmd = "powershell.exe -NoProfile -EncodedCommand SQBFAFgA"
| eval encoded = match(cmd, "(?i)\\s-enc(odedcommand)?\\s")
| fields cmd, encoded
```
{% endcode %}

{% code title="Any Data View | try relative_time rounding" %}
```strikeql
*
| makeresults count=3
| eval start_of_day = relative_time(_time, "@d"), week_ago = relative_time(_time, "-7d@d")
```
{% endcode %}

## Next steps

* [eval](eval.md)
* [Functions](../functions/README.md)
* [Time functions](../functions/time.md)
