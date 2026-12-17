# JavaScript Revision Handbook

A quick brush-up of the concepts covered so far. Focus on the key ideas and practise explaining the **bold technical terms** in your own words.

**Topics covered:** JavaScript engines, parsing and AST, JIT and optimization, variables and data types, arrays and objects, stack and heap, `typeof`, `Array.isArray()`, execution contexts, hoisting, TDZ, functions, callbacks and `this` binding.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [JavaScript Foundations](#javascript-foundations) | Engines, parsing, AST, JIT, hot code, optimization, variables, data types, arrays, objects, stack and heap. |
| [Execution and Functions](#execution-and-functions) | `typeof`, `Array.isArray()`, execution contexts, hoisting, TDZ, functions, return values, callbacks and `this` binding. |
| [Mind Map](#mind-map) | One-screen overview of all covered topics. |
| [Flashcards](#flashcards) | Quick question-and-answer recall. |
| [Interview](#interview) | Answered questions from beginner to performance level. |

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

### Types

| Concept | Remember |
|---|---|
| **Declaration** | Introduces a name. |
| **Assignment** | Gives a value to a name. |
| `var` | Function-scoped (or top-level script global-scoped). |
| `let` | Block-scoped; can be reassigned. |
| `const` | Block-scoped; binding cannot be reassigned. |
| **Const array mutation** | `const` prevents rebinding, not mutation. Array elements can still be updated. |
| **Dynamic typing** | A variable can hold values of different types. |
| **Primitive types** | `string`, `number`, `boolean`, `undefined`, `null`, `bigint`, `symbol`. |
| **Array check** | Use `Array.isArray(value)`; `typeof []` returns `"object"`. |
| **Null quirk** | `typeof null` returns `"object"`. |

## Execution and Functions

### Execution

| Concept | Remember |
|---|---|
| **Call stack** | Tracks active function calls / execution contexts. |
| **Heap** | Conceptual memory area commonly used for dynamic objects. |
| **Execution context** | Environment in which JavaScript code is evaluated. |
| **Hoisting** | Declaration setup, not literal source-code movement. |
| **TDZ** | Period before a `let` / `const` binding is initialized. |

### Functions

| Concept | Remember |
|---|---|
| **Function reference** | `foo` refers to the function. |
| **Function invocation** | `foo()` calls the function. |
| **Return value** | A function without explicit `return` returns `undefined`. |
| **Side effect** | `console.log()` produces output; it is not the function's return value. |
| **First-class functions** | Can be assigned, passed and returned. |
| **Higher-order functions** | Accept or return functions. |
| **Callback** | A function passed to another function to be invoked by it. |
| **Call site** | The location where a function is invoked. |
| **Implicit `this`** | The receiver immediately before the dot supplies `this`. |

## Mind Map

```text
JavaScript
├── Core: Engine → Parsing / AST → JIT → Optimization
├── Types: var / let / const → Primitives → Arrays / Objects
├── Execution: Stack / Heap → Contexts → Hoisting / TDZ
└── Functions: Return → Callbacks → Higher-order → this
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
| What does `typeof null` return? | `"object"`, due to a historical quirk. |
| How do you check an array? | `Array.isArray(value)`. |
| What does the call stack track? | Active function calls / execution contexts. |
| What is the TDZ? | The period before a `let` or `const` binding is initialized. |
| What does a function return without explicit return? | `undefined`. |
| Is `console.log()` a return value? | No. It is a side effect. |
| What is a call site? | The location where a function is invoked. |
| What determines `this` for a regular function? | How the function is called. |

## Interview

### Beginner

1. **What is a JavaScript engine?**

   A **JavaScript engine** is a runtime component that parses, compiles or interprets, and executes JavaScript code. Examples include **V8** (Chrome and Node.js) and **SpiderMonkey** (Firefox).

2. **What is the difference between V8 and a browser?**

   **V8 is an engine**, not a complete browser. A browser also provides the **DOM**, **Web APIs**, rendering, networking and other capabilities. Node.js uses V8 together with its own runtime APIs.

3. **What is an AST?**

   An **Abstract Syntax Tree (AST)** is a tree-shaped representation of a program's syntax produced during **parsing**. The engine can use this structured representation in later compilation and execution stages.

4. **What is the difference between undefined and null?**

   **undefined** commonly means a value has not been assigned or supplied. **null** is an intentional assignment representing the absence of a value.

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

   Modern JavaScript engines use a **combination of interpretation and compilation**. For example, V8 uses **Ignition** to interpret bytecode and **TurboFan** to optimize hot code. Therefore, calling JavaScript purely interpreted or purely compiled is an oversimplification.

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

