# 02 - Project Planning and Delivery

## 1. Introduction

After understanding the project requirements, the next step is planning how to deliver the application.

Project planning helps answer:

- What needs to be developed?
- Who will develop it?
- How much time will it take?
- What resources are required?
- What should be completed first?
- How will progress be tracked?
- What risks could affect delivery?

Without proper planning, development can become disorganized, deadlines can be missed, and important requirements can be forgotten.

## 2. Understand Project Planning

Project planning converts business requirements into actionable work.

A typical planning process includes:

1. Review approved requirements.
2. Identify project deliverables.
3. Break features into smaller tasks.
4. Estimate effort.
5. Identify dependencies.
6. Assign responsibilities.
7. Define milestones.
8. Identify risks.
9. Establish a delivery schedule.
10. Define how progress will be measured.

**Deliverable:** Project plan.

## 3. Identify Project Deliverables

A deliverable is a specific output that must be produced during a project.

Examples:

| Phase | Deliverable |
|---|---|
| Discovery | Requirements document |
| Design | Architecture diagram |
| UI/UX | Wireframes and design system |
| Backend | APIs and business logic |
| Frontend | Application interfaces |
| Database | Database schema and migrations |
| Testing | Test reports |
| Deployment | Production application |
| Maintenance | Monitoring and maintenance documentation |

Deliverables help stakeholders understand what they will receive.

## 4. Break Features into Smaller Tasks

Large features are difficult to estimate, assign, and track.

Break them into smaller tasks.

This process is commonly called work breakdown structure (WBS).

### Example: Authentication Module

**Feature: User Authentication**

Tasks:

1. Design authentication flow.
2. Create user database model.
3. Implement registration endpoint.
4. Implement login endpoint.
5. Implement password hashing.
6. Implement session or token handling.
7. Implement authentication middleware.
8. Implement logout.
9. Write automated tests.
10. Document authentication APIs.

Each task should have a clear outcome.

### Example Task Structure

```text
Employee Management System
│
├── Authentication
│   ├── Registration API
│   ├── Login API
│   ├── Logout API
│   ├── Password Reset
│   └── Authentication Tests
│
├── Employee Management
│   ├── Create Employee
│   ├── List Employees
│   ├── Update Employee
│   ├── Delete Employee
│   └── Employee Tests
│
└── Leave Management
    ├── Submit Leave
    ├── View Leave Requests
    ├── Approve Leave
    ├── Reject Leave
    └── Leave Tests
```

## 5. Understand Task Dependencies

A dependency means one task relies on another task being completed.

Example:

- The database schema should be agreed upon before implementing database-dependent APIs.
- Authentication should be implemented before protected user workflows can be fully tested.
- API contracts should be agreed upon before frontend and backend integration.

### Dependency Example

```text
Requirements
     |
     v
Database Design
     |
     v
Backend APIs
     |
     v
Frontend Integration
     |
     v
End-to-End Testing
     |
     v
Production Release
```

Not all work must happen sequentially. UI design, infrastructure preparation, and some backend work can happen in parallel when dependencies allow it.

## 6. Estimate Development Effort

Estimation helps teams understand how much work a feature may require.

Common estimation methods include:

### A. Time-Based Estimation

Estimate work in hours or days.

Example:

| Task | Estimate |
|---|---:|
| Database model | 3 hours |
| Login API | 5 hours |
| Authentication middleware | 3 hours |
| Automated tests | 4 hours |
| Total | 15 hours |

These are illustrative estimates, not guaranteed delivery times.

### B. Story Points

Story points represent relative effort, complexity, and uncertainty.

Example:

| Story | Points |
|---|---:|
| Simple login form | 2 |
| Employee creation | 3 |
| Leave approval workflow | 5 |
| Payment integration | 8 |

Teams can use a Fibonacci-style scale such as 1, 2, 3, 5, 8, 13.

Story points are not directly equivalent to hours.

### C. Three-Point Estimation

Estimate three possible durations:

- Optimistic (O): Best reasonable case.
- Most likely (M): Expected case.
- Pessimistic (P): Difficult but plausible case.

