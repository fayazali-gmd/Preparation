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

