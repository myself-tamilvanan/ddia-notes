# Chapter 9 — Consistency and Consensus

> The deepest chapter in the book. We've seen what can go wrong (Ch8); now we build the primitives that survive it. Linearizability, causal order, and consensus — and what each one really costs.

![Chapter map](images/chapter-map.png)

---

## 1. Consistency Guarantees — A Ladder

When developers say "consistency" they mean many incompatible things. The literature gives them a ladder. Stronger guarantees are easier to reason about but more expensive to provide.

| Guarantee | Intuition | Cost |
|-----------|-----------|------|
| **Eventual** | All replicas eventually agree, no order promise | Cheapest |
| **Read-your-writes** | You see your own previous writes | Cheap — route by user id |
| **Monotonic reads** | You don't see time go backwards | Cheap — pin user to a replica |
| **Causal** | If A happened before B, every observer sees A then B | Mid — version vectors |
| **Linearizable** | The whole system behaves as if a single up-to-date copy | Expensive — needs consensus or quorum |
| **Strict serializable** | Linearizable + serializable | Most expensive |

The rest of the chapter explores the top half.

---

## 2. Linearizability

Operationally: a register is **linearizable** if every operation appears to take effect atomically at some single point in time between its invocation and its response, and once any client sees the new value, everyone subsequently sees it (or something newer).

Equivalently: **the system pretends there's only one copy.** No matter how many replicas exist, behavior is indistinguishable from a single up-to-date register.

![Figure 9-1 — A linearizable history](images/figure-9-1.png)
![Figure 9-2 — A non-linearizable history (one client sees A=0 after another saw A=1)](images/figure-9-2.png)

### What Linearizability Is Not

- **Serializability** (Ch7) is about transactions — multiple operations atomic together.
- Linearizability is about *single objects* — one operation at a time, but visible globally.

A system can be one without the other. Combined, "strict serializability" is what Spanner and CockroachDB aim for.

### Why You Sometimes Need It

- **Locks & leader election** — only one leader at a time; everyone must agree which.
- **Uniqueness constraints** — only one user can grab a particular username.
- **Counters where exactness matters** — fuel gauges, bank balances.
- **Cross-channel timing dependencies** — a service notifies another via a queue that a row is ready; the consumer reads the row, must see it.

If you can avoid these (e.g., issue UUIDs offline instead of contesting usernames), do — linearizability is expensive.

### How to Implement It

- **Single-leader replication** with synchronous read from the leader.
- **Consensus** (Paxos/Raft) — see Section 5. Linearizability falls out.
- **Multi-leader and leaderless are generally not linearizable.** Even `W + R > N` quorums can break linearizability in subtle race conditions during quorum changes.

![Figure 9-6 — Quorum reads do not give linearizability under concurrent writes](images/figure-9-6.png)

### The Cost (CAP Theorem, More Carefully)

Brewer's CAP gets misquoted. Precise version:

> *During a network partition*, a system has to choose between **C** (linearizable) and **A** (every non-failed node still answering).

If the partition makes a quorum unreachable, a CP system stalls; an AP system replies but might serve stale data. Outside partitions both are achievable.

Even without partitions, linearizability requires synchronous coordination → higher latency and lower throughput than weaker models. That's the *real* cost in normal operation.

![Figure 9-8 — Linearizable systems sacrifice availability under partition](images/figure-9-8.png)

---

## 3. Ordering Guarantees

Linearizability implies a total order. But total order is often more than you need; **causal order** is a cheaper alternative that captures the relationships that actually matter.

### Causal vs Total

- **Total order** — every pair of operations is comparable. Operations form a single global sequence.
- **Partial / causal order** — only causally related operations are ordered. Concurrent operations are unordered.

Causal order is enough for many problems: "the question must appear before its answer," "the photo must exist before someone tags themselves in it," "a comment must come after the post."

### Lamport Timestamps

A clever construction (1978). Each node keeps a counter. Every operation gets a `(counter, node_id)` tag. On receive, set local counter to `max(local, received) + 1`. The pair is a total order; **and that total order is consistent with causality.**

```
Node A: counter=0
A: write x=1, tag (1, A)
A sends to B: B sees (1, A), bumps B's counter to 2
B: write y=2, tag (2, B)
A reads B's write, bumps to 3
A: write z=3, tag (3, A)

Order: (1,A) < (2,B) < (3,A)
A's causal predecessor x=1 is correctly before z=3.
```

Lamport timestamps give a total order. They do **not** tell you about *concurrent* operations — for that you need version vectors (Ch5).

### Total Order Broadcast — Equivalence with Consensus

A **total order broadcast** (a.k.a. atomic broadcast) is a protocol where every node sees the same sequence of messages in the same order, even under failures. This is provably equivalent to consensus: if you have one, you have the other.

