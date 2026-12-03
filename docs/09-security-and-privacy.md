# 1. Introduction to Application Security

Application security is the practice of protecting software applications, systems, and data from unauthorized access, attacks, misuse, and security vulnerabilities.

Security must be considered throughout the software development lifecycle, including:

- Requirements gathering.
- System architecture.
- Frontend development.
- Backend development.
- Database design.
- Testing.
- Deployment.
- Maintenance.

Security is not a single feature. It is an ongoing engineering responsibility.

## Why Application Security Matters

Poor security can result in:

- Unauthorized access to user accounts.
- Exposure of confidential information.
- Financial losses.
- Data manipulation or deletion.
- Service interruptions.
- Legal and regulatory consequences.
- Loss of customer trust.
- Damage to business reputation.

Every application that processes user data, accepts requests, or connects to external services needs appropriate security controls.

# 2. Understanding the CIA Triad

The CIA Triad is a fundamental information security model.

It consists of three principles.

## 2.1 Confidentiality

Confidentiality ensures that information is accessible only to authorized users and systems.

Examples:

- Passwords must not be stored as plain text.
- Private user information must not be exposed through APIs.
- Database access must be restricted.
- Sensitive information must be protected during transmission.

## 2.2 Integrity

Integrity ensures that information remains accurate and is not modified without authorization.

Examples:

- Users should not modify another user's records.
- Financial transactions must be validated.
- Database operations must preserve data consistency.
- Important changes should be auditable.

## 2.3 Availability

Availability ensures that systems and information remain accessible when authorized users need them.

Examples:

- Protect APIs against excessive requests.
- Maintain backups.
- Monitor application health.
- Use recovery procedures.
- Protect infrastructure against service disruption.

**Remember:** Confidentiality protects information, integrity protects correctness, and availability protects access.

# 3. Core Security Principles

Security engineering follows several important principles.

## 3.1 Principle of Least Privilege

Give users, applications, and services only the permissions they need.

Example:

A normal employee should not automatically receive administrator access.

A backend service that only reads records should not receive unnecessary database write permissions.

## 3.2 Defense in Depth

Use multiple layers of security instead of depending on one security control.

Example:

An application may use:

- HTTPS.
- Authentication.
- Role-based authorization.
- Input validation.
- Rate limiting.
- Database access restrictions.
- Security monitoring.

If one control fails, other controls may reduce the impact.

## 3.3 Secure by Default

Applications should start with restrictive security settings.

Examples:

- Private records should not be publicly accessible by default.
- New accounts should receive limited permissions.
- Unnecessary network ports should remain closed.
- Debug mode should not be enabled in production.

## 3.4 Fail Securely

When an operation fails, the system should not accidentally grant access or expose sensitive information.

Example:

If authorization cannot be verified, reject the protected request instead of allowing access.

## 3.5 Never Trust User Input

All external input should be treated as untrusted.

Sources include:

- Form fields.
- URL parameters.
- Request headers.
- Cookies.
- Uploaded files.
- Third-party API responses.
- WebSocket messages.

Validate and safely process input before using it.

## 3.6 Minimize Attack Surface

An attack surface is the collection of entry points through which an attacker could interact with an application.

Reduce it by:

- Removing unused endpoints.
- Disabling unnecessary services.
- Removing unused dependencies.
- Restricting administrative interfaces.
- Limiting exposed information.
- Keeping software updated.

# 4. Authentication vs Authorization

Authentication and authorization are related but different security concepts.

## Authentication

Authentication verifies who a user or system is.

Examples:

- Username and password.
- One-time password (OTP).
- Multi-factor authentication.
- Passkeys.
- Authentication tokens.

## Authorization

Authorization determines what an authenticated user or system is allowed to do.

Examples:

- Administrator can manage users.
- Employee can view assigned tasks.
- Customer can access their own orders.
- Guest can access public pages only.

| Feature | Authentication | Authorization |
|---|---|---|
| Main question | Who are you? | What can you access? |
| Purpose | Verify identity | Verify permissions |
| Example | User login | Admin-only route |
| Happens | Before protected access | When access is evaluated |

A successfully authenticated user is not automatically authorized to access every resource.

# 5. Understanding Threats, Vulnerabilities and Risks

These terms are important in application security.

## Threat

A potential event or actor that could cause harm.

Example: An attacker attempting to access private customer records.

## Vulnerability

A weakness that could be exploited.

Example: An API that does not check whether a user owns the requested record.

## Exploit

A technique or method used to take advantage of a vulnerability.

## Risk

The potential impact and likelihood of a threat exploiting a vulnerability.

A simple conceptual model is:

Risk = Likelihood × Impact

This is a useful prioritization model, not a complete security risk calculation.

## Example

Consider a task management application.

- Asset: Private user tasks.
- Threat: Unauthorized user.
- Vulnerability: Missing ownership validation.
- Possible impact: Private task information exposed.
- Security control: Verify record ownership on every protected operation.

# 6. Threat Modeling

Threat modeling is a structured process for identifying potential security problems before they become production incidents.

It should be performed during architecture and design, and revisited when the application changes.

## Common Threat Modeling Steps

1. Identify important assets.
2. Understand the application architecture.
3. Identify entry points and trust boundaries.
4. Identify possible threats.
5. Evaluate likelihood and impact.
6. Select appropriate security controls.
7. Document and review the results.

## STRIDE Threat Model

STRIDE is a commonly used threat classification model.

| Category | Meaning | Example |
|---|---|---|
| Spoofing | Pretending to be another identity | Stolen user credentials |
| Tampering | Unauthorized modification | Changing another user's data |
| Repudiation | Denying an action without reliable evidence | Disputing a sensitive transaction |
| Information Disclosure | Exposing protected information | Leaking private API responses |
| Denial of Service | Making a service unavailable | Overwhelming an API |
| Elevation of Privilege | Gaining unauthorized permissions | Normal user accessing admin functions |

## Simple Threat Modeling Example

Application: TaskFlow.

| Asset | Threat | Security Control |
|---|---|---|
| User accounts | Credential theft | Password hashing and MFA |
| Private tasks | Unauthorized access | Ownership validation |
| Admin dashboard | Privilege escalation | Role-based authorization |
| API availability | Excessive requests | Rate limiting |
| Database | Data exposure | Access restrictions and encryption |

