# Architecture and API Design

## 1. Introduction

Software architecture describes the high-level structure of a software system.

It defines:

- Major application components
- Responsibilities of each component
- Communication between components
- Data flow
- Integration points
- Infrastructure requirements
- Security boundaries
- Deployment structure

Good architecture helps developers build software that is understandable, maintainable, testable, secure, and scalable.

Architecture should solve real project problems. Adding unnecessary complexity does not make a system better.

## 2. Why Software Architecture Matters

Without a clear architecture, projects can develop problems such as:

- Duplicate business logic
- Tightly coupled components
- Difficult testing
- Poor database design
- Security vulnerabilities
- Difficult deployments
- Unpredictable application behavior
- Expensive future modifications

A well-designed architecture provides:

1. Clear responsibilities.
2. Separation of concerns.
3. Defined communication between components.
4. Consistent development practices.
5. Better testing opportunities.
6. Easier maintenance.
7. A foundation for future growth.

## 3. Understand Architectural Requirements

Before designing an architecture, identify the requirements that influence system structure.

### 3.1 Functional Requirements

Functional requirements describe what the application must do.

Examples:

- Users can register and log in.
- Administrators can manage users.
- Customers can create orders.
- Users can upload documents.
- Notifications are sent after important events.

### 3.2 Non-Functional Requirements

Non-functional requirements describe how well the system must operate.

Examples:

| Requirement | Example |
|---|---|
| Performance | API responds within an agreed target |
| Availability | Service meets its availability objective |
| Scalability | System handles increasing traffic |
| Security | Sensitive information is protected |
| Reliability | Failed operations are handled safely |
| Maintainability | Components can be modified independently |
| Usability | Users can complete tasks easily |
| Recoverability | Data and services can be restored after failure |

These requirements influence architecture decisions.

## 4. Understand System Components

A typical web application contains several components.

### 4.1 Frontend

The frontend is the user-facing part of an application.

Responsibilities:

- Display information
- Collect user input
- Validate basic input
- Communicate with backend APIs
- Manage interface state
- Provide navigation
- Display errors and loading states

Examples:

- React
- Next.js
- Angular
- Vue.js

### 4.2 Backend

The backend implements server-side functionality.

Responsibilities:

- Business logic
- Authentication
- Authorization
- Input validation
- API processing
- Database operations
- External service integrations
- Background jobs

Examples:

- Node.js with Express.js
- Java with Spring Boot
- Python with Django
- C# with ASP.NET Core

### 4.3 Database

The database stores persistent application information.

Examples:

- Users
- Products
- Orders
- Payments
- Transactions
- Application settings

### 4.4 External Services

Applications may communicate with external systems.

Examples:

- Payment gateways
- Email providers
- SMS gateways
- Cloud storage
- Authentication providers
- Analytics services

### 4.5 Infrastructure

Infrastructure provides the environment in which the application runs.

Examples:

- Servers
- Containers
- Networks
- Load balancers
- Reverse proxies
- Cloud storage
- Monitoring systems

## 5. Basic Web Application Architecture

A common web application follows this communication flow:

```text
User
  |
  v
Frontend Application
  |
  v
HTTP Request
  |
  v
Backend API
  |
  v
Business Logic
  |
  v
Database
  |
  v
Backend Response
  |
  v
Frontend Application
  |
  v
User
```

### 5.1 Example Request Flow

Suppose a user opens a task management dashboard.

1. The browser loads the frontend.
2. The frontend sends a request to the backend.
3. The backend validates the request.
4. Authentication middleware verifies the user.
5. The controller handles the request.
6. The service executes business logic.
7. The repository or data-access layer queries the database.
8. The backend returns a response.
9. The frontend displays the result.

Each layer should have a clearly defined responsibility.

## 6. Monolithic Architecture

A monolithic application is deployed as a single application unit.

Its features may be separated into modules internally, but they generally share one deployment lifecycle.

Example:

```text
Task Management Application
|
|-- Authentication
|-- Users
|-- Projects
|-- Tasks
|-- Notifications
|-- Payments
|
|-- Database Access
|
`-- API Server
```

### 6.1 Advantages

- Simpler initial development
- Easier local setup
- Straightforward deployment
- Easier debugging in many cases
- Less infrastructure complexity
- Lower initial operational cost

### 6.2 Disadvantages

- Large codebases can become difficult to maintain.
- Modules can become tightly coupled.
- Deployment of one component may require deploying the whole application.
- Scaling individual features independently is harder.
- Poor internal boundaries can slow development.

### 6.3 When to Use a Monolith

A monolithic architecture is often suitable when:

- Building an MVP.
- Developing a small or medium-sized application.
- Working with a small development team.
- Requirements are still evolving.
- Independent service deployment is not necessary.

A well-structured monolith can support substantial production workloads.

## 7. Microservices Architecture

Microservices architecture divides an application into independently deployable services.

Each service owns a specific business capability and communicates with other services through defined interfaces.

Example:

```text
                    API Gateway
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     User Service   Order Service   Payment Service
          |              |              |
          v              v              v
       User DB        Order DB       Payment DB
