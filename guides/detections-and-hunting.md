---
description: "Hunt with StrikeQL in Discover, turn a search into a Detection Rule query, and write thresholds, ordered chains and exclusions that keep alerts useful."
tags: [StrikeQL, Detection Rules, Hunting]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Write Detection Rule and hunting queries

A hunting query is a search you run by hand in **Discover**. A Detection Rule runs the same kind of query on a schedule and raises alerts from what it returns. Write the query in **Discover** first, check what it returns, then turn it into a rule.

| You want to | Read |
| --- | --- |
| Find unusual activity and keep only what crosses a limit | [Hunt with a threshold](#hunt-with-a-threshold) |
| Find events that happen in a set order | [Find events in order](#find-events-in-order) |
| Keep a search, add it to a hunt or start a rule from it | [Turn a search into a rule](#turn-a-search-into-a-rule) |
| Write the query of a Detection Rule | [Write the rule query](#write-the-rule-query) |
| Keep known activity out of results and alerts | [Leave out known activity](#leave-out-known-activity) |

## Hunt with a threshold

<figure><picture><source srcset="../.gitbook/assets/strikeql-hunt-threshold-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-hunt-threshold.webp" alt="A threshold pipeline in Discover with the Statistics view and the rows of the applications that crashed three times or more, with their faulting modules"></picture><figcaption><p>A pipeline that ends in where keeps only the groups over the limit.</p></figcaption></figure>

{% code title="Windows Data View | applications that crashed three times or more on one host" %}
```strikeql
winlog.channel = "Application" AND metadata.product.name = "Application Error" AND winlog.event_id = 1000
| stats count AS crashes, values(application.faulting_module) AS modules by device.hostname, application.name
| where crashes >= 3
| sort -crashes
```
{% endcode %}

1. **Search query**: the filter picks the crash events, `stats` counts them for each host and application, and `where` keeps the groups at or over the limit.
2. **Statistics** shows one row for each group that crossed the limit. In a Detection Rule, each of these rows becomes one alert.
3. The line above the table says how many rows came back, and whether every data shard answered.

The Windows pack rule **Service crash loop** has the same shape:

{% code title="Windows Data View | the Service crash loop detection rule" %}
```strikeql
_index = "windows" AND winlog.channel = "System" AND metadata.product.name = "Service Control Manager" AND winlog.event_id IN (7031, 7034)
| stats count AS crashes by device.hostname, winlog.event_data.param1
| where crashes >= 3
```
{% endcode %}

Keep rule pipelines aggregated. A rule run fails, and raises no alert, when its pipeline returns more than 1,000 rows or when a data shard does not answer.

## Find events in order

<figure><picture><source srcset="../.gitbook/assets/strikeql-hunt-sequence-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-hunt-sequence.webp" alt="A sequence pipeline in Discover with one row for each completed chain of PowerShell events, with its host, start time, duration and number of stages"></picture><figcaption><p>sequence returns one row for each chain that completed in order.</p></figcaption></figure>

{% code title="Windows Data View | a PowerShell engine start, a provider start and a script block on one host" %}
```strikeql
winlog.channel IN ("Windows PowerShell", "Microsoft-Windows-PowerShell/Operational") AND winlog.event_id IN (400, 600, 4104, 403)
| sequence BY device.hostname [winlog.event_id = "400"] THEN [winlog.event_id = "600"] THEN [winlog.event_id = "4104"] UNTIL [winlog.event_id = "403"] WITHIN 10m
```
{% endcode %}

1. **Search query**: `BY` names the key, each condition in square brackets is one stage, `UNTIL` cancels a chain in progress, and `WITHIN` limits the time from the first stage to the last.
2. Each row is one complete chain, with the key, `_time` when it started, `duration` in seconds and the number of `stages`.

`transaction` groups related events into sessions instead, without a set order. Each row has the key, `_time`, `duration` and `eventcount`:

{% code title="Windows Data View | bursts of ten or more service changes on one host" %}
```strikeql
winlog.channel = "System" AND metadata.product.name = "Service Control Manager"
| transaction BY device.hostname maxpause=1m
| where eventcount >= 10
| sort -eventcount
```
{% endcode %}

In a stage condition, as after any `|`, text comparisons are exact: compare `winlog.event_id` with a quoted value, as in `winlog.event_id = "400"`. See [sequence](../reference/commands/sequence.md) and [transaction](../reference/commands/transaction.md).

## Turn a search into a rule

<figure><picture><source srcset="../.gitbook/assets/strikeql-hunt-actions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-hunt-actions.webp" alt="The Search actions menu open in Discover after a search, with Add to hunt, Save as new saved search and Create Detection Rule among its items"></picture><figcaption><p>Search actions keeps a search or starts a rule from it.</p></figcaption></figure>

Open **Search actions** after a search:

1. **Add to hunt** adds the records of a search without a pipeline to a hunt, as evidence. A hunt keeps its queries and results; it does not run them on a schedule.
2. **Save as new saved search** keeps the query and its Data View, to run again later.
3. **Create Detection Rule** opens the rule editor with the query and the Data View of the search filled in.

See [Run a hunt](/docs/atlas/security/hunts.md) and [Save and reuse searches](/docs/atlas/analytics/saved-searches.md).

## Write the rule query

<figure><picture><source srcset="../.gitbook/assets/strikeql-rule-query-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-rule-query.webp" alt="The Detection logic section of the Create detection rule sheet, with the rule type, a threshold pipeline in the StrikeQL query editor, the Test query button and the Data View the rule reads"></picture><figcaption><p>The rule editor checks the query with the same rules as Discover.</p></figcaption></figure>

1. **Rule type**: how the query becomes alerts. **Query** takes a filter or a pipeline. The other types take a filter, and add their own fields under the query.
2. **StrikeQL query**: the editor suggests fields and checks the query as you type, as in **Discover**.
3. **Test query** runs the query over the lookback window, ending now, and says how many events match.
4. **Scope**: the Data View or the Indexes the rule reads.

| The query is | Each run raises |
| --- | --- |
| A filter | One alert for each matching event |
| A pipeline | One alert for each row it returns, up to **Max alerts per run**. Every column of the row is kept with the alert. |

The editor refuses a query that writes data, with **Detection rules are read-only and cannot execute a terminal StrikeQL effect.** A type other than **Query** refuses pipeline stages. The Windows pack rules start with `_index = "windows"`, the Index you picked when you installed the pack. See [Create a Detection Rule](/docs/atlas/security/detection-rules.md) for the schedule, alert and suppression settings.

## Leave out known activity

Exclusions keep alerts readable. Add them to the query with `NOT`, as the Windows pack rules do:

{% code title="Windows Data View | BITS transfers from addresses outside known update sites" %}
```strikeql
winlog.channel = "Microsoft-Windows-Bits-Client/Operational" AND winlog.event_id = 59
  AND NOT winlog.event_data.url IN ("*.microsoft.com*", "*.windowsupdate.com*", "*.windows.com*")
```
{% endcode %}

* Exclude by exact value: `NOT metadata.product.name = "EventLog"`.
* Exclude a list: `NOT winlog.event_data.param1 IN ("Windows Update", "Background Intelligent Transfer Service")`.
* Exclude a pattern: `NOT winlog.event_data.url IN ("*.example.com*")`. Remember that `*` and `?` in a quoted value are always wildcards.
* Raise the threshold, or add a field to `by`, when a pipeline rule raises too many alerts.

A rule can also hold exceptions that you add from its alerts, without changing the query. See [Tune Detection Rules](/docs/atlas/security/detection-rule-tuning.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Detection rules are read-only and cannot execute a terminal StrikeQL effect.** | The query ends with `collect` or `outputlookup` | Remove the write command |
| **Threshold rules require a filter without pipeline stages.** | Only a **Query** rule takes a pipeline | Remove the stages, or pick **Query** |
| A rule raises no alert, and its runs fail | The pipeline returns more than 1,000 rows, or a data shard did not answer | Aggregate the pipeline so it returns fewer rows. Check the Indexers. |
| **The pipeline returned no output rows** in **Discover** | Nothing crossed the threshold in the time range | Lower the limit to check the query, or pick a longer time range |

## Next steps

* [Hunt for threat intelligence indicators in Atlas](hunt-forecast-indicators.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Create a Detection Rule](/docs/atlas/security/detection-rules.md)
* [Fix query errors and refusals](errors-and-limits.md)
