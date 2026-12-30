# Entity Framework Core Revision Handbook

Quick revision of EF Core concepts and interview questions.

## Table of Contents

- [Core Concepts](#core-concepts)
- [Loading and Tracking](#loading-and-tracking)
- [Interview Questions](#interview-questions)

---

## Core Concepts

| Term | Remember |
|---|---|
| EF Core | Object-relational mapper for .NET. |
| DbContext | Unit of work for querying, tracking and saving. |
| DbSet<TEntity> | Queryable collection of an entity type. |
| Entity | .NET type mapped to database data. |
| Model | Entity, property, relationship and mapping metadata. |
| Migration | Versioned database schema change. |
| Fluent API | Configure mappings through modelBuilder. |
| Data Annotation | Attribute-based configuration. |
| Change tracking | Tracks entity changes to persist on SaveChanges. |
| Shadow property | EF model property not present on the CLR entity type. |
| Concurrency token | Detects conflicting updates. |
| Provider | Database-specific implementation that translates EF operations. |

## Loading and Tracking

| Feature | Remember |
|---|---|
| Eager loading | Include / ThenInclude in the query. |
| Explicit loading | Load navigation manually through DbContext.Entry(...). |
| Lazy loading | Loads navigation when accessed, if configured. |
| AsNoTracking | Read-only query without normal change tracking. |
| SaveChangesAsync | Persists tracked changes asynchronously. |
| DbContext | Not thread-safe; do not run concurrent operations on one instance. |

## Interview Questions

1. **What is EF Core?**  
   An ORM that lets .NET applications query and update relational data using entity classes and LINQ.

2. **What is the role of DbContext?**  
   It coordinates entity queries, tracking and saving changes as a unit of work.

3. **What is the difference between DbContext and DbSet?**  
   DbContext manages the unit of work; DbSet represents the queryable set of a particular entity type.

4. **What is an EF Core migration?**  
   A versioned description of schema changes created from changes to the EF model.

5. **Data Annotations vs Fluent API?**  
   Data Annotations use attributes on CLR types; Fluent API configures mappings centrally with modelBuilder and supports more detailed configuration.

6. **What is change tracking?**  
   EF Core records entity state and property changes so SaveChanges can generate database commands.

7. **When should AsNoTracking be used?**  
   For read-only queries where tracked changes are not needed.

8. **What are eager, explicit and lazy loading?**  
   Eager loads related data with the query; explicit loads it when requested by code; lazy loads it when navigation is accessed if configured.

9. **What is the N+1 query problem?**  
   One query loads a set of records and additional queries are issued for related data per item, often due to lazy loading.

10. **Is DbContext thread-safe?**  
    No. Do not use one context instance for concurrent operations.

11. **What is a shadow property?**  
    A property tracked in the EF model but not declared on the entity CLR class.

12. **What is optimistic concurrency?**  
    The application detects that data changed since it was read, commonly through a concurrency token, and handles the conflict.

13. **Does EF Core support only SQL Server?**  
    No. It has providers for multiple database systems, with provider-specific capabilities.

