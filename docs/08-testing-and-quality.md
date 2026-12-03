# 08. Testing and Quality

## 1. Introduction

Software testing is the process of verifying that an application behaves as expected and meets its requirements.

Testing helps developers identify defects, prevent regressions, improve reliability, and build confidence before releasing software.

Software quality is broader than testing. It includes:

- Correctness.
- Reliability.
- Performance.
- Security.
- Maintainability.
- Usability.
- Accessibility.
- Compatibility.
- Scalability.

Testing should be part of the entire software development lifecycle, not something performed only before deployment.

## 2. Why Software Testing Is Important

Testing provides several benefits.

### 2.1 Detect defects early

Finding defects during development is generally easier and less expensive than discovering them after production deployment.

### 2.2 Prevent regressions

A regression occurs when a new change breaks functionality that previously worked.

Automated tests help detect these problems.

### 2.3 Verify requirements

Tests help confirm that implemented functionality matches documented requirements and acceptance criteria.

### 2.4 Improve maintainability

A reliable test suite makes it safer to modify existing code and introduce new features.

### 2.5 Reduce production risks

Testing can identify problems before users experience them.

### 2.6 Improve developer confidence

Developers can make changes with greater confidence when important application behavior is covered by meaningful tests.

## 3. Understanding Software Quality

Quality is not determined only by whether an application works.

A good application should also be understandable, maintainable, secure, and reliable.

### 3.1 Functional quality

Functional quality focuses on whether the application performs its intended operations.

Examples:

- Users can register.
- Users can log in.
- Users can create tasks.
- Payments are processed correctly.
- Reports contain accurate information.

### 3.2 Non-functional quality

Non-functional quality focuses on how well the application operates.

Examples:

- Response time.
- Availability.
- Security.
- Accessibility.
- Scalability.
- Reliability.
- Maintainability.

### 3.3 Quality assurance and quality control

These terms are related but different.

**Quality Assurance (QA)**

Focuses on improving the processes used to prevent defects.

Examples:

- Development standards.
- Code review policies.
- Testing strategies.
- Development workflows.
- Process audits.

**Quality Control (QC)**

Focuses on checking the actual software to identify defects.

Examples:

- Running test cases.
- Inspecting application behavior.
- Validating API responses.
- Performing compatibility tests.

Both contribute to overall software quality.

## 4. Software Testing Principles

The following principles provide a foundation for effective testing.

### 4.1 Testing shows the presence of defects

Testing can reveal defects, but passing tests cannot prove that software is completely defect-free.

### 4.2 Exhaustive testing is impractical

Testing every possible input and execution path is usually impossible.

Prioritize important and high-risk scenarios.

### 4.3 Test early

Start testing during requirements and design rather than waiting until development is complete.

### 4.4 Defects cluster together

A relatively small number of components may contain a large proportion of defects.

Use historical defect information and risk analysis to prioritize testing.

### 4.5 Repeating the same tests loses effectiveness

Existing tests may stop finding new defects over time.

Review and update test cases as the application evolves.

### 4.6 Testing depends on context

A banking application, online store, healthcare system, and personal blog have different quality and risk requirements.

Choose testing methods based on the application.

### 4.7 Absence of errors is not enough

An application can work without obvious defects but still fail to meet user needs.

Verify that the product solves the intended problem.

## 5. Understanding the Software Testing Lifecycle

Software testing follows a structured process.

A typical testing lifecycle includes:

1. Requirement analysis.
2. Test planning.
3. Test case design.
4. Test environment preparation.
5. Test execution.
6. Defect reporting.
7. Retesting and regression testing.
8. Test closure and reporting.

### 5.1 Requirement analysis

Understand what needs to be tested.

Review:

- Functional requirements.
- Non-functional requirements.
- User stories.
- Acceptance criteria.
- Business rules.
- Edge cases.

### 5.2 Test planning

Define:

- Testing scope.
- Testing objectives.
- Testing methods.
- Required resources.
- Test environments.
- Responsibilities.
- Schedule.
- Risks.

### 5.3 Test case design

Prepare test scenarios and expected outcomes.

Example:

| Field | Example |
|---|---|
| Test ID | LOGIN-001 |
| Feature | User login |
| Scenario | Login with valid credentials |
| Input | Valid email and password |
| Expected result | User is authenticated |
| Priority | High |

### 5.4 Test environment preparation

Set up the required environment:

- Application build.
- Database.
- Test accounts.
- Configuration.
- Test data.
- External service mocks or test environments.

### 5.5 Test execution

Execute test cases and record:

- Passed tests.
- Failed tests.
- Blocked tests.
- Unexpected behavior.
- Evidence such as logs or screenshots.

### 5.6 Defect reporting

Create a clear bug report containing:

- Summary.
- Reproduction steps.
- Expected result.
- Actual result.
- Environment.
- Severity and priority.
- Supporting evidence.

### 5.7 Retesting and regression testing

**Retesting** verifies that a reported defect has been fixed.

**Regression testing** checks whether a change has affected previously working functionality.

### 5.8 Test closure

Review testing results and document:

- Total tests executed.
- Passed and failed tests.
- Open defects.
- Known limitations.
- Remaining risks.
- Release recommendation.

## 6. Types of Software Testing

Software testing can be classified in several ways.

### 6.1 Manual testing

Manual testing involves a person executing test scenarios without relying on automated test scripts for the execution.

Examples:

- Checking a login form.
- Verifying navigation.
- Testing responsive layouts.
- Exploring unexpected user behavior.

Advantages:

- Useful for exploratory testing.
- Helps evaluate usability.
- Can identify unexpected behavior.
- Does not always require automation infrastructure.

