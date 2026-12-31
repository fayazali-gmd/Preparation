# Angular Learning Handbook

Topic-wise Angular notes based on the supplied material, with version-aware corrections and practical examples.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Standalone Components and Control Flow](#standalone-components-and-control-flow) | Standalone components, template control flow and version notes. |
| [Angular Template Data Binding](#angular-template-data-binding) | Interpolation, property, attribute, event and two-way binding. |
| [CSS Class and Style Binding](#css-class-and-style-binding) | Class/style bindings, ngClass and ngStyle. |
| [Built-in Angular Pipes](#built-in-angular-pipes) | lowercase, uppercase, date, currency and percent. |
| [Structural Directives and Built-in Control Flow](#structural-directives-and-built-in-control-flow) | Legacy *ngIf/*ngFor/*ngSwitch and modern @if/@for/@switch. |
| [Component Inputs, Outputs and Host Bindings](#component-inputs-outputs-and-host-bindings) | Parent/child communication and host bindings. |
| [Signals and Change Detection](#signals-and-change-detection) | Signals, computed state, effects and zoneless change detection. |
| [Deferred Loading and Hydration](#deferred-loading-and-hydration) | @defer, SSR and hydration. |
| [Version-Specific Angular Features](#version-specific-angular-features) | Release-dependent APIs and status notes. |
| [Interview-focused Concepts and Legacy API Corrections](#interview-focused-concepts-and-legacy-api-corrections) | Encapsulation, dynamic rendering, pipes, routing, forms, testing and legacy APIs. |
| [Lifecycle Hooks](#lifecycle-hooks) | Component lifecycle sequence and hook purpose. |
| [Template Composition and Queries](#template-composition-and-queries) | ng-content, ng-template, ng-container and query decorators. |
| [Angular Forms](#angular-forms) | Template-driven, reactive forms, controls, validators and observables. |
| [Dependency Injection](#dependency-injection) | Injectable services, providers, tokens and hierarchical injectors. |
| [HttpClient](#httpclient) | HTTP methods, configuration, headers, parameters and errors. |
| [Routing and ViewContainerRef](#routing-and-viewcontainerref) | Router outlets, named outlets, path/query/matrix parameters, fragments, guards and dynamic views. |
| [NgRx](#ngrx) | Store, actions, reducers, selectors, effects and entities. |
| [RxJS](#rxjs) | Common operators, combination operators and Subject types. |
| [Security and Browser Integration](#security-and-browser-integration) | TLS/HTTPS, CORS and build-output notes. |
| [Updating an Input from a Button Click](#updating-an-input-from-a-button-click) | Property binding, ngModel and ViewChild. |

---

## Standalone Components and Control Flow

### Standalone components

Standalone components can declare their template dependencies directly in the component metadata without being declared in an NgModule.

    @Component({
      selector: 'app-product',
      standalone: true,
      imports: [CommonModule],
      template: '<p>Product list</p>'
    })
    export class ProductComponent {}

**Version note:** Standalone components became available before Angular 17. In Angular 17, you explicitly set standalone: true. From Angular 19 onward, components are standalone by default unless configured otherwise. Existing NgModule applications remain supported and can migrate incrementally.

### Built-in control flow

Angular 17 introduced built-in template control flow.

    @if (isLoggedIn) {
      <p>Welcome</p>
    } @else {
      <p>Please sign in</p>
    }

    @for (product of products; track product.id) {
      <p>{{ product.name }}</p>
    } @empty {
      <p>No products found</p>
    }

    @switch (status) {
      @case ('ready') {
        <p>Ready</p>
      }
      @default {
        <p>Pending</p>
      }
    }

- @if conditionally renders a block.
- @for iterates over a collection. Use track to help Angular identify items efficiently.
- @empty renders when the collection is empty.
- @switch selects a block based on an expression.

The older *ngIf and *ngFor directives remain in existing applications, but built-in control flow is the modern template syntax.


## Angular Template Data Binding

Data binding connects component data and template elements. Angular updates the rendered UI when the bound values change.

### Interpolation

Use double curly braces to display a component value as text.

    <h2>{{ title }}</h2>

Interpolation is commonly used for text content. Angular converts the expression result to a string.

### Property binding

Use square brackets to set a DOM property or a child component input.

    <input [value]="userName" />
    <button [disabled]="isSaving">Save</button>
    <app-user-card [user]="selectedUser" />

The expression on the right is evaluated by Angular. Property binding updates the target property as the component value changes.

### Attribute binding

Use the attr. prefix when you need to set an HTML attribute rather than a DOM property.

    <button [attr.aria-label]="saveLabel">Save</button>
    <td [attr.colspan]="columnSpan">Details</td>

This is especially useful for ARIA and certain attributes that do not have a corresponding DOM property.

### Event binding

Use parentheses to listen for a DOM or component event.

    <button (click)="save()">Save</button>
    <input (input)="onNameInput($event)" />

Component:

    onNameInput(event: Event): void {
      this.userName = (event.target as HTMLInputElement).value;
    }

The special $event variable provides the event object to the handler.

### Two-way binding

Two-way binding combines a property update with a corresponding event update.

    <input [(ngModel)]="userName" />

This syntax is commonly called "banana in a box". For ngModel, import FormsModule in the standalone component or the relevant NgModule. For larger forms, reactive forms are another strong option.

A two-way binding can also be understood as a property binding plus an event binding that writes the changed value back to the component.

### Binding summary

| Binding | Syntax | Purpose |
|---|---|---|
| Interpolation | {{ value }} | Display dynamic text. |
| Property | [value]="value" | Set a DOM property or component input. |
| Attribute | [attr.aria-label]="label" | Set an HTML attribute. |
| Event | (click)="save()" | Respond to an event. |
| Two-way | [(ngModel)]="name" | Keep a form value and component property synchronized. |

## CSS Class and Style Binding

Angular supports direct class and style bindings on template elements.

### Class binding

    <p [class.active]="isActive">Status</p>
    <p [class]="classNames">Status</p>
    <p [class]="{ active: isActive, disabled: isDisabled }">Status</p>
    <p [class]="['card', 'highlight']">Status</p>

A property-specific binding such as [class.active] adds or removes that class based on a truthy/falsy expression. The [class] binding accepts a string, array or object.

### Style binding

    <p [style.color]="textColor">Styled text</p>
    <div [style.width.px]="width">Content</div>
    <section [style]="sectionStyles">Section</section>

The unit suffix, such as .px, lets Angular append the unit when setting a numeric style value.

### ngClass and ngStyle

The supplied cheat sheet shows these directive forms:

    <p [ngClass]="'first second'">Text</p>
    <p [ngClass]="['first', 'second']">Text</p>
    <p [ngClass]="{ first: isFirst, second: isSecond }">Text</p>

    <p [ngStyle]="{ color: textColor, 'font-size.px': fontSize }">
      Text
    </p>

NgClass and NgStyle are still present in Angular APIs, but current Angular best-practice guidance prefers native [class], [class.someClass], [style] and [style.someProperty] bindings for ordinary use. Treat the directive syntax as useful when maintaining existing code or when its specific features are needed.

## Built-in Angular Pipes

A **pipe** transforms a value for display in a template. The pipe operator is a vertical bar (|). Many built-in pipes are locale-aware.

| Pipe | Purpose | Example |
|---|---|---|
| lowercase | Converts text to lowercase. | {{ userName | lowercase }} |
| uppercase | Converts text to uppercase. | {{ userName | uppercase }} |
| date | Formats a date. | {{ today | date:'medium' }} |
| currency | Formats a number as currency. | {{ amount | currency:'EUR' }} |
| percent | Formats a decimal value as a percentage. | {{ ratio | percent:'1.1-2' }} |

Examples:

    <p>{{ userName | lowercase }}</p>
    <p>{{ userName | uppercase }}</p>
    <p>{{ today | date:'yyyy-MM-dd' }}</p>
    <p>{{ amount | currency:'INR':'symbol':'1.2-2' }}</p>
    <p>{{ completion | percent:'1.0-0' }}</p>

For percent formatting, a value of 0.5 displays as 50%. The format string controls minimum integer digits and minimum/maximum fraction digits.

Pipes can be chained:

    <p>{{ eventDate | date:'medium' | uppercase }}</p>

In standalone components, import the individual pipe classes you use, such as LowerCasePipe, UpperCasePipe, DatePipe, CurrencyPipe and PercentPipe from @angular/common. CommonModule also exports these pipes for applications using that module.

## Structural Directives and Built-in Control Flow

A structural directive changes the rendered structure of a template, for example by adding, removing or repeating views.

### Legacy structural directive syntax

The following syntax appears frequently in existing Angular projects and in older learning material.

Conditional rendering:

    <p *ngIf="isVisible">This content is visible.</p>

    <p *ngIf="user; else noUser">
      Welcome, {{ user.name }}
    </p>

    <ng-template #noUser>
      <p>No user found.</p>
    </ng-template>

List rendering:

    <ul>
      <li *ngFor="let item of items; let i = index">
        {{ i + 1 }}. {{ item.name }}
      </li>
    </ul>

Switch rendering:

    <div [ngSwitch]="status">
      <p *ngSwitchCase="'ready'">Ready</p>
      <p *ngSwitchCase="'loading'">Loading</p>
      <p *ngSwitchDefault>Unknown status</p>
    </div>

### Modern built-in control flow

Angular introduced built-in control flow blocks in Angular 17:

    @if (isVisible) {
      <p>This content is visible.</p>
    } @else {
      <p>This content is hidden.</p>
    }

    @for (item of items; track item.id; let i = $index) {
      <p>{{ i + 1 }}. {{ item.name }}</p>
    } @empty {
      <p>No items found.</p>
    }

    @switch (status) {
      @case ('ready') {
        <p>Ready</p>
      }
      @case ('loading') {
        <p>Loading</p>
      }
      @default {
        <p>Unknown status</p>
      }
    }

**Version note:** Angular deprecated NgIf, NgFor and NgSwitch starting in Angular 20 and recommends @if, @for and @switch for new code. The older *ngIf, *ngFor and *ngSwitch syntax remains important when reading and maintaining existing applications; check the target Angular version before relying on deprecated APIs.

## Signals and Change Detection

### What is a signal?

A **signal** is a reactive value that notifies its consumers when the value changes.

    import { signal, computed, effect } from '@angular/core';

    const counter = signal(0);
    const doubleCounter = computed(() => counter() * 2);

    counter.update(value => value + 1);
    console.log(doubleCounter()); // 2

- signal() creates writable reactive state.
- Calling counter() reads its current value.
- set() replaces the value.
- update() derives a new value from the previous value.
- computed() creates derived, read-only reactive state.
- effect() runs a side effect when the signals it reads change. Use effects for side effects, not as a replacement for computed values.

### Zone-based change detection

Historically, Angular commonly used Zone.js to observe asynchronous browser activity and schedule change detection. This can cause synchronization checks even when application state has not meaningfully changed.

### Zoneless change detection

Zoneless mode allows Angular to run without relying on Zone.js to trigger change detection. It reduces Zone.js overhead and can make scheduling easier to reason about.

**Version note:** Current Angular documentation states that zoneless change detection is the default from Angular 21 onward. Angular 20 applications can opt in with provideZonelessChangeDetection(). Do not describe NoopNgZone as the universal modern setup.

## Deferred Loading and Hydration

### @defer

The @defer block delays loading eligible standalone components, directives and pipes until a configured trigger occurs. This can reduce the initial JavaScript bundle.

    @defer (on viewport) {
      <app-heavy-chart />
    } @placeholder {
      <p>Chart will load when visible.</p>
    } @loading {
      <p>Loading chart...</p>
    } @error {
      <p>Could not load chart.</p>
    }

Common triggers include:
- on idle
- on viewport
- on interaction
- on hover
- on immediate
- on timer(...)
- when a condition becomes true

**Important:** Dependencies must meet Angular's defer eligibility rules. A dependency referenced outside the defer block in the same file or queried in a way that requires it immediately may be eagerly loaded. @defer is for code splitting and deferred loading, not simply hiding already-loaded content.

### Server-side rendering (SSR)

SSR renders the initial application HTML on the server and sends it to the browser. It can improve first-render performance and search-engine discoverability when configured appropriately.

### Hydration

**Hydration** restores the Angular application on the client while reusing the DOM produced by server-side rendering. It avoids unnecessarily destroying and recreating the server-rendered DOM and can reduce visual flicker.

Hydration is relevant to SSR applications. It does not mean that the server permanently controls the interactive application; the browser takes over client-side interaction.

## Version-Specific Angular Features

Angular release features and defaults change over time. The current handbook includes Angular 22 guidance as of December 2026; check the support schedule and the project's installed packages before relying on preview or experimental APIs.

| Feature mentioned in the source notes | What to remember |
|---|---|
| linkedSignal | A signal API for deriving writable state that can reset or react to another source signal. |
| resource | An API for representing asynchronous data as a reactive resource; verify its stability and intended usage for the Angular version. |
| Selector-less components | A release-specific component authoring capability; verify support before using it in a project. |
| Signal-based Forms | A newer forms direction; check current API maturity before using it as a replacement for Reactive Forms. |
| Vitest support | Vitest is the default test runner for new Angular CLI projects; Karma remains supported for existing setups. |
| Host binding diagnostics | Compiler and template diagnostics evolve between releases. |
| CLI and builder updates | Build tools, HMR behaviour and bundler defaults are version-specific; do not assume every Angular app uses the same output structure. |
| Material/CDK updates | Component styling, design tokens and accessibility APIs depend on the installed Material/CDK version. |
| enableProfiling and DevTools | Profiling APIs and DevTools integrations are version-dependent diagnostics features. |

**Angular 22 note (December 2026):** OnPush is the default change-detection strategy for new applications. The previous eager strategy is named Eager; Default is a deprecated alias. Angular 22 is the active major release in the current support schedule. See the [official release table](https://angular.dev/reference/releases).

**Learning rule:** Keep release notes separate from core concepts. A feature described as preview, beta or experimental in one release may have changed status or API shape later.

## Lifecycle Hooks

Angular lifecycle hooks let a component respond to creation, input changes, rendering and destruction.

| Hook | When it runs / purpose |
|---|---|
| ngOnChanges | When an input value changes; runs before ngOnInit on the initial input setup when applicable. |
| ngOnInit | Once after Angular initializes the component's inputs. |
| ngDoCheck | During change-detection checks; use carefully because it can run frequently. |
| ngAfterContentInit | Once after projected content is initialized. |
| ngAfterContentChecked | After Angular checks projected content. |
| ngAfterViewInit | Once after the component view and child views are initialized. |
| ngAfterViewChecked | After Angular checks the component view and child views. |
| ngOnDestroy | Just before the component is destroyed; clean up subscriptions and resources here. |

**Correction:** ngViewAfterInit is not an Angular lifecycle hook. The correct hook is ngAfterViewInit.

## Template Composition and Queries

### ng-content

Projects content supplied by a parent component into a child component template.

    <ng-content></ng-content>

Use it to build reusable components with content slots.

### ng-template

Defines a template block that is not rendered automatically.

    <ng-template #emptyState>
      <p>No records found.</p>
    </ng-template>

It can be rendered with facilities such as ngTemplateOutlet or a TemplateRef.

### ng-container

Groups template nodes without adding an extra DOM element.

    <ng-container *ngIf="isVisible">
      <p>Visible content</p>
    </ng-container>

It is useful when a structural directive is needed without introducing a wrapper element. With legacy structural directives, you cannot put two structural directive shorthand expressions such as *ngIf and *ngFor on the same element; nest them using ng-container or use built-in control flow.

### Content queries vs view queries

| API | Purpose |
|---|---|
| @ContentChild() | Finds one item projected into the component through ng-content. |
| @ContentChildren() | Finds multiple projected items. |
| @ViewChild() | Finds one item declared in the component's own view. |
| @ViewChildren() | Finds multiple items declared in the component's own view. |

Examples:

    @ContentChild(HeaderComponent)
    header!: HeaderComponent;

    @ContentChildren(ItemDirective)
    items!: QueryList<ItemDirective>;

    @ViewChild('localRef')
    element!: ElementRef;

    @ViewChildren(ListItemComponent)
    components!: QueryList<ListItemComponent>;

Content queries inspect content supplied by the parent. View queries inspect the component's own template. Query availability depends on the query type and lifecycle timing.


## Component Inputs, Outputs and Host Bindings

### @Input — parent to child

An input lets a parent pass data into a child component.

    // Child component
    @Input() message = '';

    // Parent template
    <app-child [message]="parentMessage" />

In newer Angular code, the signal-based input() API is recommended for new components:

    import { input } from '@angular/core';

    message = input<string>('');

Read the input signal using message().

### @Output — child to parent

An output lets a child emit a custom event for its parent to handle.

    import { EventEmitter, Output } from '@angular/core';

    @Output() saved = new EventEmitter<string>();

    notifyParent(): void {
      this.saved.emit('Saved');
    }

Parent template:

    <app-child (saved)="onSaved($event)" />

The newer output() function is recommended for new code:

    import { output } from '@angular/core';

    saved = output<string>();

    notifyParent(): void {
      this.saved.emit('Saved');
    }

The decorator-based @Input and @Output APIs remain supported, so they are still important for existing code and interviews.

### HostBinding and HostListener

The supplied cheat sheet shows the decorator syntax:

    @HostBinding('class.error')
    hasError = true;

    @HostListener('click', ['$event'])
    onClick(event: MouseEvent): void {
      console.log(event);
    }

- @HostBinding connects a component/directive class value to a property, class, style or attribute on its host element.
- @HostListener listens for an event on the host element and calls a class method.

Current Angular guidance prefers the host metadata property for new code:

    @Component({
      selector: 'app-status',
      host: {
        '[class.error]': 'hasError',
        '(click)': 'onClick($event)'
      },
      template: '<ng-content />'
    })
    export class StatusComponent {
      hasError = true;

      onClick(event: MouseEvent): void {
        console.log(event);
      }
    }

The decorators remain useful to recognize in existing code, but prefer host metadata for new host bindings and listeners.

### ContentChild, ContentChildren, ViewChild and ViewChildren

These query APIs were already covered in the Template Composition and Queries section. Remember:
- ContentChild / ContentChildren query content projected into a component through ng-content.
- ViewChild / ViewChildren query elements or directives in the component's own template.
- A component cannot query inside another component's private template as though it were part of its own view.

## Angular Forms

### Template-driven forms

Template-driven forms define most of the form structure and validation in the template. They are convenient for simpler forms and commonly use ngModel.

    <input [(ngModel)]="name" name="name">

The FormsModule must be imported into the relevant standalone component or NgModule.

### Reactive forms

Reactive forms define the form model in TypeScript using FormControl, FormGroup or FormArray. They suit complex forms, dynamic controls and explicit validation logic.

    this.form = new FormGroup({
      name: new FormControl('')
    });

Template:

    <input formControlName="name">

The component must import ReactiveFormsModule.

### FormBuilder

FormBuilder offers a shorter way to create controls and groups.

    this.form = this.fb.group({
      name: [''],
      email: ['', [Validators.required, Validators.email]]
    });

### Core concepts

| API | Purpose |
|---|---|
| FormControl | Tracks one control's value, status and validation. |
| FormGroup | Groups related controls into one form model. |
| FormArray | Manages an ordered, dynamic collection of controls. |
| FormBuilder | Simplifies construction of controls and groups. |
| Validators | Provides validation functions such as required, email and minLength. |
| valueChanges | Observable that emits when a control or form value changes. |
| statusChanges | Observable that emits when validation status changes. |
| formControlName | Connects a template input to a control in a parent FormGroup. |

Example subscriptions:

    this.form.valueChanges.subscribe(value => {
      console.log(value);
    });

    this.form.statusChanges.subscribe(status => {
      console.log(status);
    });

Remember to manage subscriptions when they do not complete automatically.

## Dependency Injection

Angular dependency injection provides objects such as services to components and other classes.

### Injectable and providedIn

    @Injectable({
      providedIn: 'root'
    })
    export class DataService {}

providedIn: 'root' registers the service with the root injector, normally giving one shared instance from that injector. A service provided at a component or route level can have a narrower injector scope.

### Injecting a service

Constructor injection:

    constructor(private dataService: DataService) {}

Modern Angular also supports the inject() function in supported injection contexts:

    private dataService = inject(DataService);

### Providers

- useClass: map a token to a class implementation.
- useValue: provide an existing value or constant.
- useFactory: create a value using a factory function.
- InjectionToken: define a typed token for non-class dependencies.
- Injector: resolves dependencies from the hierarchical injector system.

Examples:

    { provide: BaseService, useClass: NewService }
    { provide: API_URL, useValue: 'https://api.example.com' }
    { provide: Config, useFactory: () => new Config() }

    export const API_URL =
      new InjectionToken<string>('API_URL');

### Hierarchical injection

Providers can be configured at application, route, component or directive level. A component-level provider can create a separate instance for that component's injector subtree.

## HttpClient

HttpClient is Angular's service for making HTTP requests.

### Modern configuration

In standalone applications, configure it with provideHttpClient():

    export const appConfig: ApplicationConfig = {
      providers: [provideHttpClient()]
    };

Then inject HttpClient:

    constructor(private http: HttpClient) {}

For NgModule-based applications, provideHttpClient() can also be registered in the module providers. HttpClientModule is the older module-based setup and may appear in existing applications.

### Common HTTP methods

    this.http.get('/api/products');
    this.http.post('/api/products', body);
    this.http.put('/api/products/1', updatedProduct);
    this.http.delete('/api/products/1');

### Headers and query parameters

    const headers = new HttpHeaders()
      .set('Authorization', 'Bearer token');

    const params = new HttpParams()
      .set('id', '123');

    this.http.get('/api/products', { headers, params });

### Full response and error handling

    this.http.get('/api/products', {
      observe: 'response'
    });

    this.http.get('/api/products').pipe(
      catchError(error => {
        console.error(error);
        return of([]);
      })
    );

HttpClient observables are generally cold: the request is sent when the returned observable is subscribed to. Multiple subscriptions can create multiple requests.

## Routing and ViewContainerRef

### routerLink vs navigate()

| routerLink | Router.navigate() |
|---|---|
| Directive used in a template. | Method called from TypeScript. |
| Useful for declarative links. | Useful for navigation triggered by application logic. |
| Example: routerLink="/home". | Example: router.navigate(['/home']). |

### RouterOutlet and named outlets

RouterOutlet is a placeholder where Angular inserts the component for the active route.

    <router-outlet></router-outlet>

A page can contain named outlets for secondary route content:

    <router-outlet></router-outlet>
    <router-outlet name="aux"></router-outlet>

The route configuration targets a named outlet with the outlet property:

    {
      path: 'chat',
      component: ChatComponent,
      outlet: 'aux'
    }

The default outlet is named primary. Each named outlet should have a unique name.

### Path, query, matrix parameters and fragments

| URL feature | Example | Purpose |
|---|---|---|
| Path parameter | /products/42 | Identifies a route resource. |
| Query parameter | /products?page=2&sort=price | Filtering, sorting and pagination. |
| Matrix parameter | /products;view=grid | Optional data attached to one URL segment. |
| Fragment | /products#details | Navigates to an anchor/section. |

RouterLink examples:

    <a [routerLink]="['/products', productId]">Open product</a>

    <a
      [routerLink]="['/products']"
      [queryParams]="{ page: 2, sort: 'price' }"
      fragment="details">
      Product details
    </a>

    <!-- Matrix parameters are attached to the preceding route segment. -->
    <a [routerLink]="['/products', { view: 'grid', category: 'books' }]">
      Grid view
    </a>

Read route values through ActivatedRoute:

    import { ActivatedRoute } from '@angular/router';
    import { inject } from '@angular/core';

    export class ProductComponent {
      private route = inject(ActivatedRoute);

      productId = this.route.snapshot.paramMap.get('id');
      page = this.route.snapshot.queryParamMap.get('page');
      fragment = this.route.snapshot.fragment;
    }

Use the observable route properties when the same component instance can remain active while parameter values change. Snapshot is a one-time read of the current route state.

### Route guards

| Guard | Purpose |
|---|---|
| CanActivate | Controls whether a route can be activated. |
| CanActivateChild | Controls activation of child routes. |
| CanDeactivate | Controls whether a user can leave a route. |
| Resolve | Fetches required data before route activation. |
| CanMatch | Controls whether a route matches and can be selected. |
| CanLoad | Legacy guard for lazy route loading; prefer CanMatch for new code where it fits. |

Guards are client-side navigation controls, not a substitute for authorization on the server.

### ViewContainerRef

ViewContainerRef represents a location where embedded views or components can be inserted.

    constructor(private viewContainer: ViewContainerRef) {}

    show(template: TemplateRef<unknown>) {
      this.viewContainer.clear();
      this.viewContainer.createEmbeddedView(template);
    }

Common methods:
- createEmbeddedView(): creates and inserts a view from a TemplateRef.
- createComponent(): creates and inserts a component.
- clear(): removes all views from the container.

Use ViewContainerRef for programmatic rendering. For standard lazy loading, prefer route lazy loading or @defer as appropriate.

## NgRx

NgRx is a state-management library based on reactive patterns and Redux-style unidirectional data flow.

| Concept | Purpose |
|---|---|
| Store | Holds application state. |
| State | Current immutable state snapshot. |
| Action | Describes an event or intention. |
| Reducer | Pure function that calculates new state from current state and an action. |
| Selector | Reads and derives a slice of state. |
| Dispatch | Sends an action to the Store. |
| Effect | Handles side effects such as API requests. |
| Entity | Utilities for managing normalized collections. |

Example action:

    export const loadUsers =
      createAction('[Users] Load Users');

A reducer handles actions:

    const userReducer = createReducer(
      initialState,
      on(loadUsers, state => ({ ...state, loading: true }))
    );

A selector derives data:

    const selectUserList = createSelector(
      selectUserState,
      state => state.users
    );

An effect listens for actions and handles asynchronous work outside the reducer. Reducers should remain pure and should not perform HTTP calls.

## RxJS

RxJS works with Observables, which represent streams of values over time.

### Common operators

| Operator | Purpose |
|---|---|
| map | Transforms each emitted value. |
| filter | Emits only values satisfying a condition. |
| switchMap | Switches to a new inner Observable and unsubscribes from the previous one. |
| mergeMap | Subscribes to multiple inner Observables concurrently. |
| concatMap | Runs inner Observables sequentially, preserving order. |
| take | Takes the first N values, then completes. |
| debounceTime | Emits the latest value after a quiet period. |
| distinctUntilChanged | Suppresses consecutive duplicate values. |
| catchError | Handles an error and returns a replacement Observable. |
| tap | Performs a side effect without changing the emitted value. |

### Higher-order flattening operators

| Operator | Behaviour |
|---|---|
| switchAll | Switches to the latest inner Observable. |
| mergeAll | Subscribes to inner Observables concurrently. |
| concatAll | Processes inner Observables one at a time in order. |
| exhaustAll | Ignores new inner Observables while the current one is active. |

### Combination operators

| Operator | Behaviour |
|---|---|
| combineLatest | Emits latest values when any input emits, after every input has emitted once. |
| combineLatestAll | Flattens an Observable of Observables and combines the latest values after the inner Observables are available and have emitted. |
| forkJoin | Waits for all inputs to complete, then emits their final values once. |
| zip | Pairs values by emission index. |
| withLatestFrom | Emits the source value combined with the latest values from other Observables when the source emits. |
| concat | Subscribes to each input sequentially. |
| merge | Subscribes to inputs concurrently and interleaves their emissions. |

### combineLatest vs combineLatestAll

| Feature | combineLatest | combineLatestAll |
|---|---|---|
| Input | Multiple Observables directly. | An outer Observable that emits Observables. |
| Role | Combines known input streams. | Flattens and combines inner streams emitted by the source. |
| Typical use | Combine form fields or independent data sources. | Combine a dynamically emitted set of inner streams. |

### Subject types

| Type | Behaviour for new subscribers |
|---|---|
| Subject | Receives future values only; no replayed value. |
| BehaviorSubject | Requires an initial value and immediately emits the latest value. |
| ReplaySubject | Replays a configured buffer of previous values. |
| AsyncSubject | Emits its last value when it completes. |

## Interview-focused Concepts and Legacy API Corrections

This section fills interview gaps from the older question collection. Concepts already explained in earlier chapters are referenced rather than repeated.

### Component styling and change detection

#### ViewEncapsulation

ViewEncapsulation controls how component CSS is scoped.

| Mode | Behaviour |
|---|---|
| \`Emulated\` | Angular scopes selectors with generated attributes; this is the standard default. |
| \`ShadowDom\` | Uses the browser's native Shadow DOM. |
| \`None\` | Component styles apply globally. |

Use \`ViewEncapsulation.ShadowDom\` in modern code. \`Native\` is an older enum name found in dated Angular examples.

#### ChangeDetectionStrategy

Change detection checks bound state and refreshes affected views. The strategy influences when Angular checks a component subtree.

| Strategy | Meaning |
|---|---|
| \`ChangeDetectionStrategy.OnPush\` | Checks the subtree when relevant inputs, events, signals or explicit marking make it eligible. |
| \`ChangeDetectionStrategy.Eager\` | Checks eagerly when the change-detection traversal reaches the view. |
| \`ChangeDetectionStrategy.Default\` | Deprecated alias for \`ChangeDetectionStrategy.Eager\` in current Angular documentation. |

**Angular 22 update:** OnPush is the default for new applications. Earlier applications and explicitly configured components can behave differently; check the version and metadata in the actual project. Use ChangeDetectorRef APIs such as \`markForCheck()\` or \`detectChanges()\` only when normal state updates and signals do not solve the problem.

### Dynamic component creation

Use \`ViewContainerRef.createComponent()\` when the component type is known at runtime and should be inserted into a particular view.

~~~ts
import { Component, ViewContainerRef, inject } from '@angular/core';
import { AlertComponent } from './alert.component';

@Component({
  selector: 'app-host',
  template: '<ng-container />'
})
export class HostComponent {
  private readonly container = inject(ViewContainerRef);

  showAlert(): void {
    this.container.clear();
    const componentRef = this.container.createComponent(AlertComponent);
    componentRef.setInput('message', 'Saved successfully');
  }
}
~~~

- The returned ComponentRef exposes the created component and its lifecycle.
- Prefer \`setInput()\` for setting an input so Angular can process the input update correctly.
- \`ComponentFactoryResolver\` is a legacy API. Since Angular 13, the common ViewContainerRef API accepts the component class directly.
- \`entryComponents\` belongs to the pre-Ivy model and is not required by modern Ivy applications.

### Structural directive mechanics

Legacy structural directive shorthand such as \`*ngIf\` is expanded into an \`ng-template\` wrapper by Angular's template compiler. Only one structural directive shorthand can be placed on a given element because each shorthand needs its own template wrapper.

~~~html
<!-- Legacy syntax used in existing applications -->
<div *ngIf="isVisible">Visible</div>

<!-- Explicit long form -->
<ng-template [ngIf]="isVisible">
  <div>Visible</div>
</ng-template>

<!-- Use ng-container when nesting legacy structural directives -->
<ng-container *ngFor="let item of items">
  <div *ngIf="item.active">{{ item.name }}</div>
</ng-container>
~~~

**Modern guidance:** Use \`@if\`, \`@for\` and \`@switch\` in new templates. Angular deprecated NgIf and NgFor starting in Angular 20. With \`@for\`, provide a stable tracking key:

~~~html
@for (item of items; track item.id; let i = $index) {
  <p>{{ i + 1 }}. {{ item.name }}</p>
} @empty {
  <p>No items</p>
}
~~~

Legacy \`*ngFor\` provides context values such as index, first, last, even and odd. Its \`trackBy\` callback lets an application define stable item identity. The equivalent modern control-flow approach is the \`track\` expression.

#### *ngIf vs hidden

- \`*ngIf\` conditionally creates or removes a view.
- \`[hidden]\` keeps the element in the DOM and changes its visibility.
- Use \`@if\` for new conditional rendering; use CSS/hidden when the element should remain present.

### DOM references and template safety

- A template reference variable such as \`#inputRef\` exposes a template element, directive or component reference within that template.
- \`ElementRef\` exposes the native host element. Keep direct DOM operations limited and avoid using them as a replacement for Angular state and bindings.
- \`Renderer2\` offers renderer methods for common DOM operations; it does not automatically sanitize arbitrary untrusted HTML.
- Angular sanitizes values according to the binding security context. Do not call DomSanitizer bypass methods on untrusted content; doing so bypasses a security boundary.

### Pipe purity and AsyncPipe

| Pipe type | Execution behaviour |
|---|---|
| Pure pipe | Default. Runs when a primitive input changes or an object/array reference changes. |
| Impure pipe | Runs during every relevant change-detection check; can be expensive. |

Use pure pipes for predictable transformations. When updating an array or object used by a pure pipe, prefer immutable replacement so the reference changes.

\`AsyncPipe\` subscribes to an Observable or Promise in a template, displays the latest value, marks the view for checking when a value arrives, and automatically unsubscribes when the view is destroyed or the source reference changes.

~~~html
<p>{{ user$ | async | json }}</p>
~~~

### Service communication and RxJS

Use \`@Input\` and \`@Output\` for direct parent-child communication. For unrelated components, inject a shared service from a common provider scope and expose state through an Observable, Subject or signal.

| Promise | Observable |
|---|---|
| One eventual result or rejection. | Zero, one or many values over time. |
| Starts when created. | Usually lazy until subscribed. |
| No built-in unsubscribe. | Subscription can be cancelled. |
| \`then/catch/finally\`. | RxJS operators and subscription lifecycle. |

Use \`catchError()\` for stream error handling. Prefer AsyncPipe or \`takeUntilDestroyed()\` for component-owned subscriptions that do not complete automatically.

### HttpClient verbs: PUT vs PATCH

HttpClient exposes methods for GET, POST, PUT, PATCH, DELETE, HEAD and OPTIONS. Each method returns an Observable.

- PUT conventionally replaces a resource representation at the target URI.
- PATCH applies a partial update.
- Actual API semantics depend on the backend contract; Angular sends the requested HTTP method and does not define the server's update rules.

### Router state, events and matching

- RouterState represents the current route tree made of ActivatedRoute objects.
- ActivatedRoute exposes route parameters, query parameters, route data, URL segments and related route information.
- Router.events emits navigation lifecycle events such as NavigationStart, RoutesRecognized, GuardsCheckStart/End, ResolveStart/End, NavigationEnd, NavigationCancel, NavigationError and NavigationSkipped.
- A wildcard route uses \`path: '**'\`; place it after more specific routes to implement a not-found page or fallback.
- \`pathMatch: 'full'\` requires a full match of the remaining URL; \`'prefix'\` matches a URL prefix. Empty-path redirects commonly use full matching.
- CanLoad is deprecated; prefer CanMatch where it satisfies the routing requirement. Guards do not replace server-side authorization.

### Form state and dynamic forms

Angular form controls expose state flags that are useful for validation feedback.

| State | Meaning |
|---|---|
| pristine | Value has not been changed by the user. |
| dirty | Value has been changed. |
| untouched | Control has not lost focus. |
| touched | Control has lost focus. |
| valid / invalid | Validation state. |
| pending | Async validation is still running. |

Reactive forms support dynamic forms through FormGroup and FormArray. Build controls from a configuration or metadata model, then add/remove controls with the FormArray/FormGroup APIs. Template-driven forms are usually a better fit for simpler forms.

### Angular unit testing

#### TestBed and ComponentFixture

- TestBed configures an isolated Angular testing environment with providers, imports and declarations.
- \`TestBed.createComponent()\` creates the component under test.
- ComponentFixture exposes \`componentInstance\`, \`debugElement\`, \`nativeElement\` and change-detection methods.
- Service tests can use \`TestBed.inject()\` to retrieve a service from the test injector.

#### Test files and runners

A filename such as \`user.component.spec.ts\` is a common test-file convention. The configured test builder determines which files are included and how they run.

**Current default:** New Angular CLI projects use Vitest with a DOM emulator. Karma and Jasmine are still relevant in existing projects and remain supported. Use \`ng test\` to run the configured test target; do not assume every Angular project uses Karma.

### CLI and workspace quick reference

~~~bash
ng version
ng serve
ng serve --open
ng serve --port 4300
ng build
ng test
ng generate component user-card
ng generate service user
ng generate directive highlight
ng generate pipe title-case
ng update
~~~

- \`ng serve --open\` starts the development server and opens the browser.
- \`ng serve --port 4300\` chooses a different development port.
- \`angular.json\` stores CLI workspace/project configuration.
- \`package.json\` stores dependency declarations and scripts; \`package-lock.json\` records the resolved npm dependency tree.
- \`tsconfig.json\` configures TypeScript compilation.
- \`main.ts\` is the application bootstrap entry point. In standalone apps it commonly calls bootstrapApplication; older NgModule projects commonly bootstrap AppModule.

### Related interview question bank

The separate [49-question Angular interview guide](Interview-QA.md) consolidates the interview prompts from the supplied book into fresh, concise answers with modern API corrections.

## Security and Browser Integration

### TLS / HTTPS

The supplied notes used the term SSL. Modern secure web communication uses **TLS**; SSL is obsolete.

- Angular and React frontends call HTTPS API endpoints.
- The backend/server is responsible for presenting a valid TLS certificate and securing the connection.
- A browser frontend does not normally configure the server certificate itself.

### CORS

**Cross-Origin Resource Sharing (CORS)** is a browser security mechanism controlled through response headers from the server. It determines whether browser JavaScript from one origin may read a response from another origin.

In a local development environment, a frontend dev-server proxy can avoid cross-origin browser calls during development. In production, configure CORS deliberately on the API for the allowed origins, methods and headers. Do not allow every origin with credentials.

### Build artifact note

Files such as inline.bundle.js, polyfills.bundle.js, vendor.bundle.js and main.bundle.js describe older Webpack-oriented Angular build outputs. Modern Angular CLI builders and bundlers may produce different filenames and chunk structures. Do not rely on those names as a universal Angular build layout.

## Updating an Input from a Button Click

Assume an input initially displays 123. When a button is clicked, the displayed value should become 456.

### Option 1: Bind the input value to component state

This is the preferred Angular approach when the value belongs to the component's state.

Template:

    <input id="1" [value]="inputValue" />
    <button (click)="updateInput()">Update Value</button>

Component:

    export class AppComponent {
      inputValue = '123';

      updateInput(): void {
        this.inputValue = '456';
      }
    }

Angular updates the input when the bound property changes. This is one-way property binding: the component supplies the value to the input. For an editable form field whose value must also flow back into the component, use a reactive FormControl or [(ngModel)].

### Option 2: Use two-way binding with ngModel

For a simple editable input, [(ngModel)] keeps the input and component property synchronized.

Template:

    <input id="1" [(ngModel)]="inputValue" />
    <button (click)="updateInput()">Update Value</button>

Component:

    export class AppComponent {
      inputValue = '123';

      updateInput(): void {
        this.inputValue = '456';
      }
    }

Import FormsModule in the standalone component's imports or in the relevant NgModule.

### Option 3: Access the element with ViewChild

Use ViewChild when imperative DOM access is genuinely required, such as focusing an element or integrating with a third-party library.

Template:

    <input id="1" #inputRef />
    <button (click)="updateValue()">Update Value</button>

Component:

    import { ElementRef, ViewChild } from '@angular/core';

    export class AppComponent {
      @ViewChild('inputRef')
      inputElement!: ElementRef<HTMLInputElement>;

      updateValue(): void {
        this.inputElement.nativeElement.value = '456';
      }
    }

This changes the DOM property directly, not the component's state. Avoid using it as the default way to update a state-bound input; Angular bindings or forms are easier to maintain.

### Avoid direct document lookup

    const input = document.getElementById('1') as HTMLInputElement;
    if (input) {
      input.value = '456';
    }

Avoid document.getElementById() for ordinary Angular component interactions. It bypasses Angular's template and component abstractions and can be awkward with component rendering, tests and server-side rendering.

### Quick comparison

| Approach | Best suited for |
|---|---|
| [value] plus component property | Displaying a value controlled by component state. |
| [(ngModel)] | Simple editable form fields with two-way binding. |
| Reactive FormControl | Larger forms, validation and explicit form state. |
| ViewChild / ElementRef | Imperative DOM tasks such as focus or third-party integration. |
| document.getElementById() | Avoid for normal Angular application code. |
