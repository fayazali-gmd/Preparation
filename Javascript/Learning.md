# JavaScript Learning Handbook

Topic-wise notes for JavaScript interview preparation. Concepts, examples and diagrams are grouped for quick reading.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [JavaScript Foundations](#javascript-foundations) | Engines, parsing, AST, JIT, hot code, optimization, variables, data types, arrays, objects, stack and heap. |
| [Execution and Functions](#execution-and-functions) | `typeof`, execution contexts, lexical scope, closures, hoisting, TDZ, `var`/`let`/`const`, functions, `this` binding, constructors, classes, event loop, callbacks, Promises, `fetch()`, `async`/`await`, concurrency and parallelism. |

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

A **variable** is a named binding used to access a value. A **declaration** introduces the name; an **assignment** gives the name a value. Declaration and assignment can happen in one statement or separately.

- `var` is function-scoped (or global-scoped when declared at the top level of a script). It can be reassigned and redeclared within the same scope.
- `let` is block-scoped. It can be reassigned, but cannot be redeclared in the same scope.
- `const` is block-scoped, must be initialized when declared, and its binding cannot be reassigned.

**Declaration and later assignment:**

```js
let name;           // Declaration
name = "John";      // Assignment

console.log(name);  // John
```

**Reassignment with `let`:**

```js
let nameOfUnicorn = "Sparkle";
console.log(nameOfUnicorn); // Sparkle

nameOfUnicorn = "Rainbow";
console.log(nameOfUnicorn); // Rainbow
```

**Declaration with `var`:**

```js
var a = 10;
console.log(a); // 10

a = 20;         // Reassignment is allowed
console.log(a); // 20
```

**Constant binding with `const`:**

```js
const greeting = "Hello";
console.log(greeting); // Hello

// greeting = "Hi"; // TypeError: Assignment to constant variable
```

A `const` declaration must receive an initial value. Unlike `let`, this is invalid:

```js
// const greeting; // SyntaxError: const declarations must be initialized
```

With `const`, an object or array binding cannot be reassigned, but its contents can still be mutated unless separately protected. `const` makes the binding non-reassignable; it does not automatically make the referenced object immutable.

#### JavaScript data types

JavaScript is **dynamically typed**: types belong to values, and a variable can hold values of different types over time. A variable is not permanently restricted to the type of the value it first receives.

The seven **primitive types** are:

| Primitive type | Example |
|---|---|
| **String** | `"John"` |
| **Number** | `20` |
| **Boolean** | `true` |
| **Undefined** | `undefined` |
| **Null** | `null` |
| **BigInt** | `123n` |
| **Symbol** | `Symbol("id")` |

**Non-primitive values** are objects. Ordinary objects, arrays and functions are object values; functions are callable objects.

```js
const name = "John";       // String
const lastName = "Doe";    // String
const age = 20;            // Number
const shouldBeAlive = true; // Boolean

const largeNumber = 123n;  // BigInt
const uniqueId = Symbol("id"); // Symbol

const person = {
  name: "John",
  age: 20,
  shouldBeAlive: true
};

const fruits = ["apple", "banana", "cherry"];
```

**Undefined vs null:**

A declared variable that has not been assigned a value reads as `undefined`. This does not mean every possible variable name automatically exists: reading an undeclared name causes a `ReferenceError`.

```js
let myName;
console.log(myName); // undefined

let myAge = 20;
console.log(myAge); // 20

myAge = null;        // Intentional absence of a value
console.log(myAge); // null
```

- **`undefined`:** The binding exists, but no value has been assigned (or a value is absent).
- **`null`:** A value explicitly assigned to represent intentional absence.

The classification of values as primitive or non-primitive is separate from the **stack and heap** memory model. Stack/heap is a useful conceptual model, not a rule that every primitive must physically live on the stack and every object must physically live on the heap. See [Memory: stack and heap](#memory-stack-and-heap).

#### Arrays and objects

An **object** stores data in properties, usually as key-value pairs. An **array** is an ordered collection accessed by numeric indexes. Both are object values in JavaScript.

```js
const person = {
  name: "John",
  age: 20,
  shouldBeAlive: true
};

const fruits = ["apple", "banana", "cherry"];
```

JavaScript arrays can contain values of different types, including nested arrays and objects. This is valid JavaScript, not a syntax error:

```js
const mixedValues = [
  1,
  2,
  "hello",
  null,
  undefined,
  true,
  false,
  [1, 2, 3],
  { name: "John", age: 20 }
];
```

A mixed array can be useful for demonstrating JavaScript's flexibility, but in application code, a consistent element shape usually makes data easier to reason about. TypeScript can help enforce expected element types.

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

#### Lexical scope and variable lookup

**Scope** determines where a variable can be accessed. JavaScript uses **lexical scope**: inner code can access names from enclosing scopes, but enclosing code cannot access names declared only inside a nested scope.

The main scope types are:

- **Global scope:** Names available in the global execution context.
- **Function scope:** A `var` declared inside a function is available throughout that function.
- **Block scope:** `let` and `const` declared inside a block—such as an `if` block or loop—are available only within that block.

> **Remember:** `var` is function-scoped (or top-level global-scoped in a script); `let` and `const` are block-scoped.

When JavaScript evaluates a variable name, it searches the current scope and then continues outward through enclosing scopes.

- If a binding exists and its value is `undefined`, reading it returns `undefined`.
- If no accessible binding exists, reading it throws a `ReferenceError`.

```js
function foo() {
  var localValue = 10;
}

foo();
console.log(localValue); // ReferenceError: localValue is not defined
```

An assignment without a local declaration can update an existing outer binding:

```js
var d = 70;

function updateOuter() {
  d = 40;
}

updateOuter();
console.log(d); // 40
```

If no binding exists anywhere, assigning to that name throws a `ReferenceError` in strict mode. In non-strict mode, such an assignment can create a global property.

**Key takeaway:** Scope controls which bindings a function can read or update. A missing binding is not the same as a binding whose value is `undefined`.

### Global, function and block scope examples

#### 1. Global scope and `var` hoisting

A top-level declaration in a classic script is available from the global scope. A `var` binding is initialized to `undefined` during environment setup; its assignment happens later when execution reaches that line.

```js
console.log(a); // undefined
var a = 12;

console.log(a); // 12
```

This is related to **hoisting**. The declaration is established before the statements execute, but the assignment is not moved to the top.

#### 2. Function scope

A variable declared with `var` inside a function belongs to that function. It cannot be accessed from outside the function.

```js
function foo() {
  var a = 10;
  var b = 20;
  var c = 30;
}

foo();

console.log(a); // ReferenceError
console.log(b); // ReferenceError
```

The function's local bindings are not visible to the outer scope.

#### 3. Block scope and the temporal dead zone

`let` and `const` are block-scoped. Their bindings exist when the scope is created, but they remain uninitialized until execution reaches the declaration. Reading one before initialization throws a **ReferenceError**.

```js
console.log(a); // undefined
var a = 12;

// console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 13;
```

The time between entering the scope and initializing `b` is the **temporal dead zone (TDZ)**.

#### 4. Assignment can update an outer binding

When a function assigns to a name without declaring a local variable, JavaScript resolves that name through the **lexical scope chain**. If an outer binding already exists, the assignment updates it.

```js
var d = 70;
var e = 80;
var f = 90;

function bar() {
  d = 40;
  e = 50;
  f = 60;

  console.log(d, e, f); // 40 50 60
}

bar();

console.log(d, e, f); // 40 50 60
```

There are no local declarations for `d`, `e` or `f` inside `bar`, so the assignments update the existing outer bindings.

**Important:** If no binding exists, an undeclared assignment throws a `ReferenceError` in strict mode. In non-strict classic scripts it may create a global property; this accidental-global behaviour should be avoided. Declare variables with `let`, `const` or `var` intentionally.

**Key takeaway:** Variable lookup starts in the current scope and searches outward. A local declaration creates a new binding; an assignment without a local declaration may update an existing outer binding.


#### Block scope: `let`, `const` and `var`

A block is code enclosed in curly braces `{}`. Variables declared with **`let`** and **`const`** are limited to the block where they are declared. **`var`** is function-scoped, so an `if` block does not limit its visibility.

```js
function scopeDemo() {
  if (true) {
    let blockLet = 10;
    const blockConst = 20;
    var functionVar = 30;
  }

  console.log(functionVar); // 30
  // console.log(blockLet);  // ReferenceError
  // console.log(blockConst); // ReferenceError
}

scopeDemo();
```

The key distinction is scope, not reassignment: `let` can be reassigned, `const` cannot be rebound, and both are block-scoped.

The following example demonstrates why `let` disappears outside the block while `var` remains available in the containing function:

```js
function blockDemo() {
  if (true) {
    let b = 20;
    var a = 10;

    console.log(a, "a"); // 10
    console.log(b, "b"); // 20
  }

  console.log(a, "a"); // 10: var is function-scoped
  // console.log(b, "b"); // ReferenceError: b is block-scoped
}

blockDemo();
```

When the same code is written at the top level of a classic script, top-level `var` is also accessible from the script's global scope. In an ES module, top-level `var` is module-scoped rather than a property on the global object.


#### Closures and lexical environments

**Lexical scope** is determined by where code is written. A function can access variables in its own scope and, through the environment chain, in its enclosing scopes.

A **closure** is a function together with the lexical environment it can access. If an outer function returns an inner function that refers to an outer variable, the inner function can keep using that variable after the outer function has returned. The outer function does not need to remain on the call stack.

```js
function createCounter() {
  let count = 0;

  return function increment() {
    count += 1;
    return count;
  };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
```

Here, `increment` retains access to the `count` binding from `createCounter`. Each call updates the same retained binding.

**Call stack vs lexical environment:**
- The **call stack** tracks which functions are actively executing.
- **Lexical environments** hold bindings and link to enclosing environments for variable lookup.
- A function's execution can return and leave the call stack while a closure keeps the environment it needs available.

For nested functions, start variable lookup in the innermost environment and follow the lexical chain outward. A variable declared inside a nested function is not automatically visible in its parent.

**Key takeaway:** Closures preserve access to the lexical environments a function needs; the call stack alone does not determine variable accessibility.

### Nested functions and the returned function

A nested function can access bindings from all enclosing lexical environments:

```js
const a = 10;

function foo() {
  const b = 20;

  function bar() {
    const c = 30;
    console.log(a + b + c); // 60
  }

  console.log(a + b); // 30
  return bar;
}

const result = foo(); // foo runs and returns the function bar
result();              // bar runs later and logs 60
```

Here, `bar` can still read `b` after `foo` has returned because the returned function retains access to the lexical environment it needs.

**Important difference:**

- `return bar;` returns the function itself. The caller can invoke it later.
- `return bar();` invokes `bar` immediately and returns the value produced by that call.

The two forms are not interchangeable.




## Execution and Functions

### Type checks

The `typeof` operator returns the type of a value. Remember these behaviours:

```js
typeof "hello";       // "string"
typeof 42;            // "number"
typeof true;          // "boolean"
typeof undefined;     // "undefined"
typeof null;          // "object" (historical JavaScript quirk)
typeof [];            // "object"
typeof ({ name: "John" }); // "object"
typeof function () {}; // "function"
```

**Remember:** `typeof` reports arrays and ordinary objects as `"object"`. Functions are callable objects but `typeof function () {}` returns `"function"`. Use `Array.isArray(value)` when you specifically need to identify an array.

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

This is a **simplified model of the browser JavaScript event loop**. It explains how synchronous JavaScript, the call stack, Promise microtasks and timer/event tasks are coordinated.

![Simplified browser JavaScript event loop showing the call stack, Web APIs, Promise microtask queue and callback task queue](images/browser-event-loop.webp)

A useful step-by-step mental model:

1. **Run the current task:** Synchronous JavaScript executes on the call stack. A timer callback or event handler cannot interrupt code that is already running.
2. **Wait for the stack to become empty:** The event loop does not run another JavaScript callback on top of the current synchronous execution.
3. **Drain the microtask queue:** At the microtask checkpoint, Promise handlers and other microtasks are processed. Newly queued microtasks are also processed before moving to the next task.
4. **Select the next task:** When the microtask queue is empty, the host environment can select an eligible task, such as a timer callback or an event callback.
5. **Repeat:** The selected callback runs as JavaScript on the call stack; when it completes, the event loop reaches another microtask checkpoint.

**Priority:** Microtasks are processed before the event loop selects the next task. This is often shortened in teaching material to "microtasks have higher priority than macrotasks". More precisely, browsers have multiple task sources/queues and scheduling rules, not one single universal macrotask queue.

**Important:** If the call stack is not empty, the current JavaScript execution continues; queued work waits. "Do nothing" is only a shorthand for "do not start another JavaScript callback while the current synchronous task is still running".

**Terminology note:** Promise reactions are microtasks. Timer callbacks and many event callbacks are tasks (often called macrotasks in teaching material). The event-loop diagram is a learning aid rather than a complete specification of browser scheduling.

### Callbacks

A **callback** is a function passed to another function so the receiving function can call it—often after completing some work. "Callback" describes how the function is used; it is not a special kind of function.

```js
function printResult(result) {
  console.log(result);
}

function calculateSum(a, b, callback) {
  const result = a + b;
  callback(result);
}

calculateSum(2, 3, printResult); // 5
```

Here, `printResult` is the callback. The receiving function performs the calculation and invokes the supplied callback with the result. A callback can be synchronous or asynchronous; the term itself does not guarantee asynchronous execution.

Callbacks can sequence dependent tasks. Deeply nested callbacks can form a **callback pyramid** (often called callback hell), making control flow harder to read and maintain.

**Key takeaway:** A callback hands follow-up work to a function, but deeply nested callback chains can become difficult to maintain.

### Asynchronous callback example

A callback can be invoked later, after an asynchronous operation completes. For example, a food-ordering function can notify the caller when the order is ready:

```js
function orderFood(callback) {
  console.log("Order received");

  setTimeout(() => {
    callback("Food is ready");
  }, 2000);
}

function notifyCustomer(message) {
  console.log(message);
}

orderFood(notifyCustomer);

console.log("You can continue doing other work");
```

**Output order:**

```text
Order received
You can continue doing other work
Food is ready
```

The `orderFood` function receives a function reference. It invokes that callback later, when the timer callback runs. This is an example of **inversion of control**: the caller supplies the follow-up function, and the receiving function decides when to invoke it.

The delay is illustrative; a real ordering system would usually notify the caller when its network or service operation completes rather than use a fixed timer.


### Promises and `fetch()`

A **Promise** represents the eventual outcome of an operation. It can be in one of three states:

- **Pending:** The operation has not finished.
- **Fulfilled:** It finished successfully and produced a value.
- **Rejected:** It failed.

Calling `fetch()` gives you a promise for a future result—not the result itself. `fetch()` starts the request and immediately returns a Promise; it does not make the rest of the program wait for the network response.

```js
console.log("A");

fetch(url).then((response) => {
  console.log(response);
});

console.log("B");
```

The broad order is:
1. `"A"` is logged.
2. `fetch()` starts the request and returns a Promise.
3. `"B"` is logged without waiting for the network.
4. Once the request completes, the registered Promise handler can run.

The first fulfillment handler receives a **`Response` object**, not the parsed data. Calling `response.json()` reads and parses the response body asynchronously and returns another Promise:

```js
fetch(url)
  .then(response => response.json())
  .then(data => {
    // Use the parsed data here.
  })
  .catch(error => {
    // Handle a rejection here.
  })
  .finally(() => {
    // Runs after the chain settles.
  });
```

**Important:** A non-2xx HTTP status, such as 404, usually does not by itself reject the Promise returned by `fetch()`. Network failures can reject it. Check the response status separately when it matters:

```js
fetch(url)
  .then(response => {
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return response.json();
  })
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

Promise handlers are scheduled as **microtasks** when their Promise settles. The browser handles the network request through its host APIs; the `.then()` callback itself runs later through the JavaScript event loop.

**Key takeaway:** `fetch()` gives you a Promise immediately. Its first handler receives a `Response`; parsing the body is a separate asynchronous step.

### A Promise is a placeholder for a future result

A **Promise** is an object that represents the eventual success or failure of an asynchronous operation. When `fetch()` is first called, it returns a Promise immediately; the Promise may still be **pending** while the network request is in progress.

```js
console.log("a");

const url = "https://jsonplaceholder.typicode.com/posts/1";
const responsePromise = fetch(url);

console.log(responsePromise); // Promise (often pending at this point)
console.log("b");
```

The important distinction is that `responsePromise` is not the response data. It is the Promise that will eventually fulfill with a `Response` object or reject if the request fails at the network level.

### Promise chain stages and error propagation

Each `.then()` creates and returns a **new Promise**. A fulfilled value moves to the next fulfillment handler. A rejection or an error thrown inside a handler skips subsequent fulfillment handlers until a rejection handler is found.

```js
fetch(url)
  .then(response => {
    // Stage 1: receives the Response object.
    return response.json();
  })
  .then(data => {
    // Stage 2: receives the parsed data.
    throw new Error("Error in stage 2");
  })
  .then(data => {
    // Skipped because stage 2 threw.
    console.log("Stage 3 success:", data);
  })
  .catch(error => {
    // Handles the rejection from stage 2.
    console.error("Handled downstream:", error.message);
  })
  .finally(() => {
    // Runs after the chain settles.
    console.log("Finally");
  });
```

Remember these propagation rules:

- A rejection at one stage moves downstream until a rejection handler handles it.
- A thrown error in a fulfillment handler rejects the Promise returned by that `.then()`.
- The second argument of `.then(success, failure)` handles rejection of the Promise that the `.then()` is attached to. It does not catch an error thrown by that same `success` callback.
- When a `.catch()` handles an error and returns normally, the chain becomes fulfilled again. A later `.then()` can run, and receives the catch handler's return value (or `undefined` if it returns nothing).
- If a `.catch()` throws or returns a rejected Promise, the chain remains rejected and a later rejection handler can catch it.
- `.finally()` is for cleanup/final work; it normally preserves the previous fulfillment value or rejection unless it itself throws or returns a rejected Promise.

**Key takeaway:** A Promise chain is a sequence of new Promises. Success and failure flow forward, and the next matching handler determines what happens.


### Promise chains and error handling

Use:
- **`.then()`** to handle a fulfilled result.
- **`.catch()`** to handle a rejection.
- **`.finally()`** for work that should happen after the Promise settles either way.

A chain connects asynchronous steps: each step's result determines what happens next.

A rejection travels **downstream** until it reaches a rejection handler. A rejection handler can be supplied as the second argument to `.then()`, or written as `.catch()`.

```js
promise.then(
  value => {
    // Handle success.
    return value;
  },
  error => {
    // Handle rejection of the promise this then follows.
    console.error(error);
  }
);
```

The second callback to `.then()` handles rejection of the Promise that `.then()` is attached to. It does **not** handle an error thrown by the fulfillment callback in that same `.then()`. An error thrown there rejects the Promise returned by `.then()`, so it must be handled farther down the chain:

```js
fetch(url)
  .then(response => {
    throw new Error("Error while processing the response");
  }, error => {
    // Handles rejection from fetch(url),
    // not an error thrown by the fulfillment callback above.
    console.error("Request failed:", error);
  })
  .catch(error => {
    // Can handle the error thrown by the fulfillment callback.
    console.error("Later chain error:", error);
  });
```

A `.catch()` handles a rejection that reaches it from earlier in the chain. If the catch handler completes normally, the chain becomes fulfilled again and later fulfillment handlers can run. If the catch handler returns no value, a later `.then()` receives `undefined`; if it throws or returns a rejected Promise, the chain remains rejected.

A catch at the end can handle many earlier failures. Separate handlers can make responsibilities clearer, such as distinguishing request failures from later processing errors.

**Key takeaway:** Rejections and thrown errors move forward through the chain until handled. After a catch, the chain continues according to what the catch returns or throws.

### `async` / `await`

**`async` / `await`** is syntax for working with Promises in a more sequential style.

An `async` function **always returns a Promise**, even when it returns an ordinary value. Calling it without `await` gives you that Promise, not its eventual result:

```js
async function fetchData() {
  // Eventually returns data.
}

console.log("A");
const result = fetchData();
console.log(result); // A Promise
console.log("B");
```

`await` pauses the **async function containing it** until the awaited Promise settles. It does not block the JavaScript thread or stop unrelated code from running.

```js
async function run() {
  console.log("A");
  const result = await fetchData();
  console.log(result);
  console.log("B");
}
```

Within `run`, the resolved value is logged before `"B"`. Meanwhile, code outside `run` can continue while the Promise is pending.

A fetch flow can be written like this:

```js
async function fetchData(url) {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}

async function run() {
  try {
    const result = await fetchData(url);
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}
```

Use `try` / `catch` when you need to handle errors in async code. Inside a try block, `return await somePromise` lets the local catch handle that Promise's rejection before it leaves the function.

Be careful with this pattern:

```js
async function fetchData() {
  try {
    const response = await fetch(url);
    return response.json();
  } catch (error) {
    return error;
  }
}
```

Returning the `Error` object from `catch` **handles the rejection and turns the async function's result into a fulfilled Promise containing that Error object**. The caller must then check whether the returned value is an Error.

When the caller should still see the operation as failed, rethrow the error instead:

```js
async function fetchData() {
  try {
    const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error("Fetch failed:", error);
    throw error; // Preserve the rejected state for the caller.
  }
}
```

**Remember:** Catch and recover when you can provide a fallback; log and rethrow when the calling code must handle the failure.


A useful mental model is that code after an `await` behaves like a continuation attached to the awaited Promise. This helps when reading and debugging Promise-based code; it does not mean JavaScript literally rewrites every async function into `.then()` calls.

`await` is valid inside an `async` function. **Top-level `await`** is also supported in JavaScript modules; it delays that module's continuation while the Promise settles, but does not block the JavaScript thread.

**Key takeaway:** `await` pauses one async function's continuation—not the whole program—and the async function itself still returns a Promise.


#### Timers schedule callbacks; they do not pause the script

```js
console.log("hello");

setTimeout(() => {
  console.log("world");
}, 2000);

console.log("done");
```

Output:

```text
hello
done
world
```

The synchronous script prints `"hello"`, schedules a timer callback, then continues and prints `"done"`. When the delay has elapsed, the callback becomes eligible to run, but it still has to wait until JavaScript can process it.

A simplified way to reason about browser event-loop scheduling is:

1. Synchronous JavaScript runs to completion; a queued callback does not interrupt it.
2. Once the current task finishes, pending **microtasks** are processed.
3. The event loop can then select an eligible task, such as a timer callback.

When a callback runs, it gets its own function execution context on the call stack. It runs to completion, and that context is removed when the callback finishes.

**Important:** A timer delay is a minimum wait before a callback becomes eligible—not a guarantee that it runs at exactly that time. A zero-delay timer also does not run immediately. Long-running synchronous JavaScript can delay timer callbacks.

**Asynchronous does not automatically mean parallel:** waiting on an asynchronous operation can let other work proceed, but it does not make CPU-intensive JavaScript run simultaneously on the main thread.

### A timer delayed by synchronous JavaScript

A timer callback becomes eligible after its delay, but it cannot run while the current JavaScript task is still executing.

```js
console.log("hello");

setTimeout(() => {
  console.log("world");
}, 1000);

// Simulate about 3 seconds of synchronous work.
const syncStart = Date.now();

while (Date.now() - syncStart < 3000) {
  // Busy wait: the main JavaScript thread is occupied.
}

console.log("done 500000");
```

**Output order:**

```text
hello
done 500000
world
```

What happens:

1. `"hello"` is logged.
2. `setTimeout()` schedules the callback with a 1-second minimum delay.
3. The `while` loop runs synchronously for about 3 seconds, keeping the call stack busy.
4. The timer becomes eligible after about 1 second, but its callback cannot interrupt the loop.
5. The loop finishes and `"done 500000"` is logged.
6. The event loop can then process the timer callback, so `"world"` is logged after the synchronous work.

The timer is not guaranteed to run exactly after 1 second. In this example, the callback runs only after the roughly 3-second blocking work completes.

**Practical impact:** Long synchronous work can delay timers, user-interface interactions, event handlers and other callbacks. A busy wait is useful as a demonstration, but it should not be used in normal application code.

### Zero-delay timer

A delay of `0` does not mean that the callback runs immediately. It schedules the callback to run after the current synchronous execution has completed and the event loop can process it.

```js
console.log("hello");

setTimeout(() => {
  console.log("world");
}, 0);

console.log("done");
```

**Output:**

```text
hello
done
world
```

The synchronous statements run first. The timer callback runs later as a task.

**Remember:** `setTimeout` schedules work; it does not pause the script, interrupt synchronous code or guarantee an exact execution time.


#### Concurrency and parallelism

A **process** is a running program. A **thread** is an execution path within a process and has its own call stack. A call stack and a thread are related, but they are not the same thing.

JavaScript normally runs code on a single main thread: one piece of JavaScript executes at a time on that thread's call stack. A runtime can coordinate asynchronous work without the JavaScript statements themselves executing in parallel. Some host operations may use other resources or threads.

- **Concurrency** means multiple tasks make progress over an overlapping period. On one core, the runtime can switch between tasks.
- **Parallelism** means tasks execute at the same time, typically on different cores.

```text
Concurrency (interleaved progress):
One core: A → B → A → C → B → …

Parallelism (simultaneous execution):
Core 1:   A ─────────────>
Core 2:   B ─────────────>
```

> **Remember:** Concurrency is interleaved progress; parallelism is simultaneous execution.

A synchronous blocking operation holds up the JavaScript thread while it waits. With asynchronous I/O, the thread can do other work while the operation is pending.

**Key takeaway:** Asynchronous work can support concurrency without making JavaScript parallel.


### Hoisting and temporal dead zone

A useful teaching model separates code processing into **parsing**, **environment setup (declaration instantiation)** and **execution**. These are related but not the same operation:

1. **Parsing:** The engine analyzes the source syntax and builds an internal representation such as an Abstract Syntax Tree (AST).
2. **Environment setup:** Before executing the statements in a scope, JavaScript establishes the relevant bindings. For example, `var` bindings are initialized to `undefined`, and function declarations are made available.
3. **Execution:** Statements run in order. Assignments and function calls take effect when execution reaches them.

Hoisting describes how declarations are handled during environment setup. It does **not** mean source code is literally moved to the top, and it is not accurate to say that parsing itself is simply the memory-allocation phase.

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

Another way to see the difference between a declaration and its later assignment:

```js
var a;
console.log(a); // undefined

a = 10;
console.log(a); // 10

a = 13;
console.log(a); // 13
```

The `var a` binding is available before the assignment is reached. The value changes only when the assignment statements execute.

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

An arrow function follows the same return-value rule. If it reaches the end of a block body without `return`, the result is `undefined`. With an explicit `return`, it returns that value:

```js
const sayHello = (name) => {
  console.log("Hello", name);
  return 1;
};

const result = sayHello("John"); // logs: Hello John
console.log(result);              // 1
```

With a concise arrow body, the expression is returned implicitly:

```js
const double = value => value * 2;
console.log(double(5)); // 10
```

**Important:** A block-bodied arrow function (`=> { ... }`) needs an explicit `return` when you want to return a value. A concise expression body returns that expression automatically.

**First-class functions:** functions can be assigned to variables, passed as arguments and returned from other functions.

These are the three capabilities demonstrated below:

**1. Assign a function to a variable**

```js
function foo() {
  return 1;
}

const functionReference = foo; // Stores the function reference
const result = functionReference(); // Invokes it
console.log(result); // 1
```

**2. Pass functions as arguments**

```js
function sum(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

function applyOperation(operation, a, b) {
  return operation(a, b);
}

console.log(applyOperation(sum, 10, 20));      // 30
console.log(applyOperation(multiply, 10, 20)); // 200
```

A function that accepts another function as an argument is a **higher-order function**. Here, `sum` and `multiply` are passed as values; they are not invoked until `operation(a, b)` runs.

**3. Return a function from another function**

```js
function foo() {
  function bar() {
    return "bar is nice";
  }

  return bar;
}

const returnedFunction = foo(); // Receives the function bar
console.log(returnedFunction()); // "bar is nice"
```

The outer function returns the function itself. The returned function is invoked separately with `returnedFunction()`.

**Function reference vs invocation / call site**

```js
const reference = foo; // Function reference; no invocation here
const value = foo();   // Function invocation; this expression is a call site
```

A **call site** is the location where the function is actually invoked. Passing a function reference does not invoke it by itself.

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

A **call site** is the place where a function is invoked. For an ordinary function, **`this` is determined by how the function is invoked**, not by where it was defined or stored. Analyze each invocation separately.

For example, `person.sayHello()` is a method call site. The function reference is invoked through the `person` object, so that object supplies the implicit `this` value. Merely reading or copying `person.sayHello` does not invoke it.

##### Implicit binding

When a function is called as an object method, the object immediately to the left of the dot supplies `this`:

```js
const person = {
  name: "John",
  greet() {
    console.log(this.name);
  }
};

person.greet(); // John
```

A method reference does not permanently retain its original object. Copying the function and calling it on its own is no longer a method call:

```js
const copiedGreet = person.greet;
copiedGreet(); // Original person is not automatically `this`
```

For a standalone call to an ordinary function, **default binding** applies: in non-strict code, `this` is the global object; in strict mode, it is `undefined`.

##### Explicit binding: call, apply and bind

With explicit binding, you choose the value of `this`.

**`call()`** invokes the function immediately and takes arguments individually:

```js
function greet(a, b) {
  console.log(this.name, a, b);
}

const aman = { name: "Aman" };

greet.call(aman, 1, 2); // Aman 1 2
```

**`apply()`** also invokes the function immediately with a chosen `this`, but receives the arguments as an array or array-like value:

```js
greet.apply(aman, [1, 2]); // Aman 1 2
```

**`bind()`** returns a new function with `this` set to the supplied value. It does not invoke the original function immediately:

```js
const greetAman = greet.bind(aman);

// Other work can happen here.

greetAman(90, 100); // Aman 90 100
```

The bound function remembers the supplied **object reference**. This is useful when passing a method elsewhere as a callback and preserving its object context.

| Method | What it does | Arguments |
|---|---|---|
| `call()` | Invokes immediately | Passed individually |
| `apply()` | Invokes immediately | Passed as an array or array-like value |
| `bind()` | Returns a new bound function | Passed individually when the bound function is called; optional arguments can also be preset |

A practical checklist for an ordinary function call:

1. Is it called as `obj.method()`? Then `obj` supplies `this`.
2. Is `call()` or `apply()` used? The supplied value is `this` for that invocation.
3. Is it a function created by `bind()`? It uses the bound value when invoked.
4. If none applies, default binding applies.

When binding rules conflict, **`new` binding takes precedence** over explicit, implicit and default binding.

`const` does not change these rules: it prevents reassignment of the variable, not changes to a function's `this`.

**Key takeaway:** Determine `this` from the invocation form, and repeat the analysis for every call.

### Constructors, classes and `new` binding

A **class** provides a repeatable pattern for creating instances. A constructor initializes properties for each instance:

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log(`Hello, ${this.name}`);
  }
}

const john = new Person("John", 30);
john.greet(); // Hello, John
```

JavaScript classes do not enforce a fixed schema. A constructor can initialize consistent properties, but JavaScript still allows properties to be missing or added later.

The **`new` keyword** creates a fresh object and calls the constructor with that object as `this`. A useful mental model is:

1. Create a fresh object.
2. Set up its prototype from the constructor's prototype.
3. Run the constructor with `this` referring to the new object.
4. Return the new object (unless the constructor explicitly returns another object).

The same idea applies to constructor functions:

```js
function PersonConstructor(name, age) {
  this.name = name;
  this.age = age;
}

const personInstance = new PersonConstructor("John", 30);
```

Class methods are generally shared through the class's **prototype** rather than copied onto every instance. Their `this` still depends on how they are called:

```js
john.greet();       // `this` refers to john
john.greet.call(aman); // Explicitly supplies aman as `this` (if the method's expected properties exist)
```

Properties can be added to an object after it has been created:

```js
const obj = { hello: "world" };
obj["what's up"] = "hey";
```

Common object and collection creation forms include `{}` or `new Object()`, array literals `[]` or `new Array()`, `new Map()`, and `new Set()`. These forms do not all represent class declarations.

**Key takeaway:** `new` creates an instance and supplies it as the constructor's `this`; ordinary method calls and explicit binding can supply different contexts to methods later.


## Learning and Interview Preparation

### Study and practice

**JavaScript.info** is a resource for studying JavaScript. Choose specific topics rather than trying to cover everything at once. Areas worth practising include:

- The DOM and traversing it.
- Attributes.
- Event bubbling and capturing.
- Event delegation.

Reading is only part of learning: recreate examples and make your own. Practise tracing unfamiliar code and asking what changes under different conditions; this builds the habit of reasoning through behaviour and consequences.

### Preparing for interviews

A practical preparation loop is:

1. Decide which area you are targeting: frontend, backend or full-stack.
2. Look up interview questions for companies and roles you are interested in.
3. Use those questions to identify topics to learn or practise.
4. Work through examples yourself, rather than only reading answers.
5. Use AI to clarify unfamiliar concepts, then make sure you can explain them independently.

LeetCode's discussion and interview-related sections were mentioned as places to find questions.

Interview styles vary. Large multinational companies such as Google and Amazon may emphasize **data structures and algorithms (DSA)**. Some remote-job interviews may focus more on project work: what you built, how you approached it, and what limitations or trade-offs you see. Prepare for the styles used by the companies and roles you are targeting.

A related next area to explore is **Node.js**, including its event loop and how application parts such as controllers, services, models and middleware fit together in a small project.

**Key takeaway:** Let target roles and interview questions guide your study, and practise explaining code and project decisions in your own words.
