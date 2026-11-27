---
description: "Write StrikeQL queries for Atlas Detection Rules, express thresholds and ordered sequences, run hunting queries, and tune false positives."
tags: [StrikeQL, Detection Rules, Hunting]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Write Detection Rule and hunting queries

A Detection Rule runs a StrikeQL query on a schedule and raises alerts from what it returns. A hunting query is the same language run by hand in **Discover**. This page shows how rules run their queries, how to write thresholds and sequences, which hunting queries the shipped packs use, and how to tune out false positives.

## Before you begin

* Access to Atlas **Detection Rules** and **Discover**. See the [Atlas documentation](/docs/atlas).
* Permissions, documented in the [Platform documentation](/docs/platform): `detection_rules:read` to view rules, `detection_rules:manage` to create and edit them, `detection_rules:test` for **Test query**, `detection_rules:deploy` to enable or disable a rule, `detection_rules:run` for **Run now**, and `discover:read` for hunting.
* A pack installed with data, such as the Windows pack with the `windows` Index. See the [Atlas documentation](/docs/atlas).
* Pipelines you can write and read. See [Build tables and charts with pipelines](pipelines-in-practice.md).

## How a rule runs its query

| Setting | Field in the rule editor | Behavior |
| --- | --- | --- |
| Schedule | **Run every (seconds)** or **Cron expression** | The rule runs at each boundary. The default interval is 300 seconds; the allowed range is 30 seconds to 30 days. |
| Window | **Lookback window (seconds)** | Each run queries from the scheduled time minus the lookback up to the scheduled time. A pack rule that sets no lookback uses the realm default of 300 seconds. |
| Scope | **Scope**: **Index patterns** or **Data view** | The Indexes the query reads. |
| Alert cap | **Max alerts per run** | At most this many alerts per run. The default is 100. |

What becomes an alert depends on the query:

* **A filter query** (no `|`): one alert per run when anything matched, with the match count.
* **A pipeline**: one alert per output row, up to **Max alerts per run**. Every column of the row is kept in the alert evidence. A numeric `count` column becomes the alert's match count.

The Control Plane validates every rule query with strict version 2 when you save or enable the rule. A rule query must be read-only: `collect` and `outputlookup` are refused. A run also needs complete input. If a data shard does not answer, or the pipeline output exceeds 1,000 rows, the run fails and publishes no alerts. Keep pipeline rules aggregated so that they return few rows.

{% hint style="info" %}
Pack rule queries contain `_index = "${index}"`. The pack installer replaces `${index}` with the Index you choose at install time, `windows` by default for the Windows pack. The query you see in **Detection Rules** already contains the Index name.
{% endhint %}

## Write a threshold

A pipeline that ends in `where` is a threshold: only groups over the limit produce rows, and each row is one alert. This is the shipped Windows rule **Password spray from one source**:

{% code title="Windows Detection Rule | password spray from one source" %}
```strikeql
_index = "windows" AND (winlog.channel = "Security" AND winlog.event_id IN (4625, 4771))
  AND NOT src_endpoint.ip IN ("-", "127.0.0.1", "::1")
| stats dc(actor.user.name) AS accounts, count AS failures, values(actor.user.name) AS targeted_accounts by src_endpoint.ip
| where accounts >= 10
```
{% endcode %}

Each alert row holds `src_endpoint.ip`, `accounts`, `failures` and `targeted_accounts`: one source address that failed against ten or more accounts in the lookback window.

The **Threshold** rule type is the form-based alternative. Its query must be a filter. You choose **Threshold field** and **Alert when count ≥**, and the rule raises one alert for each value of the field whose count reaches the threshold.

## Correlate events in order

`sequence` finds ordered chains of events that share key values. Each stage is a bracketed predicate, and `within` bounds the time from the first to the last stage.

{% code title="Windows Data View | failed logon followed by a successful logon from the same source" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4625, 4624)
| sequence by actor.user.name, src_endpoint.ip [winlog.event_id = "4625"] then [winlog.event_id = "4624"] within 10m
```
{% endcode %}

Each output row is one completed chain, with the `by` fields, `_time`, `duration` and `stages`. The **Sequence** rule type builds the same command from a form: you enter the `by` fields, the stages and the time limit. Its time limit must not exceed the lookback window.

`transaction` groups related events into sessions instead. Each output row has the grouping fields, `_time`, `duration` and `eventcount`:

{% code title="Windows Data View | bursts of five or more failed logons per account and source" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625 AND NOT actor.user.name = "*$"
| transaction by actor.user.name, src_endpoint.ip maxpause=5m
| where eventcount >= 5
| sort -eventcount
```
{% endcode %}

