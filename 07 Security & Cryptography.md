# 7.1 Security Fundamentals

## 1. Introduction to Application Security

Application security is the practice of protecting software applications, APIs, infrastructure, and data against unauthorized access, misuse, modification, and attacks.

In enterprise applications, security must be considered throughout the software development lifecycle rather than added only before production deployment.

### Why Is Application Security Important?

Consider a banking application:

- An attacker attempts to access another customer's account.
- A malicious user modifies an API request to change an account balance.
- An attacker steals an authentication token.
- An application exposes sensitive customer information through an API.
- A vulnerable dependency allows remote code execution.

Application security protects against these scenarios.

### Main Security Areas

| Area | Responsibility |
|---|---|
| Authentication | Verify user identity |
| Authorization | Control access to resources |
| Data security | Protect sensitive information |
| Network security | Protect communication |
| Application security | Prevent software vulnerabilities |
| Infrastructure security | Protect servers and cloud resources |
| Monitoring | Detect suspicious activities |
| Vulnerability management | Identify and fix weaknesses |

### Security in a Spring Boot Microservices Application

```text
                   Client
                      |
                      v
                 API Gateway
                      |
                Authentication
                      |
                Authorization
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       User        Payment     Employee
      Service      Service      Service
          |           |           |
          +-----------+-----------+
                      |
                      v
                  Databases
                      |
                      v
              Security Monitoring
```

Every service must enforce its own security requirements. A gateway is not a substitute for authorization checks inside downstream services.

---

## 2. CIA Triad

The CIA triad is a fundamental information security model consisting of:

1. Confidentiality.
2. Integrity.
3. Availability.

It describes three essential security objectives for protecting information.

### 2.1 Confidentiality

Confidentiality ensures that sensitive information is accessible only to authorized users and systems.

Examples:

- Only an employee can view their own salary details.
- Only authorized administrators can access compliance reports.
- Passwords are never stored as plain text.
- Communication between services uses encryption.

Common security controls:

- Authentication.
- Authorization.
- Encryption.
- Role-based access control.
- Data masking.
- Network access restrictions.

Example:

A user requests:

```http
GET /api/employees/101/salary
```

The application must verify that the user has permission to access employee 101's salary.

### 2.2 Integrity

Integrity ensures that information remains accurate, complete, and protected from unauthorized modification.

Examples:

- A user cannot modify another user's account balance.
- Audit logs cannot be modified by ordinary application users.
- A compliance control cannot be changed without appropriate permission.
- Data transferred between services is protected against unauthorized modification.

Common security controls:

- Hashing.
- Digital signatures.
- Database constraints.
- Access controls.
- Audit logging.
- Checksums.
- Version checks.

Example:

If an attacker modifies a payment request from ₹1,000 to ₹10,000, the application must validate the transaction and prevent unauthorized modification.

### 2.3 Availability

Availability ensures that systems and information remain accessible when authorized users need them.

Examples:

- Banking APIs remain available during normal traffic spikes.
- Applications recover after server failures.
- Systems protect themselves against denial-of-service attacks.
- Database backups allow recovery after failures.

Common security controls:

- Load balancing.
- Redundancy.
- Replication.
- Disaster recovery.
- Rate limiting.
- DDoS protection.
- Monitoring and alerting.

### CIA Triad Summary

| Principle | Meaning | Example |
|---|---|---|
| Confidentiality | Prevent unauthorized access | Encrypt sensitive data |
| Integrity | Prevent unauthorized modification | Audit logs and digital signatures |
| Availability | Ensure reliable access | Redundancy and failover |

### Interview Example

**Question: Explain the CIA triad with a real-world example.**

A banking application must protect customer information from unauthorized access, maintain the accuracy of account balances, and ensure that banking services remain available.

Confidentiality protects customer data, integrity prevents unauthorized transaction modifications, and availability ensures customers can access banking services.

---

## 3. Authentication vs Authorization

Authentication and authorization are two fundamental security concepts.

### 3.1 Authentication

Authentication verifies the identity of a user, application, or system.

It answers:

**Who are you?**

Examples:

- Username and password.
- OTP verification.
- Multi-factor authentication.
- Biometric authentication.
- API keys.
- Client certificates.

Example:

A user logs into an application using:

```text
Username: rahul
Password: ********
```

The application validates the credentials and establishes the user's authenticated identity.

### 3.2 Authorization

Authorization determines what an authenticated user is allowed to do.

It answers:

**What are you allowed to access?**

Examples:

- Admin can create and delete users.
- Manager can view team information.
- Employee can view their own profile.
- Auditor can view compliance reports but cannot modify them.

### Authentication vs Authorization

| Feature | Authentication | Authorization |
|---|---|---|
| Purpose | Verify identity | Verify permissions |
| Question | Who are you? | What can you do? |
| Happens | Before authorization | After identity is established |
| Example | Login | Access control |
| Failure | Invalid credentials | Insufficient permissions |
| HTTP status | 401 commonly | 403 commonly |

### HTTP 401 vs 403

**401 Unauthorized**

Despite the name, HTTP 401 generally means the request lacks valid authentication credentials.

Example:

```http
HTTP/1.1 401 Unauthorized
```

**403 Forbidden**

The user is authenticated but does not have permission to access the resource.

Example:

```http
HTTP/1.1 403 Forbidden
```

### Example

Consider an application with three roles:

```text
ADMIN
MANAGER
EMPLOYEE
```

Permissions:

| Operation | Admin | Manager | Employee |
|---|---|---|---|
| Create employee | Yes | No | No |
| View team | Yes | Yes | No |
| View own profile | Yes | Yes | Yes |
| Delete employee | Yes | No | No |

A user can successfully authenticate but still receive HTTP 403 when trying to perform an operation outside their permissions.

### Spring Security Example

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
}
```

Method-level authorization:

```java
@Service
public class EmployeeService {

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteEmployee(Long id) {
        // Delete employee
    }

    @PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
    public List<Employee> getEmployees() {
        return employeeRepository.findAll();
    }
}
```

Spring Security's `hasRole("ADMIN")` normally checks for the authority `ROLE_ADMIN`.

### Important Security Point

Never rely only on frontend authorization.

Hiding an Admin button in React does not prevent an attacker from directly calling the backend API.

Always enforce authorization on the server.

---

## 4. Least Privilege Principle

The Principle of Least Privilege (PoLP) means giving users, applications, services, and processes only the permissions they need to perform their responsibilities.

A user should not receive administrator access when read-only access is sufficient.

### Example

Consider a telecom governance platform.

Different users have different responsibilities:

| User | Required permission |
|---|---|
| Auditor | Read compliance records |
| Compliance Manager | Review and approve controls |
| Administrator | Manage users and configurations |
| Monitoring Service | Read operational metrics |
| Report Generator | Read data and generate reports |

The monitoring service should not have permission to delete compliance controls.

### Least Privilege in Backend Development

Bad approach:

```java
@PreAuthorize("hasRole('ADMIN')")
public void viewEmployee(Long id) {
    // Admin-only access even when unnecessary
}
```

Better approach:

```java
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER', 'EMPLOYEE')")
public Employee getEmployee(Long id) {
    // Additional ownership checks are still required
    return employeeRepository.findById(id).orElseThrow();
}
```

The exact authorization rule must also verify whether the user is allowed to access that particular employee record.

### Least Privilege in AWS

Examples:

- Give an application permission to read only a specific S3 bucket.
- Give a Lambda function access only to the required DynamoDB table.
- Avoid using AWS root credentials for application operations.
- Use IAM roles instead of hardcoded access keys.
- Separate deployment permissions from runtime permissions.

### Least Privilege in Database Access

A reporting service generally needs only read access.

```sql
GRANT SELECT ON employee TO reporting_user;
```

It should not receive unnecessary `INSERT`, `UPDATE`, or `DELETE` privileges.

### Benefits

- Reduces the impact of compromised accounts.
- Prevents accidental data modification.
- Limits insider threats.
- Reduces attack surface.
- Improves auditability.

### Interview Answer

Least privilege means providing only the minimum permissions required to perform a task. For example, a reporting microservice should have read-only database access rather than full database administrator permissions. This reduces the impact of compromised services or credentials.

---

## 5. Zero Trust Security

Zero Trust is a security model based on the principle:

**Never trust automatically; always verify.**

Traditional network security often assumed that systems inside a corporate network were trusted.

Zero Trust removes this implicit trust.

Every access request must be evaluated based on identity, device, context, and authorization policies.

### Traditional Security vs Zero Trust

Traditional approach:

```text
Internet
   |
   v
Firewall
   |
   v
Internal Network
   |
   v
Trusted Services
```

Zero Trust approach:

```text
       User / Application
               |
               v
       Identity Verification
               |
               v
       Context and Policy Check
               |
               v
       Authorization Decision
               |
               v
         Protected Resource
```

### Core Principles

1. Verify explicitly.
2. Use least privilege.
3. Assume breach.
4. Continuously evaluate access.
5. Monitor activity.
6. Secure communication between services.

### Example in Microservices

Suppose Employee Service calls Payment Service.

Even if both services run inside the same Kubernetes cluster, Payment Service should not automatically trust the request.

It should validate:

- Service identity.
- Authentication credentials.
- Token issuer and audience.
- Required permissions.
- Request context.

### Common Zero Trust Technologies

- OAuth 2.0.
- OpenID Connect.
- Mutual TLS (mTLS).
- Identity providers.
- API gateways.
- Service meshes.
- Device posture verification.
- Continuous monitoring.

### Zero Trust in Kubernetes

Examples:

- Restrict service-to-service communication using network policies.
- Use workload identities.
- Apply service-to-service authentication.
- Avoid exposing internal services publicly.
- Use RBAC for Kubernetes resources.
- Rotate secrets and certificates.

### Important Point

Zero Trust is not a single product or tool. It is an overall security architecture and operating model.

---

## 6. Defense in Depth

Defense in Depth means implementing multiple independent security layers so that failure of one control does not expose the entire system.

It follows the principle that no single security mechanism is sufficient.

### Example

Consider a Spring Boot application deployed on AWS.

```text
             Internet
                 |
                 v
          WAF / DDoS Protection
                 |
                 v
             API Gateway
                 |
                 v
          Authentication Layer
                 |
                 v
          Authorization Layer
                 |
                 v
          Spring Boot Service
                 |
                 v
          Input Validation
                 |
                 v
          Database Access
                 |
                 v
          Encryption / Backups
                 |
                 v
          Security Monitoring
```

### Security Layers

| Layer | Security control |
|---|---|
| Network | Firewall, security groups |
| Edge | WAF, DDoS protection |
| Identity | Authentication, MFA |
| Application | Authorization and input validation |
| API | Rate limiting and request validation |
| Database | Access control and encryption |
| Infrastructure | Patching and hardening |
| Monitoring | Audit logs and alerting |

### Example: Preventing SQL Injection

A secure application should use multiple controls:

1. Validate request data.
2. Use parameterized SQL queries.
3. Apply least-privilege database permissions.
4. Avoid exposing detailed SQL errors.
5. Monitor suspicious requests.

Even if one layer fails, other layers may reduce the impact.

### Benefits

- Reduces single points of security failure.
- Limits attack impact.
- Improves detection.
- Supports compliance requirements.
- Makes systems more resilient.

---

## 7. Threat Modeling

Threat modeling is a structured process of identifying potential security threats, understanding how an attacker could exploit weaknesses, and designing controls to reduce risk.

It should happen during system design and continue as the architecture changes.

### Why Is Threat Modeling Important?

Consider an application with:

- React frontend.
- Spring Boot backend.
- PostgreSQL database.
- Redis cache.
- Kafka messaging.
- AWS S3 storage.

Potential threats include:

- Stolen access tokens.
- Unauthorized API access.
- SQL injection.
- Exposed S3 objects.
- Kafka message tampering.
- Sensitive information in logs.
- Redis exposed to the public network.

Threat modeling helps identify these threats before production.

### Threat Modeling Process

```text
       Understand the System
                |
                v
        Identify Assets
                |
                v
        Identify Threats
                |
                v
      Identify Vulnerabilities
                |
                v
         Assess Risk
                |
                v
       Define Mitigations
                |
                v
         Validate Controls
```

### Step 1: Identify Assets

Assets are resources that need protection.

Examples:

- Customer information.
- Authentication tokens.
- Financial transactions.
- Source code.
- Database credentials.
- Compliance records.

### Step 2: Identify Entry Points

Entry points are places where users or external systems interact with the application.

Examples:

- REST APIs.
- Login pages.
- File uploads.
- Webhooks.
- Kafka consumers.
- Administrative interfaces.

### Step 3: Identify Trust Boundaries

A trust boundary separates components with different security assumptions.

Examples:

- Internet to API Gateway.
- API Gateway to microservices.
- Microservices to database.
- External partner to internal platform.

### Step 4: Identify Threats

Use threat modeling frameworks such as STRIDE.

### STRIDE Threat Model

| Threat | Meaning | Example |
|---|---|---|
| Spoofing | Pretending to be another identity | Stolen authentication token |
| Tampering | Unauthorized modification | Changing payment amount |
| Repudiation | Denying an action without reliable evidence | User denies approving a transaction |
| Information Disclosure | Exposing confidential information | API returns another user's data |
| Denial of Service | Making a service unavailable | Request flooding |
| Elevation of Privilege | Gaining higher permissions | Employee accesses Admin API |

### Step 5: Assess Risk

Risk assessment considers:

- Likelihood of exploitation.
- Business impact.
- Exposure.
- Existing security controls.

A simple qualitative model:

```text
Risk = Likelihood × Impact
```

This is a prioritization model, not a universal quantitative security formula.

### Step 6: Define Mitigations

| Threat | Possible mitigation |
|---|---|
| Spoofing | MFA, secure authentication, token validation |
| Tampering | Authorization, integrity checks, signatures |
| Repudiation | Audit logs, timestamps, traceability |
| Information disclosure | Encryption, access control, data masking |
| Denial of Service | Rate limiting, WAF, traffic controls |
| Elevation of privilege | RBAC, least privilege, server-side authorization |

### Example: Threat Modeling a File Upload API

Endpoint:

```http
POST /api/documents/upload
```

Potential threats:

1. Malicious file upload.
2. Oversized files causing resource exhaustion.
3. Unauthorized users uploading documents.
4. Public exposure of uploaded files.
5. Path traversal.
6. Malware stored in the document repository.

Mitigations:

- Authenticate users.
- Check upload permissions.
- Validate file size and type.
- Do not trust the supplied filename.
- Generate server-side storage names.
- Scan files for malware where appropriate.
- Store files outside public web roots.
- Apply access control to downloads.
- Log upload and download events.

### Interview Answer

Threat modeling is a proactive security process used to identify assets, entry points, trust boundaries, potential threats, and mitigations before or during development. For example, when designing a file upload API, I would evaluate malicious files, oversized uploads, unauthorized access, and storage exposure, then implement validation, authorization, scanning, and monitoring.

---

## 8. OWASP Top 10

OWASP stands for Open Worldwide Application Security Project.

It is a nonprofit organization that provides security guidance, tools, documentation, and community resources.

The OWASP Top 10 highlights important categories of web application security risks.

**Version note:** The OWASP Top 10:2025 is the latest published web application awareness edition as of December 2026. The categories below follow that edition.

### OWASP Top 10:2025

| Category | Description |
|---|---|
| A01: Broken Access Control | Users access resources or actions they should not be allowed to access |
| A02: Security Misconfiguration | Incorrect or insecure application and infrastructure configuration |
| A03: Software Supply Chain Failures | Risks in dependencies, build systems, and software delivery |
| A04: Cryptographic Failures | Weak or missing protection of sensitive data |
| A05: Injection | Untrusted input changes the meaning of commands or queries |
| A06: Insecure Design | Security weaknesses caused by design-level flaws |
| A07: Authentication Failures | Weaknesses in identity verification and authentication |
| A08: Software or Data Integrity Failures | Failure to protect software, updates, or data from unauthorized modification |
| A09: Security Logging and Alerting Failures | Inadequate security event logging, detection, and alerting |
| A10: Mishandling of Exceptional Conditions | Unsafe handling of errors, failures, and unusual execution conditions |

### 8.1 Broken Access Control

Occurs when users can access resources or perform operations outside their permissions.

Example:

```http
GET /api/employees/101
```

A user changes the ID:

```http
GET /api/employees/102
```

If the backend does not verify ownership or permissions, the user may access another employee's data.

This is an example of an insecure direct object reference (IDOR), commonly associated with broken access control.

Prevention:

- Enforce server-side authorization.
- Apply object-level access checks.
- Use least privilege.
- Test access across user roles.
- Avoid relying on frontend restrictions.

### 8.2 Security Misconfiguration

Occurs when application or infrastructure settings are insecure.

Examples:

- Default passwords.
- Publicly accessible databases.
- Debug mode enabled in production.
- Excessive CORS permissions.
- Exposed Actuator endpoints.
- Detailed stack traces returned to clients.

Prevention:

- Secure configuration defaults.
- Environment-specific configuration.
- Infrastructure hardening.
- Secret management.
- Regular configuration reviews.

### 8.3 Software Supply Chain Failures

Occurs when weaknesses in third-party dependencies, build systems, development tools, or delivery pipelines compromise the application.

Examples:

- Vulnerable Maven dependency.
- Compromised npm package.
- Untrusted container image.
- Exposed CI/CD credentials.
- Unverified build artifacts.

Prevention:

- Dependency scanning.
- Software composition analysis.
- Trusted package repositories.
- Lockfiles and version control.
- Artifact integrity verification.
- Software Bill of Materials (SBOM).
- Secure CI/CD pipelines.

### 8.4 Cryptographic Failures

Occurs when sensitive information is not protected using appropriate cryptographic mechanisms.

Examples:

- Passwords stored as plain text.
- Weak encryption algorithms.
- Hardcoded encryption keys.
- Sensitive data transmitted over HTTP.
- Improper key management.

Prevention:

- Use TLS for network communication.
- Use modern, approved encryption algorithms.
- Hash passwords using Argon2id, bcrypt, or an appropriately configured password-hashing algorithm.
- Store secrets in a secrets manager.
- Rotate cryptographic keys.
- Avoid storing unnecessary sensitive data.

Important distinction:

- Encryption is reversible using a key.
- Hashing is designed to be one-way.
- Password hashing should use a dedicated password-hashing algorithm, not plain SHA-256.

### 8.5 Injection

Injection occurs when untrusted input is interpreted as part of a command or query.

Common examples:

- SQL injection.
- NoSQL injection.
- Command injection.
- LDAP injection.

Vulnerable SQL:

```java
String query =
    "SELECT * FROM users WHERE username = '"
    + username + "'";
```

An attacker may provide malicious input that changes the query.

Secure approach:

```java
@Query("SELECT u FROM User u WHERE u.username = :username")
Optional<User> findByUsername(
    @Param("username") String username
);
```

Use parameterized queries and safe query-building APIs.

### 8.6 Insecure Design

Occurs when an application lacks appropriate security controls at the design level.

Examples:

- No rate limiting for OTP requests.
- No transaction limits.
- No account recovery abuse protection.
- No authorization model for sensitive operations.
- No protection against duplicate financial requests.

Prevention:

- Threat modeling.
- Security requirements.
- Secure architecture reviews.
- Abuse-case analysis.
- Rate limiting.
- Business-rule validation.

### 8.7 Authentication Failures

Occurs when authentication mechanisms are weak or incorrectly implemented.

Examples:

- Weak passwords.
- No MFA for sensitive accounts.
- Poor session management.
- Insecure password reset.
- No brute-force protection.
- Improper JWT validation.

Prevention:

- Strong authentication.
- MFA where appropriate.
- Secure password hashing.
- Session expiration.
- Login rate limiting.
- Secure token validation and rotation strategies.

### 8.8 Software or Data Integrity Failures

Occurs when software or data is accepted or processed without verifying its integrity or trustworthiness.

Examples:

- Installing unverified packages.
- Accepting unsigned software updates.
- Trusting unverified serialized data.
- Processing tampered build artifacts.

Prevention:

- Signed artifacts.
- Integrity verification.
- Trusted CI/CD pipelines.
- Dependency validation.
- Secure deserialization.
- Controlled software release processes.

### 8.9 Security Logging and Alerting Failures

Occurs when security events are not recorded, monitored, or detected appropriately.

Examples:

- Failed login attempts are not recorded.
- Privilege changes are not audited.
- Suspicious API activity is not monitored.
- Security alerts are ignored.
- Logs contain sensitive credentials.

Prevention:

- Centralized logging.
- Audit trails.
- Alerting rules.
- Security event monitoring.
- Log retention policies.
- Sensitive-data masking.
- Time synchronization.

### 8.10 Mishandling of Exceptional Conditions

Occurs when unexpected errors, resource failures, or unusual execution conditions are handled unsafely.

Examples:

- Returning stack traces to users.
- Continuing after a failed authorization check.
- Leaving transactions partially completed.
- Failing to release resources.
- Returning success when a critical operation failed.

Prevention:

- Fail securely.
- Validate exceptional paths.
- Use proper transaction boundaries.
- Apply timeouts and resource limits.
- Return safe error messages.
- Log sufficient diagnostic information without exposing secrets.

### OWASP Practical Mapping for Spring Boot

| Vulnerability | Spring Boot security practice |
|---|---|
| Broken access control | Spring Security and method-level authorization |
| Misconfiguration | Secure profiles and configuration |
| Supply chain failures | Maven dependency scanning |
| Cryptographic failures | TLS, password hashing, secret management |
| Injection | Parameterized JPA queries |
| Insecure design | Threat modeling and architecture reviews |
| Authentication failures | Spring Security, MFA, secure tokens |
| Integrity failures | Signed artifacts and secure pipelines |
| Logging failures | Centralized audit logging and alerting |
| Exceptional conditions | Safe exception handling and failure testing |

---

## 9. Secure Coding Principles

Secure coding means writing software in a way that prevents common security weaknesses and protects data, systems, and users.

### 9.1 Validate All Inputs

Never trust data received from:

- Frontend applications.
- External APIs.
- File uploads.
- Message queues.
- Third-party integrations.

Example:

```java
public record EmployeeRequest(

    @NotBlank
    @Size(max = 100)
    String name,

    @Email
    String email,

    @Min(18)
    @Max(100)
    int age
) {}
```

Controller:

```java
@PostMapping("/employees")
public ResponseEntity<?> createEmployee(
        @Valid @RequestBody EmployeeRequest request) {

    return ResponseEntity.ok(employeeService.create(request));
}
```

Validation must also include business rules and authorization checks.

### 9.2 Use Parameterized Queries

Avoid concatenating user input into SQL.

Bad:

```java
String sql =
    "SELECT * FROM users WHERE email = '" + email + "'";
```

Good:

```java
@Query("SELECT u FROM User u WHERE u.email = :email")
Optional<User> findByEmail(@Param("email") String email);
```

### 9.3 Never Store Plain-Text Passwords

Bad:

```text
password = mypassword123
```

Good:

- Use a dedicated password-hashing algorithm.
- Use a unique salt.
- Store the resulting password hash.
- Never log the original password.

### 9.4 Avoid Hardcoded Secrets

Bad:

```java
String secret = "my-production-password";
```

Better:

- Environment-based configuration.
- Cloud secret managers.
- Vault-based secret management.
- Runtime secret injection.

### 9.5 Apply Authorization on Every Sensitive Operation

```java
@PreAuthorize("hasAuthority('CONTROL_DELETE')")
public void deleteControl(Long id) {
    controlRepository.deleteById(id);
}
```

Also validate object ownership and business-level access requirements.

### 9.6 Use Secure HTTP Communication

Use HTTPS/TLS to protect communication between:

- Browser and API Gateway.
- API Gateway and backend services.
- Microservices.
- Backend and external providers.

### 9.7 Avoid Exposing Sensitive Information

Do not return:

- Database passwords.
- Internal server paths.
- Stack traces.
- Access tokens.
- Secret keys.
- Sensitive customer details.

Bad error response:

```json
{
  "error": "SQL connection failed",
  "databasePassword": "secret123"
}
```

Better:

```json
{
  "code": "INTERNAL_SERVER_ERROR",
  "message": "An unexpected error occurred",
  "traceId": "abc-123"
}
```

### 9.8 Use Secure Session and Token Handling

- Use secure cookie attributes when cookies store sessions or tokens.
- Use `HttpOnly` where JavaScript should not access the cookie.
- Use `Secure` so cookies are sent only over HTTPS.
- Set an appropriate `SameSite` policy.
- Validate token issuer, audience, signature, and expiration.
- Protect refresh tokens.
- Implement revocation or rotation strategies where needed.

### 9.9 Use Safe File Handling

- Validate file size.
- Validate file content, not just extension.
- Generate storage filenames.
- Prevent path traversal.
- Scan untrusted files.
- Restrict download permissions.
- Store files outside public directories.

### 9.10 Follow Secure Dependency Management

- Keep libraries updated.
- Remove unused dependencies.
- Scan dependencies.
- Review transitive dependencies.
- Avoid unknown package sources.
- Track vulnerability advisories.

---

## 10. Security Testing

Security testing identifies vulnerabilities before attackers exploit them.

It should be part of the development lifecycle and CI/CD pipeline.

### Types of Security Testing

#### 10.1 SAST (Static Application Security Testing)

SAST analyzes source code or compiled code without executing the application.

It identifies potential vulnerabilities in the code.

Examples:

- SQL injection patterns.
- Hardcoded secrets.
- Insecure cryptographic usage.
- Unsafe APIs.

Tools:

- SonarQube.
- Checkmarx.
- Fortify.
- Semgrep.

Example:

A SAST tool may detect SQL built using string concatenation.

Advantages:

- Early vulnerability detection.
- Can run during development.
- Helps developers fix problems before deployment.

Limitations:

- Can produce false positives.
- Cannot identify every runtime configuration issue.

#### 10.2 DAST (Dynamic Application Security Testing)

DAST tests a running application from the outside.

It sends requests and analyzes application responses.

Examples:

- Authentication bypass attempts.
- SQL injection probes.
- XSS testing.
- Security header checks.
- Session management testing.

Tools:

- OWASP ZAP.
- Burp Suite.

Advantages:

- Tests actual running behavior.
- Does not require source code.
- Can identify runtime vulnerabilities.

Limitations:

- Requires a running test environment.
- May miss code paths that are not exercised.

#### 10.3 IAST (Interactive Application Security Testing)

IAST combines aspects of static and dynamic testing.

It observes application behavior while the application is running, often using an agent.

It can identify how untrusted input flows through application code.

#### 10.4 SCA (Software Composition Analysis)

SCA identifies vulnerabilities in third-party dependencies.

Example:

A Spring Boot application uses an outdated library with a known critical vulnerability.

SCA tools can identify the affected dependency and its version.

Examples:

- OWASP Dependency-Check.
- Snyk.
- Mend.

#### 10.5 Penetration Testing

Penetration testing simulates real-world attacks to identify exploitable vulnerabilities.

A security tester may attempt to:

- Bypass authentication.
- Escalate privileges.
- Exploit SQL injection.
- Access unauthorized records.
- Abuse file uploads.
- Exploit insecure APIs.

Penetration testing must be authorized and performed within an agreed scope.

#### 10.6 Security Code Review

Developers or security reviewers inspect source code for security issues.

Common review areas:

- Authentication.
- Authorization.
- SQL queries.
- Input validation.
- Exception handling.
- Secret management.
- File handling.
- Logging.

### Security Testing Comparison

| Testing | Full form | Main purpose |
|---|---|---|
| SAST | Static Application Security Testing | Analyze source or compiled code |
| DAST | Dynamic Application Security Testing | Test running application |
| IAST | Interactive Application Security Testing | Analyze runtime behavior |
| SCA | Software Composition Analysis | Detect vulnerable dependencies |
| Penetration Testing | Simulated attack | Identify exploitable weaknesses |
| Code Review | Manual or assisted inspection | Find design and implementation flaws |

### Security Testing in CI/CD

```text
        Developer Commit
                |
                v
             Build
                |
                v
          Unit Testing
                |
                v
          SAST Scanning
                |
                v
          SCA Scanning
                |
                v
          Integration Tests
                |
                v
          Deploy to Test
                |
                v
          DAST Scanning
                |
                v
         Security Approval
                |
                v
          Production Deploy
```

Security gates should define which vulnerabilities block a release and which require documented risk acceptance.

---

## 11. Vulnerability Management

Vulnerability management is the continuous process of identifying, assessing, prioritizing, fixing, and monitoring security vulnerabilities.

It is not a one-time activity.

### Vulnerability Management Lifecycle

```text
        Discover Assets
              |
              v
       Identify Vulnerabilities
              |
              v
        Assess and Prioritize
              |
              v
          Remediate
              |
              v
           Validate
              |
              v
           Monitor
              |
              v
       Continuous Improvement
```

### Step 1: Asset Discovery

Identify systems that need protection:

- Servers.
- APIs.
- Databases.
- Containers.
- Cloud resources.
- Dependencies.
- Third-party services.

### Step 2: Vulnerability Identification

Use:

- Vulnerability scanners.
- Dependency scanners.
- SAST.
- DAST.
- Penetration testing.
- Security advisories.
- Container image scanners.

### Step 3: Risk Assessment

Not all vulnerabilities have the same risk.

Consider:

- Severity.
- Exploitability.
- Internet exposure.
- Business impact.
- Data sensitivity.
- Existing security controls.
- Availability of patches.

### CVSS

CVSS stands for Common Vulnerability Scoring System.

It provides a standardized way to communicate vulnerability severity.

Common CVSS v3.1 severity ranges:

| Score | Severity |
|---|---|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

CVSS is a useful input for prioritization, but it should not be the only factor. Real-world exposure and active exploitation may change remediation priority.

### Step 4: Remediation

Possible actions:

- Upgrade vulnerable libraries.
- Apply security patches.
- Change insecure configuration.
- Remove unnecessary services.
- Rotate compromised credentials.
- Fix vulnerable application code.
- Restrict network access.

### Step 5: Validation

After fixing a vulnerability:

- Re-run security scans.
- Execute regression tests.
- Verify the patch.
- Confirm the vulnerability is no longer exploitable.
- Document the remediation.

### Step 6: Continuous Monitoring

Monitor:

- Newly discovered vulnerabilities.
- Dependency updates.
- Security advisories.
- Container image vulnerabilities.
- Suspicious application behavior.
- Patch compliance.

### Example: Vulnerable Maven Dependency

Suppose a Spring Boot application uses an outdated dependency.

The vulnerability management process:

1. SCA scanner identifies the vulnerable library.
2. Security team evaluates severity and exploitability.
3. Development team checks a patched version.
4. Dependency is upgraded.
5. Unit and integration tests run.
6. SAST/SCA scans run again.
7. Release is approved after validation.

### Vulnerability vs Threat vs Risk

| Term | Meaning | Example |
|---|---|---|
| Threat | Potential cause of harm | Attacker |
| Vulnerability | Weakness that can be exploited | SQL injection flaw |
| Exploit | Technique used to exploit a weakness | Malicious SQL input |
| Risk | Potential likelihood and impact of harm | Customer data exposure |

---

## 12. Security in Spring Boot Microservices

Security in microservices requires protecting both external requests and internal service communication.

### Typical Architecture

```text
                React Frontend
                       |
                       v
                  API Gateway
                       |
                 OAuth / OIDC
                       |
             +---------+---------+
             |         |         |
             v         v         v
          User      Employee   Payment
         Service     Service   Service
             |         |         |
             +---------+---------+
                       |
                 Database Layer
                       |
                 Audit Logging