```

Other services might include:

- Notification service
- Inventory service
- Reporting service
- File processing service

### 7.1 Advantages

- Independent deployment
- Independent scaling
- Clear service ownership
- Technology flexibility
- Failure isolation when designed correctly
- Teams can work on separate services

### 7.2 Disadvantages

- More infrastructure complexity
- Network communication failures
- Distributed tracing requirements
- More difficult data consistency
- Increased deployment and monitoring work
- Higher operational costs

### 7.3 When to Use Microservices

Consider microservices when:

- The application has distinct business domains.
- Multiple teams need independent ownership.
- Components require different scaling characteristics.
- Independent deployments provide significant value.
- The organization can operate distributed systems reliably.

Do not choose microservices simply because the application is expected to become large.

## 8. Monolith vs Microservices

| Criteria | Monolith | Microservices |
|---|---|---|
| Initial complexity | Lower | Higher |
| Deployment | Usually one application unit | Multiple independent services |
| Scaling | Often application-level | Can be service-specific |
| Communication | Mostly internal calls | Network communication |
| Debugging | Often simpler | Distributed tracing may be required |
| Data management | Often centralized | Service-owned data is common |
| Operational cost | Usually lower initially | Usually higher |
| Team structure | Suitable for smaller teams | Can support multiple service teams |

Choose architecture according to actual business and technical requirements.

## 9. Layered Architecture

Layered architecture separates application responsibilities into logical layers.

A common backend structure includes:

1. Presentation layer
2. Controller layer
3. Service layer
4. Data-access layer
5. Database layer

Example:

```text
HTTP Request
     |
     v
Route
     |
     v
Controller
     |
     v
Service
     |
     v
Repository
     |
     v
Database
```

### 9.1 Route Layer

Defines API endpoints and connects them to middleware and controllers.

Example:

```javascript
router.get("/tasks", taskController.getTasks);
```

### 9.2 Controller Layer

Handles HTTP-specific responsibilities.

Responsibilities:

- Read request parameters
- Read request body
- Call service methods
- Set HTTP status codes
- Return responses

### 9.3 Service Layer

Contains business logic.

Responsibilities:

- Apply business rules
- Coordinate operations
- Enforce workflow requirements
- Call repositories or external services

### 9.4 Repository Layer

Handles data access.

Responsibilities:

- Query the database
- Create records
- Update records
- Delete records
- Retrieve records

### 9.5 Database Layer

Stores persistent data and enforces applicable data constraints.

## 10. Example: Layered Architecture Using Node.js

Consider a task management API.

Suggested project structure:

```text
src/
|
|-- routes/
|   `-- task.routes.js
|
|-- controllers/
|   `-- task.controller.js
|
|-- services/
|   `-- task.service.js
|
|-- repositories/
|   `-- task.repository.js
|
|-- models/
|   `-- task.model.js
|
`-- app.js
```

### 10.1 Route

```javascript
const express = require("express");
const taskController = require("../controllers/task.controller");

const router = express.Router();

router.get("/", taskController.getTasks);

module.exports = router;
```

### 10.2 Controller

```javascript
const taskService = require("../services/task.service");

exports.getTasks = async (req, res, next) => {
  try {
    const tasks = await taskService.getTasks();

    res.status(200).json({
      success: true,
      data: tasks,
    });
  } catch (error) {
    next(error);
  }
};
```

### 10.3 Service

```javascript
const taskRepository = require("../repositories/task.repository");

exports.getTasks = async () => {
  return taskRepository.findAll();
};
```

### 10.4 Repository

```javascript
const Task = require("../models/task.model");

exports.findAll = async () => {
  return Task.find().lean();
};
```

This example uses a Mongoose model. The model should be configured separately with a valid database connection.

### 10.5 Why Separate These Layers?

If database queries, HTTP handling, and business rules are mixed together, changes can become difficult.

Separating responsibilities makes it easier to:

- Test business logic independently.
- Replace database implementations.
- Reuse services.
- Keep controllers smaller.
- Maintain consistent API behavior.

Do not create unnecessary layers for every tiny application. Architecture should remain proportional to project complexity.

## 11. Architecture Diagrams

Diagrams help developers understand the system before implementation.

Common diagram types include:

| Diagram | Purpose |
|---|---|
| System context diagram | Shows the system and external actors |
| Container diagram | Shows major deployable applications and data stores |
| Component diagram | Shows internal components |
| Sequence diagram | Shows interactions over time |
| Entity relationship diagram | Shows database relationships |
| Deployment diagram | Shows infrastructure and deployment locations |
| Data flow diagram | Shows how information moves through the system |

### 11.1 Example Sequence Diagram

A login process might follow this sequence:

```text
User       Frontend       Backend       Database
 |             |              |              |
 | Login       |              |              |
 |------------>|              |              |
 |             | POST /login  |              |
 |             |------------->|              |
 |             |              | Find user    |
 |             |              |------------->|
 |             |              | User record  |
 |             |              |<-------------|
 |             |              | Verify password
 |             | Token/session|              |
 |             |<-------------|              |
 | Success     |              |              |
 |<------------|              |              |
```

Diagrams should reflect actual system behavior, not just an idealized design.

## 12. Architecture Design Checklist

Before implementation, verify:

- [ ] Functional requirements are understood.
- [ ] Non-functional requirements are documented.
- [ ] Major system components are identified.
- [ ] Component responsibilities are defined.
- [ ] Communication boundaries are clear.
- [ ] Database responsibilities are understood.
- [ ] External integrations are identified.
- [ ] Security boundaries are considered.
- [ ] Deployment requirements are understood.
- [ ] Architecture decisions are documented.
- [ ] The design avoids unnecessary complexity.

## 13. Clean Architecture

Clean Architecture is an approach to organizing software so that business rules remain independent of external technologies.

The main objective is to prevent core business logic from becoming tightly coupled to:

- Web frameworks
- Databases
- User interfaces
- External APIs
- Infrastructure providers

### 13.1 Main Layers

A common Clean Architecture structure includes:

**1. Entities**

Represent core business concepts and rules.

Examples:

- User
- Order
- Invoice
- Product

**2. Use Cases**

Represent application-specific business operations.

Examples:

- Register a user
- Create an order
- Process a payment
- Cancel a subscription

**3. Interface Adapters**

Convert data between external interfaces and internal application logic.

Examples:

- Controllers
- Presenters
- Repositories
- Request and response mappers

**4. Frameworks and Drivers**

Contain external implementation details.

Examples:

- Express.js
- PostgreSQL
- MongoDB
- Redis
- Cloud services

### 13.2 Dependency Rule

Dependencies should point inward toward business rules.

```text
Frameworks and Drivers
          |
          v
