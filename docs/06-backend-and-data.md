# Backend and Data Development

## 1. Introduction to Backend Development

Backend development focuses on the server-side functionality of a software application. It handles business logic, data processing, authentication, authorization, database operations, integrations, and communication with frontend applications.

A backend is responsible for ensuring that an application works correctly, securely, and reliably.

### What Does a Backend Do?

A typical backend performs the following responsibilities:

- Receives requests from clients.
- Validates incoming data.
- Authenticates users.
- Checks user permissions.
- Executes business logic.
- Reads and writes data in databases.
- Communicates with external services.
- Processes background tasks.
- Returns appropriate responses.
- Records logs and handles errors.

### Example

Consider an online shopping application.

When a customer places an order:

1. The frontend sends an order request.
2. The backend verifies the user's identity.
3. The backend validates the products and quantities.
4. The backend checks product availability.
5. The backend calculates the total price.
6. The backend creates the order.
7. The backend initiates the payment process.
8. The backend updates the order status.
9. The backend returns the result to the frontend.

The backend coordinates these operations and protects important business rules.

---

## 2. Understanding Client-Server Architecture

Client-server architecture separates an application into two primary parts:

**Client:** The application or interface that sends requests.

**Server:** The system that receives requests, processes them, and returns responses.

### Basic Architecture

```text
+----------------------+
|        Client        |
|                      |
|  Browser / Mobile    |
+----------+-----------+
           |
           | HTTP Request
           |
           v
+----------------------+
|        Server        |
|                      |
|  Routing             |
|  Validation          |
|  Business Logic      |
|  Authentication      |
+----------+-----------+
           |
           v
+----------------------+
|       Database       |
|                      |
|  Users               |
|  Products            |
|  Orders              |
+----------------------+
```

### Request-Response Lifecycle

1. A client sends a request to the server.
2. The server receives the request.
3. Routing determines which handler should process it.
4. Middleware performs required checks.
5. The application executes business logic.
6. The database is accessed when necessary.
7. The server generates a response.
8. The client receives and processes the response.

### Example

A client requests:

```http
GET /api/users/123
```

The backend retrieves the requested user and responds:

```json
{
  "success": true,
  "data": {
    "id": "123",
    "name": "John",
    "email": "john@example.com"
  }
}
```

---

## 3. Understanding HTTP and HTTPS

HTTP stands for Hypertext Transfer Protocol. It defines how clients and servers communicate over a network.

HTTPS is HTTP protected by TLS encryption.

### Common HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get user details |
| POST | Create or process data | Create an order |
| PUT | Replace a resource | Replace user profile |
| PATCH | Partially update a resource | Update username |
| DELETE | Delete a resource | Delete a product |

### Common HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

### Important HTTP Concepts

**Headers:** Carry metadata such as content type and authorization information.

**Request Body:** Contains data sent by the client.

**Query Parameters:** Pass optional filtering, sorting, or pagination information.

**Path Parameters:** Identify a particular resource.

Example:

```http
GET /api/products/123?category=electronics
```

- `products` identifies the resource.
- `123` is the product ID.
- `category=electronics` is a query parameter.

### Practical Considerations

- Use HTTPS in production.
- Choose appropriate HTTP methods.
- Return meaningful status codes.
- Validate request data.
- Avoid exposing sensitive information in URLs.
- Set appropriate request-size limits.

---

## 4. Understanding the Backend Technology Stack

A backend stack consists of technologies used to build and operate server-side applications.

### Main Components

| Component | Responsibility | Examples |
|---|---|---|
| Programming Language | Implements backend logic | JavaScript, Python, Java, Go |
| Runtime | Executes application code | Node.js, JVM |
| Framework | Provides application structure | Express.js, NestJS, Django, Spring Boot |
| Database | Stores application data | MongoDB, MySQL, PostgreSQL |
| Cache | Stores frequently accessed data | Redis |
| Message Queue | Handles asynchronous tasks | RabbitMQ, Kafka, BullMQ |
| API Documentation | Describes API contracts | OpenAPI, Swagger |
| Testing | Verifies application behavior | Jest, Vitest, Pytest |
| Deployment | Runs applications in production | Docker, Kubernetes, VPS, Cloud |

### Technology Selection Principles

Choose technologies based on:

- Project requirements.
- Team experience.
- Performance requirements.
- Security requirements.
- Scalability needs.
- Community support.
- Long-term maintenance.
- Infrastructure and operating costs.

Avoid selecting technologies only because they are popular.

---

## 5. Understanding Node.js

Node.js is an open-source JavaScript runtime that allows developers to execute JavaScript outside a web browser.

It is commonly used to build:

- REST APIs.
- Real-time applications.
- Backend services.
- Command-line tools.
- Microservices.
- Streaming applications.
- Background workers.

### Important Node.js Features

**V8 JavaScript Engine**

Node.js uses Google's V8 engine to execute JavaScript.

**Event Loop**

The event loop coordinates asynchronous operations and allows Node.js to handle many concurrent I/O operations.

**Non-Blocking I/O**

Node.js can continue processing other work while waiting for supported I/O operations to complete.

**Modules**

Node.js supports reusable modules through CommonJS and ECMAScript Modules.

**Package Ecosystem**

npm provides access to a large collection of reusable packages.

### Important Clarification

Node.js is not a programming language or a web framework. It is a JavaScript runtime.

JavaScript is the programming language, Node.js is the runtime, and Express.js is a web framework.

---

## 6. Understanding the Node.js Event Loop

The event loop is an important part of Node.js asynchronous execution.

It allows Node.js to coordinate callbacks and asynchronous operations without blocking the main JavaScript execution thread while waiting for I/O.

### Simplified Execution Flow

```text
        JavaScript Code
               |
               v
        Call Stack
               |
               v
       Async Operation
               |
       +-------+-------+
       |               |
       v               v
   Completed       Waiting for
   Immediately       I/O
       |               |
       +-------+-------+
               |
               v
         Event Loop
               |
               v
       Callback Execution
```

### Example: Synchronous vs Asynchronous Code

Synchronous example:

```javascript
console.log("First");

const result = 10 + 20;

console.log(result);
console.log("Last");
```

Output:

```text
First
30
Last
```

Asynchronous example:

```javascript
console.log("First");

setTimeout(() => {
  console.log("Second");
}, 1000);

console.log("Third");
```

Output:

```text
First
Third
Second
```

The timer callback executes after the synchronous code has completed.

### Understanding Promises

Promises represent the eventual completion or failure of asynchronous operations.

```javascript
function getUser() {
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({
        id: 1,
        name: "John"
      });
    }, 1000);
  });
}

getUser().then((user) => {
  console.log(user);
});
```

### Understanding Async/Await

Async/await provides a cleaner syntax for working with Promises.

```javascript
async function fetchUser() {
  try {
    const user = await getUser();

    console.log(user);
  } catch (error) {
    console.error(error);
  }
}

fetchUser();
```

### Important Concepts to Learn

- Call Stack.
- Event Loop.
- Callback Queue.
- Microtask Queue.
- Promises.
- Async/Await.
- Timers.
- Non-blocking I/O.
- CPU-intensive operations.

**Important:** CPU-intensive JavaScript can block the event loop. Use worker threads, separate processes, or dedicated background workers when appropriate.

---

## 7. Installing and Configuring Node.js

Node.js applications require a suitable runtime environment.

### Step 1: Install Node.js

Download Node.js from:

https://nodejs.org/

For most production projects, use an appropriate supported LTS release.

### Step 2: Verify Installation

Open a terminal:

```bash
node --version
npm --version
```

Both commands should return installed version numbers.

### Step 3: Create a Project

```bash
mkdir backend-demo
cd backend-demo
npm init -y
```

This creates a `package.json` file.

### Step 4: Understand package.json

Example:

```json
{
  "name": "backend-demo",
  "version": "1.0.0",
  "description": "A sample backend application",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

### Step 5: Understand npm Dependencies

Install a production dependency:

```bash
npm install express
```

Install a development dependency:

```bash
npm install --save-dev nodemon
```

Useful commands:

```bash
npm install
npm uninstall express
npm update
npm list
npm audit
```

### Important Files

| File | Purpose |
|---|---|
| package.json | Project metadata and dependencies |
| package-lock.json | Records the dependency resolution |
| node_modules | Installed packages |
| .gitignore | Specifies files Git should ignore |

Do not commit `node_modules` to Git.

---

## 8. Understanding Express.js

Express.js is a lightweight web framework for Node.js.

It simplifies the development of HTTP servers and APIs.

### Main Express.js Features

- Routing.
- Middleware.
- Request handling.
- Response handling.
- Error handling.
- Integration with databases.
- Integration with authentication systems.

### Installing Express

```bash
npm install express
```

### Creating a Basic Server

Create `server.js`:

```javascript
const express = require("express");

const app = express();

const PORT = 3000;

app.use(express.json());

app.get("/", (req, res) => {
  res.status(200).json({
    success: true,
    message: "Backend server is running"
  });
});

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

Run:

```bash
node server.js
```

Open:

```text
http://localhost:3000
```

Expected response:

```json
{
  "success": true,
  "message": "Backend server is running"
}
```

### Understanding Express Request and Response

**Request (`req`)**

Contains information sent by the client.

Common properties:

- `req.params`
- `req.query`
- `req.body`
- `req.headers`
- `req.method`
- `req.path`

**Response (`res`)**

Used to send a response to the client.

Common methods:

- `res.status()`
- `res.json()`
- `res.send()`
- `res.cookie()`
- `res.redirect()`

### Example: Handling Parameters

```javascript
app.get("/users/:id", (req, res) => {
  const userId = req.params.id;

  res.json({
    userId
  });
});
```

Request:

```http
GET /users/123
```

Response:

```json
{
  "userId": "123"
}
```

---

## 9. Backend Development Checklist

Before moving into advanced backend development, verify that you understand:

- [ ] What backend development means.
- [ ] Client-server architecture.
- [ ] HTTP and HTTPS.
- [ ] HTTP methods and status codes.
- [ ] Request and response lifecycle.
- [ ] Backend technology stack.
- [ ] Node.js runtime.
- [ ] JavaScript asynchronous execution.
- [ ] Event loop fundamentals.
- [ ] Promises and async/await.
- [ ] npm and package management.
- [ ] Express.js fundamentals.
- [ ] Express request and response objects.
- [ ] Creating and running a basic server.

## 10. Understanding Express.js Application Architecture

A well-structured backend separates different responsibilities into dedicated modules.

Keeping all application logic inside a single file may work for small demonstrations, but it becomes difficult to maintain as the project grows.

### Why Application Architecture Matters

A good architecture helps with:

- Code organization.
- Reusability.
- Maintainability.
- Testing.
- Debugging.
- Team collaboration.
- Application scalability.

### Common Backend Layers

| Layer | Responsibility |
|---|---|
| Routes | Define API endpoints |
| Controllers | Handle HTTP requests and responses |
| Services | Implement business logic |
| Repositories | Handle database access |
| Models | Define database structures |
| Middleware | Perform shared request processing |
| Config | Manage application configuration |
| Utilities | Provide reusable helper functions |

### Example Project Structure

```text
backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   └── user.controller.js
│   ├── services/
│   │   └── user.service.js
│   ├── repositories/
│   │   └── user.repository.js
│   ├── models/
│   │   └── user.model.js
│   ├── routes/
│   │   └── user.routes.js
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   └── error.middleware.js
│   ├── utils/
│   │   └── response.js
│   ├── app.js
│   └── server.js
├── tests/
├── .env
├── .env.example
├── .gitignore
└── package.json
```

This is one possible structure, not a mandatory standard. Adapt it to project complexity and team requirements.

---

## 11. Understanding Routes and Controllers

Routes define the API endpoints that clients can access.

Controllers receive HTTP requests, coordinate the required operations, and return HTTP responses.

### Example: User Routes

Create `user.routes.js`:

```javascript
const express = require("express");
const router = express.Router();

const userController = require("../controllers/user.controller");

router.get("/", userController.getUsers);
router.get("/:id", userController.getUserById);
router.post("/", userController.createUser);

module.exports = router;
```

### Example: User Controller

Create `user.controller.js`:

```javascript
const userService = require("../services/user.service");

exports.getUsers = async (req, res, next) => {
  try {
    const users = await userService.getUsers();

    res.status(200).json({
      success: true,
      data: users
    });
  } catch (error) {
    next(error);
  }
};

exports.getUserById = async (req, res, next) => {
  try {
    const user = await userService.getUserById(req.params.id);

    if (!user) {
      return res.status(404).json({
        success: false,
        message: "User not found"
      });
    }

    res.status(200).json({
      success: true,
      data: user
    });
  } catch (error) {
    next(error);
  }
};
```

### Responsibilities of Controllers

Controllers should:

- Read request parameters.
- Read request bodies.
- Call appropriate services.
- Select appropriate HTTP status codes.
- Return consistent responses.
- Forward unexpected errors.

Avoid placing large business logic implementations directly inside controllers.

---

## 12. Understanding the Service Layer

The service layer contains business logic.

It determines how application operations should work independently of HTTP request handling.

### Example: User Service

Create `user.service.js`:

```javascript
const userRepository = require("../repositories/user.repository");

exports.getUsers = async () => {
  return await userRepository.findAll();
};

exports.getUserById = async (id) => {
  return await userRepository.findById(id);
};

exports.createUser = async (userData) => {
  if (!userData.name || !userData.email) {
    throw new Error("Name and email are required");
  }

  const existingUser = await userRepository.findByEmail(
    userData.email
  );

  if (existingUser) {
    throw new Error("Email already exists");
  }

  return await userRepository.create(userData);
};
```

### Responsibilities of Services

- Implement business rules.
- Coordinate multiple repositories.
- Validate business conditions.
- Coordinate transactions.
- Communicate with external services.
- Handle application-specific operations.

### Why Separate Business Logic?

Consider an order creation operation.

It may require:

1. Checking product availability.
2. Calculating the order amount.
3. Applying discounts.
4. Creating the order.
5. Updating inventory.
6. Initiating payment.

These operations belong in application or domain logic, not inside an HTTP route handler.

---

## 13. Understanding the Repository Layer

The repository layer separates database operations from business logic.

It provides a consistent way to access stored data.

### Example: User Repository

Create `user.repository.js`:

```javascript
const User = require("../models/user.model");

exports.findAll = async () => {
  return await User.find();
};

exports.findById = async (id) => {
  return await User.findById(id);
};

exports.findByEmail = async (email) => {
  return await User.findOne({ email });
};

exports.create = async (userData) => {
  return await User.create(userData);
};
```

### Benefits of the Repository Pattern

- Separates database logic.
- Improves testability.
- Reduces database-specific code in services.
- Makes database access easier to maintain.
- Helps organize complex data operations.

### Important Consideration

A repository layer is useful when it provides meaningful separation or abstraction. Avoid adding unnecessary layers to very small applications.

---

## 14. Understanding Middleware in Express.js

Middleware functions execute during the request-response lifecycle.

They can access the request object, response object, and next middleware function.

### Middleware Responsibilities

- Authentication.
- Authorization.
- Logging.
- Request validation.
- Rate limiting.
- CORS configuration.
- Error handling.
- Request processing.

### Basic Middleware Example

```javascript
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);

  next();
};

app.use(logger);
```

### Middleware Execution Flow

```text
Client Request
      |
      v
Logging Middleware
      |
      v
Authentication Middleware
      |
      v
Validation Middleware
      |
      v
Route Controller
      |
      v
Service Layer
      |
      v
Database
      |
      v
Response
```

### Types of Middleware

**Application-level middleware**

Registered using `app.use()` or application HTTP methods.

**Router-level middleware**

Registered on an Express router.

**Built-in middleware**

Examples include:

```javascript
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(express.static("public"));
```

**Third-party middleware**

Examples include:

- `cors`
- `helmet`
- `morgan`
- `express-rate-limit`

**Error-handling middleware**

Handles errors passed through Express error handling.

### Middleware Execution Order

Middleware executes in the order in which it is registered.

Incorrect ordering can cause unexpected behavior.

For example, JSON parsing middleware should normally be registered before routes that need to read `req.body`.

---

## 15. Creating Custom Middleware

Custom middleware allows applications to implement reusable request-processing logic.

### Example: Request Logger

```javascript
const requestLogger = (req, res, next) => {
  const startTime = Date.now();

  res.on("finish", () => {
    const duration = Date.now() - startTime;

    console.log({
      method: req.method,
      path: req.originalUrl,
      statusCode: res.statusCode,
      duration
    });
  });

  next();
};

module.exports = requestLogger;
```

### Example: Authentication Middleware

```javascript
const jwt = require("jsonwebtoken");

const authenticate = (req, res, next) => {
  const authorization = req.headers.authorization;

  if (!authorization || !authorization.startsWith("Bearer ")) {
    return res.status(401).json({
      success: false,
      message: "Authentication required"
    });
  }

  const token = authorization.split(" ")[1];

  try {
    const decoded = jwt.verify(
      token,
      process.env.JWT_SECRET
    );

    req.user = decoded;

    next();
  } catch (error) {
    return res.status(401).json({
      success: false,
      message: "Invalid or expired token"
    });
  }
};

module.exports = authenticate;
```

This example demonstrates token verification. Production authentication must also consider token claims, issuer, audience, expiration, key management, and secure token handling.

### Example: Protecting a Route

```javascript
app.get("/api/profile", authenticate, (req, res) => {
  res.json({
    success: true,
    user: req.user
  });
});
```

---

## 16. Request Validation

Request validation ensures that incoming data follows expected rules before it reaches business logic or the database.

Never trust client-provided data.

### What Should Be Validated?

- Required fields.
- Data types.
- String lengths.
- Email formats.
- Numeric ranges.
- Date formats.
- Allowed values.
- Nested objects.
- Array sizes.
- File types and sizes.

### Example: Basic Manual Validation

```javascript
const validateUser = (req, res, next) => {
  const { name, email } = req.body;

  if (!name || typeof name !== "string") {
    return res.status(400).json({
      success: false,
      message: "Valid name is required"
    });
  }

  if (!email || typeof email !== "string") {
    return res.status(400).json({
      success: false,
      message: "Valid email is required"
    });
  }

  next();
};
```

### Using a Validation Library

Common options include:

- Zod.
- Joi.
- express-validator.
- Yup.

Example using Zod:

```javascript
const { z } = require("zod");

const userSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email()
});

const validateUser = (req, res, next) => {
  const result = userSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      success: false,
      errors: result.error.issues
    });
  }

  req.body = result.data;

  next();
};
```

Install:

```bash
npm install zod
```

### Validation Best Practices

- Validate all untrusted input.
- Validate on the server even if the frontend already validates.
- Reject unexpected fields where appropriate.
- Normalize data consistently.
- Use allowlists for accepted values.
- Avoid exposing internal validation details unnecessarily.

---

## 17. Centralized Error Handling

Error handling ensures that failures are handled consistently throughout the application.

Without a centralized approach, different routes may return inconsistent error responses.

### Common Error Categories

| Error Type | Example |
|---|---|
| Validation Error | Invalid email |
| Authentication Error | Missing token |
| Authorization Error | Insufficient permissions |
| Not Found Error | User does not exist |
| Conflict Error | Duplicate email |
| Database Error | Connection failure |
| External Service Error | Payment provider unavailable |
| Internal Error | Unexpected application failure |

### Custom Error Class

Create `AppError.js`:

```javascript
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);

    this.statusCode = statusCode;
    this.status = statusCode < 500 ? "fail" : "error";
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}

module.exports = AppError;
```

### Using the Custom Error

```javascript
const AppError = require("../utils/AppError");

exports.getUserById = async (id) => {
  const user = await User.findById(id);

  if (!user) {
    throw new AppError("User not found", 404);
  }

  return user;
};
```

### Central Error Middleware

Create `error.middleware.js`:

```javascript
const errorHandler = (err, req, res, next) => {
  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message:
      statusCode >= 500
        ? "Internal server error"
        : err.message
  });

  if (statusCode >= 500) {
    console.error(err);
  }
};

module.exports = errorHandler;
```

