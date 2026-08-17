# RAG Pipeline Audit Checklist + Worked Example

A publishable, standalone audit checklist for RAG (retrieval-augmented generation) systems, plus a full worked example applying it to a real, popular open-source RAG project — [Weaviate's Verba](https://github.com/weaviate/Verba) — with genuine findings, severities, evidence, and a real benchmark run.

> This exists to answer one question a prospective client can't answer from a service description alone: *what does an audit actually look like?* Everything here is what a paid audit produces — applied for free to someone else's public code instead of your private system.

## What's in this repo

| Piece | What it is |
|---|---|
| [`checklist/rag-pipeline-audit-checklist.md`](checklist/rag-pipeline-audit-checklist.md) | The reusable audit artifact itself — 12 dimensions, each with a concrete "how to assess" method and a severity rubric. Usable standalone, on your own system, without reading anything else in this repo. |
| [`audit/verba-audit-report.md`](audit/verba-audit-report.md) | The checklist applied to Verba at a pinned commit: 12 dimension-by-dimension findings, each with severity, file/line evidence, and a suggested fix. |
| [`benchmark/`](benchmark/) | The real, reproducible retrieval benchmark backing the two quantitative findings (dense vs. hybrid vs. reranked), built by reusing [`ragbench`](https://github.com/HamzaOuadid/ragbench) (Project 1 of this portfolio) rather than writing new tooling. |

## Why Verba

Verba ("The Golden RAGtriever") is Weaviate's official open-source RAG chat application: ~7.7k GitHub stars, actively maintained, BSD-3-Clause licensed, and — unlike a sprawling multi-purpose framework like LangChain or LlamaIndex — small enough to read in full (~3,000 lines of backend Python across cleanly separated components) so every finding in this audit traces to an actual file and line, not a guess about code nobody fully read. It was picked specifically *because* it's a real, popular, currently-maintained system, not a strawman.

## How the worked example was actually produced

Two independent tracks, both real:

1. **Manual code review.** The full `weaviate/Verba` backend and the relevant frontend chat/citation components were read at commit [`70b6cfb8ef59c9f178ffccfaf3aadcf737757a18`](https://github.com/weaviate/Verba/commit/70b6cfb8ef59c9f178ffccfaf3aadcf737757a18) (2026-06-08). Every finding in the audit report cites a specific file and line from that commit.
2. **A real retrieval benchmark**, not fabricated numbers. Verba's own default chunking (250 tokens/50 overlap) and embedding model (`all-MiniLM-L6-v2`) were replicated inside `ragbench` and run against `ragbench`'s own hand-labeled public-domain benchmark corpus (*Pride and Prejudice*, 654 chunks, 18 queries with human-labeled relevant passages, remapped to the new chunk boundaries — see [`benchmark/README.md`](benchmark/README.md) for exactly how). This is explicitly *not* a live benchmark of Verba's own Weaviate-backed hybrid search (that would require standing up Weaviate, which this environment doesn't run) — the audit report says so plainly wherever the numbers are cited, rather than overstating what was measured.

Nothing in the audit report describes a finding that wasn't actually checked, and nothing in the benchmark numbers was invented or estimated — every number in [`benchmark/results/`](benchmark/results/) came out of a real `ragbench eval` run, committed in full (every retrieved chunk, per query, per retriever — not just the aggregate table).

## Quickstart

Read the checklist on its own — it doesn't require anything else in this repo:

```
checklist/rag-pipeline-audit-checklist.md
```

Read the worked example:

```
audit/verba-audit-report.md
```

Reproduce the benchmark backing Dimensions 3 and 4 of the audit (requires the sibling [`ragbench`](https://github.com/HamzaOuadid/ragbench) repo — clone it next to this one so the relative path below resolves, then `pip install -e .` from within it):

```bash
git clone https://github.com/HamzaOuadid/ragbench.git
cd ragbench
ragbench ingest fixtures/docs --out /tmp/verba_repl_idx \
  --chunk-size 250 --overlap 50 --model all-MiniLM-L6-v2

ragbench eval /tmp/verba_repl_idx \
  --queries ../rag-pipeline-audit-checklist/benchmark/fixtures/queries_verba_config.jsonl \
  --k 5,10 --rerank --out result.json

ragbench report result.json --format md
```

Full details and the resulting table: [`benchmark/README.md`](benchmark/README.md).

## The 12 checklist dimensions (summary)

1. Chunking strategy
2. Embedding model choice
3. Dense-only vs. hybrid retrieval
4. Reranking
5. Citation / source attribution
6. Latency budget
7. Cost per query
8. Eval coverage
9. Embedding-space / index versioning consistency
10. Retrieval failure & degradation handling
11. Data freshness & re-ingestion strategy
12. Access control / retrieval-time filtering

Each has a concrete "how to assess" method (not a vague question) and a 4-level severity rubric (critical/moderate/minor/pass) in the full checklist.

## Verba audit results at a glance

| # | Dimension | Severity |
|---|---|---|
| 1 | Chunking strategy | Pass |
| 2 | Embedding model choice | Pass |
| 3 | Dense-only vs. hybrid | Moderate |
| 4 | Reranking | Moderate |
| 5 | Citation / source attribution | Moderate |
| 6 | Latency budget | Moderate |
| 7 | Cost per query | Minor |
| 8 | Eval coverage | **Critical** |
| 9 | Embedding-space / index versioning | Pass |
| 10 | Retrieval failure & degradation | Moderate |
| 11 | Data freshness & re-ingestion | Minor |
| 12 | Access control / retrieval-time filtering | Moderate |

Full findings, evidence, and suggested fixes for each: [`audit/verba-audit-report.md`](audit/verba-audit-report.md).

## Free public audit vs. paid private audit

**What's in this repo, free, no paywall:** the complete checklist, the complete Verba audit (all 12 dimensions, every severity, every piece of evidence, every suggested fix), and the complete benchmark (raw JSON, not just a summary table). Nothing about the method or the findings is held back.

**What a paid engagement adds, on your own system:** your actual corpus and query distribution instead of *Pride and Prejudice*; your actual retrieval stack measured directly (pgvector/Elasticsearch/Pinecone/whatever you run) instead of a configuration replication; findings on the parts of your system that aren't open source (auth model, real query logs, real cost data, real latency under real traffic); and a remediation plan prioritized by your business risk instead of a generic severity scale. If that's useful — hamzaouadid@gmail.com.

## Risks / Open Questions

Documented here rather than silently cut, per the project's own scope-honesty standard:

- **No live benchmark against Verba's actual retrieval.** Standing up Weaviate (Docker) to run `ragbench` against Verba's real hybrid-search implementation was out of scope for this environment (no running Docker daemon) and arguably out of scope for a *free* public audit regardless — a full live benchmark against someone else's production-shaped system is closer to the paid engagement's value proposition. The benchmark instead replicates Verba's *configuration choices* (chunk size, overlap, embedding model) on a labeled corpus, which is enough to make Dimensions 3 and 4's findings quantitative and honest, but the report is explicit everywhere that this is a configuration replication, not a live measurement of Weaviate's hybrid search internals specifically.
- **One target repo, not a comparative study.** The spec calls for one well-known open-source RAG project audited thoroughly, not a survey across several. Verba was chosen deliberately for being real, popular, and small enough to read in full — a larger framework (LangChain, LlamaIndex) would have made "the RAG pipeline" too diffuse to point concrete evidence at, and would have made full code review infeasible within scope.
- **No maintainer heads-up before publication yet.** The spec's risk section suggests a courtesy heads-up to maintainers before wide publication, given a finding could otherwise read as an attack. This audit is written to be constructive and evidence-based throughout (and explicitly credits Verba's own README for already disclosing two of the audit's findings as roadmap items — see Dimension 4 and 8), but the actual outreach step is a publication-time action for whoever publishes this, not something this repo can do on its own.
- **No second-engineer sanity check yet.** The spec's testing plan calls for another engineer to check the findings before wide publication to catch factual errors. That review is a pre-publication step outside what a single-repo build can self-certify; every claim in the audit report is written to cite a specific file/line or benchmark number specifically so that check is fast to do.
- **No live inbound-inquiry CTA metric yet** — the CTA link is live in this repo now; whether it generates an inquiry is only knowable after publication.

## Repository structure

```
rag-pipeline-audit-checklist/
├── checklist/
│   └── rag-pipeline-audit-checklist.md   # standalone reusable artifact
├── audit/
│   └── verba-audit-report.md             # worked example: findings + severities + evidence
├── benchmark/
│   ├── README.md                         # how the benchmark was built + reproduced
│   ├── fixtures/
│   │   └── queries_verba_config.jsonl    # 18 hand-labeled queries, remapped to Verba's chunk config
│   └── results/
│       ├── verba_config_eval.json        # full raw ragbench eval output
│       └── verba_config_report.md        # rendered comparison table + per-query detail
├── LICENSE
└── README.md                             # this file
```

## Environment

- No code was written for this deliverable beyond the one-off fixture-remapping step documented in [`benchmark/README.md`](benchmark/README.md) — per the project's own non-goal, this reuses `ragbench` (Project 1) rather than building new benchmarking tooling.
- The benchmark was produced with `ragbench` v0.1.0, Python 3.10, `sentence-transformers`/`rank-bm25`/`torch` as pinned in `ragbench`'s `pyproject.toml`. No LLM API keys or running database/server were required anywhere in this deliverable — the audit is code review + a local, offline retrieval benchmark.

## License

MIT — see [LICENSE](LICENSE).
