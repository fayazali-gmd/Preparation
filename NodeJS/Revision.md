# Node.js Revision Handbook

A quick brush-up of Node.js concepts. Focus especially on the **bold technical terms** and practise explaining them in your own words.

**Topics covered:** Node.js runtime, V8, event-driven architecture, non-blocking I/O, callbacks, Promises, Express, npm, REST APIs, HTTP methods, resource URLs, request parameters, status codes and API design conventions.

## Table of Contents

| Topic | Topics covered |
|---|---|
| [Node.js Runtime and Async I/O](#nodejs-runtime-and-async-io) | Runtime vs language/framework/server, V8, event-driven architecture, non-blocking I/O, event loop and asynchronous patterns. |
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

#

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
| POST | Create/submit; not generally idempotent. |
| PUT | Replace at a known URI; idempotent. |
| DELETE | Delete; idempotent by intended effect. |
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

