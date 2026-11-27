---
description: "Find the reference page for any StrikeQL syntax element, command, function, field, type, limit or error code."
tags: [StrikeQL, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# StrikeQL reference

This reference describes StrikeQL as the Indexer compiler implements it. The compiler publishes the same inventory to the Console as the language catalog (contract `strikeql.catalog.v6`), which drives highlighting, completion and signature help in every StrikeQL editor. Every example uses StrikeQL version 2, the default.

## Sections

| Section | Contents |
| --- | --- |
| [Syntax](syntax/README.md) | Free text, `field:value`, operators, boolean logic, quoting, time ranges, sources, pipelines, expressions, comments and macros. |
| [Commands](commands/README.md) | Every pipeline command with its arguments, defaults, output and limits. |
| [Functions](functions/README.md) | Every scalar function for `eval` and `where`, and every aggregate function for `stats`, `timechart` and `chart`. |
| [Fields](fields.md) | Metadata fields such as `@timestamp`, `_index` and `_message`, document fields, dotted paths and quoted names. |
| [Data types](data-types.md) | The type system, literals, null handling and time units. |
| [Limits](limits.md) | Query size, tokens, stages, rows, columns, working set and other ceilings. |
| [Language versions](versions.md) | What changes between StrikeQL version 1 and version 2. |
| [Error codes](error-codes.md) | Every `SQL` diagnostic code with its meaning and fix. |

## Conventions

* Keywords such as `AND`, `BY` and `AS` are case-insensitive. This reference writes them in upper case in prose and in the case the shipped packs use in examples.
* In syntax blocks, `<name>` marks a value you supply and `[ ]` around a clause marks it optional when the block says so. Brackets that are part of the language, such as `field:[0 TO 100]` and `join [ ... ]`, are called out on each page.
* Each example names the Data View it runs against in its title, for example **Windows** for the `windows` Index that the Windows pack creates.

## Related

* [StrikeQL overview](../README.md)
* [Search syntax](syntax/search.md)
* [Commands](commands/README.md)
* [Functions](functions/README.md)
