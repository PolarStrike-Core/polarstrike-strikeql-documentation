---
description: "Search Atlas Telemetry for the indicators Forecast publishes, with the forecast_indicators lookup table, and turn the hunts into Detection Rules."
tags: [StrikeQL, Forecast, Atlas, Hunting]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Hunt for Forecast indicators in Atlas

When Forecast and Atlas run in the same deployment, the indicators Forecast publishes reach the Atlas Indexers as a lookup table named `forecast_indicators`. Every Atlas pipeline matches destination addresses against it automatically, and your queries can look up any other field.

| You want to | Read |
| --- | --- |
| Know which indicators reach Atlas | [How indicators reach Atlas](#how-indicators-reach-atlas) |
| See what the table holds | [Inspect the table](#inspect-the-table) |
| Find connections to indicator addresses | [Find connections to indicator addresses](#find-connections-to-indicator-addresses) |
| Find DNS lookups of indicator domains | [Find lookups of indicator domains](#find-lookups-of-indicator-domains) |
| Alert on matches | [Turn a hunt into a Detection Rule](#turn-a-hunt-into-a-detection-rule) |

## Before you begin

* Forecast runs in the same deployment as Atlas, with published indicators. See [Use Forecast intelligence in Atlas](/docs/forecast/other-products/atlas.md).
* You can open **Discover** and have the `discover:read` permission.
* Your Telemetry has destination addresses or DNS names, such as Sysmon network (event 3) and DNS (event 22) records from the Windows pack, the BIND DNS pack or the Cisco ASA pack.

## How indicators reach Atlas

1. **Forecast publishes.** An indicator goes into the table when it is published, not revoked and not expired, and its TLP marking is CLEAR, WHITE, GREEN, AMBER or AMBER+STRICT. TLP:RED indicators never leave Forecast.
2. **The table reaches Atlas.** Each time the Control Plane builds the configuration of the Atlas Indexers, it adds the live indicators as the `forecast_indicators` table.
3. **Automatic match.** Every pipeline on every Atlas Index looks up `dst_endpoint.ip` in the table and adds the `intel_*` columns to the rows that match.
4. **You hunt and alert.** Your queries look up any other field, in **Discover** and in Detection Rules.

The table takes indicators of the types `ip`, `cidr`, `domain`, `url`, `email`, `md5`, `sha1`, `sha256`, `file_hash` and `account_sid`. A Windows account SID must also be a valid domain account SID, within its effective dates. The table holds at most 20,000 indicators, strongest severity and confidence first, with one row for each value:

| Column | What it holds |
| --- | --- |
| `indicator` | The indicator value. This is the key column. |
| `intel_indicator_id` | The Forecast identifier of the indicator, to trace a match back to its intelligence |
| `intel_type` | The indicator type, such as `ip`, `domain` or `account_sid` |
| `intel_severity` | `critical`, `high`, `medium` or `low` |
| `intel_confidence` | The confidence score, as text |
| `intel_verdict` | The Forecast verdict |
| `intel_tlp` | The TLP marking |

A row matches when a field value equals `indicator`, ignoring letter case. The match is exact: a `domain` row does not match its subdomains, and a `cidr` row does not match the addresses inside the block.

## Inspect the table

{% code title="Any Data View | Forecast indicators available to Atlas, by type and severity" %}
```strikeql
*
| inputlookup forecast_indicators
| stats count AS indicators by intel_type, intel_severity
| sort -indicators
```
{% endcode %}

The result has one row for each type and severity, with the number of indicators. When Forecast has no indicator that may leave it, the table does not exist, and the search stops with **unknown lookup table 'forecast_indicators'**.

To list the Windows account SIDs the table holds, end the search with `| where intel_type = "account_sid"` instead of `stats`. The `indicator` column holds the exact SID.

## Find connections to indicator addresses

The automatic lookup adds the `intel_*` columns to every pipeline row whose `dst_endpoint.ip` equals an indicator. Test them after the first `|`: in the filter before it, the columns do not exist yet.

{% code title="Windows Data View | outbound Sysmon connections to Forecast indicators" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 3 AND winlog.event_data.Initiated = "true"
| where isnotnull(intel_verdict)
| stats count AS connections, values(process.file.path) AS processes, values(intel_severity) AS severity by device.hostname, dst_endpoint.ip, intel_type, intel_verdict
| sort -connections
```
{% endcode %}

Each row is a host that connected to an indicator address, with the processes that made the connections.

{% code title="Cisco ASA firewall Data View | firewall connections to Forecast indicators" %}
```strikeql
asa.message_id IN (302013, 302015, 302020)
| where isnotnull(intel_verdict)
| stats count AS connections, values(dst_endpoint.port) AS ports by src_endpoint.ip, dst_endpoint.ip, intel_severity, intel_verdict
| sort -connections
```
{% endcode %}

## Find lookups of indicator domains

For any field other than `dst_endpoint.ip`, add the lookup yourself:

{% tabs %}
{% tab title="Windows (Sysmon)" %}
{% code title="Windows Data View | DNS queries for Forecast indicator domains" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 22
  AND dns.question.name IN lookup("forecast_indicators")
| lookup forecast_indicators dns.question.name
| stats count AS lookups, values(device.hostname) AS hosts by dns.question.name, intel_severity, intel_verdict, intel_tlp
| sort -lookups
```
{% endcode %}
{% endtab %}
{% tab title="BIND DNS" %}
{% code title="BIND DNS Data View | DNS clients that resolved Forecast indicator domains" %}
```strikeql
dns.event = "query" AND dns.question.name IN lookup("forecast_indicators")
| lookup forecast_indicators dns.question.name OUTPUT intel_severity, intel_verdict
| stats count AS queries, dc(src_endpoint.ip) AS clients by dns.question.name, intel_severity, intel_verdict
| sort -queries
```
{% endcode %}
{% endtab %}
{% endtabs %}

`IN lookup("forecast_indicators")` in the filter keeps only the records whose value is in the key column, so the Indexers read fewer rows. It also works in a search without a pipeline, so the matching records appear under **Documents**. `IN lookup("forecast_indicators", "indicator")` names the column explicitly.

`IN lookup()` works while the values of the column total 64 KiB or less. Each value counts as its length plus 2 bytes, so that is about 1,000 SHA-256 hashes or about 4,000 IPv4 addresses. With a larger table the search is refused. Then remove the `IN lookup()` clause, keep the `lookup` stage, and add `| where isnotnull(intel_verdict)` right after it.

{% hint style="info" %}
In `IN lookup()`, a `*` or `?` inside a table value is a wildcard, as in any quoted StrikeQL value. A `url` indicator with a query string, such as `https://example.com/get?id=1`, matches any single character where its `?` stands. See [Values and quoting](../reference/syntax/values-and-quoting.md).
{% endhint %}

The BIND DNS pack also writes the registered domain of each query to `dns.question.domain`. Look that field up as well, with `| lookup forecast_indicators dns.question.domain`, to find subdomains of an indicator domain.

## Turn a hunt into a Detection Rule

Each pipeline above works as a Detection Rule query: every output row becomes one alert, and the `intel_*` columns are kept with the alert. Run the pipeline in **Discover**, open **Search actions** and select **Create Detection Rule**. See [Write Detection Rule and hunting queries](detections-and-hunting.md).

Forecast also hands StrikeQL to Atlas in its own ways:

* **Watch in SIEM** in Forecast writes a StrikeQL filter from the indicators you pick and creates a disabled Detection Rule in Atlas. A published Windows account SID is watched by one shared rule, set up with **Configure live account SID rule**.
* A **Hunt package** from Forecast carries a hypothesis and up to 20 queries. Atlas accepts it when at least one query is StrikeQL, checks each StrikeQL query against the Indexes of the hunt, and creates a planned hunt in **Hunts**.

See [Use Forecast intelligence in Atlas](/docs/forecast/other-products/atlas.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **unknown lookup table 'forecast_indicators'** | Forecast is not part of the deployment, or it has no published indicator that may leave it | Publish indicators in Forecast. The table reaches the Indexers with their next configuration. |
| No `intel_*` columns on connection events | The events carry the address in another field than `dst_endpoint.ip`, or no address equals an indicator | Look up the field yourself with `\| lookup forecast_indicators <field>` |
| A subdomain of an indicator domain is not found | The match is exact | Also look up the registered domain, such as `dns.question.domain` |
| **Some of what you entered was not accepted** after a search with `IN lookup("forecast_indicators")` | The indicator values total more than 64 KiB, the limit of `IN lookup()` | Remove the `IN lookup()` clause, keep the `lookup` stage, and add `\| where isnotnull(intel_verdict)` after it |

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [StrikeQL across products](../products.md)
* [lookup](../reference/commands/lookup.md)
