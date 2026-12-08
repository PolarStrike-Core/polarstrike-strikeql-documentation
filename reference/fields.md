---
description: "Tell record fields from document fields, write field paths correctly, and know which fields Atlas and the Windows pack produce."
tags: [StrikeQL, Fields, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Fields

Every field name in a query means one of two things. A **record field** is something the Indexer keeps for every record, such as its time or its Index. A **document field** is a value from the event itself, as the pack or source wrote it.

| Kind | How it is written | Where it comes from |
| --- | --- | --- |
| Record field | One name that starts with `_` or `@`: `_index`, `@timestamp` | The Indexer, for every record |
| Document field | A path such as `winlog.event_id` or `collector.inputs[0]`, or a name in single quotes such as `'event.original'` | The event, as the pack or source parsed it |

**Discover** lists the fields of the selected Data View under **Available fields**, and the editor suggests them as you type. See [Write queries in the editor](../guides/query-editor.md).

## Record fields of Atlas Indexes

Every Atlas Index (`main`, `internal`, `metrics`, `audit`, `alerts`, `security`, every pack Index such as `windows`, and the Forecast Indexes) has these record fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `@timestamp` | Time | When the event happened. The time picker, `timechart`, `earliest()` and `latest()` use it. |
| `_ingest_at` | Time | When the Indexer accepted the record |
| `_index` | Text | The Index that holds the record |
| `_message` | Text | The message of the record. Free text searches it. |
| `_severity` | Text | The severity of the record. Free text searches it. |
| `_source_type` | Text | What kind of sender wrote the record, such as `node`, `control_plane`, `indexer` or `collector` |
| `_source_id` | Text | Which sender wrote the record |
| `_node_id` | Text | The Node that sent the record, when a Node sent it |
| `_node_role` | Text | That Node's role, such as `collector` or `gateway` |
| `_realm_id` | Text | The realm that owns the record |
| `_record_id` | Text | The unique identity of the stored record |
| `_document_key`, `_document_revision`, `_document_operation_id`, `_document_created_at`, `_document_modified_at`, `_document_version_sha256` | Text, number and time | The key, revision and history of a record that is stored in versions |

An Index outside Atlas has the same record fields except `@timestamp`, and its time range uses `_ingest_at`. A record field that an Index does not have is refused.

{% code title="Everything Data View | records per Index and sender type" %}
```strikeql
*
| stats count by _index, _source_type
| sort -count
```
{% endcode %}

## Columns that commands create

Some commands create columns that are not stored in the record:

| Column | Created by |
| --- | --- |
| `_time` | `timechart` (start of each time bucket), `makeresults`, `transaction` and `sequence` (start time) |
| `count`, `percent` | `top`, `rare` |
| `duration`, `eventcount` | `transaction` |
| `duration`, `stages` | `sequence` |
| `score`, `vector_score`, `vector_rank`, `keyword_rank` | `retrieve` |
| `country_iso`, `country_a2`, `country_name` | `iplocation` |

`_time` is not a record field. Filter on `@timestamp` or `_ingest_at` instead.

## Document field paths

A document field without quotes follows these rules:

| Step | How it is written | Example |
| --- | --- | --- |
| First key | A letter or `_`, then letters, digits or `_` | `winlog` |
| Child key | `.` and a key | `winlog.event_data.param1` |
| List item | `[n]`, counted from 0 | `collector.inputs[0]` |
| Every list item | `[*]` or `.*` | `collector.inputs[*].kind` |
| Child key in quotes | `['key']` | `winlog.event_data['Product Name']` |

A name that breaks these rules, such as one with `-` or a space, needs single quotes. A name in single quotes on its own is one top-level key, never a path: `'a.b'` is the key `a.b`. See [Values and quoting](syntax/values-and-quoting.md#quoted-field-names).

{% code title="Windows Data View | a key with spaces, written as a quoted child key" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Defender/Operational"
| stats count by winlog.event_data['Product Name'], winlog.event_id
```
{% endcode %}

## Fields of the Windows pack

The Windows pack writes shared names that read the same across event types, and keeps the event's own data under `winlog`:

| Group | Fields |
| --- | --- |
| Event identity | `winlog.channel`, `winlog.event_id`, `winlog.level`, `winlog.record_id`, `winlog.time_created`, `metadata.product.name` (the event provider) |
| Event data | `winlog.event_data.*`, such as `winlog.event_data.ScriptBlockText`, `winlog.event_data.param1`, `winlog.event_data.url`; `winlog.user_data.*` |
| Host and account | `device.hostname`, `actor.user.name`, `winlog.security_user_id` |
| Programs and services | `application.name`, `application.version`, `application.faulting_module`, `application.exception_code`, `process.file.path`, `process.cmd_line`, `service.name`, `service.image_path`, `service.start_type` |
| Software and threats | `package.name`, `package.version`, `threat.name`, `threat.severity`, `threat.category` |
| Raw event | `event.original`, the event as Windows wrote it |

The Windows pack also adds lookup columns, such as `event_name`, to every pipeline on its Index. See [lookup](commands/lookup.md#automatic-lookups).

## Fields of the PolarStrike components

Atlas Essentials Data Views hold records that the PolarStrike components write about themselves. `data_stream` tells them apart:

| `data_stream` | Index | Useful fields |
| --- | --- | --- |
| `polarstrike.node.metrics` | `metrics` | `instance`, `host.cpu_percent`, `host.memory_percent`, `host.disk_bytes`, `host.disk_total_bytes`, `pipeline.telemetry_buffered`, `collector.inputs[*].kind` |
| `polarstrike.indexer.metrics` | `metrics` | `instance`, `host.disk_bytes`, `storage.index_count`, `ingest.records_total`, `query.duration_max_ms`, `query.slow_total` |
| `polarstrike.audit.events` | `audit` | `event.action`, `event.outcome`, `resource.id` |

{% code title="Metrics Data View | records per data_stream" %}
```strikeql
*
| stats count by data_stream
| sort -count
```
{% endcode %}

## Field aliases

An operator can give the Indexers field aliases: one name that also matches a list of other paths. When a record lacks the field, the Indexer tries the other paths in order. Aliases apply only to document fields without quotes. No aliases exist by default.

## Hidden fields

Your role can hide fields from you. A query that names a field your role cannot read is refused with a message that the field is restricted.

## Next steps

* [Values and quoting](syntax/values-and-quoting.md)
* [Data types](data-types.md)
* [Time ranges](syntax/time-ranges.md)