Interface Adapters
          |
          v
Application Use Cases
          |
          v
Enterprise Business Rules
```

The inner layers should not depend directly on the outer layers.

For example, a business use case should not need to know whether data is stored in PostgreSQL or MongoDB.

### 13.3 Example Project Structure

```text
src/
|
|-- domain/
|   |-- entities/
|   `-- repositories/
|
|-- application/
|   |-- use-cases/
|   `-- services/
|
|-- infrastructure/
|   |-- database/
|   |-- repositories/
|   `-- external-services/
|
|-- presentation/
|   |-- controllers/
|   `-- routes/
|
`-- main.js
```

This is one possible organization. Folder names and boundaries can vary.

### 13.4 When to Use Clean Architecture

Consider it when:

- Business rules are complex.
- The application has multiple integrations.
- Long-term maintainability is important.
- Testing business logic independently is valuable.
- Infrastructure may change over time.

For small applications, a simpler layered architecture may be sufficient.

## 14. SOLID Principles

SOLID is a group of five object-oriented design principles that help developers build maintainable software.

### 14.1 Single Responsibility Principle (SRP)

A module or class should have one clearly defined responsibility.

Poor example:

```javascript
class UserService {
  createUser() {}
  sendEmail() {}
  generateInvoice() {}
  generateReport() {}
}
```

This class handles unrelated responsibilities.

Improved example:

```javascript
class UserService {
  createUser() {}
}

class EmailService {
  sendEmail() {}
}

class InvoiceService {
  generateInvoice() {}
}

class ReportService {
  generateReport() {}
}
```

The responsibilities are separated.

### 14.2 Open/Closed Principle (OCP)

Software components should be open for extension but closed for modification.

This means new behavior should often be introduced through additional implementations rather than repeatedly changing stable existing logic.

Example:

```javascript
class PaymentProcessor {
  constructor(provider) {
    this.provider = provider;
  }

  async pay(amount) {
    return this.provider.pay(amount);
  }
}

class CardPayment {
  async pay(amount) {
    return {
      method: "card",
      amount,
    };
  }
}

class UpiPayment {
  async pay(amount) {
    return {
      method: "upi",
      amount,
    };
  }
}
```

New payment providers can be added without rewriting the processor.

Real payment systems require secure integration with actual payment providers. This example only demonstrates the design principle.

### 14.3 Liskov Substitution Principle (LSP)

Objects of a subtype should be usable wherever their parent type is expected without breaking the program's expected behavior.

Example:

If a function expects a storage provider, every implementation should follow the same storage contract.

```javascript
async function saveDocument(storage, document) {
  return storage.save(document);
}
```

A local storage provider and a cloud storage provider should both implement the expected `save()` behavior.

### 14.4 Interface Segregation Principle (ISP)

Clients should not be forced to depend on methods they do not need.

Instead of one large interface containing unrelated operations, separate smaller contracts according to responsibilities.

Example:

```javascript
class ReadableStorage {
  read() {}
}

class WritableStorage {
  write() {}
}
```

A read-only storage implementation does not need to provide write operations.

JavaScript does not enforce interfaces natively, but TypeScript can define explicit interface contracts.

### 14.5 Dependency Inversion Principle (DIP)

High-level business logic should depend on abstractions rather than concrete infrastructure implementations.

Example:

```javascript
class CreateOrder {
  constructor(orderRepository) {
    this.orderRepository = orderRepository;
  }

  async execute(order) {
    return this.orderRepository.save(order);
  }
}
```

The use case depends on a repository contract rather than directly depending on a specific database library.

### 14.6 SOLID Summary

| Principle | Main Idea |
|---|---|
| SRP | One clear responsibility |
| OCP | Extend behavior without unnecessary modification |
| LSP | Subtypes preserve expected behavior |
| ISP | Keep contracts focused |
| DIP | Depend on abstractions |

SOLID principles are design guidelines, not rules that require every application to have dozens of classes.

## 15. Common Software Design Patterns

Design patterns are reusable approaches to recurring software design problems.

They are not ready-made code that should be copied into every project.

### 15.1 Singleton Pattern

Ensures that an application uses one shared instance of a particular object within the intended scope.

Example:

```javascript
class AppConfig {
  constructor() {
    if (AppConfig.instance) {
      return AppConfig.instance;
    }

    this.environment = process.env.NODE_ENV;

    AppConfig.instance = this;
  }
}

module.exports = new AppConfig();
```

Use carefully. Global shared state can make testing and isolation difficult.

### 15.2 Factory Pattern

Creates objects without requiring calling code to know all construction details.

Example:

```javascript
class NotificationFactory {
  static create(type) {
    if (type === "email") {
      return new EmailNotification();
    }

    if (type === "sms") {
      return new SmsNotification();
    }

    throw new Error("Unsupported notification type");
  }
}
```

Useful when an application creates different implementations based on configuration or input.

### 15.3 Strategy Pattern

Allows interchangeable algorithms or behaviors.

Example:

```javascript
class PercentageDiscount {
  calculate(amount) {
    return amount * 0.10;
  }
}

class FixedDiscount {
  calculate() {
    return 100;
  }
}

function calculateDiscount(amount, strategy) {
  return strategy.calculate(amount);
}

const discount = calculateDiscount(
  1000,
  new PercentageDiscount()
);

console.log(discount);
```

Useful for payment methods, pricing rules, delivery methods, and notification strategies.

### 15.4 Observer Pattern

Allows one component to notify other components when an event occurs.

Example:

```javascript
const EventEmitter = require("node:events");

const events = new EventEmitter();

events.on("order-created", (order) => {
  console.log("Send order notification:", order.id);
});

events.emit("order-created", {
  id: "ORD-1001",
});
```

Useful for event-driven application behavior.

### 15.5 Repository Pattern

