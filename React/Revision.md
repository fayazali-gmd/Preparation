# React Revision Handbook

Quick revision: update an input from 123 to 456 when a button is clicked.

## Table of Contents

- [Using useState](#using-usestate--recommended)
- [Using useRef](#using-useref--direct-dom-access)
- [Quick comparison](#quick-comparison)
- [Interview questions](#interview-questions)
- [React Hooks](#react-hooks--quick-definitions)
- [Redux Concepts](#redux-concepts--quick-definitions)
- [React Fundamentals](#react-fundamentals)
- [Props, State and Components](#props-state-and-components)
- [Rendering and Composition](#rendering-and-composition)
- [Lifecycle and Errors](#lifecycle-and-errors)
- [Tooling and Related Frameworks](#tooling-and-related-frameworks)
- [Interview Quick Answers](#interview-quick-answers)

---

## Using useState — recommended

    const [inputValue, setInputValue] = useState('123');

    function handleClick() {
      setInputValue('456');
    }

    <input value={inputValue} readOnly />
    <button onClick={handleClick}>Update</button>

- useState stores the value in React state.
- value binds the input to state.
- setInputValue triggers a render with the new value.
- For an editable controlled input, add onChange and call setInputValue(event.target.value).

## Using useRef — direct DOM access

    const inputRef = useRef(null);

    function handleClick() {
      if (inputRef.current) {
        inputRef.current.value = '456';
      }
    }

    <input ref={inputRef} defaultValue="123" />
    <button onClick={handleClick}>Update</button>

Use a ref for imperative DOM work, not as the default way to manage UI state.

## Quick comparison

| useState | useRef |
|---|---|
| Holds reactive component state. | Holds a mutable reference. |
| Updating state triggers a render. | Changing ref.current does not trigger a render. |
| Suitable for controlled inputs. | Suitable for imperative DOM access and uncontrolled inputs. |

## React Hooks — Quick Definitions

| Hook | Remember |
|---|---|
| useState | Local component state. |
| useEffect | Synchronizes with external systems, e.g. fetches/subscriptions. |
| useContext | Reads nearest matching context value. |
| useRef | Mutable value/DOM reference; changing it does not re-render. |
| useMemo | Caches a calculated value while dependencies are unchanged. |
| useCallback | Caches a function reference while dependencies are unchanged. |
| useReducer | State managed by a reducer and actions. |
| useLayoutEffect | Runs after DOM mutations and before repaint; can block paint. |
| useImperativeHandle | Controls what a parent receives through a ref. |
| useDebugValue | Adds custom Hook information in React DevTools. |

**Key distinction:** useMemo caches a value; useCallback caches a function reference. useRef changes do not trigger rendering.

## Redux Concepts — Quick Definitions

| Concept | Remember |
|---|---|
| Store | Holds Redux application state. |
| Action | Plain object describing an event. |
| Reducer | Pure function: previous state + action → next state. |
| Dispatch | Sends an action to the store. |
| State | Current application data; update through new state values. |
| Selector | Reads or derives data from state. |
| Middleware | Wraps dispatch for logging, async workflows and side effects. |
| Thunk | Function that can dispatch actions and access state. |
| combineReducers | Combines reducers into a root reducer. |
| Provider | Makes the Redux store available to React descendants. |
| connect | HOC that connects a component to Redux. |
| useSelector | React-Redux Hook for reading selected store data. |
| useDispatch | React-Redux Hook for dispatching actions. |

**Important:** useSelector and useDispatch are React-Redux Hooks, not built-in React Hooks. Reducers should be pure; handle side effects in middleware or appropriate async logic.

## Interview questions

1. **What is a controlled input?** An input whose value is driven by React state.
2. **How do you update a controlled input?** Call its state setter, such as setInputValue('456').
3. **What is an uncontrolled input?** An input whose current value is maintained by the DOM.
4. **What is useRef used for?** Persisting a mutable reference across renders, including references to DOM elements.
5. **Does changing ref.current trigger a render?** No.
6. **Why should you avoid mixing state and direct ref mutation for the same controlled input?** A later render can restore the value held in React state.


## Libraries and Frameworks — Quick Revision

- **Library:** reusable code that your application calls through a public API.
- **Framework:** provides application structure and usually calls your code (inversion of control).
- **Standard library:** functionality supplied with a language/runtime.
- **Third-party library:** separately developed reusable package.
- **React:** JavaScript UI library.
- **Angular:** web application framework.
- **Node.js:** JavaScript runtime, not a framework.
- **Examples of libraries:** React, jQuery, NumPy, pandas.
- **Examples of frameworks:** Angular, Next.js, Spring.

**Interview answer:** With a library, your code is in control and calls the library; with a framework, the framework controls the application flow and calls your code.

## React Fundamentals

- **React:** JavaScript library for building component-based user interfaces.
- **JSX:** JavaScript syntax extension for writing markup-like UI descriptions.
- **Element:** Immutable description of what to render.
- **Component:** Function or class that returns React elements.
- **Virtual DOM:** In-memory UI description used in React's rendering process.
- **Reconciliation:** Determines what changed between previous and next UI descriptions.
- **Fiber:** React's internal rendering and scheduling architecture.
- **Key:** Stable identity for an item among siblings in a rendered list.

## Props, State and Components

- **Props:** Read-only inputs supplied by a parent.
- **State:** Component-owned data that changes over time and affects UI.
- **Function component:** Recommended default; can use Hooks.
- **Class component:** Supported, commonly found in legacy code and Error Boundaries.
- **PureComponent:** Class component with shallow prop/state comparison.
- **React.memo:** Memoizes a function component based on props comparison.
- **Context:** Shares a value through a component subtree without passing props at every level.
- **Prop drilling:** Passing props through intermediate components that do not use them.
- **Default function prop:** Use a JavaScript default parameter, e.g. `function Hello({name = 'Guest'})`.

## Rendering and Composition

- **createElement:** Creates a React element description.
- **cloneElement:** Creates a new element from an existing element with adjusted props/children.
- **Render prop:** Function prop that returns UI.
- **HOC:** Function that takes a component and returns an enhanced component.
- **Event handler:** Pass a function, e.g. `onClick={handleClick}`; don't call it during render.
- **render purity:** Render should not perform side effects.

## Lifecycle and Errors

- **Mounting:** constructor → render → componentDidMount (among other lifecycle steps).
- **Updating:** render and componentDidUpdate; shouldComponentUpdate can skip eligible updates.
- **Unmounting:** componentWillUnmount performs cleanup.
- **Legacy lifecycle methods:** componentWillMount, componentWillReceiveProps and componentWillUpdate are unsafe/deprecated.
- **Error Boundary:** Catches descendant render errors and displays fallback UI; class implementation uses getDerivedStateFromError and/or componentDidCatch.
- Error Boundaries do not catch event-handler or general asynchronous callback errors.

## Tooling and Related Frameworks

- **Create React App:** Deprecated for new projects; use current React setup guidance, often a framework or Vite.
- **createRoot:** Modern React DOM client entry point; ReactDOM.render is legacy.
- **React Native:** React-based native mobile UI, not browser DOM.
- **Next.js:** React framework with routing and server/static rendering features.
- **PropTypes:** Runtime prop validation; TypeScript provides compile-time type checking.

## Interview Quick Answers

1. **What are keys used for?** To give sibling elements stable identity across renders, especially when lists change.
2. **What is reconciliation?** React's process for determining the UI updates needed after elements, props or state change.
3. **What is Fiber?** React's internal architecture for scheduling and managing rendering work.
4. **What is the difference between an element and a component?** An element describes UI; a component produces elements.
5. **Why use Context?** To share a value across a component subtree without manually threading props through every level.
6. **What is a render prop?** A function passed as a prop that returns UI.
7. **What is an Error Boundary?** A component that catches descendant rendering errors and shows fallback UI.
8. **What is the purpose of componentWillUnmount?** Clean up subscriptions, timers and event listeners before removal.
9. **Is CRA recommended for a new app?** No; it is deprecated. Follow current React setup guidance.
10. **What is the difference between React and React Native?** React DOM renders web UI; React Native renders native mobile UI.


## Rendering and Web Components — Quick Revision

| Term | One-line answer |
|---|---|
| CSR | Browser builds the UI mainly by executing JavaScript. |
| SSR | Server generates HTML for a request; client hydration enables interaction. |
| SSG | HTML is generated at build time and served as static output. |
| Hydration | Attaching client-side React behaviour to server-rendered HTML. |
| Hydration mismatch | Server HTML and the client's initial render do not match. |
| React Compiler | Automatically optimizes supported React components and reduces some manual memoization. |
| Server Component | Component rendered on the server; it does not send its component implementation to the browser. |
| Streaming SSR | Sends rendered page content progressively as it becomes ready. |
| Web Component | Reusable custom HTML element based on browser standards. |
| Custom Element | User-defined HTML tag registered with `customElements.define()`. |
| Shadow DOM | Encapsulated DOM subtree with scoped styles. |

**SSR vs SSG:** SSR generates HTML per request; SSG generates HTML at build time.

**Hydration tip:** Keep the initial server and client output consistent; avoid browser-only or time-dependent values during the initial render.


## useMemo vs useCallback

- **useMemo:** Caches the result of a calculation.
- **useCallback:** Caches a function reference.
- Both depend on a dependency array and are performance optimizations.
- Use them when they prevent meaningful recalculation or unnecessary child renders—not automatically everywhere.

## Fetch vs Axios

- **Fetch:** Built into browsers; check `response.ok`; parse JSON with `response.json()`.
- **Axios:** External library; response body is in `response.data`; non-2xx responses reject by default.
- **Interceptors:** Built into Axios; Fetch requires a custom wrapper for similar behaviour.
- **Cancellation:** Both support AbortController.


## Debounced Search

- **Debounce:** Run the search after the user stops typing for 500 ms.
- Use `useEffect` + `setTimeout()` to schedule the request.
- Return cleanup that calls `clearTimeout()` to cancel the previous timer.
- Use `AbortController` to cancel an outdated in-flight Fetch request.
- Track `loading`, `error` and `users` with state.
- DummyJSON returns the matching users in `data.users`.
