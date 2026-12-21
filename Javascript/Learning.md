# JavaScript Learning Handbook

Topic-wise notes for JavaScript interview preparation. Concepts, examples and diagrams are grouped for quick reading.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [JavaScript Foundations](#javascript-foundations) | Engines, parsing, AST, JIT, hot code, optimization, variables, data types, arrays, objects, stack and heap. |
| [Execution and Functions](#execution-and-functions) | `typeof`, execution contexts, lexical scope, hoisting, TDZ, functions, `this` binding, `call`/`apply`/`bind`, constructors, classes, browser event loop, timers, microtasks, concurrency and parallelism. |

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

A **call site** is the place where a function is invoked. For an ordinary function, **`this` is determined by how the function is invoked**, not by where it was defined or stored. Analyze each invocation separately.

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
