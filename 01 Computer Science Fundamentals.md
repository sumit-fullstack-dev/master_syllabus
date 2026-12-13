1.1 Computer Architecture
# 1.1 Computer Architecture

## 1. Introduction to Computer Architecture

Computer architecture describes the internal design and organization of a computer system, including how its hardware components communicate and execute instructions.

It explains how the CPU, memory, storage, registers, cache, and input/output devices work together to execute programs.

When we write a program in Java, Python, C++, or any other programming language, the CPU ultimately executes machine-level instructions to perform the required operations.

For example, consider this Java statement:

```java
int result = 10 + 20;
```

At a high level, this looks like a simple addition operation. Internally, however, several operations happen:

1. The program's instructions are loaded into memory.
2. The CPU fetches the required machine instructions.
3. The CPU decodes the instructions.
4. The required values are loaded into CPU registers.
5. The Arithmetic Logic Unit (ALU) performs the addition.
6. The result is stored in a register or memory.

Understanding computer architecture helps backend developers understand application performance, JVM behavior, multithreading, memory management, caching, and CPU utilization.

---

## 2. CPU Architecture and Instruction Execution

### 2.1 What is a CPU?

CPU stands for Central Processing Unit.

It is the primary processing component of a computer responsible for executing program instructions and performing calculations.

The CPU processes instructions provided by software and coordinates operations with memory and other hardware components.

The major components of a CPU are:

1. Control Unit (CU)
2. Arithmetic Logic Unit (ALU)
3. Registers
4. Cache Memory
5. Clock and instruction execution circuitry

### 2.2 Major Components of a CPU

#### A. Control Unit (CU)

The Control Unit manages and coordinates the execution of instructions.

Responsibilities:

- Fetch instructions from memory or cache.
- Decode instructions.
- Determine which operation needs to be performed.
- Coordinate data movement between registers, ALU, and memory.
- Control instruction execution.

Example:

When the CPU receives an addition instruction, the Control Unit identifies the operation and coordinates the movement of operands to the ALU.

#### B. Arithmetic Logic Unit (ALU)

The ALU performs arithmetic and logical operations.

Arithmetic operations:

- Addition
- Subtraction
- Multiplication
- Division

Logical operations:

- AND
- OR
- NOT
- XOR
- Comparisons

Example:

```java
int a = 10;
int b = 20;

int result = a + b;
```

The CPU performs the required arithmetic operation using its execution units, including the ALU.

#### C. Registers

Registers are very small and extremely fast storage locations inside the CPU.

They temporarily store:

- Data required for calculations.
- Memory addresses.
- Instructions and execution information.
- Intermediate results.

Registers are faster than cache, RAM, and secondary storage.

#### D. CPU Clock

The CPU clock provides timing signals that coordinate processor operations.

Clock speed is generally measured in Hertz (Hz).

For example:

- 2 GHz = 2 billion clock cycles per second.
- 3 GHz = 3 billion clock cycles per second.

However, higher clock speed does not always mean better performance because performance also depends on CPU architecture, instructions per cycle (IPC), core count, cache, and workload.

### 2.3 Instruction Execution Cycle

The CPU generally executes instructions using the following stages:

1. Fetch
2. Decode
3. Execute
4. Memory Access
5. Write Back

This is commonly explained using the instruction cycle and the five-stage pipeline model. Actual processors may use more complex pipelines and execute instructions out of order.

#### Step 1: Fetch

The CPU fetches the next instruction from memory, typically through the cache hierarchy.

The Program Counter (PC), also called the Instruction Pointer in some architectures, identifies the address of the next instruction.

#### Step 2: Decode

The Control Unit interprets the instruction.

It identifies:

- What operation must be performed.
- Which registers are required.
- Whether memory access is required.
- Where the result should be stored.

#### Step 3: Execute

The CPU performs the required operation.

Examples:

- Addition using an arithmetic execution unit.
- Comparison using comparison logic.
- Bitwise operations.
- Address calculations.

#### Step 4: Memory Access

If the instruction requires data from memory, the CPU accesses the required memory location.

For example:

```java
int value = array[5];
```

The CPU needs to retrieve the value at the appropriate memory address. The data may already be available in a CPU cache or may need to be fetched from RAM.

Not every instruction requires a memory access at this stage.

#### Step 5: Write Back

The result is written into the destination register or appropriate storage location.

For example:

```java
int result = 10 + 20;
```

The calculated value, 30, can be stored in a CPU register before being written to a memory location if required.

### 2.4 Instruction Execution Flow

```text
       Program
          |
          v
    Main Memory (RAM)
          |
          v
      CPU Fetch
          |
          v
     Instruction
       Decode
          |
          v
      Execute
       (ALU)
          |
          v
    Memory Access
          |
          v
      Write Back
          |
          v
       Result
```

### 2.5 What is Pipelining?

Pipelining is a CPU technique that improves instruction throughput by overlapping different stages of multiple instructions.

Without pipelining, the CPU may complete all stages of one instruction before starting the next instruction.

With pipelining, different instructions can occupy different stages simultaneously.

Example:

| Clock Cycle | Instruction 1 | Instruction 2 | Instruction 3 |
|---|---|---|---|
| 1 | Fetch | | |
| 2 | Decode | Fetch | |
| 3 | Execute | Decode | Fetch |
| 4 | Memory | Execute | Decode |
| 5 | Write Back | Memory | Execute |

This increases instruction throughput.

However, pipelining does not necessarily reduce the latency of an individual instruction.

---

## 3. CPU Cores, Logical Processors, and Hyper-Threading

### 3.1 What is a CPU Core?

A CPU core is an independent processing unit inside a physical CPU.

Each core can execute instructions independently.

Modern processors contain multiple cores to support parallel execution.

For example:

- A single-core CPU has one physical processing core.
- A quad-core CPU has four physical processing cores.
- An eight-core CPU has eight physical processing cores.

Consider a backend application processing multiple requests:

```text
Request 1 ---> CPU Core 1
Request 2 ---> CPU Core 2
Request 3 ---> CPU Core 3
Request 4 ---> CPU Core 4
```

Multiple CPU cores allow independent threads to execute simultaneously.

### 3.2 What is a Logical Processor?

A logical processor is a hardware execution context that the operating system sees as a processor available for scheduling threads.

A physical CPU core may expose one or multiple logical processors through technologies such as Intel Hyper-Threading or AMD SMT.

For example:

| Physical CPU Cores | Threads per Core | Logical Processors |
|---|---:|---:|
| 2 | 1 | 2 |
| 4 | 1 | 4 |
| 4 | 2 | 8 |
| 8 | 2 | 16 |
| 16 | 2 | 32 |

Therefore, a CPU with 8 physical cores and 16 logical processors can expose 16 hardware execution contexts to the operating system.

Important: Logical processors are not equivalent to physical cores. Sixteen logical processors do not provide the same performance as sixteen physical cores.

### 3.3 What is Hyper-Threading?

Hyper-Threading is Intel's implementation of Simultaneous Multithreading (SMT).

It allows one physical CPU core to expose multiple logical processors to the operating system.

Each logical processor maintains its own architectural execution state, such as registers, while sharing many physical resources of the core.

These shared resources may include:

- Execution units.
- Cache resources.
- Instruction decoding resources.
- Other core-level processing resources.

Example:

```text
       Physical CPU
             |
       +-----+-----+
       |           |
     Core 1      Core 2
       |           |
    +--+--+     +--+--+
    |     |     |     |
   LP1   LP2   LP3   LP4
```

Here:

- Physical cores = 2
- Logical processors = 4

### 3.4 How Does Hyper-Threading Improve Performance?

Suppose one thread is waiting for data from memory.

The physical core may have execution resources that would otherwise remain temporarily unused.

SMT allows another hardware thread to use available execution resources when possible.

This can improve overall CPU utilization and throughput.

However, two logical processors on the same physical core compete for shared resources.

Therefore:

- Hyper-Threading does not double CPU performance.
- Performance improvements depend on workload.
- CPU-intensive workloads may experience resource contention.
- Multithreaded applications may benefit from additional hardware execution contexts.

### 3.5 Physical Cores vs Logical Processors

| Feature | Physical Core | Logical Processor |
|---|---|---|
| Meaning | Actual CPU processing core | Hardware execution context |
| Hardware resources | Has physical execution resources | Shares many resources with sibling contexts |
| Parallel execution | Independent core execution | Uses shared core resources |
| Performance | Generally more processing capacity | Does not equal a full physical core |
| Example | 8 physical cores | 16 logical processors with 2-way SMT |

### 3.6 Practical Java Example

Java provides APIs to identify the number of available processors.

```java
public class CpuInfo {

    public static void main(String[] args) {

        int processors =
            Runtime.getRuntime().availableProcessors();

        System.out.println(
            "Available processors: " + processors
        );
    }
}
```

The returned value generally represents the number of processors available to the JVM, which may be affected by operating system CPU affinity and container CPU limits.

Java applications use this information when configuring thread pools and parallel workloads.

For example:

```java
ExecutorService executor =
    Executors.newFixedThreadPool(
        Runtime.getRuntime().availableProcessors()
    );
```

This is a basic starting point, not a universal thread-pool sizing strategy. The appropriate pool size depends on whether the workload is CPU-bound or I/O-bound.

---

## 4. Registers, Cache, RAM, and Secondary Storage

Computer systems use different levels of memory and storage.

Each level has different characteristics in terms of:

- Speed
- Capacity
- Cost
- Physical location
- Access latency

### 4.1 Memory Hierarchy

The general memory hierarchy is:

```text
       Fastest
          |
       Registers
          |
       L1 Cache
          |
       L2 Cache
          |
       L3 Cache
          |
       RAM
          |
       SSD / HDD
          |
       Slowest
```

As we move down the hierarchy:

- Storage capacity generally increases.
- Access latency generally increases.
- Cost per byte generally decreases.

### 4.2 Registers

Registers are small storage locations directly inside the CPU core.

They are used to store the values and addresses required during instruction execution.

Examples of registers include:

| Register | Purpose |
|---|---|
| Program Counter (PC) | Stores the address of the next instruction |
| Instruction Register (IR) | Holds the current instruction in a simplified CPU model |
| General-Purpose Registers | Store operands and intermediate results |
| Stack Pointer (SP) | Points to the current stack position |
| Status/Flag Register | Stores condition flags and processor state |

Note: Modern CPU architectures may implement these concepts differently internally.

Advantages:

- Extremely fast access.
- Directly used by CPU execution units.
- Avoids repeated memory access for values already held in registers.

Limitations:

- Very limited storage capacity.
- Managed primarily by the compiler and CPU architecture.

### 4.3 Cache Memory

Cache is a small, high-speed memory located within or close to the CPU.

It stores copies of recently or frequently accessed instructions and data.

Its primary purpose is to reduce the average time required to access data.

Why is cache needed?

CPU execution speed is much higher than main memory access speed.

If the CPU had to fetch every piece of data directly from RAM, it would frequently spend time waiting for memory.

Cache reduces this performance gap.

### 4.4 RAM (Random Access Memory)

RAM is the computer's primary working memory.

It stores data and instructions required by currently running applications.

For example, when a Java application starts:

1. The operating system loads the JVM executable and required libraries.
2. The JVM allocates memory for its runtime structures.
3. Java objects are allocated in the JVM heap.
4. Thread stacks and other runtime structures occupy memory.
5. Application data is accessed and processed while the application runs.

RAM is volatile memory, meaning its contents are generally lost when power is removed.

Important Java concepts:

- Heap memory stores Java objects.
- Stack memory stores method frames, local variables, and related execution state.
- Garbage Collection manages the lifecycle of eligible objects in the Java heap.

The JVM process also uses native memory outside the Java heap, including areas used by thread stacks, direct buffers, and other native runtime structures.

### 4.5 Secondary Storage

Secondary storage is used for long-term data persistence.

Examples:

- HDD (Hard Disk Drive)
- SSD (Solid State Drive)
- NVMe SSD

Unlike RAM, secondary storage retains data even when the computer is powered off.

Examples of stored data:

- Operating system files.
- Java application JAR files.
- Database files.
- Logs.
- Configuration files.
- User documents.

### 4.6 Comparison of Memory and Storage

| Component | Location | Speed | Capacity | Volatile |
|---|---|---|---|---|
| Registers | Inside CPU core | Fastest | Very small | Yes |
| L1 Cache | Inside CPU core | Extremely fast | Small | Yes |
| L2 Cache | Inside/close to CPU core | Very fast | Small/medium | Yes |
| L3 Cache | Usually shared across cores | Fast | Larger | Yes |
| RAM | Main memory | Slower than cache | Large | Yes |
| SSD | Secondary storage | Slower than RAM | Very large | No |
| HDD | Secondary storage | Generally slower than SSD | Very large | No |

The exact speed and capacity depend on the processor and memory technology.

---

## 5. L1, L2, and L3 Cache

Modern CPUs generally implement multiple cache levels to reduce memory access latency.

### 5.1 L1 Cache

L1 stands for Level 1 Cache.

It is generally the smallest and fastest cache level.

Characteristics:

- Located inside the CPU core.
- Usually dedicated to each core.
- Commonly divided into instruction cache and data cache.
- Stores frequently accessed instructions and data.

Typical conceptual structure:

```text
CPU Core
   |
   +---- L1 Instruction Cache
   |
   +---- L1 Data Cache
```

Example:

When a CPU repeatedly executes instructions inside a small loop, those instructions and frequently accessed data may be available in L1 cache.

### 5.2 L2 Cache

L2 stands for Level 2 Cache.

It is generally larger than L1 but has higher access latency.

Characteristics:

- Commonly dedicated to an individual CPU core.
- Stores data and instructions that are not available in L1.
- Reduces the need to access L3 cache or RAM.

Example:

If the CPU cannot find required data in L1, it may check L2 before accessing lower levels of the memory hierarchy.

### 5.3 L3 Cache

L3 stands for Level 3 Cache.

It is generally larger than L1 and L2.

Characteristics:

- Often shared among multiple CPU cores.
- Helps reduce access to RAM.
- Supports data sharing between cores.
- Has higher latency than L1 and L2.

Example:

Suppose multiple CPU cores execute different threads that access shared application data.

A shared L3 cache can help reduce repeated RAM access, although cache coherence and synchronization still matter.

### 5.4 L1 vs L2 vs L3 Cache

| Feature | L1 Cache | L2 Cache | L3 Cache |
|---|---|---|---|
| Speed | Fastest | Slower than L1 | Slower than L2 |
| Size | Smallest | Medium | Largest |
| Location | Inside CPU core | Inside/close to core | Often shared across cores |
| Sharing | Usually per core | Usually per core | Often shared |
| Purpose | Immediate data/instruction access | Backup for L1 | Backup for lower-level caches |

### 5.5 How Cache Lookup Works

Consider a CPU requesting a particular memory address.

The simplified lookup process is:

```text
       CPU requests data
              |
              v
         Check L1 Cache
              |
        +-----+-----+
        |           |
       Hit         Miss
        |           |
        v           v
      Return     Check L2
                   |
             +-----+-----+
             |           |
            Hit         Miss
             |           |
             v           v
           Return     Check L3
                         |
                   +-----+-----+
                   |           |
                  Hit         Miss
                   |           |
                   v           v
                 Return     Access RAM
                               |
                               v
                         Load Cache Lines
                               |
                               v
                          Return Data
```

This is a simplified conceptual model. Actual processors may use inclusive, exclusive, or non-inclusive cache hierarchies and perform overlapping memory operations.

### 5.6 Cache Hit and Cache Miss

**Cache Hit:** The requested data is available in the checked cache level.

**Cache Miss:** The requested data is not available in that cache level, so the processor must retrieve it from another level or memory.

A cache hit generally provides much faster access than retrieving data from RAM.

---

## 6. Cache Locality and Cache Misses

Cache locality describes how programs access memory in ways that make effective use of CPU caches.

There are two important types:

1. Temporal locality
2. Spatial locality

### 6.1 Temporal Locality

Temporal locality means that recently accessed data is likely to be accessed again in the near future.

Example:

```java
int total = 0;

for (int i = 0; i < 100000; i++) {
    total += i;
}
```

The variable `total` is repeatedly accessed and updated.

Because the same variable is accessed frequently, the processor can benefit from temporal locality.

Other examples:

- Frequently accessed configuration values.
- Repeatedly used counters.
- Frequently executed instructions.
- Repeatedly accessed application metadata.

### 6.2 Spatial Locality

Spatial locality means that memory locations close to a recently accessed location are likely to be accessed soon.

Example:

```java
int[] numbers = new int[100000];

for (int i = 0; i < numbers.length; i++) {
    numbers[i] = i;
}
```

Array elements are generally stored contiguously in memory.

When the CPU accesses one element, it often loads an entire cache line containing nearby elements.

Therefore, accessing consecutive array elements can make efficient use of cache.

### 6.3 What is a Cache Line?

A cache line is a fixed-size block of memory transferred between memory hierarchy levels.

Many modern CPUs use cache lines of 64 bytes, although the actual size depends on the processor.

For example:

If a cache line contains 64 bytes and an array contains 4-byte integers, one cache line can contain 16 consecutive integers.

```text
Cache Line (64 bytes)

+------+------+------+------+------+-----+
| int0 | int1 | int2 | int3 | ...  |int15|
+------+------+------+------+------+-----+
  4B     4B     4B     4B           4B
```

When the CPU accesses one integer, nearby integers may also become available in the cache.

### 6.4 What is a Cache Miss?

A cache miss occurs when the CPU cannot find the requested data in the cache level it checks.

Common types include:

#### A. Compulsory Miss

Occurs when data is accessed for the first time and is not yet present in the cache.

Also called a cold-start miss.

#### B. Capacity Miss

Occurs when the working data set is larger than the available cache capacity.

For example, repeatedly accessing a large data structure that cannot fit in cache may cause frequent capacity misses.

#### C. Conflict Miss

Occurs when multiple memory blocks compete for the same cache location or cache set because of the cache's mapping design.

### 6.5 How Cache Misses Affect Performance

Cache misses can increase memory access latency.

For example:

```text
CPU requests data
       |
       v
   L1 Cache Miss
       |
       v
   L2 Cache Miss
       |
       v
   L3 Cache Miss
       |
       v
     RAM Access
       |
       v
  CPU receives data
```

The CPU may have to wait for data to arrive from a lower level of the memory hierarchy.

Repeated cache misses can reduce application performance.

### 6.6 Cache-Friendly vs Cache-Unfriendly Code

Consider two ways of traversing a two-dimensional Java array.

**Cache-friendly traversal:**

```java
int[][] matrix = new int[1000][1000];

for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        matrix[i][j]++;
    }
}
```

**Alternative traversal:**

```java
for (int j = 0; j < matrix[0].length; j++) {
    for (int i = 0; i < matrix.length; i++) {
        matrix[i][j]++;
    }
}
```

Java multidimensional arrays are arrays of arrays, not one guaranteed contiguous rectangular memory block.

The first traversal accesses elements sequentially within each row, which generally provides better spatial locality.

The second traversal jumps between different row arrays and may have less favorable locality.

Actual performance depends on JVM optimization, memory layout, CPU architecture, and data size.

### 6.7 Cache Locality in Backend Applications

Cache locality matters in backend applications when working with:

- Large collections.
- Arrays and matrices.
- In-memory data structures.
- High-throughput processing.
- CPU-intensive algorithms.
- Database buffer pools.
- Serialization and deserialization.

For example, when processing millions of records, sequentially accessing data can often be more efficient than repeatedly jumping between unrelated objects in memory.

---

## 7. CPU-Bound vs I/O-Bound Applications

Applications consume different system resources depending on the nature of their workload.

Two important workload categories are:

1. CPU-bound applications.
2. I/O-bound applications.

### 7.1 CPU-Bound Applications

A CPU-bound application spends most of its execution time performing calculations and processing instructions.

Its performance is primarily limited by CPU processing capacity.

Examples:

- Image processing.
- Video encoding.
- Mathematical calculations.
- Data compression.
- Cryptographic calculations.
- Machine learning inference.
- Complex algorithm execution.

Example:

```java
public class CpuBoundExample {

    public static void main(String[] args) {

        long result = 0;

        for (long i = 0; i < 1_000_000_000L; i++) {
            result += i;
        }

        System.out.println(result);
    }
}
```

This program continuously performs arithmetic operations.

Its execution time is largely influenced by CPU processing performance.

#### Characteristics of CPU-Bound Applications

- High CPU utilization.
- Significant computation.
- Relatively little waiting for external resources.
- Performance benefits from faster CPUs and additional physical cores when the workload can be parallelized.

### 7.2 I/O-Bound Applications

An I/O-bound application spends a significant amount of time waiting for input/output operations to complete.

Examples:

- Database queries.
- REST API calls.
- File reading and writing.
- Network communication.
- External service integration.
- Message queue operations.

Example:

```java
public class IoBoundExample {

    public static void main(String[] args)
            throws InterruptedException {

        for (int i = 0; i < 5; i++) {

            System.out.println("Waiting for response...");

            Thread.sleep(2000);
        }
    }
}
```

This example simulates waiting rather than performing CPU-intensive work.

Real I/O operations include:

```java
// Database access
repository.findById(101L);

// HTTP request
restTemplate.getForObject(url, String.class);

// File access
Files.readString(Path.of("data.txt"));
```

These operations can spend significant time waiting for external resources.

#### Characteristics of I/O-Bound Applications

- CPU utilization may be relatively low.
- Significant time is spent waiting.
- Performance depends on database, network, storage, or external service latency.
- Concurrent request handling can improve throughput.

### 7.3 CPU-Bound vs I/O-Bound

| Feature | CPU-Bound | I/O-Bound |
|---|---|---|
| Main limitation | CPU processing capacity | I/O waiting time |
| CPU utilization | Usually high | Often low or moderate |
| Primary activity | Calculations | Waiting for external operations |
| Examples | Compression, encryption, image processing | Database queries, HTTP calls, file access |
| Scaling approach | Parallelize computation and use available CPU cores | Improve I/O latency and concurrency |
| Thread pool sizing | Often around available CPU capacity | Can be larger, depending on waiting time and resource limits |

### 7.4 Thread Pool Sizing for CPU-Bound Applications

For CPU-bound workloads, a starting point is:

```java
int poolSize =
    Runtime.getRuntime().availableProcessors();

ExecutorService executor =
    Executors.newFixedThreadPool(poolSize);
```

Why?

If the application has more actively running CPU-intensive threads than available execution capacity, threads may spend additional time competing for CPU resources and context switching.

The optimal pool size depends on workload characteristics and the execution environment.

### 7.5 Thread Pool Sizing for I/O-Bound Applications

I/O-bound applications can often benefit from having more concurrent tasks than available CPU cores because many tasks spend time waiting.

Example:

```java
ExecutorService executor =
    Executors.newFixedThreadPool(50);
```

Here, 50 is only an illustrative value, not a recommended default.

The appropriate number depends on:

- Database connection pool size.
- External API rate limits.
- Network capacity.
- Memory consumption.
- Request latency.
- Application throughput requirements.

Increasing thread count without considering these limits can reduce system stability.

### 7.6 Practical Backend Example

Consider a Spring Boot application that exposes an API:

```java
@GetMapping("/customer/{id}")
public Customer getCustomer(@PathVariable Long id) {

    return customerService.getCustomer(id);
}
```

Suppose the service performs the following operations:

1. Receives an HTTP request.
2. Queries MySQL.
3. Calls an external REST API.
4. Combines the responses.
5. Returns JSON.

Most of the time may be spent waiting for MySQL and the external API.

Therefore, this workload is generally I/O-bound.

Now consider an API that processes a large dataset using complex mathematical calculations.

That workload may be CPU-bound.

Identifying the workload type helps determine the right thread pool, concurrency model, caching strategy, and performance optimization approach.

---

## 8. How These Concepts Work Together in a Java Backend Application

Consider a Spring Boot application running on a server.

A user sends an HTTP request to the application.

The following operations take place:

1. The network interface receives the request.
2. The operating system processes network data and makes it available to the application.
3. A JVM thread handles the request.
4. The CPU fetches and executes the required machine instructions.
5. The CPU uses registers and cache while processing data.
6. Java objects are accessed in JVM memory.
7. If required, the application queries a database or calls an external service.
8. The thread may wait while the I/O operation completes.
9. The CPU continues executing other available threads.
10. The application prepares the response and sends it to the client.

Simplified architecture:

```text
          Client Request
                 |
                 v
             Network
                 |
                 v
          Operating System
                 |
                 v
          Spring Boot App
                 |
                 v
                 JVM
                 |
                 v
             Java Thread
                 |
                 v
                CPU
                 |
        +--------+--------+
        |        |        |
     Registers Cache    RAM
        |        |        |
        +--------+--------+
                 |
                 v
         Execute Instructions
                 |
                 v
          Database / API
                 |
                 v
          Process Response
                 |
                 v
           Client Response
```

This illustrates why understanding computer architecture is useful for backend development.

It helps explain:

- Why CPU utilization increases during heavy computation.
- Why database latency can affect API response time.
- Why caching can improve performance.
- Why multiple CPU cores help with parallel execution.
- Why excessive thread creation can hurt performance.
- Why memory access patterns matter.

---

## 9. Important Interview Questions and Answers

### Q1. What is computer architecture?

Computer architecture describes the design and organization of a computer system, including its CPU, memory hierarchy, instruction execution, and communication between hardware components.

### Q2. What happens when a CPU executes an instruction?

The CPU generally follows these stages:

1. Fetch the instruction.
2. Decode the instruction.
3. Execute the operation.
4. Access memory if required.
5. Write the result.

These stages are commonly known as the instruction execution cycle.

### Q3. What is the difference between a CPU core and a logical processor?

A CPU core is a physical processing unit, while a logical processor is a hardware execution context exposed to the operating system.

One physical core can expose multiple logical processors through technologies such as Hyper-Threading or SMT.

### Q4. Does Hyper-Threading double CPU performance?

No. Hyper-Threading allows multiple hardware threads to share one physical core's execution resources.

It can improve CPU utilization and throughput, but performance improvement depends on workload and resource contention.

### Q5. Why are registers faster than RAM?

Registers are located directly inside the CPU core and are designed for immediate access by CPU execution units.

RAM is separate main memory and requires additional communication between the CPU and memory controller.

### Q6. Why does a CPU need cache memory?

CPU cache stores frequently or recently accessed data and instructions close to the CPU.

It reduces the need to access slower RAM and helps improve application performance.

### Q7. What is the difference between L1, L2, and L3 cache?

- L1: Smallest and fastest cache, generally dedicated to a CPU core.
- L2: Larger than L1, generally dedicated to a core.
- L3: Larger and often shared across multiple CPU cores.

### Q8. What is a cache hit?

A cache hit occurs when the requested data is found in the cache level being checked.

It allows the CPU to access the data without fetching it from a lower memory level.

### Q9. What is a cache miss?

A cache miss occurs when the requested data is not available in the cache level being checked.

The processor must retrieve it from another cache level or RAM.

### Q10. What is temporal locality?

Temporal locality means recently accessed data is likely to be accessed again soon.

For example, repeatedly accessing a loop counter.

### Q11. What is spatial locality?

Spatial locality means memory locations close to an accessed location are likely to be accessed soon.

For example, iterating through consecutive elements of an array.

### Q12. What is the difference between RAM and secondary storage?

RAM is volatile working memory used by running applications.

Secondary storage, such as SSD or HDD, provides persistent storage and retains data after the system is powered off.

### Q13. What is a CPU-bound application?

A CPU-bound application spends most of its time performing calculations and processing instructions.

Its performance is primarily limited by CPU processing capacity.

### Q14. What is an I/O-bound application?

An I/O-bound application spends a significant amount of time waiting for operations such as database queries, HTTP requests, file access, or network communication.

### Q15. How do you identify whether a Java application is CPU-bound or I/O-bound?

I would examine:

- CPU utilization.
- Thread states.
- Thread dumps.
- Application response times.
- Database query latency.
- External API latency.
- JVM and operating system metrics.

If CPU utilization is consistently high and threads are actively consuming CPU, the workload may be CPU-bound.

If CPU utilization is relatively low while threads spend considerable time waiting for database, network, or other I/O operations, the workload may be I/O-bound.

### Q16. Why can sequential array access be faster than random access?

Sequential access benefits from spatial locality.

When the CPU loads a cache line, nearby elements may already be available in the cache.

Random access may cause more cache misses, resulting in additional memory access latency.

### Q17. Does increasing the number of threads always improve application performance?

No.

Excessive threads can increase context switching, memory consumption, synchronization overhead, and resource contention.

Thread pool sizing should consider CPU cores, I/O waiting time, database connection limits, and workload characteristics.

---

## 10. Key Takeaways

