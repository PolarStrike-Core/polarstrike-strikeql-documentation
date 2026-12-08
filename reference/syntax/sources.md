---
description: "Choose which Indexes a StrikeQL query reads, with Data Views, the from and search source head, and _index filters."
tags: [StrikeQL, Syntax, Data View, Index]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Sources

A query reads records from Indexes. An **Index** is a named store on the Indexers, such as `windows` or `metrics`. A **Data View** is a saved selection of Indexes; the product sends the Indexes of the selected Data View with the query. Three things decide what a query reads.

| What | Example | Effect |
| --- | --- | --- |
| Data View | **Windows** selected in **Discover** | The Indexes the query may read |
| `from` or `search` at the start of the filter | `from index=windows` | Narrows the query to the named Indexes |
| `_index` in the filter | `_index = "windows"` | Keeps the records of one Index, record by record |

## Data Views that Atlas ships

| Data View | Indexes | What it holds |
| --- | --- | --- |
| **Main** | `main` | Records that a collector sends without a pack Index |
| **Internal Telemetry** | `internal` | Logs and query activity of the PolarStrike components |
| **Metrics** | `metrics` | Health samples from Nodes and Indexers |
| **Audit** | `audit` | The audit trail of actions in the Consoles |
| **Alerts** | `alerts` | Alerts that Detection Rules raised |
| **Security** | `security` | Security Events |
| **Everything** | `*` | Every Index you are allowed to read |

Each pack adds its own Data View for its Index. The Windows pack adds **Windows** for the `windows` Index, for example. An installation can give a pack Index another name, so check the Data View list in **Discover**.

## The from and search source head

`from` names the Indexes of the query at the start of the filter. `search` means the same.

{% code title="Syntax | the from and search source head" %}
```strikeql
from index=<name> [index=<name> ...] [view=<name> ...] [earliest=<time>] [latest=<time>] [<filter>]
```
{% endcode %}

* Separate the parts with spaces or commas. After a comma, only another `index=` or `view=` may follow.
* You may put a name in single or double quotes; the quotes are removed.
* Each part may appear once.
* An `index=` name must be the exact name of an Index, not a pattern.
* Every `index=` name must be inside the Data View that the product sent. A name outside it is refused; it is never dropped quietly.
* `view=` names a Data View, and the Control Plane turns it into Indexes before the query runs. In **Discover**, select the Data View instead of writing `view=`.
* `from` works only at the start of a query or of a subsearch.

{% code title="Everything Data View | read only the windows and metrics Indexes" %}
```strikeql
from index=windows, index=metrics earliest=now-4h *
| stats count by _index
```
{% endcode %}

{% code title="Everything Data View | a source head inside a subsearch" %}
```strikeql
from index=windows *
| stats count AS records by _index
| append [
    from index=metrics *
    | stats count AS records by _index
  ]
```
{% endcode %}

## The _index field

After the source is chosen, `_index` is an ordinary field. Use it to split or filter results by Index.

{% code title="Everything Data View | records per Index and severity" %}
```strikeql
*
| stats count by _index, _severity
| sort -count
```
{% endcode %}

{% hint style="info" %}
`index=windows` written later in the filter, without `from` in front of it, compares a document field named `index`. It does not choose a source. Use `_index = "windows"` to filter on the Index.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that the Index is outside the request scope | `from index=` names an Index that the selected Data View does not include, or that your role cannot read | Select a Data View that includes it, such as **Everything**, or ask for access |
| Data View source selection requires Control Plane resolution | `from view=` reached the Indexers without being turned into Indexes | Select the Data View in the product instead of writing `view=` |
| A message that the source head is not allowed here | `from` stands after the first `\|` | Move `from` to the start of the query or of the subsearch |

## Next steps

* [Fields](../fields.md)
* [Time ranges](time-ranges.md)
* [from and search](../commands/from.md)
* [StrikeQL across products](../../products.md)
