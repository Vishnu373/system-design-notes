## Chunking

- Splitting a document into smaller pieces ("chunks") before embedding.
- Each chunk becomes **one vector** and is the unit that gets searched, retrieved, and shown to the LLM.

### Why not embed the whole document?

- **Model limit** — embedding models read at most N tokens (often 512–8k). Extra text is cut off silently.
- **Blurry meaning** — one vector for a 20-page handbook is an "average" of every topic in it. It matches nothing strongly.
- **LLM budget** — you can only fit a few thousand tokens of context. Send the relevant paragraph, not the whole book.
- **Precise citations** — "see section 3.2" beats "see the handbook".

Token = a piece of a word. Rough rule: 1 token ≈ ¾ word → 500 tokens ≈ 375 words ≈ ¾ of a page.

---

## The Size Trade-off

Too small:
```
Chunk: "It must be submitted within 30 days."
```
- What is "it"? The chunk lost its context. Retrieval can't match it, and the LLM can't use it.

Too big:
```
Chunk: entire 20-page employee handbook
```
- Vector is a blur of every topic → weak matches. Wastes LLM context on irrelevant text.

Just right:
```
Chunk: "Refund Policy > Requests
        Refund requests must be submitted within 30 days of purchase..."
```
- One topic, enough context to stand on its own.

Sweet spot for most text: **~300–800 tokens**.

---

## Strategies

### 1. Fixed-size (with overlap)

- Cut every N tokens, no matter what the text says.
- **Overlap** — each chunk repeats the end of the previous one, so a sentence cut at the boundary still appears whole somewhere.
```
Text:     [..........................................]
Chunk 1:  [==========]
Chunk 2:          [==========]        <- 10–20% overlap
Chunk 3:                  [==========]
```
- Pro: simplest, predictable size.
- Con: cuts mid-sentence and mid-section.

### 2. Recursive

- Try to split on big boundaries first (sections → paragraphs → sentences → words), and only go smaller if a piece is still too long.
- Pro: respects natural breaks, still size-bounded. A common library default.

### 3. Structure-aware

- Split on the document's own structure: headings, sections, list items, HTML tags.
- Keep the **heading path** with each chunk:
```
"Employee Handbook > Leave > Parental Leave
 Employees are eligible for 16 weeks of..."
```
- Pro: each chunk = one coherent topic. **Best default** for docs, wikis, manuals.
- Con: needs good parsing; sections can be very uneven in size (split long ones further).

### 4. Semantic

- Embed each sentence; start a new chunk where the meaning shifts (similarity between neighboring sentences drops).
- Pro: chunks follow topics even in unstructured text (transcripts, long emails).
- Con: slower and costlier to build; gains are often small over structure-aware.

### 5. Parent-child (small-to-big)

- Search on **small** chunks (precise match), but send the **bigger parent** to the LLM (full context).
```
Parent (section, ~2000 tokens)
  ├── child 1 (~200 tokens)   <- matched by search
  ├── child 2
  └── child 3
LLM receives: the whole parent
```
- Use when: the matched sentence is right, but the answer needs the surrounding text.

---

## Special Content

| Content | How to chunk |
|---|---|
| Tables | Keep the whole table together, or split by rows and **repeat the header row** in every chunk |
| Code | Split by function/class, not by line count |
| Chat / tickets | Split by thread or conversation, keep who-said-what |
| FAQs | One Q&A pair per chunk |
| Slides | One slide per chunk |

---

## Make Chunks Self-Explaining

- Prepend context so the chunk makes sense alone: doc title, section path, date.
- Contextual chunking: have an LLM write one line per chunk ("This is from the 2024 refund policy, about deadlines") and prepend it. Better retrieval, extra indexing cost.

---

## How to Choose

| Your docs | Start with |
|---|---|
| Wikis, manuals, policies (have headings) | Structure-aware, ~500 tokens |
| Plain text, no structure | Recursive, ~500 tokens, 10–20% overlap |
| Transcripts, long emails | Semantic or recursive |
| Answers need wide context | Parent-child |

Then test, don't guess:
1. Build a small eval set (questions + correct passage).
2. Try a few sizes (e.g. 256 / 512 / 1024 tokens).
3. Keep the one with the best recall@10 (correct chunk in top 10).

Common mistakes:
- Chunks bigger than the embedding model's token limit (silently truncated).
- Splitting tables or code mid-way.
- Dropping the heading/title, leaving orphan chunks like "It must be submitted within 30 days."
