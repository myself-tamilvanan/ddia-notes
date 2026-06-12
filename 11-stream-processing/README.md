# Chapter 11 — Stream Processing

> Unbounded data, arriving continuously. The same primitives as batch (joins, aggregations, materialized views) but the math of time gets tricky and the fault tolerance becomes a discipline.

![Chapter map](images/chapter-map.png)

---

## 1. From Bounded to Unbounded

Batch processes a fixed input. Streams keep arriving forever: user clicks, sensor readings, GPS pings, DB change events. You can pretend the day's events are a "bounded" chunk and batch them, but the latency to the next analytical answer is at least one batch interval. Stream processing closes that gap to seconds.

The recurring themes:

- **Events** as the atomic unit, often immutable.
- **Brokers / logs** to ship them between producers and consumers.
- **Operators** (filter, join, aggregate, window) over the stream.
- **Time** as the central source of complexity.

---

## 2. Transmitting Event Streams

### Direct Messaging vs Brokers

You could just have producers TCP-connect to consumers directly. Doesn't scale beyond toy systems: consumers come and go, producers don't know who's listening, no buffering when consumers are slow, no replay.

The answer is a **message broker**: a service that producers write to, consumers read from. Two distinct broker styles:

#### Traditional message brokers (RabbitMQ, ActiveMQ, IBM MQ, AWS SQS)

- Messages roughly **transient** — once delivered and acked, gone.
- Queue is decoupled from the consumer; many consumers can compete for messages (work-queue / load-balancing semantics) or each consumer can subscribe to its own copy (fan-out / pub-sub).
- Ack-and-redeliver pattern: a message is held until acked; if the consumer dies before acking, redelivered. Risks **duplicate processing** if the consumer ran the side effect before acking → idempotency matters.

#### Partitioned log-based brokers (Kafka, AWS Kinesis, GCP Pub/Sub Lite, Apache Pulsar)

- Messages stored in an **append-only log**, replicated across brokers.
- Log is partitioned by key; each partition is an ordered sequence.
- Consumers track their own **offset** — the position in the log they've read up to. Acks are implicit (offset commits).
- Replay any past data by resetting the offset. Crucial property: rebuilding a derived store is as simple as "consume from offset 0."
- Retention by time (e.g., 7 days) or size; once expired, gone (or moved to cheaper tier).

![Figure 11-3 — Partitioned log with consumers tracking offsets](images/figure-11-3.png)

Log-based brokers won the architecture argument for data-pipeline workloads. RabbitMQ-style queues still dominate for plain task queues (workers picking up jobs).

### Log Compaction

For each key in a Kafka topic, you can ask the broker to keep only the latest message. Old keys get garbage-collected; "delete" is a special tombstone value. This lets the topic act as a **changelog** — a database table's full state, reproducible by replaying from the start.

---

## 3. Databases and Streams

The deep insight of this chapter: the **write-ahead log of a database is itself a stream**. If you expose it, every other system in your organization can stay in sync with the database for free.

### The Dual-Write Trap

Naïve pattern: app writes to the DB and also writes to a search index. Two writes, two networks, two ways to be inconsistent:

- DB write succeeds, search-index write fails → index missing the row.
- Both succeed but in different orders on different copies → diverging state.

You can't fix this at the app layer without a distributed transaction (which is expensive and brittle, Ch9). The right fix is to **stop dual-writing**.

### Change Data Capture (CDC)

Treat the DB as the source of truth. Capture its changes as a stream and feed every derived system from that stream.

Implementations:

- **Trigger-based CDC** — DB triggers write change rows to a side table; an external process reads the table. Works on most RDBMS; slow.
- **Log-based CDC** — read the DB's WAL or binlog directly. Postgres logical replication, MySQL binlog, MongoDB oplog. Debezium is the de facto open-source project — plugs into the DB's log and emits Kafka events.

![Figure 11-5 — CDC pipeline: DB log → broker → derived stores](images/figure-11-5.png)

Once CDC is in place, every downstream consumer (search index, cache, warehouse, recommendation system) tails the same Kafka topic. They never get out of sync with the DB beyond their replication lag. To bootstrap, take a consistent snapshot and play the log forward from the snapshot's LSN.

### Event Sourcing

CDC takes a mutable database and squirts a change stream out the side. **Event sourcing** flips this: model the application in terms of *immutable events* in the first place, and derive the current state from those events.

