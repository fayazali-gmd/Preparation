# ASP.NET Core Revision Handbook

Quick revision for ASP.NET Core dependency injection and service lifetimes.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [DI Lifetimes](#di-lifetimes) | Transient, Scoped and Singleton. |
| [Lifetime Mismatch](#lifetime-mismatch) | Captive dependencies and the risks of injecting Scoped into Singleton. |
| [IServiceScopeFactory](#iservicescopefactory) | Safe scope creation and background-service usage. |
| [Interview Questions](#interview-questions) | Concise answers for common DI lifetime questions. |
| [Hosting and Program.cs](#hosting-and-programcs) | Generic Host and minimal hosting model. |
| [Middleware and Endpoints](#middleware-and-endpoints) | Pipeline order, controllers, routing and Minimal APIs. |
| [Configuration and Logging](#configuration-and-logging) | App configuration and ILogger. |
| [2019 interview topic checklist](#interview-gaps-from-the-2019-guide) | Key concepts from the older ASP.NET Core interview guide, with current terminology. |
| [Interview Q&A](Interview-QA.md) | Detailed topic-wise interview questions and concise answers. |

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

## Hosting and Program.cs

- **Generic Host:** Provides DI, configuration, logging and application lifetime management.
- **Minimal hosting model:** Common Program.cs style from .NET 6+; Startup.cs is optional.
- **CreateBuilder:** Sets up default host services and configuration.
- **builder.Services:** Registers dependencies.
- **Build:** Builds the application.
- **Use:** Adds middleware.
- **Map:** Registers routes/endpoints.
- **Run:** Starts the application.

Typical flow:

    var builder = WebApplication.CreateBuilder(args);
    builder.Services.AddControllers();

    var app = builder.Build();
    app.UseAuthentication();
    app.UseAuthorization();
    app.MapControllers();
    app.Run();

## Middleware and Endpoints

**Middleware** processes requests in a pipeline. It can call the next middleware or short-circuit.

Typical ordering includes exception handling early, followed by routing, authentication, authorization and endpoint mapping. Exact order depends on configured features.

### Controllers vs Minimal APIs

- **Controller:** Class-based endpoints with attributes such as [ApiController], [Route] and [HttpGet].
- **Minimal API:** Endpoint mapping directly on the app, for example app.MapGet("/health", () => "OK").

## Configuration and Logging

- **Configuration:** Reads appsettings.json, environment variables, command-line arguments and providers.
- **ILogger<T>:** Application logging abstraction.
- Avoid putting production secrets into source-controlled settings files.

### Additional interview questions

9. **What is Program.cs in modern ASP.NET Core?**  
   It is the application entry point where the host is built, services are registered, middleware is configured, routes are mapped and the app is started.

10. **What is middleware?**  
    A component in the HTTP pipeline that can inspect or modify requests/responses, call the next component or stop processing.

11. **Why does middleware order matter?**  
    Each component sees the request in registration order and the response in reverse order. Authentication must run before authorization, and exception handling should be placed early enough to catch downstream failures.

12. **What is the difference between controllers and Minimal APIs?**  
    Controllers organize endpoints into classes and action methods; Minimal APIs map routes directly to handlers with less ceremony.

13. **What is the purpose of appsettings.json?**  
    It stores application configuration values. Environment variables and other providers can override settings based on configuration precedence.

14. **What is the recommended DI approach in controllers?**  
    Constructor injection for required services. [FromServices] can inject a dependency into an action parameter when it is only needed there.

## Interview Gaps from the 2019 Guide

| Topic | Quick recall |
|---|---|
| Middleware | Request/response pipeline components; Use continues, Run terminates, Map branches by path, MapWhen branches by predicate. |
| Middleware order | Exception handling early; routing before endpoint execution; authentication before authorization; CORS placed according to endpoint routing requirements. |
| Endpoint routing | UseRouting selects an endpoint; mapped endpoint executes later in the pipeline. |
| Static files | Usually served from wwwroot with UseStaticFiles; sensitive files need explicit protection. |
| Swagger/OpenAPI | OpenAPI describes HTTP APIs; Swagger UI is an interactive API explorer. |
| Session | Cache-backed ephemeral state; browser stores a session ID cookie, not the server-side session values. |
| Distributed cache | Required as session backing store; shared cache needed for multi-instance deployments. |
| launchSettings.json | Local development launch profiles; not a production configuration source. |
| appsettings.json | Baseline configuration; environment-specific files and later providers can override values. |
| Areas | Group related MVC controllers/views by functional area; include area route value in links. |
| Tag Helpers | HTML-like Razor attributes such as asp-for and asp-action. |
| HTML Helpers | C# methods such as Html.TextBoxFor. |
| Razor Pages | Page-focused model with handlers such as OnGet and OnPost. |
| Partial View | Reusable markup; caller supplies the model. |
| View Component | Reusable UI section with its own DI-backed logic; not a controller action. |
| Model binding | Maps route, query, form, body, header and file values to parameters/models. |
| [ApiController] | Enables API conventions, attribute routing and automatic 400 on invalid model state. |
| Validation | DataAnnotations, custom attributes, IValidatableObject and domain validation. |
| Localization | Resource files, supported cultures, RequestLocalizationMiddleware and IStringLocalizer. |
| Exception handling | Detailed Developer Exception Page only in Development; centralized safe errors in Production. |
| IExceptionHandler | Current abstraction for central exception handling; register with AddExceptionHandler and use UseExceptionHandler. |
| Logging | ILogger<T>, structured message templates, scopes and levels Trace through Critical plus None. |
| Filters | Authorization, Resource, Action, Exception and Result filters within MVC; middleware is broader. |
| Authentication | Establishes caller identity. |
| Authorization | Checks permissions using roles, claims or policies. |
| CORS | Browser cross-origin response policy; not authentication or API authorization. |
| CSRF | Protect cookie-authenticated browser requests with antiforgery protection/tokens. |
| HTTPS | Use HTTPS redirection; HSTS tells browsers to prefer HTTPS on future visits. |
| Unit vs integration test | Isolated code behaviour vs multiple components running together. |
| WebApplicationFactory | Boots the app with a test host and HttpClient for HTTP integration tests. |
| Kestrel | Default, cross-platform server. |
| IIS in-process | App runs inside IIS worker process. |
| IIS out-of-process | IIS proxies to an app running on Kestrel. |
| HTTP.sys | Windows-only HTTP server with selected OS-integrated features. |
| .NET support | .NET 10 LTS and .NET 11 STS are supported at Dec 31, 2026; .NET 8 ended support Nov 10, 2026. |

### Version corrections to remember

- The source guide was released between 2018 and 2019 and covers ASP.NET Core 1.0–3.0. Its Startup.cs, Configure and ConfigureServices examples are historical patterns, not the default layout for new applications.
- The minimal hosting model using WebApplication.CreateBuilder and WebApplication is standard in current templates; a separate Startup class remains optional.
- Endpoint routing replaced older routing patterns. Avoid treating UseMvc or old middleware ordering examples as the default for current apps.
- Session requires a cache backing store and should hold only ephemeral data.
- [ApiController] can automatically return HTTP 400 for model validation errors.
- IExceptionHandler is a modern centralized exception-handling abstraction.
- Use WebApplicationFactory/TestServer for HTTP-level integration tests.
- Kestrel is the default cross-platform server; IIS hosting supports in-process and out-of-process models.
- .NET 8 is out of support as of November 10, 2026. Plan a supported runtime upgrade; don't change a target framework without testing compatibility.

See [Interview-QA.md](Interview-QA.md) for concise answers and code examples.

## API Security and Rate Limiting

- Authentication verifies identity; authorization checks permissions for the requested resource/action.
- Use HTTPS/TLS, validated inputs, parameterized queries, secure secret storage, least privilege and safe logging.
- Apply quotas and throttling to protect APIs from abuse and traffic spikes.
- **429 Too Many Requests** indicates the client exceeded a rate limit; provide retry guidance when appropriate.

| Algorithm | Quick recall |
|---|---|
| Token bucket | Tokens refill at a fixed rate; each request consumes one. Allows bursts up to bucket capacity. |
| Leaky bucket | Smooths incoming requests to a steady processing rate; excess requests wait or are rejected. |
| Fixed window | Counter resets at each fixed interval; simple but allows boundary bursts. |
| Sliding window log | Counts timestamps in the rolling interval; accurate but stores request history. |
| Sliding window counter | Estimates rolling usage from adjacent fixed-window counters. |

For multi-instance APIs, consider a shared limiter; independent per-instance limits can multiply the effective quota.
