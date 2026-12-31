# PostgreSQL Learning Notes

## Table of Contents
- [1. PostgreSQL and Data Types](#1-postgresql-and-data-types)
- [2. Tables, Constraints and ALTER TABLE](#2-tables-constraints-and-alter-table)
- [3. CRUD, Filtering and Pagination](#3-crud-filtering-and-pagination)
- [4. Functions and Expressions](#4-functions-and-expressions)
- [5. Joins, Aggregation and Subqueries](#5-joins-aggregation-and-subqueries)
- [6. Window Functions](#6-window-functions)
- [7. Indexes and Query Plans](#7-indexes-and-query-plans)
- [8. Transactions, ACID and Locking](#8-transactions-acid-and-locking)
- [9. Procedures, Functions and Triggers](#9-procedures-functions-and-triggers)
- [10. CTEs and Views](#10-ctes-and-views)
- [11. JSONB, Arrays and UUIDs](#11-jsonb-arrays-and-uuids)
- [12. Security and Roles](#12-security-and-roles)
- [13. Sequences, DELETE and TRUNCATE](#13-sequences-delete-and-truncate)
- [14. Deadlocks, Replication and Performance](#14-deadlocks-replication-and-performance)
- [15. Data Integrity Patterns](#15-data-integrity-patterns)

## 1. PostgreSQL and Data Types
PostgreSQL is an open-source object-relational database. It supports transactions, MVCC, advanced indexing, JSONB, arrays, full-text search and extensible data types.

| Type | Use |
|---|---|
| SMALLINT / INTEGER / BIGINT | Whole numbers |
| NUMERIC(p,s) / DECIMAL | Exact values such as currency |
| REAL / DOUBLE PRECISION | Approximate floating-point values |
| BOOLEAN | TRUE / FALSE / NULL |
| CHAR(n), VARCHAR(n), TEXT | Text; TEXT is not limited to 64 KB |
| DATE, TIME, TIMESTAMP | Date and time without time zone |
| TIMESTAMPTZ | Timestamp stored normalized to UTC and displayed in session time zone |
| UUID | Globally unique identifiers |
| JSON / JSONB | JSON documents; JSONB supports indexing |
| BYTEA | Binary data |
| SERIAL / BIGSERIAL | Legacy shorthand for integer plus sequence; identity columns are preferred |

Use NUMERIC for money, not floating-point types. PostgreSQL has no MySQL TINYINT or UNSIGNED integer types. Use CHECK constraints when a value range is required.

## 2. Tables, Constraints and ALTER TABLE
```sql
CREATE TABLE customers (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  age INTEGER CHECK (age >= 0),
  status TEXT NOT NULL DEFAULT 'active',
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE orders (
  id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES customers(id)
    ON DELETE CASCADE,
  amount NUMERIC(12,2) NOT NULL CHECK (amount >= 0)
);

ALTER TABLE customers ADD COLUMN phone VARCHAR(30);
ALTER TABLE customers RENAME COLUMN phone TO mobile;
ALTER TABLE customers ALTER COLUMN status SET DEFAULT 'pending';
ALTER TABLE customers DROP COLUMN mobile;
```
Constraints: PRIMARY KEY uniquely identifies rows; FOREIGN KEY enforces relationships; UNIQUE prevents duplicate values; NOT NULL requires a value; CHECK validates a Boolean condition; DEFAULT supplies an omitted value. PostgreSQL supports ON DELETE CASCADE, SET NULL, SET DEFAULT, RESTRICT and NO ACTION. Add indexes to foreign-key columns when query patterns or parent updates/deletes need them; PostgreSQL does not automatically index the referencing side.

## 3. CRUD, Filtering and Pagination
```sql
INSERT INTO customers(email, age) VALUES ('a@example.com', 30);
INSERT INTO customers(email, age)
VALUES ('b@example.com', 25), ('c@example.com', 27);

UPDATE customers SET status = 'inactive' WHERE id = 10;
DELETE FROM customers WHERE status = 'inactive';

SELECT id, email FROM customers
WHERE age BETWEEN 18 AND 60
  AND email ILIKE '%@example.com'
ORDER BY id
LIMIT 20 OFFSET 40;
```
Use IS NULL / IS NOT NULL for null checks, IN for a set, DISTINCT for unique rows, and CASE for conditional output. LIKE is case-sensitive; ILIKE is PostgreSQL's case-insensitive pattern match. A leading wildcard such as '%term' generally cannot use a normal B-tree index.

Offset pagination becomes slower at deep offsets. Keyset pagination uses a stable ordered key:
```sql
SELECT id, email FROM customers
WHERE id > $1
ORDER BY id
LIMIT 20;
```
Use a unique tie-breaker when sorting by a non-unique column. Always use ORDER BY for deterministic pagination.

## 4. Functions and Expressions
Useful string functions: CONCAT, CONCAT_WS, LENGTH, CHAR_LENGTH, LOWER, UPPER, TRIM, SUBSTRING, REPLACE, LEFT, RIGHT, POSITION and LPAD. Date/time functions include now(), CURRENT_DATE, date_trunc(), age(), extract() and interval arithmetic. Numeric functions include round(), ceil(), floor() and abs(). NULL helpers: COALESCE returns the first non-null value; NULLIF returns NULL when two expressions are equal. PostgreSQL uses COALESCE rather than MySQL IFNULL.
```sql
SELECT concat_ws(' ', first_name, last_name) AS full_name,
       date_trunc('month', created_at) AS month,
       COALESCE(phone, 'N/A') AS contact
FROM customers;
```
For date ranges, prefer half-open intervals:
```sql
WHERE created_at >= TIMESTAMPTZ '2026-01-01 00:00:00+00'
  AND created_at <  TIMESTAMPTZ '2027-01-01 00:00:00+00';
```

## 5. Joins, Aggregation and Subqueries
- INNER JOIN: matching rows only.
- LEFT JOIN: all left rows and matching right rows.
- RIGHT JOIN: all right rows and matching left rows.
- FULL OUTER JOIN: unmatched rows from both sides.
- CROSS JOIN: Cartesian product.
- SELF JOIN: join a table to itself.
- LATERAL: lets a FROM subquery refer to preceding FROM items; similar in purpose to APPLY in SQL Server.

```sql
SELECT c.id, c.email, count(o.id) AS order_count,
       COALESCE(sum(o.amount), 0) AS total_spend
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.email
HAVING count(o.id) >= 2;
```
WHERE filters rows before grouping; HAVING filters groups after aggregation. Common aggregates: count, sum, avg, min, max, string_agg, array_agg and jsonb_agg. PostgreSQL supports GROUPING SETS, ROLLUP and CUBE for multiple aggregation levels.
```sql
SELECT region, product, sum(amount)
FROM sales
GROUP BY ROLLUP (region, product);
```
EXISTS checks whether a matching row exists and can stop after finding one. NOT EXISTS is usually safer than NOT IN when nullable values are possible. Correlated subqueries are not automatically bad; compare plans and performance rather than assuming every JOIN is faster.

## 6. Window Functions
Window functions calculate across related rows without collapsing them into one group. Use OVER with PARTITION BY and ORDER BY.
```sql
SELECT employee_id, department_id, salary,
       row_number() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn,
       rank() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk,
       lag(salary) OVER (PARTITION BY department_id ORDER BY salary) AS previous_salary,
       sum(salary) OVER (PARTITION BY department_id ORDER BY employee_id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM employees;
```
Common functions: row_number, rank, dense_rank, ntile, lag, lead, first_value, last_value, percent_rank and cume_dist. Aggregate functions such as SUM and AVG can also be window functions. Specify a frame explicitly when a running or moving calculation needs precise row boundaries.

## 7. Indexes and Query Plans
PostgreSQL index types:
- B-tree: default; equality, range and ordered lookup.
- Hash: equality comparisons.
- GIN: composite values such as JSONB, arrays and full-text search.
- GiST: geometric, range and other extensible search.
- SP-GiST: partitioned search structures.
- BRIN: very large tables where values correlate with physical row order.

```sql
CREATE INDEX idx_orders_customer_created
ON orders(customer_id, created_at DESC);

CREATE INDEX idx_customers_email_lower
ON customers (lower(email));

CREATE INDEX idx_orders_payload_gin
ON orders USING GIN (payload jsonb_path_ops);

CREATE INDEX idx_orders_open
ON orders(created_at) WHERE status = 'open';
```
A multicolumn B-tree is most effective when predicates use its leading columns. Partial indexes cover only rows matching their WHERE condition. Expression indexes support queries using the indexed expression. Avoid excessive indexes because they consume storage and slow writes.

Use EXPLAIN to inspect estimated plans and EXPLAIN (ANALYZE, BUFFERS) to execute the query and show actual timing, row counts and buffer activity. ANALYZE executes the statement; use caution with writes (wrap tests in a transaction and ROLLBACK if appropriate). Look for sequential scans on large tables, row-estimate errors, expensive sorts, nested-loop behavior and buffer reads. A sequential scan is not inherently bad for small tables or queries returning many rows.

## 8. Transactions, ACID and Locking
ACID: Atomicity (all or nothing), Consistency (constraints remain valid), Isolation (concurrent transactions behave according to isolation rules), Durability (committed data survives failures).
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- Use ROLLBACK instead of COMMIT to undo.
```
PostgreSQL isolation levels: READ COMMITTED (default), REPEATABLE READ, SERIALIZABLE. PostgreSQL maps READ UNCOMMITTED to READ COMMITTED. MVCC lets readers and writers generally avoid blocking each other. Row locks include FOR UPDATE, FOR NO KEY UPDATE, FOR SHARE and FOR KEY SHARE. SKIP LOCKED is useful for competing job workers; NOWAIT fails immediately if a lock cannot be acquired.

## 9. Procedures, Functions and Triggers
Functions return a value or set and can be used in queries. Procedures are invoked with CALL and can support transaction control in permitted contexts.
```sql
CREATE OR REPLACE FUNCTION add_tax(amount NUMERIC)
RETURNS NUMERIC
LANGUAGE sql IMMUTABLE
AS $$ SELECT amount * 1.18 $$;

SELECT add_tax(100);
```
A trigger executes a trigger function before/after/ instead of INSERT, UPDATE or DELETE. Trigger functions return trigger.
```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END;
$$;

CREATE TRIGGER trg_customers_updated
BEFORE UPDATE ON customers
FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```
Avoid putting complex business workflows in triggers without documenting them; hidden side effects complicate debugging.

## 10. CTEs and Views
A CTE (WITH clause) names a query for readability and reuse within one statement. Recursive CTEs traverse hierarchies.
```sql
WITH RECURSIVE org AS (
  SELECT id, manager_id, name, 0 AS depth
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.manager_id, e.name, o.depth + 1
  FROM employees e JOIN org o ON e.manager_id = o.id
)
SELECT * FROM org;
```
A normal view stores a query definition, not its result. A materialized view stores query results and must be refreshed:
```sql
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT date_trunc('month', created_at) AS month, sum(amount) AS total
FROM orders GROUP BY 1;

REFRESH MATERIALIZED VIEW monthly_sales;
```
A unique index is required for REFRESH MATERIALIZED VIEW CONCURRENTLY.

## 11. JSONB, Arrays and UUIDs
JSON stores the original JSON text representation; JSONB stores a decomposed binary representation, supports indexing and is generally preferred for querying. JSONB does not preserve object key order or duplicate keys.
```sql
SELECT payload->>'name' AS name,
       payload #>> '{address,city}' AS city
FROM events
WHERE payload @> '{"type":"login"}'::jsonb;

CREATE INDEX idx_events_payload ON events USING GIN(payload);
```
Operators: -> returns JSON, ->> returns text, @> containment, ? key/element existence, #>> path as text. Arrays support ANY, unnest, array_agg and containment operators.
```sql
SELECT * FROM products WHERE 'blue' = ANY(tags);
SELECT unnest(ARRAY['a','b','c']);
```
UUID values can be generated with gen_random_uuid() on supported PostgreSQL versions/extensions. UUIDs avoid centralized ID allocation but are larger than integer keys and random UUIDs can reduce index locality.

## 12. Security and Roles
Use roles to group permissions. Create LOGIN roles for application users and grant only required access.
```sql
CREATE ROLE app_reader LOGIN PASSWORD 'replace-with-secret';
GRANT CONNECT ON DATABASE appdb TO app_reader;
GRANT USAGE ON SCHEMA public TO app_reader;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_reader;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO app_reader;
```
Use least privilege, secure password handling, TLS, network restrictions and row-level security where appropriate. Default privileges apply to objects created by the role that runs ALTER DEFAULT PRIVILEGES.

## 13. Sequences, DELETE and TRUNCATE
Identity columns are backed by sequences. Use INSERT ... RETURNING to retrieve generated values:
```sql
INSERT INTO customers(email) VALUES ('new@example.com')
RETURNING id;
```
Sequence functions include nextval, currval and setval. Sequence increments are not rolled back, so gaps are normal.
DELETE removes selected rows and supports RETURNING. TRUNCATE removes all rows quickly, takes a strong lock, can reset identity with RESTART IDENTITY, and supports CASCADE. Unlike DELETE, TRUNCATE does not fire row-level DELETE triggers.
```sql
DELETE FROM sessions WHERE expires_at < now() RETURNING id;
TRUNCATE TABLE sessions RESTART IDENTITY;
```

## 14. Deadlocks, Replication and Performance
A deadlock occurs when transactions wait on each other's locks. PostgreSQL detects the cycle and aborts one transaction. Prevent deadlocks by acquiring locks in a consistent order, keeping transactions short, indexing update predicates and retrying the entire failed transaction when the application receives SQLSTATE 40P01. Serialization failures (40001) also require retry logic.

PostgreSQL replication commonly uses:
- Physical streaming replication: ships WAL records to a standby; supports hot standby/read-only queries.
- Logical replication: publishes table changes and subscribes on another database; useful for selective replication and migrations.
- WAL archiving and point-in-time recovery: retain WAL plus a base backup to recover to a target time.

Performance workflow: identify slow statements (for example with pg_stat_statements), capture EXPLAIN (ANALYZE, BUFFERS), check statistics and row estimates, review indexes and query shape, then measure again. Keep statistics current with ANALYZE and manage dead tuples with autovacuum/VACUUM. Do not add indexes blindly.

## 15. Data Integrity Patterns
- UPSERT: INSERT ... ON CONFLICT (...) DO UPDATE / DO NOTHING.
- Soft delete: add deleted_at or is_deleted; consistently filter deleted rows and consider a partial unique index for active records.
- Job queue: claim rows in a short transaction using FOR UPDATE SKIP LOCKED; update status/lease and commit quickly.
- Idempotency: store a unique request key and enforce it with a UNIQUE constraint.
- Keyset pagination: use the last seen sort key and a deterministic order.
```sql
INSERT INTO customers(email, status)
VALUES ('a@example.com', 'active')
ON CONFLICT (email) DO UPDATE
SET status = EXCLUDED.status
RETURNING id;

-- Worker claims one pending job
BEGIN;
WITH next_job AS (
  SELECT id FROM jobs
  WHERE status = 'pending'
  ORDER BY id
  FOR UPDATE SKIP LOCKED
  LIMIT 1
)
UPDATE jobs j SET status = 'processing'
FROM next_job n WHERE j.id = n.id
RETURNING j.*;
COMMIT;
```
## 16. PostgreSQL vs MySQL: Interview Syntax Corrections

The supplied interview sheet is titled PostgreSQL, but its examples use MySQL syntax. Do not copy these MySQL commands into PostgreSQL interviews or projects.

| MySQL in the source sheet | PostgreSQL equivalent |
|---|---|
| `AUTO_INCREMENT` | `GENERATED ... AS IDENTITY` (or legacy SERIAL) |
| `TINYINT(1)` for Boolean | `BOOLEAN` |
| `UNSIGNED` integer | Use an appropriate integer type and CHECK constraint if needed |
| `ON DUPLICATE KEY UPDATE` | `ON CONFLICT (...) DO UPDATE` |
| `LAST_INSERT_ID()` | `INSERT ... RETURNING id` |
| `GROUP_CONCAT(...)` | `string_agg(..., delimiter ORDER BY ...)` |
| `IFNULL(a,b)` | `COALESCE(a,b)` |
| `DATE_ADD(date, INTERVAL ...)` | Date/time plus an INTERVAL, e.g. `date + INTERVAL '7 days'` |
| `DATE_FORMAT` | `to_char(timestamp, format)` |
| `MATCH ... AGAINST` | `tsvector @@ tsquery` |
| `SHOW ENGINE INNODB STATUS` | PostgreSQL system views, logs and `pg_locks` for lock diagnosis |
| `EXPLAIN ANALYZE query` | `EXPLAIN (ANALYZE, BUFFERS) query` |
| `DELIMITER $$` | Not used; PostgreSQL function bodies use dollar quoting such as `AS $$ ... $$` |

PostgreSQL does not have MySQL's InnoDB/MyISAM storage-engine choice. PostgreSQL transactions and MVCC are built into the database engine. MySQL-specific replication commands such as SHOW REPLICA STATUS are not PostgreSQL commands; PostgreSQL uses WAL-based physical replication and publication/subscription-based logical replication.

## 17. Replication and Recovery

PostgreSQL writes changes to the Write-Ahead Log (WAL). WAL supports crash recovery, physical replication and point-in-time recovery (PITR).

- **Physical replication:** streams WAL records to a standby that maintains a physical copy of the cluster.
- **Streaming replication:** continuously sends WAL from primary to standby.
- **Logical replication:** publishes table changes and applies them through subscriptions; useful for selective replication and migrations.
- **WAL archiving + base backup:** can support recovery to a chosen point in time when correctly configured.
- **Replication lag:** standby data may be behind the primary; account for this when routing reads.

Useful monitoring views include `pg_stat_replication` on the primary and `pg_stat_wal_receiver` on a standby. Replication setup, slots and failover need operational planning; do not assume a replica automatically provides a complete high-availability solution.

## 18. Partitioning

Declarative partitioning divides a large logical table into smaller physical partitions.

- **RANGE:** date or numeric ranges, commonly monthly/annual partitions.
- **LIST:** discrete values such as region or tenant group.
- **HASH:** distributes rows using a hash of the partition key.

```sql
CREATE TABLE app.audit_log (
    event_id bigint GENERATED ALWAYS AS IDENTITY,
    created_at timestamptz NOT NULL,
    payload jsonb
) PARTITION BY RANGE (created_at);

CREATE TABLE app.audit_log_2026_12
PARTITION OF app.audit_log
FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

Partition pruning can skip irrelevant partitions when the query filters on the partition key. Choose partition keys based on access and retention patterns. Partitioning is not a substitute for indexes and does not automatically make every query faster.
