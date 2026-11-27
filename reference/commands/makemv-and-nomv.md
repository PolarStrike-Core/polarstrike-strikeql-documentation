---
description: "Split delimited text into a multivalue with makemv, and join a multivalue back into text with nomv."
tags: [StrikeQL, Commands, Multivalue]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# makemv and nomv

`makemv` splits a text field on a delimiter into a native multivalue. `nomv` does the reverse: it joins a multivalue into one string separated by spaces.

## Syntax

{% code title="Syntax" %}
```strikeql
| makemv [delim=<text>] <field>
| nomv <field>
```
{% endcode %}

## Arguments

| Command | Argument | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `makemv` | `delim=` | No | a space | Delimiter text. Quote it for spaces or punctuation. Must be non-empty and may appear once. |
| `makemv` | `<field>` | Yes | | One text field |
| `nomv` | `<field>` | Yes | | One multivalue field |

## Behavior

* `makemv` drops empty pieces, so repeated delimiters do not create empty elements.
* `nomv` joins elements with one space. A JSON array stored as text is joined too.
* Both are distributed per row.

## Examples

{% code title="Windows Data View | Windows Firewall rule ports as a multivalue" %}
```strikeql
winlog.channel = "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" AND winlog.event_id IN (2004, 2005)
| makemv delim="," winlog.event_data.LocalPorts
| mvexpand winlog.event_data.LocalPorts
| stats count by winlog.event_data.LocalPorts
```
{% endcode %}

{% code title="Linux SSH authentication Data View | source addresses per account as one string" %}
```strikeql
ssh.event = "failed"
| stats values(src_endpoint.ip) AS sources by actor.user.name
| nomv sources
```
{% endcode %}

## Related

* [mvexpand](mvexpand.md)
* [Multivalue functions](../functions/multivalue.md)
