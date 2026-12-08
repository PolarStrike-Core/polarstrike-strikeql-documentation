---
description: "Group related events into sessions with the StrikeQL transaction command."
tags: [StrikeQL, Commands, transaction]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# transaction

`transaction` puts the rows in time order and groups the events that share the `BY` key into sessions. A session grows while the next event comes within `maxpause` of the one before, and within `maxspan` of the first one.

## Syntax

{% code title="Syntax | the transaction command" %}
```strikeql
| transaction BY <field> [, <field> ...] [maxspan=<span>] [maxpause=<span>] [startswith=[<condition>]] [endswith=[<condition>]]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `BY <fields>` | Yes, first | | The key fields. `BY` must come before every other option. |
| `maxspan=` | No | `0`, no limit | The longest a session can last from first to last event, such as `30m` |
| `maxpause=` | No | `0`, no limit | The longest gap between two events in a row |
| `startswith=[...]` | No | | A condition in square brackets. Only an event that matches it opens a session. Events of the key before it are left out. |
| `endswith=[...]` | No | | A condition in square brackets. An event that matches it closes its session, and is part of it. |

Each option can appear once. Spans use `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`, or a number of seconds.

## Output

One row for each session, in the order the sessions started, with only these columns:

| Column | Value |
| --- | --- |
| The `BY` fields | The key of the session |
| `_time` | When the session started, in UTC |
| `duration` | Seconds from the first event to the last |
| `eventcount` | How many events the session has |

Every row needs a valid time.

## Examples

{% code title="Windows Data View | PowerShell engine sessions per host, from start to stop" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id IN (400, 403)
| transaction BY device.hostname maxspan=8h startswith=[winlog.event_id = "400"] endswith=[winlog.event_id = "403"]
| eval session_length = tostring(duration, "duration")
| sort -duration
| fields _time, device.hostname, eventcount, session_length
```
{% endcode %}

{% code title="Windows Data View | bursts of service changes with less than a minute between them" %}
```strikeql
winlog.channel = "System" AND winlog.event_id IN (7036, 7040)
| transaction BY device.hostname maxpause=1m
| where eventcount >= 10
| sort -eventcount
```
{% endcode %}

## Next steps

* [sequence](sequence.md)
* [streamstats](streamstats.md)
* [Write Detection Rule and hunting queries](../../guides/detections-and-hunting.md)
