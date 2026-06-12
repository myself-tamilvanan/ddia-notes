# Chapter 10 — Batch Processing

> Take a big bounded dataset, run a job, produce a derived output. The pattern goes back to Unix `awk | sort | uniq`, scales out via MapReduce, and modernizes with Spark and Flink.

![Chapter map](images/chapter-map.png)

---

## Part III Prelude — Derived Data

Part III reframes the design space as two kinds of data: a **system of record** (the source of truth — usually a database) and **derived data** (caches, search indexes, materialized views, ML feature stores). Derived data can always be regenerated from the source of record by running an appropriate batch or stream pipeline.

The framing matters. Once you accept that derived state is recomputable, you stop being afraid to rebuild it; that opens up powerful patterns (immutable logs, reprocessing, log-based CDC, event sourcing) that the rest of Part III develops. Chapter 10 covers the batch path; Chapter 11 the stream path; Chapter 12 ties them together.

---

## 1. Three System Shapes

| Shape | Latency budget | Example |
|------|---------------|---------|
| **Service (online)** | ms | HTTP API, RPC backend |
| **Batch (offline)** | minutes–hours | nightly job, daily report, ML training |
| **Stream (near-real-time)** | seconds | Kafka topic consumer, materialized view |

This chapter is about batch. Batch jobs are characterized by:

- **Bounded** inputs (the dataset is what it is when you start).
- **Throughput** as the headline metric, not latency.
- **Deterministic, idempotent** outputs — you can always re-run.

---

## 2. Batch Processing with Unix Tools

The book starts with Unix because the lessons scale up. A web-server log analysis with one line:

```bash
cat access.log \
  | awk '{print $7}' \
  | sort \
  | uniq -c \
  | sort -rn \
  | head -5
```

Pull out the URL column, sort, count consecutive duplicates, sort by count, top 5. Pipelined, parallelizable, easy to reason about.

### The Unix Philosophy

A few principles to keep on the bathroom mirror:

- **Each program does one thing well.**
- **Compose by piping.** Programs are connected by streams of text.
- **Treat input as immutable.** Output goes to a new file; original is preserved.
- **Use the standard interface** (stdin/stdout) so anything can talk to anything.
- **Try things out early.** Re-running on the same input gives the same output.

These principles directly inform every batch framework since: immutable input, deterministic output, compose small operations into pipelines.

---

## 3. MapReduce and Distributed Filesystems

Hadoop generalized the Unix pipeline to many machines.

### Distributed Filesystem (HDFS / GFS / S3)

A cluster file system spreading large files across many nodes:

- Files split into **blocks** (typically 64–256 MB).
- Each block replicated 3× across different nodes.
- A NameNode tracks block locations; DataNodes store the bytes.
- Suited to write-once-read-many workloads with sequential I/O. Random small writes are painful.

Modern cloud equivalents: AWS S3, GCS, Azure Blob. These are object stores rather than POSIX filesystems but play the same role for batch jobs.

### A MapReduce Job

Conceptually it's two user-supplied functions and a sort:

1. **Map** — for each input record, emit one or more `(key, value)` pairs.
2. **(Shuffle and sort, done by the framework)** — group all pairs by key; sort.
3. **Reduce** — for each key, called once with the iterable of values; emits final records.

A word-count is the canonical example:

```
map(line):
  for word in line.split():
    emit(word, 1)

reduce(word, counts):
  emit(word, sum(counts))
```

Map runs on each data node, processing the local block ("compute moves to data" — saves network).
The shuffle phase moves intermediate `(key,value)` pairs across the network so all values for a key land on the same reducer.
Reduce runs in parallel across many machines, one partition of keys each.

![Figure 10-1 — MapReduce job topology and shuffle](images/figure-10-1.png)

### Fault Tolerance via Materialization

Each stage writes its output to HDFS. If a task fails, the framework re-runs it. Because inputs are immutable and the function is deterministic, the re-run produces the same output. This is the source of MapReduce's robustness.

The cost: writing every intermediate stage to disk is *slow*. A multi-stage pipeline pays the disk I/O at every boundary. Dataflow engines (next section) attack this.

### Reduce-Side Joins and Grouping