The shipped rule **Successful logon after repeated failures** expresses the same idea without ordering: it counts failures and successes per account and source with `stats` and keeps rows `where failures >= 5 AND successes >= 1`.

## Hunt in Discover

Hunting queries look for rare or suspicious activity rather than a fixed threshold. These come from the shipped packs:

{% tabs %}
{% tab title="Windows" %}
{% code title="Windows Data View | processes seen on at most two hosts" %}
```strikeql
((winlog.channel = "Security" AND winlog.event_id = 4688)
  OR (winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1))
| stats count AS executions, dc(device.hostname) AS hosts, values(device.hostname) AS host_list, latest(winlog.time_created) AS last_seen by process.file.path
| where hosts <= 2
| sort executions
| head 50
```
{% endcode %}
{% endtab %}
{% tab title="Linux auditd" %}
{% code title="Linux auditd Data View | reverse shell command lines" %}
```strikeql
audit.type = "EXECVE" AND process.cmd_line IN ("*/dev/tcp/*", "*/dev/udp/*", "*mkfifo /tmp/*")
| stats count AS commands, values(process.cmd_line) AS command_lines by device.hostname, actor.user.name
```
{% endcode %}
{% endtab %}
{% tab title="Cisco ASA" %}
{% code title="Cisco ASA firewall Data View | sources with 100 or more denied connections" %}
```strikeql
log_type = "traffic" AND disposition IN ("denied", "dropped")
| stats count AS denies, dc(dst_endpoint.ip) AS destinations, dc(dst_endpoint.port) AS ports by src_endpoint.ip
| where denies >= 100
| sort -denies
```
{% endcode %}
{% endtab %}
{% tab title="BIND DNS" %}
{% code title="BIND DNS Data View | clients with many NXDOMAIN answers" %}
```strikeql
dns.event = "query_failed" AND dns.rcode = "NXDOMAIN"
| stats count AS nxdomains, dc(dns.question.name) AS names, values(dns.question.domain) AS sample_domains by src_endpoint.ip
| where names >= 30
```
{% endcode %}
{% endtab %}
{% endtabs %}

To keep evidence, open **Search actions** in **Discover** and select **Pin to hunt** for a filter search, or **Save search** and link the saved search to a hunt in **Hunts**. A hunt records its queries and results; it does not schedule them. When a query proves useful, turn it into a Detection Rule: **Create alert rule** in **Search actions** works for filter searches, and **Create rule** in **Detection Rules** accepts pipelines.

## Test before you enable

1. In **Detection Rules**, select **Create rule**.
2. Enter the query in **StrikeQL query**. The editor checks the query as you type and marks errors.
3. Set **Lookback window (seconds)** and select **Test query**. The editor runs the query over the lookback window ending now and reports how many results match.
4. Select **Create rule**. Enable the rule when the results look right.

## Tune false positives

* **Exclude known activity in the query.** Add `NOT` clauses for computer accounts (`NOT actor.user.name = "*$"`), local sources (`NOT src_endpoint.ip IN ("-", "127.0.0.1", "::1")`) and expected tools, as the shipped rules do.
* **Add an exception.** On a rule, **Detection exceptions** > **Add exception** offers the scopes **Host**, **Entity (user or IP)**, **Field equals value** and **StrikeQL predicate**, with a **Reason**, an **Expires** date at most 365 days ahead and an **Accountable owner**. A rule holds at most 64 active exceptions. For a filter rule, the rule runs `(<query>) AND NOT (<predicate>)`. For a pipeline rule, exceptions compare against the output columns, and **StrikeQL predicate** exceptions are refused.
* **Raise the threshold or narrow the group.** Change `where accounts >= 10` or add a `by` field.
* **Throttle repeats.** Turn on **Grace period (throttle)** and set **Grace period (seconds)**. The same alert is not raised again until the window elapses. Without it, the lookback window is the grace period.

## Next steps

* [Hunt for Forecast indicators in Atlas](hunt-forecast-indicators.md)
* [sequence](../reference/commands/sequence.md)
* [transaction](../reference/commands/transaction.md)
* [Fix query errors and refusals](errors-and-limits.md)
