# Benchmark: replicating Verba's retrieval config

Supporting data for [`../audit/verba-audit-report.md`](../audit/verba-audit-report.md), Dimensions 3 and 4 (dense-only vs. hybrid, reranking). This directory contains the exact commands run, the query set used, and the raw + rendered output — nothing here is hand-typed or invented.

## Why this exists

The audit's non-goal (per the project spec) is "not building new tooling beyond what Project 1's benchmark tool ([`ragbench`](../../ragbench)) already provides." So rather than write a second benchmarking tool, this reuses `ragbench` as-is and points it at a configuration that replicates Verba's own defaults:

- Chunk size 250 tokens / 50 overlap — Verba's `TokenChunker` default (`goldenverba/components/chunking/TokenChunker.py:20-31` in the audited commit)
- Embedding model `all-MiniLM-L6-v2` — Verba's `SentenceTransformersEmbedder` default (`goldenverba/components/embedding/SentenceTransformersEmbedder.py:23`)

against `ragbench`'s own hand-labeled benchmark corpus (public-domain *Pride and Prejudice*, [Project Gutenberg #1342](https://www.gutenberg.org/ebooks/1342)), which already exists, is already tested, and didn't need to be rebuilt.

## Why the query labels needed remapping

`ragbench`'s committed `fixtures/queries.jsonl` labels 18 queries against chunk IDs produced by `ragbench`'s own *default* chunking (200 tokens/40 overlap, 808 chunks) — not Verba's (250/50, 654 chunks). Chunk IDs are assigned in ingestion order and chunk boundaries shift when chunk size changes, so pointing the original query file at a 654-chunk index would silently score against the wrong passages.

[`fixtures/queries_verba_config.jsonl`](fixtures/queries_verba_config.jsonl) fixes this by remapping each query's `relevant_chunk_ids` to the new chunking, using a one-off script (not committed — it's a fixture-generation step, not shipped tooling) that:

1. Ingests the corpus twice: once at `ragbench`'s default (200/40) to recover each original relevant chunk's text, once at Verba's default (250/50).
2. For each query's original relevant chunk, takes an anchor substring from the *middle* of the chunk's text (away from either chunk's overlap boundary, to avoid ambiguity) and finds which new chunk(s) contain that same text.
3. Writes the same 18 queries with remapped `relevant_chunk_ids` — the underlying human judgment ("this passage answers this query") is preserved exactly; only the chunk ID it points to changes to match the new boundaries.

All 18 queries remapped cleanly with no unmatched anchors. You can inspect the remapped file directly — it's plain JSONL, one query per line.

## Reproduce

Requires the sibling [`ragbench`](../../ragbench) repo installed (`pip install -e .` from within it — see its README):

```bash
# from inside the ragbench repo
ragbench ingest fixtures/docs --out /tmp/verba_repl_idx \
  --chunk-size 250 --overlap 50 --model all-MiniLM-L6-v2
# -> "Ingested 654 chunks into /tmp/verba_repl_idx"

ragbench eval /tmp/verba_repl_idx \
  --queries ../rag-pipeline-audit-checklist/benchmark/fixtures/queries_verba_config.jsonl \
  --k 5,10 --rerank \
  --out result.json

ragbench report result.json --format md
```

## Results

| retriever | recall@5 | recall@10 | prec@5 | prec@10 | mrr | p50 (ms) | p95 (ms) |
|---|---|---|---|---|---|---|---|
| dense | 0.278 | 0.278 | 0.078 | 0.039 | 0.241 | 12.2 | 29.9 |
| sparse | 0.306 | 0.417 | 0.078 | 0.061 | 0.255 | 2.1 | 2.7 |
| hybrid | 0.278 | 0.389 | 0.078 | 0.056 | 0.243 | 15.3 | 17.3 |
| hybrid+rerank | 0.389 | 0.389 | 0.111 | 0.056 | **0.349** | 157.7 | 229.7 |

Corpus: 654 chunks. Queries: 18 (remapped, see above). Full per-query breakdown (every retrieved chunk, reciprocal rank, latency, for all 4 retrievers): [`results/verba_config_eval.json`](results/verba_config_eval.json) / rendered: [`results/verba_config_report.md`](results/verba_config_report.md).

**Read honestly:** on this query mix, hybrid (RRF fusion) doesn't clearly beat either single method — it ties dense on recall@5 and loses to sparse on MRR and recall@10. Reranking is the one change that clearly helps everything, at a real latency cost (+142ms p50). This is the evidence cited in the audit for Dimensions 3 and 4 — see [`../audit/verba-audit-report.md`](../audit/verba-audit-report.md) for the interpretation and suggested fixes, and note the caveat there: this measures `ragbench`'s retrievers under Verba's *configuration*, not Verba's own Weaviate-backed hybrid search directly.
