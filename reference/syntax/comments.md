---
description: "Annotate StrikeQL queries with triple-backtick comments and know how the compiler treats them."
tags: [StrikeQL, Syntax, Comments]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Comments

A comment starts with three backticks and ends at the next three backticks. It can appear anywhere in a query, span several lines, and sit between stages.

{% code title="Windows Data View | commented detection query" %}
````strikeql
``` Kerberos pre-authentication failures and failed logons ```
winlog.channel = "Security" AND winlog.event_id IN (4625, 4771)
| stats count AS failures by actor.user.name ``` one row per account ```
| where failures >= 10
````
{% endcode %}

## Rules

* The compiler replaces each comment with spaces of the same length (line breaks are kept), so every diagnostic position still points at your original text.
* Comments are removed before macro expansion and before the language version is selected. A `| set version=1` inside a comment has no effect.
* Three backticks inside a double-quoted string, a quoted identifier or a regular expression are data, not a comment.
* An opening triple backtick without a closing one is error `SQL1006`.
* A single backtick is not a comment. It delimits a macro invocation. See [Macros](macros.md).

## Related

* [Macros](macros.md)
* [Pipelines](pipelines.md)
* [Error codes](../error-codes.md)
