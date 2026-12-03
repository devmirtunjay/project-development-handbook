# 01 - Project Discovery and Requirements Gathering

## 1. Introduction

Project discovery is the first major stage of software development.

Before designing an application or writing code, developers must understand the business problem, users, expectations, and requirements.

A common mistake is starting development immediately after receiving a project idea.

This often leads to:
- Missing features.
- Incorrect assumptions.
- Frequent requirement changes.
- Poor architecture.
- Delayed delivery.
- Increased development costs.

The purpose of project discovery is to reduce these risks.

## 2. Understand the Business Problem

Start by understanding the actual problem rather than focusing immediately on the proposed solution.

Ask:

1. What problem does the business currently face?
2. Why does this problem exist?
3. Who experiences this problem?
4. How is the problem currently handled?
5. What happens if the problem is not solved?
6. What outcome does the business expect?

### Practical Example

A client requests an Employee Management System.

Do not immediately assume that the client needs a complete HRMS.

First understand the existing process.

**Current situation:**
- Employee records are maintained in spreadsheets.
- Leave requests are submitted through email.
- Managers approve requests manually.
- HR prepares attendance reports manually.

**Identified problems:**
- Duplicate employee records.
- Slow approval processes.
- Difficult reporting.
- Lack of centralized information.

**Proposed solution:**

A web-based Employee Management System that centralizes employee records, leave requests, approvals, and reporting.

## 3. Identify Stakeholders

A stakeholder is any person or organization that influences or is affected by the project.

Common stakeholders:

| Stakeholder | Responsibility |
|---|---|
| Client | Defines business expectations. |
| Project Manager | Manages project delivery. |
| Business Analyst | Gathers and analyzes requirements. |
| UI/UX Designer | Designs user experience. |
| Frontend Developer | Develops user interfaces. |
| Backend Developer | Develops APIs and business logic. |
| QA Engineer | Tests application behavior. |
| DevOps Engineer | Manages deployment and infrastructure. |
| End User | Uses the application. |

Not every project needs all these roles. In smaller projects, one person may handle multiple responsibilities.

## 4. Conduct Requirement-Gathering Sessions

Requirement gathering means collecting information about what the application must do.

Useful techniques include:

### A. Stakeholder Interviews

Talk directly with people who understand the business process.

Example questions:

- How do you currently manage employees?
- Who can create employee records?
- Can employees edit their own information?
- Who approves leave requests?
- What happens when a request is rejected?
- What reports are required?

### B. Observation

Observe how users currently perform their work.

This helps identify problems that stakeholders may forget to mention.

### C. Existing System Analysis

If an application already exists, examine:

- Existing features.
- Current workflows.
- Database structure, if accessible.
- Known limitations.
- Integration requirements.

### D. Questionnaires

Use structured questions when requirements need to be collected from many users.

### E. Workshops

Bring stakeholders together to discuss workflows, expectations, and priorities.

## 5. Document the Requirements

Never depend only on verbal communication.

Record the information in a project requirements document.

A good requirements document should contain:

- Project overview.
- Business problem.
- Project objectives.
- Stakeholders.
- User roles.
- Functional requirements.
- Non-functional requirements.
- Constraints.
- Assumptions.
- Out-of-scope features.
- Acceptance criteria.

You can use the reusable template:

`templates/requirements-and-user-stories.md`

## 6. Identify Project Constraints and Assumptions

Constraints are limitations that affect project execution.

Examples:

- Fixed budget.
- Fixed delivery date.
- Limited development team.
- Existing infrastructure.
- Required technology stack.
- Third-party service limitations.

Assumptions are things believed to be true but not yet fully confirmed.

Examples:

- Users have internet access.
- The client will provide employee data.
- Email notifications will use an approved email provider.
- The client will provide branding assets.

Document assumptions and confirm them with stakeholders before they affect implementation.

## 7. Define Project Objectives

Objectives describe what the project should achieve.

Example:

**Objective:** Reduce manual HR operations by centralizing employee information and leave management.

Possible measurable success criteria:

- Reduce manual leave-processing time by 50%.
- Make employee records accessible through a centralized system.
- Provide role-based access to employee information.
- Generate attendance reports without manual spreadsheet preparation.

Use measurable targets where possible, and agree on how they will be measured.

## 8. Define the Project Scope

Project scope defines what is included and excluded from a particular release.

### Example: Employee Management System

**Included:**
- User authentication.
- Employee management.
- Department management.
- Leave requests.
- Leave approvals.
- Basic reporting.

**Excluded from initial release:**
- Payroll processing.
- Biometric attendance integration.
- Native mobile application.
- Advanced analytics.

Clearly documenting scope helps prevent uncontrolled feature expansion, commonly known as scope creep.

## 9. Discovery Deliverables

At the end of project discovery, aim to have:

- [ ] Business problem statement.
- [ ] Project objectives.
- [ ] Stakeholder list.
- [ ] User roles.
- [ ] Requirement-gathering notes.
- [ ] Functional requirement draft.
- [ ] Non-functional requirement draft.
- [ ] Project constraints.
- [ ] Assumptions.
- [ ] Project scope.
- [ ] Success criteria.

These deliverables become the foundation for detailed requirements and project planning.

## 10. Understand Functional Requirements

Functional requirements describe what the system must do.

They define the features, operations, and behaviors expected from the application.

### Example: Employee Management System

| ID | Functional Requirement |
|---|---|
| FR-001 | Users must be able to log in. |
| FR-002 | Administrators must be able to create employees. |
| FR-003 | Administrators must be able to update employee records. |
| FR-004 | Employees must be able to view their profiles. |
| FR-005 | Employees must be able to submit leave requests. |
| FR-006 | Managers must be able to approve or reject leave requests. |
| FR-007 | HR must be able to generate reports. |

### How to Write Good Functional Requirements

A good requirement should be:

- Clear.
- Specific.
- Testable.
- Unambiguous.
- Relevant to the business objective.

Avoid vague statements.

**Bad requirement:**

The application should manage employees properly.

**Good requirement:**

An HR administrator must be able to create an employee record by providing the employee's name, email address, department, designation, and joining date.

## 11. Understand Non-Functional Requirements

Non-functional requirements define how well the system should operate.

They describe quality attributes and system constraints.

### Important Categories

**1. Performance**

Defines how quickly the application should respond.

Example:

The employee listing API should return results within 500 milliseconds under the agreed test workload.

**2. Scalability**

Defines how the system should handle increasing users and data.

Example:

The system architecture should support horizontal scaling of backend application instances.

**3. Security**

Defines how the application protects information and operations.

Example:

Only authorized HR administrators can create employee records.

**4. Availability**

Defines how consistently the system should remain accessible.

Example:

The production application should target 99.9% monthly availability, excluding agreed maintenance windows.

**5. Reliability**

Defines how consistently the system performs without failure.

Example:

The application must handle temporary database connectivity failures without silently losing submitted transactions.

**6. Maintainability**

Defines how easily developers can modify and improve the system.

Example:

Backend modules should follow consistent coding conventions and have automated tests.

**7. Usability**

Defines how easily users can understand and operate the application.

Example:

Employees should be able to submit a leave request through a simple, accessible interface.

**8. Accessibility**

Defines whether people with different abilities can use the application.

Example:

Important form controls should support keyboard navigation and accessible labels.

### Functional vs Non-Functional Requirements

| Functional | Non-Functional |
|---|---|
| User can log in. | Login should respond within the agreed performance target. |
| Admin can create employees. | Only authorized administrators can create employees. |
| Employee can submit leave. | Leave submission must be reliable and securely processed. |
| HR can generate reports. | Reports should load within an agreed time for expected data volumes. |

## 12. Understand User Roles and Permissions

Applications often have multiple types of users.

Each role should have clearly defined permissions.

Example:

| Feature | Admin | HR | Manager | Employee |
|---|---|---|---|---|
| Create employee | Yes | Yes | No | No |
| View all employees | Yes | Yes | Team only | No |
| Edit employee | Yes | Yes | No | Own profile only |
| Submit leave | Yes | Yes | Yes | Yes |
| Approve leave | Yes | Yes | Team only | No |
| Generate reports | Yes | Yes | Limited | No |

This permission matrix helps frontend and backend developers implement consistent authorization rules.

Important: Hiding a button in the frontend is not sufficient authorization. The backend must verify permissions for every protected operation.

## 13. Convert Requirements into User Stories

User stories describe features from the perspective of the person using the application.

A common format is:

**As a [user], I want [feature], so that [benefit].**

### Examples

**Story 1: Login**

As an employee, I want to log in using my registered email and password so that I can access my account.

**Story 2: Employee Creation**

As an HR administrator, I want to create employee records so that I can maintain centralized employee information.

**Story 3: Leave Request**

As an employee, I want to submit a leave request so that my manager can review it.

**Story 4: Leave Approval**

As a manager, I want to approve or reject leave requests so that employee leave can be managed properly.

### Why Use User Stories?

- They focus on user needs.
- They explain business value.
- They help developers understand expected behavior.
- They make feature planning easier.
- They support acceptance testing.

## 14. Define Acceptance Criteria

Acceptance criteria describe the conditions that must be satisfied for a feature to be considered complete.

They should be clear and testable.

### Example: Employee Login

**User Story:**

As an employee, I want to log in using my registered email and password so that I can access my account.

**Acceptance Criteria:**

1. The login form must contain email and password fields.
2. Both fields must be validated.
3. Valid credentials must allow the user to log in.
4. Invalid credentials must return an appropriate error.
5. The application must not reveal whether an email or password alone was incorrect.
6. The backend must verify credentials securely.
7. Successful authentication must establish a secure session.
8. Protected pages must not be accessible without authentication.

### Given-When-Then Format

Acceptance criteria can also be written using Given-When-Then.

**Example:**

```text
Feature: Employee Login

Scenario: Login with valid credentials

Given the employee has an active account
And the employee is on the login page

When the employee submits valid credentials

Then the system authenticates the employee
And establishes a secure session
And redirects the employee to the dashboard
```

Another scenario:

```text
Feature: Employee Login

Scenario: Login with invalid credentials

Given the employee is on the login page

When the employee submits invalid credentials

Then the system rejects the login
And displays a generic authentication error
```

## 15. Understand Use Cases

A use case explains how an actor interacts with the system to achieve a particular goal.

### Example: Submit Leave Request

**Actor:** Employee

**Preconditions:**
- Employee has an active account.
- Employee is authenticated.
- Employee has permission to submit leave.

**Main flow:**

1. Employee opens the leave management page.
2. Employee selects leave type.
3. Employee selects start and end dates.
4. Employee enters a reason.
5. Employee submits the request.
6. System validates the submitted information.
7. System saves the request.
8. System notifies the manager.

**Alternative flows:**

- Invalid dates: System displays a validation error.
- Missing information: System requests the missing fields.
- Duplicate or overlapping request: System applies the agreed business rule and informs the employee.
- Database unavailable: System reports that submission could not be completed.

**Postcondition:**

The leave request is stored with an initial status such as `PENDING`.

## 16. Identify Business Rules

Business rules define conditions that govern how an application operates.

Example leave-management rules:

- Employees cannot request leave for dates in the past unless explicitly permitted.
- Leave end date cannot be earlier than leave start date.
- Employees cannot approve their own leave requests unless a specific policy allows it.
- Only authorized managers can approve requests assigned to them.
- Approved leave requests must retain an audit history.

Business rules should be confirmed with stakeholders, not invented by developers.

## 17. Identify Edge Cases

An edge case is an unusual situation that the application must handle correctly.

For employee management:

- Two employees have the same name.
- An employee email is already registered.
- A manager leaves the organization.
- An employee submits overlapping leave requests.
- A user attempts to access another employee's private profile.
- A database connection fails during submission.
- A user submits the same request multiple times.

Thinking about edge cases early reduces production defects.

