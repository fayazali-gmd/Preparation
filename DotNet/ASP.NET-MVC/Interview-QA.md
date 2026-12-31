# ASP.NET MVC 5 and Web API 2 Interview Q&A

A concise, independently rewritten interview bank based on the supplied 86-page Shailendra Chauhan book. The source identifies its scope as ASP.NET MVC 5 and ASP.NET Web API 2. These are classic System.Web technologies, not ASP.NET Core.

> **Use this for legacy-stack interviews and maintenance work.** For modern ASP.NET Core concepts, use [ASP.NET Core Interview-QA](../ASP.NET-Core/Interview-QA.md).

## MVC fundamentals and architecture

### 1. What is MVC?
MVC stands for Model–View–Controller. It separates application responsibilities so request handling, application data/rules and UI rendering can be maintained and tested more independently.

### 2. What is the Model?
The Model represents application/domain data and rules. In a layered design, business logic and persistence concerns should remain separated rather than being placed indiscriminately in one class.

### 3. What is the View?
The View renders the user interface, usually with Razor markup, HTML, CSS and JavaScript. It should focus on presentation rather than business or data-access logic.

### 4. What is the Controller?
A Controller receives an HTTP request, coordinates the application work, and returns an ActionResult such as a view, JSON response or redirect.

### 5. What is a ViewModel?
A ViewModel is a presentation-specific object containing the fields a view needs. It can combine data from multiple entities and include validation/display properties.

### 6. Does MVC replace three-tier architecture?
No. Three-tier architecture separates presentation, business and data-access layers. MVC is commonly used to implement the presentation layer of a larger layered application.

### 7. What is MVP?
Model–View–Presenter separates the UI into a View and a Presenter. The Presenter handles presentation logic, commonly through a view interface, and can be tested independently.

### 8. What is MVVM?
Model–View–ViewModel exposes view state and commands through a ViewModel, often using data binding and notifications to keep the view synchronized.

### 9. What is Domain-Driven Design?
DDD is an approach for modelling complex business domains. Common building blocks include entities, value objects, aggregates, aggregate roots, repositories and domain services.

### 10. What is an Aggregate Root?
An Aggregate Root is the main entity through which an aggregate is accessed and changed. It protects the aggregate's invariants and consistency boundary.

### 11. What is a Value Object?
A Value Object is defined by its values rather than a unique identity. It is often immutable; examples can include Money, Address or a date range.

### 12. What are advantages of ASP.NET MVC over Web Forms?
MVC makes request handling and rendering more explicit, supports separation of concerns and testability, provides routing, avoids the Web Forms view-state/server-control model, and gives developers more direct control over HTML.

### 13. What is the difference between MVC and Web Forms?
Web Forms is event-driven and uses server controls/view state. MVC is request/action oriented, uses routing and controllers, and provides direct control over the rendered markup.

### 14. What is the difference between MVC and ASP.NET Web API?
MVC controllers commonly return views or MVC ActionResults. Web API 2 controllers expose HTTP services and return data/HTTP responses. They use distinct controller base classes, filters, binders and routing configuration.

## MVC pipeline and routing

### 15. Explain the classic ASP.NET MVC request pipeline.
A simplified flow is IIS/ASP.NET pipeline → routing → controller creation → action selection → model binding → filters/action execution → result filters/result execution → view engine rendering (if a view result) → HTTP response.

### 16. What is routing?
Routing matches an incoming URL against registered route patterns and supplies route values that identify a controller/action or other endpoint.

### 17. What is conventional routing?
It defines route patterns centrally, commonly in RouteConfig.cs, for example {controller}/{action}/{id?}.

### 18. How do you register a classic MVC route?
Call RouteConfig.RegisterRoutes(RouteTable.Routes) during Application_Start in Global.asax. A default route often supplies Home/Index when controller/action values are omitted.

### 19. What is attribute routing in MVC 5?
It defines route templates directly on controllers/actions using attributes such as RoutePrefix and Route. Enable it using routes.MapMvcAttributeRoutes().

