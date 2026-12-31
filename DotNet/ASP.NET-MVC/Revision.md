# ASP.NET MVC 5 Revision Handbook

Quick recall for classic ASP.NET MVC 5 and Web API 2. This is the System.Web/.NET Framework stack, not ASP.NET Core.

## Table of Contents

- [MVC fundamentals](#mvc-fundamentals)
- [Pipeline and routing](#pipeline-and-routing)
- [Views and helpers](#views-and-helpers)
- [Data passing and results](#data-passing-and-results)
- [Validation and security](#validation-and-security)
- [Partial rendering and assets](#partial-rendering-and-assets)
- [Filters, authentication and caching](#filters-authentication-and-caching)
- [IoC, DI and testing](#ioc-di-and-testing)
- [Web API 2](#web-api-2)
- [Legacy reminders](#legacy-reminders)
- [Interview Q&A](Interview-QA.md)

## MVC fundamentals

| Term | Remember |
|---|---|
| MVC | Model = application data/rules; View = UI; Controller = request coordinator. |
| ViewModel | Presentation-specific model shaped for the view; helps avoid binding persistence entities directly. |
| DDD | Domain modelling with entities, value objects, aggregates, repositories and domain services. |
| MVP | Presenter mediates between Model and View. |
| MVVM | ViewModel exposes view state/commands, often with data binding. |
| Three-tier | Presentation, business and data-access layers; MVC commonly implements the presentation layer. |

## Pipeline and routing

**Classic MVC 5 flow:** Routing → controller creation → action selection → model binding → filters/action → result filters/result execution → view engine rendering → response.

| Concept | Recall |
|---|---|
| RouteConfig | Conventional MVC routes in classic MVC 5. |
| Global.asax | Application_Start commonly calls RouteConfig.RegisterRoutes and AreaRegistration.RegisterAllAreas. |
| Conventional route | {controller}/{action}/{id}. |
| Attribute routing | routes.MapMvcAttributeRoutes(); route attributes on controller/actions. |
| Route constraints | Restrict URL matching; not business validation. |
| URL rewrite | Changes/redirects the URL; distinct from route-to-action mapping. |
| Area | Functional grouping of controllers/views; include area route value in links. |
| Web API 2 attribute routing | config.MapHttpAttributeRoutes() in WebApiConfig. |

## Views and helpers

| Feature | Recall |
|---|---|
| Razor | View engine; @ transitions from markup to C#. |
| Web Forms view engine | Legacy .aspx-based MVC view engine. |
| Layout | Shared page structure. |
| RenderBody | Main child-view content placeholder; one per layout. |
| RenderSection | Named child-view section; required by default. |
| RenderPage | Includes another Razor page. |
| _ViewStart | Sets default layout/settings for scoped views. |
| HTML Helpers | TextBoxFor, EditorFor, DisplayFor, LabelFor, BeginForm, ActionLink, ValidationMessageFor. |
| Url.Action | Generates action URL using routes. |
| AJAX Helpers | Classic jQuery/unobtrusive AJAX links/forms. |

## Data passing and results

| Mechanism | Lifetime / use |
|---|---|
| ViewData | Dictionary; current request. |
| ViewBag | Dynamic wrapper over ViewData; current request. |
| TempData | Passes values to a subsequent request, often across redirect; consumed when read. |
| TempData.Peek | Reads without marking the item for deletion. |
| TempData.Keep | Preserves an item for a later request. |
| Session | User-specific session state; expires according to configured timeout/provider. |

Common action result types: ViewResult, PartialViewResult, JsonResult, ContentResult, FileResult, RedirectResult, RedirectToRouteResult, HttpNotFoundResult, HttpStatusCodeResult and EmptyResult.

**View vs redirect:** View renders in the current request; RedirectToAction makes a new browser request.

## Validation and security

| Term | Recall |
|---|---|
| Model binding | Maps route/query/form/request data to action parameters/models. |
| ModelState.IsValid | True when binding/validation has no errors. |
| Data Annotations | Required, StringLength, Range, RegularExpression, Compare, etc. |
| ValidationSummary | Displays model/property errors according to its option. |
| Unobtrusive validation | jQuery Validation reads metadata emitted by MVC helpers. |
| Anti-over-posting | Bind a dedicated ViewModel/DTO; allow-list input fields. |
| XSS | Razor encodes normal output; sanitize rich HTML; avoid Html.Raw on untrusted values. |
| AllowHtml / ValidateInput(false) | Legacy bypasses; not sanitizers or security fixes. |

## Partial rendering and assets

| Feature | Difference |
|---|---|
| Html.Partial | Returns partial markup. |
| Html.RenderPartial | Writes partial markup to response writer. |
| Html.Action | Invokes a child action and returns rendered output. |
| Html.RenderAction | Invokes a child action and writes output. |
| Child action | Invoked within a view; ChildActionOnly blocks normal standalone invocation. |
| Scaffolding | Generates starter CRUD controllers/views; review generated security and business rules. |
| Bundling | Combines CSS/JS files (classic System.Web.Optimization). |
| Minification | Reduces JS/CSS payload size. |
| CDN | Edge delivery for static assets; can reduce latency/origin load. |

## Filters, authentication and caching

**MVC 5 filter family:** Authentication → Authorization → Action → Result; Exception filters run when relevant unhandled MVC exceptions occur.

- Filters can be registered globally, on a controller or on an action.
- MVC filters are from System.Web.Mvc.
- Web API 2 filters are different types from System.Web.Http.
- Authentication establishes identity; authorization checks access.
- Forms Authentication is a classic System.Web cookie-based mechanism.
- Authorize restricts access; AllowAnonymous permits selected endpoints.
- OutputCache caches an action result for a configured duration; vary cache keys correctly.
- Donut caching keeps a dynamic hole in cached page output; donut-hole caching caches a fragment in an otherwise dynamic page.
- Never share-cache user-specific/private output without safe variation and cache-control rules.

## IoC, DI and testing

| Term | Recall |
|---|---|
| DIP | High-level and low-level modules depend on abstractions. |
| IoC | Framework/container controls object construction or program flow. |
| DI | Dependencies supplied from outside the class. |
| Service Locator | Class asks a locator for dependencies; often hides dependencies. |
| Constructor injection | Preferred for required dependencies. |
| Property/setter injection | Optional dependencies if explicitly supported/configured. |
| Method injection | Supplies a dependency only to the operation that needs it. |
| TDD | Red → Green → Refactor. |
| Test frameworks | MSTest, NUnit, xUnit. |
| Mock library | Moq is a common option. |

Classic MVC 5 uses dependency resolver integration and often a third-party DI container. ASP.NET Core has a built-in container and a different API.

## Web API 2

| Term | Recall |
|---|---|
| REST | Architectural style; not a protocol. |
| SOAP | XML envelope protocol with formal service/security standards. |
| WCF | Service framework supporting multiple transports/bindings. |
| Web API 2 | Classic System.Web HTTP service framework. |
| ApiController | Base class for Web API 2 API controllers. |
| MVC Controller | Commonly returns HTML views/MVC ActionResults. |
| Web API routing | config.MapHttpAttributeRoutes(); convention routes can coexist. |
| HTTP verb | GET, POST, PUT, PATCH, DELETE, etc. |
| MediaTypeFormatter | Serializes/deserializes representations such as JSON/XML. |
| Content negotiation | Selects representation using request preferences/configured formatters. |
| FromUri | Binds from URI values. |
| FromBody | Binds from request body; commonly only one body-bound parameter. |
| HttpResponseMessage | Direct HTTP response control. |
| IHttpActionResult | Composable Web API 2 action result abstraction. |
| OData Queryable | Historical example; do not expose unrestricted IQueryable in production. |

## Legacy reminders

- ASP.NET MVC 5 and ASP.NET Web API 2 are not ASP.NET Core.
- MVC 5 uses System.Web.Mvc; Web API 2 uses System.Web.Http.
- Global.asax, RouteConfig, Web.config, Forms Authentication, ChildActionOnly and System.Web.Optimization are classic-stack concepts.
- ASP.NET Core uses Program.cs, endpoint routing, middleware and a different DI/authentication model.
- Modern ASP.NET Core uses View Components instead of classic MVC child actions.
- .NET Framework 4.8.1 is the latest .NET Framework release; its support follows the Windows OS lifecycle. Microsoft recommends modern .NET for new development.

## Quick interview questions

1. **Does MVC replace three-tier architecture?** No; MVC is commonly the presentation layer inside a three-tier application.
2. **Why use a ViewModel?** To shape data for a view and avoid binding persistence entities directly.
3. **What does TempData do?** Carries short-lived data to a subsequent request, commonly after redirect.
4. **View vs RedirectToAction?** View renders current request; RedirectToAction makes another request.
5. **What does RenderBody do?** Renders main child-view content into the layout.
6. **What is attribute routing?** Routes declared on controllers/actions using attributes.
7. **What is an Area?** Functional grouping of controllers/views in a classic MVC app.
8. **Partial vs child action?** A partial renders markup with supplied data; a child action runs another action to prepare its fragment.
9. **Why prefer ViewModels to entities?** Validation/allow-listing, presentation shaping and protection from over-posting.
10. **What is the difference between MVC and Web API filters?** They use different framework namespaces/types and pipelines.
11. **What is REST?** An architectural style for resource-oriented networked applications.
12. **What does MediaTypeFormatter do?** Reads/writes HTTP representations such as JSON/XML.
13. **What is content negotiation?** Selecting a representation acceptable to the client and supported by the server.
14. **Is CORS authentication?** No; CORS is a browser cross-origin response policy.
15. **What is the modern equivalent of a classic child action?** An ASP.NET Core View Component.
