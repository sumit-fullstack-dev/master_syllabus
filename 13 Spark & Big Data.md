# 13.1 Big Data Fundamentals

## 1. Introduction to Big Data

Big Data refers to extremely large, complex, and rapidly generated datasets that traditional data-processing systems cannot efficiently store, process, or analyze.

Big Data technologies help organizations process massive amounts of information using distributed storage and computing.

### Real-world example: Telecom industry

Imagine a telecom company managing:

- 10 million mobile subscribers.
- 100,000 network devices.
- Millions of network events every day.
- Real-time CPU, memory, and network metrics.
- Customer usage records.
- Network alarms and incident logs.

A traditional single-server application may struggle to process this volume efficiently.

A Big Data architecture distributes storage and computation across multiple machines.

```text
          DATA SOURCES
               |
      +--------+--------+
      |        |        |
      v        v        v
   Network  Customer   Application
   Devices    Data       Logs
      |        |        |
      +--------+--------+
               |
               v
         DATA INGESTION
               |
          +----+----+
          |         |
          v         v
        Kafka     Batch
          |         |
          v         v
       Stream    Distributed
      Processing Processing
          |         |
          +----+----+
               |
               v
         DATA STORAGE
               |
       +-------+-------+
       |       |       |
       v       v       v
      Lake  Warehouse Database
               |
               v
         ANALYTICS
               |
               v
       Dashboards / Reports
```

---

## 2. The Three Vs of Big Data

Big Data is commonly explained using three characteristics called the **3 Vs**:

1. Volume.
2. Velocity.
3. Variety.

Some modern definitions also include Veracity and Value.

### 2.1 Volume

Volume refers to the amount of data generated and stored.

Examples:

- Terabytes of application logs.
- Petabytes of customer records.
- Billions of network events.
- Millions of transactions.

Data storage units:

| Unit | Approximate size |
|---|---:|
| KB | 1,000 bytes |
| MB | 1,000 KB |
| GB | 1,000 MB |
| TB | 1,000 GB |
| PB | 1,000 TB |
| EB | 1,000 PB |

*These are decimal approximations; binary units such as KiB and TiB use powers of 1,024.*

**Problem:** A single database server may not have sufficient storage or processing capacity.

**Solution:**

- Distributed storage.
- Horizontal scaling.
- Data partitioning.
- Distributed processing.
- Compression.

Example:

Instead of storing 100 TB on one machine, distribute the data across multiple storage nodes.

### 2.2 Velocity

Velocity refers to the speed at which data is generated, collected, and processed.

Examples:

- Stock market transactions.
- Online payment events.
- Telecom network alarms.
- IoT sensor measurements.
- Application clickstream events.

**Problem:** Data may arrive faster than a traditional application can process it.

**Solution:**

- Apache Kafka.
- Apache Flink.
- Spark Structured Streaming.
- Distributed consumers.
- Stream-processing architectures.

Example:

```text
Network Devices
       |
       v
     Kafka
       |
       v
 Stream Processor
       |
       v
Real-time Dashboard
```

A telecom company can process network alarms as they arrive instead of waiting for a daily batch.

### 2.3 Variety

Variety refers to the different formats and structures of data.

Common categories:

**Structured data**

Data organized into predefined rows and columns.

Example:

| Device ID | CPU | Region |
|---|---:|---|
| R101 | 75 | Bengaluru |
| R102 | 82 | Hyderabad |

Common storage: PostgreSQL, MySQL, data warehouses.

**Semi-structured data**

Data with some organization but without a fixed relational table structure.

Example JSON:

```json
{
  "deviceId": "R101",
  "metrics": {
    "cpu": 75,
    "memory": 60
  }
}
```

Common formats: JSON, XML, Avro.

**Unstructured data**

Data without a predefined tabular structure.

Examples:

- Images.
- Audio.
- Videos.
- Documents.
- Free-text logs.

Common storage: AWS S3, Azure Data Lake Storage, Google Cloud Storage.

### 2.4 Additional Vs

| Characteristic | Meaning | Example |
|---|---|---|
| Volume | Amount of data | Petabytes of logs |
| Velocity | Speed of data generation | Millions of events per second |
| Variety | Different data formats | JSON, CSV, images |
| Veracity | Data reliability and accuracy | Incorrect sensor readings |
| Value | Business usefulness | Predicting network failures |

**Interview answer:**

The three main characteristics of Big Data are volume, velocity, and variety. Volume describes how much data exists, velocity describes how quickly data is generated and processed, and variety describes the different formats and structures of data.

---

## 3. Batch Processing

Batch processing means collecting data over a period and processing it together as a group.

Instead of processing every event immediately, the system processes accumulated records at scheduled intervals.

### Example

A telecom company collects network metrics throughout the day.

At midnight, it processes all records to generate a daily network performance report.

```text
       Source Systems
              |
              v
       Collect Data
              |
              v
        Store Records
              |
              v
       Scheduled Batch
              |
              v
       Process Records
              |
              v
        Generate Report
```

### 3.1 Characteristics

- Processes accumulated data.
- Usually scheduled.
- Suitable for large datasets.
- Higher latency than real-time processing.
- Easier to organize into repeatable processing windows.
- Can use distributed computing frameworks.

### 3.2 Batch processing technologies

| Technology | Purpose |
|---|---|
| Apache Spark | Distributed data processing |
| Apache Hadoop MapReduce | Distributed batch computation |
| Apache Airflow | Workflow orchestration |
| Spring Batch | Enterprise batch processing in Java |
| AWS Glue | Managed data integration and ETL |
| dbt | SQL-based data transformations |

### 3.3 Example using Python

```python
def process_batch(records):

    total_cpu = 0

    for record in records:
        total_cpu += record["cpu"]

    average_cpu = total_cpu / len(records)

    return average_cpu


records = [
    {"device": "R101", "cpu": 70},
    {"device": "R102", "cpu": 80},
    {"device": "R103", "cpu": 90}
]

print(process_batch(records))
```

Output:

```text
80.0
```

### 3.4 Example using Spring Batch

Spring Batch is a Java framework for processing large volumes of data through structured jobs and steps.

Common concepts:

- Job.
- JobInstance.
- JobExecution.
- Step.
- ItemReader.
- ItemProcessor.
- ItemWriter.
- Chunk processing.
- JobRepository.

Example:

```text
Spring Batch Job
       |
       v
     Step 1
       |
       v
  ItemReader
       |
       v
 ItemProcessor
       |
       v
  ItemWriter
       |
       v
    Database
```

Illustrative configuration:

```java
@Bean
public Step processStep(
        JobRepository jobRepository,
        PlatformTransactionManager transactionManager) {

    return new StepBuilder("processStep", jobRepository)
            .<NetworkMetric, NetworkMetric>chunk(
                    100,
                    transactionManager
            )
            .reader(itemReader())
            .processor(itemProcessor())
            .writer(itemWriter())
            .build();
}
```

This processes records in chunks of 100 within transaction boundaries.

### 3.5 Advantages

- Efficient for large periodic datasets.
- Suitable for historical analytics.
- Supports scheduled execution.
- Easier to replay specific batches.
- Can use resource-intensive distributed computation.

### 3.6 Disadvantages

- Results are not immediately available.
- Large batches may take a long time.
- Failed batches may require recovery.
- Processing peaks can consume significant resources.

### 3.7 Real-world use cases

- Daily compliance reports.
- Monthly billing.
- Payroll processing.
- Historical data migration.
- Daily customer analytics.
- Large-scale database aggregation.

---

## 4. Stream Processing

Stream processing means continuously processing data as events arrive.

Unlike batch processing, it does not need to wait for an entire dataset to accumulate.

### Example

A telecom company receives network alarms from thousands of devices.

It needs to identify critical alarms immediately.

```text
      Network Devices
              |
              v
            Kafka
              |
              v
       Stream Processor
              |
        +-----+-----+
        |           |
        v           v
   Alarm Detection  Aggregation
        |           |
        v           v
   Alert Service  Dashboard
```

### 4.1 Characteristics

- Continuous processing.
- Low-latency results.
- Event-driven architecture.
- Handles continuously arriving data.
- Requires careful state and failure management.
- Often uses distributed consumers or stream-processing engines.

### 4.2 Stream processing technologies

| Technology | Purpose |
|---|---|
| Apache Kafka | Event streaming platform |
| Kafka Streams | Stream processing library |
| Apache Flink | Distributed stream processing |
| Spark Structured Streaming | Stream processing using Spark |
| Apache Storm | Distributed real-time computation |

### 4.3 Example: Kafka consumer

```java
@Component
public class NetworkEventConsumer {

    @KafkaListener(
        topics = "network-events",
        groupId = "network-monitoring"
    )
    public void consume(NetworkEvent event) {

        if (event.getCpuUsage() > 90) {

            System.out.println(
                "Critical CPU usage: " +
                event.getDeviceId()
            );
        }
    }
}
```

This example processes individual Kafka records through a Spring Kafka listener. For production, also consider validation, idempotency, error handling, retries, and consumer lag.

### 4.4 Event time vs processing time

Two important time concepts:

**Event time:** When the event actually occurred.

**Processing time:** When the processing system handled the event.

Example:

- Device generates an alarm at 10:00 AM.
- Network delay occurs.
- Kafka consumer processes it at 10:03 AM.

```text
Event Time:       10:00 AM
Processing Time:  10:03 AM
```

This distinction matters when events arrive late or out of order.

### 4.5 Windowing

Stream-processing systems often group events into time windows.

Example: Calculate average CPU usage every five minutes.

**Tumbling window**

Fixed-size, non-overlapping windows.

```text
|---- 5 min ----|---- 5 min ----|---- 5 min ----|
```

**Sliding window**

Windows overlap and move at regular intervals.

```text
Window 1: |------ 5 min ------|
Window 2:       |------ 5 min ------|
Window 3:             |------ 5 min ------|
```

**Session window**

Groups events based on activity separated by a period of inactivity.

Useful for user sessions or activity analysis.

### 4.6 Advantages

- Low-latency results.
- Continuous monitoring.
- Immediate event-driven reactions.
- Suitable for real-time analytics.
- Supports live dashboards and alerts.

### 4.7 Challenges

- Event ordering.
- Duplicate events.
- Late-arriving data.
- State management.
- Backpressure.
- Checkpointing.
- Recovery and replay.

---

## 5. Batch Processing vs Stream Processing

| Feature | Batch Processing | Stream Processing |
|---|---|---|
| Processing | Groups of records | Continuously arriving events |
| Latency | Usually higher | Usually lower |
| Input | Accumulated data | Event stream |
| Execution | Scheduled or triggered | Continuous or event-driven |
| Complexity | Generally simpler | Generally more complex |
| Recovery | Batch replay and checkpoints | Offset, state, and checkpoint recovery |
| Example | Daily compliance report | Real-time network alarm |
| Technologies | Spark, Spring Batch | Kafka Streams, Flink |

### Hybrid architecture: Lambda-style processing

Some systems combine batch and streaming paths.

```text
                Source Events
                      |
                      v
                   Kafka
                      |
             +--------+--------+
             |                 |
             v                 v
       Stream Processing  Historical Storage
             |                 |
             v                 v
       Real-time Results  Batch Processing
             |                 |
             +--------+--------+
                      |
                      v
                Serving Layer
```

The batch path can provide historical recomputation, while the streaming path provides low-latency results.

A related architecture, called Kappa architecture, uses an event log and stream-processing approach as the primary processing model, with replay used for recomputation.

---

## 6. Distributed Computing

Distributed computing means dividing computation across multiple machines that work together to solve a problem.

Instead of relying on one powerful server, the system uses multiple nodes.

### 6.1 Why distributed computing?

Suppose a telecom company needs to process 10 TB of network logs.

Processing everything on one machine may be too slow or exceed available resources.

Distributed computing divides the work across multiple machines.

```text
              10 TB Dataset
                    |
                    v
              Data Partitioning
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Node 1    Node 2    Node 3
        3.3 TB    3.3 TB    3.4 TB
          |         |         |
          v         v         v
       Process   Process   Process
          |         |         |
          +---------+---------+
                    |
                    v
              Combine Results
                    |
                    v
               Final Output
```

### 6.2 Important concepts

**Node**

An individual machine participating in distributed computation.

**Cluster**

A group of connected machines working together.

**Worker**

A process or machine that performs computation.

**Coordinator**

A component responsible for coordinating distributed work.

**Partition**

A division of a dataset or workload.

**Parallel processing**

Executing multiple operations simultaneously.

**Fault tolerance**

Ability to continue or recover when a machine or task fails.

**Data locality**

Processing data near where it is stored to reduce network transfer.

### 6.3 Horizontal vs vertical scaling

**Vertical scaling**

Increase the resources of one machine.

```text
Small Server
     |
     v
More CPU + More RAM
     |
     v
Powerful Server
```

**Horizontal scaling**

Add more machines.

```text
          Load Balancer
                |
       +--------+--------+
       |        |        |
       v        v        v
     Node 1   Node 2   Node 3
```

| Feature | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Approach | Increase machine capacity | Add machines |
| Infrastructure | One larger machine | Multiple machines |
| Scaling limit | Hardware constraints | Depends on architecture and workload |
| Fault tolerance | May remain a single point of failure | Can improve availability when designed correctly |
| Complexity | Usually simpler | More complex |
| Example | Increase server RAM | Add Spark worker nodes |

### 6.4 Distributed computing frameworks

| Technology | Purpose |
|---|---|
| Apache Hadoop | Distributed storage and processing ecosystem |
| Apache Spark | Distributed data processing |
| Apache Flink | Distributed stream processing |
| Kubernetes | Container orchestration |
| Apache Kafka | Distributed event streaming |
| Ray | Distributed Python and AI workloads |

### 6.5 Apache Hadoop

Hadoop is an ecosystem for distributed storage and processing of large datasets.

Important components:

- HDFS: Distributed file storage.
- YARN: Cluster resource management.
- MapReduce: Distributed batch processing.

Conceptual architecture:

```text
             Hadoop Cluster
                    |
          +---------+---------+
          |                   |
          v                   v
         HDFS                YARN
   Distributed Storage  Resource Manager
          |
          v
      Data Blocks
          |
          v
    Data Processing
```

### 6.6 MapReduce

MapReduce is a programming model for distributed processing.

It has two primary stages:

**Map:** Process input records and generate intermediate key-value pairs.

**Reduce:** Aggregate values belonging to the same key.

Example: Calculate total network events by region.

Input:

```text
Bengaluru: 10
Hyderabad: 20
Bengaluru: 15
Hyderabad: 25
```

Map output:

```text
(Bengaluru, 10)
(Hyderabad, 20)
(Bengaluru, 15)
(Hyderabad, 25)
```

Reduce output:

```text
Bengaluru: 25
Hyderabad: 45
```

Execution:

```text
        Input Dataset
              |
              v
             MAP
              |
              v
      Intermediate Key-Value
              |
              v
          SHUFFLE
              |
              v
            REDUCE
              |
              v
         Final Results
```

**Interview point:** Distributed computing improves scalability and throughput by splitting work across machines, but introduces challenges such as network communication, coordination, failures, and data consistency.

---

## 7. Data Lake

A data lake is a centralized storage platform designed to store large volumes of data in its original or processed form.

It supports structured, semi-structured, and unstructured data.

### 7.1 Example

A telecom company stores:

- Network metrics.
- Application logs.
- Device events.
- Customer usage records.
- JSON API responses.
- CSV exports.
- Audio recordings.

All these datasets can be stored in a data lake.

### 7.2 Architecture

```text
        Source Systems
              |
              v
         Data Ingestion
              |
              v
          Data Lake
              |
      +-------+-------+
      |       |       |
      v       v       v
     Raw   Cleaned  Curated
   (Bronze) (Silver) (Gold)
      |       |       |
      +-------+-------+
              |
              v
        Analytics / ML
```

### 7.3 Data lake zones

| Zone | Purpose |
|---|---|
| Bronze | Store original raw data |
| Silver | Store cleaned and standardized data |
| Gold | Store business-ready datasets |

**Bronze example:**

```text
s3://telecom-lake/bronze/network-events/
```

Contains original records from network systems.

**Silver example:**

```text
s3://telecom-lake/silver/network-events/
```

Contains validated and deduplicated records.

**Gold example:**

```text
s3://telecom-lake/gold/daily-network-summary/
```

Contains aggregated data used by dashboards.

### 7.4 Common technologies

- AWS S3.
- Azure Data Lake Storage.
- Google Cloud Storage.
- Apache Spark.
- AWS Glue.
- Apache Iceberg.
- Delta Lake.

### 7.5 Advantages

- Stores different data formats.
- Supports large-scale storage.
- Preserves raw data for future processing.
- Supports analytics and machine learning.
- Separates storage from compute in many cloud architectures.

### 7.6 Challenges

- Data governance.
- Data discovery.
- Poorly managed schemas.
- Duplicate data.
- Small-file problem.
- Security and access control.
- Data quality management.

A data lake without metadata, governance, and quality controls can become a data swamp.

---

## 8. Data Warehouse

A data warehouse is a centralized platform optimized for analytical queries, reporting, and business intelligence.

It combines data from multiple systems into structured datasets.

### Example

A telecom company wants to analyze:

- Monthly network availability.
- Customer usage.
- Device failures.
- Incident resolution time.
- Regional performance.
- Compliance status.

A data warehouse provides a consistent analytical view.

### 8.1 Architecture

```text
        Source Systems
              |
              v
         ETL / ELT
              |
              v
       Staging Area
              |
              v
       Data Warehouse
              |
       +------+------+
       |             |
       v             v
    Fact Tables  Dimension Tables
       |             |
       +------+------+
              |
              v
       BI / Analytics
              |
              v
       Business Reports
```

### 8.2 Common technologies

| Technology | Description |
|---|---|
| Amazon Redshift | AWS cloud data warehouse |
| Snowflake | Cloud data platform |
| Google BigQuery | Managed analytical warehouse |
| Azure Synapse Analytics | Microsoft analytical platform |
| Teradata | Enterprise data warehousing platform |

### 8.3 Fact and dimension tables

**Fact table**

Stores measurable business events.

Example:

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

**Dimension table**

Stores descriptive information.

Example:

```text
dim_device
----------
device_id
device_name
device_type
vendor
```

Other dimensions may include:

```text
dim_region
dim_date
dim_customer
dim_service
```

### 8.4 Star schema

A star schema uses a central fact table connected to dimension tables.

```text
              dim_device
                   |
                   |
dim_region ---- fact_metrics ---- dim_date
                   |
                   |
              dim_service
```

Advantages:

- Simple analytical queries.
- Easier reporting.
- Often fewer joins than a normalized dimensional model.

### 8.5 Advantages

- Optimized analytical queries.
- Consistent business definitions.
- Historical reporting.
- Integration of multiple sources.
- Supports dashboards and BI tools.

### 8.6 Challenges

- Data modeling complexity.
- ETL/ELT maintenance.
- Storage and compute costs.
- Schema and transformation management.
- Handling late-arriving corrections.

---

## 9. Data Lake vs Data Warehouse

| Feature | Data Lake | Data Warehouse |
|---|---|---|
| Main purpose | Store diverse raw and processed data | Analytical reporting |
| Data formats | Structured, semi-structured, unstructured | Primarily structured analytical data |
| Schema approach | Often schema-on-read or managed table schemas | Commonly structured schemas |
| Storage | Object storage is common | Managed warehouse storage |
| Processing | Flexible processing engines | Warehouse query engine |
| Users | Data engineers, data scientists, analysts | Analysts, BI teams, business users |
| Example | AWS S3 | Amazon Redshift |
| Typical data | Raw logs, JSON, Parquet, media | Fact and dimension tables |

### Interview answer

A data lake is designed to store large volumes of data in different formats, including raw data. A data warehouse is designed to provide structured, optimized data for analytics and reporting.

---

## 10. Data Lakehouse

A data lakehouse combines the flexible storage capabilities of a data lake with advanced data-management and analytical features commonly associated with data warehouses.

It provides capabilities such as:

- Transactional table operations.
- Schema enforcement.
- Schema evolution.
- Time travel.
- Concurrent reads and writes.
- Metadata management.

### 10.1 Architecture

```text
           Source Systems
                  |
                  v
             Data Lake
                  |
                  v
        Table Format Layer
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Delta    Iceberg  Hudi
          |       |       |
          +-------+-------+
                  |
                  v
          Processing Engines
                  |
          +-------+-------+
          |               |
          v               v
       Analytics       Machine Learning
```

### 10.2 Common lakehouse technologies

**Delta Lake**

An open-source storage framework that adds transactional table capabilities to data lakes.

