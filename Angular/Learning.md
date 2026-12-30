# Angular Learning Handbook

Topic-wise Angular notes based on the supplied material, with version-aware corrections and practical examples.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Standalone Components and Control Flow](#standalone-components-and-control-flow) | Standalone components, template control flow and version notes. |
| [Signals and Change Detection](#signals-and-change-detection) | Signals, computed state, effects and zoneless change detection. |
| [Deferred Loading and Hydration](#deferred-loading-and-hydration) | @defer, SSR and hydration. |
| [Version-Specific Angular Features](#version-specific-angular-features) | Release-dependent APIs and status notes. |
| [Lifecycle Hooks](#lifecycle-hooks) | Component lifecycle sequence and hook purpose. |
| [Template Composition and Queries](#template-composition-and-queries) | ng-content, ng-template, ng-container and query decorators. |
| [Angular Forms](#angular-forms) | Template-driven, reactive forms, controls, validators and observables. |
| [Dependency Injection](#dependency-injection) | Injectable services, providers, tokens and hierarchical injectors. |
| [HttpClient](#httpclient) | HTTP methods, configuration, headers, parameters and errors. |
| [Routing and ViewContainerRef](#routing-and-viewcontainerref) | Navigation, guards and dynamic views. |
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

The supplied notes also mentioned several Angular 20-era items. Their availability and maturity are release-dependent, so check the documentation for the version used by the project before relying on a preview or experimental feature.

| Feature mentioned in the source notes | What to remember |
|---|---|
| linkedSignal | A signal API for deriving writable state that can reset or react to another source signal. |
| resource | An API for representing asynchronous data as a reactive resource; verify its stability and intended usage for the Angular version. |
| Selector-less components | A release-specific component authoring capability; verify support before using it in a project. |
| Signal-based Forms | A newer forms direction; check current API maturity before using it as a replacement for Reactive Forms. |
| Vitest support | Angular CLI testing support has evolved; verify the supported builder and migration path for the target version. |
| Host binding diagnostics | Compiler and template diagnostics evolve between releases. |
| CLI and builder updates | Build tools, HMR behaviour and bundler defaults are version-specific; do not assume every Angular app uses the same output structure. |
| Material/CDK updates | Component styling, design tokens and accessibility APIs depend on the installed Material/CDK version. |
| enableProfiling and DevTools | Profiling APIs and DevTools integrations are version-dependent diagnostics features. |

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
