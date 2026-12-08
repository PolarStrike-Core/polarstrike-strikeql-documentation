---
description: "Keep the rows where a field matches, or does not match, a regular expression with the StrikeQL regex command."
tags: [StrikeQL, Commands, regex]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# regex

`regex` keeps the rows where a field matches a regular expression. With `!=`, it keeps the rows that do not match. Use it on columns that earlier stages made. In the first stage, `field =~ /pattern/` does the same job faster.

## Syntax

{% code title="Syntax | the regex command" %}
```strikeql
| regex <field>=/<pattern>/[flags]
| regex <field>!=/<pattern>/[flags]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<field>` | Yes | The field to test |
| `/<pattern>/` | Yes | The regular expression. Write `\/` for a slash. You can also leave out the slashes. |
| flags | No | `i` ignores letter case, `m` makes `^` and `$` match at each line, `s` lets `.` match a line break. Each can appear once. Any other flag is refused. |

An invalid pattern is refused. Letter case matters unless you add `i`. Between the slashes, the pattern goes to the regular expression as written, so `\\` matches one backslash.

## Examples

{% code title="Windows Data View | program names from firewall events, for programs under Program Files" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
| eval program = lower(replace(winlog.event_data.ApplicationPath, "^.*\\\\", ""))
| regex winlog.event_data.ApplicationPath=/^C:\\Program Files/i
| stats count by program
```
{% endcode %}

{% code title="Windows Data View | System providers other than the kernel ones" %}
```strikeql
winlog.channel = "System"
| stats count by metadata.product.name
| regex metadata.product.name!=/^Microsoft-Windows-Kernel-/
| sort -count
```
{% endcode %}

## Next steps

* [rex](rex.md)
* [Operators](../syntax/operators.md#regular-expressions)
* [where](where.md)