# 7. OWASP and Application Security

OWASP stands for Open Worldwide Application Security Project.

It is a nonprofit organization that provides resources, guidance, and tools for improving application security.

Important OWASP resources include:

- OWASP Top 10.
- OWASP Application Security Verification Standard (ASVS).
- OWASP Web Security Testing Guide.
- OWASP Cheat Sheet Series.
- OWASP API Security guidance.

Official website: https://owasp.org/

# 8. OWASP Top 10: 2025

The OWASP Top 10 is a widely used awareness document that highlights major categories of web application security risks.

The 2025 edition includes:

| Category | Description |
|---|---|
| A01:2025 Broken Access Control | Users access resources or actions they are not authorized to use |
| A02:2025 Security Misconfiguration | Unsafe application, server, or infrastructure configuration |
| A03:2025 Software Supply Chain Failures | Risks from dependencies, build systems, and software supply chains |
| A04:2025 Cryptographic Failures | Weak or incorrect protection of sensitive information |
| A05:2025 Injection | Untrusted input changes the intended meaning of a command or query |
| A06:2025 Insecure Design | Security weaknesses caused by design and architectural decisions |
| A07:2025 Authentication Failures | Weaknesses in identity verification and authentication |
| A08:2025 Software or Data Integrity Failures | Failure to verify the integrity of software or data |
| A09:2025 Security Logging and Alerting Failures | Inadequate detection, logging, or alerting of security events |
| A10:2025 Mishandling of Exceptional Conditions | Unsafe handling of errors and unexpected conditions |

These categories provide a starting point for security reviews. They are not a complete list of every possible vulnerability.

## Why Developers Should Understand OWASP

Developers should understand common security risks before implementing application features.

For example:

- Broken access control requires server-side permission checks.
- Injection requires safe query construction and input handling.
- Cryptographic failures require appropriate encryption and key management.
- Security misconfiguration requires secure deployment settings.
- Authentication failures require secure identity and session management.

# 9. Security Across the Software Development Lifecycle

Security should be included in every development phase.

| Development Phase | Security Activities |
|---|---|
| Requirements | Identify sensitive data and security requirements |
| Planning | Identify security risks and compliance needs |
| Architecture | Define trust boundaries and access controls |
| Development | Apply secure coding practices |
| Testing | Perform security and vulnerability testing |
| Deployment | Secure infrastructure and configurations |
| Monitoring | Detect suspicious activity |
| Maintenance | Patch vulnerabilities and review permissions |

## Practical Security Checklist

Before development:

- [ ] Identify sensitive information.
- [ ] Define authentication requirements.
- [ ] Define authorization rules.
- [ ] Identify external integrations.
- [ ] Perform initial threat modeling.
- [ ] Document security requirements.

During development:

- [ ] Validate all untrusted input.
- [ ] Apply least privilege.
- [ ] Use secure authentication practices.
- [ ] Enforce authorization on the server.
- [ ] Protect sensitive information.
- [ ] Avoid exposing internal errors.

Before production:

- [ ] Review application configuration.
- [ ] Check dependencies for known vulnerabilities.
- [ ] Verify access controls.
- [ ] Test important security scenarios.
- [ ] Protect secrets.
- [ ] Enable appropriate security logging.

**Key takeaway:** Security is a design requirement, not an optional feature. Build security into the application from the beginning rather than trying to add it after development.

# 10. Secure Authentication Fundamentals

Authentication verifies the identity of a user or system before granting access to protected resources.

A secure authentication system must protect:

- User credentials.
- Login workflows.
- Authentication tokens.
- Sessions.
- Password recovery.
- Account verification.
- Multi-factor authentication.

Authentication should be implemented on the server. Frontend checks alone cannot protect private resources.

## Common Authentication Methods

| Method | Description |
|---|---|
| Password Authentication | User verifies identity using a password |
| OTP Authentication | User verifies identity using a one-time code |
| Multi-Factor Authentication | Combines multiple verification factors |
| Session Authentication | Server maintains authenticated session state |
| Token Authentication | Client presents a token with requests |
| Passkeys | Passwordless authentication using cryptographic credentials |

Choose an authentication method according to application risk, user experience, and security requirements.

# 11. Secure Password Storage

Passwords must never be stored as plain text.

If a database is compromised, plain-text passwords expose user accounts immediately.

Instead, use a dedicated password-hashing algorithm.

## Password Hashing vs Encryption

| Password Hashing | Encryption |
|---|---|
| One-way transformation | Reversible with the correct key |
| Used for password verification | Used to protect recoverable information |
| No decryption required | Decryption requires a key |
| Example: Argon2id | Example: AES |

Password hashing should be slow and resistant to brute-force attacks.

## Recommended Password Hashing Algorithms

- Argon2id.
- bcrypt.
- scrypt.
- PBKDF2 with appropriate configuration.

Prefer Argon2id for new applications when it is supported by the chosen platform.

Avoid outdated algorithms such as MD5 and SHA-1 for password storage.

## Example: Password Hashing with bcrypt

Install:

```bash
npm install bcrypt
```

Hash a password:

```javascript
const bcrypt = require('bcrypt');

async function hashPassword(password) {
  const saltRounds = 12;

  return bcrypt.hash(password, saltRounds);
}
```

Verify a password:

```javascript
async function verifyPassword(password, hashedPassword) {
  return bcrypt.compare(password, hashedPassword);
}
```

Usage:

```javascript
const hashedPassword = await hashPassword('ExamplePassword123!');

const isValid = await verifyPassword(
  'ExamplePassword123!',
  hashedPassword
);

console.log(isValid);
```

Store only the generated password hash, never the original password.

The example cost factor is illustrative. Benchmark and configure the work factor according to your production environment.

## Password Security Best Practices

- Never store plain-text passwords.
- Never log passwords.
- Use a dedicated password-hashing algorithm.
- Apply sensible password length requirements.
- Avoid unnecessary password composition rules.
- Protect password reset workflows.
- Use rate limiting on authentication endpoints.
- Consider compromised-password screening.
- Support multi-factor authentication where appropriate.

# 12. Secure Login and Registration

Registration and login are sensitive application workflows.

## Registration Workflow