Register it after all routes:

```javascript
app.use(errorHandler);
```

### Important Error Handling Practices

- Do not expose stack traces to clients in production.
- Log unexpected server errors.
- Use meaningful status codes.
- Avoid leaking database or infrastructure details.
- Handle rejected Promises.
- Ensure errors reach the centralized handler.
- Monitor repeated failures.

Express 5 automatically forwards rejected Promises from route handlers to error handling middleware. In Express 4, use explicit `next(error)` handling or an appropriate async wrapper.

---

## 18. Building RESTful APIs

REST stands for Representational State Transfer.

REST is an architectural style commonly used to design web APIs around resources.

### REST API Design Principles

- Use resource-oriented URLs.
- Use HTTP methods appropriately.
- Keep requests stateless where practical.
- Return meaningful status codes.
- Use consistent response formats.
- Support filtering and pagination.
- Validate incoming data.
- Document API contracts.

### Example: User API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/users` | Get all users |
| GET | `/api/users/:id` | Get one user |
| POST | `/api/users` | Create a user |
| PATCH | `/api/users/:id` | Update a user |
| DELETE | `/api/users/:id` | Delete a user |

### Example: Creating a User

Request:

```http
POST /api/users
Content-Type: application/json
```

Body:

```json
{
  "name": "John",
  "email": "john@example.com"
}
```

Response:

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "123",
    "name": "John",
    "email": "john@example.com"
  }
}
```

### API Naming Best Practices

Prefer:

```text
/api/users
/api/orders
/api/products
/api/payments
```

Avoid:

```text
/api/getUsers
/api/createOrder
/api/deleteProduct
```

HTTP methods should communicate the action, while URLs should identify resources.

---

## 19. API Pagination, Filtering, and Sorting

Large datasets should not normally be returned in a single response.

Pagination limits the amount of data returned per request.

### Offset-Based Pagination

Example:

```http
GET /api/products?page=2&limit=10
```

Implementation:

```javascript
app.get("/api/products", async (req, res, next) => {
  try {
    const page = Math.max(1, Number(req.query.page) || 1);

    const limit = Math.min(
      100,
      Math.max(1, Number(req.query.limit) || 10)
    );

    const skip = (page - 1) * limit;

    const products = await Product.find()
      .skip(skip)
      .limit(limit);

    res.json({
      success: true,
      page,
      limit,
      data: products
    });
  } catch (error) {
    next(error);
  }
});
```

This example assumes a Mongoose model named `Product`. Production code should also validate numeric inputs and consider deterministic sorting.

### Filtering

Example:

```http
GET /api/products?category=electronics
```

Implementation:

```javascript
const products = await Product.find({
  category: req.query.category
});
```

### Sorting

Example:

```http
GET /api/products?sort=price
```

Implementation:

```javascript
const products = await Product.find()
  .sort({ price: 1 });
```

### Pagination Best Practices

- Set a maximum page size.
- Validate query parameters.
- Use stable sorting.
- Return pagination metadata when useful.
- Consider cursor-based pagination for large datasets.
- Add appropriate database indexes.

---

## 20. API Versioning

API versioning allows an application to introduce changes without unexpectedly breaking existing clients.

### Why Version APIs?

Suppose an existing API returns:

```json
{
  "firstName": "John",
  "lastName": "Doe"
}
```

A newer API version may return:

```json
{
  "fullName": "John Doe"
}
```

Existing applications may depend on the original response format.

Versioning helps support both contracts during migration.

### Common Versioning Approaches

**URL versioning**

```text
/api/v1/users
/api/v2/users
```

**Header versioning**

```http
Accept: application/vnd.example.v2+json
```

**Query parameter versioning**

```text
/api/users?version=2
```

### Recommended Practices

- Choose a consistent versioning strategy.
- Avoid unnecessary breaking changes.
- Document version differences.
- Communicate deprecation timelines.
- Give clients reasonable migration time.
- Remove old versions only through a planned process.

---

## 21. API Documentation

API documentation explains how developers can interact with backend endpoints.

Good documentation reduces integration problems and improves team collaboration.

### Information to Document

- Endpoint URL.
- HTTP method.
- Authentication requirements.
- Request headers.
- Path parameters.
- Query parameters.
- Request body.
- Response format.
- Status codes.
- Validation rules.
- Error responses.

### Common Documentation Tools

- OpenAPI.
- Swagger UI.
- Postman.
- Redoc.

### Example: OpenAPI Specification

```yaml
openapi: 3.0.3

info:
  title: User API
  version: 1.0.0

paths:
  /api/users:
    get:
      summary: Get all users
      responses:
        "200":
          description: Users retrieved successfully

    post:
      summary: Create a user
      responses:
        "201":
          description: User created successfully
```

### Documentation Best Practices

- Keep documentation synchronized with implementation.
- Include realistic request and response examples.
- Document authentication requirements.
- Explain validation failures.
- Document pagination and filtering.
- Make documentation accessible to frontend and external developers.

---

## 22. Express.js and API Development Checklist

- [ ] Understand layered backend architecture.
- [ ] Separate routes and controllers.
- [ ] Understand the service layer.
- [ ] Understand repository patterns.
- [ ] Create reusable middleware.
- [ ] Understand middleware execution order.
- [ ] Implement authentication middleware.
- [ ] Validate incoming requests.
- [ ] Create centralized error handling.
- [ ] Design RESTful endpoints.
- [ ] Use correct HTTP methods and status codes.
- [ ] Implement pagination.
- [ ] Implement filtering and sorting.
- [ ] Understand API versioning.
- [ ] Document API endpoints.
- [ ] Follow consistent response formats.

## 23. Understanding Authentication

Authentication is the process of verifying the identity of a user or system.

It answers the question:

**Who are you?**

Most applications authenticate users through credentials such as:

- Email and password.
- Username and password.
- One-time passwords (OTP).
- Authentication applications.
- Passkeys.
- External identity providers.

### Typical Authentication Flow

```text
User
 |
 v
Login Form
 |
 v
Backend Receives Credentials
 |
 v
Validate Input
 |
 v
Find User in Database
 |
 v
Verify Password
 |
 v
Create Session or Token
 |
 v
Return Authentication Result
```

### Example

A user submits:

```json
{
  "email": "john@example.com",
  "password": "StrongPassword123"
}
```

The backend:

1. Validates the request.
2. Finds the user by email.
3. Verifies the submitted password against the stored password hash.
4. Creates an authenticated session or token.
5. Returns the appropriate response.

Never store plaintext passwords in a database.

---

## 24. Password Hashing

Password hashing transforms a password into a one-way representation.

Applications should store password hashes rather than original passwords.

### Hashing vs Encryption

| Hashing | Encryption |
|---|---|
| Designed to be one-way | Designed to be reversible with a key |
| Used for password storage | Used to protect recoverable data |
| No decryption process | Decryption is possible with the correct key |

### Recommended Password Hashing Algorithms

- Argon2id.
- bcrypt.
- scrypt.

Avoid using fast general-purpose hashing algorithms such as plain MD5 or SHA-256 for password storage.

### Example Using bcrypt

Install:

```bash
npm install bcrypt
```

Hash a password:

```javascript
const bcrypt = require("bcrypt");

async function hashPassword(password) {
  const saltRounds = 12;

  return await bcrypt.hash(password, saltRounds);
}
```

Verify a password:

```javascript
async function verifyPassword(password, hashedPassword) {
  return await bcrypt.compare(password, hashedPassword);
}
```

Usage:

```javascript
const hashedPassword = await hashPassword("StrongPassword123");

const isValid = await verifyPassword(
  "StrongPassword123",
  hashedPassword
);

console.log(isValid);
```

### Password Security Best Practices

- Use a suitable password hashing algorithm.
- Never store plaintext passwords.
- Never log passwords.
- Enforce reasonable password policies.
- Apply login rate limiting.
- Support secure password resets.
- Avoid revealing whether an email address exists during sensitive authentication flows.
- Use multi-factor authentication where appropriate.

---

## 25. Understanding Session-Based Authentication

Session-based authentication stores authentication state on the server.

The client receives a session identifier, usually through a cookie.

### Session Authentication Flow

```text
Client
  |
  | Login Credentials
  v
Backend
  |
  | Verify Credentials
  v
Session Store
  |
  | Create Session
  v
Client Receives Session Cookie
  |
  | Sends Cookie on Later Requests
  v
Backend Validates Session
```

### Example Using Express Sessions

Install:

```bash
npm install express-session
```

Basic configuration:

```javascript
const session = require("express-session");

app.use(
  session({
    name: "sessionId",
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      httpOnly: true,
      secure: process.env.NODE_ENV === "production",
      sameSite: "lax",
      maxAge: 1000 * 60 * 60
    }
  })
);
```

Set a session after successful authentication:

```javascript
req.session.userId = user.id;
```

Check the session:

```javascript
if (!req.session.userId) {
  return res.status(401).json({
    success: false,
    message: "Authentication required"
  });
}
```

### Production Considerations

- Do not use the default in-memory session store in production.
- Use a shared session store such as Redis when appropriate.
- Configure secure cookies.
- Regenerate session IDs after login to prevent session fixation.
- Destroy sessions during logout.
- Protect cookie-based authentication against CSRF.
- Use appropriate session expiration policies.

---

## 26. Understanding Token-Based Authentication

Token-based authentication allows a client to present a token to prove that it has been authenticated.

JSON Web Token (JWT) is a commonly used token format.

### JWT Structure

A JWT consists of three sections:

```text
Header.Payload.Signature
```

**Header:** Contains token metadata, including the signing algorithm.

**Payload:** Contains claims such as user ID and expiration time.

**Signature:** Allows the recipient to verify that the token has not been modified.

### Example JWT Payload

```json
{
  "sub": "123",
  "role": "user",
  "iat": 1790000000,
  "exp": 1790003600
}
```

JWT payloads are generally encoded, not encrypted. Do not put passwords, secrets, or sensitive personal data in them.

### JWT Authentication Flow

```text
Client
  |
  | Login Credentials
  v