### 20. When is attribute routing useful?
It is useful for custom resource-oriented URLs, nested resources and route patterns that are awkward to express with a single global convention.

### 21. What is a route constraint?
A route constraint restricts values that match a route parameter, such as {id:int}. It helps route selection but does not replace application-level validation.

### 22. What is the difference between routing and URL rewriting?
Routing maps a URL to an application route/controller/action. URL rewriting changes the requested URL according to rewrite rules; redirects instruct the browser to make a new request.

### 23. What is a RouteTable?
In classic MVC, the RouteTable stores registered routes used by the routing system to match incoming requests.

### 24. What is an Area?
An Area groups controllers and views by application function, such as Admin or Billing. Area route values are used when resolving URLs and links.

## Views, Razor and helpers

### 25. What is a View Engine?
A View Engine locates and renders a view. Classic MVC 5 includes the Razor and Web Forms view engines and supports custom IViewEngine implementations.

### 26. What is Razor?
Razor is a view syntax that mixes HTML markup with C# using the @ transition character. Ordinary Razor output is HTML-encoded by default.

### 27. What is the difference between Razor and the Web Forms view engine?
Razor uses concise @ syntax in .cshtml files. The Web Forms view engine uses .aspx markup and code-behind-style conventions.

### 28. What is a Layout?
A Layout is the shared page structure used by multiple views, similar to a Web Forms master page. It commonly contains the header, navigation, footer and script/style references.

### 29. What is RenderBody?
RenderBody is the placeholder in a layout where the main content from the child view is rendered. A layout normally contains one RenderBody call.

### 30. What is RenderSection?
RenderSection renders a named section defined by a child view. Sections are required by default; set required: false when the section is optional.

### 31. What is RenderPage?
RenderPage includes another Razor page at a location in the current page/layout. Use a partial view when reusable model-driven markup is a better fit.

### 32. What is _ViewStart.cshtml?
It runs before views in its scope and commonly sets a default Layout. Individual views can override the selected layout.

### 33. What are HTML Helpers?
HTML Helpers are HtmlHelper extension methods that generate HTML, such as TextBoxFor, EditorFor, DisplayFor, LabelFor, BeginForm, ActionLink and ValidationMessageFor.

### 34. What is the benefit of strongly typed HTML Helpers?
Helpers such as TextBoxFor and LabelFor use lambda expressions tied to model properties. They provide compile-time refactoring support and integrate with model metadata/validation.

### 35. What are URL Helpers?
Url.Action, Url.RouteUrl and Url.Content generate application-aware URLs. They are easier to maintain than hard-coded internal paths when route configuration changes.

### 36. What is unobtrusive AJAX?
It is a classic MVC/jQuery approach where AJAX behaviour is expressed using data attributes emitted by helpers and activated by client-side scripts, instead of placing inline JavaScript everywhere.

### 37. What is Cross-Origin AJAX?
A browser request from one origin to another is subject to the same-origin policy. CORS allows a server to opt into specific cross-origin browser requests using HTTP response headers.

## Data passing, actions and results

### 38. What is the difference between ViewData and ViewBag?
Both pass data from a controller to a view for the current request. ViewData is dictionary-based; ViewBag is a dynamic wrapper around ViewData.

### 39. What is TempData?
TempData carries short-lived values from one request to a subsequent request, commonly across a redirect, for example a success message after saving a record.

### 40. What are TempData.Keep and TempData.Peek?
Peek reads a TempData value without marking it for deletion. Keep preserves a value so it survives to a subsequent request.

### 41. What is the difference between TempData and Session?
TempData is intended for short-lived request-to-request values and is normally consumed after reading. Session holds user-specific state across requests until timeout/provider rules expire it.

### 42. What is an Action Method?
An action method is a controller method that MVC can invoke for a matching request. Public controller methods are conventionally considered actions unless excluded, for example with NonAction.

