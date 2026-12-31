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
