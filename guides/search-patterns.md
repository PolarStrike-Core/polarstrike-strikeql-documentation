---
description: "Write the StrikeQL filters analysts use every day: event IDs, accounts, addresses, wildcards, regular expressions, IN lists and noise exclusions, on metadata and document fields."
tags: [StrikeQL, Search, Filters]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Filter records with search patterns

The filter is the part of a query before the first `|`. It decides which records the Indexers read, so a precise filter returns the right records and keeps the query fast. This page shows the filter patterns the shipped packs use, with fields from the Windows, Linux auditd, Cisco ASA, BIND DNS and ISC DHCP packs.

## Before you begin

* Access to Atlas **Discover** and the `discover:read` permission. See the [Atlas documentation](/docs/atlas) and the [Platform documentation](/docs/platform).
* At least one pack installed and receiving data. The examples name the pack and its Data View. See the [Atlas documentation](/docs/atlas) for packs.
* Read [Run your first query](getting-started.md) if you have not run a query in **Discover** yet.

## Metadata fields and document fields

Every record has two parts:

* The **envelope**: what the Indexer records about the record. You reach it through metadata fields, whose names start with `_` or `@`, such as `@timestamp`, `_index`, `_message`, `_severity`, `_source_id` and `_node_id`.
* The **document**: the fields the pack parsed from the event, such as `winlog.event_id`, `actor.user.name` and `src_endpoint.ip`. Dots separate the levels of a path.

{% code title="Windows Data View | a metadata field and a document field" %}
```strikeql
_index = "windows" AND winlog.channel = "Security"
```
{% endcode %}

The **Windows** Data View already limits the search to the `windows` Index, so `_index = "windows"` changes nothing there. It matters when you search **All PolarStrike Data**, and in Detection Rules: the Windows pack installs each rule query with `_index = "windows" AND ...` when you keep the default Index. See [Fields](../reference/fields.md) for every metadata field.

## Choose the operator

| Pattern | Meaning | Example |
| --- | --- | --- |
| `field = value` | Whole value equals; text ignores case | `winlog.channel = "Security"` |
| `field:value` | Text contains the value; numbers match exactly | `process.cmd_line:"-encodedcommand"` |
| `field IN (a, b)` | Any of the listed values | `winlog.event_id IN (4625, 4771)` |
| `field ENDSWITH "x"` | Text ends with the value; also `STARTSWITH`, `CONTAINS` | `process.file.path ENDSWITH "\\powershell.exe"` |
| `field =~ /pattern/i` | Regular expression; `i` ignores case | `winlog.event_data.ScriptBlockText =~ /downloadstring/i` |
| `field >= n`, `field:[a TO b]` | Number or time range | `logon_type_id:[2 TO 11]` |
| `field:*` | The field exists | `winlog.event_data.TicketEncryptionType:*` |
| `field:10.0.0.0/8` | Address in a CIDR block | `src_endpoint.ip:10.0.0.0/8` |
| `NOT`, `AND`, `OR`, `( )` | Boolean logic | `NOT actor.user.name = "*$"` |
| A bare word | Free text across the message and every field | `failed` |

See [Operators](../reference/syntax/operators.md) and [Values and quoting](../reference/syntax/values-and-quoting.md) for the full rules.

## Match event IDs and channels

Windows event IDs repeat across channels: event `1` is a process start in Sysmon and a time change in System. Pair every event ID with its channel, as the Windows pack does.

{% code title="Windows Data View | process starts from Security auditing or Sysmon" %}
```strikeql
(winlog.channel = "Security" AND winlog.event_id = 4688)
  OR (winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1)
```
{% endcode %}

The result lists process creation records from both sources. Both carry the normalized fields `process.file.path`, `process.cmd_line` and `process.parent_process.file.path`, so later clauses work on either.