### 43. How do you rename an action method's route-facing name?
Use ActionName("NewName") to expose the action under a different MVC action name.

### 44. How do you restrict an MVC action by HTTP verb?
Use attributes such as HttpGet, HttpPost, HttpPut and HttpDelete to restrict which HTTP method can invoke the action.

### 45. What is ActionResult?
ActionResult is the base type for classic MVC action results. It allows an action to return different result types on different code paths.

### 46. Name common MVC action results.
ViewResult, PartialViewResult, JsonResult, ContentResult, FileResult, RedirectResult, RedirectToRouteResult, HttpNotFoundResult, HttpStatusCodeResult and EmptyResult.

### 47. What is the difference between View and RedirectToAction?
View renders the result in the current request. RedirectToAction sends a redirect response, and the browser makes a new request to the target action.

### 48. How do you return JSON from MVC 5?
Return Json(data, JsonRequestBehavior.AllowGet) where the action is intentionally permitted to serve a GET response. Prefer an API endpoint with carefully defined HTTP semantics for API contracts.

### 49. How do you return a file from an MVC action?
Use a File(...) helper overload to return a FileResult with the appropriate content type and file name. Validate authorization before serving private files.

### 50. How do you detect an AJAX request in classic MVC?
The request's X-Requested-With header can be examined through the legacy Request.IsAjaxRequest() helper. Do not use that header as a security/authentication signal.

## Model binding and validation

### 51. What is model binding?
Model binding maps incoming request values—such as route, query-string and form values—to action parameters or model properties, converting values and recording errors in ModelState.

### 52. What is ModelState?
ModelState holds model-binding and validation information, including errors. Check ModelState.IsValid before processing invalid user input.

### 53. What are Data Annotations?
Attributes such as Required, StringLength, Range, RegularExpression, Compare and EmailAddress declare validation or metadata rules on model/ViewModel properties.

### 54. How do you perform server-side validation?
Use validation attributes and/or custom validation logic, then check ModelState.IsValid in the POST action. Server-side validation is authoritative because clients can bypass browser checks.

### 55. What is client-side validation?
It provides immediate feedback in the browser, often through jQuery Validation and jQuery Unobtrusive Validation in classic MVC 5. It improves UX but does not secure the server.

### 56. What does ValidationSummary do?
It renders validation errors for the view. The overload/configuration controls whether it includes model-level errors only or both model-level and property-level errors.

### 57. How can you create custom validation?
Create a custom ValidationAttribute or implement IValidatableObject for cross-property validation. Complex business invariants should also be enforced in the application/domain layer.

### 58. How do you prevent over-posting?
Bind a dedicated input ViewModel/DTO with only the fields the client is allowed to set. Do not bind an unrestricted persistence entity and trust every submitted property.

### 59. Is AllowHtml a security sanitizer?
No. It bypasses a legacy request-validation check for a specific property. You must still sanitize allowed HTML and encode output appropriately.

### 60. Is ValidateInput(false) a general XSS fix?
No. It disables request validation for an action. Use only for a well-justified rich-HTML input scenario with explicit sanitization and contextual output encoding.

## AJAX, bundles, partials and scaffolding

### 61. What is a CDN?
A Content Delivery Network serves static assets from edge locations. It can reduce latency and origin load, but use secure sources, integrity checks and an appropriate fallback strategy.

### 62. What is bundling?
Classic MVC bundling combines multiple CSS or JavaScript files into a bundle to reduce requests. BundleConfig defines bundles and Styles.Render/Scripts.Render emits their references.

### 63. What is minification?
Minification removes unnecessary characters/whitespace and can shorten identifiers in JS/CSS, reducing transfer size. It does not replace compression or a proper caching strategy.

### 64. What is a partial view?
A partial view is reusable Razor markup rendered inside another view. It is useful for a UI fragment that receives its data from the parent view model.

### 65. What is the difference between Partial and RenderPartial?
Partial returns rendered markup as an HTML value. RenderPartial writes rendered markup directly to the response writer.

