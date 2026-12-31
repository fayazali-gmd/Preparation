# SQL Server Revision Handbook

Quick reference for SQL Server database concepts and interview questions.

## Table of Contents

- [Core Terms](#core-terms)
- [SQL Command Types](#sql-command-types)
- [Indexes, Joins and Transactions](#indexes-joins-and-transactions)
- [Identity and Temporary Data](#identity-and-temporary-data)
- [Interview Questions](#interview-questions)
- [SQL Server Interview Question Bank](Interview-QA.md)

- [Conversion and Query Tuning](#conversion-and-query-tuning-reminders)
---

## Core Terms

| Term | Remember |
|---|---|
| Database | Organized collection of data. |
| Table | Rows and columns. |
| Column | Attribute with a data type. |
| Row | One record. |
| Primary key | Uniquely identifies a row; key columns cannot be NULL. |
| Foreign key | Enforces a relationship to a referenced key. |
| UNIQUE | Enforces unique values/key combinations. |
| CHECK | Enforces a Boolean condition. |
| View | Saved query exposed as a virtual table. |
| Stored procedure | Reusable server-side routine. |
| Function | Returns a scalar value or table. |
| Trigger | Runs automatically for configured database events. |
| Normalization | Organizes data to reduce redundancy and anomalies. |

## SQL Command Types

| Type | Full form | Common commands |
|---|---|---|
| DDL | Data Definition Language | CREATE, ALTER, DROP, TRUNCATE |
| DML | Data Manipulation Language | INSERT, UPDATE, DELETE, MERGE |
| DQL | Data Query Language | SELECT |
| DCL | Data Control Language | GRANT, REVOKE |
| TCL | Transaction Control Language | BEGIN TRANSACTION, COMMIT, ROLLBACK, SAVE TRANSACTION |

Remember:
- DDL changes database objects/schema.
- DML changes table data.
- DQL retrieves data. Some materials classify SELECT as DML.
- DCL controls permissions.
- TCL manages transaction boundaries.
- In SQL Server, use `SAVE TRANSACTION name` for a savepoint; `ROLLBACK TRANSACTION name` rolls back to that savepoint.
- `DELETE` can filter rows; `TRUNCATE` removes all rows; `DROP` removes the object.

## Indexes, Joins and Transactions

### Clustered vs Nonclustered index

| Clustered | Nonclustered |
|---|---|
| Leaf level contains data rows. | Separate structure with keys and row locators. |
| One per table at most. | Multiple can exist. |
| Organizes rowstore data by clustered key. | Adds another access path. |

An index improves some reads but adds storage and write overhead.

### Join types

| Join | Recall |
|---|---|
| INNER | Matching rows from both sides. |
| LEFT | All left rows plus matching right rows. |
| RIGHT | All right rows plus matching left rows. |
| FULL OUTER | All rows from both sides, matched where possible. |

### ACID

- **Atomicity:** All or nothing.
- **Consistency:** Rules/constraints remain satisfied.
- **Isolation:** Controls concurrent transaction interference.
- **Durability:** Committed changes persist.

## Identity and Temporary Data

| Function | Scope |
|---|---|
| @@IDENTITY | Current session, any scope (trigger can affect it). |
| SCOPE_IDENTITY() | Current session and current scope. |
| IDENT_CURRENT('table') | Specific table, any session and scope. |
| IDENTITY(type, seed, increment) | Adds identity column in SELECT INTO; not a retrieval function. |

Prefer SCOPE_IDENTITY() over @@IDENTITY for the common same-scope insert pattern. For multi-row inserts, consider OUTPUT.

### Temporary table vs table variable

| Temp table | Table variable |
|---|---|
| #local or ##global name. | @name. |
| Stored in tempdb. | Can also use tempdb; not guaranteed memory-only. |
| Supports statistics and indexes. | Has more limited statistics; keys/indexes are supported. |
| Often useful for larger or complex intermediate sets. | Often useful for smaller/self-contained sets; benchmark. |

STRING_AGG concatenates values from rows into a delimited string. Use WITHIN GROUP (ORDER BY ...) when deterministic ordering is required.

## Interview Questions

1. **What is a primary key?**  
   A column or column combination that uniquely identifies rows and does not allow NULL key values.

2. **What is a foreign key?**  
   A constraint that enforces a relationship to a referenced key in another or the same table.

3. **What is an index?**  
   A data structure that can improve data access, at the cost of storage and additional work on writes.

4. **What is the difference between clustered and nonclustered indexes?**  
   A clustered rowstore index has the data rows at its leaf level and defines their organization by key; a nonclustered index is a separate structure with keys and row locators.

5. **How many clustered indexes can a table have?**  
   At most one.

6. **What is the difference between a view and a stored procedure?**  
   A view exposes a query as a virtual table; a stored procedure is an executable routine that can accept parameters and perform multiple operations.

7. **What is normalization?**  
   Organizing relational data to reduce redundancy and insert/update/delete anomalies.

8. **What are ACID properties?**  
   Atomicity, Consistency, Isolation and Durability.

9. **What is the difference between @@IDENTITY and SCOPE_IDENTITY()?**  
   @@IDENTITY is session-wide across scopes; SCOPE_IDENTITY() is limited to the current session and scope.

10. **What does IDENT_CURRENT('table') return?**  
    The last identity value generated for that table, regardless of session or scope.

11. **What is the IDENTITY() function used for?**  
    It adds an identity column in a SELECT INTO operation; it does not retrieve a generated identity value.

12. **Where are temporary tables stored?**  
    In tempdb.

13. **What is the difference between #temp and ##temp?**  
    #temp is local to the creating session; ##temp can be visible to other sessions and is dropped according to global temp-table lifetime rules.

14. **Are table variables always stored in memory?**  
    No. They can use tempdb; performance and cardinality behaviour depend on the SQL Server version, compatibility level and query.

15. **What does STRING_AGG do?**  
    Concatenates values from multiple rows into a delimited string, optionally ordered with WITHIN GROUP.

## SQL Server Interview Question Bank

The full [100 SQL Server Interview Questions and Answers](Interview-QA.md) file contains concise answers and T-SQL examples grouped into Basic, Intermediate, Advanced, Real-Time Scenarios and Optimization sections.

### High-value SQL Server reminders

- SQL Server uses TOP or OFFSET/FETCH; it does not use LIMIT.
- TRUNCATE TABLE can be rolled back inside an explicit transaction.
- Use SCOPE_IDENTITY() for the common same-scope identity retrieval pattern; use OUTPUT for multi-row insert output.
- DENSE_RANK() finds the Nth distinct salary; ROW_NUMBER() gives a unique row sequence.
- Use IS NULL / IS NOT NULL to test NULL; use COALESCE or ISNULL to provide fallback values.
- Use sp_executesql parameters for dynamic SQL values; do not concatenate untrusted input.
- Use an actual execution plan and measured I/O/CPU before tuning. Avoid blanket claims that EXISTS, JOIN or a CTE is always faster.
- Do not use NOLOCK as a generic performance or deadlock fix.

## Conversion and Query-Tuning Reminders

- CONVERT raises an error when a value cannot be converted.
- TRY_CONVERT returns NULL for ordinary conversion failures; available in SQL Server 2012+.
- COALESCE(TRY_CONVERT(int, value), 0) is only appropriate when zero is a valid fallback, not merely to hide bad data.
- Composite index key order should reflect predicates, join patterns and ordering.
- INCLUDE adds non-key columns to help cover a query; it does not guarantee that the index is useful.
- Check actual execution plans and logical reads before changing indexes.


## Additional SQL Query Reminders

- **LIKE:** `%` matches zero or more characters; `_` matches exactly one character. Case sensitivity depends on collation.
- **BETWEEN:** Includes both endpoints. For datetime ranges, use `>= start AND < next-period-start`.
- **TRIM:** Removes leading/trailing spaces (SQL Server 2017+); older versions can use `LTRIM(RTRIM(value))`.
- **SUBSTRING:** Extracts a portion of a string; start position is 1-based.
- **REPLACE:** Replaces all occurrences of a substring.
- **LEN vs DATALENGTH:** LEN excludes trailing spaces; DATALENGTH returns bytes.
- **Conditional aggregate:** `SUM(CASE WHEN condition THEN 1 ELSE 0 END)` counts rows meeting a condition.
- **NTILE(n):** Divides ordered rows into roughly equal buckets; ties can be split between buckets.
- **Self join:** Join a table to itself, e.g. employee to manager using ManagerID.
- **Duplicate cleanup:** Use ROW_NUMBER over a confirmed business key, preview the rows and define which row to keep before deleting.


## Advanced SQL Interview Reminders

- **CROSS APPLY:** Keeps left rows only when the applied expression returns rows.
- **OUTER APPLY:** Keeps all left rows; missing applied results become NULL.
- **LAG / LEAD:** Read a previous / next row's value based on the window order.
- **Running total:** Use `SUM(value) OVER (ORDER BY ... ROWS UNBOUNDED PRECEDING)`.
- **Moving average:** Define a frame such as `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`.
- **CUME_DIST:** Fraction of rows with values less than or equal to the current ordered value.
- **PERCENT_RANK:** `(rank - 1) / (row_count - 1)`; returns 0 for a single-row partition.
- **PERCENTILE_CONT(0.5):** Calculates an interpolated median; PERCENTILE_DISC returns an actual observed value.
- **Gaps and islands:** Group consecutive dates/values, often by subtracting ROW_NUMBER from the ordered value.
- **Overlapping closed intervals:** `a.start <= b.end AND b.start <= a.end`; use strict comparisons for half-open intervals.
- **SNAPSHOT:** Transaction-level row-versioned consistent view; update conflicts can still occur.
- **READ COMMITTED SNAPSHOT:** Statement-level row-versioned reads under READ COMMITTED.
- **rowversion:** Binary change token, not a timestamp. Use it for optimistic concurrency checks.
- **XACT_STATE():** 1 = active and committable, -1 = active but uncommittable, 0 = no active user transaction.
- **TRY...CATCH:** Roll back when XACT_STATE() is nonzero, then THROW to preserve the error.

## ER Diagrams and SQL Injection

- **ER diagram:** models entities, their attributes and relationships before relational table implementation.
- **Entity:** object/concept; **attribute:** its property; **relationship:** association between entities.
- **SQL injection:** untrusted input changes the meaning of a SQL statement when concatenated into query text.
- **Prevention:** parameterized queries, least-privilege permissions, input validation, safe error handling and careful parameterized dynamic SQL.


## Nth Highest Distinct Salary

```sql
SELECT DISTINCT Salary
FROM dbo.EMT
WHERE Salary IS NOT NULL
ORDER BY Salary DESC
OFFSET (@N - 1) ROWS
FETCH NEXT 1 ROW ONLY;
```

- `DISTINCT`: removes duplicate salaries.
- `ORDER BY Salary DESC`: highest salary first.
- `OFFSET N - 1`: skips the first N-1 distinct salaries.
- `FETCH NEXT 1 ROW ONLY`: returns the Nth value.
- Requires SQL Server 2012+ and an `ORDER BY` clause.


## Latest Employee Record and Customer Order Count

**Latest row per employee:**
```sql
WITH x AS
(
    SELECT *,
           ROW_NUMBER() OVER
           (PARTITION BY EmpId ORDER BY CreatedDate DESC, Id DESC) AS rn
    FROM dbo.Employee
)
SELECT *
FROM x
WHERE rn = 1;
```

**All customers with order counts:**
```sql
SELECT c.CustomerId, c.CustomerName, COUNT(o.OrderId) AS OrderCount
FROM dbo.Customers c
LEFT JOIN dbo.Orders o ON o.CustomerId = c.CustomerId
GROUP BY c.CustomerId, c.CustomerName;
```

- Use ROW_NUMBER partitioned by employee to select the latest row.
- Use LEFT JOIN to retain customers without orders.
- Use COUNT(o.OrderId), not COUNT(*), so customers with no orders return zero.
