---
description: "Run your first StrikeQL searches in Atlas Discover: pick the data, filter records, then count and chart them with a pipeline."
tags: [StrikeQL, Quickstart, Discover]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Quickstart

In this quickstart you search Windows System events in Atlas **Discover**, narrow the search with fields of the Windows pack, and add pipeline stages that count and chart changes to how Windows services start.

## Before you begin

* You can open **Discover** and have the `discover:read` permission.
* The Windows pack sends Windows events to the `windows` Index, so the **Windows** Data View has data.

[Before you begin](../before-you-begin.md) shows how to check both.

## Run a search

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-search-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-search.webp" alt="Discover with the Windows Data View, a search for System events in the search bar, the time range, Search, and the matching records under the histogram"></picture><figcaption><p>A search lists the matching records under the histogram.</p></figcaption></figure>

1. **Data view**: in Atlas, go to **Discover** and pick **Windows**.
2. **Search query**: type `winlog.channel = "System"`.
3. **Time range**: pick **Last 7 days**. **Discover** sends the time range with the search, so you do not write it in the query.
4. **Search** runs the search. It turns on once the query has been checked.
5. **Documents** lists the matching records, newest first, with their number. Select a record to see all its fields.

`winlog.channel` is a field of the event: the Windows pack writes the name of the Windows log into it. `=` compares the whole value and ignores letter case.

## Narrow the search

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-filter-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-filter.webp" alt="The top values of the event ID field open from the field list in Discover, for the events of the Service Control Manager, with the Filter for and Filter out buttons of one value"></picture><figcaption><p>Add a term to the query from a field's top values.</p></figcaption></figure>

Keep only the events of the Service Control Manager, the part of Windows that starts and stops services:

{% code title="Windows Data View | events of the Service Control Manager" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager"
```
{% endcode %}

`metadata.product.name` holds the name of the Windows component that wrote the event. `AND` keeps the records that match both terms.

You can also add a term from the field list. Under **Available fields**, select a field, such as `winlog.event_id`:

1. **Top 9 values** lists the most common values of the field in the matching records, with the share of each. The number in the title is how many values it lists.
2. **Filter for** adds the value to your query with `AND`, and runs the search again.
3. **Filter out** adds the value inside `NOT ( )`, and runs the search again.

`7040` is the Windows event for a service whose start type changed. `winlog.event_data.param1` holds the name of the service, `winlog.event_data.param2` its old start type and `winlog.event_data.param3` its new one.

## Count with a pipeline

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-pipeline-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-pipeline.webp" alt="A pipeline result in Discover with the Statistics view selected, the line that says how the result was made, and a table of services with how often their start type changed"></picture><figcaption><p>A pipeline turns the records into a table.</p></figcaption></figure>

Add `|` and a command. Everything before the first `|` picks records. Each stage after a `|` works on the rows of the stage before it.

{% code title="Windows Data View | the services whose start type changed most often" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND winlog.event_id = 7040
| stats count AS changes by winlog.event_data.param1
| sort -changes
| head 10
```
{% endcode %}

1. **Statistics** shows the result as a table: one row for each service, with its number of `changes`. `stats` groups the records and counts them, `sort -changes` puts the highest count first, and `head 10` keeps ten rows.
2. **N output rows** above the table says how many rows the pipeline returned, and **Complete input coverage** says that every data shard answered.
3. **Visualization** draws the same result as a chart.

## Chart it over time

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-timechart-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-timechart.webp" alt="A timechart result in Discover drawn as a chart, with one series for each start type that services were set to"></picture><figcaption><p>timechart counts per day, with one series for each new start type.</p></figcaption></figure>

{% code title="Windows Data View | start type changes per day, by new start type" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND winlog.event_id = 7040
| timechart span=1d count by winlog.event_data.param3
```
{% endcode %}

1. **Visualization** draws one series for each value of `winlog.event_data.param3`, the new start type, such as `auto start`, `demand start` or `disabled`. `timechart span=1d` counts the records in each day.
2. **Statistics** shows the same numbers as a table, with a `_time` column for the start of each day.

## Save the search

<figure><picture><source srcset="../.gitbook/assets/strikeql-quickstart-save-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-quickstart-save.webp" alt="The Save search sheet opened from Search actions in Discover, with the query, the name and description fields and Save search"></picture><figcaption><p>Save a search to run it again later.</p></figcaption></figure>

Open **Search actions** and select **Save as new saved search**.

1. **Name**: a name that says what the search finds. It starts with the query text.
2. **Description**: optional notes for whoever runs the search next.
3. **Save search** saves the query with its Data View. **Cancel** closes the sheet without saving.

See [Save and reuse searches](/docs/atlas/analytics/saved-searches.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Search** stays off | The query has an error, or it is still being checked | Fix the part that is underlined. Select **Expand StrikeQL editor** to read the message. See [Write queries in the editor](query-editor.md#read-the-check-messages). |
| **No events match this search** | Nothing matches in the time range | Pick a longer time range, or check the Data View |
| **The pipeline returned no output rows** | A stage, such as `where`, removed every row | Remove stages from the end until rows come back |

## Next steps

* [Write queries in the editor](query-editor.md)
* [Filter records with search patterns](search-patterns.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [How StrikeQL works](how-strikeql-works.md)