A commonly used weighted estimate is:

Expected time = (O + 4M + P) / 6

Example:

- Optimistic: 2 days.
- Most likely: 4 days.
- Pessimistic: 8 days.

Expected estimate:

(2 + 4 × 4 + 8) / 6 = 4.33 days.

Always account for uncertainty and dependencies.

## 7. Define Project Milestones

A milestone is an important checkpoint in project delivery.

Example:

| Milestone | Expected Outcome |
|---|---|
| M1: Planning complete | Requirements and roadmap approved |
| M2: Design complete | Architecture and UI approved |
| M3: Backend complete | Core APIs implemented |
| M4: Frontend complete | Main user workflows implemented |
| M5: Testing complete | Release candidate validated |
| M6: Production release | Application deployed |

Milestones help stakeholders track meaningful progress rather than just counting completed tasks.

## 8. Assign Responsibilities

Every task should have a clear owner.

For example:

| Task | Responsible Person |
|---|---|
| Database design | Backend developer |
| UI wireframes | UI/UX designer |
| API development | Backend developer |
| Frontend integration | Frontend developer |
| Test execution | QA engineer |
| Deployment | DevOps engineer |

In smaller teams, the same person may own several responsibilities.

Avoid tasks that have no clear owner.

## 9. Create a Project Roadmap

A roadmap shows the expected sequence of project phases and important milestones.

Example:

| Phase | Activities | Outcome |
|---|---|---|
| Week 1 | Discovery and requirements | Approved requirements |
| Week 2 | Architecture and UI/UX | Design completed |
| Weeks 3–4 | Backend development | Core APIs |
| Weeks 4–5 | Frontend development | User interfaces |
| Week 6 | Integration and testing | Release candidate |
| Week 7 | Deployment | Production release |

This is an illustrative roadmap. Actual duration depends on scope, team capacity, and complexity.

Use `templates/project-roadmap.md` to document your own roadmap.

## 10. Planning Deliverables Checklist

- [ ] Approved requirements reviewed.
- [ ] Deliverables identified.
- [ ] Features broken into tasks.
- [ ] Dependencies identified.
- [ ] Effort estimated.
- [ ] Milestones defined.
- [ ] Responsibilities assigned.
- [ ] Project roadmap prepared.
- [ ] Major risks identified.
- [ ] Stakeholders informed of the plan.

## 11. Understand Software Development Methodologies

A software development methodology defines how a team organizes, plans, develops, tests, and delivers software.

Common approaches include:

- Waterfall
- Agile
- Scrum
- Kanban
- Hybrid development

The appropriate approach depends on project requirements, team structure, uncertainty, and delivery expectations.

## 12. Understand the Waterfall Model

Waterfall is a sequential development approach.

Each major phase is completed before moving to the next phase.

### Typical Waterfall Phases

1. Requirements gathering.
2. System design.
3. Implementation.
4. Testing.
5. Deployment.
6. Maintenance.

### Example

A government project with formally approved requirements, fixed contractual milestones, and extensive documentation may use a Waterfall-style approach.

### Advantages

- Clear phases and deliverables.
- Structured documentation.
- Easier to understand project progress.
- Useful when requirements are stable.

### Disadvantages

- Changes can be expensive.
- Working software may arrive late.
- Feedback may come too late.
- Incorrect early assumptions can affect the entire project.

## 13. Understand Agile Development

Agile is an iterative and incremental approach to software development.

Instead of building the entire application before delivering anything, teams develop and release software in smaller increments.

### Agile Principles in Practice

- Deliver useful software frequently.
- Welcome changing requirements.
- Collaborate with stakeholders.
- Maintain continuous communication.
- Test throughout development.
- Improve the process regularly.

### Example

For an Employee Management System:

**Iteration 1:**
- Authentication.
- User roles.

**Iteration 2:**
- Employee management.
- Department management.

**Iteration 3:**
- Leave submission.
- Leave approval.

**Iteration 4:**
- Reporting.
- Notifications.