{% code title="Windows Data View | Microsoft Defender malware detections" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Defender/Operational" AND winlog.event_id IN (1006, 1015, 1116)
```
{% endcode %}

## Match accounts

{% code title="Windows Data View | failed logons for the built-in Administrator account" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625 AND actor.user.name = "Administrator"
```
{% endcode %}

`=` ignores case, so this also matches `administrator`. To leave out the system accounts that every Windows host uses, match their well-known security identifiers:

{% code title="Windows Data View | special-privilege logons by people" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4672
  AND NOT winlog.event_data.SubjectUserSid IN ("S-1-5-18", "S-1-5-19", "S-1-5-20")
```
{% endcode %}

`S-1-5-18`, `S-1-5-19` and `S-1-5-20` are Local System, Local Service and Network Service.

## Match addresses

Use a CIDR block after `:` to match a range of IPv4 addresses. Quote an IPv6 block: `src_endpoint.ip:"2001:db8::/32"`.

{% code title="Windows Data View | failed logons from outside the private address ranges" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
  AND NOT src_endpoint.ip:10.0.0.0/8 AND NOT src_endpoint.ip:172.16.0.0/12
  AND NOT src_endpoint.ip:192.168.0.0/16
  AND NOT src_endpoint.ip IN ("-", "127.0.0.1", "::1")
```
{% endcode %}

Windows writes `-` when a logon has no network source, so the last clause removes local logons as well as loopback addresses.

## Use wildcards

`*` matches any run of characters and `?` matches one character, inside any quoted value used with `=`, `:` or `IN`. The pattern covers the whole value and ignores case.

{% code title="Windows Data View | PowerShell started with an encoded command" %}
```strikeql
((winlog.channel = "Security" AND winlog.event_id = 4688)
  OR (winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1))
  AND process.file.path IN ("*\\powershell.exe", "*\\pwsh.exe")
  AND process.cmd_line IN ("* -enc *", "*-encodedcommand*")
```
{% endcode %}

{% hint style="warning" %}
A wildcard has no escape. A value that contains `*` or `?` is always a pattern. A backslash starts an escape sequence in a quoted value, so write a Windows path separator as `\\`. A single `\` before a letter is error `SQL1007`.
{% endhint %}

## Use regular expressions

A regular expression matches anywhere in the value unless you anchor it with `^` and `$`. Unlike `=`, it is case-sensitive unless you add the `i` flag.

{% code title="Windows Data View | script blocks that decode or download code" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
  AND winlog.event_data.ScriptBlockText =~ /frombase64string|downloadstring/i
```
{% endcode %}

The Windows pack matches script content with wildcard lists instead, such as `winlog.event_data.ScriptBlockText IN ("*DownloadString*", "*Net.WebClient*")`. Both forms work in a filter.

## Exclude noise

Exclusions keep results and alerts readable. These are the exclusions the Windows pack applies:

{% code title="Windows Data View | RC4 service tickets, without machine and krbtgt accounts" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4769
  AND winlog.event_data.TicketEncryptionType = "0x17"
  AND NOT service.name = "*$" AND NOT service.name = "krbtgt"
```
{% endcode %}

* `NOT field = "*$"` removes computer accounts.
* `NOT field IN ("-", "127.0.0.1", "::1")` removes local and loopback sources.
* `NOT logon_type_id IN (0, 5)` removes system and service logons.

## Search other sources

{% tabs %}
{% tab title="Linux auditd" %}
{% code title="Linux auditd Data View | network tools started on Linux hosts" %}
```strikeql
audit.type = "EXECVE" AND process.name IN ("nc", "ncat", "socat", "nmap")
```
{% endcode %}
{% endtab %}
{% tab title="Cisco ASA" %}
{% code title="Cisco ASA firewall Data View | denied and dropped traffic" %}
```strikeql
log_type = "traffic" AND disposition IN ("denied", "dropped")
```
{% endcode %}
{% endtab %}
{% tab title="BIND DNS" %}
{% code title="BIND DNS Data View | lookups that returned NXDOMAIN" %}
```strikeql
dns.event = "query_failed" AND dns.rcode = "NXDOMAIN"
```
{% endcode %}
{% endtab %}
{% tab title="ISC DHCP" %}
{% code title="ISC DHCP server Data View | DHCP discover messages" %}
```strikeql
dhcp.event = "discover"
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Use free text sparingly

A bare word such as `failed` searches `_message`, `_severity` and every document field, and ignores case. It reads more fields than any other clause. Use it to explore, then replace it with a field clause once you know which field holds the value. See [Keep queries fast](performance.md).

## Bound time in the query

The time picker sets the window. `earliest=` and `latest=` at the start of the query narrow it further. The query runs over the overlap of both windows.

{% code title="Windows Data View | account lockouts in the last 4 hours" %}
```strikeql
earliest=now-4h winlog.channel = "Security" AND winlog.event_id = 4740
```
{% endcode %}

Write relative times from `now`, such as `now-4h` or `now/d` for the start of today. `earliest=-4h` is error `SQL1010`.

## Next steps

* [Build tables and charts with pipelines](pipelines-in-practice.md)
* [Write Detection Rule and hunting queries](detections-and-hunting.md)
* [Search syntax](../reference/syntax/search.md)
* [Fields](../reference/fields.md)
