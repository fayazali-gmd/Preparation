# ASP.NET Core Revision Handbook

Quick revision for ASP.NET Core dependency injection and service lifetimes.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [DI Lifetimes](#di-lifetimes) | Transient, Scoped and Singleton. |
| [Lifetime Mismatch](#lifetime-mismatch) | Captive dependencies and the risks of injecting Scoped into Singleton. |
| [IServiceScopeFactory](#iservicescopefactory) | Safe scope creation and background-service usage. |
| [Interview Questions](#interview-questions) | Concise answers for common DI lifetime questions. |

---

## DI Lifetimes

| Lifetime | Instance created | Common example |
|---|---|---|
| **Transient** | Every time it is requested. | Lightweight stateless helper. |
| **Scoped** | Once per DI scope; typically once per HTTP request in ASP.NET Core. | `DbContext`, repository, unit of work. |
| **Singleton** | Once per service provider/application lifetime. | Shared cache, thread-safe coordinator. |

Registration:

```csharp
services.AddTransient<IFormatter, Formatter>();
services.AddScoped<IRepository, Repository>();
services.AddSingleton<ICache, Cache>();
```

## Lifetime Mismatch

**Q: Why is injecting a Scoped service directly into a Singleton dangerous?**

A Singleton lives for the application lifetime, while a Scoped service should live only for one DI scope (normally one HTTP request). The Singleton captures the Scoped dependency and can reuse it across requests.

This is called a **captive dependency**.

**Risks:**
- Request-specific state can leak across requests.
- The Scoped service may be disposed much later than intended.
- A captured `DbContext` may be shared across requests and used concurrently.
- Scope validation can throw `InvalidOperationException`.

**Remember:** Scoped means one per DI scope, not automatically one per user or thread.

## IServiceScopeFactory

**Q: What is the difference between IServiceScopeFactory and injecting a Scoped service directly?**

| Direct Scoped injection into Singleton | IServiceScopeFactory |
|---|---|
| Captures a Scoped object in a Singleton. | Creates a new scope when required. |
| Violates intended lifetime boundaries. | Resolves the Scoped object inside the created scope. |
| Can cause validation errors, state sharing and concurrency problems. | The scope controls disposal at the end of the unit of work. |

Example:

```csharp
public sealed class ReportManager(IServiceScopeFactory scopeFactory)
{
    public async Task RunAsync(CancellationToken token)
    {
        await using var scope = scopeFactory.CreateAsyncScope();

        var repository = scope.ServiceProvider
            .GetRequiredService<IRepository>();

        await repository.RunAsync(token);
    }
}
```

- `IServiceScopeFactory` is Singleton-safe.
- Resolve scoped dependencies through `scope.ServiceProvider`.
- Dispose the scope after the work.
- Never keep the scoped instance in a Singleton field.

## BackgroundService Reminder

A hosted service / `BackgroundService` is Singleton. To use scoped services, create a scope for each unit of work.

```csharp
await using var scope = _scopeFactory.CreateAsyncScope();
var processor = scope.ServiceProvider
    .GetRequiredService<IOrderProcessor>();

await processor.ProcessAsync(stoppingToken);
```

## Interview Questions

1. **What is a Scoped service?**  
   One instance per DI scope. In a typical ASP.NET Core web app, that means one instance per HTTP request.

2. **What is a Singleton service?**  
   One instance reused for the lifetime of the service provider/application.

3. **What is a captive dependency?**  
   A longer-lived service holds a shorter-lived dependency beyond its intended scope.

4. **Why is Scoped inside Singleton dangerous?**  
   The Singleton can retain and reuse a request-scoped object across requests, causing state leakage, incorrect disposal timing and possible concurrency bugs.

5. **How do you solve it?**  
   Inject `IServiceScopeFactory`, create a scope when needed, resolve the scoped dependency from that scope and dispose it after the work.

6. **Can a Scoped service depend on a Singleton?**  
   Yes. A shorter-lived service can use a longer-lived dependency.

7. **Why does BackgroundService need IServiceScopeFactory?**  
   Hosted services are Singleton and do not receive an automatic HTTP request scope. They must explicitly create a scope to use scoped services.

8. **What does scope validation do?**  
   It detects scoped services being resolved from the root provider or injected into a Singleton.

