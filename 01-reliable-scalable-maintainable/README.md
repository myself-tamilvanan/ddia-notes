# Chapter 1 — Reliable, Scalable, and Maintainable Applications

> A working developer's lens on the three non-functional properties that drive every architectural decision in a data-intensive system: **reliability**, **scalability**, and **maintainability**.

![Chapter map](images/chapter-map.png)

---

## 1. Thinking About Data Systems

Most modern back-end services are not "an application talking to a database." They are a **composite data system** assembled from a handful of specialized building blocks:

- A primary store of record (relational or document database).
- One or more caches (Redis, Memcached) to absorb hot reads.
- A search index (Elasticsearch, OpenSearch) for full-text or faceted queries.
- A message queue or stream (Kafka, RabbitMQ) for asynchronous work.
- An analytics warehouse (BigQuery, Snowflake, Redshift) for ad-hoc reporting.
- Sometimes a graph or time-series store for specialized workloads.

The application code stitches these together behind a single API, and clients have no idea how the request fans out internally.

![Figure 1-1 — A typical composite data system](images/figure-1-1.png)

Once you treat your system this way, three concerns dominate:

| Concern | One-line definition |
|---------|--------------------|
| **Reliability** | The system keeps working correctly under adversity (faults, mistakes, attacks). |
| **Scalability** | The system has reasonable strategies for growing load without falling over. |
| **Maintainability** | Different people can productively work on it over time without fear. |

These three are not optional "ilities." They are the only properties that survive the lifetime of a system; features come and go, but a system that crashes weekly, melts at 10× load, or no one dares to change is dead.

---

## 2. Reliability

### Fault vs Failure

A **fault** is one component deviating from spec. A **failure** is the whole system not delivering its service. Reliability work is the discipline of building **fault-tolerant** systems: ones in which faults exist but do not become failures.

You cannot reduce fault probability to zero. So you design assuming faults occur and engineer for graceful degradation. Netflix's "Chaos Monkey" — deliberately killing production nodes — is the logical conclusion of this mindset.

### Hardware Faults

Disks die (~2-5% AFR on commodity SSDs), DIMMs flip bits, power supplies blow, network cards drop packets, whole racks lose power. Historically these were handled with redundancy inside a single big machine (dual PSUs, RAID, ECC RAM). At cloud scale that's no longer enough — the cost-effective answer is software-level tolerance: replicate data across many cheap machines and accept that any one of them can vanish.

### Software Errors

Worse than hardware: software faults tend to be **correlated**. A bug triggered by a leap second, a kernel panic on every node at 03:14 UTC, a Linux kernel bug that hits all VMs of a given image — these don't fail one node at a time, they fail all of them. There is no silver bullet; defenses are:

- Careful assumption-checking at interface boundaries.
- Process isolation so a misbehaving subsystem can be killed and restarted.
- Production monitoring with alerts that compare current behavior to historical baseline.
- Comprehensive testing including fault injection in staging.

### Human Errors

Operators are the single biggest source of outages — anywhere from 40-80% of incidents trace back to a human action. Useful counter-measures:

- Design abstractions and APIs that make the right thing easy and the wrong thing hard.
- Decouple the place people experiment from production (real staging, sandbox tenants).
- Test extensively at all levels — unit, integration, end-to-end, manual exploratory.
- Make recovery from bad changes fast: easy rollback of config and code, ability to recompute derived data, ability to revoke an accidentally-issued credential.
- Detailed monitoring of *both* performance metrics and *error* rates.
- Good operational practice and training. Runbooks. Game days.

### How Important Is Reliability?

For consumer apps where the failure cost is "a parent missing a photo upload," tolerable reliability is much lower than for a hospital or a stock exchange. The right level is a business decision tied to **cost of downtime** vs **cost of redundancy**. Don't apply five-nines effort where two-nines would do — that engineering time is better spent on features that ship revenue.

> **Cheat sheet — reliability**
> - Distinguish fault (component) from failure (service).
> - Hardware: assume nodes die; replicate.
> - Software: assume bugs are correlated; isolate and monitor.
> - Humans: design for safe operation; make rollback cheap.
> - Match the reliability target to the cost of an outage, not vibes.

---

## 3. Scalability

Scalability is **not a property** — it's a question: *if load grows in dimension X by factor Y, what are our options for coping?*

You can't answer it without two preliminaries.

### Describing Load

Pick **load parameters** that match your workload's shape. Examples:

- Web server: requests per second.
- Database: ratio of reads to writes; size of working set vs RAM.
- Cache: hit rate.
- Chat: simultaneous active users.

The Twitter timeline example from the book is the canonical illustration. There are two designs for "show me the most recent tweets from people I follow":

1. **Pull on read.** Look up the follower's followees, query the tweets table for each, merge.
2. **Push on write.** When a user tweets, fan it out into every follower's pre-computed timeline cache.

Both work. The fan-out-on-write design has cheap reads (just read your inbox), but writes from a celebrity with 30M followers fan out 30M ways. So Twitter ended up with a hybrid: most users use fan-out-on-write; celebrities use fan-out-on-read; the timeline is the union.

![Figure 1-2 — Read-time and write-time tradeoffs in a Twitter-like timeline](images/figure-1-2.png)
![Figure 1-3 — A hybrid pull/push timeline architecture](images/figure-1-3.png)

The load parameter that *actually matters* here is the **fan-out distribution per tweet** — the number of followers of the tweeting user. Without that, "tweets per second" is misleading.

### Describing Performance