```

### Important Security Controls

#### 1. Authentication

Use a trusted identity provider and appropriate authentication protocols.

Examples:

- OAuth 2.0.
- OpenID Connect.
- JWT access tokens.

OAuth 2.0 is primarily an authorization framework. OpenID Connect adds an identity layer on top of OAuth 2.0.

#### 2. Authorization

Use:

- Role-based access control (RBAC).
- Attribute-based access control (ABAC).
- Method-level security.
- Object-level authorization.

#### 3. API Security

Apply:

- HTTPS.
- Token validation.
- Rate limiting.
- Input validation.
- Request size limits.
- Secure CORS configuration.

#### 4. Service-to-Service Security

Use:

- Workload identity.
- mTLS where appropriate.
- Short-lived credentials.
- Token audience validation.
- Network policies.

#### 5. Database Security

- Least-privilege database accounts.
- Encrypted connections.
- Managed credentials.
- Audit logging.
- Restricted network access.

#### 6. Secrets Management

Never commit credentials into Git.

Use:

- AWS Secrets Manager.
- HashiCorp Vault.
- Kubernetes Secrets with appropriate encryption and access controls.
- Other managed secret stores.

#### 7. Logging and Auditing

Log security events such as:

- Login failures.
- Permission changes.
- Administrative actions.
- Suspicious API access.
- Sensitive data access where required.

Never log passwords, full access tokens, private keys, or unnecessary personal data.

---

## 13. Common Security Interview Questions and Answers

### Q1. What is the CIA triad?

The CIA triad consists of Confidentiality, Integrity, and Availability. Confidentiality protects data from unauthorized access, integrity prevents unauthorized modification, and availability ensures systems remain accessible.

### Q2. What is the difference between authentication and authorization?

Authentication verifies who the user is. Authorization determines what the authenticated user is allowed to access or perform.

### Q3. What is the principle of least privilege?

It means giving users and services only the minimum permissions required to perform their tasks.

### Q4. What is Zero Trust?

Zero Trust is a security model where no user, device, or service is automatically trusted. Every access request must be authenticated, authorized, and evaluated based on context.

### Q5. What is Defense in Depth?

Defense in Depth uses multiple security layers so that failure of one control does not compromise the entire system.

### Q6. What is threat modeling?

Threat modeling is the process of identifying assets, entry points, trust boundaries, threats, vulnerabilities, and mitigations during system design.

### Q7. What is STRIDE?

STRIDE is a threat modeling framework covering Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.

### Q8. What is OWASP?

OWASP is an organization that provides open security resources, tools, and guidance for improving application security. Its Top 10 highlights important web application security risks.

### Q9. What is SQL injection?

SQL injection occurs when untrusted input changes the meaning of a SQL query. It can be prevented using parameterized queries and safe query-building techniques.

### Q10. What is broken access control?

It occurs when an application allows users to access resources or perform actions outside their authorized permissions.

### Q11. What is SAST?

SAST analyzes application source code or compiled code without executing the application to identify potential vulnerabilities.

### Q12. What is DAST?

DAST tests a running application from the outside by sending requests and analyzing responses for security weaknesses.

### Q13. What is the difference between SAST and DAST?

SAST analyzes code without running the application. DAST tests an executing application through its exposed interfaces.

### Q14. What is vulnerability management?

It is the continuous process of discovering, assessing, prioritizing, remediating, and monitoring security vulnerabilities.

### Q15. What is CVSS?

CVSS is a standardized scoring system used to communicate the severity of security vulnerabilities.

### Q16. Why should passwords be hashed instead of encrypted?

Password hashing is designed to be one-way, so the original password cannot simply be recovered. Encryption is reversible with the correct key. Passwords should be stored using dedicated algorithms such as Argon2id or bcrypt.

### Q17. What is the difference between hashing and encryption?

Hashing produces a one-way digest. Encryption transforms data into a reversible form that can be decrypted using a key.

### Q18. Why is frontend authorization insufficient?

Frontend controls can be modified or bypassed. Attackers can directly call backend APIs, so authorization must always be enforced on the server.

### Q19. How do you secure a REST API?

Use authentication, server-side authorization, HTTPS, input validation, parameterized queries, rate limiting, secure error handling, secret management, and security monitoring.

### Q20. How do you secure microservices?

Use identity-based authentication, token validation, service-to-service authorization, mTLS where appropriate, network policies, least privilege, secure secrets, and centralized monitoring.

### Q21. What is an IDOR vulnerability?

Insecure Direct Object Reference occurs when an application exposes an object identifier and fails to verify whether the requesting user is authorized to access that object.

### Q22. What is defense in depth in a Spring Boot application?

It means applying multiple controls, such as API Gateway protection, authentication, method-level authorization, input validation, database permissions, encryption, and security monitoring.

---

## 14. Quick Revision Cheat Sheet

| Topic | Key point |
|---|---|
| CIA Triad | Confidentiality, Integrity, Availability |
| Authentication | Verify identity |
| Authorization | Verify permissions |
| Least Privilege | Minimum necessary permissions |
| Zero Trust | Never trust automatically; always verify |
| Defense in Depth | Multiple independent security layers |
| Threat Modeling | Identify threats before exploitation |
| STRIDE | Six threat categories |
| OWASP Top 10 | Major web application security risks |
| Secure Coding | Prevent vulnerabilities during development |
| SAST | Static code analysis |
| DAST | Testing a running application |
| IAST | Runtime analysis with instrumentation |
| SCA | Dependency vulnerability analysis |
| Penetration Testing | Authorized simulated attack |
| CVSS | Vulnerability severity scoring |
| Vulnerability Management | Discover, assess, remediate, validate, monitor |

---

## 15. SDE-2 Interview Preparation Checklist

You should be able to explain and apply:

- [ ] CIA triad with practical examples.
- [ ] Authentication vs authorization.
- [ ] HTTP 401 vs 403.
- [ ] Least privilege in application and AWS environments.
- [ ] Zero Trust architecture.
- [ ] Defense in Depth.
- [ ] Threat modeling lifecycle.
- [ ] STRIDE threat modeling.
- [ ] OWASP Top 10 categories.
- [ ] SQL injection prevention.
- [ ] Broken access control and IDOR.
- [ ] Password hashing vs encryption.
- [ ] Secure JWT validation.
- [ ] Secure file upload implementation.
- [ ] API security best practices.
- [ ] Spring Security method-level authorization.
- [ ] Microservices service-to-service security.
- [ ] SAST vs DAST vs IAST vs SCA.
- [ ] Vulnerability assessment and CVSS.
- [ ] Dependency scanning in CI/CD.
- [ ] Security logging and monitoring.
- [ ] Vulnerability remediation lifecycle.

**Most important SDE-2 interview scenario:** Explain how you would secure a Spring Boot microservices application containing sensitive employee and compliance data. Cover authentication, authorization, least privilege, token validation, database security, API protection, threat modeling, vulnerability scanning, and production monitoring.


# 7.2 Cryptography

Cryptography is the practice of protecting information using mathematical techniques so that only authorized people or systems can access, verify, or trust it.

It is a fundamental part of application security, especially in Java full-stack applications, REST APIs, microservices, authentication systems, databases, and cloud infrastructure.

## 1. Why Cryptography Is Required

Cryptography helps achieve four major security goals:

| Goal | Meaning | Example |
|---|---|---|
| Confidentiality | Prevent unauthorized people from reading data | Encrypting customer information |
| Integrity | Detect unauthorized modification | SHA-256 checksum |
| Authentication | Verify the identity of a user or system | HMAC-based API authentication |
| Non-repudiation | Provide evidence that a private-key holder signed data | Digital signatures |

### Real-world example

Consider a banking application:

1. A user submits a payment request.
2. HTTPS encrypts communication between the browser and server.
3. The server authenticates the request.
4. A digital signature can verify the authenticity of a signed payment instruction.
5. Hashing can help detect whether stored or transferred data has changed.

Cryptography protects data both during transmission and, when correctly implemented, while stored.

---

## 2. Symmetric Encryption

Symmetric encryption uses the same secret key for both encryption and decryption.

The sender and receiver must securely share the secret key before exchanging encrypted data.

### How it works

```text
             Shared Secret Key
                    |
                    |
Original Data       |
     |              |
     v              |
+-------------------+
| Encryption        |
| Algorithm (AES)   |
+-------------------+
     |
     v
Encrypted Data
     |
     | Transmitted or stored
     v
+-------------------+
| Decryption        |
| Algorithm (AES)   |
+-------------------+
     ^
     |
Shared Secret Key
     |
     v
Original Data
```

### Example

Original message:

```text
Account Number: 123456789
```

After encryption:

```text
Encrypted: 8f2a9c... (illustrative ciphertext)
```

The receiver uses the same secret key to decrypt the ciphertext.

### Advantages

- Very fast compared with asymmetric encryption.
- Suitable for encrypting large amounts of data.
- Requires relatively less computational power.
- Commonly used for database encryption, file encryption, and network communication.

### Disadvantages

- Securely sharing the secret key is difficult.
- If the key is compromised, an attacker may decrypt protected data.
- Managing keys across many users and services becomes challenging.

### Common algorithms

- AES.
- ChaCha20.

**Interview point:** Symmetric encryption is generally preferred for bulk data encryption because it is computationally efficient.

---

## 3. Asymmetric Encryption

Asymmetric encryption uses two mathematically related keys:

1. Public key: Can be shared with other people or systems.
2. Private key: Must be kept secret by its owner.

Data encrypted using the recipient's public key can be decrypted using the corresponding private key.

### How it works

```text
Sender
   |
   | Original Message
   v
Encrypt using Receiver's Public Key
   |
   v
Encrypted Message
   |
   | Network
   v
Receiver
   |
   | Decrypt using Receiver's Private Key
   v
Original Message
```

### Example

Suppose service A wants to send confidential information to service B.

1. Service B shares its public key with service A.
2. Service A encrypts the information using B's public key.
3. Service A sends the encrypted information.
4. Service B decrypts it using its private key.

An attacker who intercepts the encrypted message cannot normally decrypt it without the private key.

### Advantages

- Public keys can be distributed without exposing private keys.
- Helps solve the secret-key distribution problem.
- Supports digital signatures.
- Useful for establishing secure communication.

### Disadvantages

- Slower than symmetric encryption.
- Requires more computational resources.
- Key and certificate management can be complex.
- Encryption schemes have message-size and usage limitations.

### Common algorithms

- RSA.
- ECC-based cryptographic schemes.

**Interview point:** Asymmetric cryptography is commonly used for authentication, digital signatures, and secure key establishment. Symmetric encryption is then used for efficient bulk data transfer.

---

## 4. Symmetric vs Asymmetric Encryption

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret key | Public and private key pair |
| Speed | Fast | Generally slower |
| Key distribution | Difficult | Public key can be shared |
| Large data encryption | Suitable | Generally not suitable directly |
| Digital signatures | Not provided by ordinary symmetric encryption alone | Supported |
| Examples | AES, ChaCha20 | RSA, ECC |
| Typical usage | File and database encryption | Key establishment and signatures |

### Real-world usage: HTTPS

HTTPS uses a combination of asymmetric and symmetric cryptography.

A simplified TLS flow:

1. The client connects to the server.
2. The server presents its digital certificate.
3. The client validates the certificate and server identity.
4. The client and server establish shared session keys using a supported key-establishment mechanism.
5. Both sides use symmetric authenticated encryption for application data.

Modern TLS commonly uses ephemeral Diffie-Hellman key exchange, such as ECDHE, and AEAD ciphers such as AES-GCM or ChaCha20-Poly1305.

This combination provides efficient communication and can provide forward secrecy.

---

## 5. AES (Advanced Encryption Standard)

AES is a widely used symmetric encryption algorithm.

It encrypts and decrypts data using the same secret key.

### AES key sizes

| AES Variant | Key Size | Block Size |
|---|---:|---:|
| AES-128 | 128 bits | 128 bits |
| AES-192 | 192 bits | 128 bits |
| AES-256 | 256 bits | 128 bits |

AES always operates on a 128-bit block, regardless of the key size.

### AES operation

```text
Original Plaintext
       |
       v
AES Encryption
       |
       | Secret Key + Nonce/IV
       v
Ciphertext + Authentication Tag
       |
       v
AES Decryption
       |
       v
Original Plaintext
```

The nonce or IV requirements depend on the selected AES mode.

### AES modes

| Mode | Description | Recommendation |
|---|---|---|
| ECB | Encrypts blocks independently | Avoid; leaks patterns |
| CBC | Uses chaining between blocks | Legacy use; requires correct padding and separate authentication |
| CTR | Converts block cipher into a stream-like cipher | Requires unique nonce/counter values |
| GCM | Provides encryption and authentication | Preferred for many modern applications |

### AES-GCM

AES-GCM is an authenticated encryption mode.

It provides:

- Confidentiality: Protects the original data.
- Integrity: Detects unauthorized modification.
- Authentication: Verifies that the ciphertext and associated authenticated data have not been tampered with.

It produces an authentication tag that must be verified during decryption.

### Important AES-GCM rule

Never reuse the same nonce with the same key.

Nonce reuse can seriously compromise security.

### Java AES-GCM example

```java
import javax.crypto.Cipher;
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import java.security.SecureRandom;
import java.util.Base64;

public class AesExample {

    public static void main(String[] args) throws Exception {

        KeyGenerator keyGenerator =
                KeyGenerator.getInstance("AES");

        keyGenerator.init(256);

        SecretKey secretKey = keyGenerator.generateKey();

        byte[] nonce = new byte[12];

        SecureRandom secureRandom = new SecureRandom();
        secureRandom.nextBytes(nonce);

        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");

        GCMParameterSpec gcmSpec =
                new GCMParameterSpec(128, nonce);

        cipher.init(Cipher.ENCRYPT_MODE, secretKey, gcmSpec);

        String message = "Confidential customer information";

        byte[] encrypted =
                cipher.doFinal(message.getBytes(
                        java.nio.charset.StandardCharsets.UTF_8));

        System.out.println(
                Base64.getEncoder().encodeToString(encrypted));

        // Store or transmit the nonce along with the ciphertext.
        // The secret key must be stored securely and separately.
    }
}
```

For decryption, initialize another cipher with:

- `Cipher.DECRYPT_MODE`
- The same secret key.
- The original nonce.
- The same GCM tag-length configuration.

Then call `doFinal()` on the encrypted bytes. Authentication failure must cause decryption to fail; never use unauthenticated plaintext.

**Production note:** This example generates a new key for demonstration. A production application should use a securely managed, persistent key from a KMS or secrets-management system. Never generate a new encryption key for every request unless the design explicitly supports key storage and retrieval.

---

## 6. RSA (Rivest-Shamir-Adleman)

RSA is an asymmetric cryptographic algorithm based on the mathematical difficulty of factoring large integers.

It uses:

- Public key.
- Private key.

### RSA key usage

For confidentiality:

```text
Sender
   |
   | Encrypt using Public Key
   v
Ciphertext
   |
   v
Receiver
   |
   | Decrypt using Private Key
   v
Original Message
```

For digital signatures, the direction is conceptually different:

```text
Sender
   |
   | Sign using Private Key
   v
Digital Signature
   |
   v
Receiver
   |
   | Verify using Public Key
   v
Signature Valid / Invalid
```

### RSA use cases

- Digital signatures.
- Certificate-based authentication.
- Secure key establishment.
- Legacy and interoperable cryptographic systems.

### RSA key size

Common modern deployments use RSA keys of at least 2048 bits. Stronger requirements may call for 3072-bit keys or another suitable algorithm.

### RSA padding

Never use raw RSA without a secure padding scheme.

Common choices:

- RSA-OAEP for encryption.
- RSA-PSS for digital signatures.

### Limitations

- Slower than symmetric encryption.
- Large keys and ciphertexts.
- Not appropriate for directly encrypting large files.
- Must use secure padding and appropriate key sizes.

**Interview point:** RSA is typically used for signatures or protecting small values such as keys, not for encrypting large application payloads directly.

---

## 7. ECC (Elliptic Curve Cryptography)

ECC is a family of asymmetric cryptographic techniques based on mathematical operations over elliptic curves.

It provides strong security with relatively small keys compared with RSA.

### Example comparison

| Algorithm | Approximate Security Level | Typical Key Size |
|---|---:|---:|
| RSA | 128-bit | 3072 bits |
| ECC | 128-bit | 256 bits |

These are approximate security-level comparisons, not interchangeable algorithm configurations.

### ECC applications

- ECDSA: Digital signatures.
- ECDH: Key agreement.
- ECDHE: Ephemeral key agreement.
- Ed25519: EdDSA signature scheme using a specific Edwards curve.

### Advantages

- Smaller keys.
- Efficient bandwidth usage.
- Good performance for many modern cryptographic applications.
- Widely used in TLS and mobile applications.

### RSA vs ECC

| Feature | RSA | ECC |
|---|---|---|
| Cryptographic type | Asymmetric | Asymmetric family |
| Key size | Larger | Smaller for comparable security |
| Performance | Depends on operation and implementation | Often efficient, especially with small keys |
| Common usage | Encryption and signatures | Key agreement and signatures |
| Examples | RSA-OAEP, RSA-PSS | ECDH, ECDSA, Ed25519 |

**Interview point:** ECC offers comparable security to RSA with much smaller keys, making it attractive for modern systems with bandwidth or resource constraints.

---

## 8. Hashing

Hashing is the process of converting input data of arbitrary length into a fixed-length output called a hash or digest.

A cryptographic hash function is designed to be one-way: given the digest, it should be computationally infeasible to recover the original input.

### Example

```text
Input:
Hello World

SHA-256:
a591a6d40bf420404a011733cfb7b190
d62c65bf0bcda32b57b277d9ad9f146e
```

The output is always 256 bits for SHA-256.

### Important properties

1. Deterministic: The same input produces the same hash.
2. Fixed-length output: Output length does not depend on input length.
3. Preimage resistance: Difficult to find an input matching a given digest.
4. Second-preimage resistance: Difficult to find a different input with the same digest as a specified input.
5. Collision resistance: Difficult to find any two different inputs with the same digest.
6. Avalanche effect: A small input change should cause a significant digest change.

### Hashing process

```text
Input Data
    |
    v
Hash Function
    |
    v
Fixed-Length Digest
```

### Important distinction

Hashing is not encryption.

- Encryption is reversible when the correct key is available.
- Hashing is designed to be one-way.
- Hashing does not require a decryption key.

### Common hashing algorithms

| Algorithm | Status |
|---|---|
| MD5 | Broken for collision resistance; avoid |
| SHA-1 | Broken for collision resistance; avoid |
| SHA-256 | Widely used and secure for appropriate applications |
| SHA-384 | Secure SHA-2 variant |
| SHA-512 | Secure SHA-2 variant |
| SHA-3 | Modern cryptographic hash family |

For password storage, use a dedicated password-hashing algorithm such as Argon2id, scrypt, bcrypt, or PBKDF2 rather than plain SHA-256.

---

## 9. SHA-256

SHA-256 is a cryptographic hash function from the SHA-2 family.

It produces a 256-bit hash value, typically represented as 64 hexadecimal characters.

### Example

```text
Input:
Hello

SHA-256:
185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969
```

Even a small input change produces a significantly different digest.

### Java SHA-256 example

```java
import java.security.MessageDigest;
import java.util.HexFormat;

public class HashExample {

    public static void main(String[] args) throws Exception {

        String input = "Hello World";

        MessageDigest digest =
                MessageDigest.getInstance("SHA-256");

        byte[] hash =
                digest.digest(input.getBytes(
                        java.nio.charset.StandardCharsets.UTF_8));

        String hexHash = HexFormat.of().formatHex(hash);

        System.out.println(hexHash);
    }
}
```

### SHA-256 use cases

- File integrity verification.
- Data fingerprinting.
- Digital signature workflows.
- Content-addressed storage.
- Blockchain systems.
- Message digest generation.

### Important security point

Do not store user passwords as plain SHA-256 hashes.

Attackers can quickly calculate hashes for large numbers of likely passwords using GPUs and precomputed dictionaries.

Use a password-hashing algorithm with a unique salt and configurable work factor.

---

## 10. HMAC (Hash-Based Message Authentication Code)

HMAC combines a cryptographic hash function with a secret key to provide message authentication and integrity.

Unlike a plain hash, HMAC requires a secret key.

### Why HMAC is required

Suppose a service sends this request:

```text
{
  "accountId": 101,
  "amount": 5000
}
```

An attacker could modify the amount while the request is in transit.

A plain SHA-256 hash alone does not prevent this because an attacker can calculate a new hash after modifying the message.

With HMAC, the sender and receiver share a secret key.

The sender calculates:

```text
HMAC = HMAC-SHA256(secretKey, message)
```

The receiver calculates the HMAC again using the same secret key and compares it with the received value.

If the values differ, the message is rejected.

### HMAC flow

```text
Sender
  |
  | Message + Secret Key
  v
HMAC-SHA256
  |
  v
Message + HMAC
  |
  | Network
  v
Receiver
  |
  | Message + Shared Secret Key
  v
HMAC-SHA256
  |
  v
Compare HMAC Values
  |
  +---- Match ----> Accept
  |
  +---- Mismatch -> Reject
```

### Java HMAC-SHA256 example

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.HexFormat;

public class HmacExample {

    public static String generateHmac(
            String message,
            byte[] secretKey
    ) throws Exception {

        Mac mac = Mac.getInstance("HmacSHA256");

        SecretKeySpec keySpec =
                new SecretKeySpec(secretKey, "HmacSHA256");

        mac.init(keySpec);

        byte[] hmac = mac.doFinal(
                message.getBytes(StandardCharsets.UTF_8));

        return HexFormat.of().formatHex(hmac);
    }
}
```

For verification, compare MAC byte arrays using a constant-time comparison such as `MessageDigest.isEqual()` rather than ordinary string equality.

### HMAC use cases

- API request signing.
- Webhook verification.
- Message integrity.
- Service-to-service authentication.
- Token-based authentication designs.

### HMAC vs SHA-256

| Feature | SHA-256 | HMAC-SHA256 |
|---|---|---|
| Secret key | Not required | Required |
| Integrity checking | Can detect accidental changes when the expected digest is trusted | Authenticates messages using a shared secret |
| Authentication | No | Yes, for holders of the shared secret |
| Typical use | Checksums and fingerprints | API and message authentication |

**Important:** HMAC does not encrypt the message. It only provides authentication and integrity.

---

## 11. Digital Signatures

A digital signature is a cryptographic mechanism used to verify the authenticity and integrity of digital data.

It uses asymmetric cryptography.

The sender signs data using a private key, and the receiver verifies the signature using the corresponding public key.

### Digital signature process

```text
                 Sender
                   |
                   v
              Original Data
                   |
                   v
                Hashing
                   |
                   v
              Message Digest
                   |
                   v
         Sign using Private Key
                   |
                   v
             Digital Signature
                   |
                   | Send data + signature
                   v
                 Receiver
                   |
          +--------+--------+
          |                 |
          v                 v
      Original Data    Digital Signature
          |                 |
          v                 v
        Hashing       Verify using
                      Public Key
          |                 |
          v                 v
     Calculated Digest  Verification Result
          |                 |
          +--------+--------+
                   |
                   v
          Valid / Invalid Signature
```

The exact signature algorithm defines how the digest and private key are used. For example, RSA-PSS and ECDSA have different signing and verification procedures.

### What digital signatures provide

- Authentication: Evidence that the corresponding private key was used to sign.
- Integrity: Detects changes to signed data.
- Non-repudiation support: Can provide evidence in a legal or organizational process, subject to key control, identity verification, and applicable law.

### Example use cases

- Software package signing.
- Digital certificates.
- Electronic document signing.
- Financial transaction authorization.
- Secure software updates.
- API request signing.

### Digital signature vs encryption

| Feature | Digital Signature | Encryption |
|---|---|---|
| Primary purpose | Authenticity and integrity | Confidentiality |
| Key used by sender | Private key | Recipient's public key for asymmetric encryption |
| Key used by receiver | Public key | Recipient's private key |
| Hides message content | No | Yes |
| Detects unauthorized modification | Yes | Authenticated encryption can |

A digital signature does not automatically encrypt the signed data. A system may need both signing and encryption.

---

## 12. Encryption vs Hashing

This is one of the most frequently asked cryptography interview questions.

| Feature | Encryption | Hashing |
|---|---|---|
| Purpose | Confidentiality | Integrity/fingerprinting |
| Reversible | Yes, with the correct key | Designed to be one-way |
| Key required | Depends on algorithm; required for encryption | Not for ordinary hash functions |
| Output | Ciphertext | Fixed-length digest |
| Original data recoverable | Yes, with correct decryption key | Not normally |
| Example | AES-GCM | SHA-256 |
| Typical use | Sensitive files and database fields | Checksums and integrity workflows |

### Example

**Encryption:**

```text
Original: password123
Encryption: AES
Output: Encrypted ciphertext
Decryption: password123
```

**Hashing:**

```text
Original: password123
Hashing: SHA-256
Output: Fixed-length digest
Reverse to original: Not feasible in general
```

### Which one should be used for passwords?

Passwords should not be stored using reversible encryption or a fast general-purpose hash such as SHA-256.

Use a dedicated password-hashing algorithm such as Argon2id, bcrypt, scrypt, or PBKDF2.

---

## 13. Salting

A salt is a randomly generated value added to a password before password hashing.

Each password should have its own unique salt.

### Why salting is required

Suppose two users have the same password:

```text
User A Password: welcome123
User B Password: welcome123
```

Without salting, a deterministic hash function produces the same hash for both users.

An attacker can use precomputed hash tables to identify common passwords.

With unique salts:

```text
User A:
Password + Salt A -> Password Hash A

User B:
Password + Salt B -> Password Hash B
```

Even though both users have the same password, their stored hashes will differ.

### Password storage architecture

```text
User Registration
       |
       v
Receive Password
       |
       v
Generate Random Salt
       |
       v
Argon2id / bcrypt / scrypt / PBKDF2
       |
       v
Password Hash
       |
       v
Store Hash + Salt + Algorithm Parameters
```

During login:

1. User submits a password.
2. Application retrieves the stored salt and algorithm parameters.
3. Password-hashing algorithm processes the submitted password.
4. The resulting hash is checked against the stored hash using the algorithm's verification mechanism.
5. Login succeeds or fails.

### Important points

- Salt is not a secret.
- A salt must be unique and generated using a cryptographically secure random generator.
- Store the salt with the password hash.
- Use an established password-hashing library.
- Do not create your own password-hashing algorithm.

### Salt vs Pepper

| Feature | Salt | Pepper |
|---|---|---|
| Purpose | Prevent identical passwords from producing identical stored hashes | Add a secret application-level defense |
| Unique per password | Yes | Usually shared across a defined group of passwords |
| Secret | No | Yes |
| Storage | Stored with password hash | Stored separately, such as in a secrets manager |

---

## 14. Key Derivation

Key derivation is the process of generating a cryptographic key from another secret value or input.

It is used to generate strong encryption keys from passwords or to derive multiple independent keys from a master secret.

### Why key derivation is required

Human passwords usually do not contain enough randomness to be safe encryption keys directly.

A key derivation function transforms a password into a key using a salt and computational cost.

### Common key derivation functions

| Algorithm | Purpose |
|---|---|
| PBKDF2 | Password-based key derivation using repeated iterations |
| scrypt | Password-based derivation designed to increase memory cost |
| Argon2id | Modern password-hashing and key-derivation choice |
| HKDF | Derives cryptographic keys from high-entropy input key material |

### Password-based key derivation

```text
User Password
      |
      v
Unique Random Salt
      |
      v
Key Derivation Function
(Argon2id / PBKDF2 / scrypt)
      |
      v
Derived Key
      |
      v
Encryption or Password Verification
```

### HKDF example concept

A service may have one securely generated master secret.

Instead of using the same key for every purpose, it can derive separate keys:

```text
Master Secret
      |
      v
HKDF
      |
      +----> Encryption Key
      |
      +----> Authentication Key
      |
      +----> Signing-related Key Material
```

This provides cryptographic separation between purposes.

### Important distinction

- Password hashing is designed for safely storing and verifying passwords.
- PBKDF2, scrypt, and Argon2id are designed to make password guessing expensive.
- HKDF is designed to derive keys from high-entropy input material; it is not a replacement for password hashing.

---

## 15. Key Rotation

Key rotation is the process of periodically replacing cryptographic keys with new keys.

It reduces the impact of a compromised or outdated key and supports security and compliance requirements.

### Why key rotation is required

Consider a production application that encrypts customer information using AES.

If the encryption key is exposed, an attacker may be able to decrypt data protected by that key.

Rotating the key helps limit future exposure, but previously encrypted data must also be considered.

### Key rotation process

```text
Existing Encryption Key (K1)
          |
          v
Create New Key (K2)
          |
          v
Make K2 Active for New Encryption
          |
          v
Decrypt Existing Data Using K1
          |
          v
Re-encrypt Data Using K2
          |
          v
Verify Migration
          |
          v
Retire K1 When Safe
```

### Key rotation strategies

**1. Immediate rotation**

- Stop using the old key for new encryption.
- Start using the new key.
- Re-encrypt affected data.
- Revoke the old key after validation.

**2. Gradual rotation**

- New data is encrypted with the new key.
- Old data is decrypted using its associated old key.
- Data is gradually re-encrypted.
- Old keys remain available for decryption until migration is complete.

### Key versioning

Store the key identifier or version with the encrypted record.

Example:

```json
{
  "keyVersion": "v2",
  "nonce": "base64-encoded-nonce",
  "ciphertext": "base64-encoded-ciphertext"
}
```

When decrypting:

1. Read the key version.
2. Retrieve the matching key from the KMS.
3. Decrypt using the stored nonce and ciphertext.
4. If necessary, migrate the data to the current key version.

### Key rotation best practices

- Use a KMS or HSM for key management.
- Never hardcode encryption keys in source code.
- Restrict key access using IAM and least privilege.
- Audit key usage.
- Maintain old keys only as long as needed for decryption or verification.
- Separate key rotation from data migration.
- Maintain backups and recovery procedures.
- Rotate immediately when compromise is suspected.
- Test recovery before retiring old keys.

### AWS example

AWS Key Management Service (KMS) can manage cryptographic keys.

An application can use KMS to encrypt data keys rather than storing raw encryption keys in application configuration.

A common envelope encryption flow:

```text
Application
    |
    v
Request Data Key from AWS KMS
    |
    +----> Plaintext Data Key
    |
    +----> Encrypted Data Key
    |
    v
Encrypt Data using Plaintext Data Key
    |
    v
Store:
    - Ciphertext
    - Encrypted Data Key
    - Nonce
    - Key Metadata
    |
    v
Discard Plaintext Data Key from Memory
```

For decryption, the application asks KMS to decrypt the encrypted data key, then uses the returned plaintext data key to decrypt the data.

This is called envelope encryption.

---

## 16. Public and Private Keys

Public and private keys are mathematically related keys used by asymmetric cryptographic algorithms.

### Public key

- Can be shared with other systems.
- Used for encryption in suitable public-key encryption schemes.
- Used to verify digital signatures.
- Can be included in a digital certificate.

### Private key

- Must remain secret.
- Used to decrypt data in suitable public-key encryption schemes.
- Used to generate digital signatures.
- Must be protected using secure storage, access controls, and appropriate cryptographic hardware where required.

### Example

```text
Service A                         Service B
   |                                 |
   |                         Public Key
   |<--------------------------------|
   |
   | Encrypt Message using
   | B's Public Key
   |
   | Encrypted Message
   |-------------------------------->|
   |                                 |
   |                       Decrypt using
   |                       B's Private Key
   |                                 |
   |                          Original Message
```

### Public/private key use cases

| Use case | Key |
|---|---|
| Encrypt for a recipient | Recipient's public key |
| Decrypt received ciphertext | Recipient's private key |
| Create a digital signature | Signer's private key |
| Verify a digital signature | Signer's public key |
| Establish shared secret with ECDH | Each party's private key and the other party's public key |

### Important security rules

- Never share private keys.
- Protect private keys with KMS, HSM, or secure keystores.
- Public keys can be distributed, but their authenticity must be verified.
- Use certificates and trusted certificate authorities where appropriate.
- Rotate and revoke keys when required.
- Do not assume that receiving a public key proves who owns it.

---

## 17. Cryptography in Java Applications

Java provides cryptographic APIs through the Java Cryptography Architecture (JCA) and Java Cryptography Extension (JCE).

Important classes:

| Java Class | Purpose |
|---|---|
| `MessageDigest` | Generate cryptographic hashes |
| `Cipher` | Encrypt and decrypt data |
| `Mac` | Generate and verify message authentication codes |
| `Signature` | Create and verify digital signatures |
| `KeyPairGenerator` | Generate public/private key pairs |
| `KeyGenerator` | Generate symmetric keys |
| `KeyFactory` | Create key objects from encoded key material |
| `SecureRandom` | Generate cryptographically secure random values |
| `SecretKeySpec` | Represent a secret key |
| `GCMParameterSpec` | Configure AES-GCM parameters |

### Common Java algorithm names

```java
MessageDigest.getInstance("SHA-256");

Cipher.getInstance("AES/GCM/NoPadding");

Mac.getInstance("HmacSHA256");

Signature.getInstance("SHA256withRSA");

KeyPairGenerator.getInstance("RSA");

KeyPairGenerator.getInstance("EC");

KeyGenerator.getInstance("AES");
```

Algorithm availability depends on the Java security provider and runtime configuration.

### Secure coding practices

1. Use `SecureRandom`, not `Random`, for security-sensitive random values.
2. Prefer AES-GCM or another appropriate authenticated encryption mode.
3. Never reuse AES-GCM nonces with the same key.
4. Use established libraries for password hashing.
5. Never store passwords as plaintext.
6. Never hardcode encryption keys.
7. Never log passwords, private keys, secret keys, or decrypted sensitive information.
8. Validate digital signatures before trusting signed content.
9. Use secure key storage and access control.
10. Keep cryptographic libraries and runtime providers updated.
11. Avoid designing custom cryptographic algorithms.
12. Use constant-time verification where secret-dependent comparisons are involved.

---

## 18. Cryptography in Spring Boot Microservices

Consider an enterprise telecom governance platform containing multiple Spring Boot microservices.

Services may exchange sensitive operational information, compliance data, customer identifiers, and authentication tokens.

Cryptography helps protect these interactions.

### Example architecture

```text
                  Client Application
                         |
                         | HTTPS / TLS
                         v
                    API Gateway
                         |
                         v
                Authentication Service
                         |
                         v
                 Telecom Governance API
                         |
              +----------+----------+
              |                     |
              v                     v
        Compliance Service      Asset Service
              |                     |
              v                     v
         PostgreSQL              PostgreSQL
              |                     |
              +----------+----------+
                         |
                         v
                    AWS KMS
```

### Where cryptography is used

| Layer | Cryptographic technique | Purpose |
|---|---|---|
| Client to gateway | TLS | Secure communication |
| Service-to-service | TLS / mTLS | Protect and authenticate service communication |
| Database fields | AES-GCM or managed encryption | Protect sensitive information |
| Password storage | Argon2id / bcrypt | Secure password verification |
| API request signing | HMAC | Verify message integrity and sender possession of secret |
| JWT signing | RSA or ECDSA, for example | Verify token authenticity |
| File integrity | SHA-256 | Detect changes |
| Digital document approval | Digital signatures | Verify signed content |

### JWT signing example

A JWT can be signed using:

- HS256: HMAC with a shared secret.
- RS256: RSA with a private signing key and public verification key.
- ES256: ECDSA with a supported elliptic curve.

A signed JWT provides integrity and authenticity verification. It does not automatically encrypt the token's payload.

### Production design considerations

- Store signing keys in a secure key-management system.
- Support key identifiers (`kid`) so verifiers can select the right verification key.
- Maintain a controlled key rotation process.
- Validate token issuer, audience, expiration, and signature.
- Use TLS for communication.
- Avoid placing sensitive information in JWT payloads unless the token is encrypted or the data is otherwise safe to disclose.
- Use separate keys for separate purposes.

---

## 19. Common Cryptography Mistakes

| Mistake | Why It Is Dangerous | Correct Approach |
|---|---|---|
| Storing passwords using SHA-256 | Fast hashing makes password guessing easier | Use Argon2id, bcrypt, scrypt, or PBKDF2 |
| Using AES-ECB | Reveals repeated data patterns | Use authenticated encryption such as AES-GCM |
| Reusing AES-GCM nonce | Can compromise confidentiality and authentication | Use a unique nonce per encryption under a given key |
| Hardcoding keys | Keys can leak through source code and builds | Use KMS or secure secrets management |
| Using raw RSA | Insecure and vulnerable to attacks | Use RSA-OAEP or RSA-PSS as appropriate |
| Using MD5 or SHA-1 for security | Collision resistance is broken | Use SHA-256 or a suitable modern alternative |
| Using plain SHA-256 for API authentication | Anyone can recompute the hash | Use HMAC with a protected secret |
| Assuming signed JWT is encrypted | Payload can generally be decoded | Use encryption separately if confidentiality is needed |
| Sharing private keys | Allows impersonation or unauthorized decryption | Keep private keys protected |
| Ignoring key rotation | Compromised or outdated keys remain active | Implement versioned key lifecycle management |