| Concept | Important Point |
|---|---|
| CPU | Executes machine instructions |
| Control Unit | Coordinates instruction execution |
| ALU | Performs arithmetic and logical operations |
| Registers | Fast storage inside CPU |
| CPU Core | Physical processing unit |
| Logical Processor | Hardware execution context |
| Hyper-Threading | Allows multiple hardware threads to share a physical core |
| RAM | Volatile main memory |
| SSD/HDD | Persistent secondary storage |
| L1 Cache | Smallest and fastest cache |
| L2 Cache | Larger than L1 |
| L3 Cache | Larger and often shared between cores |
| Cache Hit | Requested data is found in a cache level |
| Cache Miss | Requested data is not found in a cache level |
| Temporal Locality | Recently accessed data may be accessed again |
| Spatial Locality | Nearby memory locations may be accessed soon |
| CPU-Bound | Limited primarily by CPU processing |
| I/O-Bound | Limited primarily by I/O waiting |

## 11. Final Understanding for Backend Developers

As a Java Full Stack or Backend Developer, computer architecture is important because application performance is directly influenced by how hardware resources are utilized.

You should understand the following relationships:

1. CPU cores and logical processors help determine how application threads execute.
2. Registers and cache help the CPU access data quickly.
3. RAM stores the working data of running applications.
4. Secondary storage provides persistent data storage.
5. Cache locality affects the performance of memory-intensive operations.
6. CPU-bound workloads benefit from efficient computation and parallel processing.
7. I/O-bound workloads benefit from efficient concurrency, connection pooling, and reduced external service latency.

**The most important concept:** Writing efficient code is not only about selecting the right algorithm. It is also about understanding how the CPU executes instructions, how memory is accessed, and how the application uses available hardware resources.
# 1.2 Computer Architecture – Memory Organization and CPU Execution

## 1. Von Neumann Architecture

### 1.1 What is Von Neumann Architecture?

Von Neumann Architecture is a computer design model in which both program instructions and data are stored in the same main memory.

The CPU retrieves instructions and data from the same memory system to execute programs.

It is one of the fundamental architectures used to explain how modern general-purpose computers operate.

The architecture consists of five major components:

1. Central Processing Unit (CPU)
2. Memory Unit
3. Input Unit
4. Output Unit
5. Control Unit

### 1.2 Components of Von Neumann Architecture

#### A. Central Processing Unit (CPU)

The CPU executes instructions and performs calculations.

It contains:

- Control Unit (CU): Controls and coordinates instruction execution.
- Arithmetic Logic Unit (ALU): Performs arithmetic and logical operations.
- Registers: Temporarily store data, instructions, and memory addresses.

#### B. Memory Unit

Memory stores both program instructions and application data.

For example, when a Java program runs:

- Its instructions are loaded into memory.
- Objects and application data are stored in memory.
- The CPU fetches instructions and accesses data as required.

#### C. Input Unit

The input unit receives data and instructions from external devices.

Examples:

- Keyboard
- Mouse
- Scanner
- Network interface

#### D. Output Unit

The output unit presents processed information to the user or another system.

Examples:

- Monitor
- Printer
- Speakers
- Network interface

#### E. Control Unit

The Control Unit coordinates the operations of the CPU.

It manages instruction fetching, decoding, and execution.

### 1.3 Von Neumann Architecture Diagram

```text
                 +----------------+
                 |   Input Unit   |
                 +--------+-------+
                          |
                          v
              +-----------+-----------+
              |      Main Memory      |
              |                       |
              |  Instructions + Data  |
              +-----------+-----------+
                          |
                          |
                          v
              +-----------+-----------+
              |           CPU         |
              |                       |
              |  +----------------+   |
              |  |  Control Unit  |   |
              |  +----------------+   |
              |                       |
              |  +----------------+   |
              |  |      ALU       |   |
              |  +----------------+   |
              |                       |
              |  +----------------+   |
              |  |   Registers    |   |
              |  +----------------+   |
              +-----------+-----------+
                          |
                          v
                 +--------+-------+
                 |  Output Unit   |
                 +----------------+
```

### 1.4 How Von Neumann Architecture Works

Consider the execution of a program.

The execution process generally follows these steps:

**Step 1: Program Loading**

The operating system loads the program's executable instructions and required data into memory.

**Step 2: Instruction Fetching**

The CPU fetches the next instruction from memory.

**Step 3: Instruction Decoding**

The Control Unit decodes the instruction to determine what operation must be performed.

**Step 4: Instruction Execution**

The CPU executes the instruction using its execution units.

**Step 5: Memory Access**

If the instruction requires data from memory, the CPU accesses the required location.

**Step 6: Result Storage**

The result is stored in a register or memory location.

**Step 7: Next Instruction**

The CPU continues executing instructions until the program completes or another control-flow operation changes execution.

### 1.5 What is the Von Neumann Bottleneck?

The Von Neumann Bottleneck is a performance limitation caused by sharing the same memory system and communication path for instruction and data transfers.

The CPU may be capable of processing instructions faster than memory can supply the required instructions and data.

As a result, the CPU can spend time waiting for memory operations.

Example:

Suppose the CPU needs:

- The next machine instruction.
- A value from RAM for a calculation.

Both require access to the memory system.

If the available memory bandwidth is insufficient, the CPU may experience delays.

### 1.6 How Modern Processors Reduce the Von Neumann Bottleneck

Modern processors use several techniques to reduce memory-related performance limitations:

1. **CPU Cache:** Stores frequently accessed instructions and data close to the CPU.
2. **Instruction Prefetching:** Predicts and fetches instructions before they are needed.
3. **Pipelining:** Overlaps different instruction execution stages.
4. **Multiple Execution Units:** Allows multiple operations to execute concurrently.
5. **Separate Instruction and Data Caches:** Allows instruction and data accesses to occur through separate cache paths.
6. **Memory Controllers:** Manage communication between processors and main memory efficiently.

Modern processors often use a modified Harvard-style cache organization while retaining a unified main-memory programming model.

### 1.7 Von Neumann vs Harvard Architecture

| Feature | Von Neumann Architecture | Harvard Architecture |
|---|---|---|
| Instruction memory | Shared memory system | Separate instruction memory |
| Data memory | Shared memory system | Separate data memory |
| Memory access | Instructions and data share the memory system | Instruction and data accesses can be independent |
| Hardware complexity | Generally simpler | Generally more complex |
| Performance limitation | Can experience the Von Neumann bottleneck | Can reduce instruction/data access contention |
| Common usage | General-purpose computing model | Microcontrollers, DSPs, and specialized processors |

### 1.8 Practical Example in Java

Consider:

```java
public class Example {

    public static void main(String[] args) {

        int a = 10;
        int b = 20;

        int result = a + b;

        System.out.println(result);
    }
}
```

When this Java program executes:

1. Java source code is compiled into bytecode.
2. The JVM loads the required classes.
3. The JVM interprets bytecode or compiles frequently executed code into machine instructions using JIT compilation.
4. The CPU executes the resulting machine instructions.
5. Data is accessed through registers, CPU caches, and RAM.

The CPU operates on machine instructions, not directly on Java source code.

---

## 2. Endianness and Binary Representation

### 2.1 What is Binary Representation?

Computers represent information using binary digits.

A binary digit is called a bit.

A bit can have only two possible values:

- 0
- 1

Computers use binary representation because digital electronic circuits can reliably represent two logical states.

Examples:

| Decimal | Binary |
|---:|---|
| 0 | 0000 |
| 1 | 0001 |
| 2 | 0010 |
| 3 | 0011 |
| 4 | 0100 |
| 5 | 0101 |
| 8 | 1000 |
| 10 | 1010 |
| 15 | 1111 |

### 2.2 Bit, Byte, and Word

| Term | Meaning |
|---|---|
| Bit | Smallest unit of binary information |
| Nibble | 4 bits |
| Byte | 8 bits |
| Word | Natural data-processing size of a processor architecture |

For example:

```text
1 Byte = 8 Bits

10101010
```

A 32-bit processor has a native architectural word size of 32 bits, while a 64-bit processor generally has a 64-bit architectural word size.

### 2.3 Converting Decimal to Binary

Consider decimal number 13.

Divide the number repeatedly by 2 and record the remainders.

| Division | Quotient | Remainder |
|---|---:|---:|
| 13 / 2 | 6 | 1 |
| 6 / 2 | 3 | 0 |
| 3 / 2 | 1 | 1 |
| 1 / 2 | 0 | 1 |

Read the remainders from bottom to top.

Therefore:

```text
Decimal 13 = Binary 1101
```

### 2.4 How Integers Are Stored in Binary

Consider the integer 10.

Its binary representation using 8 bits is:

```text
00001010
```

Each bit represents a power of 2.

```text
128  64  32  16  8  4  2  1
 0    0   0   0   1  0  1  0
```

Calculation:

```text
8 + 2 = 10
```

### 2.5 Signed and Unsigned Integer Representation

Computers use different binary representations for signed and unsigned integers.

Unsigned integers represent only non-negative values.

For an 8-bit unsigned integer:

```text
Minimum = 0
Maximum = 255
```

Signed integers commonly use two's complement representation.

For an 8-bit signed integer:

```text
Minimum = -128
Maximum = 127
```

#### Two's Complement Representation

Two's complement is a method used to represent negative integers in binary.

Consider +5:

```text
00000101
```

To represent -5:

**Step 1: Invert all bits.**

```text
00000101
11111010
```

**Step 2: Add 1.**

```text
11111010
       +1
---------
11111011
```

Therefore:

```text
+5 = 00000101
-5 = 11111011
```

Java uses signed integer types such as `byte`, `short`, `int`, and `long`.

### 2.6 What is Endianness?

Endianness describes the order in which the bytes of a multi-byte value are stored in memory.

There are two primary types:

1. Big Endian
2. Little Endian

Endianness affects byte ordering, not the logical numerical value.

### 2.7 Big Endian

In Big Endian representation, the most significant byte (MSB) is stored at the lowest memory address.

Example:

Consider the hexadecimal value:

```text
0x12345678
```

It contains four bytes:

```text
12 34 56 78
```

Big Endian memory layout:

| Memory Address | Stored Byte |
|---|---|
| 1000 | 12 |
| 1001 | 34 |
| 1002 | 56 |
| 1003 | 78 |

The most significant byte comes first.

### 2.8 Little Endian

In Little Endian representation, the least significant byte (LSB) is stored at the lowest memory address.

For the same value:

```text
0x12345678
```

Little Endian memory layout:

| Memory Address | Stored Byte |
|---|---|
| 1000 | 78 |
| 1001 | 56 |
| 1002 | 34 |
| 1003 | 12 |

The least significant byte comes first.

### 2.9 Big Endian vs Little Endian

| Feature | Big Endian | Little Endian |
|---|---|---|
| Byte ordering | Most significant byte first | Least significant byte first |
| Lowest memory address | Contains MSB | Contains LSB |
| Common examples | Network byte order | x86/x86-64 processors |
| Usage | Network protocols and some architectures | Most common desktop/server CPU architectures |

Note: Endianness is architecture-dependent. Not every processor follows the same byte order.

### 2.10 Why is Endianness Important?

Endianness becomes important when exchanging binary data between systems.

Consider:

- Network communication.
- Binary file formats.
- Database storage formats.
- Embedded systems.
- Cross-platform applications.
- Serialization and deserialization.

For example, network protocols commonly use Big Endian byte order, known as network byte order.

If two systems interpret multi-byte values using different byte orders without conversion, they may interpret the same bytes as different values.

### 2.11 Endianness in Java

Java provides the `ByteOrder` class to work with byte ordering.

Example:

```java
import java.nio.ByteBuffer;
import java.nio.ByteOrder;

public class EndiannessExample {

    public static void main(String[] args) {

        int value = 0x12345678;

        ByteBuffer bigEndian =
            ByteBuffer.allocate(4)
                .order(ByteOrder.BIG_ENDIAN);

        bigEndian.putInt(value);

        System.out.println(
            "Big Endian: " +
            bytesToHex(bigEndian.array())
        );

        ByteBuffer littleEndian =
            ByteBuffer.allocate(4)
                .order(ByteOrder.LITTLE_ENDIAN);

        littleEndian.putInt(value);

        System.out.println(
            "Little Endian: " +
            bytesToHex(littleEndian.array())
        );
    }

    private static String bytesToHex(byte[] bytes) {

        StringBuilder result = new StringBuilder();

        for (byte b : bytes) {
            result.append(
                String.format("%02X ", b & 0xFF)
            );
        }

        return result.toString();
    }
}
```

Output:

```text
Big Endian: 12 34 56 78

Little Endian: 78 56 34 12
```

Java's `ByteBuffer` uses Big Endian by default, but the byte order can be changed explicitly.

### 2.12 Where Do Backend Developers Encounter Endianness?

Endianness matters when:

- Reading binary files.
- Implementing network protocols.
- Processing raw byte arrays.
- Communicating with embedded devices.
- Integrating systems written in different programming languages.
- Working with low-level serialization formats.

For ordinary Java REST APIs using JSON, developers generally do not need to handle endianness manually because the data is represented as text.

---

## 3. Stack Memory vs Heap Memory

### 3.1 What is Stack Memory?

Stack memory is a memory area used to manage method execution and local execution state.

In Java, each thread has its own JVM stack.

Whenever a method is called, a new stack frame is created.

A stack frame generally contains:

- Local variables.
- Method parameters.
- Intermediate calculation values.
- Information needed to return to the calling method.
- Operand stack and other JVM execution information.

When the method completes, its stack frame is removed.

### 3.2 How Stack Memory Works

Consider:

```java
public class StackExample {

    public static void main(String[] args) {

        int a = 10;
        int b = 20;

        int result = calculate(a, b);

        System.out.println(result);
    }

    public static int calculate(int x, int y) {

        int sum = x + y;

        return sum;
    }
}
```

Execution flow:

**Step 1: Main Method Starts**

A stack frame is created for `main()`.

It contains local variables such as:

```text
a = 10
b = 20
```

**Step 2: Calculate Method Is Called**

A new stack frame is created for `calculate()`.

It contains:

```text
x = 10
y = 20
sum = 30
```

**Step 3: Method Returns**

The `calculate()` method returns 30.

Its stack frame is removed.

**Step 4: Main Continues**

The returned value is assigned to `result` in the `main()` frame.

### 3.3 Stack Memory Diagram

```text
        JVM Stack
     +----------------+
     | calculate()    |
     |----------------|
     | x = 10         |
     | y = 20         |
     | sum = 30       |
     +----------------+
     | main()         |
     |----------------|
     | a = 10         |
     | b = 20         |
     | result = 30    |
     +----------------+
```

The stack grows and shrinks as method calls occur. The exact physical stack layout is JVM and platform-dependent.

### 3.4 What is Heap Memory?

Heap memory is the JVM memory area primarily used for allocating Java objects and arrays.

Objects created using the `new` keyword are generally allocated in the heap.

Example:

```java
public class HeapExample {

    public static void main(String[] args) {

        Employee employee = new Employee();

        employee.setName("John");
        employee.setAge(30);
    }
}

class Employee {

    String name;
    int age;

    public void setName(String name) {
        this.name = name;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

Here:

- The `employee` local reference is part of the `main()` method's execution state.
- The `Employee` object is allocated in the heap.
- The object's instance fields are stored as part of the object.
- The String object representing `"John"` is also an object, with its own heap allocation or possible JVM optimizations.

Important: A reference variable and the object it refers to are conceptually different.

### 3.5 Heap Memory Diagram

```text
             JVM Stack
        +------------------+
        | main()           |
        |------------------|
        | employee ------- |--------+
        +------------------+        |
                                    |
                                    v
                              JVM Heap
                         +------------------+
                         | Employee Object  |
                         |------------------|
                         | name ------------|----+
                         | age = 30         |    |
                         +------------------+    |
                                                 |
                                                 v
                                           String Object
                                           "John"
```

This is a conceptual diagram. JVM optimizations can change actual physical allocation.

### 3.6 Stack vs Heap Memory

| Feature | Stack | Heap |
|---|---|---|
| Purpose | Method execution and local state | Object and array allocation |
| Organization | Stack frames | Dynamically managed memory |
| Ownership | Each thread has its own JVM stack | Shared by threads within the JVM |
| Allocation | Generally automatic during method execution | Managed by JVM allocation mechanisms |
| Deallocation | Frames removed when methods return | Objects reclaimed by garbage collection when eligible |
| Access | Method-local execution state | Objects accessed through references |
| Typical problem | StackOverflowError | OutOfMemoryError |
| Lifetime | Associated with method/thread execution | Can extend beyond a method call |

### 3.7 What is StackOverflowError?

StackOverflowError occurs when a thread requires more stack space than is available.

A common cause is uncontrolled recursion.

Example:

```java
public class StackOverflowExample {

    public static void main(String[] args) {

        callMethod();
    }

    public static void callMethod() {

        callMethod();
    }
}
```

Each recursive call creates another method invocation.

Because there is no termination condition, the stack eventually runs out of available space.

Result:

```text
Exception in thread "main"
java.lang.StackOverflowError
```

Solutions:

- Add a proper recursion termination condition.
- Reduce unnecessary recursion.
- Use iteration where appropriate.
- Increase thread stack size only when justified.

### 3.8 What is OutOfMemoryError?

OutOfMemoryError occurs when the JVM cannot allocate additional memory required by an operation.

Example:

```java
import java.util.ArrayList;
import java.util.List;

public class OutOfMemoryExample {

    public static void main(String[] args) {

        List<byte[]> data = new ArrayList<>();

        while (true) {
            data.add(new byte[1024 * 1024]);
        }
    }
}
```

This program continuously allocates approximately 1 MB byte arrays and retains references to them.

Because the objects remain reachable, garbage collection cannot reclaim them.

Eventually, the JVM may throw:

```text
java.lang.OutOfMemoryError: Java heap space
```

### 3.9 Does Java Store All Local Variables in Stack Memory?

Not necessarily.

At the Java language level, local variables belong to method execution.

However, their actual physical storage depends on JVM implementation and JIT compiler optimizations.

For example:

- Local primitive values may be stored in registers or stack-related execution storage.
- Object references may be stored in registers or stack-related execution storage.
- Objects are conceptually allocated in the heap, but escape analysis and scalar replacement can eliminate some physical heap allocations.

Therefore, stack and heap should be understood as JVM memory-management concepts rather than a guarantee about the exact physical location of every value.

---

## 4. Memory Allocation and Deallocation

### 4.1 What is Memory Allocation?

Memory allocation is the process of reserving memory space for data and objects during program execution.

Applications require memory to store:

- Variables.
- Objects.
- Arrays.
- Strings.
- Method execution information.
- Runtime data structures.

Memory allocation can happen at different stages and in different memory regions.

### 4.2 Types of Memory Allocation

There are two major conceptual types:

1. Static allocation.
2. Dynamic allocation.

#### A. Static Memory Allocation

Static allocation refers to memory whose size and lifetime are determined before or independently of normal dynamic object allocation.

Examples include:

- Global variables in languages such as C.
- Static data sections.
- Fixed-size memory regions.

In Java, class-level static fields are associated with their declaring class and are managed as part of JVM class/runtime data. Their exact physical placement is JVM-dependent.

Example:

```java
public class StaticExample {

    static int count = 100;

    public static void main(String[] args) {

        System.out.println(count);
    }
}
```

#### B. Dynamic Memory Allocation

Dynamic allocation occurs during program execution when memory is requested as needed.

Java example:

```java
Employee employee = new Employee();
```

The JVM allocates an object for `Employee` and returns a reference.

Dynamic allocation provides flexibility because the application does not need to know every required object size before execution.

### 4.3 How Java Allocates Memory

Consider:

```java
public class MemoryExample {

    public static void main(String[] args) {

        int number = 100;

        Employee employee = new Employee();

        employee.name = "John";
    }
}

class Employee {
    String name;
}
```

Conceptually:

1. The JVM creates a stack frame for `main()`.
2. The local variable `number` becomes part of method execution state.
3. The `Employee` object is allocated in the heap.
4. The local reference `employee` refers to the object.
5. The String object is referenced by the object's `name` field.

### 4.4 What is Memory Deallocation?

Memory deallocation is the process of releasing memory that is no longer required.

Different programming languages use different approaches.

Examples:

- C/C++: Developers can explicitly release dynamically allocated memory using mechanisms such as `free()` or `delete`.
- Java: Garbage Collection automatically reclaims eligible heap objects.
- Python: Uses reference counting and garbage collection mechanisms.

### 4.5 Memory Deallocation in Java

Java uses Garbage Collection (GC) to reclaim heap memory occupied by objects that are no longer reachable.

Example:

```java
public class GarbageCollectionExample {

    public static void main(String[] args) {

        Employee employee = new Employee();

        employee.name = "John";

        employee = null;
    }
}

class Employee {
    String name;
}
```

Initially:

```text
employee ------> Employee Object
```

After assigning null:

```text
employee ------> null

Employee Object
(No remaining reference from this example)
```

If the object is no longer reachable from any GC root, it becomes eligible for garbage collection.

Important: Eligible does not mean immediately collected. Garbage Collection runs according to JVM policies and memory pressure.

### 4.6 How Garbage Collection Works

Garbage Collection is the JVM process of identifying and reclaiming memory occupied by unreachable objects.

A simplified process:

**Step 1: Object Allocation**

Objects are allocated in JVM-managed heap memory.

**Step 2: Reference Tracking**

The JVM maintains object reachability relationships.

**Step 3: Identify GC Roots**

The garbage collector starts tracing from GC roots.

Examples:

- References from active thread stacks.
- Static references.
- JNI references.
- Other JVM-managed roots.

**Step 4: Reachability Analysis**

The JVM identifies objects reachable from those roots.

**Step 5: Reclaim Unreachable Objects**

Objects that are no longer reachable can have their memory reclaimed.

**Step 6: Memory Reuse**

The reclaimed memory becomes available for future allocations.

### 4.7 Java Heap Memory Structure

A traditional generational JVM heap model is:

```text
                 JVM Heap
                    |
          +---------+---------+
          |                   |
       Young Generation    Old Generation
          |                   |
     +----+----+              |
     |    |    |              |
    Eden S0   S1          Long-lived Objects
```

Where:

- Eden: Most newly allocated objects initially enter this region.
- Survivor 0 (S0): One survivor space.
- Survivor 1 (S1): The other survivor space.
- Old Generation: Holds objects that survive long enough to be promoted under the collector's policies.

This is a simplified traditional generational model. Actual heap organization and collection behavior vary by garbage collector.

### 4.8 Types of Garbage Collection

Common JVM garbage collectors include:

| Garbage Collector | Purpose |
|---|---|
| Serial GC | Simple, single-threaded garbage collection |
| Parallel GC | Uses multiple threads for collection |
| G1 GC | Balances throughput and pause-time goals |
| ZGC | Designed for very low pause times |
| Shenandoah GC | Designed for low-pause concurrent collection |

The appropriate garbage collector depends on application requirements, heap size, latency targets, and workload.

### 4.9 Memory Leak in Java

A memory leak occurs when an application unintentionally retains references to objects that are no longer needed.

Even though Java provides automatic garbage collection, memory leaks are still possible.

Example:

```java
import java.util.ArrayList;
import java.util.List;

public class MemoryLeakExample {

    private static final List<byte[]> CACHE =
        new ArrayList<>();

    public static void main(String[] args) {

        while (true) {
            CACHE.add(new byte[1024 * 1024]);
        }
    }
}
```

The static collection continuously retains references to allocated arrays.

Because these objects remain reachable, the garbage collector cannot reclaim them.

Possible consequences:

- Increasing heap usage.
- Frequent garbage collection.
- Application slowdown.
- OutOfMemoryError.

### 4.10 How to Troubleshoot Memory Issues in Java

Useful tools and techniques:

1. `jstat`: Monitor JVM garbage collection statistics.
2. `jmap`: Inspect heap information and generate heap dumps.
3. `jcmd`: Execute diagnostic commands against JVM processes.
4. Java Flight Recorder (JFR): Analyze JVM performance and memory behavior.
5. VisualVM: Inspect heap usage, threads, and CPU behavior.
6. Eclipse MAT: Analyze heap dumps and identify memory retention.

Important JVM monitoring metrics:

- Heap usage.
- Old generation occupancy.
- Allocation rate.
- GC frequency.
- GC pause duration.
- Number of live objects.

---

## 5. Context Switching and CPU Scheduling

### 5.1 What is CPU Scheduling?

CPU scheduling is the process through which the operating system decides which runnable thread or process should execute on a CPU logical processor.

A computer can have many runnable threads but a limited number of logical processors.

Therefore, the operating system schedules execution to share CPU resources among them.

Example:

Suppose a system has:

- 4 logical processors.
- 20 runnable threads.

The operating system selects which threads execute and when.

### 5.2 What is a Process?

A process is an instance of a running program.

It has its own process-level resources, including:

- Virtual address space.
- Process identifiers.
- Memory mappings.
- Operating system resources.
- One or more threads.

Examples:

- A running Java application.
- A database server.
- A web browser.
- A background service.

### 5.3 What is a Thread?

A thread is an execution unit within a process.

A process can contain multiple threads.

Threads in the same process generally share:

- Heap memory.
- Static data.
- Process resources.
- Open resources such as files and sockets, subject to operating system behavior.

Each thread has its own:

- Execution state.
- Program counter or instruction pointer.
- CPU register state.
- Stack.
- Thread-local storage.

### 5.4 Process vs Thread

| Feature | Process | Thread |
|---|---|---|
| Definition | Running program instance | Execution unit within a process |
| Memory | Separate virtual address space | Shares process address space |
| Communication | Often requires IPC | Can communicate through shared memory |
| Creation overhead | Generally higher | Generally lower |
| Isolation | Stronger process-level isolation | Less isolation |
| Failure impact | Process failure is generally isolated | A thread failure can affect the process |

### 5.5 What is Context Switching?

Context switching is the process of saving the execution state of one thread or process and restoring the execution state of another.

It allows the operating system to switch CPU execution between different tasks.

For example:

Suppose Thread A is currently executing on a CPU.

A higher-priority task becomes runnable, or the scheduler decides to run another task.

The operating system may:

1. Save Thread A's CPU execution state.
2. Select Thread B.
3. Restore Thread B's saved execution state.
4. Resume Thread B.

The CPU then continues executing Thread B.

### 5.6 What Information Is Saved During Context Switching?

The saved execution state can include:

- CPU registers.
- Program counter.
- Stack pointer.
- Processor status information.
- Scheduling-related state.
- Other architecture-specific execution information.

The operating system stores and restores the necessary state using kernel-managed data structures.

### 5.7 Context Switching Diagram

```text
       CPU Executing Thread A
                 |
                 v
          Context Switch
                 |
                 v
       Save Thread A State
                 |
                 v
       Scheduler Selects B
                 |
                 v
      Restore Thread B State
                 |
                 v
       CPU Executes Thread B
```

### 5.8 Why Does Context Switching Happen?

Common reasons include:

1. Time slice expiration.
2. Thread blocking on I/O.
3. Higher-priority thread becoming runnable.
4. Thread voluntarily yielding the CPU.
5. Interrupt handling and scheduling decisions.
6. A thread waiting for a lock or another synchronization event.

### 5.9 Types of Context Switching

#### A. Process Context Switching

The CPU switches execution between threads belonging to different processes.

Depending on the operating system and architecture, this may involve changing address-space-related state and memory translation context.

#### B. Thread Context Switching

The CPU switches execution between threads.

When switching between threads of the same process, the address space can remain the same, so some operations may be less expensive than switching between different processes.

### 5.10 Context Switching Overhead

Context switching introduces overhead because the CPU and operating system must save and restore execution state.

Additional performance effects may include:

- Cache disruption.
- Translation Lookaside Buffer (TLB) effects.
- Scheduler overhead.
- Reduced useful CPU execution time.

Example:

Suppose a CPU has many runnable threads competing for a limited number of cores.

The operating system frequently switches between threads.

This can increase scheduling overhead and reduce application throughput.

Therefore, creating more threads does not always improve performance.

### 5.11 What is a CPU Scheduler?

The CPU scheduler is an operating system component responsible for selecting which runnable task should execute next.

Modern operating systems use sophisticated scheduling algorithms that consider fairness, priority, CPU utilization, responsiveness, and other requirements.

Common scheduling concepts include:

#### A. First Come First Served (FCFS)

Tasks execute in the order in which they enter the ready queue.

Advantages:
- Simple to implement.
- Easy to understand.

Disadvantages:
- Long tasks can delay short tasks.
- Poor responsiveness for interactive workloads.

#### B. Shortest Job First (SJF)

The task with the shortest expected CPU burst is selected first.

Advantages:
- Can minimize average waiting time when burst lengths are known.

Disadvantages:
- Actual CPU burst duration is difficult to predict.
- Long tasks may experience starvation.

#### C. Round Robin (RR)

Each task receives a fixed time slice called a time quantum.

When the time quantum expires, the scheduler may select another runnable task.

Advantages:
- Fair CPU sharing.
- Suitable for explaining time-sharing systems.

Disadvantages:
- Very small time slices can cause excessive context switching.
- Very large time slices reduce responsiveness.

#### D. Priority Scheduling

Tasks are selected based on priority.

Higher-priority tasks generally receive preference.

Advantages:
- Important tasks can be scheduled earlier.

Disadvantages:
- Lower-priority tasks may experience starvation.
- Priority inversion can occur.

Note: These are classic scheduling algorithms used for understanding operating-system concepts. Modern operating systems generally use more sophisticated scheduling implementations.

### 5.12 Scheduling Example: Round Robin

Suppose there are three processes:

| Process | CPU Burst Time |
|---|---:|
| P1 | 6 ms |
| P2 | 4 ms |
| P3 | 5 ms |

Time quantum = 2 ms.

Execution order:

```text
P1 -> P2 -> P3 -> P1 -> P2 -> P3 -> P1 -> P3
```

Gantt chart:

```text
| P1 | P2 | P3 | P1 | P2 | P3 | P1 | P3 |
0    2    4    6    8   10   12   14   15
```

Each process gets an opportunity to execute for up to 2 ms during its turn.

This example illustrates the Round Robin concept, not the exact scheduling behavior of modern desktop or server operating systems.

---

## 6. Context Switching in Java Applications

### 6.1 Java Threads and Operating System Threads

Java applications use threads to execute tasks concurrently.

On modern mainstream JVM implementations, ordinary platform threads are generally mapped to operating system threads.

The operating system scheduler decides when these threads execute on available logical processors.

Example:

```java
public class ThreadExample {

