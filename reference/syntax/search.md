---
description: "Write stage 0 searches with free text, field:value matches, exact matches and the match-all wildcard."
tags: [StrikeQL, Syntax, Search]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Search

Stage 0 of every query is a filter. It decides which records the Indexers read before any pipeline command runs. An empty filter or a lone `*` matches every record in the selected time range and Data View.

## Free text

A bare word or a double-quoted string with no operator after it is a free-text term. It matches when the text appears, case-insensitively, as a substring of a text field. For Atlas Indexes the model searches `_message`, `_severity` and every other field value, including values inside arrays and nested objects.

{% code title="Windows Data View | free text across every field" %}
```strikeql
mimikatz
```
{% endcode %}

{% code title="Linux SSH authentication Data View | quoted phrase as one free-text term" %}
```strikeql
"Invalid user"
```
{% endcode %}

Adjacent terms are combined with AND, so `powershell bypass` matches records that contain both words.

## Field match with a colon

`field:value` is the most common clause.

| Stored value | Rule | Example that matches | Example that does not match |
| --- | --- | --- | --- |
| Text | Case-insensitive substring | `process.cmd_line:encodedcommand` matches `powershell.exe -EncodedCommand JAB...` | `actor.user.name:admins` does not match `admin` |
| Number | Compared by value when both sides are numbers | `winlog.event_id:4625` matches `4625` and `4625.0` | `winlog.event_id:462` does not match `4625` |
| Any, with `*` or `?` in the value | Anchored, case-insensitive wildcard pattern | `process.file.path:*\powershell.exe` | `process.file.path:powershell*` does not match `C:\Windows\System32\...\powershell.exe` |
| Any, value `*` | The field is present | `src_endpoint.ip:*` | |
| IP address, value is a CIDR block | Address is inside the block | `src_endpoint.ip:10.0.0.0/8` | |

{% code title="Windows Data View | failed logons for one account" %}
```strikeql
winlog.channel:Security winlog.event_id:4625 actor.user.name:Administrator
```
{% endcode %}

{% hint style="warning" %}
A colon match on text is a substring match. `actor.user.name:adm` also matches `badmin` and `administrator`. Use `=` for the whole value, `STARTSWITH` for a prefix, or a regular expression with `\b` word boundaries for a whole word.
{% endhint %}

## Exact match

`field = value` (also written `field == value`) matches the whole value, case-insensitively. Numbers compare by value. A value that contains `*` or `?` is an anchored wildcard pattern.

{% code title="Windows Data View | exact channel and event ID" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4720
```
{% endcode %}

`field != value` (also `field <> value`) is the negation. It also matches records that do not have the field. See [Boolean logic](boolean-logic.md#missing-fields).

## Match-all

`*` on its own matches every record. It is the stage 0 of queries that only aggregate:

{% code title="Main Data View | count every record by Index" %}
```strikeql
* | stats count by _index
```
{% endcode %}

## Reserved words

`AND`, `OR`, `NOT`, `IN`, `TO`, `LIKE`, `STARTSWITH`, `ENDSWITH`, `CONTAINS` and `BETWEEN` cannot be field names in the filter grammar. Using one returns error `SQL1003`. Quote the name as an identifier to search a field that has that name: `'IN':value`.

At the start of stage 0, `earliest=` and `latest=` set the time window, and `from`, `search` and `retrieve` select a source. See [Time ranges](time-ranges.md) and [Sources](sources.md).

## Related

* [Operators](operators.md)
* [Values and quoting](values-and-quoting.md)
* [Fields](../fields.md)
* [Search patterns](../../guides/search-patterns.md)