Backend
  |
  | Verify Credentials
  v
Generate Access Token
  |
  v
Client Stores Token
  |
  | Sends Token with API Request
  v
Backend Verifies Token
  |
  v
Protected Resource
```

### Creating a JWT in Node.js

Install:

```bash
npm install jsonwebtoken
```

Generate a token:

```javascript
const jwt = require("jsonwebtoken");

function generateToken(user) {
  return jwt.sign(
    {
      sub: user.id,
      role: user.role
    },
    process.env.JWT_SECRET,
    {
      expiresIn: "15m",
      algorithm: "HS256"
    }
  );
}
```

Verify a token:

```javascript
function verifyToken(token) {
  return jwt.verify(token, process.env.JWT_SECRET, {
    algorithms: ["HS256"]
  });
}
```

### Access Tokens and Refresh Tokens

**Access Token**

- Used to access protected APIs.
- Usually has a short expiration period.
- Should be protected from unauthorized access.

**Refresh Token**

- Used to obtain a new access token.
- Usually has a longer lifetime.
- Requires secure storage and rotation or revocation controls.

### Token Storage Considerations

- Avoid storing sensitive authentication tokens in insecure locations.
- HttpOnly, Secure cookies can reduce exposure to JavaScript-based token theft.
- Cookie-based authentication requires CSRF protection.
- Browser storage choices involve security trade-offs.
- Revoke or rotate refresh tokens when appropriate.

---

## 27. Understanding Authorization

Authorization determines what an authenticated user is allowed to do.

It answers the question:

**What are you allowed to access?**

Authentication and authorization are different concepts.

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| Determines who the user is | Determines what the user can do |
| Usually happens during login or identity verification | Happens when accessing protected resources |

### Example

An application may have three roles:

| Role | Permissions |
|---|---|
| Admin | Manage users, products, and orders |
| Manager | Manage products and view orders |
| Customer | View products and manage own orders |

### Role-Based Access Control (RBAC)

RBAC assigns permissions to roles rather than managing permissions independently for every user.

Example:

```javascript
const permissions = {
  admin: ["users:read", "users:write", "products:write"],
  manager: ["products:write", "orders:read"],
  customer: ["orders:read"]
};
```

### Role Authorization Middleware

```javascript
const authorizeRoles = (...allowedRoles) => {
  return (req, res, next) => {
    if (!req.user || !allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: "Access denied"
      });
    }

    next();
  };
};
```

Usage:

```javascript
app.delete(
  "/api/users/:id",
  authenticate,
  authorizeRoles("admin"),
  deleteUser
);
```

### Important Authorization Practices

- Follow the principle of least privilege.
- Check permissions on the server.
- Verify resource ownership.
- Do not trust role information sent by the client.
- Prevent users from accessing other users' private data.
- Test both allowed and denied access scenarios.

---

## 28. Understanding Database Fundamentals

A database is an organized system for storing, retrieving, and managing information.

Most backend applications depend on databases to store information such as:

- Users.
- Products.
- Orders.
- Payments.
- Messages.
- Transactions.
- Application settings.

### Main Database Categories

**Relational Databases (SQL)**

Store data in tables with defined structures and relationships.

Examples:

- MySQL.
- PostgreSQL.
- Microsoft SQL Server.
- SQLite.

**NoSQL Databases**

Support data models that do not necessarily use traditional relational tables.

Examples:

- MongoDB.
- Redis.
- Cassandra.
- DynamoDB.

### SQL vs NoSQL

| Feature | SQL | NoSQL |
|---|---|---|
| Data model | Tables and relations | Document, key-value, column, graph |
| Schema | Usually structured | Depends on database |
| Query language | SQL | Database-specific |
| Relationships | Strong relational support | Varies by database |
| Transactions | Supported | Depends on database |
| Common use | Financial and relational systems | Flexible document or distributed workloads |

Neither category is universally better. Choose based on data relationships, consistency requirements, query patterns, scaling needs, and operational constraints.

---

## 29. Database Design Fundamentals

Database design defines how application data is organized and related.

A good database design helps maintain data integrity and improves query efficiency.

### Important Database Concepts

**Table:** A collection of related records.

**Row:** A single record.

**Column:** A field or attribute.

**Primary Key:** Uniquely identifies a record.

**Foreign Key:** References a record in another table.

**Index:** Helps the database locate records efficiently.

**Constraint:** Enforces rules on stored data.

### Example: Users Table

| id | name | email |
|---|---|---|
| 1 | John | john@example.com |
| 2 | Sarah | sarah@example.com |

### Example: Orders Table

| id | user_id | total |
|---|---|---|
| 101 | 1 | 2500 |
| 102 | 2 | 1800 |

Here, `user_id` can reference the `id` column in the users table.

### Database Relationships

**One-to-One**

One record is associated with one other record.

Example: User and profile.

**One-to-Many**

One record can be associated with multiple records.

Example: One customer can have multiple orders.

**Many-to-Many**

Multiple records can be associated with multiple other records.

Example: Students and courses.

Many-to-many relationships are commonly implemented using a junction table in relational databases.

### Database Design Best Practices

- Identify entities and relationships.
- Define primary keys.
- Apply appropriate constraints.
- Avoid unnecessary duplication.
- Use appropriate data types.
- Index frequently queried fields.
- Plan for data growth.
- Document important relationships.

---

## 30. Understanding Database Normalization

Normalization is the process of organizing relational database structures to reduce unnecessary duplication and prevent data anomalies.

### Why Normalization Matters

Poorly designed databases may create:

- Duplicate data.
- Update anomalies.
- Insertion anomalies.
- Deletion anomalies.
- Inconsistent records.

### Common Normal Forms

**First Normal Form (1NF)**

- Each column should contain atomic values.
- Avoid repeating groups.
- Each row should be identifiable.

**Second Normal Form (2NF)**

- Must satisfy 1NF.
- Non-key attributes must depend on the entire candidate key, not only part of a composite key.

**Third Normal Form (3NF)**

- Must satisfy 2NF.
- Non-key attributes should not depend transitively on candidate keys.

### Example of Poor Design

| order_id | customer_name | product1 | product2 |
|---|---|---|---|
| 1 | John | Laptop | Mouse |

A better design separates customers, orders, and order items into related tables.

### Practical Consideration

Normalization is useful for maintaining consistency, but some systems intentionally use denormalization to improve read performance.

Choose based on actual access patterns and consistency requirements.

---

## 31. Working with MySQL

MySQL is a relational database management system.

It stores structured data in tables and supports SQL queries.

### Installing MySQL

Download:

https://dev.mysql.com/downloads/

You can also use a compatible managed database service or a local development environment.

### Creating a Database

```sql
CREATE DATABASE ecommerce;
```

Select the database:

```sql
USE ecommerce;
```

### Creating a Table

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Inserting Data

```sql
INSERT INTO users (name, email)
VALUES ('John', 'john@example.com');
```

### Reading Data

```sql
SELECT * FROM users;
```

### Updating Data

```sql
UPDATE users
SET name = 'John Smith'
WHERE id = 1;
```

### Deleting Data

```sql
DELETE FROM users
WHERE id = 1;
```

Always use appropriate conditions when updating or deleting records.

### Understanding SQL Joins

**INNER JOIN**

Returns records with matching values in both tables.

```sql
SELECT users.name, orders.total
FROM users
INNER JOIN orders
ON users.id = orders.user_id;
```

**LEFT JOIN**

Returns all records from the left table and matching records from the right table.

```sql
SELECT users.name, orders.total
FROM users
LEFT JOIN orders
ON users.id = orders.user_id;
```

### Connecting MySQL with Node.js

Install:

```bash
npm install mysql2
```

Create a connection pool:

```javascript
const mysql = require("mysql2/promise");

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10
});

module.exports = pool;
```

Query the database:

```javascript
const pool = require("./config/database");

async function getUsers() {
  const [rows] = await pool.execute(
    "SELECT id, name, email FROM users"
  );

  return rows;
}
```

### SQL Security

Use parameterized queries:

```javascript
const [rows] = await pool.execute(
  "SELECT * FROM users WHERE email = ?",
  [email]
);
```

Avoid building SQL queries by directly concatenating untrusted user input.

---

## 32. Working with MongoDB

MongoDB is a document-oriented NoSQL database.

It stores information in BSON documents organized into collections.

### MongoDB Concepts

| MongoDB | Relational Database Equivalent |
|---|---|
| Database | Database |
| Collection | Table |
| Document | Row |
| Field | Column |
| `_id` | Primary key |

### Example MongoDB Document

```json
{
  "_id": "123",
  "name": "John",
  "email": "john@example.com",
  "role": "customer",
  "isActive": true
}
```

Documents within a collection can have different fields, although production applications should enforce suitable validation and schema rules.

### Creating a Database and Collection

Using the MongoDB shell:

```javascript
use ecommerce

db.createCollection("users")
```

### Insert a Document

```javascript
db.users.insertOne({
  name: "John",
  email: "john@example.com",
  role: "customer"
})
```

### Read Documents

```javascript
db.users.find()

db.users.findOne({
  email: "john@example.com"
})
```

### Update a Document

```javascript
db.users.updateOne(
  { email: "john@example.com" },
  {
    $set: {
      name: "John Smith"
    }
  }
)
```

### Delete a Document

```javascript
db.users.deleteOne({
  email: "john@example.com"
})
```

---

## 33. Using Mongoose with MongoDB

Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js.

It provides:

- Schema definitions.
- Model creation.
- Data validation.
- Middleware hooks.
- Query helpers.
- Relationship population.

### Install Mongoose

```bash
npm install mongoose
```

### Connect to MongoDB

```javascript
const mongoose = require("mongoose");

async function connectDatabase() {
  await mongoose.connect(process.env.MONGO_URI);

  console.log("MongoDB connected");
}