A typical registration process:

1. Receive user information.
2. Validate the request.
3. Normalize and validate the email address.
4. Check whether the account already exists.
5. Hash the password.
6. Save the account.
7. Send an email verification link when required.
8. Return an appropriate response.

## Login Workflow

A typical login process:

1. Receive credentials.
2. Validate the request.
3. Find the account.
4. Verify the password hash.
5. Check account status and authentication requirements.
6. Complete MFA if enabled.
7. Establish a secure session or issue tokens.
8. Return an appropriate response.

## Example: Login Validation

```javascript
async function login(email, password) {
  const user = await User.findOne({ email });

  if (!user) {
    throw new Error('Invalid email or password');
  }

  const isValid = await bcrypt.compare(
    password,
    user.password
  );

  if (!isValid) {
    throw new Error('Invalid email or password');
  }

  return {
    id: user._id,
    email: user.email
  };
}
```

This is an illustrative service function. A production implementation also needs request validation, account-state checks, rate limiting, secure error handling, and session or token creation.

Use a generic login error where appropriate to reduce account enumeration.

# 13. Multi-Factor Authentication (MFA)

Multi-factor authentication adds another verification step beyond a password.

It reduces the risk of unauthorized access when a password is stolen.

## Common Authentication Factors

1. Something you know: Password or PIN.
2. Something you have: Security key or authenticator device.
3. Something you are: Fingerprint or facial recognition.

## Common MFA Methods

- Authenticator applications.
- Hardware security keys.
- Passkeys.
- Time-based one-time passwords (TOTP).
- SMS or email codes, where appropriate.

Phishing-resistant methods such as passkeys and hardware security keys are generally stronger than codes that users manually enter.

## MFA Security Practices

- Require MFA for privileged accounts.
- Protect MFA enrollment and removal.
- Provide secure recovery methods.
- Generate and store recovery codes securely.
- Rate-limit verification attempts.
- Notify users about important authentication changes.

# 14. Session-Based Authentication

Session-based authentication stores authentication state on the server.

After a successful login:

1. The server creates a session.
2. The session is stored on the server or in a session store.
3. The browser receives a session identifier in a cookie.
4. The browser sends the cookie with subsequent requests.
5. The server validates the session.

## Session Authentication Flow

```text
Browser
   |
   | Login credentials
   v
Backend Server
   |
   | Verify credentials
   v
Session Store
   |
   | Create session
   v
Browser receives session cookie
   |
   | Subsequent authenticated requests
   v
Backend validates session
```

## Secure Cookie Configuration

Authentication cookies should generally use:

| Attribute | Purpose |
|---|---|
| HttpOnly | Prevents JavaScript from reading the cookie |
| Secure | Sends the cookie only over HTTPS |
| SameSite | Helps control cross-site cookie transmission |
| Max-Age / Expires | Controls cookie lifetime |
| Path | Limits the URL path where the cookie is sent |

Example:

```javascript
res.cookie('sessionId', sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: 'lax',
  maxAge: 1000 * 60 * 60
});
```

The session identifier must be generated securely and validated against server-side session state.

Cookie settings should reflect the application's deployment architecture. Cross-site authentication may require different SameSite and CSRF protections.

## Session Security Best Practices

- Regenerate the session identifier after login.
- Destroy the session during logout.
- Set appropriate idle and absolute expiration limits.
- Protect session storage.
- Use HTTPS.
- Avoid placing session identifiers in URLs.
- Invalidate sessions after important security events.
- Consider session revocation for compromised accounts.

# 15. Token-Based Authentication

Token-based authentication allows clients to present a token to prove that they have authenticated.

A common example is JSON Web Token (JWT).

JWTs are frequently used in APIs and distributed systems.

## JWT Structure

A JWT consists of three Base64URL-encoded parts:

```text
header.payload.signature
```

### Header

Contains information such as the token type and signing algorithm.

### Payload

Contains claims such as:

- Subject identifier (`sub`).
- Issuer (`iss`).
- Audience (`aud`).
- Expiration (`exp`).
- Issued-at time (`iat`).

### Signature

Helps verify that the token has not been modified and was signed by a trusted issuer.

A signed JWT is not automatically encrypted. Its payload should not contain secrets or sensitive personal information.

## JWT Authentication Flow

```text
User
  |
  | Login credentials
  v
Backend
  |
  | Verify credentials
  v
Token issued
  |
  | Access token
  v
Client
  |
  | Authorization: Bearer <token>
  v
Backend verifies token
  |
  v
Protected resource
```

## Example: Creating a JWT

Install:

```bash
npm install jsonwebtoken
```

Create a token:

```javascript
const jwt = require('jsonwebtoken');

function createAccessToken(user) {
  return jwt.sign(
    {
      role: user.role
    },
    process.env.JWT_ACCESS_SECRET,
    {
      subject: String(user.id),
      expiresIn: '15m',
      issuer: 'taskflow-api',
      audience: 'taskflow-client'
    }
  );
}
```

Verify a token:

```javascript
function verifyAccessToken(token) {
  return jwt.verify(
    token,
    process.env.JWT_ACCESS_SECRET,
    {
      issuer: 'taskflow-api',
      audience: 'taskflow-client'
    }
  );
}
```

Use a strong, securely generated signing secret and keep it outside source control.

Production implementations should explicitly allow only the expected signing algorithms and validate all required claims.

# 16. Access Tokens and Refresh Tokens

Access tokens and refresh tokens serve different purposes.

## Access Token

An access token is presented when accessing protected resources.

Characteristics:

- Short lifetime.
- Used frequently.
- Should contain only necessary claims.
- Should have limited permissions.

## Refresh Token

A refresh token is used to obtain a new access token after the old one expires.

Characteristics:

- Longer lifetime than access tokens.
- Must be protected carefully.
- Should support revocation.
- Should be rotated according to the application's security design.

## Comparison

| Feature | Access Token | Refresh Token |
|---|---|---|
| Purpose | Access protected APIs | Obtain new access tokens |
| Lifetime | Short | Longer |
| Usage | Frequent | When refreshing |
| Exposure risk | High | Very high |
| Revocation | Depends on implementation | Should support revocation |

## Refresh Token Security

