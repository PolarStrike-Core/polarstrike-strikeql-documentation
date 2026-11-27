---
description: "Swap rows and columns of a small result with transpose."
tags: [StrikeQL, Commands, Reshaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# transpose

`transpose` turns the first N rows into columns. Each original column becomes a row.

## Syntax

{% code title="Syntax" %}
```strikeql
| transpose [<limit>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `<limit>` | No | `5` | How many input rows become columns |

## Output

A `column` column that holds the original column names, then one column per transposed row, named `row 1`, `row 2` and so on. Execution profile: global coordinator stage.

## Examples

{% code title="Windows Data View | one-row summary shown vertically" %}
```strikeql
winlog.channel = "Security"
| stats count AS events, dc(actor.user.name) AS accounts, dc(device.hostname) AS hosts
| transpose
```
{% endcode %}

{% code title="Linux auditd Data View | compare the three busiest hosts side by side" %}
```strikeql
audit.type = "SYSCALL"
| stats count AS syscalls, dc(actor.user.name) AS users, dc(process.file.path) AS binaries by device.hostname
| sort -syscalls
| transpose 3
```
{% endcode %}

## Related

* [untable and xyseries](untable-and-xyseries.md)
* [fields and table](fields.md)