**Apache Iceberg**

An open table format designed for large analytical datasets, with features such as schema evolution and snapshot-based table management.

**Apache Hudi**

An open table format supporting incremental data processing and record-level updates.

### 10.3 Why use a lakehouse?

Traditional data lakes provide flexible, low-cost storage but can need additional mechanisms for reliable table updates and concurrent access.

A lakehouse adds table-management capabilities to make analytical workloads more reliable.

### 10.4 Data lake vs warehouse vs lakehouse

| Feature | Data Lake | Data Warehouse | Lakehouse |
|---|---|---|---|
| Raw data storage | Yes | Not its primary purpose | Yes |
| Structured analytics | Supported through engines | Core purpose | Supported |
| Unstructured data | Strong support | Limited or platform-dependent | Strong storage support |
| Transactions | Depends on storage/table format | Commonly supported | Supported by table format |
| Schema enforcement | Depends on implementation | Commonly strong | Supported |
| Typical technology | S3 | Redshift | S3 + Iceberg/Delta |
| Primary use | Flexible data storage | Business analytics | Unified lake and analytical workloads |

---

## 11. ETL vs ELT

ETL stands for Extract, Transform, Load.

ELT stands for Extract, Load, Transform.

### 11.1 ETL architecture

Data is transformed before being loaded into the destination.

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

Example:

- Extract network metrics from PostgreSQL.
- Convert CPU values into numeric types.
- Remove invalid records.
- Normalize region names.
- Load transformed records into the warehouse.

### 11.2 ELT architecture

Raw data is loaded first, then transformed inside the destination.

```text
Source Systems
      |
      v
    Extract
      |
      v
      Load
      |
      v
  Raw Data Lake
      |
      v
   Transform
      |
      v
 Curated Tables
```

Example:

Load raw JSON data into AWS S3 and transform it using Spark or a warehouse engine.

### 11.3 Comparison

| Feature | ETL | ELT |
|---|---|---|
| Transformation | Before loading | After loading |
| Destination | Receives transformed data | Receives raw data first |
| Compute | External processing layer | Destination compute |
| Raw data retention | Depends on design | Commonly retained |
| Flexibility | Transformation pipeline dependent | Raw data can support multiple transformations |
| Common use | Pre-load cleansing and masking | Cloud data lake and warehouse analytics |

### 11.4 When to use ETL

- Sensitive data must be masked before storage.
- Data must be cleaned before entering the destination.
- Destination has limited transformation capability.
- External processing is required.

### 11.5 When to use ELT

- Raw data should be retained.
- Warehouse compute is powerful.
- Multiple teams need different transformations.
- Large analytical datasets need scalable processing.

**Interview point:** ETL transforms data before loading, whereas ELT loads data first and transforms it afterward.

---

## 12. Data Partitioning

Data partitioning means dividing a large dataset into smaller logical or physical parts.

It improves scalability and can reduce the amount of data read during queries.

### Example

Suppose a data lake contains 10 TB of network metrics collected over several years.

Instead of storing everything in one logical dataset without organization, partition it by date and region.

```text
network-metrics/
    year=2026/
        month=12/
            day=11/
                region=Bengaluru/
                region=Hyderabad/
            day=12/
                region=Bengaluru/
                region=Hyderabad/
```

A query for December 12 can potentially read only the relevant partitions.

### 12.1 Types of partitioning

**A. Horizontal partitioning**

Divides rows into separate partitions.

Example:

```text
Table: network_metrics

Partition 1: Records for January
Partition 2: Records for February
Partition 3: Records for March
```

Each partition contains different rows.

**B. Vertical partitioning**

Divides columns into separate groups.

Example:

```text
Partition A:
device_id, region

Partition B:
device_id, cpu_usage, memory_usage
```

Vertical partitioning can be useful when groups of columns are accessed independently, but requires a way to associate the records.

### 12.2 Partitioning strategies

| Strategy | Explanation | Example |
|---|---|---|
| Range | Partition by value ranges | Dates by month |
| List | Partition by specific values | Region |
| Hash | Hash key determines partition | Device ID |
| Composite | Combine multiple strategies | Date + region |

### 12.3 Range partitioning

Example: Partition a database table by month.

```sql
CREATE TABLE network_metrics (
    device_id VARCHAR(50),
    metric_date DATE,
    cpu_usage DECIMAL(5,2)
)
PARTITION BY RANGE (metric_date);
```

Exact partition creation syntax varies by database.

### 12.4 Hash partitioning

A hash function determines which partition receives a record.

Conceptually:

```text
partition = hash(device_id) % number_of_partitions
```

Example:

```text
R101 -> Partition 1
R102 -> Partition 3
R103 -> Partition 2
R104 -> Partition 1
```

This can distribute records across partitions.

### 12.5 Why partitioning is important

- Reduces unnecessary data scans.
- Improves query performance when filters align with partitions.
- Supports parallel processing.
- Helps organize large datasets.
- Enables partition-level retention and reprocessing.

### 12.6 Partitioning vs sharding

| Partitioning | Sharding |
|---|---|
| Divides data into partitions | Distributes data across independent database nodes |
| Can be logical or physical | Usually involves horizontal distribution across nodes |
| May exist within one database system | Commonly spans multiple database instances |
| Used for organization and query efficiency | Used for scalability and distribution |

### 12.7 Partition pruning

Partition pruning means skipping partitions that cannot contain the requested data.

Example:

```sql
SELECT *
FROM network_metrics
WHERE metric_date = DATE '2026-12-12';
```

If the table is partitioned by date, the database may scan only the relevant partition.

### 12.8 Partitioning best practices

- Partition using common query filters.
- Avoid excessively small partitions.
- Avoid too many tiny files.
- Choose partition granularity based on data volume.
- Monitor partition sizes.
- Plan retention and archival.
- Avoid highly skewed partition keys.

**Interview point:** Partitioning improves performance only when the partition strategy matches the workload. Poor partition design can increase overhead rather than improve performance.

---

## 13. Big Data Formats

Big Data systems process data in several file formats.

Choosing the right format affects:

- Storage cost.
- Read performance.
- Write performance.
- Compression.
- Schema management.
- Interoperability.

### 13.1 CSV

CSV stands for Comma-Separated Values.

Example:

```csv
device_id,cpu_usage,region
R101,75,Bengaluru
R102,80,Hyderabad
```

Characteristics:

- Human-readable.
- Simple.
- Widely supported.
- Limited schema information.
- Not ideal for complex nested data.

Suitable for simple exports and data exchange.

### 13.2 JSON

JSON stands for JavaScript Object Notation.

Example:

```json
{
  "device_id": "R101",
  "metrics": {
    "cpu": 75,
    "memory": 60
  }
}
```

Characteristics:

- Supports nested structures.
- Human-readable.
- Commonly used by APIs.
- Flexible schema.
- More verbose than binary formats.

Suitable for API ingestion and semi-structured events.

### 13.3 Avro

Avro is a row-oriented binary serialization format with schema support.

Characteristics:

- Compact binary representation.
- Schema-based serialization.
- Schema evolution support.
- Common in Kafka and data pipelines.

Example schema:

```json
{
  "type": "record",
  "name": "NetworkMetric",
  "fields": [
    {
      "name": "device_id",
      "type": "string"
    },
    {
      "name": "cpu_usage",
      "type": "double"
    }
  ]
}
```

Suitable for event streaming and data exchange.

### 13.4 Parquet

Parquet is a columnar binary storage format.

Characteristics:

- Column-oriented storage.
- Compression support.
- Efficient analytical reads.
- Supports nested data.
- Stores schema information.

Example:

```text
network_metrics/
    part-0001.parquet
    part-0002.parquet
    part-0003.parquet
```

Suitable for data lakes, Spark, and analytical workloads.

### 13.5 ORC

ORC stands for Optimized Row Columnar.

It is a columnar storage format designed for analytical workloads.

Characteristics:

- Columnar organization.
- Compression.
- Statistics and indexes for query optimization.
- Efficient analytical reads.

Commonly associated with Hive-based data processing.

### 13.6 Row-oriented vs column-oriented formats

**Row-oriented**

Stores fields of a record together.

Example:

```text
R101,75,60,Bengaluru
R102,80,65,Hyderabad
R103,90,70,Chennai
```

Useful when applications frequently read or write complete records.

Examples: CSV, Avro.

**Column-oriented**

Stores values from the same column together.

```text
device_id:
R101, R102, R103

cpu_usage:
75, 80, 90

memory_usage:
60, 65, 70
```

Useful for analytical queries that read selected columns.

Examples: Parquet, ORC.

### 13.7 Format comparison

| Format | Storage type | Schema support | Main use |
|---|---|---|---|
| CSV | Text, row-oriented | Limited | Simple data exchange |
| JSON | Text, semi-structured | Flexible structure | APIs and events |
| Avro | Binary, row-oriented | Strong schema support | Event streaming |
| Parquet | Binary, column-oriented | Yes | Analytics |
| ORC | Binary, column-oriented | Yes | Analytical processing |

### 13.8 Which format should you choose?

| Requirement | Recommended format |
|---|---|
| Simple export | CSV |
| REST API payload | JSON |
| Kafka event serialization | Avro, JSON, or Protobuf depending on requirements |
| Large analytical queries | Parquet or ORC |
| Schema-based event exchange | Avro |
| Data lake analytics | Parquet |
| Hive-oriented analytics | ORC |

**Important:** No format is universally best. Choose based on workload, schema requirements, compatibility, and read/write patterns.

---

## 14. How Big Data Technologies Work Together

Consider an enterprise telecom analytics platform.

### Business requirement

The company wants:

1. Real-time network monitoring.
2. Daily performance reports.
3. Historical analytics.
4. Compliance dashboards.
5. Predictive network failure analysis.

### Architecture

```text
                    DATA SOURCES
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          NMS/EMS     Databases   Application Logs
             |           |           |
             +-----------+-----------+
                         |
                         v
                  DATA INGESTION
                         |
                +--------+--------+
                |                 |
                v                 v
              Kafka          Batch Extract
                |                 |
                v                 v
         STREAM PROCESSING   BATCH PROCESSING
                |                 |
                v                 v
          Real-time Alerts    Apache Spark
                |                 |
                +--------+--------+
                         |
                         v
                    AWS S3 LAKE
                         |
                  Bronze / Silver / Gold
                         |
                         v
                  LAKEHOUSE TABLES
                  Iceberg / Delta
                         |
                         v
                  DATA WAREHOUSE
                         |
                         v
                 Analytics / BI / ML
                         |
                         v
                 Spring Boot APIs
                         |
                         v
                  React Dashboard
```

### Technology responsibilities

| Technology | Responsibility |
|---|---|
| Apache Kafka | Event ingestion and distribution |
| Apache Spark | Distributed batch and stream processing |
| Apache Flink | Stateful stream processing |
| Apache Airflow | Workflow orchestration |
| AWS S3 | Data lake storage |
| Apache Iceberg / Delta Lake | Lakehouse table management |
| Amazon Redshift | Analytical data warehouse |
| PostgreSQL | Operational relational storage |
| Spring Boot | Business APIs and application services |
| React | User-facing dashboard |

### Important architectural distinction

- Kafka transports and stores event streams.
- Spark and Flink process data.
- Airflow coordinates workflows.
- S3 stores data.
- Iceberg and Delta Lake manage analytical tables.
- A warehouse supports analytical queries.
- Spring Boot exposes business functionality.

These technologies solve different problems and are often integrated rather than used as alternatives.

---

## 15. Interview Questions and Answers

### Q1. What is Big Data?

Big Data refers to large and complex datasets that traditional systems cannot efficiently store and process. Distributed storage and computing technologies help manage these datasets.

### Q2. Explain the three Vs of Big Data.

Volume represents the amount of data, velocity represents the speed at which data is generated and processed, and variety represents different data types and formats.

### Q3. What is batch processing?

Batch processing collects data over a period and processes it together at scheduled intervals. Daily reporting and monthly billing are common examples.

### Q4. What is stream processing?

Stream processing continuously processes incoming events as they arrive. Real-time monitoring and fraud detection are common examples.

### Q5. What is the difference between batch and stream processing?

Batch processing handles accumulated records periodically, while stream processing handles continuously arriving events with lower latency.

### Q6. What is distributed computing?

Distributed computing divides a workload across multiple machines that cooperate to process data or execute tasks.

### Q7. Why is distributed computing useful?

It improves processing capacity and scalability by distributing work across machines. It also allows workloads to continue or recover when individual nodes fail, provided the system is designed for fault tolerance.

### Q8. What is horizontal scaling?

Horizontal scaling means adding more machines or nodes to increase system capacity.

### Q9. What is vertical scaling?

Vertical scaling means increasing the CPU, memory, or storage capacity of an existing machine.

### Q10. What is Hadoop?

Hadoop is a distributed computing ecosystem that includes HDFS for storage, YARN for resource management, and MapReduce for distributed batch processing.

### Q11. What is MapReduce?

MapReduce is a distributed processing model. The Map phase produces intermediate key-value pairs, and the Reduce phase aggregates values by key.

### Q12. What is a data lake?

A data lake is a centralized storage platform that can store structured, semi-structured, and unstructured data in raw or processed form.

### Q13. What is a data warehouse?

A data warehouse is a centralized platform optimized for structured analytical queries, reporting, and business intelligence.

### Q14. What is the difference between a data lake and a data warehouse?

A data lake stores diverse data formats, including raw data, while a data warehouse provides structured and optimized datasets for analytics and reporting.

### Q15. What is a data lakehouse?

A data lakehouse combines data-lake storage with advanced table-management capabilities such as transactions, schema enforcement, and time travel.

### Q16. What is the difference between ETL and ELT?

ETL transforms data before loading it into the destination. ELT loads raw data first and transforms it inside the destination platform.

### Q17. What are Bronze, Silver, and Gold layers?

Bronze contains raw data, Silver contains cleaned and standardized data, and Gold contains curated business-ready data.

### Q18. What is data partitioning?

Data partitioning divides large datasets into smaller parts based on attributes such as date, region, or hash key. It can improve query performance and parallel processing.

### Q19. What is partition pruning?

Partition pruning is the process of skipping irrelevant partitions when executing a query.

### Q20. What is the difference between partitioning and sharding?

Partitioning divides data into logical or physical sections. Sharding distributes data across multiple database nodes or instances to support scale and distribution.

### Q21. What is the difference between CSV and Parquet?

CSV is a human-readable text format that stores records as rows. Parquet is a columnar binary format optimized for analytical queries and compression.

### Q22. What is Avro?

Avro is a schema-based binary serialization format commonly used for event streaming and data exchange.

### Q23. Why is Parquet preferred for analytics?

Parquet stores data by columns, allowing analytical engines to read only the required columns. It also supports compression and schema information.

### Q24. What is the difference between row-oriented and column-oriented formats?

Row-oriented formats store fields of each record together and are useful for record-level access. Column-oriented formats store values by column and are useful for analytical queries.

### Q25. What is the difference between Kafka and Spark?

Kafka is a distributed event-streaming platform used to publish, store, and distribute events. Spark is a distributed processing engine used to transform and analyze data.

### Q26. What is the difference between Airflow and Spark?

Airflow orchestrates workflows and manages task dependencies. Spark performs distributed data processing.

### Q27. What is the difference between Spark and Flink?

Both support distributed data processing. Spark supports batch and streaming workloads through Structured Streaming, while Flink is particularly known for stateful stream processing and event-time capabilities.

### Q28. What is a data swamp?

A data swamp is a poorly governed data lake where data is difficult to discover, trust, understand, or use because of missing metadata, quality controls, and governance.

### Q29. What is Lambda architecture?

Lambda architecture combines batch and stream-processing paths to provide historical accuracy and low-latency results.

### Q30. What is Kappa architecture?

Kappa architecture uses an event-streaming approach as the primary processing model, allowing data to be replayed from an event log when recomputation is required.

---

## 16. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Big Data | Large and complex datasets |
| Volume | Amount of data |
| Velocity | Speed of data generation and processing |
| Variety | Different data formats |
| Veracity | Data reliability |
| Value | Business usefulness |
| Batch processing | Process accumulated data |
| Stream processing | Process continuously arriving events |
| Distributed computing | Divide work across multiple nodes |
| Horizontal scaling | Add more machines |
| Vertical scaling | Increase machine resources |
| Hadoop | Distributed storage and processing ecosystem |
| HDFS | Distributed file storage |
| YARN | Cluster resource management |
| MapReduce | Map and Reduce processing model |
| Data lake | Store diverse raw and processed data |
| Data warehouse | Structured analytical platform |
| Data lakehouse | Data lake with advanced table capabilities |
| ETL | Transform before loading |
| ELT | Load before transforming |
| Partitioning | Divide data into smaller sections |
| Partition pruning | Skip irrelevant partitions |
| CSV | Simple text-based row format |
| JSON | Flexible semi-structured format |
| Avro | Schema-based row-oriented binary format |
| Parquet | Columnar analytical format |
| ORC | Columnar analytical format |
| Kafka | Event streaming |
| Spark | Distributed data processing |
| Flink | Stateful stream processing |
| Airflow | Workflow orchestration |

### Important comparisons

| Comparison | Key difference |
|---|---|
| Batch vs streaming | Periodic vs continuous |
| Vertical vs horizontal scaling | Bigger machine vs more machines |
| Lake vs warehouse | Flexible data storage vs structured analytics |
| Lake vs lakehouse | Basic data lake vs enhanced table management |
| ETL vs ELT | Transform before vs after loading |
| Partitioning vs sharding | Data division vs distribution across database nodes |
| CSV vs JSON | Tabular text vs structured semi-structured data |
| Avro vs Parquet | Row-oriented vs column-oriented binary storage |
| Kafka vs Spark | Event distribution vs data processing |
| Airflow vs Spark | Orchestration vs computation |

---

## 17. SDE-2 Interview Preparation Checklist

- [ ] Explain Big Data and the 3 Vs.
- [ ] Explain the 5 Vs.
- [ ] Design a batch-processing architecture.
- [ ] Design a real-time stream-processing architecture.
- [ ] Explain batch vs stream processing.
- [ ] Explain distributed computing.
- [ ] Understand horizontal and vertical scaling.
- [ ] Understand Hadoop, HDFS, YARN, and MapReduce.
- [ ] Explain data lake architecture.
- [ ] Explain Bronze, Silver, and Gold layers.
- [ ] Explain data warehouse architecture.
- [ ] Understand fact and dimension tables.
- [ ] Explain star schema.
- [ ] Explain data lakehouse architecture.
- [ ] Understand Delta Lake, Apache Iceberg, and Hudi.
- [ ] Explain ETL vs ELT.
- [ ] Explain range, list, hash, and composite partitioning.
- [ ] Understand partition pruning.
- [ ] Explain partitioning vs sharding.
- [ ] Compare CSV, JSON, Avro, Parquet, and ORC.
- [ ] Explain row-oriented vs column-oriented formats.
- [ ] Understand Kafka, Spark, Flink, and Airflow responsibilities.
- [ ] Design an end-to-end telecom Big Data architecture.
- [ ] Explain event time, processing time, and stream windowing.
- [ ] Discuss scalability, fault tolerance, and data recovery.

**SDE-2 expectation:** You should be able to design a scalable Big Data architecture, explain why batch or streaming processing is appropriate, choose storage and file formats, partition large datasets, and describe how Kafka, Spark, Airflow, AWS S3, and a data warehouse work together in a production system.

# 13.2 Apache Spark

## 1. Introduction to Apache Spark

Apache Spark is an open-source, distributed data-processing engine designed to process large datasets across multiple machines.

It supports:

- Batch processing.
- Stream processing.
- SQL analytics.
- Machine learning.
- Graph processing.
- Distributed data transformations.

Spark distributes computation across multiple worker machines instead of processing everything on a single server.

### Real-world example: Telecom network analytics

Imagine a telecom company receives 10 TB of network logs every day from thousands of network devices.

The company wants to:

- Calculate average CPU utilization by region.
- Identify devices with frequent failures.
- Detect network performance degradation.
- Generate daily compliance reports.
- Analyze historical network trends.

Apache Spark can distribute these computations across multiple machines.

```text
             Network Devices
                    |
                    v
               Data Sources
                    |
                    v
              AWS S3 / Kafka
                    |
                    v
               Apache Spark
                    |
           +--------+--------+
           |        |        |
           v        v        v
        Worker 1 Worker 2 Worker 3
           |        |        |
           +--------+--------+
                    |
                    v
             Aggregated Results
                    |
              +-----+-----+
              |           |
              v           v
          Data Lake    Warehouse
              |           |
              +-----+-----+
                    |
                    v
             Analytics Dashboard
```

