---
description: "Find out why a StrikeQL query was refused, before it ran or while it ran, and how to change it so it runs."
tags: [StrikeQL, Errors, Limits, Troubleshooting]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Fix query errors and refusals

A query can be stopped in two places. The check stops it before it runs, when the text has a mistake. The Indexers stop it while it runs, when it would go over a limit. This page shows where each message appears, and lists the common messages with the change that fixes them.

| You want to | Read |
| --- | --- |
| Find a mistake before you run the query | [Read the check message](#read-the-check-message) |
| Understand why a search stopped | [Read a stopped search](#read-a-stopped-search) |
| Fix quoting, names and types | [Fix mistakes in the text](#fix-mistakes-in-the-text) |
| Fix a query that is too large or too slow | [Fix refusals while the query runs](#fix-refusals-while-the-query-runs) |
| Fix a refusal in a Detection Rule or a dashboard | [Fix refusals in rules and panels](#fix-refusals-in-rules-and-panels) |

## Read the check message

<figure><picture><source srcset="../.gitbook/assets/strikeql-errors-check-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-errors-check.webp" alt="The large StrikeQL editor in Discover with a Windows path written with one backslash, the message under the editor that names the wrong escape and where it is, and Run search turned off"></picture><figcaption><p>The check names the mistake and where it is, before anything runs.</p></figcaption></figure>

In the **Discover** search bar, the check underlines the part that is wrong and keeps **Search** off. Select **Expand StrikeQL editor** to read the message.

1. The editor underlines the part of the query that is wrong.
2. The message under the editor says what is wrong, at which line and column, and often how to fix it. It starts with a code that you can look up in [Error codes](../reference/error-codes.md).
3. **Run search** stays off until the query passes the check.

The editors of Detection Rules and dashboard panels show the message under the editor as you type. **All diagnostics** lists every problem when there is more than one. See [Write queries in the editor](query-editor.md#read-the-check-messages).

## Read a stopped search

<figure><picture><source srcset="../.gitbook/assets/strikeql-errors-refusal-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-errors-refusal.webp" alt="Discover after a search whose subsearch returned too many values was stopped, with the title that names the problem, the message, the possible causes, what to do, and the buttons to try again and copy the details"></picture><figcaption><p>A search that stops while it runs explains why in place of the result.</p></figcaption></figure>

{% code title="Windows Data View | a subsearch with too many values, which the Indexer refuses" %}
```strikeql
winlog.channel = "System" AND device.hostname IN [
    winlog.channel = "Application"
    | fields device.hostname
  ]
```
{% endcode %}

1. **Some of what you entered was not accepted** is the title. It names the kind of problem. The table below lists each title.
2. **Indexer rejected query syntax, scope or controls** is the message the search came back with. Here the subsearch returned the host of every Application record, more values than an `IN [ ]` subsearch can hold.
3. **What to do** gives the next step, after **Possible causes**, the usual reasons. For this refusal both are general advice. The fix is in the table under [Fix refusals while the query runs](#fix-refusals-while-the-query-runs).
4. **Retry** runs the search again. Change the query first, unless the problem was a busy or unreachable service.
5. **Copy error details** copies the details of the problem, for a support case.

To fix this search, reduce the subsearch to one row for each host:

{% code title="Windows Data View | the same search, with one subsearch row for each host" %}
```strikeql
winlog.channel = "System" AND device.hostname IN [
    winlog.channel = "Application"
    | stats count by device.hostname
    | fields device.hostname
  ]
```
{% endcode %}

| Title | What happened |
| --- | --- |
| **The query was not accepted** | The query has a mistake, or names something that does not exist |
| **The search was not accepted** | The Indexer refused the search, for example because it names a field that does not exist |
| **Some of what you entered was not accepted** | The Indexer refused the search as written, for example because a subsearch returned too many values |
| **The query went over a limit** | The query reads or holds more than a query may, for an exact answer |
| **The query ran out of time** | The query did not finish within the query timeout, including the time it waited to start |
| **Search is temporarily unavailable** | The Indexer could not read the stored data or answer right now. The query is not the cause. Select **Retry** after a moment. |

## Fix mistakes in the text

These messages appear under the editor while you type: in the large editor of **Discover**, in the rule editor and in the visualization editor. The query cannot run until you fix them.

| You see | Why | What to do |
| --- | --- | --- |
| invalid escape '\v' in string | A single `\` starts an escape sequence, as in `"\vmauthd.exe"` | Double the backslash: `"\\vmauthd.exe"` |
| unterminated string literal | A quoted value has no closing `"` | Add the closing `"` |
| unbalanced `(` | A bracket is not closed | Add the missing `)`, `]` or `}` |
| invalid earliest time expression '-24h' | A relative time does not start from `now` | Write `earliest=now-24h` |
| empty pipeline stage (nothing after `\|`) | The query ends with `\|` | Remove the last `\|`, or add a command after it |
| unknown pipeline command 'hed' | A command name is misspelled. The hint suggests the closest command. | Use the command the hint names, here `head` |
| unknown function 'lowercase' | A function name from another language | Use the StrikeQL name, here `lower()`. See [Functions](../reference/functions/README.md). |
| timechart supports at most one `by` field | `timechart` splits by one field only | Bucket time with `bin`, then group with `stats ... by` two fields |
| unknown lookup table 'windows-event-codes' | The table name is wrong | Use the table name the pack installs, such as `windows_event_codes` |
| undefined macro `windows_sysmon` or wrong arity | The macro name or the number of arguments is wrong | Check the macro and its arguments. See [Macros](../reference/syntax/macros.md). |
| aggregate 'dc' used outside a stats command | An aggregate in `eval` or `where` | Aggregate in `stats` or `eventstats`, then use the result |
| cannot compare string with int | The two sides of a comparison have different types | Compare like with like, or convert one side with `tonumber()` or `tostring()` |

A single backslash is not always refused. `\t`, `\n`, `\r`, `\b` and `\f` are valid escapes, so `"C:\temp"` is accepted and read as `C:`, a tab, and `emp`. Double every backslash that you mean as a backslash.

{% hint style="info" %}
`\` is not the only character to watch in a quoted value. In any quoted StrikeQL value, `*` and `?` are always wildcards, and they cannot be escaped. See [Values and quoting](../reference/syntax/values-and-quoting.md).
{% endhint %}

## Fix refusals while the query runs

A busy Indexer does not refuse a search. The search waits its turn, and a large working set moves to the Indexer's disk instead of failing. What stops a search is one of the fixed limits below, or the query timeout.

| You see | Why | What to do |
| --- | --- | --- |
| pipeline working set exceeds 256 columns: the matching events carry more distinct fields than one table can hold | A stage such as `head` keeps whole records, and the matching records have more than 256 different fields | Name the fields you need with `table` or `fields`, or aggregate with `stats`, before that stage |
| **The query ran out of time** | The query read more than it could within the query timeout, 30 seconds by default | Pick a shorter time range, or add exact clauses before the first `\|`. For a long hunt, use **Run as background job** in **Search actions**. |
| **Some of what you entered was not accepted**, for a search with `IN [ ]` or `IN lookup()` | The values from the subsearch or the lookup column total more than 64 KiB. Every row counts, before repeated values are removed. | Reduce the subsearch to one row for each value with `stats count by <field>`, or narrow it. For a large lookup table, use the `lookup` command. |
| The final table reached the 1,000-row interactive limit. | **Discover** and dashboards return at most 1,000 pipeline rows | Aggregate, or add `sort` and `head` to choose the rows you see |
| The pipeline returned no output rows. This does not by itself mean that no input records matched. | A stage, such as `where`, removed every row | Remove stages from the end until rows come back |

{% code title="Windows Data View | the fix for the 256-column refusal" %}
```strikeql
winlog.channel = "System"
| table @timestamp, device.hostname, metadata.product.name, winlog.event_id, _message
| head 50
```
{% endcode %}

[Keep queries fast](performance.md) explains which commands keep whole records. [Limits](../reference/limits.md) lists every limit.

## Fix refusals in rules and panels

| You see | Why | What to do |
| --- | --- | --- |
| Detection rules are read-only and cannot execute a terminal StrikeQL effect. | The rule query ends with `collect` or `outputlookup` | Remove the write command. A rule only reads. |
| Query rules require a read-only filter, contributor pipeline, or retrieval pipeline. | The query shape does not fit a **Query** rule | Check the query, or pick the rule type that fits it |
| The builder takes a filter. Switch to StrikeQL to write a pipeline. | A pipeline in the **Builder** of a dashboard visualization | Switch the visualization to **StrikeQL** |
| Dashboard panels cannot run pipelines that write data. | The panel pipeline ends with `collect` or `outputlookup` | Remove the write command |
| Dashboard filters cannot constrain a pipeline that replaces or appends its input rows. | A panel pipeline with a stage such as `append` or `inputlookup` | Remove the stage, so the dashboard filters can narrow the records |
| **indexes:manage permission is required for collect and outputlookup** | A write command in **Discover** without the `indexes:manage` permission | Ask for the permission, or remove the write command |

## Next steps

* [Error codes](../reference/error-codes.md)
* [Limits](../reference/limits.md)
* [Keep queries fast](performance.md)
* [Write queries in the editor](query-editor.md)
