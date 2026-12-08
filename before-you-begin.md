---
description: "Check that you have an Index with data, a Data View and the permissions you need before you write StrikeQL."
tags: [StrikeQL, Prerequisites]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Before you begin

StrikeQL reads the records that Indexers keep. You write a query in a Console, the Control Plane checks it, and the Indexers that hold your Indexes run it. Check each item below before you start.

## What you need

| You need | Why | Read |
| --- | --- | --- |
| Access to Atlas | **Discover**, dashboards, saved searches and Detection Rules are where you write most StrikeQL | [Discover](/docs/atlas/analytics/discover.md) |
| A connected Indexer | Indexers keep the Indexes and run every query. Without one, a query has nothing to read. | [Indexers](/docs/atlas/data-management/indexers.md) |
| An Index that receives data | A query reads the records of Indexes. A pack creates its own Index: the Windows pack writes to `windows`. Atlas also has `main`, `internal`, `metrics`, `audit`, `alerts` and `security`. | [Indexes](/docs/atlas/data-management/indexes.md) |
| A Data View | A Data View names the Indexes a search reads. **Discover** searches the Data View you pick. The Windows pack brings the **Windows** Data View, and Atlas brings **Main**, **Internal Telemetry**, **Metrics**, **Audit**, **Alerts**, **Security** and **Everything**. | [Data Views](/docs/atlas/data-management/data-views.md) |
| The `discover:read` permission | It lets you search in **Discover**, export results and read **Query History** | [Permissions](/docs/atlas/reference/permissions.md) |

## Who can do what

| You want to | Permission |
| --- | --- |
| Search in **Discover**, explain a search, export results, read query history | `discover:read` |
| Run a query that ends in `collect` or `outputlookup` | `indexes:manage` |
| Read, and create or change, saved searches | `logs:read`, `logs:saved_searches:manage` |
| Read, and create or change, dashboards | `dashboards:read`, `dashboards:manage` |
| Read, and create or change, Detection Rules | `detection_rules:read`, `detection_rules:manage` |
| Try a Detection Rule query before you save it | `detection_rules:test` |

{% hint style="info" %}
Field names come from the pack that parsed the data. The examples in this space use the fields of the Windows pack, such as `winlog.channel` and `winlog.event_id`, and the fields of the PolarStrike components in the Atlas Data Views, such as `host.cpu_percent`. **Available fields** in **Discover** lists the fields your data has.
{% endhint %}

## Check your access

1. Open Atlas and go to **Discover**.
2. In **Data view**, pick a Data View with data, such as **Windows**.
3. Type the query below in the search bar and select **Search**.

{% code title="Windows Data View | check that you can search" %}
```strikeql
*
| stats count by winlog.channel
```
{% endcode %}

A table with one row for each channel means you can search the Index. If you see **No events match this search**, widen the time range or pick another Data View.

## Next steps

* [Quickstart](guides/getting-started.md)
* [Search](reference/syntax/search.md)
* [Fields](reference/fields.md)
* [StrikeQL across products](products.md)
