# 10.1 Microservices Fundamentals

## 1. Monolith vs Microservices

### Monolithic Architecture

A monolithic application is an application in which multiple business functionalities are developed, deployed, and executed as a single unit.

For example, an enterprise telecom governance application may contain:

- User management.
- Compliance management.
- Asset management.
- Audit management.
- Reporting.
- Notification management.

In a traditional monolith, all these modules are packaged and deployed together.

**Architecture:**

```text
              Client / Browser
                     |
                     v
              Load Balancer
                     |
                     v
          Monolithic Spring Boot App
          +-------------------------+
          | User Management         |
          | Compliance Management   |
          | Asset Management        |
          | Audit Management        |
          | Reporting               |
          | Notification            |
          +-------------------------+
                     |
                     v
               Single Database
```

### Advantages of Monolithic Architecture

1. Simple initial development.
2. Easier local debugging.
3. Straightforward deployment.
4. Simple method calls between modules.
5. Easier transaction management within one database.
6. Lower infrastructure complexity for small applications.

### Disadvantages of Monolithic Architecture

1. **Tight coupling:** Changes in one module can affect other modules.
2. **Scaling limitations:** The entire application may need to scale even when only one module has high traffic.
3. **Deployment dependency:** A small change requires redeploying the complete application.
4. **Technology limitations:** Different modules are generally tied to the same technology stack.
5. **Large codebase:** Build, testing, and maintenance become increasingly difficult.
6. **Failure impact:** A resource-intensive or faulty module can affect the entire application.
7. **Team dependency:** Multiple teams working on the same codebase can create coordination problems.

### Microservices Architecture

Microservices architecture divides an application into small, independently deployable services. Each service owns a specific business capability and communicates with other services through well-defined interfaces.

For example:

- User Service.
- Compliance Service.
- Asset Service.
- Audit Service.
- Notification Service.
- Reporting Service.

**Architecture:**

```text
                  Client / Browser
                         |
                         v
                     API Gateway
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      User Service  Compliance      Asset Service
          |          Service            |
          v              v              v
      User DB       Compliance DB     Asset DB

                         |
             +-----------+-----------+
             |                       |
             v                       v
        Audit Service          Notification Service
             |                       |
             v                       v
          Audit DB              Notification DB
```

Each service can be developed, deployed, monitored, and scaled independently.

### Advantages of Microservices

1. Independent deployment.
2. Independent scaling.
3. Better business capability separation.
4. Technology flexibility.
5. Improved fault isolation when resilience is designed correctly.
6. Independent team ownership.
7. Smaller codebases per service.
8. Easier continuous delivery for independently managed services.

### Disadvantages of Microservices

1. Distributed system complexity.
2. Network communication failures.
3. Distributed transaction challenges.
4. Data consistency challenges.
5. More complicated debugging and monitoring.
6. Increased infrastructure and operational costs.
7. Service discovery and configuration management.
8. Version compatibility between services.
9. More complex integration and testing.

### Monolith vs Microservices

| Area | Monolith | Microservices |
|---|---|---|
| Deployment | Entire application | Individual services |
| Scaling | Usually application-wide | Per service |
| Database | Often shared | Database ownership per service |
| Communication | Usually in-process | Network-based |
| Technology | Often one main stack | Can vary by service |
| Development | Shared codebase | Multiple service codebases |
| Testing | Easier local integration | More distributed testing |
| Failure isolation | Often limited | Can be improved through isolation |
| Complexity | Lower initially | Higher operational complexity |
| Team ownership | Shared application ownership | Service-level ownership |
| Transactions | Easier within one database | Distributed transaction challenges |
| Best suited for | Small to medium applications | Complex domains and independently evolving systems |

**Important interview point:**

Microservices are not automatically better than monoliths. A well-designed monolith is often better than poorly designed microservices.

Choose microservices when independent deployment, scaling, team ownership, or business-domain boundaries justify the additional complexity.

---

## 2. Modular Monolith

A modular monolith is a single deployable application internally divided into well-defined business modules.

Unlike a traditional monolith, modules have explicit responsibilities and controlled dependencies.

**Architecture:**

```text
             Modular Monolithic Application
             +-----------------------------+
             |                             |
             |  User Module                 |
             |  +-----------------------+  |
             |  | User Controller       |  |
             |  | User Service          |  |
             |  | User Repository       |  |
             |  +-----------------------+  |
             |                             |
             |  Compliance Module          |
             |  +-----------------------+  |
             |  | Compliance Controller |  |
             |  | Compliance Service    |  |
             |  | Compliance Repository |  |
             |  +-----------------------+  |
             |                             |
             |  Asset Module               |
             |  Audit Module               |
             |  Notification Module        |
             +-----------------------------+
                          |
                          v
                     Database
```

### Key Characteristics

- Single deployable artifact.
- Clear module boundaries.
- Modules own their business logic.
- Dependencies between modules are controlled.
- Modules communicate through interfaces or application services.
- Can use one physical database while maintaining logical data ownership.

### Example: Spring Boot Modular Monolith

```text
src/main/java/com/example/app/
    user/
        UserController.java
        UserService.java
        UserRepository.java
        User.java

    compliance/
        ComplianceController.java
        ComplianceService.java
        ComplianceRepository.java
        Compliance.java

    asset/
        AssetController.java
        AssetService.java
        AssetRepository.java
        Asset.java

    audit/
        AuditService.java
        AuditRepository.java
```

Each module should expose only the interfaces required by other modules.

Avoid allowing every module to directly access another module's repositories or internal entities.

### Benefits

1. Simpler deployment than microservices.
2. Clearer structure than an unstructured monolith.
3. Easier local development and debugging.
4. Lower infrastructure costs.
5. Easier transaction management.
6. Potentially easier future extraction into microservices.

### Modular Monolith vs Traditional Monolith vs Microservices

| Feature | Traditional Monolith | Modular Monolith | Microservices |
|---|---|---|---|
| Deployment | Single | Single | Multiple |
| Internal boundaries | Often weak | Strong | Strong |
| Database | Usually shared | Often shared | Independently owned |
| Network communication | No internal network calls | No internal network calls | Usually required |
| Operational complexity | Low initially | Low to moderate | High |
| Independent scaling | No | No | Yes |
| Independent deployment | No | No | Yes |

**Interview point:** A modular monolith is often a good starting architecture. It helps establish business boundaries before introducing distributed system complexity.

---

## 3. Microservices Principles

Microservices architecture follows several important principles.

### 3.1 Single Business Responsibility

Each service should own a clearly defined business capability.

Example:

- User Service manages users.
- Asset Service manages enterprise assets.
- Compliance Service manages compliance controls.
- Notification Service sends notifications.

Avoid creating services based only on technical layers.

Bad decomposition:

```text
Controller Service
Repository Service
Database Service
```

Better decomposition:

```text
User Service
Asset Service
Compliance Service
```

### 3.2 High Cohesion

Related business functionality should stay together inside the same service.

For example, the Compliance Service may contain:

- Compliance control management.
- Control assessment.
- Compliance status.
- Compliance evidence.
- Compliance validation.

These functionalities belong together because they support the same business capability.

### 3.3 Loose Coupling

Services should minimize dependencies on other services' internal implementation details.

For example:

The Asset Service should not directly access the Compliance Service's database.

Instead, it should communicate through an API or messaging system.

### 3.4 Independent Deployment

Each service should be deployable without requiring the deployment of unrelated services.

Example:

If a bug is fixed in Notification Service, the deployment should not require redeploying Asset Service or User Service.

### 3.5 Independent Scalability

Services should scale according to their own resource requirements.

Example:

If Reporting Service receives heavy traffic, increase its instances without increasing User Service instances unnecessarily.

### 3.6 Decentralized Data Management

Each service owns its business data and controls modifications to it.

Other services should access that data through an API, event, or an explicitly designed data-sharing mechanism.

### 3.7 Resilience

A failure in one service should not automatically bring down the complete application.

Common techniques:

- Timeouts.
- Retries with backoff.
- Circuit breakers.
- Bulkheads.
- Fallbacks.
- Asynchronous communication.
- Graceful degradation.

### 3.8 Observability

Every service should provide enough information to understand its behavior.

Important capabilities:

- Centralized logging.
- Metrics.
- Distributed tracing.
- Health checks.
- Alerting.
- Correlation IDs.

### 3.9 Automation

Microservices depend on automated processes for:

- Build.
- Testing.
- Deployment.
- Infrastructure provisioning.
- Security scanning.
- Monitoring.

### 3.10 Evolutionary Architecture

Services should evolve independently as business requirements change.

Avoid creating unnecessary dependencies that make independent evolution difficult.

---

## 4. Service Boundaries

A service boundary defines the responsibilities and ownership of a microservice.

It determines:

- What functionality belongs to the service.
- What data the service owns.
- Which business rules it enforces.
- Which APIs or events it exposes.
- What responsibilities belong to other services.

### Example

Consider an enterprise governance platform.

| Service | Responsibility |
|---|---|
| User Service | User profiles, roles, account management |
| Asset Service | Asset registration and lifecycle |
| Compliance Service | Controls, assessments, compliance status |
| Audit Service | Audit history and audit records |
| Notification Service | Email and application notifications |
| Reporting Service | Aggregated reports and analytics |

### Good Service Boundary

A good service boundary has:

1. High business cohesion.
2. Low coupling with other services.
3. Clear data ownership.
4. Independent business rules.
5. A well-defined API or event contract.
6. Independent deployment potential.

### Bad Service Boundary

Suppose an application creates separate services for:

- User Controller.
- User Repository.
- User Validation.
- User Database Operations.

This is a technical decomposition, not a business decomposition.

These components are tightly related and usually belong inside the same User Service.

### Important Point

Do not create a microservice for every entity, table, or Java class.

A service should represent a meaningful business capability, not simply a technical component.

---

## 5. Bounded Contexts

Bounded Context is a Domain-Driven Design (DDD) concept.

It defines an explicit boundary within which a particular domain model, terminology, and business rules have a consistent meaning.

The same business term can have different meanings in different business contexts.

### Example: Customer

Consider an enterprise telecom application.

The term `Customer` may have different meanings:

- In Billing, Customer represents the account responsible for payments.
- In Support, Customer represents the person or organization raising support tickets.
- In Sales, Customer represents a sales opportunity or business relationship.

Although all three contexts use the term Customer, their business rules and data requirements are different.

Trying to create one universal Customer model for all these contexts can result in unnecessary coupling.

### Bounded Context Architecture

```text
             Enterprise Application
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Billing     Support      Sales
       Context     Context      Context
          |           |           |
          v           v           v
     Billing      Support       Sales
     Customer     Customer      Customer
       Model        Model        Model
```

Each bounded context owns its own domain model.

### Bounded Context vs Microservice

| Bounded Context | Microservice |
|---|---|
| DDD domain concept | Architectural and deployment concept |
| Defines domain model boundaries | Defines independently managed service boundaries |
| Focuses on business meaning | Focuses on implementation and deployment |
| Can contain multiple modules or services | Often implements one or more cohesive domain capabilities |

A bounded context is not automatically a microservice.

A bounded context can be implemented as:

- A module inside a monolith.
- A module inside a modular monolith.
- One microservice.
- Multiple collaborating microservices.

**Interview point:** Bounded contexts help identify potential service boundaries, but deployment boundaries should also consider operational requirements, data ownership, team ownership, and scalability.

---

## 6. Domain-Driven Design (DDD)

Domain-Driven Design is an approach to software development that focuses on understanding and modeling the business domain.

The goal is to build software around real business concepts and rules rather than simply organizing code around technical components.

### Important DDD Concepts

#### 6.1 Domain

The business problem area that the application solves.

Example:

For a telecom governance platform, the domain may include:

- Network asset management.
- Compliance monitoring.
- Governance controls.
- Audit management.
- Risk assessment.

#### 6.2 Subdomain

A smaller business area within the overall domain.

Example:

```text
Telecom Governance Domain
    |
    +-- Asset Management
    |
    +-- Compliance Management
    |
    +-- Audit Management
    |
    +-- Risk Management
```

Common subdomain classifications:

| Type | Meaning | Example |
|---|---|---|
| Core | Main business differentiator | Compliance risk analysis |
| Supporting | Supports the core business | Audit management |
| Generic | Common functionality | Authentication |

#### 6.3 Ubiquitous Language

A shared language used by developers, architects, testers, and business stakeholders.

For example, if the business uses terms such as:

- Compliance Control.
- Assessment.
- Evidence.
- Control Owner.
- Risk Status.

The code should use meaningful names that reflect those business concepts.

```java
public class ComplianceControl {

    private Long id;

    private String controlName;

    private String controlOwner;

    private String complianceStatus;
}
```

This improves communication and reduces misunderstanding between technical and business teams.

#### 6.4 Entity

An entity is an object that has a unique identity and can change over time.

Example:

A Compliance Control may have a unique ID.

```java
public class ComplianceControl {

    private Long id;

    private String name;

    private String status;
}
```

Even if its name or status changes, it remains the same entity because its identity remains unchanged.

#### 6.5 Value Object

A value object is defined by its attributes rather than by a unique identity.

Examples:

- Address.
- Money.
- DateRange.
- Percentage.

Value objects are generally immutable.

```java
public record Money(
    BigDecimal amount,
    String currency
) {}
```

Two Money objects with the same amount and currency are considered equal based on their values.

#### 6.6 Aggregate

An aggregate is a group of related domain objects treated as a consistency boundary.

One entity acts as the Aggregate Root.

External code should interact with the aggregate through its root instead of modifying internal objects directly.

Example:

```text
ComplianceAssessment (Aggregate Root)
    |
    +-- AssessmentEvidence
    |
    +-- AssessmentComment
    |
    +-- AssessmentResult
```

The ComplianceAssessment root controls important business rules for its associated objects.

#### 6.7 Repository

A repository provides an abstraction for retrieving and persisting domain objects.

```java
public interface ComplianceControlRepository {

    Optional<ComplianceControl> findById(Long id);

    void save(ComplianceControl control);
}
```

The application can use the repository without depending directly on database implementation details.

#### 6.8 Domain Service

A domain service contains business logic that does not naturally belong to a single entity or value object.

Example:

A compliance scoring calculation involving multiple domain objects.

```java
public class ComplianceScoringService {

    public BigDecimal calculateScore(
            int passedControls,
            int totalControls) {

        if (totalControls <= 0) {
            throw new IllegalArgumentException(
                "Total controls must be positive"
            );
        }

        return BigDecimal.valueOf(passedControls)
                .multiply(BigDecimal.valueOf(100))
                .divide(
                    BigDecimal.valueOf(totalControls),
                    2,
                    RoundingMode.HALF_UP
                );
    }
}
```

#### 6.9 Domain Events

A domain event represents something meaningful that happened in the business domain.

Examples:

- AssetRegistered.
- ComplianceAssessmentCompleted.
- ControlStatusChanged.
- AuditCreated.

Example event:

```java
public record ComplianceAssessmentCompleted(
    Long assessmentId,
    Long controlId,
    String status
) {}
```

Other services can react to this event without tightly coupling themselves to the service that generated it.

### DDD Building Blocks Summary

| Concept | Meaning | Example |
|---|---|---|
| Domain | Overall business area | Telecom governance |
| Subdomain | Smaller business area | Compliance |
| Bounded Context | Boundary of a consistent model | Compliance Context |
| Entity | Object with identity | ComplianceControl |
| Value Object | Object defined by values | Money |
| Aggregate | Consistency boundary | ComplianceAssessment |
| Aggregate Root | Entry point to aggregate | ComplianceAssessment |
| Repository | Persistence abstraction | ComplianceControlRepository |
| Domain Service | Business logic across objects | ComplianceScoringService |
| Domain Event | Business occurrence | AssessmentCompleted |

**Important:** DDD is not mandatory for every microservice. Use its concepts where business complexity justifies them.

---

## 7. Database Per Service

Database per Service is a microservices principle where each service owns and controls its own persistent data.

Example:

```text
          User Service
               |
               v
            User DB

       Compliance Service
               |
               v
         Compliance DB

          Asset Service
               |
               v
           Asset DB

          Audit Service
               |
               v
           Audit DB
```

Each service is responsible for its own database schema and data modifications.

### Why Database Per Service?

Suppose Compliance Service and Asset Service share the same database tables.

The Asset Service directly updates a Compliance table.

This creates tight coupling because:

- Asset Service depends on the Compliance database schema.
- Database changes can break multiple services.
- Independent deployment becomes harder.
- Business rules can be bypassed.
- Database permissions become difficult to manage.

With database ownership:

- Compliance Service owns compliance data.
- Asset Service owns asset data.
- Other services communicate through APIs or events.

### Important Clarification

Database per service does not necessarily mean a separate database server for every service.

It can mean:

- Separate database instances.
- Separate databases on the same server.
- Separate schemas with enforced access boundaries.

The essential rule is independent data ownership and no uncontrolled direct access to another service's data.

### How Do Services Share Data?

#### Approach 1: Synchronous API

Asset Service requests information from Compliance Service.

```text
Asset Service
     |
     | GET /api/compliance/controls/101
     v
Compliance Service
     |
     v
Compliance DB
```

Advantages:

- Retrieves current data from the owning service.
- Simple request-response model.

Disadvantages:

- Network dependency.
- Increased latency.
- Service availability dependency.

#### Approach 2: Asynchronous Events

Compliance Service publishes an event when compliance status changes.

Asset Service consumes the event and maintains a local representation of the required data.

```text
Compliance Service
       |
       v
   Compliance DB
       |
       v
   Kafka Event
       |
       v
   Asset Service
       |
       v
     Asset DB
```

Advantages:

- Reduced runtime dependency.
- Better scalability for asynchronous workflows.
- Services can process events independently.

Disadvantages:

- Eventual consistency.
- Duplicate event handling.
- Event ordering considerations.
- More complex debugging.

### Database Per Service Challenges

1. Distributed transactions.
2. Data duplication.
3. Eventual consistency.
4. Cross-service joins.
5. Data synchronization.
6. Distributed reporting.

### How to Handle Cross-Service Queries?

Suppose a report requires:

- Asset details from Asset Service.
- Compliance status from Compliance Service.
- Audit history from Audit Service.

Avoid directly joining tables across service-owned databases.

Instead, consider:

- API composition.
- CQRS read models.
- Materialized views.
- Event-driven data replication.
- Dedicated reporting or analytics pipelines.

### Distributed Transactions

A normal database transaction cannot automatically provide atomicity across multiple independent service databases.

Common approaches include:

- Saga pattern.
- Transactional Outbox.
- Event-driven workflows.
- Compensating transactions.

These patterns are covered in detail in distributed systems and transaction management.

---

## 8. Independent Deployment

Independent deployment means a service can be released without requiring unrelated services to be redeployed.

Example:

Suppose Notification Service has a new email template feature.

Only Notification Service should need deployment if its API and event contracts remain compatible.

```text
Before:
    User Service       v1
    Asset Service      v1
    Notification       v1
    Compliance         v1

After Notification deployment:
    User Service       v1
    Asset Service      v1
    Notification       v2
    Compliance         v1
```

### Requirements for Independent Deployment

#### 8.1 Loose Coupling

Services should not depend on the internal code or database structure of other services.

#### 8.2 API Compatibility

Changes to API contracts should not unexpectedly break existing consumers.

#### 8.3 Backward-Compatible Events

Event consumers should be able to handle supported event versions.

#### 8.4 Automated Testing

Each service should have its own:

- Unit tests.
- Integration tests.
- Contract tests.
- Security checks.

#### 8.5 Independent CI/CD Pipeline

A service should have a pipeline that can build, test, and deploy that service independently.

#### 8.6 Configuration Management

External configuration should be managed separately from application code.

#### 8.7 Database Migration Management

Database migrations should be controlled and compatible with the deployed application versions.

### Example CI/CD Pipeline

```text
Developer Push
      |
      v
   Git Commit
      |
      v
  Build Service
      |
      v
  Unit Testing
      |
      v
 Integration Tests
      |
      v
 Security Scanning
      |
      v
 Docker Image Build
      |
      v
 Container Registry
      |
      v
 Deploy Service
      |
      v
 Health Verification
      |
      v
 Production
```

### Important Deployment Practices

- Rolling deployment.
- Blue-green deployment.
- Canary deployment.
- Feature flags.
- Automated rollback.
- Health checks.
- Database migration compatibility.

**Interview point:** Independent deployment is not just about having separate Docker containers. It also requires stable contracts, controlled data ownership, automated pipelines, and minimal runtime dependencies.

---

## 9. Service Ownership

Service ownership means a team is responsible for the complete lifecycle of a service.

Responsibilities include:

- Requirement understanding.
- Architecture and design.
- Development.
- Testing.
- Deployment.
- Monitoring.
- Incident handling.
- Security.
- Performance.
- Maintenance.

### Example

| Team | Service | Ownership |
|---|---|---|
| Identity Team | User Service | Authentication and user management |
| Governance Team | Compliance Service | Controls and assessments |
| Asset Team | Asset Service | Asset lifecycle |
| Platform Team | Notification Service | Email and notification infrastructure |

### You Build It, You Run It

This principle means the team that builds a service also takes responsibility for operating and maintaining it.

It encourages teams to consider production requirements during development.

For example, a team should not only implement an API but also ensure:

- The API has appropriate timeouts.
- Errors are logged.
- Metrics are exposed.
- Alerts are configured.
- Capacity is understood.
- Deployment and rollback are reliable.

### Service Ownership vs Code Ownership

| Code Ownership | Service Ownership |
|---|---|
| Responsible for source code | Responsible for the complete service lifecycle |
| Mainly development-focused | Development and operations |
| May end after deployment | Continues into production |
| Focuses on implementation | Focuses on business and operational outcomes |

### Benefits

1. Clear accountability.
2. Faster decision-making.
3. Better understanding of business functionality.
4. Improved production support.
5. Reduced cross-team dependencies.
6. Better alignment between development and operations.

---

## 10. Service Decomposition

Service decomposition is the process of dividing a large application into independently manageable services.

It is one of the most important architectural decisions in microservices.

A poor decomposition creates a distributed monolith: multiple deployed services that remain tightly coupled.

### Common Service Decomposition Approaches

#### 10.1 Decomposition by Business Capability

Divide the application based on business functions.

Example:

```text
Enterprise Governance
       |
       +-- User Management
       |
       +-- Asset Management
       |
       +-- Compliance Management
       |
       +-- Audit Management
       |
       +-- Notification Management
```

This is one of the common approaches to identifying service candidates.

#### 10.2 Decomposition by Subdomain

Use Domain-Driven Design to identify core, supporting, and generic subdomains.

Example:

```text
Telecom Governance Domain
       |
       +-- Compliance Subdomain
       |
       +-- Asset Management Subdomain
       |
       +-- Audit Subdomain
```

Each subdomain can be analyzed to identify appropriate bounded contexts and potential services.

#### 10.3 Decomposition by Workflow

Sometimes a business process has multiple independent stages.

Example: Asset onboarding.

```text
Asset Registration
       |
       v
Asset Validation
       |
       v
Compliance Assessment
       |
       v
Audit Recording
       |
       v
Notification
```

Each stage may belong to a different service if it has an independent business responsibility and lifecycle.

Do not automatically create a service for every workflow step.

#### 10.4 Decomposition by Data Ownership

Identify which service should own a particular business data set.

Example:

| Data | Owning Service |
|---|---|
| User profile | User Service |
| Asset information | Asset Service |
| Compliance controls | Compliance Service |
| Audit records | Audit Service |

Data ownership is an important input when determining service boundaries.

### Step-by-Step Service Decomposition

**Step 1: Understand the business domain**

Talk to business stakeholders and understand the main business capabilities.

**Step 2: Identify subdomains**

Group related business processes and rules.

**Step 3: Identify bounded contexts**

