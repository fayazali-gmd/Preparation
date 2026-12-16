# JavaScript Revision Handbook

A simple brush-up sheet based on concepts covered so far. Important interview terminology is highlighted in **bold**.

## Table of Contents

- [Quick revision](#quick-revision)
- [Simple mind map](#simple-mind-map)
- [Flashcards](#flashcards)
- [Interview questions](#interview-questions)
  - [Beginner](#beginner)
  - [Intermediate](#intermediate)
  - [Advanced](#advanced)
  - [Architectural](#architectural)
  - [Performance-related](#performance-related)
- [Coding interview question](#coding-interview-question)
- [Topics to revisit](#topics-to-revisit)

---

## Quick revision

| Concept | Remember |
|---|---|
| **JavaScript engine** | Processes and executes JavaScript. V8 is used by Chrome and Node.js. |
| **AST** | Tree representation of parsed program structure. |
| **JIT compilation** | Engines combine interpretation and runtime compilation/optimization. |
| **Hot code** | Frequently executed code that may be optimized. |
| **Deoptimization** | Leaves an optimized path when its assumptions fail. |
| **Declaration** | Introduces a name. |
| **Assignment** | Gives a value to a name. |
| `let` | Block-scoped; can be reassigned. |
| `const` | Block-scoped; binding cannot be reassigned. |
| **Dynamic typing** | A variable can hold values of different types. |
| `typeof null` | Returns `"object"`, a historical quirk. |
| **Array check** | Use `Array.isArray(value)`. |
| **Call stack** | Tracks active function calls / execution contexts. |
| **Heap** | Conceptual memory area commonly used for dynamic objects. |
| **Hoisting** | Declaration setup, not literal source-code movement. |
| **TDZ** | Period before a `let` / `const` binding is initialized. |
| **Implicit this** | Receiver immediately before the dot at the call site. |
| **Return value** | A function without explicit `return` returns `undefined`. |

### JavaScript types

**Primitive types:** `string`, `number`, `boolean`, `undefined`, `null`, `bigint`, `symbol`.

**Non-primitive:** objects, arrays and functions.

### Function reminders

- `foo` = **function reference**.
- `foo()` = **function invocation**.
- `return` sends a value back and ends the function.
- `console.log()` is a **side effect**, not a return value.
- **First-class functions** can be assigned, passed and returned.
- **Higher-order functions** accept or return functions.
- A **callback** is passed to another function to be invoked by it.

## Simple mind map

A quick text-only map; no diagrams.

```text
JavaScript
├── Engine and execution
│   ├── Parsing → AST
│   ├── Interpreter and JIT
│   └── Hot code → Optimization → Deoptimization
├── Variables and types
│   ├── var / let / const
│   ├── Declaration vs assignment
│   └── Primitive vs object types
├── Memory and execution
│   ├── Call stack
│   ├── Heap
│   └── Execution contexts
├── Scope setup
│   ├── Hoisting
│   └── TDZ
└── Functions
    ├── Return values
    ├── First-class / higher-order functions
    ├── Callbacks
    └── this binding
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
| What does `typeof null` return? | `"object"`, due to a historical quirk. |
| How do you check an array? | `Array.isArray(value)`. |
| What does the call stack track? | Active function calls / execution contexts. |
| What is the TDZ? | The period before a `let` or `const` binding is initialized. |
| What does a function return without explicit return? | `undefined`. |
| Is `console.log()` a return value? | No. It is a side effect. |
| What is a call site? | The location where a function is invoked. |
| What determines `this` for a regular function? | How the function is called. |

## Interview questions

### Beginner

1. What is a **JavaScript engine**?
2. What is the difference between **V8** and a browser?
3. What is an **AST**?
4. What is the difference between **undefined** and **null**?
5. What is the difference between **var**, **let** and **const**?
6. Why does `typeof null` return `"object"`?
7. How do you check whether a value is an array?
8. What happens when a function has no explicit return?

### Intermediate

1. Explain **parsing**, **AST generation** and execution at a high level.
2. Is JavaScript interpreted or compiled?
3. Explain **hot code** and **JIT optimization**.
4. What is **deoptimization**? Give an example involving the `+` operator.
5. Explain **declaration versus assignment**.
6. Explain **hoisting** without saying code is literally moved.
7. What is the **temporal dead zone (TDZ)**?
8. Explain **first-class functions**, **higher-order functions** and **callbacks**.
9. What is the difference between `foo` and `foo()`?
10. Explain **default** and **implicit this binding**.

### Advanced

1. Why can an engine's optimized assumptions become invalid at runtime?
2. How can different argument types affect optimization of an `add(a, b)` function?
3. Explain the relationship between **execution contexts** and the **call stack**.
4. Why is the **stack/heap** distinction a conceptual memory model rather than a strict JavaScript language guarantee?

### Architectural

No architecture-specific JavaScript design topics have been covered in the recorded sessions yet.

### Performance-related

1. What is **hot code**?
2. Why do engines optimize frequently executed code?
3. What can trigger **deoptimization** in the `add(a, b)` example?
4. What is the difference between a **stack overflow** caused by recursion and a long-running loop?

## Coding interview question

**Question:** Flatten a nested array without using built-in functions.

```js
const input = [1, [2, [3, 4], 5], [6, [7, 8]]];
```

**Expected output:**

```js
[1, 2, 3, 4, 5, 6, 7, 8]
```

**Interview explanation:** Use **recursion** to perform a **depth-first traversal**. The **base case** is a non-array value, which is added to the result. Each nested array is processed before continuing with the next element.

**Stress these terms:** **Recursion**, **DFS**, **base case**, **call stack**, **O(n) time complexity**, **O(d) auxiliary space**.

See the complete code in [Programs.md — Flatten a nested array](Programs.md#flatten-a-nested-array).

## Topics to revisit

- **Explicit this binding** (`call`, `apply`, `bind`) — introduced; details incomplete.
- **new binding** — introduced; details incomplete.
- **Arrow-function lexical this** — not part of the completed Day 2 record.
