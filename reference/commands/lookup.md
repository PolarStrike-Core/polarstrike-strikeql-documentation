---
description: "Add columns from a lookup table to each row with the StrikeQL lookup command, and know the lookups the Windows pack adds on its own."
tags: [StrikeQL, Commands, lookup]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# lookup

`lookup` compares a field of each row with the key column of a lookup table, and adds the table's other columns to the rows that match. Rows without a match stay as they are. Packs bring lookup tables for their own codes, such as the Windows event names.

## Syntax

{% code title="Syntax | the lookup command" %}
```strikeql
| lookup <table> <match field> [OUTPUT <column> [, <column> ...]]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `<table>` | Yes | The name of the lookup table. An unknown table is refused. |
| `<match field>` | Yes | The field of the row to compare with the table's key column |
| `OUTPUT <columns>` | No | The columns to add. Without `OUTPUT`, every column of the table is added. A column the table does not have is refused. |

## How it works

* The match compares the text of the value and ignores letter case.
* On a row that matches, an added column replaces a column with the same name.
* The query reads the table as it is when the query starts.

## Automatic lookups

A pack can tell the Indexer to run a lookup on every search of its Index, so that its columns are there without a `lookup` stage. The Windows pack adds these columns to every search of its Index:

| Columns | From the table | Matched on |
| --- | --- | --- |
| `event_name`, `event_category`, `event_log`, `event_outcome` | `windows_event_codes` | `winlog.event_key` |
| `logon_type` | `windows_logon_types` | `logon_type_id` |
| `kerberos_encryption`, `kerberos_encryption_strength` | `windows_kerberos_encryption_types` | `winlog.event_data.TicketEncryptionType` |

You can filter, group and sort on these columns in any stage after the first. A row whose event the table does not list gets no values.

## Lookup tables of the Windows pack

| Table | Key column | Other columns |
| --- | --- | --- |
| `windows_event_codes` | `winlog.event_key` | `event_provider`, `event_id`, `event_log`, `event_name`, `event_category`, `event_outcome` |
| `windows_logon_types` | `logon_type_id` | `logon_type`, `logon_type_description` |
| `windows_logon_failure_codes` | `code` | `failure_reason` |
| `windows_kerberos_encryption_types` | `encryption_type` | `kerberos_encryption`, `kerberos_encryption_strength` |
| `windows_laps_password_properties` | `property_key` | `laps_password_attribute` |
| `windows_security_ingest_rule_exceptions` | `tuning_key` | Empty until an operator adds rule exceptions |

## Examples

{% code title="Windows Data View | System events by name and category, from the automatic lookup" %}
```strikeql
winlog.channel = "System"
| stats count by event_name, event_category
| sort -count
```
{% endcode %}

{% code title="Windows Data View | failed events by outcome, from the automatic lookup" %}
```strikeql
*
| where event_outcome = "failure"
| stats count by event_log, event_name
| sort -count
```
{% endcode %}

{% code title="Any Data View | name a logon failure code with lookup" %}
```strikeql
*
| makeresults
| eval code = mvappend("0xc000006a", "0xc0000234", "0xc0000072")
| mvexpand code
| lookup windows_logon_failure_codes code OUTPUT failure_reason
| fields code, failure_reason
```
{% endcode %}

## Next steps

* [inputlookup](inputlookup.md)
* [outputlookup](outputlookup.md)
* [Operators](../syntax/operators.md#membership-from-a-lookup)