Separates data-access logic from business logic.

Example:

```javascript
class UserRepository {
  constructor(model) {
    this.model = model;
  }

  async findById(id) {
    return this.model.findById(id);
  }

  async create(data) {
    return this.model.create(data);
  }
}
```

Useful when database access needs a consistent interface or should be isolated from business logic.

### 15.6 Middleware Pattern

Allows reusable processing functions to run in a request pipeline.

Example:

```javascript
function requestLogger(req, res, next) {
  console.log(req.method, req.originalUrl);
  next();
}

app.use(requestLogger);
```

Common middleware responsibilities include:

- Authentication
- Authorization
- Request logging
- Validation
- Rate limiting
- Error handling

### 15.7 Choosing Design Patterns

Before implementing a pattern, ask:

1. What problem am I solving?
2. Is the problem recurring?
3. Will the pattern reduce complexity?
4. Does the team understand it?
5. Is a simpler solution sufficient?

Avoid using design patterns only to make code look sophisticated.

## 16. Modularity and Separation of Concerns

Modularity means dividing a system into components with clear responsibilities.

A module should expose a well-defined interface and hide unnecessary internal details.

### 16.1 Benefits

- Easier debugging
- Reusable functionality
- Independent testing
- Better team collaboration
- Reduced code duplication
- Easier maintenance

### 16.2 Example Module Organization

```text
src/
|
|-- modules/
|   |
|   |-- users/
|   |   |-- user.routes.js
|   |   |-- user.controller.js
|   |   |-- user.service.js
|   |   `-- user.model.js
|   |
|   |-- tasks/
|   |   |-- task.routes.js
|   |   |-- task.controller.js
|   |   |-- task.service.js
|   |   `-- task.model.js
|   |
|   `-- notifications/
|       |-- notification.routes.js
|       |-- notification.controller.js
|       `-- notification.service.js
|
|-- config/
|-- middleware/
|-- utils/
`-- app.js
```

This feature-oriented structure groups related code together.

### 16.3 Avoid Circular Dependencies

A circular dependency occurs when two or more modules depend on each other.

Example:

```text
UserService -> OrderService
     ^             |
     |_____________|
```

Circular dependencies can make initialization and testing difficult.

Possible solutions:

- Extract shared functionality into a separate module.
- Introduce an event-driven interaction.
- Define clear module boundaries.
- Reverse dependencies through interfaces or contracts.

## 17. Configuration and Environment Management

Applications need different configuration values in development, testing, and production.

Examples:

- Database connection strings
- API keys
- Port numbers
- Logging levels
- Storage credentials
- External service URLs

### 17.1 Environment Variables

Example `.env` file:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=your_local_database_url
```

Read configuration in Node.js:

```javascript
require("dotenv").config();

const port = process.env.PORT || 3000;
const environment = process.env.NODE_ENV || "development";

console.log({ port, environment });
```

Install the dependency if needed:

```bash
npm install dotenv
```

### 17.2 Configuration Best Practices

- Never commit production secrets.
- Validate required environment variables during startup.
- Use separate credentials for each environment.
- Keep sensitive values in a secret manager where appropriate.
- Avoid hardcoding configuration in application logic.
- Document required variables.
- Rotate compromised credentials.

Example `.env.example`:

```env
NODE_ENV=
PORT=
DATABASE_URL=
JWT_SECRET=
```

The example file should contain variable names and safe placeholders, not actual secrets.

## 18. Database Architecture and Design

Database architecture defines how application data is organized, stored, accessed, and managed.

A good database design improves:

- Data consistency
- Query performance
- Data integrity
- Maintainability
- Security
- Scalability

Database design should begin with understanding the application's entities and relationships.

### 18.1 Identify Database Entities

Consider an online task management application.

Its main entities might include:

- Users
- Organizations
- Projects
- Tasks
- Comments
- Attachments
- Notifications

Each entity represents an important business concept.

### 18.2 Define Relationships

Common database relationships include:

**One-to-One (1:1)**

One record is associated with one other record.

Example: A user has one profile.

**One-to-Many (1:N)**

One record is associated with multiple records.

Example: One project contains multiple tasks.

**Many-to-Many (M:N)**

Multiple records can be associated with multiple other records.

Example: Users can participate in multiple projects, and projects can contain multiple users.

A relational database usually represents many-to-many relationships through a junction table.

### 18.3 Example Relational Database Structure

```text
users
-----
id
name
email
password_hash

projects
--------
id
name
owner_id

tasks
-----
id
project_id
assigned_to
title
status

project_members
---------------
id
project_id
user_id
role
```

Possible relationships:

```text
users
  |
  | 1:N
  v
projects

projects
  |
  | 1:N
  v
tasks

users
  |
  | 1:N
  v
tasks (assigned_to)

projects
  |
  | 1:N
  v
project_members

users
  |
  | 1:N
  v
project_members
```

### 18.4 Primary Keys and Foreign Keys

A primary key uniquely identifies a record.

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

A foreign key references a record in another table.

Example:

```sql
CREATE TABLE projects (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    owner_id BIGINT NOT NULL,
    FOREIGN KEY (owner_id) REFERENCES users(id)
);
```

Foreign keys help maintain referential integrity.

### 18.5 Database Normalization

Normalization organizes relational data to reduce unnecessary duplication and update anomalies.

Common normal forms include:

- First Normal Form (1NF)
- Second Normal Form (2NF)
- Third Normal Form (3NF)

For example, storing multiple phone numbers in one comma-separated column makes searching and updating difficult.

A separate phone numbers table may be more appropriate.

Normalization is useful, but database design must also consider query patterns and performance.

### 18.6 Indexing

Indexes help databases locate records efficiently.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

For a frequently used query:

```sql
SELECT *
FROM users
WHERE email = 'user@example.com';
```

An index on `email` may improve lookup performance.

However, indexes also have costs:

