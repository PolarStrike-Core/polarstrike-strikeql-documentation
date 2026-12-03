---
description: "Recognize the StrikeQL errors and refusals you meet most often, and fix the query, its scope or its size for each one."
tags: [StrikeQL, Troubleshooting, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Fix query errors and refusals

StrikeQL reports every problem with a stable code and a message. Compile errors stop a query before it runs; refusals stop it while it runs because it would exceed a limit or break a rule. This page lists the ones you meet most often, with the query that caused each and the fix. [Error codes](../reference/error-codes.md) lists every code.

## Before you begin

* Access to Atlas **Discover** and the `discover:read` permission. See the [Atlas documentation](/docs/atlas) and the [Platform documentation](/docs/platform).
* The query that failed, and the code and message that came with it.

## Where errors appear

* **In the editor.** The Control Plane checks the query as you type and underlines the part that is wrong. Until the check passes, the **Search** button stays disabled and its tooltip reads "Waiting for a valid compiler verdict".
* **Above the results.** A refusal at run time shows its code and message in place of the result.
* **In Detection Rules and dashboards.** The rule editor and the panel editors check queries with the same compiler and show the same codes.

## Text and quoting errors

| Code and message | Cause | Fix |
| --- | --- | --- |
| `SQL1007` invalid escape `'\p'` in string | `process.file.path ENDSWITH "\powershell.exe"`: a single backslash starts an escape sequence | Double it: `"\\powershell.exe"` |
| `SQL1004` unterminated string literal | `winlog.channel = "Security` | Add the closing `"` |
| `SQL1013` expected `')'` | `winlog.channel = "Security" AND (winlog.event_id = 4625` | Close the parenthesis |
| `SQL1010` invalid earliest time expression `'-24h'` | `earliest=-24h` | Anchor relative times on `now`: `earliest=now-24h` |
| `SQL1015` empty pipeline stage | The query ends with `\|` | Remove the trailing `\|` or add a command |

## Name and command errors

| Code and message | Cause | Fix |
| --- | --- | --- |
| `SQL1001` unknown pipeline command `'hed'` | A misspelled command | `head 10` |
| `SQL1002` unknown function `'lowercase'` | A function name from another language | `lower(actor.user.name)` |
| `SQL1012` timechart supports at most one `by` field | `timechart span=1h count by device.hostname, actor.user.name` | `bin @timestamp span=1h AS hour \| stats count by hour, device.hostname, actor.user.name` |
| `SQL1016` trailing tokens in expression | `where actor.user.name LIKE "adm-%"`: the `LIKE` operator belongs to the filter | In a pipeline use the function: `where like(actor.user.name, "adm-%")` |
| `SQL2007` unknown lookup table | The table name is wrong | Use the table's name, not the pack file name: `windows_logon_failure_codes`, not `windows-logon-failure-codes` |
| `SQL2008` undefined macro or wrong arity | A macro name or argument count does not match | `` `windows_sysmon(1)` `` takes one argument; `` `windows_auth_failures` `` takes none |
| `SQL2010` Data View source selection requires Control Plane resolution | `from view=Windows` in the query text | Select the **Windows** Data View in **Discover**, or write `from index=windows` |
| `SQL2013` field is unavailable in the selected data model | A metadata name the Index model does not declare, such as `_time` in the filter | Use `@timestamp`; `_time` exists only as a column that `timechart`, `transaction` and `sequence` create |

## Type errors

| Code and message | Cause | Fix |
| --- | --- | --- |
| `SQL3007` aggregate `'dc'` used outside a stats command | `eval n = dc(actor.user.name)` | Aggregate in `stats` or `eventstats`: `eventstats dc(actor.user.name) AS n` |
| `SQL3003` arg 1 of `'round'`: expected number, got string | `eval pct = round("high", 1)` | Pass a number field or expression |
| `SQL3006` cannot compare string with int | `where "a" > 1` | Compare values of the same type, or convert with `tonumber()` |

## Access and write refusals

| Code | Cause | Fix |
| --- | --- | --- |
| `SQL4006` | `from` names an Index your role cannot read | Remove it, or ask for access |
| `SQL4007` | The query uses a field that field-level security hides from your role | Remove the field |
| `SQL4002` | `collect` or `outputlookup` without the write capability | Run with a role allowed to write; both commands also stay off unless the Indexer configuration allows them |
| `SQL4005` | `explain` combined with `collect` or `outputlookup` | Remove `explain`, or remove the write command |

Detection Rules refuse write commands with "detection rules require read-only StrikeQL and cannot contain terminal effects". Dashboard panels refuse them with "Dashboard panels cannot run pipelines that write data."

## Resource refusals

A busy Indexer does not refuse a search for want of a query slot or memory. The search waits its turn: foreground searches go ahead of background work, and every realm is served in turn. A large working set moves to encrypted spill files on the Indexer's own disk instead of failing. Waiting counts toward the query deadline, and a scan has no row ceiling.

| Code | Limit | Fix |
| --- | --- | --- |
| `SQL5004` | The query deadline, 30 seconds by default, including the time the search waited to start | Narrow the time range, add exact clauses to stage 0, or use **Run as background job**, which runs under the job deadline (600 seconds by default) |
| `SQL5002` | A fixed pipeline shape: more than 256 columns, or a `streamstats` stage over 16,777,216 aggregate evaluations | Name fields with `table` or `fields` before wide stages; shorten the `streamstats` window |
| `SQL5005` | A subsearch returned more than 10,000 rows | Constrain the subsearch, or aggregate it to the values you need |
| `SQL5006` | An `IN` list or lookup membership set is too large | Reduce the value set |
| `SQL5007`, `SQL5008` | Too many stages, or an expression nested too deep | Split the work, or simplify the expression |

`SQL5002` also stops a pipeline whose rows pass between Indexers beyond the 64 MiB or 250,000-row exchange profile: the reduced rows one Indexer hands to another for merging, or the records gathered for a pipeline that needs its whole input in one place. Aggregate earlier so less crosses between Indexers. `SQL5001` (concurrency limit) and `SQL5003` (scan ceiling) remain in the code list, but searches no longer receive them.

The 256-column refusal reads: "pipeline working set exceeds 256 columns: the matching events carry more distinct fields than one table can hold". [Keep queries fast](performance.md) explains which commands load every field and how to avoid it.

{% code title="Windows Data View | fix for the 256-column refusal" %}
```strikeql
winlog.channel = "Security" AND winlog.event_id = 4625
| table @timestamp, device.hostname, actor.user.name, src_endpoint.ip, winlog.event_data.SubStatus
| head 50
```
{% endcode %}

## Other messages

| Message | Meaning | Fix |
| --- | --- | --- |
| The final table reached the 1,000-row interactive limit. | **Discover** and dashboard pipelines return at most 1,000 rows | Aggregate, or add `sort` and `head` to choose the rows |
| A dashboard visualization takes a filter. Build pipelines as a StrikeQL panel. | A pipeline in a **Custom visualization** panel | Use a **StrikeQL pipeline** panel |
| Dashboard filters cannot constrain a pipeline that replaces or appends its input rows. | A pipeline panel with a stage such as `append` | Remove the stage, or keep the panel on a dashboard without filters |
| pipeline inputs are incomplete; derived metrics, baselines and detection results were not published | A Detection Rule run had a failed shard, truncated input, or more than 1,000 output rows | Check the Indexers, and aggregate the rule so that it returns fewer rows |
| `PIPELINE_QUERY_SEMANTICS_DIVERGED` | The language or lookup configuration changed between the check and the run | Run the query again |

## Next steps

* [Error codes](../reference/error-codes.md)
* [Limits](../reference/limits.md)
* [Keep queries fast](performance.md)
* [How StrikeQL works](how-strikeql-works.md)
