---
description: "Replace one exact value with another in a column with the StrikeQL replace command."
tags: [StrikeQL, Commands, replace]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# replace

`replace` puts one value in place of another in one column. It compares whole values, not parts of text. To rewrite parts of text with a pattern, use the `replace()` function in `eval`.

## Syntax

{% code title="Syntax | the replace command" %}
```strikeql
| replace <old> WITH <new> IN <field>
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<old>` | Yes | The value to find. A value in quotes is text. `true`, `false`, `null` and numbers without quotes keep their type. |
| `WITH <new>` | Yes | The value to put in, written the same way |
| `IN <field>` | Yes | The column to change |

Values in quotes can contain the words `WITH` and `IN`.

## Examples

{% code title="Windows Data View | names for the event levels" %}
```strikeql
winlog.channel = "Application"
| replace "2" WITH "Error" IN winlog.level
| replace "3" WITH "Warning" IN winlog.level
| replace "4" WITH "Information" IN winlog.level
| stats count by winlog.level
```
{% endcode %}

{% code title="Windows Data View | one label for two PowerShell channels" %}
```strikeql
winlog.channel IN ("Windows PowerShell", "Microsoft-Windows-PowerShell/Operational")
| replace "Microsoft-Windows-PowerShell/Operational" WITH "Windows PowerShell" IN winlog.channel
| stats count by winlog.channel
```
{% endcode %}

## Next steps

* [String functions](../functions/string.md)
* [eval](eval.md)
* [fillnull](fillnull.md)