module.exports = connectDatabase;
```

### Create a User Schema

```javascript
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true
    },

    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true
    },

    password: {
      type: String,
      required: true,
      select: false
    },

    role: {
      type: String,
      enum: ["admin", "manager", "customer"],
      default: "customer"
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model("User", userSchema);
```

### Create a User

```javascript
const User = require("./models/user.model");

const user = await User.create({
  name: "John",
  email: "john@example.com",
  password: hashedPassword
});
```

### Find Users

```javascript
const users = await User.find();

const user = await User.findById(userId);
```

### Update a User

```javascript
await User.findByIdAndUpdate(
  userId,
  {
    name: "John Smith"
  },
  {
    new: true,
    runValidators: true
  }
);
```

### Delete a User

```javascript
await User.findByIdAndDelete(userId);
```

### Important Mongoose Considerations

- Validate data at the application boundary.
- Understand schema validation.
- Use indexes appropriately.
- Avoid unnecessary database queries.
- Understand `populate()`.
- Use transactions when multiple related operations must succeed or fail together.
- Handle duplicate-key errors explicitly.
- Understand the behavior of update validators.

The `unique` schema option creates an index; it is not a Mongoose validator. Applications must handle duplicate-key errors returned by MongoDB.

---

## 34. SQL vs MongoDB: Choosing the Right Database

Both SQL and MongoDB can support production applications.

The correct choice depends on the application's data model and access patterns.

| Requirement | Common Choice |
|---|---|
| Complex relational data | SQL |
| Financial transactions | SQL |
| Flexible document structures | MongoDB |
| Strong relational constraints | SQL |
| Document-oriented applications | MongoDB |
| Complex reporting and joins | SQL |
| Rapidly evolving document models | MongoDB |

### Example: E-commerce Application

A relational database may be appropriate for:

- Payments.
- Orders.
- Accounting.
- Inventory transactions.

MongoDB may be appropriate for:

- Flexible product catalogs.
- Content management.
- User-generated documents.

These are examples, not strict rules. Both database families can support many of these workloads.

### Decision Checklist

Before selecting a database, consider:

- [ ] How structured is the data?
- [ ] How many relationships exist?
- [ ] Are transactions important?
- [ ] What queries will be performed?
- [ ] What consistency guarantees are required?
- [ ] How will the system scale?
- [ ] What does the team already know?
- [ ] What are the hosting and maintenance costs?

---

## 35. Authentication, Authorization, and Database Checklist

- [ ] Understand authentication.
- [ ] Understand authorization.
- [ ] Implement secure password hashing.
- [ ] Understand session-based authentication.
- [ ] Understand JWT authentication.
- [ ] Understand access and refresh tokens.
- [ ] Implement role-based access control.
- [ ] Check resource ownership.
- [ ] Understand SQL and NoSQL databases.
- [ ] Understand database relationships.
- [ ] Learn normalization.
- [ ] Write SQL queries.
- [ ] Understand SQL joins.
- [ ] Connect MySQL with Node.js.
- [ ] Understand MongoDB documents and collections.
- [ ] Connect MongoDB with Node.js.
- [ ] Create Mongoose schemas and models.
- [ ] Understand database indexes.
- [ ] Use parameterized SQL queries.
- [ ] Handle database errors safely.

## 36. Database Indexing

Database indexing improves the speed of data retrieval by helping the database locate records more efficiently.

Without appropriate indexes, databases may need to scan many records to find matching results.

### Why Indexing Matters

Indexes can improve:

- Search performance.
- Filtering.
- Sorting.
- Join operations.
- Frequently executed queries.

However, indexes also consume storage and add overhead to write operations.

### Example: MySQL Index

```sql
CREATE INDEX idx_users_email
ON users(email);
```

The database can use this index when searching by email.

```sql
SELECT *
FROM users
WHERE email = 'john@example.com';
```

### Example: MongoDB Index

```javascript
db.users.createIndex({
  email: 1
});
```

The value `1` represents ascending order, while `-1` represents descending order.

### Compound Indexes

A compound index contains multiple fields.

```javascript
db.orders.createIndex({
  userId: 1,
  createdAt: -1
});
```

This can support queries that filter by `userId` and sort by `createdAt`.

### Indexing Best Practices

- Index frequently queried fields.
- Analyze actual query patterns.
- Avoid unnecessary indexes.
- Understand compound index field order.
- Monitor index usage.
- Consider write performance.
- Use database query analysis tools.

---

## 37. Database Query Optimization

Query optimization improves database performance by reducing unnecessary work.

Poorly designed queries can slow down an application as its data grows.

### Common Database Performance Problems

- Retrieving unnecessary columns.
- Missing indexes.
- Repeated database queries.
- Fetching too many records.
- Inefficient joins.
- N+1 query problems.
- Large unbounded result sets.
- Unnecessary database round trips.

### Example: Avoid Selecting Unnecessary Columns

Less efficient:

```sql
SELECT *
FROM users;
```

More targeted:

```sql
SELECT id, name, email
FROM users;
```

Retrieve only the fields the application needs.

### Understanding the N+1 Query Problem

Suppose an application retrieves 100 users and then performs a separate database query for each user's orders.

This can result in 101 queries.

A better approach may use:

- SQL joins.
- Batch queries.
- MongoDB aggregation.
- Mongoose population.
- Data loaders.

### Example: SQL Join

```sql
SELECT
  users.id,
  users.name,
  orders.id AS order_id,
  orders.total
FROM users
LEFT JOIN orders
ON users.id = orders.user_id;
```

### Query Analysis

MySQL:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'john@example.com';
```

MongoDB:

```javascript
db.users.find({
  email: "john@example.com"
}).explain("executionStats");
```

### Optimization Checklist

- Measure query execution time.
- Inspect execution plans.
- Add suitable indexes.
- Avoid unnecessary queries.
- Use pagination.
- Retrieve only required fields.
- Monitor slow queries.
- Optimize based on real workloads rather than assumptions.

---

## 38. Understanding Database Transactions

A transaction groups multiple database operations into a single logical unit.

Transactions help maintain consistency when related operations must succeed or fail together.

### ACID Properties

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or fail together |
| Consistency | Valid rules are preserved |
| Isolation | Concurrent transactions are controlled |
| Durability | Committed changes are persisted |

### Example: Bank Transfer

Suppose ₹1,000 is transferred from Account A to Account B.

Two operations are required:

1. Deduct ₹1,000 from Account A.
2. Add ₹1,000 to Account B.

If the second operation fails, the first should not remain committed.

### SQL Transaction Example

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

If an operation fails:

```sql
ROLLBACK;
```

### MongoDB Transaction Example

```javascript
const session = await mongoose.startSession();

try {
  session.startTransaction();

  await Account.updateOne(
    { _id: fromAccountId },
    { $inc: { balance: -1000 } },
    { session }
  );

  await Account.updateOne(
    { _id: toAccountId },
    { $inc: { balance: 1000 } },
    { session }
  );

  await session.commitTransaction();
} catch (error) {
  await session.abortTransaction();
  throw error;
} finally {
  await session.endSession();
}
```

This example assumes both account operations are validated before the transfer and that the MongoDB deployment supports transactions.

### Transaction Best Practices

- Keep transactions short.
- Validate operations before committing.
- Handle rollback scenarios.
- Understand isolation levels.
- Avoid unnecessary transactions.
- Consider concurrent updates.
- Use appropriate transaction support from the database.

---

## 39. Understanding Database Connection Pooling

Connection pooling reuses database connections instead of creating a new connection for every request.

Creating connections repeatedly can increase latency and resource consumption.

### Without Connection Pooling

```text
Request 1 -> Create Connection -> Query -> Close
Request 2 -> Create Connection -> Query -> Close
Request 3 -> Create Connection -> Query -> Close
```

### With Connection Pooling

```text
          Connection Pool
          /      |      \
         v       v       v
      Conn 1   Conn 2   Conn 3
         |       |       |
         +-------+-------+
                 |
              Requests
```

### MySQL Connection Pool Example

```javascript
const mysql = require("mysql2/promise");

const pool = mysql.createPool({
  host: process.env.DB_HOST,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});

module.exports = pool;
```

### MongoDB Connection Pooling

The MongoDB Node.js driver and Mongoose manage connection pools.

Example:

```javascript
await mongoose.connect(process.env.MONGO_URI, {
  maxPoolSize: 10
});
```

### Best Practices

- Configure pool size according to workload.
- Monitor active and idle connections.
- Handle connection failures.
- Avoid creating a new pool for every request.
- Account for total connections across application instances.
- Close connections gracefully during shutdown.

---

## 40. Understanding Caching

Caching stores frequently accessed data in a faster storage layer so that repeated requests do not always require expensive database operations.

### Why Use Caching?

- Reduce database load.
- Improve response time.
- Reduce repeated computations.
- Improve application throughput.
- Reduce external API calls.

### Common Caching Layers

| Layer | Example |
|---|---|
| Browser Cache | Cached static assets |
| CDN Cache | Cached images and web files |
| Application Cache | In-memory data |
| Distributed Cache | Redis |
| Database Cache | Database-managed caching mechanisms |

### Cache-Aside Pattern

The cache-aside pattern works as follows:

1. Application checks the cache.
2. If data exists, return cached data.
3. If data is missing, query the database.
4. Store the result in the cache.
5. Return the result.

```text
Client Request
      |
      v
Application
      |
      v
Check Cache
   /       \
  Hit      Miss
  |          |
  v          v
Return     Database
Data          |
              v
          Store Cache
              |
              v
          Return Data
```

### Example: Redis Caching

Redis is an in-memory data store commonly used for caching, sessions, counters, and other data structures.

Install:

```bash
npm install redis
```

Connect:

```javascript
const { createClient } = require("redis");

const redisClient = createClient({
  url: process.env.REDIS_URL
});

redisClient.on("error", (error) => {
  console.error("Redis error:", error);
});

async function connectRedis() {
  await redisClient.connect();
}

module.exports = {
  redisClient,
  connectRedis
};
```

### Cache Example

```javascript
async function getProduct(productId) {
  const cacheKey = `product:${productId}`;

  const cachedProduct = await redisClient.get(cacheKey);

  if (cachedProduct) {
    return JSON.parse(cachedProduct);
  }

  const product = await Product.findById(productId);

  if (!product) {
    return null;
  }

  await redisClient.set(
    cacheKey,
    JSON.stringify(product),
    {
      EX: 300
    }
  );

  return product;
}
```

The example uses a five-minute expiration time.

### Cache Invalidation

When stored data changes, cached data may become outdated.

Common strategies:

- Delete the relevant cache key.
- Update the cached value.
- Use expiration times.
- Use versioned cache keys.
- Apply event-driven invalidation.

Example:

```javascript
await Product.findByIdAndUpdate(productId, updateData);

await redisClient.del(`product:${productId}`);
```

### Caching Best Practices

- Define expiration policies.
- Avoid caching sensitive information without proper controls.
- Plan cache invalidation.
- Handle Redis failures gracefully.
- Monitor cache hit and miss rates.
- Prevent cache stampedes where appropriate.
- Do not treat cache data as the authoritative source of truth unless the architecture explicitly requires it.

---

## 41. Understanding Background Jobs

Background jobs allow applications to execute time-consuming tasks outside the main request-response lifecycle.

The client does not need to wait for every operation to finish.

### Common Background Tasks

- Sending emails.
- Generating reports.
- Processing images.
- Converting videos.
- Sending notifications.
- Exporting large datasets.
- Processing uploaded documents.
- Scheduled cleanup tasks.

### Example: Without Background Jobs

```text
Client Request
      |
      v
Backend
      |
      v
Generate Report
      |
      v
Send Email
      |
      v
Return Response
```

The client may wait for a long time.

### Example: With Background Jobs

```text
Client Request
      |
      v
Backend
      |
      +------> Add Job to Queue
      |               |
      v               v
Return Response   Background Worker
                      |
                      v
                 Process Job
                      |
                      v
                 Complete Task
```

### Benefits

- Faster API responses.
- Better workload management.
- Retry support.
- Improved reliability for asynchronous operations.
- Separation of request processing and long-running tasks.

---

## 42. Understanding Message Queues

A message queue stores tasks or messages until workers process them.

### Important Components

**Producer:** Creates and sends jobs.

**Queue:** Stores pending jobs.

**Consumer or Worker:** Processes queued jobs.

### Common Queue Technologies

- BullMQ.
- RabbitMQ.
- Apache Kafka.
- Amazon SQS.
- Google Cloud Pub/Sub.

These technologies have different purposes and delivery models. Choose according to throughput, ordering, durability, routing, and operational requirements.

### Example Using BullMQ

BullMQ uses Redis to manage background jobs.

Install:

```bash
npm install bullmq
```

### Create a Queue

```javascript
const { Queue } = require("bullmq");

const emailQueue = new Queue("emailQueue", {
  connection: {
    host: "127.0.0.1",
    port: 6379
  }
});

module.exports = emailQueue;
```

### Add a Job

```javascript
await emailQueue.add("sendWelcomeEmail", {
  email: "john@example.com",
  name: "John"
});
```

### Create a Worker

```javascript
const { Worker } = require("bullmq");

const worker = new Worker(
  "emailQueue",
  async (job) => {
    console.log("Processing job:", job.name);

    console.log("Sending email to:", job.data.email);
  },
  {
    connection: {
      host: "127.0.0.1",
      port: 6379
    }
  }
);

worker.on("completed", (job) => {
  console.log(`Job ${job.id} completed`);
});

worker.on("failed", (job, error) => {
  console.error("Job failed:", error);
});
```

This example demonstrates job processing. A real email worker should integrate an email provider and handle delivery errors.

### Queue Best Practices

- Make jobs idempotent where possible.
- Configure retry policies.
- Use exponential backoff where appropriate.
- Handle failed jobs.
- Monitor queue length.
- Set job timeouts.
- Avoid storing unnecessary sensitive data in job payloads.
- Make workers safe to restart.

---

## 43. File Uploads and Storage

Many applications allow users to upload files such as:

- Profile images.
- Documents.
- PDFs.
- Videos.
- Audio files.
- Attachments.

Backend applications must handle uploads securely and efficiently.

### Common File Storage Options

| Storage | Use Case |
|---|---|
| Local Disk | Development or controlled environments |
| AWS S3 | Object storage |
| Cloudflare R2 | Object storage |
| Google Cloud Storage | Object storage |
| Azure Blob Storage | Object storage |

### Understanding the Upload Flow

```text
Client
  |
  | Multipart Upload
  v
Backend
  |
  | Validate File
  v
Storage Provider
  |
  | Store File
  v
Return File Reference
  |
  v
Database Stores Metadata
```

### Uploading Files with Multer

Multer is middleware for handling multipart/form-data in Express.

Install:

```bash
npm install multer
```

Example:

```javascript
const multer = require("multer");

const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024
  }
});

app.post(
  "/api/upload",
  upload.single("file"),
  (req, res) => {
    res.json({
      success: true,
      message: "File received",
      filename: req.file.originalname,
      size: req.file.size
    });
  }
);
```

This example receives a file in memory. It does not persist the file.

### File Upload Security

- Restrict allowed file types.
- Enforce maximum file sizes.
- Validate file contents, not only extensions.
- Generate safe server-side filenames.
- Prevent path traversal.
- Scan files where appropriate.
- Avoid executing uploaded files.
- Store files outside public application directories.
- Use private storage for sensitive documents.
- Apply authorization to file access.
- Use signed URLs where appropriate.

### Object Storage Considerations

Object storage is often preferable for large files and distributed applications.

Benefits include:

- Independent storage scaling.
- Better separation from application servers.
- CDN integration.
- Lifecycle policies.
- Access-control mechanisms.

---

## 44. Real-Time Communication with WebSockets

Traditional HTTP communication follows a request-response pattern.

WebSockets allow persistent, bidirectional communication between clients and servers.

### Common Real-Time Use Cases

- Chat applications.
- Live notifications.
- Multiplayer games.
- Live dashboards.
- Collaborative applications.
- Real-time tracking.
- Online presence indicators.

### HTTP vs WebSocket

| HTTP | WebSocket |
|---|---|
| Request-response communication | Bidirectional communication |
| Usually separate requests | Persistent connection |
| Common for standard APIs | Common for real-time events |
| Stateless at protocol level | Maintains a connection |

### WebSocket Communication

```text
Client A
   |
   | WebSocket Connection
   v
WebSocket Server
   |
   | Broadcast Event
   v
Client B
```

### Using Socket.IO with Node.js

Socket.IO provides event-based bidirectional communication and additional features such as reconnection and rooms.

Install:

```bash
npm install socket.io
```

### Server Example

```javascript
const express = require("express");
const http = require("http");
const { Server } = require("socket.io");

const app = express();

const server = http.createServer(app);

const io = new Server(server, {
  cors: {
    origin: process.env.FRONTEND_URL,
    methods: ["GET", "POST"]
  }
});

io.on("connection", (socket) => {
  console.log("Client connected:", socket.id);

  socket.on("sendMessage", (message) => {
    io.emit("receiveMessage", message);
  });

  socket.on("disconnect", () => {
    console.log("Client disconnected:", socket.id);
  });
});

server.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### Client Example

```javascript
import { io } from "socket.io-client";

const socket = io("http://localhost:3000");

socket.on("connect", () => {
  console.log("Connected:", socket.id);
});

socket.emit("sendMessage", {
  text: "Hello from client"
});

socket.on("receiveMessage", (message) => {
  console.log(message);
});
```

### Understanding Socket.IO Rooms

Rooms allow the server to group connected clients.

Example:

```javascript
socket.join("room-123");

io.to("room-123").emit("newMessage", {
  text: "Hello room"
});
```

### Real-Time Security Best Practices

- Authenticate connections.
- Authorize room membership.
- Validate incoming events.
- Apply rate limits.
- Restrict origins appropriately.
- Avoid broadcasting private information.
- Handle disconnections.
- Consider shared adapters when scaling across multiple server instances.

---

## 45. Database Performance and Backend Integration Checklist

- [ ] Understand database indexes.
- [ ] Create appropriate indexes.
- [ ] Analyze query execution plans.
- [ ] Avoid N+1 query problems.
- [ ] Understand database transactions.
- [ ] Understand connection pooling.
- [ ] Implement caching where useful.
- [ ] Understand Redis fundamentals.
- [ ] Plan cache invalidation.
- [ ] Understand background jobs.
- [ ] Understand message queues.
- [ ] Create and process background jobs.
- [ ] Implement retry and failure handling.
- [ ] Understand file upload processing.
- [ ] Choose appropriate file storage.
- [ ] Validate uploaded files securely.
- [ ] Understand WebSocket communication.
- [ ] Build real-time functionality using Socket.IO.
- [ ] Secure real-time connections.
- [ ] Monitor database and queue performance.

## 46. Backend Security Fundamentals

Backend security protects applications, users, databases, and infrastructure against unauthorized access, data exposure, and malicious activity.

Security must be considered throughout the development lifecycle.

### Common Backend Security Risks

- SQL injection.
- NoSQL injection.
- Cross-Site Scripting (XSS).
- Cross-Site Request Forgery (CSRF).
- Broken authentication.
- Broken authorization.
- Sensitive data exposure.
- Server-Side Request Forgery (SSRF).
- Insecure file uploads.
- Denial-of-Service attacks.
- Misconfigured infrastructure.
- Vulnerable dependencies.

### Security Principles

**Defense in Depth**

Use multiple security layers instead of depending on one protection mechanism.

**Least Privilege**

Give users, services, and applications only the permissions they require.

**Secure by Default**

Use safe default configurations.

**Fail Securely**

When an operation fails, avoid accidentally granting access.

**Minimize Attack Surface**

Disable unnecessary endpoints, services, permissions, and dependencies.

---

## 47. Protecting Against SQL Injection

SQL injection occurs when untrusted input is incorporated into SQL statements in an unsafe way.

### Vulnerable Example

```javascript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

An attacker may manipulate the SQL statement through malicious input.

### Safer Example

Use parameterized queries:

```javascript
const [users] = await pool.execute(
  "SELECT * FROM users WHERE email = ?",
  [email]
);
```

### SQL Injection Prevention

- Use parameterized queries.
- Use prepared statements.
- Avoid building SQL using untrusted strings.
- Validate user input.
- Apply database permissions carefully.
- Use safe ORM query methods.
- Review dynamically constructed queries.

---

## 48. Protecting Against NoSQL Injection

NoSQL injection occurs when untrusted input changes the intended meaning of a database query.

### Risky Example

```javascript
const user = await User.findOne({
  email: req.body.email,
  password: req.body.password
});
```

If an application accepts arbitrary objects from the request, an attacker may attempt to inject query operators.

### Safer Approach

Validate the expected input types and fields.

```javascript
const { email, password } = req.body;

if (
  typeof email !== "string" ||
  typeof password !== "string"
) {
  return res.status(400).json({
    success: false,
    message: "Invalid input"
  });
}

const user = await User.findOne({
  email: email.toLowerCase()
});
```

Then verify the supplied password using a password hashing library.

### Prevention Practices

- Never accept arbitrary database query objects from clients.
- Validate request schemas.
- Use allowlisted fields.
- Avoid unsafe dynamic query construction.
- Restrict database permissions.
- Keep database libraries updated.

---

## 49. CORS and CSRF Protection

### Understanding CORS

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a web page can access resources from another origin.

An origin consists of:

- Scheme.
- Host.
- Port.

Example:

```text
Frontend: https://example.com
Backend:  https://api.example.com
```

These are different origins.

### Express CORS Configuration

Install:

```bash
npm install cors
```

Configure:

```javascript
const cors = require("cors");

app.use(
  cors({
    origin: process.env.FRONTEND_URL,
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    credentials: true
  })
);
```

Do not combine credentialed requests with a wildcard origin.

CORS is not an authentication or authorization mechanism. It does not prevent non-browser clients from sending requests.

### Understanding CSRF

Cross-Site Request Forgery (CSRF) tricks an authenticated browser into sending an unwanted request to a website.

It is particularly relevant to applications that use automatically attached cookies for authentication.

### CSRF Prevention

- Use appropriate SameSite cookie settings.
- Implement CSRF tokens where required.
- Validate request origins as an additional protection.
- Avoid unsafe state-changing GET endpoints.
- Use appropriate cookie security settings.
- Understand cross-origin authentication requirements.

---

## 50. Security Headers and Rate Limiting

### Security Headers

HTTP security headers help browsers apply additional security restrictions.

Helmet is a popular Express middleware package.

Install:

```bash
npm install helmet
```

Configure:

```javascript
const helmet = require("helmet");

app.use(helmet());
```

Helmet sets several security-related headers. Review its defaults and configure Content Security Policy and other headers according to application requirements.

### Rate Limiting

Rate limiting restricts how frequently clients can make requests.

It helps protect against:

- Brute-force login attempts.
- Excessive API requests.
- Automated abuse.
- Some denial-of-service patterns.

Install:

```bash
npm install express-rate-limit
```

Example:

```javascript
const rateLimit = require("express-rate-limit");

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,
  standardHeaders: "draft-8",
  legacyHeaders: false,
  message: {
    success: false,
    message: "Too many login attempts. Try again later."
  }
});

app.use("/api/auth/login", loginLimiter);
```

For distributed deployments, use a shared rate-limit store where necessary.

### Rate Limiting Best Practices

- Apply stricter limits to sensitive endpoints.
- Consider limits by IP and authenticated account.
- Avoid permanently locking users out through attacker-controlled requests.
- Monitor repeated failures.
- Use infrastructure-level protections for large-scale attacks.

---

## 51. Environment Variables and Secret Management

Environment variables allow applications to configure behavior without hardcoding environment-specific values.

### Example `.env`

```env
NODE_ENV=development
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=change_this_password
DB_NAME=ecommerce

JWT_SECRET=replace_with_a_secure_secret
FRONTEND_URL=http://localhost:5173
```

### Loading Environment Variables

Install:

```bash
npm install dotenv
```

Load variables at application startup:

```javascript
require("dotenv").config();

const port = process.env.PORT || 3000;
```

### Important Rules

- Never commit `.env` files.
- Keep secrets out of source code.
- Use `.env.example` with placeholder values.
- Use a secret manager in production where appropriate.
- Rotate exposed credentials.
- Restrict secret access.
- Avoid logging secrets.
- Never share production credentials in public repositories.

### Example `.gitignore`

```gitignore
node_modules/
.env
.env.*
!.env.example
coverage/
logs/
uploads/
```

Adapt ignored files to the actual project. Some projects intentionally track specific environment configuration files or test fixtures.

---

## 52. Backend Logging and Monitoring

Logging records application events that help developers understand system behavior.

Monitoring tracks the health and performance of an application over time.

### Common Logging Information

- Request method.
- Request path.
- Response status.
- Response duration.
- Error details.
- Background job results.
- Database connection events.
- Authentication failures.

Never log passwords, access tokens, session identifiers, or sensitive personal information.

### Popular Logging Libraries

- Pino.
- Winston.
- Morgan.

### Example Using Pino

Install:

```bash
npm install pino
```

Create a logger:

```javascript
const pino = require("pino");

const logger = pino({
  level: process.env.LOG_LEVEL || "info"
});

module.exports = logger;
```

Use it:

```javascript
logger.info("Application started");

logger.error({
  err: error
}, "Database connection failed");
```

### Monitoring Metrics

Important backend metrics include:

- Request count.
- Request latency.
- Error rate.
- CPU usage.
- Memory usage.
- Database connection usage.
- Queue processing time.
- Cache hit rate.
- Active connections.

### Monitoring Tools

- Prometheus.
- Grafana.
- OpenTelemetry.
- Datadog.
- New Relic.
- Cloud provider monitoring services.

### Best Practices

- Use structured logs.
- Track application errors.
- Create useful alerts.
- Monitor critical business operations.
- Use correlation or request IDs.
- Avoid logging sensitive data.
- Retain logs according to operational and privacy requirements.

---

## 53. Backend Testing

Testing verifies that backend functionality behaves as expected.

A reliable backend requires multiple levels of testing.

### Types of Backend Testing

**Unit Testing**

Tests individual functions or modules in isolation.

**Integration Testing**

Tests interactions between components such as APIs and databases.

**API Testing**

Verifies HTTP endpoints, request validation, responses, and status codes.

**End-to-End Testing**

Tests complete application workflows.

**Performance Testing**

Measures application behavior under different workloads.

**Security Testing**

Identifies vulnerabilities and incorrect security behavior.

### Popular Testing Tools

| Tool | Purpose |
|---|---|
| Jest | JavaScript testing |
| Vitest | JavaScript and TypeScript testing |
| Mocha | JavaScript testing framework |
| Supertest | HTTP endpoint testing |
| Postman | API testing |
| k6 | Performance testing |
| Playwright | Browser and end-to-end testing |

### Example: Unit Test

Install:

```bash
npm install --save-dev jest
```

Create `sum.js`:

```javascript
function sum(a, b) {
  return a + b;
}

module.exports = sum;
```

Create `sum.test.js`:

```javascript
const sum = require("./sum");

test("adds two numbers", () => {
  expect(sum(2, 3)).toBe(5);
});
```

Add a script:

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

Run:

```bash
npm test
```

### Example: API Integration Test

Install:

```bash
npm install --save-dev supertest
```

Example:

```javascript
const request = require("supertest");
const app = require("../src/app");

describe("GET /api/health", () => {
  test("returns healthy status", async () => {
    const response = await request(app)
      .get("/api/health");

    expect(response.statusCode).toBe(200);
    expect(response.body.success).toBe(true);
  });
});
```

This example assumes the application exports an Express instance and exposes the health endpoint.

### Backend Testing Best Practices

- Test successful operations.
- Test validation failures.
- Test authentication failures.
- Test authorization restrictions.
- Test database failures.
- Test edge cases.
- Use isolated test data.
- Avoid depending on production databases.
- Automate tests in CI pipelines.

---

## 54. Backend Performance and Scalability

Scalability is the ability of an application to handle increasing workloads.

### Vertical Scaling

Increase the resources of an existing server.

Examples:

- More CPU.
- More RAM.
- Faster storage.

Advantages:

- Simple to implement.
- Often requires fewer infrastructure changes.

Limitations:

- Hardware limits.
- Potentially higher costs.
- Single-server failure risks remain.

### Horizontal Scaling

Add more application instances.

```text
              Load Balancer
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Server 1  Server 2  Server 3
          |         |         |
          +---------+---------+
                    |
               Shared Data
```

Advantages:

- Greater capacity.
- Better distribution of workloads.
- Improved resilience when designed properly.

### Backend Scaling Techniques

- Use load balancers.
- Keep application instances stateless where practical.
- Use shared session storage.
- Introduce caching.
- Optimize database queries.
- Use background workers.
- Use connection pooling.
- Scale databases appropriately.
- Use a CDN for static content.
- Monitor bottlenecks.

### Important Consideration

Adding more servers does not automatically make an application scalable. Shared databases, caches, sessions, queues, and external dependencies must also support the increased workload.

---

## 55. Graceful Shutdown and Reliability

Graceful shutdown allows an application to stop accepting new work and finish or safely terminate existing work before exiting.

It is important during:

- Application deployments.
- Server restarts.
- Container shutdowns.
- Infrastructure maintenance.
- Process termination.

### Example: Node.js Graceful Shutdown

```javascript
const server = app.listen(PORT);

async function shutdown(signal) {
  console.log(`${signal} received`);

  server.close(async () => {
    try {
      await mongoose.disconnect();

      console.log("Database disconnected");

      process.exit(0);
    } catch (error) {
      console.error("Shutdown failed:", error);

      process.exit(1);
    }
  });
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

This is a simplified example. A production shutdown process should also close Redis, queues, workers, Socket.IO connections, and other resources. It should include a bounded shutdown deadline and prevent new work from being accepted.

### Reliability Practices

- Use health checks.
- Handle dependency failures.
- Configure timeouts.
- Implement controlled retries.
- Use graceful shutdown.
- Monitor application health.
- Maintain backups.
- Test recovery procedures.

---

## 56. Backend Deployment

Deployment makes an application available in an environment where users or other systems can access it.

### Common Deployment Environments

**Development**

Used by developers while building features.

**Testing or Staging**

Used to validate changes before production.

**Production**

The live environment used by real users.

### Common Deployment Platforms

- VPS.
- AWS.
- Microsoft Azure.
- Google Cloud.
- Render.
- Railway.
- Fly.io.
- Docker-based infrastructure.
- Kubernetes.

### Basic Node.js VPS Deployment

A simplified deployment workflow:

1. Provision a server.
2. Install Node.js.
3. Configure a firewall.
4. Install required database services or configure managed databases.
5. Clone the repository.
6. Install dependencies.
7. Configure environment variables.
8. Run database migrations if applicable.
9. Start the application.
10. Configure a reverse proxy.
11. Enable HTTPS.
12. Configure monitoring and backups.

### Running Node.js with PM2

PM2 is a process manager for Node.js applications.

Install:

```bash
npm install -g pm2
```

Start an application:

```bash
pm2 start server.js --name backend-api
```

View processes:

```bash
pm2 list
```

View logs:

```bash
pm2 logs backend-api
```

Restart:

```bash
pm2 restart backend-api
```

Save the process list:

```bash
pm2 save
```

Configure startup integration using the command suggested by:

```bash
pm2 startup
```

### Reverse Proxy

Nginx is commonly used as a reverse proxy in front of Node.js applications.

Example:

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Configure HTTPS using a suitable certificate-management solution.

### Deployment Best Practices

- Keep secrets outside source code.
- Use environment-specific configuration.
- Run tests before deployment.
- Use database migrations carefully.
- Configure HTTPS.
- Configure backups.
- Monitor application health.
- Plan rollback procedures.
- Avoid exposing internal services publicly.
- Keep dependencies and operating systems updated.

---

## 57. Practical Project: Building a Task Management Backend

This section combines the concepts from this handbook into a practical backend project.

### Project Overview

Build a REST API for a task management application called TaskFlow.

Users should be able to register, log in, and manage their own tasks.

### Main Features

- User registration.
- User login.
- Password hashing.
- JWT authentication.
- User authorization.
- Task creation.
- Task listing.
- Task updates.
- Task deletion.
- Input validation.
- Error handling.
- Database integration.
- Automated tests.

### Technology Stack

| Component | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JWT |
| Password Hashing | bcrypt |
| Validation | Zod |
| Testing | Jest and Supertest |
| API Documentation | OpenAPI |
| Deployment | VPS and PM2 |

This is an example stack. The same project could be implemented using MySQL or another suitable backend technology.

### Step 1: Initialize the Project

```bash
mkdir taskflow-backend
cd taskflow-backend

npm init -y
```

### Step 2: Install Dependencies

```bash
npm install express mongoose dotenv bcrypt jsonwebtoken zod helmet cors
```

Development dependencies:

```bash
npm install --save-dev nodemon jest supertest
```

### Step 3: Create Project Structure

```text
taskflow-backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   └── task.controller.js
│   ├── middlewares/
│   │   ├── auth.middleware.js
│   │   └── error.middleware.js
│   ├── models/
│   │   ├── user.model.js
│   │   └── task.model.js
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── task.routes.js
│   ├── services/
│   │   ├── auth.service.js
│   │   └── task.service.js
│   ├── app.js
│   └── server.js
├── tests/
├── .env
├── .env.example
├── .gitignore
└── package.json
```

### Step 4: Define Database Models

User model:

```javascript
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true
    },

    email: {
      type: String,
      required: true,
      unique: true
    },

    password: {
      type: String,
      required: true,
      select: false
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model("User", userSchema);
```

Task model:

```javascript
const mongoose = require("mongoose");

const taskSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true
    },

    description: {
      type: String,
      default: ""
    },

    status: {
      type: String,
      enum: ["pending", "in-progress", "completed"],
      default: "pending"
    },

    user: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true
    }
  },
  {
    timestamps: true
  }
);