Limitations:

- Repetitive.
- Time-consuming.
- More susceptible to human error.
- Difficult to repeat at large scale.

### 6.2 Automated testing

Automated testing uses tools and scripts to execute tests and compare actual results with expected results.

Examples:

- API tests.
- Unit tests.
- Browser automation.
- Regression suites.
- CI pipeline checks.

Advantages:

- Repeatable.
- Faster for repeated execution.
- Useful for regression testing.
- Can run automatically in CI/CD pipelines.

Limitations:

- Requires initial implementation effort.
- Tests need maintenance.
- Poorly designed tests can create false confidence.
- Not every user experience can be evaluated effectively through automation.

### 6.3 Manual vs automated testing

| Area | Manual | Automated |
|---|---|---|
| Execution | Human-driven | Script-driven |
| Repetition | Slower | Faster |
| Initial setup | Usually lower | Usually higher |
| Regression testing | Time-consuming | Well suited |
| Exploratory testing | Very useful | Limited |
| Maintenance | Test procedures | Test scripts and infrastructure |

A good testing strategy combines both approaches.

## 7. Levels of Software Testing

Testing levels describe how much of an application is tested together.

The common levels are:

1. Unit testing.
2. Integration testing.
3. System testing.
4. Acceptance testing.

### 7.1 Unit testing

Unit testing verifies small, isolated pieces of code.

Examples:

- A function that calculates a discount.
- A utility that validates an email address.
- A function that formats dates.
- A service method that calculates a task's completion percentage.

Example using Node.js:

```javascript
function calculateDiscount(price, percentage) {
  return price * (percentage / 100);
}

const result = calculateDiscount(1000, 10);

console.log(result); // 100
```

A unit test verifies the function's behavior for different inputs.

Unit tests should generally be fast, focused, and independent.

### 7.2 Integration testing

Integration testing verifies that multiple components work correctly together.

Examples:

- API route connected to a service.
- Service connected to a database.
- Authentication middleware connected to user records.
- Application connected to an external payment service.

For example, an integration test may verify that creating a user through an API correctly stores the record in a test database.

### 7.3 System testing

System testing evaluates the complete integrated application against its requirements.

Examples:

- User registration and login.
- Creating and updating tasks.
- Generating reports.
- Completing an order.
- Verifying application workflows.

### 7.4 Acceptance testing

Acceptance testing verifies whether the application meets business and user expectations.

It may be performed by:

- Product owners.
- Business stakeholders.
- Customers.
- End users.
- Dedicated acceptance testing teams.

Example:

A stakeholder verifies that a user can create a task, assign it to a team member, and track its status according to the agreed requirements.

### 7.5 Testing levels comparison

| Level | Focus | Example |
|---|---|---|
| Unit | Individual component | Discount calculation |
| Integration | Component interaction | API and database |
| System | Complete application | Full task management workflow |
| Acceptance | Business requirements | Stakeholder approval |

## 8. The Testing Pyramid

The testing pyramid is a model for organizing automated tests.

It generally recommends:

- Many unit tests.
- A smaller number of integration tests.
- Fewer end-to-end tests.

```text
              /\
             /  \
            / E2E\
           /------\
          /        \
         /Integration\
        /------------\
       /              \
      /   Unit Tests   \
     /__________________\
```

### 8.1 Unit test layer

Characteristics:

- Fast execution.
- Tests small units.
- Easier failure diagnosis.
- Usually inexpensive to maintain.

### 8.2 Integration test layer

Characteristics:

- Tests interactions between components.
- May use a database or test services.
- Takes longer than most unit tests.
- Helps detect configuration and integration problems.

### 8.3 End-to-end test layer

Characteristics:

- Tests complete user workflows.
- May use a real browser.
- Covers multiple system components.
- Can be slower and more sensitive to environment changes.

### 8.4 Important consideration

The testing pyramid is a guideline, not a strict rule.

The ideal test distribution depends on the application's architecture, risks, and business requirements.

For example, a data-processing service may need extensive integration testing, while a complex web interface may require meaningful browser automation.

## 9. Understanding Test Scenarios and Test Cases

A test scenario describes what needs to be verified.

A test case provides specific steps, input data, and expected results.

### 9.1 Example: Login feature

Test scenarios:

- Login with valid credentials.
- Login with incorrect password.
- Login with an unknown email.
- Login with empty fields.
- Login with an invalid email format.
- Login with a disabled account.
- Login after repeated failed attempts.

### 9.2 Example test case

| Field | Value |
|---|---|
| Test ID | LOGIN-001 |
| Scenario | Successful login |
| Preconditions | User account exists |
| Input | Valid email and password |
| Steps | Open login page, enter credentials, submit |
| Expected result | User reaches authenticated area |
| Priority | High |
| Status | Not executed |

### 9.3 Test case design techniques

Common techniques include:

**Equivalence partitioning**

Divide input values into groups expected to behave similarly.

Example: If an age field accepts values from 18 to 60, consider valid and invalid input groups.

**Boundary value analysis**

Test values at and around important boundaries.

Example:

- 17.
- 18.
- 19.
- 59.
- 60.
- 61.

**Decision table testing**

Use a table to test combinations of conditions and their expected outcomes.

**State transition testing**

Verify how the system behaves when moving between states.

Example:

```text
Pending -> In Progress -> Completed
```

A completed task may not be allowed to return to pending, depending on business rules.

**Error guessing**

Use experience to identify likely failure cases, such as missing values, invalid formats, or repeated requests.

## 10. Test Planning Checklist

Before starting a testing activity:

- [ ] Requirements are understood.
- [ ] Testing scope is defined.
- [ ] Critical workflows are identified.
- [ ] Test scenarios are documented.
- [ ] Expected results are defined.
- [ ] Test data is prepared.
- [ ] Test environment is available.
- [ ] Required tools are selected.
- [ ] Risks and dependencies are identified.
- [ ] Defect reporting process is established.
- [ ] Test execution and reporting responsibilities are assigned.

## 11. Functional Testing

Functional testing verifies whether application features behave according to their requirements.

It focuses on what the system does.

### 11.1 Examples of functional testing

For an e-commerce application:

- User registration.
- User login.
- Product search.
- Adding products to a cart.
- Applying discount codes.
- Checkout.
- Payment processing.
- Order tracking.

### 11.2 Functional testing checklist

For each feature, verify:

- Valid inputs.
- Invalid inputs.
- Missing inputs.
- Boundary conditions.
- Expected responses.
- Error handling.
- User permissions.
- Data persistence.
- Relevant business rules.

## 12. Non-Functional Testing

Non-functional testing verifies how well an application operates.

It focuses on system characteristics rather than individual features.

### 12.1 Performance testing

Checks how quickly and efficiently an application responds.

Examples:

- API response time.
- Page loading time.
- Database query performance.
- Application throughput.

### 12.2 Load testing

Evaluates application behavior under an expected workload.

Example:

Testing whether an API can handle 1,000 concurrent virtual users under a defined workload.

### 12.3 Stress testing

Pushes an application beyond its expected operating capacity to understand how it behaves under extreme conditions.

It helps identify:

- Breaking points.
- Resource exhaustion.
- Failure behavior.
- Recovery characteristics.

### 12.4 Scalability testing

Evaluates whether an application can handle increasing workloads by adding resources or changing its architecture.

### 12.5 Security testing

Identifies weaknesses that could compromise:

- Confidentiality.
- Integrity.
- Availability.
- Authentication.
- Authorization.
- Data protection.

### 12.6 Usability testing

Evaluates how easily users can understand and operate an application.

It may involve observing real users performing common tasks.

### 12.7 Accessibility testing

Checks whether people with different abilities can use the application.

Examples:

- Keyboard navigation.
- Screen reader compatibility.
- Color contrast.
- Form labels.
- Alternative text for images.

### 12.8 Compatibility testing

Checks whether software works across supported environments.

Examples:

- Different browsers.
- Different operating systems.
- Different devices.
- Different screen sizes.
- Different runtime versions.

## 13. Smoke Testing

Smoke testing is a preliminary check that verifies whether the major application functions are working after a new build or deployment.

It helps determine whether the build is stable enough for more detailed testing.

### 13.1 Example smoke test

For a TaskFlow application:

- Application starts successfully.
- Health endpoint responds.
- Login endpoint is accessible.
- Database connection works.
- Authenticated user can access the dashboard.
- Main task endpoint responds.

### 13.2 When to perform smoke testing

- After a new build.
- After deployment to a test environment.
- After major infrastructure changes.
- Before starting a larger testing cycle.

Smoke tests should cover critical functionality without attempting exhaustive validation.

## 14. Sanity Testing

Sanity testing is a focused check performed after a specific change or bug fix.

It verifies that the affected functionality behaves as expected.

### Example

A developer fixes an issue in the password reset API.

Sanity testing may verify:

- Password reset request works.
- Valid reset tokens are accepted.
- Invalid tokens are rejected.
- New passwords can be used for login.

### Smoke testing vs sanity testing

| Area | Smoke Testing | Sanity Testing |
|---|---|---|
| Purpose | Check basic build stability | Check a specific change |
| Scope | Broad and shallow | Narrow and focused |
| Timing | After a new build | After a change or fix |
| Coverage | Major application functions | Affected functionality |

## 15. Regression Testing

Regression testing verifies that recent changes have not broken previously working functionality.

It is particularly important when applications contain interconnected modules.

### 15.1 Example

Suppose a developer modifies the authentication module.

Regression testing may include:

- Existing login functionality.
- User registration.
- Password reset.
- Protected API routes.
- User profile access.
- Session expiration.
- Role-based permissions.

### 15.2 Regression testing strategies

**Retest all**

Execute the complete relevant test suite.

**Selective regression**

Execute tests related to the changed functionality and affected dependencies.

**Prioritized regression**

Run the highest-risk and most important tests first.

### 15.3 Automating regression tests

Automate stable, repeatable scenarios such as:

- Login and logout.
- CRUD operations.
- Payment workflows.
- Permission checks.
- Critical API responses.

Run these tests whenever important changes are introduced.

## 16. Exploratory Testing

Exploratory testing involves learning about the application, designing tests, and executing them while exploring its behavior.

Unlike predefined test cases, exploratory testing allows testers to investigate unexpected behavior.

### 16.1 Example

While testing a task management application:

- Create a task.
- Submit the form multiple times.
- Refresh during submission.
- Enter very long descriptions.
- Try unsupported characters.
- Open the same task in multiple browser tabs.
- Change permissions while the task is open.

### 16.2 Exploratory testing practices

- Define a testing objective.
- Explore one area at a time.
- Record important observations.
- Capture reproducible defects.
- Investigate unexpected results.
- Document areas that need additional automated coverage.

Exploratory testing complements scripted and automated testing.

## 17. API Testing

API testing verifies whether application programming interfaces behave correctly.

It checks requests, responses, authentication, validation, permissions, and business rules.

### 17.1 What should be tested?

For an API endpoint, verify:

- HTTP method.
- URL and route parameters.
- Query parameters.
- Request headers.
- Request body.
- Authentication.
- Authorization.
- HTTP status code.
- Response structure.
- Error handling.
- Data persistence.
- Performance.

### 17.2 Example API test scenarios

Consider:

```text
POST /api/v1/users
```

Possible scenarios:

| Scenario | Expected behavior |
|---|---|
| Valid user details | User is created |
| Missing email | Validation error |
| Invalid email | Validation error |
| Duplicate email | Conflict response |
| Invalid request body | Client error |
| Database unavailable | Appropriate server error |

The exact status codes and response format should follow the API contract.

### 17.3 Test an API using Postman

<Postman> is a popular tool for manually testing APIs.

Typical workflow:

1. Create a collection.
2. Add an API request.
3. Select the HTTP method.
4. Enter the endpoint URL.
5. Configure headers.
6. Add authentication if required.
7. Enter the request body.
8. Send the request.
9. Inspect the response.
10. Save useful test scenarios.

### 17.4 Example API request

```http
POST /api/v1/users
Content-Type: application/json
```

Request body:

```json
{
  "name": "John",
  "email": "john@example.com",
  "password": "ExamplePassword123!"
}
```

Example successful response:

```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": "user-123",
    "name": "John",
    "email": "john@example.com"
  }
}
```

Never return passwords or password hashes in API responses.

### 17.5 API testing tools

Common tools include:

| Tool | Purpose |
|---|---|
| Postman | Manual API testing and collections |
| Insomnia | API request and response testing |
| Bruno | Local-first API collections |
| REST Client | API testing inside VS Code |
| Supertest | HTTP integration testing for Node.js |
| curl | Command-line HTTP requests |
| Newman | Running Postman collections from the command line |

Choose tools according to project and team requirements.

## 18. Database Testing

Database testing verifies that data is stored, retrieved, updated, and deleted correctly.

### 18.1 What should be tested?

- Database connectivity.
- Schema or document validation.
- Data integrity.
- Relationships.
- Constraints.
- Transactions.
- Indexes.
- Query behavior.
- Migration scripts.
- Backup and recovery procedures.

### 18.2 CRUD testing

CRUD means:

- Create.
- Read.
- Update.
- Delete.

For a user record:

| Operation | Example validation |
|---|---|
| Create | New user is saved |
| Read | Correct user is retrieved |
| Update | User information changes |
| Delete | User is removed or deactivated |

### 18.3 Data integrity testing

Verify that the database maintains valid and consistent information.

Examples:

- Unique email constraints.
- Required fields.
- Foreign key constraints.
- Valid references.
- Appropriate data types.
- Transaction consistency.

### 18.4 Transaction testing

For operations involving multiple database changes, verify that transactions maintain consistency.

Example:

An order and its payment record should not be left in an inconsistent state if a required operation fails.

### 18.5 Test databases

Use isolated databases for automated testing.

Avoid running destructive test operations against production databases.

## 19. Frontend and UI Testing

Frontend testing verifies the behavior and presentation of the user interface.

### 19.1 What should be tested?

**Visual elements**
- Layout.
- Colors.
- Typography.
- Spacing.
- Images.
- Responsive behavior.

**User interactions**
- Buttons.
- Forms.
- Navigation.
- Dropdowns.
- Modals.
- Search and filtering.

**Application states**
- Loading.
- Success.
- Empty results.
- Validation errors.
- Server errors.
- Unauthorized access.

### 19.2 Responsive testing

Verify the interface on supported screen sizes.

Examples:

- Mobile phones.
- Tablets.
- Laptops.
- Desktop monitors.

### 19.3 Browser compatibility testing

Test supported browsers and versions.

Common browsers include:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.
- Safari.

Do not assume that behavior in one browser guarantees identical behavior elsewhere.

### 19.4 Accessibility testing

Verify:

- Keyboard accessibility.
- Visible focus indicators.
- Semantic HTML.
- Form labels.
- Alternative text.
- Color contrast.
- Screen reader support.
- Appropriate heading structure.

### 19.5 Frontend testing tools

| Tool | Purpose |
|---|---|
| Playwright | Browser automation and end-to-end testing |
| Cypress | Browser-based testing |
| Vitest | Unit and component testing |
| Jest | JavaScript testing |
| Testing Library | User-focused component testing |
| axe-core | Accessibility testing |

## 20. Test Data Management

Test data is the information used to execute test cases.

Good test data helps developers verify normal, invalid, boundary, and unusual scenarios.

### 20.1 Types of test data

**Valid data**

Values that should be accepted.

**Invalid data**

Values that should be rejected.

**Boundary data**

Values at the limits of accepted ranges.

**Missing data**

Required information that is not provided.

**Duplicate data**

Values that already exist.

**Large data**

Large inputs or datasets used to evaluate performance and limits.

### 20.2 Example: User registration

| Test data | Expected behavior |
|---|---|
| Valid email | Accepted |
| Invalid email format | Rejected |
| Missing email | Rejected |
| Existing email | Duplicate prevented |
| Very long name | Handled according to validation rules |
| Empty password | Rejected |
| Password below minimum length | Rejected |

### 20.3 Test data best practices

- Use synthetic or approved test data.
- Keep test data isolated.
- Avoid exposing personal information.
- Reset test data when required.
- Make test data reproducible.
- Cover realistic and unusual scenarios.
- Document important test data requirements.

### 20.4 Database seeding

Seeding creates predefined data for development or testing.

Example:

```javascript
const users = [
  {
    name: "John",
    email: "john@example.com"
  },
  {
    name: "Jane",
    email: "jane@example.com"
  }
];

async function seedUsers(User) {
  await User.deleteMany({});

  await User.insertMany(users);
}
```

