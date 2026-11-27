---
description: "Parse, serialize, validate and navigate JSON in StrikeQL with parse_json, to_json, isjson and spath."
tags: [StrikeQL, Functions, JSON]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Structured data functions

These functions move between JSON text and native structured values. JSON parsing is bounded to 100,000 nodes, and a JSON object with a duplicate key is invalid, so the same text can never parse to two different values.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `parse_json(value: string)` | any | Parse JSON text into a native object, array, string, number, boolean or null. Invalid JSON gives null. Alias `fromjson`. | `parse_json(winlog.event_data.Properties)` |
| `to_json(value: any)` | string | Serialize a value as canonical JSON with object keys in lexical order. Accepts null. Alias `tojson`. | `to_json(mitre.techniques)` |
| `isjson(value: string)` | bool | True when the text is valid, unambiguous JSON. Accepts null (false). Aliases `is_json`, `json_valid`. | `isjson(winlog.event_data.Payload)` |
| `spath(value: any, path: string)` | any | Extract a value from JSON text or a structured value. The extracted JSON type is kept. A missing path gives null. | `spath(winlog.event_data.Payload, "Action")` |

## spath paths

| Path form | Example | Selects |
| --- | --- | --- |
| Dotted path | `"a.b.c"` | Nested keys |
| Array index | `"answers[0]"` | One element, zero-based |
| Wildcard | `"answers[*].data"` | Every element, as a multivalue |
| Quoted key | `"root['child key']"` | A key that is not a plain identifier |
| JSON Pointer (RFC 6901) | `"/answers/0/data"` | Starts with `/`; `~0` is `~` and `~1` is `/` |

A path may be at most 64 KiB and 256 steps.

## Examples

{% code title="Alerts Data View | serialize the MITRE ATT&CK techniques of each alert" %}
```strikeql
data_stream = "polarstrike.detection.alerts"
| eval techniques = to_json(mitre.techniques)
| stats count by rule.name, techniques
```
{% endcode %}

{% code title="Any Data View | parse JSON text and read nested values" %}
```strikeql
* | makeresults
| eval doc = parse_json("{\"process\": {\"name\": \"rundll32.exe\", \"args\": [\"comsvcs.dll\", \"MiniDump\"]}}")
| eval name = spath(doc, "process.name"), second_arg = spath(doc, "/process/args/1"), valid = isjson("{\"a\": 1}")
```
{% endcode %}

## Related

* [String functions](string.md)
* [Multivalue functions](multivalue.md)
* [Fields](../fields.md#document-field-paths)