**Important:** Spark is a processing engine, not a database or message broker. It reads data from storage systems and processes it.

---

## 2. Spark Architecture

Spark follows a distributed master-worker execution model.

Its major components are:

1. Driver.
2. Executors.
3. Cluster Manager.
4. Worker Nodes.
5. Jobs.
6. Stages.
7. Tasks.

### 2.1 High-level architecture

```text
                  Spark Application
                          |
                          v
                     DRIVER
              +--------------------+
              | SparkSession       |
              | SparkContext       |
              | DAG Scheduler      |
              | Task Scheduler     |
              | Catalyst Optimizer |
              +--------------------+
                          |
                          v
                  CLUSTER MANAGER
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
           Worker 1    Worker 2    Worker 3
              |           |           |
              v           v           v
          Executor    Executor    Executor
          +------+    +------+    +------+
          |Task 1|    |Task 3|    |Task 5|
          |Task 2|    |Task 4|    |Task 6|
          +------+    +------+    +------+
              |           |           |
              +-----------+-----------+
                          |
                          v
                   Final Results
```

### 2.2 Component responsibilities

| Component | Responsibility |
|---|---|
| Driver | Coordinates the Spark application |
| SparkSession | Main entry point for Spark SQL and DataFrame APIs |
| SparkContext | Connects the application to the cluster |
| Cluster Manager | Allocates cluster resources |
| Worker Node | Machine that provides resources |
| Executor | Runs tasks and stores cached data |
| Job | Execution triggered by an action |
| Stage | Group of tasks separated by shuffle boundaries |
| Task | Smallest unit of execution, typically processing one partition |

---

## 3. Driver

The Driver is the central coordinating process of a Spark application.

It is responsible for planning, scheduling, and monitoring distributed execution.

### Responsibilities

- Creates SparkSession and SparkContext.
- Builds the execution plan.
- Converts operations into jobs.
- Divides jobs into stages.
- Creates tasks.
- Coordinates task execution.
- Tracks task status.
- Collects results when requested.
- Handles application-level coordination and failures.

### Example

```java
SparkSession spark = SparkSession.builder()
        .appName("NetworkAnalytics")
        .master("local[*]")
        .getOrCreate();
```

The Spark application runs through the driver.

For cluster deployment, the driver can run on a cluster node or on the client machine, depending on deployment mode.

### Driver execution flow

```text
Spark Application
       |
       v
SparkSession
       |
       v
Build Logical Plan
       |
       v
Optimize Execution Plan
       |
       v
Create DAG
       |
       v
Divide into Stages
       |
       v
Create Tasks
       |
       v
Schedule Tasks on Executors
```

### Important interview point

The Driver coordinates execution, but it does not normally perform all distributed data processing itself.

Executors perform the distributed tasks.

**What happens if the driver fails?**

The Spark application generally fails because the driver manages application execution. Recovery behavior depends on the cluster manager, deployment configuration, and orchestration setup. A new application run may be required.

---

## 4. Executors

Executors are processes launched for a Spark application on worker nodes.

They execute tasks assigned by the driver.

### Responsibilities

- Execute tasks.
- Process data partitions.
- Store cached and persisted data.
- Return task results and status.
- Report execution information to the driver.

### Example

Suppose a dataset has 8 partitions and Spark has 4 available executors.

A simplified execution might look like this:

```text
             Driver
               |
       +-------+-------+
       |       |       |
       v       v       v
    Executor Executor Executor
       1       2       3
       |       |       |
     P1,P2   P3,P4   P5,P6
       |       |       |
       +-------+-------+
               |
          Remaining work
               |
               v
            Executor
                4
               |
              P7,P8
```

Actual scheduling depends on available cores, task slots, data locality, and cluster resources.

### Executor configuration

Important settings include:

```properties
spark.executor.instances=4
spark.executor.cores=2
spark.executor.memory=4g
```

These settings request:

- 4 executor instances.
- 2 CPU cores per executor.
- 4 GB executor memory per executor.

Configuration support and behavior depend on the cluster manager and deployment mode.

### Executor vs Driver

| Driver | Executor |
|---|---|
| Coordinates application | Executes tasks |
| Builds execution plans | Processes data partitions |
| Schedules tasks | Runs scheduled tasks |
| Tracks application progress | Reports task progress |
| Usually one per application | Usually multiple per application |
| Manages application execution | Can cache distributed data |

**Interview answer:**

The driver coordinates the Spark application by creating jobs, stages, and tasks. Executors run those tasks across worker nodes and can cache intermediate or reused datasets.

---

## 5. Cluster Manager

A Cluster Manager manages the resources available across the cluster.

It allocates resources such as CPU and memory for Spark applications.

### Supported cluster managers

| Cluster Manager | Description |
|---|---|
| Standalone | Spark's built-in cluster manager |
| YARN | Hadoop ecosystem resource manager |
| Kubernetes | Container orchestration platform |
| Local | Runs Spark locally, mainly for development and testing |

### Architecture

```text
             Spark Driver
                  |
                  v
            Cluster Manager
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Worker 1 Worker 2 Worker 3
          |       |       |
          v       v       v
       Executor Executor Executor
```

### Cluster Manager vs Driver

The Cluster Manager allocates resources.

The Driver coordinates the application and schedules its tasks.

They have different responsibilities.

### Example: Spark on Kubernetes

```text
              Kubernetes Cluster
                      |
                Spark Driver Pod
                      |
                      v
              Kubernetes API
                      |
             +--------+--------+
             |        |        |
             v        v        v
          Executor Executor Executor
             Pod      Pod      Pod
```

The driver requests executor resources, and Kubernetes schedules executor pods onto available nodes.

---

## 6. Spark Execution Hierarchy

Understanding Job, Stage, and Task is extremely important for Spark interviews.

```text
Spark Application
       |
       +---- Job 1
       |       |
       |       +---- Stage 1
       |       |       |
       |       |       +---- Task 1
       |       |       +---- Task 2
       |       |       +---- Task 3
       |       |
       |       +---- Stage 2
       |               |
       |               +---- Task 4
       |               +---- Task 5
       |
       +---- Job 2
               |
               +---- Stage 3
                       |
                       +---- Task 6
                       +---- Task 7
```

### 6.1 Job

A Job is created when an action triggers execution of a Spark computation.

Examples of actions:

- count()
- collect()
- show()
- save()
- write()

Example:

```java
long count = df.count();
```

This action triggers Spark execution.

A Spark application can execute multiple jobs.

### 6.2 Stage

A Stage is a group of tasks that can execute without crossing a shuffle dependency boundary.

A job is typically divided into multiple stages.

A shuffle operation generally creates a stage boundary.

Example:

```java
Dataset<Row> result = df
        .groupBy("region")
        .count();

result.show();
```

Spark may create:

- A stage to read and partially aggregate input partitions.
- A shuffle to redistribute records by region.
- A subsequent stage to complete aggregation.

The exact physical plan depends on optimization and execution details.

### 6.3 Task

A Task is the smallest unit of Spark execution.

A task typically processes one partition within a stage.

Example:

Suppose a stage has 10 partitions.

Spark generally creates 10 tasks for that stage.

```text
Stage 1
  |
  +---- Task 1 -> Partition 1
  +---- Task 2 -> Partition 2
  +---- Task 3 -> Partition 3
  +---- Task 4 -> Partition 4
  +---- ...
  +---- Task 10 -> Partition 10
```

Tasks can run concurrently depending on available executor cores.

### 6.4 Job vs Stage vs Task

| Concept | Meaning | Example |
|---|---|---|
| Job | Execution triggered by an action | df.count() |
| Stage | Tasks grouped around shuffle dependencies | Pre-shuffle stage |
| Task | Processes one partition in a stage | Process partition 1 |

**Easy way to remember:**

- Job = What Spark needs to execute.
- Stage = A group of tasks separated by shuffle boundaries.
- Task = Work performed on one partition.

---

## 7. RDD (Resilient Distributed Dataset)

RDD is Spark's fundamental distributed collection abstraction.

It represents an immutable, partitioned collection of records that can be processed in parallel.

### 7.1 Meaning of RDD

**Resilient:** Can recover lost partitions using lineage when possible.

**Distributed:** Data is spread across multiple partitions and machines.

**Dataset:** Represents a collection of records.

### 7.2 Characteristics

- Immutable.
- Distributed.
- Partitioned.
- Supports parallel processing.
- Supports transformations and actions.
- Uses lineage for fault recovery.
- Provides low-level control over data processing.

### 7.3 Creating an RDD

Example in Java:

```java
JavaSparkContext sc =
        new JavaSparkContext(
                spark.sparkContext()
        );

JavaRDD<Integer> numbers =
        sc.parallelize(
                Arrays.asList(10, 20, 30, 40, 50),
                3
        );
```

This creates an RDD with three partitions.

### 7.4 RDD transformations

```java
JavaRDD<Integer> filtered =
        numbers.filter(number -> number > 20);

JavaRDD<Integer> squared =
        filtered.map(number -> number * number);
```

### 7.5 RDD actions

```java
long count = squared.count();

List<Integer> result = squared.collect();
```

### 7.6 RDD lineage

RDD lineage describes how an RDD was derived from previous RDDs.

Example:

```text
Source RDD
    |
    v
Filter RDD
    |
    v
Map RDD
    |
    v
Result RDD
```

If a partition is lost, Spark can recompute it from the lineage and available source data.

This is one of the mechanisms that makes RDDs resilient.

### 7.7 When to use RDD?

- Low-level transformations are required.
- Custom partitioning logic is needed.
- Data is not naturally represented as structured rows.
- Fine-grained control over processing is important.

For most structured-data workloads, DataFrames are generally preferred because Spark can optimize their execution.

---

## 8. DataFrame

A DataFrame is a distributed collection of data organized into named columns, similar to a relational database table.

It provides a structured API for distributed data processing.

### Example

| device_id | region | cpu_usage |
|---|---|---:|
| R101 | Bengaluru | 75 |
| R102 | Hyderabad | 85 |
| R103 | Bengaluru | 95 |

### 8.1 Creating a DataFrame

Java example:

```java
SparkSession spark = SparkSession.builder()
        .appName("NetworkAnalytics")
        .master("local[*]")
        .getOrCreate();

Dataset<Row> df = spark.read()
        .option("header", "true")
        .option("inferSchema", "true")
        .csv("network_metrics.csv");
```

### 8.2 DataFrame transformations

```java
Dataset<Row> result = df
        .filter(col("cpu_usage").gt(80))
        .groupBy("region")
        .count();
```

### 8.3 DataFrame actions

```java
result.show();

long total = df.count();
```

### 8.4 DataFrame advantages

- Structured data processing.
- SQL-like operations.
- Query optimization.
- Catalyst optimizer support.
- Efficient physical execution.
- Integration with Spark SQL.

**Important:** In modern Spark, a DataFrame is represented as a `Dataset<Row>`.

---

## 9. Dataset

Dataset is a strongly typed distributed collection abstraction available in Scala and Java Spark APIs.

It combines the benefits of structured processing with compile-time type safety.

### Example: Java Dataset

Define a Java class:

```java
public class NetworkMetric
        implements Serializable {

    private String deviceId;
    private String region;
    private double cpuUsage;

    public NetworkMetric() {
    }

    public NetworkMetric(
            String deviceId,
            String region,
            double cpuUsage) {

        this.deviceId = deviceId;
        this.region = region;
        this.cpuUsage = cpuUsage;
    }

    public String getDeviceId() {
        return deviceId;
    }

    public String getRegion() {
        return region;
    }

    public double getCpuUsage() {
        return cpuUsage;
    }
}
```

Create an encoder and Dataset:

```java
Encoder<NetworkMetric> encoder =
        Encoders.bean(NetworkMetric.class);

Dataset<NetworkMetric> metrics =
        spark.read()
                .json("network_metrics.json")
                .as(encoder);
```

Now transformations can work with typed objects.

```java
Dataset<NetworkMetric> criticalMetrics =
        metrics.filter(
                metric -> metric.getCpuUsage() > 90
        );
```

### 9.1 DataFrame vs Dataset vs RDD

| Feature | RDD | DataFrame | Dataset |
|---|---|---|---|
| Abstraction | Distributed collection | Structured rows and columns | Typed structured records |
| Type safety | Depends on language/API | No compile-time column type safety | Strongly typed API |
| Optimization | Limited SQL optimization | Catalyst optimization | Catalyst optimization |
| Schema | No fixed relational schema | Yes | Yes |
| API level | Low-level | High-level | High-level and typed |
| Java support | Yes | Yes | Yes |
| Scala support | Yes | Yes | Yes |
| Common usage | Custom low-level processing | Structured analytics | Typed structured processing |

**Important interview detail:**

- DataFrame is an alias for `Dataset<Row>`.
- Java and Scala support Dataset.
- PySpark primarily exposes DataFrames rather than the typed JVM Dataset API.

### Which one should you use?

- Use DataFrames for most structured analytics.
- Use Datasets when typed JVM operations provide value.
- Use RDDs when lower-level processing control is necessary.

---

## 10. Transformations

Transformations are operations that create a new RDD or Dataset from an existing one.

They do not normally execute the computation immediately.

Examples:

- map()
- filter()
- flatMap()
- select()
- groupBy()
- join()
- distinct()
- union()

### 10.1 map()

Transforms each record into another record.

Example:

```java
JavaRDD<Integer> numbers =
        sc.parallelize(
                Arrays.asList(1, 2, 3, 4)
        );

JavaRDD<Integer> squared =
        numbers.map(number -> number * number);
```

Conceptual result:

```text
Input:  1, 2, 3, 4
Output: 1, 4, 9, 16
```

### 10.2 filter()

Returns records matching a condition.

```java
JavaRDD<Integer> filtered =
        numbers.filter(number -> number > 2);
```

Result:

```text
3, 4
```

### 10.3 flatMap()

Transforms each input record into zero or more output records and flattens the results.

Example:

```java
JavaRDD<String> words =
        lines.flatMap(
                line -> Arrays.asList(
                        line.split(" ")
                ).iterator()
        );
```

### 10.4 select()

Selects specific DataFrame columns.

```java
Dataset<Row> selected =
        df.select("device_id", "cpu_usage");
```

### 10.5 groupBy()

Groups records by a column.

```java
Dataset<Row> grouped =
        df.groupBy("region")
          .count();
```

### 10.6 join()

Combines datasets based on a matching condition.

```java
Dataset<Row> result =
        metrics.join(
                devices,
                metrics.col("device_id")
                        .equalTo(devices.col("device_id"))
        );
```

### 10.7 union()

Combines datasets with compatible schemas.

```java
Dataset<Row> combined =
        dataset1.union(dataset2);
```

### 10.8 Important characteristic

RDD transformations and DataFrame/Dataset transformations are generally lazy. Spark records the operations and executes them when an action requires results.

---

## 11. Actions

Actions trigger execution and produce results or write data to an external destination.

Common RDD actions:

| Action | Purpose |
|---|---|
| collect() | Returns all records to the driver |
| count() | Returns record count |
| first() | Returns the first record |
| take(n) | Returns the first n records |
| reduce() | Aggregates records |
| foreach() | Executes an operation for each record |

DataFrame/Dataset actions include:

| Action | Purpose |
|---|---|
| show() | Displays records |
| count() | Counts records |
| collectAsList() | Returns rows to the driver as a list |
| takeAsList(n) | Returns limited records |
| write() | Writes data to a destination |
| foreach() | Executes an operation for records |

### Example

```java
Dataset<Row> filtered =
        df.filter(col("cpu_usage").gt(80));

long count = filtered.count();
```

Here:

- `filter()` is a transformation.
- `count()` is an action.

### Important production warning: collect()

```java
List<Row> rows = df.collectAsList();
```

This brings the entire dataset to the driver.

For a very large dataset, it can cause driver memory exhaustion.

Prefer distributed processing or limited collection:

```java
List<Row> rows = df.limit(100).collectAsList();
```

---

## 12. Lazy Evaluation

Lazy evaluation means Spark does not execute transformations immediately.

Instead, it records the operations and executes them when an action is called.

### Example

```java
Dataset<Row> filtered =
        df.filter(col("cpu_usage").gt(80));

Dataset<Row> selected =
        filtered.select("device_id", "cpu_usage");
```

At this point, Spark has generally constructed a logical plan but has not executed the full data-processing computation.

Now:

```java
selected.show();
```

The action triggers execution.

### Execution flow

```text
Read Dataset
     |
     v
Apply Filter
     |
     v
Apply Select
     |
     v
Build Execution Plan
     |
     v
Wait for Action
     |
     v
show()
     |
     v
Execute Distributed Computation
```

### 12.1 Benefits

- Allows query optimization.
- Eliminates unnecessary operations.
- Combines transformations.
- Enables efficient physical execution.
- Avoids processing data before results are needed.

### 12.2 Catalyst optimizer

Spark SQL uses Catalyst to optimize structured queries.

It performs optimizations such as:

- Predicate pushdown.
- Projection pruning.
- Constant folding.
- Boolean simplification.
- Logical plan optimization.
- Physical plan selection.

Example:

```java
Dataset<Row> result = df
        .filter(col("region").equalTo("Bengaluru"))
        .select("device_id", "cpu_usage");
```

Spark may push the filter closer to the data source if the source supports it.

This can reduce the amount of data read.

### 12.3 Execution plan inspection

```java
result.explain(true);
```

This displays query-plan information, including logical and physical planning details.

For performance analysis, inspect:

- Scan operations.
- Filters.
- Exchanges.
- Joins.
- Aggregations.
- Partition counts.

**Interview answer:**

Spark uses lazy evaluation to build an execution plan without immediately processing the data. When an action is called, Spark optimizes the plan and executes it across the cluster.

---

## 13. DAG Execution

DAG stands for Directed Acyclic Graph.

A DAG represents a sequence of dependent operations without cycles.

Spark uses DAG-based execution planning to organize transformations and identify execution stages.

### Example

```java
Dataset<Row> result = df
        .filter(col("cpu_usage").gt(80))
        .groupBy("region")
        .count();

result.show();
```

Conceptual DAG:

```text
          Source Data
               |
               v
             Filter
               |
               v
       Partial Aggregation
               |
               v
             Shuffle
               |
               v
       Final Aggregation
               |
               v
             Result
```

### 13.1 How DAG execution works

1. Application defines transformations.
2. Spark records dependencies between operations.
3. An action triggers execution.
4. Spark optimizes the logical plan.
5. Spark creates a physical execution plan.
6. The DAG scheduler divides work into stages.
7. The task scheduler sends tasks to executors.
8. Executors process data partitions.
9. Results are returned or written to storage.

### 13.2 DAG Scheduler vs Task Scheduler

| DAG Scheduler | Task Scheduler |
|---|---|
| Divides jobs into stages | Schedules individual tasks |
| Understands dependencies | Assigns tasks to executors |
| Identifies shuffle boundaries | Manages task execution |
| Coordinates stage execution | Handles task-level scheduling and retries |

### 13.3 Why DAG execution matters

- Optimizes computation.
- Identifies parallel work.
- Organizes shuffle dependencies.
- Supports fault recovery through lineage.
- Enables distributed execution.

---

## 14. Narrow vs Wide Transformations

This is one of the most important Spark interview topics.

Transformations are categorized according to how input and output partitions depend on each other.

### 14.1 Narrow transformation

A narrow transformation means each output partition depends on a limited number of input partitions, typically one.

It does not require a data shuffle across partitions.

Examples:

- map()
- filter()
- flatMap()
- select() in suitable plans

Conceptual example:

```text
Input Partitions        Output Partitions

Partition 1 ----------> Partition 1
Partition 2 ----------> Partition 2
Partition 3 ----------> Partition 3
```

Advantages:

- Less network communication.
- Lower execution overhead.
- Can be pipelined within a stage.
- Usually more efficient than wide transformations.

### 14.2 Wide transformation

A wide transformation means an output partition may depend on data from multiple input partitions.

It generally requires a shuffle.

Examples:

- groupByKey()
- reduceByKey() when aggregation requires redistribution
- distinct()
- repartition()
- Many joins
- DataFrame groupBy()

Conceptual example:

```text
Input Partitions

P1       P2       P3
 |        |        |
 +--------+--------+
          |
          v
        SHUFFLE
          |
     +----+----+
     |         |
     v         v
    P1        P2
          |
          v
     Output Partitions
```

### 14.3 Comparison

| Feature | Narrow Transformation | Wide Transformation |
|---|---|---|
| Data dependency | Limited input partition dependencies | Multiple input partition dependencies |
| Shuffle | Usually no | Usually yes |
| Network transfer | Usually low | Often significant |
| Stage boundary | Usually no | Usually yes |
| Performance | Generally cheaper | Generally more expensive |
| Example | filter(), map() | groupBy(), repartition() |

