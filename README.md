# Designing Data-Intensive Applications — Developer's Study Guide

> Chapter-by-chapter notes synthesized from Martin Kleppmann's *Designing Data-Intensive Applications* (O'Reilly, 2017). Aimed at working software developers who want the concepts, the trade-offs, and the practical rules of thumb — not a recap.

Each chapter folder contains:

- `README.md` — deep summary, worked examples, comparison tables, cheat sheet
- `images/` — diagrams rendered from the book figures referenced by the notes
- `images/chapter-map.png` — the opener illustration for that chapter

---

## How to Read

The book is structured in three parts. Don't skip Part I — Parts II and III lean on its vocabulary.

### Part I — Foundations of Data Systems

| # | Chapter | What you'll get |
|---|---------|-----------------|
| 1 | [Reliable, Scalable, and Maintainable Applications](01-reliable-scalable-maintainable/README.md) | The vocabulary for non-functional properties; percentile latency; fault vs failure |
| 2 | [Data Models and Query Languages](02-data-models-and-query-languages/README.md) | Relational vs document vs graph; declarative vs imperative queries |
| 3 | [Storage and Retrieval](03-storage-and-retrieval/README.md) | LSM-trees vs B-trees; OLTP vs OLAP; column stores |
| 4 | [Encoding and Evolution](04-encoding-and-evolution/README.md) | JSON, Protobuf, Thrift, Avro; forward & backward compatibility; REST vs RPC |

### Part II — Distributed Data

| # | Chapter | What you'll get |
|---|---------|-----------------|
| 5 | [Replication](05-replication/README.md) | Single-leader / multi-leader / leaderless; replication lag; quorums; version vectors |
| 6 | [Partitioning](06-partitioning/README.md) | Range vs hash partitioning; hot keys; secondary indexes; rebalancing; routing |
| 7 | [Transactions](07-transactions/README.md) | ACID; isolation levels; lost updates; write skew; serializable execution |
| 8 | [The Trouble with Distributed Systems](08-distributed-systems-trouble/README.md) | Unreliable networks, untrustworthy clocks, process pauses, fencing tokens |
| 9 | [Consistency and Consensus](09-consistency-and-consensus/README.md) | Linearizability, causal order, 2PC, Paxos/Raft, ZooKeeper/etcd |

### Part III — Derived Data

| # | Chapter | What you'll get |
|---|---------|-----------------|
| 10 | [Batch Processing](10-batch-processing/README.md) | Unix pipes, MapReduce, distributed joins, Spark/Flink DAG engines |
| 11 | [Stream Processing](11-stream-processing/README.md) | Brokers, partitioned logs, CDC, event sourcing, windows, exactly-once |
| 12 | [The Future of Data Systems](12-future-of-data-systems/README.md) | Unbundling the database, end-to-end correctness, ethics of data |

---

## Suggested Reading Paths

**Backend developer joining a data-heavy team** → Ch 1 → 3 → 7 → 5 → 6 → 11.

**SRE / Platform engineer** → Ch 1 → 8 → 9 → 5 → 6 → 11.

**Engineer designing a new microservice architecture** → Ch 4 → 5 → 7 → 9 → 11 → 12.

**Data engineer building pipelines** → Ch 3 → 10 → 11 → 12.

**Anyone interviewing for senior backend / staff roles** → all of them; expect to be quizzed on Chs 5, 7, 8, 9, 11.

---

## Conventions Used in These Notes

- **Bold** for terms and definitions.
- Tables compare options where a choice exists.
- A "**Practical Cheat Sheet**" closes every chapter — a printable summary of rules of thumb.
- Worked examples use concrete, invented data; not direct examples from the book.
- Figures are referenced with their book numbering (Figure 5-3, etc.) and embedded inline as PNGs rendered from the source PDF.

---

## About These Notes

These notes are an **original synthesis** of the concepts in the book — paraphrased explanations, comparison tables, and worked examples written for a working developer audience. They are not a substitute for the book; they are a study companion that lets you internalize the material faster and refer back to it after the fact. Buy the book — it deserves a place on the shelf.

**Source:** *Designing Data-Intensive Applications* by Martin Kleppmann, O'Reilly Media, 2017. [book home page](https://dataintensive.net/)