### 66. What is the difference between Action and RenderAction?
Action invokes a child action and returns its rendered result. RenderAction invokes a child action and writes the result directly.

### 67. What is a child action?
A classic MVC action invoked from a parent view, usually through Html.Action or Html.RenderAction. ChildActionOnly prevents it from being called as a normal standalone request endpoint.

### 68. What is scaffolding?
Scaffolding generates starter CRUD controllers/views from models or templates. Review generated code for authorization, validation, over-posting and query efficiency.

## Filters, authentication and caching

### 69. What are MVC filters?
Filters run at selected stages of the MVC pipeline. Common uses include authentication, authorization, action logging, exception handling and result processing.

### 70. What are the classic MVC filter types?
Authentication, Authorization, Action, Result and Exception filters.

### 71. What is a simplified filter order in MVC 5?
Authentication filters run before authorization filters; action filters surround the action method; result filters surround result execution. Exception filters participate when applicable unhandled MVC exceptions occur.

### 72. Where can MVC filters be registered?
Globally, at controller level or at action level. MVC 5 filter types are in System.Web.Mvc.

### 73. What is the difference between authentication and authorization?
Authentication establishes the user's identity. Authorization checks whether that identity can access a resource or perform an operation.

### 74. What is Forms Authentication?
A classic System.Web authentication mechanism that issues a protected authentication ticket in a cookie after credentials are validated. Later requests use the cookie to establish the principal.

### 75. What does Authorize do?
It restricts access to a controller/action based on the application's authorization rules, including configured users or roles. AllowAnonymous lets a selected action remain public.

### 76. What is output caching?
The classic MVC OutputCache attribute caches an action's output for a configured duration and cache variation. Ensure private/user-specific output cannot be served to another user.

### 77. What is donut caching?
Donut caching caches most of a page but leaves one or more dynamic sections un-cached, such as a username or account-specific widget.

### 78. What is donut-hole caching?
Donut-hole caching caches a reusable fragment within an otherwise dynamic page, such as a product-category menu.

### 79. What is the difference between MVC and Web API filters?
They are different framework types in different pipelines: MVC filters use System.Web.Mvc; Web API 2 filters use System.Web.Http. A filter attribute is not automatically interchangeable between them.

## IoC, DI and testing

### 80. What is loose coupling?
Components depend on abstractions and communicate through defined contracts rather than tightly depending on concrete implementations. This improves substitution, testing and maintainability.

### 81. What is the Dependency Inversion Principle?
High-level modules should not depend directly on low-level modules; both should depend on abstractions. Details should depend on abstractions rather than abstractions depending on details.

### 82. What is Inversion of Control?
IoC is a design principle in which control of object creation or program flow is delegated to a framework/container rather than handled entirely by the calling code.

### 83. What is Dependency Injection?
DI provides a class's dependencies from outside the class instead of constructing concrete dependencies internally.

### 84. What is Service Locator?
A Service Locator is a central registry used by a class to request dependencies at runtime. It can hide dependencies, so constructor injection is usually clearer.

### 85. What are common DI injection types?
Constructor injection, property/setter injection and method injection. Constructor injection is preferred for required dependencies.

### 86. Which DI containers are commonly found in classic MVC 5 applications?
Autofac, Unity and Ninject are examples. Classic MVC 5 provides dependency resolver integration; it does not have the same built-in DI container API as ASP.NET Core.

### 87. What is Test-Driven Development?
TDD follows Red–Green–Refactor: first write a failing test, implement the smallest behaviour that passes it, then refactor while keeping tests green.

### 88. Which unit-testing frameworks are common in .NET?
MSTest, NUnit and xUnit are widely used. The correct choice depends on project conventions and tooling.

### 89. What is a mock object?
A test double that simulates a dependency and can verify interactions. Moq is a common .NET mocking library.

## ASP.NET Web API 2

