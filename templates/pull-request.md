# Pull Request Template

Use this template when submitting a pull request (PR) to a software repository.

A good pull request explains what changed, why it changed, how it was tested, and what reviewers should verify.

---

## 1. Pull Request Information

**PR Title:** [Short and descriptive title]

**Related Issue:** Closes #[Issue Number]

**Source Branch:** [Feature or fix branch]

**Target Branch:** [main / develop / release branch]

**Author:** [Developer name]

---

## 2. Change Type

Select the applicable change types.

- [ ] New feature
- [ ] Bug fix
- [ ] Performance improvement
- [ ] Refactoring
- [ ] Documentation update
- [ ] Test improvement
- [ ] Security improvement
- [ ] Dependency update
- [ ] Configuration or infrastructure change
- [ ] Breaking change

---

## 3. Summary

### What does this PR do?

[Explain the changes introduced by this pull request.]

### Why are these changes needed?

[Describe the problem, requirement, or business need addressed.]

### Main Changes

1. [Change 1]
2. [Change 2]
3. [Change 3]

---

## 4. Implementation Details

### Files or Components Changed

| File or Component | Description |
|---|---|
| [File path] | [What changed] |
| [File path] | [What changed] |

### Technical Approach

[Explain important implementation decisions, design patterns, or architectural changes.]

### Dependencies

- [New or updated dependency]
- [Configuration changes]
- [Database migrations]
- [External service changes]

Write `None` if no additional dependencies or configuration changes are required.

---

## 5. Testing Performed

Describe how the changes were tested.

- [ ] Unit tests passed.
- [ ] Integration tests passed.
- [ ] API tests passed.
- [ ] End-to-end tests passed.
- [ ] Manual testing completed.
- [ ] Regression testing completed.
- [ ] Security checks completed where applicable.
- [ ] Build completed successfully.
- [ ] Linting and formatting checks passed.

### Test Commands

```bash
npm test
npm run lint
npm run build
```

Replace these commands with the actual commands used by the project.

### Test Results

[Summarize the test results and mention any relevant limitations.]

---

## 6. Screenshots or Recordings

Include screenshots or recordings for UI changes when useful.

### Before

[Attach before screenshot if applicable.]

### After

[Attach after screenshot if applicable.]

Write `Not Applicable` for backend-only or documentation-only changes where visual evidence is unnecessary.

---

## 7. Database and API Changes

### Database Changes

- [ ] New database table or collection.
- [ ] Schema modification.
- [ ] New index.
- [ ] Data migration.
- [ ] No database changes.

**Migration Instructions:** [Describe required steps.]

### API Changes

- [ ] New endpoint.
- [ ] Existing endpoint modified.
- [ ] Request or response format changed.
- [ ] Authentication or authorization changed.
- [ ] No API changes.

**API Documentation:** [Link to updated documentation.]

---

## 8. Security and Compatibility

- [ ] Input validation is implemented.
- [ ] Authorization checks are implemented where needed.
- [ ] Sensitive information is not exposed.
- [ ] Secrets are not committed.
- [ ] Dependencies have been reviewed.
- [ ] Backward compatibility has been considered.
- [ ] Breaking changes are documented.

### Security Considerations

[Describe any security implications or write None.]

### Compatibility Considerations

[Describe any browser, platform, API, or version compatibility implications.]

---

## 9. Deployment Considerations

- [ ] No special deployment steps required.
- [ ] Environment variables need updating.
- [ ] Database migrations are required.
- [ ] Infrastructure configuration needs updating.
- [ ] Feature flag configuration is required.
- [ ] Rollback considerations are documented.

### Deployment Instructions

[Explain any required deployment steps.]

### Rollback Instructions

[Explain how to safely reverse the changes if necessary.]

---

## 10. Reviewer Instructions

### Areas Requiring Special Attention

1. [Important file or logic to review]
2. [Potential risk or edge case]
3. [Architecture or performance consideration]

### Review Checklist

- [ ] Code follows project standards.
- [ ] Changes are within the intended scope.
- [ ] Logic is correct.
- [ ] Error handling is appropriate.
- [ ] Tests cover important scenarios.
- [ ] Documentation is updated.
- [ ] No unrelated changes are included.
- [ ] No secrets or sensitive information are committed.

---

## 11. Author Confirmation

Before requesting review, confirm:

- [ ] I have reviewed my own changes.
- [ ] I have tested the changes locally.
- [ ] I have checked for debugging code and temporary files.
- [ ] I have updated relevant documentation.
- [ ] I have linked the related issue.
- [ ] I have communicated breaking changes.
- [ ] I have resolved applicable review feedback.

---

## 12. Review and Merge

**Reviewer:** [Name or team]

**Review Status:** Pending / Approved / Changes Requested

**Approval Date:** [YYYY-MM-DD]

**Merge Strategy:** Merge Commit / Squash and Merge / Rebase and Merge

**Merge Status:** Pending / Merged / Closed

---

## Additional Notes

[Include any additional information reviewers should know.]
