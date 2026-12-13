# 12.1 Workflow Fundamentals

## 1. Introduction to Workflow Engineering

Workflow engineering is the process of designing, executing, monitoring, and managing a sequence of tasks that together complete a business or technical process.

A workflow defines:

- What tasks need to execute.
- In which order tasks should execute.
- Which tasks depend on other tasks.
- When tasks should execute.
- What happens when a task fails.
- How execution state is maintained.
- When the entire workflow is considered complete.

### Real-world example

Consider a telecom data onboarding workflow.

When a new network device is onboarded, the system may need to:

1. Validate device information.
2. Fetch device configuration.
3. Transform the collected data.
4. Store data in AWS S3.
5. Update metadata in PostgreSQL.
6. Generate analytics.
7. Notify the responsible team.

```text
        Start Workflow
              |
              v
      Validate Device
              |
              v
      Fetch Configuration
              |
              v
       Transform Data
              |
              v
         Store in S3
              |
              v
      Update PostgreSQL
              |
              v
       Generate Analytics
              |
              v
       Send Notification
              |
              v
        Workflow Complete
```

Instead of implementing this entire process as one large method, workflow orchestration allows us to manage each step independently.

### Common workflow technologies

| Technology | Primary purpose |
|---|---|
| Apache Airflow | Workflow orchestration, especially data pipelines |
| Spring Batch | Enterprise batch processing |
| Temporal | Durable execution of application workflows |
| AWS Step Functions | Cloud-native workflow orchestration |
| Apache NiFi | Data flow automation |
| Apache Flink | Distributed stream processing |
| Apache Kafka | Event streaming and messaging |
| Quartz Scheduler | Java task scheduling |
| Kubernetes CronJob | Scheduled container execution |

---

## 2. Workflow Orchestration vs Scheduling

These concepts are related but solve different problems.

### What is scheduling?

Scheduling determines **when a task or process should execute**.

Examples:

- Execute a report every day at midnight.
- Run a database backup every Sunday.
- Generate monthly compliance reports on the first day of each month.
- Execute a cleanup job every 30 minutes.

A scheduler primarily manages execution time and triggering.

### What is workflow orchestration?

Workflow orchestration manages **how multiple tasks execute together**, including dependencies, execution order, state, retries, failures, and recovery.

Example:

```text
Task A: Fetch Data
       |
       v
Task B: Validate Data
       |
       v
Task C: Transform Data
       |
       v
Task D: Store Data
       |
       v
Task E: Generate Report
```

The orchestrator ensures that Task B executes only after Task A succeeds.

### Comparison

| Feature | Scheduling | Workflow orchestration |
|---|---|---|
| Main responsibility | When to execute | How tasks execute together |
| Task dependencies | Usually limited | Explicitly managed |
| Execution order | Often simple | Managed through dependencies |
| Retry management | Depends on scheduler | Usually workflow-level |
| State management | Often basic | Tracks workflow and task state |
| Failure handling | Task-level | Workflow-level and task-level |
| Parallel execution | May be supported | Commonly supported |
| Recovery | Often manual or task-specific | Can resume or retry according to workflow design |
| Example | Quartz, Cron | Airflow, Temporal, Step Functions |

### Example using Spring Boot and Quartz

Suppose we want to generate a daily compliance report at midnight.

Quartz handles scheduling:

```java
@Component
public class ComplianceReportJob
        implements Job {

    @Override
    public void execute(JobExecutionContext context) {

        System.out.println(
            "Generating compliance report"
        );

    }
}
```

A cron trigger determines when the job executes.

However, if report generation requires multiple dependent tasks, we need workflow-style coordination.

### Important interview distinction

A scheduler answers:

"When should this process start?"

A workflow orchestrator answers:

"What tasks should execute, in what order, and how should failures and state be handled?"

A workflow orchestrator may also include scheduling capabilities.

---

## 3. Batch vs Streaming Processing

Batch and streaming are two major data-processing models.

### Batch processing

Batch processing collects data and processes it in groups at scheduled or triggered intervals.

Example:

A telecom company collects network performance metrics throughout the day and generates an analytics report every night.

```text
Network Metrics
       |
       v
   Collect Data
       |
       v
   Store Records
       |
       v
 Scheduled Batch Job
       |
       v
 Process 1 Million Records
       |
       v
 Generate Report
```

Characteristics:

- Processes a finite or bounded dataset.
- Often runs periodically.
- Suitable for large-volume processing.
- Can optimize throughput.
- Results may not be immediately available.

Examples:

- Monthly billing.
- Daily compliance reports.
- Data warehouse loading.
- Historical data migration.
- Database cleanup.

### Streaming processing

Streaming processing continuously processes events as they arrive.

Example:

A network monitoring system receives device health events continuously and identifies failures immediately.

```text
Network Devices
       |
       v
 Kafka Topic
       |
       v
 Stream Processor
       |
       v
 Detect Device Failure
       |
       v
 Generate Alert
```

Characteristics:

- Processes continuously arriving events.
- Typically works with unbounded data streams.
- Supports low-latency processing.
- Handles continuous event flow.
- Requires attention to ordering, late events, and state management.

Examples:

- Fraud detection.
- Real-time monitoring.
- Transaction tracking.
- Device failure detection.
- Live dashboards.

### Batch vs streaming comparison

| Feature | Batch | Streaming |
|---|---|---|
| Processing | Groups of records | Continuous events |
| Data | Bounded input | Usually unbounded input |
| Execution | Periodic or triggered | Continuous |
| Latency | Usually higher | Usually lower |
| Throughput | Often optimized for large batches | Optimized for continuous processing |
| Failure recovery | Restart or recover a batch | Checkpoints, offsets, state recovery |
| Example | Spring Batch | Kafka Streams, Flink |

### Micro-batch processing

Micro-batch processing groups incoming events into small batches and processes them frequently.

For example:

```text
Events arrive continuously
          |
          v
Collect for 5 seconds
          |
          v
Process collected events
          |
          v
Repeat
```

It provides a compromise between traditional batch processing and event-by-event streaming.

### Spring Batch vs Kafka Streams

| Spring Batch | Kafka Streams |
|---|---|
| Batch processing framework | Stream processing library |
| Processes bounded jobs | Processes continuous event streams |
| Uses jobs and steps | Uses stream-processing topologies |
| Supports restartable batch execution | Supports stateful stream processing |
| Suitable for ETL and scheduled jobs | Suitable for real-time event processing |

**Interview point:** Kafka is an event streaming platform. It does not automatically provide every feature of a workflow orchestrator. A Kafka consumer processing events is not necessarily a complete workflow engine.

---

## 4. DAG Fundamentals

DAG stands for Directed Acyclic Graph.

A DAG represents tasks and their dependencies.

It consists of:

- Nodes: Individual tasks.
- Directed edges: Dependency relationships.
- Acyclic structure: No circular dependency is allowed.

### Example

Suppose we have a data processing workflow.

```text
             Start
               |
               v
          Fetch Data
               |
               v
         Validate Data
               |
          +----+----+
          |         |
          v         v
     Transform A  Transform B
          |         |
          +----+----+
               |
               v
          Merge Data
               |
               v
         Generate Report
```

Here:

- `Fetch Data` must finish before validation.
- `Validate Data` must finish before either transformation.
- Transform A and Transform B can run in parallel.
- `Merge Data` waits for both transformations.
- Report generation runs after merging.

### Why is it called directed?

The arrows represent the direction of execution dependencies.

For example:

```text
Fetch Data ---> Validate Data
```

This means validation depends on fetching data.

### Why is it called acyclic?

A cycle would create a circular dependency.

Invalid example:

```text
Task A ---> Task B
   ^          |
   |          v
   +------- Task C
```

Task A depends indirectly on itself through B and C.

A valid workflow must not contain such a dependency cycle.

### DAG properties

1. A task can have multiple upstream dependencies.
2. A task can have multiple downstream dependencies.
3. Independent tasks can execute in parallel.
4. A task becomes eligible when its dependencies satisfy the configured execution rules.
5. A DAG must not contain cycles.

### Topological ordering

Topological sorting determines a valid task execution order that respects dependencies.

Example:

```text
A ---> C
B ---> C
C ---> D
```

Possible execution order:

```text
A, B, C, D
```

Another valid order:

```text
B, A, C, D
```

A and B can execute in either order because neither depends on the other.

### Practical use cases

- ETL pipelines.
- Data engineering.
- CI/CD pipelines.
- ML model training pipelines.
- Microservice business workflows.
- Report generation.
- Infrastructure provisioning.

---

## 5. Tasks and Dependencies

A task is an individual unit of work inside a workflow.

Examples:

- Download a file.
- Validate a request.
- Execute a SQL query.
- Call an external API.
- Transform a dataset.
- Publish a Kafka event.
- Generate a report.

### Task dependency

A dependency determines whether a task can start.

Example:

```text
Task A: Download File
          |
          v
Task B: Validate File
          |
          v
Task C: Process File
```

Task B depends on Task A.

Task C depends on Task B.

### Types of dependencies

**1. Sequential dependency**

Tasks execute one after another.

```text
A ---> B ---> C
```

**2. Parallel dependency**

Independent tasks execute simultaneously.

```text
       +---> B
A -----|
       +---> C
```

**3. Join dependency**

A task waits for multiple tasks.

```text
A ----+
      |
      +----> C
      |
B ----+
```

**4. Conditional dependency**

The next task depends on a condition.

```text
        Validate Data
              |
              v
         Is Valid?
          /     \
        Yes      No
        |         |
        v         v
     Process    Reject
```

**5. Event-based dependency**

A task executes after receiving an event.

Example:

A report-generation workflow starts when a `DATA_UPLOAD_COMPLETED` event arrives in Kafka.

### Dependency management example

```java
public class WorkflowExample {

    public void executeWorkflow() {

        String file = downloadFile();

        validateFile(file);

        processFile(file);

        generateReport();
    }

    private String downloadFile() {
        return "data.csv";
    }

    private void validateFile(String file) {
        System.out.println("Validating " + file);
    }

    private void processFile(String file) {
        System.out.println("Processing " + file);
    }

    private void generateReport() {
        System.out.println("Generating report");
    }
}
```

This is a simple sequential implementation.

For large workflows, dependencies should be represented and managed by a workflow engine instead of hardcoding every execution path into one method.

---

## 6. Workflow State

Workflow state represents the current execution status of a workflow.

A workflow engine stores state so that it can determine:

- Which tasks have completed.
- Which tasks are currently running.
- Which tasks failed.
- Which tasks are waiting for dependencies.
- Whether the workflow can continue.
- Whether it can be restarted or resumed.

### Common workflow states

| State | Meaning |
|---|---|
| CREATED | Workflow has been created |
| SCHEDULED | Workflow is waiting for its scheduled execution |
| RUNNING | Workflow is executing |
| SUCCESS | Workflow completed successfully |
| FAILED | Workflow failed |
| CANCELLED | Workflow was cancelled |
| PAUSED | Workflow execution is paused |
| RETRYING | A failed task or workflow is being retried |
| TIMED_OUT | Execution exceeded the allowed time |

These are common conceptual states. Actual state names vary between workflow platforms.

### Workflow state transition

```text
       CREATED
           |
           v
       SCHEDULED
           |
           v
        RUNNING
           |
       +---+---+
       |       |
       v       v
    SUCCESS  FAILED
               |
               v
            RETRYING
               |
          +----+----+
          |         |
          v         v
       RUNNING   FAILED
```

A workflow engine controls which state transitions are valid.

### Why is state management important?

Consider a data onboarding workflow with five tasks.

```text
Task 1: Download Data       SUCCESS
Task 2: Validate Data       SUCCESS
Task 3: Transform Data      FAILED
Task 4: Upload to S3        PENDING
Task 5: Generate Report     PENDING
```

Without state persistence, restarting the application may force the system to execute everything again.

With durable workflow state, the system can potentially retry Task 3 without repeating successful tasks.

This depends on the workflow engine's recovery semantics and how tasks are designed.

### Workflow state vs application state

| Workflow state | Application state |
|---|---|
| Tracks execution progress | Tracks business or application data |
| Example: Task 3 failed | Example: Device status is inactive |
| Managed by workflow engine | Managed by application/database |
| Controls execution decisions | Represents domain information |

---

## 7. Task Lifecycle

A task lifecycle describes the stages a task goes through during execution.

### Common task lifecycle

```text
          PENDING
              |
              v
           READY
              |
              v
          SCHEDULED
              |
              v
           RUNNING
              |
         +----+----+
         |         |
         v         v
      SUCCESS    FAILED
                    |
                    v
                 RETRYING
                    |
               +----+----+
               |         |
               v         v
            RUNNING   FAILED
```

### Lifecycle stages

**1. Pending**

The task exists but its dependencies are not yet satisfied.

**2. Ready**

All required dependencies have been satisfied, and the task is eligible to execute.

**3. Scheduled**

The task has been assigned for execution.

**4. Running**

The task is currently executing.

**5. Success**

The task completed successfully.

**6. Failed**

The task encountered an error and did not complete.

**7. Retrying**

The workflow engine is preparing or performing another execution attempt.

**8. Cancelled**

The task was stopped before successful completion.

### Task lifecycle example

A compliance report workflow:

```text
Download Data
      |
      v
Validate Data
      |
      v
Generate Report
      |
      v
Upload Report
```

Suppose report generation fails because the database is temporarily unavailable.

The task transitions:

```text
RUNNING
   |
   v
FAILED
   |
   v
RETRYING
   |
   v
RUNNING
   |
   v
SUCCESS
```

Previously completed tasks do not necessarily need to run again.

### Important distinction

Task state and workflow state are related but different.

A workflow may be `RUNNING` while some tasks are `SUCCESS`, some are `RUNNING`, and others are `PENDING`.

---

## 8. Dependency Management

Dependency management ensures that tasks execute only when their required conditions are satisfied.

### Example

A monthly compliance report requires:

- Device metrics.
- Control status.
- Audit records.

These three datasets can be collected independently.

```text
       Fetch Device Metrics
               |
               |
       Fetch Control Status
               |
               +------> Generate Report
               |
       Fetch Audit Records
```

A more accurate DAG:

```text
       +--------------------+
       | Fetch Device Data  |
       +--------------------+
                 |
       +--------------------+
       | Fetch Control Data |
       +--------------------+
                 |
       +--------------------+
       | Fetch Audit Data   |
       +--------------------+
                 |
                 v
         Generate Report
```

All three fetch operations must finish before report generation begins.

### Dependency types

| Dependency | Explanation |
|---|---|
| Task dependency | One task waits for another task |
| Data dependency | One task requires another task's output |
| Time dependency | A task waits for a specified time |
| Event dependency | A task waits for an event |
| External dependency | A task waits for another system or process |
| Conditional dependency | A task executes only when a condition is satisfied |

### Dependency failure handling

Suppose Task A fails and Task B depends on Task A.

The workflow engine must determine whether Task B should:

- Remain pending.
- Be marked skipped.
- Be cancelled.
- Execute through a configured failure path.
- Run after Task A succeeds on retry.

This behavior depends on the workflow engine's dependency and failure policies.

### Best practices

1. Keep task dependencies explicit.
2. Avoid unnecessary dependencies.
3. Run independent tasks in parallel.
4. Avoid circular dependencies.
5. Define failure behavior for each dependency.
6. Pass task outputs through controlled interfaces.
7. Avoid sharing mutable in-memory state between distributed tasks.

---

## 9. Scheduling

Scheduling determines when a workflow or task should execute.

### Common scheduling approaches

**1. Time-based scheduling**

Execute at a specific time.

Example: Every day at midnight.

**2. Interval-based scheduling**

Execute at fixed intervals.

Example: Every 15 minutes.

**3. Cron-based scheduling**

Execute according to a cron expression.

Example:

```text
0 0 * * *
```

This commonly means every day at midnight in five-field cron syntax.

Be careful: cron field formats differ across platforms. Some schedulers use six or seven fields.

**4. Event-based scheduling**

Execute after receiving an event.

Example:

A data pipeline starts when a new file is uploaded to S3.

**5. Dependency-based scheduling**

Execute when upstream tasks complete.

Example:

Generate a report after all data collection tasks succeed.

### Cron expression examples

| Expression | Meaning in five-field cron |
|---|---|
| `0 0 * * *` | Every day at midnight |
| `0 2 * * *` | Every day at 2 AM |
| `*/15 * * * *` | Every 15 minutes |
| `0 9 * * 1` | Every Monday at 9 AM |
| `0 0 1 * *` | First day of every month at midnight |

### Scheduling using Spring Scheduler

Spring Boot provides scheduling support through `@Scheduled`.

Enable scheduling:

```java
@Configuration
@EnableScheduling
public class SchedulerConfig {
}
```

Daily job:

```java
@Component
public class ComplianceScheduler {

    @Scheduled(cron = "0 0 0 * * *")
    public void generateDailyReport() {

        System.out.println(
            "Generating daily compliance report"
        );

    }
}
```

Spring's `@Scheduled` uses a six-field cron expression by default, including seconds.

### Fixed-rate scheduling

```java
@Scheduled(fixedRate = 5000)
public void executeTask() {

    System.out.println("Executing task");

}
```

Runs approximately every five seconds, measured between successive invocation start times.

### Fixed-delay scheduling

```java
@Scheduled(fixedDelay = 5000)
public void executeTask() {

    System.out.println("Executing task");

}
```

Waits five seconds after the previous execution completes before starting the next execution.

### Fixed rate vs fixed delay

| Feature | Fixed rate | Fixed delay |
|---|---|---|
| Timing basis | Between invocation starts | After previous completion |
| Use case | Periodic polling | Cleanup and sequential jobs |
| Overlap | Depends on scheduler configuration and execution setup | Normally avoids overlap for the same scheduled execution |
| Example | Poll every 5 seconds | Wait 5 seconds after cleanup |

### Distributed scheduling problem

Suppose a Spring Boot application runs on three instances.

```text
Instance 1 ---> Scheduler
Instance 2 ---> Scheduler
Instance 3 ---> Scheduler
```

If all three instances execute the same scheduled job, duplicate processing can occur.

Solutions include:

- Distributed scheduler or workflow orchestrator.
- ShedLock for distributed locking around scheduled jobs.
- Quartz with a shared JDBC job store and clustered configuration.
- Kubernetes CronJob with suitable concurrency policies.

**Important:** A local Spring `@Scheduled` method is not automatically a cluster-wide singleton.

### Scheduling best practices

- Use the correct timezone.
- Handle daylight-saving transitions where relevant.
- Make scheduled jobs idempotent.
- Prevent duplicate executions where necessary.
- Monitor missed and delayed executions.
- Configure execution timeouts.
- Consider cluster-wide coordination.

---

## 10. Retries

A retry means executing a failed task again.

Retries help recover from temporary failures.

### Common retry scenarios

- Database connection timeout.
- Temporary API unavailability.
- Network interruption.
- HTTP 503 response.
- Temporary cloud storage failure.
- Kafka broker connectivity issue.

### Retry example

Suppose an application calls an external inventory API.

```text
Attempt 1
   |
   v
API Timeout
   |
   v
Retry 1
   |
   v
API Timeout
   |
   v
Retry 2
   |
   v
API Success
```

### Retry strategies

**1. Fixed delay**

Wait the same amount of time before every retry.

```text
Retry 1: Wait 2 seconds
Retry 2: Wait 2 seconds
Retry 3: Wait 2 seconds
```

**2. Exponential backoff**

Increase the delay after each failure.

```text
Retry 1: Wait 1 second
Retry 2: Wait 2 seconds
Retry 3: Wait 4 seconds
Retry 4: Wait 8 seconds
```

**3. Exponential backoff with jitter**

Add a random variation to retry delays.

This prevents many application instances from retrying at exactly the same time.

### Retry configuration in Spring Retry

A simplified example:

```java
@Service
public class InventoryService {

    @Retryable(
        retryFor = {
            ResourceAccessException.class
        },
        maxAttempts = 3,
        backoff = @Backoff(
            delay = 1000,
            multiplier = 2
        )
    )
    public void fetchInventory() {

        callExternalApi();

    }

    private void callExternalApi() {
        // External API call
    }

    @Recover
    public void recover(
            ResourceAccessException exception) {

        System.out.println(
            "All retry attempts failed"
        );

    }
}
```

This requires Spring Retry and the relevant dependency and enablement configuration for the Spring version being used.