Each iteration produces an increment that can be reviewed and tested.

### Advantages

- Faster feedback.
- Easier adaptation to changing requirements.
- Frequent delivery.
- Better visibility into progress.

### Disadvantages

- Requires regular stakeholder involvement.
- Scope can expand without proper management.
- Delivery dates may be harder to predict.
- Poorly managed teams can lose direction.

## 14. Understand Scrum

Scrum is an Agile framework that organizes work into fixed-length iterations called sprints.

A sprint commonly lasts one to four weeks.

### Scrum Accountabilities

**Product Owner**

- Maximizes product value.
- Maintains and orders the Product Backlog.
- Clarifies product goals and priorities.

**Scrum Master**

- Helps establish Scrum effectively.
- Supports the team in removing impediments.
- Coaches the organization in Scrum practices.

**Developers**

- Build the product increment.
- Plan and manage their work.
- Maintain quality throughout the sprint.

These are Scrum accountabilities; they do not necessarily require three separate job titles in every organization.

### Scrum Events

**1. Sprint Planning**

The team discusses:
- Why the sprint is valuable.
- What can be completed.
- How the selected work will be delivered.

**2. Daily Scrum**

A short daily event for Developers to inspect progress toward the Sprint Goal and adapt their plan.

**3. Sprint Review**

The team and stakeholders inspect the outcome and discuss future adaptations.

**4. Sprint Retrospective**

The team identifies improvements to its working practices and quality.

### Scrum Artifacts

| Artifact | Purpose |
|---|---|
| Product Backlog | Ordered list of product work. |
| Sprint Backlog | Selected sprint work and delivery plan. |
| Increment | Usable product outcome. |

Each artifact has a corresponding commitment:

- Product Backlog: Product Goal.
- Sprint Backlog: Sprint Goal.
- Increment: Definition of Done.

## 15. Understand Sprint Planning

Sprint planning defines the work and objective for an upcoming sprint.

### Example: Two-Week Sprint

Sprint Goal:

Implement employee creation and employee listing.

Selected tasks:

| Task | Estimate |
|---|---:|
| Employee database model | 3 points |
| Create employee API | 5 points |
| Employee listing API | 3 points |
| Frontend employee form | 5 points |
| Employee list page | 3 points |
| API integration tests | 3 points |

Total: 22 story points.

This number is illustrative. A team should select work based on its actual capacity, historical delivery, dependencies, and uncertainty.

### Sprint Planning Checklist

- [ ] Sprint Goal defined.
- [ ] Backlog items clarified.
- [ ] Acceptance criteria reviewed.
- [ ] Dependencies identified.
- [ ] Team capacity considered.
- [ ] Tasks estimated where useful.
- [ ] Testing included.
- [ ] Sprint Backlog created.

## 16. Understand Kanban

Kanban is a method for managing and improving the flow of work.

It visualizes tasks on a board and helps teams identify bottlenecks.

### Example Kanban Board

```text
BACKLOG       TODO       IN PROGRESS       REVIEW       DONE

Task A        Task B     Task C            Task D       Task E
Task F        Task G
Task H
```

### Common Workflow Columns

- Backlog
- To Do
- In Progress
- Code Review
- Testing
- Done

Teams can customize columns to match their actual workflow.

### Work in Progress Limits

A Work in Progress (WIP) limit restricts how many tasks can be active in a particular stage.

Example:

| Column | WIP Limit |
|---|---:|
| To Do | No limit |
| In Progress | 3 |
| Code Review | 2 |
| Testing | 2 |

WIP limits encourage teams to finish existing work instead of continuously starting new tasks.

### Advantages

- Visual workflow.
- Continuous delivery.
- Easier bottleneck identification.
- Flexible task management.

## 17. Scrum vs Kanban vs Waterfall

| Aspect | Waterfall | Scrum | Kanban |
|---|---|---|---|
| Workflow | Sequential phases | Fixed-length sprints | Continuous flow |
| Planning | Usually upfront | Every sprint | Continuous |
| Delivery | Often phase or project based | Incremental | Continuous |
| Changes | More controlled | Adapted through backlog | Adapted through workflow |
| Work limits | Phase dependent | Sprint capacity | Explicit WIP limits |
| Best suited for | Stable requirements | Iterative product development | Continuous work management |

