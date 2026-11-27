---
description: "Name the Indexes a query reads with the from source head and its alias search."
tags: [StrikeQL, Commands, Sources]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# from and search

`from` names the Indexes a query reads, at the start of stage 0. `search` is an alias with the same behavior. The source head narrows the scope that the Data View or the product already sent; it cannot widen it.

## Syntax

{% code title="Syntax" %}
```strikeql
from index=<name> [, index=<name> ...] [view=<name> ...] [earliest=<time>] [latest=<time>] [<filter>]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `index=<name>` | No, repeatable | A concrete Index name. Each name must be inside the request scope (`SQL4006`) and must be a valid Index name, not a pattern (`SQL2006`). |
| `view=<name>` | No, repeatable | A Data View name. The Control Plane replaces it with the Data View's Indexes before execution. |
| `earliest=`, `latest=` | No | Time bounds. See [Time ranges](../syntax/time-ranges.md). |
| `<filter>` | No | The stage 0 filter. Empty means every record. |

Selectors are separated by spaces or commas. A selector may appear only once. The filter starts at the first argument that is not an `index=` or `view=` selector.

## Rules

* Version 2 only. In version 1, `from index=windows` is not a source head.
* Legal only as the first stage of a query or of a subsearch (`SQL1017` elsewhere).
* Execution profile: distributed source. Order: establishes the input order.

## Examples

{% code title="Everything Data View | Windows Security events only" %}
```strikeql
from index=windows winlog.channel = "Security" AND winlog.event_id IN (4624, 4625)
| stats count by winlog.event_id
```
{% endcode %}

{% code title="Everything Data View | two pack Indexes with their own time bound" %}
```strikeql
search index=linux_auth, index=linux_sudo earliest=now-24h *
| stats count by _index, device.hostname
| sort -count
```
{% endcode %}

{% code title="Everything Data View | source head in an append subsearch" %}
```strikeql
from index=linux_auth ssh.event = "accepted"
| stats count AS ssh_logons by actor.user.name
| append [ from index=windows winlog.channel = "Security" AND winlog.event_id = 4624 AND logon_type_id = 10 | stats count AS rdp_logons by actor.user.name ]
```
{% endcode %}

## Related

* [Sources](../syntax/sources.md)
* [Time ranges](../syntax/time-ranges.md)
* [retrieve](retrieve.md)
