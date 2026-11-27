---
description: "Check that you have the product access, Index, Data View and permissions you need before you write StrikeQL."
tags: [StrikeQL, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Before you begin

StrikeQL runs on Indexers. You write it in a product Console, the Control Plane validates it, and the Indexers that hold your Indexes execute it. Confirm each item below before you start.

## What you need

| Requirement | Why | Where it is documented |
| --- | --- | --- |
| Access to Atlas | Atlas **Discover**, dashboards, saved searches and Detection Rules are the main places you write StrikeQL. | [Atlas documentation](/docs/atlas) |
| An Indexer | Indexers store Indexes and execute every query. Without a connected Indexer, a query has nothing to read. | [Platform documentation](/docs/platform) |
| An Index that receives data | A query reads records from Indexes. Installing a pack creates its Index; for example the Windows pack writes to the `windows` Index and the Linux auditd pack writes to the `auditd` Index. Atlas also ships the `main`, `internal`, `metrics`, `audit` and `alerts` Indexes. | [Atlas documentation](/docs/atlas) |
| A Data View | A Data View names one or more Index patterns and the time field. **Discover** scopes a query to the selected Data View. The Windows pack ships the **Windows** Data View; Atlas ships **Main**, **Internal Telemetry**, **Metrics**, **Audit**, **Alerts** and **Everything**. | [Sources](reference/syntax/sources.md), [Atlas documentation](/docs/atlas) |
| The `discover:read` permission | Required to run searches in **Discover** and to export search results. | [Platform documentation](/docs/platform) |
| Product permissions for stored queries | `discover:read` also opens **Saved Searches** and **Query History**. `dashboards:read` and `dashboards:manage` cover **Dashboards** panels, `reports:read` covers **Reports**, `detection_rules:read`, `detection_rules:manage` and `detection_rules:test` cover **Detection Rules**, and `data_views:read` and `data_views:manage` cover **Data Views**. | [Platform documentation](/docs/platform) |

{% hint style="info" %}
Field names depend on the pack that parsed the data. The examples in this space use the fields the shipped packs produce, such as `winlog.event_id` and `actor.user.name` from the Windows pack and `audit.type` from the Linux auditd pack. Open the Index in **Discover** to see the fields your data contains.
{% endhint %}

## Check your access

1. Open Atlas and select **Discover**.
2. Select a Data View that contains data, for example **Windows**.
3. Run the query below. A result table with a `count` column confirms that you can search the Index.

{% code title="Windows Data View | confirm search access" %}
```strikeql
winlog.channel = "Security" | stats count
```
{% endcode %}

{% hint style="success" %}
A non-zero `count` means the Indexer holds Security events for the time range you selected. A zero `count` means the time range or the Data View contains no Security events.
{% endhint %}

## Related

* [Run your first query](guides/getting-started.md)
* [Search syntax](reference/syntax/search.md)
* [Fields](reference/fields.md)
* [StrikeQL across products](products.md)