---

## 20. Interview Questions and Answers

### Q1. What is cryptography?

Cryptography is a technique used to protect information through encryption, hashing, authentication, and digital signatures. It helps provide confidentiality, integrity, and authentication.

### Q2. What is the difference between symmetric and asymmetric encryption?

Symmetric encryption uses the same secret key for encryption and decryption. Asymmetric encryption uses a public/private key pair. AES is symmetric, while RSA is asymmetric.

### Q3. Why is AES preferred for encrypting large amounts of data?

AES is computationally efficient and provides strong security with standard key sizes. It is suitable for encrypting large files, database data, and network traffic.

### Q4. What is AES-GCM?

AES-GCM is an authenticated encryption mode. It provides confidentiality, integrity, and authentication. It requires a unique nonce for each encryption operation under the same key.

### Q5. What is RSA?

RSA is an asymmetric cryptographic algorithm that uses public and private keys. It supports encryption using suitable padding schemes and digital signatures.

### Q6. What is ECC?

ECC is a family of asymmetric cryptographic techniques that provides strong security with smaller keys than RSA for comparable security levels.

### Q7. What is hashing?

Hashing converts input data into a fixed-length digest. Cryptographic hashes are designed to be one-way and are used for integrity checking and fingerprinting.

### Q8. What is SHA-256?

SHA-256 is a SHA-2 cryptographic hash function that generates a 256-bit digest, usually represented as 64 hexadecimal characters.

### Q9. Can we decrypt a SHA-256 hash?

No. SHA-256 is a one-way hash function, not encryption. An attacker may guess candidate inputs and compare their hashes, but there is no decryption operation.

### Q10. What is HMAC?

HMAC combines a secret key with a hash function to provide message authentication and integrity. It is commonly used for API request signing and webhook verification.

### Q11. What is the difference between hashing and HMAC?

A normal hash does not require a secret key. HMAC requires a shared secret key, allowing the receiver to verify that a message was created by someone possessing that key.

### Q12. What is a digital signature?

A digital signature is generated using a private key and verified using the corresponding public key. It helps prove authenticity and detect changes to signed data.

### Q13. What is salting?

Salting means adding a unique random value to each password before password hashing. It prevents identical passwords from producing identical stored hashes and reduces the effectiveness of precomputed attacks.

### Q14. What is key derivation?

Key derivation generates cryptographic keys from passwords or other secret material. PBKDF2, scrypt, and Argon2id are password-based options; HKDF derives keys from high-entropy input material.

### Q15. What is key rotation?

Key rotation replaces old cryptographic keys with new keys. It helps limit exposure if a key is compromised and supports security policies.

### Q16. What is the difference between public and private keys?

A public key can be shared and is used for operations such as encryption or signature verification. A private key must remain secret and is used for corresponding operations such as decryption or signing.

### Q17. How does HTTPS use cryptography?

HTTPS uses TLS. The server presents a certificate, the parties establish shared session keys using a secure key-establishment mechanism, and symmetric authenticated encryption protects application traffic.

### Q18. How should passwords be stored in a Spring Boot application?

Passwords should be stored using a dedicated password encoder such as BCrypt or an Argon2 implementation. Each password gets a unique salt, and the application verifies passwords using the encoder's verification method.

### Q19. Why should we not use AES directly with a password?

A human password usually lacks sufficient randomness and may be weak. A password-based key derivation function should first derive a cryptographic key using a salt and suitable work parameters.

### Q20. What is envelope encryption?

Envelope encryption uses a data encryption key to encrypt application data. A key-management service encrypts the data key, which is stored alongside the ciphertext. The plaintext data key is not stored persistently.

---

## 21. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| Symmetric encryption | Same secret key for encryption and decryption |
| Asymmetric encryption | Public and private key pair |
| AES | Symmetric encryption algorithm |
| AES-GCM | Authenticated encryption mode |
| RSA | Asymmetric algorithm |
| ECC | Asymmetric cryptography with smaller keys |
| Hashing | One-way fixed-length digest |
| SHA-256 | 256-bit hash |
| HMAC | Hash function + secret key |
| Digital signature | Sign with private key, verify with public key |
| Salting | Unique random value added to each password before hashing |
| Key derivation | Generate keys from passwords or secret material |
| Key rotation | Replace old cryptographic keys |
| Public key | Shareable key |
| Private key | Secret key |

### Remember these combinations

```text
AES-GCM
    = Symmetric authenticated encryption

RSA-OAEP
    = RSA encryption padding scheme

RSA-PSS
    = RSA digital signature scheme

ECDH / ECDHE
    = Elliptic-curve key agreement

ECDSA
    = Elliptic-curve digital signature

SHA-256
    = Cryptographic hash

HMAC-SHA256
    = Message authentication using a secret key

Argon2id / bcrypt / scrypt
    = Password hashing

PBKDF2
    = Password-based key derivation

HKDF
    = Key derivation from high-entropy input
```

---

## 22. SDE-2 Interview Preparation Checklist

You should be able to explain the following without referring to notes:

- [ ] Symmetric vs asymmetric encryption with a real-world example.
- [ ] AES key sizes and why AES-GCM is preferred over ECB.
- [ ] Why AES-GCM nonce reuse is dangerous.
- [ ] RSA encryption vs RSA digital signatures.
- [ ] ECC, ECDH, ECDSA, and their differences.
- [ ] SHA-256 and cryptographic hash properties.
- [ ] Why hashing is not encryption.
- [ ] SHA-256 vs HMAC-SHA256.
- [ ] How HMAC protects API requests.
- [ ] How digital signatures work.
- [ ] How password salting prevents identical hashes.
- [ ] Why Argon2id or bcrypt is preferred for password storage.
- [ ] PBKDF2 vs Argon2id vs HKDF.
- [ ] Public key vs private key.
- [ ] How TLS establishes secure communication.
- [ ] How JWT signing works using HS256 and RS256.
- [ ] How key rotation works in production.
- [ ] How AWS KMS and envelope encryption protect application data.
- [ ] How to use Java JCA/JCE APIs securely.
- [ ] How to design cryptographic key management for Spring Boot microservices.

**SDE-2 expectation:** Do not just memorize algorithm definitions. Be able to explain which cryptographic technique you would choose for password storage, database encryption, API authentication, secure service communication, and digital document signing—and why.

# 7.3 TLS and Certificates

TLS (Transport Layer Security) is a cryptographic protocol used to secure communication between applications over a network.

It protects data exchanged between browsers, backend services, APIs, databases, and microservices.

TLS provides three major security properties:

1. **Confidentiality:** Prevents unauthorized parties from reading transmitted data.
2. **Integrity:** Detects unauthorized modification of transmitted data.
3. **Authentication:** Verifies the identity of the communicating server and, optionally, the client.

TLS is essential for HTTPS, secure REST APIs, service-to-service communication, payment systems, and enterprise microservice architectures.

---

## 1. SSL vs TLS

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are protocols designed to secure network communication.

TLS is the successor to SSL.

SSL is obsolete and insecure. Modern applications should use TLS.

### SSL versions

| Protocol | Status |
|---|---|
| SSL 2.0 | Deprecated and insecure |
| SSL 3.0 | Deprecated and insecure |
| TLS 1.0 | Deprecated |
| TLS 1.1 | Deprecated |
| TLS 1.2 | Secure when correctly configured |
| TLS 1.3 | Modern recommended version |

### SSL vs TLS comparison

| Feature | SSL | TLS |
|---|---|---|
| Full form | Secure Sockets Layer | Transport Layer Security |
| Developed by | Netscape | IETF |
| Security | Obsolete | Modern security protocol |
| Encryption | Older cryptographic algorithms | Modern cryptographic algorithms |
| Handshake | Older handshake design | Improved handshake |
| Usage | Should not be used | Used in HTTPS and secure APIs |

### Example

When a user opens:

```text
https://example.com
```

The browser establishes a TLS connection with the server.

The communication is encrypted so that intermediate network devices cannot normally read or modify the application data without detection.

**Interview point:** People commonly say SSL certificate, but modern HTTPS uses TLS. The term SSL certificate is still widely used commercially.

---

## 2. TLS Handshake

The TLS handshake is the process through which a client and server establish a secure communication session.

During the handshake, they:

- Negotiate the TLS version and cryptographic parameters.
- Authenticate the server using its certificate.
- Establish shared session keys.
- Confirm that the handshake has not been tampered with.

### TLS 1.3 handshake

A simplified TLS 1.3 handshake:

```text
       Client                         Server
          |                              |
          |------- ClientHello -------->|
          |                              |
          |  Supported TLS versions      |
          |  Cipher suites               |
          |  Key share                   |
          |                              |
          |<------ ServerHello ----------|
          |                              |
          |  Selected parameters         |
          |  Server key share            |
          |                              |
          |<------ EncryptedExtensions --|
          |<------ Certificate ----------|
          |<------ CertificateVerify ----|
          |<------ Finished -------------|
          |                              |
          |------- Finished ------------>|
          |                              |
          |                              |
          |==== Secure Communication ====|
```

### Step-by-step explanation

**Step 1: ClientHello**

The client sends a ClientHello message containing:

- Supported TLS versions.
- Supported cipher suites.
- Random values.
- Key-share information.
- Other supported extensions.

**Step 2: ServerHello**

The server responds with:

- Selected TLS version and parameters.
- Selected cipher suite.
- Its key-share information.

**Step 3: Key establishment**

The client and server use their ephemeral key shares to establish shared secret material, commonly using ECDHE.

Both sides derive the same session traffic keys without sending those keys directly over the network.

**Step 4: Server authentication**

The server sends its certificate chain and a CertificateVerify message.

The client validates the certificate chain and verifies the server's proof of possession of the corresponding private key.

**Step 5: Finished messages**

Both sides exchange Finished messages to verify the integrity of the handshake.

**Step 6: Encrypted communication**

The client and server now exchange application data using symmetric authenticated encryption.

### Important TLS 1.2 vs TLS 1.3 difference

| Feature | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Handshake | Typically two round trips for a full handshake | Typically one round trip |
| Cipher suites | More legacy choices | Smaller modern set |
| Key exchange | Supports older and modern methods | Uses modern ephemeral key exchange in normal full handshakes |
| Forward secrecy | Depends on selected key exchange | Normal certificate-based full handshake provides forward secrecy |
| Static RSA key exchange | Supported by older configurations | Removed |
| Security | Secure when configured properly | Improved protocol design |

### What is forward secrecy?

Forward secrecy means that compromise of a server's long-term private key does not automatically reveal previously recorded sessions.

TLS 1.3 normally uses ephemeral key exchange, so session traffic keys are derived separately from the long-term certificate key.

**Interview point:** The server's certificate private key is not normally used to directly encrypt all HTTPS traffic. TLS establishes temporary symmetric session keys for efficient communication.

---

## 3. Certificate Authority (CA)

A Certificate Authority is a trusted organization that issues and signs digital certificates.

A CA verifies that an applicant is authorized to receive a certificate for a particular identity, such as a domain name or organization.

### Why is a CA required?

Suppose a browser connects to:

```text
https://bank.example.com
```

The server presents a certificate claiming that it belongs to `bank.example.com`.

How does the browser know whether the certificate is trustworthy?

The browser validates the certificate's signature chain against trusted CA certificates.

### CA workflow

```text
Website Owner
     |
     | Generate Key Pair
     |
     v
Create CSR
     |
     v
Submit CSR to CA
     |
     v
CA Validates Domain / Identity
     |
     v
CA Signs Certificate
     |
     v
Server Receives Certificate
     |
     v
Configure HTTPS
```

### Examples of Certificate Authorities

- Let's Encrypt.
- DigiCert.
- GlobalSign.
- Sectigo.

### CA responsibilities

- Verify certificate requests.
- Issue certificates.
- Sign certificates.
- Maintain certificate policies.
- Support certificate revocation.
- Publish certificate status information.

**Interview point:** A CA acts as a trusted third party that binds an identity, such as a domain name, to a public key through a digital certificate.

---

## 4. Root and Intermediate Certificates

Certificate authorities commonly use a hierarchical trust model.

The hierarchy usually contains:

1. Root CA.
2. Intermediate CA.
3. End-entity certificate (server or client certificate).

### Certificate hierarchy

```text
             Trusted Root CA
                    |
                    | Signs
                    v
             Intermediate CA
                    |
                    | Signs
                    v
              Server Certificate
                    |
                    v
             example.com
```

### Root CA

- The highest level in a certificate chain.
- Usually self-signed.
- Its certificate is distributed through trusted operating systems, browsers, or managed trust stores.
- Its private key must be highly protected.

### Intermediate CA

- Signed by a root CA or another trusted intermediate.
- Used to issue end-entity certificates.
- Protects the root CA by reducing the need to use its private key frequently.

### Server certificate

- Issued to a server, domain, or service identity.
- Contains the server's public key and identity information.
- Is normally signed by an intermediate CA.

### Why use intermediate certificates?

If an intermediate CA's private key is compromised, the CA can revoke that intermediate certificate without necessarily replacing the root CA's trust anchor.

Intermediate CAs also provide operational separation and help protect root keys.

### Example chain

```text
Root CA
  |
  +-- Intermediate CA 1
         |
         +-- api.example.com certificate
         |
         +-- app.example.com certificate
```

**Interview point:** The root certificate is trusted because it is present in the client's trust store. The intermediate certificate connects the server certificate to that trusted root.

---

## 5. X.509 Certificates

X.509 is a standard format for public-key certificates.

It defines how certificate information is structured and how the certificate is digitally signed.

An X.509 certificate typically contains:

| Field | Description |
|---|---|
| Version | X.509 certificate version |
| Serial Number | Unique identifier assigned by the issuer |
| Signature Algorithm | Algorithm used by the issuer to sign the certificate |
| Issuer | CA that issued the certificate |
| Subject | Identity represented by the certificate |
| Valid From | Beginning of validity period |
| Valid To | Expiration date |
| Subject Public Key Info | Public key and its algorithm |
| Subject Alternative Name (SAN) | DNS names, IP addresses, or other supported identities |
| Key Usage | Permitted cryptographic operations |
| Extended Key Usage | Intended usage, such as server or client authentication |
| Signature | CA's digital signature |

### Example certificate information

```text
Certificate:
    Version: 3

    Subject:
        CN=api.example.com

    Issuer:
        CN=Example Intermediate CA

    Validity:
        Not Before: 2026-01-01
        Not After: 2027-01-01

    Subject Public Key:
        RSA 2048-bit

    Subject Alternative Name:
        DNS:api.example.com
        DNS:www.example.com

    Extended Key Usage:
        TLS Web Server Authentication
```

This is illustrative certificate information.

### Common certificate extensions

**Subject Alternative Name (SAN)**

Contains the identities for which the certificate is valid.

Modern hostname verification relies on SAN rather than relying only on the Common Name (CN).

**Key Usage**

Defines permitted operations such as:

- Digital signature.
- Key encipherment.
- Key agreement.

**Extended Key Usage**

Defines the certificate's intended purpose, such as:

- TLS Web Server Authentication.
- TLS Web Client Authentication.
- Code Signing.

### Important point

A certificate does not contain the private key.

It contains the public key and identity information, along with the CA's digital signature.

---

## 6. Public Key Infrastructure (PKI)

PKI is a framework of technologies, policies, processes, and trusted entities used to create, distribute, validate, and revoke digital certificates.

It enables secure identity verification using public-key cryptography.

### Main PKI components

| Component | Responsibility |
|---|---|
| Certificate Authority | Issues and signs certificates |
| Registration Authority | Performs identity verification and registration tasks |
| Root CA | Provides the trust anchor |
| Intermediate CA | Issues certificates under the CA hierarchy |
| Certificate Repository | Stores and publishes certificates |
| CRL | Publishes lists of revoked certificates |
| OCSP Responder | Provides certificate status information |
| End Entity | Server, client, user, or device holding a certificate |

### PKI architecture

```text
                  Root CA
                     |
                     v
               Intermediate CA
                     |
                     v
              Certificate Issuance
                     |
           +---------+---------+
           |                   |
           v                   v
       Server A             Client B
           |                   |
           +---------+---------+
                     |
                     v
              Certificate Validation
                     |
          +----------+----------+
          |                     |
          v                     v
         CRL                  OCSP
          |                     |
          +----------+----------+
                     |
                     v
              Trust Decision
```

### PKI use cases

- HTTPS websites.
- Mutual TLS.
- Enterprise device authentication.
- Secure email.
- Code signing.
- VPN authentication.
- Internal microservice communication.

**Interview point:** PKI is the overall trust infrastructure. X.509 is the certificate format used within that infrastructure.

---

## 7. CSR Generation

CSR stands for Certificate Signing Request.

A CSR is a request submitted to a Certificate Authority when an applicant wants a signed digital certificate.

It contains information such as:

- Subject identity.
- Public key.
- Requested certificate attributes or extensions, where supported.
- A signature created using the corresponding private key.

### CSR generation workflow

```text
Generate Private Key
        |
        v
Generate Public Key
        |
        v
Create CSR using Private Key
        |
        v
Submit CSR to CA
        |
        v
CA Validates Request
        |
        v
CA Issues Signed Certificate
```

### Generate a private key

Example using OpenSSL:

```bash
openssl genrsa -out server.key 2048
```

This creates an RSA private key.

For new systems, select the key algorithm and size according to current security policy.

### Generate CSR

```bash
openssl req -new \
  -key server.key \
  -out server.csr \
  -subj "/CN=api.example.com"
```

For modern hostname verification, include the required SAN values in the CSR through an appropriate OpenSSL configuration.

Example:

```ini
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req
prompt = no

[req_distinguished_name]
CN = api.example.com

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = api.example.com
DNS.2 = www.example.com
```

Generate the CSR using the configuration:

```bash
openssl req -new \
  -key server.key \
  -out server.csr \
  -config openssl.cnf
```

### View CSR details

```bash
openssl req -in server.csr -noout -text
```

### Important security point

The private key must never be submitted to the CA.

Only the CSR is submitted. It contains the public key and is signed using the private key to demonstrate possession of the corresponding private key.

---

## 8. Certificate Signing

Certificate signing is the process through which a Certificate Authority digitally signs a certificate request and issues a trusted certificate.

### Certificate signing process

1. Applicant generates a private/public key pair.
2. Applicant creates a CSR.
3. CSR is submitted to the CA.
4. CA verifies domain ownership or the requested identity.
5. CA creates a certificate containing the identity and public key.
6. CA signs the certificate using its private signing key.
7. Applicant receives the signed certificate and required intermediate certificates.

### How does certificate signing work?

Conceptually:

```text
Certificate Data
      |
      v
CA Signature Algorithm
      |
      v
Digital Signature using CA Private Key
      |
      v
Signed X.509 Certificate
```

The client verifies the CA's signature using the issuer's public key.

### Self-signed vs CA-signed certificates

| Feature | Self-signed | CA-signed |
|---|---|---|
| Issuer | Same entity as subject | Certificate Authority |
| Trust | Must be explicitly trusted | Can chain to an already trusted CA |
| Common use | Development, private environments | Public websites and enterprise PKI |
| Browser trust | Not trusted by default | Trusted when chain and identity validate |

A self-signed certificate is not automatically insecure. It can be appropriate for controlled private systems if trust is distributed and managed securely.

---

## 9. Certificate Chain Validation

Certificate chain validation is the process of verifying whether a certificate can be traced back to a trusted root CA.

### Example

Suppose a browser receives a certificate for:

```text
api.example.com
```

The certificate chain is:

```text
api.example.com Certificate
          |
          v
Intermediate CA
          |
          v
Root CA
          |
          v
Client Trust Store
```

The browser verifies the chain before trusting the server identity.

### Validation steps

**Step 1: Validate the certificate signature**

Verify that the certificate was correctly signed by its issuer.

**Step 2: Validate the chain**

Check that each issuer certificate is valid and leads to a trusted root certificate.

**Step 3: Validate expiration**

Check that the current time falls within the certificate validity period.

**Step 4: Validate hostname**

Check that the requested hostname matches the certificate's SAN entries.

**Step 5: Validate certificate usage**

Check Key Usage and Extended Key Usage restrictions.

**Step 6: Check revocation status**

Use configured revocation mechanisms such as OCSP or CRLs, according to the client's security policy.

**Step 7: Apply trust policy**

Verify that algorithms, key sizes, and certificate constraints satisfy the client's security requirements.

### Common certificate validation failures

| Error | Possible Cause |
|---|---|
| `PKIX path building failed` | Missing intermediate or untrusted CA |
| Certificate expired | Certificate validity period ended |
| Hostname mismatch | SAN does not contain requested hostname |
| Unknown CA | Root CA not trusted by client |
| Certificate revoked | CA or policy indicates certificate is revoked |
| Invalid certificate usage | Extended Key Usage or Key Usage is unsuitable |

### Java certificate validation

Java uses the configured trust managers and trust store to validate certificate chains during TLS handshakes.

A Java application may fail with:

```text
javax.net.ssl.SSLHandshakeException:
PKIX path building failed
```

This often means the JVM cannot build a valid chain from the server certificate to a trusted root.

Possible causes:

- Missing intermediate certificate.
- Private CA not imported into the trust store.
- Incorrect certificate chain sent by the server.
- Expired or invalid certificate.
- Incorrect trust store configuration.

**Important:** Do not solve certificate errors by disabling certificate or hostname verification in production.

---

## 10. Certificate Expiration

Every X.509 certificate has a validity period.

It includes:

- Not Before: When the certificate becomes valid.
- Not After: When the certificate expires.

After expiration, clients should reject the certificate.

### Example

```text
Certificate:
    Subject: api.example.com

    Valid From:
        01-Jan-2026

    Valid Until:
        01-Jan-2027
```

After the expiration time, the certificate is no longer valid for normal authentication.

### What happens when a certificate expires?

Suppose an API Gateway uses an expired certificate.

The result may be:

```text
Client
  |
  v
API Gateway
  |
  v
Expired Certificate
  |
  v
TLS Validation Failure
  |
  v
Connection Rejected
```

Possible impact:

- Browser security warnings.
- REST API connection failures.
- Microservice communication failures.
- Payment or integration failures.
- Production outages.

### Certificate expiration monitoring

Monitor:

- Certificate expiration date.
- Certificate chain validity.
- Domain coverage.
- Renewal status.
- Deployment status.
- Certificate status on all instances.

Set alerts well before expiration, based on certificate lifetime and renewal lead time.

---

## 11. Certificate Revocation

Certificate revocation means invalidating a certificate before its normal expiration date.

A CA may revoke a certificate when:

- Its private key is compromised.
- The certificate was issued incorrectly.
- The domain or identity is no longer controlled by the owner.
- The certificate is no longer authorized.
- A policy violation requires revocation.

### Revocation workflow

```text
Certificate Issued
       |
       v
Security Incident / Revocation Request
       |
       v
CA Revokes Certificate
       |
       v
Revocation Status Published
       |
       +----------+
       |          |
       v          v
      CRL        OCSP
       |          |
       +----+-----+
            |
            v
     Client Checks Status
            |
            v
     Reject Revoked Certificate
```

### Expiration vs revocation

| Feature | Expiration | Revocation |
|---|---|---|
| Meaning | Certificate validity period ended | Certificate invalidated early |
| Trigger | Not After date reached | Security or administrative event |
| Initiated by | Defined validity period | CA or authorized process |
| Can happen before expiry | No | Yes |

**Interview point:** Expiration is time-based. Revocation is an explicit invalidation before the certificate's normal expiration.

---

## 12. CRL (Certificate Revocation List)

CRL is a digitally signed list published by a Certificate Authority containing certificates that have been revoked.

A client can download the CRL and check whether a certificate's serial number appears in it.

### CRL workflow

```text
Certificate Authority
        |
        v
Publishes CRL
        |
        v
Client Downloads CRL
        |
        v
Checks Certificate Serial Number
        |
        +--------+
        |        |
        v        v
   Not Listed  Listed
        |        |
        v        v
  Continue    Reject
  Validation  Certificate
```

### CRL advantages

- Can check multiple revoked certificates using one downloaded list.
- Can be cached and reused.
- Useful for environments that support centralized revocation distribution.

### CRL disadvantages

- Lists can become large.
- Revocation information may not be immediately available.
- Clients must periodically download updated lists.

---

## 13. OCSP (Online Certificate Status Protocol)

OCSP is a protocol used to check the revocation status of an individual certificate.

Instead of downloading an entire revocation list, the client queries an OCSP responder.

### OCSP workflow

```text
Client
  |
  | Certificate Status Request
  v
OCSP Responder
  |
  v
Certificate Authority Status Information
  |
  v
Response:
  - Good
  - Revoked
  - Unknown
  |
  v
Client Applies Trust Policy
```

### OCSP responses

| Response | Meaning |
|---|---|
| Good | Responder reports no revocation |
| Revoked | Certificate has been revoked |
| Unknown | Responder cannot determine status |

A `Good` response is not, by itself, proof that every other certificate validation check has passed.

### CRL vs OCSP

| Feature | CRL | OCSP |
|---|---|---|
| Full form | Certificate Revocation List | Online Certificate Status Protocol |
| Method | Download revocation list | Query certificate status |
| Data | Multiple revoked certificates | Usually one certificate per request |
| Network usage | Periodic list download | Status request/response |
| Caching | Common | Supported |
| Freshness | Depends on CRL update interval | Depends on response freshness |

### OCSP stapling

OCSP stapling allows a TLS server to periodically obtain a signed OCSP response and send it to the client during the TLS handshake.

Advantages:

- Reduces separate client requests to OCSP responders.
- Improves privacy by reducing direct client status queries.
- Can improve performance.

### Important security consideration

Clients and systems differ in how they handle unavailable revocation services. Some fail open, while others fail closed. This behavior should be understood and configured according to the application's security requirements.

---

## 14. Mutual TLS (mTLS)

Mutual TLS is a TLS configuration in which both the client and server authenticate each other using certificates.

In normal HTTPS, the client verifies the server certificate.

In mTLS, the server also requests and validates the client's certificate.

### Normal TLS vs mTLS

**Normal TLS**

```text
Client                         Server
  |                               |
  |--------- ClientHello -------->|
  |                               |
  |<------ Server Certificate ----|
  |                               |
  | Validate Server Identity      |
  |                               |
  |==== Encrypted Communication ==|
```

**Mutual TLS**

```text
Client                         Server
  |                               |
  |--------- ClientHello -------->|
  |                               |
  |<------ Server Certificate ----|
  |                               |
  | Validate Server Identity      |
  |                               |
  |<------ CertificateRequest ----|
  |                               |
  |------ Client Certificate ---->|
  |                               |
  |------ CertificateVerify ----->|
  |                               |
  |<------ Server Validation -----|
  |                               |
  |==== Encrypted Communication ==|
```

The server validates the client's certificate chain, identity, validity, and permitted usage according to its trust policy.

### Why mTLS is required

Consider an enterprise architecture with multiple Spring Boot microservices.

```text
                API Gateway
                     |
                     | mTLS
                     v
             Authentication Service
                     |
                     | mTLS
                     v
             Governance Service
                     |
                     | mTLS
                     v
              Compliance Service
                     |
                     | mTLS
                     v
                 Database API
```

With mTLS:

- Services authenticate each other.
- Only trusted certificates are accepted.
- Communication is encrypted.
- Unauthorized services cannot simply connect using an arbitrary client identity.

### mTLS use cases

- Microservice-to-microservice communication.
- Kubernetes service meshes.
- Banking and financial integrations.
- Enterprise APIs.
- Device authentication.
- Zero-trust architectures.

### Advantages

- Strong service identity verification.
- Reduces dependence on network location.
- Supports secure machine-to-machine communication.
- Helps enforce zero-trust security principles.

### Challenges

- Certificate provisioning.
- Certificate rotation.
- Expiration monitoring.
- Revocation handling.
- Trust store maintenance.
- Identity mapping and authorization.

**Important:** mTLS authenticates the client certificate, but application-level authorization is still required. A valid certificate does not automatically mean that the service can access every API.

---

## 15. Java KeyStore

A Java KeyStore is a Java-managed repository for cryptographic keys and certificates.

It can contain:

- Private keys.
- Corresponding certificate chains.
- Trusted certificates.

Java applications use keystores for TLS configuration, signing, encryption, and authentication.

### Common KeyStore entry types

| Entry Type | Description |
|---|---|
| PrivateKeyEntry | Private key and associated certificate chain |
| TrustedCertificateEntry | Trusted public certificate |
| SecretKeyEntry | Symmetric secret key |

### Create a Java KeyStore

Example using `keytool`:

```bash
keytool -genkeypair \
  -alias server \
  -keyalg RSA \
  -keysize 2048 \
  -keystore server.p12 \
  -storetype PKCS12
```

This creates a key pair and stores the private key and self-signed certificate in a PKCS12 keystore.

### View KeyStore contents

```bash
keytool -list -v \
  -keystore server.p12 \
  -storetype PKCS12
```

### Import a certificate

```bash
keytool -importcert \
  -alias example-ca \
  -file ca.crt \
  -keystore truststore.p12 \
  -storetype PKCS12
```

### Export a certificate

```bash
keytool -exportcert \
  -alias server \
  -keystore server.p12 \
  -storetype PKCS12 \
  -file server.crt
```

### Important point

A keystore can contain private keys, while a trust store typically contains trusted certificates.

The distinction is based on purpose, not necessarily on a different file format.

---

## 16. TrustStore

A TrustStore is a repository of trusted certificates used by an application to validate the identity of another party.

For example, when a Spring Boot service connects to an HTTPS endpoint, it validates the server certificate against trusted CA certificates.

### KeyStore vs TrustStore

| Feature | KeyStore | TrustStore |
|---|---|---|
| Purpose | Holds the application's identity credentials and keys | Holds certificates trusted by the application |
| Private key | Can contain private keys | Normally contains trusted public certificates |
| Certificate chain | Can contain the application's identity chain | Contains trusted certificates |
| Used for | Proving identity | Verifying peer identity |
| mTLS | Supplies client identity | Validates server identity |

### Example

Suppose Service A calls Service B using mTLS.

Service A needs:

- KeyStore: Service A's private key and certificate chain.
- TrustStore: Certificates or CA certificates used to trust Service B.

Service B needs:

- KeyStore: Service B's private key and certificate chain.
- TrustStore: Certificates or CA certificates used to trust Service A.

### Configure Java JVM properties

```bash
java \
  -Djavax.net.ssl.keyStore=/etc/security/client-keystore.p12 \
  -Djavax.net.ssl.keyStorePassword=changeit \
  -Djavax.net.ssl.keyStoreType=PKCS12 \
  -Djavax.net.ssl.trustStore=/etc/security/truststore.p12 \
  -Djavax.net.ssl.trustStorePassword=changeit \
  -Djavax.net.ssl.trustStoreType=PKCS12 \
  -jar application.jar
```

Do not put production passwords directly in command lines or shell history. Use a secure secret-delivery mechanism.

---

## 17. PEM, CRT, CER, P12 and JKS Formats

Certificates and keys can be stored in different file formats.

Understanding the difference is important when configuring Java applications, Nginx, Kubernetes, AWS, and external integrations.

### Common formats

| Format | Description | Typical Content |
|---|---|---|
| PEM | Base64-encoded text format with header/footer markers | Certificates, public keys, private keys, CSRs |
| CRT | Common certificate file extension | Usually a certificate |
| CER | Common certificate file extension | Usually a certificate |
| P12 / PFX | PKCS#12 binary container | Private key, certificate, certificate chain |
| JKS | Java KeyStore format | Java keys and certificates |

### PEM example

```text
-----BEGIN CERTIFICATE-----
MIID...
...
-----END CERTIFICATE-----
```

Private key:

```text
-----BEGIN PRIVATE KEY-----
MIIE...
...
-----END PRIVATE KEY-----
```

The actual PEM label may vary depending on the key encoding.

### CRT and CER

CRT and CER are extensions commonly used for certificate files.

They do not reliably identify the internal encoding.

A certificate may be stored in:

- PEM encoding.
- DER binary encoding.

Inspect the file rather than relying only on its extension.

### P12 / PFX

PKCS#12 is a binary container format.

It can store:

- Private keys.
- Certificates.
- Certificate chains.

It is commonly used when transferring certificate identities between systems.

### JKS

JKS is a Java-specific keystore format.

It is commonly encountered in older Java deployments.

Modern Java supports PKCS12 as a standard keystore format, and PKCS12 is generally a good default for new deployments.

### Format conversion examples

Convert PEM certificate and private key into PKCS12:

```bash
openssl pkcs12 -export \
  -in server.crt \
  -inkey server.key \
  -certfile intermediate.crt \
  -out server.p12 \
  -name server
```

Convert PKCS12 into PEM certificate and private key:

```bash
openssl pkcs12 \
  -in server.p12 \
  -out server.pem \
  -nodes
```

The `-nodes` option exports the private key without encryption in older OpenSSL usage. Treat the output as highly sensitive and avoid this option unless necessary.

Convert JKS to PKCS12:

```bash
keytool -importkeystore \
  -srckeystore server.jks \
  -srcstoretype JKS \
  -destkeystore server.p12 \
  -deststoretype PKCS12
```

Convert PKCS12 to JKS:

```bash
keytool -importkeystore \
  -srckeystore server.p12 \
  -srcstoretype PKCS12 \
  -destkeystore server.jks \
  -deststoretype JKS
```

### Important distinction

PEM is an encoding format. PKCS12 and JKS are keystore/container formats.

A `.crt` or `.cer` file is generally a certificate file, not necessarily a complete keystore containing a private key.

---

## 18. Configure TLS in Spring Boot

Spring Boot supports HTTPS through embedded web servers such as Tomcat.

A typical application can load its server certificate and private key from a PKCS12 keystore.

### Generate a development certificate

```bash
keytool -genkeypair \
  -alias springboot \
  -keyalg RSA \
  -keysize 2048 \
  -storetype PKCS12 \
  -keystore server.p12 \
  -validity 365
```

For a production certificate, use a trusted CA and ensure the SAN contains the application's actual hostname.

### application.yml

```yaml
server:
  port: 8443
  ssl:
    enabled: true
    key-store: file:/etc/security/server.p12
    key-store-password: ${KEYSTORE_PASSWORD}
    key-store-type: PKCS12
    key-alias: springboot
```

### Explanation

