---
description: "Detect an ordered chain of events per key with sequence, with a time window and a cancelling until predicate."
tags: [StrikeQL, Commands, Correlation, Detection]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# sequence

`sequence` detects ordered attack chains. For each key, it looks for events that match stage 1, then stage 2, and so on, in time order, within an optional window. Each completed chain emits one row and the key starts over.

## Syntax

{% code title="Syntax" %}
```strikeql
| sequence BY <field> [, <field> ...] [<stage 1 predicate>] THEN [<stage 2 predicate>] [THEN [...] ...] [UNTIL [<predicate>]] [WITHIN <span>]
```
{% endcode %}

## Arguments

| Argument | Required | Description |
| --- | --- | --- |
| `BY <fields>` | Yes, first | The key. With several fields, the whole chain must happen on the same combination, for example the same user on the same host. |
| `[<predicate>]` stages | Yes, at least two | Bracketed expressions joined by `THEN`. An empty stage is an error. |
| `UNTIL [<predicate>]` | No | An event that matches it cancels the key's chain in progress. It never counts as a stage. |
| `WITHIN <span>` | No | The whole chain must complete within this span from its first stage. An expired chain resets. Default: no limit. |

## Output

One row per completed chain:

| Column | Value |
| --- | --- |
| `BY` fields | The key |
| `_time` | Time of the first stage (RFC 3339 UTC) |
| `duration` | Seconds from the first to the last stage |
| `stages` | Number of stages in the chain |

Matching is greedy and single-pass per key. Execution profile: single execution owner.

## Examples

{% code title="Windows Data View | account created, then added to a privileged group, within an hour" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id IN (4720, 4728, 4732, 4756)
| eval account_sid = coalesce(winlog.event_data.MemberSid, winlog.event_data.TargetSid)
| sequence BY account_sid [winlog.event_id = "4720"] THEN [in(winlog.event_id, "4728", "4732", "4756")] WITHIN 1h
```
{% endcode %}

{% code title="Linux SSH authentication Data View | failures, then a success, unless the source is blocked first" %}
```strikeql
ssh.event IN ("failed", "accepted", "policy_denied")
| sequence BY src_endpoint.ip, actor.user.name [ssh.event = "failed"] THEN [ssh.event = "failed"] THEN [ssh.event = "accepted"] UNTIL [ssh.event = "policy_denied"] WITHIN 10m
```
{% endcode %}

## Related

* [transaction](transaction.md)
* [Detections and hunting](../../guides/detections-and-hunting.md)
* [Expressions](../syntax/expressions.md)
