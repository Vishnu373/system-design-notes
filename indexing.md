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

### Compaction
- Since keys exist in multiple places. A background process - compaction is needed.
  - Periodically merges and deduplicates the scattered writes.

---

## B-trees

- Key-value pairs sorted by keys.
- Breaks the DB into fixed-size pages (typically 4KB or 16KB).
  - Each B-tree node occupies exactly one page — one node = one disk read.

### Structure

- Each node (page) holds multiple keys and pointers to child nodes.
- Root -> top node; leaf nodes at the bottom hold the actual values.
- Internal nodes -> store keys only, used to route your search.
- Leaf nodes -> store the actual key-value data.

Example:
```
           [30 | 70]           <- root (internal node)
      /        |        \
   [10|20] [40|50|60] [80|90]  <- leaf nodes (actual data)
```

### Why it's useful

- To find a key, start at root and follow pointers down.
- Each node holds many keys, so the tree stays shallow — fewer disk reads to find anything.

### How databases use B-trees

- B-trees are the underlying structure for indexes (e.g., MySQL, PostgreSQL).
- `WHERE id = 500` -> DB traverses the B-tree index instead of scanning every row.

### Writes vs LSM trees

- B-tree writes -> find the right page, erase, rewrite in place (like editing a sorted printed book).
- LSM tree writes -> just append to the end, sort later (like jotting on a notepad).

## B-trees vs LSM trees

| | B-tree | LSM tree |
|---|---|---|
| Reads | Fast | Slower (checks multiple places) |
| Range queries | Great | Poor |
| Writes | Slower (random I/O) | Fast (append-only) |
| Keys on disk | Exactly one place | Multiple places until compaction |
| Transactions/isolation | Easier | Harder |

## Secondary index

- Primary index -> unique, useful when you know the exact ID.
- Secondary index -> unique or non-unique + non-primary key, useful for querying by other columns.
- Without one, the DB scans every row to answer the query.

Example queries that need a secondary index:
- "Find all orders by user 42" -> index on `user_id`
- "Find all employees in Marketing" -> index on `department`
- "Find all products under $50" -> index on `price`

- Secondary index -> a separate lookup structure the DB maintains; you define it with a SQL `CREATE INDEX` statement.

Analogy:
- Primary index -> page number (you already know where to go).
- Secondary index -> book index at the back (look up a topic, get a page number).

## Data storage techniques

- Heap file -> rows stored in insert order, no sorting.
  - Example: row 1 Alice, row 2 Bob, row 500 Charlie.
  - Finding Charlie means scanning all 500 rows.
- Clustered index -> rows physically stored sorted by a key (usually the primary key).
  - Faster range reads.
  - Only one per table — data can be sorted only one way.
  - Analogy: a dictionary. Words sit in alphabetical order; for "Zebra" you flip straight to the Z section instead of starting at page 1.

## Access structures

- Concatenated index -> index built on multiple columns in a fixed order (e.g. last name, then first name).
  - Rule: you must start from the leftmost column. Skip it and the index is useless.
  - Analogy: a phone book sorted by last name then first name.
    - Find "Sharma" instantly. Find "Sharma, Raj" instantly.
    - Find everyone named "Raj" -> stuck scanning the whole book (not sorted by first name).

- Covering index -> index that already holds the answer, so the table is never read.
  - Normal index: tells you which page to go to, then you read that page.
  - Example: `SELECT email FROM users WHERE username = 'alice'`.
    - If the index stores both `username` and `email`, the answer is right there — table never touched.

- Fuzzy index -> tolerant of typos, spelling variations, and partial matches (normal index needs an exact match).
  - Breaks every word into small 3-letter chunks first.
    - "Jonathan" -> jon, ona, nat, ath, tha, han
  - Search "Jonathon" -> broken into chunks too; enough overlapping chunks -> returns "Jonathan".

## Multi-dimensional index

- Handles two or more coordinates together (a normal index on one column won't work).
  - Example: "restaurants near me" -> find all within 5km of lat 28.6, long 77.2.

- R-tree (Rectangle tree) -> the most common structure for multi-dimensional indexes.
  - Stores bounding boxes hierarchically.
  - Used by PostGIS and most spatial databases.

How an R-tree organizes the map (boxes inside boxes):
```
[ All of Delhi ]
  [ South Delhi ] [ North Delhi ] [ Central Delhi ]
    [ Hauz Khas ] [ Saket ] [ Malviya Nagar ]
      individual restaurants
```

- Search "restaurants within 5km of me":
  - City box overlaps my radius? Yes -> go deeper.
  - South Delhi overlaps? Yes.
      - North Delhi? No -> ignore everything in it.
  - Hauz Khas overlaps? Yes.
      - Saket? No -> ignore.
  - Check individual restaurants in Hauz Khas.
- The power is skipping entire chunks of the map. Without an R-tree, you'd compute the distance to every restaurant in the DB.