- Use secure random values or securely implemented token formats.
- Store refresh tokens safely.
- Rotate refresh tokens when used.
- Detect reuse of previously rotated tokens.
- Revoke token families when suspicious reuse is detected.
- Expire tokens appropriately.
- Invalidate tokens during logout and account compromise.

Do not treat a refresh token as an ordinary access token.

# 17. Where Should Tokens Be Stored?

Token storage is an important security decision.

## Browser Storage Options

| Storage | Important Consideration |
|---|---|
| localStorage | Accessible to JavaScript, so XSS can expose stored tokens |
| sessionStorage | Also accessible to JavaScript |
| HttpOnly Cookie | Not directly accessible to JavaScript, but requires CSRF-aware design |
| In-memory storage | Reduces persistence but requires a refresh strategy |

There is no universally safe storage location for every application architecture.

A common browser architecture uses:

- Short-lived access tokens held in memory.
- Refresh tokens in Secure, HttpOnly cookies.
- CSRF protections appropriate to the cookie design.

A Backend-for-Frontend (BFF) architecture can keep tokens on the server and expose a session cookie to the browser.

Choose the design based on the application's threat model.

# 18. Authorization and Role-Based Access Control

Authorization determines which actions an authenticated user can perform.

Role-Based Access Control (RBAC) assigns permissions through roles.

## Example Roles

| Role | Permissions |
|---|---|
| Admin | Manage users, roles, and application settings |
| Manager | Manage team resources |
| Employee | Access assigned work |
| Guest | Access public resources |

## Example RBAC Middleware in Express

```javascript
function authorize(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: 'Authentication required'
      });
    }

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: 'Access denied'
      });
    }

    next();
  };
}
```

Usage:

```javascript
app.get(
  '/api/admin/users',
  authenticateToken,
  authorize('admin'),
  getUsers
);
```

The `authenticateToken` middleware must verify the user's identity and populate `req.user` from trusted authentication data.

## Authentication vs Authorization Status Codes

| Status | Meaning |
|---|---|
| 401 Unauthorized | Authentication is missing or invalid |
| 403 Forbidden | Identity is known, but access is not permitted |

# 19. Resource Ownership and Object-Level Authorization

Checking a user's role is not enough.

Applications must also verify whether the user is allowed to access the specific resource they requested.

Example:

A user should not be able to access another user's task by changing an ID in the API URL.

Unsafe pattern:

```javascript
const task = await Task.findById(req.params.id);
```

Safer pattern:

```javascript
const task = await Task.findOne({
  _id: req.params.id,
  userId: req.user.id
});
```

This query restricts the result to tasks owned by the authenticated user.

The same principle applies to:

- Orders.
- Documents.
- Invoices.
- Messages.
- Uploaded files.
- Private profiles.
- Organization records.

Perform authorization checks on every operation that accesses protected resources, including reads, updates, and deletions.

# 20. Authentication and Authorization Checklist

## Password Security

- [ ] Passwords are never stored in plain text.
- [ ] A dedicated password-hashing algorithm is used.
- [ ] Password reset workflows are protected.
- [ ] Login attempts are rate-limited.
- [ ] Credentials are never logged.

## Authentication

- [ ] Login and registration requests are validated.
- [ ] Authentication errors do not unnecessarily reveal account existence.
- [ ] MFA is available or required where appropriate.
- [ ] Sessions or tokens expire appropriately.
- [ ] Logout and account recovery are implemented securely.

## Session and Token Security

- [ ] Cookies use appropriate security attributes.
- [ ] Session identifiers are regenerated after login.
- [ ] JWT signatures and claims are verified.
- [ ] Signing secrets are protected.
- [ ] Refresh tokens can be revoked.
- [ ] Token storage follows the application's threat model.

## Authorization

- [ ] Protected routes require authentication.
- [ ] Role permissions are enforced server-side.
- [ ] Resource ownership is checked.
- [ ] Users cannot access other users' private data.
- [ ] Administrative actions require appropriate privileges.
- [ ] Authorization is tested for both allowed and denied access.

**Key takeaway:** Secure authentication proves identity, while secure authorization protects resources and actions. Both must be implemented and tested on the server.

# 21. API Security Fundamentals

APIs allow applications to communicate with frontend clients, mobile applications, external services, and other backend systems.

Because APIs expose application functionality, they must be protected against unauthorized access and malicious requests.

## Common API Security Risks

- Broken authentication.
- Broken authorization.
- Excessive requests.
- Injection attacks.
- Sensitive information exposure.
- Improper input validation.
- Insecure file uploads.
- Misconfigured CORS.
- Missing security logging.

## API Security Best Practices

1. Use HTTPS for communication.
2. Authenticate protected API requests.
3. Enforce authorization on the server.
4. Validate request bodies, parameters, and headers.
5. Apply rate limiting.
6. Restrict accepted content types.
7. Limit request body sizes.
8. Avoid exposing internal information.
9. Use secure error handling.
10. Monitor suspicious activity.

# 22. Input Validation and Sanitization

Input validation checks whether incoming data follows expected rules.

Sanitization transforms input into a safe representation when appropriate for its intended use.

Never assume that frontend validation is sufficient. Attackers can send requests directly to backend endpoints.

## Common Validation Rules

- Required fields.
- Data types.
- Minimum and maximum lengths.
- Email formats.
- Numeric ranges.
- Allowed values.
- Date formats.
- Object structure.
- File size and type.

## Example: Express Validation

Install:

```bash
npm install express-validator
```

Example:

```javascript
const {
  body,
  validationResult
} = require('express-validator');

const validateRegistration = [
  body('email')
    .isEmail()
    .withMessage('Invalid email address'),

  body('password')
    .isLength({ min: 12 })
    .withMessage('Password must contain at least 12 characters'),

  (req, res, next) => {
    const errors = validationResult(req);

    if (!errors.isEmpty()) {
      return res.status(400).json({
        errors: errors.array()
      });
    }

    next();
  }
];
```

Usage:

```javascript
app.post(
  '/api/register',
  validateRegistration,
  registerUser
);
```

Validation requirements should reflect the actual business rules. Password policies should not unnecessarily reject valid password managers or passphrases.

# 23. SQL Injection Prevention

SQL injection occurs when untrusted input changes the intended structure of a database query.

