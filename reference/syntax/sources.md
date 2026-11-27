---
description: "Choose which Indexes a StrikeQL query reads, with Data Views, the from and search source head, and _index filters."
tags: [StrikeQL, Syntax, Data View, Index]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Sources

A query reads records from Indexes. An **Index** is a named store on the Indexers, such as `windows` or `main`. A **Data View** is a saved selection of Index patterns plus a time field; the product sends the Indexes of the selected Data View with the query. Three mechanisms narrow the source.

| Mechanism | Example | Effect |
| --- | --- | --- |
| Data View | **Windows** selected in **Discover** | The request scope: the Indexes the query may read |
| `from` or `search` source head | `from index=windows` | Narrows the request scope to the named Indexes |
| `_index` filter | `_index = "windows"` | A filter on the metadata field `_index`, evaluated per record |

## Data Views shipped with Atlas and packs

| Data View | Index patterns | Time field | Shipped by |
| --- | --- | --- | --- |
| **Main** | `main` | `@timestamp` | Atlas Essentials |
| **Internal Telemetry** | `internal` | `@timestamp` | Atlas Essentials |
| **Metrics** | `metrics` | `@timestamp` | Atlas Essentials |
| **Audit** | `audit` | `@timestamp` | Atlas Essentials |
| **Alerts** | `alerts` | `@timestamp` | Atlas Essentials |
| **Everything** | `*` | `@timestamp` | Atlas Essentials |
| **Windows** | `windows` | `@timestamp` | Windows pack |
| **Linux auditd** | `auditd` | `@timestamp` | Linux auditd pack |
| **Linux SSH authentication** | `linux_auth` | `@timestamp` | Linux SSH authentication pack |
| **Linux sudo** | `linux_sudo` | `@timestamp` | Linux sudo pack |
| **Cisco ASA firewall** | `cisco_asa` | `@timestamp` | Cisco ASA firewall pack |

The pack Index names in this table are the defaults of each pack's **Destination index** parameter. An installation can choose another name.

## The from and search source head

`from` names the Indexes of the query at the start of stage 0. `search` is an alias. The source head exists only in StrikeQL version 2.

{% code title="Syntax" %}
```strikeql
from index=<name> [index=<name> ...] [view=<name> ...] [earliest=<time>] [latest=<time>] [<filter>]
```
{% endcode %}

* Separate selectors with spaces or commas. After a comma, only another `index=` or `view=` selector may follow (error `SQL1012`).
* Quote a name in single or double quotes if you prefer; the quotes are removed.
* Each selector may appear once (error `SQL2003`).
* An `index=` name must be a concrete Index name, not a pattern (error `SQL2006`).
* Every `index=` name must be inside the request scope that the Data View or the product sent. A name outside it is error `SQL4006`; the Indexer never drops it silently.
* `view=` names a Data View. The Control Plane resolves it to Indexes before the Indexers run the query. A `view=` selector that reaches an Indexer unresolved is error `SQL2010`.
* `from` is legal only as the first stage of a query or subsearch. Anywhere else it is error `SQL1017`.

{% code title="Everything Data View | read only the Windows and auditd Indexes" %}
```strikeql
from index=windows, index=auditd earliest=now-4h * | stats count by _index
```
{% endcode %}

{% code title="Everything Data View | source head inside a subsearch" %}
```strikeql
from index=linux_auth ssh.event = "failed"
| stats count AS failures by src_endpoint.ip
| append [ from index=windows winlog.channel = "Security" AND winlog.event_id = 4625 | stats count AS failures by src_endpoint.ip ]
| stats sum(failures) AS failures by src_endpoint.ip
| sort -failures
```
{% endcode %}

## The _index field

Later in a query, `_index` is an ordinary metadata field. Use it to split or filter results by Index.

{% code title="Everything Data View | records per Index and severity" %}
```strikeql
* | stats count by _index, _severity | sort -count
```
{% endcode %}

{% hint style="info" %}
In StrikeQL version 2, `index=windows` written later in stage 0, without a leading `from`, is a field comparison on a document field named `index`, not a source selector. Use `_index = "windows"` to filter on the Index.
{% endhint %}

## Related

* [Fields](../fields.md)
* [Time ranges](time-ranges.md)
* [from and search](../commands/from.md)
* [StrikeQL across products](../../products.md)