This is a simplified example. Only use destructive operations in a dedicated test or development database.

# 21. Test Automation Fundamentals

Test automation means using software tools and scripts to execute tests automatically and verify expected results.

Instead of manually repeating the same test steps, automated tests perform them consistently.

## Benefits

- Faster execution of repetitive tests.
- Consistent test results.
- Early detection of defects.
- Easier regression testing.
- Better confidence during code changes.
- Integration with CI/CD pipelines.

## What Should Be Automated?

Good candidates include:

- Frequently used application features.
- Business-critical workflows.
- Repetitive regression tests.
- API endpoints.
- Data validation and business rules.
- Authentication and authorization scenarios.

Not every test needs automation. Exploratory testing and rapidly changing UI areas may benefit from manual testing.

# 22. Choosing a Testing Framework

A testing framework provides tools to organize, execute, and report automated tests.

Common JavaScript testing tools include:

| Tool | Purpose |
|---|---|
| Node.js Test Runner | Built-in Node.js testing |
| Jest | Unit and integration testing |
| Vitest | Fast testing, especially for modern JavaScript projects |
| Mocha | Flexible JavaScript test framework |
| Supertest | HTTP API testing |
| Playwright | Browser-based end-to-end testing |
| Cypress | Browser-based application testing |

Choose tools based on project requirements, compatibility, team experience, and maintenance needs.

# 23. Node.js Built-in Test Runner

Node.js includes a built-in test runner through the `node:test` module.

It allows developers to write tests without installing an additional testing framework.

## Example project structure

```text
project/
├── src/
│   └── calculator.js
├── test/
│   └── calculator.test.js
└── package.json
```

## Step 1: Create a function

`src/calculator.js`

```javascript
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

module.exports = {
  add,
  subtract
};
```

## Step 2: Write a test

`test/calculator.test.js`

```javascript
const test = require('node:test');
const assert = require('node:assert/strict');

const { add, subtract } = require('../src/calculator');

test('should add two numbers', () => {
  assert.equal(add(5, 3), 8);
});

test('should subtract two numbers', () => {
  assert.equal(subtract(5, 3), 2);
});
```

## Step 3: Run tests

```bash
node --test
```

Node.js discovers and executes matching test files.

## Important assertion methods

```javascript
assert.equal(actual, expected);
assert.deepEqual(actual, expected);
assert.ok(value);
assert.throws(() => {
  // Function expected to throw
});
```

Use assertions to verify actual behavior against expected behavior.

# 24. Testing with Jest

Jest is a popular JavaScript testing framework.

## Step 1: Install Jest

```bash
npm install --save-dev jest
```

## Step 2: Configure package.json

```json
{
  "scripts": {
    "test": "jest"
  }
}
```

## Step 3: Create a function

`calculator.js`

```javascript
function multiply(a, b) {
  return a * b;
}

module.exports = multiply;
```

## Step 4: Create a test file

`calculator.test.js`

```javascript
const multiply = require('./calculator');

describe('Calculator', () => {
  test('should multiply two numbers', () => {
    expect(multiply(4, 5)).toBe(20);
  });

  test('should return zero when multiplying by zero', () => {
    expect(multiply(10, 0)).toBe(0);
  });
});
```

## Step 5: Run tests

```bash
npm test
```

Jest executes the test cases and reports whether they pass or fail.

For projects using ES modules, configure the test environment appropriately rather than mixing CommonJS and ES module syntax without configuration.

# 25. Unit Testing Best Practices

Unit tests should verify one small unit of behavior independently.

Follow these practices:

- Test one behavior at a time.
- Use meaningful test names.
- Test normal and exceptional cases.
- Avoid dependencies on external services.
- Keep tests independent.
- Avoid unnecessary complex test setup.
- Verify observable behavior rather than implementation details.

## Arrange, Act, Assert pattern

A common testing structure is:

1. Arrange: Prepare test data and dependencies.
2. Act: Execute the function.
3. Assert: Verify the result.

Example:

```javascript
test('should calculate total price', () => {
  // Arrange
  const price = 100;
  const quantity = 2;

  // Act
  const total = price * quantity;

  // Assert
  assert.equal(total, 200);
});
```

# 26. Integration Testing with Supertest

Integration tests verify whether multiple application components work together correctly.

For example, an API integration test may verify:

- Express routes.
- Middleware.
- Controllers.
- Services.
- Database interactions.

Supertest is commonly used to test HTTP applications.

## Step 1: Install dependencies

```bash
npm install --save-dev jest supertest
```

## Step 2: Create an Express application

`app.js`

```javascript
const express = require('express');

const app = express();

app.use(express.json());

app.get('/api/health', (req, res) => {
  res.status(200).json({
    success: true,
    message: 'Server is healthy'
  });
});

module.exports = app;
```

Keep application creation separate from starting the HTTP server. This makes the application easier to test.

## Step 3: Create the test

`app.test.js`

```javascript
const request = require('supertest');
const app = require('./app');

describe('Health API', () => {
  test('should return healthy response', async () => {
    const response = await request(app)
      .get('/api/health');

    expect(response.status).toBe(200);

    expect(response.body).toEqual({
      success: true,
      message: 'Server is healthy'
    });
  });
});
```

## Step 4: Run the test

```bash
npm test
```

This verifies that the Express application returns the expected HTTP response.

For database integration tests, use a dedicated test database and clean up test data after execution.

# 27. Mocking, Stubbing and Test Doubles

Sometimes tests depend on external services or expensive operations.

Examples:

