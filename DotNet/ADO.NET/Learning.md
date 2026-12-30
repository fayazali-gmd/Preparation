# ADO.NET Learning Handbook

Core ADO.NET data-access concepts from the supplied notes, with practical SQL Server examples.

## Table of Contents

- [ADO.NET Overview](#adonet-overview)
- [Core Objects](#core-objects)
- [Executing Commands](#executing-commands)
- [Reading Results](#reading-results)
- [Disconnected Data Access](#disconnected-data-access)
- [Parameters and SQL Injection](#parameters-and-sql-injection)
- [Transactions](#transactions)

---

## ADO.NET Overview

**ADO.NET** is the .NET data-access technology for communicating with databases such as SQL Server, Oracle and other systems through database providers.

It provides objects for:
- Opening database connections.
- Executing SQL statements and stored procedures.
- Reading returned rows.
- Working with disconnected in-memory data.
- Managing transactions and parameters.

## Core Objects

| Object | Purpose |
|---|---|
| Connection | Opens and manages a connection to a database. |
| Command | Executes SQL statements or stored procedures. |
| DataReader | Reads results forward-only and read-only. |
| DataAdapter | Bridges a database and a disconnected DataSet/DataTable. |
| DataSet | In-memory container for multiple tables and relationships. |
| DataTable | In-memory representation of a table of rows and columns. |
| Transaction | Groups commands so they commit or roll back together. |

SQL Server provider types commonly include SqlConnection, SqlCommand, SqlDataReader and SqlDataAdapter.

## Executing Commands

### Connection and command

    await using var connection =
        new SqlConnection(connectionString);

    await connection.OpenAsync();

    await using var command =
        new SqlCommand(
            "SELECT Id, Name FROM Products WHERE Id = @id",
            connection);

    command.Parameters.Add("@id", SqlDbType.Int).Value = 10;

Open connections late and dispose them promptly. ADO.NET connection pooling allows applications to reuse underlying connections efficiently.

### ExecuteReader

Use ExecuteReader when a query returns rows.

    await using var reader = await command.ExecuteReaderAsync();

    while (await reader.ReadAsync())
    {
        int id = reader.GetInt32(0);
        string name = reader.GetString(1);
        Console.WriteLine($"{id}: {name}");
    }

DataReader is forward-only and read-only, making it efficient for sequential result processing.

### ExecuteScalar

Use ExecuteScalar when you need the first column of the first row, commonly for a single aggregate or identifier.

    await using var command =
        new SqlCommand(
            "SELECT COUNT(*) FROM Products",
            connection);

    int count = Convert.ToInt32(
        await command.ExecuteScalarAsync());

### ExecuteNonQuery

Use ExecuteNonQuery for commands that do not return a result set, such as INSERT, UPDATE and DELETE.

    await using var command =
        new SqlCommand(
            "UPDATE Products SET Name = @name WHERE Id = @id",
            connection);

    command.Parameters.Add("@name", SqlDbType.NVarChar, 100).Value = "Desk";
    command.Parameters.Add("@id", SqlDbType.Int).Value = 10;

    int rowsAffected = await command.ExecuteNonQueryAsync();

For many SQL commands, the returned integer represents affected rows; some command types return different counts.

## Reading Results

### DataReader

- Connected access pattern: the reader uses an open connection while results are being consumed.
- Forward-only: moves from one row to the next.
- Read-only: does not provide an editable in-memory table.
- Suitable for efficient sequential processing.

### DataAdapter, DataSet and DataTable

DataAdapter can fill disconnected in-memory structures.

    using var adapter = new SqlDataAdapter(
        "SELECT Id, Name FROM Products",
        connection);

    var table = new DataTable();
    adapter.Fill(table);

A DataSet can hold multiple DataTables and relations. A DataTable represents one in-memory table.

The disconnected model can be useful when data must be manipulated after the database connection is no longer needed, but it can use more memory than streaming rows with a DataReader.

## Parameters and SQL Injection

Always pass user values as SQL parameters instead of concatenating them into SQL strings.

Unsafe pattern:

    string sql = "SELECT * FROM Users WHERE Name = '" + userInput + "'";

Safe parameterized pattern:

    await using var command = new SqlCommand(
        "SELECT Id, Name FROM Users WHERE Name = @name",
        connection);

    command.Parameters.Add("@name", SqlDbType.NVarChar, 100).Value = userInput;

Parameterized commands help prevent SQL injection and handle values correctly. Parameters represent values, not arbitrary table or column names; dynamic identifiers need safe allow-list validation and correct quoting.

## Transactions

A transaction groups related database commands into a single unit of work. Commit makes the changes permanent; rollback undoes the uncommitted transaction.

    await using var connection = new SqlConnection(connectionString);
    await connection.OpenAsync();

    await using var transaction =
        await connection.BeginTransactionAsync();

    try
    {
        await using var command = new SqlCommand(
            "UPDATE Accounts SET Balance = Balance - @amount WHERE Id = @id",
            connection,
            (SqlTransaction)transaction);

        command.Parameters.Add("@amount", SqlDbType.Decimal).Value = 100m;
        command.Parameters.Add("@id", SqlDbType.Int).Value = 1;
        await command.ExecuteNonQueryAsync();

        await transaction.CommitAsync();
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }

Keep transactions as short as practical and handle failures with rollback.

## Quick Reference

| Method | Use |
|---|---|
| Open / OpenAsync | Opens database connection. |
| ExecuteReader | Returns a reader for rows. |
| ExecuteScalar | Returns first column of first row. |
| ExecuteNonQuery | Executes a command such as INSERT/UPDATE/DELETE. |
| DataAdapter.Fill | Loads results into DataSet or DataTable. |
| Commit | Completes transaction successfully. |
| Rollback | Reverses uncommitted work. |

