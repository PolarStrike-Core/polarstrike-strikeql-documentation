---
description: "Write the StrikeQL of dashboard visualizations and controls: a filter for the builder, a full pipeline for a StrikeQL panel, and the query that fills a control."
tags: [StrikeQL, Dashboards, Reports]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Write queries for dashboards and reports

Every dashboard visualization runs StrikeQL. The builder takes a filter and counts the records it picks. A StrikeQL panel takes a whole pipeline and draws its result. Controls add terms to every panel, and a scheduled report runs the panels again. This page shows what each place takes, with panels from the Windows pack dashboards.

| You want to | Read |
| --- | --- |
| Count records with the builder | [Write a builder filter](#write-a-builder-filter) |
| Draw the result of a pipeline | [Write a panel pipeline](#write-a-panel-pipeline) |
| Offer readers the values a query returns | [Write a control query](#write-a-control-query) |
| Know how dashboard filters change each query | [How dashboard filters reach each panel](#how-dashboard-filters-reach-each-panel) |

To open the visualization editor, edit a dashboard you own and select **Create visualization**. A pack dashboard cannot be changed: duplicate it first. See [Build a dashboard](/docs/atlas/analytics/build-a-dashboard.md).

## Write a builder filter

<figure><picture><source srcset="../.gitbook/assets/strikeql-dashboard-filter-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-dashboard-filter.webp" alt="The visualization editor in Builder mode with the Windows source, a StrikeQL filter for Application errors, the Builder and StrikeQL switch, and the live preview"></picture><figcaption><p>The builder counts the records a filter picks.</p></figcaption></figure>

1. **Source**: the Data View or Indexes the visualization reads.
2. **Builder** and **StrikeQL** switch between the two ways to define the data.
3. **Filter**: a StrikeQL filter, with no `|` stages. `*` counts every record. The editor suggests fields and values as in **Discover**.
4. The preview follows your changes, over the time range of the dashboard.

{% code title="Windows Data View | the Application crashes panel of the Applications dashboard" %}
```strikeql
winlog.channel = "Application" AND metadata.product.name = "Application Error" AND winlog.event_id = 1000
```
{% endcode %}

The builder groups and measures the records itself, from the choices under the filter, such as **Group by** and the metrics. A pipeline in the filter is refused with **The builder takes a filter. Switch to StrikeQL to write a pipeline.**

## Write a panel pipeline

<figure><picture><source srcset="../.gitbook/assets/strikeql-dashboard-pipeline-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-dashboard-pipeline.webp" alt="The visualization editor in StrikeQL mode with a timechart pipeline in the StrikeQL pipeline editor, its Format button and the preview drawn as lines"></picture><figcaption><p>A StrikeQL panel draws the result of its pipeline.</p></figcaption></figure>

Select **StrikeQL** beside **Data**. What you built so far is written as the pipeline that computes it.

1. **StrikeQL pipeline**: the whole pipeline, checked as you type.
2. **Format** puts each stage on its own line. Read-only views of a query show it laid out the same way.
3. The preview draws the result.

Below the editor, **Test pipeline** runs the pipeline over the dashboard time range and reports the shape of its result. **Visualization** offers the chart types that fit the result; a type that does not fit says what is missing.

{% code title="Windows Data View | the Application errors over time panel of the Applications dashboard" %}
```strikeql
winlog.channel = "Application" AND winlog.level IN (1, 2)
| timechart span=1h count by metadata.product.name
```
{% endcode %}

{% code title="Windows Data View | the Crashing applications panel of the Applications dashboard" %}
```strikeql
winlog.channel = "Application" AND metadata.product.name = "Application Error" AND winlog.event_id = 1000
| stats count AS crashes, dc(device.hostname) AS hosts, values(application.faulting_module) AS faulting_modules, latest(winlog.time_created) AS last_crash by application.name, application.version
| sort -crashes
| head 25
```
{% endcode %}

A panel pipeline:

* Returns at most 1,000 rows. End a wide result with `sort` and `head`.
* Only reads. A pipeline that writes is refused with **Dashboard panels cannot run pipelines that write data.**
* Is the only place for lookup columns, such as `event_name` from the Windows pack. The builder never sees them.

**Builder** comes back only while the pipeline says no more than the builder can, such as a filter followed by `stats` or `timechart`.

## Write a control query

<figure><picture><source srcset="../.gitbook/assets/strikeql-dashboard-control-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-dashboard-control.webp" alt="The Add control sheet with the Windows Data View, Values from a query chosen as the control type, and a StrikeQL filter in the values query editor"></picture><figcaption><p>A control can offer only the values that a query finds.</p></figcaption></figure>

In edit mode, open **Controls** and select **Add StrikeQL control**.

1. **Data view**: where the control reads its values.
2. **Field**: the field whose values the control offers.
3. **Values from a query** offers the distinct values of the field in the records the query picks.
4. **Values query (StrikeQL)**: a filter, with no `|` stages.

{% code title="Windows Data View | offer only the providers that wrote errors" %}
```strikeql
winlog.channel IN ("System", "Application") AND winlog.level IN (1, 2)
```
{% endcode %}

With **Field** set to `metadata.product.name`, readers pick from the providers that wrote errors, instead of every provider.

## How dashboard filters reach each panel

A control selection, the dashboard search bar and filter pills all add terms, joined with `AND`:

| What the reader does | Term it adds |
| --- | --- |
| Picks a value in an **Options list** or **Values from a query** control | `field = "value"` |
| Moves a **Range slider** | `field >= low AND field <= high` |
| Types in the dashboard search bar | The StrikeQL filter typed |

* A builder visualization runs its own filter `AND` the dashboard terms.
* A StrikeQL panel keeps its pipeline as written. The dashboard terms narrow its records before its first command, so its counts follow the filters.
* A pipeline that replaces or adds rows of its own, with a stage such as `append` or `inputlookup`, cannot be narrowed. The editor refuses it with **Dashboard filters cannot constrain a pipeline that replaces or appends its input rows.**

A scheduled report runs the panels of one dashboard again, over the report's time range, and delivers the results as PDF or CSV. See [Generate and schedule reports](/docs/atlas/analytics/scheduled-reports.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **The builder takes a filter. Switch to StrikeQL to write a pipeline.** | The builder filter has `\|` stages | Remove the stages, or switch to **StrikeQL** |
| **Dashboard panels cannot run pipelines that write data.** | The pipeline ends with `collect` or `outputlookup` | Remove the write command |
| **Dashboard filters cannot constrain a pipeline that replaces or appends its input rows.** | A stage such as `append` or `inputlookup` | Remove the stage |
| A lookup column, such as `event_name`, is empty in a builder visualization | Lookups run only in pipelines | Switch the visualization to **StrikeQL** |

## Next steps

* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Build a dashboard](/docs/atlas/analytics/build-a-dashboard.md)
* [timechart](../reference/commands/timechart.md)
* [Keep queries fast](performance.md)