    public static void main(String[] args) {

        Thread thread1 = new Thread(() -> {
            for (int i = 0; i < 5; i++) {
                System.out.println(
                    "Thread 1: " + i
                );
            }
        });

        Thread thread2 = new Thread(() -> {
            for (int i = 0; i < 5; i++) {
                System.out.println(
                    "Thread 2: " + i
                );
            }
        });

        thread1.start();
        thread2.start();
    }
}
```

Both threads can be runnable at the same time.

If the system has sufficient available logical processors, they may execute simultaneously.

Otherwise, the operating system schedules them across the available processors.

### 6.2 What Happens When a Java Thread Waits for I/O?

Consider:

```java
public void processOrder() {

    Order order = orderRepository.findById(101L)
        .orElseThrow();

    System.out.println(order);
}
```

A simplified execution flow:

1. A Java thread starts executing `processOrder()`.
2. It sends a database request.
3. The database operation waits for I/O.
4. The operating system may block the underlying thread while it waits.
5. The CPU can execute another runnable thread.
6. When the I/O operation completes, the waiting thread becomes runnable again.
7. The scheduler eventually schedules it.
8. The application continues processing.

This is why I/O-bound applications can benefit from concurrency.

### 6.3 Platform Threads vs Virtual Threads

Java 21 introduced virtual threads as a production-ready feature.

Platform threads are typically backed by operating system threads.

Virtual threads are lightweight JVM-managed threads.

Important differences:

| Feature | Platform Thread | Virtual Thread |
|---|---|---|
| Management | JVM and OS | JVM |
| OS thread relationship | Typically one-to-one | Many virtual threads can share a smaller number of carrier threads |
| Memory overhead | Generally higher | Generally lower |
| Best use | General-purpose execution and CPU work | Large numbers of mostly waiting tasks |
| CPU execution | Uses CPU cores | Also uses CPU cores through carrier threads |

Example using Java 21:

```java
public class VirtualThreadExample {

    public static void main(String[] args) {

        try (var executor =
                java.util.concurrent.Executors
                    .newVirtualThreadPerTaskExecutor()) {

            for (int i = 0; i < 1000; i++) {

                executor.submit(() -> {

                    try {
                        Thread.sleep(1000);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }

                    System.out.println(
                        Thread.currentThread()
                    );
                });
            }
        }
    }
}
```

Virtual threads are useful for applications that handle many concurrent I/O-bound tasks.

They do not increase the physical CPU processing capacity.

For CPU-intensive work, the number of concurrently executing tasks is still limited by available CPU resources.

---

## 7. Real-World Backend Application Example

Consider a Spring Boot microservice handling customer requests.

The application has:

- 8 CPU logical processors.
- A Java JVM.
- Multiple request-handling threads.
- A MySQL database.
- An external REST API.
- A JVM heap of configured size.

A simplified request flow:

```text
             Client Request
                    |
                    v
              Spring Boot
                    |
                    v
               JVM Thread
                    |
                    v
             CPU Scheduling
                    |
          +---------+---------+
          |                   |
          v                   v
      CPU Processing      Database I/O
          |                   |
          v                   v
      CPU Execution       Thread Waiting
          |                   |
          |              Database Response
          |                   |
          +---------+---------+
                    |
                    v
              Process Data
                    |
                    v
             Build Response
                    |
                    v
             Client Response
```

The developer needs to understand these concepts to diagnose performance issues.

For example:

**Scenario 1: High CPU utilization**

Possible causes:
- Complex calculations.
- Inefficient algorithms.
- Excessive serialization.
- CPU-intensive loops.

**Scenario 2: High memory usage**

Possible causes:
- Too many retained objects.
- Memory leaks.
- Large collections.
- Excessive caching.
- High allocation rate.

**Scenario 3: High thread count**

Possible causes:
- Excessive thread creation.
- Blocking I/O operations.
- Poor thread pool configuration.
- Long-running tasks.

**Scenario 4: High context switching**

Possible causes:
- Too many runnable threads.
- Very small workloads distributed across many threads.
- Excessive synchronization.
- CPU oversubscription.

**Scenario 5: Slow database requests**

Possible causes:
- Missing database indexes.
- Slow SQL queries.
- Connection pool exhaustion.
- Database resource limitations.
- Network latency.

Understanding computer architecture and operating-system concepts helps identify the actual bottleneck instead of randomly increasing thread counts or server resources.

---

## 8. Important Interview Questions and Answers

### Q1. What is Von Neumann Architecture?

Von Neumann Architecture is a computer design in which program instructions and data share the same main memory system.

The CPU fetches instructions and accesses data from this memory system to execute programs.

### Q2. What is the Von Neumann Bottleneck?

It is a performance limitation caused by sharing the memory system and communication path for instructions and data.

The CPU may have to wait for memory operations, limiting overall processing performance.

### Q3. What is the difference between Von Neumann and Harvard Architecture?

Von Neumann uses a shared instruction and data memory system, whereas Harvard uses separate instruction and data memories.

Harvard architecture can support independent instruction and data access.

### Q4. What is binary representation?

Binary representation is a method of representing information using only two digits: 0 and 1.

Computers use binary to represent numbers, characters, instructions, and other data.

### Q5. What is Endianness?

Endianness defines the order in which bytes of a multi-byte value are stored in memory.

Big Endian stores the most significant byte first, while Little Endian stores the least significant byte first.

### Q6. What is the difference between Big Endian and Little Endian?

For the value `0x12345678`:

Big Endian:

```text
12 34 56 78
```

Little Endian:

```text
78 56 34 12
```

### Q7. Why is Endianness important in distributed systems?

Different systems may use different byte orders when processing binary data.

When transferring binary data, the sender and receiver must agree on byte ordering or perform the necessary conversion.

Otherwise, the receiver may interpret values incorrectly.

### Q8. What is the difference between stack and heap memory?

Stack memory stores method execution frames and thread-specific execution state.

Heap memory stores Java objects and arrays.

Each Java thread has its own JVM stack, while the heap is shared within the JVM.

### Q9. What happens when a Java method is called?

The JVM creates a new stack frame for the method invocation.

The frame contains local execution information, including local variables and operand stack information.

When the method returns, its frame is removed.

### Q10. Can Java have memory leaks even with Garbage Collection?

Yes.

If an application unintentionally retains references to objects that are no longer required, those objects remain reachable and cannot be reclaimed by the garbage collector.

### Q11. What is the difference between StackOverflowError and OutOfMemoryError?

- StackOverflowError generally occurs when a thread exhausts its available stack space, often due to deep or uncontrolled recursion.
- OutOfMemoryError occurs when the JVM cannot satisfy a memory allocation request.

### Q12. What is Garbage Collection?

Garbage Collection is the JVM process of reclaiming memory occupied by objects that are no longer reachable.

It helps manage heap memory automatically.

### Q13. What is a memory leak in Java?

A memory leak occurs when unnecessary objects remain reachable because references are unintentionally retained.

This can cause increasing memory usage and eventually OutOfMemoryError.

### Q14. What is CPU scheduling?

CPU scheduling is the operating system mechanism for selecting which runnable thread or process should execute on an available CPU logical processor.

### Q15. What is context switching?

Context switching is the process of saving the execution state of one thread or process and restoring another task's execution state.

It allows the CPU to switch between multiple tasks.

### Q16. What causes context switching?

Common causes include:

- Time slice expiration.
- I/O blocking.
- Higher-priority tasks becoming runnable.
- Thread yielding.
- Scheduling decisions.

### Q17. Why is context switching expensive?

Context switching introduces overhead from saving and restoring execution state.

It can also affect CPU caches and memory translation structures, reducing useful processing time.

### Q18. What is the difference between a process and a thread?

A process is a running program with its own virtual address space and resources.

A thread is an execution unit within a process.

Multiple threads within one process generally share the same heap and process resources.

### Q19. What happens when a Java thread waits for a database response?

The thread may enter a waiting or blocked state while the database operation is in progress.

The CPU can execute other runnable threads during this time.

When the database response arrives, the thread becomes eligible to run again.

### Q20. Does increasing the number of Java threads improve performance?

Not always.

More threads can improve concurrency for I/O-bound workloads, but excessive threads can increase memory consumption, scheduling overhead, and context switching.

The appropriate thread count depends on workload characteristics and available system resources.

### Q21. What is the difference between platform threads and virtual threads?

Platform threads are typically mapped one-to-one to operating system threads.

Virtual threads are lightweight JVM-managed threads that can execute many concurrent tasks using a smaller number of carrier threads.

Virtual threads are particularly useful for I/O-heavy applications.

### Q22. What happens when a process performs an I/O operation?

The process requests an operation through the operating system.

If the operation requires waiting, the associated thread may block, allowing the CPU scheduler to run another task.

After the operation completes, the thread becomes runnable again.

---

## 9. Key Takeaways

| Concept | Important Point |
|---|---|
| Von Neumann Architecture | Instructions and data share the same main memory system |
| Von Neumann Bottleneck | Shared memory communication can limit CPU performance |
| Harvard Architecture | Uses separate instruction and data memories |
| Binary | Represents data using 0 and 1 |
| Bit | Smallest unit of binary information |
| Byte | 8 bits |
| Two's Complement | Common representation for signed integers |
| Big Endian | Most significant byte comes first |
| Little Endian | Least significant byte comes first |
| Stack Memory | Stores method execution frames |
| Heap Memory | Stores Java objects and arrays |
| StackOverflowError | Thread stack space is exhausted |
| OutOfMemoryError | JVM cannot satisfy a memory allocation |
| Memory Allocation | Reserves memory for program data |
| Memory Deallocation | Releases memory no longer required |
| Garbage Collection | Reclaims eligible unreachable Java objects |
| Memory Leak | Unnecessary objects remain reachable |
| CPU Scheduling | Selects runnable tasks for CPU execution |
| Context Switching | Saves and restores execution state |
| Process | Running program with its own address space |
| Thread | Execution unit within a process |
| Virtual Thread | Lightweight JVM-managed thread |

---

## 10. Final Understanding for Java Backend Developers

These concepts are particularly important when developing and optimizing Java backend applications.

As a backend developer, you should understand the following relationships:

1. **Von Neumann Architecture:** Explains how the CPU accesses instructions and data from memory.
2. **Binary Representation:** Explains how data is represented at the hardware level.
3. **Endianness:** Helps when processing binary data and communicating between different systems.
4. **Stack Memory:** Helps understand method calls, recursion, and StackOverflowError.
5. **Heap Memory:** Helps understand Java object allocation and memory consumption.
6. **Garbage Collection:** Explains how the JVM manages object memory automatically.
7. **CPU Scheduling:** Explains how operating systems execute multiple threads.
8. **Context Switching:** Explains the overhead associated with switching between execution tasks.
9. **Virtual Threads:** Help build highly concurrent I/O-bound Java applications.

**Most important interview takeaway:** A Java application does not execute independently of the underlying hardware and operating system. JVM memory management, thread execution, CPU scheduling, and memory access patterns all influence application performance, scalability, and resource utilization.
# 1.2 Operating System Fundamentals

## 1. Kernel and User Space

An operating system divides its execution environment into two main areas: **Kernel Space** and **User Space**.

### Kernel Space

Kernel space is a privileged memory area where the operating system kernel executes.

**Responsibilities:**
- Manages CPU scheduling and process execution.
- Handles memory allocation and management.
- Controls hardware devices through device drivers.
- Manages file systems and storage.
- Handles interrupts and system calls.
- Provides security and access control.

### User Space

User space is an isolated memory area where application programs execute with restricted privileges.

**Responsibilities:**
- Executes user applications such as browsers, IDEs and media players.
- Runs application-level processes and threads.
- Requests operating system services through system calls.
- Prevents applications from directly accessing protected hardware and kernel memory.

### Kernel Space vs User Space

| Feature | Kernel Space | User Space |
|---|---|---|
| Execution privilege | Privileged mode | User mode |
| Access | Hardware and system resources | Restricted access |
| Memory | Kernel memory | Application memory |
| Failure impact | Can crash the entire OS | Usually affects the application |
| Examples | Kernel, device drivers | Browser, Java application |

**Example:**

When a Java application reads a file:

1. The Java application executes in user space.
2. It requests file access through an operating system API.
3. A system call transfers execution to kernel space.
4. The kernel interacts with the file system and storage device.
5. The result is returned to the application.

---

## 2. Process vs Thread

### Process

A process is an instance of a running program.

Each process has its own virtual address space and operating system resources.

**Characteristics:**
- Has its own virtual memory space.
- Maintains its own process control block (PCB).
- Contains at least one thread.
- Processes are isolated from each other.
- Communication between processes generally requires IPC mechanisms.

### Thread

A thread is the smallest unit of CPU execution within a process.

Multiple threads can execute within the same process.

**Characteristics:**
- Shares process memory with other threads.
- Has its own stack.
- Has its own program counter and CPU registers.
- Shares heap memory and process-level resources.
- Thread communication is generally easier because threads share memory.

### Process vs Thread Comparison

| Feature | Process | Thread |
|---|---|---|
| Definition | Running instance of a program | Execution unit within a process |
| Memory | Separate virtual address space | Shares process address space |
| Creation cost | Generally higher | Generally lower |
| Context switching | Generally more expensive | Generally less expensive |
| Communication | IPC mechanisms | Shared memory |
| Isolation | Stronger isolation | Less isolation |
| Failure impact | Usually isolated | Can affect the entire process |
| Resources | Own process resources | Shares process resources |

**Example:**

Consider a web browser:

- The browser may use multiple processes for tabs or services.
- Each process may contain multiple threads.
- One thread handles UI events.
- Another thread performs network operations.
- Another thread handles background tasks.

---

## 3. Multitasking and Multiprocessing

### Multitasking

Multitasking is an operating system capability that allows multiple tasks or processes to make progress concurrently.

The operating system switches CPU execution between tasks using CPU scheduling.

On a single-core CPU, multitasking is achieved through rapid context switching.

**Types of Multitasking:**

1. **Preemptive Multitasking**
   - The operating system decides how long a process can use the CPU.
   - A running process can be interrupted to execute another process.
   - Modern operating systems primarily use this approach.

2. **Cooperative Multitasking**
   - A running process voluntarily gives up CPU control.
   - Other processes execute when the current process yields control.
   - A process that does not yield can affect system responsiveness.

### Multiprocessing

Multiprocessing refers to using multiple CPU cores or processors to execute multiple processes or threads simultaneously.

**Characteristics:**
- Executes multiple tasks in parallel.
- Improves system throughput.
- Uses multiple CPU cores or processors.
- Supports parallel execution of independent workloads.

### Multitasking vs Multiprocessing

| Feature | Multitasking | Multiprocessing |
|---|---|---|
| Meaning | Multiple tasks make progress | Multiple CPUs or cores execute tasks |
| Execution | Concurrent | Can be parallel |
| CPU requirement | Can work on a single core | Requires multiple processing units |
| Main purpose | Better resource utilization | Parallel processing |
| Example | Switching between browser and music player | Running two CPU-intensive tasks on separate cores |

**Important Concept:**

- Concurrency means multiple tasks make progress during overlapping periods.
- Parallelism means multiple tasks execute at exactly the same time.

---

## 4. Thread Scheduling

Thread scheduling is the process of deciding which thread should execute on a CPU core and when.

The operating system scheduler manages thread execution based on scheduling policies, priorities and CPU availability.

### Types of Thread Scheduling

1. **Preemptive Scheduling**
   - The scheduler can interrupt a running thread.
   - CPU execution can be assigned to another thread.
   - Improves responsiveness and fairness.

2. **Cooperative Scheduling**
   - A thread voluntarily releases CPU control.
   - The scheduler selects another thread when the current thread yields or blocks.

### Common CPU Scheduling Algorithms

| Algorithm | Description |
|---|---|
| First Come First Served (FCFS) | Executes tasks in arrival order |
| Shortest Job First (SJF) | Selects the task with the shortest expected execution time |
| Round Robin (RR) | Assigns each task a fixed time quantum |
| Priority Scheduling | Executes higher-priority tasks first |
| Multilevel Queue | Divides tasks into different scheduling queues |
| Multilevel Feedback Queue | Allows tasks to move between queues based on their behavior |

### Thread Scheduling in Java

Java supports multithreading through the `Thread` class and the Executor framework.

Example:

```java
public class ThreadExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() ->
            System.out.println("Thread 1 running")
        );

        Thread t2 = new Thread(() ->
            System.out.println("Thread 2 running")
        );

        t1.start();
        t2.start();
    }
}
```

The operating system schedules the underlying native threads for execution.

**Important:** Calling `start()` creates a new execution path. Calling `run()` directly executes the method on the current thread.

---

## 5. Context Switching

Context switching is the process of saving the execution state of one process or thread and restoring the execution state of another.

It allows the CPU to switch between multiple tasks.

### Why Is Context Switching Required?

- To support multitasking.
- To execute higher-priority tasks.
- To handle interrupts.
- To allow a process to wait for I/O operations.
- To share CPU resources among multiple processes and threads.

### Steps Involved in Context Switching

1. The CPU stops executing the current process or thread.
2. The operating system saves its execution context.
3. The scheduler selects the next process or thread.
4. The operating system restores the selected task's execution context.
5. The CPU resumes execution from the saved instruction position.

### Information Saved During Context Switching

- Program Counter (PC).
- CPU registers.
- Stack Pointer (SP).
- Process or thread execution state.
- Scheduling-related information.
- Memory management information when required.

### Process Context Switching vs Thread Context Switching

| Feature | Process Switching | Thread Switching |
|---|---|---|
| Address space | May require changing address spaces | Usually shares the same address space |
| Registers | Saved and restored | Saved and restored |
| Memory management | May involve memory mapping changes | Usually less overhead |
| Overhead | Generally higher | Generally lower |

### Context Switching Overhead

Context switching consumes CPU time without directly performing application work.

Excessive context switching can reduce system performance.

**Example:**

Suppose a computer is running:

- IntelliJ IDEA
- Google Chrome
- MySQL Server
- Background services

The operating system switches CPU execution between runnable tasks to provide responsive multitasking.

---

## 6. Process Lifecycle

A process moves through different states during its execution.

### Main Process States

1. **New**
   - The process is being created.
   - The operating system initializes its resources.

2. **Ready**
   - The process is prepared to execute.
   - It is waiting for CPU allocation.

3. **Running**
   - The CPU is executing the process instructions.

4. **Waiting / Blocked**
   - The process is waiting for an event or resource.
   - Example: Waiting for disk I/O or network data.

5. **Terminated**
   - The process has completed execution or has been stopped.

### Process State Transitions

```text
        New
         |
         v
       Ready <----------------+
         |                    |
         v                    |
       Running                |
       /     \                |
      /       \               |
     v         v              |
 Waiting    Terminated        |
     |                       |
     +-----------------------+
          Event completed
```

Additional transition:

- Running → Ready: The scheduler preempts the process or its time quantum expires.
- Running → Waiting: The process requests I/O or waits for an event.
- Waiting → Ready: The required event or I/O operation completes.

### Process Control Block (PCB)

A Process Control Block is a kernel data structure that stores information about a process.

**PCB typically contains:**

- Process ID (PID).
- Process state.
- Program counter.
- CPU registers.
- CPU scheduling information.
- Memory management information.
- I/O status information.
- Accounting information.

The operating system uses the PCB to manage processes and perform context switching.

---

## 7. Thread Lifecycle

A thread lifecycle describes the different states a thread passes through from creation to completion.

### Common Thread States

1. **New**
   - A thread object has been created.
   - The thread has not started execution.

2. **Runnable**
   - The thread is eligible to execute.
   - It may be waiting for CPU scheduling or actively running.

3. **Blocked**
   - The thread is waiting to acquire a monitor lock.

4. **Waiting**
   - The thread waits indefinitely for another thread to perform a particular action.

5. **Timed Waiting**
   - The thread waits for a specified period.
   - Examples include `sleep()` and timed `wait()`.

6. **Terminated**
   - The thread has completed execution or terminated due to an uncaught exception.

### Java Thread Lifecycle

Java defines six official thread states through the `Thread.State` enum:

| Java Thread State | Description |
|---|---|
| NEW | Thread created but not started |
| RUNNABLE | Thread eligible to run or currently running |
| BLOCKED | Waiting to acquire a monitor lock |
| WAITING | Waiting indefinitely for another thread |
| TIMED_WAITING | Waiting for a specified duration |
| TERMINATED | Thread execution completed |

### Java Thread Lifecycle Example

```java
public class ThreadLifecycleExample {

    public static void main(String[] args)
            throws InterruptedException {

        Thread thread = new Thread(() -> {

            System.out.println("Thread is running");

            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

            System.out.println("Thread execution completed");
        });

        // NEW state
        System.out.println(thread.getState());

        // Start the thread
        thread.start();

        // Wait for thread completion
        thread.join();

        // TERMINATED state
        System.out.println(thread.getState());
    }
}
```

### Important Thread Methods

| Method | Description |
|---|---|
| `start()` | Starts a new thread |
| `run()` | Contains the thread's execution logic |
| `sleep()` | Pauses the current thread for a specified duration |
| `join()` | Waits for another thread to complete |
| `yield()` | Hints that the current thread is willing to yield CPU time |
| `wait()` | Releases the monitor lock and waits for notification |
| `notify()` | Wakes up one thread waiting on the object's monitor |
| `notifyAll()` | Wakes up all threads waiting on the object's monitor |
| `interrupt()` | Requests interruption of a thread |

### Process Lifecycle vs Thread Lifecycle

| Feature | Process Lifecycle | Thread Lifecycle |
|---|---|---|
| Creation | Process creation | Thread creation |
| Execution unit | Process | Thread |
| Main states | New, Ready, Running, Waiting, Terminated | New, Runnable, Blocked, Waiting, Timed Waiting, Terminated in Java |
| Scheduling | Process or its threads are scheduled | Threads are scheduled |
| Memory | Own virtual address space | Shares process address space |
| Termination | Process execution ends | Individual thread execution ends |

---

## Key Takeaways

- **Kernel Space:** Privileged area where the operating system kernel executes.
- **User Space:** Restricted area where application programs execute.
- **Process:** An instance of a running program with its own virtual address space.
- **Thread:** A unit of execution within a process.
- **Multitasking:** Multiple tasks make progress through CPU scheduling.
- **Multiprocessing:** Multiple processing units execute tasks in parallel.
- **Thread Scheduling:** Determines which thread gets CPU execution.
- **Context Switching:** Saves and restores execution state when switching tasks.
- **Process Lifecycle:** Describes the states of a process from creation to termination.
- **Thread Lifecycle:** Describes the states of a thread from creation to termination.

## Important Interview Questions

1. What is the difference between kernel space and user space?
2. What is the difference between a process and a thread?
3. Can multiple threads share the same heap memory?
4. What is the difference between concurrency and parallelism?
5. What is the difference between multitasking and multiprocessing?
6. How does thread scheduling work?
7. What happens internally during context switching?
8. Why is process context switching generally more expensive than thread context switching?
9. What is a Process Control Block (PCB)?
10. What are the different states of a process?
11. What are the six official Java thread states?
12. What is the difference between `sleep()`, `wait()` and `join()`?
13. What is the difference between `start()` and `run()`?
14. Can a terminated Java thread be restarted?
15. What happens when a thread throws an uncaught exception?


## 1.3 Operating System – Process Synchronization and Memory Management

## 1. Inter-Process Communication (IPC)

Inter-Process Communication (IPC) is a mechanism provided by an operating system that allows different processes to communicate and exchange data with each other.

Since processes generally have separate virtual address spaces, they cannot directly access each other's memory. IPC provides controlled mechanisms for communication and synchronization.

### Why Is IPC Required?

- To exchange data between processes.
- To synchronize process execution.
- To share resources.
- To coordinate distributed or independent applications.
- To implement client-server communication.

### Common IPC Mechanisms

#### 1. Pipes

A pipe is a communication mechanism that allows data to flow between processes.

- Generally used for communication between related processes.
- Provides a byte stream.
- Commonly supports one-way communication.

Example in Linux:

```bash
ls | grep ".java"
```

Here:
- `ls` produces a list of files.
- The pipe (`|`) transfers the output to `grep`.
- `grep` filters files containing `.java`.

#### 2. Named Pipes (FIFO)

A named pipe is similar to a regular pipe but has a name in the file system.

- Allows communication between unrelated processes.
- Processes can access it using its file-system path.
- Commonly used for local process communication.

#### 3. Message Queues

Message queues allow processes to exchange structured messages through an operating-system-managed queue.

- Supports asynchronous communication.
- Sender and receiver do not need to execute simultaneously.
- Messages can be organized using priorities or message types.

Examples:
- POSIX Message Queues.
- System V Message Queues.
- RabbitMQ (application-level messaging system).

#### 4. Shared Memory

Shared memory allows multiple processes to access the same memory region.

- Provides fast communication.
- Avoids repeated copying of data between processes.
- Requires synchronization mechanisms to prevent race conditions.

Example:

Two processes access a shared memory region. One process writes data, and another process reads it.

#### 5. Sockets

Sockets provide communication between processes using defined communication endpoints.

They support:
- Communication between processes on the same machine.
- Communication between processes on different machines.
- TCP and UDP communication.

Example:

A Java Spring Boot application communicates with a MySQL database through network communication.

#### 6. Signals

Signals are notifications sent to a process to inform it that a particular event has occurred.

Examples:
- `SIGINT`: Interrupt signal.
- `SIGTERM`: Request process termination.
- `SIGKILL`: Forcefully terminate a process.

### IPC Mechanisms Comparison

| IPC Mechanism | Communication | Main Use |
|---|---|---|
| Pipes | Usually one-way | Related processes |
| Named Pipes | Usually one-way | Unrelated processes |
| Message Queues | Message-based | Asynchronous communication |
| Shared Memory | Shared data region | High-performance communication |
| Sockets | Network-based | Client-server communication |
| Signals | Event notification | Process notifications |

### IPC in Real-World Applications

Consider a microservices-based application:

1. The Order Service receives an order.
2. It sends an event to Kafka.
3. The Payment Service consumes the event.
4. The Inventory Service receives another event.
5. Services communicate without directly sharing application memory.

**Important:** Kafka is an application-level distributed messaging platform, not a traditional operating-system IPC primitive.

---

## 2. Mutex, Semaphore and Condition Variables

Mutexes, semaphores and condition variables are synchronization mechanisms used to coordinate multiple threads accessing shared resources.

They help prevent race conditions and maintain data consistency.

### 2.1 Mutex (Mutual Exclusion)

A mutex is a synchronization mechanism that allows only one thread at a time to access a protected critical section.

**Characteristics:**
- Provides mutual exclusion.
- Only one thread can hold the mutex at a time.
- Other threads must wait until the mutex becomes available.
- Commonly used to protect shared data.

Example:

```java
public class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

Here, the `synchronized` keyword provides mutual exclusion when multiple threads call the same object's synchronized method.

### 2.2 Semaphore

A semaphore is a synchronization mechanism that controls access to a resource using a counter.

It allows a specified number of threads to access a resource simultaneously.

**Types of Semaphores:**

1. **Binary Semaphore**
   - Has two logical states: available and unavailable.
   - Can be used to coordinate access to a resource.

2. **Counting Semaphore**
   - Maintains a counter representing the available resource permits.
   - Allows multiple threads to access a limited number of resources.

Example:

```java
import java.util.concurrent.Semaphore;

public class SemaphoreExample {

    private static final Semaphore semaphore =
            new Semaphore(3);

    public static void main(String[] args) {

        for (int i = 1; i <= 5; i++) {

            int taskId = i;

            new Thread(() -> {

                try {
                    semaphore.acquire();

                    System.out.println(
                        "Task " + taskId + " accessing resource"
                    );

                    Thread.sleep(2000);

                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();

                } finally {
                    semaphore.release();
                }

            }).start();
        }
    }
}
```

Here:
- The semaphore has three permits.
- A maximum of three threads can acquire permits simultaneously.
- Other threads wait until a permit becomes available.

