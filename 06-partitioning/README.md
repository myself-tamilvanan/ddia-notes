# Chapter 6 — Partitioning

> When one node can't hold the dataset (or can't take the write rate), slice it. Each node owns a piece. The hard problems are routing, balance, and secondary indexes.

![Chapter map](images/chapter-map.png)

---

## 1. What and Why

A **partition** (a.k.a. **shard**) is a subset of a dataset assigned to one node. Each record belongs to exactly one partition. The point is:

- **Throughput** — many nodes serve many requests in parallel.
- **Storage** — the dataset can be larger than any single disk.

Partitioning is usually combined with **replication** (Ch5): each partition is replicated to a few nodes, so any node death doesn't take a partition offline.

![Figure 6-1 — Combining partitioning and replication](images/figure-6-1.png)

Two design questions dominate this chapter:

1. **How do you map a record to a partition?**
2. **How do you keep partitions roughly balanced as the dataset grows?**

Get either wrong and you end up with a **hot partition** — one node doing all the work while the rest sit idle.

---

## 2. Partitioning of Key-Value Data

### By Key Range

Sort the keys; carve them into ranges; each range is a partition. E.g., usernames `a–c`, `d–g`, … `x–z`.

- Range scans are very cheap — neighboring keys live together.
- Used by HBase, Bigtable, MongoDB (range mode), RethinkDB, FoundationDB.

Downside: **uneven access patterns produce hot ranges.** Time-series data is the classic example — if your partition key is the timestamp and all writes go to "today," one partition gets 100% of writes.

Mitigation: compound the key. Prefix the timestamp with a sensor id or a hash, so today's writes spread.

![Figure 6-2 — Key range partitioning](images/figure-6-2.png)
![Figure 6-3 — Hot range in time-series writes](images/figure-6-3.png)

### By Hash of Key

Hash the key with a uniform hash; map the hash to a partition (typically modulo something, or via consistent hashing). Cassandra, DynamoDB, Riak.

- Hot keys are spread out — even highly skewed key access patterns produce roughly even partition load.
- Range queries are dead — adjacent keys hash to random partitions.

A reasonable compromise is a **compound primary key**: hash the first component for partition placement, but keep the rest sorted within the partition for range queries within a partition. Cassandra does this: `(user_id, timestamp)` partitions by `user_id` but scans timestamps within one user.

> **Consistent hashing** (Karger et al., 1997) is one specific mapping technique — place nodes and keys on a circular hash ring, each key belongs to the next node clockwise. Adding/removing nodes only moves keys near the changed node. Often used loosely to mean "hash partitioning"; the precise meaning is narrower.

### Skewed Workloads and Hot Spots

Even hash partitioning doesn't save you from **one hot key** — e.g., a celebrity user with millions of followers all reading the same row. The hash sends all those reads to one partition.

Mitigations (none free):

- **Read-side** — fan out reads to a read replica; cache aggressively (CDN, Redis).
- **Write-side** — split one logical key across N shadow keys by appending a random suffix `key#000…key#099`. Writes spread; reads must fan in. Application code has to know to do this for known-hot keys.

---

## 3. Partitioning and Secondary Indexes

Primary-key partitioning is straightforward. **Secondary indexes** — "find me all red cars" when the partition key is `car_id` — are the genuinely hard problem.

Two strategies, both with awkward tradeoffs.

### Local (document-partitioned) secondary index

Each partition maintains its own secondary index covering only the records on that partition.

- **Writes are local** — updating a car updates only that partition's index.
- **Reads must scatter-gather** — to find all red cars, ask every partition and merge. Cost grows with partition count; tail latency hurts.

Used by Elasticsearch (default), MongoDB, Riak, Cassandra.

![Figure 6-4 — Document-partitioned secondary index](images/figure-6-4.png)

### Global (term-partitioned) secondary index

The secondary index is itself partitioned, by the *indexed value*. The index for color `red` lives on one specific partition.

- **Reads are local** — go straight to the relevant index partition.
- **Writes are distributed** — updating one car may touch the index partition for `red` (remove) and for `blue` (add). A single primary write touches multiple partitions; you either accept that the index lags (async update) or pay a distributed transaction cost (Ch9).

Used by DynamoDB Global Secondary Indexes (async), Riak Search.

![Figure 6-5 — Term-partitioned global secondary index](images/figure-6-5.png)

|                       | Document-partitioned | Term-partitioned |
|-----------------------|---------------------|------------------|
| Write path            | local (cheap)       | distributed (expensive or eventually consistent) |
| Read path             | scatter-gather      | local (cheap)    |
| Used when             | writes dominate     | reads dominate, can tolerate index lag |