## 18. Requirements Specification Checklist

- [ ] Functional requirements documented.
- [ ] Non-functional requirements documented.
- [ ] User roles identified.
- [ ] Permission matrix created.
- [ ] User stories written.
- [ ] Acceptance criteria defined.
- [ ] Use cases documented.
- [ ] Business rules identified.
- [ ] Edge cases identified.
- [ ] Requirements reviewed with stakeholders.

## 19. Understand MVP (Minimum Viable Product)

An MVP is the smallest usable version of a product that delivers meaningful value and allows the team to learn from real users.

The objective is not to build an incomplete or unreliable application. It is to build a focused first release with essential functionality.

### Example: Employee Management System

**MVP features:**

- User authentication.
- Employee management.
- Department management.
- Leave submission.
- Leave approval.
- Basic dashboard.

**Future features:**

- Payroll management.
- Biometric attendance.
- Advanced analytics.
- Mobile application.
- Automated performance reviews.

### How to Decide MVP Features

Consider:

1. Is this feature essential to the main business problem?
2. Can users complete the primary workflow without it?
3. Is there a simpler way to deliver the same value?
4. What is the development cost?
5. What are the risks of postponing it?

Prioritize essential workflows before optional improvements.

## 20. Prioritize Requirements

One useful prioritization method is MoSCoW.

| Priority | Description | Example |
|---|---|---|
| Must Have | Essential for the release. | Authentication |
| Should Have | Important but can be delayed. | Email notifications |
| Could Have | Useful additional functionality. | Dashboard charts |
| Won't Have | Excluded from this release. | Payroll integration |

Another technique is to compare business value with implementation effort.

For example:

| Feature | Business Value | Effort |
|---|---|---|
| Login | High | Low |
| Employee management | High | Medium |
| Leave approval | High | Medium |
| Advanced analytics | Medium | High |
| Custom themes | Low | Medium |

Prioritization should involve the product owner or relevant stakeholders.

## 21. Validate Requirements Before Development

Requirements validation ensures that the documented requirements correctly represent business needs.

Before development begins:

- Review requirements with stakeholders.
- Confirm user roles and permissions.
- Review important workflows.
- Verify acceptance criteria.
- Identify conflicting requirements.
- Confirm project scope.
- Review technical feasibility.
- Obtain stakeholder approval.

### Example

A client says:

"Managers should approve employee leave."

This requirement needs clarification.

Questions:

- Can managers approve only their own team's requests?
- Can HR override a manager's decision?
- Can approved requests be cancelled?
- Who receives notifications?
- Can managers approve requests while on leave?

Resolve these questions before implementing the workflow.

## 22. Manage Changing Requirements

Requirements can change during development because of:

- New business needs.
- Customer feedback.
- Regulatory changes.
- Technical limitations.
- Newly discovered workflows.

Changes should be managed rather than accepted without evaluation.

### Recommended Change Management Process

1. Record the requested change.
2. Understand why it is needed.
3. Identify affected features.
4. Estimate development effort.
5. Evaluate security and technical impact.
6. Evaluate schedule and budget impact.
7. Get approval from the responsible stakeholder.
8. Update documentation.
9. Update project tasks.
10. Implement and test the change.

### Example

Original requirement:

Employees can submit leave requests.

New requirement:

Employees should also be able to cancel pending leave requests.

Impact analysis:

- Frontend: Add cancellation action.
- Backend: Add cancellation endpoint.
- Database: Track cancellation status or history.
- Authorization: Verify the request belongs to the employee.
- Testing: Add cancellation scenarios.
- Notifications: Notify the manager if required.

Document the change and update the affected acceptance criteria.

## 23. Requirement Traceability

Requirement traceability helps connect business requirements to implementation and testing.

For each requirement, track:

- Requirement ID.
- User story.
- Related feature.
- API or module.
- Acceptance criteria.
- Test cases.
- Implementation status.

### Example

