# ASP.NET Core Interview Q&A — Modern, Version-Aware Notes

Concise answers based on the subject index in the supplied **2019 ASP.NET Core Interview Questions & Answers** PDF. The uploaded copy contains the front matter and topic index for a book covering ASP.NET Core 1.0–3.0, rather than the complete answer chapters. These notes are independently written and update the terminology for modern ASP.NET Core.

> **Version context:** As of December 31, 2026, .NET 10 is LTS and .NET 11 is STS. .NET 8 support ended November 10, 2026. Verify the target runtime and installed packages before applying version-specific details.

For practical backend case studies, see [Scenario-Based.md](Scenario-Based.md).

## ASP.NET Core fundamentals

### 1. What is ASP.NET Core?

ASP.NET Core is Microsoft's cross-platform, open-source framework for building web apps, HTTP APIs, real-time services and server-rendered applications on .NET.

### 2. What are important ASP.NET Core features?

It provides a high-performance server pipeline, built-in dependency injection, configuration and logging abstractions, endpoint routing, middleware, hosting integration, authentication/authorization, API and Razor UI frameworks, and cross-platform deployment.

### 3. What is a metapackage?

A metapackage is a package that references a collection of related packages so an application can consume a framework feature set through a single package reference. Modern .NET uses the shared framework and SDK/project system extensively; avoid relying on old ASP.NET Core 2.x metapackage instructions for current projects.

### 4. Can ASP.NET Core run on the full .NET Framework?

Older ASP.NET Core versions had limited support for .NET Framework. Modern ASP.NET Core releases target modern .NET (for example, net10.0 or net11.0); they do not target .NET Framework 4.x as the current application platform.

### 5. What is the difference between ASP.NET Framework and ASP.NET Core?

ASP.NET Framework is the older Windows/.NET Framework web stack. ASP.NET Core is a redesigned, cross-platform, modular framework with a unified middleware pipeline, built-in DI abstractions, modern hosting and support for current .NET releases.

### 6. What is the purpose of Program.cs?

Program.cs is the application's entry point. It configures the host, registers services, builds the app, configures middleware, maps endpoints and starts the server.

### 7. What happened to Startup.cs, ConfigureServices and Configure?

They remain recognizable in older projects and can still be used with compatible hosting approaches, but new templates generally use the minimal hosting model:

- Register services through builder.Services.
- Build with builder.Build().
- Configure middleware and endpoints on the resulting WebApplication.

### 8. What is the difference between the Generic Host and WebApplication?

The Generic Host provides application lifetime management, DI, configuration, logging and hosted services. WebApplication is the recommended web-app host abstraction built on those foundations and adds web-specific configuration with less ceremony.

### 9. What is Kestrel?

Kestrel is ASP.NET Core's default, cross-platform HTTP server. It can host an application directly or sit behind a reverse proxy such as IIS or Nginx.

### 10. What is the purpose of launchSettings.json?

It defines local development launch profiles such as application URLs, environment variables and whether to launch a browser. It is developer tooling configuration, not a substitute for production environment configuration.

## Middleware and routing

### 11. What is middleware?

Middleware is a component in the HTTP request/response pipeline. It can inspect or change a request, call the next middleware, change the response or short-circuit the pipeline.

### 12. What is the difference between Use, Run and Map?

- Use adds middleware that can call the next component.
- Run adds terminal middleware; it doesn't call next.
- Map creates a branch based on a path prefix.
- MapWhen creates a branch when a predicate is true.

### 13. Why does middleware order matter?

Requests flow through middleware in registration order and responses unwind in reverse order. A component can depend on state established by earlier middleware, so the order can change behaviour or break security.

### 14. What is a common middleware order for an API?

A common pattern is exception handling, HTTPS redirection, static files if needed, routing, CORS, authentication, authorization and endpoint mapping. Session, antiforgery and other middleware must be placed according to their requirements. There is no single universal order for every application.

### 15. What is the difference between UseRouting and endpoint mapping?

UseRouting performs route matching and selects an endpoint. MapControllers, MapRazorPages, MapGet and related mapping methods register endpoints for execution later in the pipeline.

### 16. What does Static File Middleware do?

UseStaticFiles serves files from the configured web root, commonly wwwroot, and can short-circuit the pipeline after returning a file. Do not assume static file requests automatically receive controller authorization checks.

### 17. What is the difference between conventional and attribute routing?

Conventional routing defines patterns centrally, such as {controller}/{action}/{id?}. Attribute routing declares routes on controllers/actions using attributes such as [Route] and [HttpGet]. API controllers commonly use attribute routing.

### 18. What is endpoint routing?

Endpoint routing is the routing system that matches requests to endpoints separately from endpoint execution. It allows middleware such as authorization to inspect the selected endpoint metadata before the endpoint runs.

