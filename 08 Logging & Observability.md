# 8.1 Logging Fundamentals

## 1. What Is Logging?

Logging is the process of recording application events, errors, warnings, and important business activities while an application is running.

Logs help developers and operations teams understand:

- What happened inside an application.
- When an event occurred.
- Which user or service triggered the event.
- Why a request failed.
- How long an operation took.
- Whether the application is behaving correctly.
- What happened before and after a production incident.

### Example

Consider a Telecom Governance application with multiple Spring Boot microservices:

```text
User Request
    |
    v
API Gateway
    |
    v
Control Tower Service
    |
    v
Compliance Service
    |
    v
Database
```

If a compliance request fails, logs help identify:

- Which API received the request.
- Which microservice processed it.
- Which database operation failed.
- What exception occurred.
- How long the operation took.
- Whether another downstream service was involved.

Without proper logging, debugging production issues becomes difficult.

### Logging vs Monitoring vs Tracing

| Concept | Purpose | Example |
|---|---|---|
| Logging | Records individual events | Database connection failed |
| Monitoring | Tracks system health and metrics | CPU usage is 90% |
| Distributed tracing | Tracks a request across services | API Gateway → Service A → Service B |

These three concepts complement each other.

---

## 2. Logging Levels

Logging levels classify messages according to their importance and severity.

Most Java logging frameworks support five commonly used levels:

1. TRACE
2. DEBUG
3. INFO
4. WARN
5. ERROR

The severity generally increases from TRACE to ERROR.

### 2.1 TRACE

TRACE is the most detailed logging level.

It is used to capture very fine-grained application execution details.

Examples:

- Entering and exiting methods.
- Internal processing steps.
- Detailed framework execution.
- Individual iterations in a complex operation.

```java
log.trace("Entering calculateComplianceScore()");
log.trace("Processing control ID: {}", controlId);
log.trace("Exiting calculateComplianceScore()");
```

Use cases:

- Investigating difficult bugs.
- Understanding internal execution flow.
- Temporary troubleshooting.

Avoid enabling TRACE continuously in production because it can generate a huge volume of logs.

### 2.2 DEBUG

DEBUG provides detailed information useful during development and troubleshooting.

Examples:

- Method execution details.
- Configuration values that are safe to log.
- Database query execution information.
- Business processing decisions.

```java
log.debug("Fetching compliance controls for userId: {}", userId);
log.debug("Retrieved {} controls", controls.size());
```

Use cases:

- Debugging application behavior.
- Investigating incorrect business logic.
- Understanding why a particular operation produced an unexpected result.

### 2.3 INFO

INFO records important application lifecycle and business events.

Examples:

- Application startup.
- Application shutdown.
- Successful business operations.
- Scheduled job execution.
- Successful integration with another service.

```java
log.info("Application started successfully");

log.info(
    "Compliance report generated successfully for reportId: {}",
    reportId
);
```

INFO logs should provide meaningful information about normal application behavior.

### 2.4 WARN

WARN identifies potentially problematic situations that do not necessarily cause an operation to fail.

Examples:

- Retry attempts.
- Slow API responses.
- Approaching resource limits.
- Missing optional configuration.
- Downstream service temporarily unavailable.

```java
log.warn(
    "Payment service response is slow. Response time: {} ms",
    responseTime
);
```

Another example:

```java
if (retryCount > 3) {
    log.warn(
        "High retry count detected for requestId: {}",
        requestId
    );
}
```

WARN indicates that something deserves attention.

### 2.5 ERROR

ERROR records failures that prevent an operation from completing successfully or require investigation.

Examples:

- Database connection failures.
- Unhandled exceptions.
- External service failures.
- Failed transactions.
- Unexpected application errors.

```java
try {
    complianceService.process(request);
} catch (Exception ex) {
    log.error(
        "Failed to process compliance request. RequestId: {}",
        requestId,
        ex
    );

    throw ex;
}
```

Include the exception object so the logging framework can capture the stack trace.

### Logging Levels Comparison

| Level | Purpose | Example |
|---|---|---|
| TRACE | Extremely detailed execution information | Entering an internal method |
| DEBUG | Troubleshooting information | Retrieved 20 records |
| INFO | Normal important events | Report generated successfully |
| WARN | Potential problems | Retry attempt detected |
| ERROR | Failures requiring investigation | Database operation failed |

### Important: Logging Level Configuration

In Spring Boot, logging levels can be configured through `application.yml`.

```yaml
logging:
  level:
    root: INFO
    com.example: DEBUG
    org.springframework: WARN
    org.hibernate.SQL: DEBUG
```

This means:

- Application-wide default level is INFO.
- Your application package produces DEBUG and higher-severity messages.
- Spring framework logs produce WARN and ERROR.
- Hibernate SQL logging produces DEBUG and higher-severity messages.

A package configured at DEBUG also includes INFO, WARN, and ERROR messages.

For production, avoid enabling DEBUG or TRACE globally unless required for a controlled investigation.

---

## 3. Logging Frameworks in Java

Common Java logging frameworks include:

| Framework | Description |
|---|---|
| SLF4J | Logging facade or abstraction |
| Logback | Logging implementation commonly used with Spring Boot |
| Log4j2 | Alternative logging implementation |
| Java Util Logging | Logging framework included in the JDK |

### 3.1 SLF4J

SLF4J stands for Simple Logging Facade for Java.

It provides a common logging API independent of the underlying logging implementation.

Example:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class ComplianceService {

    private static final Logger log =
            LoggerFactory.getLogger(ComplianceService.class);

    public void processCompliance() {

        log.info("Starting compliance processing");

        log.debug("Loading compliance controls");

        log.warn("Some controls are missing");

        log.error("Compliance processing failed");
    }
}
```

The application uses SLF4J APIs, while Logback or Log4j2 handles the actual logging.

### 3.2 Lombok @Slf4j

Lombok provides an annotation that generates the logger automatically.

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

@Slf4j
@Service
public class ComplianceService {

    public void process() {

        log.info("Processing compliance request");

        log.debug("Loading compliance data");
    }
}
```

This avoids manually declaring the Logger instance.

### 3.3 Why Use SLF4J Instead of Direct Logback APIs?

SLF4J reduces dependency on a particular logging implementation.

For example:

```text
Application Code
       |
       v
     SLF4J
       |
       v
 Logging Provider
       |
       +---- Logback
       |
       +---- Log4j2
```

If the logging implementation changes, application code usually does not need to change.

---

## 4. Structured Logging

Structured logging means storing log events as fields with defined names and values instead of relying only on unstructured text.

### Traditional Unstructured Log

```text
2026-12-13 10:30:20 ERROR Failed to process request for user 123
```

This is readable, but log platforms must parse the text to extract information.

### Structured Log

```json
{
  "timestamp": "2026-12-13T10:30:20Z",
  "level": "ERROR",
  "service": "compliance-service",
  "message": "Failed to process request",
  "userId": "123",
  "requestId": "req-1001"
}
```

Each field has a specific meaning.

Log platforms can easily search and filter these fields.

### Advantages

1. Easier searching and filtering.
2. Better integration with centralized logging platforms.
3. Easier automated alerting.
4. Consistent log formats across microservices.
5. Easier analysis of production incidents.

### Example: Searching Structured Logs

Instead of searching for a complete text message, an operations engineer can search:

```text
level = ERROR
service = compliance-service
requestId = req-1001
```

This helps isolate the failure quickly.

### Important Design Principle

Use consistent field names across services.

For example:

```text
timestamp
level
service
environment
message
requestId
correlationId
traceId
spanId
```

Avoid one service using `request_id` while another uses `requestId` unless the logging platform explicitly normalizes these fields.

---

## 5. JSON Logging

JSON logging is a common implementation of structured logging.

Each log event is written as a JSON object, generally one JSON object per line.

Example:

```json
{"timestamp":"2026-12-13T10:30:20Z","level":"INFO","service":"control-tower","message":"Report generated","requestId":"req-101"}
{"timestamp":"2026-12-13T10:30:21Z","level":"ERROR","service":"compliance-service","message":"Database unavailable","requestId":"req-101"}
```

This format is also called JSON Lines or NDJSON.

### Why JSON Logging Is Useful

Modern logging platforms can directly parse JSON fields.

Typical platforms include:

- ELK Stack: Elasticsearch, Logstash and Kibana.
- OpenSearch.
- Splunk.
- Grafana Loki.

### Spring Boot JSON Logging

Spring Boot applications commonly use Logback.

A JSON encoder such as `logstash-logback-encoder` can produce structured JSON logs.

Maven dependency:

```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>VERSION_MANAGED_BY_PROJECT</version>
</dependency>
```

Use a currently supported version compatible with your Logback and Spring Boot versions.

Example `logback-spring.xml`:

```xml
<configuration>

    <appender name="JSON_CONSOLE"
              class="ch.qos.logback.core.ConsoleAppender">

        <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
    </appender>

    <root level="INFO">
        <appender-ref ref="JSON_CONSOLE"/>
    </root>

</configuration>
```

The application now emits JSON-formatted log events to standard output.

In containerized environments, applications commonly write logs to stdout and stderr. The container platform or logging agent collects and forwards them.

---

## 6. Correlation IDs

A correlation ID is a unique identifier used to associate related operations across multiple services.

It helps track a logical business request as it travels through a distributed system.

### Problem Without Correlation IDs

Consider:

```text
API Gateway
    |
    v
Control Tower Service
    |
    v
Compliance Service
    |
    v
Notification Service
```

Each service generates logs independently.

If a user reports that a compliance report failed, searching logs across multiple services becomes difficult.

There may be thousands of requests running simultaneously.

### Solution: Correlation ID

Generate a unique correlation ID at the entry point and propagate it to downstream services.

Example:

```text
correlationId = corr-10001
```

Flow:

```text
Client
  |
  | correlationId: corr-10001
  v
API Gateway
  |
  | correlationId: corr-10001
  v
Control Tower Service
  |
  | correlationId: corr-10001
  v
Compliance Service
  |
  | correlationId: corr-10001
  v
Notification Service
```

Every service logs the same correlation ID.

Example:

```json
{
  "service": "control-tower",
  "level": "INFO",
  "correlationId": "corr-10001",
  "message": "Request received"
}
```

```json
{
  "service": "compliance-service",
  "level": "ERROR",
  "correlationId": "corr-10001",
  "message": "Database operation failed"
}
```

Now engineers can search for `corr-10001` and find all related events.

### How to Propagate Correlation IDs

For synchronous HTTP communication, send the ID through an HTTP header.

Example:

```http
X-Correlation-ID: corr-10001
```

The receiving service extracts the header and includes it in subsequent logs and outgoing requests.

For asynchronous communication, include the correlation ID in message headers or message metadata.

For example, with Kafka:

```java
ProducerRecord<String, String> record =
        new ProducerRecord<>(
                "compliance-events",
                event.getId(),
                payload
        );

record.headers().add(
        "X-Correlation-ID",
        correlationId.getBytes(StandardCharsets.UTF_8)
);

kafkaTemplate.send(record);
```

The consumer reads the header and continues the correlation context.

### Important

Do not blindly trust a client-provided correlation ID.

Validate its format and length. Generate a new ID if it is missing or invalid, and avoid allowing arbitrary large values into logs.

---

## 7. Request IDs

A request ID uniquely identifies an individual request handled by an application or service.

Example:

```text
requestId = req-10001
```

A request ID is useful for identifying a specific HTTP request.

### Request ID vs Correlation ID

| Feature | Request ID | Correlation ID |
|---|---|---|
| Purpose | Identifies an individual request | Connects related operations |
| Scope | Usually one service request | Multiple services and operations |
| Generation | Often generated by each service or gateway | Usually established at the system entry point |
| Usage | Debugging a particular request | End-to-end investigation |
| Example | req-1001 | corr-5001 |

Example:

```text
Correlation ID: corr-5001

API Gateway Request ID: req-101
Control Tower Request ID: req-102
Compliance Request ID: req-103
```

All three requests belong to the same logical operation.

### Request ID in Spring Boot

A servlet filter can create or extract a request ID.

```java
@Component
public class RequestIdFilter extends OncePerRequestFilter {

    private static final String HEADER = "X-Request-ID";

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {

        String requestId = request.getHeader(HEADER);

        if (requestId == null || requestId.isBlank()) {
            requestId = UUID.randomUUID().toString();
        }

        response.setHeader(HEADER, requestId);

        try {
            MDC.put("requestId", requestId);
            filterChain.doFilter(request, response);
        } finally {
            MDC.remove("requestId");
        }
    }
}
```

Required imports include the Spring web filter, servlet API, UUID and SLF4J MDC classes.

This example assumes the application validates incoming IDs before accepting them. In production, also validate length and allowed characters.

---

## 8. MDC (Mapped Diagnostic Context)

MDC stands for Mapped Diagnostic Context.

It is a logging feature provided by SLF4J-compatible logging implementations.

MDC stores contextual information in a key-value format so that the logging framework can automatically include that information in log messages.

For example:

```text
requestId = req-1001
correlationId = corr-5001
userId = user-101
```

### Problem Without MDC

Without MDC, developers must manually pass the request ID to every log statement.

```java
log.info(
    "Fetching controls for requestId: {}",
    requestId
);

log.info(
    "Validating controls for requestId: {}",
    requestId
);

log.info(
    "Saving report for requestId: {}",
    requestId
);
```

This becomes repetitive and error-prone.

### Solution With MDC

Add the values to MDC once.

```java
MDC.put("requestId", requestId);
MDC.put("correlationId", correlationId);
```

Then log normally:

```java
log.info("Fetching compliance controls");

log.info("Validating compliance controls");

log.info("Saving compliance report");
```

Configure the logging pattern to include MDC values:

```xml
<pattern>
    %d{yyyy-MM-dd HH:mm:ss}
    [%thread]
    %-5level
    %logger
    requestId=%X{requestId}
    correlationId=%X{correlationId}
    - %msg%n
</pattern>
```

Example output:

```text
2026-12-13 10:30:20 [http-nio-8080-exec-1]
INFO ComplianceService
requestId=req-1001
correlationId=corr-5001
- Fetching compliance controls
```

### MDC Lifecycle

MDC is commonly backed by thread-local context in traditional servlet applications.

Therefore, always clear the context after request processing.

```java
try {
    MDC.put("requestId", requestId);
    MDC.put("correlationId", correlationId);

    filterChain.doFilter(request, response);

} finally {
    MDC.clear();
}
```

If the context is not cleared, a reused thread may accidentally expose information from an earlier request in a later request's logs.

### MDC and Asynchronous Processing

A critical interview point:

MDC does not automatically propagate across every asynchronous execution boundary.

For example:

```java
CompletableFuture.runAsync(() -> {
    log.info("Processing asynchronous task");
});
```

The new thread may not have the original MDC values.

Solutions include:

1. Explicitly copy and restore MDC context.
2. Configure a `TaskDecorator` for Spring task executors.
3. Propagate context through messaging headers.
4. Use context-propagation support where appropriate.

Example Spring `TaskDecorator`:

```java
@Bean
public TaskDecorator mdcTaskDecorator() {

    return runnable -> {

        Map<String, String> contextMap = MDC.getCopyOfContextMap();

        return () -> {

            try {
                if (contextMap != null) {
                    MDC.setContextMap(contextMap);
                }

                runnable.run();

            } finally {
                MDC.clear();
            }
        };
    };
}
```

Apply this decorator to the executor used by asynchronous tasks.

For virtual threads, reactive pipelines and other execution models, use an appropriate context-propagation mechanism rather than assuming ordinary thread-local behavior.

### MDC vs Distributed Tracing

MDC is useful for adding contextual fields to logs.

Distributed tracing provides a more complete model for following requests across services.

For distributed tracing, commonly used standards and tools include:

- OpenTelemetry.
- W3C Trace Context.
- Micrometer Tracing.
- Jaeger.
- Zipkin.
- Grafana Tempo.

Important identifiers:

| Identifier | Meaning |
|---|---|
| Trace ID | Identifies an entire distributed trace |
| Span ID | Identifies an individual operation within a trace |
| Request ID | Identifies an individual service request |
| Correlation ID | Connects related business operations |

A trace ID can also be added to MDC so logs and traces can be connected.

---

## 9. Centralized Logging

Centralized logging means collecting logs from multiple applications and services into a common platform.

### Problem With Local Logging

Suppose an enterprise application has:

- API Gateway.
- Control Tower Service.
- Compliance Service.
- Notification Service.
- Reporting Service.

If each service stores logs locally, engineers must access multiple servers or containers to investigate an issue.

This is difficult in a distributed system.

### Centralized Logging Architecture

```text
+--------------------+
| API Gateway        |
+--------------------+
          |
          v
+--------------------+
| Control Tower      |
+--------------------+
          |
          v
+--------------------+
| Compliance Service |
+--------------------+
          |
          v
+--------------------+
| Notification       |
+--------------------+
          |
          v
   Application Logs
          |
          v
+--------------------------+
| Log Collection Agent     |
| Fluent Bit / Fluentd     |
| Vector / Platform Agent  |
+--------------------------+
          |
          v
+--------------------------+
| Log Processing Pipeline  |
| Parsing / Enrichment     |
+--------------------------+
          |
          v
+--------------------------+
| Central Log Storage      |
| Elasticsearch/OpenSearch|
| Splunk/Loki              |
+--------------------------+
          |
          v
+--------------------------+
| Search / Dashboards      |
| Alerts / Investigation   |
+--------------------------+
```

### Common Centralized Logging Technologies

| Technology | Purpose |
|---|---|
| Elasticsearch | Search and index log data |
| Logstash | Collect, transform and process logs |
| Kibana | Search and visualize Elasticsearch data |
| OpenSearch | Search and analytics platform |
| Fluent Bit | Lightweight log collection and forwarding |
| Fluentd | Log collection and processing |
| Splunk | Enterprise log analytics and monitoring |
| Grafana Loki | Log aggregation and querying |

### ELK Stack

ELK stands for:

- Elasticsearch: Stores and searches logs.
- Logstash: Processes and transforms logs.
- Kibana: Provides dashboards and log exploration.

Typical flow:

```text
Spring Boot Application
        |
        v
     Logback
        |
        v
   JSON Console Logs
        |
        v
    Logstash
        |
        v
  Elasticsearch
        |
        v
      Kibana
```

In modern deployments, Fluent Bit or another agent may collect container logs instead of using Logstash directly.

### Advantages

1. Search logs across all microservices from one place.
2. Investigate production issues faster.
3. Build dashboards.
4. Configure alerts.
5. Analyze trends and recurring errors.
6. Maintain centralized access controls and retention policies.

### Example Production Investigation

A user reports that a compliance report failed.

An engineer searches:

```text
correlationId = corr-5001
level = ERROR
```

The platform displays related logs:

```text
API Gateway:
Request received

Control Tower:
Compliance request created

Compliance Service:
Fetching controls

Compliance Service:
Database connection timeout

Notification Service:
Failure notification generated
```

The engineer can identify the failure without manually accessing every service.

---

## 10. Log Rotation

Log rotation is the process of periodically closing, archiving, and creating new log files.

It prevents log files from consuming unlimited disk space.

### Problem Without Log Rotation

Consider an application that writes logs continuously:

```text
application.log
```

Over several weeks, this file may grow to several gigabytes.

Possible problems:

- Disk space exhaustion.
- Slow file operations.
- Difficult log management.
- Application instability.

### Solution: Log Rotation

Example:

```text
application.log
application.log.1
application.log.2
application.log.3
application.log.4.gz
```

When the current log reaches a configured size or time limit:

1. The current file is rotated.
2. A new active file is created.
3. Older files are retained or compressed.
4. Files beyond the retention policy are deleted or archived.

### Types of Log Rotation

| Type | Description |
|---|---|
| Time-based | Rotate every day or hour |
| Size-based | Rotate after reaching a specified size |
| Combined | Rotate based on time and size |

### Spring Boot / Logback Example

```xml
<appender name="FILE"
          class="ch.qos.logback.core.rolling.RollingFileAppender">

    <file>logs/application.log</file>

    <rollingPolicy
        class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">

        <fileNamePattern>
            logs/application.%d{yyyy-MM-dd}.%i.log.gz
        </fileNamePattern>

        <maxFileSize>100MB</maxFileSize>

        <maxHistory>30</maxHistory>

        <totalSizeCap>5GB</totalSizeCap>

    </rollingPolicy>

    <encoder>
        <pattern>%d %-5level [%thread] %logger - %msg%n</pattern>
    </encoder>

</appender>
```

This configuration:

- Rotates logs daily.
- Creates additional files when the size limit is reached.
- Compresses archived logs.
- Retains up to 30 periods of history.
- Limits archived log storage to 5 GB.

### Important Production Consideration

In Kubernetes and containerized environments, applications generally write logs to stdout and stderr.

The container runtime, node agent or logging platform handles collection and rotation.

Avoid maintaining independent file rotation inside containers unless the deployment architecture explicitly requires it.

---

## 11. Log Retention

Log retention defines how long logs must be stored before deletion or archival.

Different log categories may require different retention periods.

Example:

| Log Type | Example Retention |
|---|---|
| DEBUG logs | 7 days |
| General application logs | 30 days |
| Production ERROR logs | 90 days |
| Security audit logs | According to compliance policy |
| Financial transaction audit records | According to regulatory and business requirements |

These are illustrative values, not universal legal requirements.

### Why Log Retention Matters

1. Incident investigation.
2. Security investigations.
3. Regulatory compliance.
4. Operational troubleshooting.
5. Cost management.
6. Historical trend analysis.

### Retention Strategy

A practical enterprise strategy may look like:

```text
Application Logs
       |
       v
Hot Storage
(Frequent Search)
       |
       v
Warm Storage
(Less Frequent Search)
       |
       v
Cold Storage
(Long-Term Archive)
       |
       v
Expiration / Deletion
```

### Hot, Warm and Cold Storage

| Storage | Usage |
|---|---|
| Hot | Recent logs that require fast searching |
| Warm | Older logs accessed occasionally |
| Cold | Long-term archived logs with infrequent access |

### Important Security Considerations

Retention policies should define:

- Who can access archived logs.
- Whether logs are encrypted.
- How long each category is retained.
- Whether legal holds prevent deletion.
- How deletion is verified.
- Whether backups contain the same sensitive data.

Never retain logs indefinitely without a valid business or compliance requirement.

---

## 12. Sensitive Data Masking

Sensitive data masking means removing, hiding or replacing confidential information before it is written to logs.

Applications frequently process sensitive information such as:

- Passwords.
- Access tokens.
- Refresh tokens.
- API keys.
- Session IDs.
- Credit card information.
- Personal identification numbers.
- Email addresses.
- Phone numbers.
- Customer personal information.

Logging sensitive information can create security and compliance risks.

### Unsafe Logging

```java
log.info("User login request: {}", loginRequest);
```

Suppose the request contains:

```json
{
  "username": "user@example.com",
  "password": "SecretPassword123"
}
```

The password could be written into the logs.

This is a security vulnerability.

### Safe Logging

```java
log.info(
    "Login attempt received for username: {}",
    maskEmail(loginRequest.getUsername())
);
```

Example masked output:

```text
Login attempt received for username: u***@example.com
```

### Masking a Phone Number

```java
public String maskPhoneNumber(String phone) {

    if (phone == null || phone.length() < 4) {
        return "****";
    }

    return "******" + phone.substring(phone.length() - 4);
}
```

Example:

```text
9876543210
```

Output:

```text
******3210
```

### Masking Email

