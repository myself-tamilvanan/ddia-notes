# Chapter 7 — Transactions

> A transaction lets you group a bunch of reads and writes into one atomic, semi-magical unit. Knowing exactly which guarantees you're paying for is one of the highest-ROI bits of database literacy.

![Chapter map](images/chapter-map.png)

---

## 1. What "Transaction" Actually Promises

The word is overloaded. Vendors put **ACID** on the box, but the letters don't have fixed meanings across products. Be skeptical and read the docs.

- **Atomicity** — either all the writes in the transaction take effect, or none do. The thing that lets you safely retry a failed transaction. *Not* the same as the concurrency meaning of "atomic"; here it means "abortable / not partial."
- **Consistency** — a property of the application (invariants), not the database. C in ACID is famously the odd one out; databases give you the tools (constraints, transactions) but the application defines what "consistent" means.
- **Isolation** — concurrent transactions don't step on each other. The most subtle letter; the rest of this chapter is mostly about isolation.
- **Durability** — once committed, the write survives crashes. WAL + fsync + replication.

A note: distributed systems that say "ACID" usually weaken one or more letters, especially I. **NewSQL** systems claim to get the lot back; treat their fine print like a contract.

### Single-Object vs Multi-Object Operations

- A single-key write to a row is atomic in essentially every DB (write the row or don't).
- A multi-object write (update two rows in one tx) needs the engine to do real work — undo logs, locks, or MVCC.

If your DB doesn't support multi-object transactions (early MongoDB, most caches, many KV stores), you must encode the invariant some other way — e.g., merge multiple fields into one document, use sagas, or accept eventual consistency.

---

## 2. Why Weak Isolation Levels Exist

True serializable execution is expensive. Real DBs offer weaker isolation levels that allow some anomalies in exchange for throughput. Each level is *defined by which anomalies it prevents*.

### Read Committed

The most common default (PostgreSQL, Oracle, SQL Server).

Guarantees:

1. **No dirty reads** — you don't see writes from a transaction that hasn't committed.
2. **No dirty writes** — you don't overwrite a value written by an uncommitted transaction.

Implementation: row-level write locks for the writer; readers see the *prior committed value* (a separate copy) rather than blocking.

Doesn't prevent: **non-repeatable reads** (reading the same row twice in one tx and seeing different values), **lost updates**, **write skew**, **phantoms**.

### Snapshot Isolation (a.k.a. Repeatable Read in many engines)

PostgreSQL, MySQL InnoDB, Oracle, SQL Server, MongoDB (recent versions).

Each transaction sees a consistent snapshot of the entire database at the time it started. Readers never block writers and vice versa.

Implementation: **MVCC (Multi-Version Concurrency Control)**. The DB keeps multiple versions of each row, each tagged with the transaction id that created it. When you read, you see the version that was committed at your tx's start time. Garbage collection cleans up versions no live tx can see.

![Figure 7-7 — Snapshot isolation under MVCC](images/figure-7-7.png)

Use cases: long-running reports without blocking writes; complex queries that need a stable view.

Doesn't prevent: **lost updates**, **write skew**, **phantoms** (some implementations call this "repeatable read" but the SQL standard's RR is muddier).

### Preventing Lost Updates

Classic race: two clients read counter = 42, both add 1, both write 43. The second update silently overwrites the first. Increment got lost.

![Figure 7-1 — Lost update on a counter increment](images/figure-7-1.png)

Defenses:

- **Atomic write operations** — `UPDATE … SET count = count + 1 WHERE id = X`. Push the read+increment+write into one DB-side operation. Cheapest and most common fix.
- **Explicit locks** — `SELECT … FOR UPDATE`. Read with intent to modify; the row is locked until commit.
- **Automatic lost-update detection** — PostgreSQL's repeatable read detects and aborts; SQL Server can be configured similarly. App must retry.
- **Compare-and-set (CAS)** — `UPDATE … SET v = new WHERE v = old`. Won't update if someone else moved first. Great for KV stores without transactions.
- **Application-level merging** — for collaborative data (carts, documents), keep all conflicting writes as siblings and resolve at read.