| Requirement ID | Feature | API | Test | Status |
|---|---|---|---|---|
| FR-001 | Login | POST /auth/login | AUTH-001 | Done |
| FR-002 | Create employee | POST /employees | EMP-001 | Pending |
| FR-003 | Submit leave | POST /leave | LEAVE-001 | Pending |
| FR-004 | Approve leave | PATCH /leave/:id | LEAVE-002 | Pending |

This makes it easier to identify missing implementation or test coverage.

## 24. Practical Example: Node.js Requirement Analysis

Let's apply the discovery process to a small project.

### Project: Task Management Application

**Business problem:**

Small teams use messages and spreadsheets to track work. Tasks are frequently missed, and team members cannot easily understand task progress.

**Proposed solution:**

Build a web-based task management application.

### A. Identify User Roles

| Role | Responsibilities |
|---|---|
| Admin | Manages users and projects. |
| Manager | Creates projects and assigns tasks. |
| Member | Views and updates assigned tasks. |

### B. Define Functional Requirements

- FR-001: Users can log in.
- FR-002: Managers can create projects.
- FR-003: Managers can create tasks.
- FR-004: Managers can assign tasks to members.
- FR-005: Members can view assigned tasks.
- FR-006: Members can update task status.
- FR-007: Managers can view project progress.

### C. Define Non-Functional Requirements

- Authentication must be secure.
- APIs must validate incoming data.
- Users must only access authorized projects and tasks.
- Application errors must be logged.
- The system must support pagination for large task lists.
- Database backups must be configured for production.

### D. Define User Stories

**Story 1**

As a manager, I want to create tasks so that I can distribute work among team members.

**Story 2**

As a member, I want to update task status so that managers can track progress.

### E. Define Acceptance Criteria

For task creation:

- The task must have a title.
- The task must belong to a valid project.
- The assigned member must exist and have access to the project.
- The manager must have permission to create tasks.
- Invalid input must return appropriate validation errors.
- Successfully created tasks must be stored in the database.

### F. Identify Initial API Requirements

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/v1/auth/login | User login |
| POST | /api/v1/projects | Create project |
| GET | /api/v1/projects | List projects |
| POST | /api/v1/tasks | Create task |
| GET | /api/v1/tasks | List accessible tasks |
| PATCH | /api/v1/tasks/:id/status | Update task status |

These are preliminary API requirements. Request and response schemas, validation, authorization, and error behavior should be designed in the API specification stage.

## 25. Common Requirement-Gathering Mistakes

Avoid these mistakes:

1. Starting development without understanding the business problem.
2. Depending only on verbal requirements.
3. Ignoring non-functional requirements.
4. Forgetting user roles and permissions.
5. Writing vague acceptance criteria.
6. Ignoring edge cases.
7. Accepting unlimited scope changes.
8. Making assumptions without confirmation.
9. Forgetting to update documentation.
10. Ignoring stakeholder approval.

## 26. Final Discovery and Requirements Checklist

### Business Understanding

- [ ] Business problem identified.
- [ ] Business objectives documented.
- [ ] Stakeholders identified.
- [ ] User roles identified.
- [ ] Existing workflows understood.

### Requirements

- [ ] Functional requirements documented.
- [ ] Non-functional requirements documented.
- [ ] Business rules documented.
- [ ] User stories created.
- [ ] Acceptance criteria written.
- [ ] Use cases documented.
- [ ] Edge cases identified.

### Scope and Prioritization

- [ ] MVP defined.
- [ ] Features prioritized.
- [ ] In-scope features documented.
- [ ] Out-of-scope features documented.
- [ ] Constraints and assumptions recorded.

### Validation

- [ ] Requirements reviewed.
- [ ] Conflicting requirements resolved.
- [ ] Technical feasibility reviewed.
- [ ] Stakeholder approval obtained.
- [ ] Change management process established.

## 27. Final Advice

A developer's responsibility is not simply to implement whatever is requested.

A good developer understands why a feature is required, how users will interact with it, what business rules apply, and what can go wrong.

Clear requirements lead to better architecture, more predictable development, and fewer surprises during production.

**Remember:** Understand first, document second, validate third, and develop after that.