There is no universally best methodology. Select an approach that fits the project and team.

## 18. Manage the Product Backlog

A Product Backlog is an ordered list of work that may be needed to improve the product.

It can contain:

- Features.
- User stories.
- Bugs.
- Technical improvements.
- Security updates.
- Research tasks.

### Example Product Backlog

| ID | Backlog Item | Priority |
|---|---|---|
| P-001 | User login | High |
| P-002 | Create employee | High |
| P-003 | Employee listing | High |
| P-004 | Email notifications | Medium |
| P-005 | Dashboard charts | Low |

Backlog items should be clarified and reordered as the product evolves.

## 19. Track Work Using GitHub Projects

GitHub Projects can help teams organize issues, pull requests, and delivery progress.

### Recommended Setup

1. Create a GitHub repository.
2. Open the Projects section.
3. Create a new project.
4. Add project issues.
5. Create workflow statuses.
6. Add priority and iteration fields.
7. Group work by status or milestone.
8. Review progress regularly.

### Example Issue Structure

**Issue title:**

Implement employee creation API

**Description:**

Develop an API endpoint that allows authorized HR administrators to create employee records.

**Acceptance criteria:**

- [ ] Validate required fields.
- [ ] Check email uniqueness.
- [ ] Verify user permissions.
- [ ] Save the employee record.
- [ ] Return the appropriate response.
- [ ] Add automated tests.

**Labels:**

- `backend`
- `feature`
- `priority-high`

**Milestone:**

Employee Management Release

## 20. Part 2 Checklist

- [ ] Waterfall understood.
- [ ] Agile principles understood.
- [ ] Scrum accountabilities understood.
- [ ] Scrum events understood.
- [ ] Scrum artifacts understood.
- [ ] Sprint planning understood.
- [ ] Kanban workflow understood.
- [ ] WIP limits understood.
- [ ] Backlog management understood.
- [ ] GitHub Projects workflow understood.

## 21. Understand Project Risk Management

A project risk is an uncertain event or condition that could affect project objectives.

Risks can affect:

- Project cost.
- Delivery schedule.
- Application quality.
- Security.
- Performance.
- Team productivity.
- Business outcomes.

### Common Software Project Risks

| Risk | Possible Impact |
|---|---|
| Unclear requirements | Incorrect implementation |
| Developer unavailable | Delivery delays |
| Third-party API failure | Feature interruption |
| Database design problems | Performance issues |
| Security vulnerabilities | Data exposure |
| Unexpected scope changes | Increased cost |
| Infrastructure failure | Application downtime |

### Risk Management Process

1. Identify potential risks.
2. Estimate their likelihood.
3. Evaluate their impact.
4. Prioritize important risks.
5. Define mitigation strategies.
6. Assign risk owners.
7. Monitor risks throughout delivery.

### Example Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Payment API failure | Medium | High | Retry handling and fallback process |
| Developer absence | Medium | Medium | Documentation and shared ownership |
| Database performance issues | Medium | High | Indexing and performance testing |
| Security vulnerability | Low | High | Security reviews and dependency scanning |

Likelihood and impact ratings should be based on the project's actual circumstances.

## 22. Understand Risk Response Strategies

There are four commonly used risk response strategies.

### A. Avoid

Change the project plan to eliminate the risk.

Example:

Avoid an unreliable third-party service by choosing a suitable alternative.

### B. Mitigate

Reduce the likelihood or impact of the risk.

Example:

Use database backups and recovery testing to reduce the impact of database failure.

### C. Transfer

Shift responsibility for certain risks through an agreement or external service.

Example:

Use a managed cloud database with an appropriate service agreement.

Transferring responsibility does not eliminate all operational responsibility.

### D. Accept

Acknowledge a risk and decide to tolerate it.

Example:

Accept a minor delay in a non-critical feature when the cost of mitigation is greater than its expected benefit.