| Property | Meaning |
|---|---|
| `server.port` | HTTPS server port |
| `server.ssl.enabled` | Enables TLS |
| `key-store` | Location of keystore |
| `key-store-password` | Keystore password |
| `key-store-type` | Keystore format |
| `key-alias` | Entry used by the server |

The application can now accept HTTPS connections on port `8443`, assuming the certificate and network configuration are valid.

### Configure mTLS in Spring Boot

Example:

```yaml
server:
  port: 8443
  ssl:
    enabled: true
    key-store: file:/etc/security/server.p12
    key-store-password: ${KEYSTORE_PASSWORD}
    key-store-type: PKCS12
    trust-store: file:/etc/security/truststore.p12
    trust-store-password: ${TRUSTSTORE_PASSWORD}
    trust-store-type: PKCS12
    client-auth: need
```

### Client authentication modes

| Value | Meaning |
|---|---|
| `none` | Client certificate is not requested |
| `want` | Client certificate is requested but not mandatory |
| `need` | Client certificate is required |

For mandatory mTLS, use `need`.

The trust store must contain the appropriate CA certificates for validating client certificates.

### Important production considerations

- Keep keystore and trust store outside the source repository.
- Inject passwords through a secure secrets-management system.
- Restrict file permissions.
- Use valid certificate chains.
- Enable supported TLS versions and cipher suites.
- Configure hostname verification for outbound connections.
- Plan certificate renewal and application reload/restart behavior.
- Test mTLS identity mapping and authorization separately.

---

## 19. Certificate Renewal Automation

Certificate renewal automation is the process of renewing and deploying certificates before they expire, without relying on manual intervention.

It is important in large-scale enterprise systems because certificates may be used by:

- API Gateways.
- Load balancers.
- Kubernetes ingress controllers.
- Spring Boot services.
- Service meshes.
- Databases.
- External integrations.

### Why automation is required

Suppose an enterprise application has 100 microservice instances.

Each instance uses a certificate.

If certificates are renewed manually, there is a high risk of:

- Missing expiration dates.
- Incorrect certificate deployment.
- Service downtime.
- Inconsistent certificates across instances.
- Production incidents.

Automation reduces these risks.

### Certificate renewal workflow

```text
Certificate Monitoring
         |
         v
Expiration Threshold Reached
         |
         v
Generate / Reuse Private Key
         |
         v
Generate CSR
         |
         v
Submit to CA
         |
         v
CA Issues New Certificate
         |
         v
Validate Certificate and Chain
         |
         v
Deploy New Certificate
         |
         v
Reload / Restart Services if Needed
         |
         v
Verify TLS Connectivity
         |
         v
Retire Old Certificate Safely
```

### Common certificate automation tools

| Tool | Purpose |
|---|---|
| Certbot | Automates Let's Encrypt certificate issuance and renewal |
| ACME | Protocol for automated certificate management |
| cert-manager | Automates certificate lifecycle in Kubernetes |
| HashiCorp Vault PKI | Internal certificate issuance and management |
| AWS Certificate Manager (ACM) | Manages supported AWS certificates |
| Venafi | Enterprise certificate lifecycle management |

### Let's Encrypt with Certbot

Check certificate status:

```bash
sudo certbot certificates
```

Test renewal:

```bash
sudo certbot renew --dry-run
```

Run renewal:

```bash
sudo certbot renew
```

Certbot can use a timer or scheduled task to check and renew certificates when necessary.

### Kubernetes cert-manager

In Kubernetes, cert-manager automates certificate issuance and renewal.

Example resource:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-certificate
  namespace: production
spec:
  secretName: api-tls
  issuerRef:
    name: letsencrypt-production
    kind: ClusterIssuer
  dnsNames:
    - api.example.com
```

The `ClusterIssuer` must be configured separately.

cert-manager obtains the certificate and stores it in the referenced Kubernetes Secret.

Ingress controllers can use that Secret for HTTPS termination.

### Production renewal best practices

1. Monitor all certificates centrally.
2. Alert well before expiration.
3. Automate renewal wherever possible.
4. Validate the new certificate before deployment.
5. Deploy to all required instances.
6. Reload services safely.
7. Verify the certificate actually served by each endpoint.
8. Maintain rollback capability.
9. Protect private keys and renewal credentials.
10. Monitor failed renewals and issuance rate limits.

**Important:** Renewing a certificate at the CA is not enough. The new certificate must also be deployed to the correct service, proxy, gateway, or load balancer.

---

## 20. Troubleshooting TLS Issues in Java Microservices

TLS issues are common in enterprise Spring Boot systems.

### Common errors

| Error | Likely Cause | Investigation |
|---|---|---|
| `SSLHandshakeException` | TLS negotiation or authentication failure | Check server/client logs and TLS configuration |
| `PKIX path building failed` | Untrusted or incomplete certificate chain | Inspect trust store and intermediate certificates |
| `No subject alternative DNS name matching` | Hostname mismatch | Check certificate SAN |
| `CertificateExpiredException` | Expired certificate | Check certificate validity |
| `bad_certificate` | Invalid client certificate or certificate rejected by peer | Check mTLS configuration and certificate chain |
| `handshake_failure` | No compatible TLS parameters or authentication failure | Check protocol, cipher suites, and certificates |
| `unknown_ca` | Peer does not trust the issuing CA | Check trust store and certificate chain |

### OpenSSL troubleshooting commands

Check the certificate:

```bash
openssl x509 -in server.crt -text -noout
```

Check expiration:

```bash
openssl x509 -in server.crt -noout -dates
```

Check SAN:

```bash
openssl x509 -in server.crt -noout -ext subjectAltName
```

Check a server's TLS certificate:

```bash
openssl s_client \
  -connect api.example.com:443 \
  -servername api.example.com \
  -showcerts
```

The `-servername` option sends the Server Name Indication (SNI), which is important when multiple HTTPS domains share one IP address.

Test a certificate chain:

```bash
openssl verify \
  -CAfile root-ca.crt \
  -untrusted intermediate-ca.crt \
  server.crt
```

### Java TLS debugging

Run a Java application with:

```bash
java -Djavax.net.debug=ssl,handshake \
  -jar application.jar
```

This provides detailed TLS handshake information.

Use it carefully in production because the output can be verbose and may expose operational details. Restrict access to diagnostic logs.

### Production incident example

**Problem:** A Spring Boot Governance Service cannot call an internal Compliance Service.

Error:

```text
javax.net.ssl.SSLHandshakeException:
PKIX path building failed
```

**Investigation:**

1. Verify the target service certificate.
2. Check the certificate expiration date.
3. Inspect the certificate chain sent by the server.
4. Verify that the intermediate CA is available.
5. Inspect the calling service's trust store.
6. Confirm that the correct trust store is loaded by the JVM.

**Root cause:** The internal CA certificate was missing from the trust store used by the calling service.

**Solution:**

1. Obtain the correct CA certificate through a trusted channel.
2. Verify its authenticity.
3. Import it into the appropriate trust store.
4. Deploy the updated trust store securely.
5. Restart or reload the application if required.
6. Verify the TLS handshake and service connectivity.

**Result:** The Governance Service can establish a trusted TLS connection with the Compliance Service.

---

## 21. Interview Questions and Answers

### Q1. What is TLS?

TLS is a cryptographic protocol that secures communication over a network. It provides confidentiality, integrity, and authentication.

### Q2. What is the difference between SSL and TLS?

TLS is the successor to SSL. SSL versions are obsolete and insecure. Modern HTTPS applications use TLS 1.2 or TLS 1.3.

### Q3. Explain the TLS handshake.

The client sends ClientHello, and the server responds with ServerHello and its certificate. The parties establish shared session keys, authenticate the server, verify handshake integrity, and then exchange encrypted application data.

### Q4. Does the server's private key encrypt all HTTPS traffic?

No. Modern TLS normally uses ephemeral key exchange to establish symmetric session keys. The certificate's private key is used for authentication, such as signing handshake information.

### Q5. What is a Certificate Authority?

A CA is a trusted organization that verifies identities and digitally signs certificates.

### Q6. What is the difference between a root and intermediate CA?

A root CA is a trust anchor. An intermediate CA is signed by a trusted CA and issues certificates to end entities. Intermediate CAs reduce direct use of the root private key.

### Q7. What is an X.509 certificate?

X.509 is a standard structure for digital certificates. It contains identity information, public key information, validity dates, certificate extensions, issuer information, and a digital signature.

### Q8. What is PKI?

PKI is the infrastructure of CAs, certificates, policies, repositories, and revocation mechanisms used to manage public-key trust.

### Q9. What is a CSR?

A Certificate Signing Request contains an applicant's identity information and public key. It is signed using the corresponding private key and submitted to a CA for certificate issuance.

### Q10. Does a CSR contain a private key?

No. It contains the public key and a proof-of-possession signature created using the private key.

### Q11. What is certificate chain validation?

It is the process of verifying certificate signatures and building a valid trust path from the server certificate to a trusted root CA, while checking validity, identity, usage, and applicable revocation policy.

### Q12. What is the difference between certificate expiration and revocation?

Expiration happens when the certificate's validity period ends. Revocation is an explicit invalidation before that date.

### Q13. What is CRL?

CRL is a signed list of revoked certificates published by a CA. Clients can check whether a certificate serial number appears in the list.

### Q14. What is OCSP?

OCSP is a protocol used to check the revocation status of an individual certificate through an OCSP responder.

### Q15. What is OCSP stapling?

The TLS server obtains a signed OCSP response and provides it to clients during the TLS handshake, reducing separate client queries to the OCSP responder.

### Q16. What is mutual TLS?

mTLS is a TLS configuration where both the client and server authenticate each other using certificates.

### Q17. What is the difference between KeyStore and TrustStore?

A KeyStore holds the application's private key and certificate chain when the application needs to prove its identity. A TrustStore holds certificates used to verify peer identities.

### Q18. What is the difference between JKS and PKCS12?

JKS is a Java-specific keystore format. PKCS12 is a standardized binary container format supported by Java and many other platforms. PKCS12 is generally preferred for new Java deployments.

### Q19. What is the difference between PEM and P12?

PEM is a Base64-encoded text representation of certificate or key material. P12 is a binary PKCS#12 container that can store private keys and certificates together.

### Q20. How do you resolve `PKIX path building failed`?

I inspect the server certificate chain, identify missing or untrusted CA certificates, verify the trust store used by the JVM, import the correct CA certificate through a trusted process, and retest the connection.

### Q21. How do you configure HTTPS in Spring Boot?

I configure the server's PKCS12 keystore, certificate, private key, and password using Spring Boot's `server.ssl` properties.

### Q22. How do you implement mTLS in Spring Boot?

I configure a server keystore containing the server identity and a trust store containing trusted client CA certificates. I set client authentication to `need` and implement authorization based on the authenticated client identity.

### Q23. How do you automate certificate renewal?

I use tools such as cert-manager, Certbot, ACM, or an enterprise certificate-management platform. I automate issuance, deployment, service reload, monitoring, and post-renewal verification.

### Q24. What is SNI?

Server Name Indication is a TLS extension through which the client specifies the hostname it wants to connect to. It allows a server to select the appropriate certificate when hosting multiple domains on one IP address.

### Q25. Why is hostname verification important?

It ensures that the certificate presented by the server is valid for the hostname the client intended to contact. Without it, a client could trust a certificate issued to a different server.

---

## 22. Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| SSL | Obsolete predecessor to TLS |
| TLS | Secures network communication |
| TLS handshake | Negotiates parameters, authenticates peers, establishes session keys |
| CA | Issues and signs certificates |
| Root CA | Trust anchor |
| Intermediate CA | Issues certificates under a trusted CA |
| X.509 | Digital certificate standard |
| PKI | Complete certificate trust infrastructure |
| CSR | Certificate Signing Request |
| Certificate signing | CA signs certificate using its private key |
| Chain validation | Builds a trusted path to a root CA |
| Expiration | Certificate validity period ends |
| Revocation | Certificate invalidated before expiration |
| CRL | List of revoked certificates |
| OCSP | Online certificate status check |
| mTLS | Both client and server authenticate using certificates |
| KeyStore | Holds application identity keys and certificates |
| TrustStore | Holds trusted certificates |
| PEM | Text-based encoding |
| CRT/CER | Common certificate file extensions |
| P12/PFX | PKCS#12 binary container |
| JKS | Java KeyStore format |
| SNI | Client indicates target hostname |
| Renewal automation | Automates certificate issuance, deployment, and verification |

---

## 23. SDE-2 Interview Preparation Checklist

You should be able to explain and demonstrate:

- [ ] SSL vs TLS and why SSL is obsolete.
- [ ] TLS 1.2 vs TLS 1.3.
- [ ] TLS handshake step by step.
- [ ] How TLS establishes symmetric session keys.
- [ ] What forward secrecy means.
- [ ] Certificate Authority and certificate hierarchy.
- [ ] Root CA vs intermediate CA.
- [ ] X.509 certificate fields and SAN.
- [ ] PKI architecture and responsibilities.
- [ ] How to generate a private key and CSR using OpenSSL.
- [ ] How a CA signs a certificate.
- [ ] Certificate chain validation.
- [ ] Certificate expiration and revocation.
- [ ] CRL vs OCSP vs OCSP stapling.
- [ ] Normal TLS vs mutual TLS.
- [ ] Java KeyStore vs TrustStore.
- [ ] PEM vs CRT vs CER vs P12 vs JKS.
- [ ] How to configure HTTPS in Spring Boot.
- [ ] How to configure mandatory mTLS in Spring Boot.
- [ ] How to troubleshoot `PKIX path building failed`.
- [ ] How to inspect certificates using OpenSSL and keytool.
- [ ] How to automate certificate renewal using cert-manager or Certbot.
- [ ] How to manage certificate rotation across multiple microservices.

**SDE-2 expectation:** Be ready to explain a real production scenario where one Spring Boot microservice fails to communicate with another because of an expired certificate, an incomplete certificate chain, a hostname mismatch, or a missing trust-store entry. Explain how you would investigate, fix, deploy, and prevent the issue.

# 7.4 Application Security

Application security focuses on protecting applications, APIs, databases, user sessions, and sensitive information from unauthorized access, data theft, manipulation, and abuse.

For Java Full Stack and Spring Boot applications, security must be implemented across multiple layers:

- Frontend: input validation, output handling, secure token usage.
- Backend: authentication, authorization, validation, rate limiting, and secure API design.
- Database: parameterized queries, least-privilege access, and encryption.
- Infrastructure: HTTPS, secrets management, network restrictions, and monitoring.

---

## 1. SQL Injection (SQLi)

### What is SQL Injection?

SQL Injection is a security vulnerability in which an attacker inserts malicious SQL statements into application inputs to manipulate database queries.

It usually happens when an application builds SQL queries by concatenating user-provided values.

### Vulnerable Example

Suppose an application has a login API:

```java
String username = request.getUsername();
String password = request.getPassword();

String sql = "SELECT * FROM users WHERE username = '"
        + username + "' AND password = '" + password + "'";

Statement statement = connection.createStatement();
ResultSet result = statement.executeQuery(sql);
```

The application directly combines user input with SQL.

An attacker may enter specially crafted input to change the meaning of the query and bypass the intended login condition.

### Types of SQL Injection

1. **In-band SQL Injection:** The attacker uses the same communication channel to submit input and observe database results.
2. **Error-based SQL Injection:** The attacker uses database error messages to learn information about the database.
3. **Blind SQL Injection:** The attacker infers information from application behavior rather than receiving database results directly.
4. **Time-based SQL Injection:** The attacker infers information from differences in response time.
5. **Union-based SQL Injection:** The attacker attempts to combine results from multiple queries.

### How to Prevent SQL Injection

#### 1. Use Prepared Statements

Prepared statements separate SQL structure from user-provided values.

```java
String sql = """
    SELECT * FROM users
    WHERE username = ? AND password_hash = ?
    """;

PreparedStatement statement = connection.prepareStatement(sql);

statement.setString(1, username);
statement.setString(2, passwordHash);

ResultSet result = statement.executeQuery();
```

The database treats the supplied values as data instead of executable SQL syntax.

#### 2. Use Spring Data JPA Parameters

```java
public interface UserRepository extends JpaRepository<User, Long> {

    @Query("""
        SELECT u FROM User u
        WHERE u.username = :username
        """)
    Optional<User> findByUsername(
        @Param("username") String username
    );
}
```

#### 3. Avoid Dynamic SQL Concatenation

Do not directly concatenate user input into SQL queries.

If dynamic sorting or column selection is required, use an allowlist of permitted column names and sort directions. SQL parameters generally cannot represent table names or column names.

#### 4. Apply Least Privilege

The application database account should have only the permissions it needs.

For example, a reporting service should not have permission to modify or delete production records.

### Important Interview Point

Prepared statements prevent SQL injection by separating SQL code from data. Input validation is useful, but it is not a replacement for parameterized queries.

---

## 2. Cross-Site Scripting (XSS)

### What is XSS?

Cross-Site Scripting is a vulnerability in which an attacker causes malicious JavaScript or other executable browser content to run in another user's browser.

It commonly occurs when applications display untrusted input without appropriate output encoding or sanitization.

### Example Scenario

Imagine an application allows users to add comments.

A user submits content containing executable HTML or JavaScript. If the application renders that content as trusted HTML, another user's browser may execute it.

Potential consequences:

- Unauthorized actions performed through the victim's browser.
- Access to information exposed to JavaScript.
- Phishing or malicious page content.
- Theft of accessible session information when cookies are not properly protected.

### Types of XSS

#### 1. Stored XSS

Malicious content is stored in the database and executed whenever another user views the affected page.

Example: An application stores an unsafe comment and displays it to every visitor.

#### 2. Reflected XSS

Malicious input is included in a server response, often through a URL parameter or form submission.

Example: A search page displays an unencoded search term in its response.

#### 3. DOM-Based XSS

The vulnerability occurs in client-side JavaScript when untrusted data is inserted into the DOM using unsafe APIs.

### How to Prevent XSS

#### 1. Use Context-Aware Output Encoding

Encode untrusted data according to where it is rendered:

- HTML text context.
- HTML attribute context.
- JavaScript context.
- URL context.
- CSS context.

Encoding rules differ by context.

#### 2. Use React Safely

React escapes values rendered through normal JSX expressions.

```jsx
function UserComment({ comment }) {
    return <div>{comment}</div>;
}
```

Avoid inserting untrusted HTML directly:

```jsx
<div dangerouslySetInnerHTML={{ __html: comment }} />
```

If HTML rendering is genuinely required, use a well-maintained HTML sanitizer with an appropriate allowlist.

#### 3. Sanitize Rich HTML

When users must submit formatted HTML, sanitize it before rendering.

Sanitization removes or restricts dangerous elements and attributes.

#### 4. Implement Content Security Policy

CSP can restrict which scripts and other resources the browser is allowed to load or execute.

It is an additional defense, not a replacement for output encoding.

#### 5. Use Secure Cookies

The `HttpOnly` cookie attribute prevents JavaScript from reading the cookie through browser APIs.

It does not prevent every type of XSS or stop malicious scripts from performing actions through the victim's browser.

### Important Interview Point

React automatically escapes values rendered in JSX, but unsafe HTML insertion, unsafe DOM manipulation, and vulnerable third-party libraries can still introduce XSS.

---

## 3. Cross-Site Request Forgery (CSRF)

### What is CSRF?

Cross-Site Request Forgery is an attack in which an attacker tricks an authenticated user's browser into sending an unwanted request to an application.

It is especially relevant when applications use automatically attached authentication cookies.

### Example Scenario

Suppose a user is logged into a banking application.

The browser stores an authentication cookie.

The user visits another malicious website. That website causes the browser to send a request to the banking application.

If the browser automatically attaches the authentication cookie and the application does not verify the request's legitimacy, the action may be processed using the victim's authenticated session.

### How CSRF Works

1. The user logs into a trusted application.
2. The application creates an authenticated session.
3. The browser stores the session cookie.
4. The user visits an attacker-controlled website.
5. That website attempts to trigger a request to the trusted application.
6. The browser may automatically attach the session cookie.
7. If the application lacks suitable CSRF defenses, it may accept the request.

### CSRF Prevention Techniques

#### 1. CSRF Token

The server generates a random, unpredictable token associated with the user's session or request context.

The client sends the token with state-changing requests.

The server validates it before processing the request.

#### 2. SameSite Cookies

The `SameSite` cookie attribute controls when browsers attach cookies to cross-site requests.

Common values:

| Value | Behavior |
|---|---|
| Strict | Cookie is generally withheld from cross-site requests. |
| Lax | Cookie is withheld from most cross-site subrequests but may be sent for certain top-level navigations. |
| None | Cookie can be sent in cross-site contexts; requires `Secure`. |

#### 3. Validate Origin and Referer

For sensitive state-changing requests, applications can validate the `Origin` header and, where appropriate, the `Referer` header.

These checks supplement CSRF tokens and other controls.

#### 4. Avoid State-Changing GET Requests

GET requests should not perform operations such as:

- Transferring money.
- Deleting records.
- Updating user permissions.
- Changing account settings.

Use appropriate state-changing HTTP methods and enforce CSRF protections.

### Spring Security Example

Spring Security enables CSRF protection by default for typical servlet-based configurations.

A simplified configuration might be:

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http)
        throws Exception {

    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated()
        )
        .csrf(Customizer.withDefaults());

    return http.build();
}
```

Do not disable CSRF protection simply because the application uses REST APIs.

Whether CSRF protection is required depends on the authentication mechanism and whether browsers automatically attach credentials. Cookie-based authentication generally requires CSRF protection. A stateless API using an explicitly supplied bearer token that is not automatically attached by the browser has a different CSRF risk profile.

### Important Interview Point

CSRF exploits the browser's automatic inclusion of authentication credentials. XSS executes malicious code in the context of the trusted application. They are different vulnerabilities.

---

## 4. Server-Side Request Forgery (SSRF)

### What is SSRF?

Server-Side Request Forgery is a vulnerability in which an attacker tricks a server into making HTTP or network requests to unintended destinations.

The application becomes a proxy that can access resources the attacker cannot access directly.

### Example Scenario

Suppose an application provides an API to fetch an image from a URL.

```java
@GetMapping("/fetch-image")
public byte[] fetchImage(@RequestParam String url) {

    return restTemplate.getForObject(url, byte[].class);
}
```

If the application accepts arbitrary URLs, an attacker may attempt to make the server access:

- Internal services.
- Cloud metadata endpoints.
- Private network resources.
- Administrative interfaces.
- Services not exposed to the public internet.

### Why SSRF Is Dangerous

The application server may have network access and permissions that external users do not have.

An attacker can potentially abuse that access to discover internal services or retrieve sensitive information.

### SSRF Prevention

#### 1. Use URL Allowlisting

Allow only trusted domains and protocols.

For example:

```java
private static final Set<String> ALLOWED_HOSTS =
        Set.of(
            "images.example.com",
            "cdn.example.com"
        );
```

Validate the parsed hostname against the allowlist before making a request.

#### 2. Restrict Protocols

Allow only the required protocols, normally HTTPS.

Reject unexpected schemes and malformed URLs.

#### 3. Block Private and Internal IP Ranges

Prevent access to:

- Loopback addresses.
- Private IPv4 ranges.
- IPv6 local addresses.
- Link-local addresses.
- Cloud metadata endpoints.

Validation must account for DNS resolution, redirects, IPv4/IPv6 representations, and DNS rebinding.

#### 4. Disable Unnecessary Redirects

A permitted URL might redirect to a restricted internal destination.

Validate every redirect destination or disable redirects when they are unnecessary.

#### 5. Apply Network-Level Restrictions

Use firewalls, network policies, egress proxies, and service isolation to restrict which destinations the application can reach.

#### 6. Set Timeouts and Response Limits

Set connection and read timeouts, and limit response sizes to reduce resource exhaustion.

### Important Interview Point

SSRF is not simply an input-validation problem. It requires application-level URL validation and network-level egress restrictions.

---

## 5. Insecure Direct Object Reference (IDOR)

### What is IDOR?

IDOR is an authorization vulnerability in which an application allows users to access or modify objects belonging to other users by manipulating an object identifier.

It is commonly associated with Broken Object Level Authorization (BOLA) in APIs.

### Example Scenario

Consider an API:

```http
GET /api/accounts/1001
```

The logged-in user owns account `1001`.

The user changes the identifier:

```http
GET /api/accounts/1002
```

If the backend only checks whether the user is authenticated and does not verify account ownership, the user may access another person's account.

### Vulnerable Java Example

```java
@GetMapping("/accounts/{id}")
public Account getAccount(@PathVariable Long id) {

    return accountRepository.findById(id)
        .orElseThrow(() -> new RuntimeException("Not found"));
}
```

This method retrieves an account based on the supplied ID without checking ownership.

### Secure Implementation

```java
@GetMapping("/accounts/{id}")
public Account getAccount(
        @PathVariable Long id,
        Authentication authentication) {

    String username = authentication.getName();

    return accountRepository
        .findByIdAndOwnerUsername(id, username)
        .orElseThrow(() -> new ResponseStatusException(
            HttpStatus.NOT_FOUND
        ));
}
```

Repository:

```java
Optional<Account> findByIdAndOwnerUsername(
    Long id,
    String username
);
```

The query ensures that the requested account belongs to the authenticated user.

### IDOR Prevention

1. Authenticate every protected request.
2. Check object-level authorization.
3. Verify ownership or the user's permitted relationship with the resource.
4. Enforce authorization in the backend, not only in the frontend.
5. Apply authorization checks to read, update, and delete operations.
6. Avoid relying on unpredictable IDs as the primary security mechanism.
7. Test access using multiple user accounts.

### Important Interview Point

Authentication answers: "Who are you?"

Authorization answers: "Are you allowed to access this specific resource?"

IDOR occurs when the application fails to enforce the second check.

---

## 6. Broken Authentication

### What is Broken Authentication?

Broken authentication refers to weaknesses in login, identity verification, credential handling, token validation, and account recovery that allow attackers to impersonate legitimate users.

It can result in account takeover or unauthorized access.

### Common Authentication Vulnerabilities

- Weak passwords.
- No protection against brute-force login attempts.
- Weak password reset mechanisms.
- Improper JWT validation.
- Long-lived access tokens.
- Predictable session identifiers.
- Missing MFA for sensitive accounts.
- Insecure password storage.
- Account enumeration.
- Improper logout and token invalidation.

### Secure Password Storage

Never store passwords in plain text.

Use a password-hashing algorithm designed for password storage:

- Argon2id.
- bcrypt.
- scrypt.
- PBKDF2.

Example using Spring Security:

```java
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Registration:

```java
String encodedPassword =
        passwordEncoder.encode(request.getPassword());

user.setPassword(encodedPassword);
userRepository.save(user);
```

Login:

```java
boolean valid = passwordEncoder.matches(
    request.getPassword(),
    user.getPassword()
);
```

Do not decrypt stored passwords because properly hashed passwords are not designed to be decrypted.

### JWT Authentication Security

A secure JWT implementation should validate:

- Signature.
- Allowed signing algorithm.
- Expiration (`exp`).
- Issuer (`iss`).
- Audience (`aud`), when applicable.
- Not-before (`nbf`), when used.
- Required claims and authorization rules.

Never trust a JWT merely because it can be decoded.

A JWT payload is typically readable by anyone possessing the token. Signing provides integrity and authenticity, not confidentiality.

### Additional Authentication Protections

1. Multi-factor authentication.
2. Login rate limiting.
3. Account lockout or progressive delays with abuse-resistant design.
4. Secure password reset flows.
5. Short-lived access tokens.
6. Refresh-token rotation and reuse detection.
7. Secure credential storage.
8. Generic login error messages to reduce account enumeration.

### Important Interview Point

Authentication is not only about verifying username and password. It also includes secure credential storage, token validation, session lifecycle, recovery, and abuse prevention.

---

## 7. Session Management

### What is Session Management?

Session management maintains a user's authenticated state across multiple HTTP requests.

HTTP is stateless, so applications need a mechanism to associate requests with an authenticated user.

Common approaches include:

1. Server-side sessions.
2. Cookie-based sessions.
3. Token-based authentication, such as JWT.

### Server-Side Session Flow

1. User submits login credentials.
2. Server validates the credentials.
3. Server creates a session.
4. Server generates a session identifier.
5. Browser stores the identifier in a cookie.
6. Browser sends the cookie with subsequent requests.
7. Server looks up the session and identifies the user.

Example:

```http
Set-Cookie: JSESSIONID=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

The session data is generally maintained on the server, while the browser stores the session identifier.

### Session Security Risks

- Session hijacking.
- Session fixation.
- Session ID prediction.
- Session expiration problems.
- Missing logout invalidation.
- Session reuse after password changes.
- Excessively long session lifetimes.

### Session Fixation

Session fixation occurs when an attacker causes a victim to authenticate using a session identifier already known to the attacker.

After authentication, the attacker may attempt to reuse that identifier.

Prevention:

- Generate a new session identifier after authentication.
- Use framework-provided session fixation protection.
- Avoid accepting session IDs from untrusted URL parameters.

Spring Security provides session fixation protection by default in common configurations.

### Session Hijacking

Session hijacking occurs when an attacker obtains a valid session identifier and uses it to impersonate the user.

Prevention:

- Enforce HTTPS.
- Use Secure and HttpOnly cookies.
- Apply appropriate SameSite settings.
- Use short, appropriate session lifetimes.
- Regenerate session identifiers after sensitive authentication events.
- Invalidate sessions on logout.
- Protect against XSS and CSRF.

### Session Lifecycle

A secure session lifecycle should include:

1. Session creation after authentication.
2. Session identifier rotation after authentication or privilege changes.
3. Idle timeout.
4. Absolute session lifetime.
5. Session invalidation on logout.
6. Session invalidation or reauthentication after critical security events.

### Spring Security Example

```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(
            SessionCreationPolicy.IF_REQUIRED
        )
        .sessionFixation(fixation -> fixation.migrateSession())
        .maximumSessions(3)
    );
```

The configuration controls session creation, fixation protection, and concurrent session limits. Additional timeout and cookie settings are typically configured through application properties or the servlet container.

---

## 8. Secure Cookies

### What are Cookies?

Cookies are small pieces of data stored by the browser and sent to matching servers with HTTP requests.

Applications commonly use cookies for:

- Session identifiers.
- Authentication state.
- User preferences.
- CSRF-related information.

Sensitive authentication cookies must be configured securely.

### Important Cookie Attributes

| Attribute | Purpose |
|---|---|
| Secure | Browser sends the cookie only over secure HTTPS connections. |
| HttpOnly | Prevents JavaScript from accessing the cookie through `document.cookie`. |
| SameSite | Controls cookie behavior in cross-site contexts. |
| Path | Restricts the URL path for which the cookie is sent. |
| Domain | Controls the cookie's domain scope. |
| Max-Age | Defines the cookie's maximum lifetime in seconds. |
| Expires | Defines an expiration date and time. |

### Example of a Secure Cookie

```http
Set-Cookie: SESSION=abc123; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

### Secure Cookie Best Practices

1. Always use HTTPS for authentication cookies.
2. Set `Secure`.
3. Set `HttpOnly` for session cookies.
4. Choose an appropriate `SameSite` policy.
5. Keep cookie lifetime as short as practical.
6. Avoid unnecessarily broad Domain and Path settings.
7. Use `SameSite=None` only when cross-site cookie behavior is required, and pair it with `Secure`.
8. Invalidate or expire authentication cookies during logout.

### `__Host-` Cookie Prefix

Modern browsers support the `__Host-` cookie prefix.

A cookie using this prefix must:

- Have the Secure attribute.
- Use `Path=/`.
- Not specify a Domain attribute.

Example:

```http
Set-Cookie: __Host-SESSION=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

This helps prevent certain cookie-domain and path-related attacks.

### Important Interview Point

HttpOnly reduces the risk of JavaScript stealing a session cookie, but it does not prevent XSS from performing authenticated actions through the browser.

---

## 9. Cross-Origin Resource Sharing (CORS)

### What is CORS?

Cross-Origin Resource Sharing is a browser security mechanism that allows a server to specify which origins can access its resources through browser-based cross-origin requests.

An origin consists of:

- Scheme.
- Host.
- Port.

For example:

```text
Frontend: https://app.example.com
Backend:  https://api.example.com
```

These are different origins because their hostnames differ.

### Why CORS Is Required

Browsers implement the Same-Origin Policy (SOP).

SOP restricts scripts from freely reading resources from different origins.

CORS allows servers to selectively relax these restrictions through HTTP response headers.

### CORS Request Flow

For a simple cross-origin request:

1. Browser sends the request.
2. Server responds with appropriate CORS headers.
3. Browser checks whether the requesting origin is allowed.
4. Browser allows or blocks access to the response based on those headers.

For certain requests, the browser first sends a preflight request using the HTTP OPTIONS method.

### Preflight Request Example

```http
OPTIONS /api/users HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization, content-type
```

Server response:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 3600
```

### Important CORS Headers

| Header | Purpose |
|---|---|
| Access-Control-Allow-Origin | Specifies allowed origins. |
| Access-Control-Allow-Methods | Specifies allowed HTTP methods. |
| Access-Control-Allow-Headers | Specifies allowed request headers. |
| Access-Control-Allow-Credentials | Indicates whether credentials are allowed. |
| Access-Control-Expose-Headers | Specifies response headers accessible to browser JavaScript. |
| Access-Control-Max-Age | Controls how long preflight results may be cached. |

### Spring Boot CORS Configuration

```java
@Configuration
public class CorsConfig {

    @Bean
    WebMvcConfigurer corsConfigurer() {

        return new WebMvcConfigurer() {

            @Override
            public void addCorsMappings(
                    CorsRegistry registry) {

                registry.addMapping("/api/**")
                    .allowedOrigins(
                        "https://app.example.com"
                    )
                    .allowedMethods(
                        "GET", "POST", "PUT", "DELETE"
                    )
                    .allowedHeaders(
                        "Authorization", "Content-Type"
                    )
                    .allowCredentials(true);
            }
        };
    }
}
```

When using Spring Security, configure CORS integration there as well, so CORS processing occurs correctly in the security filter chain.

### Important CORS Rules

- Do not use `*` for allowed origins when credentials are enabled.
- Allow only trusted frontend origins.
- Restrict methods and headers to what is required.
- Do not treat CORS as an authentication or authorization mechanism.

### CORS vs CSRF

| CORS | CSRF |
|---|---|
| Controls browser access to cross-origin responses. | Prevents unwanted authenticated state-changing requests. |
| Primarily a browser-enforced cross-origin policy. | Requires application-side request validation and defenses. |
| Uses response headers and preflight behavior. | Commonly uses CSRF tokens, SameSite cookies, and origin checks. |
| Does not replace authorization. | Does not replace authentication or authorization. |

### Important Interview Point

CORS is not a firewall. Non-browser clients such as curl or backend services are not restricted by browser CORS enforcement.

---

## 10. Content Security Policy (CSP)

### What is CSP?

Content Security Policy is a browser security mechanism that restricts the sources from which a page can load scripts, styles, images, fonts, and other resources.

It helps reduce the impact of XSS and other content-injection attacks.

### Example

A server can return:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
```