### 14.4 Important clarification

Not every operation with a familiar name has identical execution behavior in every context.

For example, joins can sometimes avoid a shuffle through broadcast joins or compatible partitioning.

Always inspect the physical plan rather than assuming every join creates a shuffle.

---

## 15. Shuffle Operations

Shuffle is the process of redistributing data across partitions, often across executor nodes.

Spark performs shuffle when records need to be reorganized by key or partitioning requirements.

### Example

Suppose three partitions contain network metrics:

```text
Partition 1:
Bengaluru, 70
Hyderabad, 80

Partition 2:
Bengaluru, 90
Chennai, 60

Partition 3:
Hyderabad, 85
Chennai, 75
```

Requirement: Calculate average CPU usage by region.

Spark needs to bring records belonging to the same region together.

```text
           Input Partitions
          +--------+--------+
          |        |        |
          v        v        v
         P1       P2       P3
          |        |        |
          +--------+--------+
                   |
                   v
                 SHUFFLE
                   |
           +-------+-------+
           |               |
           v               v
      Region Partition  Region Partition
        Bengaluru         Hyderabad
           |                  |
           v                  v
      Aggregation        Aggregation
           |                  |
           +--------+---------+
                    |
                    v
                 Results
```

### 15.1 Why shuffle is expensive

Shuffle can involve:

- Serialization.
- Network transfer.
- Disk writes.
- Disk reads.
- Memory allocation.
- Sorting or merging.
- Coordination between tasks.

It may increase execution time and resource consumption.

### 15.2 Common shuffle operations

| Operation | Shuffle behavior |
|---|---|
| groupBy() | Commonly requires shuffle |
| reduceByKey() | Requires redistribution by key |
| distinct() | Commonly requires shuffle |
| repartition() | Causes shuffle |
| coalesce() | Can reduce partitions without a full shuffle when shuffle is disabled |
| join() | Depends on join strategy and partitioning |

### 15.3 repartition()

Repartition increases or decreases partition count through a full shuffle.

```java
Dataset<Row> repartitioned =
        df.repartition(10);
```

You can also repartition by a key:

```java
Dataset<Row> repartitioned =
        df.repartition(10, col("region"));
```

### 15.4 coalesce()

Coalesce is commonly used to reduce the number of partitions without a full shuffle.

```java
Dataset<Row> reduced =
        df.coalesce(4);
```

This can produce uneven partitions because it avoids redistributing all records.

### 15.5 repartition vs coalesce

| Feature | repartition() | coalesce() |
|---|---|---|
| Main purpose | Redistribute data | Reduce partitions efficiently |
| Shuffle | Full shuffle | Usually avoids full shuffle by default |
| Increase partitions | Yes | Not normally used for this |
| Decrease partitions | Yes | Yes |
| Data distribution | Can rebalance | May remain uneven |
| Cost | Usually higher | Usually lower |

### 15.6 Shuffle optimization techniques

- Avoid unnecessary groupBy operations.
- Use reduceByKey rather than groupByKey for aggregation when appropriate.
- Filter records before shuffling.
- Select only required columns.
- Use broadcast joins for suitable small datasets.
- Choose appropriate partition counts.
- Avoid excessive repartitioning.
- Monitor skewed partitions.
- Tune shuffle partition settings based on workload.
- Use Adaptive Query Execution where appropriate.

### 15.7 Data skew

Data skew happens when some partitions contain significantly more data than others.

Example:

```text
Partition 1: 1 GB
Partition 2: 1 GB
Partition 3: 1 GB
Partition 4: 20 GB
```

One task may take much longer than the others.

This creates a straggler problem.

Possible solutions:

- Use better partition keys.
- Apply salting for skewed keys.
- Enable Adaptive Query Execution.
- Broadcast small dimension tables.
- Split heavy keys into multiple groups.
- Rebalance data.

---

## 16. Complete Java Example: Telecom Network Analytics

This example combines DataFrame creation, transformations, aggregation, actions, and output.

### Input CSV

```csv
device_id,region,cpu_usage,memory_usage
R101,Bengaluru,75,60
R102,Hyderabad,95,80
R103,Bengaluru,90,70
R104,Chennai,65,55
R105,Hyderabad,85,75
```

### Spark application

```java
import static org.apache.spark.sql.functions.*;

import org.apache.spark.sql.Dataset;
import org.apache.spark.sql.Row;
import org.apache.spark.sql.SparkSession;

public class NetworkAnalytics {

    public static void main(String[] args) {

        SparkSession spark =
                SparkSession.builder()
                        .appName("NetworkAnalytics")
                        .master("local[*]")
                        .getOrCreate();

        Dataset<Row> metrics =
                spark.read()
                        .option("header", "true")
                        .option("inferSchema", "true")
                        .csv("network_metrics.csv");

        // Filter critical devices
        Dataset<Row> criticalDevices =
                metrics.filter(
                        col("cpu_usage").gt(80)
                );

        // Aggregate by region
        Dataset<Row> regionSummary =
                criticalDevices
                        .groupBy("region")
                        .agg(
                                avg("cpu_usage")
                                        .alias("average_cpu"),
                                count("*")
                                        .alias("device_count")
                        );

        // Trigger execution
        regionSummary.show();

        // Inspect execution plan
        regionSummary.explain(true);

        spark.stop();
    }
}
```

### Expected result

| region | average_cpu | device_count |
|---|---:|---:|
| Hyderabad | 90.0 | 2 |
| Bengaluru | 90.0 | 1 |

The ordering of output rows is not guaranteed without an explicit `orderBy()`.

### Execution concepts involved

| Code | Spark concept |
|---|---|
| spark.read() | Data ingestion |
| filter() | Transformation |
| groupBy() | Wide transformation in a typical plan |
| agg() | Aggregation |
| show() | Action |
| explain(true) | Execution plan inspection |
| spark.stop() | Application shutdown |

---

## 17. Spark Performance and Production Best Practices

### 17.1 Avoid collect() on large datasets

Bad:

```java
List<Row> rows = df.collectAsList();
```

This moves all rows to driver memory.

Better:

```java
df.show(20);
```

Or write distributed output:

```java
df.write()
  .mode("overwrite")
  .parquet("s3a://company-bucket/output/");
```

### 17.2 Filter early

Bad:

```java
Dataset<Row> result = df
        .groupBy("region")
        .count()
        .filter(col("count").gt(100));
```

When the business logic allows, filter source records early to reduce data processed downstream.

### 17.3 Select only required columns

```java
Dataset<Row> selected =
        df.select(
                "device_id",
                "region",
                "cpu_usage"
        );
```

This can reduce data scanning and memory usage.

### 17.4 Use appropriate caching

Cache datasets reused across multiple actions.

```java
Dataset<Row> cached = df.cache();

cached.count();

cached.groupBy("region").count().show();
```

Caching is useful when recomputation would be expensive and the data fits available storage resources.

Avoid caching datasets used only once.

### 17.5 Monitor partitions

Too few partitions may limit parallelism.

Too many small partitions may create scheduling overhead.

Choose partition counts based on:

- Data size.
- Available executor cores.
- Task duration.
- Shuffle volume.
- Cluster capacity.

### 17.6 Monitor execution

Useful tools:

- Spark Web UI.
- Spark History Server.
- Executor logs.
- Event logs.
- Query execution plans.
- Metrics and monitoring dashboards.

Important metrics:

- Job duration.
- Stage duration.
- Task duration.
- Shuffle read/write.
- Executor memory.
- Garbage collection time.
- Failed tasks.
- Input/output records.
- Skewed task duration.

---

## 18. Important Spark Configuration

| Configuration | Purpose |
|---|---|
| spark.executor.instances | Number of executor instances |
| spark.executor.cores | CPU cores per executor |
| spark.executor.memory | Executor heap memory |
| spark.driver.memory | Driver heap memory |
| spark.driver.maxResultSize | Limit for results returned to driver |
| spark.sql.shuffle.partitions | Default shuffle partition count for Spark SQL |
| spark.default.parallelism | Default parallelism for some RDD operations |
| spark.sql.adaptive.enabled | Enables Adaptive Query Execution |
| spark.serializer | Serializer configuration |

Example:

```properties
spark.executor.instances=4
spark.executor.cores=2
spark.executor.memory=4g
spark.driver.memory=2g

spark.sql.shuffle.partitions=200
spark.sql.adaptive.enabled=true
```

These are illustrative values, not universal production recommendations.

Tune them according to data size, cluster resources, workload, and Spark version.

---

## 19. Interview Questions and Answers

### Q1. What is Apache Spark?

Apache Spark is a distributed data-processing engine used for large-scale batch processing, streaming, SQL analytics, and machine learning.

### Q2. Explain Spark architecture.

Spark has a driver that coordinates execution, executors that run tasks, and a cluster manager that allocates resources across worker nodes.

### Q3. What is the Driver?

The Driver is the central process that builds execution plans, creates jobs and stages, schedules tasks, and monitors application execution.

### Q4. What is an Executor?

An Executor is a process that runs tasks and stores cached data for a Spark application.

### Q5. What is a Cluster Manager?

A Cluster Manager allocates resources such as CPU and memory to Spark applications. Examples include Standalone, YARN, and Kubernetes.

### Q6. What is the difference between Driver and Executor?

The Driver coordinates application execution, while Executors perform distributed data processing.

### Q7. What is a Spark Job?

A Job is created when an action triggers execution of a Spark computation.

### Q8. What is a Stage?

A Stage is a group of tasks that can execute without crossing a shuffle dependency boundary.

### Q9. What is a Task?

A Task is the smallest execution unit in Spark and generally processes one partition within a stage.

### Q10. What is RDD?

RDD is an immutable, distributed, partitioned collection of records that supports parallel processing and lineage-based recovery.

### Q11. What is a DataFrame?

A DataFrame is a distributed collection of structured data organized into named columns.

### Q12. What is a Dataset?

A Dataset is a strongly typed distributed collection abstraction that supports structured processing and compile-time type safety in Java and Scala.

### Q13. What is the difference between RDD and DataFrame?

RDD provides low-level control over distributed collections. DataFrame provides a structured API and allows Spark SQL to optimize execution.

### Q14. What is the difference between DataFrame and Dataset?

DataFrame is an untyped structured representation, while Dataset provides a typed API. In Spark, DataFrame is equivalent to Dataset of Row.

### Q15. What are transformations?

Transformations create new datasets from existing datasets. Examples include map, filter, select, and groupBy.

### Q16. What are actions?

Actions trigger execution and return results or write data. Examples include count, collect, show, and write.

### Q17. What is lazy evaluation?

Lazy evaluation means Spark records transformations without immediately executing them. Execution starts when an action is called.

### Q18. Why does Spark use lazy evaluation?

It allows Spark to optimize the execution plan, combine operations, eliminate unnecessary work, and execute the computation efficiently.

### Q19. What is DAG in Spark?

DAG stands for Directed Acyclic Graph. It represents dependencies between operations and helps Spark organize distributed execution.

### Q20. What is the difference between DAG Scheduler and Task Scheduler?

The DAG Scheduler divides jobs into stages based on dependencies. The Task Scheduler schedules individual tasks on available executors.

### Q21. What is a narrow transformation?

A narrow transformation is one where an output partition depends on a limited number of input partitions, generally without a shuffle.

### Q22. What is a wide transformation?

A wide transformation is one where output partitions depend on multiple input partitions and data redistribution is generally required.

### Q23. What is shuffle?

Shuffle redistributes records across partitions, often across machines, so operations such as aggregation and joins can be performed correctly.

### Q24. Why is shuffle expensive?

Shuffle can require serialization, network transfer, disk I/O, memory allocation, and coordination between executors.

### Q25. What is the difference between repartition and coalesce?

Repartition redistributes data using a full shuffle and can increase or decrease partition count. Coalesce generally reduces partitions without a full shuffle by default.

### Q26. What is data skew?

Data skew occurs when some partitions contain significantly more data than others, causing uneven task execution times.

### Q27. How do you optimize Spark jobs?

I reduce unnecessary shuffles, filter data early, select only required columns, use appropriate partitioning, broadcast small tables when suitable, avoid unnecessary caching, and inspect Spark execution plans.

### Q28. What happens when an executor fails?

Spark can reschedule failed tasks and recompute lost partitions using lineage or recompute cached data from its source. Recovery depends on the operation, available source data, and application configuration.

### Q29. What happens when the driver fails?

The Spark application generally fails because the driver coordinates the application. Recovery may require restarting the application, depending on deployment and orchestration configuration.

### Q30. What is Catalyst Optimizer?

Catalyst is Spark SQL's query optimization framework. It optimizes logical plans and helps select efficient physical execution plans.

### Q31. What is Spark Adaptive Query Execution?

Adaptive Query Execution (AQE) optimizes query execution using runtime statistics. It can adjust shuffle partitions, optimize certain joins, and handle some skewed joins.

### Q32. How is Spark different from Hadoop MapReduce?

Spark is a general distributed processing engine with in-memory computation capabilities and support for multiple workloads. Hadoop MapReduce is a disk-oriented distributed batch-processing model.

---

## 20. Quick Revision Cheat Sheet

| Topic | Remember |
|---|---|
| Apache Spark | Distributed data-processing engine |
| Driver | Coordinates application |
| Executor | Executes tasks |
| Cluster Manager | Allocates resources |
| Worker Node | Provides computing resources |
| Job | Triggered by an action |
| Stage | Group of tasks separated by shuffle dependencies |
| Task | Processes a partition |
| RDD | Immutable distributed collection |
| DataFrame | Structured distributed data |
| Dataset | Typed distributed collection |
| Transformation | Creates a new dataset |
| Action | Triggers execution |
| Lazy evaluation | Defers computation until needed |
| DAG | Dependency graph of operations |
| DAG Scheduler | Divides jobs into stages |
| Task Scheduler | Schedules tasks |
| Narrow transformation | No shuffle in typical execution |
| Wide transformation | Requires redistribution in typical execution |
| Shuffle | Redistributes data across partitions |
| repartition() | Full shuffle to redistribute |
| coalesce() | Usually reduces partitions without full shuffle |
| Catalyst | SQL query optimizer |
| AQE | Runtime query optimization |
| collect() | Transfers results to driver |
| cache() | Reuses computed data |

### Execution hierarchy

```text
Application
    |
    v
   Job
    |
    v
  Stages
    |
    v
  Tasks
    |
    v
 Partitions
    |
    v
 Executors
```

### Transformation vs Action

| Transformation | Action |
|---|---|
| map() | count() |
| filter() | collect() |
| flatMap() | first() |
| select() | show() |
| groupBy() | write() |
| join() | take() |

### Narrow vs Wide

| Narrow | Wide |
|---|---|
| map | groupBy |
| filter | distinct |
| flatMap | repartition |
| No typical shuffle | Typical shuffle |
| Lower overhead | Higher overhead |

---

## 21. SDE-2 Interview Preparation Checklist

- [ ] Explain Apache Spark architecture.
- [ ] Explain Driver, Executor, Worker, and Cluster Manager.
- [ ] Understand Spark deployment modes.
- [ ] Explain Job, Stage, and Task.
- [ ] Explain RDD and lineage.
- [ ] Understand DataFrame and Dataset.
- [ ] Compare RDD vs DataFrame vs Dataset.
- [ ] Explain transformations and actions.
- [ ] Understand lazy evaluation.
- [ ] Explain Catalyst Optimizer.
- [ ] Explain DAG execution.
- [ ] Compare DAG Scheduler and Task Scheduler.
- [ ] Explain narrow and wide transformations.
- [ ] Explain shuffle operations.
- [ ] Understand repartition vs coalesce.
- [ ] Understand partitioning and data skew.
- [ ] Explain Spark fault recovery.
- [ ] Understand caching and persistence.
- [ ] Know why collect() can cause driver memory issues.
- [ ] Read and understand Spark execution plans.
- [ ] Understand Spark Web UI and History Server.
- [ ] Explain AQE.
- [ ] Optimize a large groupBy or join operation.
- [ ] Design a distributed telecom network analytics pipeline.

**SDE-2 expectation:** You should be able to explain how a Spark application moves from transformations to an optimized execution plan, how the driver divides work into jobs and stages, how executors process partitions, and why shuffle, data skew, and poor partitioning can create production performance problems.

# 13.3 Spark Performance Engineering

## 1. Introduction to Spark Performance

Spark Performance Engineering focuses on optimizing distributed data-processing workloads to achieve:

- Lower execution time.
- Better CPU and memory utilization.
- Reduced network communication.
- Efficient disk I/O.
- Balanced workload distribution.
- Fewer failed or delayed tasks.
- Lower infrastructure costs.

Spark performance depends on multiple factors:

1. Data partitioning.
2. Executor resources.
3. Memory management.
4. Shuffle operations.
5. Join strategies.
6. Data skew.
7. Query optimization.
8. Garbage collection.
9. Execution-plan analysis.

### Real-world example: Telecom network analytics

Suppose a telecom company processes 5 TB of network metrics daily.

It needs to calculate:

- Average CPU usage per region.
- Network failure rates.
- Device availability.
- Compliance violations.
- Historical performance trends.

A poorly optimized Spark job might take 3 hours because of excessive shuffling, skewed partitions, and inefficient joins.

After optimization, the same workload might finish much faster through:

- Appropriate partition sizing.
- Broadcast joins for small reference tables.
- Early filtering.
- Reduced shuffle operations.
- AQE.
- Executor memory tuning.

```text
              Network Metrics
                     |
                     v
                 AWS S3
                     |
                     v
                Spark Driver
                     |
              Query Optimization
                     |
              +------+------+
              |             |
              v             v
         Partitioning    Join Strategy
              |             |
              +------+------+
                     |
                     v
              Distributed Tasks
                     |
              +------+------+ 
              |      |      |
              v      v      v
           Executor Executor Executor
              |      |      |
              +------+------+ 
                     |
                     v
              Optimized Results
                     |
                     v
              S3 / Warehouse
```

---

## 2. Partitioning

Partitioning divides a large dataset into smaller logical chunks so Spark can process them in parallel.

A partition is the basic unit of parallelism for Spark tasks.

### 2.1 Why partitioning matters

Suppose a dataset contains 1 billion records.

Processing everything sequentially on one machine would be inefficient.

Spark divides the data into partitions:

```text
             Dataset
          1 Billion Rows
                 |
          +------+------+ 
          |      |      |
          v      v      v
        P1      P2      P3
          |      |      |
          v      v      v
       Executor Executor Executor
          1      2      3
```

Each partition can be processed independently when dependencies permit.

### 2.2 Benefits

- Parallel execution.
- Better resource utilization.
- Distributed processing.
- Improved scalability.
- Reduced processing bottlenecks.

### 2.3 Partition count

Consider:

- Dataset size: 100 GB.
- Partition count: 100.
- Average partition size: approximately 1 GB.

This may be too large for an efficient task, depending on memory, processing complexity, and workload.

If the dataset is divided into 1,000 partitions:

- Average partition size: approximately 100 MB.

The additional tasks may improve parallelism, but excessive task counts also introduce scheduling and execution overhead.

There is no universal ideal partition size. It depends on the workload and available resources.

### 2.4 Types of partitioning

**A. Input partitioning**

Partitions are created when Spark reads source data.

Example:

```java
Dataset<Row> df = spark.read()
        .parquet("s3a://company-bucket/network-metrics/");
```

The number of input partitions depends on file layout, file sizes, splitability, and Spark's file-source settings.

**B. Hash partitioning**

Records are distributed based on a hash of a column.

```java
Dataset<Row> result =
        df.repartition(10, col("region"));
```

Records with the same region are generally assigned to the same hash partitioning bucket.

**C. Range partitioning**

Records are distributed according to ranges of values.

```java
Dataset<Row> result =
        df.repartitionByRange(
                10,
                col("timestamp")
        );
```

This can be useful for range-oriented workloads and sorting.

**D. File partitioning**

When Spark writes data partitioned by columns, it creates a directory structure.

```java
df.write()
  .partitionBy("region")
  .parquet("s3a://company-bucket/output/");
```

Example:

```text
output/
  region=Bengaluru/
  region=Hyderabad/
  region=Chennai/
```

This is storage-level partitioning, which is different from the number of in-memory execution partitions.

### 2.5 Partition pruning

Partition pruning means Spark skips irrelevant storage partitions when a query filters on partition columns.

Example:

```java
Dataset<Row> df = spark.read()
        .parquet("s3a://company-bucket/output/");

Dataset<Row> result = df.filter(
        col("region").equalTo("Bengaluru")
);
```