It can expose, modify, or delete data.

## Unsafe SQL Example

```javascript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

If untrusted input is inserted directly into a query string, it can change the query's meaning.

## Safe SQL Example: Parameterized Queries

```javascript
const query = `
  SELECT * FROM users
  WHERE email = ?
`;

const [rows] = await connection.execute(
  query,
  [email]
);
```

Parameterized queries keep user input separate from SQL instructions.

## SQL Injection Prevention Checklist

- [ ] Use parameterized queries.
- [ ] Avoid string concatenation for SQL values.
- [ ] Validate input.
- [ ] Restrict database permissions.
- [ ] Avoid exposing database errors.
- [ ] Keep database libraries updated.
- [ ] Review dynamic query construction carefully.

For dynamic column names or sort directions, use strict allowlists because SQL identifiers generally cannot be protected using ordinary value placeholders.

# 24. NoSQL Injection Prevention

NoSQL injection occurs when untrusted input manipulates database query structures or operators.

This risk is relevant to document databases such as MongoDB.

## Unsafe MongoDB Example

```javascript
const user = await User.findOne({
  email: req.body.email,
  password: req.body.password
});
```

This is unsafe if the application accepts arbitrary objects where scalar values are expected, or attempts to use a database query as a password check.

## Safer Approach

First validate that the email and password are strings, then retrieve the account and verify its password hash.

```javascript
const email = req.body.email;
const password = req.body.password;

if (
  typeof email !== 'string' ||
  typeof password !== 'string'
) {
  return res.status(400).json({
    message: 'Invalid request'
  });
}

const user = await User.findOne({ email });

if (!user) {
  return res.status(401).json({
    message: 'Invalid credentials'
  });
}

const valid = await bcrypt.compare(
  password,
  user.password
);
```

Additional protections:

- Reject unexpected object and array values.
- Never accept raw database filters from clients.
- Construct queries using server-controlled fields.
- Use schema validation.
- Apply least-privilege database permissions.
- Review aggregation pipelines that contain user-controlled values.

# 25. Cross-Site Scripting (XSS)

Cross-Site Scripting is a vulnerability in which untrusted content is executed as script in another user's browser.

It can result in:

- Unauthorized actions.
- Exposure of sensitive page information.
- Account compromise.
- Malicious content injection.

## Types of XSS

### Stored XSS

Malicious content is saved by the application and displayed to other users.

Example: A comment containing unsafe HTML.

### Reflected XSS

Malicious content is included in a request and reflected in the response.

### DOM-Based XSS

Client-side JavaScript processes untrusted data in an unsafe way and modifies the page.

## Unsafe Example

```javascript
element.innerHTML = userInput;
```

If `userInput` contains executable HTML or script content, this may create an XSS vulnerability.

## Safer Example

```javascript
element.textContent = userInput;
```

Using `textContent` displays input as text instead of interpreting it as HTML.

## XSS Prevention

- Use framework-provided output escaping.
- Avoid inserting untrusted input through `innerHTML`.
- Sanitize HTML when rich text is genuinely required.
- Use context-appropriate output encoding.
- Implement a suitable Content Security Policy (CSP).
- Avoid unsafe DOM manipulation.
- Keep frontend dependencies updated.

A Content Security Policy provides an additional security layer but does not replace safe coding practices.

# 26. Cross-Site Request Forgery (CSRF)

CSRF is an attack in which a browser is tricked into sending an unwanted authenticated request to an application.

It is particularly relevant to applications that rely on automatically attached cookies for authentication.

## Example Scenario

1. A user logs in to a banking application.
2. The browser stores an authentication cookie.
3. The user visits a malicious website.
4. The malicious website attempts to trigger an unwanted request.
5. The browser may automatically attach the banking application's cookie.

Without appropriate protections, the application could process the unwanted request.

## CSRF Prevention

- Use appropriate SameSite cookie settings.
- Implement CSRF tokens where required.
- Verify request origins where appropriate.
- Avoid state-changing GET requests.
- Require appropriate content types.
- Protect sensitive operations with additional verification.

For cookie-authenticated applications, select CSRF protections according to the deployment and cross-site request architecture.

Bearer tokens manually attached through an Authorization header have a different CSRF threat profile, but remain vulnerable to other risks such as token theft.

# 27. Cross-Origin Resource Sharing (CORS)

CORS is a browser security mechanism that controls whether frontend JavaScript from one origin can access resources from another origin.

An origin consists of:

- Protocol.
- Hostname.
- Port.

Example:

```text
Frontend: https://app.example.com
Backend:  https://api.example.com
```

These are different origins because their hostnames differ.

## Express CORS Configuration

Install:

```bash
npm install cors
```

Configure:

```javascript
const cors = require('cors');

app.use(cors({
  origin: 'https://app.example.com',
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  credentials: true
}));
```

For multiple trusted origins, validate the incoming origin against an explicit allowlist.

## CORS Best Practices

- Allow only required origins.
- Restrict methods where appropriate.
- Avoid reflecting arbitrary origins.
- Configure credentials carefully.
- Do not combine credentialed requests with a wildcard origin.
- Remember that CORS is not authentication or authorization.

CORS controls browser access to responses. It does not prevent direct requests from scripts, servers, or other clients.

# 28. HTTP Security Headers

Security headers help browsers enforce additional protections.

Common headers include:

| Header | Purpose |
|---|---|
| Content-Security-Policy | Restricts permitted content sources |
| Strict-Transport-Security | Enforces HTTPS for supported browsers |
| X-Content-Type-Options | Prevents MIME-type sniffing |
| Referrer-Policy | Controls referrer information |
| X-Frame-Options | Provides clickjacking protection |
| Permissions-Policy | Controls access to selected browser features |

## Configure Headers with Helmet

Install:

```bash
npm install helmet
```

Usage:

```javascript
const helmet = require('helmet');

app.use(helmet());
```

Helmet configures several security-related HTTP headers.

Review its configuration for your application's requirements, especially when using embedded content, cross-origin resources, or a custom Content Security Policy.

# 29. API Rate Limiting and Abuse Prevention

Rate limiting restricts how frequently a client can make requests.

It helps protect against:

- Brute-force login attempts.
- Excessive API requests.
- Automated abuse.
- Resource exhaustion.
- Unwanted scraping.

## Example: Express Rate Limiting

Install:

```bash
npm install express-rate-limit
```

Configure:

```javascript
const rateLimit = require('express-rate-limit');

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 5,
  standardHeaders: 'draft-8',
  legacyHeaders: false,
  message: {
    message: 'Too many login attempts. Try again later.'
  }
});

