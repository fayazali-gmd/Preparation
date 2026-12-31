# LINQ Practice Programs

## 1. Find employees with the Nth highest distinct salary

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Salary { get; set; }
}

var employees = new List<Employee>
{
    new() { Id = 1, Name = "Alice", Salary = 50000 },
    new() { Id = 2, Name = "Bob", Salary = 60000 },
    new() { Id = 3, Name = "Charlie", Salary = 70000 },
    new() { Id = 4, Name = "David", Salary = 60000 },
    new() { Id = 5, Name = "Eve", Salary = 80000 },
    new() { Id = 6, Name = "Bob", Salary = 60000 }
};

int n = 3;

var result = employees
    .GroupBy(e => e.Salary)
    .OrderByDescending(g => g.Key)
    .Skip(n - 1)
    .Take(1)
    .SelectMany(g => g)
    .ToList();

foreach (var employee in result)
    Console.WriteLine($"Id: {employee.Id}, Name: {employee.Name}, Salary: {employee.Salary}");
```

**Output**
```text
Id: 2, Name: Bob, Salary: 60000
Id: 4, Name: David, Salary: 60000
Id: 6, Name: Bob, Salary: 60000
```

**Logic:** Distinct salary ranks are 80000 (1st), 70000 (2nd), 60000 (3rd). All employees tied at 60000 are returned.

## 2. Deferred execution with Where and Select

```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5 };
var query = numbers.Where(x => x % 2 == 0).Select(x => x * x);

numbers.Add(6);

Console.WriteLine(string.Join(",", query));
```

**Output:** `4,16,36`

**Logic:** Where and Select are deferred. The list is enumerated after 6 is added, so 6 is also filtered and squared.

To materialize immediately:

```csharp
var snapshot = numbers.Where(x => x % 2 == 0).Select(x => x * x).ToList();
```

The snapshot no longer changes when the source list is modified later.

## 3. IEnumerable, IQueryable and List — quick demonstration

```csharp
IEnumerable<int> enumerable = numbers.Where(x => x > 2);
IQueryable<int> queryable = numbers.AsQueryable().Where(x => x > 2);
List<int> materialized = numbers.Where(x => x > 2).ToList();
```

- IEnumerable: LINQ-to-Objects operators run in .NET during enumeration; the source may itself be lazy or already materialized.
- IQueryable: builds provider-backed expression queries; a provider may translate supported operations (for example, EF Core to SQL).
- List: a materialized in-memory collection.

**Important:** IEnumerable does not inherently fetch an entire dataset before filtering. Behaviour depends on the underlying source and operator pipeline.