If the data is physically partitioned by region, Spark may read only the Bengaluru partition.

**Benefit:** Less data scanning and lower I/O.

### Important distinction

| Concept | Meaning |
|---|---|
| Execution partition | Unit of distributed processing |
| Storage partition | Physical organization of data by column values |
| RDD partition | Unit of RDD processing |
| DataFrame partition | Unit of distributed DataFrame execution |

---

## 3. Repartition vs Coalesce

These operations change the number or distribution of execution partitions.

### 3.1 repartition()

`repartition()` redistributes data across partitions using a shuffle.

It can increase or decrease the partition count.

Example:

```java
Dataset<Row> repartitioned =
        df.repartition(20);
```

Repartition by a column:

```java
Dataset<Row> repartitioned =
        df.repartition(
                20,
                col("region")
        );
```

### Execution

```text
Before:

P1       P2       P3
 |        |        |
 +--------+--------+
          |
        SHUFFLE
          |
    +-----+-----+
    |     |     |
    v     v     v
   P1    P2    P3 ... P20
```

### Advantages

- Redistributes records.
- Can improve parallelism.
- Can rebalance uneven partitions.
- Supports hash or range distribution.

### Disadvantages

- Network communication.
- Disk I/O.
- Serialization overhead.
- Additional execution time.

### 3.2 coalesce()

`coalesce()` is commonly used to reduce the number of partitions without a full shuffle by default.

Example:

```java
Dataset<Row> reduced =
        df.coalesce(5);
```

### Execution

```text
Before:

P1     P2     P3     P4     P5     P6
 \     /       \     /       \     /
  \   /         \   /         \   /
   P1             P2            P3
```

Coalesce can combine existing partitions, but the resulting partition sizes may be uneven.

### 3.3 Comparison

| Feature | repartition() | coalesce() |
|---|---|---|
| Main purpose | Redistribute data | Reduce partitions efficiently |
| Shuffle | Full shuffle | Usually no full shuffle |
| Increase partitions | Yes | Not normally used for this |
| Decrease partitions | Yes | Yes |
| Balancing | Can redistribute data | May retain uneven distribution |
| Performance cost | Usually higher | Usually lower |
| Typical use | Improve distribution | Reduce small output files |

### 3.4 Practical example

Suppose a Spark job creates 1,000 small output partitions, and you want fewer output files.

```java
df.coalesce(20)
  .write()
  .mode("overwrite")
  .parquet("s3a://company-bucket/final-output/");
```

If the current partitions are heavily skewed or need rebalancing, repartition may be more appropriate:

```java
df.repartition(20)
  .write()
  .mode("overwrite")
  .parquet("s3a://company-bucket/final-output/");
```

**Interview answer:**

Repartition performs a full shuffle to redistribute data and can increase or decrease partitions. Coalesce generally reduces partitions without a full shuffle, making it cheaper, but it may produce uneven partitions.

---

## 4. Caching

Caching stores a computed dataset so that it can be reused without recomputing its entire transformation lineage.

It is useful when the same dataset is accessed multiple times.

### 4.1 Example

Suppose we repeatedly analyze network metrics.

```java
Dataset<Row> metrics = spark.read()
        .parquet("s3a://company-bucket/metrics/");

Dataset<Row> criticalMetrics =
        metrics.filter(
                col("cpu_usage").gt(80)
        );

criticalMetrics.cache();

// First action computes and materializes cached data.
criticalMetrics.count();

// Subsequent action can reuse cached data.
criticalMetrics.groupBy("region")
        .count()
        .show();
```

Without caching, Spark may recompute the filtering operation for each separate action.

With caching, Spark can reuse the materialized partitions.

### 4.2 How caching works

```text
              Source Data
                   |
                   v
                 Filter
                   |
                   v
                 CACHE
                   |
            +------+------+
            |             |
            v             v
          Action 1      Action 2
            |             |
            +------+------+
                   |
             Reuse Cached Data
```

### 4.3 Cache lifecycle

```java
Dataset<Row> df = spark.read()
        .parquet("input-path");

df.cache();

df.count();

// Release cached blocks.
df.unpersist();
```

### 4.4 Benefits

- Avoids repeated computation.
- Improves iterative workloads.
- Useful for reused intermediate datasets.
- Reduces repeated source reads and transformations.

### 4.5 When not to cache

Avoid caching when:

- A dataset is used only once.
- The dataset is too large for available storage resources.
- Cached data causes memory pressure.
- Recomputing the data is cheaper than storing it.
- Many datasets compete for limited executor memory.

### 4.6 Important interview point

Calling `cache()` does not immediately execute the computation.

The dataset is generally materialized when an action accesses it.

---

## 5. Persistence

Persistence is the mechanism for storing computed Spark datasets using a selected storage level.

Caching is a convenience API that uses a default persistence level.

### 5.1 Cache vs Persist

```java
df.cache();
```

Equivalent in the common DataFrame/Dataset case to using the default memory-and-disk persistence level.

Explicit persistence:

```java
import org.apache.spark.storage.StorageLevel;

df.persist(
        StorageLevel.MEMORY_AND_DISK()
);
```

### 5.2 Common storage levels

| Storage Level | Description |
|---|---|
| MEMORY_ONLY | Store deserialized partitions in memory; missing blocks may be recomputed |
| MEMORY_AND_DISK | Store in memory and spill partitions to disk when necessary |
| DISK_ONLY | Store partitions on disk |
| MEMORY_ONLY_SER | Store serialized partitions in memory |
| MEMORY_AND_DISK_SER | Store serialized partitions in memory and disk |

Exact availability and behavior depend on the Spark API and version.

### 5.3 Choosing a storage level

| Scenario | Possible choice |
|---|---|
| Dataset fits comfortably in memory | MEMORY_ONLY |
| Dataset may exceed available memory | MEMORY_AND_DISK |
| Memory is highly constrained | DISK_ONLY |
| Reducing memory footprint is important | Serialized storage level |

### 5.4 RDD example

```java
JavaRDD<String> logs =
        sc.textFile("network-logs.txt");

JavaRDD<String> errors =
        logs.filter(
                line -> line.contains("ERROR")
        );

errors.persist(
        StorageLevel.MEMORY_AND_DISK()
);

long count = errors.count();

errors.take(10);

errors.unpersist();
```

### 5.5 Cache vs Persistence

| Cache | Persist |
|---|---|
| Convenience method | Explicit storage-level selection |
| Uses default storage level | Supports configurable storage level |
| Simple syntax | More control |
| Suitable for common reuse cases | Suitable for memory/storage tuning |

**Interview answer:**

Caching is a simple way to reuse computed data. Persistence provides more control over where and how Spark stores that data, such as memory only, memory and disk, or disk only.

---

## 6. Broadcast Joins

A broadcast join is an optimization where Spark sends a small dataset to executors so that it can be joined locally with partitions of a larger dataset.

It avoids shuffling the large dataset merely to perform the join.

### 6.1 Example scenario

A telecom company has:

**Large dataset:** 500 million network metric records.

**Small dataset:** 5,000 device reference records.

Both contain `device_id`.

Instead of shuffling both datasets, Spark can broadcast the small device table.

### Architecture

```text
          Large Metrics Dataset
             500 Million Rows
                    |
           +--------+--------+
           |        |        |
           v        v        v
       Executor  Executor  Executor
           1        2        3
           |        |        |
           +--------+--------+
                    |
                    |
          Small Device Dataset
                5,000 Rows
                    |
                    v
                BROADCAST
                    |
           +--------+--------+
           |        |        |
           v        v        v
       Executor  Executor  Executor
           1        2        3
           |        |        |
           v        v        v
         Local    Local    Local
          Join     Join     Join
```

### 6.2 Java example

```java
import static org.apache.spark.sql.functions.broadcast;

Dataset<Row> metrics =
        spark.read().parquet("metrics-path");

Dataset<Row> devices =
        spark.read().parquet("devices-path");

Dataset<Row> result =
        metrics.join(
                broadcast(devices),
                "device_id"
        );
```

### 6.3 Benefits

- Avoids a shuffle of the large side in a suitable broadcast hash join.
- Reduces network transfer.
- Can significantly improve join performance.
- Useful for fact-to-dimension joins.

### 6.4 When to use

- One dataset is relatively small.
- The small dataset fits comfortably in executor memory.
- The join strategy is supported by the query.
- Broadcasting does not create memory pressure.

### 6.5 Risks

Broadcasting a large dataset can cause:

- Executor memory pressure.
- Out-of-memory errors.
- Network overhead.
- Increased garbage collection.

Do not force broadcast without understanding dataset size and executor capacity.

### 6.6 Automatic broadcast join

Spark SQL can automatically choose a broadcast join based on statistics and configuration.

Relevant configuration:

```properties
spark.sql.autoBroadcastJoinThreshold=10MB
```

The value above is an illustrative setting. Actual defaults and behavior depend on the Spark version and configuration.

### 6.7 Join strategies

| Join Strategy | Description |
|---|---|
| Broadcast Hash Join | Broadcasts a small relation to executors |
| Sort Merge Join | Sorts and merges partitioned datasets |
| Shuffle Hash Join | Shuffles data and builds hash tables for joining |
| Broadcast Nested Loop Join | Broadcast-based nested-loop join for supported join types and conditions |

---

## 7. Shuffle Optimization

Shuffle is the redistribution of records across partitions.

It commonly occurs in:

- groupBy().
- Aggregations.
- distinct().
- repartition().
- Joins.
- Sorting.

### 7.1 Why shuffle is expensive

Shuffle can involve:

1. Serializing records.
2. Writing intermediate data.
3. Transferring data across the network.
4. Reading shuffle files.
5. Sorting or merging data.
6. Allocating memory for processing.

### 7.2 Example

```java
Dataset<Row> result =
        df.groupBy("region")
          .count();
```

Records belonging to the same region must be brought together to calculate the final count.

```text
Input Partitions
 P1      P2      P3
 |       |       |
 +-------+-------+
         |
         v
       SHUFFLE
         |
   +-----+-----+
   |           |
   v           v
 Region A   Region B
   |           |
   v           v
Aggregate   Aggregate
   |           |
   +-----+-----+
         |
         v
       Result
```

### 7.3 Optimization techniques

**1. Filter early**

```java
Dataset<Row> filtered =
        df.filter(
                col("cpu_usage").gt(80)
        );
```

Reducing input records before a shuffle lowers the amount of data redistributed.

**2. Select only required columns**

```java
Dataset<Row> selected =
        df.select(
                "device_id",
                "region",
                "cpu_usage"
        );
```

**3. Use broadcast joins**

Avoid unnecessary shuffling when one side is sufficiently small.

**4. Choose appropriate partition counts**

```java
Dataset<Row> repartitioned =
        df.repartition(
                100,
                col("region")
        );
```

Do not blindly increase partition counts. Too many partitions create overhead.

**5. Avoid unnecessary repartitioning**

Each repartition may trigger a full shuffle.

**6. Enable AQE**

AQE can optimize certain shuffle-related decisions using runtime statistics.

**7. Reduce data before joining**

Filter and project both datasets before joining whenever business logic allows.

### 7.4 Shuffle partition configuration

```properties
spark.sql.shuffle.partitions=200
```

This controls the default number of shuffle partitions for many Spark SQL operations.

The appropriate value depends on input size, data distribution, cluster capacity, and AQE behavior.

---

## 8. Data Skew

Data skew occurs when data is distributed unevenly across partitions.

Some partitions contain significantly more records than others.

### 8.1 Example

Suppose a telecom company processes network metrics by region.

```text
Partition 1: 1 GB
Partition 2: 1 GB
Partition 3: 1 GB
Partition 4: 25 GB
```

The fourth partition takes much longer to process.

Even if other executors finish quickly, the overall stage must wait for the slow task.

### 8.2 What causes skew?

- Highly popular keys.
- Uneven key distribution.
- Null or default values concentrated in one key.
- Poor partitioning strategy.
- Large customers or regions dominating data volume.
- Uneven join-key frequency.

### 8.3 How to identify skew

In Spark UI, look for:

- A few tasks taking much longer than others.
- Large differences in shuffle read size.
- Uneven input records.
- One executor running much longer.
- Large spill-to-disk values.
- Long-running tasks while others are completed.

### 8.4 Optimization techniques

**A. Better partition keys**

Choose keys with reasonably distributed values.

**B. Salting**

Salting distributes records belonging to a heavily skewed key across multiple temporary keys.

Example:

Original key:

```text
Bengaluru -> 10 million records
```

After salting:

```text
Bengaluru_1 -> 2 million
Bengaluru_2 -> 2 million
Bengaluru_3 -> 2 million
Bengaluru_4 -> 2 million
Bengaluru_5 -> 2 million
```

After partial aggregation, remove the salt and combine results.

**C. Broadcast joins**

If one side is small enough, broadcasting can avoid the shuffle associated with a conventional join.

**D. Adaptive Query Execution**

AQE can detect and optimize certain skewed shuffle partitions for supported operations.

**E. Split heavy keys**

Process exceptionally large keys separately and merge the results.

### 8.5 Salting example

Suppose a large dataset is joined with another dataset using a heavily skewed key.

Conceptual approach:

```text
Original:
Large Dataset + Small Dataset
          |
          v
     Join by Key
          |
      Data Skew
```

Apply salt:

```text
Large Dataset:
Key_A_1
Key_A_2
Key_A_3
Key_A_4

Small Dataset:
Replicate Key_A across salts

          |
          v
     Join by Key + Salt
          |
          v
     More Balanced Tasks
```

For aggregations, perform partial aggregation using the salted key and then aggregate again using the original key.

**Important:** Salting adds complexity and may increase data volume. Use it only after confirming skew.

---

## 9. Adaptive Query Execution (AQE)

Adaptive Query Execution is a Spark SQL optimization capability that uses runtime statistics to improve query execution plans.

Traditional optimization relies heavily on information available before query execution.

AQE can revise certain execution decisions after observing actual data statistics.

### 9.1 Enable AQE

```properties
spark.sql.adaptive.enabled=true
```

### 9.2 Main AQE capabilities

**1. Coalescing shuffle partitions**

Spark can combine small shuffle partitions into fewer, larger partitions.

This reduces scheduling overhead and excessive small tasks.

**2. Skew join optimization**

Spark can identify certain skewed shuffle partitions and split them into smaller pieces for more balanced processing.

**3. Adaptive join selection**

Spark can change certain join strategies based on runtime statistics.

For example, it may convert a sort-merge join into a broadcast hash join when runtime information shows that one side is sufficiently small.

### 9.3 AQE execution flow

```text
          Initial Query
                |
                v
        Initial Execution Plan
                |
                v
          Execute Shuffle
                |
                v
       Collect Runtime Statistics
                |
                v
        Re-optimize Query Plan
                |
       +--------+--------+
       |        |        |
       v        v        v
    Coalesce  Skew     Join
    Partitions Handling Selection
       |        |        |
       +--------+--------+
                |
                v
          Final Execution
```

### 9.4 Important configuration

```properties
spark.sql.adaptive.enabled=true

spark.sql.adaptive.coalescePartitions.enabled=true

spark.sql.adaptive.skewJoin.enabled=true
```

Additional settings control skew thresholds, advisory partition sizes, and other adaptive behavior.

### 9.5 AQE advantages

- Better partition sizing.
- Improved join selection.
- Reduced effects of skew.
- More efficient runtime execution.
- Less manual tuning in suitable workloads.

### 9.6 AQE limitations

- Does not eliminate all skew.
- Cannot compensate for every poor data model.
- May not help every workload.
- Still requires appropriate source partitioning and resource sizing.
- Behavior depends on query shape and supported execution strategies.

---

## 10. Catalyst Optimizer

Catalyst is Spark SQL's query optimization framework.

It converts structured queries into optimized execution plans.

It is used by DataFrame, Dataset, and Spark SQL operations.

### 10.1 Why Catalyst is needed

Consider:

```java
Dataset<Row> result = df
        .filter(col("region").equalTo("Bengaluru"))
        .select("device_id", "cpu_usage");
```

Instead of blindly executing every operation, Spark analyzes and optimizes the query.

### 10.2 Catalyst optimization pipeline

```text
       DataFrame / SQL Query
                |
                v
          Unresolved Plan
                |
                v
          Analysis Phase
                |
                v
        Resolved Logical Plan
                |
                v
        Logical Optimization
                |
                v
       Optimized Logical Plan
                |
                v
         Physical Planning
                |
                v
        Selected Physical Plan
                |
                v
          Code Generation
                |
                v
              Execute
```

### 10.3 Important optimization techniques

**1. Predicate Pushdown**

Pushes filters closer to the data source when supported.

Example:

```sql
SELECT *
FROM network_metrics
WHERE region = 'Bengaluru';
```

Instead of reading all records and filtering later, Spark may push the filter to the source.

**2. Projection Pruning**

Reads only the columns needed by the query.

Example:

```sql
SELECT device_id, cpu_usage
FROM network_metrics;
```

Spark may avoid reading unrelated columns.

**3. Constant Folding**

Evaluates constant expressions during optimization.

Example:

```sql
SELECT *
FROM metrics
WHERE cpu_usage > 40 + 40;
```

The constant expression can be simplified.

**4. Boolean Simplification**

Simplifies logical expressions.

**5. Join Optimization**

Chooses an appropriate physical join strategy based on available information and supported plans.

**6. Partition Pruning**

Skips irrelevant storage partitions when partition filters can be applied.

### 10.4 Logical vs Physical Plan

| Logical Plan | Physical Plan |
|---|---|
| Describes what computation is required | Describes how computation is executed |
| Contains relational operations | Contains concrete execution operators |
| Independent of low-level execution strategy | Includes scans, exchanges, joins, and aggregations |
| Optimized logically | Selected for execution |

### 10.5 Inspecting the plan

```java
result.explain(true);
```

For more detail:

```java
result.explain("extended");
```

The exact output format depends on Spark version.

Look for:

- FileScan.
- Filter.
- Project.
- Exchange.
- BroadcastHashJoin.
- SortMergeJoin.
- HashAggregate.
- WholeStageCodegen.

**Interview answer:**

Catalyst is Spark SQL's query optimizer. It analyzes DataFrame and SQL operations, optimizes logical plans using techniques such as predicate pushdown and projection pruning, and selects a physical execution plan.

---

## 11. Tungsten Execution Engine

Tungsten is Spark's project for improving execution efficiency through better memory management and CPU utilization.

It complements Catalyst by improving the execution of physical plans.

### 11.1 Main objectives

- Reduce object allocation overhead.
- Improve memory efficiency.
- Reduce garbage collection pressure.
- Improve CPU efficiency.
- Generate efficient execution code.

### 11.2 Important concepts

**1. Binary memory representation**

Spark uses compact internal representations for structured data instead of relying entirely on regular JVM objects.

**2. Whole-stage code generation**

Spark can combine compatible physical operators into generated Java code.

This reduces the overhead of interpreting each operation separately.

**3. Efficient memory management**

Spark uses execution-memory management techniques to reduce unnecessary object allocation and improve processing efficiency.

**4. Cache-friendly execution**

Compact representations and generated code can improve CPU cache utilization.

### 11.3 Conceptual comparison

Without efficient execution:

```text
Read Record
    |
    v
Create JVM Object
    |
    v
Execute Filter
    |
    v
Create Another Object
    |
    v
Execute Projection
```

With optimized execution:

```text
Read Data
   |
   v
Compact Internal Representation
   |
   v
Generated Processing Code
   |
   v
Efficient Execution
```

### 11.4 Catalyst vs Tungsten

| Catalyst | Tungsten |
|---|---|
| Query optimization framework | Execution-efficiency project |
| Optimizes logical and physical plans | Improves memory and CPU efficiency |
| Chooses execution strategies | Supports efficient execution of those strategies |
| Predicate pushdown and plan optimization | Binary processing and code generation |

**Interview answer:**

Catalyst determines an optimized execution plan, while Tungsten-related execution improvements focus on efficient memory management and CPU processing. Whole-stage code generation helps reduce operator overhead.

---

## 12. Executor Memory

Executors process partitions, execute tasks, and store cached data.

Correct executor memory configuration is important for performance and stability.

### 12.1 Executor memory components

Spark executor memory includes several logical areas:

```text
              Executor Memory
                     |
        +------------+------------+
        |                         |
        v                         v
   JVM Heap                 Off-Heap / Other
        |
        +-------------------------+
        |                         |
        v                         v
   Unified Memory           User Memory
        |
   +----+----+
   |         |
   v         v
Execution  Storage
 Memory    Memory
```

