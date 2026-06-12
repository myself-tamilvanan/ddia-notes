# Chapter 3 — Storage and Retrieval

> What does the database *actually do* when you call `INSERT` or `SELECT`? This chapter opens the box: log-structured engines, B-trees, OLTP vs OLAP, and column stores.

![Chapter map](images/chapter-map.png)

---

## 1. The Two Big Families

Most modern engines fall into one of two storage families:

- **Log-structured / LSM** — append to a log, occasionally reorganize. Examples: LevelDB, RocksDB, Cassandra, HBase, Bitcask, Lucene segments.
- **Page-oriented / B-tree** — maintain a tree of fixed-size pages, mutate in place. Examples: PostgreSQL, MySQL InnoDB, SQLite, almost every traditional RDBMS.

The trade-off line runs roughly: log-structured wins on writes; B-tree wins on reads and on predictable latency.

We also distinguish:

- **OLTP** — short transactions touching a few rows by primary key. Apps.
- **OLAP** — long analytical queries scanning columns across millions of rows. Warehouses.

Different storage shapes win in each.

---

## 2. The World's Simplest Database

A two-line key-value store:

```bash
db_set()  { echo "$1,$2" >> data.log; }
db_get()  { grep "^$1," data.log | tail -n1 | cut -d, -f2; }
```

Append-only writes are O(1) and brutally fast — sequential writes are the disk's happy place. But `db_get` is O(n) because it scans the whole file. To make reads fast you need an **index**.

> Tradeoff principle: every index speeds reads but *slows writes* (more bookkeeping). You don't index everything; you pick.

---

## 3. Hash Indexes (Bitcask)

Keep an in-memory hash map: `key → offset in the log file`.

Write path: append `key,value` to current log file, update the hash map to point at the new offset.

Read path: look up key in the hash map → seek to the offset → read the line.

To stop the file from growing forever, periodically:

1. Roll the log into *segments* of fixed size.
2. Run **compaction** — read each closed segment, write a new one keeping only the latest value per key.
3. Optionally **merge** several segments into one.

![Figure 3-1 — A simple log of writes](images/figure-3-1.png)
![Figure 3-2 — Hash map indexing into the log](images/figure-3-2.png)
![Figure 3-3 — Compaction: keeping only the latest value per key](images/figure-3-3.png)
![Figure 3-4 — Merging compacted segments](images/figure-3-4.png)

Strengths: very simple, very fast writes, well-suited to workloads where every key is updated frequently and the keyset fits in RAM.

Limitations:

- The hash table must fit in RAM. Billions of keys → won't work.
- Range queries are impossible (hash, no ordering).
- Crash recovery is annoying — must scan the log or maintain a separate snapshot.

---

## 4. SSTables and LSM-Trees

**SSTable** = Sorted String Table. Key insight: keep each segment **sorted by key** when written to disk.

That unlocks three properties:

1. **Range queries are cheap** — sequential scan.
2. **Merging compaction is mergesort** — linear time, easy to parallelize.
3. **The in-memory index can be sparse** — only one entry every few KB; the rest is found by scanning.

How writes happen:

1. The write lands in a sorted in-memory structure called the **memtable** (typically a red-black tree, skip list, or AVL tree).
2. The memtable is also appended to a **write-ahead log (WAL)** on disk, so a crash isn't catastrophic.
3. When the memtable hits a size threshold, it is flushed to disk as a new sorted segment (SSTable). The WAL can then be truncated.
4. A background **compactor** merges multiple SSTables into fewer, larger ones, removing tombstones and old versions.

![Figure 3-5 — Memtable + WAL → SSTable on flush](images/figure-3-5.png)
![Figure 3-6 — LSM-tree compaction over time](images/figure-3-6.png)

Read path: check memtable; if missing, check newest SSTable, then the next, etc. To avoid scanning every SSTable for keys that aren't there, each SSTable has a **Bloom filter** — a probabilistic structure that answers "this key is *probably* here / *definitely* not."

This whole architecture is the **LSM-tree** (Log-Structured Merge Tree). LevelDB, RocksDB, Cassandra, ScyllaDB, HBase all use variants.

**Compaction strategies:**

- *Size-tiered* (Cassandra default) — merge SSTables of similar size. Higher write throughput; more space amplification.
- *Leveled* (LevelDB, RocksDB) — fixed-size sorted runs at each level, each level k× bigger than the last. Better space efficiency; more write amplification.