```
events:
  AccountOpened(id=1, owner="A", at=t0)
  Deposited(id=1, amount=100, at=t1)
  Withdrew(id=1, amount=20, at=t2)
  Withdrew(id=1, amount=30, at=t3)

current_state = fold(events) → balance = 50
```

Pros:

- The log *is* the source of truth. The DB is a derived projection — rebuild any time.
- Auditing comes for free — every change is preserved.
- New projections are easy: write a consumer that builds a different view.
- Backwards-compatible event evolution via schema-on-read (Ch4).

Cons:

- Mind-shift required: commands → events, not direct mutations.
- Sometimes events change in meaning over time — versioning is needed.
- GDPR-style "delete this user" is awkward in an immutable log; usually solved by *crypto-shredding* (encrypt each subject's events with a per-user key; delete the key to render them unreadable).

### State, Streams, and Immutability

A unifying observation: any database table is a **materialized view** over a log of writes. Every derived system in your stack (cache, search, KV store, ML feature, denormalized view) can be regenerated from the same log. This is the **unbundled database** idea developed further in Ch12.

---

## 4. Processing Streams

Operations on streams:

- **Filter** — drop events that don't match a predicate.
- **Map** — transform each event.
- **Aggregate** — sum/count over a window.
- **Join** — combine with another stream or table.
- **Side effects** — push to a system (search index, alerting, downstream queue).

Most stream processors (Flink, Kafka Streams, Spark Structured Streaming, Beam) expose these as DAGs of operators very similar to batch.

### Use Cases

- **Real-time analytics** — keep a dashboard up to date.
- **Materialized views** — update a derived store on every event.
- **Complex Event Processing (CEP)** — detect patterns ("user pressed login, failed, then succeeded from a new country in 5 s"). Esper, FlinkCEP.
- **Search index maintenance** — pipe CDC into Elasticsearch updates.
- **Fraud / anomaly detection** — stream features into a model.
- **Maintaining a cache invalidation feed** — emit events when underlying data changes.

### Reasoning About Time

Two times for every event:

- **Event time** — when it happened in the real world.
- **Processing time** — when the stream operator saw it.

They diverge constantly. A laptop opens after lunch and uploads buffered events from 9 AM. Across a cluster, clocks (Ch8) lie. Mobile networks add seconds of jitter.

If you aggregate by processing time, your "9 AM bucket" omits the laptop's events forever. If by event time, you need to handle **late arrivals**.

The standard tool is a **watermark**: a timestamp that asserts "we don't expect any more events with event time ≤ this point." When the watermark passes a window's end, you finalize that window.

You always have to choose: finalize early and miss the late events, or wait long enough and add latency. Modern engines (Flink, Beam) let you specify both — emit an early result on watermark, emit corrections when late events arrive.

### Windows

- **Tumbling** — fixed, non-overlapping (each minute).
- **Hopping** — fixed size, overlapping (5-minute window every 1 minute).
- **Sliding** — every event triggers a window of the past N events / N seconds.
- **Session** — group events until there's a gap of inactivity (user web session).

### Stream Joins

Three flavors with markedly different mechanics:

#### Stream–stream (window join)

Two unbounded streams; you want to match events. Example: clicks within 5 minutes of an ad impression.

- Both streams partitioned by the join key.
- Operators keep a sliding window of recent events from both sides indexed by key.
- For each event, look up the other side's window for matches.
- Window size = latency-vs-recall tradeoff.

#### Stream–table (enrichment join)

Each event enriches with reference data ("look up the user's country"). The table is large but slowly changing.

- Materialize the table locally — keep an embedded RocksDB or in-memory state.
- Keep the local copy updated by subscribing to the table's change log.
- The "table" is itself the result of consuming a log-compacted topic.

#### Table–table (materialized join)

Two streams of changelog events; maintain the join result as a third stream. Used by Kafka Streams' KTable joins.

### Fault Tolerance

Batch had "rerun the task." Streams can't restart from scratch — the stream is unbounded. Approaches:

- **Microbatching** (Spark Structured Streaming) — slice the stream into tiny batches, treat each like a batch job. Strong recovery, but you live with batch-sized latency.
- **Checkpointing** (Flink) — periodically snapshot operator state and the input position; on failure, restart all operators from the latest checkpoint and replay the log.
- **Idempotent writes** — every sink must tolerate duplicates (use idempotency keys / upserts).
- **Atomic commit / transactional outputs** — Kafka EOS uses transactional writes so that operator output + offset commit are atomic.

### Exactly-Once Is a Discipline, Not a Checkbox

Even with engine-level "exactly-once," the *side effects* you emit must be idempotent or transactional. A stream operator that calls an external REST API and that API isn't idempotent → you can still double-charge a customer.

The end-to-end rule: every sink either accepts an idempotency key, or accepts a transactional commit, or you accept at-least-once + deduplicate downstream.

---

## 5. Worked Examples

### Replace dual-writes with CDC

```
Before:
  app → INSERT into DB
  app → POST to search index
  (two networks, no atomicity, divergence likely)

After:
  app → INSERT into DB
  Debezium reads Postgres WAL → emits to Kafka topic `orders`
  consumer 1 → Elasticsearch indexer
  consumer 2 → cache invalidator
  consumer 3 → analytics warehouse loader
  Each consumer can be rebuilt from offset 0.
```

### Event-sourced bank account

```
events:
  AccountOpened(id=42, t=10:00)
  Deposit(id=42, amount=500, t=10:05)
  Withdraw(id=42, amount=200, t=10:30)
  Withdraw(id=42, amount=1000, t=10:35)  -- bug? business event nonetheless

aggregate (fold over events):
  balance = 300; one withdrawal needs flagging
  → emit OverdraftFlagged(id=42) as another event

ten years later analysts realize they want "trend in overdraft attempts."
no DB migration; write a new consumer that re-folds the topic, produces the view.
```

### Stream–stream join: ad attribution

```
streams: impressions, clicks   both partitioned by user_id
operator keeps 30-min sliding window keyed by user_id

on click(user, ad, t):
  for each impression(user, ad, t') in window where t-t' <= 30min:
    emit Attribution(user, ad, t' → t)
```

### Watermark and late events

```
window 12:00–12:01 (event time)
watermark advances past 12:01 at 12:01:10 (processing time)
operator emits "window 12:00–12:01 = 4 events"
late event arrives with event time 12:00:58 at 12:01:30
configured to emit corrections → operator re-fires with 5 events
downstream sink uses idempotency key (window_id) and overwrites.
```

---

## 6. Summary

- Treat the **log** as the system of record; everything else is a materialized projection that can be rebuilt.
- Stop dual-writing. CDC and event sourcing give you a single change stream that every downstream consumer follows.
- Stream operators look like batch operators with a *time* twist; event time vs processing time + watermarks handle late data.
- Joins come in stream–stream, stream–table, and table–table flavors with different state requirements.
- Fault tolerance is the engineering core: checkpointing + replayable log + idempotent sinks. "Exactly-once" is end-to-end discipline.

---

## 7. Practical Cheat Sheet

```
BROKER CHOICE
  task queue (workers picking jobs)        → RabbitMQ / SQS / Celery-style
  data pipeline / change feed              → Kafka / Pulsar / Kinesis
  small fan-out, low ops budget            → managed Pub/Sub (GCP), EventBridge

REPLACING DUAL WRITES
  use CDC (Debezium / Postgres logical / MySQL binlog)
  derive search, cache, warehouse from the same topic
  bootstrap downstreams with snapshot then tail the log

EVENT SOURCING
  worth it for: audit, replayability, multiple derived views, regulatory
  not worth it for: simple CRUD with no projections, small teams without infra

TIME
  prefer event time
  emit a watermark policy explicitly
  allow lateness window for stragglers; emit corrections downstream
  pick window type to match question: tumbling for "per minute",
    sliding for "rolling N seconds", session for user sessions

STREAM JOINS
  stream-stream  → bounded window join, both sides partitioned by key
  stream-table   → embedded state from a changelog topic
  table-table    → materialized output stream

FAULT TOLERANCE
  framework: checkpoints OR microbatches
  sinks: idempotent (upsert by id) OR transactional (Kafka EOS)
  always design for at-least-once first; layer exactly-once on top

ANTI-PATTERNS
  using wall-clock for event time
  unbounded operator state (no TTL, no window) → memory blowup
  dual-writes with no idempotency
  one giant single-partition topic — kills parallelism
```

---

**← Prev** [Chapter 10](../10-batch-processing/README.md) | **Next →** [Chapter 12: The Future of Data Systems](../12-future-of-data-systems/README.md)