### 19. What is a route constraint?

A route constraint restricts which values match a route parameter, for example {id:int} or {id:guid}. It helps route selection; it is not a substitute for validating business input.

### 20. What are Map and MapWhen used for?

Map branches the pipeline for a matching path prefix. MapWhen branches based on an arbitrary predicate, such as a request header or other HttpContext condition.

## API, Swagger and endpoint concepts

### 21. What is Swagger/OpenAPI?

OpenAPI is a machine-readable description of an HTTP API's paths, operations, parameters, schemas and responses. Swagger UI is an interactive web interface that can render an OpenAPI document and send test requests.

### 22. What is the difference between a controller API and a Minimal API?

Controllers group endpoints into classes and action methods with attributes and MVC features. Minimal APIs map routes directly to delegates/handlers and reduce ceremony for focused endpoints. Both support DI, routing, authorization and OpenAPI integration.

### 23. What does [ApiController] provide?

It enables API-specific conventions including attribute-routing requirements, binding-source inference and automatic HTTP 400 responses when model validation fails.

## Session and configuration

### 24. How do you enable Session in ASP.NET Core?

Register a cache implementation and session services, then add session middleware before endpoints that need it.

```csharp
builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(20);
    options.Cookie.HttpOnly = true;
    options.Cookie.IsEssential = true;
});

var app = builder.Build();
app.UseRouting();
app.UseSession();
app.MapControllers();
```

### 25. Where is session data stored?

The browser holds a cookie containing a session identifier. Session values are stored in a server-side cache. For multiple app instances, use a shared distributed cache rather than per-process memory cache.

### 26. Is Session suitable for critical data?

No. Session is considered ephemeral and should not be the system of record. Store durable business data in a database; use session only for small, short-lived user-specific state.

### 27. What are appsettings.json and environment-specific settings?

appsettings.json holds baseline configuration. Files such as appsettings.Production.json can override values for a given environment. Environment variables and command-line configuration can override earlier providers according to configuration precedence.

### 28. What is the difference between appsettings.json and launchSettings.json?

appsettings.json is application configuration consumed by the running application. launchSettings.json primarily defines local development launch profiles and is not a production deployment configuration source.

## Areas, Razor and UI rendering

### 29. What is an Area?

An Area groups related MVC controllers and views into a functional section, such as Admin or Billing. Area route values are used when resolving URLs and links.

### 30. What is the difference between Tag Helpers and HTML Helpers?

Tag Helpers use HTML-like attributes and elements in Razor, such as asp-for or asp-action. HTML Helpers are C# method calls such as Html.TextBoxFor. Both generate HTML; Tag Helpers often keep Razor markup closer to ordinary HTML.

### 31. What are Razor Pages?

Razor Pages is a page-focused server-rendered UI model. Each page commonly has a .cshtml file and an associated PageModel with handlers such as OnGet, OnPost and asynchronous variants.

### 32. What are Partial Views?

Partial views are reusable Razor markup fragments rendered from another view or page. They receive the model or view data from the caller and are best kept focused on rendering.

### 33. What is a View Component?

A View Component is a reusable UI section with its own rendering logic, parameters and dependency injection. Unlike a partial view, it can run logic to prepare its own data. It is not an MVC controller action.

### 34. What is a Razor Class Library?

A Razor Class Library (RCL) packages reusable Razor UI assets, pages, views, components or related resources into a class library that can be referenced by web applications.

## Model binding and validation

### 35. What is model binding?

Model binding maps incoming HTTP data to action parameters or model properties. Data can come from route values, query strings, form fields, request bodies, headers and uploaded files.

### 36. What are common binding attributes?

- [FromRoute] reads route values.
- [FromQuery] reads query-string values.
- [FromForm] reads form fields.
- [FromBody] reads the request body, commonly JSON.
- [FromHeader] reads a request header.
- [FromServices] resolves a dependency from DI for a supported action parameter.

### 37. What is ModelState?

ModelState stores model-binding and validation information, including errors. MVC controllers can check ModelState.IsValid when automatic API validation behaviour is not being used.

### 38. How does [ApiController] affect validation?

For controllers marked with [ApiController], invalid model state automatically triggers an HTTP 400 response, commonly represented by ValidationProblemDetails. In that case, manually checking ModelState.IsValid in every action is usually unnecessary.

### 39. How do you implement custom validation?

Use a custom ValidationAttribute for a reusable single-field rule, IValidatableObject for model-level validation, or a dedicated validator/application service for complex business rules. Keep business invariants in the domain/application layer as appropriate.

## Localization, errors and logging

### 40. What is globalization vs localization?

Globalization designs an app to work with different cultures and regional formats. Localization supplies culture-specific resources such as translated text and localized messages.

