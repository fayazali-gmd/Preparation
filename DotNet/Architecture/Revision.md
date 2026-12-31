# .NET Architecture Revision

Quick reference for application architecture and system-design interview topics.

## Clean Architecture

| Layer | Main responsibility |
|---|---|
| Domain | Entities, value objects and core business rules. |
| Application | Use cases, workflows and interfaces. |
| Infrastructure | Database, files, messaging and external integrations. |
| Presentation | API controllers, endpoints and UI. |

**Dependency rule:** dependencies point inward. Infrastructure implements abstractions; the API host/composition root wires implementations.

## Common Patterns

| Pattern | Remember |
|---|---|
| Repository | Abstraction for retrieving/persisting domain objects. |
| DTO | Contract for transferring only required data across boundaries. |
| CQRS | Separates commands (state changes) and queries (reads). |
| Unit of Work | Coordinates persistence of changes as one business operation. |
| AutoMapper | Maps object shapes; explicit projection can be clearer/faster for EF Core reads. |

EF Core DbContext already provides change tracking and SaveChanges, giving repository/unit-of-work-like capabilities. Do not add wrappers without a design benefit.

## Monolith vs Microservices

- Modular monolith: one deployable application with clear internal modules; simpler operations.
- Microservices: independently deployed business-capability services with their own data ownership; more operational and distributed-system complexity.

## Configuration

Use appsettings files for non-secret config, environment variables for deployment overrides, and Key Vault/managed secret stores for production secrets. Never commit credentials.

## Interview Reminders

- Clean Architecture is about dependency direction, not a mandatory number of projects.
- A repository should encapsulate meaningful data access; a generic wrapper over every DbSet can add no value.
- DTOs protect API contracts and help prevent over-posting; they still require validation.
- CQRS does not require separate databases or microservices.
- One EF Core SaveChanges is transactional for a single relational database operation; cross-service workflows need distributed-workflow patterns.
- Microservices are not automatically faster or cheaper than a modular monolith.

## Scaling

- **Horizontal / scale out:** add instances or nodes; distribute requests; supports resilience but needs load balancing and distributed-state design.
- **Vertical / scale up:** add CPU, RAM or storage to one machine; simpler initially but bounded by machine capacity and may retain a single point of failure.

## CAP Theorem

- **Consistency:** reads see the latest successful write / agreed value.
- **Availability:** each request receives a response from a non-failing node.
- **Partition tolerance:** system continues despite node-to-node network failures.
- During a partition, affected operations trade consistency against availability. CP may reject/delay requests; AP may return stale data and reconcile later.

## Search Request Lifecycle

Query submission → parsing → candidate retrieval from indexes → ranking → response construction → browser rendering. Crawling/indexing normally occur before the user's search request. Load balancing and caching help at scale.


## Web and Database Performance — Quick Revision

- **CDN:** Edge network that serves cached content closer to users, reducing latency and origin load.
- **Browser cache:** Stores eligible resources on the client according to caching headers.
- **Distributed cache:** Shared cache (for example, Redis) used by multiple application instances.
- **Cache TTL:** How long a cached entry can be considered fresh.
- **Cache invalidation:** Removing or refreshing stale cached data after changes.
- **Cache stampede:** Many requests rebuild the same expired cache entry at once.
- **Connection pooling:** Reuses database connections to reduce connection setup overhead.
- **N+1 problem:** One query loads parents, then one extra query runs for each parent.
- **N+1 fix:** Use suitable eager loading, joins, projection or batched queries; verify generated SQL.
- **Key caution:** Caching can improve speed but introduces stale-data and invalidation concerns.


## Entity Framework Core vs Dapper

- **EF Core:** Full ORM; LINQ, change tracking, relationships, migrations and SaveChanges.
- **Dapper:** Micro-ORM; developer writes SQL and maps results; no built-in change tracker.
- **EF Core fit:** Domain-centric CRUD and relationship-heavy applications.
- **Dapper fit:** Explicit SQL control and selected performance-sensitive queries.
- **Together:** Can coexist; manage shared connections and transactions carefully.
