# Chapter 5 — Replication

> Keep copies of the same data on multiple machines. The hard part isn't copying — it's everything *after* the copy diverges, even momentarily.

![Chapter map](images/chapter-map.png)

---

## Part II Prelude — Distributed Data

Going from one machine to many buys you four things: scalability beyond one box, fault tolerance across machine failures, lower latency by serving users from nearby replicas, and the ability to fit a dataset that exceeds any single disk. It costs you the comforts of a single shared memory: clocks lie, networks drop, nodes pause, decisions need consensus. The next five chapters develop these themes; Chapter 5 is about copies and Chapter 6 is about slicing.

Three architectures appear repeatedly:

- **Shared memory** — one big SMP box. Simple but capped by hardware.
- **Shared disk** — many compute nodes, one storage (Oracle RAC). Limited scalability; contention.
- **Shared nothing** (the dominant model) — each node has its own CPU, RAM, disk. Replication and partitioning glue them together.

---

## 1. Why Replicate?

- Survive a node death (availability).
- Place data near users (latency).
- Scale read throughput (more replicas → more readers).
- Run analytics on a follower without slowing the primary.

The recurring difficulty: keeping the copies in sync **after** a write.

Three replication architectures dominate the literature: **single-leader**, **multi-leader**, **leaderless**.

---

## 2. Single-Leader (Primary–Replica) Replication

Picks one node as the **leader**. All writes go there. The leader streams its changes to **followers**, which apply them in the same order. Reads can be served by the leader or by any follower (eventual consistency).

This is the model for almost every traditional RDBMS in HA mode: PostgreSQL streaming replication, MySQL binlog, Oracle Data Guard, MongoDB replica sets, Kafka partitions, Redis.

### Synchronous vs Asynchronous

- **Synchronous** — the leader waits for the follower(s) to confirm before returning to the client. Strong durability; if the follower is slow or dead, writes stall.
- **Asynchronous** — leader returns immediately, follower catches up later. Fast; but a leader crash can lose the writes the follower hadn't received yet.
- **Semi-synchronous** — one follower synchronous, the rest async. Practical default — at least one durable copy without taking down the whole DB when a follower is slow.

![Figure 5-1 — Leader–follower data flow](images/figure-5-1.png)
![Figure 5-2 — Sync vs async timing](images/figure-5-2.png)

### Setting Up New Followers

You can't just `tar` the leader's data files while writes continue; you'll get inconsistent pages. Standard procedure:

1. Take a **consistent snapshot** of the leader (or a follower) at a known position in the replication log.
2. Copy the snapshot to the new follower.
3. New follower connects to the leader and replays the log from that position.
4. Eventually it catches up and joins as a normal follower.

### Handling Node Outages

- **Follower failure** — when it returns, ask the leader for everything since the last position it had. Catch up.
- **Leader failure** — a **failover** is required. Choose a new leader (usually the most up-to-date follower), reconfigure clients to write to it, reconfigure other followers to follow it.

Failover is fraught. Things that go wrong in real systems:

- **Lost writes** — async leader had data that no follower received. New leader chosen → the missing writes are silently dropped. GitHub had a famous incident here.
- **Split brain** — two nodes both think they're leader and both accept writes. Diverging databases. Fencing tokens (Ch8) are the fix.
- **Bad timeout choices** — failover too eager, you flap; too lazy, you sit broken.

### Implementation of Replication Logs

- **Statement-based** — ship the SQL. Breaks when statements are non-deterministic (`NOW()`, `RAND()`, side-effects of triggers).
- **Write-ahead log (WAL) shipping** — ship the disk-level WAL bytes. Tight coupling: the follower must run the same storage engine version. PostgreSQL streaming replication did this for years.
- **Logical (row-based) replication** — ship row-level change records (id, before, after). Decouples storage engine and replication. MySQL binlog row mode; Postgres logical replication. Also the format consumed by Change Data Capture pipelines (Ch11).
- **Trigger-based** — fire app-level triggers, write to a queue, ship asynchronously. More flexible, more error-prone, often slower.

