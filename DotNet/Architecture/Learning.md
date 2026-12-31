# .NET Application Architecture Learning Notes

Study notes for Clean Architecture, layered applications, repositories, DTOs, CQRS, Unit of Work, monoliths and microservices.

## Table of Contents

- [Clean Architecture](#clean-architecture)
- [Layered Architecture](#layered-architecture)
- [Repository Pattern](#repository-pattern)
- [Entities and DTOs](#entities-and-dtos)
- [CQRS](#cqrs)
- [Unit of Work](#unit-of-work)
- [Monolith vs Microservices](#monolith-vs-microservices)
- [Environment Configuration](#environment-configuration)
- [Object Mapping](#object-mapping)
- [Design Trade-offs](#design-trade-offs)
- [Horizontal vs Vertical Scaling](#horizontal-vs-vertical-scaling)
- [CAP Theorem](#cap-theorem)
- [Backend Search Request Lifecycle](#backend-search-request-lifecycle)

## Clean Architecture

Clean Architecture aims to keep core business rules independent from frameworks, databases, UI and external services.

A common separation is:

| Layer | Responsibility |
|---|---|
| Domain | Enterprise entities, value objects, domain rules and domain events. |
| Application | Use cases, application interfaces, orchestration and validation. |
| Infrastructure | Implementations for databases, file systems, messaging and external services. |
| Presentation | HTTP endpoints, controllers, request/response models and UI concerns. |

### Dependency direction

The key rule is that dependencies point inward toward stable policies:

- Domain should not depend on Application, Infrastructure or Presentation.
- Application depends on Domain and defines abstractions required by use cases.
- Infrastructure implements interfaces declared by Application/Domain.
- Presentation invokes Application use cases.
- The composition root (usually the API host) references Infrastructure to register implementations, but core business code should not depend on Infrastructure.

### Example dependency flow

An API request reaches a controller, the controller calls an application use case, the use case uses a repository abstraction, and the Infrastructure project provides the concrete repository that talks to the database.

Clean Architecture is a set of architectural principles, not a mandatory folder structure. Keep boundaries proportional to the size and complexity of the system.

## Layered Architecture

A traditional layered application commonly has:

1. Presentation layer: UI, controllers, endpoints.
2. Business/application layer: use cases, business rules and workflows.
3. Data-access layer: repositories, ORM and SQL operations.

Separate layers by responsibility and dependency direction. Avoid circular dependencies and avoid moving code into a new project only to create a project boundary without a real design benefit.

## Repository Pattern

A Repository provides a collection-like abstraction for retrieving and persisting domain objects. It can keep application/domain logic independent from the details of a data source.

~~~csharp
public interface IEmployeeRepository
{
    Task<Employee?> GetByIdAsync(int id, CancellationToken token);
    Task AddAsync(Employee employee, CancellationToken token);
}
~~~

The application layer depends on the abstraction. An Infrastructure implementation can use EF Core, Dapper or another persistence mechanism.

### When to use it

A repository can help when it represents meaningful domain queries, creates a persistence boundary or makes external data sources replaceable. Avoid adding a generic repository automatically over EF Core if it only duplicates DbSet, LINQ and SaveChanges without improving the design.

## Entities and DTOs

| Entity | DTO |
|---|---|
| Models domain or persistence identity and behaviour. | Models data crossing an application/API boundary. |
| May include navigation properties and internal state. | Contains only fields needed by a particular request/response. |
| Usually not a public API contract. | Can evolve independently as the API contract. |

DTOs help prevent over-posting, hide sensitive/internal fields and avoid serializing complex persistence navigation graphs. Validate DTO input and map it to domain operations; do not trust a DTO merely because it is a separate class.

## CQRS

Command Query Responsibility Segregation separates operations that change state from operations that read state.

- **Command:** expresses an intention to change state, such as CreateOrder or ApproveLeave.
- **Query:** retrieves data without changing state, such as GetOrderDetails or GetTeamStatus.

CQRS can be lightweight inside one application; it does not require separate databases or microservices. Separate read/write models only when the complexity or scaling needs justify it.

## Unit of Work

Unit of Work coordinates changes made during one business operation and commits them as a single unit.

EF Core DbContext already tracks changes and SaveChanges/SaveChangesAsync persists them together. DbContext therefore provides Unit-of-Work-like behaviour and repository-like access through DbSet. A custom Unit of Work abstraction is useful only when it adds a meaningful application boundary or transaction coordination.

Use an explicit database transaction when a business operation spans multiple SaveChanges calls or needs a defined transactional boundary. Do not assume a single SaveChanges call always covers independent databases or external services.

## Monolith vs Microservices

| Modular monolith | Microservices |
|---|---|
| One deployable application divided into internal modules. | Multiple independently deployed services aligned to business capabilities. |
| In-process calls are simpler. | Network calls, retries and distributed failures must be handled. |
| Often simpler for a small/medium team. | Can enable independent scaling and release ownership. |
| Shared deployment and process lifecycle. | Each service owns its deployment and data boundary. |

Microservices introduce operational costs: service discovery, observability, authentication between services, versioning, distributed tracing, eventual consistency, resilience, deployment automation and data ownership. Start with clear module boundaries; split services when independent ownership/scaling/deployment is worth that cost.

## Environment Configuration

Use configuration providers appropriate to the environment:
- appsettings.json for non-secret defaults.
- appsettings.Development.json / appsettings.Production.json for environment-specific overrides.
- Environment variables and command-line configuration for deployment overrides.
- Managed secret stores such as Azure Key Vault for production secrets.

Do not commit passwords, signing keys or connection-string credentials. Use ASPNETCORE_ENVIRONMENT / DOTNET_ENVIRONMENT deliberately and validate required configuration at startup.

## Object Mapping

Object mappers such as AutoMapper can reduce repetitive property-copying between entities and DTOs.

**Benefits:** less boilerplate for straightforward mappings and centralized mapping configuration.

**Trade-offs:** configuration can hide transformations, mapping failures may be harder to debug, and implicit mapping can obscure performance or query behaviour.

For EF Core read endpoints, project directly into DTOs with Select when practical. This can select only required columns instead of materializing a full entity graph and mapping it afterward.

~~~csharp
var results = await db.Employees
    .AsNoTracking()
    .Where(employee => employee.IsActive)
    .Select(employee => new EmployeeDto
    {
        Id = employee.Id,
        Name = employee.Name
    })
    .ToListAsync(cancellationToken);
~~~

## Design Trade-offs

- Prefer the simplest architecture that meets current requirements.
- Keep domain/application logic independent from infrastructure concerns.
- Design API DTOs deliberately; do not expose database entities automatically.
- Separate read and write models only when there is a clear CQRS benefit.
- Use transactions for atomic database work; use an outbox/saga-style approach for workflows spanning independent systems.
- Design microservices around business capabilities and data ownership, not merely technical layers.

## Horizontal vs Vertical Scaling

| Aspect | Horizontal scaling (scale out) | Vertical scaling (scale up) |
|---|---|---|
| Approach | Add more instances/nodes. | Add CPU, RAM or storage to one machine. |
| Capacity | Distributes workload across nodes. | One machine handles a larger workload. |
| Resilience | Can improve availability when instances are redundant. | A single machine can remain a single point of failure. |
| Complexity | Requires load balancing and distributed coordination. | Usually simpler to operate initially. |
| Typical fit | Traffic spikes, high availability and growing workloads. | Smaller workloads or quick capacity increases. |

Choose based on workload, budget, application design and availability targets. Horizontal scaling generally requires stateless application instances or shared/externalized state.

## CAP Theorem

CAP describes a trade-off in a distributed data system when a network partition occurs:

- **Consistency (C):** reads observe the latest successful write or an agreed consistent value.
- **Availability (A):** every request to a non-failing node receives a response, even if that response may not contain the latest data.
- **Partition tolerance (P):** the system continues operating despite communication failures between nodes.

When a partition occurs, a distributed system must choose how to trade consistency against availability for affected operations. CAP is not a general rule that every database permanently provides only two properties; the trade-off is specifically relevant during a partition.

- **CP behaviour:** preserve consistency, potentially rejecting or delaying some requests.
- **AP behaviour:** continue responding, potentially returning stale or conflicting data that must later be reconciled.

Do not classify an entire database product simplistically as always CP or AP; behaviour depends on configuration, operation and failure conditions.

## Backend Search Request Lifecycle

A typical search-engine request can be described as:

1. **Submit query:** the browser sends an HTTP request containing the search terms and request metadata.
2. **Parse query:** backend services interpret terms, intent and relevant entities.
3. **Retrieve candidates:** search/index services find documents matching the query.
4. **Rank results:** ranking logic orders candidates using relevance and other signals.
5. **Build response:** the service retrieves result metadata and creates an HTML or API response.
6. **Return and render:** the browser receives the response and displays the results.

At scale, the system also uses load balancing, caching, monitoring and security controls. Crawling and indexing generally happen before an individual user submits a search; they are not repeated from scratch for every query.



## CDN and Edge Delivery

A **Content Delivery Network (CDN)** is a distributed network of edge locations that serves cached content closer to users.

- Static assets such as images, CSS, JavaScript and fonts are common CDN candidates.
- Serving content from a nearby edge location can reduce network latency and load on the origin server.
- Cache-control headers and asset versioning help control freshness.
- Personalized or sensitive responses should not be publicly cached without a carefully designed cache key and access policy.

A CDN improves delivery of cacheable content; it does not automatically make slow database queries or backend business logic faster.

## Caching

Caching stores a reusable copy of data or a response so repeated requests can avoid expensive work.

| Cache location | Example | Consideration |
|---|---|---|
| Browser cache | Static JS, CSS and images | Use correct cache headers and versioned asset names. |
| CDN / edge cache | Public static assets and eligible responses | Define freshness, invalidation and cache keys. |
| Distributed cache | Redis shared by application instances | Useful when multiple servers need shared cached data. |
| In-memory application cache | Frequently used reference data | Fast, but each application instance has its own copy. |

Important design questions:
- **TTL:** How long can the cached value be reused?
- **Invalidation:** How is stale data removed or refreshed after an update?
- **Cache key:** Does it include all values that affect the response, such as tenant or locale?
- **Stampede:** Can many requests simultaneously rebuild an expired entry? Use techniques such as request coalescing or staggered expiry where appropriate.

Caching is a trade-off: it can reduce latency and backend load, but introduces freshness and consistency concerns.

## Database Connection Pooling

Connection pooling reuses a managed set of database connections instead of creating a brand-new physical connection for every operation.

In .NET, ADO.NET providers commonly pool connections. With SQL Server, closing or disposing a connection usually returns it to the pool; it does not necessarily close the physical database connection.

Good practices:
- Open a connection close to the database operation and dispose it promptly.
- Avoid holding connections while waiting for user input or performing unrelated work.
- Keep connection strings consistent where possible because pool grouping can depend on connection-string details.
- Monitor pool exhaustion, connection timeouts and long-running queries.
- Configure pool limits based on workload and database capacity rather than increasing them blindly.

Connection pooling reduces connection setup overhead; it does not increase the database's unlimited capacity.

## The N+1 Query Problem

The N+1 problem occurs when an application runs one query to retrieve a list of parent records and then runs an additional query for each parent to retrieve related data.

For example, loading 100 orders and then querying each order's customer separately can result in 1 + 100 database round trips.

Ways to reduce it:
- Fetch related data in a bounded number of queries using joins or ORM eager loading when appropriate.
- Use projection to select only the fields required by the response.
- Batch related lookups instead of querying inside a loop.
- Check generated SQL and query counts; eager loading can also over-fetch or create large joins if used carelessly.

The goal is not always one SQL query; it is to avoid unnecessary per-record round trips while keeping the returned data and query cost appropriate.


## Entity Framework Core vs Dapper

Entity Framework Core (EF Core) is a full-featured Object-Relational Mapper (ORM). Dapper is a lightweight micro-ORM that maps SQL query results to .NET objects while leaving SQL control largely with the developer.

| Aspect | Entity Framework Core | Dapper |
|---|---|---|
| Query approach | LINQ and/or raw SQL. | SQL written explicitly by the developer. |
| Change tracking | Supports change tracking and automatic persistence with SaveChanges. | No built-in change tracker; execute SQL explicitly. |
| CRUD | Can generate SQL from entity changes. | Write INSERT, UPDATE and DELETE statements yourself. |
| Relationships | Supports navigation properties and relationship mapping. | Usually map joins/results explicitly. |
| Migrations | Supports schema migrations. | Does not provide an ORM migration system itself. |
| Control | Higher-level abstraction; inspect generated SQL when tuning. | Fine-grained SQL control. |
| Typical fit | Domain-oriented applications with complex entity relationships and CRUD. | Read-heavy or SQL-intensive paths where explicit query control is valuable. |

**EF Core example:**

```csharp
var activeEmployees = await dbContext.Employees
    .Where(e => e.IsActive)
    .ToListAsync();

```

**Dapper example:**

```csharp
const string sql = "SELECT Id, Name FROM Employees WHERE IsActive = @IsActive";

var activeEmployees = await connection.QueryAsync<Employee>(
    sql,
    new { IsActive = true });
```

**Can they be used together?** Yes. An application can use EF Core for normal entity operations and Dapper for selected SQL-heavy queries. Keep transaction and connection management deliberate when both share a unit of work.

**Interview takeaway:** EF Core offers richer ORM features and productivity; Dapper offers lightweight mapping and direct SQL control. Neither is automatically faster for every workload—measure the real query and application path.
