# Node.js Learning Handbook

Topic-wise notes for understanding Node.js and preparing for technical interviews.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Node.js Runtime and Async I/O](#nodejs-runtime-and-async-io) | What Node.js is, V8, backend JavaScript, event-driven architecture, non-blocking I/O, event loop, callbacks, Promises and async/await. |
| [HTTP Status Codes](#http-status-codes) | The 1xx–5xx response classes and common API status codes. |
| [REST APIs and Resource Design](#rest-apis-and-resource-design) | API and REST concepts, client–server flow, HTTP request/response structure, methods, resource URLs, versioning, Express parameters, API styles and status-code handling. |
| [Why Backend Development Matters](#why-backend-development-matters) | Scalability, security, user experience and core backend functionality. |
| [Node.js Ecosystem and Modules](#nodejs-ecosystem-and-modules) | Frameworks and Express, npm, package.json, CommonJS modules and suitable Node.js workloads. |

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

For a web API, a client sends a predefined request to a server. The server validates and processes that request, performs the required work, and returns a response.

An API acts as a contract between the client and the application. The client does not need to know the server's internal implementation; it needs to know the supported endpoints, methods, request format and response format.

### What is REST?

**REST** stands for **Representational State Transfer**.

REST is an **architectural style**, not a framework or a programming language. A REST-style API exposes resources and uses HTTP methods to operate on those resources.

For example:
- A **resource** might be a user, course, car or task.
- A resource is identified by a URL.
- HTTP methods describe the operation to perform on that resource.
- The server returns a representation of the resource, commonly JSON, and sometimes XML or other supported formats.

### Core REST ideas

The session highlights these important principles:

| Principle | Meaning |
|---|---|
| **Client–server architecture** | The client handles the user-facing application; the server owns data and business operations. They communicate through requests and responses. |
| **Statelessness** | Each request contains the information needed to understand and process it. The server does not rely on conversation state from a previous request to interpret the current one. |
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
| **POST** | Submit data, commonly to create a resource or trigger a processing operation. | `POST /users` |
| **PUT** | Replace a resource at a known URI, or create it there when the API supports that behaviour. | `PUT /users/10` |
| **DELETE** | Delete the identified resource. | `DELETE /users/10` |

Important method semantics:
- **GET is safe:** It is intended for retrieval, not for changing resource state.
- **PUT is idempotent:** Repeating the same replacement request has the same intended effect as performing it once.
- **DELETE is idempotent by semantics:** Repeating the request does not further change the intended final state, even though the response code may differ.
- **POST is not generally idempotent:** Repeating a create request may create multiple resources unless the API implements deduplication or an idempotency mechanism.

Do not use GET to activate, deactivate, create or delete something. State-changing operations should use an appropriate method such as POST, PUT or DELETE.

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

The `package.json` file describes a Node.js project and its metadata, scripts and dependencies.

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

