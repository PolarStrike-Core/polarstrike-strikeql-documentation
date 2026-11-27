---
description: "Search Atlas Telemetry for the indicators Forecast publishes, with the forecast_indicators lookup table, and turn the hunts into Detection Rules."
tags: [StrikeQL, Forecast, Atlas, Hunting]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Hunt for Forecast indicators in Atlas

When Forecast and Atlas run in the same deployment, the indicators Forecast publishes reach the Atlas Indexers as a lookup table named `forecast_indicators`. Your StrikeQL queries in Atlas can match any field against it, and every Atlas pipeline already matches `dst_endpoint.ip` against it automatically. This page shows how the table is built, the hunting queries that use it, and the two other ways Forecast hands StrikeQL to Atlas.

## Before you begin

* Forecast licensed and running in the same deployment as Atlas, with published indicators. See the [Forecast documentation](/docs/forecast).
* Access to Atlas **Discover** and the `discover:read` permission. See the [Atlas documentation](/docs/atlas) and the [Platform documentation](/docs/platform).
* Telemetry with destination addresses or DNS names, such as the Windows pack with Sysmon network (event 3) and DNS (event 22) records, the BIND DNS pack or the Cisco ASA pack. See the [Atlas documentation](/docs/atlas).
* For the Forecast actions at the end of this page: `forecast:manage` for **Watch in SIEM** and `forecast:share` for sharing packages. See the [Forecast documentation](/docs/forecast).

## How indicators reach Atlas

<figure><picture><source srcset="../.gitbook/assets/strikeql-forecast-indicators-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-forecast-indicators.svg" alt="Forecast published indicators become the forecast_indicators lookup table, the Indexer applies it automatically on dst_endpoint.ip, and queries look up other fields; matches appear in Discover and Detection Rule alerts"></picture><figcaption><p>Forecast indicators travel to the Atlas Indexers as a lookup table.</p></figcaption></figure>

Each time the Control Plane builds the configuration of the Atlas Indexers, it asks Forecast for its live indicators and adds them as the `forecast_indicators` table. An indicator is included when:

* it is published, not revoked and not expired,
* its type is `ip`, `cidr`, `domain`, `url`, `email`, `md5`, `sha1`, `sha256`, `file_hash` or `account_sid`,
* a Windows account SID must also be a valid domain account SID within its effective dates,
* its TLP marking is CLEAR, WHITE, GREEN, AMBER or AMBER+STRICT. TLP:RED indicators never leave Forecast.

The table holds at most 20,000 indicators, strongest severity and confidence first, one row per value:

| Column | Content |
| --- | --- |
| `indicator` | The indicator value. This is the key column. |
| `intel_indicator_id` | The Forecast identifier for the selected indicator row. Use this to trace the matched intelligence. |
| `intel_type` | The indicator type, such as `ip`, `domain` or `account_sid` |
| `intel_severity` | `critical`, `high`, `medium` or `low` |
| `intel_confidence` | The confidence score, as text |
| `intel_verdict` | The Forecast verdict |
| `intel_tlp` | The TLP marking |

A row matches when a field value equals `indicator`, ignoring case. The match is exact: a `domain` row does not match its subdomains, and a `cidr` row does not match the addresses inside the block.

## Inspect the table

{% code title="Any Data View | Forecast indicators available to Atlas, by type and severity" %}
```strikeql
* | inputlookup forecast_indicators
| stats count AS indicators by intel_type, intel_severity
| sort -indicators
```
{% endcode %}

The result has one row per type and severity with the number of indicators. An error `SQL2007` means the table does not exist: Forecast is not licensed, not part of the deployment, or has no live indicator.

<figure><picture><source srcset="../.gitbook/assets/strikeql-forecast-indicators-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-forecast-indicators.png" alt="Discover pipeline result counting the rows of the forecast_indicators lookup table by indicator type and severity"></picture><figcaption><p>The forecast_indicators table in Discover.</p></figcaption></figure>

## Find connections to indicator addresses

The automatic lookup adds the `intel_*` columns to every pipeline row whose `dst_endpoint.ip` equals an indicator. Filter on `intel_verdict` after the first `|`; in the filter itself the columns do not exist yet.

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

The BIND DNS pack also writes the registered domain of each query to `dns.question.domain`. Look that field up as well, with `| lookup forecast_indicators dns.question.domain`, to catch subdomains of an indicator domain.

To match only membership, without the enrichment columns, test the field in the filter with `IN lookup()`. It also works in a plain search, so the matching records appear in the **Documents** tab:

{% code title="Windows Data View | Sysmon DNS records for indicator domains" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 22
  AND dns.question.name IN lookup("forecast_indicators")
```
{% endcode %}

`IN lookup("forecast_indicators")` matches the key column. `IN lookup("forecast_indicators", "indicator")` names the column explicitly.

## Turn a hunt into a Detection Rule

Any of the pipelines above works as a Detection Rule query: each output row becomes one alert, and the `intel_*` columns are part of the alert evidence. In **Detection Rules**, select **Create rule** and paste the pipeline. See [Write Detection Rule and hunting queries](detections-and-hunting.md).

## Other ways Forecast hands StrikeQL to Atlas

### Watch in SIEM

In Forecast, select published indicators and choose **Watch in SIEM**. Forecast generates a StrikeQL filter and creates a disabled Atlas Detection Rule named **Forecast intel watch** with the number of indicators, tagged `forecast-intel` and `ioc-watch`. The filter ORs `field: "value"` clauses per indicator type:

| Indicator type | Fields in the generated query |
| --- | --- |
| `ip`, `cidr` | `src_endpoint.ip`, `dst_endpoint.ip`, `device.ip` |
| `domain` | `dns.question.name`, `dst_endpoint.domain`, `dst_endpoint.hostname`, `http_request.url.hostname`, each also with `*.` before the domain |
| `url` | `http_request.url.url_string`, `http.url` |
| `email` | `actor.user.email_addr`, `email.from`, `email.to` |
| `md5` | `file.hashes.md5`, `file.hash.md5` |
| `sha1` | `file.hashes.sha1` |
| `sha256` | `file.hashes.sha256`, `file.hash.sha256`, `process.file.hash_sha256` |

{% hint style="info" %}
These are the normalized fields the shipped Atlas packs write, so the generated rule matches the telemetry your packs already collect. Review which of them your Data View contains before you enable the rule.
{% endhint %}

### Windows account SIDs

To review eligible Windows identities, run `* | inputlookup forecast_indicators | where intel_type = "account_sid"` in Discover. The `indicator` column holds the exact SID and `intel_indicator_id` identifies the Forecast record.

In the Forecast indicator catalog, open **Watch in SIEM** for a Windows account SID and choose **Configure live account SID rule**. In Atlas, review the Index and Windows Security event scope before enabling the rule. It matches `actor.user.uid` in the Windows Security auditing provider and channel against the eligible SIDs in the realm's current lookup. A login name, display name or email address cannot identify that Windows account for this rule. See [Use Forecast intelligence in Atlas](/docs/forecast/other-products/atlas).

### Hunt packages

In Forecast sharing, a **Hunt package** carries a hypothesis and 1 to 20 queries. Atlas accepts a hunt package only if it contains at least one StrikeQL query. It compiles each StrikeQL query against the scope's Indexes and creates a planned hunt in **Hunts**. The proposed queries become hunt material when an analyst runs them.

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [StrikeQL across products](../products.md)
* [lookup](../reference/commands/lookup.md)
