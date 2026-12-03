# Definition of Done (DoD)

## 1. Purpose

The Definition of Done (DoD) is a shared checklist of quality standards that must be satisfied before a task, feature, bug fix, or release can be considered complete.

It helps ensure that work is:
- Functionally correct.
- Tested and reviewed.
- Secure and maintainable.
- Properly documented.
- Ready for its intended environment.

The DoD should be agreed upon by the development team and applied consistently.

---

## 2. General Information

| Field | Details |
|---|---|
| Project Name | [Project Name] |
| Feature / Task | [Feature or Task Name] |
| Issue / Ticket ID | [Issue ID] |
| Developer | [Developer Name] |
| Reviewer | [Reviewer Name] |
| Target Release | [Version / Release] |
| Completion Date | [Date] |

---

## 3. Requirements and Functionality

- [ ] Requirements are understood.
- [ ] Acceptance criteria are documented.
- [ ] All required functionality is implemented.
- [ ] Business rules are correctly implemented.
- [ ] Expected user workflows work correctly.
- [ ] Edge cases are handled.
- [ ] Error scenarios are handled.
- [ ] No known critical functional defects remain.
- [ ] The implementation matches the approved scope.

---

## 4. Code Quality

- [ ] Code follows the project's coding standards.
- [ ] Code is readable and maintainable.
- [ ] Meaningful names are used for variables, functions, classes, and files.
- [ ] Unnecessary duplicate code is avoided.
- [ ] Appropriate error handling is implemented.
- [ ] No unnecessary debugging statements remain.
- [ ] No unused imports, variables, or dependencies remain.
- [ ] Complex logic has appropriate comments or documentation.
- [ ] Code formatting and linting checks pass.

---

## 5. Testing

- [ ] Unit tests are written where appropriate.
- [ ] Integration tests are written where appropriate.
- [ ] API tests pass.
- [ ] UI tests pass where applicable.
- [ ] Relevant regression tests pass.
- [ ] Negative scenarios are tested.
- [ ] Input validation is tested.
- [ ] Automated test suite passes.
- [ ] No known critical or high-priority defects remain.

**Testing evidence:**

- Test command: [Command]
- Test result: [Pass / Fail]
- Coverage: [Percentage, if applicable]
- Test report: [Link]

---

## 6. Security and Privacy

- [ ] User input is validated and sanitized appropriately.
- [ ] Authentication requirements are implemented.
- [ ] Authorization and permission checks are implemented.
- [ ] Sensitive information is not exposed.
- [ ] Secrets are stored securely.
- [ ] Database queries use safe practices.
- [ ] File uploads are validated where applicable.
- [ ] Relevant security checks are completed.
- [ ] Personal data is handled according to project requirements.
- [ ] No known critical security vulnerabilities remain.

---

## 7. Database and API

- [ ] Database changes are reviewed.
- [ ] Database migrations are included where necessary.
- [ ] Data integrity is maintained.
- [ ] API request validation is implemented.
- [ ] API responses follow project conventions.
- [ ] Appropriate HTTP status codes are returned.
- [ ] API authentication and authorization are verified.
- [ ] API documentation is updated.
- [ ] Backward compatibility is considered.
- [ ] Database queries have been reviewed for performance.

---

## 8. Frontend and User Experience

Complete this section when frontend changes are involved.

- [ ] UI matches approved designs or requirements.
- [ ] Responsive layouts work on supported screen sizes.
- [ ] Loading states are implemented.
- [ ] Empty states are handled.
- [ ] Error states are handled.
- [ ] Forms provide appropriate validation feedback.
- [ ] Accessibility requirements are considered.
- [ ] Supported browsers are tested.
- [ ] No obvious UI defects remain.

---

## 9. Performance and Reliability

- [ ] No unnecessary performance bottlenecks are introduced.
- [ ] Database queries are reasonably optimized.
- [ ] Large operations are handled appropriately.
- [ ] Resource cleanup is implemented where necessary.
- [ ] Timeouts and retries are handled where appropriate.
- [ ] Caching is used appropriately where required.
- [ ] Application behavior under expected load is considered.

---

## 10. Documentation

- [ ] README is updated if necessary.
- [ ] API documentation is updated if necessary.
- [ ] Configuration changes are documented.
- [ ] Environment variables are documented.
- [ ] Database changes are documented.
- [ ] Important technical decisions are recorded.
- [ ] Deployment instructions are updated if necessary.
- [ ] User-facing documentation is updated if necessary.

---

## 11. Code Review and Version Control

- [ ] Changes are committed to the correct branch.
- [ ] Commit messages follow project conventions.
- [ ] Pull request description is complete.
- [ ] Changes are reviewed by an appropriate reviewer.
- [ ] Review comments are addressed.
- [ ] No unresolved blocking review comments remain.
- [ ] Merge conflicts are resolved.
- [ ] Required CI checks pass.
- [ ] The pull request is approved according to team policy.

---

## 12. Deployment Readiness

Complete this section when deployment is part of the task.

- [ ] Build succeeds.
- [ ] Required environment variables are configured.
- [ ] Database migrations are ready.
- [ ] Deployment steps are documented.
- [ ] Rollback considerations are documented.
- [ ] Health checks are available where appropriate.
- [ ] Monitoring and logging are configured where necessary.
- [ ] Release notes are prepared if required.
- [ ] Deployment approval is obtained where required.

---

## 13. Final Approval

| Role | Name | Status | Date |
|---|---|---|---|
| Developer | [Name] | [Approved / Pending] | [Date] |
| Reviewer | [Name] | [Approved / Pending] | [Date] |
| QA | [Name] | [Approved / Pending / N/A] | [Date] |
| Product Owner | [Name] | [Approved / Pending / N/A] | [Date] |

---

## 14. Final Completion Status

- [ ] All applicable DoD items are completed.
- [ ] Exceptions are documented and approved.
- [ ] The work is accepted.
- [ ] The task can be marked as Done.

**Final Status:** [Done / Not Done / Blocked]

**Outstanding Items:**

[List any remaining work or approved exceptions.]

**Additional Notes:**

[Add relevant information.]

---

## 15. Definition of Done Best Practices

1. Keep the checklist clear and measurable.
2. Agree on the DoD as a team.
3. Apply it consistently.
4. Adjust it when project quality requirements change.
5. Do not mark incomplete work as Done.
6. Distinguish between Definition of Done and acceptance criteria.
7. Keep the checklist appropriate for the project's size and risk.
8. Automate checks wherever practical.
9. Document approved exceptions.
10. Review the DoD periodically.

---

## 16. Definition of Done Review Checklist

- [ ] The DoD is documented.
- [ ] The team understands the criteria.
- [ ] Criteria are measurable where possible.
- [ ] Testing requirements are defined.
- [ ] Security and quality requirements are included.
- [ ] Documentation requirements are included.
- [ ] Review and approval requirements are defined.
- [ ] Deployment requirements are included where applicable.
- [ ] The checklist is reviewed periodically.

---

**Final Principle:** Work is not complete simply because development has stopped. It is complete when the agreed quality, testing, review, documentation, and delivery requirements have been satisfied.
