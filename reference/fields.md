---
description: "Tell metadata fields from document fields, write field paths correctly, and know which fields the shipped packs produce."
tags: [StrikeQL, Fields, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Fields

Every field reference in StrikeQL resolves to one of two namespaces:

| Namespace | Syntax | Source |
| --- | --- | --- |
| Metadata | One identifier that starts with `_` or `@`: `_index`, `@timestamp` | The record envelope, as the Index model binds it |
| Document | A path: `winlog.event_id`, `mitre.techniques[0]`, or a quoted identifier: `'kb_id'` | The JSON document the pack or source produced |

The Index model decides which metadata names exist and what they mean. A metadata name the model does not declare is error `SQL2013`.

## Metadata fields of Atlas Indexes

Atlas binds its Indexes (`main`, `internal`, `metrics`, `audit`, `alerts`, `security`, every pack Index such as `windows`, and the Forecast Indexes) to the `telemetry` model. That model declares these fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `@timestamp` | timestamp | Event time of the record; the primary time field for time ranges, `timechart`, `earliest()` and `latest()` |
| `_ingest_at` | timestamp | Time the Indexer accepted the record |
| `_index` | string | Index that holds the record |
| `_message` | string | Message text of the record; searched by free text |
| `_severity` | string | Severity of the record; searched by free text |
| `_source_type` | string | Kind of sender: `node`, `control_plane`, `indexer`, `gateway`, `engine`, `ingestor`, `collector` or `document` |
| `_source_id` | string | Identifier of the sender |
| `_node_id` | string | Node that sent the record, when a Node sent it |
| `_node_role` | string | Role of that Node, such as `collector` or `gateway` |
| `_realm_id` | string | Realm that owns the record |
| `_record_id` | string | Unique identifier of the stored record |
| `_document_key` | string | Key of a versioned document |
| `_document_revision` | int | Revision number of a versioned document |
| `_document_operation_id` | string | Operation that wrote the revision |
| `_document_created_at` | timestamp | Creation time of a versioned document |
| `_document_modified_at` | timestamp | Last modification time of a versioned document |
| `_document_version_sha256` | string | Digest of the stored revision |

Indexes without a model binding use the `document` model. It declares the same fields except `@timestamp`, and its primary time field is `_ingest_at`.

{% code title="Internal Telemetry Data View | error records by sender role" %}
```strikeql
_severity = "error" | stats count by _source_type, _node_role | sort -count
```
{% endcode %}

## Generated columns

Some commands create columns that are not stored fields:

| Column | Created by |
| --- | --- |
| `_time` | `timechart` (bucket start), `makeresults`, `transaction` and `sequence` (start time) |
| `count`, `percent` | `top`, `rare` |
| `duration`, `eventcount` | `transaction` |
| `duration`, `stages` | `sequence` |
| `score`, `vector_score`, `vector_rank`, `keyword_rank` | `retrieve` |
| `country_iso`, `country_a2`, `country_name` | `iplocation` |

`_time` is not a metadata field of any Index. Filter on `@timestamp` or `_ingest_at` instead.

## Document field paths

In StrikeQL version 2 an unquoted document reference follows a strict path grammar:

| Step | Syntax | Example |
| --- | --- | --- |
| First key | A letter or `_`, then letters, digits or `_` | `winlog` |
| Child key | `.` and a key | `winlog.event_data.SubStatus` |
| Array element | `[n]`, zero-based | `mitre.techniques[0]` |
| Every array element | `[*]` or `.*` | `mitre.techniques[*]` |
| Quoted child key | `['key']` | `winlog.user_data['Param1']` |

A name outside this grammar, such as one containing `-` or a space, is error `SQL1019` unless you write it as a quoted identifier. A quoted identifier on its own names one top-level key exactly, so `'a.b'` is the key `a.b` and never a path. See [Values and quoting](syntax/values-and-quoting.md#quoted-identifiers).

## Fields the shipped packs produce

Packs normalize events onto shared names and keep source-specific detail under a source namespace. These are real fields from the pack field contracts:

| Pack and Index | Shared fields | Source namespace |
| --- | --- | --- |
| Windows, `windows` | `device.hostname`, `actor.user.name`, `actor.user.domain`, `src_endpoint.ip`, `dst_endpoint.port`, `process.file.path`, `process.cmd_line`, `process.parent_process.file.path`, `logon_type_id`, `service.name`, `registry.path`, `file.hashes`, `threat.name` | `winlog.*`: `winlog.channel`, `winlog.event_id`, `winlog.event_data.SubStatus`, `winlog.event_data.TargetSid`, `winlog.event_data.ScriptBlockText` |
| Linux auditd, `auditd` | `device.hostname`, `actor.user.name`, `process.file.path`, `process.cmd_line`, `process.pid`, `src_endpoint.ip`, `disposition` | `audit.*`: `audit.type`, `audit.key`, `audit.syscall_name`, `audit.exe`, `audit.auid` |
| Linux SSH authentication, `linux_auth` | `device.hostname`, `actor.user.name`, `src_endpoint.ip`, `src_endpoint.port`, `auth_method`, `disposition` | `ssh.*`: `ssh.event`, `ssh.invalid_user`, `ssh.key_fingerprint`, `ssh.disconnect_reason` |
| Linux sudo, `linux_sudo` | `device.hostname`, `actor.user.name`, `process.cmd_line`, `disposition` | `sudo.*`: `sudo.event`, `sudo.target_user`, `sudo.tty`, `sudo.incorrect_attempts` |
| Cisco ASA firewall, `cisco_asa` | `device.hostname`, `src_endpoint.ip`, `dst_endpoint.ip`, `dst_endpoint.port`, `network.protocol`, `traffic.bytes`, `disposition`, `rule.name` | `asa.*`: `asa.message_id`, `asa.acl`, `asa.teardown_reason`, `asa.vpn_group` |

Every pack also writes `ingested_via` (the pack identifier, for example `windows-security-ingest`), `input`, `source` and `event.original` (the raw event).

{% code title="Everything Data View | records per pack" %}
```strikeql
_exists_:ingested_via | stats count by ingested_via | sort -count
```
{% endcode %}

## Field aliases

An operator can configure field aliases for the Indexers: a canonical name that also matches a list of variant paths. When a document field is missing from a record, the Indexer tries its variants in order. Aliases apply to unquoted document fields only, never to metadata fields or quoted identifiers. No aliases are configured by default.

## Field-level security

Field-level security can hide fields from a role. A query that references a field your role cannot read is error `SQL4007`.

## Related

* [Values and quoting](syntax/values-and-quoting.md)
* [Data types](data-types.md)
* [Time ranges](syntax/time-ranges.md)
* [Language versions](versions.md)
