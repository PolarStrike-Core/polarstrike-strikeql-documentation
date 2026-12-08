---
description: "Read JSON text and structured values in StrikeQL with parse_json, to_json, isjson and spath."
tags: [StrikeQL, Functions, JSON]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Structured data functions

These functions turn JSON text into structured values and back, and read values out of either. They read at most 100,000 JSON parts. A JSON object with the same key twice is invalid, so the same text can never give two different values.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `parse_json(value: string)` | any | Turns JSON text into an object, list, text, number, true or false, or null. Invalid JSON gives null. Also `fromjson`. | `parse_json(winlog.event_data.Json)` |
| `to_json(value: any)` | string | Writes a value as JSON, with object keys in alphabetical order. Accepts null. Also `tojson`. | `to_json(collector.inputs)` |
| `isjson(value: string)` | bool | True when the text is valid JSON with no repeated keys. Null gives false. Also `is_json` and `json_valid`. | `isjson(winlog.event_data.Json)` |
| `spath(value: any, path: string)` | any | Reads one value from JSON text or a structured value, and keeps its JSON type. A path that is not there gives null. | `spath(collector, "inputs[*].kind")` |

## spath paths

| Form | Example | Reads |
| --- | --- | --- |
| Dotted path | `"a.b.c"` | Nested keys |
| List item | `"inputs[0]"` | One item, counted from 0 |
| Every item | `"inputs[*].kind"` | One key from every item, as a multivalue |
| Quoted key | `"root['child key']"` | A key with spaces or other characters |
| JSON Pointer | `"/inputs/0/kind"` | Starts with `/`. Write `~0` for `~` and `~1` for `/`. |

A path can be at most 64 KiB long and have at most 256 steps.

## Examples

{% code title="Metrics Data View | the input kinds of each Node, as JSON" %}
```strikeql
data_stream = "polarstrike.node.metrics"
| eval input_kinds = to_json(spath(collector, "inputs[*].kind"))
| stats latest(input_kinds) AS input_kinds by instance
```
{% endcode %}

{% code title="Any Data View | read nested values from JSON text" %}
```strikeql
*
| makeresults
| eval doc = parse_json("{\"service\": {\"name\": \"Spooler\", \"ports\": [135, 445]}}")
| eval name = spath(doc, "service.name"), second_port = spath(doc, "/service/ports/1"), valid = isjson("{\"a\": 1}")
| fields name, second_port, valid
```
{% endcode %}

## Next steps

* [String functions](string.md)
* [Multivalue functions](multivalue.md)
* [Fields](../fields.md#document-field-paths)