### 2.3 Condition Variables

A condition variable allows threads to wait until a particular condition becomes true.

It is generally used together with a mutex.

**Characteristics:**
- Allows threads to wait for specific conditions.
- Avoids continuous polling.
- Supports notification between threads.
- The waiting thread releases the associated lock while waiting and reacquires it before continuing.

Example:

A producer-consumer application:

- The consumer waits when the queue is empty.
- The producer adds an item.
- The producer notifies the consumer.
- The consumer wakes up and processes the item.

Java provides similar functionality through:
- `wait()`
- `notify()`
- `notifyAll()`

Example:

```java
public class SharedResource {

    private boolean available = false;

    public synchronized void consume()
            throws InterruptedException {

        while (!available) {
            wait();
        }

        System.out.println("Consuming resource");

        available = false;
    }

    public synchronized void produce() {

        available = true;

        System.out.println("Producing resource");

        notifyAll();
    }
}
```

The `wait()` method releases the object's monitor lock while waiting. The thread reacquires the lock before returning from `wait()`.

### Mutex vs Semaphore vs Condition Variable

| Feature | Mutex | Semaphore | Condition Variable |
|---|---|---|---|
| Purpose | Mutual exclusion | Resource access control | Waiting for a condition |
| Ownership | Usually owned by locking thread | Generally no ownership | Used with a mutex |
| Counter | No resource counter | Maintains permits | No permit counter |
| Concurrent access | One thread at a time | Based on available permits | Coordinates waiting threads |
| Common use | Protect shared data | Limit concurrent access | Producer-consumer synchronization |

---

## 3. Deadlock, Livelock and Starvation

Deadlock, livelock and starvation are synchronization problems that can occur in concurrent systems.

### 3.1 Deadlock

Deadlock occurs when two or more processes or threads wait indefinitely for resources held by each other.

As a result, none of the involved threads can continue execution.

**Example:**

Consider two threads:

- Thread A holds Lock 1 and waits for Lock 2.
- Thread B holds Lock 2 and waits for Lock 1.

Neither thread can proceed.

### Four Necessary Conditions for Deadlock

Deadlock can occur when all four Coffman conditions are satisfied simultaneously.

1. **Mutual Exclusion**
   - At least one resource can be used by only one process at a time.

2. **Hold and Wait**
   - A process holds one resource while waiting for another.

3. **No Preemption**
   - Resources cannot be forcibly taken away from a process.

4. **Circular Wait**
   - A circular chain of processes exists where each process waits for a resource held by the next process.

### Deadlock Prevention

- Acquire locks in a consistent order.
- Avoid holding multiple locks unnecessarily.
- Use lock timeouts where appropriate.
- Minimize critical sections.
- Avoid unnecessary nested locking.

### Java Deadlock Example

```java
public class DeadlockExample {

    private static final Object lock1 = new Object();
    private static final Object lock2 = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            synchronized (lock1) {

                System.out.println("Thread 1 acquired lock1");

                synchronized (lock2) {
                    System.out.println("Thread 1 acquired lock2");
                }
            }
        });

        Thread t2 = new Thread(() -> {

            synchronized (lock2) {

                System.out.println("Thread 2 acquired lock2");

                synchronized (lock1) {
                    System.out.println("Thread 2 acquired lock1");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

If each thread acquires its first lock before the other thread acquires its second lock, both can wait indefinitely.

### 3.2 Livelock

Livelock occurs when two or more threads continuously change their states in response to each other but fail to make meaningful progress.

Unlike deadlock, the threads remain active but cannot complete their tasks.

**Example:**

Two people approach each other in a narrow corridor:

- Person A moves left.
- Person B also moves left.
- Both move right.
- Both repeatedly change direction.
- Neither can pass.

### 3.3 Starvation

Starvation occurs when a thread or process waits indefinitely because CPU time or required resources are repeatedly allocated to other threads.

**Example:**

- A high-priority thread continuously gets CPU access.
- A low-priority thread remains ready.
- The low-priority thread rarely or never gets CPU time.

### Deadlock vs Livelock vs Starvation

| Feature | Deadlock | Livelock | Starvation |
|---|---|---|---|
| Execution | Blocked | Active | May remain ready or waiting |
| Progress | No progress | No meaningful progress | Some other threads progress |
| CPU usage | Usually low for blocked threads | Can be high | Depends on the situation |
| Main reason | Circular resource dependency | Repeated reactions | Unfair resource allocation |
| Solution | Prevent circular dependencies | Introduce coordination or backoff | Fair scheduling and resource allocation |

---

## 4. Race Conditions

A race condition occurs when multiple threads or processes access shared data concurrently, and the final result depends on the timing or order of execution.

It can cause inconsistent or unexpected results.

### Example

Consider a shared variable:

```java
int count = 0;
```

Two threads execute:

```java
count++;
```

Although this looks like one operation, it generally involves three steps:

1. Read the current value.
2. Increment the value.
3. Write the updated value.

Suppose both threads read `count = 0`.

| Step | Thread 1 | Thread 2 | Count |
|---|---|---|---|
| 1 | Reads 0 | | 0 |
| 2 | | Reads 0 | 0 |
| 3 | Calculates 1 | | 0 |
| 4 | | Calculates 1 | 0 |
| 5 | Writes 1 | | 1 |
| 6 | | Writes 1 | 1 |

Expected result: 2.

Actual result: 1.

This is called a lost update problem.

### How to Prevent Race Conditions

1. Use synchronized methods or blocks.
2. Use mutex locks.
3. Use atomic variables.
4. Use thread-safe collections.
5. Use immutable objects where possible.
6. Reduce shared mutable state.

### Java Solution Using AtomicInteger

```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicExample {

    private static final AtomicInteger count =
            new AtomicInteger(0);

    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) {
                count.incrementAndGet();
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) {
                count.incrementAndGet();
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println(count.get());
    }
}
```

Expected output:

```text
2000
```

`AtomicInteger` provides atomic operations, preventing lost updates for its supported operations.

**Important:** Atomicity and visibility are related but different concurrency properties. Java's atomic classes also provide the necessary memory visibility guarantees for their operations.

---

## 5. Virtual Memory

Virtual memory is an operating system memory management technique that provides each process with its own virtual address space.

It allows applications to operate as if they have access to a large, continuous memory space, even when physical RAM is limited.

The operating system and Memory Management Unit (MMU) translate virtual addresses into physical memory addresses.

### Why Is Virtual Memory Required?

- Provides process isolation.
- Allows applications to use a large address space.
- Improves memory utilization.
- Supports memory protection.
- Allows processes to execute without requiring all their memory to be physically resident in RAM.

### How Virtual Memory Works

1. A process generates a virtual memory address.
2. The CPU's MMU translates the virtual address.
3. The Translation Lookaside Buffer (TLB) may provide a cached address translation.
4. If the translation is not cached, the hardware may perform a page-table lookup.
5. The corresponding physical memory location is accessed.
6. If the required page is not resident in RAM, a page fault may occur.

### Virtual Memory Components

#### 1. Virtual Address Space

The address space visible to a process.

Each process typically has its own virtual address space.

#### 2. Physical Memory

The actual RAM installed in the computer.

#### 3. Memory Management Unit (MMU)

Hardware responsible for translating virtual addresses into physical addresses and enforcing memory access permissions.

#### 4. Page Table

A data structure that maps virtual memory pages to physical memory frames.

#### 5. Translation Lookaside Buffer (TLB)

A small, fast hardware cache that stores recently used virtual-to-physical address translations.

#### 6. Page Fault

A page fault occurs when a process accesses a virtual memory page that cannot currently be accessed through its existing memory mapping.

It may occur because:
- The page is not currently resident in RAM.
- The access violates memory protection.
- The address is invalid.

If the page is valid but not resident, the operating system may load it into RAM.

### Demand Paging

Demand paging loads pages into physical memory only when they are needed.

**Example:**

An application has a large virtual address space, but initially accesses only a small portion of it.

The operating system loads the required pages rather than loading every page immediately.

### Virtual Memory vs Physical Memory

| Feature | Virtual Memory | Physical Memory |
|---|---|---|
| Meaning | Logical address space | Actual RAM |
| Managed by | OS and MMU | Hardware and OS |
| Address | Virtual address | Physical address |
| Process isolation | Provides isolation | Shared physical resource |
| Capacity | Depends on architecture and OS limits | Depends on installed RAM |
| Access | Requires address translation | Accessed after translation |

**Important:** Virtual memory is not simply the same thing as disk space or swap space. It is an address-space and memory-management abstraction. Swap space is one possible backing mechanism for some memory pages.

---

## 6. Paging and Segmentation

Paging and segmentation are memory management techniques used by operating systems.

### 6.1 Paging

Paging divides virtual memory into fixed-size blocks called pages and physical memory into fixed-size blocks called frames.

The page size and frame size are equal.

**Characteristics:**
- Uses fixed-size memory blocks.
- Maps virtual pages to physical frames.
- Eliminates external fragmentation in physical memory allocation.
- Can cause internal fragmentation.
- Uses page tables for address translation.

### How Paging Works

1. A process generates a virtual address.
2. The virtual address is divided into a page number and page offset.
3. The page table maps the virtual page number to a physical frame number.
4. The physical address is generated using the frame number and offset.
5. The CPU accesses the physical memory.

### Paging Example

Assume:

- Page size = 4 KB.
- Virtual address = 10,000.
- Page number = 2.
- Offset = 1,808.

If virtual page 2 maps to physical frame 5:

Physical address:

```text
Physical Address = (Frame Number × Page Size) + Offset

                 = (5 × 4096) + 1808

                 = 22288
```

### 6.2 Segmentation

Segmentation divides a process's memory into variable-sized logical sections called segments.

Examples:
- Code segment.
- Data segment.
- Stack segment.
- Heap segment.

**Characteristics:**
- Uses variable-sized memory blocks.
- Represents logical program sections.
- Supports segment-level protection and sharing.
- Can cause external fragmentation.
- Requires a segment table for address translation.

### How Segmentation Works

1. A process generates a logical address.
2. The address contains a segment number and offset.
3. The segment table provides the segment's base address and limit.
4. The operating system or hardware checks whether the offset is within the segment limit.
5. The physical address is calculated.

Formula:

```text
Physical Address = Segment Base Address + Offset
```

### Paging vs Segmentation

| Feature | Paging | Segmentation |
|---|---|---|
| Memory division | Fixed-size pages | Variable-size segments |
| Main purpose | Efficient memory allocation | Logical memory organization |
| Fragmentation | Internal fragmentation | External fragmentation |
| Address | Page number + offset | Segment number + offset |
| Mapping structure | Page table | Segment table |
| Programmer visibility | Usually transparent | Represents logical program sections |
| Allocation | Fixed-size frames | Variable-size memory regions |

**Important:** Modern general-purpose operating systems primarily use paging-based virtual memory. Some architectures also support segmentation, but it is not generally used as the primary memory allocation mechanism.

---

## 7. Memory Fragmentation

Memory fragmentation occurs when memory is allocated and released in a way that makes available memory less efficiently usable.

There are two main types of memory fragmentation.

### 7.1 Internal Fragmentation

Internal fragmentation occurs when allocated memory is larger than the actual memory requested.

The unused space inside an allocated memory block is wasted.

**Example:**

Assume:
- Memory block size = 8 KB.
- Application requests = 6 KB.

Unused memory:

```text
8 KB - 6 KB = 2 KB
```

The 2 KB remaining inside the allocated block is internal fragmentation.

### 7.2 External Fragmentation

External fragmentation occurs when free memory is divided into small, non-contiguous blocks.

The total free memory may be sufficient, but a large contiguous memory allocation cannot be satisfied.

**Example:**

Available memory:

```text
Free Block 1 = 10 KB
Free Block 2 = 15 KB
Free Block 3 = 20 KB

Total Free Memory = 45 KB
```

An application requests 30 KB of contiguous memory.

The allocation may fail because no individual free block is large enough.

### Techniques to Reduce Fragmentation

**To reduce internal fragmentation:**
- Use appropriate allocation block sizes.
- Choose suitable page sizes.
- Use memory pools where appropriate.

**To reduce external fragmentation:**
- Use paging.
- Use memory compaction where supported.
- Use suitable memory allocation algorithms.
- Use buddy allocation or other allocation strategies where appropriate.

### Internal vs External Fragmentation

| Feature | Internal Fragmentation | External Fragmentation |
|---|---|---|
| Meaning | Wasted space inside allocated blocks | Free space scattered between allocated blocks |
| Cause | Allocation block larger than requested | Non-contiguous free memory |
| Wasted space | Inside allocated memory | Between allocated memory regions |
| Common occurrence | Fixed-size allocation | Variable-size allocation |
| Solution | Optimize allocation size | Compaction or paging |

**Important:** Paging eliminates external fragmentation in physical frame allocation because pages can be placed in any available frame. However, internal fragmentation can still occur, particularly in the final partially used page.

---

## 8. File Descriptors and System Calls

### 8.1 File Descriptors

A file descriptor is a non-negative integer used by an operating system to identify an open file or another I/O resource within a process.

In Unix-like operating systems, file descriptors are used for files, sockets, pipes and other resources.

**Standard File Descriptors**

| File Descriptor | Name | Purpose |
|---|---|---|
| 0 | Standard Input (stdin) | Reads input |
| 1 | Standard Output (stdout) | Writes normal output |
| 2 | Standard Error (stderr) | Writes error messages |

### Example

```bash
cat file.txt
```

When a process reads `file.txt`, the operating system provides a file descriptor representing the opened file.

The application uses that descriptor to perform operations such as reading and closing the file.

### Common File Descriptor Operations

| System Call | Purpose |
|---|---|
| `open()` | Opens a file |
| `read()` | Reads data |
| `write()` | Writes data |
| `close()` | Closes a file descriptor |
| `dup()` | Duplicates a file descriptor |
| `lseek()` | Changes the file offset |

### File Descriptor vs File Pointer

| Feature | File Descriptor | File Pointer |
|---|---|---|
| Type | Integer | C library `FILE *` pointer |
| Level | OS interface | Standard C library interface |
| Buffering | Typically unbuffered at this interface | Usually buffered by the C library |
| Example | `open()` | `fopen()` |
| Operations | `read()`, `write()` | `fread()`, `fwrite()` |

### 8.2 System Calls

A system call is a mechanism through which a user-space application requests a service from the operating system kernel.

Applications cannot directly execute privileged kernel operations. They use system calls to request access to protected resources.

### Why Are System Calls Required?

- File access.
- Process creation and termination.
- Memory management.
- Network communication.
- Device access.
- Inter-process communication.

### Categories of System Calls

#### 1. Process Control

Used to create, execute and terminate processes.

Examples:
- `fork()`
- `exec()`
- `wait()`
- `exit()`

#### 2. File Management

Used to perform file operations.

Examples:
- `open()`
- `read()`
- `write()`
- `close()`

#### 3. Memory Management

Used to manage process memory.

Examples:
- `mmap()`
- `munmap()`
- `brk()`

#### 4. Device Management

Used to interact with devices.

Example:
- `ioctl()`

#### 5. Communication

Used for communication between processes and network endpoints.

Examples:
- `pipe()`
- `socket()`
- `send()`
- `recv()`

#### 6. Information Maintenance

Used to retrieve or update system and process information.

Examples:
- `getpid()`
- `uname()`
- `gettimeofday()`

### How a System Call Works

1. An application requests an operating system service.
2. The system call interface receives the request.
3. The CPU transitions from user mode to kernel mode through the appropriate system call mechanism.
4. The kernel validates the request and performs the operation.
5. The kernel returns the result to the application.
6. Execution continues in user mode.

### System Call Example in Linux

```c
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>

int main() {

    int fd = open("example.txt", O_RDONLY);

    if (fd < 0) {
        perror("File open failed");
        return 1;
    }

    char buffer[100];

    ssize_t bytesRead = read(fd, buffer, sizeof(buffer));

    if (bytesRead > 0) {
        write(STDOUT_FILENO, buffer, bytesRead);
    }

    close(fd);

    return 0;
}
```

Explanation:

- `open()` requests the kernel to open a file.
- `read()` requests data from the file.
- `write()` sends data to standard output.
- `close()` releases the file descriptor.

### System Call vs Library Call

| Feature | System Call | Library Call |
|---|---|---|
| Meaning | Requests a kernel service | Calls a function provided by a library |
| Execution | Enters kernel through system call interface | Usually executes in user space |
| Purpose | Access OS functionality | Provides reusable programming functionality |
| Examples | `read()`, `write()`, `fork()` | `printf()`, `strlen()`, `malloc()` |
| Kernel transition | Requires a system call when invoking the kernel | Does not necessarily require a kernel transition |

**Important:** A library function may internally invoke one or more system calls. For example, `printf()` normally uses buffered I/O and may eventually invoke `write()` to send output to a file descriptor.

---

## Key Takeaways

- **IPC:** Allows processes to communicate and exchange data.
- **Mutex:** Provides mutual exclusion for shared resources.
- **Semaphore:** Controls concurrent access using permits.
- **Condition Variable:** Allows threads to wait until a condition becomes true.
- **Deadlock:** Threads wait indefinitely for resources held by each other.
- **Livelock:** Threads remain active but fail to make meaningful progress.
- **Starvation:** A thread waits indefinitely because resources are repeatedly allocated to others.
- **Race Condition:** Execution timing affects the correctness of shared data.
- **Virtual Memory:** Provides isolated virtual address spaces for processes.
- **Paging:** Divides memory into fixed-size pages and frames.
- **Segmentation:** Divides memory into variable-sized logical sections.
- **Memory Fragmentation:** Reduces efficient utilization of available memory.
- **File Descriptor:** An integer identifying an open I/O resource.
- **System Call:** An interface through which applications request kernel services.

## Important Interview Questions

1. What is Inter-Process Communication (IPC)?
2. What is the difference between shared memory and message queues?
3. Why is shared memory generally faster than message-based IPC?
4. What is the difference between a mutex and a semaphore?
5. What is the difference between binary and counting semaphores?
6. What is a condition variable?
7. What are the four necessary conditions for deadlock?
8. What is the difference between deadlock, livelock and starvation?
9. What is a race condition? How can you prevent it in Java?
10. What is virtual memory, and why is it required?
11. What is the role of the MMU?
12. What is a page fault?
13. What is the purpose of the TLB?
14. What is the difference between paging and segmentation?
15. What is the difference between internal and external fragmentation?
16. How does paging reduce external fragmentation?
17. What is a file descriptor?
18. What are stdin, stdout and stderr?
19. What happens internally when an application opens a file?
20. What is the difference between a system call and a library call?
21. What happens when a Java application performs file I/O?
22. How does the operating system transition between user mode and kernel mode?
# 1.3 Networking Fundamentals

## 1. OSI and TCP/IP Models

Network models define how data is transmitted between devices over a network.

Two important networking models are:

1. OSI (Open Systems Interconnection) Model.
2. TCP/IP (Transmission Control Protocol / Internet Protocol) Model.

### 1.1 OSI Model

The OSI model is a conceptual networking model that divides network communication into seven layers.

Each layer performs a specific responsibility and communicates with the layers above and below it.

### Seven Layers of the OSI Model

| Layer | Name | Responsibility | Examples |
|---|---|---|---|
| 7 | Application | Provides network services to applications | HTTP, FTP, DNS, SMTP |
| 6 | Presentation | Data formatting, encryption and compression | TLS, JPEG, ASCII |
| 5 | Session | Establishes and manages communication sessions | Session management |
| 4 | Transport | End-to-end communication and reliability | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, ICMP |
| 2 | Data Link | Frame delivery and MAC addressing | Ethernet, Wi-Fi |
| 1 | Physical | Transmission of raw bits | Cables, radio signals, hubs |

### Explanation of Each Layer

**Layer 1: Physical Layer**

Responsible for transmitting raw bits through physical communication media.

Responsibilities:
- Transmits binary data (0s and 1s).
- Defines electrical and optical signals.
- Defines cables, connectors and transmission frequencies.
- Handles physical data transmission.

Examples:
- Ethernet cables.
- Fiber optic cables.
- Radio signals.

**Layer 2: Data Link Layer**

Responsible for transferring data between devices on the same local network.

Responsibilities:
- Uses MAC addresses.
- Performs framing.
- Detects transmission errors.
- Controls access to the communication medium.

Examples:
- Ethernet.
- Wi-Fi (IEEE 802.11).
- Switches.

**Layer 3: Network Layer**

Responsible for logical addressing and routing packets between different networks.

Responsibilities:
- Uses IP addresses.
- Determines packet routes.
- Forwards packets between networks.
- Handles packet fragmentation where applicable.

Examples:
- IPv4.
- IPv6.
- ICMP.
- Routers.

**Layer 4: Transport Layer**

Responsible for end-to-end communication between applications running on different devices.

Responsibilities:
- Segments application data.
- Provides port-based communication.
- Supports reliable or connectionless delivery.
- Handles flow control and error recovery where supported.

Examples:
- TCP.
- UDP.

**Layer 5: Session Layer**

Responsible for establishing, managing and terminating communication sessions.

Responsibilities:
- Session establishment.
- Session maintenance.
- Session termination.
- Communication synchronization.

**Layer 6: Presentation Layer**

Responsible for data representation and transformation.

Responsibilities:
- Data encoding and decoding.
- Encryption and decryption.
- Data compression and decompression.
- Format conversion.

Examples:
- UTF-8.
- JPEG.
- Data serialization formats.

**Layer 7: Application Layer**

Provides network communication services to user applications.

Responsibilities:
- Web communication.
- File transfer.
- Email communication.
- Domain name resolution.

Examples:
- HTTP/HTTPS.
- FTP.
- DNS.
- SMTP.

### 1.2 TCP/IP Model

The TCP/IP model is a practical networking architecture used for communication across the internet.

It generally consists of four layers.

| Layer | Responsibility | Examples |
|---|---|---|
| Application | Application-level network communication | HTTP, HTTPS, DNS, SMTP |
| Transport | End-to-end data delivery | TCP, UDP |
| Internet | Logical addressing and routing | IPv4, IPv6, ICMP |
| Network Access | Local network communication and physical transmission | Ethernet, Wi-Fi |

### OSI vs TCP/IP Model

| Feature | OSI Model | TCP/IP Model |
|---|---|---|
| Number of layers | 7 | 4 |
| Type | Reference model | Protocol architecture |
| Developed by | ISO | DARPA |
| Application layers | Application, Presentation, Session | Application |
| Transport layer | Transport | Transport |
| Network layer | Network | Internet |
| Lower layers | Data Link, Physical | Network Access |
| Usage | Learning and troubleshooting | Practical internet communication |

### OSI and TCP/IP Layer Mapping

| OSI Layer | TCP/IP Layer |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

### Data Encapsulation

When data travels from one device to another, each network layer adds its own header information.

```text
Application Layer
       |
       v
     Data
       |
       v
Transport Layer
       |
       v
   Segment (TCP) / Datagram (UDP)
       |
       v
Internet Layer
       |
       v
      Packet
       |
       v
Network Access Layer
       |
       v
      Frame
       |
       v
Physical Layer
       |
       v
       Bits
```

At the receiving device, the reverse process is called decapsulation.

**Example:**

When a user opens a website:
1. HTTP generates an application request.
2. TCP or QUIC handles transport.
3. IP handles logical addressing and routing.
4. Ethernet or Wi-Fi handles local network transmission.
5. The receiver processes the data through the corresponding layers.

---

## 2. MAC Address vs IP Address

MAC and IP addresses are used to identify devices and enable network communication.

However, they operate at different networking layers.

### MAC Address

A MAC (Media Access Control) address is a link-layer address associated with a network interface.

Characteristics:
- Generally 48 bits in Ethernet.
- Represented in hexadecimal format.
- Used for communication within a local network segment.
- Assigned to a network interface, though it can be changed or randomized in software.

Example:

```text
00:1A:2B:3C:4D:5E
```

### IP Address

An IP (Internet Protocol) address is a logical address used to identify a network interface within an IP network.

Characteristics:
- Supports IPv4 and IPv6.
- Used for routing packets between networks.
- Can change depending on network configuration.
- Assigned manually or dynamically through DHCP or other configuration mechanisms.

Example IPv4:

```text
192.168.1.10
```

### MAC Address vs IP Address

| Feature | MAC Address | IP Address |
|---|---|---|
| Layer | Data Link | Network |
| Purpose | Local link delivery | Logical addressing and routing |
| Format | Hexadecimal | IPv4 or IPv6 |
| Length | Typically 48 bits for Ethernet | 32 bits IPv4, 128 bits IPv6 |
| Assignment | Network interface | Network configuration |
| Scope | Local network link | Across interconnected networks |
| Example | 00:1A:2B:3C:4D:5E | 192.168.1.10 |

### How MAC and IP Work Together

Consider a computer sending data to a server on another network.

1. The computer identifies the destination IP address.
2. It determines that the destination is outside its local subnet.
3. It uses ARP in IPv4 networks to discover the MAC address of its default gateway.
4. It creates an Ethernet frame using the gateway's MAC address as the destination MAC.
5. The router receives the frame and forwards the IP packet toward the destination.
6. At each network link, the frame's link-layer addresses can change while the IP packet is forwarded.

**Important:** MAC addresses are used for local link delivery, while IP addresses enable communication across networks.

---

## 3. IPv4 vs IPv6

IP (Internet Protocol) is responsible for logical addressing and routing packets between networks.

There are two major versions:

1. IPv4.
2. IPv6.

### 3.1 IPv4

IPv4 is the fourth version of the Internet Protocol.

Characteristics:
- Uses 32-bit addresses.
- Supports approximately 4.3 billion unique address combinations.
- Represented using four decimal numbers separated by dots.
- Supports broadcast communication.
- Commonly uses NAT to conserve public IPv4 addresses.

Example:

```text
192.168.1.10
```

IPv4 address example in binary:

```text
11000000.10101000.00000001.00001010
```

### 3.2 IPv6

IPv6 is the newer version of the Internet Protocol designed to address IPv4 address exhaustion and provide other improvements.

Characteristics:
- Uses 128-bit addresses.
- Provides an extremely large address space.
- Represented using hexadecimal groups separated by colons.
- Supports multicast and anycast.
- Does not use broadcast.
- Supports stateless address autoconfiguration (SLAAC).
- Simplifies certain aspects of packet header processing.

Example:

```text
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

An abbreviated form can be:

```text
2001:db8:85a3::8a2e:370:7334
```

### IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Address format | Decimal | Hexadecimal |
| Address separator | Dot (.) | Colon (:) |
| Address space | Approximately 4.3 billion | Approximately 3.4 × 10³⁸ |
| Header size | Variable, 20–60 bytes | Fixed 40 bytes |
| Broadcast | Supported | Not supported |
| Multicast | Supported | Supported |
| NAT | Commonly used | Generally not required for address conservation |
| Configuration | Manual or DHCP | Manual, DHCPv6 or SLAAC |
| Security | IPsec support | IPsec support |

### Why Was IPv6 Introduced?

- IPv4 public address exhaustion.
- Increasing number of internet-connected devices.
- Larger address space.
- Improved support for network autoconfiguration.
- Better scalability for modern networks.

### IPv4 Address Structure

An IPv4 address contains four octets.

Example:

```text
192.168.1.10
```

Each octet contains 8 bits.

Total:

```text
4 × 8 = 32 bits
```

### IPv6 Address Structure

An IPv6 address contains eight groups of hexadecimal values.

Example:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

Each group represents 16 bits.

Total:

```text
8 × 16 = 128 bits
```

---

## 4. Public IP vs Private IP

An IP address can be categorized as public or private based on its addressing scope.

### Public IP Address

A public IP address is globally routable on the public internet.

Characteristics:
- Assigned through an ISP or other authorized address allocation.
- Used for internet communication.
- Must be globally unique within its routing scope.
- Can identify an internet-facing network endpoint.

Example:

```text
8.8.8.8
```

### Private IP Address

A private IP address is used inside private networks such as home, office and enterprise networks.

Private IPv4 addresses are not directly routed across the public internet.

### Private IPv4 Address Ranges

| Class | Private IP Range |
|---|---|
| Class A | 10.0.0.0 – 10.255.255.255 |
| Class B | 172.16.0.0 – 172.31.255.255 |
| Class C | 192.168.0.0 – 192.168.255.255 |

These ranges are defined by RFC 1918.

Examples:

```text
10.0.0.5
172.16.1.10
192.168.1.100
```

### Public IP vs Private IP

| Feature | Public IP | Private IP |
|---|---|---|
| Scope | Public internet | Internal network |
| Global routing | Routable | Not publicly routed |
| Assignment | ISP or authorized allocation | Router, DHCP server or administrator |
| Uniqueness | Globally unique in public routing | Can be reused across private networks |
| NAT | Often involved for IPv4 private networks | Commonly translated for internet access |
| Example | 8.8.8.8 | 192.168.1.10 |

### Real-World Example

Consider a home network:

```text
             Internet
                 |
                 |
           Public IP
           49.x.x.x
                 |
              Router
                 |
       -------------------
       |        |        |
      PC      Mobile    Laptop
       |        |        |
   192.168.1.2  .3       .4
```

