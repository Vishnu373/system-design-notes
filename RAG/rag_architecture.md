## RAG (Retrieval-Augmented Generation)

- An LLM only knows its training data. RAG fetches relevant text at query time and puts it in the prompt.
- `answer = LLM(question + top_k_relevant_chunks(question))`

What it solves:
- Stale knowledge, private data, hallucination (answers become grounded and citable).

RAG vs fine-tuning:
- RAG supplies **facts** (easy to update — just re-index).
- Fine-tuning teaches **style/behavior**.

---

## The Two Pipelines

```
OFFLINE (indexing)
Source -> Parse -> Chunk -> Enrich metadata -> Embed -> Index (vector index + BM25 keyword index)

ONLINE (query)
Query (user input) -> Transform -> Retrieve (hybrid search - keyword + semantic search) -> Rerank -> Build context -> Generate + cite
```

---

## Offline Components

### Parse

- Turns raw files into clean text. (extraction + cleanup)
- Options:
  - plain extractors
  - layout-aware parsers (tables, headers)
  - OCR
  - vision models.
- **Garbage in = garbage out** — every later step works on the parser's output. Nothing downstream can recover what parsing destroyed.
  - Two-column PDF read across → sentences interleaved.
  - Table flattened (`Plan Price Basic 10 Pro 25`) → can't tell which price is which.
  - Repeated headers/footers → noise in every embedding.
  - Scanned PDF without OCR → empty text, doc invisible.
- Debugging bad RAG? Look at the raw parsed chunks first.

### Chunk

- Splits docs into retrievable units. Default: structure-aware, ~300–800 tokens.
- Details: [chunking.md](chunking.md)

### Enrich

- Attach metadata: source, title, section path, date, author, **ACL**, doc type.
- Enables filtering (date, permissions, product).
- Contextual prefix ("This chunk is from the 2024 refund policy, section 3…") improves retrieval of out-of-context chunks.

### Embed

- Turns each chunk into a vector (list of numbers); similar meaning → similar numbers.
- Details: [embeddings.md](embeddings.md)

### Index

- Stores vectors for fast similarity search (ANN, e.g. HNSW), plus a BM25 keyword index for hybrid search.
- Details: [vector_indexes.md](vector_indexes.md)

---

## Online Components

### Query Transform

- Anything done to the query before search. Usually a small, fast LLM — but not only rewriting.

| Type | Example | By |
|---|---|---|
| Rewrite (multi-turn) | "what about Q3?" → "Q3 refund policy" | LLM |
| Expand | "k8s" → "k8s kubernetes" | Dictionary/LLM |
| Extract filters | "2024 travel policies" → query + `year=2024` | LLM (structured output) |
| Route | Docs vs SQL vs chit-chat (no retrieval) | Classifier/LLM |
| Spell fix | "refnd polcy" → "refund policy" | Rules/LLM |
| Decompose / HyDE | Below | LLM |

- Multi-turn chat → rewriting is mandatory. Each LLM step adds ~200–800ms.

HyDE (Hypothetical Document Embeddings):
- Problem: questions and docs are worded differently ("how do I reset 2FA?" vs "To reset two-factor authentication, navigate to…").
- LLM writes a **fake answer** → embed it → search. Answer-to-answer similarity matches better.
- Fake answer can be wrong; it only needs the right vocabulary/shape.
- Cost ~0.5–1s. Risk: misleading terms if LLM doesn't know the domain. Use for short/vague queries.

Decomposition:
- Split a complex question into sub-questions; retrieve for each. A compound query's embedding lands *between* topics and retrieves neither well.
- Parallel: "Compare Q2 vs Q3 refund policy" → two independent searches.
- Sequential (multi-hop): "Who manages the team that owns billing?" → find team → find its manager. Slower; borders on agentic RAG.

### Retrieve

| Type | Good at | Misses |
|---|---|---|
| Dense (vector) | Meaning, paraphrase | Exact terms: "E4021", "SKU-88123" |
| Sparse (BM25) | Exact terms, names, IDs | Paraphrase |
| **Hybrid** | Both — merge with Reciprocal Rank Fusion | — |

- **Default to hybrid.** Retrieve wide (top 50–100).

### Rerank

- Re-scores the ~50 retrieved chunks carefully (cross-encoder by default) so the best 3–10 go to the LLM.
- Details: [reranking.md](reranking.md)

### Build Context

- Dedupe, order by relevance, expand to parent chunks, fit token budget, attach source IDs.
  - Dedupe = drop duplicate/near-duplicate chunks (e.g. same chunk found by both keyword and vector search) so they don't waste context.
- Fewer, better chunks win — LLMs ignore the middle of long contexts ("lost in the middle").

### Generate

- Prompt: "Answer only from context, cite [doc_id], say 'I don't know' if not present."
- Stream tokens to cut perceived latency.

### Guardrails / Verify

- Citation check (does the cited chunk support the claim?), groundedness scoring, PII filtering.
- Required when faithfulness matters (legal, medical, finance, customer-facing).

---

## Cross-Cutting

- **Access control** — filter by user ACL *at retrieval time*. A leaked chunk in the prompt = a leaked doc.
- **Freshness** — incremental re-indexing (CDC/webhooks), delete chunks of removed docs, versioned indexes.
  - Webhook = source app calls your URL when a doc changes ("page 4821 updated") → re-index just that doc. For SaaS tools you don't own.
  - CDC (Change Data Capture) = read every insert/update/delete from the database's change log and stream it to the indexer. For databases you own.
- **Evaluation** — retrieval (recall@k, MRR) separately from generation (faithfulness, relevance). Golden set of question → expected source.
  - Recall = of all the right chunks, how many did we find? (missed nothing?). 
  - Precision = of what we returned, how much was right? (no junk?)
  - Retrieval aims for high recall; the reranker fixes precision.
- **Caching** — query embeddings, semantic answer cache, prompt caching.
- **Observability** — log query, chunk IDs, scores, answer → tell retrieval failures from generation failures.

---

## Choosing Components

- Start naive: `parse → fixed chunk → embed → vector top-5 → LLM`.
- Add a component only to fix an observed failure — each costs latency, money, complexity.

| Symptom | Cause | Add |
|---|---|---|
| Misses codes/names/IDs | Dense-only | Hybrid |
| Right doc in top-50, not top-5 | Weak ranking | Reranker |
| Follow-ups retrieve garbage | Query lacks context | Query rewriting |
| Multi-part questions half-answered | One retrieval can't cover both | Decomposition / multi-query |
| Right chunk, answer lacks context | Chunks too small | Parent-child |
| Tables/numbers wrong | Bad parsing | Layout-aware parser |
| Outdated versions retrieved | No time awareness | Date metadata + filter/boost |
| Users see forbidden docs | No permission filter | ACL metadata filter |
| Confident wrong answers | Ungrounded generation | Strict prompt + citation check |
| Can't tell why it fails | No measurement | Eval set + tracing |

Strong default: structure-aware chunking + metadata + **hybrid + reranker** + citations + eval.

---

## Beyond Basic RAG

- **Agentic RAG** — LLM decides whether/what/how often to retrieve (tool-calling loop). Complex research; slower, harder to control.
- **GraphRAG** — entity/relationship graph over corpus. "Themes across all docs", multi-hop entity questions.
- **Long context instead** — small corpus (< ~100–200 pages) → put it all in the prompt with prompt caching. Sometimes the best RAG is no RAG.