This is a conceptual view of Spark's memory model. Actual memory usage also includes JVM overhead, native memory, and other process-level allocations.

### 12.2 Execution Memory

Used for:

- Joins.
- Aggregations.
- Sorting.
- Shuffle processing.
- Other computation-intensive operations.

### 12.3 Storage Memory

Used for:

- Cached datasets.
- Persisted datasets.
- Broadcast data and other storage-related structures.

### 12.4 Unified Memory Management

Spark uses a unified memory region shared between execution and storage.

Execution can use storage space when available, and storage can use portions of the shared region depending on memory-management rules.

This allows memory to be used more flexibly.

### 12.5 Executor memory configuration

```properties
spark.executor.memory=8g
spark.executor.memoryOverhead=2g
spark.executor.cores=4
```

Illustrative configuration:

- 8 GB JVM heap.
- 2 GB additional memory overhead.
- 4 cores per executor.

The exact memory requirement depends on deployment mode, container limits, native memory, and workload.

### 12.6 Common memory problems

| Problem | Possible reason |
|---|---|
| Executor OOM | Insufficient memory or oversized task |
| Driver OOM | collect() or large driver-side operations |
| High GC time | Excessive object allocation |
| Spill to disk | Execution memory pressure |
| Executor lost | Container or process memory limit exceeded |
| Slow aggregation | Large hash tables or shuffle data |

### 12.7 Memory tuning techniques

- Use appropriate executor memory.
- Avoid collecting large datasets to the driver.
- Reduce unnecessary caching.
- Select only required columns.
- Filter data early.
- Tune partition sizes.
- Avoid oversized executor workloads.
- Use broadcast joins carefully.
- Monitor memory spill and GC.
- Consider executor overhead and native memory.

---

## 13. Garbage Collection

Spark executors run on the JVM, so Java Garbage Collection affects Spark performance.

Garbage Collection reclaims heap memory occupied by objects that are no longer reachable.

### 13.1 Why GC matters in Spark

Spark tasks may create many temporary objects during:

- Serialization.
- Deserialization.
- Aggregations.
- Joins.
- Sorting.
- Data conversion.
- User-defined functions.

Excessive object creation can cause frequent garbage collection.

### 13.2 GC impact

```text
Spark Task Execution
        |
        v
Object Allocation
        |
        v
Heap Usage Increases
        |
        v
GC Triggered
        |
        v
Garbage Collection Work
        |
        v
Task Execution Paused
        |
        v
Task Continues
```

Long garbage collection pauses can increase task duration and reduce throughput.

### 13.3 Common symptoms

- High executor GC time.
- Long task durations.
- Frequent full GC.
- High heap utilization.
- Executor failures.
- Increased processing latency.

### 13.4 GC optimization techniques

**1. Reduce unnecessary object creation**

Prefer efficient DataFrame operations over unnecessary conversions to Java objects.

**2. Use suitable partition sizes**

Very large partitions can increase per-task memory pressure.

**3. Avoid excessive caching**

Caching large datasets may increase heap pressure.

**4. Use efficient serialization**

Kryo can reduce serialization overhead for some RDD and object workloads.

Example:

```properties
spark.serializer=org.apache.spark.serializer.KryoSerializer
```

Note that Spark SQL has its own internal data representation and serialization paths. Changing this setting does not automatically optimize every DataFrame operation.

**5. Tune executor memory**

Provide enough heap and container memory for the workload.

**6. Monitor GC metrics**

Analyze GC time in the Spark UI, executor logs, and JVM monitoring tools.

### 13.5 G1 Garbage Collector

G1 GC is a common JVM garbage collector for server workloads.

Example:

```properties
spark.executor.extraJavaOptions=-XX:+UseG1GC
```

Actual GC selection should be based on the supported JVM and Spark version, deployment requirements, and measured performance.

Do not blindly add GC flags without testing.

---

## 14. Spark UI Analysis

Spark UI is one of the most important tools for debugging Spark performance.

It provides information about:

- Jobs.
- Stages.
- Tasks.
- Executors.
- Storage.
- Environment.
- SQL queries.
- Streaming queries, where applicable.

The default application UI port is commonly 4040.

The actual port may change if it is occupied or configured differently.

### 14.1 Spark UI tabs

| Tab | Purpose |
|---|---|
| Jobs | Job execution status and duration |
| Stages | Stage-level task and shuffle metrics |
| Storage | Cached RDDs and datasets |
| Environment | Spark configuration and environment |
| Executors | Executor memory, task, and GC metrics |
| SQL | SQL execution plans and operators |

### 14.2 Jobs tab

Use it to identify:

- Long-running jobs.
- Failed jobs.
- Number of stages.
- Job execution duration.

Example:

```text
Job 1: 20 seconds
Job 2: 35 seconds
Job 3: 15 minutes
```

Job 3 needs further investigation.

### 14.3 Stages tab

Analyze:

- Stage duration.
- Number of tasks.
- Shuffle read.
- Shuffle write.
- Input size.
- Output size.
- Spill to memory/disk.
- Task duration distribution.

Example:

```text
Stage 1
Total Tasks: 100

Most tasks: 10 seconds
Slowest task: 12 minutes
```

This can indicate data skew, stragglers, or resource contention.

### 14.4 Executors tab

Analyze:

- Active executors.
- Failed executors.
- Memory used.
- Disk used.
- Total tasks.
- Failed tasks.
- GC time.
- Shuffle read/write.

If GC time is high, investigate object allocation and memory pressure.

### 14.5 Storage tab

Use it to check:

- Cached datasets.
- Cached partition count.
- Memory used.
- Disk used.
- Cache utilization.

If a dataset was cached but is not reused, it may be wasting resources.

### 14.6 SQL tab

Use it to inspect:

- Query execution plans.
- Physical operators.
- Join strategies.
- Exchange operators.
- Aggregations.
- Whole-stage code generation.
- Runtime execution metrics.

### 14.7 Important performance metrics

| Metric | What it tells you |
|---|---|
| Input Size | Amount of source data read |
| Shuffle Read | Amount of shuffled data read |
| Shuffle Write | Amount of shuffled data written |
| Spill to Disk | Data spilled because memory was insufficient |
| GC Time | Time spent in garbage collection |
| Task Duration | How long individual tasks take |
| Executor Run Time | Time executors spend running tasks |
| Failed Tasks | Task failures and retry behavior |
| Peak Execution Memory | Highest execution memory usage reported |
| Records Read/Written | Processing volume |

### 14.8 Example: Production performance investigation

Problem:

A telecom analytics Spark job that normally completes in 20 minutes now takes 90 minutes.

Investigation:

1. Open the Jobs tab and identify the slow job.
2. Open the Stages tab.
3. Identify the stage with the longest duration.
4. Compare task duration distribution.
5. Check shuffle read/write.
6. Inspect spill-to-disk metrics.
7. Check executor GC time.
8. Inspect the SQL execution plan.
9. Identify skewed keys or inefficient joins.
10. Apply an optimization and compare results.

Possible findings:

- One partition contains a disproportionately large number of records.
- A large join causes excessive shuffle.
- Too many small partitions create scheduling overhead.
- Executor memory pressure causes spill and GC overhead.

Possible fixes:

- Apply salting or AQE for skew.
- Use a broadcast join for a genuinely small dimension table.
- Tune partition counts.
- Filter unnecessary records before the join.
- Adjust executor memory after reviewing actual resource usage.

---

## 15. Complete Spark Performance Optimization Example

### Business requirement

Calculate average CPU usage by region by joining network metrics with device reference information.

### Input datasets

**Network metrics:** Large dataset containing billions of records.

**Device reference:** Small dataset containing device IDs, region, and device type.

### Initial implementation

```java
Dataset<Row> metrics =
        spark.read()
                .parquet("metrics-path");

Dataset<Row> devices =
        spark.read()
                .parquet("devices-path");

Dataset<Row> result =
        metrics.join(
                devices,
                "device_id"
        )
        .groupBy("region")
        .agg(
                avg("cpu_usage")
                        .alias("average_cpu")
        );

result.show();
```

### Potential performance issues

- Reading unnecessary columns.
- Joining a large dataset without considering join strategy.
- Shuffling large amounts of data.
- Skewed device IDs.
- Excessive partitions.
- Repeated computation.

### Optimized implementation

```java
import static org.apache.spark.sql.functions.*;

Dataset<Row> metrics =
        spark.read()
                .parquet("metrics-path")
                .select(
                        "device_id",
                        "cpu_usage"
                )
                .filter(
                        col("cpu_usage").isNotNull()
                );

Dataset<Row> devices =
        spark.read()
                .parquet("devices-path")
                .select(
                        "device_id",
                        "region"
                );

Dataset<Row> result =
        metrics.join(
                broadcast(devices),
                "device_id"
        )
        .groupBy("region")
        .agg(
                avg("cpu_usage")
                        .alias("average_cpu")
        );

result.explain(true);

result.show();
```

### Additional Spark configuration

```properties
spark.sql.adaptive.enabled=true
spark.sql.adaptive.coalescePartitions.enabled=true
spark.sql.adaptive.skewJoin.enabled=true

spark.executor.memory=8g
spark.executor.cores=4

spark.sql.shuffle.partitions=200
```

These values are examples. The broadcast join is appropriate only if the device dataset is sufficiently small for the executor resources available.

### Optimization checklist

| Optimization | Expected benefit |
|---|---|
| Select required columns | Less data scanned and processed |
| Filter early | Reduced input volume |
| Broadcast small table | Avoid shuffle of large side in suitable joins |
| AQE | Runtime plan improvements |
| Appropriate partitions | Better parallelism |
| Skew handling | More balanced task execution |
| Execution-plan analysis | Identifies expensive operators |
| Memory tuning | Reduces memory-related bottlenecks |

---

## 16. Common Spark Performance Anti-Patterns

| Anti-pattern | Problem | Better approach |
|---|---|---|
| collect() on huge data | Driver OOM | Distributed processing |
| Excessive repartition() | Unnecessary shuffle | Repartition only when needed |
| Cache everything | Memory pressure | Cache reused datasets |
| Too few partitions | Low parallelism | Increase partitions appropriately |
| Too many partitions | Scheduling overhead | Tune partition count |
| Large broadcast table | Executor memory pressure | Use suitable join strategy |
| Unfiltered joins | Excessive data processing | Filter and project first |
| Ignoring skew | Slow straggler tasks | AQE, salting, better keys |
| Ignoring Spark UI | Root cause remains hidden | Inspect jobs, stages, executors |
| Blind GC tuning | Unpredictable performance | Measure before changing JVM flags |

---

## 17. Interview Questions and Answers

### Q1. What is Spark partitioning?

Partitioning divides a dataset into smaller chunks so Spark can process them in parallel across executors.

### Q2. Why is partitioning important?

It controls parallelism, task size, resource utilization, and workload distribution.

### Q3. What is the difference between repartition and coalesce?

Repartition redistributes data through a full shuffle and can increase or decrease partitions. Coalesce generally reduces partitions without a full shuffle by default.

### Q4. What is caching in Spark?

Caching stores a computed dataset so subsequent operations can reuse it without repeating the entire computation.

### Q5. What is persistence?

Persistence stores computed data using a selected storage level, such as memory only, memory and disk, or disk only.

### Q6. What is the difference between cache and persist?

Cache uses the default storage level. Persist allows explicit control over the storage level.

### Q7. When should you cache a DataFrame?

When it is reused across multiple actions and recomputation or repeated source reads would be expensive.

### Q8. What is a broadcast join?

A broadcast join sends a small dataset to executors so they can join it locally with partitions of a larger dataset, avoiding a shuffle of the large side in a suitable broadcast hash join.

### Q9. What is data skew?

Data skew occurs when data is unevenly distributed across partitions, causing a few tasks to take significantly longer than others.

### Q10. How do you identify data skew?

I inspect Spark UI task-duration distributions, shuffle read sizes, input records, and spill metrics. A few unusually slow tasks are a common indication.

### Q11. How do you solve data skew?

Possible solutions include salting, better partition keys, broadcast joins for suitable datasets, and AQE skew-join optimization.

### Q12. What is AQE?

Adaptive Query Execution is a Spark SQL feature that uses runtime statistics to optimize certain execution decisions.

### Q13. What are the main features of AQE?

- Coalescing shuffle partitions.
- Skew join optimization.
- Adaptive join strategy selection.

### Q14. What is Catalyst Optimizer?

Catalyst is Spark SQL's query optimization framework. It optimizes logical plans and selects physical execution plans.

### Q15. What is predicate pushdown?

Predicate pushdown moves filtering closer to the data source when supported, reducing unnecessary data scanning.

### Q16. What is projection pruning?

Projection pruning ensures Spark reads only the columns required by a query when supported by the data source.

### Q17. What is Tungsten?

Tungsten is Spark's execution-efficiency project focused on memory management and CPU efficiency, including compact data representations and code generation.

### Q18. What is Whole-Stage Code Generation?

It combines compatible physical operators into generated code to reduce execution overhead.

### Q19. How does executor memory affect Spark performance?

Insufficient executor memory can cause spilling, frequent garbage collection, and task failures. Proper memory sizing improves execution stability.

### Q20. What is the difference between execution memory and storage memory?

Execution memory is used for operations such as joins, sorting, and aggregations. Storage memory is used for cached and persisted data.

### Q21. Why does Spark experience high GC time?

High object allocation, excessive caching, large partitions, and memory pressure can increase garbage collection activity.

### Q22. How do you reduce GC overhead?

Reduce unnecessary object creation, avoid excessive caching, choose appropriate partition sizes, and tune executor resources based on metrics.

### Q23. What is shuffle spill?

Shuffle spill occurs when intermediate shuffle data cannot be held entirely in memory and must be written to disk.

### Q24. How do you analyze Spark performance?

I inspect Spark UI Jobs, Stages, Executors, Storage, and SQL tabs. I focus on task duration, shuffle read/write, spill, executor memory, GC time, and execution plans.

### Q25. What is the Spark History Server?

It provides access to completed Spark application information through event logs, making historical performance analysis possible.

### Q26. How do you optimize a slow Spark join?

I inspect the physical plan, check dataset sizes and partitioning, filter and select columns early, consider broadcast joins for small datasets, enable AQE, and investigate data skew.

### Q27. What is the difference between Catalyst and Tungsten?

Catalyst optimizes the query plan. Tungsten-related improvements focus on efficient execution, memory management, and CPU utilization.

### Q28. What is partition pruning?

Partition pruning skips irrelevant storage partitions when query filters match the storage partitioning scheme.

### Q29. What is the difference between partition pruning and predicate pushdown?

Partition pruning skips entire storage partitions. Predicate pushdown sends filters closer to the data source so fewer records need to be read or processed.

### Q30. A Spark job is slow even though most tasks finish quickly. What would you investigate?

I would inspect task-duration distribution and shuffle metrics to identify stragglers. I would then investigate data skew, uneven partition sizes, executor resource pressure, and slow external data sources.

---

## 18. Quick Revision Cheat Sheet

| Topic | Key point |
|---|---|
| Partitioning | Divides data for parallel execution |
| Partition pruning | Skips irrelevant storage partitions |
| repartition() | Full shuffle to redistribute data |
| coalesce() | Usually reduces partitions without full shuffle |
| Cache | Reuses computed data |
| Persist | Stores data using a selected storage level |
| MEMORY_ONLY | Stores cached partitions in memory |
| MEMORY_AND_DISK | Uses memory and disk |
| Broadcast join | Sends small dataset to executors |
| Shuffle | Redistributes records across partitions |
| Data skew | Uneven data distribution |
| Salting | Distributes heavy keys using temporary keys |
| AQE | Runtime query-plan optimization |
| Catalyst | SQL query optimizer |
| Tungsten | Execution-efficiency improvements |
| Execution memory | Joins, aggregation, sorting |
| Storage memory | Cached and persisted data |
| GC | Reclaims unused JVM heap objects |
| Spill | Intermediate data written to disk |
| Spark UI | Job and performance analysis |

### Important performance relationships

```text
Too Few Partitions
        |
        v
Low Parallelism
        |
        v
Longer Execution
```

```text
Too Many Partitions
        |
        v
Many Small Tasks
        |
        v
Scheduling Overhead
```

```text
Excessive Shuffle
        |
        v
Network + Disk I/O
        |
        v
Higher Execution Time
```

```text
Data Skew
    |
    v
Uneven Task Sizes
    |
    v
Slow Stragglers
    |
    v
Longer Stage Duration
```

```text
High Object Allocation
        |
        v
GC Pressure
        |
        v
Longer Pause Time
        |
        v
Reduced Throughput
```

---

## 19. SDE-2 Interview Preparation Checklist

- [ ] Explain Spark partitioning and parallelism.
- [ ] Understand execution partitions vs storage partitions.
- [ ] Explain partition pruning.
- [ ] Compare repartition and coalesce.
- [ ] Explain cache vs persist.
- [ ] Understand Spark storage levels.
- [ ] Explain when caching improves performance.
- [ ] Understand broadcast hash joins.
- [ ] Compare broadcast and sort-merge joins.
- [ ] Explain shuffle and its performance impact.
- [ ] Identify and optimize data skew.
- [ ] Understand salting.
- [ ] Explain Adaptive Query Execution.
- [ ] Understand Catalyst optimization.
- [ ] Explain predicate pushdown and projection pruning.
- [ ] Understand Tungsten and whole-stage code generation.
- [ ] Explain executor memory management.
- [ ] Understand execution memory vs storage memory.
- [ ] Identify executor OOM and spill problems.
- [ ] Understand JVM garbage collection impact.
- [ ] Analyze Spark UI Jobs and Stages tabs.
- [ ] Analyze executor metrics and SQL execution plans.
- [ ] Troubleshoot a slow Spark job.
- [ ] Explain a real-world Spark optimization scenario.

**SDE-2 expectation:** You should be able to investigate a slow Spark application using the Spark UI, identify whether the bottleneck is shuffle, skew, memory, GC, or poor partitioning, and justify the optimization based on execution metrics rather than blindly changing configurations.

# 13.4 Data Processing Ecosystem

## 1. Introduction to the Data Processing Ecosystem

A modern data-processing ecosystem consists of multiple technologies that work together to collect, store, process, transform, and analyze large volumes of data.

Important technologies include:

- **PySpark:** Python API for Apache Spark.
- **Spark SQL:** Structured data processing using SQL and DataFrames.
- **Structured Streaming:** Stream processing using Spark's structured APIs.
- **Delta Lake:** Storage layer that adds reliability and transactional capabilities to data lakes.
- **Parquet:** Columnar storage format.
- **ORC:** Optimized columnar storage format.
- **Avro:** Row-oriented serialization format.
- **Hadoop:** Distributed storage and processing ecosystem.
- **HDFS:** Distributed file system.
- **Hive:** Data warehouse infrastructure for SQL-based analytics.
- **Iceberg:** Open table format for large analytic datasets.

### 1.1 High-level architecture

Consider a telecom company collecting network metrics from thousands of devices.

```text
                DATA SOURCES
                      |
           +----------+----------+
           |          |          |
           v          v          v
        Devices    Applications  APIs
           |          |          |
           +----------+----------+
                      |
                      v
              DATA INGESTION
               Kafka / APIs
                      |
                      v
              DISTRIBUTED STORAGE
              S3 / HDFS / ADLS
                      |
                      v
              DATA PROCESSING
             Apache Spark / PySpark
                      |
           +----------+----------+
           |          |          |
           v          v          v
        Spark SQL  Streaming  Batch Jobs
           |          |          |
           +----------+----------+
                      |
                      v
              TABLE / STORAGE LAYER
          Delta Lake / Iceberg / Hive
                      |
                      v
              ANALYTICS / BI
              Warehouse / SQL
                      |
                      v
              Dashboards / Reports
```

**Important distinction:** Spark is a processing engine, Parquet and Avro are data formats, Delta Lake and Iceberg are table formats, and HDFS/S3 are storage systems.

---

## 2. PySpark

PySpark is the Python API for Apache Spark.

It allows developers to perform distributed data processing using Python instead of Java or Scala.

### 2.1 Why PySpark?

Python is widely used in:

- Data engineering.
- Data science.
- Machine learning.
- ETL pipelines.
- Data analytics.
- AI and ML workflows.

PySpark allows Python developers to use Spark's distributed processing capabilities.

### 2.2 PySpark architecture

```text
             Python Application
                     |
                     v
                PySpark API
                     |
                     v
                Spark Driver
                     |
                     v
              Cluster Manager
                     |
             +-------+-------+
             |       |       |
             v       v       v
          Executor Executor Executor
             |       |       |
             +-------+-------+
                     |
                     v
               Distributed Data
```