Determine where business terminology and domain models have consistent meanings.

**Step 4: Identify service responsibilities**

Define what each potential service should own.

**Step 5: Define data ownership**

Identify the entities and data that each service controls.

**Step 6: Define communication contracts**

Determine which operations require synchronous APIs and which are suitable for asynchronous events.

**Step 7: Evaluate deployment independence**

Check whether services can evolve and deploy without coordinating every change.

**Step 8: Extract services incrementally**

Start with a meaningful boundary rather than splitting the entire application at once.

### Strangler Pattern

The Strangler Pattern is an approach to gradually migrating functionality from a monolith to microservices.

Instead of rewriting the entire application at once, move functionality incrementally.

```text
             Client
                |
                v
          API Gateway
                |
        +-------+-------+
        |               |
        v               v
   New Microservice   Legacy Monolith
        |               |
        v               v
   New Database     Legacy Database
```

Initially, most functionality may remain in the monolith.

Over time:

1. Identify a business capability.
2. Extract it into a new service.
3. Redirect relevant traffic.
4. Verify the new service.
5. Remove the old implementation when safe.
6. Repeat for other capabilities.

This reduces the risk of a large migration.

### Signs of Poor Decomposition

- Services frequently call each other for simple operations.
- A small business change requires deploying many services.
- Multiple services directly update the same database.
- Services cannot function without several synchronous dependencies.
- Business logic is duplicated inconsistently.
- Every service shares the same release schedule.

These are warning signs of a distributed monolith.

---

## 11. Practical Enterprise Architecture Example

Consider a Telecom Governance and Compliance platform.

### Business Requirements

The application supports:

- 400+ business users.
- Enterprise asset management.
- Compliance control tracking.
- Audit history.
- Operational notifications.
- Analytics and reporting.

A possible service architecture:

```text
                    Web Application
                           |
                           v
                       API Gateway
                           |
        +------------------+------------------+
        |                  |                  |
        v                  v                  v
   User Service      Asset Service     Compliance Service
        |                  |                  |
        v                  v                  v
      User DB            Asset DB         Compliance DB
                                               |
                                               v
                                         Kafka Events
                                               |
                       +-----------------------+----------------+
                       |                                        |
                       v                                        v
                 Audit Service                          Notification
                       |                                   Service
                       v                                        |
                     Audit DB                              Notification
                                                              Provider

                           |
                           v
                    Reporting Service
                           |
                           v
                     Reporting DB
```

### Example Workflow: Compliance Assessment

1. A user logs in through the application.
2. API Gateway routes the request to Compliance Service.
3. Compliance Service validates the request and business rules.
4. Compliance Service saves the assessment in its own database.
5. An assessment-completed event is published.
6. Audit Service consumes the event and records the audit activity.
7. Notification Service consumes the event and sends notifications.
8. Reporting Service updates its read model for analytics.

### Why This Architecture?

- Compliance Service owns compliance rules and data.
- Audit Service owns audit records.
- Notification Service owns notification delivery.
- Reporting Service owns its reporting read model.
- Kafka reduces direct runtime dependencies between event consumers.
- Each service can be deployed independently if contracts remain compatible.

### Production Considerations

A production implementation should also consider:

- Transactional Outbox to avoid losing events between database commits and event publication.
- Idempotent event consumers to handle duplicate messages.
- Retry and dead-letter handling.
- Distributed tracing using trace IDs.
- API authentication and authorization.
- Service-level metrics and alerts.
- Event schema compatibility.
- Data retention and audit requirements.

---

## 12. Important Interview Questions and Answers

### Q1. What is microservices architecture?

Microservices architecture is an approach where an application is divided into small, independently deployable services. Each service owns a specific business capability and communicates with other services through APIs or messaging systems.

### Q2. What is the difference between a monolith and microservices?

In a monolith, the application is developed and deployed as one unit. In microservices, business functionalities are divided into independently deployable services.

Microservices provide independent scaling and deployment, but introduce distributed system complexity.

### Q3. What is a modular monolith?

A modular monolith is a single deployable application that contains clearly separated business modules with controlled dependencies.

It provides better internal modularity without introducing the operational complexity of distributed services.

### Q4. What are the main principles of microservices?

The main principles are:

- Single business responsibility.
- High cohesion.
- Loose coupling.
- Independent deployment.
- Independent scalability.
- Decentralized data ownership.
- Fault isolation.
- Observability.
- Automation.

### Q5. What is a bounded context?

A bounded context is an explicit boundary within which a domain model and business terminology have a consistent meaning.

For example, Customer may have different meanings in Billing, Sales, and Support contexts.

### Q6. What is Domain-Driven Design?

DDD is a software design approach that focuses on understanding business domains and modeling software around business concepts and rules.

Important concepts include entities, value objects, aggregates, repositories, domain services, domain events, and bounded contexts.

### Q7. What is the difference between a bounded context and a microservice?

A bounded context is a domain modeling boundary. A microservice is an independently deployable architectural unit.

A bounded context may map to one microservice, multiple services, or modules inside a monolith.

### Q8. Why does every microservice need its own database?

Database ownership prevents services from depending directly on each other's internal data structures.

It improves service independence, protects business rules, and allows schema evolution without uncontrolled cross-service dependencies.

### Q9. Does database per service mean a separate database server for every service?

No. Services can use separate databases or schemas on the same database server, provided ownership and access boundaries are enforced.

The important principle is that one service should not directly manipulate another service's data.

### Q10. How do microservices communicate?

Two common approaches are:

**Synchronous communication:**
- REST.
- gRPC.

**Asynchronous communication:**
- Kafka.
- RabbitMQ.
- Other message brokers.

Synchronous communication is useful when an immediate response is required. Asynchronous communication is useful for event-driven workflows and reducing runtime dependencies.

### Q11. What is service decomposition?

Service decomposition is the process of dividing an application into services based on business capabilities, subdomains, workflows, and data ownership.

The goal is to create services with clear responsibilities and minimal coupling.

### Q12. What is a distributed monolith?

A distributed monolith is an architecture where an application is divided into multiple services, but those services remain tightly coupled.

For example, a small change requires coordinated deployment of five services.

It has the operational complexity of microservices without gaining their independence.

### Q13. How do you identify the correct microservice boundaries?

I start by understanding the business domain and identifying business capabilities and subdomains.

Then I identify bounded contexts, business rules, data ownership, communication requirements, and deployment needs.

I avoid splitting services based only on database tables or technical layers.

### Q14. Can microservices share a database?

Technically, they can, but sharing tables and allowing multiple services to update the same data creates tight coupling.

A better approach is independent data ownership, with other services accessing the required information through APIs, events, or dedicated read models.

### Q15. What is independent deployment?

Independent deployment means a service can be built, tested, and released without requiring unrelated services to be redeployed.

It requires compatible contracts, controlled dependencies, automated CI/CD, and safe database migrations.

### Q16. What is service ownership?

Service ownership means a team is responsible for the service throughout its lifecycle, including development, deployment, monitoring, security, performance, and production support.

### Q17. Should every business module become a microservice?

No. Creating too many small services increases network communication, deployment complexity, monitoring overhead, and operational costs.

A service should represent a cohesive business capability with a meaningful boundary.

### Q18. When would you choose a modular monolith instead of microservices?

I would choose a modular monolith when the application has limited scale or team complexity, business boundaries are still evolving, or independent deployment is not yet necessary.

It provides clear module boundaries without introducing distributed system complexity.

### Q19. What is the Strangler Pattern?

The Strangler Pattern is a gradual migration approach where functionality is incrementally extracted from a legacy monolith into new services.

It avoids the risk of rewriting and replacing the complete application at once.

### Q20. What is the biggest challenge in microservices?

One major challenge is managing distributed system complexity.

Services communicate over networks, maintain independent data, and can fail independently. This creates challenges around consistency, transactions, observability, latency, and fault handling.

---

## 13. Quick Revision Cheat Sheet

| Topic | One-line Explanation |
|---|---|
| Monolith | Entire application deployed as one unit |
| Modular Monolith | Single deployment with well-separated modules |
| Microservices | Independently deployable business services |
| High Cohesion | Related functionality stays together |
| Loose Coupling | Services minimize dependencies |
| Service Boundary | Defines service responsibility and ownership |
| Bounded Context | Boundary of a consistent domain model |
| DDD | Software design centered on business domains |
| Entity | Domain object with unique identity |
| Value Object | Object defined by its values |
| Aggregate | Domain consistency boundary |
| Aggregate Root | Main entry point to an aggregate |
| Domain Event | Something meaningful that happened in the business |
| Database per Service | Each service owns its persistent data |
| Independent Deployment | Service can be released separately |
| Service Ownership | Team owns the service lifecycle |
| Service Decomposition | Dividing a system into cohesive services |
| Distributed Monolith | Multiple services that remain tightly coupled |
| Strangler Pattern | Gradually extracting functionality from a monolith |

### Important Design Rules

1. Decompose by business capability, not technical layers.
2. Identify bounded contexts before defining service boundaries.
3. Avoid creating a service for every entity or database table.
4. Each service should own its data.
5. Avoid direct database access across services.
6. Use synchronous APIs when an immediate response is required.
7. Use asynchronous events for suitable event-driven workflows.
8. Design APIs and events for backward compatibility.
9. Build observability into every service.
10. Prefer a modular monolith when microservices complexity is not justified.

---

## 14. SDE-2 Interview Preparation Checklist

- [ ] Explain monolith vs microservices with an architecture diagram.
- [ ] Explain why modular monolith is useful.
- [ ] Explain high cohesion and loose coupling with examples.
- [ ] Identify business-based service boundaries.
- [ ] Explain bounded contexts using a real business example.
- [ ] Explain DDD entities, value objects, aggregates, and domain events.
- [ ] Explain database per service and data ownership.
- [ ] Explain how services share data without direct database access.
- [ ] Explain synchronous vs asynchronous communication.
- [ ] Explain independent deployment requirements.
- [ ] Explain service ownership and You Build It, You Run It.
- [ ] Explain service decomposition approaches.
- [ ] Explain distributed monolith anti-patterns.
- [ ] Explain gradual migration using the Strangler Pattern.
- [ ] Design a small microservices architecture for an enterprise application.

**SDE-2 expectation:** Do not just define microservices. Be prepared to explain why you selected a service boundary, who owns the data, how services communicate, what happens when a dependency fails, and how the service can be deployed independently.

# 10.2 Service Communication

## 1. Introduction to Service Communication

In a microservices architecture, different services need to communicate to complete business workflows.

For example, consider an enterprise governance application containing:

- User Service.
- Asset Service.
- Compliance Service.
- Audit Service.
- Notification Service.

When a user registers an asset, multiple services may need to participate.

Example workflow:

1. User Service authenticates the user.
2. Asset Service registers the asset.
3. Compliance Service checks applicable compliance controls.
4. Audit Service records the activity.
5. Notification Service sends a notification.

Services communicate mainly through two approaches:

1. Synchronous communication.
2. Asynchronous communication.

```text
                 Microservices Communication
                           |
               +-----------+-----------+
               |                       |
               v                       v
          Synchronous              Asynchronous
               |                       |
          REST / gRPC              Message Broker
               |                       |
          Request/Response          Events / Messages
```

---

## 2. Synchronous Communication

Synchronous communication means one service sends a request to another service and waits for its response before continuing the operation.

It generally follows a request-response model.

### Example

Suppose Asset Service needs compliance information before registering an asset.

```text
        Asset Service
              |
              | HTTP Request
              v
        Compliance Service
              |
              | Database Query
              v
        Compliance DB
              |
              | HTTP Response
              v
        Asset Service
```

### Example REST Request

```http
GET /api/compliance/controls/101
Host: compliance-service
```

Response:

```json
{
  "controlId": 101,
  "status": "COMPLIANT",
  "riskLevel": "LOW"
}
```

Asset Service waits for this response before proceeding.

### Advantages

1. Simple request-response programming model.
2. Immediate response is available.
3. Easy to understand and debug for straightforward workflows.
4. Suitable when the caller needs the result immediately.
5. Supports request-level validation and error handling.

### Disadvantages

1. Network latency increases response time.
2. Caller depends on the availability of the downstream service.
3. Timeouts can cause request failures.
4. Multiple synchronous calls can create cascading failures.
5. Tight runtime coupling between services.

### Example: Cascading Failure

Consider this dependency chain:

```text
API Gateway
     |
     v
Asset Service
     |
     v
Compliance Service
     |
     v
Audit Service
```

If Audit Service becomes slow, Compliance Service may become slow, which affects Asset Service and ultimately the client request.

This is called a cascading failure.

### How to Handle Synchronous Communication Failures?

Use:

- Connection timeouts.
- Read timeouts.
- Circuit breakers.
- Limited retries.
- Exponential backoff.
- Bulkheads.
- Fallback responses.
- Distributed tracing.

**Important:** Never retry every failure blindly. Retrying a non-idempotent operation can create duplicate business transactions.

---

## 3. Asynchronous Communication

Asynchronous communication means a service sends a message or event without waiting for the consumer to complete its processing.

A message broker commonly acts as an intermediary.

### Example

Suppose Compliance Service completes an assessment.

It publishes an event to Kafka. Audit Service and Notification Service consume the event independently.

```text
             Compliance Service
                     |
                     v
                Compliance DB
                     |
                     v
                 Kafka Topic
                  /       \
                 /         \
                v           v
         Audit Service   Notification
                |          Service
                v             |
             Audit DB         v
                         Email Provider
```

Compliance Service does not need to wait for Audit Service or Notification Service to finish processing.

### Example Event

```json
{
  "eventId": "evt-1001",
  "eventType": "COMPLIANCE_ASSESSMENT_COMPLETED",
  "assessmentId": 501,
  "controlId": 101,
  "status": "COMPLIANT"
}
```

### Advantages

1. Reduces direct runtime dependencies.
2. Supports independent processing.
3. Improves scalability.
4. Supports event-driven architectures.
5. Helps absorb temporary traffic spikes through queues.
6. Allows multiple consumers to react to the same event.

### Disadvantages

1. Eventual consistency.
2. More complex debugging.
3. Duplicate message handling.
4. Message ordering challenges.
5. Dead-letter queue management.
6. Consumer lag and broker availability concerns.

### Important Concepts

**Producer:** Service that publishes messages.

**Consumer:** Service that receives and processes messages.

**Topic:** Logical channel where messages are published.

**Queue:** A message-holding mechanism where messages are generally consumed by competing consumers.

**Consumer Group:** A group of consumers that share the processing of partitions in a Kafka topic.

**Event:** A record of something that already happened.

Example: `AssetRegistered`.

**Command:** A request asking another component to perform an action.

Example: `GenerateComplianceReport`.

### Synchronous vs Asynchronous Communication

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Communication | Request-response | Message/event-based |
| Waiting | Caller waits | Caller usually does not wait for processing |
| Coupling | Runtime dependency | Reduced runtime dependency |
| Response | Usually immediate | Usually processed later |
| Latency | Depends on downstream response | Producer can return before consumer finishes |
| Failure handling | Timeout, retry, fallback | Retry, DLQ, replay |
| Consistency | Often immediate across the request | Often eventual |
| Scalability | Can be limited by dependency chain | Good for decoupled workloads |
| Examples | REST, gRPC | Kafka, RabbitMQ |

### When to Use Which?

Use synchronous communication when:

- The caller needs an immediate response.
- The operation requires an immediate decision.
- The request-response interaction is straightforward.

Use asynchronous communication when:

- Processing can happen in the background.
- Multiple services need to react to an event.
- Workloads need buffering.
- The workflow can tolerate eventual consistency.

**Interview point:** A good microservices architecture commonly combines synchronous and asynchronous communication rather than choosing only one.

---

## 4. REST Communication

REST stands for Representational State Transfer.

It is an architectural style used to design network-based APIs.

REST commonly uses HTTP methods to interact with resources.

### REST Principles

1. Client-server architecture.
2. Stateless communication.
3. Cacheability where appropriate.
4. Uniform interface.
5. Layered system.
6. Optional code-on-demand.

### Common HTTP Methods

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve resource | GET /assets/101 |
| POST | Create resource or trigger processing | POST /assets |
| PUT | Replace resource | PUT /assets/101 |
| PATCH | Partially update resource | PATCH /assets/101 |
| DELETE | Delete resource | DELETE /assets/101 |

### Example: Spring Boot REST API

**Controller:**

```java
@RestController
@RequestMapping("/api/assets")
public class AssetController {

    private final AssetService assetService;

    public AssetController(AssetService assetService) {
        this.assetService = assetService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<AssetResponse> getAsset(
            @PathVariable Long id) {

        return ResponseEntity.ok(
            assetService.getAsset(id)
        );
    }
}
```

**Service:**

```java
@Service
public class AssetService {

    public AssetResponse getAsset(Long id) {

        // Business logic and data retrieval

        return new AssetResponse(
            id,
            "Network Router",
            "ACTIVE"
        );
    }
}
```

**DTO:**

```java
public record AssetResponse(
    Long id,
    String name,
    String status
) {}
```

### REST Communication Between Microservices

Asset Service can call Compliance Service through an HTTP client.

Common Java/Spring options:

- RestClient.
- WebClient.
- OpenFeign.
- RestTemplate (legacy applications).

### Example Using Spring Cloud OpenFeign

Feign provides a declarative HTTP client.

**Maven dependency:**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

**Enable Feign:**

```java
@SpringBootApplication
@EnableFeignClients
public class AssetApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            AssetApplication.class,
            args
        );
    }
}
```

**Feign Client:**

```java
@FeignClient(name = "compliance-service")
public interface ComplianceClient {

    @GetMapping("/api/compliance/controls/{id}")
    ComplianceResponse getControl(
        @PathVariable("id") Long id
    );
}
```

**Response DTO:**

```java
public record ComplianceResponse(
    Long controlId,
    String status,
    String riskLevel
) {}
```

**Service Usage:**

```java
@Service
public class AssetService {

    private final ComplianceClient complianceClient;

    public AssetService(
            ComplianceClient complianceClient) {
        this.complianceClient = complianceClient;
    }

    public void validateAsset(Long controlId) {

        ComplianceResponse response =
            complianceClient.getControl(controlId);

        if (!"COMPLIANT".equals(response.status())) {
            throw new IllegalStateException(
                "Compliance validation failed"
            );
        }
    }
}
```

The Feign client resolves the service name through the configured service discovery and load-balancing mechanism.

For this example to work, the required service discovery and Spring Cloud LoadBalancer configuration must be available.

### REST Best Practices

- Use resource-oriented URLs.
- Use correct HTTP methods and status codes.
- Keep APIs stateless.
- Use DTOs instead of exposing internal entities.
- Configure connection and response timeouts.
- Validate request payloads.
- Secure APIs using authentication and authorization.
- Use API versioning when required.
- Implement pagination for large collections.
- Document APIs using OpenAPI.

---

## 5. gRPC Communication

gRPC is a high-performance Remote Procedure Call (RPC) framework developed by Google.

It allows one service to call a method exposed by another service as if it were invoking a remote function.

Unlike typical REST APIs using JSON over HTTP, gRPC commonly uses:

- Protocol Buffers for message serialization.
- HTTP/2 for transport.
- Generated client and server code.
- Strongly typed service contracts.

### gRPC Architecture

```text
        Asset Service
             |
             v
        gRPC Client Stub
             |
             v
         HTTP/2 Network
             |
             v
       gRPC Server Stub
             |
             v
       Compliance Service
             |
             v
       Compliance Logic
```

### Protocol Buffers

Protocol Buffers (Protobuf) define the structure of messages and services.

Example `compliance.proto`:

```protobuf
syntax = "proto3";

option java_multiple_files = true;
option java_package = "com.example.compliance.grpc";

service ComplianceService {

  rpc GetControl (ControlRequest)
      returns (ControlResponse);
}

message ControlRequest {
  int64 controlId = 1;
}

message ControlResponse {
  int64 controlId = 1;
  string status = 2;
  string riskLevel = 3;
}
```

The Protobuf compiler generates code for the client and server.

### gRPC Communication Types

gRPC supports four communication patterns.

| Type | Explanation |
|---|---|
| Unary RPC | One request and one response |
| Server Streaming | One request and multiple responses |
| Client Streaming | Multiple requests and one response |
| Bidirectional Streaming | Both sides exchange streams of messages |

#### Unary RPC

```text
Client ---- Request ----> Server
Client <--- Response ---- Server
```

#### Server Streaming

```text
Client ---- Request ----> Server

Client <--- Response 1 -- Server
Client <--- Response 2 -- Server
Client <--- Response 3 -- Server
```

#### Client Streaming

```text
Client ---- Request 1 --> Server
Client ---- Request 2 --> Server
Client ---- Request 3 --> Server

Client <--- Response ---- Server
```

#### Bidirectional Streaming

```text
Client <---- Messages ----> Server
Client <---- Messages ----> Server
Client <---- Messages ----> Server
```

### REST vs gRPC

| Feature | REST | gRPC |
|---|---|---|
| Communication model | Resource-oriented | RPC-oriented |
| Transport | Commonly HTTP/1.1 or HTTP/2 | HTTP/2 |
| Serialization | Commonly JSON | Protobuf |
| Contract | OpenAPI commonly used | `.proto` definition |
| Payload | Usually larger JSON payloads | Usually compact binary payloads |
| Performance | Good for many general APIs | Often efficient for service-to-service communication |
| Streaming | Possible, depending on protocol and implementation | Built-in streaming support |
| Browser support | Excellent | Standard gRPC has browser limitations |
| Readability | JSON is human-readable | Binary Protobuf is not directly human-readable |
| Common usage | Public APIs and web applications | Internal service communication |

### When to Use gRPC?

Use gRPC when:

- Services require efficient communication.
- Strongly typed contracts are important.
- Streaming is required.
- Internal service-to-service communication has high throughput requirements.

Use REST when:

- Browser compatibility is important.
- Public API accessibility is important.
- Human-readable JSON is useful.
- Simple request-response interactions are sufficient.

**Important:** gRPC is not automatically faster in every application. Actual performance depends on payload size, network conditions, serialization, connection management, and implementation.

---

## 6. Message Brokers

A message broker is middleware that enables services to exchange messages without requiring direct communication between the producer and consumer.

It acts as an intermediary between services.

### Architecture

```text
       Producer Service
              |
              v
         Message Broker
              |
       +------+------+
       |             |
       v             v
   Consumer A    Consumer B
       |             |
       v             v
     Database     External API
```

### Why Use a Message Broker?

Suppose Compliance Service completes an assessment.

It needs to:

- Update audit history.
- Send a notification.
- Update analytics.

Without a broker, Compliance Service must directly call three services.

With a broker, it publishes one event, and interested services consume it independently.

### Common Message Brokers

| Technology | Type | Common Use |
|---|---|---|
| Apache Kafka | Distributed event streaming platform | High-throughput event streaming |
| RabbitMQ | Message broker | Queue-based messaging and routing |
| ActiveMQ | Message broker | Enterprise messaging |
| Amazon SQS | Managed message queue | Decoupled AWS workloads |
| Amazon SNS | Managed pub/sub messaging | Event distribution |
| Google Pub/Sub | Managed messaging service | Cloud event-driven systems |

### Kafka Basic Architecture

```text
             Compliance Service
                    |
                    v
                Producer
                    |
                    v
              Kafka Topic
                    |
          +---------+---------+
          |                   |
          v                   v
     Audit Consumer     Notification Consumer
          |                   |
          v                   v
       Audit DB          Notification Provider
```

### Kafka Important Terms

**Producer:** Publishes messages.

**Consumer:** Reads messages.

**Topic:** Logical category of events.

**Partition:** A topic's ordered sequence of records. Partitions enable parallelism.

**Offset:** Position of a record within a partition.

**Consumer Group:** Group of consumers that share the work of reading a topic's partitions.