All devices use private IP addresses internally.

The router commonly uses NAT to allow them to share the public IPv4 address for internet communication.

---

## 5. TCP vs UDP

TCP and UDP are transport-layer protocols used for communication between applications over IP networks.

### 5.1 TCP (Transmission Control Protocol)

TCP is a connection-oriented transport protocol that provides reliable, ordered byte-stream delivery.

Characteristics:
- Connection-oriented.
- Reliable data transmission.
- Provides acknowledgments.
- Retransmits lost data.
- Maintains packet ordering at the byte-stream level.
- Provides flow control.
- Provides congestion control.

Examples:
- HTTPS over TCP.
- SSH.
- FTP.
- SMTP.

### 5.2 UDP (User Datagram Protocol)

UDP is a connectionless transport protocol that sends independent datagrams without guaranteeing delivery or ordering.

Characteristics:
- Connectionless.
- No built-in delivery acknowledgment.
- No built-in retransmission.
- No built-in ordering guarantee.
- Low protocol overhead.
- Supports multicast and broadcast at the IP/network level where applicable.

Examples:
- DNS queries commonly use UDP.
- Online gaming.
- Live audio and video.
- VoIP.
- QUIC transport uses UDP.

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery | No delivery guarantee |
| Ordering | Ordered byte stream | No ordering guarantee |
| Acknowledgment | Supported | Not built in |
| Retransmission | Supported | Not built in |
| Flow control | Supported | Not built in |
| Congestion control | Supported | Not built in |
| Header size | Minimum 20 bytes | 8 bytes |
| Speed/overhead | More protocol overhead | Lower protocol overhead |
| Communication | Byte stream | Datagrams |
| Examples | HTTPS over TCP, SSH | DNS, VoIP, gaming |

### When to Use TCP?

Use TCP when reliable and ordered delivery is important.

Examples:
- Banking transactions.
- File downloads.
- Database connections.
- Traditional HTTPS communication.

### When to Use UDP?

Use UDP when low latency and application-specific control over delivery are important.

Examples:
- Online multiplayer gaming.
- Video conferencing.
- Live streaming.
- Real-time voice communication.

<LearningViz type_id="TCP_VS_UDP" />

### Important Interview Point

UDP is not automatically faster in every situation. Its lower protocol overhead can reduce latency, but actual performance depends on network conditions and application behavior.

Applications can also implement reliability on top of UDP. QUIC is an example.

---

## 6. TCP Three-Way Handshake

The TCP three-way handshake is the process used to establish a TCP connection between a client and a server.

It synchronizes initial sequence numbers and establishes the connection before application data is exchanged.

### Three Steps of TCP Handshake

**Step 1: SYN**

The client sends a SYN packet to the server.

- Requests a TCP connection.
- Provides the client's initial sequence number.

**Step 2: SYN-ACK**

The server responds with a SYN-ACK packet.

- Acknowledges the client's SYN.
- Provides the server's initial sequence number.

**Step 3: ACK**

The client sends an ACK packet.

- Acknowledges the server's SYN.
- Completes the connection establishment.

### TCP Three-Way Handshake Diagram

```text
       CLIENT                         SERVER
          |                              |
          |                              |
          | -------- SYN --------------> |
          |                              |
          | <------ SYN + ACK ---------- |
          |                              |
          | -------- ACK --------------> |
          |                              |
          |                              |
          |     CONNECTION ESTABLISHED   |
          |                              |
```

### Example

Assume:

- Client initial sequence number = 100.
- Server initial sequence number = 500.

| Step | Sender | Packet | Sequence Number | Acknowledgment |
|---|---|---|---|---|
| 1 | Client | SYN | 100 | - |
| 2 | Server | SYN-ACK | 500 | 101 |
| 3 | Client | ACK | 101 | 501 |

### Why Is the Three-Way Handshake Required?

- Establishes a TCP connection.
- Synchronizes sequence numbers.
- Confirms both endpoints are reachable and ready.
- Negotiates TCP connection parameters such as supported options.

**Important:** TCP's three-way handshake establishes a transport connection. It does not perform application-level authentication.

---

## 7. TCP Connection Termination

TCP connection termination is the process of closing an established TCP connection.

TCP normally uses a four-step FIN/ACK exchange to close a connection gracefully.

### Four Steps of TCP Termination

**Step 1: FIN**

The client sends a FIN packet to indicate that it has finished sending data.

**Step 2: ACK**

The server acknowledges the client's FIN.

The connection becomes half-closed: the client has finished sending, but the server can still send remaining data.

**Step 3: FIN**

The server sends its own FIN when it has finished sending data.

**Step 4: ACK**

The client acknowledges the server's FIN.

The connection is then closed from the perspective of both endpoints.

### TCP Four-Way Termination Diagram

```text
       CLIENT                         SERVER
          |                              |
          |                              |
          | -------- FIN --------------> |
          |                              |
          | <------- ACK --------------- |
          |                              |
          | <------- FIN --------------- |
          |                              |
          | -------- ACK --------------> |
          |                              |
          |       CONNECTION CLOSED     |
```

### Important TCP Connection States

| State | Description |
|---|---|
| ESTABLISHED | Connection is active |
| FIN_WAIT_1 | FIN sent; waiting for acknowledgment |
| FIN_WAIT_2 | FIN acknowledged; waiting for peer's FIN |
| CLOSE_WAIT | FIN received; local application has not closed yet |
| LAST_ACK | Local FIN sent after receiving peer's FIN |
| TIME_WAIT | Waiting to ensure delayed packets do not interfere with future connections |
| CLOSED | Connection is closed |

### What Is TIME_WAIT?

TIME_WAIT is a TCP state generally entered by the endpoint that performs the active close.

It helps:
- Ensure the final ACK can be retransmitted if necessary.
- Allow delayed packets from the previous connection to expire.
- Prevent old packets from interfering with a new connection using the same connection identifiers.

On many TCP implementations, TIME_WAIT lasts approximately twice the maximum segment lifetime (2MSL).

### Three-Way Handshake vs Four-Way Termination

| Feature | Three-Way Handshake | Four-Way Termination |
|---|---|---|
| Purpose | Establish connection | Close connection |
| Packets | Normally 3 | Normally 4 |
| Flags | SYN, SYN-ACK, ACK | FIN, ACK, FIN, ACK |
| Result | ESTABLISHED | CLOSED |

**Important:** TCP termination can sometimes use fewer visible packets when ACK and FIN are combined.

---

## 8. HTTP vs HTTPS

HTTP and HTTPS are application-layer protocols used for communication between clients and web servers.

### 8.1 HTTP (Hypertext Transfer Protocol)

HTTP is a request-response protocol used to transfer resources over a network.

Characteristics:
- Used for communication between clients and web servers.
- Supports methods such as GET, POST, PUT and DELETE.
- Uses status codes.
- Does not provide transport encryption by itself.

Default port:

```text
80
```

Example:

```text
http://example.com
```

### 8.2 HTTPS (Hypertext Transfer Protocol Secure)

HTTPS is HTTP communication protected by TLS (Transport Layer Security).

Characteristics:
- Encrypts data during transmission.
- Provides server authentication through certificates.
- Protects message integrity.
- Helps prevent interception and modification of communication.

Default port:

```text
443
```

Example:

```text
https://example.com
```

### HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Full form | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Security | No built-in encryption | Uses TLS encryption |
| Encryption | Not provided by HTTP | Provided by TLS |
| Authentication | No TLS certificate authentication | Supports server certificate authentication |
| Data integrity | No TLS integrity protection | TLS provides integrity protection |
| Default port | 80 | 443 |
| Usage | Non-secure web communication | Secure web communication |

### How HTTPS Works

1. The client connects to the server.
2. The TLS handshake begins.
3. The server presents its digital certificate.
4. The client validates the certificate.
5. Both parties establish shared session keys through the TLS handshake.
6. HTTP requests and responses are exchanged through the encrypted TLS connection.

### HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Submit data or create a resource |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers without the response body |
| OPTIONS | Discover supported communication options |

### Common HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC over UDP |
| Data format | Text-based messages | Binary framing | Binary framing |
| Multiplexing | Limited | Supported | Supported |
| Header compression | No standard header compression | HPACK | QPACK |
| TLS | Optional | Commonly used | Required |
| Main improvement | Persistent connections | Multiplexing and efficiency | Reduced transport-level head-of-line blocking |

---

## 9. DNS Resolution

DNS (Domain Name System) is a distributed naming system that translates human-readable domain names into IP addresses.

For example:

```text
www.google.com
```

May resolve to an IPv4 or IPv6 address.

### Why Is DNS Required?

Computers communicate using IP addresses, but humans prefer memorable domain names.

DNS allows users to access websites without remembering their IP addresses.

### DNS Resolution Process

Assume a user opens:

```text
www.example.com
```

The following steps generally occur:

**Step 1: Browser Cache**

The browser checks whether the domain's IP address is already cached.

**Step 2: Operating System Cache**

If not found, the operating system checks its DNS cache.

**Step 3: Recursive DNS Resolver**

The request is sent to a recursive DNS resolver, commonly provided by an ISP or public DNS provider.

**Step 4: Root DNS Server**

If the resolver does not have the answer cached, it queries a root DNS server.

The root server directs it to the appropriate Top-Level Domain (TLD) servers.

**Step 5: TLD DNS Server**

The TLD server provides information about the authoritative name servers for the domain.

**Step 6: Authoritative DNS Server**

The authoritative DNS server provides the requested DNS record.

**Step 7: IP Address Returned**

The resolver returns the result to the client and caches it according to its TTL.

### DNS Resolution Diagram

```text
        User / Browser
               |
               v
          DNS Cache
               |
               v
      Recursive DNS Resolver
               |
               v
         Root DNS Server
               |
               v
          TLD Server
               |
               v
      Authoritative DNS
               |
               v
          IP Address
               |
               v
        Browser Connects
          to the Server
```

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps domain to IPv4 address |
| AAAA | Maps domain to IPv6 address |
| CNAME | Creates an alias for another domain name |
| MX | Identifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information, often used for verification and email security |
| PTR | Used for reverse DNS lookup |
| SOA | Contains authoritative zone information |

### Common DNS Ports

| Protocol | Port |
|---|---|
| DNS over UDP | 53 |
| DNS over TCP | 53 |
| DNS over TLS (DoT) | 853 |
| DNS over HTTPS (DoH) | 443 |

**Important:** DNS commonly uses UDP port 53 for regular queries, but TCP port 53 is also used, including for some large responses and zone transfers.

---

## 10. DHCP

DHCP (Dynamic Host Configuration Protocol) is a network protocol that automatically assigns IP configuration to devices.

It allows devices to join a network without requiring manual IP configuration.

### Why Is DHCP Required?

- Automatically assigns IP addresses.
- Reduces manual network configuration.
- Prevents many IP address conflicts.
- Provides subnet masks and default gateways.
- Provides DNS server information.
- Supports IP address lease management.

### DHCP DORA Process

DHCP commonly uses a four-step process known as DORA.

DORA stands for:

1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

### Step 1: DHCP Discover

The client broadcasts a DHCP Discover message to locate available DHCP servers.

### Step 2: DHCP Offer

The DHCP server responds with an available IP address and configuration information.

### Step 3: DHCP Request

The client requests the offered IP address.

### Step 4: DHCP Acknowledge

The DHCP server confirms the allocation and provides the lease information.

### DHCP DORA Diagram

```text
       CLIENT                         DHCP SERVER
          |                                |
          |                                |
          | ------ DISCOVER ------------> |
          |                                |
          | <------ OFFER --------------- |
          |                                |
          | ------ REQUEST --------------> |
          |                                |
          | <------ ACK ----------------- |
          |                                |
          |                                |
          |      IP CONFIGURATION         |
          |          ASSIGNED              |
```

### Information Provided by DHCP

- IP address.
- Subnet mask.
- Default gateway.
- DNS server addresses.
- Lease duration.
- Other network configuration options.

### DHCP Ports

| Component | Port |
|---|---|
| DHCP Server | UDP 67 |
| DHCP Client | UDP 68 |

### DHCP vs Static IP

| Feature | DHCP | Static IP |
|---|---|---|
| Configuration | Automatic | Manual or administratively configured |
| IP assignment | Dynamic lease | Fixed configuration |
| Management | Centralized | Requires individual configuration |
| IP changes | Can change after lease events | Normally remains fixed |
| Use case | Laptops, phones, office devices | Servers, network infrastructure |

**Important:** DHCP reservations can be used to provide a device with the same IP address consistently based on its network identity.

---

## 11. NAT (Network Address Translation)

NAT is a networking technique that translates IP addresses between different network addressing domains.

It is commonly used by routers to allow multiple devices with private IPv4 addresses to access the internet through one public IPv4 address.

### Why Is NAT Required?

- Conserves public IPv4 addresses.
- Allows multiple private network devices to share public connectivity.
- Separates internal addressing from external addressing.
- Supports network address translation between different addressing schemes.

### How NAT Works

Consider a home network:

```text
        PRIVATE NETWORK
     ---------------------
     |                   |
   Laptop              Mobile
 192.168.1.2         192.168.1.3
     |                   |
     ---------------------
             |
             |
          Router
        NAT Enabled
             |
             |
       Public IP Address
         49.x.x.x
             |
             |
          Internet
```

When a laptop sends a request to an internet server:

1. The laptop sends a packet using its private IP address.
2. The router receives the packet.
3. The router translates the source private IP address into its public IP address.
4. It may also translate the source port number.
5. The router records the translation in its NAT table.
6. The server responds to the public IP and translated port.
7. The router checks the NAT table and forwards the response to the correct internal device.

### Types of NAT

#### 1. Static NAT

Static NAT maintains a fixed one-to-one mapping between a private IP address and a public IP address.

Example:

```text
192.168.1.10 <----> 49.x.x.10
```

Commonly used when an internal server needs a consistent public mapping.

#### 2. Dynamic NAT

Dynamic NAT maps private IP addresses to public IP addresses from a configured public address pool.

The mapping is assigned dynamically when required.

#### 3. PAT (Port Address Translation)

PAT allows multiple private devices to share a single public IPv4 address by translating port numbers.

It is also commonly called NAT Overload.

Example:

| Internal Device | Private IP:Port | Translated Public IP:Port |
|---|---|---|
| Laptop | 192.168.1.2:5000 | 49.x.x.x:40001 |
| Mobile | 192.168.1.3:5000 | 49.x.x.x:40002 |
| Desktop | 192.168.1.4:5000 | 49.x.x.x:40003 |

The router uses the translated port numbers to identify which internal device should receive each response.

### NAT Types Comparison

| Feature | Static NAT | Dynamic NAT | PAT |
|---|---|---|---|
| Mapping | Fixed | Dynamic | Dynamic |
| Address mapping | One-to-one | Pool-based | Many-to-one or many-to-few |
| Port translation | Not normally required | Not normally required | Used |
| Public IP requirement | One per mapping | Pool of public IPs | Can share one public IP |
| Common use | Public-facing server mapping | Enterprise networks | Home and office internet access |

### NAT vs PAT

NAT is the general technique of translating network addresses.

PAT is a form of NAT that uses transport-layer port numbers to distinguish multiple connections sharing public IP addresses.

**Important:** NAT is not the same as a firewall. NAT alone does not provide complete network security.

---

## Key Takeaways

- **OSI Model:** Seven-layer conceptual model for understanding network communication.
- **TCP/IP Model:** Four-layer architecture used for internet communication.
- **MAC Address:** Link-layer address used for local network delivery.
- **IP Address:** Logical address used for network identification and routing.
- **IPv4:** Uses 32-bit addressing.
- **IPv6:** Uses 128-bit addressing.
- **Public IP:** Globally routable IP address.
- **Private IP:** Used within private networks.
- **TCP:** Connection-oriented and reliable transport protocol.
- **UDP:** Connectionless transport protocol with low overhead.
- **Three-Way Handshake:** SYN, SYN-ACK and ACK.
- **TCP Termination:** Normally uses FIN, ACK, FIN and ACK.
- **HTTP:** Application protocol without built-in transport encryption.
- **HTTPS:** HTTP protected using TLS.
- **DNS:** Resolves domain names into IP addresses.
- **DHCP:** Automatically assigns IP configuration.
- **NAT:** Translates network addresses between addressing domains.
- **PAT:** Allows multiple devices to share a public IP using port translation.

## Important Interview Questions

1. Explain all seven layers of the OSI model.
2. What is the difference between OSI and TCP/IP models?
3. What happens when you enter a URL into a browser?
4. What is the difference between a MAC address and an IP address?
5. What is ARP, and why is it required?
6. What is the difference between IPv4 and IPv6?
7. What is the difference between public and private IP addresses?
8. What are the private IPv4 address ranges?
9. What is the difference between TCP and UDP?
10. Why is TCP called a connection-oriented protocol?
11. Explain the TCP three-way handshake.
12. Why does TCP use sequence and acknowledgment numbers?
13. Explain TCP four-way connection termination.
14. What is the TIME_WAIT state?
15. What is the difference between HTTP and HTTPS?
16. How does the TLS handshake work?
17. Explain DNS resolution step by step.
18. What is the difference between recursive and authoritative DNS servers?
19. What are A, AAAA, CNAME and MX records?
20. What is DNS caching and TTL?
21. Explain the DHCP DORA process.
22. What happens if a DHCP server is unavailable?
23. What is NAT, and why is it required?
24. What is the difference between Static NAT, Dynamic NAT and PAT?
25. How can multiple devices access the internet using one public IP address?
26. What happens at the network layer when a packet travels from one network to another?
27. What is the difference between a router, switch and gateway?
28. How does a browser establish a secure HTTPS connection with a server?
## 1.5 Computer Networking – Advanced Networking Concepts

## 1. Subnetting and CIDR

Subnetting is a networking technique used to divide a large IP network into smaller logical networks called subnets.

It helps organizations manage IP addresses efficiently, improve network organization and control network traffic.

### 1.1 What Is Subnetting?

Subnetting divides an IP network into smaller networks by borrowing bits from the host portion of an IP address.

**Why Is Subnetting Required?**

- Reduces unnecessary broadcast traffic.
- Improves network organization.
- Uses IP addresses efficiently.
- Separates departments or network segments.
- Improves network management and security.
- Reduces the size of individual broadcast domains in IPv4 networks.

### 1.2 IPv4 Address Structure

An IPv4 address contains 32 bits divided into four octets.

Example:

```text
192.168.1.10
```

Binary representation:

```text
11000000.10101000.00000001.00001010
```

An IPv4 address consists of:

1. Network portion.
2. Host portion.

The subnet mask determines which bits represent the network and which represent the host.

### 1.3 Subnet Mask

A subnet mask identifies the network portion of an IPv4 address.

Example:

```text
IP Address:  192.168.1.10
Subnet Mask: 255.255.255.0
```

Binary subnet mask:

```text
11111111.11111111.11111111.00000000
```

Here:
- First 24 bits represent the network.
- Remaining 8 bits represent the host.

Therefore, the network address is:

```text
192.168.1.0
```

### 1.4 CIDR (Classless Inter-Domain Routing)

CIDR is a method of representing IP networks using a prefix length instead of traditional class-based addressing.

Example:

```text
192.168.1.0/24
```

Here:
- `192.168.1.0` is the network address.
- `/24` indicates that the first 24 bits represent the network portion.
- Remaining 8 bits represent the host portion.

### 1.5 CIDR Prefix Examples

| CIDR | Subnet Mask | Total Addresses | Usable IPv4 Hosts |
|---|---|---:|---:|
| /8 | 255.0.0.0 | 16,777,216 | 16,777,214 |
| /16 | 255.255.0.0 | 65,536 | 65,534 |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /32 | 255.255.255.255 | 1 | 1 |

For conventional IPv4 subnets, the usable host count is generally total addresses minus the network and broadcast addresses. Special-purpose ranges and point-to-point configurations have exceptions.

### 1.6 Subnetting Calculation

Consider:

```text
Network: 192.168.1.0/24
```

Requirements: Divide this network into four equal-sized subnets.

**Step 1: Identify the existing prefix.**

```text
Existing Prefix = /24
```

**Step 2: Calculate the number of bits to borrow.**

To create four subnets:

```text
2^n = 4

n = 2
```

Borrow 2 bits from the host portion.

**Step 3: Calculate the new prefix.**

```text
New Prefix = 24 + 2

           = /26
```

**Step 4: Calculate the number of addresses per subnet.**

```text
Host Bits = 32 - 26

          = 6

Total Addresses = 2^6

                = 64
```

Usable hosts per conventional subnet:

```text
64 - 2 = 62
```

**Step 5: Identify the four subnets.**

| Subnet | Network Address | First Usable IP | Last Usable IP | Broadcast Address |
|---|---|---|---|---|
| 1 | 192.168.1.0/26 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 |
| 2 | 192.168.1.64/26 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 |
| 3 | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 |
| 4 | 192.168.1.192/26 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 |

### 1.7 Important Subnetting Formulas

```text
Total IPv4 Addresses = 2^(32 - Prefix Length)

Usable Hosts = Total Addresses - 2

Number of Subnets = 2^(Borrowed Bits)
```

These formulas assume conventional IPv4 subnets with separate network and broadcast addresses.

### 1.8 CIDR Advantages

- Eliminates dependence on traditional class-based addressing.
- Allows flexible network allocation.
- Reduces IP address wastage.
- Supports route aggregation.
- Reduces routing table size through prefix summarization.

**Important Interview Point:**

CIDR enables route aggregation, also called route summarization, where multiple contiguous network prefixes can be represented by a shorter common prefix.

---

## 2. Routing and Switching

Routing and switching are fundamental networking operations used to transfer data between devices and networks.

### 2.1 Switching

Switching is the process of forwarding Ethernet frames between devices within a local network.

A network switch primarily operates at Layer 2 (Data Link Layer) of the OSI model.

**Responsibilities:**

- Connects devices within a LAN.
- Learns MAC addresses.
- Maintains a MAC address table.
- Forwards frames to the appropriate switch port.
- Reduces unnecessary traffic by forwarding unicast frames to the correct destination port.

### How Switching Works

1. A device sends an Ethernet frame.
2. The switch receives the frame.
3. It reads the source MAC address.
4. It learns the source MAC address and associates it with the incoming port.
5. It checks the destination MAC address in its MAC address table.
6. If the destination is known, it forwards the frame to the appropriate port.
7. If the destination is unknown, it generally floods the frame within the applicable VLAN, excluding the incoming port.

### Types of Switching

**1. Store-and-Forward Switching**

- Receives the complete frame.
- Checks the frame for errors.
- Forwards the frame if it passes validation.

**2. Cut-Through Switching**

- Begins forwarding a frame after reading enough of its header to identify the destination.
- Can reduce forwarding latency.
- May forward frames before their complete integrity has been checked.

### 2.2 Routing

Routing is the process of selecting a path and forwarding IP packets between different networks.

A router primarily operates at Layer 3 (Network Layer).

**Responsibilities:**

- Connects different IP networks.
- Uses IP addresses.
- Maintains routing tables.
- Selects appropriate next hops.
- Forwards packets toward destination networks.

### How Routing Works

1. A device generates an IP packet.
2. The packet reaches the default gateway if the destination is outside its local subnet.
3. The router examines the destination IP address.
4. It checks its routing table.
5. It selects the best matching route.
6. It forwards the packet to the next hop or destination network.

### Routing Table

A routing table contains information used to determine where packets should be forwarded.

Common routing information includes:

- Destination network.
- Network prefix.
- Next-hop address.
- Outgoing interface.
- Route metric.

Example:

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.1.0/24 | Directly Connected | eth0 |
| 10.0.0.0/8 | 192.168.1.1 | eth0 |
| 0.0.0.0/0 | 192.168.1.254 | eth0 |

The `0.0.0.0/0` entry represents the default route.

### Types of Routing

**1. Static Routing**

- Routes are manually configured.
- Suitable for simple or predictable networks.
- Does not automatically adapt to topology changes.

**2. Dynamic Routing**

- Routers exchange routing information.
- Routes are updated based on network conditions and routing protocols.
- Suitable for larger and changing networks.

Examples:

| Protocol | Description |
|---|---|
| RIP | Distance-vector routing protocol |
| OSPF | Link-state routing protocol |
| BGP | Path-vector protocol used for inter-domain routing |
| EIGRP | Advanced distance-vector routing protocol |

### Routing vs Switching

| Feature | Switching | Routing |
|---|---|---|
| OSI Layer | Layer 2 | Layer 3 |
| Main address | MAC address | IP address |
| Main purpose | Forward frames within a LAN/VLAN | Forward packets between networks |
| Device | Switch | Router |
| Table | MAC address table | Routing table |
| Broadcast handling | Forwards broadcasts within VLANs | Does not normally forward IPv4 broadcasts |
| Example | PC to printer in same VLAN | Office LAN to internet |

**Important:** Layer 3 switches can perform both switching and routing.

---

## 3. Ports and Sockets

Ports and sockets are used to identify and manage communication between applications over a network.

### 3.1 Port

A port is a logical number used by the transport layer to identify an application or service on a device.

TCP and UDP use 16-bit port numbers.

Port range:

```text
0 - 65535
```

### Port Number Categories

| Category | Port Range | Description |
|---|---|---|
| Well-Known Ports | 0–1023 | Common standard services |
| Registered Ports | 1024–49151 | Registered application services |
| Dynamic/Private Ports | 49152–65535 | Commonly used for temporary client connections |

### Common Network Ports

| Port | Protocol/Service | Purpose |
|---|---|---|
| 20 | FTP | Data transfer |
| 21 | FTP | Control connection |
| 22 | SSH | Secure remote access |
| 25 | SMTP | Email transmission |
| 53 | DNS | Domain name resolution |
| 67 | DHCP | DHCP server |
| 68 | DHCP | DHCP client |
| 80 | HTTP | Web communication |
| 110 | POP3 | Email retrieval |
| 143 | IMAP | Email access |
| 443 | HTTPS | Secure web communication |
| 3306 | MySQL | Database communication |
| 5432 | PostgreSQL | Database communication |
| 6379 | Redis | In-memory data store |
| 8080 | HTTP alternative | Common application server port |

### 3.2 Socket

A socket is a communication endpoint used by an application to send and receive data.

A TCP connection is commonly identified by a combination of:

1. Source IP address.
2. Source port.
3. Destination IP address.
4. Destination port.
5. Transport protocol.

This combination is often called the five-tuple.

### Example

Assume a Java application communicates with a server:

```text
Client IP:       192.168.1.10
Client Port:     50000

Server IP:       142.250.183.14
Server Port:     443

Protocol:        TCP
```

The socket connection identifies the communication between these endpoints.

### Socket Types

**1. Stream Socket**

- Commonly uses TCP.
- Provides reliable, ordered byte-stream communication.
- Requires connection establishment.

**2. Datagram Socket**

- Commonly uses UDP.
- Sends independent datagrams.
- Does not provide built-in reliable delivery.

### Socket Programming in Java

Server example:

```java
import java.io.*;
import java.net.*;

public class SimpleServer {

    public static void main(String[] args)
            throws IOException {

        try (ServerSocket server =
                     new ServerSocket(8080)) {

            System.out.println("Server started");

            try (Socket socket = server.accept()) {

                System.out.println("Client connected");

                BufferedReader reader =
                    new BufferedReader(
                        new InputStreamReader(
                            socket.getInputStream()
                        )
                    );

                String message = reader.readLine();

                System.out.println(message);
            }
        }
    }
}
```

Client example:

```java
import java.io.*;
import java.net.*;

public class SimpleClient {

    public static void main(String[] args)
            throws IOException {

        try (Socket socket =
                     new Socket("localhost", 8080)) {

            PrintWriter writer =
                new PrintWriter(
                    socket.getOutputStream(), true
                );

            writer.println("Hello Server");
        }
    }
}
```

### Port vs Socket

| Feature | Port | Socket |
|---|---|---|
| Meaning | Logical application identifier | Communication endpoint |
| Format | Integer | OS-managed endpoint |
| Purpose | Identifies application service | Enables data communication |
| Example | 8080 | 192.168.1.10:50000 |
| Protocol | TCP or UDP | TCP or UDP, depending on socket type |

**Important Interview Point:**

Multiple clients can connect to the same server port simultaneously because each TCP connection has a distinct connection identifier, commonly distinguished by its five-tuple.

---

## 4. TLS Handshake

TLS (Transport Layer Security) is a cryptographic protocol that provides secure communication between applications over a network.

HTTPS uses TLS to protect HTTP communication.

### Why Is TLS Required?

- Provides data encryption.
- Authenticates the server using digital certificates.
- Protects data integrity.
- Helps prevent man-in-the-middle attacks.
- Establishes shared cryptographic session keys.

### TLS Handshake Process

The TLS handshake establishes security parameters before protected application data is exchanged.

The following describes a typical TLS 1.3 handshake.

### Step 1: ClientHello

The client sends a ClientHello message containing:

- Supported TLS versions.
- Supported cipher suites.
- Client random value.
- Key share information.
- Supported extensions.

### Step 2: ServerHello

The server responds with:

- Selected TLS version.
- Selected cipher suite.
- Server random value.
- Server key share.

Both sides can now derive shared handshake traffic keys using the agreed key exchange.

### Step 3: Server Authentication

The server sends messages such as:

- EncryptedExtensions.
- Certificate.
- CertificateVerify.
- Finished.

The client validates the server's certificate and verifies the handshake authentication.

### Step 4: Client Verification

The client verifies the server's Finished message.

The client sends its own Finished message.

If client certificate authentication is required, additional client authentication messages are exchanged.

### Step 5: Secure Communication

Both parties use derived symmetric traffic keys to protect application data.

### TLS 1.3 Handshake Diagram

```text
       CLIENT                         SERVER
          |                              |
          | -------- ClientHello ------> |
          |                              |
          | <------- ServerHello ------- |
          |                              |
          | <---- EncryptedExtensions -- |
          | <------- Certificate ------- |
          | <---- CertificateVerify --- |
          | <------- Finished --------- |
          |                              |
          | -------- Finished --------> |
          |                              |
          |                              |
          |    ENCRYPTED COMMUNICATION   |
          | <-------------------------> |
```

### Important TLS Concepts

**1. Asymmetric Cryptography**

Uses a public-private key pair.

Commonly used for authentication and key establishment.

**2. Symmetric Cryptography**

Uses shared secret keys for encryption and decryption.

It is efficient for protecting large amounts of application data.

**3. Digital Certificate**

A digital certificate binds an identity, such as a domain name, to a public key.

**4. Certificate Authority (CA)**

A trusted organization that issues and signs digital certificates.

**5. Session Keys**

Cryptographic keys derived during the handshake and used to protect application communication.

### TLS vs SSL

| Feature | SSL | TLS |
|---|---|---|
| Full form | Secure Sockets Layer | Transport Layer Security |
| Status | Deprecated and insecure | Modern security protocol |
| Security | Older cryptographic mechanisms | Improved cryptographic mechanisms |
| Usage | Historical | Used by HTTPS and other secure protocols |

**Important:** TLS 1.3 normally uses ephemeral Diffie-Hellman key exchange (ECDHE) or related supported key exchange mechanisms. RSA is not used for key transport in TLS 1.3.

---

## 5. Load Balancing

Load balancing is the process of distributing incoming network requests across multiple backend servers or application instances.

It improves application availability, scalability and performance.

### Why Is Load Balancing Required?

- Distributes traffic across multiple servers.
- Prevents a single server from becoming overloaded.
- Improves application availability.
- Supports horizontal scaling.
- Helps handle traffic spikes.
- Enables maintenance with reduced service interruption.

### Load Balancer Architecture

```text
                 CLIENTS
                    |
                    |
                    v
              LOAD BALANCER
                    |
          -----------------------
          |          |          |
          v          v          v
       Server 1   Server 2   Server 3
          |          |          |
          -----------------------
                    |
                    v
                 DATABASE
```

### Types of Load Balancing

**1. Layer 4 Load Balancing**

Operates at the transport layer.

Uses information such as:

- Source IP address.
- Destination IP address.
- TCP/UDP ports.
- Transport protocol.

It does not need to inspect HTTP application content to distribute connections.

**2. Layer 7 Load Balancing**

Operates at the application layer.

Can make routing decisions using:

- HTTP URL paths.
- Hostnames.
- HTTP headers.
- Cookies.
- Application-level information.

Example:

```text
/api/users    → User Service
/api/orders   → Order Service
/api/payments → Payment Service
```

### Common Load Balancing Algorithms

| Algorithm | Description |
|---|---|
| Round Robin | Distributes requests sequentially |
| Weighted Round Robin | Distributes requests based on assigned server weights |
| Least Connections | Selects the server with the fewest active connections |
| Weighted Least Connections | Considers server weights and active connections |
| IP Hash | Uses client IP information to select a server |
| Random | Selects a backend server randomly |

### Health Checks

Load balancers periodically check backend server health.

Example:

```text
Server 1 → Healthy
Server 2 → Unhealthy
Server 3 → Healthy
```

The load balancer stops sending new traffic to unhealthy servers, depending on its configuration.

### Load Balancing in Spring Boot Microservices

Consider a microservices application with three Order Service instances.

```text
              API Gateway
                   |
                   v
             Load Balancer
                   |
          ---------------------
          |         |         |
          v         v         v
       Order-1   Order-2   Order-3
          |         |         |
          ---------------------
```

The load balancer distributes requests across available instances.

Technologies include:

- AWS Elastic Load Balancing.
- NGINX.
- HAProxy.
- Kubernetes Services.
- Spring Cloud LoadBalancer.

### Load Balancing vs Auto Scaling

| Feature | Load Balancing | Auto Scaling |
|---|---|---|
| Purpose | Distributes traffic | Adjusts infrastructure capacity |
| Operation | Routes requests | Adds or removes instances |
| Main benefit | Availability and distribution | Capacity management |
| Example | NGINX | AWS Auto Scaling |

**Important:** Load balancing does not automatically create additional servers. Auto scaling or orchestration mechanisms handle instance creation and removal.

---

## 6. Reverse Proxy vs Forward Proxy

A proxy server acts as an intermediary between a client and another server.

There are two major types:

1. Forward Proxy.
2. Reverse Proxy.

### 6.1 Forward Proxy

A forward proxy sits between clients and external servers.

It sends requests to external servers on behalf of clients.

### Architecture

```text
      CLIENT 1
          |
      CLIENT 2
          |
      CLIENT 3
          |
          v
     FORWARD PROXY
          |
          v
      INTERNET
          |
          v
    EXTERNAL SERVERS
```

### Responsibilities

- Hides client IP addresses from destination servers.
- Provides centralized internet access.
- Applies browsing policies.
- Supports content filtering.
- Can cache frequently requested resources.

**Example:**

An organization configures all employee browsers to access the internet through a corporate proxy.

### 6.2 Reverse Proxy

A reverse proxy sits in front of backend servers and receives requests on their behalf.

Clients communicate with the reverse proxy instead of directly accessing backend servers.

### Architecture

```text
            CLIENTS
               |
               v
          REVERSE PROXY
               |
       -------------------
       |        |        |
       v        v        v
    Server 1 Server 2 Server 3
```

### Responsibilities

- Routes requests to backend services.
- Performs load balancing.
- Handles TLS termination.
- Provides caching.
- Hides backend server details.
- Can apply security rules and rate limiting.

**Example:**

A Java Spring Boot application runs behind NGINX.

The client sends an HTTPS request to NGINX, which forwards the request to the appropriate Spring Boot instance.

### Forward Proxy vs Reverse Proxy

| Feature | Forward Proxy | Reverse Proxy |
|---|---|---|
| Position | In front of clients | In front of servers |
| Represents | Clients | Backend servers |
| Main purpose | Controls outbound access | Manages inbound access |
| Hides | Client identity from destination | Backend infrastructure from clients |
| Common use | Corporate internet filtering | Load balancing and TLS termination |
| Example | Squid Proxy | NGINX, HAProxy |

### Reverse Proxy vs Load Balancer

A reverse proxy and load balancer are related but not identical concepts.

- A reverse proxy receives requests on behalf of backend servers.
- A load balancer distributes requests among multiple backend instances.
- A reverse proxy can also perform load balancing.

---

## 7. WebSocket and HTTP/2

### 7.1 WebSocket

WebSocket is a communication protocol that provides persistent, bidirectional communication between a client and a server over a single connection.

Unlike traditional HTTP request-response communication, WebSocket allows either side to send messages whenever needed.

### Why Is WebSocket Required?

Traditional HTTP communication generally follows this pattern:

1. Client sends request.
2. Server sends response.
3. Connection may remain open or close depending on the HTTP version and connection management.

For real-time communication, continuously polling the server can create unnecessary network traffic.

WebSocket solves this by allowing two-way communication over a persistent connection.

### WebSocket Characteristics

- Full-duplex communication.
- Persistent connection.
- Low overhead after connection establishment.
- Supports server-to-client and client-to-server messages.
- Uses TCP as its underlying transport.

### WebSocket Connection Establishment

A traditional WebSocket connection starts with an HTTP handshake.

Example:

```http
GET /chat HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: example-key
Sec-WebSocket-Version: 13
```

The server accepts the upgrade:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: response-key
```

After the handshake, communication continues using the WebSocket protocol.

### WebSocket Communication Architecture

```text
          CLIENT
             |
             |
      WebSocket Connection
             |
             |
          SERVER
             |
       ---------------
       |             |
       v             v
    Message        Message
     Sent           Sent
```

### WebSocket in Real-World Applications

- Live chat applications.
- Real-time stock market dashboards.
- Online multiplayer games.
- Live notifications.
- Collaborative editing.
- Real-time monitoring systems.

### WebSocket in Spring Boot

Spring Boot supports WebSocket communication using Spring WebSocket.

Example:

```java
@Configuration
@EnableWebSocket
public class WebSocketConfig
        implements WebSocketConfigurer {

    @Override
    public void registerWebSocketHandlers(
            WebSocketHandlerRegistry registry) {

        registry.addHandler(
            new MyWebSocketHandler(),
            "/ws"
        ).setAllowedOrigins("https://example.com");
    }
}
```

For production applications, configure appropriate authentication, authorization and origin validation.

### 7.2 HTTP/2

HTTP/2 is a major version of HTTP designed to improve communication performance and efficiency.

It introduces binary framing and multiplexing.

### Main Features of HTTP/2

**1. Binary Protocol**

HTTP/2 uses binary framing instead of the text-based message format of HTTP/1.1.

**2. Multiplexing**

Multiple independent streams can share a single TCP connection.

This reduces the need to open multiple TCP connections for parallel requests.

**3. Header Compression**

HTTP/2 uses HPACK to compress HTTP headers.

**4. Stream Prioritization**

HTTP/2 implementations can express preferences about resource delivery and stream dependencies, although prioritization behavior varies.

**5. Server Push**

HTTP/2 defines server push, which allows servers to proactively send certain resources.

However, browser support and practical use are limited.

### HTTP/1.1 vs HTTP/2

| Feature | HTTP/1.1 | HTTP/2 |
|---|---|---|
| Message format | Text-based | Binary framing |
| Multiplexing | Not supported within one connection | Supported |
| Header compression | No standard compression | HPACK |
| Connections | Often multiple connections | Can use one connection for multiple streams |
| Server Push | Not supported | Supported by protocol |
| Head-of-line blocking | Application-level request blocking can occur | TCP-level head-of-line blocking remains possible |

### HTTP/2 Multiplexing

```text
             CLIENT
                |
                |
          TCP CONNECTION
                |
       ---------------------
       |         |         |
       v         v         v
    Stream 1  Stream 2  Stream 3
       |         |         |
       v         v         v
    Request   Request   Request
       |         |         |
       ---------------------
                |
                v
              SERVER
```

Multiple streams exchange frames over the same TCP connection.

**Important:** HTTP/2 supports multiplexing, but packet loss at the TCP layer can still delay delivery of data across multiple streams sharing that connection.

---

## 8. HTTP/3 and QUIC Fundamentals

### 8.1 HTTP/3

HTTP/3 is the third major version of HTTP.

Unlike HTTP/1.1 and HTTP/2, HTTP/3 uses QUIC as its transport protocol instead of TCP.

QUIC operates over UDP.

### Why Was HTTP/3 Introduced?

HTTP/2 improves performance through multiplexing, but all streams share a TCP connection.

When TCP loses a packet, delivery of later data can be delayed until the missing data is recovered.

HTTP/3 addresses this transport-level head-of-line blocking problem through QUIC's independent streams.

### HTTP/3 Characteristics

- Uses QUIC over UDP.
- Supports multiplexed streams.
- Uses TLS 1.3 as part of QUIC's secure connection establishment.
- Reduces connection establishment latency.
- Supports connection migration.
- Avoids TCP-level head-of-line blocking between independent QUIC streams.

### 8.2 QUIC

QUIC is a modern transport protocol originally developed by Google and standardized by the IETF.

It provides reliable, secure and multiplexed communication over UDP.

### Main Features of QUIC

**1. Built-in Security**

QUIC integrates TLS 1.3 into its connection establishment.

Communication is encrypted by default.

**2. Reduced Connection Establishment Time**

QUIC combines transport and cryptographic handshake operations.

This can reduce the number of network round trips needed to establish a secure connection.

**3. Stream Multiplexing**

QUIC supports multiple independent streams within one connection.

Packet loss affecting one stream does not necessarily block delivery of data on other streams.

**4. Connection Migration**

QUIC uses connection IDs to identify connections.

This allows a connection to survive certain changes in the client's network path, such as switching from Wi-Fi to mobile data.

**5. Improved Congestion Control**

QUIC implements congestion control to manage transmission rates and network congestion.

### HTTP/2 vs HTTP/3

| Feature | HTTP/2 | HTTP/3 |
|---|---|---|
| Transport | TCP | QUIC over UDP |
| Security | Commonly TLS | TLS 1.3 integrated into QUIC |
| Multiplexing | Supported | Supported |
| Head-of-line blocking | TCP-level blocking possible | Independent streams avoid cross-stream TCP-level blocking |
| Connection migration | Limited at transport level | Supported through QUIC connection IDs |
| Connection setup | TCP handshake + TLS handshake | Integrated QUIC and TLS handshake |
| Header compression | HPACK | QPACK |

### 8.3 TCP vs QUIC

| Feature | TCP | QUIC |
|---|---|---|
| Underlying protocol | Transport protocol over IP | Transport protocol over UDP |
| Reliability | Built in | Built in |
| Encryption | Not built in | Integrated with TLS 1.3 |
| Multiplexed streams | Not built in | Built in |
| Connection establishment | TCP handshake | QUIC handshake |
| Connection migration | Not inherently supported | Supported |
| Head-of-line blocking | Can affect the entire byte stream | Independent streams reduce cross-stream blocking |

### HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | QUIC/UDP |
| Format | Text-based messages | Binary framing | Binary framing |
| Multiplexing | No | Yes | Yes |
| Header compression | No standard mechanism | HPACK | QPACK |
| TLS | Optional | Commonly used | Required through QUIC |
| Connection migration | No transport support | No transport support | Supported |
| Main advantage | Simplicity | Multiplexing | Improved transport behavior and connection establishment |

### Real-World Example

Consider a web application with:

- React frontend.
- Spring Boot backend.
- Multiple API requests.
- Images and static resources.
- Real-time notifications.

HTTP/2 can efficiently multiplex requests over a TCP connection.

HTTP/3 can provide similar multiplexing using QUIC, with benefits in network environments involving packet loss or network changes.

**Important:** HTTP/3 is not automatically faster in every situation. Performance depends on network conditions, server implementation, client support and workload.

---

## Key Takeaways

- **Subnetting:** Divides a large IP network into smaller logical networks.
- **CIDR:** Represents network prefixes using notation such as `/24`.
- **Switching:** Forwards Ethernet frames using MAC addresses.
- **Routing:** Forwards IP packets between networks.
- **Port:** Identifies an application-level communication endpoint on a host.
- **Socket:** Represents a communication endpoint used by an application.
- **TLS:** Provides encryption, authentication and integrity.
- **Load Balancing:** Distributes requests across multiple backend instances.
- **Forward Proxy:** Acts on behalf of clients.
- **Reverse Proxy:** Acts on behalf of backend servers.
- **WebSocket:** Provides persistent, bidirectional communication.
- **HTTP/2:** Supports binary framing, multiplexing and HPACK compression.
- **HTTP/3:** Uses QUIC over UDP.
- **QUIC:** Provides secure, reliable and multiplexed transport with connection migration.

## Important Interview Questions

1. What is subnetting, and why is it required?
2. What is CIDR notation?
3. How do you calculate the number of usable hosts in a subnet?
4. Divide a `/24` network into four equal subnets.
5. What is the difference between a subnet mask and a CIDR prefix?
6. What is route summarization?
7. What is the difference between routing and switching?
8. How does a switch learn MAC addresses?
9. What happens when a switch receives a frame with an unknown destination MAC?
10. What is the difference between static and dynamic routing?
11. What is the difference between OSPF and BGP?
12. What is a port number?
13. What is a socket?
14. What is the difference between a TCP socket and a UDP socket?
15. How can multiple clients connect to the same server port?
16. Explain the TLS 1.3 handshake.
17. What is the difference between asymmetric and symmetric encryption?
18. What is a digital certificate?
19. What is the role of a Certificate Authority?
20. What is load balancing, and why is it required?
21. What is the difference between Layer 4 and Layer 7 load balancing?
22. Explain Round Robin and Least Connections algorithms.
23. What is a health check in load balancing?
24. What is the difference between load balancing and auto scaling?
25. What is the difference between a forward proxy and a reverse proxy?
26. Why is NGINX commonly used as a reverse proxy?
27. What is WebSocket, and how does it differ from HTTP?
28. How does the WebSocket handshake work?
29. What is HTTP/2 multiplexing?
30. What is the difference between HTTP/1.1 and HTTP/2?
31. What is head-of-line blocking?
32. What is HTTP/3?
33. What is QUIC, and why does it use UDP?
34. How does QUIC integrate TLS 1.3?
35. What is connection migration in QUIC?
36. What is the difference between HTTP/2 and HTTP/3?
37. How would you design a highly available networking architecture for a Spring Boot microservices application?
# 1.4 Concurrency and Parallelism

## 1. Concurrency vs Parallelism

### Concurrency

Concurrency is the ability of a system to handle multiple tasks by making progress on more than one task within overlapping time periods.

- Multiple tasks can make progress without necessarily executing simultaneously.
- A CPU can switch between tasks using context switching.
- It is commonly used in applications that handle multiple requests, background jobs, and I/O operations.

**Example:**

A web server handles requests from multiple users. While one request waits for a database response, another request can execute.

### Parallelism

Parallelism is the ability to execute multiple tasks simultaneously using multiple CPU cores or processors.

- Multiple tasks execute at the same time.
- It requires multiple execution resources.
- It is particularly useful for CPU-intensive operations.

**Example:**

A system processes four independent image files simultaneously using four CPU cores.

### Concurrency vs Parallelism

| Feature | Concurrency | Parallelism |
|---|---|---|
| Meaning | Managing multiple tasks | Executing multiple tasks simultaneously |
| Execution | Tasks may execute by interleaving | Tasks execute at the same time |
| CPU requirement | Can work with a single CPU core | Requires multiple execution resources |
| Main objective | Improve responsiveness and resource utilization | Improve processing speed |
| Common use cases | Web servers, I/O operations | Image processing, calculations |
| Implementation | Threads, asynchronous programming | Multiple threads or processes |

**Java Example:**

```java
public class ConcurrencyExample {

    public static void main(String[] args) {

        Thread task1 = new Thread(() -> {
            System.out.println("Task 1: " +
                    Thread.currentThread().getName());
        });

        Thread task2 = new Thread(() -> {
            System.out.println("Task 2: " +
                    Thread.currentThread().getName());
        });

        task1.start();
        task2.start();
    }
}
```

Both threads may execute concurrently. Whether they execute in parallel depends on available CPU resources and scheduling.

**Interview Tip:**

Concurrency is about dealing with multiple tasks at once, whereas parallelism is about doing multiple tasks at the same time.

---

## 2. Synchronous vs Asynchronous Execution

### Synchronous Execution

Synchronous execution means operations execute sequentially. The caller waits for the current operation to complete before moving to the next operation.

**Characteristics:**

- Execution follows a sequential flow.
- The caller waits for the operation to finish.
- It is easier to understand and debug.
- Long-running operations can reduce application responsiveness.

**Example:**

```java
public class SynchronousExample {

    public static void main(String[] args) {

        task1();
        task2();

        System.out.println("Main completed");
    }

    static void task1() {
        System.out.println("Task 1 started");

        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        System.out.println("Task 1 completed");
    }

    static void task2() {
        System.out.println("Task 2 executed");
    }
}
```

**Execution order:**

1. Task 1 starts.
2. Task 1 completes after two seconds.
3. Task 2 executes.
4. Main completes.

### Asynchronous Execution

Asynchronous execution allows the caller to initiate an operation and continue executing without waiting for that operation to complete.

**Characteristics:**

- The caller does not need to wait.
- Tasks can execute independently.
- It improves responsiveness.
- Results can be handled using callbacks, futures, or promises.
- Error handling and execution flow can be more complex.

**Java Example using CompletableFuture:**

```java
import java.util.concurrent.CompletableFuture;

public class AsynchronousExample {

    public static void main(String[] args) {

        CompletableFuture<Void> future =
                CompletableFuture.runAsync(() -> {
                    System.out.println("Task started");

                    try {
                        Thread.sleep(2000);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }

                    System.out.println("Task completed");
                });

        System.out.println("Main thread continues");

        future.join();
    }
}
```

**Execution behavior:**

- The asynchronous task is submitted for execution.
- The main thread can continue without waiting for the task.
- `join()` waits for the asynchronous task to complete.

### Synchronous vs Asynchronous

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Execution | Sequential | Independent execution flow |
| Waiting | Caller waits | Caller can continue |
| Responsiveness | May be reduced | Generally improved |
| Complexity | Simpler | More complex |
| Error handling | Direct exception handling | Future, callback, or completion handling |
| Use cases | Simple calculations, sequential operations | API calls, background processing, I/O operations |

**Important:** Asynchronous execution does not automatically mean parallel execution. An asynchronous operation may execute on another thread, an event loop, or through non-blocking I/O.

---

## 3. Blocking vs Non-Blocking Operations

### Blocking Operations

A blocking operation prevents the current thread from continuing until the operation completes or a specified condition is met.

**Examples:**

- `Thread.sleep()`
- Blocking database calls.
- Traditional synchronous HTTP calls.
- Blocking file I/O.
- `BlockingQueue.take()` when the queue is empty.

**Java Example:**

```java
public class BlockingExample {

    public static void main(String[] args)
            throws InterruptedException {

        System.out.println("Before sleep");

        Thread.sleep(3000);

        System.out.println("After sleep");
    }
}
```

The current thread remains blocked for approximately three seconds.

### Non-Blocking Operations

A non-blocking operation allows the calling thread to continue execution without waiting for the operation to finish.

**Examples:**

- Non-blocking socket I/O.
- Java NIO channels.
- Asynchronous HTTP clients.
- Concurrent data structure operations.

**Java Example:**

```java
import java.util.concurrent.CompletableFuture;

public class NonBlockingExample {

    public static void main(String[] args) {

        CompletableFuture<String> future =
                CompletableFuture.supplyAsync(() -> {
                    return "Data received";
                });

        System.out.println("Main thread continues");

        future.thenAccept(System.out::println);

        future.join();
    }
}
```

The main thread can continue while the asynchronous computation is running.

### Blocking vs Non-Blocking

| Feature | Blocking | Non-Blocking |
|---|---|---|
| Thread behavior | Waits for operation | Does not wait for operation |
| Resource utilization | Thread may remain occupied | Thread can perform other work |
| Complexity | Generally simpler | Often more complex |
| Scalability | Can require many threads | Can support high concurrency |
| Common use | Traditional JDBC | Java NIO, asynchronous APIs |

**Real-world example:**

Consider a Spring Boot application handling 1,000 HTTP requests.

- With blocking I/O, threads may remain occupied while waiting for database responses.
- With non-blocking I/O, threads can perform other work while I/O operations are pending.

**Important:** Non-blocking does not necessarily mean asynchronous, and asynchronous does not necessarily mean non-blocking. These concepts describe different aspects of execution.

---

## 4. Thread Safety

Thread safety means that a program or component behaves correctly when accessed by multiple threads simultaneously.

A thread-safe implementation prevents data corruption, inconsistent results, and unexpected behavior caused by concurrent access.

### Example of a Thread-Safety Problem

```java
public class Counter {

    private int count = 0;

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```

Suppose two threads execute `increment()` simultaneously.

The statement:

```java
count++;
```

is not an atomic operation.

It internally involves:

1. Reading the current value.
2. Incrementing the value.
3. Writing the updated value.

Two threads may read the same value and overwrite each other's updates.

This is called a race condition.

### Solution 1: Using synchronized

```java
public class Counter {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

Only one thread at a time can execute a synchronized instance method on the same object.

### Solution 2: Using AtomicInteger

```java
import java.util.concurrent.atomic.AtomicInteger;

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

`AtomicInteger` provides atomic operations using low-level concurrency mechanisms.

### Common Techniques for Thread Safety

- Use immutable objects.
- Use synchronized methods or blocks.
- Use explicit locks such as `ReentrantLock`.
- Use atomic classes such as `AtomicInteger`.
- Use concurrent collections.
- Avoid unnecessary shared mutable state.
- Use thread confinement when possible.

**Real-world example:**

In a banking application, multiple requests may update the same account balance simultaneously. Thread-safe operations are required to prevent lost updates and incorrect account balances.

---

## 5. Atomicity, Visibility and Ordering

These are three fundamental properties of concurrent programming.

### 5.1 Atomicity

Atomicity means an operation executes as one indivisible unit from the perspective of other threads.

An atomic operation cannot be observed in a partially completed state.

**Problem:**

```java
private int count = 0;

public void increment() {
    count++;
}
```

The increment operation is not atomic because it involves multiple steps.

**Solution:**

```java
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger count = new AtomicInteger(0);

count.incrementAndGet();
```

`incrementAndGet()` performs an atomic increment.

### 5.2 Visibility

Visibility ensures that changes made by one thread become visible to other threads.

Without proper synchronization, one thread may continue reading a previously cached or stale value.

**Problem:**

```java
public class VisibilityExample {

    private boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {

        while (running) {
            // Perform work
        }
    }
}
```

A thread executing `execute()` may not observe the update performed by another thread.

**Solution using volatile:**

```java
public class VisibilityExample {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {

        while (running) {
            // Perform work
        }
    }
}
```

The `volatile` keyword ensures visibility of updates across threads and establishes specific ordering guarantees.

**Important:** `volatile` does not make compound operations such as `count++` atomic.

### 5.3 Ordering

Ordering determines the sequence in which operations become visible to other threads.

The Java Memory Model allows certain instruction reorderings as long as single-threaded program behavior is preserved.

However, incorrect assumptions about ordering can cause concurrency bugs.

**Example:**

```java
class OrderingExample {

    int data = 0;
    volatile boolean ready = false;

    void writer() {
        data = 100;
        ready = true;
    }

    void reader() {
        if (ready) {
            System.out.println(data);
        }
    }
}
```

When the reader observes `ready = true`, it must also observe the preceding write `data = 100`.

This guarantee comes from the happens-before relationship established by the volatile write and subsequent volatile read.

### Atomicity vs Visibility vs Ordering

| Property | Meaning | Java mechanism |
|---|---|---|
| Atomicity | Operation executes indivisibly | synchronized, AtomicInteger |
| Visibility | Updates become visible to other threads | volatile, synchronized |
| Ordering | Operations follow guaranteed ordering rules | volatile, synchronized, happens-before |

**Interview Tip:**

- Atomicity prevents partial or conflicting updates.
- Visibility ensures threads see updated values.
- Ordering ensures operations are observed in a guaranteed sequence.

---

## 6. Critical Sections

A critical section is a part of code that accesses shared mutable resources and must be protected against unsafe concurrent access.

Only one thread should execute a mutually exclusive critical section at a time when the operation requires exclusive access.

### Example

```java
public class SharedCounter {

    private int count = 0;

    public void increment() {

        synchronized (this) {
            count++;
        }
    }

    public int getCount() {
        return count;
    }
}
```

The synchronized block protects the critical section.

### Why Are Critical Sections Required?

Without proper protection:

- Multiple threads may modify shared data simultaneously.
- Race conditions may occur.
- Data inconsistency may occur.
- Updates may be lost.

### Best Practices

- Keep critical sections small.
- Avoid unnecessary locking.
- Avoid network calls while holding locks.
- Avoid database operations inside long-running synchronized blocks.
- Use appropriate concurrency utilities.

**Real-world example:**

In an e-commerce application, inventory quantity must be protected when multiple customers attempt to purchase the last available product.

---

## 7. Lock Contention

Lock contention occurs when multiple threads compete to acquire the same lock.

When one thread holds a lock, other threads attempting to acquire it must wait.

### Example

```java
public class LockContentionExample {