In traditional PySpark execution, Python code communicates with the Spark JVM through Py4J and other execution mechanisms.

For many DataFrame operations, Spark executes the actual distributed processing in its JVM engine.

### 2.3 Installing PySpark

```bash
pip install pyspark
```

### 2.4 Creating SparkSession

```python
from pyspark.sql import SparkSession

spark = (
    SparkSession.builder
    .appName("TelecomAnalytics")
    .master("local[*]")
    .getOrCreate()
)
```

`local[*]` runs Spark locally using the available logical CPU cores.

For cluster execution, the deployment configuration is different.

### 2.5 Reading CSV

```python
df = (
    spark.read
    .option("header", True)
    .option("inferSchema", True)
    .csv("network_metrics.csv")
)

df.show()
```

Example input:

```csv
device_id,region,cpu_usage
R101,Bengaluru,75
R102,Hyderabad,95
R103,Chennai,65
```

### 2.6 Filtering records

```python
critical_devices = df.filter(
    df.cpu_usage > 80
)

critical_devices.show()
```

### 2.7 Selecting columns

```python
result = df.select(
    "device_id",
    "region",
    "cpu_usage"
)
```

### 2.8 Grouping and aggregation

```python
from pyspark.sql.functions import avg, count

region_summary = (
    df.groupBy("region")
    .agg(
        avg("cpu_usage").alias("average_cpu"),
        count("*").alias("device_count")
    )
)

region_summary.show()
```

### 2.9 Writing Parquet

```python
df.write \
    .mode("overwrite") \
    .parquet("output/network_metrics")
```

### 2.10 PySpark vs Pandas

| Feature | Pandas | PySpark |
|---|---|---|
| Processing | Primarily single-machine | Distributed |
| Data size | Limited by local resources | Scales across cluster resources |
| Execution | Generally eager | Generally lazy for DataFrame transformations |
| API | Python DataFrame | Distributed DataFrame |
| Parallel processing | Limited by local execution model | Distributed across executors |
| Best use | Small/medium local datasets | Large distributed datasets |

### 2.11 When to use PySpark?

- Processing large CSV, JSON, or Parquet files.
- Distributed ETL pipelines.
- Data lake transformations.
- Large-scale aggregations.
- Data preparation for machine learning.
- Batch and streaming data pipelines.

**Interview answer:**

PySpark is the Python API for Apache Spark. It allows developers to build distributed data-processing pipelines using Python while Spark executes the workload across multiple executors.

---

## 3. Spark SQL

Spark SQL is Spark's module for processing structured and semi-structured data.

It supports SQL queries, DataFrames, and Datasets.

### 3.1 Why Spark SQL?

It allows developers and analysts to process large datasets using familiar SQL syntax.

Example:

```sql
SELECT region, AVG(cpu_usage)
FROM network_metrics
GROUP BY region;
```

Spark distributes the computation across the cluster.

### 3.2 Spark SQL architecture

```text
           SQL Query / DataFrame API
                     |
                     v
                Catalyst
                 Parser
                     |
                     v
              Logical Plan
                     |
                     v
             Query Optimizer
                     |
                     v
              Physical Plan
                     |
                     v
               Spark Engine
                     |
             +-------+-------+
             |       |       |
             v       v       v
          Executor Executor Executor
```

### 3.3 Creating a temporary view

PySpark example:

```python
df.createOrReplaceTempView("network_metrics")
```

Execute SQL:

```python
result = spark.sql("""
    SELECT
        region,
        AVG(cpu_usage) AS average_cpu
    FROM network_metrics
    GROUP BY region
""")

result.show()
```

### 3.4 Spark SQL vs traditional RDBMS

| Feature | Traditional RDBMS | Spark SQL |
|---|---|---|
| Main purpose | Database management and transactions | Distributed analytics |
| Processing | Database engine | Spark execution engine |
| Data storage | Often database-managed | Multiple external storage systems |
| Scaling | Depends on database architecture | Distributed cluster execution |
| Workloads | OLTP and analytics, depending on database | Primarily large-scale analytics |
| SQL | Yes | Yes |

Spark SQL is not a replacement for every transactional database use case.

For example, a Spring Boot application handling frequent individual customer transactions is generally better served by an appropriate transactional database.

### 3.5 Important Spark SQL concepts

- DataFrame.
- Dataset.
- Catalyst optimizer.
- Physical execution plan.
- Predicate pushdown.
- Projection pruning.
- Partition pruning.
- Broadcast joins.
- Adaptive Query Execution.
- SQL functions and window functions.

### 3.6 When to use Spark SQL?

- Large-scale reporting.
- Distributed joins.
- Data lake analytics.
- ETL transformations.
- Aggregation of historical records.
- Data quality analysis.

---

## 4. Structured Streaming

Structured Streaming is Spark's scalable and fault-tolerant stream-processing engine built on the Spark SQL engine.

It allows developers to process continuously arriving data using DataFrame and Dataset APIs.

### 4.1 Batch vs streaming

**Batch processing:** Processes a bounded dataset.

Example: Process yesterday's network logs.

**Streaming processing:** Continuously processes incoming data.

Example: Monitor network failures as new device events arrive.

### 4.2 Architecture

```text
             Network Devices
                    |
                    v
                  Kafka
                    |
                    v
          Spark Structured Streaming
                    |
             +------+------+
             |             |
             v             v
          Filtering    Aggregation
             |             |
             +------+------+
                    |
                    v
              Checkpointing
                    |
                    v
             Storage / Dashboard
```

### 4.3 Reading a Kafka stream

PySpark example:

```python
events = (
    spark.readStream
    .format("kafka")
    .option("kafka.bootstrap.servers", "localhost:9092")
    .option("subscribe", "network-events")
    .load()
)
```

Kafka messages contain key, value, timestamp, and other metadata.

The value is commonly stored as binary data.

### 4.4 Parsing Kafka messages

```python
from pyspark.sql.functions import col

parsed = events.select(
    col("key").cast("string"),
    col("value").cast("string"),
    col("timestamp")
)
```

For JSON events, parse the value using a defined schema.

```python
from pyspark.sql.functions import from_json
from pyspark.sql.types import (
    StructType,
    StructField,
    StringType,
    DoubleType
)

schema = StructType([
    StructField("device_id", StringType()),
    StructField("region", StringType()),
    StructField("cpu_usage", DoubleType())
])

metrics = parsed.select(
    from_json(
        col("value"),
        schema
    ).alias("data")
).select("data.*")
```

### 4.5 Streaming aggregation

```python
from pyspark.sql.functions import avg

aggregated = (
    metrics
    .groupBy("region")
    .agg(
        avg("cpu_usage").alias("average_cpu")
    )
)
```

For unbounded data, aggregations generally need a defined streaming strategy, such as windowing and watermarking, to control state and handle late events.

### 4.6 Writing the stream

```python
query = (
    aggregated.writeStream
    .outputMode("update")
    .format("console")
    .option(
        "checkpointLocation",
        "/tmp/spark-checkpoints/network"
    )
    .start()
)

query.awaitTermination()
```

The console sink is useful for demonstrations and testing, not as a general production output destination.

### 4.7 Processing time vs event time

| Processing Time | Event Time |
|---|---|
| Time when Spark processes the event | Time when the event actually occurred |
| Depends on processing infrastructure | Comes from the event |
| Can differ from actual occurrence | Better for business-time analytics |

Example:

A network failure occurs at 10:00 AM but reaches Spark at 10:05 AM.

- Event time: 10:00 AM.
- Processing time: 10:05 AM.

### 4.8 Windowing

Windowing groups streaming events into time-based intervals.

Example: Calculate average CPU usage every five minutes.

```python
from pyspark.sql.functions import window, avg

windowed = (
    metrics
    .withWatermark("event_time", "10 minutes")
    .groupBy(
        window("event_time", "5 minutes"),
        "region"
    )
    .agg(
        avg("cpu_usage").alias("average_cpu")
    )
)
```

A watermark helps Spark manage state and determine how long to wait for late-arriving data.

### 4.9 Checkpointing

Checkpointing stores progress and state information so a streaming query can recover after failures.

It can include:

- Source progress information.
- Query metadata.
- Stateful operator information.

Example:

```python
.option(
    "checkpointLocation",
    "s3a://company-bucket/checkpoints/network/"
)
```

Checkpoint locations should be durable and dedicated to the relevant streaming query.

### 4.10 Output modes

| Mode | Meaning |
|---|---|
| Append | Outputs newly added result rows |
| Update | Outputs rows updated since the previous trigger |
| Complete | Outputs the entire result table |

Supported output modes depend on the sink and query operations.

### 4.11 Important streaming concepts

- Event time.
- Processing time.
- Windowing.
- Watermarking.
- Stateful processing.
- Checkpointing.
- Output modes.
- Trigger intervals.
- Late-arriving data.
- Fault recovery.

### 4.12 Spark Structured Streaming vs Kafka Streams

| Feature | Structured Streaming | Kafka Streams |
|---|---|---|
| Technology | Apache Spark | Apache Kafka ecosystem |
| Processing | Distributed Spark engine | Application-level stream processing |
| Integration | Multiple sources and sinks | Primarily Kafka-based |
| Typical use | Large-scale stream analytics and ETL | Kafka-centric application processing |
| Deployment | Spark cluster | Embedded in application instances |
| APIs | DataFrame and SQL | Java/Scala stream APIs |

**Interview answer:**

Structured Streaming allows Spark to process continuously arriving data using structured DataFrame APIs. It supports event-time processing, windowing, watermarking, stateful operations, and checkpoint-based recovery.

---

## 5. Delta Lake

Delta Lake is an open-source storage layer that brings reliability and transactional capabilities to data lakes.

It uses data files, commonly Parquet, together with a transaction log to manage table changes.

### 5.1 Why Delta Lake?

Traditional data lakes store files in object storage.

However, managing concurrent writes, updates, deletes, and consistent table snapshots can be challenging.

Delta Lake adds capabilities such as:

- ACID transactions.
- Schema enforcement.
- Schema evolution.
- Time travel.
- Update and delete operations.
- Merge operations.
- Transaction log.
- Batch and streaming integration.

### 5.2 Architecture

```text
               Spark Application
                       |
                       v
                    Delta API
                       |
                       v
                Delta Transaction Log
                       |
             +---------+---------+
             |                   |
             v                   v
        Transaction          Data Files
           Log                  |
             |                  |
             +---------+--------+
                       |
                       v
                Object Storage
                   S3 / ADLS
```

### 5.3 Delta table structure

Conceptual directory:

```text
network_metrics/
    |
    +---- _delta_log/
    |        |
    |        +---- Transaction JSON files
    |        +---- Checkpoint files
    |
    +---- part-0001.parquet
    +---- part-0002.parquet
    +---- part-0003.parquet
```

The transaction log records table versions and actions such as adding and removing data files.

### 5.4 Writing a Delta table

PySpark example:

```python
df.write \
    .format("delta") \
    .mode("overwrite") \
    .save("/data/network_metrics")
```

### 5.5 Reading a Delta table

```python
delta_df = (
    spark.read
    .format("delta")
    .load("/data/network_metrics")
)
```

### 5.6 ACID transactions

| Property | Meaning |
|---|---|
| Atomicity | A transaction succeeds or fails as a unit |
| Consistency | Transactions preserve table rules |
| Isolation | Concurrent operations follow defined isolation semantics |
| Durability | Committed changes are retained |

Delta Lake uses optimistic concurrency control to manage concurrent transactions.

### 5.7 UPDATE

```sql
UPDATE network_metrics
SET cpu_usage = 0
WHERE device_id = 'R101';
```

### 5.8 DELETE

```sql
DELETE FROM network_metrics
WHERE cpu_usage IS NULL;
```

### 5.9 MERGE / Upsert

MERGE can insert new records and update existing records.

Example:

```sql
MERGE INTO target_metrics AS target
USING incoming_metrics AS source
ON target.device_id = source.device_id

WHEN MATCHED THEN
    UPDATE SET
        target.cpu_usage = source.cpu_usage

WHEN NOT MATCHED THEN
    INSERT (
        device_id,
        cpu_usage
    )
    VALUES (
        source.device_id,
        source.cpu_usage
    );
```

This is useful for incremental data ingestion.

### 5.10 Time travel

Time travel allows querying an earlier table version, subject to retained data files and transaction-log history.

```python
historical_df = (
    spark.read
    .format("delta")
    .option("versionAsOf", 5)
    .load("/data/network_metrics")
)
```

### 5.11 Schema enforcement vs schema evolution

| Schema Enforcement | Schema Evolution |
|---|---|
| Rejects incompatible writes | Allows approved schema changes |
| Protects data consistency | Supports changing data structures |
| Prevents unexpected columns or types | Adds or evolves columns when configured |

### 5.12 Delta Lake vs Parquet

| Feature | Delta Lake | Parquet |
|---|---|---|
| Type | Table/storage layer | File format |
| Physical data | Commonly Parquet | Columnar file |
| ACID transactions | Yes, through transaction log | Not inherently |
| Updates/deletes | Supported through table operations | No native table-level transaction support |
| Time travel | Supported | Not inherently |
| Schema enforcement | Supported | File schema exists, but no table transaction layer |
| Streaming integration | Supported | Can be used as a file source/sink |

**Important:** Delta Lake is not a replacement for Parquet. It commonly uses Parquet as its underlying data-file format.

---

## 6. Parquet

Apache Parquet is an open-source columnar storage file format designed for efficient analytical workloads.

It is widely used in data lakes and big data systems.

### 6.1 Row-based vs column-based storage

Consider this dataset:

| device_id | region | cpu_usage |
|---|---|---:|
| R101 | Bengaluru | 75 |
| R102 | Hyderabad | 95 |
| R103 | Chennai | 65 |

A row-oriented format stores records together.

Conceptually:

```text
R101, Bengaluru, 75
R102, Hyderabad, 95
R103, Chennai, 65
```

A columnar format stores values by column.

```text
device_id:
R101, R102, R103

region:
Bengaluru, Hyderabad, Chennai

cpu_usage:
75, 95, 65
```

### 6.2 Parquet architecture

Parquet organizes data using:

- File.
- Row groups.
- Column chunks.
- Pages.

```text
              Parquet File
                    |
             +------+------+
             |             |
             v             v
          Row Group 1   Row Group 2
             |             |
        +----+----+    +---+-----+
        |    |    |    |   |     |
        v    v    v    v   v     v
      Col A Col B Col C ...
        |    |    |
        v    v    v
       Pages / Encoded Data
```

### 6.3 Benefits

- Efficient column-based reads.
- Compression.
- Encoding.
- Predicate pushdown support.
- Schema information.
- Good performance for analytical queries.

### 6.4 PySpark example

Writing:

```python
df.write \
    .mode("overwrite") \
    .parquet("/data/network_metrics")
```

Reading:

```python
df = spark.read.parquet(
    "/data/network_metrics"
)
```

### 6.5 When to use Parquet?

- Data lake storage.
- Analytics and reporting.
- Large-scale aggregations.
- Column-based queries.
- Historical data storage.
- Spark and warehouse integration.

### 6.6 Limitations

- Not designed primarily for individual record updates.
- Not a transaction-management system.
- Schema evolution and table consistency need additional management.
- Small files can create performance overhead.

---

## 7. ORC

ORC stands for Optimized Row Columnar.

It is a columnar file format designed for efficient analytical data storage and processing.

It is commonly associated with the Hadoop and Hive ecosystem.

### 7.1 ORC structure

ORC organizes data into:

- Stripes.
- Index data.
- Column streams.
- Footer metadata.

```text
               ORC File
                  |
          +-------+-------+
          |               |
          v               v
       Stripe 1        Stripe 2
          |               |
     +----+----+     +----+----+
     |    |    |     |    |    |
     v    v    v     v    v    v
   Column Streams   Column Streams
          |
          v
       Metadata
```

### 7.2 Features

- Columnar storage.
- Compression.
- Encoding.
- Statistics.
- Index information.
- Efficient analytical scans.

### 7.3 PySpark example

Writing:

```python
df.write \
    .format("orc") \
    .mode("overwrite") \
    .save("/data/network_orc")
```

Reading:

```python
df = spark.read.orc(
    "/data/network_orc"
)
```

### 7.4 Parquet vs ORC

| Feature | Parquet | ORC |
|---|---|---|
| Storage model | Columnar | Columnar |
| Common ecosystem | Spark, cloud data lakes, analytics | Hive, Hadoop, analytics |
| Compression | Supported | Supported |
| Statistics | Supported | Supported |
| Schema | Supported | Supported |
| Typical use | General-purpose analytical data exchange | Analytical workloads in Hive-oriented environments |

Both formats are suitable for large analytical workloads.

The best choice depends on the query engine, workload, ecosystem compatibility, and benchmarking results.

---

## 8. Avro

Apache Avro is a row-oriented data serialization format.

It is commonly used for event streaming, data exchange, and schema-based serialization.

### 8.1 Why Avro?

In distributed systems, applications often exchange structured messages.

Avro provides:

- Schema-based serialization.
- Compact binary encoding.
- Schema evolution.
- Language interoperability.
- Efficient message exchange.

### 8.2 Avro architecture

```text
           Producer Application
                    |
                    v
              Avro Schema
                    |
                    v
             Serialize Data
                    |
                    v
               Kafka Topic
                    |
                    v
             Consumer Application
                    |
                    v
              Deserialize Data
                    |
                    v
              Process Event
```

### 8.3 Example Avro schema

```json
{
  "type": "record",
  "name": "NetworkMetric",
  "namespace": "com.telecom",
  "fields": [
    {
      "name": "device_id",
      "type": "string"
    },
    {
      "name": "region",
      "type": "string"
    },
    {
      "name": "cpu_usage",
      "type": "double"
    }
  ]
}
```

### 8.4 Schema evolution

Suppose the original schema contains:

```text
device_id
region
cpu_usage
```

A new version adds:

```text
memory_usage
```

Schema evolution allows compatible producers and consumers to work across schema versions when compatibility rules are correctly configured.

Common compatibility modes:

- Backward compatibility.
- Forward compatibility.
- Full compatibility.
- No compatibility enforcement.

Default values and field changes matter when evolving schemas.

### 8.5 Avro with Kafka

A common architecture uses:

- Kafka for message transport.
- Avro for serialization.
- Schema Registry for schema management.
- Spark or Java consumers for processing.

```text
Producer
   |
   v
Avro Serializer
   |
   v
Schema Registry
   |
   v
Kafka Topic
   |
   v
Consumer
   |
   v
Deserialize Avro
   |
   v
Business Processing
```

### 8.6 Avro vs Parquet

| Feature | Avro | Parquet |
|---|---|---|
| Storage orientation | Row-oriented | Column-oriented |
| Primary purpose | Serialization and data exchange | Analytical storage |
| Common usage | Kafka events and data pipelines | Data lakes and analytics |
| Schema | Explicit schema | File schema metadata |
| Evolution | Schema resolution | Schema evolution supported by tools and table formats |
| Query efficiency | Less suited to column-selective analytics | Efficient for column-selective analytics |

### When to use Avro?

- Kafka event serialization.
- Service-to-service data exchange.
- Streaming ingestion.
- Schema-managed messaging.
- Cross-language data communication.

---

## 9. Hadoop Fundamentals

Apache Hadoop is an open-source framework for distributed storage and processing of large datasets.

Its traditional core components are:

1. HDFS – Distributed storage.
2. YARN – Resource management.
3. MapReduce – Distributed batch processing.
4. Hadoop Common – Shared libraries and utilities.

### 9.1 Hadoop architecture

```text
                Hadoop Ecosystem
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
      HDFS            YARN         MapReduce
        |              |              |
        v              v              v
     Storage       Resources      Processing
```

### 9.2 HDFS

HDFS stores large files across multiple machines.

### 9.3 YARN

YARN manages cluster resources and schedules applications.

### 9.4 MapReduce

MapReduce processes distributed data using two main phases:

- Map: Processes input records and generates intermediate key-value pairs.
- Reduce: Aggregates values belonging to the same key.

### 9.5 MapReduce example

Requirement: Count network failure events by region.

Input:

```text
Bengaluru ERROR
Hyderabad ERROR
Bengaluru ERROR
Chennai WARNING
```

Map output:

```text
(Bengaluru, 1)
(Hyderabad, 1)
(Bengaluru, 1)
(Chennai, 1)
```

Shuffle and sort:

```text
Bengaluru -> [1, 1]
Hyderabad -> [1]
Chennai   -> [1]
```

Reduce output:

```text
Bengaluru -> 2
Hyderabad -> 1
Chennai   -> 1
```

### 9.6 Hadoop vs Spark

