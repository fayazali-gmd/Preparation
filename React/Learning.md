# React Learning Handbook

Topic-wise notes for updating an input field when a button outside the input is clicked.

## Table of Contents

- [Update an Input Using State](#update-an-input-using-state)
- [Update an Input Using a Ref](#update-an-input-using-a-ref)
- [Controlled vs Uncontrolled Inputs](#controlled-vs-uncontrolled-inputs)
- [Choosing the Approach](#choosing-the-approach)
- [React Hooks](#react-hooks--definitions)
- [Redux Concepts](#redux-concepts--definitions)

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