Meaning:

| Directive | Purpose |
|---|---|
| default-src | Default resource loading policy. |
| script-src | Allowed JavaScript sources. |
| style-src | Allowed stylesheet sources. |
| img-src | Allowed image sources. |
| connect-src | Allowed API and network connections. |
| font-src | Allowed font sources. |
| object-src | Controls plugins and embedded objects. |
| base-uri | Restricts the document's base URL. |
| frame-ancestors | Controls which sites can embed the page in a frame. |
| form-action | Restricts form submission destinations. |

### Example for a React Application

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-random-value';
  style-src 'self';
  img-src 'self' data: https:;
  connect-src 'self' https://api.example.com;
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
```

The nonce must be generated securely for each response and applied consistently to authorized script elements.

Avoid allowing unsafe inline scripts or evaluating arbitrary strings as JavaScript.

### CSP Report-Only Mode

Before enforcing a policy in production, applications can use:

```http
Content-Security-Policy-Report-Only: default-src 'self'; script-src 'self'
```

This reports policy violations without blocking the affected resources.

It helps identify legitimate resources that would otherwise break after enforcement.

### CSP Best Practices

1. Start with a restrictive policy.
2. Use nonces or hashes for required inline scripts.
3. Avoid `unsafe-inline` and `unsafe-eval` where possible.
4. Restrict `frame-ancestors`.
5. Restrict `object-src`.
6. Monitor CSP violation reports.
7. Review third-party scripts carefully.

### Important Interview Point

CSP is a defense-in-depth mechanism. It reduces the impact of certain XSS attacks but does not replace secure coding and output encoding.

---

## 11. Rate Limiting

### What is Rate Limiting?

Rate limiting controls how many requests a client can make to an API within a defined time period.

It protects applications from excessive traffic, automated abuse, brute-force attempts, and resource exhaustion.

### Example Scenario

Suppose a login API receives thousands of requests from a single client in a short period.

Without rate limiting, an attacker may attempt password guessing or overload authentication infrastructure.

A rate limiter can restrict the number of attempts allowed within a time window.

### Common Rate-Limiting Algorithms

#### 1. Fixed Window Counter

The system counts requests during fixed time intervals.

Example:

```text
Maximum: 100 requests per minute

10:00:00 - 10:00:59: 100 requests
10:01:00 - 10:01:59: 100 requests
```

Advantage:
- Simple to implement.
- Low memory overhead.

Disadvantage:
- Requests near window boundaries can create bursts.

#### 2. Sliding Window Log

The system stores request timestamps and counts requests within the previous time interval.

Advantage:
- Accurate rolling-window enforcement.

Disadvantage:
- Higher memory usage.

#### 3. Sliding Window Counter

Combines current and previous fixed-window counts using a weighted calculation.

Advantage:
- Lower memory usage than a full request log.
- Smoother behavior than a basic fixed window.

#### 4. Token Bucket

A bucket contains tokens. Each request consumes one token.

Tokens are replenished at a configured rate.

Advantage:
- Supports controlled bursts.
- Allows a sustained average request rate.

#### 5. Leaky Bucket

Requests are processed at a controlled rate, smoothing traffic bursts.

Advantage:
- Helps maintain a predictable processing rate.

### Redis-Based Distributed Rate Limiting

In a microservices architecture, requests may reach multiple application instances.

If each instance maintains an independent in-memory counter, a client may exceed the intended global limit by distributing requests across instances.

Redis can maintain shared rate-limiting state.

Example architecture:

```text
                 Client
                    |
                    v
               API Gateway
                    |
                    v
             Rate Limit Check
                    |
                    v
                  Redis
                    |
             +------+------+
             |             |
             v             v
        Service A      Service B
        Instance 1     Instance 2
```

### Example Rate-Limiting Policy

```text
Login API:
    5 failed attempts per account
    within 10 minutes

Public search API:
    100 requests per minute per API key

Premium API:
    1,000 requests per minute per tenant
```

These are example limits. Production values should be based on capacity, business requirements, and abuse patterns.

### HTTP 429

When a client exceeds the allowed rate, return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

The `Retry-After` header tells the client when it may retry.

### Spring Boot Implementation Options

Common approaches include:

- API Gateway rate limiting.
- Redis-based distributed counters.
- Bucket4j.
- Resilience4j RateLimiter for application-level use cases.
- Ingress or reverse-proxy rate limiting.

### Rate Limiting Best Practices

1. Apply limits at the API gateway where possible.
2. Use different limits for different endpoints.
3. Identify clients using authenticated user IDs, API keys, or carefully selected network attributes.
4. Apply stricter limits to login and password-reset endpoints.
5. Use distributed state when a global limit is required.
6. Return HTTP 429 when the limit is exceeded.
7. Monitor rejected requests.
8. Avoid relying only on IP addresses because many legitimate users can share an IP.

### Important Interview Point

Rate limiting controls request frequency. It is different from throttling, which may deliberately slow request processing to control system load, although the terms are sometimes used interchangeably.

---

## 12. Input Validation

### What is Input Validation?

Input validation ensures that data received from users, external services, APIs, and files follows expected rules before the application processes it.

It protects against malformed input, invalid business data, unexpected values, and some security attacks.

### Types of Validation

#### 1. Syntactic Validation

Checks whether input follows the expected format.

Examples:

- Email format.
- Date format.
- Numeric values.
- UUID format.
- Required fields.

#### 2. Semantic Validation

Checks whether the value makes sense in the business context.

Examples:

- Account balance cannot be negative.
- Start date cannot be after the end date.
- An employee cannot approve their own restricted transaction.
- A compliance control must belong to an authorized business unit.

### Spring Boot Validation Example

Add the validation dependency if it is not already included.

DTO:

```java
public class CreateUserRequest {

    @NotBlank
    private String username;

    @Email
    @NotBlank
    private String email;

    @NotNull
    @Min(18)
    @Max(100)
    private Integer age;

    // Getters and setters
}
```

Controller:

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @PostMapping
    public ResponseEntity<String> createUser(
            @Valid @RequestBody CreateUserRequest request) {

        return ResponseEntity.ok("User created");
    }
}
```

### Common Validation Annotations

| Annotation | Purpose |
|---|---|
| `@NotNull` | Value must not be null. |
| `@NotBlank` | String must not be null, empty, or whitespace-only. |
| `@NotEmpty` | Collection or string must not be empty. |
| `@Size` | Restricts length or collection size. |
| `@Min` | Defines minimum numeric value. |
| `@Max` | Defines maximum numeric value. |
| `@Email` | Validates an email-like format. |
| `@Pattern` | Validates against a regular expression. |
| `@Positive` | Requires a positive number. |
| `@Past` | Requires a date in the past. |
| `@Future` | Requires a future date. |

### Input Validation Best Practices

1. Validate at API boundaries.
2. Validate data types, lengths, formats, and ranges.
3. Apply business-rule validation in the service layer.
4. Use allowlists for restricted values.
5. Reject unexpected fields or values where appropriate.
6. Avoid trusting frontend validation alone.
7. Limit request body sizes.
8. Validate uploaded file types and content.
9. Use parameterized queries for database access.
10. Avoid overly complex regular expressions that can cause ReDoS.

### Important Interview Point

Validation determines whether input is acceptable. Output encoding determines how data is safely represented in a particular output context. They solve different problems.

---

## 13. Output Encoding

### What is Output Encoding?

Output encoding converts special characters into a representation that is safe for a specific output context.

It prevents untrusted data from being interpreted as executable code or markup.

### Example

Suppose the user submits:

```text
<script>alert('test')</script>
```

If the application inserts this directly into an HTML document, the browser may interpret it as executable markup.

When correctly encoded as HTML text, special characters are represented in a way that the browser displays as text instead of executing as markup.

### Context-Specific Encoding

Different output contexts require different encoding approaches.

| Context | Recommended approach |
|---|---|
| HTML text | HTML entity encoding. |
| HTML attribute | Attribute-context encoding and safe attribute handling. |
| JavaScript string | JavaScript-context encoding; preferably avoid embedding untrusted data in scripts. |
| URL parameter | URL component encoding. |
| CSS value | Strict allowlisting and context-specific encoding. |
| SQL query | Parameterized queries, not output encoding. |

### Example in React

Safe rendering:

```jsx
function Message({ value }) {
    return <p>{value}</p>;
}
```

React escapes the value when rendering it as text.

Unsafe rendering:

```jsx
function Message({ value }) {
    return (
        <div
            dangerouslySetInnerHTML={{ __html: value }}
        />
    );
}
```

If HTML must be rendered, sanitize it using a trusted sanitizer and configure an appropriate allowlist.

### Input Validation vs Output Encoding

| Input Validation | Output Encoding |
|---|---|
| Checks whether input follows expected rules. | Makes data safe for a particular output context. |
| Happens at the application boundary. | Happens when data is rendered or inserted into an output context. |
| Rejects or normalizes invalid data. | Prevents data from being interpreted as executable syntax. |
| Helps enforce business rules. | Helps prevent injection vulnerabilities such as XSS. |

### Important Interview Point

Do not assume that data is safe because it was validated when it entered the application. The same data may be used in HTML, JavaScript, SQL, or URLs, and each context has different security requirements.

---

## 14. Secrets Management

### What are Secrets?

Secrets are sensitive values used by applications to authenticate with systems or access protected resources.

Examples:

- Database passwords.
- API keys.
- OAuth client secrets.
- JWT signing keys.
- TLS private keys.
- Cloud access credentials.
- Third-party service tokens.

### Why Secrets Management Is Important

Hardcoded credentials and poorly protected secrets can expose an entire application environment.

For example, if a database password is committed to a public Git repository, an attacker may use it to access the database.

### Common Secrets Management Mistakes

1. Hardcoding credentials in Java classes.
2. Committing `.env` files containing real secrets.
3. Storing secrets in application logs.
4. Sharing credentials through email or chat.
5. Using the same secret across environments.
6. Giving applications excessive permissions.
7. Never rotating credentials.
8. Storing secrets in plain-text configuration files.

### Recommended Approaches

#### 1. Environment Variables

For simple deployments, applications can receive configuration through environment variables.

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

Environment variables are better than hardcoding secrets in source code, but they are not a complete secrets-management system. They must also be protected from process inspection, logs, dumps, and deployment configuration exposure.

#### 2. AWS Secrets Manager

AWS Secrets Manager securely stores and manages secrets.

Common capabilities:

- Encrypted secret storage.
- Access control through IAM.
- Secret versioning.
- Rotation support.
- Integration with AWS services.

Example architecture:

```text
             Spring Boot Service
                     |
                     v
              AWS IAM Role
                     |
                     v
          AWS Secrets Manager
                     |
                     v
              Database Secret
                     |
                     v
                 Database
```

The application retrieves secrets using its assigned IAM role instead of embedding AWS access keys in source code.

#### 3. HashiCorp Vault

Vault provides centralized secrets management.

Features include:

- Dynamic secrets.
- Short-lived credentials.
- Secret rotation.
- Access policies.
- Audit logging.
- Encryption services.

#### 4. Kubernetes Secrets

Kubernetes Secrets store sensitive configuration for workloads.

However, Kubernetes Secret objects are not automatically a complete secure vault. Production deployments should consider encryption at rest, strict RBAC, restricted access to the Kubernetes API, and external secret-management integrations.

### Secret Rotation

Secret rotation means replacing an existing secret with a new one.

Example:

```text
Old database password
        |
        v
Generate new password
        |
        v
Update database credentials
        |
        v
Update secret store
        |
        v
Application retrieves new secret
        |
        v
Verify application connectivity
        |
        v
Revoke old password
```

For zero- or low-downtime rotation, applications and databases may need a controlled overlap period where both credentials are temporarily valid.

### Secrets Management Best Practices

1. Never hardcode production secrets.
2. Use a centralized secrets manager.
3. Apply least-privilege access.
4. Use workload identity or IAM roles instead of long-lived access keys.
5. Rotate credentials regularly and after suspected exposure.
6. Maintain separate secrets for development, testing, staging, and production.
7. Avoid logging secrets.
8. Audit secret access.
9. Encrypt secrets at rest and in transit.
10. Revoke compromised credentials immediately.
11. Restrict who can view or modify secret values.
12. Scan repositories and CI/CD pipelines for leaked credentials.

### Important Interview Point

Base64 encoding is not encryption. Kubernetes Secret values commonly use Base64 representation, which can be decoded easily. Actual protection requires appropriate encryption, access control, and operational security.

---

# 15. Additional Application Security Concepts

## 15.1 Authentication vs Authorization

| Authentication | Authorization |
|---|---|
| Verifies user identity. | Determines permitted actions. |
| Answers "Who are you?" | Answers "What can you access?" |
| Commonly uses passwords, MFA, or tokens. | Commonly uses roles, permissions, and policies. |
| Usually occurs before authorization. | Applies to each protected resource or operation. |

Example:

A user successfully logs in to a governance application. Authentication succeeds.

However, the user may have permission to view compliance reports but not modify compliance controls. Authorization enforces that restriction.

## 15.2 RBAC

Role-Based Access Control assigns permissions to roles and roles to users.

Example:

```text
User
 |
 +---- Admin
 |       |
 |       +---- Create User
 |       +---- Delete User
 |       +---- Manage Controls
 |
 +---- Auditor
         |
         +---- View Controls
         +---- View Reports
```

Spring Security example:

```java
@PreAuthorize("hasRole('ADMIN')")
@DeleteMapping("/users/{id}")
public void deleteUser(@PathVariable Long id) {
    userService.deleteUser(id);
}
```

Enable method security:

```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {
}
```

RBAC should be supplemented with object-level authorization where permissions depend on resource ownership, tenant, department, or business context.

## 15.3 Multi-Tenant Security

In multi-tenant applications, multiple organizations share the same application infrastructure.

Example:

```text
                 Application
                      |
           +----------+----------+
           |                     |
           v                     v
       Tenant A              Tenant B
           |                     |
      Organization A       Organization B
           |                     |
      Its own records       Its own records
```

Security requirements:

- Every request must resolve an authenticated tenant identity.
- Database queries must enforce tenant isolation.
- Users must not be able to change tenant IDs to access another tenant's records.
- Cache keys must include tenant context where necessary.
- Background jobs must preserve tenant boundaries.
- Authorization must be checked for every resource.

Example repository method:

```java
List<ComplianceControl> findByTenantIdAndStatus(
    String tenantId,
    String status
);
```

Do not blindly trust a tenant ID supplied by the frontend. Derive or validate tenant access using authenticated identity and server-side authorization.

## 15.4 API Security

Every protected API should consider:

1. Authentication.
2. Authorization.
3. Input validation.
4. Output protection.
5. Rate limiting.
6. HTTPS.
7. Secure error handling.
8. Audit logging.
9. API versioning and backward compatibility.
10. Request-size limits.

Never assume that a frontend route being hidden means the corresponding backend API is protected.

---

# 16. Common Security Headers

HTTP security headers allow servers to communicate security policies to browsers.

| Header | Purpose |
|---|---|
| Strict-Transport-Security | Tells browsers to use HTTPS for future requests. |
| Content-Security-Policy | Restricts permitted content sources. |
| X-Content-Type-Options | Prevents MIME-type sniffing when set to `nosniff`. |
| Referrer-Policy | Controls how much referrer information is sent. |
| Permissions-Policy | Controls access to browser features. |
| X-Frame-Options | Provides legacy clickjacking protection. |

Example:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'self'; object-src 'none'; frame-ancestors 'none'
```

HSTS should be enabled only after confirming that the application and relevant subdomains are correctly configured for HTTPS. The `preload` directive should be used only when its operational implications are understood.

Modern applications should generally use CSP `frame-ancestors` to control framing, with X-Frame-Options retained where legacy browser compatibility is required.

---

# 17. Application Security in a Spring Boot Microservices Architecture

Consider an enterprise Telecom Governance application containing:

- User Management Service.
- Compliance Control Service.
- Audit Service.
- Reporting Service.
- API Gateway.
- PostgreSQL database.
- Kafka.
- Redis.

A secure architecture can look like this:

```text
                   React Frontend
                         |
                       HTTPS
                         |
                         v
                   API Gateway
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Rate Limiting            Authentication
             |                       |
             +-----------+-----------+
                         |
                         v
                Authorization Checks
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      User Service  Control Service  Audit Service
          |              |              |
          v              v              v
       Database       Database        Database
          |              |              |
          +--------------+--------------+
                         |
                         v
                       Kafka

              Centralized Secrets Manager
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Database     Kafka       External APIs
          Credentials  Credentials Credentials
```

### Security Controls by Layer

| Layer | Security Controls |
|---|---|
| React frontend | Safe rendering, input validation, secure session handling. |
| API Gateway | Authentication integration, rate limiting, request-size restrictions. |
| Spring Boot services | Authorization, validation, CSRF where applicable, secure error handling. |
| Database | Parameterized queries, least privilege, tenant isolation. |
| Kafka | Authentication, authorization, TLS, topic-level access control. |
| Redis | Network isolation, authentication, TLS where applicable, access restrictions. |
| Infrastructure | Network policies, IAM, encryption, secrets management. |
| Monitoring | Security logs, audit events, anomaly detection, alerting. |

### Practical Enterprise Scenario

Suppose an auditor wants to view a compliance control.

Request:

```http
GET /api/controls/5001
Authorization: Bearer <access-token>
```

The backend should perform these checks:

1. Validate the access token.
2. Extract user identity and authorized roles.
3. Resolve the user's tenant and business-unit access.
4. Verify permission to view the requested control.
5. Retrieve the control using tenant-aware database filtering.
6. Return only fields the user is authorized to see.
7. Record the access event where audit requirements apply.

If the auditor changes the control ID to another organization's control, object-level authorization and tenant isolation must prevent unauthorized access.

This approach protects against broken authentication, IDOR, broken access control, and data leakage.

---

# 18. Security Testing

Security testing should be part of the development lifecycle rather than something performed only before production deployment.

| Testing Type | Purpose |
|---|---|
| SAST | Analyzes source code for security weaknesses. |
| DAST | Tests a running application from an external perspective. |
| SCA | Identifies vulnerable third-party dependencies. |
| IAST | Observes application behavior during testing. |
| Penetration Testing | Simulates attacks to identify exploitable weaknesses. |
| Container Scanning | Identifies vulnerable packages and images. |
| Secret Scanning | Detects accidentally committed credentials. |
| API Security Testing | Checks authentication, authorization, and API-specific vulnerabilities. |

### Common Security Tools

- OWASP ZAP.
- Burp Suite.
- SonarQube.
- Snyk.
- Trivy.
- GitHub Advanced Security.
- Dependency-Check.
- Semgrep.

### Security in CI/CD

A secure deployment pipeline may include:

```text
Developer Commit
       |
       v
Secret Scanning
       |
       v
Static Code Analysis
       |
       v
Dependency Scanning
       |
       v
Unit and Integration Tests
       |
       v
Container Image Scanning
       |
       v
DAST / API Security Tests
       |
       v
Security Approval
       |
       v
Production Deployment
```

Security gates should be based on risk and severity. Not every finding should automatically block deployment, but critical exploitable vulnerabilities and exposed secrets require immediate attention.

---

# 19. Common Application Security Mistakes

| Mistake | Risk | Correct Approach |
|---|---|---|
| Concatenating SQL strings | SQL injection | Parameterized queries |
| Rendering untrusted HTML | XSS | Context-aware encoding and sanitization |
| Disabling CSRF everywhere | CSRF exposure | Configure CSRF based on authentication design |
| Trusting frontend authorization | Unauthorized access | Enforce authorization on backend |
| Fetching arbitrary URLs | SSRF | URL allowlisting and network restrictions |
| Using long-lived tokens | Token theft impact | Short-lived access tokens and controlled refresh |
| Storing passwords as plain text | Credential compromise | Argon2id, bcrypt, scrypt, or PBKDF2 |
| Allowing all CORS origins | Unnecessary cross-origin access | Explicit origin allowlist |
| Missing rate limiting | Brute force and abuse | Distributed rate limiting |
| Logging credentials | Secret exposure | Redaction and secure logging |
| Hardcoding API keys | Credential leakage | Centralized secrets manager |
| Trusting user-supplied tenant IDs | Cross-tenant data access | Server-side tenant authorization |
| Using predictable session IDs | Session hijacking | Secure random session identifiers |
| Returning internal exception details | Information disclosure | Generic client errors and protected internal logs |

---

# 20. SDE-2 Interview Questions and Answers

### Q1. What is SQL Injection, and how do you prevent it?

SQL Injection occurs when untrusted input changes the structure or meaning of a database query.

I prevent it using prepared statements, Spring Data JPA parameter binding, input validation, and least-privilege database accounts. I never build SQL queries by directly concatenating user input.

### Q2. What is the difference between XSS and CSRF?

XSS injects malicious content into a trusted application's browser context and can execute JavaScript.

CSRF tricks an authenticated browser into sending an unwanted request to a trusted application.

XSS is primarily addressed through output encoding, safe DOM handling, and CSP. CSRF is addressed through CSRF tokens, SameSite cookies, and origin validation.

### Q3. What is IDOR?

IDOR occurs when a user can access another user's resource by manipulating an object identifier.

For example, changing `/accounts/1001` to `/accounts/1002`.

I prevent it by checking resource ownership and permissions in the backend, not by relying on hidden frontend buttons or unpredictable IDs.

### Q4. What is SSRF?

SSRF occurs when an attacker makes the application server send requests to unintended destinations.

For example, an image-fetching service that accepts arbitrary URLs could be abused to access internal services.

I prevent it through URL allowlisting, protocol restrictions, redirect validation, private-IP blocking, and network egress controls.

### Q5. What is the difference between authentication and authorization?

Authentication verifies the user's identity.

Authorization verifies what that user is allowed to access or modify.

A user can be authenticated but still be unauthorized to access a particular compliance record.

### Q6. How do you secure a Spring Boot REST API?

I would implement:

1. Spring Security authentication.
2. JWT or session validation based on the application design.
3. Role- and permission-based authorization.
4. Object-level and tenant-level access checks.
5. DTO validation.
6. Parameterized database queries.
7. HTTPS.
8. Rate limiting.
9. Secure error handling and audit logging.
10. Secrets management.

### Q7. What is the difference between CORS and Same-Origin Policy?

Same-Origin Policy is a browser security restriction that limits cross-origin interactions.

CORS is a mechanism through which servers specify which origins may access their resources from browser-based applications.

### Q8. Does CORS prevent unauthorized API access?

No. CORS is enforced by browsers and controls whether browser JavaScript can access cross-origin responses.

It does not authenticate users or authorize API operations. Backend authentication and authorization are still necessary.

### Q9. Why should we use HttpOnly cookies?

HttpOnly prevents JavaScript from reading a cookie through browser APIs such as `document.cookie`.

It reduces the risk of session-cookie theft through XSS, but does not eliminate XSS or prevent all authenticated actions performed by malicious scripts.

### Q10. What is the purpose of SameSite?

SameSite controls when browsers attach cookies to cross-site requests.

It helps reduce CSRF risk, but the appropriate setting depends on application navigation and authentication requirements.

### Q11. What is CSP?

Content Security Policy is a browser security mechanism that restricts permitted sources of scripts and other resources.

It helps reduce the impact of XSS by limiting what the browser can execute or load.

### Q12. How do you implement rate limiting in microservices?

I would generally apply rate limiting at the API Gateway.

For distributed enforcement, I would use Redis-backed counters or a token-bucket implementation so multiple service instances share the same rate-limit state.

I would return HTTP 429 when a client exceeds its allowed limit.

### Q13. What is the difference between input validation and output encoding?

Input validation checks whether data follows expected rules.

Output encoding ensures data is safely represented in the context where it is displayed.

Both are required because valid input can still be dangerous when rendered in an unsafe context.

### Q14. How do you manage secrets in production?

I avoid hardcoding secrets or committing them to Git.

I use a centralized secrets manager such as AWS Secrets Manager or HashiCorp Vault, apply least-privilege access, use workload identities, rotate credentials, and ensure secrets are not exposed in application logs.

### Q15. How do you prevent IDOR in a multi-tenant application?

I derive or validate tenant identity using the authenticated user's context.

Every database query and service operation must enforce tenant-level and object-level authorization. I also test that users from one tenant cannot read or modify another tenant's records.

### Q16. Can JWT prevent CSRF?

Not automatically.

If a browser automatically attaches a JWT stored in a cookie, CSRF can still be relevant.

If a bearer token is explicitly supplied through an Authorization header and is not automatically attached by the browser, the traditional CSRF risk is substantially different. XSS and token theft remain important concerns.

### Q17. What is the difference between encryption and password hashing?

Encryption is reversible when the correct decryption key is available.

Password hashing is designed to be one-way. Applications verify a submitted password by comparing it with the stored password hash using the password-hashing algorithm.

### Q18. How would you investigate a security incident in production?

I would:

1. Identify the affected API, service, and time window.
2. Review authentication and authorization logs.
3. Identify suspicious users, IPs, tokens, and request patterns.
4. Determine whether sensitive data was accessed or modified.
5. Revoke compromised sessions or credentials.
6. Contain the affected service or access path if required.
7. Preserve relevant logs and evidence.
8. Fix the root cause.
9. Add regression and security tests.
10. Monitor for recurrence and document the incident.

---

# 21. Quick Revision Cheat Sheet

| Topic | One-Line Explanation | Main Defense |
|---|---|---|
| SQL Injection | Malicious input changes SQL query behavior. | Prepared statements |
| XSS | Malicious code executes in a user's browser. | Output encoding, sanitization, CSP |
| CSRF | Tricks an authenticated browser into making an unwanted request. | CSRF token, SameSite |
| SSRF | Tricks a server into accessing unintended destinations. | URL allowlist, egress restrictions |
| IDOR | User accesses another user's object by changing an identifier. | Object-level authorization |
| Broken Authentication | Weak identity verification or credential handling. | MFA, secure password hashing, token validation |
| Session Management | Maintains authenticated state across requests. | Secure IDs, expiration, invalidation |
| Secure Cookies | Protect browser-stored authentication data. | Secure, HttpOnly, SameSite |
| CORS | Controls browser access to cross-origin responses. | Explicit origin allowlist |
| CSP | Restricts permitted browser content sources. | Restrictive CSP |
| Rate Limiting | Restricts request frequency. | Gateway and distributed limiter |
| Input Validation | Checks incoming data against expected rules. | Server-side validation |
| Output Encoding | Makes output safe for its rendering context. | Context-aware encoding |
| Secrets Management | Protects application credentials and keys. | Vault or cloud secrets manager |

---

# 22. SDE-2 Application Security Checklist

Before releasing a Spring Boot microservice, verify:

- [ ] All protected endpoints require authentication.
- [ ] Every sensitive operation has backend authorization.
- [ ] Object-level authorization prevents IDOR.
- [ ] Tenant isolation is enforced in database queries.
- [ ] SQL uses parameterized queries.
- [ ] Request DTOs use appropriate validation.
- [ ] Untrusted output is safely encoded.
- [ ] User-supplied HTML is sanitized when HTML rendering is required.
- [ ] CSRF is configured according to the authentication mechanism.
- [ ] Authentication cookies use appropriate Secure, HttpOnly, and SameSite attributes.
- [ ] JWT signatures and required claims are validated.
- [ ] Access tokens have appropriate expiration.
- [ ] Rate limiting is enabled for sensitive and resource-intensive endpoints.
- [ ] CORS allows only trusted origins.
- [ ] CSP and other relevant security headers are configured.
- [ ] User-controlled URLs are protected against SSRF.
- [ ] HTTPS is enforced.
- [ ] Secrets are stored outside source code.
- [ ] Sensitive values are not written to logs.
- [ ] Dependencies and container images are scanned.
- [ ] Security events are logged and monitored.
- [ ] Backup, recovery, and credential-revocation procedures are tested.

**Final interview takeaway:** Application security is not a single Spring Security configuration. It is a layered engineering responsibility involving secure coding, authentication, authorization, data protection, browser security, infrastructure controls, secrets management, testing, and continuous monitoring.

# 7.5 Identity and Access Management (IAM)

Identity and Access Management (IAM) is the process of managing digital identities and controlling who can access applications, APIs, databases, infrastructure, and organizational resources.

IAM answers two fundamental questions:

1. **Authentication:** Who are you?
2. **Authorization:** What are you allowed to access?

In enterprise applications, IAM provides centralized identity management, authentication, authorization, Single Sign-On (SSO), role management, token management, and access auditing.

## 1. IAM Fundamentals

### What is Identity?

An identity represents a user, service, application, or system that needs access to a resource.

Examples:

- Employee.
- Administrator.
- Auditor.
- Microservice.
- External application.
- Background processing service.

An identity may contain:

- Unique user ID.
- Username.
- Email address.
- Roles.
- Permissions.
- Department.
- Organization or tenant.
- Authentication methods.

### What is Access Management?

Access management determines whether an authenticated identity can perform a particular operation on a resource.

Example:

Consider a Telecom Governance application:

| User | Role | Permission |
|---|---|---|
| Admin | ADMIN | Create users, manage roles |
| Auditor | AUDITOR | View controls and audit reports |
| Manager | MANAGER | Approve compliance controls |
| Employee | EMPLOYEE | View assigned tasks |

The IAM system authenticates the user and the application enforces the user's permissions.

### IAM Components

| Component | Responsibility |
|---|---|
| Identity Management | Creates, updates, and disables identities. |
| Authentication | Verifies user identity. |
| Authorization | Determines permitted operations. |
| Identity Provider (IdP) | Authenticates users and provides identity information. |
| Access Tokens | Provide authorization information to APIs. |
| Refresh Tokens | Obtain new access tokens. |
| Directory Service | Stores and manages organizational identities. |
| SSO | Allows users to access multiple applications through one authentication process. |
| Audit Logging | Records security-related identity and access events. |

---

# 2. OAuth 2.0

### What is OAuth 2.0?

OAuth 2.0 is an authorization framework that allows an application to obtain limited access to protected resources on behalf of a user or as itself, without requiring the application to directly handle the user's password.

It is commonly used for:

- API authorization.
- Third-party application access.
- Microservice authentication and authorization.
- Delegated access.
- Machine-to-machine communication.

OAuth 2.0 is primarily an authorization framework. It does not, by itself, define a standard way to authenticate a user and obtain identity information. OpenID Connect adds that identity layer.

### Real-World Example

Suppose a user wants to connect a third-party application to their Google account.

Instead of sharing their Google password with that application:

1. The application redirects the user to Google's authorization server.
2. The user authenticates with Google.
3. Google asks the user to approve requested permissions.
4. The authorization server issues an authorization code.
5. The application exchanges the code for tokens.
6. The application uses the access token to access permitted resources.

The application never needs to receive the user's Google password.

### OAuth 2.0 Roles

| Role | Responsibility |
|---|---|
| Resource Owner | Usually the user who owns the protected resources. |
| Client | Application requesting access. |
| Authorization Server | Authenticates the resource owner where applicable and issues tokens. |
| Resource Server | Hosts protected APIs and validates access tokens. |

### OAuth 2.0 Architecture

```text
             Resource Owner
                   |
                   v
             Client Application
                   |
                   | Authorization Request
                   v
             Authorization Server
                   |
                   | Authentication / Consent
                   |
                   v
             Authorization Code
                   |
                   v
             Client Application
                   |
                   | Token Exchange
                   v
             Access Token
                   |
                   v
              Resource Server
                   |
                   v
              Protected API
```

### OAuth 2.0 Grant Types

A grant type describes how a client obtains authorization.

#### 1. Authorization Code Flow

This is the recommended flow for most interactive user-facing applications.

Steps:

1. Client redirects the user to the authorization server.
2. User authenticates and grants consent if required.
3. Authorization server redirects the browser to the registered redirect URI with an authorization code.
4. Client exchanges the code for tokens.
5. Client uses the access token to call protected APIs.

Use Proof Key for Code Exchange (PKCE) to protect authorization-code exchanges, particularly for public clients such as browser-based and mobile applications.

#### 2. Authorization Code Flow with PKCE

PKCE protects the authorization code against interception and misuse.

It uses:

- `code_verifier`: A high-entropy random secret generated by the client.
- `code_challenge`: A derived value sent with the authorization request.

The authorization server verifies the code verifier during token exchange.

Conceptually:

```text
Client
  |
  | Generate code_verifier
  | Generate code_challenge
  |
  v
Authorization Server
  |
  | Authorization Code
  |
  v
Client
  |
  | code + code_verifier
  |
  v
Authorization Server
  |
  | Verify PKCE
  |
  v
Access Token
```

PKCE is especially important for public clients that cannot securely store a client secret.

#### 3. Client Credentials Flow

Used for machine-to-machine communication when a service accesses an API using its own identity rather than acting on behalf of a user.

Example:

```text
Reporting Service
       |
       | Client ID + Client Authentication
       v
Authorization Server
       |
       | Access Token
       v
Reporting Service
       |
       | Bearer Token
       v
