# 2.1 Core Java

## 1. Java Architecture and Platform Independence

Java is a high-level, object-oriented, class-based programming language designed to be platform-independent, secure, robust, and suitable for building enterprise applications.

Java follows the principle:

**Write Once, Run Anywhere (WORA).**

This means Java source code can be compiled into platform-independent bytecode, which can run on any operating system that has a compatible JVM.

### Java Architecture

Java architecture consists of the following major components:

1. Java Development Kit (JDK).
2. Java Runtime Environment (JRE).
3. Java Virtual Machine (JVM).
4. Java Compiler.
5. Java Bytecode.
6. Java ClassLoader.
7. Execution Engine.
8. Java Runtime Memory Areas.

### Java Execution Architecture

```text
              Java Source Code
                Hello.java
                    |
                    v
              Java Compiler
                 javac
                    |
                    v
              Java Bytecode
                Hello.class
                    |
                    v
              Class Loader
                    |
                    v
             Bytecode Verifier
                    |
                    v
              JVM Execution
                    |
          +---------+---------+
          |                   |
          v                   v
      Interpreter          JIT Compiler
          |                   |
          +---------+---------+
                    |
                    v
              Native Machine
                  Code
                    |
                    v
               Operating
                 System
```

### How Java Achieves Platform Independence

Java achieves platform independence through bytecode and the JVM.

**Step 1: Write Java Source Code**

```java
public class HelloWorld {

    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

**Step 2: Compile Java Code**

```bash
javac HelloWorld.java
```

The compiler generates:

```text
HelloWorld.class
```

The `.class` file contains Java bytecode.

**Step 3: Execute Bytecode**

```bash
java HelloWorld
```

The JVM loads and executes the bytecode.

**Step 4: Platform-Specific Execution**

Different operating systems have their own JVM implementations.

For example:

- Windows JVM executes Java bytecode on Windows.
- Linux JVM executes Java bytecode on Linux.
- macOS JVM executes Java bytecode on macOS.

The same compatible bytecode can run across these platforms without recompiling the Java source code.

### Why Is Java Platform Independent?

- Java compiler generates platform-independent bytecode.
- JVM provides platform-specific execution.
- Java standard libraries provide common APIs.
- JVM handles interactions with the underlying operating system.

### Important Point

Java is platform-independent at the bytecode level, but JVM implementations are platform-dependent.

Also, applications using native libraries, operating-system-specific paths, or platform-specific dependencies may require additional adjustments.

### Advantages of Java Architecture

- Platform independence.
- Automatic memory management.
- Built-in multithreading support.
- Strong type checking.
- Exception handling.
- Security mechanisms.
- Rich standard libraries.
- JIT compilation and runtime optimization.

**Interview Tip:** Java achieves platform independence because the compiler generates bytecode instead of directly generating machine code for a specific operating system. The JVM executes that bytecode on the target platform.

---

## 2. JDK vs JRE vs JVM

JDK, JRE, and JVM are three important components of the Java ecosystem.

### 2.1 JVM - Java Virtual Machine

JVM is an abstract machine responsible for executing Java bytecode.

It provides the runtime environment required to execute Java applications.

**Responsibilities:**

- Loads Java classes.
- Verifies bytecode.
- Executes bytecode.
- Manages memory.
- Performs garbage collection.
- Handles thread execution.
- Provides runtime security mechanisms.
- Performs JIT compilation.

### JVM Architecture

```text
                     JVM
                      |
          +-----------+-----------+
          |                       |
          v                       v
     Class Loader           Runtime Data Areas
          |                       |
          v                       |
    Bytecode Verifier            |
          |                       |
          v                       |
     Execution Engine             |
          |                       |
     +----+----+                  |
     |         |                  |
     v         v                  |
 Interpreter  JIT                 |
              Compiler            |
     |         |                  |
     +----+----+                  |
          |                       |
          v                       |
      Native Code                 |
                                  |
                    +-------------+-------------+
                    |             |             |
                    v             v             v
                   Heap         Stack       Method Area
                                  |
                                  v
                             PC Register
                                  |
                                  v
                         Native Method Stack
```

### 2.2 JRE - Java Runtime Environment

JRE traditionally refers to the environment required to execute Java applications.

It includes:

- JVM.
- Java runtime libraries.
- Supporting runtime components.

Its primary purpose is to provide the environment required to run Java applications.

### 2.3 JDK - Java Development Kit

JDK is the development package used to develop, compile, debug, and run Java applications.

It includes:

- Java compiler (`javac`).
- Java launcher (`java`).
- JVM runtime components.
- Java standard libraries.
- Development and debugging tools.

Common tools include:

| Tool | Purpose |
|---|---|
| javac | Compiles Java source code |
| java | Launches Java applications |
| javadoc | Generates API documentation |
| jar | Creates and manages JAR files |
| jdb | Java debugger |
| jcmd | Diagnostic command tool |
| jstack | Generates thread dumps |
| jmap | Provides heap-related diagnostic information |
| jshell | Interactive Java shell |

### JDK vs JRE vs JVM

| Feature | JDK | JRE | JVM |
|---|---|---|---|
| Full form | Java Development Kit | Java Runtime Environment | Java Virtual Machine |
| Purpose | Develop and run Java applications | Run Java applications | Execute bytecode |
| Compiler | Included | Not required | Not included |
| Runtime libraries | Included | Included | Uses runtime libraries |
| Bytecode execution | Through JVM | Through JVM | Yes |
| Development tools | Yes | No | No |

### Relationship

```text
          JDK
           |
     +-----+------+
     |            |
     v            v
  Runtime      Development
 Components      Tools
     |
     v
    JVM
     |
     v
 Java Bytecode
```

**Modern Java Note:**

Since Java 9, the traditional separate JRE distribution is no longer generally provided as part of the standard JDK distribution model.

Modern Java applications commonly use a JDK installation or a custom runtime image created using `jlink`.

**Interview Tip:**

- JVM executes bytecode.
- JRE traditionally provides the runtime environment.
- JDK provides tools for developing and running Java applications.

---

## 3. Java Compilation and Bytecode

Java compilation is the process of converting Java source code into an intermediate representation called bytecode.

The Java compiler is called `javac`.

### Java Compilation Process

```text
Java Source Code
     |
     v
 HelloWorld.java
     |
     v
   javac
     |
     v
 Java Bytecode
     |
     v
 HelloWorld.class
     |
     v
    JVM
     |
     v
 Interpreter / JIT
     |
     v
 Native Machine Code
     |
     v
 Program Execution
```

### Step 1: Write Source Code

```java
public class Hello {

    public static void main(String[] args) {

        int a = 10;
        int b = 20;

        int result = a + b;

        System.out.println(result);
    }
}
```

Save the file as:

```text
Hello.java
```

### Step 2: Compile Source Code

```bash
javac Hello.java
```

The compiler generates:

```text
Hello.class
```

### Step 3: Inspect Bytecode

Java provides the `javap` tool to inspect compiled class files.

```bash
javap -c Hello
```

This displays the bytecode instructions associated with the class.

### Step 4: Execute the Program

```bash
java Hello
```

Output:

```text
30
```

### What Is Java Bytecode?

Bytecode is an intermediate instruction format generated by the Java compiler.

It is stored in `.class` files.

**Characteristics:**

- Platform-independent instruction format.
- Executed by the JVM.
- Supports runtime verification.
- Can be interpreted.
- Frequently executed code can be compiled by the JIT compiler.
- Helps Java achieve portability.

### Interpreter vs JIT Compiler

**Interpreter:**

- Executes bytecode instructions.
- Starts executing code without requiring the entire application to be compiled into native code first.
- Can introduce execution overhead compared with optimized native code.

**JIT Compiler:**

JIT stands for Just-In-Time Compiler.

It compiles frequently executed code into native machine code at runtime.

**Benefits:**

- Optimizes frequently executed methods.
- Reduces repeated interpretation overhead.
- Performs runtime optimizations.
- Can improve application performance.

### Example of JIT Optimization

Consider a method that is executed thousands of times.

```java
public class JitExample {

    static int calculate(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {

        for (int i = 0; i < 1000000; i++) {
            calculate(i, 10);
        }
    }
}
```

The JVM may identify frequently executed code and compile it into optimized native machine code.

### Important Java Compilation Commands

| Command | Purpose |
|---|---|
| `javac Hello.java` | Compile Java source |
| `java Hello` | Execute Java class |
| `javap Hello` | Inspect class structure |
| `javap -c Hello` | Display bytecode instructions |
| `java -version` | Check Java runtime version |
| `javac -version` | Check compiler version |

**Interview Tip:** Java compilation does not directly produce platform-specific native executables in the normal `javac` workflow. It produces bytecode that is executed by the JVM.

---

## 4. Primitive vs Reference Types

Java data types are divided into two major categories:

1. Primitive types.
2. Reference types.

### 4.1 Primitive Types

Primitive types store simple values directly.

Java provides eight primitive data types.

| Type | Size | Default Value (Fields) | Example |
|---|---:|---|---|
| byte | 8 bits | 0 | `byte age = 25;` |
| short | 16 bits | 0 | `short number = 100;` |
| int | 32 bits | 0 | `int count = 1000;` |
| long | 64 bits | 0L | `long salary = 50000L;` |
| float | 32 bits | 0.0f | `float price = 10.5f;` |
| double | 64 bits | 0.0d | `double amount = 99.99;` |
| char | 16 bits | `'\u0000'` | `char grade = 'A';` |
| boolean | JVM-dependent representation | false | `boolean active = true;` |

Note: The Java language specification does not define a storage size for `boolean`. Also, local variables do not receive default values and must be initialized before use.

### Primitive Type Example

```java
public class PrimitiveExample {

    public static void main(String[] args) {

        int age = 25;

        double salary = 75000.50;

        char grade = 'A';

        boolean active = true;

        System.out.println(age);
        System.out.println(salary);
        System.out.println(grade);
        System.out.println(active);
    }
}
```

### 4.2 Reference Types

Reference types store references to objects rather than storing the complete object value directly in the variable.

Examples:

- String.
- Arrays.
- Classes.
- Interfaces.
- Enums.
- Records.

**Example:**

```java
public class ReferenceExample {

    public static void main(String[] args) {

        String name = "Java";

        int[] numbers = {10, 20, 30};

        Employee employee = new Employee();

        System.out.println(name);
        System.out.println(numbers[0]);
    }
}

class Employee {
}
```

### Primitive vs Reference Types

| Feature | Primitive Type | Reference Type |
|---|---|---|
| Stores | Primitive value | Object reference |
| Number of types | 8 | Many |
| Default field value | Depends on primitive | null |
| Methods | No object methods | Can access object methods |
| Can be null | No | Yes |
| Memory representation | Value representation | Reference to an object |
| Examples | int, double, char | String, Employee, arrays |

### Important Example: Reference Assignment

```java
public class ReferenceAssignment {

    public static void main(String[] args) {

        StringBuilder first =
                new StringBuilder("Java");

        StringBuilder second = first;

        second.append(" Programming");

        System.out.println(first);
        System.out.println(second);
    }
}
```

Output:

```text
Java Programming
Java Programming
```

Both variables refer to the same object.

### Primitive Assignment vs Reference Assignment

**Primitive:**

```java
int a = 10;

int b = a;

b = 20;

System.out.println(a); // 10
System.out.println(b); // 20
```

Each variable has its own primitive value.

**Reference:**

```java
StringBuilder a =
        new StringBuilder("Hello");

StringBuilder b = a;

b.append(" Java");

System.out.println(a); // Hello Java
```

Both references point to the same mutable object.

**Interview Tip:** Java is always pass-by-value. When an object is passed to a method, the value of its reference is copied, not the object itself.

---

## 5. Wrapper Classes

Wrapper classes provide object representations of Java primitive data types.

Java provides eight wrapper classes.

| Primitive Type | Wrapper Class |
|---|---|
| byte | Byte |
| short | Short |
| int | Integer |
| long | Long |
| float | Float |
| double | Double |
| char | Character |
| boolean | Boolean |

### Why Are Wrapper Classes Required?

Java collections and generic types work with reference types rather than primitive types.

For example:

```java
import java.util.ArrayList;
import java.util.List;

public class WrapperExample {

    public static void main(String[] args) {

        List<Integer> numbers = new ArrayList<>();

        numbers.add(10);
        numbers.add(20);
        numbers.add(30);

        System.out.println(numbers);
    }
}
```

We cannot write:

```java
// Invalid Java
// List<int> numbers = new ArrayList<>();
```

We must use `Integer` instead of `int`.

### Important Wrapper Class Methods

| Method | Purpose |
|---|---|
| `Integer.parseInt()` | Converts String to primitive int |
| `Integer.valueOf()` | Converts String or int to Integer |
| `Integer.toString()` | Converts Integer to String |
| `Double.parseDouble()` | Converts String to primitive double |
| `Boolean.parseBoolean()` | Converts String to primitive boolean |
| `Integer.compare()` | Compares two integer values |
| `Integer.max()` | Returns the maximum value |
| `Integer.min()` | Returns the minimum value |

### Example

```java
public class WrapperClassExample {

    public static void main(String[] args) {

        String value = "100";

        int number = Integer.parseInt(value);

        Integer wrappedNumber =
                Integer.valueOf(number);

        System.out.println(number);
        System.out.println(wrappedNumber);
    }
}
```

### parseInt() vs valueOf()

| Feature | parseInt() | valueOf() |
|---|---|---|
| Return type | Primitive int | Integer object |
| Input | String | String or int |
| Purpose | Parse integer value | Create or obtain wrapper object |
| Example | `Integer.parseInt("10")` | `Integer.valueOf("10")` |

### Wrapper Classes Are Immutable

Wrapper classes such as Integer, Long, Double, and Boolean are immutable.

Example:

```java
Integer number = 10;

number = number + 20;

System.out.println(number);
```

The existing Integer object is not modified. The expression produces a new integer value, which is assigned through the reference variable.

**Interview Tip:** Wrapper classes are important when working with collections, generics, nullable values, and APIs that require objects.

---

## 6. Autoboxing and Unboxing

Autoboxing and unboxing are automatic conversions between primitive types and their corresponding wrapper classes.

### 6.1 Autoboxing

Autoboxing means automatic conversion from a primitive type into its corresponding wrapper object.

**Example:**

```java
public class AutoboxingExample {

    public static void main(String[] args) {

        int number = 100;

        Integer wrappedNumber = number;

        System.out.println(wrappedNumber);
    }
}
```

Conceptually, the compiler performs:

```java
Integer wrappedNumber =
        Integer.valueOf(number);
```

### 6.2 Unboxing

Unboxing means automatic conversion from a wrapper object into its corresponding primitive type.

**Example:**

```java
public class UnboxingExample {

    public static void main(String[] args) {

        Integer number = 100;

        int primitiveNumber = number;

        System.out.println(primitiveNumber);
    }
}
```

Conceptually, the compiler performs:

```java
int primitiveNumber = number.intValue();
```

### Autoboxing vs Unboxing

| Feature | Autoboxing | Unboxing |
|---|---|---|
| Conversion | Primitive to wrapper | Wrapper to primitive |
| Example | int to Integer | Integer to int |
| Operation | `Integer.valueOf()` | `intValue()` |
| Purpose | Object-based operations | Primitive-based operations |

### Common Real-World Example

```java
import java.util.ArrayList;
import java.util.List;

public class BoxingExample {

    public static void main(String[] args) {

        List<Integer> numbers = new ArrayList<>();

        // Autoboxing
        numbers.add(10);

        // Unboxing
        int firstNumber = numbers.get(0);

        System.out.println(firstNumber);
    }
}
```

### Important Interview Scenario: NullPointerException

Unboxing a null wrapper object causes a `NullPointerException`.

```java
public class NullUnboxingExample {

    public static void main(String[] args) {

        Integer number = null;

        int value = number; // NullPointerException
    }
}
```

**Why?**

The compiler effectively attempts to call `intValue()` on a null reference.

### Performance Considerations

Autoboxing and unboxing can introduce:

- Additional object creation.
- Memory overhead.
- Unnecessary conversions.
- Potential null-related errors.

Example:

```java
Integer sum = 0;

for (int i = 0; i < 100000; i++) {
    sum += i;
}
```

The addition requires unboxing and boxing operations.

For performance-sensitive numerical calculations, primitive types are generally preferable.

**Interview Tip:** Avoid unnecessary wrapper types in performance-sensitive calculations, and always check for null before unboxing nullable wrapper objects.

---

## 7. String Immutability

String is an immutable class in Java.

Once a String object is created, its character sequence cannot be modified.

Any operation that appears to modify a String creates another String object instead.

### Example

```java
public class StringImmutabilityExample {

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

The `concat()` method returns a new String. It does not modify the original String.

### Correct Approach

```java
public class StringExample {

    public static void main(String[] args) {

        String name = "Java";

        name = name.concat(" Programming");

        System.out.println(name);
    }
}
```

Output:

```text
Java Programming
```

The variable now refers to the newly created String.

### Why Is String Immutable?

**1. String Pool Optimization**

Immutable strings can be safely shared between multiple references.

**2. Thread Safety**

Multiple threads can safely read the same String object without synchronization to protect its character data.

**3. Security**

Strings are frequently used for class names, file paths, configuration values, and other sensitive inputs. Immutability prevents unexpected changes to an already-created String object.

**4. HashCode Caching**

String's hash code can be cached because its content never changes.

This makes String efficient for use as a key in HashMap.

**5. Reliable Collections**

Immutable keys prevent their hash code from changing after insertion into hash-based collections.

### Example: String as HashMap Key

```java
import java.util.HashMap;
import java.util.Map;

public class StringKeyExample {

    public static void main(String[] args) {

        Map<String, Integer> map = new HashMap<>();

        String key = "Java";

        map.put(key, 100);

        System.out.println(map.get("Java"));
    }
}
```

Because String is immutable, its hash code remains consistent.

### String Immutability and Thread Safety

```java
String message = "Hello Java";
```

Multiple threads can safely read the same String object because its content cannot be changed.

However, variables referring to Strings can still be reassigned, and shared mutable state surrounding a String may still require synchronization.

**Interview Tip:** String immutability helps with security, thread safety, String Pool optimization, and reliable hash-based collection behavior.

---

## 8. String Pool and intern()

The String Pool is a special mechanism maintained by the JVM to reuse String objects with identical contents.

It helps reduce unnecessary String object creation and memory consumption.

The String Pool is maintained as part of heap memory in modern JVM implementations.

### String Literal Example

```java
public class StringPoolExample {

    public static void main(String[] args) {

        String s1 = "Java";

        String s2 = "Java";

        System.out.println(s1 == s2);

        System.out.println(s1.equals(s2));
    }
}
```

Output:

```text
true
true
```

**Explanation:**

- `s1` and `s2` refer to the same pooled String object.
- `==` compares references.
- `equals()` compares String contents.

### String Created Using new

```java
public class StringNewExample {

    public static void main(String[] args) {

        String s1 = "Java";

        String s2 = new String("Java");

        System.out.println(s1 == s2);

        System.out.println(s1.equals(s2));
    }
}
```

Output:

```text
false
true
```

**Explanation:**

- `s1` refers to the pooled String object.
- `new String("Java")` explicitly creates another String object.
- Both objects have identical content.
- Their references are different.

### Understanding intern()

The `intern()` method returns the canonical String representation from the String Pool.

If an equivalent String already exists in the pool, `intern()` returns that reference.

Otherwise, it makes the String available in the pool and returns its canonical reference.

### Example

```java
public class InternExample {

    public static void main(String[] args) {

        String s1 = new String("Java");

        String s2 = s1.intern();

        String s3 = "Java";

        System.out.println(s1 == s2);

        System.out.println(s2 == s3);
    }
}
```

Output:

```text
false
true
```

**Explanation:**

- `s1` refers to the explicitly created String object.
- `s2` refers to the canonical pooled String.
- `s3` refers to the same pooled String.
- Therefore, `s2 == s3` is true.

### String Pool Memory Representation

```text
                  Heap Memory
                      |
              +-------+-------+
              |               |
              v               v
          String Pool      Normal Heap
              |               |
              v               v
        "Java" Object    new String("Java")
              ^               ^
              |               |
             s1              s2
```

Note: This diagram illustrates the references conceptually. The String Pool is not a separate memory region outside the heap in modern JVMs.

### == vs equals()

| Operator/Method | Purpose | Example |
|---|---|---|
| `==` | Compares object references | `s1 == s2` |
| `equals()` | Compares String contents | `s1.equals(s2)` |
| `intern()` | Returns canonical pooled reference | `s1.intern()` |

### Important Interview Scenario

```java
String s1 = "Java";

String s2 = "Ja" + "va";

System.out.println(s1 == s2);
```

Output:

```text
true
```

The concatenation uses compile-time constant expressions, so the compiler can resolve the result to the same pooled String.

Now consider:

```java
String part1 = "Ja";

String s1 = part1 + "va";

String s2 = "Java";

System.out.println(s1 == s2);
```

Output:

```text
false
```

Here, the concatenation depends on a variable and is evaluated at runtime, producing a distinct String object.

### When Should We Use intern()?

- When an application has many repeated String values.
- When canonical String references are useful.
- When memory optimization has been measured and justified.

Avoid indiscriminate use of `intern()` because it can introduce overhead and increase pressure on String Pool management.

**Interview Tip:** String literals are pooled, `new String()` explicitly creates another object, and `intern()` returns the canonical pooled reference.

---

## 9. StringBuilder vs StringBuffer

StringBuilder and StringBuffer are mutable character sequence classes in Java.

Unlike String, their contents can be modified without creating a new object for every modification.

### 9.1 StringBuilder

StringBuilder is a mutable and non-synchronized character sequence class.

**Characteristics:**

- Mutable.
- Not thread-safe by default.
- Generally faster than StringBuffer in single-threaded usage.
- Suitable for repeated String modifications.
- Introduced in Java 5.

**Example:**

```java
public class StringBuilderExample {

    public static void main(String[] args) {

        StringBuilder builder =
                new StringBuilder("Hello");

        builder.append(" Java");

        builder.append(" Developer");

        System.out.println(builder);
    }
}
```

Output:

```text
Hello Java Developer
```

The same StringBuilder object is modified.

### Common StringBuilder Methods

| Method | Purpose |
|---|---|
| `append()` | Adds content at the end |
| `insert()` | Inserts content at a specified position |
| `delete()` | Deletes a range of characters |
| `replace()` | Replaces a range of characters |
| `reverse()` | Reverses the character sequence |
| `length()` | Returns the current length |
| `capacity()` | Returns the current capacity |
| `toString()` | Converts to String |

### 9.2 StringBuffer

StringBuffer is a mutable and synchronized character sequence class.

**Characteristics:**

- Mutable.
- Thread-safe for its individual synchronized methods.
- Suitable when multiple threads need to modify the same buffer with appropriate coordination.
- Generally slower than StringBuilder due to synchronization overhead.

**Example:**

```java
public class StringBufferExample {

    public static void main(String[] args) {

        StringBuffer buffer =
                new StringBuffer("Hello");

        buffer.append(" Java");

        buffer.append(" Developer");

        System.out.println(buffer);
    }
}
```

Output:

```text
Hello Java Developer
```

### String vs StringBuilder vs StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutability | Immutable | Mutable | Mutable |
| Thread safety | Safe to share immutable content | Not synchronized | Synchronized methods |
| Performance for repeated modifications | Often inefficient | Generally faster | Synchronization overhead |
| Synchronization | Not required for immutable content | No built-in synchronization | Yes, at method level |
| Memory behavior | May create new String objects | Modifies existing buffer | Modifies existing buffer |
| Use case | Fixed text | Single-threaded modifications | Shared mutable buffer with coordination |

### Performance Comparison

Consider repeatedly concatenating strings.

**Using String:**

```java
public class StringPerformanceExample {

    public static void main(String[] args) {

        String result = "";

        for (int i = 0; i < 1000; i++) {
            result = result + i;
        }

        System.out.println(result.length());
    }
}
```

Repeated String concatenation can create many intermediate objects.

**Using StringBuilder:**

```java
public class StringBuilderPerformanceExample {

    public static void main(String[] args) {

        StringBuilder result = new StringBuilder();

        for (int i = 0; i < 1000; i++) {
            result.append(i);
        }

        System.out.println(result.length());
    }
}
```

StringBuilder is generally more efficient for repeated modifications.

### When to Use What?

| Scenario | Recommended Type |
|---|---|
| Fixed text | String |
| Repeated concatenation in one thread | StringBuilder |
| Shared mutable buffer across threads | StringBuffer, with suitable coordination |
| Building large SQL or JSON strings | StringBuilder |
| Immutable configuration values | String |

### Important Thread-Safety Note

StringBuffer synchronizes individual methods, but a sequence of multiple method calls is not automatically atomic.

Example:

```java
buffer.append("Hello");
buffer.append("World");
```

Another thread may execute an operation between these two calls.

If an entire multi-step operation must be atomic, additional synchronization may be necessary.

**Interview Tip:** Prefer StringBuilder for normal String modifications. Use StringBuffer only when its synchronization behavior is actually required.

---

# 10. Real-World Application in Spring Boot

Consider a Spring Boot microservice that processes customer and order information.

Core Java concepts are used throughout the application.

### Example: Customer Service

```java
import java.util.ArrayList;
import java.util.List;

public class CustomerService {

    public List<String> getCustomerNames() {

        List<String> names = new ArrayList<>();

        names.add("Rahul");
        names.add("Amit");
        names.add("Priya");

        return names;
    }

    public String generateCustomerReport() {

        StringBuilder report = new StringBuilder();

        List<String> customers = getCustomerNames();

        for (String customer : customers) {

            report.append("Customer: ")
                    .append(customer)
                    .append("\n");
        }

        return report.toString();
    }
}
```

### Applying Core Java Concepts

| Concept | Practical Application |
|---|---|
| Java Architecture | Application executes through JVM |
| JDK | Used to compile and develop the application |
| JRE/JVM | Provides runtime execution |
| Bytecode | Generated during compilation |
| Primitive Types | Store numeric values and flags |
| Reference Types | Store references to entities and objects |
| Wrapper Classes | Used in collections and nullable DTO fields |
| Autoboxing | Automatically converts primitive values into wrappers |
| Unboxing | Converts wrapper objects into primitive values |
| String Immutability | Safely shares fixed text |
| String Pool | Reuses common String literals |
| intern() | Canonicalizes repeated String values |
| StringBuilder | Builds dynamic reports and messages |
| StringBuffer | Supports synchronized mutable character operations |

---

# 11. Common SDE-2 Interview Questions and Answers

### Q1. Why is Java platform-independent?

Java source code is compiled into platform-independent bytecode. A compatible JVM on the target operating system executes that bytecode.

### Q2. What is the difference between JVM, JRE, and JDK?

JVM executes bytecode, JRE traditionally provides the runtime environment, and JDK provides development tools along with runtime components.

### Q3. Is JVM platform-independent?

No. JVM implementations are platform-dependent because they interact with the underlying operating system and hardware.

### Q4. What happens when we execute a Java program?

The Java launcher starts the JVM, which loads classes, verifies bytecode, initializes classes when required, and executes methods through interpretation and JIT compilation.

### Q5. What is bytecode?

Bytecode is an intermediate instruction format generated by the Java compiler and executed by the JVM.

### Q6. What is the difference between primitive and reference types?

Primitive variables represent primitive values, whereas reference variables hold references to objects.

### Q7. How many primitive types are available in Java?

Java provides eight primitive types: byte, short, int, long, float, double, char, and boolean.

### Q8. Why does Java need wrapper classes?

Wrapper classes represent primitive values as objects, allowing them to work with collections, generics, and APIs requiring reference types.

### Q9. What is the difference between Integer.parseInt() and Integer.valueOf()?

`parseInt()` returns a primitive int, whereas `valueOf()` returns an Integer wrapper object.

### Q10. What is autoboxing?

Autoboxing is the automatic conversion of a primitive value into its corresponding wrapper object.

### Q11. What is unboxing?

Unboxing is the automatic conversion of a wrapper object into its corresponding primitive value.

### Q12. What happens when we unbox a null Integer?

A NullPointerException occurs because the unboxing operation attempts to invoke `intValue()` on a null reference.

### Q13. Why is String immutable in Java?

String immutability supports safe sharing, security, thread safety, hash code caching, and String Pool optimization.

### Q14. What is the String Pool?

The String Pool is a JVM-managed mechanism that reuses canonical String objects with identical contents.

### Q15. What is the difference between == and equals() for String?

`==` compares references, whereas `equals()` compares String contents.

### Q16. What is the purpose of intern()?

The `intern()` method returns the canonical pooled reference for a String value.

### Q17. What happens when we create a String using new?

An explicit new String expression creates another String object, even when an equivalent pooled String already exists.

### Q18. Why is StringBuilder faster than StringBuffer?

StringBuilder does not synchronize its methods, so it generally has less synchronization overhead.

### Q19. Is StringBuffer completely thread-safe?

Its individual methods are synchronized, but multiple method calls are not automatically executed as one atomic operation.

### Q20. Is StringBuilder thread-safe?

No. StringBuilder does not provide built-in synchronization for concurrent modifications.

### Q21. Can StringBuilder be used as a HashMap key?

Technically yes, but it is generally a poor choice because StringBuilder is mutable and does not implement value-based equals() and hashCode() behavior like String.

### Q22. What is the difference between String and StringBuilder?

String is immutable, whereas StringBuilder is mutable and designed for efficient repeated character modifications.

### Q23. Is Java pass-by-value or pass-by-reference?

Java is always pass-by-value. For objects, the copied value is the object reference.

### Q24. Can primitive types be null?

No. Primitive variables cannot hold null. Their corresponding wrapper classes can hold null references.

### Q25. What is the difference between compile-time and runtime?

Compile-time is when the compiler processes source code and performs compile-time checks. Runtime is when the program executes inside its execution environment.

---

# 12. Important Takeaways

| Topic | Key Concept |
|---|---|
| Java Architecture | Bytecode and JVM enable platform independence |
| Platform Independence | Write Once, Run Anywhere |
| JDK | Development kit |
| JRE | Traditional runtime environment |
| JVM | Executes Java bytecode |
| Java Compilation | Source code converted into bytecode |
| Bytecode | Platform-independent intermediate instructions |
| Interpreter | Executes bytecode |
| JIT Compiler | Compiles frequently executed code into native code |
| Primitive Types | Eight built-in data types |
| Reference Types | Variables that refer to objects |
| Wrapper Classes | Object representations of primitives |
| Autoboxing | Primitive to wrapper conversion |
| Unboxing | Wrapper to primitive conversion |
| String | Immutable character sequence |
| String Pool | Reuses canonical String objects |
| intern() | Returns canonical pooled String reference |
| StringBuilder | Mutable, non-synchronized character sequence |
| StringBuffer | Mutable, synchronized character sequence |

---

# 13. SDE-2 Interview Preparation: Important Areas

For Java Full Stack and backend interviews, prioritize the following topics:

1. JVM architecture and Java execution lifecycle.
2. Difference between JDK, JRE, and JVM.
3. Java source compilation and bytecode generation.
4. Interpreter vs JIT compiler.
5. Primitive vs reference types.
6. Java pass-by-value behavior.
7. Wrapper classes and their internal behavior.
8. Autoboxing, unboxing, and performance implications.
9. String immutability and its benefits.
10. String Pool and `intern()` behavior.
11. `==` vs `equals()` vs `hashCode()`.
12. String vs StringBuilder vs StringBuffer.
13. String concatenation performance.
14. NullPointerException caused by wrapper unboxing.
15. Practical usage of Core Java concepts in Spring Boot applications.
# 2.2 Core Java – Object-Oriented Concepts and Modern Java Features

## 1. `equals()` and `hashCode()`

In Java, `equals()` and `hashCode()` are methods inherited from the `Object` class. They are used to compare objects and manage objects in hash-based collections such as `HashMap`, `HashSet`, and `Hashtable`.

### 1.1 `equals()` Method

The `equals()` method checks whether two objects are logically equal.

By default, `Object.equals()` compares object references, similar to `==`.

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);       // false
System.out.println(s1.equals(s2));  // true
```

We can override `equals()` to define our own logical equality.

```java
import java.util.Objects;

class Employee {
    private int id;
    private String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Employee other)) {
            return false;
        }

        return id == other.id &&
               Objects.equals(name, other.name);
    }
}
```

### 1.2 `hashCode()` Method

The `hashCode()` method returns an integer representing the object's hash value.

Hash-based collections use this value to identify a bucket where an object should be stored.

```java
@Override
public int hashCode() {
    return Objects.hash(id, name);
}
```

### 1.3 Contract Between `equals()` and `hashCode()`

Java defines the following contract:

1. If two objects are equal according to `equals()`, they must have the same hash code.
2. If two objects have the same hash code, they are not necessarily equal.
3. If an object's equality-related fields do not change, repeated calls to `hashCode()` should return the same value during an execution.
4. If `equals()` is overridden, `hashCode()` should also be overridden.

**Important:**

```text
equals() returns true  => hashCode() must be equal
hashCode() is equal    => equals() may return true or false
```

### 1.4 How `HashMap` Uses `equals()` and `hashCode()`

When inserting an object into a `HashMap`:

1. Java calls `hashCode()` to calculate the hash.
2. The hash determines the bucket.
3. If the bucket already contains entries, Java uses `equals()` to identify an existing key.
4. If an equal key exists, its value is replaced; otherwise, a new entry is stored.

Example:

```java
import java.util.HashMap;
import java.util.Map;

Map<Employee, String> employees = new HashMap<>();

Employee e1 = new Employee(101, "John");
Employee e2 = new Employee(101, "John");

employees.put(e1, "Developer");
employees.put(e2, "Manager");

System.out.println(employees.size()); // 1
```

Because both employees are logically equal and have the same hash code, the second insertion replaces the first value.

### 1.5 Common Mistake: Mutable HashMap Keys

Avoid modifying fields used by `equals()` and `hashCode()` after inserting an object into a hash-based collection.

```java
Map<Employee, String> map = new HashMap<>();

Employee employee = new Employee(101, "John");
map.put(employee, "Developer");

// If an equality-related field changes,
// the object may no longer be found in its original bucket.
```

**Real-world use cases:**

- Removing duplicate objects using `HashSet`.
- Finding records using `HashMap`.
- Implementing entity equality.
- Comparing domain objects based on business identifiers.

**Interview point:** Always override `hashCode()` when overriding `equals()`. Otherwise, hash-based collections may behave incorrectly.

---

## 2. Object Class Methods

The `Object` class is the root class of Java's class hierarchy.

Every Java class directly or indirectly inherits from `java.lang.Object`.

```java
class Employee {
}

// Equivalent inheritance:
class Employee extends Object {
}
```

### 2.1 Important Methods of Object Class

| Method | Description |
|---|---|
| `equals(Object obj)` | Compares objects for logical equality. |
| `hashCode()` | Returns an integer hash value. |
| `toString()` | Returns a string representation of an object. |
| `getClass()` | Returns the runtime class of an object. |
| `clone()` | Creates a field-by-field copy of an object, subject to cloning rules. |
| `wait()` | Causes the current thread to wait until notified or interrupted. |
| `notify()` | Wakes up one thread waiting on the object's monitor. |
| `notifyAll()` | Wakes up all threads waiting on the object's monitor. |
| `finalize()` | Deprecated; should not be used for resource cleanup. |

### 2.2 `toString()`

Returns a string representation of an object.

Default implementation generally returns:

```text
ClassName@hexadecimalHashCode
```

Override it to provide meaningful information.

```java
class Employee {
    private int id;
    private String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public String toString() {
        return "Employee{id=" + id + ", name='" + name + "'}";
    }
}
```

Usage:

```java
Employee employee = new Employee(101, "John");

System.out.println(employee);
```

Output:

```text
Employee{id=101, name='John'}
```

### 2.3 `getClass()`

Returns the runtime class of an object.

```java
Employee employee = new Employee(101, "John");

System.out.println(employee.getClass().getName());
```

This is useful for runtime type inspection and reflection.

### 2.4 `clone()`

Creates a field-by-field copy of an object.

For the traditional `Object.clone()` mechanism, the class generally implements `Cloneable` and overrides `clone()` with suitable visibility.

```java
class Employee implements Cloneable {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public Employee clone() throws CloneNotSupportedException {
        return (Employee) super.clone();
    }
}
```

**Important:**

- `Object.clone()` performs a shallow copy.
- Referenced objects are not automatically cloned.
- Deep copying requires additional logic.
- Copy constructors and factory methods are often clearer alternatives.

### 2.5 `wait()`, `notify()` and `notifyAll()`

These methods support inter-thread communication using an object's monitor.

```java
class SharedResource {
    synchronized void waitForSignal() throws InterruptedException {
        wait();
        System.out.println("Thread resumed");
    }

    synchronized void sendSignal() {
        notifyAll();
    }
}
```

Important rules:

- The current thread must own the object's monitor before calling these methods.
- Call `wait()` inside a loop that checks the condition, because spurious wakeups are possible.
- `wait()` releases the monitor while waiting.
- `sleep()` does not release a monitor held by the current thread.

### 2.6 `finalize()`

`finalize()` was historically used to perform cleanup before garbage collection.

It is deprecated for removal and should not be used for resource management.

Prefer:

- `try-with-resources`
- `AutoCloseable`
- Explicit cleanup methods

---

## 3. Pass-by-Value Behavior

Java is always pass-by-value.

This means Java passes a copy of the argument value to a method.

For primitive variables, the value itself is copied.

For objects, the reference value is copied. Both the original reference and the copied reference can point to the same object.

### 3.1 Passing Primitive Values

```java
public class Main {

    static void changeValue(int number) {
        number = 100;
    }

    public static void main(String[] args) {
        int value = 10;

        changeValue(value);

        System.out.println(value); // 10
    }
}
```

Explanation:

1. `value` contains `10`.
2. A copy of `10` is passed to the method.
3. The method changes its local copy to `100`.
4. The original variable remains unchanged.

### 3.2 Passing Object References

```java
class Employee {
    String name;
}

public class Main {

    static void changeName(Employee employee) {
        employee.name = "John";
    }

    public static void main(String[] args) {
        Employee emp = new Employee();
        emp.name = "David";

        changeName(emp);

        System.out.println(emp.name); // John
    }
}
```

Explanation:

1. `emp` stores a reference to an Employee object.
2. Java copies that reference value into the method parameter.
3. Both references point to the same object.
4. Changes to the object's fields are visible through both references.

### 3.3 Reassigning an Object Reference

```java
class Employee {
    String name;
}

public class Main {

    static void changeReference(Employee employee) {
        employee = new Employee();
        employee.name = "John";
    }

    public static void main(String[] args) {
        Employee emp = new Employee();
        emp.name = "David";

        changeReference(emp);

        System.out.println(emp.name); // David
    }
}
```

The method changes only its local copy of the reference. The original `emp` still points to the original object.

### 3.4 Summary

| Scenario | Effect on original |
|---|---|
| Change a primitive parameter | No change |
| Modify an object's fields | Object changes are visible |
| Reassign an object parameter | Original reference is unchanged |
| Pass `null` | Method receives a copied null reference |

**Interview point:** Java does not support pass-by-reference. Even when passing objects, only the reference value is copied.

---

## 4. Access Modifiers

Access modifiers control the visibility of classes, constructors, methods and fields.

Java provides four access levels:

1. `private`
2. Default (package-private)
3. `protected`
4. `public`

### 4.1 Access Modifier Comparison

| Modifier | Same class | Same package | Subclass in another package | Other packages |
|---|---|---|---|---|
| `private` | Yes | No | No | No |
| Default | Yes | Yes | No | No |
| `protected` | Yes | Yes | Yes, subject to inheritance access rules | No |
| `public` | Yes | Yes | Yes | Yes |

### 4.2 Private

Accessible only within the same class.

```java
class Employee {
    private double salary;

    public double getSalary() {
        return salary;
    }
}
```

Use `private` to encapsulate internal state.

### 4.3 Default (Package-Private)

When no access modifier is specified, the member is accessible within the same package.

```java
class Employee {
    int id;
}
```

### 4.4 Protected

Accessible within the same package and through inheritance in subclasses in other packages.

```java
class Parent {
    protected void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {
    void show() {
        display();
    }
}
```

In a different package, protected access through inheritance has additional restrictions: the subclass must access the inherited member through itself or a subclass instance, not an arbitrary parent-class reference.

### 4.5 Public

Accessible from anywhere, provided the declaring type is accessible.

```java
public class Employee {
    public void display() {
        System.out.println("Employee");
    }
}
```

### 4.6 Important Rules

- A top-level class can be `public` or package-private.
- A top-level class cannot be `private` or `protected`.
- Nested classes can use all four access modifiers.
- Constructors can also have access modifiers.
- Access modifiers help implement encapsulation and API boundaries.

**Real-world use case:** In Spring Boot applications, controllers and service methods are often public where framework or other components need access, while internal helper methods and sensitive fields are kept private.

---

## 5. Static, Final and Abstract

These keywords serve different purposes in Java.

### 5.1 `static`

The `static` keyword associates a member with the class rather than an individual object.

It can be used with:

- Variables
- Methods
- Static initialization blocks
- Nested classes

#### Static Variable

A static variable is shared across all instances of a class.

```java
class Employee {
    static String company = "ABC";
    int id;
}
```

#### Static Method

A static method can be called using the class name without creating an object.

```java
class Calculator {

    static int add(int a, int b) {
        return a + b;
    }
}

int result = Calculator.add(10, 20);
```

Important rules:

- A static method cannot directly access instance members.
- A static method cannot use `this` or `super`.
- Static methods can be overloaded.
- Static methods are hidden, not overridden, in subclasses.

#### Static Block

Executed when the class is initialized.

```java
class DatabaseConfig {

    static {
        System.out.println("Class initialized");
    }
}
```

#### Static Nested Class

A static nested class does not require an instance of the outer class.

```java
class Outer {

    static class Nested {
        void display() {
            System.out.println("Static nested class");
        }
    }
}

Outer.Nested nested = new Outer.Nested();
```

### 5.2 `final`

The `final` keyword restricts modification or inheritance depending on where it is used.

#### Final Variable

A final variable can be assigned only once.

```java
final int MAX_LIMIT = 100;
```

For a final reference, the reference cannot be reassigned, but the referenced object's state may still change.

```java
final List<String> names = new ArrayList<>();

names.add("John"); // Allowed

// names = new ArrayList<>(); // Not allowed
```

#### Final Method

A final method cannot be overridden by subclasses.

```java
class Parent {
    final void display() {
        System.out.println("Parent");
    }
}
```

#### Final Class

A final class cannot be extended.

```java
final class SecurityConfig {
}

// class CustomConfig extends SecurityConfig { } // Compilation error
```

Example: `String` is a final class.

### 5.3 `abstract`

The `abstract` keyword is used to define incomplete classes and methods that require implementation by subclasses.

#### Abstract Class

An abstract class cannot be instantiated directly.

```java
abstract class Animal {

    abstract void sound();

    void sleep() {
        System.out.println("Sleeping");
    }
}
```

#### Abstract Method

An abstract method has no method body.

```java
abstract void sound();
```

A concrete subclass must implement inherited abstract methods.

```java
class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Bark");
    }
}
```

### 5.4 Comparison

| Feature | `static` | `final` | `abstract` |
|---|---|---|---|
| Main purpose | Class-level association | Restrict modification or extension | Define incomplete behavior |
| Variable | Shared class variable | Cannot be reassigned | Not applicable |
| Method | Class-level method | Cannot be overridden | Requires implementation |
| Class | Static nested class supported | Cannot be extended | Cannot be instantiated directly |
| Object creation | Not required for static members | Depends on class | Abstract class cannot be instantiated |

**Important combinations:**

- `static final` is commonly used for constants.
- An abstract method cannot be `final`, because it must be overridden.
- An abstract method cannot be `static`, because static methods are not overridden.
- A class cannot be both `abstract` and `final`.

---

## 6. Inner and Nested Classes

A nested class is a class declared inside another class or interface.

Java supports several types of nested classes.

### 6.1 Static Nested Class

A static nested class is associated with the outer class, not with an outer object.

```java
class Outer {

    private static String message = "Hello";

    static class Nested {
        void display() {
            System.out.println(message);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer.Nested nested = new Outer.Nested();
        nested.display();
    }
}
```

### 6.2 Non-Static Inner Class

A non-static inner class is associated with an instance of the outer class.

```java
class Outer {

    private String message = "Hello";

    class Inner {
        void display() {
            System.out.println(message);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Outer outer = new Outer();

        Outer.Inner inner = outer.new Inner();

        inner.display();
    }
}
```

An inner class can access private members of its enclosing class.

### 6.3 Local Inner Class

A local inner class is declared inside a method or block.

```java
class Outer {

    void display() {

        class LocalInner {
            void show() {
                System.out.println("Local inner class");
            }
        }

        LocalInner obj = new LocalInner();
        obj.show();
    }
}
```

It can access local variables that are final or effectively final.

### 6.4 Anonymous Inner Class

An anonymous inner class has no explicit class name and is declared while creating an object.

```java
abstract class Animal {
    abstract void sound();
}

public class Main {

    public static void main(String[] args) {

        Animal animal = new Animal() {
            @Override
            void sound() {
                System.out.println("Bark");
            }
        };

        animal.sound();
    }
}
```

Common uses include:

- Event handling
- One-time implementations
- Callback implementations
- Legacy code before lambda expressions

### 6.5 Comparison

| Type | Declaration | Requires outer object? |
|---|---|---|
| Static nested class | `static class Nested` | No |
| Member inner class | `class Inner` | Yes |
| Local inner class | Inside a method | Enclosing instance context may be available |
| Anonymous inner class | Inline class declaration | Depends on its enclosing context |

**Interview point:** A static nested class cannot directly access instance members of the outer class because it does not have an enclosing outer object.

---

## 7. Records, Enums and Sealed Classes

Modern Java provides language features that make data modeling and inheritance more expressive.

### 7.1 Records

Records were introduced as a preview feature in Java 14 and became a permanent feature in Java 16.

A record is a concise way to define an immutable data carrier.

```java
public record Employee(
    int id,
    String name,
    String department
) {
}
```

Java automatically generates:

- Private final fields for record components
- A canonical constructor
- Accessor methods
- `equals()`
- `hashCode()`
- `toString()`

Usage:

```java
Employee employee =
    new Employee(101, "John", "IT");

System.out.println(employee.id());
System.out.println(employee.name());
```

You can also define validation logic:

```java
public record Employee(int id, String name) {

    public Employee {
        if (id <= 0) {
            throw new IllegalArgumentException("Invalid ID");
        }

        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
    }
}
```

Important points:

- Records are implicitly final.
- Records cannot extend another class.
- Records can implement interfaces.
- Record components are final, but referenced objects are not automatically deeply immutable.
- Records are suitable for DTOs and value-based data models.

**Real-world use case:** REST API request and response DTOs.

```java
public record EmployeeResponse(
    Long id,
    String name,
    String email
) {
}
```

### 7.2 Enums

An enum is a special Java type used to define a fixed set of constants.

```java
enum Status {
    PENDING,
    APPROVED,
    REJECTED
}
```

Usage:

```java
Status status = Status.APPROVED;

if (status == Status.APPROVED) {
    System.out.println("Request approved");
}
```

Enums can contain fields, constructors and methods.

```java
enum OrderStatus {

    PENDING("Order received"),
    SHIPPED("Order dispatched"),
    DELIVERED("Order completed");

    private final String description;

    OrderStatus(String description) {
        this.description = description;
    }

    public String getDescription() {
        return description;
    }
}
```

Usage:

```java
System.out.println(
    OrderStatus.SHIPPED.getDescription()
);
```

Important points:

- Enum constants are implicitly public, static and final.
- Enum constructors cannot be public or protected.
- Enums can implement interfaces.
- Enums cannot extend another class.
- Every enum implicitly extends `java.lang.Enum`.

**Real-world use cases:**

- Order status
- Payment status
- User roles
- Workflow states
- Transaction types

### 7.3 Sealed Classes

Sealed classes were introduced as a preview feature in Java 15 and became permanent in Java 17.

They restrict which classes or interfaces can extend or implement them.

```java
public sealed class Payment
    permits CardPayment, UpiPayment, CashPayment {
}
```

Permitted subclasses must specify how they participate in inheritance:

```java
public final class CardPayment extends Payment {
}

public final class UpiPayment extends Payment {
}

public non-sealed class CashPayment extends Payment {
}
```

Three options are available:

| Keyword | Meaning |
|---|---|
| `final` | Cannot be extended further |
| `sealed` | Can be extended only by permitted types |
| `non-sealed` | Removes the inheritance restriction for that branch |

Sealed interfaces are also supported.

```java
sealed interface Shape
    permits Circle, Rectangle {
}

final class Circle implements Shape {
}

final class Rectangle implements Shape {
}
```

**Real-world use cases:**

- Payment type hierarchies
- Domain event modeling
- Restricted business workflows
- Modeling a fixed set of API result types

### 7.4 Records vs Enums vs Sealed Classes

| Feature | Records | Enums | Sealed classes |
|---|---|---|---|
| Main purpose | Data carriers | Fixed constants | Controlled inheritance |
| Instances | Created with constructor | Predefined constants | Depends on subclasses |
| Inheritance | Implicitly final | Cannot extend another class | Explicitly controlled |
| Typical use | DTOs and value objects | Status and type values | Domain hierarchies |

---

## 8. Java 8, 11, 17, 21 and 25 Features

Java has evolved significantly across versions. Understanding major features helps developers write modern, maintainable and efficient applications.

### 8.1 Java 8 Features

Java 8 was a major release that introduced functional programming capabilities.

#### 1. Lambda Expressions

Lambda expressions provide a concise way to implement functional interfaces.

Before Java 8:

```java
Runnable runnable = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running");
    }
};
```

Using lambda:

```java
Runnable runnable = () ->
    System.out.println("Running");
```

#### 2. Functional Interfaces

An interface containing exactly one abstract method is called a functional interface.

```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}
```

Usage:

```java
Calculator calculator = (a, b) -> a + b;

System.out.println(calculator.add(10, 20));
```

Common built-in functional interfaces:

| Interface | Purpose |
|---|---|
| `Predicate<T>` | Accepts a value and returns boolean |
| `Function<T, R>` | Accepts a value and returns another value |
| `Consumer<T>` | Accepts a value and returns nothing |
| `Supplier<T>` | Supplies a value |
| `UnaryOperator<T>` | Takes and returns the same type |
| `BinaryOperator<T>` | Takes two values of the same type and returns that type |

#### 3. Stream API

Streams provide a declarative way to process collections.

```java
List<Integer> numbers =
    List.of(1, 2, 3, 4, 5, 6);

List<Integer> result = numbers.stream()
    .filter(n -> n % 2 == 0)
    .map(n -> n * n)
    .toList();

System.out.println(result);
```

Output:

```text
[4, 16, 36]
```

Important stream operations:

| Operation | Purpose |
|---|---|
| `filter()` | Filters elements |
| `map()` | Transforms elements |
| `flatMap()` | Flattens nested structures |
| `sorted()` | Sorts elements |
| `distinct()` | Removes duplicates |
| `collect()` | Collects stream results |
| `reduce()` | Combines elements into one result |
| `forEach()` | Performs an action on each element |

Intermediate operations are generally lazy. A terminal operation triggers stream processing.

#### 4. Default and Static Methods in Interfaces

Interfaces can contain default and static methods.

```java
interface Vehicle {

    default void start() {
        System.out.println("Vehicle started");
    }

    static void info() {
        System.out.println("Vehicle interface");
    }
}
```

#### 5. Optional

`Optional` represents a value that may or may not be present.

```java
Optional<String> name = Optional.ofNullable(null);

String result = name.orElse("Unknown");
```

Useful methods:

- `of()`
- `ofNullable()`
- `empty()`
- `isPresent()`
- `ifPresent()`
- `orElse()`
- `orElseGet()`
- `orElseThrow()`
- `map()`
- `flatMap()`

#### 6. Method References

Method references provide a shorter syntax for certain lambda expressions.

```java
List<String> names =
    List.of("John", "David", "Alex");

names.forEach(System.out::println);
```

#### 7. New Date and Time API

Java 8 introduced the `java.time` package.

Important classes:

- `LocalDate`
- `LocalTime`
- `LocalDateTime`
- `ZonedDateTime`
- `Instant`
- `Duration`
- `Period`
- `DateTimeFormatter`

```java
LocalDate today = LocalDate.now();

LocalDate nextWeek = today.plusDays(7);

System.out.println(nextWeek);
```

#### 8. CompletableFuture

Java 8 introduced `CompletableFuture` for asynchronous and composable computation.

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

future.thenApply(String::toUpperCase)
      .thenAccept(System.out::println);
```

**Java 8 summary:**

- Lambda expressions
- Functional interfaces
- Stream API
- Optional
- Method references
- Default and static interface methods
- New Date and Time API
- CompletableFuture

### 8.2 Java 11 Features

Java 11 is an LTS release.

#### 1. Standard HTTP Client API

Java 11 standardized the HTTP Client API.

```java
HttpClient client = HttpClient.newHttpClient();

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://example.com"))
    .GET()
    .build();

HttpResponse<String> response =
    client.send(
        request,
        HttpResponse.BodyHandlers.ofString()
    );

System.out.println(response.body());
```

It supports synchronous and asynchronous HTTP communication.

#### 2. String Methods

Java 11 introduced useful String methods.

```java
String text = " Java ";

System.out.println(text.isBlank());
System.out.println(text.strip());
System.out.println(text.stripLeading());
System.out.println(text.stripTrailing());
System.out.println("Java\nSpring".lines().count());
System.out.println("Java".repeat(3));
```

Important methods:

- `isBlank()`
- `strip()`
- `stripLeading()`
- `stripTrailing()`
- `lines()`
- `repeat()`

#### 3. `var` in Lambda Parameters

Java 11 allows `var` in lambda parameters.

```java
(var a, var b) -> a + b
```

This is useful when annotations need to be applied to lambda parameters.

#### 4. Files API

New convenience methods were introduced in `Files`.

```java
Path path = Files.writeString(
    Path.of("sample.txt"),
    "Hello Java 11"
);

String content = Files.readString(path);
```

#### 5. Running Java Source Files Directly

Java 11 supports launching a single source file directly.

```bash
java HelloWorld.java
```

This is useful for small programs and quick experiments.

#### 6. Flight Recorder

Java Flight Recorder became available in OpenJDK builds as a production-grade profiling and diagnostics tool.

It helps analyze:

- CPU usage
- Memory allocation
- Garbage collection
- Thread activity
- Application performance

**Java 11 summary:**

- Standard HTTP Client API
- String utility methods
- `var` in lambda parameters
- Files API improvements
- Single-file source execution
- Flight Recorder availability

### 8.3 Java 17 Features

Java 17 is an LTS release and introduced important language improvements.

#### 1. Sealed Classes

Restrict which classes can extend a parent class.

```java
sealed class Animal
    permits Dog, Cat {
}

final class Dog extends Animal {
}

final class Cat extends Animal {
}
```

#### 2. Pattern Matching for `instanceof`

Java 16 made pattern matching for `instanceof` permanent.

Before:

```java
if (obj instanceof String) {
    String value = (String) obj;
    System.out.println(value.length());
}
```

Modern approach:

```java
if (obj instanceof String value) {
    System.out.println(value.length());
}
```

It reduces explicit casting and improves readability.

#### 3. Records

Records became a permanent feature in Java 16.

```java
record Employee(int id, String name) {
}
```

#### 4. Switch Expressions

Switch expressions became permanent in Java 14.

```java
int day = 2;

String result = switch (day) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    default -> "Invalid";
};
```

#### 5. Text Blocks

Text blocks became permanent in Java 15.

```java
String json = """
    {
        "id": 101,
        "name": "John"
    }
    """;
```

They simplify multiline strings such as JSON, SQL and HTML.

#### 6. Helpful NullPointerExceptions

The JVM provides more detailed information about which expression caused a `NullPointerException`.

#### 7. Strong Encapsulation of JDK Internals

Java 17 strongly encapsulates internal JDK APIs, improving platform security and maintainability.

**Java 17 summary:**

- Sealed classes
- Pattern matching for `instanceof`
- Records
- Switch expressions
- Text blocks
- Helpful NullPointerExceptions
- Strong encapsulation of JDK internals

### 8.4 Java 21 Features

Java 21 is an LTS release and introduced major improvements in concurrency and language design.

#### 1. Virtual Threads

Virtual threads are lightweight threads managed by the JVM.

They make it easier to build applications that handle many concurrent I/O-bound tasks.

```java
try (var executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {
        executor.submit(() -> {
            System.out.println(
                Thread.currentThread()
            );
        });
    }
}
```

Advantages:

- Lightweight compared with traditional platform threads.
- Support high concurrency for blocking I/O workloads.
- Reduce the need to manage large platform-thread pools.
- Work with familiar thread-based programming models.

Important:

- Virtual threads do not make CPU-intensive tasks execute faster.
- They are not a replacement for all concurrency mechanisms.
- Avoid pooling virtual threads in the same way as platform threads.
- Use appropriate limits for database connections and external services.

#### 2. Pattern Matching for Switch

Java 21 finalized pattern matching for switch.

```java
static String describe(Object obj) {

    return switch (obj) {
        case Integer i -> "Integer: " + i;
        case String s -> "String: " + s;
        case Double d -> "Double: " + d;
        case null -> "Null value";
        default -> "Unknown type";
    };
}
```

It allows switch expressions to match values by type and pattern.

#### 3. Record Patterns

Record patterns allow record components to be extracted directly.

```java
record Point(int x, int y) {
}

static void printPoint(Object obj) {

    if (obj instanceof Point(int x, int y)) {
        System.out.println(x + ", " + y);
    }
}
```

#### 4. Sequenced Collections

Java 21 introduced interfaces for collections with a defined encounter order.

Important interfaces:

- `SequencedCollection`
- `SequencedSet`
- `SequencedMap`

They provide operations such as:

- `getFirst()`
- `getLast()`
- `addFirst()`
- `addLast()`
- `reversed()`

Example:

```java
SequencedCollection<String> names =
    new ArrayList<>(List.of("John", "David", "Alex"));

System.out.println(names.getFirst());
System.out.println(names.getLast());
System.out.println(names.reversed());
```

#### 5. String Templates

String Templates were a preview feature in Java 21, not a permanent feature. They were withdrawn in later releases and should not be treated as a stable Java feature.

#### 6. Structured Concurrency

Structured Concurrency was a preview feature in Java 21.

It helps manage related concurrent tasks as a single unit, improving cancellation, error handling and observability.

#### 7. Scoped Values

Scoped Values were also a preview feature in Java 21. They provide a mechanism for sharing immutable data across a bounded execution scope.

**Java 21 summary:**

- Virtual threads
- Pattern matching for switch
- Record patterns
- Sequenced collections
- Structured Concurrency (preview)
- Scoped Values (preview)
- String Templates (preview, later withdrawn)

### 8.5 Java 25 Features

Java 25 is an LTS release.

It includes several important language, concurrency, API and JVM improvements.

#### 1. Module Import Declarations

Java 25 makes it possible to import all public top-level types from a module using a module import declaration.

```java
import module java.base;
```

This can reduce repetitive imports when using many types from the same module.

#### 2. Compact Source Files and Instance Main Methods

Java 25 finalizes the feature that allows simpler source files without requiring developers to write a traditional class declaration and `public static void main` method.

Example:

```java
void main() {
    System.out.println("Hello Java 25");
}
```

This makes Java more approachable for beginners and small programs.

#### 3. Flexible Constructor Bodies

Java 25 finalizes flexible constructor bodies.

Statements can appear before an explicit `super()` or `this()` invocation, subject to restrictions that prevent accessing the object under construction before the superclass constructor completes.

This allows validation and preparation before invoking the parent constructor.

#### 4. Primitive Types in Patterns, `instanceof` and `switch`

Java 25 finalizes the ability to use primitive types in pattern matching, `instanceof` and switch constructs.

This improves consistency between primitive and reference type pattern handling.

#### 5. Scoped Values

Scoped Values became a permanent feature in Java 25.

They provide a way to share immutable data across a bounded execution scope, including across supported thread execution contexts.

They are useful for passing contextual information such as request IDs or security context without relying on mutable `ThreadLocal` state.

#### 6. Structured Concurrency

Structured Concurrency became a preview feature in Java 25.

It provides a structured approach to managing groups of related concurrent tasks.

#### 7. Compact Object Headers

Java 25 includes Compact Object Headers as a production feature.

This reduces the size of object headers in supported JVM configurations, potentially reducing memory usage and improving performance for object-heavy applications.

#### 8. Stable Values

Stable Values are a preview feature in Java 25.

They provide a mechanism for representing values that are initialized once and then remain stable, supporting efficient initialization patterns.

#### 9. JFR Improvements

Java Flight Recorder continues to receive improvements for monitoring and diagnosing JVM applications.

It is useful for analyzing:

- Thread behavior
- Garbage collection
- CPU utilization
- Memory allocation
- Application bottlenecks

**Java 25 summary:**

- Module import declarations
- Compact source files and instance main methods
- Flexible constructor bodies
- Primitive types in patterns
- Scoped Values (permanent)
- Structured Concurrency (preview)
- Compact Object Headers
- Stable Values (preview)

---

## 9. Java Version Comparison

| Feature | Java 8 | Java 11 | Java 17 | Java 21 | Java 25 |
|---|---|---|---|---|---|
| LTS release | No | Yes | Yes | Yes | Yes |
| Lambda expressions | Yes | Yes | Yes | Yes | Yes |
| Stream API | Yes | Yes | Yes | Yes | Yes |
| HTTP Client API | No | Yes | Yes | Yes | Yes |
| Records | No | No | Yes | Yes | Yes |
| Sealed classes | No | No | Yes | Yes | Yes |
| Pattern matching for `instanceof` | No | No | Yes | Yes | Yes |
| Switch expressions | No | No | Yes | Yes | Yes |
| Text blocks | No | No | Yes | Yes | Yes |
| Virtual threads | No | No | No | Yes | Yes |
| Record patterns | No | No | No | Yes | Yes |
| Pattern matching for switch | No | No | No | Yes | Yes |
| Sequenced collections | No | No | No | Yes | Yes |
| Scoped Values | No | No | No | Preview | Permanent |
| Structured Concurrency | No | No | No | Preview | Preview |

**Note:** The table shows the major milestones discussed here, not every feature added in each release. Some features were introduced in earlier releases as previews and became permanent later. Preview features require explicit enablement and may change between releases.

---

## 10. Practical Example: Applying Modern Java in Spring Boot

Consider an employee management application.

### DTO Using Record

```java
public record EmployeeRequest(
    String name,
    String email,
    Department department
) {
}
```

### Enum for Department

```java
public enum Department {
    IT,
    HR,
    FINANCE,
    OPERATIONS
}
```

### Sealed Result Type

```java
public sealed interface EmployeeResult
    permits EmployeeSuccess, EmployeeFailure {
}

public record EmployeeSuccess(
    Long employeeId,
    String message
) implements EmployeeResult {
}

public record EmployeeFailure(
    String error
) implements EmployeeResult {
}
```

### Stream API for Processing Employees

```java
List<String> employeeNames = employees.stream()
    .filter(employee -> employee.getDepartment() == Department.IT)
    .map(Employee::getName)
    .sorted()
    .toList();
```

### Optional for Safe Value Handling

```java
public Employee findEmployee(Long id) {
    return employeeRepository.findById(id)
        .orElseThrow(() ->
            new RuntimeException("Employee not found")
        );
}
```

These features help build readable, type-safe and maintainable applications.

---

## 11. Common Interview Questions and Answers

### Q1. What is the difference between `==` and `equals()`?

- `==` compares primitive values or object references.
- `equals()` checks logical equality when properly overridden.
- For objects, the default implementation of `equals()` behaves like reference comparison.

### Q2. Why should we override `hashCode()` when overriding `equals()`?

Hash-based collections use `hashCode()` to identify buckets and `equals()` to compare keys within a bucket. If equal objects have different hash codes, collections such as `HashMap` and `HashSet` may not behave correctly.

### Q3. Is Java pass-by-value or pass-by-reference?

Java is always pass-by-value. For objects, the copied value is the object reference, not the object itself.

### Q4. What is the difference between static and instance methods?

- Static methods belong to the class.
- Instance methods belong to objects.
- Static methods cannot directly access instance members.
- Instance methods can access both static and instance members.

### Q5. Can we override a static method?

No. Static methods are hidden, not overridden. Method resolution for static methods is based on the reference type or class used to call them.

### Q6. Can a final variable be modified?

A final variable cannot be reassigned after initialization. However, if it stores an object reference, the object's internal state may still be modified unless the object itself is immutable.

### Q7. Can an abstract class have a constructor?

Yes. An abstract class can have constructors, which are executed when a subclass object is created.

### Q8. What is the difference between an inner class and a static nested class?

- An inner class requires an enclosing outer-class instance.
- A static nested class does not require an outer-class instance.
- An inner class can directly access instance members of the outer class.

### Q9. What is the difference between a record and a normal class?

A record is designed primarily as a data carrier. It automatically provides component fields, accessors, a canonical constructor, `equals()`, `hashCode()` and `toString()`.

### Q10. Why use an enum instead of String constants?

Enums provide compile-time type safety, a fixed set of valid values and the ability to define fields and methods.

### Q11. What is the difference between a sealed class and a final class?

- A final class cannot be extended.
- A sealed class can be extended only by explicitly permitted subclasses.

### Q12. What is the difference between Java 8 and Java 17?

Java 8 introduced lambdas, streams, functional interfaces and the new Date and Time API. Java 17 includes modern language features such as records, sealed classes, pattern matching for `instanceof`, switch expressions and text blocks.

### Q13. What are virtual threads in Java 21?

Virtual threads are lightweight JVM-managed threads designed to support high concurrency, especially for I/O-bound workloads. They simplify thread-per-task programming without requiring a large number of platform threads.

### Q14. Are virtual threads always faster than platform threads?

No. Virtual threads improve scalability for workloads involving blocking operations. They do not automatically improve CPU-bound workloads or remove bottlenecks such as database connection limits.

### Q15. Which Java version should be used for a new enterprise application?

Choose an actively supported LTS release based on framework compatibility, library support, infrastructure and organizational standards. Java 21 and Java 25 are both LTS options; the newest release is not automatically the best choice for every existing system.

---

## 12. Key Takeaways

- `equals()` checks logical equality; `hashCode()` supports hash-based collections.
- Every Java class inherits from the `Object` class.
- Java always uses pass-by-value, including when passing object references.
- Access modifiers control visibility and support encapsulation.
- `static` belongs to the class, `final` restricts modification or inheritance, and `abstract` defines incomplete behavior.
- Nested classes can be static or non-static; local and anonymous inner classes are also supported.
- Records simplify immutable data-carrier definitions.
- Enums represent a fixed set of constants.
- Sealed classes restrict inheritance to permitted types.
- Java 8 introduced functional programming features and the Stream API.
- Java 11 introduced the standard HTTP Client API and useful String methods.
- Java 17 introduced permanent records, sealed classes and modern pattern-matching capabilities.
- Java 21 introduced virtual threads, record patterns and sequenced collections.
- Java 25 adds further language, concurrency and JVM improvements, including permanent Scoped Values.

**For SDE-2 interviews, focus especially on:** the `equals()`/`hashCode()` contract, HashMap behavior, pass-by-value, static method hiding, access modifiers, immutable objects, records, sealed classes, Stream API and virtual threads.

# 2.2 OOP and Advanced Object Design

Object-Oriented Programming (OOP) is a programming paradigm that organizes software around objects rather than only functions and procedures.

An object represents an entity with:
- **State:** Data stored in fields or variables.
- **Behavior:** Operations performed through methods.
- **Identity:** A distinct object reference.

Java supports four fundamental OOP principles:

1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

These principles help developers build modular, reusable, maintainable and extensible applications.

---

## 1. Encapsulation

Encapsulation is the process of combining data and the methods that operate on that data within a class while controlling direct access to the internal state.

It protects an object's state by exposing controlled methods instead of allowing unrestricted access to fields.

### 1.1 How Encapsulation Works

Encapsulation is commonly implemented using:

- Private fields.
- Public or protected methods.
- Constructors.
- Validation logic.
- Controlled state-changing operations.

### 1.2 Example

```java
public class Employee {

    private long id;
    private String name;
    private double salary;

    public Employee(long id, String name, double salary) {
        this.id = id;
        this.name = name;
        setSalary(salary);
    }

    public long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public double getSalary() {
        return salary;
    }

    public void setSalary(double salary) {
        if (salary < 0) {
            throw new IllegalArgumentException(
                "Salary cannot be negative"
            );
        }

        this.salary = salary;
    }
}
```

Usage:

```java
Employee employee =
    new Employee(101, "John", 50000);

employee.setSalary(60000);

System.out.println(employee.getSalary());
```

The salary field cannot be modified directly from outside the class. The setter validates the new value before updating it.

### 1.3 Benefits of Encapsulation

1. **Data protection:** Prevents uncontrolled modification of internal state.
2. **Validation:** Allows business rules to be enforced before changing data.
3. **Maintainability:** Internal implementation can change without affecting callers.
4. **Flexibility:** Provides controlled access through methods.
5. **Loose coupling:** Reduces dependency on internal implementation details.

### 1.4 Real-World Example: Banking Application

Consider a bank account.

```java
public class BankAccount {

    private double balance;

    public BankAccount(double initialBalance) {
        if (initialBalance < 0) {
            throw new IllegalArgumentException(
                "Invalid initial balance"
            );
        }

        this.balance = initialBalance;
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount must be positive"
            );
        }

        balance += amount;
    }

    public void withdraw(double amount) {
        if (amount <= 0 || amount > balance) {
            throw new IllegalArgumentException(
                "Invalid withdrawal"
            );
        }

        balance -= amount;
    }

    public double getBalance() {
        return balance;
    }
}
```

The caller cannot directly assign an arbitrary balance. All balance changes must go through business operations.

**Important:** Encapsulation is not simply making fields private and generating getters and setters. It is about protecting invariants and controlling how an object's state changes.

---

## 2. Inheritance

Inheritance allows one class to acquire accessible fields and methods from another class.

It establishes an **IS-A relationship** between a parent class and a child class.

### 2.1 Basic Syntax

```java
class Parent {
    void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {

    void show() {
        System.out.println("Child method");
    }
}
```

Usage:

```java
Child child = new Child();

child.display();
child.show();
```

The `Child` class inherits the accessible `display()` method from `Parent`.

### 2.2 Types of Inheritance in Java

#### 1. Single Inheritance

One child class extends one parent class.

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
    void bark() {
        System.out.println("Barking");
    }
}
```

#### 2. Multilevel Inheritance

A class inherits from a class that already inherits from another class.

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Mammal extends Animal {
    void walk() {
        System.out.println("Walking");
    }
}

class Dog extends Mammal {
    void bark() {
        System.out.println("Barking");
    }
}
```

Inheritance chain:

```text
Animal
   |
 Mammal
   |
  Dog
```

#### 3. Hierarchical Inheritance

Multiple child classes inherit from the same parent class.

```java
class Animal {
    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {
}

class Cat extends Animal {
}
```

#### 4. Multiple Inheritance

Java does not support multiple inheritance through classes.

The following is not allowed:

```java
class A {
}

class B {
}

// Compilation error:
// class C extends A, B {
// }
```

However, Java supports multiple inheritance of type through interfaces.

```java
interface Printable {
    void print();
}

interface Scannable {
    void scan();
}

class Machine implements Printable, Scannable {

    @Override
    public void print() {
        System.out.println("Printing");
    }

    @Override
    public void scan() {
        System.out.println("Scanning");
    }
}
```

### 2.3 The `super` Keyword

The `super` keyword refers to the immediate parent class.

It is commonly used to:

- Access parent-class fields.
- Call parent-class methods.
- Invoke parent-class constructors.

```java
class Parent {

    String name = "Parent";

    Parent() {
        System.out.println("Parent constructor");
    }

    void display() {
        System.out.println("Parent display");
    }
}

class Child extends Parent {

    String name = "Child";

    Child() {
        super();
        System.out.println("Child constructor");
    }

    void show() {
        System.out.println(super.name);
        super.display();
    }
}
```

Important constructor rules:

- A constructor is not inherited.
- A subclass constructor must invoke a superclass constructor.
- If no explicit constructor invocation is written, Java inserts an implicit `super()` when applicable.
- An explicit `super()` or `this()` constructor invocation must be the first statement in traditional Java constructor syntax. Java 25 supports flexible constructor bodies with additional restrictions.

### 2.4 Method Inheritance and Overriding

A subclass can reuse an inherited method or override it with specialized behavior.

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
```

### 2.5 Benefits of Inheritance

- Code reuse.
- Method overriding.
- Runtime polymorphism.
- Easier modeling of hierarchical relationships.
- Shared behavior across related classes.

### 2.6 Limitations of Inheritance

- Tight coupling between parent and child classes.
- Changes in parent classes can affect subclasses.
- Deep inheritance hierarchies become difficult to maintain.
- Inheritance can create fragile designs when used only for code reuse.

**Important:** Use inheritance when there is a genuine IS-A relationship, not simply because two classes contain similar code.

---

## 3. Polymorphism

Polymorphism means **one interface, multiple implementations**.

It allows the same method call or reference type to represent different behaviors depending on the object or arguments involved.

Java supports two major forms of polymorphism:

1. Compile-time polymorphism.
2. Runtime polymorphism.

### 3.1 Compile-Time Polymorphism

Compile-time polymorphism is achieved through method overloading.

The compiler determines which method should be called based on the method signature and argument types.

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

Usage:

```java
Calculator calculator = new Calculator();

System.out.println(calculator.add(10, 20));
System.out.println(calculator.add(10.5, 20.5));
System.out.println(calculator.add(10, 20, 30));
```

The compiler selects the appropriate overloaded method.

### 3.2 Runtime Polymorphism

Runtime polymorphism is achieved through method overriding.

The JVM determines which overridden instance method to execute based on the actual object type.

```java
class Payment {

    void pay() {
        System.out.println("Generic payment");
    }
}

class CardPayment extends Payment {

    @Override
    void pay() {
        System.out.println("Card payment");
    }
}

class UpiPayment extends Payment {

    @Override
    void pay() {
        System.out.println("UPI payment");
    }
}
```

Usage:

```java
Payment payment;

payment = new CardPayment();
payment.pay();

payment = new UpiPayment();
payment.pay();
```

Output:

```text
Card payment
UPI payment
```

Although the reference type is `Payment`, the actual object determines which overridden method executes.

### 3.3 Benefits of Polymorphism

- Flexible and extensible code.
- Reduced conditional logic.
- Easier implementation of new business behaviors.
- Supports abstraction and loose coupling.
- Enables programming against interfaces rather than concrete implementations.

### 3.4 Real-World Example: Payment Processing

```java
interface PaymentService {
    void processPayment(double amount);
}

class CardPaymentService implements PaymentService {

    @Override
    public void processPayment(double amount) {
        System.out.println("Processing card payment: " + amount);
    }
}

class UpiPaymentService implements PaymentService {

    @Override
    public void processPayment(double amount) {
        System.out.println("Processing UPI payment: " + amount);
    }
}

class PaymentProcessor {

    void process(
        PaymentService paymentService,
        double amount
    ) {
        paymentService.processPayment(amount);
    }
}
```

Usage:

```java
PaymentProcessor processor = new PaymentProcessor();

processor.process(new CardPaymentService(), 1000);
processor.process(new UpiPaymentService(), 2000);
```

The `PaymentProcessor` does not need to know the internal implementation of each payment method.

It only depends on the `PaymentService` abstraction.

---

## 4. Abstraction

Abstraction means exposing essential functionality while hiding unnecessary implementation details.

It focuses on **what an object does rather than how it does it**.

Java provides abstraction mainly through:

1. Abstract classes.
2. Interfaces.

### 4.1 Abstract Class

An abstract class is declared using the `abstract` keyword.

It can contain:

- Abstract methods.
- Concrete methods.
- Constructors.
- Instance variables.
- Static methods.
- Final methods.

Example:

```java
abstract class Vehicle {

    abstract void start();

    void stop() {
        System.out.println("Vehicle stopped");
    }
}

class Car extends Vehicle {

    @Override
    void start() {
        System.out.println("Car started");
    }
}
```

Usage:

```java
Vehicle vehicle = new Car();

vehicle.start();
vehicle.stop();
```

An abstract class cannot be instantiated directly.

### 4.2 Interface

An interface defines a contract that implementing classes must follow.

```java
interface NotificationService {

    void sendNotification(String message);
}
```

Implementation:

```java
class EmailNotificationService
        implements NotificationService {

    @Override
    public void sendNotification(String message) {
        System.out.println("Email: " + message);
    }
}

class SmsNotificationService
        implements NotificationService {

    @Override
    public void sendNotification(String message) {
        System.out.println("SMS: " + message);
    }
}
```

Usage:

```java
NotificationService service =
    new EmailNotificationService();

service.sendNotification("Welcome");
```

Modern Java interfaces can contain:

- Abstract methods.
- Default methods.
- Static methods.
- Private methods (Java 9+).

Interfaces do not have ordinary instance constructors or instance fields.

### 4.3 Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---|---|---|
| Declaration | `abstract class` | `interface` |
| Object creation | Cannot instantiate directly | Cannot instantiate directly |
| Instance variables | Supported | Not supported |
| Constructors | Supported | Not supported |
| Abstract methods | Supported | Supported |
| Concrete methods | Supported | Default, static and private methods supported |
| Inheritance | A class can extend one class | A class can implement multiple interfaces |
| Access modifiers | All applicable access modifiers | Interface members have specific rules |
| Main purpose | Shared base implementation and state | Contract or capability definition |

### 4.4 When to Use an Abstract Class

Use an abstract class when:

- Related classes share common state.
- Related classes need common constructor logic.
- You want to provide reusable base implementations.
- The classes represent a strong parent-child relationship.

Example: `Vehicle`, `Car`, `Bike`.

### 4.5 When to Use an Interface

Use an interface when:

- Different classes need to follow the same contract.
- You want multiple implementations.
- You want loose coupling.
- You want to support multiple capabilities.

Example: `Runnable`, `Serializable`, `PaymentService`.

**Interview point:** Abstraction hides implementation complexity. Encapsulation protects and controls internal state. They are related concepts but solve different problems.

---

## 5. Compile-Time vs Runtime Polymorphism

| Feature | Compile-Time Polymorphism | Runtime Polymorphism |
|---|---|---|
| Also called | Static binding / early binding | Dynamic binding / late binding |
| Achieved through | Method overloading | Method overriding |
| Method selection | Compiler | Runtime JVM dispatch |
| Inheritance required | No | Generally yes, through class inheritance or interface implementation |
| Method signature | Same name, different parameter lists | Same compatible signature in parent and child |
| Return type | Cannot distinguish overloads alone | Must be same or covariant |
| Performance | Generally direct method selection | May involve dynamic dispatch |
| Example | `add(int, int)` and `add(double, double)` | `Payment.pay()` overridden by subclasses |

### 5.1 Compile-Time Example

```java
class Printer {

    void print(int value) {
        System.out.println("Integer: " + value);
    }

    void print(String value) {
        System.out.println("String: " + value);
    }
}
```

The compiler selects the method based on the arguments.

### 5.2 Runtime Example

```java
class Animal {

    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {

    @Override
    void sound() {
        System.out.println("Dog sound");
    }
}

public class Main {

    public static void main(String[] args) {

        Animal animal = new Dog();

        animal.sound(); // Dog sound
    }
}
```

The reference type is `Animal`, but the actual object is `Dog`.

The overridden method in `Dog` executes.

### 5.3 Important Runtime Dispatch Rules

- Overridden instance methods use dynamic dispatch.
- Static methods are hidden, not overridden.
- Private methods are not overridden.
- Constructors are not overridden.
- Fields are hidden, not dynamically dispatched.
- Final methods cannot be overridden.

Example: Field hiding vs method overriding.

```java
class Parent {

    String name = "Parent";

    void display() {
        System.out.println("Parent method");
    }
}

class Child extends Parent {

    String name = "Child";

    @Override
    void display() {
        System.out.println("Child method");
    }
}

public class Main {

    public static void main(String[] args) {

        Parent obj = new Child();

        System.out.println(obj.name);
        obj.display();
    }
}
```

Output:

```text
Parent
Child method
```

Explanation:

- Field access is determined by the reference type.
- Overridden instance method execution is determined by the actual object type.

---

## 6. Method Overloading and Overriding

Both concepts allow methods with the same name but serve different purposes.

### 6.1 Method Overloading

Method overloading means defining multiple methods with the same name but different parameter lists within the same class or inherited method context.

Methods can differ by:

- Number of parameters.
- Parameter types.
- Parameter order.

Example:

```java
class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}
```

Important rules:

- Return type alone cannot distinguish overloaded methods.
- Access modifiers can differ.
- Static methods can be overloaded.
- Constructors can be overloaded.
- Overloading is resolved at compile time.

Invalid example:

```java
class Calculator {

    int calculate(int a) {
        return a;
    }

    // Compilation error:
    // Return type alone cannot overload a method.
    //
    // double calculate(int a) {
    //     return a;
    // }
}
```

### 6.2 Method Overriding

Method overriding occurs when a subclass provides its own implementation of an inherited instance method.

Example:

```java
class Employee {

    void calculateSalary() {
        System.out.println("Basic salary");
    }
}

class Manager extends Employee {

    @Override
    void calculateSalary() {
        System.out.println("Salary with bonus");
    }
}
```

Important rules:

1. The method name must match.
2. The parameter list must match.
3. The return type must be the same or covariant.
4. The overriding method cannot reduce visibility.
5. A final method cannot be overridden.
6. A private method is not overridden.
7. Static methods are hidden, not overridden.
8. Checked exceptions cannot be broadened beyond what the overridden method allows.
9. The `@Override` annotation helps the compiler verify the intended override.

### 6.3 Covariant Return Type

An overriding method can return a subtype of the original method's return type.

```java
class Animal {
}

class Dog extends Animal {
}

class AnimalFactory {

    Animal create() {
        return new Animal();
    }
}

class DogFactory extends AnimalFactory {

    @Override
    Dog create() {
        return new Dog();
    }
}
```

Here, `Dog` is a subtype of `Animal`, so the return type is valid.

### 6.4 Overloading vs Overriding

| Feature | Overloading | Overriding |
|---|---|---|
| Definition | Same method name, different parameter lists | Subclass redefines inherited instance method |
| Inheritance | Not required | Required for normal class-based overriding |
| Parameters | Must differ | Must match |
| Return type | Cannot distinguish overloads alone | Same or covariant |
| Binding | Compile time | Runtime |
| Access modifier | Can differ | Cannot reduce visibility |
| Static methods | Can be overloaded | Hidden, not overridden |
| Private methods | Can be overloaded | Not overridden |
| Final methods | Can be overloaded | Cannot be overridden |

### 6.5 Constructor Overloading

Constructors can be overloaded to support different ways of creating objects.

```java
class Employee {

    private long id;
    private String name;

    Employee() {
        this(0, "Unknown");
    }

    Employee(long id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

Constructors cannot be overridden because they are not inherited.

---

## 7. Composition vs Inheritance

Composition and inheritance are two important ways to establish relationships between classes.

### 7.1 Inheritance: IS-A Relationship

Inheritance represents a relationship where one class is a specialized type of another class.

Example:

```java
class Animal {

    void eat() {
        System.out.println("Eating");
    }
}

class Dog extends Animal {

    void bark() {
        System.out.println("Barking");
    }
}
```

A Dog IS-A Animal.

The child class inherits accessible behavior from its parent.

### 7.2 Composition: HAS-A Relationship

Composition means a class contains and uses objects of other classes to provide its functionality.

Example:

```java
class Engine {

    void start() {
        System.out.println("Engine started");
    }
}

class Car {

    private final Engine engine;

    Car(Engine engine) {
        this.engine = engine;
    }

    void startCar() {
        engine.start();
        System.out.println("Car started");
    }
}
```

A Car HAS-AN Engine.

The `Car` class delegates engine-related behavior to the `Engine` object.

### 7.3 Composition Example with Interfaces

Composition combined with interfaces makes applications more flexible.

```java
interface PaymentGateway {

    void processPayment(double amount);
}

class RazorpayGateway implements PaymentGateway {

    @Override
    public void processPayment(double amount) {
        System.out.println(
            "Razorpay payment: " + amount
        );
    }
}

class StripeGateway implements PaymentGateway {

    @Override
    public void processPayment(double amount) {
        System.out.println(
            "Stripe payment: " + amount
        );
    }
}

class PaymentService {

    private final PaymentGateway gateway;

    PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    void pay(double amount) {
        gateway.processPayment(amount);
    }
}
```

Usage:

```java
PaymentGateway gateway = new RazorpayGateway();

PaymentService service = new PaymentService(gateway);

service.pay(1000);
```

To use another payment provider, we can inject a different implementation.

```java
PaymentGateway gateway = new StripeGateway();

PaymentService service = new PaymentService(gateway);

service.pay(2000);
```

The `PaymentService` does not need to change.

### 7.4 Composition vs Aggregation

Both represent HAS-A relationships, but their ownership and lifecycle semantics differ.

| Feature | Composition | Aggregation |
|---|---|---|
| Relationship | Strong ownership | Weak ownership |
| Lifecycle | Part is typically owned by the whole | Part can exist independently |
| Dependency | Whole controls the part's lifecycle conceptually | Part may be shared |
| Example | House and its rooms in a lifecycle model | Department and employees |

Example of composition:

```java
class Engine {
}

class Car {

    private final Engine engine = new Engine();
}
```

Example of aggregation:

```java
class Employee {
}

class Department {

    private final List<Employee> employees;

    Department(List<Employee> employees) {
        this.employees = employees;
    }
}
```

The employees can exist independently of the department.

### 7.5 Composition vs Inheritance Comparison

| Feature | Inheritance | Composition |
|---|---|---|
| Relationship | IS-A | HAS-A |
| Reuse mechanism | Inherits behavior | Delegates behavior |
| Coupling | Often tighter | Usually looser |
| Flexibility | Less flexible when hierarchy is deep | More flexible through object replacement |
| Runtime behavior | Overriding and dynamic dispatch | Delegation to contained objects |
| Changes | Parent changes can affect subclasses | Components can often change independently |
| Java implementation | `extends` | Fields and object references |
| Best use | Genuine subtype relationships | Reusable capabilities and collaboration |

### 7.6 Why Prefer Composition Over Inheritance?

Composition is often preferred when the goal is code reuse rather than a genuine IS-A relationship.

Benefits:

1. Reduces tight coupling.
2. Makes dependencies replaceable.
3. Improves unit testing.
4. Supports dependency injection.
5. Avoids deep inheritance hierarchies.
6. Encourages smaller, focused classes.

However, inheritance is still appropriate when there is a meaningful subtype relationship and the subclass can correctly honor the parent class's behavioral contract.

**Interview point:** Prefer composition over inheritance when you need to reuse behavior without creating a strict parent-child relationship.

---

## 8. How OOP Principles Work Together in Spring Boot

Consider a notification system that supports email and SMS notifications.

### 8.1 Abstraction

Define a common contract.

```java
public interface NotificationService {

    void send(String message);
}
```

### 8.2 Inheritance and Polymorphism

Implement the interface with different notification providers.

```java
@Service
public class EmailNotificationService
        implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}
```

```java
@Service
public class SmsNotificationService
        implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}
```

Both classes implement the same abstraction and provide different behavior.

### 8.3 Encapsulation

The service implementation can keep internal configuration and dependencies private.

```java
@Service
public class NotificationManager {

    private final NotificationService notificationService;

    public NotificationManager(
        NotificationService notificationService
    ) {
        this.notificationService = notificationService;
    }

    public void notifyUser(String message) {
        notificationService.send(message);
    }
}
```

### 8.4 Composition and Dependency Injection

`NotificationManager` contains a reference to a `NotificationService` implementation.

Spring injects the dependency through the constructor.

This is composition and dependency injection.

**Important:** If multiple beans implement `NotificationService`, Spring needs a selection mechanism such as `@Qualifier` or `@Primary`.

### 8.5 Benefits in Enterprise Applications

These OOP principles help create:

- Replaceable implementations.
- Testable services using mocks.
- Maintainable business logic.
- Clear separation of responsibilities.
- Extensible application architecture.

---

## 9. Common Interview Questions and Answers

### Q1. What are the four pillars of OOP?

The four pillars are:

1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

They help organize software into reusable, maintainable and extensible components.

### Q2. What is the difference between encapsulation and abstraction?

- Encapsulation protects an object's internal state and controls access to it.
- Abstraction hides implementation complexity and exposes essential functionality.

Example: A bank account hides its balance behind controlled operations (encapsulation), while a payment interface exposes a common `pay()` contract without exposing provider implementation details (abstraction).

### Q3. Why does Java not support multiple inheritance through classes?

Multiple class inheritance can create ambiguity when parent classes contain the same method or state. Java avoids this complexity by allowing a class to extend only one class while implementing multiple interfaces.

### Q4. Can we overload the main method?

Yes. We can define multiple overloaded `main()` methods. However, the JVM launcher uses the recognized entry-point signature.

```java
public class Main {

    public static void main(String[] args) {
        System.out.println("Main method");
        main(10);
    }

    static void main(int value) {
        System.out.println(value);
    }
}
```

### Q5. Can we override a static method?

No. Static methods belong to the class and are resolved based on the reference type or class used to access them. A subclass can hide a static method with another static method of a compatible signature.

### Q6. Can we override a private method?

No. Private methods are not inherited as accessible subclass methods, so they cannot be overridden.

### Q7. Can we override a final method?

No. A final method cannot be overridden by a subclass.

### Q8. Can an abstract class have a constructor?

Yes. Its constructor executes when a concrete subclass object is created, as part of the superclass initialization process.

### Q9. Can an interface extend multiple interfaces?

Yes.

```java
interface A {
    void methodA();
}

interface B {
    void methodB();
}

interface C extends A, B {
}
```

### Q10. What happens if two interfaces contain the same default method?

If a class implements both interfaces and inherits conflicting default methods, it must override the conflicting method and explicitly resolve the behavior.

```java
interface A {
    default void display() {
        System.out.println("A");
    }
}

interface B {
    default void display() {
        System.out.println("B");
    }
}

class C implements A, B {

    @Override
    public void display() {
        A.super.display();
        B.super.display();
    }
}
```

### Q11. Can method overloading happen by changing only the return type?

No. The parameter list must be different. Return type alone is insufficient to distinguish overloaded methods.

### Q12. What is dynamic method dispatch?

Dynamic method dispatch is the mechanism through which the JVM selects an overridden instance method based on the actual runtime object type.

### Q13. What is the difference between IS-A and HAS-A?

- IS-A represents inheritance.
- HAS-A represents composition or aggregation.

Example:
- Dog IS-A Animal.
- Car HAS-AN Engine.

### Q14. Why is composition often preferred over inheritance?

Composition reduces tight coupling and allows behavior to be changed by replacing dependencies. It is especially useful when classes need reusable capabilities without a strict subtype relationship.

### Q15. Does Java support runtime polymorphism through interfaces?

Yes. An interface reference can point to an object of any implementing class, and overridden instance methods are selected based on the actual object type.

---

## 10. Key Takeaways

- **Encapsulation:** Protects object state through controlled access.
- **Inheritance:** Reuses and specializes behavior through an IS-A relationship.
- **Polymorphism:** Allows the same contract or method name to represent different behaviors.
- **Abstraction:** Hides implementation details and exposes essential functionality.
- **Compile-time polymorphism:** Achieved through method overloading.
- **Runtime polymorphism:** Achieved through method overriding and dynamic dispatch.
- **Overloading:** Same method name with different parameter lists.
- **Overriding:** Subclass provides a compatible implementation of an inherited instance method.
- **Composition:** Represents a HAS-A relationship and delegates behavior to other objects.
- **Aggregation:** Represents a weaker ownership relationship where contained objects can exist independently.
- **Spring Boot applications:** Commonly combine interfaces, dependency injection, composition and polymorphism to create loosely coupled services.

**For SDE-2 interviews, focus especially on:** runtime method dispatch, overloading vs overriding, static method hiding, abstract class vs interface, IS-A vs HAS-A, composition over inheritance, and how these principles are applied in Spring Boot dependency injection.

## 2.3 OOP and Advanced Object Design

This section covers important object relationships, interface design, immutability and object-creation patterns used in enterprise Java applications.

Topics include:

1. Association, aggregation and composition.
2. Interface vs abstract class.
3. Default and static interface methods.
4. Immutable object design.
5. Builder pattern.
6. Factory pattern.
7. Dependency inversion principle.

---

## 1. Association, Aggregation and Composition

Association, aggregation and composition describe relationships between objects in Object-Oriented Programming.

They help define how objects interact, share responsibilities and manage their lifecycles.

### 1.1 Association

Association represents a general relationship between two independent objects.

One object uses or interacts with another object, but neither necessarily owns the lifecycle of the other.

**Example: Teacher and Student**

A teacher teaches students, and students attend classes. Both objects can exist independently.

```java
class Teacher {

    private String name;

    Teacher(String name) {
        this.name = name;
    }

    void teach(Student student) {
        System.out.println(
            name + " teaches " + student.getName()
        );
    }
}

class Student {

    private String name;

    Student(String name) {
        this.name = name;
    }

    String getName() {
        return name;
    }
}
```

Usage:

```java
Teacher teacher = new Teacher("John");
Student student = new Student("David");

teacher.teach(student);
```

Characteristics:

- Represents a general object relationship.
- Objects can have independent lifecycles.
- Can be one-to-one, one-to-many, many-to-one or many-to-many.
- Can be unidirectional or bidirectional.

**Real-world examples:**

- Doctor and Patient.
- Customer and Product.
- Teacher and Student.
- Employee and Project.

### 1.2 Aggregation

Aggregation is a specialized form of association that represents a weak HAS-A relationship.

The containing object references another object, but the referenced object can exist independently.

**Example: Department and Employees**

A department contains employees, but employees can exist independently of a particular department.

```java
import java.util.List;

class Employee {

    private final String name;

    Employee(String name) {
        this.name = name;
    }

    String getName() {
        return name;
    }
}

class Department {

    private final List<Employee> employees;

    Department(List<Employee> employees) {
        this.employees = employees;
    }

    void displayEmployees() {
        for (Employee employee : employees) {
            System.out.println(employee.getName());
        }
    }
}
```

Usage:

```java
Employee e1 = new Employee("John");
Employee e2 = new Employee("David");

Department department =
    new Department(List.of(e1, e2));

department.displayEmployees();
```

The employees are created independently and passed into the department.

Characteristics:

- Represents a weak ownership relationship.
- Referenced objects can exist independently.
- Objects may be shared by multiple containing objects.
- Commonly implemented using object references or collections.

**Real-world examples:**

- Department and Employees.
- Team and Players.
- Library and Books.
- University and Departments.

### 1.3 Composition

Composition is a strong form of association where one object owns or controls the lifecycle of its component objects as part of its design.

**Example: House and Rooms**

```java
import java.util.List;

class Room {

    private final String name;

    Room(String name) {
        this.name = name;
    }
}

class House {

    private final List<Room> rooms;

    House() {
        this.rooms = List.of(
            new Room("Bedroom"),
            new Room("Kitchen"),
            new Room("Living Room")
        );
    }
}
```

The `House` creates and controls its room objects.

Characteristics:

- Represents a strong HAS-A relationship.
- The whole conceptually owns its parts.
- The parts are generally not shared independently.
- The whole controls the lifecycle of its components.

**Real-world examples:**

- House and Rooms.
- Order and Order Items.
- Computer and internally owned components.
- Invoice and Invoice Line Items.

### 1.4 Association vs Aggregation vs Composition

| Feature | Association | Aggregation | Composition |
|---|---|---|---|
| Relationship | General relationship | Weak HAS-A | Strong HAS-A |
| Ownership | No implied ownership | Weak ownership | Strong ownership |
| Lifecycle | Independent | Independent | Usually controlled by whole |
| Object sharing | Possible | Possible | Usually not shared |
| Dependency | Objects interact | Container references parts | Whole owns components |
| Example | Teacher and Student | Department and Employee | House and Room |

### 1.5 UML Representation

In UML class diagrams, these relationships are commonly represented as:

```text
Association:
Teacher -------- Student

Aggregation:
Department o---- Employee

Composition:
House *--------- Room
```

- `--------` represents association.
- `o` represents aggregation.
- `*` represents composition.

**Interview point:** Aggregation and composition are both specialized associations. The main distinction is ownership and lifecycle responsibility.

**Important:** Java does not have separate language keywords for association, aggregation or composition. These are object-design concepts represented through references and lifecycle management.

---

## 2. Interface vs Abstract Class

Both interfaces and abstract classes support abstraction in Java, but they serve different design purposes.

### 2.1 Interface

An interface defines a contract that implementing classes must follow.

It is useful when unrelated classes need to provide the same capability.

```java
interface PaymentService {

    void processPayment(double amount);
}
```

Implementations:

```java
class CardPaymentService implements PaymentService {

    @Override
    public void processPayment(double amount) {
        System.out.println("Card payment: " + amount);
    }
}

class UpiPaymentService implements PaymentService {

    @Override
    public void processPayment(double amount) {
        System.out.println("UPI payment: " + amount);
    }
}
```

Usage:

```java
PaymentService paymentService =
    new CardPaymentService();

paymentService.processPayment(1000);
```

### 2.2 Abstract Class

An abstract class provides a common base for related classes.

It can contain shared state, constructors, abstract methods and concrete methods.

```java
abstract class Payment {

    protected double amount;

    Payment(double amount) {
        this.amount = amount;
    }

    abstract void processPayment();

    void printAmount() {
        System.out.println("Amount: " + amount);
    }
}
```

Implementation:

```java
class CardPayment extends Payment {

    CardPayment(double amount) {
        super(amount);
    }

    @Override
    void processPayment() {
        System.out.println(
            "Processing card payment: " + amount
        );
    }
}
```

### 2.3 Detailed Comparison

| Feature | Interface | Abstract Class |
|---|---|---|
| Declaration | `interface` | `abstract class` |
| Methods | Abstract, default, static and private methods | Abstract and concrete methods |
| Instance variables | Not supported | Supported |
| Fields | Implicitly `public static final` | Can have different access modifiers |
| Constructor | Not supported | Supported |
| Multiple inheritance | A class can implement multiple interfaces | A class can extend only one class |
| Access modifiers | Interface methods have specific visibility rules | All applicable access modifiers |
| State management | No ordinary instance state | Can maintain instance state |
| Inheritance keyword | `implements` | `extends` |
| Main purpose | Define a contract or capability | Share state and implementation |

### 2.4 When to Use an Interface

Use an interface when:

- Multiple unrelated classes need the same contract.
- You want loosely coupled components.
- You need multiple implementations.
- You want dependency injection.
- You want to define capabilities.

Example:

```java
interface NotificationService {
    void send(String message);
}
```

Possible implementations:

- EmailNotificationService
- SmsNotificationService
- PushNotificationService

### 2.5 When to Use an Abstract Class

Use an abstract class when:

- Related classes share common state.
- Common constructor logic is required.
- Some functionality should be implemented once.
- Subclasses represent specialized forms of a common base type.

Example:

```java
abstract class Employee {

    protected String name;
    protected double salary;

    Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }

    abstract double calculateBonus();

    void displayDetails() {
        System.out.println(name + ": " + salary);
    }
}
```

### 2.6 Can a Class Extend an Abstract Class and Implement Multiple Interfaces?

Yes.

```java
interface Printable {
    void print();
}

interface Exportable {
    void export();
}

abstract class Document {

    abstract void create();
}

class PdfDocument extends Document
        implements Printable, Exportable {

    @Override
    void create() {
        System.out.println("Creating PDF");
    }

    @Override
    public void print() {
        System.out.println("Printing PDF");
    }

    @Override
    public void export() {
        System.out.println("Exporting PDF");
    }
}
```

**Interview point:** Prefer interfaces for contracts and abstractions. Use abstract classes when related classes need shared state or common implementation.

---

## 3. Default and Static Interface Methods

Before Java 8, interfaces primarily contained abstract methods and constants.

Java 8 introduced default and static methods to support interface evolution and reusable behavior.

Java 9 later introduced private methods in interfaces.

### 3.1 Default Methods

A default method is an interface method with an implementation.

It is declared using the `default` keyword.

```java
interface Vehicle {

    void start();

    default void stop() {
        System.out.println("Vehicle stopped");
    }
}
```

Implementation:

```java
class Car implements Vehicle {

    @Override
    public void start() {
        System.out.println("Car started");
    }
}
```

Usage:

```java
Vehicle vehicle = new Car();

vehicle.start();
vehicle.stop();
```

Output:

```text
Car started
Vehicle stopped
```

The implementing class inherits the default implementation without needing to override it.

### 3.2 Why Were Default Methods Introduced?

Default methods allow developers to add new behavior to existing interfaces without forcing every existing implementation to implement the new method.

Example:

Suppose an interface already has multiple implementations.

```java
interface Payment {

    void pay(double amount);
}
```

Later, a new method is required.

Without a default method, adding an abstract method would require existing implementations to provide an implementation.

Using a default method:

```java
interface Payment {

    void pay(double amount);

    default void printReceipt() {
        System.out.println("Receipt generated");
    }
}
```

Existing implementations can continue working without modification.

### 3.3 Static Methods in Interfaces

Static interface methods belong to the interface itself.

They are called using the interface name.

```java
interface PaymentUtils {

    static boolean isValidAmount(double amount) {
        return amount > 0;
    }
}
```

Usage:

```java
boolean valid =
    PaymentUtils.isValidAmount(1000);

System.out.println(valid);
```

Important points:

- Static interface methods belong to the interface.
- They are not inherited as callable static methods by implementing classes.
- They are called using the interface name.
- They cannot be overridden as instance methods.

### 3.4 Private Methods in Interfaces

Java 9 introduced private methods in interfaces.

They allow code reuse between default and static methods.

```java
interface Notification {

    default void sendEmail() {
        validate();
        System.out.println("Sending email");
    }

    default void sendSms() {
        validate();
        System.out.println("Sending SMS");
    }

    private void validate() {
        System.out.println("Validating notification");
    }
}
```

Private interface methods cannot be accessed directly by implementing classes.

### 3.5 Default vs Static vs Private Interface Methods

| Feature | Default | Static | Private |
|---|---|---|---|
| Introduced | Java 8 | Java 8 | Java 9 |
| Method body | Yes | Yes | Yes |
| Access | Public by default | Public by default | Private |
| Called through | Object reference | Interface name | Other methods in interface |
| Overriding | Can be overridden | Cannot be overridden as instance method | Cannot be overridden |
| Main purpose | Provide inherited behavior | Interface-level utility | Reuse internal interface logic |

### 3.6 What Happens When Two Interfaces Have the Same Default Method?

If a class implements two interfaces with conflicting default methods, it must override the method and resolve the conflict.

```java
interface A {

    default void display() {
        System.out.println("A");
    }
}

interface B {

    default void display() {
        System.out.println("B");
    }
}

class C implements A, B {

    @Override
    public void display() {
        A.super.display();
        B.super.display();
    }
}
```

Output:

```text
A
B
```

### 3.7 Default Method Resolution Rules

When multiple inherited implementations exist, Java follows these important rules:

1. A concrete class method takes precedence over an interface default method.
2. A more specific interface's default method takes precedence over a less specific parent interface's method.
3. If unrelated interfaces provide conflicting defaults, the implementing class must resolve the conflict.

**Interview point:** Default methods support backward-compatible interface evolution. Static methods provide interface-level utilities, while private methods avoid duplicated logic inside the interface.

---

## 4. Immutable Object Design

An immutable object is an object whose observable state cannot change after it has been created.

Once initialized, its field values remain unchanged throughout its lifetime.

Examples from Java:

- `String`
- `Integer`
- `Long`
- `BigDecimal`
- `LocalDate`
- `LocalDateTime`

### 4.1 How to Create an Immutable Class

Common design rules:

1. Make the class `final` to prevent subclassing.
2. Make fields `private`.
3. Make fields `final`.
4. Initialize fields through the constructor.
5. Do not provide setters.
6. Validate constructor inputs.
7. Use defensive copies for mutable objects.
8. Do not expose mutable internal references.

### 4.2 Basic Immutable Class

```java
public final class Employee {

    private final long id;
    private final String name;
    private final double salary;

    public Employee(
        long id,
        String name,
        double salary
    ) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public double getSalary() {
        return salary;
    }
}
```

There are no setters, and the fields cannot be reassigned after construction.

### 4.3 Problem with Mutable Fields

Consider the following class:

```java
public final class Employee {

    private final List<String> skills;

    public Employee(List<String> skills) {
        this.skills = skills;
    }

    public List<String> getSkills() {
        return skills;
    }
}
```

This class is not deeply immutable.

The caller can modify the original list:

```java
List<String> skills = new ArrayList<>();
skills.add("Java");

Employee employee = new Employee(skills);

skills.add("Spring Boot");
```

The employee's internal list also changes.

The caller can also modify it through the getter:

```java
employee.getSkills().add("Kafka");
```

Both operations violate the intended immutability.

### 4.4 Correct Immutable Design Using Defensive Copies

```java
public final class Employee {

    private final long id;
    private final String name;
    private final List<String> skills;

    public Employee(
        long id,
        String name,
        List<String> skills
    ) {
        this.id = id;
        this.name = name;
        this.skills = List.copyOf(skills);
    }

    public long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public List<String> getSkills() {
        return skills;
    }
}
```

`List.copyOf()` creates an unmodifiable snapshot of the input collection.

Now:

- Changes to the original list do not affect the employee.
- The returned list cannot be modified.
- The list structure remains unchanged.

**Important:** `List.copyOf()` provides an unmodifiable collection, but it does not make mutable elements inside that collection immutable. Deep immutability requires copying or protecting those elements as well.

### 4.5 Defensive Copying with Arrays

Arrays are mutable, so returning an internal array directly exposes internal state.

```java
public final class Student {

    private final int[] marks;

    public Student(int[] marks) {
        this.marks = marks.clone();
    }

    public int[] getMarks() {
        return marks.clone();
    }
}
```

Both constructor input and getter output are copied.

### 4.6 Benefits of Immutable Objects

1. **Thread safety:** Immutable state can be safely shared between threads without synchronization for state changes.
2. **Predictability:** Objects cannot unexpectedly change.
3. **Simpler debugging:** State remains stable after construction.
4. **Safe sharing:** Objects can be shared across application components.
5. **Hash-based collection safety:** Equality-related fields cannot change after insertion.
6. **Caching:** Immutable values are easier to cache.

### 4.7 Immutable Objects and Multithreading

Immutable objects are particularly useful in concurrent applications.

```java
public record UserContext(
    String userId,
    String requestId,
    String role
) {
}
```

A `UserContext` record containing immutable component types can safely be shared between multiple threads.

No synchronization is needed to protect its record components from reassignment.

### 4.8 Immutable vs Unmodifiable

| Feature | Immutable Object | Unmodifiable Collection |
|---|---|---|
| State changes | Cannot change | Collection cannot be modified through that view |
| Internal data | Must be protected | Underlying data may still change |
| Defensive copying | Often required | Not always performed |
| Example | `String` | `Collections.unmodifiableList()` |
| Deep immutability | Depends on all referenced objects | Not guaranteed |

**Interview point:** Making fields `final` does not automatically make an object immutable. Mutable referenced objects must also be protected.

---

## 5. Builder Pattern

The Builder Pattern is a creational design pattern used to construct complex objects step by step.

It is especially useful when a class has many optional parameters.

### 5.1 Problem Without Builder Pattern

Consider a class with multiple constructor parameters.

```java
class Employee {

    private long id;
    private String name;
    private String email;
    private String department;
    private String location;
    private double salary;

    Employee(
        long id,
        String name,
        String email,
        String department,
        String location,
        double salary
    ) {
        this.id = id;
        this.name = name;
        this.email = email;
        this.department = department;
        this.location = location;
        this.salary = salary;
    }
}
```

Object creation:

```java
Employee employee = new Employee(
    101,
    "John",
    "john@example.com",
    "IT",
    "Bengaluru",
    80000
);
```

Problems:

- Difficult to remember parameter order.
- Difficult to handle optional fields.
- Constructors become lengthy.
- Code becomes less readable.

### 5.2 Builder Pattern Implementation

```java
public class Employee {

    private final long id;
    private final String name;
    private final String email;
    private final String department;
    private final String location;
    private final double salary;

    private Employee(Builder builder) {
        this.id = builder.id;
        this.name = builder.name;
        this.email = builder.email;
        this.department = builder.department;
        this.location = builder.location;
        this.salary = builder.salary;
    }

    public static class Builder {

        private final long id;
        private final String name;

        private String email;
        private String department;
        private String location;
        private double salary;

        public Builder(long id, String name) {
            this.id = id;
            this.name = name;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public Builder department(String department) {
            this.department = department;
            return this;
        }

        public Builder location(String location) {
            this.location = location;
            return this;
        }

        public Builder salary(double salary) {
            this.salary = salary;
            return this;
        }

        public Employee build() {
            if (name == null || name.isBlank()) {
                throw new IllegalArgumentException(
                    "Name is required"
                );
            }

            return new Employee(this);
        }
    }
}
```

### 5.3 Usage

```java
Employee employee = new Employee.Builder(101, "John")
    .email("john@example.com")
    .department("IT")
    .location("Bengaluru")
    .salary(80000)
    .build();
```

This approach makes object creation readable and supports optional properties.

### 5.4 Builder Pattern Flow

```text
Client
  |
  v
Create Builder
  |
  v
Set Required Parameters
  |
  v
Set Optional Parameters
  |
  v
Call build()
  |
  v
Validate Input
  |
  v
Create Final Object
```

### 5.5 Benefits of Builder Pattern

- Improves readability.
- Avoids telescoping constructors.
- Handles optional parameters.
- Supports immutable object creation.
- Centralizes validation.
- Makes complex object construction easier.

### 5.6 Common Real-World Examples

**Java HTTP Client:**

```java
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://example.com"))
    .GET()
    .build();
```

**Spring Boot applications:**

Builders are commonly used for:

- DTO construction.
- Configuration objects.
- Complex domain objects.
- Test data creation.
- API request objects.

### 5.7 Builder Pattern vs Constructor

| Feature | Constructor | Builder |
|---|---|---|
| Object creation | Direct | Step by step |
| Optional parameters | Can become difficult to manage | Easy to manage |
| Readability | Can decrease with many parameters | Usually better |
| Validation | Constructor | Usually centralized in `build()` |
| Immutability | Supported | Supported |
| Best use | Simple objects | Complex objects with optional fields |

**Interview point:** Builder is useful when object creation involves many optional parameters or validation rules.

---

## 6. Factory Pattern

The Factory Pattern is a creational design pattern that centralizes object creation.

Instead of allowing client code to instantiate concrete classes directly, a factory decides which implementation to create and return.

### 6.1 Problem Without Factory Pattern

Suppose an application supports multiple notification types.

```java
class EmailNotification {
    void send() {
        System.out.println("Email sent");
    }
}

class SmsNotification {
    void send() {
        System.out.println("SMS sent");
    }
}
```

Client code directly creates implementations:

```java
String type = "EMAIL";

if (type.equals("EMAIL")) {
    EmailNotification notification =
        new EmailNotification();

    notification.send();
} else if (type.equals("SMS")) {
    SmsNotification notification =
        new SmsNotification();

    notification.send();
}
```

Problems:

- Client code depends on concrete classes.
- Object creation logic is duplicated.
- Adding new implementations requires changing multiple locations.
- Testing becomes harder.

### 6.2 Factory Pattern Implementation

First, define an abstraction.

```java
interface NotificationService {
    void send(String message);
}
```

Implementations:

```java
class EmailNotificationService
        implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class SmsNotificationService
        implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}
```

Create the factory:

```java
class NotificationFactory {

    public static NotificationService create(String type) {

        return switch (type.toUpperCase()) {

            case "EMAIL" ->
                new EmailNotificationService();

            case "SMS" ->
                new SmsNotificationService();

            default ->
                throw new IllegalArgumentException(
                    "Unsupported notification type"
                );
        };
    }
}
```

Client code:

```java
NotificationService service =
    NotificationFactory.create("EMAIL");

service.send("Welcome to our application");
```

The client depends on `NotificationService`, not on the concrete implementation.

### 6.3 Factory Pattern Flow

```text
Client
  |
  v
NotificationFactory
  |
  v
Read Notification Type
  |
  v
Select Implementation
  |
  +------ EmailNotificationService
  |
  +------ SmsNotificationService
  |
  v
Return NotificationService
  |
  v
Client Calls send()
```

### 6.4 Types of Factory-Related Patterns

#### 1. Simple Factory

A central class or method creates objects based on input.

This is commonly called a Simple Factory, although it is not one of the original GoF design patterns.

#### 2. Factory Method Pattern

Defines a creation method in a creator abstraction and allows subclasses to decide which concrete product to instantiate.

```java
interface Notification {
    void send();
}

class EmailNotification implements Notification {

    @Override
    public void send() {
        System.out.println("Email sent");
    }
}

abstract class NotificationCreator {

    abstract Notification createNotification();

    void notifyUser() {
        Notification notification =
            createNotification();

        notification.send();
    }
}

class EmailNotificationCreator
        extends NotificationCreator {

    @Override
    Notification createNotification() {
        return new EmailNotification();
    }
}
```

#### 3. Abstract Factory Pattern

Provides an interface for creating families of related objects without specifying their concrete classes.

Example: Creating UI components for different operating systems.

```java
interface Button {
    void render();
}

interface Checkbox {
    void render();
}

interface UIFactory {
    Button createButton();

    Checkbox createCheckbox();
}
```

Different factories can create Windows-style or Linux-style UI components.

### 6.5 Factory vs Builder

| Feature | Factory | Builder |
|---|---|---|
| Main purpose | Decide which object to create | Construct a complex object step by step |
| Focus | Object selection and creation | Object construction |
| Parameters | Often type or configuration | Individual object properties |
| Complexity | Usually hides implementation selection | Usually handles complex configuration |
| Example | Payment provider factory | Employee builder |

**Interview point:** Use Factory when object creation depends on type or implementation selection. Use Builder when an object requires complex or optional configuration.

---

## 7. Dependency Inversion Principle (DIP)

The Dependency Inversion Principle is one of the five SOLID principles.

It states:

1. High-level modules should not depend directly on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend on details. Details should depend on abstractions.

In simple terms, business logic should depend on interfaces or abstractions rather than concrete implementation classes.

### 7.1 Problem Without Dependency Inversion

Consider a payment service that directly creates a concrete payment gateway.

```java
class RazorpayGateway {

    void pay(double amount) {
        System.out.println(
            "Razorpay payment: " + amount
        );
    }
}

class PaymentService {

    private final RazorpayGateway gateway =
        new RazorpayGateway();

    void processPayment(double amount) {
        gateway.pay(amount);
    }
}
```

Problems:

- `PaymentService` is tightly coupled to `RazorpayGateway`.
- Replacing Razorpay with another provider requires changing the service.
- Unit testing becomes difficult.
- Business logic depends on infrastructure details.

### 7.2 Apply Dependency Inversion

Step 1: Define an abstraction.

```java
interface PaymentGateway {

    void pay(double amount);
}
```

Step 2: Create implementations.

```java
class RazorpayGateway implements PaymentGateway {

    @Override
    public void pay(double amount) {
        System.out.println(
            "Razorpay payment: " + amount
        );
    }
}

class StripeGateway implements PaymentGateway {

    @Override
    public void pay(double amount) {
        System.out.println(
            "Stripe payment: " + amount
        );
    }
}
```

Step 3: Make the high-level service depend on the abstraction.

```java
class PaymentService {

    private final PaymentGateway gateway;

    PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    void processPayment(double amount) {
        gateway.pay(amount);
    }
}
```

Step 4: Inject the implementation.

```java
PaymentGateway gateway = new RazorpayGateway();

PaymentService service =
    new PaymentService(gateway);

service.processPayment(1000);
```

Now the implementation can be replaced without modifying `PaymentService`.

### 7.3 Dependency Inversion Architecture

```text
       High-Level Module
        PaymentService
              |
              v
       PaymentGateway
          Interface
              ^
              |
       Low-Level Modules
       /             \
RazorpayGateway   StripeGateway
```

Both high-level and low-level modules depend on the `PaymentGateway` abstraction.

### 7.4 Dependency Inversion vs Dependency Injection

These concepts are related but different.

**Dependency Inversion Principle (DIP):**

An architectural design principle that says modules should depend on abstractions rather than concrete implementations.

**Dependency Injection (DI):**

A technique for supplying an object's dependencies from outside instead of creating them internally.

Example:

```java
class PaymentService {

    private final PaymentGateway gateway;

    PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

Here, constructor injection is used to provide the dependency.

### 7.5 Types of Dependency Injection

#### 1. Constructor Injection

Dependencies are provided through the constructor.

```java
@Service
class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

This is generally preferred in Spring applications because it supports required dependencies and makes objects easier to test.

#### 2. Setter Injection

Dependencies are provided through setter methods.

```java
@Service
class PaymentService {

    private PaymentGateway gateway;

    @Autowired
    public void setGateway(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

Useful for optional or changeable dependencies, although mutable dependencies should be used carefully.

#### 3. Field Injection

Dependencies are injected directly into fields.

```java
@Service
class PaymentService {

    @Autowired
    private PaymentGateway gateway;
}
```

Field injection is generally discouraged because dependencies are less explicit and direct unit testing becomes harder.

### 7.6 Dependency Inversion in Spring Boot

Spring manages object creation and dependency injection through its IoC container.

Interface:

```java
public interface NotificationService {
    void send(String message);
}
```

Implementation:

```java
@Service
public class EmailNotificationService
        implements NotificationService {

    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}
```

Consumer:

```java
@Service
public class NotificationManager {

    private final NotificationService notificationService;

    public NotificationManager(
        NotificationService notificationService
    ) {
        this.notificationService = notificationService;
    }

    public void notifyUser(String message) {
        notificationService.send(message);
    }
}
```

Spring injects the implementation into the consumer.

If multiple implementations exist, use `@Qualifier` or `@Primary` to select the required bean.

### 7.7 Benefits of Dependency Inversion

- Loose coupling.
- Easier unit testing.
- Replaceable implementations.
- Better maintainability.
- Better separation of business and infrastructure logic.
- Improved extensibility.
- Easier integration with external services.

**Interview point:** DIP is a principle, while DI is a technique used to implement that principle. Spring's IoC container provides dependency injection.

---

## 8. How These Concepts Work Together in an Enterprise Application

Consider an enterprise payment processing system.

A typical design might look like this:

```text
PaymentController
       |
       v
PaymentService
       |
       v
PaymentGateway (Interface)
       |
       +-------------------+
       |                   |
       v                   v
RazorpayGateway       StripeGateway
```

The design uses several OOP and object-design principles:

| Concept | Application |
|---|---|
| Association | PaymentService interacts with PaymentGateway |
| Composition | PaymentService holds a reference to its gateway dependency |
| Interface | Defines the payment gateway contract |
| Polymorphism | Different gateways provide different implementations |
| Encapsulation | Payment service controls its internal dependencies |
| Factory | Can select a gateway based on payment configuration |
| Builder | Can construct complex payment request objects |
| Immutability | Payment request objects can be immutable records |
| Dependency inversion | Business logic depends on PaymentGateway, not a provider implementation |
| Dependency injection | Spring injects the selected gateway |

Example immutable request:

```java
public record PaymentRequest(
    String orderId,
    double amount,
    String currency
) {
}
```

Example service:

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }

    public void process(PaymentRequest request) {

        if (request.amount() <= 0) {
            throw new IllegalArgumentException(
                "Invalid payment amount"
            );
        }

        gateway.pay(request.amount());
    }
}
```

This structure makes it easier to add new payment providers without changing the core business logic.

---

## 9. Common Interview Questions and Answers

### Q1. What is the difference between association, aggregation and composition?

- Association represents a general relationship between objects.
- Aggregation represents a weak HAS-A relationship where objects have independent lifecycles.
- Composition represents strong ownership where the containing object controls the lifecycle of its components.

### Q2. Does Java directly support aggregation and composition?

No. Java does not provide dedicated keywords for these relationships. They are implemented through object references, constructors, fields and lifecycle management.

### Q3. What is the difference between an interface and an abstract class?

An interface defines a contract and supports multiple implementation inheritance. An abstract class can maintain instance state, provide constructors and share common implementation among related subclasses.

### Q4. Can an interface have a constructor?

No. Interfaces cannot have ordinary constructors because they cannot be instantiated.

### Q5. Why were default methods introduced in Java 8?

They allow developers to add new behavior to existing interfaces without requiring every existing implementing class to provide an implementation.

### Q6. Can we override a default interface method?

Yes. An implementing class can override an inherited default method.

### Q7. Can a static interface method be inherited by an implementing class?

No. Static interface methods belong to the interface and are accessed using the interface name.

### Q8. Can an interface contain private methods?

Yes. Java 9 introduced private interface methods to share implementation logic between default and static methods.

### Q9. What makes an object immutable?

Its observable state cannot change after construction. This requires protecting both direct fields and mutable objects referenced by those fields.

### Q10. Is a class immutable if all its fields are final?

Not necessarily. A final reference cannot be reassigned, but the referenced object may still be mutable. Defensive copying and immutable field types are important.

### Q11. Why is String immutable in Java?

String immutability supports safe sharing, predictable behavior, string-pool reuse, hash-code caching and security-sensitive operations.

### Q12. What is defensive copying?

Defensive copying means creating copies of mutable objects when receiving or returning them so external code cannot modify internal state.

### Q13. What is the Builder Pattern?

Builder is a creational design pattern that constructs complex objects step by step. It is useful when an object has multiple optional parameters or requires validation.

### Q14. What is the Factory Pattern?

Factory centralizes object creation and hides concrete implementation selection from client code.

### Q15. What is the difference between Factory Method and Abstract Factory?

- Factory Method delegates the creation of a product to subclasses.
- Abstract Factory creates families of related products through a common factory abstraction.

### Q16. What is Dependency Inversion?

It is a SOLID principle stating that high-level and low-level modules should depend on abstractions rather than directly depending on each other.

### Q17. What is the difference between Dependency Inversion and Dependency Injection?

- Dependency Inversion is an architectural principle.
- Dependency Injection is a technique for supplying dependencies externally.

### Q18. Why is constructor injection preferred in Spring Boot?

Constructor injection makes required dependencies explicit, supports immutable dependency references, improves unit testing and prevents partially initialized objects.

### Q19. Can we use both inheritance and composition in the same application?

Yes. They solve different design problems. Inheritance models subtype relationships, while composition models collaboration and ownership between objects.

### Q20. Which design pattern is useful for creating immutable objects?

The Builder Pattern is useful for constructing immutable objects with multiple optional fields. The object can be created only after the builder validates and supplies the required values.

---

## 10. Key Takeaways

- **Association:** General relationship between independent objects.
- **Aggregation:** Weak HAS-A relationship with independent object lifecycles.
- **Composition:** Strong ownership relationship where the whole controls component lifecycles.
- **Interface:** Defines contracts and supports multiple implementations.
- **Abstract class:** Provides shared state, constructors and reusable implementation.
- **Default methods:** Allow interfaces to provide inherited behavior.
- **Static interface methods:** Provide interface-level utility methods.
- **Private interface methods:** Reuse internal interface logic.
- **Immutable objects:** Cannot change their observable state after construction.
- **Defensive copying:** Protects immutable objects from external mutation.
- **Builder Pattern:** Creates complex objects step by step.
- **Factory Pattern:** Centralizes object creation and implementation selection.
- **Dependency Inversion:** Makes high-level business logic depend on abstractions.
- **Dependency Injection:** Supplies dependencies from outside an object.
- **Spring Boot:** Uses interfaces, constructor injection and IoC to build loosely coupled applications.

**For SDE-2 interviews, focus especially on:** aggregation vs composition, interface vs abstract class, default method conflict resolution, deep vs shallow immutability, defensive copying, Builder vs Factory, Factory Method vs Abstract Factory, and Dependency Inversion vs Dependency Injection.
# 2.3 Collections Framework

The Java Collections Framework (JCF) provides a standard set of interfaces, classes, and algorithms to store, retrieve, manipulate, and process groups of objects.

It helps developers avoid implementing common data structures manually and provides optimized implementations for operations such as searching, sorting, insertion, deletion, and traversal.

## 1. Collection Hierarchy

The Collections Framework is primarily built around two root interfaces:

- `Collection<E>` – Represents a group of individual elements.
- `Map<K, V>` – Represents key-value pairs. It is part of the Collections Framework but does not extend the `Collection` interface.

### Simplified Collection Hierarchy

```text
                         Iterable
                            |
                        Collection
                            |
          +-----------------+-----------------+
          |                 |                 |
         List              Set              Queue
          |                 |                 |
     +----+----+       +----+----+        +----+----+
     |         |       |         |        |         |
 ArrayList LinkedList HashSet LinkedHashSet PriorityQueue
     |                 |
   Vector           SortedSet
     |                 |
  Stack             NavigableSet
                       |
                     TreeSet


                         Map
                          |
             +------------+------------+
             |            |            |
          HashMap      Hashtable   SortedMap
             |                         |
       LinkedHashMap              NavigableMap
                                       |
                                     TreeMap
```

Additional implementations include:

- `ConcurrentHashMap`
- `CopyOnWriteArrayList`
- `ConcurrentLinkedQueue`
- `ArrayDeque`
- `WeakHashMap`
- `IdentityHashMap`
- `EnumMap`

### Important Interfaces

| Interface | Purpose | Allows duplicates? | Maintains order? |
|---|---|---|---|
| List | Ordered collection | Yes | Yes |
| Set | Unique elements | No | Depends on implementation |
| Queue | Processing elements, commonly FIFO | Yes | Depends on implementation |
| Deque | Insertion and removal from both ends | Yes | Yes |
| Map | Key-value storage | Keys are unique | Depends on implementation |

**Important:** `Map` is not a subtype of `Collection`. It has its own hierarchy.

### Collection vs Collections

These two terms are different:

| Collection | Collections |
|---|---|
| An interface | A utility class |
| Represents a group of objects | Provides utility methods |
| Part of the collection hierarchy | Contains static methods |
| Examples: List, Set, Queue | Examples: sort(), reverse(), min(), max() |

Example:

```java
List<Integer> numbers = new ArrayList<>();

numbers.add(30);
numbers.add(10);
numbers.add(20);

Collections.sort(numbers);

System.out.println(numbers); // [10, 20, 30]
```

## 2. List, Set, Queue and Map

### 2.1 List

`List` is an ordered collection that allows duplicate elements and supports index-based access.

Important implementations:

- `ArrayList`
- `LinkedList`
- `Vector`
- `Stack` (legacy; extends Vector)

Example:

```java
List<String> names = new ArrayList<>();

names.add("Sumit");
names.add("Rahul");
names.add("Amit");
names.add("Sumit");

System.out.println(names.get(0)); // Sumit
System.out.println(names);        // [Sumit, Rahul, Amit, Sumit]
```

Characteristics:

- Maintains insertion order.
- Allows duplicate elements.
- Allows multiple null elements in implementations such as ArrayList.
- Supports index-based access.
- Provides methods such as `add()`, `get()`, `set()`, `remove()` and `contains()`.

### ArrayList vs LinkedList

| Feature | ArrayList | LinkedList |
|---|---|---|
| Internal structure | Dynamic array | Doubly linked list |
| Random access | O(1) | O(n) |
| Add at end | Amortized O(1) | O(1) |
| Insert at beginning | O(n) | O(1) |
| Remove from beginning | O(n) | O(1) |
| Search by value | O(n) | O(n) |
| Memory overhead | Lower | Higher |
| Cache locality | Better | Poorer |

The insertion and deletion complexities depend on the position and whether the required node or index is already known.

### 2.2 Set

`Set` is a collection that does not allow duplicate elements.

Important implementations:

- `HashSet`
- `LinkedHashSet`
- `TreeSet`
- `EnumSet`

Example:

```java
Set<String> technologies = new HashSet<>();

technologies.add("Java");
technologies.add("Spring Boot");
technologies.add("Kafka");
technologies.add("Java");

System.out.println(technologies);
```

The duplicate `"Java"` is not added.

Characteristics depend on the implementation:

| Implementation | Ordering | Internal structure |
|---|---|---|
| HashSet | No guaranteed order | HashMap |
| LinkedHashSet | Insertion order | Hash table + linked list |
| TreeSet | Sorted order | Red-black tree |
| EnumSet | Enum declaration order | Bit-vector representation |

Important points:

- A Set guarantees uniqueness according to its equality rules.
- HashSet generally allows one null element.
- TreeSet generally does not allow null with its natural ordering.
- TreeSet operations such as `add()`, `remove()` and `contains()` are O(log n).

Example:

```java
Set<Integer> numbers = new TreeSet<>();

numbers.add(30);
numbers.add(10);
numbers.add(20);
numbers.add(10);

System.out.println(numbers); // [10, 20, 30]
```

### 2.3 Queue

`Queue` is designed to hold elements before processing.

A common queue behavior is FIFO (First In, First Out).

Important implementations:

- `LinkedList`
- `PriorityQueue`
- `ArrayDeque`
- `ConcurrentLinkedQueue`
- `ArrayBlockingQueue`

Example:

```java
Queue<String> queue = new LinkedList<>();

queue.offer("Task-1");
queue.offer("Task-2");
queue.offer("Task-3");

System.out.println(queue.poll()); // Task-1
System.out.println(queue.peek()); // Task-2
```

Important methods:

| Method | Behavior |
|---|---|
| offer() | Inserts an element; returns false if insertion fails |
| add() | Inserts an element; may throw an exception if insertion fails |
| poll() | Retrieves and removes the head; returns null if empty |
| remove() | Retrieves and removes the head; throws exception if empty |
| peek() | Retrieves the head without removing it; returns null if empty |
| element() | Retrieves the head without removing it; throws exception if empty |

### PriorityQueue

`PriorityQueue` processes elements based on priority rather than insertion order.

By default, it uses natural ordering, so the smallest element is at the head.

```java
Queue<Integer> queue = new PriorityQueue<>();

queue.offer(40);
queue.offer(10);
queue.offer(30);
queue.offer(20);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 20
```

Internally, `PriorityQueue` uses a binary heap.

Important points:

- Insertion: O(log n)
- Removal of head: O(log n)
- Peek: O(1)
- Searching for an arbitrary element: O(n)

### Deque

`Deque` means Double Ended Queue. It supports insertion and removal from both ends.

A common implementation is `ArrayDeque`.

```java
Deque<Integer> deque = new ArrayDeque<>();

deque.addFirst(10);
deque.addLast(20);

System.out.println(deque.removeFirst()); // 10
System.out.println(deque.removeLast());  // 20
```

`ArrayDeque` is often preferred over the legacy `Stack` class for stack operations.

### 2.4 Map

`Map` stores elements as key-value pairs.

Each key must be unique, but multiple keys can have the same value.

Important implementations:

- `HashMap`
- `LinkedHashMap`
- `TreeMap`
- `Hashtable`
- `ConcurrentHashMap`
- `WeakHashMap`
- `EnumMap`

Example:

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Sumit");
employees.put(102, "Rahul");
employees.put(103, "Amit");

System.out.println(employees.get(101)); // Sumit
```

Characteristics:

| Implementation | Ordering | Null keys | Null values | Thread safety |
|---|---|---|---|---|
| HashMap | No guaranteed order | One | Multiple | No |
| LinkedHashMap | Insertion/access order | One | Multiple | No |
| TreeMap | Sorted by key | Generally no | Allowed | No |
| Hashtable | No guaranteed order | No | No | Synchronized methods |
| ConcurrentHashMap | No guaranteed order | No | No | Yes |

Important Map methods:

```java
map.put(key, value);
map.get(key);
map.getOrDefault(key, defaultValue);
map.containsKey(key);
map.containsValue(value);
map.remove(key);
map.putIfAbsent(key, value);
map.computeIfAbsent(key, k -> new ArrayList<>());
map.keySet();
map.values();
map.entrySet();
```

Example of `computeIfAbsent()`:

```java
Map<String, List<String>> departmentEmployees = new HashMap<>();

departmentEmployees
    .computeIfAbsent("Engineering", key -> new ArrayList<>())
    .add("Sumit");

departmentEmployees
    .computeIfAbsent("Engineering", key -> new ArrayList<>())
    .add("Rahul");

System.out.println(departmentEmployees);
```

This creates a list only when the key is absent or currently mapped to null.

## 3. ArrayList Internal Implementation

`ArrayList` is a resizable array implementation of the `List` interface.

Internally, it uses an array to store elements.

```java
List<String> names = new ArrayList<>();
```

Conceptually, its internal structure looks like:

```text
ArrayList
    |
    v
Object[] elementData
    |
    +----+----+----+----+----+----+
    | A  | B  | C  |    |    |    |
    +----+----+----+----+----+----+
       0    1    2    3    4    5

    size = 3
    capacity = 6
```

The example capacity is illustrative, not a guaranteed default.

### 3.1 Internal Fields

The important internal fields in a typical OpenJDK implementation are:

```java
transient Object[] elementData;

private int size;
```

- `elementData` stores the elements.
- `size` represents the number of elements currently present.
- Capacity represents the length of the internal array.

Size and capacity are different.

Example:

```java
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

System.out.println(numbers.size()); // 3
```

The internal array may have additional unused capacity.

### 3.2 Default Capacity

When an ArrayList is created without an initial capacity:

```java
List<Integer> numbers = new ArrayList<>();
```

Modern OpenJDK implementations use a shared empty array initially and allocate storage when an element is added.

When the first element is inserted, the internal array typically grows to a default capacity of 10.

This is an implementation detail, not a guarantee of the `List` interface.

### 3.3 How ArrayList Grows

When the internal array becomes full, ArrayList creates a larger array and copies the existing elements into it.

In modern OpenJDK implementations, the new capacity is typically calculated as approximately 1.5 times the old capacity.

Conceptually:

```java
newCapacity = oldCapacity + (oldCapacity >> 1);
```

Example:

```text
Initial capacity: 10

After growth:
10 -> 15 -> 22 -> 33 -> 49 -> ...
```

The exact growth sequence is implementation-dependent.

### 3.4 How add() Works

```java
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);
```

Internal behavior:

1. Check whether sufficient capacity is available.
2. If the array is full, allocate a larger array.
3. Copy existing elements into the new array.
4. Insert the new element at the end.
5. Increment the size.

Adding at the end is amortized O(1).

Amortized O(1) means most insertions are constant-time, although occasional resizing requires O(n) time.

### 3.5 How get() Works

```java
System.out.println(numbers.get(1));
```

ArrayList directly accesses the element using its index.

Conceptually:

```java
return elementData[index];
```

Time complexity: O(1).

### 3.6 How add(index, element) Works

```java
numbers.add(1, 50);
```

Before:

```text
[10, 20, 30]
```

After:

```text
[10, 50, 20, 30]
```

ArrayList shifts the elements to the right to make room for the new element.

Time complexity:

- At the end: O(1) amortized.
- At the beginning or middle: O(n).

### 3.7 How remove(index) Works

```java
numbers.remove(1);
```

Before:

```text
[10, 50, 20, 30]
```

After:

```text
[10, 20, 30]
```

The elements after the removed index are shifted to the left.

Time complexity:

- Removing the last element: O(1).
- Removing from the beginning or middle: O(n).

### 3.8 ArrayList Time Complexity

| Operation | Time Complexity |
|---|---|
| get(index) | O(1) |
| set(index, value) | O(1) |
| add(element) | O(1) amortized |
| add(index, element) | O(n) |
| remove(index) | O(n) |
| remove(Object) | O(n) |
| contains(element) | O(n) |
| indexOf(element) | O(n) |

### 3.9 ArrayList Limitations

- Not thread-safe by default.
- Insertion and deletion in the middle can be expensive.
- Resizing may require copying the entire array.
- It may retain unused capacity after elements are removed.
- It is unsuitable when frequent insertion and deletion at the beginning are required.

For concurrent access, consider alternatives such as `CopyOnWriteArrayList` or explicit synchronization, depending on the workload.

## 4. LinkedList Internal Implementation

`LinkedList` is a doubly linked list implementation of both `List` and `Deque`.

Unlike ArrayList, it does not use a contiguous array. Each element is stored inside a node.

### 4.1 Internal Node Structure

A simplified representation:

```java
private static class Node<E> {
    E item;
    Node<E> next;
    Node<E> prev;

    Node(Node<E> prev, E element, Node<E> next) {
        this.item = element;
        this.next = next;
        this.prev = prev;
    }
}
```

Each node stores:

- The actual element.
- A reference to the next node.
- A reference to the previous node.

### 4.2 Internal Structure

```text
first                                      last
  |                                          |
  v                                          v
+------+------+    +------+------+    +------+------+
| null |  A   |<-->|  B   |  C   |<-->|  B   | null |
+------+------+    +------+------+    +------+------+
         |                  |                  |
       Node 1             Node 2             Node 3
```

Conceptually:

```text
null <- A <-> B <-> C -> null
```

The actual implementation maintains references to the first and last nodes.

### 4.3 How add() Works

```java
LinkedList<String> list = new LinkedList<>();

list.add("A");
list.add("B");
list.add("C");
```

Each insertion creates a new node and updates the neighboring node references.

Adding at the end takes O(1) time because LinkedList maintains a reference to the last node.

### 4.4 How addFirst() Works

```java
list.addFirst("START");
```

Internal steps:

1. Create a new node.
2. Set its next reference to the current first node.
3. Update the previous reference of the old first node.
4. Update the first reference to the new node.

Time complexity: O(1).

### 4.5 How get(index) Works

```java
System.out.println(list.get(2));
```

LinkedList cannot directly access an element using an array index.

It traverses nodes from the beginning or end, choosing the closer side.

Time complexity: O(n).

### 4.6 How remove() Works

When a node is removed:

1. Identify the node.
2. Update the previous node's next reference.
3. Update the next node's previous reference.
4. Disconnect the removed node.

If the node reference is already available, unlinking it takes O(1).

However, finding a node by index or value generally takes O(n).

### 4.7 LinkedList Time Complexity

| Operation | Time Complexity |
|---|---|
| get(index) | O(n) |
| set(index, value) | O(n) |
| add(element) at end | O(1) |
| addFirst(element) | O(1) |
| addLast(element) | O(1) |
| removeFirst() | O(1) |
| removeLast() | O(1) |
| add(index, element) | O(n) |
| remove(index) | O(n) |
| contains(element) | O(n) |

### 4.8 ArrayList vs LinkedList: Internal Difference

| Factor | ArrayList | LinkedList |
|---|---|---|
| Storage | Contiguous array | Separate nodes |
| Memory | Lower overhead | Higher overhead |
| Index access | Direct | Traversal |
| Cache locality | Better | Poorer |
| Insert at beginning | O(n) | O(1) |
| Remove first element | O(n) | O(1) |
| Add at end | Amortized O(1) | O(1) |

**Interview insight:** LinkedList does not automatically perform better for insertion and deletion. If an index must first be located, traversal takes O(n). ArrayList is often faster in real-world workloads because of better cache locality and lower memory overhead.

## 5. HashMap Internal Architecture

`HashMap` stores data in key-value pairs and uses hashing to provide efficient lookup, insertion, and deletion.

It implements the `Map` interface.

```java
Map<Integer, String> employees = new HashMap<>();

employees.put(101, "Sumit");
employees.put(102, "Rahul");
employees.put(103, "Amit");
```

### 5.1 Internal Structure

HashMap internally uses an array of buckets.

Each bucket can contain:

- No entry.
- A linked list of nodes.
- A balanced tree of nodes when certain conditions are met.

Conceptual structure:

```text
HashMap
   |
   v
Node[] table
   |
   +---- Bucket 0 ----> null
   |
   +---- Bucket 1 ----> Node(key, value)
   |
   +---- Bucket 2 ----> Node -> Node -> Node
   |
   +---- Bucket 3 ----> null
   |
   +---- Bucket 4 ----> TreeNode (when treeified)
   |
   +---- Bucket 5 ----> Node
```

### 5.2 Internal Node Structure

A simplified representation of the HashMap node:

```java
static class Node<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;

    Node(int hash, K key, V value, Node<K,V> next) {
        this.hash = hash;
        this.key = key;
        this.value = value;
        this.next = next;
    }
}
```

Each node stores:

- Hash value.
- Key.
- Value.
- Reference to the next node.

Modern OpenJDK HashMap implementations use this node structure for ordinary buckets.

### 5.3 Important Internal Fields

Conceptually, HashMap maintains:

```java
transient Node<K,V>[] table;

transient int size;

int threshold;

final float loadFactor;
```

| Field | Purpose |
|---|---|
| table | Internal bucket array |
| size | Number of key-value mappings |
| threshold | Size at which resizing is triggered |
| loadFactor | Controls how full the table can become before resizing |

### 5.4 Default Capacity and Load Factor

In a typical OpenJDK implementation:

- Default initial capacity: 16.
- Default load factor: 0.75.
- Initial threshold after allocation: 16 × 0.75 = 12.

When the number of mappings exceeds the threshold, HashMap generally resizes its bucket array.

The default table is allocated lazily. Creating a HashMap does not necessarily allocate the 16-bucket array immediately.

### 5.5 Example

```java
Map<Integer, String> map = new HashMap<>();

map.put(101, "Sumit");
map.put(102, "Rahul");
map.put(103, "Amit");
```

Conceptually, HashMap performs the following:

1. Calculate the key's hash.
2. Calculate the bucket index.
3. Locate the bucket.
4. Insert a new node or update an existing mapping.
5. Resize the table if the threshold is exceeded.

## 6. HashMap Hashing and Bucket Calculation

Hashing converts a key into an integer hash value.

HashMap uses this hash to determine which bucket should store the key-value pair.

### 6.1 How hashCode() Works

Every Java object inherits `hashCode()` from the `Object` class.

For custom objects, developers should override `hashCode()` when they override `equals()`.

Example:

```java
String key = "Java";

int hash = key.hashCode();

System.out.println(hash);
```

The hash code helps HashMap locate the appropriate bucket.

### 6.2 Hash Spreading Function

In modern OpenJDK HashMap implementations, the hash is spread using the following logic:

```java
static final int hash(Object key) {
    int h;

    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

Explanation:

- `key.hashCode()` generates the original hash.
- `h >>> 16` shifts the upper 16 bits into the lower 16-bit position.
- XOR combines the original hash with the shifted value.
- This helps distribute hash information across the bits used for bucket selection.

A null key receives hash value 0.

### 6.3 Bucket Index Calculation

HashMap calculates the bucket index using:

```java
index = (n - 1) & hash;
```

Where:

- `n` is the length of the internal bucket array.
- `hash` is the spread hash value.
- `&` is the bitwise AND operator.

For a table capacity of 16:

```text
n = 16

n - 1 = 15

Binary representation of 15:

00000000 00000000 00000000 00001111
```

Suppose the spread hash is:

```text
hash = 42

Binary representation:

00000000 00000000 00000000 00101010
```

Bucket calculation:

```text
       00000000 00000000 00000000 00101010
AND    00000000 00000000 00000000 00001111
------------------------------------------------
       00000000 00000000 00000000 00001010

Index = 10
```

Therefore, the key is stored in bucket index 10.

### 6.4 Why Does HashMap Use Bitwise AND?

HashMap capacities are powers of two, such as:

```text
16, 32, 64, 128, 256, ...
```

For a power-of-two capacity:

```java
index = (n - 1) & hash;
```

is an efficient way to calculate an index between `0` and `n - 1`.

It also uses the lower bits of the hash value to distribute entries across buckets.

### 6.5 How put() Works Internally

Consider:

```java
map.put("Java", 100);
```

The internal process is:

1. Calculate the key's `hashCode()`.
2. Apply the hash-spreading function.
3. Calculate the bucket index.
4. Check whether the bucket is empty.
5. If empty, insert a new node.
6. If not empty, compare the existing key's hash and equality with the new key.
7. If the key already exists, replace its value.
8. Otherwise, add a new node to the bucket or tree.
9. Check whether resizing is required.

### 6.6 How get() Works Internally

```java
Integer value = map.get("Java");
```

The process is:

1. Calculate the key's hash.
2. Calculate the bucket index.
3. Locate the corresponding bucket.
4. Compare the hash and key equality.
5. Traverse the linked list or search the tree if necessary.
6. Return the associated value if the key is found.

### 6.7 Expected Time Complexity

| Operation | Average Expected | Worst Case |
|---|---|---|
| put() | O(1) | O(n) |
| get() | O(1) | O(n) |
| remove() | O(1) | O(n) |
| containsKey() | O(1) | O(n) |

When a bucket is treeified, lookup in that bucket can generally become O(log n), assuming suitable key ordering and balanced-tree behavior.

## 7. HashMap Collision Handling

A collision occurs when two different keys are assigned to the same bucket index.

Example:

```java
Map<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(17, "Spring");
```

Assume the table capacity is 16.

For these integer keys, their spread hashes are their integer values.

Bucket calculation:

```text
Key 1:

(16 - 1) & 1
= 15 & 1
= 1

Key 17:

(16 - 1) & 17
= 15 & 17
= 1
```

Both keys map to bucket index 1.

This is a collision.

### 7.1 Collision Handling Using LinkedList

Before treeification, HashMap handles multiple entries in the same bucket using a linked list.

Conceptually:

```text
Bucket 1

    Node(1, "Java")
           |
           v
    Node(17, "Spring")
           |
           v
          null
```

When a new key maps to an occupied bucket:

1. HashMap checks the existing node.
2. It compares hash values.
3. It checks key equality.
4. If the key already exists, it updates the value.
5. Otherwise, it adds a new node to the bucket.

### 7.2 How HashMap Identifies Duplicate Keys

HashMap primarily checks:

```java
existing.hash == newHash
```

and then checks key identity or equality:

```java
existing.key == newKey || newKey.equals(existing.key)
```

Therefore, both `hashCode()` and `equals()` are important.

### 7.3 Importance of equals() and hashCode()

Java follows this contract:

1. If two objects are equal according to `equals()`, they must have the same `hashCode()`.
2. Two objects with the same hash code do not necessarily have to be equal.
3. If `equals()` is overridden, `hashCode()` should also be overridden consistently.

Example:

```java
class Employee {
    private final int id;
    private final String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }

        if (!(obj instanceof Employee)) {
            return false;
        }

        Employee other = (Employee) obj;

        return id == other.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}
```

Usage:

```java
Map<Employee, String> employees = new HashMap<>();

Employee e1 = new Employee(101, "Sumit");
Employee e2 = new Employee(101, "Sumit Kumar");

employees.put(e1, "Developer");

System.out.println(employees.get(e2)); // Developer
```

Although `e1` and `e2` are different objects, they are logically equal because their IDs are the same.

Their hash codes are also the same, so HashMap can locate the existing mapping and retrieve its value.

### 7.4 What Happens If hashCode() Is Not Overridden?

Suppose a custom class overrides `equals()` but does not override `hashCode()`.

Two logically equal objects may produce different hash codes.

HashMap may place them into different buckets. It may then fail to find an existing logically equal key.

This violates the expected behavior of hash-based collections.

**Interview point:** Always override `hashCode()` whenever you override `equals()`.

### 7.5 Mutable Keys Problem

Using mutable objects as HashMap keys can cause unexpected behavior.

Example:

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }

    @Override
    public boolean equals(Object obj) {
        if (!(obj instanceof Employee)) {
            return false;
        }

        Employee other = (Employee) obj;

        return this.id == other.id;
    }
}
```

Usage:

```java
Map<Employee, String> map = new HashMap<>();

Employee employee = new Employee(101);

map.put(employee, "Sumit");

employee.id = 202;

System.out.println(map.get(employee)); // May return null
```

Why?

1. The object was inserted using the hash calculated from ID 101.
2. The ID changed to 202.
3. HashMap calculates a different hash during lookup.
4. It searches a different bucket.
5. The original entry may no longer be found through normal lookup.

**Best practice:** Use immutable objects as HashMap keys whenever possible.

## 8. HashMap Treeification

Treeification is the process of converting a bucket's linked list into a balanced tree structure when too many entries accumulate in the same bucket.

Modern OpenJDK HashMap implementations use a red-black tree for treeified buckets.

### 8.1 Why Is Treeification Needed?

Consider a bucket containing many colliding keys:

```text
Bucket 5

Node 1 -> Node 2 -> Node 3 -> Node 4 -> Node 5 -> Node 6 -> ...
```

Searching a linked list requires sequential traversal.

For a bucket containing `n` entries:

```text
LinkedList lookup: O(n)
```

A balanced red-black tree can improve lookup performance:

```text
Tree lookup: O(log n)
```

Treeification helps reduce the impact of excessive collisions.

### 8.2 Treeification Threshold

In typical OpenJDK HashMap implementations:

```java
static final int TREEIFY_THRESHOLD = 8;
```

This is the threshold used when deciding whether to convert a bucket into a tree.

However, the actual conversion depends on the table capacity.

Another important constant is:

```java
static final int MIN_TREEIFY_CAPACITY = 64;
```

If the table capacity is below 64, HashMap generally resizes instead of treeifying the bucket.

### 8.3 Conditions for Treeification

The important conditions are:

- A bucket becomes sufficiently crowded.
- The table capacity is at least 64.
- HashMap chooses treeification instead of resizing.

If the table is smaller than 64, HashMap generally expands the table to reduce collisions.

**Important:** The threshold values are implementation details of OpenJDK, not guarantees of the `Map` interface.

### 8.4 LinkedList to Red-Black Tree

Before treeification:

```text
Bucket 5

Node A -> Node B -> Node C -> Node D
       -> Node E -> Node F -> Node G -> ...
```

After treeification:

```text
                Node D
               /      \
           Node B     Node F
           /   \      /   \
        Node A Node C Node E Node G
```

The diagram is conceptual. A real red-black tree also maintains node colors and balancing rules.

### 8.5 Why Red-Black Tree?

A red-black tree is a self-balancing binary search tree.

It maintains balancing properties that ensure the tree height remains O(log n).

Benefits:

- Efficient searching.
- Efficient insertion.
- Efficient deletion.
- Avoids a long linear chain of entries in a heavily collided bucket.

### 8.6 When Does Untreeification Happen?

When entries are removed and a treeified bucket becomes small enough, HashMap may convert the tree back into a linked list.

In typical OpenJDK implementations, the untreeification threshold is:

```java
static final int UNTREEIFY_THRESHOLD = 6;
```

The exact conversion behavior also depends on the tree operation and implementation details.

### 8.7 Treeification vs Resizing

These are two different operations.

| Treeification | Resizing |
|---|---|
| Converts a bucket's linked list into a tree | Increases the bucket array capacity |
| Helps handle heavy collisions | Provides more buckets |
| Uses a red-black tree | Reallocates and redistributes entries |
| Triggered by bucket conditions | Triggered when size exceeds threshold, among other implementation conditions |

When HashMap resizes, it does not simply recalculate every hash from scratch. It uses the existing hash values to determine whether entries remain in their current bucket index or move to an index offset by the old capacity.

## 9. HashMap Resizing and Rehashing

Resizing occurs when the number of mappings exceeds the current threshold.

For example:

```text
Capacity = 16
Load factor = 0.75

Threshold = 16 × 0.75
          = 12
```

When the size exceeds 12, HashMap generally doubles its capacity.

```text
16 -> 32 -> 64 -> 128 -> ...
```

The threshold is recalculated based on the new capacity and load factor.

### How Resizing Works

1. Allocate a new bucket array with increased capacity.
2. Traverse the entries in the old table.
3. Redistribute entries into the new table.
4. Update the internal table reference and threshold.

In modern OpenJDK implementations, when capacity doubles, an existing entry either:

- Remains at the same bucket index.
- Moves to its old index plus the old capacity.

This is determined using a bit of the existing hash.

### Performance Impact

Resizing requires work proportional to the number of entries being redistributed.

Therefore, a resize can be O(n), even though normal HashMap insertion is expected to be O(1).

For a large HashMap, providing an appropriate initial capacity can reduce repeated resizing.

Example:

```java
Map<Integer, String> map = new HashMap<>(1000);
```

The constructor's capacity is an initial capacity hint; HashMap internally adjusts its table size to a power of two when the table is allocated.

## 10. Real-World Example: Using HashMap in a Spring Boot Application

Suppose a service needs to count the number of requests received for each API endpoint.

```java
@Service
public class ApiRequestCounter {

    private final Map<String, Integer> requestCounts = new HashMap<>();

    public void recordRequest(String endpoint) {
        requestCounts.merge(endpoint, 1, Integer::sum);
    }

    public int getRequestCount(String endpoint) {
        return requestCounts.getOrDefault(endpoint, 0);
    }
}
```

Example:

```java
counter.recordRequest("/api/employees");
counter.recordRequest("/api/employees");
counter.recordRequest("/api/departments");

System.out.println(counter.getRequestCount("/api/employees"));
// 2
```

**Important:** This example is suitable for a single-threaded context. A regular HashMap is not thread-safe. For concurrent request processing, use a suitable concurrent design, such as `ConcurrentHashMap` with `merge()`.

## 11. Important Interview Questions and Answers

### Q1. What is the difference between Collection and Collections?

`Collection` is an interface that represents a group of elements. `Collections` is a utility class that provides static methods such as sorting, reversing, and searching.

### Q2. Why is Map not part of the Collection interface?

A Collection represents individual elements, whereas a Map represents key-value pairs. Their APIs and data models are different, so Map has a separate hierarchy.

### Q3. What is the difference between ArrayList and LinkedList?

ArrayList uses a dynamic array and provides O(1) index-based access. LinkedList uses a doubly linked list and provides O(1) insertion or deletion at a known end or node, but index-based access takes O(n).

### Q4. Why is ArrayList usually preferred over LinkedList?

ArrayList provides better cache locality, lower memory overhead, and fast random access. LinkedList's theoretical insertion advantage is often reduced by the time needed to locate the insertion position.

### Q5. How does HashMap work internally?

HashMap calculates the key's hash code, spreads the hash, calculates a bucket index, and stores the key-value pair in that bucket. It uses linked lists for ordinary collision handling and can use red-black trees for heavily collided buckets.

### Q6. Can HashMap contain duplicate keys?

No. A HashMap cannot contain duplicate keys according to its key equality rules. If an equal key is inserted again, its existing value is replaced.

### Q7. Can HashMap contain null keys?

Yes. HashMap allows one null key and multiple null values.

### Q8. What happens if two keys have the same hash code?

A collision occurs. HashMap stores both entries in the same bucket and distinguishes them using key equality checks.

### Q9. What happens if two objects are equal but have different hash codes?

This violates the `equals()` and `hashCode()` contract. HashMap may place the objects in different buckets and fail to treat them as the same logical key.

### Q10. Why does HashMap use a power-of-two capacity?

A power-of-two capacity allows efficient bucket calculation using:

```java
index = (n - 1) & hash;
```

It also allows efficient redistribution when the table doubles in size.

### Q11. What is the default load factor of HashMap?

The default load factor in typical OpenJDK implementations is 0.75.

### Q12. What is the default initial capacity of HashMap?

The default initial capacity is 16 in typical OpenJDK implementations. The bucket array is allocated lazily when needed.

### Q13. What is the HashMap treeification threshold?

The typical OpenJDK treeification threshold is 8. Treeification generally requires the table capacity to be at least 64.

### Q14. Why does HashMap resize instead of treeifying when capacity is below 64?

Increasing the table capacity can distribute entries across more buckets and reduce collisions. This is generally preferred over introducing tree nodes when the table is still relatively small.

### Q15. What is the difference between collision handling and treeification?

Collision handling stores multiple entries in the same bucket. Treeification changes the bucket's internal structure from a linked list to a red-black tree when the required conditions are met.

### Q16. Is HashMap thread-safe?

No. HashMap is not thread-safe for concurrent structural modifications. Use ConcurrentHashMap or appropriate synchronization when multiple threads access and modify a map.

### Q17. What happens if a HashMap key is mutable?

If a field used by `equals()` or `hashCode()` changes after insertion, the map may no longer find the entry using normal lookup operations. Immutable keys are preferred.

### Q18. Does HashMap maintain insertion order?

No. HashMap does not guarantee insertion order. Use LinkedHashMap when insertion order or access order is required.

### Q19. What is the difference between HashMap and ConcurrentHashMap?

HashMap is not designed for concurrent modifications. ConcurrentHashMap supports concurrent access and updates using internal concurrency mechanisms and does not allow null keys or values.

### Q20. What happens during HashMap resizing?

HashMap increases the table capacity, typically doubling it, and redistributes existing entries into the new bucket array. This operation can be expensive for large maps.

## 12. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Collection | Root interface for groups of elements |
| List | Ordered; allows duplicates |
| Set | Does not allow duplicates |
| Queue | Designed for element processing |
| Map | Stores unique keys and values |
| ArrayList | Dynamic array |
| LinkedList | Doubly linked list |
| HashMap | Hash table using buckets |
| HashMap default capacity | 16 in typical OpenJDK |
| HashMap default load factor | 0.75 |
| HashMap threshold | Capacity × Load Factor |
| HashMap bucket index | `(n - 1) & hash` |
| Collision | Multiple keys map to the same bucket |
| Collision handling | Linked list or tree |
| Treeification threshold | 8 in typical OpenJDK |
| Minimum treeification capacity | 64 in typical OpenJDK |
| Untreeification threshold | 6 in typical OpenJDK |
| ArrayList get() | O(1) |
| LinkedList get() | O(n) |
| HashMap get() | O(1) expected |
| HashMap worst-case lookup | O(n) generally; tree bins can provide O(log n) lookup under suitable conditions |
| HashMap thread safety | Not thread-safe |

## 13. Key Takeaways

1. The Java Collections Framework provides reusable data structures through interfaces and implementations.
2. List maintains order and allows duplicates; Set enforces uniqueness; Queue supports processing; Map stores key-value pairs.
3. ArrayList uses a dynamic array and provides fast index-based access.
4. LinkedList uses a doubly linked structure and supports efficient operations at its ends.
5. HashMap uses a hash table with an array of buckets.
6. HashMap uses `hashCode()` and `equals()` to locate and identify keys.
7. Collisions are handled using linked lists and, when conditions are met, red-black trees.
8. Treeification improves performance when a bucket contains too many colliding entries.
9. HashMap resizes when its threshold is exceeded.
10. Immutable keys and correctly implemented `equals()` and `hashCode()` are essential for reliable HashMap behavior.
11. HashMap is not thread-safe; use ConcurrentHashMap for appropriate concurrent workloads.
12. Internal thresholds and growth strategies are implementation details, not guarantees of the Java Collections interfaces.

# 2.3 Collections Framework – Advanced Concepts

## 1. HashMap Resizing and Load Factor

HashMap internally uses an array of buckets to store key-value pairs. As more entries are inserted, the number of entries increases. If the bucket array remains too small, collisions become more frequent and lookup performance can degrade.

HashMap uses **load factor** and **threshold** to decide when to resize its internal bucket array.

### 1.1 What Is Load Factor?

Load factor represents how full the HashMap is allowed to become before resizing is triggered.

The default load factor in typical OpenJDK implementations is:

```java
static final float DEFAULT_LOAD_FACTOR = 0.75f;
```

A load factor of `0.75` means HashMap generally resizes when the number of mappings exceeds 75% of its bucket capacity.

### 1.2 What Is Threshold?

Threshold determines when HashMap should resize.

Formula:

```text
Threshold = Capacity × Load Factor
```

Example:

```text
Initial Capacity = 16
Load Factor      = 0.75

Threshold = 16 × 0.75
          = 12
```

When the number of mappings exceeds 12, HashMap generally resizes its internal table.

### 1.3 How HashMap Resizing Works

In typical OpenJDK implementations, HashMap doubles its capacity when resizing.

```text
Initial capacity: 16
Load factor: 0.75
Threshold: 12

After resizing:

Capacity: 32
Threshold: 24

After next resizing:

Capacity: 64
Threshold: 48
```

Conceptual flow:

```text
             HashMap
                |
         Capacity = 16
         Threshold = 12
                |
          Insert entries
                |
          Size exceeds 12?
                |
          +-----+-----+
          |           |
         No          Yes
          |           |
      Continue     Resize
                      |
                Capacity = 32
                Threshold = 24
                      |
                Redistribute entries
```

### 1.4 What Happens Internally During Resizing?

Suppose the existing HashMap has 16 buckets and needs to grow to 32 buckets.

The internal process is:

1. Allocate a new bucket array with double the previous capacity.
2. Traverse the entries in the old bucket array.
3. Redistribute entries into the new bucket array.
4. Update the internal table reference.
5. Recalculate the threshold.

Example:

```text
Before resizing:

Capacity = 16

Bucket 1  -> A -> B
Bucket 5  -> C
Bucket 10 -> D -> E


After resizing:

Capacity = 32

Bucket 1  -> A
Bucket 17 -> B
Bucket 5  -> C
Bucket 10 -> D
Bucket 26 -> E
```

This is an illustrative distribution. The actual positions depend on the hash values.

### 1.5 How Does HashMap Redistribute Entries Efficiently?

When HashMap doubles its capacity, it does not need to calculate every bucket index from scratch using a new hash calculation.

For an old bucket index `i`, an entry either:

- Remains at index `i`.
- Moves to index `i + oldCapacity`.

The decision is based on one bit of the existing hash.

Conceptually:

```java
if ((hash & oldCapacity) == 0) {
    // Entry remains at the old index.
} else {
    // Entry moves to old index + old capacity.
}
```

For example:

```text
Old capacity = 16

Old bucket index = 5

Possible new positions:

5
5 + 16 = 21
```

This optimization is used by modern OpenJDK HashMap implementations.

### 1.6 Load Factor: 0.5 vs 0.75 vs 1.0

| Load Factor | Memory Usage | Collision Probability | Resizing Frequency |
|---|---|---|---|
| 0.5 | Higher memory usage | Generally lower | More frequent |
| 0.75 | Balanced | Balanced | Moderate |
| 1.0 | Lower memory usage | Generally higher | Less frequent |

A lower load factor means the table grows earlier and keeps more empty buckets.

A higher load factor means more entries can be stored before resizing, but collisions may become more frequent.

### 1.7 Custom Load Factor

```java
Map<Integer, String> map = new HashMap<>(32, 0.5f);
```

Here:

- Initial capacity hint = 32.
- Load factor = 0.5.

The table is allocated lazily, and the actual internal capacity is adjusted to a suitable power of two.

### 1.8 When Should We Set Initial Capacity?

If we know approximately how many entries will be stored, we can provide an appropriate initial capacity to reduce repeated resizing.

Example:

```java
Map<Integer, String> employees = new HashMap<>(1000);
```

This constructor argument is an initial capacity, not a guarantee that exactly 1000 mappings can be inserted without resizing.

For a desired number of mappings `N` and load factor `f`, a useful initial capacity estimate is:

```text
Required capacity >= N / f
```

The implementation rounds the capacity to a suitable power of two.

### 1.9 Time Complexity of Resizing

Resizing requires redistribution of existing entries.

```text
Time Complexity: O(n)
```

However, normal HashMap insertion is expected to be O(1).

HashMap insertion is therefore generally described as **amortized O(1)** because occasional expensive resizing operations are spread across many insertions.

**Interview takeaway:** Load factor controls the trade-off between memory utilization and collision frequency. The default value of 0.75 is a practical balance.

---

## 2. HashSet Internal Implementation

`HashSet` is an implementation of the `Set` interface that stores unique elements.

Internally, HashSet uses a HashMap to store its elements.

### 2.1 How Does HashSet Work Internally?

Consider:

```java
Set<String> technologies = new HashSet<>();

technologies.add("Java");
technologies.add("Spring");
technologies.add("Kafka");
```

Conceptually, HashSet stores elements as keys in an internal HashMap.

```java
private transient HashMap<E, Object> map;

private static final Object PRESENT = new Object();
```

The actual implementation is more detailed, but this illustrates the central idea.

Each element is stored as:

```text
HashMap Key       -> HashSet Element
HashMap Value     -> PRESENT
```

Example:

```text
HashSet
   |
   v
Internal HashMap

Key          Value
-------------------------
"Java"       PRESENT
"Spring"     PRESENT
"Kafka"      PRESENT
```

The same dummy object is used as the value for every entry.

### 2.2 How add() Works

```java
Set<String> set = new HashSet<>();

set.add("Java");
set.add("Spring");
```

Internally, HashSet delegates insertion to its HashMap.

Conceptually:

```java
public boolean add(E e) {
    return map.put(e, PRESENT) == null;
}
```

Explanation:

1. The element is passed as a HashMap key.
2. HashMap calculates its hash.
3. The appropriate bucket is identified.
4. HashMap checks whether an equal key already exists.
5. If the element is new, it is inserted.
6. If the element already exists, its mapping is not duplicated.

The return value is:

- `true` if the element was added.
- `false` if the element was already present.

### 2.3 How Duplicate Elements Are Prevented

```java
Set<Integer> numbers = new HashSet<>();

System.out.println(numbers.add(10)); // true
System.out.println(numbers.add(20)); // true
System.out.println(numbers.add(10)); // false
```

HashSet uses the same `hashCode()` and `equals()` mechanism as HashMap.

Two objects considered equal by `equals()` cannot be stored as separate elements in a HashSet.

### 2.4 How remove() Works

```java
set.remove("Java");
```

Internally, HashSet delegates to:

```java
map.remove("Java");
```

The corresponding HashMap key-value entry is removed.

### 2.5 How contains() Works

```java
set.contains("Spring");
```

Internally, HashSet delegates to:

```java
map.containsKey("Spring");
```

Therefore, HashSet provides expected O(1) lookup performance.

### 2.6 HashSet Time Complexity

| Operation | Average Expected Complexity |
|---|---|
| add() | O(1) |
| remove() | O(1) |
| contains() | O(1) |
| size() | O(1) |
| Iteration | O(n + capacity) |

In heavily collided buckets, operations can take longer. Treeified buckets can generally provide O(log n) lookup under suitable conditions.

### 2.7 HashSet vs LinkedHashSet vs TreeSet

| Feature | HashSet | LinkedHashSet | TreeSet |
|---|---|---|---|
| Internal structure | HashMap | LinkedHashMap | TreeMap |
| Ordering | No guaranteed order | Insertion order | Sorted order |
| Duplicates | Not allowed | Not allowed | Not allowed |
| Null | One null allowed | One null allowed | Generally not allowed with natural ordering |
| Add complexity | O(1) expected | O(1) expected | O(log n) |
| Search complexity | O(1) expected | O(1) expected | O(log n) |

### 2.8 Real-World Example

Suppose an application receives employee IDs from multiple systems and needs to remove duplicates.

```java
Set<Integer> employeeIds = new HashSet<>();

employeeIds.add(101);
employeeIds.add(102);
employeeIds.add(103);
employeeIds.add(101);

System.out.println(employeeIds.size()); // 3
```

HashSet is useful when uniqueness matters more than ordering.

**Interview takeaway:** HashSet internally uses HashMap. Elements are stored as keys, and a shared dummy object is used as the value.

---

## 3. TreeMap and Red-Black Tree

`TreeMap` is a Map implementation that stores key-value pairs in sorted key order.

Internally, TreeMap uses a Red-Black Tree, which is a self-balancing binary search tree.

### 3.1 TreeMap Example

```java
Map<Integer, String> employees = new TreeMap<>();

employees.put(103, "Amit");
employees.put(101, "Sumit");
employees.put(102, "Rahul");

System.out.println(employees);
```

Output:

```text
{101=Sumit, 102=Rahul, 103=Amit}
```

Keys are sorted in natural ascending order.

### 3.2 Internal Structure of TreeMap

TreeMap does not use a hash table.

It uses tree nodes.

A simplified node contains:

```java
static final class Entry<K,V> {
    K key;
    V value;

    Entry<K,V> left;
    Entry<K,V> right;
    Entry<K,V> parent;

    boolean color;
}
```

Each node maintains:

- Key.
- Value.
- Reference to the left child.
- Reference to the right child.
- Reference to the parent.
- Color information.

### 3.3 Binary Search Tree Concept

A Binary Search Tree follows these rules:

- Values in the left subtree are smaller than the current node.
- Values in the right subtree are greater than the current node.

Example:

```text
             50
           /    \
         30      70
        /  \    /  \
       20  40  60  80
```

Searching for 60:

1. Compare 60 with 50.
2. Since 60 is greater, move right.
3. Compare 60 with 70.
4. Since 60 is smaller, move left.
5. Find 60.

An ordinary, unbalanced BST can become skewed and degrade to O(n).

### 3.4 What Is a Red-Black Tree?

A Red-Black Tree is a self-balancing Binary Search Tree.

Every node is assigned either a red or black color.

It follows specific rules to maintain approximate balance.

### 3.5 Red-Black Tree Properties

A Red-Black Tree follows these five important properties:

1. Every node is either red or black.
2. The root is black.
3. Every leaf represented by a NIL/null child is considered black.
4. A red node cannot have a red child.
5. Every path from a node to its descendant NIL leaves contains the same number of black nodes.

These properties prevent the tree from becoming excessively unbalanced.

### 3.6 Why Does TreeMap Use a Red-Black Tree?

A balanced tree provides predictable performance.

| Operation | Time Complexity |
|---|---|
| put() | O(log n) |
| get() | O(log n) |
| remove() | O(log n) |
| containsKey() | O(log n) |
| firstKey() | O(log n) worst case |
| lastKey() | O(log n) worst case |

The tree height remains O(log n), so searching does not require scanning every entry.

### 3.7 How TreeMap Maintains Balance

After insertion or deletion, the tree may need rebalancing.

Red-Black Trees use:

- Recoloring.
- Left rotation.
- Right rotation.

#### Left Rotation

Conceptual example:

```text
Before:

       10
         \
          20
            \
             30


After left rotation:

          20
         /  \
        10   30
```

#### Right Rotation

Conceptual example:

```text
Before:

          30
         /
        20
       /
      10


After right rotation:

          20
         /  \
        10   30
```

These operations help maintain the red-black properties.

### 3.8 TreeMap Sorting with Comparator

By default, TreeMap sorts keys using natural ordering.

We can also provide a custom Comparator.

```java
Map<Integer, String> employees =
        new TreeMap<>(Comparator.reverseOrder());

employees.put(101, "Sumit");
employees.put(102, "Rahul");
employees.put(103, "Amit");

System.out.println(employees);
```

Output:

```text
{103=Amit, 102=Rahul, 101=Sumit}
```

### 3.9 NavigableMap Operations

TreeMap implements `NavigableMap`, which provides useful navigation methods.

```java
TreeMap<Integer, String> map = new TreeMap<>();

map.put(10, "A");
map.put(20, "B");
map.put(30, "C");
map.put(40, "D");
```

Important methods:

| Method | Meaning |
|---|---|
| firstKey() | Lowest key |
| lastKey() | Highest key |
| lowerKey(key) | Greatest key strictly less than the given key |
| floorKey(key) | Greatest key less than or equal to the given key |
| ceilingKey(key) | Smallest key greater than or equal to the given key |
| higherKey(key) | Smallest key strictly greater than the given key |
| pollFirstEntry() | Retrieves and removes the first entry |
| pollLastEntry() | Retrieves and removes the last entry |
| descendingMap() | Returns a reverse-order view |

Example:

```java
System.out.println(map.lowerKey(30));   // 20
System.out.println(map.floorKey(30));   // 30
System.out.println(map.higherKey(30));  // 40
System.out.println(map.ceilingKey(30)); // 30
```

### 3.10 TreeMap vs HashMap

| Feature | HashMap | TreeMap |
|---|---|---|
| Internal structure | Hash table | Red-Black Tree |
| Ordering | No guaranteed order | Sorted by key |
| get() | O(1) expected | O(log n) |
| put() | O(1) expected | O(log n) |
| remove() | O(1) expected | O(log n) |
| Null key | One allowed | Generally not allowed with natural ordering |
| Null values | Allowed | Allowed |
| Navigation methods | No | Yes |
| Thread safety | No | No |

**Interview takeaway:** Use HashMap when fast key-based access is required. Use TreeMap when sorted keys and range-based navigation are required.

---

## 4. LinkedHashMap

`LinkedHashMap` is a HashMap implementation that maintains a predictable iteration order.

It combines:

1. Hash table functionality from HashMap.
2. Doubly linked list functionality to maintain entry order.

### 4.1 Internal Architecture

Conceptually:

```text
LinkedHashMap
      |
      +---- Hash Table
      |
      +---- Doubly Linked List

head <-> Entry A <-> Entry B <-> Entry C <-> tail
```

Each entry maintains:

- Key.
- Value.
- Hash.
- Bucket-chain reference.
- Previous entry reference.
- Next entry reference.

### 4.2 Example: Insertion Order

```java
Map<Integer, String> map = new LinkedHashMap<>();

map.put(103, "Amit");
map.put(101, "Sumit");
map.put(102, "Rahul");

System.out.println(map);
```

Output:

```text
{103=Amit, 101=Sumit, 102=Rahul}
```

Unlike HashMap, LinkedHashMap preserves insertion order by default.

### 4.3 How Does LinkedHashMap Maintain Order?

When an entry is inserted:

1. HashMap calculates the bucket.
2. The entry is stored in the appropriate bucket.
3. LinkedHashMap links the entry into its doubly linked list.
4. Iteration follows the linked-list order.

The linked list is independent of the bucket-array order.

### 4.4 Insertion Order vs Access Order

LinkedHashMap supports two ordering modes.

**Insertion order:**

Entries remain in the order in which they were inserted.

```java
Map<Integer, String> map = new LinkedHashMap<>();
```

**Access order:**

Entries are reordered based on access.

```java
Map<Integer, String> map =
        new LinkedHashMap<>(16, 0.75f, true);
```

Here, the third constructor argument enables access-order mode.

Example:

```java
Map<Integer, String> map =
        new LinkedHashMap<>(16, 0.75f, true);

map.put(1, "A");
map.put(2, "B");
map.put(3, "C");

map.get(1);

System.out.println(map);
```

Output:

```text
{2=B, 3=C, 1=A}
```

Key 1 moves to the end because it was accessed.

### 4.5 LinkedHashMap Time Complexity

| Operation | Average Expected Complexity |
|---|---|
| put() | O(1) |
| get() | O(1) |
| remove() | O(1) |
| containsKey() | O(1) |
| Iteration | O(n) |

These are expected hash-table complexities; heavy collisions can increase operation costs.

### 4.6 LinkedHashMap for LRU Cache

A common use case is implementing an LRU (Least Recently Used) cache.

An LRU cache removes the least recently accessed entry when the cache reaches its maximum size.

LinkedHashMap provides access-order support and an overridable `removeEldestEntry()` method.

Example:

```java
class LRUCache<K, V> extends LinkedHashMap<K, V> {

    private final int capacity;

    public LRUCache(int capacity) {
        super(16, 0.75f, true);
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

Usage:

```java
LRUCache<Integer, String> cache = new LRUCache<>(3);

cache.put(1, "A");
cache.put(2, "B");
cache.put(3, "C");

cache.get(1);

cache.put(4, "D");

System.out.println(cache);
```

Key 2 is removed because it is the least recently accessed entry.

This example is not thread-safe. A concurrent cache may require synchronization or a dedicated caching solution.

### 4.7 HashMap vs LinkedHashMap

| Feature | HashMap | LinkedHashMap |
|---|---|---|
| Internal structure | Hash table | Hash table + doubly linked list |
| Insertion order | Not guaranteed | Maintained by default |
| Access order | No | Optional |
| Memory overhead | Lower | Higher |
| get() | O(1) expected | O(1) expected |
| Iteration | O(n + capacity) | O(n) |

**Interview takeaway:** LinkedHashMap is useful when predictable iteration order or LRU-style cache behavior is required.

---

## 5. PriorityQueue

`PriorityQueue` is a Queue implementation that processes elements according to priority rather than insertion order.

Internally, it uses a binary heap.

By default, Java's PriorityQueue is a min-heap.

This means the smallest element is available at the head.

### 5.1 Example

```java
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(40);
queue.offer(10);
queue.offer(30);
queue.offer(20);

System.out.println(queue.peek()); // 10
```

Removing elements:

```java
while (!queue.isEmpty()) {
    System.out.println(queue.poll());
}
```

Output:

```text
10
20
30
40
```

### 5.2 Internal Structure: Binary Heap

A binary heap is a complete binary tree.

A complete binary tree is filled level by level, from left to right, except possibly the last level.

A min-heap follows this property:

```text
Parent <= Children
```

Example:

```text
             10
           /    \
         20      30
        /  \
       40   50
```

The smallest element is always at the root.

Java PriorityQueue stores this heap in an array rather than using separate tree nodes.

### 5.3 Array Representation

For a zero-based array:

```text
Index:     0   1   2   3   4
Value:    10  20  30  40  50
```

For a node at index `i`:

```java
Parent index = (i - 1) / 2

Left child index = 2 * i + 1

Right child index = 2 * i + 2
```

### 5.4 How offer() Works

```java
queue.offer(5);
```

Insertion process:

1. Add the new element at the end of the heap array.
2. Compare it with its parent.
3. If the min-heap property is violated, swap it with the parent.
4. Continue until the heap property is restored.

This process is called sift-up.

Time complexity: O(log n).

### 5.5 How poll() Works

```java
queue.poll();
```

Removal process:

1. Remove the root element.
2. Move the last element to the root.
3. Compare it with its children.
4. Swap it with the smaller child when required.
5. Continue until the heap property is restored.

This process is called sift-down.

Time complexity: O(log n).

### 5.6 PriorityQueue Time Complexity

| Operation | Complexity |
|---|---|
| offer() | O(log n) |
| add() | O(log n) |
| poll() | O(log n) |
| remove() of head | O(log n) |
| peek() | O(1) |
| element() | O(1) |
| contains() | O(n) |
| remove(Object) | O(n) |
| Construct from a collection | Generally O(n) |

### 5.7 Max-Heap Implementation

By default, PriorityQueue is a min-heap.

To create a max-heap:

```java
PriorityQueue<Integer> maxHeap =
        new PriorityQueue<>(Comparator.reverseOrder());

maxHeap.offer(10);
maxHeap.offer(40);
maxHeap.offer(20);

System.out.println(maxHeap.poll()); // 40
```

### 5.8 PriorityQueue with Custom Objects

```java
class Task {
    private final String name;
    private final int priority;

    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }

    public String getName() {
        return name;
    }

    public int getPriority() {
        return priority;
    }
}
```

Create a queue:

```java
PriorityQueue<Task> tasks =
        new PriorityQueue<>(
            Comparator.comparingInt(Task::getPriority)
        );

tasks.offer(new Task("Email", 3));
tasks.offer(new Task("Payment", 1));
tasks.offer(new Task("Report", 2));

while (!tasks.isEmpty()) {
    System.out.println(tasks.poll().getName());
}
```

Output:

```text
Payment
Report
Email
```

### 5.9 Important PriorityQueue Characteristics

- Allows duplicate elements.
- Does not allow null elements.
- Does not guarantee sorted iteration order.
- Only the head is guaranteed to be the highest-priority element according to the comparator.
- Not thread-safe.
- For concurrent priority-based processing, consider `PriorityBlockingQueue`.

**Interview takeaway:** PriorityQueue uses a binary heap. Insertion and removal take O(log n), while retrieving the head takes O(1).

---

## 6. ConcurrentHashMap

`ConcurrentHashMap` is a thread-safe Map implementation designed for concurrent access by multiple threads.

It allows multiple threads to read and update the map without requiring the entire map to be locked for every operation.

### 6.1 Why Do We Need ConcurrentHashMap?

HashMap is not thread-safe.

Consider two threads updating a shared HashMap:

```java
Map<Integer, String> map = new HashMap<>();
```

If multiple threads modify it concurrently, race conditions and inconsistent behavior may occur.

Using `Collections.synchronizedMap()` provides synchronized access, but it can introduce contention because operations generally synchronize on a shared map-level lock.

ConcurrentHashMap provides more scalable concurrent operations.

### 6.2 Internal Architecture

The implementation has evolved across Java versions.

**Java 7:**

- Used segments.
- Each segment had its own lock.
- Different segments could be updated concurrently.

**Java 8 and later:**

- Uses a bucket-array-based design similar to HashMap.
- Uses CAS (Compare-And-Set) for certain updates.
- Uses synchronized locking at the bucket/bin level when necessary.
- Uses volatile and other concurrency mechanisms to provide visibility and coordination.

Modern ConcurrentHashMap does not use the old fixed-segment architecture.

### 6.3 Java 8+ Conceptual Structure

```text
ConcurrentHashMap
        |
        v
    Bucket Array
        |
   +----+----+----+
   |    |    |    |
  B0   B1   B2   B3
   |    |    |
  Node Node Tree
```

Different buckets can often be updated concurrently.

When multiple threads update the same bucket, coordination is required.

### 6.4 CAS: Compare-And-Set

CAS is an atomic operation that updates a variable only if its current value matches an expected value.

Conceptually:

```text
CAS(memory, expectedValue, newValue)
```

Steps:

1. Read the current value.
2. Compare it with the expected value.
3. If equal, replace it with the new value atomically.
4. Otherwise, the operation fails.

ConcurrentHashMap uses CAS in certain insertion and update paths.

### 6.5 How put() Works

Conceptually, for Java 8+:

1. Calculate the key hash.
2. Identify the bucket.
3. If the bucket is empty, attempt insertion using CAS.
4. If the bucket is occupied, coordinate updates using synchronization on the bucket's first node when needed.
5. Handle collisions using linked-list or tree bins.
6. Update the mapping count using internal concurrency mechanisms.

The exact implementation is more complex and varies across JDK versions.

### 6.6 Why Doesn't ConcurrentHashMap Allow Null?

ConcurrentHashMap does not allow null keys or null values.

Example:

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(101, null); // NullPointerException
```

Reasons include:

- Avoiding ambiguity in concurrent retrieval.
- `get(key)` returning null can clearly indicate that no mapping exists.
- Concurrent operations need clear semantics when a mapping is absent.

### 6.7 Important Methods

```java
ConcurrentHashMap<String, Integer> counts =
        new ConcurrentHashMap<>();

counts.put("Java", 1);

counts.putIfAbsent("Spring", 1);

counts.compute("Java", (key, value) ->
        value == null ? 1 : value + 1
);

counts.merge("Java", 1, Integer::sum);
```

These methods provide atomic operations for individual mappings.

### 6.8 ConcurrentHashMap vs HashMap vs synchronizedMap

| Feature | HashMap | synchronizedMap | ConcurrentHashMap |
|---|---|---|---|
| Thread-safe | No | Yes | Yes |
| Concurrent reads | Not safely coordinated | Generally synchronized | Supported |
| Concurrent updates | No | Serialized through common lock | More scalable |
| Null key | One allowed | Depends on backing map | Not allowed |
| Null values | Allowed | Depends on backing map | Not allowed |
| Iterator | Fail-fast, best-effort | Backing-map behavior; external synchronization required during traversal | Weakly consistent |
| Locking | No built-in synchronization | Common map-level lock | Finer-grained coordination |

### 6.9 Real-World Example: Request Counter

```java
@Service
public class RequestCounter {

    private final ConcurrentHashMap<String, AtomicInteger> counters =
            new ConcurrentHashMap<>();

    public void increment(String endpoint) {
        counters.computeIfAbsent(
            endpoint,
            key -> new AtomicInteger(0)
        ).incrementAndGet();
    }

    public int getCount(String endpoint) {
        AtomicInteger count = counters.get(endpoint);

        return count == null ? 0 : count.get();
    }
}
```

Here:

- ConcurrentHashMap safely manages the mappings.
- AtomicInteger safely increments the counter.
- `computeIfAbsent()` creates the counter when the endpoint is first encountered.

### 6.10 ConcurrentHashMap Time Complexity

| Operation | Expected Complexity |
|---|---|
| get() | O(1) |
| put() | O(1) |
| remove() | O(1) |
| containsKey() | O(1) |

These are expected hash-table complexities. Collisions and thread contention can increase the actual cost.

**Interview takeaway:** ConcurrentHashMap provides thread-safe concurrent access using CAS, bucket-level synchronization, and other concurrency mechanisms. It does not lock the entire map for every operation.

---

## 7. CopyOnWriteArrayList

`CopyOnWriteArrayList` is a thread-safe implementation of the List interface.

It uses a copy-on-write strategy.

This means every modification creates a new copy of the underlying array, while read operations use the existing array.

### 7.1 Why Do We Need CopyOnWriteArrayList?

Consider an application where:

- Many threads frequently read configuration or listener information.
- Very few threads modify that information.

A regular ArrayList is not thread-safe.

Synchronizing every read can introduce unnecessary locking.

CopyOnWriteArrayList is useful when reads are frequent and writes are relatively rare.

### 7.2 Internal Architecture

Conceptually:

```text
Current Array:

[A] [B] [C]


A thread adds D.

New Array:

[A] [B] [C] [D]


The internal reference is updated
to point to the new array.
```

Existing readers can continue using the previous array snapshot.

### 7.3 How add() Works

```java
CopyOnWriteArrayList<String> list =
        new CopyOnWriteArrayList<>();

list.add("Java");
```

The internal process:

1. Acquire the write lock.
2. Read the current array.
3. Create a new array with additional capacity.
4. Copy existing elements.
5. Add the new element.
6. Publish the new array reference.
7. Release the lock.

Write operations require O(n) time because the array must be copied.

### 7.4 How get() Works

```java
System.out.println(list.get(0));
```

Read operations use the current array directly.

Time complexity: O(1).

Reads generally do not require acquiring the write lock.

### 7.5 Iterator Behavior

CopyOnWriteArrayList iterators work on a snapshot of the array captured when the iterator was created.

Example:

```java
CopyOnWriteArrayList<Integer> list =
        new CopyOnWriteArrayList<>();

list.add(10);
list.add(20);
list.add(30);

Iterator<Integer> iterator = list.iterator();

list.add(40);

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Output:

```text
10
20
30
```

The iterator does not see the newly added element 40 because it uses the earlier snapshot.

### 7.6 CopyOnWriteArrayList Time Complexity

| Operation | Complexity |
|---|---|
| get(index) | O(1) |
| set(index, value) | O(n) |
| add(element) | O(n) |
| remove(index) | O(n) |
| contains(element) | O(n) |
| Iteration | O(n) |

### 7.7 Advantages

- Thread-safe reads.
- Iterators do not require external synchronization.
- Iterators do not throw ConcurrentModificationException due to modifications to the list after iterator creation.
- Useful for read-heavy workloads.

### 7.8 Disadvantages

- Every write creates a new array.
- High memory usage when writes are frequent.
- Expensive for large lists.
- Iterator represents a snapshot, not the latest state.

### 7.9 Real-World Example: Event Listeners

```java
public class EventPublisher {

    private final CopyOnWriteArrayList<Consumer<String>> listeners =
            new CopyOnWriteArrayList<>();

    public void register(Consumer<String> listener) {
        listeners.add(listener);
    }

    public void publish(String event) {
        for (Consumer<String> listener : listeners) {
            listener.accept(event);
        }
    }
}
```

This works well when listeners are registered occasionally but events are published frequently.

**Interview takeaway:** CopyOnWriteArrayList is suitable for read-heavy, write-light scenarios. Reads are efficient, but writes are expensive because the underlying array is copied.

---

## 8. Fail-Fast vs Fail-Safe Terminology and Iterator Behavior

Java iterators provide mechanisms to traverse collections.

Some iterators detect structural modifications during iteration and may throw ConcurrentModificationException.

Others use different strategies, such as snapshots or weak consistency.

### 8.1 What Is Fail-Fast?

A fail-fast iterator detects certain structural modifications to a collection while iteration is in progress.

Example:

```java
List<Integer> numbers = new ArrayList<>();

numbers.add(10);
numbers.add(20);
numbers.add(30);

Iterator<Integer> iterator = numbers.iterator();

while (iterator.hasNext()) {
    Integer value = iterator.next();

    if (value == 20) {
        numbers.add(40);
    }
}
```

This will generally throw:

```text
ConcurrentModificationException
```

### 8.2 How Does Fail-Fast Work Internally?

ArrayList maintains a modification counter called:

```java
modCount
```

When an iterator is created, it captures the current modification count.

Conceptually:

```java
expectedModCount = modCount;
```

Before certain iterator operations, it checks:

```java
if (modCount != expectedModCount) {
    throw new ConcurrentModificationException();
}
```

If a structural modification is performed outside the iterator, the values may differ.

### 8.3 What Is a Structural Modification?

A structural modification changes the collection's structure, such as:

- Adding an element.
- Removing an element.
- Clearing the collection.

Replacing an existing element using `set(index, value)` generally is not a structural modification for ArrayList.

### 8.4 Correct Way to Remove Elements During Iteration

Use the iterator's own `remove()` method.

```java
List<Integer> numbers =
        new ArrayList<>(Arrays.asList(10, 20, 30, 40));

Iterator<Integer> iterator = numbers.iterator();

while (iterator.hasNext()) {
    Integer value = iterator.next();

    if (value == 20) {
        iterator.remove();
    }
}

System.out.println(numbers);
```

Output:

```text
[10, 30, 40]
```

The iterator updates its expected modification count after performing the removal.

### 8.5 Using removeIf()

For many filtering scenarios, `removeIf()` is simpler.

```java
numbers.removeIf(number -> number == 20);
```

### 8.6 Is Fail-Fast Guaranteed?

No.

Fail-fast behavior is best-effort and should be treated as a bug-detection mechanism, not as a thread-safety guarantee.

ConcurrentModificationException can occur even in a single-threaded program if a collection is structurally modified outside the iterator during iteration.

It should not be used to coordinate threads.

### 8.7 What Is Fail-Safe?

"Fail-safe" is a commonly used informal term for iterators that tolerate certain concurrent modifications without throwing ConcurrentModificationException.

However, **fail-safe is not an official Java Iterator category**.

Two important alternatives are:

1. Snapshot iterators.
2. Weakly consistent iterators.

### 8.8 Snapshot Iterator

CopyOnWriteArrayList provides snapshot-style iterators.

```java
CopyOnWriteArrayList<String> list =
        new CopyOnWriteArrayList<>();

list.add("Java");
list.add("Spring");

Iterator<String> iterator = list.iterator();

list.add("Kafka");

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Output:

```text
Java
Spring
```

The iterator sees the state captured when it was created.

### 8.9 Weakly Consistent Iterator

ConcurrentHashMap provides weakly consistent iterators.

Such iterators:

- Do not throw ConcurrentModificationException because of concurrent map modifications.
- Can traverse while other threads update the map.
- May reflect some updates made after iterator creation.
- Do not guarantee a fully consistent snapshot.

Example:

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "A");
map.put(2, "B");

Iterator<Map.Entry<Integer, String>> iterator =
        map.entrySet().iterator();

map.put(3, "C");

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

The iterator may or may not observe the newly added entry, depending on the traversal timing and implementation behavior.

### 8.10 Iterator Comparison

| Feature | Fail-Fast | Snapshot | Weakly Consistent |
|---|---|---|---|
| Detects concurrent modification | Usually detects structural changes | No exception for later modifications | No exception for concurrent updates |
| Concurrent updates visible | Not reliably supported | No; uses captured snapshot | May be visible |
| ConcurrentModificationException | Possible | Not due to later list modifications | Not due to concurrent map updates |
| Example | ArrayList iterator | CopyOnWriteArrayList iterator | ConcurrentHashMap iterator |
| Consistent snapshot | No | Yes | No |

**Interview takeaway:** Fail-fast detects certain unexpected structural changes. CopyOnWriteArrayList uses snapshot iterators, while ConcurrentHashMap uses weakly consistent iterators. "Fail-safe" is informal terminology rather than an official Java classification.

---

## 9. Comparable vs Comparator

Both Comparable and Comparator are used to define ordering between Java objects.

They are especially useful when sorting custom objects.

### 9.1 Comparable

`Comparable` defines the natural ordering of objects.

It belongs to:

```java
java.lang.Comparable
```

It provides:

```java
int compareTo(T other);
```

A class implements Comparable when it has a natural/default sorting order.

Example:

```java
class Employee implements Comparable<Employee> {

    private final int id;
    private final String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.id, other.id);
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

Usage:

```java
List<Employee> employees = new ArrayList<>();

employees.add(new Employee(103, "Amit"));
employees.add(new Employee(101, "Sumit"));
employees.add(new Employee(102, "Rahul"));

Collections.sort(employees);
```

The list is sorted by employee ID.

### 9.2 Comparator

`Comparator` defines custom or external ordering.

It belongs to:

```java
java.util.Comparator
```

It provides:

```java
int compare(T first, T second);
```

A Comparator is useful when:

- The class does not implement Comparable.
- Multiple sorting orders are required.
- We do not want to modify the original class.

Example:

```java
Comparator<Employee> byName =
        (e1, e2) -> e1.getName().compareTo(e2.getName());

employees.sort(byName);
```

### 9.3 Comparator with Lambda

```java
employees.sort(
    Comparator.comparing(Employee::getName)
);
```

### 9.4 Sorting by Multiple Fields

Suppose employees must be sorted by department and then salary.

```java
employees.sort(
    Comparator.comparing(Employee::getDepartment)
              .thenComparing(Employee::getSalary)
);
```

For descending salary:

```java
employees.sort(
    Comparator.comparing(Employee::getSalary)
              .reversed()
);
```

### 9.5 Comparable vs Comparator

| Feature | Comparable | Comparator |
|---|---|---|
| Purpose | Natural ordering | Custom ordering |
| Package | java.lang | java.util |
| Method | compareTo() | compare() |
| Number of ordering strategies | Usually one natural order | Multiple strategies |
| Modifies original class | Yes, class implements it | No |
| Lambda support | Not typically used as a sorting strategy | Yes |
| Usage | Collections.sort(list) | Collections.sort(list, comparator) |

### 9.6 Understanding compareTo() and compare()

Both methods return an integer:

```text
Negative value -> First object comes before second.
Zero           -> Objects are equivalent for this ordering.
Positive value -> First object comes after second.
```

Example:

```java
Integer.compare(10, 20); // Negative
Integer.compare(20, 20); // Zero
Integer.compare(30, 20); // Positive
```

Avoid implementing numeric comparison by subtraction:

```java
return this.id - other.id;
```

This can overflow for extreme integer values.

Prefer:

```java
return Integer.compare(this.id, other.id);
```

### 9.7 Comparable and TreeMap

TreeMap uses either:

- Natural ordering through Comparable.
- A supplied Comparator.

Example:

```java
TreeMap<Integer, String> map =
        new TreeMap<>(Comparator.reverseOrder());
```

TreeMap uses the comparison result to determine key ordering and key equivalence.

If the comparator returns zero for two keys, TreeMap treats them as the same key for map purposes, even if their `equals()` methods return false.

**Interview takeaway:** Comparable defines the natural ordering inside a class. Comparator defines external, customizable ordering.

---

## 10. Time Complexity of Collection Operations

Understanding time complexity is important when selecting the right collection for a particular use case.

The following table shows typical time complexities for common Java collection implementations.

### 10.1 List Implementations

| Operation | ArrayList | LinkedList |
|---|---:|---:|
| get(index) | O(1) | O(n) |
| set(index) | O(1) | O(n) |
| add(element) at end | O(1) amortized | O(1) |
| addFirst(element) | O(n) | O(1) |
| add(index, element) | O(n) | O(n) |
| remove(index) | O(n) | O(n) |
| removeFirst() | O(n) | O(1) |
| removeLast() | O(1) | O(1) |
| contains(element) | O(n) | O(n) |

For LinkedList, inserting or removing a node takes O(1) when the node or insertion position is already known. Finding an index or value generally takes O(n).

### 10.2 Set Implementations

| Operation | HashSet | LinkedHashSet | TreeSet |
|---|---:|---:|---:|
| add() | O(1) expected | O(1) expected | O(log n) |
| remove() | O(1) expected | O(1) expected | O(log n) |
| contains() | O(1) expected | O(1) expected | O(log n) |
| Iteration | O(n + capacity) | O(n) | O(n) |

HashSet and LinkedHashSet can experience slower operations when collisions are heavy.

### 10.3 Map Implementations

| Operation | HashMap | LinkedHashMap | TreeMap |
|---|---:|---:|---:|
| put() | O(1) expected | O(1) expected | O(log n) |
| get() | O(1) expected | O(1) expected | O(log n) |
| remove() | O(1) expected | O(1) expected | O(log n) |
| containsKey() | O(1) expected | O(1) expected | O(log n) |
| Iteration | O(n + capacity) | O(n) | O(n) |

### 10.4 Queue Implementations

| Operation | PriorityQueue | ArrayDeque | LinkedList |
|---|---:|---:|---:|
| offer() at tail | O(log n) | O(1) amortized | O(1) |
| poll() from head | O(log n) | O(1) amortized | O(1) |
| peek() | O(1) | O(1) | O(1) |
| contains() | O(n) | O(n) | O(n) |
| remove(Object) | O(n) | O(n) | O(n) |

PriorityQueue has different complexity because it maintains a heap to preserve priority ordering.

### 10.5 Concurrent Collections

| Collection | Read | Write | Important Behavior |
|---|---|---|---|
| ConcurrentHashMap | O(1) expected get | O(1) expected put | Concurrent access |
| CopyOnWriteArrayList | O(1) get | O(n) modification | Snapshot iteration |
| ConcurrentLinkedQueue | O(1) peek | O(1) expected offer/poll | Lock-free concurrent queue |
| PriorityBlockingQueue | O(1) peek | O(log n) insertion/removal | Blocking retrieval |

These are typical expected complexities. Contention, resizing, collisions, and implementation details can affect actual performance.

### 10.6 Choosing the Right Collection

| Requirement | Recommended Collection |
|---|---|
| Fast random access | ArrayList |
| Frequent operations at both ends | ArrayDeque |
| Unique elements, no ordering requirement | HashSet |
| Unique elements, insertion order | LinkedHashSet |
| Unique elements, sorted order | TreeSet |
| Fast key-value lookup | HashMap |
| Key-value lookup with insertion order | LinkedHashMap |
| Key-value lookup with sorted keys | TreeMap |
| Priority-based processing | PriorityQueue |
| Concurrent key-value access | ConcurrentHashMap |
| Read-heavy, write-light list | CopyOnWriteArrayList |
| Concurrent FIFO processing | ConcurrentLinkedQueue |
| Blocking producer-consumer queue | ArrayBlockingQueue or LinkedBlockingQueue |

---

## 11. Important Interview Questions and Answers

### Q1. What is the difference between HashMap and HashSet?

HashMap stores key-value pairs, whereas HashSet stores unique elements. Internally, HashSet uses a HashMap and stores its elements as keys with a shared dummy value.

### Q2. Why does HashSet not allow duplicates?

HashSet delegates insertion to HashMap. HashMap checks the key's hash and equality. If an equal key already exists, another mapping is not inserted.

### Q3. What is the difference between HashMap and TreeMap?

HashMap uses a hash table and provides expected O(1) lookup. TreeMap uses a Red-Black Tree and maintains keys in sorted order with O(log n) lookup.

### Q4. Why does TreeMap use a Red-Black Tree?

A Red-Black Tree is self-balancing. It prevents the tree from becoming excessively skewed and provides O(log n) search, insertion, and deletion.

### Q5. What is the difference between HashMap and LinkedHashMap?

HashMap does not guarantee iteration order. LinkedHashMap maintains insertion order by default and can optionally maintain access order.

### Q6. How can LinkedHashMap implement an LRU cache?

By enabling access-order mode and overriding `removeEldestEntry()`, LinkedHashMap can move recently accessed entries to the end and remove the least recently accessed entry when capacity is exceeded.

### Q7. What is the internal data structure of PriorityQueue?

PriorityQueue uses a binary heap stored in an array. By default, it implements a min-heap.

### Q8. What is the difference between a min-heap and a max-heap?

In a min-heap, the smallest element is at the root. In a max-heap, the largest element is at the root.

### Q9. Why is PriorityQueue insertion O(log n)?

After insertion at the end of the heap array, the new element may need to move upward to restore the heap property. This operation takes at most the height of the heap, which is O(log n).

### Q10. Why is PriorityQueue peek() O(1)?

The highest-priority element is stored at the root of the heap, which is at array index 0.

### Q11. Why is ConcurrentHashMap preferred over Hashtable?

ConcurrentHashMap supports more scalable concurrent access through finer-grained coordination and lock-free techniques in selected operations. Hashtable synchronizes its methods using a shared object-level lock.

### Q12. Does ConcurrentHashMap use segment locking?

Java 7 ConcurrentHashMap used segments. Java 8 and later use a bucket-based design with CAS and synchronization at the bin level when needed.

### Q13. Why does ConcurrentHashMap not allow null keys or values?

A null result from `get()` can unambiguously indicate that no mapping is present. Disallowing null also simplifies concurrent retrieval and update semantics.

### Q14. What is CAS?

CAS stands for Compare-And-Set. It is an atomic operation that updates a memory location only if its current value matches an expected value.

### Q15. What is CopyOnWriteArrayList?

It is a thread-safe List implementation that creates a new copy of its underlying array whenever a modification occurs. It is useful for read-heavy and write-light workloads.

### Q16. Why is CopyOnWriteArrayList expensive for write operations?

Every modification requires creating and publishing a new array containing the updated elements. This introduces O(n) time and additional memory allocation.

### Q17. What is a fail-fast iterator?

A fail-fast iterator detects certain unexpected structural modifications during iteration and may throw ConcurrentModificationException.

### Q18. Is ConcurrentModificationException always caused by multiple threads?

No. It can happen in a single thread if the collection is structurally modified outside the iterator while iteration is in progress.

### Q19. What is a snapshot iterator?

A snapshot iterator traverses a fixed snapshot of a collection. Modifications made after the iterator is created are not reflected in that traversal. CopyOnWriteArrayList provides snapshot iterators.

### Q20. What is a weakly consistent iterator?

A weakly consistent iterator supports traversal while concurrent modifications occur. It does not throw ConcurrentModificationException for those updates and may reflect some changes. ConcurrentHashMap provides such iterators.

### Q21. What is the difference between Comparable and Comparator?

Comparable defines the natural ordering inside a class using `compareTo()`. Comparator defines external or custom ordering using `compare()`.

### Q22. Can we have multiple Comparators for the same class?

Yes. We can create different Comparator instances for sorting by name, salary, age, department, or other fields without changing the original class.

### Q23. What happens when a Comparator returns zero?

The two objects are considered equivalent under that comparator's ordering. In TreeMap and TreeSet, they are treated as the same key or element for collection purposes.

### Q24. Which collection should be used for frequent searches?

HashMap is suitable for key-based lookup, and HashSet is suitable for membership checks, because both provide expected O(1) operations.

### Q25. Which collection should be used when sorted data is required?

TreeMap for sorted key-value pairs and TreeSet for sorted unique elements.

### Q26. Which collection should be used when insertion order must be maintained?

LinkedHashMap for key-value pairs and LinkedHashSet for unique elements.

### Q27. Which collection is suitable for producer-consumer communication?

BlockingQueue implementations such as ArrayBlockingQueue and LinkedBlockingQueue are suitable because producers can wait when the queue is full and consumers can wait when it is empty.

---

## 12. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| HashMap load factor | Default 0.75 |
| HashMap default capacity | 16 in typical OpenJDK |
| HashMap threshold | Capacity × Load Factor |
| HashMap resize | Usually doubles capacity |
| HashSet internal structure | HashMap |
| TreeSet internal structure | TreeMap |
| TreeMap internal structure | Red-Black Tree |
| Red-Black Tree | Self-balancing BST |
| TreeMap lookup | O(log n) |
| LinkedHashMap | HashMap + doubly linked list |
| LinkedHashMap default order | Insertion order |
| LinkedHashMap access order | Optional |
| LRU cache | Can be implemented with LinkedHashMap |
| PriorityQueue | Binary heap |
| PriorityQueue default | Min-heap |
| PriorityQueue offer() | O(log n) |
| PriorityQueue poll() | O(log n) |
| PriorityQueue peek() | O(1) |
| ConcurrentHashMap | Thread-safe concurrent Map |
| Java 7 ConcurrentHashMap | Segment-based |
| Java 8+ ConcurrentHashMap | CAS + bucket-level synchronization |
| CopyOnWriteArrayList | Copies array on modification |
| Fail-fast | Detects certain structural modifications |
| Snapshot iterator | Traverses a captured snapshot |
| Weakly consistent iterator | Supports concurrent updates during traversal |
| Comparable | Natural ordering |
| Comparator | Custom ordering |

## 13. Key Takeaways

1. HashMap uses load factor and threshold to determine when resizing should occur.
2. Resizing usually doubles the bucket array capacity and redistributes existing entries.
3. HashSet internally uses HashMap and stores elements as keys.
4. TreeMap uses a Red-Black Tree to maintain sorted keys and provide O(log n) operations.
5. LinkedHashMap combines hash-table lookup with a doubly linked list to preserve iteration order.
6. LinkedHashMap can implement an LRU cache using access-order mode.
7. PriorityQueue uses a binary heap and processes elements according to priority.
8. ConcurrentHashMap supports concurrent access using CAS, synchronization, and other concurrency mechanisms.
9. CopyOnWriteArrayList is suitable when reads are frequent and writes are rare.
10. Fail-fast iterators detect certain structural modifications, while snapshot and weakly consistent iterators support different concurrent traversal models.
11. Comparable defines natural ordering, while Comparator defines custom ordering.
12. Collection selection should depend on access patterns, ordering requirements, uniqueness, memory usage, and concurrency needs.
# 2.4 Java Generics

Java Generics allow developers to write reusable, type-safe code that works with different data types without duplicating implementations.

Generics provide compile-time type checking and reduce the need for explicit type casting.

They are widely used in Java Collections, Spring Data JPA repositories, service layers, utility classes, and enterprise application design.

## 1. Introduction to Generics

Before Generics, Java collections commonly stored objects using the `Object` type.

Example without Generics:

```java
List list = new ArrayList();

list.add("Java");
list.add(100);
list.add(true);

String value = (String) list.get(0);
```

Problems:

- No compile-time type safety.
- Different data types can be stored in the same collection.
- Explicit type casting is required.
- Incorrect casting can cause `ClassCastException` at runtime.

With Generics:

```java
List<String> list = new ArrayList<>();

list.add("Java");
list.add("Spring Boot");

// list.add(100); // Compile-time error

String value = list.get(0);
```

Benefits:

1. Compile-time type safety.
2. Reduced type casting.
3. Reusable classes and methods.
4. Better code readability.
5. Fewer runtime type-related errors.
6. Better integration with Collections and frameworks.

## 2. Generic Classes

A generic class is a class that accepts a type parameter.

The type parameter allows the same class to work with different data types.

### 2.1 Basic Syntax

```java
class ClassName<T> {
    private T value;

    public void setValue(T value) {
        this.value = value;
    }

    public T getValue() {
        return value;
    }
}
```

Here:

- `T` represents a type parameter.
- The actual type is provided when creating an object.
- The compiler checks that the supplied type is used consistently.

### 2.2 Example: Generic Box

```java
class Box<T> {

    private T value;

    public void setValue(T value) {
        this.value = value;
    }

    public T getValue() {
        return value;
    }
}
```

Usage:

```java
public class Main {

    public static void main(String[] args) {

        Box<String> stringBox = new Box<>();
        stringBox.setValue("Java");

        Box<Integer> integerBox = new Box<>();
        integerBox.setValue(100);

        System.out.println(stringBox.getValue());
        System.out.println(integerBox.getValue());
    }
}
```

Output:

```text
Java
100
```

The same `Box` class can store different types without creating separate implementations.

### 2.3 Generic Class with Multiple Type Parameters

A generic class can accept multiple type parameters.

```java
class Pair<K, V> {

    private K key;
    private V value;

    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() {
        return key;
    }

    public V getValue() {
        return value;
    }
}
```

Usage:

```java
Pair<Integer, String> employee =
        new Pair<>(101, "Sumit");

System.out.println(employee.getKey());   // 101
System.out.println(employee.getValue()); // Sumit
```

This design is useful when a class represents related values of different types.

### 2.4 Generic Class with Constructor

```java
class Container<T> {

    private final T data;

    public Container(T data) {
        this.data = data;
    }

    public T getData() {
        return data;
    }
}
```

Usage:

```java
Container<String> container =
        new Container<>("Spring Boot");

System.out.println(container.getData());
```

### 2.5 Generic Class Naming Conventions

Common conventions:

| Type Parameter | Meaning |
|---|---|
| T | Type |
| E | Element |
| K | Key |
| V | Value |
| N | Number |
| R | Result |
| S, U | Additional type parameters |

These are naming conventions, not language restrictions.

## 3. Generic Methods

A generic method declares its own type parameter independently of the class.

A generic method can be defined inside:

- A generic class.
- A non-generic class.
- A class with a different type parameter.

### 3.1 Basic Syntax

```java
public <T> T methodName(T value) {
    return value;
}
```

The type parameter is declared before the return type.

### 3.2 Example: Generic Print Method

```java
class Utility {

    public static <T> void print(T value) {
        System.out.println(value);
    }
}
```

Usage:

```java
Utility.print("Java");
Utility.print(100);
Utility.print(true);
```

Output:

```text
Java
100
true
```

The compiler infers the type from the argument.

### 3.3 Generic Method with Multiple Parameters

```java
public static <T> void printArray(T[] array) {

    for (T element : array) {
        System.out.println(element);
    }
}
```

Usage:

```java
Integer[] numbers = {10, 20, 30};

String[] names = {"Sumit", "Rahul"};

printArray(numbers);
printArray(names);
```

### 3.4 Generic Method with Different Input and Return Types

```java
public static <T, R> R convert(
        T input,
        Function<T, R> converter) {

    return converter.apply(input);
}
```

Usage:

```java
String result = convert(100, Object::toString);

System.out.println(result); // "100"
```

Here:

- `T` is the input type.
- `R` is the return type.
- `Function<T, R>` represents a conversion operation.

### 3.5 Generic Class vs Generic Method

| Feature | Generic Class | Generic Method |
|---|---|---|
| Type parameter | Declared at class level | Declared at method level |
| Scope | Entire class | Only the method |
| Declaration | `class Box<T>` | `<T> void print(T value)` |
| Type selection | When creating an object | When invoking the method |
| Usage | Reusable typed objects | Reusable typed operations |

Example:

```java
class Storage<T> {

    private T value;

    public void setValue(T value) {
        this.value = value;
    }

    public <R> R transform(Function<T, R> converter) {
        return converter.apply(value);
    }
}
```

Here, `T` belongs to the class, while `R` belongs to the method.

## 4. Type Parameters

A type parameter is a placeholder representing a type that will be specified when using a generic class, interface, or method.

Example:

```java
class Repository<T> {

    private T entity;

    public void save(T entity) {
        this.entity = entity;
    }

    public T find() {
        return entity;
    }
}
```

Usage:

```java
Repository<String> repository = new Repository<>();

repository.save("Java");

String result = repository.find();
```

The compiler treats `T` as `String` for this usage.

### 4.1 Multiple Type Parameters

```java
class Response<T, E> {

    private T data;
    private E error;

    public Response(T data, E error) {
        this.data = data;
        this.error = error;
    }
}
```

Usage:

```java
Response<String, Integer> response =
        new Response<>("Success", 200);
```

### 4.2 Type Inference with the Diamond Operator

Java supports the diamond operator (`<>`) to infer generic types from the declaration context.

Without diamond operator:

```java
List<String> names = new ArrayList<String>();
```

With diamond operator:

```java
List<String> names = new ArrayList<>();
```

The compiler infers the generic type.

### 4.3 Type Inference in Generic Methods

```java
public static <T> T identity(T value) {
    return value;
}
```

Usage:

```java
String name = identity("Sumit");

Integer number = identity(100);
```

The compiler infers `T` from the method arguments and target typing where applicable.

## 5. Bounded Types

Bounded types restrict the types that can be supplied to a generic class or method.

Without bounds, a type parameter can generally represent any reference type.

With bounds, we can restrict it to:

- A specific superclass or interface.
- A type implementing one or more interfaces.
- A hierarchy of related types.

### 5.1 Upper Bounded Type Parameter

An upper bound restricts a type parameter to a specified type or its subtypes.

Syntax:

```java
<T extends Number>
```

Example:

```java
class Calculator<T extends Number> {

    private T number;

    public Calculator(T number) {
        this.number = number;
    }

    public double square() {
        return number.doubleValue() * number.doubleValue();
    }
}
```

Usage:

```java
Calculator<Integer> integerCalculator =
        new Calculator<>(10);

Calculator<Double> doubleCalculator =
        new Calculator<>(5.5);
```

This is allowed because Integer and Double extend Number.

But:

```java
// Calculator<String> calculator = new Calculator<>("Java");
```

This is not allowed because String does not extend Number.

### 5.2 Why Do We Use Bounded Types?

Bounded types allow us to call methods declared by the bound.

Example:

```java
public static <T extends Number> double sum(
        T first,
        T second) {

    return first.doubleValue() + second.doubleValue();
}
```

Because `T` extends Number, the compiler knows that `doubleValue()` is available.

### 5.3 Multiple Bounds

A type parameter can have multiple bounds.

Syntax:

```java
<T extends ClassName & Interface1 & Interface2>
```

Example:

```java
interface Printable {
    void print();
}

interface SerializableData {
    void serialize();
}

class DataProcessor<T extends Number
                       & Printable
                       & SerializableData> {

    public void process(T data) {
        data.print();
        data.serialize();
        System.out.println(data.doubleValue());
    }
}
```

Important rules:

- A type parameter can have one class bound and multiple interface bounds.
- If a class bound exists, it must appear first.
- Multiple bounds are separated by `&`.

### 5.4 Bounded Generic Method

```java
public static <T extends Comparable<T>> T findMaximum(
        T first,
        T second) {

    return first.compareTo(second) > 0 ? first : second;
}
```

Usage:

```java
System.out.println(findMaximum(10, 20));       // 20
System.out.println(findMaximum("Java", "SQL")); // Java
```

The method accepts types that implement the required Comparable relationship.

## 6. Wildcards

A wildcard represents an unknown type in a generic type expression.

Java uses the `?` symbol to represent a wildcard.

Wildcards are useful when a method needs to accept generic collections with different type arguments.

### 6.1 Unbounded Wildcard

Syntax:

```java
<?>
```

It represents an unknown type.

Example:

```java
public static void printList(List<?> list) {

    for (Object value : list) {
        System.out.println(value);
    }
}
```

Usage:

```java
List<String> names = List.of("Sumit", "Rahul");

List<Integer> numbers = List.of(10, 20, 30);

printList(names);
printList(numbers);
```

The method accepts a List of any reference type.

Important points:

- You can read elements as Object.
- You cannot safely add arbitrary values to the list.
- You can add `null`, although this is rarely useful.
- The wildcard does not mean that the list contains mixed types.

### 6.2 Why Can't We Add Values to List<?>?

Consider:

```java
List<?> list = new ArrayList<String>();
```

The actual element type is unknown.

If Java allowed:

```java
list.add(100);
```

it could violate the original list's type safety.

Therefore, adding non-null values is not allowed through an unbounded wildcard reference.

### 6.3 Upper Bounded Wildcard

Syntax:

```java
<? extends Type>
```

It means the unknown type is the specified type or a subtype of it.

Example:

```java
public static double calculateTotal(
        List<? extends Number> numbers) {

    double total = 0;

    for (Number number : numbers) {
        total += number.doubleValue();
    }

    return total;
}
```

Usage:

```java
List<Integer> integers = List.of(10, 20, 30);

List<Double> decimals = List.of(10.5, 20.5);

System.out.println(calculateTotal(integers));
System.out.println(calculateTotal(decimals));
```

Both Integer and Double extend Number.

Important points:

- You can safely read elements as Number.
- You cannot add an Integer, Double, or another non-null value because the exact element type is unknown.
- Reading is the primary use case.

### 6.4 Lower Bounded Wildcard

Syntax:

```java
<? super Type>
```

It means the unknown type is the specified type or one of its supertypes.

Example:

```java
public static void addNumbers(
        List<? super Integer> numbers) {

    numbers.add(10);
    numbers.add(20);
    numbers.add(30);
}
```

Usage:

```java
List<Integer> integers = new ArrayList<>();

List<Number> numbers = new ArrayList<>();

List<Object> objects = new ArrayList<>();

addNumbers(integers);
addNumbers(numbers);
addNumbers(objects);
```

All three are valid because Integer, Number, and Object satisfy the lower-bound relationship.

Important points:

- You can safely add Integer values.
- You cannot safely add Double values.
- When reading, the compiler only guarantees Object.

### 6.5 Wildcard Comparison

| Wildcard | Meaning | Reading | Adding |
|---|---|---|---|
| `<?>` | Unknown type | As Object | Only null |
| `<? extends Number>` | Number or subtype | As Number | Only null |
| `<? super Integer>` | Integer or supertype | As Object | Integer and its subtypes |

## 7. Upper and Lower Bounds

Bounds are used to control the types accepted by generic classes and methods.

There are two important forms:

1. Upper bounds.
2. Lower bounds.

### 7.1 Upper Bound with extends

Upper bounds restrict the accepted type to a given type or its subtypes.

For a type parameter:

```java
<T extends Number>
```

For a wildcard:

```java
List<? extends Number>
```

Example hierarchy:

```text
           Number
          /      \
      Integer    Double
```

Both Integer and Double are valid types for `T extends Number`.

### 7.2 Lower Bound with super

Lower bounds are supported with wildcards.

Example:

```java
List<? super Integer>
```

Accepted types include:

```text
Integer
Number
Object
```

The list can safely receive Integer values.

### 7.3 Important Difference

| Feature | Upper Bound | Lower Bound |
|---|---|---|
| Syntax | `extends` | `super` |
| Restricts to | A type and its subtypes | A type and its supertypes |
| Typical use | Reading values | Adding values |
| Example | `List<? extends Number>` | `List<? super Integer>` |

### 7.4 Important Rule

Java does not support lower-bounded type parameters in generic class or method declarations.

This is valid:

```java
public <T extends Number> void process(T value) {
}
```

This is invalid:

```java
// public <T super Integer> void process(T value) { }
```

The `super` keyword is used with wildcard type arguments, not type parameter bounds.

## 8. PECS Principle

PECS stands for:

**Producer Extends, Consumer Super.**

It is a guideline for choosing wildcard bounds.

### 8.1 Producer Extends

If a collection produces values that your method reads, use `extends`.

Example:

```java
public static double sum(
        List<? extends Number> numbers) {

    double total = 0;

    for (Number number : numbers) {
        total += number.doubleValue();
    }

    return total;
}
```

The list produces Number values for the method.

Therefore:

```java
List<? extends Number>
```

### 8.2 Consumer Super

If a collection consumes values that your method adds, use `super`.

Example:

```java
public static void addIntegers(
        List<? super Integer> numbers) {

    numbers.add(10);
    numbers.add(20);
}
```

The list consumes Integer values.

Therefore:

```java
List<? super Integer>
```

### 8.3 Copying Elements Using PECS

A common example is copying elements from one list to another.

```java
public static <T> void copy(
        List<? super T> destination,
        List<? extends T> source) {

    for (T item : source) {
        destination.add(item);
    }
}
```

Usage:

```java
List<Integer> source =
        List.of(10, 20, 30);

List<Number> destination =
        new ArrayList<>();

copy(destination, source);

System.out.println(destination);
```

Output:

```text
[10, 20, 30]
```

Explanation:

- `source` produces T values, so it uses `extends`.
- `destination` consumes T values, so it uses `super`.

### 8.4 PECS Summary

| Requirement | Recommended Wildcard |
|---|---|
| Read values from a collection | `? extends T` |
| Add values to a collection | `? super T` |
| Both read and write with a specific type | `T` |
| Accept any unknown type | `?` |

**Interview takeaway:** Use `extends` when a structure produces values and `super` when it consumes values.

## 9. Type Erasure

Type erasure is the mechanism Java uses to implement generics while maintaining compatibility with older Java bytecode and runtime systems.

At compile time, the compiler checks generic types and then removes most generic type information from the generated bytecode.

### 9.1 Example

Generic code:

```java
List<String> names = new ArrayList<>();

names.add("Java");

String name = names.get(0);
```

Conceptually, after type erasure, the generated operations resemble:

```java
List names = new ArrayList();

names.add("Java");

String name = (String) names.get(0);
```

The compiler inserts the required type casts.

This is a conceptual illustration, not an exact decompilation of every generated instruction.

### 9.2 What Happens to Type Parameters?

The compiler generally replaces:

- Unbounded type parameters with Object.
- Bounded type parameters with their leftmost bound.

Example:

```java
class Box<T> {
    private T value;

    public void set(T value) {
        this.value = value;
    }

    public T get() {
        return value;
    }
}
```

After erasure, it behaves approximately like:

```java
class Box {
    private Object value;

    public void set(Object value) {
        this.value = value;
    }

    public Object get() {
        return value;
    }
}
```

For a bounded type:

```java
class Calculator<T extends Number> {
    private T value;
}
```

The erased field type is Number rather than Object.

### 9.3 Why Does Java Use Type Erasure?

Main reasons:

1. Backward compatibility with pre-generics Java code.
2. Generic type checking at compile time.
3. Avoiding a separate runtime class for every generic type argument.
4. Compatibility with the existing Java Virtual Machine type system.

### 9.4 Limitations Caused by Type Erasure

#### 1. Cannot Create an Object Directly from a Type Parameter

Invalid:

```java
class Box<T> {

    // T value = new T(); // Compile-time error
}
```

The runtime does not know the actual type represented by T.

Alternative: Pass a Class object.

```java
class Box<T> {

    private final T value;

    Box(Class<T> type) throws ReflectiveOperationException {
        this.value = type.getDeclaredConstructor().newInstance();
    }
}
```

This example assumes the type has an accessible no-argument constructor.

#### 2. Cannot Create Generic Arrays Directly

Invalid:

```java
// T[] array = new T[10];
```

Because the actual component type is not available at runtime.

#### 3. Cannot Use Primitive Types as Generic Arguments

Invalid:

```java
// List<int> numbers = new ArrayList<>();
```

Use wrapper types:

```java
List<Integer> numbers = new ArrayList<>();
```

#### 4. Cannot Overload Methods Based Only on Generic Type Arguments

Invalid:

```java
// void process(List<String> values) { }
// void process(List<Integer> values) { }
```

After erasure, both methods have the same parameter type:

```java
process(List values)
```

This creates a method signature conflict.

#### 5. Cannot Use instanceof with a Parameterized Type

Invalid:

```java
// if (value instanceof List<String>) { }
```

Because the runtime does not retain the concrete generic argument in the way this check requires.

This is allowed:

```java
if (value instanceof List<?>) {
    System.out.println("It is a List");
}
```

### 9.5 Raw Types

A raw type is a generic class or interface used without specifying its type argument.

Example:

```java
List list = new ArrayList();

list.add("Java");
list.add(100);
```

Raw types are allowed mainly for backward compatibility but should generally be avoided.

Prefer:

```java
List<String> list = new ArrayList<>();
```

### 9.6 Reifiable and Non-Reifiable Types

A reifiable type has all the type information available at runtime.

Examples:

```java
String
Integer
List<?>
```

A non-reifiable type does not have all its generic type information available at runtime.

Examples:

```java
List<String>
List<Integer>
T
```

This distinction explains why some operations, such as `instanceof List<?>`, are permitted while `instanceof List<String>` is not.

**Interview takeaway:** Type erasure provides compile-time generic type safety while keeping runtime behavior compatible with Java's existing type system.

## 10. Generic Interfaces

An interface can also declare type parameters.

Generic interfaces are useful when multiple implementations need to follow the same contract for different data types.

### 10.1 Basic Syntax

```java
interface InterfaceName<T> {

    void save(T value);

    T find();
}
```

### 10.2 Example: Generic Repository Interface

```java
interface Repository<T, ID> {

    T save(T entity);

    Optional<T> findById(ID id);

    List<T> findAll();

    void deleteById(ID id);
}
```

Here:

- `T` represents the entity type.
- `ID` represents the identifier type.

### 10.3 Implementing a Generic Interface

```java
class Employee {
    private Long id;
    private String name;

    public Employee(Long id, String name) {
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

Implementation:

```java
class EmployeeRepository
        implements Repository<Employee, Long> {

    private final Map<Long, Employee> database =
            new HashMap<>();

    @Override
    public Employee save(Employee employee) {
        database.put(employee.getId(), employee);
        return employee;
    }

    @Override
    public Optional<Employee> findById(Long id) {
        return Optional.ofNullable(database.get(id));
    }

    @Override
    public List<Employee> findAll() {
        return new ArrayList<>(database.values());
    }

    @Override
    public void deleteById(Long id) {
        database.remove(id);
    }
}
```

The implementation fixes the generic types:

```java
Repository<Employee, Long>
```

### 10.4 Generic Interface with Multiple Implementations

```java
interface Processor<T> {
    void process(T data);
}
```

String implementation:

```java
class StringProcessor implements Processor<String> {

    @Override
    public void process(String data) {
        System.out.println(data.toUpperCase());
    }
}
```

Integer implementation:

```java
class IntegerProcessor implements Processor<Integer> {

    @Override
    public void process(Integer data) {
        System.out.println(data * 2);
    }
}
```

Both implementations follow the same interface contract while working with different data types.

### 10.5 Generic Interface vs Generic Class

| Feature | Generic Interface | Generic Class |
|---|---|---|
| Purpose | Defines a reusable contract | Provides reusable implementation |
| Declaration | `interface Repository<T>` | `class RepositoryImpl<T>` |
| Implementation | Implemented by classes | Used through object creation |
| Common usage | Repository, Processor, Handler | Container, Storage, Service |

## 11. Generic Repository Design

Generic repository design is a common enterprise application pattern.

It provides reusable data-access operations for different entity types.

Instead of writing the same CRUD methods for every entity, we can define a generic repository contract.

### 11.1 Problem Without Generic Repository

Suppose an application has:

- EmployeeRepository.
- DepartmentRepository.
- ProductRepository.
- OrderRepository.

Without a generic design, each repository may repeat similar methods:

```java
Employee save(Employee employee);

Employee findById(Long id);

List<Employee> findAll();

void deleteById(Long id);
```

The same structure is repeated for every entity.

This creates duplication and makes maintenance harder.

### 11.2 Generic Repository Interface

```java
public interface GenericRepository<T, ID> {

    T save(T entity);

    Optional<T> findById(ID id);

    List<T> findAll();

    void deleteById(ID id);
}
```

Here:

- `T` represents the entity.
- `ID` represents the primary-key type.

### 11.3 Generic Repository Implementation

For learning purposes, consider an in-memory implementation:

```java
public class InMemoryRepository<T, ID>
        implements GenericRepository<T, ID> {

    private final Map<ID, T> database = new HashMap<>();

    private final Function<T, ID> idExtractor;

    public InMemoryRepository(Function<T, ID> idExtractor) {
        this.idExtractor = idExtractor;
    }

    @Override
    public T save(T entity) {
        ID id = idExtractor.apply(entity);
        database.put(id, entity);
        return entity;
    }

    @Override
    public Optional<T> findById(ID id) {
        return Optional.ofNullable(database.get(id));
    }

    @Override
    public List<T> findAll() {
        return new ArrayList<>(database.values());
    }

    @Override
    public void deleteById(ID id) {
        database.remove(id);
    }
}
```

This example uses a `Function<T, ID>` to extract the entity's identifier.

### 11.4 Employee Entity

```java
class Employee {

    private final Long id;
    private final String name;

    public Employee(Long id, String name) {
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

### 11.5 Using the Generic Repository

```java
GenericRepository<Employee, Long> employeeRepository =
        new InMemoryRepository<>(Employee::getId);

Employee employee = new Employee(101L, "Sumit");

employeeRepository.save(employee);

Optional<Employee> result =
        employeeRepository.findById(101L);

result.ifPresent(e -> System.out.println(e.getName()));
```

The same generic implementation can be reused for other entity types.

### 11.6 Spring Data JPA Generic Repository

Spring Data JPA already provides a generic repository abstraction.

Example:

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

Here:

- `Employee` is the entity type.
- `Long` is the primary-key type.
- `JpaRepository` provides common persistence operations.

Common inherited methods include:

```java
save(entity);

findById(id);

findAll();

deleteById(id);

existsById(id);

count();
```

Spring Data JPA creates the repository implementation at runtime.

### 11.7 Generic Base Repository in Spring Boot

Sometimes an application needs shared repository behavior.

A custom base interface can extend Spring Data's repository abstraction.

```java
@NoRepositoryBean
public interface BaseRepository<T, ID>
        extends JpaRepository<T, ID> {

    // Add common repository methods here.
}
```

The `@NoRepositoryBean` annotation tells Spring Data not to create a repository bean directly for this intermediate interface.

An entity-specific repository can extend it:

```java
public interface EmployeeRepository
        extends BaseRepository<Employee, Long> {
}
```

This allows multiple repositories to inherit common behavior.

### 11.8 Generic Service Design

Generics can also reduce duplication in service-layer code.

Example:

```java
public interface CrudService<T, ID> {

    T create(T entity);

    Optional<T> getById(ID id);

    List<T> getAll();

    void delete(ID id);
}
```

An implementation can be reused across entities, although entity-specific business rules should remain in the appropriate service.

### 11.9 Important Design Considerations

Generic repositories are useful for common CRUD operations, but they should not hide entity-specific business logic.

For example:

- EmployeeService may validate employee email uniqueness.
- PaymentService may validate transaction limits.
- OrderService may enforce order lifecycle rules.

These operations should remain in domain-specific services rather than being forced into one generic repository.

**Interview takeaway:** Generics help create reusable repository contracts and implementations. Spring Data JPA uses generics extensively through interfaces such as `JpaRepository<T, ID>`.

---

## 12. Common Generic Programming Mistakes

### 12.1 Using Raw Types

Avoid:

```java
List list = new ArrayList();
```

Prefer:

```java
List<String> list = new ArrayList<>();
```

### 12.2 Using Incompatible Generic Types

Invalid:

```java
List<Integer> numbers = new ArrayList<>();

// List<Number> values = numbers;
```

Even though Integer extends Number, `List<Integer>` is not a subtype of `List<Number>`.

This is because Java generic types are invariant.

### 12.3 Understanding Invariance

Consider:

```java
List<Integer> integers = new ArrayList<>();
```

If Java allowed:

```java
List<Number> numbers = integers;
```

we could then write:

```java
numbers.add(10.5);
```

This would insert a Double into a list intended to contain Integer values.

Therefore, Java does not allow this assignment.

Use an upper-bounded wildcard for reading:

```java
List<? extends Number> numbers = integers;
```

### 12.4 Confusing Type Parameter Bounds with Wildcards

Type parameter:

```java
<T extends Number>
```

Wildcard:

```java
List<? extends Number>
```

Both use `extends`, but they serve different purposes.

- Type parameter bounds restrict a declared type parameter.
- Wildcards describe an unknown type argument at a particular usage point.

### 12.5 Trying to Instantiate a Type Parameter

Invalid:

```java
// T object = new T();
```

The actual type is not known at runtime due to type erasure.

Use a supplied factory, constructor reference, or Class object when object creation is required.

---

## 13. Important Interview Questions and Answers

### Q1. What are Generics in Java?

Generics allow classes, interfaces, and methods to operate on different data types while maintaining compile-time type safety.

### Q2. Why do we use Generics?

Generics reduce explicit casting, prevent many type-related errors at compile time, improve reusability, and make code easier to maintain.

### Q3. What is the difference between a generic class and a generic method?

A generic class declares type parameters at class level, while a generic method declares its own type parameters at method level.

### Q4. What is a type parameter?

A type parameter is a placeholder such as T, E, K, or V that represents a type supplied when using a generic class, interface, or method.

### Q5. What are bounded types?

Bounded types restrict the types that can be used with a generic parameter. For example, `<T extends Number>` allows Number and its subtypes.

### Q6. Can we specify multiple bounds?

Yes. A type parameter can have one class bound and multiple interface bounds.

```java
<T extends Number & Serializable & Comparable<T>>
```

If a class bound exists, it must appear first.

### Q7. What is a wildcard in Java Generics?

A wildcard (`?`) represents an unknown generic type. It allows methods to accept collections with different type arguments.

### Q8. What is the difference between `<?>` and `<? extends Number>`?

`<?>` accepts a collection of any unknown type. `<? extends Number>` accepts a collection whose element type is Number or a subtype of Number.

### Q9. What is the difference between extends and super?

`extends` represents an upper bound and is useful for reading values. `super` represents a lower bound and is useful for adding values.

### Q10. Explain the PECS principle.

PECS means Producer Extends, Consumer Super. Use `extends` when reading from a source and `super` when writing to a destination.

### Q11. Can we add elements to `List<? extends Number>`?

No, except null. The actual element type is unknown, so adding an arbitrary Number or its subtype cannot be guaranteed to be type-safe.

### Q12. Can we add elements to `List<? super Integer>`?

Yes. Integer values and its subtypes can be added. When reading, the compiler only guarantees Object.

### Q13. Why is `List<Integer>` not a subtype of `List<Number>`?

Java generics are invariant. Allowing this assignment could permit inserting a Double into a List<Integer>.

### Q14. What is type erasure?

Type erasure is the compiler mechanism that removes most generic type information from bytecode, replacing unbounded type parameters with Object and bounded parameters with their leftmost bound.

### Q15. Why does Java use type erasure?

It maintains backward compatibility with older Java versions and allows generic code to work with the existing JVM type system.

### Q16. Can we create an object using `new T()`?

No. The runtime does not know the actual type represented by T because of type erasure.

### Q17. Can we create generic arrays?

Not directly. For example, `new T[10]` is not allowed because the runtime component type is unavailable.

### Q18. Can we use primitive types in Generics?

No. Java Generics require reference types. Use wrapper classes such as Integer, Double, and Boolean.

### Q19. Can we overload methods using different generic type arguments?

Not if their signatures become identical after type erasure.

For example, `process(List<String>)` and `process(List<Integer>)` have the same erased parameter signature.

### Q20. What is a raw type?

A raw type is a generic class or interface used without specifying its type argument, such as `List` instead of `List<String>`. It weakens type safety and should generally be avoided.

### Q21. What is the difference between Comparable and Generics?

Generics provide type parameters and type safety. Comparable defines the natural ordering of objects. They solve different problems but can be used together.

### Q22. How are Generics used in Spring Data JPA?

Spring Data JPA uses generic interfaces such as `JpaRepository<T, ID>`, where T represents the entity and ID represents its primary-key type.

### Q23. What is a generic repository?

A generic repository defines reusable data-access operations using type parameters, allowing common CRUD behavior to be shared across different entity types.

### Q24. Can a generic interface have multiple implementations?

Yes. Different classes can implement the same generic interface using different concrete type arguments.

### Q25. What is the difference between `T` and `?`?

`T` is a named type parameter that represents a specific type within its declared scope. `?` is an unknown type represented by a wildcard.

---

## 14. Quick Revision Cheat Sheet

| Concept | Syntax / Key Point |
|---|---|
| Generic class | `class Box<T>` |
| Generic method | `<T> void print(T value)` |
| Multiple type parameters | `<K, V>` |
| Type parameter | Placeholder for a type |
| Upper bounded type | `<T extends Number>` |
| Multiple bounds | `<T extends A & B>` |
| Unbounded wildcard | `<?>` |
| Upper bounded wildcard | `<? extends Number>` |
| Lower bounded wildcard | `<? super Integer>` |
| PECS | Producer Extends, Consumer Super |
| Type erasure | Generic type information mostly removed from bytecode |
| Generic interface | `interface Repository<T, ID>` |
| Generic repository | `Repository<Employee, Long>` |
| Spring Data JPA | `JpaRepository<Employee, Long>` |
| Raw type | `List` |
| Parameterized type | `List<String>` |
| Diamond operator | `new ArrayList<>()` |
| Generic array | Cannot directly create `new T[]` |
| Primitive generic argument | Not allowed; use wrapper types |
| Generic invariance | `List<Integer>` is not `List<Number>` |

## 15. Key Takeaways

1. Generics provide compile-time type safety and reusable code.
2. Generic classes and methods allow the same implementation to work with multiple data types.
3. Type parameters such as T, E, K, and V represent placeholder types.
4. Bounded types restrict which types can be supplied to generic declarations.
5. Wildcards allow methods to accept collections with different generic type arguments.
6. Upper bounds use `extends`, while lower bounds use `super`.
7. PECS means Producer Extends, Consumer Super.
8. Java generics are invariant, so `List<Integer>` is not a subtype of `List<Number>`.
9. Type erasure removes most generic type information from generated bytecode.
10. Generic interfaces provide reusable contracts for different implementations.
11. Generic repository patterns reduce repetitive CRUD code.
12. Spring Data JPA uses generics extensively through `JpaRepository<T, ID>`.

# 2.5 Java 8+ Functional Programming

## 1. Introduction to Functional Programming

Functional programming is a programming paradigm that focuses on using functions to process data rather than relying entirely on mutable state and imperative statements.

Java introduced major functional programming capabilities in Java 8, including:

- Lambda expressions.
- Functional interfaces.
- Method references.
- Stream API.
- Optional.
- Default and static methods in interfaces.

These features allow developers to write cleaner, more declarative, and maintainable code.

### Imperative vs Declarative Programming

**Imperative programming:** Describes how to perform an operation step by step.

**Declarative programming:** Describes what result is required without explicitly specifying every step.

```java
List<String> names = List.of("John", "Alice", "Bob");

// Imperative approach
List<String> result = new ArrayList<>();

for (String name : names) {
    if (name.length() > 3) {
        result.add(name.toUpperCase());
    }
}

// Declarative approach using Stream API
List<String> result2 = names.stream()
        .filter(name -> name.length() > 3)
        .map(String::toUpperCase)
        .toList();
```

The Stream API makes the data-processing logic more expressive.

---

## 2. Lambda Expressions

A lambda expression is an anonymous function that can be passed as an argument or assigned to a functional interface.

It provides a concise way to implement the single abstract method of a functional interface.

### Syntax

```java
(parameters) -> expression
```

For multiple statements:

```java
(parameters) -> {
    // Multiple statements
    return result;
}
```

### Examples

```java
// No parameters
Runnable runnable = () -> System.out.println("Running");

// One parameter
Consumer<String> consumer =
        name -> System.out.println(name);

// Multiple parameters
Comparator<Integer> comparator =
        (a, b) -> a.compareTo(b);

// Multiple statements
BiFunction<Integer, Integer, Integer> addition = (a, b) -> {
    int result = a + b;
    return result;
};
```

### Lambda Expression vs Anonymous Inner Class

| Lambda Expression | Anonymous Inner Class |
|---|---|
| Introduced in Java 8 | Available before Java 8 |
| Concise syntax | More verbose |
| Implements a functional interface's abstract method | Can implement an interface or extend a class |
| `this` refers to the enclosing object | `this` refers to the anonymous class instance |
| Does not introduce a new class scope in the same way | Creates an anonymous class instance |

Example:

```java
// Anonymous inner class
Runnable task1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("Task running");
    }
};

// Lambda expression
Runnable task2 = () -> System.out.println("Task running");
```

### Variable Capture and Effectively Final Variables

A lambda can access local variables from its enclosing method only when those variables are final or effectively final.

A variable is effectively final when it is assigned once and is not reassigned afterward.

```java
public void process() {
    int multiplier = 10;

    Function<Integer, Integer> function =
            number -> number * multiplier;

    System.out.println(function.apply(5));
}
```

The following is invalid:

```java
int multiplier = 10;

Function<Integer, Integer> function =
        number -> number * multiplier;

multiplier = 20; // Compilation error
```

The restriction helps avoid confusing variable-capture behavior.

**Important:** A lambda can still modify the internal state of a mutable object referenced by an effectively final variable. However, doing so can introduce thread-safety problems.

---

## 3. Functional Interfaces

A functional interface is an interface that contains exactly one abstract method.

It is also known as a Single Abstract Method (SAM) interface.

Functional interfaces are the foundation of lambda expressions in Java.

### Example

```java
@FunctionalInterface
interface Calculator {

    int calculate(int a, int b);

}
```

Implementation using a lambda:

```java
Calculator addition = (a, b) -> a + b;

System.out.println(addition.calculate(10, 20));
```

Output:

```text
30
```

### Important Rules

1. A functional interface must have exactly one abstract method.
2. It can contain multiple default methods.
3. It can contain multiple static methods.
4. Methods inherited from `Object`, such as `toString()` and `equals()`, do not count as additional abstract methods for this purpose.
5. The `@FunctionalInterface` annotation is optional but recommended.

### Built-in Functional Interfaces

Java provides commonly used functional interfaces in the `java.util.function` package.

| Interface | Main Method | Purpose |
|---|---|---|
| Predicate<T> | `test(T)` | Checks a condition and returns boolean |
| Function<T, R> | `apply(T)` | Converts one value into another |
| Consumer<T> | `accept(T)` | Consumes a value without returning a result |
| Supplier<T> | `get()` | Supplies a value without taking input |
| BiFunction<T, U, R> | `apply(T, U)` | Takes two inputs and returns a result |
| BiPredicate<T, U> | `test(T, U)` | Takes two inputs and returns boolean |
| BiConsumer<T, U> | `accept(T, U)` | Consumes two inputs |
| UnaryOperator<T> | `apply(T)` | Takes and returns the same type |
| BinaryOperator<T> | `apply(T, T)` | Takes two values of the same type and returns that type |

### Custom Functional Interface

```java
@FunctionalInterface
interface PaymentProcessor {

    void processPayment(double amount);

}
```

Usage:

```java
PaymentProcessor processor =
        amount -> System.out.println("Processing: " + amount);

processor.processPayment(1500);
```

A custom functional interface is useful when the application needs a domain-specific callback or operation that is not clearly represented by the standard interfaces.

---

## 4. Predicate, Function, Consumer and Supplier

These four interfaces are among the most commonly used functional interfaces in Java.

### 4.1 Predicate<T>

A Predicate accepts one input and returns a boolean.

It is commonly used for filtering and condition checking.

Method:

```java
boolean test(T t);
```

Example:

```java
Predicate<Integer> isEven = number -> number % 2 == 0;

System.out.println(isEven.test(10)); // true
System.out.println(isEven.test(7));  // false
```

Combining predicates:

```java
Predicate<Integer> isPositive = number -> number > 0;
Predicate<Integer> isEven = number -> number % 2 == 0;

Predicate<Integer> positiveEven = isPositive.and(isEven);

System.out.println(positiveEven.test(10)); // true
System.out.println(positiveEven.test(-4)); // false
```

Important methods:

- `and()` - combines two predicates using logical AND.
- `or()` - combines two predicates using logical OR.
- `negate()` - reverses the condition.
- `isEqual()` - creates a predicate that checks equality with a specified object.

### 4.2 Function<T, R>

A Function accepts one input and returns a transformed result.

Method:

```java
R apply(T t);
```

Example:

```java
Function<String, Integer> lengthFunction =
        text -> text.length();

System.out.println(lengthFunction.apply("Java")); // 4
```

Function composition:

```java
Function<Integer, Integer> multiplyByTwo =
        number -> number * 2;

Function<Integer, Integer> addTen =
        number -> number + 10;

Function<Integer, Integer> combined =
        multiplyByTwo.andThen(addTen);

System.out.println(combined.apply(5)); // 20
```

Important methods:

- `andThen()` - executes the current function first, then the next function.
- `compose()` - executes the supplied function first, then the current function.
- `identity()` - returns a function that returns its input unchanged.

### 4.3 Consumer<T>

A Consumer accepts an input but does not return a result.

It is commonly used for printing, logging, notifications, and other side-effect operations.

Method:

```java
void accept(T t);
```

Example:

```java
Consumer<String> printer =
        message -> System.out.println(message);

printer.accept("Hello Java");
```

Chaining consumers:

```java
Consumer<String> printUpperCase =
        text -> System.out.println(text.toUpperCase());

Consumer<String> printLength =
        text -> System.out.println(text.length());

Consumer<String> combined =
        printUpperCase.andThen(printLength);

combined.accept("java");
```

Output:

```text
JAVA
4
```

### 4.4 Supplier<T>

A Supplier does not accept input but returns a value.

It is commonly used for lazy object creation, generating values, and supplying default values.

Method:

```java
T get();
```

Example:

```java
Supplier<String> supplier =
        () -> "Java Programming";

System.out.println(supplier.get());
```

Lazy object creation:

```java
Supplier<List<String>> listSupplier = ArrayList::new;

List<String> names = listSupplier.get();
```

### Comparison

| Interface | Input | Output | Common Use |
|---|---|---|---|
| Predicate<T> | One | Boolean | Validation and filtering |
| Function<T, R> | One | Result | Transformation |
| Consumer<T> | One | Nothing | Logging and processing |
| Supplier<T> | None | Result | Lazy creation and value generation |

### Practical Example

```java
List<String> names = List.of("John", "Alice", "Bob", "David");

Predicate<String> validName = name -> name.length() > 3;

Function<String, String> toUpperCase = String::toUpperCase;

Consumer<String> printer = System.out::println;

names.stream()
        .filter(validName)
        .map(toUpperCase)
        .forEach(printer);
```

---

## 5. Method References

A method reference is a shorter way of writing a lambda expression when the lambda only calls an existing method.

The `::` operator is used for method references.

### Types of Method References

#### 5.1 Static Method Reference

Syntax:

```java
ClassName::staticMethod
```

Example:

```java
Function<String, Integer> parser = Integer::parseInt;

System.out.println(parser.apply("100"));
```

Equivalent lambda:

```java
Function<String, Integer> parser =
        text -> Integer.parseInt(text);
```

#### 5.2 Instance Method Reference of a Particular Object

Syntax:

```java
object::instanceMethod
```

Example:

```java
Consumer<String> printer = System.out::println;

printer.accept("Hello Java");
```

Equivalent lambda:

```java
Consumer<String> printer =
        text -> System.out.println(text);
```

#### 5.3 Instance Method Reference of an Arbitrary Object of a Particular Type

Syntax:

```java
ClassName::instanceMethod
```

Example:

```java
Function<String, String> converter = String::toUpperCase;

System.out.println(converter.apply("java"));
```

Another example:

```java
List<String> names = List.of("John", "Alice", "Bob");

names.stream()
        .map(String::toUpperCase)
        .forEach(System.out::println);
```

#### 5.4 Constructor Reference

Syntax:

```java
ClassName::new
```

Example:

```java
Supplier<ArrayList<String>> supplier = ArrayList::new;

List<String> names = supplier.get();
```

With a constructor argument:

```java
Function<String, StringBuilder> builderFunction =
        StringBuilder::new;

StringBuilder builder = builderFunction.apply("Java");
```

### Method Reference vs Lambda

| Method Reference | Lambda |
|---|---|
| Shorter syntax when an existing method can be called directly | More flexible |
| Uses `::` operator | Uses `->` operator |
| Delegates to an existing method or constructor | Can contain custom logic |

**Interview Tip:** A method reference is not a separate execution model. It is a concise way to express certain lambda expressions.

---

## 6. Stream API

The Stream API was introduced in Java 8 to process collections and other data sources in a declarative way.

A Stream represents a sequence of elements that supports functional-style operations such as filtering, mapping, sorting, and aggregation.

### Important Characteristics

1. A Stream does not store data.
2. It processes data from a source such as a collection, array, or generated sequence.
3. It supports intermediate and terminal operations.
4. It is generally lazy until a terminal operation is executed.
5. A Stream cannot be reused after a terminal operation.
6. Stream operations do not normally modify the original collection.
7. Streams can be processed sequentially or in parallel.

### Creating Streams

From a collection:

```java
List<String> names = List.of("John", "Alice", "Bob");

Stream<String> stream = names.stream();
```

From an array:

```java
String[] names = {"John", "Alice", "Bob"};

Stream<String> stream = Arrays.stream(names);
```

Using Stream.of():

```java
Stream<Integer> numbers = Stream.of(10, 20, 30);
```

Using Stream.iterate():

```java
Stream<Integer> numbers = Stream.iterate(
        1,
        number -> number + 1
);

numbers.limit(5).forEach(System.out::println);
```

Using Stream.generate():

```java
Stream<Double> randomNumbers =
        Stream.generate(Math::random);

randomNumbers.limit(5).forEach(System.out::println);
```

From a range:

```java
IntStream.range(1, 5)
        .forEach(System.out::println);
```

Output:

```text
1
2
3
4
```

`range()` excludes the ending value, whereas `rangeClosed()` includes it.

```java
IntStream.rangeClosed(1, 5)
        .forEach(System.out::println);
```

---

## 7. Intermediate vs Terminal Operations

Stream operations are divided into two major categories.

### 7.1 Intermediate Operations

Intermediate operations transform a Stream and return another Stream.

They are lazy, meaning they are generally not executed until a terminal operation is called.

Common intermediate operations:

| Operation | Purpose |
|---|---|
| `filter()` | Selects elements based on a condition |
| `map()` | Transforms each element |
| `flatMap()` | Transforms and flattens nested elements |
| `distinct()` | Removes duplicate elements |
| `sorted()` | Sorts elements |
| `limit()` | Restricts the number of elements |
| `skip()` | Skips the first N elements |
| `peek()` | Performs an action while elements pass through |
| `takeWhile()` | Takes elements while a condition remains true |
| `dropWhile()` | Drops elements while a condition remains true |

Example:

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6);

Stream<Integer> stream = numbers.stream()
        .filter(number -> number % 2 == 0)
        .map(number -> number * 10);
```

Nothing is processed until a terminal operation is executed.

### 7.2 Terminal Operations

Terminal operations trigger Stream processing and produce a result or side effect.

Common terminal operations:

| Operation | Purpose |
|---|---|
| `forEach()` | Performs an action for each element |
| `collect()` | Accumulates elements into a result |
| `toList()` | Collects elements into a List |
| `reduce()` | Combines elements into one result |
| `count()` | Counts elements |
| `min()` | Finds the minimum element |
| `max()` | Finds the maximum element |
| `findFirst()` | Finds the first element |
| `findAny()` | Finds any element |
| `anyMatch()` | Checks whether at least one element matches |
| `allMatch()` | Checks whether all elements match |
| `noneMatch()` | Checks whether no elements match |

Example:

```java
List<Integer> result = List.of(1, 2, 3, 4, 5, 6)
        .stream()
        .filter(number -> number % 2 == 0)
        .map(number -> number * 10)
        .toList();

System.out.println(result);
```

Output:

```text
[20, 40, 60]
```

### Stream Laziness Example

```java
List<Integer> numbers = List.of(1, 2, 3, 4);

Stream<Integer> stream = numbers.stream()
        .filter(number -> {
            System.out.println("Filtering: " + number);
            return number > 2;
        });

System.out.println("Stream created");

stream.forEach(System.out::println);
```

The message `Stream created` is printed before the filtering messages because the intermediate operation is lazy.

### Important Interview Point

A Stream can have multiple intermediate operations but only one terminal operation.

After a terminal operation, the Stream is consumed and cannot be reused.

```java
Stream<Integer> stream = List.of(1, 2, 3).stream();

stream.count();

// IllegalStateException: stream has already been operated upon or closed
stream.forEach(System.out::println);
```

---

## 8. map() vs flatMap()

Both `map()` and `flatMap()` are intermediate Stream operations used for transformation.

The main difference is:

- `map()` transforms each element into one result.
- `flatMap()` transforms each element into a Stream or other supported container of results and flattens the nested structure into one Stream.

### 8.1 map()

Example:

```java
List<String> names = List.of("John", "Alice", "Bob");

List<Integer> lengths = names.stream()
        .map(String::length)
        .toList();

System.out.println(lengths);
```

Output:

```text
[4, 5, 3]
```

Each String is transformed into one Integer.

### 8.2 flatMap()

Consider a nested List:

```java
List<List<Integer>> numbers = List.of(
        List.of(1, 2),
        List.of(3, 4),
        List.of(5, 6)
);
```

Using map():

```java
List<Stream<Integer>> result = numbers.stream()
        .map(List::stream)
        .toList();
```

The result contains multiple Stream objects.

Using flatMap():

```java
List<Integer> result = numbers.stream()
        .flatMap(List::stream)
        .toList();

System.out.println(result);
```

Output:

```text
[1, 2, 3, 4, 5, 6]
```

### Practical Example: Extracting Employee Skills

```java
class Employee {
    private String name;
    private List<String> skills;

    public Employee(String name, List<String> skills) {
        this.name = name;
        this.skills = skills;
    }

    public List<String> getSkills() {
        return skills;
    }
}
```

Usage:

```java
List<Employee> employees = List.of(
        new Employee("John", List.of("Java", "Spring")),
        new Employee("Alice", List.of("React", "JavaScript")),
        new Employee("Bob", List.of("Kafka", "Docker"))
);

List<String> allSkills = employees.stream()
        .flatMap(employee -> employee.getSkills().stream())
        .distinct()
        .toList();

System.out.println(allSkills);
```

Output:

```text
[Java, Spring, React, JavaScript, Kafka, Docker]
```

### Comparison

| map() | flatMap() |
|---|---|
| One input produces one mapped result | One input can produce multiple results |
| Does not flatten nested results | Flattens nested Streams |
| Often used for simple transformation | Often used for nested collections |
| `Stream<R>` | Flattens `Stream<Stream<R>>` into `Stream<R>` |

**Interview Tip:** Use `map()` for one-to-one transformation and `flatMap()` when you need to transform and flatten nested data.

---

## 9. filter(), reduce() and collect()

### 9.1 filter()

The `filter()` operation selects elements that satisfy a given condition.

It accepts a Predicate and returns a new Stream.

Example:

```java
List<Integer> numbers = List.of(10, 15, 20, 25, 30);

List<Integer> result = numbers.stream()
        .filter(number -> number > 20)
        .toList();

System.out.println(result);
```

Output:

```text
[25, 30]
```

Multiple conditions:

```java
List<Integer> result = numbers.stream()
        .filter(number -> number > 10)
        .filter(number -> number % 2 == 0)
        .toList();
```

### 9.2 reduce()

The `reduce()` operation combines Stream elements into a single result.

It is useful for operations such as sum, multiplication, maximum, and custom aggregation.

Common forms:

```java
Optional<T> reduce(BinaryOperator<T> accumulator);

T reduce(T identity, BinaryOperator<T> accumulator);
```

Example: Sum of numbers.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

int sum = numbers.stream()
        .reduce(0, Integer::sum);

System.out.println(sum);
```

Output:

```text
15
```

The identity value is `0`, and the accumulator adds two values.

Example: Maximum value.

```java
Optional<Integer> max = numbers.stream()
        .reduce(Integer::max);

System.out.println(max.orElse(0));
```

Example: Multiplication.

```java
int product = numbers.stream()
        .reduce(1, (a, b) -> a * b);

System.out.println(product);
```

Output:

```text
120
```

### 9.3 collect()

The `collect()` operation performs mutable reduction and accumulates elements into a result container, such as a List, Set, Map, or custom result.

Example:

```java
List<String> names = List.of("John", "Alice", "Bob");

List<String> result = names.stream()
        .filter(name -> name.length() > 3)
        .collect(Collectors.toList());
```

Collect into a Set:

```java
Set<Integer> uniqueNumbers = numbers.stream()
        .collect(Collectors.toSet());
```

Join Strings:

```java
String result = names.stream()
        .collect(Collectors.joining(", "));

System.out.println(result);
```

Output:

```text
John, Alice, Bob
```

### reduce() vs collect()

| reduce() | collect() |
|---|---|
| Performs reduction into one value | Performs mutable accumulation |
| Commonly used for sum, product, min, max | Commonly used for List, Set, Map, and grouped results |
| Uses a BinaryOperator or related accumulator | Uses a Collector |
| Best suited for immutable reduction | Supports mutable result containers |

**Important:** Avoid using `reduce()` to build mutable collections. Use `collect()` because it is designed for mutable reduction and handles parallel combination correctly when the Collector supports it.

---

## 10. groupingBy() and partitioningBy()

Both methods are provided by the `Collectors` utility class.

They are used to group Stream elements based on conditions or classification functions.

### 10.1 groupingBy()

`groupingBy()` groups elements based on a classifier function and returns a Map.

Example: Group employees by department.

```java
class Employee {
    private String name;
    private String department;

    public Employee(String name, String department) {
        this.name = name;
        this.department = department;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }
}
```

Usage:

```java
List<Employee> employees = List.of(
        new Employee("John", "IT"),
        new Employee("Alice", "HR"),
        new Employee("Bob", "IT"),
        new Employee("David", "Finance")
);

Map<String, List<Employee>> employeesByDepartment =
        employees.stream()
                .collect(Collectors.groupingBy(Employee::getDepartment));
```

Result conceptually:

```text
IT      -> [John, Bob]
HR      -> [Alice]
Finance -> [David]
```

### Grouping and Counting

Count employees in each department:

```java
Map<String, Long> countByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.counting()
        ));
```

Result:

```text
IT      -> 2
HR      -> 1
Finance -> 1
```

### Grouping and Summing

Suppose Employee has a salary field and a `getSalary()` method.

```java
Map<String, Double> salaryByDepartment = employees.stream()
        .collect(Collectors.groupingBy(
                Employee::getDepartment,
                Collectors.summingDouble(Employee::getSalary)
        ));
```

### 10.2 partitioningBy()

`partitioningBy()` divides elements into exactly two groups based on a Predicate:

- `true`
- `false`

Example:

```java
List<Integer> numbers = List.of(10, 15, 20, 25, 30);

Map<Boolean, List<Integer>> result = numbers.stream()
        .collect(Collectors.partitioningBy(
                number -> number % 2 == 0
        ));
```

Result:

```text
true  -> [10, 20, 30]
false -> [15, 25]
```

### Comparison

| groupingBy() | partitioningBy() |
|---|---|
| Groups by a classifier function | Divides elements using a Predicate |
| Can produce multiple groups | Produces exactly two groups |
| Returns a Map keyed by classifier result | Returns a Map with Boolean keys |
| Useful for department, category, status, etc. | Useful for active/inactive, pass/fail, even/odd |

### Real-World Example

Grouping transactions by status:

```java
Map<String, List<Transaction>> transactionsByStatus =
        transactions.stream()
                .collect(Collectors.groupingBy(Transaction::getStatus));
```

Partitioning high-value and low-value transactions:

```java
Map<Boolean, List<Transaction>> transactions =
        transactionList.stream()
                .collect(Collectors.partitioningBy(
                        transaction -> transaction.getAmount() > 10000
                ));
```

---

## 11. Optional

`Optional<T>` was introduced in Java 8 to represent a value that may or may not be present.

It helps reduce accidental NullPointerExceptions and makes the possibility of missing values explicit in an API.

Instead of returning `null`, a method can return an Optional.

### Creating Optional Objects

```java
// Optional with a non-null value
Optional<String> name = Optional.of("Java");

// Optional that may contain null
Optional<String> name2 = Optional.ofNullable(null);

// Empty Optional
Optional<String> name3 = Optional.empty();
```

Important distinction:

- `Optional.of(value)` throws NullPointerException if the value is null.
- `Optional.ofNullable(value)` returns an empty Optional if the value is null.
- `Optional.empty()` creates an empty Optional.

### Checking Whether a Value Exists

```java
Optional<String> name = Optional.of("Java");

if (name.isPresent()) {
    System.out.println(name.get());
}
```

Modern Java also provides:

```java
name.ifPresent(System.out::println);
```

### orElse()

Returns the supplied default value if the Optional is empty.

```java
String result = Optional.<String>empty()
        .orElse("Default");
```

### orElseGet()

Uses a Supplier to generate a default value only when the Optional is empty.

```java
String result = Optional.<String>empty()
        .orElseGet(() -> "Generated Default");
```

### orElse() vs orElseGet()

| orElse() | orElseGet() |
|---|---|
| Receives a value | Receives a Supplier |
| Default expression is evaluated before the method call | Supplier is invoked only when needed |
| Can perform unnecessary work | Useful for expensive fallback operations |

Example:

```java
String value = Optional.of("Java")
        .orElse(getDefaultValue());
```

Here, `getDefaultValue()` is evaluated even though the Optional contains `"Java"`.

Using `orElseGet()`:

```java
String value = Optional.of("Java")
        .orElseGet(() -> getDefaultValue());
```

The fallback method is not invoked when the value is present.

### orElseThrow()

Throws an exception if the Optional is empty.

```java
String value = Optional.<String>empty()
        .orElseThrow(() -> new RuntimeException("Value not found"));
```

### map()

Transforms the value if present.

```java
Optional<String> name = Optional.of("java");

Optional<String> result = name.map(String::toUpperCase);

System.out.println(result.orElse("Unknown"));
```

### flatMap()

Used when the mapping function already returns an Optional.

```java
Optional<String> name = Optional.of("Java");

Optional<String> result = name.flatMap(
        value -> Optional.of(value.toUpperCase())
);
```

### filter()

Retains the value only if it satisfies a condition.

```java
Optional<Integer> age = Optional.of(25);

Optional<Integer> result = age.filter(value -> value >= 18);
```

### Practical Example: Repository Lookup

```java
public Optional<User> findUserById(Long id) {
    return userRepository.findById(id);
}
```

Service layer:

```java
public User getUser(Long id) {
    return userRepository.findById(id)
            .orElseThrow(() ->
                    new UserNotFoundException("User not found: " + id)
            );
}
```

### Optional Best Practices

1. Prefer Optional as a return type when a method may legitimately return no result.
2. Avoid calling `get()` without checking whether a value exists.
3. Avoid using Optional as a replacement for every nullable field.
4. Avoid using Optional for entity fields in JPA models.
5. Do not use Optional as a method parameter in ordinary application APIs unless there is a clear reason.
6. Use `orElseGet()` when fallback creation is expensive.
7. Avoid wrapping an already Optional result in another Optional.
8. Use `map()` and `flatMap()` to compose optional operations.

**Interview Tip:** Optional does not eliminate NullPointerExceptions. It provides a structured way to represent and handle the absence of a value.

---

## 12. Parallel Streams

A parallel Stream divides data processing into multiple tasks that can execute concurrently using multiple threads.

Java commonly uses the ForkJoinPool common pool for parallel Stream operations.

### Sequential Stream

```java
List<Integer> numbers = IntStream.rangeClosed(1, 1000)
        .boxed()
        .toList();

long count = numbers.stream()
        .filter(number -> number % 2 == 0)
        .count();
```

### Parallel Stream

```java
long count = numbers.parallelStream()
        .filter(number -> number % 2 == 0)
        .count();
```

Another way:

```java
numbers.stream()
        .parallel()
        .forEach(System.out::println);
```

### How Parallel Streams Work

1. The source data is divided into smaller partitions.
2. Tasks are submitted to the ForkJoinPool.
3. Different worker threads process different partitions.
4. Partial results are combined.
5. The final result is returned.

This process uses the Fork/Join framework and its work-stealing mechanism.

### forEach() vs forEachOrdered()

In a parallel Stream, `forEach()` does not guarantee encounter order.

```java
numbers.parallelStream()
        .forEach(System.out::println);
```

The output order may differ from the original list.

If encounter order must be preserved:

```java
numbers.parallelStream()
        .forEachOrdered(System.out::println);
```

Preserving order may reduce the performance benefits of parallel processing.

### When to Use Parallel Streams

Parallel Streams can be beneficial when:

- The data set is sufficiently large.
- Processing is CPU-intensive.
- Operations are independent.
- The source can be efficiently split.
- The application has enough available CPU resources.

### When to Avoid Parallel Streams

Avoid or carefully evaluate them when:

- The data set is small.
- Operations are mostly I/O-bound.
- Operations modify shared mutable state.
- Processing depends on encounter order.
- The application has strict thread-pool or resource requirements.
- The application already uses significant concurrency.

### Thread Safety Problem

Incorrect example:

```java
List<Integer> result = new ArrayList<>();

numbers.parallelStream()
        .forEach(result::add);
```

This is unsafe because multiple threads may modify the same ArrayList concurrently.

Safer approach:

```java
List<Integer> result = numbers.parallelStream()
        .filter(number -> number % 2 == 0)
        .toList();
```

The Stream framework handles the result collection through its reduction mechanism.

### Parallel Streams and Common Pool

By default, parallel Streams generally use the ForkJoinPool common pool.

The common pool may also be used by other application tasks, so heavy parallel Stream workloads can interfere with unrelated work.

For Spring Boot applications, do not assume that parallel Streams automatically provide an isolated thread pool or suitable concurrency limits for production workloads.

For controlled concurrency, consider explicitly managed executors or other concurrency mechanisms when appropriate.

---

## 13. Stream Performance and Pitfalls

The Stream API improves readability, but it does not guarantee better performance than traditional loops.

Performance depends on the data source, operation complexity, data size, memory allocation, and execution model.

### 13.1 Unnecessary Stream Creation

For simple operations on small collections, a traditional loop may be easier to understand and can sometimes be faster.

```java
int sum = 0;

for (int number : numbers) {
    sum += number;
}
```

Stream alternative:

```java
int sum = numbers.stream()
        .mapToInt(Integer::intValue)
        .sum();
```

Choose based on readability and measured performance.

### 13.2 Avoid Reusing Streams

A Stream cannot be reused after a terminal operation.

Incorrect:

```java
Stream<Integer> stream = numbers.stream();

long count = stream.count();

stream.forEach(System.out::println);
```

Correct:

```java
long count = numbers.stream().count();

numbers.stream().forEach(System.out::println);
```

### 13.3 Avoid Side Effects

Avoid modifying shared variables or external mutable state inside Stream operations.

Problematic example:

```java
List<Integer> result = new ArrayList<>();

numbers.stream()
        .filter(number -> {
            result.add(number);
            return number > 10;
        })
        .toList();
```

The filtering operation has an unnecessary side effect.

Better:

```java
List<Integer> result = numbers.stream()
        .filter(number -> number > 10)
        .toList();
```

### 13.4 Avoid Unnecessary Boxing and Unboxing

Using `Stream<Integer>` can involve boxing and unboxing.

For numeric calculations, primitive Streams can be more efficient.

```java
int sum = IntStream.rangeClosed(1, 1000)
        .sum();
```

Primitive Stream types include:

- `IntStream`
- `LongStream`
- `DoubleStream`

### 13.5 Avoid Expensive Operations Inside map()

If a mapping operation performs expensive database or network calls for every element, the Stream may cause excessive latency and resource usage.

Problematic pattern:

```java
List<UserDetails> details = userIds.stream()
        .map(userService::fetchUserFromRemoteService)
        .toList();
```

This is still sequential unless the Stream is made parallel. However, blindly switching to parallel processing is not necessarily safe.

For bulk data, prefer batch APIs or dedicated concurrency with explicit limits and timeouts.

### 13.6 Avoid Stateful Operations When Possible

Operations such as `sorted()` and `distinct()` may require additional memory or processing.

For large datasets, consider whether these operations are necessary and whether filtering can happen earlier.

### 13.7 Understand Short-Circuiting

Some Stream operations can stop processing early.

Examples:

- `findFirst()`
- `findAny()`
- `anyMatch()`
- `allMatch()`
- `noneMatch()`
- `limit()`

Example:

```java
boolean exists = numbers.stream()
        .anyMatch(number -> number > 100);
```

The Stream can stop as soon as it finds a matching element.

### 13.8 Do Not Depend on peek() for Business Logic

`peek()` is primarily intended for observing elements as they pass through a Stream pipeline, often during debugging.

```java
numbers.stream()
        .peek(System.out::println)
        .filter(number -> number > 10)
        .toList();
```

Do not use `peek()` for essential business operations because execution is lazy and some elements or stages may not be processed in the way expected.

### 13.9 Parallel Stream Overhead

Parallel processing introduces overhead for:

- Splitting data.
- Scheduling tasks.
- Synchronization.
- Combining partial results.

For small collections, this overhead can make parallel Streams slower than sequential Streams.

### 13.10 Benchmark Correctly

Do not use a single `System.currentTimeMillis()` comparison as definitive proof of performance.

For reliable JVM microbenchmarks, use JMH (Java Microbenchmark Harness), which helps account for JIT compilation, warm-up, and other JVM effects.

### Stream Performance Best Practices

- Filter data early when possible.
- Prefer primitive Streams for numeric calculations.
- Avoid unnecessary object creation.
- Avoid shared mutable state.
- Avoid unnecessary sorting and duplicate removal.
- Use short-circuit operations where appropriate.
- Do not use parallel Streams without measuring performance.
- Benchmark realistic workloads.
- Prefer readable code over premature optimization.

---

## 14. Custom Collectors

A Collector defines how Stream elements are accumulated into a final result.

Java provides built-in collectors through the `Collectors` utility class.

Sometimes, an application needs a custom aggregation that is not directly supported by built-in collectors.

In such cases, developers can implement the `Collector<T, A, R>` interface.

### Collector Interface

The Collector interface defines five important components:

| Component | Purpose |
|---|---|
| `supplier()` | Creates a new result container |
| `accumulator()` | Adds an element to the container |
| `combiner()` | Combines two partial result containers |
| `finisher()` | Converts the intermediate container into the final result |
| `characteristics()` | Describes collector behavior and optimization properties |

### Example: Custom Collector to Join Names

```java
List<String> names = List.of("John", "Alice", "Bob");

Collector<String, StringJoiner, String> customCollector =
        Collector.of(
                () -> new StringJoiner(", "),
                StringJoiner::add,
                StringJoiner::merge,
                StringJoiner::toString
        );

String result = names.stream()
        .collect(customCollector);

System.out.println(result);
```

Output:

```text
John, Alice, Bob
```

### Understanding the Components

```java
Collector.of(
    supplier,
    accumulator,
    combiner,
    finisher
);
```

1. **Supplier:** Creates an empty StringJoiner.
2. **Accumulator:** Adds each String to the StringJoiner.
3. **Combiner:** Merges two StringJoiner objects, which is important for parallel reduction.
4. **Finisher:** Converts the StringJoiner into a String.

### Example: Custom Collector for Employee Salary Statistics

Suppose we want to calculate the total salary and employee count in one aggregation.

```java
class SalaryStatistics {
    private double totalSalary;
    private long employeeCount;

    public void add(Employee employee) {
        totalSalary += employee.getSalary();
        employeeCount++;
    }

    public SalaryStatistics combine(SalaryStatistics other) {
        totalSalary += other.totalSalary;
        employeeCount += other.employeeCount;
        return this;
    }

    public double getAverageSalary() {
        return employeeCount == 0
                ? 0
                : totalSalary / employeeCount;
    }

    public double getTotalSalary() {
        return totalSalary;
    }

    public long getEmployeeCount() {
        return employeeCount;
    }
}
```

Collector:

```java
Collector<Employee, SalaryStatistics, SalaryStatistics> salaryCollector =
        Collector.of(
                SalaryStatistics::new,
                SalaryStatistics::add,
                SalaryStatistics::combine
        );
```

Usage:

```java
SalaryStatistics statistics = employees.stream()
        .collect(salaryCollector);

System.out.println(statistics.getTotalSalary());
System.out.println(statistics.getAverageSalary());
```

The collector can also support parallel processing because it provides a combiner that merges partial results.

### Collector Characteristics

The Collector interface defines three important characteristics:

| Characteristic | Meaning |
|---|---|
| `CONCURRENT` | The accumulator can be called concurrently on the same result container under the collector's concurrency rules |
| `UNORDERED` | The result does not depend on encounter order |
| `IDENTITY_FINISH` | The intermediate accumulation type can be used directly as the final result |

Do not declare `CONCURRENT` or `UNORDERED` unless the collector's behavior genuinely satisfies those requirements.

### Custom Collector vs Collectors Utility

| Custom Collector | Built-in Collectors |
|---|---|
| Used for domain-specific aggregation | Used for common aggregation |
| Requires implementation or configuration | Available through `Collectors` |
| More flexibility | Less implementation effort |
| Requires careful parallel-safety design | Standard implementations handle their documented behavior |

---

## 15. Java Version Improvements Related to Functional Programming

Java 8 introduced the foundation of functional programming. Later Java releases added useful improvements.

| Java Version | Relevant Improvements |
|---|---|
| Java 8 | Lambda expressions, functional interfaces, Stream API, Optional, method references |
| Java 9 | `takeWhile()`, `dropWhile()`, `ofNullable()`, and `iterate()` improvements |
| Java 10 | `var` for local variable type inference |
| Java 16 | `Stream.toList()` |
| Java 17 | Continued support for modern Stream and functional programming features |
| Java 21 | Sequenced collections and other language/runtime improvements; no replacement for the core Stream model |

### Java 9: takeWhile() and dropWhile()

```java
List<Integer> numbers = List.of(2, 4, 6, 7, 8, 10);

List<Integer> result = numbers.stream()
        .takeWhile(number -> number % 2 == 0)
        .toList();

System.out.println(result);
```

Output:

```text
[2, 4, 6]
```

`takeWhile()` takes elements while the condition remains true.

```java
List<Integer> result = numbers.stream()
        .dropWhile(number -> number % 2 == 0)
        .toList();

System.out.println(result);
```

Output:

```text
[7, 8, 10]
```

`dropWhile()` skips elements while the condition remains true, then returns the remaining elements.

### Java 16: Stream.toList()

Before Java 16:

```java
List<String> result = names.stream()
        .collect(Collectors.toList());
```

Java 16 and later:

```java
List<String> result = names.stream()
        .toList();
```

Important difference:

- `Stream.toList()` returns an unmodifiable List.
- `Collectors.toList()` does not guarantee a specific implementation or mutability contract.

If a mutable ArrayList is required:

```java
List<String> result = names.stream()
        .collect(Collectors.toCollection(ArrayList::new));
```

---

## 16. Practical Spring Boot Example

Consider an Employee Management application.

Requirements:

1. Fetch employees.
2. Filter active employees.
3. Select employees whose salary is above a threshold.
4. Convert employee names to uppercase.
5. Group employees by department.
6. Calculate employee counts by department.

### Employee Entity

```java
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String department;

    private double salary;

    private boolean active;

    // Getters and setters
}
```

### Repository

```java
@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    List<Employee> findByActiveTrue();

}
```

### Service

```java
@Service
@RequiredArgsConstructor
public class EmployeeService {

    private final EmployeeRepository employeeRepository;

    public List<String> getHighSalaryEmployeeNames() {

        return employeeRepository.findByActiveTrue()
                .stream()
                .filter(employee -> employee.getSalary() > 50000)
                .map(Employee::getName)
                .map(String::toUpperCase)
                .sorted()
                .toList();
    }

    public Map<String, List<Employee>> getEmployeesByDepartment() {

        return employeeRepository.findAll()
                .stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment
                ));
    }

    public Map<String, Long> getDepartmentWiseEmployeeCount() {

        return employeeRepository.findAll()
                .stream()
                .collect(Collectors.groupingBy(
                        Employee::getDepartment,
                        Collectors.counting()
                ));
    }

    public Optional<Employee> findEmployeeById(Long id) {

        return employeeRepository.findById(id);
    }
}
```

### Important Production Consideration

Using the Stream API after `findAll()` means the application first loads all matching database records into memory and then processes them in Java.

For large datasets, this can cause memory and performance problems.

Consider:

- Filtering and grouping in SQL using repository queries.
- Pagination using `Pageable`.
- Database projections when only selected fields are needed.
- Batch processing for large datasets.

**Interview Point:** Streams process data in the JVM. They do not automatically convert Java operations into SQL queries.

---

## 17. Frequently Asked Interview Questions

### Q1. What is functional programming in Java?

Functional programming is a programming paradigm that emphasizes functions, declarative operations, and reducing unnecessary mutable state. Java supports it through lambda expressions, functional interfaces, method references, and the Stream API.

### Q2. What is a functional interface?

An interface containing exactly one abstract method is called a functional interface. It can be implemented using a lambda expression or method reference.

### Q3. Can a functional interface contain default and static methods?

Yes. A functional interface can contain multiple default and static methods, but it must have exactly one abstract method.

### Q4. What is the difference between Predicate and Function?

Predicate accepts an input and returns a boolean. Function accepts an input and returns a transformed result.

### Q5. What is the difference between Consumer and Supplier?

Consumer accepts an input and performs an operation without returning a value. Supplier accepts no input and returns a value.

### Q6. What is a method reference?

A method reference is a concise alternative to a lambda expression when the lambda simply invokes an existing method or constructor. It uses the `::` operator.

### Q7. What is the Stream API?

The Stream API provides a declarative way to process sequences of data using operations such as filter, map, sorted, reduce, and collect.

### Q8. Does a Stream store data?

No. A Stream does not store data. It processes elements from a source such as a collection, array, or generated sequence.

### Q9. What is lazy evaluation in Streams?

Intermediate operations are generally not executed immediately. Processing starts when a terminal operation is invoked.

### Q10. What is the difference between intermediate and terminal operations?

Intermediate operations return another Stream and are lazy. Terminal operations trigger processing and produce a result or side effect.

### Q11. What is the difference between map() and flatMap()?

`map()` transforms each element into one result. `flatMap()` transforms elements into nested Streams or supported containers and flattens them into one Stream.

### Q12. What is the difference between reduce() and collect()?

`reduce()` combines elements into a single result. `collect()` performs mutable reduction and is commonly used to accumulate elements into collections or custom result containers.

### Q13. What is the difference between groupingBy() and partitioningBy()?

`groupingBy()` can create multiple groups based on a classifier. `partitioningBy()` creates exactly two groups based on a boolean condition.

### Q14. What is Optional in Java?

Optional is a container that represents a value that may or may not be present. It helps make the absence of a result explicit and supports safe value handling.

### Q15. What is the difference between orElse() and orElseGet()?

`orElse()` evaluates its fallback argument before the method call. `orElseGet()` invokes a Supplier only when the Optional is empty.

### Q16. Can a Stream be reused?

No. A Stream is consumed after a terminal operation. A new Stream must be created for another pipeline.

### Q17. What is a parallel Stream?

A parallel Stream divides processing into multiple tasks that can execute concurrently, commonly using the ForkJoinPool common pool.

### Q18. Are parallel Streams always faster?

No. They introduce task-splitting, scheduling, and combination overhead. They are more likely to help with sufficiently large workloads containing independent, CPU-intensive operations.

### Q19. Is Stream API thread-safe?

The Stream framework supports parallel processing, but operations that access shared mutable state are not automatically thread-safe. Stateless operations and properly designed collectors are preferred.

### Q20. What is the difference between forEach() and forEachOrdered()?

`forEach()` does not guarantee encounter order in parallel processing. `forEachOrdered()` preserves encounter order when one exists, potentially reducing parallel performance.

### Q21. What is the purpose of peek()?

`peek()` allows an action to be performed as elements pass through a Stream pipeline. It is mainly useful for debugging and should not be used for essential business logic.

### Q22. What is a custom Collector?

A custom Collector defines how elements are accumulated into a result. It uses a supplier, accumulator, combiner, finisher, and characteristics.

### Q23. Can we modify a local variable inside a lambda?

A lambda can capture a local variable only if it is final or effectively final. It cannot reassign that captured local variable.

### Q24. What is the difference between Stream.toList() and Collectors.toList()?

`Stream.toList()` returns an unmodifiable List. `Collectors.toList()` does not guarantee a specific implementation or mutability contract.

### Q25. Can we perform database operations inside a Stream?

Technically yes, but performing one database call per element can cause N+1 query problems, excessive latency, and connection pressure. Prefer bulk queries, joins, projections, or batch processing.

---

## 18. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Lambda | Concise implementation of a functional interface |
| Functional Interface | Exactly one abstract method |
| Predicate | Input → Boolean |
| Function | Input → Output |
| Consumer | Input → No return value |
| Supplier | No input → Output |
| Method Reference | Short form of certain lambda expressions using `::` |
| Stream | Processes data from a source |
| Intermediate Operation | Returns another Stream; generally lazy |
| Terminal Operation | Triggers processing |
| map() | One-to-one transformation |
| flatMap() | Transformation and flattening |
| filter() | Selects matching elements |
| reduce() | Combines elements into one result |
| collect() | Accumulates elements into a result container |
| groupingBy() | Groups elements into multiple categories |
| partitioningBy() | Splits elements into true/false groups |
| Optional | Represents a potentially absent value |
| Parallel Stream | Processes partitions concurrently |
| Custom Collector | Defines custom accumulation behavior |

## 19. Key Points to Remember for SDE-2 Interviews

1. Understand how lambda expressions work with functional interfaces.
2. Be able to explain Predicate, Function, Consumer, and Supplier with practical examples.
3. Know all four types of method references.
4. Understand Stream laziness and why terminal operations trigger execution.
5. Clearly explain the difference between `map()` and `flatMap()`.
6. Understand when to use `reduce()` versus `collect()`.
7. Practice grouping data using `groupingBy()` and `partitioningBy()`.
8. Understand Optional methods, especially `orElse()` versus `orElseGet()`.
9. Explain why parallel Streams are not always faster.
10. Avoid shared mutable state inside Stream pipelines.
11. Understand custom Collector components and parallel combination.
12. Know the difference between Java 8 Stream features and later improvements such as `Stream.toList()` in Java 16.

**Most important practical exercise:** Given a list of employees, filter active employees, find the highest salary, group them by department, calculate department-wise salary totals, and extract unique skills using `filter()`, `map()`, `flatMap()`, `max()`, `groupingBy()`, and `distinct()`.

# 2.6 JVM Internals

## 1. Introduction to JVM

JVM stands for **Java Virtual Machine**. It is an abstract machine that provides the runtime environment required to execute Java bytecode.

Java source code is compiled into bytecode by the Java compiler (`javac`). The JVM loads, verifies, and executes this bytecode.

The JVM provides platform independence because the same compiled bytecode can run on different operating systems, provided a compatible JVM implementation is available.

### Java Execution Flow

```text
Java Source Code (.java)
          |
          v
     Java Compiler
        (javac)
          |
          v
    Bytecode (.class)
          |
          v
     Class Loader
          |
          v
     Bytecode Verifier
          |
          v
    Runtime Data Areas
          |
          v
   Execution Engine
     /          \
Interpreter    JIT Compiler
     \          /
          |
          v
     Machine Code
          |
          v
       CPU Execution
```

### JVM Responsibilities

1. Loads Java class files.
2. Verifies bytecode for correctness and safety.
3. Allocates and manages memory.
4. Executes bytecode.
5. Compiles frequently executed code into native machine code using JIT.
6. Performs garbage collection.
7. Provides support for multithreading.
8. Handles exceptions and runtime errors.
9. Interacts with native code through JNI (Java Native Interface).

### JVM vs JRE vs JDK

| Component | Meaning | Purpose |
|---|---|---|
| JVM | Java Virtual Machine | Executes Java bytecode |
| JRE | Java Runtime Environment | Provides JVM and runtime libraries required to run Java applications |
| JDK | Java Development Kit | Provides development tools, compiler, runtime components, and other utilities |

**Interview Point:** Java is platform-independent at the bytecode level, but each operating system requires a compatible JVM implementation.

---

## 2. JVM Architecture

JVM architecture consists of three major areas:

1. Class Loader Subsystem.
2. Runtime Data Areas.
3. Execution Engine.

It also interacts with native libraries through JNI.

### JVM Architecture Diagram

```text
              JVM ARCHITECTURE
                     |
       +-------------+-------------+
       |                           |
       v                           v
+------------------+      +----------------------+
| Class Loader     |      | Runtime Data Areas   |
| Subsystem        |      |                      |
|                  |      |  Heap                |
| Loading          |      |  Java Stacks         |
| Linking          |      |  Method Area         |
| Initialization  |      |  PC Registers        |
+------------------+      |  Native Method Stack |
       |                  +----------------------+
       |                           |
       +-------------+-------------+
                     |
                     v
             +---------------+
             | Execution     |
             | Engine        |
             |               |
             | Interpreter   |
             | JIT Compiler  |
             | Garbage       |
             | Collector     |
             +---------------+
                     |
                     v
              Native Machine
                  Code
                     |
          +----------+----------+
          |                     |
          v                     v
       JNI Layer          Native Libraries
```

### 2.1 Class Loader Subsystem

Responsible for loading class files into JVM memory.

It performs:

- Loading.
- Linking.
- Initialization.

### 2.2 Runtime Data Areas

These are memory areas used by the JVM while executing a Java application.

Examples:

- Heap.
- Java Stack.
- Method Area.
- Program Counter Register.
- Native Method Stack.

### 2.3 Execution Engine

Responsible for executing bytecode.

It contains:

- Interpreter.
- Just-In-Time (JIT) Compiler.
- Garbage Collector.

### 2.4 JNI and Native Libraries

JNI allows Java applications to interact with native applications and libraries written in languages such as C and C++.

Example:

```java
public class NativeExample {

    public native void executeNativeCode();

    static {
        System.loadLibrary("nativeLibrary");
    }
}
```

The native method implementation must be provided by a compatible native library.

---

## 3. Class Loading Mechanism

Class loading is the process of bringing a compiled `.class` file into the JVM so that it can be used during program execution.

The Class Loader Subsystem performs three major phases:

1. Loading.
2. Linking.
3. Initialization.

### Class Loading Lifecycle

```text
        Class File (.class)
                |
                v
             Loading
                |
                v
             Linking
                |
        +-------+-------+
        |       |       |
        v       v       v
     Verify  Prepare  Resolve
        |       |       |
        +-------+-------+
                |
                v
          Initialization
                |
                v
          Class Ready
          for Execution
```

### 3.1 Loading

During loading:

1. JVM locates the class bytecode.
2. Reads the class definition.
3. Creates the corresponding runtime representation.
4. Creates a `Class` object representing the loaded class.
5. Stores class-related metadata in the JVM's method area.

Example:

```java
public class Employee {

    private int id;

    public void display() {
        System.out.println("Employee");
    }
}
```

When the JVM loads `Employee.class`, it creates the runtime representation of the class.

The class loader may load classes from:

- Classpath directories.
- JAR files.
- Module paths.
- Custom class-loading sources.

### 3.2 Linking

Linking prepares the loaded class for execution.

It consists of three phases:

**A. Verification**

Checks whether the bytecode follows JVM rules.

Examples:

- Valid bytecode instructions.
- Correct operand types.
- Valid access to fields and methods.
- Proper stack usage.
- Valid control flow.

Verification helps prevent malformed or unsafe bytecode from being executed.

**B. Preparation**

Allocates memory for static fields and assigns their default values.

Example:

```java
public class Employee {

    static int count = 100;

    static final int MAX_LIMIT = 500;

}
```

During preparation:

- `count` receives its default value `0`.
- `MAX_LIMIT` is treated specially because it is a compile-time constant.

The explicit assignment of `100` to `count` happens during class initialization, not preparation.

**C. Resolution**

Converts symbolic references in the runtime constant pool into direct references.

For example, bytecode may contain a symbolic reference to a method or field. During resolution, the JVM determines the actual runtime target.

Resolution may happen eagerly or lazily, depending on the JVM implementation and circumstances.

### 3.3 Initialization

Initialization executes class initialization code, including:

- Static variable assignments that require execution.
- Static initialization blocks.

Example:

```java
public class Employee {

    static int count = 100;

    static {
        System.out.println("Employee class initialized");
        count = 200;
    }
}
```

When initialization occurs:

1. `count` is assigned `100`.
2. The static block executes.
3. `count` becomes `200`.

### Example: Complete Class Loading

```java
public class Test {

    static int value = 10;

    static {
        System.out.println("Static block executed");
    }

    public static void main(String[] args) {
        System.out.println("Main method executed");
    }
}
```

Output:

```text
Static block executed
Main method executed
```

The class initialization occurs before the JVM executes its `main()` method.

---

## 4. Bootstrap, Platform and Application Class Loaders

Java uses a hierarchy of class loaders to load classes.

The three major built-in class loaders are:

1. Bootstrap Class Loader.
2. Platform Class Loader.
3. Application Class Loader.

### Class Loader Hierarchy

```text
       Bootstrap Class Loader
                  |
                  v
        Platform Class Loader
                  |
                  v
       Application Class Loader
                  |
                  v
          Custom Class Loaders
```

This represents the normal parent delegation hierarchy.

### 4.1 Bootstrap Class Loader

The Bootstrap Class Loader is responsible for loading core Java runtime classes.

Examples include:

- `java.lang.String`
- `java.lang.Object`
- `java.util.List`
- Other core runtime classes.

Important points:

- It is generally implemented using native or JVM-level functionality.
- It is the parent of the Platform Class Loader.
- In common JVM implementations, its representation through `Class.getClassLoader()` is `null`.

Example:

```java
System.out.println(String.class.getClassLoader());
```

Output:

```text
null
```

This does not mean String has no class loader. It means the Bootstrap Class Loader is represented as `null` through this API.

### 4.2 Platform Class Loader

The Platform Class Loader loads platform-level classes that are not loaded by the Bootstrap Class Loader.

It replaced the older Extension Class Loader model in modern Java.

Example:

```java
System.out.println(
        Class.forName("java.sql.Driver").getClassLoader()
);
```

The exact result can depend on the class and JVM implementation, but platform classes are generally associated with the Platform Class Loader.

### 4.3 Application Class Loader

The Application Class Loader loads application classes from the classpath or application module path.

It is also called the System Class Loader.

Example:

```java
public class Test {
    public static void main(String[] args) {
        System.out.println(Test.class.getClassLoader());
    }
}
```

In a typical classpath-based application, this prints the Application Class Loader.

### Inspecting Class Loaders

```java
public class ClassLoaderExample {

    public static void main(String[] args) {

        System.out.println(
                "String: " + String.class.getClassLoader()
        );

        System.out.println(
                "List: " + java.util.List.class.getClassLoader()
        );

        System.out.println(
                "Application: " + ClassLoaderExample.class.getClassLoader()
        );
    }
}
```

### Parent Delegation Model

By default, Java class loaders use parent delegation.

When a class loader receives a request to load a class:

1. It checks whether the class is already loaded.
2. It delegates the request to its parent.
3. The parent attempts to load the class.
4. If the parent cannot load it, the child attempts to load it.

This helps avoid duplicate loading of core Java classes and improves security.

### Custom Class Loader

Developers can create custom class loaders by extending `ClassLoader`.

```java
public class CustomClassLoader extends ClassLoader {

    @Override
    protected Class<?> findClass(String name)
            throws ClassNotFoundException {

        // Locate and read class bytecode.
        // Define the class using defineClass().

        throw new ClassNotFoundException(name);
    }
}
```

A real implementation would read the class bytecode and call `defineClass()`.

Custom class loaders are useful in:

- Application servers.
- Plugin architectures.
- Frameworks.
- Dynamic class loading.
- Isolated application environments.

**Interview Point:** Two classes with the same fully qualified name but loaded by different class loaders are treated as different runtime types.

---

## 5. Runtime Data Areas

Runtime Data Areas are the memory structures used by the JVM during application execution.

They are divided into:

**Shared across threads:**

- Heap.
- Method Area.

**Created separately for each thread:**

- Java Stack.
- Program Counter Register.
- Native Method Stack.

### Runtime Data Area Diagram

```text
                  JVM MEMORY
                      |
          +-----------+-----------+
          |                       |
          v                       v
    SHARED MEMORY           PER-THREAD MEMORY
          |                       |
    +-----+------+          +-----+------+
    |            |          |     |      |
    v            v          v     v      v
   Heap      Method Area   Stack  PC   Native
                              |         Stack
                              |
                        Stack Frames
                        - Local Variables
                        - Operand Stack
                        - Frame Data
```

### Memory Area Comparison

| Memory Area | Shared or Per Thread | Stores |
|---|---|---|
| Heap | Shared | Objects and arrays |
| Method Area | Shared | Class-level metadata and runtime constant pool |
| Java Stack | Per thread | Method frames and local variables |
| PC Register | Per thread | Current JVM instruction position |
| Native Method Stack | Per thread | Native method execution support |

**Important:** The JVM Specification defines logical runtime areas. Their exact physical implementation can differ between JVM implementations.

---

## 6. Heap Memory

Heap memory is the runtime memory area from which objects and arrays are allocated.

It is shared among all JVM threads.

### Example

```java
public class Employee {

    private String name;

    public Employee(String name) {
        this.name = name;
    }

    public static void main(String[] args) {

        Employee employee = new Employee("John");

    }
}
```

Conceptual memory representation:

```text
          Java Stack
        +-------------+
        | employee    |
        | reference   |
        +-------------+
                |
                |
                v
             Heap
        +-------------+
        | Employee    |
        | name        |
        | "John" ref  |
        +-------------+
```

The local reference variable `employee` belongs to the method's stack frame, while the Employee object is allocated in the heap.

### Heap Generations

In many HotSpot JVM configurations, heap memory is organized into generational regions.

Traditional generational model:

```text
                 HEAP
                   |
          +--------+--------+
          |                 |
          v                 v
      Young Generation   Old Generation
          |
     +----+----+
     |         |
     v         v
  Eden      Survivor
            S0 and S1
```

**Young Generation**

Stores newly allocated objects that have not yet survived enough garbage collection cycles.

It traditionally includes:

- Eden Space.
- Survivor Space 0.
- Survivor Space 1.

**Old Generation**

Stores objects that survive long enough to be promoted or allocated into the old generation according to the collector's policy.

### Object Lifecycle

1. Objects are generally allocated in the heap.
2. New objects are commonly allocated in young-generation areas in generational collectors.
3. Garbage collection identifies objects that are no longer reachable.
4. Surviving objects may be moved or promoted.
5. Memory occupied by unreachable objects becomes available for reuse.

### Heap Configuration

Common JVM options:

```bash
-Xms512m
-Xmx2g
```

- `-Xms`: Initial or minimum configured heap size.
- `-Xmx`: Maximum configured heap size.

Example:

```bash
java -Xms512m -Xmx2g -jar application.jar
```

### Common Heap Problems

**OutOfMemoryError: Java heap space**

Occurs when the JVM cannot allocate an object because sufficient heap space is unavailable.

Common causes:

- Memory leaks.
- Excessive object creation.
- Loading too much data into memory.
- Large collections.
- Incorrect caching.
- Insufficient heap configuration.

Useful diagnostic options:

```bash
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof
```

Useful tools:

- `jcmd`
- `jmap`
- Java Mission Control (JMC)
- Java Flight Recorder (JFR)
- Eclipse Memory Analyzer (MAT)

---

## 7. Stack Memory

Each JVM thread has its own Java Stack.

The Java Stack stores method execution frames.

Whenever a method is invoked, a new stack frame is created. When the method completes, its frame is removed.

### Stack Frame Structure

A stack frame typically contains:

1. Local Variable Array.
2. Operand Stack.
3. Frame Data, including information used for dynamic linking and method return.

```text
             JAVA STACK
          +---------------+
          | Method C      |
          +---------------+
          | Method B      |
          +---------------+
          | Method A      |
          +---------------+
                 |
                 v
           Stack Frames
```

### Example

```java
public class StackExample {

    public static void main(String[] args) {

        int a = 10;
        int b = 20;

        int result = add(a, b);

        System.out.println(result);
    }

    static int add(int x, int y) {

        int sum = x + y;

        return sum;
    }
}
```

Conceptual execution:

```text
main() frame
    |
    | a = 10
    | b = 20
    |
    v
add() frame
    |
    | x = 10
    | y = 20
    | sum = 30
    |
    v
Return 30
    |
    v
add() frame removed
    |
    v
main() continues
```

### Important Points

- Each thread has its own Java Stack.
- Local primitive variables are stored in the local variable array of their stack frame.
- Local reference variables are also stored in the frame, while their referenced objects are generally allocated in the heap.
- Method calls create frames.
- Method returns remove frames.
- Stack memory is automatically managed as methods enter and exit.

### StackOverflowError

A StackOverflowError occurs when a thread's stack exceeds its permitted capacity.

Common causes:

- Infinite recursion.
- Excessively deep recursive calls.
- Very large stack frames.

Example:

```java
public class StackOverflowExample {

    static void recursiveMethod() {
        recursiveMethod();
    }

    public static void main(String[] args) {
        recursiveMethod();
    }
}
```

This eventually results in:

```text
java.lang.StackOverflowError
```

### Stack Size Configuration

```bash
-Xss1m
```

This configures the JVM thread stack size, subject to JVM and platform constraints.

**Interview Point:** Every thread has its own Java Stack, but all application threads generally share the same heap.

---

## 8. Metaspace

Metaspace is the HotSpot JVM memory area introduced in Java 8 to store class metadata.

It replaced PermGen (Permanent Generation), which existed in older HotSpot JVM versions.

### What Is Stored in Metaspace?

Metaspace stores class-related metadata, such as:

- Class structure information.
- Method metadata.
- Field metadata.
- Runtime constant pool information.
- Metadata required by the JVM for loaded classes.

Static field values and ordinary Java objects are not generally stored in Metaspace merely because they are associated with a class.

### PermGen vs Metaspace

| PermGen | Metaspace |
|---|---|
| Used in older HotSpot JVMs | Introduced in Java 8 HotSpot |
| Part of the JVM-managed heap layout | Uses native memory |
| Had a fixed or configured maximum | Can grow based on available native memory and configured limits |
| Could cause PermGen space errors | Can cause Metaspace-related OutOfMemoryError |

### Metaspace Configuration

Maximum Metaspace size:

```bash
-XX:MaxMetaspaceSize=256m
```

Initial Metaspace size:

```bash
-XX:MetaspaceSize=128m
```

These settings control Metaspace behavior in HotSpot.

### Metaspace OutOfMemoryError

Example:

```text
java.lang.OutOfMemoryError: Metaspace
```

Common causes:

- Excessive class loading.
- Class-loader memory leaks.
- Dynamically generated classes.
- Repeated creation of class loaders that remain reachable.
- Framework or application redeployment problems.

### Class Loader and Metaspace Relationship

Class metadata is associated with the class loader that defines the class.

When a class loader becomes unreachable and its classes are no longer needed, the JVM may unload those classes during garbage collection.

If class loaders remain reachable, their associated class metadata may continue occupying Metaspace.

**Interview Point:** Metaspace is native memory, not ordinary Java heap memory. It can still exhaust the process's available memory.

---

## 9. Program Counter (PC) Register

Each JVM thread has its own Program Counter Register.

It stores the address or position of the current JVM instruction being executed.

For a normal Java method, it tracks the current bytecode instruction.

For a native method, the PC register's value is undefined in the JVM Specification.

### Example

```java
public static void main(String[] args) {

    int a = 10;

    int b = 20;

    int result = a + b;

    System.out.println(result);
}
```

Conceptually, the PC register tracks the instruction position as the JVM executes each operation.

### Why Does Each Thread Need Its Own PC Register?

Consider multiple threads executing different methods.

```text
Thread 1                  Thread 2
   |                         |
   v                         v
 PC Register              PC Register
   |                         |
   v                         v
Instruction A             Instruction X
   |                         |
   v                         v
Instruction B             Instruction Y
```

Each thread must independently track its execution position.

This is important during thread scheduling and context switching.

**Interview Point:** The PC register is private to each thread and is very small compared with the heap.

---

## 10. Native Method Stack

The Native Method Stack supports execution of native methods.

Native methods are methods implemented outside Java, commonly in languages such as C and C++.

Java interacts with these methods using JNI or JVM-specific native interfaces.

### Example

```java
public class NativeExample {

    public native void printMessage();

    public static void main(String[] args) {

        NativeExample example = new NativeExample();

        example.printMessage();
    }
}
```

The method `printMessage()` is declared in Java but its implementation must be provided by a native library.

### Native Method Stack vs Java Stack

| Java Stack | Native Method Stack |
|---|---|
| Supports Java method execution | Supports native method execution |
| Contains Java stack frames | Contains native execution support |
| Used for bytecode-based method calls | Used when interacting with native code |
| Each thread has its own stack | Native execution support is associated with threads |

**Note:** JVM implementations may combine or implement these logical stack areas differently.

---

## 11. JIT Compiler

JIT stands for Just-In-Time Compiler.

It is a component of the JVM execution engine that compiles frequently executed bytecode into native machine code at runtime.

The goal is to improve application execution performance.

### Why Is JIT Needed?

Interpreting bytecode instruction by instruction is flexible but can introduce execution overhead.

Frequently executed methods can benefit from compilation into native machine code.

JIT compilation allows the JVM to optimize hot code paths using runtime profiling information.

### JIT Compilation Flow

```text
       Java Bytecode
             |
             v
         Interpreter
             |
             v
      Runtime Profiling
             |
             v
       Hot Methods
             |
             v
        JIT Compiler
             |
             v
       Native Machine
            Code
             |
             v
       Faster Execution
```

### HotSpot JIT Compiler

HotSpot is a widely used JVM implementation.

Its compilation system traditionally includes:

**C1 Compiler (Client Compiler)**

- Focuses on faster compilation.
- Performs relatively lightweight optimizations.
- Useful for applications where startup performance matters.

**C2 Compiler (Server Compiler)**

- Performs more aggressive optimizations.
- Uses profiling information.
- Focuses on improving performance of frequently executed code.

Modern HotSpot JVMs can use tiered compilation, combining different compilation levels.

### Common JIT Optimizations

1. Method inlining.
2. Dead code elimination.
3. Loop optimizations.
4. Constant folding.
5. Common subexpression elimination.
6. Escape analysis.
7. Lock elimination.
8. Lock coarsening.

Example of method inlining:

```java
public int square(int number) {
    return number * number;
}

public int calculate(int value) {
    return square(value) + 10;
}
```

The JIT compiler may inline `square()` into `calculate()` so that a separate method call is not required.

Inlining is an optimization decision made by the JVM, not a guaranteed transformation.

---

## 12. Interpreter vs JIT Compiler

The JVM can execute bytecode using an interpreter and can compile frequently executed code using JIT.

### Interpreter

The interpreter executes bytecode instructions directly.

It does not need to compile the entire method into native code before execution.

Advantages:

- Fast startup.
- No compilation delay.
- Useful for code that executes only a few times.

Disadvantages:

- Repeated interpretation introduces overhead.
- Frequently executed code may run slower than optimized native code.

### JIT Compiler

The JIT compiler converts selected bytecode into native machine code during runtime.

Advantages:

- Optimizes frequently executed code.
- Can use runtime profiling information.
- Improves long-running application performance.

Disadvantages:

- Compilation consumes CPU and memory.
- Compilation introduces startup or warm-up overhead.
- Optimized code may require deoptimization if runtime assumptions become invalid.

### Comparison

| Interpreter | JIT Compiler |
|---|---|
| Executes bytecode directly | Compiles bytecode into native machine code |
| Generally lower startup overhead | Has compilation overhead |
| Useful for code executed infrequently | Useful for frequently executed code |
| Does not produce optimized native code for each interpreted instruction | Can perform advanced runtime optimizations |
| May have higher repeated execution overhead | Can improve long-running performance |

### Practical Example

Consider a Spring Boot application.

During startup:

- Many classes are loaded.
- Some methods execute only once.
- The interpreter can execute bytecode without waiting for extensive compilation.

During sustained traffic:

- Frequently executed service methods become hot.
- Runtime profiling collects information.
- JIT may compile these methods.
- Optimized native code can improve throughput and reduce execution time.

**Interview Point:** JIT compilation is one of the major reasons Java applications can achieve high performance after JVM warm-up.

---

## 13. Escape Analysis

Escape analysis is a JIT optimization technique used to determine whether an object is accessible outside a particular method or thread.

It helps the JVM identify opportunities for optimizations such as:

- Scalar replacement.
- Lock elimination.
- Lock coarsening.

### What Does Escape Mean?

An object escapes when a reference to it becomes accessible outside the scope or execution context being analyzed.

Example:

```java
public Employee createEmployee() {

    Employee employee = new Employee();

    employee.setName("John");

    return employee;
}
```

The Employee object escapes the method because its reference is returned to the caller.

### Non-Escaping Object

```java
public int calculate() {

    Employee employee = new Employee();

    employee.setSalary(50000);

    return employee.getSalary();
}
```

If the JVM determines that the Employee object does not escape and its identity is not needed, it may optimize away the object allocation through scalar replacement.

### Scalar Replacement

Scalar replacement means replacing an object with its individual fields or values rather than allocating the object as a normal heap object.

Conceptually:

Original code:

```java
Employee employee = new Employee();
employee.setSalary(50000);

return employee.getSalary();
```

Possible optimized representation:

```java
int salary = 50000;

return salary;
```

This is a conceptual illustration, not a guarantee that the JVM will perform exactly this transformation.

### Escape Categories

Common conceptual categories:

**No Escape**

The object does not escape the method or analyzed scope.

**Arguably Escape**

The object is passed to another method, but the JVM may be able to prove that the reference does not escape globally.

**Global Escape**

The object becomes accessible outside the analyzed scope, such as by being returned or stored in a globally accessible field.

These categories are useful for understanding the concept, but actual optimization decisions depend on JVM analysis.

### Escape Analysis and Synchronization

Example:

```java
public void process() {

    Object lock = new Object();

    synchronized (lock) {
        // Critical section
    }
}
```

If the JVM proves that the lock object is not shared with another thread, it may eliminate the synchronization operation.

This optimization is called lock elimination.

### Important Interview Point

Escape analysis does not simply mean that Java objects are automatically allocated on the stack.

It enables optimizations such as scalar replacement, which may eliminate the need for an actual object allocation.

---

## 14. Object Allocation

In Java, objects and arrays are generally allocated in heap memory.

The JVM manages allocation and object lifetime through its memory management and garbage collection mechanisms.

### Object Creation Example

```java
Employee employee = new Employee("John");
```

Conceptually, the following happens:

1. JVM ensures that the Employee class is initialized when required.
2. Memory is allocated for the object.
3. Object fields receive default values.
4. The constructor executes.
5. The resulting reference is assigned to `employee`.

### TLAB (Thread-Local Allocation Buffer)

HotSpot JVM commonly uses Thread-Local Allocation Buffers (TLABs) to make object allocation more efficient.

Each thread can allocate small objects from its own allocation buffer without requiring every allocation to synchronize on a shared heap allocation mechanism.

### TLAB Allocation Flow

```text
              JVM Heap
                 |
          +------+------+
          |             |
          v             v
        TLAB 1        TLAB 2
          |             |
          v             v
       Thread 1      Thread 2
          |             |
          v             v
      Allocate       Allocate
       Objects        Objects
```

When a TLAB becomes full, the thread can request another buffer or use an alternative allocation path.

### Object Header

In HotSpot JVMs, an object generally contains a header with runtime information such as:

- Mark word.
- Class metadata reference.
- Additional information depending on object layout and JVM configuration.

The object header supports JVM operations such as locking, garbage collection, and type identification.

Exact object layout depends on the JVM implementation and configuration.

### Object Allocation and Garbage Collection

```text
        Object Creation
               |
               v
         Heap Allocation
               |
               v
       Object Is Referenced
               |
               v
        Application Uses It
               |
               v
      References Disappear
               |
               v
       Object Becomes Eligible
         for Garbage Collection
               |
               v
        Memory Reclaimed
```

An object becomes eligible for garbage collection when it is no longer reachable from GC roots.

Examples of GC roots include:

- References from active thread stacks.
- Static references.
- JNI references.
- Other JVM-managed root references.

**Important:** Becoming eligible for garbage collection does not mean the object is collected immediately.

---

## 15. Stack vs Heap Allocation Considerations

The stack and heap serve different purposes in JVM memory management.

### Stack

The stack stores method execution frames and local variables.

Characteristics:

- Each thread has its own stack.
- Memory is managed as method calls enter and exit.
- Access is generally efficient.
- Stack size is limited per thread.
- Deep recursion can cause StackOverflowError.

### Heap

The heap stores objects and arrays.

Characteristics:

- Shared among JVM threads.
- Supports objects with lifetimes beyond individual method calls.
- Managed by garbage collection.
- Requires object allocation and reclamation.
- Can produce heap-related OutOfMemoryError.

### Comparison

| Feature | Stack | Heap |
|---|---|---|
| Ownership | Per thread | Shared across threads |
| Stores | Stack frames, local variables, references | Objects and arrays |
| Lifetime | Associated with method execution | Based on object reachability and GC |
| Memory management | Frames are pushed and popped | Managed by JVM and GC |
| Access | Generally efficient | Depends on allocation and access patterns |
| Size | Configured per thread | Configured at JVM level |
| Common error | StackOverflowError | OutOfMemoryError: Java heap space |
| Thread safety | Stack is thread-specific | Shared objects may require synchronization |

### Important Clarification: Are Local Objects Stored on the Stack?

Consider:

```java
public void process() {

    Employee employee = new Employee("John");

}
```

Conceptually:

- The local reference variable `employee` is stored in the method's stack frame.
- The Employee object is generally allocated in the heap.

```text
            STACK
       +-------------+
       | employee    |
       | reference   |
       +-------------+
              |
              |
              v
             HEAP
       +-------------+
       | Employee    |
       | name        |
       +-------------+
```

However, JIT optimizations such as scalar replacement may eliminate an actual heap allocation when the object does not escape and its identity is not required.

### Can Java Objects Be Allocated on the Stack?

The normal Java programming model allocates objects in the heap.

However, the JIT compiler may eliminate object allocations through optimizations such as scalar replacement.

Therefore, it is inaccurate to say that Java automatically allocates local objects on the stack.

**Interview Answer:** Local variables belong to method stack frames, but objects are generally heap-allocated. JIT optimizations can eliminate some object allocations when escape analysis proves they are unnecessary.

---

## 16. JVM Memory Monitoring and Troubleshooting

For backend and Spring Boot applications, understanding JVM memory is important when diagnosing performance problems and production incidents.

### 16.1 Common JVM Memory Errors

| Error | Meaning | Possible Cause |
|---|---|---|
| `OutOfMemoryError: Java heap space` | Heap allocation failed | Memory leak or excessive object creation |
| `OutOfMemoryError: Metaspace` | Metaspace allocation failed | Excessive class loading or class-loader leak |
| `StackOverflowError` | Thread stack limit exceeded | Infinite or deep recursion |
| `OutOfMemoryError: unable to create native thread` | Native thread creation failed | Too many threads or OS resource limits |
| `OutOfMemoryError: Direct buffer memory` | Direct buffer allocation failed | Excessive direct memory usage |

### 16.2 Useful JVM Commands

Check Java version:

```bash
java -version
```

List Java processes:

```bash
jps -l
```

Get JVM process information:

```bash
jcmd <pid> VM.info
```

Get heap information:

```bash
jcmd <pid> GC.heap_info
```

Create a heap dump:

```bash
jcmd <pid> GC.heap_dump /tmp/heapdump.hprof
```

Generate a thread dump:

```bash
jcmd <pid> Thread.print
```

### 16.3 Useful JVM Options

| JVM Option | Purpose |
|---|---|
| `-Xms512m` | Sets initial or minimum configured heap size |
| `-Xmx2g` | Sets maximum heap size |
| `-Xss1m` | Sets thread stack size |
| `-XX:MetaspaceSize=128m` | Sets initial Metaspace threshold |
| `-XX:MaxMetaspaceSize=256m` | Sets maximum Metaspace size |
| `-XX:+HeapDumpOnOutOfMemoryError` | Generates a heap dump on heap-related OutOfMemoryError |
| `-XX:+UseG1GC` | Enables G1 garbage collector in supported JVM configurations |
| `-XX:+PrintGCDetails` | Legacy GC logging option; use unified logging on modern Java |

Modern Java unified GC logging:

```bash
-Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags
```

### 16.4 Useful Monitoring Tools

**Java Flight Recorder (JFR)**

Used to record JVM events, including:

- CPU usage.
- Garbage collection.
- Thread activity.
- Allocation events.
- Lock contention.

**Java Mission Control (JMC)**

Used to analyze JFR recordings and inspect JVM performance.

**VisualVM**

Can monitor:

- Heap usage.
- CPU usage.
- Threads.
- Class loading.
- Garbage collection.

**Eclipse MAT**

Used to analyze heap dumps and investigate:

- Memory leaks.
- Retained heap.
- Large object graphs.
- Dominator trees.
- References preventing garbage collection.

---

## 17. Practical Spring Boot JVM Example

Consider a Spring Boot application running on a production server.

```bash
java \
  -Xms512m \
  -Xmx2g \
  -Xss1m \
  -XX:MaxMetaspaceSize=512m \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/logs/heapdump.hprof \
  -Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags \
  -jar application.jar
```

### What Happens During Application Startup?

1. JVM starts and initializes runtime components.
2. Application classes are loaded by the class loaders.
3. Class metadata is stored in Metaspace.
4. Static initialization blocks execute when classes are initialized.
5. Spring Boot creates the application context.
6. Spring creates and manages beans.
7. Objects are allocated in heap memory.
8. Application threads execute methods using their own stacks.
9. Frequently executed methods may become JIT compilation candidates.

### Example Production Problems

**Problem: High Heap Usage**

Possible investigation:

- Capture a heap dump.
- Analyze retained heap in Eclipse MAT.
- Identify large collections and retained objects.
- Check caching and object lifecycle.
- Review database result loading and batch processing.

**Problem: High CPU Usage**

Possible investigation:

- Capture JFR recording.
- Inspect hot methods.
- Check thread activity.
- Look for inefficient loops or excessive serialization.
- Investigate GC overhead.

**Problem: Metaspace Growth**

Possible investigation:

- Monitor loaded class count.
- Inspect class-loader behavior.
- Check dynamic class generation.
- Review application redeployment or plugin lifecycle.

**Problem: StackOverflowError**

Possible investigation:

- Inspect the stack trace.
- Identify recursive calls.
- Check circular method invocation.
- Review recursion depth and stack-size requirements.

---

## 18. Frequently Asked Interview Questions

### Q1. What is JVM?

JVM is an abstract machine that loads, verifies, and executes Java bytecode. It provides memory management, garbage collection, class loading, and runtime execution.

### Q2. Explain JVM architecture.

JVM architecture mainly consists of the Class Loader Subsystem, Runtime Data Areas, and Execution Engine. JNI provides interaction with native libraries.

### Q3. What are the phases of class loading?

Class loading consists of Loading, Linking, and Initialization. Linking contains Verification, Preparation, and Resolution.

### Q4. What is the difference between class loading and class initialization?

Class loading brings the class definition into the JVM. Initialization executes static variable assignments and static initialization blocks.

### Q5. What is the parent delegation model?

It is the default class-loading model in which a class loader delegates a class-loading request to its parent before attempting to load the class itself.

### Q6. What are the three main built-in class loaders?

Bootstrap Class Loader, Platform Class Loader, and Application Class Loader.

### Q7. What is the difference between Bootstrap and Application Class Loaders?

Bootstrap loads core runtime classes, while Application Class Loader loads application classes from the classpath or application module path.

### Q8. What is the difference between heap and stack memory?

Heap is shared among threads and stores objects and arrays. Each thread has its own stack, which stores method frames and local variables.

### Q9. Where are Java objects stored?

Objects and arrays are generally allocated in heap memory. However, JIT optimizations may eliminate some allocations through scalar replacement.

### Q10. Where are local variables stored?

Local variables are stored in the local variable array of the method's stack frame. A local reference variable can point to an object in the heap.

### Q11. What is Metaspace?

Metaspace is native memory used by HotSpot JVM to store class metadata. It replaced PermGen in Java 8.

### Q12. What is the difference between PermGen and Metaspace?

PermGen was part of the older HotSpot memory layout. Metaspace uses native memory and was introduced in Java 8.

### Q13. What is a PC Register?

The Program Counter Register is a per-thread runtime area that tracks the current JVM instruction for normal Java method execution.

### Q14. What is a Native Method Stack?

It provides execution support for native methods implemented outside Java, commonly using C or C++.

### Q15. What is JIT?

JIT is a runtime compiler that converts frequently executed bytecode into native machine code to improve performance.

### Q16. What is the difference between interpreter and JIT?

The interpreter executes bytecode directly, while JIT compiles selected bytecode into native machine code. The interpreter has lower compilation overhead, while JIT can improve sustained execution performance.

### Q17. What is escape analysis?

Escape analysis is a JIT optimization technique that determines whether an object reference escapes a particular scope. It can enable scalar replacement and synchronization optimizations.

### Q18. Does escape analysis mean objects are allocated on the stack?

No. Escape analysis does not guarantee stack allocation. It can allow the JVM to eliminate an object allocation entirely through optimizations such as scalar replacement.

### Q19. What is TLAB?

Thread-Local Allocation Buffer is a per-thread allocation buffer used by HotSpot JVM to make object allocation more efficient.

### Q20. What is StackOverflowError?

It occurs when a thread exceeds its stack capacity, commonly because of infinite or excessively deep recursion.

### Q21. What causes OutOfMemoryError: Java heap space?

It occurs when the JVM cannot allocate an object because sufficient heap memory is unavailable. Common causes include memory leaks, excessive object creation, and large collections.

### Q22. Can two classes with the same name be different classes?

Yes. If they are loaded by different class loaders, they are considered different runtime types.

### Q23. Is Metaspace part of heap memory?

No. In HotSpot JVM, Metaspace uses native memory outside the ordinary Java heap.

### Q24. What happens when a method is called?

A new stack frame is created for the method. It contains local variables, an operand stack, and frame-related information. The frame is removed when the method completes.

### Q25. What happens when an object becomes unreachable?

It becomes eligible for garbage collection. The JVM may reclaim its memory during a future garbage collection cycle, but collection is not immediate or guaranteed at a specific time.

### Q26. Why does Java use both interpreter and JIT?

The interpreter enables execution without waiting for compilation. JIT optimizes frequently executed code. Together, they balance startup performance and sustained runtime performance.

### Q27. What is the role of the garbage collector?

The garbage collector identifies objects that are no longer reachable from GC roots and reclaims their memory when appropriate.

### Q28. Why can Metaspace increase continuously in a Spring Boot application?

Possible reasons include excessive dynamic class loading, generated proxy classes, or class-loader leaks that prevent class unloading.

---

## 19. Quick Revision Cheat Sheet

| JVM Concept | Key Point |
|---|---|
| JVM | Executes Java bytecode |
| Class Loader | Loads class definitions |
| Linking | Verification, Preparation, Resolution |
| Initialization | Executes static initialization |
| Bootstrap Class Loader | Loads core Java runtime classes |
| Platform Class Loader | Loads platform-level classes |
| Application Class Loader | Loads application classes |
| Heap | Shared memory for objects and arrays |
| Stack | Per-thread method execution frames |
| Metaspace | Native memory for class metadata |
| PC Register | Tracks current JVM instruction |
| Native Method Stack | Supports native method execution |
| Interpreter | Executes bytecode directly |
| JIT | Compiles hot bytecode into native code |
| Escape Analysis | Enables object and synchronization optimizations |
| TLAB | Thread-local object allocation buffer |
| StackOverflowError | Thread stack capacity exceeded |
| Heap OutOfMemoryError | Heap allocation failed |
| Metaspace OutOfMemoryError | Metaspace allocation failed |

## 20. Key Points to Remember for SDE-2 Interviews

1. Understand the complete JVM architecture and Java execution lifecycle.
2. Explain Loading, Linking, and Initialization with examples.
3. Know the responsibilities of Bootstrap, Platform, and Application Class Loaders.
4. Understand parent delegation and custom class loaders.
5. Clearly distinguish shared and per-thread runtime memory areas.
6. Explain heap, stack, and Metaspace with practical examples.
7. Understand why local references and referenced objects usually occupy different memory areas.
8. Explain interpreter, JIT, and tiered compilation.
9. Understand escape analysis, scalar replacement, and lock elimination.
10. Know how TLAB improves object allocation performance.
11. Understand common JVM memory errors and their root causes.
12. Practice using heap dumps, thread dumps, JFR, and GC logs to troubleshoot production issues.

**Most important practical exercise:** Explain what happens internally when a Spring Boot application starts, a request reaches a controller, a service creates objects, repository methods execute, and the response is returned. Trace class loading, stack frames, heap allocation, JIT execution, and garbage collection throughout the request lifecycle.

# 2.7 Garbage Collection

## 1. Introduction to Garbage Collection

Garbage Collection (GC) is the automatic memory management mechanism provided by the JVM to reclaim heap memory occupied by objects that are no longer reachable by an application.

Java developers generally do not need to manually allocate and deallocate object memory. The JVM manages object memory and determines when unused objects can be reclaimed.

### Why Is Garbage Collection Required?

Consider the following code:

```java
public class GarbageCollectionExample {

    public static void main(String[] args) {

        Employee employee = new Employee();

        employee = null;

    }
}
```

Initially, the `employee` reference points to an Employee object.

After assigning `null`, the object may become unreachable if no other references point to it.

The object becomes eligible for garbage collection.

### Garbage Collection Process

```text
       Object Creation
              |
              v
       Heap Allocation
              |
              v
       Object Referenced
              |
              v
      Application Uses Object
              |
              v
      References Disappear
              |
              v
      Object Becomes Unreachable
              |
              v
      Garbage Collector Identifies
          Unreachable Object
              |
              v
       Memory Reclaimed
```

### Responsibilities of Garbage Collection

1. Identifies objects that are no longer reachable.
2. Reclaims memory occupied by unreachable objects.
3. Helps prevent manual memory deallocation errors.
4. Manages heap memory availability.
5. Supports application stability and memory efficiency.

**Important:** Garbage collection does not guarantee that every unused object will be collected immediately.

---

## 2. Garbage Collection Fundamentals

Java uses automatic memory management based on object reachability.

Objects are generally allocated in heap memory. The garbage collector determines whether an object can still be accessed by the application.

### Object Eligibility

An object becomes eligible for garbage collection when it is no longer reachable from any GC root through references considered live by the garbage collector.

Example:

```java
public class Employee {

    public static void main(String[] args) {

        Employee employee1 = new Employee();

        Employee employee2 = employee1;

        employee1 = null;

        // Object is still reachable through employee2.

        employee2 = null;

        // Object may now become eligible for GC.
    }
}
```

Initially:

```text
employee1 --------+
                  |
                  v
              Employee Object
                  ^
                  |
employee2 --------+
```

After `employee1 = null`:

```text
employee2 --------> Employee Object
```

The object remains reachable.

After `employee2 = null`:

```text
No live reference to Employee Object
```

The object may now be collected.

### Important GC Characteristics

- GC primarily manages heap memory.
- GC does not automatically reclaim every type of native resource.
- Developers should explicitly close files, database connections, sockets, and similar resources.
- Garbage collection timing is controlled by the JVM.
- Calling `System.gc()` only requests garbage collection; it does not guarantee immediate collection.

Example:

```java
System.gc();
```

This is a request or suggestion to the JVM, not a command that guarantees a collection cycle.

---

## 3. Reachability Analysis

Reachability analysis is the process used by the JVM garbage collector to determine whether an object is still accessible.

Instead of simply counting references, modern Java garbage collectors generally determine object liveness by traversing references starting from a set of GC roots.

### How Reachability Analysis Works

1. JVM identifies GC roots.
2. It traverses references from those roots.
3. Objects reachable through valid reference chains are considered live.
4. Objects not reachable from GC roots can be considered garbage.
5. The collector reclaims memory according to its collection strategy.

### Example

```java
public class ReachabilityExample {

    public static void main(String[] args) {

        Employee employee1 = new Employee();
        Employee employee2 = new Employee();

        employee1.manager = employee2;

        employee1 = null;
        employee2 = null;
    }
}
```

Both objects may become unreachable after the local references are removed, assuming no other live references exist.

Even though the two objects reference each other, they can still be garbage collected.

### Circular References

Consider:

```java
class Employee {

    Employee manager;
}
```

```java
Employee employee1 = new Employee();
Employee employee2 = new Employee();

employee1.manager = employee2;
employee2.manager = employee1;

employee1 = null;
employee2 = null;
```

The objects reference each other, but neither is reachable from a GC root.

```text
       Employee 1
           |
           v
       Employee 2
           |
           v
       Employee 1

    No reference from GC Roots
```

Both objects can be collected.

**Interview Point:** Java garbage collection uses reachability analysis rather than simple reference counting. Therefore, circular references do not automatically prevent garbage collection.

---

## 4. GC Roots

GC roots are special references from which the garbage collector starts reachability analysis.

Objects reachable from GC roots are generally considered live.

### Common GC Roots

1. References in active Java thread stacks.
2. References in static fields of loaded classes.
3. References from JNI handles.
4. Active thread objects.
5. JVM internal references.
6. Other references maintained by the JVM that are defined as roots by the collector.

### Example: Local Variable as a GC Root

```java
public void process() {

    Employee employee = new Employee();

    // Employee is reachable through the local reference.
}
```

The local variable reference in the active stack frame can keep the Employee object alive.

### Example: Static Reference

```java
public class EmployeeCache {

    static Employee employee = new Employee();

}
```

The static field can keep the Employee object reachable while the owning class remains loaded and the field retains the reference.

### GC Root Diagram

```text
                GC ROOTS
                    |
       +------------+------------+
       |            |            |
       v            v            v
    Thread       Static        JNI
    Stack        Fields      References
       |            |            |
       v            v            v
    Object A     Object B     Object C
       |            |            |
       v            v            v
    Object D     Object E     Object F

       Unreachable objects may be reclaimed
```

**Interview Point:** An object does not need a direct reference from a GC root to remain alive. It can remain reachable through a chain of references.

---

## 5. Strong, Soft, Weak and Phantom References

Java provides different reference strengths through the `java.lang.ref` package.

These references influence how objects are treated during garbage collection.

The four major types are:

1. Strong Reference.
2. Soft Reference.
3. Weak Reference.
4. Phantom Reference.

### 5.1 Strong Reference

A strong reference is the normal reference type used in Java.

An object with a strong reference reachable from a GC root is not eligible for garbage collection.

Example:

```java
Employee employee = new Employee();
```

As long as the object remains strongly reachable, the garbage collector cannot reclaim it.

### 5.2 Soft Reference

A SoftReference allows an object to remain available while the JVM considers it useful and memory is sufficient.

The JVM may clear soft references when it determines that memory is needed.

Example:

```java
SoftReference<Employee> softReference =
        new SoftReference<>(new Employee());

Employee employee = softReference.get();
```

If the referent has not been cleared, `get()` returns the object.

Otherwise, it returns `null`.

Common historical use cases include memory-sensitive caches.

**Important:** Soft references are not a reliable cache eviction strategy. Their clearing behavior is JVM-dependent. Production caches generally benefit from explicit size limits, expiration policies, and eviction strategies.

### 5.3 Weak Reference

A WeakReference does not keep an object alive when no strong or other relevant live references remain.

The garbage collector can clear weak references when their referents become weakly reachable.

Example:

```java
Employee employee = new Employee();

WeakReference<Employee> weakReference =
        new WeakReference<>(employee);

employee = null;

System.gc();

Employee result = weakReference.get();
```

After the object is collected, `weakReference.get()` returns `null`.

However, `System.gc()` does not guarantee when collection will occur.

Common use cases:

- WeakHashMap.
- Metadata associated with objects.
- Certain object registries.
- Avoiding unwanted object retention.

### 5.4 Phantom Reference

A PhantomReference is used to track an object after it has become phantom reachable.

Its `get()` method always returns `null`.

It is generally used with a ReferenceQueue to receive notification that the object has reached the relevant stage of garbage collection.

Example:

```java
ReferenceQueue<Employee> queue = new ReferenceQueue<>();

Employee employee = new Employee();

PhantomReference<Employee> phantomReference =
        new PhantomReference<>(employee, queue);
```

The application can poll the ReferenceQueue to detect when the phantom reference has been enqueued.

Phantom references are useful for advanced resource lifecycle management and post-mortem cleanup coordination.

They do not replace explicit resource closing.

### Reference Strength Comparison

| Reference Type | Keeps Object Strongly Reachable? | Can Be Cleared by GC? | Common Use |
|---|---|---|---|
| Strong | Yes | Not while strongly reachable | Normal object references |
| Soft | No | Yes, when memory pressure requires | Memory-sensitive references |
| Weak | No | Yes, when no stronger reachability remains | WeakHashMap and object registries |
| Phantom | No | Enqueued after phantom reachability | Advanced cleanup coordination |

### Reference Strength Hierarchy

```text
Strong Reference
       |
       v
Soft Reference
       |
       v
Weak Reference
       |
       v
Phantom Reference
```

This is a conceptual ordering of reference strength, not a guaranteed collection schedule.

### Interview Question: WeakReference vs SoftReference

**WeakReference:** Can be cleared when the referent is no longer strongly reachable.

**SoftReference:** May remain available longer and can be cleared based on memory needs.

**PhantomReference:** Used to detect when an object has become phantom reachable; it does not allow access to the referent.

---

## 6. Minor, Major and Full GC Terminology

Garbage collection terminology describes different types or scopes of collection.

Traditional generational GC terminology includes Minor GC, Major GC, and Full GC.

However, terminology and exact behavior can vary by collector and JVM version.

### 6.1 Minor GC

A Minor GC traditionally refers to garbage collection of the Young Generation.

It generally processes:

- Eden Space.
- Survivor Spaces.

During collection:

1. Young-generation objects are examined.
2. Unreachable objects are reclaimed.
3. Surviving objects may be copied into survivor regions.
4. Objects that survive enough collections may be promoted to the Old Generation.

### 6.2 Major GC

Major GC traditionally refers to collection of the Old Generation.

The exact meaning is not consistent across all collectors and JVM implementations.

Some monitoring tools use the term to describe old-generation collection activity.

### 6.3 Full GC

A Full GC generally means a collection involving the entire heap and potentially additional JVM memory-management structures.

Depending on the collector and JVM implementation, it may involve:

- Young Generation.
- Old Generation.
- Class unloading.
- Metaspace-related processing.

Full GC can be expensive and may cause significant application pauses, depending on the collector and operation.

### Comparison

| Type | Traditional Scope | Purpose |
|---|---|---|
| Minor GC | Young Generation | Reclaim short-lived objects |
| Major GC | Old Generation | Reclaim old-generation objects |
| Full GC | Entire heap or broader JVM collection | Perform a broader collection and reclamation |

**Important Interview Point:** Do not assume Minor GC, Major GC, and Full GC have identical definitions across all collectors. Always interpret them using the collector and GC logs being discussed.

---

## 7. Young and Old Generations

Many Java garbage collectors use generational garbage collection.

The design is based on the observation that many objects become unreachable shortly after creation.

This is called the generational hypothesis.

### Generational Heap Structure

Traditional layout:

```text
                  JAVA HEAP
                      |
          +-----------+-----------+
          |                       |
          v                       v
    Young Generation         Old Generation
          |
     +----+----+
     |         |
     v         v
   Eden     Survivor Spaces
              S0 and S1
```

### 7.1 Young Generation

New objects are commonly allocated in the Young Generation in generational collectors.

It traditionally contains:

**Eden Space**

- Where most new objects are allocated.
- Usually the first location for new objects in a generational heap.

**Survivor Spaces**

- Store objects that survive young-generation collections.
- Traditionally called Survivor 0 and Survivor 1.
- Objects can move between survivor spaces during collection.

### 7.2 Old Generation

Stores objects that survive long enough to be promoted or that are allocated into the old generation according to the collector's policy.

Examples:

- Long-lived cache entries.
- Application configuration objects.
- Objects retained by long-running sessions.
- Long-lived application data structures.

### Object Promotion

```text
          New Object
               |
               v
             Eden
               |
               v
          Young GC
               |
         +-----+-----+
         |           |
         v           v
      Garbage      Survivor
                      |
                      v
                  Young GC
                      |
                      v
                 Survivor
                      |
                      v
               Promotion Decision
                      |
                      v
                 Old Generation
```

Promotion depends on collector policies and object characteristics, not simply a fixed number of collections.

### Why Generational GC Is Effective

- Many objects have short lifetimes.
- Young-generation collections can reclaim large numbers of temporary objects.
- Long-lived objects are handled differently from short-lived objects.
- The collector can optimize work based on object age and memory layout.

**Important:** Not every modern garbage collector uses the traditional Eden/Survivor/Old Generation layout in exactly the same way.

For example, G1 uses regions, while ZGC and Shenandoah have different heap management strategies.

---

## 8. Serial Garbage Collector

The Serial GC is a simple garbage collector that uses a single GC thread for collection work.

It is generally suitable for small applications, simple workloads, or environments with limited CPU resources.

### Characteristics

- Uses a single garbage collection thread.
- Performs stop-the-world collection pauses.
- Has relatively low coordination overhead.
- Suitable for small heaps and simple applications.

### Enable Serial GC

```bash
java -XX:+UseSerialGC -jar application.jar
```

### Advantages

- Simple implementation.
- Low memory and CPU overhead.
- Useful for small applications.
- Predictable behavior in suitable workloads.

### Disadvantages

- Collection pauses can become long as the heap grows.
- Does not use multiple GC threads for collection.
- Not generally suitable for large, highly concurrent server workloads.

### Use Cases

- Small command-line applications.
- Simple standalone applications.
- Memory-constrained environments.

---

## 9. Parallel Garbage Collector

Parallel GC uses multiple threads to perform garbage collection work.

It is designed to maximize application throughput.

It is also commonly known as the Throughput Collector.

### Characteristics

- Uses multiple GC threads.
- Supports generational collection.
- Performs stop-the-world collection phases.
- Focuses on throughput rather than minimizing every pause.

### Enable Parallel GC

```bash
java -XX:+UseParallelGC -jar application.jar
```

Configure GC thread count:

```bash
-XX:ParallelGCThreads=4
```

### Advantages

- Efficient use of multiple CPU cores.
- Good throughput for suitable workloads.
- Can handle larger heaps than Serial GC.
- Useful for batch processing.

### Disadvantages

- Can have longer stop-the-world pauses.
- Not ideal when low latency is the primary requirement.
- GC activity may consume substantial CPU resources.

### Use Cases

- Batch processing.
- Background processing.
- Applications prioritizing throughput.
- Workloads where occasional longer pauses are acceptable.

---

## 10. G1 Garbage Collector

G1 stands for Garbage-First Garbage Collector.

It is a server-oriented garbage collector designed to balance throughput and pause-time goals.

G1 became the default garbage collector in modern HotSpot server-class configurations starting with JDK 9.

### G1 Heap Structure

Unlike traditional collectors that divide the heap into fixed contiguous generations, G1 divides the heap into multiple equally sized regions.

These regions can serve different roles during execution.

```text
                 G1 HEAP
                    |
    +---------------+---------------+
    |               |               |
    v               v               v
  Region A        Region B        Region C
    |               |               |
    v               v               v
   Eden          Survivor           Old

    +---------------+---------------+
    |               |               |
    v               v               v
  Region D        Region E        Region F
    |               |               |
    v               v               v
   Old           Humongous         Free
```

This is a conceptual layout. Region roles can change over time.

### How G1 Works

1. Divides the heap into regions.
2. Allocates objects into appropriate regions.
3. Tracks object references between regions.
4. Identifies regions containing significant amounts of reclaimable memory.
5. Selects collection regions based on its collection strategy.
6. Copies live objects from selected regions.
7. Reclaims regions that become available.

### G1 Collection Phases

Important phases include:

**Young-Only Collection**

Collects young-generation regions.

**Concurrent Marking**

Identifies live objects in the old generation while application threads continue running, with some required stop-the-world phases.

**Mixed Collection**

Collects young-generation regions and selected old-generation regions.

### Humongous Objects

Objects larger than or equal to half a G1 region are generally treated as humongous objects.

They are allocated directly into humongous regions.

Large numbers of humongous objects can affect heap utilization and collection efficiency.

### Enable G1 GC

```bash
java -XX:+UseG1GC -jar application.jar
```

Set a pause-time goal:

```bash
-XX:MaxGCPauseMillis=200
```

This is a target or goal, not a strict guarantee.

### Advantages

- Balances throughput and latency.
- Works well with large heaps.
- Supports predictable pause-time goals.
- Performs concurrent marking.
- Collects selected regions instead of always collecting the entire old generation.

### Disadvantages

- More complex than Serial or Parallel GC.
- Requires tuning and monitoring for demanding workloads.
- Pause-time targets are not guaranteed.
- Humongous object allocation can create challenges.

### Use Cases

- Spring Boot applications.
- Enterprise Java applications.
- Microservices with moderate or large heaps.
- General-purpose server workloads.

---

## 11. ZGC Fundamentals

ZGC is a low-latency garbage collector designed to minimize application pause times, including when working with large heaps.

It performs most garbage collection work concurrently with application threads.

### Key Characteristics

- Concurrent marking.
- Concurrent relocation.
- Very short stop-the-world phases.
- Designed for large heaps.
- Uses colored pointers and load barriers in HotSpot implementations.
- Prioritizes low latency.

### ZGC Working Concept

```text
          Application Running
                  |
                  v
          Concurrent Marking
                  |
                  v
        Identify Live Objects
                  |
                  v
       Select Relocation Regions
                  |
                  v
        Concurrent Relocation
                  |
                  v
         Update References
                  |
                  v
         Reclaim Memory
```

The JVM still requires some short stop-the-world phases for coordination.

### Enable ZGC

For supported modern JDK versions:

```bash
java -XX:+UseZGC -jar application.jar
```

ZGC capabilities and options have evolved across Java versions. Verify the supported options for the deployed JDK.

### Advantages

- Very low pause times.
- Suitable for large heaps.
- Most GC work occurs concurrently.
- Useful for latency-sensitive applications.

### Disadvantages

- Concurrent collection consumes CPU resources.
- May have different throughput and memory overhead characteristics compared with other collectors.
- Requires appropriate hardware and workload evaluation.
- Low pause times do not eliminate all application latency.

### Use Cases

- Large enterprise applications.
- Low-latency backend services.
- Applications with strict response-time requirements.
- Workloads where long GC pauses are unacceptable.

---

## 12. Shenandoah Garbage Collector Fundamentals

Shenandoah is a low-pause garbage collector developed by Red Hat and included in supported OpenJDK distributions.

Like ZGC, it performs major GC activities concurrently with application threads.

### Key Characteristics

- Concurrent marking.
- Concurrent evacuation.
- Concurrent reference updating.
- Short stop-the-world coordination phases.
- Designed to reduce pause times independently of heap size.

### How Shenandoah Works

1. Identifies live objects through concurrent marking.
2. Selects regions for evacuation.
3. Copies live objects to new regions concurrently.
4. Uses forwarding information to locate relocated objects.
5. Updates references while application threads continue running.
6. Reclaims evacuated regions.

### Advantages

- Low pause-time design.
- Concurrent evacuation.
- Suitable for large heaps.
- Useful for latency-sensitive workloads.

### Disadvantages

- Concurrent GC work consumes CPU.
- May introduce additional memory and processing overhead.
- Availability and support depend on the JDK distribution.
- Performance depends on workload characteristics.

### Enable Shenandoah

On a JDK distribution that supports Shenandoah:

```bash
java -XX:+UseShenandoahGC -jar application.jar
```

### ZGC vs Shenandoah

| Feature | ZGC | Shenandoah |
|---|---|---|
| Main goal | Low-latency GC | Low-pause GC |
| Concurrent marking | Yes | Yes |
| Concurrent relocation/evacuation | Yes | Yes |
| Stop-the-world phases | Short coordination phases | Short coordination phases |
| Heap strategy | Region-based | Region-based |
| Availability | Depends on JDK version and distribution | Depends on JDK distribution |
| Best suited for | Low-latency workloads | Low-pause workloads |

Both are designed for applications where reducing GC pause time is important.

---

## 13. Garbage Collector Comparison

| Feature | Serial GC | Parallel GC | G1 GC | ZGC | Shenandoah |
|---|---|---|---|---|---|
| Main focus | Simplicity | Throughput | Balanced performance | Low latency | Low pauses |
| GC threads | Single collector thread | Multiple collector threads | Multiple GC workers | Concurrent workers | Concurrent workers |
| Collection style | Stop-the-world | Stop-the-world phases | Mixed concurrent and stop-the-world | Mostly concurrent | Mostly concurrent |
| Heap organization | Generational | Generational | Region-based | Region-based | Region-based |
| Pause characteristics | Can be long | Can be long | Pause-time goal | Very low pause design | Low-pause design |
| Typical workload | Small applications | Batch workloads | General server applications | Latency-sensitive applications | Latency-sensitive applications |

### Which GC Should Be Used?

- **Serial GC:** Small applications with limited resources.
- **Parallel GC:** Applications prioritizing throughput.
- **G1 GC:** General-purpose server applications requiring a balance between throughput and pause times.
- **ZGC:** Applications requiring very low GC pause times, particularly with large heaps.
- **Shenandoah:** Applications requiring low-pause collection and supported by a suitable JDK distribution.

**Interview Tip:** Do not select a garbage collector only because it is newer. Choose based on latency requirements, throughput, heap size, CPU availability, and real production measurements.

---

## 14. Stop-the-World (STW) Pauses

Stop-the-World is a period during which application threads are paused so the JVM can perform certain garbage collection or runtime operations safely.

During an STW pause, normal application threads cannot continue executing Java code.

### Why Does STW Happen?

Some GC operations require a consistent view of the object graph.

Examples:

- Initial marking phases.
- Final marking phases.
- Object relocation coordination.
- Root scanning.
- Some collection and cleanup operations.

The exact phases depend on the garbage collector.

### STW Example

```text
Application Thread 1  ----Running----| PAUSED |----Running----
Application Thread 2  ----Running----| PAUSED |----Running----
Application Thread 3  ----Running----| PAUSED |----Running----

Garbage Collector                 | Collecting |
```

### Impact on Applications

Consider a Spring Boot REST API.

If an application normally responds in 100 milliseconds but experiences a 500-millisecond STW pause, requests may experience additional latency.

This can affect:

- API response time.
- Request throughput.
- User experience.
- Timeout-sensitive integrations.
- Distributed service communication.

### STW vs Concurrent GC

| STW GC Work | Concurrent GC Work |
|---|---|
| Application threads are paused | Application threads continue running |
| Can cause noticeable latency | Reduces the need for long application pauses |
| Used for operations requiring coordination | Used for work that can safely happen alongside application execution |

**Important:** Concurrent garbage collection does not mean zero pauses. ZGC and Shenandoah also have short stop-the-world phases.

---

## 15. GC Tuning

GC tuning means configuring the JVM garbage collector and memory parameters to achieve the required application performance.

The main goals are:

1. Reduce unnecessary GC overhead.
2. Control pause times.
3. Improve throughput.
4. Avoid OutOfMemoryError.
5. Maintain stable application performance.

### 15.1 Heap Size Configuration

Initial heap size:

```bash
-Xms512m
```

Maximum heap size:

```bash
-Xmx2g
```

Example:

```bash
java -Xms512m -Xmx2g -jar application.jar
```

### 15.2 Select a Garbage Collector

G1:

```bash
-XX:+UseG1GC
```

Parallel:

```bash
-XX:+UseParallelGC
```

Serial:

```bash
-XX:+UseSerialGC
```

ZGC:

```bash
-XX:+UseZGC
```

Shenandoah:

```bash
-XX:+UseShenandoahGC
```

Only use collectors supported by the deployed JDK.

### 15.3 Configure G1 Pause-Time Goal

```bash
-XX:MaxGCPauseMillis=200
```

This asks G1 to aim for a pause-time goal of approximately 200 milliseconds.

It is not a hard upper limit.

### 15.4 Configure Parallel GC Threads

```bash
-XX:ParallelGCThreads=4
```

Controls the number of parallel GC worker threads in supported configurations.

### 15.5 Enable GC Logging

For modern Java versions:

```bash
-Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags
```

This records garbage collection events.

### 15.6 Enable Heap Dump on OutOfMemoryError

```bash
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof
```

This helps investigate memory-related failures.

### GC Tuning Best Practices

- Understand the application's memory allocation patterns.
- Monitor heap usage over time.
- Identify whether pauses or throughput are the actual problem.
- Analyze GC logs before changing parameters.
- Capture heap dumps for suspected memory leaks.
- Avoid setting heap size without considering container memory limits.
- Monitor CPU usage during concurrent collection.
- Benchmark changes under realistic workloads.
- Avoid excessive JVM tuning based on assumptions.

**Important:** Increasing `-Xmx` may delay an OutOfMemoryError but does not fix a memory leak.

---

## 16. Memory Leaks in Java

A memory leak occurs when objects are no longer needed by the application but remain reachable through references.

Because these objects remain reachable, the garbage collector cannot reclaim them.

Java provides automatic garbage collection, but applications can still have memory leaks.

### Common Causes of Memory Leaks

1. Static collections retaining unused objects.
2. Incorrect cache implementation.
3. Listeners not being removed.
4. ThreadLocal values not being cleared.
5. Long-lived references to temporary objects.
6. Unbounded collections.
7. Class-loader leaks.
8. Incorrect session or request data retention.
9. Resources not being closed.

### 16.1 Static Collection Leak

Problematic code:

```java
public class EmployeeCache {

    private static final List<Employee> CACHE =
            new ArrayList<>();

    public static void addEmployee(Employee employee) {
        CACHE.add(employee);
    }
}
```

If entries are continuously added and never removed, the static collection retains references to all employees.

The garbage collector cannot reclaim those objects.

Solution:

- Use bounded caching.
- Implement eviction.
- Remove expired entries.
- Monitor cache size.

### 16.2 ThreadLocal Leak

Example:

```java
private static final ThreadLocal<Employee> USER_CONTEXT =
        new ThreadLocal<>();

public void process(Employee employee) {

    USER_CONTEXT.set(employee);

    try {
        // Business processing
    } finally {
        USER_CONTEXT.remove();
    }
}
```

In thread pools, worker threads are reused.

If ThreadLocal values are not removed, they may remain associated with long-lived threads and retain unnecessary objects.

Always consider cleanup using `remove()`.

### 16.3 Listener Leak

Problematic situation:

- An object registers a listener.
- The listener is never removed.
- A long-lived event publisher retains the listener.
- The listener retains the original object.
- The original object cannot be garbage collected.

Solution:

- Unregister listeners when no longer needed.
- Use appropriate listener lifecycle management.

### 16.4 Unbounded Cache Leak

Problematic implementation:

```java
Map<String, Employee> cache = new HashMap<>();

public void addToCache(String key, Employee employee) {
    cache.put(key, employee);
}
```

If entries are never evicted, the cache can grow indefinitely.

Better approaches:

- Maximum-size cache.
- Time-based expiration.
- Least Recently Used (LRU) eviction.
- Caffeine or another managed cache implementation.

### Memory Leak vs Memory Bloat

| Memory Leak | Memory Bloat |
|---|---|
| Unnecessary objects remain reachable | Application intentionally retains more data than needed |
| Often caused by incorrect reference management | Often caused by oversized data structures or inefficient design |
| Memory usage can grow continuously | Memory usage may remain consistently high |
| Requires fixing object retention | Requires optimizing memory requirements |

### Symptoms of Memory Leaks

- Continuously increasing heap usage.
- Frequent garbage collection.
- Increasing GC pause time.
- Application slowdown.
- OutOfMemoryError.
- Large numbers of retained objects.

---

## 17. Heap Dump Analysis

A heap dump is a snapshot of objects and their references in the JVM heap at a particular point in time.

It is useful for diagnosing memory leaks and excessive memory usage.

### What Does a Heap Dump Contain?

- Objects allocated in the heap.
- Object references.
- Object sizes.
- Class information.
- Reference relationships.
- GC root information.
- Object retention paths.

### Generate Heap Dump

Using JVM option:

```bash
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof
```

Using `jcmd`:

```bash
jcmd <pid> GC.heap_dump /tmp/heapdump.hprof
```

### Heap Dump Analysis Tools

**Eclipse Memory Analyzer (MAT)**

Used for:

- Identifying large objects.
- Finding memory leaks.
- Analyzing retained heap.
- Examining dominator trees.
- Finding paths to GC roots.

**VisualVM**

Used for:

- Heap monitoring.
- Heap dump generation.
- Object inspection.
- Memory profiling.

**Java Mission Control**

Used for:

- JVM monitoring.
- JFR analysis.
- Allocation and GC event analysis.

### Important Heap Dump Concepts

**Shallow Heap**

The memory occupied by an object itself, excluding the objects it references.

**Retained Heap**

The amount of memory that would become reclaimable if a particular object or group of objects became unreachable.

**Dominator Tree**

A structure that identifies objects dominating other objects in the heap graph.

An object dominates another object if every path from GC roots to the second object passes through the first object.

**Path to GC Roots**

Shows why an object remains reachable.

This is especially useful for finding memory leaks.

### Heap Dump Investigation Steps

1. Capture a heap dump when memory usage is high.
2. Open it in Eclipse MAT.
3. Check the histogram for classes with large instance counts.
4. Inspect large retained heap values.
5. Analyze the dominator tree.
6. Find paths to GC roots.
7. Identify the reference retaining unnecessary objects.
8. Fix the application code.
9. Repeat the load test and verify memory behavior.

### Example Production Scenario

A Spring Boot service continuously processes customer requests.

After several hours:

- Heap usage increases.
- Full or old-generation GC activity becomes frequent.
- Application response time increases.
- The service eventually throws OutOfMemoryError.

Investigation:

- Capture heap dump.
- Find a large `HashMap` retaining customer session objects.
- Trace the map reference to a static cache.
- Identify missing eviction logic.
- Implement bounded caching and expiration.
- Repeat the load test and verify heap stabilization.

---

## 18. GC Logs Analysis

GC logs provide information about garbage collection activity, memory usage, and pause times.

They are important for understanding JVM memory behavior in production.

### Enable GC Logging in Modern Java

Java 9 and later use unified JVM logging.

```bash
-Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags
```

For additional detail:

```bash
-Xlog:gc*=debug:file=/logs/gc-debug.log:time,uptime,level,tags
```

### Example GC Log

A simplified illustrative log:

```text
[2026-12-13T10:30:01.100+0530]
GC(12) Pause Young (Normal)
120M->45M(512M) 15.2ms
```

Interpretation:

| Value | Meaning |
|---|---|
| `GC(12)` | Garbage collection event identifier |
| `Pause Young` | Young-generation collection |
| `120M` | Heap usage before collection |
| `45M` | Heap usage after collection |
| `512M` | Heap capacity represented in this event |
| `15.2ms` | Pause duration |

This is a simplified example. Actual log formats depend on the collector and logging configuration.

### Important GC Log Metrics

**Heap Before GC**

Memory used before garbage collection.

**Heap After GC**

Memory used after garbage collection.

**GC Duration**

Time spent in the collection event or pause.

**GC Frequency**

How often collection events occur.

**Allocation Rate**

How quickly the application allocates objects.

**Promotion Rate**

How quickly objects move into the old generation in generational collectors.

**Pause Time**

Time during which application threads are stopped.

### How to Identify Problems from GC Logs

| Observation | Possible Problem |
|---|---|
| Heap usage increases continuously after GC | Possible memory leak or excessive live data |
| Frequent young collections | High allocation rate or small young-generation capacity |
| Frequent old-generation collections | Old-generation pressure or high promotion rate |
| Long pause times | Expensive GC phases or large live object sets |
| Frequent Full GC | Heap pressure, allocation failure, or explicit GC requests |
| High GC CPU usage | GC overhead affecting application throughput |
| Large amount of memory retained after GC | Many live objects or memory retention problem |

### Example: Healthy vs Unhealthy Heap Pattern

Healthy pattern:

```text
Heap Usage
   |
   |       /\       /\       /\
   |      /  \     /  \     /  \
   |_____/    \___/    \___/    \____
   |
   +--------------------------------> Time

Memory usage decreases after GC.
```

Potential memory leak:

```text
Heap Usage
   |
   |                     /\
   |                /\  /  \
   |           /\  /  \/    |
   |      /\  /  \/         |
   |_____/  \/              |
   |
   +--------------------------------> Time

Post-GC memory usage continues increasing.
```

### GC Log Analysis Tools

- GCViewer.
- GCeasy.
- JDK Mission Control.
- JDK unified logging.
- Custom log analysis tools.

**Interview Point:** A single GC log event does not prove a memory leak. Compare heap usage after collection over time under similar workload conditions.

---

## 19. Practical Spring Boot GC Troubleshooting Scenario

Consider a Spring Boot microservice that processes a large number of API requests.

### Production Symptoms

- API response times are increasing.
- CPU usage is high.
- Heap usage frequently approaches the configured maximum.
- Garbage collection occurs frequently.
- Some requests experience timeouts.

### Step 1: Inspect JVM Memory

```bash
jcmd <pid> GC.heap_info
```

Check:

- Heap capacity.
- Used heap.
- Old-generation usage where applicable.
- GC-related information.

### Step 2: Inspect GC Logs

Look for:

- Collection frequency.
- Pause duration.
- Memory before and after GC.
- Old-generation collection activity.
- Concurrent GC cycle behavior.

### Step 3: Capture Heap Dump

```bash
jcmd <pid> GC.heap_dump /tmp/heapdump.hprof
```

### Step 4: Analyze Heap Dump

Use Eclipse MAT to identify:

- Large collections.
- High object counts.
- Retained heap.
- Paths to GC roots.
- Unexpected long-lived objects.

### Step 5: Identify Root Cause

Possible root causes:

- Unbounded application cache.
- Large database result sets.
- Session objects retained in static collections.
- ThreadLocal values not removed.
- Excessive object creation.

### Step 6: Fix Application Code

Possible improvements:

- Add cache eviction.
- Use pagination.
- Optimize data structures.
- Remove unnecessary references.
- Close resources correctly.
- Reduce unnecessary object creation.

### Step 7: Validate

Run load tests and compare:

- Heap usage before and after GC.
- GC pause duration.
- GC frequency.
- CPU usage.
- API response time.
- Throughput.

**Important:** GC tuning should generally follow investigation of object allocation and retention. Tuning cannot permanently solve an application-level memory leak.

---

## 20. Frequently Asked Interview Questions

### Q1. What is garbage collection in Java?

Garbage collection is the JVM's automatic memory management process that identifies unreachable objects and reclaims their heap memory.

### Q2. How does the JVM identify garbage objects?

The JVM uses reachability analysis. It starts from GC roots and traverses references. Objects that are not reachable through live references can be reclaimed.

### Q3. What are GC roots?

GC roots are references from which the garbage collector begins reachability analysis. Examples include active thread stack references, static references, and JNI references.

### Q4. Can circular references cause memory leaks in Java?

Circular references alone do not prevent garbage collection. If a group of objects is unreachable from GC roots, the JVM can collect them.

### Q5. What is the difference between strong, soft, weak, and phantom references?

Strong references keep objects strongly reachable. Soft references may be cleared when memory is needed. Weak references can be cleared when no stronger references remain. Phantom references help detect when an object becomes phantom reachable.

### Q6. What is the difference between Minor GC and Major GC?

Minor GC traditionally collects the Young Generation. Major GC traditionally refers to old-generation collection. Exact terminology can vary by collector.

### Q7. What is Full GC?

Full GC generally refers to a broader collection involving the entire heap and potentially other JVM memory-management structures. It can introduce significant pauses.

### Q8. What is the generational hypothesis?

It is the observation that most objects become unreachable shortly after creation. Generational collectors use this behavior to optimize memory collection.

### Q9. What is the difference between Young and Old Generation?

Young Generation typically contains newly allocated and short-lived objects. Old Generation contains objects that survive long enough to be promoted or are allocated there according to collector policies.

### Q10. What is Serial GC?

Serial GC uses a single GC thread and performs stop-the-world collection. It is suitable for smaller applications.

### Q11. What is Parallel GC?

Parallel GC uses multiple GC threads to improve throughput. It is suitable for applications where throughput is more important than minimizing pause times.

### Q12. What is G1 GC?

G1 is a region-based garbage collector designed to balance throughput and pause-time goals. It collects selected regions based on its collection strategy.

### Q13. What is the difference between G1 and Parallel GC?

Parallel GC focuses on throughput using parallel stop-the-world collection. G1 uses regions and concurrent phases to balance throughput with pause-time goals.

### Q14. What is ZGC?

ZGC is a low-latency garbage collector that performs most marking and relocation work concurrently with application threads.

### Q15. What is Shenandoah?

Shenandoah is a low-pause garbage collector that performs marking, evacuation, and reference updating concurrently with application execution.

### Q16. What is Stop-the-World?

Stop-the-World is a period when application threads are paused so the JVM can safely perform certain runtime or garbage collection operations.

### Q17. Does ZGC eliminate Stop-the-World pauses?

No. ZGC minimizes pause durations but still requires short stop-the-world coordination phases.

### Q18. What is GC tuning?

GC tuning means adjusting heap settings, collector selection, thread counts, and other JVM parameters to improve application throughput, latency, and memory stability.

### Q19. What is a memory leak in Java?

A memory leak occurs when unnecessary objects remain reachable through references, preventing the garbage collector from reclaiming their memory.

### Q20. Can Java applications have memory leaks even with garbage collection?

Yes. Garbage collection only reclaims unreachable objects. If the application unintentionally retains references, the objects remain reachable and cannot be collected.

### Q21. What is a heap dump?

A heap dump is a snapshot of heap objects and their reference relationships. It helps identify large objects, retained memory, and memory leaks.

### Q22. What is the difference between shallow heap and retained heap?

Shallow heap is the memory occupied by an object itself. Retained heap is the memory that would become reclaimable if that object and the objects it dominates became unreachable.

### Q23. What is a dominator tree?

A dominator tree represents object retention relationships. It helps identify objects that keep large portions of the heap reachable.

### Q24. What is a GC log?

A GC log records garbage collection events, memory usage, collection durations, and pause times. It helps diagnose memory and performance problems.

### Q25. How do you investigate frequent Full GC?

Inspect GC logs, heap usage after collections, allocation patterns, old-generation pressure, and possible explicit GC requests. Capture a heap dump if retained memory appears suspicious.

### Q26. How do you identify a memory leak?

Monitor heap usage after GC over time, capture heap dumps, inspect retained heap and dominator trees, and trace suspicious objects to GC roots.

### Q27. What is TLAB?

Thread-Local Allocation Buffer is a per-thread allocation buffer used by HotSpot to reduce synchronization overhead during object allocation.

### Q28. What is the difference between a memory leak and high object allocation?

A memory leak causes unnecessary objects to remain reachable. High allocation means objects are being created rapidly, but they may still be collected normally.

### Q29. Does calling System.gc() guarantee garbage collection?

No. It only requests or suggests garbage collection. The JVM is not required to perform it immediately.

### Q30. Which garbage collector is best for Spring Boot applications?

There is no universally best collector. G1 is a common general-purpose choice. Parallel GC can be suitable for throughput-heavy workloads, while ZGC or Shenandoah can be evaluated for latency-sensitive workloads.

---

## 21. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Garbage Collection | Automatic reclamation of unreachable objects |
| Reachability Analysis | Determines object liveness from GC roots |
| GC Roots | Starting references for reachability analysis |
| Strong Reference | Keeps an object strongly reachable |
| Soft Reference | Can be cleared when memory is needed |
| Weak Reference | Does not keep an otherwise unreachable object alive |
| Phantom Reference | Supports post-reachability cleanup coordination |
| Minor GC | Traditionally collects Young Generation |
| Major GC | Traditionally refers to Old Generation collection |
| Full GC | Broad collection involving the entire heap |
| Young Generation | Traditionally holds new and short-lived objects |
| Old Generation | Traditionally holds longer-lived objects |
| Serial GC | Single-threaded collection |
| Parallel GC | Throughput-oriented parallel collection |
| G1 GC | Region-based collector balancing throughput and pauses |
| ZGC | Low-latency concurrent collector |
| Shenandoah | Low-pause concurrent collector |
| Stop-the-World | Application threads are paused |
| GC Tuning | Optimizing memory and collection behavior |
| Memory Leak | Unnecessary objects remain reachable |
| Heap Dump | Snapshot of heap objects and references |
| GC Logs | Records collection events and memory metrics |
| TLAB | Thread-local object allocation buffer |

## 22. Key Points to Remember for SDE-2 Interviews

1. Understand how garbage collection works internally.
2. Explain reachability analysis and GC roots with diagrams.
3. Know why circular references do not prevent garbage collection.
4. Understand strong, soft, weak, and phantom references.
5. Explain Minor, Major, and Full GC terminology carefully.
6. Understand the generational hypothesis and object promotion.
7. Compare Serial, Parallel, G1, ZGC, and Shenandoah.
8. Explain Stop-the-World pauses and their effect on API latency.
9. Understand GC tuning parameters and modern GC logging.
10. Know how static collections, ThreadLocal, listeners, and caches cause memory leaks.
11. Practice heap dump analysis using Eclipse MAT.
12. Understand GC logs and post-GC heap usage trends.
13. Distinguish high object allocation from an actual memory leak.
14. Explain why increasing heap size does not necessarily fix a memory leak.

**Most important practical exercise:** Assume a Spring Boot microservice starts experiencing high heap usage, frequent garbage collection, and increasing API latency. Explain how you would investigate GC logs, capture a heap dump, identify retained objects using Eclipse MAT, trace them to GC roots, fix the memory leak, and validate the improvement through load testing.

# 2.8 Multithreading and Concurrency

## 1. Introduction to Multithreading

**Multithreading** is the ability of a program to execute multiple threads concurrently within the same process.

A thread is the smallest unit of execution scheduled by the operating system or JVM.

Java supports multithreading through the `Thread` class, the `Runnable` and `Callable` interfaces, synchronization mechanisms, locks, atomic variables, and the Executor Framework.

### Process vs Thread

| Feature | Process | Thread |
|---|---|---|
| Definition | Independent running program | Unit of execution inside a process |
| Memory | Separate address space | Shares process memory |
| Communication | Requires IPC mechanisms | Communicates through shared objects |
| Creation cost | Generally higher | Generally lower |
| Failure impact | Usually isolated | Can affect the entire process |
| Example | Running two Java applications | Multiple threads in one Java application |

### Why Multithreading?

- Improves application responsiveness.
- Allows concurrent execution of independent tasks.
- Improves CPU utilization.
- Supports parallel processing on multicore processors.
- Helps handle multiple user requests simultaneously.
- Improves throughput in server-side applications.

### Concurrency vs Parallelism

**Concurrency:** Multiple tasks make progress during overlapping periods. They may execute by sharing CPU time on a single core.

**Parallelism:** Multiple tasks execute simultaneously on different CPU cores.

Example:

- Concurrency: One CPU core switches between multiple threads.
- Parallelism: Four CPU cores execute four threads simultaneously.

Concurrency is about managing multiple tasks; parallelism is about executing multiple tasks at the same time.

---

## 2. Thread Creation and Execution

Java provides several ways to create and execute threads.

### Approach 1: Extending the Thread Class

Create a class that extends `Thread` and override its `run()` method.

```java
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println(
            "Executing thread: " + Thread.currentThread().getName()
        );
    }
}

public class Main {
    public static void main(String[] args) {

        MyThread thread = new MyThread();

        thread.start();
    }
}
```

**Important:** Calling `start()` creates a new execution path and eventually invokes `run()` on that thread.

Calling `run()` directly executes the method on the current thread. It does not create a new thread.

### Approach 2: Implementing Runnable

`Runnable` represents a task that does not return a result.

```java
class MyTask implements Runnable {

    @Override
    public void run() {
        System.out.println(
            "Task executed by: " + Thread.currentThread().getName()
        );
    }
}

public class Main {
    public static void main(String[] args) {

        Runnable task = new MyTask();

        Thread thread = new Thread(task);

        thread.start();
    }
}
```

Using a lambda expression:

```java
public class Main {
    public static void main(String[] args) {

        Runnable task = () ->
            System.out.println("Task is running");

        new Thread(task).start();
    }
}
```

### Approach 3: Using Callable

`Callable` represents a task that can return a result and throw checked exceptions.

It is generally executed using an `ExecutorService`.

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args)
            throws Exception {

        ExecutorService executor =
            Executors.newSingleThreadExecutor();

        Callable<Integer> task = () -> {
            return 100 + 200;
        };

        Future<Integer> future = executor.submit(task);

        Integer result = future.get();

        System.out.println("Result: " + result);

        executor.shutdown();
    }
}
```

### Approach 4: Using ExecutorService

For production applications, managing a thread pool is generally preferable to creating a new thread for every task.

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args) {

        ExecutorService executor =
            Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 5; i++) {

            int taskId = i;

            executor.submit(() -> {
                System.out.println(
                    "Task " + taskId +
                    " executed by " +
                    Thread.currentThread().getName()
                );
            });
        }

        executor.shutdown();
    }
}
```

**Advantages of ExecutorService:**

- Reuses existing threads.
- Reduces thread creation overhead.
- Controls the number of concurrent threads.
- Provides task submission and result management.
- Supports graceful shutdown.

### Best Practices

- Prefer `Runnable` or `Callable` over extending `Thread`.
- Prefer `ExecutorService` for managing multiple tasks.
- Avoid creating unlimited threads.
- Always shut down executors when they are no longer needed.
- Handle exceptions from asynchronous tasks.
- Avoid sharing mutable data without proper synchronization.

---

## 3. Runnable vs Callable

Both `Runnable` and `Callable` represent tasks that can be executed by another thread.

| Feature | Runnable | Callable |
|---|---|---|
| Package | `java.lang` | `java.util.concurrent` |
| Method | `run()` | `call()` |
| Return value | No return value (`void`) | Returns a value |
| Checked exceptions | Cannot declare checked exceptions in `run()` | Can declare checked exceptions |
| Execution | Thread or ExecutorService | Typically ExecutorService |
| Result retrieval | No direct result | Through `Future` |

### Runnable Example

```java
Runnable task = () -> {
    System.out.println("Processing order");
};
```

### Callable Example

```java
Callable<String> task = () -> {
    return "Order processed successfully";
};
```

### Callable with Future

```java
ExecutorService executor =
    Executors.newSingleThreadExecutor();

Callable<Integer> task = () -> {
    Thread.sleep(1000);
    return 500;
};

Future<Integer> future = executor.submit(task);

try {
    Integer result = future.get();
    System.out.println(result);
} catch (Exception e) {
    e.printStackTrace();
} finally {
    executor.shutdown();
}
```

### What is Future?

`Future` represents the result of an asynchronous computation.

Important methods:

| Method | Description |
|---|---|
| `get()` | Waits for completion and retrieves the result |
| `get(timeout, unit)` | Waits for a limited time |
| `isDone()` | Checks whether execution is complete |
| `isCancelled()` | Checks whether the task was cancelled |
| `cancel(true)` | Attempts to cancel the task and interrupt it |

**Important:** `Future.get()` is a blocking operation. It waits until the result becomes available or the operation fails or times out.

---

## 4. Thread Lifecycle

Java defines the following thread states in the `Thread.State` enum.

### Thread Lifecycle States

| State | Description |
|---|---|
| NEW | Thread object is created but `start()` has not been called |
| RUNNABLE | Thread is eligible to run or is currently running |
| BLOCKED | Thread is waiting to acquire an intrinsic monitor lock |
| WAITING | Thread is waiting indefinitely for another thread's action |
| TIMED_WAITING | Thread is waiting for a specified amount of time |
| TERMINATED | Thread execution has completed |

### Lifecycle Flow

```text
             NEW
              |
           start()
              |
           RUNNABLE
          /    |     \
         /     |      \
   BLOCKED  WAITING  TIMED_WAITING
         \     |      /
          \    |     /
           RUNNABLE
              |
          run() ends
              |
         TERMINATED
```

This is a conceptual flow. A thread may move between states multiple times.

### Example

```java
public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        Thread thread = new Thread(() -> {

            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

        });

        System.out.println(thread.getState()); // NEW

        thread.start();

        System.out.println(thread.getState()); // Usually RUNNABLE

        Thread.sleep(500);

        System.out.println(thread.getState()); // Usually TIMED_WAITING

        thread.join();

        System.out.println(thread.getState()); // TERMINATED
    }
}
```

Thread states are snapshots and can change immediately. Therefore, exact output timing is not guaranteed.

### Important Thread Methods

| Method | Description |
|---|---|
| `start()` | Starts a new thread |
| `run()` | Contains the task logic |
| `sleep()` | Pauses the current thread temporarily |
| `join()` | Waits for another thread to finish |
| `interrupt()` | Requests interruption of a thread |
| `isAlive()` | Checks whether a thread has started and not terminated |
| `currentThread()` | Returns the currently executing thread |
| `yield()` | Hints to the scheduler that the current thread is willing to yield execution |

### sleep() vs join()

| Feature | sleep() | join() |
|---|---|---|
| Purpose | Pause current thread | Wait for another thread to complete |
| Called on | `Thread.sleep()` | `thread.join()` |
| Lock behavior | Does not release intrinsic locks | Does not release intrinsic locks |
| Exception | `InterruptedException` | `InterruptedException` |

Example:

```java
Thread worker = new Thread(() -> {
    System.out.println("Worker started");
});

worker.start();

worker.join();

System.out.println("Worker completed");
```

The main thread waits until the worker thread terminates.

---

## 5. synchronized Keyword

The `synchronized` keyword provides mutual exclusion and memory visibility for code that accesses shared mutable data.

It ensures that only one thread at a time can execute a synchronized section protected by the same monitor lock.

### Problem Without Synchronization

Consider a shared bank account.

```java
class BankAccount {

    private int balance = 1000;

    public void withdraw(int amount) {

        if (balance >= amount) {
            balance = balance - amount;
        }
    }

    public int getBalance() {
        return balance;
    }
}
```

If two threads attempt to withdraw money simultaneously, both may read the same balance before either updates it.

This can cause a race condition.

### Solution Using synchronized Method

```java
class BankAccount {

    private int balance = 1000;

    public synchronized void withdraw(int amount) {

        if (balance >= amount) {
            balance = balance - amount;
        }
    }

    public synchronized int getBalance() {
        return balance;
    }
}
```

Now only one thread at a time can execute a synchronized instance method on the same account object.

### Types of Synchronization

#### 1. Synchronized Instance Method

Locks the current object (`this`).

```java
public synchronized void updateBalance() {
    // Critical section
}
```

#### 2. Synchronized Static Method

Locks the `Class` object associated with the class.

```java
public static synchronized void updateConfiguration() {
    // Critical section
}
```

#### 3. Synchronized Block

Locks a specific object for a smaller critical section.

```java
class Counter {

    private int count = 0;

    public void increment() {

        synchronized (this) {
            count++;
        }
    }
}
```

A synchronized block can reduce lock contention by limiting the amount of code protected by the lock.

### Important Properties

- Provides mutual exclusion.
- Provides memory visibility guarantees.
- Uses intrinsic monitor locks.
- Locks are automatically released when the synchronized block or method exits, including through exceptions.
- Locks are reentrant.
- Does not guarantee fairness.
- Can cause contention and reduce throughput.

---

## 6. Intrinsic Locks

Every Java object has an associated intrinsic lock, also called a monitor lock.

The `synchronized` keyword uses this intrinsic lock.

When a thread enters a synchronized method or block, it must acquire the corresponding monitor lock.

If another thread already holds that lock, the new thread must wait.

### Example

```java
class SharedResource {

    public synchronized void printMessage() {

        System.out.println(
            Thread.currentThread().getName() +
            " is executing"
        );
    }
}
```

```java
public class Main {

    public static void main(String[] args) {

        SharedResource resource = new SharedResource();

        Thread t1 = new Thread(resource::printMessage);
        Thread t2 = new Thread(resource::printMessage);

        t1.start();
        t2.start();
    }
}
```

Both threads use the same object, so they compete for the same intrinsic lock.

### Instance Lock vs Class Lock

```java
class Example {

    public synchronized void instanceMethod() {
        // Locks this object
    }

    public static synchronized void staticMethod() {
        // Locks Example.class
    }
}
```

An instance synchronized method and a static synchronized method use different locks.

Therefore, they can execute concurrently.

### Reentrant Synchronization

Java intrinsic locks are reentrant.

A thread that already owns a monitor can acquire the same monitor again without blocking itself.

```java
class Example {

    public synchronized void methodA() {
        methodB();
    }

    public synchronized void methodB() {
        System.out.println("Inside methodB");
    }
}
```

The same thread can enter `methodB()` while already holding the object's monitor from `methodA()`.

### wait(), notify(), and notifyAll()

These methods belong to `Object` and are used for coordination between threads through an object's monitor.

| Method | Description |
|---|---|
| `wait()` | Releases the object's monitor and waits |
| `notify()` | Wakes one thread waiting on that object's monitor |
| `notifyAll()` | Wakes all threads waiting on that object's monitor |

Example:

```java
class SharedResource {

    private boolean ready = false;

    public synchronized void waitForSignal()
            throws InterruptedException {

        while (!ready) {
            wait();
        }

        System.out.println("Signal received");
    }

    public synchronized void sendSignal() {

        ready = true;
        notifyAll();
    }
}
```

**Important:**

- `wait()` must be called while owning the object's monitor.
- It releases that object's monitor while waiting.
- `notify()` and `notifyAll()` must also be called while owning that monitor.
- The awakened thread must reacquire the monitor before continuing.
- Use a `while` condition rather than `if` because spurious wakeups are possible.

---

## 7. ReentrantLock

`ReentrantLock` is an explicit locking mechanism provided by `java.util.concurrent.locks`.

It offers functionality beyond the basic `synchronized` keyword.

### Example

```java
import java.util.concurrent.locks.ReentrantLock;

class BankAccount {

    private int balance = 1000;

    private final ReentrantLock lock =
        new ReentrantLock();

    public void withdraw(int amount) {

        lock.lock();

        try {

            if (balance >= amount) {
                balance -= amount;
            }

        } finally {
            lock.unlock();
        }
    }

    public int getBalance() {

        lock.lock();

        try {
            return balance;
        } finally {
            lock.unlock();
        }
    }
}
```

Always release a lock inside `finally` to avoid leaving it locked after an exception.

### Important Methods

| Method | Description |
|---|---|
| `lock()` | Acquires the lock, waiting if necessary |
| `unlock()` | Releases the lock |
| `tryLock()` | Attempts to acquire the lock without waiting indefinitely |
| `tryLock(time, unit)` | Attempts to acquire the lock within a specified time |
| `lockInterruptibly()` | Allows waiting for the lock to be interrupted |
| `isLocked()` | Checks whether the lock is currently held |
| `isHeldByCurrentThread()` | Checks whether the current thread owns the lock |
| `getHoldCount()` | Returns the current thread's reentrant hold count |

### ReentrantLock with tryLock()

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

class SharedResource {

    private final ReentrantLock lock =
        new ReentrantLock();

    public void process() {

        try {

            if (lock.tryLock(2, TimeUnit.SECONDS)) {

                try {
                    System.out.println("Processing resource");
                } finally {
                    lock.unlock();
                }

            } else {
                System.out.println("Could not acquire lock");
            }

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

### Fair vs Non-Fair Lock

```java
ReentrantLock fairLock = new ReentrantLock(true);

ReentrantLock nonFairLock = new ReentrantLock(false);
```

- Fair lock: Attempts to grant the lock to the longest-waiting thread.
- Non-fair lock: Does not guarantee acquisition order and may provide better throughput.

Fairness can reduce starvation risk but may decrease performance.

### synchronized vs ReentrantLock

| Feature | synchronized | ReentrantLock |
|---|---|---|
| Lock management | Automatic | Manual |
| Reentrant | Yes | Yes |
| Try lock | No | Yes |
| Timed acquisition | No | Yes |
| Interruptible acquisition | No | Yes, using `lockInterruptibly()` |
| Fairness | No guarantee | Optional |
| Condition variables | `wait/notify` | `Condition` |
| Lock release | Automatic | Must call `unlock()` |
| Complexity | Simpler | More flexible |

**When to use:**

- Use `synchronized` for simple critical sections.
- Use `ReentrantLock` when timed locking, interruptible acquisition, fairness, or multiple condition queues are required.

---

## 8. ReadWriteLock

`ReadWriteLock` allows multiple threads to read shared data simultaneously while ensuring exclusive access for write operations.

It provides two locks:

1. Read lock.
2. Write lock.

### Locking Behavior

| Operation | Can execute concurrently? |
|---|---|
| Multiple readers | Yes |
| One writer | Yes, exclusively |
| Reader and writer | No |
| Multiple writers | No |

### Example Using ReentrantReadWriteLock

```java
import java.util.concurrent.locks.*;

class SharedData {

    private String data = "Initial Data";

    private final ReadWriteLock lock =
        new ReentrantReadWriteLock();

    public String read() {

        lock.readLock().lock();

        try {
            return data;
        } finally {
            lock.readLock().unlock();
        }
    }

    public void write(String value) {

        lock.writeLock().lock();

        try {
            data = value;
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

### Advantages

- Multiple readers can access data concurrently.
- Improves throughput for read-heavy workloads.
- Protects data from concurrent modifications.
- Separates read and write access.

### Disadvantages

- More complex than a normal lock.
- Writers can experience delays under heavy read traffic, depending on implementation and scheduling.
- Lock management introduces overhead.
- Not necessarily beneficial when writes are frequent.

### Real-World Example

Consider an application configuration service:

- Hundreds of requests read configuration values.
- Administrators occasionally update configuration.
- Multiple reads can happen simultaneously.
- A configuration update requires exclusive access.

A `ReadWriteLock` can be useful for this scenario.

---

## 9. StampedLock

`StampedLock` is an advanced locking mechanism introduced in Java 8.

It supports three modes:

1. Write lock.
2. Read lock.
3. Optimistic read.

Unlike `ReentrantLock`, `StampedLock` is not reentrant.

### What Is Optimistic Reading?

Optimistic reading allows a thread to read shared data without acquiring a traditional read lock.

The thread obtains a stamp and validates whether a write occurred during the read operation.

If the validation fails, it must acquire a proper read lock and retry.

### Example

```java
import java.util.concurrent.locks.StampedLock;

class Point {

    private double x;
    private double y;

    private final StampedLock lock =
        new StampedLock();

    public void move(double newX, double newY) {

        long stamp = lock.writeLock();

        try {
            x = newX;
            y = newY;
        } finally {
            lock.unlockWrite(stamp);
        }
    }

    public double distanceFromOrigin() {

        long stamp = lock.tryOptimisticRead();

        double currentX = x;
        double currentY = y;

        if (!lock.validate(stamp)) {

            stamp = lock.readLock();

            try {
                currentX = x;
                currentY = y;
            } finally {
                lock.unlockRead(stamp);
            }
        }

        return Math.sqrt(
            currentX * currentX +
            currentY * currentY
        );
    }
}
```

### Important Methods

| Method | Description |
|---|---|
| `readLock()` | Acquires a read lock |
| `writeLock()` | Acquires a write lock |
| `tryOptimisticRead()` | Obtains an optimistic read stamp |
| `validate(stamp)` | Checks whether the optimistic read remains valid |
| `unlockRead(stamp)` | Releases a read lock |
| `unlockWrite(stamp)` | Releases a write lock |
| `tryConvertToWriteLock(stamp)` | Attempts to convert a stamp into a write lock |

### ReadWriteLock vs StampedLock

| Feature | ReadWriteLock | StampedLock |
|---|---|---|
| Read locking | Yes | Yes |
| Write locking | Yes | Yes |
| Optimistic reading | No | Yes |
| Reentrant | Reentrant implementations are available | No |
| Lock management | Lock objects | Stamp-based |
| Complexity | Moderate | Higher |

**When to use StampedLock:**

Use it when read operations are frequent, writes are relatively infrequent, and optimistic reads can significantly reduce lock contention.

**Important:** Optimistic reads must be validated before relying on the values. They are not a replacement for proper synchronization when the data requires stronger consistency.

---

## 10. volatile Keyword

The `volatile` keyword ensures visibility of changes to a variable across threads.

When one thread writes to a volatile variable, subsequent reads of that variable by other threads observe the updated value according to Java Memory Model rules.

### Problem Without volatile

```java
class SharedData {

    private boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {

        while (running) {
            // Continue processing
        }

        System.out.println("Stopped");
    }
}
```

Without proper synchronization, the executing thread is not guaranteed to observe another thread's update to `running`.

### Solution Using volatile

```java
class SharedData {

    private volatile boolean running = true;

    public void stop() {
        running = false;
    }

    public void execute() {

        while (running) {
            // Continue processing
        }

        System.out.println("Stopped");
    }
}
```

Now changes to `running` become visible across threads.

### What volatile Guarantees

- Visibility of writes across threads.
- Ordering guarantees around volatile reads and writes.
- A happens-before relationship: a write to a volatile variable happens-before a subsequent read of that variable.

### What volatile Does Not Guarantee

`volatile` does not make compound operations atomic.

Example:

```java
class Counter {

    private volatile int count = 0;

    public void increment() {
        count++;
    }
}
```

The operation `count++` consists conceptually of:

1. Read the current value.
2. Increment the value.
3. Write the new value.

Two threads can interleave these steps and lose updates.

Use `AtomicInteger` or synchronization for atomic increments.

### volatile vs synchronized

| Feature | volatile | synchronized |
|---|---|---|
| Visibility | Yes | Yes |
| Atomicity of compound operations | No | Yes, within the protected critical section |
| Mutual exclusion | No | Yes |
| Lock acquisition | No | Yes |
| Suitable for simple status flags | Yes | Yes |
| Suitable for shared counter increments | No, by itself | Yes |

**Typical use cases:**

- Shutdown flags.
- Configuration flags.
- State indicators.
- Publishing immutable or safely constructed objects through a volatile reference.

---

## 11. AtomicInteger and AtomicReference

Atomic classes are available in `java.util.concurrent.atomic`.

They provide thread-safe operations without requiring explicit synchronization for each operation.

Internally, many atomic operations use CPU-level compare-and-set mechanisms.

### AtomicInteger

`AtomicInteger` provides atomic operations on an integer value.

```java
import java.util.concurrent.atomic.AtomicInteger;

class Counter {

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

### Important AtomicInteger Methods

| Method | Description |
|---|---|
| `get()` | Reads the current value |
| `set(value)` | Sets the value |
| `incrementAndGet()` | Increments and returns the new value |
| `getAndIncrement()` | Returns the old value, then increments |
| `decrementAndGet()` | Decrements and returns the new value |
| `addAndGet(value)` | Adds a value and returns the result |
| `compareAndSet(expected, update)` | Updates only if the current value matches the expected value |
| `getAndSet(value)` | Atomically replaces the value and returns the old value |
| `updateAndGet(function)` | Atomically updates using a function and returns the new value |

### AtomicReference

`AtomicReference` provides atomic operations on an object reference.

```java
import java.util.concurrent.atomic.AtomicReference;

class User {

    private final AtomicReference<String> status =
        new AtomicReference<>("PENDING");

    public void approve() {

        boolean updated =
            status.compareAndSet("PENDING", "APPROVED");

        if (updated) {
            System.out.println("User approved");
        }
    }

    public String getStatus() {
        return status.get();
    }
}
```

### Important Methods

- `get()`
- `set()`
- `compareAndSet()`
- `getAndSet()`
- `updateAndGet()`
- `getAndUpdate()`
- `accumulateAndGet()`

### AtomicInteger vs AtomicReference

| Feature | AtomicInteger | AtomicReference |
|---|---|---|
| Purpose | Atomic integer operations | Atomic reference operations |
| Data type | Integer | Object reference |
| Common use | Counters and numeric state | State transitions and reference updates |
| CAS support | Yes | Yes |

### Atomic Classes vs synchronized

| Feature | Atomic Classes | synchronized |
|---|---|---|
| Atomic single-variable updates | Yes | Yes |
| Multiple-variable consistency | Not automatically | Yes, if protected by the same lock |
| Locking | Usually lock-free operations | Uses monitor locks |
| Performance | Often efficient under low contention | Depends on contention and critical-section size |
| Complex operations | Limited to available atomic operations | More flexible |

**Important:** Atomic classes are not guaranteed to be faster in every situation. Under heavy contention, CAS retries can become expensive. For high-contention counters, consider `LongAdder`.

---

## 12. CAS Operations (Compare-And-Set)

CAS stands for **Compare-And-Set**.

It is an atomic operation used in concurrent programming to update a value only if the current value matches an expected value.

### CAS Working

CAS takes three values:

1. Memory location.
2. Expected value.
3. New value.

The operation works as follows:

- Read the current value.
- Compare it with the expected value.
- If both match, update it with the new value.
- Otherwise, do not update.
- The entire comparison and update happen atomically.

### Example Using AtomicInteger

```java
import java.util.concurrent.atomic.AtomicInteger;

public class Main {

    public static void main(String[] args) {

        AtomicInteger count = new AtomicInteger(10);

        boolean updated =
            count.compareAndSet(10, 20);

        System.out.println(updated);     // true
        System.out.println(count.get()); // 20
    }
}
```

If the current value is not `10`, the update fails.

### CAS Loop

CAS is commonly used inside retry loops.

```java
import java.util.concurrent.atomic.AtomicInteger;

class Counter {

    private final AtomicInteger count =
        new AtomicInteger(0);

    public void increment() {

        int current;
        int updated;

        do {
            current = count.get();
            updated = current + 1;

        } while (!count.compareAndSet(current, updated));
    }
}
```

If another thread changes the value between the read and CAS operation, the CAS fails and the loop retries.

### Advantages of CAS

- Supports lock-free algorithms.
- Avoids traditional lock acquisition.
- Useful for atomic state transitions.
- Can improve concurrency for simple shared-state operations.

### Limitations of CAS

- May repeatedly retry under heavy contention.
- Complex multi-variable updates are difficult.
- Can suffer from the ABA problem.
- Lock-free does not automatically mean wait-free.

### ABA Problem

The ABA problem occurs when a thread reads a value `A`, another thread changes it from `A` to `B` and then back to `A`, and the first thread incorrectly assumes that nothing changed.

Example:

```text
Initial value: A

Thread 1 reads A.

Thread 2 changes A -> B.

Thread 2 changes B -> A.

Thread 1 performs CAS expecting A.

CAS succeeds, even though the value changed in between.
```

### Solution: AtomicStampedReference

`AtomicStampedReference` maintains both a reference and a version stamp.

```java
import java.util.concurrent.atomic.AtomicStampedReference;

public class Main {

    public static void main(String[] args) {

        String initialValue = "A";

        AtomicStampedReference<String> reference =
            new AtomicStampedReference<>(initialValue, 1);

        int[] stampHolder = new int[1];

        String current = reference.get(stampHolder);

        int currentStamp = stampHolder[0];

        boolean updated = reference.compareAndSet(
            current,
            "B",
            currentStamp,
            currentStamp + 1
        );

        System.out.println(updated);
    }
}
```

The version stamp helps detect changes even when the reference returns to its original value.

---

## 13. CountDownLatch

`CountDownLatch` is a synchronization utility that allows one or more threads to wait until a set of operations performed by other threads completes.

It is available in `java.util.concurrent`.

### Working

- Create a latch with an initial count.
- Each completed task calls `countDown()`.
- Waiting threads call `await()`.
- When the count reaches zero, waiting threads are released.
- The count cannot be reset.

### Example

```java
import java.util.concurrent.CountDownLatch;

public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        CountDownLatch latch = new CountDownLatch(3);

        Runnable task = () -> {

            try {

                System.out.println(
                    Thread.currentThread().getName() +
                    " completed task"
                );

            } finally {
                latch.countDown();
            }
        };

        new Thread(task).start();
        new Thread(task).start();
        new Thread(task).start();

        latch.await();

        System.out.println("All tasks completed");
    }
}
```

The main thread waits until all three tasks decrement the latch to zero.

### Important Methods

| Method | Description |
|---|---|
| `countDown()` | Decreases the count |
| `await()` | Waits until count reaches zero |
| `await(time, unit)` | Waits for a specified duration |
| `getCount()` | Returns the current count |

### Real-World Use Case

Consider a dashboard that requires data from three independent services:

- User service.
- Transaction service.
- Notification service.

The dashboard can wait until all three tasks finish before returning a combined response.

### Key Characteristics

- One-time synchronization mechanism.
- Cannot be reset.
- Multiple threads can wait on the same latch.
- Useful for coordinating task completion or starting multiple tasks together.

---

## 14. CyclicBarrier

`CyclicBarrier` allows a fixed number of threads to wait for each other at a common synchronization point.

When all participating threads reach the barrier, they are released together.

Unlike `CountDownLatch`, a `CyclicBarrier` can be reused after the waiting threads are released.

### Working

1. Create a barrier with a fixed number of parties.
2. Each thread performs its work.
3. Each thread calls `await()`.
4. Threads wait until all parties arrive.
5. All waiting threads are released.
6. The barrier can be reused for another phase.

### Example

```java
import java.util.concurrent.CyclicBarrier;

public class Main {

    public static void main(String[] args) {

        CyclicBarrier barrier = new CyclicBarrier(
            3,
            () -> System.out.println("All workers reached the barrier")
        );

        Runnable task = () -> {

            try {

                System.out.println(
                    Thread.currentThread().getName() +
                    " is working"
                );

                Thread.sleep(1000);

                System.out.println(
                    Thread.currentThread().getName() +
                    " reached barrier"
                );

                barrier.await();

                System.out.println(
                    Thread.currentThread().getName() +
                    " continues execution"
                );

            } catch (Exception e) {
                e.printStackTrace();
            }
        };

        new Thread(task).start();
        new Thread(task).start();
        new Thread(task).start();
    }
}
```

### Important Methods

| Method | Description |
|---|---|
| `await()` | Waits until all parties arrive |
| `await(time, unit)` | Waits for a specified duration |
| `getParties()` | Returns the number of parties |
| `getNumberWaiting()` | Returns the number of currently waiting threads |
| `isBroken()` | Checks whether the barrier is broken |
| `reset()` | Resets the barrier |

### Real-World Use Case

Consider a parallel data-processing application:

- Thread 1 processes customer data.
- Thread 2 processes transaction data.
- Thread 3 processes account data.

All threads must complete their current processing phase before the next phase starts.

A `CyclicBarrier` can coordinate these phases.

### CountDownLatch vs CyclicBarrier

| Feature | CountDownLatch | CyclicBarrier |
|---|---|---|
| Purpose | Wait for operations to complete | Wait for multiple threads to reach a common point |
| Reusable | No | Yes |
| Count/parties | Initial count | Fixed number of parties |
| Main operation | `countDown()` and `await()` | `await()` |
| Waiting threads | Any number | Fixed number of participating parties |
| Barrier action | No built-in barrier action | Supports barrier action |
| Typical use | Main thread waits for worker completion | Workers synchronize between processing phases |

**Easy way to remember:**

- `CountDownLatch`: One or more threads wait for a countdown to finish.
- `CyclicBarrier`: Multiple threads wait for each other at a common point.

---

## 15. Important Concurrency Problems

Understanding the following problems is essential for Java concurrency interviews.

### Race Condition

A race condition occurs when multiple threads access shared mutable data and the final result depends on the timing or ordering of their execution.

Example:

```java
count++;
```

This is not an atomic operation.

**Solutions:**

- `synchronized`
- `ReentrantLock`
- `AtomicInteger`
- Other appropriate concurrent data structures

### Deadlock

A deadlock occurs when two or more threads wait indefinitely for locks held by each other.

Example:

```text
Thread 1:
  Holds Lock A
  Waits for Lock B

Thread 2:
  Holds Lock B
  Waits for Lock A
```

Neither thread can proceed.

**Prevention:**

- Acquire locks in a consistent order.
- Avoid unnecessary nested locks.
- Use timed `tryLock()` where appropriate.
- Keep critical sections small.
- Avoid calling unknown external code while holding locks.

### Starvation

Starvation occurs when a thread is repeatedly denied access to resources and cannot make progress.

Possible reasons:

- Unfair lock scheduling.
- High-priority threads continuously taking resources.
- Long-running critical sections.

**Solutions:**

- Consider fair locks when appropriate.
- Reduce lock holding time.
- Avoid unnecessary priority differences.

### Livelock

Livelock occurs when threads remain active and repeatedly respond to each other's actions but make no useful progress.

Unlike deadlock, threads are not necessarily blocked; they keep executing.

**Solution:** Introduce backoff strategies, randomized retry delays, or better coordination.

---

## 16. Practical Multithreading Best Practices

For enterprise Java and Spring Boot applications:

1. Prefer `ExecutorService` or managed executors instead of creating unlimited threads.
2. Use `Runnable` for tasks without a result and `Callable` for tasks with a result.
3. Use immutable objects where possible to reduce shared mutable state.
4. Keep synchronized sections small.
5. Use `volatile` for visibility requirements, not compound atomic operations.
6. Use atomic classes for simple atomic state updates.
7. Use `ReentrantLock` when advanced locking features are needed.
8. Use `ReadWriteLock` or `StampedLock` only when the workload justifies them.
9. Always release explicit locks in a `finally` block.
10. Handle interruption properly.
11. Avoid blocking operations in high-throughput request-processing threads.
12. Monitor thread pools, queue sizes, task failures, and execution times.
13. Avoid holding locks while performing database queries or remote API calls.
14. Use thread-safe collections when shared concurrent access is required.

### Handling InterruptedException Correctly

Interruption is a cooperative cancellation mechanism. A thread should not silently ignore an interruption request.

```java
public void process() {

    try {

        Thread.sleep(5000);

    } catch (InterruptedException e) {

        Thread.currentThread().interrupt();

        // Perform cleanup or exit the task.
    }
}
```

Restoring the interrupt status is important when the current method cannot propagate `InterruptedException` to its caller.

---

## 17. Interview Questions and Answers

### Q1. What is multithreading?

Multithreading is the ability of a program to execute multiple threads concurrently within the same process. It improves responsiveness, resource utilization, and throughput.

### Q2. What is the difference between concurrency and parallelism?

Concurrency means multiple tasks make progress during overlapping periods. Parallelism means multiple tasks execute simultaneously on different processing units or CPU cores.

### Q3. What is the difference between Runnable and Callable?

`Runnable` defines a task using `run()` and does not return a result. `Callable` defines a task using `call()`, returns a result, and can throw checked exceptions.

### Q4. What happens when we call run() instead of start()?

Calling `run()` directly executes the method on the current thread. Calling `start()` creates a new thread of execution, which eventually invokes `run()`.

### Q5. Can we start the same Thread object twice?

No. Calling `start()` a second time on a thread that has already been started throws `IllegalThreadStateException`.

### Q6. What are the thread lifecycle states in Java?

NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, and TERMINATED.

### Q7. What is synchronization?

Synchronization controls concurrent access to shared resources. It provides mutual exclusion and memory visibility through monitor locks.

### Q8. What is an intrinsic lock?

An intrinsic lock, also known as a monitor lock, is the built-in lock associated with every Java object. The `synchronized` keyword uses it.

### Q9. Is synchronized reentrant?

Yes. A thread that already owns an object's intrinsic lock can acquire the same lock again without blocking itself.

### Q10. What is the difference between synchronized and ReentrantLock?

Both provide mutual exclusion and reentrancy. `ReentrantLock` additionally supports timed acquisition, interruptible acquisition, optional fairness, and multiple condition variables.

### Q11. What is the difference between volatile and synchronized?

`volatile` provides visibility and ordering guarantees for a variable but does not provide mutual exclusion or make compound operations atomic. `synchronized` provides both mutual exclusion and visibility.

### Q12. Is volatile enough for a counter?

No. Operations such as `count++` involve multiple steps. Use `AtomicInteger` or synchronization for thread-safe increments.

### Q13. What is CAS?

CAS stands for Compare-And-Set. It atomically compares a current value with an expected value and updates it only when they match.

### Q14. What is the ABA problem?

The ABA problem occurs when a value changes from A to B and then back to A. A CAS operation may incorrectly assume that the value never changed. Version stamps, such as those provided by `AtomicStampedReference`, can help detect this.

### Q15. What is the difference between AtomicInteger and synchronized?

`AtomicInteger` provides atomic operations on an integer using mechanisms such as CAS. `synchronized` protects a critical section and can coordinate updates involving multiple variables.

### Q16. What is CountDownLatch?

`CountDownLatch` allows one or more threads to wait until a specified number of operations have completed. Its count cannot be reset.

### Q17. What is CyclicBarrier?

`CyclicBarrier` allows a fixed number of threads to wait for each other at a common synchronization point. It can be reused across multiple phases.

### Q18. What is the difference between sleep() and wait()?

`sleep()` pauses the current thread without releasing intrinsic locks. `wait()` releases the monitor of the object on which it is called and waits for notification or interruption.

### Q19. What is deadlock?

Deadlock occurs when threads wait indefinitely for resources or locks held by each other, preventing further progress.

### Q20. Can two synchronized methods execute simultaneously?

It depends on the lock object.

- Two synchronized instance methods on the same object cannot execute simultaneously when both require that object's monitor.
- Synchronized instance methods on different objects can execute simultaneously.
- Static synchronized methods use the class monitor.
- A static synchronized method and an instance synchronized method use different monitors.

### Q21. What is the difference between ReadWriteLock and StampedLock?

`ReadWriteLock` provides separate read and write locks. `StampedLock` additionally supports optimistic reads, which can reduce overhead in suitable read-heavy workloads. `StampedLock` is not reentrant.

### Q22. What is the difference between BLOCKED and WAITING?

- BLOCKED: A thread is waiting to acquire an intrinsic monitor lock.
- WAITING: A thread is waiting indefinitely for another thread's action, such as through `wait()` or `join()` without a timeout.

### Q23. Does wait() release all locks held by a thread?

No. It releases only the monitor lock of the object on which `wait()` is called. Other locks held by the thread remain held.

### Q24. What is thread starvation?

Starvation occurs when a thread cannot obtain CPU time or required resources because other threads repeatedly get priority or access.

### Q25. What is livelock?

Livelock occurs when threads remain active and repeatedly react to each other but fail to make useful progress.

---

## 18. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Thread | Smallest unit of execution within a process |
| Runnable | Task without a return value |
| Callable | Task that returns a value |
| Future | Represents an asynchronous result |
| ExecutorService | Manages and executes tasks using thread pools |
| start() | Starts a new thread |
| run() | Executes task logic |
| synchronized | Provides mutual exclusion and visibility |
| Intrinsic lock | Built-in object monitor |
| ReentrantLock | Explicit, flexible lock |
| ReadWriteLock | Multiple readers or one exclusive writer |
| StampedLock | Supports optimistic reads |
| volatile | Provides visibility and ordering |
| AtomicInteger | Thread-safe integer operations |
| AtomicReference | Thread-safe reference operations |
| CAS | Compare and conditionally update atomically |
| ABA problem | Value changes A → B → A |
| CountDownLatch | Waits for a countdown to reach zero |
| CyclicBarrier | Threads wait for each other at a common point |
| Deadlock | Threads wait indefinitely for each other's locks |
| Starvation | A thread cannot obtain required resources |
| Livelock | Threads remain active without useful progress |

### Most Important Comparisons for Interviews

1. Runnable vs Callable.
2. start() vs run().
3. sleep() vs wait().
4. synchronized vs ReentrantLock.
5. volatile vs synchronized.
6. AtomicInteger vs synchronized.
7. CAS vs traditional locking.
8. ReadWriteLock vs StampedLock.
9. CountDownLatch vs CyclicBarrier.
10. Deadlock vs Starvation vs Livelock.

### Final Takeaway

Java concurrency is primarily about safely coordinating multiple threads that access shared resources.

For practical application development, understand these principles:

- Use executors to manage task execution.
- Use synchronization or locks to protect shared mutable state.
- Use `volatile` for visibility requirements.
- Use atomic classes for simple atomic updates.
- Use coordination utilities such as `CountDownLatch` and `CyclicBarrier` when multiple threads must work together.
- Understand race conditions, deadlocks, starvation, and livelocks before designing concurrent systems.

# 2.9 Advanced Multithreading and Concurrency

## 1. Semaphore

A **Semaphore** is a synchronization mechanism that controls access to a shared resource by maintaining a counter called permits.

It is available in `java.util.concurrent`.

Unlike a lock, which typically allows one thread at a time to enter a critical section, a semaphore can allow a configured number of threads to access a resource simultaneously.

### Types of Semaphore

**1. Counting Semaphore**

- Maintains multiple permits.
- Allows a fixed number of threads to access a resource concurrently.
- Example: Allowing five concurrent database operations.

**2. Binary Semaphore**

- Maintains one permit.
- Allows only one thread at a time to acquire the permit.
- Can be used for simple access coordination.

### Important Methods

| Method | Description |
|---|---|
| `acquire()` | Acquires a permit; waits if none are available |
| `release()` | Releases a permit |
| `tryAcquire()` | Attempts to acquire a permit without waiting |
| `availablePermits()` | Returns the available permit count |
| `acquire(n)` | Acquires multiple permits |
| `release(n)` | Releases multiple permits |

### Example: Limiting Concurrent Access

```java
import java.util.concurrent.Semaphore;

class DatabaseConnectionPool {

    private final Semaphore semaphore =
        new Semaphore(3);

    public void connect() {

        try {
            semaphore.acquire();

            System.out.println(
                Thread.currentThread().getName() +
                " acquired database access"
            );

            Thread.sleep(2000);

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

        } finally {

            // Release only if a permit was acquired.
            // See the safer implementation below.
        }
    }
}
```

A safer implementation tracks successful acquisition:

```java
import java.util.concurrent.Semaphore;

class DatabaseConnectionPool {

    private final Semaphore semaphore =
        new Semaphore(3);

    public void connect() {

        boolean acquired = false;

        try {

            semaphore.acquire();
            acquired = true;

            System.out.println(
                Thread.currentThread().getName() +
                " acquired database access"
            );

            Thread.sleep(2000);

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

        } finally {

            if (acquired) {
                semaphore.release();
            }
        }
    }
}
```

Only three threads can hold permits simultaneously.

### Fair vs Non-Fair Semaphore

```java
Semaphore fairSemaphore = new Semaphore(3, true);

Semaphore nonFairSemaphore = new Semaphore(3, false);
```

- Fair semaphore: Attempts to grant permits in FIFO order to waiting threads.
- Non-fair semaphore: Does not guarantee FIFO acquisition and may offer better throughput.

### Real-World Use Cases

- Limiting concurrent database connections.
- Restricting calls to external APIs.
- Controlling access to a limited number of resources.
- Implementing request throttling.
- Limiting concurrent file-processing operations.

### Semaphore vs Lock

| Feature | Semaphore | Lock |
|---|---|---|
| Access control | Permit-based | Ownership-based |
| Concurrent access | Can allow multiple threads | Usually one owner at a time |
| Release | Any thread can release a permit | Normally the owning thread releases the lock |
| Use case | Resource capacity control | Mutual exclusion |
| Reentrant | No inherent reentrancy | Depends on implementation |

**Interview point:** A semaphore is useful when the requirement is to limit the number of concurrent operations rather than protect a critical section exclusively.

---

## 2. BlockingQueue

`BlockingQueue` is a thread-safe queue provided by `java.util.concurrent`.

It supports operations that wait when the queue is full or empty.

It is commonly used to implement the **Producer-Consumer Pattern**.

### Producer-Consumer Pattern

- Producer creates tasks or data and puts them into a queue.
- Consumer retrieves tasks or data from the queue.
- The queue coordinates access between producers and consumers.
- Producers can wait when the queue is full.
- Consumers can wait when the queue is empty.

### Common BlockingQueue Implementations

| Implementation | Description |
|---|---|
| `ArrayBlockingQueue` | Bounded queue backed by an array |
| `LinkedBlockingQueue` | Optionally bounded queue backed by linked nodes |
| `PriorityBlockingQueue` | Unbounded priority-based blocking queue |
| `DelayQueue` | Elements become available only after their delay expires |
| `SynchronousQueue` | Direct handoff; does not store elements |
| `LinkedTransferQueue` | Supports transfer operations between producers and consumers |

### Important Methods

| Method | Behavior when unavailable |
|---|---|
| `add(element)` | Throws exception if the queue is full |
| `offer(element)` | Returns `false` if the queue is full |
| `put(element)` | Waits until space is available |
| `take()` | Waits until an element is available |
| `poll()` | Returns `null` if the queue is empty |
| `poll(timeout, unit)` | Waits for a limited time |
| `remainingCapacity()` | Returns the remaining capacity |

### Example: Producer-Consumer

```java
import java.util.concurrent.*;

public class ProducerConsumerExample {

    public static void main(String[] args) {

        BlockingQueue<Integer> queue =
            new ArrayBlockingQueue<>(5);

        // Producer
        Runnable producer = () -> {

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
        };

        // Consumer
        Runnable consumer = () -> {

            try {

                while (true) {

                    Integer value = queue.take();

                    System.out.println(
                        "Consumed: " + value
                    );
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };

        new Thread(producer).start();
        new Thread(consumer).start();
    }
}
```

This is a basic demonstration. In a real application, consumers need a shutdown mechanism, such as interruption, a poison-pill message, or another lifecycle signal.

### ArrayBlockingQueue vs LinkedBlockingQueue

| Feature | ArrayBlockingQueue | LinkedBlockingQueue |
|---|---|---|
| Internal structure | Array | Linked nodes |
| Capacity | Always bounded | Optionally bounded |
| Memory allocation | Fixed array allocated at construction | Nodes allocated as elements are added |
| Memory overhead | Generally lower per element | Higher due to node objects |
| Use case | Predictable bounded buffering | Flexible producer-consumer workloads |

### Real-World Use Cases

- Background job processing.
- Order processing systems.
- Log-processing pipelines.
- Event-driven applications.
- Asynchronous task execution.
- Message buffering between services or components.

**Important:** A bounded queue helps apply backpressure. It prevents producers from creating unlimited pending work and consuming excessive memory.

---

## 3. ExecutorService

`ExecutorService` is an abstraction for managing and executing asynchronous tasks.

It separates task submission from thread creation and thread management.

Instead of manually creating threads, applications submit tasks to an executor.

### Why ExecutorService?

Without an executor:

```java
new Thread(() -> {
    System.out.println("Task executed");
}).start();
```

Creating a new thread for every task can cause:

- High thread creation overhead.
- Excessive memory consumption.
- Too many context switches.
- Poor resource management.
- Difficult lifecycle management.

Using `ExecutorService`:

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args) {

        ExecutorService executor =
            Executors.newFixedThreadPool(3);

        executor.submit(() -> {
            System.out.println("Task executed");
        });

        executor.shutdown();
    }
}
```

### Common ExecutorService Factory Methods

| Method | Description |
|---|---|
| `newFixedThreadPool(n)` | Creates a pool with a fixed number of worker threads |
| `newSingleThreadExecutor()` | Creates an executor with one worker thread |
| `newCachedThreadPool()` | Creates threads as needed and reuses idle threads |
| `newScheduledThreadPool(n)` | Supports delayed and periodic task execution |
| `newWorkStealingPool()` | Uses work-stealing execution, typically with ForkJoinPool |

**Important:** Some factory methods use unbounded queues or potentially unbounded thread growth. Choose them carefully in production systems.

### Important Methods

| Method | Description |
|---|---|
| `execute(Runnable)` | Submits a task without returning a result |
| `submit(Runnable)` | Submits a task and returns a Future |
| `submit(Callable)` | Submits a task and returns a Future containing its result |
| `invokeAll()` | Executes a collection of tasks and waits for completion |
| `invokeAny()` | Returns the result of one successfully completed task |
| `shutdown()` | Stops accepting new tasks but allows submitted tasks to finish |
| `shutdownNow()` | Attempts to stop running tasks and returns tasks that never started |
| `awaitTermination()` | Waits for executor termination |

### execute() vs submit()

| Feature | execute() | submit() |
|---|---|---|
| Parameter | Runnable | Runnable or Callable |
| Return value | void | Future |
| Result retrieval | No | Possible through Future |
| Exception handling | Uncaught task exceptions reach the worker's uncaught exception handling | Exceptions are captured in Future and observed through `get()` |
| Use case | Fire-and-forget task execution | Task execution with completion tracking |

### Graceful Shutdown

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        ExecutorService executor =
            Executors.newFixedThreadPool(3);

        try {

            for (int i = 1; i <= 5; i++) {

                int taskId = i;

                executor.submit(() -> {
                    System.out.println(
                        "Processing task " + taskId
                    );
                });
            }

        } finally {

            executor.shutdown();

            if (!executor.awaitTermination(
                    10, TimeUnit.SECONDS)) {

                executor.shutdownNow();

                if (!executor.awaitTermination(
                        10, TimeUnit.SECONDS)) {

                    System.err.println(
                        "Executor did not terminate"
                    );
                }
            }
        }
    }
}
```

### Important Shutdown Concepts

- `shutdown()` does not immediately terminate running tasks.
- `shutdownNow()` requests interruption of running tasks.
- Tasks must cooperate with interruption to stop properly.
- `awaitTermination()` waits for the executor to terminate.

### Real-World Use Cases

- Processing multiple API requests.
- Sending notifications asynchronously.
- Background file processing.
- Running independent database operations.
- Generating reports.
- Scheduled background jobs.

---

## 4. ThreadPoolExecutor

`ThreadPoolExecutor` is the primary configurable implementation of `ExecutorService`.

It provides detailed control over thread creation, task queuing, maximum thread count, idle timeout, and rejection policies.

### ThreadPoolExecutor Architecture

A typical ThreadPoolExecutor contains:

1. Core threads.
2. Maximum threads.
3. Work queue.
4. Thread factory.
5. Rejection handler.
6. Keep-alive time.

### How Task Submission Works

When a new task is submitted:

1. If the number of running workers is below `corePoolSize`, the executor generally creates a new worker.
2. Otherwise, it attempts to place the task in the work queue.
3. If the queue is full, it may create another worker up to `maximumPoolSize`.
4. If the queue is full and the maximum number of workers has been reached, the rejection handler is invoked.

**Important:** With an unbounded queue, the executor generally does not grow beyond its core pool size because submitted tasks can continue to enter the queue.

### ThreadPoolExecutor Constructor

```java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        2,                      // Core pool size
        5,                      // Maximum pool size
        60,                     // Keep-alive time
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100)
    );
```

### Complete Example

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args) {

        ThreadPoolExecutor executor =
            new ThreadPoolExecutor(
                2,
                5,
                60,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(3),
                Executors.defaultThreadFactory(),
                new ThreadPoolExecutor.AbortPolicy()
            );

        for (int i = 1; i <= 10; i++) {

            int taskId = i;

            try {

                executor.execute(() -> {

                    System.out.println(
                        "Task " + taskId +
                        " executed by " +
                        Thread.currentThread().getName()
                    );

                });

            } catch (RejectedExecutionException e) {

                System.out.println(
                    "Task rejected: " + taskId
                );
            }
        }

        executor.shutdown();
    }
}
```

Because execution timing varies, the exact tasks accepted or rejected can depend on how quickly workers complete tasks.

### Important Configuration Parameters

| Parameter | Description |
|---|---|
| `corePoolSize` | Number of core worker threads |
| `maximumPoolSize` | Maximum number of worker threads |
| `keepAliveTime` | Idle time after which excess threads can terminate |
| `workQueue` | Queue used to hold pending tasks |
| `threadFactory` | Creates worker threads |
| `handler` | Defines what happens when a task cannot be accepted |

### Rejection Policies

When the executor cannot accept another task, it uses a rejection policy.

| Policy | Behavior |
|---|---|
| `AbortPolicy` | Throws `RejectedExecutionException` |
| `CallerRunsPolicy` | Executes the task in the submitting thread, unless the executor is shut down |
| `DiscardPolicy` | Silently discards the rejected task |
| `DiscardOldestPolicy` | Discards the oldest queued task and retries submission, unless the executor is shut down |

### Choosing a Rejection Policy

- `AbortPolicy`: Useful when rejection must be visible and handled explicitly.
- `CallerRunsPolicy`: Can apply backpressure by slowing down the submitting thread.
- `DiscardPolicy`: Suitable only when losing tasks is acceptable.
- `DiscardOldestPolicy`: Suitable only when dropping older queued tasks is acceptable.

For financial transactions, order processing, or critical business operations, silently discarding tasks is generally dangerous.

### Monitoring ThreadPoolExecutor

```java
System.out.println(executor.getPoolSize());
System.out.println(executor.getActiveCount());
System.out.println(executor.getQueue().size());
System.out.println(executor.getCompletedTaskCount());
System.out.println(executor.getTaskCount());
```

These metrics help identify:

- Thread pool saturation.
- Queue buildup.
- Slow tasks.
- Insufficient worker capacity.
- Excessive task submission.

---

## 5. CompletableFuture

`CompletableFuture` was introduced in Java 8.

It represents a future result that can be completed explicitly and supports asynchronous task execution and composition.

Unlike a basic `Future`, it provides operations for chaining, combining, handling errors, and coordinating asynchronous computations.

### Why CompletableFuture?

Traditional Future:

```java
ExecutorService executor =
    Executors.newSingleThreadExecutor();

Future<String> future =
    executor.submit(() -> "User Data");

String result = future.get();

executor.shutdown();
```

The `get()` method blocks until the result is available.

With CompletableFuture, operations can be chained without manually blocking after each stage.

### Creating CompletableFuture

**1. runAsync()**

Executes a task asynchronously without returning a result.

```java
CompletableFuture<Void> future =
    CompletableFuture.runAsync(() -> {
        System.out.println("Processing task");
    });
```

**2. supplyAsync()**

Executes a task asynchronously and returns a result.

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        return "User details";
    });
```

### thenApply()

Transforms the result of a previous computation.

```java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 100)
        .thenApply(value -> value * 2);

System.out.println(future.join()); // 200
```

### thenAccept()

Consumes the result without returning another result.

```java
CompletableFuture.supplyAsync(() -> "Order Created")
    .thenAccept(result ->
        System.out.println(result)
    );
```

### thenRun()

Executes another action after completion without receiving the previous result.

```java
CompletableFuture.supplyAsync(() -> "Payment Success")
    .thenRun(() ->
        System.out.println("Sending notification")
    );
```

### thenCompose()

Used when the next asynchronous operation depends on the previous result.

It flattens nested CompletableFuture results.

```java
CompletableFuture<String> userFuture =
    CompletableFuture.supplyAsync(() -> "USER-101");

CompletableFuture<String> result =
    userFuture.thenCompose(userId ->
        CompletableFuture.supplyAsync(() ->
            "Orders for " + userId
        )
    );

System.out.println(result.join());
```

### thenCombine()

Combines two independent CompletableFuture results.

```java
CompletableFuture<Integer> priceFuture =
    CompletableFuture.supplyAsync(() -> 1000);

CompletableFuture<Integer> taxFuture =
    CompletableFuture.supplyAsync(() -> 180);

CompletableFuture<Integer> totalFuture =
    priceFuture.thenCombine(
        taxFuture,
        Integer::sum
    );

System.out.println(totalFuture.join()); // 1180
```

### allOf()

Waits until all supplied futures complete.

```java
CompletableFuture<String> user =
    CompletableFuture.supplyAsync(() -> "User Data");

CompletableFuture<String> orders =
    CompletableFuture.supplyAsync(() -> "Order Data");

CompletableFuture<String> payments =
    CompletableFuture.supplyAsync(() -> "Payment Data");

CompletableFuture<Void> all =
    CompletableFuture.allOf(user, orders, payments);

all.join();

System.out.println(user.join());
System.out.println(orders.join());
System.out.println(payments.join());
```

`allOf()` returns `CompletableFuture<Void>`. Retrieve individual results from the original futures after completion.

### anyOf()

Completes when any one of the supplied futures completes.

```java
CompletableFuture<String> service1 =
    CompletableFuture.supplyAsync(() -> "Response 1");

CompletableFuture<String> service2 =
    CompletableFuture.supplyAsync(() -> "Response 2");

CompletableFuture<Object> result =
    CompletableFuture.anyOf(service1, service2);

System.out.println(result.join());
```

### Exception Handling

**1. exceptionally()**

Provides a fallback result when the previous stage completes exceptionally.

```java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> {

        if (true) {
            throw new RuntimeException("Service failed");
        }

        return 100;

    }).exceptionally(ex -> {
        System.out.println(ex.getMessage());
        return 0;
    });

System.out.println(future.join());
```

**2. handle()**

Processes both successful and failed outcomes.

```java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 100)
        .handle((result, exception) -> {

            if (exception != null) {
                return 0;
            }

            return result * 2;
        });
```

**3. whenComplete()**

Observes completion or failure without replacing the original result.

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Success")
        .whenComplete((result, exception) -> {

            if (exception != null) {
                System.out.println("Failed");
            } else {
                System.out.println("Completed: " + result);
            }
        });
```

### thenApply() vs thenCompose() vs thenCombine()

| Method | Purpose |
|---|---|
| `thenApply()` | Transforms a result |
| `thenCompose()` | Chains dependent asynchronous operations |
| `thenCombine()` | Combines two independent asynchronous results |

### thenApply() vs thenApplyAsync()

| Method | Behavior |
|---|---|
| `thenApply()` | May execute in the thread completing the previous stage or another thread performing completion |
| `thenApplyAsync()` | Schedules execution asynchronously using the default or specified executor |

Example with a custom executor:

```java
ExecutorService executor =
    Executors.newFixedThreadPool(5);

CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> "User",
        executor
    ).thenApplyAsync(
        name -> "Hello " + name,
        executor
    );
```

### join() vs get()

| Feature | join() | get() |
|---|---|---|
| Return value | Result | Result |
| Blocking | Yes, if incomplete | Yes, if incomplete |
| Checked exception | No | Yes |
| Failure handling | `CompletionException` | `ExecutionException` |
| Timeout support | No direct timeout overload | Supports timed `get()` |

### Real-World Example: Parallel API Calls

Consider a dashboard requiring data from three services:

- Customer service.
- Order service.
- Payment service.

These calls are independent and can execute concurrently.

```java
import java.util.concurrent.*;

public class DashboardService {

    public String getCustomer() {
        return "Customer Details";
    }

    public String getOrders() {
        return "Order Details";
    }

    public String getPayments() {
        return "Payment Details";
    }

    public String getDashboard() {

        ExecutorService executor =
            Executors.newFixedThreadPool(3);

        try {

            CompletableFuture<String> customer =
                CompletableFuture.supplyAsync(
                    this::getCustomer,
                    executor
                );

            CompletableFuture<String> orders =
                CompletableFuture.supplyAsync(
                    this::getOrders,
                    executor
                );

            CompletableFuture<String> payments =
                CompletableFuture.supplyAsync(
                    this::getPayments,
                    executor
                );

            return customer.thenCombine(
                orders,
                (c, o) -> c + " | " + o
            ).thenCombine(
                payments,
                (result, p) -> result + " | " + p
            ).join();

        } finally {
            executor.shutdown();
        }
    }
}
```

In production, the executor should normally be a managed, reusable application-level component rather than created and shut down for every dashboard request.

### CompletableFuture Best Practices

- Use a dedicated executor for blocking I/O operations.
- Avoid calling `get()` or `join()` unnecessarily inside asynchronous pipelines.
- Handle exceptions explicitly.
- Use timeouts where appropriate.
- Avoid sharing mutable state between asynchronous tasks.
- Use `thenCompose()` for dependent asynchronous operations.
- Use `thenCombine()` for independent operations.
- Monitor task execution and executor saturation.

---

## 6. ForkJoinPool

`ForkJoinPool` is a specialized executor designed for parallel task execution using the **work-stealing algorithm**.

It is particularly useful for divide-and-conquer workloads.

### What Is Work Stealing?

In a ForkJoinPool:

- Each worker maintains a deque of tasks.
- A worker processes tasks from its own queue.
- If a worker becomes idle, it can steal tasks from another worker.
- This improves CPU utilization when tasks are unevenly distributed.

### Fork and Join

**Fork:** Splits a task into smaller independent tasks and schedules them for execution.

**Join:** Waits for a subtask to complete and retrieves its result.

### Example: RecursiveTask

`RecursiveTask` returns a result.

```java
import java.util.concurrent.*;

class SumTask extends RecursiveTask<Long> {

    private final long[] numbers;
    private final int start;
    private final int end;

    public SumTask(
            long[] numbers,
            int start,
            int end) {

        this.numbers = numbers;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {

        if (end - start <= 2) {

            long sum = 0;

            for (int i = start; i < end; i++) {
                sum += numbers[i];
            }

            return sum;
        }

        int middle = (start + end) / 2;

        SumTask left =
            new SumTask(numbers, start, middle);

        SumTask right =
            new SumTask(numbers, middle, end);

        left.fork();

        Long rightResult = right.compute();

        Long leftResult = left.join();

        return leftResult + rightResult;
    }
}

public class Main {

    public static void main(String[] args) {

        long[] numbers = {
            1, 2, 3, 4, 5, 6, 7, 8
        };

        ForkJoinPool pool =
            new ForkJoinPool();

        Long result = pool.invoke(
            new SumTask(numbers, 0, numbers.length)
        );

        System.out.println(result); // 36

        pool.shutdown();
    }
}
```

### RecursiveTask vs RecursiveAction

| Feature | RecursiveTask | RecursiveAction |
|---|---|---|
| Result | Returns a result | No result |
| Method | `compute()` | `compute()` |
| Use case | Parallel calculations | Parallel operations without a return value |

### Common Methods

- `fork()`: Schedules a task asynchronously.
- `join()`: Waits for a task and obtains its result.
- `invoke()`: Executes a task and waits for completion.
- `invokeAll()`: Executes multiple tasks.
- `getPoolSize()`: Returns the pool size.
- `getActiveThreadCount()`: Returns the approximate active thread count.

### ForkJoinPool and Parallel Streams

Java parallel streams commonly use the common ForkJoinPool.

```java
List<Integer> numbers =
    List.of(1, 2, 3, 4, 5);

int result = numbers.parallelStream()
    .mapToInt(Integer::intValue)
    .sum();
```

### Important Considerations

- Best suited to CPU-intensive divide-and-conquer tasks.
- Avoid blocking I/O inside ForkJoinPool workers.
- Use a suitable threshold to avoid creating too many tiny tasks.
- Parallel execution has scheduling and coordination overhead.
- Parallelism does not guarantee faster execution.

---

## 7. Virtual Threads (Java 21)

Virtual threads became a final feature in Java 21.

They are lightweight threads managed by the Java runtime rather than directly mapping every Java thread to a dedicated operating-system thread.

Traditional Java threads are commonly called platform threads.

### Platform Threads vs Virtual Threads

| Feature | Platform Threads | Virtual Threads |
|---|---|---|
| Management | Primarily OS-backed | Managed by JVM |
| Resource cost | Relatively higher | Much lower per thread |
| Scalability | Limited by OS resources | Supports very large numbers of concurrent threads |
| Best suited for | CPU-intensive work and general tasks | High-concurrency blocking I/O workloads |
| Scheduling | OS thread scheduler | JVM virtual-thread scheduler |
| Programming model | Thread-per-task possible but expensive at scale | Enables practical thread-per-task programming |

### Creating a Virtual Thread

```java
public class Main {

    public static void main(String[] args) {

        Thread thread = Thread.ofVirtual().start(() -> {

            System.out.println(
                "Running on virtual thread: " +
                Thread.currentThread()
            );

        });
    }
}
```

### Using Thread.startVirtualThread()

```java
Thread.startVirtualThread(() -> {
    System.out.println("Virtual thread executing");
});
```

### Using Virtual Thread Executor

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args) {

        try (ExecutorService executor =
                 Executors.newVirtualThreadPerTaskExecutor()) {

            for (int i = 1; i <= 1000; i++) {

                int taskId = i;

                executor.submit(() -> {

                    System.out.println(
                        "Processing task " + taskId
                    );

                    Thread.sleep(1000);

                    return taskId;
                });
            }
        }
    }
}
```

The try-with-resources block closes the executor and waits for its submitted tasks to complete.

### Why Virtual Threads?

Suppose a Spring Boot application receives thousands of requests.

Many requests spend time waiting for:

- Database responses.
- REST API responses.
- File operations.
- Network communication.

With traditional thread-per-request processing, a large number of blocked platform threads can consume significant resources.

Virtual threads make it practical to support a large number of concurrent blocking tasks with a much lower thread-management cost.

### Virtual Threads Are Not Faster CPU Threads

Virtual threads primarily improve scalability for workloads that spend significant time waiting.

They do not make CPU-intensive operations execute faster.

For CPU-bound work, the number of concurrently executing tasks is still limited by available CPU cores.

### Virtual Thread Pinning

A virtual thread is pinned to its carrier platform thread when it cannot unmount during certain operations.

A notable example is blocking while holding a monitor acquired through `synchronized` in situations where the JVM cannot unmount the virtual thread.

This can reduce scalability.

Modern JDK versions have improved virtual-thread behavior, so older guidance about every synchronized block causing pinning should not be applied universally.

For diagnosis, use JFR and virtual-thread-related diagnostics.

### Important Virtual Thread Guidelines

- Do not pool virtual threads just to limit their number.
- Use semaphores or other resource controls to limit access to scarce resources.
- Avoid CPU-heavy work on virtual threads when a dedicated CPU executor is more appropriate.
- Use timeouts for external calls.
- Avoid unbounded resource usage even though virtual threads are lightweight.
- Use thread-local variables carefully because large numbers of virtual threads can increase memory consumption when each holds substantial thread-local state.

### Virtual Threads in Spring Boot

Spring Boot applications can use virtual threads when running on a compatible Java version and with the appropriate configuration.

For Spring Boot versions that support this property:

```properties
spring.threads.virtual.enabled=true
```

Verify compatibility with the Spring Boot version, server implementation, and libraries being used.

---

## 8. Structured Concurrency Concepts

Structured concurrency is a programming model for managing related concurrent tasks as one logical unit.

The central idea is that child tasks should have a well-defined lifetime within the scope that starts them.

Instead of launching unrelated asynchronous tasks and managing them independently, structured concurrency organizes them into a parent-child relationship.

### Problem with Unstructured Concurrency

Consider a service that starts multiple asynchronous tasks:

```java
Future<String> userFuture =
    executor.submit(() -> getUser());

Future<String> orderFuture =
    executor.submit(() -> getOrders());

Future<String> paymentFuture =
    executor.submit(() -> getPayments());
```

The caller must manually coordinate:

- Waiting for all tasks.
- Handling failures.
- Cancelling unfinished tasks.
- Managing task lifetimes.
- Ensuring cleanup.

This becomes difficult as application complexity increases.

### Structured Concurrency Approach

Conceptually:

```text
Parent Request
    |
    +-- User Service Task
    |
    +-- Order Service Task
    |
    +-- Payment Service Task
    |
    +-- Wait for required results
    |
    +-- Handle failures and cancellation
    |
Return Combined Response
```

The parent operation controls the lifetime and completion of its child tasks.

### Important Concepts

**1. Task Scope**

A scope represents the lifetime of related concurrent tasks.

**2. Child Tasks**

Tasks started inside a scope are associated with the parent operation.

**3. Failure Propagation**

A failure in one child task can trigger cancellation of other tasks, depending on the chosen concurrency policy.

**4. Cancellation**

When the parent operation is cancelled or fails, unfinished child tasks can be cancelled.

**5. Joining**

The parent waits for the child tasks to complete before leaving the scope.

### Java Structured Concurrency

Structured concurrency has been developed through preview APIs in recent Java releases.

In Java 21, it was introduced as a preview feature through `StructuredTaskScope`.

Its API has evolved across JDK releases, so preview code must match the exact Java version.

A simplified Java 21-style example:

```java
// Java 21 preview API concept.
// Requires preview features enabled.

import java.util.concurrent.StructuredTaskScope;

public class DashboardService {

    public static void main(String[] args)
            throws Exception {

        try (var scope =
                 new StructuredTaskScope.ShutdownOnFailure()) {

            var userTask =
                scope.fork(() -> getUser());

            var orderTask =
                scope.fork(() -> getOrders());

            scope.join();

            scope.throwIfFailed();

            String user = userTask.get();
            String orders = orderTask.get();

            System.out.println(user);
            System.out.println(orders);
        }
    }

    static String getUser() {
        return "User Details";
    }

    static String getOrders() {
        return "Order Details";
    }
}
```

This example illustrates the Java 21 preview API style, not a promise that the same API is unchanged in newer JDK releases.

### Structured Concurrency vs CompletableFuture

| Feature | Structured Concurrency | CompletableFuture |
|---|---|---|
| Programming model | Parent-child task scopes | Asynchronous completion stages |
| Task lifetime | Scope-based | Explicitly managed stages |
| Failure handling | Scope policies | Exception-handling stages |
| Cancellation | Coordinated through scope | Requires explicit propagation and cancellation design |
| Composition | Task scopes and joins | Chaining and combining futures |
| Main goal | Clear task lifetime and ownership | Asynchronous composition |

### Benefits

- Easier task lifecycle management.
- Better cancellation handling.
- Clearer error propagation.
- Improved readability for concurrent request processing.
- Easier reasoning about related tasks.

---

## 9. Deadlock Detection and Prevention

A **deadlock** occurs when two or more threads wait indefinitely for resources held by one another.

No involved thread can make progress.

### Example of Deadlock

```java
public class DeadlockExample {

    private static final Object LOCK_A = new Object();
    private static final Object LOCK_B = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            synchronized (LOCK_A) {

                System.out.println("Thread 1 acquired A");

                synchronized (LOCK_B) {
                    System.out.println("Thread 1 acquired B");
                }
            }
        });

        Thread t2 = new Thread(() -> {

            synchronized (LOCK_B) {

                System.out.println("Thread 2 acquired B");

                synchronized (LOCK_A) {
                    System.out.println("Thread 2 acquired A");
                }
            }
        });

        t1.start();
        t2.start();
    }
}
```

The program may deadlock if the threads acquire their first locks in opposite order.

### Four Necessary Conditions for Deadlock

Deadlock can occur when all four Coffman conditions exist:

**1. Mutual Exclusion**

At least one resource can be held by only one thread at a time.

**2. Hold and Wait**

A thread holds one resource while waiting for another.

**3. No Preemption**

A resource cannot be forcibly taken away from its owner.

**4. Circular Wait**

A circular chain exists in which each thread waits for a resource held by the next thread.

### Deadlock Prevention

**1. Maintain Consistent Lock Ordering**

Always acquire locks in the same order.

```java
synchronized (LOCK_A) {

    synchronized (LOCK_B) {
        // Critical section
    }
}
```

All threads should follow this same lock order.

**2. Use tryLock() with Timeout**

```java
import java.util.concurrent.TimeUnit;
import java.util.concurrent.locks.ReentrantLock;

class ResourceManager {

    private final ReentrantLock lockA =
        new ReentrantLock();

    private final ReentrantLock lockB =
        new ReentrantLock();

    public void process() throws InterruptedException {

        boolean acquiredA = false;
        boolean acquiredB = false;

        try {

            acquiredA =
                lockA.tryLock(2, TimeUnit.SECONDS);

            if (!acquiredA) {
                return;
            }

            acquiredB =
                lockB.tryLock(2, TimeUnit.SECONDS);

            if (!acquiredB) {
                return;
            }

            System.out.println("Processing resources");

        } finally {

            if (acquiredB) {
                lockB.unlock();
            }

            if (acquiredA) {
                lockA.unlock();
            }
        }
    }
}
```

Timed acquisition prevents indefinite waiting in this example. It does not automatically solve every possible deadlock or guarantee that tasks will eventually succeed.

**3. Minimize Lock Scope**

Keep critical sections short.

**4. Avoid Nested Locks**

Where possible, design operations to require only one lock at a time.

**5. Avoid External Calls While Holding Locks**

Database queries and remote API calls can take unpredictable amounts of time.

### Deadlock Detection

Java provides tools to identify thread deadlocks.

**1. Thread Dump**

A thread dump shows:

- Thread names.
- Thread states.
- Stack traces.
- Locks held.
- Locks being waited for.

Useful command:

```bash
jcmd <pid> Thread.print
```

Another option:

```bash
jstack <pid>
```

**2. VisualVM**

VisualVM can inspect:

- Thread states.
- Thread activity.
- Thread dumps.
- Potential deadlocks.

**3. Java Mission Control and JFR**

Java Flight Recorder and Java Mission Control help investigate:

- Thread contention.
- Lock waits.
- Thread activity.
- Application performance.

**4. ThreadMXBean**

Java provides `ThreadMXBean` for programmatic deadlock detection.

```java
import java.lang.management.ManagementFactory;
import java.lang.management.ThreadMXBean;

public class DeadlockDetector {

    public static void main(String[] args) {

        ThreadMXBean bean =
            ManagementFactory.getThreadMXBean();

        long[] deadlockedThreads =
            bean.findDeadlockedThreads();

        if (deadlockedThreads != null) {

            System.out.println("Deadlock detected");

            for (long id : deadlockedThreads) {
                System.out.println(
                    "Deadlocked thread ID: " + id
                );
            }

        } else {
            System.out.println("No deadlock detected");
        }
    }
}
```

`findDeadlockedThreads()` can detect cycles involving object monitors and ownable synchronizers.

### Deadlock vs Livelock vs Starvation

| Problem | Description |
|---|---|
| Deadlock | Threads wait indefinitely for each other's resources |
| Livelock | Threads remain active but make no useful progress |
| Starvation | A thread repeatedly fails to obtain required resources |

---

## 10. Thread Starvation

Thread starvation occurs when a thread cannot obtain sufficient CPU time, locks, or other resources to make progress.

Unlike deadlock, other threads may continue executing normally.

### Common Causes

**1. Unfair Locking**

A thread repeatedly acquires a lock before other waiting threads get an opportunity.

**2. Priority Scheduling**

Higher-priority threads may repeatedly receive CPU time while lower-priority threads make little progress.

**3. Long-Running Tasks**

A few long-running tasks can occupy all workers in a small thread pool.

**4. Thread Pool Exhaustion**

All worker threads are occupied by tasks that cannot complete, preventing new tasks from running.

### Example: Thread Pool Starvation

```java
import java.util.concurrent.*;

public class StarvationExample {

    public static void main(String[] args) {

        ExecutorService executor =
            Executors.newFixedThreadPool(2);

        CountDownLatch latch =
            new CountDownLatch(1);

        for (int i = 1; i <= 2; i++) {

            executor.submit(() -> {

                try {
                    latch.await();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
        }

        // These tasks cannot start while both workers are blocked.
        executor.submit(() ->
            System.out.println("This task is waiting")
        );

        executor.shutdown();
    }
}
```

Both worker threads are blocked waiting for the latch. The third task remains queued because no worker is available.

This is an example of thread pool starvation.

### Prevention

- Use appropriate thread pool sizes.
- Avoid blocking tasks in pools dedicated to unrelated work.
- Separate CPU-bound and blocking I/O workloads.
- Use timeouts for blocking operations.
- Avoid holding locks for long periods.
- Use fair locks where fairness is an actual requirement.
- Monitor active threads and queue length.
- Ensure tasks can be cancelled or interrupted when appropriate.

### Thread Starvation vs Deadlock

| Feature | Starvation | Deadlock |
|---|---|---|
| Progress | Some threads continue | Involved threads cannot progress |
| Cause | Resource unfairness or exhaustion | Circular resource dependency |
| Detection | Thread and pool monitoring | Thread dumps and deadlock detection |
| Prevention | Fairness and resource management | Lock ordering and avoiding circular waits |

---

## 11. Thread Pool Sizing

Thread pool sizing means choosing the appropriate number of worker threads for a workload.

The correct size depends on:

- Number of available CPU cores.
- Whether tasks are CPU-bound or I/O-bound.
- Average CPU execution time.
- Average waiting time.
- Memory consumption per thread.
- External resource limits.
- Expected request volume.
- Queue capacity and acceptable latency.

### 1. CPU-Bound Tasks

CPU-bound tasks spend most of their time performing calculations.

Examples:

- Image processing.
- Data transformations.
- Mathematical calculations.
- Compression.
- CPU-intensive encryption.

For CPU-bound workloads, a useful starting point is:

\[
N_{threads} \approx N_{CPU}
\]

Where:

- \(N_{threads}\) = number of worker threads.
- \(N_{CPU}\) = number of available CPU cores.

Sometimes a small number of additional threads may help, but too many usually increase context-switching overhead.

### 2. I/O-Bound Tasks

I/O-bound tasks spend much of their time waiting.

Examples:

- Database queries.
- REST API calls.
- File operations.
- Network communication.
- External service requests.

A commonly used estimation formula is:

\[
N_{threads} =
N_{CPU} \times U_{CPU} \times
\left(1 + \frac{W}{C}\right)
\]

Where:

- \(N_{CPU}\) = available CPU cores.
- \(U_{CPU}\) = target CPU utilization between 0 and 1.
- \(W\) = average waiting time.
- \(C\) = average CPU execution time.

### Example Calculation

Assume:

- CPU cores = 8.
- Target CPU utilization = 0.8.
- Average waiting time = 900 ms.
- Average CPU execution time = 100 ms.

\[
N_{threads} =
8 \times 0.8 \times
\left(1 + \frac{900}{100}\right)
\]

\[
= 6.4 \times 10
\]

\[
= 64
\]

The estimated starting point is approximately 64 threads.

**Important:** This is a theoretical sizing estimate, not a universal production recommendation. Actual pool size must be validated through load testing and monitoring.

### 3. Queue Capacity

Thread pool performance depends on queue capacity as well as thread count.

An unbounded queue can lead to:

- Excessive memory usage.
- Growing task wait times.
- Increased response latency.
- Delayed failure detection.

A bounded queue helps control memory usage and applies backpressure when the system is overloaded.

Example:

```java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        8,
        16,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(200),
        new ThreadPoolExecutor.AbortPolicy()
    );
```

This configuration has:

- 8 core threads.
- Maximum 16 threads.
- Queue capacity of 200.
- 60-second keep-alive for excess idle threads.
- Explicit rejection when capacity is exhausted.

The values are illustrative and must be tuned for the workload.

### 4. Little's Law

Little's Law helps understand the relationship between throughput, latency, and the number of requests in a system.

\[
L = \lambda \times W
\]

Where:

- \(L\) = average number of requests in the system.
- \(\lambda\) = average arrival or throughput rate.
- \(W\) = average time spent in the system.

Example:

If an application processes 100 requests per second and the average request takes 0.5 seconds:

\[
L = 100 \times 0.5 = 50
\]

On average, approximately 50 requests are in the system.

Little's Law is useful for understanding concurrency requirements, but it does not directly determine the correct thread pool size.

### 5. Production Thread Pool Monitoring

Monitor these metrics:

| Metric | Why It Matters |
|---|---|
| Active thread count | Shows how many workers are busy |
| Pool size | Shows current worker count |
| Queue size | Shows pending work |
| Completed task count | Shows processed workload |
| Rejected task count | Indicates overload or insufficient capacity |
| Task execution time | Identifies slow tasks |
| Queue wait time | Measures task scheduling delay |
| CPU utilization | Identifies CPU saturation |
| Memory usage | Identifies resource pressure |
| Error rate | Shows task failures |

### Thread Pool Sizing Best Practices

1. Separate CPU-bound and I/O-bound workloads.
2. Start with a reasonable estimate based on workload characteristics.
3. Use bounded queues for predictable memory usage.
4. Set appropriate rejection policies.
5. Measure task execution and queue wait times.
6. Load-test under realistic traffic.
7. Monitor database connection pool capacity.
8. Avoid increasing thread counts without identifying the bottleneck.
9. Use virtual threads for high-concurrency blocking workloads where appropriate.
10. Apply backpressure when downstream services cannot handle more requests.

---

## 12. Practical Comparison of Concurrency Utilities

| Utility | Primary Purpose | Typical Use Case |
|---|---|---|
| Semaphore | Limit concurrent access | Restrict API or database operations |
| BlockingQueue | Thread-safe task/data exchange | Producer-consumer processing |
| ExecutorService | Execute and manage asynchronous tasks | Background task execution |
| ThreadPoolExecutor | Configure thread pool behavior | Production thread management |
| CompletableFuture | Compose asynchronous operations | Parallel API calls |
| ForkJoinPool | Parallel divide-and-conquer processing | Recursive data processing |
| Virtual Threads | Lightweight concurrent task execution | High-concurrency I/O workloads |
| Structured Concurrency | Manage related tasks as a scope | Coordinated parallel request processing |
| CountDownLatch | Wait for a countdown | Wait for multiple services |
| CyclicBarrier | Synchronize multiple threads | Multi-phase parallel processing |

---

## 13. Interview Questions and Answers

### Q1. What is a Semaphore?

A Semaphore controls access to a resource using permits. A thread acquires a permit before accessing the resource and releases it afterward. It can allow multiple threads to access a resource concurrently.

### Q2. What is the difference between a Semaphore and a Lock?

A lock provides ownership-based mutual exclusion. A semaphore controls access using permits and allows multiple concurrent users. A semaphore permit can be released by a different thread from the one that acquired it.

### Q3. What is BlockingQueue?

BlockingQueue is a thread-safe queue that supports blocking insertion and retrieval operations. It is commonly used in producer-consumer systems.

### Q4. What is the difference between ArrayBlockingQueue and LinkedBlockingQueue?

ArrayBlockingQueue uses a fixed-size array and always has bounded capacity. LinkedBlockingQueue uses linked nodes and can be configured with a capacity or left effectively unbounded.

### Q5. Why do we use ExecutorService?

ExecutorService separates task submission from thread management. It supports thread reuse, asynchronous execution, task results, cancellation, and controlled shutdown.

### Q6. What is the difference between execute() and submit()?

`execute()` accepts a Runnable and returns nothing. `submit()` accepts Runnable or Callable and returns a Future that can be used to track completion and retrieve results or exceptions.

### Q7. What is ThreadPoolExecutor?

ThreadPoolExecutor is a configurable implementation of ExecutorService. It controls core threads, maximum threads, task queues, idle timeouts, thread creation, and task rejection.

### Q8. How does ThreadPoolExecutor work internally?

It first creates workers up to the core pool size. After that, it queues tasks. If the queue is full, it can create additional workers up to the maximum pool size. If it cannot accept more work, the rejection handler is invoked.

### Q9. What is the difference between corePoolSize and maximumPoolSize?

`corePoolSize` is the normal worker count maintained by the executor. `maximumPoolSize` is the maximum number of workers that can exist when the queue is full and additional workers are needed.

### Q10. What are the rejection policies in ThreadPoolExecutor?

The four standard policies are AbortPolicy, CallerRunsPolicy, DiscardPolicy, and DiscardOldestPolicy.

### Q11. What is CompletableFuture?

CompletableFuture represents an asynchronous computation and supports chaining, combining, completion, and exception handling without manually managing every thread.

### Q12. What is the difference between thenApply() and thenCompose()?

`thenApply()` transforms a result. `thenCompose()` chains another asynchronous operation and flattens the resulting nested CompletableFuture.

### Q13. What is the difference between thenCombine() and allOf()?

`thenCombine()` combines the results of two independent futures into a new result. `allOf()` waits for all supplied futures to complete and returns a CompletableFuture<Void>.

### Q14. What is the difference between join() and get()?

Both wait for completion and retrieve the result. `get()` declares checked exceptions and supports a timeout overload. `join()` does not declare checked exceptions and reports exceptional completion through CompletionException.

### Q15. What is ForkJoinPool?

ForkJoinPool is a specialized executor that uses work stealing to execute tasks efficiently. It is particularly useful for divide-and-conquer and recursive parallel workloads.

### Q16. What is work stealing?

Work stealing is an algorithm where an idle worker takes tasks from another worker's queue to improve CPU utilization and balance workload.

### Q17. What is the difference between RecursiveTask and RecursiveAction?

RecursiveTask returns a result, while RecursiveAction performs work without returning a result.

### Q18. What are virtual threads?

Virtual threads are lightweight JVM-managed threads introduced as a final feature in Java 21. They make thread-per-task programming practical for applications with large numbers of concurrent blocking I/O operations.

### Q19. Are virtual threads faster than platform threads?

Not necessarily. Virtual threads improve scalability and reduce the resource cost of managing large numbers of waiting tasks. They do not make CPU-bound calculations faster.

### Q20. Should virtual threads be pooled?

Generally, no. Virtual threads are lightweight and are usually created per task. Use resource controls such as semaphores to limit access to scarce resources.

### Q21. What is structured concurrency?

Structured concurrency organizes related concurrent tasks into a scope with a clear lifetime. It improves task ownership, cancellation, error handling, and coordination.

### Q22. What is the difference between CompletableFuture and structured concurrency?

CompletableFuture provides asynchronous composition through completion stages. Structured concurrency focuses on managing related child tasks within a common scope.

### Q23. What are the four conditions for deadlock?

Mutual exclusion, hold and wait, no preemption, and circular wait.

### Q24. How do you detect deadlocks in Java?

Use thread dumps through `jstack` or `jcmd`, VisualVM, Java Flight Recorder, or the `ThreadMXBean.findDeadlockedThreads()` API.

### Q25. How do you prevent deadlocks?

Maintain consistent lock ordering, avoid unnecessary nested locks, keep critical sections small, use timed lock acquisition where appropriate, and avoid external calls while holding locks.

### Q26. What is thread starvation?

Thread starvation occurs when a thread cannot obtain CPU time or required resources because other threads continuously consume them.

### Q27. What is thread pool starvation?

Thread pool starvation occurs when all worker threads are occupied by tasks that cannot complete or are waiting for work that requires the same pool, leaving no workers available for queued tasks.

### Q28. How do you size a thread pool?

For CPU-bound tasks, begin near the number of available CPU cores. For I/O-bound tasks, account for waiting time and CPU time, then validate the estimate using load tests and production metrics.

### Q29. Why should we use a bounded queue?

A bounded queue limits pending tasks and memory consumption. It helps apply backpressure and makes overload visible instead of allowing unlimited task accumulation.

### Q30. What is the difference between a platform thread and a virtual thread?

Platform threads are backed by OS threads, while virtual threads are managed by the JVM and scheduled over carrier platform threads. Virtual threads are much cheaper to create and manage in large numbers.

---

## 14. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Semaphore | Controls concurrent access using permits |
| Binary Semaphore | One permit |
| Counting Semaphore | Multiple permits |
| BlockingQueue | Thread-safe blocking queue |
| Producer-Consumer | Producers add; consumers retrieve |
| ArrayBlockingQueue | Fixed-capacity array queue |
| LinkedBlockingQueue | Linked-node queue |
| ExecutorService | Executes and manages tasks |
| ThreadPoolExecutor | Configurable thread pool |
| Core Pool Size | Normal worker count |
| Maximum Pool Size | Maximum worker count |
| Work Queue | Stores pending tasks |
| Rejection Policy | Handles tasks that cannot be accepted |
| CompletableFuture | Asynchronous composition |
| thenApply() | Transform result |
| thenCompose() | Chain dependent asynchronous tasks |
| thenCombine() | Combine independent futures |
| allOf() | Wait for all futures |
| anyOf() | Complete when any future completes |
| ForkJoinPool | Work-stealing executor |
| RecursiveTask | Returns a result |
| RecursiveAction | No result |
| Virtual Threads | Lightweight JVM-managed threads |
| Structured Concurrency | Scope-based task management |
| Deadlock | Circular waiting for resources |
| Thread Starvation | Thread cannot obtain required resources |
| Thread Pool Starvation | All workers unavailable for useful queued work |
| Thread Pool Sizing | Based on CPU, waiting time, workload, and resource limits |
| Little's Law | \(L = \lambda \times W\) |

### Most Important Interview Comparisons

1. Semaphore vs Lock.
2. ArrayBlockingQueue vs LinkedBlockingQueue.
3. execute() vs submit().
4. ExecutorService vs ThreadPoolExecutor.
5. Future vs CompletableFuture.
6. thenApply() vs thenCompose() vs thenCombine().
7. ForkJoinPool vs ThreadPoolExecutor.
8. Platform Threads vs Virtual Threads.
9. CompletableFuture vs Structured Concurrency.
10. Deadlock vs Starvation vs Livelock.
11. CPU-bound vs I/O-bound thread pool sizing.
12. Bounded vs Unbounded Queue.

### Final Takeaway

Advanced Java concurrency is about managing task execution, resource limits, asynchronous workflows, and application scalability.

For enterprise applications:

- Use `Semaphore` to limit access to scarce resources.
- Use `BlockingQueue` for producer-consumer workflows.
- Use `ThreadPoolExecutor` for controlled platform-thread execution.
- Use `CompletableFuture` for composing independent and dependent asynchronous operations.
- Use `ForkJoinPool` for divide-and-conquer CPU workloads.
- Use virtual threads for large numbers of concurrent blocking I/O tasks.
- Understand structured concurrency for managing related tasks and cancellation.
- Monitor deadlocks, starvation, queue growth, and thread pool saturation.
- Size thread pools based on measured workload behavior rather than arbitrary numbers.

# 2.9 Java Performance Engineering

## 1. Introduction to Java Performance Engineering

**Java Performance Engineering** is the process of analyzing, measuring, and optimizing Java applications to improve execution speed, throughput, resource utilization, scalability, and response time.

Performance engineering is not simply about making code execute faster. It involves understanding how an application uses CPU, memory, threads, garbage collection, databases, networks, and external services.

### Main Performance Objectives

| Objective | Description |
|---|---|
| Throughput | Number of requests or operations processed per unit of time |
| Latency | Time taken to complete a request or operation |
| CPU utilization | Percentage of CPU resources being used |
| Memory utilization | Amount of heap and non-heap memory consumed |
| GC efficiency | Time and frequency spent performing garbage collection |
| Scalability | Ability to handle increasing workloads |
| Resource efficiency | Ability to process workloads with minimal resource consumption |

### Important Performance Metrics

**1. Response Time**

Total time taken to process a request and return a response.

**2. Throughput**

Number of requests processed per second.

\[
Throughput = \frac{Completed\ Requests}{Time}
\]

**3. Latency Percentiles**

Percentiles help understand response-time distribution.

| Metric | Meaning |
|---|---|
| p50 | 50% of requests complete within this time |
| p90 | 90% of requests complete within this time |
| p95 | 95% of requests complete within this time |
| p99 | 99% of requests complete within this time |
| p99.9 | 99.9% of requests complete within this time |

Example:

| Metric | Response Time |
|---|---:|
| p50 | 50 ms |
| p90 | 100 ms |
| p95 | 150 ms |
| p99 | 500 ms |

The p99 latency indicates that 99% of requests complete within 500 ms, while the slowest 1% take longer.

**Important:** Average latency alone can hide performance problems. Always examine percentiles, especially p95 and p99.

### Performance Bottlenecks

Common bottlenecks include:

- CPU-intensive operations.
- Excessive object creation.
- Memory leaks.
- Frequent garbage collection.
- Thread contention.
- Deadlocks.
- Slow database queries.
- Inefficient network communication.
- Large payload serialization.
- Poor caching strategies.
- Thread pool saturation.

### Performance Engineering Process

```text
Identify Performance Problem
          |
          v
Define Performance Metrics
          |
          v
Collect Application Metrics
          |
          v
Profile CPU, Memory and Threads
          |
          v
Identify Root Cause
          |
          v
Optimize Application
          |
          v
Run Load and Benchmark Tests
          |
          v
Compare Before and After
          |
          v
Monitor in Production
```

**Golden rule:** Measure first, identify the bottleneck, optimize, and measure again.

---

## 2. JVM Profiling

JVM profiling is the process of analyzing a running Java application to understand how JVM resources are being consumed.

A profiler collects information about application execution, memory allocation, garbage collection, threads, and method execution.

### Why JVM Profiling?

JVM profiling helps identify:

- CPU-intensive methods.
- Memory leaks.
- Excessive object allocations.
- Garbage collection overhead.
- Thread contention.
- Lock bottlenecks.
- Slow methods.
- Inefficient application code.

### Types of JVM Profiling

| Profiling Type | Purpose |
|---|---|
| CPU profiling | Identifies methods consuming CPU time |
| Memory profiling | Identifies memory consumption and leaks |
| Allocation profiling | Identifies objects created frequently |
| Thread profiling | Analyzes thread states and contention |
| GC profiling | Analyzes garbage collection behavior |
| Lock profiling | Identifies synchronization bottlenecks |

### Common JVM Profiling Tools

| Tool | Purpose |
|---|---|
| Java Flight Recorder (JFR) | Low-overhead JVM event recording |
| Java Mission Control (JMC) | Analyzes JFR recordings |
| VisualVM | CPU, memory, thread, and heap analysis |
| IntelliJ Profiler | Application performance analysis |
| async-profiler | Low-overhead CPU, allocation, and lock profiling |
| JProfiler | Commercial JVM profiling |
| YourKit | Commercial Java profiling |

### JVM Profiling Workflow

1. Start the Java application.
2. Reproduce the performance problem.
3. Collect profiling data.
4. Analyze CPU, memory, and thread activity.
5. Identify the expensive methods or resource bottlenecks.
6. Optimize the code or configuration.
7. Run the same workload again.
8. Compare the results.

### Example: Identifying an Expensive Method

Consider the following code:

```java
public class PerformanceExample {

    public static void main(String[] args) {

        for (int i = 0; i < 1000000; i++) {
            calculate();
        }
    }

    public static long calculate() {

        long result = 0;

        for (int i = 0; i < 100000; i++) {
            result += i;
        }

        return result;
    }
}
```

A CPU profiler can identify `calculate()` as a method consuming significant execution time.

Instead of guessing, profiling provides evidence about where the CPU time is spent.

---

## 3. CPU Profiling

CPU profiling identifies which methods, functions, or code paths consume the most CPU execution time.

It helps identify CPU bottlenecks and inefficient algorithms.

### Why CPU Profiling?

Common CPU-related problems include:

- Expensive loops.
- Inefficient algorithms.
- Repeated calculations.
- Excessive serialization and deserialization.
- Complex regular expressions.
- Unnecessary object processing.
- Excessive thread context switching.
- Busy-waiting loops.

### CPU Profiling Techniques

**1. Sampling Profiling**

The profiler periodically captures the stack traces of running threads.

It estimates where CPU time is being spent.

Advantages:

- Relatively low overhead.
- Suitable for production diagnosis.
- Useful for identifying hot methods.

**2. Instrumentation Profiling**

The profiler instruments methods or code sections to collect execution information.

Advantages:

- Can provide detailed method-level statistics.
- Useful for analyzing call counts and execution paths.

Disadvantages:

- Can introduce significant overhead.
- May change application behavior and timing.

### CPU Profiling Metrics

| Metric | Description |
|---|---|
| CPU utilization | Percentage of CPU capacity being used |
| CPU time | Time spent executing on the CPU |
| Wall-clock time | Total elapsed time, including waiting |
| Hot methods | Methods consuming significant CPU time |
| Method invocation count | Number of times a method is executed |
| Context switches | Switching between threads |
| Run queue length | Number of threads waiting for CPU execution |

### CPU Time vs Wall-Clock Time

**CPU Time:** Time during which the thread actually executes on the CPU.

**Wall-Clock Time:** Total elapsed time from the beginning to the end of an operation.

Example:

A database request takes 500 ms:

- CPU execution: 20 ms.
- Waiting for database response: 480 ms.
- Total wall-clock time: 500 ms.

This operation is primarily I/O-bound rather than CPU-bound.

### Example: CPU Profiling with async-profiler

A typical CPU profiling command:

```bash
./profiler.sh -e cpu -d 30 -f cpu-profile.html <pid>
```

Parameters:

- `-e cpu`: CPU profiling event.
- `-d 30`: Profile for 30 seconds.
- `-f`: Output file.
- `<pid>`: Java process ID.

The generated flame graph helps identify methods consuming CPU time.

### Flame Graph

A flame graph visually represents sampled stack traces.

- The horizontal width represents the proportion of samples.
- The vertical axis represents stack depth.
- Wider frames generally indicate methods consuming more sampled CPU time.
- The topmost frames represent methods deeper in the call stack.

A wide frame is a useful investigation target, but it does not automatically mean the method itself is inefficient. Its callers and workload must also be examined.

### CPU Optimization Techniques

- Improve algorithmic complexity.
- Avoid unnecessary loops.
- Reduce repeated calculations.
- Use efficient data structures.
- Reduce excessive object creation.
- Avoid unnecessary synchronization.
- Optimize serialization.
- Cache expensive computations when appropriate.
- Use parallel processing only when the workload benefits from it.

---

## 4. Memory Profiling

Memory profiling analyzes how a Java application allocates, retains, and releases memory.

It helps identify memory leaks, excessive object creation, and inefficient memory usage.

### JVM Memory Areas

| Memory Area | Purpose |
|---|---|
| Heap | Stores objects and arrays |
| Java Stack | Stores method frames and local variables |
| Metaspace | Stores class metadata |
| Code Cache | Stores JIT-compiled native code |
| Direct Memory | Stores off-heap buffers |
| Native Memory | Stores JVM and native-library allocations |

### Common Memory Problems

**1. Memory Leak**

Objects remain reachable even when they are no longer needed.

Example:

```java
import java.util.*;

class MemoryLeakExample {

    private static final List<byte[]> CACHE =
        new ArrayList<>();

    public static void addData() {

        CACHE.add(new byte[1024 * 1024]);
    }
}
```

The static list continuously retains objects.

Even if application code no longer needs those objects, they cannot be garbage-collected while they remain reachable through the list.

**2. Excessive Object Creation**

Creating too many temporary objects increases allocation pressure and GC activity.

Example:

```java
String result = "";

for (int i = 0; i < 10000; i++) {
    result = result + i;
}
```

Repeated String concatenation can create many temporary objects.

A better approach:

```java
StringBuilder builder = new StringBuilder();

for (int i = 0; i < 10000; i++) {
    builder.append(i);
}

String result = builder.toString();
```

**3. Large Object Retention**

Large collections, caches, or application-level references may retain objects longer than necessary.

**4. Direct Memory Consumption**

Applications using NIO or frameworks that rely on direct buffers may consume substantial off-heap memory.

### Memory Profiling Tools

- VisualVM.
- Java Mission Control.
- Eclipse Memory Analyzer (MAT).
- JProfiler.
- YourKit.
- async-profiler.

### Memory Profiling Process

1. Start the application with representative traffic.
2. Observe heap usage.
3. Monitor garbage collection.
4. Capture a heap dump when necessary.
5. Inspect objects and retained sizes.
6. Identify unexpected references.
7. Fix object retention or allocation issues.
8. Repeat the workload and compare memory behavior.

### Shallow Size vs Retained Size

**Shallow Size:** Memory occupied directly by an object itself.

**Retained Size:** Memory that would become eligible for collection if that object and the objects reachable only through it were collected.

Retained size is especially useful when identifying memory leaks.

---

## 5. JFR and JMC

Java Flight Recorder (JFR) and Java Mission Control (JMC) are powerful tools for JVM performance monitoring and troubleshooting.

### Java Flight Recorder (JFR)

JFR is a built-in JVM event recording framework.

It collects information about:

- CPU usage.
- Garbage collection.
- Object allocation.
- Thread activity.
- Lock contention.
- Exceptions.
- Class loading.
- I/O activity.
- JVM configuration.

JFR is designed to provide detailed runtime information with relatively low overhead when configured appropriately.

### Java Mission Control (JMC)

JMC is a graphical tool for analyzing JFR recordings.

It provides visual analysis of:

- CPU usage.
- Memory allocation.
- Garbage collection.
- Thread activity.
- Lock contention.
- Method profiling.
- JVM events.

### JFR Recording Commands

Start a recording:

```bash
jcmd <pid> JFR.start name=PerformanceRecording duration=60s filename=performance.jfr
```

Dump an existing recording:

```bash
jcmd <pid> JFR.dump name=PerformanceRecording filename=performance.jfr
```

Stop a recording:

```bash
jcmd <pid> JFR.stop name=PerformanceRecording
```

List available recordings:

```bash
jcmd <pid> JFR.check
```

### Start a Recording with JFR CLI

```bash
java -XX:StartFlightRecording=filename=app.jfr,duration=60s MyApplication
```

### Analyze JFR Using Command Line

```bash
jfr summary performance.jfr
```

Print recording events:

```bash
jfr print performance.jfr
```

The JFR command-line tool can filter and summarize event data depending on the JDK version.

### JFR vs JMC

| Feature | JFR | JMC |
|---|---|---|
| Full form | Java Flight Recorder | Java Mission Control |
| Purpose | Collects JVM runtime events | Analyzes recorded events |
| Type | Recording framework | Analysis and monitoring tool |
| Output | `.jfr` recording | Visual reports and analysis |
| Use case | Runtime profiling | Performance investigation |

### Example Performance Investigation

Suppose a Spring Boot application experiences intermittent latency.

Using JFR and JMC:

1. Record the application during the slow period.
2. Inspect CPU utilization.
3. Examine garbage collection pauses.
4. Inspect thread contention.
5. Check allocation activity.
6. Identify the expensive methods or blocked threads.
7. Optimize the relevant component.

**Interview point:** JFR collects runtime events, while JMC provides a graphical environment to analyze those events.

---

## 6. JMH Benchmarking

JMH stands for **Java Microbenchmark Harness**.

It is a benchmarking framework developed by the OpenJDK project for measuring Java code performance.

It is designed to avoid common mistakes associated with manually measuring execution time.

### Why JMH?

Simple timing code can produce misleading results because of:

- JIT compilation.
- Dead-code elimination.
- Loop optimizations.
- JVM warm-up.
- Garbage collection.
- CPU scheduling.
- Operating system noise.
- Measurement overhead.

JMH provides a structured approach to benchmarking.

### Important JMH Concepts

| Concept | Description |
|---|---|
| Benchmark | Method being measured |
| Warmup | Allows the JVM to reach optimized execution |
| Measurement | Actual benchmark iterations |
| Fork | Runs benchmarks in separate JVM processes |
| State | Holds benchmark data |
| Mode | Defines the measurement type |
| Output unit | Defines the reported measurement unit |

### Common Benchmark Modes

| Mode | Description |
|---|---|
| `Throughput` | Operations per unit of time |
| `AverageTime` | Average time per operation |
| `SampleTime` | Samples execution time and provides a distribution |
| `SingleShotTime` | Measures a single operation per iteration |

### Example: JMH Benchmark

Add the JMH dependencies to your project using the official JMH setup instructions.

```java
import org.openjdk.jmh.annotations.*;

import java.util.concurrent.TimeUnit;

@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3)
@Measurement(iterations = 5)
@Fork(2)
public class StringBenchmark {

    @Benchmark
    public String stringBuilderBenchmark() {

        StringBuilder builder = new StringBuilder();

        for (int i = 0; i < 100; i++) {
            builder.append("Java");
        }

        return builder.toString();
    }

    @Benchmark
    public String stringConcatenationBenchmark() {

        String result = "";

        for (int i = 0; i < 100; i++) {
            result += "Java";
        }

        return result;
    }
}
```

Returning the computed result helps prevent the benchmark operation from being eliminated as unused work.

### Important JMH Annotations

| Annotation | Description |
|---|---|
| `@Benchmark` | Marks a benchmark method |
| `@BenchmarkMode` | Specifies benchmark mode |
| `@OutputTimeUnit` | Specifies result time unit |
| `@Warmup` | Configures warm-up iterations |
| `@Measurement` | Configures measurement iterations |
| `@Fork` | Configures separate JVM executions |
| `@State` | Defines benchmark state |
| `@Setup` | Runs setup logic |
| `@TearDown` | Runs cleanup logic |
| `@Param` | Provides parameterized input values |

### State Example

```java
import org.openjdk.jmh.annotations.*;

@State(Scope.Thread)
public class MyBenchmark {

    @Param({"100", "1000", "10000"})
    public int size;

    private int[] numbers;

    @Setup
    public void setup() {

        numbers = new int[size];

        for (int i = 0; i < size; i++) {
            numbers[i] = i;
        }
    }

    @Benchmark
    public long calculateSum() {

        long sum = 0;

        for (int number : numbers) {
            sum += number;
        }

        return sum;
    }
}
```

### Scope Types

| Scope | Description |
|---|---|
| `Scope.Thread` | Separate state for each benchmark thread |
| `Scope.Benchmark` | Shared state across benchmark threads |
| `Scope.Group` | Shared state within a benchmark thread group |

### JMH Best Practices

- Use warm-up iterations.
- Use multiple measurement iterations.
- Use multiple forks.
- Benchmark realistic workloads.
- Avoid measuring only trivial code paths.
- Prevent dead-code elimination.
- Avoid unnecessary manual loops around benchmark methods.
- Compare results under similar environments.
- Measure allocation and GC behavior when relevant.
- Avoid drawing conclusions from a single benchmark run.

### JMH vs Load Testing

| Feature | JMH | Load Testing |
|---|---|---|
| Goal | Measure small code-level operations | Measure complete application behavior |
| Scope | Method or component | Application or system |
| Example | HashMap lookup vs alternative lookup | 5,000 concurrent API requests |
| Tools | JMH | JMeter, Gatling, k6 |
| Measures | Execution time, throughput, sample time | Response time, throughput, errors, resource usage |

**Important:** JMH is not a replacement for end-to-end performance testing.

---

## 7. Thread Dump Analysis

A thread dump is a snapshot of all Java threads and their current execution states.

It is useful for identifying:

- Deadlocks.
- Thread starvation.
- Blocked threads.
- Lock contention.
- Long-running operations.
- Thread pool saturation.
- Unexpected waiting.
- Application hangs.

### Taking a Thread Dump

Using `jstack`:

```bash
jstack <pid>
```

Using `jcmd`:

```bash
jcmd <pid> Thread.print
```

For a more detailed lock-oriented dump:

```bash
jcmd <pid> Thread.print -l
```

The available options can vary by JDK version.

### Thread States

| State | Description |
|---|---|
| RUNNABLE | Running or eligible to run |
| BLOCKED | Waiting to acquire an intrinsic monitor |
| WAITING | Waiting indefinitely for another action |
| TIMED_WAITING | Waiting for a specified duration |
| NEW | Created but not started |
| TERMINATED | Execution completed |

### Example Thread Dump

```text
"http-nio-8080-exec-1" #25
   java.lang.Thread.State: BLOCKED
   at com.example.OrderService.process(OrderService.java:45)
   - waiting to lock <0x123456>
   - locked <0x654321>
```

Interpretation:

- Thread name: `http-nio-8080-exec-1`.
- State: BLOCKED.
- Waiting to acquire a monitor.
- Already owns another monitor.
- Potential lock contention or deadlock.

A single blocked thread does not prove deadlock. Examine the complete lock ownership chain.

### How to Analyze Thread Dumps

**Step 1: Identify Thread States**

Check the number of RUNNABLE, BLOCKED, WAITING, and TIMED_WAITING threads.

**Step 2: Identify Repeated Stack Traces**

If multiple threads are stuck in the same method, investigate that code path.

**Step 3: Check Lock Ownership**

Find which thread owns the required monitor or synchronizer.

**Step 4: Identify Deadlocks**

Look for circular dependencies between locks.

**Step 5: Check Thread Pool Saturation**

If all worker threads are blocked, new requests may remain queued.

**Step 6: Compare Multiple Dumps**

Capture multiple dumps at intervals.

If the same threads remain blocked in the same locations, it may indicate a persistent issue.

### Example Production Scenario

Suppose a Spring Boot application stops processing new requests.

Thread dump analysis shows:

- Most HTTP worker threads are WAITING.
- Several threads are waiting for database connections.
- A few threads are blocked on a shared application lock.

Possible root causes:

- Database connection pool exhaustion.
- Slow database queries.
- Lock contention.
- A downstream dependency that is not responding.

The thread dump helps identify where threads are waiting. Additional database and connection-pool metrics are needed to establish the root cause.

---

## 8. Heap Dump Analysis

A heap dump is a snapshot of Java heap objects at a particular point in time.

It contains information about:

- Objects.
- Classes.
- Object references.
- Object sizes.
- Retained objects.
- GC roots.
- Reference chains.

Heap dumps are useful for investigating memory leaks and unexpected memory growth.

### Taking a Heap Dump

Using `jcmd`:

```bash
jcmd <pid> GC.heap_dump /tmp/heapdump.hprof
```

Using `jmap`:

```bash
jmap -dump:format=b,file=heapdump.hprof <pid>
```

**Important:** Heap dump generation can affect application performance and may require substantial disk space. Plan production capture carefully.

### Heap Dump Analysis Tools

- Eclipse Memory Analyzer (MAT).
- VisualVM.
- JProfiler.
- YourKit.
- IntelliJ heap dump analyzer.

### Important Heap Dump Concepts

**1. Histogram**

Shows object counts and memory usage grouped by class.

Example:

```text
Class Name             Instances      Shallow Heap
--------------------------------------------------
java.lang.String       100000         4 MB
byte[]                 50000          20 MB
java.util.HashMap      10000          2 MB
```

**2. Dominator Tree**

Shows objects that dominate the retention of other objects.

A dominator is an object through which all paths from GC roots to a particular object pass.

**3. Retained Heap**

Memory that could become eligible for collection if the selected object and objects retained exclusively through it were collected.

**4. GC Roots**

References that make objects reachable and prevent garbage collection.

Examples include:

- Active thread references.
- Static fields.
- Local variables in active stack frames.
- JNI references.

**5. Path to GC Roots**

Shows the reference chain keeping an object alive.

### Heap Dump Analysis Workflow

1. Capture the heap dump.
2. Open it using Eclipse MAT.
3. Inspect the class histogram.
4. Identify classes with unusually high instance counts.
5. Examine the dominator tree.
6. Check retained heap sizes.
7. Inspect paths to GC roots.
8. Identify unexpected references.
9. Fix the reference retention issue.
10. Capture another dump to verify improvement.

### Example: Static Collection Memory Leak

```java
import java.util.*;

public class CacheService {

    private static final Map<String, byte[]> CACHE =
        new HashMap<>();

    public static void add(String key) {

        CACHE.put(key, new byte[1024 * 1024]);
    }
}
```

If entries are continuously added and never removed, the static map retains the arrays.

In a heap dump:

- The map may appear prominently in the dominator tree.
- Its retained heap may be large.
- The path to GC roots may lead through a static field.

### Heap Dump vs Thread Dump

| Feature | Heap Dump | Thread Dump |
|---|---|---|
| Purpose | Analyze memory | Analyze thread execution |
| Contains | Objects and references | Thread stacks and states |
| Identifies | Memory leaks and object retention | Deadlocks and thread contention |
| File format | Commonly `.hprof` | Text output |
| Tools | Eclipse MAT, VisualVM | jstack, jcmd, VisualVM |

---

## 9. Allocation Profiling

Allocation profiling identifies where objects are created and how frequently memory allocation occurs.

It helps identify excessive object creation and allocation pressure.

### Why Allocation Profiling?

Java applications allocate objects during:

- Request processing.
- JSON serialization.
- Database mapping.
- String manipulation.
- Collection operations.
- Logging.
- Stream processing.

Excessive allocation can increase:

- Young-generation garbage collection frequency.
- CPU usage.
- Memory bandwidth consumption.
- Garbage collection overhead.
- Tail latency.

### Allocation Rate

Allocation rate measures how much memory an application allocates per unit of time.

\[
Allocation\ Rate =
\frac{Allocated\ Memory}{Time}
\]

Example:

If an application allocates 500 MB in 10 seconds:

\[
Allocation\ Rate =
\frac{500}{10}
= 50\ MB/s
\]

### Allocation Profiling Tools

- JFR.
- JMC.
- async-profiler.
- JProfiler.
- YourKit.
- VisualVM.

### Example: Excessive Object Creation

```java
public class AllocationExample {

    public void process() {

        for (int i = 0; i < 1000000; i++) {

            String result = new String("Java");

            processResult(result);
        }
    }

    private void processResult(String value) {
        // Business processing
    }
}
```

This code explicitly creates a new String object on each iteration.

A profiler can identify the high allocation rate associated with String creation.

### Optimization

If a new object is not required for each iteration:

```java
public class AllocationExample {

    private static final String VALUE = "Java";

    public void process() {

        for (int i = 0; i < 1000000; i++) {

            processResult(VALUE);
        }
    }

    private void processResult(String value) {
        // Business processing
    }
}
```

The optimization is appropriate only when sharing the same immutable value preserves the required behavior.

### Allocation Profiling Metrics

| Metric | Description |
|---|---|
| Allocation rate | Memory allocated per second |
| Object count | Number of objects created |
| Object size | Memory consumed by objects |
| Allocation hot spots | Methods creating many objects |
| Object lifetime | How long objects remain reachable |
| GC frequency | How often garbage collection occurs |

### Allocation Optimization Techniques

- Avoid unnecessary temporary objects.
- Use suitable collection sizes.
- Avoid repeated String concatenation in loops.
- Reuse expensive reusable resources where appropriate.
- Avoid excessive boxing and unboxing.
- Avoid unnecessary copying of large arrays.
- Use efficient serialization libraries.
- Avoid premature object pooling.

**Important:** Object pooling is not automatically beneficial in modern Java. Short-lived objects are often efficiently allocated and collected by the JVM. Pooling can increase complexity and retain memory unnecessarily.

---

## 10. GC Tuning

Garbage collection tuning involves configuring and optimizing JVM garbage collection behavior to meet application performance requirements.

The objective is to balance:

- Throughput.
- Pause time.
- Memory consumption.
- Allocation rate.
- Application latency.

### Java Heap Configuration

Common JVM options:

```bash
-Xms2g
-Xmx4g
```

| Option | Description |
|---|---|
| `-Xms` | Initial and minimum heap size |
| `-Xmx` | Maximum heap size |

Example:

```bash
java -Xms2g -Xmx4g -jar application.jar
```

### Garbage Collectors

| Garbage Collector | Main Characteristics |
|---|---|
| Serial GC | Single-threaded collector, suitable for small heaps or simple workloads |
| Parallel GC | Focuses on throughput using multiple GC threads |
| G1 GC | Region-based collector designed for balanced throughput and pause-time goals |
| ZGC | Low-latency collector designed for very large heaps and low pause times |
| Shenandoah | Low-pause collector designed to perform much of its work concurrently |

### Selecting a Garbage Collector

**Serial GC**

Useful for small applications with limited memory and low concurrency.

```bash
-XX:+UseSerialGC
```

**Parallel GC**

Useful when throughput is more important than pause-time predictability.

```bash
-XX:+UseParallelGC
```

**G1 GC**

A common general-purpose choice for server applications.

```bash
-XX:+UseG1GC
```

**ZGC**

Useful when low pause times are important.

```bash
-XX:+UseZGC
```

The exact availability and behavior of collectors depend on the JDK version and platform.

### GC Logging

Java 9 and later support unified JVM logging.

```bash
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Example application startup:

```bash
java \
-Xms2g \
-Xmx4g \
-Xlog:gc*:file=gc.log:time,uptime,level,tags \
-jar application.jar
```

GC logs help identify:

- GC frequency.
- Pause duration.
- Heap occupancy.
- Allocation pressure.
- Full GC occurrences.
- Memory after collection.

### Important GC Metrics

| Metric | Description |
|---|---|
| GC frequency | How often garbage collection occurs |
| GC pause time | Time application threads are paused |
| Heap before GC | Heap occupancy before collection |
| Heap after GC | Heap occupancy after collection |
| Allocation rate | Memory allocated per second |
| Promotion rate | Objects moving into older generations |
| Full GC count | Number of full garbage collection cycles |

### Example: Diagnosing High GC Activity

Suppose a Java application has:

- Frequent young-generation collections.
- High allocation rate.
- Increasing old-generation occupancy.
- Long garbage collection pauses.

Possible investigation steps:

1. Check allocation profiling.
2. Inspect heap dumps.
3. Identify objects retained longer than necessary.
4. Check cache growth.
5. Review collection usage.
6. Examine GC logs.
7. Tune heap and collector only after understanding the root cause.

### GC Tuning Best Practices

- Understand the allocation pattern before changing GC options.
- Select a collector based on application requirements.
- Monitor heap occupancy and pause times.
- Investigate memory leaks before increasing heap size.
- Use GC logs to understand collection behavior.
- Avoid unnecessary JVM tuning flags.
- Test configuration changes under realistic traffic.
- Compare p95 and p99 latency before and after tuning.

**Important:** Increasing `-Xmx` may delay an OutOfMemoryError, but it does not fix a memory leak.

---

## 11. High-Throughput Application Design

High-throughput application design focuses on processing a large number of requests or operations efficiently.

A high-throughput system should maximize completed work while maintaining acceptable latency and resource consumption.

### Important Design Principles

**1. Reduce Blocking Operations**

Avoid unnecessarily blocking application threads.

Examples:

- Use asynchronous processing when it provides a benefit.
- Use suitable I/O models.
- Avoid waiting synchronously for independent operations.

**2. Use Connection Pooling**

Creating a database or HTTP connection for every request is expensive.

Use connection pools such as:

- HikariCP for JDBC connections.
- Managed HTTP connection pools for outbound requests.

**3. Use Caching**

Caching reduces repeated expensive operations.

Common caching options:

- Caffeine.
- Redis.
- Application-level in-memory caches.
- CDN caching for static resources.

**4. Optimize Database Access**

- Add appropriate indexes.
- Avoid N+1 queries.
- Use pagination.
- Avoid fetching unnecessary columns.
- Batch database operations where appropriate.
- Monitor query execution plans.

**5. Use Efficient Data Structures**

Choose data structures based on workload requirements.

Examples:

- HashMap for average constant-time key lookups.
- ArrayList for efficient indexed access.
- ConcurrentHashMap for concurrent map operations.
- BlockingQueue for producer-consumer workflows.

**6. Use Asynchronous Processing**

Move suitable non-critical tasks to background processing.

Examples:

- Email notifications.
- Audit event processing.
- Report generation.
- Event publishing.

**7. Apply Backpressure**

Backpressure prevents the system from accepting more work than it can process.

Common approaches:

- Bounded queues.
- Semaphore-based concurrency limits.
- Rate limiting.
- Request rejection.
- Load shedding.

**8. Avoid Excessive Object Allocation**

Reduce unnecessary object creation and copying.

**9. Optimize Serialization**

Large JSON payloads and repeated serialization can increase CPU and memory consumption.

Use appropriate payload structures and avoid unnecessary fields.

**10. Scale Horizontally**

Run multiple application instances behind a load balancer when the workload requires additional capacity.

### High-Throughput Spring Boot Architecture

```text
             Client Requests
                    |
                    v
              Load Balancer
                    |
          +---------+---------+
          |         |         |
          v         v         v
       App-1     App-2     App-3
          |         |         |
          +---------+---------+
                    |
                    v
             Application Layer
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Cache    Database   Message
        Redis     Pool      Broker
                              |
                              v
                       Background Workers
```

### Example: Asynchronous Order Processing

A high-throughput order service should not perform every non-critical operation synchronously.

Possible workflow:

```text
Customer Request
       |
       v
Validate Order
       |
       v
Persist Order
       |
       v
Publish Order Event
       |
       +------------------+
       |                  |
       v                  v
Notification Worker   Analytics Worker
       |                  |
       v                  v
Send Notification    Update Analytics
```

The API can return an appropriate response after the order is safely persisted and the event publication strategy guarantees reliable processing.

For critical event delivery, consider the transactional outbox pattern rather than relying on an uncoordinated database write followed by a message publication.

### Throughput Optimization Checklist

- Optimize database query performance.
- Use connection pooling.
- Avoid unnecessary synchronous calls.
- Use bounded queues.
- Apply backpressure.
- Optimize serialization and deserialization.
- Use caching appropriately.
- Reduce excessive object allocation.
- Monitor CPU and memory.
- Use load balancing.
- Measure p95 and p99 latency.
- Load-test with realistic traffic patterns.

---

## 12. Latency Optimization

Latency optimization focuses on reducing the time required to complete an operation.

In enterprise applications, low latency is important for API response times, user experience, and service-level objectives.

### Types of Latency

| Type | Description |
|---|---|
| Network latency | Time spent communicating over the network |
| Database latency | Time spent executing database operations |
| Application latency | Time spent processing business logic |
| Serialization latency | Time spent converting objects to and from formats such as JSON |
| Queue latency | Time spent waiting in a queue |
| GC latency | Time spent affected by garbage collection pauses |
| Lock latency | Time spent waiting to acquire locks |

### Latency Breakdown

Suppose an API takes 500 ms to respond.

| Operation | Time |
|---|---:|
| Request processing | 30 ms |
| Database query | 250 ms |
| External REST API | 150 ms |
| Serialization | 40 ms |
| Other overhead | 30 ms |
| Total | 500 ms |

The database and external API account for most of the latency.

Optimizing a small Java loop will not meaningfully improve the overall response time.

### Latency Optimization Techniques

**1. Optimize Database Queries**

- Add indexes.
- Avoid full table scans where inappropriate.
- Use efficient joins.
- Avoid N+1 queries.
- Analyze query execution plans.
- Reduce unnecessary data retrieval.

**2. Reduce Network Calls**

- Combine related requests where appropriate.
- Avoid repeated calls to the same service.
- Use connection reuse.
- Reduce payload size.

**3. Parallelize Independent Operations**

If operations are independent, execute them concurrently.

Example:

```java
import java.util.concurrent.*;

public class DashboardService {

    public String getUser() {
        return "User";
    }

    public String getOrders() {
        return "Orders";
    }

    public String getPayments() {
        return "Payments";
    }

    public String getDashboard() {

        CompletableFuture<String> user =
            CompletableFuture.supplyAsync(this::getUser);

        CompletableFuture<String> orders =
            CompletableFuture.supplyAsync(this::getOrders);

        CompletableFuture<String> payments =
            CompletableFuture.supplyAsync(this::getPayments);

        return CompletableFuture.allOf(
            user,
            orders,
            payments
        ).thenApply(ignored ->
            user.join() + " | " +
            orders.join() + " | " +
            payments.join()
        ).join();
    }
}
```

In production, use an appropriately configured executor and add timeouts and exception handling.

Parallel execution can reduce total latency when independent operations would otherwise run sequentially. It can also increase resource usage and downstream load.

**4. Use Caching**

Avoid repeatedly retrieving the same data when caching is safe and appropriate.

**5. Reduce GC Pressure**

- Reduce excessive object creation.
- Avoid unnecessary large collections.
- Fix memory leaks.
- Monitor allocation rates.

**6. Reduce Lock Contention**

- Keep critical sections small.
- Avoid unnecessary synchronized blocks.
- Avoid blocking operations while holding locks.
- Consider concurrent data structures.

**7. Use Timeouts**

Always consider timeouts for database operations and external service calls.

**8. Optimize Serialization**

Reduce payload size and unnecessary conversions.

**9. Use Appropriate Threading Models**

- Platform thread pools for suitable workloads.
- Virtual threads for large numbers of concurrent blocking tasks.
- ForkJoinPool for CPU-oriented divide-and-conquer operations.

### Throughput vs Latency

| Feature | Throughput | Latency |
|---|---|---|
| Meaning | Amount of work completed per unit of time | Time taken for one operation |
| Goal | Process more requests | Complete requests faster |
| Metric | Requests per second | Milliseconds |
| Optimization | Batching, parallelism, resource utilization | Reduce waiting, processing time, and contention |
| Trade-off | Batching can increase individual request waiting time | Aggressive concurrency can increase resource contention |

**Important:** Throughput and latency are related but are not interchangeable. Increasing concurrency can improve throughput up to a point, but excessive concurrency can increase latency.

---

## 13. Practical Performance Troubleshooting Scenarios

### Scenario 1: High CPU Usage

**Problem:** A Spring Boot application consistently uses 95% CPU.

**Investigation:**

1. Check CPU utilization using OS monitoring tools.
2. Identify Java process and thread activity.
3. Capture CPU profiling data.
4. Analyze hot methods using JFR or async-profiler.
5. Inspect expensive loops, serialization, and algorithms.

**Possible Root Causes:**

- Inefficient algorithm.
- Excessive JSON processing.
- Repeated calculations.
- Busy loops.
- Too many CPU-intensive threads.

**Solutions:**

- Improve algorithmic complexity.
- Reduce unnecessary calculations.
- Optimize data processing.
- Adjust concurrency based on CPU capacity.

### Scenario 2: High Memory Usage

**Problem:** Heap usage continuously increases.

**Investigation:**

1. Check heap usage.
2. Review GC logs.
3. Capture heap dumps.
4. Inspect the dominator tree.
5. Analyze paths to GC roots.

**Possible Root Causes:**

- Static collections retaining objects.
- Unbounded caches.
- Missing cleanup.
- Long-lived references.
- Excessive object allocation.

**Solutions:**

- Remove unnecessary references.
- Add cache eviction.
- Introduce bounded collections.
- Reduce unnecessary allocations.

### Scenario 3: High GC Pause Time

**Problem:** API response times increase during garbage collection.

**Investigation:**

1. Enable GC logging.
2. Check pause duration and frequency.
3. Analyze allocation rate.
4. Inspect heap occupancy.
5. Examine object promotion and old-generation growth.

**Possible Root Causes:**

- High allocation pressure.
- Large retained object graphs.
- Heap sizing problems.
- Memory leaks.

**Solutions:**

- Fix unnecessary allocation.
- Fix memory retention issues.
- Select an appropriate collector.
- Tune heap configuration based on measured behavior.

### Scenario 4: High API Latency

**Problem:** p99 API response time increases from 200 ms to 2 seconds.

**Investigation:**

1. Analyze latency percentiles.
2. Check database query duration.
3. Check external service latency.
4. Inspect thread dumps.
5. Review connection pool usage.
6. Analyze GC pauses.

**Possible Root Causes:**

- Slow database queries.
- Downstream API delays.
- Thread pool exhaustion.
- Lock contention.
- Excessive garbage collection.

**Solutions:**

- Optimize queries.
- Introduce appropriate timeouts.
- Reduce synchronous dependencies.
- Improve thread pool configuration.
- Apply caching where suitable.

### Scenario 5: Thread Pool Saturation

**Problem:** Requests remain queued and response times increase.

**Investigation:**

1. Check active thread count.
2. Check queue size.
3. Check rejected task count.
4. Capture thread dumps.
5. Inspect blocking operations.

**Possible Root Causes:**

- Slow external APIs.
- Database connection pool exhaustion.
- Long-running tasks.
- Incorrect pool sizing.

**Solutions:**

- Separate workloads.
- Use appropriate timeouts.
- Fix downstream bottlenecks.
- Apply backpressure.
- Tune the pool using load-test results.

---

## 14. Important Java Performance Commands

### JVM Process Information

```bash
jps -l
```

Lists Java processes.

### JVM Flags

```bash
jcmd <pid> VM.flags
```

Displays JVM flags.

### JVM System Properties

```bash
jcmd <pid> VM.system_properties
```

Displays system properties.

### Heap Information

```bash
jcmd <pid> GC.heap_info
```

Displays heap information.

### Heap Dump

```bash
jcmd <pid> GC.heap_dump /tmp/heapdump.hprof
```

Creates a heap dump.

### Thread Dump

```bash
jcmd <pid> Thread.print
```

Prints thread information.

### Garbage Collection Information

```bash
jstat -gcutil <pid> 1000
```

Displays GC utilization statistics at one-second intervals.

### JFR Recording

```bash
jcmd <pid> JFR.start name=profile duration=60s filename=profile.jfr
```

Starts a JFR recording.

### GC Logging

```bash
-Xlog:gc*:file=gc.log:time,uptime,level,tags
```

Enables detailed garbage collection logging.

---

## 15. Interview Questions and Answers

### Q1. What is Java performance engineering?

Java performance engineering is the process of measuring, analyzing, and optimizing Java applications to improve throughput, latency, CPU utilization, memory usage, and scalability.

### Q2. What is JVM profiling?

JVM profiling analyzes runtime behavior to identify CPU-intensive methods, memory allocation, garbage collection, thread contention, and other performance bottlenecks.

### Q3. What is the difference between CPU profiling and memory profiling?

CPU profiling identifies where processor time is spent. Memory profiling analyzes object allocation, memory consumption, and object retention.

### Q4. What is the difference between CPU time and wall-clock time?

CPU time measures actual processor execution time. Wall-clock time measures total elapsed time, including waiting for databases, networks, locks, and other resources.

### Q5. What is JFR?

Java Flight Recorder is a JVM event recording framework that captures runtime information such as CPU activity, garbage collection, object allocation, and thread contention.

### Q6. What is JMC?

Java Mission Control is a tool used to analyze JFR recordings and investigate JVM performance problems.

### Q7. What is the difference between JFR and JMC?

JFR collects JVM runtime events. JMC analyzes those recordings and provides graphical reports.

### Q8. What is JMH?

JMH is a Java microbenchmarking framework used to measure the performance of individual methods or small code components.

### Q9. Why should we not use System.currentTimeMillis() for microbenchmarking?

Simple timing measurements can be affected by JVM warm-up, JIT compilation, dead-code elimination, scheduling, and other runtime effects. JMH provides a more reliable benchmarking framework.

### Q10. What is a thread dump?

A thread dump is a snapshot of all application threads, including their states, stack traces, and lock information.

### Q11. How do you detect deadlocks?

Capture a thread dump using `jstack` or `jcmd`, inspect lock ownership and waiting threads, or use `ThreadMXBean.findDeadlockedThreads()`.

### Q12. What is a heap dump?

A heap dump is a snapshot of objects and references in the Java heap. It is used to identify memory leaks and unexpected object retention.

### Q13. What is the difference between shallow size and retained size?

Shallow size is the memory occupied directly by an object. Retained size is the memory that would become eligible for collection if the object and the objects retained exclusively through it were collected.

### Q14. What is a dominator tree?

A dominator tree represents object retention relationships. It helps identify objects responsible for retaining large amounts of memory.

### Q15. What is allocation profiling?

Allocation profiling identifies where objects are created, how frequently they are allocated, and how much memory they consume.

### Q16. What is allocation rate?

Allocation rate measures the amount of memory allocated by an application per unit of time.

### Q17. How can excessive object allocation affect performance?

It increases memory allocation pressure, garbage collection frequency, CPU overhead, and potentially application latency.

### Q18. What is GC tuning?

GC tuning involves selecting and configuring garbage collection behavior to balance throughput, pause times, memory usage, and application latency.

### Q19. Does increasing the heap size solve memory leaks?

No. Increasing heap size may delay memory exhaustion, but it does not remove objects that are unnecessarily retained.

### Q20. What is the difference between throughput and latency?

Throughput measures completed operations per unit of time. Latency measures the time required to complete an individual operation.

### Q21. What is p99 latency?

p99 latency is the response time within which 99% of requests complete. It helps identify slow-tail behavior.

### Q22. How do you investigate high CPU usage in Java?

Use operating-system monitoring and Java profiling tools such as JFR or async-profiler. Identify hot methods and inspect algorithms, loops, serialization, and thread activity.

### Q23. How do you investigate high memory usage?

Monitor heap usage, inspect GC logs, capture heap dumps, examine the dominator tree, and identify unexpected object references.

### Q24. How do you investigate high API latency?

Analyze latency percentiles, database queries, downstream service calls, thread dumps, connection pools, GC pauses, and lock contention.

### Q25. What is a flame graph?

A flame graph visualizes sampled stack traces. Wider frames represent a larger proportion of samples and help identify expensive execution paths.

### Q26. What is the difference between JMH and JMeter?

JMH benchmarks Java methods or components. JMeter tests complete application behavior under simulated workloads, such as concurrent API requests.

### Q27. Why is object pooling not always beneficial in Java?

Modern JVMs efficiently allocate and collect many short-lived objects. Pooling may increase complexity, memory retention, and synchronization overhead.

### Q28. How can you improve the throughput of a Spring Boot application?

Optimize database queries, use connection pooling, apply caching, reduce unnecessary blocking, process independent work concurrently, use bounded queues, and monitor resource utilization.

### Q29. How do you reduce p99 latency?

Identify slow-tail operations, optimize database queries, apply timeouts, reduce lock contention, control GC pauses, reduce downstream delays, and avoid excessive queueing.

### Q30. What is the correct approach to performance optimization?

Establish a measurable baseline, reproduce the issue, profile the application, identify the root cause, apply a targeted optimization, and compare results under the same workload.

---

## 16. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Performance Engineering | Measuring and optimizing application performance |
| Throughput | Operations completed per unit of time |
| Latency | Time taken to complete an operation |
| p95 | 95% of requests complete within this time |
| p99 | 99% of requests complete within this time |
| JVM Profiling | Analyze runtime behavior |
| CPU Profiling | Identify CPU-intensive methods |
| Memory Profiling | Analyze memory consumption and retention |
| JFR | Records JVM runtime events |
| JMC | Analyzes JFR recordings |
| JMH | Java microbenchmarking framework |
| Thread Dump | Snapshot of thread states and stacks |
| Heap Dump | Snapshot of heap objects and references |
| Allocation Profiling | Identifies object creation patterns |
| Allocation Rate | Memory allocated per unit of time |
| GC Tuning | Optimize garbage collection behavior |
| Flame Graph | Visualizes sampled execution stacks |
| Dominator Tree | Identifies object retention relationships |
| Retained Size | Memory retained through an object |
| Shallow Size | Direct memory occupied by an object |
| High Throughput | Process more work per unit of time |
| Low Latency | Complete operations faster |
| Backpressure | Control incoming work based on processing capacity |

### Most Important Interview Comparisons

1. CPU Profiling vs Memory Profiling.
2. CPU Time vs Wall-Clock Time.
3. JFR vs JMC.
4. JMH vs JMeter.
5. Thread Dump vs Heap Dump.
6. Shallow Size vs Retained Size.
7. Throughput vs Latency.
8. p50 vs p95 vs p99.
9. Allocation Profiling vs Memory Profiling.
10. GC Tuning vs Heap Sizing.

### Final Takeaway

Java performance engineering requires understanding how the JVM executes code, allocates memory, manages threads, and performs garbage collection.

For enterprise Java and Spring Boot applications:

- Use JFR and JMC to investigate JVM runtime behavior.
- Use CPU profiling to identify hot methods.
- Use heap dumps to investigate memory leaks.
- Use allocation profiling to reduce unnecessary object creation.
- Use thread dumps to diagnose blocking and deadlocks.
- Use JMH for reliable microbenchmarks.
- Tune GC based on measured application behavior.
- Optimize database queries, caching, and concurrency for high throughput.
- Focus on p95 and p99 latency rather than average response time alone.
- Always measure before and after applying an optimization.