### 90. What is REST?
REST is an architectural style for resource-oriented distributed systems. It is not a protocol and does not require JSON specifically.

### 91. What are common REST constraints?
Client/server, statelessness, cacheability, uniform interface, layered system and optional code-on-demand.

### 92. What is the difference between REST and SOAP?
REST is an architectural style often implemented with HTTP resources and HTTP methods. SOAP is a protocol with XML envelopes and formal messaging/security specifications.

### 93. What is ASP.NET Web API 2?
A classic ASP.NET framework for building HTTP services for browser, desktop and mobile clients. It uses System.Web.Http types and is distinct from ASP.NET Core Web API.

### 94. What is the difference between WCF and Web API?
WCF supports multiple bindings/transports and service-oriented messaging scenarios. Web API 2 is focused on HTTP services using HTTP methods, URIs, status codes and content negotiation.

### 95. When would WCF be appropriate?
When a legacy or enterprise integration requires WCF-specific bindings, transports or messaging features such as duplex communication or queued messaging.

### 96. When would Web API be appropriate?
When exposing resource-oriented HTTP endpoints to browsers, mobile applications and other clients using standard HTTP semantics.

### 97. What is the difference between MVC Controller and ApiController?
MVC Controller commonly renders views and returns MVC ActionResults. Web API ApiController handles HTTP API requests and returns data/HTTP results; the two frameworks use separate routing/filter/binding types.

### 98. Can a Web API 2 action return an MVC View?
No. Web API 2 is designed to return HTTP data/results, not MVC Razor views. Use an MVC controller for server-rendered views.

### 99. How is attribute routing enabled in Web API 2?
Call config.MapHttpAttributeRoutes() during WebApiConfig.Register(HttpConfiguration config).

### 100. What is a MediaTypeFormatter?
A Web API 2 formatter reads and writes HTTP representations such as JSON or XML, converting between request/response content and .NET objects.

### 101. What is content negotiation?
The server selects an available response representation that matches client preferences, commonly expressed through the Accept header.

### 102. What are FromUri and FromBody?
They specify Web API 2 binding sources. FromUri binds from URI values; FromBody binds from the request body.

### 103. Why is only one body-bound complex parameter normally used?
The request body is a stream and the default formatter pipeline consumes it to deserialize content. Package required body data into one request DTO rather than expecting multiple independent body parameters.

### 104. What is HttpResponseMessage?
A type for constructing a complete HTTP response with status, headers and content in Web API 2.

### 105. What is IHttpActionResult?
A Web API 2 action-result abstraction that represents the response to be executed. Helpers such as Ok(), NotFound() and BadRequest() create common result types.

### 106. What is the danger of exposing IQueryable directly from an API?
It can allow clients to trigger expensive/unbounded queries or access data beyond intended limits. Validate allowed query options, apply paging/limits and enforce authorization before exposing query capabilities.

## Final interview reminders

- MVC 5 is classic System.Web; ASP.NET Core is a different framework/runtime.
- MVC and Web API 2 filters/routes/model binders are not the same types.
- ViewData/ViewBag are current-request mechanisms; TempData is short-lived across requests; Session is timeout/provider-based state.
- Use ViewModels/DTOs to limit client-settable fields and prevent over-posting.
- Razor auto-encodes ordinary output; Html.Raw is unsafe for untrusted data.
- Client-side validation is UX, not server-side security.
- Output caching must account for identity and response personalization.
- REST is an architectural style, not a protocol.
- Microsoft identifies .NET Framework 4.8.1 as its latest .NET Framework version; it is Windows-only and its support follows the lifecycle of the parent Windows OS. Microsoft recommends modern .NET for new development.

## Official references

- [.NET Framework support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-framework)
- [Install .NET Framework on Windows](https://learn.microsoft.com/en-us/dotnet/framework/install/on-windows-11)
- [ASP.NET Core MVC overview](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview)
- [Migration from ASP.NET Framework to ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/migration/fx-to-core/)
