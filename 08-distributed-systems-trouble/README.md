# Chapter 8 — The Trouble with Distributed Systems

> Everything that can go wrong in a distributed system will, eventually, at 3 AM. This chapter catalogs the canonical hazards: unreliable networks, untrustworthy clocks, and unbounded process pauses. Internalize them or be blindsided by them.

![Chapter map](images/chapter-map.png)

---

## 1. Faults and Partial Failures

Single-machine programs have a clean failure model: the whole machine works, or it doesn't. Distributed systems have the awkward middle: **partial failure** — some components are fine, some are dead, some are *neither* (slow, partitioned, lying).

Two cultures handle this differently:

- **Supercomputing / HPC** — homogeneous, tightly coupled, fail-stop. Crash one node and the whole job dies; you checkpoint and restart.
- **Cloud / commodity** — heterogeneous, loosely coupled, expect partial failure. The system stays up while individual nodes thrash.

This chapter is firmly in the second camp. You design assuming nodes are slow, lying, or gone — and your system survives anyway.

A crucial corollary: there is no perfect detection of partial failure. The best you can do is **timeouts plus design that tolerates ambiguity**.

---

## 2. Unreliable Networks

The network's failure modes are richer than newcomers expect:

- Packet dropped.
- Packet delivered after a long delay (sometimes minutes).
- Packet delivered out of order.
- Recipient received, *sent ack*, ack dropped.
- Recipient received, processed, then crashed before responding.
- Recipient is fine but a switch quietly dropped your half of the connection.

A request that doesn't get a reply gives you **zero information** about whether it ran.

### Network Faults in Practice

Cloud and data center networks are not as reliable as marketing slides suggest. Studies from Microsoft, Google, etc. show:

