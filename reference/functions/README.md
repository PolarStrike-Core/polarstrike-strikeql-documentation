---
description: "Find every StrikeQL function, its other names and the page that describes it."
tags: [StrikeQL, Functions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Functions

StrikeQL has two kinds of functions:

* **Scalar functions** compute one value for each row. You call them in `eval`, `where` and `let`, in the conditions of `transaction` and `sequence`, and in `foreach` templates.
* **Aggregate functions** compute one value for each group. You call them in `stats`, `eventstats`, `streamstats`, `timechart`, `chart` and `defagg`.

Function names ignore letter case. An aggregate inside `eval` or `where` is refused, and so is a scalar function where an aggregate belongs. As you type a function name in a StrikeQL editor, the editor shows its arguments. See [Write queries in the editor](../../guides/query-editor.md).

## How signatures are written

Each page writes a function as `name(argument: type, ...)`, followed by what it returns. A `?` after an argument means you can leave it out, `= value` shows the value used when you leave it out, and `...` means the argument can repeat. You can give an optional argument by name: `round(share, precision = 1)`. See [Expressions](../syntax/expressions.md#function-calls).

## Missing and invalid values

Unless a page says otherwise, a scalar function returns null when a required argument is null. It also returns null, not an error, when its input is invalid, for example `tonumber("abc")`, or `base64decode` of text that is not Base64. Aggregates skip null values.

## Scalar functions

| Group | Functions |
| --- | --- |
| [Conditional](conditional.md) | `if`, `case`, `coalesce`, `nullif`, `isnull` (`is_null`), `isnotnull` (`is_not_null`), `in`, `match`, `like` |
| [String](string.md) | `lower`, `upper`, `trim`, `ltrim`, `rtrim`, `substr`, `len`, `replace`, `split`, `strcat`, `urlencode`, `urldecode`, `base64encode`, `base64decode` |
| [Structured data](structured-data.md) | `parse_json` (`fromjson`), `to_json` (`tojson`), `isjson` (`is_json`, `json_valid`), `spath` |
| [Math](math.md) | `abs`, `ceil`, `floor`, `round`, `sqrt`, `pow`, `log`, `ln`, `exp`, `mod`, `floordiv`, `pi` |
| [Conversion](conversion.md) | `tonumber`, `tostring`, `printf`, `tobool`, `totimestamp` (`todatetime`), `typeof` |
| [Time](time.md) | `now`, `strftime`, `strptime`, `relative_time` |
| [Network and hash](network-and-hash.md) | `cidrmatch`, `is_internal_ip`, `isvalidip`, `isipv6`, `ipv4_to_int`, `mask_ip`, `sha256`, `sha1`, `sha512`, `md5`, `entropy` |
| [Multivalue](multivalue.md) | `mvcount`, `mvindex`, `mvjoin`, `mvdedup`, `mvsort`, `mvappend`, `mvrange`, `mvzip`, `mvfind`, `mvfilter`, `mvmap`, `any`, `all` |
| [Vector](vector.md) | `cosine_sim`, `dot_product`, `l2_distance` |

## Aggregate functions

| Group | Functions |
| --- | --- |
| [Aggregate](aggregate.md) | `count` (`c`), `sum`, `avg` (`mean`), `min`, `max`, `range`, `rate`, `increase`, `dc` (`distinct_count`), `estdc` (`estcount`, `estdistinct_count`), `median`, `perc<N>` (`p<N>`, `percentile<N>`), `estperc<N>`, `estmedian`, `stdev` (`stddev`), `stdevp` (`stddevp`), `var` (`variance`), `varp`, `first`, `last`, `earliest`, `latest`, `mode`, `values`, `list` |

## Your own functions

Define your own scalar functions with [let](../commands/let.md), your own aggregates with [defagg](../commands/defagg.md) and reusable pipeline pieces with [defpipe](../commands/defpipe.md).

## Next steps

* [Expressions](../syntax/expressions.md)
* [eval](../commands/eval.md)
* [stats](../commands/stats.md)