```java
public String maskEmail(String email) {

    if (email == null || !email.contains("@")) {
        return "****";
    }

    String[] parts = email.split("@", 2);

    String username = parts[0];

    String maskedUsername =
            username.length() <= 1
                    ? "*"
                    : username.substring(0, 1) + "***";

    return maskedUsername + "@" + parts[1];
}
```

### Sensitive Data That Should Never Be Logged

| Sensitive Data | Recommended Handling |
|---|---|
| Password | Never log |
| Access token | Never log |
| Refresh token | Never log |
| API secret | Never log |
| Private key | Never log |
| Session cookie | Never log |
| Card security code | Never log |
| Phone number | Mask or avoid logging |
| Email | Mask or avoid logging |
| Customer identifier | Use a controlled internal identifier where appropriate |

### Important: Masking vs Redaction

- Masking replaces part of the value with characters such as `****`.
- Redaction removes the sensitive value completely.
- Tokenization replaces sensitive data with a reference token.

For passwords, credentials, and authentication tokens, complete exclusion or redaction is preferable to partial masking.

### Production Best Practices

1. Never log complete request or response bodies by default.
2. Avoid logging authentication headers.
3. Use centralized masking policies.
4. Apply masking before logs reach external platforms.
5. Restrict access to log storage.
6. Review logs during security testing.
7. Ensure exceptions do not expose secrets.
8. Do not assume that structured logging automatically protects sensitive data.

---

## 13. Audit Logs

Audit logs record important security-related and business-related activities.

They help answer:

- Who performed an action?
- What action was performed?
- When did it happen?
- Which resource was affected?
- Was the operation successful or unsuccessful?
- What was the previous state and resulting state, where appropriate?

### Application Logs vs Audit Logs

| Feature | Application Logs | Audit Logs |
|---|---|---|
| Purpose | Troubleshooting and operations | Accountability and compliance |
| Content | Technical events and errors | Important user and system activities |
| Example | Database timeout | User updated compliance control |
| Format | Often flexible | Usually standardized |
| Access | Developers and operations teams | Restricted authorized personnel |
| Retention | Operational policy | Business and compliance policy |
| Integrity | Operational controls | Stronger tamper-resistance requirements |

### Example Audit Event

Suppose a user updates a compliance control.

```json
{
  "eventType": "COMPLIANCE_CONTROL_UPDATED",
  "actorId": "user-101",
  "resourceType": "COMPLIANCE_CONTROL",
  "resourceId": "CTRL-5001",
  "timestamp": "2026-12-13T10:30:20Z",
  "action": "UPDATE",
  "result": "SUCCESS",
  "correlationId": "corr-5001"
}
```

This record provides an auditable history of the action.

### Recommended Audit Log Fields

| Field | Purpose |
|---|---|
| eventId | Unique audit event identifier |
| timestamp | Event time |
| actorId | User or system performing the action |
| actorType | Human user or service |
| action | CREATE, UPDATE, DELETE, LOGIN, etc. |
| resourceType | Type of affected resource |
| resourceId | Identifier of the affected resource |
| result | SUCCESS or FAILURE |
| source | Application or system where event originated |
| correlationId | Connects related activity |
| reason | Business justification where required |

### Spring Boot Audit Logging Example

```java
@Service
@Slf4j
public class ComplianceService {

    public void updateControl(
            String controlId,
            String userId
    ) {

        // Perform business operation

        log.info(
            "AUDIT eventType=CONTROL_UPDATED " +
            "actorId={} resourceId={} result=SUCCESS",
            userId,
            controlId
        );
    }
}
```

This illustrates the concept, but production audit events should preferably use a dedicated audit service or structured audit-event model.

For reliable audit recording, consider storing the audit event transactionally with the business change or using the transactional outbox pattern.

### Audit Logging Architecture

```text
User Action
     |
     v
Spring Boot API
     |
     v
Business Service
     |
     +------------------+
     |                  |
     v                  v
Business Database   Audit Event
                        |
                        v
                 Audit Storage
                        |
                        v
                 Security Dashboard
```

### Important Audit Log Security Practices

1. Restrict write and read permissions.
2. Prevent unauthorized modification or deletion.
3. Use append-only or tamper-evident storage where appropriate.
4. Synchronize system clocks.
5. Record actor and resource identifiers.
6. Avoid storing passwords and access tokens.
7. Monitor access to audit records.
8. Define retention and legal-hold policies.
9. Ensure failed and denied actions are recorded where relevant.
10. Protect audit records independently from ordinary application logs.

### Audit Logs in Enterprise Applications

In a Telecom Governance or Control Tower platform, audit events may include:

- User login and logout.
- Role assignment and removal.
- Compliance control creation.
- Compliance control modification.
- Approval and rejection of workflows.
- Configuration changes.
- Report downloads.
- Permission changes.
- Administrative actions.

For example, when a user changes a compliance control from `PENDING` to `APPROVED`, the platform should record who approved it and when.

---

## 14. Logging in Spring Boot Microservices: End-to-End Example

Consider a system with three microservices:

```text
Client
  |
  v
API Gateway
  |
  v
Control Tower Service
  |
  v
Compliance Service
  |
  v
Database
```

### Step 1: Request Arrives

The API Gateway receives:

```http
POST /api/compliance/reports
```

It establishes:

```text
requestId = req-1001
correlationId = corr-5001
```

### Step 2: Add Context to MDC

```java
MDC.put("requestId", requestId);
MDC.put("correlationId", correlationId);
```

### Step 3: Log Business Processing

```java
log.info("Compliance report request received");
```

### Step 4: Propagate Context

The Control Tower service forwards the correlation ID to the Compliance service through an HTTP header.

```http
X-Correlation-ID: corr-5001
```

### Step 5: Record Failure

If the database is unavailable:

```java
log.error(
    "Unable to retrieve compliance controls",
    exception
);
```

### Step 6: Search Centralized Logs

The engineer searches:

```text
correlationId = corr-5001
```

The log platform displays all related events.

### Step 7: Audit Important Actions

If a user approved the report before a later operation failed, the audit system preserves the approval event independently of ordinary diagnostic logs.

### Example JSON Log

```json
{
  "timestamp": "2026-12-13T10:30:20Z",
  "level": "ERROR",
  "service": "compliance-service",
  "environment": "production",
  "requestId": "req-1002",
  "correlationId": "corr-5001",
  "traceId": "trace-9001",
  "message": "Unable to retrieve compliance controls",
  "exception": "DataAccessException"
}
```

The log platform can filter by service, level, request ID, correlation ID or trace ID.

---

## 15. Logging Best Practices for Production

### Application Design

- Use SLF4J instead of coupling application code to a logging implementation.
- Use parameterized logging.
- Use meaningful log messages.
- Select appropriate logging levels.
- Prefer structured JSON logs for distributed applications.
- Include service and environment metadata.

### Performance

- Avoid excessive TRACE and DEBUG logs.
- Avoid expensive operations when DEBUG logging is disabled.
- Avoid logging huge objects or complete request bodies.
- Use asynchronous appenders only after understanding their buffering and loss behavior.
- Monitor logging volume and ingestion costs.

Example of parameterized logging:

```java
log.debug(
    "Processing controlId: {}",
    controlId
);
```

Avoid unnecessary string construction:

```java
log.debug(
    "Processing controlId: " + controlId
);
```

Parameterized logging can avoid unnecessary formatting work when the corresponding log level is disabled.

For expensive argument calculations, use an explicit level check or an appropriate lazy logging approach.

### Security

- Never log credentials or authentication tokens.
- Mask personally identifiable information.
- Restrict access to log platforms.
- Protect logs during transmission and storage.
- Separate audit logs from diagnostic logs.
- Monitor unusual log access.

### Distributed Systems

- Propagate correlation IDs.
- Include trace IDs and span IDs where available.
- Propagate context through HTTP and Kafka.
- Handle MDC context across asynchronous execution.
- Standardize field names across microservices.

### Operations

- Configure log rotation where file-based logging is used.
- Define retention policies.
- Monitor disk usage and ingestion volume.
- Configure alerts for important errors.
- Ensure clocks are synchronized.
- Prefer centralized log collection.

---

## 16. Common Logging Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Logging everything at INFO | Excessive noise | Select correct levels |
| Logging passwords | Security exposure | Never log credentials |
| Logging full request objects | May expose sensitive data | Log safe identifiers |
| No correlation ID | Difficult distributed debugging | Propagate correlation IDs |
| No MDC cleanup | Context leakage across reused threads | Clear MDC in finally |
| No log rotation | Disk exhaustion | Configure rotation or platform-managed collection |
| No retention policy | Storage cost and compliance risk | Define retention by log category |
| Swallowing exceptions | Failure becomes invisible | Log and propagate or handle explicitly |
| Logging exceptions without stack traces | Difficult debugging | Pass the exception object |
| Using logs as the only audit mechanism | Weak accountability and integrity | Dedicated audit architecture |

---

## 17. Interview Questions and Answers

### Q1. What is logging and why is it important?

Logging records application events, errors, warnings and business activities. It helps developers debug issues, monitor application behavior, investigate production failures and maintain operational visibility.

### Q2. Explain the five logging levels.

- TRACE: Extremely detailed execution information.
- DEBUG: Detailed troubleshooting information.
- INFO: Important normal application events.
- WARN: Potential problems that need attention.
- ERROR: Failures requiring investigation.

### Q3. What is the difference between DEBUG and INFO?

DEBUG provides detailed information mainly for troubleshooting. INFO records important events during normal application execution.

For example, fetching internal data can be DEBUG, while successful report generation can be INFO.

### Q4. What is structured logging?

Structured logging stores log events as named fields instead of plain text.

For example, a JSON log can contain `timestamp`, `level`, `service`, `requestId` and `message`.

It makes filtering, searching and automated analysis easier.

### Q5. What is JSON logging?

JSON logging writes log events as JSON objects, usually one object per line. Centralized logging systems can parse and index the fields automatically.

### Q6. What is a correlation ID?

A correlation ID is a unique identifier used to connect related operations across multiple services.

It helps engineers trace a logical business request through a distributed system.

### Q7. What is the difference between request ID and correlation ID?

A request ID generally identifies an individual request handled by one service. A correlation ID connects multiple related requests and operations across services.

### Q8. What is MDC?

MDC stands for Mapped Diagnostic Context. It stores contextual key-value information, such as request ID and correlation ID, so logging frameworks can automatically include these values in log messages.

### Q9. Why should MDC be cleared?

Traditional MDC implementations commonly use thread-local storage. Application servers reuse threads, so failing to clear MDC can cause context from one request to appear in another request's logs.

Always clean it up in a `finally` block.

### Q10. Does MDC automatically propagate across CompletableFuture?

No. MDC does not automatically propagate across all asynchronous thread boundaries.

We need to capture the MDC context and restore it in the worker thread, for example by using a Spring `TaskDecorator`.

### Q11. What is centralized logging?

Centralized logging collects logs from multiple services into one platform such as Elasticsearch, OpenSearch, Splunk or Grafana Loki.

It makes distributed debugging and monitoring easier.

### Q12. What is the ELK Stack?

ELK consists of Elasticsearch, Logstash and Kibana.

- Elasticsearch stores and searches logs.
- Logstash processes log events.
- Kibana provides visualization and dashboards.

### Q13. What is log rotation?

Log rotation periodically archives and replaces log files to prevent unlimited disk growth.

It can be based on time, file size or both.

### Q14. What is log retention?

Log retention defines how long logs are stored before they are deleted or archived.

Different log types may require different retention periods.

### Q15. What is sensitive data masking?

It hides or removes confidential information before logging.

For example, an email address might be partially masked, while passwords and authentication tokens should never be logged.

### Q16. What is the difference between application logs and audit logs?

Application logs primarily support debugging and operational troubleshooting. Audit logs record important user and system activities for accountability, security investigations and compliance.

### Q17. How would you debug a failure across multiple microservices?

I would search centralized logs using the correlation ID or trace ID. Then I would inspect the request flow across the API Gateway and downstream services, identify the first failure and examine its exception, dependencies and timing.

### Q18. How do you implement correlation IDs in Spring Boot?

I would implement a servlet filter using `OncePerRequestFilter`. It would extract a validated incoming correlation ID or generate a new one, add it to MDC, propagate it through downstream requests and remove it after processing.

### Q19. How do you implement logging in a production Spring Boot application?

I would use SLF4J with Logback, configure appropriate logging levels, produce structured JSON logs, include request and correlation IDs, mask sensitive information, forward logs to a centralized platform and configure retention and access controls.

### Q20. Should we log every database query in production?

No. Logging every SQL query can create excessive log volume, expose sensitive information and affect performance. I would enable SQL logging selectively during controlled troubleshooting and use database monitoring or tracing for regular performance analysis.

---

## 18. Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| TRACE | Most detailed execution logs |
| DEBUG | Troubleshooting information |
| INFO | Normal important events |
| WARN | Potential problems |
| ERROR | Application failures |
| SLF4J | Logging abstraction |
| Logback | Common Spring Boot logging implementation |
| Structured logging | Logs stored as named fields |
| JSON logging | Structured logs in JSON format |
| Correlation ID | Connects related operations |
| Request ID | Identifies an individual request |
| MDC | Stores contextual logging information |
| Centralized logging | Collects logs from multiple services |
| ELK | Elasticsearch, Logstash, Kibana |
| Log rotation | Archives and creates log files |
| Log retention | Defines how long logs are stored |
| Masking | Hides sensitive values |
| Audit logs | Records important user and system activities |
| Trace ID | Identifies a distributed trace |
| Span ID | Identifies an operation within a trace |

---

## 19. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] All five logging levels and their appropriate usage.
- [ ] SLF4J, Logback and Log4j2 differences.
- [ ] Structured logging and JSON logging.
- [ ] Correlation ID generation and propagation.
- [ ] Request ID implementation using `OncePerRequestFilter`.
- [ ] MDC configuration and cleanup.
- [ ] MDC propagation across asynchronous tasks.
- [ ] Correlation ID propagation through Kafka headers.
- [ ] Centralized logging architecture.
- [ ] ELK, OpenSearch, Splunk and Grafana Loki fundamentals.
- [ ] Log rotation and retention policies.
- [ ] Sensitive data masking and redaction.
- [ ] Application logs vs audit logs.
- [ ] Connecting logs with distributed traces.
- [ ] Debugging a production failure using correlation IDs.

**Most important practical interview scenario:**

"One API request passes through four Spring Boot microservices, and the final operation fails. How will you identify where the failure happened?"

A strong answer should mention correlation IDs, MDC, structured JSON logs, centralized logging, trace IDs, downstream service investigation and exception stack traces.

# 8.2 Logging Technologies

## 1. Introduction to Logging Technologies

In enterprise applications, especially Spring Boot microservices, logging technologies help capture, process, store, search and visualize application logs.

Consider a distributed application containing multiple microservices:

```text
                 Client
                   |
                   v
              API Gateway
                   |
          +--------+--------+
          |                 |
          v                 v
   Control Tower       Compliance
      Service            Service
          |                 |
          v                 v
       Database           Database
```

Each service generates logs independently.

To manage these logs, we need different logging technologies.

The logging architecture generally contains four layers:

1. Logging API: Provides logging methods to application developers.
2. Logging implementation: Writes log events to console, files or other destinations.
3. Log collection and processing: Collects, transforms and forwards logs.
4. Log storage and visualization: Stores, searches and displays logs.

### Complete Logging Architecture

```text
+----------------------------------+
|       Spring Boot Application   |
|                                  |
|  log.info() / log.error()        |
+----------------------------------+
                 |
                 v
+----------------------------------+
|          SLF4J                   |
|       Logging Facade             |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Logging Implementation           |
|                                  |
|  Logback / Log4j2                |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Log Output                       |
|                                  |
| Console / File / JSON            |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Log Collection                   |
|                                  |
| Fluent Bit / Fluentd             |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Log Processing and Storage       |
|                                  |
| Logstash / Elasticsearch / Loki  |
+----------------------------------+
                 |
                 v
+----------------------------------+
| Visualization and Search         |
|                                  |
| Kibana / Grafana                 |
+----------------------------------+
```

---

## 2. SLF4J

### 2.1 What Is SLF4J?

SLF4J stands for Simple Logging Facade for Java.

It is a logging abstraction that provides a common API for Java applications.

It allows application developers to write logging statements without depending directly on a specific logging implementation.

For example:

```java
log.info("Application started");

log.debug("Fetching compliance controls");

log.error("Database connection failed");
```

The application uses SLF4J APIs, while an underlying logging provider performs the actual logging.

### 2.2 Why Do We Need SLF4J?

Suppose an application directly uses Logback APIs:

```java
ch.qos.logback.classic.Logger logger;
```

If the project later switches to Log4j2, application code may need changes.

SLF4J avoids this tight coupling.

```text
       Spring Boot Application
                 |
                 v
               SLF4J
                 |
          +------+------+
          |             |
          v             v
        Logback       Log4j2
```

The application can retain the same SLF4J logging API while the underlying provider changes.

### 2.3 SLF4J Example

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class ComplianceService {

    private static final Logger log =
            LoggerFactory.getLogger(ComplianceService.class);

    public void processCompliance() {

        log.info("Starting compliance processing");

        log.debug("Loading compliance controls");

        log.warn("Some controls are missing");

        log.error("Compliance processing failed");
    }
}
```

### 2.4 Parameterized Logging

SLF4J supports parameterized messages.

```java
log.info(
    "Processing compliance control: {}",
    controlId
);
```

Multiple parameters:

```java
log.info(
    "User {} updated control {}",
    userId,
    controlId
);
```

Why is this useful?

Parameterized logging can avoid unnecessary message formatting when a particular logging level is disabled.

Avoid unnecessary string concatenation:

```java
log.debug("Processing control: " + controlId);
```

Prefer:

```java
log.debug("Processing control: {}", controlId);
```

For expensive argument calculations, use an explicit level check or a suitable lazy logging approach.

### 2.5 SLF4J With Lombok

Lombok provides the `@Slf4j` annotation to generate a logger automatically.

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

@Slf4j
@Service
public class ComplianceService {

    public void process() {

        log.info("Processing compliance request");

        log.debug("Loading compliance data");

        log.error("Unable to process compliance request");
    }
}
```

No manual `LoggerFactory` declaration is required.

### 2.6 SLF4J Bindings and Providers

SLF4J is an abstraction, not the actual logging engine.

An appropriate provider or implementation must be available at runtime.

Common combinations include:

| SLF4J API | Provider |
|---|---|
| SLF4J 2.x | Logback compatible with SLF4J 2.x |
| SLF4J 2.x | Log4j2 SLF4J provider |
| SLF4J 1.7.x | Compatible SLF4J binding |

Important: SLF4J 2.x uses a service-provider mechanism. Do not mix incompatible versions or add multiple competing providers.

### 2.7 SLF4J in Spring Boot

Spring Boot uses SLF4J as the logging API and commonly uses Logback as its default logging implementation.

You can configure logging in `application.yml`:

```yaml
logging:
  level:
    root: INFO
    com.example: DEBUG
    org.springframework: WARN
```

### When Should We Use SLF4J?

- When developing Java applications.
- When building Spring Boot microservices.
- When we want to avoid implementation-specific logging APIs.
- When we may change logging implementations in the future.

---

## 3. Logback

### 3.1 What Is Logback?

Logback is a Java logging framework and is the default logging implementation commonly used by Spring Boot.

It is designed as a successor to the older Log4j 1.x framework.

Logback works with SLF4J.

### 3.2 Logback Architecture

```text
Spring Boot Application
          |
          v
        SLF4J
          |
          v
        Logback
          |
     +----+----+
     |         |
     v         v
 Console     File
 Appender   Appender
     |         |
     v         v
  Terminal  Log Files
```

### 3.3 Important Logback Components

| Component | Purpose |
|---|---|
| Logger | Generates logging events |
| Appender | Defines where logs are written |
| Encoder | Converts logging events into output format |
| Layout | Formats log events, where supported |
| Filter | Determines whether events should be processed |
| Rolling Policy | Defines how log files are rotated |

### 3.4 Logger

A logger is responsible for creating log events.

```java
private static final Logger log =
        LoggerFactory.getLogger(ComplianceService.class);
```

It supports logging levels such as:

```java
log.trace("Trace message");
log.debug("Debug message");
log.info("Info message");
log.warn("Warning message");
log.error("Error message");
```

### 3.5 Appenders

An appender defines where logs are written.

Common appenders include:

| Appender | Purpose |
|---|---|
| ConsoleAppender | Writes logs to console |
| FileAppender | Writes logs to a file |
| RollingFileAppender | Writes logs to files with rotation |
| SocketAppender | Sends logs over a network |
| AsyncAppender | Processes log events asynchronously |

Example:

```xml
<configuration>

    <appender name="CONSOLE"
              class="ch.qos.logback.core.ConsoleAppender">

        <encoder>
            <pattern>
                %d{yyyy-MM-dd HH:mm:ss}
                %-5level
                [%thread]
                %logger{36}
                - %msg%n
            </pattern>
        </encoder>

    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>

</configuration>
```

### 3.6 RollingFileAppender

A RollingFileAppender writes logs to files and rotates them based on configured policies.

Example:

```xml
<configuration>

    <appender name="FILE"
              class="ch.qos.logback.core.rolling.RollingFileAppender">

        <file>logs/application.log</file>

        <rollingPolicy
            class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">

            <fileNamePattern>
                logs/application.%d{yyyy-MM-dd}.%i.log.gz
            </fileNamePattern>

            <maxFileSize>100MB</maxFileSize>

            <maxHistory>30</maxHistory>

            <totalSizeCap>5GB</totalSizeCap>

        </rollingPolicy>

        <encoder>
            <pattern>%d %-5level [%thread] %logger - %msg%n</pattern>
        </encoder>

    </appender>

    <root level="INFO">
        <appender-ref ref="FILE"/>
    </root>

</configuration>
```

This configuration:

- Creates log files based on date.
- Creates additional files when the size limit is reached.
- Compresses archived files.
- Retains up to 30 periods of history.
- Limits archived file storage to 5 GB.

### 3.7 Logback Configuration in Spring Boot

Spring Boot supports:

- `application.properties`
- `application.yml`
- `logback-spring.xml`

Example:

```yaml
logging:
  level:
    root: INFO
    com.example.service: DEBUG
    org.hibernate.SQL: DEBUG

  file:
    name: logs/application.log
```

For advanced rolling policies, appenders, filters and JSON encoders, use `logback-spring.xml`.

### 3.8 Logback vs SLF4J

| Feature | SLF4J | Logback |
|---|---|---|
| Type | Logging abstraction | Logging implementation |
| Responsibility | Provides logging API | Processes and writes logs |
| Configuration | API/provider selection | Append­ers, filters and policies |
| Output | Depends on provider | Console, files and configured destinations |
| Spring Boot | Used as logging API | Common default implementation |

### When Should We Use Logback?

- When developing Spring Boot applications.
- When we need file-based logging.
- When we need rolling policies.
- When we need filters and appenders.
- When the default Spring Boot logging implementation is sufficient.

---

## 4. Log4j2

### 4.1 What Is Log4j2?

Apache Log4j2 is a Java logging framework used to generate, process and route application logs.

It is an alternative to Logback.

It provides:

- Synchronous logging.
- Asynchronous logging.
- Multiple appenders.
- Rolling file policies.
- Filters.
- Custom layouts.
- Structured logging support.

### 4.2 Log4j2 Architecture

```text
Spring Boot Application
          |
          v
        SLF4J
          |
          v
        Log4j2
          |
     +----+----+
     |         |
     v         v
 Console    Rolling File
 Appender    Appender
     |         |
     v         v
 Terminal  Archived Logs
```