## 23. Manage Project Communication

Communication is important for successful project delivery.

Poor communication can result in:

- Misunderstood requirements.
- Duplicate development work.
- Delayed decisions.
- Unresolved blockers.
- Incorrect expectations.

### Common Communication Channels

| Channel | Purpose |
|---|---|
| Email | Formal communication |
| Slack / Microsoft Teams | Team discussions |
| GitHub Issues | Development tasks |
| GitHub Pull Requests | Code review |
| Project meetings | Planning and decisions |
| Documentation | Long-term project knowledge |

### Recommended Communication Practices

- Keep decisions documented.
- Share blockers early.
- Assign clear task ownership.
- Avoid ambiguous task descriptions.
- Communicate scope changes.
- Keep stakeholders informed.
- Record important meeting outcomes.

## 24. Track Project Progress

Progress tracking helps determine whether a project is moving toward its goals.

Do not measure progress only by the number of completed tasks.

Also consider quality, working software, unresolved defects, and delivery outcomes.

### Useful Project Metrics

**1. Sprint Burndown**

Shows remaining sprint work over time.

**2. Velocity**

Shows how much estimated work a Scrum team completes during a sprint.

Use historical velocity for planning, not as an individual performance target.

**3. Cycle Time**

Measures the time from starting work to completing it.

**4. Lead Time**

Measures the time from a work request being created to its delivery.

**5. Defect Rate**

Tracks defects identified in a given period or release.

**6. Deployment Frequency**

Measures how often software is deployed.

**7. Change Failure Rate**

Measures the proportion of deployments that result in a failure requiring intervention.

**8. Mean Time to Restore (MTTR)**

Measures how long it takes to restore service after an incident.

### Important Advice

Metrics should help teams improve the delivery process.

Avoid using individual task counts or story points as simplistic measures of developer productivity.

## 25. Understand Release Planning

Release planning defines which features will be delivered in a particular software release.

A release can contain multiple sprints or development iterations.

### Example Release Plan

**Release 1.0 — Employee Management System**

Included features:

- User authentication.
- Role-based access control.
- Employee management.
- Department management.
- Leave management.
- Basic reporting.

**Release 1.1**

- Email notifications.
- Improved reporting.
- Dashboard enhancements.

**Release 1.2**

- Attendance integration.
- Advanced analytics.

### Release Planning Checklist

- [ ] Release scope defined.
- [ ] Required features identified.
- [ ] Dependencies reviewed.
- [ ] Testing requirements established.
- [ ] Security requirements reviewed.
- [ ] Deployment plan prepared.
- [ ] Rollback plan prepared.
- [ ] Release communication prepared.

## 26. Manage Changes During Development

Changes are normal in software development.

However, every significant change should be evaluated.

### Recommended Change Workflow

```text
Change Request
      |
      v
Understand Requirement
      |
      v
Impact Analysis
      |
      v
Estimate Effort
      |
      v
Approval
      |
      v
Update Backlog
      |
      v
Implementation
      |
      v
Testing
      |
      v
Release
```

For significant changes, document:

- Why the change is needed.
- What existing functionality is affected.
- Whether database changes are required.
- Whether APIs must change.
- Whether security risks are introduced.
- Whether delivery dates are affected.

## 27. Practical Example: Planning a Node.js Project

Let's prepare a development plan for a Task Management Application.

### Project Overview

**Project name:** TaskFlow

**Objective:** Help small teams create projects, assign tasks, and monitor work progress.

**Example technology stack:**

| Layer | Technology |
|---|---|
| Frontend | Next.js |
| Backend | Node.js + Express.js |
| Database | MongoDB |
| Authentication | Secure session or token-based authentication |
| API | REST |
| Testing | Jest + Supertest |
| Version Control | Git + GitHub |
| Deployment | Linux VPS + Nginx |
| Process Management | PM2 |

These are example choices. Other technologies can be used.

### A. Define MVP Features

1. User registration and login.
2. Project creation.
3. Task creation.
4. Task assignment.
5. Task status updates.
6. Project task listing.

