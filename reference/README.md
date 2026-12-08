---
description: "Find the StrikeQL reference pages for syntax, commands, functions, fields, types, limits and error codes."
tags: [StrikeQL, Reference]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# StrikeQL reference

This reference describes StrikeQL exactly as the Indexers run it. Every StrikeQL editor in the Console uses the same language rules for its colors, suggestions and checks.

## Sections

| Section | What it covers |
| --- | --- |
| [Syntax](syntax/README.md) | Search terms, operators, logic, quoting, time ranges, sources, pipelines, expressions, comments and macros |
| [Commands](commands/README.md) | Every pipeline command, with its arguments, defaults and output |
| [Functions](functions/README.md) | Every function for `eval` and `where`, and every aggregate for `stats`, `timechart` and `chart` |
| [Fields](fields.md) | Record fields such as `@timestamp` and `_index`, document fields, field paths and quoted names |
| [Data types](data-types.md) | Types, values, missing values and time units |
| [Limits](limits.md) | Size, depth, row and time limits, and the Indexer Policy settings that change them |
| [Error codes](error-codes.md) | Every code that **Copy error details** can show, with its meaning and fix |

## How to read the reference

* Keywords such as `AND`, `BY` and `AS` ignore letter case. The pages write them in capitals.
* In a syntax block, `<name>` is a value you fill in, and `[ ]` around a part means you can leave it out. Square brackets that belong to the language, such as `join [ ... ]`, are explained on each page.
* The title of each example names the Data View it runs on, such as **Windows**. Examples titled **Any Data View** make their own rows with `makeresults` or read a lookup table, so they run anywhere.

## Next steps

* [StrikeQL](../README.md)
* [Search](syntax/search.md)
* [Commands](commands/README.md)
* [Functions](functions/README.md)