    public synchronized void process() {

        System.out.println(
                Thread.currentThread().getName()
                        + " processing"
        );

        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

If multiple threads call `process()` on the same object, only one can execute the synchronized method at a time.

Other threads wait for the lock.

### Problems Caused by Lock Contention

- Reduced application throughput.
- Increased response time.
- Threads spend more time waiting.
- Reduced CPU utilization.
- Poor application scalability.

### Techniques to Reduce Lock Contention

1. Reduce the size of synchronized blocks.
2. Avoid unnecessary shared state.
3. Use concurrent collections.
4. Use atomic variables where appropriate.
5. Use `ReadWriteLock` for suitable read-heavy workloads.
6. Partition shared data to reduce lock competition.
7. Avoid holding locks during I/O operations.

### Types of Locks in Java

| Lock | Description |
|---|---|
| synchronized | Built-in intrinsic locking |
| ReentrantLock | Explicit lock with additional capabilities |
| ReadWriteLock | Allows multiple readers or one writer |
| StampedLock | Supports optimistic and pessimistic locking |

**Interview Tip:**

Lock contention is a performance problem caused by multiple threads competing for the same lock. It can be reduced by minimizing shared mutable state and shortening critical sections.

---

## 8. Producer-Consumer Pattern

The Producer-Consumer pattern is a concurrency design pattern in which producer threads generate data and consumer threads process that data.

A shared queue acts as a communication mechanism between producers and consumers.

### Architecture

```text
Producer Threads
       |
       v
   Shared Queue
       |
       v
Consumer Threads
```

### Components

**Producer:**

- Creates data or tasks.
- Adds items to the queue.

**Consumer:**

- Retrieves items from the queue.
- Processes the retrieved items.

**Queue:**

- Stores items temporarily.
- Coordinates communication between producers and consumers.
- Can be bounded or unbounded.

### Java Example using BlockingQueue

```java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ArrayBlockingQueue;

public class ProducerConsumerExample {

    public static void main(String[] args) {

        BlockingQueue<Integer> queue =
                new ArrayBlockingQueue<>(5);

        Thread producer = new Thread(() -> {

            try {
                for (int i = 1; i <= 10; i++) {

                    queue.put(i);

                    System.out.println(
                            "Produced: " + i
                    );
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {

            try {
                while (true) {

                    Integer item = queue.take();

                    System.out.println(
                            "Consumed: " + item
                    );

                    if (item == 10) {
                        break;
                    }
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
    }
}
```

### How BlockingQueue Works

- `put()` waits when the bounded queue is full.
- `take()` waits when the queue is empty.
- Thread coordination is handled internally.
- It provides thread-safe communication.

### Real-world Use Cases

- Kafka message processing.
- Background job processing.
- Email notification systems.
- Order processing pipelines.
- Log processing systems.
- Asynchronous event processing.

**Interview Tip:**

The Producer-Consumer pattern decouples data generation from data processing and helps balance workloads between producers and consumers.

---

## 9. Thread Pools

A thread pool is a collection of reusable worker threads used to execute submitted tasks.

Instead of creating a new thread for every task, an application reuses existing threads.

### Why Are Thread Pools Needed?

Creating threads repeatedly has overhead:

- Thread creation consumes resources.
- Too many threads increase memory usage.
- Excessive context switching reduces performance.
- Uncontrolled thread creation can exhaust system resources.

Thread pools provide controlled concurrency.

### Java Example using ExecutorService

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ThreadPoolExample {

    public static void main(String[] args) {

        ExecutorService executor =
                Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 10; i++) {

            int taskId = i;

            executor.submit(() -> {

                System.out.println(
                        "Task " + taskId
                        + " executed by "
                        + Thread.currentThread().getName()
                );
            });
        }

        executor.shutdown();
    }
}
```

In this example:

- Three worker threads are created.
- Ten tasks are submitted.
- Available worker threads execute the tasks.
- Tasks wait in the executor's work queue when all workers are busy.

### Common Thread Pool Types

| Thread Pool | Description |
|---|---|
| FixedThreadPool | Uses a fixed number of worker threads |
| CachedThreadPool | Creates and reuses threads dynamically |
| SingleThreadExecutor | Executes tasks using one worker thread |
| ScheduledThreadPool | Executes scheduled and periodic tasks |
| ForkJoinPool | Uses work-stealing for parallel task execution |

### Thread Pool Best Practices

- Choose pool size based on workload.
- Separate CPU-bound and I/O-bound workloads when appropriate.
- Configure bounded queues where possible.
- Handle rejected tasks.
- Monitor active threads and queue size.
- Shut down executors gracefully.
- Avoid blocking tasks in pools that are too small.

### CPU-Bound vs I/O-Bound Thread Pools

**CPU-bound tasks:**

Examples:
- Image processing.
- Mathematical calculations.
- Data transformation.

A pool size near the number of available CPU cores is a reasonable starting point.

**I/O-bound tasks:**

Examples:
- Database calls.
- External API requests.
- File operations.

More concurrent tasks may be useful because threads spend time waiting for I/O. However, database connection limits and downstream capacity must also be considered.

**Java 21 Note: Virtual Threads**

Java 21 introduced virtual threads as a production-ready feature.

Virtual threads are lightweight threads suitable for applications that perform many blocking I/O operations.

```java
import java.util.concurrent.Executors;

public class VirtualThreadExample {

    public static void main(String[] args) {

        try (var executor =
                     Executors.newVirtualThreadPerTaskExecutor()) {

            for (int i = 1; i <= 1000; i++) {

                int taskId = i;

                executor.submit(() -> {
                    System.out.println(
                            "Task: " + taskId
                    );
                });
            }
        }
    }
}
```

Virtual threads reduce the overhead of managing large numbers of concurrent tasks. They do not provide additional CPU cores or make CPU-intensive work execute faster automatically.

---

## 10. Futures and Promises

A Future represents the result of an asynchronous computation that may not have completed yet.

It allows the application to check completion, retrieve the result, or cancel the computation.

### Future in Java

```java
import java.util.concurrent.*;

public class FutureExample {

    public static void main(String[] args)
            throws Exception {

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        Future<Integer> future = executor.submit(() -> {

            Thread.sleep(2000);

            return 100;
        });

        System.out.println("Task submitted");

        Integer result = future.get();

        System.out.println("Result: " + result);

        executor.shutdown();
    }
}
```

### Important Future Methods

| Method | Description |
|---|---|
| `get()` | Waits for completion and returns the result |
| `isDone()` | Checks whether the task has completed |
| `cancel()` | Attempts to cancel the task |
| `isCancelled()` | Checks whether the task was cancelled |

One limitation of `Future` is that it does not provide convenient built-in chaining and composition of asynchronous operations.

### CompletableFuture

`CompletableFuture` provides a more flexible API for asynchronous programming.

It supports:

- Asynchronous execution.
- Result transformation.
- Task chaining.
- Combining multiple tasks.
- Exception handling.
- Manual completion.

### Java Example

```java
import java.util.concurrent.CompletableFuture;

public class CompletableFutureExample {

    public static void main(String[] args) {

        CompletableFuture<String> future =
                CompletableFuture.supplyAsync(() -> {
                    return "Hello";
                });

        CompletableFuture<String> result =
                future.thenApply(value -> value + " Java");

        result.thenAccept(System.out::println);

        result.join();
    }
}
```

### Important CompletableFuture Methods

| Method | Description |
|---|---|
| `supplyAsync()` | Executes an asynchronous task that returns a result |
| `runAsync()` | Executes an asynchronous task without a result |
| `thenApply()` | Transforms a completed result |
| `thenAccept()` | Consumes a completed result |
| `thenCompose()` | Chains dependent asynchronous operations |
| `thenCombine()` | Combines results from independent futures |
| `allOf()` | Waits for multiple futures to complete |
| `anyOf()` | Completes when any supplied future completes |
| `exceptionally()` | Handles an exception and provides a fallback result |
| `handle()` | Handles both success and failure |

### Future vs CompletableFuture

| Feature | Future | CompletableFuture |
|---|---|---|
| Asynchronous execution | Yes | Yes |
| Retrieve result | Yes | Yes |
| Non-blocking callbacks | Limited | Yes |
| Task chaining | No built-in chaining | Yes |
| Combining tasks | Limited | Yes |
| Exception handling | Limited | Rich support |
| Manual completion | No | Yes |

### Promise vs Future

A Promise is generally an object through which a producer can complete an asynchronous result, while a Future represents the result that consumers can observe.

Java's `CompletableFuture` supports both capabilities.

**Real-world example:**

A dashboard needs information from three independent services:

- User service.
- Order service.
- Payment service.

These calls can execute concurrently, and their results can be combined to construct the dashboard response.

---

## 11. Concurrent Data Structures

Concurrent data structures are collections designed to support safe access and modification by multiple threads.

They reduce the need for manually synchronizing every collection operation.

Java provides several concurrent data structures in the `java.util.concurrent` package.

### 11.1 ConcurrentHashMap

`ConcurrentHashMap` is a thread-safe implementation of the Map interface.

Multiple threads can access and update the map concurrently.

```java
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentHashMapExample {

    public static void main(String[] args) {

        ConcurrentHashMap<String, Integer> map =
                new ConcurrentHashMap<>();

        map.put("Java", 10);
        map.put("Spring Boot", 20);

        map.compute("Java", (key, value) ->
                value == null ? 1 : value + 1
        );

        System.out.println(map);
    }
}
```

**Use cases:**

- Caching.
- Shared configuration.
- Concurrent counters.
- User session storage.

### 11.2 CopyOnWriteArrayList

`CopyOnWriteArrayList` is a thread-safe list that creates a new underlying array when modified.

It is suitable for read-heavy workloads with relatively infrequent modifications.

```java
import java.util.concurrent.CopyOnWriteArrayList;

public class CopyOnWriteExample {

    public static void main(String[] args) {

        CopyOnWriteArrayList<String> list =
                new CopyOnWriteArrayList<>();

        list.add("Java");
        list.add("Spring");

        for (String item : list) {
            System.out.println(item);
        }
    }
}
```

**Characteristics:**

- Thread-safe iteration.
- Readers do not need to acquire the list's internal write lock.
- Writes involve copying the underlying array.
- Not suitable for write-heavy workloads.

### 11.3 BlockingQueue

`BlockingQueue` is a thread-safe queue that supports blocking insertion and retrieval operations.

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class BlockingQueueExample {

    public static void main(String[] args)
            throws InterruptedException {

        BlockingQueue<String> queue =
                new ArrayBlockingQueue<>(3);

        queue.put("Task 1");
        queue.put("Task 2");

        System.out.println(queue.take());
    }
}
```

**Use cases:**

- Producer-Consumer pattern.
- Task scheduling.
- Background processing.

### 11.4 ConcurrentLinkedQueue

`ConcurrentLinkedQueue` is a thread-safe, non-blocking FIFO queue.

```java
import java.util.concurrent.ConcurrentLinkedQueue;

public class ConcurrentQueueExample {

    public static void main(String[] args) {

        ConcurrentLinkedQueue<String> queue =
                new ConcurrentLinkedQueue<>();

        queue.offer("Task 1");
        queue.offer("Task 2");

        System.out.println(queue.poll());
    }
}
```

**Characteristics:**

- Thread-safe.
- Non-blocking queue operations.
- Uses a lock-free algorithm.
- Does not provide capacity-based blocking.

### Common Concurrent Data Structures

| Data Structure | Description | Suitable Use Case |
|---|---|---|
| ConcurrentHashMap | Thread-safe map | Shared caching |
| CopyOnWriteArrayList | Read-optimized thread-safe list | Read-heavy collections |
| BlockingQueue | Queue with blocking operations | Producer-Consumer |
| ConcurrentLinkedQueue | Non-blocking concurrent queue | Concurrent task queues |
| ConcurrentSkipListMap | Concurrent sorted map | Sorted concurrent data |
| ConcurrentSkipListSet | Concurrent sorted set | Sorted unique elements |
| LinkedBlockingQueue | Optionally bounded blocking queue | Task processing |
| ArrayBlockingQueue | Bounded blocking queue | Controlled task buffering |

---

# 12. Real-World Application: Concurrency in Spring Boot Microservices

Consider an e-commerce application that receives thousands of order requests.

A typical order-processing workflow may involve:

1. Receiving an HTTP request.
2. Validating customer information.
3. Checking product inventory.
4. Processing payment.
5. Creating an order.
6. Publishing an order event to Kafka.
7. Sending an email notification.

Concurrency concepts can be applied as follows:

| Requirement | Concurrency Concept |
|---|---|
| Handle multiple HTTP requests | Concurrency |
| Process independent tasks simultaneously | Parallelism |
| Execute external API calls asynchronously | CompletableFuture |
| Protect shared inventory updates | Atomicity and locking |
| Share updated application state | Visibility |
| Protect shared mutable data | Thread safety |
| Manage background jobs | Thread pools |
| Process Kafka events | Producer-Consumer |
| Store shared application data | ConcurrentHashMap |
| Reduce thread waiting | Non-blocking I/O |

### Example Architecture

```text
                  Client Requests
                         |
                         v
                  Spring Boot API
                         |
                         v
                  Order Service
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
        Inventory     Payment     Customer
         Service      Service      Service
             |           |           |
             +-----------+-----------+
                         |
                         v
                   Order Database
                         |
                         v
                    Kafka Event
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Email Consumer          Analytics Consumer
```

**Important architectural consideration:**

Concurrency within a single Java process is different from distributed concurrency across multiple service instances.

For example, `synchronized` only protects access within the relevant JVM. If multiple Spring Boot instances update the same inventory record, database-level locking, optimistic versioning, or another distributed coordination strategy may be necessary.

---

# 13. Common Interview Questions and Answers

### Q1. What is the difference between concurrency and parallelism?

Concurrency means managing multiple tasks with overlapping execution periods. Parallelism means executing multiple tasks simultaneously using multiple processing resources.

### Q2. Does asynchronous execution always require multiple threads?

No. Asynchronous execution does not necessarily require multiple threads. It can be implemented using event loops, callbacks, or non-blocking I/O.

### Q3. Is `count++` thread-safe?

No. It is a read-modify-write operation and is not atomic. We can use `AtomicInteger` or synchronization.

### Q4. What is the difference between synchronized and volatile?

| synchronized | volatile |
|---|---|
| Provides mutual exclusion | Does not provide mutual exclusion |
| Provides visibility guarantees | Provides visibility guarantees |
| Provides ordering guarantees | Provides specific ordering guarantees |
| Can protect compound operations | Does not make compound operations atomic |
| Uses intrinsic locking | Does not acquire an intrinsic monitor lock |

### Q5. What is a race condition?

A race condition occurs when multiple threads access shared data concurrently and the result depends on the timing or execution order of those threads.

### Q6. What is deadlock?

Deadlock occurs when two or more threads wait indefinitely for locks held by one another.

Example:

- Thread A holds Lock 1 and waits for Lock 2.
- Thread B holds Lock 2 and waits for Lock 1.

Neither thread can proceed.

### Q7. What is lock contention?

Lock contention occurs when multiple threads compete for the same lock, causing some threads to wait.

### Q8. Why should we use ExecutorService instead of creating threads manually?

ExecutorService provides thread reuse, task scheduling, controlled execution, lifecycle management, and better resource management.

### Q9. What is the difference between submit() and execute()?

| execute() | submit() |
|---|---|
| Defined in Executor | Defined in ExecutorService |
| Executes a Runnable | Accepts Runnable and Callable |
| Does not return a Future | Returns a Future |
| Exceptions are handled by the executor's uncaught exception mechanism | Exceptions from submitted tasks can be retrieved through Future |

### Q10. What is the difference between Future and CompletableFuture?

Future provides a way to retrieve the result of an asynchronous task. CompletableFuture additionally supports task chaining, combining operations, callbacks, and asynchronous exception handling.

### Q11. What is the Producer-Consumer pattern?

It is a design pattern in which producers generate tasks and consumers process them through a shared queue.

### Q12. What happens if a thread pool has too few threads?

Tasks may spend more time waiting in the queue, reducing throughput. Blocking operations can also prevent available workers from processing other tasks.

### Q13. What happens if a thread pool has too many threads?

It can cause excessive context switching, memory consumption, resource contention, and reduced performance.

### Q14. What is the difference between ConcurrentHashMap and HashMap?

HashMap is not thread-safe for concurrent structural modifications. ConcurrentHashMap supports safe concurrent access and updates.

### Q15. Does volatile make a variable thread-safe?

Volatile provides visibility and ordering guarantees for reads and writes to a variable. It does not make compound operations such as incrementing a counter atomic.

### Q16. What is the Java Memory Model?

The Java Memory Model defines how threads interact through memory, including visibility, ordering, atomicity guarantees, and happens-before relationships.

### Q17. What is a happens-before relationship?

A happens-before relationship guarantees that memory updates made by one operation are visible to another operation when the required synchronization relationship exists.

Examples include:

- Unlocking a monitor happens-before a subsequent lock of that monitor.
- A volatile write happens-before a subsequent read of the same variable.
- Calling `Thread.start()` happens-before actions in the started thread.
- All actions in a thread happen-before another thread successfully returns from `join()` on it.

---

# 14. Important Takeaways

| Concept | Key Point |
|---|---|
| Concurrency | Multiple tasks make progress over overlapping periods |
| Parallelism | Multiple tasks execute simultaneously |
| Synchronous | Caller waits for the operation |
| Asynchronous | Caller can continue without waiting |
| Blocking | Current thread waits |
| Non-blocking | Current thread does not wait for the operation |
| Thread Safety | Correct behavior under concurrent access |
| Atomicity | Operation executes indivisibly |
| Visibility | Updates are visible across threads |
| Ordering | Operations follow guaranteed execution relationships |
| Critical Section | Code accessing shared mutable state |
| Lock Contention | Multiple threads compete for the same lock |
| Producer-Consumer | Producers generate tasks and consumers process them |
| Thread Pool | Reuses worker threads |
| Future | Represents an asynchronous result |
| CompletableFuture | Supports asynchronous composition and chaining |
| Concurrent Collections | Collections designed for concurrent access |

**Final Interview Preparation Tip:**

For an SDE-2 Java interview, focus especially on:

1. Java Memory Model.
2. `synchronized` vs `volatile`.
3. `AtomicInteger` and CAS operations.
4. `ReentrantLock` and `ReadWriteLock`.
5. ExecutorService and thread pool sizing.
6. CompletableFuture and asynchronous API calls.
7. ConcurrentHashMap internal behavior.
8. Producer-Consumer using BlockingQueue.
9. Deadlock, race conditions, and lock contention.
10. Platform threads vs virtual threads in Java 21.
# 1.5 Software Engineering Fundamentals

## 1. Compiler vs Interpreter

A compiler and an interpreter are two approaches used to translate and execute programming languages.

### Compiler

A compiler translates source code into another form, such as machine code or bytecode, before execution.

**Characteristics:**

- Translates code before execution.
- Can detect compilation errors before running the program.
- Compiled output can be executed multiple times.
- Compilation may involve optimization.
- The generated output depends on the target platform or runtime.

**Examples:**

- C and C++ compilers generate native machine code.
- Java compiler (`javac`) generates bytecode (`.class` files).
- Go compiler generates native executable binaries.

### Interpreter

An interpreter executes a program by processing its instructions at runtime. Depending on the language implementation, it may interpret source code, bytecode, or an intermediate representation.

**Characteristics:**

- Performs execution at runtime.
- May process instructions incrementally.
- Often provides interactive execution.
- Does not necessarily generate a standalone native executable.
- Runtime overhead can be higher than optimized native execution.

**Examples:**

- Python implementations such as CPython.
- Ruby implementations.
- JavaScript engines use a combination of interpretation and compilation.

### Compiler vs Interpreter

| Feature | Compiler | Interpreter |
|---|---|---|
| Translation | Usually before execution | During execution |
| Execution | Executes generated output | Executes through a runtime |
| Performance | Often faster after compilation | Depends on implementation |
| Error detection | Many errors detected during compilation | Some errors detected during execution |
| Output | May generate machine code or bytecode | May execute without standalone output |
| Optimization | Can optimize before execution | Can optimize dynamically |
| Examples | GCC, javac | CPython interpreter |

### How Java Works

Java uses a combination of compilation and runtime execution.

1. Developer writes Java source code.
2. Java compiler (`javac`) compiles source code.
3. Compiler generates bytecode (`.class`).
4. JVM loads the bytecode.
5. Bytecode verifier checks bytecode safety and validity.
6. JVM executes bytecode using interpretation and JIT compilation.

**Example:**

```java
public class HelloWorld {

    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

Compile:

```bash
javac HelloWorld.java
```

Generated output:

```text
HelloWorld.class
```

Execute:

```bash
java HelloWorld
```

**Interview Tip:** Java is commonly described as a compiled and interpreted language because Java source code is compiled into bytecode, which the JVM executes using interpretation and JIT compilation.

---

## 2. Source Code to Executable

Source code is the human-readable code written by developers. An executable is a form of program output that can be executed by a computer or runtime environment.

The transformation process depends on the programming language.

### General Compilation Process

```text
Source Code
     |
     v
Preprocessing
     |
     v
Compilation
     |
     v
Assembly
     |
     v
Object Files
     |
     v
Linking
     |
     v
Executable File
     |
     v
Program Execution
```

### Compilation Stages

**1. Preprocessing**

- Processes preprocessor directives.
- Expands macros.
- Includes header files.
- Handles conditional compilation.

**2. Compilation**

- Performs lexical analysis.
- Performs syntax analysis.
- Performs semantic analysis.
- Generates intermediate representation.
- Performs compiler optimizations.

**3. Assembly**

Converts assembly instructions into machine-level object code.

**4. Linking**

Combines object files and required libraries to produce an executable.

### Example: C Program

Source code:

```c
#include <stdio.h>

int main() {
    printf("Hello World");
    return 0;
}
```

Compile:

```bash
gcc hello.c -o hello
```

Execute:

```bash
./hello
```

### Java Compilation Process

```text
HelloWorld.java
       |
       v
     javac
       |
       v
HelloWorld.class
       |
       v
       JVM
       |
       v
 Interpreter / JIT Compiler
       |
       v
 Machine Code Execution
```

### Important Java Components

| Component | Responsibility |
|---|---|
| javac | Compiles Java source code into bytecode |
| Bytecode | Platform-independent instruction format |
| ClassLoader | Loads classes into the JVM |
| Bytecode Verifier | Checks bytecode validity and safety |
| Interpreter | Executes bytecode instructions |
| JIT Compiler | Compiles frequently executed code into native machine code |
| Garbage Collector | Reclaims eligible unused heap memory |

**Interview Tip:** Java bytecode is platform-independent, but JVM implementations are platform-specific. This enables Java's write-once, run-anywhere model.

---

## 3. Runtime Environments

A runtime environment provides the necessary infrastructure to execute a program.

It manages program execution, memory, libraries, and interactions with the operating system.

### Responsibilities of a Runtime Environment

- Loading application code.
- Managing memory allocation.
- Managing object lifecycles.
- Executing program instructions.
- Providing standard libraries.
- Handling exceptions.
- Managing threads.
- Supporting security and runtime checks.

### Java Runtime Environment

The Java Runtime Environment (JRE) traditionally refers to the JVM and supporting runtime libraries required to run Java applications.

### Java Virtual Machine (JVM)

JVM is an abstract machine that executes Java bytecode.

**Major JVM Components:**

```text
                 JVM
                  |
      +-----------+-----------+
      |                       |
      v                       v
 Class Loader             Runtime Data Areas
      |                       |
      v                       |
 Bytecode Verifier           +-- Heap
      |                       +-- Stack
      v                       +-- Method Area
 Execution Engine             +-- PC Register
      |                       +-- Native Method Stack
      |
      +-- Interpreter
      |
      +-- JIT Compiler
      |
      +-- Garbage Collector
```

### JVM Memory Areas

| Memory Area | Purpose |
|---|---|
| Heap | Stores objects and arrays |
| Java Stack | Stores method frames and local variables |
| Method Area | Stores class-level structures and runtime metadata |
| PC Register | Tracks the current JVM instruction for each thread |
| Native Method Stack | Supports native method execution |

### JVM vs JRE vs JDK

| Component | Description |
|---|---|
| JVM | Executes Java bytecode |
| JRE | Runtime environment containing JVM and supporting libraries |
| JDK | Development kit containing compiler, tools, and runtime components |

**Note:** Modern Java distributions may not package a separate traditional JRE. A custom runtime image can be created using tools such as `jlink`.

### Other Runtime Environments

| Runtime | Programming Language |
|---|---|
| JVM | Java, Kotlin, Scala |
| CLR | C#, F#, VB.NET |
| Node.js | JavaScript, TypeScript after transpilation |
| CPython Runtime | Python |
| Browser JavaScript Engine | JavaScript |

**Interview Tip:** JVM is responsible for executing Java bytecode, whereas JDK provides development tools required to build Java applications.

---

## 4. Static vs Dynamic Typing

Typing determines how programming languages associate types with variables, expressions, and values.

### Static Typing

In statically typed languages, type checking is primarily performed before program execution.

**Characteristics:**

- Variables have declared or inferred types.
- Many type errors are detected during compilation.
- Refactoring tools can use type information.
- Type constraints are generally checked before execution.

**Java Example:**

```java
public class StaticTypingExample {

    public static void main(String[] args) {

        int age = 25;

        String name = "Sumit";

        // Compilation error
        // age = "Twenty Five";
    }
}
```

The compiler prevents assigning a String value to an integer variable.

### Dynamic Typing

In dynamically typed languages, types are associated with runtime values, and type checking is generally performed during execution.

**Python Example:**

```python
value = 100

print(type(value))

value = "Hello"

print(type(value))
```

The same variable name can refer to values of different types at different points during execution.

### Static vs Dynamic Typing

| Feature | Static Typing | Dynamic Typing |
|---|---|---|
| Type checking | Primarily before execution | Primarily at runtime |
| Variable types | Declared or inferred | Associated with runtime values |
| Error detection | Many errors detected early | Some errors appear during execution |
| Flexibility | More constrained | More flexible |
| Refactoring | Often easier with type information | May require additional testing |
| Examples | Java, C++, Go | Python, Ruby, JavaScript |

### Type Inference

Type inference means the compiler determines a variable's type from its assigned value or surrounding context.

**Java Example:**

```java
public class TypeInferenceExample {

    public static void main(String[] args) {

        var name = "Java";

        var age = 25;

        System.out.println(name);
        System.out.println(age);
    }
}
```

Java's `var` is still statically typed. The compiler infers the type during compilation.

**Interview Tip:** Static typing does not necessarily mean every variable must have an explicitly written type. Java supports type inference while remaining statically typed.

---

## 5. Strong vs Weak Typing

Strong and weak typing describe how a language handles operations between different types.

There is no universally accepted formal boundary between strong and weak typing. The terms are often used to describe the strictness of type conversions and operations.

### Strong Typing

A strongly typed language generally enforces type constraints and does not freely allow incompatible operations without explicit conversion.

**Java Example:**

```java
public class StrongTypingExample {

    public static void main(String[] args) {

        int number = 10;

        // Compilation error
        // String result = number;

        String result = String.valueOf(number);

        System.out.println(result);
    }
}
```

An explicit conversion is required to convert an integer into a String.

### Weak Typing

A weakly typed language may allow more implicit type conversions between values.

**JavaScript Example:**

```javascript
let result = "10" + 5;

console.log(result);
```

Output:

```text
105
```

JavaScript converts the number into a string during the addition operation.

Another example:

```javascript
console.log("10" - 5);
```

Output:

```text
5
```

Here, JavaScript converts the string into a number.

### Strong vs Weak Typing

| Feature | Strong Typing | Weak Typing |
|---|---|---|
| Type enforcement | Generally stricter | Generally more permissive |
| Implicit conversions | More restricted | Often more permissive |
| Type errors | Often detected or rejected | May allow unexpected conversions |
| Predictability | Generally higher | Depends on conversion rules |
| Examples | Java, Python | C is often described as comparatively weakly typed; JavaScript is also commonly described as weakly typed |

### Important Difference

Static vs dynamic typing and strong vs weak typing are different concepts.

- Static vs dynamic typing describes when type checking occurs.
- Strong vs weak typing describes how strictly type rules are enforced.

A language can be dynamically typed and strongly typed.

For example, Python performs type checking at runtime but generally does not allow arbitrary operations between incompatible types.

**Interview Tip:** Python is dynamically and strongly typed, while Java is statically and strongly typed.

---

## 6. Garbage Collection Fundamentals

Garbage Collection (GC) is an automatic memory management mechanism that identifies and reclaims memory occupied by objects that are no longer reachable by an application.

In Java, garbage collection primarily manages objects allocated in the heap.

### Why Garbage Collection Is Required

During application execution:

1. Objects are created.
2. Objects consume heap memory.
3. Some objects become unreachable.
4. Garbage Collector identifies eligible objects.
5. Memory occupied by eligible objects can be reclaimed.

Without effective memory management, applications may experience excessive memory consumption and eventually an `OutOfMemoryError`.

### Java Heap Structure

The traditional generational heap model divides the heap into:

```text
                  Java Heap
                      |
          +-----------+-----------+
          |                       |
          v                       v
      Young Generation       Old Generation
          |                       |
      +---+---+                   |
      |       |                   |
      v       v                   |
    Eden   Survivor               |
             S0/S1                |
          |                       |
          +-----------+-----------+
                      |
                      v
               Object Promotion
```

**Young Generation:**

- Newly created objects are generally allocated here.
- Short-lived objects are collected frequently.
- Objects surviving collections may be promoted.

**Old Generation:**

- Stores longer-lived objects.
- Collection behavior depends on the selected garbage collector.

**Note:** Heap organization and collection behavior vary by garbage collector. G1, ZGC, and other collectors do not all follow exactly the same implementation strategy.

### How Garbage Collection Works

**1. Object Allocation**

Objects are created using the `new` keyword.

```java
Employee employee = new Employee();
```

**2. Object Becomes Unreachable**

When no reachable reference can access an object, it becomes eligible for garbage collection.

```java
Employee employee = new Employee();

employee = null;
```

**3. Garbage Collection**

The JVM identifies eligible objects and reclaims their memory according to the garbage collector's strategy.

### Important Garbage Collection Algorithms

| Algorithm | Description |
|---|---|
| Mark-Sweep | Marks reachable objects and reclaims unmarked objects |
| Mark-Compact | Marks reachable objects and compacts memory |
| Copying | Copies live objects into another memory region |
| Generational GC | Uses different collection strategies based on object lifetime |
| Concurrent Collection | Performs some GC work concurrently with application threads |

### Common Java Garbage Collectors

| Garbage Collector | Description |
|---|---|
| Serial GC | Uses a single thread for garbage collection |
| Parallel GC | Uses multiple threads for garbage collection |
| G1 GC | Region-based collector designed to balance throughput and pause times |
| ZGC | Low-latency garbage collector |
| Shenandoah GC | Low-pause garbage collector using concurrent operations |

### Important GC Concepts

**Reachability**

An object is considered reachable if it can be accessed through a chain of references from GC roots.

Common GC roots include:

- Active thread stack references.
- Static references.
- JNI references.
- Other JVM-managed roots.

**Memory Leak**

A memory leak occurs when an application unnecessarily retains references to objects that are no longer required.

Even though Java has garbage collection, memory leaks are still possible.

Example:

```java
import java.util.ArrayList;
import java.util.List;

public class MemoryLeakExample {