### B. Break Features into Tasks

**Authentication**

- Create user model.
- Implement registration.
- Implement login.
- Implement logout.
- Implement authentication middleware.
- Write tests.

**Project Management**

- Create project model.
- Implement project creation.
- Implement project listing.
- Implement project update.
- Implement project deletion.
- Add authorization checks.

**Task Management**

- Create task model.
- Implement task creation.
- Implement task assignment.
- Implement task listing.
- Implement task status updates.
- Add validation and tests.

### C. Create an Example Roadmap

| Week | Planned Work |
|---|---|
| 1 | Discovery, requirements and planning |
| 2 | Architecture and database design |
| 3 | Authentication and user management |
| 4 | Project management APIs |
| 5 | Task management APIs |
| 6 | Frontend development and integration |
| 7 | Testing and bug fixing |
| 8 | Deployment and production verification |

This is an illustrative schedule. Real estimates require team capacity, technical discovery, and agreed scope.

### D. Define GitHub Issues

Example issues:

| Issue | Description |
|---|---|
| #1 | Initialize backend project |
| #2 | Configure MongoDB connection |
| #3 | Create user model |
| #4 | Implement registration API |
| #5 | Implement login API |
| #6 | Implement project APIs |
| #7 | Implement task APIs |
| #8 | Write automated tests |
| #9 | Configure production deployment |

### E. Define Milestones

**Milestone 1:** Project Setup

- Repository initialized.
- Backend configured.
- Database connected.

**Milestone 2:** Authentication

- Registration.
- Login.
- Logout.
- Protected routes.

**Milestone 3:** Core Features

- Project management.
- Task management.
- Task assignment.

**Milestone 4:** Release Preparation

- Automated testing.
- Security review.
- Deployment.
- Production verification.

### F. Define the Definition of Done

A task should not be considered complete simply because the developer has written the code.

Example completion criteria:

- Requirement implemented.
- Code follows project conventions.
- Input validation implemented.
- Authorization verified.
- Automated tests pass.
- Code reviewed.
- Documentation updated where necessary.
- Changes integrated into the target branch.

The team should agree on its Definition of Done.

## 28. Common Project Planning Mistakes

Avoid these mistakes:

1. Starting development without approved requirements.
2. Creating tasks that are too large.
3. Ignoring task dependencies.
4. Underestimating development effort.
5. Assigning too much work to a sprint.
6. Ignoring testing and deployment effort.
7. Not tracking risks.
8. Accepting uncontrolled scope changes.
9. Failing to communicate blockers.
10. Treating estimates as guaranteed deadlines.
11. Ignoring technical debt.
12. Declaring features complete without verification.

## 29. Complete Project Planning Checklist

### Project Structure

- [ ] Project deliverables identified.
- [ ] Features broken into tasks.
- [ ] Dependencies documented.
- [ ] Responsibilities assigned.

### Estimation and Scheduling

- [ ] Development effort estimated.
- [ ] Team capacity considered.
- [ ] Milestones defined.
- [ ] Project roadmap created.
- [ ] Delivery expectations communicated.

### Methodology

- [ ] Development methodology selected.
- [ ] Workflow established.
- [ ] Backlog created.
- [ ] Sprint or flow planning configured.
- [ ] Definition of Done agreed.

### Risk and Communication

- [ ] Project risks identified.
- [ ] Mitigation strategies defined.
- [ ] Risk owners assigned.
- [ ] Communication channels established.
- [ ] Change management process defined.

### Delivery

- [ ] Release scope established.
- [ ] Testing activities planned.
- [ ] Deployment activities planned.
- [ ] Rollback strategy considered.
- [ ] Progress tracking established.

## 30. Final Advice

Good project planning does not mean predicting every problem or creating a perfect schedule.

It means understanding the work, managing uncertainty, communicating clearly, and delivering useful software in manageable increments.

A successful development team plans carefully, reviews progress regularly, and adapts when new information becomes available.

**Remember:** Break down the work, prioritize value, manage risks, and deliver incrementally.
