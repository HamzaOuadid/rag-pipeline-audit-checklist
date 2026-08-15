# RAG Pipeline Audit Checklist

A reusable, standalone checklist for evaluating a retrieval-augmented generation (RAG) system. Use it on your own codebase, or read [`../audit/verba-audit-report.md`](../audit/verba-audit-report.md) to see it applied end-to-end to a real, popular open-source project.

This checklist is not a generic "best practices" list. Every item names a **concrete way to check it** — a command to run, a file to grep, a config to read — because "do you have good chunking?" is not an answerable question and "what's your chunk size, and does it respect sentence boundaries?" is.

## How to use this

1. Work through the 12 dimensions in order. For each, do the check under **How to assess**, then rate it against that dimension's **severity rubric**.
2. Every finding needs an evidence artifact: a file path + line number, a benchmark number, a screenshot, or a log line. A finding without evidence is a guess, not an audit.
3. Log findings in the shape: `dimension | finding | severity | evidence | suggested fix` — see [`../audit/verba-audit-report.md`](../audit/verba-audit-report.md) for a worked example of this format.
4. Severities are comparable *within* a dimension, not necessarily across dimensions — a critical citation bug and a critical latency bug aren't the same magnitude of business risk. Use severities to triage within each dimension, and use judgment (or the reader's own risk tolerance) to decide which dimension matters most for a given system.

## Severity scale (used across every dimension)

| Severity | Meaning |
|---|---|
| **Critical** | Actively produces wrong answers, silent data loss, or a security/privacy leak. Fix before the next release. |
| **Moderate** | Measurably degrades quality, cost, or reliability, but the system still basically works. Fix on a normal roadmap cadence. |
| **Minor** | A gap that matters at scale or under adversarial conditions but isn't hurting anyone today. Track it, don't block on it. |
| **Pass** | Assessed and found adequate for the system's stated scope. Still worth recording — "we checked, it's fine" is a finding too. |

## The 12 dimensions

### 1. Chunking strategy

**Description:** How source documents are split into retrievable units, and whether the split respects the structure of the content (sentences, sections, code blocks) rather than cutting mid-thought.

**How to assess:**
- Find the chunker(s) in the codebase. Is chunk size measured in characters, words, or tokens (of which tokenizer)? Read the default chunk size and overlap.
- Check whether chunking is format-aware (markdown/code/HTML get different treatment than plain prose) or one-size-fits-all.
- Pull 5-10 real chunks from the index and read them. Do any end mid-sentence in a way that would confuse a retriever or a reader?
- Check whether overlap is large enough to avoid losing context at a boundary but not so large that near-duplicate chunks inflate the index and dilute retrieval scores.

**Severity rubric:**
- *Critical:* chunk boundaries routinely split the unit of meaning needed to answer real user questions (e.g., splitting a table row from its header), and this is demonstrated with a specific example.
- *Moderate:* chunking is naive (fixed-size, no structure awareness) for a corpus where structure matters (code, tables, legal clauses), but no fabricated-answer example was found.
- *Minor:* chunking is reasonable but not tuned — e.g., no format-specific handling for a corpus that's overwhelmingly one format anyway.
- *Pass:* chunking is structure-aware for the corpus's actual content, with sane, documented defaults.

### 2. Embedding model choice

**Description:** Which embedding model is used, whether it's appropriate for the domain and language, and whether the choice is pluggable or hardcoded.

**How to assess:**
- Identify the default embedding model and its dimensionality, context window, and training domain (general web text vs. code vs. domain-specific).
- Check whether the model choice is configurable, and whether switching it is safe (does the system re-embed the whole corpus, or silently mix embedding spaces?).
- If the corpus has a specialized vocabulary (legal, medical, code), check whether a general-purpose model was validated against it or just assumed to work.

**Severity rubric:**
- *Critical:* embedding spaces from two different models are silently mixed in the same index/search (a similarity comparison between incompatible vector spaces returns meaningless scores).
- *Moderate:* a general-purpose model is used for a domain where it's known to underperform (e.g., dense code search with a prose-only model), with no evaluation to check.
- *Minor:* model choice is reasonable but not benchmarked against alternatives for this corpus.
- *Pass:* model choice is appropriate for the domain, and embedding-space consistency is structurally enforced (e.g., namespaced by model name).

