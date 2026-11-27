---
description: "Score vector similarity inside StrikeQL expressions with cosine_sim, dot_product and l2_distance."
tags: [StrikeQL, Functions, Vector, Retrieval]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Vector functions

Vector functions compare a vector field with a query vector row by row, so similarity scoring composes with `eval`, `where` and `sort`. Both arguments may be a native array of numbers or JSON array text. A value that is not a numeric vector, or two vectors of different lengths, gives null, so the row does not rank.

For top-k ranking over a whole Index, use the [retrieve](../commands/retrieve.md) source head, which uses the Indexer's vector index.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `cosine_sim(vector: any, query: any)` | float | Cosine similarity; higher is closer | `cosine_sim('embedding', "[0.0123, -0.0456, 0.0789]")` |
| `dot_product(vector: any, query: any)` | float | Dot product; for normalized vectors higher is closer | `dot_product('embedding', "[0.0123, -0.0456, 0.0789]")` |
| `l2_distance(vector: any, query: any)` | float | Euclidean distance; lower is closer, so sort ascending | `l2_distance('embedding', "[0.0123, -0.0456, 0.0789]")` |

## Examples

The query vector must have the same length as the stored embeddings (384 numbers for the `rag` model). The examples shorten it.

{% code title="Knowledge base Index | rank chunks by cosine similarity (vector shortened)" %}
```strikeql
* | eval similarity = cosine_sim('embedding', "[0.0123, -0.0456, 0.0789]")
| where isnotnull(similarity)
| sort -similarity
| head 5
| fields doc_id, content, similarity
```
{% endcode %}

{% code title="Knowledge base Index | nearest chunks by Euclidean distance (vector shortened)" %}
```strikeql
* | eval distance = l2_distance('embedding', "[0.0123, -0.0456, 0.0789]")
| sort distance
| head 5
```
{% endcode %}

## Related

* [retrieve](../commands/retrieve.md)
* [Math functions](math.md)