app.use('/api/login', loginLimiter);
```

This example allows up to five requests per configured time window per client key.

For production systems behind reverse proxies or load balancers:

- Configure trusted proxy settings correctly.
- Use a shared rate-limit store when multiple application instances are involved.
- Consider account-level and IP-based controls.
- Apply stricter limits to sensitive operations.
- Monitor distributed abuse patterns.

# 30. Secure File Uploads

File uploads introduce security risks because uploaded files can contain malicious content or consume excessive resources.

Applications should never trust a filename or MIME type supplied by the client.

## Common File Upload Risks

- Malicious file content.
- Oversized uploads.
- Executable files.
- MIME-type spoofing.
- Path traversal.
- Malware.
- Public exposure of private files.
- Storage exhaustion.

## Secure File Upload Practices

1. Define an explicit file-type allowlist.
2. Check actual file content where possible.
3. Enforce file size limits.
4. Generate server-side filenames.
5. Store files outside executable application directories.
6. Prevent uploaded content from being executed.
7. Restrict access to private files.
8. Scan files where the risk requires it.
9. Use safe download response headers.
10. Apply authentication and authorization to uploads.

## Example: Multer File Size Limit

Install:

```bash
npm install multer
```

Configure:

```javascript
const multer = require('multer');

const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024
  }
});
```

Usage:

```javascript
app.post(
  '/api/upload',
  authenticateToken,
  upload.single('document'),
  uploadDocument
);
```

This example limits the upload size to 5 MB and stores the file in memory.

It does not independently verify the file's real content or make the upload production-safe.

For production, validate file signatures, enforce an allowlist, consider malware scanning, and use controlled storage such as private object storage. Avoid memory storage for large or high-volume uploads.

# 31. Secure API Error Handling

Error responses should help legitimate clients without exposing internal implementation details.

## Unsafe Error Response

```javascript
res.status(500).json({
  error: error.stack,
  database: process.env.DATABASE_URL
});
```

This can expose sensitive internal information.

## Safer Error Response

```javascript
res.status(500).json({
  success: false,
  message: 'Internal server error'
});
```

Internally, log the error with an appropriate request or correlation ID.

## Error Handling Best Practices

- Never expose stack traces in production responses.
- Never return passwords, tokens, or secrets.
- Avoid exposing database connection details.
- Use consistent error response formats.
- Log unexpected failures securely.
- Distinguish client errors from server errors.
- Avoid leaking whether sensitive accounts or resources exist.

# 32. API Security Checklist

- [ ] HTTPS is enforced.
- [ ] Protected endpoints require authentication.
- [ ] Authorization is checked server-side.
- [ ] Resource ownership is verified.
- [ ] Request bodies and parameters are validated.
- [ ] SQL queries use parameterized values.
- [ ] NoSQL queries use server-controlled structures.
- [ ] XSS protections are implemented.
- [ ] CSRF protections are appropriate to the authentication design.
- [ ] CORS uses an explicit origin policy.
- [ ] Security headers are configured.
- [ ] Sensitive endpoints have rate limits.
- [ ] File uploads are restricted and validated.
- [ ] Internal errors are not exposed.
- [ ] Security events are logged appropriately.

**Key takeaway:** API security requires multiple layers of protection. Authentication alone cannot secure an API; input validation, authorization, safe database access, browser protections, and abuse prevention are equally important.

# 33. Data Protection Fundamentals

Data protection involves safeguarding information against unauthorized access, disclosure, modification, loss, or destruction.

Applications may process different categories of information:

- Personal information.
- Authentication credentials.
- Financial information.
- Business records.
- Medical information.
- Uploaded documents.
- Communication records.

Not all data has the same sensitivity. Security controls should reflect the type of information and the potential consequences of exposure.

## Data Classification

Classify information according to its sensitivity.

| Classification | Description | Example |
|---|---|---|
| Public | Approved for public access | Public documentation |
| Internal | Intended for organization members | Internal project notes |
| Confidential | Restricted information | Customer records |
| Highly Sensitive | Information requiring strong protection | Authentication secrets and sensitive financial data |

Classification categories should be adapted to the organization's policies and legal obligations.

# 34. Data Minimization and Retention

Data minimization means collecting and processing only the information necessary for a defined purpose.

For example, a task management application may need a user's email address but may not need their home address.

## Data Minimization Best Practices

- Collect only necessary information.
- Explain why information is collected.
- Avoid unnecessary personal information.
- Restrict access to sensitive records.
- Remove unused fields and data.
- Review third-party data sharing.

## Data Retention

Data retention defines how long information should be stored.

Examples:

- Temporary verification codes expire quickly.
- Application logs have a defined retention period.
- Inactive accounts follow a documented retention policy.
- Backups follow a defined expiration schedule.

Do not keep information indefinitely without a valid reason.

Deletion policies should also consider backups, replicas, archived records, and legal retention requirements.

# 35. Encryption Fundamentals

Encryption transforms readable information into an unreadable form using cryptographic algorithms and keys.

It helps protect information against unauthorized access.

## Encryption at Rest

Protects information stored on:

- Databases.
- Hard drives.
- Cloud storage.
- Backups.
- File systems.

## Encryption in Transit

Protects information while it travels between systems.

Examples:

- Browser to backend.
- Backend to database.
- Application to third-party API.
- Service-to-service communication.

HTTPS uses TLS to protect communication over a network.

## Encryption at Rest vs In Transit

| Feature | At Rest | In Transit |
|---|---|---|
| Protects | Stored data | Transmitted data |
| Example | Encrypted database storage | HTTPS |
| Main concern | Unauthorized storage access | Network interception |

Both are important for applications handling sensitive information.

# 36. Symmetric and Asymmetric Encryption

## Symmetric Encryption

Uses the same secret key for encryption and decryption.

Example: AES.

Advantages:

- Efficient.
- Suitable for large amounts of data.
- Commonly used for file and database encryption.

Challenge:

The secret key must be protected and securely shared with authorized systems.

## Asymmetric Encryption

Uses a public key and a private key.

Examples: RSA and elliptic-curve cryptography.

Common uses:

- Digital signatures.
- Key exchange.
- Identity verification.
- Secure communication protocols.

The public key can be shared, while the private key must remain protected.

## Comparison

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Keys | Shared secret key | Public and private key |
| Performance | Generally faster | Generally slower |
| Common use | Data encryption | Key exchange and signatures |
| Example | AES | RSA, elliptic-curve algorithms |

Modern secure communication protocols often combine cryptographic techniques to provide both efficient encryption and secure key establishment.

# 37. Hashing and Digital Signatures

Hashing converts input data into a fixed-length digest.

A cryptographic hash function is designed to make it computationally difficult to recover the original input or find another input with the same digest.

Examples:

- SHA-256.
- SHA-3.

Common uses:

- File integrity verification.
- Data fingerprinting.
- Digital signature workflows.

## Digital Signatures

Digital signatures use asymmetric cryptography to help verify:

- Authenticity.
- Integrity.
- Origin of signed information.

A valid signature provides evidence that the signed content has not been altered since signing and that it was signed using the corresponding private key.

Hashing, encryption, and digital signatures solve different problems and should not be treated as interchangeable.

# 38. Secure Key Management

Encryption is only as strong as its key management practices.

If encryption keys are exposed, encrypted data may become accessible.

## Key Management Best Practices

- Never hardcode encryption keys.
- Store keys in a dedicated secrets or key-management service.
- Restrict key access.
- Rotate keys according to policy.
- Separate keys from encrypted data.
- Audit key usage.
- Protect backups of critical keys.
- Define key revocation procedures.
- Avoid sending keys through ordinary logs or messages.

Common key-management services include:

- AWS Key Management Service (KMS).
- Azure Key Vault.
- Google Cloud Key Management Service.
- HashiCorp Vault.

Choose a key-management approach based on infrastructure, security requirements, and operational capabilities.

# 39. Environment Variables and Secrets Management

Applications frequently need sensitive configuration values.

Examples:

- Database credentials.
- JWT signing secrets.
- API keys.
- SMTP passwords.
- Cloud access credentials.
- Encryption keys.

These values must not be committed to public repositories.

## Unsafe Example

```javascript
const JWT_SECRET = 'my-secret-key';
const DB_PASSWORD = 'password123';
```

Hardcoded secrets are difficult to manage and can be exposed through source control.

## Safer Example

```javascript
const JWT_SECRET = process.env.JWT_ACCESS_SECRET;
const DB_PASSWORD = process.env.DB_PASSWORD;