---

## 3. Problems with Replication Lag

When you read from a follower, you get a **stale** view. Three common anomalies and their fixes.

### Reading Your Own Writes

User posts a comment, the leader stores it, the user's next page-load hits a follower that hasn't received the write yet — **the comment is missing.** The user blames you.

Fixes:

- For data the user just wrote, **read from the leader**.
- Or remember the leader's log position at write time and only read from a follower that has caught up to that position.
- Use timestamps with logical clocks so the client can specify "must be at least this fresh."

![Figure 5-3 — User can't see their own write through a stale follower](images/figure-5-3.png)

### Monotonic Reads

User refreshes a page. First request hits follower A (caught up). Second hits follower B (lagging). Data **goes backwards in time**.

Fix: **route a user's reads to the same replica** (consistent hashing on user id). They might still see stale data, but never *less* recent than what they already saw.

### Consistent Prefix Reads

Causal reordering across partitions: someone asks "Did you ride a bike to work?" and the answer "Yes" arrives first because it's on a different partition with shorter replication lag. The reader sees the answer before the question.

Fix: **causal ordering**. Either keep causally-related writes on the same partition, or use a system that preserves causal order across partitions (Ch9 returns to this).

![Figure 5-4 — Causally related writes arriving out of order](images/figure-5-4.png)

### General Solutions

These anomalies are not bugs in a particular database — they are inherent to async replication. Strategies range from "live with it" to "use a single-leader transaction with `READ-AFTER-WRITE`" to "buy a system with linearizable reads at the cost of latency" (Ch9). Pick consciously.

---

## 4. Multi-Leader Replication

Multiple nodes accept writes; each one is a leader for some, follower for others.

When you'd want this:

- **Multi-datacenter** — every DC has a local leader; writes are fast everywhere. Inter-DC replication is async.
- **Offline clients** — a mobile/desktop app is effectively a local leader; syncs when connected. Calendar, Notes, CouchDB sync.
- **Collaborative editing** — Google Docs, Figma. Every client is a leader for their own edits.

### Conflict Handling

Two leaders accept conflicting writes — same key, different values. Without resolution, the replicas diverge.

![Figure 5-7 — Concurrent conflicting writes on two leaders](images/figure-5-7.png)

Strategies, weakest to strongest:

- **Last-write-wins (LWW)** — pick the write with the highest timestamp. Easy. Loses data silently. Don't use for anything important.
- **Higher replica wins** — deterministic but arbitrary.
- **Concatenate / merge** — for unioned data (shopping cart adds), merge both.
- **Application-level resolution** — present both versions to the app, let it decide. CouchDB does this.
- **CRDTs** — Conflict-free Replicated Data Types. Counters, sets, sequences that *mathematically* merge without conflict. Used in Riak, Redis (CRDB), Automerge, Figma.
- **Operational Transformation (OT)** — pre-CRDT approach used by Google Docs.

### Topologies

How leaders propagate to each other:

- **Circular** — A → B → C → A. Simple; one bad link halts propagation.
- **Star** — central root; bottleneck and SPOF.
- **All-to-all** — every leader replicates to every other. Most robust; needs causality tracking.

![Figure 5-8 — Common multi-leader topologies](images/figure-5-8.png)

---

## 5. Leaderless Replication (Dynamo-style)

Cassandra, ScyllaDB, Riak, Voldemort. Every replica accepts writes; the client (or a coordinator on its behalf) sends each write to multiple replicas in parallel.

### Quorums

For N replicas, define:

- **W** — how many replicas must acknowledge a write before it's "done."
- **R** — how many replicas the read contacts and merges.

If `W + R > N`, you're guaranteed that read and write quorums overlap — at least one replica in the read set saw the write.

Common pick: N=3, W=2, R=2 — survives one node failure with no consistency loss.

![Figure 5-10 — Quorum read returning the freshest version](images/figure-5-10.png)

### Writing When a Node Is Down

- The client moves on if `W` succeed.
- The lagging replica catches up via **read repair** (every read compares versions; if a replica is behind, the coordinator pushes the new value to it) or **anti-entropy** (background Merkle-tree comparison).

![Figure 5-12 — Read repair caught a stale replica](images/figure-5-12.png)

### Limitations of Quorum Consistency

`W + R > N` gives **strong-ish** but not linearizable consistency. Edge cases:

- **Sloppy quorum** — if the "home" nodes are unreachable, the client may write to other nodes (hinted handoff). Then `W + R > N` no longer holds during the partition.
- **Concurrent writes** — quorum doesn't say which write wins.

### Sloppy Quorum and Hinted Handoff

When a network partition isolates clients from the home replicas, the client writes to *any* reachable node. The temporary holder remembers the hint and forwards the write home when the partition heals.

Pro: availability stays high.
Con: a read against the home nodes during the partition may miss the write entirely until the hint is delivered.

### Detecting Concurrent Writes

Multiple clients write to overlapping keys at the same time. Each replica may receive them in different orders. To merge:

- Treat each write as having a **version vector** — a list `(replica_id → counter)`.
- A write A *happens-before* write B if A's vector is element-wise ≤ B's. Then B supersedes A.
- If neither happens-before the other, they are **concurrent** — both must be kept (as **siblings**) and merged by the application.

Worked example — a shopping cart:

```
Initial:  cart = {} v=[]
Client X reads {}, adds "milk"  → writes {"milk"}        v=[X:1]
Client Y reads {}, adds "eggs"  → writes {"eggs"}        v=[Y:1]
Server sees both arrive — concurrent. Keeps both as siblings:
   {"milk"} v=[X:1]  and  {"eggs"} v=[Y:1]
Next client read merges siblings → app returns {"milk","eggs"} v=[X:1,Y:1]
```

A naive LWW would have dropped one of the items silently.

![Figure 5-14 — Two concurrent writes recorded as siblings](images/figure-5-14.png)

---

## 6. Summary

| Architecture | Strengths | Weaknesses |
|--------------|-----------|------------|
| Single-leader | Simple consistency; clear failover model | Leader is a write bottleneck and a SPOF until failover completes |
| Multi-leader | Geographic locality; offline-first apps | Conflict resolution is mandatory; topology decisions are subtle |
| Leaderless | High write availability; no failover step | Quorum math is a guarantee about *most* not *all* requests; concurrent-write resolution needs versioning |

Two themes run through the chapter:

- **Replication lag is real**; design your reads around the consistency model your replication choice gives you.
- **Concurrent-write detection is unavoidable** in multi-leader and leaderless systems. Version vectors are how you do it correctly.

---

## 7. Practical Cheat Sheet

```
ARCHITECTURE
  one writer / many readers          → single-leader (Postgres streaming, MongoDB)
  many writers across geos / offline → multi-leader + conflict strategy
  high availability, eventual consist→ leaderless (Cassandra/Riak) with W+R>N

SYNC vs ASYNC
  sync             durable but lock-step
  async            fast but loses data on leader crash
  semi-sync        one sync follower, rest async — usual default

REPLICATION LOG
  WAL shipping     tight coupling, fast
  row-based logical works across versions; feeds CDC
  statement-based  fragile when statements aren't deterministic

LAG ANOMALIES
  read-your-writes  pin user to leader for recent writes
  monotonic reads   pin user to one replica
  causal order      partition by causal unit OR use causal system

CONFLICT RESOLUTION (multi-leader / leaderless)
  LWW                fast & lossy — avoid for important data
  app-level merge    present siblings, decide in code
  CRDT               math handles it (counters, sets, sequences)

QUORUMS
  N=3 W=2 R=2 is the standard starting point
  sloppy quorum trades consistency for availability — set policy explicitly
  read repair + anti-entropy are required, not optional

CONCURRENT WRITES
  use version vectors; merge siblings
  never assume timestamps order — clocks lie (Ch8)
```

---

**← Prev** [Chapter 4](../04-encoding-and-evolution/README.md) | **Next →** [Chapter 6: Partitioning](../06-partitioning/README.md)
