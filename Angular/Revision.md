# Angular Revision Handbook

Quick revision of the Angular concepts from the supplied notes, with corrections for version-sensitive APIs.

## Table of Contents

- [Components and templates](#components-and-templates)
- [Signals, loading and hydration](#signals-loading-and-hydration)
- [Lifecycle and template APIs](#lifecycle-and-template-apis)
- [Forms, DI and HTTP](#forms-di-and-http)
- [Routing and dynamic views](#routing-and-dynamic-views)
- [NgRx and RxJS](#ngrx-and-rxjs)
- [Updating an input on button click](#updating-an-input-on-button-click)
- [Security and interview recall](#security-and-interview-recall)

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

## Security and interview recall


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
