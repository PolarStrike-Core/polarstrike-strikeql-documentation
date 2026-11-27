---
description: "Reuse saved StrikeQL fragments with backtick macro invocations, including the macros the shipped packs install."
tags: [StrikeQL, Syntax, Macros]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Macros

A macro is a named StrikeQL fragment. You invoke it between single backticks and the compiler replaces the invocation with the fragment before it parses the query. Packs install macros for their own data, and the Control Plane distributes every macro definition to the Indexers.

{% code title="Syntax" %}
```strikeql
`<name>`
`<name>(<argument>, <argument>, ...)`
```
{% endcode %}

{% code title="Windows Data View | the windows_auth_failures macro" %}
```strikeql
`windows_auth_failures` | stats count AS failures by actor.user.name, src_endpoint.ip | where failures >= 10
```
{% endcode %}

With the Windows pack installed on its default Index, `windows_auth_failures` expands to:

{% code title="Expansion of windows_auth_failures" %}
```strikeql
_index = "windows" AND winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
```
{% endcode %}

## Macros the packs ship

| Pack | Macros |
| --- | --- |
| Windows | `windows_admin_share_access`, `windows_app_control_blocks`, `windows_auth_failures`, `windows_defender_detections`, `windows_interactive_logons`, `windows_lolbins`, `windows_privileged_group`, `windows_process_start`, `windows_rdp_sessions`, `windows_service_installs`, `windows_sysmon` |
| Linux auditd | `auditd_account_changes`, `auditd_executions`, `auditd_login_failures`, `auditd_package_managers`, `auditd_persistence_writes`, `auditd_tamper`, `auditd_temp_exec` |
| Linux SSH authentication | `ssh_failed_logins`, `ssh_preauth_probes`, `ssh_private_source`, `ssh_service_accounts`, `ssh_successful_logins` |
| Cisco ASA firewall | `cisco_asa_admin_activity`, `cisco_asa_auth_failures`, `cisco_asa_connections`, `cisco_asa_denied`, `cisco_asa_failover`, `cisco_asa_suspicious_ports`, `cisco_asa_threats`, `cisco_asa_vpn` |

Macros combine with other clauses like any filter fragment:

{% code title="Windows Data View | LOLBin process starts" %}
```strikeql
`windows_process_start` AND `windows_lolbins`
| stats count AS starts, dc(device.hostname) AS hosts by process.file.path
| sort -starts
```
{% endcode %}

## Arguments

A definition declares an ordered list of argument names, and its template refers to each as `$name$`. A macro is identified by its name and its number of arguments, so a zero-argument macro and a one-argument macro can share a name. The macros the packs ship take no arguments.

## Expansion rules

* Comments are removed first, then macros expand. See [Comments](comments.md).
* Expansion repeats until no invocation is left, up to 16 passes, so a macro can use other macros.
* Backticks inside double-quoted strings, quoted identifiers and regular expressions are data, not invocations.
* An invocation that matches no definition, or matches a name with a different number of arguments, is error `SQL2008`.
* The expanded query must fit in 65,536 UTF-8 bytes (error `SQL1026`).
* A macro cannot add or change a `collect` or `outputlookup` stage (error `SQL1028`). Write the terminal write command yourself.

## Definition limits

| Limit | Value |
| --- | --- |
| Name length | 128 bytes |
| Arguments per macro | 32 |
| Template length | 4,096 bytes |
| Definitions per Indexer (default) | 1,024 (Indexer setting `query.macro_max_definitions`, at most 4,096) |
| Encoded size of all definitions (default) | 512 KiB (Indexer setting `query.macro_max_config_bytes`, at most 2 MiB) |

## Related

* [Comments](comments.md)
* [defpipe](../commands/defpipe.md)
* [let](../commands/let.md)
* [Limits](../limits.md)