### 41. How does localization work in ASP.NET Core?

Configure supported cultures and RequestLocalizationOptions, add RequestLocalizationMiddleware, store strings in resource (.resx) files and inject IStringLocalizer<T> where localized text is needed.

### 42. What is the Developer Exception Page?

It provides detailed diagnostic information during development. It should not be exposed in Production because it can reveal stack traces and internal information.

### 43. How do you handle exceptions globally?

Use exception-handling middleware such as UseExceptionHandler. Modern ASP.NET Core also supports IExceptionHandler for centralized, typed handling. Return safe responses and log diagnostic details without exposing internal errors to clients.

### 44. What is ILogger<T>?

ILogger<T> is the built-in logging abstraction for writing application logs. T identifies the logger category, commonly the class name. Logging providers determine where messages are sent.

### 45. What are the standard logging levels?

Trace, Debug, Information, Warning, Error, Critical and None. Use structured logging placeholders instead of string interpolation when recording variable values.

## Dependency injection

### 46. How does DI work in ASP.NET Core?

Services are registered in the IServiceCollection and resolved through the service provider. Controllers, middleware and other framework-managed components can request their dependencies through constructor injection or supported framework injection points.

### 47. What are the ways to register a service?

- AddTransient: new instance for each resolution.
- AddScoped: one instance per scope.
- AddSingleton: one instance for the service-provider lifetime.

### 48. How can you inject a service into an action method?

Use [FromServices] on the action parameter when the dependency is needed only by that action. Constructor injection is usually clearer for required dependencies used across the controller.

### 49. Can you access services manually from HttpContext.RequestServices?

Yes, but this is service locator access. Prefer constructor injection or [FromServices] when possible because they make dependencies explicit and easier to test.

## Security and filters

### 50. What is the difference between authentication and authorization?

Authentication establishes the caller's identity. Authorization decides whether that identity has permission to access a resource or perform an operation.

### 51. What are MVC filters?

Filters run at selected stages of the MVC pipeline. Common types are Authorization, Resource, Action, Exception and Result filters. Middleware runs more broadly for HTTP requests; filters run within MVC processing.

### 52. What is an exception filter's limitation?

Exception filters handle exceptions from MVC action invocation and related MVC stages. They do not catch every failure in the whole ASP.NET Core middleware pipeline, so centralized exception middleware is generally the preferred global error-handling layer.

### 53. What is CORS?

Cross-Origin Resource Sharing is a browser security mechanism controlled by response headers from the API. It determines whether browser JavaScript from another origin can read the response. CORS is not authentication and does not prevent direct requests from non-browser clients.

### 54. How should a CORS policy be configured?

Allow only trusted origins, methods and headers required by the frontend. Avoid combining AllowAnyOrigin with AllowCredentials. Put UseCors at the appropriate point in the routing pipeline, generally after UseRouting and before authorization/endpoint execution.

### 55. What is CSRF and how do you prevent it?

Cross-Site Request Forgery tricks a browser into sending an unwanted authenticated request. For cookie-authenticated browser flows, use framework antiforgery protection/tokens and appropriate cookie settings. APIs using bearer tokens in Authorization headers have a different CSRF exposure profile, but still require strong authentication, authorization and origin/security design.

### 56. Why enforce HTTPS and HSTS?

HTTPS encrypts traffic in transit and authenticates the server. HTTPS redirection sends HTTP requests to HTTPS. HSTS instructs browsers to use HTTPS for future requests to the host.

### 57. What is ASP.NET Core Identity?

Identity is a framework for application user/account management, sign-in, password hashing, roles, claims and related account features. It can be combined with external identity providers; it is not itself the same as an external provider.

## Testing and deployment

### 58. What is the difference between unit and integration tests?

A unit test verifies a small unit of logic in isolation. An integration test verifies collaboration between components and infrastructure, such as routing, middleware, serialization, DI and a test database.

### 59. What is WebApplicationFactory?

WebApplicationFactory<TEntryPoint>, from Microsoft.AspNetCore.Mvc.Testing, bootstraps the application in a test host and provides an HttpClient for sending requests during integration tests.

### 60. What is a mock object?

A mock is a test double that simulates a dependency and can verify how it was called. Libraries such as Moq are commonly used to isolate a unit under test from external dependencies.

### 61. What is the difference between Kestrel and HTTP.sys?

Kestrel is the default cross-platform server and is typically the general-purpose choice. HTTP.sys is Windows-only and provides certain OS-integrated features such as kernel-mode Windows authentication and port sharing.

### 62. What is IIS in-process vs out-of-process hosting?

In-process hosting runs the app inside the IIS worker process using IIS HTTP Server. Out-of-process hosting runs the app separately on Kestrel while the ASP.NET Core Module forwards requests. In-process is generally preferred for IIS-hosted apps when compatible.

