---
description: "Split text into columns by the fixed text between values, with the StrikeQL dissect command."
tags: [StrikeQL, Commands, dissect, Extraction]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# dissect

`dissect` splits a text field on the fixed text between `%{name}` placeholders. It uses no regular expression, so it is the cheapest way to pull values out of text whose layout never changes. Ingest pipelines use the same templates.

## Syntax

{% code title="Syntax | the dissect command" %}
```strikeql
| dissect [field=<field>] "<template>"
```
{% endcode %}

## Arguments

| Argument | Required | What it does |
| --- | --- | --- |
| `field=<field>` | No | The text to read. `_message` by default. It is the only option. |
| The template | Yes | One quoted template, last in the stage. It needs at least one named placeholder. |

In the template:

| You write | It means |
| --- | --- |
| `%{column}` | Keep the text up to the next fixed text in `column` |
| `%{}` | Skip the text up to the next fixed text |
| Any other text | Fixed text that must appear, in this order |

## Behavior

* The template matches from the start of the text: fixed text before the first placeholder must be exactly the start of the value.
* Each placeholder takes the text up to the first place where the next fixed text appears. The last placeholder, or one followed directly by another, takes the rest of the text.
* A row whose text does not fit the template keeps its columns as they were. A new column stays empty in that row.
* Captured values are text.
* `dissect` runs on each Indexer, row by row.

## Examples

{% code title="Windows Data View | how PowerShell engines changed state" %}
```strikeql
winlog.channel = "Windows PowerShell" AND winlog.event_id IN (400, 403)
| eval states = trim(replace(winlog.event_data.param3, "\s+", " "))
| dissect field=states "NewEngineState=%{new_state} PreviousEngineState=%{previous_state} %{}"
| stats count AS changes by previous_state, new_state
```
{% endcode %}

The `eval` stage turns every run of spaces, tabs and line breaks into one space, so the fixed text in the template matches.

{% code title="Windows Data View | the provider name, read from the start of the raw event" %}
```strikeql
winlog.channel = "Windows PowerShell"
| dissect field=event.original "<Event %{}<Provider Name='%{provider}'%{}"
| stats count by provider
```
{% endcode %}

## Next steps

* [grok](grok.md)
* [rex](rex.md)
* [extract](extract.md)
