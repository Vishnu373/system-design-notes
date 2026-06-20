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
TBD