**Broker:** Kafka server that stores and serves topic partitions.

### Kafka vs RabbitMQ

| Feature | Kafka | RabbitMQ |
|---|---|---|
| Primary model | Distributed event streaming | Message broker |
| Data storage | Retains records according to configured retention | Messages generally removed after acknowledgment |
| Consumption | Consumers pull records using offsets | Broker delivers messages to consumers |
| Ordering | Within a partition | Queue ordering, subject to delivery and concurrency behavior |
| Replay | Supported using offsets and retained records | Requires suitable queue or dead-letter/replay design |
| Scalability | Partition-based distributed scaling | Queue and cluster-based scaling |
| Best suited for | Event streams and high-volume data pipelines | Task queues and flexible routing |

### Important Messaging Concepts

**At-least-once delivery:** A message may be delivered more than once. Consumers should be idempotent.

**At-most-once delivery:** A message is delivered zero or one time; loss is possible.

**Exactly-once processing:** Requires carefully defined processing and transactional guarantees. Kafka's exactly-once features do not automatically guarantee exactly-once effects in every external database or API.

**Dead Letter Queue (DLQ):** Stores messages that cannot be processed successfully after the configured handling attempts.

**Idempotency:** Processing the same message multiple times should not produce unintended duplicate business effects.

**Transactional Outbox:** Stores an event in the same database transaction as the business update. A separate publisher delivers the event to the broker.

---

## 7. Service Discovery

In microservices, service instances may run on different machines, containers, or Kubernetes pods.

Their IP addresses and ports can change dynamically.

Service discovery is the mechanism used to identify available service instances and their network locations.

### Why Is Service Discovery Required?

Suppose Asset Service needs to communicate with Compliance Service.

A hardcoded URL might look like:

```text
http://192.168.1.25:8080
```

But what happens if:

- The container restarts?
- The IP address changes?
- A new instance is added?
- An existing instance becomes unhealthy?
- The service is deployed in another environment?

Hardcoding service locations becomes difficult to maintain.

Service discovery solves this problem.

### Service Discovery Architecture

```text
          Compliance Service Instances
             |          |          |
             v          v          v
          Instance 1 Instance 2 Instance 3
             |          |          |
             +----------+----------+
                        |
                        v
                 Service Registry
                        |
                        v
                  Asset Service
                        |
                        v
               Resolve Service Name
                        |
                        v
                Available Instances
```

### Main Components

**Service Provider:** Registers its network location.

**Service Registry:** Stores service instance information.

**Service Consumer:** Discovers and calls the required service.

**Health Checker:** Determines whether an instance is healthy and available.

### Service Registration

When a service starts, it registers details such as:

```json
{
  "serviceName": "compliance-service",
  "host": "192.168.1.25",
  "port": 8080,
  "status": "UP"
}
```

When the service stops or becomes unhealthy, its registration should be updated or it should be excluded from discovery.

### Service Discovery Benefits

1. Dynamic service location.
2. Support for multiple service instances.
3. Better scalability.
4. Reduced hardcoded configuration.
5. Integration with load balancing.
6. Improved service availability through health-aware routing.

---

## 8. Eureka

Netflix Eureka is a service discovery solution commonly used with Spring Cloud applications.

It provides a service registry where microservices register themselves and discover other services.

### Eureka Architecture

```text
            Eureka Server
          (Service Registry)
                  |
        +---------+---------+
        |                   |
        v                   v
   Asset Service      Compliance Service
      Client              Client
        |                   |
        +---------+---------+
                  |
                  v
             Service Lookup
```

### Eureka Components

**Eureka Server:**

- Maintains the service registry.
- Receives service registrations.
- Provides service discovery information.

**Eureka Client:**

- Registers the service instance.
- Sends periodic heartbeats.
- Retrieves service registry information.
- Discovers other registered services.

### Example Spring Boot Eureka Server

**Dependency:**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

**Application class:**

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            EurekaServerApplication.class,
            args
        );
    }
}
```

**application.yml:**

```yaml
server:
  port: 8761

spring:
  application:
    name: eureka-server

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

For a standalone registry, the Eureka server does not need to register itself or fetch its own registry.

### Registering a Microservice

Add the Eureka client dependency:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**application.yml:**

```yaml
server:
  port: 8081

spring:
  application:
    name: asset-service

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

The service registers with Eureka using its application name and instance information.

### Calling Another Service Using Discovery

With Spring Cloud OpenFeign:

```java
@FeignClient(name = "compliance-service")
public interface ComplianceClient {

    @GetMapping("/api/compliance/{id}")
    ComplianceResponse getCompliance(
        @PathVariable("id") Long id
    );
}
```

The application uses the service name rather than a hardcoded host and port.

Spring Cloud LoadBalancer can select an available instance from the discovered service instances.

### Eureka Heartbeat

Eureka clients periodically send heartbeats to indicate that they are still available.

If heartbeats stop, the registry can eventually consider the instance unavailable.

Eureka also includes protections against mass deregistration during network problems, such as self-preservation behavior. Therefore, registry information may temporarily contain instances that are no longer reachable.

**Interview point:** Eureka provides service registration and discovery. It is not itself an API Gateway or a load balancer.

---

## 9. Consul

Consul is a service networking solution developed by HashiCorp.

It supports:

- Service discovery.
- Health checking.
- Service registration.
- Key-value configuration.
- Service networking capabilities.
- Service mesh integrations.

### Consul Architecture

```text
                Consul Cluster
              +----------------+
              | Service Registry|
              | Health Checks   |
              | Key-Value Store |
              +----------------+
                 /          \
                /            \
               v              v
         Asset Service   Compliance Service
```

### Important Consul Features

**Service Registry:** Stores available service instances.

**Health Checks:** Checks service availability and health.

**Key-Value Store:** Stores configuration and other key-value data.

**DNS Interface:** Allows services to discover registered services using DNS.

**Service Mesh:** Consul can support secure service-to-service communication using a service mesh architecture.

### Eureka vs Consul

| Feature | Eureka | Consul |
|---|---|---|
| Main purpose | Service discovery | Service networking and discovery |
| Service registration | Supported | Supported |
| Health checking | Heartbeat-based registry health management | Configurable health checks |
| Key-value store | Not a primary feature | Built-in |
| DNS discovery | Not its primary mechanism | Supported |
| Service mesh | Requires additional components | Integrated service mesh capabilities |
| Spring integration | Spring Cloud Netflix | Spring Cloud Consul |
| Common ecosystem | Spring microservices | Cloud and platform infrastructure |

### When to Use Eureka?

- Spring Cloud-based microservices.
- Applications already using the Netflix Eureka ecosystem.
- Dynamic service registration and discovery.

### When to Use Consul?

- Service discovery across different technology stacks.
- DNS-based service discovery.
- Health checks and key-value configuration.
- Service mesh requirements.

**Important:** Kubernetes provides native service discovery through Services and DNS. In a Kubernetes environment, a separate Eureka or Consul registry may not be necessary unless the architecture has specific requirements.

---

## 10. API Gateway

An API Gateway is a single entry point through which external clients access backend microservices.

Instead of exposing every microservice directly to clients, requests are routed through the gateway.

### Without API Gateway

```text
       Web Application
          /    |    \
         /     |     \
        v      v      v
      User   Asset  Compliance
     Service Service Service
```

The frontend needs to know the addresses of multiple backend services.

### With API Gateway

```text
             Web Application
                    |
                    v
               API Gateway
                    |
          +---------+---------+
          |         |         |
          v         v         v
        User      Asset   Compliance
       Service   Service   Service
