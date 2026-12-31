# Node.js Learning Handbook

Topic-wise notes for understanding Node.js and preparing for technical interviews.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Node.js Runtime and Async I/O](#nodejs-runtime-and-async-io) | JavaScript runtimes, V8, browser vs Node APIs, event-driven architecture, non-blocking I/O, event loop, callbacks, Promises and async/await. |
| [Servers, Processes and Scaling](#servers-processes-and-scaling) | Client–server model, server hardware, event-loop blocking, libuv thread pool, processes, clustering, load balancing and OS scheduling. |
| [Operating Systems and Hardware](#operating-systems-and-hardware) | Process scheduling, threads, context switching, CPU cores, benchmarking and hardware performance. |
| [HTTP Servers, URLs and Ports](#http-servers-urls-and-ports) | Node HTTP server, request routing, port numbers, localhost, loopback and local server testing. |
| [HTTP, TCP, HTTPS and UDP](#http-tcp-https-and-udp) | Application vs transport protocols, TCP handshake and reliable byte streams, TLS and UDP trade-offs. |
| [Node.js System Modules and File I/O](#nodejs-system-modules-and-file-io) | HTTP, filesystem, crypto, OS and process APIs, Buffers, encodings, paths and streams. |
| [HTTP Status Codes](#http-status-codes) | The 1xx–5xx response classes and common API status codes. |
| [REST APIs and Resource Design](#rest-apis-and-resource-design) | API and REST concepts, client–server flow, HTTP request/response structure, methods, resource URLs, versioning, Express parameters, API styles and status-code handling. |
| [Why Backend Development Matters](#why-backend-development-matters) | Scalability, security, user experience and core backend functionality. |
| [Node.js Ecosystem and Modules](#nodejs-ecosystem-and-modules) | Frameworks and Express, npm, package.json, CommonJS modules and suitable Node.js workloads. |
| [Express.js and JWT Authentication](#expressjs-and-jwt-authentication) | Express concepts, middleware, routing, security middleware, JWT definitions and a login/protected-route example. |
| [Dependencies, Lockfiles and Versioning](#dependencies-lockfiles-and-versioning) | Runtime and development dependencies, Nodemon, package-lock.json, transitive dependencies, integrity and semantic versioning. |
| [Private Package Registries](#private-package-registries) | npm registry configuration, .npmrc, Nexus and dependency approval workflows. |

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

#### JavaScript language, engine and runtime

| Term | Responsibility | Example |
|---|---|---|
| **Language** | Defines syntax and behaviour used to write a program. | JavaScript |
| **Engine** | Parses, compiles/interprets and executes JavaScript. | V8 |
| **Runtime** | Combines an engine with host APIs and facilities for running applications. | Node.js, Bun, browser runtime |
| **Framework** | Provides conventions and tools for building an application. | Express.js, NestJS |

- **V8** is the JavaScript engine used by Chrome and Node.js. It is not a complete browser or server environment.
- **Node.js** runs JavaScript outside the browser and exposes APIs for server-side work.
- **Bun** is another JavaScript runtime. Performance comparisons depend on workload and setup; there is no universally fastest runtime.
- **Express.js** and **NestJS** are frameworks commonly used to build applications on Node.js. Spring Boot and Laravel are examples from other language ecosystems.

Browser JavaScript can use host APIs such as the **DOM API**. Those APIs are not JavaScript language features and are not available in a typical Node.js process.

```js
console.log("Hello, world!"); // Available in browser and Node.js

document.getElementById("example"); // Browser DOM API; not available by default in Node.js
```

**Key takeaway:** The same JavaScript language can run in different environments, but the host APIs available to it depend on the runtime.


### **The Core Idea: Event-Driven, Non-Blocking I/O**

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

**Simplified request flow:**

1. A request comes in.
2. A slow operation, such as file, database or network I/O, is initiated.
3. Node.js can continue handling other work while waiting.
4. When the operation completes, its callback or Promise continuation is processed.

**Important clarification:** Saying "Node.js uses one main thread" is a useful starting model, not the whole threading story. Some work is delegated to the operating system or libuv's worker pool, and Node.js also provides options such as worker threads for parallel JavaScript execution.

### Node.js Scheduling: Timers, Immediates and Microtasks

Node.js provides several ways to schedule a callback. They run at different points in the event-loop cycle, so they are not interchangeable.

| API | When the callback runs | Important detail |
|---|---|---|
| `setTimeout(callback, delay)` | In the **timers phase**, once the minimum delay has elapsed and the event loop can process it. | The delay is a threshold, not an exact execution time. `setTimeout(callback, 0)` is not immediate. |
| `setImmediate(callback)` | In the **check phase**, after the poll phase in an event-loop iteration. | Useful for running after I/O callbacks handled during polling. |
| `process.nextTick(callback)` | After the current JavaScript operation/call stack completes, before the event loop continues. | Uses Node's separate next-tick queue; recursive scheduling can starve I/O. |
| Promise / `queueMicrotask(callback)` | In the **microtask queue**, after the current operation and before the event loop moves on to other work. | Promise `.then()`, `.catch()` and `.finally()` handlers are microtasks. |

#### Key differences

- **`setTimeout()`** schedules work for the timers phase after a minimum delay. Even a zero delay waits for the current synchronous work to finish and for the event loop to reach the timer callback.
- **`setImmediate()`** schedules work for the check phase, which follows the poll phase. It is commonly used when code should continue after the current I/O polling work.
- **`process.nextTick()`** is not an event-loop phase. Node drains its next-tick queue after the current JavaScript operation completes and before allowing the event loop to continue.
- **Microtasks** include Promise reaction callbacks and callbacks scheduled with `queueMicrotask()`. In CommonJS execution, Node processes the next-tick queue before the Promise/`queueMicrotask` queue. Top-level ordering can differ in ES modules because module evaluation itself uses the microtask queue.

#### Is the order of `setTimeout(0)` and `setImmediate()` guaranteed?

No. When both are scheduled from the main module, either callback may run first. When both are scheduled inside an I/O callback, `setImmediate()` normally runs first because it is handled in the check phase after polling.

```js
const fs = require("node:fs");

console.log("start");

process.nextTick(() => console.log("nextTick"));
Promise.resolve().then(() => console.log("Promise microtask"));
queueMicrotask(() => console.log("queueMicrotask"));

setTimeout(() => console.log("timeout"), 0);
setImmediate(() => console.log("immediate"));

console.log("end");

// CommonJS: start, end, nextTick, Promise microtask, queueMicrotask,
// then timeout and immediate (either order).

fs.readFile(__filename, () => {
  setTimeout(() => console.log("timeout inside I/O"), 0);
  setImmediate(() => console.log("immediate inside I/O"));
  // immediate inside I/O runs before timeout inside I/O.
});
```

#### Important warning about `process.nextTick()`

`process.nextTick()` callbacks are drained before the event loop continues. Scheduling another `process.nextTick()` from inside each callback can keep the queue non-empty and prevent I/O from being processed (**I/O starvation**).

```js
function repeatForever() {
  process.nextTick(repeatForever);
}

// Do not run this example in a real application:
// repeatForever();
```

**Modern guidance:** Current Node.js documentation marks `process.nextTick()` as **Legacy** and recommends `queueMicrotask()` for most userland use cases. Use `process.nextTick()` only when its Node-specific behaviour is specifically needed.

**Memory cue:** `nextTick` = after current operation; Promise/`queueMicrotask` = microtask queue; `setTimeout` = timers phase; `setImmediate` = check phase.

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


## Servers, Processes and Scaling

### What is a server?

A **server** is a computer or software system that provides a service to other systems. A machine does not become a server because it lacks a monitor; what matters is the service it provides.

A server machine commonly has a **CPU**, **memory (RAM)**, persistent storage such as an SSD or HDD, and a **network interface card (NIC)** for network communication. A NIC provides network connectivity; it does not, by itself, make a computer a server.

### Client–server model

In a **client–server** exchange, the client sends a request, the server processes it, and the server returns a response.

A typical backend request may involve:
1. Receiving and interpreting a request.
2. Running application or business logic.
3. Performing I/O, such as a database query, an HTTP/gRPC call to another service, or a file read.
4. Sending a response to the client.

A backend needs more than business logic: it needs ways to receive network requests and interact with files, databases and other services. Those capabilities come from the runtime, its APIs and the underlying system.

**Key takeaway:** A backend is defined by what the program does in its environment, not by a particular programming language.

### Node.js process and event-loop capacity

A Node.js application runs inside a **process**. In a typical process, JavaScript callbacks run one at a time on the main event-loop thread. The process can still handle many requests concurrently when those requests are waiting on asynchronous I/O.

A long **synchronous, CPU-intensive task**—such as a lengthy calculation or a tight `while` loop—occupies that thread and prevents the event loop from handling other JavaScript callbacks in the same process.

Example scenario:
1. Request A starts a synchronous calculation that takes several seconds.
2. Request B arrives while that calculation is running.
3. Request B's JavaScript handler cannot run in that process until the main thread becomes available.
4. An asynchronous I/O operation may complete while the calculation is running, but its JavaScript callback also has to wait for the event loop.

> **Remember:** Asynchronous I/O can overlap with other work; synchronous CPU work on the main JavaScript thread blocks that process's event loop.

### libuv and its worker pool

**libuv** is a library Node.js uses for event-loop and asynchronous operating-system integration. When an asynchronous OS facility is not available for a particular operation, Node.js can use libuv's **worker pool**.

The worker pool is used by selected operations, including many filesystem APIs, selected asynchronous crypto APIs, `dns.lookup()` and zlib APIs. It is not a pool that assigns one thread to every incoming HTTP request.

The libuv thread pool has a **default size of four threads**. It can be configured using the `UV_THREADPOOL_SIZE` environment variable before the process starts. Because the pool is shared by different kinds of work, long-running operations can affect the responsiveness of other operations that use the same pool.

**Important distinction:** The event-loop thread runs JavaScript callbacks. The libuv worker pool handles selected tasks. They are not the same thing.

### Scaling with multiple processes

A single Node.js process does not execute main-thread JavaScript across all CPU cores simultaneously. To use multiple processes, an application can run several Node.js workers—for example, through Node's **cluster** module or a process manager such as **PM2**.

- **Clustering:** Runs multiple Node.js processes so requests can be handled by different workers.
- **Load balancer:** Distributes incoming requests across multiple processes or servers.
- **IPC (inter-process communication):** Allows separate processes to exchange messages or data when needed.

Each process has its **own memory**. One worker's in-memory object is not automatically visible to another worker. For shared sessions or business data, use an external store or an explicit communication mechanism rather than relying on process-local memory.

The number of workers is a configuration decision. CPU capacity, memory, workload characteristics and deployment setup all matter; it is not always correct to assume one worker per CPU core.

**Key takeaway:** A Node.js process can handle many I/O-bound requests, but CPU-heavy synchronous work can block it. Multiple processes and servers can distribute incoming work.

## Operating Systems and Hardware

### Processes, threads and context switching

The **operating system (OS)** schedules processes and threads on available CPU cores.

- A **process** is a running program with its own memory and resource context.
- A **thread** is an execution path within a process and has its own call stack.
- A **CPU core** executes instructions; the OS can switch between runnable threads or processes.
- A **context switch** occurs when the OS changes the execution context from one process or thread to another. Switching has an overhead.

**Process scheduling** is the broader OS activity of deciding which process or thread runs and when.

### Hardware and performance

CPU cores, clock speed, memory capacity and other hardware characteristics all affect performance, but no single measure tells you exactly how fast an application will run.

- **Benchmarking** compares systems under a defined workload.
- Some processors have performance-focused and efficiency-focused cores.
- **Binning** is the practice of testing chips and grouping them into product tiers based on measured characteristics such as performance or power behaviour. A higher-tier processor is not necessarily just a lower-tier chip that failed testing.

Knowing a machine's resources helps inform capacity planning, but does not by itself determine how many requests a server can handle. Measure the real workload.

**Key takeaway:** Application performance depends partly on OS scheduling and on the CPU and memory resources available to the machine.

## HTTP Servers, URLs and Ports

### Node.js built-in HTTP server

Node.js includes an **HTTP module** that can create a server without an external framework. The server receives a request and sends back a response.

```js
const http = require("node:http");

const server = http.createServer((request, response) => {
  if (request.method === "GET" && request.url === "/") {
    response.statusCode = 200;
    response.setHeader("Content-Type", "text/plain; charset=utf-8");
    response.end("Welcome to the home page");
    return;
  }

  if (request.method === "GET" && request.url === "/about") {
    response.statusCode = 200;
    response.setHeader("Content-Type", "text/plain; charset=utf-8");
    response.end("About page");
    return;
  }

  response.statusCode = 404;
  response.end("Not Found");
});

server.listen(8089, "127.0.0.1", () => {
  console.log("Server listening at http://127.0.0.1:8089");
});
```

Key parts:
- `http.createServer(...)` creates an HTTP server and registers a request handler.
- `request.method` identifies the HTTP method.
- `request.url` contains the requested path and may also contain a query string.
- `response.statusCode` sets the HTTP response status.
- `response.setHeader(...)` sets response metadata.
- `response.end(...)` completes the response. A client can keep waiting if the server never finishes the response.
- `server.listen(...)` starts listening on the selected port and address.

This example uses simple path checks to introduce routing. Real applications should parse URLs carefully and generally use a router or framework as the API grows.

### HTTP module versus Express

| Node.js HTTP module | Express |
|---|---|
| Built into Node.js. | Third-party framework installed through npm. |
| You handle method/path checks and response details yourself. | Provides routing APIs such as `app.get()`, `app.post()` and middleware. |
| Useful for understanding the HTTP request/response lifecycle and small servers. | Helps organize larger APIs with routes, middleware and error-handling patterns. |

Express runs on Node.js; it does not replace the Node.js runtime or HTTP capabilities.

### IP addresses and port numbers

An **IP address** identifies a network interface or host on a network. A **port number** helps direct traffic to the correct service on that host.

- Port numbers range from **0 to 65,535**.
- Ports are logical identifiers used by TCP and UDP, not physical connectors on a network card.
- A process binds a server socket to an address and port so clients can connect to it.

Common service associations:

| Port | Common association |
|---:|---|
| **80** | HTTP |
| **443** | HTTPS |
| **53** | DNS |
| **20 / 21** | FTP data/control (traditional FTP) |

These are common or registered associations, not guarantees that a service is running on that port. An application can often use another available port, subject to permissions and network configuration. A Node.js development example might use port **8089**, **8091** or **8092** if available.

### localhost and loopback

For local development:
- **`127.0.0.1`** is the IPv4 loopback address.
- **`localhost`** is a hostname that resolves to a loopback address, which may be IPv4 or IPv6 depending on the system.
- Both are used to reach services on the current machine.

```text
http://127.0.0.1:8089/
http://localhost:8089/
```

A different device's `127.0.0.1` points back to that device itself, not to your development machine.

To make a server reachable from other devices, it must listen on an appropriate network interface and the network, routing, firewall and any NAT or reverse-proxy rules must permit access. A public IP or DNS name may be needed for internet-facing access, but the exact setup depends on the deployment.

### Test a local server

1. Start the server and confirm the port it reports, such as `8089`.
2. Open `http://localhost:8089` in a browser or send the URL from Postman.
3. Try `127.0.0.1` as the IPv4 loopback alternative.
4. Test known paths and an unknown path to verify routing and 404 behaviour.
5. Confirm the response completes; an unfinished response can make the client appear to load indefinitely.
6. Restart the process after code changes if automatic reloading is not configured.

If the server listens on `8089`, connecting to `localhost:8091` will fail unless another service is listening on that port.

**Key takeaway:** To reach a service, a client needs the right protocol, host address and port. The server must be listening and the network path must allow the connection.

## Node.js System Modules and File I/O

Node.js provides modules that let JavaScript applications use capabilities beyond the language itself. JavaScript calls the module API; the runtime, native libraries and operating system handle lower-level operations. Some performance-sensitive components use native code such as C or C++, but it is not accurate to assume every Node.js module or every library function is implemented in C++.

| Module | Purpose | Example APIs |
|---|---|---|
| **`node:http`** | Create HTTP servers and handle HTTP communication. | `createServer()` |
| **`node:fs`** | Read, write and manage files and directories. | `readFile()`, `readFileSync()`, `createReadStream()` |
| **`node:crypto`** | Cryptographic operations such as hashing, secure random values and encryption primitives. | `createHash()`, `randomBytes()` |
| **`node:os`** | Read operating-system and machine information. | `totalmem()`, `freemem()`, `uptime()`, `availableParallelism()` |
| **`node:process`** | Inspect and control the current Node.js process. | `pid`, `cwd()`, `memoryUsage()`, `env` |

The `node:` prefix explicitly identifies a built-in Node.js module.

### OS and process information

```js
const os = require("node:os");
const process = require("node:process");

console.log({
  platform: os.platform(),
  totalMemoryBytes: os.totalmem(),
  freeMemoryBytes: os.freemem(),
  uptimeSeconds: os.uptime(),
  availableParallelism: os.availableParallelism(),
  processId: process.pid,
  workingDirectory: process.cwd(),
  processMemory: process.memoryUsage()
});
```

- `os.totalmem()` and `os.freemem()` report system memory in bytes.
- `os.uptime()` reports system uptime in seconds.
- `os.availableParallelism()` gives an estimate of the amount of parallelism available to the process.
- `process.pid` identifies the current process.
- `process.cwd()` returns the process's current working directory.
- `process.memoryUsage()` reports memory used by the current Node.js process.

**Important:** OS memory values describe the machine; `process.memoryUsage()` describes the current process. They answer different monitoring questions.

### Reading files, encodings and Buffers

Node's **`fs` module** provides filesystem APIs. A file stores bytes. To interpret those bytes as text, specify a character encoding such as UTF-8.

```js
const fs = require("node:fs");

fs.readFile("./hello.txt", "utf8", (err, data) => {
  if (err) {
    console.error(err);
    return;
  }

  console.log(data); // String decoded as UTF-8
});
```

- `"./hello.txt"` is a relative path resolved from the process's **current working directory** (`process.cwd()`), not automatically from the source file's directory.
- The `"utf8"` argument asks Node.js to decode the file bytes into a string.
- If no encoding is specified, `readFile()` returns a **Buffer**, which represents raw bytes.
- A **Buffer** is useful for binary data or when the application needs to decode bytes itself.

```js
fs.readFile("./hello.txt", (err, buffer) => {
  if (err) {
    console.error(err);
    return;
  }

  console.log(Buffer.isBuffer(buffer)); // true
  console.log(buffer.toString("utf8"));
});
```

`readFile()` buffers the entire file in memory. For large files, consider **streams** such as `fs.createReadStream()` so the application can process data in chunks and reduce memory pressure.

```js
const stream = fs.createReadStream("./large-file.txt", {
  encoding: "utf8"
});

stream.on("data", chunk => {
  console.log("Received chunk:", chunk.length);
});

stream.on("error", err => {
  console.error(err);
});
```

**Key takeaway:** Reading bytes and interpreting them as text are separate steps. Use an encoding when you need a string, understand where relative paths are resolved, and consider streams for large files.


## HTTP, TCP, HTTPS and UDP

### HTTP is an application-layer protocol

**HTTP (Hypertext Transfer Protocol)** defines how clients and servers exchange requests and responses. It describes the application-level interaction; it does not itself provide the underlying network transport.

**TCP (Transmission Control Protocol)** is a transport-layer protocol commonly used to carry HTTP traffic.

### TCP three-way handshake

Before exchanging data over a TCP connection, the endpoints establish the connection through a three-way handshake:

```text
Client                         Server
  | -------- SYN -------------> |
  | <----- SYN-ACK ------------ |
  | -------- ACK -------------> |
```

1. The client sends **SYN** to request a connection.
2. The server replies with **SYN-ACK**, acknowledging the request and indicating readiness.
3. The client sends **ACK** to acknowledge the server's response.

### TCP reliability and ordered delivery

TCP provides a **reliable, ordered byte stream** between endpoints:
- It detects missing data and retransmits it.
- It presents the received bytes to the application in order.
- Retransmissions and connection management can add delay.
- The stream is bytes, not application-level messages. One HTTP request or response does not necessarily correspond to one network packet.

### HTTPS and TLS

**HTTPS** is HTTP protected by **TLS (Transport Layer Security)**. TLS encrypts HTTP data in transit and helps protect it against network observers and tampering.

> **Remember:** HTTPS adds transport security to HTTP; it does not change the basic request–response model.

### UDP and its trade-offs

**UDP (User Datagram Protocol)** does not provide TCP's built-in guarantees of reliable, ordered delivery. If a UDP datagram is lost, UDP itself does not retransmit it; an application can decide how to respond.

For time-sensitive media—such as voice/video calls, screen sharing or live streams—receiving newer data promptly may matter more than recovering every lost piece of older data. Some loss can be preferable to waiting for retransmission.

For information that must arrive completely and in order, TCP's reliability is often useful. The choice depends on the application; not every real-time or chat feature necessarily uses UDP.

**Key takeaway:** TCP prioritizes reliable, ordered delivery; UDP leaves more recovery decisions to the application, which can be useful when minimizing delay matters.

## HTTP Status Codes

HTTP status codes are three-digit responses sent by a server to describe the result of an HTTP request. The first digit gives the broad category:

| Range | Category | Meaning |
|---|---|---|
| **1xx** | Informational | The request was received and processing is continuing. |
| **2xx** | Success | The request was successfully received and handled. |
| **3xx** | Redirection | Further action is needed, commonly to use another URL or a cached resource. |
| **4xx** | Client error | The request cannot be fulfilled because of an issue with the request, authentication, permissions or requested resource. |
| **5xx** | Server error | The server encountered a problem while attempting to fulfil an apparently valid request. |

### Common status codes to remember

| Code | Name | Typical use |
|---:|---|---|
| **200** | OK | Request succeeded. |
| **201** | Created | A resource was created successfully. |
| **204** | No Content | Request succeeded; there is no response body. |
| **301** | Moved Permanently | Resource has a permanent new URL. |
| **302** | Found | Temporary redirection. |
| **304** | Not Modified | Client can use its cached representation. |
| **400** | Bad Request | Request is invalid or malformed. |
| **401** | Unauthorized | Authentication is required or has failed. |
| **403** | Forbidden | The server understood the request but refuses access. |
| **404** | Not Found | The requested resource was not found. |
| **405** | Method Not Allowed | The HTTP method is not supported for that resource. |
| **409** | Conflict | Request conflicts with the current state of the resource. |
| **422** | Unprocessable Content | Request syntax is valid, but its instructions or data cannot be processed. |
| **429** | Too Many Requests | Client has sent too many requests in a given period. |
| **500** | Internal Server Error | Unexpected condition on the server. |
| **502** | Bad Gateway | Gateway or proxy received an invalid response from an upstream server. |
| **503** | Service Unavailable | Server is temporarily unable to handle the request. |
| **504** | Gateway Timeout | Gateway or proxy did not receive a timely upstream response. |

**Easy way to remember:** 2xx means success, 3xx means redirect or use another representation, 4xx generally points to the request or client context, and 5xx points to a server-side failure. A status code alone does not always identify the root cause; check the response body and server logs when debugging APIs.


## REST APIs and Resource Design

### What is an API?

**API** stands for **Application Programming Interface**. It defines how one piece of software can interact with another through an agreed set of operations, inputs and outputs.

The term **API** is broader than web services. Browser features such as `setTimeout()` and `document.getElementById()` are also APIs: they expose capabilities that other code can call.

For a web API, a client sends a predefined request to a server. The server validates and processes that request, performs the required work, and returns a response.

An API acts as a contract between the client and the application. The client does not need to know the server's internal implementation; it needs to know the supported endpoints, methods, request format and response format.

### What is REST?

**REST** stands for **Representational State Transfer**.

REST is an **architectural style**, not a framework or a programming language. A REST-style API exposes resources and uses HTTP methods to operate on those resources.

For example:
- A **resource** might be a user, course, car or task.
- A resource is identified by a URL.
- HTTP methods describe the operation to perform on that resource.
- The server returns a **representation** of the resource. JSON is common, but responses can also contain XML, images, videos or other media. The `Content-Type` response header identifies the representation format. A common design recommendation is to return a URL pointing to a media file rather than embedding the media itself in the API response, but that is a design choice—not a REST requirement.

### Core REST ideas

The session highlights these important principles:

| Principle | Meaning |
|---|---|
| **Client–server architecture** | The client handles the user-facing application; the server owns data and business operations. They communicate through requests and responses. |
| **Statelessness** | Each request contains the information needed to understand and process it. The server does not rely on conversation state from a previous request to interpret the current one. |

**Statelessness does not mean the server stores no data.** The server can persist application data such as user records, orders or comments. It means the server does not depend on a history of the client's previous requests to interpret the current request. Information needed to identify the client or process a request—such as an authentication token or resource ID—must be provided with that request.
| **Uniform interface** | Resources are exposed and accessed through consistent conventions, such as resource URLs, HTTP methods and representations. |
| **Resource-oriented design** | Model the API around things (nouns), such as `/users` and `/courses`, rather than action names. |

These are the principles emphasized in this session. REST has additional architectural constraints, including cacheability and a layered system.

### Client–server request/response flow

A REST client sends an HTTP request to a REST server. The server processes it and returns an HTTP response, often with a JSON representation.

```text
Client
  |
  | HTTP request
  | Method + URL + Headers + optional Body
  v
REST API Server
  |
  | Process request / access resources
  |
  | HTTP response
  | Status + Headers + optional Body
  v
Client
```

The client and server are separate components. Either can evolve independently as long as they continue to honour the API contract.

### HTTP request structure

A typical HTTP/1.1 request contains:

1. **Request line:** HTTP method, request target (path/query) and protocol version.
2. **Headers:** Metadata such as accepted content types, authorization and content type.
3. **Blank line:** Separates headers from the optional message body.
4. **Body:** Data sent with requests such as POST or PUT; GET requests normally do not need a body.

Example shape:

```http
POST /api/v1/users HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "John",
  "email": "john@example.com"
}
```

### HTTP response structure

A typical HTTP/1.1 response contains:

1. **Status line:** Protocol version, status code and reason phrase.
2. **Headers:** Metadata such as content type, cache policy and content length.
3. **Blank line:** Separates headers from the optional message body.
4. **Body:** The returned resource representation or an error payload, when one is appropriate.

Example:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 101,
  "name": "John",
  "email": "john@example.com"
}
```

The status code communicates the outcome; the body carries the returned data or additional details.

### HTTP methods (verbs)

HTTP methods are applied to resources. Common methods used in REST APIs include:

| Method | Typical purpose | Example |
|---|---|---|
| **GET** | Retrieve a resource or collection; should not change server state. | `GET /users` |
| **HEAD** | Like GET, but returns headers without the response body. | `HEAD /users` |
| **POST** | Submit data, commonly to create a resource or trigger a processing operation. | `POST /users` |
| **PUT** | Replace a resource at a known URI, or create it there when the API supports that behaviour. | `PUT /users/10` |
| **DELETE** | Delete the identified resource. | `DELETE /users/10` |
| **PATCH** | Apply a partial modification to a resource. | `PATCH /users/10` |
| **OPTIONS** | Discover communication options supported for a resource or server; commonly used for CORS preflight. | `OPTIONS /users` |

Important method semantics:
- **GET is safe:** It is intended for retrieval, not for changing resource state.
- **PUT is idempotent:** Repeating the same replacement request has the same intended effect as performing it once.
- **DELETE is idempotent by semantics:** Repeating the request does not further change the intended final state, even though the response code may differ.
- **PUT is not safe:** It changes or creates the target resource even though repeating the same PUT has the same intended effect.

**PUT supplies the representation the target resource should have.** It can replace an existing resource, or create one at the target URI when the API supports that behaviour.

Example: if `/items/1` currently has the name `"XYZ"`, a PUT that sets its name to `"ZZZ"` changes server state. Repeating the same PUT leaves the name as `"ZZZ"`; it does not create another copy.
- **DELETE is not safe:** It changes server state even though it is idempotent.
- **HEAD is safe and idempotent:** It returns the headers that a corresponding GET would return, without the body.
- **OPTIONS is safe and idempotent:** It asks about the communication options supported by a target resource or server.
- **POST is not idempotent by default:** Repeating a POST may create duplicate resources or trigger the same operation again.
- **PATCH idempotency depends on the patch:** Setting a field to a fixed value can be idempotent; incrementing a counter is not.

- **POST is not generally idempotent:** Repeating a create request may create multiple resources unless the API implements deduplication or an idempotency mechanism.
- **PATCH is not guaranteed to be idempotent:** Whether repeating a patch has the same effect depends on the patch operation and API design.
- **Cacheable:** Some HTTP responses can be stored and reused under applicable caching rules; this is separate from whether a method is safe or idempotent.
- **OPTIONS** asks about communication options for a target resource or server. One common use is a **CORS preflight** request; it is not simply an availability check.

Do not use GET to activate, deactivate, create or delete something. State-changing operations should use an appropriate method such as POST, PUT or DELETE.



### Safety, idempotency and retry protection

**Safety** and **idempotency** describe different HTTP method properties:

- A **safe** method is intended to retrieve or describe information, not change application state.
- An **idempotent** method has the same intended effect on server state whether it is performed once or repeated.

A request can change data and still be idempotent. For example, a PUT that sets `/items/1` to have the name `"ZZZ"` changes state, but repeating the same PUT leaves the name as `"ZZZ"`. A second DELETE may return a different status because the resource is already gone, but the intended final state remains unchanged.

| Method | Safe? | Idempotent? | Why |
|---|---:|---:|---|
| GET | Yes | Yes | Retrieves a representation without intending to change resource state. |
| HEAD | Yes | Yes | Retrieves the headers corresponding to GET without the body. |
| OPTIONS | Yes | Yes | Describes available communication options. |
| PUT | No | Yes | Replaces the target representation with the supplied representation. |
| DELETE | No | Yes | Repeated deletion does not further change the intended final state. |
| POST | No | Usually no | Repeating a create request can create multiple resources. |
| PATCH | No | Depends | The effect depends on the particular patch operation. |

For PATCH:
- Setting `gender` to a fixed value such as `"female"` is typically idempotent.
- Incrementing a view count by one is not idempotent; repeating the patch increments it again.

### Duplicate requests and idempotency keys

Retries are especially important for payments, purchases, subscriptions and other operations that create records or trigger charges. A client may not receive the response and cannot know whether the original request succeeded.

An **idempotency key** is a unique identifier sent with a request so the server can recognize retries of the same intended operation and avoid performing it more than once. The server needs to store and validate the key and associate it with the operation's result; merely sending a key does not provide protection unless the server implements this logic.

Idempotency does not mean rejecting every future request of the same type. It means recognizing retries of the same logical operation.

### Resource IDs

A **resource ID** identifies a whole resource or record, such as a database row with a unique ID. PUT and DELETE commonly use a resource ID to specify which record should be changed or removed. It is not simply a JSON key–value pair.

### Resource and endpoint naming

Prefer **nouns, not verbs**, in resource paths. The HTTP method already communicates the operation.

| Purpose | Method | Avoid | Prefer |
|---|---|---|---|
| Retrieve users | GET | `/getAllUsers` | `/users` |
| Create a user | POST | `/createUser` | `/users` |
| Delete user 10 | DELETE | `/deleteUser` | `/users/10` |
| Get user 11's balance | GET | `/getUserBalance` | `/users/11/balance` |

Use consistent **plural resource names**:
- Prefer `/users` over `/user`.
- Prefer `/cars` over `/car`.

Use **sub-resources** to represent relationships:

```http
GET /cars/711/drivers
GET /cars/711/drivers/4
```

The first endpoint retrieves the drivers associated with car 711. The second retrieves driver 4 within that car's context.

Use query parameters for filtering, sorting or searching a collection, not as hidden commands to change state. For example, `GET /users?role=admin` can filter users; it should not update a user's role.

A common convention is to put search or filtering criteria in a `GET` URL and submitted data in a request body. Query parameters are not exclusive to GET, and many methods can have bodies.

HTTP does not define general semantics for content in a GET request. Clients generally should not send a GET body unless the origin server has explicitly indicated support; servers and intermediaries may handle it differently.

### Endpoint structure and versioning

A REST endpoint can be understood as a combination of protocol, host, port, application/base path, version, resource and optional identifier.

Example:

```text
http://localhost:9999/restfulservices/v1/users/123
|----| |---------| |--| |----------------| |-| |---| |---|
scheme   host      port   base path        ver resource id
```

- **Protocol/scheme:** `http` or `https`.
- **Host:** Domain name or host address, such as `localhost`.
- **Port:** The listener port, such as `9999`.
- **Base path/application context:** A prefix used by the application, such as `/restfulservices`.
- **Version:** An API version such as `v1`.
- **Resource:** A noun such as `users`.
- **Identifier:** A specific resource ID such as `123`.

Versioning helps evolve an API while allowing existing clients to continue using a compatible version.

### URL path and query string

A **URL (Uniform Resource Locator)** identifies how to locate a resource. Common components include:
- **Scheme/protocol:** `http` or `https`.
- **Host:** A domain or host name, such as `localhost` or `example.com`.
- **Port:** The port used to connect to the service.
- **Path:** The resource route, such as `/v1/courses`.
- **Query string:** Optional key–value criteria beginning after `?`.

Example:

```text
/users?gender=male
```

Here, `/users` is the path and `gender=male` is a query parameter. The path stays the same while the full URL changes for different filter values.

A **path parameter** identifies a particular resource within the route, such as `/users/42`; a **query parameter** commonly filters or searches a collection, such as `/users?gender=male`.


### Express request parameters

In Express, values from the URL can be read from different request properties:

| Property | Source | Example |
|---|---|---|
| `req.params` | Named parameters in the route path | `GET /users/:id` → `req.params.id` |
| `req.query` | Query string after `?` | `GET /users?role=admin` → `req.query.role` |
| `req.body` | Request message body | JSON sent with POST or PUT; requires body-parsing middleware such as `express.json()` |

Example:

```js
const express = require("express");
const app = express();

app.use(express.json());

app.get("/users/:id", (req, res) => {
  res.json({
    userId: req.params.id,
    roleFilter: req.query.role
  });
});

app.post("/users", (req, res) => {
  res.status(201).json(req.body);
});

app.listen(3000);
```

For `GET /users/42?role=admin`, `req.params.id` is `"42"` and `req.query.role` is `"admin"`.

### API architectural styles

REST is one way to design an API. Other common styles solve similar communication problems using different models:

| Style | Organising idea | Typical characteristics |
|---|---|---|
| **REST** | Resources and representations | Uses resource URLs and HTTP methods; commonly JSON, but not limited to JSON. |
| **SOAP** | Structured message exchange | XML-based protocol with a formal envelope and defined messaging conventions. |
| **RPC** | Remote procedure/function calls | Client invokes named operations or procedures on a remote system. |
| **GraphQL** | Schema and typed queries | Client requests the fields it needs through a schema-driven API, commonly via one endpoint. |

Choose an API style based on the integration requirements, tooling, ecosystem and interaction model—not simply because one style is newer.

### HTTP status codes and API error handling

Use a status code that matches the outcome of the request:
- **200 OK:** A successful request with a response representation.
- **201 Created:** A resource was created.
- **204 No Content:** The request succeeded and no response body is returned.
- **400 Bad Request:** The request is invalid.
- **401 Unauthorized:** Authentication is missing or invalid.
- **403 Forbidden:** The caller is authenticated or identified but not allowed to perform the operation.
- **404 Not Found:** The requested resource does not exist.
- **500 Internal Server Error:** An unexpected server-side failure occurred.

Do not return **200 OK** for an operation that failed just because the body contains an error message. The HTTP status should communicate failure accurately.

A **500 response can legitimately contain a JSON error body** with a safe error code or message. The anti-pattern is a mismatch—for example, returning a success-shaped payload while using a server-error status, or returning 200 for a failed operation. Do not expose stack traces or sensitive implementation details to clients.

### Express as a REST API framework

**Express** provides a lightweight way to create HTTP servers and define REST endpoints on top of Node.js.

- The Node.js `http` module can create a server directly, but you handle method/path checks, response headers, status codes and routing yourself.
- Express provides route declarations such as `app.get()`, `app.post()`, `app.put()` and `app.delete()`, plus middleware support.
- Express still runs on Node.js; it does not replace the Node.js runtime.

For example:

```js
const express = require("express");
const app = express();

app.use(express.json());

app.get("/courses", (req, res) => {
  res.status(200).json([]);
});

app.post("/courses", (req, res) => {
  res.status(201).json(req.body);
});

app.listen(3000);
```

**Key takeaway:** Design REST APIs around resources, use HTTP methods according to their semantics, keep endpoint naming consistent, and return status codes that accurately describe the result.

### Routes, endpoints and responses

A **route** matches an HTTP method and a path, then runs a handler. A route is also called an **endpoint** or **API endpoint**. An endpoint is therefore identified by its method and path together.

```js
const express = require("express");
const app = express();

const port = 8089;

app.get("/", (req, res) => {
  res.send("Hello World Express");
});

app.listen(port, () => {
  console.log(`Express is running at port ${port}`);
});
```

- `app.get("/", ...)` handles GET requests to `/`.
- Route handlers receive request and response objects.
- Express provides method-specific routes such as `app.get()`, `app.post()`, `app.put()` and `app.delete()`.
- A GET route does not automatically handle POST or DELETE requests.

If no route matches, Express returns **404 Not Found** by default. A **405 Method Not Allowed** can be used when the path is known but the requested method is not supported; Express does not automatically turn every method mismatch into 405, so an application may need to implement that behaviour deliberately.

A response status must accurately describe the result. Returning **200 OK** when the requested operation was not fulfilled can mislead the client into treating a failure as success. For an unsuccessful request, select an appropriate status and provide a useful response body when appropriate:

```js
res.status(404).send("Not found");
```


To run a project whose start script is configured, use `npm run start`. If the script runs `node index.js`, the file can also be started directly with `node index.js`.

### JSON request and response bodies

An HTTP body is text or bytes, not a JavaScript object directly. To send an object as JSON, serialize it with **`JSON.stringify()`**. The **`Content-Type`** header tells the receiver how to interpret the body.

```js
fetch(url, {
  method: "POST",
  headers: {
    "Content-Type": "application/json"
  },
  body: JSON.stringify(payload)
});
```

In a Node.js HTTP server, `response.end()` expects a string or supported byte data, not a plain JavaScript object:

```js
res.setHeader("Content-Type", "application/json");
res.end(JSON.stringify(payload));
```

Express provides `res.json(payload)` for this common task. It serializes the payload, sets the JSON content type and sends the response:

```js
res.json(payload);
```

> **Remember:** The payload is the data; a header is metadata describing that data.

### Query parameters and collection filtering

**Query parameters** are key–value pairs in the URL's query string, which begins after `?`. They are useful for searching or filtering a collection without changing the endpoint path.

```text
/users?gender=male
```

In Express, the query is available through `req.query`:

```js
const searchedGender = req.query.gender;

const filteredUsers = users.filter(
  user => user.gender === searchedGender
);
```

A filter with no matches returns an empty collection. “Get all” is not a separate HTTP method: GET is the method, while “get all” describes one possible use of it.

A **path parameter** identifies a resource in the route itself, such as `/users/42`; a query parameter often filters the collection, such as `/users?gender=male`.


---

## Why Backend Development Matters

Backend development is important because it powers the core services and operations that applications depend on.

- **Scalability:** Well-architected backend systems can handle growth in users, requests and data.
- **Security:** Proper backend development helps protect user data through authentication, authorization, validation and other security controls.
- **User Experience:** A fast and reliable backend contributes to a smooth user experience.
- **Functionality:** Backend systems enable key features such as user authentication, data processing, database operations and real-time communication.

**Key takeaway:** A strong backend makes an application scalable, secure, reliable and capable of delivering its core features.

## Node.js Ecosystem and Modules

### Why use a framework?

Writing everything with core Node.js APIs can become **verbose** and **error-prone** as an application grows.

Frameworks provide common application building blocks:

- **Routing:** Maps HTTP methods and URL paths to the code that handles a request.
- **Middleware:** Runs reusable logic during the request–response cycle, such as logging, authentication and parsing request bodies.
- **Error handling:** Provides patterns for handling errors and sending consistent responses.

### Express preview


**Express** is a popular web framework for Node.js. It makes defining routes and handling HTTP requests straightforward.

```js
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Hello from Express");
});

app.listen(3000);
```

Here:
- `express()` creates an Express application.
- `app.get("/", ...)` registers a handler for GET requests to the root path.
- `req` represents the incoming request, and `res` is used to send the response.
- `app.listen(3000)` starts the server listening on port 3000.

**Key idea:** Express uses the underlying Node.js runtime and HTTP capabilities, while providing a cleaner application structure.

## Express.js and JWT Authentication

### Node.js concepts — definitions

| Concept | Definition |
|---|---|
| Node.js | JavaScript runtime built on Chrome's V8 engine. |
| npm | Package manager commonly used to install and manage Node.js dependencies. |
| package.json | Project metadata, scripts and dependency declarations. |
| require() / import | Module-loading syntax: require() is CommonJS; import is ECMAScript Modules (ESM). |
| module.exports | Exposes values from a CommonJS module. |
| fs module | Built-in Node.js module for file-system operations. |
| path module | Built-in module for joining, parsing and resolving file-system paths. |
| Event Loop | Mechanism that coordinates eligible callbacks and asynchronous work. |
| Callback | A function passed to another function to be called later or when an operation completes. |
| Promise | Object representing the eventual fulfillment or rejection of an asynchronous operation. |
| async / await | Syntax for writing Promise-based asynchronous code in a sequential style. |

Example of CommonJS module exports:

    // math.js
    function add(a, b) {
      return a + b;
    }

    module.exports = { add };

    // app.js
    const { add } = require('./math');
    console.log(add(2, 3));

ESM equivalent:

    // math.js
    export function add(a, b) {
      return a + b;
    }

    // app.js
    import { add } from './math.js';
    console.log(add(2, 3));

### Express.js concepts — definitions

| Concept | Definition |
|---|---|
| Express.js | Web framework for building web applications and APIs on Node.js. |
| Middleware | Function in the request–response pipeline that can inspect/change request or response, end the response, or call next(). |
| Routing | Maps an HTTP method and URL path to a handler. |
| app.get() / app.post() | Registers handlers for GET and POST requests. |
| req (Request) | Contains request information such as params, query, body and headers. |
| res (Response) | Provides methods to send a response, set status and headers, or return JSON. |
| next() | Passes control to the next middleware or route handler; next(error) passes an error to error handling middleware. |
| app.use() | Registers middleware for matching requests. |
| Router | Modular route handler created with express.Router(). |
| CORS | Browser-enforced cross-origin response policy configured by the server using HTTP headers. |
| express.json() | Built-in middleware that parses incoming JSON request bodies into req.body. |
| body-parser | Middleware package historically used for parsing request bodies; Express includes common JSON and URL-encoded parsers. |
| Error handling middleware | Middleware with four parameters: err, req, res and next. |
| Static files | Files served directly, commonly using express.static(). |

### Basic Express server

    const express = require('express');
    const app = express();

    app.use(express.json());

    app.get('/', (req, res) => {
      res.send('Hello, Express!');
    });

    const PORT = process.env.PORT || 3000;

    app.listen(PORT, () => {
      console.log('Server is running on port ' + PORT);
    });

### Middleware chaining

Middleware runs in the order in which it is registered. A middleware can call next() to continue, send a response to finish the request, or call next(error) to pass an error onward.

    const express = require('express');
    const app = express();

    function requestLogger(req, res, next) {
      console.log(req.method, req.url);
      next();
    }

    function checkApiKey(req, res, next) {
      if (req.get('x-api-key') !== process.env.API_KEY) {
        return res.status(401).json({ message: 'Invalid API key' });
      }

      next();
    }

    app.use(requestLogger);

    app.get('/private', checkApiKey, (req, res) => {
      res.json({ message: 'Access granted' });
    });

Middleware order is important. Register body parsers and general request middleware before routes that depend on them. Register error-handling middleware after routes.

### Express Router

Router lets you group related endpoints in a separate module.

    // routes/users.js
    const express = require('express');
    const router = express.Router();

    router.get('/', (req, res) => {
      res.json([{ id: 1, name: 'Alex' }]);
    });

    router.get('/:id', (req, res) => {
      res.json({ id: req.params.id });
    });

    module.exports = router;

    // app.js
    const userRoutes = require('./routes/users');
    app.use('/api/users', userRoutes);

The route paths above become /api/users and /api/users/:id.

### Express body parsing, CORS and static files

    app.use(express.json());
    app.use(express.urlencoded({ extended: true }));

- express.json() parses JSON request bodies.
- express.urlencoded() parses URL-encoded form bodies.
- For common JSON parsing, the built-in express.json() is sufficient; installing body-parser separately is usually unnecessary.
- CORS configuration controls which browser origins may read responses. It is not an authentication or authorization mechanism.
- express.static('public') serves files from the public directory.

Example CORS setup (install the cors package first):

    const cors = require('cors');

    app.use(cors({
      origin: 'https://app.example.com',
      methods: ['GET', 'POST', 'PUT', 'DELETE'],
      allowedHeaders: ['Content-Type', 'Authorization']
    }));

Choose allowed origins deliberately. Avoid combining wildcard origins with credentialed requests.

### Express asynchronous routes and error handling

An asynchronous route can use try/catch and pass failures to the central error handler with next(error).

    app.get('/items', async (req, res, next) => {
      try {
        const items = await itemService.getAll();
        res.json(items);
      } catch (error) {
        next(error);
      }
    });

Error-handling middleware has four parameters and should be registered after routes:

    app.use((err, req, res, next) => {
      console.error(err);

      if (res.headersSent) {
        return next(err);
      }

      res.status(500).json({
        message: 'Internal server error'
      });
    });

Do not send stack traces or sensitive internal details to clients in production.

### Common Express ecosystem concepts

| Concept | Definition |
|---|---|
| JWT (JSON Web Token) | Compact token format that can carry signed claims between a client and server. |
| Rate limiting | Restricts request frequency, commonly by client IP or authenticated identity, to reduce abuse. |
| Helmet | Middleware that sets security-related HTTP headers. |
| Environment variables | Values provided through the process environment, commonly accessed with process.env. |
| dotenv | Development utility that loads values from a .env file into process.env. |
| Logging (Morgan / Winston) | Morgan is commonly used for HTTP request logging; Winston is a general-purpose application logger. |
| Clustering | Runs multiple Node.js worker processes so work can use more than one CPU core. |
| Nodemon | Development utility that restarts a Node.js process when watched files change. |
| File uploading (Multer) | Express middleware for handling multipart/form-data file uploads. |
| MongoDB / Mongoose | Mongoose is an object data modeling library commonly used to define schemas and interact with MongoDB. |
| API versioning | Organizes API contracts by version, for example /api/v1/users. |

For file uploads, validate size and file type on the server, generate safe storage names and avoid trusting the filename or MIME type supplied by a client.

## JWT Authentication

### JWT concepts — definitions

| Concept | Definition |
|---|---|
| JWT | Compact, self-contained token format for carrying claims between parties. |
| Access token | Short-lived token sent by a client when calling a protected API. |
| Secret key | Server-held key used to sign and verify a symmetric JWT; it must not be exposed to clients. |
| Payload | Part of a JWT containing claims such as a subject or expiry. It is encoded, not encrypted by default. |
| jsonwebtoken | Common Node.js package used to sign and verify JWTs. |
| Token creation | jwt.sign(payload, secret, options) creates a signed token. |
| Token verification | jwt.verify(token, secret, options) verifies the signature and relevant claims. |
| Authentication middleware | Middleware that validates the bearer token and attaches verified identity/claims to the request. |
| Login flow | Client sends credentials; server verifies them and returns an access token. |
| Logout | Client discards its token; a stateless access token remains valid until expiry unless the server also implements revocation. |
| Refresh token | Longer-lived credential used to obtain new access tokens; protect it and implement rotation/revocation where used. |

A typical JWT contains three Base64URL-encoded parts: header, payload and signature. The payload is not encrypted. Do not place passwords, secrets or other sensitive information in it.

### JWT request flow

1. Client sends username and password to the login endpoint over HTTPS.
2. Server finds the user and compares the supplied password with the stored password hash.
3. Server signs a short-lived access token and returns it to the client.
4. Client sends the token on protected requests using Authorization: Bearer <token>.
5. Authentication middleware verifies the token and makes its verified claims available to the route.
6. The route checks authorization/permissions before returning protected data.

### JWT authentication example with Express

Install the packages:

    npm install express jsonwebtoken bcryptjs

The example below creates a temporary in-memory demo user with a password hash generated at startup. In a real application, load the user and stored password hash from a database. Set JWT_SECRET to a strong random secret and DEMO_PASSWORD before starting the server.

    const express = require('express');
    const jwt = require('jsonwebtoken');
    const bcrypt = require('bcryptjs');

    const app = express();
    app.use(express.json());

    const JWT_SECRET = process.env.JWT_SECRET;

    if (!JWT_SECRET) {
      throw new Error('JWT_SECRET environment variable is required');
    }

    async function startServer() {
      const demoPassword = process.env.DEMO_PASSWORD;

      if (!demoPassword) {
        throw new Error('DEMO_PASSWORD environment variable is required');
      }

      // Demo-only in-memory user. A real app should retrieve this from a database.
      const users = [{
        id: 1,
        username: 'admin',
        passwordHash: await bcrypt.hash(demoPassword, 12)
      }];

      app.post('/login', async (req, res, next) => {
        try {
          const { username, password } = req.body || {};

          if (typeof username !== 'string' || typeof password !== 'string') {
            return res.status(400).json({ message: 'Username and password are required' });
          }

          const user = users.find(item => item.username === username);

          // Use the same generic message for unknown users and incorrect passwords.
          if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
            return res.status(401).json({ message: 'Invalid credentials' });
          }

          const accessToken = jwt.sign(
            { sub: String(user.id) },
            JWT_SECRET,
            {
              algorithm: 'HS256',
              expiresIn: '15m'
            }
          );

          return res.json({
            accessToken,
            tokenType: 'Bearer',
            expiresIn: 900
          });
        } catch (error) {
          return next(error);
        }
      });

      function authMiddleware(req, res, next) {
        const authorization = req.get('Authorization') || '';
        const parts = authorization.split(' ');

        if (parts.length !== 2 || parts[0] !== 'Bearer' || !parts[1]) {
          return res.status(401).json({ message: 'Bearer token is required' });
        }

        try {
          req.user = jwt.verify(parts[1], JWT_SECRET, {
            algorithms: ['HS256']
          });

          return next();
        } catch (error) {
          return res.status(401).json({ message: 'Invalid or expired token' });
        }
      }

      app.get('/dashboard', authMiddleware, (req, res) => {
        res.json({
          message: 'Welcome to the dashboard',
          userId: req.user.sub
        });
      });

      // Register this after routes so errors are handled centrally.
      app.use((err, req, res, next) => {
        console.error(err);

        if (res.headersSent) {
          return next(err);
        }

        res.status(500).json({ message: 'Internal server error' });
      });

      const port = process.env.PORT || 3000;

      app.listen(port, () => {
        console.log('Server running on port ' + port);
      });
    }

    startServer().catch(error => {
      console.error('Server startup failed:', error);
      process.exit(1);
    });

### Testing the JWT example

1. Set JWT_SECRET to a strong, randomly generated secret and DEMO_PASSWORD to a demo password in the server environment.
2. Start the Node.js server.
3. Send POST /login with JSON containing username and password.
4. Copy the accessToken from the response.
5. Call GET /dashboard with the header Authorization: Bearer <accessToken>.
6. Try a missing, malformed or expired token and confirm that the API rejects it.

### JWT security reminders

- Use HTTPS for login and token-bearing API calls.
- Keep the signing secret on the server; never put it in frontend code or source control.
- Use short-lived access tokens and validate expiry/signature on every protected request.
- Allow only the expected signing algorithm when verifying tokens.
- A valid token proves the token's claims were signed; it does not automatically mean the user is authorized for every action.
- Return 401 for missing or invalid authentication. Use 403 when an authenticated user lacks permission.
- Deleting a token on the client is not server-side revocation. Use short expiries and, when the application needs it, a revocation/denylist or a properly managed refresh-token design.
- Avoid storing sensitive data in the JWT payload because it is readable by anyone holding the token.

### NPM ecosystem

**NPM** stands for **Node Package Manager**. It is commonly used to:

- **Install libraries** that provide reusable functionality.
- **Manage dependencies** required by a project.
- **Share code** through published packages.

Common commands:

```bash
npm install
npm install express
```

- `npm install` installs the dependencies declared by the project.
- `npm install express` installs Express and records it as a project dependency by default.

### package.json — project identity

The `package.json` file describes a Node.js project and its metadata, scripts and dependencies. It can also declare an **entry point**, such as `index.js`; that file must exist if the project is expected to start from it.

Example:

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.0"
  }
}
```

In this example:
- `name` identifies the project.
- `version` specifies the project version.
- `dependencies` lists packages required by the application.
- `^4.18.0` is a semantic-version range that permits compatible updates within the same major version, subject to the package's version rules.

### Modules in Node.js

Node.js uses **modules** to organize code into reusable files. With CommonJS, a module can expose functionality using `module.exports` and another file can load it using `require()`.

#### Exporting

`math.js`:

```js
module.exports.add = (a, b) => a + b;
```

#### Importing

Another file:

```js
const math = require("./math");

console.log(math.add(2, 3)); // 5
```

- `module.exports` exposes values or functions from the current CommonJS module.
- `require("./math")` loads the local module.
- The returned object is assigned to `math`, so the exported function can be called as `math.add()`.

#### CommonJS and ECMAScript modules (ESM)

Node.js supports two module systems:

- **CommonJS:** Uses `require(...)` and `module.exports`.
- **ECMAScript modules (ESM):** Uses `import` and `export`.

ESM example:

```js
// math.js
export const add = (a, b) => a + b;

// app.js
import { add } from "./math.js";

console.log(add(2, 3));
```

For `.js` files, a project can identify itself as an ES-module project by setting `"type": "module"` in `package.json`. CommonJS projects can use `require()` and `module.exports`. Follow the module system configured for the project rather than mixing syntax without understanding the configuration.




## Dependencies, Lockfiles and Versioning

### Initialize a project and install packages

Use npm to initialize a Node.js project:

```bash
npm init
```

This interactively asks for project details such as the name, version, description, entry point and author, then creates `package.json`.

Install Express using either command:

```bash
npm install express
npm i express
```

Both commands install Express and its dependencies into `node_modules`, and record Express as a project dependency by default.

### Runtime and development dependencies

- **Dependencies** are packages needed by the application at runtime.
- **Development dependencies** are packages used for development tasks such as testing, linting, building or automatic restarts.

**Nodemon** watches files and restarts the Node.js process when it detects a change. It is a development convenience, not a runtime requirement or hot module replacement (HMR).

Install it as a development dependency:

```bash
npm install --save-dev nodemon
```

Add a script to `package.json`:

```json
{
  "scripts": {
    "start": "nodemon index.js"
  }
}
```

Run the script with:

```bash
npm run start
```

If the start script is configured to run `node index.js`, you can also start the application directly:

```bash
node index.js
```

Nodemon restarts the process after file changes; it is not HMR, which updates modules without simply restarting the whole process.

### package.json and package-lock.json

- **`package.json`** stores project metadata, scripts and direct dependency declarations, including requested version ranges.
- **`package-lock.json`** records the specific dependency tree resolved for an install, including **transitive dependencies**—packages required by the packages selected directly.

The lockfile can include resolved package versions, dependency relationships, integrity values, license information and funding links. It helps make installs reproducible, but it does not make every dependency upgrade safe or compatible.

An **integrity** value is a checksum used to check whether downloaded package contents match the expected content. It can help detect corruption or unexpected content changes relative to the lockfile, but it does **not** prove that a package is trustworthy or free of malicious code.

The license describes permissions and conditions for using the software. A funding URL lets users support package maintainers. The lockfile should not be treated as an ordinary hand-edited list; dependency changes should follow the package-management workflow and be tested.

### Semantic versioning

A version such as `5.3.1` follows this convention:

```text
MAJOR.MINOR.PATCH
```

- **Major** (`5`): may contain incompatible or breaking changes.
- **Minor** (`3`): adds functionality intended to remain backward compatible.
- **Patch** (`1`): contains backward-compatible bug fixes.

**Backward compatibility** means existing clients and payloads continue to work after a change. Adding a new optional field may be compatible; making a previously optional field required can break existing clients.

A feature may be **deprecated** to signal that it could be removed later. Deprecation is not the same as immediate removal. Removing supported behaviour is generally a breaking change.

### Dependency version ranges

For a version such as `5.3.1`:

| Specifier | Typical range |
|---|---|
| `^5.3.1` | `>=5.3.1` and `<6.0.0` |
| `~5.3.1` | `>=5.3.1` and `<5.4.0` |
| `5.3.1` | Exactly `5.3.1` |

- The **caret (`^`)** generally permits compatible updates before the next major version.
- The **tilde (`~`)** generally permits patch updates within the same minor version.
- A bare version requests that exact version in the manifest.

The `package.json` may declare a range, while `package-lock.json` records the exact resolved versions used by the install.

### Dependency trees and updates

A project may depend directly on Express, while Express depends on other packages. Those **transitive dependencies** affect whether the project installs, runs and remains secure.

Updating one package can cause compatibility problems if a newer version does not work with the version of its parent package. Test dependency changes against the wider dependency tree instead of considering one package in isolation. A newer release may contain a bug fix or security fix, but “newest” does not automatically mean “compatible”.

**Key takeaway:** Use the package manifest to declare dependencies and ranges, the lockfile to keep installs reproducible, and tests to validate changes across the dependency tree.

## Private Package Registries

The public npm registry provides a large ecosystem of packages. Some organizations configure an **internal registry** or repository manager, such as **Nexus**. An internal registry may proxy or cache public packages while allowing the organization to control which packages or versions are available.

A registry is commonly configured in an **`.npmrc`** file. In a corporate setup, its `registry` setting points npm to the organization's registry instead of directly to the public npm registry. If the configured registry is unavailable or does not contain the requested package, installation can fail.

Organizations may require teams to request packages through an internal process. Security or platform teams can review packages and decide which versions are approved, particularly where teams cannot fetch dependencies directly from the public internet.

**An internal registry supports governance, but does not guarantee every dependency is safe.** Follow the organization's approval process and validate dependency changes. Do not change someone else's registry configuration casually; first verify that the configured registry is trusted and reachable.

**Key takeaway:** Registry choice is also about who reviews, approves and supplies the dependencies your project installs.

### When is Node.js a good choice?

Node.js is commonly suitable for:

- **REST APIs** that handle HTTP requests and responses.
- **Microservices** that expose focused backend capabilities.
- **Real-time applications** such as chat and live updates.
- **I/O-heavy workloads** that spend much of their time waiting for database, file or network operations.

### When might Node.js be less suitable?

Node.js is not automatically the best choice for every workload:

- **Heavy CPU-bound tasks** can occupy the JavaScript thread and delay other work.
- **Long-running computations** should not run synchronously on the event-loop thread if they prevent the application from responding promptly.

CPU-intensive work can be moved to mechanisms such as **worker threads** or separate services, depending on the workload.

**Key takeaway:** Node.js is especially effective for I/O-heavy backend applications. Frameworks such as Express, npm packages and modules help organize and extend those applications; CPU-heavy work needs a different execution strategy.



## Express Middleware: Request Logging

Middleware is a function that can inspect or modify the request and response objects, end the response, or pass control to the next middleware using `next()`.

A request-logging middleware can measure elapsed time with `Date.now()` and listen for the response `finish` event:

```js
const logMiddleware = (req, res, next) => {
  const start = Date.now();

  res.on("finish", () => {
    const durationMs = Date.now() - start;
    console.log(`${req.method} ${req.originalUrl} - ${durationMs} ms`);
  });

  next();
};
```

Register it with `app.use(logMiddleware)` before route handlers so it observes those requests. `res.on("finish")` runs when the response has been handed off for sending. For aborted connections, consider also listening for the response `close` event and distinguishing whether the response finished.