### Important retry considerations

- Retry only failures that may recover.
- Avoid retrying invalid requests indefinitely.
- Set a maximum attempt count.
- Use backoff and jitter where appropriate.
- Make operations idempotent.
- Consider the total execution deadline.
- Avoid retry storms.
- Define what happens after retries are exhausted.

### Retry vs compensation

These are different concepts.

| Retry | Compensation |
|---|---|
| Re-executes a failed operation | Performs a corrective business action |
| Used for recoverable failures | Used to reverse or offset completed business work |
| Example: Retry payment gateway call after timeout | Refund a successful payment if a later order step fails |

---

## 11. Timeouts

A timeout defines the maximum duration an operation is allowed to take.

Without timeouts, a task may wait indefinitely for an unavailable dependency.

### Example

A workflow calls an external device-management API.

Expected response time: 2 seconds.

Configured timeout: 5 seconds.

If the API does not respond within five seconds, the task is considered timed out.

```text
Workflow Task Starts
        |
        v
Call External API
        |
        v
Wait for Response
        |
   +----+----+
   |         |
Success    Timeout
   |         |
   v         v
Continue   Retry or Fail
```

### Types of timeouts

| Timeout | Purpose |
|---|---|
| Connection timeout | Maximum time to establish a connection |
| Read timeout | Maximum time waiting for response data |
| Request timeout | Maximum time allowed for a request |
| Task timeout | Maximum execution time for one workflow task |
| Workflow timeout | Maximum duration for the entire workflow |
| Database query timeout | Maximum time allowed for a database query |
| Lock timeout | Maximum time waiting to acquire a lock |

### Why are timeouts important?

1. Prevent indefinite waiting.
2. Protect application threads.
3. Limit resource consumption.
4. Prevent cascading failures.
5. Make failure handling predictable.
6. Allow retry or fallback decisions.

### Timeout vs retry

| Timeout | Retry |
|---|---|
| Limits how long an operation waits | Repeats an operation after failure |
| Controls execution duration | Controls repeated attempts |
| Example: API call timeout after 3 seconds | Retry failed API call up to 3 times |

### Timeout and retry combined

Suppose:

- API timeout = 3 seconds.
- Maximum attempts = 3.
- Backoff = 1 second between attempts.

Worst-case execution time is approximately:

```text
3 seconds + 1 second
+ 3 seconds + 1 second
+ 3 seconds

= 11 seconds
```

Actual elapsed time depends on the retry implementation, backoff policy, connection behavior, and where timeouts are enforced.

### Timeout hierarchy

In distributed systems, timeout values should be coordinated.

Example:

```text
API Gateway Timeout       = 15 seconds
Application Request       = 12 seconds
Workflow Task Timeout     = 10 seconds
External API Timeout      = 3 seconds
```

The inner operation should generally have a shorter deadline than the enclosing operation, leaving time for error handling and response delivery.

A timeout at one layer does not guarantee that work has stopped at another layer. Cancellation and propagation need to be designed explicitly.

---

## 12. Workflow Engineering with Spring Boot

Spring Boot applications can implement simple workflows using service classes, scheduled jobs, asynchronous execution, and database-backed state.

For more complex workflows, dedicated orchestration platforms are usually better.

### Simple workflow example

```java
@Service
@RequiredArgsConstructor
public class DeviceOnboardingWorkflow {

    private final DeviceService deviceService;

    private final ConfigurationService configurationService;

    private final StorageService storageService;

    public void execute(String deviceId) {

        // Task 1: Validate device
        deviceService.validate(deviceId);

        // Task 2: Fetch configuration
        String configuration =
            configurationService.fetch(deviceId);

        // Task 3: Store configuration
        storageService.store(
            deviceId,
            configuration
        );

        // Task 4: Update onboarding status
        deviceService.markCompleted(deviceId);
    }
}
```

This is a simple sequential workflow implemented in application code.

### Why is this not a complete workflow engine?

It does not inherently provide:

- Durable workflow state.
- Task-level execution history.
- Distributed execution.
- Automatic retry policies.
- Task dependency graphs.
- Workflow recovery after application restart.
- Workflow visualization.
- Cluster-wide scheduling.
- Long-running workflow management.

These capabilities need to be implemented or provided by a workflow platform.

### Workflow implementation options

| Requirement | Suitable technology |
|---|---|
| Simple scheduled Java job | Spring Scheduler |
| Persistent and clustered scheduling | Quartz |
| Database-oriented batch processing | Spring Batch |
| Complex data pipelines | Apache Airflow |
| Durable application workflows | Temporal |
| AWS-native workflow orchestration | AWS Step Functions |
| Continuous event processing | Kafka Streams or Apache Flink |

---

## 13. Workflow Reliability and Production Best Practices

A production workflow should be designed to recover from failures without creating inconsistent business data.

### 1. Idempotency

A task should be safe to execute more than once.

Example:

If a report-generation task is retried, it should not create duplicate reports for the same business period.

Use:

- Idempotency keys.
- Unique database constraints.
- Deduplication records.
- Deterministic task identifiers.

### 2. Durable state

Persist workflow and task execution state.

Do not depend only on in-memory variables for long-running workflows.

### 3. Bounded retries

Set maximum retry attempts and an explicit failure path.

### 4. Timeouts

Configure timeouts for external APIs, database queries, individual tasks, and overall workflows.

### 5. Observability

Track:

- Workflow execution status.
- Task execution status.
- Task duration.
- Retry count.
- Timeout count.
- Failure rate.
- Workflow completion time.
- Queue or scheduling delay.

### 6. Compensation

For workflows that perform multiple business operations, define how to compensate for already completed steps when a later step fails.

Example:

```text
Reserve Inventory
       |
       v
Charge Payment
       |
       v
Create Shipment
       |
       v
Shipment Creation Fails
       |
       v
Refund Payment
       |
       v
Release Inventory
```

### 7. Avoid long-running synchronous requests

For workflows that take minutes or hours, return a workflow ID to the caller and expose an API to check execution status.

Example:

```http
POST /api/onboarding-workflows
```

Response:

```json
{
  "workflowId": "WF-1001",
  "status": "RUNNING"
}
```

The client can check:

```http
GET /api/onboarding-workflows/WF-1001
```

### 8. Separate orchestration from business logic

The workflow engine should coordinate tasks.

Individual services should own their business operations.

This improves maintainability, testing, and reuse.

---

## 14. Workflow Fundamentals Interview Questions

### Q1. What is workflow orchestration?

Workflow orchestration is the coordination of multiple tasks according to dependencies, execution order, state, and failure-handling rules.

### Q2. What is the difference between workflow orchestration and scheduling?

Scheduling determines when execution starts. Orchestration manages how multiple tasks execute, including dependencies, retries, state, and recovery.

### Q3. What is a DAG?

A DAG is a Directed Acyclic Graph. It represents tasks as nodes and dependencies as directed edges without circular dependencies.

### Q4. Why must a workflow DAG be acyclic?

A cycle creates circular dependencies. Tasks in that cycle may wait indefinitely for each other, preventing valid execution.

### Q5. What is a task dependency?

It defines a relationship in which one task must satisfy a condition, usually successful completion, before another task can execute.

### Q6. What is parallel execution in a workflow?

Independent tasks execute simultaneously when their dependencies allow it.

### Q7. What is workflow state?

Workflow state represents the current execution status and progress of a workflow, including completed, running, failed, and pending tasks.

### Q8. What is the difference between workflow state and task state?

Workflow state represents the overall process. Task state represents the status of an individual unit of work.

### Q9. What is the difference between batch and streaming?

Batch processing handles groups of records, usually periodically. Streaming continuously processes events as they arrive.

### Q10. What is a retry?

A retry executes a failed task again, usually to recover from a temporary failure.

### Q11. What is exponential backoff?

It increases the delay between retry attempts, reducing pressure on temporarily unavailable systems.

### Q12. Why is jitter used in retry mechanisms?

Jitter randomizes retry timing so that multiple application instances do not retry simultaneously.

### Q13. What is a task timeout?

It is the maximum allowed execution duration for an individual task.

### Q14. What is the difference between timeout and retry?

Timeout limits the waiting or execution duration. Retry repeats an operation after a failure.

### Q15. What happens when a workflow task fails?

Depending on the configured policy, the workflow engine may retry it, mark it failed, skip dependent tasks, execute a failure path, or trigger compensation.

### Q16. How do you prevent duplicate workflow execution?

Use idempotency keys, unique constraints, distributed coordination, and workflow execution identifiers.

### Q17. What is the difference between Spring Scheduler and Spring Batch?

Spring Scheduler triggers tasks based on time. Spring Batch provides structured batch processing with jobs, steps, chunk processing, execution metadata, and restart support.

### Q18. When would you use Temporal instead of a simple Spring Boot workflow?

Temporal is useful for durable, long-running application workflows that require persistent execution state, retries, timers, recovery, and coordination across services.

### Q19. Can a workflow execute tasks in parallel?

Yes. Independent tasks can execute concurrently, while dependent tasks wait for their prerequisites.

### Q20. How do you recover a workflow after an application restart?

Use durable workflow state and an engine that supports recovery or replay. Ensure individual tasks are idempotent and external side effects are handled safely.

---

## 15. Quick Revision Cheat Sheet

| Concept | One-line explanation |
|---|---|
| Workflow | Collection of coordinated tasks |
| Orchestration | Manages task execution and dependencies |
| Scheduling | Determines when execution starts |
| Batch processing | Processes records in groups |
| Streaming | Processes continuously arriving events |
| DAG | Directed graph without cycles |
| Node | Workflow task |
| Edge | Dependency between tasks |
| Task dependency | Determines execution eligibility |
| Parallel execution | Executes independent tasks simultaneously |
| Workflow state | Overall execution progress |
| Task lifecycle | Task's state transitions |
| Retry | Re-executes a failed task |
| Exponential backoff | Increases retry delay |
| Jitter | Randomizes retry delay |
| Timeout | Maximum allowed execution duration |
| Compensation | Corrective action for completed business operations |
| Idempotency | Repeated execution does not create duplicate effects |
| Durable execution | Workflow progress survives process failure |
| Spring Scheduler | Time-based task triggering |
| Spring Batch | Structured batch processing |
| Temporal | Durable application workflow orchestration |
| Airflow | Data pipeline orchestration |

### Key interview distinctions

| Compare | Main difference |
|---|---|
| Orchestration vs scheduling | Execution coordination vs execution timing |
| Batch vs streaming | Group processing vs continuous processing |
| Workflow vs task | Complete process vs individual operation |
| Task state vs workflow state | Individual progress vs overall progress |
| Retry vs compensation | Repeat failed operation vs offset completed business action |
| Timeout vs retry | Limit duration vs repeat execution |
| DAG vs cyclic graph | Valid dependency graph vs circular dependency |
| Scheduler vs workflow engine | Triggering vs managing the complete process |

---

## 16. SDE-2 Interview Preparation Checklist

- [ ] Explain workflow orchestration and scheduling.
- [ ] Compare batch and streaming processing.
- [ ] Explain DAG architecture.
- [ ] Draw a workflow with sequential and parallel tasks.
- [ ] Explain task dependencies and conditional execution.
- [ ] Explain workflow state and task lifecycle.
- [ ] Explain topological ordering.
- [ ] Implement a scheduled task using Spring `@Scheduled`.
- [ ] Explain fixed-rate vs fixed-delay execution.
- [ ] Explain distributed scheduling in multiple application instances.
- [ ] Configure retry with exponential backoff.
- [ ] Explain retry vs compensation.
- [ ] Configure connection, request, and task timeouts.
- [ ] Explain idempotency and duplicate execution prevention.
- [ ] Compare Spring Scheduler, Spring Batch, Airflow, Temporal, and Step Functions.
- [ ] Design a restartable data onboarding workflow.
- [ ] Explain how workflow execution recovers after application failure.
- [ ] Explain how to monitor workflow and task execution.

**SDE-2 expectation:** You should be able to design a workflow that contains multiple dependent and independent tasks, handles retries and timeouts, persists execution state, avoids duplicate business operations, and recovers safely after partial failures.


# 12.2 Apache Airflow

## 1. Introduction to Apache Airflow

Apache Airflow is an open-source workflow orchestration platform used to programmatically define, schedule, execute, and monitor workflows.

It is primarily used for:

- Data engineering pipelines.
- ETL and ELT workflows.
- Data warehouse loading.
- Database synchronization.
- Machine learning pipelines.
- Scheduled reporting.
- Multi-step data processing.
- Cloud infrastructure automation.

Airflow workflows are defined using Python code.

A workflow in Airflow is represented as a DAG (Directed Acyclic Graph).

### Example: Telecom data processing workflow

Suppose a telecom company collects network metrics from thousands of devices.

The workflow needs to:

1. Fetch network metrics.
2. Validate the collected data.
3. Transform the data.
4. Upload processed data to AWS S3.
5. Load metadata into PostgreSQL.
6. Generate an analytics report.
7. Notify stakeholders.

```text
             Start
               |
               v
        Fetch Network Data
               |
               v
         Validate Data
               |
               v
        Transform Data
               |
          +----+----+
          |         |
          v         v
       Upload S3  Update PostgreSQL
          |         |
          +----+----+
               |
               v
        Generate Report
               |
               v
        Notify Stakeholders
```

Airflow manages the execution order, scheduling, retries, dependencies, and execution status.

### Why use Airflow?

Without workflow orchestration, developers may create multiple independent cron jobs.

This creates problems:

- Difficult dependency management.
- Difficult failure recovery.
- No centralized execution history.
- Limited visibility into task status.
- Difficult retry management.
- Difficult coordination between pipelines.

Airflow provides a centralized platform for managing these workflows.

---

## 2. Airflow Architecture

Airflow uses multiple components that work together to execute workflows.

### Main architecture components

1. Scheduler.
2. Webserver.
3. Metadata database.
4. Executor.
5. Worker.
6. DAG processor.
7. Triggerer.

The exact deployment architecture and process boundaries depend on the Airflow version and executor configuration.

### Architecture diagram

```text
                  Airflow UI
                      |
                      v
                  Webserver
                      |
                      v
              Metadata Database
                      ^
                      |
                  Scheduler
                      |
                      v
                   Executor
                      |
                      v
                   Workers
                      |
                      v
                Execute Tasks
                      |
                      v
             External Systems
          +-----------+-----------+
          |           |           |
          v           v           v
       MySQL         AWS S3      Kafka
```

The DAG processor parses DAG files and makes DAG definitions available to Airflow's scheduling components. The triggerer handles asynchronous deferrable tasks.

### Component responsibilities

| Component | Responsibility |
|---|---|
| Scheduler | Determines which tasks are ready for execution |
| Webserver | Provides the user interface |
| Metadata database | Stores workflow and execution metadata |
| Executor | Determines how task execution is dispatched |
| Worker | Executes task code in worker-based execution models |
| DAG processor | Parses DAG definitions |
| Triggerer | Handles asynchronous waiting for deferrable tasks |

### Complete execution flow

```text
1. Developer writes Python DAG
             |
             v
2. DAG processor parses DAG
             |
             v
3. Scheduler identifies eligible tasks
             |
             v
4. Scheduler checks dependencies and schedules tasks
             |
             v
5. Executor dispatches task execution
             |
             v
6. Worker executes task (worker-based executor)
             |
             v
7. Task updates execution state
             |
             v
8. Metadata database stores task status
             |
             v
9. Web UI displays execution details
```

Not every executor uses separate workers. For example, `LocalExecutor` executes tasks in processes on the scheduler host, while `CeleryExecutor` and `KubernetesExecutor` use different distributed execution models.

---

## 3. Scheduler

The Scheduler is responsible for deciding which tasks should run and when.

It continuously evaluates DAG schedules, dependencies, and task execution states.

### Main responsibilities

- Identifies DAGs that need scheduling.
- Creates DAG runs.
- Evaluates task dependencies.
- Identifies tasks eligible for execution.
- Applies scheduling limits.
- Dispatches eligible tasks through the executor.
- Tracks execution progress.

### Example

Consider this DAG:

```text
Task A: Fetch Data
       |
       v
Task B: Validate Data
       |
       v
Task C: Generate Report
```

The scheduler ensures:

1. Task A starts when the DAG run is ready.
2. Task B waits for Task A.
3. Task C waits for Task B.
4. Failed tasks follow their configured retry policy.

### Scheduler vs worker

| Scheduler | Worker |
|---|---|
| Decides what should execute | Executes assigned tasks |
| Evaluates dependencies | Runs task code |
| Manages scheduling decisions | Performs actual operations |
| Dispatches tasks | Reports task execution state |

**Interview point:** The scheduler does not normally perform the actual business processing of every task. It determines what is eligible and coordinates execution through the configured executor.

---

## 4. Webserver

The Webserver provides the Airflow user interface.

Developers and operators use it to monitor and manage workflows.

### Main responsibilities

- Display DAGs.
- Show DAG run history.
- Display task status.
- Show task logs.
- Visualize dependencies.
- Trigger DAG runs manually.
- Pause or unpause DAGs.
- Inspect execution details.

### Example UI

An Airflow DAG may show the following task states:

```text
Fetch Data       SUCCESS
Validate Data    SUCCESS
Transform Data   RUNNING
Upload S3        QUEUED
Generate Report  NONE
```

The UI helps identify which task failed or is taking longer than expected.

### Important point

The Webserver is not the workflow execution engine. It provides the interface through which users interact with Airflow.

---

## 5. Metadata Database

The Metadata Database stores Airflow's internal operational information.

It is essential for maintaining workflow execution history and state.

Common supported metadata database choices include PostgreSQL and MySQL, subject to the Airflow version's support requirements.

### What does it store?

- DAG run information.
- Task instance information.
- Execution status.
- Scheduling metadata.
- Job information.
- Connections.
- Variables.
- Pools.
- Other operational metadata.

### Example

Suppose a daily data pipeline runs every day.

```text
DAG: telecom_metrics_pipeline

2026-12-10: SUCCESS
2026-12-11: SUCCESS
2026-12-12: FAILED
2026-12-13: RUNNING
```

Airflow stores execution metadata so users can inspect historical runs.

### Metadata database vs business database

| Metadata database | Business database |
|---|---|
| Stores Airflow operational information | Stores application business data |
| Tracks DAG runs and task states | Stores device, control, and customer records |
| Used internally by Airflow | Used by business applications |
| Managed as part of Airflow infrastructure | Managed by the application/data platform |

**Important:** Do not use Airflow's metadata database as your application's general-purpose business database.

---

## 6. Executor

An Executor determines how Airflow schedules and executes task instances.

It connects the Scheduler's scheduling decisions to the actual execution environment.

### Common executors

| Executor | Description |
|---|---|
| SequentialExecutor | Executes tasks sequentially; mainly useful for simple or development setups |
| LocalExecutor | Executes tasks in parallel processes on the same host |
| CeleryExecutor | Distributes tasks to Celery workers |
| KubernetesExecutor | Creates Kubernetes pods for task execution |
| CeleryKubernetesExecutor | Uses Celery for general execution and Kubernetes for selected tasks |

Availability and configuration details depend on the Airflow release.

### 6.1 SequentialExecutor

Runs tasks sequentially rather than in parallel.

```text
Task A
  |
  v
Task B
  |
  v
Task C
```

Suitable for:

- Simple development environments.
- Basic testing.
- Small workflows where parallel execution is unnecessary.

It is not a good choice for high-throughput production workloads.

### 6.2 LocalExecutor

Runs tasks in parallel processes on the same machine.

```text
          Scheduler
              |
              v
         LocalExecutor
              |
        +-----+-----+
        |     |     |
        v     v     v
      Task A Task B Task C
```

Suitable for:

- Small and medium deployments.
- Single-host environments.
- Workloads requiring local parallelism.

### 6.3 CeleryExecutor

Uses Celery to distribute task execution to multiple workers.

```text
             Scheduler
                 |
                 v
            CeleryExecutor
                 |
                 v
             Message Broker
                 |
          +------+------+
          |      |      |
          v      v      v
        Worker Worker Worker
          1      2      3
```

Suitable for:

- Distributed task execution.
- Multiple worker machines.
- Scalable production environments.

It requires additional infrastructure, including a supported message broker and result-backend configuration.

### 6.4 KubernetesExecutor

Creates Kubernetes pods to execute task instances.

