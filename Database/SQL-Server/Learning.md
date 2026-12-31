# SQL Server Learning Handbook

Database fundamentals and SQL Server concepts from the supplied notes, with important accuracy clarifications.

## Table of Contents

- [Database Fundamentals](#database-fundamentals)
- [SQL Command Types](#sql-command-types)
- [Keys and Constraints](#keys-and-constraints)
- [Indexes](#indexes)
- [Views, Procedures, Functions and Triggers](#views-procedures-functions-and-triggers)
- [Joins and Normalization](#joins-and-normalization)
- [Transactions and ACID](#transactions-and-acid)
- [Identity Values](#identity-values)
- [Temporary Tables and Table Variables](#temporary-tables-and-table-variables)
- [STRING_AGG](#string_agg)
- [Querying, Subqueries and Window Functions](#querying-subqueries-and-window-functions)
- [SQL Server JSON, XML and Dynamic SQL](#sql-server-json-xml-and-dynamic-sql)
- [Query Plans and Performance](#query-plans-and-performance)
- [100 Interview Questions and Answers](#100-interview-questions-and-answers)
- [Querying, Subqueries and Window Functions](#querying-subqueries-and-window-functions)
- [SQL Server JSON, XML and Dynamic SQL](#sql-server-json-xml-and-dynamic-sql)
- [Query Plans and Performance](#query-plans-and-performance)
- [100 Interview Questions and Answers](#100-interview-questions-and-answers)

- [TRY_CONVERT vs CONVERT](#try_convert-vs-convert)
- [Composite Indexes](#composite-indexes-and-included-columns)
- [Additional Query Patterns](#additional-query-patterns-from-practice-notes)
---

## Database Fundamentals

| Term | Meaning |
|---|---|
| Database | Organized collection of related data. |
| Table | Stores data in rows and columns. |
| Column | Defines an attribute and its data type. |
| Row / record | One data entry in a table. |
| View | A saved query exposed as a virtual table (unless an indexed view is used). |
| Index | Data structure that can speed up lookups, joins and sorting, with storage and write costs. |

## SQL Command Types

SQL statements are commonly grouped by the kind of database operation they perform. This is a learning classification; some references group `SELECT` under DML rather than listing DQL separately.

| Category | Full form | Purpose | Common commands |
|---|---|---|---|
| DDL | Data Definition Language | Defines or changes database objects and schema. | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | Inserts, changes or removes table data. | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| DQL | Data Query Language | Retrieves data. | `SELECT` |
| DCL | Data Control Language | Controls permissions and access. | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | Controls transaction boundaries and savepoints. | `BEGIN TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVE TRANSACTION` (SQL Server savepoint syntax) |

### DDL examples

```sql
CREATE TABLE dbo.Employee
(
    EmployeeId int PRIMARY KEY,
    EmployeeName nvarchar(100) NOT NULL
);

ALTER TABLE dbo.Employee
ADD DepartmentId int;

TRUNCATE TABLE dbo.Employee;

DROP TABLE dbo.Employee;
```

In SQL Server, renaming an object is commonly done with the system stored procedure `sp_rename`; it is not a standalone `RENAME TABLE` statement.

### DML and DQL examples

```sql
INSERT INTO dbo.Employee (EmployeeId, EmployeeName)
VALUES (1, N'Ana');

UPDATE dbo.Employee
SET EmployeeName = N'Anaya'
WHERE EmployeeId = 1;

DELETE FROM dbo.Employee
WHERE EmployeeId = 1;

SELECT EmployeeId, EmployeeName
FROM dbo.Employee;
```

### DCL examples

```sql
GRANT SELECT ON dbo.Employee TO ReportingUser;
REVOKE SELECT ON dbo.Employee FROM ReportingUser;
```

### TCL example in SQL Server

```sql
BEGIN TRANSACTION;

UPDATE dbo.Account
SET Balance = Balance - 100
WHERE AccountId = 1;

SAVE TRANSACTION BeforeSecondUpdate;

UPDATE dbo.Account
SET Balance = Balance + 100
WHERE AccountId = 2;

-- Commit the complete transaction:
COMMIT TRANSACTION;

-- Or, to undo all uncommitted work:
-- ROLLBACK TRANSACTION;

-- To undo only to a savepoint before committing:
-- ROLLBACK TRANSACTION BeforeSecondUpdate;
```

**Important distinctions:**
- `DELETE` removes rows and can use a `WHERE` clause.
- `TRUNCATE TABLE` removes all rows from a table and does not accept a `WHERE` clause.
- `DROP TABLE` removes the table object itself.
- `TRUNCATE` is commonly taught as DDL, although exact classification conventions vary across materials.
- SQL Server uses `SAVE TRANSACTION savepoint_name` to mark a savepoint; rollback to it with `ROLLBACK TRANSACTION savepoint_name`.

## Keys and Constraints

| Term | Purpose |
|---|---|
| Primary key | Uniquely identifies each row; key columns cannot be NULL. |
| Foreign key | Enforces a relationship to a candidate/primary key in another or the same table. |
| UNIQUE constraint | Enforces uniqueness for a column or column combination. |
| NOT NULL | Prevents NULL values in a column. |
| CHECK | Enforces a Boolean condition on inserted/updated values. |
| DEFAULT | Supplies a value when an insert omits the column. |

Use constraints to protect data integrity in the database, not only in application code.

## Indexes

### Clustered index

A clustered rowstore index defines how table rows are organized by the clustered key. Its leaf level contains the data rows. A table can have only one clustered index because the rows can only be organized one way.

The logical order is by key; it does not guarantee that every row is physically contiguous on disk.

### Nonclustered index

A nonclustered index is a separate index structure containing indexed key values and a row locator to find the underlying row. A table can have multiple nonclustered indexes.

| Clustered | Nonclustered |
|---|---|
| Leaf level contains the data rows. | Separate structure with keys and row locators. |
| At most one per table. | Multiple per table. |
| Defines row organization by clustered key. | Provides additional access paths. |

Indexes can speed up reads, but they consume storage and add work to inserts, updates and deletes. Create indexes based on query patterns and verify them with execution plans.

## Views, Procedures, Functions and Triggers

| Object | Purpose |
|---|---|
| View | Saved query that presents data as a virtual table. |
| Stored procedure | Reusable server-side routine that can accept parameters and execute SQL statements. |
| Function | Database routine that returns a scalar value or table, subject to SQL Server function rules. |
| Trigger | Code that automatically runs in response to specified database events, such as DML changes. |

Triggers should be designed carefully because they execute as part of the triggering operation and can affect transaction behaviour and performance.

## Joins and Normalization

### Common joins

| Join | Result |
|---|---|
| INNER JOIN | Rows with matching values in both inputs. |
| LEFT JOIN | Every row from the left input plus matching right rows; unmatched right columns are NULL. |
| RIGHT JOIN | Every row from the right input plus matching left rows. |
| FULL OUTER JOIN | All rows from both inputs, matching where possible and using NULLs for unmatched sides. |

### Normalization

Normalization organizes relational data to reduce unwanted duplication and update anomalies. Common stages include:
- First Normal Form (1NF): columns contain atomic values and rows are identifiable.
- Second Normal Form (2NF): non-key attributes depend on the whole candidate key, not only part of a composite key.
- Third Normal Form (3NF): non-key attributes depend on the key, not transitively on other non-key attributes.

Normalization is a modelling tool. Some systems deliberately introduce denormalization for performance or reporting, with the consistency trade-offs understood.

## Transactions and ACID

A transaction groups database operations into a unit that can commit or roll back.

| ACID property | Meaning |
|---|---|
| Atomicity | All transaction work succeeds together or is rolled back. |
| Consistency | Constraints and rules remain satisfied. |
| Isolation | Concurrent transactions are controlled according to the chosen isolation level. |
| Durability | Committed changes persist through failures according to the database's durability guarantees. |

Example:

    BEGIN TRANSACTION;

    UPDATE Accounts
    SET Balance = Balance - 100
    WHERE AccountId = 1;

    UPDATE Accounts
    SET Balance = Balance + 100
    WHERE AccountId = 2;

    COMMIT TRANSACTION;

In application code, use TRY/CATCH and explicit rollback where appropriate. Also validate that each expected row was updated.

## Identity Values

SQL Server identity functions have different scopes.

| Function | Meaning |
|---|---|
| @@IDENTITY | Last identity value generated in the current session, across all scopes. A trigger can affect it. |
| SCOPE_IDENTITY() | Last identity value generated in the current session and current scope. |
| IDENT_CURRENT('table') | Last identity value generated for the specified table across any session and scope. |
| IDENTITY(data_type, seed, increment) | Used in a SELECT INTO query to add an identity column; it is not a function for retrieving the last generated identity. |

For most insert-and-retrieve scenarios in the same scope, SCOPE_IDENTITY() is safer than @@IDENTITY.

Example:

    INSERT INTO Products(Name)
    VALUES ('Desk');

    SELECT SCOPE_IDENTITY() AS NewProductId;

For multi-row inserts or when you need inserted values from the statement, consider the OUTPUT clause.

## Temporary Tables and Table Variables

### Local temporary table

A local temporary table starts with one hash symbol.

    CREATE TABLE #Orders
    (
        OrderId int,
        Amount decimal(10, 2)
    );

- Stored in tempdb.
- Visible within the creating session (and applicable nested execution scopes).
- Automatically dropped when its session ends, unless explicitly dropped earlier.

### Global temporary table

A global temporary table starts with two hash symbols.

    CREATE TABLE ##SharedOrders
    (
        OrderId int
    );

It can be visible to other sessions. SQL Server drops it when the creating session ends and no other active task is still referencing it (subject to global temp-table lifetime rules).

### Table variable

    DECLARE @Orders TABLE
    (
        OrderId int PRIMARY KEY,
        Amount decimal(10, 2)
    );

**Important correction:** Table variables are not guaranteed to live only in memory; they can use tempdb. They can have indexes through keys and supported index definitions. They generally do not have the same column-distribution statistics as temporary tables. SQL Server version and database compatibility level affect cardinality estimation and performance behaviour.

### Comparison

| Temporary table | Table variable |
|---|---|
| Named with # or ##. | Declared with @. |
| Created in tempdb. | Can also use tempdb; not guaranteed memory-only. |
| Supports indexes and statistics. | Supports keys/indexes, but has more limited statistics. |
| Useful for larger or complex intermediate result sets. | Useful for smaller or more self-contained intermediate sets, but benchmark. |
| Local/global visibility depends on prefix and scope rules. | Scope is the batch, procedure or function in which it is declared. |

Choose based on row count, query plan and workload; do not assume a table variable is always faster.

## STRING_AGG

STRING_AGG concatenates values from multiple rows into one string, optionally separated by a delimiter.

    SELECT
        e.EmployeeName,
        STRING_AGG(ea.Address, ', ') AS Addresses
    FROM Employee AS e
    INNER JOIN EmployeeAddress AS ea
        ON e.EmployeeId = ea.EmployeeId
    GROUP BY e.EmployeeName;

If output order matters, use the WITHIN GROUP (ORDER BY ...) clause supported by STRING_AGG.

## Querying, Subqueries and Window Functions

### WHERE, GROUP BY and HAVING

- WHERE filters input rows before the grouping operation.
- GROUP BY creates groups for aggregate calculations.
- HAVING filters the groups after aggregate values are calculated.
- ORDER BY sorts the result returned to the client; it does not define storage order.

~~~sql
SELECT DepartmentID, COUNT(*) AS EmployeeCount, AVG(Salary) AS AverageSalary
FROM dbo.Employees
WHERE Salary IS NOT NULL
GROUP BY DepartmentID
HAVING COUNT(*) >= 5
ORDER BY AverageSalary DESC;
~~~

### Subqueries and correlated subqueries

A subquery is a query expression nested inside another statement. It may be scalar, multi-row or table-valued depending on context. A correlated subquery references a column from the outer query.

~~~sql
-- Scalar subquery: employees above the company average
SELECT EmployeeID, FirstName, Salary
FROM dbo.Employees
WHERE Salary > (SELECT AVG(Salary) FROM dbo.Employees);

-- Correlated subquery: employees above their department's average
SELECT e.EmployeeID, e.FirstName, e.Salary
FROM dbo.Employees AS e
WHERE e.Salary >
(
    SELECT AVG(e2.Salary)
    FROM dbo.Employees AS e2
    WHERE e2.DepartmentID = e.DepartmentID
);
~~~

Do not assume a subquery is physically executed before the outer query or that a correlated subquery must literally run once per row. The optimizer can transform query expressions into joins, semi-joins or other plans.

### CTEs and recursive CTEs

A common table expression gives a name to a query expression for one following statement. It improves readability and supports recursion. A CTE is not automatically materialized into a temporary object.

~~~sql
WITH DepartmentPayroll AS
(
    SELECT DepartmentID, SUM(Salary) AS TotalPayroll
    FROM dbo.Employees
    GROUP BY DepartmentID
)
SELECT *
FROM DepartmentPayroll
WHERE TotalPayroll > 100000;
~~~

A recursive CTE uses an anchor query and a recursive member to traverse hierarchies. Use a stable relationship key and consider a MAXRECURSION limit to avoid uncontrolled recursion.

### Window functions

Window functions calculate values across a set of related rows while retaining the individual rows in the output. The OVER clause can specify PARTITION BY, ORDER BY and a window frame.

| Function | Purpose |
|---|---|
| ROW_NUMBER() | Unique sequential number within the window. |
| RANK() | Tied rows share rank; gaps follow ties. |
| DENSE_RANK() | Tied rows share rank; no gaps follow ties. |
| NTILE(n) | Assigns rows to approximately equal numbered groups. |
| LAG() | Reads a value from a preceding row. |
| LEAD() | Reads a value from a following row. |
| SUM()/AVG()/MIN()/MAX() OVER(...) | Calculates aggregate values across a window. |

~~~sql
SELECT
    EmployeeID,
    DepartmentID,
    Salary,
    ROW_NUMBER() OVER
        (PARTITION BY DepartmentID ORDER BY Salary DESC, EmployeeID) AS RowNum,
    RANK() OVER
        (PARTITION BY DepartmentID ORDER BY Salary DESC) AS SalaryRank,
    DENSE_RANK() OVER
        (PARTITION BY DepartmentID ORDER BY Salary DESC) AS DenseSalaryRank,
    LAG(Salary) OVER
        (PARTITION BY DepartmentID ORDER BY JoiningDate, EmployeeID) AS PreviousSalary
FROM dbo.Employees;
~~~

Include a unique tiebreaker in ROW_NUMBER ordering when repeatable row numbering is required. RANK and DENSE_RANK intentionally keep equal rank values for ties.

### TOP, OFFSET and FETCH

SQL Server uses TOP to limit a result set and OFFSET/FETCH for paging. SQL Server does not use the MySQL LIMIT syntax.

~~~sql
SELECT TOP (10) EmployeeID, Salary
FROM dbo.Employees
ORDER BY Salary DESC, EmployeeID;

SELECT EmployeeID, FirstName
FROM dbo.Employees
ORDER BY EmployeeID
OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY;
~~~

Always add a deterministic ORDER BY when the exact rows or page boundaries matter. Without it, row selection is not predictable.

### CASE, COALESCE, ISNULL and NULLIF

- CASE implements conditional expression logic.
- COALESCE returns the first non-NULL argument and follows data-type precedence rules.
- ISNULL is a SQL Server function with two arguments; its result type is based on the first argument.
- NULLIF returns NULL when its two expressions are equal.

~~~sql
SELECT
    EmployeeID,
    CASE WHEN Salary >= 100000 THEN N'High' ELSE N'Other' END AS SalaryBand,
    COALESCE(Email, N'Not supplied') AS EmailLabel,
    NULLIF(Salary, 0) AS NonZeroSalary
FROM dbo.Employees
WHERE ManagerID IS NULL;
~~~

Use IS NULL / IS NOT NULL to test for NULL. Comparisons such as Column = NULL do not work as ordinary equality checks.

### UNION, INTERSECT and JOIN

- UNION / UNION ALL combine compatible SELECT results vertically (rows).
- INTERSECT returns distinct rows present in both compatible SELECT results.
- JOIN combines columns horizontally by matching rows according to a join condition.
- No result ordering is guaranteed unless ORDER BY is specified.

### PIVOT

PIVOT converts distinct values from one input column into output columns and applies an aggregate to the values. It is useful for fixed-column cross-tab reports. If output columns must be discovered dynamically, dynamic SQL is commonly used.

## SQL Server JSON, XML and Dynamic SQL

### JSON support

SQL Server commonly stores JSON text in NVARCHAR columns and exposes functions for validating, reading, modifying and projecting JSON values.

| Function | Purpose |
|---|---|
| ISJSON() | Checks whether input is valid JSON. |
| JSON_VALUE() | Extracts a scalar value. |
| JSON_QUERY() | Extracts an object or array. |
| JSON_MODIFY() | Updates or inserts a JSON property in returned JSON text. |
| OPENJSON() | Converts JSON text into a rowset that can be queried. |
| FOR JSON | Formats a query result as JSON text. |

~~~sql
DECLARE @json nvarchar(max) =
N'{"employee":{"name":"Ana","skills":["SQL","C#"]}}';

SELECT
    JSON_VALUE(@json, '$.employee.name') AS EmployeeName,
    JSON_QUERY(@json, '$.employee.skills') AS Skills;

SELECT [key], value, type
FROM OPENJSON(@json, '$.employee');
~~~

JSON support is version-dependent; SQL Server 2016 introduced the core JSON functions. Check the target SQL Server version for newer syntax or enhancements.

### XML support

SQL Server supports a native XML data type and XQuery-based methods.

| Method | Purpose |
|---|---|
| query() | Returns XML selected by an XQuery expression. |
| value() | Extracts a scalar value of a specified SQL type. |
| exist() | Tests whether an XQuery expression returns a non-empty result. |
| nodes() | Shreds XML nodes into a relational rowset. |
| modify() | Modifies XML content. |

XML indexes can improve specific XML queries but add storage and update overhead. Use XML when the data model and query needs justify its structured, hierarchical representation.

### Dynamic SQL

Dynamic SQL builds a command at runtime. In SQL Server, use sp_executesql and parameters for data values. Avoid concatenating untrusted input into executable SQL.

~~~sql
DECLARE @sql nvarchar(max) =
    N'SELECT EmployeeID, FirstName
      FROM dbo.Employees
      WHERE DepartmentID = @DepartmentID;';

EXEC sys.sp_executesql
    @sql,
    N'@DepartmentID int',
    @DepartmentID = 10;
~~~

When a database object identifier (such as a table or column name) must be dynamic, validate it against an allowlist and use QUOTENAME. Parameters cannot be used in place of object identifiers.

## Query Plans and Performance

### Estimated and actual execution plans

An execution plan shows the operators SQL Server chooses to execute a query. Common operators include scans, seeks, joins, sorts, lookups and aggregates.

- Estimated plans show the plan and estimated row counts without executing the query.
- Actual plans include runtime information such as actual row counts and warnings.
- Compare estimated vs actual rows to find cardinality estimation problems.
- Inspect expensive operators, spills, key lookups, scans and memory grants in context; a scan is not automatically bad.

In SQL Server Management Studio, use the estimated-plan and actual-plan options. SET SHOWPLAN_XML returns estimated plan information without executing the statements while enabled. SET STATISTICS IO and SET STATISTICS TIME help measure reads and execution time.

### SARGable predicates

A SARGable predicate can use an index access path efficiently. Avoid applying a function to an indexed column when a range expression can express the same condition.

Less index-friendly pattern:

~~~sql
WHERE YEAR(JoiningDate) = 2025
~~~

Range pattern:

~~~sql
WHERE JoiningDate >= '20250101'
  AND JoiningDate <  '20260101'
~~~

The range form lets SQL Server consider a seek on a suitable index over JoiningDate. Always verify the actual plan and result semantics.

### Index fragmentation and maintenance

Fragmentation and page density can affect index scans and storage. SQL Server exposes information through sys.dm_db_index_physical_stats. Reorganize or rebuild only when justified by index size, workload, page density, fragmentation, maintenance windows and measured impact. A single percentage threshold is not correct for every index.

### Table partitioning

Partitioning divides a large table or index into partitions using a partition function and partition scheme. SQL Server partitioning is commonly configured using range boundaries. It can help partition elimination and data lifecycle operations, but it does not automatically make all queries faster. Queries need predicates aligned with the partitioning key for partition elimination.

### Deadlocks

A deadlock is a cycle of transactions where each waits for a resource held by another. SQL Server chooses a victim and rolls that transaction back.

Ways to reduce deadlocks:
- Access shared resources in a consistent order.
- Keep transactions short and avoid user interaction inside transactions.
- Use selective predicates and appropriate indexes to reduce lock footprint.
- Review deadlock graphs and retry victim transactions safely where appropriate.
- Consider row-versioning isolation options after evaluating consistency and workload requirements.

Do not use NOLOCK as a generic deadlock fix. It permits dirty and inconsistent reads.

### Query optimization checklist

1. Measure before changing the query: duration, CPU, logical reads and concurrency.
2. Inspect the actual execution plan.
3. Select only required columns.
4. Use indexes aligned with filters, joins and ordering.
5. Keep predicates SARGable.
6. Use correct joins, EXISTS, subqueries and aggregates for the intended result rather than following blanket rewrite rules.
7. Maintain statistics and review parameter-sensitive plans.
8. Limit result rows when the application does not need the full set.
9. Test with representative row counts and production-like concurrency.
10. Re-measure and validate correctness after each change.

### OLTP vs OLAP

| OLTP | OLAP |
|---|---|
| Online Transaction Processing. | Online Analytical Processing. |
| Day-to-day operational transactions. | Analysis, reporting and decision support. |
| Many short, concurrent reads/writes. | Often longer scans and aggregations over large data sets. |
| Emphasis on transactional consistency and response time. | Emphasis on analytical throughput and query performance. |
| Examples: orders, payments, bookings. | Examples: data warehouses, BI reports and trend analysis. |

## 100 Interview Questions and Answers

See [Interview-QA.md](Interview-QA.md) for the complete 100-question bank, including SQL Server-specific answers and corrected T-SQL examples.

## TRY_CONVERT vs CONVERT

CONVERT performs a type conversion and raises an error if the input cannot be converted. TRY_CONVERT attempts the conversion and returns NULL for ordinary conversion failures.

~~~sql
SELECT
    TourId,
    TRY_CONVERT(int, DurationString) AS ParsedDuration
FROM dbo.TourDetails;
~~~

Use COALESCE only when a fallback value is meaningful:

~~~sql
SELECT
    TourId,
    COALESCE(TRY_CONVERT(int, DurationString), 0) AS DurationDays
FROM dbo.TourDetails;
~~~

Do not silently replace invalid values with zero unless that matches the business meaning. Consider identifying and reporting invalid source rows. TRY_CONVERT is available in SQL Server 2012 and later.

## Composite Indexes and Included Columns

A composite index contains multiple key columns. Its usefulness depends on the query predicates, join keys, ordering and the order of the index columns.

~~~sql
CREATE NONCLUSTERED INDEX IX_Orders_UserId_CreatedAt
ON dbo.Orders (UserId, CreatedAt)
INCLUDE (Status, OrderTotal);
~~~

- Put key columns in an order that supports common predicates and ordering; equality predicates are often placed before range predicates, but verify the real workload.
- INCLUDE columns can cover a query without becoming part of the index key.
- A covering index may reduce key lookups but increases storage and write cost.
- Confirm benefit using the actual execution plan and measured logical reads/CPU. Do not blindly create every missing-index suggestion.


## Additional Query Patterns from Practice Notes
- [CROSS APPLY and OUTER APPLY](#cross-apply-and-outer-apply)
- [Running totals and moving averages](#running-totals-and-moving-averages)
- [LAG and LEAD](#lag-and-lead)
- [Cumulative distribution and percent rank](#cumulative-distribution-and-percent-rank)
- [Median using PERCENTILE_CONT](#median-using-percentile_cont)
- [Gaps and islands](#gaps-and-islands-in-date-sequences)
- [Overlapping date ranges](#detect-overlapping-date-ranges)
- [Transaction isolation and concurrency](#transaction-isolation-and-concurrency-details)
- [Safe TRY...CATCH transactions](#safe-trycatch-transaction-handling)

This section adds practical details not covered by the existing fundamentals above.

### LIKE wildcards

SQL Server LIKE supports:
- `%` — zero or more characters.
- `_` — exactly one character.
- `[abc]` — one character from the listed set.
- `[a-z]` — one character from a range.
- `[^abc]` — one character not in the listed set.

~~~sql
-- Names ending in 'son'
SELECT FirstName
FROM dbo.Employees
WHERE FirstName LIKE N'%son';

-- Names with exactly one character before 'an'
SELECT FirstName
FROM dbo.Employees
WHERE FirstName LIKE N'_an';
~~~

Case sensitivity depends on collation. Escape wildcard characters when they should be matched literally.

### BETWEEN and inclusive ranges

BETWEEN includes both boundary values. For date/time columns, prefer a half-open range so all times on the final day are included:

~~~sql
SELECT *
FROM dbo.Sales
WHERE SaleDate >= '20260101'
  AND SaleDate <  '20260201';
~~~

### String functions

| Function | Purpose |
|---|---|
| TRIM() | Removes leading and trailing spaces (SQL Server 2017+). |
| LTRIM() | Removes leading spaces. |
| RTRIM() | Removes trailing spaces. |
| SUBSTRING(value, start, length) | Extracts part of a string; start position is 1-based. |
| REPLACE(value, old, new) | Replaces every occurrence of a substring. |
| UPPER() / LOWER() | Converts text to upper/lower case. |
| LEN() | Returns character count excluding trailing spaces. |
| DATALENGTH() | Returns bytes used by an expression. |

~~~sql
SELECT
    TRIM(FirstName) AS CleanName,
    UPPER(FirstName) AS UpperName,
    SUBSTRING(FirstName, 1, 3) AS FirstThree,
    REPLACE(LastName, N'-', N' ') AS NormalizedLastName
FROM dbo.Employees;
~~~

For SQL Server versions before 2017, use LTRIM(RTRIM(value)) for ordinary leading/trailing space removal.

### Conditional aggregation

CASE can be used inside aggregates to calculate multiple conditional totals in one pass:

~~~sql
SELECT
    DepartmentID,
    COUNT(*) AS EmployeeCount,
    SUM(CASE WHEN Salary >= 50000 THEN 1 ELSE 0 END) AS HigherPaidCount,
    AVG(CASE WHEN Salary >= 50000 THEN Salary END) AS HigherPaidAverage
FROM dbo.Employees
GROUP BY DepartmentID;
~~~

### Window aggregates and NTILE

Window aggregates retain each row while calculating a value across a partition. NTILE(n) divides the ordered rows into n groups that are as equal in size as possible. It does not group equal salary values together; ties can be split across buckets.

~~~sql
SELECT
    EmployeeID,
    JobTitle,
    Salary,
    COUNT(*) OVER (PARTITION BY JobTitle) AS EmployeesInRole,
    AVG(Salary) OVER (PARTITION BY JobTitle) AS RoleAverage,
    NTILE(4) OVER (ORDER BY Salary DESC, EmployeeID) AS SalaryQuartile
FROM dbo.Employees;
~~~

Use RANK or DENSE_RANK when equal sort values should share a rank. Use NTILE when you want row buckets of roughly equal size.

### Remove duplicate rows safely

Use ROW_NUMBER to mark duplicates according to a business key and a deterministic survivor rule. Preview first; only delete after confirming the key and retained row:

~~~sql
WITH Ranked AS
(
    SELECT
        EmployeeID,
        ROW_NUMBER() OVER
        (
            PARTITION BY Email
            ORDER BY EmployeeID
        ) AS rn
    FROM dbo.Employees
    WHERE Email IS NOT NULL
)
SELECT *
FROM Ranked
WHERE rn > 1;
~~~

To delete, join the CTE back to the base table and delete rows where rn > 1 inside a transaction. Do not assume rows are duplicates merely because one displayed column matches.

### Self join for employee-manager hierarchy

~~~sql
SELECT
    e.EmployeeID,
    e.FirstName AS EmployeeName,
    m.FirstName AS ManagerName
FROM dbo.Employees AS e
LEFT JOIN dbo.Employees AS m
    ON m.EmployeeID = e.ManagerID;
~~~

Use LEFT JOIN to keep employees who do not currently have a manager.



### CROSS APPLY and OUTER APPLY

APPLY evaluates a table-valued expression for each row from the left input. It is especially useful for correlated subqueries and retrieving the top related rows per parent.

- `CROSS APPLY` removes a left-side row when the applied expression returns no rows.
- `OUTER APPLY` preserves the left-side row and returns NULLs for missing applied columns.
- They are conceptually similar to INNER JOIN and LEFT JOIN respectively, but APPLY allows the right-side expression to reference columns from the left input.

~~~sql
-- Latest order for each customer, keeping customers with no orders
SELECT c.CustomerID, latest.OrderID, latest.OrderDate
FROM dbo.Customers AS c
OUTER APPLY
(
    SELECT TOP (1) o.OrderID, o.OrderDate
    FROM dbo.Orders AS o
    WHERE o.CustomerID = c.CustomerID
    ORDER BY o.OrderDate DESC, o.OrderID DESC
) AS latest;
~~~

The unique tie-breaker in ORDER BY makes the selected latest row deterministic.

### Running totals and moving averages

A running total includes the current row and all earlier rows in the chosen order. A moving average uses a defined window frame.

~~~sql
SELECT
    EmployeeID,
    DepartmentID,
    Salary,
    SUM(Salary) OVER
    (
        PARTITION BY DepartmentID
        ORDER BY EmployeeID
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningSalary,
    AVG(Salary) OVER
    (
        PARTITION BY DepartmentID
        ORDER BY EmployeeID
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS MovingAverage3Rows
FROM dbo.Employees;
~~~

Always use a deterministic ORDER BY (include a unique tie-breaker) when row sequence matters. ROWS BETWEEN 2 PRECEDING AND CURRENT ROW means up to three physical rows, not three calendar days.

### LAG and LEAD

LAG reads a value from a preceding row; LEAD reads a value from a following row in the specified order. They are useful for comparing consecutive events without a self join.

~~~sql
SELECT
    EmployeeID,
    Salary,
    LAG(Salary) OVER (ORDER BY EmployeeID) AS PreviousSalary,
    Salary - LAG(Salary) OVER (ORDER BY EmployeeID) AS SalaryDifference,
    LEAD(Salary) OVER (ORDER BY EmployeeID) AS NextSalary
FROM dbo.Employees;
~~~

The first row has no previous value and returns NULL by default. Use the optional default argument or COALESCE only when a meaningful fallback is appropriate.

### Cumulative distribution and percent rank

- `CUME_DIST()` returns the fraction of rows whose ordered values are less than or equal to the current row's value (for ascending order).
- `PERCENT_RANK()` returns ((rank - 1) / (row_count - 1)); a single-row partition returns 0.
- Both return values between 0 and 1 and are analytic ranking functions.

~~~sql
SELECT
    EmployeeID,
    Salary,
    CUME_DIST() OVER (ORDER BY Salary) AS CumulativeDistribution,
    PERCENT_RANK() OVER (ORDER BY Salary) AS PercentRank
FROM dbo.Employees;
~~~

### Median using PERCENTILE_CONT

SQL Server supports `PERCENTILE_CONT(0.5)` as an analytic function. It may interpolate between the two middle values when the row count is even.

~~~sql
SELECT DISTINCT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary)
        OVER () AS MedianSalary
FROM dbo.Employees;
~~~

Use `PERCENTILE_DISC(0.5)` when the median must be an actual value from the data set rather than an interpolated value.

### Gaps and islands in date sequences

The gaps-and-islands pattern groups consecutive dates or sequence values. For daily login streaks, subtract a row number from each date; consecutive dates share the same group key.

~~~sql
WITH LoginDays AS
(
    SELECT DISTINCT UserID, CAST(LoginAt AS date) AS LoginDate
    FROM dbo.UserLogins
),
Numbered AS
(
    SELECT
        UserID,
        LoginDate,
        DATEADD
        (
            DAY,
            -ROW_NUMBER() OVER (PARTITION BY UserID ORDER BY LoginDate),
            LoginDate
        ) AS IslandKey
    FROM LoginDays
)
SELECT
    UserID,
    MIN(LoginDate) AS StreakStart,
    MAX(LoginDate) AS StreakEnd,
    COUNT(*) AS ConsecutiveDays
FROM Numbered
GROUP BY UserID, IslandKey
ORDER BY UserID, StreakStart;
~~~

Deduplicate dates first if multiple logins on the same day should count as one day. For missing numeric IDs, use a numbers/tally table or generate the expected range and anti-join it; checking only id + 1 finds gaps after existing rows, not necessarily leading or trailing gaps.

### Detect overlapping date ranges

Two closed intervals overlap when each starts on or before the other's end. Use a unique ID comparison to avoid returning each pair twice.

~~~sql
SELECT
    a.BookingID AS Booking1,
    b.BookingID AS Booking2
FROM dbo.Bookings AS a
JOIN dbo.Bookings AS b
    ON a.BookingID < b.BookingID
   AND a.StartDate <= b.EndDate
   AND b.StartDate <= a.EndDate;
~~~

If the business treats end dates as exclusive (half-open intervals), use strict comparisons instead: `a.StartDate < b.EndDate AND b.StartDate < a.EndDate`.

### Transaction isolation and concurrency details

Isolation levels balance consistency and concurrency:

| Isolation level | Prevents | Can still allow |
|---|---|---|
| READ UNCOMMITTED | No read anomaly guarantee | Dirty, non-repeatable and phantom reads |
| READ COMMITTED | Dirty reads | Non-repeatable and phantom reads |
| REPEATABLE READ | Dirty and non-repeatable reads | Phantom reads |
| SERIALIZABLE | Dirty, non-repeatable and phantom reads | More blocking and reduced concurrency |
| SNAPSHOT | Reads a transactionally consistent row-versioned snapshot | Update conflicts; not every business-level anomaly is automatically prevented |

SQL Server also supports READ COMMITTED SNAPSHOT at the database level, which uses row versioning for statement-level read consistency under READ COMMITTED. SNAPSHOT isolation is transaction-level. Both require appropriate database configuration and tempdb/version-store consideration.

Optimistic concurrency can use a `rowversion` column as a change token. Include the previously read token in the UPDATE predicate and treat zero affected rows as a concurrency conflict:

~~~sql
UPDATE dbo.Products
SET Price = @NewPrice
WHERE ProductID = @ProductID
  AND VersionToken = @OriginalVersionToken;

IF @@ROWCOUNT = 0
    THROW 50001, 'The product was changed by another user.', 1;
~~~

A rowversion is an automatically generated binary version value, not a date/time. It detects that a row changed; it does not itself store when the change occurred.

### Safe TRY...CATCH transaction handling

Use `XACT_STATE()` in CATCH to determine whether a transaction is active and committable. An uncommittable transaction must be rolled back.

~~~sql
SET XACT_ABORT ON;

BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE dbo.Accounts
    SET Balance = Balance - 100
    WHERE AccountID = 1;

    UPDATE dbo.Accounts
    SET Balance = Balance + 100
    WHERE AccountID = 2;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0
        ROLLBACK TRANSACTION;

    THROW;
END CATCH;
~~~

Do not blindly retry every error. Retry only known transient failures (such as a deadlock victim) with bounded attempts and backoff, and ensure the operation is safe to repeat.

## Entity-Relationship (ER) Diagrams

An ER diagram models the data requirements of a system before tables are implemented. It shows:

- **Entity:** a real-world object or concept, commonly represented by a rectangle (for example, Employee).
- **Attribute:** a property of an entity, commonly represented by an oval (for example, EmployeeId or Name).
- **Relationship:** an association between entities, represented by a connecting line and relationship notation.

ER modelling helps identify entities, their attributes, keys and relationship cardinalities before translating the model into relational tables.

## SQL Injection

SQL injection occurs when untrusted input is concatenated into a SQL statement and interpreted as SQL code. An attacker may change query logic, read or modify data, or bypass authentication.

**Prevention:**

- Use parameterized queries or properly parameterized ORM APIs; never build SQL by concatenating raw user input.
- Validate input according to expected type, format and business rules. Validation is additional protection, not a replacement for parameterization.
- Apply least-privilege database permissions.
- Avoid exposing detailed database errors to clients; log security events safely.
- Review dynamic SQL carefully and parameterize values with `sp_executesql` where applicable.



## Find the Nth Highest Distinct Salary

Use `DISTINCT` to remove duplicate salaries, sort them from highest to lowest, then skip the first `N - 1` rows and return one row.

```sql
DECLARE @N int = 3;

SELECT DISTINCT Salary
FROM dbo.EMT
WHERE Salary IS NOT NULL
ORDER BY Salary DESC
OFFSET (@N - 1) ROWS
FETCH NEXT 1 ROW ONLY;
```

**Example data:** `90000, 80000, 80000, 70000, 60000`

**Output for N = 3:**

```text
70000
```

**Logic:** Distinct salaries are `90000, 80000, 70000, 60000`. OFFSET 2 skips the first two distinct values; FETCH NEXT 1 returns the third.

**Important:**
- `N` must be greater than or equal to 1.
- `ORDER BY` is required when using OFFSET/FETCH.
- `DISTINCT` means ties count as one salary rank.
- If fewer than N distinct non-NULL salaries exist, the query returns no rows.
- Replace `dbo.EMT` with the actual table name in your database.


## Get the Most Recent Record for Each Employee

When an employee has multiple rows, use `ROW_NUMBER()` partitioned by `EmpId` and ordered by `CreatedDate` descending. Keep only row number 1.

```sql
WITH RankedEmployees AS
(
    SELECT
        Id,
        EmpId,
        EmpName,
        CreatedDate,
        ROW_NUMBER() OVER
        (
            PARTITION BY EmpId
            ORDER BY CreatedDate DESC, Id DESC
        ) AS RowNum
    FROM dbo.Employee
)
SELECT Id, EmpId, EmpName, CreatedDate
FROM RankedEmployees
WHERE RowNum = 1;
```

**Logic:** PARTITION BY creates a separate ranking for each employee. The newest date gets RowNum = 1. Id DESC is a deterministic tie-breaker when two rows have the same CreatedDate; replace it with the actual unique key if named differently.

Do not use `DISTINCT EmpId, EmpName, CreatedDate` for this requirement: DISTINCT removes identical combinations but does not select the latest row per employee.

## Fetch All Customers and Their Order Counts

Use a LEFT JOIN so customers with no matching orders remain in the result. Count a non-nullable order key, not `COUNT(*)`.

```sql
SELECT
    c.CustomerId,
    c.CustomerName,
    COUNT(o.OrderId) AS OrderCount
FROM dbo.Customers AS c
LEFT JOIN dbo.Orders AS o
    ON o.CustomerId = c.CustomerId
GROUP BY
    c.CustomerId,
    c.CustomerName
ORDER BY
    c.CustomerId;
```

**Example output:**

| CustomerId | CustomerName | OrderCount |
|---:|---|---:|
| 1 | Asha | 2 |
| 2 | Ravi | 0 |
| 3 | Sara | 1 |

**Logic:** LEFT JOIN preserves every customer. COUNT(o.OrderId) ignores NULL values from customers without orders, returning zero. GROUP BY produces one row per customer.