    private static final List<byte[]> CACHE =
            new ArrayList<>();

    public static void main(String[] args) {

        while (true) {
            CACHE.add(new byte[1024 * 1024]);
        }
    }
}
```

The static list continuously retains references to allocated arrays, preventing them from becoming eligible for garbage collection.

### Important Interview Questions

**Q1. Can we force garbage collection?**

No. `System.gc()` only requests garbage collection. The JVM is not required to execute it immediately.

**Q2. Does setting an object reference to null guarantee garbage collection?**

No. It only removes that particular reference. The object becomes eligible for garbage collection only if no other reachable references remain.

**Q3. Can Java applications have memory leaks?**

Yes. Memory leaks occur when unnecessary references prevent objects from being collected.

**Q4. What is Stop-The-World?**

Stop-The-World refers to a period when application threads are paused to allow certain JVM operations, including some garbage collection phases.

**Q5. What is GC tuning?**

GC tuning involves adjusting JVM memory configuration and garbage collector settings to achieve suitable throughput, memory utilization, and pause-time behavior.

---

## 7. Object-Oriented Programming (OOP) Principles

Object-Oriented Programming is a programming paradigm that organizes software around objects containing state and behavior.

An object is an instance of a class.

### Main OOP Concepts

1. Encapsulation.
2. Abstraction.
3. Inheritance.
4. Polymorphism.

### 7.1 Encapsulation

Encapsulation means combining data and related methods within a class while controlling access to internal state.

**Java Example:**

```java
public class BankAccount {

    private double balance;

    public void deposit(double amount) {

        if (amount > 0) {
            balance += amount;
        }
    }

    public double getBalance() {
        return balance;
    }
}
```

**Advantages:**

- Protects internal state.
- Provides controlled access.
- Improves maintainability.
- Prevents invalid modifications.

### 7.2 Abstraction

Abstraction means exposing essential functionality while hiding implementation details.

**Java Example:**

```java
interface PaymentService {

    void pay(double amount);
}

class UpiPaymentService implements PaymentService {

    @Override
    public void pay(double amount) {

        System.out.println(
                "Processing UPI payment: " + amount
        );
    }
}
```

The consumer interacts with the `PaymentService` interface without needing to understand its internal implementation.

**Advantages:**

- Reduces complexity.
- Separates implementation from usage.
- Improves extensibility.
- Supports loose coupling.

### 7.3 Inheritance

Inheritance allows one class to acquire properties and behavior from another class.

**Java Example:**

```java
class Employee {

    void work() {
        System.out.println("Employee is working");
    }
}

class Developer extends Employee {

    void writeCode() {
        System.out.println("Developer is writing code");
    }
}
```

**Advantages:**

- Promotes code reuse.
- Supports hierarchical relationships.
- Reduces duplicated implementation.

**Disadvantages:**

- Can introduce tight coupling.
- Deep inheritance hierarchies become difficult to maintain.
- Changes in parent classes can affect child classes.

### 7.4 Polymorphism

Polymorphism means one interface or method can represent different behaviors depending on the object or arguments involved.

There are two commonly discussed forms in Java.

**Compile-Time Polymorphism: Method Overloading**

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
}
```

The compiler determines which method to call based on the arguments.

**Runtime Polymorphism: Method Overriding**

```java
class Animal {

    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog barks");
    }
}

public class Main {

    public static void main(String[] args) {

        Animal animal = new Dog();

        animal.sound();
    }
}
```

Output:

```text
Dog barks
```

The JVM uses the actual object's overridden implementation during method dispatch.

### OOP Principles Summary

| Principle | Meaning | Benefit |
|---|---|---|
| Encapsulation | Protect internal state | Data protection |
| Abstraction | Hide implementation details | Reduced complexity |
| Inheritance | Reuse behavior through class hierarchy | Code reuse |
| Polymorphism | Different implementations through a common type | Flexibility |

**Interview Tip:** Prefer composition over inheritance when the relationship does not represent a genuine "is-a" relationship.

---

## 8. Functional Programming Fundamentals

Functional Programming is a programming paradigm that emphasizes functions, immutable data, declarative operations, and reduced side effects.

Instead of focusing mainly on changing object state, functional programming focuses on transforming data through functions.

### Core Principles

**1. Pure Functions**

A pure function:

- Produces the same output for the same input.
- Does not modify external state.
- Does not cause observable side effects.

Example:

```java
public class PureFunctionExample {

    static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {

        System.out.println(add(10, 20));
    }
}
```

**2. Immutability**

Data is not modified after creation. Instead, new values or objects are created.

**3. First-Class Functions**

Functions can be passed as arguments, stored in variables, and returned from other functions where supported by the language.

**4. Higher-Order Functions**

A higher-order function accepts another function as an argument or returns a function.

**5. Declarative Programming**

Describes what result is required instead of specifying every execution step.

### Functional Programming in Java

Java supports functional programming features through:

- Lambda expressions.
- Functional interfaces.
- Method references.
- Stream API.
- Optional.
- Immutable objects.

### Lambda Expression

```java
import java.util.Arrays;
import java.util.List;

public class LambdaExample {

    public static void main(String[] args) {

        List<String> names =
                Arrays.asList("Java", "Python", "Go");

        names.forEach(name ->
                System.out.println(name)
        );
    }
}
```

### Stream API

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

public class StreamExample {

    public static void main(String[] args) {

        List<Integer> numbers =
                Arrays.asList(1, 2, 3, 4, 5, 6);

        List<Integer> result =
                numbers.stream()
                        .filter(n -> n % 2 == 0)
                        .map(n -> n * n)
                        .collect(Collectors.toList());

        System.out.println(result);
    }
}
```

Output:

```text
[4, 16, 36]
```

**Execution flow:**

1. `stream()` creates a stream.
2. `filter()` selects even numbers.
3. `map()` squares each selected number.
4. `collect()` gathers the results into a list.

### Functional vs Object-Oriented Programming

| Feature | Functional Programming | Object-Oriented Programming |
|---|---|---|
| Main focus | Functions and transformations | Objects and behavior |
| State | Emphasizes immutable state | Can use mutable state |
| Data handling | Transforms data | Encapsulates data in objects |
| Side effects | Minimizes side effects | May use side effects |
| Reusability | Function composition | Composition and inheritance |
| Examples | Haskell, functional Java style | Java, C# |

**Interview Tip:** Java supports both object-oriented and functional programming. In real applications, both approaches can be combined.

---

## 9. Software Design Principles

Software design principles are guidelines that help developers build maintainable, extensible, reusable, and understandable software.

### Important Design Principles

**1. Separation of Concerns**

Each module should have a clearly defined responsibility.

Example:

- Controller handles HTTP requests.
- Service contains business logic.
- Repository handles database operations.

**2. Encapsulation**

Internal implementation details should be hidden behind well-defined interfaces.

**3. Abstraction**

Expose necessary functionality while hiding unnecessary implementation details.

**4. Composition Over Inheritance**

Build functionality by combining objects instead of creating deep inheritance hierarchies.

**5. Program to an Interface**

Depend on abstractions rather than concrete implementations.

**6. Loose Coupling**

Reduce dependencies between modules.

**7. High Cohesion**

Keep related functionality together within a module.

**8. Fail Fast**

Detect invalid conditions early rather than allowing errors to propagate.

**9. Principle of Least Knowledge**

A module should interact only with objects it directly needs. This is commonly associated with the Law of Demeter.

### Example: Dependency Inversion Through Interface

```java
interface NotificationService {

    void send(String message);
}

class EmailNotificationService
        implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class OrderService {

    private final NotificationService notificationService;

    OrderService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void placeOrder() {

        System.out.println("Order placed");

        notificationService.send(
                "Your order has been placed"
        );
    }
}
```

The `OrderService` depends on an abstraction instead of directly depending on `EmailNotificationService`.

Another implementation, such as SMS or push notification, can be introduced without changing the high-level order service.

---

## 10. SOLID Principles

SOLID is a collection of five object-oriented design principles that help developers create maintainable and extensible software.

SOLID stands for:

- S - Single Responsibility Principle.
- O - Open/Closed Principle.
- L - Liskov Substitution Principle.
- I - Interface Segregation Principle.
- D - Dependency Inversion Principle.

### 10.1 Single Responsibility Principle (SRP)

A class should have one primary responsibility and one reason to change.

**Bad Design:**

```java
class EmployeeService {

    void saveEmployee() {
        // Database logic
    }

    void generateReport() {
        // Report generation logic
    }

    void sendEmail() {
        // Email logic
    }
}
```

The class handles multiple unrelated responsibilities.

**Improved Design:**

```java
class EmployeeRepository {

    void saveEmployee() {
        // Database logic
    }
}

class EmployeeReportService {

    void generateReport() {
        // Report generation logic
    }
}

class EmailService {

    void sendEmail() {
        // Email logic
    }
}
```

**Benefits:**

- Easier maintenance.
- Better testability.
- Reduced coupling.
- Clear responsibilities.

### 10.2 Open/Closed Principle (OCP)

Software entities should be open for extension but closed for modification.

New functionality should preferably be added through new implementations instead of repeatedly modifying existing stable code.

**Bad Design:**

```java
class PaymentService {

    void processPayment(String type) {

        if (type.equals("UPI")) {
            System.out.println("UPI Payment");
        } else if (type.equals("CARD")) {
            System.out.println("Card Payment");
        }
    }
}
```

Adding another payment type requires modifying the existing class.

**Improved Design:**

```java
interface Payment {

    void process();
}

class UpiPayment implements Payment {

    public void process() {
        System.out.println("UPI Payment");
    }
}

class CardPayment implements Payment {

    public void process() {
        System.out.println("Card Payment");
    }
}

class PaymentService {

    void processPayment(Payment payment) {
        payment.process();
    }
}
```

A new payment implementation can be added without changing the existing `PaymentService`.

### 10.3 Liskov Substitution Principle (LSP)

Objects of a parent type should be replaceable with objects of its child types without breaking the correctness of the application.

**Problem Example:**

```java
class Bird {

    void fly() {
        System.out.println("Flying");
    }
}

class Penguin extends Bird {

    @Override
    void fly() {
        throw new UnsupportedOperationException(
                "Penguins cannot fly"
        );
    }
}
```

Penguin violates the expected behavior of the parent abstraction.

**Improved Design:**

```java
interface Bird {
    void eat();
}

interface FlyingBird extends Bird {
    void fly();
}

class Eagle implements FlyingBird {

    public void eat() {
        System.out.println("Eagle eating");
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

The design separates flying behavior from general bird behavior.

### 10.4 Interface Segregation Principle (ISP)

Clients should not be forced to depend on methods they do not use.

Prefer smaller, focused interfaces instead of large interfaces containing unrelated methods.

**Bad Design:**

```java
interface Machine {

    void print();

    void scan();

    void fax();
}
```

A simple printer may not support scanning or faxing.

**Improved Design:**

```java
interface Printer {
    void print();
}

interface Scanner {
    void scan();
}

interface Fax {
    void fax();
}

class SimplePrinter implements Printer {

    public void print() {
        System.out.println("Printing");
    }
}
```

### 10.5 Dependency Inversion Principle (DIP)

High-level modules should not depend directly on low-level modules. Both should depend on abstractions.

Abstractions should not depend on implementation details. Implementation details should depend on abstractions.

**Bad Design:**

```java
class EmailService {

    void sendEmail() {
        System.out.println("Sending email");
    }
}

class OrderService {

    private final EmailService emailService =
            new EmailService();

    void placeOrder() {
        emailService.sendEmail();
    }
}
```

`OrderService` is tightly coupled to `EmailService`.

**Improved Design:**

```java
interface NotificationService {

    void sendNotification();
}

class EmailService implements NotificationService {

    public void sendNotification() {
        System.out.println("Email notification");
    }
}

class SmsService implements NotificationService {

    public void sendNotification() {
        System.out.println("SMS notification");
    }
}

class OrderService {

    private final NotificationService notificationService;

    OrderService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    void placeOrder() {
        notificationService.sendNotification();
    }
}
```

Now the high-level module depends on an abstraction.

### SOLID Summary

| Principle | Meaning | Main Benefit |
|---|---|---|
| SRP | One primary responsibility | Maintainability |
| OCP | Open for extension, closed for modification | Extensibility |
| LSP | Child types must preserve parent contracts | Correct inheritance |
| ISP | Prefer smaller, focused interfaces | Reduced unnecessary dependencies |
| DIP | Depend on abstractions | Loose coupling |

### SOLID in Spring Boot

| SOLID Principle | Spring Boot Example |
|---|---|
| SRP | Separate Controller, Service, Repository |
| OCP | Add payment implementations through interfaces |
| LSP | Ensure service implementations follow interface contracts |
| ISP | Create focused service interfaces |
| DIP | Use constructor injection and interface-based dependencies |

**Interview Tip:** SOLID principles are design guidelines, not strict rules that must be applied mechanically. Apply them when they improve maintainability and reduce unnecessary complexity.

---

## 11. DRY, KISS and YAGNI

These are three important software engineering principles.

### 11.1 DRY - Don't Repeat Yourself

DRY means avoiding duplication of knowledge or business logic within a software system.

**Bad Design:**

```java
class OrderService {

    double calculateDiscount(double amount) {
        return amount * 0.10;
    }
}

class InvoiceService {

    double calculateDiscount(double amount) {
        return amount * 0.10;
    }
}
```

The same business logic is duplicated.

**Improved Design:**

```java
class DiscountCalculator {

    double calculateDiscount(double amount) {
        return amount * 0.10;
    }
}
```

Both services can reuse the same implementation.

**Benefits:**

- Reduces duplication.
- Simplifies maintenance.
- Prevents inconsistent business rules.
- Improves reusability.

### 11.2 KISS - Keep It Simple, Stupid

KISS means designing systems and solutions as simply as possible without unnecessary complexity.

**Bad Design:**

Creating multiple abstraction layers, interfaces, factories, and classes for a simple operation that does not require them.

**Improved Design:**

Use straightforward code and introduce additional abstraction only when it provides meaningful value.

**Benefits:**

- Easier understanding.
- Faster development.
- Easier debugging.
- Lower maintenance cost.

### 11.3 YAGNI - You Aren't Gonna Need It

YAGNI means developers should not implement features until they are actually required.

Avoid building hypothetical functionality based on uncertain future requirements.

**Bad Design:**

An application currently supports email notifications, but developers implement email, SMS, WhatsApp, push notifications, and multiple configurable delivery engines without any requirement for them.

**Improved Design:**

Implement the required email notification functionality first. Extend the design when additional notification requirements become real.

**Benefits:**

- Reduces overengineering.
- Saves development time.
- Keeps the codebase simple.
- Avoids unnecessary maintenance.

### DRY vs KISS vs YAGNI

| Principle | Main Focus | Avoid |
|---|---|---|
| DRY | Reuse knowledge and logic | Duplication |
| KISS | Keep solutions simple | Unnecessary complexity |
| YAGNI | Implement current requirements | Unnecessary future features |

**Important:** DRY does not mean eliminating every repeated line of code. Two similar implementations may represent different business rules and should not always be combined.

---

## 12. Coupling and Cohesion

Coupling and cohesion are important software design concepts used to evaluate the quality of module organization.

### Coupling

Coupling measures the degree of dependency between different modules or components.

**High Coupling:**

- Modules depend heavily on each other.
- Changes in one module can affect others.
- Testing becomes difficult.
- Reusability decreases.

**Low Coupling:**

- Modules have fewer dependencies.
- Components can evolve independently.
- Testing becomes easier.
- Maintainability improves.

**Example of High Coupling:**

```java
class OrderService {

    private final MySqlOrderRepository repository =
            new MySqlOrderRepository();

    void saveOrder() {
        repository.save();
    }
}
```

`OrderService` directly depends on a concrete database implementation.

**Example of Low Coupling:**

```java
interface OrderRepository {

    void save();
}

class MySqlOrderRepository implements OrderRepository {

    public void save() {
        System.out.println("Saving order");
    }
}

class OrderService {

    private final OrderRepository repository;

    OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    void saveOrder() {
        repository.save();
    }
}
```

Now `OrderService` depends on an abstraction.

### Cohesion

Cohesion measures how closely related the responsibilities of a module or class are.

**High Cohesion:**

- A class performs closely related tasks.
- Responsibilities are clearly defined.
- Changes are localized.
- Code is easier to understand and test.

**Low Cohesion:**

- A class performs unrelated tasks.
- Responsibilities are mixed.
- Maintenance becomes difficult.
- Testing becomes more complicated.

**Example of Low Cohesion:**

```java
class EmployeeService {

    void saveEmployee() {
        // Database operation
    }

    void sendEmail() {
        // Email operation
    }

    void generatePdf() {
        // PDF generation
    }
}
```

**Example of High Cohesion:**

```java
class EmployeeService {

    void createEmployee() {
        // Employee business logic
    }

    void updateEmployee() {
        // Employee business logic
    }

    void deleteEmployee() {
        // Employee business logic
    }
}
```

### Coupling vs Cohesion

| Feature | Coupling | Cohesion |
|---|---|---|
| Meaning | Dependency between modules | Relatedness of responsibilities within a module |
| Desired level | Low | High |
| Focus | Relationships between components | Responsibilities inside a component |
| High level | Often undesirable | Generally desirable |
| Benefit | Independent modules | Focused modules |

**Interview Tip:** Good software design aims for low coupling and high cohesion.

---

## 13. Immutability

Immutability means that an object's state cannot be changed after its creation.

Once an immutable object is created, its internal state remains constant.

### Why Is Immutability Important?

- Makes objects easier to reason about.
- Reduces accidental modifications.
- Improves thread safety.
- Simplifies concurrent programming.
- Makes objects suitable for sharing.
- Helps create predictable application behavior.

### Creating an Immutable Class in Java

```java
public final class Employee {

    private final String name;
    private final int age;

    public Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public int getAge() {
        return age;
    }
}
```

### Characteristics of an Immutable Class

1. Declare the class as `final` to prevent subclassing.
2. Make fields `private`.
3. Make fields `final`.
4. Initialize fields through the constructor.
5. Do not provide setter methods.
6. Do not expose mutable internal objects directly.
7. Use defensive copies for mutable fields.

### Mutable vs Immutable Example

**Mutable Example:**

```java
class Employee {

    private String name;

    public Employee(String name) {
        this.name = name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

The object's state can change after creation.

**Immutable Example:**

```java
final class Employee {

    private final String name;

    public Employee(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

The object's state cannot be modified after creation.

### Defensive Copying

Making a field final does not automatically make the referenced object immutable.

Consider this example:

```java
import java.util.ArrayList;
import java.util.List;

final class Department {

    private final List<String> employees;

    Department(List<String> employees) {
        this.employees = new ArrayList<>(employees);
    }

    public List<String> getEmployees() {
        return new ArrayList<>(employees);
    }
}
```

The constructor creates a defensive copy, and the getter returns another copy.

This prevents external code from directly modifying the internal list.

### Immutable Classes in Java

Examples include:

- String.
- Integer.
- Long.
- Boolean.
- BigDecimal.
- LocalDate.
- LocalDateTime.

### String Immutability

```java
public class StringExample {

    public static void main(String[] args) {

        String name = "Java";

        name.concat(" Programming");

        System.out.println(name);
    }
}
```

Output:

```text
Java
```

The `concat()` method creates a new String instead of modifying the existing String.

To retain the new value:

```java
name = name.concat(" Programming");
```

### Mutable vs Immutable Objects

| Feature | Mutable | Immutable |
|---|---|---|
| State | Can change | Cannot change after creation |
| Modification | Updates existing object | Creates a new object or value |
| Thread safety | Requires appropriate coordination | Easier to share safely |
| Memory | May avoid repeated object creation | May create additional objects |
| Examples | StringBuilder, ArrayList | String, Integer, LocalDate |

### Records in Java

Java records provide a concise way to define data-carrier classes.

```java
public record Employee(
        String name,
        int age
) {
}
```

Records provide final component fields and accessor methods.

**Important:** Records are only shallowly immutable. If a record contains a mutable object, that object's internal state may still change unless defensive copying or immutable types are used.

### Immutability and Thread Safety

Immutable objects are naturally safe to share across multiple threads after proper publication because their state cannot be modified.

However, immutability alone does not guarantee that every operation involving an object or surrounding system is thread-safe.

---

# 14. Real-World Application in Spring Boot Microservices

Consider an enterprise application that manages customers, payments, orders, and notifications.

Good software engineering principles help organize the application.

### Example Architecture

```text
                 Client
                   |
                   v
             REST Controller
                   |
                   v
              Order Service
                   |
          +--------+--------+
          |                 |
          v                 v
    Order Repository   Payment Service
          |                 |
          v                 v
      PostgreSQL       Payment Gateway
                            |
                            v
                      Notification
                         Service
```

### Applying Software Engineering Fundamentals

| Concept | Practical Application |
|---|---|
| Compiler | Compile Java source into bytecode |
| Runtime Environment | JVM executes application code |
| Static Typing | Java validates types during compilation |
| Strong Typing | Prevent incompatible operations |
| Garbage Collection | Reclaim eligible heap objects |
| Encapsulation | Protect entity and business state |
| Abstraction | Define service interfaces |
| Inheritance | Reuse suitable common behavior |
| Polymorphism | Support multiple payment implementations |
| Functional Programming | Transform data using Stream API |
| SOLID | Organize services around responsibilities and abstractions |
| DRY | Reuse common business logic |
| KISS | Avoid unnecessary architectural complexity |
| YAGNI | Implement only required functionality |
| Low Coupling | Depend on interfaces rather than concrete classes |
| High Cohesion | Keep related business logic together |
| Immutability | Use immutable DTOs and configuration objects where appropriate |

---

# 15. Common SDE-2 Interview Questions

### Q1. What is the difference between a compiler and an interpreter?

A compiler translates source code into another representation before execution, while an interpreter executes instructions through a runtime. Many modern language implementations combine both approaches.

### Q2. Is Java compiled or interpreted?

Java source code is compiled into bytecode using `javac`. The JVM executes the bytecode using interpretation and JIT compilation.

### Q3. What is the difference between JVM, JRE, and JDK?

- JVM executes bytecode.
- JRE traditionally provides the JVM and runtime libraries.
- JDK provides development tools, including the Java compiler, along with runtime components.

### Q4. Is Java statically or dynamically typed?

Java is statically typed because type checking is primarily performed during compilation.

### Q5. Is Python strongly typed or weakly typed?

Python is dynamically and strongly typed. Type checking occurs at runtime, and incompatible operations are generally rejected.

### Q6. Can Java have memory leaks despite garbage collection?

Yes. Objects that are no longer logically required may remain reachable through references, preventing garbage collection.

### Q7. What are GC roots?

GC roots are references from which the garbage collector determines object reachability. Examples include active thread stacks, static references, and JNI references.

### Q8. What is the difference between stack and heap memory?

| Stack | Heap |
|---|---|
| Stores method frames and local variables | Stores objects and arrays |
| Each thread has its own Java stack | Shared among application threads |
| Managed through method invocation and return | Managed by garbage collection |
| Typically smaller per thread | Typically much larger |

### Q9. What are the four pillars of OOP?

Encapsulation, abstraction, inheritance, and polymorphism.

### Q10. What is the difference between abstraction and encapsulation?

Abstraction hides implementation complexity and exposes essential functionality. Encapsulation combines data and behavior while controlling access to internal state.

### Q11. What is the difference between method overloading and overriding?

Overloading uses the same method name with different parameter lists. Overriding provides a subclass implementation of an inherited method.

### Q12. What is the difference between inheritance and composition?

Inheritance represents an "is-a" relationship, whereas composition represents a "has-a" relationship. Composition often provides more flexibility and less coupling.

### Q13. What is a pure function?

A pure function returns the same result for the same inputs and does not produce observable side effects.

### Q14. Can Java support functional programming?

Yes. Java supports functional programming through lambda expressions, functional interfaces, method references, and Stream API.

### Q15. What is the Single Responsibility Principle?

A class should have one primary responsibility and one reason to change.

### Q16. Explain the Open/Closed Principle with an example.

A system should allow new functionality through extension without requiring modification of existing stable code. Payment interfaces with separate UPI and card implementations are an example.

### Q17. What is the Liskov Substitution Principle?

A child implementation should be usable wherever its parent abstraction is expected without breaking correctness or expected behavior.

### Q18. What is the difference between DRY and KISS?

DRY focuses on avoiding duplicated knowledge and logic. KISS focuses on keeping implementations simple.

### Q19. What is YAGNI?

YAGNI means implementing functionality when it is required rather than building speculative features for uncertain future needs.

### Q20. What is the difference between coupling and cohesion?

Coupling measures dependencies between modules. Cohesion measures how closely related the responsibilities within a module are. Good design generally aims for low coupling and high cohesion.

### Q21. Why are immutable objects useful in multithreaded applications?

Their state cannot change after creation, which reduces synchronization requirements and makes sharing objects across threads easier.

### Q22. Is String immutable in Java?

Yes. String objects cannot be modified after creation. Operations such as `concat()` return new String objects.

### Q23. Is a Java record immutable?

Records have final component fields, but they are only shallowly immutable. Mutable objects referenced by their components can still change.

### Q24. What is dependency injection?

Dependency Injection is a technique in which an object's dependencies are provided externally rather than created directly inside the object.

Spring supports dependency injection through constructor injection, setter injection, and field injection. Constructor injection is generally preferred for mandatory dependencies.

### Q25. Why is composition often preferred over inheritance?

Composition reduces tight coupling to class hierarchies, makes behavior easier to replace, and allows functionality to be combined more flexibly.

---

# 16. Important Takeaways

| Topic | Key Concept |
|---|---|
| Compiler | Translates source code before execution |
| Interpreter | Executes program instructions through a runtime |
| Source to Executable | Compilation, assembly, linking, and execution |
| Runtime Environment | Provides infrastructure for program execution |
| Static Typing | Type checking primarily before execution |
| Dynamic Typing | Type checking primarily at runtime |
| Strong Typing | Enforces stricter type rules |
| Weak Typing | Often permits more implicit conversions |
| Garbage Collection | Automatically reclaims eligible memory |
| OOP | Organizes software around objects |
| Encapsulation | Protects internal state |
| Abstraction | Hides implementation details |
| Inheritance | Reuses behavior through class hierarchies |
| Polymorphism | Supports multiple implementations |
| Functional Programming | Emphasizes functions and transformations |
| SOLID | Five object-oriented design principles |
| DRY | Avoid duplicated knowledge |
| KISS | Keep implementations simple |
| YAGNI | Avoid unnecessary features |
| Coupling | Dependency between modules |
| Cohesion | Relatedness of responsibilities |
| Immutability | Object state cannot change after creation |

## 17. SDE-2 Preparation: Topics to Focus On

For Java Full Stack and backend interviews, prioritize these areas:

1. JVM architecture and Java compilation process.
2. JVM memory areas: Heap, Stack, and Method Area.
3. Garbage Collection algorithms and G1 GC fundamentals.
4. Memory leaks and `OutOfMemoryError`.
5. Static typing, dynamic typing, and type inference.
6. OOP principles with practical Java examples.
7. Functional interfaces, lambda expressions, and Stream API.
8. SOLID principles with Spring Boot examples.
9. Dependency Injection and Inversion of Control.
10. Coupling, cohesion, and composition over inheritance.
11. Immutability and defensive copying.
12. DRY, KISS, and YAGNI in real-world application design.