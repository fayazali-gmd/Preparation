# SQL Server Practice Queries

Only additional practical patterns from the latest interview notes are included here. Core topics already explained in Learning.md and Revision.md are not repeated as separate theory sections.

## 1. Search using LIKE wildcards

```sql
-- Starts with A
SELECT FirstName
FROM dbo.Employees
WHERE FirstName LIKE N'A%';

-- Exactly one character followed by 'an'
SELECT FirstName
FROM dbo.Employees
WHERE FirstName LIKE N'_an';

-- Contains 'son'
SELECT FirstName
FROM dbo.Employees
WHERE FirstName LIKE N'%son%';
```

**Logic:** % matches zero or more characters; _ matches exactly one character.

## 2. Filter an inclusive date period safely

```sql
DECLARE @StartDate date = '20260101';
DECLARE @NextMonth date = '20260201';

SELECT SaleID, SaleDate, Amount
FROM dbo.Sales
WHERE SaleDate >= @StartDate
  AND SaleDate < @NextMonth;
```

**Logic:** This half-open range includes every time on January 31 when SaleDate is datetime/datetime2.

## 3. Use common string functions

```sql
SELECT
    EmployeeID,
    TRIM(FirstName) AS CleanName,
    UPPER(FirstName) AS UpperName,
    LOWER(LastName) AS LowerName,
    SUBSTRING(FirstName, 1, 3) AS FirstThreeCharacters,
    REPLACE(LastName, N'-', N' ') AS NormalizedLastName,
    LEN(FirstName) AS CharacterCount,
    DATALENGTH(FirstName) AS BytesUsed
FROM dbo.Employees;
```

**Logic:** These functions clean, extract, transform and measure string values. LEN excludes trailing spaces; DATALENGTH returns bytes.

## 4. Count rows conditionally with CASE

```sql
SELECT
    DepartmentID,
    COUNT(*) AS TotalEmployees,
    SUM(CASE WHEN Salary >= 50000 THEN 1 ELSE 0 END) AS EmployeesAboveThreshold
FROM dbo.Employees
GROUP BY DepartmentID;
```

**Logic:** CASE returns 1 for matching rows and 0 otherwise; SUM counts the matches per department.

## 5. Use window aggregates and NTILE

```sql
SELECT
    EmployeeID,
    JobTitle,
    Salary,
    COUNT(*) OVER (PARTITION BY JobTitle) AS EmployeesInRole,
    AVG(Salary) OVER (PARTITION BY JobTitle) AS AverageSalaryInRole,
    NTILE(4) OVER (ORDER BY Salary DESC, EmployeeID) AS SalaryQuartile
FROM dbo.Employees;
```

**Logic:** Window aggregates retain individual employee rows. NTILE(4) assigns ordered rows to four buckets of approximately equal size; equal salaries may be split across buckets.

## 6. Find employees and their managers with a self join

```sql
SELECT
    e.EmployeeID,
    e.FirstName AS EmployeeName,
    m.FirstName AS ManagerName
FROM dbo.Employees AS e
LEFT JOIN dbo.Employees AS m
    ON m.EmployeeID = e.ManagerID;
```

**Logic:** The same table is referenced twice with different aliases. LEFT JOIN keeps employees without a manager.

## 7. Preview duplicate rows before deleting

```sql
WITH Ranked AS
(
    SELECT
        EmployeeID,
        Email,
        ROW_NUMBER() OVER
        (
            PARTITION BY Email
            ORDER BY EmployeeID
        ) AS RowNum
    FROM dbo.Employees
    WHERE Email IS NOT NULL
)
SELECT *
FROM Ranked
WHERE RowNum > 1;
```

**Logic:** The lowest EmployeeID is retained for each email; rows with RowNum greater than 1 are candidates for removal. Confirm the business key and survivor rule before running a DELETE.

