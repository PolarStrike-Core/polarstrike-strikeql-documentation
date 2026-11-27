---
description: "Look up every StrikeQL filter operator, its syntax and its exact matching rule."
tags: [StrikeQL, Syntax, Operators]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Operators

Filter operators compare one field with one value, a range, a list, a pattern or another query. Every operator on this page works in stage 0 and in any filter-only editor, such as an Indexer Policy security filter or a dashboard panel filter. Expressions in `eval` and `where` use the operators on the [Expressions](expressions.md) page instead.

## Operator table

| Operator | Syntax | Matches when | Notes |
| --- | --- | --- | --- |
| Field match | `field:value` | Text contains `value` (case-insensitive); numbers are equal by value; a value with `*` or `?` is an anchored wildcard pattern | See [Search](search.md#field-match-with-a-colon) |
| Exact | `field = value`, `field == value` | The whole value is equal (case-insensitive); numbers by value; `*` and `?` are wildcards | |
| Not equal | `field != value`, `field <> value` | The value is not equal, or the field is missing | Same as `NOT field = value` |
| Comparison | `field >= v`, `field <= v`, `field > v`, `field < v` | Numeric, duration or timestamp order | `v` must be a finite number or an RFC 3339 timestamp, otherwise error `SQL1021`. Non-numeric stored text never matches. |
| Range | `field:[a TO b]`, `field:{a TO b}`, `field:[a TO b}`, `field:{a TO b]` | `a` and `b` bound the value | `[` and `]` are inclusive, `{` and `}` are exclusive, `*` is an open bound |
| Between | `field BETWEEN a AND b` | `a <= value <= b` | Inclusive synonym for `field:[a TO b]` |
| List | `field IN (v1, v2, ...)` | The value equals any list item | Case-insensitive, numbers by value, each item may be a wildcard pattern; an empty list is error `SQL1018` |
| Subsearch membership | `field IN [ <query> ]` | The value is one of the values the subsearch returns | See [Membership from a subsearch](#membership-from-a-subsearch) |
| Lookup membership | `field IN lookup("table")`, `field IN lookup("table", "column")` | The value is a key, or a value of the named column, of a lookup table | See [Membership from a lookup](#membership-from-a-lookup) |
| LIKE | `field LIKE "pattern"` | SQL pattern: `%` is any run of characters, `_` is one character | Anchored at both ends, case-insensitive |
| Affix | `field STARTSWITH "x"`, `field ENDSWITH "x"`, `field CONTAINS "x"` | Literal prefix, suffix or substring | Case-insensitive; `*` and `?` are ordinary characters here |
| Regex | `field =~ /pattern/flags` | The regular expression matches | Case-sensitive unless the `i` flag is set; see [Regular expressions](#regular-expressions) |
| Regex not | `field !~ /pattern/flags` | The regular expression does not match | Same as `NOT field =~ /pattern/` |
| CIDR | `field:203.0.113.0/24`, `field:"2001:db8::/32"` | The IP address is inside the block | Quote IPv6 blocks because they contain `:`. A malformed block such as `10.0.0.0/33` is error `SQL1011`. |
| Exists | `_exists_:field`, `field:*` | The field is present | |

## Comparison and ranges

{% code title="Windows Data View | logon types 2, 10 and 11 by range and list" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND logon_type_id IN (2, 10, 11)
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | high destination ports" %}
```strikeql
log_type = "traffic" AND dst_endpoint.port:[1024 TO 65535] AND disposition IN ("denied", "dropped")
```
{% endcode %}

{% code title="Cisco ASA firewall Data View | large teardown records" %}
```strikeql
asa.message_id IN (302014, 302016) AND traffic.bytes >= 10000000
```
{% endcode %}

A timestamp literal must be quoted when it contains `:`:

{% code title="Windows Data View | events after a fixed instant" %}
```strikeql
winlog.channel = "Security" AND @timestamp >= "2026-11-17T08:00:00Z"
```
{% endcode %}

## LIKE and affix operators

{% code title="Windows Data View | processes started from a user profile" %}
```strikeql
winlog.channel = "Microsoft-Windows-Sysmon/Operational" AND winlog.event_id = 1 AND process.file.path LIKE "C:\\Users\\%\\AppData\\%"
```

A backslash inside a double-quoted filter value is an escape character, so a Windows path needs `\\` for each `\`. Unquoted values have no escapes: `process.file.path:*\powershell.exe` is valid as written.
{% endcode %}

{% code title="Linux sudo Data View | commands run from /tmp" %}
```strikeql
sudo.event = "elevate" AND process.cmd_line STARTSWITH "/tmp/"
```
{% endcode %}

## Regular expressions

The pattern follows `=~` or `!~`. Write it between slashes, as a double-quoted string or as one unquoted word.

* Flags after the closing slash: `i` (case-insensitive), `m` (multi-line `^` and `$`), `s` (`.` matches a newline). Each flag may appear once. Any other letter is error `SQL1012`.
* Inside slashes, `\/` is a literal slash. Every other escape goes to the regex engine unchanged.
* The pattern is compiled when the query is compiled. An invalid pattern is error `SQL1012`, never a silent no-match.

{% code title="Windows Data View | encoded PowerShell, any case" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104 AND winlog.event_data.ScriptBlockText =~ /frombase64string|downloadstring/i
```
{% endcode %}

{% code title="Linux auditd Data View | executions outside system directories" %}
```strikeql
audit.type = "SYSCALL" AND audit.syscall_name = "execve" AND process.file.path !~ /^\/(usr\/)?s?bin\//
```
{% endcode %}

## Membership from a subsearch

`field IN [ <query> ]` runs the bracketed query first and matches records whose field value is in its result. The subsearch is a complete query with its own stage 0 and pipeline.

* The subsearch must return a column with the same name as the field, or exactly one column.
* Multivalue cells contribute each element.
* A subsearch that returns more rows than the Indexer's `query.subsearch_max_rows` setting (default 10,000) is an error, never a truncated list.
* An empty result matches nothing.
* Your data access restrictions apply inside the subsearch.

{% code title="Windows Data View | successful logons from addresses that also failed" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4624 AND src_endpoint.ip IN [ winlog.channel = "Security" AND winlog.event_id = 4625 | stats count by src_endpoint.ip | where count >= 20 | fields src_endpoint.ip ]
```
{% endcode %}

## Membership from a lookup

`field IN lookup("table")` matches values in the lookup table's key column. `field IN lookup("table", "column")` matches values in the named column. Values that contain `*` or `?` keep their wildcard meaning, so a lookup can hold patterns. A column the table does not declare is error `SQL2015`; an unknown table is error `SQL2007`.

{% code title="Windows Data View | Kerberos service tickets whose encryption type the Kerberos lookup lists" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4769 AND winlog.event_data.TicketEncryptionType IN lookup("windows_kerberos_encryption_types", "encryption_type")
```
{% endcode %}

## Related

* [Search](search.md)
* [Boolean logic](boolean-logic.md)
* [Values and quoting](values-and-quoting.md)
* [lookup](../commands/lookup.md)