### 3. Dense-only vs. hybrid retrieval

**Description:** Whether retrieval combines dense (semantic/vector) search with sparse (lexical/keyword, e.g. BM25) search, and how they're fused.

**How to assess:**
- Determine whether the system supports sparse retrieval at all. If it does hybrid, find the fusion method (RRF, weighted linear combination, learned) and whether the fusion weight is tunable or hardcoded.
- Run (or find) a benchmark comparing dense-only vs. hybrid recall/precision/MRR on a labeled query set. Rare-term, proper-noun, and exact-phrase queries are the ones that most expose a dense-only gap.
- If hybrid is used with a fixed fusion weight, check whether that weight was ever validated against dense-only/sparse-only baselines for this corpus, or just left at a library default.

**Severity rubric:**
- *Critical:* dense-only retrieval on a corpus with exact-match-sensitive content (IDs, names, error codes) with no fallback, demonstrated to miss retrievable exact matches.
- *Moderate:* hybrid is implemented but the fusion weight is hardcoded with no evidence it was tuned for this corpus, and no ablation exists to know if it's even better than either method alone.
- *Minor:* hybrid is implemented and reasonable, but the system provides no way to isolate/compare dense vs. sparse vs. hybrid to verify the combination is actually helping.
- *Pass:* retrieval strategy is chosen with an ablation/benchmark backing the decision for this corpus's query distribution.

### 4. Reranking

**Description:** Whether a second-stage reranker (typically a cross-encoder) rescoring the initial retrieval candidates is used to improve precision at the top of the ranked list.

**How to assess:**
- Check whether any reranking stage exists between initial retrieval and passing chunks to the LLM.
- If reranking exists, identify the model and whether it degrades gracefully (falls back to unreranked order) if the reranker is unavailable, vs. hard-failing the whole query.
- If reranking doesn't exist, run a benchmark with and without a standard cross-encoder reranker on a labeled query set to quantify the actual recall/MRR uplift for this corpus — "we should add reranking" is a much stronger recommendation with a number attached than as a bare opinion.
- Check the added latency cost of reranking against the system's latency budget (see dimension 6) — reranking is a real quality/latency tradeoff, not a free win.

**Severity rubric:**
- *Critical:* not applicable to a missing reranker itself, but is applicable if a reranker exists and its failure mode crashes the query path entirely instead of degrading.
- *Moderate:* no reranking stage exists, and a benchmark shows a meaningful (double-digit percent) MRR/recall@k improvement is available for this corpus at an acceptable latency cost.
- *Minor:* no reranking stage exists, but the corpus/query distribution doesn't show a strong benchmarked case for it, or the added latency would blow the system's stated budget.
- *Pass:* reranking is implemented, benchmarked, and degrades gracefully on failure.

### 5. Citation / source attribution

**Description:** Whether the system tells the user (or a downstream caller) *which* retrieved chunk(s) support *which part* of the generated answer, at a granularity a reader could actually verify.

**How to assess:**
- Trace what the UI/API actually returns alongside a generated answer: nothing, a list of source documents, a list of source chunks, or inline citation markers tied to specific sentences/claims in the answer text.
- Test with a multi-fact query spanning 2+ source chunks: can a reader tell which chunk backs which specific claim, or only that "some subset of these documents was involved"?
- Check whether citations point to something a user can actually open and verify (a real document/page/line), or just an opaque internal chunk ID.

**Severity rubric:**
- *Critical:* no source attribution at all — answers are presented as fact with no way to verify or trace them back to source material.
- *Moderate:* document-level attribution exists (a source list) but no claim-level mapping — a reader can't tell which specific sentence in the answer is backed by which specific chunk, so multi-fact answers can't be spot-checked without re-reading everything.
- *Minor:* claim-level citation exists but link targets are imprecise (e.g., points to a whole document instead of a passage).
- *Pass:* every claim in a generated answer is traceable to a specific, openable source passage.

### 6. Latency budget

**Description:** Whether query-time latency (retrieval + reranking + generation, not ingestion) is measured, has a stated target, and is monitored against that target.

