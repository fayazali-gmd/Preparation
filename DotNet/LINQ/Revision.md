# LINQ Interview Q&A Guide

A practical LINQ interview reference for C# and .NET developers.

## Table of Contents

- [LINQ basics](#linq-basics)
- [Projection and filtering](#projection-and-filtering)
- [Sorting and retrieving items](#sorting-and-retrieving-items)
- [Paging and set operations](#paging-and-set-operations)
- [Joins, grouping and aggregation](#joins-grouping-and-aggregation)
- [Additional interview questions](#additional-interview-questions)

---

## LINQ basics

### 1. What is LINQ and why is it useful in C# development?

**LINQ (Language Integrated Query)** lets you query data using C# language features and .NET query operators. It works with in-memory collections through IEnumerable<T> and provider-backed queries through IQueryable<T>. It makes filtering, projection, sorting, grouping and joining readable, composable and type-safe.

### 2. What are the two common LINQ syntaxes?

Query syntax:

    var result =
        from p in products
        where p.Color == "Red"
        select p;

Method syntax:

    var result = products.Where(p => p.Color == "Red");

Query syntax is translated by the compiler into method calls. Method syntax is convenient for chaining operators.

### 3. What is the difference between IEnumerable<T> and IQueryable<T>?

IEnumerable<T> represents an enumerable sequence; LINQ-to-Objects runs in .NET as the sequence is enumerated. IQueryable<T> represents a provider-backed query expression that a provider such as EF Core may translate into SQL. Not every .NET method can be translated by every provider.

## Projection and filtering

### 4. How do you select all data from a collection using LINQ?

Query syntax:

    var result =
        from p in products
        select p;

Method syntax:

    var result = products.Select(p => p);

If no transformation is needed, use the original collection directly.

### 5. How do you select specific fields from a collection?

    var result = products.Select(p => new { p.Name, p.Price });

This returns anonymous objects containing only Name and Price.

### 6. How do you filter a collection using LINQ?

    var result = products.Where(p => p.Color == "Red");

Where returns elements whose predicate evaluates to true.

### 7. How do you apply multiple conditions?

    var result = products.Where(p =>
        p.Name.StartsWith("L") && p.Price > 100);

&& means both conditions must be true. Use || when either may be true.

### 8. How do you create a custom extension method for filtering?

    public static class ProductExtensions
    {
        public static IEnumerable<Product> ByColor(
            this IEnumerable<Product> source,
            string color)
            => source.Where(p => p.Color == color);
    }

Usage: var red = products.ByColor("Red");

The this parameter enables extension-method syntax on compatible sequences.

## Sorting and retrieving items

### 9. How do you sort data using LINQ?

    var byName = products.OrderBy(p => p.Name);
    var byPrice = products.OrderByDescending(p => p.Price);

OrderBy sorts ascending; OrderByDescending sorts descending.

### 10. How do you sort by multiple fields?

    var result = products
        .OrderBy(p => p.Color)
        .ThenByDescending(p => p.Name);

Sort by color ascending first, then by name descending within each color. Use ThenBy for secondary keys.

### 11. How do you retrieve a single item from a collection?

Choose First, FirstOrDefault, Single or SingleOrDefault based on whether no match is acceptable and whether duplicates may exist.

| Method | No match | Multiple matches |
|---|---|---|
| First | Throws. | Returns first. |
| FirstOrDefault | Returns default. | Returns first. |
| Single | Throws. | Throws. |
| SingleOrDefault | Returns default. | Throws. |

### 12. What is the difference between First() and Single()?

First() returns the first match and does not care whether more matches exist. Single() requires exactly one match and throws if there are zero or more than one. Use Single() when uniqueness is a real business/data constraint.

### 13. What is the difference between FirstOrDefault() and SingleOrDefault()?

FirstOrDefault() returns the first match or the default value if none exists. SingleOrDefault() returns the only match or the default value if none exists, but throws if multiple matches exist.

## Paging and set operations

### 14. How do you retrieve a subset using Take(), Skip() and Chunk()?

    var firstFive = products.Take(5);
    var afterFive = products.Skip(5);
    var batches = products.Chunk(10);

Take(5) returns at most the first five items. Skip(5) skips five items. Chunk(10) divides the sequence into arrays of at most ten elements; it is available from .NET 6. Apply deterministic ordering before paging with Skip and Take.

### 15. How do you get distinct values from a collection?

    var colors = products.Select(p => p.Color).Distinct();

Distinct() uses the default equality comparer unless a comparer is supplied. For distinct objects by a selected key, use DistinctBy(p => p.Id) (available from .NET 6).

### 16. How do you check if any or all elements match a condition?

    bool anyInStock = products.Any(p => p.Stock > 0);
    bool allInStock = products.All(p => p.Stock > 0);

Any returns true when at least one element matches. All returns true when every element matches, including for an empty sequence.

### 17. How do you check whether a collection contains a specific item?

    bool exists = list.Contains(value);

For objects, equality uses the default equality comparer. For custom equality, call the Enumerable.Contains overload with an IEqualityComparer<T>:

    bool exists = Enumerable.Contains(products, requestedProduct, productComparer);

### 18. How do you compare two collections for equality?

    bool same = firstList.SequenceEqual(secondList);

SequenceEqual() compares elements in order using the default equality comparer. Supply an IEqualityComparer<T> for custom equality. It is not an unordered set comparison.

### 19. How do you find differences between collections using Except()?

Except() returns distinct elements in the first sequence that do not appear in the second:

    var difference = list1.Except(list2);

Use ExceptBy() to compare by a key:

    var difference = products1.ExceptBy(
        products2.Select(p => p.Id),
        p => p.Id);

### 20. How do you find common items between collections?

    var common = list1.Intersect(list2);

Use IntersectBy() to compare by a selected key:

    var common = products1.IntersectBy(
        products2.Select(p => p.Id),
        p => p.Id);

Both return distinct matching elements.

### 21. What is the difference between Union() and Concat()?

Union() combines sequences and removes duplicates according to equality. Concat() appends the second sequence and preserves duplicates.

    var uniqueItems = list1.Union(list2);
    var allItems = list1.Concat(list2);

## Joins, grouping and aggregation

### 22. How do you perform an inner join using LINQ?

    var result =
        from p in products
        join s in sales on p.Id equals s.ProductId
        select new { p.Name, s.Quantity };

An inner join returns only matching pairs from both sequences.

### 23. How do you perform a left outer join in LINQ?

Use a group join followed by DefaultIfEmpty():

    var result =
        from p in products
        join s in sales on p.Id equals s.ProductId into productSales
        from s in productSales.DefaultIfEmpty()
        select new { p.Name, Quantity = s?.Quantity ?? 0 };

This keeps every product. When no matching sale exists, the right-side value is default and this example projects quantity as zero.

### 24. How do you group data using LINQ?

    var result =
        from p in products
        group p by p.Color into g
        select new { Color = g.Key, Items = g.ToList() };

g.Key contains the grouping key; the group contains elements with that key.

### 25. How do you perform aggregations in LINQ?

    var total = products.Sum(p => p.Price);
    var average = products.Average(p => p.Price);
    var minimum = products.Min(p => p.Price);
    var maximum = products.Max(p => p.Price);
    var count = products.Count(p => p.Stock > 0);

Sum adds values; Average calculates the mean; Min and Max find extremes; Count counts elements or matches. Aggregate performs custom accumulation.

Average, Min and Max have overload-specific empty-sequence behaviour; check the element type and overload.

## Additional interview questions

### 26. What is deferred execution in LINQ?

Many operators, such as Where and Select, build a query that runs when enumerated. ToList() and ToArray() materialize the results.

### 27. What is the difference between Select() and SelectMany()?

Select() projects each input into one result. SelectMany() projects each input into a sequence and flattens those sequences into one result sequence.

### 28. Why prefer Any() over Count() > 0?

Any() expresses an existence check and can stop after finding a match. Count() may need to count the full sequence, depending on the source.

### 29. Does LINQ always execute in the database?

No. LINQ-to-Objects executes in .NET. With IQueryable<T>, a provider such as EF Core may translate supported expressions into a database query. Translation depends on the provider.

### 30. What happens if you enumerate a deferred query multiple times?

It may execute again each time. If the source changes between enumerations, results can change. Use ToList() when you need to reuse a sequence snapshot.


### 31. How do you find employees with the Nth highest distinct salary?

Group by Salary, order the groups descending, skip N-1 groups, take one group and use SelectMany to return every employee tied at that salary. Validate that N is positive and the rank exists.