---

## 5. B-Trees

Used in nearly every relational DB since the 1970s. The data is laid out in fixed-size **pages** (typically 4–16 KB), structured as a balanced tree.

- The root page contains key ranges and references to child pages.
- Internal pages route searches.
- Leaf pages store either the values or pointers to row storage elsewhere.

The **branching factor** (refs per internal page) is usually in the hundreds, so a tree storing a billion keys is roughly 4 levels deep. Four random disk reads to find anything.

![Figure 3-7 — A B-tree with leaf pages](images/figure-3-7.png)
![Figure 3-8 — Splitting a leaf page on insert](images/figure-3-8.png)

Writes are **in place**. A `INSERT` finds the right leaf and writes the new key into the page. If the page is full it splits in two and the parent records the new boundary.

The danger: a crash mid-write can leave the tree corrupted (especially on a page split that touched multiple pages). The fix: a **write-ahead log** (also called redo log). The WAL is appended to first; the page mutation only follows. On crash recovery, the WAL is replayed.

Concurrency: pages are protected by latches (short-lived locks) so multiple threads can read and write without corruption.

### Optimizations

- **Copy-on-write B-trees** (e.g., LMDB) — never mutate a page; write a new version and atomically swap a pointer. Snapshot reads become free.
- **Compressing keys in pages** to fit more.
- **Storing leaves in tree order on disk** so range scans go sequential.
- **Sibling pointers** at the leaf level for efficient ordered scans.

---

## 6. B-Trees vs LSM-Trees — When to Pick What

| Concern | B-tree | LSM |
|--------|--------|-----|
| Write throughput | OK | Best (sequential I/O) |
| Read latency tail | Best (1 path) | Worse — must check memtable + several SSTables |
| Write amplification | Moderate (page rewrites + WAL) | Often higher (multiple compaction levels) — but sequential, so often faster on disk |
| Space amplification | Lower | Higher during compaction |
| Compression efficiency | Limited by page granularity | Better — large sorted runs compress well |
| Predictable latency | Better | Compaction can stall (tail latency spikes) |
| Concurrency | Mature, page-locking | Mature, lock-free reads |
| Range scan | Fast | Fast |

Rule of thumb: **write-heavy + log-style data** (events, time series, telemetry) → LSM. **Mixed read/write OLTP with strict tail-latency** → B-tree.

### Other indexing structures

- **Secondary indexes** — a separate index whose key is not the primary key. Either *stores the value* (covering index) or stores a *pointer to the row*. Maintained on every write to the table.
- **Multi-column indexes** — order matters. `(state, city)` is good for "everyone in California in San Francisco" but not "everyone in San Francisco regardless of state."
- **Full-text indexes** — Lucene-style inverted indexes; term → list of doc IDs containing it. Often built on top of SSTables.
- **Fuzzy / trigram / vector indexes** — similarity search; modern vector DBs are essentially this with ANN structures (HNSW, IVF).
- **In-memory databases** (Redis, Memcached, VoltDB, MemSQL) — durability via snapshots and WAL; reads served entirely from RAM. Eliminates the bookkeeping the disk-oriented designs need.

---

## 7. Transaction Processing vs Analytics

OLTP and OLAP look similar at first (both have rows and columns), but the access patterns diverge sharply.

| Property | OLTP | OLAP |
|---------|------|------|
| Reads | a few rows per query by PK | scans of millions of rows |
| Writes | random, by users | bulk loads, often from ETL |
| Dataset | GB–TB | TB–PB |
| Latency tolerance | milliseconds | seconds–minutes |
| Users | end users | analysts / dashboards |
| Schema | normalized, app-specific | star or snowflake schema, analyst-friendly |

Trying to run both workloads on the same engine usually means OLTP latency suffers because giant analytics queries hog the I/O. So historically organizations built **separate data warehouses**, loaded from OLTP via ETL.

### Star and Snowflake Schemas

In a warehouse, the common pattern is:

- One **fact table** in the center — one row per event (a sale, a click, a page view), narrow columns, many rows.
- Many **dimension tables** around it — products, customers, stores, dates — connected via foreign keys.

![Figure 3-9 — Star schema with fact and dimension tables](images/figure-3-9.png)

Example: an e-commerce `sales` fact has `sale_id, date_id, product_id, store_id, customer_id, quantity, price`. The dimensions explain who/what/where.

