---
description: "Find the records closest to a vector, a text search or both with the StrikeQL retrieve command."
tags: [StrikeQL, Commands, retrieve, Vector]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# retrieve

`retrieve` starts a query by ranking records and passing the best `k` into the pipeline. With only a vector it ranks by cosine similarity. With only search words it ranks by keyword relevance (BM25). With both, it merges the two rankings (Reciprocal Rank Fusion). The knowledge base search of the platform runs its searches through `retrieve`.

## Syntax

{% code title="Syntax | the retrieve command" %}
```strikeql
retrieve field=<vector field> vector=[<number>, ...] [k=<n>] [rrf_k=<number>] [approximate=true [nprobe=<n>]] [filter="<filter>"] [<search words>] [| <commands>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | What it does |
| --- | --- | --- | --- |
| `field=` | Yes | | The field that holds the vectors, such as `'embedding'` in a knowledge base Index |
| `vector=` | Yes | | A list of finite numbers. It must be as long as the vectors of the field, which the Index's model sets: 384 numbers for the `rag` model. |
| `k=` | No | `10` | How many records to return, 1 to 1,000 |
| `rrf_k=` | No | `60` | The constant that weights the merged ranking. A number above 0. |
| `approximate=` | No | `false` | `true` uses the Index's approximate vector index when it has one. The result says whether it was used. |
| `nprobe=` | No | | How many parts of the approximate index to search, 1 to 256. Only with `approximate=true`. |
| `filter=` | No | | A filter in double quotes that narrows the records before ranking. It must compare fields with values. |
| search words | No | | Search terms after the options. Words are scored by keyword relevance. |

Each option can appear once. A wrong value is refused with a message that names the option.

## Output

Each record comes into the pipeline with four more fields: `score` (the merged score), `vector_score`, `vector_rank` and `keyword_rank`.

## Rules

* `retrieve` can only start a query. Anywhere else it is refused.
* A vector of the wrong length ranks nothing. Always pass the whole vector that the Index's model made.

## Examples

The knowledge base search builds queries of this shape, and also adds its own scope to `filter=`. A real vector has 384 numbers. The examples shorten it.

{% code title="Knowledge base Index | a knowledge base search (vector shortened)" %}
```strikeql
retrieve field='embedding' vector=[0.0123, -0.0456, 0.0789] k=8 filter="NOT 'kb_generation':*"
```
{% endcode %}

{% code title="Knowledge base Index | vector and keyword ranking together, then keep strong matches (vector shortened)" %}
```strikeql
retrieve field='embedding' vector=[0.0123, -0.0456, 0.0789] k=20 content:kerberoasting
| where score > 0.01
| fields doc_id, content, score, vector_rank, keyword_rank
```
{% endcode %}

## Next steps

* [Vector functions](../functions/vector.md)
* [from and search](from.md)
* [StrikeQL across products](../../products.md)