Analytics API
```

Typical use cases:

- Backend microservice communication.
- Scheduled jobs.
- Integration services.
- Service-to-service APIs.

Use a strong client authentication mechanism, such as private-key-based authentication or mutual TLS where supported, rather than relying unnecessarily on long-lived shared secrets.

#### 4. Device Authorization Grant

Designed for devices with limited input capabilities, such as smart TVs and certain IoT devices.

The device displays a user code and verification URL. The user completes authentication on another device.

#### 5. Resource Owner Password Credentials Grant

This older grant allowed a client to directly collect the user's username and password.

It is deprecated by current OAuth security guidance and should not be used for new implementations.

### OAuth 2.0 Scopes

Scopes define the permissions requested by a client.

Example:

```text
scope=profile email controls:read controls:write
```

Possible meaning:

- `profile`: Read basic profile information.
- `email`: Read email information.
- `controls:read`: Read compliance controls.
- `controls:write`: Modify compliance controls.

The authorization server may issue fewer permissions than requested.

The resource server must enforce the granted scopes. Merely including a scope in a token does not automatically secure an API.

### Important Interview Point

OAuth 2.0 provides delegated authorization. OpenID Connect builds on OAuth 2.0 to provide user authentication and standardized identity information.

---

# 3. OpenID Connect (OIDC)

### What is OpenID Connect?

OpenID Connect is an identity layer built on top of OAuth 2.0.

It allows applications to authenticate users through an Identity Provider and obtain standardized information about their identity.

Common providers include:

- Google.
- Microsoft Entra ID.
- Okta.
- Keycloak.
- Auth0.

### Why OIDC Is Needed

OAuth 2.0 focuses on authorization.

For example, an application may receive permission to access an API, but OAuth 2.0 alone does not standardize how that application verifies the identity of the logged-in user.

OIDC solves this by introducing an ID Token and standardized identity claims.

### OIDC Flow

OIDC commonly uses Authorization Code Flow with PKCE.

```text
              User
               |
               v
         React Application
               |
               | Authorization Request
               | scope=openid profile email
               v
          Identity Provider
               |
               | User Authentication
               |
               v
         Authorization Code
               |
               v
         Token Endpoint
               |
          +----+----+
          |         |
          v         v
       ID Token  Access Token
          |         |
          v         v
      User Identity Protected API
```

### Important OIDC Tokens

| Token | Purpose |
|---|---|
| ID Token | Communicates authentication and user identity information to the client. |
| Access Token | Authorizes access to protected APIs. |
| Refresh Token | Obtains new access tokens when permitted by the provider. |

### ID Token Example

A simplified decoded JWT payload may look like:

```json
{
  "iss": "https://identity.example.com",
  "sub": "user-12345",
  "aud": "web-client",
  "exp": 1790000000,
  "iat": 1789996400,
  "email": "user@example.com",
  "name": "Example User"
}
```

Important claims:

| Claim | Meaning |
|---|---|
| `iss` | Issuer of the token. |
| `sub` | Subject identifier of the user. |
| `aud` | Intended audience. |
| `exp` | Expiration time. |
| `iat` | Issued-at time. |
| `auth_time` | Time of user authentication, when provided. |
| `nonce` | Value used to bind an authentication request to an ID Token and mitigate replay attacks. |

The example is illustrative. A real application must validate the token signature, issuer, audience, expiration, nonce where applicable, and other required protocol properties.

### OAuth 2.0 vs OpenID Connect

| OAuth 2.0 | OpenID Connect |
|---|---|
| Authorization framework. | Identity layer built on OAuth 2.0. |
| Grants access to protected resources. | Provides standardized user authentication. |
| Uses access tokens. | Uses ID Tokens and may also use access and refresh tokens. |
| Does not standardize user identity claims. | Defines standardized identity claims. |
| Uses scopes for delegated access. | Uses the `openid` scope and additional identity scopes. |

### Important Interview Point

An ID Token is intended for the client to understand the authenticated user. An Access Token is intended for a resource server to authorize API access. Do not use an ID Token as a replacement for an API access token.

---

# 4. JSON Web Token (JWT)

### What is JWT?

JSON Web Token is a compact format for representing claims between parties.

JWT is commonly used to carry authentication and authorization information between applications and APIs.

It is often used as an access token format, although OAuth 2.0 access tokens are not required to be JWTs.

### JWT Structure

A signed JWT generally contains three parts:

```text
Header.Payload.Signature
```

Example:

```text
eyJhbGciOiJSUzI1NiJ9
.
eyJzdWIiOiJ1c2VyLTEyMyJ9
.
signature-value
```

### 1. Header

Contains token metadata.

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "key-2026-01"
}
```

- `alg`: Signing algorithm.
- `typ`: Token type.
- `kid`: Identifier for the signing key.

### 2. Payload

Contains claims.

```json
{
  "sub": "user-123",
  "username": "sumit",
  "roles": ["ADMIN", "AUDITOR"],
  "iss": "https://identity.example.com",
  "aud": "governance-api",
  "iat": 1789996400,
  "exp": 1790000000
}
```

Common JWT claims:

| Claim | Purpose |
|---|---|
| `iss` | Token issuer. |
| `sub` | Subject or user identifier. |
| `aud` | Intended audience. |
| `exp` | Expiration time. |
| `iat` | Issued-at time. |
| `nbf` | Token is not valid before this time. |
| `jti` | Unique token identifier. |

Applications can also define custom claims such as roles, tenant IDs, and permissions.

### 3. Signature

The signature protects the integrity of the token.

For an RSA-signed JWT:

```text
Signature = Sign(
    Base64Url(Header) + "." + Base64Url(Payload),
    PrivateKey
)
```

The resource server verifies the signature using the corresponding public key.

### JWT Signing Algorithms

| Algorithm | Type | Description |
|---|---|---|
| HS256 | Symmetric | Uses a shared secret for signing and verification. |
| RS256 | Asymmetric | Uses an RSA private key for signing and a public key for verification. |
| ES256 | Asymmetric | Uses elliptic-curve cryptography for signing and verification. |
| EdDSA | Asymmetric | Uses Edwards-curve digital signatures, such as Ed25519. |

For distributed microservices, asymmetric signing is often useful because services can verify tokens using a public key without possessing the private signing key.

### JWT Is Not Encrypted by Default

A normal signed JWT is readable by anyone who obtains it.

Base64URL encoding is not encryption.

Never place sensitive information such as:

- Passwords.
- Database credentials.
- API secrets.
- Private keys.
- Sensitive personal data.

inside an ordinary signed JWT.

If confidentiality is required, use an appropriate encrypted token format or keep sensitive information on the server.

### JWT Advantages

- Stateless validation is possible.
- Easy to transfer between services.
- Supports standardized claims.
- Works well with distributed systems.
- Supports asymmetric signature verification.

### JWT Disadvantages

- Difficult to revoke immediately without additional infrastructure.
- Token size can grow with many claims.
- Stolen tokens can be reused until they expire or are otherwise invalidated.
- Authorization changes may not immediately appear in existing tokens.
- Key rotation and validation must be handled carefully.

### Important Interview Point

JWT is a token format, not an authentication protocol. OAuth 2.0 and OIDC define protocols and flows that may use JWTs.

---

# 5. Access Tokens and Refresh Tokens

### What is an Access Token?

An access token is a credential presented to a resource server to access protected APIs.

Example:

```http
GET /api/controls
Authorization: Bearer eyJhbGciOiJSUzI1NiJ9...
```

The resource server validates the token and checks whether the caller has the required permissions.

### What is a Refresh Token?

A refresh token is a credential used by a client to obtain a new access token without requiring the user to authenticate again.

Refresh tokens are generally longer-lived and more sensitive than access tokens.

### Access Token vs Refresh Token

| Access Token | Refresh Token |
|---|---|
| Used to call protected APIs. | Used to obtain new access tokens. |
| Shorter lifetime. | Usually longer lifetime. |
| Sent to resource servers. | Sent only to the authorization server's token endpoint. |
| May be a JWT or opaque token. | Often an opaque, high-entropy credential. |
| Should be exposed to as few components as possible. | Requires particularly strong protection. |

### Token Lifecycle

```text
           User Login
               |
               v
       Identity Provider
               |
               v
       Access + Refresh Token
               |
               v
         Call Protected API
               |
               v
        Access Token Expires
               |
               v
       Use Refresh Token
               |
               v
       Authorization Server
               |
               v
        New Access Token
               |
               v
          Continue API Calls
```

### Refresh Token Rotation

Refresh token rotation means that when a refresh token is used, the authorization server issues a new refresh token and invalidates the previous one.

Example:

```text
Refresh Token R1
       |
       v
Token Refresh Request
       |
       v
New Access Token + Refresh Token R2
       |
       v
Invalidate R1
```

If an already-used refresh token is presented again, the authorization server can detect possible token theft and revoke the associated token family or session.

### Secure Token Storage

Token storage depends on the client architecture.

**Browser applications:**

- Avoid storing long-lived sensitive credentials in localStorage where possible because JavaScript can access them.
- Consider a Backend-for-Frontend (BFF) architecture with server-managed tokens and secure session cookies.
- If using cookies, configure Secure, HttpOnly, SameSite, and CSRF protections appropriately.
- Keep access tokens short-lived and minimize their exposure.

**Mobile applications:**

- Use operating-system-provided secure storage.
- Use Authorization Code Flow with PKCE.
- Avoid embedding client secrets in the mobile application.

**Backend services:**

- Protect credentials using a secrets manager.
- Prefer workload identity or strong client authentication.
- Restrict token permissions and lifetime.

### Important Interview Point

Access tokens should be used for API access. Refresh tokens should never be sent to ordinary resource APIs.

---

# 6. Token Expiration

### What is Token Expiration?

Token expiration defines how long a token remains valid.

JWT commonly uses the `exp` claim to represent its expiration time.

Example:

```json
{
  "sub": "user-123",
  "iat": 1789996400,
  "exp": 1789997300
}
```

The token should be rejected after its expiration time, allowing for only a small, carefully configured clock-skew tolerance where necessary.

### Why Token Expiration Is Important

Without expiration:

- Stolen tokens may remain usable indefinitely.
- Compromised sessions are harder to contain.
- Old permissions may remain valid.
- Security incidents have a larger impact.

### Access Token vs Refresh Token Lifetime

An illustrative policy might be:

| Token | Example Lifetime |
|---|---|
| Access Token | 5–15 minutes |
| Refresh Token | Several days or weeks |
| Browser Session | Based on idle and absolute session policies |

These are examples, not universal requirements. The correct lifetime depends on risk, usability, device type, and organizational policy.

### Expiration Validation

A resource server should validate:

- Token signature.
- Expiration (`exp`).
- Not-before (`nbf`), when present.
- Issuer (`iss`).
- Audience (`aud`).
- Allowed signing algorithm.
- Required claims.

### Clock Skew

Different servers may have slightly different system times.

For example:

```text
Authorization Server: 10:00:00
Resource Server:      10:00:04
```

A small clock-skew allowance can prevent valid tokens from being rejected due to minor time differences.

However, excessive clock-skew tolerance weakens expiration enforcement.

### Important Interview Point

A token's expiration is a security boundary. Do not accept expired tokens simply because the application can decode them.

---

# 7. Token Revocation

### What is Token Revocation?

Token revocation is the process of invalidating a token or session before its natural expiration.

It is important when:

- A user logs out.
- A device is lost.
- A refresh token is compromised.
- An employee leaves the organization.
- A user's permissions are removed.
- A security incident occurs.

### Why JWT Revocation Is Difficult

JWT access tokens are often validated locally using their signature and claims.

The resource server may not contact the authorization server for every request.

Therefore, a previously issued JWT can remain valid until expiration even after a user logs out or loses permissions.

### Common Revocation Strategies

#### 1. Short-Lived Access Tokens

Use short access-token lifetimes to limit the time a compromised token can be reused.

Advantage:
- Simple.
- No per-request token lookup required.

Disadvantage:
- Revocation is not immediate.

#### 2. Token Denylist

Maintain a list of revoked token identifiers, such as JWT `jti` values.

```text
Request
   |
   v
Validate JWT Signature
   |
   v
Check Expiration
   |
   v
Check Redis Denylist
   |
   +---- Revoked ----> Reject
   |
   +---- Valid ------> Continue
```

The denylist entry should generally expire when the corresponding token would no longer be valid.

Advantage:
- Supports early revocation.

Disadvantage:
- Adds shared-state lookup and operational complexity.

#### 3. Refresh Token Revocation

The authorization server invalidates the refresh token or its token family.

This prevents the client from obtaining additional access tokens using that credential.

Existing access tokens may remain valid until expiration unless an additional revocation mechanism is implemented.

#### 4. Token Introspection

For opaque tokens, a resource server can call the authorization server's introspection endpoint to check whether the token is currently active.

The authorization server can return information such as:

- Whether the token is active.
- Subject.
- Scope.
- Expiration.
- Client information.

This provides centralized validation but introduces network dependency and latency.

#### 5. Signing Key Rotation

If a signing key is compromised, the issuer may remove or stop trusting that key.

This can invalidate tokens signed by that key, depending on the resource servers' key-distribution and caching behavior.

### Logout vs Token Revocation

Logging out from a frontend does not automatically invalidate a JWT.

A secure logout process should:

1. Clear local application state.
2. Invalidate the server-side session or refresh token.
3. Clear authentication cookies.
4. Revoke relevant credentials where supported.
5. Prevent further use of compromised sessions.

### Important Interview Point

JWT expiration and revocation are different. Expiration is time-based invalidation; revocation is deliberate invalidation before expiration.

---

# 8. Role-Based Access Control (RBAC)

### What is RBAC?

Role-Based Access Control is an authorization model in which permissions are assigned to roles, and users are assigned to those roles.

Users inherit permissions through their assigned roles.

### Example

Consider an enterprise compliance application:

```text
                 Roles
                   |
        +----------+----------+
        |          |          |
        v          v          v
      ADMIN     AUDITOR    MANAGER
        |          |          |
        v          v          v
     Manage      View       Approve
     Users       Reports    Controls
```

### RBAC Components

- User.
- Role.
- Permission.
- Resource.
- Operation.

Example permission:

```text
CONTROL_READ
CONTROL_CREATE
CONTROL_UPDATE
CONTROL_DELETE
AUDIT_REPORT_READ
USER_MANAGE
```

### Database Design

A common relational model:

```text
users
-----
id
username
email

roles
-----
id
role_name

permissions
-----------
id
permission_name

user_roles
----------
user_id
role_id

role_permissions
----------------
role_id
permission_id
```

This is a many-to-many relationship between users and roles, and between roles and permissions.

### RBAC Advantages

- Simple to understand.
- Easy to manage in enterprise applications.
- Centralized permission assignment.
- Supports separation of duties.
- Reduces repeated permission configuration.

### RBAC Limitations

Traditional RBAC may become difficult when access depends on:

- Resource ownership.
- Department.
- Geographic region.
- Time.
- Data classification.
- Transaction amount.
- Tenant or organization.

For these scenarios, ABAC or resource-level authorization can complement RBAC.

### Spring Security Example

```java
@PreAuthorize("hasRole('ADMIN')")
@PostMapping("/users")
public User createUser(@RequestBody UserRequest request) {
    return userService.createUser(request);
}
```

By default, Spring Security's `hasRole("ADMIN")` checks for the authority `ROLE_ADMIN`.

### Important Interview Point

RBAC answers which operations a role can perform. It may need additional object-level checks to determine which specific records the user can access.

---

# 9. Attribute-Based Access Control (ABAC)

### What is ABAC?

Attribute-Based Access Control is an authorization model that makes access decisions using attributes associated with:

- User.
- Resource.
- Action.
- Environment.

Unlike basic RBAC, ABAC can make fine-grained decisions based on contextual information.

### Example Scenario

An auditor may access a compliance control only when:

- The user belongs to the same business unit.
- The control belongs to the user's authorized tenant.
- The user's role permits reading controls.
- The resource is not restricted.
- The current environment satisfies the security policy.

### ABAC Components

| Attribute Type | Example |
|---|---|
| Subject Attributes | User ID, role, department, tenant |
| Resource Attributes | Control ID, owner, classification |
| Action Attributes | Read, update, approve, delete |
| Environment Attributes | Time, location, device posture |

### ABAC Policy Example

```text
ALLOW access IF:

user.role == "AUDITOR"
AND user.department == resource.department
AND user.tenantId == resource.tenantId
AND action == "READ"
AND resource.classification != "RESTRICTED"
```

### RBAC vs ABAC

| RBAC | ABAC |
|---|---|
| Access depends mainly on assigned roles. | Access depends on attributes and policy conditions. |
| Easier to implement. | More flexible and expressive. |
| Suitable for role-based permissions. | Suitable for contextual and fine-grained authorization. |
| Can lead to many roles for complex policies. | Can reduce role explosion but requires policy management. |

### Spring Boot ABAC Example

```java
@PreAuthorize(
    "@authorizationService.canReadControl(authentication, #controlId)"
)
@GetMapping("/controls/{controlId}")
public Control getControl(@PathVariable Long controlId) {
    return controlService.getControl(controlId);
}
```

Authorization service:

```java
@Service
public class AuthorizationService {

    public boolean canReadControl(
            Authentication authentication,
            Long controlId) {

        UserPrincipal principal =
            (UserPrincipal) authentication.getPrincipal();

        return controlRepository.existsByIdAndTenantId(
            controlId,
            principal.getTenantId()
        );
    }
}
```

This is a simplified example. A production implementation should also check the required role or permission, resource ownership, department restrictions, and other applicable policies.

### Important Interview Point

RBAC is role-oriented. ABAC is attribute- and policy-oriented. Enterprise applications often combine both.

---

# 10. Single Sign-On (SSO)

### What is SSO?

Single Sign-On allows users to authenticate once through a central Identity Provider and access multiple connected applications without repeatedly entering credentials.

### Real-World Example

An employee uses a company account to access:

- HR application.
- Payroll application.
- Telecom Governance platform.
- Internal dashboards.
- Document management system.

Instead of maintaining separate passwords for every application, all applications rely on a common Identity Provider.

### SSO Architecture

```text
                 Employee
                     |
                     v
              Application A
                     |
                     v
              Identity Provider
                     |
              User Authentication
                     |
              Central SSO Session
                     |
          +----------+----------+
          |          |          |
          v          v          v
       App A       App B       App C
          |          |          |
          v          v          v
       Access     Access     Access
       Granted    Granted    Granted
```

### SSO Flow

1. User opens Application A.
2. Application A redirects the user to the Identity Provider.
3. User authenticates with the Identity Provider.
4. The Identity Provider establishes an SSO session.
5. The Identity Provider returns an authentication response.
6. Application A validates the response and creates its local application session.
7. User opens Application B.
8. Application B redirects the user to the same Identity Provider.
9. The existing IdP session may allow authentication without another credential prompt.

The user may still be asked for MFA or reauthentication based on security policy.

### Benefits of SSO

- Better user experience.
- Centralized authentication.
- Reduced password reuse.
- Centralized identity lifecycle management.
- Easier enforcement of MFA.
- Centralized authentication auditing.

### SSO Risks

If an Identity Provider account is compromised, multiple connected applications may be affected.

Therefore, SSO must be combined with:

- MFA.
- Strong authentication policies.
- Secure session management.
- Application-specific authorization.
- Conditional access.
- Audit logging.

### Important Interview Point

SSO centralizes authentication. It does not mean every authenticated user automatically receives access to every connected application.

Each application must still enforce authorization.

---

# 11. Security Assertion Markup Language (SAML)

### What is SAML?

SAML is an XML-based standard used to exchange authentication and authorization-related information between an Identity Provider and a Service Provider.

It is widely used in enterprise SSO integrations.

### SAML Components

| Component | Responsibility |
|---|---|
| Identity Provider (IdP) | Authenticates users and generates SAML assertions. |
| Service Provider (SP) | Application that trusts the IdP and consumes SAML assertions. |
| SAML Assertion | XML document containing identity and authentication information. |
| Metadata | Describes an IdP or SP, including endpoints and certificates. |

### SAML SSO Flow

```text
               User
                 |
                 v
           Service Provider
                 |
                 | Redirect / SAML Request
                 v
          Identity Provider
                 |
                 | User Authentication
                 |
                 v
          SAML Response
                 |
                 v
           Service Provider
                 |
                 | Validate Signature,
                 | Conditions and Audience
                 v
           Create Session
                 |
                 v
            Access Granted
```

### Important SAML Elements

A SAML response may contain:

- Issuer.
- Subject.
- NameID.
- Authentication statement.
- Attribute statements.
- Audience restriction.
- Validity conditions.
- Digital signature.

### Example Use Case

A company uses Microsoft Entra ID as its Identity Provider.

Employees access an internal Spring Boot application.

The application acts as a Service Provider and accepts a signed SAML assertion after validating:

1. Signature.
2. Trusted issuer.
3. Audience.
4. Destination and recipient.
5. Assertion time conditions.
6. InResponseTo correlation, when applicable.
7. Replay protections.

### SAML vs OIDC

| SAML | OIDC |
|---|---|
| XML-based protocol. | JSON-based identity layer over OAuth 2.0. |
| Uses SAML assertions. | Uses ID Tokens, commonly JWTs. |
| Common in traditional enterprise SSO. | Common in modern web and mobile applications. |
| Often browser-based SSO. | Supports modern application and API ecosystems. |
| Uses XML signatures and encryption mechanisms. | Uses JWT signing and related token mechanisms. |

### Important Interview Point

SAML and OIDC both support enterprise identity federation and SSO. SAML is XML-based, while OIDC is based on OAuth 2.0 and commonly uses JSON Web Tokens.

---

# 12. LDAP

### What is LDAP?

LDAP stands for Lightweight Directory Access Protocol.

It is a protocol used to access and manage directory information over a network.

Organizations use LDAP to store and retrieve information about:

- Employees.
- Groups.
- Organizational units.
- User accounts.
- Access-related attributes.
- Computers and services.

LDAP is commonly used for centralized enterprise authentication and directory lookup.

### LDAP Directory Structure

LDAP stores information in a hierarchical directory.

Example:

```text
                    dc=example,dc=com
                            |
                 +----------+----------+
                 |                     |
                 v                     v
             ou=Users              ou=Groups
                 |                     |
          +------+-----+          +----+-----+
          |            |          |          |
          v            v          v          v
       uid=101      uid=102    Admins     Auditors
```

### Important LDAP Terms

| Term | Meaning |
|---|---|
| DN | Distinguished Name; uniquely identifies an entry in the directory. |
| CN | Common Name. |
| OU | Organizational Unit. |
| DC | Domain Component. |
| UID | User identifier. |
| Bind | Operation used to authenticate to an LDAP server. |
| Search | Retrieves directory entries matching a filter. |
| Base DN | Starting point for a directory search. |

Example DN:

```text
uid=sumit,ou=users,dc=example,dc=com
```

### LDAP Authentication Flow

1. Application receives login credentials.
2. Application connects securely to the LDAP server.
3. Application performs an LDAP bind using the appropriate authentication mechanism.
4. LDAP validates the credentials.
5. Application retrieves user and group information.
6. Application maps directory groups to application authorities.
7. Application creates its own authenticated session or token.

### LDAP Security

- Use LDAPS or StartTLS to protect communication.
- Avoid anonymous access where it is not required.
- Apply least-privilege directory permissions.
- Restrict access to sensitive directory attributes.
- Protect service-account credentials.
- Monitor authentication failures.

### Important Interview Point

LDAP is a directory access protocol, not an SSO protocol. It is often used by an Identity Provider or application to retrieve identity information and authenticate users.

---

# 13. Active Directory

### What is Active Directory?

Microsoft Active Directory Domain Services (AD DS) is a directory service used by organizations to manage users, computers, groups, and access within a Windows domain environment.

It provides centralized identity and resource management.

### Active Directory Capabilities

- Centralized user management.
- Computer and device management.
- Group management.
- Domain authentication.
- Group Policy.
- Kerberos-based authentication.
- LDAP directory access.
- Access control through security groups.

### Active Directory Architecture

```text
                 Organization
                       |
                       v
                 Active Directory
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Users        Groups      Computers
          |            |            |
          +------------+------------+
                       |
                       v
                Domain Controller
                       |
             Authentication and
             Directory Services
```

### Important AD Components

| Component | Purpose |
|---|---|
| Domain | Administrative boundary for identities and resources. |
| Domain Controller | Server running AD DS services. |
| Forest | Highest-level logical AD structure. |
| Tree | Hierarchy of related domains. |
| Organizational Unit | Container for organizing directory objects. |
| Group Policy | Centralized configuration and security management. |
| Security Group | Groups users or computers for access control. |
| Kerberos | Network authentication protocol commonly used in AD environments. |

### LDAP vs Active Directory

| LDAP | Active Directory |
|---|---|
| Protocol for accessing directory information. | Directory service implementation and platform. |
| Defines operations such as bind and search. | Stores and manages identities and resources. |
| Can work with many directory products. | Exposes LDAP interfaces and other services. |
| Does not itself provide a complete enterprise directory platform. | Provides centralized enterprise identity management. |

### Active Directory vs Microsoft Entra ID

Microsoft Entra ID is Microsoft's cloud-based identity and access management service.

Active Directory Domain Services is traditionally used for on-premises domain identity and resource management.

Organizations may integrate on-premises AD with Entra ID to support hybrid identity environments.

### Important Interview Point

LDAP is a protocol, Active Directory is a directory service, and Microsoft Entra ID is a cloud identity platform. They are related but not interchangeable.

---

# 14. Identity Providers (IdP)

### What is an Identity Provider?

An Identity Provider is a system that authenticates users and provides identity information or authentication assertions to connected applications.

Examples:

- Keycloak.
- Okta.
- Microsoft Entra ID.
- Auth0.
- Google Identity.
- Ping Identity.

### Responsibilities of an IdP

1. User authentication.
2. Password and credential management.
3. MFA.
4. SSO.
5. Token issuance.
6. Identity federation.
7. User and group management.
8. Identity lifecycle management.
9. Authentication auditing.
10. Conditional access policies, where supported.

### IdP vs Application

| Identity Provider | Application |
|---|---|
| Authenticates the user. | Provides business functionality. |
| Issues tokens or assertions. | Validates tokens or assertions. |
| Manages identity lifecycle. | Enforces application permissions. |
| Supports SSO and federation. | Creates application sessions and authorizes operations. |

### Example: Keycloak

Keycloak is an open-source identity and access management solution.

It supports:

- OAuth 2.0.
- OpenID Connect.
- SAML.
- SSO.
- Identity federation.
- LDAP integration.
- Active Directory integration.
- User and role management.
- Identity brokering.

### Keycloak Architecture

```text
                 React Frontend
                       |
                       v
                 Keycloak IdP
                       |
               User Authentication
                       |
                       v
                 Access Token
                       |
                       v
              Spring Boot Backend
                       |
                Validate Token
                       |
                       v
                Authorization
                       |
                       v
                  API Access
```

### Important Interview Point

The Identity Provider manages authentication and identity. The application remains responsible for enforcing its own business authorization rules.

---

# 15. Spring Security

### What is Spring Security?

Spring Security is a framework that provides authentication, authorization, and protection against common web security attacks in Spring applications.

It is commonly used to secure:

- Spring Boot REST APIs.
- Web applications.
- Microservices.
- OAuth 2.0 resource servers.
- OIDC login applications.
- LDAP-integrated applications.

### Main Spring Security Components

| Component | Responsibility |
|---|---|
| SecurityFilterChain | Defines the security filters and request security rules. |
| DelegatingFilterProxy | Bridges the servlet container and Spring Security filter infrastructure. |
| Authentication | Represents the authenticated identity and authorities. |
| SecurityContext | Stores the current security information. |
| SecurityContextHolder | Provides access to the current SecurityContext. |
| AuthenticationManager | Coordinates authentication. |
| AuthenticationProvider | Performs a particular authentication mechanism. |
| UserDetailsService | Loads user details for username/password authentication. |
| PasswordEncoder | Hashes and verifies passwords. |
| AuthorizationManager | Makes authorization decisions. |
| GrantedAuthority | Represents an authority or permission. |

### Spring Security Request Flow

```text
             HTTP Request
                  |
                  v
          Servlet Filter Chain
                  |
                  v
          Spring Security Filters
                  |
                  v
        Authentication Processing
                  |
                  v
          AuthenticationManager
                  |
                  v
        AuthenticationProvider
                  |
                  v
        SecurityContext Created
                  |
                  v
          Authorization Check
                  |
             +----+----+
             |         |
          Allowed    Denied
             |         |
             v         v
        Controller   HTTP 403
             |
             v
          Response
```

### Important Security Filters

Common filters include:

- `SecurityContextHolderFilter`.
- `UsernamePasswordAuthenticationFilter`.
- `BasicAuthenticationFilter`.
- `BearerTokenAuthenticationFilter`.
- `ExceptionTranslationFilter`.
- `AuthorizationFilter`.

The exact filters and their ordering depend on the configured authentication mechanisms and Spring Security version.

### Basic Spring Security Configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http)
            throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**")
                    .hasRole("ADMIN")
                .requestMatchers("/api/audit/**")
                    .hasAnyRole("ADMIN", "AUDITOR")
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }
}
```

This example demonstrates authorization rules and HTTP Basic authentication. For production applications, select an authentication mechanism appropriate to the architecture, such as OIDC login or JWT-based resource-server authentication, and configure HTTPS.

### Password Encoding

Spring Security provides the `PasswordEncoder` abstraction.

```java
@Bean
PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

Registration:

```java
String encodedPassword =
    passwordEncoder.encode(request.getPassword());

user.setPassword(encodedPassword);
userRepository.save(user);
```

Login verification:

```java
boolean valid =
    passwordEncoder.matches(
        request.getPassword(),
        user.getPassword()
    );
```

Passwords should never be stored in plain text or encrypted using a reversible encryption mechanism as a substitute for password hashing.

---

# 16. Spring Security with JWT

### What is a Resource Server?

A resource server hosts protected APIs and validates access tokens presented by clients.

In a microservices architecture, multiple Spring Boot services may act as resource servers.

### Architecture

```text
                 React Frontend
                       |
                       v
                 Keycloak IdP
                       |
                 User Login
                       |
                       v
                  JWT Token
                       |
                       v
                  API Gateway
                       |
                       v
               Spring Boot Service
                       |
                       v
                JWT Validation
                       |
                       v
              Authorization Checks
                       |
                       v
                  Controller
```

### Add Dependencies

For a Spring Boot project, include the OAuth 2.0 resource-server starter.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

### Application Configuration

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://identity.example.com/realms/company
```

Spring Security can discover the issuer's metadata and signing keys using the configured issuer URI.

The Identity Provider must publish appropriate OIDC metadata and signing keys.

### Security Configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http)
            throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**")
                    .hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(Customizer.withDefaults())
            );

        return http.build();
    }
}
```

This is a simplified stateless bearer-token configuration. For a cookie-authenticated browser application, configure CSRF protection appropriately instead of blindly disabling it.

### JWT Validation Responsibilities

Spring Security resource-server support can validate:

1. Signature.
2. Issuer.
3. Expiration.
4. Not-before time.
5. Additional configured validators.

Audience validation should also be configured for the intended API when required. Do not assume that validating the issuer alone ensures the token was issued for your particular service.

### Mapping JWT Roles to Spring Authorities

An Identity Provider may issue roles inside a custom claim.

Example payload:

```json
{
  "sub": "user-123",
  "realm_access": {
    "roles": ["ADMIN", "AUDITOR"]
  }
}
```

Spring Security does not automatically map every custom role structure to `ROLE_` authorities.

A custom `JwtAuthenticationConverter` can map the required claims.

Conceptual implementation:

```java
@Bean
JwtAuthenticationConverter jwtAuthenticationConverter() {

    JwtGrantedAuthoritiesConverter authoritiesConverter =
        new JwtGrantedAuthoritiesConverter();

    authoritiesConverter.setAuthoritiesClaimName("roles");
    authoritiesConverter.setAuthorityPrefix("ROLE_");

    JwtAuthenticationConverter converter =
        new JwtAuthenticationConverter();

    converter.setJwtGrantedAuthoritiesConverter(
        authoritiesConverter
    );

    return converter;
}
```

Connect it to the resource-server configuration:

```java
.oauth2ResourceServer(oauth2 -> oauth2
    .jwt(jwt -> jwt
        .jwtAuthenticationConverter(
            jwtAuthenticationConverter()
        )
    )
)
```

The converter above assumes the JWT contains a top-level `roles` claim. If the provider nests roles under `realm_access.roles`, implement a custom converter to extract that nested structure.

---

# 17. Method-Level Security

### What is Method-Level Security?

Method-level security protects individual Java methods based on roles, authorities, or custom authorization conditions.

Instead of securing only URL patterns, developers can enforce authorization directly on service methods.

It is especially useful when multiple controllers or internal components call the same business service.

### Enable Method Security

```java
@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {
}
```

### 1. `@PreAuthorize`

Checks authorization before executing a method.

```java
@Service
public class UserService {

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteUser(Long userId) {
        // Delete user
    }
}
```

### 2. `@PostAuthorize`

Checks authorization after the method executes.

It can inspect the returned object.

```java
@PostAuthorize(
    "returnObject.ownerUsername == authentication.name"
)
public Document getDocument(Long id) {
    return documentRepository.findById(id)
        .orElseThrow();
}
```

Use it carefully because the method executes before the authorization decision. For sensitive operations, prefer checking access before retrieving or exposing protected information.

### 3. `@Secured`

Restricts access based on configured authorities.

```java
@Secured("ROLE_ADMIN")
public void deleteControl(Long id) {
    // Delete control
}
```

Enable secured annotations if using them:

```java
@EnableMethodSecurity(securedEnabled = true)
```

### 4. `@RolesAllowed`

Uses the JSR-250 annotation model.

```java
@RolesAllowed({"ADMIN", "MANAGER"})
public void approveControl(Long controlId) {
    // Approve control
}
```

Enable JSR-250 annotations:

```java
@EnableMethodSecurity(jsr250Enabled = true)
```

### 5. `@PreFilter`

Filters elements from a collection or array before method execution.

```java
@PreFilter(
    "filterObject.owner == authentication.name"
)
public void updateDocuments(List<Document> documents) {
    // Update authorized documents
}
```

### 6. `@PostFilter`

Filters returned collection elements based on authorization rules.

```java
@PostFilter(
    "filterObject.owner == authentication.name"
)
public List<Document> getDocuments() {
    return documentRepository.findAll();
}
```

Use these filtering annotations carefully with large datasets. Filtering after fetching records can create performance and information-exposure problems. Database-level filtering is usually preferable for large collections.

### `hasRole()` vs `hasAuthority()`

| `hasRole()` | `hasAuthority()` |
|---|---|
| Convenient for role-based checks. | Checks an exact authority string. |
| Adds the `ROLE_` prefix by default. | Does not add a prefix. |
| `hasRole("ADMIN")` checks `ROLE_ADMIN`. | `hasAuthority("CONTROL_READ")` checks `CONTROL_READ`. |

