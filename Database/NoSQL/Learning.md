# NoSQL Database Learning Notes

## Table of Contents

- [What is NoSQL?](#what-is-nosql)
- [NoSQL Data Models](#nosql-data-models)
- [Choosing a Data Model](#choosing-a-data-model)

## What is NoSQL?

NoSQL refers to non-relational database systems that store and access data using models other than the traditional relational table model. They are commonly used when application requirements call for flexible data structures, large-scale distribution, high throughput or particular access patterns.

NoSQL is not one single database design. Different products use different data models and consistency, transaction and query capabilities.

## NoSQL Data Models

### 1. Document databases

- Store records as documents, commonly JSON-like objects.
- Documents can contain nested objects and arrays.
- Each document has an identifier/key.
- Useful when related data is naturally represented as a document and its shape may evolve.
- Examples: MongoDB and CouchDB.

Example document:

```json
{
  "employeeId": 101,
  "firstName": "Rahul",
  "title": "Programmer",
  "address": {
    "city": "Chandigarh",
    "postalCode": "500025"
  }
}
```

### 2. Key-value databases

- Store each item as a key and its associated value.
- Access is primarily based on the key.
- Useful for caching, sessions, lookup data and simple high-speed access patterns.
- Examples: Redis and Amazon DynamoDB (which also supports richer key-based data modelling).

### 3. Graph databases

- Store information as **nodes** and **edges**.
- Nodes represent entities; edges represent relationships between entities.
- Edges can carry properties describing the relationship.
- Useful for highly connected data such as social networks, recommendations and fraud relationships.
- Example: Neo4j.

### 4. Column-oriented databases

- Organize storage by columns or column families rather than storing every row together.
- Can reduce the amount of data read for analytical queries that use a subset of columns.
- Useful for large-scale analytics and workloads that aggregate selected columns.
- Examples include Apache Cassandra (wide-column) and analytical columnar systems such as ClickHouse. These systems have different designs and should not be treated as identical.

## Choosing a Data Model

| Model | Data shape | Typical fit |
|---|---|---|
| Document | JSON-like documents | Flexible records and nested data |
| Key-value | Key mapped to value | Cache, session and fast key lookup |
| Graph | Nodes and relationships | Relationship-heavy queries |
| Column-oriented / wide-column | Column groups or columnar storage | Large-scale analytical or distributed workloads |

Choose based on query patterns, consistency needs, relationships, scale, operational complexity and data ownership—not simply because a database is labelled NoSQL.
