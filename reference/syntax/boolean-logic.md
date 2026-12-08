---
description: "Combine StrikeQL clauses with AND, OR and NOT, group them with parentheses, and handle records that lack a field."
tags: [StrikeQL, Syntax, Boolean]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Boolean logic

Filter clauses combine with three boolean operators. Keywords ignore letter case, so `and` works as well as `AND`.

| Operator | Symbol form | Meaning |
| --- | --- | --- |
| `AND` | `&&` | Both sides match |
| `OR` | `\|\|` | Either side matches |
| `NOT` | `!` | The clause does not match |
| Implicit AND | Two clauses side by side | The same as `AND` |

The symbol forms work only in the filter, before the first `|`. In `eval` and `where`, write `AND`, `OR` and `NOT`. A single `&` or `|` inside a filter is refused, because a `|` outside quotes and brackets starts the next pipeline stage.

## Precedence and grouping

`NOT` binds tightest, then `AND` (including implicit AND), then `OR`. Use parentheses to group clauses the way you mean them.

{% code title="Windows Data View | without parentheses, OR applies last" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040 OR winlog.event_id = 4104
| stats count by winlog.channel, winlog.event_id
```
{% endcode %}

This query means `(System AND 7040) OR 4104`, so it also returns event 4104 from the PowerShell channel. Group the alternatives:

{% code title="Windows Data View | grouped alternatives" %}
```strikeql
winlog.channel = "System" AND (winlog.event_id = 7036 OR winlog.event_id = 7040)
| stats count by winlog.event_id
```
{% endcode %}

{% code title="Windows Data View | application errors, without crash reports" %}
```strikeql
winlog.channel = "Application" AND winlog.level IN (1, 2) AND NOT metadata.product.name IN ("Application Error", "Windows Error Reporting")
| stats count by metadata.product.name
```
{% endcode %}

## Missing fields

A positive clause needs the field to exist. A negated clause also matches records that do not have the field. `application.name` exists only on application crash records, so on the **Windows** Data View:

| Clause | Crash of `notepad.exe` | Crash of `msedge.exe` | A record without `application.name` |
| --- | --- | --- | --- |
| `application.name = "msedge.exe"` | No | Yes | No |
| `application.name != "msedge.exe"` | Yes | No | Yes |
| `NOT application.name = "msedge.exe"` | Yes | No | Yes |
| `_exists_:application.name AND application.name != "msedge.exe"` | Yes | No | No |

{% hint style="warning" %}
`NOT field:value` and `field != value` return every record that lacks the field. On a Data View that mixes channels, add `_exists_:field` or a channel condition so that the negation applies only to the records you mean.
{% endhint %}

## Boolean logic in expressions

In `where` and `eval`, a comparison with a missing value is unknown, not false. `AND` and `OR` follow three-valued logic, and `where` keeps a row only when its condition is true. See [Expressions](expressions.md#missing-values-and-three-valued-logic).

## Limits

A filter can nest parentheses and `NOT` up to 64 levels deep. A deeper filter is refused.

## Next steps

* [Operators](operators.md)
* [Expressions](expressions.md)
* [Search](search.md)
