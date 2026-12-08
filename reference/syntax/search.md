---
description: "Write the filter of a StrikeQL query with free text, field:value matches, exact matches and the match-all wildcard."
tags: [StrikeQL, Syntax, Search]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Search

Every query starts with a filter: the part before the first `|`. It decides which records the Indexers read before any command runs. An empty filter, or a lone `*`, matches every record in the selected time range and Data View.

## Free text

A word, or a double-quoted phrase, with no operator after it is free text. It matches when the text appears anywhere in the record, ignoring letter case. On Atlas Indexes free text searches the message, the severity and every field value, including values inside lists and nested objects.

{% code title="Windows Data View | one word anywhere in the record" %}
```strikeql
SecurityCenter
```
{% endcode %}

{% code title="Windows Data View | a quoted phrase is one free-text term" %}
```strikeql
"Windows Error Reporting"
```
{% endcode %}

Words side by side must all match, so `powershell engine` finds records that contain both words.

## Field match with a colon

`field:value` is the most common clause. What it matches depends on the stored value.

| Stored value | Rule | Matches | Does not match |
| --- | --- | --- | --- |
| Text | The value appears in the text, ignoring case | `metadata.product.name:powershell` matches `PowerShell` and `Microsoft-Windows-PowerShell` | `winlog.channel:systems` does not match `System` |
| Number | Equal by value, when both sides are numbers | `winlog.event_id:4104` matches `4104` | `winlog.event_id:410` does not match `4104` |
| Any, value with `*` or `?` | A wildcard pattern over the whole value, ignoring case | `winlog.channel:*PowerShell*` | `winlog.channel:PowerShell*` does not match `Windows PowerShell` |
| Any, value `*` | The field is present | `winlog.event_data.ScriptBlockText:*` | |
| IP address, value is a CIDR block | The address is inside the block | `src_endpoint.ip:127.0.0.0/8` | |

{% code title="Windows Data View | PowerShell script blocks, written with colon matches" %}
```strikeql
winlog.channel:PowerShell winlog.event_id:4104
```
{% endcode %}

{% hint style="warning" %}
A colon match on text finds the value anywhere inside the text. `metadata.product.name:power` also matches `Microsoft-Windows-PowerShell`. Use `=` for the whole value, `STARTSWITH` for the start of it, or a regular expression with `\b` for a whole word.
{% endhint %}

## Exact match

`field = value` (also written `field == value`) matches the whole value, ignoring letter case. Numbers compare by value. A value that contains `*` or `?` is a wildcard pattern over the whole value.

{% code title="Windows Data View | an exact channel and event ID" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
```
{% endcode %}

`field != value` (also written `field <> value`) is the opposite. It also matches records that do not have the field. See [Boolean logic](boolean-logic.md#missing-fields).

## Match all records

`*` on its own matches every record. Use it in front of a pipeline that only counts or summarizes:

{% code title="Everything Data View | records per Index" %}
```strikeql
*
| stats count by _index
```
{% endcode %}

## Reserved words

`AND`, `OR`, `NOT`, `IN`, `TO`, `LIKE`, `STARTSWITH`, `ENDSWITH`, `CONTAINS` and `BETWEEN` cannot be field names in the filter. To search a field that has one of these names, put the name in single quotes: `'IN':value`.

At the very start of the filter, `earliest=` and `latest=` set the time window, and `from`, `search` and `retrieve` choose a source. See [Time ranges](time-ranges.md) and [Sources](sources.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| reserved word used as a field | A field is named like a keyword, such as `IN` | Put the field name in single quotes: `'IN':value` |
| A search returns far more records than expected | A colon match on text finds the value anywhere inside the text | Use `=` for the whole value |
| A negated clause returns records from other channels | `!=` and `NOT` also match records that lack the field | Add the channel, or `_exists_:field`, beside the negation |

## Next steps

* [Operators](operators.md)
* [Values and quoting](values-and-quoting.md)
* [Fields](../fields.md)
* [Filter records with search patterns](../../guides/search-patterns.md)
