

# 14.1 System Design Fundamentals

## 1. Introduction to System Design

System design is the process of defining the architecture, components, data flow, communication, storage, and infrastructure required to build a software system.

It explains how different components work together to satisfy business requirements while meeting performance, scalability, availability, security, and cost expectations.

### Example

Consider designing a telecom monitoring platform that collects operational metrics from thousands of network devices.

The system must:

- Collect metrics from network devices.
- Process and store incoming data.
- Display real-time dashboards.
- Generate alerts when thresholds are exceeded.
- Support thousands of concurrent users.
- Remain available during component failures.

A system design interview evaluates whether you can translate these requirements into a practical, scalable architecture.

### System Design Process

```text
Understand Requirements
        |
        v
Identify Functional Requirements
        |
        v
Identify Non-Functional Requirements
        |
        v
Estimate Capacity
        |
        v
Define High-Level Architecture
        |
        v
Design Database and APIs
        |
        v
Identify Bottlenecks
        |
        v
Scale and Optimize
        |
        v
Discuss Trade-offs
```

---

## 2. Functional Requirements

Functional requirements describe **what the system should do**.

They define the features, operations, and business capabilities expected from the application.

### Example: Telecom Monitoring Platform

| Functional requirement | Description |
|---|---|
| Device registration | Register and manage network devices |
| Metric collection | Collect CPU, memory, and network metrics |
| Metric processing | Process incoming telemetry |
| Dashboard | Display device health and metrics |
| Alert generation | Generate alerts when thresholds are exceeded |
| User management | Support users and role-based access |
| Historical reports | Retrieve historical monitoring data |

### Functional Requirements in an Interview

Suppose the interviewer asks:

"Design a URL shortening service."

Functional requirements could include:

1. Users can submit a long URL.
2. The system generates a short URL.
3. Users can access the original URL using the short URL.
4. Users can optionally choose a custom alias.
5. The system can track URL click statistics.

### Important Considerations

Clarify:

- Who are the users?
- What operations can they perform?
- What is the primary business workflow?
- Which features are mandatory?
- Which features are optional?
- Are there administrative operations?

**Interview tip:** Start with the core functionality. Do not immediately design every possible feature.

---

## 3. Non-Functional Requirements

Non-functional requirements describe **how well the system should operate**.

They define the quality attributes and operational expectations of a system.

### Common Non-Functional Requirements

| Requirement | Meaning |
|---|---|
| Performance | How quickly the system responds |
| Scalability | Ability to handle increasing workloads |
| Availability | How often the system remains accessible |
| Reliability | Ability to operate correctly over time |
| Consistency | Correctness and freshness of shared data |
| Security | Protection against unauthorized access |
| Maintainability | Ease of modifying and maintaining the system |
| Fault tolerance | Ability to continue despite failures |
| Durability | Ability to preserve committed data |
| Cost efficiency | Ability to operate within a budget |

### Example

For a telecom monitoring platform:

- Support 10,000 registered devices.
- Process 50,000 metric events per second.
- Support 5,000 concurrent dashboard users.
- Maintain 99.99% availability.
- Provide dashboard responses within 300 ms for common queries.
- Preserve critical alert and audit records.

These are example targets, not universal requirements.

### Functional vs Non-Functional Requirements

| Functional | Non-functional |
|---|---|
| Generate alerts | Generate alerts within 2 seconds |
| Display dashboards | Dashboard response under 300 ms |
| Register devices | Support 100,000 registered devices |
| Store metrics | Ensure committed data is durable |
| Authenticate users | Secure authentication and authorization |

**Interview tip:** Functional requirements define features; non-functional requirements define quality and constraints.

---

## 4. Capacity Estimation

Capacity estimation is the process of calculating the infrastructure and resources required to support the expected workload.

It helps determine:

- Number of application servers.
- Database storage requirements.
- Network bandwidth.
- CPU and memory requirements.
- Cache capacity.
- Message broker capacity.
- Number of partitions and consumers.

### Important Inputs

Before estimating capacity, identify:

1. Number of users.
2. Daily active users.
3. Requests per user.
4. Average payload size.
5. Read/write ratio.
6. Peak traffic multiplier.
7. Data retention period.
8. Replication and backup requirements.
9. Expected growth.

### Example

Assume an application has:

- 1 million registered users.
- 100,000 daily active users.
- Each active user makes 50 requests per day.
- Peak traffic is 5 times average traffic.

Daily requests:

\[
100,000 \times 50 = 5,000,000
\]

Average requests per second:

\[
QPS = \frac{5,000,000}{86,400}
\]

\[
QPS \approx 58
\]

Peak QPS:

\[
58 \times 5 = 290
\]

The system should therefore be designed to handle approximately 290 requests per second under this assumption.

### Important Point

Capacity estimation is not an exact prediction. It is an engineering approximation used to make architecture decisions.

---

## 5. Traffic Estimation

Traffic estimation determines how much incoming and outgoing workload the system must handle.

It includes:

- Number of requests.
- Number of active users.
- Requests per user.
- Read and write traffic.
- Peak traffic.
- Average traffic.
- Traffic growth.

### Basic Formula

\[
\text{Daily Requests} =
\text{Daily Active Users} \times
\text{Requests per User}
\]

\[
\text{Average QPS} =
\frac{\text{Daily Requests}}{86,400}
\]

\[
\text{Peak QPS} =
\text{Average QPS} \times
\text{Peak Multiplier}
\]

### Example

Assume:

- Daily active users = 200,000.
- Requests per user = 100.
- Peak multiplier = 4.

Daily requests:

\[
200,000 \times 100 = 20,000,000
\]

Average QPS:

\[
\frac{20,000,000}{86,400} \approx 231
\]

Peak QPS:

\[
231 \times 4 = 924
\]

The system should be planned for approximately 924 requests per second at peak.

### Read/Write Traffic Estimation

Suppose the system has:

- 80% read requests.
- 20% write requests.
- Total peak QPS = 1,000.

Then:

\[
Read\ QPS = 1000 \times 0.8 = 800
\]

\[
Write\ QPS = 1000 \times 0.2 = 200
\]

This information influences database architecture.

For example:

- Read replicas can help distribute read traffic.
- Caching can reduce repeated database queries.
- Message queues can absorb asynchronous writes.
- Database partitioning can distribute large datasets.

### Peak Traffic vs Average Traffic

Do not design only for average traffic.

Traffic can increase suddenly during:

- Product launches.
- Promotional campaigns.
- Scheduled batch jobs.
- Network incidents.
- Large customer onboarding.
- Monthly reporting periods.

A production system should account for peak load and traffic bursts.

---

## 6. Storage Estimation

Storage estimation calculates how much data the system needs to store over a particular period.

It is important for:

- Database selection.
- Disk sizing.
- Data retention policies.
- Backup planning.
- Archival strategy.
- Database partitioning.

### Basic Formula

\[
\text{Daily Storage} =
\text{Records per Day} \times
\text{Average Record Size}
\]

\[
\text{Total Storage} =
\text{Daily Storage} \times
\text{Retention Days}
\]

### Example

Assume a telecom platform collects:

- 10 million metric records per day.
- Average record size = 500 bytes.
- Retention period = 365 days.

Daily storage:

\[
10,000,000 \times 500 = 5,000,000,000\ bytes
\]

Approximately:

\[
5\ GB/day
\]

Yearly storage:

\[
5 \times 365 = 1,825\ GB
\]

Approximately 1.83 TB of raw data.

### Real-World Storage Considerations

Raw data is not the only storage requirement.

Additional storage may be needed for:

- Database indexes.
- Metadata.
- Replicas.
- Backups.
- Transaction logs.
- Temporary files.
- Data compression overhead.
- Operational headroom.

For example, if the raw storage requirement is 1.83 TB, the actual infrastructure requirement may be significantly higher depending on indexing, replication, backups, and retention.

### Storage Optimization Techniques

| Technique | Benefit |
|---|---|
| Compression | Reduces storage consumption |
| Partitioning | Improves data organization and query performance |
| Archival | Moves old data to cheaper storage |
| Retention policies | Deletes expired data |
| Columnar formats | Improve analytical storage efficiency |
| Deduplication | Avoids storing repeated data |
| Object storage | Economical storage for large datasets |

### Database vs Object Storage

- **Database:** Structured, queryable application data.
- **Object storage:** Large files, logs, backups, exports, and raw data.

Example AWS architecture:

```text
Spring Boot Application
        |
        v
     Amazon S3
        |
        v
   Data Processing
        |
        v
   Amazon RDS
```

---

## 7. Bandwidth Estimation

Bandwidth estimation determines the amount of network capacity required to transfer data between clients, application servers, databases, and external systems.

Bandwidth is generally measured in bits per second.

Common units:

- Kbps = Kilobits per second.
- Mbps = Megabits per second.
- Gbps = Gigabits per second.

### Basic Formula

\[
\text{Bandwidth} =
\text{Requests per Second} \times
\text{Average Payload Size}
\]

Convert bytes to bits:

\[
\text{Bandwidth (bps)} =
\text{RPS} \times
\text{Payload Bytes} \times 8
\]

### Example

Assume:

- 1,000 requests per second.
- Average response payload = 20 KB.

Required response bandwidth:

\[
1000 \times 20 \times 1024 \times 8
\]

\[
= 163,840,000\ bps
\]

Approximately 164 Mbps.

This estimates payload bandwidth in one direction. Actual network capacity must account for request traffic, protocol overhead, TLS, retransmissions, concurrent transfers, and traffic bursts.

### Bandwidth Optimization

- Compress API responses.
- Use pagination.
- Avoid returning unnecessary fields.
- Use CDN for static content.
- Use efficient serialization formats.
- Cache frequently accessed resources.
- Use streaming for large data transfers.

### Interview Example

If an API returns 5 MB for every request and receives 500 requests per second, network consumption can become very high.

Possible solutions:

- Reduce response payload.
- Add pagination.
- Compress responses.
- Cache repeated responses.
- Return only requested fields.

---

## 8. QPS and TPS

QPS and TPS are important performance metrics used in system design.

### QPS — Queries Per Second

QPS measures how many queries or requests a system processes per second.

It is commonly used for:

- API servers.
- Search systems.
- Databases.
- Read-heavy applications.

Example:

A REST API processes 5,000 requests per second.

Its request throughput is approximately 5,000 QPS if each request is counted as one query.

### TPS — Transactions Per Second

TPS measures how many business transactions are completed per second.

A transaction may contain multiple operations.

Example:

An online payment transaction may involve:

1. Validate payment request.
2. Check account balance.
3. Debit the account.
4. Update payment status.
5. Publish a payment event.

These operations together represent one business transaction.

### QPS vs TPS

| QPS | TPS |
|---|---|
| Queries per second | Transactions per second |
| Measures query/request throughput | Measures completed transaction throughput |
| Often used for API and database workloads | Often used for business workflows |
| One transaction may involve multiple queries | One transaction can include multiple queries |

### Example

Assume:

- API handles 2,000 requests per second.
- Each checkout request performs 5 database queries.
- Each checkout represents one business transaction.

Then:

- API throughput = 2,000 requests/sec.
- Database query workload could be approximately 10,000 queries/sec if every request executes all five queries.
- Business transaction throughput = 2,000 transactions/sec, assuming every request completes one checkout.

**Important:** QPS and TPS are not interchangeable. Always clarify what is being counted.

---

## 9. Latency

Latency is the time taken to complete an operation.

For an API, it generally refers to the time between receiving a request and returning a response.

Common units:

- Milliseconds (ms).
- Microseconds (µs).
- Seconds.

### Example

A user calls:

```http
GET /api/devices/101/metrics
```

The API takes 250 milliseconds to return the response.

API latency = 250 ms.

### Latency Percentiles

Production systems should not rely only on average latency.

Important measurements include:

| Metric | Meaning |
|---|---|
| p50 | 50% of requests complete within this time |
| p90 | 90% of requests complete within this time |
| p95 | 95% of requests complete within this time |
| p99 | 99% of requests complete within this time |
| p99.9 | 99.9% of requests complete within this time |

Example:

| Metric | Latency |
|---|---:|
| p50 | 80 ms |
| p90 | 150 ms |
| p95 | 220 ms |
| p99 | 900 ms |

This means 99% of requests complete within 900 ms, while a small percentage take longer.

### Why Percentiles Matter

Average latency can hide slow requests.

Example:

```text
Request latencies:
50 ms
55 ms
60 ms
65 ms
2000 ms
```

The average is 446 ms, but most requests are fast.

Percentiles provide a better understanding of user experience and tail latency.

### Techniques to Reduce Latency

- Redis caching.
- Database indexing.
- Query optimization.
- Connection pooling.
- Asynchronous processing.
- CDN.
- Load balancing.
- Reducing network calls.
- Avoiding N+1 queries.
- Parallel processing where appropriate.

### Latency Breakdown

```text
Client Request
      |
      v
Load Balancer
      |
      v
API Gateway
      |
      v
Spring Boot Service
      |
      +----> Redis
      |
      +----> Database
      |
      +----> External API
      |
      v
HTTP Response
```

Total latency can include:

- Network latency.
- Gateway processing.
- Application processing.
- Database query time.
- External service response time.
- Serialization and response transfer.

### Interview Tip

If an API is slow, investigate the complete request path instead of immediately increasing server resources.

---

## 10. Availability

Availability measures the percentage of time a system remains accessible and operational.

It is generally expressed as a percentage.

### Formula

\[
Availability =
\frac{Total\ Time - Downtime}{Total\ Time}
\times 100
\]

### Availability Examples

| Availability | Approximate downtime per year |
|---|---:|
| 99% | 3 days, 15 hours, 36 minutes |
| 99.9% | 8 hours, 45 minutes, 36 seconds |
| 99.95% | 4 hours, 22 minutes, 48 seconds |
| 99.99% | 52 minutes, 34 seconds |
| 99.999% | 5 minutes, 15 seconds |

These are approximate values for a 365-day year.

### How to Improve Availability

1. Deploy multiple application instances.
2. Use load balancers.
3. Deploy across multiple availability zones.
4. Configure database replication and failover.
5. Use health checks.
6. Implement circuit breakers.
7. Use retries with backoff and jitter.
8. Avoid single points of failure.
9. Monitor infrastructure and application health.
10. Maintain backup and disaster recovery strategies.

### Example: High Availability Architecture

```text
                Users
                  |
                  v
             Load Balancer
                  |
          +-------+-------+
          |               |
          v               v
      Service A        Service B
          |               |
          +-------+-------+
                  |
                  v
             Database
                  |
           +------+------+
           |             |
           v             v
       Primary        Replica
```

If one application instance fails, the load balancer can route requests to another healthy instance.

Database high availability requires additional design, including failover, replication consistency, and recovery procedures.

### Availability vs Reliability

| Availability | Reliability |
|---|---|
| System is accessible when needed | System performs correctly over time |
| Focuses on uptime | Focuses on correct and consistent operation |
| Often measured as a percentage | Measured through failures, error rates, and operational behavior |

A system can be available but unreliable.

Example: An API responds successfully but returns incorrect financial calculations.

It is technically available, but its behavior is unreliable.

---

## 11. Reliability

Reliability is the ability of a system to perform its intended functions correctly and consistently over time.

It includes:

- Correct processing.
- Data integrity.
- Fault tolerance.
- Predictable behavior.
- Recovery from failures.
- Prevention of data loss.
- Consistent business outcomes.

### Example

Consider a payment service.

A reliable payment system must ensure:

- A payment is not accidentally processed twice.
- A failed transaction can be recovered safely.
- Payment status is accurate.
- Events are not silently lost.
- Account balances remain consistent.

### Reliability Engineering Techniques

| Technique | Purpose |
|---|---|
| Idempotency | Prevents duplicate business operations |
| Retry with backoff | Recovers from temporary failures |
| Circuit breaker | Prevents repeated calls to failing services |
| Bulkhead | Isolates failures |
| Replication | Improves data availability |
| Checkpointing | Supports recovery of processing state |
| Dead-letter queue | Stores messages that cannot be processed |
| Monitoring | Detects abnormal behavior |
| Disaster recovery | Restores service after major failures |

### Example: Kafka Reliability

Suppose a Spring Boot service publishes payment events to Kafka.

```text
Payment Service
      |
      v
   Kafka Topic
      |
      v
 Consumer Service
      |
      v
   Database
```

Reliability considerations:

- Configure appropriate producer acknowledgments.
- Enable idempotent producer behavior where applicable.
- Handle consumer retries.
- Commit offsets at the correct point.
- Use idempotent database processing.
- Handle poison messages using a dead-letter topic.
- Monitor consumer lag.

**Important:** Reliability is an end-to-end property. A reliable Kafka broker alone does not guarantee reliable business processing.

---

## 12. Scalability

Scalability is the ability of a system to handle increasing workload by adding or improving resources.

A scalable architecture can support growth without unacceptable degradation in performance or reliability.

### Types of Scalability

#### 12.1 Vertical Scaling

Vertical scaling means increasing the resources of an existing server.

Examples:

- Increase CPU.
- Increase RAM.
- Use faster storage.
- Increase database instance size.

```text
Before:
+----------------+
| 4 CPU          |
| 8 GB RAM       |
+----------------+

After:
+----------------+
| 16 CPU         |
| 64 GB RAM      |
+----------------+
```

Advantages:

- Simple to implement.
- No major application architecture changes.
- Useful for workloads that benefit from larger machines.

Disadvantages:

- Hardware limits.
- Potentially expensive.
- May require downtime.
- Does not automatically remove a single point of failure.

#### 12.2 Horizontal Scaling

Horizontal scaling means adding more servers or instances.

```text
             Load Balancer
                   |
        +----------+----------+
        |          |          |
        v          v          v
     Server 1   Server 2   Server 3
```

Advantages:

- Supports larger workloads.
- Improves fault tolerance when designed correctly.
- Allows independent capacity expansion.
- Works well with stateless application services.

Disadvantages:

- Requires distributed system design.
- Introduces network communication.
- Requires load balancing.
- Shared state and data consistency become more complex.

### Vertical vs Horizontal Scaling

| Vertical | Horizontal |
|---|---|
| Add resources to one machine | Add more machines |
| Scale up | Scale out |
| Limited by machine capacity | Can grow across multiple machines |
| Simpler architecture | More distributed complexity |
| Can create a larger single failure domain | Can improve fault tolerance |

### Stateless vs Stateful Services

Horizontal scaling is easier when application servers are stateless.

**Stateless service:** Each request contains the information required to process it, and the application does not depend on local session state from a previous request.

Example:

```text
User Request
     |
     v
Load Balancer
     |
     +------> Instance A
     |
     +------> Instance B
     |
     +------> Instance C
```

Any instance can process the request.

For session management, use shared storage such as Redis or an appropriate external identity/session provider rather than relying on local server memory.

### Database Scalability

Application scaling alone does not guarantee system scalability.

Database bottlenecks may require:

- Read replicas.
- Sharding.
- Partitioning.
- Index optimization.
- Connection pooling.
- Caching.
- Query optimization.
- Asynchronous writes.

### Example: Spring Boot Microservices

Suppose a telecom monitoring platform receives more metric requests.

Possible scaling strategy:

1. Deploy multiple Spring Boot instances.
2. Place them behind an AWS Application Load Balancer.
3. Use Redis for frequently accessed device information.
4. Use Kafka for asynchronous metric processing.
5. Partition large metric tables by time.
6. Use read replicas for reporting workloads.
7. Store historical raw data in S3.

---

## 13. Maintainability

Maintainability is the ease with which a system can be understood, modified, tested, debugged, and extended.

A maintainable system reduces the effort required for future development and production support.

### Characteristics of Maintainable Systems

- Clear separation of concerns.
- Modular architecture.
- Readable code.
- Consistent naming conventions.
- Reusable components.
- Automated tests.
- Proper documentation.
- Centralized logging.
- Monitoring and tracing.
- Low coupling and high cohesion.

### Example: Poorly Maintainable Architecture

```text
DeviceController
   |
   +-- Business Logic
   +-- Database Queries
   +-- Kafka Publishing
   +-- Email Sending
   +-- Validation
   +-- External API Calls
```

The controller has too many responsibilities.

### Improved Architecture

```text
DeviceController
      |
      v
DeviceService
      |
      +------> DeviceRepository
      |
      +------> KafkaProducer
      |
      +------> NotificationService
```

Each component has a focused responsibility.

### Maintainability Best Practices

| Practice | Benefit |
|---|---|
| SOLID principles | Improves code design |
| Clean architecture | Separates business logic from infrastructure |
| Automated testing | Reduces regression risk |
| CI/CD | Makes releases repeatable |
| API documentation | Helps integration teams |
| Centralized logging | Simplifies debugging |
| Distributed tracing | Helps investigate cross-service issues |
| Code reviews | Improves quality |
| Versioned APIs | Supports controlled evolution |

### Interview Example

If a new alert type needs to be introduced, a well-designed notification system should allow adding the new behavior without rewriting unrelated device-management or metric-processing logic.

---

## 14. Cost Optimization

Cost optimization means delivering the required system capabilities while minimizing unnecessary infrastructure and operational expenses.

A system should not be over-engineered or over-provisioned.

### Common Cost Components

| Component | Cost factors |
|---|---|
| Compute | EC2 instances, CPU, memory, runtime |
| Storage | EBS, S3, RDS storage |
| Database | Instance size, IOPS, backups, replicas |
| Network | Data transfer, NAT Gateway, cross-region traffic |
| Messaging | Kafka infrastructure, broker capacity |
| Observability | Logs, metrics, traces, retention |
| Availability | Multi-AZ deployments, standby infrastructure |

### Cost Optimization Techniques

#### 1. Right-Sizing

Choose compute and database instances based on actual workload.

Avoid running oversized servers when smaller instances meet performance requirements.

#### 2. Auto Scaling

Automatically increase or decrease instance count based on workload.

Example:

```text
Low Traffic
    |
    v
2 Application Instances

High Traffic
    |
    v
8 Application Instances

Traffic Decreases
    |
    v
2 Application Instances
```

#### 3. Caching

Use Redis or local caching to reduce repeated database queries.

#### 4. Storage Tiering

Use appropriate storage classes:

- Frequently accessed data: higher-performance storage.
- Infrequently accessed data: lower-cost storage.
- Long-term archival: archival storage classes.

#### 5. Data Retention

Delete or archive data after the required retention period.

#### 6. Efficient Database Queries

Avoid unnecessary database operations and expensive queries.

#### 7. Compression

Compress logs, backups, and stored datasets where appropriate.

#### 8. Observability Cost Control

Avoid unlimited log retention and excessive high-cardinality metrics.

#### 9. Managed Services

Use managed cloud services when their operational benefits justify their cost.

#### 10. Reserved Capacity and Spot Instances

Use suitable pricing models:

- Reserved capacity or savings plans for predictable workloads.
- Spot instances for interruption-tolerant workloads.
- On-demand instances for flexible or unpredictable workloads.

### Cost vs Availability Trade-off

Consider an application requiring 99.99% availability.

Deploying across multiple availability zones improves resilience but increases infrastructure costs.

The design should match the business availability requirement rather than maximizing infrastructure regardless of cost.

**Interview tip:** Cost optimization does not mean selecting the cheapest infrastructure. It means achieving the required performance and reliability at an appropriate cost.

---

# 15. Putting Capacity Estimation Together: End-to-End Example

Let's design a simplified telecom monitoring platform.

### Business Assumptions

| Parameter | Assumption |
|---|---:|
| Registered devices | 100,000 |
| Active devices | 50,000 |
| Events per device per minute | 2 |
| Average event size | 1 KB |
| Dashboard users | 10,000 |
| Requests per dashboard user per minute | 6 |
| Peak traffic multiplier | 3 |
| Retention period | 90 days |

These are hypothetical assumptions for practicing estimation.

### Step 1: Estimate Event Ingestion Rate

Active devices:

\[
50,000
\]

Events per device per minute:

\[
2
\]

Total events per minute:

\[
50,000 \times 2 = 100,000
\]

Events per second:

\[
\frac{100,000}{60} \approx 1,667
\]

The ingestion pipeline must process approximately 1,667 events per second on average.

### Step 2: Estimate Ingestion Bandwidth

Average event size = 1 KB.

\[
1,667 \times 1,024 \times 8
\]

Approximately 13.7 Mbps of payload bandwidth.

This excludes protocol and transport overhead.

### Step 3: Estimate Daily Storage

Events per day:

\[
100,000 \times 60 \times 24
\]

\[
= 144,000,000
\]

Daily raw storage:

\[
144,000,000 \times 1,024
\]

Approximately 147.5 GB per day.

### Step 4: Estimate 90-Day Storage

\[
147.5 \times 90
\]

Approximately 13.3 TB of raw storage.

Actual provisioned storage will depend on compression, indexing, replication, backup requirements, and data retention architecture.

### Step 5: Estimate Dashboard QPS

Dashboard requests per minute:

\[
10,000 \times 6 = 60,000
\]

Average dashboard QPS:

\[
\frac{60,000}{60} = 1,000
\]

Peak dashboard QPS:

\[
1,000 \times 3 = 3,000
\]

The dashboard-facing system should therefore plan for approximately 3,000 requests per second during peak load.

### Step 6: High-Level Architecture

```text
                 Network Devices
                        |
                        v
                 Metric Collectors
                        |
                        v
                     Kafka
                        |
              +---------+---------+
              |                   |
              v                   v
        Stream Processor      Raw Data
              |                Storage
              v
        Metric Database
              |
        +-----+------+
        |            |
        v            v
      Redis       Reporting
        |          Service
        +-----+------+
              |
              v
        Spring Boot APIs
              |
              v
        Load Balancer
              |
              v
        React Dashboard
```

### Step 7: Design Decisions

| Requirement | Design decision |
|---|---|
| High ingestion rate | Kafka-based ingestion |
| Asynchronous processing | Kafka consumers |
| Fast dashboard reads | Redis caching |
| Historical metrics | Time-partitioned storage |
| Long-term raw data | Amazon S3 |
| API scalability | Multiple stateless Spring Boot instances |
| High availability | Multi-AZ deployment |
| Observability | Prometheus, Grafana, OpenTelemetry |
| Cost optimization | Retention, compression, auto scaling |

### Important SDE-2 Discussion

An interviewer may ask:

**Why not directly insert every incoming metric into the relational database?**

Possible answer:

Direct database writes may create a bottleneck when ingestion traffic increases. Kafka can absorb bursts, decouple producers from consumers, and allow independent processing. Consumers can validate, aggregate, and persist data at a controlled rate.

**Why use Redis?**

Dashboard requests often retrieve repeated information. Redis can cache frequently accessed device status and aggregated metrics, reducing database load and improving response latency.

**Why store historical data in S3?**

Object storage is suitable for large volumes of historical raw data and can be more cost-effective than keeping every raw record in a high-performance relational database.

---

# 16. Common System Design Trade-offs

System design is not about choosing the best technology in isolation. It is about selecting an appropriate solution based on requirements and constraints.

| Trade-off | Explanation |
|---|---|
| Latency vs consistency | Strong consistency may require additional coordination |
| Availability vs consistency | Network partitions can force trade-offs in distributed systems |
| Cost vs availability | Redundant infrastructure increases cost |
| Caching vs freshness | Caching improves speed but introduces stale-data risk |
| Synchronous vs asynchronous | Synchronous calls simplify immediate responses; asynchronous workflows improve decoupling |
| SQL vs NoSQL | Different data models and consistency/query requirements |
| Vertical vs horizontal scaling | Simplicity versus distributed complexity |
| Compression vs CPU | Less storage/network usage but additional processing |
| Replication vs write complexity | Replication improves read availability but adds consistency and failover concerns |

### Interview Approach

When discussing a trade-off:

1. Explain the business requirement.
2. Describe the available options.
3. Explain the advantages and disadvantages.
4. Select an option.
5. Explain why it fits the requirement.
6. Mention what would cause you to change the decision.

---

# 17. Common System Design Interview Questions and Answers

### Q1. What is system design?

System design is the process of defining the architecture, components, APIs, data storage, communication, and infrastructure required to build a system that meets functional and non-functional requirements.

### Q2. What is the difference between functional and non-functional requirements?

Functional requirements describe what the system does. Non-functional requirements describe how well it performs, scales, remains available, and protects data.

### Q3. Why do we perform capacity estimation?

Capacity estimation helps determine compute, memory, storage, network, database, and messaging requirements before implementation.

### Q4. What is QPS?

QPS means queries per second. It measures how many queries or requests a system processes every second.

### Q5. What is TPS?

TPS means transactions per second. It measures how many business transactions are completed every second.

### Q6. What is the difference between QPS and TPS?

A single business transaction may execute multiple API calls or database queries. QPS measures query throughput, while TPS measures completed transaction throughput.

### Q7. How do you estimate API traffic?

Calculate daily active users multiplied by requests per user, divide by 86,400 to get average QPS, and multiply by an estimated peak traffic factor.

### Q8. How do you estimate database storage?

Calculate records per day multiplied by average record size and retention days. Then account for indexes, replicas, backups, logs, and headroom.

### Q9. What is bandwidth estimation?

It estimates the network capacity needed to transfer data between system components, using request rate and payload size.

### Q10. What is latency?

Latency is the time required to complete an operation, such as processing an API request and returning its response.

### Q11. Why is p99 latency important?

It reveals slow requests that average latency can hide. It is useful for understanding tail latency and the experience of users receiving slower responses.

### Q12. What is availability?

Availability measures the percentage of time a system is accessible and operational.

### Q13. How do you achieve high availability?

Use multiple instances, load balancing, multi-AZ deployments, health checks, database failover, redundancy, and appropriate disaster recovery mechanisms.

### Q14. What is reliability?

Reliability is the ability of a system to perform its intended functions correctly and consistently over time.

### Q15. What is the difference between reliability and availability?

Availability focuses on whether the system is accessible. Reliability focuses on whether it performs correctly and consistently.

### Q16. What is horizontal scaling?

Horizontal scaling means adding more servers or instances to distribute workload.

### Q17. What is vertical scaling?

Vertical scaling means increasing the CPU, memory, storage, or other resources of an existing machine.

### Q18. Why are stateless services easier to scale?

Any healthy instance can process an incoming request without depending on session state stored locally on another instance.

### Q19. What is maintainability?

Maintainability is the ease of understanding, testing, debugging, modifying, and extending a software system.

### Q20. How do you optimize cloud infrastructure cost?

Use right-sized resources, auto scaling, caching, storage tiering, data retention, efficient queries, and suitable cloud pricing models.

### Q21. Should we always design for millions of users?

No. Architecture should match realistic business requirements and expected growth. Over-engineering increases complexity and cost.

### Q22. What is a single point of failure?

A component whose failure can cause the entire system or a critical part of it to become unavailable.

Example: One application server without redundancy.

### Q23. What is a bottleneck?

A bottleneck is a component that limits the overall throughput or performance of the system.

Example: A database that cannot process incoming writes quickly enough.

### Q24. How do you identify a system bottleneck?

Analyze metrics such as CPU, memory, database latency, connection pool usage, queue lag, network utilization, request latency percentiles, and error rates.

### Q25. What is the first step in a system design interview?

Clarify requirements. Understand the users, core functionality, expected scale, latency, availability, consistency, and constraints before selecting technologies.

---

# 18. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| System design | Architecture and component design |
| Functional requirements | What the system does |
| Non-functional requirements | How well the system operates |
| Capacity estimation | Calculate required resources |
| Traffic estimation | Estimate request volume |
| Storage estimation | Calculate data requirements |
| Bandwidth | Network data transfer capacity |
| QPS | Queries per second |
| TPS | Transactions per second |
| Latency | Time taken to complete an operation |
| p95 | 95% of requests complete within this time |
| p99 | 99% of requests complete within this time |
| Availability | Percentage of time system is operational |
| Reliability | Correct and consistent operation |
| Scalability | Ability to handle increased workload |
| Vertical scaling | Scale up |
| Horizontal scaling | Scale out |
| Maintainability | Ease of modifying and supporting software |
| Cost optimization | Meet requirements with efficient spending |
| Bottleneck | Component limiting system performance |
| SPOF | Single point of failure |

### Important Estimation Formulas

| Calculation | Formula |
|---|---|
| Daily requests | DAU × requests per user |
| Average QPS | Daily requests / 86,400 |
| Peak QPS | Average QPS × peak multiplier |
| Daily storage | Records/day × record size |
| Total storage | Daily storage × retention days |
| Bandwidth | Requests/sec × payload bytes × 8 |
| Availability | (Total time − downtime) / total time × 100 |
| Read QPS | Total QPS × read percentage |
| Write QPS | Total QPS × write percentage |

---

# 19. SDE-2 System Design Checklist

Before starting a system design interview, make sure you can:

- [ ] Explain functional and non-functional requirements.
- [ ] Identify primary users and business workflows.
- [ ] Estimate DAU, MAU, requests per user, and peak traffic.
- [ ] Calculate average and peak QPS.
- [ ] Distinguish QPS from TPS.
- [ ] Estimate storage requirements and retention.
- [ ] Calculate approximate network bandwidth.
- [ ] Explain latency percentiles and tail latency.
- [ ] Explain availability and reliability.
- [ ] Calculate downtime for common availability targets.
- [ ] Explain horizontal and vertical scaling.
- [ ] Explain why stateless services are easier to scale.
- [ ] Identify application and database bottlenecks.
- [ ] Explain maintainability and modular architecture.
- [ ] Discuss cost versus performance trade-offs.
- [ ] Explain how Kafka, Redis, databases, and object storage fit into an architecture.
- [ ] Justify design decisions using business requirements.

## Final Interview Strategy

For an SDE-2 system design interview, follow this sequence:

1. **Requirements:** Clarify what the system must do.
2. **Scale:** Estimate users, traffic, storage, and bandwidth.
3. **Architecture:** Draw the major components and communication flow.
4. **Data:** Discuss database choices, schema, indexing, and storage.
5. **Performance:** Address latency, caching, throughput, and bottlenecks.
6. **Scalability:** Explain how the architecture handles growth.
7. **Reliability:** Discuss retries, idempotency, redundancy, and failure recovery.
8. **Operations:** Cover monitoring, deployment, maintainability, and cost.
9. **Trade-offs:** Explain why your choices are appropriate.

**Key principle:** A good system design is not the most complicated architecture. It is the simplest architecture that satisfies the functional requirements, non-functional requirements, expected scale, and business constraints.




# 14.2 Scalability

## 1. Introduction to Scalability

Scalability is the ability of a software system to handle increasing workloads without significantly degrading performance, availability, or reliability.

A system should be able to support growth in:

- Number of users.
- Number of concurrent requests.
- Data volume.
- Database transactions.
- Background processing jobs.
- Network traffic.
- Business operations.

### Example: Telecom Monitoring Platform

Suppose a Spring Boot application initially supports:

- 1,000 network devices.
- 100 concurrent users.
- 500 API requests per second.

After business growth, requirements increase to:

- 100,000 network devices.
- 10,000 concurrent users.
- 10,000 API requests per second.

The architecture must evolve to support this increased workload.

Possible solutions:

- Add more Spring Boot instances.
- Introduce load balancing.
- Cache frequently accessed data using Redis.
- Use Kafka for asynchronous processing.
- Add database replicas.
- Partition large database tables.
- Use CDN for static frontend content.
- Configure cloud auto-scaling.

### Scalability Architecture

```text
                  Users
                    |
                    v
               CDN / WAF
                    |
                    v
              Load Balancer
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Spring    Spring    Spring
       Boot A    Boot B    Boot C
          |         |         |
          +---------+---------+
                    |
              Redis Cache
                    |
                    v
                Database
                    |
             +------+------+
             |             |
             v             v
          Primary       Replicas
```

**Important:** Scalability is not simply adding more servers. The database, cache, network, message broker, and external dependencies must also support the increased workload.

---

## 2. Vertical Scaling

Vertical scaling means increasing the resources of an existing machine to handle more workload.

It is also called **scaling up**.

Resources that can be increased:

- CPU cores.
- RAM.
- Disk capacity.
- Disk IOPS.
- Network capacity.

### Example

Initially:

```text
+-----------------------+
| Spring Boot Server    |
|                       |
| CPU: 2 cores          |
| RAM: 4 GB             |
| Storage: 100 GB       |
+-----------------------+
```

After vertical scaling:

```text
+-----------------------+
| Spring Boot Server    |
|                       |
| CPU: 16 cores         |
| RAM: 64 GB            |
| Storage: 1 TB         |
+-----------------------+
```

The application runs on a more powerful machine.

### Advantages

- Simple to implement.
- No major application architecture changes.
- Useful for database workloads that benefit from larger machines.
- Less distributed-system complexity.
- Existing application code can often remain unchanged.

### Disadvantages

- Hardware has maximum capacity.
- Larger machines can be expensive.
- May require maintenance downtime.
- Does not automatically eliminate single points of failure.
- Scaling eventually reaches physical or provider limits.

### Real-World Example

A Spring Boot monolithic application is running on an EC2 instance with 4 GB RAM.

Memory usage frequently reaches 90%.

Instead of redesigning the application immediately, you increase the instance memory to 16 GB.

This is vertical scaling.

### When to Use

- Small or medium-sized applications.
- Applications with low traffic growth.
- Legacy systems that are difficult to distribute.
- Database servers that need additional CPU or memory.
- Workloads where a larger machine provides sufficient capacity.

---

## 3. Horizontal Scaling

Horizontal scaling means adding more machines or application instances to distribute workload.

It is also called **scaling out**.

Instead of making one server more powerful, we deploy multiple servers.

### Architecture

```text
                   Users
                     |
                     v
               Load Balancer
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Server A   Server B   Server C
          |          |          |
          +----------+----------+
                     |
                     v
                  Database
```

The load balancer distributes incoming requests across multiple application instances.

### Advantages

- Supports large workloads.
- Can improve fault tolerance.
- Allows independent capacity expansion.
- Supports elastic cloud infrastructure.
- Works well with stateless microservices.

### Disadvantages

- Requires distributed architecture.
- Introduces network communication.
- Requires load balancing and health checks.
- Distributed state management becomes more complex.
- Debugging and monitoring become more challenging.

### Example: Spring Boot Application

Initially:

```text
Load Balancer
     |
     v
Spring Boot Instance A
     |
     v
PostgreSQL
```

After horizontal scaling:

```text
             Load Balancer
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Instance A Instance B Instance C
          |        |        |
          +--------+--------+
                   |
                   v
               PostgreSQL
```

All three instances run the same application version and can process requests.

### Important Requirements

For horizontal scaling, consider:

- Stateless application design.
- Shared session storage.
- Externalized configuration.
- Centralized logging.
- Distributed tracing.
- Database connection limits.
- Idempotent operations.
- Load balancing.
- Health checks.

---

## 4. Vertical vs Horizontal Scaling

| Parameter | Vertical scaling | Horizontal scaling |
|---|---|---|
| Meaning | Increase machine resources | Add more machines |
| Also called | Scale up | Scale out |
| Architecture | Usually simpler | More distributed |
| Capacity | Limited by machine size | Can expand across machines |
| Fault tolerance | Does not inherently improve it | Can improve it with redundancy |
| Complexity | Lower | Higher |
| Cost | Larger machine may be expensive | Depends on instance count and architecture |
| Example | 4 GB to 32 GB RAM | 2 servers to 10 servers |

### Interview Question: Which Is Better?

There is no universally better option.

Vertical scaling is simpler and may be sufficient for smaller workloads.

Horizontal scaling is useful when the workload grows significantly and the application can distribute processing across multiple instances.

In production systems, both approaches are often combined.

For example, a service may use larger instances and multiple instances behind a load balancer.

---

## 5. Stateless Services

A stateless service does not depend on locally stored information from previous requests to process the current request.

Each request contains the required information, or the service retrieves shared state from an external system.

### Example

Consider a Spring Boot authentication service.

A user sends:

```http
GET /api/profile
Authorization: Bearer eyJhbGciOi...
```

The service validates the JWT and retrieves the user profile.

Any healthy application instance can process the request.

```text
                 User
                   |
                   v
              Load Balancer
                   |
           +-------+-------+
           |               |
           v               v
       Instance A      Instance B
           |               |
           +-------+-------+
                   |
                   v
               PostgreSQL
```

The user's session is not dependent on local memory inside Instance A or Instance B.

### How to Build Stateless Spring Boot Services

1. Avoid storing user sessions in local application memory.
2. Use JWT or externalized session management.
3. Store shared application state in Redis or a database.
4. Store uploaded files in S3 or shared object storage.
5. Externalize configuration.
6. Avoid relying on local temporary files for durable business data.

### Example: JWT Authentication

```java
@RestController
@RequestMapping("/api")
public class ProfileController {

    @GetMapping("/profile")
    public String getProfile(
            @AuthenticationPrincipal UserDetails user) {

        return "Profile for " + user.getUsername();
    }
}
```

Spring Security validates the incoming authentication token and provides the authenticated principal.

The application instance does not need to remember which server previously handled the user.

### Advantages

- Easy horizontal scaling.
- Better load distribution.
- Easier deployment.
- Improved instance replacement.
- Better compatibility with containers and Kubernetes.

### Important Point

Stateless does not mean the application has no data.

It means the application instance does not rely on its own local memory to maintain shared business or session state between requests.

---

## 6. Stateful Services

A stateful service maintains information between requests or processing operations.

The state may be stored:

- In application memory.
- In a local file.
- In a local session.
- In a persistent database.
- In a distributed state store.

The important distinction is whether processing depends on previously maintained state.

### Example: Local HTTP Session

Suppose Instance A stores a user's session in memory.

```text
First Request:
User
  |
  v
Load Balancer
  |
  v
Instance A
  |
  v
Session stored in memory
```

The next request reaches Instance B:

```text
Second Request:
User
  |
  v
Load Balancer
  |
  v
Instance B
  |
  v
Session not found
```

The user may appear logged out because Instance B does not have Instance A's local session.

### Solutions

**1. Sticky Sessions**

Configure the load balancer to route a user to the same application instance.

**2. Distributed Session Storage**

Store session information in Redis or another shared session store.

**3. Stateless Authentication**

Use token-based authentication where appropriate.

### Stateful vs Stateless Services

| Stateless | Stateful |
|---|---|
| No dependency on local previous-request state | Maintains state across operations |
| Easier horizontal scaling | Requires state coordination |
| Any instance can handle a request | May require access to previous state |
| Easier instance replacement | State recovery may be necessary |
| Example: JWT-based API | Example: In-memory session service |

### Interview Tip

Stateful systems are not inherently bad. Databases, Kafka brokers, and workflow engines maintain state by design.

The goal is to place state in the appropriate component and avoid unnecessary coupling between application instances.

---

## 7. Load Balancing

Load balancing distributes incoming requests across multiple servers or instances.

A load balancer improves:

- Availability.
- Scalability.
- Resource utilization.
- Fault tolerance.
- Request distribution.

### Architecture

```text
                  Clients
                     |
                     v
               Load Balancer
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Server A   Server B   Server C
```

Without load balancing, all requests may reach one server, creating a bottleneck.

With load balancing, requests are distributed among healthy instances.

### Common Load Balancing Algorithms

#### 7.1 Round Robin

Requests are distributed sequentially.

```text
Request 1 --> Server A
Request 2 --> Server B
Request 3 --> Server C
Request 4 --> Server A
```

Useful when servers have similar capacity and requests have relatively similar processing costs.

#### 7.2 Weighted Round Robin

Servers receive traffic based on assigned weights.

Example:

| Server | Weight |
|---|---:|
| Server A | 5 |
| Server B | 3 |
| Server C | 2 |

Server A receives a larger share of traffic.

Useful when servers have different capacities.

#### 7.3 Least Connections

The load balancer sends requests to the server with the fewest active connections.

Useful for workloads where request durations vary.

#### 7.4 IP Hash

The client IP address determines the target server.

It can provide session affinity, but may create uneven distribution when many users share the same public IP.

#### 7.5 Least Response Time

Traffic is directed toward servers with favorable response times, often combined with connection or health information.

Availability depends on the load balancer implementation.

### Layer 4 vs Layer 7 Load Balancing

| Layer 4 | Layer 7 |
|---|---|
| Transport layer | Application layer |
| Uses TCP/UDP connection information | Understands HTTP and application-level information |
| Does not normally inspect HTTP paths | Can route based on host, path, headers, etc. |
| Lower-level traffic distribution | More application-aware routing |
| Example: TCP load balancer | Example: HTTP reverse proxy |

### AWS Example

- AWS Network Load Balancer (NLB): operates at Layer 4.
- AWS Application Load Balancer (ALB): supports Layer 7 HTTP/HTTPS routing.

### Health Checks

A load balancer should avoid sending requests to unhealthy instances.

Example:

```text
Load Balancer
      |
      +----> Instance A (Healthy)   --> Traffic
      |
      +----> Instance B (Unhealthy) --> No Traffic
      |
      +----> Instance C (Healthy)   --> Traffic
```

Spring Boot Actuator can expose health endpoints:

```properties
management.endpoints.web.exposure.include=health
```

Health endpoint:

```http
GET /actuator/health
```

In production, configure suitable readiness and liveness checks rather than assuming that one health endpoint proves the application can serve every request.

---

## 8. Reverse Proxy

A reverse proxy is a server that receives client requests and forwards them to one or more backend servers.

The client communicates with the reverse proxy rather than directly communicating with the backend application.

### Architecture

```text
             Client / Browser
                    |
                    v
               Reverse Proxy
                    |
           +--------+--------+
           |                 |
           v                 v
      Backend A         Backend B
```

### Responsibilities

- Request routing.
- SSL/TLS termination.
- Load balancing.
- Compression.
- Caching.
- Security filtering.
- Hiding internal server details.
- Request and response transformation.

### Example: NGINX Reverse Proxy

```nginx
upstream spring_backend {
    server 10.0.0.10:8080;
    server 10.0.0.11:8080;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://spring_backend;
    }
}
```

Here:

1. Client sends a request to NGINX.
2. NGINX receives the request.
3. NGINX forwards it to one of the Spring Boot servers.
4. Spring Boot processes the request.
5. NGINX returns the response to the client.

### Forward Proxy vs Reverse Proxy

| Forward proxy | Reverse proxy |
|---|---|
| Represents clients | Represents backend servers |
| Usually controls outbound client traffic | Receives inbound traffic |
| Hides client identity from destination servers | Hides backend infrastructure from clients |
| Example: Corporate internet proxy | Example: NGINX |

### Reverse Proxy vs Load Balancer

| Reverse proxy | Load balancer |
|---|---|
| Forwards client requests to backend services | Distributes workload across instances |
| Can provide routing, TLS termination, caching | Focuses on traffic distribution and availability |
| Can operate with one backend | Typically distributes traffic among multiple targets |
| Can perform load balancing too | May also provide reverse-proxy functionality |

**Important:** A reverse proxy and load balancer are not mutually exclusive. A reverse proxy can act as a load balancer.

---

## 9. Auto-Scaling

Auto-scaling automatically increases or decreases infrastructure resources based on workload, capacity, or configured schedules.

It is commonly used in cloud environments.

### Example

Suppose a Spring Boot application normally handles 1,000 requests per second.

During a campaign, traffic increases to 10,000 requests per second.

Auto-scaling increases the number of application instances.

```text
Normal Traffic:
+-------------------+
| 2 Spring Instances|
+-------------------+

High Traffic:
+-------------------+
| 8 Spring Instances|
+-------------------+

Traffic Decreases:
+-------------------+
| 2 Spring Instances|
+-------------------+
```

### Types of Auto-Scaling

#### 9.1 Reactive Scaling

Infrastructure changes based on observed metrics.

Example:

- CPU exceeds 70%.
- Add another application instance.

#### 9.2 Scheduled Scaling

Infrastructure changes at predefined times.

Example:

- Increase capacity before a known daily batch-processing window.
- Reduce capacity overnight.

#### 9.3 Predictive Scaling

Infrastructure capacity is adjusted based on forecast workload patterns.

### Common Scaling Metrics

| Metric | Purpose |
|---|---|
| CPU utilization | Detects processor pressure |
| Memory utilization | Detects memory pressure |
| Request count | Measures incoming workload |
| Network throughput | Detects network load |
| Queue depth | Indicates pending asynchronous work |
| Consumer lag | Indicates Kafka processing delay |
| Response latency | Detects performance degradation |

### AWS Auto Scaling

AWS Auto Scaling can manage the desired number of EC2 instances in an Auto Scaling Group.

Example:

```text
Application Load Balancer
           |
           v
     Auto Scaling Group
           |
     +-----+-----+
     |     |     |
     v     v     v
    EC2   EC2   EC2
```

### Kubernetes Horizontal Pod Autoscaler

Kubernetes HPA adjusts the number of pod replicas based on metrics.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: device-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: device-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

This example scales the Deployment between 2 and 10 replicas based on average CPU utilization.

### Important Auto-Scaling Considerations

- Configure minimum and maximum capacity.
- Set suitable scale-up and scale-down thresholds.
- Use cooldown or stabilization behavior.
- Monitor database connection limits.
- Ensure the application is stateless or uses shared state.
- Avoid scaling too aggressively.
- Ensure downstream systems can handle increased traffic.

**Interview tip:** Scaling application instances does not automatically scale the database. Always consider downstream capacity.

---

## 10. Caching

Caching stores frequently accessed data in a faster storage layer so that repeated requests can be served without repeatedly accessing the original data source.

Caching improves:

- Response latency.
- Throughput.
- Database performance.
- Resource utilization.
- User experience.

### Without Caching

```text
Client
  |
  v
Spring Boot API
  |
  v
Database
  |
  v
Response
```

Every request queries the database.

### With Caching

```text
Client
  |
  v
Spring Boot API
  |
  v
 Redis Cache
  |
  +---- Cache Hit ----> Return Data
  |
  +---- Cache Miss
           |
           v
        Database
           |
           v
      Update Cache
           |
           v
       Return Data
```

### Cache-Aside Pattern

The application checks the cache first.

If data is not available, it retrieves the data from the database and stores it in the cache.

Example:

```java
@Service
public class DeviceService {

    private final DeviceRepository repository;

    private final RedisTemplate<String, Device> redisTemplate;

    public DeviceService(
            DeviceRepository repository,
            RedisTemplate<String, Device> redisTemplate) {
        this.repository = repository;
        this.redisTemplate = redisTemplate;
    }

    public Device getDevice(Long id) {

        String key = "device:" + id;

        Device cached = redisTemplate.opsForValue().get(key);

        if (cached != null) {
            return cached;
        }

        Device device = repository.findById(id)
                .orElseThrow();

        redisTemplate.opsForValue()
                .set(key, device);

        return device;
    }
}
```

Production code should also define expiration, serialization, missing-record handling, and cache invalidation behavior.

### Common Caching Strategies

| Strategy | Explanation |
|---|---|
| Cache-aside | Application explicitly reads and updates cache |
| Read-through | Cache loads missing data from the underlying store |
| Write-through | Writes update cache and backing store together through the configured cache mechanism |
| Write-behind | Writes are buffered in cache and persisted asynchronously |

### Cache Invalidation

Cache invalidation means removing or updating cached data when the original data changes.

Example:

```java
public void updateDevice(Device device) {

    repository.save(device);

    redisTemplate.delete("device:" + device.getId());
}
```

This ensures that the next read can load updated data from the database.

### Cache Expiration

TTL means Time To Live.

It defines how long a cached entry remains valid.

Example:

```java
redisTemplate.opsForValue()
        .set("device:101", device, Duration.ofMinutes(10));
```

### Common Cache Problems

| Problem | Meaning | Solution |
|---|---|---|
| Cache stampede | Many requests reload the same expired key | Request coalescing, locking, TTL jitter |
| Cache penetration | Repeated requests for nonexistent data | Negative caching, validation |
| Cache avalanche | Many keys expire together | TTL randomization |
| Stale data | Cached data is outdated | Invalidation and appropriate TTL |

### When to Use Caching

- Frequently accessed data.
- Expensive database queries.
- Read-heavy applications.
- Dashboard data.
- Configuration data.
- Reference/master data.

### When to Avoid Caching

- Data that changes extremely frequently.
- Data requiring strict freshness without an invalidation strategy.
- Very large data with little reuse.
- Sensitive data without appropriate security controls.

---

## 11. Database Replication

Database replication means maintaining copies of database data on multiple database servers.

It is used to improve:

- Read scalability.
- Availability.
- Disaster recovery.
- Fault tolerance.

### Primary-Replica Architecture

```text
             Spring Boot Application
                       |
                       v
                 Primary DB
                       |
                Replication
                       |
             +---------+---------+
             |                   |
             v                   v
         Replica 1            Replica 2
```

The primary database handles writes, and replicas receive replicated changes.

Read queries can be distributed across replicas where the application and consistency requirements allow it.

### Example

A telecom monitoring application has:

- 20% write operations.
- 80% read operations.

Instead of sending all queries to the primary database, read-only dashboard queries can be distributed across replicas.

```text
              Application
                   |
          +--------+--------+
          |                 |
          v                 v
       Writes             Reads
          |                 |
          v                 v
      Primary DB      Read Replicas
```

### Types of Replication

#### 11.1 Synchronous Replication

A write is acknowledged only after the configured synchronous replication conditions are satisfied.

Advantages:

- Can reduce the risk of losing acknowledged writes on participating replicas.

Disadvantages:

- Can increase write latency.
- Availability may be affected if synchronous replicas are unavailable.

#### 11.2 Asynchronous Replication

The primary acknowledges the write before replicas necessarily receive it.

Advantages:

- Lower write latency.
- Less dependency on immediate replica availability.

Disadvantages:

- Replication lag.
- A recently committed write may not yet be visible on a replica.
- Failover may lose recent writes depending on the replication design.

### Replication Lag

Replication lag is the delay between a change being committed on the primary and becoming available on a replica.

Example:

```text
Primary DB:
Account Balance = 5000

New Transaction:
Balance = 4000

Replica (before replication):
Balance = 5000

Replica (after replication):
Balance = 4000
```

### Read-After-Write Problem

Suppose a user updates a device status.

The application writes to the primary database and immediately reads from a replica.

If replication has not completed, the user may see the old status.

Solutions include:

- Read immediately from the primary after writes.
- Use session consistency or routing policies.
- Wait for replication to reach a suitable position.
- Use synchronous replication when appropriate.

### Database Failover

If the primary database fails, a replica may be promoted to become the new primary.

Production failover needs careful handling of:

- Replica promotion.
- Client reconnection.
- Split-brain prevention.
- Replication consistency.
- Data-loss objectives.
- Recovery time objectives.

**Important:** Replication is not the same as backup. Replication can also copy accidental deletes or corrupted data.

---

## 12. Sharding

Sharding is the technique of distributing data across multiple independent database servers.

Each server stores a subset of the complete dataset.

It is a form of horizontal data distribution.

### Example

Suppose a telecom application stores 100 million device metric records.

Keeping all records on one database may create storage, write-throughput, or query bottlenecks.

We distribute the data across three database shards.

```text
                 Application
                      |
                      v
                Shard Router
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Shard 1     Shard 2     Shard 3
       Devices     Devices     Devices
       1-100       101-200     201-300
```

Each shard owns a subset of the data.

### Sharding Strategies

#### 12.1 Range-Based Sharding

Data is distributed based on ranges of a key.

Example:

```text
Shard 1: Device IDs 1 - 100000
Shard 2: Device IDs 100001 - 200000
Shard 3: Device IDs 200001 - 300000
```

Advantages:

- Simple routing.
- Efficient range queries when aligned with the shard key.

Disadvantages:

- Uneven data distribution.
- Hotspots if new records concentrate in one range.

#### 12.2 Hash-Based Sharding

A hash function determines the shard.

Example:

```text
shard = hash(deviceId) % 3
```

Advantages:

- Often distributes records more evenly.
- Reduces dependence on sequential key ranges.

Disadvantages:

- Range queries can involve multiple shards.
- Changing shard count may require data redistribution.

#### 12.3 Geographic Sharding

Data is distributed based on geographical location.

Example:

```text
India Users     --> India Shard
Europe Users    --> Europe Shard
US Users        --> US Shard
```

Advantages:

- Can reduce regional latency.
- Supports regional data residency requirements.

Disadvantages:

- Cross-region queries are more complicated.
- Regional failover and data synchronization require careful design.

### Challenges of Sharding

- Choosing the shard key.
- Cross-shard joins.
- Cross-shard transactions.
- Uneven data distribution.
- Rebalancing data.
- Distributed query execution.
- Operational complexity.

### Sharding vs Replication

| Sharding | Replication |
|---|---|
| Distributes different subsets of data | Copies the same data |
| Improves data distribution and write scalability | Often improves read scalability and availability |
| Each shard owns part of the dataset | Each replica maintains a copy of replicated data |
| More complex cross-shard queries | May introduce replication lag |

### Interview Example

If a single PostgreSQL database cannot handle increasing writes, simply adding read replicas may not solve the write bottleneck.

Sharding may be considered to distribute write workloads across multiple database nodes, provided the data model and application can support it.

---

## 13. Partitioning

Partitioning divides a large table or dataset into smaller logical pieces called partitions.

The partitions may reside within the same database instance or be distributed depending on the database architecture.

### Example

A telecom application stores billions of network metric records.

Instead of maintaining one massive logical table, partition it by month.

```text
             metric_events
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Jan 2026 Feb 2026 Mar 2026
       Partition Partition Partition
```

A query for February can potentially scan only the February partition.

This is called partition pruning.

### Common Partitioning Strategies

#### 13.1 Range Partitioning

Rows are assigned based on value ranges.

Example:

```sql
CREATE TABLE metric_events (
    id BIGINT,
    device_id BIGINT,
    event_time TIMESTAMP
)
PARTITION BY RANGE (event_time);
```

Illustrative PostgreSQL partition:

```sql
CREATE TABLE metric_events_2026_01
PARTITION OF metric_events
FOR VALUES FROM ('2026-01-01')
TO ('2026-02-01');
```

Useful for:

- Time-series data.
- Transaction history.
- Logs.
- Audit records.

#### 13.2 List Partitioning

Rows are assigned based on predefined values.

Example:

```text
Region = INDIA  --> Partition 1
Region = EUROPE --> Partition 2
Region = US     --> Partition 3
```

#### 13.3 Hash Partitioning

Rows are distributed based on a hash function.

Useful when data needs a more even distribution based on a key.

### Benefits

- Partition pruning can reduce query work.
- Easier management of historical data.
- Faster archival or removal of old partitions.
- Better organization of large datasets.
- Can improve maintenance operations.

### Partitioning vs Sharding

| Partitioning | Sharding |
|---|---|
| Divides a dataset into partitions | Distributes data across independent database nodes |
| Can exist within one database | Usually spans multiple database servers |
| Helps manage and query large tables | Helps distribute storage and workload |
| Often managed by the database | May require application or routing coordination |
| Example: Monthly metric partitions | Device IDs distributed across database shards |

### Important Point

The terms are related and sometimes overlap in database products. In system design interviews, explain whether you mean table-level partitioning within one database or distribution across separate database nodes.

---

## 14. Content Delivery Network (CDN)

A CDN is a geographically distributed network of servers that delivers static and cacheable content closer to users.

It improves:

- Content delivery speed.
- Global user experience.
- Origin server scalability.
- Network efficiency.
- Availability of cached content.

### Without CDN

```text
User India  --------+
                    |
User Europe --------+----> Origin Server (US)
                    |
User US ------------+
```

All users access the same origin server.

Users far away from the origin may experience higher latency.

### With CDN

```text
                Origin Server
                     |
             CDN Distribution
                     |
        +------------+------------+
        |            |            |
        v            v            v
    India Edge   Europe Edge   US Edge
        |            |            |
        v            v            v
     Users        Users        Users
```

Users receive cached content from a nearby CDN edge location when available.

### How CDN Works

1. A user requests a static resource.
2. The request reaches the CDN.
3. The CDN checks whether the resource is cached.
4. If it is a cache hit, the CDN returns the cached resource.
5. If it is a cache miss, the CDN fetches the resource from the origin.
6. The CDN may cache the response based on its caching rules.

### What Can Be Cached?

- Images.
- CSS files.
- JavaScript bundles.
- Fonts.
- Videos.
- Public downloads.
- Public API responses where appropriate.

### What Should Not Be Cached Carelessly?

- User-specific private responses.
- Sensitive financial data.
- Authenticated API responses without correct cache controls.
- Frequently changing information without a freshness strategy.

### CDN Cache Management

Important concepts:

| Concept | Meaning |
|---|---|
| Cache hit | Requested content exists in edge cache |
| Cache miss | CDN must fetch from origin |
| TTL | How long cached content remains fresh |
| Cache invalidation | Removing outdated content |
| Cache key | Identifies which requests map to cached objects |
| Origin server | Original source of the content |

### AWS Example

Amazon CloudFront is a CDN service.

Typical architecture:

```text
React Application
       |
       v
Amazon CloudFront
       |
       +------> S3 (Static Files)
       |
       +------> Application Origin
```

A React application can serve JavaScript, CSS, images, and other static assets through CloudFront.

---

## 15. Connection Pooling

Connection pooling is the technique of maintaining a reusable set of database connections instead of creating a new database connection for every request.

Creating database connections repeatedly is expensive because it involves:

- Network communication.
- Authentication.
- Connection initialization.
- Database resource allocation.
- TLS negotiation when configured.

Connection pooling reduces this overhead.

### Without Connection Pooling

```text
Request 1 --> Create Connection --> Query --> Close
Request 2 --> Create Connection --> Query --> Close
Request 3 --> Create Connection --> Query --> Close
```

Every request creates and closes a new connection.

This can cause unnecessary overhead.

### With Connection Pooling

```text
             Spring Boot App
                    |
                    v
              HikariCP Pool
             /      |      \
            v       v       v
       Connection Connection Connection
            \       |       /
             \      |      /
                    v
                Database
```

The application borrows an existing connection from the pool and returns it after use.

### HikariCP

HikariCP is a high-performance JDBC connection pool commonly used by Spring Boot applications.

Example configuration:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/telecom
    username: app_user
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

These are illustrative values. Real settings should be based on application concurrency, database capacity, query duration, and deployment topology.

### Important Pool Parameters

| Parameter | Meaning |
|---|---|
| maximumPoolSize | Maximum number of connections in the pool |
| minimumIdle | Minimum number of idle connections to maintain |
| connectionTimeout | Maximum time to wait for a connection |
| idleTimeout | Maximum time an idle connection can remain in the pool |
| maxLifetime | Maximum lifetime of a pooled connection |

### Connection Pool Exhaustion

Suppose:

- Maximum pool size = 20.
- All 20 connections are currently in use.
- Another request needs a database connection.

The request must wait until a connection becomes available.

If the connection timeout expires, the request may fail.

### Common Causes

- Slow SQL queries.
- Long-running transactions.
- Connections not released correctly.
- Too many concurrent requests.
- Pool size too small.
- Database connection limit too low.

### Connection Pool Best Practices

1. Use try-with-resources for manually managed JDBC connections.
2. Keep transactions short.
3. Avoid unnecessary database calls.
4. Optimize slow SQL queries.
5. Monitor active, idle, and pending connections.
6. Configure pool size based on database capacity.
7. Avoid creating excessively large pools.

### Important Formula: Total Connections

If an application has multiple instances, total possible database connections can be approximated as:

\[
Total\ Connections =
Instance\ Count \times Pool\ Size
\]

Example:

- 5 Spring Boot instances.
- Maximum pool size = 20.

\[
5 \times 20 = 100
\]

The application could request up to 100 database connections.

If auto-scaling increases the number of instances to 20:

\[
20 \times 20 = 400
\]

The database must be able to support the resulting connection demand, or the architecture needs connection management such as an appropriate proxy or pooling strategy.

**Interview tip:** Increasing the HikariCP pool size is not always the solution. Too many concurrent database connections can reduce database performance.

---

# 16. How These Concepts Work Together

Consider a telecom monitoring platform that initially supports 1,000 devices but must eventually support 1 million devices.

### Initial Architecture

```text
              Users
                |
                v
         Spring Boot App
                |
                v
           PostgreSQL
```

This architecture may be sufficient for a small workload.

### Scaled Architecture

```text
                    Users
                      |
                      v
                CDN / WAF
                      |
                      v
                Load Balancer
                      |
             Auto Scaling Group
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Spring A    Spring B    Spring C
          |           |           |
          +-----------+-----------+
                      |
             +--------+--------+
             |                 |
             v                 v
         Redis Cache         Kafka
             |                 |
             v                 v
        Read Database     Consumers
             |                 |
             v                 v
          Replicas         Data Processing
                               |
                               v
                         Partitioned DB
                               |
                               v
                              S3
```

### Concept Mapping

| Requirement | Solution |
|---|---|
| More API requests | Horizontal scaling |
| More CPU/memory per instance | Vertical scaling |
| Distribute requests | Load balancer |
| Route traffic to backend services | Reverse proxy |
| Handle changing traffic | Auto-scaling |
| Reduce repeated database reads | Redis caching |
| Support read-heavy workloads | Database replication |
| Distribute large datasets | Sharding |
| Organize large tables | Partitioning |
| Deliver static assets globally | CDN |
| Reduce database connection overhead | Connection pooling |
| Support easy instance replacement | Stateless services |

---

# 17. Production Troubleshooting Scenarios

### Scenario 1: API Response Time Increases During Peak Traffic

**Possible causes:**

- Insufficient application instances.
- Database overload.
- Slow SQL queries.
- Cache misses.
- Thread pool exhaustion.
- Connection pool exhaustion.

**Investigation:**

1. Check API p95 and p99 latency.
2. Check CPU and memory.
3. Check active database connections.
4. Check SQL execution time.
5. Check Redis hit ratio.
6. Check request rate and traffic distribution.

**Solutions:**

- Add application instances.
- Optimize database queries.
- Add caching.
- Configure auto-scaling.
- Fix connection pool bottlenecks.

### Scenario 2: Application Instances Are Scaled, but the System Is Still Slow

**Root cause:**

The database may be the bottleneck.

Adding application instances increases the number of concurrent database requests and may make the situation worse.

**Solutions:**

- Optimize queries and indexes.
- Introduce caching.
- Use read replicas.
- Control connection concurrency.
- Partition or shard the data if justified.

### Scenario 3: Users Are Randomly Logged Out After Horizontal Scaling

**Root cause:**

Sessions are stored in local memory.

Requests are distributed across different application instances.

**Solutions:**

- Use JWT-based authentication where suitable.
- Use Spring Session with Redis.
- Configure session affinity if needed.

### Scenario 4: Dashboard Displays Old Data

**Possible causes:**

- Redis cache contains stale data.
- Application reads from a lagging database replica.
- Cache invalidation is missing.
- Data processing is asynchronous.

**Solutions:**

- Implement proper cache invalidation.
- Apply suitable TTL.
- Route read-after-write operations to the primary.
- Expose data freshness timestamps.

### Scenario 5: Database Connection Timeout After Auto-Scaling

**Root cause:**

The number of application instances increased, causing the combined connection pool capacity to exceed the database's available connection resources.

**Solutions:**

- Calculate total connection demand.
- Tune connection pool sizes.
- Optimize long-running transactions.
- Use a suitable database connection proxy.
- Set limits on application concurrency.

---

# 18. Common System Design Interview Questions

### Q1. What is scalability?

Scalability is the ability of a system to handle increased workload by adding resources without significantly degrading performance or reliability.

### Q2. What is the difference between vertical and horizontal scaling?

Vertical scaling increases resources on an existing machine. Horizontal scaling adds more machines or application instances to distribute workload.

### Q3. Why is horizontal scaling preferred for microservices?

It allows independent services to add instances based on their workload. Stateless services can distribute requests across multiple instances.

### Q4. What is a stateless service?

A stateless service does not depend on local state from previous requests. Each request can be processed by any healthy instance.

### Q5. What is a stateful service?

A stateful service maintains information across requests or operations. Examples include services using local sessions or maintaining workflow state.

### Q6. How do you scale a Spring Boot application?

Deploy multiple instances behind a load balancer, externalize session state, configure auto-scaling, optimize database access, and use caching.

### Q7. What is load balancing?

Load balancing distributes incoming traffic across multiple servers to improve availability, scalability, and resource utilization.

### Q8. What are common load balancing algorithms?

Round Robin, Weighted Round Robin, Least Connections, IP Hash, and Least Response Time.

### Q9. What is a reverse proxy?

A reverse proxy receives client requests and forwards them to backend servers. It can also provide TLS termination, routing, caching, and load balancing.

### Q10. What is the difference between a reverse proxy and a forward proxy?

A forward proxy represents clients and controls outbound requests. A reverse proxy represents backend servers and handles incoming requests.

### Q11. What is auto-scaling?

Auto-scaling automatically increases or decreases infrastructure capacity based on workload, resource utilization, or predefined schedules.

### Q12. What is the difference between auto-scaling and load balancing?

Auto-scaling changes the number of available instances. Load balancing distributes requests across those instances.

### Q13. Why is Redis used in scalable systems?

Redis provides low-latency data access and reduces repeated database queries, improving throughput and response time.

### Q14. What is database replication?

Replication maintains copies of database data on multiple servers to improve read scalability, availability, and recovery capabilities.

### Q15. What is replication lag?

Replication lag is the delay between a change being committed on the primary database and becoming visible on a replica.

### Q16. What is database sharding?

Sharding distributes different subsets of data across independent database servers to distribute storage and workload.

### Q17. What is database partitioning?

Partitioning divides a large table into smaller logical partitions, often to improve data management and query performance.

### Q18. What is the difference between sharding and partitioning?

Partitioning often refers to dividing a table into logical pieces, potentially within one database. Sharding distributes data across independent database nodes.

### Q19. What is a CDN?

A Content Delivery Network delivers cached content from geographically distributed edge servers closer to users.

### Q20. Why is connection pooling required?

Creating a new database connection for every request is expensive. Connection pooling reuses existing connections and reduces connection initialization overhead.

### Q21. What happens when the database connection pool is exhausted?

New requests wait for an available connection. If the connection timeout expires, they fail with a connection acquisition timeout.

### Q22. Can horizontal scaling solve every performance problem?

No. It can increase application processing capacity, but database bottlenecks, network limits, external service constraints, and shared-resource contention may remain.

### Q23. Why can adding more application instances make database performance worse?

Each instance may create additional database connections and concurrent queries, increasing database contention and resource consumption.

### Q24. What is the relationship between load balancing and stateless services?

Stateless services allow a load balancer to route each request to any healthy instance without requiring the same instance to maintain the user's local session.

### Q25. How would you scale a read-heavy application?

Use caching, database read replicas, query optimization, CDN for cacheable content, and horizontal scaling of application instances.

---

# 19. Quick Revision Cheat Sheet

| Concept | Key point |
|---|---|
| Vertical scaling | Increase resources of one machine |
| Horizontal scaling | Add more machines |
| Stateless service | No dependency on local previous-request state |
| Stateful service | Maintains state across operations |
| Load balancing | Distributes requests across servers |
| Reverse proxy | Receives and forwards client requests |
| Auto-scaling | Automatically changes instance count |
| Caching | Stores frequently accessed data in a faster layer |
| Replication | Maintains copies of the same data |
| Sharding | Distributes different data subsets across nodes |
| Partitioning | Divides a large table into smaller partitions |
| CDN | Delivers content from distributed edge locations |
| Connection pooling | Reuses database connections |
| Sticky session | Routes a client to a particular instance |
| Replication lag | Delay before replica receives changes |
| Cache invalidation | Removes or updates outdated cached data |
| HikariCP | Common Java JDBC connection pool |
| HPA | Kubernetes Horizontal Pod Autoscaler |

---

# 20. SDE-2 Interview Checklist

- [ ] Explain vertical vs horizontal scaling with architecture diagrams.
- [ ] Explain stateless vs stateful services.
- [ ] Explain how JWT helps build stateless APIs.
- [ ] Explain how Redis can store shared session state.
- [ ] Explain load balancing algorithms.
- [ ] Differentiate Layer 4 and Layer 7 load balancing.
- [ ] Explain reverse proxy vs forward proxy.
- [ ] Differentiate reverse proxy and load balancer.
- [ ] Explain AWS ALB and NLB.
- [ ] Explain reactive, scheduled, and predictive auto-scaling.
- [ ] Explain Kubernetes HPA.
- [ ] Explain cache-aside and cache invalidation.
- [ ] Explain cache stampede, penetration, and avalanche.
- [ ] Explain primary-replica database architecture.
- [ ] Explain synchronous vs asynchronous replication.
- [ ] Explain replication lag and read-after-write consistency.
- [ ] Explain sharding strategies and shard-key selection.
- [ ] Differentiate sharding and partitioning.
- [ ] Explain partition pruning.
- [ ] Explain CDN cache hits, misses, and TTL.
- [ ] Explain HikariCP configuration and connection pool exhaustion.
- [ ] Calculate total database connections across multiple application instances.
- [ ] Identify bottlenecks that horizontal scaling cannot solve.

## Final Interview Strategy

When an interviewer asks, "How would you scale this application?", structure your answer:

1. Identify the bottleneck using metrics.
2. Scale the application horizontally if application capacity is insufficient.
3. Add load balancing and health checks.
4. Ensure services are stateless or use shared state.
5. Add caching for frequently accessed data.
6. Optimize database queries and connection pools.
7. Use replication for read scalability.
8. Consider partitioning or sharding for large datasets.
9. Use auto-scaling for changing workloads.
10. Use CDN for static and cacheable content.
11. Monitor latency, throughput, errors, and infrastructure costs.

**Key principle:** Scale the bottleneck, not every component blindly. A scalable architecture distributes workload efficiently while keeping shared dependencies, data consistency, reliability, and cost under control.




# 14.3 Architecture Patterns

## 1. Introduction to Architecture Patterns

Software architecture patterns define how an application is structured, how its components communicate, and how responsibilities are distributed.

They help engineers build systems that are:

- Maintainable.
- Scalable.
- Testable.
- Reliable.
- Extensible.
- Easier to understand.
- Easier to deploy and operate.

### Why Architecture Patterns Matter

Consider a telecom governance platform with the following requirements:

- Manage network devices.
- Collect operational metrics.
- Manage compliance controls.
- Generate reports.
- Send notifications.
- Integrate with external systems.
- Support thousands of users.

Without a proper architecture, business logic, database queries, API handling, and integrations can become tightly coupled.

Architecture patterns provide ways to organize these responsibilities.

### Common Architecture Patterns

| Pattern | Main idea |
|---|---|
| Layered architecture | Organize code into horizontal layers |
| Clean architecture | Keep business logic independent of infrastructure |
| Hexagonal architecture | Isolate business logic behind ports and adapters |
| Event-driven architecture | Communicate through events |
| Microservices | Build independently deployable services |
| Modular monolith | One deployable application with well-defined modules |
| CQRS | Separate read and write models |
| Event sourcing | Store state changes as an event history |
| Serverless | Run application logic using managed execution services |
| Multi-tenant | Serve multiple customers from a shared application |

---

# 2. Layered Architecture

Layered architecture organizes an application into different logical layers.

Each layer has a specific responsibility and communicates with other layers through defined interfaces.

It is also commonly called N-tier architecture, although strictly speaking, logical layers and physical deployment tiers are different concepts.

### Common Layers

1. Presentation Layer.
2. Business Logic Layer.
3. Persistence Layer.
4. Database Layer.

### Architecture Diagram

```text
+----------------------------------+
|         Presentation Layer       |
|                                  |
| REST Controllers / APIs          |
+----------------------------------+
                 |
                 v
+----------------------------------+
|          Business Layer          |
|                                  |
| Services / Business Rules        |
+----------------------------------+
                 |
                 v
+----------------------------------+
|         Persistence Layer        |
|                                  |
| Repositories / DAOs               |
+----------------------------------+
                 |
                 v
+----------------------------------+
|           Database               |
|                                  |
| PostgreSQL / MySQL               |
+----------------------------------+
```

### Responsibilities

| Layer | Responsibility | Example |
|---|---|---|
| Presentation | Handles HTTP requests and responses | `DeviceController` |
| Business | Executes business rules | `DeviceService` |
| Persistence | Performs data access | `DeviceRepository` |
| Database | Stores persistent information | PostgreSQL |

### Spring Boot Example

**Controller Layer**

```java
@RestController
@RequestMapping("/api/devices")
public class DeviceController {

    private final DeviceService deviceService;

    public DeviceController(DeviceService deviceService) {
        this.deviceService = deviceService;
    }

    @GetMapping("/{id}")
    public DeviceDto getDevice(@PathVariable Long id) {
        return deviceService.getDevice(id);
    }
}
```

**Service Layer**

```java
@Service
public class DeviceService {

    private final DeviceRepository repository;

    public DeviceService(DeviceRepository repository) {
        this.repository = repository;
    }

    public DeviceDto getDevice(Long id) {

        Device device = repository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Device not found"));

        return new DeviceDto(
                device.getId(),
                device.getName()
        );
    }
}
```

**Repository Layer**

```java
@Repository
public interface DeviceRepository
        extends JpaRepository<Device, Long> {
}
```

### Request Flow

```text
HTTP Request
     |
     v
DeviceController
     |
     v
DeviceService
     |
     v
DeviceRepository
     |
     v
PostgreSQL
     |
     v
Response
```

### Advantages

- Simple to understand.
- Clear separation of responsibilities.
- Easy for beginners and enterprise teams.
- Works well with Spring Boot applications.
- Supports unit testing of individual layers.

### Disadvantages

- Business logic can become tightly coupled to persistence.
- Large applications may develop oversized service classes.
- Dependencies can flow in the wrong direction.
- Changes to infrastructure may affect business logic.
- Layers can become unnecessary pass-through components.

### When to Use

- CRUD applications.
- Traditional enterprise applications.
- Small and medium-sized systems.
- Applications where simple development and maintainability are priorities.

### Interview Tip

Layered architecture is a good starting point, but it does not automatically guarantee loose coupling. The dependency direction and responsibility boundaries still matter.

---

# 3. Clean Architecture

Clean architecture is an architectural approach that keeps business logic independent of external technologies such as databases, frameworks, and user interfaces.

The central principle is:

**Dependencies should point inward toward business rules.**

The domain and application logic should not depend directly on infrastructure details.

### Main Layers

1. Entities / Domain.
2. Use Cases / Application.
3. Interface Adapters.
4. Frameworks and Infrastructure.

### Architecture Diagram

```text
+-----------------------------------------+
|       Frameworks & Infrastructure       |
|                                         |
| Spring Boot / PostgreSQL / Kafka        |
|                                         |
|  +----------------------------------+   |
|  |       Interface Adapters         |   |
|  |                                  |   |
|  | Controllers / Presenters         |   |
|  | Repository Implementations       |   |
|  |                                  |   |
|  |  +---------------------------+   |   |
|  |  |      Application Layer    |   |   |
|  |  |                           |   |   |
|  |  |       Use Cases           |   |   |
|  |  |                           |   |   |
|  |  |  +--------------------+   |   |   |
|  |  |  |   Domain Layer     |   |   |   |
|  |  |  |                    |   |   |   |
|  |  |  | Entities / Rules   |   |   |   |
|  |  |  +--------------------+   |   |   |
|  |  +---------------------------+   |   |
|  +----------------------------------+   |
+-----------------------------------------+

Dependency direction: Outside ---> Inside
```

### 3.1 Domain Layer

Contains core business concepts and rules.

Example:

```java
public class Device {

    private final Long id;
    private final String name;

    public Device(Long id, String name) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException(
                    "Device name is required");
        }

        this.id = id;
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

The domain object does not need to know about Spring Boot, PostgreSQL, or HTTP.

### 3.2 Application Layer

Contains use cases that coordinate business operations.

Example:

```java
public interface DeviceRepository {
    Optional<Device> findById(Long id);
}
```

```java
public class GetDeviceUseCase {

    private final DeviceRepository repository;

    public GetDeviceUseCase(DeviceRepository repository) {
        this.repository = repository;
    }

    public Device execute(Long id) {
        return repository.findById(id)
                .orElseThrow(() ->
                    new IllegalArgumentException(
                        "Device not found"));
    }
}
```

The use case depends on an abstraction, not a concrete database repository.

### 3.3 Infrastructure Layer

Provides the actual implementation.

```java
@Repository
public class JpaDeviceRepository
        implements DeviceRepository {

    private final SpringDataDeviceRepository repository;

    public JpaDeviceRepository(
            SpringDataDeviceRepository repository) {
        this.repository = repository;
    }

    @Override
    public Optional<Device> findById(Long id) {

        return repository.findById(id)
                .map(entity ->
                    new Device(
                        entity.getId(),
                        entity.getName()
                    )
                );
    }
}
```

### Dependency Inversion

The application defines an abstraction, and infrastructure implements it.

```text
GetDeviceUseCase
       |
       v
DeviceRepository Interface
       ^
       |
JpaDeviceRepository
       |
       v
Spring Data JPA
       |
       v
PostgreSQL
```

### Advantages

- Business logic is independent of infrastructure.
- Easier unit testing.
- Database technology can be changed more easily.
- Framework dependencies are isolated.
- Better maintainability for complex business systems.

### Disadvantages

- More interfaces and abstractions.
- More initial development effort.
- Can become over-engineered for simple CRUD applications.
- Requires developers to understand dependency direction.

### When to Use

- Complex enterprise applications.
- Systems with important business rules.
- Applications requiring long-term maintainability.
- Applications where infrastructure may change.
- Systems requiring extensive unit testing.

### Interview Tip

Clean architecture is not about creating many layers. It is about protecting business rules from infrastructure changes.

---

# 4. Hexagonal Architecture

Hexagonal architecture is also known as **Ports and Adapters architecture**.

It isolates the core business logic from external systems using ports and adapters.

The application core defines what it needs through ports. Adapters implement communication with external technologies.

### Main Components

**1. Domain / Application Core**

Contains business logic and use cases.

**2. Ports**

Interfaces that define how the core communicates with external systems.

Two common categories:

- Inbound ports: Define operations that can be invoked by external actors.
- Outbound ports: Define dependencies required by the application.

**3. Adapters**

Implement communication with external systems.

Examples:

- REST controller.
- Kafka consumer.
- PostgreSQL repository.
- Redis adapter.
- External API client.

### Architecture Diagram

```text
             REST Controller
                    |
                    v
              Inbound Port
                    |
                    v
+-----------------------------------+
|                                   |
|          Application Core         |
|                                   |
|          Domain Logic             |
|                                   |
+-----------------------------------+
                    |
                    v
              Outbound Port
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Database   Kafka     Redis
       Adapter   Adapter   Adapter
```

### Example: Device Registration

Suppose a device registration operation needs to:

1. Validate device details.
2. Save the device.
3. Publish a device-registered event.

The application defines an outbound port:

```java
public interface DeviceEventPublisher {
    void publish(Device device);
}
```

The application use case depends on the interface:

```java
public class RegisterDeviceUseCase {

    private final DeviceRepository repository;
    private final DeviceEventPublisher eventPublisher;

    public RegisterDeviceUseCase(
            DeviceRepository repository,
            DeviceEventPublisher eventPublisher) {
        this.repository = repository;
        this.eventPublisher = eventPublisher;
    }

    public Device register(Device device) {

        Device saved = repository.save(device);

        eventPublisher.publish(saved);

        return saved;
    }
}
```

Kafka adapter:

```java
@Component
public class KafkaDeviceEventAdapter
        implements DeviceEventPublisher {

    private final KafkaTemplate<String, Device> kafkaTemplate;

    public KafkaDeviceEventAdapter(
            KafkaTemplate<String, Device> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    @Override
    public void publish(Device device) {
        kafkaTemplate.send(
                "device-events",
                device.getId().toString(),
                device
        );
    }
}
```

The application core does not directly depend on Kafka APIs.

### Advantages

- External technologies are replaceable.
- Business logic can be tested independently.
- Supports multiple input mechanisms.
- Clear integration boundaries.
- Useful for event-driven and integration-heavy systems.

### Disadvantages

- More interfaces and adapters.
- Additional architectural complexity.
- Requires careful dependency management.
- Can be excessive for very small applications.

### When to Use

- Applications integrating with many external systems.
- Applications supporting both REST and messaging inputs.
- Complex business domains.
- Systems requiring replaceable infrastructure.

---

# 5. Clean Architecture vs Hexagonal Architecture vs Layered Architecture

These patterns are related but emphasize different architectural ideas.

| Aspect | Layered | Clean | Hexagonal |
|---|---|---|---|
| Main focus | Separation into layers | Independence of business rules | Isolation through ports and adapters |
| Structure | Horizontal layers | Concentric dependency boundaries | Application core with ports/adapters |
| Dependency direction | Often top-down | Inward | Toward application core |
| External systems | Usually accessed through lower layers | Kept outside core | Connected through adapters |
| Testing | Layer-based | Business logic tested independently | Core tested using port implementations |
| Complexity | Low to medium | Medium to high | Medium to high |

### Important Relationship

Clean architecture and hexagonal architecture share similar goals:

- Keep business logic independent.
- Use abstractions at boundaries.
- Separate infrastructure concerns.
- Improve testability.

They are not completely unrelated alternatives. A system can combine ideas from both.

---

# 6. Event-Driven Architecture

Event-driven architecture (EDA) is an architecture where components communicate by producing and consuming events.

An event represents something that has happened in the system.

Examples:

- DeviceRegistered.
- PaymentCompleted.
- OrderCreated.
- ComplianceControlUpdated.
- AlertGenerated.

### Main Components

1. Event Producer.
2. Event Broker.
3. Event Consumer.
4. Event Schema.
5. Event Processing and Monitoring.

### Architecture Diagram

```text
+------------------+
| Device Service   |
| Event Producer   |
+------------------+
         |
         v
+------------------+
|   Kafka Topic    |
|  device-events   |
+------------------+
         |
    +----+-----+
    |          |
    v          v
+---------+ +-------------+
| Alert   | | Analytics   |
| Service | | Service     |
+---------+ +-------------+
```

The Device Service publishes an event. Multiple consumers independently react to it.

### Spring Boot Kafka Example

Producer:

```java
@Service
public class DeviceEventProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public DeviceEventProducer(
            KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(Long deviceId) {

        String event = """
            {
              "eventType": "DEVICE_REGISTERED",
              "deviceId": %d
            }
            """.formatted(deviceId);

        kafkaTemplate.send(
                "device-events",
                deviceId.toString(),
                event
        );
    }
}
```

Consumer:

```java
@Component
public class DeviceEventConsumer {

    @KafkaListener(
        topics = "device-events",
        groupId = "alert-service"
    )
    public void consume(String event) {
        System.out.println("Received event: " + event);
    }
}
```

### Event vs Command

| Event | Command |
|---|---|
| Represents something that happened | Requests an action |
| Usually written in past tense | Usually written as an instruction |
| Consumers react to it | A receiver is expected to handle it |
| Example: PaymentCompleted | Example: ProcessPayment |

### Synchronous vs Event-Driven Communication

**Synchronous:**

```text
Service A
    |
    | HTTP Request
    v
Service B
    |
    | HTTP Response
    v
Service A
```

Service A waits for Service B to respond.

**Event-driven:**

```text
Service A
    |
    v
Kafka Topic
    |
    v
Service B
```

Service A publishes an event without waiting for every consumer to finish processing it.

### Advantages

- Loose coupling.
- Asynchronous processing.
- Independent consumer scaling.
- Better handling of traffic bursts.
- Multiple consumers can use the same event.
- Supports event-driven workflows.

### Disadvantages

- Eventual consistency.
- More complex debugging.
- Duplicate message handling.
- Event ordering challenges.
- Schema evolution.
- Message delivery and retry complexity.

### Important Production Considerations

- Idempotent consumers.
- Retry policies.
- Dead-letter topics.
- Event versioning.
- Schema validation.
- Outbox pattern.
- Monitoring consumer lag.
- Correlation IDs and distributed tracing.

### When to Use

- High-volume data ingestion.
- Notification systems.
- Audit events.
- Asynchronous business workflows.
- Integrations between independent services.
- Real-time analytics.

---

# 7. Microservices Architecture

Microservices architecture structures an application as a collection of small, independently deployable services.

Each service owns a specific business capability and can evolve independently.

### Example: Telecom Governance Platform

Possible services:

- Device Management Service.
- Metric Collection Service.
- Compliance Service.
- Alert Service.
- Reporting Service.
- User Management Service.

### Architecture Diagram

```text
                  React UI
                     |
                     v
                API Gateway
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
 Device Service  Compliance     User Service
       |          Service           |
       v             v              v
 Device DB       Compliance DB    User DB

       |
       v
    Kafka
       |
   +---+-----------+
   |               |
   v               v
Alert Service   Analytics Service
   |               |
   v               v
Alert DB        Analytics DB
```

### Characteristics

1. Independently deployable services.
2. Business-capability-oriented boundaries.
3. Loose coupling.
4. Independent scaling.
5. Explicit service communication.
6. Independent data ownership.

### Database per Service

Each service owns its data.

For example:

```text
Device Service       --> Device DB
Compliance Service   --> Compliance DB
Alert Service        --> Alert DB
User Service         --> User DB
```

Other services should access business capabilities through APIs or events rather than directly querying another service's private database.

### Communication

Microservices commonly communicate using:

**Synchronous communication:**

- REST.
- gRPC.

**Asynchronous communication:**

- Kafka.
- RabbitMQ.
- Cloud messaging services.

### Advantages

- Independent deployment.
- Independent scaling.
- Technology flexibility.
- Clear service ownership.
- Fault isolation when designed correctly.
- Teams can work independently.

### Disadvantages

- Network failures.
- Distributed transactions.
- Eventual consistency.
- Service discovery.
- Distributed monitoring.
- More deployment complexity.
- Higher infrastructure and operational costs.

### When to Use

- Large systems with multiple business capabilities.
- Independent teams and deployment cycles.
- Services with different scaling requirements.
- Complex domains requiring clear service boundaries.

### When Not to Use

- Small applications.
- Simple CRUD systems.
- Teams without distributed-systems operational maturity.
- Systems where service boundaries are not understood.

**Interview tip:** Do not split an application into microservices just because the architecture looks modern. First identify business boundaries and deployment requirements.

---

# 8. Modular Monolith

A modular monolith is a single deployable application divided into well-defined internal modules.

Each module owns a specific business capability and has clear boundaries.

Unlike traditional tightly coupled monoliths, modules should interact through defined interfaces rather than directly accessing each other's internals.

### Architecture Diagram

```text
             Single Application
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
 Device Module  Compliance     Notification
                    Module        Module
       |             |             |
       +-------------+-------------+
                     |
                     v
                  Database
```

All modules are deployed together as one application, but they remain logically separated.

### Example Package Structure

```text
com.telecom.platform
    |
    +-- device
    |     +-- api
    |     +-- application
    |     +-- domain
    |     +-- infrastructure
    |
    +-- compliance
    |     +-- api
    |     +-- application
    |     +-- domain
    |     +-- infrastructure
    |
    +-- notification
          +-- api
          +-- application
          +-- domain
          +-- infrastructure
```

### Characteristics

- One deployable application.
- Separate business modules.
- Clear module ownership.
- Controlled communication.
- Shared runtime.
- Often a shared database, with logical data ownership boundaries.

### Advantages

- Easier to develop than microservices.
- Simpler deployment.
- No mandatory network calls between modules.
- Easier local debugging.
- Lower infrastructure complexity.
- Provides a migration path toward microservices.

### Disadvantages

- Modules share deployment lifecycle.
- One application failure may affect all modules.
- Independent scaling is limited.
- Poor module boundaries can create a tightly coupled monolith.

### Modular Monolith vs Microservices

| Modular monolith | Microservices |
|---|---|
| One deployable application | Multiple deployable services |
| Usually one runtime | Multiple independent runtimes |
| In-process communication | Network or messaging communication |
| Simpler deployment | More complex deployment |
| Shared infrastructure is common | Infrastructure can be independent |
| Scaling generally applies to the application | Services can scale independently |
| Lower operational overhead | Higher operational overhead |

### When to Use

- New products with uncertain service boundaries.
- Small or medium-sized engineering teams.
- Systems that need modularity without distributed complexity.
- Applications where independent deployment is not yet necessary.

### Interview Tip

A modular monolith is often a good starting point. As business capabilities and scaling requirements become clearer, selected modules can be extracted into independent services.

---

# 9. CQRS (Command Query Responsibility Segregation)

CQRS is an architectural pattern that separates operations that change data from operations that read data.

It uses two different models:

- Command Model: Handles writes and business operations.
- Query Model: Handles reads and data retrieval.

### Command vs Query

**Command:** Changes application state.

Examples:

- RegisterDevice.
- UpdateDeviceStatus.
- CreateComplianceControl.
- ApproveAudit.

**Query:** Reads application state without changing it.

Examples:

- GetDeviceDetails.
- GetComplianceDashboard.
- GetHistoricalMetrics.

### Architecture Diagram

```text
                 Client
                   |
                   v
                API Layer
                   |
           +-------+-------+
           |               |
           v               v
       Commands          Queries
           |               |
           v               v
     Command Model     Query Model
           |               |
           v               v
      Write Store       Read Store
           |               ^
           |               |
           +---- Events ---+
```

The read model may be updated asynchronously from write-side changes.

### Example

A compliance application supports:

- Updating compliance controls.
- Displaying dashboards containing thousands of controls.

If the read workload is significantly different from the write workload, separate models can help optimize each side.

### Spring Boot Example

Command:

```java
public record UpdateDeviceStatusCommand(
        Long deviceId,
        String status
) {}
```

Command handler:

```java
@Service
public class UpdateDeviceStatusHandler {

    private final DeviceRepository repository;

    public UpdateDeviceStatusHandler(
            DeviceRepository repository) {
        this.repository = repository;
    }

    public void handle(UpdateDeviceStatusCommand command) {

        Device device = repository.findById(
                command.deviceId()
        ).orElseThrow();

        device.setStatus(command.status());

        repository.save(device);
    }
}
```

Query:

```java
public record GetDeviceQuery(Long deviceId) {}
```

Query handler:

```java
@Service
public class GetDeviceHandler {

    private final DeviceReadRepository repository;

    public GetDeviceHandler(
            DeviceReadRepository repository) {
        this.repository = repository;
    }

    public DeviceDto handle(GetDeviceQuery query) {

        return repository.findDeviceDto(
                query.deviceId()
        );
    }
}
```

### CQRS Does Not Require Separate Databases

CQRS can be implemented at different levels.

**Basic CQRS:**

Separate command and query models within one application, potentially using one database.

**Advanced CQRS:**

Separate write and read databases, with events or another synchronization mechanism updating the read model.

### Advantages

- Optimizes read and write workloads independently.
- Supports specialized read models.
- Can improve complex dashboard queries.
- Helps separate business operations from reporting.
- Enables independent scaling of read and write components.

### Disadvantages

- Additional application complexity.
- Synchronization between read and write models.
- Eventual consistency in asynchronous implementations.
- More infrastructure and monitoring.
- Increased testing effort.

### When to Use

- Read-heavy applications.
- Complex reporting and dashboard workloads.
- Systems with different read/write scaling requirements.
- Applications where read models need denormalized data.

### When Not to Use

- Simple CRUD applications.
- Applications with low query complexity.
- Systems where separate models add more complexity than value.

---

# 10. Event Sourcing

Event sourcing is an architectural pattern in which application state is stored as a sequence of events rather than only storing the latest state.

Each event represents a change that happened to an entity.

The current state is reconstructed by replaying its events.

### Traditional Database Approach

A device table stores its latest status.

```text
device_id | status
----------|--------
101       | ACTIVE
```

Previous changes may not be available unless audit history is stored separately.

### Event Sourcing Approach

Instead of storing only the latest state, the system stores events:

```text
DeviceRegistered
DeviceActivated
DeviceStatusChanged
DeviceDeactivated
```

The current state is derived from these events.

### Architecture Diagram

```text
             Client Command
                   |
                   v
              Command Handler
                   |
                   v
             Event Store
                   |
             Event Stream
                   |
          +--------+--------+
          |                 |
          v                 v
     State Builder      Analytics
          |
          v
     Current State
       / Read Model
```

### Example: Device Lifecycle

Suppose device 101 has these events:

```text
1. DeviceRegistered
   deviceId = 101

2. DeviceActivated
   deviceId = 101

3. DeviceStatusChanged
   status = MAINTENANCE

4. DeviceActivated
   deviceId = 101
```

The current state is derived by applying the events in sequence.

```text
Registered
    |
    v
Active
    |
    v
Maintenance
    |
    v
Active
```

### Event Store Example

A simplified event table:

| event_id | aggregate_id | event_type | event_data |
|---|---|---|---|
| 1 | 101 | DeviceRegistered | Device details |
| 2 | 101 | DeviceActivated | Activation details |
| 3 | 101 | StatusChanged | Maintenance |
| 4 | 101 | DeviceActivated | Activation details |

In a production event store, event ordering, concurrency control, schema evolution, and event metadata must be handled carefully.

### Snapshotting

Replaying millions of events every time can be expensive.

Snapshots store the state after a particular event sequence.

Example:

```text
Events 1-1000
      |
      v
  Snapshot 1000
      |
      v
Events 1001-1050
      |
      v
Current State
```

Instead of replaying all 1,050 events, the system loads snapshot 1,000 and applies the remaining 50 events.

### Event Sourcing vs Audit Logging

| Event sourcing | Audit logging |
|---|---|
| Events are the source of truth for application state | Logs record important activities |
| Current state is reconstructed from events | Current state is usually stored separately |
| Requires event replay and evolution strategies | Usually used for traceability |
| Core application architecture | Supporting operational or compliance capability |

### Advantages

- Complete history of state changes.
- Strong auditability.
- Supports historical reconstruction.
- Enables alternative projections.
- Useful for complex business workflows.

### Disadvantages

- More complex event management.
- Event schema evolution.
- Event replay can be expensive.
- Eventual consistency in projections.
- Sensitive data deletion and retention can be difficult.
- Requires concurrency and ordering controls.

### When to Use

- Financial transaction systems.
- Audit-heavy applications.
- Complex workflows.
- Systems requiring historical state reconstruction.
- Domains where business events have long-term value.

---

# 11. CQRS vs Event Sourcing

These patterns are often used together, but they solve different problems.

| CQRS | Event sourcing |
|---|---|
| Separates read and write models | Stores changes as an event sequence |
| Focuses on command/query separation | Focuses on state persistence and history |
| Can use a traditional database | Uses events as the source of truth |
| Does not require event storage | Requires an event store or equivalent durable event log |
| Can be implemented independently | Can be implemented independently |

### Combined Architecture

```text
                Client
                  |
                  v
              Commands
                  |
                  v
             Command Handler
                  |
                  v
              Event Store
                  |
                  v
             Event Publisher
                  |
                  v
                Kafka
                  |
          +-------+-------+
          |               |
          v               v
      Read Model       Analytics
          |
          v
      Query API
          |
          v
        Client
```

Here:

- Event sourcing stores the sequence of business events.
- CQRS separates command processing from query processing.
- Kafka distributes events to projection builders and other consumers.

**Important:** Kafka is not automatically an event store. A Kafka topic can retain events for a configured period, but an event-sourcing implementation also needs suitable event identity, ordering, concurrency, replay, and long-term persistence guarantees.

---

# 12. Serverless Architecture

Serverless architecture is an approach where cloud providers manage much of the underlying infrastructure, including server provisioning and execution capacity.

Developers focus primarily on application code and business logic.

Serverless does not mean there are no servers. It means server management is abstracted from the application developer.

### Common Serverless Services

| Provider | Services |
|---|---|
| AWS | Lambda, API Gateway, DynamoDB, S3, EventBridge |
| Azure | Azure Functions, API Management, Cosmos DB |
| Google Cloud | Cloud Run, Cloud Functions, Firestore |

### Architecture Diagram

```text
                Client
                   |
                   v
              API Gateway
                   |
                   v
               Lambda
                   |
          +--------+--------+
          |                 |
          v                 v
       DynamoDB            S3
          |
          v
       EventBridge
          |
          v
     Another Lambda
```

### How It Works

1. A client sends a request.
2. API Gateway receives the request.
3. API Gateway invokes a serverless function.
4. The function executes business logic.
5. The function interacts with managed services.
6. The response is returned to the client.

### AWS Lambda Example

A Lambda function can process a device-registration event.

```java
public class DeviceHandler
        implements RequestHandler<Map<String, Object>, String> {

    @Override
    public String handleRequest(
            Map<String, Object> event,
            Context context) {

        String deviceId = String.valueOf(
                event.get("deviceId")
        );

        context.getLogger().log(
                "Processing device: " + deviceId
        );

        return "Device processed: " + deviceId;
    }
}
```

This is a simplified AWS Lambda Java handler example.

### Characteristics

- Managed execution infrastructure.
- Event-driven execution.
- Automatic scaling within configured service limits.
- Usage-based billing models.
- Short-lived or request-oriented execution for many function services.
- Integration with cloud-managed services.

### Advantages

- Less infrastructure management.
- Automatic scaling.
- Faster development for event-driven workloads.
- Suitable for irregular traffic.
- Pay-per-use pricing can reduce idle infrastructure costs.

### Disadvantages

- Cold-start latency in some configurations.
- Execution duration and resource limits.
- Vendor lock-in.
- Distributed debugging complexity.
- Cost can increase with sustained high traffic.
- Runtime and concurrency limits must be considered.

### Cold Start

A cold start occurs when a serverless platform needs to initialize an execution environment before processing a request.

It can add latency due to:

- Runtime initialization.
- Dependency loading.
- Application initialization.
- Network or resource setup.

Warm execution environments can reduce this overhead, but applications should not assume an environment remains available indefinitely.

### When to Use

- File processing.
- Scheduled jobs.
- Webhooks.
- Lightweight APIs.
- Event-driven processing.
- Infrequent workloads.
- Background automation.

### When Not to Use

- Workloads requiring long-running processes beyond platform limits.
- Applications requiring specialized persistent local state.
- Extremely latency-sensitive workloads where cold starts are unacceptable without mitigation.
- Workloads where sustained execution makes serverless more expensive than alternatives.

---

# 13. Multi-Tenant Architecture

Multi-tenant architecture allows one application or platform to serve multiple customers, organizations, or tenants.

Each tenant shares the application infrastructure but must have appropriate isolation for its data and configuration.

### Example

Consider a SaaS telecom governance platform.

It serves three organizations:

- Tenant A: Telecom Operator A.
- Tenant B: Telecom Operator B.
- Tenant C: Telecom Operator C.

All organizations use the same application, but each tenant should access only its own data.

### Architecture Diagram

```text
             SaaS Platform
                   |
                   v
              API Gateway
                   |
                   v
          Tenant Identification
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Tenant A Tenant B Tenant C
          |        |        |
          +--------+--------+
                   |
                   v
             Data Isolation
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Data A   Data B   Data C
```

The logical architecture may be shared even when the physical storage is separated.

### Important Concepts

**1. Tenant Identification**

Determine which tenant owns the current request.

Tenant identity may come from:

- Authenticated JWT claims.
- Server-side session context.
- A verified subdomain.
- An API key mapped to a tenant.

Never trust a client-supplied tenant ID without validating it against the authenticated identity and authorization rules.

**2. Tenant Isolation**

Ensure one tenant cannot access another tenant's data.

**3. Tenant Configuration**

Maintain tenant-specific settings such as:

- Branding.
- Feature flags.
- User limits.
- Retention policies.
- Integration configuration.
- Regional settings.

**4. Tenant-Level Authorization**

Users should have permissions within their own tenant.

### Multi-Tenant Database Models

#### 13.1 Shared Database, Shared Schema

All tenants use the same database and tables.

A `tenant_id` column separates their records.

```text
device
--------------------------------
id | tenant_id | device_name
--------------------------------
1  | TENANT_A  | Device 101
2  | TENANT_B  | Device 201
3  | TENANT_A  | Device 102
```

Example SQL:

```sql
SELECT *
FROM device
WHERE tenant_id = 'TENANT_A';
```

Advantages:

- Lower infrastructure cost.
- Easier database management.
- Efficient resource utilization.

Disadvantages:

- Requires strict tenant isolation.
- Risk of accidental cross-tenant data exposure.
- Shared resources can create noisy-neighbor problems.

#### 13.2 Shared Database, Separate Schemas

Each tenant has a separate database schema.

```text
PostgreSQL
    |
    +-- tenant_a schema
    |
    +-- tenant_b schema
    |
    +-- tenant_c schema
```

Advantages:

- Better logical isolation.
- Easier tenant-level schema management.

Disadvantages:

- Schema migrations become more complex.
- Large tenant counts can create operational overhead.
- Shared database infrastructure remains a common dependency.

#### 13.3 Separate Database per Tenant

Each tenant has its own database.

```text
Application
    |
    +----> Tenant A DB
    |
    +----> Tenant B DB
    |
    +----> Tenant C DB
```

Advantages:

- Stronger data isolation.
- Independent backup and restore.
- Tenant-specific scaling.
- Easier tenant-level data placement.

Disadvantages:

- Higher infrastructure cost.
- More connection management.
- More complex database provisioning and migrations.
- Operational overhead increases with tenant count.

### Comparison

| Model | Isolation | Cost | Operational complexity |
|---|---|---|---|
| Shared database/schema | Logical | Lower | Lower initially |
| Shared database/separate schemas | Stronger logical separation | Medium | Medium |
| Separate database per tenant | Strong physical separation | Higher | Higher |

### Spring Boot Example: Tenant Context

A simplified tenant context can be maintained per request:

```java
public final class TenantContext {

    private static final ThreadLocal<String> TENANT =
            new ThreadLocal<>();

    private TenantContext() {}

    public static void setTenant(String tenantId) {
        TENANT.set(tenantId);
    }

    public static String getTenant() {
        return TENANT.get();
    }

    public static void clear() {
        TENANT.remove();
    }
}
```

A request filter can extract the verified tenant identity from the authenticated security context.

```java
@Component
public class TenantFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain chain)
            throws ServletException, IOException {

        try {
            // Simplified illustration:
            // In production, derive this from a verified
            // authenticated principal or trusted security context.
            String tenantId = resolveTenantFromAuthentication();

            TenantContext.setTenant(tenantId);

            chain.doFilter(request, response);

        } finally {
            TenantContext.clear();
        }
    }

    private String resolveTenantFromAuthentication() {
        return "TENANT_A";
    }
}
```

The example demonstrates request-scoped context only. A production implementation must validate tenant identity, integrate with Spring Security, and ensure that tenant filtering is enforced in every relevant data-access path.

### Important Security Considerations

- Never trust arbitrary tenant IDs from request parameters.
- Validate tenant membership for every authenticated request.
- Apply tenant filters consistently.
- Avoid cross-tenant cache key collisions.
- Include tenant context in audit logs.
- Test tenant isolation.
- Protect asynchronous message processing with tenant metadata.
- Ensure background jobs operate in the correct tenant context.

### When to Use

- SaaS platforms.
- Enterprise applications serving multiple organizations.
- Cloud-based business platforms.
- Applications with tenant-specific configuration and data.

---

# 14. Architecture Pattern Comparison

| Pattern | Main purpose | Typical use case |
|---|---|---|
| Layered architecture | Separate application responsibilities | Traditional Spring Boot application |
| Clean architecture | Protect business logic from infrastructure | Complex enterprise business logic |
| Hexagonal architecture | Connect external systems through ports/adapters | Integration-heavy applications |
| Event-driven architecture | Asynchronous event communication | Kafka-based processing |
| Microservices | Independent business services | Large distributed platforms |
| Modular monolith | Modular design with one deployment | Growing applications |
| CQRS | Separate read/write models | Read-heavy dashboards |
| Event sourcing | Store complete state-change history | Financial and audit-heavy systems |
| Serverless | Managed event-triggered execution | Webhooks and background jobs |
| Multi-tenant | Serve multiple organizations | SaaS platforms |

---

# 15. How to Choose the Right Architecture

Architecture selection depends on the problem, not technology trends.

### Decision Guide

```text
                 Start
                   |
                   v
        Is the application simple?
              /         \
            Yes          No
             |            |
             v            v
       Layered or     Are business
       Modular        boundaries clear?
       Monolith          |
                    +----+----+
                    |         |
                   No        Yes
                    |         |
                    v         v
              Modular      Do services need
              Monolith     independent deployment?
                              |
                         +----+----+
                         |         |
                        No        Yes
                         |         |
                         v         v
                     Modular   Microservices
                     Monolith
```

Additional patterns can be combined where appropriate:

- Use Clean or Hexagonal architecture inside a service.
- Use Event-driven architecture for asynchronous communication.
- Use CQRS for different read and write requirements.
- Use Event sourcing when complete event history is a core requirement.
- Use Serverless for suitable event-triggered workloads.
- Use Multi-tenant architecture when serving multiple organizations.

### Example: Practical Enterprise Architecture

For a telecom governance platform, a reasonable design could be:

```text
                 React Frontend
                       |
                       v
                  API Gateway
                       |
                       v
              Modular Spring Boot
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
     Device        Compliance     Reporting
     Module          Module        Module
        |              |              |
        +--------------+--------------+
                       |
                       v
                    Kafka
                       |
            +----------+----------+
            |                     |
            v                     v
      Notification           Analytics
        Service               Service
            |                     |
            v                     v
          Redis              Data Storage
```

As the platform grows, Device Management, Compliance, and Reporting may become independently deployable services if their business and operational needs justify the additional complexity.

---

# 16. Common SDE-2 Architecture Interview Questions

### Q1. What is software architecture?

Software architecture defines the high-level structure of a system, including components, responsibilities, dependencies, communication, and deployment decisions.

### Q2. What is layered architecture?

Layered architecture separates an application into logical layers such as presentation, business, persistence, and database.

### Q3. What is clean architecture?

Clean architecture keeps business logic independent of infrastructure and frameworks by directing dependencies toward the core business rules.

### Q4. What is hexagonal architecture?

Hexagonal architecture isolates the application core through ports and adapters, allowing external systems to interact without tightly coupling business logic to infrastructure.

### Q5. What is the difference between clean and hexagonal architecture?

Both isolate business logic. Clean architecture emphasizes inward dependency boundaries, while hexagonal architecture emphasizes ports and adapters around the application core. They can be combined.

### Q6. What is event-driven architecture?

It is an architecture where producers publish events and consumers react to those events, usually through a messaging system or event broker.

### Q7. What is the difference between an event and a command?

An event represents something that has happened. A command requests that something should happen.

### Q8. Why is Kafka used in event-driven systems?

Kafka provides durable event streaming, decouples producers and consumers, supports consumer groups, and allows independent event processing.

### Q9. What is microservices architecture?

It structures an application as multiple independently deployable services organized around business capabilities.

### Q10. What is the database-per-service pattern?

Each microservice owns its data store. Other services access its data through APIs or events instead of directly accessing its private database.

### Q11. What is a modular monolith?

It is one deployable application internally divided into modules with clear boundaries and responsibilities.

### Q12. Why choose a modular monolith over microservices?

It provides modularity without introducing distributed communication, deployment, and operational complexity.

### Q13. What is CQRS?

CQRS separates operations that modify state from operations that read state, allowing separate command and query models.

### Q14. Does CQRS require separate databases?

No. CQRS can use one database with separate application models or separate read and write databases.

### Q15. What is event sourcing?

Event sourcing stores state changes as an ordered sequence of events and reconstructs current state by replaying those events.

### Q16. What is the difference between event sourcing and audit logging?

Event sourcing uses events as the source of truth for application state. Audit logging records activities for traceability while the current state is generally stored separately.

### Q17. What is the difference between CQRS and event sourcing?

CQRS separates read and write responsibilities. Event sourcing stores state changes as events. They are independent patterns that can be combined.

### Q18. What is serverless architecture?

Serverless architecture uses cloud-managed execution services so developers do not need to manage the underlying server infrastructure directly.

### Q19. What is a cold start?

A cold start occurs when a serverless platform initializes an execution environment before processing a request, potentially increasing response latency.

### Q20. What is multi-tenant architecture?

It allows multiple organizations to share an application platform while maintaining appropriate data, configuration, and access isolation.

### Q21. What are the common multi-tenant database models?

Shared database/shared schema, shared database/separate schemas, and separate database per tenant.

### Q22. How do you prevent cross-tenant data access?

Validate tenant identity from the authenticated context, enforce tenant-level authorization and database filtering, isolate cache keys, and test all access paths.

### Q23. Can microservices use clean architecture?

Yes. Each microservice can internally use clean or hexagonal architecture to isolate business logic from frameworks and infrastructure.

### Q24. Can a modular monolith use event-driven communication?

Yes. Modules can communicate through internal domain events or application events without requiring an external message broker for every interaction.

### Q25. Which architecture is best for a new enterprise application?

There is no universal answer. A modular monolith with clear boundaries is often a practical starting point. Microservices, CQRS, event sourcing, or serverless can be introduced when specific requirements justify them.

---

# 17. Quick Revision Cheat Sheet

| Pattern | Remember |
|---|---|
| Layered | Presentation → Business → Persistence |
| Clean | Business rules independent of infrastructure |
| Hexagonal | Ports and adapters |
| Event-driven | Producers publish events; consumers react |
| Microservices | Independently deployable business services |
| Modular monolith | One deployment, multiple internal modules |
| CQRS | Separate command and query models |
| Event sourcing | Events are the source of truth |
| Serverless | Cloud-managed execution |
| Multi-tenant | One platform serving multiple organizations |

### Important Terms

| Term | Meaning |
|---|---|
| Domain | Core business concepts and rules |
| Use case | Application operation |
| Port | Interface defining communication boundary |
| Adapter | Implementation connecting an external system |
| Producer | Publishes an event |
| Consumer | Processes an event |
| Command | Request to perform an operation |
| Query | Request to retrieve information |
| Event | Record of something that happened |
| Event store | Durable storage of domain events |
| Projection | Read model derived from events |
| Snapshot | Stored state at a particular event position |
| Tenant | Customer or organization using a shared platform |
| Isolation | Preventing one tenant from accessing another tenant's data |

---

# 18. SDE-2 Architecture Checklist

- [ ] Explain layered architecture with a Spring Boot example.
- [ ] Explain Clean Architecture and dependency inversion.
- [ ] Explain Hexagonal Architecture with ports and adapters.
- [ ] Differentiate layered, clean, and hexagonal architectures.
- [ ] Explain event-driven architecture using Kafka.
- [ ] Differentiate events and commands.
- [ ] Explain synchronous vs asynchronous communication.
- [ ] Explain microservices and database-per-service.
- [ ] Explain the advantages and disadvantages of microservices.
- [ ] Explain modular monolith and when to choose it.
- [ ] Differentiate modular monolith and microservices.
- [ ] Explain CQRS with command and query handlers.
- [ ] Explain CQRS without separate databases.
- [ ] Explain event sourcing and event replay.
- [ ] Differentiate CQRS and event sourcing.
- [ ] Explain snapshots and event schema evolution.
- [ ] Explain serverless architecture and cold starts.
- [ ] Explain AWS Lambda and API Gateway.
- [ ] Explain multi-tenant architecture.
- [ ] Compare shared-schema, separate-schema, and separate-database models.
- [ ] Explain tenant isolation and cross-tenant security.
- [ ] Justify architecture choices based on business requirements.

## Final Interview Strategy

When an interviewer asks, "Which architecture would you choose for this application?", structure your response:

1. Understand the business domain and requirements.
2. Identify the complexity of business logic.
3. Understand expected traffic and scalability requirements.
4. Identify deployment and team ownership requirements.
5. Choose a suitable base architecture.
6. Define module and service boundaries.
7. Select synchronous or asynchronous communication.
8. Decide data ownership and persistence strategy.
9. Address security, reliability, monitoring, and maintainability.
10. Explain trade-offs and why your design is appropriate.

**Key principle:** Architecture patterns are tools, not goals. Choose the simplest architecture that satisfies the system's requirements, and introduce additional complexity only when there is a clear business or technical reason.




# 14.4 High Availability

## 1. Introduction to High Availability

High Availability (HA) is the ability of a system to remain operational and accessible with minimal downtime, even when some components fail.

A highly available system is designed to continue serving requests despite failures involving:

- Application servers.
- Databases.
- Network connections.
- Availability zones.
- Storage systems.
- Cloud infrastructure.
- External dependencies.

### Real-World Example

Consider a telecom governance platform used by hundreds of enterprise users.

Users access dashboards to monitor network devices, compliance controls, and operational metrics.

Suppose the application runs on only one server.

If that server crashes, the entire application becomes unavailable.

A highly available architecture deploys multiple instances across independent infrastructure so that another instance can continue handling requests.

### Basic Architecture

**Without High Availability**

```text
             Users
               |
               v
         Application
           Server 1
               |
               v
           Database

      Server 1 crashes
               |
               v
        Application DOWN
```

**With High Availability**

```text
                Users
                  |
                  v
             Load Balancer
                  |
          +-------+-------+
          |               |
          v               v
     Application      Application
       Server 1         Server 2
          |               |
          +-------+-------+
                  |
                  v
            Highly Available
                Database
```

If Server 1 fails, the load balancer can route traffic to Server 2.

### High Availability vs Fault Tolerance

| High Availability | Fault Tolerance |
|---|---|
| Minimizes downtime | Continues operation despite failures |
| May involve brief interruption during recovery | Aims for uninterrupted service |
| Uses redundancy and failover | Uses redundancy and fault isolation |
| Recovery may be required | Failure may be masked automatically |

High availability and fault tolerance overlap, but they are not identical.

---

# 2. Availability and Availability Percentage

Availability measures the percentage of time a system remains operational and accessible.

\[
Availability = \frac{Uptime}{Total\ Time} \times 100
\]

Alternatively:

\[
Availability = \frac{MTBF}{MTBF + MTTR} \times 100
\]

Where:

- MTBF = Mean Time Between Failures.
- MTTR = Mean Time To Repair or Recover.

### Availability Levels

| Availability | Approximate Annual Downtime |
|---|---:|
| 99% | 3 days 15 hours 36 minutes |
| 99.9% | 8 hours 45 minutes 36 seconds |
| 99.95% | 4 hours 22 minutes 48 seconds |
| 99.99% | 52 minutes 34 seconds |
| 99.999% | 5 minutes 15 seconds |

<text color="secondary" size="xs">Downtime estimates assume a 365-day year.</text>

### What Are Availability Nines?

- 99% = Two nines.
- 99.9% = Three nines.
- 99.99% = Four nines.
- 99.999% = Five nines.

Increasing availability generally requires more redundancy, monitoring, automation, testing, and infrastructure investment.

### MTBF vs MTTR

| Term | Meaning |
|---|---|
| MTBF | Average operating time between failures |
| MTTR | Average time required to repair or recover |
| MTTD | Mean Time To Detect a failure |
| MTTA | Mean Time To Acknowledge an alert |

To improve availability:

- Increase MTBF by preventing failures.
- Reduce MTTD through monitoring.
- Reduce MTTR through automated recovery and effective incident response.

---

# 3. Redundancy

Redundancy means having additional components available to take over when the primary component fails.

Instead of depending on one server, database, or network path, the architecture maintains multiple instances or alternatives.

### Example: Application Redundancy

```text
                Users
                  |
                  v
             Load Balancer
                  |
          +-------+-------+
          |               |
          v               v
       Server 1        Server 2
       Primary         Standby/
                       Active
```

If Server 1 fails, Server 2 continues processing requests.

### Types of Redundancy

**1. Hardware Redundancy**

Multiple physical servers, network devices, power supplies, or storage devices.

**2. Application Redundancy**

Multiple application instances running independently.

**3. Database Redundancy**

Primary and replica databases.

**4. Network Redundancy**

Multiple network paths, routers, or connectivity providers.

**5. Geographic Redundancy**

Infrastructure deployed in different geographical regions.

### Redundancy vs Single Point of Failure

A Single Point of Failure (SPOF) is a component whose failure can bring down the entire system.

Example:

```text
Users
  |
  v
Load Balancer
  |
  v
Single Database
  |
  v
Application
```

Even if multiple application servers exist, a single database can still become a SPOF.

A good HA design identifies and removes critical single points of failure.

### Important Considerations

- Redundant components should not share the same failure domain.
- Redundancy must include networking, storage, and dependencies.
- Multiple instances in one availability zone do not protect against an entire zone failure.
- Redundant systems must be monitored and tested.

---

# 4. Replication

Replication means maintaining copies of data or services across multiple systems.

It is commonly used to improve availability, read scalability, and disaster recovery.

### Database Replication

```text
             Application
                  |
                  v
             Primary DB
                  |
           Replication
                  |
          +-------+-------+
          |               |
          v               v
       Replica 1       Replica 2
```

The primary database handles writes, and replicas receive changes from the primary.

### Types of Replication

#### 4.1 Synchronous Replication

The primary waits for confirmation that the required replica has received or persisted the transaction according to the database's synchronous replication guarantees.

```text
Application
    |
    v
Primary DB
    |
    | Replicate and wait for required acknowledgement
    v
Replica DB
    |
    v
Commit acknowledged
```

Advantages:

- Stronger durability guarantees.
- Lower risk of losing acknowledged transactions, depending on configuration.

Disadvantages:

- Increased write latency.
- Availability may be affected if required replicas are unavailable.
- Network latency can affect transaction performance.

#### 4.2 Asynchronous Replication

The primary acknowledges a transaction without waiting for the replica to confirm it.

```text
Application
    |
    v
Primary DB
    |
    +-------> Acknowledge Application
    |
    +-------> Replicate Later
                  |
                  v
               Replica
```

Advantages:

- Lower write latency.
- Better write availability when replicas are temporarily unreachable.
- Suitable for geographically distant replicas.

Disadvantages:

- Replication lag.
- Recent writes may be lost during failover.
- Read replicas may return stale data.

### Synchronous vs Asynchronous Replication

| Synchronous | Asynchronous |
|---|---|
| Waits for required replica acknowledgement | Does not wait for replica acknowledgement |
| Stronger durability guarantees | Potential replication lag |
| Higher write latency | Lower write latency |
| Replica availability can affect writes | Primary can often continue writing during replica disruption |
| Useful when acknowledged-write durability is critical | Useful for read scaling and many DR setups |

### Replication Lag

Replication lag is the delay between a change committed on the primary and its visibility on a replica.

Example:

```text
Primary DB:
Device status = ACTIVE

Replica DB:
Device status = INACTIVE

Replication is delayed.
```

This can cause stale reads.

Possible solutions:

- Read critical data from the primary.
- Monitor replication lag.
- Use session consistency where supported.
- Wait for replication to reach a required position.
- Avoid routing dependent reads to lagging replicas.

### Important Interview Point

Replication is not the same as backup.

Replication copies changes, including accidental updates or deletions. Backups preserve recoverable historical data.

---

# 5. Failover

Failover is the process of switching operations from a failed component to a healthy standby component.

It helps the system recover from infrastructure or application failures.

### Example

Suppose an application uses:

- Primary database.
- Standby database.

If the primary database becomes unavailable, the system promotes the standby database.

```text
             Application
                  |
                  v
             Primary DB
                DOWN
                  |
             Failover
                  |
                  v
             Standby DB
              PROMOTED
                  |
                  v
          Application Continues
```

### Types of Failover

**1. Automatic Failover**

The system detects a failure and switches to a healthy component automatically.

**2. Manual Failover**

An operator initiates the switch after investigating the failure.

**3. Planned Failover**

Used during maintenance or infrastructure upgrades.

**4. Unplanned Failover**

Triggered by unexpected failure.

### Failover Process

1. Monitor component health.
2. Detect failure.
3. Confirm that the component is unavailable.
4. Select a healthy standby.
5. Promote or activate the standby.
6. Redirect traffic.
7. Validate service recovery.
8. Monitor the new active component.

### Failover Challenges

- False failure detection.
- Split-brain scenarios.
- Data loss due to replication lag.
- Connection interruption.
- Stale DNS or routing information.
- Duplicate processing.
- Incomplete transactions.

### Split Brain

Split brain occurs when two nodes incorrectly believe they are both the active primary.

```text
          Network Partition
                 |
         +-------+-------+
         |               |
         v               v
      Node A           Node B
      PRIMARY          PRIMARY
```

Both nodes may accept writes, causing conflicting data.

Solutions include:

- Quorum-based decisions.
- Consensus protocols.
- Fencing tokens.
- Leader election.
- Reliable distributed coordination.

### Fencing Tokens

A fencing token is a monotonically increasing identifier associated with ownership of a resource.

A storage system or downstream service rejects operations from an older token, preventing a stale former leader from continuing to write.

---

# 6. Disaster Recovery (DR)

Disaster Recovery is the process of restoring systems and data after a major disruptive event.

Examples:

- Entire availability zone failure.
- Regional cloud outage.
- Database corruption.
- Accidental data deletion.
- Ransomware incident.
- Data center failure.
- Major network disruption.

High availability mainly focuses on maintaining service during component failures. Disaster recovery focuses on restoring service after larger disruptions.

### DR Architecture

```text
              Primary Region
                   |
             Application
                   |
                Primary DB
                   |
              Replication
                   |
                   v
             DR Region
                   |
          +--------+--------+
          |                 |
          v                 v
       Standby App      Replica DB
```

When the primary region becomes unavailable, the disaster recovery procedure activates the secondary region.

### RPO (Recovery Point Objective)

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

RPO = 5 minutes.

This means the organization is willing to lose at most approximately five minutes of recent data, subject to the recovery design and actual replication behavior.

### RTO (Recovery Time Objective)

RTO defines the maximum acceptable time to restore the service.

Example:

RTO = 30 minutes.

This means the organization aims to restore service within 30 minutes after the disruption.

### RPO vs RTO

| RPO | RTO |
|---|---|
| Focuses on data loss | Focuses on downtime |
| Measures acceptable recovery point | Measures acceptable recovery duration |
| Example: 5 minutes | Example: 30 minutes |
| Improved through backups and replication | Improved through automation and standby infrastructure |

### DR Strategies

| Strategy | Description | Cost |
|---|---|---|
| Backup and restore | Restore systems from backups | Low |
| Pilot light | Keep essential core infrastructure ready | Low to medium |
| Warm standby | Maintain a partially running secondary environment | Medium to high |
| Hot standby | Keep a fully provisioned standby environment | High |
| Multi-site active-active | Run workloads in multiple locations | Very high |

These are common DR approaches, not rigid service-provider definitions.

### Disaster Recovery Process

1. Detect the disaster.
2. Declare the disaster recovery incident.
3. Assess affected infrastructure.
4. Decide whether to activate the DR region.
5. Restore or promote databases.
6. Start application services.
7. Update routing and DNS.
8. Validate critical business operations.
9. Communicate service recovery.
10. Rebuild or recover the original environment.
11. Perform post-incident analysis.

### Backup vs Replication vs Disaster Recovery

| Concept | Purpose |
|---|---|
| Backup | Recover historical data |
| Replication | Maintain copies of current data |
| Failover | Switch to another operational component |
| Disaster recovery | Restore service after a major disruption |

### Interview Scenario

**Question:** Your production database is corrupted. Will replication solve the problem?

**Answer:**

Not necessarily. If corruption is replicated to the standby database, both copies may be affected. I would isolate the affected systems, identify a clean backup or recovery point, restore the database, validate data integrity, and follow the DR procedure.

---

# 7. Multi-AZ Architecture

Multi-AZ means deploying application and infrastructure components across multiple Availability Zones within the same cloud region.

An Availability Zone is an isolated infrastructure location within a cloud region, designed to reduce correlated failures.

### Architecture Diagram

```text
                 Cloud Region
                      |
              Load Balancer
                      |
             +--------+--------+
             |                 |
             v                 v
        Availability       Availability
          Zone A              Zone B
             |                 |
             v                 v
        Application         Application
          Server 1            Server 2
             |                 |
             +--------+--------+
                      |
                 Database
              Multi-AZ Setup
```

### How It Works

1. Application instances run in different availability zones.
2. A load balancer distributes requests.
3. Database infrastructure is configured for Multi-AZ availability.
4. If one zone fails, traffic can be routed to healthy infrastructure in another zone.
5. Database failover occurs according to the managed database configuration.

### AWS Example

Common AWS building blocks include:

- Application Load Balancer.
- EC2 Auto Scaling Group.
- Multiple subnets across Availability Zones.
- Amazon RDS Multi-AZ.
- Route 53.

### Advantages

- Protects against an individual AZ failure.
- Improves application availability.
- Supports automatic failover in supported managed services.
- Provides infrastructure redundancy.

### Limitations

- Does not automatically protect against an entire regional failure.
- Cross-AZ communication may introduce latency and cost.
- Database failover may interrupt existing connections.
- Applications must handle transient failures and reconnect.

### When to Use

- Production enterprise applications.
- Critical APIs.
- Banking and telecom platforms.
- Applications requiring resilience against zone-level outages.

---

# 8. Multi-Region Architecture

Multi-region architecture deploys application infrastructure across multiple geographical cloud regions.

It protects against regional failures and can improve geographic availability and user experience.

### Architecture Diagram

```text
                   Global DNS
                       |
                Global Routing
                       |
             +---------+---------+
             |                   |
             v                   v
       Region A             Region B
             |                   |
       Load Balancer        Load Balancer
             |                   |
       Application           Application
          Cluster               Cluster
             |                   |
             v                   v
        Database A  <------> Database B
                   Replication
```

### Why Multi-Region?

Consider a telecom application serving customers across multiple countries.

If one cloud region experiences a major outage, the application can potentially continue operating from another region.

Benefits include:

- Regional disaster recovery.
- Lower latency for geographically distributed users.
- Better geographic resilience.
- Compliance and data-residency options.

### Multi-AZ vs Multi-Region

| Multi-AZ | Multi-Region |
|---|---|
| Multiple zones in one region | Multiple geographical regions |
| Protects against AZ failures | Can protect against regional failures |
| Usually lower network latency | Higher cross-region latency |
| Simpler data replication | More complex data replication |
| Often lower cost | Generally higher cost |

### Challenges

- Cross-region replication lag.
- Data consistency.
- Network latency.
- Data residency requirements.
- Traffic routing.
- Regional service differences.
- Higher infrastructure cost.
- Complex failover and failback.

### Important Point

Deploying applications in two regions does not automatically make a system highly available.

You must also design:

- Database replication.
- Global routing.
- Identity and authentication availability.
- Secrets and configuration availability.
- External dependency resilience.
- Recovery and failback procedures.

---

# 9. Active-Active Architecture

Active-active architecture means multiple instances or locations actively serve production traffic at the same time.

Both locations process real requests.

### Architecture Diagram

```text
                 Global Load Balancer
                         |
                +--------+--------+
                |                 |
                v                 v
             Region A          Region B
                |                 |
                v                 v
           Application       Application
             Cluster           Cluster
                |                 |
                +--------+--------+
                         |
                  Data Synchronization
```

### How It Works

1. Traffic is distributed across multiple active instances or regions.
2. Both locations process user requests.
3. Data is synchronized using a suitable replication strategy.
4. If one location fails, traffic is routed to the remaining healthy location.

### Advantages

- Better resource utilization.
- Can support geographic load distribution.
- Potentially lower user latency.
- No completely idle standby application environment.
- Can continue serving traffic after a site failure.

### Disadvantages

- Data consistency challenges.
- Conflict resolution.
- More complex database design.
- Cross-region communication costs.
- Distributed transaction challenges.
- More complicated troubleshooting.

### Example

A device-monitoring platform operates in two regions.

Users in one geography are routed to Region A, while users in another geography are routed to Region B.

Both regions process requests and synchronize data according to the application's consistency requirements.

### Important Consideration

Active-active does not necessarily mean every database can safely accept writes from every region.

The write strategy may use:

- Single-writer with multi-region readers.
- Partitioned ownership of data.
- Conflict-free replicated data types where appropriate.
- Multi-writer databases with explicit conflict resolution.

---

# 10. Active-Passive Architecture

Active-passive architecture has one primary environment serving production traffic and another standby environment ready to take over.

The standby may be fully provisioned, partially provisioned, or only minimally prepared.

### Architecture Diagram

```text
               Production Traffic
                       |
                       v
                   Region A
                     ACTIVE
                       |
                       v
                  Application
                       |
                       v
                    Primary DB
                       |
                   Replication
                       |
                       v
                   Region B
                    PASSIVE
                       |
                       v
                 Standby System
```

If Region A fails, Region B is activated.

### Advantages

- Easier write ownership compared with multi-writer active-active.
- Suitable for disaster recovery.
- Reduced risk of simultaneous conflicting writes.
- Can be less expensive than fully active multi-region infrastructure.

### Disadvantages

- Standby resources may remain underutilized.
- Failover may take time.
- Replication lag can cause data loss.
- Failover procedures must be tested.

### Active-Active vs Active-Passive

| Active-Active | Active-Passive |
|---|---|
| Multiple environments serve traffic | One environment serves traffic |
| Resources are actively used | Standby resources may be idle or partially used |
| Complex data synchronization | Often simpler write ownership |
| Potentially faster traffic continuation | Failover activation may take longer |
| Higher operational complexity | Generally simpler |
| Suitable for continuous multi-region operation | Suitable for many DR strategies |

### Interview Scenario

**Question:** Which architecture would you choose for a banking application?

**Answer:**

I would first understand the availability, data-loss, latency, regulatory, and cost requirements. An active-passive design with synchronous or suitably configured replication may be appropriate where a single write owner is preferred. An active-active design may be justified for specific global availability requirements, but it needs a clear consistency and conflict-resolution strategy.

---

# 11. Health Checks

Health checks are mechanisms used to determine whether an application or infrastructure component is operating correctly.

Load balancers, orchestrators, and monitoring systems use health checks to detect unhealthy instances.

### Types of Health Checks

#### 11.1 Liveness Check

Determines whether an application process is alive and functioning.

If the liveness check fails repeatedly, an orchestrator may restart the application.

Example:

```text
Is the application process responsive?
```

#### 11.2 Readiness Check

Determines whether an application is ready to receive traffic.

A service may be running but not ready because:

- Database initialization is incomplete.
- Required configuration is missing.
- Startup tasks are running.
- The service is temporarily unable to handle requests.

#### 11.3 Startup Check

Determines whether the application has completed startup.

Useful for applications with long initialization periods.

### Spring Boot Actuator

Spring Boot Actuator provides application monitoring and health endpoints.

Dependency:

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
        include: health,info

  endpoint:
    health:
      probes:
        enabled: true
```

Common endpoints:

```text
/actuator/health
/actuator/health/liveness
/actuator/health/readiness
```

Exact availability and behavior depend on Spring Boot version and configuration.

### Kubernetes Health Probes

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

### Liveness vs Readiness vs Startup

| Check | Purpose | Failure action |
|---|---|---|
| Liveness | Is the application alive? | Restart container |
| Readiness | Can it receive traffic? | Remove from service endpoints |
| Startup | Has startup completed? | Delay other probe evaluation |

### Important Production Considerations

- Do not make liveness checks depend on every downstream service.
- A temporary database outage should not necessarily cause every application instance to restart.
- Readiness checks should reflect the application's ability to serve requests.
- Avoid expensive health-check operations.
- Configure sensible timeouts and thresholds.

---

# 12. Fault Tolerance

Fault tolerance is the ability of a system to continue providing its intended functionality even when some components fail.

A fault-tolerant architecture expects failures and designs around them.

### Example

Suppose a telecom application depends on:

- Device Service.
- Compliance Service.
- Notification Service.
- Reporting Service.

If the notification service fails, users should still be able to access device and compliance information.

### Architecture

```text
                 API Gateway
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Device     Compliance   Notification
       Service      Service      Service
          |           |             |
          v           v             X
        Device      Compliance    Failure
          DB           DB
          |
          v
      Core APIs Continue
```

The notification failure should not necessarily bring down the core business functionality.

### Common Fault-Tolerance Techniques

**1. Redundancy**

Multiple application instances or infrastructure components.

**2. Replication**

Multiple copies of data.

**3. Failover**

Switch to a healthy standby.

**4. Timeout**

Stop waiting indefinitely for an unresponsive dependency.

**5. Retry**

Retry transient failures with controlled policies.

**6. Circuit Breaker**

Temporarily stop calling an unhealthy dependency.

**7. Bulkhead**

Isolate resources so failure in one area does not exhaust the entire application.

**8. Rate Limiting**

Protect services from excessive requests.

**9. Graceful Degradation**

Continue providing essential functionality when non-critical functionality fails.

### Resilience4j Circuit Breaker Example

```java
@Service
public class DeviceService {

    private final ExternalDeviceClient client;

    public DeviceService(ExternalDeviceClient client) {
        this.client = client;
    }

    @CircuitBreaker(
        name = "deviceService",
        fallbackMethod = "fallback"
    )
    public String getExternalDeviceStatus(Long id) {
        return client.getStatus(id);
    }

    public String fallback(Long id, Throwable ex) {
        return "DEVICE_STATUS_TEMPORARILY_UNAVAILABLE";
    }
}
```

A circuit breaker typically has three states:

- CLOSED: Requests are allowed.
- OPEN: Calls are rejected or redirected to fallback.
- HALF_OPEN: A limited number of test calls are permitted.

### Fault Tolerance vs High Availability

| Fault Tolerance | High Availability |
|---|---|
| Focuses on continuing operation during faults | Focuses on minimizing downtime |
| May mask failures | May recover through failover |
| Can use isolation and fallback | Commonly uses redundancy and failover |
| May require more complex mechanisms | Can use simpler redundant deployments |

---

# 13. Graceful Degradation

Graceful degradation means preserving essential functionality when some components or dependencies are unavailable.

Instead of allowing the entire application to fail, the system provides a reduced but usable experience.

### Real-World Example

A telecom governance platform has these features:

- Device status.
- Compliance dashboard.
- Historical analytics.
- Email notifications.

Suppose the analytics service becomes unavailable.

A poorly designed system might make the entire dashboard fail.

A gracefully degrading system can:

- Continue showing device status.
- Continue displaying compliance controls.
- Show the last successfully generated analytics report.
- Display that live analytics are temporarily unavailable.
- Queue notifications for later processing.

### Architecture

```text
              User Dashboard
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Device   Compliance  Analytics
       Service   Service     Service
          |         |          |
          v         v          X
        Active    Active     Unavailable
          |         |
          +---------+
                |
                v
       Essential Features
          Still Work
```

### Common Graceful Degradation Strategies

**1. Fallback Response**

Return a safe alternative when a dependency fails.

**2. Cached Response**

Display recently cached data when live data is unavailable.

**3. Disable Non-Critical Features**

Temporarily disable optional functionality.

**4. Queue Requests**

Store operations for asynchronous processing when a downstream service recovers.

**5. Static or Default Content**

Provide a default response instead of failing the entire request.

**6. Read-Only Mode**

Allow users to view existing data while temporarily disabling writes.

### Spring Boot Example

```java
@Service
public class AnalyticsService {

    private final AnalyticsClient client;

    public AnalyticsService(AnalyticsClient client) {
        this.client = client;
    }

    @CircuitBreaker(
        name = "analytics",
        fallbackMethod = "fallback"
    )
    public AnalyticsDto getAnalytics() {
        return client.fetchAnalytics();
    }

    public AnalyticsDto fallback(Throwable ex) {
        return AnalyticsDto.unavailable(
                "Live analytics temporarily unavailable"
        );
    }
}
```

The fallback should be appropriate to the operation. Returning fabricated business data is dangerous; a clear unavailable status or previously validated cached response is safer.

### Graceful Degradation vs Fail Fast

| Graceful Degradation | Fail Fast |
|---|---|
| Preserves available functionality | Stops an operation quickly when failure is detected |
| Uses fallbacks or cached results | Avoids waiting on unhealthy dependencies |
| Useful for non-critical dependencies | Useful for critical failures |
| May return reduced functionality | May return an error immediately |

These approaches complement each other. A system can fail fast on one dependency and gracefully degrade the overall user experience.

---

# 14. Putting It All Together: High Availability Architecture

Consider a telecom platform that serves enterprise users across multiple regions.

Requirements:

- 99.99% availability target.
- Multiple application instances.
- Protection against availability-zone failure.
- Database replication.
- Disaster recovery.
- Graceful degradation.
- Monitoring and automated failover.

### Reference Architecture

```text
                         Users
                           |
                           v
                     Global DNS
                           |
                           v
                  Global Traffic Routing
                           |
              +------------+------------+
              |                         |
              v                         v
         REGION A                  REGION B
         PRIMARY                   DR / ACTIVE
              |                         |
        Load Balancer              Load Balancer
              |                         |
        +-----+-----+             +-----+-----+
        |           |             |           |
        v           v             v           v
      App 1       App 2          App 3       App 4
        |           |             |           |
        +-----+-----+             +-----+-----+
              |                         |
              v                         v
         Primary DB  <------------> Replica DB
                     Replication

              |                         |
              +------------+------------+
                           |
                           v
                     Monitoring
                  Logs / Metrics / Traces
```

This is a conceptual architecture. The actual deployment could be active-active or active-passive depending on the database write strategy, consistency requirements, and business objectives.

### Failure Scenarios

| Failure | Expected behavior |
|---|---|
| Application instance crashes | Load balancer routes traffic to healthy instances |
| Availability zone fails | Workload continues in another zone |
| Primary database fails | Configured database failover activates standby |
| Kafka becomes unavailable | Producers/consumers retry or buffer within safe limits |
| Analytics service fails | Core device and compliance features remain usable |
| Entire region fails | DR or secondary region is activated |
| External API fails | Timeout, circuit breaker, and fallback protect the application |

### Monitoring Metrics

Important metrics include:

- Application availability.
- API success rate.
- P95/P99 latency.
- Error rate.
- Instance health.
- Database connection count.
- Database replication lag.
- Kafka consumer lag.
- Failover duration.
- Recovery time.
- Recovery point.
- Queue depth.

### Operational Practices

- Test failover regularly.
- Conduct disaster recovery drills.
- Validate backups through restoration tests.
- Monitor replication lag.
- Automate infrastructure recovery where appropriate.
- Maintain documented incident procedures.
- Test dependency failures.
- Avoid single points of failure.
- Track SLOs and error budgets.

---

# 15. Common SDE-2 Interview Questions

### Q1. What is high availability?

High availability is the ability of a system to remain accessible with minimal downtime by using redundancy, monitoring, replication, and failover.

### Q2. How do you design a highly available Spring Boot application?

I would deploy multiple stateless application instances across availability zones, put a load balancer in front, use a highly available database configuration, implement health checks, and configure monitoring and automated recovery.

### Q3. What is redundancy?

Redundancy means maintaining additional components that can take over when the primary component fails.

### Q4. What is replication?

Replication maintains copies of data across multiple systems to support availability, recovery, or read scalability.

### Q5. What is the difference between synchronous and asynchronous replication?

Synchronous replication waits for required replica acknowledgement before completing the operation. Asynchronous replication allows the primary to acknowledge the operation before the replica catches up.

### Q6. What is replication lag?

Replication lag is the delay between a transaction being committed on the primary and becoming visible on the replica.

### Q7. What is failover?

Failover is switching operations from an unhealthy primary component to a healthy standby component.

### Q8. What is split brain?

Split brain occurs when multiple nodes incorrectly believe they are the primary and independently accept writes.

### Q9. What is disaster recovery?

Disaster recovery is the process of restoring applications and data after a major disruption, such as a regional outage or data-center failure.

### Q10. What is the difference between RPO and RTO?

RPO defines the acceptable amount of data loss measured in time. RTO defines the maximum acceptable time to restore service.

### Q11. What is Multi-AZ?

Multi-AZ deploys infrastructure across multiple availability zones within a cloud region to protect against zone-level failures.

### Q12. What is Multi-Region?

Multi-Region deploys infrastructure in multiple geographical regions to improve geographic resilience and support regional disaster recovery.

### Q13. What is the difference between active-active and active-passive?

Active-active means multiple environments serve production traffic simultaneously. Active-passive means one environment serves traffic while another is available as a standby.

### Q14. What are health checks?

Health checks determine whether an application or infrastructure component is alive, ready, or has completed startup.

### Q15. What is the difference between liveness and readiness?

Liveness determines whether an application should be restarted. Readiness determines whether it should receive traffic.

### Q16. What is fault tolerance?

Fault tolerance is the ability to continue providing intended functionality despite component failures.

### Q17. What is graceful degradation?

Graceful degradation preserves essential functionality when non-critical components or dependencies fail.

### Q18. Can replication replace backups?

No. Replication can copy accidental deletion or corruption. Backups preserve historical recovery points.

### Q19. Can a multi-AZ deployment protect against a regional outage?

Not necessarily. Multi-AZ protects against availability-zone failures within a region. Regional disaster recovery generally requires a multi-region strategy.

### Q20. How do you improve MTTR?

Use automated health checks, alerting, failover, infrastructure automation, runbooks, effective observability, and regular recovery testing.

### Q21. Is a load balancer enough to guarantee high availability?

No. The database, network, storage, DNS, authentication, and external dependencies must also be considered.

### Q22. How would you handle a database primary failure?

I would detect the failure, verify standby health and replication state, trigger or allow configured failover, redirect application connections, validate data consistency, and monitor recovery.

### Q23. What happens if the standby database has replication lag?

Recent acknowledged writes may not be present on the standby. The impact depends on replication configuration and failover guarantees. I would assess the recovery point and business data-loss tolerance before selecting the recovery strategy.

### Q24. How do you test high availability?

Perform controlled instance termination, zone-level failure simulations where supported, database failover tests, network failure tests, backup restoration tests, and disaster recovery drills.

### Q25. How do you prevent a downstream service failure from affecting the whole application?

Use timeouts, circuit breakers, bulkheads, bounded retries, asynchronous communication, and graceful degradation.

---

# 16. Quick Revision Cheat Sheet

| Term | Remember |
|---|---|
| High Availability | Minimize downtime |
| Redundancy | Additional components |
| Replication | Copies of data |
| Failover | Switch to standby |
| Disaster Recovery | Restore after major disruption |
| RPO | Acceptable data loss |
| RTO | Acceptable recovery time |
| Multi-AZ | Multiple zones in one region |
| Multi-Region | Multiple geographical regions |
| Active-Active | Multiple environments serve traffic |
| Active-Passive | Primary plus standby |
| Health Check | Verify component health |
| Liveness | Should the process be restarted? |
| Readiness | Should the instance receive traffic? |
| Fault Tolerance | Continue despite failures |
| Graceful Degradation | Preserve essential features |

### Important Relationships

```text
High Availability
       |
       +---- Redundancy
       |
       +---- Replication
       |
       +---- Failover
       |
       +---- Health Checks
       |
       +---- Fault Isolation
       |
       +---- Monitoring

Disaster Recovery
       |
       +---- Backups
       |
       +---- Replication
       |
       +---- RPO
       |
       +---- RTO
       |
       +---- Recovery Drills
```

---

# 17. SDE-2 Interview Preparation Checklist

- [ ] Explain high availability with a practical architecture.
- [ ] Calculate availability percentages and downtime.
- [ ] Explain MTBF, MTTR, MTTD, and MTTA.
- [ ] Explain redundancy and single points of failure.
- [ ] Explain synchronous and asynchronous replication.
- [ ] Explain replication lag and stale reads.
- [ ] Explain failover and failback.
- [ ] Explain split brain and fencing tokens.
- [ ] Differentiate backup, replication, and disaster recovery.
- [ ] Explain RPO and RTO with examples.
- [ ] Design a Multi-AZ application on AWS.
- [ ] Explain Multi-AZ vs Multi-Region.
- [ ] Explain active-active vs active-passive.
- [ ] Explain liveness, readiness, and startup probes.
- [ ] Implement Spring Boot Actuator health endpoints.
- [ ] Explain Kubernetes health probes.
- [ ] Explain fault tolerance using Resilience4j.
- [ ] Explain graceful degradation with a real application example.
- [ ] Design a failure-handling strategy for a database outage.
- [ ] Explain how to test a disaster recovery plan.

## Final Interview Strategy

When asked to design a highly available application, structure your answer:

1. Clarify the availability target and business criticality.
2. Define acceptable RPO and RTO.
3. Deploy multiple application instances.
4. Distribute instances across availability zones.
5. Use load balancing and health checks.
6. Design database replication and failover.
7. Remove critical single points of failure.
8. Consider multi-region disaster recovery.
9. Add timeouts, retries, circuit breakers, and graceful degradation.
10. Monitor availability, latency, replication lag, and recovery performance.
11. Test failover and disaster recovery regularly.
12. Explain cost and consistency trade-offs.

**Key principle:** High availability is not achieved by simply deploying multiple servers. Every critical dependency must have a failure-handling strategy, and the complete recovery process must be tested.




# 14.5 Design Patterns

## 1. Introduction to Design Patterns

Design patterns are reusable solutions to commonly occurring software design problems.

They provide proven approaches to organizing classes, objects, and interactions between components.

Instead of repeatedly solving the same design problems, developers can apply established patterns to make applications:

- Maintainable.
- Extensible.
- Reusable.
- Testable.
- Loosely coupled.
- Easier to understand.

### Real-World Example

Consider a telecom governance application that manages:

- Network devices.
- Compliance controls.
- Notifications.
- Reports.
- External integrations.

Suppose the application supports multiple notification channels:

- Email.
- SMS.
- Microsoft Teams.

Instead of writing notification logic inside every service, we can use the Strategy pattern to implement different notification mechanisms behind a common interface.

```text
             NotificationService
                      |
                      v
              NotificationStrategy
                      |
             +--------+--------+
             |        |        |
             v        v        v
           Email     SMS      Teams
```

The calling service does not need to know the internal implementation of each notification channel.

---

## 2. Classification of Design Patterns

The Gang of Four (GoF) design patterns are traditionally classified into three categories.

| Category | Purpose | Examples |
|---|---|---|
| Creational | Object creation | Singleton, Factory, Abstract Factory, Builder |
| Structural | Class and object composition | Adapter, Decorator, Proxy, Facade |
| Behavioral | Communication and responsibility | Strategy, Observer, Command, State |

Some patterns in this topic, such as Repository and Circuit Breaker, are widely used architectural or enterprise patterns rather than classic GoF patterns.

### Pattern Classification

```text
Design Patterns
      |
      +----------------------+
      |          |           |
      v          v           v
  Creational  Structural  Behavioral
      |          |           |
      v          v           v
  Singleton    Adapter     Strategy
  Factory      Decorator   Observer
  Builder      Proxy       Command
  Abstract     Facade      State
  Factory                  Template Method
                           Chain of Responsibility

Enterprise / Architectural Patterns
      |
      +---- Repository
      |
      +---- Circuit Breaker
```

---

# PART 1: CREATIONAL DESIGN PATTERNS

Creational patterns focus on how objects are created.

They help separate object creation logic from business logic.

## 3. Singleton Pattern

### Definition

Singleton ensures that a class has only one instance and provides a global access point to that instance.

### Problem

Suppose an application needs a shared configuration manager.

Creating multiple configuration manager objects may cause unnecessary resource usage or inconsistent configuration state.

Singleton provides one shared instance.

### Architecture

```text
             Application
                  |
                  v
           ConfigurationManager
                  |
             Single Instance
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Service  Service  Service
```

### Java Example

```java
public class Singleton {

    private static volatile Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {

        if (instance == null) {

            synchronized (Singleton.class) {

                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }

        return instance;
    }
}
```

### Explanation

- Private constructor prevents external object creation.
- Static variable stores the single instance.
- `getInstance()` provides access.
- Synchronization protects initialization.
- `volatile` ensures correct visibility and ordering for double-checked locking.

### Recommended Java Alternative: Enum Singleton

```java
public enum ApplicationConfig {

    INSTANCE;

    public void loadConfig() {
        System.out.println("Loading configuration");
    }
}
```

Usage:

```java
ApplicationConfig.INSTANCE.loadConfig();
```

Enum Singleton provides strong protection against ordinary serialization and reflection-related singleton issues.

### Singleton in Spring Boot

Spring beans are singleton-scoped by default.

```java
@Service
public class DeviceService {

    public void process() {
        System.out.println("Processing device");
    }
}
```

Spring generally creates one bean instance per bean definition per application context.

**Important:** A Spring singleton bean is not necessarily a globally unique JVM-wide object. Multiple application instances or application contexts can each have their own instance.

### Advantages

- Controlled object creation.
- Shared instance.
- Reduced repeated initialization.
- Useful for stateless shared services.

### Disadvantages

- Global state can make testing difficult.
- Can introduce tight coupling.
- Mutable singleton state can create concurrency problems.
- Can hide dependencies.

### Interview Question

**Q: Is Singleton thread-safe by default?**

No. A basic lazy Singleton implementation is not thread-safe. Synchronization, initialization-on-demand holder idiom, or enum Singleton can provide safer implementations.

---

## 4. Factory Pattern

### Definition

Factory encapsulates object creation logic and returns an object based on a given condition or input.

The calling code does not need to know which concrete implementation is being created.

### Problem

Suppose an application supports:

- Email notifications.
- SMS notifications.
- Push notifications.

Without a factory, object creation logic may be repeated across multiple services.

### Architecture

```text
          NotificationService
                   |
                   v
          NotificationFactory
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Email     SMS      Push
        Sender   Sender    Sender
```

### Java Example

**Step 1: Create an interface**

```java
public interface Notification {

    void send(String message);
}
```

**Step 2: Create implementations**

```java
public class EmailNotification
        implements Notification {

    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}
```

```java
public class SmsNotification
        implements Notification {

    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}
```

**Step 3: Create the factory**

```java
public class NotificationFactory {

    public static Notification create(String type) {

        return switch (type.toLowerCase()) {

            case "email" ->
                    new EmailNotification();

            case "sms" ->
                    new SmsNotification();

            default ->
                    throw new IllegalArgumentException(
                            "Unsupported notification type"
                    );
        };
    }
}
```

**Step 4: Use the factory**

```java
public class NotificationService {

    public void notifyUser(String type, String message) {

        Notification notification =
                NotificationFactory.create(type);

        notification.send(message);
    }
}
```

### Advantages

- Centralizes object creation.
- Reduces coupling.
- Hides implementation details.
- Makes it easier to introduce new implementations.

### Disadvantages

- Factory logic can grow when many implementations are added.
- A poorly designed factory can become a large conditional block.

### Real-World Use Cases

- Payment gateway selection.
- Notification provider selection.
- Database driver creation.
- File parser selection.
- Cloud storage provider selection.

### Interview Question

**Q: What is the difference between Factory and Singleton?**

Factory focuses on creating appropriate objects. Singleton focuses on ensuring a particular class has one instance.

---

## 5. Abstract Factory Pattern

### Definition

Abstract Factory provides an interface for creating families of related objects without specifying their concrete classes.

### Problem

Suppose an application supports two cloud providers:

- AWS.
- Azure.

Each provider has different implementations for:

- Object storage.
- Message queues.
- Secret management.

We want to create a complete family of compatible cloud services without tightly coupling business logic to a provider.

### Architecture

```text
                 CloudFactory
                      |
             +--------+--------+
             |                 |
             v                 v
          AWSFactory        AzureFactory
             |                 |
       +-----+-----+     +-----+-----+
       |           |     |           |
       v           v     v           v
    Storage      Queue Storage     Queue
    Service      Service Service   Service
```

### Java Example

**Step 1: Define product interfaces**

```java
public interface Storage {

    void upload(String file);
}
```

```java
public interface MessageQueue {

    void publish(String message);
}
```

**Step 2: Define the abstract factory**

```java
public interface CloudFactory {

    Storage createStorage();

    MessageQueue createQueue();
}
```

**Step 3: AWS implementation**

```java
public class AwsStorage implements Storage {

    public void upload(String file) {
        System.out.println("Uploading to S3");
    }
}
```

```java
public class AwsQueue implements MessageQueue {

    public void publish(String message) {
        System.out.println("Publishing to SQS");
    }
}
```

```java
public class AwsFactory implements CloudFactory {

    public Storage createStorage() {
        return new AwsStorage();
    }

    public MessageQueue createQueue() {
        return new AwsQueue();
    }
}
```

**Step 4: Azure implementation**

```java
public class AzureStorage implements Storage {

    public void upload(String file) {
        System.out.println("Uploading to Azure Blob");
    }
}
```

```java
public class AzureQueue implements MessageQueue {

    public void publish(String message) {
        System.out.println("Publishing to Azure Queue");
    }
}
```

```java
public class AzureFactory implements CloudFactory {

    public Storage createStorage() {
        return new AzureStorage();
    }

    public MessageQueue createQueue() {
        return new AzureQueue();
    }
}
```

**Step 5: Client usage**

```java
public class CloudApplication {

    private final Storage storage;
    private final MessageQueue queue;

    public CloudApplication(CloudFactory factory) {

        this.storage = factory.createStorage();
        this.queue = factory.createQueue();
    }

    public void execute() {

        storage.upload("report.csv");

        queue.publish("Report uploaded");
    }
}
```

The application can switch cloud providers by supplying a different factory.

### Factory vs Abstract Factory

| Factory | Abstract Factory |
|---|---|
| Creates an object | Creates families of related objects |
| Often uses a method or class | Uses an interface representing a family of factories |
| Suitable for one product hierarchy | Suitable for multiple related product hierarchies |
| Usually simpler | More flexible but more complex |

### Interview Question

**Q: When would you use Abstract Factory instead of Factory?**

When I need to create multiple related objects that must work together, such as a cloud provider's storage, queue, and secret-management implementations.

---

## 6. Builder Pattern

### Definition

Builder constructs complex objects step by step.

It is useful when an object has many optional parameters or when its construction process should be separated from its final representation.

### Problem

Consider a user configuration object with many fields.

Using a constructor with many parameters makes object creation difficult to understand.

```java
User user = new User(
    "Sumit",
    "sumit@example.com",
    30,
    true,
    "Bengaluru"
);
```

It is easy to mix up parameter positions.

### Builder Architecture

```text
           UserBuilder
                |
       +--------+--------+
       |        |        |
       v        v        v
      Name    Email    Location
                |
                v
              build()
                |
                v
             User Object
```

### Java Example

```java
public class User {

    private final String name;
    private final String email;
    private final int age;
    private final String city;

    private User(Builder builder) {

        this.name = builder.name;
        this.email = builder.email;
        this.age = builder.age;
        this.city = builder.city;
    }

    public static class Builder {

        private String name;
        private String email;
        private int age;
        private String city;

        public Builder name(String name) {
            this.name = name;
            return this;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder city(String city) {
            this.city = city;
            return this;
        }

        public User build() {

            if (name == null || name.isBlank()) {
                throw new IllegalArgumentException(
                        "Name is required"
                );
            }

            return new User(this);
        }
    }
}
```

Usage:

```java
User user = new User.Builder()
        .name("Sumit")
        .email("sumit@example.com")
        .age(30)
        .city("Bengaluru")
        .build();
```

### Builder in Java and Spring

Common examples:

- `StringBuilder`.
- `HttpRequest.Builder`.
- `ResponseEntity` builder APIs.
- Lombok `@Builder`.

Example:

```java
@Builder
public class DeviceRequest {

    private String deviceId;

    private String deviceType;

    private String location;
}
```

### Advantages

- Readable object creation.
- Handles optional parameters.
- Supports immutable objects.
- Can validate values during construction.

### Disadvantages

- More code and additional classes.
- Unnecessary for objects with very few parameters.

### Interview Question

**Q: Why use Builder instead of constructor overloading?**

Builder provides readable, flexible object creation without creating multiple overloaded constructors for different parameter combinations.

---

# PART 2: BEHAVIORAL DESIGN PATTERNS

Behavioral patterns focus on how objects communicate and distribute responsibilities.

## 7. Strategy Pattern

### Definition

Strategy defines a family of algorithms, encapsulates each algorithm, and makes them interchangeable.

The client selects the required strategy without depending on its internal implementation.

### Problem

Suppose an application supports multiple payment methods:

- Credit card.
- UPI.
- Net banking.

Using many `if-else` conditions inside one payment service makes the code difficult to extend.

### Architecture

```text
             PaymentService
                   |
                   v
            PaymentStrategy
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Credit     UPI     NetBanking
        Card    Strategy   Strategy
```

### Java Example

**Step 1: Strategy interface**

```java
public interface PaymentStrategy {

    void pay(double amount);
}
```

**Step 2: Concrete strategies**

```java
public class UpiPayment implements PaymentStrategy {

    public void pay(double amount) {
        System.out.println("Paid using UPI: " + amount);
    }
}
```

```java
public class CardPayment implements PaymentStrategy {

    public void pay(double amount) {
        System.out.println("Paid using Card: " + amount);
    }
}
```

**Step 3: Context**

```java
public class PaymentService {

    private final PaymentStrategy strategy;

    public PaymentService(PaymentStrategy strategy) {
        this.strategy = strategy;
    }

    public void processPayment(double amount) {
        strategy.pay(amount);
    }
}
```

**Step 4: Usage**

```java
PaymentService service =
        new PaymentService(new UpiPayment());

service.processPayment(1000);
```

### Strategy in Spring Boot

```java
public interface NotificationStrategy {

    String getType();

    void send(String message);
}
```

```java
@Component
public class EmailStrategy implements NotificationStrategy {

    public String getType() {
        return "EMAIL";
    }

    public void send(String message) {
        System.out.println("Sending email");
    }
}
```

```java
@Component
public class SmsStrategy implements NotificationStrategy {

    public String getType() {
        return "SMS";
    }

    public void send(String message) {
        System.out.println("Sending SMS");
    }
}
```

A Spring service can inject all implementations:

```java
@Service
public class NotificationService {

    private final Map<String, NotificationStrategy> strategies;

    public NotificationService(
            List<NotificationStrategy> strategyList) {

        this.strategies = strategyList.stream()
                .collect(Collectors.toMap(
                        s -> s.getType().toUpperCase(),
                        Function.identity()
                ));
    }

    public void send(String type, String message) {

        NotificationStrategy strategy =
                strategies.get(type.toUpperCase());

        if (strategy == null) {
            throw new IllegalArgumentException(
                    "Unsupported notification type"
            );
        }

        strategy.send(message);
    }
}
```

### Advantages

- Eliminates large conditional blocks.
- Follows Open/Closed Principle.
- Makes implementations independently testable.
- Allows runtime selection of algorithms.

### Disadvantages

- Introduces multiple strategy classes.
- Client or configuration must select the correct strategy.

### Real-World Use Cases

- Payment processing.
- Discount calculation.
- Authentication mechanisms.
- Notification channels.
- Data compression.
- Pricing algorithms.

### Interview Question

**Q: What is the difference between Strategy and Factory?**

Strategy selects or encapsulates behavior. Factory encapsulates object creation. They can be used together: a factory creates the appropriate strategy implementation.

---

## 8. Observer Pattern

### Definition

Observer defines a one-to-many dependency between objects.

When one object changes its state, all registered observers are notified automatically.

### Problem

Suppose a device-monitoring application detects a device failure.

Multiple components need to react:

- Notification service.
- Audit service.
- Dashboard service.
- Alerting service.

The device-monitoring service should not tightly couple itself to all these components.

### Architecture

```text
             DeviceMonitor
                   |
             State Changes
                   |
             Notification
                   |
        +----------+----------+
        |          |          |
        v          v          v
      Email      Audit     Dashboard
      Service    Service    Service
```

### Java Example

**Step 1: Observer interface**

```java
public interface Observer {

    void update(String event);
}
```

**Step 2: Concrete observers**

```java
public class EmailObserver implements Observer {

    public void update(String event) {
        System.out.println("Email alert: " + event);
    }
}
```

```java
public class AuditObserver implements Observer {

    public void update(String event) {
        System.out.println("Audit event: " + event);
    }
}
```

**Step 3: Subject**

```java
public class DeviceMonitor {

    private final List<Observer> observers =
            new ArrayList<>();

    public void subscribe(Observer observer) {
        observers.add(observer);
    }

    public void unsubscribe(Observer observer) {
        observers.remove(observer);
    }

    public void notifyObservers(String event) {

        for (Observer observer : observers) {
            observer.update(event);
        }
    }

    public void markDeviceDown(String deviceId) {

        notifyObservers(
                "Device is down: " + deviceId
        );
    }
}
```

**Step 4: Usage**

```java
DeviceMonitor monitor = new DeviceMonitor();

monitor.subscribe(new EmailObserver());
monitor.subscribe(new AuditObserver());

monitor.markDeviceDown("DEVICE-101");
```

### Observer in Spring Boot

Spring application events provide an event-driven mechanism similar to Observer.

Publishing an event:

```java
@Service
public class DeviceService {

    private final ApplicationEventPublisher publisher;

    public DeviceService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    public void deviceDown(String deviceId) {

        publisher.publishEvent(
                new DeviceDownEvent(deviceId)
        );
    }
}
```

Event class:

```java
public record DeviceDownEvent(String deviceId) {
}
```

Listener:

```java
@Component
public class DeviceAlertListener {

    @EventListener
    public void handle(DeviceDownEvent event) {

        System.out.println(
                "Device down: " + event.deviceId()
        );
    }
}
```

For asynchronous processing, `@Async` can be used with suitable executor configuration.

For reliable cross-service delivery, use a durable message broker such as Kafka or RabbitMQ rather than relying only on in-memory application events.

### Advantages

- Loose coupling.
- Supports multiple subscribers.
- Easy to introduce new event handlers.
- Useful for event-driven applications.

### Disadvantages

- Notification order may be difficult to control.
- Observer failures need careful handling.
- Too many synchronous observers can increase latency.
- Event loops and memory leaks are possible if subscriptions are not managed.

### Observer vs Event-Driven Architecture

Observer is an object-level communication pattern.

Event-driven architecture is a broader architectural style that can use message brokers, durable events, and independently deployed services.

---

## 9. Template Method Pattern

### Definition

Template Method defines the skeleton of an algorithm in a base class while allowing subclasses to customize specific steps.

The overall algorithm structure remains unchanged.

### Problem

Suppose an application imports different file formats:

- CSV.
- Excel.
- JSON.

All imports follow a similar process:

1. Read the file.
2. Validate the data.
3. Transform the data.
4. Save the data.

Only file-reading and parsing logic changes.

### Architecture

```text
              DataImporter
                   |
          importData() Template
                   |
       +-----------+-----------+
       |                       |
       v                       v
    CsvImporter           JsonImporter
       |                       |
       v                       v
    Read CSV                Read JSON
       |                       |
       +-----------+-----------+
                   |
          Common Validation
                   |
             Save Data
```

### Java Example

```java
public abstract class DataImporter {

    public final void importData() {

        readFile();

        validateData();

        transformData();

        saveData();
    }

    protected abstract void readFile();

    protected void validateData() {
        System.out.println("Validating data");
    }

    protected abstract void transformData();

    protected void saveData() {
        System.out.println("Saving data");
    }
}
```

CSV implementation:

```java
public class CsvImporter extends DataImporter {

    @Override
    protected void readFile() {
        System.out.println("Reading CSV");
    }

    @Override
    protected void transformData() {
        System.out.println("Transforming CSV");
    }
}
```

Usage:

```java
DataImporter importer = new CsvImporter();

importer.importData();
```

### Advantages

- Reuses common algorithm structure.
- Prevents subclasses from changing the overall workflow when the template method is final.
- Supports customization of individual steps.

### Disadvantages

- Inheritance introduces coupling.
- Changes in the base class can affect subclasses.
- Less flexible than composition for highly variable workflows.

### Real-World Use Cases

- ETL pipelines.
- File imports.
- Authentication workflows.
- Report generation.
- Batch processing.

---

## 10. Chain of Responsibility Pattern

### Definition

Chain of Responsibility passes a request through a sequence of handlers.

Each handler either processes the request or forwards it to the next handler.

### Problem

Suppose an API request requires:

1. Authentication.
2. Authorization.
3. Validation.
4. Rate limiting.
5. Business processing.

Instead of putting everything in one large method, responsibilities can be separated into handlers.

### Architecture

```text
             Incoming Request
                    |
                    v
              Authentication
                    |
                    v
               Authorization
                    |
                    v
                Validation
                    |
                    v
                Rate Limit
                    |
                    v
              Business Logic
```

A handler can reject the request or pass it along.

### Java Example

```java
public abstract class Handler {

    protected Handler next;

    public Handler setNext(Handler next) {
        this.next = next;
        return next;
    }

    public abstract void handle(String request);
}
```

Authentication handler:

```java
public class AuthenticationHandler extends Handler {

    public void handle(String request) {

        System.out.println("Checking authentication");

        if (request == null) {
            throw new SecurityException(
                    "Unauthenticated request"
            );
        }

        if (next != null) {
            next.handle(request);
        }
    }
}
```

Validation handler:

```java
public class ValidationHandler extends Handler {

    public void handle(String request) {

        System.out.println("Validating request");

        if (request.isBlank()) {
            throw new IllegalArgumentException(
                    "Invalid request"
            );
        }

        if (next != null) {
            next.handle(request);
        }
    }
}
```

Business handler:

```java
public class BusinessHandler extends Handler {

    public void handle(String request) {
        System.out.println("Processing request");
    }
}
```

Chain construction:

```java
Handler authentication = new AuthenticationHandler();

Handler validation = new ValidationHandler();

Handler business = new BusinessHandler();

authentication
        .setNext(validation)
        .setNext(business);

authentication.handle("DEVICE-101");
```

### Real-World Use Cases

- Servlet filters.
- Spring Security filter chain.
- Logging pipelines.
- Validation pipelines.
- Request processing middleware.

### Advantages

- Separates responsibilities.
- Makes handlers reusable.
- Supports flexible processing order.
- Reduces direct coupling between handlers.

### Disadvantages

- Request may not be handled if the chain is incomplete.
- Debugging can be harder.
- Processing may stop unexpectedly if handlers are configured incorrectly.

### Interview Question

**Q: Is Spring Security based on Chain of Responsibility?**

Yes. Spring Security uses a filter chain in which multiple security filters process HTTP requests before they reach the application endpoint.

---

## 11. Command Pattern

### Definition

Command encapsulates a request as an object.

It separates the object that initiates an operation from the object that performs it.

### Problem

Suppose a telecom platform supports operations such as:

- Enable device.
- Disable device.
- Restart device.

Instead of directly invoking device operations from UI or controller logic, each operation can be represented as a command.

### Architecture

```text
                 Client
                   |
                   v
               Invoker
                   |
                   v
                Command
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Enable   Disable  Restart
        Command  Command  Command
          |        |        |
          +--------+--------+
                   |
                   v
               Device
               Receiver
```

### Java Example

Command interface:

```java
public interface Command {

    void execute();
}
```

Receiver:

```java
public class Device {

    public void enable() {
        System.out.println("Device enabled");
    }

    public void disable() {
        System.out.println("Device disabled");
    }
}
```

Concrete command:

```java
public class EnableDeviceCommand implements Command {

    private final Device device;

    public EnableDeviceCommand(Device device) {
        this.device = device;
    }

    public void execute() {
        device.enable();
    }
}
```

Invoker:

```java
public class DeviceController {

    private final Command command;

    public DeviceController(Command command) {
        this.command = command;
    }

    public void executeCommand() {
        command.execute();
    }
}
```

Usage:

```java
Device device = new Device();

Command command =
        new EnableDeviceCommand(device);

DeviceController controller =
        new DeviceController(command);

controller.executeCommand();
```

### Advantages

- Separates request creation from execution.
- Supports command queues.
- Supports audit logging.
- Can support undo and redo.
- Useful for asynchronous execution.

### Disadvantages

- More classes.
- Can introduce unnecessary abstraction for simple operations.

### Real-World Use Cases

- Job scheduling.
- Background tasks.
- Message processing.
- Undo/redo functionality.
- Device operations.
- Workflow engines.

---

## 12. State Pattern

### Definition

State allows an object to change its behavior when its internal state changes.

Instead of maintaining large conditional blocks, each state has its own behavior.

### Problem

Consider a payment with states:

- CREATED.
- PROCESSING.
- SUCCESS.
- FAILED.

Different operations are allowed depending on the current state.

### Without State Pattern

```java
if (status.equals("CREATED")) {
    // Process payment
} else if (status.equals("SUCCESS")) {
    // Reject duplicate processing
} else if (status.equals("FAILED")) {
    // Retry or reject
}
```

As the number of states increases, the conditional logic becomes difficult to maintain.

### Architecture

```text
              PaymentContext
                    |
                    v
                PaymentState
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
      Created   Processing   Completed
        State      State       State
```

### Java Example

State interface:

```java
public interface PaymentState {

    void process(PaymentContext context);
}
```

Context:

```java
public class PaymentContext {

    private PaymentState state;

    public PaymentContext(PaymentState state) {
        this.state = state;
    }

    public void setState(PaymentState state) {
        this.state = state;
    }

    public void process() {
        state.process(this);
    }
}
```

Created state:

```java
public class CreatedState implements PaymentState {

    public void process(PaymentContext context) {

        System.out.println("Payment processing started");

        context.setState(new CompletedState());
    }
}
```

Completed state:

```java
public class CompletedState implements PaymentState {

    public void process(PaymentContext context) {

        System.out.println("Payment already completed");
    }
}
```

Usage:

```java
PaymentContext payment =
        new PaymentContext(new CreatedState());

payment.process();

payment.process();
```

### Advantages

- Separates behavior by state.
- Reduces complex conditional logic.
- Makes state-specific behavior easier to test.
- Supports controlled state transitions.

### Disadvantages

- Introduces multiple state classes.
- Can become complex if there are many states and transitions.
- State transition rules must be designed carefully.

### State vs Strategy

| Strategy | State |
|---|---|
| Selects an algorithm | Represents an object's current state |
| Usually selected by the client or configuration | Often changes as the object progresses |
| Strategies are generally interchangeable | States define permitted transitions and behavior |
| Example: payment method | Example: payment lifecycle |

---

# PART 3: STRUCTURAL DESIGN PATTERNS

Structural patterns focus on how classes and objects are composed to form larger structures.

## 13. Adapter Pattern

### Definition

Adapter allows two incompatible interfaces to work together.

It converts the interface of an existing class into the interface expected by the client.

### Problem

Suppose your application expects this interface:

```java
public interface PaymentGateway {

    void processPayment(double amount);
}
```

But an external provider exposes a different method:

```java
public class ExternalPaymentProvider {

    public void makeTransaction(double amount) {

        System.out.println(
                "External payment: " + amount
        );
    }
}
```

The application cannot directly use the provider through the expected interface.

### Architecture

```text
             Application
                  |
                  v
            PaymentGateway
                  |
                  v
           PaymentAdapter
                  |
                  v
       ExternalPaymentProvider
```

### Java Example

```java
public class PaymentAdapter implements PaymentGateway {

    private final ExternalPaymentProvider provider;

    public PaymentAdapter(
            ExternalPaymentProvider provider) {

        this.provider = provider;
    }

    @Override
    public void processPayment(double amount) {

        provider.makeTransaction(amount);
    }
}
```

Usage:

```java
ExternalPaymentProvider provider =
        new ExternalPaymentProvider();

PaymentGateway gateway =
        new PaymentAdapter(provider);

gateway.processPayment(1000);
```

### Real-World Use Cases

- Integrating third-party payment providers.
- Legacy system integration.
- Different cloud storage SDKs.
- External APIs with incompatible data formats.
- Wrapping an old interface with a new interface.

### Advantages

- Reuses existing code.
- Avoids modifying external or legacy implementations.
- Reduces integration coupling.

### Interview Question

**Q: What is the difference between Adapter and Facade?**

Adapter converts an incompatible interface into an expected interface. Facade provides a simplified interface to a complex subsystem.

---

## 14. Decorator Pattern

### Definition

Decorator dynamically adds additional behavior to an existing object without changing its original class.

It follows composition and wrapping instead of modifying the original implementation.

### Problem

Suppose an application sends notifications.

We want to add:

- Logging.
- Encryption.
- Retry behavior.
- Metrics.

Instead of creating many subclasses for every combination, we can wrap the original notification service with decorators.

### Architecture

```text
               Notification
                    |
                    v
             LoggingDecorator
                    |
                    v
            EncryptionDecorator
                    |
                    v
              EmailService
```

### Java Example

Interface:

```java
public interface Notification {

    void send(String message);
}
```

Concrete component:

```java
public class EmailNotification implements Notification {

    public void send(String message) {
        System.out.println("Email sent: " + message);
    }
}
```

Decorator:

```java
public abstract class NotificationDecorator
        implements Notification {

    protected final Notification notification;

    protected NotificationDecorator(
            Notification notification) {

        this.notification = notification;
    }
}
```

Logging decorator:

```java
public class LoggingDecorator
        extends NotificationDecorator {

    public LoggingDecorator(Notification notification) {
        super(notification);
    }

    public void send(String message) {

        System.out.println("Logging notification");

        notification.send(message);
    }
}
```

Usage:

```java
Notification notification =
        new LoggingDecorator(
                new EmailNotification()
        );

notification.send("Device is down");
```

### Decorator vs Inheritance

Inheritance adds behavior through subclassing.

Decorator adds behavior by wrapping an object that implements the same interface.

Decorator allows combinations of behavior at runtime.

### Real-World Java Examples

- `BufferedInputStream`.
- `DataInputStream`.
- `BufferedReader`.
- Java I/O stream wrappers.

Example:

```java
InputStream input =
        new BufferedInputStream(
                new FileInputStream("data.txt")
        );
```

`BufferedInputStream` decorates the original input stream with buffering functionality.

### Advantages

- Adds behavior dynamically.
- Follows Open/Closed Principle.
- Avoids large inheritance hierarchies.
- Supports flexible behavior combinations.

### Disadvantages

- Multiple wrappers can make debugging difficult.
- Object construction may become complex.
- The order of decorators can matter.

---

## 15. Proxy Pattern

### Definition

Proxy provides a substitute object that controls access to another object.

The proxy exposes the same interface and can perform additional operations before or after delegating to the real object.

### Problem

Suppose an application calls an expensive external service.

We want to:

- Check authorization.
- Apply caching.
- Record metrics.
- Control access.
- Perform lazy initialization.

A proxy can handle these responsibilities.

### Architecture

```text
                Client
                   |
                   v
                 Proxy
                   |
          Access / Logging /
          Caching / Security
                   |
                   v
             Real Service
```

### Java Example

Interface:

```java
public interface DeviceService {

    String getDeviceStatus(String deviceId);
}
```

Real service:

```java
public class RealDeviceService implements DeviceService {

    public String getDeviceStatus(String deviceId) {

        System.out.println("Calling external system");

        return "ACTIVE";
    }
}
```

Proxy:

```java
public class DeviceServiceProxy implements DeviceService {

    private final DeviceService realService;

    public DeviceServiceProxy(DeviceService realService) {
        this.realService = realService;
    }

    public String getDeviceStatus(String deviceId) {

        System.out.println("Checking authorization");

        return realService.getDeviceStatus(deviceId);
    }
}
```

Usage:

```java
DeviceService service =
        new DeviceServiceProxy(
                new RealDeviceService()
        );

service.getDeviceStatus("DEVICE-101");
```

### Proxy Types

| Proxy Type | Purpose |
|---|---|
| Virtual Proxy | Delays creation of expensive objects |
| Protection Proxy | Controls access |
| Remote Proxy | Represents a remote object |
| Caching Proxy | Caches results |
| Logging Proxy | Records method calls |

### Proxy in Spring

Spring uses proxies extensively for features such as:

- `@Transactional`.
- `@Async`.
- Method security.
- Caching with `@Cacheable`.

Example:

```java
@Service
public class AccountService {

    @Transactional
    public void transferMoney() {
        // Database operations
    }
}
```

Spring can create a proxy that intercepts the method call and manages transaction behavior.

### Important Interview Point: Self-Invocation

Consider:

```java
@Service
public class PaymentService {

    public void process() {
        savePayment();
    }

    @Transactional
    public void savePayment() {
        // Database operation
    }
}
```

When `process()` calls `savePayment()` through `this`, the call normally does not pass through the Spring proxy.

Therefore, the transaction annotation may not be applied as expected in the standard proxy-based configuration.

A common solution is to move the transactional operation into another Spring-managed bean and call it through the injected proxy.

### Proxy vs Decorator

| Proxy | Decorator |
|---|---|
| Controls access to an object | Adds behavior to an object |
| Often manages security, caching, or remote access | Often adds optional responsibilities |
| May hide the real object | Typically wraps an object to extend behavior |
| Client may be unaware of the proxy | Client generally treats the decorator as the component |

Both can use the same interface and composition, so their structures can look very similar. Their primary intent is different.

---

## 16. Facade Pattern

### Definition

Facade provides a simplified interface to a complex subsystem.

It hides internal implementation details and allows clients to perform operations through a single entry point.

### Problem

Suppose generating a compliance report requires:

1. Fetching device data.
2. Fetching compliance controls.
3. Generating analytics.
4. Creating a PDF.
5. Sending an email.

Without a facade, the controller may need to call all five services.

### Architecture

```text
              ReportController
                     |
                     v
                ReportFacade
                     |
         +-----------+-----------+
         |           |           |
         v           v           v
      Device     Compliance   Analytics
      Service     Service      Service
         |           |           |
         +-----------+-----------+
                     |
                     v
                PDF Service
                     |
                     v
               Email Service
```

### Java Example

```java
@Service
public class ReportFacade {

    private final DeviceService deviceService;
    private final ComplianceService complianceService;
    private final PdfService pdfService;
    private final EmailService emailService;

    public ReportFacade(
            DeviceService deviceService,
            ComplianceService complianceService,
            PdfService pdfService,
            EmailService emailService) {

        this.deviceService = deviceService;
        this.complianceService = complianceService;
        this.pdfService = pdfService;
        this.emailService = emailService;
    }

    public void generateReport(String deviceId) {

        var device =
                deviceService.getDevice(deviceId);

        var controls =
                complianceService.getControls(deviceId);

        var pdf =
                pdfService.generate(device, controls);

        emailService.send(pdf);
    }
}
```

Controller:

```java
@RestController
@RequestMapping("/reports")
public class ReportController {

    private final ReportFacade facade;

    public ReportController(ReportFacade facade) {
        this.facade = facade;
    }

    @PostMapping("/{deviceId}")
    public ResponseEntity<String> generate(
            @PathVariable String deviceId) {

        facade.generateReport(deviceId);

        return ResponseEntity.ok("Report generated");
    }
}
```

### Advantages

- Simplifies client interactions.
- Reduces coupling.
- Centralizes orchestration.
- Hides subsystem complexity.

### Disadvantages

- Facade can become a large class.
- Can become a bottleneck for unrelated business operations.
- Must not turn into a god object.

### Facade vs Adapter

| Facade | Adapter |
|---|---|
| Simplifies a complex interface | Converts an incompatible interface |
| Usually coordinates multiple subsystem services | Usually wraps an existing component |
| Provides a convenient entry point | Provides compatibility |
| Example: report generation | Example: external payment integration |

---

# PART 4: ENTERPRISE AND ARCHITECTURAL PATTERNS

## 17. Circuit Breaker Pattern

### Definition

Circuit Breaker prevents repeated calls to a dependency that is experiencing failures.

It temporarily stops requests to an unhealthy service, allowing it to recover and preventing cascading failures.

### Problem

Suppose Service A depends on Service B.

Service B becomes unavailable.

Without protection, Service A may continue making requests, causing:

- Thread exhaustion.
- Connection pool exhaustion.
- Increased response latency.
- Cascading failures.

Circuit Breaker temporarily blocks calls to Service B.

### Architecture

```text
             Service A
                 |
                 v
           Circuit Breaker
                 |
          +------+------+
          |             |
          v             v
       CLOSED          OPEN
          |             |
          v             v
      Service B       Fallback
          |
          v
       Response
```

### Circuit Breaker States

**1. CLOSED**

Requests are allowed.

The circuit breaker monitors failures.

**2. OPEN**

Requests are rejected or directed to fallback without calling the unhealthy dependency.

**3. HALF-OPEN**

A limited number of test calls are allowed.

If they succeed, the circuit closes. If they fail, it opens again.

### State Transition

```text
        CLOSED
           |
      Failure Threshold
           |
           v
          OPEN
           |
      Wait Duration
           |
           v
       HALF-OPEN
         /     \
    Success   Failure
       |         |
       v         v
     CLOSED     OPEN
```

### Resilience4j Example

Dependency:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

Example:

```java
@Service
public class DeviceClientService {

    private final ExternalDeviceClient client;

    public DeviceClientService(ExternalDeviceClient client) {
        this.client = client;
    }

    @CircuitBreaker(
        name = "deviceClient",
        fallbackMethod = "fallback"
    )
    public String getStatus(String deviceId) {

        return client.getStatus(deviceId);
    }

    public String fallback(
            String deviceId,
            Throwable ex) {

        return "DEVICE_STATUS_UNAVAILABLE";
    }
}
```

Configuration:

```yaml
resilience4j:
  circuitbreaker:
    instances:
      deviceClient:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

### Circuit Breaker vs Retry vs Timeout

| Pattern | Purpose |
|---|---|
| Timeout | Limits how long a call can wait |
| Retry | Reattempts a failed operation |
| Circuit Breaker | Stops calls to an unhealthy dependency |
| Bulkhead | Isolates resources |

These patterns are complementary.

### Important Production Considerations

- Do not retry every failure.
- Use bounded retries.
- Apply exponential backoff and jitter where appropriate.
- Configure timeouts.
- Use circuit breakers for dependencies that can fail independently.
- Ensure fallback responses are safe.
- Monitor failure rate and circuit state.

### Interview Question

**Q: What is a cascading failure?**

A cascading failure occurs when one component failure causes dependent components to become overloaded or unavailable, eventually affecting the entire system.

Circuit breakers, timeouts, and bulkheads help prevent this.

---

## 18. Repository Pattern

### Definition

Repository provides an abstraction between business logic and data-access logic.

It allows the business layer to interact with data through a collection-like interface without depending directly on database implementation details.

### Problem

Without Repository, service classes may contain database queries and persistence logic.

This creates tight coupling between business logic and the database.

### Architecture

```text
             Controller
                 |
                 v
              Service
                 |
                 v
             Repository
                 |
                 v
          JPA / Hibernate
                 |
                 v
              Database
```

### Java Spring Boot Example

Entity:

```java
@Entity
public class Device {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String deviceName;

    private String status;
}
```

Repository:

```java
@Repository
public interface DeviceRepository
        extends JpaRepository<Device, Long> {

    List<Device> findByStatus(String status);
}
```

Service:

```java
@Service
public class DeviceService {

    private final DeviceRepository repository;

    public DeviceService(DeviceRepository repository) {
        this.repository = repository;
    }

    public List<Device> getActiveDevices() {

        return repository.findByStatus("ACTIVE");
    }
}
```

Controller:

```java
@RestController
@RequestMapping("/devices")
public class DeviceController {

    private final DeviceService service;

    public DeviceController(DeviceService service) {
        this.service = service;
    }

    @GetMapping("/active")
    public List<Device> getActiveDevices() {

        return service.getActiveDevices();
    }
}
```

### Repository Responsibilities

- Save entities.
- Retrieve entities.
- Update and delete data.
- Encapsulate query logic.
- Provide pagination and sorting.
- Abstract persistence technology.

### Repository vs DAO

| Repository | DAO |
|---|---|
| Domain-oriented abstraction | Persistence-oriented abstraction |
| Represents access to domain objects | Encapsulates low-level database operations |
| Common in DDD and Spring Data | Common in traditional data-access layers |
| Can coordinate persistence operations | Typically focuses on database access |

The two patterns overlap significantly, and real projects sometimes use the terms interchangeably.

### Spring Data JPA

Spring Data JPA provides repository abstractions such as:

- `CrudRepository`.
- `PagingAndSortingRepository`.
- `JpaRepository`.

Spring generates the implementation at runtime for supported repository interfaces.

### Important Interview Point

Repository does not mean that every database query must be written inside a custom repository class. Spring Data JPA already provides repository interfaces and query-generation capabilities.

---

# 19. Important Design Pattern Comparisons

## 19.1 Factory vs Abstract Factory vs Builder

| Pattern | Main Responsibility | Example |
|---|---|---|
| Factory | Create one suitable object | Notification factory |
| Abstract Factory | Create related object families | AWS/Azure service family |
| Builder | Construct complex objects step by step | User configuration |

## 19.2 Strategy vs State vs Template Method

| Pattern | Main Idea | Example |
|---|---|---|
| Strategy | Interchangeable algorithms | Payment methods |
| State | Behavior changes with internal state | Payment lifecycle |
| Template Method | Fixed algorithm structure with customizable steps | File import |

## 19.3 Adapter vs Decorator vs Proxy vs Facade

| Pattern | Main Intent | Example |
|---|---|---|
| Adapter | Convert interface | External payment API |
| Decorator | Add behavior | Logging around notifications |
| Proxy | Control access | Spring transaction proxy |
| Facade | Simplify subsystem | Report generation |

## 19.4 Observer vs Command

| Observer | Command |
|---|---|
| Notifies interested subscribers | Encapsulates an operation |
| One-to-many notification | Represents a request as an object |
| Example: device failure event | Example: restart device command |

## 19.5 Singleton vs Spring Singleton Bean

| Singleton Pattern | Spring Singleton Scope |
|---|---|
| Ensures one instance through class-level design | One bean instance per bean definition per application context |
| Usually implemented explicitly | Managed by Spring container |
| Can be global to a class loader when correctly implemented | Separate application contexts can have separate instances |
| Requires manual lifecycle management | Spring manages bean lifecycle |

---

# 20. SOLID Principles and Design Patterns

Design patterns often help implement SOLID principles.

| SOLID Principle | Meaning | Related Patterns |
|---|---|---|
| S - Single Responsibility | One class should have one primary responsibility | Repository, Command |
| O - Open/Closed | Open for extension, closed for modification | Strategy, Decorator |
| L - Liskov Substitution | Subtypes should be usable wherever base types are expected | Strategy, Template Method |
| I - Interface Segregation | Prefer focused interfaces | Adapter, Strategy |
| D - Dependency Inversion | Depend on abstractions, not concrete implementations | Factory, Repository, Strategy |

### Example: Open/Closed Principle with Strategy

Suppose the application initially supports email notifications.

Later, SMS notification is required.

Without Strategy, the existing service may need additional conditions.

With Strategy, we add a new implementation of the existing interface.

```java
public interface NotificationStrategy {

    void send(String message);
}
```

New implementation:

```java
public class SmsNotification
        implements NotificationStrategy {

    public void send(String message) {
        System.out.println("SMS sent");
    }
}
```

Existing notification logic does not need to be modified.

---

# 21. Real-World Telecom Application: Combining Design Patterns

Consider a network governance application that monitors thousands of network devices.

It supports:

- Multiple device types.
- Multiple notification channels.
- External network-management integrations.
- Compliance reporting.
- Device lifecycle operations.

Different patterns can be applied to different responsibilities.

### Architecture

```text
                   API Controller
                         |
                         v
                    Device Facade
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      DeviceService  ComplianceService  ReportService
          |              |              |
          v              v              v
      Repository     Repository      Repository
          |
          v
       Database

          DeviceService
               |
               v
         Device Strategy
               |
       +-------+-------+
       |               |
       v               v
    SNMP Device     API Device
    Strategy        Strategy

          Device Event
               |
               v
            Observer
               |
       +-------+-------+
       |               |
       v               v
    Audit Service   Notification
                       Service
                          |
                          v
                     Notification
                       Strategy
                          |
                 +--------+--------+
                 |                 |
                 v                 v
               Email              SMS

       External Device API
               |
               v
         Circuit Breaker
               |
               v
         Adapter Layer
               |
               v
       External Integration
```

### Pattern Mapping

| Requirement | Design Pattern | Reason |
|---|---|---|
| Create device handlers | Factory | Select correct implementation |
| Create related cloud services | Abstract Factory | Create compatible service families |
| Construct complex requests | Builder | Simplify object creation |
| Support multiple device protocols | Strategy | Interchangeable behavior |
| Notify audit and alert services | Observer | Decouple event subscribers |
| Process a fixed import workflow | Template Method | Reuse workflow structure |
| Apply request validation pipeline | Chain of Responsibility | Sequential handlers |
| Execute device commands | Command | Encapsulate operations |
| Manage device lifecycle | State | State-dependent behavior |
| Integrate legacy NMS API | Adapter | Convert incompatible interfaces |
| Add logging and metrics | Decorator | Extend behavior |
| Control external service access | Proxy | Intercept calls |
| Simplify report generation | Facade | Hide subsystem complexity |
| Protect external APIs | Circuit Breaker | Prevent cascading failures |
| Access device data | Repository | Abstract persistence |

### Interview Explanation

"In my enterprise applications, I prefer using design patterns based on the problem rather than applying patterns everywhere. For example, I use Strategy when multiple implementations are required, Repository to isolate persistence, Factory for object creation, and Circuit Breaker to protect external dependencies. This keeps services loosely coupled, easier to test, and easier to extend."

---

# 22. Common SDE-2 Interview Questions

### Q1. What are design patterns?

Design patterns are reusable solutions to common software design problems. They provide established ways to structure objects and interactions.

### Q2. What are the three GoF design pattern categories?

Creational, structural, and behavioral.

### Q3. Which pattern ensures one instance?

Singleton.

### Q4. What is the difference between Factory and Builder?

Factory decides which object to create. Builder constructs a complex object step by step.

### Q5. What is Abstract Factory?

It creates families of related objects without exposing their concrete implementations.

### Q6. What is Strategy?

Strategy encapsulates interchangeable algorithms behind a common interface.

### Q7. What is Observer?

Observer allows multiple subscribers to receive notifications when an object changes or publishes an event.

### Q8. What is the difference between Observer and Strategy?

Observer focuses on notifying multiple interested objects. Strategy focuses on selecting interchangeable behavior.

### Q9. What is Adapter?

Adapter converts an incompatible interface into one expected by the client.

### Q10. What is Decorator?

Decorator adds behavior to an object dynamically by wrapping it.

### Q11. What is Proxy?

Proxy controls access to another object while exposing a compatible interface.

### Q12. How does Spring use Proxy?

Spring uses proxies to implement features such as transaction management, asynchronous execution, caching, and method security.

### Q13. Why does self-invocation affect `@Transactional`?

Because an internal method call through `this` normally bypasses the Spring proxy that intercepts transactional method calls.

### Q14. What is Template Method?

Template Method defines the overall algorithm in a base class and allows subclasses to customize selected steps.

### Q15. What is Chain of Responsibility?

It passes a request through multiple handlers, where each handler can process or forward it.

### Q16. What is Command?

Command represents an operation as an object, separating the requester from the executor.

### Q17. What is State?

State allows an object's behavior to change based on its internal state.

### Q18. What is the difference between State and Strategy?

Strategy represents a selected algorithm. State represents a current condition that influences behavior and transitions.

### Q19. What is Facade?

Facade provides a simple entry point to a complex subsystem.

### Q20. What is Circuit Breaker?

Circuit Breaker stops repeated calls to an unhealthy dependency and helps prevent cascading failures.

### Q21. What is Repository?

Repository abstracts persistence operations and separates business logic from database access.

### Q22. Is Repository a GoF design pattern?

No. Repository is an enterprise architectural pattern, commonly associated with Domain-Driven Design.

### Q23. Which design pattern would you use for multiple payment gateways?

Strategy for interchangeable payment behavior, potentially combined with Factory for selecting the implementation.

### Q24. Which pattern would you use to integrate an external API with a different interface?

Adapter.

### Q25. Which pattern would you use to add logging without modifying an existing service?

Decorator or Proxy, depending on the intent. Decorator adds behavior; Proxy controls access and interception.

### Q26. Which pattern is used in Spring Security filters?

Chain of Responsibility.

### Q27. Which pattern is used in Java I/O streams?

Decorator.

### Q28. Can multiple design patterns be used together?

Yes. For example, Factory can create Strategy implementations, Decorator can wrap them with logging, and Proxy can manage access to an external dependency.

### Q29. Are design patterns always beneficial?

No. Unnecessary patterns introduce complexity. Apply them when they solve a real design problem.

### Q30. How do design patterns improve testability?

They encourage separation of responsibilities and programming against interfaces. Dependencies can be replaced with mocks or alternative implementations during testing.

---

# 23. Quick Revision Cheat Sheet

| Pattern | Remember This | Real-World Example |
|---|---|---|
| Singleton | One managed instance | Shared configuration |
| Factory | Creates appropriate object | Notification creation |
| Abstract Factory | Creates related object families | AWS/Azure clients |
| Builder | Builds complex objects step by step | Request construction |
| Strategy | Interchangeable algorithms | Payment methods |
| Observer | One-to-many notifications | Device alerts |
| Adapter | Converts interfaces | Legacy API integration |
| Decorator | Adds behavior dynamically | Buffered streams |
| Proxy | Controls access | Spring transactions |
| Template Method | Fixed workflow, customizable steps | File import |
| Chain of Responsibility | Sequential handlers | Security filters |
| Command | Request as an object | Device operations |
| State | Behavior depends on state | Payment lifecycle |
| Facade | Simplifies complex subsystem | Report generation |
| Circuit Breaker | Stops calls to failing dependency | External API resilience |
| Repository | Abstracts persistence | Spring Data JPA |

---

# 24. SDE-2 Interview Preparation Checklist

- [ ] Explain the three GoF design pattern categories.
- [ ] Implement Singleton and explain thread safety.
- [ ] Explain Factory vs Abstract Factory.
- [ ] Implement Builder with validation.
- [ ] Implement Strategy using Spring dependency injection.
- [ ] Explain Observer using Spring application events.
- [ ] Explain Adapter with a third-party API example.
- [ ] Explain Decorator with Java I/O streams.
- [ ] Explain Proxy and Spring AOP.
- [ ] Explain self-invocation and `@Transactional`.
- [ ] Implement Template Method.
- [ ] Explain Spring Security filter chain.
- [ ] Implement Command with an undo-capable operation.
- [ ] Explain State vs Strategy.
- [ ] Implement Facade for a multi-service workflow.
- [ ] Explain Circuit Breaker states and Resilience4j.
- [ ] Explain Repository vs DAO.
- [ ] Map design patterns to SOLID principles.
- [ ] Identify suitable patterns in an existing Spring Boot application.
- [ ] Explain why a pattern should or should not be used in a particular scenario.

## Final Interview Strategy

For any design pattern question, structure your answer in five steps:

1. **Problem:** What design problem are we solving?
2. **Definition:** What does the pattern do?
3. **Structure:** Which classes or interfaces are involved?
4. **Example:** Explain a practical Java or Spring Boot use case.
5. **Trade-off:** Explain its advantages and when it may introduce unnecessary complexity.

**Key principle:** Do not memorize design pattern names alone. Understand the problem each pattern solves, how it changes object relationships, and why you would choose it in a real enterprise application.




# 14.6 Low-Level Design (LLD)

## 1. Introduction to Low-Level Design

Low-Level Design (LLD) describes how individual components of a software system are structured and implemented.

It focuses on:

- Classes and objects.
- Interfaces and methods.
- Attributes and relationships.
- Business logic.
- Object interactions.
- Design patterns.
- Data structures.
- State management.
- Exception handling.
- Concurrency.
- Testability.

LLD translates the architecture defined in High-Level Design (HLD) into an implementation-level blueprint.

### HLD vs LLD

| High-Level Design (HLD) | Low-Level Design (LLD) |
|---|---|
| Describes overall architecture | Describes internal component design |
| Focuses on services and infrastructure | Focuses on classes, interfaces, and methods |
| Defines service communication | Defines object interactions |
| Covers databases, load balancers, Kafka, etc. | Covers entities, repositories, strategies, etc. |
| Technology and architecture decisions | Implementation and code-level decisions |
| Example: Device Service communicates with Kafka | Example: DeviceService uses DeviceRepository |

### Example: Telecom Device Management System

Suppose we need to design a system that manages network devices.

Functional requirements:

- Register a device.
- Retrieve device details.
- Update device status.
- Delete a device.
- Retrieve devices by status.
- Notify users when a device goes down.

HLD:

```text
             React Application
                    |
                    v
                API Gateway
                    |
                    v
              Device Service
                    |
              +-----+------+
              |            |
              v            v
          PostgreSQL      Kafka
                             |
                             v
                      Notification Service
```

LLD:

```text
             DeviceController
                    |
                    v
              DeviceService
                    |
             DeviceRepository
                    |
                    v
               Device Entity

              DeviceService
                    |
                    v
              DeviceEventPublisher
                    |
                    v
                   Kafka
```

LLD explains exactly how these classes interact and what responsibilities each class owns.

---

# 2. Object Modeling

## Definition

Object modeling is the process of identifying real-world entities, their attributes, behaviors, and relationships, and representing them as software objects.

An object generally contains:

- State: Data or attributes.
- Behavior: Methods or operations.
- Identity: A way to distinguish one object from another.

### Real-World Example

Consider a telecom device.

A device has:

**Attributes:**
- Device ID.
- Device name.
- Device type.
- IP address.
- Status.
- Location.

**Behaviors:**
- Activate device.
- Deactivate device.
- Update status.
- Check connectivity.

### Java Example

```java
public class Device {

    private Long id;
    private String name;
    private String ipAddress;
    private String status;

    public void activate() {
        this.status = "ACTIVE";
    }

    public void deactivate() {
        this.status = "INACTIVE";
    }

    public boolean isActive() {
        return "ACTIVE".equals(status);
    }
}
```

Here:

- `id`, `name`, `ipAddress`, and `status` represent state.
- `activate()`, `deactivate()`, and `isActive()` represent behavior.

## 2.1 Steps in Object Modeling

**Step 1: Identify entities**

Find the important business objects.

Example:

- Device.
- Customer.
- Network.
- ComplianceControl.
- Notification.

**Step 2: Identify attributes**

Determine what information each entity owns.

Example:

```text
Device
------
id
name
ipAddress
status
location
```

**Step 3: Identify behaviors**

Determine what operations each object performs.

```text
Device
------
activate()
deactivate()
updateStatus()
```

**Step 4: Identify relationships**

Understand how objects are connected.

Example:

- One customer can own multiple devices.
- One device can have multiple status history records.
- One compliance control can apply to multiple devices.

**Step 5: Define responsibilities**

Decide which class should own each operation.

For example:

- Device stores device-specific state.
- DeviceService handles business workflows.
- DeviceRepository handles persistence.

## 2.2 Entity vs Value Object

An entity has a distinct identity, while a value object is generally identified by its values.

| Entity | Value Object |
|---|---|
| Has identity | No independent identity |
| Can change over time | Preferably immutable |
| Compared using identity | Compared using values |
| Example: Device | Example: IP address or coordinates |

Java example:

```java
public record IpAddress(String value) {
}
```

A value object should validate its invariants where appropriate.

## 2.3 Object Relationships

### Association

Two objects are connected, but neither necessarily owns the lifecycle of the other.

Example: A customer uses a device.

```text
Customer -------- Device
```

### Aggregation

A whole-part relationship where the parts can exist independently.

Example: A department has employees.

```text
Department o------ Employee
```

### Composition

A strong ownership relationship where the part's lifecycle is generally controlled by the whole.

Example: An order contains order line items that belong to that order.

```text
Order *----------- OrderItem
```

### Inheritance

One class derives from another class.

```text
          Device
             ^
             |
       +-----+------+
       |            |
   Router         Switch
```

### Dependency

One class temporarily uses another class.

```text
DeviceService - - - > DeviceRepository
```

## 2.4 Association vs Aggregation vs Composition

| Relationship | Meaning | Example |
|---|---|---|
| Association | General relationship | Customer and device |
| Aggregation | Weak whole-part relationship | Department and employee |
| Composition | Strong ownership | Order and order items |
| Inheritance | Is-a relationship | Router is a device |
| Dependency | Uses relationship | Service uses repository |

**Interview tip:** Composition and aggregation are modeling concepts. In Java, both may be represented using object references. The difference is mainly ownership and lifecycle semantics.

---

# 3. Class Diagrams

## Definition

A class diagram is a UML structural diagram that represents classes, their attributes, methods, and relationships.

It helps developers understand the static structure of a system.

### Basic Class Diagram Structure

```text
+--------------------------+
|          Device          |
+--------------------------+
| - id: Long               |
| - name: String           |
| - status: DeviceStatus   |
+--------------------------+
| + activate(): void       |
| + deactivate(): void     |
| + getStatus(): Status    |
+--------------------------+
```

### Visibility Symbols

| Symbol | Meaning |
|---|---|
| `+` | Public |
| `-` | Private |
| `#` | Protected |
| `~` | Package-private |

### Relationship Symbols

| UML Symbol | Meaning |
|---|---|
| `A -------- B` | Association |
| `A ..> B` | Dependency |
| `A <|-- B` | Inheritance |
| `A o-- B` | Aggregation |
| `A *-- B` | Composition |
| `A ..|> B` | Realization / interface implementation |

## 3.1 Example: Device Management Class Diagram

```text
                 +----------------------+
                 |      Device          |
                 +----------------------+
                 | - id: Long           |
                 | - name: String       |
                 | - status: Status     |
                 +----------------------+
                 | + activate()         |
                 | + deactivate()       |
                 +----------+-----------+
                            |
                            | 1
                            |
                            | *
                 +----------v-----------+
                 |    DeviceHistory     |
                 +----------------------+
                 | - id: Long           |
                 | - event: String      |
                 | - timestamp: Instant |
                 +----------------------+

                 +----------------------+
                 |    DeviceService     |
                 +----------------------+
                 | + registerDevice()   |
                 | + updateStatus()     |
                 +----------+-----------+
                            |
                            | uses
                            v
                 +----------------------+
                 |   DeviceRepository   |
                 +----------------------+
                 | + save()             |
                 | + findById()         |
                 +----------------------+
```

## 3.2 Multiplicity

Multiplicity defines how many objects can participate in a relationship.

| Notation | Meaning |
|---|---|
| `1` | Exactly one |
| `0..1` | Zero or one |
| `*` or `0..*` | Zero or many |
| `1..*` | One or many |
| `2..5` | Between two and five |

Example:

```text
Customer 1 -------- 0..* Device
```

One customer can own zero or multiple devices.

## 3.3 UML Class Diagram Example Using Mermaid

```mermaid
classDiagram
    class Device {
        -Long id
        -String name
        -DeviceStatus status
        +activate()
        +deactivate()
    }

    class DeviceService {
        +registerDevice()
        +updateStatus()
        +getDevice()
    }

    class DeviceRepository {
        +save()
        +findById()
        +findByStatus()
    }

    class DeviceStatus {
        <<enumeration>>
        ACTIVE
        INACTIVE
        FAILED
    }

    DeviceService --> DeviceRepository
    DeviceService --> Device
    Device --> DeviceStatus
```

### When to Use Class Diagrams

- Before implementing a new feature.
- During object-oriented design interviews.
- When modeling domain entities.
- When reviewing class responsibilities.
- When identifying inheritance and composition.
- When documenting complex business logic.

---

# 4. Sequence Diagrams

## Definition

A sequence diagram is a UML behavioral diagram that shows how objects or components interact over time.

It represents:

- Participants.
- Messages.
- Method calls.
- Responses.
- Execution order.
- Conditional flows.
- Loops.
- Asynchronous interactions.

### Example: Register Device API

Request flow:

1. User sends a request.
2. Controller receives it.
3. Controller calls DeviceService.
4. DeviceService validates the request.
5. DeviceService calls DeviceRepository.
6. Repository saves the device.
7. Controller returns the response.

### Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Controller
    participant Service
    participant Repository
    participant DB

    User->>Controller: POST /devices
    Controller->>Service: registerDevice(request)
    Service->>Service: validate(request)
    Service->>Repository: save(device)
    Repository->>DB: INSERT device
    DB-->>Repository: Generated ID
    Repository-->>Service: Saved Device
    Service-->>Controller: Device Response
    Controller-->>User: HTTP 201 Created
```

### Important Sequence Diagram Elements

| Element | Meaning |
|---|---|
| Actor | External user or system |
| Participant | Object or component |
| Lifeline | Existence of participant over time |
| Message | Method call or communication |
| Return message | Response |
| Activation | Period when a participant is executing |
| `alt` | Alternative conditional paths |
| `opt` | Optional flow |
| `loop` | Repeated interaction |
| `par` | Parallel interaction |

## 4.1 Sequence Diagram with Error Handling

Suppose the device does not exist.

```mermaid
sequenceDiagram
    actor User
    participant Controller
    participant Service
    participant Repository

    User->>Controller: GET /devices/101
    Controller->>Service: getDevice(101)
    Service->>Repository: findById(101)
    Repository-->>Service: Empty result
    Service-->>Controller: DeviceNotFoundException
    Controller-->>User: HTTP 404 Not Found
```

## 4.2 Synchronous vs Asynchronous Messages

**Synchronous call**

The caller waits for the operation to complete.

```text
Controller
    |
    | Synchronous call
    v
DeviceService
    |
    | Return response
    v
Controller
```

**Asynchronous call**

The sender can continue without waiting for the consumer to finish processing.

```text
DeviceService
     |
     | Publish event
     v
    Kafka
     |
     | Consume asynchronously
     v
NotificationService
```

### When to Use Sequence Diagrams

- API request lifecycle.
- Payment workflows.
- Kafka producer-consumer flows.
- Authentication and authorization.
- Database transaction workflows.
- External API integrations.
- Failure and retry scenarios.

### Class Diagram vs Sequence Diagram

| Class Diagram | Sequence Diagram |
|---|---|
| Structural diagram | Behavioral diagram |
| Shows classes and relationships | Shows interactions over time |
| Focuses on static structure | Focuses on execution order |
| Shows attributes and methods | Shows messages and method calls |
| Example: Device and DeviceService | Example: Register Device API flow |

---

# 5. UML (Unified Modeling Language)

## Definition

UML is a standardized visual modeling language used to describe, design, and document software systems.

It provides a common notation for representing software structure and behavior.

UML is not a programming language or a development methodology.

## 5.1 Main UML Diagram Categories

### Structural Diagrams

Represent the static structure of the system.

| Diagram | Purpose |
|---|---|
| Class Diagram | Classes, attributes, methods, relationships |
| Object Diagram | Object instances at a particular moment |
| Component Diagram | Software components and dependencies |
| Deployment Diagram | Runtime infrastructure and deployment nodes |
| Package Diagram | Logical grouping of classes |
| Composite Structure Diagram | Internal structure of a classifier |

### Behavioral Diagrams

Represent system behavior and interactions.

| Diagram | Purpose |
|---|---|
| Use Case Diagram | Actors and system functionality |
| Activity Diagram | Workflow and control flow |
| State Machine Diagram | State transitions |
| Sequence Diagram | Interaction over time |
| Communication Diagram | Object interactions and links |
| Timing Diagram | State/value changes over time |
| Interaction Overview Diagram | High-level interaction flow |

### UML Diagram Selection

| Requirement | Suitable Diagram |
|---|---|
| Model classes | Class diagram |
| Show API interactions | Sequence diagram |
| Show business workflow | Activity diagram |
| Show lifecycle | State machine diagram |
| Show system users and capabilities | Use case diagram |
| Show service deployment | Deployment diagram |
| Show service components | Component diagram |

---

# 6. SOLID Principles

SOLID is a collection of five object-oriented design principles that help create maintainable, extensible, and loosely coupled software.

## 6.1 Single Responsibility Principle (SRP)

**Definition:** A class should have one primary responsibility and one main reason to change.

### Bad Design

```java
public class DeviceService {

    public void registerDevice() {
        // Registration logic
    }

    public void sendEmail() {
        // Email logic
    }

    public void generateReport() {
        // Report logic
    }

    public void saveToDatabase() {
        // Persistence logic
    }
}
```

This class handles multiple unrelated responsibilities.

### Better Design

```java
public class DeviceService {
    public void registerDevice() {
        // Business logic
    }
}
```

```java
public class NotificationService {
    public void sendEmail() {
        // Notification logic
    }
}
```

```java
public class ReportService {
    public void generateReport() {
        // Report generation
    }
}
```

```java
public class DeviceRepository {
    public void save() {
        // Persistence
    }
}
```

### Benefits

- Easier testing.
- Easier maintenance.
- Reduced coupling.
- Clear ownership.

---

## 6.2 Open/Closed Principle (OCP)

**Definition:** Software entities should be open for extension but closed for modification.

Existing behavior should be extendable without repeatedly changing stable code.

### Bad Design

```java
public class NotificationService {

    public void send(String type) {

        if (type.equals("EMAIL")) {
            // Send email
        } else if (type.equals("SMS")) {
            // Send SMS
        }
    }
}
```

Adding another notification type requires modifying the existing method.

### Better Design

```java
public interface Notification {

    void send(String message);
}
```

```java
public class EmailNotification implements Notification {

    public void send(String message) {
        System.out.println("Email sent");
    }
}
```

```java
public class SmsNotification implements Notification {

    public void send(String message) {
        System.out.println("SMS sent");
    }
}
```

A new implementation can be added without modifying the existing implementations.

### Benefits

- Extensibility.
- Reduced regression risk.
- Easier integration of new features.

---

## 6.3 Liskov Substitution Principle (LSP)

**Definition:** Objects of a subclass should be usable wherever objects of the parent class are expected without breaking the correctness of the application.

### Bad Design

```java
class Bird {

    public void fly() {
        System.out.println("Flying");
    }
}

class Penguin extends Bird {

    @Override
    public void fly() {
        throw new UnsupportedOperationException(
                "Penguins cannot fly"
        );
    }
}
```

The subclass violates the expectation that every Bird can fly.

### Better Design

```java
interface Bird {
    void eat();
}

interface FlyingBird extends Bird {
    void fly();
}

class Eagle implements FlyingBird {

    public void eat() {
    }

    public void fly() {
        System.out.println("Eagle flying");
    }
}

class Penguin implements Bird {

    public void eat() {
        System.out.println("Penguin eating");
    }
}
```

### Benefits

- Correct inheritance behavior.
- Predictable implementations.
- Better substitutability.
- Fewer unexpected runtime failures.

---

## 6.4 Interface Segregation Principle (ISP)

**Definition:** Clients should not be forced to depend on methods they do not use.

Prefer multiple focused interfaces over one large interface.

### Bad Design

```java
public interface Device {

    void connect();

    void disconnect();

    void print();

    void scan();

    void fax();
}
```

A simple network device may not support printing, scanning, or faxing.

### Better Design

```java
public interface Connectable {

    void connect();

    void disconnect();
}
```

```java
public interface Printable {

    void print();
}
```

```java
public interface Scannable {

    void scan();
}
```

Classes implement only the capabilities they support.

### Benefits

- Smaller interfaces.
- Less unnecessary implementation.
- Better flexibility.
- Reduced coupling.

---

## 6.5 Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend directly on low-level modules. Both should depend on abstractions.

### Bad Design

```java
public class DeviceService {

    private final MySqlDeviceRepository repository =
            new MySqlDeviceRepository();
}
```

DeviceService directly depends on a specific database implementation.

### Better Design

```java
public interface DeviceRepository {

    void save(Device device);
}
```

```java
public class MySqlDeviceRepository
        implements DeviceRepository {

    public void save(Device device) {
        // MySQL implementation
    }
}
```

```java
public class DeviceService {

    private final DeviceRepository repository;

    public DeviceService(DeviceRepository repository) {
        this.repository = repository;
    }

    public void register(Device device) {
        repository.save(device);
    }
}
```

### Benefits

- Loose coupling.
- Easier unit testing.
- Flexible implementations.
- Easier technology replacement.

### Important: DIP vs Dependency Injection

| DIP | Dependency Injection |
|---|---|
| Design principle | Implementation technique |
| Depends on abstractions | Supplies dependencies from outside |
| Guides architecture | Helps implement that architecture |
| Example: Service depends on interface | Spring injects repository bean |

---

# 7. Interface Design

## Definition

Interface design defines the contracts that classes must follow.

An interface specifies what operations are available without requiring callers to know how those operations are implemented.

### Example

```java
public interface DeviceRepository {

    Device save(Device device);

    Optional<Device> findById(Long id);

    List<Device> findByStatus(DeviceStatus status);
}
```

Different implementations can follow the same contract.

```java
public class JpaDeviceRepository
        implements DeviceRepository {

    // JPA implementation
}
```

```java
public class InMemoryDeviceRepository
        implements DeviceRepository {

    // In-memory implementation
}
```

## 7.1 Good Interface Design Principles

**1. Keep interfaces focused**

Do not create interfaces with unrelated methods.

**2. Use meaningful method names**

```java
findActiveDevices();
```

is clearer than:

```java
getData();
```

**3. Prefer abstractions over implementation details**

Expose business capabilities rather than database-specific details.

**4. Avoid unnecessary interfaces**

Do not create an interface for every class without a meaningful abstraction or extension requirement.

**5. Design stable contracts**

Avoid changing public interfaces unnecessarily because multiple clients may depend on them.

**6. Use suitable return types**

Use `Optional<T>` when absence is a valid single-result outcome. Use collections for multiple results.

**7. Define exception behavior clearly**

Document expected validation, business, and infrastructure failures.

## 7.2 Interface vs Abstract Class

| Interface | Abstract Class |
|---|---|
| Defines a contract | Provides a common base abstraction |
| A class can implement multiple interfaces | A class can extend only one class |
| Supports abstract and default methods | Supports abstract and concrete methods |
| Does not have ordinary instance constructors | Can have constructors |
| Useful for capabilities | Useful for shared state and behavior |

---

# 8. Abstraction

## Definition

Abstraction means exposing essential functionality while hiding unnecessary implementation details.

It helps developers work with what a component does instead of how it does it.

### Real-World Example

When using an ATM, the user selects an operation such as withdrawing money.

The user does not need to understand:

- Database queries.
- Bank network communication.
- Transaction locking.
- Ledger updates.
- Internal fraud checks.

The ATM provides a simplified interface.

### Java Example

```java
public interface PaymentService {

    void pay(double amount);
}
```

```java
public class UpiPaymentService
        implements PaymentService {

    @Override
    public void pay(double amount) {

        // UPI-specific implementation
    }
}
```

The calling code depends on the abstraction.

```java
public class CheckoutService {

    private final PaymentService paymentService;

    public CheckoutService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    public void checkout(double amount) {
        paymentService.pay(amount);
    }
}
```

### Abstraction vs Encapsulation

| Abstraction | Encapsulation |
|---|---|
| Hides implementation complexity | Protects internal state |
| Focuses on what an object does | Focuses on controlling access |
| Achieved through interfaces and abstract classes | Achieved through access modifiers and controlled methods |
| Example: PaymentService interface | Example: private account balance |

### Interview Answer

"Abstraction allows us to expose only the required functionality through interfaces or abstract classes, while hiding implementation details. It reduces coupling and allows us to change implementations without changing the client code."

---

# 9. Composition

## Definition

Composition means building complex objects by combining smaller objects.

Instead of depending heavily on inheritance, a class uses other objects to provide functionality.

### Problem with Inheritance

```java
class EmailNotification {
    public void sendEmail() {
    }
}

class SmsNotification extends EmailNotification {
}
```

This inheritance is incorrect because an SMS notification is not an email notification.

### Better Design Using Composition

```java
public interface MessageSender {

    void send(String message);
}
```

```java
public class EmailSender implements MessageSender {

    public void send(String message) {
        System.out.println("Sending email");
    }
}
```

```java
public class SmsSender implements MessageSender {

    public void send(String message) {
        System.out.println("Sending SMS");
    }
}
```

```java
public class NotificationService {

    private final MessageSender sender;

    public NotificationService(MessageSender sender) {
        this.sender = sender;
    }

    public void notify(String message) {
        sender.send(message);
    }
}
```

### Composition Architecture

```text
       NotificationService
                |
                | has-a
                v
          MessageSender
                |
        +-------+-------+
        |               |
        v               v
     EmailSender     SmsSender
```

### Inheritance vs Composition

| Inheritance | Composition |
|---|---|
| Is-a relationship | Has-a relationship |
| Reuses parent behavior | Delegates behavior to contained objects |
| Can create tight coupling | Often provides looser coupling |
| Fixed at class hierarchy level | Can support runtime implementation selection |
| Example: Router extends Device | Example: DeviceService uses Repository |

### Why Prefer Composition Over Inheritance?

- Reduces tight coupling.
- Supports flexible implementations.
- Easier to test.
- Avoids deep inheritance hierarchies.
- Supports runtime behavior changes.

Inheritance is still appropriate when there is a genuine, stable is-a relationship.

---

# 10. Extensibility

## Definition

Extensibility is the ability to add new functionality or implementations without significantly changing existing code.

A well-designed system should support future requirements with minimal modification to stable components.

### Example

Initially, a telecom application supports only SNMP devices.

Later, the requirement is to support REST-based device integrations.

### Poor Design

```java
public class DeviceService {

    public void connect(String type) {

        if (type.equals("SNMP")) {
            // SNMP connection
        } else if (type.equals("REST")) {
            // REST connection
        }
    }
}
```

Every new protocol requires modification of existing logic.

### Extensible Design

```java
public interface DeviceConnector {

    void connect(String deviceId);
}
```

```java
@Component
public class SnmpConnector implements DeviceConnector {

    public void connect(String deviceId) {
        System.out.println("Connecting through SNMP");
    }
}
```

```java
@Component
public class RestConnector implements DeviceConnector {

    public void connect(String deviceId) {
        System.out.println("Connecting through REST");
    }
}
```

A registry can select the required implementation.

```java
@Service
public class DeviceConnectionService {

    private final Map<String, DeviceConnector> connectors;

    public DeviceConnectionService(
            Map<String, DeviceConnector> connectors) {

        this.connectors = connectors;
    }

    public void connect(String type, String deviceId) {

        DeviceConnector connector = connectors.get(type);

        if (connector == null) {
            throw new IllegalArgumentException(
                    "Unsupported protocol: " + type
            );
        }

        connector.connect(deviceId);
    }
}
```

In production, make the bean names or protocol identifiers explicit and stable rather than relying on class-name conventions.

### Extensibility Techniques

- Interfaces and abstractions.
- Strategy pattern.
- Factory pattern.
- Dependency injection.
- Composition.
- Plugin architecture.
- Event-driven design.
- Configuration-driven behavior.

---

# 11. Testability

## Definition

Testability is the ease with which software components can be tested independently and reliably.

Good LLD makes it possible to test business logic without requiring the entire application or infrastructure.

### Poor Testability

```java
public class DeviceService {

    private final DeviceRepository repository =
            new MySqlDeviceRepository();

    public void register(Device device) {
        repository.save(device);
    }
}
```

The service creates its own database dependency, making isolated testing difficult.

### Better Testability Through Dependency Injection

```java
public class DeviceService {

    private final DeviceRepository repository;

    public DeviceService(DeviceRepository repository) {
        this.repository = repository;
    }

    public void register(Device device) {
        repository.save(device);
    }
}
```

Now we can inject a mock repository.

### Mockito Example

```java
@ExtendWith(MockitoExtension.class)
class DeviceServiceTest {

    @Mock
    private DeviceRepository repository;

    @InjectMocks
    private DeviceService service;

    @Test
    void shouldRegisterDevice() {

        Device device = new Device();

        service.register(device);

        verify(repository).save(device);
    }
}
```

### Characteristics of Testable Design

- Small classes.
- Single responsibility.
- Dependency injection.
- Interface-based dependencies where useful.
- Minimal global mutable state.
- Deterministic behavior.
- Clear business rules.
- Minimal hidden side effects.
- Proper separation of business and infrastructure logic.

### Testability vs Maintainability

Testability improves maintainability because reliable tests help developers change existing code without introducing unexpected regressions.

---

# 12. Design Pattern Selection

Design patterns should be selected based on the actual problem, not because a pattern is popular.

### Pattern Selection Guide

| Problem | Suitable Pattern |
|---|---|
| Only one shared instance is needed | Singleton |
| Object creation depends on input | Factory |
| Multiple related objects must be created | Abstract Factory |
| Object has many optional construction parameters | Builder |
| Multiple interchangeable algorithms exist | Strategy |
| Multiple components need event notifications | Observer |
| Two interfaces are incompatible | Adapter |
| Need to add behavior without modifying the class | Decorator |
| Need to control access to an object | Proxy |
| Workflow has fixed steps with customizable implementations | Template Method |
| Request must pass through multiple handlers | Chain of Responsibility |
| Operation should be represented as an object | Command |
| Behavior depends on internal state | State |
| Need a simplified interface to complex subsystems | Facade |
| A dependency is failing repeatedly | Circuit Breaker |
| Need to isolate persistence logic | Repository |

### How to Select a Pattern in an LLD Interview

Ask these questions:

1. Is object creation complex?
2. Are multiple implementations expected?
3. Does a class have too many responsibilities?
4. Are components tightly coupled?
5. Does behavior depend on runtime conditions?
6. Do multiple components need notifications?
7. Is an external interface incompatible?
8. Is there a complex workflow?
9. Does the system need to handle dependency failures?
10. Does the design need to support future extensions?

### Important Principle

Do not force a pattern into every class.

A simple class with one responsibility may not need any design pattern.

---

# 13. State Management

## Definition

State management is the process of controlling and maintaining the current condition of an object or system.

An object's state determines which operations are valid and how it behaves.

### Example: Device Lifecycle

A device may have the following states:

- CREATED.
- ACTIVE.
- INACTIVE.
- FAILED.
- DECOMMISSIONED.

### State Diagram

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> ACTIVE: Activate
    ACTIVE --> INACTIVE: Deactivate
    INACTIVE --> ACTIVE: Reactivate
    ACTIVE --> FAILED: Failure detected
    FAILED --> ACTIVE: Recovery
    FAILED --> DECOMMISSIONED: Retire
    INACTIVE --> DECOMMISSIONED: Retire
    DECOMMISSIONED --> [*]
```

### Java Implementation Using Enum

```java
public enum DeviceStatus {

    CREATED,
    ACTIVE,
    INACTIVE,
    FAILED,
    DECOMMISSIONED
}
```

Entity:

```java
public class Device {

    private DeviceStatus status;

    public void activate() {

        if (status != DeviceStatus.CREATED
                && status != DeviceStatus.INACTIVE
                && status != DeviceStatus.FAILED) {

            throw new IllegalStateException(
                    "Cannot activate from current state"
            );
        }

        status = DeviceStatus.ACTIVE;
    }

    public void deactivate() {

        if (status != DeviceStatus.ACTIVE) {

            throw new IllegalStateException(
                    "Only active devices can be deactivated"
            );
        }

        status = DeviceStatus.INACTIVE;
    }

    public DeviceStatus getStatus() {
        return status;
    }
}
```

### State Management Considerations

**1. Valid Transitions**

Not every state should transition to every other state.

**2. State Persistence**

Important state changes may need to be saved in the database.

**3. Concurrent Updates**

Two requests may attempt to update the same object simultaneously.

**4. Idempotency**

Repeated requests should not produce unintended duplicate operations.

**5. Auditability**

Important state changes should be recorded with timestamps and actors.

**6. Recovery**

The system should define what happens after failures or partial processing.

### Optimistic Locking Example

```java
@Entity
public class Device {

    @Id
    private Long id;

    @Version
    private Long version;

    @Enumerated(EnumType.STRING)
    private DeviceStatus status;
}
```

If two transactions read the same version and both try to update it, the later conflicting update can fail with an optimistic locking exception.

This helps prevent lost updates.

---

# 14. Concurrency Considerations in LLD

## Definition

Concurrency is the execution of multiple tasks during overlapping periods.

In enterprise applications, multiple threads or requests may access the same objects and resources simultaneously.

LLD must account for thread safety, data consistency, synchronization, and race conditions.

### Real-World Example

Suppose a device has an available capacity of 10 connections.

Two requests arrive simultaneously:

- Request A reads capacity = 10.
- Request B reads capacity = 10.
- Request A reserves 7.
- Request B reserves 6.

Both requests may succeed if the implementation is not concurrency-safe.

Total reservation becomes 13, violating the capacity constraint.

### Race Condition

A race condition occurs when the correctness of a program depends on the timing or ordering of concurrent operations.

### Unsafe Java Example

```java
public class DeviceCapacity {

    private int available = 10;

    public void reserve(int count) {

        if (available >= count) {

            available -= count;
        }
    }
}
```

Multiple threads may read and update `available` concurrently.

### Synchronized Solution

```java
public class DeviceCapacity {

    private int available = 10;

    public synchronized void reserve(int count) {

        if (available >= count) {

            available -= count;
        } else {
            throw new IllegalStateException(
                    "Insufficient capacity"
            );
        }
    }
}
```

The synchronized method ensures that only one thread at a time executes this critical section on the same object instance.

However, synchronization within one JVM does not protect against concurrent updates from other application instances.

### AtomicInteger Example

For simple atomic numeric operations:

```java
public class Counter {

    private final AtomicInteger count =
            new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

Atomic operations use concurrency mechanisms such as compare-and-set (CAS).

### Database-Level Concurrency

In distributed applications, multiple application instances may update the same database row.

Java synchronization cannot protect across different JVMs.

Use appropriate database concurrency mechanisms.

**Optimistic locking:**

```java
@Entity
public class Account {

    @Id
    private Long id;

    @Version
    private Long version;

    private BigDecimal balance;
}
```

**Pessimistic locking:**

```java
public interface AccountRepository
        extends JpaRepository<Account, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findByIdForUpdate(Long id);
}
```

The database obtains a lock for the selected row according to its transaction and locking behavior.

### Common Concurrency Problems

| Problem | Meaning |
|---|---|
| Race Condition | Result depends on thread timing |
| Deadlock | Threads wait indefinitely for each other's locks |
| Starvation | A thread cannot get required resources |
| Livelock | Threads remain active but make no progress |
| Lost Update | One update overwrites another |
| Dirty Read | Transaction reads uncommitted data |
| Non-repeatable Read | Same row returns different committed values |
| Phantom Read | Repeated query returns a different set of rows |

### Concurrency Design Best Practices

- Prefer immutable objects where practical.
- Avoid shared mutable state.
- Use thread-safe collections where required.
- Keep critical sections small.
- Use database transactions correctly.
- Apply optimistic or pessimistic locking based on contention.
- Avoid holding locks while making external API calls.
- Use idempotency for repeated requests.
- Configure bounded thread pools.
- Monitor deadlocks, lock waits, and thread exhaustion.
- Understand whether the application runs on one JVM or multiple instances.

### Important Interview Point

`volatile` guarantees visibility and ordering for supported memory operations, but it does not make compound operations such as `count++` atomic.

---

# 15. Complete LLD Example: Telecom Device Management

Let's design a simplified Device Management System using the concepts covered above.

## 15.1 Functional Requirements

- Register a device.
- Retrieve device details.
- Update device status.
- Delete a device.
- Retrieve devices by status.
- Send notifications when a device fails.
- Maintain device history.

## 15.2 Non-Functional Requirements

- Extensible to multiple device protocols.
- Thread-safe status updates.
- Testable business logic.
- Database consistency.
- Clear separation of responsibilities.
- Easy integration with external systems.

## 15.3 Class Identification

| Class | Responsibility |
|---|---|
| Device | Device domain entity |
| DeviceHistory | Status history |
| DeviceController | REST API handling |
| DeviceService | Business logic |
| DeviceRepository | Persistence abstraction |
| DeviceConnector | Protocol abstraction |
| SnmpConnector | SNMP integration |
| RestConnector | REST integration |
| DeviceEventPublisher | Publishes device events |
| NotificationService | Notification coordination |
| NotificationStrategy | Notification abstraction |

## 15.4 Class Diagram

```mermaid
classDiagram
    class Device {
        -Long id
        -String name
        -String ipAddress
        -DeviceStatus status
        -Long version
        +activate()
        +deactivate()
        +markFailed()
    }

    class DeviceHistory {
        -Long id
        -String event
        -Instant createdAt
    }

    class DeviceController {
        +registerDevice()
        +getDevice()
        +updateStatus()
    }

    class DeviceService {
        +registerDevice()
        +getDevice()
        +updateStatus()
    }

    class DeviceRepository {
        <<interface>>
        +save()
        +findById()
        +findByStatus()
    }

    class DeviceConnector {
        <<interface>>
        +connect()
    }

    class SnmpConnector {
        +connect()
    }

    class RestConnector {
        +connect()
    }

    class NotificationStrategy {
        <<interface>>
        +send()
    }

    DeviceController --> DeviceService
    DeviceService --> DeviceRepository
    DeviceService --> DeviceConnector
    DeviceService --> NotificationStrategy
    Device "1" *-- "0..*" DeviceHistory
    DeviceConnector <|.. SnmpConnector
    DeviceConnector <|.. RestConnector
```

## 15.5 Sequence Diagram: Device Registration

```mermaid
sequenceDiagram
    actor User
    participant Controller
    participant Service
    participant Repository
    participant Database
    participant EventPublisher
    participant Kafka

    User->>Controller: POST /devices
    Controller->>Service: registerDevice(request)
    Service->>Service: Validate request
    Service->>Repository: save(device)
    Repository->>Database: INSERT device
    Database-->>Repository: Saved device
    Repository-->>Service: Device
    Service->>EventPublisher: publish(DeviceRegistered)
    EventPublisher->>Kafka: Send event
    Service-->>Controller: Device response
    Controller-->>User: 201 Created
```

**Production consideration:** If saving the device and publishing the Kafka event must be reliable, a simple database save followed by event publishing can lose events during a crash. Use the Transactional Outbox pattern to coordinate database changes and event delivery.

## 15.6 Sequence Diagram: Device Failure Notification

```mermaid
sequenceDiagram
    participant Monitor
    participant DeviceService
    participant Repository
    participant EventPublisher
    participant Kafka
    participant NotificationService

    Monitor->>DeviceService: markDeviceFailed(id)
    DeviceService->>Repository: Update device status
    Repository-->>DeviceService: Updated
    DeviceService->>EventPublisher: publish(DeviceFailed)
    EventPublisher->>Kafka: Publish event
    Kafka->>NotificationService: Consume event
    NotificationService->>NotificationService: Select notification strategy
    NotificationService-->>Kafka: Processing complete
```

The notification workflow is asynchronous. Its delivery guarantees depend on the Kafka producer, consumer, retry, and persistence configuration.

## 15.7 SOLID Mapping

| Principle | Implementation |
|---|---|
| SRP | Controller, service, and repository have separate responsibilities |
| OCP | New device connectors can be added through an interface |
| LSP | All connectors follow the same contract |
| ISP | DeviceConnector exposes only required connection operations |
| DIP | DeviceService depends on abstractions |

## 15.8 Design Pattern Mapping

| Pattern | Implementation |
|---|---|
| Strategy | Device protocol selection |
| Factory | Connector creation |
| Repository | Database access |
| Observer | Device failure events |
| Adapter | External NMS integration |
| Circuit Breaker | External device API protection |
| State | Device lifecycle |
| Builder | Complex device request construction |

---

# 16. How to Approach an LLD Interview

LLD interviews generally evaluate how you convert requirements into clean object-oriented code.

A good approach is to proceed step by step.

## Step 1: Clarify Requirements

Understand what the system should do.

For example, in a parking lot system:

- Can it support multiple floors?
- Can it support different vehicle types?
- How are parking slots assigned?
- How is payment calculated?
- Can reservations be made?

Do not start coding before understanding the important requirements.

## Step 2: Identify Core Entities

Identify the main domain objects.

Example:

```text
ParkingLot
ParkingFloor
ParkingSlot
Vehicle
Ticket
Payment
```

## Step 3: Define Relationships

Determine:

- Is-a relationships.
- Has-a relationships.
- Association.
- Composition.
- Aggregation.

## Step 4: Define Interfaces and Classes

Decide which behavior needs abstraction and which classes own the business rules.

## Step 5: Apply SOLID Principles

Avoid:

- God classes.
- Large conditional blocks.
- Tight coupling.
- Unnecessary inheritance.
- Unrelated responsibilities.

## Step 6: Select Design Patterns

Use patterns only where they solve a real problem.

Examples:

- Strategy for pricing.
- Factory for vehicle creation.
- State for ticket lifecycle.
- Repository for persistence.

## Step 7: Define API and Method Contracts

Example:

```java
public interface ParkingService {

    Ticket parkVehicle(Vehicle vehicle);

    void releaseVehicle(String ticketId);

    Optional<ParkingSlot> findAvailableSlot(
            VehicleType vehicleType
    );
}
```

## Step 8: Consider Edge Cases

Examples:

- Parking lot is full.
- Vehicle is already parked.
- Ticket does not exist.
- Payment fails.
- Two vehicles request the same slot simultaneously.

## Step 9: Address Concurrency

Decide how concurrent operations will be protected.

Consider:

- Locks.
- Atomic operations.
- Database transactions.
- Optimistic locking.
- Idempotency.

## Step 10: Explain Testing

Define how to test:

- Business logic.
- Edge cases.
- Concurrent requests.
- Failure scenarios.
- Database integration.

---

# 17. Popular LLD Interview Problems

These are common object-oriented design exercises for SDE-2 interviews.

| Problem | Important Concepts |
|---|---|
| Parking Lot | Object modeling, Strategy, Factory, concurrency |
| Elevator System | State, scheduling, concurrency |
| ATM System | State, Command, transaction handling |
| Library Management | Entity relationships, Repository |
| Splitwise | Object modeling, extensibility, business rules |
| BookMyShow | Seat locking, concurrency, state |
| Cab Booking | Strategy, matching, state transitions |
| Payment System | Strategy, Factory, idempotency |
| Notification System | Strategy, Observer, Factory |
| Rate Limiter | Algorithms, concurrency, distributed state |
| Food Ordering System | State, Strategy, composition |
| Logger | Singleton, Chain of Responsibility |
| Vending Machine | State, Strategy |
| File Storage System | Adapter, Factory, Repository |
| Chess Game | Object modeling, polymorphism, state |

## Recommended LLD Practice Order

1. Parking Lot.
2. Notification System.
3. Payment System.
4. Elevator System.
5. Vending Machine.
6. ATM.
7. Library Management.
8. Splitwise.
9. BookMyShow.
10. Rate Limiter.

---

# 18. Common SDE-2 Interview Questions

### Q1. What is Low-Level Design?

LLD describes the internal implementation of a software system, including classes, interfaces, methods, object relationships, and interactions.

### Q2. What is object modeling?

Object modeling identifies entities, attributes, behaviors, and relationships from business requirements.

### Q3. What is a class diagram?

A class diagram is a UML structural diagram that represents classes, attributes, methods, and relationships.

### Q4. What is a sequence diagram?

A sequence diagram shows how different objects interact over time through messages and method calls.

### Q5. What is UML?

UML is a standardized visual modeling language for describing software structure and behavior.

### Q6. What is the difference between HLD and LLD?

HLD focuses on overall system architecture, while LLD focuses on implementation-level design, such as classes, interfaces, and interactions.

### Q7. Explain SOLID principles.

SOLID consists of Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion.

### Q8. What is the difference between abstraction and encapsulation?

Abstraction hides implementation complexity, while encapsulation protects internal state and controls access to it.

### Q9. Why prefer composition over inheritance?

Composition reduces tight coupling and allows behavior to be changed by replacing contained objects. Inheritance is useful when a genuine is-a relationship exists.

### Q10. What is extensibility?

Extensibility is the ability to introduce new functionality without significantly modifying existing stable components.

### Q11. How do you improve testability?

Use dependency injection, small classes, interfaces where useful, deterministic business logic, and separation between business and infrastructure concerns.

### Q12. How do you select a design pattern?

First identify the problem, then select the simplest pattern that addresses it without introducing unnecessary complexity.

### Q13. How do you manage object state?

Define valid states and transitions, validate state changes, persist important transitions, and use appropriate concurrency controls.

### Q14. What is a race condition?

A race condition occurs when multiple concurrent operations access shared state and the result depends on their execution timing.

### Q15. Does synchronized work across multiple application instances?

No. Java synchronization protects threads sharing the same object monitor within a JVM. Distributed applications need database-level or distributed coordination mechanisms where required.

### Q16. What is optimistic locking?

Optimistic locking detects conflicting updates using a version field rather than locking the record throughout the transaction.

### Q17. What is pessimistic locking?

Pessimistic locking acquires a database lock to prevent conflicting operations while the transaction holds the lock.

### Q18. What is the difference between association and composition?

Association is a general relationship between objects. Composition represents stronger ownership, where the part's lifecycle is generally controlled by the whole.

### Q19. What makes a class difficult to maintain?

Too many responsibilities, tight coupling, large methods, global mutable state, complex conditional logic, and poor separation of concerns.

### Q20. How do you design a thread-safe service?

Avoid shared mutable state, use immutable objects where possible, protect critical sections, apply database concurrency controls, and understand the application's deployment model.

---

# 19. Quick Revision Cheat Sheet

| Topic | Key Concept |
|---|---|
| LLD | Implementation-level design |
| Object Modeling | Entities, attributes, behavior |
| Class Diagram | Static structure |
| Sequence Diagram | Object interactions over time |
| UML | Software modeling language |
| SOLID | Five object-oriented principles |
| Interface Design | Define stable contracts |
| Abstraction | Hide implementation details |
| Composition | Build objects using other objects |
| Extensibility | Support future functionality |
| Testability | Enable isolated, reliable testing |
| Pattern Selection | Match pattern to problem |
| State Management | Control valid states and transitions |
| Concurrency | Handle simultaneous operations |

### Important Relationships

```text
                 LLD
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Modeling    SOLID      UML
       |          |          |
       v          v          v
    Classes   Loose       Class Diagram
    Objects   Coupling    Sequence Diagram
    Methods      |        State Diagram
       |         |
       +----+----+
            |
            v
       Design Patterns
            |
       +----+-----+
       |          |
       v          v
  Extensibility  Testability
       |
       v
   Maintainability

       Concurrency
            |
       +----+-----+
       |          |
       v          v
   Thread Safety  Data Consistency
```

---

# 20. SDE-2 Preparation Checklist

- [ ] Explain HLD vs LLD with a real application.
- [ ] Identify objects from functional requirements.
- [ ] Model entities, attributes, methods, and relationships.
- [ ] Draw class diagrams with multiplicity.
- [ ] Draw sequence diagrams for API workflows.
- [ ] Understand structural and behavioral UML diagrams.
- [ ] Explain and implement all five SOLID principles.
- [ ] Design focused interfaces.
- [ ] Explain abstraction vs encapsulation.
- [ ] Explain inheritance vs composition.
- [ ] Design extensible Java applications.
- [ ] Write unit-testable service classes.
- [ ] Select suitable design patterns.
- [ ] Model object lifecycle and state transitions.
- [ ] Handle race conditions and shared mutable state.
- [ ] Explain synchronized, volatile, and AtomicInteger.
- [ ] Explain optimistic vs pessimistic locking.
- [ ] Understand distributed concurrency limitations.
- [ ] Complete at least five LLD problems independently.
- [ ] Explain design trade-offs rather than just presenting code.

## Final Interview Strategy

When an interviewer gives an LLD problem, follow this sequence:

1. Clarify functional and non-functional requirements.
2. Identify core entities and responsibilities.
3. Define attributes and behaviors.
4. Establish relationships between objects.
5. Draw a class diagram.
6. Define interfaces and method contracts.
7. Apply SOLID principles.
8. Select design patterns where useful.
9. Draw sequence diagrams for important workflows.
10. Handle exceptions, edge cases, and state transitions.
11. Address concurrency and data consistency.
12. Explain how you would test the design.

**Key principle:** Good LLD is not about creating the maximum number of classes or applying every design pattern. It is about designing simple, cohesive, loosely coupled, extensible, and testable components that correctly handle real-world requirements.




# 14.7 High-Level Design (HLD) Case Studies

## 1. Introduction to HLD Case Studies

High-Level Design (HLD) explains how to design a complete software system by identifying its major components, infrastructure, databases, communication mechanisms, and interactions.

For SDE-2 interviews, knowing individual technologies is not enough. You should be able to combine them into a scalable, reliable, secure, and maintainable architecture.

### What interviewers evaluate

| Area | What Interviewers Expect |
|---|---|
| Requirements | Can you identify functional and non-functional requirements? |
| Capacity estimation | Can you estimate users, traffic, storage, and bandwidth? |
| Architecture | Can you identify appropriate services and components? |
| Database design | Can you select SQL, NoSQL, or both? |
| Scalability | Can you scale services and databases? |
| Reliability | Can you handle failures and recovery? |
| Communication | Can you choose REST, Kafka, WebSockets, or gRPC? |
| Consistency | Can you identify where strong or eventual consistency is required? |
| Security | Can you protect data and APIs? |
| Trade-offs | Can you explain why you selected one solution over another? |

## 2. Standard HLD Interview Approach

Follow this structure for almost every HLD problem.

### Step 1: Clarify Functional Requirements

Understand what the system should do.

Example: For a URL shortener:

- Generate short URLs.
- Redirect users to original URLs.
- Support custom aliases.
- Track click analytics.
- Support URL expiration.

### Step 2: Identify Non-Functional Requirements

Determine system quality requirements.

- Scalability.
- Availability.
- Reliability.
- Low latency.
- Security.
- Consistency.
- Maintainability.
- Cost efficiency.

### Step 3: Estimate Capacity

Estimate:

- Daily active users.
- Requests per second.
- Read/write ratio.
- Storage requirements.
- Network bandwidth.
- Peak traffic.

Example:

If 10 million users generate an average of 5 requests per day:

\[
DailyRequests = 10M \times 5 = 50M
\]

Average QPS:

\[
QPS = \frac{50M}{86400} \approx 579
\]

If peak traffic is 5 times average traffic:

\[
PeakQPS \approx 2895
\]

These are estimates, not exact infrastructure requirements.

### Step 4: Define APIs

Identify the important APIs and their responsibilities.

Example:

```http
POST /api/short-urls
GET /{shortCode}
GET /api/short-urls/{id}/analytics
```

### Step 5: Design Data Models

Identify entities, relationships, indexes, and access patterns.

### Step 6: Draw High-Level Architecture

Identify:

- Clients.
- Load balancers.
- API gateways.
- Application services.
- Databases.
- Caches.
- Message brokers.
- External integrations.

### Step 7: Explain Scaling

Discuss:

- Horizontal scaling.
- Caching.
- Replication.
- Partitioning.
- Sharding.
- Asynchronous processing.
- CDN.

### Step 8: Explain Reliability

Discuss:

- Redundancy.
- Timeouts.
- Retries.
- Circuit breakers.
- Failover.
- Disaster recovery.
- Monitoring.

### Step 9: Discuss Trade-offs

Explain why you selected a particular database, communication mechanism, or architecture.

---

# 3. URL Shortener

<text color="secondary" weight="medium" size="sm">Example: bit.ly-style service</text>

<AsyncImage query="URL shortener architecture original URL short URL redirect system diagram illustration" aspectRatio="16:9" width="100%" />

## 3.1 Problem Statement

Design a system that converts long URLs into short URLs.

Example:

```text
Original:
https://example.com/products/electronics/mobile/iphone

Short:
https://short.ly/aB12xY
```

When a user opens the short URL, the system redirects them to the original URL.

## 3.2 Functional Requirements

- Generate short URLs.
- Redirect short URLs.
- Support custom aliases.
- Support URL expiration.
- Track clicks.
- Provide basic analytics.

## 3.3 Non-Functional Requirements

- Low redirect latency.
- High availability.
- High read scalability.
- Durable URL mappings.
- Protection against malicious URLs.
- Analytics should not slow down redirects.

## 3.4 Capacity Estimation

Assume:

- 10 million new URLs per day.
- 100 million redirects per day.
- Average mapping size: 500 bytes.

Write QPS:

\[
\frac{10M}{86400} \approx 116
\]

Read QPS:

\[
\frac{100M}{86400} \approx 1157
\]

The system is read-heavy.

Storage per year:

\[
10M \times 365 \times 500
\]

Approximately 1.825 TB per year before indexes, replication, and overhead.

## 3.5 High-Level Architecture

```text
                  Client
                    |
                    v
              Load Balancer
                    |
                    v
                API Gateway
                    |
          +---------+----------+
          |                    |
          v                    v
    URL Creation Service   Redirect Service
          |                    |
          v                    v
      ID Generator          Redis Cache
          |                    |
          v                    v
       Database <--------- URL Lookup
          |
          v
      URL Mapping

Redirect Service
       |
       +------> Kafka
                    |
                    v
              Analytics Service
                    |
                    v
             Analytics Database
```

## 3.6 API Design

Create short URL:

```http
POST /api/short-urls
Content-Type: application/json
```

Request:

```json
{
  "originalUrl": "https://example.com/products",
  "customAlias": "products",
  "expirationDays": 30
}
```

Response:

```json
{
  "shortUrl": "https://short.ly/products",
  "expiresAt": "2027-01-12T10:00:00Z"
}
```

Redirect:

```http
GET /products
```

Response:

```http
HTTP/1.1 302 Found
Location: https://example.com/products
```

Use 301 for permanent redirects only when the mapping is genuinely permanent and the caching implications are acceptable. A 302 or 307 is often more suitable for editable or trackable mappings.

## 3.7 Database Design

URL Mapping:

| Column | Type |
|---|---|
| id | BIGINT |
| short_code | VARCHAR |
| original_url | TEXT |
| created_at | TIMESTAMP |
| expires_at | TIMESTAMP |
| user_id | BIGINT |
| status | VARCHAR |

Important indexes:

```sql
CREATE UNIQUE INDEX idx_short_code
ON url_mapping(short_code);
```

The short code must be unique.

## 3.8 Short Code Generation

Possible approaches:

**Approach 1: Auto-increment ID + Base62**

Base62 uses:

- A-Z.
- a-z.
- 0-9.

A numeric ID is converted to a compact Base62 representation.

Example:

```text
ID: 125000
Base62: w7E
```

Advantages:

- Compact.
- Fast.
- Simple.

Disadvantages:

- Predictable IDs.
- Central ID allocation or distributed ID generation is needed.

**Approach 2: Random code**

Generate a random string and verify uniqueness.

Advantages:

- Less predictable.
- Can generate IDs independently.

Disadvantages:

- Collision handling is required.

## 3.9 Caching Strategy

Use Redis:

```text
Key: url:aB12xY
Value: https://example.com/products
```

Flow:

1. Request arrives.
2. Check Redis.
3. If found, redirect.
4. If not found, query database.
5. Populate Redis.
6. Redirect.

This is the cache-aside pattern.

## 3.10 Analytics

Do not synchronously write analytics for every redirect.

Instead:

```text
Redirect Service
       |
       v
      Kafka
       |
       v
 Analytics Consumer
       |
       v
 Analytics Database
```

Capture:

- Short code.
- Timestamp.
- Country or region, where legally permitted.
- Referrer.
- Device category.
- Browser category.

## 3.11 Scaling and Reliability

- Use horizontal scaling for redirect services.
- Cache popular URLs.
- Partition the URL table by short code or another suitable key.
- Replicate database data.
- Use Redis replication and failover.
- Apply rate limiting to URL creation.
- Validate URLs to reduce phishing and abuse.
- Make analytics asynchronous.

**Key interview trade-off:** The redirect path should prioritize low latency. Analytics can be eventually consistent because it does not need to block the redirect.

---

# 4. WhatsApp / Chat Application

<text color="secondary" weight="medium" size="sm">Example: real-time messaging platform</text>

<AsyncImage query="real time messaging application architecture WebSocket Kafka chat server diagram" aspectRatio="16:9" width="100%" />

## 4.1 Problem Statement

Design a messaging system where users can communicate in real time.

## 4.2 Functional Requirements

- One-to-one messaging.
- Group messaging.
- Online/offline status.
- Message delivery status.
- Read receipts.
- Message history.
- Media sharing.
- Push notifications.

## 4.3 Non-Functional Requirements

- Low message delivery latency.
- High availability.
- Durable messages.
- Horizontal scalability.
- Message ordering within a conversation.
- Secure communication.

## 4.4 High-Level Architecture

```text
           Mobile / Web Clients
                    |
                    v
               Load Balancer
                    |
                    v
             WebSocket Gateway
                    |
          +---------+----------+
          |                    |
          v                    v
    Connection Manager     Auth Service
          |
          v
       Chat Service
          |
          v
       Kafka Cluster
          |
     +----+----------+
     |               |
     v               v
Message Service  Notification Service
     |               |
     v               v
 Message DB       Push Provider
     |
     v
 Message History

 Redis:
 - Online presence
 - Connection metadata
 - Recent conversation metadata
```

## 4.5 Why WebSocket?

REST is generally request-response based.

WebSocket provides a persistent, bidirectional communication channel.

Example:

```text
Client A <------ WebSocket ------> Chat Server
                                      |
                                      |
Client B <------ WebSocket ------------+
```

The server can push new messages without requiring the client to poll repeatedly.

## 4.6 Message Flow

Suppose User A sends a message to User B.

1. User A sends a message through WebSocket.
2. Gateway authenticates the user.
3. Chat Service validates the message.
4. Message is persisted.
5. Message event is published.
6. If User B is online, deliver through the appropriate WebSocket connection.
7. If User B is offline, trigger push notification.
8. Update delivery and read status.

```mermaid
sequenceDiagram
    participant A as User A
    participant G as WebSocket Gateway
    participant C as Chat Service
    participant DB as Message DB
    participant K as Kafka
    participant B as User B

    A->>G: Send message
    G->>C: Forward message
    C->>DB: Persist message
    DB-->>C: Saved
    C->>K: Publish MessageSent
    K-->>G: Delivery event
    G->>B: Deliver message
    B-->>G: Delivery acknowledgement
    G->>C: Update delivery status
```

## 4.7 Database Design

Conversation:

| Column | Type |
|---|---|
| conversation_id | UUID |
| type | VARCHAR |
| created_at | TIMESTAMP |

Message:

| Column | Type |
|---|---|
| message_id | UUID |
| conversation_id | UUID |
| sender_id | BIGINT |
| message_content | TEXT / BLOB reference |
| created_at | TIMESTAMP |
| status | VARCHAR |

Indexes:

```sql
CREATE INDEX idx_conversation_time
ON messages(conversation_id, created_at);
```

For large-scale chat, a distributed NoSQL database may be appropriate for message storage, depending on access patterns and consistency requirements.

## 4.8 Message Ordering

Messages in one conversation should have a defined ordering mechanism.

Possible approaches:

- Server-assigned sequence number.
- Conversation-specific partition key in Kafka.
- Monotonic message sequence.
- Timestamp plus tie-breaker.

Kafka ordering is guaranteed within a partition, not across all partitions.

Use `conversation_id` as the Kafka key when conversation-level ordering is required.

## 4.9 Online Presence

Redis can maintain temporary presence information:

```text
Key: user:101:presence
Value: ONLINE
TTL: 60 seconds
```

Clients periodically send heartbeats.

If the heartbeat expires, the user can be considered offline, subject to connection-state reconciliation.

## 4.10 Delivery Guarantees

A messaging system should consider:

- Message persistence before acknowledgement.
- Duplicate delivery.
- Idempotent processing.
- Retry handling.
- Offline delivery.
- Read receipts.

A practical approach is at-least-once delivery with idempotent consumers and unique message IDs.

## 4.11 Media Sharing

Do not store large media files directly in the main message database.

Use:

```text
Client
  |
  v
Media Service
  |
  v
Object Storage (S3)
  |
  v
CDN
```

Store the media reference in the message record.

## 4.12 Scaling

- Horizontally scale WebSocket gateways.
- Maintain connection ownership or routing metadata.
- Use Kafka for asynchronous message processing.
- Partition messages by conversation ID.
- Store media in object storage.
- Use CDN for media delivery.
- Replicate message storage.
- Apply backpressure to slow consumers.

**Key interview trade-off:** WebSocket provides real-time communication, Kafka supports asynchronous distribution, and persistent storage ensures message durability. These solve different problems.

---

# 5. E-Commerce Platform

<text color="secondary" weight="medium" size="sm">Example: Amazon-style platform</text>

<AsyncImage query="ecommerce microservices architecture product catalog order inventory payment shipping diagram" aspectRatio="16:9" width="100%" />

## 5.1 Functional Requirements

- User registration and authentication.
- Product browsing.
- Product search.
- Shopping cart.
- Inventory management.
- Order placement.
- Payment processing.
- Order tracking.
- Returns and refunds.
- Product reviews.

## 5.2 Non-Functional Requirements

- High availability.
- Scalability during sales.
- Secure payment processing.
- Inventory consistency.
- Low product-search latency.
- Reliable order processing.
- Fault isolation.

## 5.3 High-Level Architecture

```text
                 Web / Mobile
                      |
                      v
                 API Gateway
                      |
       +--------------+----------------+
       |              |                |
       v              v                v
   User Service   Product Service   Search Service
                      |                |
                      v                v
                 Product DB        Search Engine

       +--------------+----------------+
       |              |                |
       v              v                v
   Cart Service  Inventory Service  Order Service
       |              |                |
       v              v                v
    Redis/DB       Inventory DB      Order DB
                                      |
                                      v
                                 Payment Service
                                      |
                                      v
                                External Gateway

                         Kafka
                           |
             +-------------+--------------+
             |             |              |
             v             v              v
       Notification    Shipping       Analytics
         Service       Service         Service
```

## 5.4 Core Services

| Service | Responsibility |
|---|---|
| User Service | User accounts and profiles |
| Product Service | Product catalog |
| Search Service | Product search |
| Cart Service | Shopping cart |
| Inventory Service | Stock availability |
| Order Service | Order lifecycle |
| Payment Service | Payment integration |
| Shipping Service | Delivery and tracking |
| Notification Service | Email, SMS, push |
| Review Service | Product ratings and reviews |

## 5.5 API Design

```http
GET /api/products
GET /api/products/{id}
POST /api/cart/items
GET /api/cart
POST /api/orders
GET /api/orders/{id}
POST /api/payments
```

## 5.6 Database Selection

| Service | Possible Storage |
|---|---|
| User | PostgreSQL / MySQL |
| Product | PostgreSQL / MySQL |
| Search | Elasticsearch / OpenSearch |
| Cart | Redis or SQL/NoSQL |
| Inventory | Relational database |
| Order | Relational database |
| Payment | Relational database |
| Analytics | Data warehouse |

Database selection depends on query patterns, consistency, volume, and operational requirements.

## 5.7 Order Placement Flow

```mermaid
sequenceDiagram
    actor User
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant Kafka
    participant Shipping

    User->>Order: Place order
    Order->>Inventory: Reserve inventory
    Inventory-->>Order: Reservation successful
    Order->>Payment: Initiate payment
    Payment-->>Order: Payment successful
    Order->>Order: Confirm order
    Order->>Kafka: Publish OrderConfirmed
    Kafka->>Shipping: Process shipment
    Shipping-->>Kafka: Shipment event
```

## 5.8 Inventory Consistency

Inventory is a critical business resource.

Suppose only one product remains, and two customers place orders simultaneously.

Both must not successfully purchase the same unit.

Possible solutions:

- Atomic database updates.
- Row-level locking.
- Optimistic locking.
- Inventory reservation.
- Idempotency keys.

Example SQL:

```sql
UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = 101
AND available_quantity >= 1;
```

Check the affected row count. A zero-row update indicates that stock was unavailable or the condition was not satisfied.

## 5.9 Saga Pattern

Order placement involves multiple services and databases.

A single traditional database transaction cannot normally cover all independent services.

Use Saga orchestration or choreography.

Example:

```text
Create Order
    |
    v
Reserve Inventory
    |
    v
Process Payment
    |
    v
Confirm Order
    |
    v
Arrange Shipping
```

If payment fails:

```text
Payment Failed
      |
      v
Release Inventory
      |
      v
Cancel Order
```

Each completed step has an appropriate compensating action.

## 5.10 Scaling

- Cache product details.
- Use search indexes for catalog search.
- Use CDN for product images.
- Horizontally scale stateless services.
- Partition order and event data.
- Use Kafka for asynchronous workflows.
- Apply rate limits to checkout APIs.
- Separate read-heavy workloads from transactional writes.

**Key interview trade-off:** Product browsing can tolerate cached or slightly stale data. Inventory reservation and payment state require much stronger correctness guarantees.

---

# 6. Food Delivery System

<text color="secondary" weight="medium" size="sm">Example: Swiggy / Zomato-style platform</text>

<AsyncImage query="food delivery system architecture customer restaurant delivery partner live tracking diagram" aspectRatio="16:9" width="100%" />

## 6.1 Functional Requirements

- Customer registration.
- Restaurant discovery.
- Menu browsing.
- Order placement.
- Payment.
- Restaurant order acceptance.
- Delivery partner assignment.
- Live order tracking.
- Delivery completion.
- Ratings and feedback.

## 6.2 Non-Functional Requirements

- Low order-placement latency.
- Real-time location updates.
- High availability.
- Accurate order state.
- Scalable restaurant discovery.
- Reliable payment processing.

## 6.3 High-Level Architecture

```text
             Customer Application
                      |
                      v
                 API Gateway
                      |
        +-------------+--------------+
        |             |              |
        v             v              v
   User Service  Restaurant Service  Search Service
                      |
                      v
                  Menu DB

        +-------------+--------------+
        |             |              |
        v             v              v
   Order Service  Payment Service  Delivery Service
        |             |              |
        v             v              v
     Order DB     Payment DB     Location Service
                                      |
                                      v
                                    Redis

                    Kafka
                      |
        +-------------+-------------+
        |             |             |
        v             v             v
 Notification    Assignment     Analytics
 Service          Service
```

## 6.4 Order Workflow

```text
Customer places order
        |
        v
Order created
        |
        v
Payment initiated
        |
        v
Restaurant accepts order
        |
        v
Delivery partner assigned
        |
        v
Food prepared
        |
        v
Picked up
        |
        v
Delivered
```

## 6.5 Delivery Partner Matching

The system must identify suitable delivery partners.

Factors:

- Distance.
- Availability.
- Current workload.
- Estimated arrival time.
- Vehicle type.
- Partner acceptance rate.

A geospatial index can identify nearby delivery partners.

Possible technologies:

- Redis GEO.
- PostGIS.
- Geospatial search engines.

## 6.6 Live Location Tracking

Delivery partner app periodically sends GPS coordinates.

```text
Delivery Partner App
        |
        v
 Location Service
        |
        v
      Redis
        |
        v
 WebSocket Gateway
        |
        v
 Customer App
```

Location data can be updated frequently in Redis, while selected historical or business events are persisted asynchronously.

## 6.7 Database Design

Important entities:

- Customer.
- Restaurant.
- MenuItem.
- Order.
- OrderItem.
- DeliveryPartner.
- Payment.
- LocationUpdate.

Order state:

```text
CREATED
  |
  v
CONFIRMED
  |
  v
PREPARING
  |
  v
READY_FOR_PICKUP
  |
  v
PICKED_UP
  |
  v
DELIVERED
```

Cancellation and failure transitions must also be defined.

## 6.8 Scaling and Reliability

- Use geospatial indexing for partner discovery.
- Cache restaurant and menu data.
- Use Kafka for order events.
- Use WebSocket for live tracking.
- Use Redis for current partner locations.
- Use idempotency for order and payment APIs.
- Use Saga for distributed workflows.
- Define fallback assignment strategies.

**Key interview trade-off:** Real-time location data can be eventually consistent. Order payment and reservation state need stronger consistency.

---

# 7. Banking Transaction Platform

<text color="secondary" weight="medium" size="sm">Example: Core banking / account transfer system</text>

<AsyncImage query="banking transaction system architecture account ledger transaction processing diagram" aspectRatio="16:9" width="100%" />

## 7.1 Problem Statement

Design a banking platform that supports secure financial transactions between accounts.

## 7.2 Functional Requirements

- Account creation.
- Balance enquiry.
- Money transfer.
- Deposit and withdrawal.
- Transaction history.
- Beneficiary management.
- Fraud detection.
- Audit logging.

## 7.3 Non-Functional Requirements

- Strong financial correctness.
- High durability.
- Strong consistency for account balances.
- Security.
- Auditability.
- High availability.
- Regulatory compliance.

## 7.4 High-Level Architecture

```text
                 Banking Clients
                       |
                       v
                  API Gateway
                       |
                       v
                  Auth Service
                       |
                       v
                Transaction Service
                       |
             +---------+----------+
             |                    |
             v                    v
        Account Service      Fraud Service
             |
             v
         Ledger Service
             |
             v
       Relational Database
             |
             v
        Transaction Outbox
             |
             v
            Kafka
             |
       +-----+--------+
       |              |
       v              v
  Notification   Audit / Analytics
     Service         Service
```

## 7.5 Double-Entry Ledger

A robust banking platform should maintain a ledger of financial movements.

For every transfer:

- Debit one account.
- Credit another account.
- Ensure the transaction balances.

Example: Transfer ₹1,000 from Account A to Account B.

| Account | Debit | Credit |
|---|---:|---:|
| Account A | ₹1,000 | ₹0 |
| Account B | ₹0 | ₹1,000 |
| Total | ₹1,000 | ₹1,000 |

The total debit and credit must balance for the transaction.

## 7.6 Database Design

Account:

| Column | Type |
|---|---|
| account_id | BIGINT |
| customer_id | BIGINT |
| balance | DECIMAL |
| status | VARCHAR |
| version | BIGINT |

Ledger Entry:

| Column | Type |
|---|---|
| entry_id | UUID |
| transaction_id | UUID |
| account_id | BIGINT |
| entry_type | VARCHAR |
| amount | DECIMAL |
| created_at | TIMESTAMP |

Use exact decimal types for monetary values, not floating-point types.

## 7.7 Transfer Workflow

```mermaid
sequenceDiagram
    actor User
    participant API as API Gateway
    participant T as Transaction Service
    participant A as Account/Ledger Service
    participant DB as Database
    participant K as Kafka

    User->>API: Transfer ₹1000
    API->>T: Transfer request
    T->>T: Validate idempotency key
    T->>A: Execute transfer
    A->>DB: Begin transaction
    A->>DB: Validate balances
    A->>DB: Insert debit entry
    A->>DB: Insert credit entry
    A->>DB: Update account balances
    A->>DB: Commit transaction
    DB-->>A: Success
    A-->>T: Transfer successful
    T->>K: Publish transfer event
    T-->>API: Success response
    API-->>User: Transaction confirmed
```

The account and ledger changes should be protected by a database transaction or an equivalent carefully designed consistency mechanism.

## 7.8 Important Design Considerations

**Idempotency**

A client may retry a request after a timeout.

Use an idempotency key so the same logical transfer is not executed twice.

**Concurrent transfers**

Two withdrawals may happen simultaneously.

Use database locking or optimistic concurrency control to prevent overspending.

**Audit logging**

Maintain immutable or tamper-evident audit records for important financial operations.

**Outbox pattern**

Publish events reliably after database transactions.

**Reconciliation**

Periodically compare internal transaction records with external banking or payment systems.

**Fraud detection**

Evaluate suspicious patterns before authorizing transactions.

## 7.9 Scaling

- Partition ledger data based on account or transaction access patterns.
- Use read replicas for suitable enquiry workloads.
- Keep critical transaction writes strongly consistent.
- Use asynchronous processing for notifications and analytics.
- Apply strict authorization and audit controls.
- Maintain backups and tested disaster recovery.

**Key interview trade-off:** Financial correctness and durability are more important than maximizing write throughput at the cost of consistency.

---

# 8. Payment Gateway

<text color="secondary" weight="medium" size="sm">Example: Razorpay / Stripe-style platform</text>

<AsyncImage query="payment gateway architecture merchant payment orchestration banks acquiring bank payment processor diagram" aspectRatio="16:9" width="100%" />

## 8.1 Functional Requirements

- Merchant onboarding.
- Payment initiation.
- Payment authorization.
- Payment capture.
- Refunds.
- Webhooks.
- Transaction status enquiry.
- Settlement.
- Reconciliation.
- Fraud checks.

## 8.2 Non-Functional Requirements

- High security.
- High availability.
- Strong payment-state correctness.
- Idempotent processing.
- Auditability.
- Low payment latency.
- Regulatory compliance.

## 8.3 High-Level Architecture

```text
             Merchant Application
                      |
                      v
                 API Gateway
                      |
                      v
               Payment Service
                      |
        +-------------+--------------+
        |             |              |
        v             v              v
   Risk Service  Payment Router  Idempotency
                       |
              +--------+--------+
              |                 |
              v                 v
         Bank / Acquirer    Payment Provider
              |                 |
              +--------+--------+
                       |
                       v
                Payment Database
                       |
                       v
                     Kafka
                       |
        +--------------+-------------+
        |              |             |
        v              v             v
    Webhook        Settlement     Reconciliation
    Service         Service         Service
```

## 8.4 Payment API

```http
POST /api/payments
Idempotency-Key: payment-order-123
```

Request:

```json
{
  "merchantId": "M101",
  "orderId": "O501",
  "amount": 2500,
  "currency": "INR",
  "paymentMethod": "CARD"
}
```

Response:

```json
{
  "paymentId": "P1001",
  "status": "PENDING"
}
```

## 8.5 Payment Lifecycle

```text
CREATED
   |
   v
PENDING
   |
   +-------> AUTHORIZED
   |              |
   |              v
   |           CAPTURED
   |
   +-------> FAILED

CAPTURED
   |
   v
REFUND_PENDING
   |
   v
REFUNDED
```

The actual state machine may contain additional states such as partially captured, partially refunded, reversed, and disputed.

## 8.6 Idempotency

Suppose the merchant sends the same payment request three times because of network timeouts.

Without idempotency:

```text
Request 1 -> Payment created
Request 2 -> Payment created again
Request 3 -> Payment created again
```

With idempotency:

```text
Request 1 -> Payment created
Request 2 -> Return existing payment
Request 3 -> Return existing payment
```

Store:

- Idempotency key.
- Merchant ID.
- Request fingerprint.
- Payment ID.
- Processing status.
- Response.

A reused key with a different request payload should be rejected.

## 8.7 Webhook Architecture

External payment providers may send callbacks.

```text
Payment Provider
       |
       v
Webhook Endpoint
       |
       v
Signature Verification
       |
       v
Idempotency Validation
       |
       v
Payment State Update
       |
       v
Kafka Event
       |
       v
Merchant Notification
```

Webhook consumers must handle duplicate and out-of-order events safely.

## 8.8 Security

- TLS.
- Strong authentication.
- Merchant authorization.
- Signed webhooks.
- Secret management.
- Encryption.
- Audit logging.
- PCI DSS-aligned card data handling.
- Tokenization.
- Strict access control.

Never store sensitive card authentication data such as CVV after authorization.

## 8.9 Scaling and Reliability

- Horizontally scale payment APIs.
- Use idempotency for all retryable payment operations.
- Implement provider-specific circuit breakers.
- Use retries only where safe.
- Reconcile uncertain payment states.
- Use durable event publishing.
- Monitor authorization and failure rates.
- Separate payment processing from analytics.

**Key interview trade-off:** A timeout does not necessarily mean a payment failed. The gateway must reconcile the actual provider status before blindly initiating another payment.

---

# 9. Notification Service

<text color="secondary" weight="medium" size="sm">Email, SMS, push, and in-app notifications</text>

<AsyncImage query="notification service architecture Kafka email SMS push notification provider diagram" aspectRatio="16:9" width="100%" />

## 9.1 Functional Requirements

- Send email.
- Send SMS.
- Send push notifications.
- Send in-app notifications.
- Support templates.
- Support user preferences.
- Retry failed notifications.
- Track delivery status.

## 9.2 Non-Functional Requirements

- High throughput.
- Reliable delivery.
- Horizontal scalability.
- Provider failover.
- Low latency for critical notifications.
- Cost optimization.

## 9.3 High-Level Architecture

```text
          Business Services
        /       |        \
       v        v         v
    Orders   Payments   Devices
       \        |         /
        +-------+--------+
                |
                v
              Kafka
                |
                v
        Notification Service
                |
        +-------+--------+
        |       |        |
        v       v        v
      Email    SMS      Push
     Worker   Worker   Worker
        |       |        |
        v       v        v
    Provider  Provider  Provider

                |
                v
       Notification Database
```

## 9.4 Notification Event

Example:

```json
{
  "eventId": "EVT101",
  "userId": "U101",
  "type": "ORDER_CONFIRMED",
  "channel": "EMAIL",
  "templateId": "ORDER_CONFIRMATION",
  "payload": {
    "orderId": "O101"
  }
}
```

## 9.5 Processing Flow

1. Business service publishes an event.
2. Notification Service consumes it.
3. User preferences are checked.
4. Template is selected.
5. Message is generated.
6. Provider is called.
7. Delivery status is updated.
8. Failed requests are retried according to policy.
9. Permanently failing events go to a DLQ for investigation or controlled replay.

## 9.6 Retry Strategy

Example exponential backoff:

\[
Delay = \min(MaxDelay,\ BaseDelay \times 2^{attempt})
\]

Add jitter to avoid synchronized retry spikes.

Retries should be bounded and should distinguish transient errors from permanent errors.

## 9.7 Database Design

Notification:

| Column | Type |
|---|---|
| id | UUID |
| user_id | BIGINT |
| event_id | VARCHAR |
| channel | VARCHAR |
| status | VARCHAR |
| retry_count | INT |
| created_at | TIMESTAMP |

Use a unique constraint on an appropriate event/channel/destination key to prevent duplicate logical notifications where required.

## 9.8 Scaling

- Separate workers by channel.
- Use Kafka partitions.
- Apply provider-specific rate limits.
- Use multiple providers where justified.
- Batch notifications where supported.
- Use DLQ for poison messages.
- Prioritize critical notifications.

**Key interview trade-off:** Most notifications can be processed asynchronously. Some security-critical messages may need stricter delivery tracking and escalation.

---

# 10. Ride-Sharing Platform

<text color="secondary" weight="medium" size="sm">Example: Uber / Ola-style platform</text>

<AsyncImage query="ride sharing architecture rider driver matching geospatial location tracking system diagram" aspectRatio="16:9" width="100%" />

## 10.1 Functional Requirements

- Rider registration.
- Driver registration.
- Driver availability.
- Ride request.
- Driver matching.
- Fare estimation.
- Trip tracking.
- Payment.
- Ratings.

## 10.2 Non-Functional Requirements

- Low matching latency.
- Real-time location updates.
- High availability.
- Scalable geospatial search.
- Reliable trip state.
- Accurate fare calculation.

## 10.3 High-Level Architecture

```text
            Rider App       Driver App
                |               |
                +-------+-------+
                        |
                        v
                   API Gateway
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
   User Service    Location Service   Ride Service
                        |                |
                        v                v
                      Redis           Ride DB
                        |
                        v
                 Geospatial Index
                        |
                        v
                 Matching Service
                        |
                        v
                  Notification
                        |
                        v
                    Kafka

       +----------------+----------------+
       |                |                |
       v                v                v
  Pricing Service  Payment Service  Trip Service
```

## 10.4 Driver Location Updates

The driver application sends periodic GPS coordinates.

```text
Driver App
    |
    v
Location API
    |
    v
Location Service
    |
    v
Redis GEO / Geospatial Index
```

Current location is stored in a fast-access store.

Historical location data can be persisted asynchronously when business or regulatory requirements demand it.

## 10.5 Driver Matching

When a rider requests a ride:

1. Get rider location.
2. Search nearby available drivers.
3. Filter by vehicle type and availability.
4. Calculate estimated arrival time.
5. Rank suitable drivers.
6. Send an offer.
7. Handle driver acceptance or rejection.
8. Retry with another driver if needed.

## 10.6 Ride State Machine

```text
REQUESTED
    |
    v
SEARCHING_DRIVER
    |
    v
DRIVER_ASSIGNED
    |
    v
DRIVER_ARRIVING
    |
    v
RIDE_STARTED
    |
    v
RIDE_COMPLETED
    |
    v
PAYMENT_COMPLETED
```

Also handle:

- Rider cancellation.
- Driver cancellation.
- Matching timeout.
- Payment failure.
- Trip interruption.

## 10.7 Real-Time Communication

Use WebSocket or another suitable push mechanism for:

- Driver location updates.
- Ride assignment.
- Trip status.
- ETA changes.

## 10.8 Scaling

- Use geospatial indexing.
- Partition location data by geographic region.
- Use regional matching services.
- Use Redis for current locations.
- Use Kafka for trip events.
- Horizontally scale stateless services.
- Apply backpressure to location streams.

**Key interview trade-off:** Driver location can be eventually consistent. Ride assignment requires atomic state transitions so that two riders do not successfully reserve the same driver.

---

# 11. Video Streaming Platform

<text color="secondary" weight="medium" size="sm">Example: YouTube / Netflix-style platform</text>

<AsyncImage query="video streaming platform architecture upload transcoding object storage CDN adaptive bitrate diagram" aspectRatio="16:9" width="100%" />

## 11.1 Functional Requirements

- Upload videos.
- Process videos.
- Store video files.
- Search videos.
- Stream videos.
- Resume playback.
- Generate recommendations.
- Track viewing history.

## 11.2 Non-Functional Requirements

- High availability.
- Low startup latency.
- High bandwidth.
- Global delivery.
- Efficient storage.
- Adaptive streaming.
- Durable media storage.

## 11.3 High-Level Architecture

```text
                 Web / Mobile Client
                         |
                         v
                    API Gateway
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      User Service   Video Service  Search Service
                         |
                         v
                   Video Metadata DB
                         |
                         v
                   Upload Service
                         |
                         v
                    Object Storage
                         |
                         v
                       Kafka
                         |
                         v
                  Transcoding Workers
                         |
                         v
                  Processed Video Files
                         |
                         v
                        CDN
                         |
                         v
                       Viewer
```

## 11.4 Upload Workflow

1. Client requests an upload session.
2. Backend validates permissions.
3. Backend generates a pre-signed object-storage URL.
4. Client uploads video directly to object storage.
5. Upload completion is recorded.
6. An event is published.
7. Transcoding workers process the video.
8. Different resolutions and bitrates are generated.
9. Metadata is updated.
10. Video becomes available for playback.

## 11.5 Video Transcoding

A video may be converted into multiple formats:

- 240p.
- 480p.
- 720p.
- 1080p.
- 4K.

Adaptive Bitrate Streaming (ABR) allows clients to select suitable quality based on network conditions.

Common technologies:

- HLS.
- MPEG-DASH.
- FFmpeg.

## 11.6 Streaming Flow

```text
User
 |
 v
Video Metadata API
 |
 v
Get Playback Manifest
 |
 v
CDN
 |
 v
Video Segments
 |
 v
Player
```

The client downloads small segments instead of downloading the entire video before playback.

## 11.7 Database Design

Video Metadata:

| Column | Type |
|---|---|
| video_id | UUID |
| owner_id | BIGINT |
| title | VARCHAR |
| description | TEXT |
| storage_path | VARCHAR |
| processing_status | VARCHAR |
| duration | BIGINT |

The actual video content belongs in object storage, not the relational metadata table.

## 11.8 Scaling

- Store media in object storage.
- Use CDN for global delivery.
- Process uploads asynchronously.
- Horizontally scale transcoding workers.
- Cache popular metadata.
- Use regional delivery infrastructure.
- Apply storage lifecycle policies.
- Protect upload and playback APIs.

**Key interview trade-off:** Video upload and transcoding can be asynchronous, while playback delivery must be optimized for low latency and high bandwidth.

---

# 12. Social Media Feed

<text color="secondary" weight="medium" size="sm">Example: Instagram / Facebook-style feed</text>

<AsyncImage query="social media news feed architecture fanout on write fanout on read diagram" aspectRatio="16:9" width="100%" />

## 12.1 Functional Requirements

- Create posts.
- Follow users.
- Like posts.
- Comment.
- View home feed.
- Upload media.
- Receive notifications.
- Search users and posts.

## 12.2 Non-Functional Requirements

- Low feed latency.
- High read throughput.
- High availability.
- Scalable media delivery.
- Personalized ranking.
- Eventual consistency for selected interactions.

## 12.3 High-Level Architecture

```text
                Mobile / Web
                     |
                     v
                API Gateway
                     |
       +-------------+--------------+
       |             |              |
       v             v              v
   User Service   Post Service   Feed Service
       |             |              |
       v             v              v
   User DB        Post DB        Feed Cache
       |             |
       v             v
 Follow Graph    Object Storage
                     |
                     v
                   Kafka
                     |
          +----------+----------+
          |                     |
          v                     v
   Feed Generation        Notification
      Service                Service
          |
          v
       Redis
```

## 12.4 Feed Generation Strategies

### Fanout on Write

When a user creates a post, distribute its reference to followers' feed stores.

```text
User A creates post
        |
        v
     Kafka
        |
        v
  Feed Generation
        |
        v
 Followers' Feed Stores
```

Advantages:

- Fast feed reads.
- Precomputed feed.

Disadvantages:

- Expensive writes for users with millions of followers.
- More storage and background processing.

### Fanout on Read

Generate the feed when the user requests it.

```text
User opens feed
       |
       v
   Feed Service
       |
       v
 Fetch followed users' posts
       |
       v
 Rank and merge posts
       |
       v
 Return feed
```

Advantages:

- Lower write amplification.
- Better for users with large follower counts.

Disadvantages:

- More expensive reads.
- Higher read latency.

### Hybrid Approach

Use fanout on write for ordinary users and fanout on read for very high-follower accounts.

## 12.5 Database Design

Post:

| Column | Type |
|---|---|
| post_id | UUID |
| user_id | BIGINT |
| content | TEXT |
| media_url | VARCHAR |
| created_at | TIMESTAMP |

Follow:

| Column | Type |
|---|---|
| follower_id | BIGINT |
| followee_id | BIGINT |
| created_at | TIMESTAMP |

Feed entries may be stored as user-specific ordered post references.

## 12.6 Feed Ranking

Ranking may consider:

- Recency.
- User interaction.
- Relationship strength.
- Content relevance.
- Content quality.
- User preferences.

A ranking service can score candidate posts before returning the feed.

## 12.7 Scaling

- Use Redis for hot feed entries.
- Use Kafka for post events.
- Store media in object storage.
- Use CDN.
- Partition post data by user or post ID.
- Use hybrid fanout.
- Paginate feeds using cursors instead of large offsets.

**Key interview trade-off:** Fanout on write improves feed reads but increases write amplification. Fanout on read reduces write work but makes feed generation more expensive.

---

# 13. Distributed File Storage

<text color="secondary" weight="medium" size="sm">Example: Google Drive / Dropbox-style storage</text>

<AsyncImage query="distributed file storage architecture metadata service object storage upload chunks replication diagram" aspectRatio="16:9" width="100%" />

## 13.1 Functional Requirements

- Upload files.
- Download files.
- Share files.
- Delete files.
- Maintain metadata.
- Support large files.
- Version files.
- Support access permissions.

## 13.2 Non-Functional Requirements

- High durability.
- High availability.
- Scalable storage.
- Secure file access.
- Efficient large-file transfer.
- Data recovery.
- Consistency for metadata.

## 13.3 High-Level Architecture

```text
                  Client
                    |
                    v
               API Gateway
                    |
          +---------+---------+
          |                   |
          v                   v
     Metadata Service    Upload Service
          |                   |
          v                   v
     Metadata DB        Object Storage
                              |
                              v
                       Replication Layer
                              |
                              v
                         CDN / Download

                    Kafka
                      |
                      v
               Processing Service
```

## 13.4 Upload Workflow

1. Client requests an upload session.
2. Metadata Service creates an upload record.
3. Upload Service generates pre-signed URLs.
4. Client uploads file or chunks directly.
5. Upload completion is validated.
6. File metadata is finalized.
7. Processing jobs are triggered.

## 13.5 Chunked Upload

Large files should be uploaded in smaller chunks.

Example:

```text
File: 100 MB

Chunk 1: 10 MB
Chunk 2: 10 MB
Chunk 3: 10 MB
...
Chunk 10: 10 MB
```

Benefits:

- Resume interrupted uploads.
- Parallel upload.
- Lower memory requirements.
- Better handling of unreliable networks.

## 13.6 Metadata vs File Content

Separate file metadata from actual file content.

Metadata DB:

| Column | Type |
|---|---|
| file_id | UUID |
| owner_id | BIGINT |
| filename | VARCHAR |
| object_key | VARCHAR |
| size | BIGINT |
| version | INT |
| checksum | VARCHAR |
| created_at | TIMESTAMP |

File content belongs in object storage.

## 13.7 Reliability

- Replicate file data.
- Validate checksums.
- Maintain version history.
- Use multipart upload recovery.
- Enable backups and lifecycle policies.
- Apply access-control checks.
- Use durable metadata transactions.
- Verify object existence before exposing completed uploads.

**Key interview trade-off:** Metadata requires transactional consistency, while large file content should be handled through object storage designed for durability and scale.

---

# 14. Rate Limiter

## 14.1 Problem Statement

A rate limiter controls how many requests a client can make during a given period.

Example:

```text
Maximum: 100 requests per minute per user
```

If the client exceeds the configured limit, the API rejects or delays additional requests.

## 14.2 Functional Requirements

- Limit requests per user.
- Limit requests per API.
- Support configurable quotas.
- Return rate-limit status.
- Support multiple application instances.
- Support different user tiers.

## 14.3 Non-Functional Requirements

- Low latency.
- High throughput.
- Distributed consistency appropriate to the policy.
- High availability.
- Low memory overhead.

## 14.4 High-Level Architecture

```text
              Client
                 |
                 v
             API Gateway
                 |
                 v
            Rate Limiter
                 |
                 v
               Redis
                 |
          +------+------+
          |             |
          v             v
      Service A     Service B
```

## 14.5 Rate-Limiting Algorithms

### Fixed Window

Allows a fixed number of requests in a time window.

Example:

```text
100 requests per minute
```

Problem: A client may send requests at the end of one window and immediately at the start of the next.

This can produce a burst near the window boundary.

### Sliding Window Log

Stores request timestamps and counts requests in the current rolling window.

Advantages:

- Accurate rolling-window behavior.

Disadvantages:

- Higher memory usage.

### Sliding Window Counter

Combines current and previous window counts.

Advantages:

- Lower memory overhead.
- Smoother limiting than fixed windows.

Disadvantages:

- Approximate rolling-window behavior.

### Token Bucket

Tokens are added at a configured refill rate.

Each request consumes a token.

If no token is available, the request is rejected or delayed.

Advantages:

- Supports controlled bursts.
- Widely applicable to API throttling.

### Leaky Bucket

Requests enter a queue and are processed at a controlled rate.

Advantages:

- Smooths traffic.

Disadvantages:

- May increase latency and queueing.

## 14.6 Redis-Based Token Bucket

Store:

```text
Key: rate:user:101
Tokens: 10
Last refill timestamp: ...
```

Redis Lua script can perform refill, check, and decrement atomically.

This prevents concurrent application instances from independently approving requests based on stale token counts.

## 14.7 Response

When the limit is exceeded:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

Useful response headers:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1730000000
```

## 14.8 Scaling

- Use Redis Cluster.
- Partition keys by user or tenant.
- Use atomic scripts.
- Configure TTLs.
- Use local caches for suitable low-risk policies.
- Define fail-open or fail-closed behavior.
- Protect against hot keys.

**Key interview trade-off:** Centralized Redis provides shared rate-limit state across application instances, but adds a network dependency. Fail-open versus fail-closed behavior should depend on security and business risk.

---

# 15. API Gateway

## 15.1 Problem Statement

Design a centralized entry point for client requests that routes traffic to backend services and provides cross-cutting capabilities.

## 15.2 Functional Requirements

- Request routing.
- Authentication.
- Authorization.
- Rate limiting.
- Load balancing.
- Request validation.
- API version routing.
- Logging and monitoring.
- Response transformation.

## 15.3 Non-Functional Requirements

- High availability.
- Low latency.
- Horizontal scalability.
- Fault tolerance.
- Security.
- Reliable routing.

## 15.4 High-Level Architecture

```text
             Mobile / Web Clients
                      |
                      v
                Load Balancer
                      |
                      v
                 API Gateway
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
   User Service  Order Service  Product Service
       |              |              |
       v              v              v
    User DB        Order DB       Product DB
```

## 15.5 API Gateway Responsibilities

| Responsibility | Description |
|---|---|
| Routing | Route requests to appropriate services |
| Authentication | Validate identity |
| Authorization | Enforce access policies |
| Rate Limiting | Restrict request frequency |
| TLS Termination | Handle secure client connections |
| Load Balancing | Distribute requests |
| Logging | Capture request metadata |
| Transformation | Modify requests or responses |
| API Versioning | Route to supported versions |
| Circuit Breaking | Protect against failing dependencies |

## 15.6 Request Flow

```mermaid
sequenceDiagram
    actor Client
    participant Gateway
    participant Auth as Auth Service
    participant Order as Order Service

    Client->>Gateway: GET /api/orders
    Gateway->>Gateway: Validate request
    Gateway->>Auth: Validate token
    Auth-->>Gateway: Valid identity
    Gateway->>Gateway: Apply authorization and rate limit
    Gateway->>Order: Forward request
    Order-->>Gateway: Order response
    Gateway-->>Client: HTTP response
```

## 15.7 Technology Choices

- Spring Cloud Gateway.
- Kong.
- NGINX.
- AWS API Gateway.
- Envoy.

## 15.8 Scaling and Reliability

- Deploy multiple gateway instances.
- Use load balancing.
- Keep gateway configuration centrally managed.
- Avoid implementing business logic in the gateway.
- Apply strict request timeouts.
- Monitor routing failures and latency.
- Protect against traffic spikes.

**Key interview trade-off:** API Gateway centralizes common concerns, but putting too much business logic into it creates a bottleneck and makes the gateway difficult to maintain.

---

# 16. Logging and Monitoring Platform

<text color="secondary" weight="medium" size="sm">Example: ELK / OpenTelemetry / Prometheus / Grafana-style platform</text>

<AsyncImage query="centralized logging monitoring distributed tracing architecture OpenTelemetry Prometheus Grafana Elasticsearch diagram" aspectRatio="16:9" width="100%" />

## 16.1 Problem Statement

Design a platform that collects, stores, searches, and visualizes logs, metrics, and traces from distributed applications.

## 16.2 Functional Requirements

- Collect application logs.
- Collect infrastructure metrics.
- Collect distributed traces.
- Search logs.
- Build dashboards.
- Configure alerts.
- Correlate logs and traces.
- Monitor service health.

## 16.3 Non-Functional Requirements

- High ingestion throughput.
- Scalable storage.
- Reliable ingestion.
- Fast queries.
- Data retention.
- Secure access.
- Fault tolerance.

## 16.4 High-Level Architecture

```text
             Distributed Applications
                /        |        \
               v         v         v
             Logs     Metrics    Traces
               |         |         |
               v         v         v
           Fluent Bit  Prometheus  OpenTelemetry
               |         |         |
               +---------+---------+
                         |
                         v
                   Collection Layer
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
        Log Storage  Metrics DB  Trace Storage
             |           |           |
             +-----------+-----------+
                         |
                         v
                    Grafana
                         |
                         v
                    Dashboards
                         |
                         v
                      Alerts
```

## 16.5 Three Observability Signals

### Logs

Describe individual events.

Example:

```json
{
  "timestamp": "2026-12-13T12:00:00Z",
  "level": "ERROR",
  "service": "order-service",
  "traceId": "abc123",
  "message": "Payment processing failed"
}
```

### Metrics

Represent numerical measurements over time.

Examples:

- CPU utilization.
- Memory usage.
- API request rate.
- Error rate.
- Response latency.
- Kafka consumer lag.

### Traces

Show the execution path of a request across multiple services.

```text
API Gateway
     |
     v
Order Service
     |
     v
Inventory Service
     |
     v
Payment Service
```

Each operation is represented as a span. Related spans belong to a trace.

## 16.6 Technology Selection

| Requirement | Technology |
|---|---|
| Log collection | Fluent Bit / Fluentd |
| Log search | Elasticsearch / OpenSearch |
| Metrics collection | Prometheus |
| Dashboards | Grafana |
| Tracing instrumentation | OpenTelemetry |
| Trace backend | Jaeger / Tempo |
| Application instrumentation | Micrometer |

## 16.7 Alerting

Example alert conditions:

- API error rate exceeds threshold.
- P95 latency increases.
- CPU utilization remains high.
- Database connections are exhausted.
- Kafka consumer lag grows continuously.
- JVM memory usage approaches a dangerous threshold.

Use alert severity and ownership to avoid alert fatigue.

## 16.8 Scaling

- Use agents close to application workloads.
- Buffer ingestion during downstream outages.
- Partition log data by time and service.
- Use retention policies.
- Sample traces where appropriate.
- Control high-cardinality metrics.
- Separate ingestion from query workloads.

**Key interview trade-off:** Logs, metrics, and traces serve different purposes. A complete observability platform correlates them rather than treating one as a replacement for the others.

---

# 17. Enterprise GRC / Control Tower Platform

<badge color="success">Relevant enterprise case study</badge>

<text color="secondary" weight="medium" size="sm">Telecom Governance, Risk and Compliance platform</text>

<AsyncImage query="enterprise governance risk compliance control tower dashboard network infrastructure compliance monitoring visualization" aspectRatio="16:9" width="100%" />

## 17.1 Problem Statement

Design an enterprise GRC and Control Tower platform that collects operational data from multiple enterprise systems, evaluates compliance controls, identifies risks, and provides dashboards for governance teams.

Example integrations:

- Telecom NMS/EMS systems.
- IT Asset Management.
- ServiceNow.
- Qualys.
- Network monitoring platforms.
- Enterprise databases.
- Cloud platforms.

The platform should provide centralized visibility into operational metrics, compliance controls, audit activities, and risk status.

## 17.2 Functional Requirements

- Integrate with external enterprise systems.
- Ingest operational and compliance data.
- Normalize data from multiple sources.
- Manage compliance controls.
- Evaluate control status.
- Track risks and issues.
- Maintain audit history.
- Provide dashboards.
- Generate reports.
- Support role-based access.
- Trigger alerts for control failures.

## 17.3 Non-Functional Requirements

- Scalability for large datasets.
- High availability.
- Secure enterprise integrations.
- Data traceability.
- Auditability.
- Reliable ingestion.
- Extensible control definitions.
- Multi-tenancy where required.
- Role-based authorization.
- Historical reporting.

## 17.4 High-Level Architecture

```text
           Enterprise Systems
          /       |          \
         v        v           v
      NMS/EMS  ServiceNow   Qualys
         |        |           |
         +--------+-----------+
                  |
                  v
           Integration Layer
                  |
                  v
             Ingestion Service
                  |
                  v
              Kafka Cluster
                  |
                  v
          Data Processing Service
                  |
          +-------+---------+
          |                 |
          v                 v
    Raw Data Storage   Normalized Data
          |                 |
          v                 v
      AWS S3          Operational DB
                            |
                            v
                    Control Evaluation
                            |
                            v
                    Compliance Service
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
        Risk Service   Audit Service  Reporting Service
             |              |              |
             +--------------+--------------+
                            |
                            v
                       API Gateway
                            |
                            v
                      React Dashboard
```

## 17.5 Core Microservices

| Service | Responsibility |
|---|---|
| Integration Service | Connect to external systems |
| Ingestion Service | Collect incoming data |
| Data Processing Service | Normalize and validate data |
| Asset Service | Manage enterprise assets |
| Control Service | Manage compliance controls |
| Evaluation Service | Evaluate controls against evidence |
| Risk Service | Manage risks and findings |
| Audit Service | Record audit events |
| Reporting Service | Generate reports |
| Notification Service | Send alerts |
| User Service | Manage identity and user profiles |

## 17.6 Data Ingestion Architecture

Different enterprise systems expose different formats.

Example:

```text
NMS API       -> JSON
Qualys        -> JSON/XML
ServiceNow    -> REST API
Legacy System -> CSV
Database      -> SQL
```

The integration layer converts incoming information into a normalized internal format.

### Data Ingestion Flow

1. Integration Service authenticates with source systems.
2. Fetch data using API, database, file, or event-based integration.
3. Validate incoming payloads.
4. Publish ingestion events to Kafka.
5. Consumers process records.
6. Store raw data in S3.
7. Normalize and transform data.
8. Store structured operational data.
9. Trigger compliance evaluation.

## 17.7 Kafka Architecture

Kafka provides decoupling between data ingestion and downstream processing.

Example topics:

```text
asset-events
compliance-events
network-metrics
vulnerability-events
audit-events
```

Partition keys should be selected according to ordering and workload requirements.

Example:

```text
Key: assetId
Value: Asset status update
```

This can preserve ordering for events with the same asset ID when they are routed to the same partition.

## 17.8 Data Storage Strategy

Different data types have different storage requirements.

| Data | Storage |
|---|---|
| Asset metadata | PostgreSQL / MySQL |
| Compliance controls | PostgreSQL / MySQL |
| Audit records | Durable relational or specialized audit storage |
| Raw ingestion files | AWS S3 |
| Operational metrics | Time-series or analytical storage |
| Cache | Redis |
| Searchable documents | Elasticsearch / OpenSearch |
| Analytics | Data warehouse / lakehouse |

## 17.9 Control Evaluation Engine

A control defines a compliance requirement.

Example:

```text
Control:
All critical network devices must have
a supported software version.
```

The evaluation engine:

1. Retrieves applicable assets.
2. Retrieves asset software versions.
3. Applies control rules.
4. Determines compliance status.
5. Stores evaluation results.
6. Creates findings for failed controls.
7. Publishes events for notifications and reporting.

Possible control statuses:

```text
NOT_EVALUATED
COMPLIANT
NON_COMPLIANT
PARTIALLY_COMPLIANT
NOT_APPLICABLE
```

### Rule Engine Design

Avoid hardcoding every control into one large service.

Instead, consider:

- Configurable control definitions.
- Versioned rules.
- Reusable rule operators.
- Input validation.
- Evaluation history.
- Explainable results.

A rule may look like:

```json
{
  "controlId": "CTRL-101",
  "name": "Critical device software compliance",
  "condition": {
    "field": "softwareVersion",
    "operator": "IN",
    "value": ["10.2", "10.3", "10.4"]
  }
}
```

This is illustrative. A production rule engine should validate the rule schema and restrict supported expressions.

## 17.10 Control Evaluation Sequence

```mermaid
sequenceDiagram
    participant NMS as NMS/EMS
    participant I as Integration Service
    participant K as Kafka
    participant P as Processing Service
    participant S3 as AWS S3
    participant DB as Operational DB
    participant C as Control Evaluation
    participant R as Reporting Service

    NMS->>I: Send device metrics
    I->>K: Publish ingestion event
    K->>P: Consume event
    P->>S3: Store raw payload
    P->>DB: Save normalized data
    DB-->>P: Saved
    P->>C: Trigger evaluation
    C->>DB: Retrieve asset and control data
    C->>DB: Save evaluation result
    C->>R: Publish compliance result
```

## 17.11 Dashboard Architecture

The React dashboard should not directly access databases or external enterprise systems.

```text
React Dashboard
      |
      v
API Gateway
      |
      v
Backend Microservices
      |
      v
Operational DB / Cache / Analytics
```

Dashboard capabilities:

- Overall compliance score.
- Total controls.
- Compliant vs non-compliant controls.
- High-risk findings.
- Asset inventory.
- Network health.
- Data ingestion status.
- Audit history.
- Trend analysis.

Use Redis caching for frequently accessed dashboard aggregates where suitable.

## 17.12 Security Architecture

Important security controls:

- OAuth 2.0 / OpenID Connect.
- JWT-based authentication where appropriate.
- RBAC.
- Tenant isolation.
- Encryption at rest and in transit.
- Secrets Manager or Vault.
- Audit logging.
- API rate limiting.
- External system credential rotation.
- Least-privilege access.

## 17.13 Reliability and Scaling

**Data ingestion:**

- Kafka buffering.
- Retry policies.
- Dead-letter topics.
- Idempotent consumers.
- Backfill support.
- Source-specific rate limits.

**Microservices:**

- Horizontal scaling.
- Health checks.
- Circuit breakers.
- Timeouts.
- Bulkhead isolation.

**Storage:**

- PostgreSQL replication.
- S3 durability and lifecycle policies.
- Redis replication.
- Database partitioning where needed.

**Reporting:**

- Asynchronous report generation.
- Precomputed aggregates.
- Read replicas or analytical stores.
- Cached dashboards.

## 17.14 Example Production Failure

Suppose an external vulnerability-management system becomes unavailable.

Expected behavior:

1. Integration Service detects the failure.
2. Apply timeout and bounded retries with backoff and jitter.
3. Circuit breaker opens after repeated failures.
4. Existing data remains available.
5. Ingestion status shows delayed data.
6. New requests are not allowed to overwhelm the external system.
7. A recovery process retries ingestion after the dependency becomes healthy.
8. Reconciliation identifies missing records.

This demonstrates graceful degradation rather than allowing one external system to affect the entire Control Tower.

## 17.15 Key Interview Trade-offs

| Design Decision | Trade-off |
|---|---|
| Kafka vs synchronous integration | Kafka improves decoupling but adds operational complexity |
| PostgreSQL vs NoSQL | Relational storage supports structured transactional data; NoSQL may suit selected high-volume workloads |
| S3 vs database blobs | S3 is suitable for large raw files and object storage |
| Redis vs database reads | Redis improves latency but introduces cache invalidation concerns |
| Real-time vs batch evaluation | Real-time gives faster detection; batch can be more cost-efficient |
| Shared vs separate tenant storage | Shared infrastructure reduces cost; stronger isolation may require separate schemas or databases |
| OLTP vs analytics database | Separate workloads to avoid reporting queries affecting operational transactions |

**Key interview trade-off:** A GRC platform combines transactional workflows, asynchronous ingestion, analytical reporting, and auditable control evaluation. These workloads should not all be forced into one service or one storage technology.

---

# 18. Cross-System Architecture Comparison

The following table helps identify common architectural patterns across the 15 case studies.

| System | Primary Communication | Main Storage | Important Pattern |
|---|---|---|---|
| URL Shortener | REST | SQL + Redis | Cache-aside |
| Chat Application | WebSocket + Kafka | NoSQL / SQL | Event-driven |
| E-commerce | REST + Kafka | SQL + Search | Saga |
| Food Delivery | REST + WebSocket + Kafka | SQL + Redis | Geospatial matching |
| Banking | REST + internal transactions | Relational DB | Double-entry ledger |
| Payment Gateway | REST + Webhooks | Relational DB | Idempotency |
| Notification | Kafka | SQL / NoSQL | Retry + DLQ |
| Ride Sharing | WebSocket + REST | Redis + SQL | Geospatial search |
| Video Streaming | HTTP + CDN | Object Storage | Asynchronous transcoding |
| Social Feed | REST + Kafka | NoSQL / Redis | Fanout |
| File Storage | REST + Object Storage | SQL + Object Storage | Chunked upload |
| Rate Limiter | API Gateway + Redis | Redis | Token Bucket |
| API Gateway | HTTP / gRPC | Configuration store | Routing |
| Logging Platform | Agents + OTLP | Search / Metrics / Trace stores | Observability |
| GRC / Control Tower | REST + Kafka | SQL + S3 + Redis | Event-driven ingestion |

---

# 19. Common Architecture Decisions Across Systems

## 19.1 SQL vs NoSQL

| Use Case | Suitable Starting Point |
|---|---|
| Banking ledger | Relational database |
| Payment transactions | Relational database |
| Orders | Relational database |
| Product catalog | Relational or document database |
| Chat messages | Distributed NoSQL or partitioned SQL |
| Social feed | NoSQL and cache |
| Device presence | Redis |
| File content | Object storage |
| URL mappings | Relational or key-value storage |
| Operational metrics | Time-series or analytical database |

The correct choice depends on consistency, access patterns, transaction requirements, data volume, and operational maturity.

## 19.2 When to Use Kafka

Kafka is useful when:

- Services need asynchronous communication.
- Events must be retained for a period.
- Multiple consumers need the same events.
- Workloads need buffering.
- Consumers need independent scaling.
- Event replay is required.

Avoid using Kafka simply because an application has multiple services. Direct synchronous communication may be simpler when immediate responses are required.

## 19.3 When to Use Redis

Redis is useful for:

- Caching.
- Session and presence data.
- Rate limiting.
- Temporary reservations.
- Frequently accessed metadata.
- Distributed coordination when carefully designed.

Do not automatically treat Redis as the source of truth for critical financial or transactional records.

## 19.4 When to Use Object Storage

Object storage is suitable for:

- Images.
- Videos.
- Documents.
- Backups.
- Raw ingestion files.
- Large exports.
- Data lake storage.

Store object metadata and access-control information separately where appropriate.

## 19.5 When to Use WebSocket

Use WebSocket when the server must push updates to clients in near real time.

Examples:

- Chat.
- Live ride tracking.
- Real-time notifications.
- Collaborative applications.

For ordinary request-response APIs, REST is generally simpler.

---

# 20. Common Distributed Systems Problems

These problems appear across multiple HLD interviews.

| Problem | Typical Solution |
|---|---|
| Duplicate requests | Idempotency keys |
| Message duplication | Idempotent consumer |
| Database and Kafka inconsistency | Transactional Outbox |
| Slow downstream service | Timeout and circuit breaker |
| Traffic spikes | Rate limiting and buffering |
| Cache stampede | TTL jitter and request coalescing |
| Lost updates | Optimistic or pessimistic locking |
| Hot partitions | Better partition keys |
| Large file uploads | Multipart/chunked upload |
| Service failure | Redundancy and failover |
| Data recovery | Backups and disaster recovery |
| Long-running workflow | Saga or workflow orchestration |
| Analytics overload | Asynchronous processing |
| Read-heavy workload | Caching and read replicas |
| Regional outage | Multi-region recovery strategy |

## 20.1 Retry vs Circuit Breaker

Retry handles temporary failures by attempting the operation again.

Circuit Breaker prevents repeated calls to a dependency that is already failing.

They complement each other, but retries must be bounded and should only be applied when the operation is safe to retry.

## 20.2 Strong vs Eventual Consistency

| Stronger Consistency Needed | Eventual Consistency Often Acceptable |
|---|---|
| Banking balances | Social media feed |
| Inventory reservation | View counters |
| Payment state | Analytics |
| Seat reservation | Recommendation updates |
| Financial ledger | Notification status display |

The exact requirement depends on the business operation.

## 20.3 Synchronous vs Asynchronous Processing

| Synchronous | Asynchronous |
|---|---|
| Caller waits for response | Caller does not wait for full downstream processing |
| Immediate result | Eventual result |
| Simpler request flow | Better decoupling |
| Can increase request latency | Requires event handling and retries |
| Example: Balance enquiry | Example: Email notification |

---

# 21. HLD Capacity Estimation Cheat Sheet

You should be comfortable estimating basic system capacity during interviews.

## QPS

\[
QPS = \frac{Total\ Requests\ Per\ Day}{86400}
\]

## Storage

\[
Storage = Number\ of\ Records \times Average\ Record\ Size
\]

## Annual Storage

\[
AnnualStorage = DailyStorage \times 365
\]

## Bandwidth

\[
Bandwidth = RequestsPerSecond \times AveragePayloadSize
\]

## Peak Traffic

\[
PeakQPS = AverageQPS \times PeakMultiplier
\]

## Availability Downtime

| Availability | Approximate Annual Downtime |
|---|---:|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.95% | 4.38 hours |
| 99.99% | 52.56 minutes |
| 99.999% | 5.26 minutes |

These values assume a 365-day year and describe the downtime budget implied by the availability percentage.

---

# 22. How to Present an HLD in an Interview

For a 45–60 minute HLD interview, use a structured time allocation.

| Interview Stage | Approximate Time |
|---|---:|
| Requirements clarification | 5 minutes |
| Capacity estimation | 5 minutes |
| API design | 5 minutes |
| Data modeling | 5–8 minutes |
| High-level architecture | 10–12 minutes |
| Deep dive into critical components | 10–15 minutes |
| Scalability, reliability, and trade-offs | Remaining time |

The exact allocation depends on the interviewer and problem.

### Example Interview Explanation

If asked to design a notification service, you could begin:

"I would first clarify the notification channels, delivery guarantees, and expected throughput. Then I would design a notification API that accepts requests or business events. Kafka would decouple notification producers from processing workers. I would use separate workers for email, SMS, and push notifications, with provider-specific rate limits and retry policies. I would persist notification status and use a dead-letter queue for messages that repeatedly fail. Finally, I would discuss horizontal scaling, idempotency, monitoring, and provider failover."

This communicates architecture, implementation choices, and trade-offs without immediately jumping into code.

---

# 23. SDE-2 HLD Preparation Checklist

## Architecture Fundamentals

- [ ] Functional vs non-functional requirements.
- [ ] Capacity estimation.
- [ ] QPS and TPS.
- [ ] Read/write ratio.
- [ ] Latency and availability.
- [ ] Horizontal and vertical scaling.
- [ ] Load balancing.
- [ ] Caching.
- [ ] Database replication.
- [ ] Partitioning and sharding.
- [ ] CDN.
- [ ] Multi-AZ and multi-region.

## Distributed Systems

- [ ] CAP theorem.
- [ ] Strong vs eventual consistency.
- [ ] Kafka architecture.
- [ ] Event-driven architecture.
- [ ] Outbox pattern.
- [ ] Saga pattern.
- [ ] Idempotency.
- [ ] Distributed locking.
- [ ] Service discovery.
- [ ] Circuit breaker.
- [ ] Retry and timeout.
- [ ] Backpressure.

## Database and Storage

- [ ] SQL vs NoSQL.
- [ ] Indexing.
- [ ] Database transactions.
- [ ] Optimistic and pessimistic locking.
- [ ] Read replicas.
- [ ] Database failover.
- [ ] Redis.
- [ ] Object storage.
- [ ] Data partitioning.
- [ ] Backup and disaster recovery.

## API and Communication

- [ ] REST.
- [ ] WebSocket.
- [ ] gRPC.
- [ ] API Gateway.
- [ ] Authentication and authorization.
- [ ] Rate limiting.
- [ ] API versioning.
- [ ] Webhooks.
- [ ] API idempotency.

## Production Engineering

- [ ] Logging.
- [ ] Metrics.
- [ ] Distributed tracing.
- [ ] Health checks.
- [ ] SLI, SLO, and SLA.
- [ ] Graceful degradation.
- [ ] Failure isolation.
- [ ] Disaster recovery.
- [ ] Security and secrets management.
- [ ] Cost optimization.

---

# 24. Recommended Practice Order

For a Java/Spring Boot microservices engineer preparing for SDE-2 interviews, prioritize the case studies in this order:

| Priority | Case Study | Main Learning |
|---|---|---|
| 1 | URL Shortener | Caching, ID generation, read-heavy systems |
| 2 | Notification Service | Kafka, retries, DLQ, idempotency |
| 3 | E-commerce Platform | Microservices, Saga, inventory consistency |
| 4 | Payment Gateway | Idempotency, transaction correctness, webhooks |
| 5 | Banking Transaction Platform | ACID, ledger, concurrency |
| 6 | Chat Application | WebSocket, Kafka, message ordering |
| 7 | Rate Limiter | Redis, distributed coordination |
| 8 | API Gateway | Routing, security, throttling |
| 9 | Food Delivery | Geospatial search, asynchronous workflows |
| 10 | Ride Sharing | Location tracking, matching |
| 11 | Social Media Feed | Fanout, caching, ranking |
| 12 | Distributed File Storage | Object storage, chunked uploads |
| 13 | Video Streaming | CDN, transcoding, adaptive streaming |
| 14 | Logging and Monitoring | Observability, ingestion pipelines |
| 15 | Enterprise GRC / Control Tower | Enterprise integration, governance, analytics |

## Final Interview Advice

For each case study, practice explaining these six things without looking at notes:

1. Requirements and assumptions.
2. Capacity estimation.
3. API and database design.
4. High-level architecture.
5. Scaling and failure handling.
6. Trade-offs and alternative approaches.

**The SDE-2 expectation is not that you know every technology. It is that you can identify the actual problem, select appropriate technologies, explain their interactions, and defend your architectural decisions.**


# 14.8 Architecture Decision-Making

Architecture decision-making is the process of evaluating different technical approaches and selecting the solution that best satisfies business requirements, system constraints, scalability, reliability, security, maintainability, and cost.

At SDE-2 level, you should not only know *which technology to use*, but also explain:

- Why did you choose it?
- What alternatives did you evaluate?
- What trade-offs did you accept?
- What happens when requirements change?
- How will you migrate or replace the solution later?

A good architect does not select the most popular technology. They select the technology that solves the actual problem with acceptable trade-offs.

---

# 1. Architecture Decision Records (ADR)

## 1.1 What is an ADR?

An Architecture Decision Record (ADR) is a short document that captures an important architectural decision, the context behind it, alternatives considered, and the consequences of the decision.

It helps engineering teams understand **why a particular architectural choice was made**.

For example:

Your application needs asynchronous communication between Spring Boot microservices.

You evaluate:
- REST API.
- RabbitMQ.
- Apache Kafka.

After considering throughput, message retention, replay requirements, and operational complexity, you select Kafka.

The reasoning should be documented in an ADR.

## 1.2 Why are ADRs important?

- Preserve architectural knowledge.
- Explain why a technology was selected.
- Prevent repeated discussions about old decisions.
- Help new developers understand the system.
- Make architectural trade-offs visible.
- Support future migration and modernization.
- Provide an audit trail for important decisions.

## 1.3 Typical ADR structure

| Section | Description |
|---|---|
| Title | Short decision name |
| Status | Proposed, Accepted, Rejected, Superseded |
| Context | Problem and business requirements |
| Decision | Selected approach |
| Alternatives | Other approaches considered |
| Consequences | Benefits and disadvantages |
| Risks | Potential problems |
| Date | Decision date |

## 1.4 ADR example: Selecting Kafka

**Title:** Use Kafka for asynchronous inter-service communication.

**Status:** Accepted

**Context:**

Our telecom governance platform has multiple Spring Boot microservices. When a compliance control is updated, several downstream services need to receive the update.

Synchronous REST calls create tight coupling and increase request latency.

**Alternatives considered:**

1. REST communication.
2. RabbitMQ.
3. Apache Kafka.

**Decision:**

Use Apache Kafka for asynchronous event communication.

**Reasons:**
- High-throughput event processing.
- Durable message retention.
- Ability to replay events.
- Consumer groups for horizontal scaling.
- Independent consumers.

**Consequences:**

Advantages:
- Loose coupling.
- Better scalability.
- Independent downstream processing.

Disadvantages:
- Eventual consistency.
- Consumer lag management.
- Duplicate message handling.
- Additional operational complexity.

## 1.5 ADR lifecycle

```text
Identify Architectural Problem
          |
          v
Gather Requirements
          |
          v
Evaluate Alternatives
          |
          v
Analyze Trade-offs
          |
          v
Document ADR
          |
          v
Review with Team
          |
          v
Accept / Reject
          |
          v
Implement and Monitor
          |
          v
Revisit When Requirements Change
```

**Important:** ADRs document decisions, not every small coding choice.

---

# 2. Technology Selection

Technology selection means choosing suitable programming languages, frameworks, databases, infrastructure, messaging platforms, and deployment tools.

The selection should be based on requirements rather than popularity.

## 2.1 Technology selection criteria

| Criteria | Questions |
|---|---|
| Functional fit | Does it solve the required problem? |
| Performance | Can it handle expected traffic? |
| Scalability | Can it scale horizontally? |
| Reliability | Does it support fault tolerance? |
| Security | Does it provide required security controls? |
| Maintainability | Can developers maintain it easily? |
| Ecosystem | Are libraries and integrations available? |
| Team expertise | Does the team know the technology? |
| Operational complexity | How difficult is deployment and monitoring? |
| Cost | What are licensing and infrastructure costs? |
| Vendor lock-in | How difficult is migration? |
| Community support | Is it actively maintained? |

## 2.2 Example: Choosing a database

Suppose an enterprise platform stores:

- Users and roles.
- Compliance controls.
- Audit records.
- Operational metrics.
- Relationships between telecom network components.

Possible choices:

| Database | Suitable use case |
|---|---|
| PostgreSQL | Relational business data and transactions |
| MongoDB | Flexible document-oriented data |
| Redis | Caching and temporary data |
| Cassandra | High-volume distributed write workloads |
| Neo4j | Complex relationship traversal |

A practical architecture might use PostgreSQL as the primary transactional database, Redis for caching, and Neo4j for relationship-heavy queries.

This is called **polyglot persistence**.

However, introducing multiple databases also increases operational complexity. Use them only when their benefits justify the cost.

## 2.3 Technology evaluation matrix

You can score candidate technologies against weighted criteria.

Example:

| Criteria | Weight | PostgreSQL | MongoDB |
|---|---:|---:|---:|
| Transaction support | 30% | 5 | 4 |
| Flexible schema | 20% | 3 | 5 |
| Query complexity | 20% | 5 | 3 |
| Team expertise | 15% | 5 | 3 |
| Operational cost | 15% | 4 | 4 |

Scores are illustrative. Real scores should come from requirements, testing, and team experience.

## 2.4 Proof of Concept (PoC)

A PoC is a small implementation used to validate whether a technology or design can satisfy critical requirements.

For example, before selecting Kafka for a high-volume event pipeline:

1. Create a Kafka topic.
2. Publish representative events.
3. Test producer throughput.
4. Test consumer concurrency.
5. Simulate consumer failures.
6. Measure lag and recovery.
7. Validate monitoring and security.

A PoC should answer a specific technical question, not become an unfinished production system.

---

# 3. Build vs Buy

Build vs Buy is the decision of whether to develop a capability internally or purchase/use an existing product or managed service.

## 3.1 Build

The engineering team develops and maintains the solution.

Examples:
- Custom compliance workflow engine.
- Organization-specific business rules.
- Internal reporting platform.
- Custom telecom network integration.

**Advantages:**
- Complete control.
- Customization.
- Ownership of business logic.
- No dependency on a specific vendor for the core capability.

**Disadvantages:**
- Higher development effort.
- Maintenance responsibility.
- Longer time to market.
- Requires internal expertise.

## 3.2 Buy

Use an existing commercial product, SaaS platform, or managed cloud service.

Examples:
- Managed PostgreSQL.
- Managed Kafka.
- Commercial identity management platform.
- External monitoring platform.

**Advantages:**
- Faster implementation.
- Reduced maintenance burden.
- Vendor expertise.
- Potentially lower initial cost.

**Disadvantages:**
- Subscription or licensing cost.
- Vendor lock-in.
- Limited customization.
- Data residency and compliance considerations.

## 3.3 Build vs Buy comparison

| Factor | Build | Buy |
|---|---|---|
| Initial cost | Usually higher | Often lower |
| Time to market | Slower | Faster |
| Customization | High | Limited by product |
| Maintenance | Internal team | Vendor or shared |
| Control | High | Vendor-dependent |
| Vendor lock-in | Lower external dependency | Potentially higher |
| Differentiation | Better for unique capabilities | Better for standard capabilities |

## 3.4 Decision framework

Consider building when:
- The capability is a competitive differentiator.
- Requirements are highly specific.
- Existing products cannot satisfy critical needs.
- The organization has the necessary expertise.

Consider buying when:
- The capability is common and standardized.
- Time to market is important.
- A mature product already solves the problem.
- Internal development would distract from core business.

## 3.5 Example: Notification service

Suppose an enterprise platform needs email, SMS, and push notifications.

Possible approaches:

**Option A: Build everything**
- Implement SMTP integration.
- Integrate SMS providers.
- Manage delivery retries.
- Track delivery status.
- Handle provider failures.

**Option B: Buy/use managed providers**
- Use an email delivery service.
- Integrate an SMS gateway.
- Build only business-specific notification orchestration.

A hybrid approach is often practical: buy commodity infrastructure and build the business-specific workflow.

---

# 4. Cost vs Performance

Architecture decisions involve balancing infrastructure cost against performance requirements.

Higher performance may require additional infrastructure, caching, replication, or specialized technologies.

However, maximum performance is not always necessary.

## 4.1 Common trade-offs

| Decision | Performance benefit | Cost or complexity |
|---|---|---|
| More application instances | Higher throughput | More compute cost |
| Redis caching | Lower read latency | Memory and cache management |
| Database read replicas | Higher read capacity | Replication infrastructure |
| Database sharding | Horizontal data scaling | Operational complexity |
| CDN | Faster global content delivery | CDN charges |
| Larger database instance | More compute and memory | Higher database cost |
| Multi-region deployment | Better regional resilience | Higher infrastructure and operations cost |

## 4.2 Example: API performance

Suppose a compliance dashboard receives 2,000 requests per second.

Initial architecture:

```text
React Application
       |
       v
Spring Boot API
       |
       v
PostgreSQL
```

The database becomes overloaded because every dashboard request performs expensive queries.

Possible optimization:

```text
React Application
       |
       v
Load Balancer
       |
       v
Spring Boot Instances
       |
       v
     Redis
       |
       v
  PostgreSQL
```

Additional improvements:
- Add database indexes.
- Optimize SQL queries.
- Use pagination.
- Cache frequently requested dashboard data.
- Introduce read replicas if read capacity is still insufficient.

## 4.3 Cost optimization techniques

1. Right-size compute resources.
2. Use autoscaling.
3. Cache frequently accessed data.
4. Optimize database queries.
5. Use object storage for large files.
6. Configure lifecycle policies.
7. Use serverless for suitable event-driven workloads.
8. Monitor unused resources.
9. Use reserved or committed-use pricing where appropriate.
10. Track cost per transaction or business operation.

## 4.4 Cost-performance decision

Do not optimize everything prematurely.

Follow this sequence:

```text
Measure Performance
       |
       v
Identify Bottleneck
       |
       v
Estimate Business Impact
       |
       v
Evaluate Optimization Options
       |
       v
Compare Cost and Benefit
       |
       v
Implement
       |
       v
Measure Again
```

**Interview point:** Optimize based on measured bottlenecks and business SLAs, not assumptions.

---

# 5. Consistency vs Availability

This is an important distributed systems trade-off.

## 5.1 Consistency

Consistency means users observe data according to the system's defined consistency guarantees.

For example, after a bank transfer, the sender's and receiver's account balances must reflect the transaction correctly.

Different consistency models include:

- Strong consistency.
- Eventual consistency.
- Causal consistency.
- Read-your-writes consistency.

## 5.2 Availability

Availability means the system continues responding to requests when components fail.

A highly available system aims to serve requests even during infrastructure or network failures.

## 5.3 CAP theorem

The CAP theorem states that during a network partition, a distributed data system must choose between:

- **Consistency (C):** Every successful read returns the latest committed value according to the consistency model.
- **Availability (A):** Every request to a non-failing node receives a response.
- **Partition tolerance (P):** The system continues operating despite network partitions between nodes.

In a distributed system, network partitions cannot simply be ignored. During a partition, the system must decide whether to reject or delay some requests to preserve consistency, or accept requests while potentially allowing stale or conflicting data.

Important: CAP does not mean that a system can permanently choose only two properties in every situation. The trade-off is specifically about behavior during a partition.

## 5.4 CP vs AP

| Type | Behavior during partition | Example use case |
|---|---|---|
| CP | May reject or delay requests to preserve consistency | Financial balance operations |
| AP | May accept requests while allowing temporary inconsistency | Social media likes or view counters |

These are conceptual categories; actual systems can have more nuanced behavior.

## 5.5 Example: Banking vs social media

**Banking transaction:**

A user transfers ₹10,000.

The system must prevent incorrect balances and double spending.

Consistency is more important than accepting every request during a partition.

**Social media like counter:**

A user likes a post.

The count may temporarily show a slightly stale value, then converge.

Availability and responsiveness may be prioritized.

## 5.6 Eventual consistency

Eventual consistency means replicas may temporarily contain different values, but they converge when updates stop and replication succeeds.

Example:

```text
User updates profile
        |
        v
Primary Database
        |
        v
Replication Event
        |
        +------> Read Replica 1
        |
        +------> Read Replica 2
```

There may be a short period during which a read replica returns old data.

## 5.7 How to make the decision

Ask:

1. Can users tolerate stale data?
2. Can conflicting updates be reconciled?
3. Is data loss unacceptable?
4. Must every operation be immediately visible?
5. What is the business impact of rejecting requests?
6. Does the operation involve money, inventory, or compliance?

**Interview point:** Consistency and availability should be selected per business operation, not necessarily for the entire application.

---

# 6. Synchronous vs Asynchronous Communication

This decision determines how services interact.

## 6.1 Synchronous communication

The caller sends a request and waits for the response.

Example: REST API.

```text
Order Service
     |
     | HTTP Request
     v
Payment Service
     |
     | HTTP Response
     v
Order Service
```

Example using Spring Boot:

```java
@Service
public class PaymentClient {

    private final RestClient restClient;

    public PaymentClient(RestClient restClient) {
        this.restClient = restClient;
    }

    public PaymentResponse makePayment(
            PaymentRequest request) {

        return restClient.post()
                .uri("/payments")
                .body(request)
                .retrieve()
                .body(PaymentResponse.class);
    }
}
```

**Advantages:**
- Simple request-response model.
- Immediate result.
- Easier for straightforward workflows.
- Easier to understand and debug initially.

**Disadvantages:**
- Caller depends on downstream availability.
- Increased latency across service chains.
- Timeout and retry complexity.
- Tight runtime coupling.

## 6.2 Asynchronous communication

The caller publishes a message or event and continues without waiting for the downstream business operation to complete.

Example: Kafka.

```text
Order Service
     |
     | Publish OrderCreated
     v
Kafka Topic
     |
     +------> Inventory Service
     |
     +------> Notification Service
     |
     +------> Analytics Service
```

Example using Spring Kafka:

```java
@Service
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderCreatedEvent>
            kafkaTemplate;

    public OrderEventPublisher(
            KafkaTemplate<String, OrderCreatedEvent>
                    kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(OrderCreatedEvent event) {
        kafkaTemplate.send(
                "order-created",
                event.orderId(),
                event
        );
    }
}
```

**Advantages:**
- Loose coupling.
- Better workload buffering.
- Independent consumer scaling.
- Supports event-driven workflows.
- Can improve resilience to temporary downstream failures.

**Disadvantages:**
- Eventual consistency.
- Duplicate processing risk.
- More complex debugging.
- Requires idempotency and retry handling.
- Requires monitoring consumer lag and dead-letter queues.

## 6.3 Comparison

| Factor | Synchronous | Asynchronous |
|---|---|---|
| Response | Immediate | Usually delayed |
| Coupling | Runtime dependency | Lower runtime coupling |
| Latency | Depends on downstream | Caller can return earlier |
| Failure handling | Timeout/retry/fallback | Retry/DLQ/reprocessing |
| Consistency | Often immediate workflow response | Often eventual |
| Complexity | Lower initially | Higher operational complexity |
| Suitable for | Queries, immediate validation | Events, background work |

## 6.4 When to use which?

Use synchronous communication for:
- Fetching account details.
- Validating a user request.
- Checking permissions.
- Retrieving current inventory availability.

Use asynchronous communication for:
- Sending notifications.
- Processing audit events.
- Generating reports.
- Updating analytics.
- Triggering downstream workflows.

**Real-world recommendation:** A system can use both. For example, an order API synchronously validates the request and persists the order, then asynchronously publishes an event for inventory, notification, and analytics processing.

---

# 7. Monolith vs Microservices

This is one of the most common architecture decisions.

## 7.1 Monolithic architecture

A monolith packages multiple business capabilities into a single deployable application.

```text
             Client
                |
                v
       Spring Boot Application
                |
      +---------+---------+
      |         |         |
      v         v         v
    User      Order    Payment
   Module     Module    Module
      |         |         |
      +---------+---------+
                |
                v
             Database
```

**Advantages:**
- Simple deployment.
- Easier local development.
- Straightforward transactions.
- Easier debugging in smaller systems.
- Lower infrastructure overhead.

**Disadvantages:**
- Large codebase can become difficult to maintain.
- Independent scaling is difficult.
- Deployment affects the whole application.
- Modules may become tightly coupled.

## 7.2 Microservices architecture

The application is divided into independently deployable services aligned with business capabilities.

```text
             API Gateway
                  |
       +----------+----------+
       |          |          |
       v          v          v
   User Service Order Service Payment Service
       |          |          |
       v          v          v
    User DB     Order DB   Payment DB
                  |
                  v
                Kafka
```

**Advantages:**
- Independent deployment.
- Independent scaling.
- Better team ownership.
- Technology flexibility.
- Fault isolation when designed properly.

**Disadvantages:**
- Distributed system complexity.
- Network failures.
- Eventual consistency.
- Service discovery and observability requirements.
- More infrastructure and operational cost.

## 7.3 Comparison

| Factor | Monolith | Microservices |
|---|---|---|
| Deployment | Single unit | Independent services |
| Scaling | Usually whole application | Per service |
| Communication | In-process calls | Network or messaging |
| Transactions | Easier local transactions | Distributed workflow complexity |
| Infrastructure | Simpler | More complex |
| Debugging | Usually simpler | Requires distributed tracing |
| Team ownership | Shared application | Service-oriented ownership |
| Best suited for | Small/medium systems | Independently evolving capabilities |

## 7.4 Modular monolith

A modular monolith is a single deployable application with clearly separated business modules.

```text
             Spring Boot Application
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
   User Module     Order Module    Payment Module
       |               |               |
       +---------------+---------------+
                       |
              Shared Infrastructure
```

Modules communicate through defined interfaces rather than directly accessing each other's internal implementation.

It offers:
- Simpler deployment than microservices.
- Clear business boundaries.
- Easier future extraction of services.
- Less operational overhead.

## 7.5 When should you choose microservices?

Consider microservices when:

- Business domains have clear boundaries.
- Teams need independent ownership.
- Components have different scaling requirements.
- Independent deployments provide real business value.
- The organization can operate distributed systems effectively.

Avoid introducing microservices only because the application is growing.

A well-designed modular monolith is often a better starting point.

---

# 8. Database Selection

Database selection is based on data structure, query patterns, consistency requirements, transaction requirements, scale, and operational capabilities.

## 8.1 Database categories

| Database type | Examples | Suitable workloads |
|---|---|---|
| Relational | PostgreSQL, MySQL | Structured data and transactions |
| Document | MongoDB | Flexible document structures |
| Key-value | Redis, DynamoDB | Fast key-based access |
| Wide-column | Cassandra | Large distributed write workloads |
| Graph | Neo4j | Relationship-heavy queries |
| Search engine | Elasticsearch, OpenSearch | Full-text search and analytics |
| Time-series | InfluxDB, TimescaleDB | Time-based metrics |

## 8.2 Database decision criteria

### 1. Data model

Is the data relational, document-oriented, key-value, graph-based, or time-series?

### 2. Query patterns

Do you need:
- Complex joins?
- Full-text search?
- Graph traversal?
- Fast key lookup?
- Time-range aggregation?

### 3. Consistency

Do you need strong transactional consistency or can you tolerate eventual consistency?

### 4. Scale

What are the expected:
- Read requests per second?
- Write requests per second?
- Data volume?
- Growth rate?

### 5. Transactions

Do you need ACID transactions across multiple records?

### 6. Operations

Consider:
- Backup and restore.
- Replication.
- Failover.
- Monitoring.
- Maintenance.
- Team expertise.

## 8.3 Example: Enterprise GRC platform

A practical database design:

| Data | Storage choice | Reason |
|---|---|---|
| Users and roles | PostgreSQL | Relational integrity |
| Compliance controls | PostgreSQL | Structured business records |
| Audit events | Kafka + durable storage | Event processing and retention |
| Dashboard cache | Redis | Fast reads |
| Network topology relationships | Neo4j | Graph traversal |
| Large documents | AWS S3 | Object storage |

Do not automatically introduce every database type. Each additional datastore creates operational and data-consistency responsibilities.

## 8.4 SQL vs NoSQL decision

Choose relational databases when:
- Data relationships are important.
- Transactions are required.
- Schema and constraints matter.
- Complex queries and joins are common.

Choose NoSQL when:
- Access patterns fit its data model.
- Flexible schemas are useful.
- Distributed scale is important.
- The consistency model is acceptable.

---

# 9. Migration Strategy

Migration strategy describes how an existing system moves to a new architecture, database, platform, or technology without unacceptable business disruption.

Examples:
- Monolith to microservices.
- On-premises to AWS.
- MySQL to PostgreSQL.
- Legacy application to Spring Boot.
- Synchronous integration to Kafka-based events.

## 9.1 Common migration strategies

### 1. Big Bang Migration

Replace the old system with the new system in one major cutover.

```text
Old System  --------X
                    |
                    v
               New System
```

Advantages:
- Straightforward target architecture.
- No prolonged dual-system operation.

Disadvantages:
- High migration risk.
- Difficult rollback.
- Requires extensive validation.

Suitable only when the migration scope and risk are manageable.

### 2. Strangler Pattern

Gradually replace parts of a legacy application with new services.

```text
                 Users
                   |
                   v
              API Gateway
                   |
          +--------+--------+
          |                 |
          v                 v
      New Service       Legacy System
          |                 |
          v                 v
      New Database     Legacy Database
```

As functionality migrates, the legacy system becomes smaller until it can be retired.

Advantages:
- Incremental delivery.
- Lower cutover risk.
- Easier validation.
- Allows gradual modernization.

### 3. Parallel Run

Run old and new systems simultaneously and compare results.

Example:
- Legacy reporting engine generates a compliance report.
- New reporting engine generates the same report.
- Results are compared before switching users.

Advantages:
- Builds confidence.
- Detects calculation differences.
- Reduces cutover risk.

Disadvantages:
- Increased infrastructure cost.
- Data synchronization complexity.

### 4. Blue-Green Deployment

Maintain two production environments.

```text
             Load Balancer
                   |
             Active: Blue
                   |
              Deployment
                   |
              Green Ready
```

After validation, traffic switches from Blue to Green.

Rollback can be fast if the old environment remains healthy and compatible.

### 5. Canary Deployment

Release the new version to a small percentage of traffic first.

```text
              Incoming Traffic
                     |
              Traffic Router
                     |
          +----------+----------+
          |                     |
          v                     v
      Old Version           New Version
        95%                    5%
```

Gradually increase traffic after observing errors, latency, and business metrics.

## 9.2 Migration comparison

| Strategy | Approach | Risk profile |
|---|---|---|
| Big Bang | Replace everything at once | High |
| Strangler | Replace incrementally | Usually lower |
| Parallel Run | Compare old and new | Higher temporary cost |
| Blue-Green | Switch between environments | Fast rollback if compatible |
| Canary | Gradually increase traffic | Controlled exposure |

## 9.3 Database migration best practices

1. Understand the existing schema.
2. Identify dependencies and data ownership.
3. Take backups.
4. Define data validation rules.
5. Use backward-compatible schema changes.
6. Migrate data in batches where appropriate.
7. Validate row counts and business aggregates.
8. Monitor application errors and latency.
9. Maintain a rollback or recovery plan.
10. Retire old components only after validation.

## 9.4 Expand-and-contract database migration

This is a safe pattern for evolving database schemas while old and new application versions coexist.

Example: Rename `customer_name` to `full_name`.

**Expand:**
- Add `full_name`.
- Keep `customer_name`.
- Update the application to write both fields if necessary.

**Migrate:**
- Backfill old records.
- Validate values.

**Contract:**
- Switch all reads to `full_name`.
- Stop writing `customer_name`.
- Remove the old column after compatibility is confirmed.

This avoids breaking older application versions during rolling deployments.

---

# 10. Technical Debt

Technical debt is the future maintenance cost created by choosing a shortcut or suboptimal implementation today.

It is not always bad. Sometimes a deliberate shortcut is justified to meet a deadline, provided the team understands and manages the consequences.

## 10.1 Types of technical debt

| Type | Example |
|---|---|
| Code debt | Duplicate code and complex methods |
| Architecture debt | Tightly coupled modules |
| Database debt | Missing indexes or poor schema |
| Testing debt | Insufficient automated tests |
| Infrastructure debt | Manual deployments |
| Security debt | Outdated libraries or weak controls |
| Documentation debt | Missing architecture and API documentation |
| Operational debt | Missing alerts and dashboards |

## 10.2 Example

Suppose a Spring Boot application has five services that contain duplicate authentication logic.

Initially, developers copied the code to finish implementation quickly.

Later, a security change requires updating all five services.

This creates:
- Repeated implementation effort.
- Inconsistent behavior.
- Higher defect probability.
- More maintenance cost.

A better design may use a shared security library or a centralized identity provider, depending on the system boundaries.

## 10.3 Managing technical debt

1. Identify and document debt.
2. Measure its business impact.
3. Prioritize high-risk debt.
4. Allocate engineering capacity for remediation.
5. Add tests before refactoring.
6. Refactor incrementally.
7. Monitor whether maintenance effort improves.

## 10.4 Prioritization framework

Consider:

- Business impact.
- Security risk.
- Production incident frequency.
- Developer productivity.
- Cost of future change.
- Probability of failure.

A simple prioritization example:

| Debt | Impact | Priority |
|---|---|---|
| Exposed secrets in source code | Critical security risk | Immediate |
| Missing index on heavily used query | High production impact | High |
| Duplicate service logic | Maintenance burden | Medium |
| Inconsistent variable naming | Low immediate impact | Low |

## 10.5 Technical debt vs refactoring

| Technical debt | Refactoring |
|---|---|
| Existing design or implementation compromise | Improving internal structure |
| May increase future maintenance cost | Often reduces maintenance cost |
| Can be deliberate or accidental | Usually an intentional improvement |
| Should be tracked | Can be used to repay debt |

**Interview point:** Do not blindly rewrite an entire application to remove technical debt. Prioritize based on business risk and measurable improvement.

---

# 11. Evolutionary Architecture

Evolutionary architecture is an approach in which architecture is designed to evolve safely as business requirements, technology, and scale change.

Instead of assuming that the initial architecture will remain correct forever, the system is built with controlled change in mind.

## 11.1 Why is it needed?

Business requirements change.

For example, an enterprise governance platform may initially support:
- Compliance controls.
- Manual audit workflows.
- Basic reporting.

Later, it may need:
- AI-assisted compliance analysis.
- Real-time Kafka events.
- External integrations.
- Multi-region deployment.
- Advanced analytics.

An architecture that cannot accommodate change becomes expensive to maintain.

## 11.2 Principles

### 1. Modularity

Separate business capabilities into independent modules with clear boundaries.

### 2. Loose coupling

Avoid unnecessary dependencies between components.

### 3. High cohesion

Keep closely related responsibilities together.

### 4. Automation

Automate:
- Build and deployment.
- Testing.
- Infrastructure provisioning.
- Database migrations.
- Monitoring.

### 5. Backward compatibility

Avoid breaking existing consumers when changing APIs or event schemas.

### 6. Observability

Use metrics, logs, and distributed tracing to understand system behavior.

### 7. Incremental evolution

Make small, reversible changes rather than risky large rewrites.

## 11.3 Fitness functions

An architectural fitness function is an automated or repeatable check that verifies whether an architecture continues to satisfy important constraints.

Examples:

| Architecture quality | Fitness function |
|---|---|
| API performance | p95 latency below 300 ms |
| Availability | Monthly availability meets target |
| Security | No critical dependency vulnerabilities |
| Modularity | No forbidden module dependencies |
| Code quality | Automated static analysis thresholds |
| Scalability | Load test supports expected peak traffic |
| Compatibility | API contract tests pass |

Thresholds should come from business requirements, not arbitrary numbers.

## 11.4 Example: Evolving a monolith

Initial architecture:

```text
React UI
   |
   v
Spring Boot Modular Monolith
   |
   v
PostgreSQL
```

As requirements grow:

**Phase 1:** Improve module boundaries and database performance.

**Phase 2:** Introduce asynchronous processing using Kafka.

**Phase 3:** Extract notification processing into an independent service.

**Phase 4:** Extract reporting into a separately scalable service.

**Phase 5:** Introduce additional resilience and multi-region capabilities if business needs justify them.

The architecture evolves gradually without requiring an immediate complete rewrite.

## 11.5 Evolutionary vs traditional architecture

| Traditional fixed approach | Evolutionary architecture |
|---|---|
| Assumes architecture is mostly stable | Assumes architecture will change |
| Large upfront design | Iterative architectural decisions |
| Major redesigns may be required | Incremental changes |
| Quality may be checked late | Continuous fitness checks |
| Higher risk of big migrations | Smaller controlled migrations |

---

# 12. Practical Architecture Decision Framework

When facing an architecture problem in an interview or real project, follow this framework.

## Step 1: Understand the business requirements

Identify:
- Functional requirements.
- Non-functional requirements.
- Expected traffic.
- Data volume.
- Availability targets.
- Security and compliance requirements.
- Budget constraints.

## Step 2: Identify constraints

Examples:
- Existing Java/Spring Boot ecosystem.
- Existing AWS infrastructure.
- Limited engineering team.
- Legacy database dependencies.
- Regulatory requirements.
- Fixed delivery deadline.

## Step 3: Identify alternatives

Do not jump to the first technology.

Example: For asynchronous communication, evaluate:
- Kafka.
- RabbitMQ.
- Cloud-managed queues.
- Database-backed processing.

## Step 4: Evaluate trade-offs

Compare:
- Performance.
- Reliability.
- Consistency.
- Cost.
- Complexity.
- Security.
- Maintainability.

## Step 5: Make and document the decision

Record:
- Context.
- Selected solution.
- Alternatives.
- Reasons.
- Consequences.
- Risks.

## Step 6: Validate the decision

Use:
- Proof of concept.
- Load testing.
- Security testing.
- Failure testing.
- Operational readiness checks.

## Step 7: Revisit when necessary

A decision may be correct today but unsuitable after the system or business changes.

---

# 13. Real-World Scenario: Enterprise GRC / Control Tower Platform

Consider an enterprise Telecom Governance and Control Tower platform.

The platform manages:
- Compliance controls.
- Network operational metrics.
- Audit workflows.
- User permissions.
- Enterprise dashboards.
- External system integrations.
- AI-assisted analysis.

## 13.1 Initial requirements

| Requirement | Architecture implication |
|---|---|
| Multiple business modules | Modular architecture |
| Transactional compliance data | Relational database |
| High-volume operational events | Kafka |
| Fast dashboard reads | Redis and optimized queries |
| Large file storage | AWS S3 |
| Independent downstream processing | Asynchronous messaging |
| External integrations | REST APIs and adapters |
| Auditability | Immutable or append-oriented audit records |
| Availability | Redundancy and failover |
| AI-assisted search | Embeddings and vector search |

## 13.2 Possible architecture

```text
                    React UI
                       |
                       v
                  API Gateway
                       |
                       v
                Spring Boot APIs
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
  Control Service  Audit Service  Metrics Service
        |              |              |
        v              v              v
    PostgreSQL     Audit Store     PostgreSQL
        |
        +-----------> Redis
        |
        +-----------> Kafka
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
          Reporting   Notification   Analytics
           Service      Service       Service

        AWS S3: Documents and exports

        Vector Database: Semantic search

        Prometheus + Grafana + OpenTelemetry:
                    Observability
```

This is a possible architecture, not a mandatory design. The actual service boundaries and datastore choices should follow domain ownership and workload requirements.

## 13.3 Important decisions and reasoning

| Decision | Choice | Reason |
|---|---|---|
| Application structure | Modular Spring Boot services | Clear business boundaries |
| Main database | PostgreSQL | Transactional business data |
| Messaging | Kafka | Durable asynchronous event processing |
| Cache | Redis | Faster dashboard reads |
| File storage | S3 | Scalable object storage |
| Integration | REST + Kafka | Request-response and asynchronous workflows |
| Security | OAuth2/JWT and RBAC | Authentication and authorization |
| Deployment | Kubernetes | Container orchestration and scaling |
| Monitoring | Prometheus/Grafana | Operational visibility |
| AI search | RAG architecture | Semantic retrieval over enterprise data |

## 13.4 Example ADR decisions

**ADR 1:** Use PostgreSQL for compliance control records.

Reason: Relational data, transactions, constraints, and reporting requirements.

**ADR 2:** Use Kafka for downstream event processing.

Reason: Multiple independent consumers, durable events, and replay requirements.

**ADR 3:** Use Redis for frequently accessed dashboard data.

Reason: Reduce repeated database reads and improve response latency.

**ADR 4:** Store documents in S3.

Reason: Object storage is more suitable than storing large document binaries directly in relational tables.

**ADR 5:** Introduce microservices only where independent deployment and scaling provide measurable value.

Reason: Avoid unnecessary distributed-system complexity.

---

# 14. Common Architecture Trade-offs: Quick Comparison

| Decision | Option A | Option B | Main consideration |
|---|---|---|---|
| Application architecture | Monolith | Microservices | Complexity vs independent deployment |
| Communication | Synchronous | Asynchronous | Immediate response vs decoupling |
| Database | SQL | NoSQL | Transactions and relationships vs data-model fit |
| Consistency | Strong | Eventual | Correctness vs availability/latency trade-offs |
| Deployment | Blue-Green | Canary | Fast switching vs gradual exposure |
| Development | Build | Buy | Customization vs time to market |
| Infrastructure | Single region | Multi-region | Cost vs regional resilience |
| Performance | Compute scaling | Caching | Workload characteristics and cost |
| Migration | Big Bang | Strangler | Cutover risk vs incremental complexity |

---

# 15. SDE-2 Interview Questions and Answers

## Q1. What is an Architecture Decision Record?

An ADR is a document that records an important architectural decision, including its context, alternatives, selected approach, and consequences. It helps teams understand why the system was designed in a particular way.

## Q2. How do you select a technology for a project?

I first understand functional and non-functional requirements. Then I compare candidate technologies based on scalability, performance, reliability, security, cost, maintainability, operational complexity, and team expertise. For critical unknowns, I validate the choice using a proof of concept.

## Q3. How do you decide between build and buy?

I consider whether the capability is a business differentiator. If it requires unique business logic, building may be appropriate. If it is a standard capability available as a mature managed service or product, buying may reduce development and maintenance effort.

## Q4. How do you balance cost and performance?

I first measure the system and identify bottlenecks. Then I evaluate optimizations such as caching, database indexing, query optimization, autoscaling, and read replicas. I compare their performance benefits against infrastructure and operational costs.

## Q5. Explain CAP theorem.

CAP describes the trade-off between consistency and availability during a network partition in a distributed system. A system must decide whether to preserve consistency by rejecting or delaying some requests, or continue responding while potentially serving inconsistent data.

## Q6. When would you use eventual consistency?

I use eventual consistency when temporary stale data is acceptable. Examples include analytics dashboards, social media counters, search indexes, and asynchronous notifications.

## Q7. When would you use synchronous communication?

When the caller needs an immediate response, such as validating a request, checking permissions, or fetching account details.

## Q8. When would you use asynchronous communication?

When the operation can be processed independently, such as sending notifications, generating reports, processing audit events, or updating analytics.

## Q9. Why not always use microservices?

Microservices introduce network communication, distributed transactions, eventual consistency, monitoring requirements, and operational overhead. For smaller applications, a modular monolith may be simpler and more effective.

## Q10. What is the Strangler Pattern?

It is a migration strategy in which new functionality is gradually moved from a legacy system into new services. Traffic is routed between old and new implementations until the legacy system can be retired.

## Q11. What is technical debt?

Technical debt is the future maintenance cost introduced by shortcuts or suboptimal design decisions. It should be tracked and prioritized based on business impact, security risk, and maintenance cost.

## Q12. What is evolutionary architecture?

Evolutionary architecture is an approach that allows architecture to change incrementally as requirements evolve. It emphasizes modularity, automation, backward compatibility, observability, and architectural fitness functions.

## Q13. How would you choose between PostgreSQL and MongoDB?

I would choose PostgreSQL when relationships, joins, constraints, and transactional consistency are important. I would consider MongoDB when document-oriented data and flexible document structures better match the access patterns.

## Q14. What is a parallel run migration?

It means running the old and new implementations simultaneously and comparing their outputs before switching production traffic. It helps identify data or business logic differences.

## Q15. How do you prevent architecture decisions from becoming outdated?

I document important decisions, define measurable architecture constraints, monitor system behavior, and revisit decisions when business requirements, traffic, technology, or operational constraints change.

## Q16. What is an architectural fitness function?

It is an automated or repeatable check that validates whether the system continues to meet an architectural quality requirement, such as performance, security, modularity, or compatibility.

## Q17. How would you migrate a monolith to microservices?

I would first identify business boundaries and dependencies. Then I would improve modularity, select a low-risk capability, extract it incrementally using the Strangler Pattern, establish communication and data ownership, and validate each stage before moving further functionality.

## Q18. How do you decide whether to introduce caching?

I examine read frequency, database load, latency requirements, data update frequency, and acceptable staleness. I introduce caching when it provides measurable benefits and define an invalidation or expiration strategy.

## Q19. How would you choose between Kafka and REST?

REST is suitable for immediate request-response communication. Kafka is suitable for durable asynchronous event distribution, replay, and multiple independent consumers. They solve different problems and can coexist.

## Q20. What makes a good architecture decision?

A good decision solves the business problem, satisfies important non-functional requirements, considers alternatives, makes trade-offs explicit, and remains understandable and maintainable as the system evolves.

---

# 16. Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| ADR | Records context, decision, alternatives, and consequences |
| Technology selection | Choose based on requirements and trade-offs |
| Build vs Buy | Custom differentiation vs standard capabilities |
| Cost vs performance | Measure first, optimize bottlenecks |
| CAP | Consistency vs availability during partition |
| Eventual consistency | Replicas converge over time |
| Synchronous | Request-response |
| Asynchronous | Decoupled background processing |
| Monolith | Single deployable application |
| Microservices | Independently deployable business services |
| Modular monolith | One deployment, strong internal boundaries |
| Database selection | Data model, queries, consistency, and scale |
| Strangler Pattern | Gradually replace legacy functionality |
| Blue-Green | Switch between two environments |
| Canary | Release gradually to a subset of traffic |
| Technical debt | Future cost of current compromises |
| Evolutionary architecture | Design for controlled change |
| Fitness function | Continuously validate architecture constraints |

---

# 17. SDE-2 Architecture Decision Checklist

Before proposing an architecture, ensure you can answer:

- [ ] What are the functional requirements?
- [ ] What are the non-functional requirements?
- [ ] What is the expected traffic and data volume?
- [ ] What are the latency and availability targets?
- [ ] What consistency guarantees are required?
- [ ] Which components need synchronous communication?
- [ ] Which components can communicate asynchronously?
- [ ] Should the application be a monolith, modular monolith, or microservices?
- [ ] Which database best fits the access patterns?
- [ ] What are the security and compliance requirements?
- [ ] What are the infrastructure and operational costs?
- [ ] What happens when a dependency fails?
- [ ] How will the architecture scale?
- [ ] How will the system be monitored?
- [ ] How will future migrations be handled?
- [ ] Have important decisions been documented in ADRs?
- [ ] Can the architecture evolve without a major rewrite?

---

# 18. How to Answer Architecture Decision Questions in Interviews

Use this simple structure:

**1. Requirement:** Explain the business or technical problem.

**2. Constraints:** Mention traffic, latency, consistency, cost, security, and team constraints.

**3. Alternatives:** Identify two or three reasonable solutions.

**4. Decision:** Explain which approach you selected.

**5. Trade-offs:** Explain what you gain and what complexity you accept.

**6. Validation:** Explain how you would test and monitor the decision.

### Example interview answer

**Question: Why did you choose Kafka instead of REST for downstream processing?**

"In our enterprise platform, when a compliance control is updated, multiple downstream components need to process that change independently.

If we use synchronous REST calls, the control service becomes dependent on the availability and response time of all downstream services.

So I would use Kafka for asynchronous event distribution. The control service publishes a control-updated event, and independent consumers process it for reporting, audit, and notifications.

This improves decoupling and allows consumers to scale independently. However, it introduces eventual consistency and duplicate-processing risks, so I would implement idempotent consumers, retry handling, dead-letter topics, and consumer-lag monitoring."

**The key SDE-2 expectation:** Explain not only what you chose, but why you chose it, what alternatives you considered, and what trade-offs you accepted.