module.exports = mongoose.model("Task", taskSchema);
```

### Step 5: Define API Endpoints

Authentication:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Log in |
| GET | `/api/auth/me` | Get current user |

Task management:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/tasks` | Create task |
| GET | `/api/tasks` | Get user's tasks |
| GET | `/api/tasks/:id` | Get one task |
| PATCH | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |

### Step 6: Implement Authentication

Registration should:

1. Validate user input.
2. Check whether the email already exists.
3. Hash the password.
4. Create the user.
5. Return a safe user response.

Login should:

1. Validate credentials.
2. Find the user.
3. Verify the password.
4. Generate an access token.
5. Return the token and safe user information.

Never return password hashes in API responses.

### Step 7: Implement Task Operations

Task creation:

- Validate title and description.
- Obtain the authenticated user ID.
- Associate the task with that user.
- Save the task.

Task listing:

- Retrieve only tasks belonging to the authenticated user.
- Support pagination.
- Allow filtering by status.

Task updates:

- Find the task using both its ID and authenticated user ID.
- Validate changes.
- Save the updated task.

Task deletion:

- Confirm that the task belongs to the authenticated user.
- Delete only the authorized task.

### Step 8: Implement Security

- Hash passwords.
- Protect private endpoints.
- Validate incoming data.
- Use appropriate authorization checks.
- Configure CORS.
- Add security headers.
- Apply rate limiting.
- Store secrets in environment variables.
- Avoid exposing internal errors.

