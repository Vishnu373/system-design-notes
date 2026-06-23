## Index

- Helps locate data quickly in a large dataset.
- Not applied automatically — the developer chooses what to index by adding an additional structure.

Trade-offs:
- Speeds up reads but slows down writes (reason: must update both data and index).

---

## SSTables (Sorted String Tables)

- A file on disk where key-value pairs are sorted by key.

Example:
```
Alice → 999
Bob   → 222
Carol → 555
```

### Why sorting helps

Problem: Finding a key in a huge file means scanning the whole thing.

Fix 1 — Sparse Index:
- Keep a few key landmarks in memory instead of the full index.
  - `"A"` → offset 0
  - `"C"` → offset 412
- Looking for "Bob"? Jump to offset 0, scan a tiny bit forward. This is called a lookup.

Fix 2 — Merging:
- To combine two sorted SSTable files, compare the first key of each and take the smaller one. Repeat.
- Example:
  - File 1: Alice, Carol, Eve
  - File 2: Bob, Dave, Frank
  - Merged: Alice, Bob, Carol, Dave, Eve, Frank
- If the same key exists in both files, keep the newer one.

Fix 3 — Compression:
- When reading, you're already scanning a range of keys — so compress that chunk before writing to disk.
- Smaller file = less disk I/O = faster reads.
- Disk speed is the bottleneck, not CPU — trading CPU to compress saves disk I/O.
- No data loss (lossless, like ZIP).

---

## LSM Trees (Log-Structured Merge Trees)

- LSM-Tree is the full system that produces and manages SSTables.
- Solves the problem SSTables alone don't solve: how do you write sorted data fast?
  - Inserting into a sorted file on disk requires shifting everything around.

Solution: write to memory first.

Step 1 — Memtable (memory):
- Every write goes into a sorted in-memory structure first.
- Writes are instant — RAM is fast.

Step 2 — Flush to disk:
- When Memtable fills up, dump it to disk as an SSTable in one fast sequential write.

Step 3 — Merge over time:
- Many SSTable files pile up. A background process merges them periodically, keeping only the latest value per key.

Flow:
```
Write
  → Memtable (memory, sorted)
       ↓ full
  → SSTable file (disk, sorted)
       ↓ too many files
  → Merged SSTable (background process)
```

### How Memtable stays sorted

- Writes arrive in random order.
- Use a balanced tree (Red-Black tree or AVL tree) internally.

### Crash recovery — WAL (Write-Ahead Log)

- Crash = everything in Memtable is lost.
- Fix: every write is also appended to a simple unsorted log file on disk.
- On crash, replay the log to rebuild the Memtable.
- Once Memtable flushes to SSTable, the log is deleted.

### Bloom Filters

- Looking up a key that doesn't exist is expensive — you'd check Memtable, then every SSTable file one by one.
- Bloom filter -> a probabilistic structure that says "this key definitely doesn't exist" — skip all disk reads entirely.
