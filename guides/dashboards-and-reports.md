---
description: "Write the StrikeQL behind Atlas dashboard panels and controls, choose between aggregation and pipeline panels, and know what a scheduled report runs."
tags: [StrikeQL, Dashboards, Reports]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Write queries for dashboards and reports

Every Atlas dashboard panel that shows data runs StrikeQL. A panel either aggregates the records a filter selects, or runs a full pipeline and draws its result. Dashboard controls and the dashboard query bar add clauses to those queries, and a scheduled report reruns them. This page shows which query each panel kind takes, with panels from the Windows pack dashboards.

## Before you begin

* Access to Atlas **Dashboards** and **Reports**. See the [Atlas documentation](/docs/atlas).
* Permissions, documented in the [Platform documentation](/docs/platform): `dashboards:read` to view dashboards, `dashboards:manage` to edit them, `reports:read` to view reports and `reports:manage` to schedule them.
* The Windows pack installed. It ships dashboards such as **Windows | Authentication** and **Windows | Microsoft Defender**. See the [Atlas documentation](/docs/atlas).
* Pipelines you can read. See [Build tables and charts with pipelines](pipelines-in-practice.md).

## Choose the panel kind

Open a dashboard, select **Edit**, then select **Add panel** to choose a panel kind. **Create visualization** opens the first kind directly.

| Panel kind | Query it takes | How it runs |
| --- | --- | --- |
| **Custom visualization** | A filter, plus buckets and metrics you pick in a form | The Indexers aggregate the matching records |
| **StrikeQL pipeline** | A full read-only pipeline | The pipeline runs and the panel draws its result |
| **From library** | The saved visualization's query | As the saved visualization |
| **Markdown text** | None | Never runs |

## Write a Custom visualization

The query is a filter only. When you type a pipeline, the editor says: "A dashboard visualization takes a filter. Build pipelines as a StrikeQL panel." The chart comes from the buckets and metrics:

* Chart types: **Bar**, **Line**, **Area**, **Metric**, **Table**, **Pie**, **Gauge**, **Heat map**, **Treemap**, **Scatter** and **Map**.
* Buckets: a date histogram, terms of a field, or none.
* Metrics: **Count of records**, **Unique count**, **Average**, **Sum**, **Minimum**, **Maximum**, **Median**, **Percentile**, **Standard deviation** and **Variance**.

The **Failed logons** metric of **Windows | Authentication** is this filter with the metric **Count of records**:

{% code title="Windows | Authentication | Failed logons (metric)" %}
```strikeql
(winlog.channel = "Security" AND winlog.event_id IN (4625, 4771))
```
{% endcode %}

The **Failed logons by hour and host** heat map uses the same filter with two buckets: a one-hour date histogram and the top 15 values of `device.hostname`.

## Write a StrikeQL pipeline panel

A pipeline panel runs any read-only pipeline and returns up to 1,000 rows. In **Result view**, choose **Line** for a time series or **Table**. A result that is not a time series is shown as its table.

{% code title="Windows | Authentication | Logon successes versus failures (Line)" %}
```strikeql
(winlog.channel = "Security" AND winlog.event_id IN (4624, 4625)) AND NOT actor.user.name = "*$" AND NOT logon_type_id IN (0, 5)
| eval outcome = if(winlog.event_id = "4624", "Success", "Failure")
| timechart span=1h count by outcome
```
{% endcode %}

{% code title="Windows | Microsoft Defender | Threats detected (Table)" %}
```strikeql
(winlog.channel = "Microsoft-Windows-Windows Defender/Operational" AND winlog.event_id IN (1006, 1015, 1116))
| stats count AS detections, dc(device.hostname) AS hosts, values(device.hostname) AS host_list, latest(winlog.time_created) AS last_seen by threat.name, threat.severity, threat.category
| sort -detections
| head 50
```
{% endcode %}

The editor checks the pipeline and previews it before you apply. It refuses a pipeline that writes data with "Dashboard panels cannot run pipelines that write data."

### Lookup columns need a pipeline panel

Lookups run only in pipelines. A **Custom visualization** panel never sees lookup columns, either from a `lookup` command or from the automatic lookups of the Index. To group by `logon_type`, `event_name` or `failure_reason`, write a **StrikeQL pipeline** panel:

{% code title="Windows | Authentication | Why logons fail (Table)" %}
```strikeql
(winlog.channel = "Security" AND winlog.event_id = 4625)
| eval reason_code = if(winlog.event_data.SubStatus = "0x0", winlog.event_data.Status, winlog.event_data.SubStatus)
| stats count AS failures, dc(actor.user.name) AS accounts by reason_code
| lookup windows_logon_failure_codes reason_code
| sort -failures
```
{% endcode %}

<figure><picture><source srcset="../.gitbook/assets/strikeql-dashboard-panels-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-dashboard-panels.png" alt="The Windows Authentication dashboard with metric panels, a logon trend line chart and pipeline table panels"></picture><figcaption><p>Windows | Authentication combines Custom visualization metrics with StrikeQL pipeline panels.</p></figcaption></figure>

## Add controls

A control filters every panel of the dashboard. In edit mode, add one of these kinds:

| Control | Clause it adds |
| --- | --- |
| **Options list** | `field = "value"` for the value you pick from the field's top 50 values |
| **Range slider** | `field >= low` and `field <= high` |
| **Values from a query** | `field = "value"`, with the choices taken from a query you write |

The Windows pack dashboards ship a **Host** options list on `device.hostname`. Picking a host adds `device.hostname = "<host>"`.

The dashboard query bar and the filter pills work the same way. All of them are combined with `AND`:

* A **Custom visualization** runs its own filter `AND` the dashboard clauses.
* A **StrikeQL pipeline** panel keeps its pipeline unchanged and receives the dashboard clauses as a scope filter that narrows its records before its first command. A pipeline that replaces or appends its input rows, such as one with an `append` stage, cannot be narrowed, and the editor says: "Dashboard filters cannot constrain a pipeline that replaces or appends its input rows."

Each panel can also override the dashboard time range with **Apply custom time range** in its settings.

## Schedule a report

A scheduled report reruns the panels of one dashboard and delivers the results.

1. In **Reports**, select **Schedule report**.
2. Choose **Dashboard**, **Frequency** (**Hourly**, **Daily** or **Weekly**), **Time range** and **Format** (**CSV** or **PDF**).
3. Optionally enter **Recipients**, separated by commas, and select **Run each missed window after an outage**.

What a run does:

* It runs every panel except **Markdown text** panels, over the report time range ending at the run time, with one evaluation clock for all panels.
* It applies the dashboard query and filters, but not control selections or per-panel time overrides.
* It refuses to run if the dashboard's queries changed since the report was saved.
* CSV output has one section per panel. PDF output also includes the **Markdown text** panels.

Pack reports, such as **Daily Windows Authentication Review** for the **Windows | Authentication** dashboard, arrive disabled and show **Not approved yet** until someone approves them.

## Next steps

* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Keep queries fast](performance.md)
* [timechart](../reference/commands/timechart.md)
* [lookup](../reference/commands/lookup.md)