When SLF4J is used with Log4j2, configure the compatible Log4j2 SLF4J provider.

Avoid including Logback and competing Log4j2 providers simultaneously.

### 4.3 Log4j2 Maven Dependency

For a Spring Boot application using the standard dependency management, exclude the default logging starter and add the Log4j2 starter.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
```

In an existing project, make sure the exclusion is applied to the dependency path that brings in the default logging starter. Follow the Spring Boot dependency management rather than manually mixing incompatible versions.

### 4.4 Log4j2 Example

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class ComplianceService {

    private static final Logger log =
            LoggerFactory.getLogger(ComplianceService.class);

    public void process() {

        log.info("Compliance processing started");

        log.debug("Fetching compliance records");

        log.error("Compliance processing failed");
    }
}
```

Notice that application code still uses SLF4J.

The underlying provider is Log4j2.

### 4.5 Log4j2 Configuration

Spring Boot applications can use `log4j2-spring.xml`.

Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<Configuration status="WARN">

    <Appenders>

        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout
                pattern="%d{yyyy-MM-dd HH:mm:ss} %-5level [%t] %c - %msg%n"/>
        </Console>

        <RollingFile name="File"
                     fileName="logs/application.log"
                     filePattern="logs/application-%d{yyyy-MM-dd}-%i.log.gz">

            <PatternLayout
                pattern="%d %-5level [%t] %c - %msg%n"/>

            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="100 MB"/>
            </Policies>

            <DefaultRolloverStrategy max="30"/>

        </RollingFile>

    </Appenders>

    <Loggers>

        <Root level="info">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="File"/>
        </Root>

    </Loggers>

</Configuration>
```

### 4.6 Asynchronous Logging in Log4j2

Log4j2 supports asynchronous logging using a separate thread to process log events.

Why is this useful?

In high-throughput applications, synchronous logging can add latency to application threads, particularly when output operations are slow.

Asynchronous logging can reduce this impact by separating application execution from log output processing.

However, asynchronous logging introduces trade-offs:

- Events may be lost during abrupt process termination if not safely flushed.
- Buffers can fill up.
- Backpressure and blocking behavior must be considered.
- Exception handling and ordering require attention.

Log4j2 asynchronous logging commonly uses the LMAX Disruptor library.

### 4.7 Logback vs Log4j2

| Feature | Logback | Log4j2 |
|---|---|---|
| Type | Logging implementation | Logging implementation |
| SLF4J support | Yes | Yes, through provider |
| Spring Boot default | Common default | Requires configuration |
| Asynchronous logging | AsyncAppender | AsyncAppender and asynchronous loggers |
| Configuration | XML and Spring Boot properties | XML, JSON and other supported formats |
| Rolling files | Supported | Supported |
| Performance | Depends on workload and configuration | Depends on workload and configuration |

Neither implementation is universally faster. Benchmark with your actual workload and configuration.

### When Should We Use Log4j2?

- When an enterprise application standardizes on Log4j2.
- When advanced asynchronous logging features are required.
- When the organization already has Log4j2 configuration and operational expertise.
- When its features align with application logging requirements.

---

## 5. ELK Stack

### 5.1 What Is ELK?

ELK stands for:

- Elasticsearch.
- Logstash.
- Kibana.

It is a popular stack for centralized logging and log analytics.

It collects logs from multiple applications, processes them, stores them and provides a user interface for searching and visualization.

### 5.2 ELK Architecture

```text
+------------------+
| Spring Boot App  |
+------------------+
         |
         v
+------------------+
| Application Logs |
+------------------+
         |
         v
+------------------+
| Logstash         |
| Collect/Process  |
+------------------+
         |
         v
+------------------+
| Elasticsearch    |
| Store/Search     |
+------------------+
         |
         v
+------------------+
| Kibana           |
| Search/Dashboard |
+------------------+
```

### 5.3 Example Enterprise Scenario

Suppose a Telecom Governance platform contains:

- Control Tower Service.
- NMS Service.
- Compliance Service.
- Reporting Service.
- Notification Service.

Each service generates thousands of log events.

ELK provides one centralized location where engineers can search logs across all services.

For example:

```text
service = compliance-service
level = ERROR
correlationId = corr-10001
```

The engineer can inspect all matching log events.

### 5.4 Advantages of ELK

1. Centralized log management.
2. Full-text log searching.
3. Structured field filtering.
4. Dashboards and visualizations.
5. Historical analysis.
6. Alerting integrations.
7. Troubleshooting distributed applications.

---

## 6. Elasticsearch

### 6.1 What Is Elasticsearch?

Elasticsearch is a distributed search and analytics engine built on Apache Lucene.

It stores and indexes data so users can search and analyze large volumes of information.

In an ELK architecture, Elasticsearch commonly stores application log events.

### 6.2 How Elasticsearch Works

Elasticsearch stores data as JSON documents.

Example log document:

```json
{
  "@timestamp": "2026-12-13T10:30:20Z",
  "service": "compliance-service",
  "level": "ERROR",
  "message": "Database connection failed",
  "correlationId": "corr-10001"
}
```

The document is indexed to make searching efficient.

### 6.3 Important Elasticsearch Concepts

| Concept | Meaning |
|---|---|
| Document | Individual JSON record |
| Index | Logical collection of documents |
| Field | Individual attribute in a document |
| Mapping | Defines field data types and indexing behavior |
| Shard | Partition of an index |
| Replica | Copy of a shard |
| Node | Running Elasticsearch instance |
| Cluster | Collection of connected nodes |

### 6.4 Index

An index is a logical collection of related documents.

For example:

```text
application-logs-2026.12.13
security-logs-2026.12.13
audit-logs-2026.12.13
```

An organization can organize logs by date, application, environment or category.

### 6.5 Sharding

Elasticsearch divides an index into smaller units called shards.

Sharding helps distribute storage and search workloads across multiple nodes.

Example:

```text
Application Logs Index
          |
     +----+----+
     |         |
     v         v
  Shard 0   Shard 1
     |         |
     v         v
  Node A    Node B
```

### 6.6 Replicas

A replica is a copy of a primary shard.

Replicas provide:

- High availability.
- Redundancy.
- Additional search capacity.

Example:

```text
Primary Shard
     |
     v
Replica Shard
```

If a node fails, an available replica can help maintain index availability.

### 6.7 Elasticsearch Query Example

Search for ERROR logs:

```json
{
  "query": {
    "term": {
      "level.keyword": "ERROR"
    }
  }
}
```

Search by correlation ID:

```json
{
  "query": {
    "term": {
      "correlationId.keyword": "corr-10001"
    }
  }
}
```

Exact field names and whether `.keyword` is required depend on the index mapping.

### 6.8 Elasticsearch in Production

Important considerations:

- Index lifecycle management.
- Shard sizing.
- Replica configuration.
- Storage capacity.
- Search performance.
- Access control.
- Encryption.
- Retention and deletion.
- Cluster health.

Do not create an excessive number of tiny indices or shards. Index and shard design should reflect the expected data volume and search patterns.

---

## 7. Logstash

### 7.1 What Is Logstash?

Logstash is a data collection and processing pipeline.

It collects data from different sources, transforms it and sends it to destinations such as Elasticsearch.

### 7.2 Logstash Architecture

Logstash mainly has three stages:

1. Input.
2. Filter.
3. Output.

```text
Application Logs
       |
       v
+--------------+
| Input        |
| File/Beats   |
| TCP/HTTP     |
+--------------+
       |
       v
+--------------+
| Filter       |
| Parse/Enrich |
| Transform    |
+--------------+
       |
       v
+--------------+
| Output       |
| Elasticsearch|
+--------------+
```

### 7.3 Input

The input stage collects logs.

Common inputs include:

- File.
- Beats.
- TCP.
- HTTP.
- Kafka.

### 7.4 Filter

The filter stage processes and transforms incoming events.

Examples:

- Parse JSON.
- Extract fields.
- Convert data types.
- Add metadata.
- Remove unwanted fields.
- Normalize timestamps.

### 7.5 Output

The output stage sends processed events to a destination.

Examples:

- Elasticsearch.
- OpenSearch.
- Files.
- Kafka.
- Other supported destinations.

### 7.6 Logstash Configuration Example

```ruby
input {
    beats {
        port => 5044
    }
}

filter {
    json {
        source => "message"
    }

    mutate {
        add_field => {
            "environment" => "production"
        }
    }
}

output {
    elasticsearch {
        hosts => ["http://localhost:9200"]
        index => "application-logs-%{+YYYY.MM.dd}"
    }
}
```

Explanation:

- Input receives events from a Beats-compatible shipper.
- JSON filter parses the JSON contained in the `message` field.
- Mutate adds an environment field.
- Output sends the processed events to Elasticsearch.

In production, configure secure connections, credentials, TLS and suitable index management. Do not hardcode secrets in pipeline configuration.

### 7.7 When Should We Use Logstash?

- When logs require transformation before storage.
- When multiple input formats exist.
- When fields must be normalized.
- When events require enrichment.
- When the organization uses Elasticsearch-based centralized logging.

---

## 8. Kibana

### 8.1 What Is Kibana?

Kibana is a visualization and exploration platform used with Elasticsearch.

It allows developers and operations teams to:

- Search logs.
- Filter events.
- Create dashboards.
- Visualize trends.
- Investigate errors.
- Configure alerts through supported features.

### 8.2 Kibana Architecture

```text
Spring Boot Services
        |
        v
    Logstash
        |
        v
  Elasticsearch
        |
        v
      Kibana
        |
        +---- Log Search
        |
        +---- Dashboards
        |
        +---- Visualizations
        |
        +---- Alerts
```

### 8.3 Example: Production Error Dashboard

Suppose the Compliance Service is generating many errors.

A Kibana dashboard can show:

- Total ERROR events.
- Error count by service.
- Error count over time.
- Most common exception types.
- Slow API requests.
- Requests grouped by correlation ID.

Example dashboard:

```text
+-------------------------------------------+
|        Production Logging Dashboard       |
+-------------------------------------------+
| Total Errors: 250                         |
|                                           |
| Errors by Service                         |
| Compliance: 120                           |
| Control Tower: 80                         |
| Reporting: 50                             |
|                                           |
| Most Common Errors                        |
| Database Timeout                          |
| NullPointerException                      |
| External API Failure                      |
+-------------------------------------------+
```

### 8.4 Kibana Query Example

Search for errors in a particular service:

```text
service : "compliance-service"
AND level : "ERROR"
```

Search for a specific correlation ID:

```text
correlationId : "corr-10001"
```

The exact query syntax depends on the selected Kibana search language and field mapping.

### 8.5 When Should We Use Kibana?

- When an organization uses Elasticsearch.
- When developers need to investigate production logs.
- When operations teams need dashboards.
- When error trends need to be analyzed.
- When teams need searchable centralized logs.

---

## 9. Fluent Bit

### 9.1 What Is Fluent Bit?

Fluent Bit is a lightweight, high-performance log processor and forwarder.

It collects logs from applications, containers and infrastructure and forwards them to centralized logging systems.

It is commonly used in Kubernetes environments.

### 9.2 Why Do We Need Fluent Bit?

Consider a Kubernetes cluster containing many pods.

Each Spring Boot microservice writes logs to stdout and stderr.

Fluent Bit can run as a node-level agent and collect logs from containers.

```text
Kubernetes Cluster
        |
        +----------------------+
        |                      |
        v                      v
   Node 1                 Node 2
        |                      |
   +----+----+            +----+----+
   |         |            |         |
   v         v            v         v
  Pod A     Pod B        Pod C     Pod D
   |         |            |         |
   +----+----+            +----+----+
        |                      |
        v                      v
   Fluent Bit             Fluent Bit
        |                      |
        +----------+-----------+
                   |
                   v
           Centralized Logging
```

### 9.3 Fluent Bit Architecture

Fluent Bit commonly uses:

1. Input.
2. Parser.
3. Filter.
4. Buffer.
5. Output.

| Component | Purpose |
|---|---|
| Input | Collects logs |
| Parser | Extracts structured fields |
| Filter | Modifies or enriches events |
| Buffer | Temporarily stores events |
| Output | Sends events to a destination |

### 9.4 Fluent Bit Example Configuration

```ini
[SERVICE]
    Flush        5
    Log_Level    info

