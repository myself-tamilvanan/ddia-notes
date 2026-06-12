# Chapter 2 — Data Models and Query Languages

> The data model you pick shapes not only how you store data but how you *think* about the problem. Pick wrong and you'll spend years working against your own choice.

![Chapter map](images/chapter-map.png)

---

## 1. Layers of Data Modelling

Data is modeled in layers, each hiding the one below:

1. The problem domain (people, orders, tweets).
2. Application object/struct (in code).
3. The storage data model (relational rows, JSON documents, RDF triples).
4. Bytes on disk + network (Ch3 and Ch4 territory).

This chapter is about layer 3 — the choice between **relational**, **document**, and **graph** models — plus the query languages that ride on top.

---

## 2. Relational Model vs Document Model

### The Birth of NoSQL

Relational stayed dominant from the late 1970s through the 2000s. The "NoSQL" movement (the name being more catchy than precise) arose around 2009 driven by:

- Datasets too big or write-rates too high for a single relational box.
- A preference for FOSS over commercial RDBMS licenses.
- Specialized query needs not well-served by SQL (full-text, geo).
- Frustration with rigid relational schemas where the application's natural shape was nested.

NoSQL is not one thing — it's a label covering document stores (MongoDB, CouchDB), wide-column (Cassandra, HBase), key-value (Redis, DynamoDB), and graph databases. Different stores chose to give up different things in exchange for different gains; treat each on its own merits.

### The Object-Relational Mismatch

OO code thinks in nested objects; relational thinks in flat tables joined by foreign keys. ORMs (ActiveRecord, Hibernate, Entity Framework) paper over this but never fully — there is always an impedance.

A user profile is the prime example. The user has *one* name, *several* phone numbers, *several* education entries, and *several* jobs.

In relational, that's a `users` row plus `phones`, `education`, `positions` child tables joined on `user_id`. To fetch one profile you do 4 queries (or 1 query with 3 JOINs).

![Figure 2-1 — A LinkedIn-style profile expressed in tables](images/figure-2-1.png)

In a document store, you store the whole profile as one JSON document:

```json
{
  "user_id": 251,
  "name": "Alice",
  "headline": "Engineer",
  "positions": [
    { "title": "SWE", "org": "Acme", "since": 2018 },
    { "title": "TL",  "org": "Acme", "since": 2022 }
  ],
  "education": [{ "school": "MIT", "year": 2014 }],
  "contact": { "phones": ["+1-555-…"] }
}
```

One read returns the whole tree. This is the **locality** argument for documents.

### Many-to-One and Many-to-Many

The document model is great when the data is genuinely tree-shaped. It breaks down once relationships go many-to-one or many-to-many.

Consider the `org` field on a position. Today "Acme Corp." Tomorrow Acme is acquired and renamed "Acme Holdings". With the document model you've copied the string into every position document across every user — now you have to rewrite all of them.

In relational, `org` is `org_id` referencing an `organizations` table; rename = one row update. The relational model **normalizes**: every fact lives in exactly one place.

![Figure 2-2 — Many-to-one relationship requiring an ID + lookup](images/figure-2-2.png)

Joins are what make this work. Document databases are historically *weak at joins* — the application has to do an extra round trip and merge in code.

For many-to-many (a user can recommend many other users; each user can be recommended by many), the relational model handles it with a junction table. Document stores require either denormalization or application-level joins.

![Figure 2-3 — Many-to-many in a relational schema via a join table](images/figure-2-3.png)

### Are Document Databases Repeating History?

The book makes a clever historical point: 1970s **hierarchical** databases (IBM IMS) were tree-shaped just like JSON documents and had exactly these limitations. Two solutions emerged in the 1970s — the **network model** (graph-like, by Codasyl) and the **relational model** (Codd). Relational won because of declarative queries and a clean abstraction.

Document stores reintroduced the tree model, with the same downsides. Their value is real but is application-specific.

### Relational vs Document Today

There is no single winner; pick the one matching your access patterns:

| Use document model when… | Use relational model when… |
|--------------------------|----------------------------|
| Data is naturally a tree/document. | Data has many cross-references. |
| You load the whole thing at once. | You query parts of it from many angles. |
| Schema flexibility matters (early-stage). | Strong consistency, foreign keys, transactions matter. |
| Joins are rare or done client-side. | Joins are everywhere. |

**Schema-on-read vs schema-on-write.** Document stores don't enforce a schema at write time — every document is free to differ. The schema *is* implicit, lived in the code that reads. This is great when the data is heterogeneous (e.g., events from many event types) or evolving fast; risky when many teams share the same store.

**Convergence.** Modern relational stores (PostgreSQL, MySQL) support JSON columns with indexing. Modern document stores (MongoDB) gained joins, transactions, and richer queries. The lines blur. You can usually get a hybrid by picking PostgreSQL and using `jsonb` for the embedded-tree parts.

> **Cheat sheet — relational vs document**
> - Many many-to-many? → relational.
> - One-shot read of a deep tree? → document.
> - Schema rapidly changing? → schema-on-read (document).
> - Strong consistency / FKs / multi-row TX? → relational.
> - Need both? PostgreSQL + `jsonb`.

---

## 3. Query Languages for Data

### Declarative vs Imperative

SQL is **declarative** — you say *what* you want; the database figures *how*. Behind the scenes the query optimizer picks the join algorithm, the index, the access path. The same SQL keeps working when the table doubles, the indexes change, or the engine adds a new join algorithm.

Imperative (MapReduce code, hand-written loops) ties the application to a specific execution plan. The optimizer can't help you.

### Declarative on the Web

