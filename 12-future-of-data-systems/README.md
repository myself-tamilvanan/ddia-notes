# Chapter 12 — The Future of Data Systems

> Take everything from the previous eleven chapters and ask: what should we *actually* build? The chapter is half technical synthesis, half ethics — and both halves matter.

![Chapter map](images/chapter-map.png)

---

## 1. Data Integration: Stop Pretending One Tool Will Do Everything

Real organizations always have many data systems: an OLTP database of record, a search index, a cache, a warehouse, ML feature stores, a graph store for one feature, an audit log for compliance. The question isn't "which one wins" but "how do we keep them consistent."

The two failure modes:

- **Dual writes from the app** — app writes to DB and search index in code. Out of order writes, partial failures, drift over time. We've seen this in Ch11.
- **Periodic batch full-refresh** — every night truncate-and-reload from the source. Works but stale and brittle.

The pattern the book advocates is **derived data from a single source of truth via a log**:

```
                                       ┌─→ search index
   app → (system of record) → CDC log ─┼─→ cache
                                       ├─→ warehouse
                                       └─→ ML features
```

Every derived system tails the log; every derived system can be **rebuilt from scratch** by replaying. The single source of truth is the database (with its WAL) or, even better, an explicit event log.

### Lambda Architecture and What Came After

Nathan Marz's Lambda Architecture proposed running **two** pipelines: a batch one for accurate, slow results and a streaming one for fast, approximate ones, with a serving layer that merges them. It works but is operationally painful — two codebases, two ways to be wrong.

Kappa (proposed by Jay Kreps and others) collapses this: only one pipeline, the streaming one. To "reprocess" historical data, just re-consume the log from offset 0. Modern engines (Flink, Spark Structured Streaming) make this realistic.

The book's recommendation: stop maintaining parallel batch and stream pipelines for the same problem. Use a unified framework or pick one paradigm.

---

## 2. Unbundling the Database

A traditional database is a monolith: storage engine, query planner, transaction manager, index maintainer, replication subsystem, cache, durable log, all in one box.

The Kafka-centric ecosystem effectively **unbundles** these:

| Database internal | Kafka-era equivalent |
|------------------|----------------------|
| WAL | Kafka topic / event log |
| Replication | Brokers replicate partitions |
| Indexes | Materialized views in derived stores (Elasticsearch, Redis, Postgres) |
| Cache | Same — derived projection of the log |
| Trigger / materialized view | Stream processor (Flink, Kafka Streams) |
| Query planner | Application code reading from materialized projections |

The win: each component is best-of-breed for its role and can scale independently. The cost: you've replaced one shared monolith with an ecosystem you have to operate.

### Composing Data Storage Technologies

Once you've unbundled, the new design challenge is **composition**: which derived stores to maintain, how to keep them in sync, how to do failover, how to evolve schemas. The earlier chapters' tools all reappear here — replication discipline (Ch5), partitioning (Ch6), encoding evolution (Ch4), idempotent updates (Ch11).

### Designing Applications Around Dataflow

Instead of "the app talks to the DB," picture **the app as a node in a graph of data flows**:

- A request comes in.
- The app appends events to the log.
- Stream processors pick up the events and update derived views.
- Subsequent queries are answered from those views — never directly from the writes.

This is the same architecture as Event Sourcing + CQRS, generalized: writes and reads use different stores, the writes feed a log, the reads come from materializations.

### Observing Derived State

A subtle implication: clients reading from derived views see slightly stale data (replication lag of the stream processor). Most use cases are fine with this, but some are not. Mitigations:

- Push the **derived view to the client** itself via subscriptions/SSE/WebSocket — the client receives updates as the view updates. Firebase, Hasura, Meteor, et al.
- For read-your-writes guarantees, attach a write's log-position to the response; the read waits for the view to catch up to that position.
- Tolerate the lag and design UX for "this number may be a second old."

---

## 3. Aiming for Correctness

### The End-to-End Argument for Databases

Saltzer, Reed, and Clark's classic networking principle: functions should be implemented at the endpoints, not in the middle. Trying to put "exactly-once delivery" in the network is a fool's errand; the application has to be idempotent anyway.

Applied to databases: even with a perfectly transactional DB, the *operation chain that goes end-to-end* needs idempotency. A user clicks "pay" twice; the form is resubmitted; the network retries. The DB tx is atomic but you charged twice. Real exactly-once requires deduplicating at the boundary using an **idempotency key** — the client generates a unique id and the server records it.

This idea generalizes: pure ACID can't save you from anything that crosses a process boundary. You always need to think about how the *system* — clients, networks, brokers, databases — provides end-to-end correctness.

### Enforcing Constraints

Uniqueness constraints across partitions are surprisingly hard. A unique-username feature where users live on different partitions: how do you guarantee two people can't grab `alice`?

Approaches:

- **All requests for that name → one partition** (hash by name). One DB does the check.
- **Consensus protocol** — Ch9 — slow but correct.
- **Partitioned log + dedup** — append requests to a log partitioned by name; the first one to be accepted wins; downstream consumers honor that. Linearizable via the log's total order.
- **Eventual + reservations** — allow temporary conflict, reconcile with rules. Used by some collaborative apps.