Kafka topics, ZooKeeper's atomic broadcast (Zab), Raft's log, all implement this.

### Sequence Number Ordering

Single-leader systems get a total order for free — the leader assigns increasing sequence numbers to writes. The replication log is the sequence; followers apply it in order.

In a leaderless system, Lamport timestamps + a consensus-backed log of "what counted as committed" can substitute. CockroachDB uses HLC (hybrid logical clocks) — wall-clock with a Lamport-style monotonic adjustment.

---

## 4. Distributed Transactions and Two-Phase Commit

You want a single transaction to span multiple partitions (or multiple databases). Atomically commit, or atomically abort. **Two-phase commit (2PC)** is the classical protocol.

### The Protocol

A **coordinator** drives the transaction. **Participants** are the partitions / databases.

1. **Prepare phase.** Coordinator asks each participant "can you commit?" Each one either:
   - Persists the transaction's effects to a durable log and replies `yes` — *committing themselves* to the outcome.
   - Replies `no` (some constraint violated).

2. **Commit phase.** If all participants said yes, the coordinator writes its own commit decision to a durable log, then tells everyone to commit. If any said no, it tells everyone to abort.

![Figure 9-9 — 2PC sequence diagram](images/figure-9-9.png)

### Failure Modes

The lethal one: **after a participant has voted yes, the coordinator dies.** That participant is in **prepared** state — it has *promised* to commit or abort whatever the coordinator decides — and cannot proceed without that decision. Until a new coordinator (or the old one's log) tells it, it's stuck holding locks. This is **2PC's blocking nature**.

Production 2PC implementations (XA transactions) put the coordinator's log on shared storage so a recovered coordinator (or a manual operator) can finish the job. In practice 2PC is rarely the right answer because of:

- The locking footprint.
- The cross-system coupling.
- Operator interventions during real outages.

### Heuristic Decisions and Other Sins

XA allows participants to "heuristically" commit or roll back on their own when stuck. This is correctness-violating — different participants can pick differently and the transaction's atomicity is gone. Document the resulting reconciliation work; expect to do it.

---

## 5. Fault-Tolerant Consensus

Consensus is the problem: a group of nodes must agree on **one value** despite some of them failing. Once agreed, every node knows the value and will never change its mind.

Algorithms in this family:

- **Paxos** (Lamport, 1989/1998) — the theoretical foundation; notoriously hard to implement.
- **Multi-Paxos** — Paxos repeated for a sequence of decisions (i.e., a log).
- **Raft** (Ongaro & Ousterhout, 2014) — Paxos restated for understandability; the modern default. Used by etcd, Consul, CockroachDB, TiKV.
- **Zab** — ZooKeeper's variant.
- **Viewstamped Replication** — predates Paxos, philosophically similar.

### Properties

All consensus algorithms guarantee:

- **Uniform agreement** — no two nodes decide differently.
- **Integrity** — no node decides twice.
- **Validity** — the decided value is something some node proposed.
- **Termination** — every non-failed node eventually decides (so long as a majority stays up).

### Sketch of Raft

- Time divided into **terms** with monotonically increasing numbers. Each term has at most one leader.
- Nodes start as followers. When a follower's election timeout fires (no heartbeat from leader), it becomes a **candidate** and asks for votes.
- Each node votes for at most one candidate per term, voting only for candidates whose log is at least as up-to-date as their own.
- A candidate with majority votes becomes leader; it sends heartbeats to suppress further elections.
- The leader appends client requests to its log and replicates them. An entry is **committed** once a majority has it.
- On leader failure → new election with a higher term.

This pattern gives you both a leader (for normal operation) and a fault-tolerant commit log (for safety) in a single protocol.

### Use Cases

| Problem | Consensus primitive |
|--------|---------------------|
| Leader election | "decide which node is leader" |
| Atomic commit across partitions | "decide commit or abort" |
| Uniqueness constraint | "decide which client wins the contended key" |
| Membership / configuration changes | "decide the new cluster membership" |

If a problem reduces to "everyone must agree on this one value, with surviving-majority tolerance," you want a consensus algorithm — almost certainly already implemented by ZooKeeper or etcd. Use one rather than rolling your own.

### Limitations

- A **majority** must be alive. You can survive `f` failures out of `2f+1` nodes — five-node cluster tolerates two.
- It's **synchronous** in spirit — every decision involves a round trip to a majority. Cross-DC consensus is slow.
- It cannot make progress while partitioned from majority.
- Membership changes are subtle — joint-consensus reconfiguration is built into Raft for a reason.

---

## 6. Membership and Coordination Services

ZooKeeper, etcd, Consul: small, slow databases whose entire purpose is **coordinating** larger systems.

What they actually do well:

- **Linearizable atomic operations** — `compare-and-set` on a key. Foundation for distributed locks and leader election.
- **Total order broadcast** — change notifications delivered in a globally consistent order.
- **Failure detection** — ephemeral nodes (znodes) that disappear when their session ends.
- **Membership** — "who are the live brokers?"
- **Configuration storage** — small, rarely-changing config that everyone needs to agree on.

You should not store large data here, and you should not put it on the request path. It's coordination infrastructure for *other* systems: Kafka brokers register in ZK, Cassandra cluster topology in ZK or now Gossip, Mesos/Kubernetes use etcd.

### Distributed Lock with ZooKeeper

The canonical recipe:

```
1. Each client creates an ephemeral sequential znode under /locks/x.
2. List the children; if your znode has the lowest seq, you hold the lock.
3. Otherwise, watch the znode just before yours; when it disappears, retry step 2.
4. To release, delete your znode (or let your session end).
```

The seq number doubles as a **fencing token** (Ch8) for safe writes to whatever the lock protects.

---

## 7. Worked Examples

### Lock implemented over linearizable storage works; over leaderless quorum does not

```
linearizable storage:
  client A:  CAS key "lock" : (None → "A")  → success
  client B:  CAS key "lock" : (None → "B")  → fails: current value is "A"

leaderless quorum (Cassandra-style):
  A writes ("A", t=10) to replicas r1, r2 — quorum 2 of 3, success
  B writes ("B", t=11) to replicas r2, r3 — quorum 2 of 3, success
  Now r1=A, r2=B, r3=B
  Both clients think they hold the lock. Disaster.
```

Quorum reads can produce LWW resolution, but the **client already returned success** to both writers before any read. The damage is done.

### 2PC coordinator crash

```
Coordinator says PREPARE to A, B, C.
A: yes (logs prepared, locks held)
B: yes (logs prepared, locks held)
C: yes (logs prepared, locks held)
Coordinator crashes before sending COMMIT.

A, B, C are stuck — they have promised, they can't unilaterally abort.
Until a recovered coordinator (with intact log) tells them, locks stay held.
Operators sometimes pry XA participants apart with `xa rollback` or
heuristically commit, but this is dangerous.
```

### Raft leader election

```
Term 5 leader L crashes.
F1: election timeout expires, becomes candidate at term 6, votes for self.
F1 asks F2, F3 for votes. Both grant (F1's log >= theirs).
F1 has majority → leader at term 6.
F1 sends heartbeats; F2, F3 reset their timeouts.
New writes go through L' = F1, committed once F1+F2 or F1+F3 ack.
Old L wakes up still thinking it's leader, sends append at term 5;
F2, F3 reject (term 5 < 6). L steps down.
```

---

## 8. Summary

- Pick the **weakest** consistency model that satisfies your invariants. Linearizability is convenient but expensive.
- **Causal** order is often enough and is achievable cheaper (version vectors, hybrid logical clocks).
- **Total order broadcast = consensus**; if you have a Kafka topic or a Raft log, you have one. Use it.
- **2PC** atomically commits across partitions but blocks on coordinator failure. Use sparingly; prefer event-driven patterns (Ch11/12).
- **Consensus** (Paxos / Raft) is the foundation for linearizable systems and surviving up to `f` failures of `2f+1` nodes.
- **Don't roll your own.** ZooKeeper / etcd / Consul exist for a reason.
- Distinguish **safety** (correctness) from **liveness** (progress). Consensus stops making progress under permanent majority loss; correctness is still preserved.

---

## 9. Practical Cheat Sheet

```
PICK THE WEAKEST GUARANTEE THAT WORKS
  read-your-writes       pin user to leader
  monotonic reads        pin user to a replica
  causal                 version vectors / HLC
  linearizable           single-leader sync OR consensus
  serializable           Ch7 + a transactional engine

WHEN YOU NEED CONSENSUS
  leader election
  membership changes
  unique constraint under contention
  atomic commit across partitions
  → use ZK or etcd; don't roll your own

CONSENSUS LIMITS
  majority must be reachable
  cross-DC consensus ≈ slow (round-trip per decision)
  reconfigure cluster carefully (joint consensus / one node at a time)

2PC PITFALLS
  blocking on coordinator failure
  long lock hold times
  heuristic outcomes diverge — manual cleanup
  prefer outbox / saga / event sourcing for cross-system atomicity

CAP IN ONE SENTENCE
  "during a partition, choose linearizable or available"

CLOCKS REPRISE
  for total order use a Lamport timestamp + node id, never wall time
  for elapsed time use a monotonic clock
  HLC = clever wall-clock + Lamport-bump fallback (CockroachDB)
```

---

**← Prev** [Chapter 8](../08-distributed-systems-trouble/README.md) | **Next →** [Chapter 10: Batch Processing](../10-batch-processing/README.md)
