---
description: "Group time-adjacent events that share key fields into sessions with transaction, bounded by pause, span and boundary predicates."
tags: [StrikeQL, Commands, Correlation]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# transaction

`transaction` orders the rows by their primary time and groups events that share the `BY` key into sessions. A session grows while the next event arrives within `maxpause` of the previous one and within `maxspan` of the first one.

## Syntax

{% code title="Syntax" %}
```strikeql
| transaction BY <field> [, <field> ...] [maxspan=<span>] [maxpause=<span>] [startswith=[<predicate>]] [endswith=[<predicate>]]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `BY <fields>` | Yes, first | | Key fields. `BY` must come before every other operand (`SQL1012`). |
| `maxspan=` | No | `0` (unbounded) | Longest session from first to last event, as a span such as `30m` |
| `maxpause=` | No | `0` (unbounded) | Longest gap between consecutive events |
| `startswith=[...]` | No | | An expression in brackets. Only a matching event opens a session; earlier events for the key are ignored. |
| `endswith=[...]` | No | | An expression in brackets. A matching event closes its session, inclusively. |

Each option may appear once. Spans use `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`, or a bare number of seconds.

## Output

One row per session, in session start order, with only these columns:

| Column | Value |
| --- | --- |
| `BY` fields | The session key |
| `_time` | Start of the session (RFC 3339 UTC) |
| `duration` | Seconds from the first to the last event |
| `eventcount` | Number of events in the session |

Every input row needs a valid primary time. Execution profile: distributed when reducible.

## Examples

{% code title="Linux SSH authentication Data View | SSH sessions per user and source with a 30-minute idle limit" %}
```strikeql
ssh.event IN ("accepted", "session_opened", "session_closed")
| transaction BY actor.user.name, src_endpoint.ip maxpause=30m
| where duration > 3600
| sort -duration
```
{% endcode %}

{% code title="Windows Data View | from a failed logon burst to a success for one account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4624, 4625)
| transaction BY actor.user.name maxspan=10m startswith=[winlog.event_id = "4625"] endswith=[winlog.event_id = "4624"]
| where eventcount >= 10
```
{% endcode %}

## Related

* [sequence](sequence.md)
* [streamstats](streamstats.md)
* [Detections and hunting](../../guides/detections-and-hunting.md)
