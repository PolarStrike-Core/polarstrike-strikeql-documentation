---
description: "Add the country of a public IPv4 address to each row with the StrikeQL iplocation command."
tags: [StrikeQL, Commands, iplocation]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# iplocation

`iplocation` looks up a public IPv4 address in the Indexer's location database, and adds three country columns to each row.

## Syntax

{% code title="Syntax | the iplocation command" %}
```strikeql
| iplocation <field> [prefix=<text>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `<field>` | Yes | | One field that holds an IPv4 address |
| `prefix=` | No | None | Text to put before the name of each new column. Can appear once. |

## Output

| Column | Value |
| --- | --- |
| `<prefix>country_iso` | The ISO country code |
| `<prefix>country_a2` | The two-letter country code |
| `<prefix>country_name` | The country name |

A row whose value is not an IPv4 address, or whose address the database does not know, gets no values in these columns. Private addresses, such as `10.0.0.0/8`, are never in the database. The result depends on the location data the Indexer has when the query starts.

## Example

{% code title="Any Data View | the countries of two public addresses and a private one" %}
```strikeql
*
| makeresults
| eval address = mvappend("81.2.69.142", "216.160.83.56", "10.20.30.40")
| mvexpand address
| iplocation address prefix=geo_
| fields address, geo_country_a2, geo_country_name
```
{% endcode %}

## Next steps

* [Network and hash functions](../functions/network-and-hash.md)
* [lookup](lookup.md)
