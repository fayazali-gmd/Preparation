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



## 8. Latest related row per customer with OUTER APPLY

```sql
SELECT
    c.CustomerID,
    c.CustomerName,
    recent.OrderID,
    recent.OrderDate
FROM dbo.Customers AS c
OUTER APPLY
(
    SELECT TOP (1) o.OrderID, o.OrderDate
    FROM dbo.Orders AS o
    WHERE o.CustomerID = c.CustomerID
    ORDER BY o.OrderDate DESC, o.OrderID DESC
) AS recent;
```

**Logic:** OUTER APPLY evaluates the correlated TOP (1) query per customer and keeps customers without orders. Use CROSS APPLY if customers without matching orders should be excluded.

## 9. Running total and three-row moving average

```sql
SELECT
    EmployeeID,
    Salary,
    SUM(Salary) OVER
    (
        ORDER BY EmployeeID
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS RunningTotal,
    AVG(Salary) OVER
    (
        ORDER BY EmployeeID
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS MovingAverage
FROM dbo.Employees;
```

**Logic:** RunningTotal accumulates from the first row. MovingAverage uses the current and up to two preceding rows. Include a unique tie-breaker in the ordering column(s).

## 10. Compare current salary with previous and next rows

```sql
SELECT
    EmployeeID,
    Salary,
    LAG(Salary) OVER (ORDER BY EmployeeID) AS PreviousSalary,
    Salary - LAG(Salary) OVER (ORDER BY EmployeeID) AS DifferenceFromPrevious,
    LEAD(Salary) OVER (ORDER BY EmployeeID) AS NextSalary
FROM dbo.Employees;
```

**Logic:** LAG and LEAD access adjacent values in the chosen ordering without a self join.

## 11. Calculate the median salary

```sql
SELECT DISTINCT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY Salary)
        OVER () AS MedianSalary
FROM dbo.Employees;
```

**Logic:** PERCENTILE_CONT calculates the continuous 50th percentile and can interpolate between values. Use PERCENTILE_DISC for an observed salary value.

## 12. Find consecutive daily login streaks

```sql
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
        DATEADD(DAY,
            -ROW_NUMBER() OVER (PARTITION BY UserID ORDER BY LoginDate),
            LoginDate) AS IslandKey
    FROM LoginDays
)
SELECT
    UserID,
    MIN(LoginDate) AS StreakStart,
    MAX(LoginDate) AS StreakEnd,
    COUNT(*) AS ConsecutiveDays
FROM Numbered
GROUP BY UserID, IslandKey;
```

**Logic:** Consecutive dates share the same date-minus-row-number key. DISTINCT ensures multiple logins on one day count only once.

## 13. Find overlapping booking intervals

```sql
SELECT
    a.BookingID AS Booking1,
    b.BookingID AS Booking2
FROM dbo.Bookings AS a
JOIN dbo.Bookings AS b
    ON a.BookingID < b.BookingID
   AND a.StartDate <= b.EndDate
   AND b.StartDate <= a.EndDate;
```

**Logic:** The two conditions detect overlap for closed intervals. BookingID < prevents duplicate reversed pairs. If end dates are exclusive, use strict less-than comparisons.

## 14. Optimistic concurrency with rowversion

```sql
UPDATE dbo.Products
SET Price = @NewPrice
WHERE ProductID = @ProductID
  AND VersionToken = @OriginalVersionToken;

IF @@ROWCOUNT = 0
    THROW 50001, 'The product was changed by another user.', 1;
```

**Logic:** The update succeeds only if the row still has the version originally read. Define VersionToken as a rowversion column. Zero affected rows indicates a conflict or missing row.

## 15. Transaction error handling with XACT_STATE

```sql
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
```

**Logic:** XACT_STATE identifies whether a transaction exists and whether it can be committed. THROW re-raises the original error after rollback.


## 16. Find the Nth highest distinct salary using OFFSET/FETCH

**Sample data:**

| Salary |
|---:|
| 90000 |
| 80000 |
| 80000 |
| 70000 |
| 60000 |

```sql
DECLARE @N int = 3;

SELECT DISTINCT Salary
FROM dbo.EMT
WHERE Salary IS NOT NULL
ORDER BY Salary DESC
OFFSET (@N - 1) ROWS
FETCH NEXT 1 ROW ONLY;
```

**Output:**

```text
70000
```

**Logic:** DISTINCT removes duplicate salary values. DESC sorts the unique salaries highest first. OFFSET skips N-1 values and FETCH returns the next one.

**Note:** Validate that `@N >= 1`; no row is returned when fewer than N distinct non-NULL salaries exist. Replace `dbo.EMT` with your actual table name.


## 17. Get the latest record for each employee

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

**Logic:** Rank rows separately for each EmpId, newest first, and return only the first row. Id DESC breaks ties when CreatedDate values match.

## 18. Get all customers with their order counts

```sql
SELECT
    c.CustomerId,
    c.CustomerName,
    COUNT(o.OrderId) AS OrderCount
FROM dbo.Customers AS c
LEFT JOIN dbo.Orders AS o
    ON o.CustomerId = c.CustomerId
GROUP BY c.CustomerId, c.CustomerName
ORDER BY c.CustomerId;
```

**Example output:**

```text
CustomerId  CustomerName  OrderCount
1           Asha          2
2           Ravi          0
3           Sara          1
```

**Logic:** LEFT JOIN keeps customers with no orders. COUNT(o.OrderId) returns zero for those customers because NULL order IDs are not counted.