### 63. What is ANCM?

The ASP.NET Core Module (ANCM) is an IIS module that integrates IIS with ASP.NET Core applications and manages the application process for in-process or out-of-process hosting.

### 64. Can ASP.NET Core run as a Windows Service?

Yes. The Generic Host can integrate with Windows Service Control Manager. Register the Windows service hosting integration and ensure the process has the required permissions, configuration and working directory.

### 65. What should you configure behind a reverse proxy?

Configure forwarded headers from trusted proxies/networks so the application can interpret the original client address, scheme and host correctly. Do not blindly trust forwarded headers from arbitrary internet clients.

## High-value corrections from the old guide

- The supplied book's release history is 2018–2019 and its introduction says it covers ASP.NET Core 1.0–3.0; its old Startup/Configure examples are not the default for current templates.
- Current templates use the minimal hosting model and WebApplication.
- Avoid obsolete UseMvc-era assumptions when working with endpoint routing.
- Do not use Session for durable or critical business data.
- [ApiController] can automatically return 400 for invalid model state.
- Middleware is the broad HTTP pipeline; MVC filters are scoped to MVC execution.
- CORS is not authentication or authorization.
- Kestrel is the default cross-platform server; IIS has in-process and out-of-process hosting models.
- .NET 8 is out of support after November 10, 2026. Plan a supported-runtime upgrade.

## Official references

- [.NET releases and support](https://learn.microsoft.com/en-us/dotnet/core/releases-and-support)
- [What's new in ASP.NET Core 10](https://learn.microsoft.com/en-us/aspnet/core/release-notes/aspnetcore-10.0)
- [Middleware](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/)
- [Hosting fundamentals](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/hosting)
- [Session and app state](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/app-state)
- [Web APIs and ApiController](https://learn.microsoft.com/en-us/aspnet/core/web-api/)
- [Model binding](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/model-binding)
- [Filters](https://learn.microsoft.com/en-us/aspnet/core/mvc/controllers/filters)
- [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization)
- [Error handling](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling)
- [CORS](https://learn.microsoft.com/en-us/aspnet/core/security/cors)
- [Antiforgery/CSRF](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery)
- [Integration tests](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests)
- [Web server implementations](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/)

## Supplemental interview questions from the C# interview material

### 66. What is the difference between AddControllers, AddControllersWithViews and AddMvc?
AddControllers registers services for controller-based APIs without Razor view support. AddControllersWithViews adds MVC controller and Razor view services. AddRazorPages registers Razor Pages services. AddMvc is the broader MVC registration API that combines controller/view and Razor Pages capabilities. Choose the smallest registration set that matches the application.

### 67. What are the three built-in DI service lifetimes?
- Transient: a new service instance each time the container resolves it.
- Scoped: one instance per DI scope; in a typical web app, one scope per HTTP request.
- Singleton: one instance for the lifetime of the root service provider/application.

Do not inject a scoped service directly into a singleton. Create an explicit scope with IServiceScopeFactory when a singleton or hosted service needs scoped work.

### 68. What is the difference between IActionResult and ActionResult<T>?
IActionResult allows an action to return different HTTP result types, but its declared signature does not express the success payload type. ActionResult<T> can return either T or an MVC action result such as NotFound(), while retaining a declared response type for API tooling and documentation.

~~~csharp
[HttpGet("{id:int}")]
public async Task<ActionResult<EmployeeDto>> Get(int id)
{
    var employee = await repository.FindAsync(id);

    if (employee is null)
        return NotFound();

    return employee;
}
~~~

### 69. How does JWT bearer authentication work, and what must the API validate?
A trusted identity provider issues a signed access token after authentication. The client sends it in the Authorization: Bearer header. The API validates the signature, issuer, audience, expiry and relevant claims before authorizing the request. A signed JWT is not encrypted by default. Avoid storing long-lived bearer tokens in browser-accessible storage without a threat-model review; localStorage is exposed to tokens-stealing XSS.

### 70. How does async/await improve API scalability?
For I/O-bound work such as database or HTTP calls, await yields control while the operation is pending, so a request thread is not blocked waiting for I/O. The continuation runs when the operation completes. For CPU-bound work, consider Task.Run only when offloading computation is appropriate; do not wrap ordinary asynchronous I/O in Task.Run. Avoid sync-over-async patterns such as .Result and .Wait in request processing.

### 71. What is the difference between ASP.NET Core middleware and classic HTTP Modules/Handlers?
ASP.NET Core middleware is an ordered, composable request/response pipeline that works with Kestrel and other supported hosting options. Classic ASP.NET HTTP Modules and Handlers belong to the System.Web/IIS-era pipeline. They are different hosting models and should not be mixed in new ASP.NET Core code.