- Payment gateways.
- Email services.
- SMS providers.
- Third-party APIs.
- Database operations.
- File storage services.

Calling real services in every test can make tests slow, unreliable, or expensive.

Test doubles provide controlled replacements for dependencies.

## Mocking

A mock replaces a dependency and can also verify whether it was called.

## Stubbing

A stub provides predefined responses to control test behavior.

## Fakes

A fake is a simplified working implementation of a dependency, such as an in-memory repository.

## Example

Suppose an order service sends a confirmation email.

Instead of sending a real email during testing, replace the email service with a test double.

```javascript
async function createOrder(order, emailService) {
  // Save order logic would happen here

  await emailService.send(
    order.email,
    'Order confirmed'
  );

  return {
    success: true
  };
}
```

A test can pass a fake email service:

```javascript
test('should send order confirmation', async () => {
  let emailSent = false;

  const fakeEmailService = {
    async send() {
      emailSent = true;
    }
  };

  const result = await createOrder(
    { email: 'test@example.com' },
    fakeEmailService
  );

  assert.equal(result.success, true);
  assert.equal(emailSent, true);
});
```

Use test doubles carefully. Excessive mocking can make tests pass even when real components do not work together.

# 28. End-to-End Testing

End-to-end (E2E) testing verifies a complete user workflow from beginning to end.

It tests the application from the user's perspective.

Example: An online shopping workflow:

1. Open the application.
2. Log in.
3. Browse products.
4. Add a product to the cart.
5. Complete checkout.
6. Verify the order confirmation.

E2E testing can identify problems that isolated unit tests may miss.

## Popular E2E testing tools

- Playwright.
- Cypress.
- Selenium.

## Example with Playwright

Install Playwright:

```bash
npm install --save-dev @playwright/test
```

Install the required browser binaries:

```bash
npx playwright install
```

Create a test file:

`tests/homepage.spec.js`

```javascript
const { test, expect } = require('@playwright/test');

test('homepage should display the application title', async ({ page }) => {
  await page.goto('http://localhost:3000');

  await expect(
    page.locator('h1')
  ).toBeVisible();
});
```

Run the test:

```bash
npx playwright test
```

This example assumes the application is running at `http://localhost:3000` and contains an `h1` element.

# 29. Test Coverage

Test coverage measures how much of the application code is executed during testing.

Common coverage metrics include:

| Metric | Meaning |
|---|---|
| Statement Coverage | Percentage of executed statements |
| Branch Coverage | Percentage of executed decision branches |
| Function Coverage | Percentage of executed functions |
| Line Coverage | Percentage of executed lines |

## Example

Suppose an application contains 100 executable statements.

If tests execute 80 statements:

```text
Coverage = (80 / 100) × 100

Coverage = 80%
```

Coverage helps identify untested areas, but high coverage does not automatically mean high-quality tests.

A test can execute code without checking whether its behavior is correct.

Focus on meaningful assertions and important business scenarios, not only coverage percentages.

# 30. Managing Test Data and Test Isolation

Tests should not depend on the execution order or results of other tests.

Test isolation means each test can run independently without unexpected interference.

## Best practices

- Use dedicated test databases.
- Create test data before each test when necessary.
- Remove temporary data after tests.
- Avoid using production credentials or production data.
- Use predictable test fixtures.
- Reset shared state between tests.
- Avoid relying on external services unless required.

Example:

```javascript
test('should create a user', async () => {
  const userData = {
    name: 'Test User',
    email: 'test@example.com'
  };

  // Create and verify the test user.
});
```

Use unique test identifiers when multiple tests may create similar records.

# 31. Handling Flaky Tests

A flaky test sometimes passes and sometimes fails without a relevant code change.

Common causes:

- Race conditions.
- Timing-related problems.
- Shared test data.
- Network instability.
- Uncontrolled external dependencies.
- Tests depending on execution order.
- Improper cleanup.

## How to reduce flaky tests

1. Avoid fixed sleep delays where possible.
2. Wait for actual application conditions.
3. Isolate test data.
4. Mock unstable external dependencies where appropriate.
5. Clean up after every test.
6. Investigate intermittent failures instead of repeatedly rerunning them.
7. Run important tests multiple times when diagnosing instability.

Do not hide flaky tests by automatically ignoring failures.

# 32. Test Automation Checklist

Before considering test automation complete, verify:

- [ ] Appropriate testing framework selected.
- [ ] Unit tests created for important business logic.
- [ ] Integration tests cover component interactions.
- [ ] API tests cover successful and unsuccessful requests.
- [ ] E2E tests cover critical user workflows.
- [ ] Test data is isolated from production.
- [ ] External dependencies are controlled appropriately.
- [ ] Tests clean up after execution.
- [ ] Assertions verify meaningful behavior.
- [ ] Flaky tests are investigated.
- [ ] Test commands are documented.
- [ ] Automated tests can run in CI/CD.

**Key takeaway:** Effective test automation is not about writing the maximum number of tests. It is about creating reliable tests that detect meaningful defects and protect important application behavior.

# 33. Performance Testing

Performance testing evaluates how an application behaves under different workloads.

It helps identify slow operations, resource bottlenecks, and performance limitations.

## Why Performance Testing Matters

Poor application performance can cause:

- Slow page loading.
- Delayed API responses.
- Database bottlenecks.
- Increased server resource consumption.
- Poor user experience.
- Application crashes under heavy traffic.

## Types of Performance Testing

| Type | Purpose |
|---|---|
| Load Testing | Checks behavior under expected traffic |
| Stress Testing | Checks behavior beyond normal capacity |
| Spike Testing | Checks sudden increases in traffic |
| Endurance Testing | Checks performance over an extended period |
| Scalability Testing | Checks how the system handles increasing workloads |
| Volume Testing | Checks performance with large amounts of data |

