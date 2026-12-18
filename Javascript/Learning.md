# JavaScript Learning Handbook

Topic-wise notes for JavaScript interview preparation. Concepts, examples and diagrams are grouped for quick reading.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [JavaScript Foundations](#javascript-foundations) | Engines, parsing, AST, JIT, hot code, optimization, variables, data types, arrays, objects, stack and heap. |
| [Execution and Functions](#execution-and-functions) | `typeof`, `Array.isArray()`, execution contexts, call stack, browser event loop, task and microtask queues, hoisting, TDZ, functions and `this` binding. |

---

## JavaScript Foundations

### Runtime

#### JavaScript engines

A JavaScript engine processes and executes JavaScript code. An engine is not the whole browser.

| Engine | Common environment |
|---|---|
| V8 | Chrome and Node.js |
| SpiderMonkey | Firefox |

#### Parsing, AST and execution flow

Parsing analyzes source code and creates an **Abstract Syntax Tree (AST)**. An AST represents a program's structure as a hierarchy of nodes.

```mermaid
flowchart TD
    A["JavaScript source"] --> B["Parsing"]
    B --> C["AST"]
    C --> D["Bytecode / internal representation"]
    D --> E["Execution"]
    E --> F["Runtime optimization when appropriate"]
```

Parsing and execution are distinct stages; the engine does not simply execute each line as it parses it.

#### Interpretation, JIT compilation and optimization

Modern JavaScript engines combine interpretation and compilation techniques. JavaScript is not accurately described as only interpreted or only compiled.

In V8, **Ignition** is the interpreter and **TurboFan** is the optimizing compiler.

**Hot code** is code that executes frequently. Engines can observe runtime behaviour and optimize frequently executed paths.

```js
function add(a, b) {
  return a + b;
}

add(1, 2);
add(3, 4);
add("hello", "hello");
```

The `+` operator can perform numeric addition or string concatenation. An optimized path based on numeric inputs may become unsuitable when a string is passed.

**Deoptimization** means abandoning a specialized optimized execution path when an assumption is no longer valid and returning to a more general path. It is not the same as caching a function result.

```mermaid
flowchart TD
    A["Function executes"] --> B["Engine observes behaviour"]
    B --> C{"Frequently executed?"}
    C -- No --> D["Continue normal execution"]
    C -- Yes --> E["Optimize using observed patterns"]
    E --> F{"Assumptions still valid?"}
    F -- Yes --> G["Use optimized path"]
    F -- No --> H["Deoptimize to general path"]
```

### Language Basics

#### Variables, declarations and assignment

A **declaration** introduces a name. An **assignment** gives that name a value.

- `var` is function-scoped (or global-scoped when declared at the top level of a script).
- `let` is block-scoped and can be reassigned.
- `const` is block-scoped, must be initialized when declared, and its binding cannot be reassigned.

```js
let age = 35;
age = 36;

const greeting = "Hello";
// greeting = "Hi"; // TypeError: cannot reassign a const binding

var city = "Hyderabad";
```

With `const`, an object or array binding cannot be reassigned, but its contents can still be mutated unless separately protected.

#### JavaScript data types

JavaScript is **dynamically typed**: types belong to values, and a variable can hold values of different types over time.

The seven primitive types are:

- String
- Number
- Boolean
- Undefined
- Null
- BigInt
- Symbol

Objects are non-primitive values. Ordinary objects, arrays and functions are examples of object values.

```js
let value = 10;
value = "JavaScript";

const person = { name: "Fayaz", age: 36 };
const fruits = ["apple", "banana", "mango"];
const mixed = [1, "hello", true];

let notAssigned;
const emptyValue = null;
```

`undefined` commonly means a value has not been assigned or supplied. `null` represents an intentional absence of value.

#### Arrays and objects

Arrays are ordered collections and can contain mixed types. In application code, consistent element types usually make data easier to reason about. TypeScript can enforce element types.

Objects store data in properties, usually as key-value pairs.

```js
const person = {
  name: "Fayaz",
  age: 36
};

const fruits = ["apple", "banana", "mango"];
const mixed = [1, "hello", true];
```

### Memory and Scope

#### Memory: stack and heap

The stack and heap are useful **conceptual models** for understanding memory.

- The **call stack** tracks active function calls and execution contexts.
- The **heap** is commonly used for dynamically allocated data such as objects.
- Do not assume that every primitive is physically stored on the stack and every object is always physically stored on the heap. The JavaScript language specification does not prescribe that simple physical layout.

```mermaid
flowchart LR
    subgraph S["Call stack (conceptual)"]
      A["Global context"]
      B["Function context"]
      A --> B
    end
    subgraph H["Heap (conceptual)"]
      C["Object: person"]
      D["Array: fruits"]
    end
    B -. "references" .-> C
    B -. "references" .-> D
```

A stack overflow is commonly associated with excessive or unbounded function recursion. A normal `while` loop by itself does not necessarily cause a stack overflow. The memory heap is also different from a heap data structure.

## Execution and Functions

### Type checks

The `typeof` operator returns the type of a value. Remember these behaviours:

```js
typeof "hello";   // "string"
typeof 42;        // "number"
typeof true;      // "boolean"
typeof undefined; // "undefined"
typeof null;      // "object" (historical JavaScript quirk)
typeof [];        // "object"
```

Use `Array.isArray(value)` to check whether a value is an array:

```js
Array.isArray([]);  // true
Array.isArray({});  // false
```

### Execution contexts and call stack

An **execution context** is the environment in which JavaScript code is evaluated.

Commonly discussed contexts:

- **Global execution context** for top-level code.
- **Function execution context** created when a function is called.

A function call adds an execution context to the call stack. When the function returns, that context is removed. The global environment remains available after top-level code finishes.

```mermaid
flowchart TD
    A["Global context"] --> B["Call function A"]
    B --> C["Function A context pushed"]
    C --> D["Call function B"]
    D --> E["Function B context pushed"]
    E --> F["Function B returns / popped"]
    F --> G["Function A continues"]
    G --> H["Function A returns / popped"]
    H --> I["Global context remains"]
```

### Browser event loop and queues

This diagram is a **simplified model of the browser JavaScript event loop**. It shows how the call stack, browser Web APIs, Promise jobs and callback tasks work together.

![Simplified browser JavaScript event loop showing the call stack, Web APIs, Promise microtask queue and callback task queue](images/browser-event-loop.webp)

How to read the diagram:
1. Synchronous JavaScript runs on the **call stack**.
2. Browser features such as timers, DOM events and `fetch` provide APIs that can complete work outside the current JavaScript call.
3. Promise handlers are scheduled as **microtasks**. They are commonly taught as having priority over the next task.
4. Timer callbacks and event handlers are scheduled as **tasks** (often called macrotasks in teaching material).
5. The event loop coordinates when queued JavaScript work can run after the current execution finishes.

**Terminology note:** The diagram calls the Promise queue a "Priority Queue"; the more precise browser term is the **microtask queue**. The "Callback Queue" is a simplified label for tasks. Browsers have multiple task queues and scheduling rules, so this picture is a learning aid rather than a complete specification of browser scheduling.

### Hoisting and temporal dead zone

Hoisting describes how declarations are handled during environment setup. It does **not** mean source code is literally moved to the top.

- A `var` binding is initialized to `undefined` during setup. Its assignment happens when execution reaches the assignment.
- Function declarations are available during setup.
- `let` and `const` bindings exist but remain uninitialized until execution reaches their declarations. Accessing them earlier throws a `ReferenceError`; this period is the **temporal dead zone (TDZ)**.

```js
console.log(count); // undefined
var count = 10;

sayHello(); // works
function sayHello() {
  console.log("Hello");
}

// console.log(score); // ReferenceError: TDZ
let score = 100;
```

```mermaid
flowchart TD
    A["Environment setup"] --> B["var binding initialized to undefined"]
    A --> C["Function declaration available"]
    A --> D["let / const binding uninitialized"]
    D --> E["TDZ"]
    E --> F["Declaration is evaluated"]
    F --> G["Binding becomes initialized"]
```

### Functions

#### Functions, return values and callbacks

A function that reaches its end without an explicit `return` returns `undefined`.

`console.log()` produces a side effect (console output); it is not the function's return value.

```js
function showMessage() {
  console.log("Hello");
}

const result = showMessage(); // logs Hello
console.log(result);          // undefined

function add(a, b) {
  return a + b;
}

const total = add(2, 3); // 5
```

**First-class functions:** functions can be assigned to variables, passed as arguments and returned from other functions.

- `foo` refers to the function.
- `foo()` invokes the function.

A **higher-order function** accepts a function as an argument or returns a function. A **callback** is a function passed to another function to be called by it.

```js
function greet(name) {
  console.log("Hello " + name);
}

function processUser(callback) {
  callback("Fayaz");
}

processUser(greet);
```

#### The `this` keyword and binding

A **call site** is the place where a function is invoked. For regular functions, the value of `this` is determined by how the function is called, not simply where it is defined.

Binding rules introduced:

1. **Default binding:** a plain function call. In a non-strict script, `this` is the global object; in strict mode, it is `undefined`.
2. **Implicit binding:** the object immediately to the left of the dot at the call site becomes `this`.
3. **Explicit binding:** introduced, but details were not completed in the recorded session.
4. **New binding:** introduced, but details were not completed in the recorded session.

```js
function showThis() {
  console.log(this);
}

// Default binding
showThis();

const person = {
  name: "Fayaz",
  sayName: function () {
    console.log(this.name);
  }
};

// Implicit binding: person is the receiver
person.sayName();
```

