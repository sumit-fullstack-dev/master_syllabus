# 11.1 Kafka Fundamentals

Apache Kafka is a distributed event streaming platform used to publish, store, process, and consume large volumes of events in real time.

It is commonly used in microservices architectures for asynchronous communication, event-driven systems, log aggregation, data pipelines, and real-time analytics.

Kafka is particularly useful when multiple independent services need to exchange information without directly depending on each other's availability.

## 1. Event-Driven Architecture

### What is Event-Driven Architecture?

Event-Driven Architecture (EDA) is a software architecture in which services communicate by producing and consuming events.

An event represents something that has already happened in a system.

Examples:

- OrderCreated
- PaymentCompleted
- InventoryReserved
- CustomerRegistered
- ControlUpdated
- NotificationSent

Instead of one service directly calling another service, it publishes an event to a message broker. Other services subscribe to the event and react independently.

### Traditional synchronous architecture

Suppose Order Service needs to communicate with Payment Service and Notification Service.

```text
              Order Service
                    |
          +---------+---------+
          |                   |
          v                   v
     Payment Service    Notification Service
```

Problems:

- Order Service depends on downstream services.
- If a downstream service is unavailable, the request may fail.
- Multiple synchronous calls increase latency.
- Services become more tightly coupled.

### Event-driven architecture using Kafka

```text
              Order Service
                    |
                    | OrderCreated
                    v
                  Kafka
                    |
          +---------+---------+
          |                   |
          v                   v
     Payment Service    Notification Service
          |                   |
          v                   v
     Process Payment     Send Notification
```

Order Service publishes an event without waiting for every consumer to complete its processing.

### Important concepts

**Producer:** Creates and publishes events.

**Consumer:** Reads and processes events.

**Event:** A record describing something that happened.

**Message Broker:** Receives and distributes messages between producers and consumers.

**Topic:** A named stream where events are stored.

### Example

When an order is created:

1. Order Service saves the order.
2. Order Service publishes `OrderCreated`.
3. Kafka stores the event.
4. Payment Service consumes the event.
5. Notification Service consumes the same event.
6. Analytics Service may also consume it.

Each consumer performs its own business operation.

### Advantages

- Loose coupling.
- Asynchronous communication.
- Better scalability.
- Independent service deployment.
- Multiple consumers can process the same event.
- Temporary consumer failures do not necessarily cause event loss.
- Supports real-time data processing.

### Disadvantages

- Eventual consistency.
- Duplicate message handling.
- More complex debugging.
- Event schema evolution.
- Message ordering considerations.
- Additional infrastructure and monitoring.

**Interview answer:**

Event-Driven Architecture allows services to communicate through events instead of depending on direct synchronous calls. In my microservices architecture, I can publish an event such as `ControlUpdated` to Kafka, and independent services such as Audit, Notification, and Reporting can consume it.

---

## 2. Kafka Architecture

### What is Apache Kafka?

Apache Kafka is a distributed event streaming platform designed to handle high-throughput, fault-tolerant, and scalable event processing.

Kafka stores events in topics and distributes them across multiple brokers.

### High-level architecture

```text
                 Producers
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Producer  Producer   Producer
          |          |          |
          +----------+----------+
                     |
                     v
              Kafka Cluster
          +----------+----------+
          |          |          |
          v          v          v
       Broker 1   Broker 2   Broker 3
          |          |          |
          +----------+----------+
                     |
                     v
                 Consumers
          +----------+----------+
          |          |          |
          v          v          v
       Consumer  Consumer   Consumer
```

A Kafka cluster consists of multiple brokers working together.

Each topic is divided into partitions, which are distributed across brokers.

### Main Kafka components

| Component | Responsibility |
|---|---|
| Producer | Publishes events |
| Consumer | Reads events |
| Broker | Stores and serves events |
| Cluster | Group of Kafka brokers |
| Topic | Logical event stream |
| Partition | Ordered, distributed log |
| Offset | Position of a record in a partition |
| Consumer Group | Group of consumers sharing processing |
| Replication | Copies partitions for fault tolerance |
| Leader | Handles partition reads and writes |
| Follower | Replicates the leader's data |
| ISR | In-Sync Replicas |

### Example

Consider an e-commerce platform:

```text
Order Service
     |
     | OrderCreated
     v
    Kafka
     |
     +------------------+
     |                  |
     v                  v
Payment Service    Notification Service
     |                  |
     v                  v
Process Payment    Send Email
```

Kafka acts as the communication layer between services.

---

## 3. Broker

### What is a Kafka Broker?

A Kafka Broker is a Kafka server responsible for storing and serving event records.

A Kafka cluster normally contains multiple brokers.

Each broker manages some partitions belonging to different topics.

### Example

Suppose a Kafka cluster contains three brokers:

```text
          Kafka Cluster
       +--------+--------+
       |        |        |
       v        v        v
    Broker 1 Broker 2 Broker 3
       |        |        |
       v        v        v
     Orders   Orders   Orders
     P0       P1       P2
```

Here:

- Broker 1 stores partition 0.
- Broker 2 stores partition 1.
- Broker 3 stores partition 2.

This is a simplified example; each broker can host many partitions from multiple topics.

### Broker responsibilities

- Store partition data.
- Accept producer requests.
- Serve consumer fetch requests.
- Replicate partition data.
- Participate in cluster coordination.
- Handle leader and follower responsibilities.

### Broker ID

Every broker has a unique ID within its Kafka cluster.

Example:

```properties
broker.id=1
```

In KRaft deployments, broker roles and node IDs are configured according to the deployment topology.

### Why multiple brokers?

Multiple brokers provide:

- Horizontal scalability.
- Partition distribution.
- Fault tolerance through replication.
- Parallel data processing.
- Higher aggregate throughput.

**Interview answer:**

A broker is an individual Kafka server. A Kafka cluster consists of multiple brokers, and each broker stores and serves one or more topic partitions.

---

## 4. Topic

### What is a Kafka Topic?

A topic is a logical category or named stream in which Kafka stores events.

Producers publish events to topics, and consumers subscribe to topics.

Examples:

```text
order-events
payment-events
inventory-events
customer-events
notification-events
control-events
audit-events
```

### Example

Order Service publishes order events:

```text
Topic: order-events

OrderCreated
OrderUpdated
OrderCancelled
OrderCompleted
```

Consumers subscribe to the topic and process relevant records.

### Topic architecture

```text
              Order Service
                    |
                    v
               order-events
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Payment  Notification Analytics
       Service    Service     Service
```

Multiple consumer groups can independently subscribe to the same topic.

### Topic configuration

Example:

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic order-events \
  --partitions 3 \
  --replication-factor 3
```

This creates a topic with:

- Three partitions.
- Replication factor of three.

### Important topic configurations

| Configuration | Meaning |
|---|---|
| `partitions` | Number of partitions |
| `replication.factor` | Number of copies of each partition |
| `retention.ms` | How long records are retained |
| `retention.bytes` | Storage retention limit |
| `cleanup.policy` | `delete` or `compact` |
| `min.insync.replicas` | Minimum ISR count required for certain writes |
| `max.message.bytes` | Maximum accepted record batch size, subject to related limits |

### Topic retention

Kafka does not normally delete a message immediately after a consumer reads it.

Messages are retained according to topic retention policies.

For example:

```properties
retention.ms=604800000
```

This represents seven days.

Consumers can replay retained events by resetting their offsets.

### Delete vs Compact

**Delete policy**

Records are removed based on retention time or size.

**Compact policy**

Kafka retains the latest value for each key over time, subject to compaction rules.

Example:

```text
Key: customer-101

CustomerUpdated -> Address A
CustomerUpdated -> Address B
CustomerUpdated -> Address C
```

After compaction, the latest value for the key is retained, although compaction is asynchronous and older records may remain temporarily.

**When to use?**

- Delete: event streams with time-based retention.
- Compact: state-oriented topics where the latest value per key matters.

---

## 5. Partition

### What is a Kafka Partition?

A partition is an ordered, append-only log within a Kafka topic.

A topic is divided into partitions to distribute data across brokers and allow parallel processing.

### Why partitions are required

Suppose one topic contains millions of events.

Storing and processing all events through one partition can limit throughput.

Kafka divides the topic into multiple partitions so that records can be distributed across brokers.

### Example

Topic: `order-events`

Number of partitions: 3.

```text
              order-events
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Partition  Partition  Partition
          0         1         2
          |         |         |
          v         v         v
        Broker 1  Broker 2  Broker 3
```

### How does Kafka choose a partition?

Common approaches:

**1. Key-based partitioning**

When a record has a key, the producer's partitioner generally uses the key to select a partition.

Example:

```text
Key: customer-101
Key: customer-101
Key: customer-101
```

Records with the same key are normally routed to the same partition when the partition count and partitioning strategy remain unchanged.

This helps preserve ordering for that key.

**2. Round-robin or sticky partitioning**

When no key is provided, the producer can distribute records using an appropriate partitioning strategy.

Kafka's default producer partitioner uses sticky behavior for records without keys, rather than necessarily selecting a different partition for every record.

**3. Custom partitioner**

A custom partitioner can implement business-specific routing rules.

### Partition ordering

Kafka guarantees record order within a single partition.

Kafka does not guarantee total ordering across all partitions in a topic.

Example:

```text
Partition 0:
Offset 0 -> Order A
Offset 1 -> Order B
Offset 2 -> Order C

Partition 1:
Offset 0 -> Order D
Offset 1 -> Order E
```

Records in Partition 0 are ordered relative to each other. There is no guaranteed global order between Partition 0 and Partition 1.

### Partition count and parallelism

Suppose:

```text
Topic partitions = 3
Consumer group members = 3
```

Each consumer can be assigned one partition.

```text
Partition 0 -> Consumer 1
Partition 1 -> Consumer 2
Partition 2 -> Consumer 3
```

If there are five consumers in the same group:

```text
Partition 0 -> Consumer 1
Partition 1 -> Consumer 2
Partition 2 -> Consumer 3

Consumer 4 -> Idle
Consumer 5 -> Idle
```

For a conventional consumer group, one partition is assigned to at most one consumer in that group at a time.

### Important considerations

- More partitions can increase parallelism.
- More partitions increase broker metadata and operational overhead.
- Ordering is only guaranteed within a partition.
- Partition count affects key-based routing.
- Increasing partition count can change where a key is routed.
- Consumer parallelism is constrained by partition assignment.

**Interview answer:**

A partition is an ordered log within a Kafka topic. Kafka distributes partitions across brokers to improve scalability and parallel processing. If ordering is required for a business entity, I use that entity's ID as the message key.

---

## 6. Offset

### What is an Offset?

An offset is the position of a record within a particular Kafka partition.

Kafka assigns an offset to each record in a partition.

Offsets are partition-specific, not globally unique across a topic.

### Example

```text
Topic: order-events
Partition: 0

Offset 0 -> OrderCreated
Offset 1 -> OrderUpdated
Offset 2 -> OrderCancelled
Offset 3 -> OrderCompleted
```

A consumer uses offsets to track its progress.

### Consumer offset

Suppose a consumer has processed records through offset 5.

Its committed position represents where it should resume reading.

Kafka distinguishes the last processed record from the committed next position, so it is important not to treat a committed offset as universally meaning "the last successfully processed record."

### Example

```text
Partition 0:

0  -> Processed
1  -> Processed
2  -> Processed
3  -> Processed
4  -> Processed
5  -> Processed
6  -> Pending
7  -> Pending
```

The consumer's committed position may be 6, meaning the next record to read is offset 6.

### Offset management

Kafka supports:

**1. Automatic offset commit**

Kafka periodically commits consumer progress based on configuration.

```properties
enable.auto.commit=true
```

**2. Manual offset commit**

The application explicitly commits progress after processing records.

```properties
enable.auto.commit=false
```

Example:

```java
@KafkaListener(
    topics = "order-events",
    groupId = "payment-group"
)
public void consume(
    String message,
    Acknowledgment acknowledgment
) {
    processMessage(message);

    acknowledgment.acknowledge();
}
```

For this example, the listener container must be configured with a compatible manual acknowledgment mode.

### Why offset management matters

Suppose a consumer:

1. Reads an event.
2. Processes the payment.
3. Crashes before committing the offset.

When it restarts, Kafka may deliver the same event again.

Therefore, consumers should be idempotent.

### Offset reset strategies

Common values:

| Strategy | Meaning |
|---|---|
| `earliest` | Start from the earliest available retained record when no valid committed offset exists |
| `latest` | Start from the end when no valid committed offset exists |
| `none` | Throw an error if no valid committed offset exists |

Example:

```properties
auto.offset.reset=earliest
```

This setting does not normally override an existing valid committed offset.

---

## 7. Producer

### What is a Kafka Producer?

A producer is an application or service that publishes records to Kafka topics.

Example:

Order Service publishes an `OrderCreated` event to the `order-events` topic.

### Producer architecture

```text
             Order Service
                   |
                   v
              Kafka Producer
                   |
             Serialize Data
                   |
              Select Topic
                   |
             Select Partition
                   |
                   v
                Broker
```

### Producer responsibilities

- Create messages.
- Choose a topic.
- Select a partition.
- Serialize keys and values.
- Send records to Kafka.
- Handle acknowledgments.
- Retry eligible failures.

### Example event

```json
{
  "eventId": "EVT-101",
  "orderId": 101,
  "customerId": 5001,
  "status": "CREATED"
}
```

### Kafka producer using Java

```java
Properties props = new Properties();

props.put(
    ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
    "localhost:9092"
);

