---
description: "Add country columns for a public IPv4 address field with iplocation."
tags: [StrikeQL, Commands, Enrichment]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# iplocation

`iplocation` looks up a public IPv4 address in the Indexer's GeoIP database and adds three country columns to each row.

## Syntax

{% code title="Syntax" %}
```strikeql
| iplocation <field> [prefix=<text>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `<field>` | Yes | | Exactly one field that holds an IPv4 address |
| `prefix=` | No | empty | Text put in front of each output column name. May appear once. |

## Output

| Column | Value |
| --- | --- |
| `<prefix>country_iso` | ISO country code |
| `<prefix>country_a2` | Two-letter country code |
| `<prefix>country_name` | Country name |

Rows whose value is not an IPv4 address, or whose address the database does not know, get no values in these columns. The result depends on the GeoIP data captured for the query (determinism: contextual). Execution profile: distributed per row.

## Examples

{% code title="Linux SSH authentication Data View | failed SSH logins by country" %}
```strikeql
ssh.event = "failed"
| where isnotnull(src_endpoint.ip) AND NOT is_internal_ip(src_endpoint.ip)
| iplocation src_endpoint.ip
| stats count AS failures, dc(src_endpoint.ip) AS addresses by country_name
| sort -failures
| head 25
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | destination countries of outbound connections" %}
```strikeql
asa.message_id IN (302013, 302015)
| where is_internal_ip(src_endpoint.ip) AND NOT is_internal_ip(dst_endpoint.ip)
| iplocation dst_endpoint.ip prefix=dst_
| stats count AS connections by dst_country_name
| sort -connections
```
{% endcode %}

## Related

* [Network and hash functions](../functions/network-and-hash.md)
* [lookup](lookup.md)
