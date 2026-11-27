---
description: "Set the time window of a StrikeQL query with the time picker, earliest= and latest=, and date math, and filter on time fields."
tags: [StrikeQL, Syntax, Time]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Time ranges

Every query runs over a time window. The window applies to the primary time field of each Index, which the Index model declares.

| Index | Model | Primary time field |
| --- | --- | --- |
| Atlas Indexes: `main`, `internal`, `metrics`, `audit`, `alerts`, `security`, every pack Index such as `windows` or `auditd`, and the Forecast Indexes | `telemetry` | `@timestamp`: the event time of the record |
| Any other Index without a model binding | `document` | `_ingest_at`: the time the Indexer accepted the record |

## Sources of the time window

| Source | Example | Notes |
| --- | --- | --- |
| The product's time picker or the API request | Last 24 hours in **Discover** | Sent with the query as `from` and `to` |
| `earliest=` and `latest=` at the start of stage 0 | `earliest=now-30m latest=now` | Written before the filter, after an optional `from` head |

When both are present, the effective window is their intersection: the later of the two start times and the earlier of the two end times. A window whose start is after its end is error `SQL1010`.

{% code title="Windows Data View | last 30 minutes of failed logons, whatever the picker says" %}
```strikeql
earliest=now-30m latest=now winlog.channel = "Security" AND winlog.event_id = 4625
```
{% endcode %}

{% code title="Linux auditd Data View | yesterday, midnight to midnight UTC" %}
```strikeql
from index=auditd earliest=now-1d/d latest=now/d audit.type = "USER_LOGIN" AND disposition = "failure"
```
{% endcode %}

{% hint style="info" %}
`earliest` and `latest` at the start of stage 0 are time keywords, never field names. Each may appear once. To filter on a document field that is literally named `earliest`, quote it: `'earliest':value`.
{% endhint %}

## Time expressions

| Form | Example | Meaning |
| --- | --- | --- |
| `now` | `now` | The query's captured evaluation time |
| `now` with offsets | `now-15m`, `now-7d`, `now+1h` | Add or subtract whole units |
| `now` with rounding | `now/d`, `now-1d/d`, `now/w` | Round down to the start of the unit |
| RFC 3339 | `2026-11-17T08:00:00Z`, `2026-11-17T09:00:00+01:00` | Absolute instant |
| Date | `2026-11-17` | Midnight UTC |
| Local date and time | `2026-11-17T08:00`, `2026-11-17T08:00:00` | Read as UTC |
| Anchor with math | `2026-11-17T00:00:00Z\|\|+1d` | An absolute anchor, `\|\|`, then offsets and rounding |

Units: `s` seconds, `m` minutes, `h` or `H` hours, `d` days, `w` weeks, `M` months, `y` years. Month and year offsets follow the calendar. Rounding to `w` goes back to Monday 00:00 UTC. Expressions longer than 512 bytes, unknown units and offsets that overflow the calendar are error `SQL1010`; an invalid expression never falls back to a default window.

## Filtering on time fields

Compare a timestamp field with an RFC 3339 literal or with signed Unix epoch seconds. Quote an RFC 3339 literal in the filter grammar because it contains `:`.

{% code title="Windows Data View | Security events in a one-hour window" %}
```strikeql
winlog.channel = "Security" AND @timestamp:["2026-11-17T08:00:00Z" TO "2026-11-17T09:00:00Z"}
```
{% endcode %}

In expressions, timestamps support arithmetic with durations and with each other. See [Expressions](expressions.md#time-arithmetic) and [Time functions](../functions/time.md).

{% code title="Windows Data View | events older than six hours at query time" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4740
| where @timestamp < relative_time(now(), "-6h")
| fields @timestamp, device.hostname, actor.user.name
```
{% endcode %}

## Time buckets

`timechart` and `bin` bucket rows by a fixed span. A span is a positive number of seconds or a number with a fixed unit: `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`. Calendar units are not allowed in a span, because a month has no fixed length. See [timechart](../commands/timechart.md) and [bin](../commands/bin.md).

## Related

* [Sources](sources.md)
* [Time functions](../functions/time.md)
* [Fields](../fields.md)
* [timechart](../commands/timechart.md)