```text
            Airflow Scheduler
                   |
                   v
           KubernetesExecutor
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Pod A     Pod B     Pod C
       Task A    Task B    Task C
```

Each task instance can run in its own pod.

Advantages:

- Isolation between tasks.
- Dynamic resource allocation.
- Different container images for different tasks.
- Integration with Kubernetes infrastructure.
- Independent task resource requests and limits.

Trade-offs:

- Pod startup overhead.
- Kubernetes operational complexity.
- Container image management.
- Resource configuration.

### How to choose an executor?

| Requirement | Suitable executor |
|---|---|
| Simple local testing | SequentialExecutor or LocalExecutor |
| Parallel execution on one machine | LocalExecutor |
| Distributed worker pool | CeleryExecutor |
| Kubernetes-native task isolation | KubernetesExecutor |

**Interview point:** The executor determines where and how task execution happens. It does not define the workflow's business dependencies; the DAG does that.

---

## 7. Worker

A Worker is an execution process or environment that runs assigned tasks in worker-based Airflow deployments.

Examples:

- Celery worker.
- Kubernetes task pod.
- Other executor-managed execution environment.

### Worker responsibilities

- Receive assigned tasks.
- Execute task code.
- Access external services.
- Generate logs.
- Report task status.
- Handle task-level execution failures.

### Example

Suppose an Airflow workflow has three independent tasks:

```text
Fetch Device Data
       |
       +----------+
       |          |
       v          v
  Worker 1    Worker 2
  Fetch A     Fetch B
       |          |
       +-----+----+
             |
             v
       Merge Results
```

Multiple workers can execute independent tasks concurrently.

### Important distinction

Not every Airflow executor uses separate worker services.

- `LocalExecutor`: task processes run locally.
- `CeleryExecutor`: tasks execute on Celery workers.
- `KubernetesExecutor`: tasks execute in Kubernetes pods.

---

## 8. DAG Definition

A DAG is the central concept in Airflow.

It defines:

- Tasks.
- Dependencies.
- Scheduling information.
- Retry policies.
- Execution rules.
- Workflow-level configuration.

Airflow DAGs are defined using Python.

### Basic DAG example

```python
from datetime import datetime

from airflow import DAG
from airflow.operators.python import PythonOperator


def fetch_data():
    print("Fetching telecom metrics")


def validate_data():
    print("Validating telecom metrics")


def generate_report():
    print("Generating compliance report")


with DAG(
    dag_id="telecom_metrics_pipeline",
    start_date=datetime(2026, 1, 1),
    schedule="@daily",
    catchup=False,
    tags=["telecom", "analytics"],
) as dag:

    fetch = PythonOperator(
        task_id="fetch_data",
        python_callable=fetch_data,
    )

    validate = PythonOperator(
        task_id="validate_data",
        python_callable=validate_data,
    )

    report = PythonOperator(
        task_id="generate_report",
        python_callable=generate_report,
    )

    fetch >> validate >> report
```

### Explanation

| Parameter | Meaning |
|---|---|
| `dag_id` | Unique DAG identifier |
| `start_date` | Earliest logical date from which scheduling can occur |
| `schedule` | Defines the scheduling interval or timetable |
| `catchup` | Controls creation of historical scheduled runs |
| `tags` | Categorizes DAGs in the UI |
| `task_id` | Unique task identifier within the DAG |
| `python_callable` | Python function executed by the task |
| `>>` | Defines a downstream dependency |

### Dependency operators

Sequential:

```python
task_a >> task_b >> task_c
```

Reverse direction:

```python
task_a << task_b
```

Parallel downstream tasks:

```python
task_a >> [task_b, task_c]
```

Join dependencies:

```python
[task_b, task_c] >> task_d
```

### Important scheduling concepts

**DAG run:** One execution instance of a DAG.

**Task instance:** One execution instance of a task within a particular DAG run.

**Logical date:** The date/time associated with the data interval represented by a DAG run. It is not necessarily the actual time when execution begins.

**Data interval:** The period of data that a scheduled DAG run is intended to process.

### Catchup

When `catchup=True`, Airflow may create DAG runs for historical schedule intervals between the configured start date and the current scheduling boundary.

When `catchup=False`, historical scheduled runs are generally not created automatically for those missed intervals.

Use catchup carefully for data pipelines because historical processing may create a large backlog.

---

## 9. Operators

An Operator represents a unit of work in an Airflow DAG.

It defines what a task should do.

Common operators include:

| Operator | Purpose |
|---|---|
| PythonOperator | Executes a Python function |
| BashOperator | Executes a shell command |
| SQLExecuteQueryOperator | Executes SQL queries |
| EmptyOperator | Represents a no-op task or workflow boundary |
| BranchPythonOperator | Selects a downstream path |
| EmailOperator | Sends email |
| TriggerDagRunOperator | Triggers another DAG |
| KubernetesPodOperator | Executes work in a Kubernetes pod |

Operators are instantiated to create tasks.

### 9.1 PythonOperator

Executes a Python function.

```python
from airflow.operators.python import PythonOperator


def process_data():
    print("Processing data")


process_task = PythonOperator(
    task_id="process_data",
    python_callable=process_data,
)
```

### 9.2 BashOperator

Executes shell commands.

```python
from airflow.operators.bash import BashOperator


cleanup_task = BashOperator(
    task_id="cleanup_files",
    bash_command="echo Cleaning temporary files",
)
```

### 9.3 SQLExecuteQueryOperator

Executes SQL against a configured database connection.

```python
from airflow.providers.common.sql.operators.sql import (
    SQLExecuteQueryOperator
)


update_task = SQLExecuteQueryOperator(
    task_id="update_device_status",
    conn_id="telecom_postgres",
    sql="""
        UPDATE devices
        SET status = 'PROCESSED'
        WHERE status = 'PENDING';
    """,
)
```

The required provider packages and connection configuration must be installed and configured.

### 9.4 BranchPythonOperator

Chooses which downstream task should execute based on a Python function.

```python
from airflow.operators.python import BranchPythonOperator
from airflow.operators.empty import EmptyOperator


def choose_path():

    is_valid = True

    if is_valid:
        return "process_data"

    return "reject_data"


branch = BranchPythonOperator(
    task_id="validate_branch",
    python_callable=choose_path,
)

process = EmptyOperator(task_id="process_data")

reject = EmptyOperator(task_id="reject_data")

branch >> [process, reject]
```

Only the selected branch is followed. Downstream join tasks must use an appropriate trigger rule if skipped branches should not prevent them from running.

### 9.5 TriggerDagRunOperator

Triggers another DAG.

```python
from airflow.operators.trigger_dagrun import (
    TriggerDagRunOperator
)


trigger_report = TriggerDagRunOperator(
    task_id="trigger_report_pipeline",
    trigger_dag_id="report_pipeline",
)
```

This is useful when a large process is separated into multiple independently managed DAGs.

---

## 10. Sensors

A Sensor is a special type of Airflow operator that waits for a condition to become true.

Examples:

- Wait for a file to appear in S3.
- Wait for a database record.
- Wait for another DAG to complete.
- Wait for a particular time.
- Wait for an external event.

### Example: FileSensor

Suppose a telecom data pipeline should start processing only after a CSV file arrives.

```text
Wait for CSV File
        |
        v
Validate File
        |
        v
Process Data
        |
        v
Generate Report
```

Example:

```python
from airflow.providers.standard.sensors.filesystem import (
    FileSensor
)

wait_for_file = FileSensor(
    task_id="wait_for_file",
    filepath="/data/network_metrics.csv",
    poke_interval=60,
    timeout=3600,
)
```

The sensor checks periodically until the file appears or the timeout is reached.

The exact import path depends on the installed Airflow version and provider package.

### Sensor execution modes

**1. Poke mode**

The sensor periodically checks the condition while occupying a worker slot.

```text
Check condition
      |
      v
Not ready
      |
      v
Wait
      |
      v
Check again
```

**2. Reschedule mode**

The sensor checks the condition and releases its worker slot between checks.

```text
Check condition
      |
      v
Not ready
      |
      v
Release worker slot
      |
      v
Schedule another check
```

**3. Deferrable mode**

A deferrable operator suspends its normal execution and delegates asynchronous waiting to Airflow's Triggerer.

This avoids continuously occupying a worker while waiting.

### Poke vs reschedule vs deferrable

| Mode | Worker slot | How waiting works |
|---|---|---|
| Poke | Occupied while waiting | Repeated checks in the worker |
| Reschedule | Released between checks | Task is rescheduled |
| Deferrable | Released while deferred | Triggerer handles asynchronous waiting |

### When to use Sensors

Use sensors when a workflow depends on an external condition rather than only another task's completion.

---

## 11. Hooks

A Hook provides a reusable interface for connecting to external systems.

It hides connection details and provides convenient methods to interact with services.

Examples:

- PostgreSQL Hook.
- MySQL Hook.
- S3 Hook.
- HTTP Hook.
- Snowflake Hook.
- Slack Hook.

### Why use Hooks?

Without hooks, every task might independently create connection logic.

```python
# Conceptual direct connection
import psycopg2

connection = psycopg2.connect(
    host="localhost",
    database="telecom",
    user="app_user",
    password="secret"
)
```

This creates problems:

- Repeated connection configuration.
- Credentials scattered across code.
- Difficult credential rotation.
- More difficult connection management.

Airflow Hooks can use configured Airflow Connections.

### Example: PostgreSQL Hook

```python
from airflow.providers.postgres.hooks.postgres import (
    PostgresHook
)


def fetch_device_data():

    hook = PostgresHook(
        postgres_conn_id="telecom_postgres"
    )

    records = hook.get_records(
        "SELECT id, status FROM devices"
    )

    print(records)
```

### Hook vs Operator

| Hook | Operator |
|---|---|
| Provides an integration interface | Defines a task |
| Used to communicate with external systems | Executes a unit of workflow work |
| Can be called inside task code | Instantiated as a DAG task |
| Example: PostgresHook | Example: PythonOperator |

**Interview point:** A Hook is an integration abstraction; an Operator is a workflow task abstraction.

---

## 12. XCom

XCom stands for Cross-Communication.

It allows tasks in the same Airflow workflow to exchange small amounts of data.

Example:

Task A fetches a file path.

Task B uses that path to process the file.

```text
Task A: Fetch File
       |
       | XCom: file_path
       v
Task B: Process File
```

### Basic XCom example

Producer task:

```python
def fetch_file(**context):

    file_path = "/data/network_metrics.csv"

    context["ti"].xcom_push(
        key="file_path",
        value=file_path
    )
```

Consumer task:

```python
def process_file(**context):

    file_path = context["ti"].xcom_pull(
        task_ids="fetch_file",
        key="file_path"
    )

    print("Processing:", file_path)
```

DAG definition:

```python
fetch = PythonOperator(
    task_id="fetch_file",
    python_callable=fetch_file,
)

process = PythonOperator(
    task_id="process_file",
    python_callable=process_file,
)

fetch >> process
```

### XCom using return values

Airflow automatically pushes the return value of a task to XCom when `do_xcom_push` is enabled, which is the usual default for standard Python task patterns.

```python
def fetch_file():

    return "/data/network_metrics.csv"
```

Pull it:

```python
def process_file(**context):

    file_path = context["ti"].xcom_pull(
        task_ids="fetch_file"
    )

    print(file_path)
```

### Important XCom considerations

- XCom is intended for small values.
- It is useful for passing identifiers, paths, and lightweight metadata.
- Large datasets should be stored in external storage.
- Pass references to files rather than entire files.
- XCom data is associated with workflow execution metadata.

### Recommended approach

Instead of passing a 500 MB dataset through XCom:

```text
Incorrect:
Task A ---> XCom contains 500 MB dataset ---> Task B
```

Store the data in S3:

```text
Task A
  |
  v
Upload dataset to S3
  |
  v
XCom stores S3 path
  |
  v
Task B downloads dataset from S3
```

This is more scalable.

---

## 13. Variables

Variables are key-value configuration values stored in Airflow.

They help manage configurable values without hardcoding them into DAG code.

### Example

Suppose an application needs to read a data bucket name.

Variable:

```text
network_data_bucket = telecom-network-data
```

Python code:

```python
from airflow.models import Variable


bucket_name = Variable.get(
    "network_data_bucket"
)

print(bucket_name)
```

### JSON Variables

Airflow can also store JSON values.

Example:

```json
{
  "bucket": "telecom-network-data",
  "region": "ap-south-1",
  "environment": "production"
}
```

Read it:

```python
config = Variable.get(
    "telecom_config",
    deserialize_json=True
)

bucket = config["bucket"]
region = config["region"]
```

### Variables vs XCom

| Variable | XCom |
|---|---|
| Stores application configuration | Passes data between tasks |
| Can be reused across DAG runs | Associated with task and DAG execution context |
| Example: S3 bucket name | Example: generated file path |
| Usually configured independently of task execution | Typically created during task execution |

### Important security point

Do not store passwords, API secrets, or sensitive tokens as ordinary Variables.

Use Airflow Connections with a suitable secrets backend, such as AWS Secrets Manager or HashiCorp Vault, where appropriate.

Also avoid reading Variables repeatedly at DAG import time because it can increase metadata database load and create parsing dependencies.

---

## 14. Connections

Connections store configuration required to connect Airflow to external systems.

Examples:

- PostgreSQL.
- MySQL.
- AWS.
- S3.
- HTTP APIs.
- Kafka.
- Snowflake.

### Example connection

Connection ID:

```text
telecom_postgres
```

Configuration:

```text
Connection Type: PostgreSQL
Host: db.example.com
Database: telecom
Username: airflow_user
Password: ********
Port: 5432
```

Tasks and Hooks refer to the connection using its ID.

```python
from airflow.providers.postgres.hooks.postgres import (
    PostgresHook
)


def query_database():

    hook = PostgresHook(
        postgres_conn_id="telecom_postgres"
    )

    return hook.get_records(
        "SELECT COUNT(*) FROM devices"
    )
```

### Connections vs Variables

| Connection | Variable |
|---|---|
| Stores external-system connection details | Stores general configuration |
| Contains host, port, username, password, extra parameters | Contains arbitrary key-value data |
| Used by Hooks and provider integrations | Used by DAG and task code |
| Example: PostgreSQL credentials | Example: report retention period |

### Connections and secrets management

Production systems should:

- Use a secrets backend where possible.
- Avoid committing credentials to Git.
- Restrict access using appropriate permissions.
- Rotate credentials.
- Avoid logging secrets.
- Separate development and production connection configurations.

---

## 15. TaskFlow API

The TaskFlow API is a Python-friendly way to define Airflow tasks using the `@task` decorator.

It reduces boilerplate compared with explicitly creating many PythonOperator instances.

### Traditional PythonOperator approach

```python
from airflow.operators.python import PythonOperator


def extract():
    return [100, 200, 300]


def transform(**context):

    data = context["ti"].xcom_pull(
        task_ids="extract"
    )

    return [value * 2 for value in data]


extract_task = PythonOperator(
    task_id="extract",
    python_callable=extract,
)

transform_task = PythonOperator(
    task_id="transform",
    python_callable=transform,
)

extract_task >> transform_task
```

### TaskFlow API approach

```python
from airflow.decorators import dag, task
from datetime import datetime


@dag(
    dag_id="telecom_taskflow_pipeline",
    start_date=datetime(2026, 1, 1),
    schedule="@daily",
    catchup=False
)
def telecom_pipeline():

    @task
    def extract():

        return [100, 200, 300]

    @task
    def transform(data):

        return [
            value * 2
            for value in data
        ]

    @task
    def load(data):

        print("Loading:", data)

    extracted_data = extract()

    transformed_data = transform(
        extracted_data
    )

    load(transformed_data)


telecom_pipeline()
```

### How does TaskFlow work?

1. `@dag` defines the workflow.
2. `@task` converts Python functions into Airflow tasks.
3. Calling a decorated task inside the DAG definition creates a task relationship.
4. Returning a value produces an XCom-based reference.
5. Passing that reference to another task establishes a dependency.

### Advantages

- Less boilerplate.
- Natural Python syntax.
- Automatic dependency creation.
- Convenient XCom integration.
- Easier readability.
- Easier task composition.

### Important point

The function call inside a DAG definition does not normally execute the business function immediately. It creates task definitions and dependency relationships. Airflow executes the task later during a DAG run.

---

## 16. Dynamic Task Mapping

Dynamic task mapping allows Airflow to create multiple task instances at runtime based on input data.

It is useful when the number of items to process is not known when the DAG is initially parsed.

### Real-world example

Suppose a telecom company has 100 network regions.

Each region must be processed independently.

Instead of manually defining 100 tasks, Airflow can dynamically map one task over a list of regions.

```text
             Fetch Regions
                   |
                   v
            [Region 1, 2, 3...]
                   |
                   v
             Dynamic Mapping
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
   Process 1   Process 2   Process 3
       |           |           |
       +-----------+-----------+
                   |
                   v
             Final Report
```

### Example using TaskFlow API

```python
from airflow.decorators import dag, task
from datetime import datetime


@dag(
    dag_id="dynamic_region_pipeline",
    start_date=datetime(2026, 1, 1),
    schedule="@daily",
    catchup=False
)
def region_pipeline():

    @task
    def get_regions():

        return [
            "Bangalore",
            "Mumbai",
            "Delhi",
            "Hyderabad"
        ]

    @task
    def process_region(region):

        print(
            f"Processing region: {region}"
        )

    regions = get_regions()

    process_region.expand(
        region=regions
    )


region_pipeline()
```

Airflow dynamically creates one mapped task instance per region.

### Static tasks vs dynamic mapping

| Static tasks | Dynamic task mapping |
|---|---|
| Defined during DAG parsing | Expanded at runtime |
| Number of tasks is generally fixed in DAG code | Number of mapped instances depends on input |
| Useful for known workflow structure | Useful for variable-sized workloads |
| Requires explicit task definitions | Uses `.expand()` to create mapped instances |

### expand() vs partial()

`expand()` maps task arguments over collections.

`partial()` provides fixed arguments shared by every mapped task instance.

Example:

```python
@task
def process_region(region, environment):

    print(
        f"Processing {region} in {environment}"
    )


process_region.partial(
    environment="production"
).expand(
    region=[
        "Bangalore",
        "Mumbai",
        "Delhi"
    ]
)
```

Here:

- `environment` is fixed.
- `region` changes for each mapped task instance.

### When to use dynamic task mapping

- Processing files discovered at runtime.
- Processing multiple customer accounts.
- Processing multiple geographic regions.
- Running independent ETL operations.
- Calling APIs for a variable number of entities.

### Important considerations

- Large mapping inputs can create many task instances.
- Set suitable limits on mapped task expansion.
- Avoid overwhelming databases and external APIs.
- Design mapped tasks to be idempotent.
- Monitor execution concurrency and resource consumption.

---

## 17. Complete Airflow Workflow Example

Consider a Telecom Governance platform that generates daily compliance reports.

### Business requirements

1. Fetch pending compliance controls.
2. Validate the data.
3. Process each region independently.
4. Store processed output.
5. Generate a report.

### Example DAG

```python
from datetime import datetime, timedelta

from airflow.decorators import dag, task


@dag(
    dag_id="daily_compliance_pipeline",
    start_date=datetime(2026, 1, 1),
    schedule="@daily",
    catchup=False,
    default_args={
        "owner": "governance-team",
        "retries": 2,
        "retry_delay": timedelta(minutes=5)
    },
    tags=["telecom", "compliance"]
)
def compliance_pipeline():

    @task
    def fetch_controls():

        return [
            "Bangalore",
            "Mumbai",
            "Delhi",
            "Hyderabad"
        ]

    @task
    def validate_regions(regions):

        if not regions:
            raise ValueError(
                "No regions available"
            )

        return regions

    @task
    def process_region(region):

        print(
            f"Processing controls for {region}"
        )

        return {
            "region": region,
            "status": "PROCESSED"
        }

    @task
    def generate_report(results):

        print(
            "Generating compliance report"
        )

        print(results)

    regions = fetch_controls()

    valid_regions = validate_regions(
        regions
    )

    processed_results = process_region.expand(
        region=valid_regions
    )

    generate_report(
        processed_results
    )


compliance_pipeline()
```

### What happens during execution?