if (!JWT_SECRET || !DB_PASSWORD) {
  throw new Error('Required environment variables are missing');
}
```

## Example Environment File

`.env.example`

```env
NODE_ENV=development
PORT=5000

DATABASE_URL=

JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=

SMTP_HOST=
SMTP_USER=
SMTP_PASSWORD=
```

The example file should contain variable names and safe placeholders, not actual production secrets.

## Secrets Management Checklist

- [ ] Real secrets are not committed to Git.
- [ ] `.env` is included in `.gitignore`.
- [ ] Production secrets are stored securely.
- [ ] Access to secrets is restricted.
- [ ] Secrets are rotated when necessary.
- [ ] Exposed credentials are revoked promptly.
- [ ] Secrets are not printed in logs.
- [ ] Different environments use appropriate credentials.

If a secret is accidentally committed, deleting it from the latest source file is not enough. Revoke or rotate the exposed credential and investigate where it may have been copied.

# 40. Privacy by Design

Privacy by Design means considering privacy requirements during application design and development rather than adding privacy controls only after launch.

## Important Privacy Practices

### Transparency

Clearly explain what information is collected and why.

### Purpose Limitation

Use information only for defined and legitimate purposes.

### Data Minimization

Avoid collecting unnecessary information.

### User Control

Provide appropriate mechanisms for users to access, correct, export, or delete their information where applicable.

### Access Restrictions

Only authorized people and services should access personal information.

### Secure Processing

Protect information throughout collection, storage, processing, and transmission.

### Accountability

Document privacy decisions and demonstrate compliance with applicable requirements.

# 41. Privacy Policies and Legal Considerations

Applications that process personal information may have legal and regulatory obligations.

Requirements depend on factors such as:

- User location.
- Business location.
- Type of information collected.
- Purpose of processing.
- Industry.
- Third-party services involved.

Examples of privacy and data protection frameworks include:

- General Data Protection Regulation (GDPR).
- India's Digital Personal Data Protection Act, 2023, and applicable rules and commencement notifications.
- California Consumer Privacy Act (CCPA), as amended by the CPRA.
- Sector-specific privacy regulations.

Developers should not assume that one privacy policy or consent mechanism satisfies every legal requirement.

## Developer Responsibilities

- Identify personal information being processed.
- Document collection and processing purposes.
- Implement appropriate security controls.
- Support applicable user rights.
- Follow retention and deletion requirements.
- Review third-party data processing.
- Document relevant privacy decisions.

Consult qualified legal or privacy professionals when determining legal obligations.

# 42. Database Security

Databases often contain important application information and must be protected against unauthorized access.

## Database Security Best Practices

- Use strong authentication.
- Apply least-privilege database accounts.
- Restrict network access.
- Use encrypted connections where supported.
- Keep database software updated.
- Validate and safely construct queries.
- Encrypt sensitive stored information where required.
- Monitor access and suspicious activity.
- Maintain secure backups.
- Test restoration procedures.

## Example: Restrict Database Permissions

A reporting service that only reads records should use a read-only database account where practical.

An application service that modifies specific records should receive only the permissions required for its responsibilities.

Avoid using unrestricted database administrator credentials for ordinary application operations.

# 43. Backup and Recovery Security

Backups protect applications against accidental deletion, hardware failures, ransomware, and other incidents.

However, backups themselves contain sensitive information.

## Backup Best Practices

- Encrypt backups where appropriate.
- Restrict backup access.
- Store backups separately from primary systems.
- Define backup retention.
- Monitor backup completion.
- Test restoration regularly.
- Protect backup credentials.
- Document recovery procedures.

## Recovery Concepts

**Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time.

**Recovery Time Objective (RTO):** The target time for restoring a service after a disruption.

Example:

- RPO: 1 hour.
- RTO: 4 hours.

These targets help determine backup frequency and recovery strategy.

# 44. Dependency and Supply Chain Security

Modern applications depend on third-party packages, libraries, frameworks, build tools, and external services.

A vulnerable dependency can introduce security risks even when application code is well written.

## Common Dependency Risks

- Known vulnerabilities.
- Malicious packages.
- Compromised package maintainers.
- Dependency confusion.
- Unmaintained libraries.
- Unexpected transitive dependencies.
- Compromised build tools.

## Node.js Dependency Security

Check dependencies:

```bash
npm audit
```

Review available fixes:

```bash
npm audit fix
```

Inspect outdated packages:

```bash
npm outdated
```

Do not automatically apply every dependency update without reviewing its compatibility and impact.

## Dependency Security Best Practices

- Install packages from trusted sources.
- Review package maintainers and project activity.
- Use lockfiles.
- Review dependency changes.
- Remove unused packages.
- Monitor known vulnerabilities.
- Update dependencies regularly.
- Use automated dependency alerts.
- Review transitive dependencies.
- Protect package publishing credentials.

A lockfile improves dependency reproducibility but does not guarantee that dependencies are secure.

# 45. Secure Software Development Practices

Security should be part of everyday development work.

## Secure Coding Practices

- Validate untrusted input.
- Use safe database query methods.
- Apply server-side authorization.
- Avoid exposing internal errors.
- Use established cryptographic libraries.
- Protect credentials and secrets.
- Handle file uploads securely.
- Keep dependencies updated.
- Review security-sensitive code.
- Avoid unnecessary permissions.

## Secure Code Review

Review code for:

- Missing authentication.
- Missing authorization.
- Unsafe database queries.
- Sensitive information exposure.
- Weak input validation.
- Insecure cryptographic usage.
- Unsafe file handling.
- Improper error handling.
- Hardcoded secrets.

# 46. Security Testing Tools and Techniques

Security testing helps identify vulnerabilities before attackers exploit them.

## Common Security Testing Techniques

### Static Application Security Testing (SAST)

Analyzes source code or compiled code to identify potential security problems without executing the application.

Examples:

- Semgrep.
- SonarQube.
- CodeQL.

### Dynamic Application Security Testing (DAST)

Tests a running application by sending requests and analyzing responses.

Examples:

- OWASP ZAP.
- Burp Suite.

### Software Composition Analysis (SCA)

Identifies vulnerabilities in third-party dependencies.

Examples:

- npm audit.
- Snyk.
- Dependabot.

### Infrastructure Security Testing

Checks infrastructure and deployment configuration for security weaknesses.

Examples:

- Cloud security posture checks.
- Container image scanning.
- Infrastructure-as-code scanning.

No single tool can identify every security vulnerability. Combine automated scanning with manual reviews and appropriate testing.

# 47. Security Incident Response

An incident is an event that affects or threatens the confidentiality, integrity, or availability of a system or its information.

Examples:

- Unauthorized account access.
- Leaked credentials.
- Data exposure.
- Malware infection.
- Suspicious administrative activity.
- Service disruption.

## Basic Incident Response Process

1. Preparation: Establish response procedures and responsibilities.
2. Identification: Detect and investigate suspicious activity.
3. Containment: Limit further damage.
4. Eradication: Remove the cause of the incident.
5. Recovery: Restore normal operations safely.
6. Lessons Learned: Document findings and improve controls.

## Example: Exposed API Key

If an API key is accidentally exposed:

1. Revoke or disable the exposed key.
2. Generate a replacement.
3. Update affected applications securely.
4. Review logs for suspicious usage.
5. Identify how the exposure happened.
6. Remove the secret from future source history where appropriate.
7. Improve secret scanning and review processes.

Do not assume that deleting the visible secret from a repository makes the exposed credential safe again.

# 48. Production Security Checklist

## Application Security

- [ ] Authentication is implemented securely.
- [ ] Authorization is enforced server-side.
- [ ] Resource ownership is verified.
- [ ] Input validation is implemented.
- [ ] SQL and NoSQL injection protections are applied.
- [ ] XSS and CSRF risks are addressed.
- [ ] API rate limiting is configured.
- [ ] Secure HTTP headers are configured.
- [ ] Error responses do not expose sensitive details.

## Data Protection

- [ ] Sensitive data is classified.
- [ ] Unnecessary data collection is avoided.
- [ ] HTTPS is enforced.
- [ ] Sensitive stored data is protected.
- [ ] Encryption keys are managed securely.
- [ ] Data retention policies are documented.
- [ ] Backups are protected and tested.

## Infrastructure

- [ ] Database access is restricted.
- [ ] Production secrets are protected.
- [ ] Unnecessary ports and services are disabled.
- [ ] Server software is updated.
- [ ] Administrative access is restricted.
- [ ] Monitoring and security logging are configured.

## Dependencies

- [ ] Dependencies are reviewed.
- [ ] Lockfiles are maintained.
- [ ] Vulnerability scans are performed.
- [ ] Unused packages are removed.
- [ ] Critical security updates are prioritized.

## Privacy

- [ ] Data collection purposes are documented.
- [ ] Applicable privacy requirements are reviewed.
- [ ] User data access is restricted.
- [ ] Retention and deletion processes exist.
- [ ] Third-party data sharing is reviewed.

## Incident Readiness

- [ ] Incident response procedures are documented.
- [ ] Responsible contacts are identified.
- [ ] Credential revocation procedures are available.
- [ ] Backups can be restored.
- [ ] Security events can be investigated.
- [ ] Lessons from incidents are recorded.

# 49. Final Recommendations

Application security is a continuous process involving people, processes, architecture, code, infrastructure, and monitoring.

A mature security approach combines:

- Secure design.
- Strong authentication.
- Server-side authorization.
- Input validation.
- Safe database access.
- Data protection and privacy.
- Secure configuration.
- Dependency management.
- Security testing.
- Incident response.

**Remember:** Security is not achieved by installing one package or enabling one setting. It comes from applying appropriate controls consistently throughout the software lifecycle.
