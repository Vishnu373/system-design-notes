## Reranking

- A second, more careful scoring pass over the chunks that retrieval found.
- Retrieval finds ~50 **possibly** relevant chunks fast. The reranker reorders them so the **truly** relevant ones are on top, and only the top 3–10 go to the LLM.

### Why two stages?

Analogy: hiring. A recruiter skims 1,000 resumes in an hour to pick 50 (fast, rough). Interviewers then spend real time on those 50 to pick 5 (slow, careful). You can't interview all 1,000.

```
Millions of chunks
      | retrieval (fast, rough)      ~10–50ms
      v
   top 50
      | rerank (slow, careful)       ~50–200ms
      v
   top 5  --> LLM
```

---

## Why Retrieval Alone Isn't Precise

- Embedding search is a **bi-encoder**: each chunk is turned into a vector **before** any question exists. The query is embedded separately, and only the two vectors are compared.
- So a whole chunk gets squeezed into one vector without knowing what will be asked → details get lost.

Example — query: *"Can contractors get a refund?"*
```
Retrieval order (by vector similarity):
  1. "Employees can get a refund within 30 days..."      <- similar words, wrong group
  2. "Refund requests go through the finance portal..."
  3. "Contractors are not eligible for refunds..."       <- the actual answer
```
- All three are "about refunds", so their vectors are close. The vector can't tell that #3 answers the question about **contractors**.

---

## Reranker Types

### 1. Cross-encoder (the default)

- Reads the query and the chunk **together**, as one input, and outputs a relevance score (e.g. 0–1).
- Every word in the query can be compared with every word in the chunk → catches details like "contractors" vs "employees", negation, exact conditions.
```
[ "Can contractors get a refund?" + "Contractors are not eligible..." ] -> 0.94
[ "Can contractors get a refund?" + "Employees can get a refund..."  ] -> 0.21
```
- Catch: it needs the query, so nothing can be precomputed. One model call per (query, chunk) pair → only affordable on ~20–100 candidates, never on millions.
- Latency: ~50–200ms for 50 chunks on a GPU (batched).

| | Bi-encoder (retrieval) | Cross-encoder (rerank) |
|---|---|---|
| Sees query and chunk | Separately | Together |
| Precompute chunks? | Yes | No |
| Speed | Searches millions in ms | ~50 chunks in ~100ms |
| Accuracy | Rough | High |

### 2. Fine-tuned cross-encoder

- Same model, further trained on your own data: (query, chunk users clicked / marked helpful).
- Use when your domain has jargon a general model doesn't know, and you have labeled data.

### 3. LLM as reranker

- Give an LLM the query + candidate chunks and ask it to score or sort them.
  - Pointwise: "Rate how relevant this chunk is, 0–10" — once per chunk.
  - Listwise: "Here are 20 chunks; return them ordered by relevance" — one call.
- Better at reasoning: "does this chunk actually **answer** the question, or just mention the topic?"
- Can follow custom rules in the prompt: "prefer the newest version", "prefer official policy over chat messages".
- Cost: 50 chunks x 500 tokens = ~25k tokens per query, ~1–3s. Expensive at high traffic.

---

## Do You Need One?

Measure with an eval set (questions + correct chunk):

| What you see | Meaning | Action |
|---|---|---|
| Correct chunk in top 50, but not in top 5 | Retrieval found it, ranked it badly | **Add a reranker** |
| Correct chunk not in top 50 at all | Retrieval missed it | Reranker can't help — fix chunking, embeddings, or add hybrid search |
| Correct chunk already in top 5 | Ranking is fine | Skip it, save latency |

---

## How to Choose

| Option | Latency (50 chunks) | Cost | Pick when |
|---|---|---|---|
| None | 0 | 0 | Top 5 already good, or very tight latency |
| **Cross-encoder** | ~50–200ms | Low | **Default for most systems** |
| Fine-tuned cross-encoder | Same | Training effort | Domain jargon + labeled data |
| LLM reranker | ~1–3s | High | Low traffic, high stakes (legal, medical) |
| Cross-encoder → LLM on top 10–20 | Both | Medium–high | Need the best quality, can afford ~1–2s |

Hosted reranker API vs self-hosted model: same trade-off as embeddings — convenience vs data privacy and cost at scale.

---

## Knobs

- **Candidates to rerank** (20–100): more = better chance the right chunk is in the pool, but cost grows linearly.
- **Final top-k to LLM** (3–10): more = more context, but more tokens and more noise.
- **Score threshold**: drop chunks below a minimum score. If nothing passes → answer "I don't know" instead of guessing.
- **Boosts**: combine the relevance score with other signals, e.g. `final = relevance + small bonus for recent docs`.

---

## Common Mistakes

- Reranking too few candidates (e.g. 10) → the right chunk was never in the pool.
- Chunks longer than the reranker's input limit (often ~512 tokens) → the end gets cut off silently, so the reranker never sees it.
- Adding a reranker to fix bad retrieval → it only reorders; it can't find what retrieval missed.