1. Airflow creates the DAG definition.
2. The scheduler creates a scheduled DAG run.
3. `fetch_controls` executes.
4. Its output is passed through XCom.
5. `validate_regions` checks the input.
6. Dynamic task mapping creates one task instance per region.
7. Region-processing tasks execute according to available capacity.
8. `generate_report` waits for mapped processing tasks to finish successfully.
9. The workflow completes.

### Concepts demonstrated

| Airflow feature | Where used |
|---|---|
| DAG | `@dag` |
| TaskFlow API | `@task` |
| Scheduling | `schedule="@daily"` |
| Retry | `retries=2` |
| Retry delay | `retry_delay` |
| Task dependencies | Passing task outputs |
| XCom | Passing returned values |
| Dynamic mapping | `.expand()` |
| Parallel processing | Independent mapped tasks |

---

## 18. Production Best Practices

### 1. Keep DAG files lightweight

DAG files are parsed regularly.

Avoid performing expensive operations during DAG import.

Bad approach:

```python
# Avoid network calls and expensive database queries
# while the DAG file is being imported.
```

Prefer executing external operations inside tasks.

### 2. Use idempotent tasks

A task may be retried or rerun.

Ensure repeated execution does not produce duplicate business effects.

### 3. Use XCom appropriately

Pass small metadata values and references rather than large datasets.

### 4. Use Connections for credentials

Avoid hardcoding passwords and API tokens.

### 5. Use retries and timeouts

Configure bounded retries and appropriate execution timeouts.

### 6. Use sensors efficiently

For long waits, consider reschedule or deferrable sensors instead of occupying worker slots.

### 7. Monitor DAG and task failures

Monitor:

- DAG run failures.
- Task failure rate.
- Task duration.
- Retry count.
- Scheduling delay.
- Queue time.
- Worker utilization.
- Missed schedules.

### 8. Manage concurrency

Configure:

- Parallelism.
- DAG-level active run limits.
- Task concurrency limits.
- Pools.
- Executor capacity.

### 9. Manage backfills carefully

Historical processing can create many DAG runs and consume significant resources.

### 10. Separate workflows by responsibility

Use multiple well-defined DAGs rather than creating one enormous DAG for unrelated processes.

---

## 19. Airflow Interview Questions and Answers

### Q1. What is Apache Airflow?

Apache Airflow is an open-source workflow orchestration platform used to define, schedule, execute, and monitor workflows using Python DAGs.

### Q2. What is a DAG in Airflow?

A DAG is a Directed Acyclic Graph that defines workflow tasks and their dependencies without circular relationships.

### Q3. Explain Airflow architecture.

The main components include Scheduler, Webserver, Metadata Database, Executor, and task execution environments such as workers. Modern deployments also use a DAG processor and may use a Triggerer for deferrable tasks.

### Q4. What does the Scheduler do?

It evaluates DAG schedules and dependencies, identifies eligible tasks, and dispatches them through the executor.

### Q5. What is the Webserver?

It provides the Airflow user interface to inspect DAGs, trigger workflows, monitor task status, and view logs.

### Q6. What is the Metadata Database?

It stores operational information such as DAG runs, task instances, execution states, connections, and variables.

### Q7. What is an Executor?

An executor determines how Airflow task instances are dispatched and executed.

### Q8. What is the difference between LocalExecutor and CeleryExecutor?

LocalExecutor runs parallel task processes on the local machine. CeleryExecutor distributes tasks to a pool of Celery workers.

### Q9. What is KubernetesExecutor?

It creates Kubernetes pods to execute task instances, providing isolated and dynamically provisioned execution environments.

### Q10. What is an Operator?

An Operator defines a unit of work in an Airflow workflow, such as running Python code, executing SQL, or executing a shell command.

### Q11. What is a Sensor?

A Sensor waits for a condition to become true, such as the arrival of a file or completion of another workflow.

### Q12. What is the difference between an Operator and a Hook?

An Operator defines a workflow task. A Hook provides an integration interface for communicating with an external system.

### Q13. What is XCom?

XCom is Airflow's mechanism for passing small amounts of data between tasks in a workflow.

### Q14. Should we pass large datasets through XCom?

No. Store large data in systems such as S3 or a database and pass a reference through XCom.

### Q15. What is an Airflow Variable?

A Variable is a key-value configuration value stored in Airflow and accessed by DAG or task code.

### Q16. What is an Airflow Connection?

A Connection stores configuration required to access an external system, such as host, port, username, and credentials.

### Q17. What is the difference between Variables and Connections?

Variables store general configuration. Connections store external-system connection information.

### Q18. What is TaskFlow API?

TaskFlow is a Python decorator-based API that simplifies DAG and task definitions using `@dag` and `@task`.

### Q19. What is dynamic task mapping?

It creates multiple task instances at runtime based on an input collection using methods such as `.expand()`.

### Q20. What is the difference between static tasks and dynamic task mapping?

Static tasks are defined in DAG code. Dynamic mapping creates task instances at runtime based on actual input data.

### Q21. What happens if an upstream task fails?

Downstream tasks normally do not run when their required dependencies fail. The task may be retried or handled according to its configured retry and trigger rules.

### Q22. What is catchup in Airflow?

Catchup controls whether Airflow creates DAG runs for historical schedule intervals that were missed after the DAG's start date.

### Q23. What is the difference between poke and reschedule mode?

Poke mode occupies a worker slot while checking periodically. Reschedule mode releases the worker slot between checks.

### Q24. What is a deferrable operator?

It suspends normal task execution while waiting asynchronously, allowing the Triggerer to handle the waiting operation without continuously occupying a worker.

### Q25. How would you design a scalable telecom ETL pipeline using Airflow?

I would create a DAG with separate extraction, validation, transformation, storage, and reporting tasks. Independent regions could be processed through dynamic task mapping. I would use Connections for database and cloud credentials, XCom for small metadata, retries for transient failures, and an appropriate executor for distributed execution. I would also monitor task failures, execution time, worker utilization, and scheduling delays.

---

## 20. Quick Revision Cheat Sheet

| Concept | One-line explanation |
|---|---|
| Apache Airflow | Workflow orchestration platform |
| DAG | Graph representing tasks and dependencies |
| Scheduler | Decides which tasks should execute |
| Webserver | Provides workflow monitoring UI |
| Metadata DB | Stores Airflow execution metadata |
| Executor | Controls task execution dispatch |
| Worker | Executes assigned tasks in worker-based deployments |
| DAG Processor | Parses DAG definitions |
| Triggerer | Handles asynchronous deferrable tasks |
| Operator | Defines a unit of work |
| Sensor | Waits for an external condition |
| Hook | Provides integration with external systems |
| XCom | Passes small values between tasks |
| Variable | Stores general configuration |
| Connection | Stores external-system connection details |
| TaskFlow API | Decorator-based task definition |
| Dynamic Task Mapping | Creates task instances from runtime inputs |
| `@dag` | Defines a DAG |
| `@task` | Defines a TaskFlow task |
| `>>` | Defines downstream dependency |
| `expand()` | Creates dynamically mapped tasks |
| `partial()` | Defines fixed arguments for mapped tasks |
| `catchup` | Controls historical DAG run creation |

### Important comparisons

| Compare | Difference |
|---|---|
| Scheduler vs Executor | Scheduling decisions vs execution dispatch |
| Executor vs Worker | Execution strategy vs task execution environment |
| Operator vs Sensor | Performs work vs waits for a condition |
| Operator vs Hook | Workflow task vs external integration interface |
| XCom vs Variable | Task-to-task data vs reusable configuration |
| Variable vs Connection | General configuration vs external connection details |
| LocalExecutor vs CeleryExecutor | Local processes vs distributed workers |
| Poke vs Reschedule | Occupies worker slot vs releases it between checks |
| TaskFlow vs PythonOperator | Decorator-based API vs explicit operator instantiation |
| Static task vs Dynamic mapping | Fixed task definitions vs runtime task expansion |

---

## 21. SDE-2 Interview Preparation Checklist

- [ ] Explain Apache Airflow architecture.
- [ ] Explain Scheduler, Webserver, and Metadata Database.
- [ ] Explain Executor and Worker responsibilities.
- [ ] Compare SequentialExecutor, LocalExecutor, CeleryExecutor, and KubernetesExecutor.
- [ ] Write a Python DAG.
- [ ] Explain DAG runs and task instances.
- [ ] Explain logical date and data interval.
- [ ] Explain catchup and backfill.
- [ ] Implement PythonOperator and BashOperator.
- [ ] Explain SQL operators and provider packages.
- [ ] Implement conditional branching.
- [ ] Explain Sensors and their execution modes.
- [ ] Explain Hooks and Connections.
- [ ] Implement XCom push and pull.
- [ ] Explain Variables vs Connections vs XCom.
- [ ] Implement a DAG using TaskFlow API.
- [ ] Implement dynamic task mapping using `.expand()`.
- [ ] Explain `.partial()` and `.expand()`.
- [ ] Design a parallel ETL workflow.
- [ ] Explain retry, timeout, and failure handling.
- [ ] Explain how to scale Airflow using distributed executors.
- [ ] Explain how to monitor and troubleshoot failed DAG runs.

**SDE-2 expectation:** You should be able to design a production ETL pipeline using Airflow, explain how its scheduler and executor coordinate task execution, implement dependencies using Python DAGs, pass metadata through XCom, securely configure external connections, and scale processing using dynamic task mapping and distributed workers.

# 12.3 Advanced Workflow Engineering

## 1. Introduction

Advanced Workflow Engineering focuses on designing reliable, scalable, fault-tolerant, and maintainable workflows.

In Apache Airflow, defining a DAG is only the beginning. Production workflows must also handle:

- Task dependencies.
- Historical data processing.
- Duplicate execution.
- Transient failures.
- Retry policies.
- Secrets and credentials.
- Distributed execution.
- Kubernetes and Celery workers.
- DAG testing.
- Monitoring and observability.

### Real-world example: Telecom data pipeline

Suppose a telecom company processes network metrics from 10,000 devices every day.

The pipeline performs:

1. Extract network metrics.
2. Validate incoming records.
3. Transform the data.
4. Store results in AWS S3.
5. Update PostgreSQL.
6. Generate compliance reports.
7. Notify stakeholders.

Production challenges include:

- A source API becomes temporarily unavailable.
- A worker crashes while processing a region.
- The same DAG run executes again.
- Historical data must be reprocessed.
- Multiple regions need parallel processing.
- Credentials must be securely managed.
- A task takes longer than expected.

Advanced workflow engineering provides patterns to solve these problems.

---

## 2. Task Dependencies

Task dependencies define the execution order of tasks within a DAG.

Airflow uses a Directed Acyclic Graph (DAG) to represent these relationships.

### 2.1 Sequential dependencies

A task starts only after its upstream dependency satisfies the required trigger rule.

Example:

```text
Extract Data
     |
     v
Validate Data
     |
     v
Transform Data
     |
     v
Load Data
     |
     v
Generate Report
```

Python:

```python
extract >> validate >> transform >> load >> report
```

### 2.2 Parallel dependencies

Independent tasks can execute concurrently.

```text
             Extract Data
                  |
           +------+------+
           |             |
           v             v
       Process A      Process B
           |             |
           +------+------+
                  |
                  v
             Generate Report
```

Python:

```python
extract >> [process_a, process_b]

[process_a, process_b] >> generate_report
```

### 2.3 Dependency operators

| Operator | Meaning |
|---|---|
| `task_a >> task_b` | Task A is upstream of Task B |
| `task_a << task_b` | Task B is upstream of Task A |
| `task_a >> [task_b, task_c]` | A precedes B and C |
| `[task_a, task_b] >> task_c` | B and A precede C |

### 2.4 Trigger rules

Trigger rules determine when a task can execute based on the states of its upstream tasks.

Common trigger rules:

| Trigger rule | Behavior |
|---|---|
| `all_success` | All upstream tasks must succeed |
| `all_failed` | All upstream tasks must fail |
| `all_done` | All upstream tasks must reach a terminal state |
| `one_success` | At least one upstream task must succeed |
| `one_failed` | At least one upstream task must fail |
| `none_failed` | No upstream task may fail; skipped tasks are allowed |
| `none_failed_min_one_success` | No upstream task failed and at least one succeeded |
| `all_skipped` | All upstream tasks must be skipped |

The default is generally `all_success`.

### Example: Always execute cleanup

Suppose temporary files must be removed even when data processing fails.

```python
from airflow.decorators import dag, task
from airflow.operators.empty import EmptyOperator
from airflow.utils.trigger_rule import TriggerRule
from datetime import datetime


@dag(
    dag_id="cleanup_pipeline",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False
)
def cleanup_pipeline():

    @task
    def process_data():
        print("Processing data")

    cleanup = EmptyOperator(
        task_id="cleanup",
        trigger_rule=TriggerRule.ALL_DONE
    )

    process_data() >> cleanup


cleanup_pipeline()
```

`ALL_DONE` allows cleanup to run after upstream tasks reach terminal states, including failure.

**Important:** A downstream task with the default `all_success` rule can be skipped if an upstream task fails or is skipped. Select trigger rules based on the actual business requirement.

---

## 3. Backfills

Backfill means executing a DAG for historical data intervals that were not previously processed or need to be processed again.

### Example

A telecom company discovers that network metrics were incorrectly transformed for the previous five days.

The company needs to reprocess those historical intervals.

```text
Existing data:

December 08  SUCCESS
December 09  SUCCESS
December 10  FAILED
December 11  SUCCESS
December 12  SUCCESS

Required:

Reprocess December 08 - December 12
```

Backfill allows historical DAG runs to be created and executed.

### 3.1 Why backfills are needed

- Recover missed scheduled executions.
- Reprocess corrected business data.
- Apply a new transformation to historical data.
- Recover from an infrastructure outage.
- Rebuild analytics tables.
- Recalculate historical reports.

### 3.2 Airflow backfill command

In supported Airflow CLI versions, a backfill can be initiated using:

```bash
airflow dags backfill \
  -s 2026-12-08 \
  -e 2026-12-12 \
  telecom_metrics_pipeline
```

CLI options and behavior vary by Airflow version. Check the installed version's CLI help before using this in production.

### 3.3 Backfill execution flow

```text
Select Historical Date Range
             |
             v
Create Historical DAG Runs
             |
             v
Evaluate Task Dependencies
             |
             v
Execute Eligible Tasks
             |
             v
Store Historical Results
             |
             v
Monitor Execution
```

### 3.4 Backfill challenges

| Challenge | Solution |
|---|---|
| Duplicate records | Idempotent processing |
| Large historical workload | Controlled parallelism |
| Database overload | Pools and concurrency limits |
| API rate limits | Rate limiting and retry policies |
| Long execution time | Partitioned processing |
| Incorrect historical results | Validation and reconciliation |

### Important distinction

A backfill is an explicit historical processing operation. It is not simply the same thing as automatically scheduling a missed run through catchup.

---

## 4. Catchup

Catchup controls whether Airflow creates historical scheduled DAG runs for intervals between the DAG's start date and the current scheduling boundary.

### Example

Suppose:

```python
start_date = datetime(2026, 12, 1)
schedule = "@daily"
catchup = True
```

If the DAG becomes active several days later, Airflow may create runs for eligible historical intervals.

### Catchup enabled

```python
with DAG(
    dag_id="daily_pipeline",
    start_date=datetime(2026, 12, 1),
    schedule="@daily",
    catchup=True
) as dag:
    ...
```

Conceptually:

```text
Dec 01  DAG Run
Dec 02  DAG Run
Dec 03  DAG Run
Dec 04  DAG Run
Dec 05  DAG Run
...
```

### Catchup disabled

```python
with DAG(
    dag_id="daily_pipeline",
    start_date=datetime(2026, 12, 1),
    schedule="@daily",
    catchup=False
) as dag:
    ...
```

Airflow does not automatically create the full set of missed historical scheduled runs merely because the DAG was inactive.

### Catchup vs backfill

| Catchup | Backfill |
|---|---|
| Controls automatic historical scheduled runs | Explicitly requests historical processing |
| Configured in the DAG | Initiated as an operational action |
| Depends on schedule and start date | Uses a selected historical interval range |
| Can create many historical runs | Can target a specific range |
| Controlled using `catchup` | Managed through backfill mechanisms |

**Interview point:** Catchup is a DAG scheduling behavior; backfill is an explicit historical processing operation.

---

## 5. Data Intervals

Data intervals are one of the most important concepts in production Airflow.

A data interval represents the time range of data that a DAG run is responsible for processing.

### Example: Daily pipeline

Suppose a DAG runs daily.

```text
Data interval:

Start: December 12, 00:00
End:   December 13, 00:00
```

The DAG run associated with this interval processes data belonging to December 12.

The run may start after the interval ends.

### Important concepts

| Concept | Meaning |
|---|---|
| Logical date | Identifies the DAG run's scheduling context, commonly associated with the start of its data interval |
| Data interval start | Beginning of the data period |
| Data interval end | End of the data period |
| Actual execution time | When the task or DAG physically executes |
| DAG run | One execution of a DAG for a particular run context |

### Example

A daily DAG processes network metrics for December 12.

```text
Data interval:
Dec 12, 00:00 -------- Dec 13, 00:00
          |
          v
      Process Dec 12 data
          |
          v
   DAG executes after interval
   becomes eligible for scheduling
```

### Accessing data intervals

Airflow provides execution context values.

```python
from airflow.decorators import task
from airflow.operators.python import get_current_context


@task
def process_daily_metrics():

    context = get_current_context()

    start = context["data_interval_start"]
    end = context["data_interval_end"]

    print("Start:", start)
    print("End:", end)

    print(
        f"Processing metrics from {start} to {end}"
    )
```

### Why data intervals matter

Consider this SQL query:

```sql
SELECT *
FROM network_metrics
WHERE created_at >= :start_time
  AND created_at < :end_time;
```

Using the data interval ensures that each DAG run processes its intended time window.

The half-open interval `[start, end)` avoids processing the boundary timestamp twice in adjacent intervals.

### Time zones

Production pipelines should carefully handle:

- UTC vs local time.
- Daylight saving time.
- Time-zone-aware timestamps.
- Database timestamp conventions.
- Source-system timestamp consistency.

**Best practice:** Prefer UTC for internal processing and explicitly convert to business time zones when required.

---

## 6. Idempotent Tasks

An idempotent task produces the same intended business result when executed multiple times with the same input.

This is critical because Airflow tasks can be retried, cleared, backfilled, or executed again.

### Example: Non-idempotent task

```sql
INSERT INTO daily_metrics (
    device_id,
    metric_date,
    total_count
)
VALUES (
    1001,
    '2026-12-12',
    500
);
```

If the task executes twice, duplicate records may be inserted.

### Idempotent approach

Use a unique business key and an upsert.

PostgreSQL example:

```sql
INSERT INTO daily_metrics (
    device_id,
    metric_date,
    total_count
)
VALUES (
    1001,
    '2026-12-12',
    500
)
ON CONFLICT (device_id, metric_date)
DO UPDATE SET
    total_count = EXCLUDED.total_count;
```

Add a unique constraint:

```sql
ALTER TABLE daily_metrics
ADD CONSTRAINT uq_device_metric_date
UNIQUE (device_id, metric_date);
```

Now repeated processing updates the same logical record rather than creating duplicates.

### 6.1 Idempotency techniques

| Technique | Explanation |
|---|---|
| Unique business keys | Prevent duplicate logical records |
| UPSERT | Insert or update safely |
| Replace partition | Rebuild a specific date partition |
| Deterministic output paths | Use predictable file locations |
| Deduplication | Identify repeated input events |
| Processing ledger | Track completed business operations |
| Transactional writes | Keep related database changes atomic |

### 6.2 Idempotent file processing

Bad approach:

```python
filename = f"report_{random_value}.csv"
```

Every retry may create a different file.

Better approach:

```python
filename = "report_2026-12-12.csv"
```

Use a deterministic path based on the data interval or business identifier.

### 6.3 Idempotency in distributed workflows

Suppose a task:

1. Reads records from PostgreSQL.
2. Sends them to an external API.
3. Marks them as processed.

A failure after step 2 but before step 3 may cause the same request to be sent again.

Solutions include:

- Idempotency keys.
- External API deduplication.
- Transactional outbox patterns.
- Processing-status tracking.
- Reconciliation jobs.

**Important:** Airflow task retries do not automatically guarantee exactly-once business processing. Idempotency must be designed into the task and downstream systems.

---

## 7. Retry Strategies

