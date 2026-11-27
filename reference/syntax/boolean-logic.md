---
description: "Combine StrikeQL clauses with AND, OR and NOT, control grouping with parentheses, and handle missing fields correctly."
tags: [StrikeQL, Syntax, Boolean]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Boolean logic

Filter clauses combine with three boolean operators. Keywords are case-insensitive.

| Operator | Symbol form | Meaning |
| --- | --- | --- |
| `AND` | `&&` | Both sides match |
| `OR` | `\|\|` | Either side matches |
| `NOT` | `!` | The operand does not match |
| implicit AND | two clauses side by side | Same as `AND` |

The symbol forms exist only in the filter grammar. In `eval` and `where` expressions, write `AND`, `OR` and `NOT`. A single `&` or `|` inside a filter is error `SQL1012`, because a top-level `|` starts the next pipeline stage.

## Precedence and grouping

`NOT` binds tightest, then `AND` (including implicit AND), then `OR`. Use parentheses to group.

{% code title="Windows Data View | precedence without parentheses" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625 OR winlog.event_id = 4771
```
{% endcode %}

This query means `(channel AND 4625) OR 4771`, so it also returns event 4771 from any channel. Group the alternatives:

{% code title="Windows Data View | grouped alternatives" %}
```strikeql
winlog.channel = "Security" AND (winlog.event_id = 4625 OR winlog.event_id = 4771)
```
{% endcode %}

{% code title="Windows Data View | exclude machine accounts and service logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625) AND NOT actor.user.name = "*$" AND NOT logon_type_id IN (0, 5)
```
{% endcode %}

## Missing fields

A positive clause requires the field to exist. A negated clause also matches records that do not have the field.

| Clause | Record with `logon_type_id = 3` | Record with `logon_type_id = 10` | Record without `logon_type_id` |
| --- | --- | --- | --- |
| `logon_type_id = 10` | no | yes | no |
| `logon_type_id != 10` | yes | no | yes |
| `NOT logon_type_id = 10` | yes | no | yes |
| `_exists_:logon_type_id AND logon_type_id != 10` | yes | no | no |

{% hint style="warning" %}
`NOT field:value` and `field != value` return every record that lacks the field. On a Data View that mixes channels or packs, add `_exists_:field` or a channel condition so the negation applies only to the records you mean.
{% endhint %}

## Boolean logic in expressions

In `where` and `eval`, StrikeQL version 2 uses three-valued logic. A comparison with a null operand is null (unknown), `AND` and `OR` follow Kleene rules, and `where` keeps a row only when its predicate is true. See [Expressions](expressions.md#null-and-three-valued-logic).

## Limits

A filter can nest parentheses and `NOT` up to 64 levels deep. Deeper nesting is error `SQL5008`.

## Related

* [Operators](operators.md)
* [Expressions](expressions.md)
* [Search](search.md)
