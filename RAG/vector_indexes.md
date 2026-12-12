## Vector Indexes

- A data structure for quickly finding the vectors **closest** to a query vector.
- Same idea as a database index ([indexing.md](../indexing.md)): avoid scanning everything.

### The problem

- Brute force (a "flat" index): compare the query to every stored vector.
- 10M chunks x 1536 numbers = ~15 billion multiplications **per query**. Too slow.
- Fine for small data (< ~100k vectors) — just do brute force.

### The fix: ANN (Approximate Nearest Neighbor)

- Don't check everything; check only the likely candidates.
- Might miss a few true matches, but 100–1000x faster.
- **Recall** = of the true top 10, how many did ANN find? (e.g. 9/10 = 90%)
- Every ANN index trades **speed vs recall vs memory**.

---

## HNSW (Hierarchical Navigable Small World)

Analogy: driving to a house. Take the highway to the right city, main roads to the right area, then local streets to the door.

How it works:
- Each vector is connected to its nearest neighbors, forming a graph.
- The graph has layers: top layers have few vectors with long-distance links (highways), bottom layer has all vectors with short links (streets).
```
Layer 2:  A -------------------- F       (few nodes, long jumps)
Layer 1:  A ------ C ------ E -- F
Layer 0:  A - B - C - D - E - F - G - H  (all nodes)
```

Search:
1. Start at the top layer.
2. Jump to whichever neighbor is closer to the query. Repeat until no neighbor is closer.
3. Drop down a layer, continue from there.
4. At the bottom layer, return the closest vectors found.

| Pros | Cons |
|---|---|
| Very fast (~1–10ms) | Whole graph must sit in RAM |
| High recall (95–99%) | Slow to build |
| No training step | Deletes are awkward (marked deleted, cleaned up on rebuild) |

Knobs:
- `M` — links per vector. More = better recall, more memory.
- `efSearch` — how many candidates to explore per query. More = better recall, slower.

---

## IVF (Inverted File Index)

Analogy: a library. Go to the right section first, then search only those shelves.

How it works:
1. Group all vectors into clusters (k-means), e.g. 4,096 clusters. Each has a center point.
2. Query: find the few closest cluster centers (`nprobe`, e.g. 10).
3. Search only the vectors in those clusters (~0.2% of the data).

- Pro: less memory than HNSW, fast.
- Con: a true match sitting just across a cluster border can be missed → raise `nprobe` (better recall, slower).
- Con: needs a training step (clustering); re-cluster if data changes a lot.

---

## PQ (Product Quantization)

Analogy: instead of storing a color's exact RGB values, store the name of the nearest crayon in a 256-crayon box. Much smaller, a little less exact.

How it works:
1. Split each vector into pieces, e.g. 1536 numbers → 96 pieces of 16.
2. For each piece, find the closest of 256 pre-learned "codewords".
3. Store only the codeword ID (1 byte) per piece.
```
Before: 1536 numbers x 4 bytes = 6,144 bytes
After:  96 pieces    x 1 byte  =    96 bytes   (~64x smaller)
```
- Distances are now approximate → lower recall.
- Common fix: use PQ to find ~100 candidates, then re-score them with the full vectors.

IVF-PQ = IVF (search fewer clusters) + PQ (smaller vectors). Used at hundreds of millions to billions of vectors, when RAM is the limit.

---

## Comparison

| | Flat (brute force) | HNSW | IVF | IVF-PQ |
|---|---|---|---|---|
| Speed | Slow | Very fast | Fast | Fast |
| Recall | 100% | Very high | High | Medium (high with re-scoring) |
| Memory | Full vectors | Highest (vectors + graph) | Full vectors | Very low |
| Best for | < ~100k vectors | Up to tens of millions | Large, memory-aware | Hundreds of millions+ |

- Scale = number of vectors ≈ number of **chunks**, not documents. (1M docs x 10 chunks = 10M vectors.)
- Default choice: **HNSW**, unless memory is the problem.

---

## Filtering (metadata)

Real queries need filters: "only docs this user can see", "only 2024".

- **Post-filter** — find top 10, then drop the ones that don't match. Problem: might drop 8 of 10 → only 2 results left.
- **Pre-filter** — filter first, then search only the allowed vectors. Correct results, but harder for ANN.
- Pick a vector store that supports filtering **during** the search. Critical for access control.

---

## Where to Store Vectors

| Option | Use when |
|---|---|
| pgvector (Postgres extension) | Already on Postgres, < ~10M vectors, want SQL joins + filters |
| Dedicated vector DB | Bigger scale, heavy filtering, high QPS |
| Search engine with vector support | Already running one for keyword search; want hybrid in one place |

(Soft rules — benchmark with your data.)

---

## Keep a Keyword Index Too

- Vector search misses exact terms: error codes ("E4021"), SKUs, names.
- So also build a **BM25 keyword index** (inverted index: word → list of chunks containing it) from the chunk text.
- Hybrid search queries both and merges the results.
