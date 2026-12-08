---
description: "Look up any StrikeQL SQL diagnostic code, what causes it and how to fix the query."
tags: [StrikeQL, Errors, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Error codes

When StrikeQL refuses a query, it names the reason with a stable code: `SQL` and four digits. Use this page to look up a code and learn what to change in the query.

## Where you find a code

* **In the editor.** The line under an expanded StrikeQL editor starts with the first problem, for example "Error SQL1001 at line 3, column 3: unknown pipeline command 'hed'". **All diagnostics** lists every problem when there is more than one. Select a line to jump to the part of the query it marks.
* **In Copy error details.** When a search fails after it started, the result area shows what went wrong, the possible causes and what to do. **Copy error details** copies the full report, including the code, for a support case.

The first digit of the code names the family:

| Family | Range | Area |
| --- | --- | --- |
| 1 | `SQL1001` to `SQL1028` | Text, syntax and the shape of the query |
| 2 | `SQL2002` to `SQL2110` | Names: commands, functions, fields, sources, lookups, macros and your own functions |
| 3 | `SQL3001` to `SQL3013` | Argument counts, types and meaning |
| 4 | `SQL4002` to `SQL4007` | Access and writes |
| 5 | `SQL5001` to `SQL5099` | Limits and consistency checks |

## How the Console describes each family

A failed search shows a plain title instead of the code. When the Console receives the code, **Copy error details** includes it.

| Title on the screen | Codes |
| --- | --- |
| The query was not accepted | Families 1 to 4 |
| Query capacity is busy | `SQL5001` |
| The query ran out of time | `SQL5004` |
| The query went over a limit | Every other family 5 code |

Some refusals reach the Console without their code. When an `IN [ ]` subsearch or an `IN lookup()` has too many values (`SQL5006`), or a subsearch result is incomplete (`SQL5005`), **Discover** shows **Some of what you entered was not accepted** and the sentence "Indexer rejected query syntax, scope or controls". [Errors and limits](../guides/errors-and-limits.md#fix-refusals-while-the-query-runs) says how to fix it.

## Text, syntax and query shape

| Code | Message | Cause and fix |
| --- | --- | --- |
| `SQL1001` | unknown command `{name}` | A stage starts with a word that is not a command or alias. Check the spelling against [Commands](commands/README.md). |
| `SQL1002` | unknown function `{name}` | A call names no scalar, aggregate or `let` function. Define a `let` function before the stage that uses it. |
| `SQL1003` | reserved word `{word}` used as a field | `AND`, `OR`, `NOT`, `IN`, `TO`, `LIKE`, `STARTSWITH`, `ENDSWITH`, `CONTAINS` or `BETWEEN` stands where a field belongs. Quote it: `'IN'`. |
| `SQL1004` | unterminated string literal | Add the closing `"`. |
| `SQL1005` | unterminated quoted identifier | Add the closing `'`. |
| `SQL1006` | unterminated block comment | Close the triple-backtick comment. |
| `SQL1007` | invalid escape `\{c}` in string | Use a supported escape. In a filter string, write `\\` for a backslash, for example in Windows paths. |
| `SQL1008` | invalid number literal `{tok}` | Use a finite decimal or scientific number inside the 64-bit integer range. |
| `SQL1009` | invalid duration literal `{tok}` | Use a positive number with `ns`, `us`, `ms`, `s`, `m`, `h`, `d` or `w`. Calendar units `mon`, `q` and `y` work only in `relative_time()`. |
| `SQL1010` | invalid time literal `{tok}` | Use `now`, date math such as `now-1d/d`, RFC 3339, or epoch seconds. Also returned when the effective time window is reversed. |
| `SQL1011` | invalid IP/CIDR literal `{tok}` | A CIDR value is malformed, such as `10.0.0.0/33`. Fix the address or prefix length. |
| `SQL1012` | unexpected token `{tok}` | A token is not valid at that position, an invalid regular expression or flag, or a command argument the command does not accept. Read the message, and look at the part of the query the editor marks. |
| `SQL1013` | unexpected end of input | The query ends inside a construct, or a required clause such as `OVER` in `chart` is missing. |
| `SQL1014` | unbalanced `{bracket}` | Add the matching `)`, `]`, `}` or closing `/` of a regex. |
| `SQL1015` | empty pipeline stage (nothing after `\|`) | Remove the trailing `\|` or add a command. |
| `SQL1016` | trailing tokens after expression | A complete expression is followed by more tokens. Check for a missing operator, `AND` or `\|`. |
| `SQL1017` | `{kw}` is only allowed at the start of a query | Move `from`, `search` or `retrieve` to the first stage. |
| `SQL1018` | empty expression | An expression, `IN ()` list or comma-separated operand is empty. |
| `SQL1019` | invalid field path `{path}` | Use a valid path, or a single-quoted identifier for a name with special characters. A double-quoted string cannot name a field. |
| `SQL1020` | expected clause keyword after `{cmd}` | A command misses its keyword, for example `eval` without `field = expression`. |
| `SQL1021` | numeric range bounds must be finite numbers | A comparison or range bound is not a number or RFC 3339 timestamp. Use a finite value, or `*` for an open bound. |
| `SQL1022` | pipeline commands are not allowed in a filter-only expression | The editor accepts a filter only (for example an Indexer Policy filter). Remove the `\|` stages. |
| `SQL1023` | query exceeds the executable UTF-8 byte limit | Shorten the query to 4,096 bytes or less. |
| `SQL1024` | validation produced more diagnostics than one bounded response can publish | Fix the reported diagnostics, then validate again. |
| `SQL1026` | StrikeQL macro expansion exceeds the executable byte profile | Reduce macro bodies, nesting or arguments so the expanded query stays within 65,536 bytes. |
| `SQL1027` | query exceeds the executable token limit | Reduce the query to 256 tokens or fewer, counted after macro expansion: shorten value lists or remove stages. |
| `SQL1028` | pipeline mutation commands cannot be introduced or changed by macro expansion | Write `collect` or `outputlookup` yourself as the last command. |

## Names

| Code | Message | Cause and fix |
| --- | --- | --- |
| `SQL2002` | ambiguous reference `{name}` | Two fields resolve to the same output name. Qualify the namespace or quote the field. |
| `SQL2003` | unknown named argument `{key}` for `{fn}` | A named argument is unknown, repeated, or also given by position. Also returned for a repeated source selector. |
| `SQL2004` | unknown clause `{clause}` for command `{cmd}` | Use a clause the command declares. Also returned for `set` with a setting other than `version`. |
| `SQL2005` | unknown model `{name}` | The Index is set up with a field layout that does not exist. Ask an operator to check the Index settings. |
| `SQL2006` | unknown source `{index/view}` | A `from index=` name is not a valid concrete Index name. |
| `SQL2007` | unknown lookup table `{name}` | Install the pack that ships the lookup, or upload the lookup first. |
| `SQL2008` | undefined macro `{name}` or wrong arity | Check the macro name and its number of arguments. |
| `SQL2009` (warning) | legacy bare metadata field `{name}` | The query used a legacy name such as `message`. Use `_message`. |
| `SQL2010` | Data View source selection requires Control Plane resolution | A `view=` selector reached an Indexer. Run the query through the product so the Control Plane resolves the Data View. |
| `SQL2011` | retrieve candidate filters require structured field predicates | Put relevance terms after the `retrieve` options and structured predicates in `filter=`. |
| `SQL2012` | language construct is not available in this query | Use a construct this query supports. |
| `SQL2013` | field is unavailable in the selected data model | A record field that this Index does not have, for example `@timestamp` on an Index that only has `_ingest_at`, or `_time` in the filter. Use `@timestamp`, or the column a command created, after the first `\|`. |
| `SQL2014` | runtime capability `{name}` is unavailable | A required capability, such as GeoIP data or an execution feature, is missing on a contributing Indexer. |
| `SQL2015` | lookup table `{table}` has no column `{column}` | Use the key column or a declared output column. |
| `SQL2101` | user function `{name}` shadows a built-in | Rename the `let`, `defagg` or `defpipe` definition. |
| `SQL2102` | duplicate parameter `{name}` in `{fn}` | Use unique parameter names. |
| `SQL2103` | recursive user function `{cycle}` | Remove the call cycle. |
| `SQL2105` | UDF `{name}` references undeclared parameter `{p}` | Add the parameter to the definition. |
| `SQL2106` | UDF call depth exceeded ({max}) | Reduce nesting of user function calls. |
| `SQL2109` | UDF `{name}` is declared more than once in the same lexical scope | Rename or remove the later definition. |
| `SQL2110` | pipeline UDF argument creates an unbracketed command boundary | Wrap a subsearch argument of a `defpipe` call in `[ ]`. |

## Argument counts, types and meaning

| Code | Message | Cause and fix |
| --- | --- | --- |
| `SQL3001` | `{fn}` expects at least {n} args, got {m} | Add the missing arguments. |
| `SQL3002` | `{fn}` takes at most {n} args, got {m} | Remove extra arguments. |
| `SQL3003` | arg {i} of `{fn}`: expected {type}, got {actual} | Cast or replace the argument. Also returned when a filter operation does not fit the field type, such as a range on a `string` field. |
| `SQL3004` | named arg `{key}` of `{fn}`: expected {type}, got {actual} | Fix the named argument. Also returned for out-of-range `retrieve` options and for positional arguments after named ones. |
| `SQL3005` | `{fn}` returns {type}, not valid here | A `where` predicate or a function result has the wrong type. Use a boolean predicate. |
| `SQL3006` | cannot compare {t1} with {t2} | Cast one side, for example with `tonumber()` or `tostring()`. |
| `SQL3007` | aggregate `{fn}` used outside a stats command | Move the aggregate into `stats`, `chart` or `timechart`. |
| `SQL3008` | scalar `{fn}` used where an aggregate is required | Compute the value with `eval` first, then aggregate the new field. |
| `SQL3011` | invalid time arithmetic: {expr} | Use timestamp plus or minus a duration, or timestamp minus timestamp. |
| `SQL3012` | multivalue used where a scalar is required | Reduce it with `any()`, `all()` or an `mv` function. |
| `SQL3013` | invalid command or expression semantics | A command or expression is valid syntax but cannot run, for example `explain` inside a subsearch. Read the message. |

## Access and writes

| Code | Message | Cause and fix |
| --- | --- | --- |
| `SQL4002` | write capability required for `{cmd}` | `collect` or `outputlookup` needs a role that may write. |
| `SQL4005` | effect command `{cmd}` blocked in preview/explain | Write commands do not run in preview or with `explain`. Run the query to execute them. |
| `SQL4006` | `from` includes unauthorized source `{index}` | A `from index=` name is outside the Data View or your authorized Indexes. Narrow the source set. |
| `SQL4007` | field `{field}` is restricted by field-level security | Remove the field, or validate with a role that may read it. |

## Limits and consistency checks

| Code | Message | Cause and fix |
| --- | --- | --- |
| `SQL5001` | concurrency limit reached | Searches no longer receive it: a search that finds every slot in use waits its turn within the query deadline, and ends with `SQL5004` if the deadline passes first. |
| `SQL5002` | memory ceiling exceeded ({limit}) | A fixed pipeline limit was reached: more than 256 columns, a `streamstats` stage over 16,777,216 aggregate evaluations, or more than 250,000 rows or 64 MiB passed between Indexers for one pipeline. Name the fields you need with `table` or `fields`, or aggregate earlier. Query memory in use makes a search wait or spill to disk, not fail. |
| `SQL5003` | scan ceiling exceeded ({rows}) | Searches no longer receive it: a scan has no row ceiling, and the query deadline bounds it (`SQL5004`). |
| `SQL5004` | query deadline exceeded ({ms}ms) | The query waited and ran longer than the query timeout, 30 seconds by default. Narrow the time range or the filter, or select **Run as background job** in **Discover**. |
| `SQL5005` | subsearch result cap exceeded ({cap}) | Searches no longer receive it for size: a subsearch is used complete, and its rows count against the query memory. A subsearch whose result is incomplete is still refused. |
| `SQL5006` | IN/lookup set cap exceeded ({cap}) | The values from an `IN [ ]` subsearch or an `IN lookup()` total more than 64 KiB. Reduce the subsearch to one row for each value, for example with `stats count by <field>`, or use the `lookup` command for a large table. |
| `SQL5007` | too many pipeline stages ({max}) | More than 256 commands after expansion. Simplify the pipeline. |
| `SQL5008` | expression too deep ({max}) | Simplify the filter or expression. |
| `SQL5011` | query source tree exceeds depth {max} | Reduce nested subsearch, membership, `append` or `join` depth below 8. |
| `SQL5012` | query source tree exceeds {max} nodes | Reduce the number of nested sources below 256. |
| `SQL5099` | compiler/runtime integrity check failed | The compiler and runtime disagree. Retry on Indexers that run the same release and report the compiler revision. |

## Next steps

* [Limits](limits.md)
* [Fix query errors and refusals](../guides/errors-and-limits.md)
* [Syntax](syntax/README.md)
