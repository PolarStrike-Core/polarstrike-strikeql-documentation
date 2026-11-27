---
description: "Load the rows of a lookup table as the result with inputlookup."
tags: [StrikeQL, Commands, Enrichment]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# inputlookup

`inputlookup` replaces the current rows with the rows of a lookup table. Use it to read or check a lookup's content, or to start a pipeline from reference data.

## Syntax

{% code title="Syntax" %}
```strikeql
| inputlookup <table>
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<table>` | Yes | Exactly one lookup table name |

## Behavior

* The output columns are the table's key column and its other columns, with their original types.
* Rows are sorted by the key.
* `inputlookup` is an ordinary stage, so it follows a stage 0 filter; write `*`. It discards the rows of earlier stages.
* Determinism: contextual. Execution profile: single execution owner.

## Examples

{% code title="Any Data View | read the Windows logon type table" %}
```strikeql
* | inputlookup windows_logon_types
```
{% endcode %}

{% code title="Any Data View | weak Kerberos encryption types" %}
```strikeql
* | inputlookup windows_kerberos_encryption_types
| where kerberos_encryption_strength = "weak"
| fields encryption_type, kerberos_encryption
```
{% endcode %}

## Related

* [lookup](lookup.md)
* [outputlookup](outputlookup.md)
