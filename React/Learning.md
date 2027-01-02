# React Learning Handbook

Topic-wise notes for updating an input field when a button outside the input is clicked.

## Table of Contents

- [Update an Input Using State](#update-an-input-using-state)
- [Update an Input Using a Ref](#update-an-input-using-a-ref)
- [Controlled vs Uncontrolled Inputs](#controlled-vs-uncontrolled-inputs)
- [Choosing the Approach](#choosing-the-approach)
- [React Hooks](#react-hooks--definitions)
- [Redux Concepts](#redux-concepts--definitions)
- [React Fundamentals and Rendering](#react-fundamentals-and-rendering)
- [Components, Props and State](#components-props-and-state)
- [Context and Prop Drilling](#context-and-prop-drilling)
- [Component Lifecycle](#component-lifecycle)
- [Error Boundaries](#error-boundaries)
- [Render Props and Higher-Order Components](#render-props-and-higher-order-components)
- [Event Handling](#event-handling-and-arrow-functions)
- [PropTypes](#proptypes)
- [Tooling and Modern Setup](#tooling-create-react-app-and-modern-setup)
- [React vs Angular and React Native](#react-vs-angular-and-react-native)
- [Next.js](#nextjs)

---

## Update an Input Using State

Assume an input initially displays 123. Clicking the button should change it to 456.

This is the recommended React approach when the value is part of the component's data or UI state.

    import { useState } from 'react';

    function App() {
      const [inputValue, setInputValue] = useState('123');

      function handleClick() {
        setInputValue('456');
      }

      return (
        <div>
          <input id="1" value={inputValue} readOnly />
          <button onClick={handleClick}>Update Value</button>
        </div>
      );
    }

    export default App;

- useState creates component state.
- value binds the input to the state value.
- setInputValue updates the state.
- React renders the input again with the new value.

The example uses readOnly because it does not include an onChange handler. To let the user edit the field as well, use a controlled input:

    <input
      id="1"
      value={inputValue}
      onChange={(event) => setInputValue(event.target.value)}
    />

The button can still set the value to 456 using setInputValue('456').

## Update an Input Using a Ref

A ref can access the underlying input DOM node. This is an uncontrolled-input approach: React does not own the current input value through state.

    import { useRef } from 'react';

    function App() {
      const inputRef = useRef(null);

      function handleClick() {
        if (inputRef.current) {
          inputRef.current.value = '456';
        }
      }

      return (
        <div>
          <input id="1" ref={inputRef} defaultValue="123" />
          <button onClick={handleClick}>Update Value</button>
        </div>
      );
    }

    export default App;

In TypeScript, type the ref explicitly:

    const inputRef = useRef<HTMLInputElement>(null);

Use a ref for imperative DOM tasks such as focusing, measuring or integrating with a non-React library. Avoid changing a DOM value through a ref when the same input is controlled by React state.

## Controlled vs Uncontrolled Inputs

| Type | How the value is managed | Typical approach |
|---|---|---|
| Controlled | React state is the source of truth. | value plus onChange and useState. |
| Uncontrolled | The DOM maintains the current value. | defaultValue plus useRef when needed. |

Do not mix a state-controlled value and direct ref mutation on the same input. The next React render can restore the value from state.

## Choosing the Approach

| Requirement | Recommended approach |
|---|---|
| Button changes a value used elsewhere in the component | useState |
| User can type and the component needs the current value | Controlled input with useState and onChange |
| Need to focus or directly interact with the DOM element | useRef |
| Simple uncontrolled field whose value is read only when needed | defaultValue, optionally useRef |

**Key idea:** Use state when React should own and render the value. Use a ref when you need imperative access to the DOM element itself.

## React Hooks — Definitions

| Hook | Definition |
|---|---|
| useState | Adds local state to a function component and returns the current value with a setter. |
| useEffect | Synchronizes a component with external systems, such as data fetching, subscriptions or browser APIs. |
| useContext | Reads the nearest matching context value without passing it through every intermediate component as props. |
| useRef | Holds a mutable value between renders or refers to a DOM element; changing ref.current does not trigger a render. |
| useMemo | Caches the result of a calculation between renders while its dependencies remain unchanged. |
| useCallback | Caches a function reference between renders while its dependencies remain unchanged. |
| useReducer | Manages component state using a reducer function that calculates the next state from the current state and an action. |
| useLayoutEffect | Runs after DOM mutations and before the browser repaints; it can block painting, so use it when layout must be measured or adjusted synchronously. |
| useImperativeHandle | Customizes the value exposed to a parent through a ref. |
| useDebugValue | Adds a label or formatted value for a custom Hook in React DevTools. |

**Remember:**
- Hooks are called at the top level of function components or custom Hooks, not inside loops, conditions or nested functions.
- useEffect is for synchronizing with external systems; it is not a general replacement for event handlers or derived values.
- useMemo caches a calculated value, while useCallback caches a function reference.
- useRef stores a value that persists across renders without causing a render when it changes.

## Redux Concepts — Definitions

| Concept | Definition |
|---|---|
| Store | Central object that holds the application's Redux state and provides methods to read state and dispatch actions. |
| Action | Plain JavaScript object describing an event or what happened; it normally has a type field. |
| Reducer | Pure function that calculates the next state from the previous state and an action. |
| Dispatch | Sends an action to the store so the reducer logic can calculate the next state. |
| State | The current application data held by the store; Redux updates it by producing new state values rather than mutating existing state. |
| Selector | Function that reads or derives specific data from the Redux state. |
| Middleware | Logic that wraps/intercepts dispatch so it can handle concerns such as logging, asynchronous workflows or other side effects. |
| Thunk | Function used as an action-like unit of logic that can dispatch actions and access state; commonly enabled through thunk middleware. |
| combineReducers | Utility that combines multiple slice reducers into one root reducer. |
| Provider | React-Redux component that makes the Redux store available to descendant components through context. |
| connect | Higher-order component API that connects a component to the Redux store; it can be used with class or function components. |
| useSelector | React-Redux Hook that reads selected data from the Redux store and subscribes the component to relevant updates. |
| useDispatch | React-Redux Hook that returns the store's dispatch function for dispatching actions. |

**Remember:**
- Redux is a state-management library; React-Redux is the official binding used to connect React components to a Redux store.
- useSelector and useDispatch are React-Redux Hooks, not built-in React Hooks.
- Reducers should remain pure. Side effects belong in middleware or other appropriate async logic.


## Libraries and Frameworks

### What is a library?

A library is reusable code—such as functions, classes or modules—that an application can call to perform common or specialized tasks. It usually exposes a documented API and may have dependencies of its own.

**Main parts of a library**
- **Functions/modules:** reusable operations provided by the library.
- **Documentation:** explains purpose, parameters, return values and examples.
- **API:** the public interface that developers use.
- **Dependencies:** other packages or components required by the library.

**Types**
- **Standard library:** functionality supplied with a language/runtime, such as the JavaScript standard built-ins or Python Standard Library.
- **Third-party library:** separately developed packages, such as React, jQuery, NumPy or pandas.

**Benefits:** code reuse, faster development, tested functionality and community support.

### Library vs framework

| Library | Framework |
|---|---|
| Your application code calls the library when it needs functionality. | The framework provides an overall structure and calls your code at defined points. |
| Usually solves a focused set of problems. | Usually coordinates several parts of an application. |
| Can often be replaced independently, depending on integration and coupling. | Can be harder to replace because application code may depend on its conventions and structure. |
| Examples: React, jQuery. | Examples: Angular, Next.js, Spring. |

The key distinction is often described as **inversion of control**: with a library, your code is generally in control and calls it; with a framework, the framework generally controls the application flow and calls your code.

**Important corrections:** React is a JavaScript UI library, not a framework. Angular is a framework. Node.js is a JavaScript runtime, not a framework. A framework is not automatically slower or larger than a library; performance depends on the implementation and how it is used.

### LEGO analogy

Think of a library as a box of reusable LEGO pieces. You decide what to build and pick the pieces you need. A framework is more like a pre-designed building plan and structure: it defines much of the overall shape, and you fill in the required parts.

## React Fundamentals and Rendering

### What is React?

React is a JavaScript library for building user interfaces from reusable components. A component receives inputs (props), may manage state, and returns a description of the UI. React is commonly used for single-page applications, but it can also be used with server-rendering frameworks.

### Why use React?

- Component composition and reuse.
- Declarative UI: describe what should appear for the current state.
- One-way data flow through props.
- Efficient UI updates through React's rendering and reconciliation.
- A broad ecosystem for routing, data fetching, testing and state management.

React primarily handles the UI layer; routing, server data, global state and build tooling are selected separately or supplied by a framework.

### JSX

JSX is a syntax extension that lets us write markup-like expressions in JavaScript. It is transformed by a build tool into JavaScript calls that create React elements. JSX is optional.

```jsx
const userName = 'Fayaz';

function Greeting() {
  return <h1 className="heading">Hello, {userName}</h1>;
}
```

- Use `className` for CSS classes and `htmlFor` for label associations.
- JavaScript expressions go inside braces.
- A component must return one enclosing element or a Fragment.
- JSX attributes use camelCase for most DOM event/property names.
- JSX is not HTML text interpreted directly by the browser; tooling transforms it.

### React elements vs components

- **Element:** an immutable description of what React should render, usually created with JSX or `createElement`.
- **Component:** a function or class that returns React elements.
- **DOM node:** the actual browser object created/updated by the renderer.

```jsx
const element = <h1>Hello</h1>; // React element

function Welcome({ name }) {   // Component
  return <h1>Hello, {name}</h1>;
}
```

### Virtual DOM, reconciliation and Fiber

React elements describe the desired UI. During reconciliation, React compares the new element tree with the previous one and determines what work is needed. The renderer then commits necessary changes to the host environment, such as the browser DOM.

- The virtual DOM is a useful description of React's in-memory UI tree; it is not a second browser DOM.
- Keys and element types help React identify which children can be preserved, moved or replaced.
- Fiber is React's internal architecture for representing and scheduling rendering work. It supports interruptible and prioritized rendering.
- Avoid saying every update simply diffs two complete DOM trees or that Virtual DOM automatically makes every app faster.

### Keys in lists

Keys give siblings stable identities when rendering arrays. Use a stable unique ID from the data where possible.

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Avoid array indexes as keys when items can be inserted, deleted or reordered. Keys are used by React and are not passed to the component as ordinary props.

### createElement and cloneElement

- `createElement(type, props, ...children)` creates a React element description.
- `cloneElement(element, props, ...children)` creates a new element based on an existing one, with merged/replaced props and optionally new children.
- Both return element descriptions; neither directly updates the DOM.
- Prefer normal component composition when it is clearer than cloning children.

## Components, Props and State

### Function and class components

Function components are the recommended default for new React code. They can use Hooks for state and other React features. Class components remain supported and are often encountered in legacy code and Error Boundary implementations.

```jsx
function Greeting({ name }) {
  return <h2>Hello, {name}</h2>;
}
```

### Props vs state

| Props | State |
|---|---|
| Inputs supplied by a parent. | Data managed by a component or Hook. |
| Read-only from the receiving component's perspective. | Updated using the setter or state update API. |
| Used to configure/reuse components. | Used for data that changes over time and affects UI. |

Do not mutate props or state directly. In function components, use the setter returned by useState. In class components, use setState.

### Default prop values

For function components, JavaScript default parameters are a straightforward option:

```jsx
function Greeting({ name = 'Guest' }) {
  return <p>Hello, {name}</p>;
}
```

Class components can use static defaultProps where appropriate. Avoid treating defaultProps as a required modern pattern for function components.

### State updates in class components

Class `setState` schedules an update and shallowly merges the supplied object into state. When the next state depends on the previous state, use the updater function:

```jsx
this.setState(prevState => ({
  count: prevState.count + 1
}));
```

State updates may be batched; do not assume the state variable changes immediately after calling setState. `replaceState` is not a public API on modern React components.

### Pure components and render purity

A pure component should render the same output for the same props, state and context, without side effects during render. `React.PureComponent` uses shallow comparison of props and state to skip some class-component updates. `React.memo` provides a similar memoization option for function components. These optimizations are not substitutes for correct state design.

## Context and Prop Drilling

Prop drilling means passing data through intermediate components that do not use it, just so a deeply nested component can receive it. Context lets a component read a value from the nearest matching provider without manually passing it through every level.

```jsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <button className={theme}>Save</button>;
}

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}
```

Context is useful for values shared across a subtree, such as theme or locale. It is not automatically a replacement for every state-management solution. A context consumer is the older render-prop API; useContext is the common function-component API.

## Component Lifecycle

Class component lifecycle is commonly grouped into mounting, updating and unmounting.

| Phase | Important methods | Purpose |
|---|---|---|
| Mounting | constructor, render, componentDidMount | Initialize state, render and set up subscriptions or initial work. |
| Updating | render, componentDidUpdate, shouldComponentUpdate | Render changes, compare previous values and perform post-update work. |
| Unmounting | componentWillUnmount | Clean up subscriptions, timers and listeners. |

Important points:
- `render` should be pure; do not fetch data or mutate external state inside it.
- `componentDidMount` is commonly used for subscriptions or initial client-side work.
- `componentDidUpdate(prevProps, prevState)` runs after an update; compare previous and current values to avoid loops.
- `componentWillUnmount` cleans up resources created by the component.
- `componentWillMount`, `componentWillReceiveProps` and `componentWillUpdate` are legacy/unsafe lifecycle methods. Avoid them in new code.
- Function components typically express lifecycle-like synchronization with Hooks such as useEffect, including cleanup functions.

## Error Boundaries

Error Boundaries catch errors thrown while rendering descendant components and show a fallback UI. They are commonly implemented with class components using `static getDerivedStateFromError` and optionally `componentDidCatch`.

They do not catch errors in event handlers, most asynchronous callbacks, server-rendering, or errors thrown by the boundary itself. Handle those through normal error handling.

## Render Props and Higher-Order Components

- **Render prop:** a prop whose value is a function that returns UI, allowing a component to share behaviour while the caller controls rendering.
- **Higher-order component (HOC):** a function that takes a component and returns an enhanced component.
- Both are reusable composition patterns. Hooks often provide a simpler alternative for sharing stateful logic in modern function components.

## Event Handling and Arrow Functions

React event handlers are passed as functions, not called during render.

```jsx
function SaveButton() {
  function handleSave(event) {
    console.log('Saved', event.type);
  }

  return <button onClick={handleSave}>Save</button>;
}
```

In class components, regular methods do not automatically bind `this`. Common approaches include binding in the constructor or using a class-field arrow function. Inline arrow callbacks are also valid, but avoid unnecessary work in hot render paths.

## PropTypes

PropTypes is a runtime prop validation library historically used with React. It can warn about invalid prop types during development. TypeScript provides compile-time type checking and is commonly used in larger applications; PropTypes can still be useful in JavaScript projects.

## Tooling: Create React App and Modern Setup

Create React App (CRA) was a popular starter tool, but it is deprecated for new applications. For new projects, follow the current React documentation's recommendations, commonly using a framework or a modern build tool such as Vite. Older snippets using `ReactDOM.render` are legacy; modern client entry points use `createRoot` from `react-dom/client`.

## React vs Angular and React Native

| React (web) | Angular | React Native |
|---|---|---|
| JavaScript UI library. | Full web application framework. | Framework for native mobile UI using React concepts. |
| Uses React DOM to render browser elements. | Provides an integrated framework including routing and dependency injection. | Renders native platform components rather than browser DOM elements. |
| Commonly uses one-way data flow. | Supports its own template and binding model. | Uses JSX, components, props, state and platform APIs. |

React Native is not simply React running inside a mobile browser. React web components and React Native components target different rendering environments.

## Next.js

Next.js is a React framework that provides routing, server rendering, static generation, server/client component patterns, data-fetching conventions and production build features. It is not the same thing as React itself; it builds on React and supplies application-level structure.


## Rendering Strategies: CSR, SSR and SSG

Rendering strategy describes where and when HTML is produced. The best choice depends on SEO, freshness, interactivity, infrastructure and page-load requirements.

| Strategy | When HTML is generated | Strengths | Trade-offs / common fit |
|---|---|---|---|
| **CSR (Client-Side Rendering)** | Mainly in the browser using JavaScript. | Rich interaction after the app loads; useful for application-like experiences. | Initial content may depend on JavaScript execution; SEO and first-load performance need attention. |
| **SSR (Server-Side Rendering)** | On the server for each request (or as configured). | Sends meaningful HTML early; useful for dynamic, indexable pages. | Adds server work and requires hydration for interactive client components. |
| **SSG (Static Site Generation)** | At build time. | Prebuilt HTML can be served quickly and cached efficiently. | Content can become stale until regenerated or rebuilt; suitable for content that does not change on every request. |

A framework may combine these approaches on different routes or even within one application. SSR does not automatically guarantee good performance; data fetching, caching and hydration cost still matter.

### Hydration

Hydration attaches the client-side framework's behaviour to HTML that was already rendered on the server. React can then handle events and update the UI interactively.

Typical flow:

1. Server renders HTML and sends it to the browser.
2. Browser displays the HTML.
3. Client JavaScript loads and hydrates the relevant React tree.
4. Event handlers and client-side updates become active.

**Hydration mismatch** occurs when the initial client render does not match the server-rendered HTML. Common causes include rendering different values on server and client (for example, reading the current time or browser-only state during the initial render). Keep the initial output deterministic and move browser-only work into an appropriate client-side effect.

### React 19: Interview Notes

- **React Compiler:** can automatically optimize component rendering and reduce the need for manual memoization in supported setups; it is not a replacement for understanding render behaviour.
- **Actions and form actions:** support common asynchronous form workflows, including pending and error states.
- **use and Suspense:** React 19 supports reading resources such as promises with `use` in supported component contexts, integrating with Suspense.
- **Server Components:** allow supported components to render on the server and reduce the amount of JavaScript sent for those components. They are distinct from Client Components and depend on framework/build support.
- **Streaming SSR:** can progressively send rendered content rather than waiting for the entire page to be ready.

Do not describe every React 19 feature as automatically enabled in every React app; availability and setup depend on the framework and build environment.

## Web Components

Web Components are browser-native standards for creating reusable custom HTML elements. The main building blocks are:

- **Custom Elements:** define a new HTML element and its lifecycle callbacks.
- **Shadow DOM:** provides an encapsulated DOM subtree and scoped styles.
- **HTML Templates:** define markup that can be cloned and reused.

A custom element name must contain a hyphen:

```js
class UserBadge extends HTMLElement {
  connectedCallback() {
    this.textContent = this.getAttribute("name") ?? "Guest";
  }
}

customElements.define("user-badge", UserBadge);
```

Usage:

```html
<user-badge name="Fayaz"></user-badge>
```

Web Components can be used with different frameworks because they are based on browser standards. They are useful for design systems and framework-independent UI, but data binding, event conventions and styling integration should be considered when adopting them.


## useMemo vs useCallback

Both Hooks cache something between renders while their dependencies remain unchanged.

| Hook | Caches | Typical use |
|---|---|---|
| `useMemo` | A calculated value | Avoid repeating an expensive calculation. |
| `useCallback` | A function reference | Keep a callback stable when passing it to a memoized child or using it as a dependency. |

```jsx
const filteredUsers = useMemo(
  () => users.filter(user => user.active),
  [users]
);

const handleSelect = useCallback(
  (id) => setSelectedId(id),
  []
);
```

**Remember:** `useMemo` returns the cached result; `useCallback` returns the cached function. They are performance optimizations, not correctness requirements. Do not add them everywhere without a reason.

## Fetch API vs Axios

Both Fetch and Axios make HTTP requests from JavaScript. Fetch is built into modern browsers; Axios is a third-party HTTP client.

| Feature | Fetch | Axios |
|---|---|---|
| Availability | Built into modern browsers. | Requires installing/importing Axios. |
| JSON response | Call `response.json()`. | Response data is available as `response.data`. |
| HTTP errors | A 404/500 does not reject automatically; check `response.ok`. | Rejects the promise for non-2xx status codes by default. |
| Interceptors | No built-in interceptor API. | Supports request and response interceptors. |
| Timeout | Use AbortController. | Supports timeout configuration and AbortController signals. |
| Request/response transforms | Usually handled explicitly. | Provides convenient transforms and configuration. |

**Fetch example:**

```js
const response = await fetch("/api/users");

if (!response.ok) {
  throw new Error(`HTTP error: ${response.status}`);
}

const users = await response.json();
```

**Axios example:**

```js
import axios from "axios";

const response = await axios.get("/api/users");
const users = response.data;
```

**Interview takeaway:** Fetch is sufficient for many simple requests and avoids an extra dependency. Axios is useful when an application benefits from interceptors, shared configuration and its convenient error/response handling. Both support asynchronous requests and cancellation.


## Debounced API Search

**Debouncing** delays an operation until a specified quiet period has passed after the most recent call. In a search input, this prevents an API request from being sent for every keystroke.

A React implementation typically:
- Stores the input in state.
- Schedules a `setTimeout` inside `useEffect` for 500 ms.
- Clears the previous timer in the effect cleanup when the query changes.
- Uses `AbortController` to cancel a previous Fetch request when a newer query starts or the component unmounts.
- Tracks loading, error and result state separately.

Debounce and cancellation solve different problems: clearing the timer prevents a request that has not started; aborting prevents an obsolete request from continuing after it has started. See the complete [Debounced Search Component](./Programs.md#debounced-search-component-500-ms) example.