---

## 4. Rebalancing Partitions

Over time, the cluster grows. New nodes need a fair share of partitions; old data must move.

### Why Not Hash Modulo N?

The naïve "partition = hash(key) mod N" assigns keys to N partitions. Add one node → N changes → *almost every key moves*. Disaster.

### Strategies that work

#### Fixed number of partitions

Create more partitions than nodes (e.g., 1000 partitions across 10 nodes = 100 per node). When you add a node, *move some partitions* to it. The number of partitions stays fixed; only the mapping changes.

- Used by Elasticsearch, Couchbase, Voldemort.
- Drawback: you must choose the partition count up front; later changes are awkward.

#### Dynamic partitioning

Start with one partition. When it gets too big, **split** it into two. When two adjacent partitions get small, merge. HBase, MongoDB, RethinkDB.

- Adapts to dataset growth.
- Splitting is heavy work.
- The first node carries everything until the first split — sometimes a "pre-split" is helpful.

#### Partition proportional to nodes

The partition count grows linearly with the number of nodes — each new node creates a fixed number of new partitions. Cassandra's default.

- Naturally scales with cluster size.
- Each partition stays roughly the same size as the cluster grows.

### Operations: Automatic or Manual?

Fully automatic rebalancing is convenient until it isn't. A node briefly slow under GC pause gets marked dead; the system starts rebalancing; the heavy data movement makes the situation worse → cascade. Many production systems use **operator-confirmed** rebalancing: the system *suggests* a plan; a human says go.

---

## 5. Request Routing

A client wants to read key `K`. Which node has it?

Three approaches:

1. **Smart server** — the client can hit any node. If that node doesn't own the key, it forwards. Cassandra, MongoDB (sort of).
2. **Routing tier** — a separate "router" service knows the partition map and forwards. ZooKeeper-backed (HBase, Kafka). The routers are stateless; the partition map lives in ZK.
3. **Smart client** — the client itself knows the partition map and connects directly to the right node. Used by Cassandra drivers, ZK-aware clients.

![Figure 6-7 — Three approaches to request routing](images/figure-6-7.png)

Most production systems use ZooKeeper or etcd to hold the partition assignment and notify subscribers when it changes (chapters 8 and 9 unpack why this needs a consensus service).

---

## 6. Parallel Query Execution (MPP)

Beyond key lookups, **massively parallel processing** (MPP) systems (Teradata, Vertica, Snowflake, Redshift, BigQuery) parallelize complex SQL across partitioned data.

The query planner decomposes a SQL query into stages, broadcasts smaller dimension tables, hash-shuffles fact-table partitions where needed, and aggregates results. Chapter 10 covers this style in the batch context.

---

## 7. Summary

- Partitioning is how you scale beyond one machine. Pick **range** for ordered access or **hash** for even spread; understand the tradeoff.
- Beware the celebrity / hot-key problem; mitigate with caching, replicas, and key splitting.
- Secondary indexes force a choice: local (cheap writes, expensive reads) or global (cheap reads, expensive writes).
- Rebalancing is the operational mess. Use a strategy that doesn't move "almost everything" when the cluster changes. Prefer human-confirmed rebalancing for big production clusters.
- Routing is solved with a service registry (ZooKeeper / etcd) or smart clients; don't invent your own.

---

## 8. Practical Cheat Sheet

```
KEY → PARTITION
  range partitioning      range scans, watch for time-skew
  hash partitioning       even spread, no range scans
  compound key            hash(prefix) + sorted(suffix) = best of both

HOT KEY MITIGATION
  read-heavy hot key      → replicate or cache (CDN, Redis)
  write-heavy hot key     → suffix split + scatter on read

SECONDARY INDEX
  writes >> reads         → local (document-partitioned)
  reads >> writes         → global (term-partitioned)
  hybrid                  → local for reads with index; cache hot terms

REBALANCING
  fixed partition count   → pick count well above node count
  dynamic split/merge     → easier ops, heavier moves
  partition per node      → grows with cluster; Cassandra style
  default to manual       → automatic rebalance + flaky nodes = cascades

ROUTING
  smart client            → fast, complex driver
  routing tier            → simple client, extra hop
  any-node + forward      → simplest, extra hop, simpler ops

OPS RULES
  never hash mod N — everything moves on a single add
  watch tail latency during rebalancing — it spikes
  hold partition map in ZK/etcd, never in-band gossip alone for routing
```

---

**← Prev** [Chapter 5](../05-replication/README.md) | **Next →** [Chapter 7: Transactions](../07-transactions/README.md)