### Step 9: Test the API

Test:

- Successful registration.
- Duplicate registration.
- Successful login.
- Invalid password.
- Missing authentication token.
- Creating a task.
- Retrieving tasks.
- Updating another user's task.
- Deleting another user's task.
- Invalid request data.

### Step 10: Deploy the Application

- Configure production environment variables.
- Configure MongoDB access securely.
- Run tests.
- Deploy the application.
- Start the process using PM2 or another process manager.
- Configure Nginx.
- Enable HTTPS.
- Verify health endpoints.
- Configure monitoring and backups.

### Project Completion Criteria

The project is complete when:

- Users can register and log in.
- Passwords are securely hashed.
- Private endpoints require authentication.
- Users can manage only their own tasks.
- Request validation works.
- Errors are handled consistently.
- API tests pass.
- Production deployment works.
- Logs and monitoring are configured.
- Setup and API documentation are available.

---

## 58. Common Backend Development Mistakes

Avoid these common mistakes:

1. Putting all backend logic inside one file.
2. Mixing business logic with HTTP response handling.
3. Storing plaintext passwords.
4. Trusting frontend validation.
5. Skipping authorization checks.
6. Exposing database errors to clients.
7. Ignoring database indexes.
8. Retrieving unnecessary records.
9. Running long tasks inside request handlers.
10. Ignoring API rate limits.
11. Committing environment secrets.
12. Failing to validate file uploads.
13. Ignoring asynchronous errors.
14. Not testing critical business logic.
15. Deploying without backups.
16. Ignoring application logs.
17. Overengineering simple applications.
18. Choosing databases without understanding data requirements.

