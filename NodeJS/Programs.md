# Node.js Programs and API Exercises

A collection of backend practice tasks from the Node.js REST API and Express session. The tasks are intentionally kept as problem statements and requirements so you can implement and test them yourself.

## Table of Contents

| Program | What to build |
|---|---|
| [Course Rating API](#course-rating-api) | An Express API that creates courses, accepts student ratings and returns average ratings. |
| [Task Manager API](#task-manager-api) | A CRUD REST API with validation, error handling and optional filtering and priority features. |

---

## Course Rating API

### Problem statement

Build an Express REST API for a course-rating application. Students can submit a rating for a course. When a student asks for a course's rating, the API should aggregate previous student ratings and return the average.

### Required endpoints

| Method | Endpoint | Expected behaviour |
|---|---|---|
| GET | `/courses` | Retrieve the list of courses and their details. |
| GET | `/courses/:id` | Retrieve details for a specific course. |
| GET | `/courses/:id/avg-ratings` | Calculate and return the average student rating for that course. |
| POST | `/courses` | Create a course using the supplied details. |
| POST | `/courses/:id/ratings` | Add a rating to the specified course. |
| PUT | `/courses/:id` | Update the information for the specified course. |

### Assumptions

- Use an **in-memory data store** for the exercise. Data only needs to remain available while the server is running.
- When the server stops, the stored course and rating data is lost.
- Start with an initial course named **Node.js**.
- Students use the localhost URL of the running server to submit ratings.
- The API can retrieve and aggregate data until the server stops.

### What this exercise practises

- Creating an Express web server.
- Defining REST routes and using GET, POST and PUT.
- Working with resource IDs and nested resource paths.
- Storing and querying in-memory data.
- Aggregating ratings.
- Managing third-party package versions.

---

## Task Manager API

### Objective

Build a RESTful API for a simple task manager using **Node.js**, **Express.js** and npm packages. Users must be able to create, read, update and delete tasks (**CRUD**).

Each task should contain:
- `title`
- `description`
- `completed` — a Boolean flag indicating whether the task is complete.

### Required endpoints

| Method | Endpoint | Expected behaviour |
|---|---|---|
| GET | `/tasks` | Retrieve all tasks. |
| GET | `/tasks/:id` | Retrieve one task by its ID. |
| POST | `/tasks` | Create a new task. |
| PUT | `/tasks/:id` | Update an existing task by its ID. |
| DELETE | `/tasks/:id` | Delete a task by its ID. |

### Implementation requirements

1. Initialize a Node.js project and install Express and any necessary npm packages.
2. Implement the five REST endpoints listed above.
3. Use an **in-memory data store**, such as an array, to store tasks.
4. Implement appropriate error handling for invalid requests and unknown task IDs.
5. Validate task creation and updates:
   - `title` must not be empty.
   - `description` must not be empty.
   - `completed` must be a Boolean.
6. Test the API using **Postman** or **curl**.

### Optional extensions

- Add filtering by completion status to `GET /tasks`.
- Add sorting by creation date.
- Add a priority field with values such as `low`, `medium` and `high`.
- Support priority during task creation, updates and retrieval.
- Add an endpoint such as `GET /tasks/priority/:level` to retrieve tasks by priority.

### Submission guidelines

- Initialize a new Node.js project.
- Implement the required functionality and any optional extensions you choose.
- Write a clear and concise `README.md` with setup instructions and endpoint details.
- Publish the project in a public GitHub repository and submit the repository link through the course dashboard.

### Suggested self-checks

- Does GET return an empty collection before tasks are created?
- Does GET by ID return the correct task?
- Does POST reject missing or invalid fields?
- Does PUT update the intended task and validate the new values?
- Does DELETE handle an unknown ID appropriately?
- Do invalid requests return meaningful HTTP status codes and error messages?
- Does the in-memory data reset when the server restarts?
 

## Custom Express Middleware: Log Request Method, URL and Response Time

**Task:** Create middleware that logs the HTTP method, request URL and total response time.

```js
const logMiddleware = (req, res, next) => {
  const start = Date.now();

  res.on("finish", () => {
    const responseTime = Date.now() - start;

    console.log(
      `${req.method} ${req.originalUrl} - ${responseTime} ms`
    );
  });

  next();
};

module.exports = logMiddleware;
```

**Register it before the routes:**

```js
const express = require("express");
const logMiddleware = require("./logMiddleware");

const app = express();

app.use(logMiddleware);

app.get("/users", (req, res) => {
  res.json([{ id: 1, name: "John" }]);
});

app.listen(3000);
```

**Example log:**

```text
GET /users - 12 ms
```

**Logic:**
1. Capture the start time with `Date.now()`.
2. Register a `finish` listener; it fires when the response has been sent.
3. Calculate elapsed milliseconds and log method, original URL and duration.
4. Call `next()` so Express can continue to the next middleware or route.

**Corrections to remember:** Use `Date.now()`, not `Date.Now().Time()`. Use `req.originalUrl` (or `req.url`), not an undefined `url` variable. The `finish` event is emitted by the response; it does not mean the client has necessarily received every byte.