Retries allow tasks to recover from temporary failures.

Examples:

- Network timeouts.
- Temporary API failures.
- Database connection issues.
- Rate-limit responses.
- Temporary cloud storage errors.

### 7.1 Basic retry configuration

```python
from datetime import datetime, timedelta

from airflow import DAG
from airflow.operators.python import PythonOperator


def fetch_data():

    print("Fetching data")


with DAG(
    dag_id="retry_example",
    start_date=datetime(2026, 1, 1),
    schedule=None,
    catchup=False,
    default_args={
        "retries": 3,
        "retry_delay": timedelta(minutes=2)
    }
) as dag:

    fetch_task = PythonOperator(
        task_id="fetch_data",
        python_callable=fetch_data
    )
```

If a task fails, Airflow can retry it according to the configured policy.

### 7.2 Retry-related parameters

| Parameter | Purpose |
|---|---|
| `retries` | Maximum number of retries after the initial attempt |
| `retry_delay` | Delay between retry attempts |
| `retry_exponential_backoff` | Increases retry delay exponentially |
| `max_retry_delay` | Caps the exponential retry delay |
| `execution_timeout` | Maximum allowed task execution duration |
| `on_retry_callback` | Callback invoked when a task is retried |

### 7.3 Exponential backoff

Instead of retrying every few seconds, the delay increases after each failure.

Example:

```text
Attempt 1: Immediate
Attempt 2: After 10 seconds
Attempt 3: After 20 seconds
Attempt 4: After 40 seconds
Attempt 5: After 80 seconds
```

This reduces pressure on an overloaded external system.

Example configuration:

```python
default_args = {
    "retries": 4,
    "retry_delay": timedelta(seconds=10),
    "retry_exponential_backoff": True,
    "max_retry_delay": timedelta(minutes=5)
}
```

Airflow applies its configured backoff behavior; exact delays can vary due to implementation details and jitter.

### 7.4 Retry only transient failures

Not all errors should be retried.

| Failure | Retry? |
|---|---|
| Temporary network failure | Usually yes |
| HTTP 429 rate limit | Usually yes, respecting `Retry-After` |
| HTTP 503 | Usually yes |
| Database temporary connection failure | Usually yes |
| Invalid input data | Usually no |
| Missing required business field | Usually no |
| Authentication failure | Usually no, unless credentials are being refreshed |
| Programming bug | Usually no |

### 7.5 Avoid retry storms

If hundreds of tasks fail simultaneously and all retry immediately, they can overload the same service.

Solutions:

- Exponential backoff.
- Jitter.
- Rate limiting.
- Airflow pools.
- Controlled concurrency.
- Circuit breakers in integration code.

**Interview point:** Retries improve resilience only when combined with bounded attempts, appropriate delays, and idempotent processing.

---

## 8. Failure Handling

Failure handling defines how a workflow behaves when tasks or external dependencies fail.

### 8.1 Common failure scenarios

| Failure | Example |
|---|---|
| Application failure | Python exception |
| Infrastructure failure | Worker crashes |
| Network failure | External API unavailable |
| Database failure | Connection timeout |
| Data failure | Invalid or incomplete records |
| Resource failure | Out-of-memory error |
| Dependency failure | Upstream task unsuccessful |

### 8.2 Failure propagation

Consider:

```text
Extract
   |
   v
Validate
   |
   v
Transform
   |
   v
Load
   |
   v
Report
```

If `Transform` fails, downstream tasks using the default `all_success` trigger rule generally do not execute.

Airflow records the failed task state and may retry it.

### 8.3 Failure callbacks

Airflow supports callbacks such as:

- `on_failure_callback`
- `on_retry_callback`
- `on_success_callback`
- `on_execute_callback`

Example:

```python
def notify_failure(context):

    task_instance = context["task_instance"]

    print(
        "Task failed:",
        task_instance.task_id
    )


default_args = {
    "retries": 2,
    "on_failure_callback": notify_failure
}
```

Callbacks can be used to integrate with alerting systems.

For production systems, callbacks should be lightweight and their own failures should be handled carefully.

### 8.4 Cleanup after failure

Use an appropriate trigger rule for cleanup tasks.

```python
from airflow.operators.empty import EmptyOperator
from airflow.utils.trigger_rule import TriggerRule


cleanup = EmptyOperator(
    task_id="cleanup",
    trigger_rule=TriggerRule.ALL_DONE
)
```

### 8.5 Dead-letter handling

For data pipelines, invalid records can be separated from valid records.

```text
             Input Data
                  |
                  v
             Validation
                  |
           +------+------+
           |             |
           v             v
       Valid Data    Invalid Data
           |             |
           v             v
      Process Data   Quarantine
           |             |
           v             v
       Load Data     Error Report
```

Invalid records should include sufficient information for diagnosis and controlled reprocessing.

### 8.6 Failure recovery strategy

A robust recovery approach:

1. Identify the failed task.
2. Inspect task logs.
3. Determine whether the failure is transient or permanent.
4. Fix the underlying issue.
5. Verify idempotency.
6. Retry or clear the appropriate task instances.
7. Validate downstream data.
8. Monitor the workflow after recovery.

**Important:** Clearing a task instance can cause it to execute again. Verify the side effects and idempotency before clearing production tasks.

---

## 9. SLA Monitoring

SLA means Service Level Agreement.

In workflow engineering, SLA-related monitoring checks whether workflows or tasks complete within an expected time.

Example:

A daily telecom compliance report must be available before 7:00 AM.

```text
Expected completion: 07:00 AM
Actual completion:   07:25 AM

Result: SLA breach
```

### 9.1 Airflow SLA concept

Historically, Airflow supported task-level `sla` configuration to monitor whether task instances missed an expected completion window.

However, SLA support and semantics differ across Airflow releases. In newer Airflow versions, the legacy task `sla` mechanism is deprecated or removed in favor of deadline-oriented monitoring features.

Do not assume that a legacy `sla` example works on every current Airflow version. Verify the installed release's documentation.

### 9.2 Workflow deadline monitoring

A production workflow can monitor:

- Expected DAG completion time.
- Task execution duration.
- Scheduling delay.
- Queue delay.
- Data availability deadline.
- End-to-end processing latency.

### 9.3 Example: Task execution timeout

```python
from datetime import timedelta

from airflow.decorators import task


@task(
    execution_timeout=timedelta(minutes=20)
)
def generate_report():

    print("Generating report")
```

If execution exceeds the configured limit, Airflow marks the task as failed due to timeout handling.

### 9.4 SLA vs SLO vs SLI

| Term | Meaning |
|---|---|
| SLI | Actual measured service indicator |
| SLO | Internal reliability or performance target |
| SLA | Formal commitment, often with business consequences |

Example:

- SLI: 95% of daily reports completed before 7 AM.
- SLO: At least 99% of reports completed before 7 AM each month.
- SLA: Contractual commitment to deliver reports by 7 AM.

### 9.5 Alerting

Alerts can be sent through:

- Email.
- Slack.
- Microsoft Teams.
- PagerDuty.
- Opsgenie.
- Custom webhook integrations.

Good alerts should contain:

- DAG ID.
- DAG run ID.
- Failed task ID.
- Logical date or data interval.
- Failure reason.
- Log location.
- Business impact.

---

## 10. Secrets Management

Airflow workflows often connect to databases, cloud platforms, APIs, and message brokers.

These systems require credentials.

Secrets management ensures credentials are stored and accessed securely.

### 10.1 Common secrets

- Database passwords.
- AWS access credentials.
- API keys.
- OAuth client secrets.
- Kafka credentials.
- Private keys.
- TLS certificates.

### 10.2 Bad practice: Hardcoded secrets

```python
# Never use this in production.

password = "MyDatabasePassword123"
```

Problems:

- Credentials may be committed to Git.
- Difficult to rotate.
- Exposed through code reviews.
- Difficult to control access.
- Can appear in logs or error messages.

### 10.3 Better approach: Airflow Connections

Store connection details in Airflow Connections.

```python
from airflow.providers.postgres.hooks.postgres import (
    PostgresHook
)


def fetch_data():

    hook = PostgresHook(
        postgres_conn_id="telecom_postgres"
    )

    return hook.get_records(
        "SELECT id FROM devices"
    )
```

The task references a connection ID rather than hardcoding database credentials.

### 10.4 Secrets backends

Airflow supports secrets backends that can retrieve connection and variable values from external systems.

Examples:

- AWS Secrets Manager.
- HashiCorp Vault.
- Google Cloud Secret Manager.
- Azure Key Vault.
- Environment-based configuration.

### 10.5 Example architecture

```text
              Airflow Task
                   |
                   v
          Request Connection
                   |
                   v
           Secrets Backend
                   |
           +-------+-------+
           |               |
           v               v
     AWS Secrets       HashiCorp Vault
           |               |
           +-------+-------+
                   |
                   v
          Retrieve Credentials
                   |
                   v
           Connect to Database
```

### 10.6 Security best practices

- Never hardcode credentials.
- Restrict secrets access.
- Use IAM roles or workload identity where supported.
- Rotate credentials periodically.
- Encrypt secrets at rest and in transit.
- Avoid printing secrets in task logs.
- Separate development and production credentials.
- Audit secret access.
- Use least-privilege permissions.

**Interview point:** Airflow Connections provide a convenient abstraction, while a secrets backend can provide centralized and externally managed credential storage.

---

## 11. Distributed Execution

Distributed execution allows multiple tasks to run across multiple processes, machines, or containers.

This is useful when workflows have high processing volume or need horizontal scaling.

### Example

Suppose a telecom pipeline processes 10,000 devices across 100 regions.

Processing everything on one machine may take too long.

Instead, the workflow can divide work across multiple workers.

```text
                 Airflow Scheduler
                        |
                        v
                     Executor
                        |
             +----------+----------+
             |          |          |
             v          v          v
          Worker 1   Worker 2   Worker 3
             |          |          |
             v          v          v
          Region A   Region B   Region C
             |          |          |
             +----------+----------+
                        |
                        v
                  Aggregate Results
```

### Advantages

- Horizontal scaling.
- Parallel processing.
- Better workload isolation.
- Improved throughput.
- Independent resource allocation.
- More flexible execution environments.

### Challenges

- Worker failures.
- Network communication.
- Task queue management.
- Resource contention.
- Distributed logging.
- Credential distribution.
- Retry coordination.
- Duplicate execution.

### Important design considerations

1. Make tasks idempotent.
2. Limit concurrency.
3. Use shared storage for intermediate data.
4. Keep XCom payloads small.
5. Configure appropriate task timeouts.
6. Monitor worker health.
7. Avoid excessive task creation.
8. Secure communication between components.

---

## 12. KubernetesExecutor

KubernetesExecutor executes Airflow task instances using Kubernetes pods.

The scheduler requests execution, and Kubernetes creates a pod for the task.

### Architecture

```text
              Airflow Scheduler
                      |
                      v
              KubernetesExecutor
                      |
                      v
               Kubernetes API
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Pod A        Pod B       Pod C
       Task A       Task B      Task C
          |           |           |
          v           v           v
       Execute     Execute     Execute
       Python      SQL Task    ETL Task
```

### How it works

1. Scheduler identifies a task ready for execution.
2. KubernetesExecutor requests a pod.
3. Kubernetes schedules the pod onto a suitable node.
4. The task executes inside the pod.
5. The task reports its result.
6. The pod is cleaned up according to configuration.

### Advantages

**1. Task isolation**

Each task can execute in its own pod.

**2. Resource management**

Different tasks can request different CPU and memory resources.

**3. Dynamic scaling**

Kubernetes schedules task pods according to available cluster capacity and resource constraints.

**4. Different environments**

Tasks can use different container images and dependencies when configured appropriately.

### Example Kubernetes resource configuration

An Airflow Kubernetes task can specify resource requirements conceptually like this:

```python
from kubernetes.client import models as k8s
from airflow.providers.cncf.kubernetes.operators.pod import (
    KubernetesPodOperator
)


process_task = KubernetesPodOperator(
    task_id="process_network_data",
    name="network-data-processor",
    namespace="airflow",
    image="python:3.12-slim",
    cmds=["python", "-c"],
    arguments=[
        "print('Processing network metrics')"
    ],
    container_resources=k8s.V1ResourceRequirements(
        requests={
            "cpu": "500m",
            "memory": "512Mi"
        },
        limits={
            "cpu": "1",
            "memory": "1Gi"
        }
    ),
)
```

This example uses `KubernetesPodOperator` to explicitly launch a pod. It is different from KubernetesExecutor, which creates pods to execute Airflow task instances.

### KubernetesExecutor vs KubernetesPodOperator

| KubernetesExecutor | KubernetesPodOperator |
|---|---|
| Executor for Airflow task instances | Operator that launches a Kubernetes pod |
| Controls how Airflow executes tasks | Defines a task that runs work in a pod |
| Can execute normal Airflow task instances in pods | Executes the specified pod workload |
| Configured at the Airflow deployment level | Configured in DAG code |

### Limitations

- Requires Kubernetes expertise.
- Pod startup adds overhead.
- Requires container image management.
- Requires appropriate RBAC and networking.
- Requires monitoring cluster capacity.
- Resource misconfiguration can cause pod scheduling failures.

### When to use KubernetesExecutor

- Large distributed pipelines.
- Containerized workloads.
- Strong task isolation requirements.
- Different task resource requirements.
- Kubernetes-native infrastructure.

---

## 13. CeleryExecutor

CeleryExecutor distributes Airflow tasks to Celery workers using a message broker.

It is suitable for distributed execution using a worker pool.

### Architecture

```text
              Airflow Scheduler
                      |
                      v
                CeleryExecutor
                      |
                      v
                Message Broker
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Worker 1    Worker 2    Worker 3
          |           |           |
          v           v           v
        Task A      Task B      Task C
```

### Main components

| Component | Responsibility |
|---|---|
| Scheduler | Identifies tasks ready for execution |
| CeleryExecutor | Dispatches tasks to the Celery infrastructure |
| Message broker | Queues task messages |
| Celery worker | Executes assigned tasks |
| Result backend | Supports result tracking where required by the deployment |

Common message brokers include Redis and RabbitMQ, subject to supported configuration.

### How it works

1. Scheduler identifies an eligible task.
2. CeleryExecutor sends the task for dispatch.
3. Broker queues the task.
4. An available Celery worker receives it.
5. Worker executes the task.
6. Execution state is communicated back to Airflow.

### Advantages

- Multiple distributed workers.
- Flexible worker scaling.
- Efficient for many independent tasks.
- Supports centralized task dispatch.
- Works across multiple worker machines.

### Challenges

- Requires broker infrastructure.
- Requires worker monitoring.
- Broker availability becomes important.
- Worker capacity must be managed.
- Dependency versions must be compatible.
- Distributed networking and credentials need careful configuration.

### When to use CeleryExecutor

Use it when:

- You need a distributed worker pool.
- Tasks share a compatible execution environment.
- You want to scale workers independently.
- You already operate Celery infrastructure.

---

## 14. KubernetesExecutor vs CeleryExecutor

| Feature | KubernetesExecutor | CeleryExecutor |
|---|---|---|
| Execution model | Kubernetes pods | Celery worker pool |
| Isolation | Pod per task instance | Worker processes |
| Scaling | Kubernetes scheduling and capacity | Add or remove workers |
| Infrastructure | Kubernetes cluster | Message broker and workers |
| Startup overhead | Pod creation overhead | Existing worker can receive tasks quickly |
| Resource configuration | Per-pod CPU and memory | Primarily worker-level capacity |
| Dependencies | Container images | Worker environment |
| Best fit | Containerized, isolated workloads | Distributed worker-pool workloads |

### Which one should you choose?

Choose KubernetesExecutor when you need isolated task environments and Kubernetes-native resource management.

Choose CeleryExecutor when you need a distributed pool of workers and efficient execution of many tasks using a shared environment.

There is no universally best executor. Selection depends on workload, operational complexity, infrastructure, and scaling requirements.

---

## 15. DAG Testing

DAG testing verifies that workflows are correctly defined and that task logic behaves as expected.

Testing is important because an invalid DAG can disrupt production data processing.

### Types of Airflow testing

| Test type | Purpose |
|---|---|
| DAG import test | Checks whether DAG files load successfully |
| DAG structure test | Checks tasks and dependencies |
| Unit test | Tests individual task logic |
| Integration test | Tests external system interactions |
| DAG execution test | Runs task or DAG execution in a test environment |
| Data validation test | Checks output correctness |

### 15.1 DAG import test

A basic import test checks whether Python files contain syntax or import errors.

```python
from airflow.models import DagBag


def test_dag_import():

    dag_bag = DagBag(
        dag_folder="dags/",
        include_examples=False
    )

    assert len(dag_bag.import_errors) == 0
```

### 15.2 DAG structure test

```python
from airflow.models import DagBag


def test_pipeline_structure():

    dag_bag = DagBag(
        dag_folder="dags/",
        include_examples=False
    )

    dag = dag_bag.get_dag(
        "telecom_metrics_pipeline"
    )

    assert dag is not None

    assert "fetch_data" in dag.task_ids

    assert "validate_data" in dag.task_ids

    assert "generate_report" in dag.task_ids

    assert dag.has_task("fetch_data")
```

### 15.3 Test task dependencies

```python
def test_task_dependencies():

    dag_bag = DagBag(
        dag_folder="dags/",
        include_examples=False
    )

    dag = dag_bag.get_dag(
        "telecom_metrics_pipeline"
    )

    validate = dag.get_task("validate_data")

    assert "fetch_data" in validate.upstream_task_ids
```

### 15.4 Unit testing task logic

Keep business logic separate from Airflow-specific orchestration where possible.

Business function:

```python
def calculate_total_metrics(records):

    return sum(
        record["count"]
        for record in records
    )
```

Unit test:

```python
def test_calculate_total_metrics():

    records = [
        {"count": 100},
        {"count": 200},
        {"count": 300}
    ]

    result = calculate_total_metrics(records)

    assert result == 600
```

### 15.5 Integration testing

Test external dependencies in a controlled environment.

Examples:

- PostgreSQL integration.
- AWS S3 integration.
- Kafka integration.
- REST API integration.

Use test credentials and test infrastructure, never production credentials.

### 15.6 Testing best practices

- Keep business logic independent of DAG code.
- Test DAG imports.
- Test task dependencies.
- Test retry configuration.
- Test failure paths.
- Test idempotency.
- Mock external services in unit tests.
- Use Testcontainers or dedicated test services for integration tests.
- Validate output data.
- Run tests in CI/CD before deployment.

**Important:** Airflow testing APIs and recommended patterns can differ by release. Align test utilities with the installed Airflow version.

---

## 16. Workflow Observability

Workflow observability means understanding what is happening inside a workflow using metrics, logs, traces, and execution metadata.

It helps teams identify failures, performance bottlenecks, scheduling delays, and data-quality problems.

### 16.1 Three pillars of observability

| Pillar | What it provides | Example |
|---|---|---|
| Metrics | Numeric measurements over time | Task failure rate |
| Logs | Detailed execution events | Python exception |
| Traces | End-to-end execution path | API call latency across services |

### 16.2 Metrics

Important Airflow metrics include:

- DAG run success rate.
- DAG run failure rate.
- Task duration.
- Task retry count.
- Task queue time.
- Scheduler heartbeat.
- Worker utilization.
- Running task count.
- Queued task count.
- Pool utilization.
- Scheduling delay.

Example:

```text
DAG: telecom_metrics_pipeline

Success rate:        98%
Failure rate:         2%
Average duration:    12 min
Retry count:         15
Queued tasks:         8
```

### 16.3 Logs

Task logs help diagnose execution failures.

Example:

```text
Task ID: transform_metrics

INFO: Reading input records
INFO: Processing 50000 records
ERROR: Database connection timeout
ERROR: Task execution failed
```

Logs should include:

- DAG ID.
- DAG run ID.
- Task ID.
- Data interval.
- Processing identifiers.
- Error details.

Never log credentials, access tokens, or sensitive business data unnecessarily.

### 16.4 Tracing

Distributed tracing helps follow operations across systems.

Example:

```text
Airflow Task
     |
     v
REST API
     |
     v
Spring Boot Microservice
     |
     v
Kafka
     |
     v
Database
```

A trace ID can help connect logs and spans across systems.

OpenTelemetry can be used to instrument supported services and propagate trace context.

