# Node.js Revision Handbook

A quick brush-up of Node.js concepts. Focus especially on the **bold technical terms** and practise explaining them in your own words.

**Topics covered:** JavaScript runtimes, Node.js modules, event-driven architecture, non-blocking I/O, processes and scaling, OS and hardware basics, HTTP servers, ports, filesystem and Buffers, REST APIs, HTTP method semantics, Express and status codes.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Node.js Runtime and Async I/O](#nodejs-runtime-and-async-io) | Runtime vs language/framework/server, V8, event-driven architecture, non-blocking I/O, event loop and asynchronous patterns. |
| [Runtime, Processes and Scaling](#runtime-processes-and-scaling) | JavaScript runtime vs engine, Node system APIs, event-loop blocking, libuv, processes, clustering and load balancing. |
| [HTTP Server and Networking](#http-server-and-networking) | Core HTTP server, ports, localhost, URL routing and local testing. |
| [OS and Filesystem APIs](#os-and-filesystem-apis) | OS/process metrics, filesystem paths, Buffer, UTF-8 and streams. |
| [HTTP Transport and Method Semantics](#http-transport-and-method-semantics) | REST statelessness, safe/idempotent methods, idempotency keys, TCP, TLS and UDP. |
| [JSON and Express Workflow](#json-and-express-workflow) | Routes, endpoints, request/response JSON, query filtering, status codes and project startup. |
| [Express.js Concepts and Middleware](#expressjs-concepts-and-middleware) | Middleware, routing, routers, common Express tools and API security. |
| [JWT Authentication](#jwt-authentication) | Tokens, login flow, verification middleware and security reminders. |
| [Dependency Management](#dependency-management) | npm init/install, Nodemon, package.json, lockfiles, transitive dependencies, SemVer and private registries. |
| [REST APIs and Express](#rest-apis-and-express) | REST principles, HTTP methods, endpoints, request parameters, status codes, API styles and error handling. |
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
| `setTimeout()` | Schedules a callback in the timers phase after a minimum delay; not an exact timer. |
| `setImmediate()` | Schedules a callback in the check phase, after the poll phase. |
| `process.nextTick()` | Runs after the current operation, before the event loop continues; recursive use can starve I/O. |
| **Microtask** | Promise handlers and `queueMicrotask()` callbacks; processed before the event loop proceeds to other phases. |
| **Node queue order (CommonJS)** | After current JS: next-tick queue, then Promise/`queueMicrotask` queue; ESM top-level ordering can differ. |
| **Callback** | A function passed to another function to be called later. |
| **Promise** | Represents the eventual fulfillment or rejection of an asynchronous operation. |
| **async/await** | Syntax for writing Promise-based asynchronous code in a sequential style. |

### Node.js scheduling

| API | Where it runs | Recall |
|---|---|---|
| `setTimeout(fn, ms)` | Timers phase | After the minimum delay; exact timing is not guaranteed. |
| `setImmediate(fn)` | Check phase | After the poll phase. |
| `process.nextTick(fn)` | Next-tick queue | After the current operation, before the event loop continues. |
| Promise `.then()` / `queueMicrotask()` | Microtask queue | Runs after the current operation; before the event loop moves to another phase. |

- `setTimeout(0)` vs `setImmediate()` from the main module: order is not guaranteed.
- Inside an I/O callback: `setImmediate()` runs before a `setTimeout(0)` scheduled there.
- In CommonJS, Node drains `process.nextTick()` before Promise microtasks. ES module top-level ordering can differ.
- Recursive `process.nextTick()` can starve I/O. Current Node.js docs mark it **Legacy**; prefer `queueMicrotask()` for most userland use cases.

### Most Important Concept

**Event-Driven, Non-Blocking I/O**

Remember the flow:

1. Start a slow I/O task.
2. Continue doing other JavaScript work.
3. The I/O operation completes.
4. Its callback or Promise continuation becomes ready.
5. The event loop schedules the JavaScript continuation.

**Key point:** `await` pauses the current async function until its Promise settles; it does not block the entire JavaScript thread.

#


## Runtime, Processes and Scaling

### Quick Revision

| Concept | Remember |
|---|---|
| **JavaScript language** | Defines syntax and language behaviour; it does not itself provide browser or server APIs. |
| **V8** | JavaScript engine used by Chrome and Node.js. |
| **Node.js / Bun** | JavaScript runtimes. Performance depends on workload and setup. |
| **Express / NestJS** | Frameworks commonly used to build Node.js applications. |
| **Host API** | Runtime/browser capability exposed to JavaScript, such as DOM, filesystem or HTTP APIs. |
| **Server** | A computer or software system that provides a service to clients. |
| **NIC** | Network interface card that provides network connectivity. |
| **Process** | Running program with its own memory/resource context. |
| **Thread** | Execution path within a process; has its own call stack. |
| **Event-loop blocking** | Synchronous CPU-heavy JavaScript prevents that process from handling other JS callbacks. |
| **libuv** | Library used by Node.js for event-loop and OS integration. |
| **libuv thread pool** | Default size is 4; used by selected async operations, not one thread per request. |
| **Cluster / PM2** | Ways to run/manage multiple Node.js processes. |
| **Load balancer** | Distributes incoming requests across processes or servers. |
| **IPC** | Communication between separate processes. |
| **Context switch** | OS switches execution from one process/thread to another; has overhead. |

**Scaling reminder:** A Node process handles I/O concurrency well, but long synchronous CPU work blocks its event loop. Multiple processes can use more cores, but they have separate memory.

### Mind Map: Node Runtime and Scaling

```text
Node.js
├── Runtime
│   ├── V8 engine
│   ├── Host APIs / built-in modules
│   └── Frameworks: Express / NestJS
├── Process
│   ├── Main JS thread + event loop
│   ├── Async I/O
│   ├── CPU-heavy sync work blocks callbacks
│   └── libuv thread pool (default 4)
└── Scaling
    ├── Multiple processes: cluster / PM2
    ├── Load balancer
    └── IPC or external shared data
```

## HTTP Server and Networking

### Quick Revision

| Concept | Remember |
|---|---|
| **HTTP module** | Built-in Node.js module for creating HTTP servers. |
| **createServer()** | Registers a handler for incoming requests. |
| **request.method** | HTTP method, such as GET or POST. |
| **request.url** | Requested path and possibly query string. |
| **response.statusCode** | Sets the response status code. |
| **response.end()** | Completes the response. |
| **Port** | Logical identifier directing traffic to a service on a host. |
| **Port range** | 0–65,535. |
| **localhost** | Hostname resolving to a loopback address on the same machine. |
| **127.0.0.1** | IPv4 loopback address. |
| **HTTPS** | HTTP protected by TLS; commonly uses port 443. |

Example:

```js
const http = require("node:http");

const server = http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/") {
    res.statusCode = 200;
    res.end("Home");
    return;
  }

  res.statusCode = 404;
  res.end("Not Found");
});

server.listen(8089, "127.0.0.1");
```

### Common ports

| Port | Common association |
|---:|---|
| 80 | HTTP |
| 443 | HTTPS |
| 53 | DNS |
| 20 / 21 | Traditional FTP |

These are common associations, not proof that a service is listening on that port.

## OS and Filesystem APIs

### Built-in module reminder

| Module | Use |
|---|---|
| `node:http` | HTTP server and communication |
| `node:fs` | File and directory operations |
| `node:crypto` | Hashing, secure random values and cryptographic operations |
| `node:os` | System information such as memory, platform and uptime |
| `node:process` | Current process ID, working directory and process memory |

### Useful OS/process APIs

```js
const os = require("node:os");
const process = require("node:process");

os.totalmem();             // Total system memory (bytes)
os.freemem();              // Free system memory (bytes)
os.uptime();               // System uptime (seconds)
os.availableParallelism(); // Estimated available parallelism

process.pid;               // Current process ID
process.cwd();              // Current working directory
process.memoryUsage();      // Memory metrics for this Node.js process
```

**Do not mix them up:** `os.totalmem()` is system memory; `process.memoryUsage()` reports the current process.

### Files, Buffers and encodings

- `fs.readFile(path, "utf8", callback)` returns decoded text as a string.
- `fs.readFile(path, callback)` without an encoding returns a **Buffer** of raw bytes.
- A relative file path is resolved from `process.cwd()`.
- `readFile()` buffers the whole file; use `createReadStream()` for large files when streaming is more memory-efficient.

```js
const fs = require("node:fs");

fs.readFile("./hello.txt", "utf8", (err, text) => {
  if (err) return console.error(err);
  console.log(text);
});

fs.readFile("./hello.txt", (err, buffer) => {
  if (err) return console.error(err);
  console.log(Buffer.isBuffer(buffer)); // true
  console.log(buffer.toString("utf8"));
});
```


## REST APIs and Express

### Quick Revision

| Concept | Remember |
|---|---|
| **API** | A contract/interface that lets software components communicate through defined requests and responses. |
| **REST** | Representational State Transfer; an architectural style, not a framework. |
| **Resource** | An entity exposed by an API, such as a user, course, car or task. |
| **Statelessness** | Each request carries the information needed to process it; it does not depend on hidden conversation state from a previous request. |
| **Uniform interface** | Consistent resource URLs, HTTP methods and representations. |
| **GET** | Retrieve data; do not use it to change server state. |
| **POST** | Commonly create a resource or submit an operation. |
| **PUT** | Replace a resource at a known URI; idempotent semantics. |
| **DELETE** | Delete a resource; idempotent semantics. |
| **req.params** | Values captured from route path parameters, such as `/users/:id`. |
| **req.query** | Query-string values, such as `?role=admin`. |
| **req.body** | Data in the request body; parse JSON with `express.json()`. |
| **Express** | Node.js web framework for routing and middleware. |
| **HTTP status** | Communicates the outcome of the request; it should match success or failure. |

### REST endpoint design

Remember:
- Use **nouns**, not verbs: `/users`, not `/getAllUsers`.
- Prefer consistent plural names: `/users`, `/cars`.
- Use an identifier for one resource: `/users/10`.
- Use sub-resources for relationships: `/cars/711/drivers`.
- Use query parameters for filtering/searching, not state-changing commands.
- Include a version when API evolution requires it: `/api/v1/users`.

### HTTP method and response cheat sheet

| Method / code | Typical meaning |
|---|---|
| GET | Retrieve; safe (should not change resource state). |
| HEAD | GET-style response headers without the body; safe and idempotent. |
| POST | Create/submit; not generally idempotent. |
| PUT | Set/replace the target representation; may create if absent; idempotent but not safe. |
| DELETE | Delete; idempotent by intended effect. |
| PATCH | Partially modify a resource; not guaranteed to be idempotent. |
| OPTIONS | Discover supported communication options; commonly used for CORS preflight. |
| **Safe** | Intended not to change server state; GET is safe. |
| **Idempotent** | Repeating the request has the same intended effect; GET, PUT and DELETE are idempotent. |
| **Cacheable** | A response may be reused under applicable caching rules. |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Authentication missing/invalid |
| 403 | Access forbidden |
| 404 | Resource not found |
| 500 | Unexpected server failure |

**Important:** A 404 response does not mean Express or the server crashed; it means the requested route/resource was not found. A 500 response may contain a JSON error body—use a status/body combination that accurately describes the result.

### Express parameter example

```js
app.get("/users/:id", (req, res) => {
  res.json({
    id: req.params.id,
    role: req.query.role
  });
});
```

For `GET /users/42?role=admin`:
- `req.params.id` → `"42"`
- `req.query.role` → `"admin"`

JSON request-body parsing:

```js
app.use(express.json());
```

### API styles

| Style | Core idea |
|---|---|
| REST | Resources and HTTP methods |
| SOAP | XML-based structured messaging |
| RPC | Invoke remote procedures/functions |
| GraphQL | Schema-driven queries selecting required fields |

### Mind Map: REST API

```text
REST API
├── Resource URLs
│   ├── Nouns / plural names
│   ├── IDs and sub-resources
│   └── API version
├── HTTP
│   ├── Request: method + path + headers + body
│   ├── Response: status + headers + body
│   └── GET / POST / PUT / DELETE
├── REST principles
│   ├── Client–server
│   ├── Stateless
│   ├── Uniform interface
│   └── Resource-oriented
└── Express
    ├── Routes
    ├── req.params / req.query / req.body
    ├── Middleware
    └── Status codes and errors
├── Servers and scaling
│   ├── Process / event-loop thread
│   ├── libuv pool
│   ├── Cluster / PM2 / load balancer
│   └── IPC and OS scheduling
├── Networking
│   ├── HTTP server
│   ├── IP address / port
│   └── localhost / loopback
└── System APIs
    ├── os / process
    ├── fs / Buffer / streams
    └── crypto
```

## Mind Map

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
├── REST APIs
│   ├── Resources and HTTP verbs
│   ├── Stateless / client-server / uniform interface
│   └── Status codes and endpoint conventions
└── Express
    ├── Routing and middleware
    └── params / query / body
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
| What is the difference between `setTimeout()` and `setImmediate()`? | `setTimeout()` runs in the timers phase after a minimum delay; `setImmediate()` runs in the check phase after polling. Their order from the main module is not guaranteed. |
| What does `process.nextTick()` do? | Runs its callback after the current operation but before the event loop continues. Recursive use can starve I/O. |
| What is a microtask in Node.js? | A callback such as a Promise handler or `queueMicrotask()` callback, processed before the event loop proceeds to other phases. |
| Which is preferred for most new userland deferrals: `process.nextTick()` or `queueMicrotask()`? | `queueMicrotask()`; Node.js documents `process.nextTick()` as Legacy. |


| What does REST stand for? | Representational State Transfer. |
| Is REST a framework? | No. It is an architectural style. |
| What does stateless mean? | Each request carries the information needed to process it, without relying on hidden state from a previous request. |
| Which method is commonly used to retrieve data? | GET. |
| Which method is commonly used to create a resource? | POST. |
| What is PUT commonly used for? | Replacing a resource at a known URI. |
| Why should GET not change server state? | GET is defined as a safe retrieval method and can be cached or repeated by clients and intermediaries. |
| What is the difference between req.params and req.query? | req.params comes from named route segments; req.query comes from the URL query string. |
| Where does Express read JSON request data? | req.body, after JSON parsing middleware such as express.json() is configured. |
| Why use plural resource names? | To keep collection endpoints consistent, such as /users and /cars. |
| How should an API represent a car's drivers? | With a sub-resource such as GET /cars/711/drivers. |
| What does 401 indicate? | Authentication is missing or invalid. |
| What does 403 indicate? | The request is understood, but access is forbidden. |
| What does 500 indicate? | An unexpected server-side failure. |
| Can a 500 response contain JSON? | Yes. A structured JSON error body is valid; the status and body must describe the failure consistently. |
| What are REST, SOAP, RPC and GraphQL? | API architectural styles with different ways to model interactions and data. |

| Is V8 a runtime? | No. V8 is a JavaScript engine; Node.js is a runtime built around it. |
| What is the difference between a process and a thread? | A process is a running program with its own memory context; a thread is an execution path within that process. |
| What blocks a Node.js event loop? | Long-running synchronous JavaScript, especially CPU-heavy work. |
| What is libuv's default thread-pool size? | Four threads; it handles selected asynchronous operations, not one thread per request. |
| What does a load balancer do? | Distributes incoming requests across processes or servers. |
| Do Node.js worker processes share ordinary in-memory objects? | No. Each process has separate memory; use IPC or an external shared store. |
| What is a context switch? | The OS changes which process or thread is executing. |
| What does the HTTP module do? | It allows Node.js to create HTTP servers and handle requests/responses. |
| What does response.end() do? | Completes the HTTP response. |
| What is a port? | A logical number used to direct network traffic to a service on a host. |
| What does 127.0.0.1 represent? | The IPv4 loopback address for the local machine. |
| What does os.freemem() return? | Free system memory in bytes. |
| What does process.memoryUsage() report? | Memory metrics for the current Node.js process. |
| What is a Buffer? | An object representing raw bytes. |
| What does fs.readFile(path, "utf8", callback) return through its callback? | A string decoded using UTF-8. |
| What does fs.readFile(path, callback) return without an encoding? | A Buffer containing raw bytes. |
| From where are relative fs paths resolved? | The process's current working directory, returned by process.cwd(). |
| When should createReadStream() be considered? | When processing large files incrementally can reduce memory usage. |


## HTTP Transport and Method Semantics

### REST and statelessness

- **API:** A general interface between software components; browser features can also be APIs.
- **REST:** Architectural style, not a protocol or framework.
- **HTTP:** Application-layer protocol commonly used to implement REST APIs.
- **Statelessness:** Each request includes the information needed to process it. The server may still store application data such as users, orders and comments.

### Safe vs idempotent

| Method | Safe? | Idempotent? | Recall |
|---|---:|---:|---|
| GET | Yes | Yes | Retrieve a representation. |
| HEAD | Yes | Yes | GET-style headers without response body. |
| OPTIONS | Yes | Yes | Ask about communication options. |
| PUT | No | Yes | Replace/set the target representation. |
| DELETE | No | Yes | Repeated deletion has the same intended final state. |
| POST | No | Usually no | Repeating can create duplicate resources. |
| PATCH | No | Depends | Depends on the patch operation. |

**Key distinction:** Safe means intended not to change resource state. Idempotent means repeating the same request has the same intended effect. A request can be state-changing and still be idempotent.

**PUT example:** A PUT that changes `/items/1` from `XYZ` to `ZZZ` is state-changing. Repeating it leaves the same target representation; it does not create another copy.

**Status accuracy:** Do not return `200 OK` when an operation failed. Use a status that describes the outcome, such as `404 Not Found` when the requested route or resource is absent.

PATCH examples:
- Set a field to a fixed value → typically idempotent.
- Increment a counter → not idempotent.

### Idempotency keys and resource IDs

- An **idempotency key** identifies a logical operation so a server can recognize retries and avoid applying the operation more than once.
- The server must store/check the key and associate it with the operation result; sending the key alone is not enough.
- A **resource ID** identifies a whole resource/record, such as `/users/42`; it is not merely a JSON property.

### TCP, HTTPS and UDP

| Technology | Layer / role | Remember |
|---|---|---|
| HTTP | Application layer | Request/response semantics. |
| TCP | Transport layer | Reliable, ordered byte stream; retransmits missing data. |
| TLS | Security layer | Encrypts and protects data in transit. |
| HTTPS | HTTP over TLS | Secures HTTP traffic. |
| UDP | Transport layer | No built-in reliable or ordered delivery; application controls recovery. |

TCP connection setup uses a three-way handshake:

```text
Client  -- SYN -->      Server
Client <-- SYN-ACK --   Server
Client  -- ACK -->      Server
```

TCP carries a byte stream, not one application request per packet. Retransmission can add latency. UDP can be useful for time-sensitive media when timely newer data matters more than recovering every lost datagram.

## JSON and Express Workflow

### Routes and endpoints

- A **route/endpoint** matches an HTTP method and path, then runs a handler.
- `app.get()`, `app.post()`, `app.put()` and `app.delete()` register method-specific routes.
- Express returns **404** by default when no route matches.
- **405 Method Not Allowed** may be used when a known path does not support the requested method; Express does not automatically generate it for every method mismatch.
- `res.end()` completes a Node HTTP response; an unfinished response leaves the client waiting.

### JSON request/response

```js
// Client sends JSON
fetch(url, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(payload)
});

// Express sends JSON
res.json(payload);
```

- HTTP bodies carry text/bytes, not JavaScript objects directly.
- `JSON.stringify()` serializes an object to JSON text.
- `Content-Type: application/json` tells the receiver how to interpret it.
- Express `res.json()` serializes and sets the JSON content type.

### Query vs path parameters

| Type | Example | Express |
|---|---|---|
| Path parameter | `/users/42` | `req.params.id` |
| Query parameter | `/users?gender=male` | `req.query.gender` |
| Request body | JSON payload | `req.body` after `express.json()` |

Use query parameters to filter/search collections without changing the route path. “Get all” describes a use of GET; it is not a separate HTTP method.

## Dependency Management

### Project setup and package types

```bash
npm init
npm install express
npm install --save-dev nodemon
```

- `npm init` creates `package.json`.
- `npm install express` installs a runtime dependency.
- `npm install --save-dev nodemon` installs a development dependency.
- **Nodemon** watches files and restarts the process; it is not hot module replacement (HMR).
- A `start` script can run `nodemon index.js`; run it using `npm run start`.
- If the script is `node index.js`, run the entry file directly with `node index.js`.

### CommonJS and ESM

| Module system | Export | Import |
|---|---|---|
| CommonJS | `module.exports` | `require()` |
| ECMAScript Modules (ESM) | `export` | `import` |

For `.js` files, `"type": "module"` in `package.json` enables ESM semantics for the package.

### package.json and package-lock.json

- **package.json:** Metadata, scripts, direct dependencies and requested version ranges.
- **package-lock.json:** Exact resolved dependency tree, including **transitive dependencies**.
- **Integrity checksum:** Checks downloaded package content against the recorded value; it does not prove the package is trustworthy.
- **License:** States permissions/conditions for use.
- **Funding URL:** Lets users support package maintainers.

### Semantic versioning

Version format: **MAJOR.MINOR.PATCH**

| Part | Meaning |
|---|---|
| Major | Potentially breaking/incompatible change. |
| Minor | Backward-compatible functionality. |
| Patch | Backward-compatible bug fix. |

| Specifier | Typical range for 5.3.1 |
|---|---|
| `^5.3.1` | `>=5.3.1 <6.0.0` |
| `~5.3.1` | `>=5.3.1 <5.4.0` |
| `5.3.1` | Exact version |

The manifest declares ranges; the lockfile records the resolved versions. Test updates across the full dependency tree—newest does not automatically mean compatible.

### Private npm registries

- Organizations may use an internal registry or repository manager such as **Nexus**.
- The registry is commonly configured through `.npmrc`.
- Internal registries can proxy/cache public packages and enforce approval workflows.
- A registry provides governance, not a guarantee that each package is secure.
- Verify the configured registry is trusted and reachable before changing it.



### Additional flashcards

| Question | Answer |
|---|---|
| Does REST statelessness mean the server stores no data? | No. It means each request carries its required context; the server may store application data. |
| What is the difference between safe and idempotent? | Safe does not intend to change state; idempotent repeats have the same intended effect. |
| Is PUT safe? | No. It changes state, although it is idempotent. |
| Is DELETE idempotent if the second response is 404? | Yes, if repeating it leaves the intended final state unchanged. |
| Is PATCH always non-idempotent? | No. It depends on the patch operation. |
| What does an idempotency key do? | Lets the server recognize retries of the same logical operation and prevent duplicate effects. |
| What does HEAD return? | The headers a corresponding GET would return, without the response body. |
| What does TCP guarantee? | Reliable, ordered delivery of a byte stream. |
| What is the purpose of the TCP three-way handshake? | Establish a TCP connection using SYN, SYN-ACK and ACK. |
| What does TLS provide for HTTPS? | Encryption and protection of HTTP data in transit. |
| Does UDP retransmit lost datagrams by itself? | No. Recovery is left to the application or higher-level protocol. |
| Why use JSON.stringify()? | To serialize a JavaScript object into JSON text for transport. |
| What does Content-Type describe? | The media type/format of the message body. |
| Does Express automatically return 405 for every unsupported route method? | No. Express normally returns 404 when no matching route is found; 405 handling may need to be implemented. |
| What is a transitive dependency? | A package required by one of the project's direct dependencies. |
| Does a lockfile checksum prove a package is safe? | No. It checks content consistency, not trustworthiness or absence of malicious code. |
| What is the difference between dependencies and devDependencies? | Runtime requirements vs packages used for development tasks. |
| Is Nodemon HMR? | No. It restarts the Node.js process when files change. |
| What does .npmrc configure? | npm settings such as the package registry. |
| What is a private package registry used for? | Hosting/proxying packages and enforcing organizational dependency policies. |

## Express.js Concepts and Middleware

### Definitions

| Concept | Remember |
|---|---|
| Express.js | Node.js web framework for APIs and web apps. |
| Middleware | Function in the request–response pipeline. |
| Routing | Maps HTTP method + URL path to a handler. |
| app.get() / app.post() | Registers GET / POST route handlers. |
| req | Request data: params, query, body and headers. |
| res | Sends response status, headers, text or JSON. |
| next() | Continues to next middleware/handler. |
| app.use() | Registers middleware. |
| Router | Modular route collection using express.Router(). |
| CORS | Server response headers control which browser origins may read responses. |
| express.json() | Parses JSON request bodies into req.body. |
| express.static() | Serves files from a directory. |
| Error middleware | Four arguments: err, req, res, next. |

### Middleware flow

    app.use(requestLogger);
    app.use(express.json());
    app.use('/api/users', userRouter);

Middleware runs in registration order. Call next() to continue; call next(error) to pass an error to error-handling middleware.

### Express ecosystem

| Concept | Remember |
|---|---|
| Rate limiting | Restricts request rate to reduce abuse. |
| Helmet | Sets security-related HTTP headers. |
| Environment variables | Configuration through process.env. |
| Morgan | HTTP request logging. |
| Winston | Application logging. |
| Clustering | Multiple Node.js worker processes. |
| Nodemon | Restarts process on file changes during development. |
| Multer | Handles multipart file uploads. |
| Mongoose | ODM for MongoDB schemas and data access. |
| API versioning | Example: /api/v1/users. |

## JWT Authentication

### Definitions

| Term | Remember |
|---|---|
| JWT | Compact token containing signed claims. |
| Access token | Short-lived token sent to protected APIs. |
| Secret key | Server-only signing/verifying key. |
| Payload | Encoded claims; not encrypted by default. |
| jsonwebtoken | Node package for sign() and verify(). |
| jwt.sign() | Creates a signed token with claims/options. |
| jwt.verify() | Verifies signature and token claims. |
| Bearer token | Sent in Authorization: Bearer <token>. |
| Auth middleware | Verifies token and attaches claims to req.user. |
| Logout | Client discards token; server revocation needs extra design. |

### JWT login flow

1. Client sends credentials to /login over HTTPS.
2. Server checks password against the stored hash.
3. Server signs and returns a short-lived access token.
4. Client sends Authorization: Bearer <token> with protected requests.
5. Middleware verifies the token before the route runs.
6. Route checks the user's permissions.

### Essential security reminders

- JWT payload is encoded, not encrypted. Do not put passwords or secrets in it.
- Keep JWT_SECRET on the server and out of source control.
- Verify the expected signing algorithm and expiry.
- 401 = missing/invalid authentication; 403 = authenticated but not permitted.
- Deleting the token in the browser does not invalidate a copied token on the server.
- Use HTTPS and apply token expiry/revocation or refresh-token rotation as required.

### Interview questions

1. **What is Express middleware?** A function in the request–response pipeline that can inspect/change request or response, finish the response, or call next().
2. **What is the purpose of next()?** It passes control to the next middleware or route handler; next(error) forwards an error.
3. **Why use express.Router()?** To separate routes into reusable, modular groups.
4. **What does express.json() do?** It parses JSON request bodies and makes the result available through req.body.
5. **What is CORS?** A browser security mechanism controlled by server response headers that determines which origins may read cross-origin responses.
6. **What is error-handling middleware?** Middleware with the signature (err, req, res, next), registered after routes.
7. **What is JWT?** A compact token format used to carry claims, often signed so a server can verify integrity.
8. **Is a JWT payload encrypted?** No, it is Base64URL-encoded; anyone with the token can decode it.
9. **What is the difference between jwt.sign() and jwt.verify()?** sign creates a signed token; verify checks its signature and claims.
10. **Where should a JWT access token be sent?** Commonly in the Authorization header using the Bearer scheme.
11. **What is the difference between 401 and 403?** 401 means authentication is missing/invalid; 403 means the authenticated caller lacks permission.
12. **Does deleting a JWT on logout revoke it?** No. A stateless token remains usable until expiry unless the server implements revocation.
13. **Why hash passwords with bcrypt?** Password hashes are stored instead of plaintext passwords; bcrypt is designed for password hashing with a configurable work factor.
14. **What is rate limiting?** Restricting request frequency to reduce abuse and protect service capacity.
15. **What is the purpose of Helmet?** It sets security-related HTTP response headers.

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

9. **What is the difference between `setTimeout()`, `setImmediate()` and `process.nextTick()`?**

   `setTimeout()` schedules a callback in the timers phase after a minimum delay. `setImmediate()` schedules it in the check phase after polling. `process.nextTick()` runs after the current JavaScript operation but before the event loop continues. The order between `setTimeout(0)` and `setImmediate()` is not guaranteed when scheduled from the main module.

10. **What is a microtask, and how is it different from `process.nextTick()`?**

   Promise handlers and `queueMicrotask()` callbacks use Node's microtask queue. `process.nextTick()` uses a separate next-tick queue. In CommonJS, Node drains the next-tick queue before the microtask queue; top-level ordering can differ in ES modules. Prefer `queueMicrotask()` for most new userland code.



### Additional HTTP and server interview questions

1. **What is the difference between a JavaScript engine and a runtime?**

   An engine such as V8 executes JavaScript. A runtime such as Node.js combines an engine with host APIs and other facilities needed to run applications outside the browser.

2. **Why can a CPU-heavy function affect unrelated requests in Node.js?**

   A long synchronous function occupies the event-loop thread. While that thread is busy, callbacks for other requests cannot run in that process, even if their I/O has already completed.

3. **Does libuv's thread pool handle every incoming request?**

   No. It is used by selected asynchronous APIs when the OS does not provide the needed asynchronous facility. HTTP requests do not each receive a dedicated libuv worker thread.

4. **How can a Node.js application use multiple CPU cores?**

   It can run multiple processes using mechanisms such as the cluster module or a process manager. A load balancer or cluster's connection distribution can route work among workers. Each process has separate memory.

5. **What is the difference between localhost and 127.0.0.1?**

   `127.0.0.1` is the IPv4 loopback address. `localhost` is a hostname that resolves to a loopback address, which may be IPv4 or IPv6 depending on the system. Both refer to the current machine.

6. **What happens if an HTTP server never calls response.end()?**

   The response may remain incomplete, so the client can continue waiting or eventually time out.

7. **What is the difference between Buffer and a string in file reading?**

   A Buffer represents bytes. Specifying an encoding such as UTF-8 asks Node.js to decode those bytes into a JavaScript string.

8. **Why might streams be preferred over readFile() for large files?**

   `readFile()` buffers the entire file in memory. A stream processes chunks incrementally and can reduce peak memory usage.

### HTTP, networking and package-management interview questions

1. **What is the difference between REST and HTTP?**

   REST is an architectural style for structuring client–server interactions. HTTP is an application-layer protocol commonly used to implement REST-style APIs.

2. **Does statelessness mean that a REST server cannot store user data?**

   No. The server can store application resources such as users, orders and comments. Each request must simply carry the context needed to process it instead of relying on hidden state from a previous request.

3. **Explain safe and idempotent HTTP methods.**

   Safe methods are intended not to change resource state. Idempotent methods have the same intended effect when repeated. GET is both; PUT and DELETE are idempotent but not safe. PATCH depends on its operation.

4. **Why are idempotency keys useful for payment APIs?**

   A client may retry after a timeout without knowing whether the original payment request succeeded. A server-side idempotency-key mechanism can recognize the retry and avoid charging or processing the same logical operation twice.

5. **What is the difference between TCP and UDP?**

   TCP provides a reliable, ordered byte stream using connection management and retransmission. UDP provides datagrams without built-in reliable or ordered delivery, which can reduce waiting when an application can tolerate loss.

6. **What does HTTPS add to HTTP?**

   HTTPS uses TLS to encrypt and protect HTTP data in transit. It does not change the fundamental HTTP request/response model.

7. **What is the difference between a path parameter and a query parameter in Express?**

   A path parameter is part of the route, such as `/users/:id`, and is read through `req.params`. A query parameter follows `?`, such as `?gender=male`, and is read through `req.query`.

8. **How does Express send a JavaScript object as JSON?**

   Use `res.json(payload)`. Express serializes the object and sets the JSON content type. In a lower-level HTTP server, serialize with `JSON.stringify()`, set `Content-Type: application/json`, and finish the response.

9. **What is the difference between package.json and package-lock.json?**

   `package.json` declares project metadata, scripts and direct dependencies with requested ranges. `package-lock.json` records the resolved dependency tree, including transitive dependencies, to make installs more reproducible.

10. **What is semantic versioning?**

    It uses MAJOR.MINOR.PATCH. Major versions may contain breaking changes; minor versions add backward-compatible features; patch versions provide backward-compatible bug fixes.

11. **What is the difference between dependencies and devDependencies?**

    Dependencies are needed by the application at runtime. Development dependencies support work such as tests, linting, builds and automatic restarts.

12. **What is the purpose of an internal npm registry?**

    An organization can proxy/cache packages and control which versions are approved. It helps with dependency governance but does not, by itself, guarantee that a package is secure.

### Additional API design question

**Why should an API avoid returning 200 OK when an operation fails?**

The HTTP status is the outcome signal for the client. Returning 200 for a failed operation can make the frontend, monitoring tools or API consumers treat the request as successful. Return an appropriate status, such as 400 for invalid input or 404 for a missing resource, and include a useful response body where appropriate.

### REST API and Express interview questions

1. **What is the difference between an API and a REST API?**

   An **API** is a general contract that allows software components to communicate. A **REST API** is an API designed around REST principles, including resources, representations, a uniform interface and stateless requests.

2. **What does statelessness mean in REST?**

   Each request contains the context and information needed to process it. The server should not need to remember hidden client conversation state from a previous request to understand the next one. Authentication can still use tokens sent with each request.

3. **Why should endpoint paths use nouns rather than verbs?**

   A resource path identifies the thing being accessed, while the HTTP method describes the action. For example, use `GET /users` to retrieve users and `POST /users` to create one, instead of paths such as `/getUsers` or `/createUser`.

4. **What is the difference between req.params and req.query?**

   `req.params` contains named values from the route path, such as `/users/:id`. `req.query` contains key-value pairs from the query string, such as `/users?role=admin`.

5. **Why should GET not be used to change data?**

   GET is a safe retrieval method. Clients, browsers, caches and intermediaries may repeat or prefetch GET requests. Changing state through GET can cause unintended side effects.

6. **What is the difference between PUT and POST?**

   POST submits data for processing and is commonly used to create a resource under a collection. PUT targets a known resource URI and replaces its representation; PUT is idempotent by intended effect, while POST is not generally idempotent.

7. **What are sub-resources?**

   Sub-resources represent relationships between resources. For example, `GET /cars/711/drivers` retrieves the drivers associated with car 711, and `GET /cars/711/drivers/4` retrieves a specific driver in that context.

8. **What is the difference between 401 and 403?**

   **401** means authentication is missing or invalid. **403** means the server refuses the operation because the caller does not have permission, even if the caller is identified.

9. **Does a 500 error response have to be empty?**

   No. It can return a structured JSON error body. The response should use an appropriate failure status and avoid exposing sensitive internal details.

10. **What are the differences between REST, SOAP, RPC and GraphQL?**

    REST models resources and uses HTTP methods. SOAP uses structured XML messages. RPC models remote procedure/function calls. GraphQL exposes a typed schema through which clients request specific fields.



## Express Logging Middleware

- Middleware signature: `(req, res, next)`.
- Capture start: `const start = Date.now();`
- Listen for response completion: `res.on("finish", ...)`.
- Duration: `Date.now() - start` (milliseconds).
- Log `req.method`, `req.originalUrl` and duration.
- Call `next()` to continue the middleware chain.