For constraints across *multiple* values (e.g., balance never negative when transferring between accounts), atomic commit (Ch9) or careful event modeling — split the transfer into two events with reservation semantics.

### Timeliness vs Integrity

A useful separation:

- **Timeliness** — how recent is the data? Eventual consistency violates timeliness but is often acceptable.
- **Integrity** — is the data correct, no missing or duplicate records? Integrity is **non-negotiable**.

You can buy timeliness back later (with faster pipelines, with retries). You can't buy integrity back without a forensic reconciliation. So if you have to compromise one, compromise timeliness; never integrity.

### Trust, but Verify

Hardware silently corrupts bits, software has bugs, replication can drop messages. Long-lived data needs **end-to-end checksums** and **audits**.

- Immutable event logs make audits possible — replay and compare.
- Merkle trees / hash chains let you prove a record was not retroactively altered.
- Cross-system reconciliation jobs: every night, recompute totals from raw events and compare to projected views; alert on mismatch. Banks have done this forever; you should too for anything money-shaped.

This is also what blockchain systems do at extreme cost — a globally-replicated immutable log with cryptographic verification. For most internal use cases, a Kafka topic with an audit job buys 95% of the value at 1% of the cost.

---

## 4. Doing the Right Thing

The book closes with ethics. Software engineers building data systems have outsized social impact and routinely under-think it.

### Predictive Analytics

Models built on historical data **encode the past's biases** and project them onto new decisions. Predictive policing sends officers to neighborhoods where past arrests happened — generating more arrests in those neighborhoods — feeding the next iteration of the model. The system is not predicting crime; it's reproducing enforcement bias.

Hiring algorithms, credit scoring, insurance pricing, parole risk scoring, ad targeting — the failure mode is the same: bias laundered through math acquires false objectivity.

Engineering responses:

- **Audit training data for representativeness** before shipping.
- **Track outcomes by demographic slice** — if you can't measure disparity, you're hiding it.
- **Give people a way to challenge a decision** the model made about them.
- **Don't pretend the model is neutral.** It encodes choices made by the people who built it.

### Privacy and Tracking

The default mode of data collection is "grab everything and we'll figure out a use later." This is:

- **Risky** — every byte you keep is a byte that can leak.
- **Asymmetric** — the user doesn't know what's collected or who sees it.
- **Often illegal** — GDPR, CCPA, and equivalents require purpose, minimization, retention limits, deletion on request.
- **Ethically corrosive** — even legal data collection conditions users into expecting surveillance.

Practical hygiene:

- **Minimize.** Collect what you need; delete what you don't.
- **Retain on a clock.** Default retention should be days/months, not "forever."
- **Right to be forgotten.** Build deletion in from day one. In immutable-event systems use *crypto-shredding*: encrypt each subject's data with a per-subject key, delete the key to render it permanently unreadable.
- **Auditable access logs.** Who read what data when.
- **Be explicit with the user.** Not the legal-checkbox kind; the readable-paragraph kind.

The book closes with an argument that data engineers ought to think of themselves more like civil engineers: a profession that recognizes its work affects people who didn't sign up to be affected, and acts accordingly.

---

## 5. Summary

- The future is **federated, log-centric, and event-driven** — many specialized stores fed from a single change log instead of a monolithic database.
- **Stream-first pipelines** subsume batch by treating reprocessing as a feature.
- Correctness is **end-to-end**: idempotency at the boundary, audits across systems, integrity protected even when timeliness suffers.
- Constraints across partitions are real engineering work — consensus or partitioned-log dedup, never hand-waving.
- The ethical responsibilities are not optional. Bias, surveillance, asymmetric power are the dominant downsides of data systems at scale.

---

## 6. Practical Cheat Sheet

```
ARCHITECTURE
  one system of record (DB or log)
  derived stores fed by CDC / event log
  reprocess = replay from offset 0
  prefer one (stream) pipeline over Lambda's two

CORRECTNESS
  idempotency keys at every boundary
  end-to-end checksums for long-lived data
  reconciliation job comparing log-replay to live views
  immutable audit log for anything money-shaped

CONSTRAINTS
  partition by the constraint key (e.g. username)
  use a partitioned log + dedup table for uniqueness
  use consensus for global atomic decisions, sparingly
  prefer eventual + compensation over distributed transactions

TIMELINESS vs INTEGRITY
  if you must trade — keep integrity, sacrifice timeliness
  buy timeliness back with faster pipelines later

PRIVACY DESIGN
  minimize collection
  short retention + explicit deletion
  per-user encryption keys, crypto-shred on delete
  audit access; show users what you have

ETHICS CHECKLIST FOR ML / PREDICTION
  who is excluded by the training data
  what feedback loop does deployment create
  who can challenge the decision
  who carries the downside risk
```

---

## 7. Closing Thought

This is the rare technical book whose final chapter steps outside the technical frame and asks you to take the work seriously as a *practitioner with obligations*. Worth re-reading periodically — the rest of the field is mostly building toward this architecture, and the ethical questions don't get easier.

---

**← Prev** [Chapter 11](../11-stream-processing/README.md) | **Top →** [Index](../README.md)
