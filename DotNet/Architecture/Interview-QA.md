# .NET Architecture Interview Q&A

### 1. What is Clean Architecture?
An approach that keeps core business rules independent from frameworks, databases and UI concerns. Dependencies point inward toward stable business/application policies.

### 2. What are the common layers?
Domain, Application, Infrastructure and Presentation. Domain holds core rules; Application holds use cases; Infrastructure implements external dependencies; Presentation exposes endpoints/UI.

### 3. What is the Dependency Rule?
Inner layers must not depend on outer layers. Infrastructure implements abstractions owned by the core/application, while the host/composition root wires concrete services.

### 4. What is the Repository Pattern?
A Repository provides an abstraction for retrieving and persisting domain objects. Use it when it creates a meaningful persistence boundary or represents domain queries.

### 5. What is the difference between an Entity and a DTO?
An Entity represents domain/persistence identity and behaviour. A DTO is an API/application transfer contract containing only the fields required by that operation.

### 6. What is CQRS?
Command Query Responsibility Segregation separates state-changing commands from read-only queries. It can be implemented in one application and does not require separate services/databases.

### 7. What is Unit of Work?
It coordinates changes made during one business operation and commits them together. EF Core DbContext already tracks changes and SaveChanges commits them as a unit for a database context.

### 8. Does every application need a generic Repository and Unit of Work on top of EF Core?
No. DbContext/DbSet already provide change tracking and repository/unit-of-work-like behaviour. Add abstractions only when they provide a meaningful boundary or simplify application use cases.

### 9. What is the difference between a monolith and microservices?
A monolith is deployed as one application, often with internal modules. Microservices are independently deployed services organized around business capabilities and data ownership. Microservices add network, operations and consistency complexity.

### 10. How should environment-specific configuration be managed?
Use appsettings files for safe defaults, environment variables for deployment overrides and managed secret stores for secrets. Do not commit credentials to source control.

### 11. What is AutoMapper?
A library that maps between object types based on configuration/conventions. It reduces boilerplate but can hide transformations and mapping cost; explicit LINQ projection is often clearer for database read queries.

### 12. How do you design an efficient EF Core DTO query?
Filter, order and project directly in IQueryable so the provider selects only required columns. Use AsNoTracking for read-only queries and materialize only when needed.

~~~csharp
var rows = await db.Employees
    .AsNoTracking()
    .Where(e => e.IsActive)
    .Select(e => new EmployeeDto { Id = e.Id, Name = e.Name })
    .ToListAsync(cancellationToken);
~~~