| Feature | Hadoop MapReduce | Apache Spark |
|---|---|---|
| Processing | Traditional disk-oriented batch model | General distributed processing engine |
| Execution | Map and Reduce phases | DAG-based execution |
| In-memory processing | Not its traditional execution model | Supports in-memory caching and execution |
| SQL | Commonly through Hive | Spark SQL |
| Streaming | Requires additional ecosystem components | Structured Streaming |
| Machine learning | Additional frameworks | MLlib |
| Typical use | Large-scale batch processing | Batch, SQL, streaming, and analytics |

**Important:** Spark and Hadoop are not mutually exclusive. Spark can use HDFS for storage and YARN for resource management.

---

## 10. HDFS (Hadoop Distributed File System)

HDFS is a distributed file system designed to store large files across multiple machines.

It provides fault tolerance through replication and distributed storage.

### 10.1 HDFS architecture

Major components:

- NameNode.
- DataNode.
- Secondary NameNode or Checkpoint Node.
- HDFS client.

```text
                  HDFS Client
                       |
                       v
                   NameNode
                (Metadata Manager)
                       |
             +---------+---------+
             |         |         |
             v         v         v
          DataNode  DataNode  DataNode
             |         |         |
             v         v         v
          Blocks    Blocks    Blocks
```

### 10.2 NameNode

The NameNode manages filesystem metadata.

It maintains information such as:

- File names.
- Directory structure.
- Permissions.
- File-to-block mapping.
- Block locations.

It does not normally store the actual file contents.

### 10.3 DataNode

DataNodes store the actual data blocks.

They:

- Serve read requests.
- Handle write requests.
- Store blocks.
- Send heartbeats.
- Report block information.

### 10.4 HDFS block storage

Large files are divided into blocks.

Example:

A 1 GB file may be divided into multiple blocks and distributed across DataNodes.

```text
             File: network-logs
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Block 1    Block 2    Block 3
          |          |          |
          v          v          v
        Node 1     Node 2     Node 3
          |          |          |
          +----------+----------+
                     |
               Replication
```

HDFS commonly uses replication for fault tolerance. The replication factor is configurable.

### 10.5 Read operation

1. Client contacts NameNode.
2. NameNode returns block locations.
3. Client reads blocks from DataNodes.
4. Client reconstructs the file.

### 10.6 Write operation

1. Client requests file creation.
2. NameNode selects DataNodes.
3. Client streams blocks to DataNodes.
4. DataNodes replicate blocks according to the pipeline.
5. Write acknowledgements are returned.

### 10.7 HDFS vs S3

| Feature | HDFS | Amazon S3 |
|---|---|---|
| Type | Distributed file system | Object storage |
| Storage model | Blocks and files | Objects in buckets |
| Metadata | NameNode | Managed by AWS |
| Scaling | Cluster-managed | Managed cloud service |
| Replication/durability | HDFS replication and cluster mechanisms | AWS-managed durability |
| Typical use | Hadoop clusters | Cloud data lakes |
| Compute integration | Hadoop/Spark | Spark and cloud analytics services |

**Interview point:** S3 is not HDFS. Both can store large datasets, but their architectures and storage semantics differ.

---

## 11. Hive

Apache Hive is a data warehouse infrastructure built for querying and managing large datasets stored in distributed storage systems.

It provides an SQL-like language called HiveQL.

### 11.1 Why Hive?

Before SQL-based big-data tools became common, developers often had to write low-level MapReduce programs.

Hive simplified large-scale analytics by providing a SQL interface.

### 11.2 Hive architecture

```text
              User / Application
                       |
                       v
                   HiveQL
                       |
                       v
                    Driver
                       |
                       v
                  Compiler
                       |
                       v
                 Query Optimizer
                       |
                       v
                 Execution Engine
                       |
               +-------+-------+
               |               |
               v               v
              YARN          Tez / Spark
               |               |
               +-------+-------+
                       |
                       v
                    HDFS / S3
```

Hive architecture and execution engines vary by deployment.

### 11.3 Hive Metastore

The Hive Metastore stores table metadata, including:

- Table names.
- Column names.
- Data types.
- Partition information.
- Storage locations.
- File format information.

It does not normally store the actual table records.

### 11.4 Creating a Hive table

```sql
CREATE TABLE network_metrics (
    device_id STRING,
    region STRING,
    cpu_usage DOUBLE
)
STORED AS PARQUET;
```

### 11.5 Querying data

```sql
SELECT
    region,
    AVG(cpu_usage) AS average_cpu
FROM network_metrics
GROUP BY region;
```

### 11.6 Hive partitioning

```sql
CREATE TABLE network_metrics (
    device_id STRING,
    cpu_usage DOUBLE
)
PARTITIONED BY (
    region STRING
)
STORED AS PARQUET;
```

Partition directories may look like:

```text
network_metrics/
    region=Bengaluru/
    region=Hyderabad/
    region=Chennai/
```

Filtering on partition columns can reduce the amount of data scanned.

### 11.7 Managed vs External tables

| Feature | Managed Table | External Table |
|---|---|---|
| Data ownership | Managed by Hive | Data managed externally |
| Metadata | Stored in Metastore | Stored in Metastore |
| Drop behavior | Can remove table data and metadata | Normally removes metadata, not external data |
| Typical usage | Hive-managed datasets | Shared external datasets |

Exact drop and storage behavior depends on the catalog and table configuration.

### 11.8 Hive vs Spark SQL

| Feature | Hive | Spark SQL |
|---|---|---|
| Purpose | Data warehouse and SQL infrastructure | Distributed SQL processing |
| Query language | HiveQL | Spark SQL |
| Execution | Historically MapReduce; also Tez and other engines | Spark engine |
| Storage | HDFS and compatible storage | Multiple storage systems |
| Optimization | Hive optimizer and execution engine | Catalyst and Spark execution engine |
| Typical usage | Data warehouse tables | Distributed analytics and ETL |

Hive and Spark SQL can coexist and may share a Hive Metastore.

---

## 12. Apache Iceberg Fundamentals

Apache Iceberg is an open table format designed for large analytic datasets.

It provides a table abstraction over data files stored in systems such as S3 and HDFS.

It supports multiple processing engines, including Spark.

### 12.1 Why Iceberg?

Traditional data lakes store collections of files.

As datasets grow, managing schema changes, partition evolution, concurrent writes, and consistent snapshots becomes difficult.

Iceberg provides table-level metadata and transactional capabilities.

### 12.2 Major features

- ACID transactions.
- Snapshot-based table history.
- Schema evolution.
- Partition evolution.
- Hidden partitioning.
- Time travel.
- Concurrent write support.
- Metadata-based query planning.
- Support for multiple compute engines.

### 12.3 Iceberg architecture

```text
                 Spark / Trino / Flink
                          |
                          v
                    Iceberg Table
                          |
              +-----------+-----------+
              |                       |
              v                       v
         Catalog                Table Metadata
              |                       |
              |                  +----+----+
              |                  |         |
              |                  v         v
              |              Snapshots  Manifests
              |                            |
              |                            v
              |                        Data Files
              |                            |
              +----------------------------+
                                           |
                                           v
                                    S3 / HDFS
```

### 12.4 Iceberg metadata hierarchy

Iceberg uses metadata structures such as:

1. Catalog reference.
2. Table metadata.
3. Snapshots.
4. Manifest lists.
5. Manifest files.
6. Data and delete files.

Conceptually:

```text
              Catalog
                 |
                 v
           Table Metadata
                 |
                 v
             Snapshot
                 |
                 v
          Manifest List
                 |
                 v
            Manifest
                 |
           +-----+-----+
           |           |
           v           v
        Data Files  Delete Files
```

These metadata structures help engines identify the correct files belonging to a table snapshot.

### 12.5 Iceberg vs traditional Hive tables

| Feature | Traditional Hive Table | Iceberg Table |
|---|---|---|
| Table management | Metastore-based metadata | Snapshot-based table metadata |
| Transactions | Depends on table format and engine | ACID table operations supported |
| Schema evolution | Supported with limitations depending on format | Designed for robust schema evolution |
| Partition evolution | Often requires careful directory management | Supports partition evolution |
| Time travel | Not inherent to ordinary file-based Hive tables | Supported through snapshots |
| Query engines | Hive ecosystem | Multiple compatible engines |

### 12.6 Iceberg vs Delta Lake

| Feature | Iceberg | Delta Lake |
|---|---|---|
| Type | Open table format | Open table/storage layer |
| Transaction support | Yes | Yes |
| Metadata management | Snapshots and manifests | Transaction log |
| Schema evolution | Supported | Supported |
| Time travel | Supported | Supported |
| Partition evolution | Supported | Supported, with capabilities depending on configuration and version |
| Engine ecosystem | Spark, Flink, Trino, and others | Spark and supported integrations |
| Data files | Commonly Parquet, also supports other formats | Commonly Parquet |

Both are strong technologies for reliable data lake tables. The choice depends on engine compatibility, platform support, operational requirements, and ecosystem standards.

### 12.7 Iceberg with Spark SQL

A conceptual Spark SQL operation:

```sql
CREATE TABLE catalog.telecom.network_metrics (
    device_id STRING,
    region STRING,
    cpu_usage DOUBLE
)
USING iceberg;
```

Insert data:

```sql
INSERT INTO catalog.telecom.network_metrics
VALUES
    ('R101', 'Bengaluru', 75.0),
    ('R102', 'Hyderabad', 95.0);
```

Read data:

```sql
SELECT *
FROM catalog.telecom.network_metrics;
```

The actual catalog and Spark configuration must be set up before these statements can run.

---

## 13. Data Format Comparison: Parquet vs ORC vs Avro

These formats are frequently discussed in data engineering interviews.

### 13.1 Comparison table

| Feature | Parquet | ORC | Avro |
|---|---|---|---|
| Storage model | Columnar | Columnar | Row-oriented |
| Main purpose | Analytics | Analytics | Serialization |
| Compression | Yes | Yes | Yes |
| Schema | Yes | Yes | Yes |
| Schema evolution | Supported by compatible readers/tools | Supported by compatible readers/tools | Strong schema-resolution model |
| Column-selective reads | Excellent | Excellent | Less efficient |
| Kafka integration | Possible | Possible | Common |
| Hive integration | Yes | Yes | Yes |
| Spark integration | Yes | Yes | Yes |
| Typical use | Data lake analytics | Hive analytics | Streaming events |

### 13.2 Which format should you choose?

| Scenario | Recommended format |
|---|---|
| Large analytical dataset | Parquet or ORC |
| Kafka event serialization | Avro |
| Spark-based data lake | Parquet |
| Hive-centric analytics | ORC or Parquet |
| Column-selective queries | Parquet or ORC |
| Schema-managed messaging | Avro |

These are common choices, not strict rules. Benchmark with the actual query engine and workload.

---

## 14. Complete Data Processing Architecture

### Telecom network analytics platform

Requirement:

A telecom organization receives network events from thousands of devices and needs real-time alerts and historical reports.

### Architecture

```text
                NETWORK DEVICES
                       |
                       v
                 Event Producers
                       |
                       v
                     Kafka
                       |
             +---------+---------+
             |                   |
             v                   v
       Real-time Pipeline    Raw Event Storage
             |                   |
             v                   v
      Structured Streaming    S3 / HDFS
             |                   |
             v                   v
       Real-time Metrics      Batch Processing
             |                PySpark / Spark
             |                   |
             +---------+---------+
                       |
                       v
                Data Lake Tables
                Delta / Iceberg
                       |
                       v
                 Parquet Files
                       |
                       v
              Spark SQL / Hive
                       |
                       v
               Analytics Warehouse
                       |
                       v
                BI Dashboards
```

### Technology responsibilities

| Technology | Responsibility |
|---|---|
| Kafka | Event ingestion |
| PySpark | Python-based distributed processing |
| Spark SQL | Structured analytics |
| Structured Streaming | Continuous event processing |
| Delta Lake | Transactional data lake tables |
| Iceberg | Open table management |
| Parquet | Analytical data storage |
| Avro | Event serialization |
| HDFS | Distributed storage |
| Hive | SQL-based warehouse infrastructure |
| S3 | Cloud object storage |

### 14.1 Medallion architecture

A common data lake design uses three layers.

```text
              RAW DATA
                 |
                 v
            BRONZE LAYER
        Original ingested records
                 |
                 v
            SILVER LAYER
       Cleaned and validated records
                 |
                 v
             GOLD LAYER
       Business-ready aggregations
                 |
                 v
          Dashboards / Analytics
```

**Bronze:**
- Stores raw ingested data.
- Preserves source information.
- Supports reprocessing.

**Silver:**
- Removes invalid records.
- Standardizes schemas.
- Handles duplicates.
- Applies data quality rules.

**Gold:**
- Contains business-ready aggregates.
- Supports reporting.
- Contains domain-specific metrics.

Delta Lake and Iceberg can both be used to manage tables in a medallion architecture.

---

## 15. Interview Questions and Answers

### Q1. What is PySpark?

PySpark is the Python API for Apache Spark. It allows Python developers to build distributed data-processing pipelines.

### Q2. What is Spark SQL?

Spark SQL is the Spark module for processing structured data using SQL, DataFrames, and Datasets.

### Q3. What is the difference between PySpark and Spark SQL?

PySpark is a Python API for Spark. Spark SQL is a structured processing module. PySpark applications can use Spark SQL through DataFrames and SQL queries.

### Q4. What is Structured Streaming?

Structured Streaming is Spark's stream-processing engine that uses structured DataFrame APIs to process continuously arriving data.

### Q5. What is the difference between batch and streaming?

Batch processes bounded datasets, while streaming continuously processes incoming data.

### Q6. What is a watermark?

A watermark helps Spark manage late-arriving events and limit the amount of state retained for event-time operations.

### Q7. Why is checkpointing important in Structured Streaming?

Checkpointing stores query progress and state information so a streaming query can recover after failures.

### Q8. What is Delta Lake?

Delta Lake is a storage layer that adds ACID transactions, schema enforcement, schema evolution, and time travel to data lakes.

### Q9. How does Delta Lake provide ACID transactions?

It uses a transaction log to record table changes and coordinate committed snapshots. Its concurrency control mechanisms help manage simultaneous operations.

### Q10. What is the Delta transaction log?

It is the metadata log that records changes to a Delta table, including added and removed data files and table metadata changes.

### Q11. What is time travel in Delta Lake?

Time travel allows users to query earlier committed versions of a table, subject to retention and available data files.

### Q12. What is Parquet?

Parquet is a columnar file format optimized for analytical queries and efficient column-based data access.

### Q13. What is ORC?

ORC is a columnar storage format designed for efficient analytical processing, particularly in Hadoop and Hive environments.

### Q14. What is Avro?

Avro is a row-oriented schema-based serialization format commonly used for event messaging and data exchange.

### Q15. What is the difference between Avro and Parquet?

Avro is generally used for row-oriented serialization and event exchange. Parquet is optimized for columnar analytical storage.

### Q16. Why is Parquet suitable for analytics?

It stores data by column, supports compression and encoding, and allows engines to read only the required columns.

### Q17. What is Hadoop?

Hadoop is a distributed data ecosystem that traditionally includes HDFS for storage, YARN for resource management, and MapReduce for processing.

### Q18. What is HDFS?

HDFS is a distributed file system that stores large files across multiple machines and provides fault tolerance through mechanisms such as replication.

### Q19. What is the role of the NameNode?

The NameNode manages filesystem metadata, including file names, block locations, and directory information.

### Q20. What is the role of the DataNode?

DataNodes store actual data blocks and serve read and write operations.

### Q21. What is Hive?

Hive is a data warehouse infrastructure that provides SQL-based querying and metadata management for large datasets stored in distributed storage.

### Q22. What is the Hive Metastore?

It stores metadata about tables, columns, schemas, partitions, and storage locations.

### Q23. What is the difference between managed and external Hive tables?

Managed tables are controlled by Hive, while external tables refer to data managed outside Hive. Dropping an external table normally removes its metadata rather than the underlying data.

### Q24. Can Spark use HDFS?

Yes. Spark can read and write data stored in HDFS. It can also use other storage systems such as Amazon S3.

### Q25. Can Spark use Hive Metastore?

Yes. Spark can integrate with a Hive Metastore to access compatible table metadata.

### Q26. What is Apache Iceberg?

Apache Iceberg is an open table format designed for large analytical datasets. It supports snapshots, schema evolution, partition evolution, and transactional table operations.

### Q27. What is the difference between Iceberg and Parquet?

Iceberg is a table format that manages snapshots, metadata, and data files. Parquet is a columnar file format used to store the actual records.

### Q28. What is the difference between Iceberg and Delta Lake?

Both provide reliable table management and transactional operations for data lakes. They use different metadata architectures and have different ecosystem integrations.

### Q29. What is the medallion architecture?

It is a data lake organization pattern with Bronze, Silver, and Gold layers representing raw, cleaned, and business-ready data.

### Q30. How would you design a telecom data-processing pipeline?

I would ingest network events through Kafka, store raw events in object storage, use Structured Streaming for real-time metrics, and use PySpark for historical batch processing. I would manage curated tables using Delta Lake or Iceberg, store analytical data in Parquet, and expose business-ready data through Spark SQL or a warehouse for dashboards.

---

## 16. Quick Revision Cheat Sheet

| Technology | Remember |
|---|---|
| PySpark | Python API for Spark |
| Spark SQL | Structured distributed SQL processing |
| Structured Streaming | Continuous stream processing |
| Delta Lake | Transactional data lake storage layer |
| Parquet | Columnar file format |
| ORC | Columnar analytical file format |
| Avro | Row-oriented serialization format |
| Hadoop | Distributed data ecosystem |
| HDFS | Distributed file system |
| NameNode | Manages filesystem metadata |
| DataNode | Stores actual data blocks |
| YARN | Cluster resource management |
| MapReduce | Map and Reduce batch-processing model |
| Hive | Data warehouse and SQL infrastructure |
| Hive Metastore | Stores table metadata |
| Iceberg | Open table format |
| Time travel | Query historical table snapshots |
| Schema evolution | Manage compatible schema changes |
| Checkpointing | Recover streaming progress and state |
| Watermark | Manage late event processing |
| Bronze | Raw data |
| Silver | Cleaned data |
| Gold | Business-ready data |

### File format selection

```text
Need to serialize events?
          |
          v
         Avro

Need analytical column storage?
          |
          v
    Parquet / ORC

Need transactional data lake tables?
          |
          v
    Delta Lake / Iceberg
```

### Storage vs processing vs table management

| Category | Technologies |
|---|---|
| Processing engines | Spark, PySpark |
| SQL processing | Spark SQL, Hive |
| Streaming | Structured Streaming, Kafka |
| Distributed storage | HDFS, S3 |
| File formats | Parquet, ORC, Avro |
| Table formats | Delta Lake, Iceberg |
| Resource management | YARN, Kubernetes |

---

## 17. SDE-2 Interview Preparation Checklist

- [ ] Explain the role of PySpark.
- [ ] Understand PySpark DataFrame operations.
- [ ] Explain Spark SQL and Catalyst integration.
- [ ] Compare Pandas and PySpark.
- [ ] Explain Structured Streaming architecture.
- [ ] Understand Kafka-to-Spark integration.
- [ ] Explain event time vs processing time.
- [ ] Understand windowing and watermarking.
- [ ] Explain streaming checkpointing.
- [ ] Compare Append, Update, and Complete output modes.
- [ ] Explain Delta Lake architecture.
- [ ] Understand Delta transaction logs.
- [ ] Explain ACID operations in Delta Lake.
- [ ] Understand MERGE, UPDATE, and DELETE.
- [ ] Explain schema enforcement and evolution.
- [ ] Understand Delta time travel.
- [ ] Compare Parquet, ORC, and Avro.
- [ ] Explain columnar vs row-oriented storage.
- [ ] Explain Hadoop architecture.
- [ ] Understand HDFS NameNode and DataNode.
- [ ] Explain HDFS read/write operations.
- [ ] Compare HDFS and S3.
- [ ] Understand Hive and Hive Metastore.
- [ ] Compare Hive and Spark SQL.
- [ ] Explain Iceberg snapshots and metadata.
- [ ] Compare Iceberg and Delta Lake.
- [ ] Understand Bronze, Silver, and Gold layers.
- [ ] Design an end-to-end data-processing architecture.

**SDE-2 expectation:** You should be able to explain how data moves from Kafka or APIs into distributed storage, how Spark processes it in batch or streaming mode, how Parquet/Avro store the data, how Delta Lake or Iceberg manages reliable tables, and how Spark SQL or Hive makes the processed data available for analytics.
