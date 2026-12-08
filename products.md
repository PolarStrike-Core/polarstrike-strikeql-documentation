---
description: "See where each PolarStrike product uses StrikeQL, which Indexes it reads, and what stays the same everywhere."
tags: [StrikeQL, Products, Atlas, Forecast, Polaris]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# StrikeQL across products

Every product that reads Indexer data uses the same StrikeQL rules, so a query means the same thing everywhere. What differs is where you write it, whether the editor takes a whole pipeline or a filter only, and which Indexes and fields the product reads.

Whichever product sends a query, the Control Plane checks it with the same rules, the Indexers run it on the Indexes that product reads, and the product shows the result as records, a table, a chart, an alert or evidence.

## Summary

| Product | How it uses StrikeQL | Indexes it reads | What you can write |
| --- | --- | --- | --- |
| Atlas | You write queries in **Discover**, saved searches, dashboards, Detection Rules, reports and baselines, and filters in some settings | `main`, `internal`, `metrics`, `audit`, `alerts`, `security` and every pack Index, such as `windows` | Whole pipelines, or a filter only in some settings |
| Forecast | You write collection and graph queries, and Forecast writes Detection Rule queries from indicators | Its own Indexes. Its Detection Rules run on Atlas Indexes. | Filters and pipelines |
| Polaris | Investigation steps search Atlas data and keep the query they ran | Atlas Indexes | Pipelines |
| Platform knowledge bases | Knowledge base search runs `retrieve` queries | The knowledge base's own Index | `retrieve` |

## Atlas

Atlas is where you write most StrikeQL. Its Indexes have `@timestamp` as the time field, and the record fields in [Fields](reference/fields.md).

| Where | What you write | Permission |
| --- | --- | --- |
| **Discover** | A whole pipeline on the Data View you pick | `discover:read` |
| Saved searches | **StrikeQL query**, and an optional **Scope filter** | `logs:read`, `logs:saved_searches:manage` to edit |
| Dashboards | A pipeline for each panel | `dashboards:read`, `dashboards:manage` to edit |
| Detection Rules | The rule query. The rules of the packs start with `_index = "<pack Index>"`. | `detection_rules:read`, `detection_rules:manage` to edit |
| Reports | Pipelines in scheduled reports | `reports:read` |
| Baselines | **StrikeQL filter**, a filter only | `baselines:read` |

Fields come from the pack that parsed the data, such as `winlog.*` from the Windows pack, and shared names such as `device.hostname`. The macros and lookup tables of the packs, such as `windows_sysmon` and `windows_event_codes`, work in every Atlas query.

{% code title="Windows Data View | the query of the Windows pack rule for a stopped or disabled security service" %}
```strikeql
_index = "windows" AND winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND ((winlog.event_id = 7036 AND winlog.event_data.param2 = "stopped") OR (winlog.event_id = 7040 AND winlog.event_data.param3 = "disabled")) AND winlog.event_data.param1 IN ("*Defender*", "Windows Event Log", "*Firewall*", "Security Center")
```
{% endcode %}

## Forecast

Forecast keeps intelligence in its own Indexes. StrikeQL appears in three places:

* **Collection sources**: the **StrikeQL query** field of a collection source sets what it gathers.
* **Investigations**: the investigation canvas has a **Graph query** editor.
* **Indicators to Detection Rules**: from the published indicators you pick, Forecast writes a StrikeQL query and shows it in a StrikeQL editor before it creates the Detection Rule in Atlas. Each indicator becomes `field: "value"` terms on the fields of its type, joined with `OR`. A domain also matches its subdomains with `*.domain`.

{% hint style="warning" %}
In any quoted StrikeQL value, `*` and `?` are always wildcards, and they cannot be escaped. Forecast relies on this to match subdomains. An indicator value that itself contains `*` or `?` matches as a pattern.
{% endhint %}

See [Hunt for Forecast indicators in Atlas](guides/hunt-forecast-indicators.md).

## Polaris

A Polaris investigation can search Atlas data. Each search step keeps the StrikeQL it ran and its result, so you can run the same query again in Atlas **Discover**. The fields and Indexes are those of the Atlas realm the investigation reads.

## Platform knowledge bases

Knowledge base search turns the question into a vector and sends a `retrieve` query to the knowledge base's Index, narrowed with `filter=` to that knowledge base. See [retrieve](reference/commands/retrieve.md).

## What stays the same

* The same language rules and the same language version in every product.
* The same checks, limits and messages. See [Limits](reference/limits.md).
* Your role's limits on Indexes, records and fields apply in every product, inside subsearches too.

## Next steps

* [Sources](reference/syntax/sources.md)
* [Fields](reference/fields.md)
* [Discover](/docs/atlas/analytics/discover.md)
* [Detection Rules](/docs/atlas/security/detection-rules.md)