Once load is defined, ask: *how does performance change as load grows?*

Two interpretations:

- Hold resources constant, increase load → what happens to latency/throughput?
- Increase load → what extra resources do we need to hold performance constant?

Both require choosing a performance metric.

For **batch** workloads (Hadoop, ML training), it's typically **throughput**: records per second.

For **online** workloads, it's **response-time distribution**. And here the book's most quoted point applies: **the mean is useless; report percentiles.**

| Percentile | What it means |
|-----------|---------------|
| p50 (median) | Half of users see this latency or less. The "typical" experience. |
| p95 | The worst 1 in 20 requests. Often the slowest user-visible UX issue. |
| p99 | Tail latency. Important for retries, SLOs, and bad actors. |
| p99.9 / p99.99 | Used by Amazon: the 0.01% slowest requests still matter because they hit the users with the most data and the most spend. |

Two operational consequences:

1. **Tail latency amplification** — if a single user-facing request makes 100 backend calls in parallel, the *user-perceived* latency is governed by the *slowest* backend call. So even a 1% slow tail means the user sees a slow request most of the time.

2. **Histograms, not averages, in your monitoring.** Reservoirs, t-digests, HDRHistogram. Don't average percentiles across servers — recombine the histograms.

![Figure 1-4 — Latency distribution with mean vs percentiles](images/figure-1-4.png)
![Figure 1-5 — Tail latency amplification through fan-out](images/figure-1-5.png)

### Approaches for Coping with Load

Two broad strategies:

- **Vertical scaling (scale up).** Bigger machine. Simple. Cheap up to a point; then prohibitively expensive and ultimately bounded by physics.
- **Horizontal scaling (scale out).** Add more machines. Cheap per-unit but introduces distributed-systems pain (covered in chapters 5–9).

Real systems mix both: a beefy primary DB for the write path, horizontally-scaled stateless app tier, sharded caches and search indexes. The mix is *workload-specific*: there is no general "scalable architecture," only an architecture suited to a specific load shape.

**Stateless** services scale horizontally with near-zero design effort. **Stateful** services (your database, your queue) require thinking about partitioning and replication — Ch5 and Ch6.

**Elastic** vs **manually scaled** — elasticity is great for spiky load, overhead for steady load. Operating an elastic DB is materially harder than operating a manually-resized one.

> **Cheat sheet — scalability**
> - Define load parameter(s) before defining "scalable."
> - Report p50/p95/p99/p99.9, never just averages.
> - Watch tail latency under fan-out — the user pays the slowest call.
> - Stateless tier first (cheap), stateful tier last (expensive).
> - Don't pre-scale; design so scaling out is *possible*, scale when load justifies it.

---

## 4. Maintainability

Most of the cost of a system is in keeping it running after launch: shipping changes, debugging incidents, paying down tech debt, onboarding new engineers. The book breaks maintainability into three sub-properties.

### Operability

Make life easy for the people on call. Concretely:

- Good monitoring of internal state (not just black-box probes).
- Predictable behavior: avoid surprises, document quirks.
- Self-healing where reasonable (automatic restarts, leader re-election); manual control where automatic decisions would be dangerous.
- Decoupling production from operator tooling, so a tooling bug doesn't take down the system.
- Avoid magic — sysadmin should be able to understand why the system is doing what it's doing.

### Simplicity

The enemy of simplicity is **accidental complexity** — complexity that has nothing to do with the problem the user cares about and everything to do with the implementation. Examples: tangled implicit dependencies between modules, magical reflection-based wiring, brittle build orchestration.

The main weapon is good **abstractions** that hide implementation detail behind a small, well-named interface. SQL is the canonical example: it hides indexing, caching, query planning, and storage layout behind a relational interface. Bad abstractions leak; good ones compose.

### Evolvability (also called extensibility)

Requirements change. Your data model changes. Code that is hard to change becomes a fortress around stale business assumptions. Disciplines that help:

- Agile and test-driven development at the small scale (CI/CD safety net).
- At the large scale: explicit schema versioning, backward/forward-compatible encodings (Ch4), reversible migrations, well-thought-out data ownership boundaries between services.
- Refactoring as a normal activity, not an emergency.

---

## 5. Summary

| Property | Failure to invest produces… |
|----------|-----------------------------|
| Reliability | Outages, lost data, lost trust |
| Scalability | Performance cliffs under growth |
| Maintainability | Velocity decay, fear of change, attrition |

These three are not architectural choices on day one — they are *ongoing* properties you have to defend against entropy. The rest of the book gives you the technical primitives (storage engines, encoding, replication, transactions, consensus, batch and stream pipelines) to defend them in practice.

---

## 6. Practical Cheat Sheet

```
RELIABILITY
  fault ≠ failure                    redundancy converts faults to non-failures
  correlated software bugs           the scary class — process isolation, fault injection
  human error dominates              easy rollback, real staging, runbooks
  match target to outage cost        five-nines costs ~10× three-nines

SCALABILITY
  pick the right load parameter      Twitter: fan-out distribution, not tweets/sec
  report percentiles, not means      p95, p99, p99.9
  tail latency amplifies via fan-out p99 of 1 call → typical experience under 100 fan-out
  scale stateless first              stateful is hard; design for partition+replicate

MAINTAINABILITY
  operability                        good monitoring, predictable ops surface
  simplicity                         kill accidental complexity with good abstractions
  evolvability                       schema versioning + reversible migrations
```

---

**Next →** [Chapter 2: Data Models and Query Languages](../02-data-models-and-query-languages/README.md)
