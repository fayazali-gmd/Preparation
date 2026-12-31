# NoSQL Database Revision

## NoSQL

Non-relational database systems that use data models other than traditional relational tables. Different NoSQL products have different query, consistency and transaction capabilities.

## NoSQL Data Models

| Model | Structure | Typical use | Example |
|---|---|---|---|
| Document | JSON-like documents with nested data | Flexible application records | MongoDB, CouchDB |
| Key-value | Key mapped to a value | Cache, session, direct lookup | Redis |
| Graph | Nodes and edges/relationships | Social, recommendation and relationship queries | Neo4j |
| Column-oriented / wide-column | Columnar or column-family storage | Analytics or distributed high-volume workloads | ClickHouse / Cassandra (different designs) |

## Quick Checks

- **Document DB:** stores records as documents; fields and nested structures can vary.
- **Key-value DB:** retrieves a value using its key.
- **Graph DB:** nodes are entities; edges represent relationships and may have properties.
- **Column-oriented storage:** can read only the needed columns for analytical queries.
- **NoSQL does not mean no schema:** validation and data modelling still matter.
- **Choose by access pattern:** evaluate consistency, query shape, scale, relationships and operational needs.
