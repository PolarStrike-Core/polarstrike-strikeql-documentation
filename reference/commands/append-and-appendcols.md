---
description: "Combine a subsearch with the current result: stack its rows with append, or attach its columns by row position with appendcols."
tags: [StrikeQL, Commands, Correlation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# append and appendcols

`append` adds the rows of a subsearch below the current rows. `appendcols` adds the columns of a subsearch next to the current columns, matching rows by position.

## Syntax

{% code title="Syntax" %}
```strikeql
| append [ <subsearch> ]
| appendcols [ <subsearch> ]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `[ <subsearch> ]` | Yes | A complete, non-empty query in brackets. No other text may appear before or after the brackets. |

## Behavior

| Command | Columns | Rows |
| --- | --- | --- |
| `append` | The union of both column sets; a cell a row does not have is null | Current rows, then subsearch rows |
| `appendcols` | Current columns, then subsearch columns; on a name conflict the current column wins | Row 1 of the subsearch joins row 1 of the result, and so on; extra subsearch rows extend the table |

Both follow the subsearch rules in [Pipelines](../syntax/pipelines.md#subsearches). `appendcols` depends on the order of both inputs, so sort both sides. Execution profile: single execution owner.

## Examples

{% code title="Everything Data View | failed authentications across SSH and Windows" %}
```strikeql
from index=linux_auth ssh.event = "failed"
| stats count AS failures by src_endpoint.ip
| eval origin = "ssh"
| append [ from index=windows winlog.channel = "Security" AND winlog.event_id = 4625 | stats count AS failures by src_endpoint.ip | eval origin = "windows" ]
| sort -failures
```
{% endcode %}

{% code title="Windows Data View | totals of failures and successes side by side" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| stats count AS failures
| appendcols [ winlog.channel = "Security" AND winlog.event_id = 4624 | stats count AS successes ]
| eval failure_ratio = round(failures / (failures + successes), 3)
```
{% endcode %}

## Related

* [join](join.md)
* [Pipelines](../syntax/pipelines.md)
* [from and search](from.md)
