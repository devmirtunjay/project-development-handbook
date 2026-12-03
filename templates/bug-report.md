# Bug Report Template

Use this template to report software defects clearly and consistently.

Provide enough information for another developer to reproduce, investigate, and fix the issue.

---

## 1. Bug Information

| Field | Details |
|---|---|
| Bug ID | BUG-001 |
| Bug Title | [Short, descriptive title] |
| Reported By | [Name or role] |
| Reported Date | [YYYY-MM-DD] |
| Project | [Project name] |
| Module | [Affected module] |
| Environment | Development / Staging / Production |
| Status | New / Triaged / In Progress / Fixed / Verified / Closed |

---

## 2. Bug Summary

### Description

[Describe the problem clearly. Explain what is happening and why it appears to be incorrect.]

### Impact

[Explain how the issue affects users, business operations, data, or system functionality.]

### Affected Users

- [User type or role]
- [Number or proportion of affected users, if known]

---

## 3. Steps to Reproduce

Provide exact steps that allow another person to reproduce the issue.

1. [Open the application.]
2. [Navigate to the affected page.]
3. [Perform the action.]
4. [Observe the issue.]

### Reproduction Frequency

- Always
- Frequently
- Sometimes
- Rarely
- Unable to reproduce consistently

---

## 4. Expected Result

[Describe what should happen when the steps are followed.]

Example:

The user should receive a successful response after submitting valid login credentials.

---

## 5. Actual Result

[Describe what actually happens.]

Example:

The application displays an internal server error even though the credentials are valid.

---

## 6. Severity and Priority

### Severity

Severity describes the technical or business impact of the defect.

| Level | Description |
|---|---|
| Critical | Causes major system failure, serious security exposure, or significant data loss |
| High | Breaks an important feature or workflow |
| Medium | A feature behaves incorrectly but a workaround exists |
| Low | Minor visual or functional issue |

### Priority

Priority describes how urgently the issue should be addressed.

| Level | Description |
|---|---|
| P0 - Immediate | Requires immediate attention |
| P1 - High | Should be fixed urgently |
| P2 - Medium | Should be scheduled for a normal release |
| P3 - Low | Can be addressed when capacity permits |

**Assigned Severity:** [Critical / High / Medium / Low]

**Assigned Priority:** [P0 / P1 / P2 / P3]

Severity and priority are related but not identical. A defect can have high technical severity but lower immediate priority depending on exposure and available workarounds.

---

## 7. Environment Details

| Field | Details |
|---|---|
| Application Version | [Version] |
| Operating System | [Windows / Linux / macOS / Other] |
| Browser | [Browser and version] |
| Device | [Desktop / Mobile / Tablet] |
| Screen Resolution | [Resolution] |
| API Version | [Version if applicable] |
| Backend Version | [Version if applicable] |
| Network | [Wi-Fi / Mobile / Other] |

Include only information relevant to reproducing the issue.

---

## 8. Error Details and Logs

### Error Message

```text
[Paste the exact error message]
```

### Relevant Logs

```text
[Paste relevant sanitized application logs]
```

### API Request

```http
[HTTP method and endpoint]
```

### API Response

```json
{
  "success": false,
  "message": "Example error message"
}
```

Remove passwords, access tokens, personal information, and other secrets before sharing logs or requests.

---

## 9. Supporting Evidence

Attach relevant evidence when available:

- [ ] Screenshot
- [ ] Screen recording
- [ ] Browser console output
- [ ] Network request details
- [ ] Server logs
- [ ] Test results
- [ ] Other supporting information

**Evidence Location:** [Link or attachment reference]

---

## 10. Scope and Dependencies

**Affected Components:**
- [Frontend component]
- [Backend service]
- [Database or external service]

**Related Issues:** [Issue IDs]

**Possible Dependencies:** [Related systems or features]

**Workaround Available:** Yes / No

**Workaround Details:** [Describe workaround if available]

---

## 11. Investigation and Resolution

### Root Cause

[Describe the confirmed technical cause after investigation.]

### Proposed Fix

[Explain the intended solution.]

### Code Changes

| File or Component | Change Description |
|---|---|
| [File path] | [Description] |

### Fix Verification

- [ ] Bug reproduced before the fix.
- [ ] Root cause identified.
- [ ] Fix implemented.
- [ ] Relevant automated tests added or updated.
- [ ] Regression testing completed.
- [ ] Fix verified in the target environment.

**Fixed By:** [Name]

**Fix Version:** [Version]

**Fix Date:** [YYYY-MM-DD]

---

## 12. Regression Testing

Identify related functionality that must be tested after the fix.

| Test ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| TC-001 | [Scenario] | [Expected behavior] | Pending |
| TC-002 | [Related workflow] | [Expected behavior] | Pending |
| TC-003 | [Boundary case] | [Expected behavior] | Pending |

---

## 13. Closure

**Verified By:** [Name or role]

**Verification Date:** [YYYY-MM-DD]

**Final Status:** Fixed / Verified / Closed / Reopened

**Closure Notes:** [Final explanation]

---

## 14. Bug Report Review Checklist

- [ ] Bug title is clear.
- [ ] Problem description is understandable.
- [ ] Reproduction steps are complete.
- [ ] Expected result is documented.
- [ ] Actual result is documented.
- [ ] Severity is assigned.
- [ ] Priority is assigned.
- [ ] Environment details are included.
- [ ] Relevant error messages are provided.
- [ ] Evidence is attached where useful.
- [ ] Sensitive information has been removed.
- [ ] Affected components are identified.
- [ ] Workaround is documented if available.
- [ ] Fix and regression tests are recorded.
- [ ] Verification and closure details are complete.

---

**Template Version:** 1.0

**Related Handbook Chapters:**
- Chapter 08 — Testing and Quality
- Chapter 09 — Security and Privacy
- Chapter 11 — Observability and Maintenance
- Chapter 12 — Documentation and Team Practices
