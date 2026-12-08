---
description: "Set the time window of a StrikeQL query with the time picker, earliest= and latest=, and relative times, and filter on time fields."
tags: [StrikeQL, Syntax, Time]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Time ranges

Every query runs over a time window. The window applies to the main time field of each Index.

| Index | Main time field |
| --- | --- |
| Atlas Indexes: `main`, `internal`, `metrics`, `audit`, `alerts`, `security`, every pack Index such as `windows`, and the Forecast Indexes | `@timestamp`: when the event happened |
| Any other Index | `_ingest_at`: when the Indexer accepted the record |

## Where the window comes from

| Source | Example | Notes |
| --- | --- | --- |
| The time picker of the product | **Last 24 hours** in **Discover** | Sent with the query. You do not write it in the query text. |
| `earliest=` and `latest=` at the start of the filter | `earliest=now-30m latest=now` | Written before the filter, after an optional `from` |

When both are set, the query reads only the time they share: the later of the two starts and the earlier of the two ends. A window whose start comes after its end is refused.

{% code title="Windows Data View | the last 30 minutes, whatever the time picker says" %}
```strikeql
earliest=now-30m latest=now winlog.channel = "Windows PowerShell"
```
{% endcode %}

{% code title="Everything Data View | yesterday, midnight to midnight UTC, on the windows Index" %}
```strikeql
from index=windows earliest=now-1d/d latest=now/d winlog.channel = "System"
| stats count by winlog.event_id
| sort -count
```
{% endcode %}

{% hint style="info" %}
At the start of the filter, `earliest` and `latest` are time keywords, never field names. Each may appear once. To filter on a document field that is really named `earliest`, put the name in single quotes: `'earliest':value`.
{% endhint %}

## Time expressions

| Form | Example | Meaning |
| --- | --- | --- |
| `now` | `now` | The moment the query was evaluated |
| `now` with offsets | `now-15m`, `now-7d`, `now+1h` | Add or subtract whole units |
| `now` with rounding | `now/d`, `now-1d/d`, `now/w` | Round down to the start of the unit |
| RFC 3339 | `2026-12-04T08:00:00Z`, `2026-12-04T09:00:00+01:00` | An exact moment |
| Date | `2026-12-04` | Midnight UTC |
| Date and time without a zone | `2026-12-04T08:00`, `2026-12-04T08:00:00` | Read as UTC |
| Fixed moment with math | `2026-12-04T00:00:00Z\|\|+1d` | A fixed moment, `\|\|`, then offsets and rounding |

Units: `s` seconds, `m` minutes, `h` or `H` hours, `d` days, `w` weeks, `M` months, `y` years. Month and year offsets follow the calendar. Rounding to `w` goes back to Monday 00:00 UTC.

Always start a relative time with `now`: `earliest=now-4h` works, `earliest=-4h` is refused. A time expression longer than 512 bytes, an unknown unit or an offset beyond the calendar is refused too. A query never falls back to a default window because its time expression was wrong.

## Filter on time fields

Compare a time field with an RFC 3339 time, or with a number of seconds since 1970-01-01 UTC. In the filter, put an RFC 3339 time in double quotes, because it contains `:`.

{% code title="Windows Data View | System events in one day" %}
```strikeql
winlog.channel = "System" AND @timestamp:["2026-12-04T00:00:00Z" TO "2026-12-05T00:00:00Z"}
```
{% endcode %}

In expressions you can add and subtract durations and times. See [Expressions](expressions.md#time-arithmetic) and [Time functions](../functions/time.md).

{% code title="Windows Data View | service start type changes older than six hours" %}
```strikeql
winlog.channel = "System" AND winlog.event_id = 7040
| where @timestamp < relative_time(now(), "-6h")
| fields @timestamp, device.hostname, winlog.event_data.param1, winlog.event_data.param2, winlog.event_data.param3
```
{% endcode %}

## Time buckets

`timechart` and `bin` group rows into fixed spans of time. A span is a positive number of seconds, or a number with a fixed unit: `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`. Months and years cannot be spans, because their length changes. See [timechart](../commands/timechart.md) and [bin](../commands/bin.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| invalid earliest time expression | A relative time without `now`, such as `earliest=-24h`, or an unknown unit | Start it with `now`: `earliest=now-24h` |
| A message that the window is empty | The start of the window comes after its end | Swap the times, or widen the time picker |
| The query returns nothing although data exists | The time picker and `earliest=` or `latest=` do not overlap | Widen the time picker so that it covers the times in the query |

## Next steps

* [Sources](sources.md)
* [Time functions](../functions/time.md)
* [Fields](../fields.md)
* [timechart](../commands/timechart.md)