- Switch failures, link flaps, BGP misconfigurations, partial partitions (A↔B works, A↔C works, B↔C doesn't).
- "Network partitions don't happen in modern data centers" is wrong; they happen, and you must design for them.

The famous **Jepsen** test suite has demonstrated severe consistency bugs in many widely-used databases by injecting network partitions.

### Detecting Faults

There is no reliable, fast, accurate failure detector — Chandra & Toueg proved it formally. In practice:

- **Application-level heartbeat** — best you can do. Set timeouts large enough to avoid false positives, small enough to react.
- **TCP keepalive / RST** — handles graceful socket closes, not silent partitions.
- **Load balancer health probes** — fine for the LB, not enough for stateful protocols.

### Timeouts and Unbounded Delays

A timeout is a bet: "if I don't hear back in T, the node is dead." Too short → false positives → cascading failovers. Too long → real outages drag on.

Network delays are theoretically **unbounded** — there's no upper limit on how long a packet can be queued in a switch under congestion. So no static timeout is "correct"; you tune.

Decent defaults: choose T as a small multiple of the observed p99 RTT under load; use exponential backoff; add jitter; mark a node "suspect" before "dead" and let other nodes weigh in before failing it over.

### Synchronous vs Asynchronous Networks

- **Synchronous** networks (the old telephone system) reserve bandwidth per call; delay is bounded.
- **Asynchronous packet-switched** networks (the internet, your data center) are statistical multiplexers; delay depends on load.

We accept unbounded delay because packet switching is much more efficient under bursty workloads — which all modern workloads are. The price is that your code has to tolerate it.

---

## 3. Unreliable Clocks

Every machine has two clock types:

- **Time-of-day clock** (`gettimeofday`, `System.currentTimeMillis`, `time.time()`) — what humans call "the time," synced to NTP, **can jump backwards** during sync, can be wildly wrong if NTP is broken or VM was suspended.
- **Monotonic clock** (`clock_gettime(CLOCK_MONOTONIC)`, `System.nanoTime()`) — guaranteed never to go backwards; useless for inter-machine comparison; great for measuring elapsed time on one machine.

### Clock Sync Quality

NTP routinely gives milliseconds-of-accuracy synchronization, sometimes microseconds with PTP and dedicated hardware. But:

- A laptop with bad NTP can be **seconds** off.
- A misconfigured server, leap-second mishandling, or a VM resume can produce **minute-scale skew**.
- Across data centers, even healthy clocks drift apart by tens of ms.

### Relying on Synchronized Clocks Is a Trap

The temptation: timestamp every write; resolve concurrent writes by latest-wins (LWW). This is what Cassandra and DynamoDB used to do by default.

Failure mode: clock A is 100 ms ahead of clock B. A writes at "12:00:00.100" (real time 12:00:00.000). B writes at "12:00:00.050" (real time 12:00:00.050). The *later* real-world write loses because its clock is slower. Data silently dropped.

Worse, **garbage-collected runtimes can pause the process** for hundreds of ms or even seconds. By the time you wake up, your timestamp may be stale, you might have lost your lease, and the consequence might be silent corruption.

Spanner's TrueTime is the most rigorous answer: it returns an **interval** `[earliest, latest]` rather than a single timestamp, and waits out the uncertainty before committing.

For the rest of us, the rule is: **never use wall-clock time for ordering correctness.** Use logical clocks (Ch9) — Lamport timestamps, version vectors — and rely on consensus for global ordering.

### Process Pauses

Your application can be paused for an arbitrary duration with no warning:

- **GC stop-the-world** (Java, Go before recent versions, CRuby) — hundreds of ms is normal, multiple seconds happens.
- **VM live migration** (you didn't even know).
- **Hypervisor scheduling** on a noisy neighbor.
- **Page fault into swap** — disastrous; disable swap on database hosts.
- **Laptop closing the lid.**
- **System suspend / hibernate.**

While paused, you do not exist on the network. You wake up and proceed as if no time has passed. Anything depending on "I'm still the leader because I got a lease 10 seconds ago" is suddenly wrong.

This is why distributed locks need **fencing tokens** (next section).

---

## 4. Knowledge, Truth, and Lies

In a distributed system, **what is true** is not what any single node believes. It's what the system as a whole agrees on.

### The Truth Is Defined by the Majority

A node may *think* it's alive and well; the rest of the system disagrees, and the rest is what counts.

Concretely: leader election uses majority votes; a node that loses the vote is no longer leader even if it doesn't yet know.

### Fencing Tokens — the Antidote to GC-Pause Splitbrain

Suppose you implement a distributed lock. Client A acquires it, then GC-pauses for 30 s. The lock service times out the lease and grants the lock to client B. Client A wakes, thinks it still holds the lock, writes to storage. The storage cheerfully accepts the write — *now you have corruption*.

Fix: every lock grant returns a **fencing token**, a monotonically increasing number. The storage requires every write to carry a token ≥ the highest one it has ever seen, and rejects lesser ones. A's old token (33) is below B's current token (34); A's write is rejected.

![Figure 8-5 — Fencing token prevents stale-leader writes](images/figure-8-5.png)

This is the *only* reliable way to defend against process pauses. Locks alone don't cut it.

### Byzantine Faults

So far we assumed nodes *crash or stay silent* — they don't actively lie. A **Byzantine fault** is a node that returns wrong answers, contradicts itself, forges signatures.

Most internal infrastructure ignores Byzantine — it assumes your own datacenter's nodes are honest. Byzantine fault tolerance matters when:

- Aerospace / safety-critical (signed multi-replica votes).
- Untrusted peer networks (blockchain consensus is essentially BFT plus economic incentives).

BFT is materially harder and slower than crash-stop protocols. Use it when your threat model requires it; don't add it for fun.

### System Models

When you read a distributed-systems paper, three timing models appear:

- **Synchronous** — bounded delay, bounded clock skew. Mostly theoretical.
- **Partially synchronous** — usually behaves bounded, occasionally lapses. The real world.
- **Asynchronous** — no timing assumptions whatsoever. Hard to do anything in.

And three node-failure models:

- **Crash-stop** — nodes die and stay dead.
- **Crash-recovery** — nodes die and may come back; on-disk state persists.
- **Byzantine** — nodes may lie.

And two correctness flavors:

- **Safety** — "nothing bad happens." Once violated, it stays violated. Required.
- **Liveness** — "something good eventually happens." May be temporarily violated during outages; you wait it out.

You want safety always. Liveness is your operational goal.

---

## 5. Worked Scenarios

### Stop-the-world GC pause loses leadership

```
T=0    leader L holds lease, latest token = 33
T=5s   L starts a 30 s GC pause
T=11s  ZK lease expires; followers elect new leader L', token = 34
T=20s  L' writes log entry with token 34, storage records it
T=35s  L wakes up, still thinks it's leader, sends write with token 33
       → storage rejects (33 < 34). Safe.
       Without fencing tokens: write would commit, corruption follows.
```

### LWW silently drops a write under clock skew

```
clock_A = clock_B + 1.0 sec (A is fast)
real time 12:00:00  client → A: SET x = 1   timestamped 12:00:01
real time 12:00:00.4 client → B: SET x = 2  timestamped 12:00:00.4
merge by max timestamp → x = 1 (the older real write)
The newer real-world write was lost because B's clock reads earlier.
```

### Half-open TCP connection

```
A opens TCP to B. Sends a request. Switch silently drops B's side.
A's kernel keeps the socket open for hours — TCP keepalive is off by default.
A's application sees: "request sent, no reply yet." It waits.
And waits.
Set an application-level timeout. TCP alone is insufficient.
```

### Partial partition

```
A ↔ B works.   A ↔ C works.   B ↔ C broken.
A thinks the whole cluster is fine.
B and C accuse each other of being dead.
Both attempt failovers. Confused.
Cure: quorum-based decisions. Whoever can't reach a majority steps down.
```

---

## 6. Summary

- The network can drop, delay, reorder, or duplicate any packet. Your code must tolerate that.
- Wall-clock time is **untrustworthy** for ordering. Use monotonic clocks for elapsed time on one machine; use logical clocks or consensus for global ordering.
- Processes can pause for arbitrary periods. Anything that relies on "I checked my lease 10 ms ago" is wrong.
- **Fencing tokens** are how you keep a pause-stricken node from corrupting state under a lock.
- Truth is what the *majority* of nodes agree on, not what one node believes.
- Distinguish crash-stop, crash-recovery, and Byzantine; pick a model and stick to it.
- Distinguish safety (never violated) from liveness (eventually satisfied); design so that safety holds even when liveness fails temporarily.

---

## 7. Practical Cheat Sheet

```
ASSUMPTIONS THAT WILL HURT YOU
  "The network is reliable"           — it isn't. Partitions happen.
  "Latency is zero"                   — it isn't. p99 dominates UX.
  "Bandwidth is infinite"             — it isn't. Cross-DC is expensive.
  "The network is secure"             — it isn't, unless you proved it.
  "Topology doesn't change"           — it changes constantly.
  "There is one administrator"        — there isn't, in any real org.
  "Transport cost is zero"            — TCP setup, TLS handshake, MTU, …
  "The network is homogeneous"        — different links have different SLAs.
(These are the eight fallacies of distributed computing. Print them.)

CLOCKS
  Use CLOCK_MONOTONIC for any "elapsed since" check on one machine.
  Never use wall clocks for ordering across machines.
  Treat NTP-synced wall clocks as accurate to tens of ms at best.
  Watch out for leap seconds and VM live migrations.

LEASES & LOCKS
  Always pair with fencing tokens at the receiver.
  Lease duration ≫ longest plausible GC pause.
  On a long pause, voluntarily relinquish before writing.

TIMEOUTS
  Choose as multiple of observed p99 RTT under load.
  Use exponential backoff + jitter on retries.
  Mark a node "suspect" before "dead"; require quorum to confirm.

FAILURE MODEL HYGIENE
  Choose crash-stop or crash-recovery, document it, stick to it.
  Don't pay for BFT unless you actually face Byzantine actors.
  Test with deliberate partitions (Toxiproxy, Jepsen) — you'll find bugs.
```

---

**← Prev** [Chapter 7](../07-transactions/README.md) | **Next →** [Chapter 9: Consistency and Consensus](../09-consistency-and-consensus/README.md)
