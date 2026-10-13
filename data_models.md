# Data Models

## Relational Model

Data is organized into relations (tables); each row is a record. A strict schema is enforced.

Examples: PostgreSQL, MySQL

Same user data split across tables:

`users` table:
| id | name  | email             |
|----|-------|-------------------|
| 1  | Alice | alice@example.com |

`addresses` table:
| id | user_id | type | city     |
|----|---------|------|----------|
| 1  | 1       | home | New York |
| 2  | 1       | work | Boston   |

`orders` table:
| id | user_id | item   | price |
|----|---------|--------|-------|
| 1  | 1       | Laptop | 1200  |
| 2  | 1       | Mouse  | 25    |

To get all data for Alice, join all three tables on `user_id`.

---

### Normalization

Store data once, reference it everywhere by ID.

Benefits: no duplication, no update anomalies, easy to change.

When to give something an ID:
- The value repeats across multiple rows
- The value can change over time
- It's one of a fixed set of options (e.g. countries, categories)

When you don't need an ID:
- The value is unique to that row and will never be reused

---

### Relationship Types

- One-to-One -> one user has one profile (e.g. LinkedIn profile linked to an account)
- One-to-Many -> one user has worked at many companies
- Many-to-Many -> A user can wear multiple hats (roles) in a startup, a startup can many different employees.

Many-to-Many requires a junction table (also called a join or bridge table) — splits the relationship into two one-to-many relationships.

---

## Document Model

Everything related is stored together in one document (usually JSON). No joins needed.

Same user data as one document:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "addresses": [
    { "type": "home", "city": "New York" },
    { "type": "work", "city": "Boston" }
  ],
  "orders": [
    { "item": "Laptop", "price": 1200 },
    { "item": "Mouse", "price": 25 }
  ]
}
```

Examples: MongoDB, CouchDB

---

## Relational vs Document — Decision Framework

Choose Document DB when:
- Data is nested and self-contained — all relevant info lives in one place
- Schema varies per record (e.g. a book has ISBN, a shirt has size/color)
- Reads are document-centric — fetch everything in one go, no joins needed

Choose Relational DB when:
- Data is shared across entities — reference by ID, not by copying
- Updates must happen in one place
- You need to query across entities or filter on specific fields

Rule: embed when data is owned together -> document. Reference when data is shared -> relational.

## Graph-like data models

Use when data has many complex many-to-many relationships (it starts to look like a graph).

- A graph has two kinds of objects:
  - Vertex (node) -> a thing (person, page, city)
  - Edge (relationship) -> a connection between two vertices
- Simple graphs can be stored in a relational DB.

### Property graph
Main type, used by Neo4j, Amazon Neptune etc.

- Vertex has:
  - unique id
  - set of outgoing edges (A->B, A->C)
  - set of incoming edges (F->A, G->A)
  - properties (key-value pairs; actual value)

- Edge has:
  - unique id
  - tail vertex -> where the edge starts
  - head vertex -> where the edge ends
  - label -> kind of relationship (e.g. FRIEND_OF, LIVES_IN)
  - properties (key-value pairs; actual value)

Examples:
- Facebook -> mutual friends
- LinkedIn -> 1st/2nd/3rd degree connections

Alice lives in New York, Bob lives in Boston, and Alice and Bob are friends.

```json
{
  "vertices": [
    { "id": 1, "label": "Person", "properties": { "name": "Alice" } },
    { "id": 2, "label": "Person", "properties": { "name": "Bob" } },
    { "id": 3, "label": "City", "properties": { "name": "New York" } },
    { "id": 4, "label": "City", "properties": { "name": "Boston" } }
  ],
  "edges": [
    { "id": 10, "tail": 1, "head": 2, "label": "FRIEND_OF", "properties": { "since": 2020 } },
    { "id": 11, "tail": 1, "head": 3, "label": "LIVES_IN", "properties": {} },
    { "id": 12, "tail": 2, "head": 4, "label": "LIVES_IN", "properties": {} }
  ]
}
```

- Any vertex can connect to any other, with no fixed schema for what links to what
- Easy to follow edges both ways (who are Alice's friends? who lists Alice as a friend?)

---

## Graph vs Relational vs Document — Decision Framework

Choose Graph DB when:
- Relationships are the main point of the data (friends, follows, routes, dependencies)
- You query by traversal -> "friends of friends", "shortest path", "who is within 3 hops"
- Number of hops is not known in advance
- New kinds of relationships get added often

Choose Relational or Document DB when:
- Data is mostly independent records, with few relationships between them
- Queries are lookups or filters on fields, not traversals
- Relationships are simple and fixed (one join is enough)

Rule: if you keep writing joins of joins to follow connections -> graph.