```

### API Gateway Responsibilities

1. Request routing.
2. Authentication.
3. Authorization.
4. Rate limiting.
5. Request transformation.
6. Response transformation.
7. Load balancing.
8. TLS termination.
9. Logging and monitoring.
10. API aggregation.
11. CORS handling.
12. Request validation.

### Example Routing

```text
/api/users/**       -> User Service
/api/assets/**      -> Asset Service
/api/compliance/**  -> Compliance Service
/api/audit/**       -> Audit Service
```

### Spring Cloud Gateway

Spring Cloud Gateway is a gateway implementation built for Spring-based applications.

It supports routing, filters, predicates, and integration with Spring Cloud infrastructure.

**Dependency:**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>
```

Use a compatible Spring Cloud release train for your Spring Boot version.

### Example Configuration

```yaml
server:
  port: 8080

spring:
  cloud:
    gateway:
      routes:
        - id: asset-service
          uri: lb://asset-service
          predicates:
            - Path=/api/assets/**

        - id: compliance-service
          uri: lb://compliance-service
          predicates:
            - Path=/api/compliance/**
```

Here:

- `id` identifies the route.
- `uri` defines the destination.
- `lb://` indicates service-name-based routing through Spring Cloud LoadBalancer.
- `Path` is a route predicate.

This configuration requires service discovery or another configured service-instance source.

### Gateway Filters

Filters allow request or response processing.

Examples:

- Add request headers.
- Remove sensitive headers.
- Rewrite paths.
- Validate tokens.
- Log requests.
- Apply rate limiting.

### Example: Custom Gateway Filter Concept

```java
@Component
public class RequestHeaderFilter
        implements GlobalFilter {

    @Override
    public Mono<Void> filter(
            ServerWebExchange exchange,
            GatewayFilterChain chain) {

        ServerHttpRequest request =
            exchange.getRequest()
                .mutate()
                .header(
                    "X-Request-Source",
                    "API-GATEWAY"
                )
                .build();

        return chain.filter(
            exchange.mutate()
                .request(request)
                .build()
        );
    }
}
```

This adds a request header before forwarding the request.

### API Gateway Advantages

1. Centralized entry point.
2. Centralized authentication integration.
3. Simplified client-side communication.
4. Routing abstraction.
5. Rate limiting.
6. Request and response transformation.
7. Centralized observability.

### API Gateway Disadvantages

1. Can become a bottleneck.
2. Can become a single point of failure if not deployed redundantly.
3. Adds network latency.
4. Can become overloaded with business logic.
5. Requires careful scaling and monitoring.

**Important:** Do not put all business logic inside the API Gateway. It should handle cross-cutting concerns and routing, while business rules should remain in the appropriate services.

---

## 11. Load Balancing

Load balancing distributes incoming requests across multiple service instances.

It improves resource utilization, scalability, and availability.

### Example

Suppose Compliance Service has three running instances.

```text
                 Asset Service
                       |
                       v
                 Load Balancer
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Instance 1 Instance 2 Instance 3
```

Instead of sending every request to one instance, the load balancer distributes requests across available instances.

### Why Load Balancing?

Without load balancing:

- One instance can become overloaded.
- Other instances may remain underutilized.
- A single instance failure can affect requests.

With load balancing:

- Requests are distributed.
- Capacity can be increased by adding instances.
- Unhealthy instances can be excluded.
- Application availability can improve.

### Common Load Balancing Algorithms

#### 11.1 Round Robin

Requests are distributed sequentially.

```text
Request 1 -> Instance 1
Request 2 -> Instance 2
Request 3 -> Instance 3
Request 4 -> Instance 1
```

#### 11.2 Weighted Round Robin

Instances receive traffic according to assigned weights.

Example:

```text
Instance 1 -> Weight 5
Instance 2 -> Weight 3
Instance 3 -> Weight 2
```

Instance 1 receives a larger share of traffic.

#### 11.3 Least Connections

Routes traffic to the instance with the fewest active connections.

Useful when requests have significantly different durations.

#### 11.4 Random

Selects an instance randomly.

#### 11.5 Consistent Hashing

Uses a hash of a key to choose an instance.

It can help keep requests for the same key associated with the same destination, depending on the implementation.

### Types of Load Balancing

**Layer 4 Load Balancing:**

Works at the transport layer using information such as IP addresses and TCP/UDP ports.

**Layer 7 Load Balancing:**

Works at the application layer and can route based on HTTP information such as:

- Host.
- Path.
- Headers.
- Cookies.

### Load Balancing Technologies

| Technology | Purpose |
|---|---|
| AWS Application Load Balancer | Layer 7 application load balancing |
| AWS Network Load Balancer | Layer 4 network load balancing |
| NGINX | Reverse proxy and load balancing |
| HAProxy | High-performance proxy and load balancing |
| Spring Cloud LoadBalancer | Client-side service-instance selection |
| Kubernetes Service | Stable service endpoint and traffic distribution |

---

## 12. Client-Side vs Server-Side Service Discovery

Service discovery can be implemented using two common approaches.

### 12.1 Client-Side Discovery

In client-side discovery, the client queries a service registry to get available service instances.

The client then selects an instance and sends the request directly to it.

### Architecture

```text
             Asset Service
                   |
                   v
            Service Registry
                   |
          Returns available instances
                   |
                   v
           Client-Side Load Balancer
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Instance 1 Instance 2 Instance 3
```

### Working Steps

1. Asset Service wants to call Compliance Service.
2. It queries the service registry.
3. Registry returns available Compliance Service instances.
4. Client-side load balancer selects one instance.
5. Asset Service sends the request directly to the selected instance.

### Example

Spring Cloud OpenFeign with Eureka and Spring Cloud LoadBalancer can implement this approach.

```java
@FeignClient(name = "compliance-service")
public interface ComplianceClient {

    @GetMapping("/api/controls/{id}")
    ComplianceResponse getControl(
        @PathVariable Long id
    );
}
```

The client uses the service name rather than a fixed host.

### Advantages

- No additional server-side proxy is required for each call.
- Client can make informed load-balancing decisions.
- Works well with Spring Cloud service discovery.

### Disadvantages

- Clients need discovery and load-balancing logic.
- Client configuration can become more complex.
- Different technology stacks may need different discovery integrations.

### 12.2 Server-Side Discovery

In server-side discovery, the client sends a request to a load balancer or proxy.

That component queries or uses service discovery information and forwards the request to an available instance.

### Architecture

```text
             Asset Service
                   |
                   v
             Load Balancer
                   |
                   v
            Service Registry
                   |
                   v
          Select Available Instance
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Instance 1 Instance 2 Instance 3
```

### Working Steps

1. Asset Service sends a request to the load balancer.
2. Load balancer identifies available service instances.
3. It selects a healthy instance.
4. It forwards the request.
5. Response is returned to Asset Service.

### Examples

- AWS Application Load Balancer.
- NGINX.
- HAProxy.
- Kubernetes Service.

### Client-Side vs Server-Side Discovery

| Feature | Client-Side Discovery | Server-Side Discovery |
|---|---|---|
| Instance selection | Client | Load balancer or proxy |
| Registry lookup | Client or its discovery integration | Load balancer or infrastructure |
| Client complexity | Higher | Lower |
| Infrastructure | Registry and client-side load balancing | Load balancer/proxy and service-instance integration |
| Technology dependence | Client needs compatible integration | Can be more transparent to clients |
| Example | Eureka + Spring Cloud LoadBalancer | AWS ALB, NGINX, Kubernetes Service |

**Important:** These approaches can coexist in a system. For example, an API Gateway can perform server-side routing for external traffic, while internal Spring Cloud services use client-side discovery.

---

## 13. Eureka vs API Gateway vs Load Balancer

These three concepts are often confused in interviews.

| Component | Main Responsibility |
|---|---|
| Eureka | Maintains a registry of service instances |
| API Gateway | Provides a common entry point and handles API routing and cross-cutting concerns |
| Load Balancer | Distributes traffic across available instances |

### Example Architecture

```text
                   External Client
                          |
                          v
                     API Gateway
                          |
                          v
                    Load Balancing
                          |
                          v
                  Asset Service Instances
                          |
                          v
                  Compliance Service
                          |
                          v
                   Service Discovery
                       (Eureka)
```

A more detailed architecture may use the gateway and service discovery together:

1. Client sends a request to API Gateway.
2. Gateway identifies the destination service.
3. Gateway resolves the destination through service discovery.
4. Load balancing selects an available instance.
5. Request is forwarded.
6. Response returns to the client.

For internal communication, a service can also perform its own service discovery and client-side load balancing.

---

## 14. Practical Enterprise Scenario

Consider a Telecom Governance application with the following services:

- Asset Service.
- Compliance Service.
- Audit Service.
- Notification Service.

### Scenario: Registering a Network Asset

A user registers a new network asset.

**Step 1: Client Request**

```http
POST /api/assets
```

The request reaches API Gateway.

**Step 2: Gateway Processing**

API Gateway:

- Validates authentication.
- Applies rate limits.
- Routes the request to Asset Service.

**Step 3: Service Discovery**

Asset Service needs Compliance Service.

It uses the service name `compliance-service`.

Eureka provides the available instances.

**Step 4: Load Balancing**

Spring Cloud LoadBalancer selects an available Compliance Service instance.

**Step 5: Synchronous Communication**

Asset Service calls Compliance Service using OpenFeign or another HTTP client.

Compliance Service validates the asset's compliance requirements.

**Step 6: Persist Asset**

Asset Service saves the asset in its own database.

**Step 7: Asynchronous Communication**

Asset Service publishes an `AssetRegistered` event to Kafka.

**Step 8: Event Consumers**

- Audit Service records the registration.
- Notification Service sends a notification.
- Reporting Service updates its read model.

### Architecture

```text
                    Web Application
                           |
                           v
                      API Gateway
                           |
                           v
                      Asset Service
                           |
                 +---------+----------+
                 |                    |
                 v                    v
          Eureka Discovery      Asset Database
                 |
                 v
        Compliance Service
                 |
                 v
           Compliance DB

       Asset Service
             |
             v
          Kafka Topic
          /         \
         v           v
    Audit Service  Notification Service
         |                |
         v                v
      Audit DB        Email Provider
```

### Why Use Both REST and Kafka?

REST is used for compliance validation because Asset Service needs an immediate result before completing the registration.

Kafka is used for audit and notification processing because these activities can happen independently after the asset is registered.

This combination avoids unnecessary synchronous dependencies.

---

## 15. Common Interview Questions and Answers

### Q1. How do microservices communicate with each other?

Microservices commonly communicate through synchronous REST or gRPC APIs and asynchronous messaging systems such as Kafka or RabbitMQ.

The choice depends on whether an immediate response is required or the operation can be processed asynchronously.

### Q2. What is synchronous communication?

Synchronous communication is a request-response model where the caller waits for the downstream service to respond.

For example, Asset Service calls Compliance Service to validate an asset before registration.

### Q3. What is asynchronous communication?

Asynchronous communication allows a producer to publish a message or event without waiting for consumers to finish processing it.

For example, Compliance Service publishes an assessment-completed event, which Audit and Notification services consume independently.

### Q4. What is the difference between REST and gRPC?

REST is generally resource-oriented and commonly uses JSON over HTTP.

gRPC is RPC-oriented, uses Protocol Buffers, and typically communicates over HTTP/2.

REST is commonly used for public APIs and browser integration, while gRPC is useful for efficient internal service communication and streaming.

### Q5. Why use Kafka instead of REST?

Kafka is useful when services need asynchronous event processing, buffering, replay, or independent consumption.

REST is better when the caller needs an immediate response.

Kafka is not a replacement for every REST API.

### Q6. What is service discovery?

Service discovery is the mechanism through which services find the network locations of other service instances dynamically.

It avoids depending on hardcoded IP addresses and ports.

### Q7. What is Eureka?

Eureka is a service discovery solution from Netflix that maintains a registry of service instances.

Services register themselves, send heartbeats, and discover other registered services.

### Q8. What is Consul?

Consul is a service networking solution that provides service discovery, health checks, key-value configuration, DNS-based discovery, and service mesh capabilities.

### Q9. What is the difference between Eureka and Consul?

Eureka focuses on service discovery in distributed applications, particularly in the Spring Cloud ecosystem.

Consul provides service discovery along with additional capabilities such as configurable health checks, a key-value store, DNS discovery, and service mesh functionality.

### Q10. What is an API Gateway?

An API Gateway is a common entry point for client requests. It handles routing and cross-cutting concerns such as authentication integration, rate limiting, and request transformation.

### Q11. What is the difference between an API Gateway and a load balancer?

An API Gateway manages API-level concerns such as routing by path, authentication, and request transformation.

A load balancer distributes requests across multiple instances.

An API Gateway can also use load balancing internally.

### Q12. What is client-side service discovery?

The client queries the registry, gets available instances, selects one through a load-balancing mechanism, and directly sends the request to that instance.

### Q13. What is server-side service discovery?

The client sends the request to a load balancer or proxy. That component selects an available service instance and forwards the request.

### Q14. What is the difference between client-side and server-side load balancing?

In client-side load balancing, the calling application selects the destination instance.

In server-side load balancing, a proxy or infrastructure component selects the destination instance.

### Q15. How does Eureka work internally?

A service registers its instance information with Eureka when it starts. It periodically sends heartbeats to indicate availability.

Other services retrieve registry information and use it to discover available instances.

### Q16. What happens if a microservice instance goes down?

The service discovery or infrastructure health mechanism should detect that the instance is unavailable and stop routing new requests to it.

Existing requests may still fail, so callers should use timeouts, controlled retries, and circuit breakers.

Detection and removal are not always instantaneous.

### Q17. Can we use REST and Kafka together?

Yes. This is a common microservices architecture.

REST can handle operations requiring an immediate response, while Kafka can distribute business events to independent consumers.

### Q18. What is the difference between a command and an event?

A command requests an action, such as `RegisterAsset`.

An event describes something that has already happened, such as `AssetRegistered`.

### Q19. Is API Gateway mandatory in microservices?

No. It is common when external clients need a unified entry point, but it is not mandatory for every architecture.

### Q20. Is Eureka mandatory for microservices?

No. Service discovery can also be provided by Kubernetes DNS, Consul, cloud platforms, or other infrastructure mechanisms.

---

## 16. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| Synchronous Communication | Caller waits for response |
| Asynchronous Communication | Caller does not wait for consumer processing |
| REST | Resource-oriented HTTP API |
| gRPC | High-performance RPC framework using Protobuf and HTTP/2 |
| Message Broker | Middleware for exchanging messages |
| Producer | Publishes a message |
| Consumer | Processes a message |
| Topic | Logical event stream |
| Partition | Ordered segment of a Kafka topic |
| Service Discovery | Finds available service instances |
| Eureka | Netflix service registry |
| Consul | Service discovery and networking solution |
| API Gateway | Common client entry point |
| Load Balancer | Distributes traffic across instances |
| Client-Side Discovery | Client selects service instance |
| Server-Side Discovery | Proxy or infrastructure selects service instance |
| Heartbeat | Periodic availability signal |
| Service Registry | Stores service instance information |
| Circuit Breaker | Prevents repeated calls to failing dependencies |

### Technology Mapping

| Requirement | Common Technology |
|---|---|
| REST API | Spring MVC / Spring Web |
| Reactive HTTP client | WebClient |
| Declarative REST client | OpenFeign |
| RPC communication | gRPC |
| Event streaming | Apache Kafka |
| Message queue | RabbitMQ |
| Service discovery | Eureka / Consul |
| API Gateway | Spring Cloud Gateway / Kong |
| Reverse proxy | NGINX |
| Cloud load balancing | AWS ALB / NLB |
| Client-side load balancing | Spring Cloud LoadBalancer |
| Container orchestration discovery | Kubernetes Service and DNS |

---

## 17. SDE-2 Interview Preparation Checklist

- [ ] Explain synchronous vs asynchronous communication.
- [ ] Design a service-to-service REST interaction.
- [ ] Explain REST vs gRPC.
- [ ] Explain gRPC unary and streaming communication.
- [ ] Explain Kafka producer, consumer, topic, partition, and consumer group.
- [ ] Explain service discovery and why hardcoded IP addresses are problematic.
- [ ] Explain Eureka registration and heartbeat.
- [ ] Explain Consul features.
- [ ] Compare Eureka vs Consul.
- [ ] Explain API Gateway responsibilities.
- [ ] Implement a basic Spring Cloud Gateway route.
- [ ] Explain load-balancing algorithms.
- [ ] Compare Layer 4 vs Layer 7 load balancing.
- [ ] Explain client-side vs server-side discovery.
- [ ] Explain Eureka + OpenFeign + Spring Cloud LoadBalancer integration.
- [ ] Explain how API Gateway, service discovery, and load balancing work together.
- [ ] Design a real enterprise workflow using both REST and Kafka.
- [ ] Explain how timeouts, retries, circuit breakers, and health checks handle service failures.

**SDE-2 expectation:** Be able to draw the complete request flow: Client → API Gateway → Service Discovery → Load Balancer → Target Service. Also explain when you would choose REST, gRPC, or Kafka, and how the system behaves when a service instance becomes unavailable.

# 10.3 Distributed Systems Fundamentals

## 1. Introduction to Distributed Systems

A distributed system is a collection of independent computers or services that communicate over a network and work together to provide a unified application.

In a microservices architecture, different services may run on separate machines, containers, or Kubernetes pods.

For example, an enterprise governance platform may contain:

- User Service.
- Asset Service.
- Compliance Service.
- Audit Service.
- Notification Service.

Each service can have its own database and deployment lifecycle.

### Distributed System Architecture

```text
                 Client Application
                         |
                         v
                     API Gateway
                         |
            +------------+------------+
            |            |            |
            v            v            v
        User Service  Asset Service  Compliance
            |            |            Service
            v            v              |
          User DB      Asset DB         v
                                    Compliance DB
                                         |
                                         v
                                    Kafka Broker
                                         |
                                    Audit Service
                                         |
                                         v
                                      Audit DB
```

### Why Are Distributed Systems Needed?

1. Horizontal scalability.
2. Independent deployment.
3. High availability.
4. Fault isolation.
5. Geographic distribution.
6. Independent service ownership.
7. Handling large workloads.

### Challenges

Distributed systems introduce problems that do not normally exist in a simple single-process application:

- Network failures.
- Partial failures.
- Data consistency.
- Distributed transactions.
- Message duplication.
- Network latency.
- Clock synchronization.
- Leader election.
- Consensus.
- Replication conflicts.

**Important:** A distributed system cannot assume that every component is always available or that communication between components is instantaneous and reliable.

---

## 2. CAP Theorem

CAP theorem is one of the fundamental concepts of distributed systems.

It states that during a network partition, a distributed data system must make a trade-off between consistency and availability.

CAP stands for:

- C — Consistency.
- A — Availability.
- P — Partition Tolerance.

### 2.1 Consistency

Every successful read returns the latest successfully committed value, or an error.

In CAP discussions, consistency generally refers to linearizability, not merely eventual synchronization.

Example:

Suppose a user updates an asset status from `ACTIVE` to `INACTIVE`.

After the update succeeds, a subsequent read from any node should return `INACTIVE`.

### 2.2 Availability

Every request received by a non-failing node receives a non-error response.

The response does not necessarily contain the latest data.

Example:

Even if one database replica is unreachable, the system continues responding using another available replica.

### 2.3 Partition Tolerance

The system continues operating despite communication failures between nodes.

A network partition occurs when different nodes cannot communicate with each other.

Example:

```text
             Database Cluster

           Node A       Node B
              |            |
              |            |
              X------------X
                 Network
                 Failure
```

Node A and Node B cannot communicate.

### CAP Trade-off

During a network partition, a system generally chooses between:

- CP: Preserve consistency, potentially rejecting or delaying some requests.
- AP: Preserve availability, potentially returning stale or conflicting data.

### CP System

A CP-oriented system prioritizes consistency during a partition.

If a node cannot safely determine the latest committed value, it may reject or delay requests.

Example:

Suppose a distributed account system must prevent conflicting balance updates.

If a replica cannot reach the required quorum, it may reject a write rather than risk inconsistent data.

### AP System

An AP-oriented system prioritizes availability during a partition.

Nodes may continue accepting operations independently and reconcile data later.

Example:

Suppose a distributed shopping application allows users to add items to their carts even when a remote region is temporarily unreachable.

The application may reconcile the changes later.

### CAP Diagram

```text
                 CAP Theorem
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
     Consistency  Availability  Partition
                                  Tolerance

          During a network partition:

             CP              AP
              |               |
       Prioritize         Prioritize
       consistency        availability
              |               |
       Some requests       May return stale
       may be rejected     or conflicting data
```

### Important CAP Clarification

CAP does not mean that a system can permanently choose only two properties out of three under all circumstances.

The trade-off becomes important when a network partition occurs.

When there is no partition, a system can provide both consistency and availability under appropriate assumptions.

### CP vs AP

| Feature | CP | AP |
|---|---|---|
| Priority | Consistency | Availability |
| During partition | May reject or delay requests | Continues responding |
| Data freshness | Preserves consistency guarantees | May return stale data |
| Typical use | Financial and coordination workflows | Highly available distributed data |
| Trade-off | Reduced availability during partition | Reduced consistency during partition |

**Interview example:**

For a financial balance update, I would prioritize consistency because returning or accepting conflicting balances can cause business problems.

For a shopping cart, temporary inconsistency may be acceptable because users should still be able to add items during a network issue.

**Important:** Real databases have configurable consistency and availability behavior. Do not label an entire database as CP or AP without specifying its configuration, operation, and failure scenario.

---

## 3. PACELC Theorem

PACELC extends the CAP theorem.

It explains that distributed systems face trade-offs not only during network partitions but also during normal operation.

PACELC stands for:

- P — Partition.
- A — Availability.
- C — Consistency.
- E — Else.
- L — Latency.
- C — Consistency.

### Meaning

The theorem can be understood as:

- If there is a Partition, choose between Availability and Consistency.
- Else, during normal operation, choose between Latency and Consistency.

```text
                 PACELC
                    |
              Network Partition?
                    |
             +------+------+
             |             |
            Yes            No
             |             |
             v             v
         A vs C         L vs C
      Availability    Latency
          vs             vs
      Consistency    Consistency
```

### Example

Suppose a database has replicas in multiple regions.

During normal operation:

- A strongly consistent read may need communication with another replica.
- This can increase latency.
- A less strict consistency model may allow faster local reads.

During a network partition:

- The system may reject operations to preserve consistency.
- Alternatively, it may continue serving requests with potentially stale data.

### PACELC Examples

A distributed database may be configured to prioritize low latency for certain reads while providing stronger consistency for selected operations.

The exact behavior depends on the database's consistency model and configuration.

### CAP vs PACELC

| CAP | PACELC |
|---|---|
| Focuses on network partition trade-offs | Includes normal-operation trade-offs |
| Availability vs consistency during partition | Availability vs consistency during partition, latency vs consistency otherwise |
| Does not explicitly describe normal-operation latency trade-offs | Explicitly includes latency |

**Interview answer:**

CAP explains the consistency-versus-availability trade-off during network partitions. PACELC extends this by explaining that even without a partition, distributed systems may trade lower latency for stronger consistency.

---

## 4. Strong Consistency

Strong consistency means that once a write operation completes successfully, subsequent reads observe that write according to the system's consistency guarantee.

A common strong consistency model is linearizability.

### Example

Suppose Asset Service updates an asset status.

Initial value:

```text
Asset ID: 101
Status: ACTIVE
```

Update:

```text
Status = INACTIVE
```

After the update succeeds, every subsequent read should return:

```text
Asset ID: 101
Status: INACTIVE
```

### Architecture

```text
          Client
             |
             v
        Write Request
             |
             v
       Distributed DB
             |
       Replication / Consensus
             |
             v
        Write Confirmed
             |
             v
       Subsequent Read
             |
             v
       Latest Committed Value
```

### Characteristics

1. Reads reflect completed writes according to the consistency guarantee.
2. Operations appear to respect a single valid order.
3. Coordination between replicas may be required.
4. Stronger guarantees can increase latency.
5. Some requests may fail when the required coordination is unavailable.

### Advantages

- Reliable business decisions.
- Suitable for balance and inventory operations.
- Avoids reading stale committed values under the guarantee.

### Disadvantages

- Additional coordination.
- Higher latency in geographically distributed systems.
- Reduced availability in some failure conditions.

### Use Cases

- Bank balance updates.
- Inventory reservation.
- Unique ID allocation.
- Distributed locks.
- Critical configuration updates.

---

## 5. Eventual Consistency

Eventual consistency means that if no new updates occur and communication is eventually restored, replicas will eventually converge to the same value.

A read may temporarily return stale data.

### Example

Suppose Compliance Service updates an assessment status.

```text
Primary Region:
Status = COMPLIANT

Replica Region:
Status = PENDING
```

The replication update has not yet reached the replica.

After some time:

```text
Primary Region:
Status = COMPLIANT

Replica Region:
Status = COMPLIANT
```

The replicas eventually become consistent.

### Architecture

```text
             Compliance Service
                     |
                     v
                 Primary DB
                     |
                Replication
                     |
          +----------+----------+
          |                     |
          v                     v
       Replica A             Replica B
       PENDING               PENDING
          |                     |
          +----------+----------+
                     |
               Replication
                 Catches Up
                     |
          +----------+----------+
          |                     |
          v                     v
       Replica A             Replica B
      COMPLIANT             COMPLIANT
```

### Advantages

1. Better availability in suitable architectures.
2. Lower latency for local reads.
3. Supports geographically distributed systems.
4. Allows asynchronous replication.
5. Useful for large-scale event-driven applications.

### Disadvantages

1. Reads may return stale data.
2. Business workflows need to tolerate temporary inconsistency.
3. Conflicting writes need resolution.
4. Debugging can be more complicated.

### Use Cases

- Social media feeds.
- Analytics dashboards.
- Product recommendations.
- Search indexes.
- Reporting systems.
- Notification status updates.

### Strong vs Eventual Consistency

| Feature | Strong Consistency | Eventual Consistency |
|---|---|---|
| Read behavior | Reflects completed writes under the guarantee | May return stale data |
| Replication | May require synchronous coordination | Commonly asynchronous |
| Latency | Can be higher | Often lower |
| Availability | May be reduced during failures | Can remain higher |
| Complexity | Coordination overhead | Conflict and convergence handling |
| Use cases | Account balances, reservations | Feeds, analytics, reporting |

**Interview point:** Eventual consistency does not mean data is permanently inconsistent. It means replicas may temporarily disagree but should converge when updates stop and communication recovers.

---

## 6. Causal Consistency

Causal consistency ensures that operations that are causally related are observed in the same order by all relevant observers.

If operation B depends on operation A, a system providing causal consistency should not expose B before A to an observer.

### Example

Suppose a user creates an asset and then adds a compliance assessment for that asset.

Operation A:

```text
AssetRegistered
```

Operation B:

```text
ComplianceAssessmentCreated
```

B depends on A.

A consumer should not observe the assessment before the asset registration that it depends on.

### Causal Relationship

```text
User Request
     |
     v
Asset Registered
     |
     v
Compliance Assessment Created
     |
     v
Notification Published
```

The order of causally related operations should be preserved.

### Concurrent Operations

Suppose two users independently update different assets.

These operations may be concurrent and have no causal dependency.

Causal consistency does not necessarily require a global order between independent operations.

### Causal vs Strong vs Eventual Consistency

| Model | Guarantee |
|---|---|
| Strong consistency | Operations appear in a single order consistent with real-time requirements |
| Causal consistency | Causally related operations are observed in causal order |
| Eventual consistency | Replicas eventually converge when updates stop and communication recovers |

### Practical Use Cases

- Distributed collaboration systems.
- Messaging applications.
- Social media interactions.
- Event-driven workflows.
- Systems with dependent business events.

**Interview point:** Causal consistency is stronger than basic eventual consistency in its ordering guarantee, but it does not require every operation to be globally ordered.

---

## 7. Distributed Transactions

A distributed transaction is a business operation that involves multiple independent services or databases.

### Example

Suppose a user registers a network asset.

The workflow requires:

1. Asset Service creates the asset.
2. Compliance Service creates a compliance assessment.
3. Audit Service records the activity.
4. Notification Service sends a notification.

Each service owns its own database.

```text
             Asset Service
                   |
                   v
                Asset DB
                   |
                   v
           Compliance Service
                   |
                   v
              Compliance DB
                   |
                   v
              Audit Service
                   |
                   v
                Audit DB
```

### Why Are Distributed Transactions Difficult?

In a monolithic application, multiple database updates may participate in one database transaction.

In microservices:

- Each service owns its database.
- Each service manages its own transaction.
- Network communication can fail.
- A service can crash after committing.
- A response can be lost even when a transaction succeeds.

A normal local `@Transactional` annotation cannot create one atomic transaction across independent service databases.

### 7.1 Two-Phase Commit (2PC)

Two-Phase Commit is a distributed transaction protocol that coordinates multiple participants.

It has two phases:

1. Prepare phase.
2. Commit or abort phase.

#### Phase 1: Prepare

The coordinator asks all participants whether they can commit.

```text
           Transaction Coordinator
                /           \
               v             v
          Asset DB       Compliance DB
               |             |
               v             v
           PREPARED       PREPARED
```

Each participant prepares its transaction and votes.

#### Phase 2: Commit

If all participants vote to commit, the coordinator tells them to commit.

Otherwise, it tells them to abort.

```text
           Transaction Coordinator
                /           \
               v             v
          Asset DB       Compliance DB
               |             |
               v             v
           COMMIT          COMMIT
```

### Advantages of 2PC

- Provides atomic commit coordination when participants and coordinator follow the protocol.
- Useful when strict distributed transaction guarantees are required.

### Disadvantages of 2PC

- Coordinator dependency.
- Blocking behavior if the coordinator fails at a critical stage.
- More network communication.
- Reduced availability during failures.
- Increased operational complexity.

2PC is not generally the preferred solution for every microservices workflow.

### 7.2 Saga Pattern

Saga is a distributed transaction pattern in which a business workflow is divided into multiple local transactions.

If a later step fails, compensating transactions are executed to undo or counteract earlier business actions.

### Example

Asset registration workflow:

```text
       Register Asset
             |
             v
       Create Compliance
         Assessment
             |
             v
        Record Audit
             |
             v
       Send Notification
             |
             v
          Completed
```

Suppose audit recording fails.

The workflow may execute a compensating action:

```text
       Register Asset
             |
             v
       Create Assessment
             |
             v
         Audit Failed
             |
             v
    Compensate Assessment
             |
             v
    Mark Registration Failed
```

The exact compensation depends on business rules. It may cancel a reservation, mark an assessment as cancelled, or create a corrective record rather than physically deleting data.

### Saga Approaches

**Choreography:**

Services react to events and publish subsequent events.

```text
Asset Service
     |
     v
AssetRegistered Event
     |
     v
Compliance Service
     |
     v
AssessmentCreated Event
     |
     v
Audit Service
```

There is no central workflow coordinator.

**Orchestration:**

A central orchestrator controls the workflow and tells each service what action to perform.

```text
         Saga Orchestrator
          /      |      \
         v       v       v
      Asset  Compliance  Audit
      Service  Service   Service
```

### Choreography vs Orchestration

| Feature | Choreography | Orchestration |
|---|---|---|
| Control | Distributed across event consumers | Central orchestrator |
| Communication | Event-driven | Commands and responses |
| Coupling | Services depend on event contracts | Services depend on orchestrator contracts |
| Visibility | Workflow can be harder to trace | Central workflow visibility |
| Best suited for | Simple event-driven workflows | Complex workflows with many steps |

### 7.3 Transactional Outbox Pattern

A major problem occurs when a service updates its database but fails to publish the corresponding event.

Example:

1. Asset Service saves an asset.
2. Database transaction commits.
3. Kafka is unavailable.
4. AssetRegistered event is not published.

Now the database and event stream are inconsistent.

The Transactional Outbox Pattern solves this problem.

Both the business data and event record are written in the same local database transaction.

```text
          Asset Service
                |
                v
          Local Transaction
             /       \
            v         v
        Asset DB   Outbox Table
                       |
                       v
                 Outbox Publisher
                       |
                       v
                    Kafka
                       |
              +--------+--------+
              |                 |
              v                 v
          Audit Service   Notification
                             Service
```

Example outbox table:

| event_id | event_type | payload | status |
|---|---|---|---|
| 1001 | AssetRegistered | JSON | PENDING |

A separate publisher reads pending events and publishes them to Kafka.

The publisher should handle retries and mark events as published after successful delivery.

Duplicate publication is possible, so consumers should be idempotent.

### Distributed Transaction Pattern Comparison

| Pattern | Main Idea | Typical Use |
|---|---|---|
| 2PC | Coordinate atomic commit across participants | Systems requiring distributed atomic commit |
| Saga | Sequence local transactions and compensations | Long-running business workflows |
| Transactional Outbox | Atomically store business update and event record | Reliable event publication |

---

## 8. Network Partitions

A network partition occurs when nodes in a distributed system cannot communicate with one another because of a network failure.

The nodes may still be running, but communication between them is unavailable.

### Example

Suppose a database cluster has three nodes.

```text
             Database Cluster

           Node A       Node B
              |            |
              |            |
              X------------X
                 Network
                 Failure

                  Node C
```

Node A and Node B cannot communicate, even though both are operational.

### Causes

- Network hardware failure.
- Firewall misconfiguration.
- Routing problems.
- DNS issues.
- Cloud networking failures.
- Packet loss.
- Network congestion.
- Availability-zone connectivity problems.

### Impact

1. Replication stops or becomes delayed.
2. Distributed transactions may fail or block.
3. Nodes may disagree about the latest data.
4. Leader election may occur.
5. Quorum may be lost.
6. Requests may time out.

### How to Handle Network Partitions?

- Use appropriate quorum mechanisms.
- Configure timeouts.
- Use replication.
- Avoid assuming every node is reachable.
- Use retry with backoff where safe.
- Design idempotent operations.
- Monitor network health.
- Apply suitable consistency guarantees.

**Important:** A network partition is different from a process crash. Both can make a node unreachable, but a partitioned node may still be running and serving local operations.

---

## 9. Partial Failures

A partial failure occurs when some components of a distributed system fail while other components continue working.

This is one of the most important challenges in distributed systems.

### Example

Consider this workflow:

```text
API Gateway
     |
     v
Asset Service
     |
     +----------------+
     |                |
     v                v
Compliance        Notification
Service             Service
     |                |
     v                v
Compliance DB     Email Provider
```

Suppose:

- Asset Service is running.
- Compliance Service is running.
- Notification Service is running.
- Email Provider is unavailable.

The asset registration and compliance validation may succeed, while email delivery fails.

This is a partial failure.

### Types of Partial Failures

1. One service becomes unavailable.
2. One database replica becomes unreachable.
3. One network call times out.
4. Kafka consumer stops processing.
5. One region becomes disconnected.
6. A dependency responds slowly.
7. A service accepts a request but fails before completing the response.

### Why Are Partial Failures Difficult?

In a distributed system, a timeout does not always tell us whether the remote operation failed.

Example:

1. Asset Service sends a request to Compliance Service.
2. Compliance Service successfully creates an assessment.
3. Response is lost because of a network issue.
4. Asset Service receives a timeout.

Asset Service does not know whether the operation committed.

Blindly retrying could create a duplicate assessment.

### Handling Partial Failures

| Technique | Purpose |
|---|---|
| Timeout | Prevent indefinite waiting |
| Retry | Attempt recovery after temporary failure |
| Exponential Backoff | Increase delay between retries |
| Jitter | Randomize retry delays |
| Circuit Breaker | Stop calls to an unhealthy dependency temporarily |
| Bulkhead | Isolate resources between operations |
| Idempotency | Prevent duplicate business effects |
| Fallback | Provide an alternative response or behavior |
| DLQ | Store messages that cannot be processed |
| Health Checks | Detect unhealthy components |

### Example: Timeout with Spring WebClient

```java
WebClient client = WebClient.builder()
    .baseUrl("http://compliance-service")
    .build();

public Mono<String> getCompliance() {

    return client.get()
        .uri("/api/controls/101")
        .retrieve()
        .bodyToMono(String.class)
        .timeout(Duration.ofSeconds(3));
}
```

The request fails if the configured response timeout is exceeded.

In production, also configure connection-level timeouts, error handling, and suitable resilience policies.

**Interview point:** In distributed systems, failure should be treated as a normal operating condition rather than an exceptional possibility.

---

## 10. Clock Synchronization

In a distributed system, different machines have their own physical clocks.

These clocks may not show exactly the same time.

### Example

Suppose two services process events.

```text
Service A Clock: 10:00:05.100
Service B Clock: 10:00:04.900
```

Service B's clock is 200 milliseconds behind Service A.

Even if an event happened first on Service A, its timestamp may appear later or earlier than expected when compared with Service B's timestamp.

### Why Do Clocks Differ?

- Hardware clock drift.
- Different time synchronization delays.
- Network latency.
- Operating system clock adjustments.
- Virtual machine scheduling.
- Clock synchronization errors.

### Clock Synchronization Protocols

#### NTP

Network Time Protocol synchronizes machine clocks with time servers.

It is commonly used to keep system clocks reasonably aligned.

#### PTP

Precision Time Protocol provides more precise synchronization in environments that require tighter timing accuracy.

### Problems Caused by Clock Differences

1. Incorrect event ordering.
2. Confusing audit logs.
3. Token expiration issues.
4. Incorrect distributed timeout calculations.
5. Replication conflict resolution problems.
6. Difficult production incident analysis.

### Important Distinction

Wall-clock time tells us approximately when something happened.

It does not reliably establish the causal order of distributed events.

For elapsed time measurement within one process, use a monotonic clock such as Java's `System.nanoTime()` instead of subtracting wall-clock timestamps.

### Java Example

```java
long start = System.nanoTime();

// Perform operation

long elapsedNanos =
    System.nanoTime() - start;

long elapsedMillis =
    elapsedNanos / 1_000_000;
```

Use `System.currentTimeMillis()` or `Instant.now()` for wall-clock timestamps, not for precise elapsed-time measurement.

---

## 11. Logical Clocks

Logical clocks are mechanisms used to reason about the ordering of events in distributed systems without depending entirely on synchronized physical clocks.

The two commonly discussed concepts are:

1. Lamport clocks.
2. Vector clocks.

### 11.1 Lamport Logical Clock

Lamport clocks assign a logical timestamp to events.

They help determine a valid ordering that respects causal relationships.

Each process maintains a counter.

Rules:

1. Increment the counter before each local event.
2. Attach the current counter to outgoing messages.
3. When receiving a message with timestamp T, update the local counter to `max(local counter, T) + 1`.

### Example

Two services communicate.

```text
Service A                 Service B

 Event A1 (1)

 Event A2 (2)
     |
     | Message timestamp 2
     +-------------------->
                         Receive message
                         Update clock to 3

                         Event B2 (4)
```

The receiver updates its logical clock based on the incoming message.

### Lamport Clock Limitation

If event A has a lower Lamport timestamp than event B, it does not necessarily mean A causally happened before B.

Lamport clocks preserve causal ordering, but they cannot identify every pair of concurrent events.

### 11.2 Vector Clocks

Vector clocks maintain a vector of counters, typically one counter per participating process.

They can help determine whether two events are causally related or concurrent.

Example:

```text
Process A: [1, 0]
Process B: [0, 1]
```

These vectors represent independent events.

If two vectors are incomparable, the corresponding events may be concurrent.

A later event that incorporates both updates may have:

```text
[1, 1]
```

### Lamport vs Vector Clocks

| Feature | Lamport Clock | Vector Clock |
|---|---|---|
| Structure | Single counter | Vector of counters |
| Causal ordering | Preserves causal order | Can identify causal relationships |
| Detect concurrency | No | Yes, when vectors are incomparable |
| Storage overhead | Low | Higher |
| Complexity | Simple | More complex |

### Practical Use Cases

- Distributed event ordering.
- Conflict detection.
- Distributed databases.
- Collaborative systems.
- Replicated data structures.

**Interview point:** Logical clocks help establish event ordering, but they do not replace physical timestamps for real-world time.

---

## 12. Consensus Fundamentals

Consensus is the process through which multiple distributed nodes agree on a value or decision.

It is important when a distributed system needs coordinated decisions despite node failures.

### Example

Suppose a database cluster contains three nodes.

The cluster must agree on which node is the leader.

```text
             Distributed Cluster

               Node A
                  |
           +------+------+
           |             |
           v             v
         Node B        Node C

        Agreement:
        Node A is Leader
```

Consensus can help nodes agree on:

- Leader identity.
- Replicated log entries.
- Configuration changes.
- Cluster membership decisions.
- Distributed coordination.

### Why Is Consensus Needed?

Without coordination, multiple nodes might independently believe they are the leader and accept conflicting writes.

Consensus protocols help establish a consistent decision under their stated failure assumptions.

### Common Consensus Algorithms

#### Raft

Raft is a consensus algorithm designed to be understandable and practical.

It uses:

- Leader election.
- Log replication.
- Safety rules.
- Majority quorum.

#### Paxos

Paxos is a family of consensus algorithms used to achieve agreement in distributed systems.

It is theoretically important and has influenced many distributed coordination systems.

### Raft High-Level Workflow

1. Nodes start as followers.
2. A follower does not receive a heartbeat from the leader.
3. It starts an election.
4. It requests votes from other nodes.
5. A candidate that receives a majority becomes leader.
6. The leader replicates log entries.
7. Entries are committed when the required majority acknowledgment is achieved.

### Raft Node States

| State | Responsibility |
|---|---|
| Follower | Receives log entries and leader heartbeats |
| Candidate | Requests votes during an election |
| Leader | Coordinates log replication |

### Raft Architecture

```text
                 Raft Cluster

                   Leader
                      |
            +---------+---------+
            |                   |
            v                   v
         Follower            Follower
            |                   |
            +---------+---------+
                      |
               Replicated Log
```

### Important Concepts

**Term:** A logical period in the Raft protocol.

**Heartbeat:** A periodic message from the leader to followers.

**Election timeout:** A timeout after which a follower may start an election.

**Log replication:** Leader distributes log entries to followers.

**Commit index:** Tracks the highest log entry known to be committed.

**Safety:** Ensures the protocol does not allow conflicting committed histories under its assumptions.

---

## 13. Leader Election

Leader election is the process of selecting one node to coordinate operations in a distributed system.

### Why Is Leader Election Required?

Suppose a cluster has five nodes.

If every node accepts independent writes, conflicts may occur.

A leader-based architecture assigns one node responsibility for coordinating writes.

### Leader Election Example

```text
          Distributed Cluster

             Node A
                |
        Election Process
                |
       +--------+--------+
       |        |        |
       v        v        v
    Node B   Node C   Node D

       Majority Votes
              |
              v
          Node A
           Leader
```

### Leader Failure

Suppose Node A is the leader and becomes unavailable.

1. Followers stop receiving heartbeats.
2. An election timeout occurs.
3. A follower becomes a candidate.
4. Nodes vote.
5. A candidate receiving the required majority becomes the new leader.

### Leader Election Challenges

- Split-brain scenarios.
- Network partitions.
- Simultaneous elections.
- Delayed messages.
- Stale leaders.
- Leader recovery.

### Split Brain

Split brain occurs when two parts of a distributed system independently believe they can act as the authoritative leader.

This can lead to conflicting writes.

Consensus protocols and quorum rules are designed to prevent conflicting leadership under their assumptions.

### Fencing Tokens

In some distributed locking and leader-based systems, a fencing token is a monotonically increasing number issued when ownership is granted.

A downstream resource rejects operations from an older token.

This helps prevent a stale former leader from performing writes after its lease has expired.

**Interview point:** A timeout alone cannot prove that a leader has crashed. The node may simply be unreachable because of a network partition.

---

## 14. Quorum

Quorum is the minimum number of nodes whose agreement or acknowledgment is required to make a distributed decision.

For a simple majority quorum:

\[
Q = \left\lfloor \frac{N}{2} \right\rfloor + 1
\]

Where:

- N = Total number of nodes.
- Q = Required majority.

### Example: Three Nodes

\[
Q = \left\lfloor \frac{3}{2} \right\rfloor + 1 = 2
\]

At least two nodes must agree.

```text
             3-Node Cluster

          Node A  Node B  Node C
             |       |       |
             +-------+-------+
                     |
              Majority = 2
```

### Example: Five Nodes

\[
Q = \left\lfloor \frac{5}{2} \right\rfloor + 1 = 3
\]

At least three nodes must agree.

### Why Majority Quorum?

For a cluster with an odd number of nodes, two different majorities cannot exist without overlapping nodes.

For example, in a five-node cluster:

- Quorum A: Nodes 1, 2, 3.
- Quorum B: Nodes 3, 4, 5.

Both quorums share Node 3.

This overlap is important for maintaining safety when combined with the protocol's rules about committed data.

### Quorum Availability

| Nodes | Majority Quorum | Maximum Node Failures Tolerated |
|---|---:|---:|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

This assumes independent failures and a protocol that requires a majority.

### Quorum in Distributed Databases

Some replicated databases use configurable read and write quorum settings.

For example, with N replicas:

- R = Read quorum.
- W = Write quorum.

A common sufficient condition for read/write quorum intersection is:

\[
R + W > N
\]

This helps ensure that a read overlaps with at least one replica participating in a write.

For two write quorums to intersect, a common condition is:

\[
2W > N
\]

These are simplified quorum principles. Actual consistency guarantees also depend on replica behavior, version resolution, concurrent writes, and database protocol design.

---

## 15. Replication

Replication means maintaining copies of data across multiple nodes.

It improves availability, durability, and read scalability depending on the replication design.

### Why Replication?

Suppose Asset Service uses only one database server.

If that server fails, the application may become unavailable.

With replication, another database node can potentially serve requests or take over.

### Replication Architecture

```text
                Primary Database
                       |
                 Replication
                       |
          +------------+------------+
          |                         |
          v                         v
       Replica 1                 Replica 2
```

### Types of Replication

#### 15.1 Synchronous Replication

The primary waits for required replica acknowledgments before confirming a write.

```text
Client
   |
   v
Primary DB
   |
   +-------> Replica 1
   |
   +-------> Replica 2
   |
   v
Write Acknowledged
```

Advantages:

- Stronger durability and consistency guarantees when configured appropriately.
- Reduces the possibility of losing acknowledged writes under the covered failure model.

Disadvantages:

- Higher write latency.
- Reduced availability when required replicas are unavailable.
- Greater sensitivity to network latency.

#### 15.2 Asynchronous Replication

The primary confirms a write without waiting for all replicas to receive it.

```text
Client
   |
   v
Primary DB
   |
   v
Write Confirmed
   |
   +-------> Replica 1
   |
   +-------> Replica 2
          Later Replication
```

Advantages:

- Lower write latency.
- Better tolerance of temporarily unavailable replicas.
- Suitable for read scaling and geographically distributed replicas.

Disadvantages:

- Replication lag.
- Possible loss of recently acknowledged writes during certain failures.
- Stale reads from replicas.

#### 15.3 Semi-Synchronous Replication

The primary waits for acknowledgment from a configured subset of replicas before confirming the write.

This is a compromise between fully synchronous and asynchronous approaches.

### Primary-Replica vs Multi-Leader

**Primary-Replica:**

One node accepts writes, while replicas receive copies of data.

**Multi-Leader:**

Multiple nodes can accept writes.

Multi-leader architectures need conflict resolution and careful consistency design.

### Replication Lag

Replication lag is the delay between a write being committed on the primary and becoming visible on a replica.

Example:

```text
Primary:
Asset Status = INACTIVE

Replica:
Asset Status = ACTIVE
```

The replica has not yet received the latest update.

### How to Handle Replication Lag?

- Route critical read-after-write requests to the primary.
- Use session consistency where supported.
- Wait for replication positions when the database supports it.
- Avoid assuming replicas are immediately up to date.
- Monitor replication lag.

### Replication vs Backup

| Replication | Backup |
|---|---|
| Maintains copies of current data | Stores recoverable historical data |
| Supports availability and read scaling | Supports recovery from data loss |
| Can replicate accidental deletion | Can preserve earlier valid data |
| Often continuously updated | Usually scheduled or continuously captured |

**Important:** Replication is not a replacement for backups. An accidental deletion can also be replicated to every replica.

---

## 16. Fault Tolerance

Fault tolerance is the ability of a system to continue providing acceptable functionality even when some components fail.

A fault-tolerant system does not assume that failures will never happen.

Instead, it is designed to recover from or isolate failures.

### Example

Suppose Notification Service has three instances.

If one instance crashes, the remaining healthy instances continue processing requests.

```text
             Load Balancer
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Instance 1 Instance 2 Instance 3
          UP        DOWN       UP
          |                    |
          +---------+----------+
                    |
             Traffic to Healthy
                 Instances
```

### Fault-Tolerance Techniques

#### 16.1 Redundancy

Run multiple instances of critical services.

#### 16.2 Replication

Maintain copies of important data.

#### 16.3 Failover

Switch operations to a healthy instance or standby node.

#### 16.4 Load Balancing

Distribute traffic across healthy instances.

#### 16.5 Circuit Breaker

Stop repeatedly calling an unhealthy dependency.

#### 16.6 Retry

Retry suitable transient failures with controlled backoff.

#### 16.7 Bulkhead

Separate resources so one failing dependency does not exhaust all application resources.

#### 16.8 Graceful Degradation

Continue providing core functionality when non-critical functionality is unavailable.

Example:

If the reporting service is unavailable, users may still register assets and complete compliance assessments.

#### 16.9 Health Checks

Monitor service availability and readiness.

#### 16.10 Disaster Recovery

Maintain recovery procedures and backups for major failures.

### Fault Tolerance vs High Availability

| Fault Tolerance | High Availability |
|---|---|
| Focuses on continuing operation despite faults | Focuses on minimizing downtime |
| May use redundancy and recovery mechanisms | Uses redundancy, failover, and monitoring |
| Can tolerate defined failures without losing critical functionality | Aims to keep services accessible for a high percentage of time |

They are related but not identical.

### Fault Tolerance vs Resilience

Fault tolerance generally means continuing operation despite specified failures.

Resilience is broader: it includes absorbing failures, recovering, adapting, and returning to normal operation.

---

## 17. Practical Enterprise Scenario

Consider a Telecom Governance application with:

- Asset Service.
- Compliance Service.
- Audit Service.
- Notification Service.
- Kafka.
- Multiple database replicas.

### Scenario: Register a Network Asset

A user registers a new network asset.

1. API Gateway forwards the request to Asset Service.
2. Asset Service validates the request.
3. Asset Service saves the asset in its database.
4. An outbox event is created in the same database transaction.
5. The publisher sends `AssetRegistered` to Kafka.
6. Compliance Service consumes the event and creates an assessment.
7. Audit Service records the registration.
8. Notification Service sends an email.

### Failure Scenario

Suppose Compliance Service is temporarily unavailable.

The system should not necessarily lose the asset registration.

Possible handling:

1. Asset Service commits the asset and outbox record.
2. Kafka receives the event.
3. Compliance consumer cannot process the event.
4. Consumer retries according to the configured policy.
5. After recovery, the event is processed.
6. Audit and notification processing continue independently if they are separate consumers.

This architecture uses eventual consistency between the services.

### Distributed Systems Concepts Used

| Requirement | Concept |
|---|---|
| Data replication | Replication |
| Avoid losing published events | Transactional Outbox |
| Handle temporary consumer failure | Retry and DLQ |
| Prevent duplicate assessment | Idempotency |
| Maintain ordering of dependent events | Causal ordering |
| Coordinate cluster decisions | Consensus |
| Handle node failures | Fault tolerance |
| Avoid stale critical reads | Strong consistency where required |
| Support reporting | Eventual consistency |
| Handle network disconnection | Partition tolerance |

### Important Design Decision

Not every operation requires strong consistency.

For example:

- Asset ID uniqueness may require strong coordination.
- Compliance reporting can often tolerate eventual consistency.
- Audit events should preserve relevant causal ordering.
- Notification delivery can usually happen asynchronously.

Choosing the correct consistency model depends on business requirements.

---

## 18. Common Interview Questions and Answers

### Q1. What is a distributed system?

A distributed system is a collection of independent computers or services that communicate over a network and work together as one logical application.

Each component can fail independently, so the architecture must handle network failures, consistency, and coordination.

### Q2. What is CAP theorem?

CAP theorem explains that during a network partition, a distributed data system must choose between consistency and availability.

A CP-oriented system may reject requests to preserve consistency, while an AP-oriented system may continue responding with potentially stale or conflicting data.

### Q3. What is PACELC?

PACELC extends CAP.

During a partition, the system chooses between availability and consistency. Otherwise, during normal operation, it may choose between latency and consistency.

### Q4. What is strong consistency?

Strong consistency ensures that operations appear in a valid order and that reads reflect completed writes according to the system's consistency guarantee.

Linearizability is a commonly discussed strong consistency model.

### Q5. What is eventual consistency?

Eventual consistency means replicas may temporarily contain different values but eventually converge if updates stop and communication is restored.

### Q6. What is causal consistency?

Causal consistency guarantees that causally related operations are observed in the same order.

For example, an assessment created after asset registration should not be observed before the registration it depends on.

### Q7. What is the difference between strong and eventual consistency?

Strong consistency provides stronger read guarantees after a successful write.

Eventual consistency allows temporary stale reads but enables more flexible replication and availability in suitable systems.

### Q8. What is a distributed transaction?

A distributed transaction is a business operation that involves multiple independent services or databases.

For example, asset registration may involve Asset, Compliance, and Audit services.

### Q9. What is Two-Phase Commit?

2PC is a distributed transaction protocol with a prepare phase and a commit or abort phase.

The coordinator asks all participants to prepare. If all can commit, it instructs them to commit; otherwise, it aborts.

### Q10. What is the Saga pattern?

Saga divides a distributed business transaction into multiple local transactions.

If a later transaction fails, compensating actions are executed to counteract earlier successful operations.

### Q11. What is the difference between choreography and orchestration?

Choreography uses events, with each service reacting independently.

Orchestration uses a central coordinator to control the workflow.

### Q12. What is a network partition?

A network partition occurs when nodes in a distributed system cannot communicate with each other even though they may still be running.

### Q13. What is a partial failure?

A partial failure occurs when some components fail while the rest of the distributed system continues operating.

For example, Asset Service may be healthy while Notification Service is unavailable.

### Q14. Why is clock synchronization difficult?

Different machines have independent physical clocks that drift and experience different network delays.

Therefore, timestamps from different machines cannot always be used to determine the exact causal order of events.

### Q15. What is NTP?

NTP stands for Network Time Protocol. It synchronizes machine clocks with time servers.

### Q16. What is a logical clock?

A logical clock is a mechanism used to reason about event ordering without depending entirely on physical timestamps.

Lamport clocks and vector clocks are common examples.

### Q17. What is the difference between Lamport and vector clocks?

Lamport clocks use a single logical counter and preserve causal ordering.

Vector clocks use multiple counters and can help identify whether events are causally related or concurrent.

### Q18. What is consensus?

Consensus is the process by which distributed nodes agree on a value or decision.

It is used for leader election, replicated logs, and distributed coordination.

### Q19. What is Raft?

Raft is a consensus algorithm based on leader election and log replication.

It uses followers, candidates, leaders, terms, and majority quorum.

### Q20. What is leader election?

Leader election is the process of selecting one node to coordinate operations in a distributed system.

If the leader fails, the remaining nodes can elect another leader according to the protocol.

### Q21. What is quorum?

Quorum is the minimum number of nodes required to agree on a decision.

For a majority quorum:

`Quorum = floor(N / 2) + 1`

For five nodes, three nodes are required.

### Q22. What is replication?

Replication means maintaining copies of data across multiple nodes to improve availability, durability, and read scalability.

### Q23. What is replication lag?

Replication lag is the delay between a write being committed on the primary and becoming visible on a replica.

### Q24. What is fault tolerance?

Fault tolerance is the ability of a system to continue providing acceptable functionality despite specified component failures.

### Q25. What is split brain?

Split brain occurs when multiple parts of a distributed system independently believe they are the authoritative leader.

It can cause conflicting writes and inconsistent state.

### Q26. How do you handle partial failures in microservices?

I use:

- Timeouts.
- Controlled retries.
- Exponential backoff and jitter.
- Circuit breakers.
- Bulkheads.
- Idempotency.
- Dead-letter queues.
- Health checks.
- Distributed tracing.

The appropriate combination depends on the business operation and its failure semantics.

### Q27. Is eventual consistency acceptable in enterprise applications?

Yes, depending on the use case.

Reporting dashboards and analytics can usually tolerate temporary stale data.

Critical financial transactions, inventory reservations, or unique resource allocation may require stronger consistency guarantees.

### Q28. Why can't we use timestamps alone to order distributed events?

Physical clocks can drift and machines can have different time offsets. A timestamp does not necessarily prove that one event caused another.

Logical clocks and explicit causal metadata are better for reasoning about event ordering.

---

## 19. Quick Revision Cheat Sheet

| Concept | One-Line Explanation |
|---|---|
| Distributed System | Multiple independent nodes working together |
| CAP | Partition-time trade-off between consistency and availability |
| PACELC | CAP plus normal-operation latency vs consistency |
| Consistency | Guarantees about what values reads can observe |
| Strong Consistency | Reads respect completed writes under the guarantee |
| Eventual Consistency | Replicas eventually converge |
| Causal Consistency | Causally related operations are observed in order |
| Distributed Transaction | Transaction involving multiple independent services or databases |
| 2PC | Prepare and commit/abort protocol |
| Saga | Local transactions with compensating actions |
| Outbox | Store business update and event record atomically |
| Network Partition | Nodes cannot communicate with each other |
| Partial Failure | Some components fail while others continue |
| Clock Synchronization | Aligning physical clocks across machines |
| NTP | Network Time Protocol |
| Logical Clock | Tracks event ordering logically |
| Lamport Clock | Single logical counter |
| Vector Clock | Vector of counters used to identify causal relationships |
| Consensus | Distributed nodes agree on a value |
| Raft | Leader-based consensus algorithm |
| Leader Election | Selecting a coordinator node |
| Quorum | Minimum required node agreement |
| Replication | Maintaining multiple copies of data |
| Replication Lag | Delay before replicas receive changes |
| Fault Tolerance | Continuing operation despite specified failures |
| Split Brain | Multiple nodes believe they are authoritative leaders |
| Fencing Token | Monotonically increasing token to reject stale owners |

---

## 20. SDE-2 Interview Preparation Checklist

- [ ] Explain distributed systems with a microservices architecture.
- [ ] Explain CAP theorem with a real business example.
- [ ] Clarify why CAP's trade-off matters during network partitions.
- [ ] Explain PACELC and compare it with CAP.
- [ ] Compare strong, eventual, and causal consistency.
- [ ] Explain read-after-write consistency.
- [ ] Explain distributed transactions and their challenges.
- [ ] Explain 2PC prepare and commit phases.
- [ ] Explain Saga choreography and orchestration.
- [ ] Explain Transactional Outbox.
- [ ] Explain network partition vs process failure.
- [ ] Explain partial failures and cascading failures.
- [ ] Explain why a timeout does not prove that a remote operation failed.
- [ ] Explain NTP and physical clock drift.
- [ ] Explain Lamport clocks and vector clocks.
- [ ] Explain consensus using Raft.
- [ ] Explain leader election and split brain.
- [ ] Calculate majority quorum for three, five, and seven nodes.
- [ ] Explain synchronous vs asynchronous replication.
- [ ] Explain replication lag and how to handle stale reads.
- [ ] Explain fault tolerance, failover, and graceful degradation.

**SDE-2 expectation:** Be able to design a distributed workflow and explain what happens when a service, database, broker, or network connection fails. More importantly, justify the consistency model, transaction strategy, replication approach, and recovery mechanism based on business requirements.

# 10.4 Distributed Patterns

Distributed systems consist of multiple independent services communicating over networks. Because services can fail independently, messages can be delayed or duplicated, and databases cannot always participate in a single transaction, we need specific design patterns to maintain reliability, consistency, scalability, and fault tolerance.

This section covers the most important distributed patterns used in enterprise Java and Spring Boot microservices.

---

## 1. Saga Pattern

### What is the Saga Pattern?

The Saga pattern manages a business transaction that spans multiple microservices without using a single distributed database transaction.

Instead of one global transaction, a Saga consists of multiple local transactions. Each service commits its own database transaction and publishes an event or sends a command to the next service.

If a step fails, previously completed steps can be reversed using **compensating transactions**.

### Example: E-commerce order processing

Suppose an order requires three services:

1. Order Service creates an order.
2. Payment Service processes payment.
3. Inventory Service reserves stock.

Successful flow:

```text
Order Service
      |
      | Create Order
      v
Payment Service
      |
      | Payment Successful
      v
Inventory Service
      |
      | Stock Reserved
      v
Order Confirmed
```

Failure scenario:

Suppose payment succeeds, but inventory reservation fails.

The system must compensate for the successful payment.

```text
Create Order
     |
     v
Process Payment
     |
     v
Reserve Inventory
     |
     X Failure
     |
     v
Refund Payment
     |
     v
Cancel Order
```

### What is a compensating transaction?

A compensating transaction is a business operation that reverses the effect of a previously completed operation.

Examples:

| Original operation | Compensating operation |
|---|---|
| Create order | Cancel order |
| Debit account | Credit account |
| Reserve inventory | Release inventory |
| Capture payment | Refund payment |
| Book ticket | Cancel booking |

A compensation is not necessarily a database rollback. It is a new business transaction that semantically reverses an earlier action.

### Important characteristics

- Each service owns its local transaction.
- There is no single global ACID transaction.
- Services coordinate through events or commands.
- Failures are handled through compensating transactions.
- Intermediate states are visible.
- Eventual consistency is common.

### Spring Boot implementation concept

```java
@Service
public class OrderService {

    public void createOrder(Order order) {
        order.setStatus("PENDING");
        orderRepository.save(order);

        eventPublisher.publish(
            new OrderCreatedEvent(order.getId())
        );
    }
}
```

Payment and inventory services consume events and perform their own local transactions.

**When should we use Saga?**

Use Saga when a business workflow spans multiple microservices and requires coordinated state changes without a distributed database transaction.

---

## 2. Saga Choreography

### What is choreography?

In choreography, microservices coordinate through events without a central controller.

Each service listens for events and decides what action to perform.

### Architecture

```text
Order Service
     |
     | OrderCreated
     v
Message Broker
     |
     v
Payment Service
     |
     | PaymentCompleted
     v
Message Broker
     |
     v
Inventory Service
     |
     | InventoryReserved
     v
Message Broker
     |
     v
Notification Service
```

Each service independently reacts to events.

### Example

1. Order Service publishes `OrderCreated`.
2. Payment Service consumes it and processes payment.
3. Payment Service publishes `PaymentCompleted`.
4. Inventory Service consumes it and reserves stock.
5. Inventory Service publishes `InventoryReserved`.
6. Notification Service sends confirmation.

### Advantages

- Loose coupling between services.
- No central orchestration service.
- Services can evolve independently.
- Event-driven architecture supports scalability.

### Disadvantages

- Business workflow becomes difficult to understand across multiple services.
- Debugging requires distributed tracing.
- Event dependencies can become complicated.
- Handling failures and compensation becomes harder.
- Cyclic event dependencies can create complex workflows.

### When to use

Use choreography when the workflow has a relatively small number of services and event-based coordination is straightforward.

---

## 3. Saga Orchestration

### What is orchestration?

In orchestration, a central component called the **Saga Orchestrator** controls the workflow.

It decides which service should execute next and handles failures and compensating actions.

### Architecture

```text
              Saga Orchestrator
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Order      Payment    Inventory
       Service    Service    Service
          |          |          |
          +----------+----------+
                     |
                Status Updates
```

### Example

1. Orchestrator requests order creation.
2. Orchestrator requests payment processing.
3. Orchestrator requests inventory reservation.
4. If all operations succeed, it confirms the order.
5. If inventory reservation fails, it requests a payment refund and order cancellation.

### Advantages

- Centralized workflow management.
- Easier to understand complex business processes.
- Easier to manage compensation.
- Workflow status is easier to track.
- Better visibility into business execution.

### Disadvantages

- Orchestrator can become a complex component.
- Additional service and operational overhead.
- Poorly designed orchestration can create tight coupling.
- Orchestrator availability and recovery must be handled carefully.

### Choreography vs Orchestration

| Feature | Choreography | Orchestration |
|---|---|---|
| Coordinator | No central coordinator | Central orchestrator |
| Communication | Event-driven | Commands and events |
| Workflow control | Distributed | Centralized |
| Coupling | Usually lower | Orchestrator knows workflow |
| Debugging | Can be difficult | Generally easier |
| Complex workflows | Can become difficult | Better suited |
| Failure handling | Distributed across services | Coordinated centrally |
| Best suited for | Simple workflows | Complex business workflows |

**Interview answer:**

In choreography, services communicate through events and independently decide what to do next. In orchestration, a central orchestrator controls the sequence of operations and manages compensation. I would prefer choreography for simple event-driven workflows and orchestration for complex business processes.

---

## 4. Outbox Pattern

### What problem does the Outbox pattern solve?

Consider a Spring Boot service that needs to:

1. Save an order in MySQL.
2. Publish an `OrderCreated` event to Kafka.

A dangerous situation occurs if the database operation succeeds but Kafka publishing fails.

```text
Save Order in Database
          |
          v
Publish Event to Kafka
          |
          X Kafka Failure
```

The database contains the order, but downstream services never receive the event.

This is called the **dual-write problem**.

### What is the Outbox pattern?

The Outbox pattern solves the dual-write problem by storing the business data and event record in the same database transaction.

Instead of immediately publishing to Kafka, the application saves an event in an Outbox table.

A separate publisher reads the Outbox table and publishes events to Kafka.

### Architecture

```text
             Spring Boot Service
                     |
                     v
              Database Transaction
                     |
             +-------+-------+
             |               |
             v               v
         Order Table    Outbox Table
             |               |
             +-------+-------+
                     |
                 Commit
                     |
                     v
              Outbox Publisher
                     |
                     v
                   Kafka
                     |
                     v
             Consumer Services
```

### Example database tables

**orders**

| id | customer_id | status |
|---|---|---|
| 101 | 5001 | CREATED |

**outbox_events**

| id | aggregate_id | event_type | payload | status |
|---|---|---|---|---|
| 1 | 101 | OrderCreated | JSON payload | NEW |

### Spring Boot example

```java
@Transactional
public void createOrder(Order order) {

    orderRepository.save(order);

    OutboxEvent event = new OutboxEvent();
    event.setAggregateId(order.getId());
    event.setEventType("OrderCreated");
    event.setPayload(toJson(order));
    event.setStatus("NEW");

    outboxRepository.save(event);
}
```

Both inserts succeed or fail together because they participate in the same local database transaction.

A background publisher processes pending events:

```java
@Scheduled(fixedDelay = 1000)
public void publishEvents() {

    List<OutboxEvent> events =
        outboxRepository.findPendingEvents();

    for (OutboxEvent event : events) {
        kafkaTemplate.send(
            "order-events",
            event.getPayload()
        );

        event.setStatus("PUBLISHED");
        outboxRepository.save(event);
    }
}
```

This is simplified illustrative code. Production implementations need atomic claiming or locking, publisher error handling, event ordering where required, and safe handling of a crash after Kafka accepts an event but before the Outbox row is marked as published.

### Outbox implementation approaches

**1. Polling publisher**

- Periodically queries unpublished Outbox records.
- Publishes them to Kafka.
- Marks successfully published records.
- Simple to implement, but polling adds database load and publishing delay.

**2. CDC (Change Data Capture)**

- Reads database changes from the transaction log.
- Publishes Outbox records to Kafka.
- Often implemented using Debezium and Kafka Connect.
- Reduces the need for application-level polling.

### Important point

The Outbox pattern normally provides at-least-once event delivery, not automatic exactly-once business processing. Consumers must handle duplicate events safely.

**When to use?**

Use Outbox when a service must reliably update its database and publish an event without losing events due to a dual-write failure.

---

## 5. Inbox Pattern

### What is the Inbox pattern?

The Inbox pattern prevents a consumer from processing the same event multiple times.

Message brokers such as Kafka may deliver a message more than once, especially when a consumer processes a message but fails before committing its offset.

Without duplicate protection, a consumer might execute the same business operation repeatedly.

### Example

Suppose a Payment Service receives this event:

```json
{
  "eventId": "EVT-101",
  "orderId": 101,
  "amount": 5000
}
```

If the same event arrives twice, the service must not charge the customer twice.

### Architecture

```text
                Kafka
                  |
                  v
             Event Consumer
                  |
                  v
             Inbox Table
                  |
           Check Event ID
                  |
          +-------+-------+
          |               |
       Already         New Event
       Processed           |
          |                v
          |          Process Business
          |             Logic
          |                |
          |                v
          |          Save Result
          |                |
          +----------------+
                  |
                  v
             Commit Offset
```

### Example Inbox table

| event_id | consumer_name | processed_at |
|---|---|---|
| EVT-101 | payment-service | Timestamp |
| EVT-102 | payment-service | Timestamp |

A unique constraint on the event identity and consumer identity prevents duplicate processing.

### Spring Boot example

```java
@Transactional
public void processPayment(OrderCreatedEvent event) {

    if (inboxRepository.existsByEventId(event.getEventId())) {
        return;
    }

    paymentService.charge(event.getOrderId());

    inboxRepository.save(
        new InboxEvent(event.getEventId())
    );
}
```

In production, the business update and Inbox insertion must occur in the same database transaction. A unique constraint should enforce deduplication even when multiple consumer instances process the same event concurrently.

### Outbox vs Inbox

| Feature | Outbox | Inbox |
|---|---|---|
| Purpose | Reliable event publishing | Duplicate event prevention |
| Used by | Producer | Consumer |
| Stores | Events to publish | Events already processed |
| Solves | Dual-write problem | Duplicate processing |
| Typical storage | Producer database | Consumer database |

### When to use

Use Inbox when processing messages from Kafka, RabbitMQ, or other brokers where duplicate delivery is possible.

---

## 6. CQRS (Command Query Responsibility Segregation)

### What is CQRS?

CQRS separates operations that modify data from operations that read data.

- **Command:** Changes application state.
- **Query:** Reads application state.

Traditional architecture often uses the same model for both reads and writes.

CQRS allows separate models optimized for each operation.

### Traditional architecture

```text
          Application
               |
               v
         Service Layer
               |
               v
            Database
          /         \
       Write        Read
```

### CQRS architecture

```text
             Application
                  |
          +-------+-------+
          |               |
          v               v
      Command Side    Query Side
          |               |
          v               v
     Write Model      Read Model
          |               |
          v               v
      Write DB        Read DB
          |               ^
          |               |
          +---- Events ---+
```

### Example: Telecom Governance Platform

Suppose a platform manages thousands of compliance controls and operational metrics.

The write side handles:

- Creating compliance controls.
- Updating control status.
- Recording audit decisions.
- Assigning control owners.

The read side handles:

- Compliance dashboards.
- Control status reports.
- Aggregated metrics.
- Search and filtering.
- Management reports.

The write model can be normalized to maintain data integrity. The read model can be denormalized and optimized for dashboard queries.

### Command example

```java
public record UpdateControlStatusCommand(
    Long controlId,
    String status
) {}
```

```java
@Service
public class ControlCommandService {

    @Transactional
    public void updateStatus(
        UpdateControlStatusCommand command
    ) {
        Control control = repository
            .findById(command.controlId())
            .orElseThrow();

        control.setStatus(command.status());
    }
}
```

### Query example

```java
public record ControlSummary(
    Long controlId,
    String name,
    String status
) {}
```

```java
@Service
public class ControlQueryService {

    public List<ControlSummary> getControls() {
        return queryRepository.findControlSummaries();
    }
}
```

### Advantages

- Independent read and write optimization.
- Read-heavy systems can scale query infrastructure separately.
- Query models can be designed for dashboards and reporting.
- Complex read queries need not complicate the write model.

### Disadvantages

- More architectural complexity.
- Data synchronization is required when separate stores are used.
- Read models can become eventually consistent.
- More infrastructure and operational overhead.

### CQRS vs CRUD

| CRUD | CQRS |
|---|---|
| Same model commonly handles reads and writes | Separate command and query models |
| Simpler architecture | More complex architecture |
| Suitable for ordinary applications | Useful for complex read/write workloads |
| Often uses one database model | Can use separate read/write stores |

**Important:** CQRS does not require separate databases or event sourcing. It can begin with separate application models using the same database.

---

## 7. Event Sourcing

### What is Event Sourcing?

Event Sourcing stores changes to an entity as a sequence of events instead of storing only its latest state.

The current state is reconstructed by replaying those events.

### Traditional database approach

A bank account table stores the latest balance.

| account_id | balance |
|---|---:|
| 101 | 7000 |

We know the current balance, but the table alone does not show how it reached that value.

### Event Sourcing approach

Instead of storing only the current balance, we store events.

| Event ID | Event | Amount |
|---|---|---:|
| 1 | AccountOpened | 0 |
| 2 | MoneyDeposited | 10000 |
| 3 | MoneyWithdrawn | 2000 |
| 4 | MoneyWithdrawn | 1000 |

Current balance:

\[
10000 - 2000 - 1000 = 7000
\]

### Architecture

```text
             Client Request
                   |
                   v
              Command Handler
                   |
                   v
             Business Validation
                   |
                   v
              Event Store
                   |
             Stored Events
                   |
                   v
             Event Handlers
                   |
                   v
              Read Models
```

### Example events

```java
public record MoneyDeposited(
    String accountId,
    BigDecimal amount
) {}

public record MoneyWithdrawn(
    String accountId,
    BigDecimal amount
) {}
```

The event store maintains the sequence of events for each aggregate.

### Event Replay

Event replay means rebuilding the current state by processing historical events.

For example:

```text
AccountOpened
     |
     v
MoneyDeposited(10000)
     |
     v
MoneyWithdrawn(2000)
     |
     v
MoneyWithdrawn(1000)
     |
     v
Current Balance = 7000
```

### Snapshots

Replaying millions of events can be expensive.

A snapshot stores the state after a particular event sequence.

Example:

```text
Events 1 to 1000
       |
       v
    Snapshot
    Balance = 50000
       |
       v
Events 1001 to 1010
       |
       v
Current State
```

The application loads the snapshot and replays only subsequent events.

### Advantages

- Complete historical audit trail.
- Supports event replay.
- Useful for debugging and historical analysis.
- Enables multiple read models from the same event stream.

### Disadvantages

- More complex event and schema management.
- Event replay can be expensive.
- Event versioning and backward compatibility require care.
- Data correction requires additional events rather than casually editing history.
- Sensitive information requires careful retention and privacy design.

### CQRS vs Event Sourcing

| CQRS | Event Sourcing |
|---|---|
| Separates read and write models | Stores state changes as events |
| Can use ordinary relational tables | Requires an event store or equivalent event log |
| Does not require events | Events are the primary source of state |
| Can be used independently | Often combined with CQRS |

**Important:** CQRS and Event Sourcing are separate patterns. They are frequently combined but neither requires the other.

---

## 8. Strangler Pattern

### What is the Strangler Pattern?

The Strangler pattern is used to gradually migrate a legacy monolithic application into microservices.

Instead of replacing the entire monolith at once, new functionality is developed in separate services while existing functionality continues running in the monolith.

Over time, functionality is moved from the monolith to the new services.

### Architecture

```text
                 Client
                   |
                   v
              API Gateway
                   |
           +-------+-------+
           |               |
           v               v
       New Service      Legacy
       (Microservice)   Monolith
           |               |
           v               v
       New Database    Legacy DB
```

Initially, most requests go to the monolith.

As services are extracted, the gateway routes corresponding requests to the new services.

Eventually, the monolith can be retired.

### Example

Suppose an enterprise telecom platform is built as a monolith.

Initially, it contains:

- User management.
- Compliance management.
- Reporting.
- Notification management.

Migration strategy:

1. Extract Notification Service.
2. Route notification requests to the new service.
3. Extract Reporting Service.
4. Migrate reporting data and functionality.
5. Extract Compliance Service.
6. Gradually retire the old monolithic modules.

### Advantages

- Lower migration risk.
- No need for a complete rewrite.
- Business functionality remains available during migration.
- Teams can migrate one domain at a time.

### Disadvantages

- Temporary coexistence of monolith and microservices.
- Data synchronization becomes challenging.
- Routing and integration complexity.
- Legacy dependencies may remain for a long time.

**When to use?**

Use the Strangler pattern when modernizing a large legacy application without disrupting existing business operations.

---

## 9. API Composition Pattern

### What is API Composition?

API Composition combines data from multiple microservices to produce one response.

Instead of asking the client to call multiple services, an API Composer or aggregation layer collects data and returns a combined response.

### Example

A dashboard needs:

- Order information.
- Payment information.
- Customer information.

Without API Composition:

```text
Frontend
   |
   +----> Order Service
   |
   +----> Payment Service
   |
   +----> Customer Service
```

The frontend must coordinate multiple API calls.

With API Composition:

```text
                Frontend
                   |
                   v
              API Composer
              /     |     \
             v      v      v
          Order  Payment Customer
          Service Service Service
              \     |     /
                   |
                   v
             Combined Response
```

### Example response

```json
{
  "orderId": 101,
  "customerName": "John",
  "orderStatus": "CONFIRMED",
  "paymentStatus": "SUCCESS"
}
```

### Spring Boot example

```java
@Service
public class DashboardService {

    public DashboardResponse getDashboard(Long orderId) {

        OrderResponse order =
            orderClient.getOrder(orderId);

        PaymentResponse payment =
            paymentClient.getPayment(orderId);

        CustomerResponse customer =
            customerClient.getCustomer(
                order.getCustomerId()
            );

        return new DashboardResponse(
            order,
            payment,
            customer
        );
    }
}
```

For independent requests, parallel execution can reduce latency, but the implementation must use bounded concurrency, timeouts, and controlled failure handling.

### Advantages

- Reduces frontend complexity.
- Provides a unified response.
- Hides internal service boundaries from clients.
- Useful for dashboards and composite views.

### Disadvantages

- Additional network calls.
- Increased response latency if calls are sequential.
- Failure in one dependency can affect the combined response.
- Large aggregators can become tightly coupled to multiple services.

### API Composition vs CQRS

- API Composition combines data at request time.
- CQRS maintains separate read and write models.
- CQRS can use API Composition, but they solve different problems.

---

## 10. Bulkhead Pattern

### What is the Bulkhead pattern?

The Bulkhead pattern isolates resources so that failure or overload in one component does not affect the entire application.

The concept comes from ships: compartments prevent flooding in one area from sinking the entire vessel.

In microservices, bulkheads can isolate:

- Thread pools.
- Connection pools.
- Request concurrency.
- External service dependencies.
- Work queues.

### Example

Suppose an application calls three external services:

- Payment Service.
- Notification Service.
- Reporting Service.

If Reporting Service becomes very slow, it should not consume all application threads and block payment requests.

### Architecture

```text
                 Application
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Payment     Notification  Reporting
       Pool          Pool         Pool
          |           |           |
          v           v           v
      Payment     Notification  Reporting
       Service      Service      Service
```

Each dependency has isolated resources.

### Spring Boot example using Resilience4j

```yaml
resilience4j:
  thread-pool-bulkhead:
    instances:
      reportingService:
        core-thread-pool-size: 5
        max-thread-pool-size: 10
        queue-capacity: 20
```

```java
@Bulkhead(
    name = "reportingService",
    type = Bulkhead.Type.THREADPOOL
)
public CompletableFuture<String> generateReport() {

    return CompletableFuture.completedFuture(
        reportingClient.generateReport()
    );
}
```

Resilience4j also supports semaphore-based bulkheads, which limit concurrent calls without creating a dedicated thread pool.

### Advantages

- Prevents resource exhaustion.
- Isolates failures.
- Protects critical operations.
- Improves overall system resilience.

**Interview point:** A bulkhead limits how much one dependency can consume. A circuit breaker stops calls to an unhealthy dependency. They solve related but different problems.

---

## 11. Circuit Breaker Pattern

### What is the Circuit Breaker pattern?

A Circuit Breaker prevents repeated calls to a service that is failing or responding slowly.

Without a circuit breaker, repeated requests to an unhealthy downstream service can exhaust threads, connections, and other resources.

The circuit breaker temporarily blocks calls and allows the dependency time to recover.

### Three states

**1. Closed**

- Requests are allowed.
- Failures are monitored.
- The circuit opens when configured failure conditions are met.

**2. Open**

- Requests are rejected immediately.
- The application may return a fallback response.
- No normal call is made to the failing dependency.

**3. Half-Open**

- A limited number of trial requests are allowed.
- If they succeed, the circuit closes.
- If they fail, the circuit opens again.

### Architecture

```text
          Application
               |
               v
         Circuit Breaker
               |
       +-------+-------+
       |       |       |
       v       v       v
     Closed  Open   Half-Open
       |       |       |
       v       |       v
    Service   Block   Trial Calls
       |               |
       +---------------+
```

### Spring Boot example

```java
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
public String processPayment() {

    return paymentClient.processPayment();
}

public String paymentFallback(
    Exception exception
) {
    return "Payment service temporarily unavailable";
}
```

### Configuration example

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        sliding-window-size: 10
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
```

### Important concepts

- Failure rate.
- Slow-call rate.
- Sliding window.
- Minimum number of calls.
- Open-state wait duration.
- Half-open trial calls.
- Fallback behavior.

A fallback must not falsely report a critical operation as successful. For example, a payment fallback should not return a successful payment confirmation if the payment result is unknown.

### When to use?

Use Circuit Breaker when calling remote dependencies that can fail or become slow.

---

## 12. Retry Pattern

### What is the Retry pattern?

The Retry pattern automatically attempts an operation again when a temporary failure occurs.

Examples:

- Temporary network failure.
- HTTP 503 response.
- Database connection interruption.
- Temporary broker unavailability.

### Basic flow

```text
        Call External Service
                 |
                 v
              Success?
              /     \
            Yes      No
             |        |
             v        v
          Return   Retry?
                    /  \
                  Yes   No
                   |     |
                   v     v
                Wait   Return
                   |
                   v
             Call Again
```

### Retry strategies

**1. Fixed delay**

Retry after the same delay each time.

```text
Attempt 1 -> Failure
Wait 2 seconds
Attempt 2 -> Failure
Wait 2 seconds
Attempt 3
```

**2. Exponential backoff**

Increase the delay after each failure.

\[
delay = initialDelay \times 2^{attempt}
\]

Example:

```text
Attempt 1 -> Wait 1 second
Attempt 2 -> Wait 2 seconds
Attempt 3 -> Wait 4 seconds
Attempt 4 -> Wait 8 seconds
```

**3. Exponential backoff with jitter**

Add randomness to avoid many clients retrying simultaneously.

```text
Delay = Random value within calculated backoff range
```

### Spring Boot example

```java
@Retry(
    name = "inventoryService",
    fallbackMethod = "inventoryFallback"
)
public String reserveInventory() {

    return inventoryClient.reserve();
}
```

```yaml
resilience4j:
  retry:
    instances:
      inventoryService:
        max-attempts: 3
        wait-duration: 1s
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
```

### Important retry rules

- Retry only transient failures.
- Do not retry validation errors blindly.
- Do not retry every HTTP 4xx response.
- Use bounded retry attempts.
- Use backoff and jitter.
- Set an overall deadline.
- Ensure operations are idempotent before retrying.
- Avoid retry storms.

### Retry vs Circuit Breaker

| Retry | Circuit Breaker |
|---|---|
| Attempts an operation again | Blocks calls to an unhealthy dependency |
| Useful for temporary failures | Useful for sustained failures |
| Can increase traffic | Reduces traffic |
| Has bounded attempts | Has closed/open/half-open states |

---

## 13. Timeout Pattern

### What is a timeout?

A timeout defines the maximum time an application waits for an operation to complete.

Without timeouts, a service may wait indefinitely for an unresponsive dependency.

This can consume threads and connections and eventually cause resource exhaustion.

### Example

Suppose Order Service calls Payment Service.

```text
Order Service
      |
      | Request
      v
Payment Service
      |
      | No Response
      |
      X Timeout after 3 seconds
      |
      v
Order Service handles failure
```

### Types of timeouts

| Timeout | Meaning |
|---|---|
| Connection timeout | Maximum time to establish a connection |
| Read timeout | Maximum time waiting for response data |
| Write timeout | Maximum time allowed to send request data |
| Request timeout | Maximum time for the complete request |
| Database query timeout | Maximum time allowed for a database query |
| Overall deadline | Maximum allowed duration across the complete workflow |

### Spring Boot example

Using `RestClient` with a configured JDK HTTP client:

```java
@Bean
RestClient restClient() {

    HttpClient httpClient = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(2))
        .build();

    JdkClientHttpRequestFactory factory =
        new JdkClientHttpRequestFactory(httpClient);

    factory.setReadTimeout(Duration.ofSeconds(3));

    return RestClient.builder()
        .requestFactory(factory)
        .build();
}
```

The exact timeout options depend on the HTTP client implementation. Configure write and overall request deadlines separately where supported.

### Best practices

- Configure connection and response timeouts.
- Use shorter downstream deadlines than the overall caller deadline.
- Propagate deadlines across service calls where possible.
- Avoid unlimited waiting.
- Combine timeouts with circuit breakers and bulkheads.

**Important:** A timeout does not guarantee that the remote operation was cancelled. The remote service might have completed the operation even though the caller stopped waiting. This is why idempotency is important.

---

## 14. Rate Limiter

### What is a Rate Limiter?

A Rate Limiter controls how many requests a client or user can make within a specified time period.

It protects APIs and backend services from excessive traffic.

### Example

Suppose an API allows:

```text
100 requests per user per minute
```

If a user sends 101 requests in that period, the additional request can be rejected or delayed according to the configured policy.

### Common algorithms

**1. Fixed Window Counter**

Counts requests within fixed time windows.

Example:

```text
10:00:00 to 10:00:59 -> 100 requests
10:01:00 to 10:01:59 -> 100 requests
```

Simple but can allow bursts around window boundaries.

**2. Sliding Window Log**

Stores request timestamps and counts requests within the most recent time window.

More precise, but can require more storage.

**3. Sliding Window Counter**

Uses current and previous window counts with weighting to approximate a sliding window.

**4. Token Bucket**

Tokens are added at a fixed rate. Each request consumes one token.

If tokens are available, the request is allowed. Otherwise, it is rejected or delayed.

**5. Leaky Bucket**

Requests enter a queue and are processed at a controlled rate. It smooths traffic but may add queueing latency.

### Token Bucket example

```text
Capacity = 10 tokens
Refill rate = 2 tokens/second

Request 1 -> Allowed
Request 2 -> Allowed
...
Request 10 -> Allowed
Request 11 -> Rejected
```

After one second, approximately two tokens are replenished, subject to bucket capacity.

### Spring Boot implementation options

- Bucket4j.
- Redis-based distributed rate limiting.
- Spring Cloud Gateway RequestRateLimiter.
- API Gateway rate-limiting policies.

### Example using Spring Cloud Gateway

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/api/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
```

This is an illustrative configuration; a production gateway also needs an appropriate key resolver and Redis configuration.

### Rate Limiter vs Throttling

- Rate limiting defines the allowed request rate.
- Throttling controls or slows traffic when demand exceeds the permitted capacity.

In practice, API gateways may reject excess requests, queue them, or delay them depending on the implementation.

### HTTP status code

`429 Too Many Requests` is commonly returned when a client exceeds its rate limit.

---

## 15. Idempotent Consumer

### What is an idempotent consumer?

An idempotent consumer processes the same message multiple times without producing duplicate business effects.

This is essential in distributed messaging because message brokers can deliver messages more than once.

### Example

Suppose Payment Service receives:

```json
{
  "eventId": "EVT-1001",
  "orderId": 101,
  "amount": 5000
}
```

If the event is delivered three times, the customer must still be charged only once.

### Architecture

```text
                Kafka
                  |
                  v
             Consumer
                  |
                  v
            Check Event ID
                  |
          +-------+-------+
          |               |
      Already Seen      New Event
          |               |
          v               v
       Ignore         Process Payment
                          |
                          v
                     Save Event ID
```

### Implementation approaches

**1. Processed-message table**

Store each processed event ID.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP
);
```

**2. Unique database constraint**

Use a unique business key or event ID to prevent duplicate inserts or operations.

**3. Idempotency key**

For payment APIs, the client can send a unique key for each logical operation.

```http
POST /api/payments
Idempotency-Key: order-101-payment
```

The server stores the result associated with the key and returns the existing result for repeated requests.

**4. Naturally idempotent operations**

An operation such as setting a status to `APPROVED` can be idempotent if repeated execution does not create additional effects.

An operation such as incrementing a balance is not automatically idempotent.

### Kafka example

```java
@KafkaListener(topics = "order-events")
public void consume(OrderCreatedEvent event) {

    paymentService.processOnce(event);
}
```

The `processOnce` method should use a database transaction and a unique event identity to ensure that the business effect and deduplication record are committed atomically.

### Important distinction

- Idempotent API: repeated requests with the same logical identity produce the same intended effect.
- Idempotent consumer: repeated delivery of the same message does not duplicate business processing.
- Exactly-once processing: a broader guarantee that requires carefully defined boundaries and coordination; Kafka's exactly-once features do not automatically make external database or payment operations exactly once.

---

## 16. Distributed Locks

### What is a distributed lock?

A distributed lock ensures that only one process or service instance performs a particular critical operation at a time across multiple machines.

A normal Java `synchronized` block protects threads within one JVM. It cannot coordinate multiple application instances.

### Example

Suppose three Order Service instances run behind a load balancer.

All three instances receive requests to process the same scheduled billing job.

Without distributed coordination, the billing operation might execute three times.

A distributed lock helps ensure that only one instance owns the lock at a time.

### Architecture

```text
       Order Service Instance 1
       Order Service Instance 2
       Order Service Instance 3
                  |
                  v
             Redis Lock
                  |
          +-------+-------+
          |               |
        Owner          Rejected
          |
          v
    Execute Critical Job
          |
          v
       Release Lock
```

### Redis distributed lock

A common basic approach is:

```redis
SET lock:billing-job unique-token NX PX 30000
```

Explanation:

- `SET` creates the key.
- `NX` creates it only if it does not exist.
- `PX 30000` gives it a 30-second expiration.
- `unique-token` identifies the lock owner.

If the command succeeds, the caller acquired the lock.

### Safe lock release

Never release a lock by blindly deleting its key.

The lock might have expired and been acquired by another process. A previous owner must not delete the new owner's lock.

Use an atomic compare-and-delete operation:

```lua
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

### Problems with distributed locks

**1. Lock expiration**

The operation may take longer than the lock's TTL.

Another process could acquire the lock while the original process is still running.

**2. Network failure**

A process might acquire a lock but lose connectivity before releasing it.

**3. Process crash**

A crashed process cannot release the lock normally.

A TTL helps prevent permanent locks.

**4. Stale lock holder**

A paused process might resume after its lock expires and another process acquires the lock.

The original process must not be allowed to perform an unsafe write.

### Fencing tokens

A fencing token is a monotonically increasing number assigned whenever a new lock is acquired.

The protected resource rejects operations carrying an older token.

Example:

```text
Instance A acquires token 10
Instance A pauses

Instance B acquires token 11
Instance B updates resource

Instance A resumes with token 10
Resource rejects token 10
```

Fencing tokens help protect against stale lock holders, provided the resource being modified validates the tokens.

### Distributed lock implementation options

- Redis with a carefully designed locking protocol.
- Redisson.
- ZooKeeper.
- Database-based locks.
- Consul sessions.

### When to use

Use distributed locks for operations requiring cross-instance coordination, such as:

- Scheduled job coordination.
- Preventing duplicate resource processing.
- Coordinating maintenance tasks.
- Protecting certain shared resources.

Do not use distributed locks unnecessarily. For many business operations, database unique constraints, optimistic locking, atomic updates, or idempotency provide simpler and safer protection.

---

# 17. How These Patterns Work Together

Real enterprise applications often combine several distributed patterns.

### Example: Telecom Governance Platform

Suppose a platform has the following microservices:

- Control Service.
- Compliance Service.
- Notification Service.
- Reporting Service.
- Audit Service.

A user updates a compliance control.

### End-to-end architecture

```text
                   Frontend
                      |
                      v
                 API Gateway
                      |
                      v
                Control Service
                      |
                Local Transaction
                 /          \
                v            v
          Control Table  Outbox Table
                             |
                             v
                       Kafka Publisher
                             |
                             v
                           Kafka
                             |
              +--------------+--------------+
              |              |              |
              v              v              v
        Compliance      Notification     Audit
         Service          Service        Service
              |
              v
        Inbox / Deduplication
              |
              v
        Update Local Database
              |
              v
        Publish Result Event
              |
              v
       Reporting Read Model
```

### Patterns used

| Requirement | Pattern |
|---|---|
| Reliable database update and event publishing | Outbox |
| Duplicate message prevention | Inbox / Idempotent Consumer |
| Multi-service business workflow | Saga |
| Complex workflow coordination | Saga Orchestration |
| Independent event-based coordination | Saga Choreography |
| Separate dashboards and write models | CQRS |
| Historical state tracking | Event Sourcing |
| Gradual migration from legacy application | Strangler |
| Combine information from multiple services | API Composition |
| Isolate downstream resource consumption | Bulkhead |
| Stop calls to unhealthy services | Circuit Breaker |
| Recover from temporary failures | Retry |
| Prevent indefinite waiting | Timeout |
| Control incoming traffic | Rate Limiter |
| Coordinate operations across instances | Distributed Lock |

---

# 18. Important Pattern Combinations and Differences

### Bulkhead + Circuit Breaker + Retry + Timeout

These patterns work together to protect remote service calls.

```text
             Incoming Request
                    |
                    v
                 Timeout
                    |
                    v
                  Retry
                    |
                    v
             Circuit Breaker
                    |
                    v
                 Bulkhead
                    |
                    v
             External Service
```

The exact execution order depends on the configured decorators and framework integration.

- Timeout limits waiting time.
- Retry handles eligible temporary failures.
- Circuit Breaker stops calls when a dependency is unhealthy.
- Bulkhead limits resource consumption.

**Warning:** Aggressive retries can increase load on an unhealthy dependency. Always combine bounded retries with deadlines and appropriate circuit-breaker behavior.

### Outbox + Inbox + Idempotent Consumer

These patterns provide reliable event-driven processing.

```text
Producer Service
      |
      v
Database + Outbox
      |
      v
Kafka
      |
      v
Consumer Service
      |
      v
Inbox / Deduplication
      |
      v
Business Transaction
```

- Outbox prevents losing events between a database commit and event publication.
- Inbox records processed event identities.
- Idempotent consumer logic prevents duplicate business effects.

### Saga + Outbox

Saga coordinates a multi-service business transaction.

Outbox reliably publishes each service's Saga events or commands.

Together, they provide a robust foundation for distributed workflows.

---

# 19. Interview Questions and Answers

### Q1. What is the Saga pattern?

Saga is a distributed transaction pattern where a business transaction is divided into multiple local transactions. If a step fails, compensating transactions reverse the effects of previously completed steps.

### Q2. What is the difference between Saga choreography and orchestration?

Choreography uses events, and services independently react to them. Orchestration uses a central coordinator that controls the workflow and compensation.

### Q3. What problem does the Outbox pattern solve?

It solves the dual-write problem. Business data and the event are stored in the same local database transaction, and a separate publisher sends the event to the message broker.

### Q4. Does the Outbox pattern guarantee exactly-once event delivery?

No. An event can be published more than once if the publisher crashes after publishing but before marking the record as published. Consumers must support idempotent processing.

### Q5. What is the Inbox pattern?

Inbox stores processed event identities in the consumer's database. It helps prevent the same event from producing duplicate business effects.

### Q6. What is CQRS?

CQRS separates commands that change state from queries that read state. It allows independent optimization and scaling of read and write workloads.

### Q7. Is CQRS the same as Event Sourcing?

No. CQRS separates read and write responsibilities. Event Sourcing stores state changes as an append-only event history. They can be used independently or together.

### Q8. What is the Strangler pattern?

It is a gradual modernization approach where functionality is migrated from a legacy monolith to microservices incrementally, often using a gateway or routing layer.

### Q9. What is API Composition?

API Composition combines responses from multiple microservices into a single response for a client.

### Q10. What is the Bulkhead pattern?

Bulkhead isolates resources such as thread pools and connection pools so that failure or overload in one dependency does not affect other operations.

### Q11. What is the difference between Bulkhead and Circuit Breaker?

Bulkhead limits resource consumption. Circuit Breaker prevents calls to a dependency that is failing or slow.

### Q12. What is the difference between Retry and Circuit Breaker?

Retry attempts an operation again after an eligible failure. Circuit Breaker stops calls when the dependency is considered unhealthy.

### Q13. Why are timeouts important?

Timeouts prevent application threads and connections from waiting indefinitely for an unresponsive dependency.

### Q14. What is exponential backoff?

It increases the delay between retry attempts, reducing pressure on an unhealthy dependency.

### Q15. Why is jitter used with retries?

Jitter adds randomness to retry delays so that many clients do not retry at exactly the same time.

### Q16. What is a Rate Limiter?

It restricts the number of requests accepted from a client or user within a time window to protect backend resources.

### Q17. What is an idempotent consumer?

An idempotent consumer ensures that processing the same message repeatedly does not create duplicate business effects.

### Q18. Why is `synchronized` insufficient for distributed locking?

Because Java synchronization works only within a single JVM. Multiple application instances require coordination through a shared system such as Redis, a database, or ZooKeeper.

### Q19. What happens if a Redis lock expires while the original process is still running?

Another process may acquire the lock. The original process can become a stale lock holder. Fencing tokens or resource-level concurrency checks help prevent stale writes.

### Q20. Can we guarantee exactly-once processing in a microservices architecture?

Exactly-once behavior across independent databases, brokers, and external systems is difficult. In practice, systems combine durable messaging, transactional boundaries, idempotency, deduplication, and reconciliation to achieve effectively-once business outcomes within defined boundaries.

---

# 20. Quick Revision Cheat Sheet

| Pattern | One-line explanation |
|---|---|
| Saga | Manages multi-service transactions using local transactions and compensation |
| Choreography | Services coordinate through events without a central controller |
| Orchestration | Central coordinator controls the distributed workflow |
| Outbox | Saves business data and outgoing events in one database transaction |
| Inbox | Tracks incoming events to prevent duplicate processing |
| CQRS | Separates read and write models |
| Event Sourcing | Stores state changes as events |
| Strangler | Gradually replaces a legacy monolith |
| API Composition | Combines data from multiple services |
| Bulkhead | Isolates resource consumption |
| Circuit Breaker | Stops calls to an unhealthy dependency |
| Retry | Reattempts eligible failed operations |
| Timeout | Limits how long an operation can wait |
| Rate Limiter | Controls request frequency |
| Idempotent Consumer | Prevents duplicate business effects |
| Distributed Lock | Coordinates exclusive access across instances |

## 21. SDE-2 Practical Checklist

You should be able to explain and implement the following:

- [ ] Explain Saga with a real business example.
- [ ] Compare choreography and orchestration.
- [ ] Explain compensating transactions.
- [ ] Implement an Outbox table with Spring Boot and JPA.
- [ ] Explain polling publishers versus CDC with Debezium.
- [ ] Implement duplicate-message protection with an Inbox table.
- [ ] Explain CQRS with separate command and query services.
- [ ] Differentiate CQRS from Event Sourcing.
- [ ] Explain event replay and snapshots.
- [ ] Explain gradual monolith migration using the Strangler pattern.
- [ ] Implement API Composition using Spring Boot service clients.
- [ ] Configure Resilience4j Bulkhead.
- [ ] Configure Circuit Breaker and fallback methods.
- [ ] Implement Retry with exponential backoff and jitter.
- [ ] Configure connection and read timeouts.
- [ ] Implement API rate limiting using Redis or Bucket4j.
- [ ] Explain idempotency keys and unique database constraints.
- [ ] Explain distributed locks and safe lock release.
- [ ] Explain lock expiration and fencing tokens.
- [ ] Combine Outbox, Inbox, Kafka, and idempotent consumers in one architecture.
- [ ] Explain how distributed tracing helps debug failures across services.

**Most important interview takeaway:** Distributed patterns are not isolated solutions. In a production microservices architecture, we combine them to handle partial failures, duplicate messages, unreliable networks, data consistency, resource exhaustion, and gradual system evolution.


# 10.5 Resilience Engineering

Resilience Engineering is the practice of designing applications and distributed systems that continue operating when individual components fail, become slow, or experience unexpected conditions.

In microservices architecture, failures are normal because services depend on networks, databases, message brokers, external APIs, and infrastructure.

A resilient system should:

- Detect failures quickly.
- Prevent failures from spreading.
- Recover from temporary failures.
- Continue providing critical functionality.
- Degrade gracefully when dependencies are unavailable.
- Recover automatically when possible.
- Provide visibility into failures and recovery.

## 1. Resilience4j

### What is Resilience4j?

Resilience4j is a lightweight fault-tolerance library for Java applications.

It provides mechanisms to make Spring Boot microservices more resilient when communicating with external services.

It is commonly used for:

- Retry.
- Circuit Breaker.
- Bulkhead.
- Rate Limiter.
- Time Limiter.
- Cache.

It is designed around functional decorators and integrates with Spring Boot and Spring Cloud.

### Why do we need Resilience4j?

Suppose an Order Service calls Payment Service.

If Payment Service becomes unavailable, Order Service may repeatedly attempt requests.

This can cause:

- Thread exhaustion.
- Increased response time.
- Connection pool exhaustion.
- Cascading failures.
- Increased load on an already unhealthy service.

Resilience4j helps control these situations.

### Resilience4j architecture

```text
              Order Service
                    |
                    v
             Resilience4j
                    |
       +------------+------------+
       |            |            |
       v            v            v
    Retry       Circuit       Bulkhead
                Breaker
       |            |            |
       +------------+------------+
                    |
                    v
              Payment Service
```

### Main modules

| Module | Purpose |
|---|---|
| Retry | Reattempt failed operations |
| Circuit Breaker | Stop calls to unhealthy dependencies |
| Bulkhead | Limit concurrent resource consumption |
| Rate Limiter | Restrict request frequency |
| Time Limiter | Limit execution time for supported asynchronous operations |
| Cache | Cache results of function calls |

### Maven dependency

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

Use a compatible Resilience4j release and manage dependency versions through an appropriate BOM or Spring Boot dependency management.

### Important annotations

```java
@Retry(name = "paymentService")
@CircuitBreaker(name = "paymentService")
@Bulkhead(name = "paymentService")
@RateLimiter(name = "paymentService")
@TimeLimiter(name = "paymentService")
```

These annotations apply resilience policies to methods through framework integration.

**Important:** Spring proxy-based annotations generally require calls to pass through the Spring proxy. Calling an annotated method from another method within the same class (self-invocation) can bypass the advice.

---

## 2. Retry Configuration

### What is Retry?

Retry automatically attempts an operation again when it fails due to a temporary problem.

Examples:

- Temporary network failure.
- HTTP 503 Service Unavailable.
- Database connection interruption.
- Temporary external API unavailability.
- Broker communication failure.

### Basic retry flow

```text
       Call Payment Service
                |
                v
             Success?
             /     \
           Yes      No
            |        |
            v        v
          Return   Retry Allowed?
                    /       \
                  Yes        No
                   |          |
                   v          v
                 Wait       Return Error
                   |
                   v
             Call Again
```

### Retry strategies

**1. Fixed delay**

Every retry waits for the same amount of time.

```text
Attempt 1 -> Failure
Wait 2 seconds
Attempt 2 -> Failure
Wait 2 seconds
Attempt 3
```

**2. Exponential backoff**

The delay increases after each failure.

\[
delay = initialDelay \times multiplier^{attempt}
\]

Example:

```text
Attempt 1 -> Wait 1 second
Attempt 2 -> Wait 2 seconds
Attempt 3 -> Wait 4 seconds
Attempt 4 -> Wait 8 seconds
```

**3. Exponential backoff with jitter**

Randomness is added to the delay so that multiple application instances do not retry simultaneously.

This helps prevent a retry storm.

### Resilience4j configuration

```yaml
resilience4j:
  retry:
    instances:
      paymentService:
        max-attempts: 3
        wait-duration: 1s
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
```

Here:

- `max-attempts: 3` means three total attempts, including the initial call.
- `wait-duration: 1s` defines the initial wait.
- `enable-exponential-backoff` enables increasing delays.
- `exponential-backoff-multiplier: 2` doubles the delay.

### Spring Boot implementation

```java
@Service
public class PaymentClientService {

    @Retry(
        name = "paymentService",
        fallbackMethod = "paymentFallback"
    )
    public String processPayment() {

        return restClient.post()
            .uri("/api/payments")
            .retrieve()
            .body(String.class);
    }

    public String paymentFallback(Exception ex) {
        return "Payment service temporarily unavailable";
    }
}
```

This is illustrative. Configure the HTTP client with connection and response timeouts, and classify which exceptions are retryable.

### Retry exception configuration

Not every failure should be retried.

```yaml
resilience4j:
  retry:
    instances:
      paymentService:
        max-attempts: 3
        wait-duration: 1s
        retry-exceptions:
          - java.io.IOException
        ignore-exceptions:
          - com.example.exception.InvalidPaymentException
```

Typical retry decisions:

| Failure | Retry? |
|---|---|
| Temporary network error | Usually yes |
| HTTP 503 | Often yes |
| HTTP 429 | Sometimes, respecting `Retry-After` |
| HTTP 400 | Usually no |
| HTTP 401 | Usually no without correcting credentials |
| Business validation failure | No |
| Duplicate payment request | Only with idempotency protection |

### Important production considerations

- Set a maximum number of attempts.
- Use exponential backoff and jitter.
- Configure an overall deadline.
- Retry only transient errors.
- Ensure operations are idempotent.
- Avoid retrying at every layer simultaneously.
- Monitor retry count and retry success rate.

**Interview answer:**

I use Resilience4j Retry for temporary failures such as network interruptions or service unavailability. I configure bounded attempts, exponential backoff, and jitter. For operations such as payments, I also ensure idempotency so that retries do not create duplicate business transactions.

---

## 3. Circuit Breaker States

### What is Circuit Breaker?

Circuit Breaker prevents repeated calls to an unhealthy downstream service.

It monitors failures and temporarily stops requests when the failure rate or slow-call rate crosses a configured threshold.

### Three main states

**1. CLOSED**

- Requests are allowed.
- Failures and slow calls are monitored.
- The circuit opens when configured conditions are met.

**2. OPEN**

- Normal calls are rejected immediately.
- The downstream service is not called.
- A fallback may be executed.
- The circuit waits for a configured duration before allowing trial requests.

**3. HALF_OPEN**

- A limited number of trial requests are allowed.
- If the required success conditions are met, the circuit closes.
- If the failure conditions are met, it opens again.

### State transition diagram

```text
             CLOSED
                |
        Failure threshold
          is exceeded
                |
                v
              OPEN
                |
          Wait duration
                |
                v
            HALF_OPEN
             /      \
       Success      Failure
          |            |
          v            v
        CLOSED        OPEN
```

### Resilience4j configuration

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 10
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 3
```

Explanation:

| Property | Meaning |
|---|---|
| sliding-window-type | Count-based or time-based failure window |
| sliding-window-size | Number of calls or time window size |
| minimum-number-of-calls | Minimum calls before calculating failure rate |
| failure-rate-threshold | Percentage of failures required to open circuit |
| wait-duration-in-open-state | Time before transitioning to half-open |
| permitted-number-of-calls-in-half-open-state | Number of trial calls |

### Example

Suppose:

- Sliding window size = 10 calls.
- Minimum calls = 5.
- Failure threshold = 50%.

If the configured failure calculation reaches 50% or more after the minimum number of calls, the circuit opens.

### Spring Boot implementation

```java
@Service
public class PaymentService {

    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "fallback"
    )
    public String processPayment() {

        return paymentClient.process();
    }

    public String fallback(Exception ex) {

        return "Payment service is temporarily unavailable";
    }
}
```

### Important concepts

- Failure rate.
- Slow-call rate.
- Sliding window.
- Minimum number of calls.
- Open-state duration.
- Half-open trial calls.
- Automatic recovery.

A circuit breaker is not a replacement for timeouts. A request that hangs indefinitely may never produce a failure quickly enough for the circuit breaker to react.

**Interview question: What happens when a circuit breaker is OPEN?**

The circuit breaker rejects normal calls without invoking the downstream service. The application can return a controlled fallback response or report that the dependency is unavailable.

---

## 4. Bulkhead Isolation

### What is Bulkhead Isolation?

Bulkhead isolation prevents one slow or failing dependency from consuming all application resources.

It isolates resources such as:

- Thread pools.
- Concurrent requests.
- Database connection pools.
- External service connections.
- Work queues.

### Example

Suppose an application calls three downstream services:

- Payment Service.
- Notification Service.
- Reporting Service.

Reporting Service becomes very slow.

Without isolation, reporting requests may consume all available threads and prevent payment requests from executing.

### Architecture

```text
                 Application
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Payment    Notification  Reporting
        Pool         Pool         Pool
          |           |           |
          v           v           v
       Payment    Notification  Reporting
        Service     Service      Service
```

Each dependency receives isolated resources.

### Resilience4j bulkhead configuration

```yaml
resilience4j:
  bulkhead:
    instances:
      reportingService:
        max-concurrent-calls: 5
        max-wait-duration: 500ms
```

This semaphore-based bulkhead permits at most five concurrent calls and allows a bounded wait for capacity.

### Thread pool bulkhead

```yaml
resilience4j:
  thread-pool-bulkhead:
    instances:
      reportingService:
        core-thread-pool-size: 5
        max-thread-pool-size: 10
        queue-capacity: 20
```

### Spring Boot example

Semaphore bulkhead:

```java
@Bulkhead(
    name = "reportingService",
    type = Bulkhead.Type.SEMAPHORE
)
public Report getReport() {

    return reportingClient.generateReport();
}
```

Thread pool bulkhead:

```java
@Bulkhead(
    name = "reportingService",
    type = Bulkhead.Type.THREADPOOL
)
public CompletableFuture<Report> getReportAsync() {

    return CompletableFuture.completedFuture(
        reportingClient.generateReport()
    );
}
```

The example illustrates the API shape. A real asynchronous implementation should execute the remote call within the bulkhead-managed asynchronous execution context.

### Semaphore vs Thread Pool Bulkhead

| Feature | Semaphore | Thread Pool |
|---|---|---|
| Isolation | Limits concurrent calls | Uses a dedicated thread pool |
| Threads | Uses calling threads | Uses managed worker threads |
| Queue | No dedicated task queue | Supports a bounded queue |
| Overhead | Lower | Higher |
| Best suited for | Limiting concurrency | Isolating asynchronous workloads |

**Interview answer:**

I use bulkheads when one downstream dependency must not exhaust the resources required by other operations. For example, I can allocate a separate concurrency limit or thread pool for reporting so that slow reporting requests do not affect payment processing.

---

## 5. Fallback Mechanisms

### What is a fallback?

A fallback is an alternative response or operation executed when the primary operation fails or cannot be completed.

It helps applications provide controlled behavior instead of exposing raw infrastructure errors to users.

### Example

Suppose a dashboard requests operational metrics from an Analytics Service.

If Analytics Service is unavailable, the application may return the latest cached metrics instead of failing the entire dashboard.

### Architecture

```text
            Client Request
                  |
                  v
           Primary Service Call
                  |
             Success?
             /     \
           Yes      No
            |        |
            v        v
         Response  Fallback
                      |
              +-------+-------+
              |       |       |
              v       v       v
            Cache   Default  Error
                    Response Response
```

### Common fallback strategies

**1. Cached response**

Return previously stored data.

Example: Display the last available dashboard metrics.

**2. Default response**

Return a safe default value.

Example: Return an empty optional recommendation list.

**3. Alternative service**

Use another healthy provider if the architecture supports one.

**4. Queue for later processing**

Store an operation for asynchronous execution.

Example: Queue notification delivery when the notification provider is unavailable.

**5. Controlled error response**

Return an appropriate error instead of pretending the operation succeeded.

### Spring Boot example

```java
@CircuitBreaker(
    name = "analyticsService",
    fallbackMethod = "analyticsFallback"
)
public AnalyticsResponse getAnalytics() {

    return analyticsClient.getAnalytics();
}

public AnalyticsResponse analyticsFallback(
    Throwable ex
) {

    return cacheService.getLastAvailableAnalytics();
}
```

The fallback signature must be compatible with the original method and exception type supported by the integration.

### Important fallback rules

- Do not return fake success.
- Do not hide important business failures.
- Use cached data only when its staleness is acceptable.
- Log and monitor fallback execution.
- Keep fallback logic simple.
- Ensure fallback dependencies do not create another failure chain.

**Example:**

If Payment Service fails, returning `PAYMENT_SUCCESS` as a fallback is dangerous. A safer response is `PAYMENT_PENDING` or `PAYMENT_STATUS_UNKNOWN`, followed by reconciliation.

---

## 6. Graceful Degradation

### What is Graceful Degradation?

Graceful degradation means an application continues providing its most important functionality when some components are unavailable.

Instead of making the entire application unavailable, non-critical functionality is temporarily disabled or replaced with reduced functionality.

### Example

Consider an enterprise dashboard with:

- Compliance status.
- Control ownership.
- Historical reports.
- AI-based recommendations.
- Notification status.

If the AI recommendation service fails, users should still be able to view compliance status and control ownership.

### Architecture

```text
                 Dashboard
                     |
          +----------+----------+
          |          |          |
          v          v          v
      Compliance   Reports     AI
       Service     Service   Service
          |          |          |
          v          v          X
       Available  Available  Unavailable
          |          |          |
          +----------+----------+
                     |
                     v
             Partial Dashboard
```

### Degradation strategies

| Dependency failure | Graceful behavior |
|---|---|
| Recommendation service | Hide recommendations |
| Analytics service | Show cached metrics |
| Notification service | Queue notifications |
| Search service | Offer basic database search if practical |
| Reporting service | Disable report export temporarily |
| External profile API | Display locally available profile data |

### Levels of service

**Full functionality**

All services are available.

**Reduced functionality**

Critical operations work, but optional features are unavailable.

**Minimal functionality**

Only essential read or write operations remain available.

### Important considerations

- Identify critical and non-critical functionality.
- Define acceptable stale-data limits.
- Provide clear UI messages.
- Monitor degraded mode.
- Recover automatically when dependencies return.
- Avoid silently dropping important business operations.

**Interview answer:**

Graceful degradation ensures that failure of a non-critical dependency does not make the entire application unavailable. For example, if an analytics service is down, we can show cached data while keeping the core compliance workflow operational.

---

## 7. Backpressure

### What is Backpressure?

Backpressure is a mechanism that prevents a fast producer from overwhelming a slower consumer.

It allows the consumer to control how much data or how many requests it receives.

This is important in asynchronous and streaming systems.

### Example

Suppose:

- Producer generates 10,000 events per second.
- Consumer processes only 2,000 events per second.

The consumer cannot keep up.

Without backpressure, the queue may grow continuously, resulting in:

- High memory usage.
- Increased processing latency.
- Queue exhaustion.
- Application instability.

### Architecture

```text
          Fast Producer
          10,000 events/s
                 |
                 v
             Message Queue
                 |
          Consumer Capacity
           2,000 events/s
                 |
                 v
           Backpressure
                 |
        Control Incoming Load
```

### Backpressure strategies

**1. Buffering**

Store excess messages in a bounded buffer.

Problem: If the consumer remains slow, the buffer eventually fills.

**2. Bounded queues**

Set a maximum queue capacity.

When full, the producer must wait, reject, or use another overload policy.

**3. Rate control**

Limit the rate at which requests reach the consumer.

**4. Demand-based flow control**

The consumer requests a limited number of items when it has capacity.

**5. Load shedding**

Reject or discard low-priority work when the system is overloaded, according to business rules.

### Backpressure in Java

Java's `Flow` API supports reactive streams-style demand management.

```java
import java.util.concurrent.Flow;

public class MySubscriber
        implements Flow.Subscriber<String> {

    private Flow.Subscription subscription;

    @Override
    public void onSubscribe(
        Flow.Subscription subscription
    ) {
        this.subscription = subscription;

        // Request only one item initially.
        subscription.request(1);
    }

    @Override
    public void onNext(String item) {

        process(item);

        // Request another item after processing.
        subscription.request(1);
    }

    @Override
    public void onError(Throwable throwable) {
        // Handle error.
    }

    @Override
    public void onComplete() {
        // Handle completion.
    }

    private void process(String item) {
        System.out.println(item);
    }
}
```

The subscriber requests one item at a time. A production subscriber may request batches for better throughput.

### Backpressure in Project Reactor

Reactive libraries such as Project Reactor provide mechanisms to control demand.

```java
Flux.range(1, 1000)
    .limitRate(100)
    .doOnNext(this::process)
    .subscribe();
```

`limitRate` influences how demand is requested upstream; it is not a universal hard limit on every possible internal buffer or external producer.

### Backpressure vs Rate Limiting

| Backpressure | Rate Limiting |
|---|---|
| Controls flow based on consumer capacity | Enforces a configured request rate |
| Often demand-driven | Usually policy-driven |
| Common in reactive streams | Common in public APIs |
| Protects downstream consumers | Protects APIs and infrastructure |

### Backpressure in Kafka

Kafka consumers control their own polling and processing behavior.

Useful approaches include:

- Limit records returned per poll.
- Pause partitions when processing capacity is exhausted.
- Resume partitions after capacity becomes available.
- Use bounded internal queues.
- Monitor consumer lag.
- Scale consumers where partitioning allows it.

**Interview answer:**

Backpressure prevents producers from overwhelming consumers. In reactive programming, the consumer can request data according to its capacity. In Kafka, we can control polling, pause partitions, and use bounded queues to manage overload.

---

## 8. Failure Isolation

### What is Failure Isolation?

Failure isolation ensures that a failure in one service or component does not spread to other parts of the system.

It is one of the most important principles of microservices resilience.

### Example

Suppose a telecom platform has:

- Control Service.
- Notification Service.
- Reporting Service.
- Audit Service.

If Notification Service becomes unavailable, compliance control updates should continue working.

Notification events can be queued and delivered after recovery.

### Architecture

```text
                  Application
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Control     Notification   Reporting
       Service       Service       Service
          |            X             |
          v                          v
       Database                   Database
          |
          v
      Core Workflow Continues
```

### Techniques for failure isolation

| Technique | Purpose |
|---|---|
| Bulkhead | Isolate resource consumption |
| Circuit Breaker | Stop calls to unhealthy dependencies |
| Timeout | Prevent indefinite waiting |
| Retry | Recover from temporary failures |
| Message Queue | Decouple producer and consumer |
| Separate databases | Reduce shared database dependencies |
| Separate thread pools | Isolate execution resources |
| Rate Limiter | Control incoming load |
| Graceful degradation | Preserve critical functionality |

### Cascading failure

A cascading failure occurs when one component fails and causes other dependent components to fail.

Example:

```text
Payment Service Slow
        |
        v
Order Service Threads Blocked
        |
        v
Order Service Thread Pool Exhausted
        |
        v
API Requests Start Failing
        |
        v
Entire Application Unavailable
```

### How to prevent cascading failures

- Configure strict timeouts.
- Use circuit breakers.
- Isolate thread pools.
- Limit concurrent requests.
- Use bounded queues.
- Avoid unlimited retries.
- Separate critical and non-critical workloads.
- Monitor dependency health.

---

## 9. Health Checks

### What are Health Checks?

Health checks determine whether an application or one of its dependencies is functioning correctly.

They are used by:

- Load balancers.
- Kubernetes.
- Container orchestration platforms.
- Monitoring systems.
- Deployment pipelines.

Spring Boot provides health endpoints through Spring Boot Actuator.

### Maven dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Common Actuator endpoints

| Endpoint | Purpose |
|---|---|
| `/actuator/health` | Overall health |
| `/actuator/health/liveness` | Application liveness |
| `/actuator/health/readiness` | Application readiness |
| `/actuator/metrics` | Application metrics |
| `/actuator/prometheus` | Prometheus metrics, when the registry is configured |

### Liveness Probe

Liveness checks whether the application process is alive and should continue running.

If the liveness probe repeatedly fails, Kubernetes may restart the container.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 10
```

### Readiness Probe

Readiness checks whether the application is ready to receive traffic.

If readiness fails, Kubernetes removes the pod from service endpoints until it becomes ready again.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 10
```

### Liveness vs Readiness

| Feature | Liveness | Readiness |
|---|---|---|
| Purpose | Is process alive? | Can it serve requests? |
| Failure action | May restart container | Stops routing traffic to pod |
| Startup use | Detect stuck application | Detect initialization completion |
| Dependency checks | Usually avoid external dependency checks | Include only dependencies necessary for serving traffic |

### Startup Probe

A startup probe allows slow-starting applications enough time to initialize before liveness and readiness checks begin.

Example:

```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10
```

### Spring Boot configuration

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

### Custom health indicator

```java
@Component
public class ExternalServiceHealthIndicator
        implements HealthIndicator {

    @Override
    public Health health() {

        boolean available = checkExternalService();

        if (available) {
            return Health.up().build();
        }

        return Health.down()
            .withDetail("service", "external-api")
            .build();
    }

    private boolean checkExternalService() {
        return true; // Illustrative only.
    }
}
```

In production, health checks should be bounded and inexpensive. Avoid making liveness depend on every downstream service because a temporary dependency failure could otherwise restart healthy application instances repeatedly.

**Interview answer:**

Liveness determines whether the application should be restarted, while readiness determines whether it should receive traffic. I use Spring Boot Actuator with Kubernetes probes to manage application health and traffic routing.

---

## 10. Chaos Engineering

### What is Chaos Engineering?

Chaos Engineering is the practice of deliberately introducing controlled failures into a system to understand how it behaves under unexpected conditions.

Instead of assuming that an application is resilient, we test its resilience.

### Why do we need it?

A system may work perfectly during normal operation but fail when:

- A database becomes unavailable.
- A service responds slowly.
- Network connectivity is interrupted.
- A Kafka broker fails.
- A pod crashes.
- CPU or memory usage becomes very high.

Chaos Engineering helps identify these weaknesses before they cause production incidents.

### Example

Suppose an Order Service depends on Payment Service.

We deliberately introduce latency into Payment Service and observe:

- Does Order Service time out?
- Does the circuit breaker open?
- Are application threads exhausted?
- Is the fallback executed?
- Does the application recover when latency is removed?

### Chaos Engineering workflow

```text
          Define Hypothesis
                  |
                  v
           Define Steady State
                  |
                  v
          Design Experiment
                  |
                  v
         Introduce Failure
                  |
                  v
          Observe Behavior
                  |
                  v
        Compare with Hypothesis
                  |
                  v
          Fix Weaknesses
                  |
                  v
           Repeat Experiment
```

### Common chaos experiments

| Experiment | What it tests |
|---|---|
| Kill a service pod | Instance recovery |
| Stop a database | Database failure handling |
| Introduce network latency | Timeout configuration |
| Drop network packets | Network resilience |
| Stop a Kafka broker | Messaging fault tolerance |
| Increase CPU consumption | Resource exhaustion handling |
| Exhaust memory in a test environment | Memory failure handling |
| Introduce external API errors | Retry and fallback behavior |

### Chaos Engineering tools

- Chaos Mesh.
- LitmusChaos.
- Gremlin.
- Toxiproxy.
- AWS Fault Injection Service.
- Kubernetes fault-injection tools.

### Important safety rules

- Begin in development or staging.
- Define measurable steady-state expectations.
- Start with a small blast radius.
- Use controlled experiments.
- Define stop conditions and rollback procedures.
- Obtain required production approvals.
- Monitor the system during experiments.
- Never inject uncontrolled failures into production.

---

## 11. Fault Injection

### What is Fault Injection?

Fault Injection is the deliberate introduction of errors into an application or infrastructure to test failure handling.

It is a technique used in Chaos Engineering and resilience testing.

### Common fault injection techniques

**1. Network latency injection**

Simulate slow network communication.

Example:

```text
Normal API latency: 100 ms
Injected latency: 5 seconds
```

Tests timeout and circuit-breaker behavior.

**2. Network failure**

Simulate connection failures or dropped packets.

Tests retry and fallback behavior.

**3. Service failure**

Stop a downstream service or container.

Tests dependency failure handling.

**4. Database failure**

Temporarily make a database unavailable.

Tests connection recovery and error handling.

**5. Resource exhaustion**

Simulate CPU, memory, or thread exhaustion in a controlled environment.

Tests resource isolation and system recovery.

**6. Message broker failure**

Interrupt broker connectivity or delay message consumption.

Tests message durability, retry, and consumer recovery.

### Fault Injection tools

| Tool | Usage |
|---|---|
| Toxiproxy | Simulate network latency and connection failures |
| Chaos Mesh | Kubernetes chaos experiments |
| LitmusChaos | Kubernetes resilience testing |
| Gremlin | Infrastructure and application failure experiments |
| AWS Fault Injection Service | Controlled failures in AWS environments |
| WireMock | Simulate external API responses and failures |
| Testcontainers | Integration testing with real dependencies and controlled environments |

### Example using WireMock

Suppose Payment Service calls an external bank API.

We can simulate an HTTP 503 response.

```java
stubFor(post(urlEqualTo("/bank/payment"))
    .willReturn(
        aResponse()
            .withStatus(503)
            .withBody("Service Unavailable")
    ));
```

We can verify:

- Retry attempts.
- Circuit-breaker state transitions.
- Fallback behavior.
- Error response handling.
- Application recovery.

### Chaos Engineering vs Fault Injection

| Fault Injection | Chaos Engineering |
|---|---|
| Introduces a controlled fault | Tests system resilience through experiments |
| Can be a single test technique | Broader engineering practice |
| Focuses on creating failures | Focuses on understanding system behavior |
| Can run in automated tests | Can include staging and controlled production experiments |

**Important:** Fault injection is one technique used in Chaos Engineering. Not every fault injection test is a complete chaos experiment.

---

# 12. Complete Resilience Architecture

Consider a production Order Service calling Payment, Inventory, and Notification services.

A resilient architecture may look like this:

```text
                      Client
                         |
                         v
                    API Gateway
                         |
                         v
                    Order Service
                         |
                  Request Validation
                         |
                         v
                  Resilience Layer
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
     Timeout           Retry          Rate Limiter
       |                 |                 |
       +-----------------+-----------------+
                         |
                         v
                   Circuit Breaker
                         |
                         v
                     Bulkhead
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Payment    Inventory   Notification
           Service    Service      Service
             |           |           |
             v           v           v
          Database   Database    Message Queue
```

### What happens if Payment Service becomes slow?

1. Timeout prevents Order Service from waiting indefinitely.
2. Retry makes a limited number of attempts for eligible transient failures.
3. Circuit Breaker opens if the failure or slow-call threshold is reached.
4. Bulkhead limits resource consumption.
5. Fallback returns a controlled response.
6. Monitoring captures failures, latency, and circuit state.
7. When the dependency recovers, trial calls help the circuit return to normal operation.

The exact behavior depends on decorator configuration and execution order.

---

# 13. Production Scenario: Payment Service Failure

### Problem

An enterprise application experiences increased latency when calling Payment Service.

Users report that order submission is taking too long.

### Investigation

Check:

- API response time.
- Downstream service latency.
- HTTP 5xx errors.
- Thread pool utilization.
- Connection pool utilization.
- Retry count.
- Circuit-breaker state.
- CPU and memory usage.
- Network connectivity.

### Root cause

Payment Service is responding slowly because its database connection pool is exhausted.

Order Service threads remain blocked while waiting for payment responses.

Eventually, Order Service also experiences thread exhaustion.

### Solution

1. Configure connection and response timeouts.
2. Add bounded retry with exponential backoff and jitter.
3. Configure a circuit breaker.
4. Isolate Payment Service calls using a bulkhead.
5. Use idempotency keys to prevent duplicate payments.
6. Return `PAYMENT_PENDING` or an appropriate controlled response when the result is unknown.
7. Introduce monitoring and alerts.
8. Load-test the recovery behavior.

### Expected result

- Requests no longer wait indefinitely.
- Payment failures do not exhaust all Order Service threads.
- Retry traffic is controlled.
- Duplicate payment risk is reduced.
- The application continues supporting unrelated operations.
- Recovery becomes observable and predictable.

---

# 14. Interview Questions and Answers

### Q1. What is Resilience4j?

Resilience4j is a Java fault-tolerance library that provides Retry, Circuit Breaker, Bulkhead, Rate Limiter, Time Limiter, and other resilience mechanisms.

### Q2. What is the difference between Retry and Circuit Breaker?

Retry attempts an operation again after an eligible failure. Circuit Breaker temporarily blocks calls when a dependency becomes unhealthy.

### Q3. What are the three Circuit Breaker states?

Closed, Open, and Half-Open. Closed allows requests, Open rejects normal calls, and Half-Open permits limited trial requests to check recovery.

### Q4. What is Bulkhead isolation?

Bulkhead isolates resources so that a slow or failing dependency cannot consume all application resources.

### Q5. What is a fallback mechanism?

A fallback is an alternative response or operation used when the primary operation fails. It can return cached data, a safe default, or a controlled error.

### Q6. What is graceful degradation?

Graceful degradation means preserving critical application functionality while temporarily disabling or reducing non-critical features.

### Q7. What is backpressure?

Backpressure controls the flow of data from producers to consumers so that a fast producer does not overwhelm a slower consumer.

### Q8. What is the difference between Backpressure and Rate Limiting?

Backpressure adjusts data flow according to consumer capacity. Rate limiting enforces a configured maximum request rate.

### Q9. What is cascading failure?

A cascading failure occurs when one failing or slow component causes dependent components to become overloaded or fail.

### Q10. How do you prevent cascading failures?

Use timeouts, circuit breakers, bulkheads, bounded retries, rate limiting, bounded queues, and failure isolation.

### Q11. What is the difference between Liveness and Readiness?

Liveness determines whether the application should be restarted. Readiness determines whether it is ready to receive traffic.

### Q12. What is a Startup Probe?

A Startup Probe gives an application additional time to initialize before Kubernetes begins evaluating its liveness and readiness probes.

### Q13. What is Chaos Engineering?

Chaos Engineering deliberately introduces controlled failures to verify whether a system behaves as expected under abnormal conditions.

### Q14. What is Fault Injection?

Fault Injection deliberately introduces failures such as network latency, service unavailability, or database errors to test failure-handling mechanisms.

### Q15. Is Fault Injection the same as Chaos Engineering?

No. Fault Injection is a technique for introducing failures. Chaos Engineering is a broader practice that uses controlled experiments to evaluate system resilience.

### Q16. Why should we avoid unlimited retries?

Unlimited retries can increase traffic to an already unhealthy dependency, consume resources, and cause retry storms.

### Q17. Can fallback return cached data?

Yes, if the cached data is sufficiently fresh for the business use case. The application should clearly communicate when data may be stale.

### Q18. How do you test resilience in a Spring Boot microservice?

I use WireMock or Testcontainers for dependency failures, Resilience4j for fault-tolerance policies, and tools such as Toxiproxy or Chaos Mesh for network and infrastructure failure experiments.

### Q19. What happens if a circuit breaker opens?

Normal calls to the downstream dependency are rejected without making the remote call. The application can execute a fallback or return a controlled error until trial calls are permitted.

### Q20. How do you design a resilient payment integration?

I configure strict timeouts, bounded retries with backoff, circuit breakers, and bulkhead isolation. I also use idempotency keys and payment-status reconciliation because a timeout does not prove that the payment failed.

---

# 15. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| Resilience4j | Java fault-tolerance library |
| Retry | Reattempt eligible failed operations |
| Exponential Backoff | Increase delay between attempts |
| Jitter | Randomize retry delay |
| Circuit Breaker | Prevent repeated calls to unhealthy dependencies |
| CLOSED | Requests are allowed |
| OPEN | Normal requests are rejected |
| HALF_OPEN | Limited trial requests are allowed |
| Bulkhead | Isolate resource consumption |
| Fallback | Alternative response or operation |
| Graceful Degradation | Preserve critical functionality during failures |
| Backpressure | Control producer-to-consumer data flow |
| Failure Isolation | Prevent failures from spreading |
| Liveness | Checks whether an application should continue running |
| Readiness | Checks whether an application can receive traffic |
| Startup Probe | Checks whether application initialization has completed |
| Chaos Engineering | Controlled experiments to test resilience |
| Fault Injection | Deliberately introduce failures |

---

# 16. SDE-2 Practical Checklist

You should be able to explain and implement:

- [ ] Integrate Resilience4j into Spring Boot 3.
- [ ] Configure Retry with bounded attempts.
- [ ] Implement exponential backoff and jitter.
- [ ] Configure retryable and ignored exceptions.
- [ ] Explain Circuit Breaker state transitions.
- [ ] Configure failure-rate and slow-call thresholds.
- [ ] Implement semaphore and thread-pool bulkheads.
- [ ] Implement fallback methods.
- [ ] Explain graceful degradation with business examples.
- [ ] Explain backpressure in Project Reactor.
- [ ] Control Kafka consumer throughput and lag.
- [ ] Explain cascading failures and failure isolation.
- [ ] Configure Spring Boot Actuator health endpoints.
- [ ] Configure Kubernetes liveness, readiness, and startup probes.
- [ ] Write WireMock tests for HTTP 5xx and timeout scenarios.
- [ ] Explain Chaos Engineering principles.
- [ ] Perform controlled fault injection using Toxiproxy or Chaos Mesh.
- [ ] Monitor retries, circuit-breaker states, latency, and failure rates.
- [ ] Combine timeout, retry, circuit breaker, and bulkhead in one service integration.
- [ ] Explain how to prevent duplicate payments when a remote request times out.

**Most important interview takeaway:** Resilience Engineering is not about preventing every failure. It is about ensuring that failures remain isolated, resources are protected, critical business operations continue whenever possible, and the system recovers safely.
