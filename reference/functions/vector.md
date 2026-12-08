---
description: "Compare number vectors row by row in StrikeQL with cosine_sim, dot_product and l2_distance."
tags: [StrikeQL, Functions, Vector]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Vector functions

Vector functions compare a list of numbers in each row with a list you give, so you can score, filter and sort rows by how close they are. Each argument can be a list of numbers or JSON text such as `"[0.1, 0.2]"`. A value that is not a list of numbers, or two lists of different lengths, gives null, so that row gets no score.

To find the closest records in a whole Index, use [retrieve](../commands/retrieve.md) instead. It reads the Indexer's vector index rather than scoring every row.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `cosine_sim(vector: any, query: any)` | float | Cosine similarity. Higher is closer. | `cosine_sim(embedding, "[0.0123, -0.0456, 0.0789]")` |
| `dot_product(vector: any, query: any)` | float | The dot product. For vectors scaled to a length of 1, higher is closer. | `dot_product(embedding, "[0.0123, -0.0456, 0.0789]")` |
| `l2_distance(vector: any, query: any)` | float | The straight-line distance. Lower is closer, so sort up. | `l2_distance(embedding, "[0.0123, -0.0456, 0.0789]")` |

Your list must have as many numbers as the stored vectors. The examples use short lists so that you can read them.

## Example

{% code title="Any Data View | score three short vectors against one query vector" %}
```strikeql
*
| makeresults
| eval embedding = mvappend("[1, 0, 0]", "[0.8, 0.6, 0]", "[0, 0, 1]")
| mvexpand embedding
| eval similarity = round(cosine_sim(embedding, "[1, 0, 0]"), 3), distance = round(l2_distance(embedding, "[1, 0, 0]"), 3), dot = dot_product(embedding, "[1, 0, 0]")
| sort -similarity
| fields embedding, similarity, distance, dot
```
{% endcode %}

## Next steps

* [retrieve](../commands/retrieve.md)
* [Math functions](math.md)
