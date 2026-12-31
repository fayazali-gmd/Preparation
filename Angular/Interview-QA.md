# Angular Interview Q&A — Modern, Version-Aware Notes

A concise, independently written interview guide based on the topics collected in the 2018 Angular interview PDF, corrected for modern Angular. It is not a verbatim reproduction of that book. Use the linked Learning handbook for fuller explanations and code samples.

> **Version context:** These notes reflect Angular 22-era guidance as of December 2026. Legacy NgModule, decorator and Karma/Jasmine patterns are included where they remain common in existing applications.

## Fundamentals, CLI and workspace

### 1. How is Angular different from AngularJS?

AngularJS refers to the original 1.x framework, built primarily around controllers and scopes. Modern Angular (2+) is a separately redesigned, component-based framework that uses TypeScript heavily, supports standalone components, and provides a modern compiler, router, forms and dependency-injection system.

### 2. What does Angular CLI do?

Angular CLI scaffolds projects and features, runs development servers and tests, builds production artifacts, and manages migrations. It keeps common project conventions and build configuration consistent.

### 3. How do you check the installed Angular version?

Run \`ng version\` in the project workspace. The installed package versions can also be checked in \`package.json\` or with a package-manager command such as \`npm ls @angular/core\`.

### 4. What is the purpose of the main Angular workspace files?

| File/folder | Purpose |
|---|---|
| \`main.ts\` | Application entry point; bootstraps the root component or root NgModule. |
| \`angular.json\` | Workspace and CLI project/build/test configuration. |
| \`package.json\` | Project metadata, scripts and dependency version ranges. |
| \`package-lock.json\` | Lockfile recording the resolved dependency tree for reproducible installs with npm. |
| \`tsconfig.json\` | TypeScript compiler options and project references. |
| \`public/\` or configured assets folder | Static files copied or served as configured by the workspace builder. |

The old \`angular-cli.json\` name belongs to early CLI generations; modern workspaces use \`angular.json\`.

### 5. How is a standalone Angular application bootstrapped?

Modern applications commonly call \`bootstrapApplication()\` from \`main.ts\`, passing the root component and optional application configuration. Older NgModule-based applications call \`platformBrowserDynamic().bootstrapModule(AppModule)\`. An AppModule is not required for a standalone application.

### 6. What is the difference between AOT and JIT compilation?

AOT (Ahead-of-Time) compiles Angular templates and components during the build, surfacing many template errors earlier and avoiding runtime template compilation. JIT (Just-in-Time) performs compilation at runtime. Production builds normally use AOT; do not assume the old bundle-size or startup comparisons in early Angular articles apply identically to current builders.

### 7. What is the difference between a bundler and a module loader?

A bundler builds a dependency graph and emits deployable bundles or chunks. A runtime module loader resolves and loads modules as the application runs. Webpack is a bundler; SystemJS historically provided runtime module loading. Modern Angular CLI builder choices and output files are version-specific, so old \`vendor.bundle.js\` and \`inline.bundle.js\` names are not universal.

### 8. What does Hot Module Replacement (HMR) do?

HMR can replace updated modules during development without a full page reload, preserving more of the current application state where supported. It is a development experience feature, not a production runtime requirement.

## Components, rendering and change detection

### 9. Is a component a directive?

A component is a specialized kind of directive that has its own view/template. Attribute and structural directives add behaviour to existing elements or control the rendered view without defining a component template of their own.

### 10. Which metadata is central to a component?

A component is decorated with \`@Component()\`. Its metadata typically includes a selector, an inline template or template URL, and optional styles, imports, providers, inputs/outputs, encapsulation and change-detection configuration. The exact requirements depend on the component style and Angular version.

### 11. What is the difference between template and templateUrl?

\`template\` contains inline template markup in the decorator. \`templateUrl\` points to an external HTML file. They describe alternative ways of supplying a component template.

### 12. What is the difference between styles and styleUrl/styleUrls?

\`styles\` supplies inline component CSS. \`styleUrl\` or \`styleUrls\` points to external stylesheet files. Both are component-scoped according to the selected encapsulation policy.

### 13. What is ViewEncapsulation?

It controls how component styles are scoped.

| Mode | Behaviour |
|---|---|
| \`Emulated\` | Angular scopes selectors using generated attributes; default in the standard configuration. |
| \`ShadowDom\` | Uses the browser's native Shadow DOM for style encapsulation. |
| \`None\` | Component styles are applied globally. |

Do not call the current Shadow DOM option \`Native\` in new code; use \`ViewEncapsulation.ShadowDom\`.

### 14. What is change detection?

Change detection is Angular's process for checking whether bound state has changed and updating the rendered view. Signals, template events, input updates and framework scheduling all participate in making views eligible for refresh.

### 15. What is OnPush change detection?

OnPush allows Angular to skip checking a component subtree until a relevant trigger marks it for checking, such as a changed template input, an event handled in the subtree, a signal read by the template changing, or an explicit mark-for-check operation.

**Angular 22 note:** OnPush is the default for new applications. The previous eager-checking strategy is now named \`ChangeDetectionStrategy.Eager\`; \`ChangeDetectionStrategy.Default\` is deprecated in current documentation. Existing applications can still have version-specific or explicitly configured behaviour.

### 16. What does ChangeDetectorRef provide?

It exposes APIs such as \`markForCheck()\`, \`detectChanges()\`, \`detach()\` and \`reattach()\` for targeted change-detection control. Prefer ordinary Angular state updates and signals first; use manual control when a specific rendering requirement justifies it.

### 17. How do providers at component level differ from application-level providers?

An application/root provider is available throughout the root injector hierarchy and typically shares one instance there. A component-level provider creates a provider scope associated with that component's injector subtree; descendants can resolve that instance, while other subtrees may receive separate instances.

### 18. How do you create a component dynamically in current Angular?

Use \`ViewContainerRef.createComponent(ComponentType)\` to instantiate and insert a component into a view container. The returned ComponentRef can be used to set inputs, subscribe to outputs and destroy the component.

\`ComponentFactoryResolver\` is a legacy API. Since Angular 13, normal dynamic component creation through ViewContainerRef does not require resolving a factory first.

### 19. Are entryComponents still needed?

No. \`entryComponents\` belonged to the pre-Ivy Angular compiler/runtime model. Ivy became the default in Angular 9, and current applications do not need entryComponents to make dynamically created components available.

## Directives, DOM and templates

### 20. What are the main directive categories?

- Components: directives with their own templates.
- Attribute directives: change the behaviour or appearance of an existing element.
- Structural directives: add, remove or rearrange embedded views.

### 21. What is the difference between *ngIf and the hidden attribute?

Legacy \`*ngIf\` conditionally creates or removes a view. The \`hidden\` attribute leaves the element in the DOM and changes its visibility. In new Angular code, prefer the built-in \`@if\` block for conditional rendering; \`NgIf\` is deprecated starting with Angular 20.

### 22. Why does a structural directive use an asterisk?

The asterisk shorthand is syntactic sugar. Angular expands it into an \`ng-template\` that hosts the structural directive. The long form can be written explicitly with \`ng-template\`.

### 23. Can multiple structural-directive asterisks appear on one element?

No. One shorthand structural directive can be applied to an element because each shorthand expands to a template wrapper. Nest the directives with \`ng-container\`, or use the modern built-in control-flow blocks.

### 24. How is list identity tracked?

Legacy \`*ngFor\` tracks objects by identity by default and can use a \`trackBy\` function to provide a stable key. With modern \`@for\`, provide a \`track\` expression such as \`track item.id\`. Stable keys help Angular reuse DOM nodes when a collection changes.

### 25. What are the common context values exposed by legacy *ngFor?

The legacy directive exposes values such as \`index\`, \`first\`, \`last\`, \`even\`, \`odd\` and the current item. In \`@for\`, the corresponding contextual variables include \`$index\`, \`$first\`, \`$last\`, \`$even\`, \`$odd\` and \`$count\`.

### 26. What are ng-template and ng-container used for?

\`ng-template\` defines a template fragment that is not rendered unless Angular instantiates it. \`ng-container\` groups template nodes without adding a wrapper element to the rendered DOM.

### 27. What are ElementRef and Renderer2?

ElementRef exposes a reference to the underlying host element. Renderer2 offers Angular's renderer abstraction for common DOM operations. Avoid direct DOM mutation as the default approach; use template bindings and Angular APIs where possible, and do not treat Renderer2 as a substitute for security sanitization.

### 28. How does Angular protect templates against unsafe content?

Angular applies context-sensitive sanitization to values bound into security-sensitive DOM contexts. Avoid bypassing sanitization unless the value is fully trusted and reviewed; APIs such as DomSanitizer bypass methods transfer security responsibility to the application.

## Pipes, services and reactive programming

### 29. What is the difference between pure and impure pipes?

A pure pipe (the default) runs when Angular detects a change to a primitive input or an object reference. An impure pipe runs during every relevant change-detection check and can be expensive. Prefer pure pipes and immutable input updates unless there is a clear need for impure behaviour.

### 30. What does AsyncPipe do?

AsyncPipe subscribes to an Observable or Promise in a template, exposes its latest value, marks the view for checking when a new value arrives, and automatically unsubscribes when the view is destroyed or the expression reference changes.

### 31. Why use a service to share data between unrelated components?

A shared service can hold or coordinate state for components that do not have a direct parent-child relationship. It can expose an Observable/Subject or signal, while components inject the same service instance from a common injector scope. Choose the provider scope deliberately.

### 32. What is the difference between a Promise and an Observable?

| Promise | Observable |
|---|---|
| Represents one eventual fulfillment or rejection. | Can emit zero, one or many values over time. |
| Starts when created. | Usually lazy; work begins when subscribed, depending on the Observable. |
| No built-in unsubscribe operation. | Subscription can be cancelled by unsubscribing. |
| Uses \`then\` / \`catch\` / \`finally\`. | Uses RxJS operators and subscription lifecycle. |

### 33. How do you handle Observable errors and cleanup?

Use RxJS operators such as \`catchError\` to recover or rethrow errors in the stream. Use completion-aware patterns, the AsyncPipe or \`takeUntilDestroyed()\` for subscriptions tied to Angular lifecycles. An Observable's error callback does not replace error handling inside the stream.

## HTTP and routing

### 34. Which HTTP methods are commonly used with HttpClient?

Angular HttpClient offers methods corresponding to HTTP verbs such as GET, POST, PUT, PATCH, DELETE, HEAD and OPTIONS. Each request method returns an Observable.

### 35. What is the difference between PUT and PATCH?

PUT conventionally replaces the representation of a resource at the target URI (or creates it if the API defines that behaviour). PATCH applies a partial modification. The precise semantics depend on the API contract; Angular simply sends the selected HTTP method.

### 36. What is RouterState?

RouterState represents the router's current state as a tree of ActivatedRoute objects. ActivatedRoute provides details such as route parameters, query parameters, route data and URL segments for a particular route node.

### 37. Which events can the Angular Router emit?

Navigation can emit events such as NavigationStart, RoutesRecognized, GuardsCheckStart/End, ResolveStart/End, NavigationEnd, NavigationCancel, NavigationError and NavigationSkipped. Subscribe to Router.events when you need navigation telemetry or cross-cutting UI behaviour.

### 38. What is a wildcard route?

A route with path \`'**'\` catches URLs that do not match earlier route definitions. It is commonly used for a not-found page or fallback redirect and should normally appear after more specific routes.

### 39. What does pathMatch control?

It controls how much of the URL must match a route path, especially for redirect routes. \`'full'\` requires the entire remaining URL to match; \`'prefix'\` matches when the URL begins with the configured path. For an empty-path redirect, \`pathMatch: 'full'\` is commonly used to avoid redirecting every URL.

### 40. Which route guards should you know?

- CanActivate and CanActivateChild: control entry to a route or child route.
- CanDeactivate: controls leaving a route.
- CanMatch: controls whether a route configuration is selected.
- Resolve: fetches route data before activation.

CanLoad is deprecated; use CanMatch where it fits. Guards are client-side navigation controls and must not replace API/server-side authorization.

## Forms and validation

### 41. When should you choose template-driven vs reactive forms?

Template-driven forms are convenient for small/simple forms and rely more on template directives. Reactive forms define the model explicitly in TypeScript and scale better for complex validation, dynamic controls, reuse and testing.

### 42. What do dirty, pristine, touched and untouched mean?

- pristine: the user has not changed the control's value.
- dirty: the user has changed the control's value.
- untouched: the control has not lost focus.
- touched: the control has lost focus.
- valid / invalid: validation status.
- pending: asynchronous validation is still in progress.

### 43. How do you create a dynamic form?

Use reactive-form building blocks such as FormGroup and FormArray, and construct controls from metadata or configuration. Add, remove or replace controls at runtime while keeping validators and form state in sync.

### 44. What is the role of FormsModule and ReactiveFormsModule?

FormsModule provides template-driven form directives such as ngModel. ReactiveFormsModule provides directives for binding FormControl, FormGroup and FormArray instances to the template.

## Testing

### 45. What is TestBed?

TestBed is Angular's testing utility for configuring an isolated testing environment with imports, providers and declarations, then creating components or injecting services for tests.

### 46. What is a component fixture?

A ComponentFixture wraps a component instance and its host element. It provides access to the component instance, debug element, change detection and test lifecycle operations.

### 47. What is a spec.ts file?

It is a common filename convention for a test file, for example \`user.component.spec.ts\`. The test runner discovers files according to the workspace test configuration; the suffix itself is a convention/configuration, not the definition of a test.

### 48. Are Karma and Jasmine still required for every Angular project?

No. Current Angular CLI projects use Vitest as the default unit-test runner with a DOM emulator. Karma and Jasmine remain relevant to existing projects and supported migration paths, but they are not mandatory for every new project.

Run the configured test target with:

~~~bash
ng test
~~~

### 49. What is the purpose of ng test?

It invokes the Angular workspace's configured test builder/runner. The exact runner and configuration depend on the project; current new CLI workspaces use Vitest by default.

## High-value reminders

- Do not use old Angular 2–6 version comparisons as current framework guidance.
- Do not assume all Angular applications require AppModule.
- Do not teach ComponentFactoryResolver or entryComponents for new dynamic component code.
- Do not use old Webpack bundle filenames as a standard output contract.
- Keep API authorization on the server, even when route guards are present.
- Confirm the target workspace version before using a preview or experimental API.

## Official references

- [Angular releases and support](https://angular.dev/reference/releases)
- [Component configuration](https://angular.dev/guide/components/advanced-configuration)
- [View encapsulation API](https://angular.dev/api/core/ViewEncapsulation)
- [Dynamic component creation](https://angular.dev/api/core/ViewContainerRef)
- [Angular forms](https://angular.dev/guide/forms)
- [HTTP requests](https://angular.dev/guide/http/making-requests)
- [Routing guards](https://angular.dev/guide/routing/route-guards)
- [Angular testing](https://angular.dev/guide/testing)