### Write Skew and Phantoms

A subtler class of anomaly. Two transactions read the same set, each updates *different* rows in a way that, combined, breaks an invariant. No single row was concurrently written, so row locks don't catch it.

**Doctor on-call rota example:** invariant — "at least one doctor on call." Two doctors are on call. Doctor A reads the count (2) and updates her own row to "off". Doctor B reads the count concurrently (still 2) and does the same. Both commit. Now nobody is on call.

![Figure 7-8 — Two transactions creating write skew](images/figure-7-8.png)

**Phantom** = the read set changes underneath you because a *concurrent insert* added a new matching row. Example: meeting-room booking. You scan for overlapping bookings, find none, insert. Concurrently, another tx inserted an overlapping booking based on the same empty scan. Both commit.

Mitigations:

- Re-query the predicate after acquiring a lock (`SELECT … FOR UPDATE`) — works only if the rows already exist.
- **Materialize the conflict** — insert a row representing the resource ("on Tuesday 9am room A"), require everyone to lock that row.
- True serializable isolation.

---

## 3. Serializability — The Strong Guarantee

Serializable isolation: the outcome of running transactions concurrently is the same as if they had been executed one at a time in some order. No anomaly is possible.

Three families of implementation:

### 3.1 Actual Serial Execution

Just run them one at a time, single-threaded.

Sounds insane, but VoltDB / H-Store, Redis (per-key), and a few others do it. Modern RAM + storedprocs make it feasible.

Conditions for this to work:

- Whole dataset (or at least the working set) fits in RAM.
- Each transaction is fast — usually a single stored procedure submitted as one unit, no network round trips in the middle.
- Throughput stays single-CPU-bound — partition the dataset to use more cores.

When it doesn't fit, the model breaks down. But for OLTP with small predictable transactions, this is the simplest serializable implementation in existence.

### 3.2 Two-Phase Locking (2PL)

The classical mechanism (DB2, MS SQL Server default, MySQL InnoDB with `SERIALIZABLE`).

- Reads acquire **shared** locks. Writes acquire **exclusive** locks.
- A reader and a writer cannot hold their locks on the same row at the same time.
- Locks are held until commit/rollback — that's the "two-phase" part: phase 1 acquires, phase 2 releases all at once.

Solves write skew via **predicate / index-range locks**: a lock isn't on rows that exist; it's on a range of keys. New inserts in that range block until the lock releases. This is how 2PL prevents phantoms.

Costs:

- **Throughput collapses under contention.** Locking is fundamentally serializing.
- **Deadlocks** — two transactions waiting on each other. The DB detects cycles and aborts one; app must retry. Real-world workloads spend non-trivial CPU on deadlock detection.
- Latency variance is high — your transaction blocks until the lock holder commits.

### 3.3 Serializable Snapshot Isolation (SSI)

The newest of the three — first practical in 2008, used by PostgreSQL's `SERIALIZABLE`, FoundationDB, CockroachDB.

Idea: do an optimistic snapshot read like MVCC, but **track read sets**. At commit, check whether anyone wrote a key you read or read a key you wrote in a conflicting pattern. If yes → abort.

Key concepts:

- Each tx reads from its snapshot.
- The DB records "tx T read row R" and "tx T wrote row W."
- At commit, the DB looks for **rw-dependency cycles** between concurrent transactions.
- If a cycle would form, abort the tx that would close it.

Pros:

- Reads never block writes, writes never block reads — great for high read-heavy workloads.
- Aborts happen only under genuine conflict; uncontested transactions are nearly as fast as snapshot isolation.

Cons:

- High contention → high abort rate. App must retry.
- More memory and bookkeeping than plain MVCC.

---

## 4. Isolation Levels Compared