- Additional storage
- Slower writes in some workloads
- Index maintenance overhead

Create indexes based on actual query patterns and verify their usefulness with query plans.

### 18.7 Transactions and ACID

Transactions group related database operations into a single logical unit.

ACID properties:

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or the transaction is rolled back |
| Consistency | Valid database rules are preserved |
| Isolation | Concurrent transactions follow defined isolation behavior |
| Durability | Committed changes survive failures according to the database's guarantees |

Example:

A bank transfer involves:

1. Deducting money from one account.
2. Adding money to another account.

Both operations must succeed together. A transaction helps prevent partial completion.

## 19. REST API Design Fundamentals

An API (Application Programming Interface) allows different software components to communicate.

REST is an architectural style commonly used to design HTTP APIs.

A REST-style API generally exposes resources through URLs and uses HTTP methods to perform operations.

### 19.1 Resource-Based URLs

Prefer resource-oriented URLs.

Good examples:

```text
GET    /api/v1/users
GET    /api/v1/users/101
POST   /api/v1/users
PATCH  /api/v1/users/101
DELETE /api/v1/users/101
```

Avoid unnecessary action-based URLs such as:

```text
GET /api/v1/getAllUsers
POST /api/v1/createNewUser
```

Resource-oriented naming improves consistency.

### 19.2 HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve resources | Get a user |
| POST | Create a resource or trigger processing | Create an order |
| PUT | Replace a resource | Replace user details |
| PATCH | Partially update a resource | Update user name |
| DELETE | Remove a resource | Delete a task |

### 19.3 Idempotency

An operation is idempotent when repeating it produces the same intended effect as performing it once.

Examples:

- GET is generally idempotent.
- PUT is generally idempotent.
- DELETE is generally idempotent.
- POST is not generally idempotent.

For operations such as payment creation, an idempotency key can help prevent duplicate processing when clients retry requests.

### 19.4 HTTP Status Codes

Use appropriate HTTP status codes.

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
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

The response status should accurately describe the outcome.

## 20. API Request and Response Structure

Consistent request and response structures make APIs easier to understand and integrate.

### 20.1 Example Request

```http
POST /api/v1/tasks
Content-Type: application/json
Authorization: Bearer <access-token>
```

Request body:

```json
{
  "title": "Complete project documentation",
  "description": "Prepare the development handbook",
  "status": "pending"
}
```

### 20.2 Example Success Response

```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "id": "task_101",
    "title": "Complete project documentation",
    "status": "pending"
  }
}
```

### 20.3 Example Error Response

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "title",
      "message": "Title is required"
    }
  ]
}
```

Choose a response structure and apply it consistently.

Avoid exposing internal stack traces, database errors, credentials, or sensitive information.

## 21. API Naming Conventions

Follow consistent naming conventions.

Recommended practices:

- Use plural nouns for collection resources.
- Use lowercase resource names.
- Separate URL words with hyphens when needed.
- Use resource IDs to identify individual records.
- Avoid deeply nested URLs unless relationships require them.
- Use query parameters for filtering, sorting, and pagination.

Examples:

```text
/api/v1/users
/api/v1/projects
/api/v1/tasks
/api/v1/project-members
```

## 22. Pagination, Filtering, and Sorting

APIs should avoid returning unlimited records.

### 22.1 Offset-Based Pagination

Example:

```text
GET /api/v1/tasks?page=2&limit=20
```

Meaning:

- Page 2
- 20 records per page

Example response:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

### 22.2 Filtering

Example:

```text
GET /api/v1/tasks?status=pending
```

### 22.3 Sorting

Example:

```text
GET /api/v1/tasks?sortBy=createdAt&order=desc
```

### 22.4 Cursor-Based Pagination

Cursor pagination uses a reference to the last item returned.

Example:

```text
GET /api/v1/tasks?limit=20&cursor=task_120
```

It can be more suitable for large or frequently changing datasets, depending on the query and cursor design.

Always validate pagination parameters and enforce sensible maximum limits.

## 23. API Versioning

API versioning allows an API to evolve while managing compatibility with existing clients.

Common approaches include:

**URL Versioning**

```text
/api/v1/users
/api/v2/users
```

**Header Versioning**

```http
Accept: application/vnd.example.v2+json
```

**Query Parameter Versioning**

```text
/api/users?version=2
```

URL versioning is straightforward and commonly used.

### 23.1 When to Introduce a New Version

Consider a new API version when making breaking changes such as:

- Removing fields clients depend on.
- Changing response formats.
- Changing endpoint behavior.
- Renaming important properties.
- Changing authentication requirements incompatibly.

Additive, backward-compatible changes usually do not require a new major API version.

### 23.2 Deprecation Process

When an older API version must be retired:

1. Announce the planned deprecation.
2. Document the replacement.
3. Provide a migration period.
4. Monitor old-version usage.
5. Notify affected clients.
6. Retire the old version according to the announced policy.

## 24. API Validation and Error Handling

All external input should be treated as untrusted.

Validation should check:

- Required fields
- Data types
- String lengths
- Numeric ranges
- Allowed values
- Identifier formats
- Business rules

### 24.1 Express.js Validation Example

Install Zod:

```bash
npm install zod
```

Create a schema:

```javascript
const { z } = require("zod");

const createTaskSchema = z.object({
  title: z.string().trim().min(1).max(150),
  description: z.string().max(2000).optional(),
  status: z.enum(["pending", "in_progress", "completed"]),
});
```

Validate request data:

```javascript
function validateTask(req, res, next) {
  const result = createTaskSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      success: false,
      message: "Validation failed",
      errors: result.error.issues.map((issue) => ({
        field: issue.path.join("."),
        message: issue.message,
      })),
    });
  }

  req.body = result.data;
  next();
}
```

Use it in a route:

```javascript
router.post("/", validateTask, taskController.createTask);
```

This example validates the request body. Production APIs should also validate route parameters, query parameters, authorization, and business rules.

### 24.2 Centralized Error Handling

Express supports centralized error-handling middleware.

Example:

```javascript
function errorHandler(err, req, res, next) {
  console.error(err);

  const statusCode = err.statusCode || 500;

  res.status(statusCode).json({
    success: false,
    message:
      statusCode === 500
        ? "Internal server error"
        : err.message,
  });
}