---

## 59. Complete Backend and Data Development Checklist

### Backend Fundamentals

- [ ] Understand client-server architecture.
- [ ] Understand HTTP and HTTPS.
- [ ] Understand HTTP methods and status codes.
- [ ] Understand Node.js runtime.
- [ ] Understand the event loop.
- [ ] Understand asynchronous programming.
- [ ] Understand Express.js.

### Backend Architecture

- [ ] Separate routes and controllers.
- [ ] Implement service layers where useful.
- [ ] Understand repositories.
- [ ] Create reusable middleware.
- [ ] Implement centralized error handling.
- [ ] Manage environment configuration.

### API Development

- [ ] Design RESTful APIs.
- [ ] Validate request data.
- [ ] Implement pagination.
- [ ] Implement filtering and sorting.
- [ ] Understand API versioning.
- [ ] Document endpoints.

### Authentication and Authorization

- [ ] Implement password hashing.
- [ ] Understand session authentication.
- [ ] Understand JWT.
- [ ] Understand access and refresh tokens.
- [ ] Implement authorization checks.
- [ ] Implement role-based access control.
- [ ] Check resource ownership.

### Database Development

- [ ] Understand SQL and NoSQL.
- [ ] Design database schemas.
- [ ] Understand relationships.
- [ ] Understand normalization.
- [ ] Write SQL queries.
- [ ] Understand MongoDB.
- [ ] Work with Mongoose.
- [ ] Understand indexes.
- [ ] Optimize queries.
- [ ] Understand transactions.
- [ ] Implement connection pooling.

### Advanced Backend Development

- [ ] Understand Redis.
- [ ] Implement caching.
- [ ] Understand background jobs.
- [ ] Understand message queues.
- [ ] Process file uploads securely.
- [ ] Work with object storage.
- [ ] Implement real-time communication.
- [ ] Understand Socket.IO.

### Security

- [ ] Prevent SQL injection.
- [ ] Prevent NoSQL injection.
- [ ] Configure CORS correctly.
- [ ] Understand CSRF protection.
- [ ] Configure security headers.
- [ ] Apply rate limiting.
- [ ] Protect environment secrets.
- [ ] Avoid leaking sensitive information.

### Testing and Deployment

- [ ] Write unit tests.
- [ ] Write integration tests.
- [ ] Test APIs.
- [ ] Test authorization.
- [ ] Monitor performance.
- [ ] Configure logging.
- [ ] Understand horizontal scaling.
- [ ] Implement graceful shutdown.
- [ ] Deploy a Node.js application.
- [ ] Configure a reverse proxy.
- [ ] Configure HTTPS.
- [ ] Set up backups and monitoring.

---

## 60. Final Recommendations

Backend development requires more than knowing a programming language or framework.

A professional backend developer should understand:

- Application architecture.
- API design.
- Data modeling.
- Database performance.
- Authentication and authorization.
- Security principles.
- Asynchronous processing.
- Testing strategies.
- Deployment practices.
- Monitoring and maintenance.

Start with simple applications, understand the fundamentals, and gradually introduce more advanced technologies.

Do not add complexity without a clear requirement.

**The goal is not to use the most technologies. The goal is to build secure, reliable, maintainable, and scalable software.**