## Common Performance Testing Tools

- Apache JMeter.
- k6.
- Gatling.
- Locust.
- Artillery.

## Example: Load Testing an API with k6

Install k6 using the installation instructions for your operating system.

Create `load-test.js`:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  vus: 10,
  duration: '30s'
};

export default function () {
  const response = http.get(
    'http://localhost:5000/api/health'
  );

  check(response, {
    'status is 200': (r) => r.status === 200
  });

  sleep(1);
}
```

Run:

```bash
k6 run load-test.js
```

This example simulates 10 virtual users for 30 seconds.

Review response times, request rates, failed requests, and resource usage.

Only run load tests against systems you own or are explicitly authorized to test.

# 34. Security Testing

Security testing identifies vulnerabilities that could expose applications, users, or business data to attacks.

Security should be tested throughout development, not only before deployment.

## Important Security Testing Areas

### Authentication Testing

Verify:

- Valid login credentials work.
- Invalid credentials are rejected.
- Passwords are securely stored.
- Password reset workflows are protected.
- Sessions and tokens expire appropriately.
- Logout invalidates the relevant session or refresh token.

### Authorization Testing

Verify:

- Users cannot access another user's private data.
- Normal users cannot access administrator functionality.
- API endpoints enforce permissions.
- Role restrictions work correctly.
- Direct object references cannot bypass authorization.

### Input Validation Testing

Verify:

- Invalid data is rejected.
- Required fields are enforced.
- Unexpected data types are handled safely.
- Input length restrictions work.
- Malicious input cannot manipulate database queries.

### Common Security Risks

- SQL injection.
- NoSQL injection.
- Cross-Site Scripting (XSS).
- Cross-Site Request Forgery (CSRF).
- Broken access control.
- Authentication weaknesses.
- Sensitive data exposure.
- Insecure file uploads.

## Security Testing Tools

- OWASP ZAP.
- Burp Suite.
- npm audit.
- Snyk.
- SonarQube.

Use authorized testing environments and follow responsible security testing practices.

# 35. Accessibility Testing

Accessibility testing checks whether people with different abilities can use an application.

Important areas include:

- Keyboard navigation.
- Screen reader compatibility.
- Image alternative text.
- Form labels.
- Color contrast.
- Focus visibility.
- Semantic HTML.
- Accessible error messages.

## Example

Avoid:

```html
<div onclick="submitForm()">
  Submit
</div>
```

Prefer:

```html
<button type="button" onclick="submitForm()">
  Submit
</button>
```

Semantic elements provide better keyboard and assistive technology support.

## Accessibility Testing Tools

- axe DevTools.
- Lighthouse.
- WAVE.
- Screen readers.
- Keyboard-only manual testing.

Automated accessibility tools help identify issues, but manual testing is also necessary.

# 36. Cross-Browser and Compatibility Testing

Applications may behave differently across browsers, devices, and operating systems.

Compatibility testing verifies consistent functionality across supported environments.

## What to Test

- Chrome.
- Firefox.
- Safari.
- Edge.
- Desktop browsers.
- Mobile browsers.
- Different screen sizes.
- Different operating systems.
- Different network conditions.

The supported browser and device list should be defined according to the project's audience.

## Compatibility Checklist

- [ ] Layout works across supported screen sizes.
- [ ] Navigation functions correctly.
- [ ] Forms work correctly.
- [ ] Images and media display properly.
- [ ] Browser-specific behavior is handled.
- [ ] Keyboard navigation works.
- [ ] No important console errors occur.

# 37. Test Automation in CI/CD

Continuous Integration (CI) automatically checks code changes.

Continuous Delivery or Deployment (CD) automates the process of preparing and releasing software.

Testing is an important part of a CI/CD pipeline.

## Typical CI/CD Testing Workflow

1. Developer pushes code.
2. CI pipeline starts.
3. Dependencies are installed.
4. Code formatting and linting checks run.
5. Unit tests execute.
6. Integration tests execute.
7. Build verification runs.
8. Security and dependency checks run.
9. Results are reported.
10. Approved changes proceed toward deployment.

## Example: GitHub Actions Workflow

Create:

`.github/workflows/test.yml`

```yaml
name: Automated Tests

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build --if-present
```

This example assumes the project uses npm and defines a test script.

For production repositories, review and pin third-party GitHub Actions to trusted versions or commit SHAs according to your security policy.

## CI/CD Testing Best Practices

- Run tests for every pull request.
- Prevent merging when required checks fail.
- Keep CI tests independent.
- Store secrets securely.
- Separate test and production environments.
- Publish useful test reports.
- Avoid deploying when critical tests fail.

# 38. Defect and Bug Management

A defect is a problem where actual application behavior differs from expected behavior.

Effective defect management ensures issues are recorded, prioritized, assigned, fixed, and verified.

## Defect Lifecycle

A common defect lifecycle is:

1. New: Defect reported.
2. Assigned: Given to a responsible developer.
3. In Progress: Investigation or fixing started.
4. Fixed: Developer has implemented a correction.
5. Retesting: Tester verifies the correction.
6. Closed: Defect is confirmed resolved.
7. Reopened: Defect still exists or the fix is incomplete.

Teams may use different workflow statuses.

## What a Good Bug Report Contains

- Clear title.
- Application version.
- Environment details.
- Steps to reproduce.
- Expected result.
- Actual result.
- Screenshots or logs where appropriate.
- Severity and priority.
- Reproducibility information.

## Example Bug Report

```markdown
# Bug: Login fails with valid credentials