module.exports = errorHandler;
```

Register it after routes:

```javascript
app.use(errorHandler);
```

Production systems should use structured logging and avoid returning internal exception details to clients.

## 25. API Documentation

API documentation explains how developers can use and integrate an API.

It should include:

- Endpoint URL
- HTTP method
- Description
- Authentication requirements
- Request parameters
- Request body
- Response structure
- Status codes
- Error responses
- Example requests

### 25.1 OpenAPI

OpenAPI is a standard for describing HTTP APIs.

Tools based on OpenAPI can help generate:

- Interactive API documentation
- Client SDKs
- API specifications
- Testing integrations

Swagger UI is one commonly used way to display OpenAPI documentation.

Keep API documentation synchronized with the actual implementation.

## 26. API Security Fundamentals

APIs are common targets for attacks and misuse.

Important security practices include:

- Authenticate users where required.
- Authorize every protected operation.
- Validate all external input.
- Use HTTPS.
- Apply rate limits.
- Protect sensitive data.
- Avoid exposing internal errors.
- Restrict CORS appropriately.
- Store secrets securely.
- Log security-relevant events.
- Validate uploaded files.
- Protect against injection attacks.

Authentication confirms who the caller is.

Authorization determines what the caller is allowed to do.

Never assume that hiding a frontend button is sufficient authorization. Enforce permissions on the server.

## 27. Authentication Architecture

Authentication verifies the identity of a user or system.

Common authentication approaches include:

- Session-based authentication
- Token-based authentication
- OAuth 2.0
- OpenID Connect
- API keys for service-to-service or application access

The correct approach depends on the application, clients, threat model, and integration requirements.

### 27.1 Session-Based Authentication

In session-based authentication:

1. The user submits login credentials.
2. The backend verifies the credentials.
3. The server creates a session.
4. The session identifier is sent to the client, commonly through a cookie.
5. The client sends the cookie with subsequent requests.
6. The server validates the session.

Advantages:

- Server-side session control
- Straightforward session invalidation
- Good support for traditional web applications

Considerations:

- Session storage must be managed.
- Multiple application instances may need shared session storage.
- Cookie security and CSRF protection must be configured appropriately.

### 27.2 Token-Based Authentication

Token-based authentication allows clients to present a token when accessing protected resources.

A common example is a JSON Web Token (JWT).

Typical flow:

```text id="x2g70p"
User
 |
 v
Login Request
 |
 v
Backend
 |
 v
Verify Credentials
 |
 v
Issue Access Token
 |
 v
Client Stores Token
 |
 v
Protected API Request
 |
 v
Backend Validates Token
 |
 v
Return Protected Resource
```

### 27.3 JWT Structure

A JWT commonly consists of three parts:

```text id="28l9pn"
header.payload.signature
```

- Header: describes token metadata and signing algorithm.
- Payload: contains claims.
- Signature: helps verify token integrity and authenticity.

A JWT is generally encoded, not encrypted. Do not store passwords, secrets, or unnecessary sensitive information in its payload.

### 27.4 Access Tokens and Refresh Tokens

**Access token**

- Used to access protected APIs.
- Usually has a relatively short lifetime.
- Should be validated by the receiving service.

**Refresh token**

- Used to obtain a new access token.
- Usually has a longer lifetime.
- Must be protected carefully.
- Should support rotation and revocation where appropriate.

### 27.5 Token Storage Considerations

For browser applications, token storage requires careful security decisions.

Consider:

- HttpOnly cookies
- Secure cookies
- SameSite settings
- CSRF protection
- XSS protection
- Token expiration
- Refresh-token rotation
- Logout and revocation behavior

Avoid placing long-lived sensitive tokens in JavaScript-accessible storage without understanding the XSS risks.

## 28. Authorization and Role-Based Access Control

Authorization determines which actions an authenticated user can perform.

A common approach is Role-Based Access Control (RBAC).

### 28.1 Example Roles

| Role | Permissions |
|---|---|
| Admin | Manage users and system settings |
| Manager | Manage projects and assigned teams |
| Member | View and update permitted tasks |
| Guest | View explicitly shared resources |

### 28.2 RBAC Relationship

```text id="5xw64m"
User
 |
 v
Role
 |
 v
Permissions
 |
 v
Allowed Actions
```

A user may have one or multiple roles depending on the application's authorization model.

### 28.3 Permission Example

```javascript id="npx6mr"
function authorize(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user || !allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: "Access denied",
      });
    }

    next();
  };
}
```

Usage:

```javascript id="g6l7kd"
router.delete(
  "/users/:id",
  authenticate,
  authorize("admin"),
  userController.deleteUser
);
```

This example assumes authentication middleware has already populated `req.user`.

### 28.4 Resource-Level Authorization

Role checks alone are not always sufficient.

For example, a project manager should not automatically access every project in the system.

The backend should also verify:

- Resource ownership
- Organization membership
- Project membership
- Specific permissions
- Tenant boundaries

Always perform authorization on the server for every protected operation.

## 29. Caching Architecture

Caching stores frequently accessed data temporarily so it can be retrieved faster.

Common caching locations:

- Browser cache
- CDN cache
- Reverse proxy cache
- Application memory
- Distributed cache
- Database query cache

### 29.1 Redis

Redis is commonly used as an in-memory data store for:

- Frequently accessed data
- Session storage
- Rate limiting
- Temporary information
- Distributed coordination
- Selected queue and messaging workloads

### 29.2 Cache-Aside Pattern

A common caching approach is cache-aside.

```text id="7hbx4f"
Application
    |
    v