**How to assess:**
- Search the codebase for timing instrumentation around the actual query path (retrieval call, reranker call, generation call) — not ingestion/indexing timing, which is a different budget entirely.
- Check whether p50/p95/p99 are captured anywhere (logs, metrics, a dashboard) or whether latency is invisible until a user complains.
- If a reranking or multi-hop retrieval step exists, check whether its added latency was measured and weighed against a stated budget, or just added because it improves quality on paper.

**Severity rubric:**
- *Critical:* no latency visibility at all for the query path, and no p95/timeout guard, meaning a slow retriever or a hung LLM call can silently degrade the user-facing product with no alerting.
- *Moderate:* latency exists in ingestion logs but not for the query path itself — the part users actually wait on is unmeasured.
- *Minor:* query latency is logged but no target/budget is documented anywhere, so "is 300ms acceptable?" has no answer.
- *Pass:* query-path latency is measured (p50/p95 at minimum), a budget is documented, and there's an alert or gate tied to it.

### 7. Cost per query

**Description:** Whether the system tracks or estimates the dollar cost of a query (embedding calls, reranker calls, LLM generation tokens), especially when model choice is admin-configurable.

**How to assess:**
- Check whether token usage (prompt + completion tokens) from LLM API responses is captured anywhere, and whether it's converted to a cost estimate.
- If the system lets an admin swap in a more expensive model (e.g., a bigger LLM, a paid embedding API) via config, check whether the cost implication is surfaced anywhere before or after that choice.
- Check whether reranking (an extra model call on every query) has its incremental cost accounted for anywhere, since it's a pure cost adder on top of the base retrieve+generate cost.

**Severity rubric:**
- *Critical:* cost-bearing model swaps are possible with zero visibility into the resulting per-query cost change, on a system handling meaningful query volume.
- *Moderate:* no per-query cost tracking exists anywhere, on a system where the LLM/embedding calls are billed APIs (not self-hosted, zero-marginal-cost models).
- *Minor:* cost isn't tracked per-query, but the deployment model makes it a bounded, known cost (e.g., self-hosted, fixed-price infra).
- *Pass:* per-query cost is estimated/logged and visible to whoever owns the budget.

### 8. Eval coverage

**Description:** Whether retrieval quality (recall/precision/MRR against labeled queries) and/or generation quality (faithfulness, correctness) are covered by automated, repeatable tests — not just manual spot-checks during development.

**How to assess:**
- Search the test suite for anything that runs a labeled query set through retrieval and checks recall/precision/MRR against ground truth, rather than just testing that functions don't throw.
- Check whether there's a CI-gated regression check — does a retrieval-quality regression fail a build, or only get caught if someone happens to look?
- Check for any generation-quality evaluation (faithfulness/groundedness checks, LLM-as-judge, or even manual golden-answer comparison) versus zero evaluation of what the LLM actually outputs.

**Severity rubric:**
- *Critical:* zero eval coverage for both retrieval and generation quality, on a system already in production use — regressions are invisible until a user reports a bad answer.
- *Moderate:* zero automated retrieval-quality eval exists (recall/precision/MRR against a labeled set), even though the rest of the codebase has reasonable test coverage for correctness/parsing.
- *Minor:* retrieval eval exists but isn't CI-gated (a human has to remember to run it), or covers only a narrow slice of query types.
- *Pass:* labeled-query retrieval eval exists, is automated, and is gated in CI against a committed baseline.

### 9. Embedding-space / index versioning consistency

**Description:** What happens when the embedding model, chunking parameters, or schema changes — does the system prevent stale or incompatible vectors from silently corrupting search results?

**How to assess:**
- Check whether the vector store schema/collection is namespaced or versioned by embedding model name (and ideally chunking config), so changing the model can't silently compare incompatible vectors.
- Simulate (or trace through code) what happens if the embedding model is swapped mid-life of an index: does old data get re-embedded, quarantined, or silently mixed with the new model's vectors?
- Check whether there's any detectable "index is stale relative to source documents" signal (e.g., a document changed but wasn't re-ingested).

**Severity rubric:**
- *Critical:* an embedding model or chunking-config change can silently mix incompatible vector spaces in the same searchable collection with no error or warning.
- *Moderate:* re-embedding after a model change is a fully manual, undocumented process with no tooling to detect what's stale.
- *Minor:* versioning exists structurally but isn't documented for operators, so the safety is accidental rather than designed.
- *Pass:* index/schema is versioned by embedding config, and there's a documented or tooled re-embedding path.