Airflow task-level tracing may require additional instrumentation or integration; do not assume that every deployment automatically creates end-to-end traces.

### 16.5 Monitoring tools

| Tool | Purpose |
|---|---|
| Airflow UI | DAG and task execution monitoring |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |
| OpenTelemetry | Instrumentation and telemetry collection |
| Jaeger | Distributed tracing |
| Zipkin | Distributed tracing |
| Elasticsearch | Log indexing and search |
| Kibana | Log visualization |

### 16.6 Workflow observability architecture

```text
               Apache Airflow
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Metrics      Logs       Traces
          |           |           |
          v           v           v
      Prometheus  Log Platform  OpenTelemetry
          |           |           |
          v           v           v
        Grafana     Kibana       Jaeger
          |           |           |
          +-----------+-----------+
                      |
                      v
                Alerting System
                      |
                      v
              Engineering Team
```

The exact telemetry pipeline depends on the deployment and integrations.

### 16.7 Useful alerts

| Alert | Why it matters |
|---|---|
| DAG run failed | Pipeline did not complete |
| Task retry count high | External dependency may be unstable |
| Task duration increased | Performance degradation |
| Scheduler heartbeat missing | Scheduling may be unavailable |
| Queue time high | Worker capacity may be insufficient |
| Backlog increasing | Processing capacity is below demand |
| Deadline missed | Business delivery commitment may be breached |
| Data quality check failed | Pipeline output may be incorrect |

### 16.8 Business-level observability

Technical success does not always mean business success.

For example, an Airflow task may complete successfully but process zero records.

Monitor business metrics such as:

- Number of records extracted.
- Number of valid records.
- Number of rejected records.
- Number of records loaded.
- Number of devices processed.
- Compliance controls updated.
- Report generation status.

**Important:** Monitor both workflow execution and the correctness of business output.

---

## 17. Production Architecture: Enterprise Telecom Workflow

Consider an enterprise Telecom Governance platform.

The platform processes compliance controls and network metrics from multiple systems.

### Architecture

```text
             Source Systems
          +--------+--------+
          |        |        |
          v        v        v
       NMS/EMS   ServiceNow  Qualys
          |        |        |
          +--------+--------+
                   |
                   v
              Apache Airflow
                   |
              DAG Scheduler
                   |
                   v
                 Executor
                   |
          +--------+--------+
          |                 |
          v                 v
    Kubernetes Pods    Celery Workers
          |                 |
          +--------+--------+
                   |
                   v
             Data Processing
                   |
          +--------+--------+
          |                 |
          v                 v
       AWS S3          PostgreSQL
          |                 |
          +--------+--------+
                   |
                   v
          Spring Boot Services
                   |
                   v
           Governance Platform
                   |
                   v
            Compliance Reports
```

### Engineering decisions

| Requirement | Design choice |
|---|---|
| Scheduled data collection | Airflow DAG |
| External API access | Hooks and Connections |
| Parallel region processing | Dynamic task mapping |
| Large data storage | AWS S3 |
| Metadata exchange | XCom |
| Historical correction | Backfill |
| Missed scheduled intervals | Catchup where appropriate |
| Duplicate protection | Idempotent processing |
| Temporary API failures | Bounded retries |
| Distributed execution | KubernetesExecutor or CeleryExecutor |
| Credential management | Secrets backend |
| Automated validation | DAG and unit tests |
| Production monitoring | Metrics, logs, traces, alerts |

### Example failure scenario

Suppose the ServiceNow API is temporarily unavailable.

1. Airflow executes the extraction task.
2. The API returns a temporary failure.
3. The task enters retry handling.
4. Airflow retries according to the configured backoff.
5. If the task eventually succeeds, downstream tasks continue.
6. If retries are exhausted, the task fails.
7. Failure notification is triggered.
8. Operators inspect logs and recover the affected workflow.
9. Idempotency prevents duplicate updates during recovery.

---

## 18. Airflow vs Kafka: Workflow Orchestration vs Event Streaming

These technologies solve different problems and can work together.

| Feature | Apache Airflow | Apache Kafka |
|---|---|---|
| Primary purpose | Workflow orchestration | Event streaming |
| Execution model | Scheduled and dependency-driven tasks | Continuous event production and consumption |
| Main abstraction | DAG and task | Topic and partition |
| Typical workload | ETL, batch pipelines, reports | Real-time events and streaming |
| Scheduling | Built-in DAG scheduling | Consumer polling and event delivery |
| Retry | Task-level retry policies | Consumer/application retry patterns |
| State | DAG and task execution metadata | Offsets and stream state |
| Example | Daily network metrics processing | Real-time network alerts |

### Combined architecture

```text
               NMS/EMS Devices
                      |
                      v
                    Kafka
                      |
             +--------+--------+
             |                 |
             v                 v
       Real-time Consumer   Raw Event Storage
             |                 |
             v                 v
      Spring Boot Service   AWS S3
                               |
                               v
                         Apache Airflow
                               |
                               v
                       Batch Processing
                               |
                               v
                       Compliance Reports
```

Use Kafka for continuous event ingestion and Airflow for scheduled or dependency-driven processing.

Airflow should not normally be used as a substitute for a real-time event-streaming engine.

---

## 19. Common Production Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Non-idempotent tasks | Duplicate business effects | Use unique keys and upserts |
| Unlimited retries | Can overload external systems | Use bounded retries and backoff |
| Hardcoded secrets | Credential exposure | Use Connections and secrets backends |
| Large XCom payloads | Metadata storage and performance issues | Store data externally |
| Too many parallel tasks | Resource exhaustion | Configure concurrency and pools |
| Uncontrolled backfills | Database and API overload | Backfill in controlled ranges |
| Incorrect catchup settings | Unexpected historical runs | Configure deliberately |
| Missing timeouts | Tasks may run indefinitely | Set execution timeouts |
| No data validation | Incorrect output may be treated as success | Add validation tasks |
| No workflow alerts | Failures may go unnoticed | Configure operational alerts |
| Heavy DAG parsing | Scheduler performance degradation | Keep DAG imports lightweight |
| Manual production recovery without checks | Duplicate or inconsistent output | Verify idempotency and data state |

---

## 20. Advanced Workflow Engineering Interview Questions

### Q1. What is the difference between catchup and backfill?

Catchup controls automatic creation of historical scheduled DAG runs. Backfill explicitly initiates processing for a selected historical range.

### Q2. What is a data interval?

A data interval represents the time period of data a particular DAG run is responsible for processing.

### Q3. What is the difference between logical date and actual execution time?

Logical date identifies the scheduling context of a DAG run. Actual execution time is when the task physically starts or runs.

### Q4. Why should Airflow tasks be idempotent?

Tasks may be retried, cleared, backfilled, or executed more than once. Idempotency prevents repeated execution from creating duplicate or inconsistent business results.

### Q5. How do you implement idempotency in a database pipeline?

Use unique business keys, database constraints, upserts, deterministic processing windows, and transactions where appropriate.

### Q6. How do you configure retries in Airflow?

Configure `retries`, `retry_delay`, and optionally `retry_exponential_backoff` and `max_retry_delay`.

### Q7. Should every failure be retried?

No. Temporary network failures and service-unavailable errors are often retryable. Invalid input, programming errors, and permanent authentication failures generally need correction rather than repeated execution.

### Q8. How do you handle task failure?

Inspect logs, classify the failure, apply retries for transient errors, notify operators, fix the underlying issue, and safely rerun the task after verifying idempotency.

### Q9. What is a trigger rule?

A trigger rule defines the upstream task states required before a downstream task can execute.

### Q10. How do you run cleanup even when upstream tasks fail?

Configure the cleanup task with an appropriate rule such as `TriggerRule.ALL_DONE`.

### Q11. How do you monitor workflow SLAs?

Track task durations, DAG completion deadlines, scheduling delay, queue time, and business delivery targets. Configure alerts when expected deadlines are missed.

### Q12. How do you manage secrets in Airflow?

Use Airflow Connections and external secrets backends such as AWS Secrets Manager or HashiCorp Vault. Avoid hardcoding credentials in DAG code.

### Q13. What is distributed execution?

It is the execution of tasks across multiple processes, workers, or machines to improve scalability, throughput, and isolation.

### Q14. Explain KubernetesExecutor.

KubernetesExecutor creates Kubernetes pods for Airflow task instances, allowing isolated execution environments and per-task resource configuration.

### Q15. What is the difference between KubernetesExecutor and KubernetesPodOperator?

KubernetesExecutor controls how Airflow task instances execute. KubernetesPodOperator is an individual DAG task that launches a Kubernetes pod to run a workload.

### Q16. Explain CeleryExecutor.

CeleryExecutor distributes task execution to Celery workers through a message broker such as Redis or RabbitMQ.

### Q17. When would you choose CeleryExecutor over KubernetesExecutor?

I would choose CeleryExecutor when I need a distributed worker pool and most tasks share a compatible runtime environment. KubernetesExecutor is more suitable when task isolation and per-task container environments are important.

### Q18. How do you test an Airflow DAG?

I would test DAG imports, task definitions, dependencies, individual business functions, retry behavior, failure paths, and external integrations.

### Q19. How do you troubleshoot a slow DAG?

I would examine scheduling delay, queue time, task execution duration, worker utilization, database performance, external API latency, and resource consumption. Then I would identify whether the bottleneck is orchestration, infrastructure, or business processing.

### Q20. How do you design a production-grade Airflow pipeline?

I would use clearly separated tasks, explicit dependencies, appropriate data intervals, idempotent processing, bounded retries, execution timeouts, secure Connections, distributed execution where necessary, automated DAG tests, and metrics/logging/alerting.

### Q21. How do you safely reprocess historical data?

I would identify the affected data intervals, verify that tasks are idempotent, assess downstream impact, limit concurrency, execute controlled backfills, and reconcile the resulting data.

### Q22. What is the difference between task retry and DAG retry?

Retry is primarily configured at the task level. A failed task can be retried while the DAG run remains in progress. A DAG run itself is not simply retried as one atomic operation; recovery usually involves task retries, clearing tasks, or creating another run.

### Q23. What is the difference between Airflow task success and business success?

Task success means the task completed without an execution failure. Business success additionally requires that the expected records were processed correctly and the required outcome was achieved.

### Q24. How do you prevent a backfill from overwhelming a production database?

Use limited backfill ranges, Airflow pools, task concurrency controls, database connection limits, controlled worker capacity, and appropriate API/database rate limits.

---

## 21. Quick Revision Cheat Sheet

| Concept | Quick explanation |
|---|---|
| Task dependencies | Define task execution order |
| Trigger rules | Determine when downstream tasks can run |
| Backfill | Explicitly process historical intervals |
| Catchup | Controls automatic historical scheduled runs |
| Data interval | Time range of data processed by a DAG run |
| Logical date | Scheduling context of a DAG run |
| Idempotency | Repeated execution produces the same intended business result |
| Retry | Re-executes failed tasks |
| Exponential backoff | Increases delay between retries |
| Failure callback | Executes notification or handling logic on failure |
| SLA monitoring | Monitors expected completion commitments |
| Secrets backend | Retrieves credentials from secure external storage |
| Distributed execution | Runs tasks across multiple execution environments |
| KubernetesExecutor | Runs task instances in Kubernetes pods |
| CeleryExecutor | Dispatches tasks to distributed Celery workers |
| DAG testing | Validates DAG definitions and behavior |
| Observability | Understands execution using metrics, logs, and traces |
| XCom | Passes small values between tasks |
| Airflow Pool | Limits concurrent use of a shared resource |

### Important comparisons

| Compare | Difference |
|---|---|
| Catchup vs Backfill | Automatic historical scheduling vs explicit historical processing |
| Logical date vs Execution time | Scheduling context vs physical execution |
| Retry vs Backfill | Reattempt a task vs process historical intervals |
| Idempotency vs Exactly-once | Safe repeated effects vs a stronger end-to-end processing guarantee |
| KubernetesExecutor vs CeleryExecutor | Pod-based execution vs distributed worker pool |
| KubernetesExecutor vs KubernetesPodOperator | Airflow execution strategy vs individual pod-launching task |
| Metrics vs Logs vs Traces | Measurements vs event details vs execution path |
| SLA vs SLO vs SLI | Commitment vs target vs measurement |
| Task success vs Business success | Execution status vs correct business outcome |

---

## 22. SDE-2 Interview Preparation Checklist

- [ ] Explain task dependencies and parallel execution.
- [ ] Explain Airflow trigger rules.
- [ ] Implement cleanup using `ALL_DONE`.
- [ ] Explain backfill and catchup.
- [ ] Explain logical date and data intervals.
- [ ] Write tasks using data interval boundaries.
- [ ] Explain why tasks must be idempotent.
- [ ] Implement database upserts for duplicate protection.
- [ ] Configure bounded retries and exponential backoff.
- [ ] Differentiate transient and permanent failures.
- [ ] Implement task failure callbacks.
- [ ] Explain task timeouts and deadline monitoring.
- [ ] Explain SLA, SLO, and SLI.
- [ ] Securely configure Airflow Connections.
- [ ] Explain AWS Secrets Manager and HashiCorp Vault integration.
- [ ] Explain distributed execution architecture.
- [ ] Compare KubernetesExecutor and CeleryExecutor.
- [ ] Differentiate KubernetesExecutor and KubernetesPodOperator.
- [ ] Write DAG import and dependency tests.
- [ ] Unit test task business logic.
- [ ] Explain workflow metrics, logs, and traces.
- [ ] Design alerts for task failures and delayed pipelines.
- [ ] Design a production-grade ETL pipeline.
- [ ] Explain safe historical reprocessing.
- [ ] Troubleshoot a failed or slow production DAG.

**SDE-2 expectation:** You should be able to design an Airflow workflow that safely processes both current and historical data, handles retries without duplicate business effects, scales across distributed workers, securely accesses external systems, and provides enough observability for production troubleshooting.

# 12.4 Data Pipeline Design

## 1. Introduction

Data Pipeline Design focuses on building systems that collect, process, validate, transform, and deliver data from different sources to downstream applications.

A data pipeline automates the movement of data between systems.

### Real-world example: Telecom data pipeline

Suppose a telecom company collects network metrics from 10,000 devices.

Data comes from:
- NMS (Network Management System).
- EMS (Element Management System).
- ServiceNow.
- Qualys.
- Internal Spring Boot microservices.
- PostgreSQL databases.
- Kafka topics.

The company needs to process this data and generate operational dashboards and compliance reports.

A typical pipeline looks like this:

```text
       Source Systems
             |
             v
        Data Ingestion
             |
             v
       Raw Data Storage
             |
             v
     Data Transformation
             |
             v
       Data Validation
             |
             v
       Curated Data
             |
       +-----+------+
       |            |
       v            v
   Data Lake    Data Warehouse
       |            |
       +-----+------+
             |
             v
      Analytics / Reports
```

A production-grade pipeline should provide:

- Reliable ingestion.
- Correct transformations.
- Data validation.
- Duplicate prevention.
- Incremental processing.
- Historical recovery.
- Data lineage.
- Monitoring and observability.
- Scalable storage.

---

## 2. ETL vs ELT

ETL and ELT are two common approaches to data integration.

### 2.1 ETL — Extract, Transform, Load

ETL means:

1. Extract data from source systems.
2. Transform the data in a processing layer.
3. Load the transformed data into the destination.

```text
     Source Systems
            |
            v
         Extract
            |
            v
        Transform
            |
            v
          Load
            |
            v
       Data Warehouse
```

### Example

Suppose a telecom company receives network metrics:

```json
{
  "deviceId": "R101",
  "cpu": "75",
  "region": "Bengaluru"
}
```

During transformation:

- Convert CPU from string to numeric.
- Validate the device ID.
- Normalize region names.
- Remove invalid records.
- Calculate additional metrics.

The transformed data is loaded into the warehouse.

### ETL implementation example

```python
def extract():
    return [
        {
            "deviceId": "R101",
            "cpu": "75",
            "region": "Bengaluru"
        }
    ]


def transform(records):

    result = []

    for record in records:

        result.append({
            "device_id": record["deviceId"],
            "cpu_usage": float(record["cpu"]),
            "region": record["region"].upper()
        })

    return result


def load(records):

    print("Loading records:", records)


raw_data = extract()

processed_data = transform(raw_data)

load(processed_data)
```

### 2.2 ELT — Extract, Load, Transform

ELT means:

1. Extract data from source systems.
2. Load raw data into the destination.
3. Transform the data inside the destination platform.

```text
      Source Systems
             |
             v
           Extract
             |
             v
       Raw Data Storage
             |
             v
        Transform Data
             |
             v
       Curated Data
             |
             v
        Analytics
```

### Example

Instead of transforming network metrics before storing them, load the raw data into a data lake or warehouse.

Then execute SQL transformations inside the destination platform.

```sql
INSERT INTO curated_network_metrics (
    device_id,
    cpu_usage,
    region
)
SELECT
    device_id,
    CAST(cpu AS DECIMAL(5,2)),
    UPPER(region)
FROM raw_network_metrics
WHERE cpu IS NOT NULL;
```

### ETL vs ELT comparison

| Feature | ETL | ELT |
|---|---|---|
| Full form | Extract, Transform, Load | Extract, Load, Transform |
| Transformation location | Separate processing layer | Destination platform |
| Data loading | Transformed data is loaded | Raw data is loaded first |
| Storage | Often requires intermediate processing | Often uses scalable lake or warehouse storage |
| Processing | External ETL engine | Warehouse or lakehouse compute |
| Flexibility | Depends on transformation design | Raw data can be transformed repeatedly |
| Common tools | Airflow, Spark, custom ETL | dbt, Snowflake, BigQuery, Spark |
| Suitable for | Controlled transformation before loading | Large-scale analytical processing |

### When should you use ETL?

- Data must be cleaned before entering the destination.
- Destination systems have limited transformation capabilities.
- Sensitive fields must be masked before storage.
- Transformation requires specialized external processing.

### When should you use ELT?

- The destination has powerful compute capabilities.
- Raw data must be retained for future analysis.
- Multiple teams need different transformations.
- Warehouse-native SQL processing is preferred.

**Interview point:** ETL transforms before loading, whereas ELT loads raw data first and transforms it inside the destination.

---

## 3. Data Ingestion

Data ingestion is the process of collecting data from source systems and moving it into a data processing or storage platform.

It is the first major stage of a data pipeline.

### 3.1 Data sources

Common sources include:

| Source | Example |
|---|---|
| Relational databases | MySQL, PostgreSQL, Oracle |
| NoSQL databases | MongoDB, Cassandra |
| REST APIs | ServiceNow, Qualys |
| Message brokers | Apache Kafka |
| Files | CSV, JSON, XML, Parquet |
| Cloud storage | AWS S3 |
| Application logs | Spring Boot application logs |
| Network systems | NMS, EMS |

### 3.2 Types of data ingestion

**A. Batch ingestion**

Data is collected periodically.

Example:

A pipeline collects all network metrics every day at midnight.

```text
00:00 - Collect Data
01:00 - Process Data
02:00 - Load Data
03:00 - Generate Reports
```

Suitable for:

- Daily reports.
- Historical analytics.
- Compliance processing.
- Periodic database synchronization.

**B. Streaming ingestion**

Data is collected continuously as events arrive.

Example:

Network devices continuously publish performance events to Kafka.

```text
Network Devices
       |
       v
     Kafka
       |
       v
Kafka Consumer
       |
       v
Real-time Processing
       |
       v
Database / Dashboard
```

Suitable for:

- Real-time monitoring.
- Fraud detection.
- Network alerts.
- Live dashboards.

**C. Micro-batch ingestion**

Data is collected in small batches at short intervals.

Example:

Process events every 30 seconds instead of processing each event independently or waiting for a daily batch.

### 3.3 Batch vs streaming ingestion

| Feature | Batch | Streaming |
|---|---|---|
| Processing | Periodic | Continuous |
| Latency | Higher | Lower |
| Data volume | Large periodic batches | Continuous event flow |
| Complexity | Usually simpler | More operational complexity |
| Example | Daily compliance report | Real-time network alert |
| Technologies | Airflow, Spark Batch | Kafka, Flink, Spark Streaming |

### 3.4 Ingestion architecture

```text
       Source Systems
             |
      +------+------+
      |      |      |
      v      v      v
     API    Kafka  Database
      |      |      |
      +------+------+
             |
             v
      Ingestion Layer
             |
             v
       Raw Data Storage
             |
             v
      Processing Pipeline
```

