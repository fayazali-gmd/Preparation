# ASP.NET MVC 5 Learning Handbook

Topic-wise notes based on the supplied ASP.NET MVC interview book, with classic ASP.NET MVC 5 / Web API 2 examples and clear warnings where the source material is dated.

> **Framework boundary:** This handbook covers classic ASP.NET MVC 5 and ASP.NET Web API 2 on the .NET Framework / System.Web stack. It is not the same framework as ASP.NET Core MVC. For new cross-platform development, use ASP.NET Core; see the separate [ASP.NET Core handbook](../ASP.NET-Core/Learning.md).

## Table of Contents

| Topic | Coverage |
|---|---|
| [MVC and application architecture](#mvc-and-application-architecture) | MVC, MVP, MVVM, DDD, layered architecture and ViewModels. |
| [Classic MVC request pipeline](#classic-mvc-request-pipeline) | Routing, controller creation, model binding, filters and result rendering. |
| [Routing](#routing) | Conventional routes, attribute routes, constraints and Areas. |
| [Views and Razor](#views-and-razor) | View engines, layouts, sections and rendering. |
| [Helpers and AJAX](#helpers-and-ajax) | HTML/URL helpers, AJAX and CORS. |
| [Data passing and action results](#data-passing-and-action-results) | ViewData, ViewBag, TempData, Session and ActionResult types. |
| [Model binding and validation](#model-binding-and-validation) | Data annotations, ModelState, XSS and over-posting. |
| [Assets and partial rendering](#assets-and-partial-rendering) | CDN, bundling, partial views, child actions, Areas and scaffolding. |
| [Filters and authentication](#filters-and-authentication) | Filter order, Forms Authentication and authorization. |
| [Caching](#caching) | Output caching, donut and donut-hole caching. |
| [IoC, DI and testing](#ioc-di-and-testing) | DIP, IoC, injection patterns, TDD and tests. |
| [ASP.NET Web API 2](#aspnet-web-api-2) | REST, SOAP, WCF, routing, formatters and request binding. |
| [Legacy-to-modern migration notes](#legacy-to-modern-migration-notes) | Classic MVC compared with ASP.NET Core. |

---

## MVC and application architecture

### MVC pattern

MVC means **Model–View–Controller**. It separates responsibilities:
- **Model:** application/domain data and rules. In a layered application, keep business logic and data access appropriately separated.
- **View:** presents data to the user.
- **Controller:** receives the HTTP request, coordinates application work and chooses a result.

A typical request is routed to a controller/action, input is bound, application logic runs, and the action returns a result such as a view, JSON response or redirect.

MVC is a presentation-layer pattern. It does **not** replace business-layer or data-access-layer separation.

### MVC vs three-tier architecture

| MVC | Three-tier / layered architecture |
|---|---|
| Separates presentation responsibilities into Model, View and Controller. | Separates presentation, business and data-access responsibilities. |
| Focuses on how a UI request is handled. | Focuses on separation of application layers. |
| Commonly represents the presentation layer of a larger application. | Can contain an MVC presentation layer. |

They can be used together; they are not competing alternatives.

### MVP and MVVM

| Pattern | Main roles | Main idea |
|---|---|---|
| MVC | Model, View, Controller | Controller coordinates requests and application work. |
| MVP | Model, View, Presenter | Presenter handles presentation logic through a view contract. |
| MVVM | Model, View, ViewModel | ViewModel exposes state/commands, often with data binding. |

MVP and MVVM are useful interview comparisons, but they are not the architecture that MVC controllers implement.

### Domain-Driven Design (DDD)

DDD is an approach to modelling complex business domains. Common building blocks include:
- **Entity:** has a unique identity.
- **Value Object:** described by its values rather than identity; often immutable.
- **Aggregate:** a consistency boundary containing related domain objects.
- **Aggregate Root:** the main entry point through which an aggregate is changed.
- **Repository:** abstraction for retrieving and persisting aggregates.
- **Domain Service:** business operation that does not naturally belong to one entity/value object.

DDD is not a Microsoft framework or database technology.

### ViewModel

A ViewModel is a presentation-specific object shaped for a view or API contract. It can combine values from multiple domain objects, contain display-only properties, and carry validation rules appropriate to the input form.

Prefer a dedicated ViewModel/DTO over binding a database entity directly from an untrusted request. This helps prevent over-posting and keeps the UI contract separate from persistence.

---

## Classic MVC request pipeline

The classic System.Web MVC pipeline is different from ASP.NET Core middleware and endpoint routing.

Simplified flow:

1. IIS / ASP.NET pipeline receives the request.
2. Routing matches the URL and produces route values.
3. MVC creates the controller through the controller factory.
4. The action invoker selects the action.
5. Model binding converts request values into parameters/model properties.
6. Applicable authentication, authorization and action filters run.
7. The action executes and returns an ActionResult.
8. Result filters run around result execution.
9. For a ViewResult, the view engine finds and renders the view.
10. MVC sends the HTTP response.

This is an interview-level summary; the internal framework pipeline contains additional stages.

### Common action results

An action can return a full view, partial view, JSON, text, a file, a redirect or an HTTP status result. It does not have to render HTML.

---

## Routing

Routing maps an incoming URL to route values and, in MVC, typically a controller/action.

### Conventional routing

Classic MVC 5 commonly registers routes in RouteConfig.cs and calls RegisterRoutes during Application_Start in Global.asax.

~~~csharp
public static void RegisterRoutes(RouteCollection routes)
{
    routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

    routes.MapRoute(
        name: "Default",
        url: "{controller}/{action}/{id}",
        defaults: new
        {
            controller = "Home",
            action = "Index",
            id = UrlParameter.Optional
        });
}
~~~

Examples:
- / uses the default Home/Index.
- /Products/Details/10 maps to ProductsController.Details with id = 10.
- /Products uses the default action if configured for that route.

Put specific routes before broad catch-all routes where route patterns overlap. Route names must be unique.

### Attribute routing

MVC 5 attribute routing uses route attributes on controllers/actions. It is enabled through MapMvcAttributeRoutes().

~~~csharp
public static void RegisterRoutes(RouteCollection routes)
{
    routes.MapMvcAttributeRoutes();

    routes.MapRoute(
        name: "Default",
        url: "{controller}/{action}/{id}",
        defaults: new
        {
            controller = "Home",
            action = "Index",
            id = UrlParameter.Optional
        });
}
~~~

~~~csharp
[RoutePrefix("products")]
public class ProductsController : Controller
{
    [Route("")]
    public ActionResult Index() => View();

    [Route("{id:int:min(1)}")]
    public ActionResult Details(int id) => View();
}
~~~

Attribute routing is useful when URL structure is resource-oriented or does not fit a simple controller/action convention.

### Route constraints

Constraints restrict which values can match a route parameter, for example int, guid, min, max, length, range and regex.

A route constraint helps route selection; it is not a replacement for validating business input.

### Routing vs URL rewriting

- **Routing** maps a URL to an application route/controller/action without requiring a physical file at that URL.
- **URL rewriting** changes the URL according to rewrite rules.
- A rewrite can alter the request URL; a redirect sends a response telling the browser to make another request.

### Areas

Areas organize a large classic MVC application into functional sections such as Admin, Billing or Support. Each area can have its own controllers and views.

The usual registration method is AreaRegistration.RegisterAllAreas() from Application_Start. Area routes and links should include the correct area value to avoid ambiguous routing.

---

## Views and Razor

### View engine

A view engine locates and renders a view. Classic MVC 5 supports Razor and the Web Forms (.aspx) view engine, and exposes extensibility through IViewEngine. Razor is the common choice in MVC 5 applications.

Custom view engines are rarely required for ordinary applications; use the built-in Razor engine unless a real rendering requirement justifies custom infrastructure.

### Razor syntax

Razor uses @ to transition from markup to C#.

~~~cshtml
@model ProductViewModel

<h2>@Model.Name</h2>
<p>@Model.Price.ToString("C")</p>

@if (Model.IsAvailable)
{
    <span>Available</span>
}
~~~

Razor HTML-encodes ordinary output by default. Avoid Html.Raw() for untrusted or unsanitized content.

### Layouts and sections

A layout provides the shared page structure, similar to a Web Forms master page.

~~~cshtml
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.Title</title>
</head>
<body>
    @RenderBody()
    @RenderSection("scripts", required: false)
</body>
</html>
~~~

- RenderBody() renders the main content of the child view; a layout normally has one RenderBody placeholder.
- RenderSection() renders a named section supplied by a child view.
- A section is required by default; use required: false to make it optional.
- A child view can only define sections that the layout knows how to render.

~~~cshtml
@section scripts {
    <script src="~/Scripts/page.js"></script>
}
~~~

### RenderPage and partial views

RenderPage() includes another Razor page at a location in the current page/layout. A partial view is usually the better abstraction for reusable model-driven markup.

### _ViewStart.cshtml

_ViewStart.cshtml runs before views in its scope and is commonly used to set a default Layout. A view can override the Layout property when it needs a different layout.

---

## Helpers and AJAX

### HTML Helpers

HTML Helpers are HtmlHelper methods that generate HTML markup.

Examples:
- Html.TextBoxFor(...)
- Html.EditorFor(...)
- Html.DisplayFor(...)
- Html.LabelFor(...)
- Html.ValidationMessageFor(...)
- Html.ValidationSummary()
- Html.BeginForm(...)
- Html.ActionLink(...)

Strongly typed For helpers use lambda expressions to bind UI elements to model properties and integrate with metadata/validation.

### URL Helpers

- Url.Action() generates a URL to a controller action.
- Url.RouteUrl() generates a URL for a named route.
- Url.Content("~/...") resolves an application-relative path.

Prefer URL helpers over hard-coded internal URLs so route changes do not require manual updates throughout the views.

### AJAX Helpers and unobtrusive AJAX

Classic MVC AJAX helpers can render links/forms with data-ajax-* attributes. The unobtrusive AJAX script reads these attributes and uses JavaScript/jQuery to send requests and update a target container.

Typical AjaxOptions include Url, HttpMethod, UpdateTargetId, InsertionMode, OnBegin, OnComplete, OnSuccess, OnFailure, Confirm and LoadingElementId.

These helpers depend on the correct client scripts and are classic MVC/jQuery features. Modern frontends commonly call APIs directly with fetch/HttpClient rather than relying on these helpers.

### Cross-domain AJAX

Browsers enforce the same-origin policy. Cross-origin browser requests may use CORS, which is configured by the server. JSONP is an old workaround limited to script-based GET-style loading and is not a modern general API security strategy.

CORS is not authentication or authorization. A server must still protect API endpoints.

---

## Data passing and action results

### ViewData, ViewBag, TempData and Session

| Mechanism | Type/lifetime | Typical use |
|---|---|---|
| ViewData | Dictionary; current request. | Pass data from controller to view. |
| ViewBag | Dynamic wrapper around ViewData; current request. | Convenient view data. |
| TempData | Dictionary intended to survive to a subsequent request. | One-time success/error message after redirect. |
| Session | Per-user session state managed by ASP.NET. | Small user-specific state across requests; not durable storage. |

TempData is normally consumed when read. TempData.Peek(key) reads without marking the value for deletion; TempData.Keep(key) preserves a value for a subsequent request.

~~~csharp
TempData["Message"] = "Product saved.";
return RedirectToAction("Index");
~~~

Do not assume Session never expires. It has a configured timeout and depends on the session-state provider.

### Action methods

Public controller methods can be treated as actions unless excluded. Use:
- [NonAction] for a public helper that must not be an action.
- [ActionName("...")] to expose an action under a different name.
- [HttpGet], [HttpPost], [HttpPut], [HttpDelete] and other applicable verb attributes to restrict request methods.

Use separate GET and POST actions for form display and submission. Prefer Post/Redirect/Get after successful writes to avoid accidental resubmission.

### ActionResult types

ActionResult is the base class for classic MVC action results.

| Result | Purpose |
|---|---|
| ViewResult | Renders a full view. |
| PartialViewResult | Renders a partial view. |
| JsonResult | Serializes a value as JSON. |
| ContentResult | Returns text/content. |
| FileResult | Returns a file or file content. |
| RedirectResult | Redirects to a URL. |
| RedirectToRouteResult | Redirects using route values. |
| HttpNotFoundResult | Returns 404. |
| HttpStatusCodeResult | Returns a chosen HTTP status. |
| EmptyResult | Produces no response content from the action result. |

~~~csharp
public ActionResult Details(int id)
{
    if (id <= 0)
        return HttpNotFound();

    var model = service.GetDetails(id);
    if (model == null)
        return HttpNotFound();

    return View(model);
}
~~~

### View vs RedirectToAction vs Redirect

- return View() renders a view in the current request; it does not issue a new browser request.
- return RedirectToAction(...) sends a redirect to another MVC action; the browser makes a new request.
- return Redirect(url) redirects to a URL you provide.
- return RedirectToRoute(...) redirects using a named route.

Prefer RedirectToAction for navigation within the same MVC application.

---

## Model binding and validation

### Model binding

The default MVC model binder maps request values (route data, query strings, form fields and other supported sources) to action parameters and model properties. It performs type conversion and records binding/validation errors in ModelState.

~~~csharp
[HttpPost]
public ActionResult Create(ProductEditViewModel model)
{
    if (!ModelState.IsValid)
        return View(model);

    service.Create(model);
    return RedirectToAction("Index");
}
~~~

For complex models, use a dedicated input model/ViewModel and allow-list fields rather than binding an entire persistence entity.

### Data Annotations

Common validation attributes include Required, StringLength, Range, RegularExpression, EmailAddress, Compare and DataType.

Use custom validation attributes or IValidatableObject when validation needs additional logic. Client-side validation improves feedback but never replaces server-side validation.

### ModelState

ModelState contains model-binding and validation information. ModelState.IsValid is true only when binding/validation has produced no errors.

Use ModelState.AddModelError() to add business or cross-field errors that should be displayed in the form.

### Client-side and unobtrusive validation

Classic MVC 5 commonly uses jQuery Validation and jQuery Unobtrusive Validation to read validation metadata emitted by helpers. Keep server-side validation authoritative; client-side scripts can be disabled or bypassed.

### Preventing over-posting and XSS

- Bind dedicated ViewModels/DTOs rather than database entities for user input.
- Use allow-listed properties or Bind where appropriate in legacy MVC code.
- Razor HTML-encodes normal output by default.
- Do not use Html.Raw() or disable request validation as a general solution for accepting HTML.
- AllowHtml and ValidateInput(false) can suppress legacy request validation for specific content, but transfer sanitization responsibility to the application. Use only when rich HTML input is genuinely required and sanitize it using a carefully selected allow-list.

---

## Assets and partial rendering

### CDN

A Content Delivery Network serves static assets from geographically distributed edge locations. Benefits can include lower latency and reduced load on the origin server. Use integrity checks, secure URLs and a sensible local fallback where appropriate.

### Bundling and minification

Classic ASP.NET MVC bundling combines CSS/JavaScript assets and minifies them. BundleConfig defines bundles; Styles.Render() and Scripts.Render() emit bundle references. Bundle URLs can be versioned so clients fetch updated assets after bundle content changes.

This is a legacy System.Web.Optimization feature. Modern ASP.NET Core applications generally use frontend build tools or static-web-asset/build pipelines instead.

### Partial views

A partial view is reusable Razor markup that can receive a model. The controller can return it with PartialView().

| Helper | Behaviour |
|---|---|
| Html.Partial | Returns rendered partial markup as an HTML value. |
| Html.RenderPartial | Writes partial markup directly to the response writer. |
| Html.Action | Invokes a child action and returns rendered output. |
| Html.RenderAction | Invokes a child action and writes its output directly. |

Partial/RenderPartial use data already supplied to the view. Action/RenderAction invoke another action and are useful when the fragment loads its own data.

### Child actions

A child action is invoked from within a parent view using Html.Action or Html.RenderAction. [ChildActionOnly] prevents it from being invoked as a normal standalone HTTP endpoint.

Child actions are a classic MVC 5 feature and do not carry over as-is to ASP.NET Core. In modern ASP.NET Core, use View Components for reusable UI sections with their own data-loading logic.

### Scaffolding

Scaffolding generates starter CRUD controllers/views from models or templates. Review generated code for authorization, validation, over-posting, query efficiency and business rules.

---

## Filters and authentication

### Filters

MVC filters run at stages of the MVC action pipeline. They can be applied globally, to a controller or to an action.

| Filter type | Role |
|---|---|
| Authentication | Establishes/updates the request principal in MVC 5's authentication-filter stage. |
| Authorization | Checks access before action execution. |
| Action | Runs before/after an action method. |
| Result | Runs before/after action-result execution. |
| Exception | Handles unhandled exceptions in MVC action/filter processing. |

A simplified MVC 5 filter order is Authentication, Authorization, Action, Result, with exception filters participating when applicable exceptions occur. Exception filters do not replace application-wide exception handling.

Custom filters can be created using corresponding MVC filter interfaces/base classes and registered globally, at controller level or at action level. MVC 5 filters are from System.Web.Mvc; Web API 2 filters are separate types from System.Web.Http.

### Authentication vs authorization

- **Authentication:** establishes who the user is.
- **Authorization:** decides what the authenticated user is allowed to do.

In classic MVC 5, [Authorize] is a common authorization attribute. It can restrict a controller/action by users or roles; [AllowAnonymous] allows an action to bypass the authorization requirement where appropriate.

### Forms Authentication

Forms Authentication belongs to the classic ASP.NET System.Web stack. It typically validates credentials in application code and issues an authentication ticket in a protected cookie. The cookie is sent on later requests and used to establish the user's identity.

Security reminders:
- Require HTTPS and secure cookie settings.
- Use strong password hashing through a dedicated identity/password system; never store plaintext passwords.
- Use secure cookie settings (HttpOnly, Secure, suitable SameSite) consistent with the authentication flow.
- Protect state-changing requests against CSRF.
- Keep authorization checks on the server.
- Do not copy old Web.config Forms Authentication snippets blindly into ASP.NET Core; ASP.NET Core uses its own authentication middleware/handlers.

### HTML input and request validation

Classic ASP.NET request validation blocks some potentially dangerous input patterns; it is not a complete XSS defence. Accepting user-authored HTML needs explicit sanitization, contextual output encoding and an allow-list policy. Never treat AllowHtml, ValidateInput(false) or Html.Raw as security controls.

---

## Caching

Caching can reduce repeated computation, database access and network traffic, but only when cached responses are safe to share and variation/invalidation rules are correct.

### Output caching in MVC 5

The classic [OutputCache] attribute caches an action result for a configured duration and can vary by parameters/custom dimensions.

~~~csharp
[OutputCache(Duration = 30, VaryByParam = "id")]
public ActionResult Details(int id)
{
    return View(service.GetDetails(id));
}
~~~

Use cache variations deliberately. Do not cache personalized/private responses in a shared location without correctly varying and protecting them. Consider identity, roles, cookies, query parameters and response headers before caching output.

### Donut caching and donut-hole caching

- **Donut caching:** caches most of a page but leaves a dynamic section to be rendered separately.
- **Donut-hole caching:** caches a reusable fragment within an otherwise dynamic page, such as a category menu.

Classic MVC 5 child actions can be combined with output caching for reusable fragments. This is historical MVC 5 terminology; modern ASP.NET Core has different output-cache and fragment-rendering APIs.

---

## IoC, DI and testing

### Loose coupling and Dependency Inversion Principle

The Dependency Inversion Principle says high-level modules and low-level modules should depend on abstractions, and details should depend on abstractions. This makes implementations easier to replace and tests easier to isolate.

### Inversion of Control and Dependency Injection

- **IoC:** control over object creation/flow is delegated to a framework or container rather than being fully controlled by the calling class.
- **DI:** dependencies are provided to a class from outside rather than created internally.
- **IoC container:** creates objects and supplies registered dependencies.

### Service Locator vs Dependency Injection

A Service Locator asks a central object for dependencies at runtime. Constructor injection makes required dependencies explicit in a class constructor.

Prefer constructor injection for required dependencies because dependencies are visible, easier to test and harder to forget. Service Locator can hide dependencies and make classes harder to reason about.

### Common DI styles

| Style | How it works | Notes |
|---|---|---|
| Constructor injection | Required dependencies are supplied through the constructor. | Preferred for required dependencies. |
| Property/setter injection | A property is assigned after object creation. | Useful only when optional dependencies are intentional and the container supports it. |
| Method injection | A dependency is supplied to the method that needs it. | Makes per-operation dependency explicit. |

Classic MVC 5 did not ship the same built-in DI container model as modern ASP.NET Core. It exposed dependency resolver integration points, and projects commonly used third-party containers such as Autofac, Unity or Ninject. ASP.NET Core has a built-in DI container and different APIs.

### TDD and unit testing

Test-Driven Development follows a short cycle:
1. Write a failing test for the desired behaviour.
2. Write the smallest implementation to pass it.
3. Refactor while keeping tests green.

Common .NET testing frameworks include MSTest, NUnit and xUnit. Moq is a common mocking library. Unit tests isolate a class; integration tests verify collaboration across framework/database/network boundaries.

---

## ASP.NET Web API 2

Classic ASP.NET Web API 2 is built on the System.Web-era ASP.NET stack. It is distinct from ASP.NET Core Web API even though many HTTP concepts are shared.

### REST

REST is an architectural style for resource-oriented systems. Key constraints include client/server separation, statelessness, cacheability, uniform interface, layered system and optional code-on-demand.

HTTP methods commonly include GET, POST, PUT, PATCH and DELETE. Use status codes and representations that accurately describe the outcome.

### REST vs SOAP vs WCF

| Technology | Typical fit |
|---|---|
| REST over HTTP | Resource-oriented HTTP APIs using URIs, methods, status codes and representations. |
| SOAP | Protocol with structured XML envelopes and formal service/security standards. |
| WCF | .NET framework for service-oriented communication across supported transports/bindings. |
| Web API 2 | Classic ASP.NET framework for HTTP services, commonly REST-style APIs. |

REST is not a protocol and does not require JSON. Representations may be JSON, XML or other media types.

### MVC Controller vs Web API Controller

| MVC 5 Controller | Web API 2 ApiController |
|---|---|
| Commonly returns HTML views or MVC ActionResults. | Designed for HTTP responses/data such as objects, status codes and HttpResponseMessage. |
| Namespace: System.Web.Mvc. | Namespace: System.Web.Http. |
| MVC filters/binders/routing types. | Web API filters/binders/routing types. |
| Often selects actions with MVC action names/routes. | Convention and HTTP method selection commonly drive action selection. |

Both can coexist in one classic ASP.NET application, but their controllers, filters, route configuration and framework types are distinct.

### Web API 2 routing

Web API 2 supports convention-based routes and attribute routing. Attribute routing is enabled using config.MapHttpAttributeRoutes() in WebApiConfig.Register.

~~~csharp
public static void Register(HttpConfiguration config)
{
    config.MapHttpAttributeRoutes();

    config.Routes.MapHttpRoute(
        name: "DefaultApi",
        routeTemplate: "api/{controller}/{id}",
        defaults: new { id = RouteParameter.Optional });
}
~~~

~~~csharp
[RoutePrefix("api/products")]
public class ProductsController : ApiController
{
    [HttpGet]
    [Route("{id:int}")]
    public IHttpActionResult Get(int id)
    {
        return Ok(new { Id = id });
    }
}
~~~

### Content negotiation and MediaTypeFormatter

Content negotiation chooses a response representation based on request/response metadata, commonly the Accept header and available formatters. Web API 2 uses MediaTypeFormatter implementations for formats such as JSON and XML.

Do not assume the response is always JSON: the selected formatter and client/server configuration determine the representation.

### Web API request/parameter binding

Web API 2 uses its own parameter-binding rules and attributes, such as [FromUri] and [FromBody]. A common default rule is simple types from URI data and complex types from the body. An action generally binds at most one parameter from the request body because the body stream is not arbitrarily replayable.

### HttpResponseMessage and IHttpActionResult

- **HttpResponseMessage** gives direct control over status code, headers and content.
- **IHttpActionResult** represents a Web API 2 action result and can be easier to compose/test.
- Helpers such as Ok(), NotFound(), BadRequest() and Created() create common HTTP results.

### OData note

The PDF's old [Queryable] examples are historical. OData integration and query authorization/configuration are version-specific. Do not copy unrestricted IQueryable exposure into a production API; validate allowed query operations, apply limits and review query cost.

---

## Legacy-to-modern migration notes

| Classic MVC 5 / Web API 2 | Modern ASP.NET Core equivalent or guidance |
|---|---|
| System.Web.Mvc.Controller | Microsoft.AspNetCore.Mvc.Controller (different runtime/API). |
| System.Web.Http.ApiController | ASP.NET Core API controllers or Minimal APIs. |
| Global.asax / Application_Start | Program.cs and host/app startup. |
| RouteConfig / RouteTable | Endpoint routing and route attributes/conventions. |
| Child actions / Html.Action | View Components for reusable UI logic. |
| Web.config application settings | appsettings.json, environment variables and configuration providers. |
| System.Web Forms Authentication | ASP.NET Core authentication schemes/handlers. |
| MVC 5 output cache attribute | ASP.NET Core Output Caching / response caching as appropriate. |
| System.Web.Optimization bundles | Frontend build tools and modern static asset pipelines. |
| MVC / Web API filter namespaces | ASP.NET Core MVC filters and middleware; APIs differ. |
| Third-party MVC 5 DI resolver | Built-in ASP.NET Core DI via builder.Services. |

### Official references

- [.NET Framework support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-framework)
- [Install .NET Framework on Windows](https://learn.microsoft.com/en-us/dotnet/framework/install/on-windows-11)
- [Microsoft recommendation for new development](https://dotnet.microsoft.com/en-us/download/dotnet-framework)
- [ASP.NET Core MVC overview](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview)
- [ASP.NET Core routing](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/routing)
- [Migration from ASP.NET Framework to ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/migration/fx-to-core/)
