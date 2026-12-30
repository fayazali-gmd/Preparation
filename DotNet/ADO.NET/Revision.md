# ADO.NET Revision Handbook

Quick reference for ADO.NET data access and interview questions.

## Table of Contents

- [Core Objects](#core-objects)
- [Command Methods](#command-methods)
- [Interview Questions](#interview-questions)

---

## Core Objects

| Term | Remember |
|---|---|
| ADO.NET | .NET data-access APIs for databases. |
| Connection | Connects to a database. |
| Command | Executes SQL or stored procedures. |
| DataReader | Forward-only, read-only result reader. |
| DataAdapter | Bridge between database and disconnected DataSet/DataTable. |
| DataSet | In-memory collection of tables and relationships. |
| DataTable | In-memory rows and columns. |
| Transaction | Groups commands for commit/rollback. |
| Parameter | Passes values safely to a command. |

## Command Methods

| Method | Returns / purpose |
|---|---|
| ExecuteReader | DataReader for rows. |
| ExecuteScalar | First column of first row. |
| ExecuteNonQuery | Executes command such as INSERT, UPDATE or DELETE; commonly returns affected-row count. |
| DataAdapter.Fill | Populates a DataSet or DataTable. |

## Interview Questions

1. **What is ADO.NET?**  
   A .NET data-access technology used to communicate with databases through provider objects.

2. **What is the role of SqlConnection?**  
   It manages a connection to SQL Server.

3. **What is SqlCommand?**  
   It represents a SQL statement or stored procedure to execute against a connection.

4. **What is the difference between ExecuteReader and ExecuteScalar?**  
   ExecuteReader returns rows through a DataReader; ExecuteScalar returns the first column of the first row.

5. **When do you use ExecuteNonQuery?**  
   For commands that do not return a result set, such as INSERT, UPDATE and DELETE.

6. **What is a DataReader?**  
   A forward-only, read-only reader for sequentially consuming results while the connection remains open.

7. **What is the difference between DataReader and DataSet?**  
   DataReader streams rows in a connected, forward-only manner; DataSet stores disconnected in-memory tables and relationships.

8. **What is a DataAdapter?**  
   It bridges a data source and disconnected DataSet/DataTable structures, including filling them with data.

9. **How do you prevent SQL injection in ADO.NET?**  
   Use typed SQL parameters rather than concatenating user input into SQL statements.

10. **What is a database transaction?**  
    A group of commands treated as one unit. Commit finalizes it; rollback cancels uncommitted changes.

11. **Why should connections and commands be disposed?**  
    To release resources reliably and return pooled connections when the connection is closed/disposed.

12. **What does parameterization protect against?**  
    It prevents user values from being interpreted as executable SQL and correctly handles typed values.

