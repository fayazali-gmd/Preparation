# ASP.NET Core Learning Handbook

Topic-wise notes for ASP.NET Core concepts, dependency injection and application development.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Dependency Injection Lifetimes](#dependency-injection-lifetimes) | Transient, scoped and singleton services; lifetime boundaries and captive dependencies. |
| [Scoped Services Inside Singletons](#scoped-services-inside-singletons) | Why direct injection is dangerous and how to use IServiceScopeFactory safely. |
| [Using Scoped Services in Background Services](#using-scoped-services-in-background-services) | Creating and disposing a scope for each background operation. |
| [Scope Validation](#scope-validation) | Detecting lifetime mismatches during development. |
| [Hosting and Program.cs](#hosting-and-programcs) | Generic Host, minimal hosting model and app startup. |
| [Middleware and Request Pipeline](#middleware-and-request-pipeline) | Middleware ordering, routing, authentication and authorization. |
| [Controllers and Minimal APIs](#controllers-and-minimal-apis) | Attribute routing, endpoints and minimal APIs. |
| [Configuration and Logging](#configuration-and-logging) | Configuration providers and ILogger. |
| [Dependency Injection Patterns](#dependency-injection-patterns) | Constructor and action-parameter injection. |

---

## Dependency Injection Lifetimes

ASP.NET Core has three common dependency-injection service lifetimes.

| Lifetime | Instance behaviour | Typical example |
|---|---|---|
| **Transient** | A new instance is created each time the service is requested from the container. | A lightweight, stateless helper. |
| **Scoped** | One instance is created per scope. In a typical ASP.NET Core web app, a scope is created for each HTTP request. | Entity Framework Core `DbContext`, request-specific repository or unit of work. |
| **Singleton** | One instance is created and reused for the lifetime of the service provider/application. | Shared cache, application-wide configuration or a thread-safe coordinator. |

### Registration

```csharp
builder.Services.AddTransient<IEmailFormatter, EmailFormatter>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddSingleton<IApplicationCache, ApplicationCache>();
```

**Important:** A scoped service is not inherently a per-user or per-thread service. It is per **DI scope**. ASP.NET Core normally creates a DI scope for each HTTP request, but code can also create an explicit scope.

## Scoped Services Inside Singletons

### Interview question

**Why is injecting a Scoped service directly into a Singleton dangerous?**

A **Singleton** is retained for the lifetime of the application. A **Scoped** service is intended to live only within a particular scope, normally one HTTP request.

When a scoped dependency is constructor-injected into a singleton, the singleton captures that dependency. The scoped service can then be reused for many requests instead of being created and disposed with each request.

This is called a **captive dependency**: a longer-lived service holds a shorter-lived dependency captive.

### Incorrect example

```csharp
public sealed class OrderRepository
{
    // Typically represents request-scoped data access.
}

public sealed class ReportManager
{
    private readonly OrderRepository _repository;

    // Dangerous: singleton captures a scoped dependency.
    public ReportManager(OrderRepository repository)
    {
        _repository = repository;
    }
}

// Registration
builder.Services.AddScoped<OrderRepository>();
builder.Services.AddSingleton<ReportManager>();
```

### What can go wrong?

1. **State leakage:** Data or state intended for one request may be reused by another request.
2. **Incorrect lifetime:** The scoped object can remain alive until the root container is disposed, rather than until the request scope ends.
3. **Concurrency problems:** A singleton is shared across requests. A captured dependency such as a non-thread-safe `DbContext` may be used concurrently.
4. **Stale or accumulated state:** A long-lived object may retain tracked entities or other request-specific state longer than intended.

**Entity Framework Core example:** `AddDbContext<TContext>()` registers the DbContext as scoped by default. Capturing it in a singleton can cause lifetime and concurrency problems.

### What happens at runtime?

- With scope validation enabled, the default DI container detects a scoped service injected into a singleton and throws an `InvalidOperationException`.
- If validation is disabled and a scoped service is resolved from the root provider, it effectively behaves like a singleton and is disposed when the root provider is disposed.

Do not depend on scope validation being disabled. Correct the lifetime design instead.

## IServiceScopeFactory vs Direct Scoped Injection

### What is IServiceScopeFactory?

`IServiceScopeFactory` is a singleton-safe service that creates a new DI scope on demand.

Instead of storing a scoped dependency inside the singleton, inject the factory. Whenever scoped work is required:

1. Create a new scope.
2. Resolve the scoped service from that scope's `ServiceProvider`.
3. Perform the work.
4. Dispose the scope when the work is complete.

### Correct example

```csharp
public sealed class ReportManager
{
    private readonly IServiceScopeFactory _scopeFactory;

    public ReportManager(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    public async Task GenerateAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopeFactory.CreateAsyncScope();

        var repository = scope.ServiceProvider
            .GetRequiredService<IOrderRepository>();

        await repository.GenerateReportAsync(cancellationToken);
    }
}
```

Registration:

```csharp
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddSingleton<ReportManager>();
```

Here, `ReportManager` retains only the singleton `IServiceScopeFactory`. The repository is resolved inside a newly created scope and is disposed when that scope ends.

**Important:** Do not store the scoped repository in a singleton field or use it after the scope has been disposed.

### Comparison

| Direct scoped injection | Injecting IServiceScopeFactory |
|---|---|
| Singleton captures the scoped instance. | Singleton stores a scope factory, not the scoped instance. |
| The scoped dependency can outlive its intended scope. | A fresh scope can be created for each unit of work. |
| Can cause scope validation errors or lifetime bugs. | Keeps the scoped dependency inside an explicit lifetime boundary. |
| Avoid this design. | Use when a singleton genuinely needs scoped work. |

## Using Scoped Services in Background Services

A hosted service / `BackgroundService` is registered as a singleton. There is no automatic HTTP request scope for its background execution.

When it needs scoped dependencies, create a scope for the unit of work. For asynchronous operations, use `CreateAsyncScope()` and `await using`.

```csharp
public sealed class OrderWorker : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public OrderWorker(IServiceScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await using var scope = _scopeFactory.CreateAsyncScope();

            var processor = scope.ServiceProvider
                .GetRequiredService<IOrderProcessor>();

            await processor.ProcessPendingOrdersAsync(stoppingToken);

            await Task.Delay(
                TimeSpan.FromSeconds(10),
                stoppingToken);
        }
    }
}
```

Registration:

```csharp
builder.Services.AddScoped<IOrderProcessor, OrderProcessor>();
builder.Services.AddHostedService<OrderWorker>();
```

Each iteration creates a scope, resolves the processor within that scope and disposes the scope after processing. The next iteration gets a new scoped instance.

**Practical rule:** Create the scope at the boundary of the work that needs it. Do not create one scope for the entire lifetime of a long-running worker unless that long lifetime is genuinely intended.

## Scope Validation

Scope validation helps detect invalid lifetime combinations.

- In development, the default host setup enables scope validation.
- It detects scoped services resolved from the root provider and scoped services injected into singletons.
- You can also enable validation explicitly when building a service provider in tests or custom hosting code.

**Interview takeaway:** A Singleton should not capture a Scoped service. Inject `IServiceScopeFactory` into the Singleton, create a scope when scoped work is needed, resolve the service from that scope, and dispose the scope when finished.

## Quick Reference

| Question | Remember |
|---|---|
| Is Scoped the same as per request? | In a typical ASP.NET Core web app, the request creates a scope; more generally, Scoped means one instance per DI scope. |
| Can a Scoped service depend on a Singleton? | Yes. |
| Can a Singleton directly depend on a Scoped service? | No; it creates a lifetime mismatch. |
| Is IServiceScopeFactory safe to inject into a Singleton? | Yes. It is registered as a Singleton. |
| Where should a scoped service be resolved? | From the `ServiceProvider` of an active scope. |
| What is a captive dependency? | A longer-lived service holds a shorter-lived dependency beyond its intended lifetime. |

## Hosting and Program.cs

ASP.NET Core applications run on the **Generic Host** infrastructure, which provides application lifetime management, configuration, logging and dependency injection. The web host adds the HTTP server and web application pipeline.

From .NET 6 onward, new templates commonly use the **minimal hosting model** in Program.cs. A separate Startup.cs class is optional; it can still be used when a team prefers that organization.

### Typical Program.cs structure

    var builder = WebApplication.CreateBuilder(args);

    // Register framework and application services.
    builder.Services.AddControllers();
    builder.Services.AddDbContext<AppDbContext>();

    var app = builder.Build();

    // Configure middleware and endpoints.
    app.UseHttpsRedirection();
    app.UseAuthentication();
    app.UseAuthorization();

    app.MapControllers();

    app.Run();

### Main stages

| Stage | Purpose |
|---|---|
| CreateBuilder | Sets up host defaults, configuration, logging and DI. |
| builder.Services | Registers application and framework services. |
| Build | Builds the configured application. |
| Use... | Adds middleware to the HTTP pipeline. |
| Map... | Maps routes/endpoints to handlers. |
| Run | Starts the web application and its server. |

## Middleware and Request Pipeline

**Middleware** is software composed into the HTTP request/response pipeline. Each middleware can inspect or modify the request, call the next middleware, short-circuit the pipeline, or process the response on the way back.

Example:

    app.Use(async (context, next) =>
    {
        Console.WriteLine("Before next middleware");
        await next();
        Console.WriteLine("After next middleware");
    });

Middleware order matters. A simplified common arrangement is:

    app.UseExceptionHandler("/error");
    app.UseHttpsRedirection();
    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();
    app.MapControllers();

- Exception handling should be early enough to catch failures from later middleware.
- Authentication establishes the caller's identity.
- Authorization evaluates whether the caller is allowed to access the resource.
- Endpoint mapping connects matched routes to controllers or handlers.

Use the middleware order required by the application features; the complete pipeline can include CORS, static files, session, antiforgery and other middleware.

## Controllers and Minimal APIs

### Controllers / Web API

Controllers group endpoint actions into classes. Attribute routing defines the URL and HTTP verb.

    [ApiController]
    [Route("api/[controller]")]
    public class ProductsController : ControllerBase
    {
        [HttpGet("{id:int}")]
        public IActionResult Get(int id)
        {
            return Ok(new { Id = id });
        }
    }

- [ApiController] enables API-specific behaviours such as automatic model-validation responses.
- [Route] defines a route template.
- [HttpGet], [HttpPost], [HttpPut] and [HttpDelete] associate actions with HTTP methods.
- Controller actions return IActionResult, ActionResult<T> or another supported result type.

### Minimal API

Minimal APIs define endpoints directly on the application builder.

    app.MapGet("/api/hello", () => Results.Ok("Hello from Minimal API"));

They are useful for small services and focused endpoints. Minimal APIs can also be organized into endpoint extension methods or route groups as applications grow.

## Configuration and Logging

### Configuration

ASP.NET Core configuration can read values from sources such as appsettings.json, environment variables, command-line arguments and registered configuration providers.

    var setting = builder.Configuration["AppSettings:Key"];

For typed settings, bind a configuration section to an options class and register it through the options pattern. Keep secrets out of source-controlled configuration files; use an approved secret store or environment-specific secret mechanism.

### Logging

Use the built-in logging abstraction through ILogger<T>:

    public class ProductService
    {
        private readonly ILogger<ProductService> _logger;

        public ProductService(ILogger<ProductService> logger)
        {
            _logger = logger;
        }
    }

Logging providers determine where log events are written, for example console, debug output or an external telemetry platform.

## Dependency Injection Patterns

### Constructor injection

Constructor injection is the normal preferred approach for required dependencies:

    public class ProductsController : ControllerBase
    {
        private readonly IProductService _service;

        public ProductsController(IProductService service)
        {
            _service = service;
        }
    }

### Action-parameter injection

For a dependency used by only one MVC action, ASP.NET Core supports [FromServices] on the action parameter:

    public IActionResult Export(
        [FromServices] IExportService exportService)
    {
        return Ok(exportService.Export());
    }

Prefer constructor injection for required dependencies used across a class. Action-parameter injection can be useful for an occasional dependency.

**Correction:** Do not assume the built-in DI container automatically performs arbitrary property injection on every class. Use supported framework injection points or constructor injection rather than relying on a public property being populated automatically.
