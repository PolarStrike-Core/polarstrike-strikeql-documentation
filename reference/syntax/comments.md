---
description: "Add notes to StrikeQL queries with triple-backtick comments, and know how comments behave."
tags: [StrikeQL, Syntax, Comments]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Comments

A comment starts with three backticks and ends at the next three backticks. It can stand anywhere in a query, span several lines and sit between stages. Use comments to explain a saved search or a Detection Rule to the next reader.

{% code title="Windows Data View | a query with comments" %}
````strikeql
``` Application crashes in the time range, one row per program ```
winlog.channel = "Application" AND winlog.event_id = 1000
| stats count AS crashes by application.name ``` count per program ```
| sort -crashes
````
{% endcode %}

## Rules

* A comment is ignored as if it were spaces of the same length, and its line breaks are kept. Positions in the editor's messages therefore still point at your own text.
* Comments are removed before macros are expanded.
* Three backticks inside a double-quoted value, a quoted field name or a regular expression are part of that value, not a comment.
* A comment without its closing three backticks is refused with "unterminated block comment".
* A single backtick is not a comment. It marks a macro. See [Macros](macros.md).

## Next steps

* [Macros](macros.md)
* [Pipelines](pipelines.md)
* [Error codes](../error-codes.md)
