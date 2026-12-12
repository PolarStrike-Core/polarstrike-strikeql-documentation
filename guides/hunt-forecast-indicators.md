---
description: "Find threat intelligence indicators in Atlas Telemetry: how Indicator match Detection Rules check every live indicator, and the StrikeQL to search for one indicator, its subdomains, its host in URLs or the addresses in its range."
tags: [StrikeQL, Forecast, Atlas, Hunting, Threat intelligence]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Hunt for threat intelligence indicators in Atlas

Atlas matches your Telemetry against the threat intelligence sources you add: Forecast, TAXII servers, MISP instances, vendor lists and files. **Indicator match** Detection Rules find their live indicators, and you can search for any one indicator yourself with StrikeQL.

| You want to | Read |
| --- | --- |
| Know how indicators are matched | [How Atlas matches indicators](#how-atlas-matches-indicators) |
| Start from what was already found | [Hunt from indicator alerts](#hunt-from-indicator-alerts) |
| Search for one indicator | [Search for an indicator](#search-for-an-indicator) |
| Check past data again | [Check past data again](#check-past-data-again) |

## Before you begin

* Atlas has at least one threat intelligence source. See [Match logs against threat intelligence](/docs/atlas/response/threat-intelligence.md).
* You can open **Discover** and have the `discover:read` permission.
* Your Telemetry has addresses, DNS names, URLs or file hashes, such as Sysmon network (event 3) and DNS (event 22) records from the Windows pack, the BIND DNS pack or the Cisco ASA pack.

## How Atlas matches indicators

The indicator lists are never copied into the Indexers, and no record gains indicator fields when it is stored.

1. **An Indicator match rule runs.** Each run reads the distinct values its mapped fields held in its window, for the events its query selects. When a window holds more values than one read returns, Atlas splits the window and reads each part, so no value is left out.
2. **The Control Plane checks them against every source.** It keeps the values that are live indicators of a kind the field holds. An indicator is live until its source withdraws it or it expires. TLP:RED indicators are never matched.
3. **Each indicator found raises an alert.** The alert names the indicator, its sources and each field and value that held it, and opens the matching events.

A value matches more than its exact text:

| The event value | Matches |
| --- | --- |
| `login.evil.example` in a domain field | The indicators `login.evil.example` and `evil.example` |
| `https://evil.example/x?id=1` in a URL field also mapped as **Domain** | The URL indicator itself, and the domain indicator `evil.example` |
| `203.0.113.7` in an address field | The indicator `203.0.113.7`, and the range indicator `203.0.113.0/24` |
| A SHA-256 hash | A `sha256` indicator or a `file_hash` indicator with that value |

Letter case and defanging, such as `hxxp://evil[.]example`, never stop a match. See [Create a Detection Rule](/docs/atlas/security/detection-rules.md#match-threat-intelligence-indicators).

## Hunt from indicator alerts

An alert of an **Indicator match** rule already holds the hunt's starting point. Open it in **Alerts**: **Threat intelligence indicator** shows the indicator with its confidence, severity and marking, and lists each field that held it, with the value, how it matched and how many events carried it. Open its events in **Discover** to read them and widen the search from there.

## Search for an indicator

Search for one indicator in **Discover**. Choose the operator by what the indicator is:

{% tabs %}
{% tab title="Domain and its subdomains" %}
{% code title="Windows Data View | DNS queries for a domain and its subdomains" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 22
  AND (dns.question.name = "evil.example" OR dns.question.name ENDSWITH ".evil.example")
| stats count AS lookups, values(device.hostname) AS hosts by dns.question.name
| sort -lookups
```
{% endcode %}
{% endtab %}
{% tab title="Address range" %}
{% code title="Cisco ASA firewall Data View | connections into a network range" %}
```strikeql
asa.message_id IN (302013, 302015, 302020) AND dst_endpoint.ip:203.0.113.0/24
| stats count AS connections, values(dst_endpoint.port) AS ports by src_endpoint.ip, dst_endpoint.ip
| sort -connections
```
{% endcode %}
{% endtab %}
{% tab title="URL" %}
{% code title="Any Data View | requests for one URL" %}
```strikeql
http_request.url.url_string CONTAINS "evil.example/x?id=1"
| stats count AS requests by src_endpoint.ip, http_request.url.url_string
```
{% endcode %}
{% endtab %}
{% tab title="File hash" %}
{% code title="Windows Data View | processes started from one file" %}
```strikeql
file.sha256 = "275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f"
| stats count AS starts by device.hostname, process.file.path
```
{% endcode %}
{% endtab %}
{% endtabs %}

A range uses the CIDR form `field:203.0.113.0/24`. Quote an IPv6 range: `field:"2001:db8::/32"`.

{% hint style="info" %}
In `=` and `IN`, a `*` or `?` inside a quoted value is a wildcard and cannot be escaped. A URL with a query string, such as `https://evil.example/x?id=1`, would match any character where its `?` stands. `CONTAINS`, `STARTSWITH` and `ENDSWITH` compare literal text, so use them for values that contain `*` or `?`. See [Values and quoting](../reference/syntax/values-and-quoting.md).
{% endhint %}

To alert on indicators, use an **Indicator match** Detection Rule rather than a query of values: it follows every live indicator with no edit. Forecast also hands StrikeQL to Atlas in its own ways:

* **Watch in SIEM** in Forecast writes a StrikeQL filter from the indicators you pick and creates a disabled Detection Rule in Atlas. A published Windows account SID is watched by one shared rule, set up with **Configure live account SID rule**.
* A **Hunt package** from Forecast carries a hypothesis and up to 20 queries. Atlas accepts it when at least one query is StrikeQL, checks each StrikeQL query against the Indexes of the hunt, and creates a planned hunt in **Hunts**.

See [Use Forecast intelligence in Atlas](/docs/forecast/other-products/atlas.md).

## Check past data again

Each rule run reads the window that ended its settle delay ago, 60 seconds by default, by the time events happened. Two kinds of search check past data:

* **Past-data search.** When an indicator becomes live, the rule searches past Telemetry for it once, as many days back as the matching settings or the rule's **Search past days** say.
* **Recheck.** An event that reached an Indexer later than the settle delay is not checked by the scheduled runs. Open the rule's **Indicator searches** and select **Recheck** to check a time range again against every live indicator.

See [Create a Detection Rule](/docs/atlas/security/detection-rules.md#match-threat-intelligence-indicators).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **unknown lookup table 'forecast_indicators'** | The indicator list is no longer a lookup table in the Indexers | Use an **Indicator match** rule, or search the indicator's value as shown above |
| A subdomain is not found by `=` | `=` compares the whole value | Add `OR field ENDSWITH ".domain"` |
| A URL with `?` or `*` finds more than the URL | `=` treats them as wildcards | Use `CONTAINS` |
| An indicator in a range is not found by `=` | `=` compares the whole value | Use the CIDR form `field:203.0.113.0/24` |
| An event that arrived late raised no alert | Scheduled runs read by event time, up to the settle delay | Run a **Recheck** over the event's time |

## Next steps

* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [StrikeQL across products](../products.md)
* [Create a Detection Rule](/docs/atlas/security/detection-rules.md)