Check Cache
    |
    +---- Cache Hit ----> Return Data
    |
    +---- Cache Miss
              |
              v
          Query Database
              |
              v
          Store in Cache
              |
              v
          Return Data
```

Example pseudocode:

```javascript id="l53w7s"
async function getUser(id) {
  const cachedUser = await cache.get(`user:${id}`);

  if (cachedUser) {
    return JSON.parse(cachedUser);
  }

  const user = await userRepository.findById(id);

  if (user) {
    await cache.set(
      `user:${id}`,
      JSON.stringify(user),
      "EX",
      300
    );
  }

  return user;
}
```

This example assumes a compatible cache client and repository are already configured.

### 29.3 Cache Invalidation

Cache invalidation is the process of removing or updating cached data when the original data changes.

Common strategies:

- Time-to-live expiration
- Explicit deletion
- Updating cached values
- Versioned cache keys

Caching can improve performance, but stale data and invalidation errors can cause serious application problems.

## 30. Background Jobs and Message Queues

Some operations should not block an HTTP request.

Examples:

- Sending emails
- Processing uploaded videos
- Generating reports
- Sending bulk notifications
- Processing large files
- Running scheduled tasks

Background jobs move time-consuming work outside the immediate request-response cycle.

### 30.1 Basic Queue Architecture

```text id="79c9ba"
Client Request
     |
     v
Backend API
     |
     v
Message Queue
     |
     v
Background Worker
     |
     v
External Service / Database
```

### 30.2 Common Technologies

- BullMQ with Redis
- RabbitMQ
- Apache Kafka
- Amazon SQS

These tools solve different messaging and event-processing problems. Select one based on delivery requirements, ordering, throughput, operational complexity, and infrastructure.

### 30.3 Important Queue Concepts

**Retry**

Attempts a failed job again.

**Backoff**

Waits before retrying a failed job.

**Dead-letter queue**

Stores messages that cannot be processed successfully after the configured attempts.

**Idempotent processing**

Ensures repeated processing does not create unintended duplicate effects.

**Job monitoring**

Tracks waiting, active, completed, and failed jobs.

### 30.4 Example Node.js Worker Concept

```javascript id="3y0q5q"
async function processEmailJob(job) {
  const { recipient, subject, message } = job.data;

  await emailService.send({
    recipient,
    subject,
    message,
  });
}
```

A production worker should also implement error handling, retry policies, monitoring, and safe shutdown.

## 31. Real-Time Communication Architecture

Some applications need immediate communication between clients and servers.

Examples:

- Chat applications
- Live dashboards
- Multiplayer games
- Collaborative editors
- Real-time notifications
- Live tracking

### 31.1 WebSockets

WebSockets provide a persistent, bidirectional communication channel between a client and server.

Unlike ordinary HTTP request-response communication, either side can send messages over the established connection.

### 31.2 Socket.IO

Socket.IO provides event-based communication with additional features such as reconnection behavior and fallback mechanisms.

Example server:

```javascript id="4d64wn"
const { Server } = require("socket.io");

const io = new Server(3000, {
  cors: {
    origin: "http://localhost:5173",
  },
});

io.on("connection", (socket) => {
  console.log("Connected:", socket.id);

  socket.on("join-room", (roomId) => {
    socket.join(roomId);
  });

  socket.on("send-message", ({ roomId, message }) => {
    io.to(roomId).emit("new-message", {
      message,
      sentAt: new Date().toISOString(),
    });
  });

  socket.on("disconnect", () => {
    console.log("Disconnected:", socket.id);
  });
});
```

For production:

- Authenticate connections.
- Authorize room membership.
- Validate incoming events.
- Apply message size limits.
- Add rate limiting.
- Use shared infrastructure for multi-instance deployments where necessary.
- Monitor connections and failures.

## 32. Scalability Architecture

Scalability is the ability of a system to handle increased workload.

Two common approaches are vertical and horizontal scaling.

### 32.1 Vertical Scaling

Increase the resources of one server.

Examples:

- More CPU
- More RAM
- Faster storage

Advantages:

- Simpler architecture
- Often easier to implement initially

Limitations:

- Hardware limits
- Potentially higher costs
- A single server can remain a failure point

### 32.2 Horizontal Scaling

Add more application instances.

Example:

```text id="9gj6pf"
             Load Balancer
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Server 1 Server 2 Server 3
          |       |       |
          +-------+-------+
                  |
                  v
             Shared Database
```

Advantages:

- More capacity
- Better distribution of traffic
- Potentially improved availability

Considerations:

- Shared session management
- Database connection limits
- Distributed caching
- Load balancing
- Shared file storage
- Distributed coordination

### 32.3 Stateless Application Design

A stateless application instance does not rely on local in-memory state to maintain essential user session information between requests.

Externalize shared state when multiple instances must access it.

Examples:

- Shared session storage
- Database-backed state
- Redis
- Object storage

Stateless application instances are generally easier to scale horizontally.

## 33. Reliability and Fault Tolerance

A reliable system should continue operating or recover gracefully when components fail.

### 33.1 Common Failure Scenarios

- Database unavailable
- External API timeout
- Network interruption
- Server crash
- Disk exhaustion
- Worker failure
- Invalid configuration
- Traffic spike

### 33.2 Important Resilience Techniques

**Timeouts**

Prevent operations from waiting indefinitely.

**Retries**

Retry temporary failures with controlled limits and backoff.

**Circuit breakers**

Temporarily stop calls to an unhealthy dependency to prevent cascading failures.

**Rate limiting**

Control request volume.

**Health checks**

Verify whether services are functioning.

**Graceful degradation**

Preserve essential functionality when non-critical components fail.

**Backups and recovery**

Protect data and restore service after failures.

### 33.3 Avoid Infinite Retries

Retries should have:

- A maximum attempt count
- Appropriate delay
- Exponential backoff where useful
- Jitter to reduce synchronized retry spikes
- Clear failure handling

Not every operation is safe to retry. Consider idempotency before retrying writes or payments.

## 34. Database Connection Management

Applications should manage database connections efficiently.

Opening a new connection for every request can create unnecessary overhead.

Connection pooling allows applications to reuse a controlled set of database connections.

Consider:

- Maximum pool size
- Minimum pool size
- Connection timeout
- Idle connection timeout
- Database capacity
- Number of application instances

When horizontally scaling, calculate the total potential database connections across all instances.

A connection pool configured independently on every server can still overwhelm the database.

## 35. API Gateway and Reverse Proxy

An API gateway provides a common entry point for APIs and can manage cross-cutting concerns.

Possible responsibilities:

- Request routing
- Authentication integration
- Rate limiting
- Request logging
- TLS termination
- API version routing

A reverse proxy receives client requests and forwards them to backend servers.

Examples:

- Nginx
- HAProxy
- Traefik
- Cloud-based API gateways

### 35.1 Example Deployment Flow

```text id="z0p0sc"
Internet
   |
   v