## Environment
- Browser: Chrome
- Environment: Staging

## Steps to Reproduce
1. Open the login page.
2. Enter valid credentials.
3. Click Login.

## Expected Result
User should successfully log in.

## Actual Result
Application displays an internal server error.

## Severity
High

## Priority
High
```

# 39. Defect Severity and Priority

Severity describes the impact of a defect.

Priority describes how urgently the defect should be fixed.

| Level | Example |
|---|---|
| Critical | Application-wide outage or serious data exposure |
| High | Important functionality unavailable |
| Medium | Feature works incorrectly with a workaround |
| Low | Minor visual or usability issue |

Severity and priority are related but not identical.

For example, a minor spelling mistake on a highly visible launch page may receive a higher business priority than its technical severity suggests.

# 40. Test Reports and Quality Metrics

Test reports help teams understand application quality and testing progress.

Useful metrics include:

| Metric | What It Measures |
|---|---|
| Test Pass Rate | Percentage of tests passing |
| Test Failure Rate | Percentage of tests failing |
| Test Coverage | Code executed by tests |
| Defect Density | Defects relative to software size |
| Defect Leakage | Defects discovered after release |
| Mean Time to Detect | Average time to identify an issue |
| Mean Time to Resolve | Average time to resolve an issue |
| Automation Coverage | Portion of suitable tests automated |

Metrics should support better decisions, not become targets that encourage meaningless testing.

For example, increasing test coverage without improving assertions does not necessarily improve quality.

# 41. Practical Testing Workflow for a Node.js Project

Consider a TaskFlow application with:

- User registration.
- Login.
- Task creation.
- Task updates.
- Task deletion.
- Task listing.
- Role-based access.

A practical testing strategy could look like this:

## Unit Tests

Test individual business functions:

- Validate email addresses.
- Calculate task deadlines.
- Validate task status transitions.
- Check required fields.
- Apply business rules.

## Integration Tests

Test interactions between components:

- Registration API with database.
- Login API with password verification.
- Task creation with authorization.
- Task updates with ownership checks.
- Database transaction behavior.

## API Tests

Test:

- Successful requests.
- Invalid request bodies.
- Missing authentication.
- Insufficient permissions.
- Missing records.
- Invalid identifiers.
- Pagination and filtering.

## E2E Tests

Test complete workflows:

1. Register a user.
2. Log in.
3. Create a task.
4. Update the task.
5. View the task.
6. Delete the task.
7. Verify the task no longer exists.

## Security Tests

Verify:

- Users cannot view other users' private tasks.
- Normal users cannot access administrator routes.
- Invalid tokens are rejected.
- Sensitive fields are not returned in API responses.
- Inputs are validated.

## Performance Tests

Verify:

- Task listing responds within the defined performance target.
- Pagination works with large datasets.
- Database indexes support common queries.
- The application handles expected concurrent users.

# 42. Common Testing Mistakes

Avoid these mistakes:

1. Testing only successful scenarios.
2. Ignoring edge cases.
3. Writing tests without meaningful assertions.
4. Depending on production data.
5. Running tests against production services unintentionally.
6. Ignoring failed tests.
7. Writing tests that depend on execution order.
8. Overusing mocks.
9. Ignoring security testing.
10. Treating code coverage as the only quality measure.
11. Skipping regression testing.
12. Testing only at the end of development.
13. Ignoring flaky tests.
14. Failing to test real user workflows.
15. Merging code while required CI checks are failing.

# 43. Complete Testing and Quality Checklist

## Planning

- [ ] Testing strategy defined.
- [ ] Testing scope documented.
- [ ] Acceptance criteria established.
- [ ] Test environments identified.
- [ ] Test data strategy prepared.
- [ ] Testing responsibilities assigned.

## Functional Testing

- [ ] Core business functionality tested.
- [ ] Positive scenarios tested.
- [ ] Negative scenarios tested.
- [ ] Boundary conditions tested.
- [ ] Validation rules tested.
- [ ] Error handling tested.

## Non-Functional Testing

- [ ] Performance testing completed where required.
- [ ] Security testing completed.
- [ ] Accessibility testing completed.
- [ ] Compatibility testing completed.
- [ ] Reliability requirements verified.

## Automation

- [ ] Unit tests implemented.
- [ ] Integration tests implemented.
- [ ] API tests implemented.
- [ ] Critical E2E workflows automated.
- [ ] Test doubles used appropriately.
- [ ] Test data isolated.
- [ ] Flaky tests investigated.

## CI/CD

- [ ] Tests execute automatically.
- [ ] Pull requests require relevant checks.
- [ ] Failed checks prevent approval or merging according to policy.
- [ ] Test reports are accessible.
- [ ] Build verification is configured.
- [ ] Secrets are protected.

## Release Quality

- [ ] Critical defects resolved.
- [ ] Regression testing completed.
- [ ] Acceptance criteria verified.
- [ ] Test results documented.
- [ ] Known issues communicated.
- [ ] Release approval obtained.

# 44. Final Recommendations

Quality is not something that can be added only at the end of a project. It must be considered throughout the software development lifecycle.

A strong testing strategy combines:

- Clear requirements.
- Thoughtful test planning.
- Manual and automated testing.
- Unit, integration, API, and E2E tests.
- Security and performance testing.
- Reliable CI/CD automation.
- Defect tracking.
- Continuous quality improvement.

**Remember:** The goal of testing is not to prove that software has no bugs. The goal is to discover important problems early, reduce risk, and provide confidence that the software behaves as expected.


