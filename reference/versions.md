---
description: "Select a StrikeQL language version and know every behavior that differs between version 1 and version 2."
tags: [StrikeQL, Versions, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Language versions

StrikeQL has two compatibility versions. Version 2 is the default and the strict, typed form of the language. Version 1 keeps queries written for the earlier, untyped behavior running. Every example in this documentation is version 2.

## Select a version

| Method | Example | Notes |
| --- | --- | --- |
| Default | none | Version 2 |
| Request | The product or API sends `version: 1` or `version: 2` with the query | Saved objects can pin a version |
| Pragma | `\| set version=1` | Any stage after stage 0, once per query |

When the request and the pragma disagree, the query fails with `SQL2012`. A second pragma is `SQL2003`, a value other than `1` or `2` is `SQL2012`, and any setting other than `version` is `SQL2004`. A subsearch always uses the version of its query. A construct that a version does not support, such as `retrieve` in version 1, is `SQL2012`.

{% code title="Windows Data View | run one query under version 1" %}
```strikeql
winlog.channel = "Security" | stats count by severity | set version=1
```
{% endcode %}

## Differences

| Area | Version 1 | Version 2 |
| --- | --- | --- |
| Bare field names | Resolved by the Index model. On Atlas Indexes the legacy names `message`, `severity`, `index`, `node_id`, `node_role`, `source_id`, `source_type`, `realm_id` and `tenant_id` mean the metadata fields `_message`, `_severity`, `_index` and so on, with warning `SQL2009` | Always document fields. Metadata needs its `_` or `@` prefix |
| Dotted names | A literal flat key `a.b` is tried before the nested path | Always a path; use `'a.b'` for a literal key |
| Names outside the path grammar, such as `field-name` | Accepted as flat names | Error `SQL1019`; quote them |
| Double-quoted field names (`"name":value`) | Accepted | Error `SQL1019`; use single quotes |
| Source head `from` / `search` | Not recognized | Supported |
| `retrieve` | Not available (`SQL2012`) | Supported |
| Null in comparisons and `AND` / `OR` | Two-valued: null compares as a value | Three-valued: comparison with null is null; Kleene `AND` and `OR` |
| String equality in expressions | Numeric when both sides look numeric, otherwise text | Typed: strings compare exactly; numbers by value |
| Multivalue in a comparison | Compared as one value | Existential: true when any element matches |
| Timestamp arithmetic | Epoch seconds | Typed timestamp and duration arithmetic |
| `bin` on a timestamp field | Epoch seconds | Keeps the timestamp type |
| Sort order of nulls | Ordinary value order | Last ascending, first descending, unless `NULLS_FIRST` or `NULLS_LAST` |
| Function argument and predicate type errors | Warnings (`SQL3001` to `SQL3005`) | Errors |
| Default input of `rex`, `grok`, `dissect`, `extract` | `message` | `_message` |
| Default display fields in **Discover** | `@timestamp`, `severity`, `message`, `index` | `@timestamp`, `_severity`, `_message`, `_index` |

## Migrate a query to version 2

1. Replace legacy bare names with metadata names: `message` becomes `_message`, `severity` becomes `_severity`, `index` becomes `_index`.
2. Quote document fields whose names fall outside the path grammar with single quotes.
3. Replace double-quoted field names with single-quoted identifiers.
4. Check `where` predicates that compare text-valued pack fields with numbers. Compare with string literals or use `tonumber()`.
5. Remove `| set version=1` and validate the query. Fix every diagnostic.

{% code title="Windows Data View | the same query in version 2" %}
```strikeql
winlog.channel = "Security" | stats count by _severity
```
{% endcode %}

## Related

* [Fields](fields.md)
* [Expressions](syntax/expressions.md)
* [set](commands/set.md)
* [Error codes](error-codes.md)
