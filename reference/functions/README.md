---
description: "Find every StrikeQL scalar and aggregate function, its aliases and the page that documents it."
tags: [StrikeQL, Functions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Functions

StrikeQL has two kinds of functions:

* **Scalar functions** compute one value per row. You call them in `eval`, `where` and `let`, in the predicates of `transaction` and `sequence`, and in `foreach` templates.
* **Aggregate functions** compute one value per group. You call them in `stats`, `eventstats`, `streamstats`, `timechart`, `chart` and `defagg`.

Function names and aliases are case-insensitive. An aggregate in an expression is error `SQL3007`; a scalar in `stats` is error `SQL3008`.

## Signatures

Each page lists signatures as `name(parameter: type, ...) -> return type`. A `?` after a parameter marks it optional, `= value` shows its default, and `...` marks a parameter that repeats. Optional parameters can also be passed by name: `round(traffic.bytes, precision = 2)`. See [Expressions](../syntax/expressions.md#function-calls).

## Null handling

Unless a page says otherwise, a scalar function returns null when a required argument is null, and returns null instead of an error when its input is invalid (for example `tonumber("abc")` or `base64decode` of text that is not Base64). Aggregates skip null values.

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

## User-defined functions

Define your own scalar functions with [let](../commands/let.md), compound aggregates with [defagg](../commands/defagg.md) and pipeline fragments with [defpipe](../commands/defpipe.md).

## Related

* [Expressions](../syntax/expressions.md)
* [eval](../commands/eval.md)
* [stats](../commands/stats.md)
