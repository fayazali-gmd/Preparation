# Node.js Revision Handbook

A quick brush-up of Node.js concepts. Focus especially on the **bold technical terms** and practise explaining them in your own words.

**Topics covered:** Node.js runtime, V8, backend JavaScript, event-driven architecture, non-blocking I/O, blocking vs non-blocking operations, event loop, callbacks, Promises and async/await.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Node.js Runtime and Async I/O](#nodejs-runtime-and-async-io) | Runtime vs language/framework/server, V8, event-driven architecture, non-blocking I/O, event loop and asynchronous patterns. |
| [Mind Map](#mind-map) | One-screen overview of Node.js execution and async patterns. |
| [Flashcards](#flashcards) | Quick question-and-answer recall. |
| [Interview](#interview) | Beginner and intermediate questions with concise answers. |

---

## Node.js Runtime and Async I/O

### Quick Revision

| Concept | Remember |
|---|---|
| **Node.js** | A JavaScript runtime that executes JavaScript outside the browser. |
| **V8** | The JavaScript engine Node.js is built on. |
| **Runtime** | Provides the environment and APIs needed to execute JavaScript. |
| **Not a framework / language / web server** | Node.js is a runtime; frameworks and web servers can be built using it. |
| **Event-driven** | Work is coordinated around events and completion notifications. |
| **Non-blocking I/O** | Starts I/O and lets JavaScript continue instead of waiting synchronously. |
| **Event loop** | Coordinates the processing of eligible asynchronous callbacks and other scheduled work. |
| **Callback** | A function passed to another function to be called later. |
| **Promise** | Represents the eventual fulfillment or rejection of an asynchronous operation. |
| **async/await** | Syntax for writing Promise-based asynchronous code in a sequential style. |

### Most Important Concept

**Event-Driven, Non-Blocking I/O**

Remember the flow:

1. Start a slow I/O task.
2. Continue doing other JavaScript work.
3. The I/O operation completes.
4. Its callback or Promise continuation becomes ready.
5. The event loop schedules the JavaScript continuation.

**Key point:** `await` pauses the current async function until its Promise settles; it does not block the entire JavaScript thread.

### Mind Map

```text
Node.js
├── Runtime
│   ├── Runs JavaScript outside browser
│   └── Built on V8
├── Core idea
│   ├── Event-driven
│   └── Non-blocking I/O
├── Event loop
│   ├── Coordinates async work
│   └── Processes ready callbacks
└── Async patterns
    ├── Callbacks
    ├── Promises
    └── Async / Await
```

## Flashcards

| Question | Answer |
|---|---|
| What is Node.js? | A JavaScript runtime that executes JavaScript outside the browser. |
| Which engine is Node.js built on? | V8. |
| Is Node.js a framework? | No. It is a runtime. |
| What does non-blocking I/O mean? | JavaScript can continue with other work while an I/O operation is in progress. |
| What is the event loop? | The mechanism that coordinates asynchronous work and processes eligible callbacks. |
| What is a callback? | A function passed to another function to be invoked later. |
| What does a Promise represent? | The eventual fulfillment or rejection of an asynchronous operation. |
| Does await block the whole JavaScript thread? | No. It pauses the current async function while other work can continue. |

## Interview

### Beginner

1. **What is Node.js?**

   **Node.js is a JavaScript runtime** that allows JavaScript to execute outside the browser, including on servers. It is built on the **V8 JavaScript engine** and provides runtime APIs for operations such as file and network I/O.

2. **Is Node.js a programming language, framework or web server?**

   No. Node.js is a **runtime environment**. JavaScript is the language; frameworks can run on Node.js; and an HTTP server can be created using Node.js APIs or a framework.

3. **Why is Node.js commonly used for backend development?**

   It lets developers use JavaScript on the server, supports asynchronous I/O and is well suited to applications that handle many I/O-bound operations, such as APIs and network services.

### Intermediate

4. **What does event-driven, non-blocking I/O mean in Node.js?**

   Node.js starts an I/O operation without making the JavaScript execution thread wait synchronously for the result. When the operation completes, the associated callback or Promise continuation becomes ready to run. This allows Node.js to make progress on other work while waiting.

5. **What is the event loop?**

   The **event loop** coordinates asynchronous work. It processes eligible callbacks and scheduled tasks when the JavaScript thread can run them. It is central to how Node.js handles asynchronous operations.

6. **Does Node.js use only one thread?**

   JavaScript execution in a typical Node.js event-loop thread runs on one main thread, but Node.js is not limited to one thread for all work. Some operations use operating-system facilities or **libuv's worker pool**, and applications can use **worker threads** for parallel JavaScript execution.

7. **What is the difference between callbacks, Promises and async/await?**

   A **callback** is a function supplied to run after an operation. A **Promise** represents its eventual result and supports `.then()` / `.catch()`. **Async/await** is syntax built on Promises that makes asynchronous code easier to read and structure.

8. **Does await make asynchronous code blocking?**

   No. **await** pauses the execution of the current async function until the awaited Promise settles. It does not block the entire JavaScript thread; other eligible work can continue.

