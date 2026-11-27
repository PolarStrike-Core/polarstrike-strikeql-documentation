---
description: "Rank records by vector similarity, keyword relevance or both with the retrieve source head."
tags: [StrikeQL, Commands, Sources, Retrieval]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# retrieve

`retrieve` is a source head that ranks candidate records and passes the top `k` into the pipeline. It is the one retrieval path of the Indexer: with only a vector it ranks by cosine similarity, with only a keyword expression it ranks by BM25 relevance, and with both it fuses the two rankings with Reciprocal Rank Fusion. The platform knowledge base search sends its queries through `retrieve`.

## Syntax

{% code title="Syntax" %}
```strikeql
retrieve field=<vector field> vector=[<number>, ...] [k=<n>] [rrf_k=<number>] [approximate=true [nprobe=<n>]] [filter="<filter>"] [<relevance expression>] [| <commands>]
```
{% endcode %}

## Arguments

| Argument | Required | Default | Description |
| --- | --- | --- | --- |
| `field=` | Yes | | The vector field, for example `'embedding'` in a knowledge base Index |
| `vector=` | Yes | | A non-empty JSON array of finite numbers. Its length must match the field's dimension, which the Index model declares (384 for the `rag` model). |
| `k=` | No | `10` | Number of ranked records, 1 to 1,000 |
| `rrf_k=` | No | `60` | Reciprocal Rank Fusion constant; a positive finite number |
| `approximate=` | No | `false` | `true` uses the approximate vector index when the Index has one. The result reports whether approximation was served. |
| `nprobe=` | No | | Partitions to probe with `approximate=true`, 1 to 256. Without `approximate=true` it is an error. |
| `filter=` | No | | A JSON-quoted filter that restricts the candidates before ranking. It must use structured field predicates (`SQL2011` otherwise). |
| relevance expression | No | | Filter-grammar terms after the options. Text terms are scored with BM25. |

Each option may appear once. Invalid option values are error `SQL3004`.

## Output

Each ranked record enters the pipeline with four added fields: `score` (the fused score), `vector_score`, `vector_rank` and `keyword_rank`.

## Rules

* Version 2 only (`SQL2012` in version 1).
* Legal only as the first stage (`SQL1017` elsewhere).
* Execution profile: distributed source.

## Examples

The knowledge base service builds queries of this shape: it also adds the knowledge base identifier and embedding space to `filter=`. The real vector has 384 numbers; the example shortens it.

{% code title="Knowledge base Index | shape of a knowledge base retrieval (vector shortened)" %}
```strikeql
retrieve field='embedding' vector=[0.0123, -0.0456, 0.0789] k=8 filter="NOT 'kb_generation':*"
```
{% endcode %}

{% hint style="warning" %}
A vector whose length does not match the field's declared dimension does not rank. Always pass the full embedding that the same model produced for the Index.
{% endhint %}

Hybrid ranking adds a relevance expression, and later stages work on the ranked rows:

{% code title="Knowledge base Index | hybrid ranking, then keep strong matches (vector shortened)" %}
```strikeql
retrieve field='embedding' vector=[0.0123, -0.0456, 0.0789] k=20 content:kerberoasting
| where score > 0.01
| fields doc_id, content, score, vector_rank, keyword_rank
```
{% endcode %}

## Related

* [Vector functions](../functions/vector.md)
* [from and search](from.md)
* [StrikeQL across products](../../products.md)
