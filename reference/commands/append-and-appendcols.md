---
description: "Add the rows of a subsearch with the StrikeQL append command, or its columns with appendcols."
tags: [StrikeQL, Commands, append, appendcols, Subsearch]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# append and appendcols

`append` adds the rows of a subsearch below the current rows. `appendcols` adds the columns of a subsearch next to the current columns, and matches rows by their position.

## Syntax

{% code title="Syntax | the append and appendcols commands" %}
```strikeql
| append [ <subsearch> ]
| appendcols [ <subsearch> ]
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `[ <subsearch> ]` | Yes | A whole query in square brackets, not empty. No other text can come before or after the brackets. |

## How it works

| Command | Columns | Rows |
| --- | --- | --- |
| `append` | The columns of both. A cell that a row does not have is empty. | The current rows, then the rows of the subsearch |
| `appendcols` | The current columns, then the columns of the subsearch. When both have a column with the same name, the current one wins. | Row 1 of the subsearch joins row 1 of the result, and so on. More subsearch rows make the table longer. |

Both follow the subsearch rules in [Pipelines](../syntax/pipelines.md#subsearches). `appendcols` depends on the order of both sides, so sort both.

## Examples

{% code title="Everything Data View | records per data_stream from two Indexes, in one table" %}
```strikeql
from index=metrics *
| stats count AS records by data_stream
| eval source_index = "metrics"
| append [
    from index=audit *
    | stats count AS records by data_stream
    | eval source_index = "audit"
  ]
| sort -records
```
{% endcode %}

{% code title="Windows Data View | System and Application totals side by side" %}
```strikeql
winlog.channel = "System"
| stats count AS system_events
| appendcols [
    winlog.channel = "Application"
    | stats count AS application_events
  ]
| eval system_share = round(system_events / (system_events + application_events), 3)
```
{% endcode %}

## Next steps

* [join](join.md)
* [Pipelines](../syntax/pipelines.md)
* [from and search](from.md)
