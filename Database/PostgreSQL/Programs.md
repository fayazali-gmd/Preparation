# PostgreSQL Programs and Interview Queries

## 1. Second highest distinct salary
```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```
Output depends on data; returns NULL if fewer than two distinct salaries exist. Logic: exclude the maximum and take the next maximum.

## 2. Top three salaries per department
```sql
SELECT employee_id, department_id, salary
FROM (
  SELECT e.*,
         DENSE_RANK() OVER (
           PARTITION BY department_id ORDER BY salary DESC
         ) AS salary_rank
  FROM employees e
) ranked
WHERE salary_rank <= 3;
```
Logic: DENSE_RANK keeps salary ties at the same rank.

## 3. Customers who never placed an order
```sql
SELECT c.id, c.email
FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o WHERE o.customer_id = c.id
);
```
Logic: return customers for whom no matching order exists.

## 4. Monthly revenue
```sql
SELECT date_trunc('month', created_at) AS month,
       SUM(amount) AS revenue
FROM orders
GROUP BY date_trunc('month', created_at)
ORDER BY month;
```
Logic: group timestamps by month and sum order amounts.

## 5. Running total per customer
```sql
SELECT customer_id, created_at, amount,
       SUM(amount) OVER (
         PARTITION BY customer_id
         ORDER BY created_at, id
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM orders;
```
Logic: cumulative sum in chronological order per customer.

## 6. Find duplicate emails
```sql
SELECT lower(email) AS normalized_email, COUNT(*) AS occurrences
FROM customers
GROUP BY lower(email)
HAVING COUNT(*) > 1;
```
Logic: normalize case, group and retain groups with multiple rows.

## 7. Upsert customer
```sql
INSERT INTO customers(email, status)
VALUES ('person@example.com', 'active')
ON CONFLICT (email)
DO UPDATE SET status = EXCLUDED.status
RETURNING id, email, status;
```
Logic: insert new email or update the conflicting row.

## 8. Delete duplicates but keep the oldest row
```sql
WITH ranked AS (
  SELECT id,
         ROW_NUMBER() OVER (
           PARTITION BY lower(email) ORDER BY created_at, id
         ) AS rn
  FROM customers
)
DELETE FROM customers c
USING ranked r
WHERE c.id = r.id AND r.rn > 1
RETURNING c.id, c.email;
```
Logic: number rows per normalized email and delete all except the first. Review results and back up before destructive operations.

## 9. Recursive employee hierarchy
```sql
WITH RECURSIVE hierarchy AS (
  SELECT id, manager_id, name, 0 AS level
  FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.manager_id, e.name, h.level + 1
  FROM employees e
  JOIN hierarchy h ON e.manager_id = h.id
)
SELECT * FROM hierarchy ORDER BY level, id;
```
Logic: seed root employees, then recursively find their reports.

## 10. Claim a job safely
```sql
BEGIN;
WITH candidate AS (
  SELECT id FROM jobs
  WHERE status = 'pending'
  ORDER BY id
  FOR UPDATE SKIP LOCKED
  LIMIT 1
)
UPDATE jobs j
SET status = 'processing', started_at = now()
FROM candidate c
WHERE j.id = c.id
RETURNING j.*;
COMMIT;
```
Logic: concurrent workers skip rows locked by others, reducing duplicate claims.

## 11. JSONB filter and extraction
```sql
SELECT id, payload->>'email' AS email
FROM events
WHERE payload @> '{"event_type":"signup"}'::jsonb;
```
Logic: containment filters JSONB; ->> extracts a scalar as text.

## 12. Keyset pagination
```sql
SELECT id, created_at, amount
FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```
Logic: continue after the last (created_at, id) pair. The comparison direction must match the sort direction.
## 13. Create a range-partitioned audit table

```sql
CREATE TABLE audit_log (
    event_id bigint GENERATED ALWAYS AS IDENTITY,
    created_at timestamptz NOT NULL,
    payload jsonb
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_log_2026_12
PARTITION OF audit_log
FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

INSERT INTO audit_log (created_at, payload)
VALUES (now(), '{"action":"login"}'::jsonb);
```

**Logic:** PostgreSQL routes inserted rows to the matching range partition. Queries filtering on created_at can benefit from partition pruning.

## 14. Search text with PostgreSQL full-text search

```sql
CREATE TABLE articles (
    article_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title text NOT NULL,
    body text NOT NULL
);

CREATE INDEX idx_articles_fts
ON articles USING GIN (
    to_tsvector('english', title || ' ' || body)
);

SELECT article_id, title
FROM articles
WHERE to_tsvector('english', title || ' ' || body)
      @@ websearch_to_tsquery('english', 'database performance');
```

**Logic:** to_tsvector converts text into searchable lexemes; websearch_to_tsquery parses a user-style search expression; GIN speeds matching.

## 15. Inspect an execution plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT order_id, amount
FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 20;
```

**Logic:** EXPLAIN ANALYZE executes the query and reports actual row counts and timing; BUFFERS shows cache/disk buffer activity. Use caution with data-modifying statements because ANALYZE executes them.
