# API Endpoint Documentation Template

Use this template to document individual API endpoints consistently.

Create a separate document for each endpoint when detailed documentation is required, or use this structure within a larger API reference.

---

## 1. Endpoint Overview

| Field | Details |
|---|---|
| API Name | [API name] |
| Endpoint ID | API-001 |
| Endpoint Title | [Endpoint title] |
| HTTP Method | GET / POST / PUT / PATCH / DELETE |
| Endpoint URL | `/api/v1/resources` |
| API Version | v1 |
| Description | [What this endpoint does] |
| Authentication | Required / Not Required |
| Authorization | [Required role or permission] |
| Status | Draft / Active / Deprecated |

---

## 2. Request Details

### HTTP Request

```http
POST /api/v1/tasks
Content-Type: application/json
Authorization: Bearer <access_token>
```

### Path Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| id | string | Yes | Resource identifier |

Use this section only when the endpoint contains path parameters.

### Query Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| page | integer | No | 1 | Page number |
| limit | integer | No | 10 | Records per page |
| search | string | No | None | Search term |
| sort | string | No | createdAt | Sort field |

### Request Headers

| Header | Required | Description |
|---|---|---|
| Authorization | Depends | Access token |
| Content-Type | Yes for JSON body | Request content type |
| Accept | No | Expected response format |

### Request Body

**Content-Type:** `application/json`

```json
{
  "title": "Complete project",
  "description": "Finish the project documentation",
  "priority": "high"
}
```

### Request Field Validation

| Field | Type | Required | Validation |
|---|---|---|---|
| title | string | Yes | Non-empty, maximum 150 characters |
| description | string | No | Maximum 1000 characters |
| priority | string | Yes | low, medium, or high |

---

## 3. Authentication and Authorization

**Authentication Method:** [JWT / Session / API Key / Other]

**Required Permission:** [Permission name]

**Allowed Roles:** [User roles]

**Resource Ownership:** [Describe ownership rules]

### Security Considerations

- Verify authentication before processing protected requests.
- Check permissions on the server.
- Validate resource ownership.
- Never trust client-provided user IDs for access control.
- Avoid exposing sensitive information in responses.

---

## 4. Successful Response

### HTTP Status

`201 Created`

### Response Headers

```http
Content-Type: application/json
```

### Response Body

```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "id": "task_123",
    "title": "Complete project",
    "description": "Finish the project documentation",
    "priority": "high",
    "createdAt": "2026-12-03T10:00:00.000Z"
  }
}
```

### Response Field Description

| Field | Type | Description |
|---|---|---|
| success | boolean | Indicates request success |
| message | string | Human-readable message |
| data | object | Created resource |
| data.id | string | Resource identifier |
| data.title | string | Resource title |
| data.createdAt | string | Creation timestamp |

---

## 5. Error Responses

Document expected errors and their HTTP status codes.

| Status Code | Error | Description |
|---|---|---|
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Authentication is missing or invalid |
| 403 | Forbidden | User lacks required permission |
| 404 | Not Found | Requested resource does not exist |
| 409 | Conflict | Resource conflicts with existing data |
| 422 | Unprocessable Content | Request validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |

### Example Error Response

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

Never expose stack traces, passwords, tokens, internal secrets, or sensitive database details in production error responses.

---

## 6. Business Rules

Document rules specific to this endpoint.

1. [Business rule 1]
2. [Business rule 2]
3. [Business rule 3]

Example:

- A task must belong to an authenticated user.
- A task title cannot be empty.
- Only the task owner or an authorized administrator can update the task.

---

## 7. Pagination, Filtering, and Sorting

Complete this section for collection endpoints.

### Pagination

Example request:

```http
GET /api/v1/tasks?page=2&limit=10
```

Example response metadata:

```json
{
  "pagination": {
    "page": 2,
    "limit": 10,
    "totalRecords": 45,
    "totalPages": 5
  }
}
```

### Filtering

Example:

```http
GET /api/v1/tasks?priority=high&status=pending
```

### Sorting

Example:

```http
GET /api/v1/tasks?sort=createdAt&order=desc
```

Document supported filters, sort fields, defaults, and maximum page sizes.

---

## 8. Rate Limiting

| Setting | Value |
|---|---|
| Rate Limit | [Maximum requests] |
| Time Window | [Duration] |
| Scope | [User / IP / API Key] |
| Exceeded Response | HTTP 429 |

Document exceptions for trusted internal services if applicable.

---

## 9. Idempotency and Retry Behavior

Document whether repeating a request produces the same result.

| HTTP Method | Typical Behavior |
|---|---|
| GET | Safe and idempotent |
| POST | Usually not idempotent |
| PUT | Idempotent when implemented correctly |
| PATCH | Depends on the operation |
| DELETE | Idempotent when implemented correctly |

For operations that create payments, orders, or other important records, consider idempotency keys and safe retry handling.

**Idempotency Key Required:** Yes / No

**Retry Policy:** [Describe retry behavior]

---

## 10. API Testing Scenarios

| Test ID | Scenario | Expected Result |
|---|---|---|
| TC-001 | Valid request | Successful response |
| TC-002 | Missing required field | Validation error |
| TC-003 | Invalid authentication | HTTP 401 |
| TC-004 | Insufficient permission | HTTP 403 |
| TC-005 | Resource does not exist | HTTP 404 |
| TC-006 | Invalid data type | Validation error |
| TC-007 | Rate limit exceeded | HTTP 429 |
| TC-008 | Database failure | Safe server error |

### Additional Test Cases

- [ ] Valid input.
- [ ] Missing input.
- [ ] Invalid input.
- [ ] Boundary values.
- [ ] Duplicate requests.
- [ ] Unauthorized requests.
- [ ] Forbidden requests.
- [ ] Resource ownership checks.
- [ ] Concurrent requests.
- [ ] Database failure handling.

---

## 11. Implementation References

| Item | Reference |
|---|---|
| Route | [File path] |
| Controller | [File path] |
| Service | [File path] |
| Repository | [File path] |
| Validation Schema | [File path] |
| Test File | [File path] |
| API Specification | [OpenAPI document reference] |

---

## 12. API Lifecycle and Maintenance

**Created Date:** [YYYY-MM-DD]

**Last Updated:** [YYYY-MM-DD]

**Deprecation Status:** Active / Deprecated

**Deprecation Date:** [Date or Not Applicable]

**Replacement Endpoint:** [Endpoint or Not Applicable]

**Migration Instructions:** [Instructions if applicable]

---

## 13. API Review Checklist

- [ ] Endpoint purpose is clear.
- [ ] HTTP method is appropriate.
- [ ] URL follows naming conventions.
- [ ] Request parameters are documented.
- [ ] Request validation is defined.
- [ ] Authentication requirements are documented.
- [ ] Authorization rules are documented.
- [ ] Resource ownership is enforced.
- [ ] Success responses are documented.
- [ ] Error responses are documented.
- [ ] HTTP status codes are appropriate.
- [ ] Pagination and filtering are documented where applicable.
- [ ] Rate limits are defined where necessary.
- [ ] Sensitive information is protected.
- [ ] Automated tests are available.
- [ ] API specification is updated.

---

**Template Version:** 1.0

**Related Handbook Chapters:**
- Chapter 04 — Architecture and API Design
- Chapter 06 — Backend and Data
- Chapter 08 — Testing and Quality
- Chapter 09 — Security and Privacy
