---
description: "See which PolarStrike products accept or generate StrikeQL, where you write it in each Console, and which Indexes and fields each product queries."
tags: [StrikeQL, Atlas, Forecast, Polaris, Frontier]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# StrikeQL across products

Every product that reads Indexer data uses the same StrikeQL compiler, so a query means the same thing everywhere. What differs is where you write it, whether the editor accepts a full pipeline or a filter only, and which Indexes and fields the product's data uses.

<figure><picture><source srcset=".gitbook/assets/strikeql-products-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/strikeql-products.svg" alt="Atlas, Forecast, Polaris, Frontier and the platform knowledge bases send StrikeQL through the Control Plane to the Indexers that hold their Indexes"></picture><figcaption><p>Products author or generate StrikeQL; the Control Plane validates it and the Indexers run it against each product's Indexes.</p></figcaption></figure>

## Summary

| Product | How it uses StrikeQL | Indexes it queries | Grammar |
| --- | --- | --- | --- |
| Atlas | You write queries in **Discover**, **Saved Searches**, **Dashboards**, **Detection Rules**, **Reports** and **Baselines**, and filters in Index and Indexer settings | `main`, `internal`, `metrics`, `audit`, `alerts`, `security` and every pack Index, such as `windows` and `auditd` | Full pipelines; filter-only in some settings |
| Forecast | You write collection and graph queries; Forecast generates StrikeQL for detections and its own reads | `forecast-activity`, `forecast-intelligence`, `forecast-observations`, `forecast-queue`, `forecast-source-records`; generated Detection Rules run on Atlas telemetry | Filter and pipeline |
| Polaris | Investigation steps run StrikeQL searches through the Atlas connection and record the executed query | Atlas Indexes | Pipelines |
| Frontier | Generates a fixed-scope filter to read AI indicator records | `audit` | Filter |
| Platform knowledge bases | Generate `retrieve` queries for knowledge base search | The knowledge base's own Index (`rag` model) | `retrieve` source head |

Products without a StrikeQL surface today: Keystone, Breaker, Avalanche, Hardcopy, Pitfall and Ranger.

## Atlas

Atlas is the main StrikeQL product. Its Indexes use the `telemetry` model, so `@timestamp` is the time field and the metadata fields in [Fields](reference/fields.md) are available.

| Where | What you write | Permission |
| --- | --- | --- |
| **Discover** | A full pipeline against the selected Data View | `discover:read` |
| **Saved Searches** | **StrikeQL query** and an optional **Scope filter** | `discover:read` |
| **Dashboards** | A pipeline per panel and an optional panel filter | `dashboards:read`, `dashboards:manage` to edit |
| **Detection Rules** | The rule query; the shipped packs' rules start with `_index = "<pack Index>"` | `detection_rules:read`, `detection_rules:manage` to edit |
| **Reports** | Pipelines in scheduled reports | `reports:read` |
| **Baselines** | **StrikeQL filter**, filter only | `alerts:read` |
| **Indexes**, record erasure | **Filter**, filter only; a match-all filter is refused | `indexes:redact` |
| Indexer Policy security editors and collector source **When** conditions | Filter only | See the [Atlas documentation](/docs/atlas) |

Fields depend on the pack that parsed the data: `winlog.*` from the Windows pack, `audit.*` from Linux auditd, `ssh.*` from Linux SSH authentication, `asa.*` from Cisco ASA firewall, plus the shared names such as `actor.user.name` and `src_endpoint.ip`. Pack macros and lookups, such as `windows_auth_failures` and `windows_logon_types`, are available in every Atlas query.

{% code title="Windows Data View | an Atlas Detection Rule query (win-bruteforce-account)" %}
```strikeql
_index = "windows" AND (winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)) | stats count AS failures, dc(src_endpoint.ip) AS sources, values(src_endpoint.ip) AS source_addresses, values(device.hostname) AS reporting_hosts by actor.user.name | where failures >= 10
```
{% endcode %}

## Forecast

Forecast stores intelligence in its own Indexes, which use the `telemetry` model. StrikeQL appears in three places:

* **Collection sources**: in a requirement's collection dialog, the **StrikeQL query** field defines what a collection source gathers.
* **Investigations**: the investigation canvas has a **Graph query** editor.
* **Indicators to detections**: from selected published indicators, Forecast generates a StrikeQL detection query and shows it in a StrikeQL editor before it creates the Detection Rule in Atlas. Atlas runs it as a Detection Rule over Atlas telemetry. Each indicator becomes `field: "value"` match clauses on the telemetry fields of its type, ORed together; a domain also matches its subdomains with `*.domain`.

Forecast also accepts `strikeql` as the language of hunt content in sharing packages.

{% hint style="warning" %}
`*` and `?` are wildcards in any quoted StrikeQL value, with no escape. Forecast relies on this for subdomain matching. An indicator value that itself contains `*` or `?` matches as a pattern.
{% endhint %}

## Polaris

A Polaris investigation can search Atlas telemetry. Each telemetry-search step stores the StrikeQL it executed and its result, so you can rerun the exact query in Atlas **Discover**. Fields and Indexes are those of the Atlas realm the connection reads.

## Frontier

Frontier lists AI indicator records from the `audit` Index. It builds the filter `resource.type = "ai_ioc"` and ANDs your search text as one quoted free-text term.

{% code title="Audit Data View | the Frontier AI indicator filter with search text" %}
```strikeql
resource.type = "ai_ioc" AND "prompt injection"
```
{% endcode %}

## Platform knowledge bases

Knowledge base search embeds the question and sends a `retrieve` query to the knowledge base's Index, restricted with `filter=` to that knowledge base and its embedding space. See [retrieve](reference/commands/retrieve.md).

## What stays the same

* One compiler and one version default (version 2) for every product.
* The same error codes, limits and diagnostics. See [Error codes](reference/error-codes.md).
* Your data access restrictions apply in every product, including inside subsearches.

## Related

* [Sources](reference/syntax/sources.md)
* [Fields](reference/fields.md)
* [Atlas documentation](/docs/atlas)
* [Forecast documentation](/docs/forecast)
* [Polaris documentation](/docs/polaris)
