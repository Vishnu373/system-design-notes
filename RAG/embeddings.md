## Embeddings

- An embedding model turns text into a **list of numbers** (a vector).
- Rule: **similar meaning → similar numbers.**
- This lets a computer compare meaning, not just matching words.

### Toy example

Pretend each text gets 3 numbers, each scoring a topic: [money, security, food].
```
"refund my payment"  -> [0.9, 0.1, 0.0]
"get my money back"  -> [0.8, 0.2, 0.0]   <- no shared words, but close numbers
"reset my password"  -> [0.1, 0.9, 0.0]
"best pizza in town" -> [0.0, 0.0, 0.9]
```
- "refund my payment" and "get my money back" share no words, yet their numbers are close.
- That's why semantic search finds paraphrases and keyword search doesn't.

---

## How Search Uses Embeddings

Offline: embed every chunk once, store the vectors.
Online: embed the user's question, find chunks with the closest vectors.

```
Question: "how do I get my money back?" -> [0.8, 0.2, 0.0]

Compare to stored chunks:
  "refund my payment"  -> similarity 0.99   <- best match
  "reset my password"  -> similarity 0.35
  "best pizza in town" -> similarity 0.00
```

Cosine similarity (the usual "closeness" score):
- Think of each vector as an arrow. Score = how much two arrows point the same way.
- 1 = same direction (same meaning), 0 = unrelated.

---

## Dimensions

- Dimension = **how many numbers are in the list**.
- Toy above = 3 dimensions. Real models = 384 to 3072, depending on the model.

| Model size | List length |
|---|---|
| Small | 384 |
| Medium | 768 or 1024 |
| Large | 1536 or 3072 |

- Every text gets the same length — "hi" or a whole page. The model decides it, not the text.
- Real models don't name the numbers. My toy had "money / security / food"; real ones learn their own meanings, which humans can't read.

Trade-off:
- More numbers → more room for fine differences ("refund for employees" vs "refund for contractors").
- More numbers → more memory and slower search.
- Gains get small past ~768–1024.

Memory math (each number = 4 bytes):
```
10M chunks x 1536 numbers x 4 bytes = ~61 GB
10M chunks x  384 numbers x 4 bytes = ~15 GB
```
- 3072 dims takes 8x the memory of 384.

---

## How the Model Learns "Similar"

- Trained on millions of pairs: (question, passage that answers it).
- It adjusts so matching pairs get close numbers and unrelated text gets far numbers.
- So "similar" = whatever its **training data** treated as similar.
- Consequence: trained on general web text, it may not know that "PTO" and "leave balance" mean the same at your company → weaker on your domain.

---

## Rules to Remember

- **Same model for queries and documents.** Each model invents its own number system; vectors from different models can't be compared.
- **Changing models = re-embed everything.** Old vectors are useless with the new model. Build the new index next to the old one, then switch (blue/green).
- **Max input tokens.** Each model reads at most N tokens. Longer chunks are cut off silently → keep chunks under the limit.
- **Prefixes.** Some models expect `query: ` before questions and `passage: ` before docs. Forget them and quality drops.

---

## Choosing a Model

1. **Rule out what you can't use**
   - Data can't leave your network → only self-hosted (open-source) models.
   - Non-English or code → need a model trained for it.
   - Max input tokens must be ≥ your chunk size.
2. **Shortlist 3–5** from the MTEB leaderboard (public ranking of embedding models, use the retrieval tab). Include one small and one large.
3. **Make an exam** — 200–500 real questions (search logs, support tickets), each labeled with its correct chunk.
4. **Run the exam on each model**
   - Same chunks for every model.
   - Include similar-but-wrong chunks so it isn't too easy.
   - Measure:
     - **recall@10** — % of questions where the correct chunk is in the top 10.
     - **MRR** — how high it ranks (1st is better than 9th).
5. **Weigh quality vs cost** (made-up numbers):

| Model | Dims | Recall@10 | RAM (10M chunks) |
|---|---|---|---|
| A | 384 | 0.78 | ~15 GB |
| B | 1024 | 0.86 | ~41 GB |
| C | 3072 | 0.88 | ~123 GB |

   - Pick B: +8 points over A is worth it; C's +2 is not worth 3x more memory.
6. **Re-test with the reranker** — a reranker fixes ordering later, so a cheaper model + reranker may match an expensive one.

Don't trust leaderboards alone — scores on public data often don't carry over to your documents.
