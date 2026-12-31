# React Practice Programs

Small practical examples for React interview revision. Examples use modern function components unless a class component is specifically needed.

## 1. Render a list with stable keys

```jsx
function Users({ users }) {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

**Example input:** `[{ id: 1, name: 'Asha' }, { id: 2, name: 'Ravi' }]`

**Output:** A list containing Asha and Ravi.

**Logic:** map returns one element per user. The stable id key helps React preserve the correct item identity when the list changes.

## 2. Share a value using Context

```jsx
import { createContext, useContext } from 'react';

const LanguageContext = createContext('English');

function Label() {
  const language = useContext(LanguageContext);
  return <p>Language: {language}</p>;
}

export default function App() {
  return (
    <LanguageContext.Provider value="Telugu">
      <Label />
    </LanguageContext.Provider>
  );
}
```

**Output:** `Language: Telugu`

**Logic:** Label reads the closest provider value without receiving a language prop.

## 3. Update state using the previous value

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  function incrementTwice() {
    setCount(current => current + 1);
    setCount(current => current + 1);
  }

  return (
    <div>
      <p>{count}</p>
      <button onClick={incrementTwice}>Add 2</button>
    </div>
  );
}
```

**Output after one click:** `2`

**Logic:** Functional state updaters calculate each update from the latest queued state.

## 4. Class component lifecycle and cleanup

```jsx
import React from 'react';

class Clock extends React.Component {
  state = { time: new Date().toLocaleTimeString() };

  componentDidMount() {
    this.timerId = setInterval(() => {
      this.setState({ time: new Date().toLocaleTimeString() });
    }, 1000);
  }

  componentWillUnmount() {
    clearInterval(this.timerId);
  }

  render() {
    return <p>{this.state.time}</p>;
  }
}
```

**Output:** Displays the current time and refreshes every second.

**Logic:** Start the timer after mounting and clear it before unmounting to avoid a leaked interval.

## 5. Error Boundary with fallback UI

```jsx
import React from 'react';

class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error, info) {
    console.error('UI error:', error, info);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong.</h2>;
    }

    return this.props.children;
  }
}
```

**Usage**

```jsx
<ErrorBoundary>
  <Profile />
</ErrorBoundary>
```

**Logic:** If a descendant throws while rendering, React uses the fallback UI. This does not catch errors thrown in event handlers or ordinary asynchronous callbacks.

## 6. Render prop example

```jsx
function DataProvider({ render }) {
  const user = { name: 'Fayaz' };
  return render(user);
}

function App() {
  return (
    <DataProvider
      render={user => <h1>Hello, {user.name}</h1>}
    />
  );
}
```

**Output:** `Hello, Fayaz`

**Logic:** DataProvider supplies data while the caller decides what UI to render.

## 7. Create and clone an element

```jsx
import { createElement, cloneElement } from 'react';

const original = createElement('button', { className: 'primary' }, 'Save');
const updated = cloneElement(original, { disabled: true });

console.log(original.props.disabled); // undefined
console.log(updated.props.disabled);  // true
```

**Logic:** createElement creates an element description. cloneElement creates a new description with merged props; it does not mutate the original element.

## Practice checklist

- [ ] Render arrays with stable keys.
- [ ] Pass data through Context and read it with useContext.
- [ ] Use functional state updates when the next value depends on the previous value.
- [ ] Clean up timers and listeners in componentWillUnmount.
- [ ] Add an Error Boundary and explain what it cannot catch.
- [ ] Build a small render-prop component.
- [ ] Compare createElement and cloneElement.
