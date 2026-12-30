# React Revision Handbook

Quick revision: update an input from 123 to 456 when a button is clicked.

## Table of Contents

- [Using useState](#using-usestate--recommended)
- [Using useRef](#using-useref--direct-dom-access)
- [Quick comparison](#quick-comparison)
- [Interview questions](#interview-questions)
- [React Hooks](#react-hooks--quick-definitions)
- [Redux Concepts](#redux-concepts--quick-definitions)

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