The same idea applies in browsers. CSS is declarative ("apply red text to `.alert`"); a manual DOM walk in JavaScript is imperative. Declarative styles are robust to layout changes — the imperative walker breaks the moment a new element shows up.

### MapReduce Querying

MapReduce is a middle ground: the user supplies two pure JS functions (`map` and `reduce`) and the database executes them in parallel.

```js
// MongoDB-style: count observations per month
db.observations.mapReduce(
  function map() { emit(this.date.getMonth(), this.count); },
  function reduce(month, counts) { return counts.reduce((a,b)=>a+b, 0); },
  { out: "by_month" }
);
```

You still need to think about how data flows through the pipeline. The same intent in SQL is one line:

```sql
SELECT EXTRACT(MONTH FROM observed_at) AS m, SUM(count)
FROM observations GROUP BY m;
```

MongoDB later added an aggregation pipeline, which is essentially a declarative SQL-ish dialect with JSON syntax. So the industry has been re-learning that declarative wins.

---

## 4. Graph-Like Data Models

When *many-to-many* dominates the data — social networks, road maps, the web of pages, drug interactions, code dependency graphs — the relational model starts to creak. Each relationship is yet another join, and writing a "find all friends-of-friends-of-friends up to depth 5" SQL query is painful. Graph databases make the relationship a first-class citizen.

Two main flavors:

- **Property graphs** (Neo4j, JanusGraph, Memgraph).
- **Triple-stores** (RDF / SPARQL — academic and semantic-web roots).

### Property Graphs

Each **vertex** has an id, labels, and arbitrary properties. Each **edge** has an id, a label (e.g., `FOLLOWS`, `LIVES_IN`), a head, a tail, and arbitrary properties.

```
(alice)-[:FOLLOWS]->(bob)
(alice)-[:LIVES_IN]->(london)
(london)-[:WITHIN]->(uk)
```

This is a flexible model — you can add edge types without altering a schema.

![Figure 2-5 — Example property graph](images/figure-2-5.png)

### Cypher

Neo4j's pattern-matching language. Reads like an ASCII drawing:

```cypher
// People living in any city in the UK
MATCH (p:Person)-[:LIVES_IN]->(:City)-[:WITHIN*0..]->(:Country {name: 'UK'})
RETURN p.name
```

The `*0..` is variable-length path traversal — the killer feature graph DBs make easy.

### Graph Queries in SQL

You *can* do graph traversal in SQL using **recursive common table expressions** (`WITH RECURSIVE`). It works but is much more verbose, harder to read, and historically slower than a purpose-built engine:

```sql
WITH RECURSIVE within_uk AS (
  SELECT id FROM places WHERE name = 'UK'
  UNION
  SELECT p.id FROM places p JOIN within_uk u ON p.parent = u.id
)
SELECT person.name FROM person
JOIN within_uk ON person.lives_in = within_uk.id;
```

### Triple-Stores and SPARQL

Everything is a `(subject, predicate, object)` triple:

```
:alice :livesIn :london .
:london :within :uk .
```

SPARQL queries against the triple set:

```sparql
SELECT ?name WHERE {
  ?p :name ?name .
  ?p :livesIn ?city .
  ?city :within* :uk .
}
```

Semantically equivalent to the Cypher above; syntactically far more uniform. Triples shine when you want to merge heterogeneous datasets — they all reduce to triples.

### Datalog (the foundation)

Datalog is the deeper relative — pure declarative logic over rules. It's the conceptual base for many query languages including Cypher and SPARQL. Datalog rules let you derive new facts:

```prolog
within_uk(X) :- place(X, "UK").
within_uk(X) :- place(X, Y), within_uk(Y).
```

Recursive rules compose naturally; the engine handles fixed-point computation.

![Figure 2-6 — A graph fragment representable as triples](images/figure-2-6.png)

---

## 5. Choosing a Model

```
ask: "what is the shape of my data and my queries?"
    ↓
  tree, loaded whole               → document
  tabular, many cross-refs         → relational
  heavy many-to-many traversal     → graph (property or triple)
  semi-structured + occasional join → relational with jsonb
```

The model isn't forever. Many systems use multiple models — relational primary + graph for one feature + document for another. Don't pretend one model fits everything.

---

## 6. Summary

- The data model decides what's easy and what's painful for years.
- Relational, document, and graph each have a sweet spot; pick by access pattern, not fashion.
- Schema-on-write gives safety; schema-on-read gives flexibility — you pick the trade.
- Declarative queries (SQL, Cypher, SPARQL, Datalog) outlive specific execution strategies and let optimizers help you. Imperative pipelines lock you in.
- Graph languages exist for a reason — recursive traversal is genuinely awkward in SQL.

---

## 7. Practical Cheat Sheet

```
DATA MODEL
  document model     locality good, joins bad, schema flexible
  relational model   joins easy, normalization, strong constraints
  graph model        heavy many-to-many, traversal-first
  hybrid             PostgreSQL + jsonb for an 80% solution

SCHEMA POLICY
  schema-on-write    enforced at write time (RDBMS DDL)
  schema-on-read     enforced by code that reads (docs, events)
  pick based on heterogeneity + change rate, not religion

QUERY STYLE
  prefer declarative (SQL/Cypher/SPARQL) for evolvability
  reach for imperative only when expressing logic the engine cannot

WHEN TO PICK GRAPH
  recursive / variable-depth traversals
  edges as first-class data with their own properties
  diverse heterogeneous schemas merged (triple-stores)
```

---

**← Prev** [Chapter 1](../01-reliable-scalable-maintainable/README.md) | **Next →** [Chapter 3: Storage and Retrieval](../03-storage-and-retrieval/README.md)
