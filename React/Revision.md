# React Revision Handbook

Quick revision: update an input from 123 to 456 when a button is clicked.

## Table of Contents

- [Using useState](#using-usestate--recommended)
- [Using useRef](#using-useref--direct-dom-access)
- [Quick comparison](#quick-comparison)
- [Interview questions](#interview-questions)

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

## Interview questions

1. **What is a controlled input?** An input whose value is driven by React state.
2. **How do you update a controlled input?** Call its state setter, such as setInputValue('456').
3. **What is an uncontrolled input?** An input whose current value is maintained by the DOM.
4. **What is useRef used for?** Persisting a mutable reference across renders, including references to DOM elements.
5. **Does changing ref.current trigger a render?** No.
6. **Why should you avoid mixing state and direct ref mutation for the same controlled input?** A later render can restore the value held in React state.
