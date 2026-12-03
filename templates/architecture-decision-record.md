# Architecture Decision Record (ADR) Template

Use this template to document important technical and architectural decisions throughout a software project.

Each significant decision should have its own ADR file.

Recommended filename format:

```text
NNNN-short-decision-title.md
```

Example:

```text
0001-choose-database.md
0002-select-authentication-strategy.md
0003-adopt-microservices.md
```

---

## 1. ADR Metadata

| Field | Details |
|---|---|
| ADR Number | ADR-0001 |
| Title | [Decision title] |
| Status | Proposed / Accepted / Rejected / Deprecated / Superseded |
| Date | [YYYY-MM-DD] |
| Decision Owner | [Name or role] |
| Reviewers | [Names or roles] |
| Related ADRs | [Related decision references] |

---

## 2. Context

### Background

[Describe the technical or business situation that requires a decision.]

### Problem Statement

[Clearly explain the problem that needs to be solved.]

### Why Is This Decision Necessary?

[Explain why the project cannot proceed effectively without making this decision.]

### Requirements and Constraints

- [Requirement or constraint 1]
- [Requirement or constraint 2]
- [Requirement or constraint 3]

---

## 3. Decision Drivers

List the most important factors influencing the decision.

| Driver | Importance | Explanation |
|---|---|---|
| Performance | High | [Expected performance needs] |
| Scalability | High | [Expected growth] |
| Security | High | [Security requirements] |
| Maintainability | Medium | [Maintenance expectations] |
| Cost | Medium | [Budget limitations] |
| Developer Experience | Medium | [Team requirements] |

---

## 4. Considered Options

Document the alternatives evaluated.

### Option 1: [Technology or Approach]

**Description:**

[Explain the proposed option.]

**Advantages:**
- [Advantage 1]
- [Advantage 2]

**Disadvantages:**
- [Disadvantage 1]
- [Disadvantage 2]

### Option 2: [Technology or Approach]

**Description:**

[Explain the proposed option.]

**Advantages:**
- [Advantage 1]
- [Advantage 2]

**Disadvantages:**
- [Disadvantage 1]
- [Disadvantage 2]

### Option 3: [Technology or Approach]

**Description:**

[Explain the proposed option.]

**Advantages:**
- [Advantage 1]
- [Advantage 2]

**Disadvantages:**
- [Disadvantage 1]
- [Disadvantage 2]

---

## 5. Comparison Matrix

| Evaluation Criteria | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Performance | [Rating] | [Rating] | [Rating] |
| Scalability | [Rating] | [Rating] | [Rating] |
| Security | [Rating] | [Rating] | [Rating] |
| Maintainability | [Rating] | [Rating] | [Rating] |
| Cost | [Rating] | [Rating] | [Rating] |
| Team Experience | [Rating] | [Rating] | [Rating] |

Use consistent ratings and explain important trade-offs. Do not select an option based only on its total score.

---

## 6. Decision

**Selected Option:** [Chosen technology or approach]

### Decision Explanation

[Explain why this option was selected and how it satisfies the project requirements.]

### Decision Details

- [Decision detail 1]
- [Decision detail 2]
- [Decision detail 3]

---

## 7. Architecture Impact

Explain how the decision affects the system architecture.

### Affected Components

- [Component 1]
- [Component 2]

### Architecture Changes

[Describe any changes to system components, communication, data flow, or infrastructure.]

### Diagram or Reference

[Link to an architecture diagram or related technical document.]

---

## 8. Consequences

Every architectural decision has consequences, including trade-offs.

### Positive Consequences

- [Positive consequence 1]
- [Positive consequence 2]

### Negative Consequences

- [Negative consequence 1]
- [Negative consequence 2]

### Risks

- [Risk 1]
- [Risk 2]

### Mitigation

[Explain how negative consequences and risks will be managed.]

---

## 9. Implementation Plan

| Task | Owner | Priority | Status |
|---|---|---|---|
| [Implementation task 1] | [Owner] | High | Pending |
| [Implementation task 2] | [Owner] | Medium | Pending |
| [Testing and validation] | [Owner] | High | Pending |
| [Documentation update] | [Owner] | Medium | Pending |

### Validation Strategy

[Explain how the team will verify that the decision works as expected.]

---

## 10. Review and Approval

| Reviewer | Role | Decision | Date | Comments |
|---|---|---|---|---|
| [Name] | Technical Lead | Pending | [Date] | [Comments] |
| [Name] | Architect | Pending | [Date] | [Comments] |
| [Name] | Project Owner | Pending | [Date] | [Comments] |

---

## 11. Review Triggers

Revisit this decision when:

- Project requirements change significantly.
- Traffic or system scale increases.
- The selected technology becomes unsupported.
- Security requirements change.
- Operational costs become unacceptable.
- A better alternative becomes practical.

**Next Review Date:** [YYYY-MM-DD or Not Scheduled]

---

# Example ADR: Choosing a Database

The following example demonstrates how to complete an ADR.

## ADR-0001: Choose a Database for TaskFlow

**Status:** Accepted

**Date:** 2026-12-03

### Context

TaskFlow is a task-management application that needs persistent storage for users, tasks, comments, and activity records.

The application requires reliable data storage, query flexibility, indexing, and the ability to grow as usage increases.

### Considered Options

1. PostgreSQL
2. MySQL
3. MongoDB

### Decision Drivers

- Data consistency
- Query requirements
- Relationship management
- Performance
- Operational complexity
- Team experience

### Decision

Select PostgreSQL as the primary database.

### Reason

The application has structured entities and relationships. PostgreSQL provides relational constraints, transactions, indexing, and flexible querying that fit the initial requirements.

### Consequences

**Positive:**
- Strong relational data integrity.
- Transaction support.
- Flexible SQL queries.
- Mature tooling and ecosystem.

**Negative:**
- Requires relational schema design.
- Schema changes need migration management.
- Some document-oriented use cases may require additional modeling.

### Implementation Plan

1. Set up PostgreSQL.
2. Design the database schema.
3. Create migrations.
4. Configure connection pooling.
5. Add database integration tests.
6. Document backup and recovery procedures.

### Validation

- Verify transaction behavior.
- Test important queries.
- Review indexes with representative data.
- Test backup restoration.

---

## ADR Best Practices

- Create an ADR for significant architectural decisions.
- Keep each ADR focused on one decision.
- Document alternatives, not just the selected option.
- Explain trade-offs honestly.
- Record the decision date and status.
- Keep accepted ADRs in version control.
- Do not silently rewrite historical decisions.
- Create a new ADR when replacing an earlier decision.
- Link related ADRs and architecture documentation.

---

**Template Version:** 1.0

**Related Handbook Chapters:**
- Chapter 02 — Planning and Delivery
- Chapter 03 — Technology and Tool Selection
- Chapter 04 — Architecture and API Design
- Chapter 12 — Documentation and Team Practices
