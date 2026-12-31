# SQL Server Interview Questions and Answers — 100 Questions

A SQL Server-focused version of the supplied 100-question PDF. Answers and examples use Transact-SQL (T-SQL) unless a question explicitly compares database products.

## Shared example schema

Most query examples assume these tables:

~~~sql
dbo.Employees
(
    EmployeeID   int,
    FirstName    nvarchar(50),
    LastName     nvarchar(50),
    Email        nvarchar(256),
    Salary       decimal(12, 2),
    DepartmentID int,
    ManagerID    int,
    JoiningDate  date
)

dbo.Departments
(
    DepartmentID   int,
    DepartmentName nvarchar(100)
)
~~~

Adapt the examples to your real schema, constraints, data types and business definition of a duplicate. Use ORDER BY whenever row order matters.

## Table of Contents

- [Basic Level — Beginner](#basic-level--beginner)
- [Intermediate Level](#intermediate-level)
- [Advanced Level](#advanced-level)
- [Real-Time SQL Scenarios](#real-time-sql-scenarios)
- [Optimization Techniques](#optimization-techniques)
- [Important corrections to the source PDF](#important-corrections-to-the-source-pdf)
- [Official Microsoft Learn references](#official-microsoft-learn-references)

---

# Basic Level — Beginner

### 1. What is SQL?

SQL (Structured Query Language) is used to define, query and manipulate data in relational database systems. SQL Server uses Microsoft's T-SQL dialect, which adds programming and database features such as variables, control flow and stored procedures.

~~~sql
SELECT EmployeeID, FirstName, Salary
FROM dbo.Employees;
~~~

### 2. What is a database?

A database is an organized collection of data managed by a database management system (DBMS). A relational database stores data in tables and uses keys and constraints to define relationships and enforce integrity.

### 3. What are the types of SQL commands?

A common learning classification is:

| Category | Full form | Examples |
|---|---|---|
| DDL | Data Definition Language | CREATE, ALTER, DROP, TRUNCATE |
| DML | Data Manipulation Language | INSERT, UPDATE, DELETE, MERGE |
| DQL | Data Query Language | SELECT |
| DCL | Data Control Language | GRANT, REVOKE |
| TCL | Transaction Control Language | BEGIN TRANSACTION, COMMIT, ROLLBACK, SAVE TRANSACTION |

Some references classify SELECT under DML instead of listing DQL separately. These categories are a teaching convention, not five separate SQL languages.

### 4. What is a primary key?

A primary key is a column or combination of columns that uniquely identifies each row. Primary-key columns cannot contain NULL values. A table has one primary-key constraint, but that key can contain multiple columns.

### 5. What is a foreign key?

A foreign key is a constraint that requires values in one table to match a candidate key (usually a primary key) in a referenced table. It enforces referential integrity. A foreign-key column may contain duplicate values and may allow NULL unless it is also declared NOT NULL.

~~~sql
CREATE TABLE dbo.Departments
(
    DepartmentID int PRIMARY KEY,
    DepartmentName nvarchar(100) NOT NULL
);

CREATE TABLE dbo.Employees
(
    EmployeeID int PRIMARY KEY,
    FirstName nvarchar(50) NOT NULL,
    DepartmentID int NULL,
    CONSTRAINT FK_Employees_Departments
        FOREIGN KEY (DepartmentID)
        REFERENCES dbo.Departments(DepartmentID)
);
~~~

### 6. What is a UNIQUE key?

A UNIQUE constraint ensures that a column or combination of columns does not contain duplicate key values. A table can have multiple UNIQUE constraints. In SQL Server, a single-column unique index permits only one NULL value; composite-key NULL behaviour depends on the complete key combination.

### 7. What is the difference between a primary key and a UNIQUE key?

| Primary key | UNIQUE constraint |
|---|---|
| Main row identifier. | Enforces uniqueness for an alternate key or business rule. |
| Cannot contain NULL. | NULL handling follows SQL Server unique-index rules. |
| Only one primary-key constraint per table. | Multiple UNIQUE constraints can be defined. |
| SQL Server creates a unique index to enforce it. | SQL Server creates a unique index to enforce it. |

A primary key is not guaranteed to be clustered. SQL Server may make it clustered by default when no clustered index already exists and the definition permits it.

### 8. What is a NOT NULL constraint?

NOT NULL prevents a column from storing NULL. Use it for required values, such as a required employee name.

~~~sql
CREATE TABLE dbo.Customer
(
    CustomerID int PRIMARY KEY,
    CustomerName nvarchar(100) NOT NULL
);
~~~

### 9. What is a DEFAULT constraint?

A DEFAULT constraint supplies a value when an INSERT statement omits that column or uses the DEFAULT keyword. It does not replace an explicitly supplied NULL unless other constraints or logic prevent NULL.

~~~sql
CREATE TABLE dbo.Orders
(
    OrderID int PRIMARY KEY,
    CreatedAt datetime2 NOT NULL
        CONSTRAINT DF_Orders_CreatedAt DEFAULT SYSUTCDATETIME()
);
~~~

### 10. What is the difference between DELETE, TRUNCATE and DROP?

| Command | Purpose | WHERE allowed? | Removes table definition? |
|---|---|---|---|
| DELETE | Removes selected rows (or all rows if no predicate). | Yes | No |
| TRUNCATE TABLE | Removes all rows, or selected partitions where supported. | No | No |
| DROP TABLE | Removes the table object and its data. | No | Yes |

Important SQL Server details:
- DELETE is logged at the row-operation level and can be rolled back inside a transaction.
- TRUNCATE is minimally logged for deallocation, resets an identity counter to its seed, and can also be rolled back inside an explicit transaction.
- TRUNCATE has restrictions, including foreign-key references from other tables and certain replicated/indexed-view scenarios.
- DROP removes the table definition as well as its data.

~~~sql
BEGIN TRANSACTION;
TRUNCATE TABLE dbo.StageRows;
ROLLBACK TRANSACTION; -- Restores the truncated rows in SQL Server.
~~~

### 11. What is the difference between WHERE and HAVING?

- WHERE filters individual rows before grouping and aggregation.
- HAVING filters groups after GROUP BY and can use aggregate expressions.

~~~sql
SELECT DepartmentID, AVG(Salary) AS AverageSalary
FROM dbo.Employees
WHERE Salary > 0
GROUP BY DepartmentID
HAVING AVG(Salary) > 50000;
~~~

Use WHERE for row-level filters when possible; use HAVING for aggregate/group conditions.

### 12. What are joins in SQL?

Joins combine rows from two inputs based on a join condition.

| Join | Result |
|---|---|
| INNER JOIN | Matching rows from both inputs. |
| LEFT JOIN | All left rows plus matching right rows; unmatched right columns are NULL. |
| RIGHT JOIN | All right rows plus matching left rows. |
| FULL OUTER JOIN | All rows from both sides, matched where possible. |
| CROSS JOIN | Cartesian product of both inputs. |
| SELF JOIN | A table joined to itself using aliases. |

### 13. What is an INNER JOIN?

INNER JOIN returns rows for which the join condition matches on both sides.

~~~sql
SELECT e.FirstName, d.DepartmentName
FROM dbo.Employees AS e
INNER JOIN dbo.Departments AS d
    ON d.DepartmentID = e.DepartmentID;
~~~

### 14. What is a LEFT JOIN?

LEFT JOIN returns every row from the left input and matching rows from the right input. When there is no match, right-side columns are NULL.

~~~sql
SELECT e.FirstName, d.DepartmentName
FROM dbo.Employees AS e
LEFT JOIN dbo.Departments AS d
    ON d.DepartmentID = e.DepartmentID;
~~~

### 15. What is a RIGHT JOIN?

RIGHT JOIN preserves every row from the right input and returns matching rows from the left input. It can usually be rewritten as a LEFT JOIN by swapping the table order.

### 16. What is a FULL OUTER JOIN?

FULL OUTER JOIN returns matching rows plus unmatched rows from both inputs. Missing columns from the opposite side are returned as NULL.

~~~sql
SELECT e.EmployeeID, d.DepartmentID
FROM dbo.Employees AS e
FULL OUTER JOIN dbo.Departments AS d
    ON d.DepartmentID = e.DepartmentID;
~~~

### 17. What is a self join?

A self join joins a table to itself. It is useful for hierarchical relationships such as employees and their managers.

~~~sql
SELECT
    e.FirstName AS Employee,
    m.FirstName AS Manager
FROM dbo.Employees AS e
LEFT JOIN dbo.Employees AS m
    ON m.EmployeeID = e.ManagerID;
~~~

### 18. What is a CROSS JOIN?

CROSS JOIN returns every possible combination of rows from the two inputs. If one input has 4 rows and the other has 3 rows, the result contains 12 combinations.

~~~sql
SELECT e.FirstName, d.DepartmentName
FROM dbo.Employees AS e
CROSS JOIN dbo.Departments AS d;
~~~

### 19. What are UNION and UNION ALL?

Both combine compatible SELECT result sets vertically (by rows). The SELECT lists must have the same number of columns with compatible data types.

- UNION removes duplicate result rows.
- UNION ALL retains duplicates and generally avoids the duplicate-elimination work.

~~~sql
SELECT FirstName FROM dbo.Employees
UNION
SELECT FirstName FROM dbo.Contractors;
~~~

### 20. What is the difference between UNION and UNION ALL?

UNION removes duplicate rows; UNION ALL preserves them. Neither guarantees a particular output order. Use an explicit ORDER BY when sorting is required. UNION may require a sort or hash operation for duplicate elimination, which can add cost.

### 21. What is normalization?

Normalization structures relational data to reduce redundancy and update anomalies.

- 1NF: values are atomic for the chosen relational design; avoid repeating groups.
- 2NF: every non-key attribute depends on the whole candidate key, not only part of a composite key.
- 3NF: remove transitive dependencies of non-key attributes on keys.
- BCNF: every determinant is a candidate key.

Normalization is a data-modelling method for integrity and maintainability, not merely splitting tables to make them smaller.

### 22. What is denormalization?

Denormalization deliberately stores some redundant or precomputed data to support read-heavy workloads, reporting or analytics. It can reduce joins, but increases storage and the risk of inconsistent copies. Use it only when measured workload needs justify the trade-off.

### 23. What is the difference between CHAR and VARCHAR?

| CHAR(n) | VARCHAR(n) |
|---|---|
| Fixed-length character storage. | Variable-length character storage up to the specified limit. |
| Values are padded to the defined length. | Stores the actual value length plus length metadata. |
| Useful for consistently fixed-width values. | Useful for values with varying lengths. |

In SQL Server, VARCHAR(n) specifies a byte limit, not a universal character count. Consider NVARCHAR for Unicode text requirements.

### 24. What is the difference between SQL and MySQL?

SQL is a query language standard and family of dialects. MySQL is a relational database management system that uses SQL. SQL Server, PostgreSQL, Oracle Database and MySQL all support SQL but have different syntax, functions and behaviours.

### 25. What is auto-increment in SQL Server?

SQL Server uses the IDENTITY property to generate sequential numeric values for new rows. It is not the same syntax as MySQL AUTO_INCREMENT.

~~~sql
CREATE TABLE dbo.Products
(
    ProductID int IDENTITY(1, 1) PRIMARY KEY,
    ProductName nvarchar(100) NOT NULL
);

INSERT INTO dbo.Products(ProductName)
VALUES (N'Desk');
~~~

IDENTITY values are not guaranteed to be gap-free; rollbacks, failures and cached identity allocation can produce gaps.

---

# Intermediate Level

### 26. What is a subquery?

A subquery is a query nested inside another SQL statement. It can return a scalar value, a set of values or a table expression, depending on its position and query.

~~~sql
SELECT EmployeeID, FirstName, Salary
FROM dbo.Employees
WHERE Salary > (SELECT AVG(Salary) FROM dbo.Employees);
~~~

### 27. What is a nested query?

Nested query is another name commonly used for a query placed inside an outer query. It is effectively a subquery. Do not assume the database must physically execute the inner query first; the optimizer can transform the logical query into a different execution plan.

### 28. What is a correlated subquery?

A correlated subquery references a column from the outer query. It is logically evaluated in the context of each outer row, but the optimizer may transform it into a join or another plan.

~~~sql
SELECT e.EmployeeID, e.FirstName, e.Salary
FROM dbo.Employees AS e
WHERE e.Salary >
(
    SELECT AVG(e2.Salary)
    FROM dbo.Employees AS e2
    WHERE e2.DepartmentID = e.DepartmentID
);
~~~

### 29. What is GROUP BY?

GROUP BY groups rows that share the same values in the grouping columns. It is commonly used with aggregate functions such as COUNT, SUM, AVG, MIN and MAX.

~~~sql
SELECT DepartmentID, COUNT(*) AS EmployeeCount
FROM dbo.Employees
GROUP BY DepartmentID;
~~~

### 30. What is the difference between GROUP BY and ORDER BY?

GROUP BY forms groups for aggregate calculations. ORDER BY sorts the final result set. A query can use both: GROUP BY to calculate summaries and ORDER BY to sort those summaries.

### 31. What is the use of LIMIT in SQL Server?

SQL Server does not use LIMIT. Use TOP for a simple row limit, or OFFSET … FETCH for paging. Always provide a deterministic ORDER BY when the selected rows matter.

~~~sql
SELECT TOP (5) EmployeeID, FirstName, Salary
FROM dbo.Employees
ORDER BY Salary DESC, EmployeeID;
~~~

Paging example:

~~~sql
SELECT EmployeeID, FirstName
FROM dbo.Employees
ORDER BY EmployeeID
OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY;
~~~

### 32. How do you find the second-highest salary?

If "second highest" means the second distinct salary:

~~~sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM dbo.Employees
WHERE Salary < (SELECT MAX(Salary) FROM dbo.Employees);
~~~

A ranking alternative is DENSE_RANK() over Salary DESC and then selecting rank 2. Clarify whether the interviewer wants the second distinct salary or the second employee row.

### 33. How do you find duplicate records?

Group by the column(s) that define a duplicate and filter groups with more than one row.

~~~sql
SELECT Email, COUNT(*) AS DuplicateCount
FROM dbo.Employees
WHERE Email IS NOT NULL
GROUP BY Email
HAVING COUNT(*) > 1;
~~~

For full-row duplicates, explicitly list the relevant business columns. Do not assume that one column alone defines a duplicate.

### 34. What is a CTE?

A Common Table Expression (CTE) is a named query expression introduced with WITH and available to one following statement. It improves readability and supports recursive queries. A CTE is not automatically materialized as a physical temporary table.

~~~sql
WITH ITEmployees AS
(
    SELECT EmployeeID, FirstName, Salary
    FROM dbo.Employees
    WHERE DepartmentID = 10
)
SELECT *
FROM ITEmployees
WHERE Salary > 50000;
~~~

### 35. What is a temporary table?

A SQL Server temporary table is created in tempdb and can store intermediate rows for reuse within its supported scope.

- #LocalTemp is scoped to the creating session (and applicable nested scopes).
- ##GlobalTemp can be visible to other sessions and is removed according to SQL Server's global-temp-table lifetime rules.

~~~sql
CREATE TABLE #HighEarners
(
    EmployeeID int PRIMARY KEY,
    Salary decimal(12, 2)
);

INSERT INTO #HighEarners(EmployeeID, Salary)
SELECT EmployeeID, Salary
FROM dbo.Employees
WHERE Salary > 80000;

SELECT * FROM #HighEarners;
DROP TABLE #HighEarners;
~~~

### 36. What is a window function?

A window function calculates a value across related rows while keeping the individual rows in the result. It uses the OVER clause and can define partitions, ordering and a frame.

~~~sql
SELECT
    EmployeeID,
    DepartmentID,
    Salary,
    AVG(Salary) OVER (PARTITION BY DepartmentID) AS DepartmentAverage
FROM dbo.Employees;
~~~

### 37. What is the difference between ROW_NUMBER(), RANK() and DENSE_RANK()?

| Function | Ties | Example ranks for values 100, 100, 90 |
|---|---|---|
| ROW_NUMBER() | Gives every row a unique sequence number. | 1, 2, 3 (tie order needs a tiebreaker for determinism). |
| RANK() | Tied rows share rank; later ranks have gaps. | 1, 1, 3 |
| DENSE_RANK() | Tied rows share rank; no gaps. | 1, 1, 2 |

~~~sql
SELECT
    EmployeeID,
    Salary,
    ROW_NUMBER() OVER (ORDER BY Salary DESC, EmployeeID) AS RowNum,
    RANK() OVER (ORDER BY Salary DESC) AS SalaryRank,
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseSalaryRank
FROM dbo.Employees;
~~~

### 38. What is a CASE statement?

CASE adds conditional expression logic to a query. It returns the result for the first matching WHEN condition.

~~~sql
SELECT
    FirstName,
    Salary,
    CASE
        WHEN Salary >= 100000 THEN N'High'
        WHEN Salary >= 50000 THEN N'Medium'
        ELSE N'Entry'
    END AS SalaryBand
FROM dbo.Employees;
~~~

### 39. What is COALESCE?

COALESCE returns the first non-NULL expression from its argument list. SQL Server chooses the result type using data-type precedence rules.

~~~sql
SELECT COALESCE(Email, N'No email') AS EmailAddress
FROM dbo.Employees;
~~~

### 40. What is NVL in SQL?

NVL is an Oracle function that replaces NULL with a specified value. SQL Server does not provide NVL. Use ISNULL(expression, replacement) or COALESCE(expression, replacement).

~~~sql
SELECT ISNULL(Email, N'No email') AS EmailAddress
FROM dbo.Employees;

SELECT COALESCE(Email, N'No email') AS EmailAddress
FROM dbo.Employees;
~~~

ISNULL uses the data type of its first argument; COALESCE follows CASE type-precedence rules and supports more than two arguments. Choose deliberately when types or lengths differ.

### 41. What is indexing?

An index is a data structure that helps SQL Server locate rows without scanning an entire table in some cases. Indexes can help filters, joins and ordering, but cost storage and additional write work. Good indexes depend on actual query patterns and execution plans.

~~~sql
CREATE INDEX IX_Employees_DepartmentID_Salary
ON dbo.Employees(DepartmentID, Salary);
~~~

### 42. What is a clustered index?

A clustered rowstore index stores the table's data rows at the leaf level of the index and organizes the rows by the clustered key. A table can have at most one clustered index. A table without one is a heap.

### 43. What is a nonclustered index?

A nonclustered index is a separate B-tree structure containing index keys and row locators. It provides an additional access path to the data. It can include non-key columns to cover a query.

~~~sql
CREATE NONCLUSTERED INDEX IX_Employees_Email
ON dbo.Employees(Email)
INCLUDE (FirstName, LastName);
~~~

### 44. What is the difference between clustered and nonclustered indexes?

A clustered index organizes the table's rowstore data by the clustered key and has the data rows at its leaf level. A nonclustered index is a separate B-tree with key values and row locators. One table can have at most one clustered index and multiple nonclustered indexes.

### 45. What is a view?

A view is a saved SELECT definition that can be queried like a table. A standard view normally stores the query definition, not a separate copy of the result rows. SQL Server also supports indexed views, which have additional requirements and persist their index data.

~~~sql
CREATE VIEW dbo.vw_EmployeeDepartments
AS
SELECT e.EmployeeID, e.FirstName, d.DepartmentName
FROM dbo.Employees AS e
LEFT JOIN dbo.Departments AS d
    ON d.DepartmentID = e.DepartmentID;
~~~

### 46. What is the difference between a view and a table?

A table stores rows as database data. A standard view stores a query definition and presents its result as a virtual table. An indexed view is a special case that stores an indexed result under specific SQL Server rules.

### 47. What is a stored procedure?

A stored procedure is a named database routine that can accept parameters and execute one or more SQL statements. It can contain control flow, handle transactions and return result sets or output parameters.

~~~sql
CREATE OR ALTER PROCEDURE dbo.GetEmployeesByDepartment
    @DepartmentID int
AS
BEGIN
    SET NOCOUNT ON;

    SELECT EmployeeID, FirstName, Salary
    FROM dbo.Employees
    WHERE DepartmentID = @DepartmentID;
END;
~~~

### 48. What is the difference between a function and a stored procedure?

| Function | Stored procedure |
|---|---|
| Returns a scalar value or table. | Can return result sets, output parameters and an integer return code. |
| Can be used in expressions or FROM, depending on function type. | Executed with EXEC; not used as a scalar expression. |
| SQL Server UDFs have restrictions on side effects and allowed statements. | Can perform DML and broader workflow operations, subject to permissions and transaction rules. |
| Useful for reusable calculations or table expressions. | Useful for application workflows and database operations. |

The exact rules differ by function type (scalar, inline table-valued, multi-statement table-valued) and SQL Server version.

### 49. What is a trigger?

A trigger is code that SQL Server executes automatically in response to configured events, such as INSERT, UPDATE or DELETE on a table/view. SQL Server DML triggers are statement-level, so they must handle multiple rows using the inserted and deleted logical tables; they should not assume a single-row operation.

~~~sql
CREATE OR ALTER TRIGGER dbo.trg_Employees_Audit
ON dbo.Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO dbo.EmployeeAudit(EmployeeID, ChangedAt)
    SELECT i.EmployeeID, SYSUTCDATETIME()
    FROM inserted AS i;
END;
~~~

### 50. What is a cursor?

A cursor processes a result set row by row. It can be useful when an operation cannot reasonably be expressed as a set-based query, but it often has more overhead and is harder to scale. Prefer set-based statements when possible.

---

# Advanced Level

### 51. What are ACID properties?

ACID means Atomicity, Consistency, Isolation and Durability. Together, these properties describe the transaction guarantees expected from a relational database.

### 52. What is a transaction?

A transaction is a logical unit of work that is committed as a whole or rolled back. In SQL Server, explicit transactions are commonly started with BEGIN TRANSACTION and completed with COMMIT or ROLLBACK.

### 53. What is the difference between COMMIT and ROLLBACK?

COMMIT completes the transaction and makes its changes durable. ROLLBACK undoes uncommitted work (or can roll back to a savepoint). After a successful commit, a normal rollback cannot undo that completed transaction.

### 54. What is a savepoint?

A savepoint marks a position inside an active transaction. SQL Server uses SAVE TRANSACTION name and ROLLBACK TRANSACTION name to undo work after that point while keeping the outer transaction active. A savepoint is not a separately committed transaction.

~~~sql
BEGIN TRANSACTION;

UPDATE dbo.Accounts
SET Balance = Balance - 100
WHERE AccountID = 1;

SAVE TRANSACTION AfterDebit;

UPDATE dbo.Accounts
SET Balance = Balance + 100
WHERE AccountID = 2;

ROLLBACK TRANSACTION AfterDebit;
COMMIT TRANSACTION;
~~~

### 55. What is the difference between IN and EXISTS?

IN compares a value with a list or subquery result. EXISTS tests whether the subquery returns at least one row. The optimizer may produce similar plans for equivalent forms; neither is universally faster. Be especially careful with NULL values when using NOT IN; NOT EXISTS is often a safer anti-semi-join pattern.

~~~sql
SELECT e.EmployeeID, e.FirstName
FROM dbo.Employees AS e
WHERE EXISTS
(
    SELECT 1
    FROM dbo.Departments AS d
    WHERE d.DepartmentID = e.DepartmentID
);
~~~

### 56. What is the difference between DELETE and TRUNCATE?

DELETE removes rows and supports a WHERE predicate. TRUNCATE TABLE removes all rows (or specified partitions where supported), does not accept WHERE, resets identity to its seed, and can be rolled back inside a SQL Server transaction. See Question 10 for the comparison with DROP as well.

### 57. What is index fragmentation?

Index fragmentation describes how index pages are arranged and how much free space exists within them. It can affect scan efficiency and storage, but fragmentation alone does not prove an index needs maintenance. Assess page count, workload, page density and actual performance before choosing REORGANIZE or REBUILD.

SQL Server exposes index physical statistics through sys.dm_db_index_physical_stats.

### 58. What is the difference between RANK() and DENSE_RANK()?

Both assign the same rank to tied values. RANK leaves gaps after ties (1, 1, 3); DENSE_RANK does not (1, 1, 2). See Question 37 for the three-function comparison including ROW_NUMBER().

### 59. How do you fetch common records from two tables?

Use an INNER JOIN when you need related columns from both tables. INTERSECT is useful when you want the distinct rows common to two compatible SELECT results.

~~~sql
SELECT EmployeeID
FROM dbo.CurrentEmployees
INTERSECT
SELECT EmployeeID
FROM dbo.FormerEmployees;
~~~

INTERSECT removes duplicates. Use EXISTS or an appropriate join if multiplicity or other columns matter.

### 60. What is the difference between UNION and JOIN?

UNION stacks compatible result rows vertically. JOIN combines columns horizontally by matching rows according to a join condition. UNION requires the SELECT lists to have the same number of compatible columns; JOIN inputs need not have identical column counts.

### 61. What is a PIVOT in SQL Server?

PIVOT rotates row values into columns and applies an aggregate to the values. It is commonly used for cross-tab reporting.

~~~sql
SELECT DepartmentID, [2024], [2025]
FROM
(
    SELECT DepartmentID, YEAR(JoiningDate) AS JoinYear, EmployeeID
    FROM dbo.Employees
) AS src
PIVOT
(
    COUNT(EmployeeID)
    FOR JoinYear IN ([2024], [2025])
) AS p;
~~~

A dynamic pivot requires dynamic SQL when the output columns are not known in advance.

### 62. What is case sensitivity in SQL Server?

Case sensitivity is controlled by collation. A case-insensitive collation treats values such as 'abc' and 'ABC' as equal for comparisons; a case-sensitive collation distinguishes them.

~~~sql
SELECT *
FROM dbo.Employees
WHERE FirstName COLLATE Latin1_General_100_CS_AS = N'Vinay';
~~~

The collation used in a query should be compatible with the database/column design and indexing requirements.

### 63. How do you find the Nth-highest salary?

First clarify whether Nth highest means a distinct salary level or a physical employee row. For the Nth distinct salary, use DENSE_RANK.

~~~sql
DECLARE @N int = 3;

WITH SalaryRanks AS
(
    SELECT Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS SalaryRank
    FROM dbo.Employees
    WHERE Salary IS NOT NULL
)
SELECT DISTINCT Salary
FROM SalaryRanks
WHERE SalaryRank = @N;
~~~

For employee rows, include EmployeeID and decide how ties should be handled.

### 64. How do you get the first three maximum salaries?

For the top three distinct salary values:

~~~sql
SELECT DISTINCT TOP (3) Salary
FROM dbo.Employees
WHERE Salary IS NOT NULL
ORDER BY Salary DESC;
~~~

To return all employees tied at the third-highest salary, use DENSE_RANK() and filter rank <= 3, or use an appropriate TOP WITH TIES pattern. Clarify whether "three salaries" means three distinct values or three employee rows.

### 65. What is the difference between DROP, DELETE and TRUNCATE?

This repeats Question 10. DELETE removes rows, TRUNCATE removes all rows while preserving the table, and DROP removes the table object. In SQL Server, DELETE and TRUNCATE can be rolled back when executed inside a transaction; TRUNCATE is not inherently irreversible.

### 66. How do you calculate age from a date of birth?

DATEDIFF(YEAR, DOB, today) counts year boundaries, so subtract one when the birthday has not occurred yet this year.

~~~sql
DECLARE @Today date = CONVERT(date, GETDATE());

SELECT
    EmployeeID,
    DATEDIFF(YEAR, DateOfBirth, @Today)
      - CASE
          WHEN DATEADD(YEAR, DATEDIFF(YEAR, DateOfBirth, @Today), DateOfBirth) > @Today
          THEN 1
          ELSE 0
        END AS Age
FROM dbo.People;
~~~

This is more accurate than dividing the number of elapsed days by 365.

### 67. What is a recursive query?

A recursive CTE references itself to traverse hierarchical or sequential data. It has an anchor member and a recursive member. SQL Server supports a MAXRECURSION query hint to limit recursion depth.

~~~sql
WITH EmployeeHierarchy AS
(
    SELECT EmployeeID, FirstName, ManagerID, 0 AS Level
    FROM dbo.Employees
    WHERE ManagerID IS NULL

    UNION ALL

    SELECT e.EmployeeID, e.FirstName, e.ManagerID, h.Level + 1
    FROM dbo.Employees AS e
    INNER JOIN EmployeeHierarchy AS h
        ON e.ManagerID = h.EmployeeID
)
SELECT *
FROM EmployeeHierarchy
ORDER BY Level, EmployeeID
OPTION (MAXRECURSION 100);
~~~

### 68. What is the difference between a temporary table and a CTE?

| Temporary table | CTE |
|---|---|
| Physical temporary object in tempdb. | Named query expression for one following statement. |
| Can be reused by multiple statements in scope. | Scope is one statement. |
| Can have indexes and statistics. | No user-created indexes on the CTE itself. |
| Useful for reusable intermediate results or multi-step processing. | Useful for query readability and recursion. |

A CTE is not automatically faster or always materialized. The optimizer chooses the plan. Benchmark the actual workload.

### 69. How do you find odd and even records?

For odd/even numeric IDs, use the modulo operator (%). This tests the key value, not a row's display position.

~~~sql
SELECT *
FROM dbo.Employees
WHERE EmployeeID % 2 = 0; -- even IDs

SELECT *
FROM dbo.Employees
WHERE EmployeeID % 2 = 1; -- odd IDs
~~~

For alternate rows by sorted position, calculate ROW_NUMBER() with a deterministic ORDER BY and filter by ROW_NUMBER() % 2.

### 70. What is JSON in SQL Server?

SQL Server can parse, query and produce JSON text. It does not use a dedicated native JSON storage type in the same way as some other database engines; JSON is commonly stored in NVARCHAR columns.

Useful functions include ISJSON, JSON_VALUE, JSON_QUERY, JSON_MODIFY and OPENJSON.

~~~sql
DECLARE @json nvarchar(max) =
N'{"employee":{"name":"Ana","skills":["SQL","C#"]}}';

SELECT
    JSON_VALUE(@json, '$.employee.name') AS EmployeeName,
    JSON_QUERY(@json, '$.employee.skills') AS Skills;
~~~

### 71. What is XML in SQL Server?

SQL Server supports a native XML data type for storing and querying XML values. It provides XML methods such as query(), value(), exist(), nodes() and modify(). XML indexes can help specific XML query workloads.

### 72. How do you handle NULL values?

- Use IS NULL and IS NOT NULL to test for NULL.
- Use COALESCE or ISNULL to provide fallback values.
- Use NULLIF to return NULL when two expressions are equal.
- Do not compare NULL using = or <>; use IS NULL / IS NOT NULL.
- NULL represents unknown or missing information, so comparisons can evaluate to UNKNOWN.

~~~sql
SELECT
    EmployeeID,
    COALESCE(Email, N'Not provided') AS EmailLabel,
    NULLIF(Salary, 0) AS NonZeroSalary
FROM dbo.Employees
WHERE DepartmentID IS NOT NULL;
~~~

### 73. What is dynamic SQL?

Dynamic SQL is a SQL statement built and executed at runtime. It is useful when query structure or object names must vary. Use sp_executesql with parameters for values; do not concatenate untrusted input into executable SQL. Use QUOTENAME for dynamically supplied identifiers after validation.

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

### 74. How do you calculate a percentage in SQL?

Multiply the numerator by 100.0 and divide by the denominator. Use decimal arithmetic to avoid integer division and NULLIF to avoid divide-by-zero errors.

~~~sql
SELECT
    DepartmentID,
    CAST(
        100.0 * COUNT(*) / NULLIF(
            (SELECT COUNT(*) FROM dbo.Employees), 0
        )
        AS decimal(6, 2)
    ) AS EmployeePercentage
FROM dbo.Employees
GROUP BY DepartmentID;
~~~

### 75. How do you find employees who earn more than their manager?

Use a self join: match each employee's ManagerID to the manager's EmployeeID, then compare salaries.

~~~sql
SELECT
    e.EmployeeID,
    e.FirstName AS Employee,
    e.Salary AS EmployeeSalary,
    m.FirstName AS Manager,
    m.Salary AS ManagerSalary
FROM dbo.Employees AS e
INNER JOIN dbo.Employees AS m
    ON m.EmployeeID = e.ManagerID
WHERE e.Salary > m.Salary;
~~~

---

# Real-Time SQL Scenarios

### 76. How do you find duplicate email addresses in the Employee table?

Group by Email and retain groups with more than one row.

~~~sql
SELECT Email, COUNT(*) AS DuplicateCount
FROM dbo.Employees
WHERE Email IS NOT NULL
GROUP BY Email
HAVING COUNT(*) > 1;
~~~

### 77. How do you get the highest salary in each department?

Use GROUP BY with MAX for the salary value. To return employee details for every employee tied at that salary, use a join or DENSE_RANK.

~~~sql
SELECT DepartmentID, MAX(Salary) AS HighestSalary
FROM dbo.Employees
GROUP BY DepartmentID;
~~~

### 78. How do you find employees who joined in the last three months?

Use DATEADD against the chosen current-date/time source. For a date-only column:

~~~sql
SELECT EmployeeID, FirstName, JoiningDate
FROM dbo.Employees
WHERE JoiningDate >= DATEADD(MONTH, -3, CONVERT(date, GETDATE()))
  AND JoiningDate <= CONVERT(date, GETDATE());
~~~

For UTC datetime data, use SYSUTCDATETIME() and keep the column and comparison time zones consistent.

### 79. How do you display the first five records?

Use TOP with an ORDER BY that defines what "first" means. Without ORDER BY, the selected rows are not predictable.

~~~sql
SELECT TOP (5) EmployeeID, FirstName, JoiningDate
FROM dbo.Employees
ORDER BY EmployeeID;
~~~

### 80. How do you find the number of employees in each department?

Use COUNT and GROUP BY. To include departments with zero employees, start from Departments and LEFT JOIN Employees.

~~~sql
SELECT
    d.DepartmentID,
    d.DepartmentName,
    COUNT(e.EmployeeID) AS EmployeeCount
FROM dbo.Departments AS d
LEFT JOIN dbo.Employees AS e
    ON e.DepartmentID = d.DepartmentID
GROUP BY d.DepartmentID, d.DepartmentName;
~~~

### 81. How do you find the last three records?

"Last" needs a defined ordering column, such as an identity or creation timestamp. Select the latest three in descending order, then sort those rows ascending for presentation if required.

~~~sql
SELECT *
FROM
(
    SELECT TOP (3) EmployeeID, FirstName, JoiningDate
    FROM dbo.Employees
    ORDER BY EmployeeID DESC
) AS LatestRows
ORDER BY EmployeeID;
~~~

### 82. How do you find employees without managers?

If employees without a manager have ManagerID = NULL:

~~~sql
SELECT EmployeeID, FirstName
FROM dbo.Employees
WHERE ManagerID IS NULL;
~~~

To find rows whose ManagerID points to a manager record that does not exist, use a LEFT JOIN and filter for a missing match. These are different data-quality questions.

### 83. How do you find first names starting with 'A'?

Use LIKE with a trailing wildcard:

~~~sql
SELECT EmployeeID, FirstName
FROM dbo.Employees
WHERE FirstName LIKE N'A%';
~~~

Case sensitivity depends on the collation used for the expression/column.

### 84. How do you fetch alternate rows?

Use ROW_NUMBER() over a deterministic ordering key, then use modulo to select odd or even row positions.

~~~sql
WITH Numbered AS
(
    SELECT
        EmployeeID,
        FirstName,
        ROW_NUMBER() OVER (ORDER BY EmployeeID) AS RowNum
    FROM dbo.Employees
)
SELECT EmployeeID, FirstName
FROM Numbered
WHERE RowNum % 2 = 1; -- odd positions
~~~

Change 1 to 0 to return even positions.

### 85. How do you swap two columns in SQL Server?

For compatible columns in the same row, SQL Server evaluates the right-hand expressions from the row's original values, so a direct UPDATE can swap them:

~~~sql
UPDATE dbo.EmployeeNames
SET FirstName = LastName,
    LastName = FirstName;
~~~

Add a WHERE clause to limit which rows are changed. Check data types and lengths before swapping.

### 86. How do you display duplicate records with their count?

Group by the columns that define a duplicate and use HAVING COUNT(*) > 1.

~~~sql
SELECT FirstName, LastName, COUNT(*) AS DuplicateCount
FROM dbo.Employees
GROUP BY FirstName, LastName
HAVING COUNT(*) > 1;
~~~

### 87. How do you find the highest salary without using MAX()?

Use TOP (1) with ORDER BY Salary DESC. Use WITH TIES if all employees tied for the highest salary should be returned.

~~~sql
SELECT TOP (1) WITH TIES EmployeeID, FirstName, Salary
FROM dbo.Employees
ORDER BY Salary DESC;
~~~

### 88. How do you fetch common records from two tables without using JOIN?

Use INTERSECT for distinct common values, or EXISTS/IN for membership testing.

~~~sql
SELECT EmployeeID FROM dbo.CurrentEmployees
INTERSECT
SELECT EmployeeID FROM dbo.FormerEmployees;
~~~

INTERSECT removes duplicates. If you need other columns or duplicate multiplicity, choose a different query shape.

### 89. How do you delete duplicate records from a table?

Use ROW_NUMBER() to identify duplicates based on the agreed business key, then delete rows with a row number greater than one. Keep one deterministic survivor, such as the smallest EmployeeID. Preview the rows and run the deletion in a transaction.

~~~sql
BEGIN TRANSACTION;

WITH RankedEmployees AS
(
    SELECT
        EmployeeID,
        ROW_NUMBER() OVER
        (
            PARTITION BY Email
            ORDER BY EmployeeID
        ) AS RowNum
    FROM dbo.Employees
    WHERE Email IS NOT NULL
)
DELETE e
FROM dbo.Employees AS e
INNER JOIN RankedEmployees AS r
    ON r.EmployeeID = e.EmployeeID
WHERE r.RowNum > 1;

SELECT @@ROWCOUNT AS DeletedRows;

-- Safe demonstration default: undo the sample deletion.
ROLLBACK TRANSACTION;

-- After validating the result in a test environment, use COMMIT instead.
~~~

Never delete duplicates until the business key and survivor rule are confirmed and a backup/recovery path exists.

### 90. How do you find the department with the highest employee count?

Group employees by department, sort by count descending, and use TOP (1) WITH TIES if all departments tied for first place must be returned.

~~~sql
SELECT TOP (1) WITH TIES
    DepartmentID,
    COUNT(*) AS EmployeeCount
FROM dbo.Employees
GROUP BY DepartmentID
ORDER BY COUNT(*) DESC;
~~~

---

# Optimization Techniques

### 91. How do you optimize SQL queries?

Start with evidence from the actual execution plan and workload metrics. Common practices include:

1. Select only the columns needed instead of SELECT *.
2. Create indexes that support real filter, join and order patterns.
3. Keep predicates SARGable where possible; avoid wrapping indexed columns in functions when a range predicate can express the same condition.
4. Use joins, EXISTS, subqueries and aggregation based on the logical requirement and measured execution plan, not blanket rules.
5. Filter early when it is logically correct.
6. Return only the required rows, using TOP or OFFSET/FETCH with ORDER BY.
7. Keep transactions short and avoid unnecessary locks.
8. Maintain current statistics and inspect index design.
9. Measure logical reads, CPU and elapsed time before and after changes.

### 92. What is a query execution plan?

An execution plan shows how SQL Server intends to retrieve or modify data. It exposes operators such as scans, seeks, joins, sorts and aggregates, plus estimated or actual row counts and costs.

Use the actual execution plan in SQL Server Management Studio to compare estimates with what happened. SET SHOWPLAN_XML returns an estimated plan without executing the statements in the batch; SET STATISTICS XML returns runtime plan information when the statement executes.

### 93. How do you improve query performance?

Use a repeatable process:
- Capture baseline duration, CPU and logical reads.
- Inspect the actual plan for expensive operators, scans, lookups, spills and row-estimate errors.
- Check indexes, statistics, parameter sensitivity and predicate selectivity.
- Rewrite only when the new query is logically equivalent.
- Test representative data volumes and concurrency.
- Compare before/after metrics and check write overhead from new indexes.

Do not assume that INNER JOIN is always faster than OUTER JOIN, EXISTS is always faster than IN, or a CTE is always faster than a temp table. Correctness and plan evidence decide.

### 94. What is indexing?

Indexing creates additional data structures that allow SQL Server to find rows efficiently. Clustered and nonclustered indexes are the main rowstore index types. Indexes can improve reads, but they use storage and add maintenance cost to inserts, updates and deletes. Design indexes around actual workloads and validate them.

### 95. What is table partitioning?

Partitioning divides a large table or index into partitions based on a partition function and scheme. In SQL Server, partitioning is typically range-based using a partitioning column and boundary values. It can help data management, sliding-window operations and partition elimination when queries filter on the partitioning key.

Partitioning does not automatically make every query faster. Choose it for a specific scale, manageability or maintenance requirement and measure the result.

### 96. How do you reduce deadlocks?

A deadlock occurs when transactions each hold resources that the other needs, creating a cycle. SQL Server selects a victim and rolls back that transaction.

Ways to reduce deadlocks:
1. Access shared tables/rows in a consistent order.
2. Keep transactions short and avoid user interaction while a transaction is open.
3. Add appropriate indexes to reduce scans and lock footprints.
4. Keep update predicates selective and process batches where appropriate.
5. Review deadlock graphs and use retry logic for error 1205 where safe.
6. Consider row-versioning options such as READ_COMMITTED_SNAPSHOT when appropriate for the workload.

Do not use NOLOCK as a general deadlock fix. It can return dirty, missing, duplicated or otherwise inconsistent read results.

### 97. What is the use of EXISTS?

EXISTS returns TRUE when its subquery returns at least one row and FALSE when it returns none. It is commonly used for existence checks and semi-joins.

~~~sql
SELECT d.DepartmentID, d.DepartmentName
FROM dbo.Departments AS d
WHERE EXISTS
(
    SELECT 1
    FROM dbo.Employees AS e
    WHERE e.DepartmentID = d.DepartmentID
);
~~~

### 98. What is query optimization?

Query optimization is the process of choosing an efficient execution strategy while preserving query results. SQL Server's cost-based optimizer considers query logic, indexes, statistics, cardinality estimates and available resources to select a plan. Developers help by writing correct predicates, designing useful indexes and validating plans against real workload data.

### 99. What is the difference between a stored procedure and a function?

This repeats Question 48. A function returns a scalar or table value and follows SQL Server UDF restrictions. A stored procedure is executed with EXEC and can perform broader workflow operations, including data modifications and transaction handling.

### 100. What is the difference between OLTP and OLAP?

The supplied PDF's final question heading repeats "Query Optimization", but the comparison on that page is actually OLTP vs OLAP.

| OLTP | OLAP |
|---|---|
| Online Transaction Processing. | Online Analytical Processing. |
| Supports day-to-day business transactions. | Supports reporting, analysis and decision-making. |
| Typically many short, concurrent reads/writes. | Often fewer, longer scans and aggregations across large data sets. |
| Emphasizes transactional consistency and response time. | Emphasizes analytical throughput and query performance. |
| Examples: order entry, banking transactions and booking systems. | Examples: data warehouses, BI reporting and trend analysis. |

An operational application may feed a separate analytical store or warehouse; OLTP and OLAP systems are often complementary.

---

## Important corrections to the source PDF

- SQL Server uses TOP or OFFSET/FETCH, not MySQL LIMIT.
- SQL Server TRUNCATE TABLE can be rolled back inside an explicit transaction; it is not inherently irreversible.
- SELECT results are not guaranteed to be sorted unless ORDER BY is specified. UNION does not guarantee output order.
- Correlated subqueries are logically dependent on outer-row values, but the optimizer can transform the execution plan; do not assume literal row-by-row execution.
- EXISTS is not universally faster than IN; compare plans and consider NULL semantics, especially for NOT IN.
- NVL is an Oracle function. SQL Server alternatives are ISNULL and COALESCE, which have different type rules.
- SQL Server uses IDENTITY, not MySQL AUTO_INCREMENT.
- SQL Server's unique constraint NULL behaviour differs from broad claims that every database allows arbitrary NULLs.
- A clustered index is not automatically guaranteed for every primary key; SQL Server chooses a default only when the definition and existing indexes permit it.
- A table variable is not guaranteed to live only in memory.
- NOLOCK is not a safe general performance or deadlock fix because it permits dirty and inconsistent reads.
- A query plan and index strategy must be validated against the actual workload; no single rewrite rule is always faster.

## Official Microsoft Learn references

- [SELECT TOP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql)
- [TRUNCATE TABLE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/truncate-table-transact-sql)
- [Clustered and nonclustered indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described)
- [SET SHOWPLAN_XML (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-showplan-xml-transact-sql)
- [JSON_VALUE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/json-value-transact-sql)

## Additional questions from the uploaded C# interview material

### 101. What is the difference between CONVERT and TRY_CONVERT?
CONVERT raises a conversion error when a value cannot be converted. TRY_CONVERT returns NULL for ordinary conversion failures, allowing invalid values to be handled explicitly. TRY_CONVERT is available in SQL Server 2012 and later.

~~~sql
SELECT TRY_CONVERT(int, DurationString) AS ParsedDuration
FROM dbo.TourDetails;
~~~

### 102. What is a composite index and when would you use INCLUDE?
A composite index has more than one key column and can support queries that filter, join or sort on those columns. INCLUDE adds non-key columns at the leaf level to help cover a query without changing the index key order. Choose key order from the workload and validate with actual plans and measured reads.

~~~sql
CREATE NONCLUSTERED INDEX IX_Orders_UserId_CreatedAt
ON dbo.Orders (UserId, CreatedAt)
INCLUDE (Status, OrderTotal);
~~~