**Snowflake** = same idea but with dimensions normalized into sub-dimensions (e.g., `product` → `product_category`). Snowflake saves space; star is simpler to query.

---

## 8. Column-Oriented Storage

The OLAP killer feature.

Analyst queries usually read **few columns over many rows**:

```sql
SELECT product_id, SUM(quantity)
FROM sales
WHERE date >= '2026-01-01'
GROUP BY product_id;
```

The query touches 3 columns out of perhaps 30. If the storage is **row-oriented** (the OLTP default), the engine reads all 30 columns of every row just to throw 27 away. Wasteful.

A **column store** lays out each column's values contiguously on disk. To read 3 columns you load only their files.

![Figure 3-10 — Column-oriented vs row-oriented physical layout](images/figure-3-10.png)

### Column Compression

Within one column, the values are usually highly redundant (e.g., the `country` column has 200 distinct values across a billion rows). A few techniques crush them:

- **Bitmap encoding** — for low-cardinality columns, store one bit per row per distinct value. `WHERE country IN ('US','CA')` becomes a bitwise OR of two bitmaps. Astonishingly fast.
- **Run-length encoding** — `(US, 12345 times)` instead of writing "US" 12345 times.
- **Dictionary encoding** — each distinct value gets a small integer code; store codes, not strings.

These compress 10–100× compared to row format, which means the same disk delivers 10–100× more throughput.

### Sort Order

Sorting the data by `(date, product_id)` lets a query like "all sales in January" scan a contiguous range. Sort order also boosts run-length encoding on the sorted column.

Vertica and similar systems maintain **multiple sort orders** of the same data, one per replica. Different queries pick the replica with the most useful sort key.

### Writing to Column Stores

Inserting one row would mean opening 30 column files — terrible. So column stores write in **batches**, just like LSM:

- Buffer incoming rows in an in-memory store (row format).
- Periodically flush to disk as new column segments.
- Background compactor merges them.

The result is essentially LSM-tree, applied per column.

### Materialized Views and Data Cubes

For queries that repeat every day at the same time on the same data, you can pre-compute the result and store it as a **materialized view**. The DB then refreshes it on a schedule or on every write.

**Data cubes** generalize this: pre-compute group-by aggregates over every combination of dimensions. The cube cell `(month, store, product)` holds `SUM(quantity)`. Queries that match a cell are instant; queries that don't fall back to the fact table.

The cost: huge storage, harder to update on every write. Used when read latency dominates and the dimensions are stable.

---

## 9. Summary

- Two storage worlds: **log-structured** (writes-friendly, LSM) and **page-oriented** (B-tree, read-friendly, mature).
- Hash indexes are simple but RAM-bound; SSTables + memtable + compaction = the modern LSM design.
- B-trees do in-place updates protected by a WAL; the structure is highly evolved.
- OLTP vs OLAP have such different access patterns that they got separate engines: row stores for OLTP, **column stores** for OLAP.
- Column stores compress hard, scan only the columns the query needs, and exploit sorted layout + materialized views for repeated aggregations.

The choice of storage engine is downstream of the workload. Pick the workload first, then the engine.

---

## 10. Practical Cheat Sheet

```
WRITE-HEAVY OLTP          → LSM (RocksDB, Cassandra, ScyllaDB)
READ-HEAVY / STRICT TAIL  → B-tree (PostgreSQL, MySQL InnoDB)
EVENT / TIME-SERIES INGEST→ LSM with date-sorted SSTables
ANALYTICS / WAREHOUSE     → column store (BigQuery, ClickHouse, Snowflake, Redshift, Vertica)

OLTP DOs
  use the right secondary indexes (cover hot queries, no more)
  WAL = durability; never disable fsync without understanding consequences
  watch index count vs write throughput — every index is a write tax

OLAP DOs
  star schema beats Third Normal Form for analyst joy
  sort by the column the WHERE filters on
  bitmap + dictionary encoding makes scans free
  materialize views for repeat queries

LSM PITFALLS
  compaction can spike latency — provision I/O headroom
  tombstones live until compaction; orphaned space until then

B-TREE PITFALLS
  page splits cause write amplification; high churn = many splits
  index bloat needs maintenance
```

---

**← Prev** [Chapter 2](../02-data-models-and-query-languages/README.md) | **Next →** [Chapter 4: Encoding and Evolution](../04-encoding-and-evolution/README.md)