### 3.5 Important ingestion considerations

- Source availability.
- API rate limits.
- Authentication.
- Network failures.
- Duplicate events.
- Data format compatibility.
- Schema changes.
- Timestamp consistency.
- Checkpoint management.
- Ingestion monitoring.

### Example: API ingestion with Python

```python
import requests


def ingest_network_metrics():

    response = requests.get(
        "https://example.com/api/network-metrics",
        timeout=10
    )

    response.raise_for_status()

    return response.json()
```

In production, add authentication, bounded retries, rate limiting, response validation, and secure credential management.

**Interview point:** Ingestion should preserve source information and enough metadata to support validation, deduplication, replay, and troubleshooting.

---

## 4. Data Transformation

Data transformation converts raw data into a consistent, structured, and useful format.

Source systems often provide data in different formats.

Transformation makes that data suitable for analytics and downstream applications.

### 4.1 Common transformation operations

| Operation | Example |
|---|---|
| Type conversion | String to integer |
| Filtering | Remove invalid records |
| Normalization | Standardize region names |
| Deduplication | Remove duplicate device records |
| Aggregation | Calculate average CPU usage |
| Joining | Combine device and region data |
| Enrichment | Add device metadata |
| Masking | Hide sensitive information |
| Formatting | Convert timestamps to UTC |
| Derivation | Calculate utilization percentage |

### 4.2 Example: Raw data

```json
[
  {
    "deviceId": "R101",
    "cpu": "75",
    "region": "bengaluru"
  },
  {
    "deviceId": "R102",
    "cpu": "90",
    "region": "BENGALURU"
  }
]
```

### Transformed data

```json
[
  {
    "device_id": "R101",
    "cpu_usage": 75.0,
    "region": "BENGALURU"
  },
  {
    "device_id": "R102",
    "cpu_usage": 90.0,
    "region": "BENGALURU"
  }
]
```

### 4.3 Transformation using Python

```python
def transform_metrics(records):

    transformed = []

    for record in records:

        transformed.append({
            "device_id": record["deviceId"],
            "cpu_usage": float(record["cpu"]),
            "region": record["region"].upper()
        })

    return transformed
```

### 4.4 Aggregation example

Suppose the company wants average CPU usage by region.

```sql
SELECT
    region,
    AVG(cpu_usage) AS avg_cpu_usage
FROM network_metrics
GROUP BY region;
```

### 4.5 Transformation using SQL

```sql
INSERT INTO curated_metrics (
    device_id,
    cpu_usage,
    region,
    metric_date
)
SELECT
    device_id,
    CAST(cpu AS DECIMAL(5,2)),
    UPPER(region),
    CAST(metric_timestamp AS DATE)
FROM raw_metrics
WHERE
    device_id IS NOT NULL
    AND cpu IS NOT NULL;
```

### 4.6 Transformation best practices

- Keep raw data unchanged where possible.
- Make transformations deterministic.
- Separate business logic from orchestration code.
- Use explicit schemas.
- Validate data types.
- Handle null values.
- Make transformations testable.
- Version important transformation logic.
- Track source and processing timestamps.

**Important:** Preserve raw input data when historical reprocessing or auditability is important.

---

## 5. Data Validation

Data validation checks whether incoming or transformed data follows the expected structure and rules.

It prevents invalid data from reaching downstream systems.

### Example

Expected network metric:

```json
{
  "device_id": "R101",
  "cpu_usage": 75.5,
  "region": "BENGALURU"
}
```

Validation rules:

- `device_id` must not be null.
- `cpu_usage` must be between 0 and 100.
- `region` must be present.
- `cpu_usage` must be numeric.

### 5.1 Types of validation

| Validation | Purpose |
|---|---|
| Schema validation | Check structure and data types |
| Required-field validation | Check mandatory fields |
| Range validation | Check numeric boundaries |
| Format validation | Validate dates, emails, identifiers |
| Referential validation | Check related records exist |
| Uniqueness validation | Detect duplicate keys |
| Business-rule validation | Check domain-specific rules |
| Cross-field validation | Check relationships between fields |

### 5.2 Python validation example

```python
def validate_metric(record):

    required_fields = [
        "device_id",
        "cpu_usage",
        "region"
    ]

    for field in required_fields:

        if field not in record or record[field] is None:
            raise ValueError(
                f"Missing required field: {field}"
            )

    cpu = record["cpu_usage"]

    if not isinstance(cpu, (int, float)):
        raise ValueError("CPU usage must be numeric")

    if cpu < 0 or cpu > 100:
        raise ValueError("Invalid CPU usage")

    return True
```

### 5.3 Schema validation

A schema defines the expected structure of data.

Example using JSON Schema conceptually:

```json
{
  "type": "object",
  "required": [
    "device_id",
    "cpu_usage",
    "region"
  ],
  "properties": {
    "device_id": {
      "type": "string"
    },
    "cpu_usage": {
      "type": "number",
      "minimum": 0,
      "maximum": 100
    },
    "region": {
      "type": "string"
    }
  }
}
```

### 5.4 Validation failure handling

Do not always fail an entire pipeline because of a small number of invalid records.

A common approach is to separate valid and invalid records.

```text
             Raw Records
                  |
                  v
              Validation
                  |
           +------+------+
           |             |
           v             v
       Valid Data    Invalid Data
           |             |
           v             v
       Processing    Quarantine
           |             |
           v             v
        Database     Error Report
```

The correct strategy depends on business criticality.

For example:

- A missing device identifier may make a record unusable.
- A missing optional description may not require rejection.
- A corrupted financial or compliance field may require the entire batch to be blocked.

### 5.5 Validation libraries and tools

- Great Expectations.
- AWS Glue Data Quality.
- Deequ.
- Pandera.
- Pydantic.
- JSON Schema.
- dbt tests.

**Interview point:** Validation checks individual records and structural/business rules, while data quality evaluates whether the dataset is reliable overall.

---

## 6. Data Quality

Data quality measures whether data is suitable for its intended business purpose.

A pipeline can execute successfully and still produce poor-quality data.

### Example

A daily network pipeline processes 100,000 records.

However:

- 5,000 records contain missing device IDs.
- 2,000 records contain invalid CPU values.
- 1,000 records are duplicates.

The pipeline may technically succeed, but its output is not reliable.

### 6.1 Main dimensions of data quality

| Dimension | Meaning | Example |
|---|---|---|
| Accuracy | Data correctly represents reality | CPU value matches device measurement |
| Completeness | Required information is present | Device ID is not null |
| Consistency | Data agrees across systems | Same device has consistent region |
| Validity | Data follows allowed rules | CPU usage is between 0 and 100 |
| Uniqueness | Duplicate records are controlled | One record per device and interval |
| Timeliness | Data is available when needed | Daily report ready before deadline |

### 6.2 Data quality metrics

**Completeness percentage**

\[
Completeness =
\frac{Valid\ Required\ Fields}
{Expected\ Required\ Fields}
\times 100
\]

**Duplicate percentage**

\[
Duplicate\ Rate =
\frac{Duplicate\ Records}
{Total\ Records}
\times 100
\]

**Validity percentage**

\[
Validity =
\frac{Valid\ Records}
{Total\ Records}
\times 100
\]

### Example

Suppose:

- Total records = 100,000.
- Valid records = 96,000.
- Duplicate records = 2,000.

Validity:

\[
\frac{96,000}{100,000}\times100 = 96\%
\]

Duplicate rate:

\[
\frac{2,000}{100,000}\times100 = 2\%
\]

### 6.3 Data quality framework

```text
             Incoming Data
                   |
                   v
             Quality Checks
                   |
        +----------+----------+
        |          |          |
        v          v          v
    Accuracy  Completeness  Uniqueness
        |          |          |
        +----------+----------+
                   |
                   v
             Quality Score
                   |
          +--------+--------+
          |                 |
          v                 v
       Accepted           Rejected
          |                 |
          v                 v
     Data Warehouse     Quarantine
```

### 6.4 Data quality tools

| Tool | Purpose |
|---|---|
| Great Expectations | Define and execute data expectations |
| Deequ | Data quality checks for large datasets |
| Pandera | Validate DataFrame schemas and values |
| dbt tests | Validate warehouse models |
| AWS Glue Data Quality | Managed data quality checks |
| SQL constraints | Enforce database-level integrity |

### 6.5 Data quality vs data validation

| Data validation | Data quality |
|---|---|
| Checks whether data follows defined rules | Evaluates overall fitness for use |
| Often applied to individual records or batches | Can evaluate datasets over time |
| Example: CPU must be between 0 and 100 | Example: 99% of expected device metrics must arrive |
| Focuses on rule compliance | Focuses on reliability and business usefulness |

### Production best practice

Define data quality thresholds.

Example:

```text
Completeness:       >= 99%
Validity:           >= 98%
Duplicate rate:     <= 0.5%
Timeliness:         Before 07:00 AM
```

Thresholds should be based on business requirements, not arbitrary numbers.

---

## 7. Incremental Processing

Incremental processing means processing only new or changed data instead of reprocessing the entire dataset every time.

It reduces:

- Processing time.
- Compute consumption.
- Database load.
- Storage operations.
- API calls.

### 7.1 Full load vs incremental load

Suppose a database contains 10 million records.

Every day, only 50,000 new or modified records arrive.

**Full load:**

```text
Day 1: Process 10 million records
Day 2: Process 10 million records
Day 3: Process 10 million records
```

**Incremental load:**

```text
Day 1: Process initial dataset
Day 2: Process 50,000 changed records
Day 3: Process 50,000 changed records
```

### Comparison

| Feature | Full load | Incremental load |
|---|---|---|
| Records processed | Entire dataset | New or changed records |
| Execution time | Usually higher | Usually lower |
| Resource usage | Higher | Lower |
| Implementation | Simpler | More complex |
| Historical correction | Straightforward rebuild | Requires correction handling |
| Suitable for | Small datasets | Large datasets |

### 7.2 Watermark-based processing

A watermark tracks the last successfully processed source position or timestamp.

Example:

```text
Last successful watermark:
2026-12-12 00:00:00

Current processing:
Read records updated after the watermark.
```

SQL example:

```sql
SELECT *
FROM source_metrics
WHERE updated_at > :last_watermark
  AND updated_at <= :current_watermark;
```

After successful processing, update the stored watermark.

### 7.3 Important: Use a safe watermark

A timestamp-only approach can miss records when:

- Source timestamps are delayed.
- Multiple records share the same timestamp.
- Source clocks are inconsistent.
- Records are updated after the watermark advances.

Safer approaches include:

- Compound watermarks such as `(updated_at, id)`.
- Database change data capture.
- Source-system sequence numbers.
- Overlapping extraction windows with deduplication.
- Transactional checkpoint updates.

### 7.4 Compound watermark example

Suppose multiple rows have the same `updated_at` timestamp.

Use both timestamp and unique ID:

```sql
SELECT *
FROM source_metrics
WHERE
    updated_at > :last_timestamp
    OR (
        updated_at = :last_timestamp
        AND id > :last_id
    )
ORDER BY updated_at, id;
```

This provides a deterministic continuation point, assuming the source ordering and update semantics are suitable.

### 7.5 Incremental processing architecture

```text
          Source Database
                 |
                 v
          Read Watermark
                 |
                 v
        Fetch Changed Records
                 |
                 v
          Validate Data
                 |
                 v
        Transform Incremental Data
                 |
                 v
           Upsert Target
                 |
                 v
       Commit Processing State
                 |
                 v
         Update Watermark
```

**Important:** Advance the watermark only after the corresponding output is safely committed. Otherwise, a failure can permanently skip records.

### 7.6 CDC — Change Data Capture

CDC captures inserts, updates, and deletes from a source database.

Instead of repeatedly querying the entire source table, a CDC tool captures database changes.

Common technologies:

- Debezium.
- Kafka Connect.
- Database transaction logs.
- AWS Database Migration Service.
- Managed CDC services offered by cloud platforms.

Example:

```text
PostgreSQL
     |
     v
Transaction Log
     |
     v
Debezium
     |
     v
Kafka Topic
     |
     v
Consumer / Data Pipeline
     |
     v
Data Lake / Warehouse
```

### 7.7 Incremental processing with Airflow

Airflow tasks can use their data intervals to identify the intended processing range.

```python
from airflow.decorators import task
from airflow.operators.python import get_current_context


@task
def extract_incremental_data():

    context = get_current_context()

    start = context["data_interval_start"]
    end = context["data_interval_end"]

    print(
        f"Extracting changes between {start} and {end}"
    )
```

For a production pipeline, the extraction query must also account for late-arriving data, source changes, and checkpoint recovery.

---

## 8. Data Lineage

Data lineage describes where data originated, how it was transformed, and where it was delivered.

It provides visibility into the complete lifecycle of data.

### Example

A compliance dashboard displays a control status.

The value originated from a ServiceNow API, was transformed by an Airflow pipeline, stored in PostgreSQL, and retrieved by a Spring Boot microservice.

Lineage helps answer:

- Where did this value come from?
- Which source system provided it?
- Which transformations were applied?
- Which pipeline processed it?
- Which downstream reports depend on it?
- What is affected if the source schema changes?

### 8.1 Data lineage architecture

```text
      ServiceNow API
             |
             v
       Airflow DAG
             |
             v
      Raw AWS S3 Data
             |
             v
      Transformation
             |
             v
      Curated Dataset
             |
             v
        PostgreSQL
             |
             v
      Spring Boot API
             |
             v
      Compliance Dashboard
```

Each stage should maintain useful metadata about the previous and next stages.

### 8.2 Types of data lineage

| Type | Meaning |
|---|---|
| Source lineage | Identifies original data sources |
| Transformation lineage | Tracks processing and transformation logic |
| Dataset lineage | Tracks dependencies between datasets |
| Column-level lineage | Tracks how individual columns are derived |
| Job lineage | Tracks which jobs created or modified data |
| Business lineage | Connects technical data to business concepts |

### 8.3 Metadata used for lineage

Common metadata includes:

- Source system.
- Source table or API.
- Dataset name.
- Pipeline name.
- DAG ID.
- DAG run ID.
- Task ID.
- Processing timestamp.
- Data interval.
- Transformation version.
- Record counts.
- Destination table or file.

### 8.4 Lineage tools

| Tool | Purpose |
|---|---|
| OpenLineage | Open standard for collecting lineage events |
| Marquez | Lineage metadata platform |
| DataHub | Metadata management and lineage |
| Apache Atlas | Data governance and metadata |
| AWS Glue Data Catalog | Data catalog and metadata |
| dbt | Model dependencies and transformation lineage |

### 8.5 OpenLineage concept

OpenLineage provides a standard way to emit metadata events about data jobs and datasets.

A simplified conceptual flow:

```text
Airflow DAG
     |
     v
OpenLineage Integration
     |
     v
Lineage Events
     |
     v
Marquez / Metadata Platform
     |
     v
Dataset Dependency Graph
```

**Interview point:** Data lineage is important for auditability, impact analysis, debugging, governance, and regulatory compliance.

---

## 9. Pipeline Recovery

Pipeline recovery is the process of restoring a data pipeline after a failure without losing data or creating inconsistent results.

Failures can occur at any stage:

- Source system unavailable.
- API timeout.
- Network interruption.
- Worker crash.
- Database failure.
- Invalid data.
- Cloud storage failure.
- Transformation bug.

### 9.1 Example failure

Suppose a pipeline performs:

```text
Extract from API
       |
       v
Write Raw Data to S3
       |
       v
Transform Records
       |
       v
Load PostgreSQL
       |
       v
Update Watermark
```

Assume the PostgreSQL load fails after S3 storage succeeds.

The pipeline must recover without downloading or duplicating all data unnecessarily.

### 9.2 Recovery strategies

| Strategy | Explanation |
|---|---|
| Retry | Repeat a failed operation |
| Resume | Continue from a known checkpoint |
| Replay | Reprocess previously captured data |
| Backfill | Process historical data intervals |
| Reconciliation | Compare source and destination results |
| Rollback | Reverse an incomplete transaction where possible |
| Compensation | Apply corrective business operations |
| Dead-letter storage | Preserve records that cannot be processed |

### 9.3 Checkpointing

A checkpoint stores the last known successful processing position.

Example:

```text
Batch 1: SUCCESS
Batch 2: SUCCESS
Batch 3: FAILED
Batch 4: NOT STARTED

Checkpoint: Batch 2
```

After recovery, the pipeline resumes from Batch 3.

### 9.4 Recovery architecture

```text
            Source Data
                 |
                 v
             Ingestion
                 |
                 v
             Checkpoint
                 |
                 v
            Processing
                 |
                 v
              Loading
                 |
          +------+------+
          |             |
          v             v
        Success       Failure
          |             |
          v             v
   Update Checkpoint  Recovery
                        |
                        v
                 Retry / Replay
                        |
                        v
                  Reprocess Data
```

### 9.5 Recovery best practices

- Use deterministic processing windows.
- Persist checkpoints.
- Keep raw data for replay.
- Make writes idempotent.
- Use transactions for related database updates.
- Separate invalid records.
- Monitor source-to-target record counts.
- Maintain recovery runbooks.
- Test failure scenarios.
- Avoid advancing checkpoints before output commits.

### 9.6 Recovery vs retry

| Retry | Recovery |
|---|---|
| Reattempts a failed operation | Restores a failed pipeline to a correct state |
| Usually task-level | Can involve multiple tasks and systems |
| Often automatic | May involve automated and manual steps |
| Example: retry API request | Replay raw data and reconcile target tables |

**Interview point:** Retry is one mechanism within a broader pipeline recovery strategy.

---

## 10. Data Lake Integration

A data lake is a centralized storage system that stores large amounts of data in its original or processed formats.

It can store:

- Structured data.
- Semi-structured data.
- Unstructured data.

Examples include:

- CSV.
- JSON.
- XML.
- Parquet.
- Avro.
- Images.
- Logs.
- Audio files.

### 10.1 Data lake architecture

```text
       Source Systems
              |
              v
         Ingestion Layer
              |
              v
        AWS S3 Data Lake
              |
       +------+------+
       |      |      |
       v      v      v
      Raw   Cleaned  Curated
       |      |      |
       +------+------+
              |
              v
       Analytics / ML
```

### 10.2 Common data lake zones

**Raw/Bronze zone**

Stores original data as received from source systems.

Example:

```text
s3://telecom-data/raw/network-metrics/
```

Characteristics:

- Minimal transformation.
- Source data preservation.
- Historical replay.
- Audit support.

**Cleaned/Silver zone**

Contains validated, normalized, and deduplicated data.

Example:

```text
s3://telecom-data/silver/network-metrics/
```

Characteristics:

- Standardized schemas.
- Data quality checks.
- Deduplication.
- Consistent formats.

**Curated/Gold zone**

Contains business-ready data for analytics and reporting.

Example:

```text
s3://telecom-data/gold/compliance-summary/
```

Characteristics:

- Aggregated data.
- Business calculations.
- Reporting datasets.
- Optimized analytical structures.

### 10.3 File formats

| Format | Characteristics | Typical use |
|---|---|---|
| CSV | Simple, human-readable | Basic data exchange |
| JSON | Flexible, semi-structured | APIs and raw event data |
| Avro | Schema-oriented binary format | Event and data exchange |
| Parquet | Columnar storage | Analytical workloads |
| ORC | Columnar storage | Large-scale analytical processing |

### 10.4 Why Parquet is popular

Parquet is a columnar file format.

It is useful for analytical workloads because queries often access only a subset of columns.

Example:

```sql
SELECT
    device_id,
    cpu_usage
FROM network_metrics;
```

A columnar engine can avoid reading unnecessary columns when the query and storage layout allow it.

Advantages:

- Columnar storage.
- Compression.
- Efficient analytical reads.
- Schema information.
- Compatibility with many data-processing tools.

### 10.5 Partitioning

Partitioning organizes data by selected attributes, often dates or regions.

Example:

```text
s3://telecom-data/
    network-metrics/
        year=2026/
            month=12/
                day=12/
                    part-0001.parquet
```

Benefits:

- Faster filtered queries.
- Better data organization.
- Easier historical processing.
- Easier partition-level replacement.

Avoid creating excessive tiny partitions or files. Partition design should reflect query patterns and data volume.

### 10.6 Airflow integration with AWS S3