props.put(
    ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

props.put(
    ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

KafkaProducer<String, String> producer =
    new KafkaProducer<>(props);

ProducerRecord<String, String> record =
    new ProducerRecord<>(
        "order-events",
        "order-101",
        "{\"orderId\":101,\"status\":\"CREATED\"}"
    );

producer.send(record);

producer.close();
```

### Important producer configurations

| Configuration | Purpose |
|---|---|
| `bootstrap.servers` | Initial broker addresses |
| `key.serializer` | Key serialization |
| `value.serializer` | Value serialization |
| `acks` | Required broker acknowledgment |
| `retries` | Retry behavior for eligible failures |
| `enable.idempotence` | Prevent duplicate log entries caused by producer retries |
| `batch.size` | Batch size in bytes |
| `linger.ms` | Time to wait for additional records before sending a batch |
| `compression.type` | Compression algorithm |
| `delivery.timeout.ms` | Overall delivery time limit |

### Producer acknowledgment modes

**acks=0**

Producer does not wait for broker acknowledgment.

- Lower acknowledgment overhead.
- Higher risk of losing records if delivery fails.

**acks=1**

Leader acknowledges after the record is written to its local log.

- Better reliability than `acks=0`.
- The record may still be lost if the leader fails before replication and a new leader is elected without that record.

**acks=all**

Leader waits for acknowledgment from all replicas currently in the ISR.

- Stronger durability.
- Commonly used for important business events.
- Works with appropriate replication and `min.insync.replicas` configuration.

### Producer idempotence

```properties
enable.idempotence=true
```

Producer idempotence prevents duplicate records in Kafka caused by producer retries within the producer's supported session and protocol guarantees.

It does not automatically prevent duplicate business operations across independent application restarts or downstream systems.

**Interview answer:**

A producer publishes records to Kafka topics. It serializes the message, selects a partition, and sends the record to the broker. For important business events, I consider idempotent production and `acks=all` with an appropriate minimum ISR configuration.

---

## 8. Consumer

### What is a Kafka Consumer?

A consumer is an application that subscribes to Kafka topics and reads records.

Example:

Payment Service consumes `OrderCreated` events and processes payments.

### Consumer architecture

```text
                  Kafka
                    |
                    v
                Consumer
                    |
              Poll Records
                    |
                    v
             Deserialize Data
                    |
                    v
              Business Logic
                    |
                    v
             Commit Offset
```

### Consumer responsibilities

- Subscribe to topics.
- Poll records.
- Deserialize data.
- Process business operations.
- Manage offsets.
- Handle processing failures.
- Participate in consumer group coordination.

### Java consumer example

```java
Properties props = new Properties();

props.put(
    ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,
    "localhost:9092"
);

props.put(
    ConsumerConfig.GROUP_ID_CONFIG,
    "payment-group"
);

props.put(
    ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
    StringDeserializer.class.getName()
);

props.put(
    ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
    StringDeserializer.class.getName()
);

KafkaConsumer<String, String> consumer =
    new KafkaConsumer<>(props);

consumer.subscribe(
    Collections.singletonList("order-events")
);

try {
    while (true) {
        ConsumerRecords<String, String> records =
            consumer.poll(Duration.ofMillis(100));

        for (ConsumerRecord<String, String> record : records) {
            System.out.println(record.value());
        }
    }
} finally {
    consumer.close();
}
```

This is a simplified illustration. A production consumer also needs appropriate offset management, exception handling, graceful shutdown, and processing safeguards.

### Important consumer configurations

| Configuration | Purpose |
|---|---|
| `group.id` | Consumer group identity |
| `auto.offset.reset` | Initial offset behavior |
| `enable.auto.commit` | Automatic offset commits |
| `max.poll.records` | Maximum records returned by one poll |
| `max.poll.interval.ms` | Maximum allowed interval between polls before the consumer may be considered failed |
| `session.timeout.ms` | Session failure detection configuration |
| `heartbeat.interval.ms` | Heartbeat frequency |
| `fetch.min.bytes` | Minimum data desired for a fetch |
| `fetch.max.wait.ms` | Maximum wait for fetch data |

### Consumer processing models

**1. At-most-once**

A record is committed before processing.

If processing fails after committing, the record may not be processed again.

**2. At-least-once**

A record is committed after successful processing.

If the consumer crashes after processing but before committing, the record may be delivered again.

**3. Exactly-once**

Kafka supports transactional processing for specific Kafka-to-Kafka workflows. Exactly-once behavior across an external database or third-party API requires additional coordination, idempotency, or transaction design.

---

## 9. Consumer Group

### What is a Consumer Group?

A consumer group is a group of consumers that work together to consume records from one or more topics.

Kafka distributes topic partitions among consumers in the same group.

Each partition is assigned to at most one consumer in a particular group at a time.

### Example

Topic: `order-events`

Partitions: 3

Consumer group: `payment-group`

```text
             order-events
            /      |      \
           v       v       v
      Partition Partition Partition
          0        1        2
          |        |        |
          v        v        v
      Consumer Consumer Consumer
          1        2        3
```

All three consumers belong to the same group.

Each consumes a different partition.

### What happens when there are more consumers than partitions?

Suppose:

```text
Partitions = 3
Consumers = 5
```

```text
Partition 0 -> Consumer 1
Partition 1 -> Consumer 2
Partition 2 -> Consumer 3

Consumer 4 -> Idle
Consumer 5 -> Idle
```

A consumer group cannot gain more active partition-level parallelism than the number of assigned partitions.

### What happens when a consumer crashes?

Suppose Consumer 2 crashes.

Kafka detects the failure and reassigns its partition to another consumer in the same group.

```text
Before failure:

P0 -> C1
P1 -> C2
P2 -> C3

After C2 failure:

P0 -> C1
P1 -> C3
P2 -> C3
```

The exact reassignment depends on the group assignment strategy and remaining consumers.

### Multiple consumer groups

Different consumer groups can independently consume the same topic.

```text
                 order-events
                       |
           +-----------+-----------+
           |                       |
           v                       v
      payment-group          analytics-group
           |                       |
           v                       v
     Payment Service         Analytics Service
```

Each group maintains its own offsets.

This means Payment Service can consume an event without preventing Analytics Service from consuming the same event.

### Important concepts

- Consumer group ID.
- Partition assignment.
- Consumer group coordinator.
- Rebalancing.
- Group membership.
- Committed offsets.
- Consumer lag.

**Interview answer:**

A consumer group allows multiple consumer instances to process a topic in parallel. Kafka assigns partitions among consumers within the group. Different consumer groups independently consume the same topic using separate offsets.

---

## 10. Replication Factor

### What is Replication Factor?

Replication factor defines how many copies of each topic partition Kafka maintains across brokers.

Replication improves fault tolerance and availability.

### Example

Suppose:

```text
Replication Factor = 3
```

Each partition has three replicas:

- One leader.
- Two followers.

### Architecture

```text
             Partition 0
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Broker 1 Broker 2 Broker 3
       Leader   Follower Follower
```

The followers replicate the leader's records.

### Why replication is important

Suppose Broker 1 fails.

If a healthy replica exists and meets the required election conditions, Kafka can elect a new leader.

```text
Before failure:

Broker 1 -> Leader
Broker 2 -> Follower
Broker 3 -> Follower

After failure:

Broker 1 -> Failed
Broker 2 -> New Leader
Broker 3 -> Follower
```

The partition can continue operating after leader election, subject to the cluster's replication and availability configuration.

### Replication factor configuration

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic order-events \
  --partitions 3 \
  --replication-factor 3
```

### Important considerations

- Replication factor cannot exceed the number of brokers available for placement.
- Replication increases storage requirements.
- Replication provides fault tolerance.
- A higher replication factor does not automatically guarantee zero data loss.
- Durability also depends on producer acknowledgments, ISR, and minimum ISR settings.

**Interview answer:**

Replication factor defines the number of copies of each partition. For example, a replication factor of three means each partition has three replicas distributed across brokers, improving fault tolerance.

---

## 11. Leader and Follower

### What is a Leader Replica?

Each replicated partition has one leader replica.

The leader handles producer writes and serves consumer reads under the normal replication model.

### What is a Follower Replica?

Follower replicas continuously fetch data from the leader to maintain replicated copies.

They help provide fault tolerance and can become leaders if the current leader fails and they are eligible for election.

### Example

```text
             Topic: order-events
                Partition 0

          +----------+----------+
          |          |          |
          v          v          v
       Broker 1  Broker 2  Broker 3
        Leader   Follower  Follower
          |          |          |
          +----------+----------+
               Replication
```

### What happens when the leader fails?

Suppose Broker 1 is the leader.

If Broker 1 fails:

1. Kafka detects the failure.
2. The controller coordinates leader election.
3. An eligible replica is selected.
4. The new leader serves requests.
5. Other replicas follow the new leader.

### Important point

Kafka's controller manages partition leadership and cluster metadata.

The exact controller implementation depends on the cluster architecture:

- ZooKeeper-based clusters use ZooKeeper for coordination.
- KRaft clusters use Kafka's built-in metadata quorum.

### Leader vs Follower

| Feature | Leader | Follower |
|---|---|---|
| Normal producer writes | Handles | Replicates |
| Normal consumer reads | Serves | Normally does not serve standard reads |
| Replication | Source of records | Fetches records |
| Failure handling | Can be replaced | May become new leader |
| Number per partition | One | Zero or more |

---

## 12. ISR (In-Sync Replicas)

### What is ISR?

ISR stands for In-Sync Replicas.

It is the set of replicas that are sufficiently caught up with the partition leader according to Kafka's replication rules.

The ISR normally includes the leader and eligible follower replicas.

### Example

Suppose replication factor is three:

```text
Partition 0:

Broker 1 -> Leader
Broker 2 -> Follower
Broker 3 -> Follower
```

Initially:

```text
ISR = [Broker 1, Broker 2, Broker 3]
```

Suppose Broker 3 becomes too far behind.

```text
ISR = [Broker 1, Broker 2]
```

Broker 3 is no longer in the ISR.

### Why ISR matters

ISR is important for:

- Data durability.
- Leader election.
- Producer acknowledgments.
- Availability decisions.

### `acks=all` and ISR

When a producer uses:

```properties
acks=all
```

The leader waits for acknowledgment from all current ISR replicas before acknowledging the write.

However, `acks=all` alone does not guarantee that a write will be rejected when ISR becomes too small.

For that, configure `min.insync.replicas`.

### Example configuration

```properties
replication.factor=3
min.insync.replicas=2
```

With producer configuration:

```properties
acks=all
enable.idempotence=true
```

The write requires at least two in-sync replicas.

If the ISR falls below two, the write is rejected rather than being acknowledged with insufficient replication.

### Example scenario

| ISR count | Result with `min.insync.replicas=2` and `acks=all` |
|---|---|
| 3 | Writes can be accepted |
| 2 | Writes can be accepted |
| 1 | Writes are rejected |

This improves durability but can reduce write availability during replica failures.

### ISR vs Replication Factor

| Replication Factor | ISR |
|---|---|
| Configured number of replicas | Replicas currently in sync |
| Defines desired replica count | Defines current eligible in-sync set |
| Usually stable | Can change dynamically |
| Includes replicas that may fall behind | Excludes replicas that are too far behind |

**Interview answer:**

ISR is the set of replicas that are sufficiently synchronized with the leader. When using `acks=all` with `min.insync.replicas`, Kafka can reject writes if the number of in-sync replicas falls below the configured minimum.

---

## 13. ZooKeeper Legacy Architecture

### What is ZooKeeper?

Apache ZooKeeper is a distributed coordination service.

Older Kafka architectures used ZooKeeper to manage cluster metadata and coordination.

ZooKeeper was responsible for coordinating information such as:

- Broker registration.
- Controller election.
- Cluster metadata.
- Partition leadership information.
- Broker membership and failure detection.

### Legacy Kafka architecture

```text
                 Kafka Producers
                       |
                       v
                 Kafka Brokers
                /      |      \
               v       v       v
           Broker 1 Broker 2 Broker 3
                \      |      /
                 \     |     /
                  v    v    v
                  ZooKeeper
```

### ZooKeeper responsibilities

**1. Broker registration**

Kafka brokers registered their presence with ZooKeeper.

**2. Controller election**

ZooKeeper helped coordinate the election of a Kafka controller.

**3. Cluster metadata**

ZooKeeper stored cluster metadata used by brokers.

**4. Failure detection**

Broker membership and session information helped detect failures.

### Limitations of the ZooKeeper architecture

- Additional infrastructure to operate.
- Separate coordination system.
- More complex cluster deployment.
- Metadata management split across Kafka and ZooKeeper.
- Additional operational and maintenance overhead.

### Important historical point

ZooKeeper is a legacy Kafka architecture.

New Kafka deployments should generally use KRaft rather than starting with ZooKeeper mode.

ZooKeeper-based Kafka clusters have been deprecated in newer Kafka releases, and support has been removed in Kafka 4.0.

---

## 14. KRaft Architecture

### What is KRaft?

KRaft stands for Kafka Raft Metadata mode.

It is Kafka's built-in metadata management and consensus architecture.

KRaft removes the external ZooKeeper dependency by using a Raft-based metadata quorum.

### Why was KRaft introduced?

The older architecture depended on ZooKeeper for cluster coordination.

KRaft moves metadata management into Kafka itself.

Benefits include:

- No external ZooKeeper dependency.
- Simplified architecture.
- Improved metadata scalability.
- Better metadata management.
- Faster and more predictable metadata recovery in many scenarios.
- Unified operational model.

### KRaft architecture

```text
                 Kafka Cluster
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Broker 1     Broker 2     Broker 3
          |            |            |
          +------------+------------+
                       |
                       v
                Metadata Quorum
                       |
                +------+------+
                |             |
                v             v
           Controller     Controller
              Leader       Followers
```

This is a conceptual view. In production, controller and broker roles can be deployed together or separately depending on the cluster design.

### KRaft roles

**1. Broker**

- Stores topic partitions.
- Handles producer requests.
- Serves consumer requests.
- Replicates partition data.

**2. Controller**

- Manages cluster metadata.
- Coordinates partition leadership.
- Manages broker membership.
- Handles metadata changes.

**3. Controller Quorum**

Multiple controller nodes maintain a replicated metadata log using the Raft consensus protocol.

One controller is the active leader, while other controllers maintain replicated metadata state.

### KRaft metadata

Kafka stores cluster metadata in an internal metadata log.

Metadata changes are replicated among the controller quorum.

Examples:

- Broker registration.
- Topic creation.
- Partition changes.
- Leader assignments.
- Configuration updates.

### KRaft vs ZooKeeper

| Feature | ZooKeeper Architecture | KRaft Architecture |
|---|---|---|
| Coordination | External ZooKeeper | Built into Kafka |
| Metadata storage | ZooKeeper and Kafka | Kafka metadata log |
| Consensus | ZooKeeper coordination | Raft-based quorum |
| Deployment | Kafka + ZooKeeper | Kafka nodes |
| Controller election | ZooKeeper-based | KRaft quorum |
| Operational complexity | Higher | Simplified |
| New deployments | Legacy | Recommended architecture |

### Important distinction

KRaft replaces ZooKeeper for Kafka metadata management.

It does not remove Kafka's broker-based data replication or topic partitions.

**Interview answer:**

KRaft is Kafka's built-in metadata management architecture based on the Raft consensus protocol. It removes the external ZooKeeper dependency and uses a controller quorum to manage cluster metadata, broker membership, and partition leadership.

---

# 15. Complete Kafka Event Flow

Let's understand how an event moves through Kafka.

Suppose Order Service publishes an order creation event.

### Step 1: Producer creates an event

```json
{
  "eventId": "EVT-101",
  "orderId": 101,
  "customerId": 5001,
  "status": "CREATED"
}
```

### Step 2: Producer publishes the event

The producer sends the record to:

```text
Topic: order-events
Key: order-101
```

### Step 3: Kafka selects a partition

Kafka's partitioner uses the key to select the destination partition.

### Step 4: Broker stores the event

The partition leader appends the record to its log.

### Step 5: Followers replicate the event

Follower replicas fetch the leader's data.

### Step 6: Producer receives acknowledgment

The producer receives an acknowledgment according to the configured `acks` policy.

### Step 7: Consumer reads the event

Payment Service subscribes to `order-events`.

### Step 8: Consumer processes the event

Payment Service executes its business logic.

### Step 9: Consumer commits its offset

After successful processing, the consumer commits progress according to its offset management configuration.

### Complete flow

```text
                  Order Service
                       |
                       v
                    Producer
                       |
                       v
                 order-events
                       |
                       v
                 Partition 0
                       |
               +-------+-------+
               |               |
               v               v
          Leader Broker    Follower Broker
               |
               v
           Kafka Consumer
               |
               v
          Payment Service
               |
               v
          Process Payment
               |
               v
          Commit Offset
```

---

# 16. Kafka Commands for Practical Learning

Assuming Kafka is running locally with a broker accessible at `localhost:9092`:

### Create a topic

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic order-events \
  --partitions 3 \
  --replication-factor 1
```

For a single-broker local environment, replication factor one is appropriate.

### List topics

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --list
```

### Describe a topic

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --topic order-events
```

### Start a producer

```bash
kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic order-events
```

Enter sample messages:

```json
{"orderId":101,"status":"CREATED"}
{"orderId":102,"status":"CREATED"}
{"orderId":103,"status":"CREATED"}
```

### Start a consumer

```bash
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic order-events \
  --from-beginning
```

### Start a consumer with a group

```bash
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic order-events \
  --group payment-group
```

### Describe consumer groups

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group payment-group
```

### Delete a topic

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --delete \
  --topic order-events
```

Command names and script paths can vary depending on the Kafka distribution and installation method.

---

# 17. Important Kafka Concepts: Quick Comparison

| Concept | Explanation |
|---|---|
| Kafka | Distributed event streaming platform |
| Broker | Individual Kafka server |
| Cluster | Collection of Kafka brokers |
| Topic | Named event stream |
| Partition | Ordered log within a topic |
| Offset | Record position within a partition |
| Producer | Publishes records |
| Consumer | Reads records |
| Consumer Group | Consumers sharing partition processing |
| Replication Factor | Number of partition replicas |
| Leader | Replica handling normal reads and writes |
| Follower | Replica that copies leader data |
| ISR | Set of sufficiently synchronized replicas |
| ZooKeeper | Legacy Kafka coordination architecture |
| KRaft | Built-in Kafka metadata consensus architecture |

---

# 18. Interview Questions and Answers

### Q1. What is Apache Kafka?

Apache Kafka is a distributed event streaming platform used for asynchronous communication, event storage, real-time processing, and data integration.

### Q2. What is the difference between Kafka and a traditional message queue?

Kafka stores events in partitioned logs with configurable retention. Consumers track their own offsets and can replay retained records. Traditional queues often remove messages after acknowledgment, although exact behavior depends on the messaging system.

### Q3. What is a broker?

A broker is an individual Kafka server responsible for storing and serving topic partitions.

### Q4. What is a topic?

A topic is a logical stream where producers publish records and consumers subscribe to them.

### Q5. What is a partition?

A partition is an ordered, append-only log inside a topic. Partitions enable distributed storage and parallel processing.

### Q6. Does Kafka guarantee ordering?

Kafka guarantees ordering within a partition, not across all partitions in a topic.

### Q7. How do you maintain ordering for a customer or order?

Use the customer ID or order ID as the Kafka message key so related records are routed to the same partition.

### Q8. What is an offset?

An offset identifies a record's position within a specific partition. Consumers use offsets to track their progress.

### Q9. What happens if a consumer crashes before committing its offset?

Kafka may deliver the record again after reassignment or restart. Therefore, consumers should support idempotent processing.

### Q10. What is a consumer group?

A consumer group consists of multiple consumers sharing the processing of topic partitions. Each group maintains its own offsets.

### Q11. Can two consumers in the same group read the same partition simultaneously?

Under the standard consumer-group assignment model, a partition is assigned to at most one consumer in that group at a time.

### Q12. Can multiple consumer groups consume the same topic?

Yes. Each group maintains independent offsets and can process the same records separately.

### Q13. What happens when consumers are more than partitions?

Some consumers remain idle because each partition can be assigned to only one consumer in the same group at a time.

### Q14. What is replication factor?

Replication factor specifies how many copies of each partition Kafka maintains across brokers.

### Q15. What is the difference between leader and follower?

The leader handles normal producer writes and consumer reads. Followers replicate the leader's data and may become leaders after failure.

### Q16. What is ISR?

ISR is the set of replicas that are sufficiently synchronized with the partition leader.

### Q17. What is the relationship between `acks=all` and `min.insync.replicas`?

`acks=all` requests acknowledgment from all current ISR replicas. `min.insync.replicas` defines the minimum number of ISR replicas required for the write to be accepted.

### Q18. What happens if the leader broker fails?

Kafka elects an eligible replica as the new leader, provided the cluster has an eligible replica and its election configuration allows it.

### Q19. What is the difference between ZooKeeper and KRaft?

ZooKeeper was used by legacy Kafka deployments for coordination and metadata management. KRaft uses Kafka's built-in Raft-based metadata quorum and removes the external ZooKeeper dependency.

### Q20. Does Kafka delete a message after a consumer reads it?

No. Kafka retains records according to topic retention and cleanup policies. Consumers track their progress using offsets.

### Q21. What is the difference between producer idempotence and consumer idempotence?

Producer idempotence prevents duplicate records caused by supported producer retries. Consumer idempotence prevents duplicate business effects when a message is delivered more than once.

### Q22. What is consumer lag?

Consumer lag is the difference between the latest available position in a partition and the consumer group's committed or consumed position, depending on the metric definition.

### Q23. Why do we need multiple partitions?

Partitions allow Kafka to distribute data across brokers and enable parallel processing by consumers.

### Q24. What is the difference between a topic and a partition?

A topic is a logical stream. A partition is one ordered log that makes up that stream.

### Q25. Can Kafka guarantee exactly-once processing?

Kafka supports exactly-once semantics for certain transactional Kafka workflows. End-to-end exactly-once business effects involving external databases or APIs require additional transactional or idempotency mechanisms.

---

# 19. Quick Revision Cheat Sheet

- Kafka is a distributed event streaming platform.
- Producers publish records.
- Consumers read records.
- Brokers store and serve records.
- Topics organize records logically.
- Partitions distribute topic data.
- Offsets identify record positions.
- Consumer groups provide parallel processing.
- Different consumer groups can independently read the same topic.
- Replication provides fault tolerance.
- Leaders handle normal partition reads and writes.
- Followers replicate leaders.
- ISR contains sufficiently synchronized replicas.
- `acks=all` waits for current ISR acknowledgment.
- `min.insync.replicas` controls the minimum required ISR size for writes.
- Ordering is guaranteed only within a partition.
- Message keys help route related records to the same partition.
- Kafka retains messages independently of consumer progress.
- ZooKeeper is the legacy coordination architecture.
- KRaft is the modern built-in metadata quorum architecture.

---

# 20. SDE-2 Practical Checklist

You should be able to explain and implement:

- [ ] Explain event-driven architecture with a microservices example.
- [ ] Draw Kafka cluster architecture.
- [ ] Explain brokers, topics, and partitions.
- [ ] Explain how a producer selects a partition.
- [ ] Explain key-based partitioning and ordering.
- [ ] Explain offsets and offset commits.
- [ ] Implement Kafka producers and consumers in Java.
- [ ] Implement Kafka producers and consumers using Spring Boot.
- [ ] Explain consumer groups and partition assignment.
- [ ] Explain consumer rebalancing.
- [ ] Explain replication factor and leader election.
- [ ] Explain follower replication and ISR.
- [ ] Configure `acks`, `min.insync.replicas`, and producer idempotence.
- [ ] Explain automatic versus manual offset commits.
- [ ] Explain at-most-once and at-least-once processing.
- [ ] Explain Kafka retention and log compaction.
- [ ] Explain ZooKeeper legacy architecture.
- [ ] Explain KRaft controller quorum.
- [ ] Monitor consumer lag.
- [ ] Explain how Kafka supports independent microservice communication.

**Most important interview takeaway:** Kafka provides scalable and fault-tolerant event streaming through brokers, topics, partitions, replication, and consumer groups. To use it effectively in microservices, understand partition ordering, offset management, consumer-group behavior, replication, and failure handling.

# 11.2 Kafka Producer Engineering

## 1. What Is a Kafka Producer?

A Kafka Producer is a client application that publishes records (messages) to Kafka topics.

For example, in an enterprise telecom platform:

- A Network Monitoring Service detects a network alarm.
- The service publishes an `AlarmCreated` event to Kafka.
- Kafka stores the event in a topic.
- Consumer services process the alarm asynchronously.

A producer is responsible for:
- Creating messages.
- Selecting the destination topic.
- Selecting a partition.
- Serializing message keys and values.
- Batching messages.
- Compressing batches.
- Sending records to Kafka brokers.
- Handling acknowledgments, retries, and failures.

### Producer publishing flow

```text
Application
    |
    v
Kafka Producer API
    |
    v
Serialization
    |
    v
Partition Selection
    |
    v
Record Accumulator
(Batching + Compression)
    |
    v
Sender Thread
    |
    v
Kafka Broker
    |
    v
Topic Partition
    |
    v
Acknowledgment
    |
    v
Application Callback
```

The producer does not necessarily send every message immediately. It can collect multiple records into batches before sending them.

---

## 2. Producer Configuration

Kafka producer configuration controls reliability, performance, batching, compression, and delivery behavior.

### Important producer properties

| Property | Purpose |
|---|---|
| `bootstrap.servers` | Initial Kafka broker addresses |
| `key.serializer` | Converts message keys into bytes |
| `value.serializer` | Converts message values into bytes |
| `acks` | Controls acknowledgment requirement |
| `retries` | Number of retry attempts |
| `enable.idempotence` | Enables duplicate protection for producer retries |
| `batch.size` | Maximum batch size in bytes |
| `linger.ms` | Maximum time to wait for more records before sending a batch |
| `compression.type` | Compression algorithm |
| `buffer.memory` | Total memory available to buffer outgoing records |
| `max.in.flight.requests.per.connection` | Maximum unacknowledged requests per connection |
| `delivery.timeout.ms` | Upper bound on the time allowed for delivery |
| `request.timeout.ms` | Maximum time to wait for a broker response |
| `max.block.ms` | Maximum time a `send()` call can block while waiting for metadata or buffer space |

### Example producer configuration

```java
Properties props = new Properties();

props.put(
    ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
    "localhost:9092"
);

props.put(
    ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

props.put(
    ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

props.put(
    ProducerConfig.ACKS_CONFIG,
    "all"
);

props.put(
    ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG,
    true
);

props.put(
    ProducerConfig.RETRIES_CONFIG,
    Integer.MAX_VALUE
);

props.put(
    ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION,
    5
);

props.put(
    ProducerConfig.COMPRESSION_TYPE_CONFIG,
    "lz4"
);

props.put(
    ProducerConfig.BATCH_SIZE_CONFIG,
    32768
);

props.put(
    ProducerConfig.LINGER_MS_CONFIG,
    10
);

KafkaProducer<String, String> producer =
    new KafkaProducer<>(props);
```

**Important:** When idempotence is enabled, Kafka enforces compatible producer settings. In modern Kafka clients, idempotence is enabled by default unless conflicting settings disable it. Explicitly configuring it makes the reliability requirement clear.

### Configuration selection depends on the workload

| Workload | Typical focus |
|---|---|
| Financial transactions | Strong durability and duplicate protection |
| Network alarms | Reliability and low latency |
| High-volume telemetry | Throughput and compression |
| Real-time notifications | Low latency |
| Bulk data ingestion | Batching and compression |

Do not blindly copy one producer configuration into every application.

---

## 3. Acknowledgment Levels (`acks`)

The `acks` configuration determines how many broker acknowledgments the producer requires before considering a message successfully written.

There are three important settings:

### 3.1 `acks=0`

The producer does not wait for a broker acknowledgment.

```properties
acks=0
```

Flow:

```text
Producer
   |
   | Send Message
   v
Kafka Broker
```

The producer considers the send complete without waiting for confirmation.

Characteristics:
- Lowest acknowledgment overhead.
- Potentially higher throughput.
- No broker confirmation.
- Messages can be lost without the producer detecting the failure.

Use cases:
- Non-critical telemetry.
- Metrics where occasional loss is acceptable.

Avoid it for critical business events.

### 3.2 `acks=1`

The producer waits for acknowledgment from the partition leader.

```properties
acks=1
```

Flow:

```text
Producer
   |
   | Send Message
   v
Leader Broker
   |
   | Append to Local Log
   v
Acknowledgment
   |
   v
Producer
```

Characteristics:
- Leader acknowledgment is required.
- Followers may not have replicated the record yet.
- If the leader fails before replication, the acknowledged record may be lost.

Use cases:
- Applications that need moderate reliability.
- Events where some risk of loss is acceptable.

### 3.3 `acks=all` or `acks=-1`

The producer waits until the record has been acknowledged according to the partition's in-sync replica requirements.

```properties
acks=all
```

Flow:

```text
Producer
   |
   v
Leader Broker
   |
   +------> Follower 1
   |
   +------> Follower 2
   |
   v
Required ISR Replication
   |
   v
Acknowledgment
   |
   v
Producer
```

Characteristics:
- Stronger durability.
- Requires replication acknowledgment.
- Can increase latency.
- Actual durability depends on replication factor, ISR health, and broker configuration.

### Understanding ISR

ISR stands for In-Sync Replicas.

These are replicas considered sufficiently caught up with the partition leader.

For example:

```text
Topic: network-alarms
Partition: 0

Leader: Broker 1
ISR:
  - Broker 1
  - Broker 2
  - Broker 3
```

If all three replicas are in the ISR, the leader considers the record committed when the current ISR requirements are satisfied.

### `min.insync.replicas`

This broker/topic configuration specifies the minimum number of in-sync replicas required for a write with `acks=all` to succeed.

Example:

```properties
replication.factor=3
min.insync.replicas=2
```

Suppose:

- Replication factor = 3.
- Minimum ISR = 2.
- Producer uses `acks=all`.

If only two replicas remain in the ISR, writes can still succeed.

If the ISR drops to one replica, Kafka rejects the write with an insufficient replicas error rather than accepting a write below the configured minimum.

### Important comparison

| Setting | Producer waits for | Reliability |
|---|---|---|
| `acks=0` | No acknowledgment | Lowest |
| `acks=1` | Leader acknowledgment | Moderate |
| `acks=all` | Required ISR acknowledgment | Strongest of these options |

**Interview point:** `acks=all` does not mean every replica in the original replication factor must acknowledge. It means the acknowledgment follows the current ISR and `min.insync.replicas` rules.

---

## 4. Batching

Batching means collecting multiple messages and sending them together in a single produce request.

Instead of sending every message separately, the producer groups records destined for the same topic partition.

### Without batching

```text
Message 1 ------> Broker
Message 2 ------> Broker
Message 3 ------> Broker
Message 4 ------> Broker
```

This creates more network requests.

### With batching

```text
Message 1 ---+
Message 2 ---+
Message 3 ---+----> Batch ----> Broker
Message 4 ---+
```

Benefits:
- Reduces network overhead.
- Improves throughput.
- Makes better use of compression.
- Reduces the number of produce requests.

### Important batching configurations

#### `batch.size`

Defines the target maximum size of a batch in bytes.

```properties
batch.size=32768
```

This example configures a 32 KB batch target.

It is not a guarantee that every batch will reach that size.

#### `linger.ms`

Defines how long the producer waits for additional records before sending a batch, when the batch is not already full.

```properties
linger.ms=10
```

The producer may wait up to 10 milliseconds to collect more messages.

A full batch can be sent before the linger period expires.

### How they work together

```text
Application produces records
          |
          v
Producer accumulator
          |
          v
Is batch full?
     /         \
   Yes          No
    |            |
    v            v
 Send batch   Wait up to
              linger.ms
                 |
                 v
              Send batch
```

### Example configurations

| Configuration | Effect |
|---|---|
| Small `batch.size` | Smaller batches, potentially more requests |
| Large `batch.size` | More opportunity for larger batches |
| Low `linger.ms` | Lower batching delay |
| Higher `linger.ms` | More opportunity to collect records |

### Real-world example

Imagine a telecom system publishing 50,000 network metric events per second.

Sending every event independently creates significant network overhead.

With batching:

- Events are accumulated per partition.
- Multiple records are sent together.
- Compression reduces network payload.
- Broker request overhead is reduced.

### Important interview point

`batch.size` is maintained per partition, not as one global batch for the entire producer.

A producer sending to many partitions can maintain multiple batches simultaneously.

---

## 5. Compression

Compression reduces the size of data sent from producers to brokers.

Kafka supports these commonly used compression types:

- `none`
- `gzip`
- `snappy`
- `lz4`
- `zstd`

Configuration:

```properties
compression.type=lz4
```

### How compression works

```text
Application Messages
       |
       v
Producer Batching
       |
       v
Compression
       |
       v
Network Transfer
       |
       v
Kafka Broker
       |
       v
Compressed Record Batch
```

Kafka generally compresses record batches rather than independently compressing each application message.

### Compression comparison

| Algorithm | Compression ratio | CPU cost | Typical use |
|---|---|---|---|
| None | None | Lowest | Small payloads or CPU-sensitive workloads |
| GZIP | High | Higher | Bandwidth-sensitive workloads |
| Snappy | Moderate | Low | Balanced performance |
| LZ4 | Moderate | Low | High-throughput systems |
| Zstandard | High | Configurable | Good balance of compression and performance |

Actual results depend on payload content and workload.

### Why batching improves compression

Consider these messages:

```json
{"service":"NMS","status":"ACTIVE"}
{"service":"NMS","status":"ACTIVE"}
{"service":"NMS","status":"ACTIVE"}
```

Repeated field names and values provide opportunities for compression when records are compressed together.

### When should we use compression?

Use compression when:
- Message volume is high.
- Network bandwidth is expensive.
- Payloads contain repeated patterns.
- Broker storage efficiency matters.

Avoid blindly enabling aggressive compression when CPU is already the bottleneck.

**Interview point:** Compression can improve end-to-end throughput by reducing network and storage I/O, but it introduces CPU overhead.

---

## 6. Partitioning Strategy

A Kafka topic is divided into partitions.

The producer determines which partition receives a record.

Partition selection is important because it affects:
- Ordering.
- Parallelism.
- Consumer distribution.
- Load balancing.
- Scalability.

### Example topic

```text
Topic: network-alarms

Partition 0
Partition 1
Partition 2
Partition 3
```

### Common partitioning strategies

#### 6.1 Key-based partitioning

The producer supplies a message key.

Kafka's default keyed partitioning generally uses a hash of the serialized key to select a partition.

Conceptually:

```text
partition = hash(key) % numberOfPartitions
```

For example:

```text
Key: DEVICE-101  ---> Partition 1
Key: DEVICE-102  ---> Partition 3
Key: DEVICE-103  ---> Partition 0
Key: DEVICE-101  ---> Partition 1
```

The same key normally maps to the same partition as long as the relevant partitioning configuration and partition count remain unchanged.

Use cases:
- Ordering events for a customer.
- Ordering transactions for an account.
- Processing events for a network device.

**Important:** Increasing the number of partitions can change the partition selected for a key. Key-based partitioning does not guarantee that a key will always remain on the same partition after partition-count changes.

#### 6.2 Round-robin partitioning

Records are distributed across partitions without using a business key.

Conceptual example:

```text
Message 1 ---> Partition 0
Message 2 ---> Partition 1
Message 3 ---> Partition 2
Message 4 ---> Partition 3
Message 5 ---> Partition 0
```

This can help distribute load.

Actual behavior depends on the producer partitioner and whether records have keys.

#### 6.3 Sticky partitioning

For records without keys, modern Kafka producers can use sticky partitioning.

The producer temporarily selects one partition and sends multiple records there before switching to another partition.

Benefits:
- Better batching.
- Fewer small batches.
- Improved throughput.

#### 6.4 Custom partitioning

An application can implement custom partitioning logic.

Example:

```text
Critical alarms     ---> Partition 0
Normal alarms       ---> Partition 1
Maintenance events  ---> Partition 2
```

Custom partitioning should be used only when there is a clear business or operational requirement.

### Partitioning strategy comparison

| Strategy | Selection basis | Main benefit |
|---|---|---|
| Key-based | Message key | Per-key ordering |
| Round-robin | Distribution across partitions | Load distribution |
| Sticky | Temporarily selected partition | Better batching |
| Custom | Application-defined logic | Business-specific routing |

---

## 7. Message Keys

A message key is an optional identifier associated with a Kafka record.

Example:

```java
ProducerRecord<String, String> record =
    new ProducerRecord<>(
        "network-alarms",
        "DEVICE-101",
        "{\"alarm\":\"HIGH_CPU\"}"
    );
```

Here:

- Topic = `network-alarms`
- Key = `DEVICE-101`
- Value = alarm JSON

### Why are keys important?

1. Partition selection: The key determines the partition in the default keyed partitioning strategy.
2. Ordering: Records with the same key are routed to the same partition under stable partitioning conditions.
3. Data locality: Related events are stored together.
4. Processing: Consumers can process events associated with the same business entity.

### Example

Suppose a device generates three events:

```text
DEVICE-101 -> AlarmCreated
DEVICE-101 -> AlarmAcknowledged
DEVICE-101 -> AlarmResolved
```

Using `DEVICE-101` as the key sends these records to the same partition under stable partitioning conditions.

The consumer can process them in partition order.

### Choosing a good message key

Good keys:
- Customer ID.
- Account ID.
- Order ID.
- Device ID.
- Transaction ID.

Poor choices:
- A random UUID when per-entity ordering is required.
- A constant key for all records.
- A timestamp when events need to be grouped by business entity.

### Hot partition problem

Suppose one device generates 70% of all network alarms.

If the device ID is used as the key, most events may go to one partition.

```text
Partition 0: 10%
Partition 1: 70%  <-- Hot partition
Partition 2: 10%
Partition 3: 10%
```

This creates uneven load.

Possible solutions:
- Revisit the partition key.
- Split the workload into independent sub-entities when ordering requirements allow.
- Increase partition count when appropriate.
- Apply producer-side throttling or workload isolation.

**Important:** Changing the key to distribute load can break the ordering requirement for that entity. Always understand the business ordering requirement first.

---

## 8. Ordering Guarantees

Kafka guarantees ordering within a single partition, not across an entire topic.

### Example

Suppose a topic has three partitions:

```text
Partition 0:
  Event A
  Event B
  Event C

Partition 1:
  Event D
  Event E

Partition 2:
  Event F
  Event G
```

The order within each partition is maintained.

However, Kafka does not guarantee a global order such as:

```text
A -> D -> F -> B -> E -> C -> G
```

### How to maintain ordering for a business entity

Use a consistent message key.

Example:

```text
DEVICE-101 -> AlarmCreated
DEVICE-101 -> AlarmAcknowledged
DEVICE-101 -> AlarmResolved
```

All events for `DEVICE-101` are routed to the same partition under stable partitioning conditions.

### Ordering and producer retries

Suppose a producer sends:

```text
Message A
Message B
```

If Message A fails and Message B succeeds before A is retried, records could be reordered in configurations that allow multiple in-flight requests without idempotence.

To protect ordering during retries, configure idempotence.

Modern Kafka producers support idempotence with compatible in-flight request settings.

### Ordering limitations

Even if Kafka preserves partition order:
- Multiple consumer threads may process records concurrently.
- An asynchronous consumer may complete processing out of order.
- Events routed to different partitions have no shared ordering guarantee.
- Changing partition count can change key-to-partition mapping.
- Application-level retries can cause processing order to differ from log order.

**Interview point:** Kafka preserves the order in which records are appended to a partition. It does not automatically guarantee the order in which business processing finishes.

---

## 9. Idempotent Producer

An idempotent producer prevents duplicate records from being written to Kafka because of producer retries.

### The problem without idempotence

Consider this scenario:

1. Producer sends a message.
2. Broker writes the message successfully.
3. Broker acknowledgment is lost due to a network issue.
4. Producer assumes the request failed.
5. Producer retries the same message.
6. Broker may append a duplicate.

```text
Producer                 Broker
   |                        |
   |------ Message A ------>|
   |                        | Store A
   |<--- ACK lost ----------|
   |                        |
   |------ Retry A -------->|
   |                        | Store A again
```

The topic can contain duplicate records.

### With idempotence enabled

```properties
enable.idempotence=true
```

Kafka uses:
- Producer ID (PID).
- Producer epoch.
- Per-partition sequence numbers.

These allow the broker to identify duplicate producer requests.

Conceptually:

```text
Producer ID: 1001

Partition 0:
  Sequence 0 -> Message A
  Sequence 1 -> Message B
  Sequence 2 -> Message C
```

If a duplicate request with an already accepted sequence number arrives, Kafka can recognize it and avoid appending it again.

### Important configuration

```properties
enable.idempotence=true
acks=all
retries=2147483647
max.in.flight.requests.per.connection=5
```

The above illustrates common compatible settings. The Kafka client validates configuration compatibility, and defaults may vary by version.

### What idempotence guarantees

It protects against duplicate writes caused by retries within the supported producer session and protocol.

### What it does not guarantee

It does not automatically prevent:
- Duplicate business events created by application logic.
- Duplicate events from a new producer session.
- Duplicate processing by consumers.
- Duplicate database updates.
- Duplicate external API calls.

For end-to-end business correctness, combine producer idempotence with:
- Stable business event IDs.
- Idempotent consumers.
- Database uniqueness constraints.
- Transactional Outbox where appropriate.

**Interview point:** Idempotent producer gives exactly-once behavior for producer retries within its supported scope. It does not automatically provide end-to-end exactly-once business processing.

---

## 10. Retries

Retries allow a producer to resend a message when a temporary failure occurs.

### Common reasons for failure

- Temporary network issue.
- Broker unavailable.
- Leader election.
- Not enough in-sync replicas.
- Request timeout.
- Temporary broker overload.

### Producer retry flow

```text
Producer
   |
   v
Send Message
   |
   v
Broker Error
   |
   v
Retryable?
  /      \
Yes       No
 |         |
 v         v
Retry    Report Error
 |
 v
Success or Final Failure
```

### Important retry configuration

```properties
retries=2147483647
delivery.timeout.ms=120000
request.timeout.ms=30000
```

These are illustrative values, not universal production recommendations.

### Understanding timeout properties

| Property | Meaning |
|---|---|
| `request.timeout.ms` | Maximum time waiting for a broker response to a request |
| `delivery.timeout.ms` | Upper bound on total delivery time, including batching and retries |
| `max.block.ms` | Maximum time a send call can block waiting for metadata or buffer space |

`delivery.timeout.ms` places an overall limit on delivery attempts. It must be configured consistently with request and batching timeouts.

### Retryable vs non-retryable failures

| Failure | Typical handling |
|---|---|
| Temporary network failure | Retry |
| Leader unavailable during election | Retry |
| Not enough replicas | Retry after cluster recovery |
| Invalid topic configuration | Fix configuration |
| Serialization failure | Fix application data or serializer |
| Authorization failure | Fix permissions |
| Message too large | Reduce payload or change size limits |

Not every exception should be retried indefinitely.

### Retry and duplicate risks

Without idempotence, retrying after an uncertain acknowledgment can create duplicate records.

With idempotence enabled, Kafka can suppress duplicate writes caused by supported retries.

### Application-level retry

Kafka producer retries handle delivery-level failures.

Application-level retry is different.

Example:

```java
try {
    producer.send(record).get();
} catch (Exception ex) {
    // Application-level handling
}
```

Do not blindly retry every application exception. Determine whether the failure is transient, permanent, or ambiguous.

### Important production consideration

An application retry after the producer reports a delivery timeout can create a duplicate business event if the original write actually succeeded but the acknowledgment was not received.

Use a stable event ID and downstream deduplication when business-level duplicate prevention is required.

---

## 11. Delivery Semantics

Delivery semantics describe how many times a message may be delivered or processed under a failure scenario.

There are three commonly discussed models:

1. At-most-once.
2. At-least-once.
3. Exactly-once.

### 11.1 At-most-once delivery

A message is delivered zero or one time.

Duplicates are avoided, but messages may be lost.

Conceptual flow:

```text
Producer
   |
   v
Send Message
   |
   v
Do not retry uncertain failures
   |
   v
Possible Message Loss
```

Characteristics:
- No duplicate delivery from retries.
- Message loss is possible.
- Lower recovery overhead.

Use cases:
- Non-critical metrics.
- Best-effort telemetry.

### 11.2 At-least-once delivery

A message is delivered one or more times.

Duplicates are possible, but the system retries to avoid losing messages.

```text
Producer
   |
   v
Send Message
   |
   v
Failure or Unknown ACK
   |
   v
Retry
   |
   v
Possible Duplicate
```

Characteristics:
- Better delivery reliability.
- Duplicate records or processing may occur.
- Consumer should be idempotent.

This is a common model in enterprise event-driven systems.

### 11.3 Exactly-once semantics (EOS)

Exactly-once semantics aim to ensure that records are processed and committed without duplicate effects within a supported transactional boundary.

Kafka supports transactions that can atomically:
- Write records to multiple Kafka partitions.
- Commit consumed offsets.
- Make the resulting Kafka-to-Kafka processing transaction atomic.

Example:

```text
Input Topic
     |
     v
Kafka Consumer
     |
     v
Process Records
     |
     v
Kafka Transaction
     |
     +----> Output Topic
     |
     +----> Commit Input Offsets
```

If the transaction commits, output records and consumed offsets are committed together.

If it aborts, the output records are not visible to `read_committed` consumers and the offsets are not committed as part of that transaction.

### Transactional producer configuration

```java
Properties props = new Properties();

props.put(
    ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
    "localhost:9092"
);

props.put(
    ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

props.put(
    ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

props.put(
    ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG,
    true
);

props.put(
    ProducerConfig.TRANSACTIONAL_ID_CONFIG,
    "alarm-processor-instance-1"
);

KafkaProducer<String, String> producer =
    new KafkaProducer<>(props);

producer.initTransactions();

try {
    producer.beginTransaction();

    producer.send(
        new ProducerRecord<>(
            "processed-alarms",
            "DEVICE-101",
            "ALARM_PROCESSED"
        )
    );

    producer.commitTransaction();

} catch (Exception ex) {
    producer.abortTransaction();
    throw ex;
}
```

For a consumer participating in Kafka-to-Kafka exactly-once processing, configure:

```properties
enable.auto.commit=false
isolation.level=read_committed
```

The application must send the consumed offsets to the transaction using the producer's transactional offset-commit API before committing the transaction.

### Important limitation

Kafka transactions do not automatically make an external database update or REST API call exactly once.

For example:

```text
Kafka Consumer
     |
     v
Update PostgreSQL
     |
     v
Publish Kafka Event
```

If the database update succeeds but Kafka transaction fails, the database and Kafka can become inconsistent.

For external systems, use patterns such as:
- Transactional Outbox.
- Idempotent consumer.
- Unique business event ID.
- Database transaction with deduplication.
- Saga and compensation where appropriate.

### Delivery semantics comparison

| Delivery model | Message loss | Duplicates | Typical use |
|---|---|---|---|
| At-most-once | Possible | Avoided by delivery strategy | Best-effort metrics |
| At-least-once | Designed to avoid loss | Possible | Reliable business events |
| Exactly-once | Controlled within supported transaction scope | Suppressed within that scope | Kafka-to-Kafka processing |

### Do not confuse these concepts

| Concept | Responsibility |
|---|---|
| Producer idempotence | Prevents duplicate writes caused by supported producer retries |
| Kafka transactions | Atomically commits Kafka records and participating offsets |
| Idempotent consumer | Prevents repeated business effects during duplicate processing |
| Transactional Outbox | Coordinates database state changes with event publication |
| End-to-end exactly-once | Requires correctness across every participating system |

---

## 12. Sending Messages Using Java

### 12.1 Basic producer example

```java
import org.apache.kafka.clients.producer.*;
import org.apache.kafka.common.serialization.StringSerializer;

import java.util.Properties;

public class AlarmProducer {

    public static void main(String[] args) {

        Properties props = new Properties();

        props.put(
            ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
            "localhost:9092"
        );

        props.put(
            ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
            StringSerializer.class.getName()
        );

        props.put(
            ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
            StringSerializer.class.getName()
        );

        props.put(
            ProducerConfig.ACKS_CONFIG,
            "all"
        );

        props.put(
            ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG,
            true
        );

        KafkaProducer<String, String> producer =
            new KafkaProducer<>(props);

        ProducerRecord<String, String> record =
            new ProducerRecord<>(
                "network-alarms",
                "DEVICE-101",
                "HIGH_CPU"
            );

        try {
            producer.send(record);

        } finally {
            producer.close();
        }
    }
}
```

`send()` is asynchronous. The call generally adds the record to the producer's buffer and returns before the broker acknowledges it.

Closing the producer flushes outstanding records before releasing resources, subject to configured delivery limits.

### 12.2 Asynchronous send with callback

```java
ProducerRecord<String, String> record =
    new ProducerRecord<>(
        "network-alarms",
        "DEVICE-101",
        "HIGH_CPU"
    );

producer.send(record, (metadata, exception) -> {

    if (exception != null) {
        System.err.println(
            "Failed to publish: " + exception.getMessage()
        );
        return;
    }

    System.out.println(
        "Topic: " + metadata.topic()
    );

    System.out.println(
        "Partition: " + metadata.partition()
    );

    System.out.println(
        "Offset: " + metadata.offset()
    );
});
```

The callback is useful for:
- Logging successful publication.
- Capturing partition and offset.
- Tracking delivery failures.
- Updating metrics.

Avoid performing long-running blocking operations inside the callback because it can affect producer throughput.

### 12.3 Synchronous send

```java
try {
    RecordMetadata metadata = producer.send(record).get();

    System.out.println(
        "Published at offset: " + metadata.offset()
    );

} catch (Exception ex) {
    ex.printStackTrace();
}
```

Synchronous sending waits for the result.

Advantages:
- Simple error handling.
- Easy to understand when publication must be confirmed before continuing.

Disadvantages:
- Blocks the calling thread.
- Reduces throughput when used for every record.
- Can increase request latency.

For high-throughput services, asynchronous sending with controlled backpressure is often more suitable.

---

## 13. Spring Boot Kafka Producer

Spring Boot provides Kafka integration through Spring Kafka.

### Maven dependency

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

### application.yml

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092

    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer

      acks: all

      retries: 2147483647

      properties:
        enable.idempotence: true
        max.in.flight.requests.per.connection: 5
        compression.type: lz4
        delivery.timeout.ms: 120000
        request.timeout.ms: 30000
```

The values above are examples. Tune them based on broker configuration, traffic volume, and latency requirements.

### KafkaTemplate producer service

```java
@Service
public class AlarmProducerService {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public AlarmProducerService(
        KafkaTemplate<String, String> kafkaTemplate
    ) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public CompletableFuture<SendResult<String, String>> publish(
        String deviceId,
        String message
    ) {

        return kafkaTemplate.send(
            "network-alarms",
            deviceId,
            message
        );
    }
}
```

### Handling asynchronous result

```java
public void publishAlarm(String deviceId, String message) {

    kafkaTemplate.send(
        "network-alarms",
        deviceId,
        message
    ).whenComplete((result, exception) -> {

        if (exception != null) {
            log.error(
                "Kafka publishing failed for device {}",
                deviceId,
                exception
            );
            return;
        }

        RecordMetadata metadata =
            result.getRecordMetadata();

        log.info(
            "Published topic={}, partition={}, offset={}",
            metadata.topic(),
            metadata.partition(),
            metadata.offset()
        );
    });
}
```

The exact return type depends on the Spring Kafka version. Modern Spring Kafka versions use `CompletableFuture` for `KafkaTemplate.send()`.

### Production considerations

- Do not swallow producer exceptions.
- Monitor send failures and delivery latency.
- Configure appropriate delivery timeouts.
- Use stable message keys.
- Enable idempotence.
- Avoid blocking sends on request-processing threads without a clear reason.
- Ensure the application handles shutdown gracefully.
- Use an Outbox when database changes and event publication must be coordinated.

---

## 14. Producer Performance Tuning

Producer performance is mainly influenced by:

1. Batching.
2. Compression.
3. Partition count and distribution.
4. Network bandwidth.
5. Broker capacity.
6. Serialization cost.
7. Acknowledgment requirements.
8. Retry and timeout settings.
9. Producer buffer capacity.

### Performance tuning guide

| Parameter | Increase when | Watch out for |
|---|---|---|
| `batch.size` | Larger batches improve throughput | More memory usage |
| `linger.ms` | More batching is desirable | Added latency |
| `compression.type` | Network/storage efficiency matters | CPU overhead |
| `buffer.memory` | Producer buffer exhaustion occurs | Memory pressure |
| `max.in.flight.requests.per.connection` | More request concurrency is useful | Ordering constraints without idempotence |
| Number of partitions | More consumer parallelism is needed | More operational overhead and changed key mapping |

### Buffer exhaustion

The producer stores outgoing records in an internal buffer.

If brokers cannot accept messages quickly enough, the buffer can fill.

Then `send()` may block up to `max.block.ms` while waiting for buffer space.

If space does not become available within that time, the producer can throw a `TimeoutException`.

Possible reasons:
- Broker outage.
- Network congestion.
- Broker overload.
- Producers sending faster than brokers can handle.
- Insufficient buffer capacity.

Do not solve every buffer issue by simply increasing `buffer.memory`. First investigate why the producer cannot drain its buffer.

---

## 15. Real-World Enterprise Scenario: Telecom Network Alarm Publishing

Consider a telecom governance and network monitoring platform.

The NMS service receives alarms from thousands of network devices.

Example event:

```json
{
  "eventId": "EVT-1001",
  "deviceId": "DEVICE-101",
  "alarmType": "HIGH_CPU",
  "severity": "CRITICAL",
  "timestamp": "2026-12-13T10:30:00Z"
}
```

The service publishes the event to:

```text
Topic: network-alarms
Key: DEVICE-101
Value: Alarm JSON
```

### Recommended producer design

```text
NMS Service
    |
    v
Alarm Event Creation
    |
    v
Kafka Producer
    |
    +--> Key: DEVICE-101
    |
    +--> JSON Serialization
    |
    +--> Batching
    |
    +--> LZ4 Compression
    |
    +--> Idempotence Enabled
    |
    +--> acks=all
    |
    v
Kafka: network-alarms
    |
    v
Partition Leader
    |
    v
ISR Replication
    |
    v
Acknowledgment
```

### Why these settings?

| Requirement | Design decision |
|---|---|
| Preserve order for a device | Use `deviceId` as the key |
| Prevent retry-induced duplicate writes | Enable idempotence |
| Improve durability | Use `acks=all` with suitable replication settings |
| Reduce network traffic | Use batching and compression |
| Handle temporary broker failures | Configure retries and delivery timeout |
| Track publishing failures | Use callbacks and metrics |

### Important business consideration

Suppose the NMS database saves an alarm, but Kafka publishing fails.

If the application simply ignores the Kafka failure, the alarm may never reach downstream consumers.

A stronger design is:

```text
Database Transaction
       |
       +--> Save Alarm
       |
       +--> Save Outbox Event
                 |
                 v
          Outbox Publisher
                 |
                 v
               Kafka
                 |
                 v
          Downstream Services
```

The Outbox Publisher retries unsent events and marks them as published after successful delivery.

This protects against the database-success/Kafka-failure gap.

---

## 16. Common Producer Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Using `acks=0` for critical events | No broker confirmation | Use appropriate acknowledgments |
| Ignoring message keys | Related records may be distributed across partitions | Choose a business key |
| Using one key for every message | Creates a hot partition | Select a well-distributed key |
| Assuming topic-wide ordering | Kafka orders only within partitions | Design per-key ordering |
| Disabling idempotence unnecessarily | Retry-related duplicates may occur | Enable idempotence where appropriate |
| Setting excessive `linger.ms` | Increases latency | Balance throughput and latency |
| Sending every message synchronously | Reduces throughput | Prefer asynchronous publishing where suitable |
| Retrying permanent errors | Wastes resources | Classify errors |
| Ignoring callbacks | Publishing failures can go unnoticed | Monitor asynchronous results |
| Assuming EOS covers databases | External side effects are outside Kafka transaction scope | Use Outbox and idempotency |

---

## 17. Interview Questions and Answers

### Q1. What is a Kafka producer?

A Kafka producer is a client application that publishes records to Kafka topics. It serializes messages, selects partitions, batches records, and handles acknowledgments and retries.

### Q2. What is the difference between `acks=1` and `acks=all`?

With `acks=1`, the producer waits for the partition leader to acknowledge the record. With `acks=all`, it waits for acknowledgment according to the current in-sync replica requirements and `min.insync.replicas`.

`acks=all` generally provides stronger durability.

### Q3. What is `min.insync.replicas`?

It defines the minimum number of in-sync replicas required for a write using `acks=all` to succeed.

For example, if the replication factor is 3 and `min.insync.replicas` is 2, the cluster requires at least two ISR members for such writes.

### Q4. What is the difference between `batch.size` and `linger.ms`?

`batch.size` defines the target batch size in bytes. `linger.ms` defines how long the producer waits for additional records when a batch is not full.

Both improve batching efficiency.

### Q5. Why does Kafka use compression?

Compression reduces the size of record batches transferred over the network and stored by Kafka. It can improve throughput and reduce storage/network costs at the expense of CPU usage.

### Q6. What is a message key?

A message key is an optional identifier associated with a Kafka record. It is commonly used to select a partition and group related events.

For example, using `deviceId` ensures that events for the same device are routed to the same partition under stable partitioning conditions.

### Q7. Does Kafka guarantee ordering?

Kafka guarantees ordering within a partition. It does not guarantee ordering across multiple partitions.

For per-entity ordering, use a consistent key such as `customerId`, `accountId`, or `deviceId`.

### Q8. What is an idempotent producer?

An idempotent producer prevents duplicate records caused by supported producer retries.

Kafka uses producer IDs, epochs, and sequence numbers to identify duplicate requests.

### Q9. Does idempotent producer mean exactly-once processing?

No. It prevents duplicates caused by producer retries within its supported scope. It does not prevent duplicate consumer processing or duplicate external database updates.

### Q10. Why are retries required?

Retries handle temporary failures such as network problems, leader elections, and temporary broker unavailability.

They help improve delivery reliability.

### Q11. What is the difference between producer retries and application retries?

Producer retries are managed by the Kafka client for delivery failures. Application retries are implemented by business logic when the application decides to repeat an operation.

Application retries need special care because an earlier attempt may have succeeded even if its acknowledgment was lost.

### Q12. What is at-least-once delivery?

At-least-once delivery means the system retries to avoid losing messages, but duplicates may occur.

Consumers should be idempotent.

### Q13. What is exactly-once semantics in Kafka?

Kafka transactions can atomically commit produced records and consumed offsets within Kafka. This supports exactly-once processing for Kafka-to-Kafka workflows when implemented correctly.

It does not automatically include external databases or REST services.

### Q14. What happens if the producer buffer becomes full?

The producer may block while waiting for buffer space, up to `max.block.ms`. If space is still unavailable, a timeout exception can occur.

Investigate broker availability, network performance, producer throughput, and buffer configuration.

### Q15. Why is a random UUID sometimes a poor partition key?

A random UUID distributes records, but it does not group related business events into the same partition. If per-customer or per-device ordering is required, use the relevant business identifier.

### Q16. Can increasing the number of partitions affect ordering?

Yes. The default keyed partition mapping can change when the partition count changes. Events for the same key may then be routed to different partitions, so applications must account for partition expansion when ordering is important.

### Q17. What is the difference between synchronous and asynchronous producer sends?

An asynchronous send returns before the broker acknowledgment and can use a callback or future to observe the result. A synchronous send waits for the result, which blocks the calling thread.

### Q18. How would you design a reliable Kafka producer for critical network alarms?

I would use:
- A stable key such as `deviceId`.
- `acks=all`.
- A suitable replication factor and `min.insync.replicas`.
- Idempotence.
- Appropriate retry and delivery timeout settings.
- Batching and compression based on throughput requirements.
- Callback-based error handling and monitoring.
- A Transactional Outbox if alarm persistence and Kafka publication must be coordinated.

---

## 18. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Producer | Publishes records to Kafka |
| `acks=0` | No broker acknowledgment |
| `acks=1` | Leader acknowledgment |
| `acks=all` | Required ISR acknowledgment |
| `min.insync.replicas` | Minimum ISR size for `acks=all` writes |
| Batching | Groups records into batches |
| `batch.size` | Target maximum batch size |
| `linger.ms` | Wait time for more records |
| Compression | Reduces network/storage payload |
| Message key | Helps select partition and preserve per-key order |
| Partitioning | Determines record placement |
| Ordering | Guaranteed within a partition |
| Idempotence | Prevents duplicate writes caused by supported retries |
| PID | Producer ID |
| Sequence number | Identifies producer record order for deduplication |
| Retries | Recover from temporary failures |
| Delivery timeout | Overall delivery time limit |
| At-most-once | Zero or one delivery |
| At-least-once | One or more deliveries |
| Exactly-once | Atomic Kafka processing within supported transaction scope |
| Transactional Outbox | Coordinates database changes and event publication |

### Important configurations to remember

```properties
acks=all
enable.idempotence=true
retries=2147483647
max.in.flight.requests.per.connection=5

batch.size=32768
linger.ms=10
compression.type=lz4

delivery.timeout.ms=120000
request.timeout.ms=30000
```

These are illustrative settings. Validate them against the Kafka client version, broker configuration, workload, and latency requirements.

---

## 19. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] How Kafka producer publishing works internally.
- [ ] Difference between `acks=0`, `acks=1`, and `acks=all`.
- [ ] Relationship between replication factor and `min.insync.replicas`.
- [ ] How batching improves throughput.
- [ ] Difference between `batch.size` and `linger.ms`.
- [ ] Kafka compression algorithms and their trade-offs.
- [ ] How message keys determine partitions.
- [ ] Key-based vs sticky partitioning.
- [ ] How to maintain per-entity ordering.
- [ ] Why hot partitions occur.
- [ ] How idempotent producer works internally.
- [ ] Producer retries and duplicate risks.
- [ ] Difference between producer idempotence and consumer idempotency.
- [ ] At-most-once, at-least-once, and exactly-once semantics.
- [ ] How Kafka transactions work.
- [ ] Why Kafka EOS does not automatically cover external databases.
- [ ] How to configure a producer in Spring Boot.
- [ ] How to handle asynchronous send failures.
- [ ] How to investigate producer buffer exhaustion and delivery timeouts.
- [ ] How to design reliable event publishing with the Transactional Outbox pattern.

**Most important interview takeaway:** A reliable Kafka producer is not just about setting `acks=all`. You must design the partition key, ordering, idempotence, retries, batching, timeouts, replication, and downstream duplicate handling together.

# 11.3 Kafka Consumer Engineering

## 1. What Is a Kafka Consumer?

A Kafka Consumer is an application that reads records from Kafka topics and processes them.

For example, in an enterprise telecom platform:

- NMS publishes network alarm events to Kafka.
- A Kafka consumer reads those events.
- The consumer validates the alarm.
- It updates the alarm database.
- It triggers notifications or compliance workflows.

A consumer is responsible for:

- Subscribing to Kafka topics.
- Polling records from brokers.
- Processing messages.
- Managing offsets.
- Handling failures and retries.
- Participating in consumer group coordination.
- Maintaining processing order where required.
- Preventing duplicate business operations.

### Consumer processing flow

```text
Kafka Topic
     |
     v
Consumer Group
     |
     v
Consumer Poll()
     |
     v
Fetch Records
     |
     v
Process Records
     |
     v
Commit Offset
     |
     v
Continue Polling
```

**Important:** Kafka consumers use a pull-based model. Consumers request records from brokers rather than brokers continuously pushing records to consumers.

---

## 2. Consumer Configuration

Kafka consumer configuration controls how records are fetched, processed, committed, and distributed across consumers.

### Important consumer properties

| Property | Purpose |
|---|---|
| `bootstrap.servers` | Initial Kafka broker addresses |
| `group.id` | Identifies the consumer group |
| `key.deserializer` | Converts message key bytes into an object |
| `value.deserializer` | Converts message value bytes into an object |
| `auto.offset.reset` | Defines behavior when no valid committed offset exists |
| `enable.auto.commit` | Enables or disables automatic offset commits |
| `auto.commit.interval.ms` | Interval between automatic commits |
| `max.poll.records` | Maximum number of records returned by one poll |
| `max.poll.interval.ms` | Maximum time between calls to `poll()` before the consumer is considered inactive |
| `session.timeout.ms` | Timeout used to detect a consumer that has stopped sending heartbeats |
| `heartbeat.interval.ms` | Interval between consumer heartbeats |
| `fetch.min.bytes` | Minimum amount of data requested before a fetch response is returned, subject to timeout |
| `fetch.max.wait.ms` | Maximum time the broker waits to accumulate enough data for a fetch |
| `max.partition.fetch.bytes` | Maximum data fetched per partition per request, subject to protocol and record-batch constraints |
| `isolation.level` | Controls visibility of transactional records |

### Example consumer configuration

```java
Properties props = new Properties();

props.put(
    ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,
    "localhost:9092"
);

props.put(
    ConsumerConfig.GROUP_ID_CONFIG,
    "alarm-processing-group"
);

props.put(
    ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
    StringDeserializer.class.getName()
);

props.put(
    ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
    StringDeserializer.class.getName()
);

props.put(
    ConsumerConfig.AUTO_OFFSET_RESET_CONFIG,
    "earliest"
);

props.put(
    ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG,
    false
);

props.put(
    ConsumerConfig.MAX_POLL_RECORDS_CONFIG,
    100
);

KafkaConsumer<String, String> consumer =
    new KafkaConsumer<>(props);
```

### Understanding `auto.offset.reset`

This property determines what happens when the consumer group has no valid committed offset for a partition.

Common values:

| Value | Behavior |
|---|---|
| `earliest` | Start from the earliest available offset |
| `latest` | Start from the latest offset |
| `none` | Throw an exception if no valid committed offset exists |

Example:

```properties
auto.offset.reset=earliest
```

Suppose a new consumer group subscribes to a topic containing 1,000 existing records.

- `earliest`: It starts from the earliest available record.
- `latest`: It starts from new records arriving after its starting position.
- `none`: It fails if there is no valid committed offset.

**Important:** `auto.offset.reset` does not reset an existing valid committed offset. It applies when the group has no valid offset or its committed offset is no longer available.

---

## 3. Polling

Kafka consumers use the `poll()` method to fetch records from brokers.

Example:

```java
ConsumerRecords<String, String> records =
    consumer.poll(Duration.ofMillis(1000));
```

The consumer requests records and returns the records currently available for assigned partitions.

### Polling flow

```text
Consumer
   |
   v
poll()
   |
   v
Kafka Broker
   |
   v
Fetch Available Records
   |
   v
Return ConsumerRecords
   |
   v
Application Processes Records
   |
   v
Next poll()
```

### Basic consumer example

```java
KafkaConsumer<String, String> consumer =
    new KafkaConsumer<>(props);

consumer.subscribe(
    Collections.singletonList("network-alarms")
);

try {

    while (true) {

        ConsumerRecords<String, String> records =
            consumer.poll(Duration.ofMillis(1000));

        for (ConsumerRecord<String, String> record : records) {

            System.out.println(
                "Key: " + record.key()
            );

            System.out.println(
                "Value: " + record.value()
            );

            System.out.println(
                "Partition: " + record.partition()
            );

            System.out.println(
                "Offset: " + record.offset()
            );
        }
    }

} finally {
    consumer.close();
}
```

### Important polling concepts

**1. Poll regularly**

The consumer must continue polling to receive records and participate in group management.

**2. Polling is not the same as processing**

`poll()` fetches records. The application is responsible for processing them.

**3. Polling affects group membership**

If the consumer does not call `poll()` within `max.poll.interval.ms`, it can be considered failed and its partitions may be reassigned.

**4. Polling returns batches**

A single poll can return records from multiple partitions.

### `max.poll.records`

Controls the maximum number of records returned by a single poll.

```properties
max.poll.records=100
```

A smaller value can help control processing time and memory usage. A larger value can improve throughput but may increase the time required to process a batch.

### `max.poll.interval.ms`

Maximum allowed time between calls to `poll()`.

For example:

```properties
max.poll.interval.ms=300000
```

If processing takes longer than this interval without another poll, the consumer can lose its group membership.

This is particularly important when processing involves:
- Slow database queries.
- External API calls.
- Large batches.
- Expensive transformations.

**Interview point:** A consumer can continue sending heartbeats in the background but still exceed `max.poll.interval.ms` because its application thread is not polling frequently enough.

---

## 4. Offset Management

An offset is a position identifier for a record within a Kafka partition.

Kafka maintains offsets independently for each partition.

Example:

```text
Topic: network-alarms

Partition 0:
  Offset 0 -> Alarm A
  Offset 1 -> Alarm B
  Offset 2 -> Alarm C
  Offset 3 -> Alarm D
  Offset 4 -> Alarm E
```

If a consumer has committed offset `3`, the next record to read is normally offset `3`.

This is because Kafka stores the **next offset to consume**, not simply the offset of the last record processed.

### Example

Suppose the consumer processes:

```text
Offset 0
Offset 1
Offset 2
```

It commits:

```text
Committed offset = 3
```

After restarting, it resumes from offset `3`.

### Why are offsets important?

Offsets help Kafka consumers:
- Resume after application restarts.
- Track processing progress.
- Recover from failures.
- Coordinate multiple consumers in a group.
- Control replay and reprocessing.

### Where are offsets stored?

Kafka stores consumer group offsets in an internal topic:

```text
__consumer_offsets
```

Offsets are maintained per consumer group, topic, and partition.

For example:

```text
Group: alarm-processing-group

network-alarms:
  Partition 0 -> Offset 100
  Partition 1 -> Offset 250
  Partition 2 -> Offset 175
```

Different consumer groups can independently read the same topic and maintain different offsets.

### Offset terminology

| Term | Meaning |
|---|---|
| Current position | Next record position the consumer will fetch |
| Committed offset | Position saved for recovery |
| Log end offset | Offset after the latest record in the partition |
| Consumer lag | Difference between log end position and consumer progress |

---

## 5. Automatic vs Manual Offset Commit

Offset commit means saving the consumer's progress so that it can resume from the correct position after a restart or rebalance.

There are two major approaches.

### 5.1 Automatic commit

Configuration:

```properties
enable.auto.commit=true
auto.commit.interval.ms=5000
```

Kafka automatically commits offsets periodically.

Example:

```text
Consumer fetches records
       |
       v
Processes records
       |
       v
Automatic commit interval
       |
       v
Kafka saves offsets
```

Advantages:
- Easy to configure.
- Less application code.
- Suitable for simple processing scenarios.

Disadvantages:
- Offset may be committed before processing finishes.
- If the application crashes after commit but before processing completes, records can be lost from the application's processing perspective.

### Example failure scenario

```text
1. Consumer fetches offset 100.
2. Offset 101 gets committed.
3. Application crashes before processing offset 100.
4. Consumer restarts from offset 101.
```

Offset 100 is skipped.

This creates an at-most-once processing risk.

### 5.2 Manual commit

Configuration:

```properties
enable.auto.commit=false
```

The application explicitly commits offsets.

There are two common methods.

**A. `commitSync()`**

Waits for the commit operation to complete.

```java
consumer.commitSync();
```

Example:

```java
while (true) {

    ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofMillis(1000));

    for (ConsumerRecord<String, String> record : records) {
        process(record);
    }

    consumer.commitSync();
}
```

Advantages:
- Simple.
- Provides a clear processing and commit sequence.
- Useful for reliable processing.

Disadvantages:
- Blocks while waiting for the commit response.
- Can reduce throughput.

**B. `commitAsync()`**

Sends a commit request without waiting for its completion.

```java
consumer.commitAsync();
```

Example:

```java
consumer.commitAsync((offsets, exception) -> {

    if (exception != null) {
        log.error("Offset commit failed", exception);
    }
});
```

Advantages:
- Does not block waiting for the commit response.
- Can improve throughput.

Disadvantages:
- Commit failures require careful handling.
- Commit requests can complete out of order.
- A later successful commit can make an earlier offset commit unsafe to retry.

### Comparison

| Feature | Auto commit | Manual sync | Manual async |
|---|---|---|---|
| Commit control | Kafka client | Application | Application |
| Blocking | Not necessarily in application processing path | Yes | No |
| Error handling | Less direct | Easier to observe | Callback required |
| Processing safety | Requires care | Easier to coordinate | Requires careful ordering |
| Typical use | Simple consumers | Reliability-focused consumers | Throughput-focused consumers |

### Important production rule

For reliable processing, the safe order is:

```text
Poll
  |
  v
Process Successfully
  |
  v
Commit Offset
```

Do not commit before successful processing unless losing an unprocessed record is acceptable.

### Commit only after processing

```java
while (true) {

    ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofMillis(1000));

    try {

        for (ConsumerRecord<String, String> record : records) {
            process(record);
        }

        consumer.commitSync();

    } catch (Exception ex) {

        log.error("Processing failed", ex);

        // Do not commit the failed batch.
    }
}
```

This is a simplified example. Production implementations must also address poison messages, retries, shutdown, and the possibility that some records in a batch succeeded before another failed.

**Interview point:** Manual commit after processing generally provides at-least-once processing behavior. It does not automatically guarantee exactly-once business effects.

---

## 6. Consumer Lag

Consumer lag measures how far a consumer group is behind the latest records in a partition.

In simple terms:

**Consumer lag = Log end offset - Consumer's committed offset**

Example:

```text
Topic: network-alarms

Log end offset: 1000
Committed offset: 850

Consumer lag = 1000 - 850
             = 150 records
```

The consumer group is behind by approximately 150 records.

### Visual representation

```text
Partition 0

0  1  2  3  4  5  6  7  8  9  ... 1000
                     ^
                     |
              Consumer progress
              at offset 850

Lag = 150
```

### Why does consumer lag happen?

Common reasons:

1. Consumer processing is slow.
2. Message production rate is higher than consumption rate.
3. Database queries are slow.
4. External APIs are responding slowly.
5. Too few consumer instances are available.
6. Consumer rebalancing is frequent.
7. A partition has a hot key.
8. Consumers are blocked by downstream resource limits.

### How to reduce consumer lag

- Optimize message processing.
- Increase consumer concurrency within partition limits.
- Improve database queries and indexing.
- Batch database operations.
- Avoid unnecessary external API calls.
- Scale partitions and consumers appropriately.
- Identify hot partitions.
- Use asynchronous downstream processing where suitable.
- Monitor consumer failures and rebalance frequency.

### Consumer lag monitoring

Common tools:
- Kafka consumer group CLI.
- Prometheus.
- Grafana.
- Burrow.
- Kafka exporter.
- Confluent monitoring tools.

Example command:

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group alarm-processing-group
```

Illustrative output:

```text
GROUP                  TOPIC           PARTITION
alarm-processing      network-alarms  0

CURRENT-OFFSET        LOG-END-OFFSET  LAG
850                   1000            150
```

### Important distinction

Consumer lag is measured in records or offsets, not directly in seconds.

A lag of 100 records may represent a few milliseconds or several hours depending on event arrival rate.

For operational monitoring, combine lag with:
- Record processing rate.
- Event age.
- Time since last successful processing.
- Error rate.
- Rebalance frequency.

---

## 7. Consumer Rebalancing

Rebalancing is the process of redistributing topic partitions among consumers in a consumer group.

It happens when group membership or partition assignment needs to change.

### Example

Suppose a topic has four partitions and two consumers.

```text
Before rebalance:

Consumer 1:
  Partition 0
  Partition 1

Consumer 2:
  Partition 2
  Partition 3
```

A third consumer joins.

```text
After rebalance:

Consumer 1:
  Partition 0
  Partition 1

Consumer 2:
  Partition 2

Consumer 3:
  Partition 3
```

The exact assignment depends on the configured assignor.

### When does rebalancing happen?

- A new consumer joins the group.
- A consumer leaves the group.
- A consumer crashes.
- A consumer exceeds `max.poll.interval.ms`.
- Topic partitions are added.
- Subscription changes.
- Group membership changes.

### Rebalancing lifecycle

```text
Consumer Group
      |
      v
Membership or Assignment Change
      |
      v
Rebalance Triggered
      |
      v
Partition Ownership Changes
      |
      v
New Assignment
      |
      v
Consumers Resume Processing
```

### Problems caused by frequent rebalancing

- Temporary processing pauses.
- Increased latency.
- Reduced throughput.
- Repeated partition initialization.
- Increased risk of duplicate processing when offsets are not committed appropriately.

### How to reduce unnecessary rebalancing

- Avoid long-running processing inside the poll loop.
- Configure `max.poll.interval.ms` appropriately.
- Configure session timeout and heartbeat settings appropriately.
- Use static membership where it is beneficial.
- Avoid unnecessary consumer restarts.
- Use cooperative rebalancing where supported.
- Monitor group membership changes.

### Cooperative vs eager rebalancing

**Eager rebalancing**

All partitions may be revoked before the new assignment is completed.

```text
All consumers stop ownership
          |
          v
New assignment
          |
          v
Consumers resume
```

This can create a larger processing pause.

**Cooperative rebalancing**

Only partitions that need to move are revoked.

```text
Existing assignment
       |
       v
Move necessary partitions
       |
       v
Keep unaffected assignments
```

This reduces unnecessary disruption.

### Static membership

The `group.instance.id` configuration allows a consumer to identify itself with a stable identity.

```properties
group.instance.id=alarm-consumer-1
```

It can reduce unnecessary rebalances during short restarts when the same member returns within the configured session timeout.

Static membership requires unique instance IDs within the consumer group.

**Interview point:** Rebalancing is not always a failure. It is a normal group coordination mechanism, but frequent unnecessary rebalancing can reduce application throughput.

---

## 8. Partition Assignment

Partition assignment determines which consumer in a group owns each partition.

Kafka uses partition assignment strategies to distribute partitions across consumers.

### Common assignment strategies

#### 8.1 Range assignor

Assigns partitions in ranges, generally grouped by topic.

Example:

```text
Topic: network-alarms
Partitions: 0, 1, 2, 3, 4, 5

Consumers: 2

Consumer 1:
  Partition 0
  Partition 1
  Partition 2

Consumer 2:
  Partition 3
  Partition 4
  Partition 5
```

#### 8.2 Round-robin assignor

Distributes partitions across consumers in a round-robin fashion.

```text
Consumer 1 -> Partition 0
Consumer 2 -> Partition 1
Consumer 1 -> Partition 2
Consumer 2 -> Partition 3
```

#### 8.3 Sticky assignor

Attempts to balance partitions while minimizing unnecessary partition movement during reassignment.

#### 8.4 Cooperative Sticky assignor

Combines sticky assignment behavior with cooperative rebalancing to reduce disruption.

### Assignment comparison

| Strategy | Main behavior |
|---|---|
| Range | Assigns contiguous partition ranges |
| Round-robin | Distributes partitions cyclically |
| Sticky | Balances while preserving existing assignments where possible |
| Cooperative Sticky | Sticky assignment with incremental cooperative movement |

### Important relationship between partitions and consumers

Suppose:

```text
Topic partitions = 6
Consumers in group = 3
```

Each consumer can receive approximately two partitions, depending on assignment.

But if:

```text
Topic partitions = 3
Consumers in group = 6
```

Only three consumers can receive partitions. The other three remain idle.

**Important:** A partition is assigned to at most one consumer within a consumer group at a time. Different consumer groups can independently consume the same partition.

---

## 9. Consumer Concurrency

Consumer concurrency means processing records in parallel to increase throughput.

There are two important levels:

1. Multiple consumer instances in a group.
2. Multiple processing threads inside an application.

### 9.1 Multiple consumer instances

Example:

```text
Topic: network-alarms
Partitions: 4

Consumer Group
     |
     +---- Consumer 1 ---> Partition 0
     |
     +---- Consumer 2 ---> Partition 1
     |
     +---- Consumer 3 ---> Partition 2
     |
     +---- Consumer 4 ---> Partition 3
```

Each consumer processes its assigned partitions.

This is a common way to scale Kafka consumption.

### 9.2 More consumers than partitions

Example:

```text
Partitions = 3
Consumers = 5
```

Only three consumers can be active for this topic within the group.

Two consumers remain idle.

To increase parallel consumption, the topic may need more partitions, provided the workload and ordering requirements support it.

### 9.3 Spring Kafka concurrency

Spring Kafka provides a concurrency property for listener containers.

```java
@KafkaListener(
    topics = "network-alarms",
    groupId = "alarm-processing-group",
    concurrency = "3"
)
public void consume(String message) {

    processAlarm(message);
}
```

This creates multiple consumer threads managed by the listener container.

The actual number of active consumers depends on available partitions and listener configuration.

### 9.4 Important thread-safety consideration

A Kafka consumer is not thread-safe.

Do not call `poll()`, `commitSync()`, or other consumer operations concurrently from arbitrary application threads.

A common architecture is:

```text
Kafka Consumer Thread
       |
       v
Poll Records
       |
       v
Dispatch Records
       |
       v
Worker Threads
       |
       v
Process Messages
       |
       v
Coordinate Completion
       |
       v
Commit Safe Offsets
```

If processing is moved to worker threads, offset management becomes more complex.

The application must ensure that it does not commit past records that are still being processed.

### Example ordering problem

Suppose a partition contains:

```text
Offset 10 -> Event A
Offset 11 -> Event B
Offset 12 -> Event C
```

If the application dispatches these to independent worker threads:

```text
Event A -> Processing time: 5 seconds
Event B -> Processing time: 1 second
Event C -> Processing time: 2 seconds
```

Completion order could become:

```text
B -> C -> A
```

This breaks business processing order even though Kafka delivered records in partition order.

Possible solutions:
- Process sequentially per partition.
- Use partition-specific worker queues.
- Track completion and commit only the highest contiguous completed offset.
- Use keyed processing with controlled concurrency.

### 9.5 Spring Kafka batch listeners

Spring Kafka also supports batch consumption.

```java
@KafkaListener(
    topics = "network-alarms",
    groupId = "alarm-processing-group"
)
public void consumeBatch(
    List<String> messages
) {

    for (String message : messages) {
        processAlarm(message);
    }
}
```

Batch processing can improve throughput by reducing per-message overhead.

However, error handling and offset management must account for partial batch failures.

---

## 10. Duplicate Processing

Kafka consumers can process the same message more than once.

This is common in at-least-once processing systems.

### Why do duplicate messages occur?

Consider this scenario:

1. Consumer reads offset 100.
2. Application processes the message successfully.
3. Application crashes before committing offset 101.
4. Consumer restarts.
5. Kafka delivers offset 100 again.

```text
First execution:

Kafka
  |
  v
Consumer
  |
  v
Process offset 100
  |
  v
Application crashes
  |
  X
Commit not completed


After restart:

Kafka
  |
  v
Consumer
  |
  v
Process offset 100 again
```

The same business operation can execute twice.

### Another duplicate scenario

A consumer may successfully update a database, but fail before committing its Kafka offset.

When it restarts, it processes the message again.

This creates a database-level duplicate risk.

### Example

Suppose a payment event is processed twice.

```text
Event ID: PAY-1001
Amount: 5000
```

Without duplicate protection:

```text
First processing:
Account balance updated by 5000

Second processing:
Account balance updated by 5000 again
```

This is a serious business correctness issue.

### How to handle duplicate processing

- Implement idempotent consumers.
- Use stable event IDs.
- Add database unique constraints.
- Store processed event IDs.
- Use transactions for deduplication and business updates.
- Use Kafka transactions for Kafka-to-Kafka workflows.
- Use an Outbox pattern for database-to-Kafka publishing.

**Important:** Kafka offset commits and external database transactions are not automatically atomic together.

---

## 11. Idempotent Consumers

An idempotent consumer ensures that processing the same event multiple times produces the same business result as processing it once.

In simple terms:

**Processing an event repeatedly should not create repeated business effects.**

### Example

Event:

```json
{
  "eventId": "EVT-1001",
  "deviceId": "DEVICE-101",
  "alarmType": "HIGH_CPU"
}
```

The consumer stores the event ID in a database.

Before processing:
- Check whether `EVT-1001` has already been processed.
- If yes, skip the duplicate.
- If no, perform the business operation and record the event ID.

### Basic database design

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

The primary key ensures that the same event ID cannot be recorded twice.

### Idempotent consumer flow

```text
Kafka Message
      |
      v
Read Event ID
      |
      v
Check Processed Events
      |
      +----------------+
      |                |
   Already           New Event
   Processed            |
      |                 v
      |            Business Update
      |                 |
      |                 v
      |            Save Event ID
      |                 |
      +--------+--------+
               |
               v
          Commit Offset
```

### Important: Use a single database transaction

Checking the event ID and performing the business update must be coordinated atomically.

Otherwise, two concurrent executions could both check the event ID before either inserts it.

### Spring Boot example

Entity:

```java
@Entity
@Table(name = "processed_events")
public class ProcessedEvent {

    @Id
    private String eventId;

    private LocalDateTime processedAt;

    protected ProcessedEvent() {
    }

    public ProcessedEvent(String eventId) {
        this.eventId = eventId;
        this.processedAt = LocalDateTime.now();
    }
}
```

Repository:

```java
public interface ProcessedEventRepository
        extends JpaRepository<ProcessedEvent, String> {
}
```

Service:

```java
@Service
public class AlarmProcessingService {

    private final ProcessedEventRepository eventRepository;
    private final AlarmRepository alarmRepository;

    public AlarmProcessingService(
        ProcessedEventRepository eventRepository,
        AlarmRepository alarmRepository
    ) {
        this.eventRepository = eventRepository;
        this.alarmRepository = alarmRepository;
    }

    @Transactional
    public void processAlarm(AlarmEvent event) {

        if (eventRepository.existsById(event.getEventId())) {
            return;
        }

        Alarm alarm = new Alarm();
        alarm.setDeviceId(event.getDeviceId());
        alarm.setAlarmType(event.getAlarmType());

        alarmRepository.save(alarm);

        eventRepository.save(
            new ProcessedEvent(event.getEventId())
        );
    }
}
```

This is a simplified example. For concurrent duplicate deliveries, the database primary key is the final protection. Handle unique-constraint violations as duplicate events and ensure the transaction rolls back correctly.

### Alternative approaches

| Approach | How it works |
|---|---|
| Processed event table | Stores unique event IDs |
| Unique database constraint | Prevents duplicate business records |
| Idempotency key | Identifies a logical operation |
| Upsert | Inserts or updates without creating duplicate rows |
| Natural business key | Uses a stable business identifier |
| Redis deduplication | Stores recently processed event IDs with an expiry |

### Redis-based deduplication

A consumer can use Redis `SET NX` to atomically claim an event ID.

Conceptual example:

```text
SET processed:EVT-1001 1 NX EX 86400
```

- `NX`: Set only if the key does not exist.
- `EX`: Set an expiration time.

If the key already exists, the consumer treats the event as a duplicate.

However, Redis-only deduplication has trade-offs:
- Keys may expire before delayed duplicates arrive.
- Redis and the business database are separate systems.
- A crash between claiming the event and completing the business update can cause lost processing.

For critical operations, database-level transactional deduplication is often safer.

---

## 12. Offset Commit and Database Transaction Problem

One of the most important production concepts is coordinating Kafka offset commits with database transactions.

Suppose a consumer updates PostgreSQL and then commits its Kafka offset.

```text
Kafka Consumer
      |
      v
Read Message
      |
      v
Update PostgreSQL
      |
      v
Commit Kafka Offset
```

### Failure scenario 1: Database update succeeds, offset commit fails

```text
1. Read message.
2. Update database successfully.
3. Application crashes.
4. Offset is not committed.
5. Message is delivered again.
```

Solution: Idempotent consumer.

### Failure scenario 2: Offset commit succeeds, database update fails

```text
1. Read message.
2. Commit offset.
3. Database update fails.
4. Message is not delivered again from the committed position.
```

This can result in lost business processing.

Solution: Commit only after successful processing.

### Recommended processing sequence

```text
Poll Kafka
    |
    v
Begin Database Transaction
    |
    v
Check Event ID
    |
    v
Perform Business Update
    |
    v
Save Processed Event ID
    |
    v
Commit Database Transaction
    |
    v
Commit Kafka Offset
```

If the database commits but Kafka offset commit fails, the event can be redelivered. The processed-event record prevents the business operation from happening again.

This is a practical at-least-once processing design with idempotent business effects.

---

## 13. Spring Boot Consumer Implementation

### Maven dependency

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

### application.yml

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092

    consumer:
      group-id: alarm-processing-group

      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer

      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer

      auto-offset-reset: earliest

      enable-auto-commit: false

      max-poll-records: 100

      properties:
        max.poll.interval.ms: 300000
        session.timeout.ms: 45000
        heartbeat.interval.ms: 15000

    listener:
      ack-mode: record
```

The timeout and concurrency values should be selected based on processing duration, Kafka version, and workload.

### Basic listener

```java
@Service
public class AlarmConsumerService {

    @KafkaListener(
        topics = "network-alarms",
        groupId = "alarm-processing-group"
    )
    public void consume(String message) {

        System.out.println(
            "Received alarm: " + message
        );

        processAlarm(message);
    }

    private void processAlarm(String message) {

        // Business processing
    }
}
```

### Manual acknowledgment

```java
@KafkaListener(
    topics = "network-alarms",
    groupId = "alarm-processing-group"
)
public void consume(
    String message,
    Acknowledgment acknowledgment
) {

    try {

        processAlarm(message);

        acknowledgment.acknowledge();

    } catch (Exception ex) {

        log.error("Message processing failed", ex);

        throw ex;
    }
}
```

Manual acknowledgment must be used with a compatible listener acknowledgment mode, such as `MANUAL` or `MANUAL_IMMEDIATE`, and appropriate container configuration.

Do not acknowledge a message before the business operation has succeeded.

### Concurrency configuration

```yaml
spring:
  kafka:
    listener:
      concurrency: 3
```

This configures listener concurrency. The number of active consumers is still constrained by the number of assigned partitions.

### Important Spring Kafka concepts

| Concept | Purpose |
|---|---|
| `@KafkaListener` | Declares a Kafka message listener |
| `KafkaListenerContainerFactory` | Configures listener containers |
| `ConcurrentKafkaListenerContainerFactory` | Supports concurrent listener containers |
| `Acknowledgment` | Supports manual acknowledgment |
| `DefaultErrorHandler` | Handles listener exceptions |
| `DeadLetterPublishingRecoverer` | Publishes failed records to a dead-letter topic |
| `KafkaTemplate` | Publishes messages |
| `AckMode` | Controls when offsets are acknowledged/committed |

---

## 14. Consumer Error Handling

Not every message can be processed successfully.

Common failure scenarios:
- Invalid JSON.
- Missing required fields.
- Database unavailable.
- External service timeout.
- Business validation failure.
- Unexpected application exception.

### Common error-handling strategies

**1. Retry**

Retry transient failures such as temporary database or network issues.

**2. Dead Letter Topic (DLT)**

Send records to a separate topic after retries are exhausted.

**3. Skip or recover**

For known non-retryable messages, record the failure and move forward according to business policy.

**4. Pause and resume**

Temporarily stop consumption when a downstream dependency is overloaded.

### Error-handling flow

```text
Kafka Message
     |
     v
Process Message
     |
     v
Success?
  /      \
Yes       No
 |         |
 v         v
Commit   Retry
Offset     |
           v
       Retry Limit?
        /       \
      No         Yes
      |           |
      v           v
    Retry       DLT
```

### Spring Kafka error handler example

```java
@Bean
public DefaultErrorHandler errorHandler(
    KafkaTemplate<Object, Object> kafkaTemplate
) {

    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(kafkaTemplate);

    FixedBackOff backOff =
        new FixedBackOff(1000L, 3L);

    return new DefaultErrorHandler(
        recoverer,
        backOff
    );
}
```

This illustrates retrying with a fixed delay and publishing a record to a dead-letter topic after retries are exhausted.

Production error handling should classify exceptions and configure appropriate recovery, DLT partitioning, and acknowledgment behavior.

---

## 15. Real-World Enterprise Scenario: Telecom Alarm Consumer

Consider a telecom monitoring platform.

The NMS service publishes alarm events to Kafka:

```json
{
  "eventId": "EVT-1001",
  "deviceId": "DEVICE-101",
  "alarmType": "HIGH_CPU",
  "severity": "CRITICAL"
}
```

A consumer group named `alarm-processing-group` processes these events.

### Architecture

```text
NMS Service
    |
    v
Kafka Topic: network-alarms
    |
    +-------------------+
    |                   |
    v                   v
Consumer 1           Consumer 2
    |                   |
    v                   v
Partition 0          Partition 1
    |                   |
    +---------+---------+
              |
              v
       Alarm Processing
              |
              v
       Check Event ID
              |
              v
       Update PostgreSQL
              |
              v
       Save Processed ID
              |
              v
       Commit Offset
              |
              v
       Compliance / Notification
```

### Recommended design

| Requirement | Design decision |
|---|---|
| Resume after restart | Commit offsets |
| Avoid skipped processing | Commit after successful processing |
| Prevent duplicate business operations | Idempotent consumer |
| Handle high volume | Multiple partitions and consumers |
| Monitor processing delay | Consumer lag metrics |
| Handle failures | Retry and DLT |
| Preserve device event order | Use `deviceId` as the producer key |
| Scale processing | Configure listener concurrency based on partition count |

### Production incident example

**Problem:** Consumer lag increased from 100 to 50,000 records.

**Investigation:**
1. Check consumer group lag by partition.
2. Check message production rate.
3. Check consumer processing rate.
4. Review database query latency.
5. Check whether one partition has disproportionately high lag.
6. Review recent consumer restarts and rebalance activity.

**Possible root cause:** A database query was taking several seconds for every alarm.

**Solution:**
- Add the missing database index.
- Optimize the query.
- Process records with controlled concurrency.
- Monitor lag and processing latency.

**Result:** The consumer processes records faster, and lag gradually returns to normal.

---

## 16. Consumer Performance Tuning

Consumer performance depends on:

- Partition count.
- Consumer instance count.
- Poll batch size.
- Processing time.
- Database throughput.
- Network latency.
- Offset commit frequency.
- Rebalance frequency.
- Downstream service availability.

### Important tuning properties

| Property | Tuning objective | Trade-off |
|---|---|---|
| `max.poll.records` | Control records per poll | Larger batches can take longer to process |
| `fetch.min.bytes` | Improve fetch efficiency | Can increase waiting latency |
| `fetch.max.wait.ms` | Control fetch waiting | Higher values may add latency |
| `max.partition.fetch.bytes` | Control fetch data per partition | Affects memory and throughput |
| `max.poll.interval.ms` | Allow sufficient processing time | Longer intervals can delay detection of stuck consumers |
| `session.timeout.ms` | Detect failed consumers | Longer timeout delays failure detection |
| `heartbeat.interval.ms` | Control heartbeat frequency | Must be compatible with session timeout |
| Listener concurrency | Increase parallel consumption | Cannot exceed useful partition parallelism |

### Consumer scaling example

```text
Topic partitions = 8

Consumers = 2
Average assignment = 4 partitions per consumer

Consumers = 4
Average assignment = 2 partitions per consumer

Consumers = 8
Average assignment = 1 partition per consumer

Consumers = 12
Active consumers = at most 8
Idle consumers = at least 4
```

Actual assignments depend on the configured partition assignor.

### Important performance rule

Adding consumers does not automatically improve throughput.

If the topic has only four partitions, adding ten consumers to the same group will not create ten-way parallel consumption for that topic.

---

## 17. Common Consumer Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Committing before processing | Can skip unprocessed records | Commit after successful processing |
| Assuming Kafka guarantees exactly-once database updates | Offset and database transactions are separate | Use idempotent processing |
| Ignoring consumer lag | Processing delays remain unnoticed | Monitor lag and event age |
| Long processing inside poll loop | Can exceed `max.poll.interval.ms` | Optimize or redesign processing |
| Creating too many consumers | Some consumers remain idle | Match concurrency to partition count |
| Sharing one consumer across threads | Kafka consumer is not thread-safe | Use one consumer per consumer thread |
| Ignoring rebalancing | Can cause processing pauses | Monitor and tune group behavior |
| Using random message IDs as keys | Related events may be spread across partitions | Use a business key when ordering matters |
| Ignoring poison messages | Repeated failures can block progress | Use retry and DLT strategies |
| Committing after only part of a batch succeeds | Can lose failed records | Track safe offsets carefully |
| Retrying permanent failures forever | Causes repeated processing and resource usage | Classify exceptions |

---

## 18. Interview Questions and Answers

### Q1. What is a Kafka consumer?

A Kafka consumer reads records from Kafka topics and processes them. It subscribes to topics, polls records, manages offsets, and participates in consumer group coordination.

### Q2. What is a consumer group?

A consumer group is a collection of consumers that share the processing of topic partitions. Kafka assigns each partition to at most one consumer in the group at a time.

Different consumer groups can independently consume the same topic.

### Q3. What is polling in Kafka?

Polling is how a consumer fetches records from Kafka brokers using the `poll()` method. The application processes the returned records and continues polling.

### Q4. What is an offset?

An offset is a position identifier for a record within a partition. Kafka uses committed offsets to resume consumption after restarts.

### Q5. What is the difference between current position and committed offset?

Current position is the next record position the consumer will fetch. Committed offset is the position saved for recovery.

The committed offset represents the next record to consume.

### Q6. What is the difference between automatic and manual commit?

Automatic commit periodically saves offsets through the Kafka client.

Manual commit gives the application control over when offsets are saved. Manual commit after successful processing is generally safer for reliable business processing.

### Q7. What happens if a consumer crashes before committing an offset?

After restart or reassignment, Kafka can deliver the record again. This can result in duplicate processing.

### Q8. What is consumer lag?

Consumer lag measures the difference between the latest partition position and consumer progress.

High lag means the consumer group is falling behind.

### Q9. How do you troubleshoot high consumer lag?

I check:
- Lag by partition.
- Production and consumption rates.
- Message processing latency.
- Database performance.
- External API latency.
- Consumer errors.
- Rebalance frequency.
- Partition distribution.

Then I identify the bottleneck and optimize processing or scale consumers appropriately.

### Q10. What is rebalancing?

Rebalancing is the process of redistributing partitions among consumers when group membership or assignment changes.

It can happen when consumers join, leave, fail, or exceed the allowed polling interval.

### Q11. What is the difference between eager and cooperative rebalancing?

Eager rebalancing can revoke all partition assignments before reassignment. Cooperative rebalancing incrementally moves only the necessary partitions, reducing disruption.

### Q12. What is `max.poll.interval.ms`?

It defines the maximum time between calls to `poll()`. If the consumer does not poll within this interval, it can lose its group membership and trigger reassignment.

### Q13. What is `session.timeout.ms`?

It is used to detect a consumer that has stopped sending heartbeats. If the coordinator does not receive heartbeats within the configured timeout, the consumer can be considered failed.

### Q14. Can the number of consumers be greater than the number of partitions?

Yes, but consumers beyond the number of available partitions remain idle within that group for that topic.

### Q15. Is KafkaConsumer thread-safe?

No. A Kafka consumer should generally be owned by a single thread. Worker threads can process records, but consumer operations and offset management require careful coordination.

### Q16. Why does duplicate processing happen?

A consumer may successfully process a record but crash before committing its offset. When it restarts, Kafka delivers the record again.

### Q17. What is an idempotent consumer?

An idempotent consumer ensures that processing the same event multiple times does not create duplicate business effects.

It can use event IDs, database unique constraints, and transactional deduplication.

### Q18. How do you prevent duplicate database updates?

Use a stable event ID and store processed IDs in the same database transaction as the business update. A unique constraint protects against concurrent duplicate deliveries.

### Q19. Does manual offset commit guarantee exactly-once processing?

No. Manual commit after successful processing generally gives at-least-once processing. Duplicate delivery can still happen if the application fails after the business operation but before the offset commit.

### Q20. How would you design a reliable Kafka consumer for critical network alarms?

I would:
- Use a dedicated consumer group.
- Select a suitable partition count.
- Use `deviceId` as the producer key for ordering.
- Disable automatic commits.
- Commit offsets after successful processing.
- Implement event-ID-based deduplication.
- Use database transactions.
- Configure retries and a DLT.
- Monitor lag, processing latency, and failures.
- Scale listener concurrency based on partition count.

---

## 19. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Consumer | Reads records from Kafka |
| Pull model | Consumer fetches records |
| `poll()` | Fetches available records |
| `group.id` | Identifies consumer group |
| Offset | Record position in partition |
| `__consumer_offsets` | Internal topic storing group offsets |
| `auto.offset.reset` | Starting behavior when no valid offset exists |
| `earliest` | Start from earliest available offset |
| `latest` | Start from new records |
| Auto commit | Automatically commits offsets periodically |
| Manual commit | Application controls offset commits |
| `commitSync()` | Blocking commit |
| `commitAsync()` | Asynchronous commit |
| Consumer lag | Difference between log end position and consumer progress |
| Rebalancing | Redistributes partitions |
| Partition assignment | Decides which consumer owns each partition |
| Range assignor | Assigns partition ranges |
| Round-robin | Distributes partitions cyclically |
| Sticky assignor | Minimizes partition movement |
| Cooperative rebalance | Moves partitions incrementally |
| `max.poll.records` | Maximum records returned by one poll |
| `max.poll.interval.ms` | Maximum interval between polls |
| Consumer concurrency | Parallel consumption |
| Duplicate processing | Same record processed more than once |
| Idempotent consumer | Prevents repeated business effects |
| DLT | Stores records that cannot be processed successfully |

### Important configurations to remember

```properties
bootstrap.servers=localhost:9092

group.id=alarm-processing-group

enable.auto.commit=false

auto.offset.reset=earliest

max.poll.records=100

max.poll.interval.ms=300000

session.timeout.ms=45000

heartbeat.interval.ms=15000

fetch.min.bytes=1

fetch.max.wait.ms=500
```

These are illustrative values. Production settings should be selected based on processing time, message size, Kafka version, and throughput requirements.

---

## 20. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] Kafka consumer architecture and polling.
- [ ] Consumer configuration and important properties.
- [ ] Difference between `earliest`, `latest`, and `none`.
- [ ] How Kafka offsets work.
- [ ] Where consumer offsets are stored.
- [ ] Difference between current position and committed offset.
- [ ] Automatic vs manual offset commit.
- [ ] Difference between `commitSync()` and `commitAsync()`.
- [ ] How consumer lag is calculated and monitored.
- [ ] Reasons for high consumer lag.
- [ ] Consumer group rebalancing.
- [ ] Eager vs cooperative rebalancing.
- [ ] Range, round-robin, and sticky assignment.
- [ ] Relationship between partition count and consumer concurrency.
- [ ] Why Kafka consumers are not thread-safe.
- [ ] How `max.poll.interval.ms` and `session.timeout.ms` work.
- [ ] Why duplicate processing happens.
- [ ] How to build an idempotent consumer.
- [ ] How to coordinate database transactions and offset commits.
- [ ] How to implement retries and a dead-letter topic.
- [ ] How to troubleshoot high consumer lag in production.
- [ ] How to implement consumers using Spring Kafka.

**Most important interview takeaway:** Kafka consumer reliability depends on processing records successfully, committing only safe offsets, handling rebalances, monitoring lag, and making business operations idempotent. Kafka can redeliver records; your application must be prepared to handle duplicates safely.

# 11.4 Advanced Kafka

## 1. At-Most-Once Delivery

At-most-once delivery means a message is processed zero or one time.

The system avoids retrying uncertain operations, so duplicate processing is minimized, but message loss is possible.

### Processing flow

```text
Kafka Topic
    |
    v
Consumer Poll
    |
    v
Commit Offset
    |
    v
Process Message
    |
    v
Success or Failure
```

### Failure scenario

1. Consumer reads offset 100.
2. Consumer commits offset 101.
3. Application crashes before processing offset 100.
4. Consumer restarts from offset 101.
5. Offset 100 is skipped.

### Characteristics

- Duplicate processing is avoided by the delivery strategy.
- Message loss is possible.
- Lower recovery overhead.
- Suitable when occasional loss is acceptable.

### Use cases

- Non-critical telemetry.
- Temporary monitoring metrics.
- Best-effort analytics events.

**Interview point:** At-most-once prioritizes avoiding duplicate processing over guaranteed processing.

---

## 2. At-Least-Once Delivery

At-least-once delivery means a message is processed one or more times.

The system retries or replays messages to avoid losing work, but duplicates can occur.

### Processing flow

```text
Kafka Topic
    |
    v
Consumer Poll
    |
    v
Process Message
    |
    v
Success?
  /      \
Yes       No
 |         |
 v         v
Commit    Retry /
Offset    Reprocess
```

### Failure scenario

1. Consumer reads offset 100.
2. Consumer processes the message successfully.
3. Application crashes before committing offset 101.
4. Consumer restarts.
5. Kafka delivers offset 100 again.

The same business operation may execute twice.

### Characteristics

- Designed to avoid losing unprocessed messages.
- Duplicate processing is possible.
- Requires idempotent business operations.
- Common in enterprise event-driven systems.

### How to handle duplicates

- Use a unique event ID.
- Maintain a processed-event table.
- Use database unique constraints.
- Implement idempotent consumers.
- Use transactional database operations.

### Example

```json
{
  "eventId": "PAY-1001",
  "accountId": "ACC-101",
  "amount": 5000,
  "eventType": "PAYMENT_COMPLETED"
}
```

The consumer checks whether `PAY-1001` has already been processed before applying the business update.

---

## 3. Exactly-Once Semantics (EOS)

Exactly-once semantics aim to ensure that a logical processing operation does not create duplicate committed effects within a supported transactional boundary.

Kafka supports exactly-once processing for Kafka-to-Kafka workflows using producer idempotence, transactions, and correct offset management.

### Example architecture

Suppose an application:
1. Reads network alarms from an input topic.
2. Calculates alarm severity.
3. Publishes processed alarms to an output topic.
4. Commits the input offsets.

```text
Input Topic
     |
     v
Kafka Consumer
     |
     v
Process Event
     |
     v
Kafka Transaction
     |
     +------> Output Topic
     |
     +------> Input Offset Commit
```

The output records and consumed offsets are committed atomically.

### Why is this important?

Without a transaction, the application might:
- Publish output successfully.
- Crash before committing input offsets.
- Read the same input event again.
- Publish duplicate output.

Kafka transactions prevent this inconsistency within the Kafka transaction boundary.

### Important configuration

Producer:

```properties
enable.idempotence=true
transactional.id=alarm-processor-1
```

Consumer:

```properties
enable.auto.commit=false
isolation.level=read_committed
```

### Important distinction

Exactly-once semantics do not mean that application code executes only once.

The application may execute processing logic more than once after failures. The guarantee concerns committed transactional effects visible within the supported Kafka workflow.

---

## 4. Exactly-Once Semantics and Their Boundaries

This is one of the most important Kafka interview topics.

Kafka exactly-once semantics have a defined boundary.

### 4.1 Kafka-to-Kafka processing

Example:

```text
Input Topic
     |
     v
Consumer
     |
     v
Transformation
     |
     v
Output Topic
     |
     v
Transactional Offset Commit
```

Kafka transactions can atomically coordinate:
- Output records.
- Input consumer offsets.

This supports exactly-once processing when the producer and consumer are configured and implemented correctly.

### 4.2 Kafka-to-database processing

Consider:

```text
Kafka
  |
  v
Consumer
  |
  v
PostgreSQL
  |
  v
Commit Kafka Offset
```

There are two independent transaction systems:

- Kafka offset transaction.
- PostgreSQL database transaction.

Kafka cannot automatically commit both as one atomic transaction.

### Failure scenario

1. Consumer reads a payment event.
2. PostgreSQL updates the account balance.
3. Database transaction commits.
4. Application crashes before Kafka offset commit.
5. Kafka redelivers the event.
6. Database update may happen again.

### Solution: Idempotent consumer

Use a stable event ID and a database transaction.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

The consumer performs the following operations in one database transaction:

```text
Begin DB Transaction
       |
       v
Check/Insert Event ID
       |
       v
Apply Business Update
       |
       v
Commit DB Transaction
       |
       v
Commit Kafka Offset
```

If the offset commit fails, Kafka can redeliver the event. The database deduplication mechanism prevents the business operation from being repeated.

### 4.3 Kafka-to-external API processing

Example:

```text
Kafka Consumer
      |
      v
Call Payment API
      |
      v
Commit Kafka Offset
```

If the API call succeeds but the application crashes before offset commit, the API may be called again.

Use:
- External API idempotency keys.
- Stable business operation IDs.
- Durable processing state.
- Reconciliation where necessary.

### Exactly-once boundaries

| Integration | Exactly-once capability |
|---|---|
| Kafka producer retries | Idempotent producer suppresses supported retry duplicates |
| Kafka-to-Kafka | Transactions can atomically coordinate output and input offsets |
| Kafka-to-database | Requires database-side idempotency or coordination |
| Kafka-to-REST API | Requires API idempotency and recovery design |
| Kafka-to-file system | Requires file-level atomicity and deduplication strategy |

**Interview point:** Kafka provides powerful exactly-once capabilities inside Kafka. End-to-end exactly-once across independent systems requires additional application-level design.

---

## 5. Kafka Transactions

Kafka transactions allow a producer to publish multiple records atomically.

They can also include consumed offsets, enabling transactional Kafka-to-Kafka processing.

### Without transactions

```text
Producer
   |
   +----> Output Topic A
   |
   +----> Output Topic B
```

Suppose the first write succeeds and the second fails.

The application can leave partially published output.

### With transactions

```text
Begin Transaction
       |
       +----> Write Topic A
       |
       +----> Write Topic B
       |
       +----> Send Consumer Offsets
       |
       v
Commit Transaction
```

If the transaction commits, its records and offsets become committed together.

If it aborts, transactional output records are not visible to `read_committed` consumers.

### Important producer configuration

```java
Properties props = new Properties();

props.put(
    ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
    "localhost:9092"
);

props.put(
    ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

props.put(
    ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
    StringSerializer.class.getName()
);

props.put(
    ProducerConfig.TRANSACTIONAL_ID_CONFIG,
    "alarm-processor-1"
);

KafkaProducer<String, String> producer =
    new KafkaProducer<>(props);
```

### Transaction example

```java
producer.initTransactions();

try {

    producer.beginTransaction();

    producer.send(
        new ProducerRecord<>(
            "processed-alarms",
            "DEVICE-101",
            "ALARM_PROCESSED"
        )
    );

    producer.send(
        new ProducerRecord<>(
            "audit-events",
            "DEVICE-101",
            "ALARM_AUDITED"
        )
    );

    producer.commitTransaction();

} catch (Exception ex) {

    producer.abortTransaction();

    throw ex;
}
```

### Kafka-to-Kafka processing with offsets

A transactional consumer-producer application can:
1. Poll input records.
2. Process records.
3. Produce output records.
4. Send consumed offsets to the transaction.
5. Commit the transaction.

Conceptual code:

```java
producer.beginTransaction();

try {

    ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofSeconds(1));

    for (ConsumerRecord<String, String> record : records) {

        String output = transform(record.value());

        producer.send(
            new ProducerRecord<>(
                "processed-alarms",
                record.key(),
                output
            )
        );
    }

    producer.sendOffsetsToTransaction(
        currentOffsets(consumer),
        consumer.groupMetadata()
    );

    producer.commitTransaction();

} catch (Exception ex) {

    producer.abortTransaction();

    throw ex;
}
```

`currentOffsets()` is illustrative application logic that must calculate the next safe offset for every processed partition.

### Important transaction concepts

| Concept | Purpose |
|---|---|
| `transactional.id` | Identifies a transactional producer |
| `initTransactions()` | Initializes transactional state |
| `beginTransaction()` | Starts a transaction |
| `commitTransaction()` | Commits the transaction |
| `abortTransaction()` | Aborts the transaction |
| `sendOffsetsToTransaction()` | Includes consumer offsets in the transaction |
| `read_committed` | Reads only committed transactional records |

### Transactional ID and fencing

Transactional IDs must be stable and unique for concurrently active logical producer instances.

If another producer starts using the same transactional ID, Kafka can fence the older producer using producer epochs.

This prevents an obsolete producer instance from continuing to write transactionally.

**Important:** A transactional ID should not be randomly generated on every restart when the application relies on transactional producer identity and fencing.

---

## 6. Dead-Letter Topics (DLT)

A Dead-Letter Topic stores messages that cannot be processed successfully after the configured retry and recovery attempts.

It is commonly used to prevent one permanently failing record from blocking normal processing.

### Why do we need a DLT?

Consider a consumer processing alarm events.

```json
{
  "eventId": "EVT-1001",
  "deviceId": "DEVICE-101",
  "severity": "INVALID_VALUE"
}
```

Suppose the consumer cannot deserialize or validate the message.

Repeatedly retrying the same invalid event will waste resources.

Instead, after the configured recovery attempts, the record can be published to a DLT.

### DLT architecture

```text
Main Topic
    |
    v
Consumer
    |
    v
Processing
    |
    v
Success?
  /      \
Yes       No
 |         |
 v         v
Commit   Retry
Offset     |
           v
       Retry Exhausted
           |
           v
      Dead-Letter Topic
           |
           v
      Investigation
```

### Naming convention

```text
network-alarms
network-alarms.DLT
```

### What should a DLT record contain?

- Original key.
- Original value.
- Original topic.
- Original partition.
- Original offset.
- Original timestamp.
- Exception class.
- Error message.
- Failure timestamp.
- Retry count, where available.

This metadata helps with debugging and replay.

### Spring Kafka DLT example

```java
@Bean
public DeadLetterPublishingRecoverer recoverer(
    KafkaTemplate<Object, Object> kafkaTemplate
) {

    return new DeadLetterPublishingRecoverer(
        kafkaTemplate
    );
}
```

Configure an error handler:

```java
@Bean
public DefaultErrorHandler errorHandler(
    DeadLetterPublishingRecoverer recoverer
) {

    FixedBackOff backOff =
        new FixedBackOff(1000L, 3L);

    return new DefaultErrorHandler(
        recoverer,
        backOff
    );
}
```

This illustrates a fixed retry delay and DLT recovery. Production configuration must account for exception classification, DLT partition availability, serialization, and recovery failures.

### DLT operational best practices

- Monitor DLT message count.
- Alert when new messages arrive.
- Store original failure details.
- Investigate root causes.
- Correct invalid data or application bugs.
- Replay records only after fixing the problem.
- Make replay operations idempotent.

**Interview point:** A DLT is not a place to permanently forget messages. It is a controlled failure-handling mechanism that supports investigation and recovery.

---

## 7. Retry Topics

Retry topics provide a mechanism to retry failed messages asynchronously using separate Kafka topics.

Instead of blocking the main consumer thread during repeated retries, a failed record is routed to a retry topic.

### Why use retry topics?

Suppose an alarm consumer calls an external compliance service.

The service is temporarily unavailable.

If the consumer blocks for a long time retrying the same event, other messages may also be delayed.

Retry topics allow the application to schedule another processing attempt later.

### Retry topic architecture

```text
Main Topic
    |
    v
Main Consumer
    |
    v
External API Call
    |
    v
Success?
  /      \
Yes       No
 |         |
 v         v
Commit   Retry Topic
           |
           v
       Wait / Delay
           |
           v
       Retry Consumer
           |
           v
       Process Again
           |
       +---+---+
       |       |
    Success  Failure
       |       |
       v       v
     Done   Next Retry
               |
               v
              DLT
```

### Example topic structure

```text
network-alarms
network-alarms-retry-1
network-alarms-retry-2
network-alarms-retry-3
network-alarms.DLT
```

### Retry strategy

| Retry level | Example delay |
|---|---:|
| Retry 1 | 10 seconds |
| Retry 2 | 1 minute |
| Retry 3 | 5 minutes |
| Final failure | DLT |

These are example delays, not fixed Kafka defaults.

### Retry topics vs in-memory retry

| Feature | In-memory retry | Retry topics |
|---|---|---|
| Delay mechanism | Consumer/application thread | Separate Kafka topic |
| Consumer blocking | Can block processing | Main consumer can continue |
| Durability | Depends on implementation | Retry record is stored in Kafka |
| Operational complexity | Lower | Higher |
| Ordering | Easier to preserve sequentially | Can change business processing order |

### Important ordering consideration

Suppose a partition contains:

```text
Offset 10 -> Event A
Offset 11 -> Event B
Offset 12 -> Event C
```

Event A fails and moves to a retry topic.

Events B and C may be processed before A succeeds.

Therefore, retry topics can break original business processing order.

If strict per-entity ordering is required, design retries carefully:
- Pause processing for the affected partition or key.
- Use partition-specific retry handling.
- Use sequence numbers.
- Prevent later events from overtaking earlier events where necessary.

### Spring Kafka retry topic example

```java
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(
        delay = 1000,
        multiplier = 2.0
    ),
    dltTopicSuffix = ".DLT"
)
@KafkaListener(
    topics = "network-alarms",
    groupId = "alarm-processing-group"
)
public void consume(String message) {

    processAlarm(message);
}
```

This uses Spring Kafka's retry-topic mechanism. The exact topic creation and configuration behavior depends on the Spring Kafka version and application setup.

### Retry topics vs DLT

- Retry topic: Used for another processing attempt.
- DLT: Used after retries are exhausted or when a record cannot be recovered through normal processing.

---

## 8. Schema Registry

Schema Registry is a service that stores, manages, and validates message schemas used by producers and consumers.

It is commonly used with:
- Avro.
- Protobuf.
- JSON Schema.

### Why is Schema Registry needed?

Consider a producer publishing this JSON:

```json
{
  "deviceId": "DEVICE-101",
  "severity": "CRITICAL"
}
```

Later, the producer changes the schema:

```json
{
  "deviceId": "DEVICE-101",
  "severity": "CRITICAL",
  "region": "BENGALURU"
}
```

What happens to consumers built against the older schema?

Without schema compatibility management, schema evolution can break downstream applications.

Schema Registry helps control this evolution.

### Architecture

```text
Producer
    |
    v
Schema Registry
    |
    v
Validate / Register Schema
    |
    v
Serialize Message
    |
    v
Kafka Topic
    |
    v
Consumer
    |
    v
Schema Registry
    |
    v
Deserialize Message
```

### Main responsibilities

- Store schemas.
- Assign schema IDs.
- Validate compatibility.
- Support schema evolution.
- Prevent incompatible schema changes.
- Allow producers and consumers to share data contracts.

### Schema evolution example

Version 1:

```json
{
  "deviceId": "DEVICE-101",
  "severity": "CRITICAL"
}
```

Version 2:

```json
{
  "deviceId": "DEVICE-101",
  "severity": "CRITICAL",
  "region": "BENGALURU"
}
```

Adding an optional field with a suitable default is generally safer than changing or removing an existing required field.

### Schema compatibility modes

| Mode | Meaning |
|---|---|
| BACKWARD | New schema can read data written with the previous schema |
| FORWARD | Previous schema can read data written with the new schema |
| FULL | Both backward and forward compatible |
| NONE | No compatibility checks |

Some registries also support transitive compatibility modes, which check compatibility against more than just the immediately preceding schema.

### Why compatibility matters

In microservices, producers and consumers may be deployed independently.

For example:
- NMS producer is deployed today.
- Alarm consumer is deployed tomorrow.
- Compliance consumer is deployed next week.

Schema compatibility prevents one service's deployment from unexpectedly breaking others.

---

## 9. Avro

Apache Avro is a schema-based data serialization system commonly used with Kafka.

It defines the structure of records using JSON-based schema definitions and serializes data into a compact binary representation.

### Avro schema example

```json
{
  "type": "record",
  "name": "NetworkAlarm",
  "namespace": "com.example.kafka",
  "fields": [
    {
      "name": "eventId",
      "type": "string"
    },
    {
      "name": "deviceId",
      "type": "string"
    },
    {
      "name": "severity",
      "type": "string"
    },
    {
      "name": "region",
      "type": ["null", "string"],
      "default": null
    }
  ]
}
```

### How Avro works

1. Define an Avro schema.
2. Register the schema in Schema Registry.
3. Producer serializes the record using the schema.
4. Serialized bytes are published to Kafka.
5. Consumer retrieves the schema information.
6. Consumer deserializes the record.

### Advantages

- Compact binary format.
- Schema evolution support.
- Good performance.
- Suitable for high-volume event systems.
- Strong integration with Kafka ecosystem tools.

### Disadvantages

- Requires schema management.
- Binary payloads are not directly human-readable.
- Consumers need compatible schema handling.

### When to use Avro

Use Avro when:
- Event volume is high.
- Compact payloads are valuable.
- Multiple services share event contracts.
- Schema evolution needs to be controlled.

---

## 10. Protocol Buffers (Protobuf)

Protocol Buffers is a language-neutral serialization format developed by Google.

It defines message structures using `.proto` files and serializes messages into compact binary data.

### Protobuf schema example

```protobuf
syntax = "proto3";

message NetworkAlarm {

    string event_id = 1;

    string device_id = 2;

    string severity = 3;

    string region = 4;
}
```

### How Protobuf works

1. Define a `.proto` schema.
2. Generate Java classes using the Protobuf compiler.
3. Populate the generated objects.
4. Serialize the object into bytes.
5. Publish bytes to Kafka.
6. Consumer deserializes using compatible generated classes.

### Java example

```java
NetworkAlarm alarm =
    NetworkAlarm.newBuilder()
        .setEventId("EVT-1001")
        .setDeviceId("DEVICE-101")
        .setSeverity("CRITICAL")
        .setRegion("BENGALURU")
        .build();

byte[] payload = alarm.toByteArray();
```

### Advantages

- Compact binary format.
- High serialization/deserialization performance.
- Strongly typed generated classes.
- Supports multiple programming languages.
- Good tooling for schema evolution.

### Important schema evolution rule

Do not casually reuse or change field numbers.

Field numbers identify fields in the wire format. Removing a field should generally involve reserving its number and name rather than reusing them.

### When to use Protobuf

- High-performance systems.
- Multi-language microservices.
- Strongly typed event contracts.
- Systems already using Protobuf or gRPC.

---

## 11. JSON Schema

JSON Schema defines the expected structure and validation rules for JSON documents.

It describes:
- Required fields.
- Data types.
- Allowed values.
- Field constraints.
- Nested objects.
- Array structures.

### Example JSON Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": [
    "eventId",
    "deviceId",
    "severity"
  ],
  "properties": {
    "eventId": {
      "type": "string"
    },
    "deviceId": {
      "type": "string"
    },
    "severity": {
      "type": "string",
      "enum": [
        "LOW",
        "MEDIUM",
        "HIGH",
        "CRITICAL"
      ]
    },
    "region": {
      "type": "string"
    }
  }
}
```

### Advantages

- Human-readable JSON.
- Easy debugging.
- Good integration with REST APIs.
- Explicit validation rules.
- Familiar to JavaScript and Java developers.

### Disadvantages

- JSON payloads can be larger than binary formats.
- Serialization can require more processing.
- Compatibility depends on schema design and registry configuration.

---

## 12. Avro vs Protobuf vs JSON Schema

| Feature | Avro | Protobuf | JSON Schema |
|---|---|---|---|
| Format | Binary | Binary | JSON-based |
| Schema definition | Avro JSON schema | `.proto` | JSON Schema document |
| Human-readable messages | No, not directly | No, not directly | Yes |
| Payload size | Compact | Compact | Generally larger |
| Performance | High | High | Depends on implementation |
| Code generation | Supported | Commonly used | Optional/tool-dependent |
| Schema evolution | Supported | Supported | Supported through compatibility rules |
| Common use | Kafka event pipelines | High-performance services | JSON-centric integrations |

### How to choose

- Choose Avro for Kafka-centric data pipelines with schema evolution.
- Choose Protobuf for strongly typed, high-performance, multi-language systems.
- Choose JSON Schema when human readability and JSON compatibility are important.

There is no universally best format. The choice depends on interoperability, tooling, payload size, performance, and team requirements.

---

## 13. Kafka Streams

Kafka Streams is a Java library for building stream-processing applications using Kafka.

It allows applications to read events, transform them, aggregate them, join streams, and write results back to Kafka.

It is not a separate Kafka broker or a separate cluster.

### Example use case

A telecom platform receives network alarm events.

The application wants to:
- Count critical alarms per device.
- Calculate alarm frequency.
- Identify devices with repeated failures.
- Generate aggregated alerts.

Kafka Streams can process these events continuously.

### Architecture

```text
Input Topic
    |
    v
Kafka Streams Application
    |
    v
Filter
    |
    v
Transform
    |
    v
Group By Device
    |
    v
Aggregate
    |
    v
Output Topic
```

### Important Kafka Streams concepts

| Concept | Meaning |
|---|---|
| KStream | Continuous stream of records |
| KTable | Changelog-backed table representing the latest value per key |
| GlobalKTable | Table replicated across application instances |
| Processor API | Lower-level API for custom processing |
| State Store | Local state used by stream processing |
| Windowing | Groups records into time-based windows |
| Join | Combines related streams or tables |
| Topology | Processing graph of source, transformation, and sink operations |

### KStream

A KStream represents an unbounded sequence of records.

Example:

```java
KStream<String, String> alarms =
    builder.stream("network-alarms");
```

Each new record is an independent event in the stream.

### KTable

A KTable represents the latest value for each key, backed by a changelog stream.

Example:

```java
KTable<String, String> deviceStatus =
    builder.table("device-status");
```

If the same key is updated, the table reflects its latest value.

### KStream vs KTable

| Feature | KStream | KTable |
|---|---|---|
| Model | Event stream | Latest state per key |
| Records | Every event matters | Updates replace previous value for a key |
| Example | Alarm history | Current device status |
| Typical use | Event transformations | State and aggregation |

### Basic Kafka Streams example

```java
StreamsBuilder builder = new StreamsBuilder();

KStream<String, String> alarms =
    builder.stream("network-alarms");

KStream<String, String> criticalAlarms =
    alarms.filter(
        (key, value) -> value.contains("CRITICAL")
    );

criticalAlarms.to("critical-alarms");

KafkaStreams streams =
    new KafkaStreams(
        builder.build(),
        properties
    );

streams.start();
```

This is a simplified example. Production code should configure application identity, serialization, error handling, shutdown, and processing guarantees.

### Kafka Streams benefits

- Java-native stream processing.
- No separate processing cluster required.
- Supports stateful and stateless transformations.
- Supports joins and aggregations.
- Integrates with Kafka transactions and exactly-once processing configuration.

---

## 14. Stream Processing

Stream processing means continuously processing events as they arrive instead of waiting for a complete batch.

### Batch processing vs stream processing

| Feature | Batch processing | Stream processing |
|---|---|---|
| Input | Large collection of records | Continuous events |
| Execution | Scheduled or periodic | Continuous |
| Latency | Usually higher | Can be low |
| Example | Daily compliance report | Real-time alarm detection |
| Processing | Large batches | Individual or micro-batches |

### Example

Suppose 10,000 network devices publish monitoring events.

Stream processing can:
- Count alarms per device.
- Calculate average CPU utilization.
- Detect repeated failures.
- Identify abnormal traffic.
- Generate real-time notifications.

### Stateless processing

Each event is processed independently.

Example:

```text
Input Event
    |
    v
Validate
    |
    v
Transform
    |
    v
Output Event
```

Examples:
- Filtering.
- Mapping.
- Data enrichment using record-local information.

### Stateful processing

The application maintains information across events.

Example:

```text
DEVICE-101:
  Alarm count = 5
  Critical alarm count = 2
  Average CPU = 87%
```

Stateful operations include:
- Aggregation.
- Windowing.
- Joins.
- Counting.
- Session tracking.

### Windowing

Windowing groups events based on time.

Common types:

**1. Tumbling window**

Fixed-size, non-overlapping windows.

```text
10:00-10:05
10:05-10:10
10:10-10:15
```

**2. Hopping window**

Fixed-size windows that overlap at a defined interval.

```text
10:00-10:05
10:02-10:07
10:04-10:09
```

**3. Sliding window**

Windows are based on a moving time range and updated as relevant events arrive.

**4. Session window**

Groups events based on activity separated by an inactivity gap.

### Event time vs processing time

| Concept | Meaning |
|---|---|
| Event time | When the event actually occurred |
| Processing time | When the application processed the event |
| Ingestion time | When the event entered the processing system |

Example:

A network device generates an alarm at 10:00, but network delay causes the event to reach Kafka at 10:03.

- Event time: 10:00.
- Ingestion time: 10:03.
- Processing time: Depends on when the consumer handles it.

For accurate real-time analytics, event time and late-arriving event handling are important.

### Watermarks

A watermark estimates how far event time has progressed and helps a stream-processing system decide when to close time windows.

Watermarks are important when events can arrive late or out of order.

---

## 15. Log Compaction

Kafka log compaction retains the latest value for each key rather than retaining every historical update indefinitely.

It is useful when the topic represents the latest state of an entity.

### Example

Suppose the topic contains:

```text
Key: DEVICE-101
Value: ACTIVE

Key: DEVICE-102
Value: INACTIVE

Key: DEVICE-101
Value: MAINTENANCE

Key: DEVICE-101
Value: ACTIVE
```

After compaction, Kafka can retain the latest record for each key:

```text
Key: DEVICE-101
Value: ACTIVE

Key: DEVICE-102
Value: INACTIVE
```

### How compaction works

Kafka's background log cleaner:
1. Examines eligible log segments.
2. Identifies older records with keys superseded by newer records.
3. Removes obsolete records during compaction.
4. Retains the latest known value for each key, subject to compaction and tombstone rules.

Compaction is asynchronous. It does not immediately remove older records when a new value arrives.

### Configuration

```properties
cleanup.policy=compact
```

### Use cases

- Latest customer profile.
- Current device status.
- Account configuration.
- Latest product metadata.
- Materialized state snapshots.

### Tombstones

A tombstone is a record with a non-null key and a null value.

Example:

```text
Key: DEVICE-101
Value: null
```

It represents deletion of that key from a compacted topic.

Tombstones are retained for a configured period, such as `delete.retention.ms`, to allow consumers to observe deletions before the tombstone is eventually cleaned up.

### Compaction vs normal retention

| Feature | Compaction | Time/size retention |
|---|---|---|
| Main purpose | Preserve latest value per key | Delete old log data |
| Key requirement | Keys are important | Keys are optional |
| Historical data | Older superseded values can be removed | Records are removed based on age or size |
| Common use | Latest entity state | Event history |

### Important point

Compaction does not guarantee that only one physical record per key exists at every moment. It is a background cleanup process.

---

## 16. Retention

Kafka retention controls how long records remain available in a topic.

Unlike a traditional message queue, Kafka generally retains records independently of whether a consumer has processed them.

### Retention configuration

```properties
retention.ms=604800000
```

This represents seven days.

Another configuration:

```properties
retention.bytes=1073741824
```

This represents approximately 1 GB per partition.

### Cleanup policies

Kafka supports two important cleanup policies.

**1. Delete**

```properties
cleanup.policy=delete
```

Old log segments are deleted according to time- or size-based retention policies.

**2. Compact**

```properties
cleanup.policy=compact
```

Older values for keys can be removed while retaining the latest value.

**3. Compact and delete**

```properties
cleanup.policy=compact,delete
```

Combines compaction and time/size-based deletion behavior.

### Retention vs consumer offset

Suppose:

```text
Topic retention = 7 days
Consumer is offline = 10 days
```

The records older than the retention window may already have been deleted.

The consumer cannot read records that Kafka no longer retains.

### Important retention properties

| Property | Purpose |
|---|---|
| `retention.ms` | Time-based retention |
| `retention.bytes` | Size-based retention per partition |
| `cleanup.policy` | Selects cleanup behavior |
| `segment.bytes` | Target log segment size |
| `delete.retention.ms` | Tombstone retention period for compacted topics |

### Choosing retention

| Topic type | Example strategy |
|---|---|
| Application logs | Time-based retention |
| Audit events | Retention based on compliance requirements |
| Network telemetry | Time/size-based retention |
| Current device state | Compaction |
| Payment events | Retention based on business and regulatory requirements |

Retention is a storage-management decision and should account for recovery, replay, audit, and compliance needs.

---

## 17. MirrorMaker 2

MirrorMaker 2 is a Kafka tool for replicating topics and related metadata between Kafka clusters.

It is commonly used for:
- Disaster recovery.
- Data center migration.
- Cross-region replication.
- Hybrid cloud architecture.
- Active/passive Kafka environments.

### Example architecture

```text
Primary Kafka Cluster
       |
       v
   MirrorMaker 2
       |
       v
Secondary Kafka Cluster
```

Suppose an organization operates:

```text
Cluster A: Bengaluru
Cluster B: Hyderabad
```

MirrorMaker 2 replicates selected topics from Bengaluru to Hyderabad.

If the primary cluster becomes unavailable, the secondary cluster can support recovery according to the organization's failover design.

### Important MirrorMaker 2 components

| Component | Purpose |
|---|---|
| MirrorSourceConnector | Replicates topic records |
| MirrorCheckpointConnector | Replicates consumer offset checkpoints |
| MirrorHeartbeatConnector | Tracks connectivity and replication health |
| Remote topics | Represent replicated topics in the destination cluster |
| Offset synchronization | Helps map source and target consumer positions |

### Example use cases

- Replicate `network-alarms` to a disaster recovery cluster.
- Migrate Kafka workloads to another region.
- Maintain a secondary copy of critical event streams.

### Important limitations

MirrorMaker 2 does not automatically create a perfectly synchronized active-active application architecture.

You must plan for:
- Replication lag.
- Consumer offset translation.
- Failover and failback.
- Duplicate events.
- Topic configuration differences.
- Cluster-specific metadata.
- Conflict resolution for active-active designs.

**Interview point:** MirrorMaker 2 replicates Kafka data between clusters. It is not a replacement for a complete disaster recovery strategy.

---

## 18. Kafka Connect

Kafka Connect is a framework for moving data between Kafka and external systems.

It reduces the need to write custom producer and consumer code for every integration.

### Why do we need Kafka Connect?

Suppose an organization wants to:
- Read data from PostgreSQL and publish it to Kafka.
- Export Kafka events to Elasticsearch.
- Move data from Kafka to Amazon S3.
- Integrate Kafka with a data warehouse.

Writing and maintaining custom integration code for every system can become expensive.

Kafka Connect provides reusable connectors.

### Architecture

```text
Source System
     |
     v
Source Connector
     |
     v
Kafka Connect
     |
     v
Kafka Topic
     |
     v
Sink Connector
     |
     v
Target System
```

### Two connector types

#### 18.1 Source Connector

Reads data from an external system and publishes it to Kafka.

Example:

```text
PostgreSQL
    |
    v
Source Connector
    |
    v
Kafka Topic
```

Examples:
- JDBC Source Connector.
- Debezium source connectors.
- File source connectors.

#### 18.2 Sink Connector

Reads Kafka records and writes them to an external system.

Example:

```text
Kafka Topic
    |
    v
Sink Connector
    |
    v
Elasticsearch
```

Examples:
- Elasticsearch Sink Connector.
- JDBC Sink Connector.
- S3 Sink Connector.

### Kafka Connect architecture

```text
             Kafka Connect Cluster
                      |
          +-----------+-----------+
          |                       |
          v                       v
     Source Connector        Sink Connector
          |                       |
          v                       v
     PostgreSQL                S3
          |                       ^
          v                       |
       Kafka Topic ---------------+
```

### Standalone vs distributed mode

**Standalone mode**

- Runs as a single process.
- Suitable for development and simple workloads.
- Configuration is often supplied through local files.

**Distributed mode**

- Runs across multiple workers.
- Supports scaling and fault tolerance.
- Uses Kafka topics to store connector configuration, offsets, and status.
- Suitable for production deployments.

### Important Kafka Connect concepts

| Concept | Purpose |
|---|---|
| Worker | Runs connectors and tasks |
| Connector | Defines integration with a system |
| Task | Performs actual data movement |
| Source connector | External system to Kafka |
| Sink connector | Kafka to external system |
| Converter | Converts between Kafka Connect data and serialized formats |
| Single Message Transform (SMT) | Applies lightweight record transformations |
| Connect offset | Tracks progress for source connectors |

### Connector vs Task

A connector defines the integration configuration.

Tasks perform the actual work.

Example:

```text
PostgreSQL Source Connector
       |
       +---- Task 1
       |
       +---- Task 2
       |
       +---- Task 3
```

The number of tasks and their parallelism depend on connector implementation and source-system capabilities.

### Kafka Connect REST API

Kafka Connect exposes REST APIs for managing connectors.

Example:

```bash
curl -X GET \
  http://localhost:8083/connectors
```

Create a connector:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  --data '{
    "name": "source-connector",
    "config": {
      "connector.class": "example.SourceConnector",
      "tasks.max": "2"
    }
  }' \
  http://localhost:8083/connectors
```

The connector class and configuration must match an installed connector plugin.

---

## 19. Kafka Connect vs Kafka Streams

These technologies solve different problems.

| Feature | Kafka Connect | Kafka Streams |
|---|---|---|
| Main purpose | Data integration | Stream processing |
| Primary use | Move data between systems | Transform and analyze streams |
| Typical input | External systems or Kafka | Kafka topics |
| Typical output | Kafka or external systems | Kafka topics |
| Custom business logic | Usually limited transformations | Rich processing logic |
| Deployment | Connect workers | Java application |
| Example | PostgreSQL to Kafka | Count alarms per device |

### Example

Kafka Connect:

```text
PostgreSQL
    |
    v
Kafka Connect
    |
    v
Kafka Topic
```

Kafka Streams:

```text
Kafka Topic
    |
    v
Kafka Streams
    |
    v
Filter / Aggregate / Join
    |
    v
Output Topic
```

Use Kafka Connect for integration and Kafka Streams for event processing.

---

## 20. Advanced Kafka Architecture: Enterprise Telecom Platform

Consider an enterprise telecom governance platform receiving events from NMS and EMS systems.

The platform needs to:
- Ingest network alarms.
- Validate event schemas.
- Process alarms in real time.
- Track device status.
- Retry temporary failures.
- Store historical events.
- Replicate data to a disaster recovery cluster.

### Overall architecture

```text
        NMS / EMS Systems
               |
               v
        Kafka Producers
               |
               v
          Schema Registry
               |
               v
       Kafka: network-alarms
               |
       +-------+--------+
       |                |
       v                v
 Alarm Consumer     Kafka Streams
       |                |
       v                v
 PostgreSQL       Aggregated Metrics
       |                |
       v                v
 Processed Events   Metrics Topic
       |
       v
 Retry Topics
       |
       v
 Dead-Letter Topic


Primary Kafka Cluster
        |
        v
   MirrorMaker 2
        |
        v
Disaster Recovery Cluster


PostgreSQL / S3 / Elasticsearch
        ^
        |
   Kafka Connect
```

### Technology selection

| Requirement | Kafka capability |
|---|---|
| Reliable Kafka-to-Kafka processing | Transactions |
| Prevent duplicate retry writes | Idempotent producer |
| Prevent duplicate database effects | Idempotent consumer |
| Temporary processing failures | Retry topics |
| Permanent processing failures | DLT |
| Event contract management | Schema Registry |
| Compact event representation | Avro or Protobuf |
| Continuous aggregation | Kafka Streams |
| Latest state per device | Log compaction |
| Historical event storage | Retention |
| Disaster recovery replication | MirrorMaker 2 |
| Database and storage integration | Kafka Connect |

---

## 21. Common Advanced Kafka Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Claiming EOS covers every external system | Kafka transactions do not automatically cover databases or REST APIs | Define transaction boundaries |
| Using transactions without stable transactional IDs | Can weaken fencing and recovery behavior | Design producer identity correctly |
| Retrying permanent errors forever | Wastes resources | Classify exceptions and use DLT |
| Ignoring retry-topic ordering | Later events can overtake failed earlier events | Design per-key ordering |
| Treating DLT as permanent storage | Failed records remain unresolved | Monitor, investigate, and replay |
| Changing schemas incompatibly | Older consumers may fail | Use compatibility checks |
| Choosing JSON for every high-volume event | May increase network and serialization overhead | Evaluate Avro or Protobuf |
| Confusing Kafka Streams with Kafka Connect | They solve different problems | Use Streams for processing and Connect for integration |
| Assuming compaction is immediate | Cleanup runs asynchronously | Design around eventual cleanup |
| Setting retention too low | Required records may disappear before recovery | Plan for replay and compliance |
| Assuming MirrorMaker 2 provides automatic failover | Application recovery still needs orchestration | Build a DR runbook |
| Ignoring event time | Delayed events can distort analytics | Use event-time processing and windowing |

---

## 22. Interview Questions and Answers

### Q1. What is the difference between at-most-once and at-least-once delivery?

At-most-once avoids duplicate delivery but can lose messages. At-least-once retries to avoid losing messages, but duplicates can occur.

### Q2. What is exactly-once semantics in Kafka?

Kafka transactions can atomically coordinate produced records and consumed offsets. This enables exactly-once processing within supported Kafka-to-Kafka workflows.

### Q3. Does Kafka exactly-once guarantee exactly-once database updates?

No. Database transactions and Kafka transactions are separate. Use idempotent consumers, unique event IDs, and database transactions to prevent duplicate business effects.

### Q4. What is a Kafka transaction?

A Kafka transaction allows multiple Kafka writes and, optionally, consumed offsets to be committed atomically.

### Q5. What is `transactional.id`?

It identifies a transactional producer instance. Kafka uses producer identity and epochs to manage transactional state and fence obsolete producers.

### Q6. What is the difference between `read_committed` and `read_uncommitted`?

`read_committed` consumers read only committed transactional records. `read_uncommitted` consumers can also see records from transactions that have not committed or may eventually abort.

### Q7. What is a Dead-Letter Topic?

A DLT stores messages that cannot be processed successfully after configured retry or recovery attempts. It allows normal processing to continue while failed records are investigated.

### Q8. What is the difference between retry topics and DLT?

Retry topics are used for additional processing attempts, usually after a delay. A DLT stores messages after normal retry attempts are exhausted or the application decides they cannot be recovered automatically.

### Q9. What is the problem with retry topics and ordering?

A failed event may be moved to a retry topic while later events continue through the main topic. Later events can therefore be processed first, breaking original business ordering.

### Q10. What is Schema Registry?

Schema Registry stores and manages message schemas and enforces compatibility rules between producer and consumer versions.

### Q11. Why is schema evolution important?

Microservices are deployed independently. Schema evolution allows producers to add or modify fields without unexpectedly breaking older consumers.

### Q12. What is Avro?

Avro is a schema-based binary serialization format commonly used with Kafka. It provides compact messages and schema evolution support.

### Q13. What is the difference between Avro and Protobuf?

Both are binary serialization formats. Avro is commonly used in Kafka data pipelines, while Protobuf uses `.proto` definitions and generated classes and is widely used for strongly typed service communication.

### Q14. What is JSON Schema?

JSON Schema defines the structure and validation rules of JSON messages. It is useful when human-readable JSON and explicit validation are important.

### Q15. What is Kafka Streams?

Kafka Streams is a Java library for building stream-processing applications. It supports filtering, transformations, joins, aggregations, and stateful processing.

### Q16. What is the difference between KStream and KTable?

KStream represents an event stream in which each record is an event. KTable represents the latest state for each key, backed by a changelog stream.

### Q17. What is windowing?

Windowing groups events based on time. It is used for operations such as counting alarms per device over five minutes.

### Q18. What is the difference between event time and processing time?

Event time is when the event actually occurred. Processing time is when the application processed it. They can differ because of network delays or consumer lag.

### Q19. What is log compaction?

Log compaction retains the latest value for each key, allowing Kafka topics to represent the latest state of entities.

### Q20. What is a tombstone record?

A tombstone is a record with a key and a null value. It represents deletion of that key in a compacted topic.

### Q21. What is Kafka retention?

Retention controls how long or how much data Kafka keeps in a topic. It is independent of whether a consumer has processed the records.

### Q22. What is the difference between compaction and retention?

Compaction removes older superseded values for keys. Time/size retention deletes old log segments based on age or storage limits.

### Q23. What is MirrorMaker 2?

MirrorMaker 2 replicates topics and related metadata between Kafka clusters. It is commonly used for disaster recovery and cluster migration.

### Q24. What is Kafka Connect?

Kafka Connect is a framework for integrating Kafka with external systems using reusable source and sink connectors.

### Q25. What is the difference between source and sink connectors?

A source connector reads data from an external system and publishes it to Kafka. A sink connector consumes Kafka records and writes them to an external system.

### Q26. What is the difference between Kafka Connect and Kafka Streams?

Kafka Connect moves data between systems. Kafka Streams processes and transforms event streams.

### Q27. How would you design a reliable telecom event-processing platform?

I would use:
- Schema Registry with compatible event schemas.
- Avro or Protobuf for serialization where appropriate.
- Idempotent producers.
- Kafka transactions for Kafka-to-Kafka workflows.
- Idempotent consumers for database updates.
- Retry topics and DLT for failures.
- Kafka Streams for real-time aggregation.
- Compacted topics for current device state.
- Retention policies for historical events.
- MirrorMaker 2 for cross-cluster replication.
- Kafka Connect for database and storage integration.

---

## 23. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| At-most-once | Zero or one processing; loss possible |
| At-least-once | One or more processing attempts; duplicates possible |
| Exactly-once | Atomic committed effects within supported boundaries |
| Kafka transaction | Atomically commits Kafka records and participating offsets |
| `transactional.id` | Transactional producer identity |
| `read_committed` | Reads only committed transactional records |
| DLT | Stores permanently or repeatedly failed records |
| Retry topic | Stores messages for delayed retry |
| Schema Registry | Stores schemas and manages compatibility |
| Avro | Schema-based binary serialization |
| Protobuf | Strongly typed binary serialization |
| JSON Schema | JSON structure and validation |
| Kafka Streams | Java stream-processing library |
| KStream | Event stream |
| KTable | Latest state per key |
| Windowing | Groups events by time |
| Event time | Time when event occurred |
| Processing time | Time when event was processed |
| Log compaction | Retains latest value per key |
| Tombstone | Key with null value representing deletion |
| Retention | Controls data lifetime or size |
| MirrorMaker 2 | Replicates Kafka clusters |
| Kafka Connect | Integrates Kafka with external systems |
| Source connector | External system to Kafka |
| Sink connector | Kafka to external system |
| Standalone Connect | Single worker process |
| Distributed Connect | Multiple workers with coordinated operation |

---

## 24. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] At-most-once, at-least-once, and exactly-once delivery.
- [ ] Exactly-once semantics and their boundaries.
- [ ] Kafka transactions and producer fencing.
- [ ] Kafka-to-Kafka transactional processing.
- [ ] Why Kafka EOS does not automatically include external databases.
- [ ] Idempotent database consumers.
- [ ] Retry topics vs DLT.
- [ ] Retry ordering problems.
- [ ] Schema Registry architecture.
- [ ] Schema compatibility modes.
- [ ] Schema evolution.
- [ ] Avro, Protobuf, and JSON Schema comparisons.
- [ ] Kafka Streams architecture.
- [ ] KStream vs KTable.
- [ ] Stateless vs stateful stream processing.
- [ ] Tumbling, hopping, sliding, and session windows.
- [ ] Event time, processing time, and watermarks.
- [ ] Log compaction and tombstone records.
- [ ] Time-based and size-based retention.
- [ ] MirrorMaker 2 architecture and disaster recovery limitations.
- [ ] Kafka Connect source and sink connectors.
- [ ] Kafka Connect standalone vs distributed mode.
- [ ] Kafka Connect vs Kafka Streams.
- [ ] Designing an enterprise event-driven architecture.

**Most important interview takeaway:** Advanced Kafka engineering is about controlling failure, data contracts, processing guarantees, and integration boundaries. Knowing Kafka APIs is not enough; an SDE-2 engineer must explain what happens when a consumer crashes, a transaction aborts, a schema changes, a retry is delayed, or an external database becomes unavailable.

# 11.5 Spring Kafka

## 1. Introduction to Spring Kafka

Spring Kafka is a Spring framework integration that simplifies communication with Apache Kafka applications.

It provides abstractions and configuration classes for:

- Producing messages to Kafka topics.
- Consuming messages from Kafka topics.
- Configuring producers and consumers.
- Managing consumer groups and listener containers.
- Handling failures and retries.
- Sending failed messages to Dead Letter Topics (DLT).
- Supporting transactional messaging.
- Monitoring Kafka application behavior.

Without Spring Kafka, developers need to work directly with Kafka's Java Producer and Consumer APIs.

Spring Kafka provides convenient abstractions such as:

- `KafkaTemplate`
- `@KafkaListener`
- `ProducerFactory`
- `ConsumerFactory`
- `ConcurrentKafkaListenerContainerFactory`
- `DefaultErrorHandler`
- `DeadLetterPublishingRecoverer`

### Typical architecture

```text
Spring Boot Application
        |
        v
Spring Kafka
        |
        +----------------------+
        |                      |
        v                      v
 KafkaTemplate          @KafkaListener
        |                      |
        v                      v
 Kafka Producer          Kafka Consumer
        |                      |
        v                      v
      Kafka Topics / Partitions
```

Example:

A Telecom Governance application publishes a compliance-control event after a control is updated.

```text
Control Management Service
          |
          | KafkaTemplate
          v
   control-events topic
          |
          | @KafkaListener
          v
 Notification Service
          |
          v
 Send notification
```

---

## 2. KafkaTemplate

`KafkaTemplate` is Spring Kafka's abstraction for publishing messages to Kafka topics.

It internally uses a Kafka producer.

### Basic example

```java
@Service
@RequiredArgsConstructor
public class ControlEventProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public void publish(String message) {

        kafkaTemplate.send(
            "control-events",
            message
        );
    }
}
```

Here:

- `control-events` is the Kafka topic.
- `message` is the message payload.
- `KafkaTemplate` sends the message asynchronously.

### Sending a message with a key

```java
public void publish(
        String controlId,
        String message) {

    kafkaTemplate.send(
        "control-events",
        controlId,
        message
    );
}
```

The method arguments are:

```java
send(topic, key, value)
```

The key determines the partition using the producer's partitioning strategy.

Messages with the same key are normally routed to the same partition, preserving their partition-level ordering.

### Sending a structured event

```java
public record ControlEvent(
    String controlId,
    String status,
    String updatedBy
) {}
```

Producer:

```java
@Service
@RequiredArgsConstructor
public class ControlEventProducer {

    private final KafkaTemplate<String, ControlEvent> kafkaTemplate;

    public void publish(ControlEvent event) {

        kafkaTemplate.send(
            "control-events",
            event.controlId(),
            event
        );
    }
}
```

Spring Kafka can use serializers such as JSON serializers to convert Java objects into Kafka message bytes.

### Handling asynchronous results

Kafka sends are asynchronous. We can observe the result using `CompletableFuture`.

```java
public void publish(ControlEvent event) {

    kafkaTemplate.send(
        "control-events",
        event.controlId(),
        event
    ).whenComplete((result, exception) -> {

        if (exception != null) {
            log.error("Kafka publishing failed", exception);
            return;
        }

        var metadata = result.getRecordMetadata();

        log.info(
            "Published topic={}, partition={}, offset={}",
            metadata.topic(),
            metadata.partition(),
            metadata.offset()
        );
    });
}
```

This helps identify whether Kafka acknowledged the message.

**Important:** A successful `send()` invocation does not itself mean the message has reached Kafka. Check the asynchronous result or wait for completion when the business flow requires confirmation.

### Synchronous publishing

```java
public void publishSync(ControlEvent event) {

    try {
        SendResult<String, ControlEvent> result =
            kafkaTemplate.send(
                "control-events",
                event.controlId(),
                event
            ).get();

        log.info(
            "Message published at offset {}",
            result.getRecordMetadata().offset()
        );

    } catch (Exception ex) {
        throw new RuntimeException(
            "Kafka publishing failed", ex
        );
    }
}
```

Synchronous publishing waits for the broker result.

Disadvantages:

- Blocks the calling thread.
- Increases request latency.
- Reduces throughput under high load.
- Requires careful timeout and exception handling.

Use asynchronous publishing for most high-throughput event flows.

### When to use KafkaTemplate

- Publishing domain events.
- Sending notification events.
- Publishing audit events.
- Sending messages to retry or DLT topics.
- Publishing messages from scheduled jobs.
- Sending events after a database transaction commits.

---

## 3. @KafkaListener

`@KafkaListener` is used to consume messages from Kafka topics.

It allows Spring Kafka to create and manage consumer listener containers.

### Basic example

```java
@Service
public class ControlEventConsumer {

    @KafkaListener(
        topics = "control-events",
        groupId = "notification-service"
    )
    public void consume(String message) {

        log.info("Received event: {}", message);

    }
}
```

Spring Kafka handles:

1. Creating the Kafka consumer.
2. Subscribing to the configured topic.
3. Polling Kafka for messages.
4. Calling the listener method.
5. Handling acknowledgment and errors according to configuration.

### Consuming a structured event

```java
@KafkaListener(
    topics = "control-events",
    groupId = "notification-service"
)
public void consume(ControlEvent event) {

    log.info(
        "Control {} updated to {}",
        event.controlId(),
        event.status()
    );

}
```

The configured deserializer converts the Kafka message bytes into a Java object.

### Accessing Kafka metadata

Sometimes we need topic, partition, offset, and key information.

```java
@KafkaListener(
    topics = "control-events",
    groupId = "notification-service"
)
public void consume(
        ConsumerRecord<String, ControlEvent> record) {

    log.info(
        "Topic={}, Partition={}, Offset={}, Key={}",
        record.topic(),
        record.partition(),
        record.offset(),
        record.key()
    );

    ControlEvent event = record.value();

    process(event);
}
```

`ConsumerRecord` provides access to the complete Kafka record.

### Consuming multiple topics

```java
@KafkaListener(
    topics = {
        "control-events",
        "audit-events"
    },
    groupId = "governance-service"
)
public void consume(String message) {

    log.info("Received: {}", message);

}
```

For more complex routing, separate listener methods are usually easier to maintain.

### Using a custom listener container factory

```java
@KafkaListener(
    topics = "control-events",
    groupId = "notification-service",
    containerFactory = "kafkaListenerContainerFactory"
)
public void consume(ControlEvent event) {

    process(event);

}
```

The container factory determines consumer behavior such as concurrency, acknowledgment mode, error handling, and transaction configuration.

---

## 4. ProducerFactory

`ProducerFactory` creates Kafka producer instances.

Spring Kafka uses it internally when creating `KafkaTemplate`.

Typical responsibilities:

- Configuring Kafka bootstrap servers.
- Setting key and value serializers.
- Configuring acknowledgments.
- Configuring retries and idempotence.
- Configuring compression and batching.
- Creating and managing producer instances.

### Producer configuration

```java
@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, String> producerFactory() {

        Map<String, Object> config = new HashMap<>();

        config.put(
            ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
            "localhost:9092"
        );

        config.put(
            ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
            StringSerializer.class
        );

        config.put(
            ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
            StringSerializer.class
        );

        config.put(
            ProducerConfig.ACKS_CONFIG,
            "all"
        );

        config.put(
            ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG,
            true
        );

        return new DefaultKafkaProducerFactory<>(config);
    }

    @Bean
    public KafkaTemplate<String, String> kafkaTemplate(
            ProducerFactory<String, String> producerFactory) {

        return new KafkaTemplate<>(producerFactory);
    }
}
```

### Important producer properties

| Property | Purpose |
|---|---|
| `bootstrap.servers` | Kafka broker addresses |
| `key.serializer` | Converts keys into bytes |
| `value.serializer` | Converts values into bytes |
| `acks` | Controls broker acknowledgment |
| `enable.idempotence` | Prevents duplicate writes caused by producer retries within its supported scope |
| `retries` | Configures retry attempts |
| `delivery.timeout.ms` | Maximum time allowed for delivery |
| `linger.ms` | Wait time for batching |
| `batch.size` | Target batch size |
| `compression.type` | Message compression algorithm |

**Interview point:** `ProducerFactory` creates producers; `KafkaTemplate` provides the convenient API used by application code to send messages.

---

## 5. ConsumerFactory

`ConsumerFactory` creates Kafka consumer instances.

It is responsible for consumer configuration, including:

- Bootstrap servers.
- Consumer group ID.
- Key and value deserializers.
- Offset management.
- Polling configuration.
- Session timeout.
- Heartbeat interval.
- Maximum records per poll.

### Consumer configuration

```java
@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConsumerFactory<String, String> consumerFactory() {

        Map<String, Object> config = new HashMap<>();

        config.put(
            ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,
            "localhost:9092"
        );

        config.put(
            ConsumerConfig.GROUP_ID_CONFIG,
            "notification-service"
        );

        config.put(
            ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class
        );

        config.put(
            ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class
        );

        config.put(
            ConsumerConfig.AUTO_OFFSET_RESET_CONFIG,
            "earliest"
        );

        config.put(
            ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG,
            false
        );

        return new DefaultKafkaConsumerFactory<>(config);
    }
}
```

### Important consumer properties

| Property | Purpose |
|---|---|
| `group.id` | Identifies the consumer group |
| `key.deserializer` | Converts key bytes into an object |
| `value.deserializer` | Converts value bytes into an object |
| `enable.auto.commit` | Enables automatic offset commits |
| `auto.offset.reset` | Determines where to start when no valid committed offset exists |
| `max.poll.records` | Maximum records returned by one poll |
| `max.poll.interval.ms` | Maximum allowed delay between polls before the consumer can be considered failed |
| `session.timeout.ms` | Consumer session timeout |
| `heartbeat.interval.ms` | Frequency of consumer heartbeats |

### What is auto.offset.reset?

It controls the starting position when a consumer group has no valid committed offset.

| Value | Behavior |
|---|---|
| `earliest` | Start from the earliest available offset |
| `latest` | Start from the latest offset |
| `none` | Throw an exception if no valid committed offset exists |

It does not normally reset an existing valid committed offset.

---

## 6. ConcurrentKafkaListenerContainerFactory

`ConcurrentKafkaListenerContainerFactory` creates listener containers for `@KafkaListener` methods.

It is responsible for configuring:

- Consumer concurrency.
- Acknowledgment mode.
- Error handlers.
- Record or batch listener behavior.
- Transaction management.
- Consumer factory integration.

### Basic configuration

```java
@Configuration
public class KafkaListenerConfig {

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, String>
            kafkaListenerContainerFactory(
                ConsumerFactory<String, String> consumerFactory) {

        ConcurrentKafkaListenerContainerFactory<String, String> factory =
            new ConcurrentKafkaListenerContainerFactory<>();

        factory.setConsumerFactory(consumerFactory);

        factory.setConcurrency(3);

        factory.getContainerProperties()
               .setAckMode(ContainerProperties.AckMode.MANUAL);

        return factory;
    }
}
```

### What does concurrency mean?

Suppose a Kafka topic has three partitions.

```text
control-events
   |
   +---- Partition 0
   |
   +---- Partition 1
   |
   +---- Partition 2
```

If listener concurrency is set to 3:

```text
Spring Kafka Listener Container
          |
          +---- Consumer Thread 1 ---> Partition 0
          |
          +---- Consumer Thread 2 ---> Partition 1
          |
          +---- Consumer Thread 3 ---> Partition 2
```

The three consumers belong to the same consumer group.

**Important points:**

- A partition can be assigned to only one consumer within a consumer group at a time.
- Increasing concurrency beyond the number of assigned partitions does not increase parallel consumption from that topic.
- Actual assignments depend on the number of partitions, consumer group membership, and partition assignment strategy.
- More consumers also mean more resource consumption.

### Record listener vs batch listener

**Record listener:**

Processes one Kafka record per listener invocation.

```java
@KafkaListener(
    topics = "control-events",
    groupId = "notification-service"
)
public void consume(String message) {

    process(message);

}
```

**Batch listener:**

Processes a collection of records in one listener invocation.

```java
@KafkaListener(
    topics = "control-events",
    groupId = "notification-service",
    containerFactory = "batchKafkaListenerFactory"
)
public void consume(List<String> messages) {

    messages.forEach(this::process);

}
```

Batch consumption can improve throughput but requires careful handling of partial failures and acknowledgment behavior.

---

## 7. Error Handlers

A Kafka consumer can fail while processing a message.

Common reasons include:

- Database connection failure.
- External API timeout.
- Invalid message payload.
- Deserialization failure.
- Business validation failure.
- Temporary service unavailability.

Spring Kafka provides error-handling mechanisms to control what happens after listener failures.

### DefaultErrorHandler

`DefaultErrorHandler` is a commonly used error handler for record and batch listener containers.

It supports:

- Retrying failed records.
- Configuring retry backoff.
- Recovering records after retries are exhausted.
- Sending failed messages to a DLT through a recoverer.
- Classifying exceptions as retryable or non-retryable.

### Basic error handler

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler() {

    FixedBackOff backOff =
        new FixedBackOff(1000L, 3L);

    return new DefaultErrorHandler(backOff);
}
```

This configuration uses:

- 1-second interval between retries.
- 3 retry attempts after the initial processing attempt.

The exact recovery behavior after retries are exhausted depends on the configured recoverer and handler configuration.

### Registering the error handler

```java
@Bean
public ConcurrentKafkaListenerContainerFactory<String, String>
        kafkaListenerContainerFactory(
            ConsumerFactory<String, String> consumerFactory,
            DefaultErrorHandler kafkaErrorHandler) {

    var factory =
        new ConcurrentKafkaListenerContainerFactory<String, String>();

    factory.setConsumerFactory(consumerFactory);

    factory.setCommonErrorHandler(kafkaErrorHandler);

    return factory;
}
```

### Retryable and non-retryable exceptions

Not every exception should be retried.

Example:

| Exception | Retry? | Reason |
|---|---|---|
| Database connection timeout | Yes | Temporary failure |
| External API timeout | Usually | May recover |
| HTTP 503 | Usually | Service unavailable |
| Invalid payload | Usually no | Retry will not fix malformed data |
| Business validation failure | Usually no | Data needs correction |
| Authentication configuration error | Usually no | Requires configuration fix |

Example:

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler() {

    var backOff = new FixedBackOff(1000L, 3L);

    var handler = new DefaultErrorHandler(backOff);

    handler.addNotRetryableExceptions(
        IllegalArgumentException.class,
        IllegalStateException.class
    );

    return handler;
}
```

Exception classification should reflect the application's actual failure types. Do not classify every `IllegalStateException` as non-retryable if it can represent a transient condition in your application.

---

## 8. Retry Configuration

Retries allow an application to recover from temporary failures without losing messages.

### Fixed retry

A fixed retry uses the same delay between attempts.

Example:

```text
Initial attempt
      |
      v
Failure
      |
      v
Wait 1 second
      |
      v
Retry 1
      |
      v
Failure
      |
      v
Wait 1 second
      |
      v
Retry 2
```

Configuration:

```java
new FixedBackOff(1000L, 3L);
```

### Exponential backoff

Exponential backoff increases the delay after each failure.

Example:

```text
Initial attempt
      |
      v
Failure
      |
      v
Wait 1 second
      |
      v
Retry 1
      |
      v
Failure
      |
      v
Wait 2 seconds
      |
      v
Retry 2
      |
      v
Failure
      |
      v
Wait 4 seconds
      |
      v
Retry 3
```

Configuration:

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler() {

    ExponentialBackOffWithMaxRetries backOff =
        new ExponentialBackOffWithMaxRetries(3);

    backOff.setInitialInterval(1000L);
    backOff.setMultiplier(2.0);
    backOff.setMaxInterval(10000L);

    return new DefaultErrorHandler(backOff);
}
```

### Why exponential backoff?

Imagine a consumer calls an external compliance service.

If the service is temporarily unavailable, continuously retrying every few milliseconds can increase pressure on the failing service.

Exponential backoff:

- Reduces unnecessary requests.
- Gives the downstream service time to recover.
- Helps prevent retry storms.
- Improves system stability.

For distributed systems, jitter can further reduce synchronized retry spikes. Use a backoff strategy that supports jitter when this is required.

### Blocking retry vs non-blocking retry

| Blocking retry | Non-blocking retry |
|---|---|
| Retry happens in the listener processing flow | Failed record is forwarded to retry topic |
| Consumer thread is occupied during backoff | Original consumer can continue processing other records |
| Simpler to configure | Requires retry topics and additional infrastructure |
| Can delay processing of later records in the partition | Can change the original partition ordering |
| Useful for short retries | Useful for longer delays |

Spring Kafka supports non-blocking retry topics through `@RetryableTopic`.

Example:

```java
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(
        delay = 1000,
        multiplier = 2.0
    ),
    dltTopicSuffix = "-dlt"
)
@KafkaListener(
    topics = "control-events",
    groupId = "notification-service"
)
public void consume(ControlEvent event) {

    process(event);

}
```

This example uses the original attempt plus retry attempts according to the configured attempts value. Confirm the retry-topic naming and infrastructure behavior in the application's Spring Kafka version.

**Important:** Non-blocking retry topics do not preserve strict ordering across the original topic and retry topics. Use them only when that trade-off is acceptable.

---

## 9. DLT Handling

DLT stands for Dead Letter Topic.

It stores messages that could not be processed successfully after the configured retry and recovery strategy.

A DLT prevents permanently failing messages from repeatedly blocking normal processing.

### Typical DLT architecture

```text
control-events
       |
       v
Kafka Consumer
       |
       v
Process message
       |
       +---- Success
       |       |
       |       v
       |    Commit offset
       |
       +---- Failure
               |
               v
             Retry
               |
          +----+----+
          |         |
       Success    Failure
          |         |
          v         v
       Continue   DLT
```

### Configuring DLT publishing

Spring Kafka provides `DeadLetterPublishingRecoverer` to publish failed records to another topic.

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler(
        KafkaTemplate<Object, Object> kafkaTemplate) {

    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(
            kafkaTemplate,
            (record, exception) ->
                new TopicPartition(
                    record.topic() + "-dlt",
                    record.partition()
                )
        );

    ExponentialBackOffWithMaxRetries backOff =
        new ExponentialBackOffWithMaxRetries(3);

    backOff.setInitialInterval(1000L);
    backOff.setMultiplier(2.0);
    backOff.setMaxInterval(10000L);

    return new DefaultErrorHandler(recoverer, backOff);
}
```

This example routes a failed record to a DLT with the original topic name followed by `-dlt`, using the original partition number.

The DLT must have a compatible partition count for this routing strategy. Alternatively, configure routing to a specific valid partition or allow the destination partition to be selected by the producer.

### DLT consumer

A separate listener can inspect failed messages.

```java
@KafkaListener(
    topics = "control-events-dlt",
    groupId = "dlt-monitor-service"
)
public void consumeDlt(
        ConsumerRecord<String, String> record) {

    log.error(
        "Failed message: topic={}, partition={}, offset={}, value={}",
        record.topic(),
        record.partition(),
        record.offset(),
        record.value()
    );

    // Store failure details or trigger an alert.
}
```

### What should a DLT message contain?

Useful information includes:

- Original topic.
- Original partition.
- Original offset.
- Original key.
- Original payload.
- Exception information.
- Failure timestamp.
- Retry history, when available.

Spring Kafka's dead-letter publishing recoverer can add exception and original-record headers.

### DLT operational practices

1. Monitor DLT message count.
2. Alert when new messages arrive.
3. Preserve original payload and metadata.
4. Investigate the root cause.
5. Correct bad data or application logic.
6. Replay messages safely when appropriate.
7. Ensure replay does not create duplicate business operations.

**Interview point:** A DLT is not a place to permanently forget failed messages. It is a controlled recovery mechanism that needs monitoring and an operational replay process.

---

## 10. Transactional Messaging

Transactional messaging helps ensure atomicity when multiple Kafka operations must succeed or fail together.

For example, a producer may need to publish several records as one Kafka transaction.

### Kafka producer transactions

Kafka transactions can atomically publish multiple records across Kafka partitions.

```text
Begin Kafka Transaction
        |
        v
Publish Event A
        |
        v
Publish Event B
        |
        v
Commit Transaction
```

If the transaction aborts, the records are not visible to `read_committed` consumers.

### Producer transaction configuration

```java
@Bean
public ProducerFactory<String, String> producerFactory() {

    Map<String, Object> config = new HashMap<>();

    config.put(
        ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,
        "localhost:9092"
    );

    config.put(
        ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
        StringSerializer.class
    );

    config.put(
        ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
        StringSerializer.class
    );

    config.put(
        ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG,
        true
    );

    DefaultKafkaProducerFactory<String, String> factory =
        new DefaultKafkaProducerFactory<>(config);

    factory.setTransactionIdPrefix("control-service-");

    return factory;
}
```

A unique transaction ID prefix must be used for each application instance to avoid transactional ID collisions.

### Transactional KafkaTemplate

```java
@Bean
public KafkaTransactionManager<String, String> kafkaTransactionManager(
        ProducerFactory<String, String> producerFactory) {

    return new KafkaTransactionManager<>(producerFactory);
}
```

With the transaction manager configured, a method can use:

```java
@Transactional("kafkaTransactionManager")
public void publishEvents() {

    kafkaTemplate.send(
        "control-events",
        "CONTROL-101",
        "CONTROL_UPDATED"
    );

    kafkaTemplate.send(
        "audit-events",
        "CONTROL-101",
        "CONTROL_AUDIT_CREATED"
    );
}
```

The two Kafka sends participate in the Kafka transaction.

### Consumer transactional behavior

For a transactional listener, Spring Kafka can coordinate consumed offsets with Kafka-produced records.

Conceptually:

```text
Consume Input Record
        |
        v
Begin Kafka Transaction
        |
        v
Process Input
        |
        v
Publish Output Record
        |
        v
Include Consumed Offset
        |
        v
Commit Kafka Transaction
```

This supports exactly-once processing semantics for Kafka-to-Kafka workflows when configured correctly.

Consumers that must not see aborted transactional records should use:

```properties
isolation.level=read_committed
```

### Kafka transaction vs database transaction

A very important interview distinction:

A Kafka transaction does not automatically make a relational database update atomic with Kafka publishing.

Consider:

```text
Update MySQL database
        |
        v
Publish Kafka event
```

Possible failure:

1. MySQL update succeeds.
2. Kafka publishing fails.
3. Database and Kafka become inconsistent.

A database transaction and Kafka transaction are separate transaction systems.

Common solutions:

- Transactional Outbox pattern.
- CDC-based event publishing.
- Idempotent consumers.
- Saga pattern for distributed business workflows.

### Transactional Outbox example

```text
Business Service
       |
       v
Single Database Transaction
       |
       +---- Update business table
       |
       +---- Insert outbox event
                    |
                    v
              Outbox Publisher
                    |
                    v
                  Kafka
```

The business update and outbox insertion happen in the same database transaction.

A separate publisher reads the outbox and sends events to Kafka.

This avoids the dual-write problem, although the publisher and consumer still need duplicate-safe processing.

---

## 11. Monitoring Consumer Lag

Consumer lag measures how far behind a consumer group is from the latest available records in a partition.

It is one of the most important Kafka operational metrics.

### Example

Suppose:

```text
Latest available offset = 1000
Consumer committed offset = 850
```

Approximate lag:

```text
Consumer Lag = 1000 - 850
             = 150 messages
```

The consumer group is approximately 150 messages behind.

Exact lag calculation depends on the offset convention and whether the monitoring tool uses log-end offsets, committed offsets, or other position metrics.

### Why consumer lag matters

High lag can indicate:

- Consumer processing is slow.
- Consumer application is unavailable.
- Database operations are taking too long.
- External API calls are slow.
- Consumer concurrency is insufficient.
- Traffic volume has increased.
- Consumer rebalancing is happening frequently.
- Partition count limits parallelism.

### Example monitoring architecture

```text
Kafka Brokers
      |
      v
Kafka Consumer Group
      |
      v
Consumer Lag Metrics
      |
      v
Prometheus / Exporter
      |
      v
Grafana Dashboard
      |
      v
Alerting System
```

### Important metrics

| Metric | Meaning |
|---|---|
| Consumer lag | Number of records behind |
| Records consumed rate | Messages consumed per second |
| Records produced rate | Messages produced per second |
| Poll rate | Frequency of consumer polling |
| Processing duration | Time required to process records |
| Commit rate | Frequency of offset commits |
| Rebalance rate | Frequency of consumer group rebalances |
| Failed records | Number of processing failures |
| DLT records | Number of messages routed to DLT |

### Kafka consumer group command

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group notification-service
```

Example output:

```text
GROUP                 TOPIC             PARTITION
notification-service  control-events    0

CURRENT-OFFSET  LOG-END-OFFSET  LAG
850             1000            150
```

### How to troubleshoot high consumer lag

**Step 1: Check whether consumers are running.**

Verify application health and Kafka connectivity.

**Step 2: Check processing time.**

Look for slow database queries, external API calls, or expensive business logic.

**Step 3: Check partition distribution.**

Confirm whether the number of partitions limits consumer parallelism.

**Step 4: Check consumer concurrency.**

Increase concurrency only when there are enough partitions and sufficient application resources.

**Step 5: Check consumer errors.**

Investigate repeated failures, retries, and DLT traffic.

**Step 6: Check rebalancing.**

Frequent rebalances can interrupt consumption and increase lag.

**Step 7: Check traffic volume.**

Compare incoming producer throughput with consumer processing throughput.

### Important operational insight

If producers publish 10,000 messages per second but consumers process only 6,000 messages per second, lag increases by approximately 4,000 messages per second while those rates persist.

Adding more consumer threads will not solve the issue if the topic has too few partitions or the downstream database is the bottleneck.

---

## 12. Complete Spring Kafka Configuration Example

The following example combines producer and consumer configuration for a Spring Boot application.

### application.yml

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092

    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
      properties:
        enable.idempotence: true

    consumer:
      group-id: notification-service
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      enable-auto-commit: false
      auto-offset-reset: earliest
      properties:
        spring.json.trusted.packages: "com.example.events"

    listener:
      ack-mode: manual
      concurrency: 3
```

The configuration assumes that the application has a compatible event class and JSON type information configuration. For production systems, explicitly manage trusted packages and type mappings rather than broadly trusting arbitrary deserialization types.

### Producer

```java
@Service
@RequiredArgsConstructor
public class ControlEventProducer {

    private final KafkaTemplate<String, ControlEvent> kafkaTemplate;

    public void publish(ControlEvent event) {

        kafkaTemplate.send(
            "control-events",
            event.controlId(),
            event
        );
    }
}
```

### Consumer

```java
@Service
@RequiredArgsConstructor
public class ControlEventConsumer {

    private final ControlService controlService;

    @KafkaListener(
        topics = "control-events",
        groupId = "notification-service"
    )
    public void consume(
            ControlEvent event,
            Acknowledgment acknowledgment) {

        controlService.process(event);

        acknowledgment.acknowledge();
    }
}
```

The acknowledgment occurs only after business processing succeeds.

With manual acknowledgment, a processing exception should prevent acknowledgment so that the configured error-handling strategy can manage the failed record. The exact offset behavior depends on acknowledgment mode, container configuration, and error-handler settings.

---

## 13. Real-Time Enterprise Scenario: Telecom Governance Platform

Consider a Telecom Governance platform that manages thousands of compliance controls.

When a control status changes, several downstream services need to react.

### Business requirement

When a compliance control changes from `PENDING` to `COMPLETED`:

1. Store the updated control.
2. Publish a control event.
3. Update analytics.
4. Notify responsible stakeholders.
5. Record an audit event.

### Architecture

```text
             Control Management Service
                        |
                        v
                  MySQL Database
                        |
                        v
                  Outbox Event
                        |
                        v
                KafkaTemplate
                        |
                        v
                 control-events
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
     Analytics       Notification    Audit
      Consumer         Consumer     Consumer
          |             |             |
          v             v             v
      Analytics      Email/Teams    Audit DB
       Database       Service
```

### Spring Kafka responsibilities

| Component | Responsibility |
|---|---|
| `KafkaTemplate` | Publishes control events |
| `ProducerFactory` | Creates configured producers |
| `ConsumerFactory` | Creates configured consumers |
| `@KafkaListener` | Processes incoming events |
| `ConcurrentKafkaListenerContainerFactory` | Configures listener execution |
| `DefaultErrorHandler` | Handles listener failures |
| `DeadLetterPublishingRecoverer` | Publishes exhausted failures to DLT |
| `KafkaTransactionManager` | Manages Kafka transactions |
| Monitoring tools | Track consumer lag and processing failures |

### Production failure scenario

Suppose the notification service cannot connect to an external email provider.

Expected behavior:

1. Kafka delivers a control event.
2. The listener attempts to send the notification.
3. The email provider times out.
4. The error handler retries according to the configured policy.
5. If processing still fails, the message is routed to the DLT.
6. Monitoring detects the DLT message.
7. The support team investigates the provider failure.
8. The message is replayed after recovery, using duplicate-safe business processing.

This approach avoids silently losing important compliance notifications.

---

## 14. Common Mistakes and Best Practices

| Mistake | Better approach |
|---|---|
| Assuming `send()` means broker acknowledgment | Observe the asynchronous send result |
| Blocking every producer send | Prefer asynchronous publishing where suitable |
| Using default producer settings without understanding them | Explicitly configure durability and delivery behavior |
| Increasing consumer concurrency without checking partitions | Align concurrency with partition availability |
| Retrying permanent business failures | Classify retryable and non-retryable exceptions |
| Retrying indefinitely | Use bounded retries and a recovery strategy |
| Ignoring DLT messages | Monitor, investigate, and replay safely |
| Committing offsets before processing succeeds | Choose acknowledgment behavior carefully |
| Assuming Kafka transactions include database updates | Use Outbox or another distributed consistency pattern |
| Ignoring duplicate processing | Implement idempotent business operations |
| Ignoring consumer lag | Monitor lag and processing throughput |
| Logging complete sensitive payloads | Log safe identifiers and metadata |

### Production best practices

1. Use meaningful message keys.
2. Configure producer acknowledgments and idempotence.
3. Use appropriate serializers and schema management.
4. Keep listener processing bounded and efficient.
5. Configure retries based on failure type.
6. Use DLT for messages that cannot be recovered automatically.
7. Make consumers idempotent.
8. Monitor lag, throughput, failures, and rebalances.
9. Use Outbox for reliable database-to-Kafka publishing.
10. Define operational procedures for DLT replay.

---

## 15. Spring Kafka Interview Questions and Answers

### Q1. What is Spring Kafka?

Spring Kafka is a Spring integration library that simplifies Kafka producer and consumer development. It provides `KafkaTemplate`, `@KafkaListener`, factories, listener containers, error handling, and transaction support.

### Q2. What is KafkaTemplate?

`KafkaTemplate` is a Spring abstraction for publishing messages to Kafka. It uses a producer created by `ProducerFactory`.

### Q3. What is @KafkaListener?

`@KafkaListener` marks a method as a Kafka message listener. Spring creates and manages the listener container that invokes the method when records arrive.

### Q4. What is the difference between ProducerFactory and KafkaTemplate?

`ProducerFactory` creates Kafka producer instances. `KafkaTemplate` provides a convenient API for application code to send records using those producers.

### Q5. What is ConsumerFactory?

`ConsumerFactory` creates Kafka consumer instances with configured properties such as group ID, serializers, offset behavior, and polling settings.

### Q6. What is ConcurrentKafkaListenerContainerFactory?

It configures and creates listener containers for `@KafkaListener`. It controls properties such as concurrency, acknowledgment mode, error handling, and transactions.

### Q7. What is consumer concurrency?

Consumer concurrency controls how many consumer instances or listener threads are created for a listener container. Actual parallelism is limited by the number of partitions assigned to the consumer group.

### Q8. What happens when consumer concurrency is greater than partition count?

Some consumers remain idle because one partition can be assigned to only one consumer in a consumer group at a time.

### Q9. What is DefaultErrorHandler?

It is a Spring Kafka error handler that manages listener exceptions. It supports retry, backoff, exception classification, and recovery after retries are exhausted.

### Q10. What is DeadLetterPublishingRecoverer?

It publishes records that cannot be processed successfully to a configured DLT destination.

### Q11. What is the difference between blocking and non-blocking retry?

Blocking retry waits and retries within the original listener processing flow. Non-blocking retry publishes failed messages to retry topics so the original consumer can continue processing other records.

### Q12. Does retry guarantee successful processing?

No. Retry only provides additional processing attempts. Permanent failures still require recovery, DLT handling, or manual intervention.

### Q13. What is transactional messaging in Kafka?

Kafka transactional messaging allows multiple Kafka writes and consumed offsets to be committed atomically within a Kafka transaction.

### Q14. Does Kafka transaction make a MySQL update and Kafka publish atomic?

No. Kafka and MySQL have separate transaction managers. The Transactional Outbox pattern is commonly used to solve this dual-write problem.

### Q15. What is consumer lag?

Consumer lag is the difference between the latest available offset and the consumer group's committed or processed position, depending on the measurement used.

### Q16. How do you troubleshoot high consumer lag?

Check consumer health, processing time, partition count, concurrency, downstream dependencies, rebalance frequency, and producer throughput.

### Q17. Why should a Kafka consumer be idempotent?

Kafka messages can be processed more than once. Idempotent processing prevents duplicate business effects, such as sending the same notification or applying the same payment twice.

### Q18. What happens if a listener throws an exception?

The configured error handler determines retry, recovery, and offset behavior. Without appropriate handling, the failed record can repeatedly interrupt processing.

### Q19. What is the difference between record and batch listeners?

A record listener processes one record per invocation. A batch listener receives multiple records in one invocation.

### Q20. Can KafkaTemplate publish messages asynchronously?

Yes. `KafkaTemplate.send()` returns a `CompletableFuture` in modern Spring Kafka versions, allowing applications to handle success and failure asynchronously.

---

## 16. Quick Revision Cheat Sheet

| Component / Concept | One-line explanation |
|---|---|
| Spring Kafka | Spring integration for Apache Kafka |
| `KafkaTemplate` | Publishes messages |
| `@KafkaListener` | Consumes messages |
| `ProducerFactory` | Creates Kafka producers |
| `ConsumerFactory` | Creates Kafka consumers |
| `ConcurrentKafkaListenerContainerFactory` | Configures listener containers |
| `DefaultErrorHandler` | Handles consumer processing failures |
| `FixedBackOff` | Uses a fixed retry delay |
| `ExponentialBackOffWithMaxRetries` | Increases retry delay |
| `DeadLetterPublishingRecoverer` | Publishes failed messages to DLT |
| DLT | Stores messages that cannot be processed |
| Kafka transaction | Atomically commits Kafka records and supported offsets |
| Transactional Outbox | Reliably bridges database changes and Kafka events |
| Consumer lag | Measures consumer processing backlog |
| Consumer concurrency | Controls parallel consumer instances |
| Manual acknowledgment | Application controls when offsets are acknowledged |
| `@RetryableTopic` | Configures non-blocking retry topics |

### Important distinctions

| Question | Answer |
|---|---|
| Who sends messages? | KafkaTemplate |
| Who receives messages? | `@KafkaListener` |
| Who creates producers? | ProducerFactory |
| Who creates consumers? | ConsumerFactory |
| Who configures listener concurrency? | ConcurrentKafkaListenerContainerFactory |
| Who handles listener failures? | Error handler |
| Who publishes failed records? | DeadLetterPublishingRecoverer |
| How do we track backlog? | Consumer lag monitoring |
| How do we avoid database-Kafka dual writes? | Transactional Outbox |

---

## 17. SDE-2 Interview Preparation Checklist

You should be able to explain and implement the following without referring to documentation:

- [ ] Explain Spring Kafka architecture.
- [ ] Implement a producer using `KafkaTemplate`.
- [ ] Handle asynchronous producer success and failure.
- [ ] Implement a consumer using `@KafkaListener`.
- [ ] Explain `ProducerFactory` and `ConsumerFactory`.
- [ ] Configure `ConcurrentKafkaListenerContainerFactory`.
- [ ] Explain consumer concurrency and partition assignment.
- [ ] Configure manual acknowledgment.
- [ ] Implement `DefaultErrorHandler`.
- [ ] Explain retryable vs non-retryable exceptions.
- [ ] Configure fixed and exponential backoff.
- [ ] Explain blocking vs non-blocking retry.
- [ ] Implement DLT publishing and consumption.
- [ ] Explain Kafka transactional messaging.
- [ ] Explain why Kafka transactions do not automatically include database transactions.
- [ ] Implement the Transactional Outbox pattern conceptually.
- [ ] Explain consumer lag and its operational impact.
- [ ] Troubleshoot high consumer lag in production.
- [ ] Explain idempotent consumer design.
- [ ] Design a reliable Kafka workflow for an enterprise microservices application.

**SDE-2 expectation:** Do not stop at knowing `KafkaTemplate` and `@KafkaListener`. Be prepared to explain what happens when the database is unavailable, a message repeatedly fails, a consumer restarts, offsets are committed, a DLT grows, or consumer lag increases in production.