### 10. Retrieval failure & degradation handling

**Description:** What the system does when a dependency fails or returns nothing — an empty result set, an unreachable reranker/embedding model, a timeout — versus crashing the whole query.

**How to assess:**
- Trace the code path for a query that retrieves zero chunks: does the system say so honestly, or does it silently pass an empty context to the LLM (which will likely hallucinate a confident-sounding answer anyway)?
- If there's a reranker or any optional enhancement stage, check what happens if that model fails to load or times out — does the query fail entirely, or fall back gracefully to the pre-enhancement result?
- Check for query-level timeouts on the retrieval and generation calls, and what the user sees if one fires.

**Severity rubric:**
- *Critical:* an empty or failed retrieval silently produces a confident LLM answer with no warning that no relevant material was found (the classic "hallucinate when you have nothing" failure).
- *Moderate:* an optional stage's failure (reranker, secondary retriever) crashes the whole query instead of degrading to the next-best available path.
- *Minor:* failure handling exists but isn't user-visible (logged only, no signal in the response that something degraded).
- *Pass:* empty/failed retrieval is surfaced honestly, and optional-stage failures degrade gracefully with a visible signal.

### 11. Data freshness & re-ingestion strategy

**Description:** How the index stays in sync with the underlying source documents as they're added, edited, or deleted.

**How to assess:**
- Check whether there's an incremental ingestion path (update just the changed documents) or whether any update requires a full re-index.
- Check whether deleting/editing a source document actually removes/updates its chunks in the index, or leaves orphaned stale chunks retrievable forever.
- Check whether there's any scheduled or triggered re-ingestion, or whether freshness is entirely manual/best-effort.

**Severity rubric:**
- *Critical:* deleted or corrected source documents remain fully retrievable and citable from stale chunks indefinitely.
- *Moderate:* updates require a full re-index with no incremental path, making freshness expensive enough that it won't happen often in practice.
- *Minor:* incremental updates work but aren't automated/scheduled — freshness depends on someone remembering to trigger it.
- *Pass:* incremental ingestion exists and stale/deleted content is reliably removed from the index.

### 12. Access control / retrieval-time filtering

**Description:** For any multi-tenant or permission-scoped corpus, whether retrieval enforces who's allowed to see which chunks — not just at the UI layer, but at the actual search query.

**How to assess:**
- If the system supports multiple users/tenants/permission levels over the same corpus, check whether retrieval queries are filtered by permission at the database/vector-store level, or whether filtering happens only in the UI after retrieval already returned everything.
- Check whether metadata used for filtering (labels, document ownership, ACLs) is enforced server-side and can't be bypassed by a client-supplied parameter.
- If the corpus is genuinely single-tenant with no access control requirement, this dimension can be marked N/A — but that should be an explicit, stated assumption, not a silent gap.

**Severity rubric:**
- *Critical:* retrieval returns chunks the requesting user/tenant isn't authorized to see, and enforcement (if any) happens only client-side after the leak already occurred server-side.
- *Moderate:* filtering exists but relies on a client-supplied value that isn't independently verified server-side.
- *Minor:* filtering is correct but undocumented, making it easy for a future change to accidentally bypass it.
- *Pass:* retrieval-time filtering is enforced server-side against a verified identity/permission, or the corpus is explicitly single-tenant with that assumption documented.

## Scorecard template

Copy this table into your own audit. One row per dimension; severities as defined above.

| # | Dimension | Finding | Severity | Evidence | Suggested fix |
|---|---|---|---|---|---|
| 1 | Chunking strategy | | | | |
| 2 | Embedding model choice | | | | |
| 3 | Dense-only vs. hybrid | | | | |
| 4 | Reranking | | | | |
| 5 | Citation / source attribution | | | | |
| 6 | Latency budget | | | | |
| 7 | Cost per query | | | | |
| 8 | Eval coverage | | | | |
| 9 | Embedding-space / index versioning | | | | |
| 10 | Retrieval failure & degradation | | | | |
| 11 | Data freshness & re-ingestion | | | | |
| 12 | Access control / retrieval-time filtering | | | | |

See [`../audit/verba-audit-report.md`](../audit/verba-audit-report.md) for this table filled in against a real codebase.
