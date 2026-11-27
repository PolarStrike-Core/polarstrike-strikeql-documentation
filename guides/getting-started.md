---
description: "Search the Windows Security event log in Atlas Discover, narrow the search with fields, and turn it into a pipeline that counts and charts logons."
tags: [StrikeQL, Discover, Quickstart]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Run your first query

In this quickstart you search Windows Security events in Atlas **Discover**, narrow the search with fields the Windows pack produces, and add pipeline commands that count and chart logons. Each step shows the query and the result you should see.

## Before you begin

* Access to Atlas and its **Discover** page. See the [Atlas documentation](/docs/atlas).
* The `discover:read` permission. See the [Platform documentation](/docs/platform) for roles and permissions.
* The Windows pack installed on a Node Policy, so Windows Event Log records reach the `windows` Index and the **Windows** Data View exists. See the [Atlas documentation](/docs/atlas) for packs and Data Views.
* A connected Indexer that holds the `windows` Index. See the [Platform documentation](/docs/platform) for Indexers.

[Before you begin](../before-you-begin.md) lists how to check each item.

## Open Discover and choose the data

1. In Atlas, select **Discover**.
2. Open the Data View selector and choose **Windows**. **All PolarStrike Data** searches every Index you are allowed to read.
3. Open the time picker, and under **Common ranges** select **Last 24 hours**.

Discover sends the time range with the request. You do not write it into the query. See [Time ranges](../reference/syntax/time-ranges.md) for the `earliest=` and `latest=` bounds you can add to the query text.

## Run a search

Type the query below in the query bar and select **Search**.

{% code title="Windows Data View | every Security event" %}
```strikeql
winlog.channel = "Security"
```
{% endcode %}

The **Documents** tab lists the matching records, newest first, and the histogram above it shows how many records arrived in each interval. The tab label shows the number of matches. Select a record to open its fields in a drawer, as a **Table** or as **JSON**.

`winlog.channel` is a document field: the Windows pack writes the Event Log channel name into it. `=` compares the whole value and ignores letter case for text.

<figure><picture><source srcset="../.gitbook/assets/strikeql-first-search-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-first-search.png" alt="Discover searching the windows Index for Security events from the last 24 hours, with the Documents tab and histogram"></picture><figcaption><p>A filter search returns records in the Documents tab.</p></figcaption></figure>

## Narrow the search

Add the successful logon event ID and remove computer accounts.

{% code title="Windows Data View | successful logons by people and services" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND NOT actor.user.name = "*$"
```
{% endcode %}

* `4624` is the Windows event ID for a successful logon.
* `"*$"` is a wildcard pattern. Computer account names end in `$`, so `NOT actor.user.name = "*$"` removes them.
* A `*` or `?` inside any quoted value is a wildcard. The pattern always covers the whole value.

The **Documents** tab now lists only successful logons by accounts that are not computer accounts.

### Add a clause from the field list

1. In the field list, select `logon_type_id`. Discover shows its top values.
2. Next to the value `10`, select **Filter for logon_type_id: 10**. Discover adds a `logon_type_id` clause to your query with `AND` and runs the search again.
3. To exclude a value instead, select **Filter out logon_type_id: 10**. Discover adds the same clause inside `NOT ( )`.

`logon_type_id` holds the Windows logon type: `2` is an interactive logon, `3` a network logon and `10` a Remote Desktop logon.

## Turn the search into a pipeline

Add `|` and a command. Everything before the first `|` is the filter, called stage 0. Each command after a `|` works on the rows the previous stage produced.

{% code title="Windows Data View | accounts with the most successful logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND NOT actor.user.name = "*$"
| stats count AS logons, dc(device.hostname) AS hosts by actor.user.name
| sort -logons
| head 10
```
{% endcode %}

* `stats` groups the records by `actor.user.name` and computes two columns: `logons`, the number of records, and `hosts`, the number of distinct hosts.
* `sort -logons` orders the rows from the highest count down.
* `head 10` keeps the first 10 rows.

The result replaces the **Documents** tab with a table of three columns: `actor.user.name`, `logons` and `hosts`. Discover opens **Visualization** with a bar chart because the result has one text column and number columns. Select **Statistics** to see the table. The line above the result shows the number of output rows and **Complete input coverage** when every data shard answered.

<figure><picture><source srcset="../.gitbook/assets/strikeql-first-pipeline-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-first-pipeline.png" alt="Discover pipeline result with Statistics selected, listing accounts with their logon and host counts"></picture><figcaption><p>A pipeline result with the Statistics view selected.</p></figcaption></figure>

## Chart logons over time

{% code title="Windows Data View | successful and failed logons per hour" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625) AND NOT actor.user.name = "*$"
| eval outcome = if(winlog.event_id = "4624", "Success", "Failure")
| timechart span=1h count by outcome
```
{% endcode %}

* `IN (4624, 4625)` matches successful and failed logons.
* `eval` creates the `outcome` column for each record. In pipeline expressions the Windows pack compares `winlog.event_id` with a quoted value, as shown here.
* `timechart span=1h count by outcome` counts records per hour and creates one column per `outcome` value.

The result has a `_time` column and one column for each outcome that occurred, `Success` and `Failure`. Discover draws a line chart. Failures that rise while successes stay flat point to password guessing.

## Save the search

1. Open **Search actions** and select **Save search**.
2. Enter a name and save.

A saved search keeps the query, the time range and the selected columns. To open it later, go to **Saved Searches** and select **Run in Discover**.

{% hint style="success" %}
If every query in this page returned rows, your Data View, Index and permissions are set up correctly. A query that returns no rows with no error means that no records match in the time range you selected.
{% endhint %}

## Next steps

* [Filter records with search patterns](search-patterns.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Fields](../reference/fields.md)
* [How StrikeQL works](how-strikeql-works.md)
