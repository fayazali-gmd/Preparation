# React Learning Handbook

Topic-wise notes for updating an input field when a button outside the input is clicked.

## Table of Contents

- [Update an Input Using State](#update-an-input-using-state)
- [Update an Input Using a Ref](#update-an-input-using-a-ref)
- [Controlled vs Uncontrolled Inputs](#controlled-vs-uncontrolled-inputs)
- [Choosing the Approach](#choosing-the-approach)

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
