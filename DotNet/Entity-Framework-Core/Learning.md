# Entity Framework Core Learning Handbook

Core EF Core concepts from the supplied notes, with practical usage reminders.

## Table of Contents

- [EF Core Overview](#ef-core-overview)
- [DbContext, DbSet and Entities](#dbcontext-dbset-and-entities)
- [Model Configuration](#model-configuration)
- [Migrations](#migrations)
- [Change Tracking](#change-tracking)
- [Loading Related Data](#loading-related-data)
- [Shadow Properties and Concurrency](#shadow-properties-and-concurrency)
- [Providers and Tooling](#providers-and-tooling)

---

## EF Core Overview

**Entity Framework Core (EF Core)** is an object-relational mapper (ORM) for .NET. It lets applications work with database data using .NET types and LINQ, while EF Core translates supported operations into provider-specific database commands.

Benefits:
- Work with data through C# entity types.
- Query with LINQ.
- Track changes to entities and persist them.
- Configure relationships and mappings using conventions, attributes or Fluent API.
- Support multiple database providers.

## DbContext, DbSet and Entities

| Concept | Purpose |
|---|---|
| DbContext | Represents a unit of work and coordinates querying, tracking and saving changes. |
| DbSet<TEntity> | Represents a queryable collection of an entity type and supports entity operations. |
| Entity | A .NET class mapped to a database object such as a table or view. |
| Model | Metadata describing entities, properties, relationships and mappings. |

Example:

    public class AppDbContext : DbContext
    {
        public DbSet<Product> Products => Set<Product>();

        public AppDbContext(DbContextOptions<AppDbContext> options)
            : base(options)
        {
        }
    }

A DbContext is designed for a short unit of work and is not thread-safe. In typical ASP.NET Core apps, AddDbContext registers it as Scoped.

## Model Configuration

### Data Annotations

Attributes placed on entity properties/classes can configure mapping and validation-related metadata.

    public class Product
    {
        public int Id { get; set; }

        [Required]
        [MaxLength(100)]
        public string Name { get; set; } = "";
    }

### Fluent API

Use OnModelCreating and modelBuilder for more detailed mapping configuration.

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Product>()
            .Property(p => p.Name)
            .HasMaxLength(100)
            .IsRequired();
    }

Fluent API is more expressive for relationships and advanced mapping. When configuration conflicts, Fluent API generally takes precedence over data annotations and conventions.

## Migrations

A migration is a versioned set of schema changes generated from model changes.

Typical commands:

    dotnet ef migrations add AddProductTable
    dotnet ef database update
    dotnet ef migrations list

Migrations help evolve the database schema alongside the model. Review generated migrations before applying them, especially in production environments. Do not assume that generating a migration automatically means it is safe to deploy.

## Change Tracking

By default, EF Core tracks entities returned from a query. When tracked properties change, SaveChanges or SaveChangesAsync detects those changes and generates the required database commands.

    var product = await dbContext.Products
        .FirstAsync(p => p.Id == 10);

    product.Name = "Updated name";

    await dbContext.SaveChangesAsync();

For read-only queries, AsNoTracking can avoid change-tracking overhead:

    var products = await dbContext.Products
        .AsNoTracking()
        .ToListAsync();

Do not use the same DbContext concurrently across multiple operations. A DbContext instance is not thread-safe.

## Loading Related Data

### Eager loading

Loads related data as part of the query using Include and ThenInclude.

    var orders = await dbContext.Orders
        .Include(o => o.Customer)
        .Include(o => o.Items)
        .ToListAsync();

### Explicit loading

Loads a navigation property on demand using the context's entry API.

    var order = await dbContext.Orders
        .FirstAsync(o => o.Id == orderId);

    await dbContext.Entry(order)
        .Collection(o => o.Items)
        .LoadAsync();

### Lazy loading

Related data loads automatically when a navigation property is accessed, when lazy-loading support is configured.

Lazy loading can make code concise, but may cause hidden database calls and N+1 query problems. Be deliberate about it.

| Loading type | When related data loads |
|---|---|
| Eager | As part of the original query. |
| Explicit | When application code requests it. |
| Lazy | When navigation property is accessed, if configured. |

## Shadow Properties and Concurrency

### Shadow property

A shadow property exists in EF Core's model and change tracker but is not defined as a CLR property on the entity class.

It can be configured and accessed through EF metadata or the EF.Property query helper.

### Concurrency token

A concurrency token helps EF Core detect conflicting updates made by multiple users or processes.

For example, a row-version property in SQL Server can be configured as a concurrency token. When an update is based on an outdated value, SaveChanges can throw DbUpdateConcurrencyException.

Handle concurrency conflicts according to business rules; do not assume EF automatically merges changes.

## Providers and Tooling

EF Core supports database-specific providers, such as SQL Server, SQLite and PostgreSQL. Provider capabilities and generated SQL can differ.

Common CLI commands:

    dotnet ef migrations add MigrationName
    dotnet ef database update
    dotnet ef migrations remove
    dotnet ef dbcontext info

The EF Core command-line tools require the appropriate tooling package and a compatible project setup.

## Quick Reference

| Question | Remember |
|---|---|
| What is EF Core? | ORM for working with database data through .NET objects and LINQ. |
| What is DbContext? | Unit-of-work coordinator for querying, tracking and saving. |
| What is DbSet? | Queryable entity set exposed by the context. |
| What is a migration? | Versioned schema change based on model changes. |
| What is AsNoTracking? | Disables tracking for a query result. |
| Is DbContext thread-safe? | No. Use one context per unit of work. |
| What is eager loading? | Load related data with Include/ThenInclude. |
| What is lazy loading risk? | Hidden queries and N+1 round trips. |

