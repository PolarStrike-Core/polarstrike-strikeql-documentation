---
description: "Keep the first or last N rows of the current result with head, its alias limit, and tail."
tags: [StrikeQL, Commands, Shaping]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# head and tail

`head` keeps the first N rows and `tail` keeps the last N rows, in the current order. `limit` is an alias of `head`.

## Syntax

{% code title="Syntax" %}
```strikeql
| head <n>
| tail <n>
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `<n>` | Yes | Exactly one non-negative integer. Anything else is error `SQL1012`. |

## Behavior

* Both depend on the order of their input. Put `sort` before them for a defined result.
* Execution profile: global coordinator stage. Order requirement: input order.

## Examples

{% code title="Windows Data View | ten accounts with the most failed logons" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| stats count AS failures by actor.user.name
| sort -failures
| head 10
```
{% endcode %}

{% code title="Alerts Data View | the 50 most recent alerts (from Atlas Essentials)" %}
```strikeql
data_stream = "polarstrike.detection.alerts"
| sort -_ingest_at
| head 50
| fields _ingest_at, _severity, rule.name, title, summary, risk.score
```
{% endcode %}

{% code title="Linux auditd Data View | the oldest five logins in the window" %}
```strikeql
audit.type = "USER_LOGIN" | sort -@timestamp | tail 5
```
{% endcode %}

## Related

* [sort](sort.md)
* [dedup](dedup.md)
