# JavaScript Revision Handbook

A quick brush-up of the concepts covered so far. Focus on the key ideas and practise explaining the **bold technical terms** in your own words.

**Topics covered:** ECMAScript and JavaScript engines, parsing and AST, JIT and optimization, variables and data types, equality and coercion, arrays and objects, iteration, property descriptors, scope, functions and classes, `this` binding, DOM APIs and events, callbacks, Promises, Fetch API, Observables, `async`/`await`, event loop, concurrency and parallelism.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [JavaScript Foundations](#javascript-foundations) | ECMAScript, ES6 syntax, variables, strings, operators, coercion, arrays, destructuring, objects and memory. |
| [Operators and Value Semantics](#operators-and-value-semantics) | Logical short-circuiting, bitwise operators, coercion, eval risks and pass-by-value. |
| [Arrays, Iteration and Objects](#arrays-iteration-and-objects) | Array methods, loop selection, object APIs, enumeration and property descriptors. |
| [Functions and Modern Syntax](#functions-and-modern-syntax) | Arrow functions, default parameters, destructuring, IIFE, closures, currying, strict mode, rest/spread, generators and polyfills. |
| [DOM and Browser Events](#dom-and-browser-events) | Selection, live/static collections, DOM updates, event target, propagation and delegation. |
| [Execution and Async JavaScript](#execution-and-functions) | Scope, closures, functions, `this`, event loop, callbacks, Promises, Fetch API, async/await and Promise combinators. |
| [Mind Map](#mind-map) | One-screen overview of all covered topics. |
| [Flashcards](#flashcards) | Quick question-and-answer recall. |
| [Interview](#interview) | Answered questions from beginner to performance level. |
| [Daily Practice Questions](#daily-practice-questions) | 23 grouped questions on closures, prototypes, scope, arrays, object references and JavaScript behaviour. |

---

## JavaScript Foundations

### Core

| Concept | Remember |
|---|---|
| **JavaScript engine** | Processes and executes JavaScript. V8 is used by Chrome and Node.js. |
| **AST** | Tree representation of parsed program structure. |
| **JIT compilation** | Modern engines combine interpretation and runtime compilation/optimization. |
| **Hot code** | Frequently executed code that may be optimized. |
| **Deoptimization** | Leaves an optimized path when its assumptions fail. |
| **Ignition** | V8 bytecode interpreter. |
| **Sparkplug** | Fast baseline compiler; produces non-optimizing machine code from bytecode. |
| **Maglev** | Mid-tier optimizing JIT compiler. |
| **TurboFan** | Top-tier optimizing compiler. |

### Types

| Concept | Remember |
|---|---|
| **Declaration** | Introduces a name. |
| **Assignment** | Gives a value to a name. |
| `var` | Function-scoped (or top-level script global-scoped). |
| `let` | Block-scoped; can be reassigned. |
| `const` | Block-scoped; binding cannot be reassigned. |
| **Const array mutation** | `const` prevents rebinding, not mutation. Array elements can still be updated. |
| **Uninitialized `let` / `var`** | A declared binding without an assigned value reads as `undefined`. |
| **`const` initialization** | A `const` declaration must include an initial value. |
| **`null` vs `undefined`** | `undefined` commonly means no value was assigned; `null` is an intentional absence. |
| **Mixed arrays** | JavaScript allows mixed values; consistent element shapes are often easier to maintain. |
| **Dynamic typing** | A variable can hold values of different types. |
| **Primitive types** | `string`, `number`, `boolean`, `undefined`, `null`, `bigint`, `symbol`. |
| **Array check** | Use `Array.isArray(value)`; `typeof []` returns `"object"`. |
| **Null quirk** | `typeof null` returns `"object"`. |
| **`typeof` function** | A function value returns `"function"`; arrays and ordinary objects return `"object"`. |
| **Array detection** | `typeof []` is `"object"`; use `Array.isArray(value)`. |

## Operators and Value Semantics

### Operator quick reference

| Category | Examples | Remember |
|---|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**` | `+` can add or concatenate. |
| Assignment | `=`, `+=`, `-=` | Assign/update a binding. |
| Comparison | `==`, `===`, `!=`, `!==` | Prefer strict equality when coercion is not wanted. |
| Logical | `&&`, `||`, `!` | Short-circuit and return operand values. |
| Bitwise | `&`, `|`, `^`, `~`, `<<`, `>>`, `>>>` | Operate on 32-bit integer representations. |
| Other | `typeof`, `delete`, `new`, `void`, `in`, `instanceof` | Type, property, construction and related operations. |

**Quick examples:**
```js
5 + 3;          // 8
10 % 3;         // 1
let n = 5; n++; // n is 6
let x = 10; x += 5; // x is 15
5 == "5";       // true
5 === "5";      // false
true && false;  // false
true || false;  // true
!true;          // false
typeof 10;      // "number"
void 0;         // undefined
```

- `delete obj.key` removes a configurable object property, not a variable binding.
- `new Constructor()` creates an instance and invokes the constructor.
- **BigInt** and **Symbol** are also primitive types; arrays and functions are object values.

### Conditional statements

- `if` / `else if` / `else`: choose branches using Boolean conditions; suitable for ranges and compound conditions.
- `switch`: compares one expression with `case` values using strict equality (`===`).
- Use `break` to stop a matched case; without it, execution falls through.
- `default` runs when no case matches.

```js
const role = "admin";
switch (role) {
  case "admin":
    console.log("Full access");
    break;
  default:
    console.log("Standard access");
}
// Full access
```

### Math and Number quick reference

- `Math` is a non-constructor object; its methods are static.
- `Math.abs(-10)` → 10; `round(4.8)` → 5; `ceil(4.2)` → 5; `floor(4.8)` → 4.
- `Math.min(1, 2, 3)` → 1; `Math.max(1, 2, 3)` → 3.
- `Math.random()` returns a pseudo-random number in [0, 1), not including 1.
- Inclusive random integer: `Math.floor(Math.random() * (max - min + 1)) + min`.
- `Number(value)` returns a primitive number; `new Number(value)` creates a wrapper object (avoid in normal code).
- `toString(radix)` converts to a string; `toFixed(digits)` formats decimal places; `toPrecision(n)` formats significant digits.
- `toFixed()`, `toPrecision()` and `toLocaleString()` return strings.
- `toLocaleString("en-IN")` formats using Indian grouping, e.g. 1,000,000 → "10,00,000".
- `valueOf()` returns the primitive value of a Number wrapper.
- `Number.isNaN(value)` checks NaN without coercion; global `isNaN()` coerces first.
- `Number.isFinite(value)` checks finite number values without coercion; `Number.isInteger(value)` checks integer values.
- `Number.parseFloat("3.14px")` → 3.14; `Number.parseInt("10", 2)` → 2.
- `typeof NaN` is "number"; `NaN === NaN` is false.

### Short-circuiting

```js
false || 1 || 2; // 1
true || 1;       // true
0 && "hello";    // 0
"yes" && 42;     // 42
```

- `A || B`: returns A when A is truthy; otherwise evaluates and returns B.
- `A && B`: returns A when A is falsy; otherwise evaluates and returns B.
- These operators return operands, not necessarily Boolean values.
- `||` treats `0`, `false` and `""` as falsy; `??` falls back only for `null` and `undefined`.

### Coercion and equality

- **Implicit coercion:** JavaScript converts operands automatically in some operations.
- `"5" + 2` → `"52"`; `"5" - 2` → `3`.
- `5 == "5"` → `true`; `5 === "5"` → `false`.
- `null == undefined` → `true` (special loose-equality rule).
- `0 == false` → `true` (Boolean converts to number).
- `"1,2" == [1, 2]` → `true` (array converts to a primitive string).
- `[] === []` → `false` (distinct object references).
- Prefer `===` / `!==` unless coercion is intentional.

### Explicit conversion

| Conversion | Example | Result |
|---|---|---|
| Number to string | `(4).toString()` | `"4"` |
| Number to string | `String(4)` | `"4"` |
| String to number | `Number("15")` | `15` |
| String to number | `+"15"` | `15` |
| Implicit string coercion | `15 + ""` | `"15"` |

- Prefer `String(value)` and `Number(value)` for clear explicit conversions.
- `+value` is a concise numeric conversion.
- `Number("42px")` is `NaN`; `parseInt("42px", 10)` is `42`.
- `Number("")` and `Number(null)` are `0`; `Number(undefined)` is `NaN`.

### Boolean conversion

- `Boolean(value)` and `!!value` convert any value to a Boolean.
- Falsy values: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.
- `[]`, `{}`, `"false"` and `"0"` are truthy.

### Bitwise and unary reminders

- **Bitwise operators:** `&` AND, `|` OR, `^` XOR, `~` NOT, `<<` left shift, `>>` signed right shift, `>>>` zero-fill right shift.
- **`typeof`:** returns a type string.
- **`delete`:** removes a configurable object property; it does not delete a variable binding.
- **`new`:** creates an instance and invokes a constructor.
- **`void expression`:** evaluates the expression and returns `undefined`.
- **`eval()`:** executes a string as code; avoid it with untrusted input.

### Float to integer

| Method | 23.9 | -23.9 |
|---|---:|---:|
| `Math.trunc()` | 23 | -23 |
| `Math.floor()` | 23 | -24 |
| `Math.ceil()` | 24 | -23 |
| `Math.round()` | 24 | -24 |

- Prefer `Math.trunc()` to remove the fractional part toward zero.
- `value | 0` also truncates but coerces to signed 32-bit integer; large values can overflow and NaN/Infinity become 0. Avoid as a general conversion.

### Pass-by-value

JavaScript always passes arguments **by value**. When the value is an object, the copied value is a reference to the same object.

- Reassigning a primitive parameter does not change the caller's variable.
- Mutating an object through the copied reference changes the shared object.
- Reassigning the local object parameter does not reassign the caller's variable.

## Arrays, Iteration and Objects

### Array basics

- Create with an array literal: `const items = ["A", "B"]`; an empty array is `[]`.
- Indexes start at 0; read/update with `items[0]`; `items.length` gives the length.
- `push()` adds at the end; `pop()` removes from the end.
- `unshift()` adds at the beginning; `shift()` removes from the beginning.
- `new Array(3)` creates three empty slots, not `[3]`; prefer `[3]` for a one-item array.
- Use `for...of` for values, `forEach()` for callback side effects, and indexed `for` when the index is needed.
- Assigning `arr[5]` when the array is shorter can create empty slots; `length` becomes 6.

### Array methods

| Method | Purpose | Mutates source? |
|---|---|---:|
| `push()` / `pop()` | Add/remove at end. | Yes |
| `unshift()` / `shift()` | Add/remove at beginning. | Yes |
| `splice()` | Insert/remove/replace by index. | Yes |
| `slice()` | Shallow-copy a selected range. | No |
| `concat()` | Combine into a new array. | No |
| `join()` | Join items into a string. | No |
| `map()` | Transform into a new array. | No |
| `filter()` | Keep matching elements. | No |
| `find()` | First matching element. | No |
| `findIndex()` | Index of first matching element; -1 if none. | No |
| `at()` | Access by index; negative index counts from the end. | No |
| `lastIndexOf()` | Last matching value index, or -1. | No |
| `every()` | True when every present element passes the predicate. | No |
| `some()` | True when at least one present element passes the predicate. | No |
| `reverse()` | Reverse elements in place. | Yes |
| `Array.from()` | Creates an array from an iterable/array-like value; optional map callback. | No |
| `Set` | Stores unique values; `[...new Set(array)]` removes duplicate values. | No |
| `includes()` | Checks whether an element is present; returns a Boolean. | No |
| `reduce()` | Accumulate to one value. | No (unless callback mutates) |
| `forEach()` | Run side-effect callback; returns undefined. | No (unless callback mutates) |
| `sort()` | Sort in place; default order is string-based. | Yes |

Numeric sorting needs a comparator: `numbers.sort((a, b) => a - b)`.
- `toString()`: comma-separated string; `join(separator)`: custom separator.
- `push()` / `unshift()`: return new length; `pop()` / `shift()`: return removed item (or `undefined`).
- `indexOf()`: first matching index or -1; `includes()`: Boolean; `find()`: first matching item or `undefined`.
- `reverse()` and `sort()` mutate and return the same array.

### Iteration choice

| Construct | Iterates | Use |
|---|---|---|
| `for...in` | Enumerable property keys, including inherited enumerable keys. | Object keys with ownership checks. |
| `for...of` | Values from an iterator. | Arrays, strings, Maps, Sets and other iterables. |
| `Object.keys()` | Own enumerable string keys. | Object property names. |
| `Object.values()` | Own enumerable string-keyed values. | Object values. |
| `Object.entries()` | Own enumerable key/value pairs. | Both key and value. |

Use `Object.hasOwn(obj, key)` to check own-property membership. The `in` operator also checks the prototype chain.

### Object APIs and property flags

- `Object.assign(target, source)` copies enumerable own properties; it is a **shallow copy**.
- **writable:** value can be changed by ordinary assignment.
- **enumerable:** participates in common enumeration operations.
- **configurable:** can be deleted and descriptor attributes can generally be changed.
- **Symbol:** unique primitive often used as a non-colliding property key.
- **super:** in a derived class, accesses parent behaviour; a derived constructor calls `super(...args)` before using `this`.

## Functions and Modern Syntax

| Feature | Key idea |
|---|---|
| Function declaration | `function greet() {}` |
| Function expression | `const greet = function () {}` |
| Arrow function | `const greet = () => {}`; lexical `this`, not constructible. |
| IIFE | Function expression invoked immediately to create a scope. |
| Factory function | Ordinary function that returns a new object. |
| Functional inheritance | A factory creates an object and another function augments it; added methods can retain closure state. |
| Pure function | Same input gives same output; no observable side effects. |
| Rest parameter | `(...args)` collects remaining arguments into an array. |
| Spread syntax | `...iterable` expands values; array/object copies are shallow. |
| Generator | `function*()` pauses/resumes with `yield`; returns an iterator. |

### Function terminology and forms

- **Parameter:** named variable in a function definition, e.g. `name` in `function greet(name) {}`.
- **Argument:** actual value passed when calling it, e.g. `"John"` in `greet("John")`.
- **Named declaration:** `function greet(name) {}`; function declarations are hoisted.
- **Anonymous function expression:** `const greet = function (name) {}`; the variable binding is not initialized before its declaration.
- **Arrow function:** `const greet = name => "Hello " + name`; lexical `this`, no own `arguments`, not constructible.
- **IIFE:** function expression invoked immediately after creation.
- **Callback:** function passed to another function to be invoked by it.
- **Function constructor:** `new Function("a", "return a * 2")`; dynamically parses code, does not capture the local lexical scope, and should generally be avoided.

### Template literals
- Backticks create template literals; `${expression}` interpolates an evaluated expression.
- Support multiline text without manually inserting `\n`; escape a backtick with `\``.
- Tagged templates call a tag function with literal segments and interpolated values.

### Rest vs spread

- **Rest collects:** `function sum(...numbers) {}`.
- **Spread expands:** `const merged = [...first, ...second]`.
- Spread syntax creates shallow copies; nested references remain shared.

### ES6 syntax quick reference

| Feature | Recall |
|---|---|
| Arrow function | `const sum = (a, b) => a + b`; lexical `this`. |
| Default parameter | `function print(value = 5) {}`; default applies to omitted/`undefined`, not `null`. |
| Template literal | Backticks support interpolation `${name}` and multiline text. |
| Exponentiation | `2 ** 8` is `256`; equivalent to `Math.pow(2, 8)`. |
| String `includes()` | Case-sensitive substring check. |
| String `length` | Number of UTF-16 code units. |
| `toUpperCase()` / `toLowerCase()` | Return uppercase / lowercase strings. |
| `charAt(index)` | Character at index; empty string if out of range. |
| String `indexOf()` / `lastIndexOf()` | First / last matching index; -1 if absent. |
| String `concat()` | Combines strings; template literals are often clearer. |
| String `slice(start, end)` | Extracts a portion; end is exclusive. |
| String `replace()` | Replaces first string match; use regex `/g` for all matches. |
| `substr()` | Deprecated; prefer `slice()`. |
| String `startsWith()` | Case-sensitive prefix check. |
| String `repeat()` | Returns repeated text; count must be non-negative. |
| Array destructuring | Assigns array elements by position. |
| Destructuring swap | `[a, b] = [b, a]` swaps two variables without a temporary variable. |
| Object destructuring | Extracts properties by name; supports aliases and nested patterns. |
| Object property shorthand | `const obj = { a, b }` uses variable names as keys. |
| Method shorthand | `const obj = { run() {} }`; method `this` depends on call site. |
| `Object.assign()` | Copies into its first argument; shallow and mutates the target. |
| `Object.entries()` | Returns own enumerable string-keyed `[key, value]` pairs. |
| Object spread | `{ ...old, value: next }` makes a shallow top-level copy; later values win. |
| Promise `finally()` | Runs after either settlement; normally preserves the original result/reason. |

### Tooling reminders

- **ECMAScript:** specification for core JavaScript language features.
- **ES2015 / ES6:** two names for the 2015 edition.
- **Babel:** transforms source syntax/features according to configuration.
- **TypeScript:** adds static type checking; type annotations are generally erased when emitting JavaScript.
- **Webpack:** bundles modules and assets.
- **Webpack loader:** Transforms a source module/file before bundling.
- **Webpack plugin:** Hooks into the wider build lifecycle for tasks such as HTML generation or optimization.
- Modern browsers support many ES2015+ features; transpilation depends on target environments.

### Strict mode, polyfills and event-rate control

| Concept | Remember |
|---|---|
| **Strict mode** | Enables stricter rules; undeclared assignment throws ReferenceError. |
| **Strict-mode this** | Standalone ordinary function call has this = undefined. |
| **Automatic strict mode** | ES modules and class bodies are strict automatically. |
| **Polyfill** | Fallback implementation for an API missing in the target runtime. |
| **Feature detection** | Check whether the API exists before installing a fallback. |
| **Debounce** | Run after calls have stopped for the configured quiet period. |
| **Throttle** | Limit how often a function can execute during repeated events. |
| **Debounce use case** | Search input after typing pauses. |
| **Throttle use case** | Scroll/resize updates at a controlled rate. |

**Memory cue:** Debounce waits for silence; throttle enforces a rate limit.

### localStorage vs sessionStorage

| Feature | localStorage | sessionStorage |
|---|---|---|
| Lifetime | Persists until cleared / browser policy. | Page session; normally ends with the tab session. |
| Scope | Same origin, shared across same-origin tabs. | Same origin and top-level tab context. |
| Use | Persistent preferences. | Temporary per-tab state. |

- Both store string key/value pairs and expose `setItem()`, `getItem()`, `removeItem()`, `clear()`.
- `getItem()` returns `null` when a key is missing.
- Use `JSON.stringify()` / `JSON.parse()` for serializable objects and arrays; handle missing or invalid JSON.
- Web Storage is synchronous and quota-limited; writes may fail.
- Avoid storing secrets/tokens: same-origin JavaScript can read storage, including injected scripts after XSS.
- The `storage` event notifies other same-origin documents of changes; it does not fire in the document that made the change.

## DOM and Browser Events

### Browser popup dialogs

| Function | Purpose | Return |
|---|---|---|
| `alert(message)` | Information / OK dialog | `undefined` |
| `confirm(message)` | OK or Cancel confirmation | `true` / `false` |
| `prompt(message, defaultValue)` | Text input dialog | String / `null` on Cancel |

- Prompt Cancel returns `null`; submitting an empty field returns `""`.
- Built-in browser dialogs are synchronous and block page interaction while open.
- They are browser APIs, not available in every JavaScript runtime.


| Concept / API | Remember |
|---|---|
| `getElementById()` | Selects by ID. |
| `getElementsByClassName()` / `getElementsByTagName()` | Return live HTMLCollections. |
| `querySelector()` | First CSS-selector match or null. |
| `querySelectorAll()` | Static NodeList of matches. |
| `createElement()` | Creates an element node. |
| `appendChild()` / `insertBefore()` | Insert a node into the DOM. |
| `insertAdjacentHTML()` | Inserts markup at one of four relative positions; only use trusted HTML. |
| `textContent` | Plain text; does not parse the value as HTML. |
| `innerHTML` | Gets/sets markup; untrusted values can create XSS risk. |
| `innerText` | Rendered text that takes CSS into account. |
| `value` | Form control value. |
| `classList` | Add, remove, toggle and check CSS classes. |
| `setAttribute()` / `getAttribute()` / `removeAttribute()` | Set, read and remove attributes. |
| `remove()` / `removeChild()` | Remove an element/node. |
| `addEventListener()` | Register an event callback. |
| Inline handler (`onclick`) | Handler declared in HTML; generally prefer separation with `addEventListener()`. |
| `removeEventListener()` | Removes a listener using the same event type and function reference. |
| `dispatchEvent()` | Synchronously dispatches an event to a target. |
| `event.type` | Event name. |
| `event.currentTarget` | Element whose listener is running; differs from target when a descendant triggered it. |
| `event.key` / `event.code` | Keyboard key value / physical key identifier. |
| `event.clientX` / `event.clientY` | Pointer coordinates relative to viewport. |
| `ctrlKey` / `shiftKey` / `altKey` / `metaKey` | Modifier-key state on keyboard/pointer events. |
| Mouse / pointer events | `click`, `mouseover`, `mouseout`, `mousedown`, `mouseup`, `mousemove`. |
| Keyboard events | `keydown` fires on press; `keyup` fires on release. |
| Form events | `input`, `change`, `submit`, `focus`, `blur`. |
| `CustomEvent` | Creates an application-specific event; data can be passed in `detail`. |
| `removeEventListener()` | Remove the matching listener registration. |
| `event.target` | Element where the event originated. |
| Capturing | Event travels from ancestors toward the target. |
| Target | Event reaches its target element. |
| Bubbling | Event travels from the target back toward ancestors when the event bubbles. |
| `stopPropagation()` | Stops further propagation through the event path. |
| `preventDefault()` | Prevents a cancelable default action; does not stop propagation. |
| Event delegation | One parent listener handles events from descendants using target/closest. |

## Execution and Functions

### `this` quick rules

- Ordinary function `this` depends on the **call site**, not where the function was defined.
- `obj.method()`: `this` is `obj` (implicit binding).
- `fn.call(obj, ...args)` / `fn.apply(obj, args)`: invoke immediately with explicit `this`.
- `fn.bind(obj)`: returns a new function with `this` bound for later calls.
- Standalone ordinary call: `undefined` in strict mode; global object in non-strict script code.
- Arrow functions have lexical `this`; they do not create their own `this`.
- A constructor called with `new` gets a newly created instance as `this`.
- Top-level `this` depends on the environment: browser classic script → `window`; ES module → `undefined`; Node.js CommonJS module wrapper → `module.exports`.

### Execution

| Concept | Remember |
|---|---|
| **Call stack** | Tracks active function calls / execution contexts. |
| **Heap** | Conceptual memory area commonly used for dynamic objects. |
| **Execution context** | Environment in which JavaScript code is evaluated. |
| **Hoisting** | Declaration setup, not literal source-code movement. |
| **TDZ** | Period before a `let` / `const` binding is initialized. |
| **Lexical scope** | Inner code can access enclosing-scope bindings; outer code cannot access inner-only bindings. |
| **Function scope** | A `var` declared in a function belongs to that function. |
| **Block scope** | `let` and `const` are limited to their enclosing block. |
| **Variable lookup** | Search current scope, then outward through enclosing scopes. |
| **Missing binding** | Reading an undeclared/unavailable name throws ReferenceError; an existing binding holding undefined reads as undefined. |
| **Global scope** | Top-level bindings are available from the script's global scope (module scope differs from classic scripts). |
| **Function scope** | A `var` declared inside a function is local to that function. |
| **Block scope / TDZ** | `let` and `const` are block-scoped; accessing them before initialization throws ReferenceError. |
| **`var` inside a block** | `var` is not block-scoped; it is visible throughout its containing function. |
| **Outer-binding assignment** | An assignment without a local declaration can update an existing outer binding. |
| **Execution phases** | Declaration/binding setup happens before statements execute; assignments take effect when reached. |
| **Parsing** | Analyzes source syntax and builds an internal representation such as an AST; it is distinct from environment setup. |
| **Environment setup** | Establishes bindings; `var` starts as `undefined`, function declarations are available, and `let`/`const` remain uninitialized until evaluated. |

### Functions

| Concept | Remember |
|---|---|
| **Function reference** | `foo` refers to the function. |
| **Function invocation** | `foo()` calls the function. |
| **Return value** | A function without explicit `return` returns `undefined`. |
| **Side effect** | `console.log()` produces output; it is not the function's return value. |
| **First-class functions** | Can be assigned, passed and returned. |
| **Higher-order function** | Accepts a function as an argument or returns a function. |
| **Arrow function return** | A concise body returns its expression; a block body needs an explicit `return`. |
| **Higher-order functions** | Accept or return functions. |
| **Callback** | A function passed to another function to be invoked by it. |
| **Call site** | The location where a function is invoked. |
| **Implicit `this`** | The receiver immediately before the dot supplies `this`. |
| **Default binding** | Standalone ordinary function: global object in non-strict code; `undefined` in strict mode. |
| **Explicit binding** | `call()` and `apply()` supply `this` for an immediate invocation. |
| **`call()`** | Invokes immediately; arguments are passed individually. |
| **`apply()`** | Invokes immediately; arguments are passed as an array or array-like value. |
| **`bind()`** | Returns a new function with a bound `this`; does not invoke immediately. |
| **`new` binding** | Creates an instance and uses it as the constructor's `this`; takes precedence over other binding rules. |
| **Prototype methods** | Class methods are generally shared through the class prototype. |
| `extends` | Declares a derived class and establishes prototype inheritance. |
| `super()` | Calls the base constructor; required before using `this` in a derived constructor. |
| **Method overriding** | A derived class can define a method with the same name as a base-class method. |




### JSON quick revision

- **JSON:** Language-independent text format for structured data exchange; inspired by JavaScript object literals, but not the same thing.
- **Valid values:** Object, array, string, number, boolean and `null`.
- **Syntax:** Double-quoted keys/strings; no comments, trailing commas, `undefined`, functions, symbols, `NaN` or `Infinity`.
- **`JSON.parse(text)`:** JSON text → JavaScript value; invalid text throws `SyntaxError`.
- **`JSON.stringify(value)`:** Supported JavaScript value → JSON text.
- **Pretty print:** `JSON.stringify(value, null, 2)`.
- **Replacer:** Second argument can filter or transform serialized values.
- **Serialization edge cases:** Undefined/function/symbol object properties are omitted; those array entries become `null`; `NaN`/Infinity become `null`; BigInt and circular references throw by default.
- **API response:** `await response.json()` parses the body and returns a Promise.
- **JSON request:** Set `Content-Type: application/json` and use `JSON.stringify(data)` for the body.
- **HTTP status:** Check `response.ok`; a 404/500 does not normally reject `fetch()`.
- **JSON Schema:** Describes expected JSON structure, types and constraints for validation.
- **JSONP:** Legacy script-tag callback technique; prefer CORS-enabled APIs and `fetch()`.
- **Security:** Treat parsed data as untrusted; validate it and never use `eval()` to parse JSON.

### Sync vs async quick revision

| Synchronous | Asynchronous |
|---|---|
| Current operation completes before the next statement proceeds. | Program can continue while an operation is pending. |
| Long-running work blocks the current JavaScript thread. | Completion is handled later through callbacks, Promise reactions or async continuations. |
| Executes on the current call stack. | Does not automatically mean parallel execution. |

- A callback can be synchronous or asynchronous; it depends on when the receiving function invokes it.
- `setTimeout(fn, 0)` schedules a later task; it does not run immediately.
- `async` functions always return Promises.
- `await` pauses the current async function's continuation, not the whole JavaScript thread.
- Promise handlers run as microtasks; timer callbacks run as tasks.

### Async execution and concurrency

| Concept | Remember |
|---|---|
| **Timer** | `setTimeout` schedules a callback to become eligible after a minimum delay; it does not pause or interrupt the script. |
| **Synchronous blocking** | Long-running synchronous JavaScript keeps the call stack busy and delays timer callbacks, even after their delay has elapsed. |
| **Zero-delay timer** | `setTimeout(callback, 0)` runs after current synchronous work; it is not immediate. |
| **Task** | Timer callbacks and many host callbacks are scheduled as tasks. |
| **Microtask** | Promise handlers run as microtasks; pending microtasks are processed after the current task before the next task is selected. |
| **Event-loop order** | Finish current synchronous task; drain microtasks; then select the next eligible task. |
| **Microtask priority** | Microtasks run at the microtask checkpoint before the next task is selected. |
| **Asynchronous** | Lets the program make progress while an operation is pending; it does not automatically mean parallel. |
| **Process** | A running program. |
| **Thread** | An execution path within a process; it has its own call stack. |
| **Concurrency** | Multiple tasks make progress over an overlapping period, often by interleaving. |
| **Parallelism** | Multiple tasks execute simultaneously, commonly on different cores. |
| **Callback** | A function passed to another function to be invoked as follow-up work; it may be synchronous or asynchronous. |
| **Inversion of control** | The caller supplies a callback; the receiving function decides when to invoke it. |
| **Promise** | Represents an eventual outcome: pending, fulfilled or rejected. |
| **Promise chain** | Every `.then()` returns a new Promise; fulfillment/rejection flows to later handlers. |
| **Promise recovery** | A `.catch()` that returns normally fulfills the chain; throwing/rejecting keeps it rejected. |
| **`finally()`** | Runs after settlement and normally preserves the previous value or error. |
| **fetch()** | Returns a Promise; the first fulfillment handler receives a `Response` object. |
| **response.json()** | Reads and parses the response body asynchronously and returns another Promise. |
| **HTTP error status** | A 404 or another non-2xx status does not normally reject `fetch()`; check `response.ok` / `status`. |
| **Promise chain** | `.then()` handles fulfillment, `.catch()` handles rejection and `.finally()` runs after settlement. |
| **Error propagation** | A thrown error or rejection moves downstream until a rejection handler catches it. |
| **async function** | Always returns a Promise. |
| **await** | Pauses the current async function's continuation, not the JavaScript thread. |
| **Returning an Error from catch** | Converts the async function's result to a fulfilled Promise containing that Error; `throw error` preserves rejection. |
| **Closure** | A function retains access to the lexical environment it needs after the outer function has returned. |
| **`return bar`** | Returns the function reference; caller can invoke it later. |
| **`return bar()`** | Invokes `bar` immediately and returns its result. |

**Timer example:**

```js
console.log("hello");
setTimeout(() => console.log("world"), 2000);
console.log("done");

// hello
// done
// world
```

The delay is a minimum wait, not an exact execution time. A queued callback cannot interrupt synchronous JavaScript.

**Blocking example:**

```js
console.log("hello");
setTimeout(() => console.log("world"), 1000);

const start = Date.now();
while (Date.now() - start < 3000) {}

console.log("done");
```

Output order: `hello` → `done` → `world`. The timer becomes eligible after about 1 second, but the synchronous loop holds the call stack for about 3 seconds.

**Zero-delay example:** `setTimeout(() => console.log("world"), 0)` still runs after the current synchronous statements.

### Sequential await vs Promise.all

- **Sequential:** `const user = await getUser(); const products = await getProducts();` — second call starts after the first finishes.
- **Concurrent:** `const [user, products] = await Promise.all([getUser(), getProducts()]);` — independent calls are started before waiting for both.
- Use sequential `await` when the second operation depends on the first result.
- Promise.all rejects when an input rejects; it does not automatically cancel sibling operations.
- Concurrency is not the same as CPU parallelism.

### Promise combinators

| Method | Resolves when | Rejects when |
|---|---|---|
| `Promise.all()` | All inputs fulfil; returns values in input order. | Any input rejects. |
| `Promise.race()` | First input settles. | First settled input rejects. |
| `Promise.allSettled()` | All inputs settle; returns outcome objects. | It does not reject because an input rejects. |
| `Promise.any()` | First input fulfils. | All inputs reject; throws AggregateError. |

The combinators do not automatically cancel other operations when the aggregate Promise settles.

### Promise creation and async/await — interview reminders

- `new Promise((resolve, reject) => ...)` runs its executor immediately and synchronously.
- The executor usually starts or wraps an asynchronous operation; the Promise constructor does not create a new thread.
- `resolve(value)` fulfils the Promise; `reject(reason)` rejects it. A Promise settles only once.
- Prefer rejecting with an `Error` object so the caller receives a useful message and stack.
- `.then()` handles fulfilment; `.catch()` handles rejection; both return a new Promise.
- `.finally()` runs after either outcome and normally preserves the original result or rejection reason.
- Promise handlers run as microtasks after the current synchronous task.
- `async` functions always return Promises; `await` suspends only the current async function's continuation.
- Use sequential `await` for dependent work; use `Promise.all()` for independent work that can start concurrently.

### Fetch API quick revision

- **`fetch(url, options)`:** Starts an HTTP request and returns a Promise for a `Response`.
- **Success check:** `response.ok` is true for HTTP 200–299. A 404/500 normally fulfils the fetch Promise; check status yourself.
- **Read body:** `response.json()`, `text()`, `blob()`, `arrayBuffer()`; body is normally consumed once.
- **JSON request:** Set `Content-Type: application/json` and pass `JSON.stringify(data)` as the body.
- **Options:** `method`, `headers`, `body`, `mode`, `credentials`, `cache`, `signal`.
- **CORS:** Server response headers control whether browser JavaScript can read cross-origin responses. `no-cors` is not a workaround; it returns an opaque response.
- **Cancellation:** Pass an `AbortController().signal`; call `controller.abort()` to cancel.
- **Concurrency:** Use `Promise.all()` for independent requests; check every HTTP response status before parsing.
- **JSONPlaceholder:** Fake REST API for learning/testing; simulated writes are not persisted. [Guide](https://jsonplaceholder.typicode.com/guide/).
- **Security:** Prefer HTTPS, encode URL query values, validate response data and do not hard-code real authorization tokens.

### Promise and fetch flow

```js
fetch(url)
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => console.error(error))
  .finally(() => console.log("Request finished"));
```

Remember:
- Promise states: **pending**, **fulfilled**, **rejected**.
- `fetch()` resolves to a `Response`; `response.json()` returns another Promise.
- A non-2xx status does not automatically reject `fetch()`; inspect `response.ok`.
- A rejection travels downstream. A second callback to `.then(success, failure)` handles rejection of the preceding Promise, not an error thrown inside that same `success` callback.
- A `.catch()` that returns normally recovers the chain; if it returns nothing, the next `.then()` receives `undefined`.

### async / await

```js
async function fetchData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

- `async` always returns a Promise.
- `await` pauses only the current async function's continuation.
- Use `try/catch` for rejected Promises and thrown errors.
- Top-level `await` is supported in JavaScript modules.

### Closures and scope

```js
function createCounter() {
  let count = 0;
  return () => ++count;
}

const counter = createCounter();
counter(); // 1
counter(); // 2
```

The returned function retains access to the `count` binding even after `createCounter()` has returned. The function's execution context leaves the call stack; the lexical environment remains available because the closure refers to it.



## Mind Map

```text
JavaScript
├── Language
│   ├── ECMAScript editions / JavaScript
│   ├── Babel / TypeScript / Webpack
│   └── Console and debugging
├── Foundations
│   ├── Variables / scope / TDZ
│   ├── Primitive and object values
│   ├── Operators / coercion / short-circuit
│   ├── Arrays / methods / iteration
│   └── Objects / descriptors / Symbols
├── Functions
│   ├── Declarations / expressions / arrows / IIFE
│   ├── First-class / higher-order / callbacks
│   ├── Pure functions / factories / constructors
│   ├── this / call / apply / bind / new
│   └── Rest / spread / generators
├── Browser
│   ├── DOM selectors
│   └── Capturing / target / bubbling / delegation
└── Async
    ├── Event loop / tasks / microtasks
    ├── Callbacks
    ├── Promises / chains / combinators
    ├── Fetch / response parsing / CORS
    └── async / await / error handling
```

## Flashcards

| Question | Answer |
|---|---|
| What does an AST represent? | The hierarchical structure of a program after parsing. |
| Which engines were discussed? | V8 (Chrome and Node.js) and SpiderMonkey (Firefox). |
| Is JavaScript only interpreted? | No. Modern engines combine interpretation and JIT compilation. |
| What is hot code? | Code that executes frequently. |
| What is deoptimization? | Leaving a specialized optimized path when its assumptions are invalid. |
| Declaration vs assignment? | Declaration introduces a name; assignment gives it a value. |
| Can a `const` object's properties change? | Yes. The binding cannot be reassigned, but the object can be mutated. |
| What is the output of `console.log(arr[1] = 99)`? | `99`. An assignment expression evaluates to the assigned value. |
| Why does changing `arr[1]` work when `arr` is declared with `const`? | `const` prevents rebinding the variable, not mutating the array object. |
| **Q18. What is the result of `typeof null` in JavaScript?** | **A — `"object"`**. This is a historical JavaScript quirk; `null` itself is a primitive value. |
| What does a declared `let value;` contain initially? | `undefined`. |
| Can `const` be declared without an initial value? | No. A `const` declaration must be initialized. |
| What is the difference between `null` and `undefined`? | `undefined` commonly represents an unassigned/absent value; `null` is an intentional absence. |
| Is a mixed-type JavaScript array invalid? | No. JavaScript permits mixed values, although consistent element shapes are usually easier to maintain. |
| What are examples of non-primitive values? | Ordinary objects, arrays and functions (functions are callable objects). |
| How do you check an array? | `Array.isArray(value)`. |
| What does the call stack track? | Active function calls / execution contexts. |
| What is the TDZ? | The period before a `let` or `const` binding is initialized. |
| What does a function return without explicit return? | `undefined`. |
| Is `console.log()` a return value? | No. It is a side effect. |
| What does `typeof function () {}` return? | `"function"`. |
| What does `typeof []` return? | `"object"`; use `Array.isArray()` to check arrays. |
| Does parsing simply mean allocating memory for variables? | No. Parsing analyzes syntax; binding setup/declaration instantiation and execution are distinct conceptual stages. |
| What is available before a `var` assignment executes? | The binding exists and is initialized to `undefined`; the assignment takes effect when execution reaches it. |
| What is the difference between `foo` and `foo()`? | `foo` is a function reference; `foo()` invokes it and evaluates to its return value. |
| What does a block-bodied arrow function return without `return`? | `undefined`. |
| What does a concise arrow body return? | Its expression is returned implicitly. |
| What are the three first-class function capabilities? | Assign functions to variables, pass them as arguments and return them from functions. |
| What makes a function higher-order? | It accepts a function as an argument or returns a function. |
| What are the three main scope types? | Global scope, function scope and block scope. |
| What happens when a function reads a `var` declared only inside another function? | It is outside that variable's function scope and causes a ReferenceError. |
| What happens when a function assigns to a name that exists in an outer scope but has no local declaration? | The assignment updates the existing outer binding. |
| What happens when `let` is read before initialization? | A ReferenceError is thrown because the binding is in the temporal dead zone. |
| Can a 1-second timer run while a 3-second synchronous loop is executing? | No. Its callback becomes eligible after 1 second but waits until the current synchronous task finishes. |
| What is the order for `console.log('hello'); setTimeout(..., 0); console.log('done')`? | `hello`, `done`, then the timer callback. |
| What is ECMAScript? | The standard that defines the core syntax and behaviour implemented by JavaScript engines. |
| What is ES2015 also called? | ES6. |
| Is Babel the same as Webpack? | No. Babel transforms code; Webpack bundles modules and assets. |
| What does TypeScript add? | Static type-checking features and type annotations that are transformed into JavaScript. |
| What does `console.table()` do? | Displays tabular data in a table-like console view. |
| What do the second and third arguments of JSON.stringify() do? | The replacer filters/transforms values; the space argument controls indentation for readable output. |
| How do Boolean(value) and !!value work? | Both convert a value to its truthy/falsy Boolean result. |
| Which ordinary values are falsy in JavaScript? | false, 0, -0, 0n, empty string, null, undefined and NaN. |
| Why is value | 0 not a general replacement for Math.trunc()? | It converts to signed 32-bit integer and can overflow or turn NaN/Infinity into 0. |
| What are V8's modern JavaScript execution tiers? | Ignition interpreter, Sparkplug baseline compiler, Maglev mid-tier optimizing compiler and TurboFan top-tier optimizing compiler. |
| What is implicit type coercion? | Automatic conversion of operands/values by JavaScript during an operation. |
| What does `"5" + 2` produce? | `"52"`, because + performs string concatenation in this case. |
| What is short-circuit evaluation? | Logical operators stop evaluating once the final operand result is determined. |
| Does `||` always return a Boolean? | No. It returns one of its operand values. |
| What is the difference between slice and splice? | slice returns a shallow copy; splice mutates the array. |
| Does map mutate the original array? | No; it returns a new array of callback results. |
| What does forEach return? | undefined. |
| Does sort mutate an array? | Yes. sort mutates the source array; use a comparator for numeric sorting. |
| What does for...in iterate? | Enumerable property keys, including inherited enumerable keys. |
| What does for...of iterate? | Values produced by an object's iterator. |
| What does Object.entries() return? | An array of own enumerable [key, value] pairs. |
| What does the in operator check? | Whether a property exists on the object or its prototype chain. |
| What does Object.hasOwn() check? | Whether a property is an own property of the object. |
| What does writable mean in a property descriptor? | Whether the property's value can be changed through ordinary assignment. |
| What does enumerable mean? | Whether the property appears in common enumeration operations. |
| What does configurable mean? | Whether the property can be deleted and its descriptor attributes can generally be changed. |
| Is JavaScript pass-by-reference? | No. It passes values; for objects, the copied value is a reference to the same object. |
| What is an IIFE? | A function expression invoked immediately after it is created. |
| What is a factory function? | A function that creates and returns an object. |
| What is functional inheritance? | A factory-based composition pattern that augments a returned object with additional behaviour, often using closures. |
| How do you remove duplicate primitive values from an array? | `[...new Set(array)]`; it preserves first-seen order. |
| Does Set remove duplicate objects with identical properties? | No. Objects are compared by reference identity, not by their property contents. |
| What is the difference between Array.map() and Array.from(arrayLike, mapFn)? | Both can transform values; Array.from also creates an array from iterable/array-like input, while map is designed for arrays. |
| How do you swap two variables with destructuring? | `[a, b] = [b, a]`. |
| What is a pure function? | Same inputs produce the same output, with no observable side effects. |
| What does a rest parameter do? | Collects remaining function arguments into an array. |
| What does spread syntax do? | Expands an iterable or object's enumerable properties in a supported context. |
| Are spread copies deep copies? | No. Array/object spread makes shallow copies. |
| What does a generator function use to pause? | `yield`; calls to next() resume execution. |
| What does JSON.stringify() do? | Serializes supported JavaScript values into JSON text. |
| What does JSON.parse() do? | Parses valid JSON text into a JavaScript value; invalid JSON throws SyntaxError. |
| What are the four Promise combinators? | all, race, allSettled and any. |
| What does Promise.all() do on one rejection? | The aggregate Promise rejects; other input operations are not automatically cancelled. |
| What does Promise.race() return? | The outcome of the first input Promise to settle, whether fulfilled or rejected. |
| What does Promise.any() return? | The first fulfilled result; rejects with AggregateError if all inputs reject. |
| What does Promise.allSettled() return? | An array describing every input's fulfilled/rejected outcome. |
| What does Array.prototype.findIndex() return? | The index of the first element matching the predicate, or -1 if no element matches. |
| What does Array.prototype.at(-1) return? | The last element of the array. |
| When should independent asynchronous calls use Promise.all()? | When all results are needed and none of the calls depends on another's result. |
| What is the difference between a Webpack loader and plugin? | A loader transforms a module; a plugin extends the broader build/compilation process. |
| What does response.blob() return? | A Promise for a Blob representing the response body. |
| What is CORS? | Browser-enforced cross-origin access control based on server response headers. |
| What is the DOM? | A tree representation of an HTML document exposed through browser APIs. |
| What is event capturing? | Propagation from ancestors toward the event target. |
| What is event bubbling? | Propagation from the target back toward ancestors for bubbling events. |
| What does preventDefault() do? | Prevents a cancelable default action; it does not stop event propagation. |
| What does stopPropagation() do? | Stops further propagation through the event path. |
| What is a call site? | The location where a function is invoked. |
| What determines `this` for a regular function? | How the function is called. |
| What does `call()` do? | Invokes a function immediately with a supplied `this`; arguments are passed individually. |
| What does `apply()` do? | Invokes immediately with a supplied `this`; arguments are passed as an array or array-like value. |
| What does `bind()` do? | Returns a new function with a bound `this`; it does not invoke immediately. |
| What happens when a method reference is copied and called alone? | The original object is not automatically retained as `this`. |
| What does `new` do? | Creates an instance and runs the constructor with the new object as `this`. |
| Where are class methods generally stored? | On the class prototype, shared by instances. |
| What is lexical scope? | Inner code can access variables from enclosing scopes; enclosing code cannot access inner-only bindings. |
| What is the difference between missing and undefined bindings? | An existing binding with value undefined reads as undefined; a missing binding causes ReferenceError. |
| Does setTimeout pause JavaScript? | No. It schedules a callback that becomes eligible after a minimum delay. |
| What is concurrency? | Multiple tasks make progress over an overlapping period, often interleaved. |
| What is parallelism? | Multiple tasks execute simultaneously. |
| Does asynchronous mean parallel? | No. Async I/O can allow concurrency without parallel JavaScript execution. |
| What happens when the call stack is still executing synchronous JavaScript? | Queued callbacks wait; another JavaScript callback does not interrupt the current task. |
| What happens after the current task completes? | The microtask queue is drained before the event loop selects the next task. |
| Are microtasks and tasks stored in one universal queue? | No. Browsers have task sources/queues and scheduling rules; Promise reactions are microtasks. |
| What does a callback demonstrate about control flow? | Inversion of control: the receiving function decides when to invoke the supplied callback. |
| What does a Promise represent? | A placeholder for the eventual result of an asynchronous operation. |
| Does every `.then()` return the same Promise? | No. Every `.then()` call returns a new Promise. |
| What happens when a fulfillment handler throws? | Its returned Promise becomes rejected and the error moves downstream to a rejection handler. |
| Does the second argument to `.then()` catch an error thrown inside its success handler? | No. It handles rejection of the preceding Promise; the thrown error is handled farther downstream. |
| What happens when `.catch()` returns normally? | It recovers the chain and the next fulfillment handler can run with the returned value. |
| What does `finally()` normally preserve? | The previous fulfillment value or rejection reason. |
| What is the difference between `return bar` and `return bar()`? | The first returns the function; the second calls it immediately and returns its result. |
| What does `return error` in an async catch do? | It fulfills the returned Promise with the Error object; `throw error` preserves rejection. |
| What are the three Promise states? | Pending, fulfilled and rejected. |
| What does `fetch(url)` return? | A Promise that fulfills with a `Response` when the request completes. |
| What does `response.json()` return? | A Promise for the parsed response body. |
| Does a 404 response automatically reject `fetch()`? | No. Check `response.ok` or `response.status`. |
| What is callback hell? | Deeply nested callbacks that make asynchronous control flow hard to read and maintain. |
| What does `.finally()` do? | Runs after the Promise chain settles, whether fulfilled or rejected. |
| Does the second argument to `.then()` catch an error thrown in its success callback? | No. That error rejects the Promise returned by that `.then()`; handle it downstream. |
| What does an async function always return? | A Promise. |
| What does await pause? | The continuation of the current async function, not the entire JavaScript thread. |
| What is a closure? | A function together with access to the lexical environment it needs. |
| Can a closure access a variable after its outer function returns? | Yes, while the closure keeps that lexical binding reachable. |
| What happens to a local variable inside a block declared with let? | It is not accessible outside that block. |
| Is var block-scoped? | No. var is function-scoped (or top-level scoped in a script). |

| What does `null == undefined` return? | `true`, due to a special abstract-equality rule. |
| What does `0 == false` return? | `true`; Boolean is converted to number 0. |
| Why can `"1,2" == [1, 2]` be true? | The array converts to the primitive string `"1,2"`. |
| What happens when `obj.someprop` is missing? | Reading it returns `undefined`; reading `.x` from that undefined value throws TypeError. |
| How can optional chaining avoid that nested-access error? | Use `obj.someprop?.x`; it returns undefined when the intermediate value is nullish. |
| Which DOM collection is live: getElementsByClassName or querySelectorAll? | getElementsByClassName returns a live HTMLCollection; querySelectorAll returns a static NodeList. |
| What does event.target identify? | The element on which the event originated, even when a listener is attached to an ancestor. |
| What is the difference between preventDefault and stopPropagation? | The first cancels a cancelable default action; the second stops propagation along the event path. |
| What does textContent do differently from innerHTML? | textContent inserts/reads text without parsing it as markup; innerHTML reads/writes markup. |
| Why should untrusted text not be assigned to innerHTML? | It can be interpreted as HTML and create an XSS vulnerability; use textContent for plain text. |
| What does extends do in a class declaration? | Establishes inheritance from a base class. |
| Why must a derived constructor call super() before using this? | The base constructor must initialize the derived instance before the derived constructor can access this. |
| What does method overriding mean? | A derived class supplies its own implementation of an inherited method. |
| What is the difference between a Promise and an Observable? | A Promise represents one eventual outcome; an Observable can emit multiple values over time and uses subscriptions. |

| What does strict mode do? | Enables stricter language rules and turns some silent mistakes into errors. |
| How do you enable strict mode in a classic script? | Put "use strict" at the beginning of the script or function body. |
| Which JavaScript constructs are strict automatically? | ES modules and class bodies. |
| What happens when an undeclared variable is assigned in strict mode? | A ReferenceError is thrown. |
| What is a polyfill? | A fallback implementation that provides an API when the target runtime does not support it natively. |
| What is feature detection? | Checking for a capability/API at runtime before using it or installing a fallback. |
| What is debouncing? | Delaying execution until a configured quiet period has passed since the most recent call. |
| What is throttling? | Limiting how frequently a function can execute over time. |
| When should you use debounce instead of throttle? | When you want one action after repeated activity stops, such as a search after typing pauses. |
| When should you use throttle instead of debounce? | When periodic updates should continue during ongoing activity, such as scroll handling. |

| What does a default parameter use when the caller passes null? | It uses null; defaults apply when the argument is omitted or undefined. |
| What does `2 ** 8` return? | 256. It is equivalent to `Math.pow(2, 8)`. |
| What does `"apple".includes("pl")` return? | true; includes performs a case-sensitive substring check. |
| What does `"apple".startsWith("ap")` return? | true; startsWith checks a case-sensitive prefix. |
| What does `"ab".repeat(3)` return? | "ababab". |
| How does array destructuring choose values? | By position in the array. |
| How does object destructuring choose values? | By property name; patterns can rename or extract nested properties. |
| What does `const obj = { a, b }` mean? | Property shorthand; equivalent to `{ a: a, b: b }`. |
| Does Object.assign() mutate its source objects? | It mutates its first argument (the target), not the source objects. |
| What does Object.entries(obj) return? | An array of own enumerable string-keyed [key, value] pairs. |
| Is object spread a deep copy? | No. It creates a shallow copy; nested references remain shared. |
| What does Promise.finally() receive as an argument? | It does not receive the fulfilment value or rejection reason; it is intended for cleanup. |

## Interview

### Beginner

1. **What is a JavaScript engine?**

   A **JavaScript engine** is a runtime component that parses, compiles or interprets, and executes JavaScript code. Examples include **V8** (Chrome and Node.js) and **SpiderMonkey** (Firefox).

2. **What is the difference between V8 and a browser?**

   **V8 is an engine**, not a complete browser. A browser also provides the **DOM**, **Web APIs**, rendering, networking and other capabilities. Node.js uses V8 together with its own runtime APIs.

3. **What is an AST?**

   An **Abstract Syntax Tree (AST)** is a tree-shaped representation of a program's syntax produced during **parsing**. The engine can use this structured representation in later compilation and execution stages.

4. **What is the difference between undefined and null?**

   **undefined** commonly means a value has not been assigned or supplied. **null** is an intentional assignment representing the absence of a value. A declared but uninitialized `let` or `var` binding reads as `undefined`; an undeclared identifier instead causes a `ReferenceError`.

5. **What is the difference between var, let and const?**

   **var** is function-scoped and is initialized to `undefined` during its declaration setup. **let** and **const** are **block-scoped** and remain in the **TDZ** until initialized. A `let` binding can be reassigned; a `const` binding cannot.

6. **Why does typeof null return "object"?**

   It is a historical JavaScript behaviour retained for **backward compatibility**. It does not mean that `null` is an ordinary object; `null` is a primitive value.

7. **How do you check whether a value is an array?**

   Use **`Array.isArray(value)`**. The `typeof` operator is insufficient because `typeof []` returns `"object"`.

   ```js
   Array.isArray([]); // true
   Array.isArray({}); // false
   ```

8. **What happens when a function has no explicit return?**

   JavaScript implicitly returns **`undefined`** when the function completes without executing a `return` statement.

9. **What is the difference between a function reference and a function call?**

   `foo` refers to the function object; it does not invoke it. `foo()` invokes the function and evaluates to its return value. The invocation expression is a **call site**.

10. **What are first-class and higher-order functions?**

    JavaScript functions are **first-class values**: they can be assigned to variables, passed as arguments and returned from other functions. A **higher-order function** accepts a function or returns a function.

11. **How does an arrow function return a value?**

    A concise expression body returns its expression implicitly, such as `value => value * 2`. A block body uses braces and needs an explicit `return`; otherwise it returns `undefined`.


9. **What is the output of this code, and why does it work with `const`?**

   ```js
   const arr = [10, 20, 30];
   console.log(arr[1] = 99);
   ```

   **Output:**
   ```text
   99
   ```

   **Explanation:** `const` prevents **reassignment of the binding**, not **mutation of the array**. The element at index `1` is updated to `99`. An **assignment expression evaluates to the assigned value**, so `console.log()` prints `99`.

### Intermediate

1. **Explain parsing, AST generation and execution at a high level.**

   The engine first performs **parsing** to understand the source and build an **AST**. The engine then transforms the program into an executable internal representation, such as bytecode, and executes it. Runtime profiling may lead to **JIT optimization** of frequently executed code.

2. **Is JavaScript interpreted or compiled?**

   Modern JavaScript engines use a **combination of interpretation and compilation**. V8's current tiered pipeline includes **Ignition** (bytecode interpreter), **Sparkplug** (baseline compiler), **Maglev** (mid-tier optimizing compiler) and **TurboFan** (top-tier optimizing compiler). Not every function must pass through every tier. Therefore, calling JavaScript purely interpreted or purely compiled is an oversimplification.

3. **Explain hot code and JIT optimization.**

   **Hot code** is code that executes frequently. A **Just-In-Time (JIT) compiler** can optimize such code using runtime observations, such as the types of values passed to a function, to produce a faster specialized execution path.

4. **What is deoptimization? Give an example involving the + operator.**

   **Deoptimization** occurs when an optimized execution path can no longer rely on an assumption it made. For example, if `add(a, b)` is repeatedly called with numbers, the engine may optimize for numeric addition. Passing strings later can invalidate that assumption because `+` also supports **string concatenation**, so the engine may fall back to a more general path.

5. **Explain declaration versus assignment.**

   A **declaration** introduces a variable name into its scope. An **assignment** stores or changes the value associated with that variable.

   ```js
   let score;       // declaration
   score = 100;     // assignment
   ```

6. **Explain hoisting without saying code is literally moved.**

   **Hoisting** describes how declarations are processed during the creation/setup of an execution environment. A `var` binding is initialized to `undefined`, and function declarations are available during setup. The source code is not physically moved.

7. **What is the temporal dead zone (TDZ)?**

   The **TDZ** is the period from entering a scope until a `let` or `const` declaration is evaluated and initialized. Accessing the binding during this period throws a **ReferenceError**.

8. **Explain first-class functions, higher-order functions and callbacks.**

   **First-class functions** means functions can be assigned to variables, passed as arguments and returned from other functions. A **higher-order function** accepts a function or returns one. A **callback** is the function passed to another function for it to invoke.

9. **What is the difference between foo and foo()?**

   **`foo`** is a reference to the function itself. **`foo()`** invokes the function and evaluates to its return value.

10. **Explain default and implicit this binding.**

    **Default binding** applies when a regular function is called without an explicit receiver. In a non-strict script, `this` refers to the global object; in strict mode, it is `undefined`. **Implicit binding** applies when a function is called as an object method, such as `person.sayName()`; the receiver object (`person`) becomes `this`.

11. **What is the difference between call, apply and bind?**

    `call()` and `apply()` invoke the function immediately with a chosen `this`. `call()` accepts arguments individually; `apply()` accepts an array or array-like collection. `bind()` returns a new function with the chosen `this` and does not invoke it immediately.

12. **What happens when a method is detached from its object?**

    A method reference does not permanently retain its original receiver. If `const fn = person.method` is followed by `fn()`, it is a standalone call, so the original `person` is not automatically used as `this`. Use `bind()` when the callback must retain that context.

13. **What does the new keyword do?**

    It creates a new object, links it to the constructor's prototype, invokes the constructor with the new object as `this`, and returns the new object unless the constructor explicitly returns another object.

14. **What is lexical scope?**

    Scope is determined by where code is written. Inner code can access variables in its enclosing scopes, but outer code cannot access variables declared only inside an inner scope. `var` is function-scoped; `let` and `const` are block-scoped.

15. **What is the difference between a missing variable and an undefined variable?**

    An existing binding whose value is `undefined` can be read and returns `undefined`. If no accessible binding exists, reading that name throws a `ReferenceError`.

16. **Does setTimeout execute exactly after the specified delay?**

    No. The delay is a minimum wait before the callback becomes eligible to run. The callback must wait until the current synchronous work finishes and the event loop can process it.

17. **What is the difference between concurrency and parallelism?**

    **Concurrency** is overlapping progress of multiple tasks, which may be interleaved on one core. **Parallelism** means tasks execute simultaneously, typically on multiple cores.

18. **Does asynchronous I/O mean JavaScript is running in parallel?**

    No. Asynchronous I/O lets the JavaScript thread do other work while an operation is pending. The JavaScript code on a single main thread still executes one piece at a time unless parallel execution mechanisms are used.

### Scope and event-loop interview questions

1. **What are the three main types of scope in JavaScript?**

   **Global scope** makes bindings available to the global script environment; **function scope** limits a `var` declared inside a function to that function; **block scope** limits `let` and `const` to the enclosing block.

2. **Why does reading a `var` before its assignment return undefined, while reading a `let` before initialization throws?**

   During environment setup, a `var` binding is initialized to `undefined`. A `let` binding remains uninitialized in the **temporal dead zone (TDZ)** until execution reaches its declaration, so an earlier read throws a `ReferenceError`.

3. **What happens when a function assigns to a variable without declaring it locally?**

   JavaScript resolves the name through the lexical scope chain. If an outer binding exists, the assignment updates it. If no binding exists, strict mode throws a `ReferenceError`; non-strict classic scripts can create an accidental global, which should be avoided.

4. **Why can a timer run later than its specified delay?**

   The delay is a minimum wait before the callback becomes eligible. The callback still needs the current synchronous JavaScript task to finish and the event loop to process the timer task.

5. **What happens when a 1-second timer is scheduled before a 3-second busy loop?**

   The timer becomes eligible after roughly 1 second, but the busy loop occupies the JavaScript thread for roughly 3 seconds. The loop finishes first, and only then can the timer callback run.

### Event loop, callbacks and Promise interview questions

1. **What happens when the call stack is not empty?**

   The current synchronous JavaScript task continues. Timer and event callbacks cannot interrupt it. Once the task finishes, the runtime reaches a microtask checkpoint before selecting the next task.

2. **What is the execution order between microtasks and tasks?**

   After the current synchronous task finishes, pending microtasks are drained. The event loop then selects the next eligible task, such as a timer callback. "Microtasks have higher priority" is a useful shorthand, but browsers have multiple task sources and scheduling rules.

3. **What is inversion of control in callback-based code?**

   The caller passes a callback to another function, and the receiving function decides when to invoke it. This makes the caller's follow-up logic dependent on the callback contract.

4. **What is a Promise?**

   A Promise is an object representing the eventual fulfillment or rejection of an asynchronous operation. It begins pending and eventually becomes fulfilled or rejected.

5. **How does error propagation work in a Promise chain?**

   Each `.then()` returns a new Promise. If a handler throws or returns a rejected Promise, the next fulfillment handler is skipped and the rejection moves downstream until a rejection handler handles it.

6. **What is the difference between the second argument of then() and catch()?**

   `.then(success, failure)` handles rejection of the Promise it is attached to. It does not catch an error thrown inside that same `success` handler. A downstream `.catch()` can catch that error.

7. **What does returning an Error object from an async catch block do?**

   It handles the rejection and fulfills the async function's returned Promise with the Error object as its value. To preserve the rejected state and let the caller handle it, rethrow with `throw error`.

8. **What is the difference between return bar and return bar() in a closure example?**

   `return bar` returns the nested function reference so it can run later. `return bar()` invokes the nested function immediately and returns its result.

### More asynchronous and scope questions

19. **What are the three states of a Promise?**

    A Promise can be **pending** while the operation is incomplete, **fulfilled** when it succeeds, or **rejected** when it fails.

20. **What does fetch() return, and what does the first then() receive?**

    `fetch()` immediately returns a Promise. When it fulfills, the first `.then()` receives a **Response object**. Calling `response.json()` returns another Promise for the parsed response body.

21. **Does fetch() reject when the server responds with 404?**

    Not normally. A 404 is an HTTP response, so the fetch Promise usually fulfills with a Response. Check `response.ok` or `response.status` and throw an error when the application needs non-2xx statuses to enter its error path.

22. **What is the difference between the second callback of then() and catch()?**

    The second callback of `.then(success, failure)` handles rejection of the Promise that `.then()` is attached to. It does not handle an error thrown inside that same `success` callback. That thrown error rejects the Promise returned by `.then()` and can be caught farther downstream.

23. **What happens after a catch() handles a rejection?**

    If the catch handler completes normally, the chain becomes fulfilled again and later `.then()` handlers can run. If the handler returns no value, the next handler receives `undefined`. If it throws or returns a rejected Promise, the chain remains rejected.

24. **Does await block the JavaScript thread?**

    No. It suspends the continuation of the current async function until the awaited Promise settles. Other eligible JavaScript work can continue.

25. **What is a closure, and why can it access a variable after an outer function returns?**

    A closure is a function together with access to its lexical environment. The outer function's call frame can leave the call stack, but the referenced lexical binding remains available while the closure keeps it reachable.

26. **How do the call stack and lexical environment differ?**

    The call stack tracks active function calls. Lexical environments hold variable bindings and links to outer environments for name lookup. A closure can keep an environment reachable after the corresponding function call has returned.

27. **How do let, const and var differ in block scope?**

    `let` and `const` are block-scoped and cannot be accessed outside the block in which they are declared. `var` is function-scoped, so an inner block does not limit its visibility.

### Language, arrays, objects and browser interview questions

1. **What is the difference between ECMAScript and JavaScript?**

   ECMAScript is the standard defining core language syntax and behaviour. JavaScript is the best-known implementation of that standard and also runs in host environments that expose APIs such as the browser DOM.

2. **What is the difference between Babel and Webpack?**

   Babel transforms JavaScript source based on configured language targets and plugins. Webpack builds a dependency graph and bundles modules and assets. They can be used together but perform different tasks.

3. **What is implicit type coercion?**

   It is automatic conversion performed by JavaScript during an operation. For example, `"5" + 2` produces the string `"52"`, while `"5" - 2` produces the number `3`.

4. **What is the difference between slice() and splice()?**

   `slice()` returns a shallow copy of the selected range without mutating the source array. `splice()` mutates the source array by removing, inserting or replacing elements and returns the removed elements.

5. **What is the difference between map() and forEach()?**

   `map()` returns a new array containing the callback results. `forEach()` runs a callback for each present element and returns `undefined`; it is typically used for side effects.

6. **What is the difference between for...in and for...of?**

   `for...in` iterates enumerable property keys. `for...of` iterates values supplied by an object's iterator. Use `for...of` for array values and `for...in` cautiously for object keys.

7. **Is JavaScript pass-by-reference?**

   JavaScript passes arguments by value. When the value is an object reference, the function receives a copy of that reference, so it can mutate the same object. Reassigning the local parameter does not reassign the caller's variable.

8. **What makes a function pure?**

   A pure function returns the same output for the same inputs and has no observable side effects. It does not mutate external state or its input objects.

9. **What is the difference between rest and spread syntax?**

   Rest collects remaining arguments into an array, while spread expands iterable values or object properties in a supported context. Array/object spread is shallow.

10. **What is the difference between event capturing and bubbling?**

    Capturing travels from the outer ancestors toward the target. Bubbling travels from the target back through ancestors for events that bubble. The target phase occurs between them.

11. **What is the difference between stopPropagation() and preventDefault()?**

    `stopPropagation()` stops further event propagation. `preventDefault()` prevents a cancelable browser default action, such as following a link; it does not stop propagation.

12. **When would you use Promise.allSettled() instead of Promise.all()?**

    Use `Promise.allSettled()` when every operation's outcome is needed, even if some fail. `Promise.all()` rejects when any input rejects and is appropriate when every result is required for success.

### Browser DOM and language questions

1. **What is the DOM?**

   The **Document Object Model** is a tree representation of an HTML document exposed through browser APIs. JavaScript can select, create, update and remove nodes, and register event listeners.

2. **What is the difference between event.target and a listener attached to a parent?**

   event.target identifies the element where the event originated. Because events can bubble, a parent listener can receive that event and inspect the target to determine which descendant was clicked. This is the basis of **event delegation**.

3. **What is the difference between preventDefault() and stopPropagation()?**

   preventDefault() prevents a cancelable browser default action, such as a link navigation or form submission. stopPropagation() stops the event from continuing through the capture/bubble path. They solve different problems.

4. **Why does obj.someprop.x throw when someprop is missing?**

   Reading a missing property returns undefined. The next property access attempts to read x from undefined, which throws a **TypeError**. Use obj.someprop?.x when that intermediate property is optional.

5. **What is the difference between a live HTMLCollection and a static NodeList?**

   getElementsByClassName() returns a live HTMLCollection that reflects later DOM changes. querySelectorAll() returns a static NodeList that does not automatically refresh.

6. **How do class inheritance and method overriding work?**

   A derived class uses extends to inherit from a base class. Its constructor calls super(...args) before accessing this. It can override an inherited method by defining a method with the same name; super.methodName() can call the base implementation.

### Daily practice questions

Use this section for quick output prediction and interview recall. Questions are grouped by topic so related concepts stay together.

#### 1. Closures

**Q1. What is a practical use case for closures?**

**Answer:** Keeping state, such as a counter, private from global scope while allowing selected functions to access and update it.

**Q2. What is the primary benefit of closures?**

**Answer:** They support function factories and encapsulation by retaining access to private variables and functions.

**Q3. What is the output?**

```js
function outerFunc() {
  let count = 0;

  return function () {
    return ++count;
  };
}

const myCounter = outerFunc();
myCounter();
myCounter();
console.log(myCounter());
```

**Answer:** `3`.

**Explanation:** The returned function retains access to the same `count` binding. The three calls increment it to 3.

**Q4. What is the output?**

```js
function buildCounter(start) {
  let count = start;

  return function () {
    return count++;
  };
}

const counter1 = buildCounter(5);
const counter2 = buildCounter(5);

console.log(counter1());
console.log(counter1());
console.log(counter2());
```

**Answer:** `5, 6, 5`.

**Explanation:** Each factory call creates an independent lexical environment. Post-increment returns the old value before incrementing.

**Q5. What is the output?**

```js
function outer() {
  var count = 0;

  return function inner() {
    count++;
    console.log(count);

    if (count === 3) return;
    inner();
  };
}

const nestedFunction = outer();
nestedFunction();
```

**Answer:**
```text
1
2
3
```

**Explanation:** Recursive calls share the same closed-over `count` binding from the one call to `outer()`.

#### 2. Prototypes and inheritance

**Q6. Where is the `greet` method defined?**

```js
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function () {
  return `Hello, my name is ${this.name}`;
};

const john = new Person("John");
```

**Answer:** `Person.prototype`. The instance `john` accesses the method through the prototype chain; it does not own the method itself.

**Q7. What is the output?**

```js
function A() {
  this.value = 42;
}

A.prototype.show = function () {
  return this.value;
};

function B() {
  A.call(this);
}

B.prototype = Object.create(A.prototype);
B.prototype.constructor = B;

const b = new B();
console.log(b.show());
```

**Answer:** `42`.

**Explanation:** `A.call(this)` initializes the child instance. `Object.create(A.prototype)` connects the prototype chain so `b` can find `show()`.

**Q8. Which statement about prototype inheritance is true?**

**Answer:** Objects can inherit properties and methods directly from other objects through the prototype chain.

**Q9. What does this return?**

```js
function protoChain(obj) {
  const chain = [];

  while ((obj = Object.getPrototypeOf(obj))) {
    chain.push(obj);
  }

  return chain;
}

console.log(protoChain([]));
```

**Answer:** `[Array.prototype, Object.prototype]`.

**Explanation:** The starting array's prototype is `Array.prototype`, followed by `Object.prototype`. The next prototype is `null`, which ends the loop. The array instance itself is not included.

**Q10. What is the output?**

```js
function Parent() {
  this.value = 1;
}

Parent.prototype.increment = function () {
  this.value++;
};

function Child() {
  Parent.call(this);
}

Child.prototype = Object.create(Parent.prototype);
Child.prototype.constructor = Child;

const child = new Child();
child.increment();

console.log(child.value);
```

**Answer:** `2`.

**Explanation:** The parent constructor initializes `value` to 1. The inherited method runs with `child` as `this` and increments it.

#### 3. Scope and hoisting

**Q11. What is the value of `y`?**

```js
function outer() {
  var x = 10;

  function inner() {
    var y = x + 5;
  }
}
```

**Answer:** As written, neither function is called, so `y` is never assigned at runtime. If `outer()` called `inner()` from inside its body, `y` would be `15` during that inner call. It is not accessible outside `inner()`.

**Explanation:** `var` is function-scoped. The inner function can read `x` from its outer lexical scope, but `y` belongs only to `inner()`.

**Q12. What is the output?**

```js
function test() {
  var foo = 33;

  if (true) {
    let foo = 50;
    console.log(foo);
  }

  console.log(foo);
}

test();
```

**Answer:** `50, 33`.

**Explanation:** The inner `let` creates a block-scoped binding that shadows the function-scoped `var` inside the block.

**Q13. What is the output?**

```js
for (var i = 0; i < 3; i++) {
  setTimeout(function () {
    console.log(i);
  }, 1000);
}
```

**Answer:** `3, 3, 3` (after the callbacks become runnable).

**Explanation:** All three callbacks close over the same function-scoped `var i` binding. The loop finishes with `i === 3` before the timer callbacks run.

**Modern fix:**

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}

// 0
// 1
// 2
```

`let` provides a distinct per-iteration binding.

#### 4. Arrays and array methods

**Q14. Which method creates a new array containing squared values?**

```js
const numbers = [1, 2, 3, 4, 5];

const squared = numbers.map(num => num * num);
console.log(squared); // [1, 4, 9, 16, 25]
```

**Answer:** `map()`.

**Explanation:** `map()` calls the callback for each present element and returns a new array of callback results. It does not mutate the original array by itself.

**Q15. What is the output?**

```js
const arr = [1, 2, 3, 4, 5];
arr.length = 3;
console.log(arr);
```

**Answer:** `[1, 2, 3]`.

**Explanation:** Reducing an array's `length` truncates elements at indexes greater than or equal to the new length.

**Q16. What is the output?**

```js
const arr = [1, 2, 3, 4];
arr[10] = 5;

console.log(arr.length);
```

**Answer:** `11`.

**Explanation:** The highest index is 10, so `length` becomes 10 + 1. Indexes 4 through 9 are empty slots (holes), not explicitly stored `undefined` values.

**Q17. What is the resulting array?**

```js
const obj = { 1: "a", 2: "b", 3: "c" };

const arr = Object.keys(obj)
  .map(key => Number(key))
  .reverse();

console.log(arr);
```

**Answer:** `[3, 2, 1]`.

**Explanation:** `Object.keys()` returns the keys as strings. `map(Number)` converts them to numbers, and `reverse()` reverses the array in place.

#### 5. Objects and references

**Q18. What is the output?**

```js
const x = { foo: "bar" };
const y = Object.assign({}, x);

y.foo = "baz";

console.log(x.foo);
```

**Answer:** `"bar"`.

**Explanation:** `Object.assign({}, x)` creates a new top-level object. The `foo` property contains a primitive string, so updating it on the copy does not change the original. Nested object values would still be shared because the copy is shallow.

**Q19. What is the output?**

```js
let a = { x: 1 };
let b = a;

a.x = 2;
b = { x: 3 };

console.log(a.x);
```

**Answer:** `2`.

**Explanation:** Initially, `a` and `b` reference the same object. Reassigning `b` to a new object does not change the object still referenced by `a`.

**Q20. How do you preserve previous and current states of nested objects without modifying the original?**

**Answer:** Use a deep clone such as `structuredClone()` for supported values. `JSON.parse(JSON.stringify(value))` is an option only for JSON-compatible data.

**Explanation:** Shallow copies such as object spread and `Object.assign()` leave nested object references shared. JSON cloning has limitations: it does not preserve values such as `undefined`, functions, symbols, `Map` or `Set`; it converts dates to strings and cannot handle circular references or `BigInt`. `structuredClone()` supports more built-in data types, but cannot clone every JavaScript value (for example, functions).

#### 6. JavaScript types and operators

**Q21. What is the output?**

```js
function MyClass() {}

const instance = new MyClass();

console.log(typeof instance);
console.log(instance instanceof MyClass);
```

**Answer:**
```text
object
true
```

**Explanation:** Instances created with `new` are objects. `instanceof` checks whether `MyClass.prototype` appears in the instance's prototype chain.

**Q22. What is the result?**

```js
let x;
x = (y = 3) && (z = 4);
```

**Answer:** In a non-strict classic script: `x = 4`, `y = 3`, `z = 4`.

**Explanation:** Assignment expressions evaluate to the assigned value. Since `3` is truthy, `&&` evaluates the second assignment and returns `4`, which is assigned to `x`.

**Strict-mode caveat:** In strict mode (including ES modules), assigning to undeclared `y` throws a `ReferenceError`. Evaluation stops there; `z` and `x` are not assigned by this statement.

**Q23. What happens here?**

```js
function sample(a, b) {
  arguments[1] = 5;
  console.log(b);
}

sample(1, 2);
```

**Answer:** `5` in non-strict mode for this ordinary function with a simple parameter list.

**Explanation:** In this specific case, the indexed `arguments` entry and named parameter `b` are mapped to each other. This mapping does not apply in strict mode or to functions with non-simple parameter lists (default, rest or destructured parameters). Arrow functions do not have their own `arguments` object.

### Advanced runtime and browser-performance questions

1. **What is strict mode in JavaScript?**

   Strict mode enables stricter language semantics and catches certain mistakes that might otherwise be silent. For example, assigning to an undeclared identifier throws a **ReferenceError**. ES modules and class bodies are strict automatically.

2. **What is a polyfill, and how should you install one?**

   A **polyfill** is a fallback implementation for an API missing in a target runtime. Use **feature detection** to check whether the method exists first. If prototype extension is necessary, define the property carefully and avoid making it enumerable.

3. **What is the difference between debouncing and throttling?**

   **Debouncing** runs a function after calls have stopped for a configured quiet interval. **Throttling** limits how often it can run during continuous activity. Debounce is useful for search-as-you-type; throttle is useful for scroll and resize updates.

### Advanced

1. **Why can an engine's optimized assumptions become invalid at runtime?**

   An optimizing compiler may specialize code based on observed **types**, object shapes or other runtime behaviour. If later calls violate those assumptions, the optimized path may no longer be safe or correct. The engine uses **guards** and can **deoptimize** to a more general execution path.

2. **How can different argument types affect optimization of an add(a, b) function?**

   If the engine observes only numbers, it may optimize `a + b` for **numeric addition**. If a later call passes strings, the operator must support **string concatenation** instead. The changed input types can invalidate the numeric specialization and trigger **deoptimization**.

3. **Explain the relationship between execution contexts and the call stack.**

   Each function invocation creates a **function execution context**, which is pushed onto the **call stack**. When the function returns, its context is popped and execution resumes in the caller's context. The global execution context is the base context for the script.

4. **Why is the stack/heap distinction a conceptual memory model rather than a strict JavaScript language guarantee?**

   The **ECMAScript specification** defines language behaviour, not a mandatory physical memory layout for every value. Stack and heap are useful implementation concepts, but engines may represent, allocate or optimize values differently. We should explain their roles without claiming every primitive must be on the stack and every object must be on the heap.

### Architectural

No architecture-specific JavaScript design questions have been covered in the recorded sessions yet. This section will be expanded when those topics are studied.

### Performance-related

1. **What is hot code?**

   **Hot code** is a function or code path that executes frequently. Engines monitor runtime behaviour and may optimize these paths to improve execution speed.

2. **Why do engines optimize frequently executed code?**

   Optimizing frequently executed code can provide a larger performance benefit because the faster path is reused many times. A JIT compiler can use **runtime profiling** and observed types to generate specialized machine code.

3. **What can trigger deoptimization in the add(a, b) example?**

   If the engine optimized `add(a, b)` based on repeated numeric inputs, passing a string can invalidate the **type assumption**. Since `+` can mean addition or concatenation, the engine may **deoptimize** and use a general path.

4. **What is the difference between a stack overflow caused by recursion and a long-running loop?**

   Deep or unbounded **recursion** repeatedly creates function calls and grows the **call stack**, which can cause a stack overflow. A long-running `while` loop generally keeps executing in the same call context, so it can consume CPU time without necessarily growing the call stack.



## Study and Interview Preparation

- Use **JavaScript.info** to study one focused topic at a time.
- Practise DOM traversal, selectors, event capturing/bubbling, propagation and event delegation.
- Recreate examples and trace unfamiliar code instead of only reading answers.
- Choose practice based on the target role: frontend, backend or full-stack.
- Product-company interviews may emphasize **DSA**; some remote-role interviews may focus more on project decisions, implementation and trade-offs.
- Use AI to clarify concepts, then practise explaining them independently.


## Function Context and Event Loop — Quick Revision

- **call()**: invokes now; arguments are comma-separated; sets `this`.
- **apply()**: invokes now; arguments are passed as an array/array-like value; sets `this`.
- **bind()**: does not invoke now; returns a new function with bound `this` and optional preset arguments.
- **Arrow function caveat**: call/apply/bind cannot override an arrow function's lexical `this`.
- **Microtasks**: Promise handlers and `queueMicrotask()`; drained after current synchronous work and before the next task.
- **Tasks/macrotasks**: timers such as `setTimeout()` and `setInterval()`, plus events; run after microtasks are drained.
- **process.nextTick()**: Node.js queue processed before the event loop proceeds to its next phase; can starve I/O if abused.
- **setImmediate()**: Node.js callback in the check phase, after poll.
- **Typical Node order**: synchronous code → `process.nextTick()` → `setImmediate()` (for the simple example scheduled from the main module).


## Console and Page Output — Quick Revision

- `console.log()`, `console.error()`, `console.warn()`, `console.info()` and `console.table()` are debugging/logging methods.
- `textContent` inserts plain text; it does not parse HTML.
- `innerHTML` parses markup; do not insert untrusted strings because of XSS risk.
- `document.write()` writes to the document stream and can replace the loaded page; avoid it in modern application code.