Example:

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) {
}
```

```java
@PreAuthorize("hasAuthority('CONTROL_READ')")
public List<Control> getControls() {
    return controlRepository.findAll();
}
```

### Important Interview Point

Method-level security is usually implemented through Spring AOP proxies. Self-invocation, where a method in a class calls another secured method on the same instance, can bypass proxy-based interception. Design service boundaries accordingly.

---

# 18. OAuth 2.0 and OIDC in a React + Spring Boot Application

Consider an enterprise application with:

- React frontend.
- Spring Boot backend.
- Keycloak Identity Provider.
- PostgreSQL.
- Multiple microservices.

### Architecture

```text
                  User
                   |
                   v
              React App
                   |
                   | Authorization Code + PKCE
                   v
              Keycloak IdP
                   |
                   | Authenticate User
                   |
                   v
              Authorization Code
                   |
                   v
             Token Endpoint
                   |
                   v
             Access Token
                   |
                   v
              API Gateway
                   |
                   v
          Spring Boot Resource Server
                   |
                   | Validate Token
                   |
                   v
           Check Roles / Permissions
                   |
                   v
              Business Logic
                   |
                   v
               PostgreSQL
```

### End-to-End Authentication Flow

1. User opens the React application.
2. React redirects the user to Keycloak.
3. Keycloak authenticates the user.
4. Keycloak returns an authorization code.
5. The client exchanges the code using PKCE.
6. The application obtains an access token and, where applicable, an ID Token and refresh token.
7. The client calls Spring Boot APIs using the access token.
8. Spring Security validates the access token.
9. The service extracts the authenticated identity and authorities.
10. Method-level security and business authorization are applied.
11. The API returns the authorized response.

### Example Protected API

```java
@RestController
@RequestMapping("/api/controls")
public class ControlController {

    private final ControlService controlService;

    public ControlController(ControlService controlService) {
        this.controlService = controlService;
    }

    @GetMapping
    @PreAuthorize("hasAuthority('CONTROL_READ')")
    public List<Control> getControls() {
        return controlService.getControls();
    }
}
```

The token must contain an authority that Spring Security maps to `CONTROL_READ`.

For a particular control record, the service should additionally enforce tenant-level and object-level authorization.

---

# 19. IAM in Microservices Architecture

In a microservices environment, authentication and authorization must work across multiple services.

### Common Architecture

```text
                   React Frontend
                         |
                         v
                   API Gateway
                         |
                         v
                  Identity Provider
                         |
                         v
                    Access Token
                         |
              +----------+----------+
              |                     |
              v                     v
         User Service          Control Service
              |                     |
              v                     v
          User DB               Control DB
              |                     |
              +----------+----------+
                         |
                         v
                    Audit Service
```

### Common IAM Patterns

#### 1. Centralized Authentication

Use a central Identity Provider for login, token issuance, SSO, and identity federation.

#### 2. Distributed Authorization

Each service validates the access token and enforces its own resource permissions.

#### 3. API Gateway Authentication

The API Gateway can perform initial authentication checks, rate limiting, and request routing.

However, backend services should not blindly trust forwarded identity headers. They must receive authenticated identity information through a trusted mechanism and enforce their own authorization boundaries.

#### 4. Service-to-Service Authentication

Microservices can use:

- OAuth 2.0 Client Credentials.
- Mutual TLS.
- Workload identity.
- Service mesh identity.

Use service identities rather than reusing a human user's password or long-lived credentials.

#### 5. Centralized Audit Logging

Record security-relevant events:

- Successful login.
- Failed login.
- Token validation failure.
- Permission denied.
- Role changes.
- Account deactivation.
- Sensitive administrative operations.

Do not log access tokens, refresh tokens, passwords, or private keys.

---

# 20. Common IAM Security Best Practices

1. Use a trusted Identity Provider.
2. Prefer OIDC for modern application authentication where appropriate.
3. Use Authorization Code Flow with PKCE for browser and mobile clients.
4. Use Client Credentials for machine-to-machine access.
5. Validate JWT signatures and all relevant claims.
6. Validate issuer and audience.
7. Use short-lived access tokens.
8. Protect refresh tokens and rotate them where supported.
9. Implement token revocation and session invalidation strategies.
10. Use MFA for sensitive accounts and operations.
11. Apply RBAC for standard organizational permissions.
12. Use ABAC or resource-level checks for contextual authorization.
13. Enforce authorization in backend services.
14. Use least privilege.
15. Separate human identities from service identities.
16. Secure SSO integrations and redirect URIs.
17. Use secure cookies where cookie-based sessions are employed.
18. Protect LDAP and directory communication with TLS.
19. Rotate signing keys and client credentials.
20. Audit authentication and authorization events.

---

# 21. Common IAM Mistakes

| Mistake | Risk | Correct Approach |
|---|---|---|
| Treating OAuth 2.0 as authentication | Incorrect identity assumptions | Use OIDC for standardized user authentication |
| Using ID Token for API authorization | Incorrect token usage | Use an appropriate access token |
| Accepting JWT without signature validation | Token forgery | Verify signature and required claims |
| Not checking audience | Token accepted by unintended API | Validate `aud` |
| Using long-lived access tokens | Larger compromise window | Use appropriate short-lived tokens |
| Storing refresh tokens carelessly | Long-term account compromise | Secure storage and refresh-token rotation |
| Assuming JWT logout invalidates tokens | Stolen token may remain usable | Revoke sessions/tokens or use additional invalidation controls |
| Trusting frontend role checks | Unauthorized API access | Enforce authorization on the backend |
| Using only RBAC for complex data access | IDOR and cross-tenant access | Add object-level and tenant-level authorization |
| Trusting arbitrary redirect URIs | OAuth authorization-code theft | Strict redirect URI registration |
| Using wildcard token audiences | Token misuse | Restrict tokens to intended APIs |
| Sharing service credentials | Excessive access and poor accountability | Separate service identities |
| Using LDAP without TLS | Credential exposure | LDAPS or StartTLS |
| Confusing SSO with authorization | Over-permissioned users | Enforce application-specific access policies |

---

# 22. SDE-2 Interview Questions and Answers

### Q1. What is IAM?

IAM is the process of managing digital identities and controlling access to applications and resources.

It includes authentication, authorization, user lifecycle management, SSO, token management, and access auditing.

### Q2. What is the difference between OAuth 2.0 and OIDC?

OAuth 2.0 is an authorization framework used to grant access to protected resources.

OIDC is an identity layer built on OAuth 2.0 that provides standardized user authentication through ID Tokens and identity claims.

### Q3. What is JWT?

JWT is a compact token format containing claims.

A signed JWT generally contains a header, payload, and signature. The signature protects integrity, but a normal signed JWT is not encrypted.

### Q4. What is the difference between access and refresh tokens?

An access token is used to call protected APIs.

A refresh token is used to obtain new access tokens from the authorization server.

Access tokens should generally have shorter lifetimes, while refresh tokens require stronger protection and controlled rotation.

### Q5. How do you validate a JWT in Spring Boot?

I configure Spring Security as an OAuth 2.0 resource server.

I configure the trusted issuer or signing keys, and ensure the application validates the signature, expiration, issuer, audience, and other required claims.

I also map token authorities to Spring Security permissions.

### Q6. What happens when a JWT expires?

The resource server rejects the expired access token.

The client may request a new access token using a valid refresh token. If the refresh token is expired or revoked, the user may need to authenticate again.

### Q7. How do you revoke a JWT before expiration?

JWTs validated locally cannot automatically know that they have been revoked.

Possible approaches include:

- Short-lived access tokens.
- A Redis-backed token denylist.
- Refresh-token revocation.
- Token introspection for opaque tokens.
- Signing-key rotation when a signing key is compromised.

### Q8. What is the difference between RBAC and ABAC?

RBAC makes authorization decisions mainly based on roles.

ABAC makes authorization decisions based on attributes such as user department, tenant, resource owner, action, and environment.

I would use RBAC for standard permissions and ABAC or resource-level checks for contextual access decisions.

### Q9. What is SSO?

SSO allows users to authenticate through a central Identity Provider and access multiple connected applications without repeatedly entering credentials.

Each application still enforces its own authorization rules.

### Q10. What is SAML?

SAML is an XML-based standard used to exchange authentication and identity assertions between an Identity Provider and a Service Provider.

It is widely used for enterprise SSO.

### Q11. What is the difference between LDAP and Active Directory?

LDAP is a protocol used to access directory information.

Active Directory is Microsoft's directory service that manages users, groups, computers, and domain resources. Active Directory supports LDAP interfaces.

### Q12. What is an Identity Provider?

An Identity Provider authenticates users and provides identity information or authentication tokens/assertions to connected applications.

Examples include Keycloak, Okta, Microsoft Entra ID, and Auth0.

### Q13. What is the difference between authentication and authorization in Spring Security?

Authentication establishes the identity of the user and creates an authenticated `Authentication` object.

Authorization checks whether the authenticated identity has the required authorities or permissions to access a URL, method, or resource.

### Q14. What is the difference between `hasRole()` and `hasAuthority()`?

`hasRole("ADMIN")` normally checks for `ROLE_ADMIN`.

`hasAuthority("CONTROL_READ")` checks for the exact authority `CONTROL_READ`.

### Q15. Why do we need method-level security?

URL-level security protects API endpoints, but the same business method may be called from multiple places.

Method-level security provides authorization at the service or method boundary, helping protect sensitive business operations regardless of the caller.

### Q16. What is the difference between ID Token and Access Token?

An ID Token communicates information about an authenticated user to the OIDC client.

An Access Token authorizes access to protected APIs.

They serve different audiences and purposes.

### Q17. How do microservices authenticate with each other?

I would use service identities and OAuth 2.0 Client Credentials, workload identity, or mutual TLS.

Each service should validate the calling identity and enforce the required permissions.

### Q18. What happens if the Identity Provider becomes unavailable?

The impact depends on the architecture.

- Existing locally validated JWTs may continue working until expiration if signing keys are cached and still trusted.
- New logins may fail.
- Refresh-token operations may fail.
- Opaque-token introspection may fail unless a safe caching or resilience strategy is available.

I would design appropriate timeouts, availability, monitoring, key caching, and failure behavior without accepting untrusted tokens.

---

# 23. Quick Revision Cheat Sheet

| Concept | One-Line Explanation |
|---|---|
| IAM | Manages identities and controls access to resources. |
| Authentication | Verifies who the user is. |
| Authorization | Determines what the user can access. |
| OAuth 2.0 | Authorization framework for delegated resource access. |
| OIDC | Identity layer built on OAuth 2.0. |
| JWT | Compact format for carrying claims. |
| Access Token | Credential used to access protected APIs. |
| Refresh Token | Credential used to obtain new access tokens. |
| Token Expiration | Defines when a token stops being valid. |
| Token Revocation | Invalidates a token before its expiration. |
| RBAC | Authorization based on roles. |
| ABAC | Authorization based on attributes and policies. |
| SSO | One authentication process for multiple applications. |
| SAML | XML-based identity federation and SSO standard. |
| LDAP | Protocol for accessing directory information. |
| Active Directory | Microsoft's enterprise directory service. |
| Identity Provider | System that authenticates users and issues identity information. |
| Spring Security | Spring framework for authentication and authorization. |
| Method-Level Security | Protects individual Java methods using authorization rules. |

---

# 24. SDE-2 IAM Checklist

Before releasing an enterprise Spring Boot application, verify:

- [ ] Authentication is integrated with a trusted Identity Provider.
- [ ] OAuth 2.0 flows are selected based on client type.
- [ ] Authorization Code Flow uses PKCE for public clients.
- [ ] Client Credentials is used for appropriate machine-to-machine access.
- [ ] OIDC ID Tokens and API access tokens are used for their intended purposes.
- [ ] JWT signatures are validated.
- [ ] Issuer and audience are validated.
- [ ] Expiration and not-before claims are checked.
- [ ] Access tokens have appropriate lifetimes.
- [ ] Refresh tokens are securely stored and rotated where supported.
- [ ] Logout and token revocation behavior are defined.
- [ ] RBAC permissions are implemented.
- [ ] Object-level authorization is enforced.
- [ ] Tenant isolation is enforced.
- [ ] Method-level security protects sensitive service operations.
- [ ] SSO integrations validate authentication responses correctly.
- [ ] Redirect URIs are strictly registered.
- [ ] LDAP and directory communication use TLS.
- [ ] Service identities have least-privilege permissions.
- [ ] Authentication and authorization events are audited.
- [ ] Credentials, tokens, and private keys are never exposed in logs.

**Final interview takeaway:** IAM is more than login functionality. It is a complete identity and access architecture. OAuth 2.0 handles delegated authorization, OIDC provides authentication, JWT can carry token claims, RBAC and ABAC enforce permissions, SSO centralizes login, and Spring Security applies these controls inside Java applications and microservices.

# 7.6 Enterprise Security Operations

Enterprise Security Operations focuses on protecting applications, infrastructure, data, credentials, and software supply chains throughout their lifecycle.

It covers how organizations securely manage secrets, encryption keys, certificates, dependencies, vulnerabilities, audit logs, and security incidents.

For a Java/Spring Boot microservices environment running on AWS and Kubernetes, security operations are essential because applications communicate with databases, Kafka, Redis, external APIs, cloud services, and other microservices.

## 1. Enterprise Security Operations Fundamentals

### What is Enterprise Security Operations?

Enterprise Security Operations is the continuous process of monitoring, detecting, preventing, and responding to security threats across an organization's technology environment.

It includes:

- Secrets management.
- Encryption and key management.
- Infrastructure security.
- Application security testing.
- Vulnerability management.
- Audit logging.
- Security incident response.
- Software supply-chain security.
- Compliance and governance.

### Security Operations Lifecycle

```text
          Identify Assets and Risks
                    |
                    v
             Apply Security
                    |
                    v
             Monitor Systems
                    |
                    v
             Detect Threats
                    |
                    v
          Investigate Incidents
                    |
                    v
          Contain and Remediate
                    |
                    v
             Recover Systems
                    |
                    v
          Improve Security Controls
```

### Example: Enterprise Microservices

Consider a Telecom Governance platform containing:

- Spring Boot microservices.
- PostgreSQL database.
- Kafka messaging.
- Redis cache.
- AWS S3.
- Kubernetes deployment.
- External enterprise integrations.

Security operations should ensure:

1. Database passwords are stored securely.
2. API credentials are not hardcoded.
3. Sensitive data is encrypted.
4. Services communicate over TLS.
5. Dependencies are scanned for vulnerabilities.
6. Security events are logged.
7. Production incidents are detected and investigated.
8. Encryption keys are rotated and access is controlled.

---

# 2. HashiCorp Vault

### What is HashiCorp Vault?

HashiCorp Vault is a secrets management and data protection platform used to securely store, access, generate, and manage sensitive information.

It helps organizations avoid storing secrets directly in application code, configuration files, container images, or source-control repositories.

### Why Do We Need Vault?

Consider a Spring Boot application connecting to PostgreSQL.

A developer might initially configure credentials in `application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/appdb
    username: admin
    password: admin123
```

This is dangerous if the configuration is committed to Git or included in a deployment artifact.

Instead, the application retrieves the database credentials from a centralized secrets management system.

### Vault Architecture

```text
                Spring Boot Service
                        |
                        | Authenticate
                        v
                 HashiCorp Vault
                        |
                 Authorization Policy
                        |
                        v
                  Secrets Engine
                        |
              +---------+---------+
              |                   |
              v                   v
         Database Secret     API Credentials
              |
              v
         PostgreSQL
```

### Vault Core Concepts

| Component | Responsibility |
|---|---|
| Secret | Sensitive information such as passwords, API keys, or certificates. |
| Secret Engine | Component that stores, generates, or manages secrets. |
| Authentication Method | Verifies the identity of a user or application. |
| Policy | Defines which paths and operations an identity can access. |
| Token | Credential used to access Vault APIs. |
| Lease | Time-bound grant associated with certain secrets. |
| Seal/Unseal | Controls access to Vault's encrypted storage. |
| Audit Device | Records Vault API requests and responses for auditing. |

### 2.1 Secret Engines

A secret engine manages secrets in a particular way.

Common examples:

**KV (Key-Value) Secret Engine**

Stores static secrets.

Example:

```text
secret/data/database
```

Possible data:

```json
{
  "username": "app_user",
  "password": "secure-password"
}
```

**Database Secret Engine**

Can generate dynamic database credentials.

Instead of storing one permanent database password, Vault can generate temporary credentials with defined permissions and expiration.

**PKI Secret Engine**

Can issue and manage certificates.

**Transit Secret Engine**

Provides encryption and decryption operations without requiring the application to directly manage the encryption keys.

### 2.2 Static vs Dynamic Secrets

| Static Secrets | Dynamic Secrets |
|---|---|
| Stored and reused until changed. | Generated when requested. |
| Require rotation management. | Can have automatic expiration and revocation. |
| Examples: fixed API keys. | Examples: temporary database credentials. |
| Greater risk if long-lived credentials are compromised. | Can reduce the exposure window. |

### 2.3 Dynamic Database Credentials

Example workflow:

1. Spring Boot authenticates with Vault.
2. Vault checks the application's policy.
3. Application requests database credentials.
4. Vault generates a temporary database username and password.
5. Vault returns credentials with a lease duration.
6. Application connects to PostgreSQL.
7. Credentials expire or are revoked according to the lease and database configuration.

```text
        Spring Boot Application
                  |
                  v
             HashiCorp Vault
                  |
          Database Secret Engine
                  |
                  v
         Generate Temporary User
                  |
                  v
          Username + Password
                  |
                  v
             PostgreSQL
                  |
                  v
            Lease Expires
                  |
                  v
         Credentials Revoked
```

The application must handle credential renewal or replacement without disrupting active database connections.

### 2.4 Authentication Methods

Vault supports several authentication methods:

- Kubernetes authentication.
- AWS IAM authentication.
- AppRole.
- LDAP.
- OIDC.
- Userpass.
- Cloud identity integrations.

For Kubernetes applications, Kubernetes authentication is often useful because workloads can authenticate using their service-account identity.

### 2.5 Vault Policies

Policies define what an identity can access.

Example HCL policy:

```hcl
path "secret/data/telecom/database" {
  capabilities = ["read"]
}

path "secret/data/telecom/payment-api" {
  capabilities = ["read"]
}
```

This policy allows reading only the specified paths.

A production policy should follow least privilege and avoid unnecessary wildcard access.

### 2.6 Vault Seal and Unseal

Vault protects its stored data using encryption.

When Vault starts in a sealed state, it cannot access its encrypted storage to serve normal requests.

An authorized unseal process makes the necessary key material available so Vault can access its data-encryption key.

Modern deployments may use an auto-unseal mechanism backed by a cloud KMS or HSM.

### 2.7 Vault Audit Logging

Vault can maintain audit logs for API requests and responses.

These logs help answer:

- Which identity accessed a secret?
- Which secret path was requested?
- When did the access happen?
- Was the request successful?
- Which operation was performed?

Vault audit logs use protections such as HMAC-based hashing for selected sensitive values. Audit logging must be enabled, monitored, and protected from tampering.

### 2.8 Vault in Spring Boot

Spring Cloud Vault provides integration between Spring applications and Vault.

A simplified configuration:

```yaml
spring:
  application:
    name: telecom-service

  cloud:
    vault:
      uri: https://vault.example.com
      authentication: KUBERNETES
      kubernetes:
        role: telecom-service
      kv:
        enabled: true
        backend: secret
        default-context: telecom-service
```

Exact properties and authentication setup depend on the Spring Cloud Vault version and deployment environment.

### Vault Advantages

- Centralized secrets management.
- Dynamic credentials.
- Secret rotation.
- Fine-grained policies.
- Audit logging.
- Certificate management.
- Encryption as a service.
- Integration with Kubernetes and cloud environments.

### Important Interview Point

Vault is not just a password storage system. It provides centralized secret lifecycle management, dynamic credential generation, access policies, auditing, and cryptographic services.

---

# 3. AWS Secrets Manager

### What is AWS Secrets Manager?

AWS Secrets Manager is a managed AWS service used to store, retrieve, rotate, and manage sensitive information such as:

- Database credentials.
- API keys.
- Application passwords.
- Third-party integration credentials.
- Other application secrets.

It integrates with AWS IAM and AWS Key Management Service (KMS).

### Why Do We Need AWS Secrets Manager?

Suppose a Spring Boot application deployed on AWS ECS or EKS needs to connect to Amazon RDS.

Instead of keeping database credentials in the application configuration, the application retrieves them from Secrets Manager using its assigned AWS identity.

### Architecture

```text
             Spring Boot Application
                       |
                       | IAM Role
                       v
              AWS Secrets Manager
                       |
                       v
                  AWS KMS
                       |
                 Encrypt Secret
                       |
                       v
                 Return Secret
                       |
                       v
                  Amazon RDS
```

### 3.1 Secret Lifecycle

AWS Secrets Manager supports:

1. Secret creation.
2. Secret storage.
3. Secret retrieval.
4. Secret versioning.
5. Secret rotation.
6. Access control through IAM.
7. Audit integration with AWS CloudTrail.

### 3.2 Secret Rotation

Secret rotation means periodically replacing a credential with a new one.

Example:

```text
           Current Database Password
                     |
                     v
              Rotation Process
                     |
                     v
              Generate New Password
                     |
                     v
              Update Database
                     |
                     v
             Update Secret Version
                     |
                     v
              Application Uses
                New Credential
```

AWS Secrets Manager supports rotation workflows, including Lambda-based rotation for supported integrations.

Applications should retrieve secrets using secure caching where appropriate and handle rotation without relying indefinitely on an old credential.

### 3.3 Secret Versioning

Secrets Manager supports versions and staging labels.

Common labels include:

| Label | Meaning |
|---|---|
| `AWSCURRENT` | Current version of the secret. |
| `AWSPREVIOUS` | Previous version. |
| `AWSPENDING` | Version being prepared during rotation. |

This helps support controlled rotation workflows.

### 3.4 IAM Access Control

An application should receive only the permissions required to retrieve its secrets.

Example IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:telecom/db-*"
    }
  ]
}
```

This is an illustrative policy. In production, use the actual secret ARN, appropriate resource restrictions, and any required KMS permissions.

Prefer IAM roles for AWS workloads over long-lived access keys.

### 3.5 Spring Boot Integration

A simplified Java example using AWS SDK for Java v2:

```java
@Service
public class SecretService {

    private final SecretsManagerClient client;

    public SecretService() {
        this.client = SecretsManagerClient.builder()
            .region(Region.AP_SOUTH_1)
            .build();
    }

    public String getSecret(String secretName) {

        GetSecretValueRequest request =
            GetSecretValueRequest.builder()
                .secretId(secretName)
                .build();

        GetSecretValueResponse response =
            client.getSecretValue(request);

        return response.secretString();
    }
}
```

In production:

- Use dependency injection for the AWS client.
- Use IAM roles or workload identity.
- Avoid logging returned secret values.
- Implement appropriate caching and refresh behavior.
- Handle access-denied, throttling, and service-availability failures.
- Avoid fetching the secret on every application request.

### 3.6 AWS Secrets Manager vs AWS Systems Manager Parameter Store

| AWS Secrets Manager | Parameter Store |
|---|---|
| Designed for secret lifecycle management. | Stores configuration parameters and secure values. |
| Supports managed secret rotation workflows. | Does not provide the same built-in secret rotation workflow. |
| Secret versioning and staging labels. | Parameter versioning. |
| Commonly used for database credentials and API secrets. | Commonly used for application configuration and parameters. |
| Additional service cost applies. | Offers standard parameters without additional charge within applicable limits; advanced features may cost extra. |

### Important Interview Point

AWS Secrets Manager stores and manages secrets. AWS KMS provides cryptographic key management and is commonly used to encrypt those secrets.

---

# 4. Key Management Service (KMS)

### What is KMS?

A Key Management Service manages cryptographic keys used for encryption, decryption, signing, and verification.

AWS Key Management Service (AWS KMS) is a managed service that helps create, store, control, and use cryptographic keys.

### Why Do We Need KMS?

Applications need encryption keys to protect:

- Database backups.
- S3 objects.
- Sensitive application data.
- Secrets.
- Logs.
- Files.
- Encryption keys themselves.

Managing cryptographic keys manually creates risks such as:

- Key leakage.
- Unauthorized access.
- Poor rotation practices.
- Difficult auditing.
- Inconsistent access control.

KMS centralizes key management and provides controlled cryptographic operations.

### 4.1 KMS Architecture

```text
               Spring Boot Application
                         |
                         | IAM Authorization
                         v
                      AWS KMS
                         |
                  Customer Managed Key
                         |
              +----------+----------+
              |                     |
              v                     v
           Encrypt               Decrypt
              |                     |
              v                     v
         Ciphertext             Plaintext
```

### 4.2 Types of KMS Keys

AWS KMS supports different key-management options.

| Key Type | Description |
|---|---|
| AWS Managed Key | Created and managed by AWS for an integrated service. |
| Customer Managed Key (CMK) | Created and controlled by the customer in KMS. |
| AWS Owned Key | Owned and managed by AWS and used across accounts or services where applicable. |

The term Customer Master Key (CMK) is legacy terminology. AWS now generally refers to these as KMS keys.

### 4.3 KMS Key Operations

Common operations include:

- Create key.
- Encrypt.
- Decrypt.
- Generate data key.
- Enable or disable key.
- Configure key policies.
- Rotate key material.
- Schedule key deletion.
- Sign and verify, for supported key types.

### 4.4 Envelope Encryption

Envelope encryption is a widely used technique for protecting large amounts of data.

Instead of encrypting all application data directly with a KMS key:

1. KMS generates a data-encryption key (DEK).
2. Application receives the plaintext DEK and an encrypted copy.
3. Application encrypts data locally using the plaintext DEK.
4. Application stores the encrypted data and encrypted DEK.
5. The plaintext DEK is discarded from memory when no longer needed.
6. During decryption, the application asks KMS to decrypt the encrypted DEK.
7. Application uses the recovered DEK to decrypt the data.

### Envelope Encryption Architecture

```text
                  Application
                       |
                       v
                 AWS KMS Key
                       |
                 GenerateDataKey
                       |
              +--------+--------+
              |                 |
              v                 v
        Plaintext DEK      Encrypted DEK
              |
              v
         Encrypt Data
              |
              v
        Encrypted Data
              |
              +-----------------+
              |                 |
              v                 v
        Store Ciphertext   Store Encrypted DEK
```

### Why Envelope Encryption?

- KMS keys are not used to encrypt large data directly.
- Data encryption happens locally.
- Data keys can be generated per object or encryption context.
- Centralized key management is maintained.
- It scales efficiently for large datasets.

### 4.5 Data Encryption Key vs Key Encryption Key

| Data Encryption Key (DEK) | Key Encryption Key (KEK) |
|---|---|
| Encrypts actual application data. | Encrypts or protects the DEK. |
| Used by the application for data encryption. | Managed by KMS or another key-management system. |
| Often generated for a particular data item or group of items. | Usually has a longer lifecycle. |

### 4.6 Key Rotation

Key rotation means replacing or advancing the cryptographic key material used for encryption.

Important considerations:

- Rotation does not necessarily re-encrypt existing ciphertext.
- Older key material may still be required to decrypt historical data.
- Applications must support key versioning where required.
- Old keys must not be deleted until all dependent data has been migrated or is no longer needed.
- Key rotation should be tested before production rollout.

AWS KMS supports automatic rotation for eligible symmetric customer-managed keys and also supports other rotation approaches.

### 4.7 Encryption Context

AWS KMS supports encryption context for additional authenticated metadata.

Example:

```json
{
  "application": "telecom-governance",
  "environment": "production",
  "tenant": "tenant-101"
}
```

The same encryption context must be supplied when decrypting data encrypted with that context.

Encryption context is not secret and may appear in logs or CloudTrail records. Do not put passwords or confidential information in it.

### Important Interview Point

KMS manages cryptographic keys. Envelope encryption uses a data key for application data and a KMS-managed key to protect that data key.

---

# 5. HSM Fundamentals

### What is an HSM?

HSM stands for Hardware Security Module.

An HSM is a specialized hardware device designed to securely generate, store, and perform cryptographic operations using sensitive cryptographic keys.

It provides stronger protection for critical keys than ordinary software-based key storage.

### Why Do We Need HSM?

Private keys are highly sensitive.

If an attacker obtains a private signing key, they may:

- Forge digital signatures.
- Impersonate a service.
- Issue fraudulent certificates.
- Compromise authentication systems.
- Decrypt protected information, depending on the key's purpose.

An HSM helps protect keys by performing cryptographic operations inside a hardened hardware boundary.

### HSM Architecture

```text
              Application
                   |
                   | Cryptographic Request
                   v
              HSM Device
                   |
             Secure Key Storage
                   |
           +-------+-------+
           |               |
           v               v
        Signing         Decryption
           |               |
           v               v
       Signature        Plaintext
```

### HSM Responsibilities

- Secure key generation.
- Private key storage.
- Digital signing.
- Encryption and decryption.
- Key wrapping and unwrapping.
- Cryptographic operation control.
- Audit support.

### HSM vs KMS

| HSM | KMS |
|---|---|
| Specialized hardware security boundary. | Key-management service or platform. |
| Performs cryptographic operations inside hardware. | Provides centralized key lifecycle and access management. |
| Requires hardware infrastructure or an HSM-backed service. | Often provided as a managed cloud service. |
| Used for highly sensitive key operations. | Used for enterprise-wide application and data encryption. |
| Can integrate with KMS solutions. | May use or be backed by HSMs. |

### AWS CloudHSM

AWS CloudHSM provides dedicated HSM infrastructure in AWS.

Customers have greater control over HSM users, keys, and cryptographic operations than with the more abstract KMS service.

AWS KMS uses AWS-managed HSM infrastructure for its key operations, but customers do not administer the underlying HSMs directly.

### HSM Use Cases

- Certificate Authority private-key protection.
- Financial transaction signing.
- Payment processing.
- Code signing.
- Digital identity infrastructure.
- High-value encryption keys.
- Regulatory and compliance environments.

### Important Interview Point

KMS is primarily a key-management service. HSM is a hardware security module that protects cryptographic keys and performs cryptographic operations. A KMS may use HSMs internally.

---

# 6. Encryption at Rest

### What is Encryption at Rest?

Encryption at rest protects stored data from unauthorized access when it is saved on persistent storage.

It protects data stored in:

- Databases.
- Disk volumes.
- Object storage.
- Backups.
- Snapshots.
- Files.
- Logs.

### Example

Suppose an application stores sensitive employee data in PostgreSQL.

Without encryption, someone who obtains direct access to the underlying storage may be able to read the database files.

With encryption at rest, stored data is encrypted and requires the appropriate keys for decryption.

### Encryption at Rest Architecture

```text
              Spring Boot Application
                        |
                        v
                    Database
                        |
                        v
                Encrypted Storage
                        |
                        v
                    KMS Key
                        |
                        v
              Controlled Decryption
```

### Common Encryption-at-Rest Approaches

#### 1. Full Disk Encryption

Encrypts the underlying storage volume.

Examples:

- AWS EBS encryption.
- Operating-system disk encryption.

#### 2. Database Encryption

Encrypts database files, logs, or storage.

Examples:

- Amazon RDS encryption.
- Database Transparent Data Encryption (TDE), where supported.

#### 3. Object Storage Encryption

Encrypts stored objects.

Example:

- Amazon S3 server-side encryption using S3-managed keys or AWS KMS keys.

#### 4. Application-Level Encryption

The application encrypts selected sensitive fields before storing them.

Example:

```text
Original Data:
Account Number = 1234567890

Application Encryption:
Encrypted Account Number = <ciphertext>

Database:
Stores ciphertext
```

### Application-Level Encryption Example

```java
@Service
public class EncryptionService {

    private final SecretKey key;

    public EncryptionService(SecretKey key) {
        this.key = key;
    }

    public byte[] encrypt(byte[] plaintext)
            throws GeneralSecurityException {

        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");

        byte[] iv = new byte[12];
        SecureRandom.getInstanceStrong().nextBytes(iv);

        cipher.init(
            Cipher.ENCRYPT_MODE,
            key,
            new GCMParameterSpec(128, iv)
        );

        byte[] ciphertext = cipher.doFinal(plaintext);

        return ByteBuffer.allocate(iv.length + ciphertext.length)
            .put(iv)
            .put(ciphertext)
            .array();
    }
}
```

This illustrates AES-GCM encryption. A production implementation must also provide the decryption operation, manage keys securely, handle IV uniqueness correctly for each key, and maintain a versioned ciphertext format.

### Encryption at Rest vs Field-Level Encryption

| Storage Encryption | Field-Level Encryption |
|---|---|
| Protects underlying storage. | Protects selected sensitive values. |
| Often transparent to applications. | Requires application-level encryption/decryption logic. |
| Useful for databases, disks, and backups. | Useful for highly sensitive fields. |
| Database may still access decrypted data normally. | Database queries over ciphertext are restricted. |

### Important Interview Point

Encryption at rest protects stored data, but it does not automatically protect data from an authorized application or database process that can decrypt and read it.

---

# 7. Encryption in Transit

### What is Encryption in Transit?

Encryption in transit protects data while it travels between systems over a network.

It prevents unauthorized parties from reading or modifying communication in transit.

Common technologies include:

- TLS.
- HTTPS.
- Mutual TLS.
- SSH.
- VPN tunnels.
- IPsec.

### Example in Microservices

Consider:

```text
React Frontend
      |
      | HTTPS
      v
API Gateway
      |
      | TLS / mTLS
      v
Spring Boot Service
      |
      | TLS
      v
PostgreSQL
```

Each communication channel should use an appropriate encryption mechanism.

### TLS Responsibilities

TLS provides:

1. Confidentiality through encryption.
2. Integrity protection.
3. Server authentication through certificates.
4. Optional client authentication through mutual TLS.

### TLS vs HTTPS

| TLS | HTTPS |
|---|---|
| Cryptographic protocol. | HTTP communication protected by TLS. |
| Secures data transmission. | Uses TLS to secure web traffic. |
| Used by many application protocols. | Commonly used for browser and API communication. |

### Mutual TLS (mTLS)

In normal TLS, the client validates the server certificate.

In mutual TLS, both client and server authenticate using certificates.

Example:

```text
            Service A
                |
                | Client Certificate
                v
            Service B
                |
                | Server Certificate
                v
          Mutual Authentication
                |
                v
          Encrypted Connection
```

mTLS is useful for service-to-service authentication in enterprise microservices.