[INPUT]
    Name         tail
    Path         /var/log/containers/*.log
    Tag          application.*

[FILTER]
    Name         kubernetes
    Match        application.*
    Merge_Log    On

[OUTPUT]
    Name         es
    Match        application.*
    Host         elasticsearch
    Port         9200
    Index        application-logs
```

This is an illustrative configuration. Actual Kubernetes deployments require appropriate input parsing, metadata permissions, buffering, authentication and TLS configuration.

### 9.5 Fluent Bit Advantages

- Lightweight resource footprint.
- Suitable for Kubernetes.
- Efficient log forwarding.
- Supports many input and output plugins.
- Supports buffering and filtering.
- Can forward logs to Elasticsearch, Loki and other destinations.

### When Should We Use Fluent Bit?

- When running applications on Kubernetes.
- When collecting logs from many containers.
- When resource consumption matters.
- When a lightweight log forwarding agent is required.

---

## 10. Fluentd

### 10.1 What Is Fluentd?

Fluentd is an open-source data collector that provides a unified logging layer.

It collects logs from multiple sources, processes them and forwards them to different destinations.

It is commonly used in cloud-native and distributed environments.

### 10.2 Fluentd Architecture

```text
Application Logs
       |
       v
+------------------+
| Fluentd          |
|                  |
| Input            |
| Parser           |
| Filter           |
| Buffer           |
| Output           |
+------------------+
       |
       v
+------------------+
| Log Storage      |
|                  |
| Elasticsearch    |
| OpenSearch       |
| Kafka            |
| Cloud Storage    |
+------------------+
```

### 10.3 Fluentd Configuration Example

```xml
<source>
  @type tail
  path /var/log/application.log
  pos_file /var/log/fluentd/application.pos
  tag application.logs
  <parse>
    @type json
  </parse>
</source>

<filter application.logs>
  @type record_transformer
  <record>
    environment production
  </record>
</filter>

<match application.logs>
  @type elasticsearch
  host elasticsearch
  port 9200
  logstash_format true
</match>
```

Explanation:

- Tail input reads the application log file.
- JSON parser extracts structured fields.
- Record transformer adds environment metadata.
- Elasticsearch output forwards the records.

### 10.4 Fluent Bit vs Fluentd

| Feature | Fluent Bit | Fluentd |
|---|---|---|
| Primary role | Lightweight log processor and forwarder | Flexible log collector and processor |
| Resource usage | Generally lower | Generally higher |
| Architecture | Lightweight C-based implementation | Ruby-based core |
| Plugin ecosystem | Supported plugin ecosystem | Large plugin ecosystem |
| Kubernetes usage | Common node-level agent | Also used in Kubernetes |
| Complex processing | Supports filters and processing | Flexible processing and plugin configuration |
| Best suited for | Efficient collection and forwarding | More complex collection and routing requirements |

They can also work together.

Example:

```text
Kubernetes Pods
      |
      v
Fluent Bit
      |
      v
Fluentd
      |
      v
Elasticsearch
```

Fluent Bit handles lightweight collection, while Fluentd performs additional processing and routing.

However, this architecture is not mandatory. Fluent Bit can forward directly to a supported destination.

---

## 11. Loki

### 11.1 What Is Grafana Loki?

Loki is a log aggregation system designed to store and query logs efficiently.

It is part of the Grafana observability ecosystem.

Loki is often compared with Elasticsearch because both are used for centralized log management, but their indexing approaches differ.

### 11.2 How Loki Works

Loki indexes log labels and stores log content separately.

For example:

```text
{
  service="compliance-service",
  environment="production",
  level="ERROR"
}
```

The actual log content may be:

```text
Database connection failed for compliance request
```

Loki uses labels to identify relevant log streams rather than indexing every word of every log line in the same way as a full-text search engine.

### 11.3 Loki Architecture

```text
Spring Boot Services
        |
        v
  Container Logs
        |
        v
   Log Collector
  (Fluent Bit / Alloy)
        |
        v
       Loki
        |
        v
      Grafana
        |
        +---- Log Explorer
        |
        +---- Dashboards
        |
        +---- Alerts
```

Grafana Alloy and other supported clients can collect and forward logs to Loki. Collector compatibility depends on the configured output and deployment.

### 11.4 Important Loki Concepts

| Concept | Description |
|---|---|
| Log stream | Collection of log entries sharing the same label set |
| Labels | Metadata used to identify streams |
| Log line | Actual text or structured log content |
| LogQL | Query language used to search Loki logs |
| Chunk | Stored group of log entries |
| Grafana | Visualization and exploration interface |

### 11.5 LogQL Example

Search ERROR logs from the Compliance Service:

```text
{service="compliance-service", level="ERROR"}
```

Search for a specific message:

```text
{service="compliance-service"} |= "Database connection failed"
```

Search logs containing an exception:

```text
{service="compliance-service"} |~ "Exception|Error"
```

### 11.6 Loki Advantages

- Efficient label-based log querying.
- Integration with Grafana.
- Designed for high-volume log aggregation.
- Supports object-storage-based deployment architectures.
- Can be used alongside Prometheus and Grafana for observability.

### 11.7 Important Loki Design Consideration: Cardinality

Avoid creating labels with highly variable values.

Bad label examples:

```text
userId
requestId
correlationId
transactionId
```

These values can create a huge number of unique label combinations, increasing index and resource costs.

Prefer labels with relatively stable values:

```text
service
environment
region
level
namespace
```

Keep high-cardinality values inside the log content or structured metadata, where appropriate.

For example:

```json
{
  "service": "compliance-service",
  "level": "ERROR",
  "requestId": "req-10001",
  "correlationId": "corr-50001",
  "message": "Database connection failed"
}
```

### When Should We Use Loki?

- When the organization uses Grafana.
- When log aggregation is required alongside metrics and traces.
- When label-based log searching is sufficient.
- When a Grafana-centered observability platform is preferred.

---

## 12. Elasticsearch vs Loki

Both technologies are used for centralized logging, but their storage and query models differ.

| Feature | Elasticsearch | Loki |
|---|---|---|
| Primary purpose | Search and analytics | Log aggregation and querying |
| Indexing | Inverted index and structured field indexing | Primarily indexes labels |
| Log content | Indexed according to mappings and configuration | Generally stored as log chunks |
| Query | Elasticsearch Query DSL, ES\|QL and other supported interfaces | LogQL |
| Full-text search | Strong full-text search capabilities | Searches log content after selecting streams |
| Storage | Depends on deployment and storage configuration | Commonly uses object storage for chunks |
| Visualization | Kibana | Grafana |
| Use case | Complex search and analytics | Cost-conscious log aggregation and observability |

### Which One Should We Choose?

Choose Elasticsearch when:

- Full-text search is important.
- Complex search and analytics are required.
- The organization already uses the Elastic ecosystem.

Choose Loki when:

- Grafana is already the primary observability platform.
- Label-based filtering is sufficient.
- The team wants a log aggregation system integrated with Grafana.

Neither is universally better. The decision depends on search requirements, log volume, retention, operational expertise and infrastructure cost.

---

## 13. ELK vs Grafana Loki Stack

| Feature | ELK | Loki Stack |
|---|---|---|
| Log collection | Logstash, Beats, Fluent Bit or others | Alloy, Fluent Bit or others |
| Processing | Logstash and ingest pipelines | Collector processing and Loki pipeline features |
| Storage | Elasticsearch | Loki |
| Visualization | Kibana | Grafana |
| Search | Elasticsearch Query DSL and related interfaces | LogQL |
| Indexing | Rich document and field indexing | Label-oriented indexing |
| Common use case | Search-heavy enterprise logging | Grafana-centered observability |

### Example ELK Flow

```text
Spring Boot
    |
    v
Fluent Bit
    |
    v
Logstash
    |
    v
Elasticsearch
    |
    v
Kibana
```

### Example Loki Flow

```text
Spring Boot
    |
    v
Fluent Bit / Alloy
    |
    v
Loki
    |
    v
Grafana
```

Both architectures can support centralized logging across multiple microservices.

---

## 14. Complete Spring Boot Logging Implementation

Let's build a simple production-style logging setup.

### Step 1: Add Logging Dependency

Spring Boot commonly includes logging support through its starter dependencies.

For a typical Spring Boot application, SLF4J and Logback are already available through the default logging setup.

You generally do not need to add them separately.

### Step 2: Create a Service

```java
package com.example.service;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

@Slf4j
@Service
public class ComplianceService {

    public void generateReport(String reportId) {

        log.info(
            "Starting compliance report generation. reportId={}",
            reportId
        );

        try {

            log.debug(
                "Fetching compliance controls. reportId={}",
                reportId
            );

            // Business logic

            log.info(
                "Compliance report generated successfully. reportId={}",
                reportId
            );

        } catch (Exception ex) {

            log.error(
                "Failed to generate compliance report. reportId={}",
                reportId,
                ex
            );

            throw ex;
        }
    }
}
```

### Step 3: Configure Logging

`application.yml`:

```yaml
logging:
  level:
    root: INFO
    com.example: DEBUG
    org.springframework: WARN

  file:
    name: logs/application.log
```

### Step 4: Configure JSON Logging

For a centralized logging platform, configure Logback to produce JSON logs using a compatible JSON encoder.

Example `logback-spring.xml`:

```xml
<configuration>

    <appender name="JSON_CONSOLE"
              class="ch.qos.logback.core.ConsoleAppender">

        <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>

    </appender>

    <root level="INFO">
        <appender-ref ref="JSON_CONSOLE"/>
    </root>

</configuration>
```

### Step 5: Collect Logs

In a Kubernetes deployment:

```text
Spring Boot Container
        |
        v
stdout / stderr
        |
        v
Fluent Bit
        |
        v
Centralized Log Platform
```

### Step 6: Search Logs

The operations team can search:

```text
service = "compliance-service"
AND level = "ERROR"
AND correlationId = "corr-50001"
```

The exact syntax depends on the selected platform.

---

## 15. Logging Technologies in Kubernetes

In Kubernetes, applications generally write logs to standard output and standard error.

The container runtime captures these logs, and a node-level collector forwards them to centralized storage.

### Typical Architecture

```text
                 Kubernetes Cluster
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
        Pod A           Pod B           Pod C
          |              |              |
          v              v              v
       stdout          stdout          stdout
          |              |              |
          +--------------+--------------+
                         |
                         v
                    Fluent Bit
                         |
              +----------+----------+
              |                     |
              v                     v
          Elasticsearch            Loki
              |                     |
              v                     v
            Kibana                Grafana
```

### Why Not Store All Logs Inside the Container?

Container filesystems are generally ephemeral.

When a container is recreated, local files may disappear.

Writing to stdout and stderr allows the container platform and logging agents to collect logs independently of the application's internal file management.

### Production Best Practices

- Write structured logs to stdout and stderr.
- Use a node-level collector.
- Include Kubernetes metadata.
- Configure buffering and retry behavior.
- Protect log destinations with authentication and TLS.
- Monitor dropped log events.
- Apply retention and access-control policies.
- Avoid duplicate collection pipelines.

---

## 16. Logging Technologies Comparison

| Technology | Category | Main Responsibility |
|---|---|---|
| SLF4J | Logging abstraction | Provides logging API |
| Logback | Logging implementation | Generates and writes logs |
| Log4j2 | Logging implementation | Generates and processes logs |
| ELK | Logging stack | Centralized log management |
| Elasticsearch | Search and storage engine | Stores and searches logs |
| Logstash | Processing pipeline | Collects and transforms logs |
| Kibana | Visualization platform | Searches and displays logs |
| Fluent Bit | Log collector | Lightweight collection and forwarding |
| Fluentd | Log collector and processor | Flexible log routing and transformation |
| Loki | Log aggregation system | Stores and queries logs |
| Grafana | Visualization platform | Displays logs, metrics and traces |

### Remember the Main Difference

**SLF4J, Logback and Log4j2** are related to application-side logging.

**Fluent Bit, Fluentd and Logstash** are related to collecting and processing logs.

**Elasticsearch and Loki** are related to log storage and querying.

**Kibana and Grafana** are related to visualization and exploration.

**ELK** is a combination of Elasticsearch, Logstash and Kibana.

---

## 17. Production Troubleshooting Scenarios

### Scenario 1: Application Logs Are Not Appearing in Kibana

Possible causes:

1. Application is not generating logs.
2. Incorrect logging configuration.
3. Fluent Bit is not running.
4. Log collector cannot read container logs.
5. Logstash pipeline is failing.
6. Elasticsearch is unavailable.
7. Incorrect index mapping or destination configuration.

Investigation:

```text
Spring Boot Logs
      |
      v
Check stdout/stderr
      |
      v
Check Fluent Bit
      |
      v
Check Logstash (if used)
      |
      v
Check Elasticsearch
      |
      v
Check Kibana Index Pattern / Data View
```

### Scenario 2: Logs Are Missing Correlation IDs

Possible causes:

- Incoming header was not extracted.
- MDC was not populated.
- MDC was cleared too early.
- Context was not propagated to an asynchronous thread.
- Kafka message headers were not propagated.
- JSON encoder was not configured to include MDC fields.

Solution:

Verify the request filter, MDC lifecycle, executor configuration, message headers and JSON logging configuration.

### Scenario 3: Elasticsearch Storage Is Growing Quickly

Possible causes:

- Excessive DEBUG logging.
- Large log events.
- High log ingestion volume.
- Long retention.
- Too many indices.
- Inefficient shard configuration.

Solutions:

- Reduce unnecessary log volume.
- Define index lifecycle management.
- Compress archived data where appropriate.
- Review shard design.
- Apply appropriate retention.
- Monitor ingestion and storage metrics.

### Scenario 4: Fluent Bit Is Losing Logs

Possible causes:

- Output destination is unavailable.
- Buffer capacity is exhausted.
- Retry configuration is insufficient.
- Node storage is full.
- Incorrect parser or input configuration.

Solutions:

- Inspect collector metrics and error logs.
- Configure suitable buffering.
- Review retry and backpressure behavior.
- Monitor dropped records.
- Validate destination connectivity.
- Test recovery after downstream outages.

### Scenario 5: Loki Queries Are Slow

Possible causes:

- High-cardinality labels.
- Very broad time ranges.
- Inefficient LogQL queries.
- Excessive log volume.
- Insufficient resources.

Solutions:

- Use stable, low-cardinality labels.
- Narrow query time ranges.
- Filter streams before searching log content.
- Review Loki deployment and storage configuration.

---

## 18. Interview Questions and Answers

### Q1. What is SLF4J?

SLF4J is a logging facade for Java. It provides a common logging API so application code does not depend directly on Logback or Log4j2.

### Q2. What is the difference between SLF4J and Logback?

SLF4J is an abstraction that provides logging methods. Logback is a logging implementation that processes log events and writes them to destinations such as console and files.

### Q3. Is SLF4J a logging implementation?

No. SLF4J is a logging facade. An appropriate logging provider such as Logback or Log4j2 must handle the actual logging.

### Q4. What is Logback?

Logback is a Java logging implementation commonly used as the default logging framework in Spring Boot applications.

It supports appenders, filters, encoders and rolling file policies.

### Q5. What is an appender?

An appender defines where logging events are sent.

For example, ConsoleAppender writes to the console, while RollingFileAppender writes to files and manages rotation.

### Q6. What is Log4j2?

Log4j2 is an alternative Java logging implementation. It supports synchronous and asynchronous logging, multiple appenders, filters and configurable output formats.

### Q7. What is the difference between Logback and Log4j2?

Both are Java logging implementations and support SLF4J. Logback is commonly used by default in Spring Boot, while Log4j2 is an alternative with its own configuration and asynchronous logging capabilities.

### Q8. Can we use SLF4J with Log4j2?

Yes. We can use the compatible Log4j2 SLF4J provider so that application code continues to use SLF4J while Log4j2 handles the logging.

### Q9. What is the ELK Stack?

ELK stands for Elasticsearch, Logstash and Kibana.

Elasticsearch stores and searches logs, Logstash processes events and Kibana provides log visualization and exploration.

### Q10. What is Elasticsearch?

Elasticsearch is a distributed search and analytics engine. It stores JSON documents and provides efficient search and aggregation capabilities.

### Q11. What is an index in Elasticsearch?

An index is a logical collection of related documents. For example, application logs can be stored in date-based indices.

### Q12. What are shards and replicas?

A shard is a partition of an Elasticsearch index. A replica is a copy of a primary shard that improves availability and can provide additional search capacity.

### Q13. What is Logstash?

Logstash is a data processing pipeline with input, filter and output stages. It collects logs, transforms them and forwards them to destinations such as Elasticsearch.

### Q14. What is the difference between input, filter and output in Logstash?

- Input collects log events.
- Filter transforms or enriches events.
- Output sends processed events to a destination.

### Q15. What is Kibana?

Kibana is a user interface for searching, exploring and visualizing Elasticsearch data. It helps teams build dashboards and investigate production issues.

### Q16. What is Fluent Bit?

Fluent Bit is a lightweight log processor and forwarder commonly used in Kubernetes. It collects container logs and forwards them to centralized logging platforms.

### Q17. What is Fluentd?

Fluentd is a flexible log collector and processor. It supports multiple input sources, transformations, buffering and output destinations.

### Q18. What is the difference between Fluent Bit and Fluentd?

Fluent Bit is generally more lightweight and suited to efficient log collection and forwarding. Fluentd provides a flexible processing and routing ecosystem with a larger plugin ecosystem.

### Q19. What is Loki?

Loki is a log aggregation system in the Grafana ecosystem. It indexes labels associated with log streams and stores log content for querying through LogQL.

### Q20. What is the difference between Elasticsearch and Loki?

Elasticsearch provides rich document and full-text search capabilities. Loki primarily indexes log labels and is optimized for label-based log aggregation and querying.

### Q21. What is LogQL?

LogQL is the query language used by Loki to select log streams, filter log content and perform log analysis.

### Q22. Why is Fluent Bit commonly used in Kubernetes?

It is lightweight and can run as a node-level agent, collecting container logs and forwarding them to centralized storage without requiring each application to implement its own log forwarding.

### Q23. How would you implement centralized logging for Spring Boot microservices?

I would configure Spring Boot applications to produce structured JSON logs using SLF4J and Logback. In Kubernetes, Fluent Bit would collect logs from containers and forward them to Elasticsearch or Loki. Kibana or Grafana would provide search and dashboards.

### Q24. Can Fluent Bit replace Logstash?

For many collection and forwarding use cases, Fluent Bit can send logs directly to a destination without Logstash. However, Logstash may still be useful when complex transformations, enrichment or routing are required.

### Q25. Can Fluent Bit and Fluentd work together?

Yes. Fluent Bit can collect logs efficiently from Kubernetes nodes and forward them to Fluentd for additional processing and routing.

### Q26. Why should we avoid high-cardinality labels in Loki?

High-cardinality labels create many unique log streams, increasing indexing and resource costs. Stable labels such as service, environment and level are generally preferable.

---

## 19. Quick Revision Cheat Sheet

| Technology | Remember |
|---|---|
| SLF4J | Logging abstraction |
| Logback | Common default Spring Boot logging implementation |
| Log4j2 | Alternative Java logging implementation |
| ELK | Elasticsearch + Logstash + Kibana |
| Elasticsearch | Distributed search and analytics engine |
| Logstash | Input → Filter → Output pipeline |
| Kibana | Elasticsearch visualization and search |
| Fluent Bit | Lightweight log collector and forwarder |
| Fluentd | Flexible log collection and processing |
| Loki | Label-oriented log aggregation system |
| LogQL | Loki query language |
| Appender | Defines log destination |
| RollingFileAppender | Writes logs with rotation |
| Shard | Partition of an Elasticsearch index |
| Replica | Copy of an Elasticsearch shard |
| Grafana | Visualization platform |
| JSON logging | Structured log output |

---

## 20. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] SLF4J architecture and why a logging facade is useful.
- [ ] SLF4J vs Logback.
- [ ] SLF4J vs Log4j2.
- [ ] Logback appenders and rolling policies.
- [ ] Log4j2 asynchronous logging fundamentals.
- [ ] Spring Boot logging configuration.
- [ ] Structured JSON logging.
- [ ] ELK architecture.
- [ ] Elasticsearch indices, mappings, shards and replicas.
- [ ] Logstash input, filter and output.
- [ ] Kibana dashboards and log queries.
- [ ] Fluent Bit architecture and Kubernetes integration.
- [ ] Fluentd architecture and configuration.
- [ ] Fluent Bit vs Fluentd.
- [ ] Loki architecture and LogQL.
- [ ] Elasticsearch vs Loki.
- [ ] Centralized logging in Kubernetes.
- [ ] Production troubleshooting across the logging pipeline.

**Most important SDE-2 interview question:**

"How would you design centralized logging for 20 Spring Boot microservices running in Kubernetes?"

A strong answer should cover:

1. Use SLF4J with Logback in each Spring Boot service.
2. Produce structured JSON logs.
3. Include timestamp, service name, environment, request ID, correlation ID and trace ID.
4. Write logs to stdout and stderr.
5. Deploy Fluent Bit as a Kubernetes DaemonSet to collect container logs.
6. Forward logs to Elasticsearch or Loki.
7. Use Kibana or Grafana for searching and dashboards.
8. Configure retention, access control, encryption and log-volume monitoring.
9. Ensure sensitive information is masked before logs reach centralized storage.
10. Monitor the logging pipeline itself so dropped or delayed logs are detected.


# 8.3 Monitoring

## 1. What Is Monitoring?

Monitoring is the continuous process of collecting, analyzing and observing information about an application's health, performance, availability and resource utilization.

It helps development and operations teams understand whether an application is working correctly and identify problems before they affect users.

In enterprise applications, monitoring is especially important because multiple microservices, databases, message brokers and infrastructure components work together.

### Example: Spring Boot Microservices

Consider a Telecom Governance platform:

```text
                  Users
                    |
                    v
               API Gateway
                    |
          +---------+---------+
          |                   |
          v                   v
    Control Tower        Compliance
       Service             Service
          |                   |
          v                   v
       Database             Kafka
          |                   |
          +---------+---------+
                    |
                    v
              Monitoring
                    |
          +---------+---------+
          |         |         |
          v         v         v
        CPU       Memory     Errors
          |         |         |
          +---------+---------+
                    |
                    v
              Dashboards
                    |
                    v
                  Alerts
```

Monitoring helps answer questions such as:

- Is the application running?
- Is the server healthy?
- Is CPU usage unusually high?
- Is memory usage increasing?
- Are JVM threads blocked?
- Are database queries becoming slow?
- Is API response time increasing?
- Are error rates increasing?
- Is the application processing enough requests?
- Are downstream services available?

---

## 2. Observability vs Monitoring

These terms are related but not identical.

### Monitoring

Monitoring tells us whether a system is healthy by continuously collecting predefined metrics and checking them against thresholds or expected behavior.

Examples:

- CPU usage is 90%.
- API error rate is 10%.
- Database connections are exhausted.
- Application availability is below the target.

### Observability

Observability is the ability to understand a system's internal state by examining the information it produces.

The three commonly discussed observability signals are:

1. Metrics.
2. Logs.
3. Traces.

| Signal | What It Tells Us | Example |
|---|---|---|
| Metrics | How the system is performing | CPU usage = 85% |
| Logs | What happened | Database connection failed |
| Traces | Where time was spent | Service B took 2 seconds |

### Example

Suppose an API takes 5 seconds to respond.

- Metrics show that API latency increased.
- Logs show a database timeout.
- Distributed traces show that most of the time was spent inside the database call.

Together, these signals help identify the root cause.

---

## 3. Types of Monitoring

Monitoring can be divided into several categories.

### 3.1 Infrastructure Monitoring

Infrastructure monitoring observes the health and performance of the underlying infrastructure.

It monitors:

- Servers.
- Virtual machines.
- Kubernetes nodes.
- Containers.
- CPU.
- Memory.
- Disk.
- Network.
- Storage.
- Cloud infrastructure.

Example:

```text
Server Monitoring

CPU Usage       : 75%
Memory Usage    : 80%
Disk Usage      : 65%
Network Traffic : 500 Mbps
Server Status   : Healthy
```

If CPU usage continuously reaches 95%, the monitoring system can generate an alert.

### Why Is Infrastructure Monitoring Important?

Infrastructure problems can directly affect application performance.

For example:

- High CPU can increase API latency.
- Memory exhaustion can crash applications.
- Disk exhaustion can prevent log writes.
- Network issues can cause downstream service timeouts.
- Kubernetes node failures can terminate multiple pods.

### Common Infrastructure Monitoring Tools

| Tool | Purpose |
|---|---|
| Prometheus | Metrics collection and querying |
| Grafana | Dashboards and visualization |
| Zabbix | Infrastructure monitoring |
| Nagios | Infrastructure and service monitoring |
| Datadog | Infrastructure and application monitoring |
| AWS CloudWatch | AWS resource and application monitoring |
| New Relic | Application and infrastructure observability |

---

### 3.2 Application Monitoring

Application monitoring focuses on the behavior and performance of an application.

It monitors:

- API response times.
- Request throughput.
- Error rates.
- Exception frequency.
- Application availability.
- Business transaction failures.
- External service calls.
- Database interactions.
- Application-specific metrics.

Example:

```text
Compliance Service

Total Requests       : 10,000
Successful Requests  : 9,850
Failed Requests      : 150
Average Latency      : 250 ms
P95 Latency          : 800 ms
```

This information helps developers understand application performance from the user's perspective.

### Example

Suppose the Compliance Service normally responds within 200 ms.

Suddenly, the average response time increases to 2 seconds.

Application monitoring can detect this increase and trigger an alert.

Possible causes include:

- Slow database queries.
- Increased downstream latency.
- Thread pool exhaustion.
- High CPU utilization.
- Garbage collection pauses.

---

### 3.3 JVM Monitoring

JVM monitoring tracks the internal health and performance of Java applications running on the Java Virtual Machine.

It is important for Spring Boot applications because application performance depends heavily on JVM resource management.

JVM monitoring includes:

- Heap memory.
- Non-heap memory.
- Garbage collection.
- Thread count.
- Class loading.
- JVM CPU consumption.
- Runtime uptime.
- Direct buffer memory.
- Metaspace.

### JVM Architecture Overview

```text
             JVM
              |
     +--------+--------+
     |                 |
     v                 v
  Heap Memory       Non-Heap Memory
     |                 |
     v                 v
 Young Generation   Metaspace
 Old Generation     Code Cache
                    Other JVM Areas

     |
     v
 Garbage Collector

     |
     v
 Application Threads
```

### Important JVM Metrics

| Metric | Meaning |
|---|---|
| Heap used | Heap memory currently used |
| Heap committed | Heap memory allocated by JVM |
| Heap max | Maximum configured heap |
| Non-heap memory | Metaspace and other non-heap memory |
| GC count | Number of garbage collection events |
| GC duration | Time spent in garbage collection |
| Thread count | Number of JVM threads |
| Class count | Number of loaded classes |
| Process CPU usage | CPU used by the JVM process |

### Example

```text
JVM Monitoring

Heap Used       : 2.5 GB
Heap Max        : 4 GB
Metaspace       : 250 MB
Active Threads  : 180
GC Count        : 120
GC Time         : 4 seconds
```

If heap utilization continuously increases without returning to a stable level after garbage collection, investigate possible memory leaks or excessive allocation.

### Spring Boot Actuator

Spring Boot Actuator exposes application and JVM metrics through monitoring endpoints.

Add the dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Configuration:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      show-details: when-authorized
```

Example endpoint:

```text
GET /actuator/metrics/jvm.memory.used
```

Other useful metrics include:

```text
/actuator/metrics/jvm.threads.live
/actuator/metrics/jvm.gc.pause
/actuator/metrics/process.cpu.usage
/actuator/metrics/system.cpu.usage
```

Exact metric availability depends on the JVM, Micrometer version and runtime environment.

---

## 4. CPU Monitoring

CPU monitoring tracks how much processing capacity is being used by the operating system, application process or container.

CPU utilization is generally expressed as a percentage.

### Example

```text
CPU Utilization

Server CPU      : 85%
Application CPU : 75%
Available CPU   : 15%
```

High CPU utilization may indicate:

- Heavy computations.
- Infinite loops.
- Excessive thread activity.
- Inefficient algorithms.
- Excessive garbage collection.
- High request volume.
- Thread contention.

### CPU Monitoring Levels

| Level | What Is Monitored |
|---|---|
| Infrastructure | Overall server CPU |
| Container | CPU consumed by a container |
| Process | CPU consumed by the Java process |
| JVM | CPU consumption and execution behavior of the JVM |

### Example: High CPU in Spring Boot

Suppose a service starts consuming 95% CPU.

Possible causes:

1. Infinite loop.
2. Excessive JSON serialization.
3. High-volume request processing.
4. Expensive database result processing.
5. Excessive thread creation.
6. Garbage collection overhead.

### Troubleshooting Commands

Linux:

```bash
top
```

Shows CPU and memory usage by processes.

```bash
htop
```

Provides an interactive process monitor.

```bash
ps -p <PID> -o %cpu,%mem,cmd
```

Displays CPU and memory utilization for a process.

Java process investigation:

```bash
jcmd <PID> Thread.print
```

Displays thread information.

```bash
jcmd <PID> JFR.start duration=60s filename=recording.jfr
```

Starts a 60-second Java Flight Recorder recording.

The recording can be analyzed using Java Mission Control.

### Important Interview Point

High CPU does not always mean the application has a bug.

It may be caused by:

- Increased traffic.
- Insufficient CPU capacity.
- Garbage collection.
- An expensive workload.

Always correlate CPU metrics with request throughput, JVM metrics, thread activity and application traces.

---

## 5. Memory Monitoring

Memory monitoring tracks how much memory is being consumed by applications, containers and infrastructure.

In Java applications, memory monitoring is particularly important because incorrect memory management can cause:

- OutOfMemoryError.
- Excessive garbage collection.
- Application crashes.
- Performance degradation.
- Container termination.

### Types of Memory to Monitor

| Memory Type | Description |
|---|---|
| Heap | Stores Java objects |
| Metaspace | Stores class metadata |
| Stack | Stores method frames and local execution state |
| Direct memory | Off-heap buffers |
| Native memory | Memory used outside the Java heap |
| Container memory | Total memory consumed within container limits |

### Heap Memory Monitoring

Java heap memory is commonly divided into:

- Young Generation.
- Old Generation.

```text
              JVM Heap
                 |
          +------+------+
          |             |
          v             v
      Young Gen       Old Gen
          |
     +----+----+
     |         |
     v         v
   Eden     Survivor
```

The exact heap layout depends on the garbage collector.

### Important Memory Metrics

```text
Heap Used       : 3 GB
Heap Committed  : 4 GB
Heap Max        : 6 GB
Metaspace Used  : 300 MB
Direct Memory   : 200 MB
```

### Example: Memory Leak

Suppose a Spring Boot service continuously stores request objects in a static collection.

```java
private static final List<Object> CACHE =
        new ArrayList<>();

public void process(Object request) {
    CACHE.add(request);
}
```

Objects remain reachable through the static collection.

Garbage collection cannot remove them.

Over time, heap usage increases and the application may throw:

```text
java.lang.OutOfMemoryError: Java heap space
```

### Memory Troubleshooting Tools

| Tool | Purpose |
|---|---|
| JVisualVM | JVM monitoring and profiling |
| Java Mission Control | JVM performance analysis |
| JFR | Runtime performance recording |
| jcmd | JVM diagnostic commands |
| jmap | Heap inspection and dump generation |
| Eclipse MAT | Heap dump analysis |

### Useful Commands

```bash
jcmd <PID> GC.heap_info
```

Displays heap information.

```bash
jcmd <PID> GC.class_histogram
```

Displays a class histogram.

```bash
jcmd <PID> GC.heap_dump /tmp/heap.hprof
```

Creates a heap dump.

Heap dumps can contain sensitive application data. Store them securely and restrict access.

### Important Interview Point

High heap usage alone does not prove a memory leak.

The important question is whether memory usage continues increasing over time and remains high after garbage collection under comparable workloads.

---

## 6. Thread Monitoring

Thread monitoring tracks the execution threads inside a Java application.

Threads allow a Java application to perform multiple operations concurrently.

In Spring Boot, threads are used for:

- HTTP request processing.
- Asynchronous tasks.
- Scheduled jobs.
- Kafka consumers.
- Database operations.
- Background processing.

### Common Thread Metrics

| Metric | Meaning |
|---|---|
| Live threads | Currently active JVM threads |
| Peak threads | Maximum live threads observed |
| Daemon threads | Background JVM threads |
| Blocked threads | Threads waiting for a monitor lock |
| Waiting threads | Threads waiting indefinitely |
| Timed waiting threads | Threads waiting with a timeout |
| Deadlocked threads | Threads involved in a detected deadlock |

### Example

```text
JVM Thread Monitoring

Live Threads      : 200
Peak Threads      : 250
Runnable Threads  : 100
Blocked Threads   : 10
Waiting Threads   : 70
```

These values are illustrative.

### Common Thread Problems

#### 1. Thread Pool Exhaustion

Suppose a Spring Boot application uses a fixed thread pool of 20 threads.

All 20 threads become occupied by slow downstream API calls.

New tasks must wait in the executor queue or may be rejected, depending on the configuration.

Symptoms:

- Increased API latency.
- Growing task queue.
- Request timeouts.
- Rejected execution exceptions.

#### 2. Deadlock

A deadlock occurs when two or more threads wait indefinitely for resources held by each other.

Example:

```text
Thread A:
Holds Lock 1
Waiting for Lock 2

Thread B:
Holds Lock 2
Waiting for Lock 1
```

Neither thread can continue.

#### 3. Thread Starvation

Thread starvation occurs when a thread cannot obtain enough execution time or required resources because other tasks consume them.

### Thread Monitoring Commands

```bash
jcmd <PID> Thread.print
```

Displays thread states and stack traces.

```bash
jstack <PID>
```

Generates a thread dump.

Thread dumps help investigate:

- Deadlocks.
- Blocked threads.
- Thread pool exhaustion.
- Slow operations.
- Excessive thread creation.

### Spring Boot Thread Metrics

```text
/actuator/metrics/jvm.threads.live
/actuator/metrics/jvm.threads.peak
/actuator/metrics/jvm.threads.states
```

### Important Interview Point

A high thread count is not automatically a problem.

Investigate thread states, CPU usage, blocked time, executor queue size and application latency together.

---

## 7. Database Monitoring

Database monitoring tracks the performance, availability and resource utilization of a database.

Databases are critical dependencies for most enterprise applications.

A slow database can affect multiple microservices simultaneously.

### Important Database Metrics

| Metric | Description |
|---|---|
| Active connections | Connections currently being used |
| Idle connections | Available connections |
| Connection pool usage | Percentage of pool capacity used |
| Query latency | Time taken to execute queries |
| Slow queries | Queries exceeding defined thresholds |
| Transactions per second | Transaction processing rate |
| Lock waits | Time spent waiting for locks |
| Deadlocks | Detected deadlock events |
| Replication lag | Delay between primary and replica |
| Cache hit ratio | Effectiveness of database caching |
| Disk I/O | Database storage activity |

### Example

```text
Database Monitoring

Active Connections : 90
Idle Connections   : 10
Query Latency      : 800 ms
Slow Queries       : 25
Deadlocks          : 2
Replication Lag    : 3 seconds
```

### Connection Pool Monitoring

Spring Boot applications commonly use HikariCP as the default JDBC connection pool.

Important HikariCP metrics include:

- Active connections.
- Idle connections.
- Maximum connections.
- Pending threads.
- Connection acquisition timeouts.

Example configuration:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
```

Monitor these metrics before increasing the pool size.

Increasing connections without checking database capacity may make database contention worse.

### Slow Query Monitoring

Suppose an API normally executes a query in 50 ms.

It suddenly takes 3 seconds.

Possible causes:

- Missing indexes.
- Full table scans.
- Large joins.
- Lock contention.
- Database resource exhaustion.
- Poor query plans.
- Replication or network issues.

Use database execution plans and slow-query logs to investigate.

### Database Monitoring Tools

- MySQL Performance Schema.
- PostgreSQL `pg_stat_activity`.
- PostgreSQL `pg_stat_statements`.
- Oracle Enterprise Manager.
- AWS RDS Performance Insights or its current monitoring equivalents.
- Datadog Database Monitoring.
- Prometheus database exporters.

---

## 8. API Latency

API latency measures how long an API takes to process a request and return a response.

It is usually measured in milliseconds.

Example:

```text
GET /api/compliance/controls

Response Time: 250 ms
```

Low latency generally means the API responds quickly.

High latency may indicate performance problems.

### Important Latency Measurements

| Metric | Meaning |
|---|---|
| Average latency | Average response time |
| Median / P50 | Half of requests complete within this time |
| P90 | 90% of requests complete within this time |
| P95 | 95% of requests complete within this time |
| P99 | 99% of requests complete within this time |
| Maximum latency | Slowest observed request |

### Why Percentiles Matter

Suppose an API handles 1,000 requests.

Most requests complete within 100 ms, but a small number take several seconds.

Average latency may hide these slow requests.

Percentiles help identify tail latency.

Example:

```text
P50 = 100 ms
P90 = 200 ms
P95 = 500 ms
P99 = 2000 ms
```

Interpretation:

- 50% of requests complete within 100 ms.
- 90% complete within 200 ms.
- 95% complete within 500 ms.
- 99% complete within 2 seconds.

### API Latency Architecture

```text
Client
  |
  v
API Gateway
  |
  v
Spring Boot Service
  |
  +----------+----------+
  |          |          |
  v          v          v
Database   Kafka     External API
```

Latency can originate from:

- Gateway processing.
- Application business logic.
- Database queries.
- External API calls.
- Network communication.
- Thread pool waiting.
- Garbage collection pauses.

### Important Interview Point

Monitor P95 and P99 latency, not just average latency.

Tail latency often reveals problems that averages hide.

---

## 9. Throughput

Throughput measures how much work a system completes in a given period.

For HTTP applications, throughput is often expressed as:

- Requests per second (RPS).
- Transactions per second (TPS).

For message-processing systems, it may be expressed as:

- Messages per second.
- Records processed per second.

### Example

```text
Application Throughput

Total Requests : 60,000
Time           : 60 seconds

Throughput     : 1,000 requests/second
```

Formula:

\[
Throughput = \frac{Completed\ Requests}{Time}
\]

### Throughput vs Latency

| Feature | Throughput | Latency |
|---|---|---|
| Meaning | Amount of work completed | Time taken for one operation |
| Unit | Requests/second | Milliseconds/seconds |
| Focus | Processing capacity | Response speed |
| Example | 1,000 RPS | 200 ms P95 |

### Example

System A:

```text
Throughput: 1,000 RPS
P95 Latency: 200 ms
```

System B:

```text
Throughput: 500 RPS
P95 Latency: 100 ms
```

System A processes more requests, but System B responds faster for most requests.

A good performance design balances throughput, latency, error rates and resource consumption.

### Important Consideration

Throughput should generally be measured using completed work, not merely incoming requests.

A system receiving 10,000 requests per second but successfully processing only 5,000 has a very different effective capacity.

---

## 10. Error Rates

Error rate measures the percentage of requests or operations that fail.

It is a key application reliability metric.

### Formula

\[
Error\ Rate =
\frac{Failed\ Requests}{Total\ Requests}
\times 100
\]

### Example

Suppose an API receives 10,000 requests.

- Successful requests: 9,800.
- Failed requests: 200.

\[
Error\ Rate = \frac{200}{10000}\times100 = 2\%
\]

The API error rate is 2%.

### Common Error Categories

| Error Type | Example |
|---|---|
| Client errors | HTTP 400, 401, 403, 404 |
| Server errors | HTTP 500, 502, 503, 504 |
| Timeout errors | Downstream service timeout |
| Database errors | Connection failure |
| Business errors | Invalid workflow transition |
| Dependency errors | Kafka or external API unavailable |

Not every non-2xx response represents an application failure.

For example, a deliberately returned HTTP 404 for an unknown resource may be expected behavior.

Error-rate definitions should match the service's actual reliability objectives.

### Monitoring Error Rates

Example:

```text
Total Requests : 10,000
Successful     : 9,500
Failed         : 500
Error Rate     : 5%
```

If the expected error rate is below 1%, a 5% rate should trigger investigation.

---

## 11. Resource Utilization

Resource utilization measures how much of the available infrastructure capacity is being consumed.

It helps determine whether the application has sufficient resources.

### Important Resources

| Resource | Measurement |
|---|---|
| CPU | CPU percentage |
| Memory | Memory usage percentage |
| Disk | Disk space and I/O |
| Network | Bandwidth and traffic |
| Threads | Active and blocked threads |
| Connections | Database and network connections |
| Containers | CPU and memory consumption |

### Example Dashboard

```text
Resource Utilization

CPU             : 75%
Memory          : 80%
Disk            : 65%
Network         : 50%
Thread Pool     : 90%
DB Connections  : 95%
```

Even if CPU and memory look healthy, a nearly exhausted database connection pool may cause the application to fail.

### Container Resource Monitoring

In Kubernetes, containers have resource requests and limits.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"

  limits:
    cpu: "2"
    memory: "2Gi"
```

Explanation:

- CPU request: 0.5 CPU core.
- CPU limit: 2 CPU cores.
- Memory request: 512 MiB.
- Memory limit: 2 GiB.

### Important Kubernetes Conditions

**CPU throttling**

A container may be throttled when it reaches its configured CPU limit.

This can increase application latency.

**OOMKilled**

A container can be terminated when it exceeds its memory limit.

**Pending pod**

A pod may remain pending if the cluster cannot allocate the requested resources.

Monitor these conditions alongside JVM and application metrics.

---

## 12. Health Checks

Health checks determine whether an application or one of its dependencies is operating correctly.

They are used by:

- Load balancers.
- Kubernetes.
- API gateways.
- Monitoring platforms.
- Deployment systems.

Spring Boot Actuator provides health endpoints.

### 12.1 Liveness Check

Liveness determines whether an application process is alive and should continue running.

Endpoint:

```text
GET /actuator/health/liveness
```

If a liveness probe repeatedly fails, Kubernetes may restart the container.

Important:

Liveness should generally not depend on every external dependency.

If a database temporarily becomes unavailable, restarting every application instance may make the incident worse.

### 12.2 Readiness Check

Readiness determines whether an application is ready to receive traffic.

Endpoint:

```text
GET /actuator/health/readiness
```

If readiness fails, Kubernetes removes the pod from normal service traffic until it becomes ready again.

For example, an application may be running but still initializing its caches or establishing required connections.

### 12.3 Startup Check

Startup probes allow applications more time to initialize.

Endpoint:

```text
GET /actuator/health

```

Kubernetes can use a startup probe to avoid running liveness and readiness checks too early.

The exact Actuator endpoint and configuration depend on enabled probes and Spring Boot version.

### Liveness vs Readiness vs Startup

| Health Check | Purpose | Kubernetes Action |
|---|---|---|
| Liveness | Determines whether the application should be restarted | Restarts container after repeated failure |
| Readiness | Determines whether the application should receive traffic | Removes it from ready endpoints |
| Startup | Determines whether initialization has completed | Delays liveness and readiness checks |

### 12.4 Spring Boot Actuator Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### 12.5 Configuration

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      probes:
        enabled: true
      show-details: when-authorized
```

### 12.6 Health Endpoint Examples

General health:

```text
GET /actuator/health
```

Liveness:

```text
GET /actuator/health/liveness
```

Readiness:

```text
GET /actuator/health/readiness
```

Example response:

```json
{
  "status": "UP"
}
```

An authorized user may receive additional component details depending on the configuration.

### 12.7 Kubernetes Probe Configuration

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 3

startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  periodSeconds: 10
  failureThreshold: 30
```

This is an illustrative configuration. Use an appropriate startup health group for your application and verify that the endpoints behave correctly before deployment.

### 12.8 Custom Health Indicator

Spring Boot supports custom health indicators.

Example:

```java
@Component
public class ExternalServiceHealthIndicator
        implements HealthIndicator {

    @Override
    public Health health() {

        boolean available = checkExternalService();

        if (available) {
            return Health.up()
                    .withDetail("service", "External API")
                    .build();
        }

        return Health.down()
                .withDetail("service", "External API")
                .build();
    }

    private boolean checkExternalService() {
        // Implement a bounded and safe health check
        return true;
    }
}
```

A production health check should use bounded timeouts and avoid creating significant load.

Do not automatically include every dependency in liveness checks.

---

## 13. Spring Boot Monitoring with Actuator and Micrometer

Spring Boot applications commonly use Actuator and Micrometer for application monitoring.

### 13.1 What Is Spring Boot Actuator?

Spring Boot Actuator provides production-ready endpoints for monitoring and managing applications.

It exposes information such as:

- Application health.
- Application information.
- Metrics.
- Environment details.
- Thread dumps.
- Loggers.
- Heap dumps, where supported and enabled.

### 13.2 What Is Micrometer?

Micrometer is a metrics instrumentation facade for Java applications.

It provides a common API for collecting application metrics and exporting them to monitoring systems.

It supports integrations with systems such as:

- Prometheus.
- Datadog.
- New Relic.
- Graphite.
- CloudWatch.
- Other supported monitoring backends.

### 13.3 Architecture

```text
Spring Boot Application
          |
          v
      Micrometer
          |
          v
   Metrics Registry
          |
          v
      Prometheus
          |
          v
       Grafana
          |
          v
    Dashboards / Alerts
```

### 13.4 Maven Dependencies

Actuator:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Prometheus registry:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Use Spring Boot dependency management to select compatible versions.

### 13.5 Configuration

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      probes:
        enabled: true

  metrics:
    tags:
      application: compliance-service
      environment: production
```

### 13.6 Prometheus Endpoint

```text
GET /actuator/prometheus
```

Prometheus periodically scrapes the endpoint and stores the collected metrics.

### 13.7 Example Prometheus Metrics

```text
jvm_memory_used_bytes
jvm_threads_live_threads
process_cpu_usage
system_cpu_usage
http_server_requests_seconds_count
http_server_requests_seconds_sum
```

Metric names may be transformed or normalized by the Prometheus exporter.

### 13.8 Custom Business Metrics

Suppose the Compliance Service processes compliance controls.

We want to measure the number of successfully processed controls.

```java
@Service
public class ComplianceService {

    private final Counter processedControls;

    public ComplianceService(MeterRegistry registry) {

        this.processedControls = Counter.builder(
                    "compliance.controls.processed"
                )
                .description("Total processed compliance controls")
                .register(registry);
    }

    public void processControl() {

        // Business processing

        processedControls.increment();
    }
}
```

Now the application exposes a custom metric.

This helps the business and operations teams understand how much work the application processes.

### Important Metric Design Rule

Avoid high-cardinality metric labels.

Bad labels:

```text
userId
requestId
correlationId
transactionId
```

These values can create millions of unique time series.

Prefer bounded labels:

```text
service
environment
status
operation
region
```

---

## 14. Prometheus and Grafana

### 14.1 What Is Prometheus?

Prometheus is an open-source monitoring and alerting system.

It collects time-series metrics from applications and infrastructure.

It commonly uses a pull-based model, where Prometheus periodically scrapes metrics from configured targets.

### Prometheus Architecture

```text
Spring Boot Application
          |
          v
 /actuator/prometheus
          |
          v
      Prometheus
          |
          v
    Time-Series DB
          |
          +----------+
          |          |
          v          v
       PromQL     Alert Rules
          |
          v
       Grafana
```

### Important Prometheus Concepts

| Concept | Meaning |
|---|---|
| Target | Endpoint from which metrics are collected |
| Scrape | Process of fetching metrics |
| Time series | Metric values recorded over time |
| Label | Key-value metadata associated with a metric |
| PromQL | Prometheus query language |
| Exporter | Exposes metrics from a system |
| Alert rule | Defines conditions that trigger alerts |

### 14.2 Prometheus Configuration

Example `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'compliance-service'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8080']
```

Prometheus scrapes the Spring Boot application's metrics every 15 seconds.

### 14.3 PromQL Examples

CPU utilization:

```promql
process_cpu_usage
```

Live JVM threads:

```promql
jvm_threads_live_threads
```

HTTP request count over the last five minutes:

```promql
sum(
  increase(http_server_requests_seconds_count[5m])
)
```

Average HTTP request duration over five minutes:

```promql
sum(rate(http_server_requests_seconds_sum[5m]))
/
sum(rate(http_server_requests_seconds_count[5m]))
```

This query calculates a weighted average across the selected series.

### 14.4 What Is Grafana?

Grafana is an observability and visualization platform.

It connects to data sources such as:

- Prometheus.
- Loki.
- Elasticsearch.
- InfluxDB.
- Cloud monitoring platforms.

It displays data through dashboards, graphs, tables and alerts.

### Example Monitoring Dashboard

```text
+--------------------------------------------------+
|          Compliance Service Dashboard            |
+--------------------------------------------------+
| CPU Usage             | Memory Usage              |
| 75%                   | 80%                       |
+--------------------------------------------------+
| API Throughput        | Error Rate                |
| 1,000 RPS             | 1.5%                       |
+--------------------------------------------------+
| P95 API Latency       | Active Threads            |
| 450 ms                | 180                       |
+--------------------------------------------------+
| Database Connections | JVM GC Pause              |
| 85%                   | 20 ms                     |
+--------------------------------------------------+
```

---

## 15. API Performance Monitoring

Application performance monitoring should cover the main RED metrics:

- Rate.
- Errors.
- Duration.

### 15.1 Rate

Rate measures how many requests the application processes per unit of time.

Example:

```text
Requests per second = 1,000
```

### 15.2 Errors

Errors measure how many requests fail.

Example:

```text
Error rate = 2%
```

### 15.3 Duration

Duration measures how long requests take to complete.

Example:

```text
P95 latency = 500 ms
```

### RED Metrics

| Metric | Question |
|---|---|
| Rate | How much traffic is coming in? |
| Errors | How many requests are failing? |
| Duration | How long are requests taking? |

### USE Method

Infrastructure monitoring commonly uses the USE method:

- Utilization.
- Saturation.
- Errors.

| Metric | Meaning | Example |
|---|---|---|
| Utilization | How busy a resource is | CPU at 80% |
| Saturation | How much work is waiting | Executor queue is growing |
| Errors | Resource-related failures | Disk I/O errors |

RED is useful for request-oriented services.

USE is useful for resource-oriented infrastructure.

Using both gives a broader view of application health.

---

## 16. Monitoring vs Alerting

Monitoring collects and evaluates system information.

Alerting notifies the responsible team when a condition requires attention.

Example:

```text
Monitoring:
CPU utilization = 95%

Alert Rule:
CPU utilization > 90% for 5 minutes

Action:
Send notification to operations team
```

### Common Alert Conditions

| Condition | Example Alert |
|---|---|
| High CPU | CPU above 90% for 5 minutes |
| High memory | Memory above 90% |
| API latency | P95 latency above 1 second |
| Error rate | 5xx error rate above 5% |
| Database | Connection pool nearly exhausted |
| JVM | Repeated long GC pauses |
| Availability | Application health check failing |
| Kafka | Consumer lag continuously increasing |

These are example thresholds. Production thresholds should be based on normal behavior, service-level objectives and business impact.

### Alert Severity

| Severity | Meaning |
|---|---|
| Critical | Immediate service impact |
| High | Significant degradation |
| Medium | Potential issue requiring investigation |
| Low | Informational or minor issue |

Avoid alerting on every small metric fluctuation.

Use appropriate duration windows, thresholds and notification policies to reduce alert fatigue.

---

## 17. SLIs, SLOs and SLAs

These concepts are important in production reliability engineering.

### 17.1 SLI (Service Level Indicator)

An SLI is a measurable indicator of service performance or reliability.

Examples:

- API availability.
- Successful request percentage.
- P95 latency.
- Error rate.

### 17.2 SLO (Service Level Objective)

An SLO is an internal reliability target for a service.

Example:

```text
99.9% of valid API requests should succeed
within the defined measurement window.
```

Another example:

```text
95% of API requests should complete
within 500 ms.
```

### 17.3 SLA (Service Level Agreement)

An SLA is a formal agreement between a service provider and customer that defines expected service levels and may include consequences if those commitments are not met.

### Comparison

| Term | Meaning | Example |
|---|---|---|
| SLI | What is measured | API availability |
| SLO | Internal target | 99.9% availability |
| SLA | Contractual commitment | 99.5% availability |

### Error Budget

An error budget represents the amount of unreliability permitted by an SLO.

For example, with a 99.9% availability target, the allowed unavailability is 0.1% over the measurement period.

Error budgets help engineering teams balance reliability improvements and feature development.

---

## 18. Production Monitoring Scenario: API Latency Increased

Consider a Spring Boot Compliance Service.

Normal behavior:

```text
P95 Latency     : 200 ms
CPU             : 50%
Memory          : 60%
Error Rate      : 0.5%
DB Connections  : 40%
```

Suddenly:

```text
P95 Latency     : 3 seconds
CPU             : 90%
Memory          : 85%
Error Rate      : 8%
DB Connections  : 100%
```

### Step 1: Check Application Metrics

Check:

- API latency.
- Request throughput.
- Error rate.
- Active requests.

### Step 2: Check Infrastructure

Check:

- CPU.
- Memory.
- Disk I/O.
- Network.

### Step 3: Check JVM

Check:

- Heap usage.
- Garbage collection pauses.
- Thread count.
- Blocked threads.

### Step 4: Check Database

Check:

- Active connections.
- Connection acquisition time.
- Slow queries.
- Lock waits.
- Database CPU.

### Step 5: Check Distributed Traces

Identify which dependency consumes the most time.

For example:

```text
API Gateway            : 50 ms
Control Tower Service  : 100 ms
Compliance Service     : 150 ms
Database Query         : 2,500 ms
```

The database operation is the primary latency contributor.

### Step 6: Investigate Root Cause

Possible reasons:

- Missing index.
- Database connection pool exhaustion.
- Lock contention.
- Poor query plan.
- Database overload.

### Step 7: Fix and Verify

After optimizing the query:

```text
P95 Latency     : 250 ms
CPU             : 55%
Memory          : 65%
Error Rate      : 0.5%
DB Connections  : 45%
```

Monitoring confirms that the service has recovered.

---

## 19. Common Monitoring Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Monitoring only CPU | Misses application-level failures | Monitor infrastructure and application metrics |
| Monitoring only average latency | Hides slow requests | Track P95 and P99 |
| Ignoring thread pools | Misses thread starvation | Monitor active, queued and rejected tasks |
| Ignoring database connections | Can cause request failures | Monitor pool usage and acquisition latency |
| No alert thresholds | Problems go unnoticed | Define meaningful alert rules |
| Too many alerts | Alert fatigue | Prioritize actionable alerts |
| Monitoring without logs | Root cause is difficult to identify | Correlate metrics with logs |
| Monitoring without tracing | Dependency latency is difficult to locate | Use distributed tracing |
| Exposing Actuator publicly | Security risk | Restrict and secure management endpoints |
| No resource limits | Uncontrolled resource consumption | Configure and monitor resource requests and limits |

---

## 20. Interview Questions and Answers

### Q1. What is monitoring?

Monitoring is the continuous collection and analysis of application and infrastructure information to identify performance issues, failures and resource problems.

### Q2. What is the difference between infrastructure and application monitoring?

Infrastructure monitoring focuses on CPU, memory, disk, network and server health.

Application monitoring focuses on API latency, throughput, error rates, exceptions and business operations.

### Q3. What is JVM monitoring?

JVM monitoring tracks Java runtime metrics such as heap memory, garbage collection, thread count, class loading and CPU consumption.

### Q4. How do you monitor a Spring Boot application?

I use Spring Boot Actuator and Micrometer to expose health and application metrics. Prometheus collects those metrics, and Grafana provides dashboards and alerts.

### Q5. What is the difference between Actuator and Micrometer?

Actuator exposes production-oriented management endpoints in Spring Boot. Micrometer provides a metrics instrumentation API that collects and exports metrics to monitoring systems.

### Q6. What is Prometheus?

Prometheus is a metrics monitoring and alerting system that periodically scrapes metric endpoints and stores time-series data.

### Q7. What is Grafana?

Grafana is a visualization platform that connects to data sources such as Prometheus and displays metrics through dashboards and alerts.

### Q8. What is API latency?

API latency is the time taken to process a request and return a response. It is commonly measured in milliseconds.

### Q9. What is P95 latency?

P95 latency is the response time within which 95% of requests complete. The remaining 5% take longer.

### Q10. What is throughput?

Throughput is the amount of completed work per unit of time. For HTTP services, it is commonly measured in requests per second.

### Q11. What is the difference between throughput and latency?

Throughput measures how much work a system completes per second. Latency measures how long an individual request takes.

### Q12. What is error rate?

Error rate is the percentage of failed requests compared with the total requests, according to the service's defined failure criteria.

### Q13. How do you investigate high CPU usage in Java?

I would first identify whether the CPU usage comes from the host, container or Java process. Then I would inspect thread dumps, Java Flight Recorder, garbage collection activity and application traces to identify expensive operations or excessive concurrency.

### Q14. How do you investigate an OutOfMemoryError?

I would inspect heap usage trends, garbage collection logs and heap dumps. Using Eclipse MAT, I would identify objects retaining memory and investigate whether there is a memory leak or excessive allocation.

### Q15. How do you identify thread pool exhaustion?

I would monitor active threads, pool size, queued tasks, rejected executions and request latency. I would also inspect thread dumps to identify blocked or slow tasks.

### Q16. What is the difference between liveness and readiness?

Liveness determines whether the application should be restarted. Readiness determines whether the application should receive traffic.

### Q17. What is a startup probe?

A startup probe gives an application additional time to initialize before Kubernetes begins regular liveness and readiness checks.

### Q18. What is the difference between monitoring and alerting?

Monitoring collects and evaluates system metrics. Alerting sends notifications when configured conditions indicate a problem.

### Q19. What are RED metrics?

RED stands for Rate, Errors and Duration. These metrics help monitor request-driven services.

### Q20. What is the USE method?

USE stands for Utilization, Saturation and Errors. It helps analyze resource-oriented infrastructure.

### Q21. What are SLI, SLO and SLA?

- SLI is a measurable reliability indicator.
- SLO is the target for that indicator.
- SLA is a formal service commitment, often contractual.

### Q22. How would you monitor 20 Spring Boot microservices running in Kubernetes?

I would use Actuator and Micrometer in each service, Prometheus for metrics collection, Grafana for dashboards and alerting, and Kubernetes monitoring for nodes and containers. I would also use centralized logging and distributed tracing to investigate failures across services.

---

## 21. Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| Monitoring | Continuous observation of system health |
| Infrastructure monitoring | Server, CPU, memory, disk and network |
| Application monitoring | API latency, throughput and error rates |
| JVM monitoring | Heap, GC, threads and runtime metrics |
| CPU monitoring | Processing capacity utilization |
| Memory monitoring | Heap, non-heap and container memory |
| Thread monitoring | Thread count, states and pool usage |
| Database monitoring | Connections, queries and locks |
| API latency | Time taken to respond |
| P50 | Median response time |
| P95 | 95% of requests finish within this time |
| P99 | 99% of requests finish within this time |
| Throughput | Completed requests per second |
| Error rate | Percentage of failed requests |
| Resource utilization | Percentage of available capacity consumed |
| Health checks | Application readiness and availability |
| Liveness | Determines whether restart is required |
| Readiness | Determines whether traffic should be routed |
| Startup | Allows initialization time |
| Actuator | Spring Boot management endpoints |
| Micrometer | Metrics instrumentation facade |
| Prometheus | Metrics collection and storage |
| PromQL | Prometheus query language |
| Grafana | Monitoring dashboards |
| RED | Rate, Errors, Duration |
| USE | Utilization, Saturation, Errors |
| SLI | Measurable service indicator |
| SLO | Reliability target |
| SLA | Formal service commitment |

---

## 22. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] Infrastructure monitoring vs application monitoring.
- [ ] JVM metrics and garbage collection monitoring.
- [ ] CPU utilization and CPU troubleshooting.
- [ ] Heap, metaspace and direct memory monitoring.
- [ ] Thread dumps and thread pool monitoring.
- [ ] Database connection pool monitoring.
- [ ] Slow query monitoring.
- [ ] API latency and percentile measurements.
- [ ] Throughput and requests per second.
- [ ] Error rate calculation.
- [ ] Resource utilization and saturation.
- [ ] Spring Boot Actuator.
- [ ] Micrometer metrics.
- [ ] Prometheus scraping.
- [ ] PromQL fundamentals.
- [ ] Grafana dashboards and alerts.
- [ ] Kubernetes liveness, readiness and startup probes.
- [ ] RED and USE monitoring methodologies.
- [ ] SLI, SLO, SLA and error budgets.
- [ ] Production incident investigation using metrics, logs and traces.

**Most important SDE-2 interview scenario:**

"Your Spring Boot API is running, but users report that it is very slow. How will you investigate?"

A strong answer should follow this sequence:

1. Check API latency, especially P95 and P99.
2. Check throughput and error rates.
3. Check CPU, memory and container resource utilization.
4. Check JVM heap, garbage collection and thread metrics.
5. Check thread pool queues and blocked threads.
6. Check database connection pool utilization and slow queries.
7. Use distributed tracing to identify slow downstream dependencies.
8. Correlate metrics with application logs.
9. Identify the root cause and apply the fix.
10. Verify recovery using the same monitoring metrics.



# 8.4 Metrics and Distributed Tracing

## 1. Observability Fundamentals

Observability is the ability to understand the internal state of an application by analyzing the data it produces.

In distributed systems, a single user request may pass through multiple services, databases, message brokers, and external APIs. Observability helps engineers identify where failures, latency, and performance bottlenecks occur.

The three primary pillars of observability are:

1. Metrics
2. Logs
3. Traces

### 1.1 Metrics

Metrics are numerical measurements collected over time.

They help answer questions such as:

- How many requests is the application processing?
- What is the average API response time?
- How much CPU and memory is being consumed?
- How many requests are failing?
- How many messages are waiting in a Kafka consumer group?

Example:

```text
http_requests_total = 150000
http_request_duration_seconds = 0.250
jvm_memory_used_bytes = 524288000
kafka_consumer_lag = 150
```

Metrics are useful for:

- Monitoring application health.
- Identifying performance trends.
- Creating dashboards.
- Configuring alerts.
- Capacity planning.
- Detecting abnormal behavior.

### 1.2 Logs

Logs are timestamped records of events generated by an application.

They provide detailed information about what happened during application execution.

Example:

```text
2026-12-13 10:30:15 INFO
Request received: GET /api/users/101

2026-12-13 10:30:16 ERROR
Database connection failed
```

Logs are useful for:

- Debugging application failures.
- Understanding business events.
- Investigating exceptions.
- Auditing important operations.
- Identifying the exact cause of an issue.

### 1.3 Traces

A trace represents the complete journey of a request across multiple services.

A trace contains multiple spans. Each span represents an individual operation, such as:

- API Gateway processing.
- User Service execution.
- Database query.
- Payment Service call.
- Kafka message processing.

Example:

```text
Client Request
     |
     v
API Gateway
     |
     v
Order Service
     |
     +------> User Service
     |
     +------> Payment Service
     |
     +------> Inventory Service
     |
     v
Response
```

Tracing helps identify which service or operation caused latency or failure.

### 1.4 Metrics vs Logs vs Traces

| Feature | Metrics | Logs | Traces |
|---|---|---|---|
| Data type | Numerical measurements | Event records | Request execution details |
| Primary purpose | Monitoring | Debugging | Request tracking |
| Scope | Aggregate | Individual events | End-to-end request |
| Storage | Time-series database | Log storage | Trace storage |
| Example | API error rate | Exception stack trace | Request across services |
| Best question | What is happening? | Why did it happen? | Where did it happen? |

**Practical example:**

Suppose an order API becomes slow.

- Metrics show that API latency increased from 200 ms to 3 seconds.
- Traces show that the Payment Service is taking 2.5 seconds.
- Logs show that the Payment Service is retrying an external payment provider because of connection timeouts.

All three pillars work together to troubleshoot production issues.

---

## 2. Distributed Tracing

Distributed tracing tracks a request as it travels through multiple services.

In a microservices architecture, one business operation can involve several independent services.

For example, placing an order may involve:

```text
                 Client
                   |
                   v
              API Gateway
                   |
                   v
              Order Service
                   |
          +--------+--------+
          |        |        |
          v        v        v
      User Svc  Payment   Inventory
                 Service    Service
          |        |        |
          +--------+--------+
                   |
                   v
              Order Database
```

Without distributed tracing, identifying which service caused a delay can be difficult.

With distributed tracing, engineers can inspect the complete request execution path.

### 2.1 How Distributed Tracing Works

1. A client sends a request.
2. The tracing instrumentation creates a trace.
3. The trace receives a unique Trace ID.
4. The first operation creates a span.
5. When the request reaches another service, trace context is propagated.
6. The downstream service creates another span.
7. Each service records timing and relevant metadata.
8. The spans are exported to a tracing backend.
9. Engineers inspect the trace using tools such as Jaeger or Zipkin.

Example:

```text
Trace ID: abc123

API Gateway
  Span ID: span-1
  Duration: 50 ms

Order Service
  Span ID: span-2
  Duration: 200 ms

Payment Service
  Span ID: span-3
  Duration: 1800 ms

Inventory Service
  Span ID: span-4
  Duration: 100 ms
```

The trace reveals that Payment Service is responsible for most of the request latency.

---

## 3. Trace ID and Span ID

### 3.1 Trace ID

A Trace ID uniquely identifies an entire distributed request.

All spans belonging to the same distributed operation share the same Trace ID.

Example:

```text
Trace ID: 4bf92f3577b34da6a3ce929d0e0e4736
```

If a request passes through five microservices, all five services can record the same Trace ID.

This allows engineers to search for the complete request across different services.

### 3.2 Span ID

A Span ID identifies an individual operation within a trace.

Every span has its own unique Span ID.

Example:

```text
Trace ID: abc123

API Gateway:
  Span ID: span-001

Order Service:
  Span ID: span-002

Payment Service:
  Span ID: span-003

Inventory Service:
  Span ID: span-004
```

Each span may contain:

- Span ID.
- Trace ID.
- Parent Span ID.
- Operation name.
- Start timestamp.
- End timestamp.
- Duration.
- Attributes.
- Events.
- Status.

### 3.3 Parent and Child Spans

Spans form a parent-child relationship.

Example:

```text
Trace: abc123

API Gateway (span-1)
    |
    v
Order Service (span-2)
    |
    +------> Payment Service (span-3)
    |
    +------> Inventory Service (span-4)
```

Here:

- API Gateway is the root span.
- Order Service is a child of API Gateway.
- Payment Service and Inventory Service are children of Order Service.

This structure helps visualize the execution hierarchy.

### 3.4 W3C Trace Context

W3C Trace Context defines a standard format for propagating tracing information across services.

The most common headers are:

**traceparent**

Contains trace ID, parent span ID, and trace flags.

Example:

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

Its format is:

```text
version-trace-id-parent-id-trace-flags
```

**tracestate**

Carries vendor-specific tracing information.

Example:

```http
tracestate: vendor=value
```

Using a standard propagation format allows different services and tracing vendors to exchange trace context.

---

## 4. OpenTelemetry

OpenTelemetry (OTel) is an open-source observability framework for generating, collecting, processing, and exporting telemetry data.

It supports three major telemetry signals:

- Metrics.
- Logs.
- Traces.

OpenTelemetry is vendor-neutral. It allows applications to generate telemetry without becoming tightly coupled to a specific monitoring platform.

### 4.1 OpenTelemetry Architecture

```text
       Java Spring Boot Application
                   |
                   v
          OpenTelemetry SDK
                   |
                   v
             Instrumentation
                   |
                   v
          OpenTelemetry Collector
                   |
         +---------+---------+
         |         |         |
         v         v         v
      Metrics    Traces     Logs
         |         |         |
         v         v         v
    Prometheus   Jaeger    Log Backend
         |
         v
      Grafana
```

The exact architecture depends on the selected exporters and backends.

### 4.2 OpenTelemetry Components

**API**

Provides interfaces for creating telemetry data.

Application code can use APIs to create custom spans, metrics, and events.

**SDK**

Provides the implementation behind the API.

It handles:

- Span creation.
- Metric recording.
- Sampling.
- Resource configuration.
- Exporting telemetry.

**Instrumentation**

Captures telemetry from application frameworks and libraries.

Examples:

- Spring Boot.
- Spring MVC.
- JDBC.
- HTTP clients.
- Kafka clients.

**Collector**

Receives, processes, and exports telemetry data.

It is useful when an organization wants a centralized telemetry pipeline.

Collector responsibilities include:

- Receiving telemetry.
- Processing telemetry.
- Filtering unwanted data.
- Batching data.
- Applying sampling policies.
- Exporting telemetry to monitoring backends.

### 4.3 OpenTelemetry Collector Pipeline

A Collector pipeline commonly consists of three stages:

```text
Receivers
    |
    v
Processors
    |
    v
Exporters
```

**Receivers**

Accept telemetry from applications.

Examples:

- OTLP receiver.
- Prometheus receiver.
- Jaeger receiver.

**Processors**

Modify or process telemetry.

Examples:

- Batch processor.
- Memory limiter.
- Attributes processor.
- Resource processor.
- Filtering processor.

**Exporters**

Send telemetry to backends.

Examples:

- OTLP exporter.
- Prometheus exporter.
- Jaeger-compatible OTLP endpoint.

### 4.4 OTLP Protocol

OTLP stands for OpenTelemetry Protocol.

It is the standard protocol used to transport telemetry data between OpenTelemetry components.

It supports:

- gRPC.
- HTTP.

Common OTLP endpoints use ports such as:

```text
4317 - OTLP over gRPC
4318 - OTLP over HTTP
```

These are conventional defaults and can be changed through configuration.

### 4.5 Why OpenTelemetry Is Important

- Vendor-neutral observability.
- Standardized telemetry collection.
- Automatic and manual instrumentation.
- Support for microservices.
- Integration with multiple monitoring platforms.
- Consistent trace context propagation.
- Centralized telemetry processing.

---

## 5. Prometheus

Prometheus is an open-source monitoring and alerting system primarily used for collecting and querying time-series metrics.

It is widely used for monitoring:

- Spring Boot applications.
- Kubernetes clusters.
- Servers.
- Databases.
- Kafka clusters.
- Infrastructure components.

### 5.1 Prometheus Architecture

```text
 Spring Boot Application
          |
          v
 /actuator/prometheus
          |
          v
     Prometheus
          |
          v
     PromQL Query
          |
          v
       Grafana
          |
          v
      Dashboard
```

Prometheus commonly follows a pull-based architecture.

It periodically scrapes metrics from configured targets.

Example:

```yaml
scrape_configs:
  - job_name: spring-boot
    metrics_path: /actuator/prometheus
    static_configs:
      - targets:
          - localhost:8080
```

### 5.2 Time-Series Metrics

A time series represents a metric measured over time.

Example:

```text
http_requests_total{method="GET",status="200"} 1500
```

Prometheus stores metrics with labels.

A metric may contain:

- Metric name.
- Labels.
- Timestamp.
- Numeric value.

### 5.3 Prometheus Metric Types

**Counter**

A counter is a cumulative value that only increases, except when it resets.

Examples:

- Total HTTP requests.
- Total failed requests.
- Total messages processed.

**Gauge**

A gauge represents a value that can increase or decrease.

Examples:

- Current JVM memory usage.
- Active HTTP requests.
- Current CPU utilization.
- Number of active connections.

**Histogram**

A histogram records observations in configurable buckets.

Examples:

- API response time.
- Database query duration.
- Request processing duration.

It provides bucket counts and summary statistics that can be aggregated across instances.

**Summary**

A summary records observations and calculates configured quantiles on the instrumented instance.

It also tracks count and sum.

Unlike histogram buckets, summary quantiles generally cannot be accurately aggregated across multiple instances.

### 5.4 PromQL

PromQL is the Prometheus Query Language.

It allows engineers to query and analyze metrics.

Examples:

Total HTTP requests:

```promql
http_requests_total
```

Requests per second over five minutes:

```promql
rate(http_requests_total[5m])
```

Error rate:

```promql
rate(http_requests_total{status=~"5.."}[5m])
```

Percentage of failed requests:

```promql
100 *
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

95th percentile latency using a histogram:

```promql
histogram_quantile(
    0.95,
    sum by (le) (
        rate(http_server_request_duration_seconds_bucket[5m])
    )
)
```

### 5.5 Prometheus Alerting

Prometheus supports alert rule evaluation.

Example:

```yaml
groups:
  - name: application-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Application error rate is above 5%"
```

Alertmanager can handle alert grouping, routing, silencing, and notifications.

### 5.6 Prometheus Limitations

- High-cardinality labels can increase memory and storage usage.
- Long-term storage may require additional systems.
- It is primarily designed for metrics, not detailed logs or distributed traces.
- Pull-based scraping requires accessible scrape targets or an appropriate gateway architecture.

Avoid using unique values such as user IDs, email addresses, or request IDs as metric labels. These create high cardinality.

---

## 6. Grafana

Grafana is an open-source observability and visualization platform.

It allows engineers to create dashboards using data from different sources.

Common data sources include:

- Prometheus.
- Loki.
- Elasticsearch.
- Jaeger.
- Tempo.
- InfluxDB.

### 6.1 Grafana Architecture

```text
             Grafana
                |
       +--------+--------+
       |        |        |
       v        v        v
  Prometheus   Loki    Jaeger
       |        |        |
       v        v        v
    Metrics   Logs    Traces
```

Grafana queries the configured data sources and visualizes the results.

### 6.2 Grafana Dashboard Components

**Panels**

Individual visualizations such as:

- Line charts.
- Bar charts.
- Tables.
- Gauges.
- Heatmaps.
- Stat panels.

**Variables**

Allow dashboards to be dynamically filtered.

Examples:

- Environment.
- Service name.
- Region.
- Kubernetes namespace.

**Alerts**

Grafana can evaluate alert rules and notify configured contact points.

### 6.3 Example Production Dashboard

A Spring Boot microservices dashboard may contain:

| Panel | Metric |
|---|---|
| Request throughput | Requests per second |
| API latency | p50, p95, p99 |
| Error rate | HTTP 5xx percentage |
| JVM heap | Heap utilization |
| CPU usage | Process CPU |
| Thread count | Active JVM threads |
| Database pool | Active connections |
| Kafka consumer lag | Pending messages |

### 6.4 Grafana vs Prometheus

| Prometheus | Grafana |
|---|---|
| Collects and stores metrics | Visualizes data |
| Provides PromQL | Provides dashboards |
| Evaluates recording and alert rules | Provides dashboard and alerting capabilities |
| Primarily metrics-focused | Supports multiple observability data sources |

Prometheus and Grafana are frequently used together.

---

## 7. Jaeger

Jaeger is an open-source distributed tracing platform.

It helps engineers monitor and troubleshoot requests across microservices.

### 7.1 Jaeger Features

- Distributed trace collection.
- Trace visualization.
- Service dependency graphs.
- Span inspection.
- Latency analysis.
- Error investigation.
- Integration with OpenTelemetry.

### 7.2 Example

Suppose an API takes three seconds to respond.

Jaeger displays:

```text
Trace ID: abc123

API Gateway
    50 ms
       |
       v
Order Service
   250 ms
       |
       +------> User Service
       |           100 ms
       |
       +------> Payment Service
       |          2400 ms
       |
       +------> Inventory Service
                   150 ms
```

The Payment Service is the primary bottleneck.

### 7.3 Jaeger Architecture

Modern Jaeger deployments can receive telemetry through OpenTelemetry-compatible protocols.

```text
Spring Boot Services
        |
        v
OpenTelemetry SDK
        |
        v
OTLP Export
        |
        v
Jaeger
        |
        v
Trace UI
```

Jaeger is useful for investigating distributed request execution and latency.

---

## 8. Zipkin

Zipkin is another open-source distributed tracing system.

It helps collect, store, and visualize trace information across distributed services.

### 8.1 Zipkin Features

- Trace collection.
- Span visualization.
- Service dependency analysis.
- Latency investigation.
- Integration with tracing instrumentation.

### 8.2 Jaeger vs Zipkin

| Feature | Jaeger | Zipkin |
|---|---|---|
| Primary purpose | Distributed tracing | Distributed tracing |
| Trace visualization | Yes | Yes |
| Span analysis | Yes | Yes |
| OpenTelemetry integration | Yes | Yes |
| Main use case | Distributed system troubleshooting | Distributed system troubleshooting |

Both tools solve similar problems.

The choice depends on existing infrastructure, integrations, operational requirements, and organizational standards.

---

## 9. Micrometer

Micrometer is an application metrics instrumentation facade for Java applications.

It provides a common API for collecting metrics and exporting them to different monitoring systems.

It is commonly integrated with Spring Boot Actuator.

### 9.1 Micrometer Architecture

```text
Spring Boot Application
          |
          v
       Micrometer
          |
     +----+-----+
     |          |
     v          v
 Prometheus  Other Registry
     |
     v
  Grafana
```

Micrometer allows developers to instrument application code without tightly coupling it to one monitoring backend.

### 9.2 Micrometer Core Concepts

**MeterRegistry**

Central registry that manages meters.

Examples:

- Counter.
- Gauge.
- Timer.
- DistributionSummary.

**Counter**

Counts events.

**Gauge**

Measures a value that can increase or decrease.

**Timer**

Measures duration and records the number of recorded events.

**DistributionSummary**

Records the distribution of values, such as payload sizes.

### 9.3 Adding Micrometer to Spring Boot

For a Spring Boot application using Actuator and Prometheus:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Expose the Prometheus endpoint:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus

  endpoint:
    health:
      show-details: when-authorized
```

The metrics endpoint is generally available at:

```text
http://localhost:8080/actuator/prometheus
```

Secure actuator endpoints appropriately in production.

### 9.4 Creating a Custom Counter

Example: count successfully processed orders.

```java
@Service
public class OrderService {

    private final Counter orderCounter;

    public OrderService(MeterRegistry registry) {

        this.orderCounter = Counter.builder("orders.processed")
                .description("Total processed orders")
                .register(registry);
    }

    public void processOrder() {

        // Business logic

        orderCounter.increment();
    }
}
```

The counter increases whenever an order is successfully processed.

### 9.5 Creating a Custom Timer

Example: measure order processing duration.

```java
@Service
public class OrderService {

    private final Timer orderTimer;

    public OrderService(MeterRegistry registry) {

        this.orderTimer = Timer.builder("orders.processing.time")
                .description("Order processing duration")
                .register(registry);
    }

    public void processOrder() {

        orderTimer.record(() -> {

            // Business logic

        });
    }
}
```

Micrometer records the duration and number of executions.

### 9.6 Creating a Gauge

A gauge measures a value that can increase or decrease.

```java
@Component
public class QueueMetrics {

    private final AtomicInteger queueSize =
            new AtomicInteger();

    public QueueMetrics(MeterRegistry registry) {

        Gauge.builder(
                "application.queue.size",
                queueSize,
                AtomicInteger::get
        )
        .description("Current queue size")
        .register(registry);
    }

    public void updateQueueSize(int size) {
        queueSize.set(size);
    }
}
```

The gauge exposes the current queue size.

### 9.7 Automatic Metrics

Spring Boot Actuator and Micrometer can automatically provide useful metrics for supported components.

Examples include:

- JVM memory.
- Garbage collection.
- HTTP server requests.
- HTTP client requests.
- CPU usage.
- Thread count.
- Database connection pools.
- Process uptime.

Exact metrics depend on the Spring Boot version, dependencies, and configuration.

---

## 10. Instrumentation

Instrumentation is the process of adding mechanisms to an application to collect telemetry.

Instrumentation can be automatic or manual.

### 10.1 Automatic Instrumentation

Automatic instrumentation captures telemetry without requiring developers to manually add tracing code to every operation.

Examples:

- HTTP request tracing.
- JDBC query tracing.
- Kafka producer and consumer tracing.
- Spring MVC instrumentation.
- HTTP client instrumentation.

OpenTelemetry Java instrumentation can automatically instrument many supported frameworks and libraries.

### 10.2 Manual Instrumentation

Manual instrumentation is used when developers need custom metrics or spans for business operations.

Example:

```java
@Service
public class PaymentService {

    private final Tracer tracer;

    public PaymentService(Tracer tracer) {
        this.tracer = tracer;
    }

    public void processPayment() {

        Span span = tracer.spanBuilder("process-payment")
                .startSpan();

        try (Scope scope = span.makeCurrent()) {

            // Payment processing logic

        } catch (Exception ex) {

            span.recordException(ex);
            span.setStatus(
                    StatusCode.ERROR,
                    "Payment processing failed"
            );

            throw ex;

        } finally {

            span.end();
        }
    }
}
```

This example uses the OpenTelemetry API.

The required OpenTelemetry API and SDK dependencies must be configured.

In production, prefer supported framework instrumentation and Spring Boot-compatible observability integrations where possible.

### 10.3 Instrumentation Best Practices

- Instrument important business operations.
- Capture useful latency measurements.
- Avoid unnecessary spans.
- Use consistent naming conventions.
- Add relevant attributes.
- Avoid sensitive information in telemetry.
- Ensure trace context is propagated correctly.
- Monitor instrumentation overhead.

---

## 11. Trace Propagation

Trace propagation means passing tracing context between services so that all operations belonging to the same request are connected.

Without propagation, every service may create an independent trace.

This makes it difficult to reconstruct the complete request journey.

### 11.1 HTTP Trace Propagation

Example:

```text
Client
  |
  | traceparent: trace-123
  v
API Gateway
  |
  | traceparent: trace-123
  v
Order Service
  |
  | traceparent: trace-123
  v
Payment Service
```

Each service extracts the incoming trace context and creates a child span.

### 11.2 Kafka Trace Propagation

Distributed tracing also needs to work across asynchronous messaging.

Example:

```text
Order Service
     |
     | Publish message
     | Include trace context
     v
   Kafka
     |
     | Extract trace context
     v
Payment Consumer
     |
     v
Payment Service
```

The producer injects trace context into Kafka message headers.

The consumer extracts that context and continues the trace relationship.

Depending on the messaging pattern, tracing may use parent-child relationships or span links.

### 11.3 Trace Context Propagation in Spring Boot

Modern Spring Boot observability integrations can propagate tracing context through supported HTTP clients and messaging integrations when correctly configured.

Common integrations include:

- RestClient.
- WebClient.
- Supported HTTP client implementations.
- Kafka producer and consumer instrumentation.

For custom integrations, OpenTelemetry provides propagators for injecting and extracting context.

Example concept:

```java
TextMapPropagator propagator =
        GlobalOpenTelemetry.getPropagators()
                .getTextMapPropagator();
```

The propagator can inject trace context into outgoing carriers and extract it from incoming carriers.

Do not manually generate a new Trace ID for every downstream call. Preserve the incoming context.

---

## 12. Sampling Strategies

Sampling determines which traces are recorded and exported.

In large-scale distributed systems, recording every request may create significant storage, network, and processing overhead.

Sampling reduces telemetry volume while retaining useful diagnostic information.

### 12.1 Why Sampling Is Required

Consider a system processing:

```text
1,000,000 requests per day
```

If every request generates multiple spans, the total trace volume can become very large.

Sampling helps control:

- Storage costs.
- Network traffic.
- Collector workload.
- Backend processing.
- Telemetry overhead.

### 12.2 Head-Based Sampling

Head-based sampling makes the sampling decision when a trace starts.

Example:

```text
Incoming Request
       |
       v
Sampling Decision
       |
   +---+---+
   |       |
 Keep    Drop
   |       |
   v       v
Record   Ignore
Trace    Trace
```

If the sampling rate is 10%, approximately 10% of eligible traces are selected.

Advantages:

- Simple implementation.
- Reduces telemetry overhead early.
- Easy to configure.

Disadvantages:

- The decision is made before the complete request outcome is known.
- An error occurring later may belong to a trace that was not sampled.

### 12.3 Tail-Based Sampling

Tail-based sampling makes the decision after collecting the trace data or enough of it to evaluate a policy.

For example:

- Keep all traces containing errors.
- Keep traces slower than two seconds.
- Keep 5% of successful traces.
- Keep traces from important business operations.

Architecture:

```text
Application Services
        |
        v
 OpenTelemetry Collector
        |
        v
 Collect Trace Data
        |
        v
 Evaluate Sampling Policy
        |
   +----+----+
   |         |
 Keep      Drop
   |         |
   v         v
Backend   Discard
```

Advantages:

- Can prioritize failed traces.
- Can retain slow traces.
- Supports business-aware sampling policies.

Disadvantages:

- Requires buffering.
- Consumes more collector resources.
- Needs careful configuration for distributed traces.
- Can introduce additional operational complexity.

### 12.4 Probability Sampling

Probability sampling selects traces according to a configured probability.

Example:

```text
Sampling probability = 0.10

Expected sampled traces = 10%
```

The actual number can vary.

### 12.5 Parent-Based Sampling

Parent-based sampling respects the sampling decision of the parent span.

If a parent trace is sampled, child spans generally follow that decision.

This helps maintain consistent traces across services.

If each service independently makes an unrelated sampling decision, the resulting traces may become incomplete.

### 12.6 Head-Based vs Tail-Based Sampling

| Feature | Head-Based | Tail-Based |
|---|---|---|
| Decision timing | At trace start | After collecting trace data |
| Error-aware decision | Not based on future errors | Can prioritize errors |
| Slow-request detection | Cannot know future duration | Can retain slow traces |
| Complexity | Lower | Higher |
| Resource requirements | Lower | Higher |
| Typical use | High-volume general tracing | Selective retention of important traces |

**Important:** Tail-based sampling requires the relevant spans of a trace to reach the same sampling decision point. Collector routing and buffering must be designed to avoid splitting traces across independent sampling decisions.

---

## 13. End-to-End Observability Architecture for Spring Boot Microservices

Consider an enterprise telecom governance platform.

The platform contains:

- API Gateway.
- Governance Service.
- Control Service.
- NMS Service.
- Analytics Service.
- Kafka.
- PostgreSQL.
- Redis.

A user opens the Control Tower dashboard and requests compliance information.

### 13.1 Architecture

```text
                 User
                  |
                  v
              API Gateway
                  |
                  v
           Governance Service
                  |
          +-------+-------+
          |               |
          v               v
      Control Service   Redis
          |
          v
        Kafka
          |
          v
       NMS Service
          |
          v
       PostgreSQL
          |
          v
     Analytics Service


       Observability Layer
       ===================

  Micrometer + OpenTelemetry
              |
              v
     OpenTelemetry Collector
              |
      +-------+--------+
      |       |        |
      v       v        v
 Prometheus Jaeger   Log Backend
      |       |        |
      +-------+--------+
              |
              v
           Grafana
```

This is a logical architecture; the exact deployment may use separate telemetry pipelines for metrics, logs, and traces.

### 13.2 Example Production Incident

Suppose users report that the Control Tower dashboard is taking too long to load.

**Step 1: Check Metrics**

Grafana shows:

```text
API p95 latency: 3.5 seconds
Error rate: 2%
CPU usage: 65%
Memory usage: 70%
```

The API latency is significantly higher than expected.

**Step 2: Check Distributed Traces**

Jaeger shows:

```text
Governance Service: 200 ms
Control Service: 300 ms
NMS Service: 2500 ms
PostgreSQL: 200 ms
```

The NMS Service is responsible for most of the latency.

**Step 3: Check Logs**

Search logs using the Trace ID.

The logs reveal:

```text
WARN: External NMS API timeout.
WARN: Retrying external API request.
ERROR: Maximum retry attempts reached.
```

**Step 4: Identify Root Cause**

The external NMS API is responding slowly, and the retry mechanism is increasing the overall request duration.

**Step 5: Apply Solution**

- Configure appropriate connection and read timeouts.
- Use exponential backoff with jitter.
- Apply circuit breaker protection.
- Use asynchronous processing where appropriate.
- Cache frequently requested data.
- Monitor external API latency separately.

**Step 6: Verify**

Use metrics and traces to verify that latency has returned to acceptable levels.

This demonstrates how metrics, logs, and traces work together during production troubleshooting.

---

## 14. Important Observability Best Practices

### Metrics

- Track request rate, error rate, and latency.
- Monitor JVM memory and garbage collection.
- Monitor database connection pools.
- Track Kafka consumer lag.
- Avoid high-cardinality labels.
- Configure meaningful alerts.

### Logs

- Prefer structured JSON logging.
- Include Trace ID and Span ID where available.
- Use consistent log levels.
- Mask sensitive information.
- Configure retention and rotation.
- Centralize logs.

### Traces

- Instrument important service boundaries.
- Propagate trace context across HTTP and Kafka.
- Use consistent span names.
- Record errors and relevant attributes.
- Configure sampling carefully.
- Avoid recording sensitive payloads.

### Dashboards and Alerts

- Build dashboards around business and technical SLIs.
- Track p95 and p99 latency.
- Alert on user-impacting symptoms.
- Avoid excessive alerts.
- Define clear alert ownership.
- Monitor the observability infrastructure itself.

### Important Metrics to Monitor

| Category | Important Metrics |
|---|---|
| API | Request rate, latency, error rate |
| JVM | Heap, GC pauses, thread count |
| Database | Connection pool, query latency |
| Kafka | Consumer lag, throughput, failures |
| Infrastructure | CPU, memory, disk, network |
| Business | Orders processed, compliance checks completed |
| Distributed tracing | Trace duration, error spans, service latency |

A useful monitoring model is the RED method:

- **Rate:** How many requests are being processed?
- **Errors:** How many requests are failing?
- **Duration:** How long are requests taking?

For infrastructure, the USE method is also useful:

- **Utilization:** How much of a resource is being used?
- **Saturation:** How overloaded is the resource?
- **Errors:** How many errors is the resource generating?

---

## 15. Common Interview Questions and Answers

### Q1. What is the difference between metrics, logs, and traces?

Metrics provide numerical measurements of application health, logs provide detailed event records, and traces show the complete journey of a request across distributed services.

For example, metrics identify increased API latency, traces identify the slow microservice, and logs help identify the exact error.

### Q2. What is distributed tracing?

Distributed tracing tracks a request across multiple services and records the execution time of individual operations.

It helps identify latency bottlenecks, service failures, and dependency issues in microservices architectures.

### Q3. What is the difference between Trace ID and Span ID?

A Trace ID identifies the complete distributed request, while a Span ID identifies an individual operation within that request.

Multiple spans share the same Trace ID.

### Q4. What is OpenTelemetry?

OpenTelemetry is an open-source, vendor-neutral observability framework used to generate, collect, process, and export metrics, logs, and traces.

It provides APIs, SDKs, instrumentation, and the OpenTelemetry Collector.

### Q5. What is the difference between OpenTelemetry and Prometheus?

OpenTelemetry is a broader observability framework that supports metrics, logs, and traces.

Prometheus is primarily a metrics monitoring and time-series database system.

OpenTelemetry can export metrics to compatible monitoring systems.

### Q6. What is Micrometer?

Micrometer is a metrics instrumentation facade for Java applications.

It provides a common API for recording metrics and exporting them to monitoring systems such as Prometheus.

It integrates with Spring Boot Actuator.

### Q7. What is the difference between Prometheus and Grafana?

Prometheus collects and stores metrics and provides PromQL for querying them.

Grafana visualizes data from Prometheus and other data sources through dashboards.

### Q8. What is Jaeger?

Jaeger is a distributed tracing platform used to collect, visualize, and analyze traces across microservices.

It helps identify slow services and understand request execution paths.

### Q9. What is the difference between Jaeger and Zipkin?

Both are distributed tracing systems.

They collect and visualize trace data and help investigate latency and service dependencies.

The selection generally depends on infrastructure, integrations, and operational requirements.

### Q10. What is instrumentation?

Instrumentation is the process of adding mechanisms to an application to collect telemetry.

It can be automatic through framework integrations or manual through custom metrics and spans.

### Q11. How does trace propagation work?

Trace propagation passes trace context between services using standard formats such as W3C Trace Context.

The downstream service extracts the context and creates child spans, allowing the complete request to be represented as one distributed trace.

### Q12. What is sampling in distributed tracing?

Sampling determines which traces should be collected and exported.

It helps control telemetry storage, processing, and network overhead in high-volume systems.

### Q13. What is the difference between head-based and tail-based sampling?

Head-based sampling decides whether to record a trace when it starts.

Tail-based sampling decides after collecting the trace data, allowing policies to prioritize slow or failed requests.

### Q14. How would you monitor a Spring Boot microservices application?

I would use Spring Boot Actuator and Micrometer to expose application metrics, Prometheus to collect metrics, and Grafana to visualize them.

For distributed tracing, I would use OpenTelemetry instrumentation and export traces to Jaeger.

I would also integrate centralized structured logging with Trace ID and Span ID so that logs and traces can be correlated during production troubleshooting.

### Q15. How do you identify a slow microservice in production?

First, I check Grafana dashboards for API latency, throughput, and error rates.

Then I inspect distributed traces in Jaeger to identify which service or operation consumes the most time.

Finally, I search centralized logs using the Trace ID to identify the underlying cause, such as slow database queries, external API timeouts, or repeated retries.

---

## 16. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| Observability | Understanding internal application behavior |
| Metrics | Numerical measurements over time |
| Logs | Timestamped application events |
| Traces | End-to-end request execution |
| Trace ID | Unique identifier for a distributed trace |
| Span ID | Identifier for an individual operation |
| Parent Span | Span that initiated another span |
| OpenTelemetry | Vendor-neutral observability framework |
| OTLP | OpenTelemetry Protocol |
| Collector | Receives, processes, and exports telemetry |
| Prometheus | Metrics collection and time-series monitoring |
| PromQL | Prometheus query language |
| Grafana | Monitoring dashboards and visualization |
| Jaeger | Distributed tracing platform |
| Zipkin | Distributed tracing platform |
| Micrometer | Java metrics instrumentation facade |
| Instrumentation | Capturing telemetry from application code |
| Trace propagation | Passing trace context between services |
| Head-based sampling | Sampling decision at trace start |
| Tail-based sampling | Sampling decision after trace collection |
| Counter | Cumulative measurement |
| Gauge | Value that can increase or decrease |
| Histogram | Distribution of observations in buckets |
| Timer | Measures execution duration |
| RED | Rate, Errors, Duration |
| USE | Utilization, Saturation, Errors |

---

## 17. SDE-2 Interview Preparation Checklist

You should be able to explain and implement the following:

- [ ] Metrics vs logs vs traces.
- [ ] Distributed tracing architecture.
- [ ] Trace ID, Span ID, and Parent Span.
- [ ] W3C Trace Context.
- [ ] OpenTelemetry architecture.
- [ ] OpenTelemetry Collector: receivers, processors, exporters.
- [ ] Prometheus architecture and scrape mechanism.
- [ ] PromQL queries for request rate and error rate.
- [ ] Counter, Gauge, Histogram, and Summary.
- [ ] Grafana dashboards and alerts.
- [ ] Jaeger and Zipkin.
- [ ] Micrometer integration with Spring Boot.
- [ ] Custom metrics using Counter, Gauge, and Timer.
- [ ] Automatic vs manual instrumentation.
- [ ] HTTP trace propagation.
- [ ] Kafka trace propagation.
- [ ] Head-based vs tail-based sampling.
- [ ] RED and USE monitoring methods.
- [ ] Production troubleshooting using metrics, logs, and traces.
- [ ] High-cardinality metric problems.
- [ ] Observability overhead and sampling trade-offs.

**Practical implementation goal:** Build two Spring Boot microservices communicating through REST and Kafka. Instrument both using Micrometer and OpenTelemetry, collect metrics with Prometheus, visualize them in Grafana, and inspect distributed traces using Jaeger. Generate an intentional downstream API delay and troubleshoot it using all three observability pillars.




# 8.5 SRE Fundamentals

## 1. What is SRE?

SRE stands for **Site Reliability Engineering**.

It is an engineering discipline that applies software engineering principles to infrastructure and operations to build reliable, scalable, and maintainable systems.

The primary goal of SRE is to ensure that applications remain available, reliable, performant, and scalable while allowing engineering teams to release new features quickly.

SRE focuses on:

- Service availability.
- System reliability.
- Performance and latency.
- Incident management.
- Monitoring and alerting.
- Automation.
- Capacity planning.
- Disaster recovery.
- Continuous improvement.

### 1.1 Traditional Operations vs SRE

| Traditional Operations | SRE |
|---|---|
| Primarily manual operations | Automation-driven operations |
| Reactive issue handling | Proactive reliability engineering |
| Manual deployments | Automated CI/CD |
| Infrastructure-focused | Application and infrastructure reliability |
| Limited reliability measurement | SLI, SLO, and SLA |
| Fix incidents individually | Learn from incidents and prevent recurrence |

### 1.2 Example

Consider an enterprise telecom governance application used by 10,000 employees.

If the application becomes unavailable:

- Users cannot access compliance dashboards.
- Governance workflows stop.
- Compliance checks may be delayed.
- Business operations are affected.

The SRE team ensures that:

- Application availability is monitored.
- Alerts detect failures.
- Recovery mechanisms are available.
- Infrastructure can scale.
- Incidents are resolved quickly.
- Recurring failures are prevented.

---

## 2. SLA – Service Level Agreement

An SLA is a formal agreement between a service provider and a customer that defines the expected service quality.

It generally includes measurable commitments such as:

- Availability.
- Response time.
- Support response time.
- Service restoration time.
- Data protection and recovery commitments.
- Consequences or service credits when contractual commitments are not met.

### 2.1 Example

Suppose a cloud provider offers the following SLA:

```text
Monthly Availability Commitment: 99.9%

Support Response Time:
Critical incident: 15 minutes

Service Availability:
99.9% per calendar month
```

If the provider fails to meet the contractual commitment, the customer may be eligible for service credits depending on the SLA terms.

### 2.2 SLA Characteristics

- It is an agreement between a service provider and a customer.
- It defines measurable service commitments.
- It may contain penalties or service credits.
- It defines responsibilities of both parties.
- It establishes expectations for service delivery.

---

## 3. SLO – Service Level Objective

An SLO is an internal or agreed-upon target for a service-level indicator.

It defines the reliability level that the engineering team wants to achieve.

### 3.1 Example

Suppose the business requires an API to be highly available.

The engineering team defines:

```text
SLO:

Monthly availability >= 99.9%

API p95 latency < 300 ms

Successful request rate >= 99.5%
```

These objectives help engineers measure whether the system is meeting its reliability expectations.

### 3.2 Why SLO Is Important

- Defines measurable reliability targets.
- Helps engineering teams prioritize reliability work.
- Guides release decisions.
- Helps balance reliability and feature development.
- Provides a basis for error-budget calculations.

### 3.3 SLO vs SLA

An SLO is a reliability objective, whereas an SLA is a formal service agreement.

An organization may set an internal SLO that is stricter than its customer-facing SLA to provide a safety margin.

---

## 4. SLI – Service Level Indicator

An SLI is the actual measurement used to evaluate service reliability.

It measures how well the application is performing against an SLO.

### 4.1 Examples of SLIs

| SLI | Measurement |
|---|---|
| Availability | Percentage of successful eligible requests |
| Latency | API response time |
| Error rate | Percentage of failed requests |
| Throughput | Requests processed per second |
| Durability | Percentage of data successfully retained |
| Freshness | Time since data was last updated |

### 4.2 Example

Suppose an API receives 100,000 requests in one month.

Out of these:

- Successful requests: 99,950.
- Failed requests: 50.

Availability-style success rate:

\[
SLI = \frac{Successful\ Requests}{Total\ Eligible\ Requests}\times100
\]

\[
SLI = \frac{99,950}{100,000}\times100
\]

\[
SLI = 99.95\%
\]

If the SLO is 99.9%, the service has achieved its target.

**Important:** Availability SLIs should use a clearly defined eligible-request population. Health-check traffic, planned exclusions, and other special cases must be treated consistently with the service's reliability policy.

---

## 5. SLA vs SLO vs SLI

This is one of the most frequently asked SRE interview questions.

| Concept | Full Form | Meaning | Example |
|---|---|---|---|
| SLA | Service Level Agreement | Contractual commitment | 99.9% availability commitment |
| SLO | Service Level Objective | Reliability target | Target 99.95% availability |
| SLI | Service Level Indicator | Actual measurement | Measured availability 99.97% |

### Easy Way to Remember

- **SLI:** What are we measuring?
- **SLO:** What target do we want?
- **SLA:** What have we promised the customer?

Example:

```text
SLI = Actual API availability is 99.95%

SLO = Target API availability is 99.9%

SLA = Contractual availability commitment is 99.5%
```

The actual SLI is currently better than both targets.

---

## 6. Error Budget

An error budget is the amount of unreliability a service can tolerate while still meeting its SLO.

It represents the difference between perfect reliability and the defined reliability objective.

### 6.1 Example

Suppose the monthly availability SLO is 99.9%.

This means the application can tolerate 0.1% unavailability within the measurement window.

\[
Error\ Budget = 100\% - SLO
\]

\[
= 100\% - 99.9\%
\]

\[
= 0.1\%
\]

For a 30-day month:

\[
30 \times 24 \times 60 = 43,200\ minutes
\]

Allowed downtime:

\[
43,200 \times 0.001 = 43.2\ minutes
\]

<text id="85142-note" color="secondary">The 43.2-minute figure assumes a time-based availability SLI over the entire 30-day period. A request-based SLI uses a different calculation.</text>

### 6.2 Error Budget Calculation

| Availability SLO | Monthly Error Budget (30 days) |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |
| 99.999% | 26 seconds |

### 6.3 How Error Budget Is Used

Suppose an application has a 99.9% availability SLO.

The engineering team has a monthly error budget of approximately 43 minutes.

Scenario A: The application uses only 10 minutes of its error budget.

- Reliability is within the target.
- The team can continue normal feature releases.
- The team should still monitor reliability.

Scenario B: The application consumes the entire error budget.

- The SLO has been breached or is at risk.
- The team may pause risky releases.
- Engineering effort shifts toward reliability improvements.
- The team investigates recurring incidents.

### 6.4 Error Budget Policy

An error budget policy defines what happens when the budget is being consumed too quickly or exhausted.

Example:

```text
If error budget is healthy:
    Continue normal releases.

If error budget is running low:
    Increase reliability reviews.

If error budget is exhausted:
    Restrict risky releases.
    Prioritize reliability improvements.
    Review recurring incidents.
```

Error budgets create a balance between feature delivery and system stability.

---

## 7. Availability

Availability measures the percentage of time a system is operational and accessible.

### 7.1 Availability Formula

\[
Availability =
\frac{Uptime}{Uptime + Downtime}\times100
\]

Example:

If an application is available for 29 days and unavailable for 1 day:

\[
Availability = \frac{29}{30}\times100
\]

\[
= 96.67\%
\]

### 7.2 Availability Targets

| Availability | Approximate Downtime Per 30-Day Month |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |
| 99.999% | 26 seconds |

These values assume continuous time-based availability measurement.

### 7.3 Techniques to Improve Availability

**1. Load Balancing**

Distributes incoming traffic across multiple application instances.

**2. Horizontal Scaling**

Runs multiple instances of an application.

**3. Health Checks**

Detects unhealthy application instances.

**4. Auto-Healing**

Automatically restarts or replaces unhealthy instances.

**5. Database Replication**

Maintains additional database replicas for read scaling or failover.

**6. Multi-AZ Deployment**

Deploys resources across multiple availability zones to reduce single-zone failure risk.

**7. Circuit Breaker**

Prevents repeated calls to an unhealthy downstream service.

**8. Graceful Degradation**

Keeps essential functionality available even when some dependencies fail.

**9. Caching**

Reduces dependency load and can support selected read operations during temporary downstream issues.

### 7.4 High Availability Architecture

```text
                Users
                  |
                  v
             Load Balancer
                  |
          +-------+-------+
          |               |
          v               v
      App Instance 1  App Instance 2
          |               |
          +-------+-------+
                  |
                  v
             Database
                  |
           +------+------+
           |             |
           v             v
        Primary       Replica
```

This architecture reduces the impact of an individual application-instance failure. The database layer also needs a properly designed failover strategy.

---

## 8. Reliability

Reliability is the ability of a system to perform its intended function correctly and consistently over time.

A system can be available but unreliable.

For example:

- An API responds successfully but returns incorrect data.
- A payment service is reachable but processes the same payment twice.
- A compliance service responds but produces stale information.

These systems may be available from a basic uptime perspective but are not functioning reliably.

### 8.1 Availability vs Reliability

| Availability | Reliability |
|---|---|
| Is the service accessible? | Does the service work correctly and consistently? |
| Often measured using uptime | Measured using failure-free behavior and other quality indicators |
| Focuses on accessibility | Focuses on correct operation over time |
| Example: API responds | Example: API returns correct payment status |

### 8.2 Reliability Engineering Techniques

- Redundancy.
- Fault tolerance.
- Retry with exponential backoff.
- Circuit breakers.
- Bulkheads.
- Timeouts.
- Idempotency.
- Replication.
- Automated recovery.
- Disaster recovery.
- Chaos engineering.
- Continuous monitoring.

### 8.3 Example

Suppose an Order Service calls Payment Service.

If Payment Service is temporarily unavailable:

1. Apply a timeout.
2. Retry only when appropriate.
3. Use exponential backoff and jitter.
4. Apply circuit breaker protection.
5. Avoid duplicate payment processing through idempotency.
6. Record failures and trigger alerts.
7. Recover failed operations through controlled retry or reconciliation.

These techniques improve reliability.

---

## 9. MTTR – Mean Time to Repair / Restore

MTTR commonly refers to Mean Time to Repair or Mean Time to Restore.

In SRE, it often describes the average time required to restore a service after an incident.

The exact definition should be agreed upon within the organization.

### 9.1 Formula

\[
MTTR = \frac{Total\ Restoration\ Time}{Number\ of\ Incidents}
\]

Example:

An application experiences three incidents:

| Incident | Restoration Time |
|---|---:|
| Incident 1 | 30 minutes |
| Incident 2 | 60 minutes |
| Incident 3 | 90 minutes |

\[
MTTR = \frac{30+60+90}{3}
\]

\[
MTTR = 60\ minutes
\]

The average restoration time is 60 minutes.

### 9.2 How to Reduce MTTR

- Automated monitoring.
- Effective alerting.
- Centralized logs.
- Distributed tracing.
- Runbooks.
- Automated rollback.
- Health checks.
- Automated recovery.
- Clear incident ownership.
- Faster escalation.
- Well-tested disaster recovery procedures.

### 9.3 Example

Suppose a production deployment causes an API failure.

Without automation:

- Engineers manually identify the issue.
- They investigate logs.
- They manually roll back the deployment.
- Recovery takes 45 minutes.

With automated rollback and monitoring:

- The system detects the failure.
- Deployment health checks fail.
- The pipeline rolls back automatically.
- Recovery takes 10 minutes.

Automated recovery reduces MTTR.

---

## 10. MTBF – Mean Time Between Failures

MTBF measures the average operating time between failures of a repairable system.

It is commonly used to understand the reliability of infrastructure and hardware components.

### 10.1 Formula

\[
MTBF = \frac{Total\ Operating\ Time}{Number\ of\ Failures}
\]

Example:

A server operates for 1,000 hours and experiences five failures.

\[
MTBF = \frac{1000}{5}
\]

\[
MTBF = 200\ hours
\]

The average operating time between failures is 200 hours.

### 10.2 MTBF vs MTTR

| MTBF | MTTR |
|---|---|
| Mean Time Between Failures | Mean Time to Repair/Restore |
| Measures operating time between failures | Measures restoration time |
| Higher is generally better | Lower is generally better |
| Focuses on failure frequency | Focuses on recovery speed |

### 10.3 Relationship with Availability

For a repairable system under simplified steady-state assumptions:

\[
Availability = \frac{MTBF}{MTBF + MTTR}
\]

Example:

```text
MTBF = 990 hours
MTTR = 10 hours
```

\[
Availability = \frac{990}{990+10}\times100
\]

\[
= 99\%
\]

This formula is useful for understanding the relationship between failure frequency and restoration time.

**Note:** MTBF is not the same as the time between every operational incident in all software systems. Define the failure event and operating-time measurement carefully.

---

## 11. Incident Severity

Incident severity indicates the business and technical impact of a production issue.

It helps teams prioritize incidents and allocate engineering resources.

### 11.1 Common Severity Levels

| Severity | Meaning | Example |
|---|---|---|
| SEV-1 / Critical | Major business impact or widespread outage | Entire production platform unavailable |
| SEV-2 / High | Significant functionality affected | Payment processing unavailable |
| SEV-3 / Medium | Limited functionality or user group affected | One dashboard feature failing |
| SEV-4 / Low | Minor issue with limited impact | UI formatting defect |

Severity definitions vary between organizations.

### 11.2 Severity vs Priority

These terms are related but different.

**Severity** describes the impact of the incident.

**Priority** describes how urgently the team should work on it.

Example:

A production issue affecting a large number of users may have high severity and high priority.

A low-impact issue with an important regulatory deadline may still receive high priority.

### 11.3 Incident Management Process

```text
Incident Detected
       |
       v
Incident Reported
       |
       v
Severity Assigned
       |
       v
Incident Owner Assigned
       |
       v
Investigation
       |
       v
Mitigation / Recovery
       |
       v
Service Validation
       |
       v
Communication
       |
       v
Postmortem
```

The objective is to restore service quickly, communicate clearly, and learn from the incident.

---

## 12. On-Call Engineering

On-call engineering means assigning engineers responsibility for responding to production incidents during scheduled support periods.

The on-call engineer is responsible for acknowledging alerts, investigating failures, coordinating recovery, and escalating incidents when required.

### 12.1 On-Call Responsibilities

- Monitor production alerts.
- Acknowledge critical incidents.
- Investigate application failures.
- Check dashboards and logs.
- Inspect distributed traces.
- Follow incident runbooks.
- Restore service.
- Communicate status.
- Escalate unresolved issues.
- Document incident details.

### 12.2 Example On-Call Rotation

```text
Week 1: Engineer A
Week 2: Engineer B
Week 3: Engineer C
Week 4: Engineer D
```

A rotation distributes operational responsibility across the team.

### 12.3 On-Call Best Practices

- Define clear ownership.
- Maintain escalation contacts.
- Use documented runbooks.
- Avoid unnecessary alerts.
- Provide adequate handover.
- Ensure recovery permissions are available.
- Maintain a backup escalation engineer.
- Avoid unsustainable on-call schedules.
- Review incidents after resolution.

---

## 13. Alert Fatigue

Alert fatigue happens when engineers receive too many alerts, especially alerts that are irrelevant, repetitive, or not actionable.

Over time, engineers may start ignoring alerts, including important production incidents.

### 13.1 Causes of Alert Fatigue

- Too many alerts.
- Poorly configured thresholds.
- Duplicate alerts.
- Alerts for non-critical events.
- Alerts caused by temporary spikes.
- Alerts without actionable information.
- Missing alert grouping.
- Incorrect severity assignment.

### 13.2 Example

Suppose a team receives 500 alerts every day.

Only five alerts require immediate engineering action.

The remaining alerts create unnecessary noise.

This can cause engineers to overlook an important production failure.

### 13.3 How to Reduce Alert Fatigue

- Alert only on actionable conditions.
- Use meaningful thresholds.
- Group related alerts.
- Configure alert deduplication.
- Use warning and critical severity levels.
- Apply alert suppression during maintenance.
- Use anomaly detection where appropriate.
- Review noisy alerts regularly.
- Alert on user-impacting symptoms.

**Important principle:** Every production alert should have a clear owner and an expected action.

---

## 14. Alert Thresholds

An alert threshold defines the condition under which the monitoring system generates an alert.

Thresholds help detect abnormal application behavior.

### 14.1 Example Thresholds

| Metric | Warning | Critical |
|---|---|---|
| CPU usage | Above 70% | Above 90% |
| Memory usage | Above 75% | Above 90% |
| API p95 latency | Above 500 ms | Above 1 second |
| Error rate | Above 2% | Above 5% |
| Kafka consumer lag | Above 1,000 | Above 10,000 |

These are illustrative values, not universal production standards. Real thresholds should depend on baseline performance, capacity, and business impact.

### 14.2 Static Thresholds

A static threshold uses a predefined value.

Example:

```text
If CPU usage > 90% for 5 minutes:
    Trigger critical alert.
```

### 14.3 Dynamic Thresholds

Dynamic thresholds use historical behavior or statistical patterns.

Example:

```text
Normal API latency: 100-200 ms

Current API latency: 1500 ms

Alert because latency is significantly above baseline.
```

Dynamic thresholds can be useful when normal traffic patterns vary by time or workload.

### 14.4 Alert Configuration Best Practices

- Avoid alerting on momentary spikes.
- Use an appropriate evaluation window.
- Configure `for` durations to reduce transient alerts.
- Separate warning and critical conditions.
- Monitor user-facing symptoms.
- Include dashboard and runbook links.
- Review thresholds after major changes.

### 14.5 Example Prometheus Alert

```yaml
groups:
  - name: api-alerts
    rules:
      - alert: HighApiLatency
        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (
              rate(http_server_request_duration_seconds_bucket[5m])
            )
          ) > 1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "API p95 latency is above 1 second"
```

This alert triggers when the measured p95 latency remains above one second for five minutes.

---

## 15. Escalation Policies

An escalation policy defines who should be notified when an incident is not acknowledged or resolved within a specified period.

It ensures that critical production issues reach the right engineers.

### 15.1 Example Escalation Flow

```text
Critical Alert
      |
      v
Primary On-Call Engineer
      |
      | No acknowledgement
      v
Secondary On-Call Engineer
      |
      | Still unresolved
      v
Engineering Manager
      |
      v
Incident Commander
```

### 15.2 Escalation Policy Example

| Stage | Responsible Person | Action |
|---|---|---|
| Level 1 | Primary on-call | Acknowledge and investigate |
| Level 2 | Secondary on-call | Provide backup support |
| Level 3 | Technical lead | Coordinate technical recovery |
| Level 4 | Incident commander | Coordinate major incident response |
| Level 5 | Management / business owner | Business communication and decisions |

### 15.3 Escalation Best Practices

- Define acknowledgement time.
- Define escalation time.
- Maintain updated contact information.
- Establish primary and secondary ownership.
- Define major incident procedures.
- Ensure escalation does not depend on one individual.
- Document the escalation policy.

---

## 16. Root Cause Analysis (RCA)

Root Cause Analysis is a systematic process used to identify the underlying reasons behind an incident.

The goal is not just to fix the immediate symptom but to understand why the failure occurred and prevent recurrence.

### 16.1 Example Production Incident

Suppose a Spring Boot application becomes unavailable.

Initial observation:

```text
HTTP 503 errors increased.
Application response time increased.
Database connections were exhausted.
```

Investigation:

1. Check Grafana metrics.
2. Inspect application logs.
3. Review distributed traces.
4. Inspect database connection pool metrics.
5. Check recent deployments.
6. Identify long-running database queries.

Root cause:

A new API introduced an inefficient query that held database connections for too long.

This caused connection pool exhaustion, making subsequent requests fail.

### 16.2 RCA Process

```text
Incident
   |
   v
Collect Evidence
   |
   v
Establish Timeline
   |
   v
Identify Symptoms
   |
   v
Investigate Dependencies
   |
   v
Identify Root Cause
   |
   v
Define Corrective Actions
   |
   v
Track Preventive Actions
```

### 16.3 Five Whys Technique

The Five Whys technique repeatedly asks why a failure occurred to identify underlying causes.

Example:

**Problem:** API requests are failing.

1. Why are API requests failing?

   Because database connections are exhausted.

2. Why are database connections exhausted?

   Because requests are holding connections for too long.

3. Why are requests holding connections for too long?

   Because a new query is executing inefficiently.

4. Why is the query inefficient?

   Because an important filter column does not have an appropriate index.

5. Why was the issue not detected before deployment?

   Because database performance testing did not cover production-like data volume.

Root cause:

Insufficient query performance validation with realistic data.

### 16.4 Corrective and Preventive Actions

**Immediate mitigation:**

- Roll back the problematic deployment.
- Restore normal database connection availability.
- Verify API health.

**Corrective actions:**

- Add the required index.
- Optimize the query.
- Review connection pool configuration.

**Preventive actions:**

- Add performance testing.
- Monitor slow queries.
- Include database performance checks in CI/CD.
- Add alerts for connection pool saturation.

### 16.5 RCA Document Structure

A good RCA document contains:

1. Incident summary.
2. Incident ID.
3. Severity.
4. Impacted services.
5. Start and end time.
6. Business impact.
7. Incident timeline.
8. Detection mechanism.
9. Root cause.
10. Contributing factors.
11. Immediate mitigation.
12. Corrective actions.
13. Preventive actions.
14. Action owners.
15. Target completion dates.
16. Lessons learned.

---

## 17. Blameless Postmortems

A blameless postmortem is a review conducted after an incident to understand what happened and improve the system without blaming individuals.

The focus is on systems, processes, tooling, and conditions that allowed the incident to occur.

### 17.1 Why Blameless Postmortems Matter

Production failures are often caused by multiple contributing factors.

Examples:

- Missing monitoring.
- Incorrect configuration.
- Incomplete testing.
- Unexpected traffic.
- Dependency failure.
- Insufficient capacity.
- Weak deployment safeguards.

Blaming an individual does not address these underlying conditions.

A blameless approach encourages engineers to report mistakes, share information, and improve reliability.

### 17.2 Example

Suppose an engineer deploys a configuration change that causes production downtime.

A blame-oriented response:

```text
Who deployed the incorrect configuration?
Why did the engineer make this mistake?
```

A blameless response:

```text
Why did the deployment process allow an unsafe
configuration to reach production?

Why was there no automated validation?

Why did monitoring fail to detect the issue
before users were affected?
```

The goal is to improve the deployment and validation process.

### 17.3 Blameless Postmortem Structure

| Section | Description |
|---|---|
| Summary | What happened? |
| Impact | Which users and services were affected? |
| Timeline | When did events occur? |
| Detection | How was the incident discovered? |
| Root cause | What underlying conditions caused it? |
| Resolution | How was service restored? |
| Lessons learned | What did the team learn? |
| Action items | What changes will prevent recurrence? |

### 17.4 Example Action Items

- Add deployment validation.
- Implement automated rollback.
- Improve health checks.
- Add database connection alerts.
- Improve runbooks.
- Introduce performance testing.
- Improve service dependency monitoring.

Action items should have owners, priorities, and deadlines.

---

## 18. SRE in a Spring Boot Microservices Architecture

Consider an enterprise application with the following services:

- API Gateway.
- Governance Service.
- Control Service.
- NMS Service.
- Analytics Service.
- Kafka.
- PostgreSQL.
- Redis.

The SRE team is responsible for ensuring that the platform remains reliable.

### 18.1 Reliability Architecture

```text
                    Users
                      |
                      v
                 Load Balancer
                      |
                      v
                 API Gateway
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
     Governance   Control       NMS
      Service     Service     Service
          |           |           |
          +-----------+-----------+
                      |
                      v
                    Kafka
                      |
                      v
                Analytics Service
                      |
                      v
                  PostgreSQL


               SRE Monitoring
               ==============

                Prometheus
                     |
                     v
                  Grafana
                     |
             +-------+-------+
             |               |
             v               v
          Alerts         Dashboards
             |
             v
        On-call Team
             |
             v
       Incident Response
             |
             v
        Root Cause Analysis
             |
             v
      Reliability Improvements
```

### 18.2 Example SRE Objectives

| Service | SLI | Example SLO |
|---|---|---|
| API Gateway | Successful request rate | 99.9% |
| Governance API | p95 latency | Below 300 ms |
| Control Service | Error rate | Below 0.5% |
| Kafka Consumer | Message processing delay | Below agreed threshold |
| Analytics Service | Data freshness | Within 5 minutes |

These are illustrative objectives. Actual targets should reflect business requirements and user expectations.

### 18.3 Handling a Production Incident

Suppose the Analytics Service stops processing Kafka messages.

**Step 1: Detection**

Prometheus shows increasing Kafka consumer lag.

**Step 2: Alerting**

An alert is triggered when consumer lag remains above the defined threshold.

**Step 3: Incident Response**

The primary on-call engineer acknowledges the alert.

**Step 4: Investigation**

The engineer checks:

- Kafka consumer logs.
- Consumer group status.
- Processing latency.
- Database connection pool.
- Recent deployment changes.

**Step 5: Root Cause**

A downstream database query is slow, causing the consumer to process messages more slowly than they arrive.

**Step 6: Mitigation**

- Scale consumers if partition capacity allows.
- Optimize the database query.
- Check partition assignment.
- Ensure retries and idempotency are handled correctly.

**Step 7: Recovery**

Verify that consumer lag is decreasing and messages are being processed successfully.

**Step 8: Postmortem**

Document the incident and add preventive actions such as query performance testing and consumer-lag alerting.

---

## 19. Important SRE Interview Questions and Answers

### Q1. What is SRE?

SRE is an engineering discipline that applies software engineering practices to operations and infrastructure.

Its goal is to improve application reliability, availability, scalability, and performance through automation, monitoring, and continuous improvement.

### Q2. What is the difference between SLA, SLO, and SLI?

SLI is the actual reliability measurement.

SLO is the target for that measurement.

SLA is the formal agreement with the customer that defines service commitments and possible consequences if those commitments are not met.

### Q3. What is an error budget?

An error budget is the amount of unreliability allowed under a particular SLO.

For example, a 99.9% availability SLO allows 0.1% unavailability during the measurement window.

Engineering teams use the error budget to balance feature delivery and reliability improvements.

### Q4. What happens when the error budget is exhausted?

The engineering team reviews the reliability situation and may restrict risky deployments.

The priority shifts toward fixing reliability issues, reducing recurring incidents, and improving system stability.

### Q5. What is the difference between availability and reliability?

Availability measures whether a service is accessible.

Reliability measures whether it performs its intended function correctly and consistently.

An application can be available but unreliable if it returns incorrect results or processes requests incorrectly.

### Q6. What is MTTR?

MTTR commonly means Mean Time to Repair or Mean Time to Restore.

It measures the average time taken to restore service after an incident.

A lower MTTR generally indicates faster incident recovery.

### Q7. What is MTBF?

MTBF means Mean Time Between Failures.

It measures the average operating time between failures of a repairable system.

A higher MTBF generally indicates fewer frequent failures.

### Q8. How do you reduce MTTR?

I would improve monitoring and alerting, maintain centralized logs, use distributed tracing, automate rollback and recovery, create incident runbooks, and establish clear escalation policies.

### Q9. What is incident severity?

Incident severity represents the impact of a production issue on users, business operations, and services.

For example, a complete production outage may be classified as SEV-1, while a minor UI defect may be SEV-4.

### Q10. What is on-call engineering?

On-call engineering assigns engineers responsibility for responding to production incidents during scheduled periods.

They acknowledge alerts, investigate failures, coordinate recovery, and escalate issues when required.

### Q11. What is alert fatigue?

Alert fatigue occurs when engineers receive too many irrelevant or repetitive alerts.

It reduces the effectiveness of monitoring because important alerts can be ignored among unnecessary notifications.

### Q12. How do you reduce alert fatigue?

I would configure actionable alerts, use meaningful thresholds, group duplicate notifications, separate warning and critical alerts, and monitor user-impacting symptoms instead of every minor infrastructure fluctuation.

### Q13. What is an escalation policy?

An escalation policy defines how an incident is transferred to additional engineers or management when it is not acknowledged or resolved within the expected time.

For example, an alert may first go to the primary on-call engineer, then the secondary engineer, and finally the technical lead.

### Q14. What is Root Cause Analysis?

RCA is a structured investigation to identify the underlying cause of an incident.

It involves collecting evidence, building an incident timeline, investigating contributing factors, and defining corrective and preventive actions.

### Q15. What is a blameless postmortem?

A blameless postmortem is a review of an incident that focuses on improving systems and processes instead of blaming individuals.

It encourages transparency, learning, and long-term reliability improvements.

### Q16. How do you handle a production outage?

My approach is:

1. Understand the business impact.
2. Assign incident severity.
3. Acknowledge and communicate the incident.
4. Check dashboards, logs, and traces.
5. Identify the affected service or dependency.
6. Apply mitigation or rollback.
7. Verify service recovery.
8. Perform RCA.
9. Track preventive actions.

The immediate priority is restoring service safely, followed by understanding and preventing recurrence.

### Q17. How do you improve availability in a microservices application?

I would use multiple application instances, load balancing, health checks, auto-healing, database failover, multi-AZ deployments, timeouts, circuit breakers, retries with backoff, and proper monitoring.

### Q18. What is the relationship between SRE and DevOps?

DevOps is a broader culture and set of practices that improve collaboration between development and operations.

SRE is one engineering approach to implementing reliability-focused operations through automation, measurement, and defined reliability objectives.

Both aim to deliver software reliably and efficiently.

---

## 20. Quick Revision Cheat Sheet

| Term | Meaning |
|---|---|
| SRE | Site Reliability Engineering |
| SLA | Contractual service commitment |
| SLO | Service reliability target |
| SLI | Actual reliability measurement |
| Error Budget | Allowed unreliability under an SLO |
| Availability | Percentage of time or eligible requests the service is available |
| Reliability | Ability to perform correctly and consistently |
| MTTR | Mean Time to Repair/Restore |
| MTBF | Mean Time Between Failures |
| Incident Severity | Degree of business and technical impact |
| On-Call | Scheduled production incident responsibility |
| Alert Fatigue | Too many noisy or non-actionable alerts |
| Alert Threshold | Condition that triggers an alert |
| Escalation Policy | Rules for notifying additional responders |
| RCA | Root Cause Analysis |
| Blameless Postmortem | Incident review focused on learning and improvement |
| Runbook | Documented operational recovery procedure |
| Incident Commander | Person coordinating a major incident |
| Error Rate | Percentage of failed eligible requests |
| Recovery | Restoring service after failure |

### Important Formulas

**Availability**

\[
Availability =
\frac{Uptime}{Uptime+Downtime}\times100
\]

**Error Budget**

\[
Error\ Budget = 100\%-SLO
\]

**MTTR**

\[
MTTR =
\frac{Total\ Restoration\ Time}{Number\ of\ Incidents}
\]

**MTBF**

\[
MTBF =
\frac{Total\ Operating\ Time}{Number\ of\ Failures}
\]

**Steady-State Availability Estimate**

\[
Availability =
\frac{MTBF}{MTBF+MTTR}\times100
\]

---

## 21. SDE-2 Interview Preparation Checklist

You should be able to explain the following confidently:

- [ ] What is SRE and why is it required?
- [ ] SLA vs SLO vs SLI.
- [ ] How to calculate availability.
- [ ] How to calculate error budget.
- [ ] How error budgets influence release decisions.
- [ ] Availability vs reliability.
- [ ] MTTR vs MTBF.
- [ ] How to improve MTTR.
- [ ] High availability architecture.
- [ ] Incident severity and prioritization.
- [ ] On-call responsibilities.
- [ ] Alert fatigue and how to prevent it.
- [ ] Static vs dynamic alert thresholds.
- [ ] Escalation policies.
- [ ] Incident response lifecycle.
- [ ] Root Cause Analysis.
- [ ] Five Whys technique.
- [ ] Corrective vs preventive actions.
- [ ] Blameless postmortems.
- [ ] SRE practices in Spring Boot microservices.
- [ ] Production troubleshooting using Prometheus, Grafana, logs, and Jaeger.

**Practical implementation goal:** Deploy a Spring Boot microservices application with Prometheus and Grafana. Define an availability SLO, configure error-budget tracking, create latency and error-rate alerts, simulate a service failure, perform incident recovery, and write a blameless postmortem with corrective actions.