DNS / CDN
   |
   v
Reverse Proxy
   |
   v
Application Server
   |
   +------> Database
   |
   +------> Redis
   |
   +------> Object Storage
```

A reverse proxy and an API gateway can overlap in functionality, but they are not identical concepts.

Choose the capabilities required by the application.

## 36. Complete Node.js Architecture Example

Consider a production-oriented task management application.

### 36.1 Proposed Project Structure

```text id="p5m08x"
task-management/
|
|-- src/
|   |
|   |-- config/
|   |   |-- database.js
|   |   `-- environment.js
|   |
|   |-- modules/
|   |   |
|   |   |-- auth/
|   |   |   |-- auth.routes.js
|   |   |   |-- auth.controller.js
|   |   |   `-- auth.service.js
|   |   |
|   |   |-- users/
|   |   |   |-- user.routes.js
|   |   |   |-- user.controller.js
|   |   |   |-- user.service.js
|   |   |   `-- user.repository.js
|   |   |
|   |   `-- tasks/
|   |       |-- task.routes.js
|   |       |-- task.controller.js
|   |       |-- task.service.js
|   |       `-- task.repository.js
|   |
|   |-- middleware/
|   |   |-- authenticate.js
|   |   |-- authorize.js
|   |   |-- validate.js
|   |   `-- error-handler.js
|   |
|   |-- utils/
|   |
|   |-- app.js
|   `-- server.js
|
|-- tests/
|-- .env.example
|-- package.json
`-- README.md
```

This structure is a starting point. Add modules and layers when they provide meaningful separation.

### 36.2 Application Entry Point

Example `app.js`:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/health", (req, res) => {
  res.status(200).json({
    success: true,
    message: "Application is healthy",
  });
});

module.exports = app;
```

Example `server.js`:

```javascript
require("dotenv").config();

const app = require("./app");

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

This is a minimal example. A real application must initialize its database, validate configuration, register routes, and handle startup and shutdown failures.

### 36.3 Architecture Decisions

For this application, the team might decide:

- Use a modular monolith initially.
- Separate authentication, users, and tasks into modules.
- Use a relational database for structured business data.
- Use REST APIs for standard client-server communication.
- Use Socket.IO for selected real-time features.
- Use Redis for caching or shared session infrastructure where needed.
- Store uploaded files in object storage.
- Use automated tests and CI/CD.
- Add monitoring and centralized logging.

The architecture should evolve as requirements and operational needs change.

## 37. Architecture Review Checklist

### System Design

- [ ] System requirements are understood.
- [ ] Main components are identified.
- [ ] Component responsibilities are documented.
- [ ] Architecture style is selected.
- [ ] Communication between components is defined.
- [ ] Architecture diagrams are available.

### Application Structure

- [ ] Modules have clear responsibilities.
- [ ] Business logic is separated from HTTP handling.
- [ ] Dependencies are understandable.
- [ ] Shared functionality is organized.
- [ ] Circular dependencies are avoided.

### Database and APIs

- [ ] Entities and relationships are documented.
- [ ] Data constraints are considered.
- [ ] Indexing requirements are reviewed.
- [ ] Transaction boundaries are understood.
- [ ] API naming is consistent.
- [ ] Status codes are appropriate.
- [ ] Validation and error handling are standardized.
- [ ] API documentation is maintained.

### Security

- [ ] Authentication is designed.
- [ ] Authorization is enforced server-side.
- [ ] Sensitive data is protected.
- [ ] External inputs are validated.
- [ ] Secrets are managed securely.
- [ ] API abuse protections are considered.

### Scalability and Reliability

- [ ] Expected traffic is considered.
- [ ] Caching requirements are evaluated.
- [ ] Background processing is evaluated.
- [ ] Database connections are managed.
- [ ] Failure scenarios are identified.
- [ ] Backup and recovery plans exist.
- [ ] Monitoring and logging are planned.

### Maintainability

- [ ] Important architecture decisions are documented.
- [ ] Testing boundaries are clear.
- [ ] Complexity is proportional to project needs.
- [ ] The team understands the design.
- [ ] Future changes can be accommodated.

## 38. Final Advice

Good software architecture is not about using the largest number of technologies or the most complicated design patterns.

It is about making deliberate decisions that solve real problems.

Remember:

1. Understand requirements before designing the system.
2. Start with the simplest architecture that meets the requirements.
3. Separate responsibilities.
4. Keep business logic independent where practical.
5. Design APIs consistently.
6. Protect every important operation.
7. Plan for failures, not just successful requests.
8. Document significant decisions.
9. Measure performance before optimizing.
10. Improve architecture as the product evolves.

A well-designed system should be understandable to the developers who build, operate, and maintain it.

---
