# RAG Pipeline Audit: Weaviate Verba

**Target:** [`weaviate/Verba`](https://github.com/weaviate/Verba) — "The Golden RAGtriever," Weaviate's official open-source RAG chat application (chunking, embedding, hybrid retrieval, generation, and a citation UI, wrapped in a FastAPI backend + Next.js frontend).

**Audited at commit:** [`70b6cfb8ef59c9f178ffccfaf3aadcf737757a18`](https://github.com/weaviate/Verba/commit/70b6cfb8ef59c9f178ffccfaf3aadcf737757a18) (2026-06-08). ~7.7k GitHub stars, actively maintained, BSD-3-Clause licensed. If you're reading this after Verba has changed, that's expected — re-check against the pinned commit above before assuming a finding still applies. See [Edge cases](#edge-cases--limitations-of-this-audit) below.

**Checklist used:** [`../checklist/rag-pipeline-audit-checklist.md`](../checklist/rag-pipeline-audit-checklist.md) — the same 12-dimension checklist offered as the paid audit service, applied here with nothing held back.

## Why Verba

Verba was picked because it's a real, popular, actively-used reference RAG implementation from a vector-database vendor with every incentive to get retrieval right — not a toy demo and not an abandoned repo. It's also fully self-contained enough to read in full (backend is ~3,000 lines of Python across well-separated components; frontend is ~30 React components), so every finding below traces to an actual file and line rather than a guess about a codebase too large to fully read.

## Method

- **Manual code review** for every dimension: chunking, embedding, retrieval, reranking, citations, latency/cost instrumentation, eval coverage, versioning, failure handling, freshness, and access control. Every finding below cites the exact file and line in the pinned commit.
- **Quantitative retrieval benchmark** using [`ragbench`](https://github.com/hamzaouadid/ragbench) (Project 1 of this portfolio) to measure what Verba's own architecture choices cost in retrieval quality. Verba doesn't ship a labeled query set or an eval harness of its own (see [Dimension 8](#8-eval-coverage-moderate)), so a live "run `ragbench` against Verba's production retrieval" isn't possible without standing up Weaviate, an embedding provider, and hand-labeling *Verba's own* corpus from scratch — out of scope for a free public audit. Instead, this **replicates Verba's exact default configuration** (chunking: 250-token chunks / 50-token overlap, `TokenChunker.py:20-31`; embedding: `all-MiniLM-L6-v2`, `SentenceTransformersEmbedder.py:23`) inside `ragbench`, run against `ragbench`'s own hand-labeled public-domain benchmark corpus (*Pride and Prejudice*, 654 chunks at this chunk size, 18 natural-language queries with human-labeled relevant passages). This isolates the two retrieval-relevant parameters Verba actually controls (chunk size/overlap and embedding model) and measures, on a real labeled query set, what dense-only vs. sparse vs. hybrid vs. hybrid+reranked retrieval would score under Verba's own defaults. It is **not** a benchmark of Verba's live system (that would need Weaviate's hybrid-search internals, not `ragbench`'s), and every claim below is careful to say exactly that. See [Reproduce this benchmark](#reproduce-this-benchmark).

## Findings

| # | Dimension | Severity | One-line finding |
|---|---|---|---|
| 1 | Chunking strategy | Pass | 8 format-aware chunkers, configurable per file, sane token-based defaults |
| 2 | Embedding model choice | Pass | Pluggable across 7 providers; collections namespaced per model, preventing space-mixing |
| 3 | Dense-only vs. hybrid | Moderate | Hybrid is the *only* option, fusion weight hardcoded, no ablation possible in-app |
| 4 | Reranking | Moderate | No reranking stage exists; own roadmap confirms it's "planned," benchmark shows a real MRR gap |
| 5 | Citation / source attribution | Moderate | Document-level attribution only; no claim-level mapping in generated answers |
| 6 | Latency budget | Moderate | Ingestion timing exists; zero timing on the query path users actually wait on |
| 7 | Cost per query | Minor | No token usage capture despite 6 billed-API generators being swappable |
| 8 | Eval coverage | Critical | 2 test files (129 lines) total; zero retrieval or generation quality tests |
| 9 | Embedding-space / index versioning | Pass | Collections keyed by embedder name (`managers.py:324`); model swaps can't silently mix vector spaces |
| 10 | Retrieval failure & degradation | Moderate | Empty retrieval returns an honest message; no visible timeout/failure handling on generation |
| 11 | Data freshness & re-ingestion | Minor | Per-document re-ingestion exists; no scheduled/triggered freshness mechanism |
| 12 | Access control / retrieval-time filtering | Moderate | No per-user identity model; label/document filters are entirely client-supplied |

Full detail, evidence, and suggested fixes below.

---

### 1. Chunking strategy — Pass

**Finding:** Verba ships 8 chunkers — `TokenChunker`, `SentenceChunker`, `SemanticChunker`, `RecursiveChunker`, `MarkdownChunker`, `HTMLChunker`, `CodeChunker`, `JSONChunker` (`goldenverba/components/chunking/`) — and chunker selection is part of each file's own `rag_config` at import time (`managers.py:1019`, `fileConfig.rag_config["Chunker"]`), so a markdown doc and a source file in the same import job can legitimately use different chunkers rather than being forced through one global strategy. The default, `TokenChunker`, splits on spaCy word tokens at 250 tokens with 50-token overlap (`TokenChunker.py:20-31`), and correctly falls back to a single whole-document chunk when the document is smaller than the chunk size (`TokenChunker.py:53-64`) instead of producing a degenerate empty/oversized chunk.

**Evidence:** `goldenverba/components/chunking/TokenChunker.py:20-31`, `goldenverba/components/managers.py:1019`.

**Suggested fix:** N/A — this dimension is solid. The one gap worth flagging for future work: the token counter is spaCy's tokenizer, not the tokenizer of whatever LLM ultimately consumes the chunk, so a chunk sized at "250 tokens" isn't exactly 250 tokens against, say, `tiktoken` for GPT-4o — a minor mismatch, not a functional bug, since 250 is comfortably below every supported context window.

### 2. Embedding model choice — Pass

**Finding:** Seven embedding providers are supported (`SentenceTransformers`, `OpenAI`, `Cohere`, `Google`, `Ollama`, `Upstage`, `VoyageAI`, plus Weaviate's own embedding service), including a fully local, no-API-key option (`SentenceTransformersEmbedder.py`, default model `all-MiniLM-L6-v2`, with 5 alternative HuggingFace models offered — line 21-33). Critically, the vector store schema is namespaced per embedder: `self.embedding_table[embedder] = "VERBA_Embedding_" + re.sub(...)` (`managers.py:324`) creates a separate Weaviate collection *per embedding model name*, so switching the configured embedder for a new import can't silently write incompatible vectors into the same collection as an older model's — a real, structural safeguard against the most common embedding-space bug.

**Evidence:** `goldenverba/components/embedding/SentenceTransformersEmbedder.py:20-34`, `goldenverba/components/managers.py:169,323-327`.

**Suggested fix:** N/A. Worth documenting explicitly for operators that switching embedders means old documents are *not* automatically re-embedded into the new collection (they simply become unsearchable under the new embedder until re-imported) — the safety net prevents corruption, but doesn't prevent a confusing "my old docs disappeared" support ticket. That's really a documentation gap under Dimension 9, not a bug here.

### 3. Dense-only vs. hybrid retrieval — Moderate

**Finding:** `WindowRetriever`'s "Search Mode" config is a dropdown with exactly one legal value: `values=["Hybrid Search"]` (`WindowRetriever.py:15-20`), and the code that would add alternatives is stubbed with `# TODO Add other search methods` (`WindowRetriever.py:76`). So Verba always does hybrid search — there's no way, even for debugging, to isolate dense-only or sparse-only to check whether hybrid is actually helping for a given corpus. The fusion itself is Weaviate's native hybrid search called with a **hardcoded** `alpha=0.5` in both code paths (`managers.py:799` and `:808`) — a 50/50 dense/sparse weighting that isn't exposed in `WindowRetriever`'s own `InputConfig` block (compare to `Chunk Window` and `Threshold`, which *are* exposed as tunable there, `WindowRetriever.py:33-44`) and has no comment or citation indicating it was validated for Verba's typical corpora.

**Evidence:** `goldenverba/components/retriever/WindowRetriever.py:15-20,76`; `goldenverba/components/managers.py:799,808`.

**Benchmark evidence (see [Method](#method)):** replicating Verba's exact chunking (250/50 tokens) and embedding (`all-MiniLM-L6-v2`) on `ragbench`'s labeled corpus, hybrid (RRF fusion, a different but comparable fusion strategy to Weaviate's alpha-blend) scored **worse on MRR than sparse-alone** (hybrid MRR 0.243 vs. sparse 0.255) and only matched dense-alone on recall@5 (0.278 = 0.278) — i.e., on this query mix, an unweighted/default hybrid fusion isn't a clear win over either single method alone. That's the exact failure mode a fixed, unvalidated fusion weight predicts: RRF/alpha-blending helps when both signals are informative and hurts when one is much stronger for the query type, and a hardcoded weight has no way to adapt. Full numbers: [`../benchmark/results/verba_config_report.md`](../benchmark/results/verba_config_report.md).

**Suggested fix:** Expose `alpha` (or equivalent fusion weight) as a tunable in `WindowRetriever`'s config the same way `Chunk Window`/`Threshold` already are, and add a dense-only/sparse-only option to the "Search Mode" dropdown — even just for admins to A/B against their own corpus. This is a small code change (the dropdown and hardcoded values already exist; it's wiring, not new infrastructure) with an outsized payoff for anyone whose corpus doesn't match whatever corpus 0.5 was chosen for (if any).

### 4. Reranking — Moderate

**Finding:** No reranking component or directory exists anywhere in `goldenverba/components/` — there is no cross-encoder or any second-stage rescoring between Weaviate's hybrid search results and what gets passed to the LLM. This isn't a subtle omission: Verba's own `README.md` feature table lists it explicitly — `| Reranking | planned ⏱️ | Rerank results based on context for improved results |` (`README.md:106`) — alongside `RAG Evaluation | planned ⏱️` (`README.md:107`, see Dimension 8). The maintainers know this gap exists; this finding just puts a number on what it costs.

**Evidence:** `README.md:106` (maintainer-acknowledged roadmap item); absence confirmed by `grep -ri rerank goldenverba/` returning no component code.

**Benchmark evidence:** on the same replicated-config benchmark, adding a cross-encoder reranking pass (`cross-encoder/ms-marco-MiniLM-L-6-v2`, rescoring the hybrid candidate pool) took MRR from **0.243 → 0.349 (+44%)** and recall@5 from **0.278 → 0.389 (+40%)**, at a p50 latency cost of **15.3ms → 157.7ms** (+142ms). That's the single largest quality jump of any retrieval-strategy change measured in this audit — larger than the dense/sparse/hybrid choice itself. Full table: [`../benchmark/results/verba_config_report.md`](../benchmark/results/verba_config_report.md).

**Suggested fix:** Add an optional reranking stage after `WindowRetriever.retrieve()`'s hybrid call and before `combine_context()`, gated behind a config toggle (consistent with Verba's existing "Advanced" retriever pattern) so users on latency-sensitive deployments can opt out. Given the measured +142ms cost, this should ship with an explicit latency-budget callout (see Dimension 6) rather than being silently always-on.

### 5. Citation / source attribution — Moderate

**Finding:** Verba surfaces *document-level* attribution well: retrieved documents render as clickable buttons under each chat answer (`frontend/app/components/Chat/ChatMessage.tsx:100-127`), and a "Context" modal shows the exact raw context string sent to the LLM, chunk by chunk with per-chunk relevance scores (`ChatMessage.tsx:139-151`, populated by `combine_context()` in `WindowRetriever.py:206-221`, which emits `Chunk: {id}` and `High Relevancy: {score}` markers). What's missing is *claim-level* attribution: the generated answer text itself (`ChatMessage.tsx:57-86`, rendered via `ReactMarkdown`) has no inline citation markers tying a specific sentence in the LLM's answer to the specific chunk that supports it — `OpenAIGenerator.prepare_messages()` (`OpenAIGenerator.py:105-125`) hands the LLM a flat context blob and asks it to "Answer this query... with this provided context," with no instruction or output format requesting inline citations, and nothing downstream parses the answer for citation markers even if the model happened to produce them.

**Evidence:** `frontend/app/components/Chat/ChatMessage.tsx:46-98` (answer rendering, no citation markup), `:100-127` (document-level source buttons); `goldenverba/components/retriever/WindowRetriever.py:206-221` (context construction); `goldenverba/components/generation/OpenAIGenerator.py:105-125` (prompt has no citation instruction).

**Suggested fix:** Two independent, additive changes: (1) instruct the generator to cite chunk IDs inline (e.g., `[1]`) in `prepare_messages()`, matching the `Chunk: {id}` markers already present in the context it's given — the data needed for this already flows through the system, it's just not requested from the model; (2) parse those markers in the frontend and render them as clickable links into the existing per-chunk view (`ChunkView.tsx`) rather than only the document-level button grid. This is meaningfully lower effort than it sounds because both halves of the plumbing (chunk IDs in context, a chunk detail view) already exist — it's the citation *instruction and markup*, not new infrastructure, that's missing.

### 6. Latency budget — Moderate

**Finding:** Verba does track elapsed time — but only for **ingestion** stages. `ReaderManager.load()` times each reader call and reports it to the UI via `logger.send_report(..., took=elapsed_time)` (`managers.py:964-988`), and the same pattern repeats for chunking and embedding stages (`managers.py:1035,1112`). There is no equivalent timing anywhere around the **query path** — the WebSocket handler that actually serves user queries, `websocket_generate_stream` (`api.py:203-224`), calls `manager.generate_stream_answer(...)` with no `start_time`/`elapsed_time` wrapper, and `WindowRetriever.retrieve()` likewise has no internal timing. The part of the system users actually wait on synchronously — retrieve + (no rerank) + generate — is the one part with zero latency instrumentation.

**Evidence:** `goldenverba/components/managers.py:964-988` (ingestion timing exists); `goldenverba/server/api.py:203-224` (query-path handler, no timing); `goldenverba/components/retriever/WindowRetriever.py` (no timing anywhere in file).

**Benchmark evidence:** for scale, this audit's own replicated-config benchmark measured p50/p95 retrieval-only latency of 15.3ms/17.3ms for hybrid and 157.7ms/229.7ms for hybrid+rerank (see Dimension 4) — Verba's actual numbers will differ (different retrieval backend, network hop to Weaviate, generation streaming time not included here at all), which is exactly the point: without in-app instrumentation, nobody running Verba knows their own numbers either.

**Suggested fix:** Wrap the retrieval and generation calls in `websocket_generate_stream` with the same `loop.time()` pattern already used for ingestion (`managers.py:964-965`), emit p50/p95 via whatever logging Verba already has, and document a target budget (even a rough one) so "is this response slow?" has an answer other than a user's gut feeling.

### 7. Cost per query — Minor

**Finding:** Six of Verba's eight generator components call billed third-party APIs (OpenAI, Cohere, Google, Upstage, Anthropic, Groq, Novita, AtlasCloud), and the model is freely admin-configurable per deployment (`OpenAIGenerator.py:30-35` lets an admin pick any model the API key has access to, including significantly more expensive ones). None of the generator's streaming response handlers capture token usage: `OpenAIGenerator.generate_stream()` iterates SSE `delta` chunks (`OpenAIGenerator.py:88-103`) but never requests or reads a `usage` field, and no generator anywhere in `goldenverba/components/generation/` computes or logs a per-query cost estimate.

**Evidence:** `goldenverba/components/generation/OpenAIGenerator.py:74-103` (streaming request/response, no usage capture); absence confirmed across all 8 files in `goldenverba/components/generation/`.

**Suggested fix:** Request `stream_options: {"include_usage": true}` (supported by OpenAI-compatible streaming APIs) and multiply by the configured model's published price to log an estimated per-query cost — this is Minor rather than Moderate specifically because Verba is typically self-hosted by a single operator who controls their own API keys and can watch provider-side billing dashboards directly, unlike a multi-tenant SaaS where invisible per-query cost is a much sharper business risk.

### 8. Eval coverage — Critical

**Finding:** The entire test suite is 2 files, 129 lines total: `goldenverba/tests/chunk/test_chunk.py` (30 lines) and `goldenverba/tests/document/test_document.py` (99 lines), both testing chunking/document-parsing mechanics only. There are zero tests exercising retrieval quality (no recall/precision/MRR against any labeled query set), zero tests exercising the hybrid search path end-to-end, and zero tests of generation quality (faithfulness, correctness, or even "does it produce non-empty output"). This matches the maintainers' own roadmap: `| RAG Evaluation | planned ⏱️ | Interface for Evaluating RAG pipelines |` (`README.md:107`) is listed as not yet built. This is rated Critical (the only Critical finding in this audit) because it's the one gap that makes every other dimension's quality invisible over time: without retrieval-quality eval, a regression in chunking, embedding, or the hybrid alpha weighting (Dimension 3) would ship with zero automated signal, caught only if a user happens to notice a bad answer.

**Evidence:** `goldenverba/tests/` (full directory listing: 2 files); `README.md:107`.

**Suggested fix:** This is exactly the gap `ragbench` (Project 1 of this portfolio) is built to fill, and it's a natural fit here specifically because Verba already writes chunks with stable `chunk_id`s per document (`TokenChunker.py`, `chunk_id=split_id_counter`) — the hardest part of building a labeled eval set (a stable ID to label against) already exists. A minimal version: hand-label 15-20 queries against a fixed test corpus (mirroring what this audit did for its own benchmark), run them through `WindowRetriever` in CI, and assert recall@5 doesn't regress below a committed baseline — the same CI-gate pattern `ragbench` already implements (`ragbench eval ... --baseline ... --fail-below`).

### 9. Embedding-space / index versioning consistency — Pass

**Finding:** Already covered under Dimension 2's evidence, but scored independently here since it's a distinct concern: `self.embedding_table[embedder] = "VERBA_Embedding_" + re.sub(...)` (`managers.py:323-327`) means every embedder gets its own Weaviate collection, referenced consistently across all query paths (`managers.py:404,485,597,622,649,776,820,923,944` all look up `self.embedding_table[embedder]` rather than a shared collection name). A model swap cannot silently corrupt an existing index by mixing vector spaces — the worst case is old documents becoming unsearchable under the new embedder until re-imported, which is a UX/documentation gap, not a data-integrity bug.

**Evidence:** `goldenverba/components/managers.py:169,323-327` and all 10 call sites referencing `self.embedding_table[embedder]`.

**Suggested fix:** N/A structurally. Documentation-only improvement: surface in the UI when a document exists under a *different* embedder's collection than the currently active one, so "why did my document disappear" isn't a support-forum question.

### 10. Retrieval failure & degradation handling — Moderate

**Finding:** Zero-result retrieval is handled honestly and explicitly: `WindowRetriever.retrieve()` checks `if len(chunks) == 0: return ([], "We couldn't find any chunks to the query")` (`WindowRetriever.py:78-79`) rather than silently handing the LLM an empty context and letting it hallucinate a confident answer — this is good practice and matches the checklist's "Pass" bar for the zero-result case specifically. What's not covered: the query-path WebSocket handler (`api.py:203-224`) has a broad `except` around the whole generation loop (`api.py` — generic error handling wraps the call) but no per-stage timeout on the retrieval or generation calls themselves, so a hung Weaviate connection or a stalled LLM API response has no visible timeout distinct from "the whole request eventually fails or hangs indefinitely." Distinct from the empty-result case (handled well), this is about slow/hung dependencies, which aren't addressed.

**Evidence:** `goldenverba/components/retriever/WindowRetriever.py:78-79` (good: explicit empty-result handling); `goldenverba/server/api.py:203-224` (no per-call timeout on the retrieval/generation path).

**Suggested fix:** Add explicit `asyncio.wait_for(...)` timeouts around the retrieval and generation calls in `websocket_generate_stream`, with a distinct user-facing message for "timed out" vs. the existing "no chunks found" vs. a genuine error — three different failure modes currently look similar to a user (no answer, no data) but call for different mitigations.

### 11. Data freshness & re-ingestion — Minor

**Finding:** Per-document management exists — the file explorer supports deleting individual documents, and re-importing a changed file creates fresh chunks under a new import job (documents are ingested per-file via `FileConfig`, not as one monolithic corpus blob) — but there's no scheduled or triggered re-ingestion mechanism: nothing watches a source location for changes, and refreshing a document is a fully manual "delete and re-upload" operator action, consistent with Verba's design as an interactively-operated tool rather than a continuously-synced pipeline.

**Evidence:** `goldenverba/server/api.py` (per-document delete/import endpoints operate on individual `FileConfig`/document UUIDs, not corpus-wide batch operations).

**Suggested fix:** N/A as a bug — this is a reasonable scope choice for an interactive tool, not a gap, and is rated Minor rather than Moderate for exactly that reason. Worth documenting explicitly as a scope boundary for anyone evaluating Verba as infrastructure behind a continuously-updated document source (e.g., a wiki or ticketing system) rather than an operator-curated corpus.

### 12. Access control / retrieval-time filtering — Moderate

**Finding:** Verba has no per-user identity or authentication model — `Credentials` (`server/types.py:6-9`) is a *deployment* credential (which Weaviate instance to connect to, with what API key), not an end-user login; the "Login" screen (`frontend/app/components/Login/LoginView.tsx`) is a deployment-target picker (Weaviate Cloud / Docker / Local / Custom), not a user-authentication flow. `QueryPayload.labels: list[str]` (`server/types.py:188`) and `document_uuids` are used directly as retrieval filters (`api.py:431`, `WindowRetriever.retrieve(..., labels, document_uuids)`) with no check that the requesting party is authorized to query under those labels — because there's no requesting-party identity to check them against. For Verba's primary use case (a single operator or trusted team pointed at their own Weaviate instance) this is a reasonable and consistent design, not a bug. It becomes a real risk specifically if Verba is deployed as shared infrastructure over a corpus mixing content of different sensitivity (e.g., public docs + internal docs) under the assumption that `labels`/document filtering provides any security boundary between users hitting the same deployed instance — it doesn't, and nothing in the README states that assumption explicitly.

**Evidence:** `goldenverba/server/types.py:6-9,185-188` (no user identity in the payload model); `goldenverba/server/api.py:431` (labels passed straight through to the retrieval filter).

**Suggested fix:** Not a code fix — a documentation fix: state explicitly in the README/deployment docs that Verba has no per-user access control and that any deployment shared across users with different data-sensitivity needs requires a reverse-proxy-level auth layer in front of it, or per-Weaviate-instance isolation per team. This is rated Moderate rather than Critical because it's a scope/documentation gap rather than a broken enforcement mechanism — but it's the kind of gap that bites teams who reasonably assume a UI feature called "Filtering" implies an access boundary.

## Reproduce this benchmark

```bash
# from the ragbench repo (sibling project in this portfolio)
pip install -e .

# ingest Pride and Prejudice at Verba's default chunking + embedding config
ragbench ingest fixtures/docs --out /tmp/verba_repl_idx \
  --chunk-size 250 --overlap 50 --model all-MiniLM-L6-v2

# evaluate dense / sparse / hybrid / hybrid+rerank against the remapped,
# hand-labeled query set (see ../benchmark/README.md for how remapping works)
ragbench eval /tmp/verba_repl_idx \
  --queries ../rag-pipeline-audit-checklist/benchmark/fixtures/queries_verba_config.jsonl \
  --k 5,10 --rerank \
  --out result.json

ragbench report result.json --format md
```

Full raw output (every retrieved chunk, per query, per retriever) is committed at [`../benchmark/results/verba_config_eval.json`](../benchmark/results/verba_config_eval.json); the rendered table is at [`../benchmark/results/verba_config_report.md`](../benchmark/results/verba_config_report.md). See [`../benchmark/README.md`](../benchmark/README.md) for exactly how the query labels were derived and why a straight re-use of `ragbench`'s own committed query set wasn't valid here (chunk IDs shift when chunk size changes).

## Edge cases & limitations of this audit

- **Repo drift:** this audit is pinned to commit `70b6cfb8ef59c9f178ffccfaf3aadcf737757a18` (2026-06-08). Verba is actively maintained; if reranking or an eval harness has since been added, that's a Verba team win this audit would be glad to be outdated by — re-check the current `main` before treating any finding as still current.
- **Benchmark scope:** the quantitative numbers in this report measure `ragbench`'s dense/sparse/hybrid/rerank implementations under Verba's *configuration choices* (chunk size, overlap, embedding model), on a different corpus (public-domain English fiction) than whatever a real Verba deployment indexes. They are not a live measurement of Verba's own Weaviate-backed hybrid search or its RRF/alpha-blend internals specifically — that would require standing up Weaviate and is out of scope for a free public audit (see Non-Goals). The 12-dimension code-reading findings (chunking, citations, latency, cost, eval, versioning, failure handling, freshness, access control) are not affected by this limitation; only Dimensions 3 and 4's *quantitative* evidence carries this caveat, and both findings say so explicitly above.
- **Tone:** every finding above is written to be actionable and specific, not a takedown — Verba's own README already discloses two of this audit's biggest findings (reranking and eval coverage) as roadmap items, which is exactly the kind of transparency this audit tries to reward by giving credit where the codebase earns it (Dimensions 1, 2, 9, and the zero-result handling in Dimension 10 all score well).

## What a paid audit adds

Everything above is free, public, and complete — the full checklist, every finding, every severity, every piece of evidence. That's deliberate: you shouldn't have to pay to find out what an audit looks like.

What you can't get from a public audit of someone else's open-source project is an audit of **your own system**, with:

- Your actual corpus and query distribution — the benchmark numbers above are from *Pride and Prejudice*, not your documents. Real numbers on your data are the whole point.
- Your actual retrieval stack measured directly (not a configuration replication) — if you're running pgvector, Elasticsearch, Pinecone, or a custom retriever, the audit runs against the real thing.
- Findings on the parts of your system that aren't open source: internal auth/tenancy model, real query logs, real cost data, real latency under your real traffic.
- A live walkthrough and a prioritized remediation plan ordered by your business risk, not a generic severity scale.

If this is useful and you have your own RAG system you'd like audited this way, reach out — hamzaouadid@gmail.com.