Joining two datasets in MapReduce is awkward but tractable. The trick: in the map phase, emit `(join_key, record)` for both sides. In the reduce phase you get all records for a key — both A's and B's — and emit cross-products.

**Sort-merge join** is the workhorse: input pre-sorted by join key, merge in O(n+m).

**Secondary sort** patterns — when you want records for the same key in a particular order at the reducer (latest-first for click-through analysis), you put the order info into the key and configure the partitioner/grouper carefully.

![Figure 10-2 — Reduce-side join shuffle](images/figure-10-2.png)

### Map-Side Joins

Skip the shuffle when one side is small or both sides are pre-partitioned the same way:

- **Broadcast hash join** — small side fits in memory; ship it to every mapper; each mapper joins by hash lookup. Very fast when one side is dim and the other is fact.
- **Partitioned hash join** — both inputs partitioned by the join key (e.g., both have 64 partitions on `user_id`). Each mapper joins one partition pair independently.
- **Map-side merge join** — both inputs already sorted by the join key; mappers stream through them in lockstep.

These avoid the heavy shuffle phase but require the precondition (pre-partitioning or one-side-small).

### Output of Batch Workflows

The output is rarely "an answer." It's typically a derived dataset built for downstream lookup:

- **A search index** — Lucene segments produced offline, swapped in atomically.
- **A key-value store snapshot** — for serving recommendations.
- **A pre-computed feature set** — feeding an ML model server.
- **A new database table or warehouse partition** — for analyst BI queries.

The pattern: batch jobs **produce immutable artifacts** that are atomically published. If the batch is wrong, publish a corrected artifact; nothing in production was mutated incrementally.

### Hadoop vs Distributed Databases

| Concern | Hadoop (HDFS + MR) | MPP database |
|---------|-------------------|-------------|
| Schema | schema-on-read | schema-on-write |
| Data import | drop a file | LOAD/INSERT |
| Storage | files (any format) | structured tables |
| Computation model | user code (Java, Python, …) | SQL |
| Fault tolerance | re-run task | re-run query |
| Hardware | commodity boxes | tuned appliance |
| Use case | data lake, ETL, ML | analytics-on-clean-data |

Hadoop's win was letting you **dump everything** into HDFS without committing to a schema. The MPP database wins on speed once the data is clean. Modern systems blur the line: data lakes (S3 + Parquet) + query engines (Athena, BigQuery, Presto/Trino, Spark SQL) give you both.

---

## 4. Beyond MapReduce

Three improvements addressed MapReduce's pain points: too many disk writes between stages, awkwardness for iterative algorithms, and low-level API.

### Materialization of Intermediate State → Dataflow Engines

Spark, Flink, Tez. Instead of "map / shuffle / reduce" as fixed stages, treat the whole job as a **DAG of operators**. Pipeline output directly from one stage into the next, in memory, with optional materialization at strategic points. Spark's RDDs / DataFrames are an example.

Gains:

- Multi-stage jobs run 5–50× faster than MR.
- Joins, group-bys, filters compose naturally.
- Easier to express via high-level API.

Tradeoff:

- A mid-stage task failure invalidates downstream stages; Spark uses **lineage** to recompute only what's lost.
- More memory pressure than MR — failed jobs sometimes get stuck OOM-spiraling.

![Figure 10-3 — DAG dataflow execution](images/figure-10-3.png)

### Iterative and Graph Processing — Pregel / BSP

PageRank, shortest paths, connected components iterate many times until convergence. MapReduce models this poorly (you write the whole graph to disk after every iteration).

**Pregel** (Google) and the open-source clones (Apache Giraph, GraphX on Spark) use the **Bulk Synchronous Parallel** model:

- Vertices have state.
- In each *superstep*, each vertex receives messages from the previous step, updates its state, and sends messages to other vertices.
- The framework synchronizes between supersteps.

Iterations are cheap because state stays in memory.

### High-Level APIs and Languages

Writing raw MapReduce is verbose. Higher-level abstractions:

- **Pig** — dataflow scripting; compiles to MR / Tez / Spark.
- **Hive** — SQL over HDFS; compiles to MR / Tez / Spark.
- **Spark DataFrames / SQL** — Pandas-style DataFrame API plus SQL.
- **Flink DataStream / DataSet API** — strongly typed, supports both batch and stream.
- **Beam** — unified model for batch and stream, multiple backends.

These let you express transformations declaratively; the engine handles the join algorithm, partitioning, and shuffle. You're paying the engine's optimizer to make those choices, just like SQL.

---

## 5. Worked Examples

### Top-N URLs without writing code

```bash
zcat access.log.gz \
  | grep -E '^[0-9.]+ - -' \
  | awk '{print $7}' \
  | sort -S 4G --parallel=8 \
  | uniq -c \
  | sort -rn \
  | head -100
```

Three sorts, three pipes; runs on a single laptop on multi-GB files thanks to external merge sort.

### Word-count in Spark / PySpark

```python
counts = (
    spark.read.text("hdfs:///logs/*.txt")
         .selectExpr("explode(split(value, ' ')) as word")
         .groupBy("word").count()
         .orderBy(F.col("count").desc())
)
counts.write.parquet("hdfs:///output/wordcounts/")
```

The DataFrame API hides shuffles. Catalyst (Spark's optimizer) picks the join and the partitioning.

### Broadcast hash join

```python
big   = spark.read.parquet("/sales/2026/")          # 200 GB
small = spark.read.parquet("/dim_product/")          # 80 MB

joined = big.join(F.broadcast(small), "product_id")  # explicit broadcast hint
```

`small` is shipped to every executor; no shuffle of `big`. Huge speedup when one side is tiny.

### Pre-compute search index from a batch job

```
nightly:
  1. read messages from data lake
  2. tokenize, stem, build inverted index Lucene-style
  3. write segments to /search-index/2026-06-13/
  4. atomically flip a symlink /search-index/current → 2026-06-13/
  5. search service is poll-based on the symlink — picks up new version on next request
```

If 2026-06-13/ is wrong, flip back to 2026-06-12/. Trivial rollback.

---

## 6. Summary

- Batch processing takes a bounded dataset and produces a derived artifact. The Unix-pipeline philosophy of "small composable steps, immutable input, deterministic output" scales up to large clusters.
- **MapReduce** generalized that to a distributed filesystem. Its fault-tolerance story is "materialize between stages and re-run." Robust, but slow.
- **Joins**: reduce-side (sort-merge) for arbitrary cases; map-side (broadcast / partitioned / merge) when preconditions hold.
- **Dataflow engines** (Spark, Flink) keep intermediate state in memory and use lineage to recover from failure. Faster and friendlier.
- **High-level APIs** (Hive, Spark SQL, Flink, Beam) let you write declarative jobs and let the optimizer pick the join algorithm.
- Production rule: outputs are immutable artifacts. Publish atomically; revert by republishing.

---

## 7. Practical Cheat Sheet

```
WHEN TO BATCH
  bounded input + tolerable latency (minutes+)
  rebuild a derived artifact from system of record
  ML training datasets, search indexes, BI extracts

ENGINE CHOICE
  ad-hoc on cluster filesystem        → Spark / Flink
  iterative graph                     → Pregel-style (GraphX / Giraph)
  ANSI-SQL on a data lake             → Presto / Trino / Athena / BigQuery / Spark SQL
  classic ETL                         → Hive / Spark
  one-off log crunch                  → still just Unix pipes

JOINS
  small × big                         → broadcast hash join
  both pre-partitioned                → partitioned hash join
  both pre-sorted by key              → map-side merge join
  none of the above                   → reduce-side sort-merge

IMMUTABILITY / IDEMPOTENCE
  inputs immutable in the lake (versioned by date)
  outputs written to a new path
  atomic publish (rename, symlink flip, manifest write)
  reproducible = re-runnable = safe to debug

SHARP EDGES
  data skew (one key has 90% of data) → salting, custom partitioner, broadcast
  small files problem on HDFS         → coalesce before writing
  shuffle is the cost                 → minimize it; co-partition where you can
```

---

**← Prev** [Chapter 9](../09-consistency-and-consensus/README.md) | **Next →** [Chapter 11: Stream Processing](../11-stream-processing/README.md)
