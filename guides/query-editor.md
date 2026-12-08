---
description: "Write StrikeQL in the Console editor: field and command suggestions, function arguments, the checks that run as you type, and the large editor."
tags: [StrikeQL, Editor, Discover]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# Write queries in the editor

Every place that takes StrikeQL uses the same editor: the search bar in **Discover**, the large editor, Detection Rules and dashboard panels. It suggests fields, values, commands and functions as you type, and the Control Plane checks the query while you write, so you see a mistake before you run anything.

| You want to | Read |
| --- | --- |
| Type a query with suggestions | [Use suggestions](#use-suggestions) |
| See what a function or command takes | [See the arguments](#see-the-arguments) |
| Find and fix a mistake | [Read the check messages](#read-the-check-messages) |
| Write a long query on several lines | [Use the large editor](#use-the-large-editor) |

## Use suggestions

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-suggestions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-suggestions.webp" alt="The Discover search bar with a partly typed field name and the StrikeQL suggestions list showing the matching field and its type"></picture><figcaption><p>The editor suggests what fits where the cursor is.</p></figcaption></figure>

1. **Search query**: start typing. In the first stage the editor suggests the fields of the Data View, then values of the field you are comparing. After a `|` it suggests commands, and inside a command it suggests functions and fields.
2. **StrikeQL suggestions** lists what fits, with the type of each field. Move with the arrow keys and press **Enter** or **Tab** to insert the one you want. **Ctrl+Space** opens the list at any point, and **Escape** closes it. The large editor shows the same list, in the same order, with the same keys.
3. **Format StrikeQL** lays the query out with one stage per line.
4. **Search** runs the query once the check has passed. **Enter** in the search bar runs it too, and **Shift+Enter** starts a new line.

A query can be up to 4,096 bytes long. When it comes close, the editor shows its size, and it stops taking text at the limit.

## See the arguments

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-signature-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-signature.webp" alt="The Discover search bar with the cursor inside a round function call, and the hint under it that shows the arguments of round and what it returns"></picture><figcaption><p>Inside a function call, the hint shows its arguments.</p></figcaption></figure>

1. **Search query**: type a function name and `(`, such as `round(`.
2. The hint under the bar shows the function's arguments, the one you are typing in, and what it returns. For a command, it shows its clauses, such as `BY`, and how the command handles row order.

The [Functions](../reference/functions/README.md) and [Commands](../reference/commands/README.md) pages describe each one in full.

## Read the check messages

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-check-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-check.webp" alt="The Discover search bar with a misspelled command underlined in red, the Search button turned off, and the button that opens the large editor"></picture><figcaption><p>A query with a mistake cannot run. The search bar underlines the mistake.</p></figcaption></figure>

1. **Search query**: the editor underlines the part that is wrong, with a red wavy line for an error and an amber one for a warning.
2. **Search** stays off until the query is valid. While the query is being checked, or has an error, pointing to it shows **Waiting for a valid compiler verdict**.
3. **Expand StrikeQL editor** opens the large editor, where the message under the editor says what is wrong.

The message starts with a code that you can look up in [Error codes](../reference/error-codes.md), then names the line and column and the problem, such as "unknown pipeline command 'hed'". It often says how to fix it, such as "did you mean `head`?". The editors of Detection Rules and dashboard panels show the same message under the editor. [Fix query errors and refusals](errors-and-limits.md) lists the common messages.

## Use the large editor

<figure><picture><source srcset="../.gitbook/assets/strikeql-editor-expanded-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/strikeql-editor-expanded.webp" alt="The large StrikeQL editor open over Discover with a query on three lines, the message under the editor that names a mistake, Run search and the button that closes it"></picture><figcaption><p>The large editor shows long queries on several lines, with the message that names each problem.</p></figcaption></figure>

Select **Expand StrikeQL editor** in the search bar.

1. The editor shows the query with line numbers and underlines the part that is wrong, here `hed` on line 3. **Ctrl+Enter** runs the query.
2. The message under the editor names the first problem. Select it to jump to the part that is wrong.
3. **Run search** runs the query and closes the large editor. It stays off while the query has an error.
4. **Exit expanded query editor** closes it and keeps your text. **Escape** does the same. While the suggestions list is open, the first **Escape** closes only the list.

When the query has more than one problem, **All diagnostics** under the message lists each one, with its line and column. Select one to jump to it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Waiting for a valid compiler verdict** when you point to **Search** | The query is still being checked, or it has a mistake | Wait a moment, or fix the part the message marks |
| **Field autocomplete is unavailable.** | The Console could not load the fields of the Data View | Select the warning icon in the bar to try again. You can still type field names yourself. |
| **StrikeQL suggestions are unavailable because the language catalog did not load.** | The Console could not load the language rules | Press **Ctrl+Space** to try again, or reload the page |
| **Validation unavailable.** | The Control Plane could not check the query | Select **Retry StrikeQL validation** in the bar. A query that has not been checked cannot run. |

## Next steps

* [Quickstart](getting-started.md)
* [Fix query errors and refusals](errors-and-limits.md)
* [Search](../reference/syntax/search.md)
* [Commands](../reference/commands/README.md)