### Important Interview Point

Encryption at rest protects stored data. Encryption in transit protects data moving between systems. Enterprise applications generally need both.

---

# 8. Audit Logging

### What is Audit Logging?

Audit logging is the process of recording security-relevant and business-critical activities so that an organization can investigate actions, detect suspicious behavior, and demonstrate compliance.

### Why Do We Need Audit Logging?

Suppose someone modifies a compliance control in a Telecom Governance application.

An audit record should help answer:

- Who performed the modification?
- What was modified?
- When did it happen?
- Which resource was affected?
- What was the previous value?
- What was the new value?
- Was the operation successful?
- Which application or service initiated the action?

### Example Audit Record

```json
{
  "eventId": "evt-1001",
  "eventType": "CONTROL_UPDATED",
  "userId": "user-101",
  "resourceId": "control-501",
  "action": "UPDATE",
  "timestamp": "2026-12-13T10:30:00Z",
  "sourceService": "control-service",
  "status": "SUCCESS",
  "correlationId": "req-abc-123"
}
```

Do not include passwords, access tokens, refresh tokens, private keys, or unnecessary sensitive personal information.

### Audit Logging Architecture

```text
               User Activity
                    |
                    v
              Spring Boot API
                    |
                    v
             Business Operation
                    |
                    v
              Audit Event
                    |
                    v
             Kafka / Event Bus
                    |
                    v
              Audit Service
                    |
                    v
           Central Audit Storage
                    |
                    v
           Monitoring / SIEM
```

### Audit vs Application Logging

| Application Logging | Audit Logging |
|---|---|
| Helps debug application behavior. | Records security-relevant and business-critical activity. |
| Contains errors and technical details. | Contains actor, action, resource, time, and outcome. |
| May be verbose. | Should be structured and governed. |
| Usually optimized for troubleshooting. | Designed for accountability and investigations. |

### Important Audit Fields

| Field | Purpose |
|---|---|
| Event ID | Unique event identifier. |
| User ID | Actor performing the operation. |
| Action | Operation performed. |
| Resource ID | Affected resource. |
| Timestamp | Time of event. |
| Source IP | Originating network address, when appropriate. |
| Correlation ID | Links related requests across services. |
| Status | Success or failure. |
| Old Value | Previous state, where appropriate and safe. |
| New Value | Updated state, where appropriate and safe. |

### Audit Logging Best Practices

1. Use structured logs such as JSON.
2. Include correlation IDs.
3. Synchronize system clocks.
4. Restrict access to audit records.
5. Protect logs against unauthorized modification.
6. Use centralized log storage.
7. Define retention policies.
8. Avoid logging secrets and credentials.
9. Monitor suspicious activity.
10. Ensure audit events are reliably persisted.

### Audit Logging in Spring Boot

A simple audit entity:

```java
@Entity
@Table(name = "audit_events")
public class AuditEvent {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String userId;

    private String action;

    private String resourceId;

    private Instant timestamp;

    private String status;
}
```

Service:

```java
@Service
public class AuditService {

    private final AuditRepository repository;

    public AuditService(AuditRepository repository) {
        this.repository = repository;
    }

    public void record(
            String userId,
            String action,
            String resourceId,
            String status) {

        AuditEvent event = new AuditEvent();

        event.setUserId(userId);
        event.setAction(action);
        event.setResourceId(resourceId);
        event.setStatus(status);
        event.setTimestamp(Instant.now());

        repository.save(event);
    }
}
```

For critical business operations, consider transactional audit persistence or a transactional outbox pattern. A simple separate database write can fail independently of the business transaction.

### Important Interview Point

Application logs explain what the software did. Audit logs establish who performed a security-relevant action, what they changed, and when it happened.

---

# 9. Security Incident Response

### What is Security Incident Response?

Security incident response is a structured process for identifying, analyzing, containing, eliminating, and recovering from security incidents.

A security incident is an event that compromises or threatens the confidentiality, integrity, or availability of systems or data.

### Common Security Incidents

- Credential leakage.
- Unauthorized database access.
- Malware infection.
- Ransomware.
- Data exfiltration.
- Compromised API keys.
- Vulnerable dependency exploitation.
- Suspicious privilege escalation.
- Unauthorized production changes.
- Denial-of-service attacks.

### Incident Response Lifecycle

A common incident response lifecycle includes:

1. Preparation.
2. Detection and analysis.
3. Containment.
4. Eradication.
5. Recovery.
6. Post-incident improvement.

```text
              Preparation
                   |
                   v
           Detection / Analysis
                   |
                   v
               Containment
                   |
                   v
               Eradication
                   |
                   v
                Recovery
                   |
                   v
             Lessons Learned
                   |
                   +------> Preparation
```

### 9.1 Preparation

Before an incident occurs:

- Define incident response procedures.
- Assign security responsibilities.
- Maintain contact lists.
- Enable monitoring and alerting.
- Maintain secure backups.
- Prepare credential rotation procedures.
- Test disaster recovery.
- Establish evidence preservation procedures.

### 9.2 Detection and Analysis

Identify suspicious activity.

Possible indicators:

- Unexpected API traffic.
- Repeated failed login attempts.
- Unusual database queries.
- Unexpected privilege changes.
- Abnormal outbound traffic.
- Unexpected secret access.
- High CPU or memory usage.
- Suspicious deployment changes.

Tools may include:

- SIEM platforms.
- AWS CloudTrail.
- AWS GuardDuty.
- CloudWatch.
- Centralized application logs.
- Endpoint detection systems.
- Vulnerability scanners.

### 9.3 Containment

Limit the impact of the incident.

Examples:

- Disable compromised accounts.
- Revoke exposed credentials.
- Restrict affected network paths.
- Isolate compromised workloads.
- Block malicious traffic.
- Temporarily disable affected API operations.

Containment should be coordinated to avoid unnecessary service disruption and loss of evidence.

### 9.4 Eradication

Remove the root cause.

Examples:

- Remove malicious software.
- Patch vulnerable dependencies.
- Fix insecure configurations.
- Rotate exposed secrets.
- Remove unauthorized access.
- Rebuild compromised containers or virtual machines from trusted images.

### 9.5 Recovery

Restore the affected systems safely.

Steps:

1. Restore from trusted backups if necessary.
2. Deploy patched application versions.
3. Validate system integrity.
4. Re-enable services gradually.
5. Monitor for repeated suspicious behavior.
6. Verify that security controls are functioning.

### 9.6 Lessons Learned

Conduct a post-incident review.

Document:

- Incident timeline.
- Root cause.
- Impact.
- Detection gaps.
- Response effectiveness.
- Remediation actions.
- Preventive improvements.

### Example: Leaked Database Credential

Suppose a PostgreSQL password is accidentally committed to Git.

**Step 1: Detection**

Secret scanning detects the exposed credential.

**Step 2: Containment**

- Restrict access to the affected account.
- Disable or rotate the exposed password.
- Check whether the credential was used unexpectedly.

**Step 3: Investigation**

- Review database authentication logs.
- Review cloud audit logs.
- Identify affected services.
- Determine whether data was accessed or modified.

**Step 4: Eradication**

- Remove the secret from active configuration.
- Replace it with a managed secret.
- Review repository exposure and access.
- Address the process that allowed the credential to be committed.

Removing the secret from the latest Git commit is not enough if it remains in repository history, clones, build artifacts, or other copies.

**Step 5: Recovery**

- Deploy the new credential.
- Validate database connectivity.
- Monitor authentication attempts.

**Step 6: Prevention**

- Enable secret scanning.
- Add pre-commit checks.
- Use AWS Secrets Manager or Vault.
- Apply least privilege.
- Establish credential rotation procedures.

### Important Interview Point

Incident response is not just fixing the immediate issue. It includes containment, investigation, root-cause elimination, recovery, and preventive improvements.

---

# 10. Dependency Vulnerability Scanning

### What is Dependency Vulnerability Scanning?

Dependency vulnerability scanning identifies known security weaknesses in third-party libraries, frameworks, and packages used by an application.

Modern applications rely on many open-source dependencies.

For example, a Spring Boot application may use:

- Spring Framework.
- Spring Security.
- Jackson.
- Logback.
- Apache Commons.
- Hibernate.
- Netty.
- Other transitive dependencies.

A vulnerable dependency can expose the application even when its own code is secure.

### Direct vs Transitive Dependencies

**Direct dependency:** Explicitly declared by the application.

Example:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

**Transitive dependency:** A dependency brought in by another dependency.

Example:

```text
Spring Boot Starter Web
        |
        +---- Spring Web
        |
        +---- Spring Core
        |
        +---- Jackson
        |
        +---- Embedded Server
```

A vulnerability may exist in a transitive dependency even if the application developer did not declare it directly.

### Common Vulnerability Scanners

| Tool | Purpose |
|---|---|
| OWASP Dependency-Check | Identifies known vulnerabilities in project dependencies. |
| Snyk | Dependency, container, and code security scanning. |
| Trivy | Scans container images, filesystems, repositories, and configurations. |
| Grype | Scans container images and filesystems for vulnerabilities. |
| GitHub Dependabot | Detects vulnerable dependencies and can propose updates. |
| Maven Versions Plugin | Helps inspect and manage dependency versions; it is not itself a vulnerability scanner. |

### Dependency Scanning Flow

```text
             Source Code
                  |
                  v
           Dependency Tree
                  |
                  v
          Vulnerability Scanner
                  |
                  v
          Vulnerability Database
                  |
                  v
            Scan Results
                  |
           +------+------+
           |             |
           v             v
       Vulnerable      No Known
       Dependency      Vulnerability
           |
           v
       Risk Assessment
           |
           v
       Upgrade / Patch
           |
           v
       Rebuild and Retest
```

### 10.1 Maven Dependency Tree

To inspect dependencies:

```bash
mvn dependency:tree
```

To identify dependency versions:

```bash
mvn dependency:list
```

### 10.2 OWASP Dependency-Check

Maven plugin example:

```xml
<plugin>
    <groupId>org.owasp</groupId>
    <artifactId>dependency-check-maven</artifactId>
    <version>REPLACE_WITH_APPROVED_VERSION</version>
    <executions>
        <execution>
            <goals>
                <goal>check</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Run:

```bash
mvn dependency-check:check
```

Use an approved, maintained plugin version and configure vulnerability database access appropriately.

### 10.3 Vulnerability Assessment

A scanner may report:

- CVE ID.
- Affected package.
- Vulnerable version.
- Fixed version.
- Severity.
- Exploitability information.
- References.

Example:

```text
Dependency: example-library
Installed Version: 1.2.0
Vulnerability: CVE-XXXX-YYYY
Severity: HIGH
Fixed Version: 1.2.5
```

This is an illustrative report, not a real vulnerability.

### CVE vs CVSS

| CVE | CVSS |
|---|---|
| Common Vulnerabilities and Exposures. | Common Vulnerability Scoring System. |
| Identifies a publicly known vulnerability. | Provides a severity score and vector. |
| Example: CVE-2025-12345. | Example: CVSS 8.1. |

CVSS helps assess severity, but remediation priority should also consider exploitability, exposure, business impact, and whether the vulnerable component is actually reachable.

### Dependency Remediation

1. Identify the vulnerable dependency.
2. Determine whether it is direct or transitive.
3. Review the vulnerability advisory.
4. Identify a fixed or safe version.
5. Upgrade the dependency or parent dependency.
6. Run automated tests.
7. Perform regression testing.
8. Rebuild the application.
9. Rescan the dependency tree.
10. Deploy the patched release.

### Important Interview Point

Dependency scanning should be part of CI/CD, not just a one-time activity before production deployment.

---

# 11. Software Bill of Materials (SBOM)

### What is SBOM?

A Software Bill of Materials is a structured inventory of the components, libraries, packages, and dependencies included in a software product.

It helps organizations understand exactly what their applications contain.

Think of an SBOM as an ingredient list for software.

### Why Do We Need SBOM?

Suppose a critical vulnerability is discovered in a popular Java library.

Without an SBOM, an organization may need to inspect many repositories and dependency files manually.

With an SBOM, the security team can identify which applications contain the affected component.

### SBOM Architecture

```text
             Application Source Code
                       |
                       v
                Build Process
                       |
                       v
              Dependency Analysis
                       |
                       v
                 SBOM Generator
                       |
                       v
                  SBOM File
                       |
             +---------+---------+
             |                   |
             v                   v
        Vulnerability       Compliance
          Scanning            Review
             |
             v
       Risk Assessment
```

### Common SBOM Formats

| Format | Description |
|---|---|
| SPDX | Standard format for describing software components, licenses, and related information. |
| CycloneDX | Standard focused on software and application component inventories and supply-chain security. |

Both formats are widely used for software supply-chain transparency.

### Example SBOM Structure

A simplified conceptual SBOM:

```json
{
  "name": "telecom-governance-service",
  "version": "1.0.0",
  "components": [
    {
      "name": "spring-boot",
      "version": "3.x",
      "type": "framework"
    },
    {
      "name": "jackson-databind",
      "version": "2.x",
      "type": "library"
    },
    {
      "name": "postgresql-driver",
      "version": "42.x",
      "type": "library"
    }
  ]
}
```

This is a simplified illustration, not a complete SPDX or CycloneDX document.

### SBOM Information

An SBOM can include:

- Component name.
- Component version.
- Supplier.
- Package identifier.
- Dependency relationships.
- License information.
- Hashes.
- Software authorship information.
- Build-related metadata.

### SBOM Generation Tools

- Syft.
- CycloneDX Maven Plugin.
- SPDX tools.
- Trivy.
- Build-system integrations.

### Example: Generate SBOM for Maven

Using the CycloneDX Maven Plugin:

```xml
<plugin>
    <groupId>org.cyclonedx</groupId>
    <artifactId>cyclonedx-maven-plugin</artifactId>
    <version>REPLACE_WITH_APPROVED_VERSION</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>makeAggregateBom</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Run:

```bash
mvn cyclonedx:makeAggregateBom
```

The plugin generates an SBOM, commonly in CycloneDX JSON format.

### SBOM vs Vulnerability Scan

| SBOM | Vulnerability Scan |
|---|---|
| Lists software components. | Identifies known security issues. |
| Describes what is included. | Evaluates whether components are vulnerable. |
| Supports inventory and compliance. | Supports risk assessment and remediation. |
| Does not itself prove that software is secure. | Does not guarantee that all vulnerabilities are detected. |

### Important Interview Point

SBOM provides software component transparency. Vulnerability scanning uses component information and vulnerability intelligence to identify known security risks.

---

# 12. SAST (Static Application Security Testing)

### What is SAST?

SAST analyzes source code, bytecode, or other application artifacts without executing the application to identify potential security vulnerabilities.

It is commonly called white-box security testing because the scanner examines the application's internal implementation.

### What Does SAST Detect?

- SQL injection patterns.
- Hardcoded credentials.
- Insecure cryptographic algorithms.
- Weak random-number generation.
- Unsafe deserialization.
- Path traversal.
- Sensitive information exposure.
- Insecure API usage.
- Potential XSS vulnerabilities.

### SAST Architecture

```text
             Source Code
                  |
                  v
             SAST Scanner
                  |
                  v
           Static Code Analysis
                  |
                  v
          Security Rule Engine
                  |
                  v
             Scan Report
                  |
                  v
          Developer Remediation
```

### Common SAST Tools

| Tool | Purpose |
|---|---|
| SonarQube | Static code analysis and security-related rule detection. |
| Checkmarx | Enterprise static application security testing. |
| Fortify SAST | Static application security testing. |
| Semgrep | Static analysis using customizable rules. |
| CodeQL | Semantic code analysis and vulnerability detection. |

### Example: SQL Injection

Insecure Java code:

```java
String query =
    "SELECT * FROM users WHERE username = '"
    + username + "'";

Statement statement = connection.createStatement();

ResultSet result = statement.executeQuery(query);
```

This is vulnerable to SQL injection because untrusted input is concatenated into the SQL statement.

Secure approach:

```java
String query =
    "SELECT * FROM users WHERE username = ?";

PreparedStatement statement =
    connection.prepareStatement(query);

statement.setString(1, username);

ResultSet result = statement.executeQuery();
```

A SAST scanner may identify unsafe SQL construction patterns and help developers find the problem before runtime.

### SAST Advantages

- Finds issues early.
- Does not require a running application.
- Can be integrated into pull requests.
- Helps enforce secure coding standards.
- Provides source-code locations for remediation.

### SAST Limitations

- May produce false positives.
- May miss runtime configuration issues.
- May not understand every business authorization rule.
- Requires tuning to reduce noise.

### Important Interview Point

SAST analyzes application code without executing it and is generally integrated early in the software development lifecycle.

---

# 13. DAST (Dynamic Application Security Testing)

### What is DAST?

DAST tests a running application by sending requests and analyzing its responses to identify security vulnerabilities.

It is commonly called black-box security testing because the scanner examines the application's externally observable behavior.

### What Does DAST Detect?

- Reflected XSS.
- Some stored XSS scenarios.
- SQL injection symptoms.
- Authentication weaknesses.
- Security misconfigurations.
- Insecure HTTP headers.
- Session management weaknesses.
- Exposed endpoints.
- Some access-control weaknesses.

DAST detection depends on application coverage, authentication setup, test data, and scanner capabilities.

### DAST Architecture

```text
              Running Application
                      |
                      v
                 DAST Scanner
                      |
                      v
               HTTP Requests
                      |
                      v
               Application APIs
                      |
                      v
               HTTP Responses
                      |
                      v
                Scan Analysis
                      |
                      v
                 Scan Report
```

### Common DAST Tools

- OWASP ZAP.
- Burp Suite.
- Invicti.
- Acunetix.
- Burp Suite Enterprise.

### Example

Suppose an application has an API:

```http
GET /api/users?search=admin
```

A DAST scanner may send unexpected inputs and inspect whether the application:

- Exposes internal error details.
- Executes unsafe input.
- Returns unauthorized information.
- Fails to enforce authentication.
- Exposes sensitive response headers.

### DAST Advantages

- Tests actual runtime behavior.
- Can identify deployment and configuration problems.
- Does not require direct source-code access.
- Can test externally exposed APIs and web applications.

### DAST Limitations

- Requires a running environment.
- May miss unreachable or untested endpoints.
- Can produce false positives.
- May not identify the exact source-code location.
- Authentication and workflow configuration can be challenging.

### Important Interview Point

DAST tests a running application from the outside. SAST examines source code without executing the application.

---

# 14. SCA (Software Composition Analysis)

### What is SCA?

Software Composition Analysis identifies and evaluates third-party and open-source components used by an application.

It helps detect:

- Known vulnerabilities.
- Outdated libraries.
- License compliance issues.
- Risky dependency versions.
- Transitive dependency vulnerabilities.
- Unsupported components.

### Why Do We Need SCA?

A Java application may use hundreds of direct and transitive dependencies.

Even if developers write secure code, an insecure third-party library can introduce vulnerabilities.

### SCA Architecture

```text
              Maven / Gradle Project
                        |
                        v
                 Dependency Tree
                        |
                        v
                   SCA Scanner
                        |
             +----------+----------+
             |                     |
             v                     v
       Vulnerability           License
         Database              Database
             |                     |
             v                     v
       Security Report       License Report
```

### Common SCA Tools

- Snyk Open Source.
- OWASP Dependency-Check.
- Mend.
- Black Duck.
- GitHub Dependabot.
- Trivy.

### SCA vs Dependency Scanning

Dependency vulnerability scanning is one important capability of SCA.

SCA can additionally provide license analysis, dependency inventory, component provenance, and other software supply-chain insights.

### Important Interview Point

SCA focuses on third-party and open-source dependencies. It is broader than simply checking whether Maven dependencies are outdated.

---

# 15. SAST vs DAST vs SCA

These three techniques are complementary. They solve different security problems.

| Comparison | SAST | DAST | SCA |
|---|---|---|---|
| Full Form | Static Application Security Testing | Dynamic Application Security Testing | Software Composition Analysis |
| Target | Application code | Running application | Third-party dependencies |
| Execution | Does not require application execution | Requires running application | Analyzes dependency and component information |
| Approach | White-box | Black-box | Component and dependency analysis |
| Detects | Unsafe code patterns | Runtime vulnerabilities | Vulnerable and risky libraries |
| Example | SQL injection pattern in code | XSS behavior in running application | Vulnerable Jackson dependency |
| Typical Stage | Development / CI | Testing / staging | Development / CI / release |
| Tools | SonarQube, Checkmarx, CodeQL | OWASP ZAP, Burp Suite | Snyk, Mend, Dependency-Check |

### Simple Real-World Example

Consider a Spring Boot application.

**SAST:**

Scans Java source code and identifies unsafe SQL query construction.

**DAST:**

Runs against the deployed application and tests whether an attacker can exploit an exposed endpoint.

**SCA:**

Scans Maven dependencies and finds a vulnerable version of a third-party library.

All three are needed for stronger application security coverage.

---

# 16. Integrating Security into CI/CD

### What is DevSecOps?

DevSecOps integrates security practices throughout the software development and deployment lifecycle.

Instead of testing security only before production release, security checks are included in development, build, testing, deployment, and monitoring.

### Secure CI/CD Pipeline

```text
              Developer Commit
                      |
                      v
                Source Control
                      |
                      v
                Build Application
                      |
                      v
             +--------+--------+
             |        |        |
             v        v        v
           SAST      SCA     Secret Scan
             |        |        |
             +--------+--------+
                      |
                      v
                 Unit Tests
                      |
                      v
                Build Artifact
                      |
                      v
                 SBOM Generate
                      |
                      v
               Container Scan
                      |
                      v
                 Deploy to QA
                      |
                      v
                    DAST
                      |
                      v
             Security Approval
                      |
                      v
             Production Deploy
                      |
                      v
          Runtime Security Monitoring
```

### Example Jenkins Pipeline

```groovy
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'mvn test'
            }
        }

        stage('SAST') {
            steps {
                echo 'Run configured SAST scanner'
            }
        }

        stage('Dependency Scan') {
            steps {
                sh 'mvn dependency-check:check'
            }
        }

        stage('Generate SBOM') {
            steps {
                sh 'mvn cyclonedx:makeAggregateBom'
            }
        }

        stage('Container Scan') {
            steps {
                echo 'Run container vulnerability scanner'
            }
        }

        stage('Deploy to QA') {
            steps {
                echo 'Deploy application to QA environment'
            }
        }

        stage('DAST') {
            steps {
                echo 'Run DAST against QA environment'
            }
        }

        stage('Production Approval') {
            steps {
                input 'Approve production deployment?'
            }
        }
    }
}
```

This is a simplified pipeline template. Production pipelines should use approved scanner integrations, authenticated test environments, artifact signing and verification where required, and explicit policies for blocking critical findings.

### Security Gates

Organizations define policies that determine whether a pipeline can continue.

Example:

| Finding | Example Policy |
|---|---|
| Critical vulnerability | Block release unless an approved exception exists. |
| High vulnerability | Block or require security approval based on risk. |
| Medium vulnerability | Track and remediate within a defined SLA. |
| Low vulnerability | Track through normal remediation processes. |
| Exposed secret | Block release and rotate the exposed credential. |
| Missing SBOM | Block release if required by policy. |

A scanner result should be assessed for actual risk. Severity alone does not always reflect exploitability or business impact.

---

# 17. Secrets Management vs KMS vs HSM

These technologies solve related but different problems.

| Technology | Main Purpose | Example |
|---|---|---|
| HashiCorp Vault | Secrets lifecycle and cryptographic services | Store database credentials and generate dynamic credentials |
| AWS Secrets Manager | Managed cloud secrets storage and rotation | Store and rotate RDS passwords |
| AWS KMS | Cryptographic key management | Encrypt data keys and protect S3 data |
| HSM | Hardware-backed protection of cryptographic keys | Protect certificate authority private keys |

### How They Work Together

```text
             Spring Boot Application
                       |
                       v
             AWS Secrets Manager
                       |
                       v
                    AWS KMS
                       |
                       v
              Protect Secret Data
                       |
                       v
                Application Secret
                       |
                       v
                PostgreSQL / APIs
```

For highly sensitive cryptographic operations, an HSM-backed architecture may also be used.

### Important Interview Point

Vault and Secrets Manager manage secrets. KMS manages cryptographic keys. HSM provides a hardware security boundary for sensitive key operations.

---

# 18. Enterprise Security Scenario: Telecom Governance Platform

Consider a platform with five Spring Boot microservices:

- User Service.
- Control Service.
- Audit Service.
- Reporting Service.
- Integration Service.

Infrastructure:

- AWS EKS.
- Amazon RDS PostgreSQL.
- Amazon S3.
- Amazon MSK or Kafka.
- Redis.
- External enterprise APIs.

### Security Architecture

```text
                    React Frontend
                          |
                          v
                     API Gateway
                          |
                          v
                    Spring Security
                          |
             +------------+------------+
             |            |            |
             v            v            v
        User Service  Control Service  Reporting
             |            |            |
             +------------+------------+
                          |
                          v
                    AWS Secrets Manager
                          |
                          v
                       AWS KMS
                          |
            +-------------+-------------+
            |             |             |
            v             v             v
         RDS DB          S3          Kafka
            |             |             |
            +-------------+-------------+
                          |
                          v
                    Audit Service
                          |
                          v
                   Central Logging
                          |
                          v
                     SIEM / SOC
```

### Security Controls

| Layer | Security Control |
|---|---|
| Frontend | HTTPS, secure session handling, CSP |
| API Gateway | Authentication, rate limiting, request filtering |
| Microservices | Spring Security, RBAC, object-level authorization |
| Secrets | AWS Secrets Manager or Vault |
| Encryption | TLS and KMS-backed encryption |
| Database | Encryption at rest, least-privilege users |
| S3 | Encryption, bucket policies, restricted access |
| Kafka | TLS, authentication, authorization |
| Kubernetes | RBAC, network policies, workload identity |
| CI/CD | SAST, SCA, secret scanning, container scanning |
| Software Supply Chain | SBOM, artifact integrity verification |
| Monitoring | Audit logs, CloudTrail, SIEM |

### Practical Incident Scenario

Suppose an external integration service's API credential is leaked.

A good response would be:

1. Detect the leaked secret through secret scanning or monitoring.
2. Identify which service and environment use the credential.
3. Revoke or rotate the exposed credential.
4. Review API gateway and service logs for suspicious requests.
5. Check whether unauthorized data was accessed.
6. Deploy the replacement credential through Vault or Secrets Manager.
7. Validate service functionality.
8. Document the incident and root cause.
9. Add prevention controls to the CI/CD pipeline.

---

# 19. SDE-2 Interview Questions and Answers

### Q1. What is HashiCorp Vault?

HashiCorp Vault is a centralized secrets management platform used to securely store, retrieve, rotate, and generate credentials.

It supports dynamic secrets, fine-grained policies, authentication methods, audit logging, and cryptographic services.

### Q2. What is the difference between static and dynamic secrets?

Static secrets are stored and reused until they are changed.

Dynamic secrets are generated on demand and can have a limited lifetime. For example, Vault can generate temporary database credentials and revoke them when their lease expires.

### Q3. What is AWS Secrets Manager?

AWS Secrets Manager is a managed AWS service used to store, retrieve, and rotate application secrets such as database credentials and API keys.

It integrates with IAM for access control and KMS for encryption.

### Q4. What is the difference between Secrets Manager and KMS?

Secrets Manager manages secret values and their lifecycle.

KMS manages cryptographic keys and provides controlled cryptographic operations.

Secrets Manager can use KMS to encrypt stored secrets.

### Q5. What is envelope encryption?

Envelope encryption uses a data-encryption key to encrypt application data and a key-encryption key to protect that data key.

For example, AWS KMS can generate a data key. The application encrypts a file locally and stores the encrypted file along with the encrypted data key.

### Q6. Why should we use KMS instead of storing encryption keys in application properties?

Storing keys in application properties creates risks of accidental exposure through source control, logs, configuration files, or deployment artifacts.

KMS provides centralized key management, access control, auditing, and key rotation capabilities.

### Q7. What is an HSM?

An HSM is specialized hardware that securely generates, stores, and performs cryptographic operations using sensitive keys.

It is particularly useful for protecting high-value private keys used in signing, certificate authorities, and financial systems.

### Q8. What is the difference between encryption at rest and encryption in transit?

Encryption at rest protects stored data, such as database files, backups, and S3 objects.

Encryption in transit protects data moving over networks using technologies such as TLS and HTTPS.

### Q9. What is audit logging?

Audit logging records security-relevant activities, including who performed an operation, what resource was affected, when it happened, and whether the operation succeeded.

It supports investigations, accountability, and compliance.

### Q10. What is the difference between application logging and audit logging?

Application logging is mainly used for debugging and troubleshooting.

Audit logging focuses on security-relevant and business-critical activities, providing traceability and accountability.

### Q11. What is incident response?

Incident response is the structured process of preparing for, detecting, analyzing, containing, eradicating, and recovering from security incidents.

It also includes documenting lessons learned and improving security controls.

### Q12. What is dependency vulnerability scanning?

It identifies known vulnerabilities in third-party libraries and packages used by an application.

For a Java project, tools such as OWASP Dependency-Check or Snyk can scan Maven dependencies and identify vulnerable versions.

### Q13. What is the difference between direct and transitive dependencies?

Direct dependencies are explicitly declared in the application's build configuration.

Transitive dependencies are introduced indirectly through other dependencies.

Both can contain vulnerabilities and should be scanned.

### Q14. What is CVE?

CVE stands for Common Vulnerabilities and Exposures.

It provides standardized identifiers for publicly known security vulnerabilities.

### Q15. What is CVSS?

CVSS stands for Common Vulnerability Scoring System.

It provides a standardized way to assess vulnerability severity using a score and vector.

### Q16. What is an SBOM?

SBOM stands for Software Bill of Materials.

It is an inventory of software components, libraries, versions, and dependencies included in an application.

It helps identify affected applications when a vulnerability is discovered in a third-party library.

### Q17. What is the difference between SPDX and CycloneDX?

Both are SBOM formats.

SPDX provides a standard for describing software components, licensing, and related information.

CycloneDX focuses on software component inventories and application supply-chain security.

### Q18. What is SAST?

SAST analyzes source code or other application artifacts without executing the application to identify potential security vulnerabilities.

For example, it can identify unsafe SQL query construction.

### Q19. What is DAST?

DAST tests a running application by sending requests and analyzing responses.

For example, it can test whether a deployed API exposes an XSS or authentication weakness.

### Q20. What is SCA?

SCA analyzes third-party and open-source dependencies to identify vulnerabilities, license risks, and component-related security issues.

### Q21. What is the difference between SAST, DAST, and SCA?

SAST examines application code.

DAST tests the running application.

SCA examines third-party and open-source components.

They complement one another in a secure development lifecycle.

### Q22. How would you secure a Spring Boot application deployed on AWS?

I would:

1. Store secrets in AWS Secrets Manager or Vault.
2. Use IAM roles instead of hardcoded AWS credentials.
3. Use KMS for encryption-key management.
4. Enable encryption at rest for databases, storage, and backups.
5. Enforce TLS for communication.
6. Use Spring Security for authentication and authorization.
7. Enable audit logging and centralized monitoring.
8. Scan dependencies and container images.
9. Generate an SBOM.
10. Integrate SAST, DAST, and SCA into CI/CD.
11. Establish incident response and credential rotation procedures.

---

# 20. Quick Revision Cheat Sheet

| Topic | One-Line Explanation |
|---|---|
| Enterprise Security Operations | Continuous protection, monitoring, and incident handling across enterprise systems. |
| HashiCorp Vault | Centralized platform for secrets, dynamic credentials, and cryptographic services. |
| AWS Secrets Manager | Managed AWS service for storing, retrieving, and rotating secrets. |
| KMS | Service for cryptographic key management and operations. |
| HSM | Hardware module that protects cryptographic keys and performs secure operations. |
| Encryption at Rest | Protects stored data. |
| Encryption in Transit | Protects data moving across networks. |
| Audit Logging | Records security-relevant activities for accountability. |
| Incident Response | Detects, contains, removes, and recovers from security incidents. |
| Dependency Scanning | Finds known vulnerabilities in software dependencies. |
| SBOM | Inventory of components included in software. |
| SAST | Analyzes code without executing the application. |
| DAST | Tests a running application from the outside. |
| SCA | Analyzes third-party and open-source components. |
| CVE | Identifier for a publicly known vulnerability. |
| CVSS | Standardized vulnerability severity scoring system. |
| Envelope Encryption | Encrypts data with a data key and protects that key with another key. |
| Secret Rotation | Replaces credentials periodically or after compromise. |

---

# 21. SDE-2 Security Operations Checklist

Before releasing an enterprise application, verify:

- [ ] No passwords, API keys, or private keys are hardcoded.
- [ ] Secrets are managed through Vault or AWS Secrets Manager.
- [ ] Workloads use IAM roles or workload identity where possible.
- [ ] Secrets have appropriate access policies and rotation procedures.
- [ ] Encryption keys are managed through KMS or an approved key-management platform.
- [ ] Highly sensitive keys are protected using an appropriate HSM-backed solution.
- [ ] Database storage and backups are encrypted.
- [ ] S3 objects and other sensitive stored data are encrypted.
- [ ] All external and internal communication channels use appropriate TLS protection.
- [ ] mTLS is considered for sensitive service-to-service communication.
- [ ] Audit events capture actor, action, resource, timestamp, and outcome.
- [ ] Audit records are protected against unauthorized modification.
- [ ] Centralized monitoring and security alerting are enabled.
- [ ] Incident response procedures are documented and tested.
- [ ] Maven and Gradle dependencies are scanned.
- [ ] Container images are scanned for vulnerabilities.
- [ ] SBOM is generated for release artifacts.
- [ ] SAST is integrated into the development pipeline.
- [ ] DAST is performed against suitable test environments.
- [ ] SCA is performed to identify dependency and license risks.
- [ ] Critical vulnerabilities are handled through defined release policies.
- [ ] Security exceptions are documented, approved, and time-bound.
- [ ] Production credential rotation and recovery procedures are tested.

**Final interview takeaway:** Enterprise Security Operations is about managing the complete security lifecycle of an application. Vault and Secrets Manager protect credentials, KMS and HSM protect cryptographic keys, encryption protects stored and transmitted data, audit logging provides accountability, incident response handles security events, and SAST, DAST, SCA, and SBOM strengthen software supply-chain security.