| Level | Dirty read | Lost update | Read skew (non-repeat) | Write skew / phantoms |
|------|-----------|-------------|-----------------------|----------------------|
| Read uncommitted | ✗ | ✗ | ✗ | ✗ |
| Read committed   | ✓ | ✗ | ✗ | ✗ |
| Snapshot / RR    | ✓ | partial | ✓ | ✗ |
| Serializable     | ✓ | ✓ | ✓ | ✓ |

"Read committed" is what you get unless you ask otherwise. Promotion to snapshot/RR or serializable is a per-transaction decision in most engines.

---

## 5. Worked Examples

### Lost update on counter

```sql
-- BAD (lost update possible)
SELECT count FROM page_views WHERE page = '/home';
-- app reads 42, adds 1
UPDATE page_views SET count = 43 WHERE page = '/home';

-- GOOD (single-row atomic)
UPDATE page_views SET count = count + 1 WHERE page = '/home';
```

### Account transfer (write skew flavor)

```sql
-- Two concurrent withdrawals each "checking" the same balance
BEGIN;
SELECT balance FROM acct WHERE id = 7;   -- both see 100
-- both decide it's safe to take 80
UPDATE acct SET balance = balance - 80 WHERE id = 7;
COMMIT;
-- Result under read-committed: balance = -60 (invariant violated)
```

Use either a single `UPDATE … SET balance = balance - 80 WHERE id = 7 AND balance >= 80` (cheap, race-safe), or wrap in `SERIALIZABLE`, or take `SELECT … FOR UPDATE`.

### Phantom: meeting-room booking

Two clerks read "no booking for room A Tuesday 9–10"; both insert. Under snapshot isolation both commit. Fix: serializable, or a unique constraint on `(room, hour)` that materializes the conflict.

---

## 6. Summary

- ACID is real but vendor-specific. Read your DB's isolation docs, not the marketing slide.
- **Read committed** prevents dirty reads/writes — that's the default, that's nearly always not enough for money or counters.
- **Snapshot isolation** gives you a stable view across the tx; great for reports; doesn't prevent lost updates without help.
- **Serializable** is the only thing that actually prevents write skew and phantoms. Implementations differ: serial execution (VoltDB), 2PL (classical), SSI (Postgres, CockroachDB).
- When you can't get serializable, recognize the anomaly pattern and use the cheapest mitigation: atomic operations, `SELECT FOR UPDATE`, CAS, or materializing conflicts.

---

## 7. Practical Cheat Sheet

```
ISOLATION DEFAULTS
  PostgreSQL / Oracle / SQL Server   READ COMMITTED
  MySQL (InnoDB)                    REPEATABLE READ (snapshot-like)
  Distributed NewSQL (Spanner/CRDB) SERIALIZABLE
  Check yours.

PICK A LEVEL
  read-only reporting              snapshot/RR
  counter increment, money         single-row atomic op or SERIALIZABLE
  "check then insert"              SERIALIZABLE or unique constraint
  collaborative edit               app-level merge (siblings)
  long ad-hoc analytical query     snapshot

LOST UPDATE FIXES (cheapest → strongest)
  atomic UPDATE x = x + 1
  CAS  UPDATE … WHERE v = oldv
  SELECT … FOR UPDATE
  SERIALIZABLE

WRITE SKEW FIXES
  materialize the conflict (unique index, lock row representing predicate)
  SELECT … FOR UPDATE on the constraint rows
  SERIALIZABLE

DEADLOCK / SERIALIZATION ABORT
  Expect retries in your app code; backoff with jitter.

PERFORMANCE HINTS
  Keep transactions short. Long tx = long locks = contention storm.
  Don't hold a transaction open across a user think-time or a network hop.
  Index every WHERE in a `SELECT FOR UPDATE` — full table scans + locking = doom.
```

---

**← Prev** [Chapter 6](../06-partitioning/README.md) | **Next →** [Chapter 8: The Trouble with Distributed Systems](../08-distributed-systems-trouble/README.md)
