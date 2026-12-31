# Angular Revision Handbook

Quick revision of the Angular concepts from the supplied notes, with corrections for version-sensitive APIs.

## Table of Contents

- [Components and templates](#components-and-templates)
- [Angular data binding](#angular-data-binding)
- [Class and style binding](#class-and-style-binding)
- [Built-in pipes](#built-in-pipes)
- [Structural directives and control flow](#structural-directives-and-control-flow)
- [Component inputs, outputs and host bindings](#component-inputs-outputs-and-host-bindings)
- [Router outlet and route parameters](#router-outlet-and-route-parameters)
- [Signals, loading and hydration](#signals-loading-and-hydration)
- [Lifecycle and template APIs](#lifecycle-and-template-apis)
- [Forms, DI and HTTP](#forms-di-and-http)
- [Routing and dynamic views](#routing-and-dynamic-views)
- [NgRx and RxJS](#ngrx-and-rxjs)
- [Updating an input on button click](#updating-an-input-on-button-click)
- [Security and interview recall](#security-and-interview-recall)
- [Interview gaps and modern API updates](#interview-gaps-from-the-2018-question-collection)
- [Angular interview Q&A](Interview-QA.md)

---

## Components and templates

| Concept | Remember |
|---|---|
| Standalone component | Declares its own template imports; NgModule declaration is not required. |
| Angular 17 standalone | Set standalone: true explicitly. |
| Angular 19+ standalone | Standalone is the default unless standalone: false is specified. |
| @if | Built-in conditional template block. |
| @for | Built-in iteration block; use track for stable item identity. |
| @switch | Built-in multi-branch template control flow. |
| ng-content | Projects parent-provided content into a child component. |
| ng-template | Defines a template block that is not rendered automatically. |
| ng-container | Groups template nodes without creating a DOM wrapper. |

## Angular Data Binding

| Type | Syntax | Remember |
|---|---|---|
| Interpolation | {{ title }} | Displays dynamic text. |
| Property | [value]="name" | Sets a DOM property or component input. |
| Attribute | [attr.aria-label]="label" | Sets an HTML attribute, e.g. ARIA. |
| Event | (click)="save()" | Responds to an event; $event provides event data. |
| Two-way | [(ngModel)]="name" | Keeps input and component value synchronized; requires FormsModule. |

## Class and Style Binding

- **[class.active]="isActive":** Toggle one CSS class.
- **[class]="classNames":** Bind a string, array or object of classes.
- **[style.color]="color":** Bind one style property.
- **[style.width.px]="width":** Bind a style value with a unit.
- **[style]="styles":** Bind a style string/object.
- **[ngClass] / [ngStyle]:** Existing directive syntax; prefer direct class/style bindings for normal new code.

## Built-in Pipes

| Pipe | Purpose | Example |
|---|---|---|
| lowercase | Lowercase text. | {{ name | lowercase }} |
| uppercase | Uppercase text. | {{ name | uppercase }} |
| date | Format date. | {{ today | date:'medium' }} |
| currency | Format currency. | {{ amount | currency:'INR' }} |
| percent | Format percentage. | {{ ratio | percent:'1.0-0' }} |

Pipes transform values for display. A ratio of 0.5 displays as 50% with the percent pipe.

## Structural Directives and Control Flow

| Legacy syntax | Modern control flow |
|---|---|
| *ngIf | @if / @else |
| *ngFor | @for (use track) |
| [ngSwitch] + *ngSwitchCase + *ngSwitchDefault | @switch / @case / @default |

Angular deprecated NgIf, NgFor and NgSwitch starting in Angular 20. Prefer built-in @if, @for and @switch for new code. Know the older syntax to understand existing applications.

## Component Inputs, Outputs and Host Bindings

| API | Purpose |
|---|---|
| @Input() | Receives data from parent component. |
| input() | Signal-based input API recommended for new code. |
| @Output() + EventEmitter | Emits a custom event to the parent. |
| output() | Newer output API recommended for new code. |
| @HostBinding | Binds a class value to a host property/class/style/attribute. |
| @HostListener | Listens to an event on the host element. |
| host metadata | Preferred way to declare host bindings/listeners in new code. |
| @ContentChild / @ContentChildren | Query projected content. |
| @ViewChild / @ViewChildren | Query the component's own view. |

## Router Outlet and Route Parameters

- **router-outlet:** Placeholder where Angular displays the routed component.
- **Named outlet:** An outlet with name="aux" or another unique name; route config targets it with outlet: 'aux'.
- **Path parameter:** Part of the route path, e.g. /products/42; read using ActivatedRoute.
- **Query parameter:** Follows ?, e.g. /products?page=2; useful for filters and paging.
- **Matrix parameter:** Belongs to one URL segment and uses ;, e.g. /products;view=grid.
- **Fragment:** URL anchor after #, e.g. /products#details.
- **RouterLink:** Declarative navigation in a template.
- **Router.navigate():** Programmatic navigation in TypeScript.

## Signals, loading and hydration

| Concept | Remember |
|---|---|
| signal() | Creates writable reactive state. |
| computed() | Creates derived read-only reactive state. |
| effect() | Runs side effects when tracked signals change. |
| @defer | Defers eligible standalone dependencies until a trigger. |
| Hydration | Reuses server-rendered DOM while the client takes over the application. |
| SSR | Renders application HTML on the server. |
| Zone.js | Historically observes async activity and schedules Angular change detection. |
| Zoneless | Runs without depending on Zone.js for change-detection scheduling. |
| Angular 21+ | Zoneless is the default according to current Angular documentation. |

## Version-specific features

linkedSignal, resource, selector-less components, Signal Forms, Vitest support, builder/HMR changes, Material/CDK updates and profiling APIs were mentioned in the source notes as Angular 20-era features. Their current maturity and availability depend on the Angular version; verify before using preview or experimental APIs.

## Lifecycle and template APIs

| API | Remember |
|---|---|
| ngOnChanges | Runs when input values change. |
| ngOnInit | Runs once after initial input setup. |
| ngDoCheck | Runs during change-detection checks; can be frequent. |
| ngAfterContentInit | Projected content initialized. |
| ngAfterContentChecked | Projected content checked. |
| ngAfterViewInit | Component view and child views initialized. |
| ngAfterViewChecked | Component view checked. |
| ngOnDestroy | Cleanup before destruction. |
| @ContentChild | One projected content item. |
| @ContentChildren | Multiple projected content items. |
| @ViewChild | One item in the component's own view. |
| @ViewChildren | Multiple items in the component's own view. |
| ViewContainerRef | Programmatically inserts and removes views/components. |

**Correction:** ngViewAfterInit is not a lifecycle hook. Use ngAfterViewInit.

## Forms, DI and HTTP

| Concept | Remember |
|---|---|
| Template-driven forms | Form model primarily in the template using ngModel. |
| Reactive forms | Form model in TypeScript using FormControl, FormGroup and FormArray. |
| FormBuilder | Simplifies creation of reactive form controls/groups. |
| Validators | Validation functions such as required and email. |
| valueChanges | Observable of control/form value changes. |
| statusChanges | Observable of validation status changes. |
| formControlName | Binds template input to a FormGroup control. |
| Injectable | Marks a class as available for Angular DI. |
| providedIn: 'root' | Registers service with root injector. |
| useClass | Maps token to an implementation class. |
| useValue | Provides a value. |
| useFactory | Creates a dependency using a factory. |
| InjectionToken | Token for non-class dependencies. |
| HttpClient | Angular HTTP service for API requests. |
| provideHttpClient() | Modern way to configure HttpClient providers. |
| HttpClientModule | Older module-based setup still seen in existing apps. |

## Routing and dynamic views

| Concept | Remember |
|---|---|
| routerLink | Declarative template navigation. |
| Router.navigate() | Programmatic navigation from TypeScript. |
| CanActivate | Controls route activation. |
| CanActivateChild | Controls child route activation. |
| CanDeactivate | Controls leaving a route. |
| Resolve | Fetches data before route activation. |
| CanMatch | Controls whether a route is selected. |
| ViewContainerRef | Holds embedded views or dynamically created components. |

Guards are not a replacement for server-side authorization.

## NgRx and RxJS

### NgRx

| Concept | Remember |
|---|---|
| Store | Holds global/application state. |
| Action | Describes an event. |
| Reducer | Pure function that calculates next state. |
| Selector | Reads or derives state. |
| Dispatch | Sends an action. |
| Effect | Handles side effects such as API requests. |
| Entity | Helpers for collection state. |

### RxJS operators

| Operator | Recall |
|---|---|
| map | Transform value. |
| filter | Keep matching values. |
| switchMap | Switch to latest inner stream. |
| mergeMap | Concurrent inner streams. |
| concatMap | Sequential inner streams. |
| take | Take N values. |
| debounceTime | Wait for quiet period. |
| distinctUntilChanged | Skip consecutive duplicates. |
| catchError | Handle/replace an error stream. |
| tap | Side effect without changing value. |
| combineLatest | Latest values from multiple inputs. |
| forkJoin | Final values after all complete. |
| zip | Pair values by index. |
| withLatestFrom | Source emission plus latest other values. |
| concat | Subscribe sequentially. |
| merge | Subscribe concurrently. |
| exhaustAll | Ignore new inner streams while one is active. |

### Subjects

| Subject | New subscriber receives |
|---|---|
| Subject | Future values only. |
| BehaviorSubject | Latest value immediately; requires initial value. |
| ReplaySubject | Configured number of previous values. |
| AsyncSubject | Last value after completion. |

## Updating an Input on Button Click

Initial value: 123. Button click changes it to 456.

### State/property binding

    <input [value]="inputValue" />
    <button (click)="updateInput()">Update</button>

    inputValue = '123';

    updateInput() {
      this.inputValue = '456';
    }

Angular updates the input when the component property changes.

### Two-way form binding

    <input [(ngModel)]="inputValue" />

Use FormsModule. The input and component property stay synchronized.

### ViewChild

Use ViewChild and ElementRef only when direct DOM access is needed:

    @ViewChild('inputRef') input!: ElementRef<HTMLInputElement>;

    update() {
      this.input.nativeElement.value = '456';
    }

### Remember

- Prefer component state/property binding for UI updates.
- Use [(ngModel)] or Reactive Forms for editable form values.
- Use ViewChild for imperative DOM work, not as the default state-management approach.
- Avoid document.getElementById() for normal Angular component code.



- **TLS/HTTPS:** Secure transport between browser and server. SSL is obsolete terminology.
- **CORS:** Browser-enforced cross-origin response policy controlled by server response headers.
- **Development proxy:** Can route frontend development requests through the dev server to avoid local CORS setup.
- **Build outputs:** inline.bundle.js, vendor.bundle.js and similar names are legacy/build-tool-specific, not universal.

## Interview Gaps from the 2018 Question Collection

| Topic | Quick recall |
|---|---|
| ViewEncapsulation | Emulated scopes styles; ShadowDom uses native Shadow DOM; None applies styles globally. |
| Angular 22 change detection | `ChangeDetectionStrategy.OnPush` is the default for new apps; `ChangeDetectionStrategy.Eager` is the eager-check strategy; `Default` is deprecated. |
| Dynamic components | Use ViewContainerRef.createComponent(ComponentType). ComponentFactoryResolver is legacy; entryComponents are obsolete with Ivy. |
| Structural directive shorthand | * expands to an ng-template wrapper; one * directive per host element. |
| *ngIf vs hidden | *ngIf creates/removes the view; hidden keeps the element in the DOM. Prefer @if for new code. |
| List tracking | Legacy *ngFor uses identity by default and supports trackBy; @for uses an explicit track expression. |
| Pure pipe | Default; recalculates when primitive input or object reference changes. |
| Impure pipe | Runs on each relevant change-detection check; use sparingly. |
| AsyncPipe | Subscribes, emits latest value to the template, marks view for check and auto-unsubscribes. |
| ElementRef / Renderer2 | Direct host-element reference / renderer abstraction. Prefer template bindings for normal UI updates. |
| Promise vs Observable | Promise is one eventual result; Observable can emit many values and supports unsubscribe. |
| PUT vs PATCH | PUT replaces a resource representation; PATCH applies a partial update. Backend contract decides exact behaviour. |
| RouterState | Tree of ActivatedRoute nodes representing current route state. |
| Router events | NavigationStart, RoutesRecognized, NavigationEnd, NavigationCancel, NavigationError, etc. |
| Wildcard route | path: '**'; normally last, for not-found/fallback handling. |
| pathMatch | full requires full remaining URL match; prefix matches a path prefix. |
| CanLoad | Deprecated; prefer CanMatch where appropriate. |
| Form states | pristine/dirty, untouched/touched, valid/invalid, pending. |
| TestBed | Configures Angular testing injector/environment and creates component/service under test. |
| ComponentFixture | Test wrapper exposing instance, DOM/debug element and change detection. |
| Current Angular testing | Vitest is default in new CLI projects; Karma/Jasmine remain in older projects. |
| Workspace config | angular.json = CLI config; package.json = scripts/dependencies; package-lock = resolved npm tree; tsconfig = TypeScript settings. |
| Bootstrap | Standalone apps commonly use bootstrapApplication; older NgModule apps use bootstrapModule. |

### Current-version corrections

- Angular 22 is the active major release as of December 2026.
- OnPush is the default change-detection strategy for new Angular 22 applications; Eager is the eager-check strategy and Default is deprecated.
- Vitest is the default test runner in newly generated Angular CLI projects; Karma remains supported.
- \`ComponentFactoryResolver\` is deprecated and unnecessary for ordinary dynamic creation with \`ViewContainerRef.createComponent()\`.
- \`entryComponents\` is not needed in Ivy applications.
- \`CanLoad\` is deprecated in favour of \`CanMatch\` where appropriate.
- \`NgIf\` and \`NgFor\` are deprecated since Angular 20; use \`@if\` and \`@for\` in new templates.
- Old Angular CLI filenames and Webpack bundle names are historical, not universal project requirements.

See [Angular Interview-QA.md](Interview-QA.md) for the 49-question concise Q&A.

## Security and interview recall

### Quick interview questions

1. **What is hydration?** Reusing server-rendered DOM while bootstrapping the interactive client application.
2. **What is @defer?** Template syntax that defers loading eligible standalone dependencies until a trigger.
3. **What is the difference between ng-content and ng-template?** ng-content projects parent content; ng-template defines a template fragment for later rendering.
4. **What is the difference between ContentChild and ViewChild?** ContentChild searches projected content; ViewChild searches the component's own view.
5. **Template-driven vs reactive forms?** Template-driven forms are template-centric; reactive forms define an explicit model in TypeScript.
6. **What does providedIn: 'root' mean?** The service is registered with the root injector and shared from that injector.
7. **switchMap vs mergeMap?** switchMap replaces the previous inner subscription; mergeMap allows concurrent inner subscriptions.
8. **combineLatest vs forkJoin?** combineLatest emits whenever an input changes after all have emitted; forkJoin emits final values when all inputs complete.
9. **routerLink vs navigate()?** Template directive vs TypeScript method.
10. **Why is CORS not fixed only in Angular?** The API must send the appropriate CORS response headers for the browser to allow access.
11. **What is the difference between interpolation and property binding?** Interpolation displays a value as text; property binding sets a DOM property or component input.
12. **What is the difference between @Input and @Output?** Input passes data from parent to child; Output emits a custom event from child to parent.
13. **What is the purpose of router-outlet?** It marks where the Router inserts the active routed component.
14. **What is the difference between query and matrix parameters?** Query parameters apply through the query string; matrix parameters are attached to an individual URL segment.
15. **Why prefer @if and @for over *ngIf and *ngFor in new Angular code?** Built-in control flow is the modern syntax; the structural directives are deprecated starting in Angular 20.
16. **What is the difference between pure and impure pipes?** Pure pipes rerun when inputs change; impure pipes run during relevant change-detection checks and can be costly.
17. **What is the difference between TestBed and ComponentFixture?** TestBed configures the test environment; ComponentFixture wraps a created component and its host view.
18. **What is the current default Angular test runner?** Vitest for new Angular CLI projects; Karma/Jasmine are still found in existing apps.
19. **How do you create a component dynamically?** Use ViewContainerRef.createComponent(ComponentType); ComponentFactoryResolver is legacy.
20. **What does AsyncPipe do?** It subscribes to an async source in the template, exposes the latest value and cleans up on view destruction.