A common pattern is:

```text
Airflow DAG
    |
    v
Extract Source Data
    |
    v
Transform / Validate
    |
    v
Upload to S3
    |
    v
Update Metadata
```

Example using an AWS provider hook:

```python
from airflow.providers.amazon.aws.hooks.s3 import S3Hook


def upload_file():

    hook = S3Hook(
        aws_conn_id="aws_default"
    )

    hook.load_string(
        string_data='{"device_id":"R101"}',
        key="raw/network-metrics/record.json",
        bucket_name="telecom-data",
        replace=True
    )
```

This example demonstrates the upload pattern. Production code should use deterministic object naming, appropriate encryption, least-privilege IAM access, and suitable overwrite controls.

### 10.7 Data lake technologies

- AWS S3.
- Azure Data Lake Storage.
- Google Cloud Storage.
- Apache Spark.
- AWS Glue.
- Apache Iceberg.
- Delta Lake.
- Apache Hudi.

### 10.8 Data lake vs data warehouse

| Feature | Data Lake | Data Warehouse |
|---|---|---|
| Data | Structured, semi-structured, unstructured | Primarily structured analytical data |
| Storage | Files and objects | Managed analytical tables |
| Schema | Often applied during reading or processing | Commonly defined and managed for analytics |
| Use case | Raw data storage and exploration | Business reporting and analytics |
| Cost model | Often low-cost object storage plus compute | Depends on warehouse storage and compute |
| Flexibility | High | More controlled analytical structure |

A lakehouse combines data-lake storage flexibility with features commonly associated with data warehouses, such as table management and transactional guarantees.

---

## 11. Warehouse Integration

A data warehouse is a centralized platform optimized for analytical queries, reporting, and business intelligence.

It consolidates data from multiple source systems.

### 11.1 Example

A telecom company stores information in:

- PostgreSQL: operational device data.
- ServiceNow: incident records.
- Qualys: vulnerability information.
- S3: network metrics.

A warehouse combines this information for enterprise reporting.

```text
       PostgreSQL
            |
       ServiceNow
            |
        Qualys
            |
           S3
            |
            v
      Data Pipeline
            |
            v
      Data Warehouse
            |
      +-----+------+
      |            |
      v            v
    BI Tools    Analytics
      |            |
      +-----+------+
            |
            v
      Business Reports
```

### 11.2 Common data warehouses

| Platform | Description |
|---|---|
| Amazon Redshift | AWS cloud data warehouse |
| Snowflake | Cloud data platform |
| Google BigQuery | Serverless analytical warehouse |
| Azure Synapse Analytics | Microsoft analytical platform |
| PostgreSQL | Can support smaller analytical workloads, though not a specialized cloud warehouse |

### 11.3 Data warehouse modeling

Two common modeling approaches are star schema and snowflake schema.

**Star schema**

A central fact table connects directly to dimension tables.

```text
              Device Dimension
                     |
                     |
Region Dimension -- Fact Table -- Date Dimension
                     |
                     |
              Incident Dimension
```

Example fact table:

```text
fact_network_metrics
--------------------
device_id
region_id
date_id
cpu_usage
memory_usage
network_latency
```

Dimension tables:

```text
dim_device
dim_region
dim_date
dim_incident
```

**Snowflake schema**

Dimension tables are further normalized into related tables.

```text
          Region
             |
             v
       Device Dimension
             |
             v
          Fact Table
             |
             v
        Date Dimension
```

### Star vs snowflake schema

| Feature | Star Schema | Snowflake Schema |
|---|---|---|
| Dimension structure | Denormalized | More normalized |
| Joins | Usually fewer | Usually more |
| Query simplicity | Generally simpler | More complex |
| Redundancy | Higher | Lower |
| Reporting | Often efficient | Depends on query and platform |
| Maintenance | Simpler for many BI use cases | More complex relationships |

### 11.4 Warehouse loading strategies

**Full load**

Load the entire dataset.

**Incremental load**

Load only new or changed records.

**Upsert or merge**

Insert new rows and update existing rows based on a business key.

Example:

```sql
MERGE INTO target_metrics AS target
USING staging_metrics AS source
ON target.device_id = source.device_id
AND target.metric_date = source.metric_date

WHEN MATCHED THEN
    UPDATE SET
        cpu_usage = source.cpu_usage

WHEN NOT MATCHED THEN
    INSERT (
        device_id,
        metric_date,
        cpu_usage
    )
    VALUES (
        source.device_id,
        source.metric_date,
        source.cpu_usage
    );
```

This is illustrative SQL; exact `MERGE` syntax differs across warehouse platforms.

### 11.5 Staging tables

A staging table temporarily stores incoming data before it is validated and merged into final warehouse tables.

```text
Source Data
     |
     v
Staging Table
     |
     v
Validation
     |
     v
Transformation
     |
     v
Warehouse Fact / Dimension Tables
```

Benefits:

- Separates ingestion from final loading.
- Supports validation.
- Makes reconciliation easier.
- Helps recover failed loads.
- Supports incremental merge operations.

### 11.6 Airflow warehouse integration

Airflow can orchestrate:

1. Source extraction.
2. S3 raw data storage.
3. Transformation.
4. Data quality checks.
5. Staging-table loading.
6. Warehouse merge.
7. Reporting refresh.

Airflow handles orchestration; the warehouse performs analytical storage and query processing.

---

## 12. Airflow's Role in Data Pipeline Design

Airflow is an orchestration platform, not a general-purpose data-processing engine.

It coordinates pipeline tasks and their dependencies.

### Example DAG

```python
from airflow.decorators import dag, task
from datetime import datetime


@dag(
    dag_id="telecom_data_pipeline",
    start_date=datetime(2026, 1, 1),
    schedule="@daily",
    catchup=False
)
def telecom_data_pipeline():

    @task
    def ingest_data():
        print("Ingesting source data")

    @task
    def validate_data():
        print("Validating data")

    @task
    def transform_data():
        print("Transforming data")

    @task
    def load_data_lake():
        print("Loading data into S3")

    @task
    def load_warehouse():
        print("Loading data into warehouse")

    @task
    def generate_report():
        print("Generating report")

    raw = ingest_data()

    validated = validate_data()

    transformed = transform_data()

    lake = load_data_lake()

    warehouse = load_warehouse()

    report = generate_report()

    raw >> validated >> transformed
    transformed >> lake
    transformed >> warehouse
    [lake, warehouse] >> report


telecom_data_pipeline()
```

This is a structural orchestration example. Real task dependencies and data exchange must be implemented explicitly, for example by returning small metadata through XCom and storing large datasets in S3 or another external storage system.

### When should you use Airflow vs Spark?

| Airflow | Spark |
|---|---|
| Workflow orchestration | Distributed data processing |
| Schedules and coordinates tasks | Processes large datasets |
| Manages dependencies | Executes transformations |
| Handles retries and workflow state | Handles distributed computation |
| Integrates external systems | Supports batch and streaming computation |

A common architecture uses Airflow to orchestrate Spark jobs.

```text
             Airflow
                |
                v
          Submit Spark Job
                |
                v
           Spark Cluster
                |
                v
         Process Large Data
                |
                v
          Store Results
                |
                v
          Airflow Continues
```

---

## 13. End-to-End Production Data Pipeline

Consider a telecom governance system that needs daily compliance reporting.

### Requirements

- Collect network metrics from NMS/EMS.
- Collect vulnerability data from Qualys.
- Collect incident data from ServiceNow.
- Store raw data in AWS S3.
- Validate and transform the data.
- Load curated records into PostgreSQL or a warehouse.
- Generate compliance reports.
- Support historical reprocessing.

### Architecture

```text
                  SOURCE SYSTEMS
          +-----------+-----------+
          |           |           |
          v           v           v
         NMS/EMS    Qualys    ServiceNow
          |           |           |
          +-----------+-----------+
                      |
                      v
                INGESTION LAYER
                      |
                      v
                APACHE AIRFLOW
                      |
          +-----------+-----------+
          |                       |
          v                       v
       API Tasks              Database Tasks
          |                       |
          +-----------+-----------+
                      |
                      v
                  AWS S3
                  RAW ZONE
                      |
                      v
              DATA VALIDATION
                      |
             +--------+--------+
             |                 |
             v                 v
        Valid Records      Invalid Records
             |                 |
             v                 v
       TRANSFORMATION       QUARANTINE
             |
             v
         S3 SILVER
             |
             v
       CURATED DATA
             |
        +----+----+
        |         |
        v         v
    PostgreSQL  Warehouse
        |         |
        +----+----+
             |
             v
       Spring Boot APIs
             |
             v
       Governance UI
             |
             v
      Compliance Reports
```

### Pipeline execution steps

| Step | Activity | Technology |
|---|---|---|
| 1 | Schedule pipeline | Airflow |
| 2 | Extract source data | Python, REST APIs, database hooks |
| 3 | Store raw data | AWS S3 |
| 4 | Validate records | Python, SQL, Great Expectations |
| 5 | Transform data | Python, SQL, Spark |
| 6 | Store curated data | S3 Parquet |
| 7 | Load operational data | PostgreSQL |
| 8 | Load analytics data | Redshift or another warehouse |
| 9 | Serve business results | Spring Boot |
| 10 | Monitor execution | Airflow UI, Prometheus, Grafana |

### Production engineering considerations

- Use incremental ingestion to reduce repeated work.
- Keep raw data for historical replay.
- Use idempotent loading to prevent duplicate records.
- Apply schema validation before transformations.
- Quarantine invalid records.
- Maintain watermarks and checkpoints.
- Track data lineage.
- Monitor source-to-target record counts.
- Configure task retries and timeouts.
- Protect credentials through a secrets backend.
- Support backfills for historical corrections.

---

## 14. Common Production Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Duplicate records | Task retry or repeated ingestion | Idempotency keys and upserts |
| Missing records | Incorrect watermark | Checkpoint validation and overlapping windows |
| Slow processing | Full dataset processing | Incremental processing and distributed compute |
| Incorrect values | Transformation bug | Data validation and regression tests |
| Schema mismatch | Source schema changed | Schema evolution strategy |
| Late-arriving records | Delayed source data | Lookback windows and reconciliation |
| Invalid records | Source data quality issues | Quarantine and reporting |
| Pipeline failure | External service unavailable | Bounded retry and recovery |
| Expensive storage | Uncompressed raw files | Parquet and suitable compression |
| Slow analytical queries | Poor partitioning or data model | Query optimization and appropriate layout |
| Difficult debugging | Missing lineage | Job and dataset metadata |
| Duplicate warehouse loads | Non-atomic checkpoint updates | Transactional or recoverable load design |

---

## 15. Important Advanced Concepts

### 15.1 Schema evolution

Schema evolution means handling changes in the structure of incoming data over time.

Example:

Version 1:

```json
{
  "device_id": "R101",
  "cpu_usage": 75
}
```

Version 2:

```json
{
  "device_id": "R101",
  "cpu_usage": 75,
  "memory_usage": 60
}
```

The pipeline must decide how to handle the new field.

Common strategies:

- Backward-compatible schema changes.
- Explicit schema versions.
- Optional fields with defaults.
- Schema registry.
- Controlled migrations.
- Compatibility testing.

Avoid silently accepting breaking schema changes.

### 15.2 Late-arriving data

Late-arriving data is data that arrives after its expected processing window.

Example:

A record belongs to December 12 but arrives on December 13.

Possible solutions:

- Lookback windows.
- Reprocessing affected partitions.
- Watermark adjustments.
- Reconciliation jobs.
- Event-time processing.

### 15.3 Small-file problem

A data lake can become inefficient if the pipeline writes thousands of tiny files.

Problems include:

- Increased metadata overhead.
- More expensive file listing.
- Poor analytical performance.
- Higher query planning overhead.

Solutions:

- Batch records before writing.
- Compact small files.
- Use suitable partition sizes.
- Use columnar formats such as Parquet.

### 15.4 Data lakehouse

A lakehouse combines data-lake storage with table-management capabilities such as transactional updates, schema enforcement, and time travel.

Common technologies:

- Delta Lake.
- Apache Iceberg.
- Apache Hudi.

These formats are useful when data pipelines need reliable incremental updates, historical snapshots, and concurrent analytical access.

---

## 16. Interview Questions and Answers

### Q1. What is a data pipeline?

A data pipeline is a sequence of automated steps that collects data from source systems, processes and validates it, and delivers it to downstream systems for reporting or application use.

### Q2. What is the difference between ETL and ELT?

ETL transforms data before loading it into the destination. ELT loads raw data first and performs transformations inside the destination platform.

### Q3. What is data ingestion?

Data ingestion is the process of collecting data from source systems such as APIs, databases, Kafka, and files and moving it into a processing or storage platform.

### Q4. What is the difference between batch and streaming ingestion?

Batch ingestion processes data periodically, while streaming ingestion processes continuously arriving events. Daily compliance reports are a batch use case; real-time network alerts are a streaming use case.

### Q5. What is data transformation?

Data transformation converts raw data into a consistent and useful structure through operations such as filtering, normalization, aggregation, joining, and type conversion.

### Q6. What is data validation?

Data validation checks whether data follows expected schemas, formats, constraints, and business rules.

### Q7. What is data quality?

Data quality measures whether data is accurate, complete, consistent, valid, unique, and timely enough for its intended business purpose.

### Q8. What is the difference between validation and data quality?

Validation checks specific rules, while data quality evaluates the overall reliability and usefulness of a dataset.

### Q9. What is incremental processing?

Incremental processing reads and processes only new or changed data instead of repeatedly processing the entire dataset.

### Q10. What is a watermark?

A watermark tracks the last successfully processed position or timestamp in a source dataset. It helps the pipeline identify which records need to be processed next.

### Q11. What happens if a pipeline fails after processing data but before updating the watermark?

The pipeline may process those records again during recovery. Idempotent writes and safe checkpoint handling prevent duplicate or inconsistent results.

### Q12. What is CDC?

Change Data Capture captures inserts, updates, and deletes from a source database, often by reading its transaction log. Debezium is a commonly used CDC technology.

### Q13. What is data lineage?

Data lineage tracks where data originates, how it is transformed, and which downstream datasets or reports consume it.

### Q14. Why is data lineage important?

It helps with debugging, auditability, compliance, impact analysis, and understanding the origin of business data.

### Q15. What is pipeline recovery?

Pipeline recovery restores a failed pipeline to a correct state using retries, checkpoints, replay, backfills, reconciliation, or compensation.

### Q16. What is a data lake?

A data lake stores large amounts of structured, semi-structured, and unstructured data, often in object storage such as AWS S3.

### Q17. Explain Bronze, Silver, and Gold layers.

Bronze stores raw data, Silver stores cleaned and standardized data, and Gold stores curated business-ready datasets.

### Q18. Why is Parquet preferred for analytical workloads?

Parquet is a columnar format that supports efficient analytical reads, compression, and schema information. It can reduce unnecessary column reads for suitable queries.

### Q19. What is a data warehouse?

A data warehouse is a centralized platform optimized for analytical queries, reporting, and business intelligence.

### Q20. What is a staging table?

A staging table temporarily stores incoming data before validation and loading into final warehouse tables.

### Q21. What is a star schema?

A star schema organizes analytical data around a central fact table connected to dimension tables.

### Q22. What is the difference between a data lake and a data warehouse?

A data lake stores data in many formats and supports flexible processing. A warehouse provides structured, optimized data for analytical queries and reporting.

### Q23. What is a lakehouse?

A lakehouse combines the flexible storage of a data lake with capabilities such as transactional table management, schema enforcement, and time travel.

### Q24. What is schema evolution?

Schema evolution is the controlled handling of changes in data structure over time, such as adding, removing, or changing fields.

### Q25. How do you handle late-arriving data?

I would use an appropriate lookback window, track event time separately from ingestion time, and reprocess affected partitions or records. I would also ensure that updates are idempotent.

### Q26. How would you design an incremental data pipeline?

I would identify a reliable change-tracking mechanism, read records after the last committed checkpoint, validate and transform them, write them idempotently, and advance the checkpoint only after successful output commits.

### Q27. How do you prevent invalid data from reaching a warehouse?

I would validate schemas and business rules before loading, quarantine invalid records, monitor rejection rates, and block critical datasets when quality thresholds are breached.

### Q28. What is the role of Airflow in a data pipeline?

Airflow schedules and orchestrates tasks, manages dependencies, retries failed tasks, supports backfills, and monitors workflow execution. It coordinates processing engines rather than replacing them.

### Q29. What is the difference between Airflow and Spark?

Airflow orchestrates workflows, whereas Spark performs distributed data processing. Airflow can submit and monitor Spark jobs as part of a larger pipeline.

### Q30. How would you recover a failed production pipeline?

I would identify the failed stage, inspect logs and checkpoints, verify whether output was committed, and resume or replay from a safe point. I would use idempotent writes, reconcile source and target data, and validate the final result.

---

## 17. Quick Revision Cheat Sheet

| Concept | Quick explanation |
|---|---|
| Data pipeline | Automated movement and processing of data |
| ETL | Extract, transform, load |
| ELT | Extract, load, transform |
| Data ingestion | Collect data from source systems |
| Batch ingestion | Periodic processing |
| Streaming ingestion | Continuous event processing |
| Micro-batch | Small periodic processing batches |
| Transformation | Convert raw data into useful structures |
| Validation | Check schema and business rules |
| Data quality | Measure data reliability and fitness for use |
| Incremental processing | Process only new or changed data |
| Watermark | Track last processed position |
| CDC | Capture database changes |
| Data lineage | Track data origin and transformations |
| Checkpoint | Store processing progress |
| Pipeline recovery | Restore correct processing after failure |
| Data lake | Store raw and processed data in multiple formats |
| Data warehouse | Store structured analytical data |
| Bronze | Raw data |
| Silver | Cleaned data |
| Gold | Business-ready data |
| Parquet | Columnar analytical file format |
| Staging table | Temporary loading area |
| Star schema | Fact table with dimension tables |
| Lakehouse | Data lake with advanced table capabilities |
| Schema evolution | Handle data structure changes |

### Important comparisons

| Comparison | Key difference |
|---|---|
| ETL vs ELT | Transform before load vs after load |
| Batch vs streaming | Periodic vs continuous |
| Validation vs quality | Rule checking vs overall reliability |
| Full vs incremental load | Entire dataset vs changed data |
| Retry vs recovery | Repeat an operation vs restore pipeline correctness |
| Data lake vs warehouse | Flexible data storage vs analytical platform |
| Fact vs dimension | Measurable business events vs descriptive context |
| Airflow vs Spark | Orchestration vs distributed processing |
| Event time vs ingestion time | When event occurred vs when pipeline received it |

---

## 18. SDE-2 Interview Preparation Checklist

- [ ] Explain ETL and ELT with practical examples.
- [ ] Design a batch ingestion pipeline.
- [ ] Design a streaming ingestion pipeline using Kafka.
- [ ] Explain ingestion from REST APIs and relational databases.
- [ ] Write Python transformations.
- [ ] Write SQL transformations and aggregations.
- [ ] Explain schema validation and business-rule validation.
- [ ] Explain data quality dimensions.
- [ ] Calculate completeness, validity, and duplicate rates.
- [ ] Design an invalid-record quarantine mechanism.
- [ ] Explain full load vs incremental load.
- [ ] Implement watermark-based extraction.
- [ ] Explain compound watermarks.
- [ ] Explain CDC and Debezium.
- [ ] Handle late-arriving data.
- [ ] Explain data lineage and OpenLineage.
- [ ] Design checkpoint-based recovery.
- [ ] Explain Bronze, Silver, and Gold data layers.
- [ ] Explain Parquet and partitioning.
- [ ] Integrate Airflow with AWS S3.
- [ ] Explain warehouse staging and merge operations.
- [ ] Understand star and snowflake schemas.
- [ ] Explain Airflow vs Spark responsibilities.
- [ ] Design an end-to-end enterprise data pipeline.
- [ ] Troubleshoot duplicate, missing, delayed, and invalid records.

**SDE-2 expectation:** You should be able to design an end-to-end data pipeline that ingests data from multiple systems, transforms it reliably, validates data quality, processes incremental changes, tracks lineage, supports recovery, and delivers curated datasets to a data lake or warehouse. You should also explain how Airflow, Kafka, Spark, AWS S3, PostgreSQL, and a warehouse work together in a production architecture.
