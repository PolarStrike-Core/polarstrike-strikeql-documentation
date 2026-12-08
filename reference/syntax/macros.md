---
description: "Reuse saved StrikeQL fragments with backtick macros, including the macros that Atlas Essentials and the Windows pack install."
tags: [StrikeQL, Syntax, Macros]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Macros

A macro is a named piece of StrikeQL. You write its name between single backticks, and the name is replaced with the piece before the query runs. Packs install macros for their own data, and every Indexer receives every macro, so a macro works in every Atlas query.

{% code title="Syntax | a macro, with or without arguments" %}
```strikeql
`<name>`
`<name>(<argument>, <argument>, ...)`
```
{% endcode %}

{% code title="Metrics Data View | the atlas_node_metrics macro" %}
```strikeql
`atlas_node_metrics`
| timechart span=15m max(host.memory_percent) by instance
```
{% endcode %}

`atlas_node_metrics` stands for this filter:

{% code title="All data | what atlas_node_metrics expands to" %}
```strikeql
_index = "metrics" AND data_stream = "polarstrike.node.metrics"
```
{% endcode %}

## Macros that packs install

| Pack | Macros |
| --- | --- |
| Atlas Essentials | `atlas_failed_rule_executions`, `atlas_first_operator_acknowledgements`, `atlas_indexer_metrics`, `atlas_node_metrics` |
| Windows | `windows_admin_share_access`, `windows_app_control_blocks`, `windows_auth_failures`, `windows_defender_detections`, `windows_interactive_logons`, `windows_lolbins`, `windows_privileged_group`, `windows_process_start`, `windows_rdp_sessions`, `windows_service_installs`, `windows_sysmon(id)` |

Other packs install their own macros. A pack macro reads the Index that the pack was installed with: when you keep the default, `windows_auth_failures` starts with `_index = "windows"`.

Most macros are filters, so you can combine them with other clauses:

{% code title="Metrics Data View | a macro combined with a clause" %}
```strikeql
`atlas_indexer_metrics` AND _exists_:host.disk_bytes
| stats latest(host.disk_bytes) AS used_bytes by instance
```
{% endcode %}

One Windows macro is more than a filter: `windows_rdp_sessions` also contains `rex` stages that pull the session user, address and ID out of the original event. Put such a macro first and continue with `|`.

## Arguments

A macro can declare arguments. Its text refers to each one as `$name$`, and you give the values in parentheses, in order. `windows_sysmon` takes one argument, the Sysmon event ID:

{% code title="Windows Data View | the windows_sysmon macro with an argument" %}
```strikeql
`windows_sysmon(3)`
| stats count by device.hostname
```
{% endcode %}

`windows_sysmon(3)` expands to `_index = "windows" AND winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 3`. It returns records only from hosts that send Sysmon events.

A macro is known by its name and its number of arguments, so a macro without arguments and a macro with one argument can share a name. All other macros that Atlas Essentials and the Windows pack install take no arguments.

## How macros expand

* Comments are removed first, then macros expand. See [Comments](comments.md).
* Expansion repeats until no macro is left, up to 16 rounds, so a macro can use other macros.
* Backticks inside double-quoted values, quoted field names and regular expressions are part of the value, not a macro.
* The expanded query must fit in 65,536 bytes.
* A macro cannot add or change a `collect` or `outputlookup` stage. Write such a stage yourself.

## Limits

| Limit | Value |
| --- | --- |
| Name length | 128 bytes |
| Arguments per macro | 32 |
| Macro text | 4,096 bytes |
| Macros per Indexer | 1,024 by default, at most 4,096 |
| Size of all macros together | 512 KiB by default, at most 2 MiB |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A message that the macro is undefined, or has a different number of arguments | The name is misspelled, the pack is not installed, or the argument count does not match | Check the name and the arguments: `windows_sysmon(3)` takes one, `windows_auth_failures` takes none |
| A message that a macro cannot add a write stage | The macro text contains `collect` or `outputlookup` | Write the write stage in the query itself |
| The query is refused as too long after expansion | The macros expand to more than 65,536 bytes | Use fewer or shorter macros |

## Next steps

* [Comments](comments.md)
* [defpipe](../commands/defpipe.md)
* [let](../commands/let.md)
* [Limits](../limits.md)
