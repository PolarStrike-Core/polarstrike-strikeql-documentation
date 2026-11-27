---
description: "Enrich rows from a lookup table on a match field with lookup, choosing which columns to add."
tags: [StrikeQL, Commands, Enrichment]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# lookup

`lookup` matches a field of each row against the key column of a lookup table and adds the table's columns to matching rows. Rows without a match are unchanged. Packs ship lookups for their own codes, such as the Windows logon types.

## Syntax

{% code title="Syntax" %}
```strikeql
| lookup <table> <match field> [OUTPUT <column> [, <column> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<table>` | Yes | Lookup table name. An unknown table is error `SQL2007`. |
| `<match field>` | Yes | The row field compared with the table's key column |
| `OUTPUT <columns>` | No | Columns to add. Without `OUTPUT`, every column of the table is added. A column the table does not have is error `SQL2015`. |

## Behavior

* The match is case-insensitive on the text of the value.
* Added columns overwrite existing columns with the same name on matched rows.
* The lookup content comes from the execution context of the query (determinism: contextual). Execution profile: distributed per row.

## Lookups the packs ship

| Pack | Table | Key column | Other columns |
| --- | --- | --- | --- |
| Windows | `windows_logon_types` | `logon_type_id` | `logon_type`, `logon_type_description` |
| Windows | `windows_logon_failure_codes` | `code` | `failure_reason` |
| Windows | `windows_kerberos_encryption_types` | `encryption_type` | `kerberos_encryption`, `kerberos_encryption_strength` |
| Windows | `windows_event_codes` | `winlog.event_key` | `event_provider`, `event_id`, `event_log`, `event_name`, `event_category` |

## Examples

{% code title="Windows Data View | name every logon type" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624
| stats count AS logons by logon_type_id
| lookup windows_logon_types logon_type_id OUTPUT logon_type, logon_type_description
| sort -logons
```
{% endcode %}

{% code title="Windows Data View | Kerberos ticket encryption strength (weak RC4 and DES)" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4769
| lookup windows_kerberos_encryption_types winlog.event_data.TicketEncryptionType OUTPUT kerberos_encryption, kerberos_encryption_strength
| where kerberos_encryption_strength = "weak"
| stats count by kerberos_encryption, actor.user.name
```
{% endcode %}

## Related

* [inputlookup](inputlookup.md)
* [outputlookup](outputlookup.md)
* [Operators](../syntax/operators.md#membership-from-a-lookup)
