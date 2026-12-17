# Node.js Learning Handbook

Topic-wise notes for understanding Node.js and preparing for technical interviews.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Node.js Runtime and Async I/O](#nodejs-runtime-and-async-io) | What Node.js is, V8, backend JavaScript, event-driven architecture, non-blocking I/O, event loop, callbacks, Promises and async/await. |

---

## Node.js Runtime and Async I/O

### What is Node.js?

**Node.js is a JavaScript runtime that allows JavaScript to execute outside the browser**, including on servers.

Before Node.js:
- JavaScript was primarily used in browsers.
- Backend applications were commonly written using languages such as Java, Python and PHP.

With Node.js:
- JavaScript can run on the server.
- Developers can use the same language across frontend and backend applications.

### Important clarification

Node.js is **not**:
- A programming language.
- A framework.
- A web server by default.

Node.js is a **runtime built on the V8 JavaScript engine**. It also provides runtime APIs that allow JavaScript applications to interact with the operating system, files, networks and other resources.

### The Core Idea: Event-Driven, Non-Blocking I/O

> **THE CORE IDEA: EVENT-DRIVEN, NON-BLOCKING I/O**

This is one of the most important concepts in Node.js.

- **Event-driven:** Node.js responds to events, such as an I/O operation completing, by running the associated callback or continuation.
- **Non-blocking I/O:** Node.js can start an I/O operation and continue executing other JavaScript instead of waiting synchronously for that operation to finish.

### Blocking vs Non-Blocking

#### Blocking — the program waits

```js
const fs = require("node:fs");

const data = fs.readFileSync("file.txt", "utf8");
console.log(data);
```

The synchronous file read blocks the JavaScript execution thread until the file read completes.

#### Non-blocking — Node.js continues working

```js
const fs = require("node:fs");

fs.readFile("file.txt", "utf8", (err, data) => {
  if (err) throw err;
  console.log(data);
});

console.log("Node.js can continue with other work");
```

Node.js:
1. Starts the file-reading operation.
2. Continues executing other JavaScript work.
3. Runs the callback when the file-reading operation completes and the callback is ready to be processed.

### The Event Loop

Think of the Node.js event loop as the mechanism that coordinates asynchronous work and schedules callbacks for execution.

A simplified mental model:
- JavaScript normally runs on one main thread per event-loop thread.
- I/O operations may be handled by the operating system or by libuv's worker pool, depending on the operation.
- The event loop keeps processing eligible callbacks and other scheduled work.

```mermaid
flowchart TD
    A["Request or task arrives"] --> B["Start I/O operation"]
    B --> C["JavaScript continues with other work"]
    C --> D["I/O operation completes"]
    D --> E["Callback / Promise continuation becomes ready"]
    E --> F["Event loop schedules JavaScript continuation"]
    F --> G["Result is handled"]
```

**Simplified request flow:**

1. A request comes in.
2. A slow operation, such as file, database or network I/O, is initiated.
3. Node.js can continue handling other work while waiting.
4. When the operation completes, its callback or Promise continuation is processed.

**Important clarification:** Saying "Node.js uses one main thread" is a useful starting model, not the whole threading story. Some work is delegated to the operating system or libuv's worker pool, and Node.js also provides options such as worker threads for parallel JavaScript execution.

### Asynchronous Patterns

Node.js code commonly uses callbacks, Promises and async/await to handle asynchronous operations.

#### 1. Callbacks — older style

```js
const fs = require("node:fs");

fs.readFile("data.txt", (err, data) => {
  if (err) throw err;
  console.log(data.toString());
});
```

A **callback** is a function passed to another function so it can be called when an operation completes.

A common drawback is **callback nesting**, sometimes called callback hell, which can make complex flows harder to read and maintain.

#### 2. Promises

```js
const fs = require("node:fs/promises");

fs.readFile("data.txt", "utf8")
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

A **Promise** represents the eventual success or failure of an asynchronous operation. `.then()` handles fulfillment, and `.catch()` handles rejection.

Promises make asynchronous flows easier to compose than deeply nested callbacks, although long chains can still become difficult to follow.

#### 3. Async / Await — modern syntax

```js
const fs = require("node:fs/promises");

async function readData() {
  try {
    const data = await fs.readFile("data.txt", "utf8");
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}

readData();
```

- **async** declares a function that returns a Promise.
- **await** pauses that async function until the Promise settles; it does not block the entire JavaScript thread.
- **try/catch** handles errors from the awaited operation.

Async/await makes Promise-based code read in a sequential style while keeping the underlying operation asynchronous.

### Quick Comparison

| Pattern | Key idea | Common concern |
|---|---|---|
| Callback | Pass a function to run after an operation | Deep nesting can reduce readability |
| Promise | Represent a future result with `.then()` / `.catch()` | Long chains can become difficult to follow |
| Async/await | Write Promise-based code in a sequential style | Handle rejected Promises with `try/catch` or other error handling |

