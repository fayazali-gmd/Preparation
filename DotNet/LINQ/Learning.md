# LINQ Learning Handbook

Practical notes for LINQ in C# and .NET.

## Table of Contents

- [LINQ overview](#linq-overview)
- [IEnumerable and IQueryable](#ienumerable-and-iqueryable)
- [Projection and filtering](#projection-and-filtering)
- [Extension methods and sorting](#extension-methods-and-sorting)
- [Single-item operators](#single-item-operators)
- [Paging and set operations](#paging-and-set-operations)
- [Joins and grouping](#joins-and-grouping)
- [Aggregation](#aggregation)
- [Deferred execution](#deferred-execution)

## LINQ overview

**LINQ (Language Integrated Query)** lets C# developers query data using consistent language features and .NET operators. It helps with filtering, projection, sorting, grouping and joining.

Benefits:
- Readable and composable queries.
- Type checking at compile time and IDE IntelliSense.
- A common query style for in-memory collections and supported providers.

### Query syntax and method syntax

Query syntax:

    var result =
        from p in products
        where p.Color == "Red"
        select p;

Method syntax:

    var result = products.Where(p => p.Color == "Red");

The compiler translates query expressions into method calls. Method syntax is convenient for chaining operators.

## IEnumerable and IQueryable

**IEnumerable<T>** represents an enumerable sequence. LINQ-to-Objects operations execute in .NET as the sequence is enumerated.

    IEnumerable<Product> products = GetProducts();
    var result = products.Where(p => p.Price > 100);

**IQueryable<T>** represents a provider-backed query expressed as an expression tree. A provider such as EF Core can translate supported expressions into SQL.

    IQueryable<Product> products = dbContext.Products;
    var result = products.Where(p => p.Price > 100);

| IEnumerable<T> | IQueryable<T> |
|---|---|
| Enumerable sequence. | Provider-backed query. |
| LINQ-to-Objects executes in .NET. | Provider may translate expression trees into SQL. |
| Commonly uses delegates. | Uses expression trees for query operators. |
| Good for in-memory collections. | Good for database/query providers. |

**Important:** IQueryable does not automatically mean SQL. Translation depends on the provider; not every .NET method is translatable.

## Projection and filtering

### Select

**Select** performs projection: it transforms each item.

    var all = products.Select(p => p); // Same items
    var summary = products.Select(p => new { p.Name, p.Price });

If you do not need to transform the items, use the original collection directly. Selecting specific fields creates a new anonymous result shape.

### Where

**Where** keeps items whose predicate is true.

    var red = products.Where(p => p.Color == "Red");

    var result = products.Where(p =>
        p.Name.StartsWith("L") &&
        p.Price > 100);

- **&&**: both conditions must be true.
- **||**: either condition can be true.
- **!**: negates a condition.

## Extension methods and sorting

A custom extension method is a static method in a static class whose first parameter uses the **this** modifier.

    public static class ProductExtensions
    {
        public static IEnumerable<Product> ByColor(
            this IEnumerable<Product> source,
            string color)
            => source.Where(p => p.Color == color);
    }

Usage:

    var red = products.ByColor("Red");

Use OrderBy / OrderByDescending for the primary sort and ThenBy / ThenByDescending for secondary keys.

    var sorted = products
        .OrderBy(p => p.Color)
        .ThenByDescending(p => p.Name);

Calling another OrderBy starts a new primary ordering; use ThenBy to extend the existing ordering.

## Single-item operators

| Method | No match | Multiple matches |
|---|---|---|
| First() | Throws. | Returns first. |
| FirstOrDefault() | Returns default. | Returns first. |
| Single() | Throws. | Throws. |
| SingleOrDefault() | Returns default. | Throws. |

- **First**: at least one match is expected; return the first.
- **FirstOrDefault**: no match is acceptable.
- **Single**: exactly one match is required.
- **SingleOrDefault**: zero or one match is acceptable; duplicates are an error.

For value types, default may be 0, false or another default rather than null.

## Paging and set operations

    var firstFive = products.Take(5);
    var remaining = products.Skip(5);
    var batches = products.Chunk(10); // .NET 6+

For paging, use deterministic ordering before Skip and Take:

    var page = products
        .OrderBy(p => p.Id)
        .Skip((pageNumber - 1) * pageSize)
        .Take(pageSize);

### Distinct and equality

    var colors = products.Select(p => p.Color).Distinct();
    var uniqueProducts = products.DistinctBy(p => p.Id); // .NET 6+

Distinct uses equality rules. DistinctBy compares using a selected key.

    bool any = products.Any(p => p.Stock > 0);
    bool all = products.All(p => p.Stock > 0);
    bool contains = colors.Contains("Red");
    bool sameSequence = firstList.SequenceEqual(secondList);

Any checks whether at least one match exists. All checks whether every item matches; it returns true for an empty sequence. SequenceEqual compares ordered sequences element by element.

For custom equality, provide an IEqualityComparer<T> to the relevant overload:

    bool exists = Enumerable.Contains(products, requested, productComparer);
    bool equal = firstList.SequenceEqual(secondList, productComparer);

### Except, Intersect, Union and Concat

    var difference = list1.Except(list2);  // In first, not second
    var common = list1.Intersect(list2);   // In both
    var unique = list1.Union(list2);       // Combined, distinct
    var allItems = list1.Concat(list2);    // Appended, duplicates kept

Except and Intersect return distinct results. ExceptBy and IntersectBy compare selected keys:

    var differenceById = products1.ExceptBy(products2.Select(p => p.Id), p => p.Id);
    var commonById = products1.IntersectBy(products2.Select(p => p.Id), p => p.Id);

## Joins and grouping

### Inner join

Returns only matching pairs.

    var result =
        from p in products
        join s in sales on p.Id equals s.ProductId
        select new { p.Name, s.Quantity };

### Left outer join

Keeps every item from the left sequence. Use a group join followed by DefaultIfEmpty():

    var result =
        from p in products
        join s in sales on p.Id equals s.ProductId into productSales
        from s in productSales.DefaultIfEmpty()
        select new { p.Name, Quantity = s?.Quantity ?? 0 };

DefaultIfEmpty() supplies a default right-side element when no match exists.

### GroupBy

    var groups = products
        .GroupBy(p => p.Color)
        .Select(g => new
        {
            Color = g.Key,
            Items = g.ToList(),
            Count = g.Count()
        });

g.Key is the grouping key; each group contains the items with that key.

## Aggregation

| Method | Purpose |
|---|---|
| Sum | Adds numeric values. |
| Average | Calculates arithmetic mean. |
| Min | Finds the smallest value. |
| Max | Finds the largest value. |
| Count | Counts items or matches. |
| LongCount | Count with a 64-bit result. |
| Aggregate | Performs custom accumulation. |

    var total = products.Sum(p => p.Price);
    var average = products.Average(p => p.Price);
    var minimum = products.Min(p => p.Price);
    var maximum = products.Max(p => p.Price);
    var inStock = products.Count(p => p.Stock > 0);

Count returns zero for an empty sequence. Sum returns numeric zero for supported numeric sequences. Average, Min and Max have overload-specific empty-sequence behaviour; check the element type and overload.

## Deferred execution

Many operators such as Where and Select build a query that runs when enumerated.

    var query = products.Where(p => p.Price > 100);

    // The query executes during enumeration.
    foreach (var product in query)
    {
        Console.WriteLine(product.Name);
    }

ToList() and ToArray() materialize the results:

    List<Product> result = products
        .Where(p => p.Price > 100)
        .ToList();

A deferred query can execute again each time it is enumerated. If the source changes, the results can change. ToList() snapshots the sequence at materialization time, but does not deep-clone its objects.

## Best practices

- Use Where for filtering and Select for projection.
- Prefer Any() over Count() > 0 for existence checks.
- Apply OrderBy before Skip and Take for deterministic paging.
- Use First or Single according to the actual uniqueness requirement.
- Be aware of deferred execution and repeated enumeration.
- With EF Core, compose filtering and projection while the query is IQueryable<T>; materialize when results are needed in application memory.
- Do not assume every .NET method can be translated by every query provider.


## Nth Highest Salary with LINQ

To find the employees who share the Nth highest **distinct** salary, group employees by salary, sort the groups descending, skip the first N-1 groups and flatten the selected group.

```csharp
var employeesAtRank = employees
    .GroupBy(employee => employee.Salary)
    .OrderByDescending(group => group.Key)
    .Skip(n - 1)
    .Take(1)
    .SelectMany(group => group)
    .ToList();
```

- GroupBy makes equal salaries one group.
- OrderByDescending ranks distinct salary values from highest to lowest.
- Skip(n - 1) selects the Nth salary group.
- SelectMany returns all employees in that group, including ties.
- Validate that n is greater than zero and that the requested rank exists before relying on the result.
