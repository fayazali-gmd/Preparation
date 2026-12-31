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
| [ASP.NET Core Interview Topics from the 2019 Guide](#aspnet-core-interview-topics-from-the-2019-guide) | Pipeline, routing, sessions, Razor, binding, validation, security, filters, testing and hosting. |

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

## ASP.NET Core Interview Topics from the 2019 Guide

The supplied PDF is a **2019 edition** whose introduction says it covers ASP.NET Core 1.0 through 3.0. The uploaded 17-page file contains the book's front matter and a topic index, rather than the full answer chapters. The sections below turn that index into current, independently written study notes.

### Version and support awareness

As of **December 31, 2026**:
- **.NET 11** is the current Standard Term Support (STS) release.
- **.NET 10** is the current Long Term Support (LTS) release.
- **.NET 8** reached end of support on November 10, 2026. It may continue to run, but it no longer receives Microsoft security and servicing updates.

For new production work, target a supported runtime such as .NET 10 LTS or .NET 11 STS according to the application's support and upgrade policy. For an existing .NET 8 application, plan and test an upgrade rather than changing TargetFramework without compatibility checks.

### Middleware details and request flow

Middleware components are invoked in registration order on the request path and unwind in reverse order on the response path.

| API | Behaviour |
|---|---|
| Use | Runs logic and can call the next middleware. |
| Run | Adds terminal middleware; it does not call the next component. |
| Map | Branches the pipeline based on a path prefix. |
| MapWhen | Branches when a supplied predicate is true. |
| UseWhen | Conditionally creates a branch that rejoins the main pipeline when its branch completes normally. |

Example custom middleware:

```csharp
app.Use(async (context, next) =>
{
    var started = Stopwatch.GetTimestamp();

    await next();

    var elapsed = Stopwatch.GetElapsedTime(started);
    app.Logger.LogInformation(
        "Request {Path} completed in {ElapsedMs} ms",
        context.Request.Path,
        elapsed.TotalMilliseconds);
});
```

A typical API pipeline might be:

```csharp
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();
app.UseCors("FrontendPolicy");

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
```

The exact order depends on the features used:
- Exception handling should be early enough to catch failures downstream.
- Static file middleware can serve a file and short-circuit the rest of the pipeline.
- CORS generally runs after routing and before authorization/endpoints when endpoint routing is used.
- Authentication must establish the user before authorization evaluates policies.
- Session middleware must be placed before the endpoints that read session state.
- Antiforgery middleware is required for applicable endpoint types; MVC and Razor Pages also have built-in antiforgery filters.

Do not memorize one order as universal. Read the middleware requirements for the features enabled by the application.

### Routing and endpoint routing

Routing maps an incoming URL and HTTP method to an endpoint.

- **Conventional routing** uses route patterns configured centrally, often for MVC controllers.
- **Attribute routing** uses attributes on controllers/actions, such as [Route], [HttpGet] and [HttpPost].
- **Endpoint routing** separates route matching from endpoint execution. UseRouting selects an endpoint; endpoint execution occurs later.
- Conventional and attribute routes can coexist where the application and endpoint conventions support them.
- Route constraints disambiguate routes and validate route shape (for example, int or guid); they should not replace business/input validation.

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.MapGet("/health", () => Results.Ok("Healthy"));
```

Area routes are useful for grouping large MVC applications into feature areas such as Admin or Billing. Area controllers commonly use [Area("Admin")], and route/link generation must include the area value.

### Static files, compression and Swagger/OpenAPI

- Static files are usually stored under the configured web root, commonly wwwroot. UseStaticFiles serves eligible files from that location.
- Static file middleware does not automatically apply every API authentication or authorization policy to files it serves. Protect sensitive files with an appropriate authenticated endpoint or secure storage design.
- Response compression middleware can compress eligible responses when clients advertise support; configure it deliberately and consider HTTPS compression risks for secrets mixed with attacker-controlled input.
- OpenAPI describes API operations, schemas and responses. Swagger UI is a browser interface that can display and try operations from an OpenAPI document. Do not expose an unprotected production API explorer unless intended.

### Session and application state

Session is a cache-backed, ephemeral store for small user-specific values across HTTP requests. The browser receives a session-ID cookie; the actual data is held by the server-side session store.

```csharp
builder.Services.AddDistributedMemoryCache();

builder.Services.AddSession(options =>
{
    options.Cookie.Name = ".MyApp.Session";
    options.Cookie.HttpOnly = true;
    options.Cookie.IsEssential = true;
    options.IdleTimeout = TimeSpan.FromMinutes(20);
});

var app = builder.Build();

app.UseRouting();
app.UseSession();
app.MapControllers();
```

- A distributed cache implementation is required. Distributed memory cache is suitable for a single process but is not shared between multiple app instances.
- For a server farm, use a shared distributed cache and configure Data Protection keys consistently where applicable.
- Session data is considered ephemeral. Do not store critical business records or durable user data only in session.
- Session is non-locking; concurrent requests that modify the same session can overwrite each other's changes.
- Session is not a general state mechanism for SignalR hub connections.

Other state mechanisms include query strings, cookies, TempData, cache, database storage and client-side state. Choose based on sensitivity, size, lifetime and whether the data must be durable.

### Environments and configuration files

- appsettings.json contains baseline application settings.
- appsettings.{Environment}.json provides environment-specific overrides.
- Environment variables and command-line arguments can override earlier configuration providers.
- launchSettings.json is primarily local development tooling configuration; it is not a production deployment configuration file.
- ASPNETCORE_ENVIRONMENT commonly controls the hosting environment name.
- Environment names are commonly Development, Staging and Production, but applications can define others.
- Keep credentials and production secrets out of source control. Use a secret manager, managed identity or an approved secret store.

Use the options pattern to bind related settings to a typed class, validate configuration during startup and inject IOptions<T>, IOptionsSnapshot<T> or IOptionsMonitor<T> according to the required lifetime and reload behaviour.

### Areas, Tag Helpers, Razor Pages and View Components

#### Areas

Areas partition large MVC applications into functional groups. They can have their own controllers and views. Route values and link generation should include the Area value to navigate to the correct area.

#### Tag Helpers vs HTML Helpers

| Tag Helpers | HTML Helpers |
|---|---|
| Use HTML-like elements and attributes in Razor. | Use C# method calls inside Razor expressions. |
| Often easier for designers to read alongside HTML. | Familiar in older MVC/Razor code. |
| Example: asp-for, asp-controller, asp-action. | Example: Html.TextBoxFor(), Html.ValidationMessageFor(). |

Tag Helpers are enabled in Razor views with an @addTagHelper directive, commonly in _ViewImports.cshtml. Built-in helpers include form, input, label, validation, anchor and environment helpers.

#### Razor Pages

Razor Pages is a page-focused server-rendered UI model. A PageModel handles request logic for a Razor page. Handler methods commonly include OnGet, OnPost and asynchronous variants such as OnPostAsync. Route data and form values can be bound to properties with BindProperty; SupportsGet controls whether property binding is allowed for GET requests.

#### Partial Views vs View Components

- A **partial view** renders reusable markup and receives a model from the caller. It is not designed to own substantial request/business logic.
- A **View Component** encapsulates rendering logic and can execute asynchronous work and use dependency injection. It is useful for reusable UI sections that need their own data-loading logic.
- A View Component is not an MVC controller action and does not use model binding in the same way as an action.

### Model binding and validation

Model binding maps incoming request data to action parameters or model properties. Binding sources include route values, query strings, form fields, request body, headers and uploaded files.

Common attributes:
- [FromRoute]: route values.
- [FromQuery]: query-string values.
- [FromForm]: form fields.
- [FromBody]: request body, commonly JSON.
- [FromHeader]: request headers.
- [FromServices]: a dependency resolved from DI for a controller/action parameter.

For API endpoints, [ApiController] enables API-specific conventions, including inference of binding sources and automatic HTTP 400 responses for invalid model state. It requires attribute routing.

```csharp
public sealed record CreateProductRequest(
    [Required] string Name,
    [Range(0.01, 100000)] decimal Price);

[ApiController]
[Route("api/products")]
public sealed class ProductsController : ControllerBase
{
    [HttpPost]
    public IActionResult Create(CreateProductRequest request)
    {
        // With [ApiController], invalid model state is automatically rejected.
        return CreatedAtAction(nameof(Get), new { id = 1 }, request);
    }

    [HttpGet("{id:int}")]
    public IActionResult Get(int id) => Ok(new { id });
}
```

Validation options include DataAnnotations, custom validation attributes, IValidatableObject, custom model validators and application/domain validation. Model validation does not replace business-rule checks or authorization.

### Localization and globalization

- **Globalization** makes an application handle different cultures, languages, date/number formats and calendars.
- **Localization** supplies culture-specific UI text and resources.
- Resource (.resx) files hold localized strings.
- RequestLocalizationMiddleware determines the current request culture using configured providers such as query string, cookie or Accept-Language.
- Use IStringLocalizer<T> to retrieve localized strings in application code.
- Configure supported cultures and default culture explicitly; do not rely on the server's OS culture.

### Exception handling and logging

In Development, the Developer Exception Page provides detailed diagnostic information and should not be exposed publicly in Production.

In Production, configure centralized exception handling and return safe error responses without exposing stack traces, connection strings or secrets.

Modern ASP.NET Core supports IExceptionHandler for centralized exception handling. Register the handler with AddExceptionHandler<T>() and include UseExceptionHandler() in the pipeline.

```csharp
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

var app = builder.Build();
app.UseExceptionHandler();
```

The built-in logging abstraction is ILogger<T>. Common levels are Trace, Debug, Information, Warning, Error, Critical and None. Use structured log templates:

```csharp
logger.LogInformation(
    "Order {OrderId} submitted by {UserId}",
    orderId,
    userId);
```

Avoid logging passwords, access tokens, personal data or sensitive request bodies. Log scopes can attach shared contextual properties to a group of log messages.

### Filters

Filters run at particular stages of the MVC action-invocation pipeline. They are different from middleware: middleware applies broadly to HTTP requests, while MVC filters run within MVC processing.

| Filter type | Purpose |
|---|---|
| Authorization | Runs early to enforce authorization or short-circuit an MVC request. |
| Resource | Runs around most of the remaining MVC pipeline; useful for caching or resource preparation. |
| Action | Runs before/after an action method. |
| Exception | Handles exceptions from MVC action invocation; it does not catch every exception from the entire middleware pipeline. |
| Result | Runs before/after execution of an MVC action result. |

Filter scopes can be global, controller or action level. Order can be influenced by the filter Order property and scope rules. Use async filter interfaces when asynchronous work is required.

Dependency injection in custom filters can be achieved using service-based filter mechanisms such as ServiceFilter or TypeFilter, or by registering filters globally through MVC options. Do not rely on arbitrary constructor injection into a plain attribute instance created by reflection.

### Security: authentication, authorization, HTTPS, CORS and CSRF

- **Authentication** establishes who the caller is and creates a ClaimsPrincipal.
- **Authorization** decides whether the authenticated principal may perform an action, often through roles, claims or policies.
- **HTTPS redirection** redirects HTTP requests to HTTPS. HSTS tells browsers to use HTTPS for future requests to the host.
- **CORS** controls whether browser JavaScript from another origin may read a response. Configure explicit trusted origins, methods and headers. Avoid AllowAnyOrigin together with AllowCredentials.
- **CSRF/antiforgery** protects cookie-authenticated browser requests from forged cross-site submissions by requiring an antiforgery token or applicable framework protection.
- **Identity** provides user/account management, password hashing, sign-in and related identity services. It is not the same thing as an external identity provider.
- Windows Authentication support depends on the chosen hosting server and environment.
- Keep authorization enforced by the API/server even when the frontend hides controls.

Example CORS policy:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
        policy.WithOrigins("https://app.example.com")
              .AllowAnyHeader()
              .AllowAnyMethod());
});

var app = builder.Build();
app.UseRouting();
app.UseCors("FrontendPolicy");
app.UseAuthentication();
app.UseAuthorization();
```

CORS is not an API authentication mechanism and does not stop non-browser clients from calling an endpoint.

### Unit testing and integration testing

- A **unit test** verifies a small unit of code in isolation, often replacing dependencies with fakes or mocks.
- An **integration test** verifies collaboration between multiple components, such as routing, middleware, serialization, DI and a test database.
- Common .NET test frameworks include xUnit, NUnit and MSTest.
- Moq is a popular library for creating mock dependencies.
- WebApplicationFactory<TEntryPoint> from Microsoft.AspNetCore.Mvc.Testing bootstraps the application with a test host and exposes an HttpClient for HTTP-level integration tests.
- Keep test databases and external service dependencies isolated from production.

### Deployment and hosting

| Server/hosting option | Key point |
|---|---|
| Kestrel | Default, cross-platform ASP.NET Core HTTP server. |
| IIS in-process | App runs inside the IIS worker process using the IIS HTTP Server; generally the preferred IIS hosting model. |
| IIS out-of-process | IIS forwards requests to the app running on Kestrel. |
| HTTP.sys | Windows-only server based on the HTTP Server API; useful for specific Windows features. |
| Windows Service | Runs a Generic Host application under Windows Service Control Manager. |
| Reverse proxy | Nginx, IIS or another proxy can terminate TLS, forward requests and provide edge-level features. |

When behind a reverse proxy or load balancer, configure forwarded headers only from trusted proxies/networks so the app can correctly interpret the original scheme and client address. Do not trust arbitrary forwarded headers from the public internet.

The ASP.NET Core Module (ANCM) integrates ASP.NET Core applications with IIS and supports in-process and out-of-process hosting.

### Official documentation

- [ASP.NET Core middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/)
- [Session and app state](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/app-state)
- [ASP.NET Core Web APIs](https://learn.microsoft.com/en-us/aspnet/core/web-api/)
- [Model binding](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/model-binding)
- [Filters](https://learn.microsoft.com/en-us/aspnet/core/mvc/controllers/filters)
- [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization)
- [Error handling](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling)
- [CORS](https://learn.microsoft.com/en-us/aspnet/core/security/cors)
- [Antiforgery and CSRF](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)
- [Integration testing](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)
- [Web server implementations](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/)
- [.NET release and support policy](https://learn.microsoft.com/en-us/dotnet/core/releases-and-support)

## API Rate Limiting

Rate limiting controls how many requests a client, user or API key can make within a defined period. It protects service capacity, reduces abuse and helps distribute resources fairly.

Common algorithms:

| Algorithm | How it works | Trade-off |
|---|---|---|
| Fixed window counter | Counts requests in fixed intervals and resets at each boundary. | Simple, but bursts can occur across adjacent window boundaries. |
| Sliding window log | Stores request timestamps and counts those inside the rolling interval. | Accurate, but timestamp storage can be expensive. |
| Sliding window counter | Estimates a rolling count using current and previous window counters. | Lower storage than a full log, with an approximation. |
| Token bucket | Tokens refill at a configured rate; each request consumes a token. | Allows controlled bursts up to bucket capacity. |
| Leaky bucket | Queues or processes requests at a steady rate; excess requests are delayed or rejected. | Smooths traffic, but may add queueing latency. |

ASP.NET Core provides rate-limiting middleware and endpoint policies. Configure limits deliberately, apply policies by endpoint or identity where appropriate, and return a clear 429 Too Many Requests response when a client exceeds its quota. Distributed deployments may need a shared/distributed limiter so each instance does not enforce an isolated full quota.

## API Security Checklist

- **Authentication:** verify who is calling the API; use a suitable token-based scheme such as OAuth 2.0 / OpenID Connect where applicable.
- **Authorization:** check what the authenticated identity is allowed to do, including resource-level access.
- **Transport security:** require HTTPS/TLS to protect data in transit.
- **Input validation:** validate types, ranges, formats and business rules; use parameterized database access to prevent SQL injection.
- **Secrets:** store signing keys, credentials and connection secrets in a secure secret store; rotate them appropriately.
- **Abuse protection:** apply rate limits, quotas, request-size limits and monitoring.
- **API gateway:** centralize routing and cross-cutting policies such as authentication, throttling and telemetry when the architecture needs it.
- **Logging:** record security-relevant events without logging passwords, access tokens or sensitive payloads.


## Browser Cookies: First-Party and Third-Party

- **First-party cookie:** set in the context of the site the user is visiting; commonly used for login/session continuity, preferences and shopping-cart state.
- **Third-party cookie:** set in a context associated with a different site/domain, often through embedded third-party content or scripts; historically used for cross-site advertising and tracking.
- Cookie availability is affected by browser privacy controls and cookie attributes/policies. Do not assume third-party cookies are universally available.
- For authentication/session cookies, use appropriate security attributes such as `HttpOnly`, `Secure` and a suitable `SameSite` policy.
