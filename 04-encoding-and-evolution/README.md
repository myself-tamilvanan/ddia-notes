# Chapter 4 — Encoding and Evolution

> Schemas change. Old code talks to new data; new code talks to old data. How do you make that survivable?

![Chapter map](images/chapter-map.png)

---

## 1. The Compatibility Problem

In any system that's been alive longer than a sprint, two versions of code run side-by-side:

- During a rolling deploy, half the fleet is on N-1 and half on N.
- On the client side, mobile apps lag for weeks or months.
- Stored data was written by ancient versions and is still being read.

So encodings have to support two directions:

- **Backward compatibility** — newer code can read what older code wrote.
- **Forward compatibility** — older code can read what newer code wrote (gracefully — usually by ignoring fields it doesn't know).

Plus a constant nuisance: **encoding** (also called serialization or marshalling) — turning an in-memory object into bytes and back.

---

## 2. Formats for Encoding Data

### Language-specific (avoid for storage / wire)

`pickle` (Python), `Serializable` (Java), `Marshal` (Ruby) — easy to use, but:

- Locked to one language.
- Often include arbitrary code paths during deserialization → security risk (Java deserialization RCE bugs are infamous).
- Versioning is poor.
- Performance and size are usually bad.

Reasonable for in-process caches; never for a wire format or a stored format.

### Text-based: JSON, XML, CSV

JSON is the workhorse of the web. Pros: human readable, ubiquitous, schema-optional. Cons:

- Numbers are ambiguous (no distinction between int and float; JS truncates at 2^53).
- No binary type (must base64-encode).
- No schema enforcement built in (JSON Schema exists, lives outside the format).
- Strings are large compared to binary encodings.

XML: more powerful (namespaces, schemas) but verbose. CSV: column types are guessed; quoting rules vary.

**Binary variants of JSON** — MessagePack, BSON (MongoDB), CBOR, Smile. Smaller than JSON; still self-describing (no schema). Modest space savings (~30%); main benefit is faster parse.

### Schema-based binary: Thrift, Protocol Buffers, Avro

These require a separate schema (an IDL file) that both sender and receiver have. The wire encoding is compact and fast because it skips field names — just a tag and a value.

#### Thrift / Protobuf — field tags

```protobuf
// schema v1
message User {
  required string name = 1;
  optional int32  age  = 2;
}
```

Each field has a **tag number** (`1`, `2`). On the wire, only `(tag, type, value)` is encoded — no `"name":` text.

Schema evolution rules:

- **Add a field** → safe if it's optional (default value applies to old data, new readers see default).
- **Remove a field** → safe if it was optional. The tag must never be reused.
- **Change a field's name** → safe (names are not on the wire).
- **Change a field's type** → unsafe; the bytes won't reinterpret. Add a new tag instead.
- **Change required ↔ optional** → required is generally a footgun, modern Protobuf removed it.

![Figure 4-1 / 4-2 — Thrift encoding with tagged fields](images/figure-4-1.png)
![Figure 4-3 — Protobuf binary layout](images/figure-4-3.png)

#### Avro — writer and reader schemas

Avro takes a different route. The bytes contain only the *values* in field order; field names and types live in a **separate schema**.

Two schemas come into play:

- The **writer schema** — what was used to encode the data.
- The **reader schema** — what the consumer wants.

Avro **resolves** them: it matches fields by *name*, skips writer-only fields, supplies defaults for reader-only fields, coerces compatible types. No tag numbers needed.

![Figure 4-5 — Avro field-name-based schema resolution](images/figure-4-5.png)

When to use Avro vs Protobuf?

- **Lots of records, one schema**: store the writer schema once at the head of the file (Hadoop, Kafka). Avro wins on space.
- **Dynamic / lots of distinct schemas**: Avro's name-based matching makes generated schemas easy.
- **Cross-team RPC with strong type contracts and code-gen**: Protobuf and Thrift have richer tooling around gRPC.

#### Schemas earn their keep

Schema-based formats give you:

- Compact bytes (often 3–10× smaller than JSON).
- Documented, evolvable contracts.
- Compile-time type safety for both ends.
- Cross-language clients via code-gen.

The cost is operational: you have to manage a schema registry and a deploy story.

---

## 3. Modes of Dataflow

Data flows from one process to another in three patterns. Each has different evolution constraints.

### A. Dataflow through Databases

The writer is the process that did `INSERT`; the reader is whatever app fetches the row later — possibly months later, possibly a different version of the same app, possibly a different team.

The pattern: **data outlives code.** A column added in v5 must still be readable when v4 reads the row (forward compat) and v4's row must still be readable when v5 reads it (backward compat).

Pitfall: an old app reads a row, doesn't recognize the new field, mutates the row, writes back — **dropping the new field by accident**. Modern frameworks preserve unknown fields on round-trip. Make sure yours does.

![Figure 4-6 — Old app must preserve new fields on write-back](images/figure-4-6.png)

For schema migrations: most modern DBs (PostgreSQL, MySQL) support online `ALTER TABLE ADD COLUMN` cheaply, but type changes typically require a copy-and-swap. **`NOT NULL DEFAULT` on a populated table** is a classic dangerous migration — historically it rewrote every row.

### B. Dataflow through Services (REST and RPC)

Two services talking. Compatibility is bidirectional.

**REST** is a style, not a protocol. URLs identify resources, HTTP verbs identify actions, payload is usually JSON. Pros: simple, debuggable, browser-native, cacheable, ubiquitous tooling. Cons: weak schema contract; field name conflicts are common.

**RPC** (gRPC, Apache Thrift, Avro IPC, classic XML-RPC / SOAP) — call a remote function as if it were local. Pros: strong typed contract, code-gen, faster wire (Protobuf bytes). Cons: harder to debug from a shell, less browser-friendly, leaks the abstraction (network is *not* a local call — see Ch8).

|                  | REST | gRPC |
|------------------|------|------|
| Encoding         | JSON/XML | Protobuf |
| Contract         | OpenAPI (optional) | .proto (required) |
| Browser-friendly | yes | needs gRPC-Web shim |
| Streaming        | server-sent events / HTTP/2 | first-class |
| Debuggability    | curl-friendly | needs tooling |
| Polyglot clients | trivial | via code-gen |

Evolution: both must preserve forward and backward compatibility because servers and clients deploy asynchronously. With gRPC, the Protobuf rules handle this; with REST you do it yourself (additive changes are safe; renames/removals require a versioned URL or a feature flag).

### C. Message-passing dataflow

Asynchronous via a broker (RabbitMQ, ActiveMQ, NATS, Kafka, AWS SQS, GCP Pub/Sub) or a distributed actor framework (Akka, Erlang).

Decoupling benefits:

- Buffering — broker absorbs producer spikes.
- Recipient may be offline; messages wait.
- Recipient can be replicated for redundancy.
- Producer doesn't know who's listening.

Evolution applies again: the consumer might run an older version than the producer. Same schema-evolution rules as RPC.

Pattern note: in Kafka-style **partitioned logs**, the schema is typically Avro registered in a schema registry; the writer schema travels with the record (or is referenced by id), so consumers resolve against their own reader schema.

---

## 4. Summary

- Encoding is a *contract*. Pick one that lets the contract evolve.
- For internal services with strong cross-team needs: **Protobuf / gRPC**.
- For large-scale event pipelines: **Avro + schema registry**.
- For public APIs: **JSON over HTTP** with a clear versioning policy.
- For storage: any of the above, plus migration discipline (additive changes, never reuse field tags, preserve unknown fields on round-trip).
- Compatibility is two-way: backward (new reads old) and forward (old reads new); both matter.

---

## 5. Practical Cheat Sheet

```
PICKING AN ENCODING
  public API                  → JSON over HTTP; document with OpenAPI
  internal RPC                → Protobuf + gRPC
  event log / Kafka topic     → Avro + Schema Registry
  in-process cache            → language-native (fast, never crosses process)

SAFE SCHEMA CHANGES (Protobuf / Thrift)
  ADD optional field          ✓ safe
  REMOVE optional field       ✓ safe — but never reuse the tag
  RENAME field                ✓ safe (name not on wire)
  CHANGE type                 ✗ unsafe — add new tag instead
  CHANGE required ↔ optional  prefer optional always

SAFE SCHEMA CHANGES (Avro)
  ADD field with default      ✓ safe
  REMOVE field                ✓ safe (reader ignores)
  RENAME via aliases          ✓ safe
  TYPE PROMOTION              ✓ for compatible pairs (int → long, float → double)

DATAFLOW PITFALLS
  Old reader strips unknown fields on round-trip → silent data loss
  Versioned URLs accumulate forever — additive is cheaper
  Treat the wire as code → review schema diffs like API diffs
  Never disable fsync on the WAL to "make migrations faster"
```

---

**← Prev** [Chapter 3](../03-storage-and-retrieval/README.md) | **Next →** [Chapter 5: Replication](../05-replication/README.md)
