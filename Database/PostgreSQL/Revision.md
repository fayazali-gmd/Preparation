# PostgreSQL Revision Notes

## Core
- PostgreSQL is an object-relational database with MVCC, ACID transactions, extensible types and advanced indexes.
- Exact numeric: NUMERIC/DECIMAL. Approximate: REAL/DOUBLE PRECISION.
- Text: TEXT/VARCHAR. Boolean: BOOLEAN. Time-zone-aware timestamp: TIMESTAMPTZ.
- PostgreSQL has no MySQL TINYINT or UNSIGNED integer types.
- Prefer identity columns over legacy SERIAL for new schemas.

## DDL and Constraints
- PRIMARY KEY = unique + not null; FOREIGN KEY = referential integrity.
- UNIQUE, NOT NULL, CHECK, DEFAULT are column/table constraints.
- ALTER TABLE ADD/DROP COLUMN, ALTER COLUMN TYPE/SET DEFAULT, RENAME COLUMN.
- FK delete actions: CASCADE, SET NULL, SET DEFAULT, RESTRICT, NO ACTION.

## CRUD and Querying
- INSERT, UPDATE, DELETE; use RETURNING to get affected/generated values.
- ILIKE = case-insensitive LIKE in PostgreSQL.
- WHERE filters rows; HAVING filters aggregate groups.
- LIMIT/OFFSET pagination can slow at deep offsets; keyset pagination uses last-seen key.
- Use ORDER BY for deterministic result ordering.
- UPSERT: INSERT ... ON CONFLICT (...) DO UPDATE.
- DELETE supports RETURNING; TRUNCATE supports RESTART IDENTITY and CASCADE.

## Joins and Aggregates
- INNER, LEFT, RIGHT, FULL OUTER, CROSS and SELF JOIN.
- LATERAL allows a FROM subquery to reference preceding FROM items.
- EXISTS/NOT EXISTS test row existence; NOT EXISTS avoids NOT IN null pitfalls.
- Aggregates: COUNT, SUM, AVG, MIN, MAX, STRING_AGG, ARRAY_AGG, JSONB_AGG.
- GROUPING SETS, ROLLUP and CUBE create multiple aggregation levels.

## Window Functions
- ROW_NUMBER assigns unique sequence; RANK leaves gaps; DENSE_RANK does not.
- LAG/LEAD access previous/next rows.
- NTILE divides rows into buckets; PERCENT_RANK/CUME_DIST return relative rank.
- SUM/AVG OVER can calculate running or moving aggregates.
- PARTITION BY resets calculation per group; ORDER BY defines sequence.

## Indexes and Tuning
- B-tree: equality/range/order; GIN: JSONB/arrays/full text; GiST: spatial/range; BRIN: physically correlated large tables; Hash: equality; SP-GiST: specialized partitioned search.
- Composite B-tree: leading columns matter. Partial index: WHERE predicate. Expression index: indexed expression.
- EXPLAIN = estimated plan. EXPLAIN (ANALYZE, BUFFERS) = executes and reports actual metrics.
- Sequential scan is not always bad. Compare estimates, actual rows, buffers, sorts and loops.
- Keep planner stats current with ANALYZE; VACUUM/autovacuum reclaims dead-tuple space for reuse.
- Avoid unnecessary indexes; they cost storage and write performance.

## Transactions and Concurrency
- ACID = Atomicity, Consistency, Isolation, Durability.
- Default isolation: READ COMMITTED. Other common levels: REPEATABLE READ, SERIALIZABLE.
- PostgreSQL uses MVCC; row locks include FOR UPDATE and FOR SHARE.
- SKIP LOCKED is useful for work queues; NOWAIT fails rather than waiting.
- Deadlock SQLSTATE: 40P01. Serialization failure: 40001. Retry the full transaction.

## Programmability and Objects
- Function returns a value/set; procedure invoked with CALL.
- Trigger runs trigger function before/after/instead of DML.
- CTE uses WITH; recursive CTE uses WITH RECURSIVE.
- View stores query definition; materialized view stores results and needs REFRESH.
- REFRESH MATERIALIZED VIEW CONCURRENTLY requires a qualifying unique index.

## PostgreSQL Features
- JSONB is binary/decomposed and indexable; JSON preserves text representation.
- -> returns JSON; ->> returns text; @> containment; ? key existence.
- Arrays: ANY, unnest, array_agg.
- UUID: globally unique ID; gen_random_uuid() on supported versions.
- TIMESTAMPTZ normalizes storage to UTC and displays using session timezone.
- Sequences can have gaps because nextval is not rolled back.

## Security, Replication and Patterns
- Roles + GRANT/REVOKE; follow least privilege.
- Physical replication streams WAL; logical replication publishes/subscribes changes.
- WAL archiving + base backup enables point-in-time recovery.
- Soft delete uses deleted_at/is_deleted; partial unique indexes can enforce uniqueness among active rows.
- Job queues can claim work with FOR UPDATE SKIP LOCKED.
- Idempotency keys should be protected by UNIQUE constraints.
## Extra Interview Reminders

- PostgreSQL uses WAL; physical replication streams WAL, while logical replication uses publications and subscriptions.
- Monitor replication with `pg_stat_replication` (primary) and `pg_stat_wal_receiver` (standby).
- Partition strategies: RANGE, LIST and HASH; partition pruning skips irrelevant partitions.
- MySQL `AUTO_INCREMENT` → PostgreSQL IDENTITY; MySQL `ON DUPLICATE KEY` → PostgreSQL `ON CONFLICT`.
- MySQL `LAST_INSERT_ID()` → PostgreSQL `RETURNING`.
- MySQL `GROUP_CONCAT` → PostgreSQL `string_agg`; `IFNULL` → `COALESCE`.
- PostgreSQL has no InnoDB/MyISAM engine selection and no MySQL `DELIMITER` command.
