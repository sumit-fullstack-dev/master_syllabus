# 3.1 Java Exception Fundamentals

## 1. Introduction to Exception Handling

Exception handling in Java is a mechanism used to handle runtime problems so that an application can recover gracefully or terminate in a controlled manner.

An exception represents an abnormal condition that interrupts the normal execution flow of a program.

Examples:
- Dividing a number by zero.
- Accessing an array using an invalid index.
- Reading a file that does not exist.
- Connecting to an unavailable database.
- Passing invalid input to a method.
- Accessing a method using a null reference.

### Why Exception Handling Is Important

- Prevents unexpected application termination where recovery is possible.
- Separates business logic from error-handling logic.
- Helps identify and diagnose application failures.
- Supports meaningful error messages.
- Allows errors to propagate to the appropriate handling layer.
- Helps release resources such as files, database connections, and streams.

Example:

```java
public class ExceptionExample {

    public static void main(String[] args) {

        int a = 10;
        int b = 0;

        try {
            int result = a / b;
            System.out.println(result);
        } catch (ArithmeticException ex) {
            System.out.println("Cannot divide by zero");
        }

        System.out.println("Application continues...");
    }
}
```

Output:

```text
Cannot divide by zero
Application continues...
```

Without exception handling, the division operation would terminate the normal execution of the current thread.

---

## 2. Throwable Hierarchy

In Java, `Throwable` is the root class of the entire exception-handling hierarchy.

Only objects that are instances of `Throwable` or its subclasses can be thrown using `throw` and caught using `catch`.

The hierarchy is:

```text
                 Object
                    |
                Throwable
                /       \
             Error     Exception
                         |
                  RuntimeException
```

More detailed hierarchy:

```text
Throwable
|
|-- Error
|   |
|   |-- OutOfMemoryError
|   |-- StackOverflowError
|   |-- VirtualMachineError
|   |-- NoClassDefFoundError
|
|-- Exception
    |
    |-- IOException
    |   |-- FileNotFoundException
    |   |-- EOFException
    |
    |-- SQLException
    |
    |-- ClassNotFoundException
    |
    |-- InterruptedException
    |
    |-- RuntimeException
        |
        |-- NullPointerException
        |-- ArithmeticException
        |-- ArrayIndexOutOfBoundsException
        |-- NumberFormatException
        |-- IllegalArgumentException
        |-- IllegalStateException
        |-- ClassCastException
```

### Important Classes

| Class | Description |
|---|---|
| Throwable | Root class of Java's error and exception hierarchy. |
| Error | Represents serious JVM or system-level problems. |
| Exception | Represents conditions applications may want to handle. |
| RuntimeException | Base class for unchecked exceptions. |
| IOException | Represents input/output-related failures. |
| SQLException | Represents database access-related failures. |
| NullPointerException | Occurs when an operation uses a null reference incorrectly. |
| IllegalArgumentException | Indicates that a method received an invalid argument. |

Example:

```java
try {
    int number = Integer.parseInt("ABC");
} catch (NumberFormatException ex) {
    System.out.println("Invalid number format");
}
```

`NumberFormatException` is a subclass of `IllegalArgumentException`, which is a subclass of `RuntimeException`.

---

## 3. Error vs Exception

Both `Error` and `Exception` extend the `Throwable` class, but they represent different categories of problems.

### Error

An `Error` generally represents a serious problem associated with the JVM or its execution environment.

Applications usually cannot recover safely from these conditions.

Examples:

- `OutOfMemoryError`
- `StackOverflowError`
- `NoClassDefFoundError`
- `InternalError`

Example:

```java
public class StackOverflowExample {

    public static void recursiveMethod() {
        recursiveMethod();
    }

    public static void main(String[] args) {
        recursiveMethod();
    }
}
```

This program eventually causes a `StackOverflowError` because recursive method calls continuously consume stack space.

### Exception

An `Exception` represents a condition that an application may handle or recover from.

Examples:

- `IOException`
- `SQLException`
- `FileNotFoundException`
- `NullPointerException`
- `NumberFormatException`

Example:

```java
public class ExceptionExample {

    public static void main(String[] args) {

        try {
            int result = 10 / 0;
        } catch (ArithmeticException ex) {
            System.out.println("Invalid arithmetic operation");
        }
    }
}
```

### Comparison

| Feature | Error | Exception |
|---|---|---|
| Parent class | Throwable | Throwable |
| Purpose | Serious JVM/system problems | Application-level exceptional conditions |
| Recovery | Usually difficult or unsafe | Often possible |
| Handling | Generally not handled by application code | Can be handled using try-catch |
| Examples | OutOfMemoryError, StackOverflowError | IOException, SQLException |
| Classification | Unchecked | Checked or unchecked, depending on subclass |

**Interview Point:** Do not catch `Error` simply to prevent application termination. Catching an `OutOfMemoryError`, for example, does not guarantee that the application can safely continue.

---

## 4. Checked vs Unchecked Exceptions

Java exceptions are broadly divided into checked and unchecked exceptions.

### 4.1 Checked Exceptions

Checked exceptions are verified by the Java compiler at compile time.

A method must either:

1. Handle the exception using `try-catch`.
2. Declare the exception using `throws`.

Checked exceptions are subclasses of `Exception`, excluding `RuntimeException` and its subclasses.

Examples:

- IOException
- SQLException
- FileNotFoundException
- ClassNotFoundException
- InterruptedException

Example using try-catch:

```java
import java.io.FileReader;
import java.io.IOException;

public class CheckedExceptionExample {

    public static void main(String[] args) {

        try {
            FileReader reader = new FileReader("data.txt");
            reader.close();

        } catch (IOException ex) {
            System.out.println("File operation failed");
        }
    }
}
```

Example using throws:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class FileService {

    public String readFile(String fileName) throws IOException {

        return Files.readString(Path.of(fileName));
    }
}
```

The caller must handle or further declare the checked exception.

### 4.2 Unchecked Exceptions

Unchecked exceptions are not checked by the compiler.

They are subclasses of `RuntimeException`, along with `Error` and its subclasses in the broader unchecked category.

Examples:

- NullPointerException
- ArithmeticException
- IllegalArgumentException
- IllegalStateException
- NumberFormatException
- ArrayIndexOutOfBoundsException

Example:

```java
public class UncheckedExceptionExample {

    public static void main(String[] args) {

        String name = null;

        System.out.println(name.length());
    }
}
```

The compiler allows this code, but execution causes a `NullPointerException`.

### Comparison

| Feature | Checked Exception | Unchecked Exception |
|---|---|---|
| Compile-time checking | Yes | No |
| Parent hierarchy | Exception, excluding RuntimeException subclasses | RuntimeException subclasses |
| Handling requirement | Must catch or declare | Not mandatory |
| Common cause | External or recoverable failures | Programming errors or invalid state |
| Examples | IOException, SQLException | NullPointerException, IllegalArgumentException |

### When to Use Which?

Use checked exceptions when the caller is reasonably expected to take meaningful recovery action.

Examples:
- File unavailable.
- External service operation failed.
- Required resource cannot be accessed.

Use unchecked exceptions when the problem represents invalid arguments, incorrect application state, or programming mistakes.

Examples:
- Invalid method parameter.
- Object used in an invalid state.
- Unexpected null reference.

**Important:** Checked exceptions are not automatically better than unchecked exceptions. The decision should depend on whether callers can reasonably recover and whether forcing them to handle the exception improves API design.

---

## 5. RuntimeException

`RuntimeException` is a direct subclass of `Exception` and the parent class of Java's common unchecked exceptions.

The compiler does not require methods to catch or declare `RuntimeException` or its subclasses.

Common subclasses:

| Exception | Cause |
|---|---|
| NullPointerException | Accessing an object through a null reference |
| ArithmeticException | Invalid arithmetic operation, such as integer division by zero |
| NumberFormatException | Converting an invalid string into a number |
| IllegalArgumentException | Passing an invalid argument |
| IllegalStateException | Calling a method when an object is in an invalid state |
| IndexOutOfBoundsException | Accessing an invalid index |
| ArrayIndexOutOfBoundsException | Accessing an invalid array index |
| ClassCastException | Performing an invalid type cast |
| UnsupportedOperationException | Calling an unsupported operation |

Example:

```java
public class RuntimeExceptionExample {

    public static void validateAge(int age) {

        if (age < 18) {
            throw new IllegalArgumentException(
                "Age must be at least 18"
            );
        }
    }

    public static void main(String[] args) {

        validateAge(15);
    }
}
```

The method does not need to declare `throws IllegalArgumentException`.

### Best Practices

- Validate method arguments.
- Avoid unnecessary null references.
- Use meaningful exception messages.
- Do not catch and ignore runtime exceptions.
- Avoid using exceptions for normal control flow.
- Throw exceptions that clearly describe the violated condition.

---

## 6. Custom Exceptions

Custom exceptions are user-defined exception classes created to represent application-specific failures.

They make business errors easier to understand and handle.

Examples in an enterprise application:

- UserNotFoundException
- AccountNotFoundException
- InsufficientBalanceException
- PaymentProcessingException
- InvalidTransactionException
- OrderNotFoundException

### 6.1 Custom Checked Exception

Extend the `Exception` class.

```java
public class UserNotFoundException extends Exception {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

Usage:

```java
public class UserService {

    public void findUser(long userId)
            throws UserNotFoundException {

        if (userId <= 0) {
            throw new UserNotFoundException(
                "User not found with ID: " + userId
            );
        }

        System.out.println("User found");
    }
}
```

Caller:

```java
public class Main {

    public static void main(String[] args) {

        UserService service = new UserService();

        try {
            service.findUser(-1);

        } catch (UserNotFoundException ex) {
            System.out.println(ex.getMessage());
        }
    }
}
```

### 6.2 Custom Unchecked Exception

Extend the `RuntimeException` class.

```java
public class InsufficientBalanceException
        extends RuntimeException {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

Usage:

```java
public class AccountService {

    public void withdraw(double balance, double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Withdrawal amount must be positive"
            );
        }

        if (amount > balance) {
            throw new InsufficientBalanceException(
                "Insufficient account balance"
            );
        }

        System.out.println("Withdrawal successful");
    }
}
```

### 6.3 Custom Exception with Cause

A custom exception should often support exception chaining.

```java
public class PaymentProcessingException
        extends RuntimeException {

    public PaymentProcessingException(String message) {
        super(message);
    }

    public PaymentProcessingException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

Usage:

```java
try {
    // Call payment gateway
} catch (Exception ex) {

    throw new PaymentProcessingException(
        "Unable to process payment",
        ex
    );
}
```

### 6.4 Custom Exception Design Best Practices

- Choose meaningful exception names.
- Extend `Exception` for checked exceptions or `RuntimeException` for unchecked exceptions.
- Provide constructors for messages and causes.
- Preserve the original cause when wrapping exceptions.
- Do not expose passwords, tokens, or sensitive information in messages.
- Avoid creating unnecessary custom exceptions for every possible failure.
- Use specific exception types instead of generic `Exception`.

---

## 7. throw vs throws

Both `throw` and `throws` are used in Java exception handling, but they serve different purposes.

### throw

The `throw` keyword is used to explicitly throw an exception object.

It is used inside a method, constructor, or block.

Syntax:

```java
throw new ExceptionType("Error message");
```

Example:

```java
public class ThrowExample {

    public static void validateAge(int age) {

        if (age < 18) {
            throw new IllegalArgumentException(
                "Age must be at least 18"
            );
        }
    }
}
```

### throws

The `throws` keyword is used in a method or constructor declaration to specify exceptions that may be propagated to the caller.

Syntax:

```java
public void methodName() throws IOException {
    // Method implementation
}
```

Example:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class ThrowsExample {

    public String readFile(String fileName)
            throws IOException {

        return Files.readString(Path.of(fileName));
    }
}
```

### Comparison

| Feature | throw | throws |
|---|---|---|
| Purpose | Explicitly throws an exception | Declares possible exceptions |
| Location | Inside method or block | Method or constructor declaration |
| Followed by | Exception object | Exception class names |
| Number | Throws one exception object at a time | Can declare multiple exception types |
| Execution | Transfers control to exception handling | Does not itself throw an exception |

Example with both:

```java
public class Example {

    public static void validate(int value)
            throws Exception {

        if (value < 0) {
            throw new Exception("Negative value");
        }
    }
}
```

**Interview Point:** Declaring an exception using `throws` does not mean the exception will definitely occur. It only communicates that the method may propagate that exception.

---

## 8. try-catch-finally

Java provides `try`, `catch`, and `finally` blocks to handle exceptions and perform cleanup operations.

### try Block

Contains code that may generate an exception.

### catch Block

Handles an exception thrown from the associated `try` block.

### finally Block

Contains cleanup code that normally executes whether the try block completes successfully or an exception is thrown.

Example:

```java
public class TryCatchFinallyExample {

    public static void main(String[] args) {

        try {
            int result = 10 / 0;
            System.out.println(result);

        } catch (ArithmeticException ex) {
            System.out.println("Division by zero");

        } finally {
            System.out.println("Finally block executed");
        }

        System.out.println("Program completed");
    }
}
```

Output:

```text
Division by zero
Finally block executed
Program completed
```

### Multiple catch Blocks

A single `try` block can have multiple `catch` blocks.

```java
public class MultipleCatchExample {

    public static void main(String[] args) {

        try {

            int[] numbers = {10, 20, 30};

            int result = numbers[5] / 0;

            System.out.println(result);

        } catch (ArrayIndexOutOfBoundsException ex) {

            System.out.println("Invalid array index");

        } catch (ArithmeticException ex) {

            System.out.println("Arithmetic error");

        } catch (Exception ex) {

            System.out.println("Unexpected exception");
        }
    }
}
```

Only the first matching catch block executes.

### Important Rules

1. A `try` block must be followed by at least one `catch` block or a `finally` block.
2. Multiple catch blocks are allowed.
3. A `finally` block is optional.
4. A `catch` block must follow its associated `try` block.
5. More specific exception types must appear before their parent exception types.
6. A `finally` block normally executes even if a `return` statement appears in the try or catch block.

### Finally with Return

```java
public class FinallyReturnExample {

    public static int calculate() {

        try {
            return 10;

        } finally {
            System.out.println("Finally executed");
        }
    }

    public static void main(String[] args) {

        System.out.println(calculate());
    }
}
```

Output:

```text
Finally executed
10
```

The return value is determined by the `try` block, but the `finally` block executes before the method completes.

**Important:** Avoid returning from a `finally` block. A return in `finally` can override a return from `try` or `catch`, and can even suppress an exception.

### Does Finally Always Execute?

No. A `finally` block normally executes, but there are situations where it may not execute:

- JVM terminates abruptly.
- `System.exit()` terminates the JVM.
- The process is forcibly killed.
- The machine or runtime crashes.

Also, do not rely on `finally` as the only resource-cleanup mechanism when try-with-resources is available.

---

## 9. Multi-catch

Multi-catch was introduced in Java 7.

It allows multiple exception types to be handled by a single catch block using the `|` operator.

Example without multi-catch:

```java
try {

    // Some operation

} catch (IOException ex) {

    System.out.println("Operation failed");

} catch (SQLException ex) {

    System.out.println("Operation failed");
}
```

Using multi-catch:

```java
try {

    // Some operation

} catch (IOException | SQLException ex) {

    System.out.println("Operation failed");
}
```

### Benefits

- Reduces duplicate catch blocks.
- Improves code readability.
- Makes common exception handling easier.

### Important Rules

- Exception types in a multi-catch must not be related through inheritance.
- A multi-catch parameter is implicitly final, so it cannot be reassigned.

Invalid example:

```java
try {

    // Some operation

} catch (Exception | IOException ex) {

    // Compilation error
}
```

`IOException` is already a subclass of `Exception`, so both types cannot be listed together.

Another invalid example:

```java
try {

    // Some operation

} catch (IOException | SQLException ex) {

    ex = new IOException(); // Compilation error
}
```

---

## 10. Try-with-resources

Try-with-resources was introduced in Java 7.

It automatically closes resources after the try block completes, whether execution succeeds or an exception occurs.

A resource must implement `AutoCloseable`. The commonly used `Closeable` interface extends `AutoCloseable`.

Examples:

- FileInputStream
- FileOutputStream
- BufferedReader
- BufferedWriter
- Connection
- PreparedStatement
- ResultSet

### Traditional Approach

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class TraditionalResourceExample {

    public static void main(String[] args) {

        BufferedReader reader = null;

        try {

            reader = new BufferedReader(
                new FileReader("data.txt")
            );

            System.out.println(reader.readLine());

        } catch (IOException ex) {

            ex.printStackTrace();

        } finally {

            if (reader != null) {

                try {
                    reader.close();

                } catch (IOException ex) {
                    ex.printStackTrace();
                }
            }
        }
    }
}
```

This approach requires manual resource management.

### Try-with-resources Approach

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class TryWithResourcesExample {

    public static void main(String[] args) {

        try (BufferedReader reader =
                 new BufferedReader(
                     new FileReader("data.txt")
                 )) {

            System.out.println(reader.readLine());

        } catch (IOException ex) {

            ex.printStackTrace();
        }
    }
}
```

The reader is automatically closed when execution leaves the try block.

### Multiple Resources

Multiple resources can be declared in a single try-with-resources statement.

```java
try (
    FileReader fileReader = new FileReader("data.txt");
    BufferedReader bufferedReader =
        new BufferedReader(fileReader)
) {

    System.out.println(bufferedReader.readLine());

} catch (IOException ex) {

    ex.printStackTrace();
}
```

Resources are closed in the reverse order of their declaration.

In this example:

1. `bufferedReader` closes first.
2. `fileReader` closes second.

### Existing Effectively Final Resources

Since Java 9, an existing final or effectively final variable can be used as a resource.

```java
BufferedReader reader =
    new BufferedReader(new FileReader("data.txt"));

try (reader) {

    System.out.println(reader.readLine());
}
```

An effectively final variable is one that is not reassigned after initialization.

### Custom AutoCloseable Resource

```java
public class DatabaseResource implements AutoCloseable {

    public void connect() {
        System.out.println("Database connected");
    }

    @Override
    public void close() {
        System.out.println("Database connection closed");
    }
}
```

Usage:

```java
public class Main {

    public static void main(String[] args) {

        try (DatabaseResource resource =
                 new DatabaseResource()) {

            resource.connect();

        } catch (Exception ex) {

            ex.printStackTrace();
        }
    }
}
```

### Benefits

- Automatic resource cleanup.
- Less boilerplate code.
- Reduces resource leaks.
- Handles cleanup even when exceptions occur.
- Provides predictable resource-closing behavior.

**Interview Point:** Try-with-resources is generally preferred over manual cleanup in `finally` for resources implementing `AutoCloseable`.

---

## 11. Suppressed Exceptions

Suppressed exceptions are exceptions that occur while another exception is already being thrown.

They are particularly important in try-with-resources.

Consider this situation:

1. An exception occurs inside the try block.
2. Java attempts to close the resource.
3. The resource's `close()` method also throws an exception.
4. The original exception remains the primary exception.
5. The exception thrown during closing becomes a suppressed exception.

Example:

```java
public class MyResource implements AutoCloseable {

    public void execute() throws Exception {

        throw new Exception("Execution failed");
    }

    @Override
    public void close() throws Exception {

        throw new Exception("Resource closing failed");
    }
}
```

Usage:

```java
public class SuppressedExceptionExample {

    public static void main(String[] args) {

        try (MyResource resource = new MyResource()) {

            resource.execute();

        } catch (Exception ex) {

            System.out.println(
                "Primary: " + ex.getMessage()
            );

            for (Throwable suppressed :
                    ex.getSuppressed()) {

                System.out.println(
                    "Suppressed: " + suppressed.getMessage()
                );
            }
        }
    }
}
```

Output:

```text
Primary: Execution failed
Suppressed: Resource closing failed
```

### getSuppressed()

The `Throwable` class provides:

```java
Throwable[] getSuppressed()
```

It returns an array containing exceptions suppressed by the current exception.

### addSuppressed()

The `Throwable` class also provides:

```java
void addSuppressed(Throwable exception)
```

It allows an exception to be added manually as a suppressed exception.

Example:

```java
Exception primary =
    new Exception("Main operation failed");

Exception secondary =
    new Exception("Cleanup failed");

primary.addSuppressed(secondary);

for (Throwable ex : primary.getSuppressed()) {
    System.out.println(ex.getMessage());
}
```

### Important Points

- Suppressed exceptions are supported by the `Throwable` class.
- Try-with-resources automatically manages suppressed exceptions.
- The primary exception is the one thrown from the try block.
- Exceptions during resource closing are attached as suppressed exceptions when a primary exception already exists.
- Suppressed exceptions are useful for diagnosing cleanup failures.

---

## 12. Exception Propagation

Exception propagation means an exception moves up the method call stack until a matching exception handler is found.

If a method does not handle an exception, it can propagate to its caller.

For checked exceptions, the method must catch the exception or declare it using `throws`.

For unchecked exceptions, declaration is not required.

### Example

```java
public class ExceptionPropagationExample {

    static void method3() {

        int result = 10 / 0;
    }

    static void method2() {

        method3();
    }

    static void method1() {

        method2();
    }

    public static void main(String[] args) {

        try {

            method1();

        } catch (ArithmeticException ex) {

            System.out.println(
                "Exception handled in main"
            );
        }
    }
}
```

Execution flow:

```text
main()
  |
  |-- method1()
        |
        |-- method2()
              |
              |-- method3()
                    |
                    |-- ArithmeticException
                          |
                          |-- Propagates to method2()
                          |
                          |-- Propagates to method1()
                          |
                          |-- Propagates to main()
                                |
                                |-- Exception handled
```

### Checked Exception Propagation

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class CheckedPropagationExample {

    static String method3() throws IOException {

        return Files.readString(Path.of("data.txt"));
    }

    static String method2() throws IOException {

        return method3();
    }

    static String method1() throws IOException {

        return method2();
    }

    public static void main(String[] args) {

        try {

            String data = method1();
            System.out.println(data);

        } catch (IOException ex) {

            System.out.println("Unable to read file");
        }
    }
}
```

Each method declares the checked exception because it does not handle it.

### Important Points

- Exception propagation follows the method call stack.
- The first matching catch block handles the exception.
- If no matching handler exists, the current thread terminates after the uncaught exception is reported.
- Checked exceptions must be caught or declared.
- Unchecked exceptions can propagate without a `throws` declaration.

---

## 13. Exception Chaining

Exception chaining means wrapping one exception inside another while preserving the original cause.

It is useful when an application needs to translate low-level technical exceptions into higher-level business or application exceptions.

Example:

A database layer throws `SQLException`, but the service layer wants to expose a meaningful `PaymentProcessingException`.

### Example

```java
public class PaymentProcessingException
        extends RuntimeException {

    public PaymentProcessingException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

Service implementation:

```java
import java.sql.SQLException;

public class PaymentService {

    public void processPayment() {

        try {

            // Simulate database failure
            throw new SQLException(
                "Database connection failed"
            );

        } catch (SQLException ex) {

            throw new PaymentProcessingException(
                "Unable to process payment",
                ex
            );
        }
    }
}
```

Caller:

```java
public class Main {

    public static void main(String[] args) {

        PaymentService service = new PaymentService();

        try {

            service.processPayment();

        } catch (PaymentProcessingException ex) {

            System.out.println(ex.getMessage());

            System.out.println(
                "Root cause: " + ex.getCause().getMessage()
            );
        }
    }
}
```

Output:

```text
Unable to process payment
Root cause: Database connection failed
```

### Important Methods

| Method | Purpose |
|---|---|
| getCause() | Returns the original cause of an exception |
| initCause() | Sets the cause of an exception when permitted |
| getMessage() | Returns the exception message |
| printStackTrace() | Prints exception details and stack trace |

### Why Exception Chaining Is Useful

- Preserves the original technical failure.
- Provides meaningful application-level exceptions.
- Separates infrastructure errors from business errors.
- Helps debugging and root-cause analysis.
- Prevents losing important diagnostic information.

**Best Practice:** Always preserve the original cause when translating an exception unless there is a deliberate reason not to.

---

## 14. Stack Trace Analysis

A stack trace shows the sequence of method calls that led to an exception.

It is one of the most important tools for debugging Java applications.

Example:

```java
public class StackTraceExample {

    static void method3() {

        String name = null;

        name.length();
    }

    static void method2() {

        method3();
    }

    static void method1() {

        method2();
    }

    public static void main(String[] args) {

        method1();
    }
}
```

Possible output:

```text
Exception in thread "main"
java.lang.NullPointerException

    at StackTraceExample.method3(StackTraceExample.java:7)
    at StackTraceExample.method2(StackTraceExample.java:12)
    at StackTraceExample.method1(StackTraceExample.java:16)
    at StackTraceExample.main(StackTraceExample.java:22)
```

### How to Read a Stack Trace

Consider:

```text
java.lang.NullPointerException:
Cannot invoke "String.length()" because "name" is null

    at UserService.getUserName(UserService.java:25)
    at UserController.getUser(UserController.java:18)
    at Main.main(Main.java:10)
```

Interpretation:

| Stack Trace Element | Meaning |
|---|---|
| NullPointerException | Exception type |
| Cannot invoke String.length() | Description of the failure |
| UserService.java:25 | Location where the exception occurred |
| UserController.java:18 | Caller of the service method |
| Main.java:10 | Higher-level caller |

### Step-by-Step Debugging Approach

1. Identify the exception type.
2. Read the exception message.
3. Locate the first relevant application-code stack frame.
4. Open the corresponding source file and line number.
5. Identify the method arguments, object state, and input data.
6. Trace the calling methods to understand how execution reached that line.
7. Identify the root cause rather than simply fixing the line where the exception appeared.
8. Add validation, handling, or correction at the appropriate layer.
9. Reproduce and test the failure scenario.

### Printing Stack Traces

```java
try {

    // Application operation

} catch (Exception ex) {

    ex.printStackTrace();
}
```

`printStackTrace()` is useful during local debugging, but production applications should generally use a logging framework.

Example:

```java
private static final Logger logger =
    LoggerFactory.getLogger(UserService.class);

try {

    // Application operation

} catch (Exception ex) {

    logger.error("User operation failed", ex);
}
```

Passing the exception object to the logger preserves its stack trace and cause information.

### Root Cause vs Stack Trace

A stack trace shows where an exception occurred and how execution reached that point.

The root cause explains why the failure occurred.

Example:

```text
PaymentProcessingException
    caused by SQLException
        caused by SQL connection timeout
```

The root cause may be a database connectivity problem rather than a defect in the payment service itself.

### Common Production Debugging Mistakes

- Looking only at the last line of the stack trace.
- Ignoring the `Caused by` section.
- Catching an exception without logging or handling it.
- Logging only `ex.getMessage()` and losing the stack trace.
- Replacing an exception without preserving its cause.
- Returning generic error messages that hide the actual failure from internal logs.
- Exposing internal stack traces to API consumers.

---

## 15. Exception Handling in Spring Boot Applications

In enterprise Java applications, exception handling should be organized into appropriate layers.

A typical Spring Boot request flow:

```text
Client
  |
  v
Controller
  |
  v
Service
  |
  v
Repository
  |
  v
Database
```

Each layer should handle or translate exceptions according to its responsibility.

### 15.1 Service Layer Custom Exception

```java
@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User getUser(Long userId) {

        return userRepository.findById(userId)
            .orElseThrow(() ->
                new UserNotFoundException(
                    "User not found: " + userId
                )
            );
    }
}
```

Custom exception:

```java
public class UserNotFoundException
        extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

### 15.2 Global Exception Handling

Spring Boot provides `@ControllerAdvice` and `@ExceptionHandler` for centralized exception handling.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGenericException(
            Exception ex) {

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body("An unexpected error occurred");
    }
}
```

### Benefits

- Centralized exception handling.
- Consistent API error responses.
- Less repetitive try-catch code in controllers.
- Clear separation of business and presentation concerns.
- Easier maintenance and monitoring.

**Production Best Practice:** Log the full exception internally, but do not expose stack traces, SQL details, internal service names, tokens, or other sensitive information in API responses.

---

## 16. Best Practices for Exception Handling

1. Catch specific exceptions instead of catching generic `Exception` everywhere.
2. Do not swallow exceptions silently.
3. Never use exceptions for normal business control flow.
4. Preserve the original cause when wrapping exceptions.
5. Use custom exceptions for meaningful business failures.
6. Prefer try-with-resources for resource management.
7. Avoid returning from a `finally` block.
8. Do not catch `Error` unless there is an exceptional, carefully justified reason.
9. Log exceptions with their stack traces using a logging framework.
10. Avoid logging sensitive information.
11. Keep exception messages clear and actionable.
12. Handle exceptions at the layer that has enough information to recover or translate them.
13. Do not log and rethrow the same exception at every application layer; this can create duplicate logs.
14. Use consistent API error responses in distributed applications.
15. Distinguish between validation errors, business errors, infrastructure failures, and unexpected programming errors.

---

## 17. Common Interview Questions and Answers

### Q1. What is the difference between Error and Exception?

`Error` represents serious JVM or system-level problems, such as `OutOfMemoryError` and `StackOverflowError`. `Exception` represents conditions an application may handle, such as `IOException`, `SQLException`, or `NullPointerException`.

### Q2. What is the difference between checked and unchecked exceptions?

Checked exceptions are verified by the compiler and must be caught or declared. Unchecked exceptions are not subject to this requirement and generally represent programming errors or invalid application states.

### Q3. Is NullPointerException checked or unchecked?

`NullPointerException` is unchecked because it extends `RuntimeException`.

### Q4. Can we throw a checked exception without using throws?

Yes, if the exception is handled inside the method using `try-catch`. Otherwise, it must be declared using `throws` so the caller can handle or propagate it.

### Q5. Can we have multiple catch blocks?

Yes. A try block can have multiple catch blocks. More specific exceptions must be caught before their parent exception types.

### Q6. Can we write try without catch?

Yes. A try block can be followed by a `finally` block without a catch block. Try-with-resources can also be used with a `finally` block and without a catch block.

### Q7. Can finally execute without an exception?

Yes. The finally block normally executes whether an exception occurs or not.

### Q8. Does finally always execute?

No. It normally executes, but not when the JVM or process terminates abruptly, such as through `System.exit()` or a forced process kill.

### Q9. What happens if both try and finally return values?

The return statement in `finally` overrides the return from `try`. This is why returning from `finally` is strongly discouraged.

### Q10. What is the difference between throw and throws?

`throw` explicitly throws an exception object. `throws` declares exception types that a method may propagate to its caller.

### Q11. What is a custom exception?

A custom exception is an application-defined exception class used to represent domain-specific or business-specific failures.

### Q12. What is exception propagation?

Exception propagation is the process of passing an unhandled exception up the method call stack until a matching exception handler is found.

### Q13. What is exception chaining?

Exception chaining is wrapping one exception inside another while preserving the original exception as the cause.

### Q14. What is try-with-resources?

It is a Java feature that automatically closes resources implementing `AutoCloseable` when execution leaves the try block.

### Q15. What are suppressed exceptions?

Suppressed exceptions are additional exceptions that occur while another exception is already being thrown. They are particularly useful for representing resource-closing failures in try-with-resources.

### Q16. What is the difference between final, finally, and finalize?

| Keyword/Method | Purpose |
|---|---|
| final | Prevents reassignment, overriding, or inheritance depending on its usage |
| finally | Executes cleanup code after try/catch under normal JVM execution |
| finalize() | Legacy garbage-collection-related method; deprecated for removal and should not be used for resource cleanup |

### Q17. Can we catch multiple exceptions in one catch block?

Yes. Java 7 introduced multi-catch using the `|` operator.

```java
catch (IOException | SQLException ex) {
    System.out.println(ex.getMessage());
}
```

The exception types cannot have a parent-child relationship.

### Q18. What happens when an exception is not handled?

If no matching handler exists in the current thread's call stack, the thread terminates after the uncaught exception is reported. In a Java application, this does not necessarily terminate every other thread.

### Q19. What is the difference between getMessage() and printStackTrace()?

- `getMessage()` returns the exception message.
- `printStackTrace()` prints the exception, its stack trace, and available cause/suppressed exception information.

### Q20. Why should we avoid catching generic Exception?

Catching generic `Exception` can hide different failure conditions and make recovery difficult. Catch specific exceptions whenever possible. A broad catch may still be appropriate at a top-level boundary for logging and controlled error responses.

---

## 18. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Throwable | Root class of Java exception hierarchy |
| Error | Serious JVM/system-level problem |
| Exception | Application-level exceptional condition |
| Checked exception | Must be caught or declared |
| Unchecked exception | No compiler requirement to catch or declare |
| RuntimeException | Parent class of unchecked exceptions |
| Custom exception | Application-defined exception |
| throw | Explicitly throws an exception object |
| throws | Declares possible exceptions |
| try | Contains potentially failing code |
| catch | Handles exceptions |
| finally | Performs cleanup under normal execution |
| Multi-catch | Handles multiple unrelated exception types in one catch |
| Try-with-resources | Automatically closes AutoCloseable resources |
| Suppressed exception | Secondary exception retained alongside a primary exception |
| Propagation | Exception moves up the method call stack |
| Chaining | Wraps an exception while preserving its cause |
| Stack trace | Shows method-call sequence leading to an exception |

### Important Java Versions

| Feature | Introduced |
|---|---|
| Basic exception handling | Java 1.0 |
| Multi-catch | Java 7 |
| Try-with-resources | Java 7 |
| Suppressed exceptions support | Java 7 |
| Effectively final resource variables in try-with-resources | Java 9 |

### Key Takeaways

- `Throwable` is the root of Java's exception hierarchy.
- `Error` and `Exception` are its two main branches.
- Checked exceptions require handling or declaration.
- Unchecked exceptions do not require compiler-enforced handling.
- `throw` creates or throws an exception; `throws` declares possible exceptions.
- `finally` is useful for cleanup, but try-with-resources is preferred for `AutoCloseable` resources.
- Exception chaining preserves the original technical cause.
- Stack trace analysis is essential for production debugging.
- In Spring Boot, use custom business exceptions and centralized exception handling for consistent API responses.

# 3.2 Enterprise Exception Architecture

## 1. Introduction to Enterprise Exception Architecture

Enterprise Exception Architecture is the systematic design of how exceptions are created, classified, propagated, translated, logged, and returned across different layers of an enterprise application.

In a simple Java application, a `try-catch` block may be sufficient. However, enterprise applications contain multiple layers and integrations:

- REST Controllers
- Service Layer
- Domain Layer
- Repository Layer
- Database
- External APIs
- Message Brokers
- Authentication and Authorization
- Distributed Microservices

Each layer can generate different types of failures.

A well-designed exception architecture ensures:

1. Every failure has a meaningful classification.
2. Exceptions are handled at the appropriate application boundary.
3. Internal technical details are not exposed to clients.
4. API responses follow a consistent structure.
5. Original exception causes are preserved.
6. Exceptions are logged with sufficient diagnostic information.
7. Business failures are distinguished from infrastructure failures.

### Typical Enterprise Exception Flow

```text
                   Client
                     |
                     v
              REST Controller
                     |
                     v
                Service Layer
                     |
                     v
                Domain Layer
                     |
                     v
               Repository Layer
                     |
                     v
                  Database

External API / Kafka / Redis
          |
          v
   Integration Layer

All exceptions
      |
      v
Exception Translation
      |
      v
Centralized Exception Handler
      |
      v
Standardized Error Response
      |
      v
     Client
```

### Example

Consider a banking application that processes money transfers.

Different failures can occur:

| Failure | Exception Category |
|---|---|
| Insufficient account balance | Business Exception |
| Invalid account number | Validation Exception |
| Database connection unavailable | Infrastructure Exception |
| Payment gateway timeout | Integration Exception |
| User does not have transfer permission | Security Exception |

These failures should not be treated identically because they have different meanings, recovery strategies, and HTTP status codes.

---

## 2. Business Exceptions

Business exceptions represent failures caused by business rules or domain-specific conditions.

They indicate that an operation cannot be completed because a business rule has been violated.

Business exceptions are generally expected application conditions rather than unexpected technical failures.

### Examples

In a banking application:

- Insufficient account balance.
- Account is inactive.
- Transaction limit exceeded.
- Account is blocked.
- Duplicate payment request.
- Withdrawal amount exceeds the allowed limit.

In an e-commerce application:

- Product is out of stock.
- Order cannot be cancelled.
- Coupon has expired.
- Payment is already completed.
- Customer has exceeded the purchase limit.

### 2.1 Creating a Business Exception

```java
public class BusinessException extends RuntimeException {

    private final String errorCode;

    public BusinessException(
            String errorCode,
            String message) {

        super(message);
        this.errorCode = errorCode;
    }

    public String getErrorCode() {
        return errorCode;
    }
}
```

Specific business exception:

```java
public class InsufficientBalanceException
        extends BusinessException {

    public InsufficientBalanceException() {

        super(
            "ACCOUNT_INSUFFICIENT_BALANCE",
            "Insufficient account balance"
        );
    }
}
```

### 2.2 Using Business Exceptions in Service Layer

```java
@Service
public class AccountService {

    public void withdraw(
            double balance,
            double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Withdrawal amount must be positive"
            );
        }

        if (amount > balance) {
            throw new InsufficientBalanceException();
        }

        System.out.println("Withdrawal successful");
    }
}
```

### 2.3 Business Exception Characteristics

- Represents a violated business rule.
- Usually does not indicate a programming defect.
- Should contain a meaningful business error code.
- Can be returned to the client using an appropriate HTTP status.
- Should not expose internal infrastructure details.
- Should be handled consistently across the application.

**Interview Point:** A business exception is different from a technical exception. Insufficient balance is a valid business condition, whereas a database connection failure is an infrastructure problem.

---

## 3. Validation Exceptions

Validation exceptions occur when input data does not satisfy the application's validation rules.

Validation can happen at different levels:

1. Request validation.
2. Domain validation.
3. Business validation.
4. Database constraint validation.

### Examples

- Required field is missing.
- Email address has an invalid format.
- Age is outside the allowed range.
- Amount is negative.
- Account number has an invalid length.
- Request contains an invalid date.
- Mandatory API parameter is missing.

### 3.1 Custom Validation Exception

```java
public class ValidationException extends RuntimeException {

    private final String errorCode;

    public ValidationException(
            String errorCode,
            String message) {

        super(message);
        this.errorCode = errorCode;
    }

    public String getErrorCode() {
        return errorCode;
    }
}
```

### 3.2 Spring Boot Request Validation

Spring Boot applications commonly use Jakarta Bean Validation annotations.

```java
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

public class UserRequest {

    @NotBlank(message = "Name is required")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;

    @NotNull(message = "Age is required")
    private Integer age;

    // Getters and setters
}
```

Controller:

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public ResponseEntity<String> createUser(
            @Valid @RequestBody UserRequest request) {

        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body("User created successfully");
    }
}
```

When request validation fails, Spring MVC raises `MethodArgumentNotValidException`.

### 3.3 Common Validation Annotations

| Annotation | Purpose |
|---|---|
| @NotNull | Value must not be null |
| @NotBlank | String must not be null and must contain a non-whitespace character |
| @NotEmpty | String or collection must not be empty |
| @Size | Validates size or length |
| @Min | Minimum numeric value |
| @Max | Maximum numeric value |
| @Email | Validates email format |
| @Pattern | Validates against a regular expression |
| @Positive | Number must be greater than zero |
| @PositiveOrZero | Number must be zero or positive |

### 3.4 Validation vs Business Exceptions

| Validation Exception | Business Exception |
|---|---|
| Invalid input data | Business rule violation |
| Often occurs at API boundary | Often occurs in service/domain layer |
| Example: missing email | Example: account is inactive |
| Example: negative amount | Example: withdrawal exceeds available balance |
| Common HTTP status: 400 | Common HTTP status: 409 or another domain-appropriate status |

**Important:** The distinction depends on the application contract. For example, an invalid amount format is a request validation failure, while an amount exceeding a customer's permitted transaction limit is usually a business failure.

---

## 4. Infrastructure Exceptions

Infrastructure exceptions represent failures in the technical infrastructure required by an application.

These failures are generally outside the direct control of business logic.

### Examples

- Database connection failure.
- Redis unavailable.
- Kafka broker unavailable.
- Connection pool exhausted.
- Disk I/O failure.
- File system unavailable.
- Network connectivity failure.
- Internal service timeout.
- Message broker connection failure.

### 4.1 Infrastructure Exception Hierarchy

```text
InfrastructureException
|
|-- DatabaseException
|   |-- DatabaseConnectionException
|   |-- DatabaseQueryException
|
|-- CacheException
|   |-- CacheConnectionException
|
|-- MessagingException
|   |-- MessagePublishingException
|
|-- StorageException
    |-- FileStorageException
```

### 4.2 Custom Infrastructure Exception

```java
public class InfrastructureException
        extends RuntimeException {

    public InfrastructureException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

Database-specific exception:

```java
public class DatabaseException
        extends InfrastructureException {

    public DatabaseException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

### 4.3 Exception Translation Example

```java
@Repository
public class AccountRepositoryAdapter {

    private final JdbcTemplate jdbcTemplate;

    public AccountRepositoryAdapter(
            JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;
    }

    public Account findAccount(Long accountId) {

        try {

            return jdbcTemplate.queryForObject(
                "SELECT * FROM accounts WHERE id = ?",
                new AccountRowMapper(),
                accountId
            );

        } catch (DataAccessException ex) {

            throw new DatabaseException(
                "Unable to retrieve account",
                ex
            );
        }
    }
}
```

Spring's `DataAccessException` hierarchy already translates many persistence technology-specific exceptions into a consistent unchecked exception hierarchy.

A custom adapter exception should be introduced only when it adds meaningful application-level classification or abstraction.

### 4.4 Handling Infrastructure Failures

Possible strategies:

- Retry transient failures.
- Apply connection and read timeouts.
- Use circuit breakers.
- Use fallback mechanisms where appropriate.
- Monitor database and broker availability.
- Configure connection pools correctly.
- Preserve the original exception cause.
- Return a generic service error to external clients.

**Important:** Do not retry every infrastructure exception. Retrying a permanent SQL syntax error, invalid configuration, or invalid request will not solve the problem.

---

## 5. Integration Exceptions

Integration exceptions occur when an application communicates with external systems or other microservices and the integration fails.

Integration failures can happen due to:

- External API errors.
- Network timeouts.
- Authentication failures with external services.
- Invalid external responses.
- Third-party service unavailability.
- Message publishing failures.
- Message consumption failures.
- Rate limits.
- Serialization or deserialization errors.

### Examples

A payment application integrates with an external payment gateway.

Possible failures:

| Scenario | Integration Failure |
|---|---|
| Payment gateway is unavailable | Service unavailable |
| Gateway does not respond in time | Timeout |
| Gateway returns HTTP 500 | External service error |
| Gateway returns HTTP 429 | Rate limit exceeded |
| Gateway response is invalid JSON | Response parsing failure |
| Gateway credentials are invalid | External authentication failure |

### 5.1 Integration Exception

```java
public class IntegrationException extends RuntimeException {

    private final String errorCode;

    public IntegrationException(
            String errorCode,
            String message,
            Throwable cause) {

        super(message, cause);
        this.errorCode = errorCode;
    }

    public String getErrorCode() {
        return errorCode;
    }
}
```

### 5.2 Payment Gateway Example

```java
@Service
public class PaymentGatewayService {

    private final RestClient restClient;

    public PaymentGatewayService(RestClient restClient) {
        this.restClient = restClient;
    }

    public String initiatePayment(PaymentRequest request) {

        try {

            return restClient.post()
                .uri("/payments")
                .body(request)
                .retrieve()
                .body(String.class);

        } catch (RestClientException ex) {

            throw new IntegrationException(
                "PAYMENT_GATEWAY_FAILURE",
                "Payment gateway request failed",
                ex
            );
        }
    }
}
```

This example translates Spring's client exception into an application-level integration exception. In production, different HTTP outcomes should be classified more precisely when the application needs different retry or recovery behavior.

### 5.3 Integration Exception Handling Strategies

| Failure | Possible Strategy |
|---|---|
| Connection timeout | Retry with a bounded policy |
| HTTP 429 | Respect Retry-After and rate limits |
| HTTP 5xx | Retry if operation is safe |
| HTTP 4xx | Usually correct the request or credentials |
| Invalid response | Log and investigate contract mismatch |
| External service unavailable | Circuit breaker and controlled fallback |

### 5.4 Important Distributed-System Considerations

**Timeouts:** Never allow an external request to wait indefinitely.

**Retries:** Use bounded retries with exponential backoff and jitter.

**Idempotency:** Retrying payment or order operations must not create duplicate transactions.

**Circuit Breaker:** Temporarily stops calls to a failing external service to prevent cascading failures.

**Correlation ID:** Identifies related requests across multiple services.

**Dead Letter Queue:** Stores messages that cannot be successfully processed after configured attempts.

**Interview Point:** Integration exceptions should preserve external failure details internally while exposing only safe, standardized errors to API consumers.

---

## 6. Security Exceptions

Security exceptions occur when authentication, authorization, or access-control requirements are not satisfied.

### Authentication vs Authorization

**Authentication:** Determines who the user is.

Examples:
- Invalid username or password.
- Expired JWT.
- Invalid access token.
- Missing authentication credentials.

**Authorization:** Determines whether the authenticated user has permission to perform an operation.

Examples:
- User does not have ADMIN role.
- User cannot access another customer's account.
- User lacks permission to approve a transaction.
- Resource-level access is denied.

### 6.1 Common Security Exceptions in Spring Security

| Exception | Meaning |
|---|---|
| AuthenticationException | Authentication failure |
| BadCredentialsException | Invalid credentials |
| UsernameNotFoundException | User could not be found during authentication |
| InsufficientAuthenticationException | Authentication level is insufficient |
| AccessDeniedException | Authenticated user lacks permission |
| AuthenticationCredentialsNotFoundException | Required authentication credentials are missing |

### 6.2 Security Exception Hierarchy

```text
SecurityException
|
|-- AuthenticationException
|   |-- BadCredentialsException
|   |-- InsufficientAuthenticationException
|
|-- AccessDeniedException
```

This is a conceptual application-level hierarchy. Spring Security's `AuthenticationException` and `AccessDeniedException` have different parent classes and should be handled using their respective security mechanisms.

### 6.3 Spring Security Exception Handling

Spring Security provides:

- `AuthenticationEntryPoint`: Handles authentication failures for requests requiring authentication.
- `AccessDeniedHandler`: Handles authorization failures for authenticated users.

Example:

```java
@Component
public class CustomAuthenticationEntryPoint
        implements AuthenticationEntryPoint {

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException ex)
            throws IOException {

        response.setStatus(
            HttpServletResponse.SC_UNAUTHORIZED
        );

        response.setContentType("application/json");

        response.getWriter().write("""
            {
                "errorCode": "AUTHENTICATION_FAILED",
                "message": "Authentication is required"
            }
            """);
    }
}
```

Access denied handler:

```java
@Component
public class CustomAccessDeniedHandler
        implements AccessDeniedHandler {

    @Override
    public void handle(
            HttpServletRequest request,
            HttpServletResponse response,
            AccessDeniedException ex)
            throws IOException {

        response.setStatus(
            HttpServletResponse.SC_FORBIDDEN
        );

        response.setContentType("application/json");

        response.getWriter().write("""
            {
                "errorCode": "ACCESS_DENIED",
                "message": "You do not have permission"
            }
            """);
    }
}
```

Configuration:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final CustomAuthenticationEntryPoint entryPoint;
    private final CustomAccessDeniedHandler deniedHandler;

    public SecurityConfig(
            CustomAuthenticationEntryPoint entryPoint,
            CustomAccessDeniedHandler deniedHandler) {

        this.entryPoint = entryPoint;
        this.deniedHandler = deniedHandler;
    }

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(entryPoint)
                .accessDeniedHandler(deniedHandler)
            )
            .build();
    }
}
```

### 6.4 HTTP Status Codes

| Scenario | HTTP Status |
|---|---|
| Missing or invalid authentication | 401 Unauthorized |
| Authenticated user lacks permission | 403 Forbidden |
| Resource does not exist | 404 Not Found |
| Invalid request | 400 Bad Request |

**Security Best Practices:**

- Never return passwords, tokens, or secret keys in error responses.
- Avoid revealing whether a username exists during authentication.
- Do not expose internal stack traces.
- Log security failures appropriately.
- Avoid logging sensitive authentication headers.
- Apply rate limiting to sensitive authentication endpoints.

---

## 7. Domain-Specific Exception Hierarchy

A domain-specific exception hierarchy organizes exceptions according to the application's business domain.

It improves maintainability and makes exception handling more consistent.

Instead of creating unrelated exceptions across multiple services, define a common hierarchy.

### 7.1 Example: Banking Application

```text
ApplicationException
|
|-- BusinessException
|   |
|   |-- AccountException
|   |   |-- AccountNotFoundException
|   |   |-- AccountBlockedException
|   |
|   |-- TransactionException
|       |-- InsufficientBalanceException
|       |-- TransactionLimitExceededException
|
|-- ValidationException
|   |-- InvalidAccountNumberException
|
|-- InfrastructureException
|   |-- DatabaseException
|   |-- CacheException
|
|-- IntegrationException
|   |-- PaymentGatewayException
|   |-- ExternalBankException
|
|-- ApplicationSecurityException
    |-- InvalidTokenException
    |-- PermissionDeniedException
```

This is a conceptual application hierarchy. Framework exceptions, especially Spring Security exceptions, can remain in their native hierarchies and be translated at the appropriate boundary.

### 7.2 Base Application Exception

```java
public abstract class ApplicationException
        extends RuntimeException {

    private final String errorCode;

    protected ApplicationException(
            String errorCode,
            String message) {

        super(message);
        this.errorCode = errorCode;
    }

    protected ApplicationException(
            String errorCode,
            String message,
            Throwable cause) {

        super(message, cause);
        this.errorCode = errorCode;
    }

    public String getErrorCode() {
        return errorCode;
    }
}
```

### 7.3 Business Exception

```java
public class BusinessException
        extends ApplicationException {

    public BusinessException(
            String errorCode,
            String message) {

        super(errorCode, message);
    }
}
```

### 7.4 Account-Specific Exception

```java
public class AccountNotFoundException
        extends BusinessException {

    public AccountNotFoundException(Long accountId) {

        super(
            "ACCOUNT_NOT_FOUND",
            "Account not found"
        );
    }
}
```

### 7.5 Transaction-Specific Exception

```java
public class InsufficientBalanceException
        extends BusinessException {

    public InsufficientBalanceException() {

        super(
            "INSUFFICIENT_BALANCE",
            "Insufficient balance to complete transaction"
        );
    }
}
```

### Advantages

- Clear exception classification.
- Consistent error-code management.
- Easier centralized exception handling.
- Better domain separation.
- Easier unit testing.
- Improved maintainability.
- Consistent error contracts across microservices.

**Design Consideration:** Avoid overengineering the hierarchy. A separate exception class is useful when it represents a meaningful distinction in handling, recovery, or API behavior. Not every failure needs its own class.

---

## 8. Centralized Exception Handling

Centralized exception handling means managing application exceptions at a common boundary instead of writing repetitive try-catch blocks in every controller.

In Spring Boot, this is commonly implemented using:

- `@ControllerAdvice`
- `@RestControllerAdvice`
- `@ExceptionHandler`

### 8.1 Without Centralized Handling

```java
@RestController
public class UserController {

    @GetMapping("/users/{id}")
    public ResponseEntity<?> getUser(@PathVariable Long id) {

        try {

            // Service call

        } catch (UserNotFoundException ex) {

            return ResponseEntity
                .status(404)
                .body(ex.getMessage());

        } catch (Exception ex) {

            return ResponseEntity
                .status(500)
                .body("Internal error");
        }

        return ResponseEntity.ok("User");
    }
}
```

If every controller contains similar exception handling, the code becomes repetitive and difficult to maintain.

### 8.2 Using @RestControllerAdvice

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<String> handleUserNotFound(
            UserNotFoundException ex) {

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGenericException(
            Exception ex) {

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body("An unexpected error occurred");
    }
}
```

Now controllers can focus on request processing rather than repetitive exception handling.

### 8.3 Centralized Handling with Multiple Exception Types

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(
            BusinessException ex) {

        ErrorResponse response = new ErrorResponse(
            ex.getErrorCode(),
            ex.getMessage()
        );

        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(response);
    }

    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(
            ValidationException ex) {

        ErrorResponse response = new ErrorResponse(
            ex.getErrorCode(),
            ex.getMessage()
        );

        return ResponseEntity
            .badRequest()
            .body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpectedException(
            Exception ex) {

        // Log the complete exception internally.

        ErrorResponse response = new ErrorResponse(
            "INTERNAL_SERVER_ERROR",
            "An unexpected error occurred"
        );

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(response);
    }
}
```

### 8.4 Important Considerations

- Use specific handlers for known application exceptions.
- Keep a generic fallback handler for unexpected failures.
- Avoid returning exception stack traces to clients.
- Log unexpected exceptions internally.
- Preserve appropriate HTTP status codes.
- Handle security-filter exceptions using Spring Security's security handlers.
- Consider validation exceptions generated by Spring MVC.
- Avoid duplicate logging at multiple layers.

**Important:** `@RestControllerAdvice` handles exceptions raised within the Spring MVC request-processing flow. It does not automatically handle every exception generated by security filters, background jobs, scheduled tasks, Kafka listeners, or asynchronous execution. Those boundaries need appropriate handling mechanisms.

---

## 9. Error Response Standardization

Error response standardization means returning a consistent JSON structure whenever an API request fails.

Without standardization, different endpoints may return different formats.

Example of inconsistent responses:

```json
{
  "error": "User not found"
}
```

Another endpoint:

```json
{
  "message": "Invalid request",
  "status": 400
}
```

Another endpoint:

```json
{
  "exception": "NullPointerException"
}
```

These differences make frontend integration and error handling difficult.

### 9.1 Standard Error Response Structure

A common enterprise error response may contain:

| Field | Purpose |
|---|---|
| timestamp | Time when the error occurred |
| status | HTTP status code |
| errorCode | Application-specific error identifier |
| message | Human-readable error description |
| path | API endpoint that failed |
| traceId | Identifier used to trace the request |
| details | Optional validation or field-level errors |

Example:

```json
{
  "timestamp": "2026-12-13T10:30:00Z",
  "status": 404,
  "errorCode": "USER_NOT_FOUND",
  "message": "User not found",
  "path": "/api/users/101",
  "traceId": "a8f7c91d2e",
  "details": []
}
```

### 9.2 Creating ErrorResponse DTO

```java
import java.time.Instant;
import java.util.List;

public record ErrorResponse(
    Instant timestamp,
    int status,
    String errorCode,
    String message,
    String path,
    String traceId,
    List<FieldErrorDetail> details
) {
}
```

Field-level error:

```java
public record FieldErrorDetail(
    String field,
    String message
) {
}
```

Using a Java record reduces boilerplate for immutable data-carrying objects.

### 9.3 Example Response

For invalid user input:

```json
{
  "timestamp": "2026-12-13T10:30:00Z",
  "status": 400,
  "errorCode": "VALIDATION_FAILED",
  "message": "Request validation failed",
  "path": "/api/users",
  "traceId": "a8f7c91d2e",
  "details": [
    {
      "field": "email",
      "message": "Invalid email format"
    },
    {
      "field": "name",
      "message": "Name is required"
    }
  ]
}
```

### Benefits

- Consistent API contract.
- Easier frontend error handling.
- Better debugging and monitoring.
- Improved API documentation.
- Easier integration between microservices.
- Better client-side error mapping.

### Problem Details Standard

The IETF Problem Details standard, RFC 9457, defines a common representation for HTTP API errors.

Its standard media type is:

```text
application/problem+json
```

Typical fields include:

- `type`
- `title`
- `status`
- `detail`
- `instance`

Applications can add extension properties such as `errorCode` and `traceId`.

Use RFC 9457 when interoperability with a standard HTTP error format is desirable.

---

## 10. Error Codes and Error Messages

Error codes and error messages serve different purposes.

### Error Code

An error code is a stable, machine-readable identifier for a failure.

Examples:

```text
USER_NOT_FOUND
ACCOUNT_INSUFFICIENT_BALANCE
PAYMENT_GATEWAY_TIMEOUT
INVALID_ACCESS_TOKEN
VALIDATION_FAILED
DATABASE_UNAVAILABLE
```

### Error Message

An error message provides a human-readable description.

Examples:

```text
User not found.
Insufficient balance to complete the transaction.
Payment service is temporarily unavailable.
Invalid authentication credentials.
```

### Comparison

| Feature | Error Code | Error Message |
|---|---|---|
| Purpose | Machine-readable identification | Human-readable explanation |
| Stability | Should remain stable | Can change for clarity or localization |
| Used by | Frontend, monitoring, integration logic | Users, developers, support teams |
| Example | USER_NOT_FOUND | User does not exist |
| Localization | Usually language-independent | Can be localized |

### 10.1 Error Code Enum

```java
public enum ErrorCode {

    USER_NOT_FOUND(
        "USER_NOT_FOUND",
        "User not found"
    ),

    INSUFFICIENT_BALANCE(
        "INSUFFICIENT_BALANCE",
        "Insufficient balance"
    ),

    PAYMENT_FAILED(
        "PAYMENT_FAILED",
        "Payment processing failed"
    ),

    VALIDATION_FAILED(
        "VALIDATION_FAILED",
        "Request validation failed"
    );

    private final String code;
    private final String message;

    ErrorCode(String code, String message) {
        this.code = code;
        this.message = message;
    }

    public String getCode() {
        return code;
    }

    public String getMessage() {
        return message;
    }
}
```

### 10.2 Using Error Codes

```java
public class UserNotFoundException
        extends RuntimeException {

    private final ErrorCode errorCode;

    public UserNotFoundException() {

        super(ErrorCode.USER_NOT_FOUND.getMessage());

        this.errorCode = ErrorCode.USER_NOT_FOUND;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }
}
```

### Error Code Design Best Practices

- Use unique error codes.
- Keep codes stable across API versions where possible.
- Use consistent naming conventions.
- Group codes by domain or functional area.
- Avoid exposing internal exception class names as public error codes.
- Separate machine-readable codes from display messages.
- Do not make frontend logic depend on message text.
- Maintain error-code documentation.

Example naming convention:

```text
USER_1001
USER_1002
ACCOUNT_2001
ACCOUNT_2002
PAYMENT_3001
PAYMENT_3002
SECURITY_4001
```

A descriptive convention such as `PAYMENT_GATEWAY_TIMEOUT` is also useful. The important point is consistency.

---

## 11. Exception Translation

Exception translation means converting a low-level exception into a higher-level exception that is meaningful to the current application layer.

It prevents implementation-specific technical details from leaking into business logic.

### Example

A database library throws:

```text
SQLException
```

The repository layer translates it into:

```text
DatabaseException
```

The service layer may translate a database-specific condition into an application-level failure if appropriate.

The controller's exception handler converts it into an HTTP response.

### 11.1 Exception Translation Flow

```text
Database Driver
      |
      v
SQLException
      |
      v
Repository Adapter
      |
      v
DatabaseException
      |
      v
Service Layer
      |
      v
Application-level Exception
      |
      v
Global Exception Handler
      |
      v
HTTP 500 Response
```

### 11.2 Example

```java
public class DatabaseException extends RuntimeException {

    public DatabaseException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

Repository:

```java
@Repository
public class UserRepositoryAdapter {

    private final JdbcTemplate jdbcTemplate;

    public UserRepositoryAdapter(
            JdbcTemplate jdbcTemplate) {

        this.jdbcTemplate = jdbcTemplate;
    }

    public User findUser(Long id) {

        try {

            return jdbcTemplate.queryForObject(
                "SELECT * FROM users WHERE id = ?",
                new UserRowMapper(),
                id
            );

        } catch (DataAccessException ex) {

            throw new DatabaseException(
                "Unable to retrieve user",
                ex
            );
        }
    }
}
```

Global handler:

```java
@ExceptionHandler(DatabaseException.class)
public ResponseEntity<ErrorResponse> handleDatabaseException(
        DatabaseException ex,
        HttpServletRequest request) {

    // Log ex with its cause and request correlation ID.

    ErrorResponse response = new ErrorResponse(
        Instant.now(),
        500,
        "DATABASE_ERROR",
        "Unable to complete the request",
        request.getRequestURI(),
        null,
        List.of()
    );

    return ResponseEntity
        .status(HttpStatus.INTERNAL_SERVER_ERROR)
        .body(response);
}
```

### 11.3 Spring's Persistence Exception Translation

Spring provides persistence exception translation through:

- `@Repository`
- `PersistenceExceptionTranslationPostProcessor`
- `DataAccessException` hierarchy

Spring can translate technology-specific persistence exceptions into its consistent unchecked `DataAccessException` hierarchy.

Examples:

- `DataIntegrityViolationException`
- `DataAccessResourceFailureException`
- `DuplicateKeyException`
- `EmptyResultDataAccessException`

This allows application code to depend less on the underlying persistence technology.

### Benefits of Exception Translation

- Decouples business logic from infrastructure implementation.
- Makes exceptions consistent across technologies.
- Improves abstraction.
- Preserves root-cause information.
- Simplifies centralized exception handling.
- Makes changing infrastructure components easier.

**Important:** Do not translate every exception into a generic application exception. Preserve meaningful distinctions and the original cause.

---

## 12. Avoiding Swallowed Exceptions

A swallowed exception is an exception that is caught but ignored or not properly handled.

This is dangerous because the application may continue execution in an invalid state without reporting the actual failure.

### 12.1 Incorrect Example: Swallowing an Exception

```java
public void processPayment() {

    try {

        // Payment processing logic

    } catch (Exception ex) {

        // Exception ignored
    }

    System.out.println("Payment completed");
}
```

Problem:

- The payment may have failed.
- No error is logged.
- The caller believes processing succeeded.
- Data consistency may be affected.
- Production debugging becomes difficult.

### 12.2 Correct Approach: Log and Rethrow

```java
public void processPayment() {

    try {

        // Payment processing logic

    } catch (Exception ex) {

        logger.error("Payment processing failed", ex);

        throw ex;
    }
}
```

This example assumes the method's exception contract permits the rethrow. If it catches a checked exception, it must handle it or declare it.

### 12.3 Better Approach: Translate and Preserve Cause

```java
public void processPayment() {

    try {

        // Payment processing logic

    } catch (SQLException ex) {

        logger.error("Payment database operation failed", ex);

        throw new PaymentProcessingException(
            "Unable to process payment",
            ex
        );
    }
}
```

### 12.4 When Is Catching Without Rethrowing Acceptable?

An exception can be caught and not rethrown if the application has genuinely handled the failure.

Example:

```java
public Optional<User> findUser(Long id) {

    try {

        return Optional.of(userRepository.findById(id)
            .orElseThrow());

    } catch (NoSuchElementException ex) {

        return Optional.empty();
    }
}
```

Here, absence is deliberately represented as an empty `Optional`, assuming that this is the intended method contract.

Other legitimate examples:

- Applying a documented fallback.
- Retrying a transient operation.
- Converting a known condition into a result type.
- Recording and acknowledging a message after a deliberate recovery action.

### 12.5 Best Practices

- Never leave catch blocks empty.
- Log exceptions when they are handled and the failure remains operationally relevant.
- Rethrow exceptions when the current layer cannot recover.
- Preserve the original cause when wrapping exceptions.
- Avoid logging and rethrowing the same exception at every layer.
- Do not return success after a failed operation.
- Do not silently ignore failed database writes or external API calls.
- Define clear recovery behavior for asynchronous message processing.

---

## 13. Enterprise Exception Architecture: Complete Spring Boot Example

The following example combines custom exceptions, error codes, standardized responses, and centralized exception handling.

### 13.1 Error Code Enum

```java
public enum ErrorCode {

    USER_NOT_FOUND,
    INSUFFICIENT_BALANCE,
    VALIDATION_FAILED,
    DATABASE_ERROR,
    INTERNAL_SERVER_ERROR
}
```

### 13.2 Base Application Exception

```java
public abstract class ApplicationException
        extends RuntimeException {

    private final ErrorCode errorCode;

    protected ApplicationException(
            ErrorCode errorCode,
            String message) {

        super(message);
        this.errorCode = errorCode;
    }

    protected ApplicationException(
            ErrorCode errorCode,
            String message,
            Throwable cause) {

        super(message, cause);
        this.errorCode = errorCode;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }
}
```

### 13.3 Business Exception

```java
public class BusinessException
        extends ApplicationException {

    public BusinessException(
            ErrorCode errorCode,
            String message) {

        super(errorCode, message);
    }
}
```

### 13.4 Specific Exception

```java
public class UserNotFoundException
        extends BusinessException {

    public UserNotFoundException(Long userId) {

        super(
            ErrorCode.USER_NOT_FOUND,
            "User not found"
        );
    }
}
```

### 13.5 Error Response DTO

```java
public record ErrorResponse(
    Instant timestamp,
    int status,
    String errorCode,
    String message,
    String path
) {
}
```

### 13.6 Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger logger =
        LoggerFactory.getLogger(
            GlobalExceptionHandler.class
        );

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleUserNotFound(
            UserNotFoundException ex,
            HttpServletRequest request) {

        ErrorResponse response = new ErrorResponse(
            Instant.now(),
            404,
            ex.getErrorCode().name(),
            ex.getMessage(),
            request.getRequestURI()
        );

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(response);
    }

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(
            BusinessException ex,
            HttpServletRequest request) {

        ErrorResponse response = new ErrorResponse(
            Instant.now(),
            409,
            ex.getErrorCode().name(),
            ex.getMessage(),
            request.getRequestURI()
        );

        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpectedException(
            Exception ex,
            HttpServletRequest request) {

        logger.error("Unexpected application error", ex);

        ErrorResponse response = new ErrorResponse(
            Instant.now(),
            500,
            ErrorCode.INTERNAL_SERVER_ERROR.name(),
            "An unexpected error occurred",
            request.getRequestURI()
        );

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(response);
    }
}
```

**Implementation notes:**

- The specific `UserNotFoundException` handler takes precedence over the general `BusinessException` handler.
- The generic handler should not expose `ex.getMessage()` to external clients because it may contain internal details.
- A real implementation should also handle request validation exceptions, security failures, and infrastructure/integration failures.
- Do not map every business exception to HTTP 409 automatically. Choose status codes based on the API contract and meaning of each error.
- Add a trace or correlation ID to help connect API errors with internal logs.

---

## 14. HTTP Status Code Mapping

Exception types should map to HTTP status codes based on the meaning of the failure.

| Exception Category | Example | Common HTTP Status |
|---|---|---|
| Validation | Invalid request body | 400 Bad Request |
| Authentication | Invalid or missing credentials | 401 Unauthorized |
| Authorization | Insufficient permissions | 403 Forbidden |
| Resource | User not found | 404 Not Found |
| Business conflict | Duplicate order or conflicting state | 409 Conflict |
| Business validation | Domain rule violation | 422 Unprocessable Content, where appropriate |
| Rate limiting | Too many requests | 429 Too Many Requests |
| Infrastructure | Database unavailable | 500 or 503, depending on the failure |
| Integration | External dependency unavailable | 502, 503, or 504, depending on the failure |
| Unexpected | Unknown application failure | 500 Internal Server Error |

### Important Status Code Differences

**400 Bad Request:** The request is malformed or invalid.

**401 Unauthorized:** Authentication is missing or invalid.

**403 Forbidden:** The user is authenticated but does not have permission.

**404 Not Found:** The requested resource does not exist or is intentionally concealed.

**409 Conflict:** The request conflicts with the current state of the resource.

**422 Unprocessable Content:** The request is syntactically valid but cannot be processed because of semantic or domain validation rules.

**500 Internal Server Error:** An unexpected server-side failure occurred.

**502 Bad Gateway:** A gateway or proxy received an invalid response from an upstream service.

**503 Service Unavailable:** The service is temporarily unable to handle the request.

**504 Gateway Timeout:** A gateway or proxy did not receive a timely response from an upstream service.

---

## 15. Exception Handling in Microservices

In a microservices architecture, exceptions can cross service boundaries through HTTP responses or asynchronous messaging.

Example:

```text
Order Service
     |
     v
Payment Service
     |
     v
External Payment Gateway
```

Suppose the payment gateway is unavailable.

The failure can propagate through several layers:

```text
Payment Gateway Timeout
        |
        v
IntegrationException
        |
        v
Payment Service Error Response
        |
        v
Order Service IntegrationException
        |
        v
Order Service Error Response
        |
        v
Client
```

### Important Microservices Practices

#### 1. Consistent Error Contracts

All services should use consistent error-response fields and documented error codes.

#### 2. Correlation IDs

A correlation ID helps trace a request across multiple services.

Example:

```text
X-Correlation-ID: 8f2d4a7c
```

#### 3. Distributed Tracing

Tools such as OpenTelemetry can trace requests across service boundaries.

#### 4. Retry Strategy

Retry only failures that are likely to be temporary and operations that are safe to repeat.

#### 5. Circuit Breaker

Prevents repeated calls to an unhealthy service.

#### 6. Idempotency

Ensures retrying an operation does not accidentally duplicate business transactions.

#### 7. Asynchronous Failure Handling

Kafka consumers should define retry policies, error handlers, and dead-letter topics for messages that cannot be processed.

#### 8. Avoid Exposing Internal Details

An API should not reveal database table names, SQL queries, internal hostnames, or stack traces.

---

## 16. Logging and Monitoring Exceptions

Exception handling and exception logging are related but different responsibilities.

- Exception handling determines what the application does after a failure.
- Exception logging records useful diagnostic information.
- Monitoring detects patterns and operational problems.

### Recommended Logging Information

| Field | Purpose |
|---|---|
| Timestamp | When the error occurred |
| Log level | ERROR, WARN, INFO |
| Service name | Which microservice failed |
| Error code | Application error classification |
| Trace ID | Distributed request tracking |
| User or transaction reference | Identifies the affected operation without exposing sensitive data |
| Exception class | Technical failure type |
| Stack trace | Debugging information |

### Logging Example

```java
logger.error(
    "Payment processing failed. errorCode={}, traceId={}",
    errorCode,
    traceId,
    ex
);
```

### Logging Guidelines

- Use ERROR for failures requiring investigation.
- Use WARN for recoverable or expected abnormal conditions where appropriate.
- Avoid logging the same exception repeatedly at every layer.
- Do not log passwords, access tokens, payment credentials, or sensitive personal data.
- Include correlation IDs in distributed systems.
- Monitor exception rates and recurring failure patterns.
- Use metrics and alerts for important operational failures.

---

## 17. Common Enterprise Exception Architecture Mistakes

| Mistake | Problem | Better Approach |
|---|---|---|
| Catching generic Exception everywhere | Hides failure differences | Catch specific exception types |
| Empty catch blocks | Silently loses failures | Handle, log, or propagate |
| Returning stack traces to clients | Exposes internal details | Return safe standardized responses |
| Using one exception for every failure | Makes classification difficult | Use meaningful exception categories |
| Losing original cause | Makes debugging difficult | Preserve cause using constructor chaining |
| Retrying every exception | Can create repeated failures | Retry only transient and safe operations |
| Logging at every layer | Creates duplicate logs | Log at the appropriate handling boundary |
| Returning success after failure | Creates incorrect application state | Return accurate operation status |
| Hardcoding messages throughout application | Creates inconsistent responses | Centralize error codes and messages |
| Handling security errors only in ControllerAdvice | Misses filter-chain failures | Configure AuthenticationEntryPoint and AccessDeniedHandler |
| Exposing internal error messages | Leaks technical details | Separate internal diagnostics from public messages |

---

## 18. Common Interview Questions and Answers

### Q1. What is enterprise exception architecture?

It is a structured approach to classifying, translating, propagating, handling, logging, and standardizing application exceptions across different layers of an enterprise system.

### Q2. What is the difference between business and technical exceptions?

Business exceptions represent violated business rules, such as insufficient balance. Technical exceptions represent failures in infrastructure or integration, such as database unavailability or an external API timeout.

### Q3. What are the main categories of enterprise exceptions?

Common categories include:

- Business exceptions.
- Validation exceptions.
- Infrastructure exceptions.
- Integration exceptions.
- Security exceptions.
- Domain-specific exceptions.

### Q4. What is a domain-specific exception hierarchy?

It is a structured hierarchy of custom exceptions that represents the application's business domains and failure categories.

For example, a banking system may have `AccountException`, `TransactionException`, and `PaymentException`.

### Q5. Why do we use centralized exception handling?

Centralized exception handling avoids repetitive try-catch blocks, standardizes API error responses, improves maintainability, and provides consistent logging.

### Q6. What is the difference between @ControllerAdvice and @RestControllerAdvice?

`@ControllerAdvice` provides centralized controller-level exception handling and other controller advice features.

`@RestControllerAdvice` combines `@ControllerAdvice` with `@ResponseBody`, so handler return values are written directly to the HTTP response body.

### Q7. What is exception translation?

Exception translation converts low-level technical exceptions into higher-level application exceptions while preserving the original cause.

For example, a database-specific exception can be translated into an application-level `DatabaseException`.

### Q8. What is the purpose of error codes?

Error codes provide stable, machine-readable identifiers for failures. They allow frontend applications, monitoring systems, and other services to identify errors without depending on message text.

### Q9. Why should error responses be standardized?

Standardized responses make frontend integration easier, improve consistency across APIs, and simplify monitoring and debugging.

### Q10. What is a swallowed exception?

A swallowed exception is caught but ignored without meaningful handling, logging, or propagation. It can hide failures and cause the application to continue in an invalid state.

### Q11. How do you handle database exceptions in Spring Boot?

Spring provides the `DataAccessException` hierarchy and persistence exception translation. Application-specific exceptions can be introduced at repository or service boundaries when additional classification is useful. A centralized handler can then map them to appropriate HTTP responses.

### Q12. How do you handle validation errors globally?

Use `@RestControllerAdvice` with handlers for exceptions such as `MethodArgumentNotValidException` and `ConstraintViolationException`. Return a standardized response containing field-level validation errors.

### Q13. How do you handle authentication and authorization failures?

Use Spring Security's `AuthenticationEntryPoint` for authentication failures and `AccessDeniedHandler` for authorization failures.

### Q14. Should every exception be logged?

No. Log exceptions at the appropriate boundary where they are handled or where operational visibility is required. Logging and rethrowing the same exception at every layer creates duplicate logs.

### Q15. How should exceptions be handled in microservices?

Use consistent error contracts, correlation IDs, distributed tracing, bounded retries, circuit breakers, idempotency, and appropriate asynchronous error-handling mechanisms.

### Q16. What is the difference between 401 and 403?

- 401 means the request lacks valid authentication.
- 403 means the request is authenticated, but the user does not have sufficient permission.

### Q17. How do you prevent sensitive information from leaking through exception responses?

Return safe, standardized error messages to clients. Keep stack traces, SQL details, internal hostnames, credentials, and technical diagnostics in appropriately protected internal logs.

### Q18. What is the difference between an exception message and an error code?

An error code is a stable machine-readable identifier. An exception message is a human-readable explanation and may change or be localized.

### Q19. Should an infrastructure exception be retried?

Only if the failure is likely to be transient and the operation is safe to repeat. Use bounded retries with backoff and jitter. Avoid retrying permanent failures.

### Q20. How would you design exception handling for a large Spring Boot microservices application?

I would define a common application exception structure, categorize business, validation, infrastructure, integration, and security failures, and use consistent error codes. Each service would translate low-level exceptions at appropriate boundaries and expose standardized error responses through centralized REST exception handling. Security filters, Kafka consumers, scheduled jobs, and asynchronous operations would have their own exception-handling mechanisms. I would also integrate structured logging, correlation IDs, distributed tracing, and monitoring.

---

## 19. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Business Exception | Represents a violated business rule |
| Validation Exception | Represents invalid request or input data |
| Infrastructure Exception | Represents database, cache, storage, or infrastructure failure |
| Integration Exception | Represents failure communicating with external systems |
| Security Exception | Represents authentication or authorization failure |
| Domain Exception | Represents a domain-specific failure |
| Centralized Handling | Handles exceptions at a common application boundary |
| @RestControllerAdvice | Centralized REST controller exception handling |
| @ExceptionHandler | Maps exception types to handler methods |
| Error Response | Standardized API error representation |
| Error Code | Stable machine-readable failure identifier |
| Error Message | Human-readable failure description |
| Exception Translation | Converts low-level exceptions into higher-level exceptions |
| Swallowed Exception | Exception caught and ignored without meaningful handling |
| Correlation ID | Connects related requests across services |
| Distributed Tracing | Tracks execution across microservices |

### Key Takeaways

- Enterprise exception handling should be designed across application layers, not implemented only through controller-level try-catch blocks.
- Business, validation, infrastructure, integration, and security exceptions should be distinguishable.
- A domain-specific exception hierarchy improves clarity and maintainability.
- Spring Boot provides `@RestControllerAdvice` and `@ExceptionHandler` for centralized REST exception handling.
- Security filter failures require Spring Security-specific handlers.
- Standardized error responses should contain stable error codes and safe messages.
- Exception translation helps decouple business logic from infrastructure technologies.
- Always preserve the original exception cause when wrapping failures.
- Never swallow exceptions silently.
- Microservices require correlation IDs, distributed tracing, bounded retries, and consistent error contracts.

# 3.3 Spring Exception Handling

## 1. Introduction to Spring Exception Handling

Spring provides a structured mechanism for handling exceptions across web applications.

In a Spring Boot REST API, exceptions can originate from different layers:

- Controller layer: Invalid request parameters or malformed request bodies.
- Service layer: Business rule violations.
- Repository layer: Database failures and constraint violations.
- Security layer: Authentication and authorization failures.
- Integration layer: External API failures and timeouts.

Instead of writing repetitive `try-catch` blocks in every controller, Spring provides centralized exception-handling mechanisms.

### Important Spring Exception Handling Components

| Component | Purpose |
|---|---|
| `@ControllerAdvice` | Centralized exception handling and other controller advice |
| `@RestControllerAdvice` | Centralized REST controller advice with response-body serialization |
| `@ExceptionHandler` | Handles specific exception types |
| `ResponseEntityExceptionHandler` | Base class for handling Spring MVC exceptions |
| `MethodArgumentNotValidException` | Represents validation failure for request objects |
| `ConstraintViolationException` | Represents Bean Validation constraint violations |
| `DataIntegrityViolationException` | Represents database integrity constraint violations |
| `ResponseEntity` | Controls HTTP status, headers, and response body |

### Typical Exception Flow

```text
Client Request
     |
     v
DispatcherServlet
     |
     v
Controller
     |
     v
Service Layer
     |
     v
Repository Layer
     |
     v
Database
     |
     v
Exception Occurs
     |
     v
Spring Exception Resolution
     |
     v
@ControllerAdvice
     |
     v
@ExceptionHandler
     |
     v
Standardized Error Response
     |
     v
Client
```

**Important:** Exceptions raised inside Spring Security filters, asynchronous processing, scheduled jobs, and Kafka listeners may require separate exception-handling mechanisms.

---

## 2. @ControllerAdvice

`@ControllerAdvice` is a Spring annotation used to define centralized advice that applies across multiple controllers.

It allows common functionality to be shared without duplicating code in individual controllers.

Common use cases:

- Global exception handling.
- Binding initialization.
- Model attribute configuration.

For REST APIs, it is commonly used with `@ExceptionHandler`.

### 2.1 Basic Example

Custom exception:

```java
public class ResourceNotFoundException
        extends RuntimeException {

    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

Controller:

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{id}")
    public String getUser(@PathVariable Long id) {

        if (id <= 0) {
            throw new ResourceNotFoundException(
                "User not found with ID: " + id
            );
        }

        return "User found";
    }
}
```

Global exception handler:

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            ResourceNotFoundException ex) {

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }
}
```

When the controller throws `ResourceNotFoundException`, Spring finds the matching exception handler and returns an HTTP 404 response.

### 2.2 How @ControllerAdvice Works

1. Spring detects the `@ControllerAdvice` bean during application startup.
2. The controller processes an incoming request.
3. An exception occurs during request processing.
4. Spring's exception resolution mechanism searches for a matching handler.
5. The appropriate `@ExceptionHandler` method executes.
6. The handler's return value is converted into an HTTP response according to Spring MVC's return-value handling rules.

### 2.3 Scope of @ControllerAdvice

By default, `@ControllerAdvice` applies globally to controllers.

It can also be restricted using:

- `basePackages`
- `basePackageClasses`
- `assignableTypes`
- `annotations`

Example:

```java
@ControllerAdvice(basePackages = "com.example.user")
public class UserExceptionHandler {
    
}
```

This advice applies to controllers in the specified package.

### 2.4 When to Use

Use `@ControllerAdvice` when:

- Building traditional Spring MVC applications.
- Sharing exception handling across multiple controllers.
- Applying common model or binding behavior.
- Handling exceptions centrally without repeating controller logic.

---

## 3. @RestControllerAdvice

`@RestControllerAdvice` is a specialized form of `@ControllerAdvice`.

Conceptually, it combines:

```java
@ControllerAdvice
@ResponseBody
```

It is particularly useful for REST APIs because handler return values are written directly to the HTTP response body and serialized, typically as JSON.

### 3.1 Example

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleNotFound(
            ResourceNotFoundException ex) {

        Map<String, Object> response = new HashMap<>();

        response.put("status", 404);
        response.put("message", ex.getMessage());

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(response);
    }
}
```

Possible response:

```json
{
  "status": 404,
  "message": "User not found"
}
```

### 3.2 @ControllerAdvice vs @RestControllerAdvice

| Feature | @ControllerAdvice | @RestControllerAdvice |
|---|---|---|
| Purpose | Global controller advice | Global REST controller advice |
| Response body | Depends on return-value annotations and configuration | Automatically applies response-body semantics |
| Typical usage | MVC applications | REST APIs |
| JSON response | Usually requires `@ResponseBody` or `ResponseEntity` | Naturally supports JSON responses |
| Exception handling | Supported | Supported |

### Interview Point

For Spring Boot REST APIs, `@RestControllerAdvice` is generally preferred because it makes centralized JSON error responses straightforward.

---

## 4. @ExceptionHandler

`@ExceptionHandler` identifies a method that handles one or more specific exception types.

It can be declared:

- Inside an individual controller for local exception handling.
- Inside a `@ControllerAdvice` class for global exception handling.

### 4.1 Local Exception Handling

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{id}")
    public String getUser(@PathVariable Long id) {

        if (id <= 0) {
            throw new ResourceNotFoundException(
                "User not found"
            );
        }

        return "User found";
    }

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            ResourceNotFoundException ex) {

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }
}
```

This handler applies to exceptions handled within the controller's scope.

### 4.2 Global Exception Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<String> handleNotFound(
            ResourceNotFoundException ex) {

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }
}
```

This allows multiple controllers to share the same exception-handling logic.

### 4.3 Handling Multiple Exception Types

A handler can handle multiple exception types when they share the same response behavior.

```java
@ExceptionHandler({
    IllegalArgumentException.class,
    IllegalStateException.class
})
public ResponseEntity<String> handleInvalidOperation(
        RuntimeException ex) {

    return ResponseEntity
        .badRequest()
        .body(ex.getMessage());
}
```

### 4.4 Exception Handler Resolution

Spring considers the exception type and its inheritance hierarchy when selecting a matching handler.

For example:

```text
Exception
   |
RuntimeException
   |
IllegalArgumentException
```

If both a handler for `RuntimeException` and a handler for `IllegalArgumentException` are available, the more specific matching handler is preferred within the applicable advice scope.

**Best Practice:** Prefer specific handlers over generic handlers. Keep a generic `Exception` handler as a final fallback.

---

## 5. ResponseEntityExceptionHandler

`ResponseEntityExceptionHandler` is a Spring MVC base class designed to handle standard Spring MVC exceptions.

It provides predefined handling methods for exceptions such as:

- `MethodArgumentNotValidException`
- `HttpMessageNotReadableException`
- `HttpRequestMethodNotSupportedException`
- `HttpMediaTypeNotSupportedException`
- `MissingServletRequestParameterException`
- `MethodArgumentTypeMismatchException`
- `NoHandlerFoundException`, when configured to be raised
- Other supported MVC exceptions

It is useful when an application wants to customize Spring's default MVC exception responses.

### 5.1 Basic Implementation

```java
@RestControllerAdvice
public class GlobalExceptionHandler
        extends ResponseEntityExceptionHandler {

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request) {

        Map<String, Object> response = new HashMap<>();

        response.put("status", status.value());
        response.put("message", "Validation failed");

        return ResponseEntity
            .status(status)
            .body(response);
    }
}
```

The method signature shown is used in modern Spring Framework versions, including Spring Framework 6.

### 5.2 Why Extend ResponseEntityExceptionHandler?

- Reuses Spring's built-in MVC exception-handling infrastructure.
- Allows consistent handling of framework-generated exceptions.
- Provides extension points for common MVC failures.
- Reduces duplicate handling code.
- Helps standardize validation and request-parsing errors.

### 5.3 ResponseEntityExceptionHandler vs @RestControllerAdvice

| Feature | @RestControllerAdvice | ResponseEntityExceptionHandler |
|---|---|---|
| Type | Annotation | Abstract base class |
| Purpose | Defines centralized REST controller advice | Provides predefined MVC exception handling |
| Custom exceptions | Supports `@ExceptionHandler` | Can be combined with `@ExceptionHandler` |
| MVC framework exceptions | Can handle them using handlers | Provides predefined overridable methods |
| Usage | Annotate an advice class | Extend the class inside an advice class |

**Important:** When extending `ResponseEntityExceptionHandler`, override its existing handling methods for framework exceptions rather than defining conflicting handlers for the same exception types. Custom application exceptions can be handled with additional `@ExceptionHandler` methods.

---

## 6. MethodArgumentNotValidException

`MethodArgumentNotValidException` is thrown when validation of a request object fails during Spring MVC request processing.

It commonly occurs when using:

- `@Valid`
- `@RequestBody`
- Jakarta Bean Validation annotations

### 6.1 Request DTO

```java
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;

public class UserRequest {

    @NotBlank(message = "Name is required")
    private String name;

    @Email(message = "Invalid email address")
    @NotBlank(message = "Email is required")
    private String email;

    @Positive(message = "Age must be positive")
    private Integer age;

    // Getters and setters
}
```

### 6.2 Controller

```java
@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public ResponseEntity<String> createUser(
            @Valid @RequestBody UserRequest request) {

        return ResponseEntity
            .status(HttpStatus.CREATED)
            .body("User created successfully");
    }
}
```

### 6.3 Invalid Request

```json
{
  "name": "",
  "email": "invalid-email",
  "age": -5
}
```

Spring validates the request before executing the controller method.

If validation fails, `MethodArgumentNotValidException` is raised.

### 6.4 Handling MethodArgumentNotValidException

```java
@RestControllerAdvice
public class GlobalExceptionHandler
        extends ResponseEntityExceptionHandler {

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request) {

        Map<String, String> errors = new HashMap<>();

        ex.getBindingResult()
            .getFieldErrors()
            .forEach(error ->
                errors.put(
                    error.getField(),
                    error.getDefaultMessage()
                )
            );

        return ResponseEntity
            .badRequest()
            .body(errors);
    }
}
```

Possible response:

```json
{
  "name": "Name is required",
  "email": "Invalid email address",
  "age": "Age must be positive"
}
```

### 6.5 Important Methods

| Method | Purpose |
|---|---|
| `getBindingResult()` | Returns the validation result |
| `getFieldErrors()` | Returns field-level validation errors |
| `getGlobalErrors()` | Returns object-level validation errors |
| `getDefaultMessage()` | Returns the validation message |
| `getField()` | Returns the invalid field name |

### Important Points

- Commonly associated with `@Valid @RequestBody`.
- Raised during Spring MVC request argument validation.
- Usually mapped to HTTP 400 Bad Request.
- Can contain multiple validation errors.
- Field-level errors can be returned in a standardized response.

---

## 7. ConstraintViolationException

`ConstraintViolationException` belongs to Jakarta Bean Validation and represents one or more constraint violations.

It commonly occurs when validation is applied to:

- Method parameters.
- Method return values.
- Service-layer method arguments.
- Entity properties during Bean Validation.

### 7.1 Service Layer Validation

Enable method validation in a Spring-managed bean using `@Validated`.

```java
import jakarta.validation.constraints.Positive;
import org.springframework.validation.annotation.Validated;

@Service
@Validated
public class UserService {

    public User getUser(
            @Positive(message = "User ID must be positive")
            Long userId) {

        return new User();
    }
}
```

Calling:

```java
userService.getUser(-10L);
```

can result in a `ConstraintViolationException`.

This behavior depends on the Spring method-validation configuration and invocation through the Spring-managed proxy.

### 7.2 Handling ConstraintViolationException

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<Map<String, Object>>
            handleConstraintViolation(
                    ConstraintViolationException ex) {

        Map<String, String> errors = new HashMap<>();

        ex.getConstraintViolations()
            .forEach(violation -> {

                String field = violation
                    .getPropertyPath()
                    .toString();

                String message = violation
                    .getMessage();

                errors.put(field, message);
            });

        Map<String, Object> response = new HashMap<>();

        response.put("errorCode", "VALIDATION_FAILED");
        response.put("message", "Constraint validation failed");
        response.put("details", errors);

        return ResponseEntity
            .badRequest()
            .body(response);
    }
}
```

### 7.3 MethodArgumentNotValidException vs ConstraintViolationException

| Feature | MethodArgumentNotValidException | ConstraintViolationException |
|---|---|---|
| Common usage | Request DTO validation | Method and constraint validation |
| Typical trigger | `@Valid @RequestBody` | Method parameter or return-value validation |
| Package | Spring MVC | Jakarta Bean Validation |
| Error information | BindingResult | ConstraintViolation set |
| Common HTTP status | 400 | 400 |
| Error extraction | `getBindingResult()` | `getConstraintViolations()` |

**Important:** Validation behavior can differ depending on whether validation is applied to a request body, method parameter, controller method, or service method. Modern Spring MVC versions may also raise `HandlerMethodValidationException` for certain controller method validation scenarios. Applications should handle the validation exceptions relevant to their Spring version and validation setup.

---

## 8. DataIntegrityViolationException

`DataIntegrityViolationException` is a Spring `DataAccessException` subclass.

It indicates that a database operation violated an integrity constraint.

Common causes:

- Duplicate unique key.
- Foreign key violation.
- NOT NULL constraint violation.
- Check constraint violation.
- Invalid relationship between database records.

### 8.1 Example: Duplicate Email

Suppose a user table has a unique constraint on email:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE
);
```

If the application attempts to insert an existing email, the database rejects the operation.

Spring may translate the underlying persistence exception into `DataIntegrityViolationException`.

### 8.2 Repository Example

```java
@Repository
public interface UserRepository
        extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);
}
```

### 8.3 Handling Database Integrity Violations

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<Map<String, String>>
            handleDataIntegrityViolation(
                    DataIntegrityViolationException ex) {

        Map<String, String> response = new HashMap<>();

        response.put(
            "errorCode",
            "DATA_INTEGRITY_VIOLATION"
        );

        response.put(
            "message",
            "The operation violates a data constraint"
        );

        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(response);
    }
}
```

### 8.4 Better Business-Level Handling

A database constraint exception should not always be returned directly to the client.

For example, duplicate email can be translated into a meaningful business exception.

```java
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    public User createUser(User user) {

        try {

            return repository.saveAndFlush(user);

        } catch (DataIntegrityViolationException ex) {

            throw new DuplicateUserException(
                "A user with the supplied information already exists",
                ex
            );
        }
    }
}
```

Custom exception:

```java
public class DuplicateUserException
        extends RuntimeException {

    public DuplicateUserException(
            String message,
            Throwable cause) {

        super(message, cause);
    }
}
```

Using `saveAndFlush()` in this example forces the database operation to flush within the method, making it easier to catch an immediate constraint violation. Without an explicit flush, the exception may occur later when the persistence context is flushed or the transaction commits.

### Important Points

- It is an unchecked Spring data-access exception.
- It may represent different database constraint failures.
- Do not expose raw SQL or database messages to clients.
- Map known conditions to meaningful business errors when possible.
- Database constraints must remain in place even when application-level validation exists.
- Do not assume every integrity violation means duplicate data.

---

## 9. ResourceNotFoundException

`ResourceNotFoundException` is a commonly used custom exception in Spring Boot REST applications.

It represents a situation where the requested resource does not exist.

Examples:

- User not found.
- Product not found.
- Account not found.
- Order not found.
- Transaction record not found.

Spring does not require applications to use a particular custom class named `ResourceNotFoundException`. It is commonly created by developers.

### 9.1 Creating the Custom Exception

```java
public class ResourceNotFoundException
        extends RuntimeException {

    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

### 9.2 Service Layer

```java
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    public User getUser(Long id) {

        return repository.findById(id)
            .orElseThrow(() ->
                new ResourceNotFoundException(
                    "User not found"
                )
            );
    }
}
```

### 9.3 Controller

```java
@RestController
@RequestMapping("/users")
public class UserController {

    private final UserService service;

    public UserController(UserService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(
            @PathVariable Long id) {

        return ResponseEntity.ok(
            service.getUser(id)
        );
    }
}
```

### 9.4 Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, Object>>
            handleResourceNotFound(
                    ResourceNotFoundException ex) {

        Map<String, Object> response = new HashMap<>();

        response.put("errorCode", "RESOURCE_NOT_FOUND");
        response.put("message", ex.getMessage());

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(response);
    }
}
```

### HTTP Status

Usually:

```text
404 NOT FOUND
```

**Best Practice:** Keep resource lookup and business logic in the service layer. Controllers should not contain repetitive database existence checks and exception-handling logic.

---

## 10. Authentication and Authorization Errors

Spring Security handles authentication and authorization exceptions differently from ordinary controller exceptions.

This is important because security filters usually execute before a request reaches the controller.

### 10.1 Authentication Errors

Authentication verifies the identity of a user.

Examples:

- Invalid username or password.
- Missing authentication credentials.
- Invalid JWT.
- Expired access token.
- Malformed token.

Common Spring Security exception:

```java
AuthenticationException
```

Examples of subclasses include:

- `BadCredentialsException`
- `InsufficientAuthenticationException`
- `UsernameNotFoundException`

Typical HTTP response:

```text
401 Unauthorized
```

### 10.2 Authorization Errors

Authorization verifies whether an authenticated user has permission to perform an operation.

Examples:

- User does not have ADMIN role.
- User cannot access another customer's record.
- User lacks permission to approve a payment.
- User is authenticated but lacks the required authority.

Common Spring Security exception:

```java
AccessDeniedException
```

Typical HTTP response:

```text
403 Forbidden
```

### 10.3 AuthenticationEntryPoint

`AuthenticationEntryPoint` handles authentication failures for requests requiring authentication.

Example:

```java
@Component
public class CustomAuthenticationEntryPoint
        implements AuthenticationEntryPoint {

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException ex)
            throws IOException {

        response.setStatus(
            HttpServletResponse.SC_UNAUTHORIZED
        );

        response.setContentType("application/json");

        response.getWriter().write("""
            {
                "errorCode": "UNAUTHORIZED",
                "message": "Authentication is required"
            }
            """);
    }
}
```

### 10.4 AccessDeniedHandler

`AccessDeniedHandler` handles authorization failures.

Example:

```java
@Component
public class CustomAccessDeniedHandler
        implements AccessDeniedHandler {

    @Override
    public void handle(
            HttpServletRequest request,
            HttpServletResponse response,
            AccessDeniedException ex)
            throws IOException {

        response.setStatus(
            HttpServletResponse.SC_FORBIDDEN
        );

        response.setContentType("application/json");

        response.getWriter().write("""
            {
                "errorCode": "ACCESS_DENIED",
                "message": "You do not have permission"
            }
            """);
    }
}
```

### 10.5 Security Configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final CustomAuthenticationEntryPoint entryPoint;
    private final CustomAccessDeniedHandler deniedHandler;

    public SecurityConfig(
            CustomAuthenticationEntryPoint entryPoint,
            CustomAccessDeniedHandler deniedHandler) {

        this.entryPoint = entryPoint;
        this.deniedHandler = deniedHandler;
    }

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(entryPoint)
                .accessDeniedHandler(deniedHandler)
            )
            .build();
    }
}
```

### 10.6 Authentication vs Authorization

| Feature | Authentication | Authorization |
|---|---|---|
| Purpose | Verifies identity | Checks permissions |
| Question | Who are you? | What can you access? |
| Failure | Invalid or missing credentials | Insufficient permissions |
| Exception | AuthenticationException | AccessDeniedException |
| HTTP status | 401 | 403 |
| Handler | AuthenticationEntryPoint | AccessDeniedHandler |

### 10.7 Why @RestControllerAdvice Is Not Enough

Consider this request flow:

```text
HTTP Request
     |
     v
Spring Security Filter Chain
     |
     v
Authentication
     |
     v
Authorization
     |
     v
DispatcherServlet
     |
     v
Controller
```

Security failures can happen before `DispatcherServlet` invokes the controller.

Therefore, `@RestControllerAdvice` alone is not sufficient for all authentication and authorization failures.

Use:

- `AuthenticationEntryPoint` for authentication failures.
- `AccessDeniedHandler` for authorization failures.
- `@RestControllerAdvice` for exceptions handled within the Spring MVC request-processing flow.

**Interview Point:** A 401 response means valid authentication is missing or unavailable. A 403 response means access is forbidden. Some applications deliberately return 404 for resources that users are not permitted to discover.

---

## 11. Standardized Error Responses

A standardized error response ensures all REST APIs return a consistent JSON structure when failures occur.

Without standardization, different controllers may return different error formats.

### 11.1 Example Standard Response

```json
{
  "timestamp": "2026-12-13T10:30:00Z",
  "status": 404,
  "errorCode": "USER_NOT_FOUND",
  "message": "User not found",
  "path": "/api/users/101",
  "traceId": "abc123",
  "details": []
}
```

### 11.2 Creating Error Response DTO

Java 17+ record:

```java
import java.time.Instant;
import java.util.List;

public record ApiErrorResponse(
    Instant timestamp,
    int status,
    String errorCode,
    String message,
    String path,
    String traceId,
    List<FieldError> details
) {
}
```

Field-level validation error:

```java
public record FieldError(
    String field,
    String message
) {
}
```

### 11.3 Centralized Exception Handler

The following example uses `ResponseEntityExceptionHandler` to customize Spring MVC exceptions and additional handlers for application-specific exceptions.

```java
@RestControllerAdvice
public class GlobalExceptionHandler
        extends ResponseEntityExceptionHandler {

    private static final Logger logger =
        LoggerFactory.getLogger(
            GlobalExceptionHandler.class
        );

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiErrorResponse> handleNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request) {

        ApiErrorResponse response = new ApiErrorResponse(
            Instant.now(),
            404,
            "RESOURCE_NOT_FOUND",
            ex.getMessage(),
            request.getRequestURI(),
            getTraceId(),
            List.of()
        );

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(response);
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ApiErrorResponse> handleDataIntegrity(
            DataIntegrityViolationException ex,
            HttpServletRequest request) {

        logger.warn(
            "Database integrity violation. traceId={}",
            getTraceId(),
            ex
        );

        ApiErrorResponse response = new ApiErrorResponse(
            Instant.now(),
            409,
            "DATA_INTEGRITY_VIOLATION",
            "The operation conflicts with existing data",
            request.getRequestURI(),
            getTraceId(),
            List.of()
        );

        return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiErrorResponse> handleUnexpected(
            Exception ex,
            HttpServletRequest request) {

        logger.error(
            "Unexpected application error. traceId={}",
            getTraceId(),
            ex
        );

        ApiErrorResponse response = new ApiErrorResponse(
            Instant.now(),
            500,
            "INTERNAL_SERVER_ERROR",
            "An unexpected error occurred",
            request.getRequestURI(),
            getTraceId(),
            List.of()
        );

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(response);
    }

    private String getTraceId() {

        return MDC.get("traceId");
    }
}
```

The example assumes that a logging context such as SLF4J MDC is populated with `traceId` by a filter or tracing integration. If that is not configured, provide the ID through an appropriate request-scoped mechanism.

### 11.4 Why Use Standardized Responses?

- Consistent frontend integration.
- Easier API testing.
- Better monitoring and debugging.
- Clear error identification.
- Better support for microservices.
- Easier API documentation.
- Separation of internal technical information and public error messages.

### 11.5 RFC 9457 Problem Details

Spring Framework supports the HTTP Problem Details standard through `ProblemDetail`.

Example:

```java
@ExceptionHandler(ResourceNotFoundException.class)
public ResponseEntity<ProblemDetail> handleNotFound(
        ResourceNotFoundException ex) {

    ProblemDetail problem = ProblemDetail.forStatusAndDetail(
        HttpStatus.NOT_FOUND,
        ex.getMessage()
    );

    problem.setTitle("Resource Not Found");
    problem.setProperty("errorCode", "RESOURCE_NOT_FOUND");

    return ResponseEntity
        .status(HttpStatus.NOT_FOUND)
        .body(problem);
}
```

A typical response uses the media type:

```text
application/problem+json
```

RFC 9457 defines standard fields such as:

- `type`
- `title`
- `status`
- `detail`
- `instance`

Applications can add extension fields such as `errorCode` and `traceId`.

---

## 12. Complete Spring Boot Exception Handling Architecture

A production application should classify exceptions and handle them consistently.

### Recommended Structure

```text
com.example.application
|
|-- controller
|   |-- UserController.java
|
|-- service
|   |-- UserService.java
|
|-- repository
|   |-- UserRepository.java
|
|-- exception
|   |-- ApplicationException.java
|   |-- ResourceNotFoundException.java
|   |-- BusinessException.java
|   |-- ValidationException.java
|   |-- IntegrationException.java
|   |-- DuplicateUserException.java
|
|-- handler
|   |-- GlobalExceptionHandler.java
|
|-- response
|   |-- ApiErrorResponse.java
|   |-- FieldError.java
|
|-- config
    |-- SecurityConfig.java
```

### Exception Mapping Strategy

| Exception | HTTP Status | Error Code |
|---|---:|---|
| ResourceNotFoundException | 404 | RESOURCE_NOT_FOUND |
| MethodArgumentNotValidException | 400 | VALIDATION_FAILED |
| ConstraintViolationException | 400 | CONSTRAINT_VIOLATION |
| DuplicateUserException | 409 | DUPLICATE_USER |
| DataIntegrityViolationException | 409 or another appropriate status | DATA_INTEGRITY_VIOLATION |
| AuthenticationException | 401 | UNAUTHORIZED |
| AccessDeniedException | 403 | ACCESS_DENIED |
| Integration timeout | 504 when acting as a gateway, otherwise contract-dependent | EXTERNAL_SERVICE_TIMEOUT |
| Unexpected Exception | 500 | INTERNAL_SERVER_ERROR |

The mapping should reflect the meaning of the failure, not merely the Java exception class.

### Production Best Practices

1. Use `@RestControllerAdvice` for centralized REST exception handling.
2. Extend `ResponseEntityExceptionHandler` when customizing standard Spring MVC exceptions.
3. Handle validation failures with field-level details.
4. Translate persistence exceptions when meaningful business classification is needed.
5. Use Spring Security-specific handlers for filter-chain failures.
6. Return consistent error response structures.
7. Maintain stable application error codes.
8. Log complete exception details internally.
9. Never expose stack traces or sensitive infrastructure details to clients.
10. Include trace IDs for distributed debugging.
11. Avoid duplicate exception logging.
12. Do not swallow exceptions.
13. Use appropriate HTTP status codes.
14. Test exception handling for every important API failure scenario.

---

## 13. Common Interview Questions and Answers

### Q1. What is @ControllerAdvice?

`@ControllerAdvice` is a Spring annotation that provides centralized advice across multiple controllers. It is commonly used for global exception handling, model attribute methods, and binding initialization.

### Q2. What is the difference between @ControllerAdvice and @RestControllerAdvice?

`@RestControllerAdvice` combines `@ControllerAdvice` and `@ResponseBody`. It is especially useful for REST APIs because handler return values are automatically written to the response body.

### Q3. What is @ExceptionHandler?

`@ExceptionHandler` maps an exception type to a handler method. It can be declared inside a controller or a global controller advice class.

### Q4. What is ResponseEntityExceptionHandler?

It is a Spring MVC base class that provides predefined exception-handling methods for common framework exceptions. Developers can extend it and override methods to customize error responses.

### Q5. What is MethodArgumentNotValidException?

It is thrown when request-object validation fails during Spring MVC request processing, commonly when using `@Valid` with `@RequestBody`.

### Q6. What is ConstraintViolationException?

It is a Jakarta Bean Validation exception representing constraint violations, commonly from method parameter, return-value, or entity validation.

### Q7. What is the difference between MethodArgumentNotValidException and ConstraintViolationException?

`MethodArgumentNotValidException` is commonly associated with validation of request-body objects in Spring MVC. `ConstraintViolationException` is commonly associated with Jakarta Bean Validation violations outside that request-body binding flow, such as method validation.

### Q8. What is DataIntegrityViolationException?

It is a Spring data-access exception indicating that a database operation violated an integrity constraint, such as a unique, foreign key, NOT NULL, or check constraint.

### Q9. What is ResourceNotFoundException?

It is a commonly created custom runtime exception used when a requested resource does not exist. It is generally mapped to HTTP 404.

### Q10. Why is @RestControllerAdvice preferred for REST APIs?

It centralizes exception handling and automatically applies response-body semantics, making it easier to return consistent JSON error responses.

### Q11. Does @RestControllerAdvice handle Spring Security exceptions?

Not all of them. Authentication and authorization failures may occur in the Spring Security filter chain before the request reaches Spring MVC. Use `AuthenticationEntryPoint` and `AccessDeniedHandler` for those failures.

### Q12. What is the difference between AuthenticationEntryPoint and AccessDeniedHandler?

`AuthenticationEntryPoint` handles authentication failures, typically returning 401. `AccessDeniedHandler` handles authorization failures, typically returning 403.

### Q13. How do you handle validation errors globally?

Use `@RestControllerAdvice`, usually extending `ResponseEntityExceptionHandler`, and customize the relevant validation exception handling methods. Return a standardized response containing field names and validation messages.

### Q14. Why should we not expose DataIntegrityViolationException messages directly?

The underlying message may reveal database details, table names, constraints, or implementation information. Translate known conditions into safe business messages and keep technical details in internal logs.

### Q15. Can we use @ExceptionHandler inside a controller?

Yes. It handles exceptions within that controller's scope. For application-wide handling, use `@ControllerAdvice` or `@RestControllerAdvice`.

### Q16. What happens if multiple exception handlers match?

Spring considers the exception type hierarchy and prefers a more specific matching handler within the applicable resolution scope. Advice ordering and local controller handlers can also influence resolution.

### Q17. Why extend ResponseEntityExceptionHandler instead of writing every handler manually?

It provides predefined handling methods for common Spring MVC exceptions. Extending it allows developers to customize framework-generated errors without rebuilding all the default handling logic.

### Q18. How do you standardize API error responses?

Create a common error-response DTO containing timestamp, HTTP status, error code, message, request path, trace ID, and optional validation details. Use centralized exception handling to return it consistently.

### Q19. What is the difference between 401 and 403?

401 indicates that valid authentication is missing or unavailable. 403 indicates that the authenticated user does not have sufficient permissions.

### Q20. How would you implement global exception handling in a large Spring Boot microservices application?

I would create a common error-response contract and define application-specific exceptions for business, validation, integration, and infrastructure failures. Each service would use `@RestControllerAdvice`, extending `ResponseEntityExceptionHandler` where useful, to translate exceptions into standardized HTTP responses. Spring Security failures would be handled using `AuthenticationEntryPoint` and `AccessDeniedHandler`. I would also include stable error codes, correlation IDs, structured logging, and tests for all important failure scenarios.

---

## 14. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| @ControllerAdvice | Centralized controller advice |
| @RestControllerAdvice | Controller advice with response-body semantics |
| @ExceptionHandler | Handles specified exception types |
| ResponseEntityExceptionHandler | Base class for standard Spring MVC exception handling |
| MethodArgumentNotValidException | Request-object validation failure |
| ConstraintViolationException | Bean Validation constraint violation |
| DataIntegrityViolationException | Database integrity constraint failure |
| ResourceNotFoundException | Custom exception for missing resources |
| AuthenticationEntryPoint | Handles authentication failures |
| AccessDeniedHandler | Handles authorization failures |
| ResponseEntity | Controls HTTP status, headers, and body |
| ProblemDetail | Spring representation of HTTP Problem Details |
| Error Code | Stable identifier for a failure |
| Trace ID | Helps trace a request across services |

### Important HTTP Status Codes

| Status | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Key Takeaways

- `@ControllerAdvice` and `@RestControllerAdvice` provide centralized exception handling.
- `@ExceptionHandler` maps exceptions to handler methods.
- `ResponseEntityExceptionHandler` helps customize standard Spring MVC exception responses.
- `MethodArgumentNotValidException` commonly occurs during request-body validation.
- `ConstraintViolationException` represents Bean Validation constraint violations.
- `DataIntegrityViolationException` represents database integrity failures.
- `ResourceNotFoundException` is commonly used for HTTP 404 responses.
- Spring Security uses `AuthenticationEntryPoint` and `AccessDeniedHandler` for security failures.
- Standardized error responses improve API consistency and maintainability.
- Production applications should preserve internal diagnostics while exposing safe, meaningful error information to clients.

# 3.4 Distributed Error Management

Distributed systems consist of multiple independent services communicating over networks. Unlike a monolithic application, failures can occur at different levels, including network connectivity, service availability, database operations, message brokers, and external APIs.

Distributed Error Management focuses on detecting failures, preventing cascading failures, recovering from temporary problems, and maintaining system reliability.

For example, consider an e-commerce application:

1. Order Service receives an order.
2. Payment Service processes the payment.
3. Inventory Service reserves the product.
4. Notification Service sends confirmation.

If Payment Service becomes unavailable, the Order Service must handle the failure without crashing or creating duplicate payments.

---

## 1. Retry Mechanisms

A retry mechanism automatically repeats an operation when a temporary failure occurs.

It is useful when failures are transient rather than permanent.

### Common transient failures

- Temporary network interruption.
- Database connection timeout.
- HTTP 503 Service Unavailable.
- Rate limiting (HTTP 429).
- Temporary message broker unavailability.
- Connection reset by peer.

### Retry flow

1. Client sends a request to another service.
2. The request fails due to a temporary issue.
3. The client waits for a configured interval.
4. The client retries the request.
5. If the operation succeeds, processing continues.
6. If all attempts fail, the error is propagated or handled through a fallback.

### Spring Boot example using Spring Retry

Dependencies commonly used:

- `spring-retry`
- `spring-boot-starter-aop`

```java
@Service
public class PaymentClient {

    @Retryable(
        retryFor = {
            ResourceAccessException.class,
            ServiceUnavailableException.class
        },
        maxAttempts = 3,
        backoff = @Backoff(delay = 1000)
    )
    public PaymentResponse processPayment(PaymentRequest request) {

        return paymentApi.process(request);
    }

    @Recover
    public PaymentResponse recover(
            Exception exception,
            PaymentRequest request) {

        throw new PaymentProcessingException(
            "Payment service unavailable",
            exception
        );
    }
}
```

The `@Retryable` method retries eligible failures. The `@Recover` method provides recovery behavior after retry attempts are exhausted.

Note: Retry configuration depends on the Spring Retry version. In modern Spring applications, Resilience4j is also commonly used for retry, circuit breaker, and other resilience patterns.

### When to retry

Retry when:

- The failure is likely temporary.
- The operation can safely be repeated.
- The failure is explicitly classified as retryable.

Do not blindly retry:

- Invalid input.
- Authentication failures.
- Authorization failures.
- Business validation errors.
- Permanent resource-not-found errors.

### Important considerations

- Configure a maximum number of attempts.
- Avoid retrying non-idempotent operations without protection.
- Set an overall time budget.
- Avoid retrying at multiple service layers simultaneously.
- Record retry attempts through logs and metrics.

---

## 2. Exponential Backoff

Exponential backoff increases the waiting time between retry attempts.

Instead of retrying continuously, the client gradually increases the delay.

### Formula

```text
delay = initialDelay * multiplier ^ retryAttempt
```

Example configuration:

```text
Initial delay = 1 second
Multiplier    = 2
Maximum delay = 10 seconds
```

| Attempt | Delay |
|---|---:|
| First retry | 1 second |
| Second retry | 2 seconds |
| Third retry | 4 seconds |
| Fourth retry | 8 seconds |
| Fifth retry | 10 seconds (capped) |

### Why exponential backoff is important

Imagine 1,000 application instances calling the same payment service.

If the payment service becomes unavailable and all instances retry every second, the service may receive another large traffic spike when it is already struggling.

Exponential backoff reduces unnecessary repeated requests and gives the dependent service time to recover.

### Spring Retry example

```java
@Retryable(
    retryFor = ResourceAccessException.class,
    maxAttempts = 5,
    backoff = @Backoff(
        delay = 1000,
        multiplier = 2,
        maxDelay = 10000
    )
)
public PaymentResponse callPaymentService() {

    return paymentClient.processPayment();
}
```

### Advantages

- Reduces pressure on unavailable services.
- Prevents aggressive retry loops.
- Gives downstream services time to recover.
- Improves reliability during temporary outages.

### Limitation

Exponential backoff alone does not prevent multiple clients from retrying at approximately the same time. Jitter addresses this problem.

---

## 3. Jitter

Jitter introduces randomness into retry delays.

Without jitter, multiple clients may retry simultaneously, creating a synchronized traffic spike known as the thundering herd problem.

### Without jitter

```text
Client 1: Retry after 2 seconds
Client 2: Retry after 2 seconds
Client 3: Retry after 2 seconds
Client 4: Retry after 2 seconds
```

All clients retry at nearly the same time.

### With jitter

```text
Client 1: Retry after 1.4 seconds
Client 2: Retry after 1.8 seconds
Client 3: Retry after 2.3 seconds
Client 4: Retry after 2.7 seconds
```

Requests are distributed over time.

### Common jitter strategies

**1. Full Jitter**

Randomly selects a delay between zero and the calculated exponential delay.

```text
delay = random(0, min(maxDelay, initialDelay * 2^attempt))
```

**2. Equal Jitter**

Uses half of the calculated delay as a fixed component and randomizes the remaining half.

```text
baseDelay = min(maxDelay, initialDelay * 2^attempt)

delay = baseDelay / 2 + random(0, baseDelay / 2)
```

**3. Decorrelated Jitter**

Calculates the next delay using the previous delay and a random multiplier.

```text
delay = min(maxDelay, random(initialDelay, previousDelay * 3))
```

### Example using Java

```java
public Duration calculateRetryDelay(int attempt) {

    long initialDelay = 1000;
    long maxDelay = 10000;

    long exponentialDelay = Math.min(
        maxDelay,
        initialDelay * (1L << attempt)
    );

    long jitter = ThreadLocalRandom.current()
        .nextLong(exponentialDelay + 1);

    return Duration.ofMillis(jitter);
}
```

Production implementations should also guard against excessive attempt values and numeric overflow.

### Exponential backoff vs jitter

| Exponential Backoff | Jitter |
|---|---|
| Increases retry delay exponentially | Adds randomness to retry delay |
| Controls retry frequency | Prevents synchronized retries |
| Reduces pressure on downstream services | Spreads traffic over time |
| Can still produce synchronized retries | Reduces thundering herd behavior |

**Interview point:** Exponential backoff controls how frequently a client retries, while jitter prevents many clients from retrying at the same time.

---

## 4. Circuit Breaker

A circuit breaker prevents an application from continuously calling a failing downstream service.

It temporarily blocks requests when failures cross a configured threshold.

It protects the application from cascading failures and gives the dependent service time to recover.

### Circuit breaker states

**1. CLOSED**

- Requests are allowed.
- Failures are monitored.
- When the configured failure threshold is reached, the circuit opens.

**2. OPEN**

- Requests are rejected immediately.
- The downstream service is not called.
- The application can execute a fallback.
- After a configured wait duration, the circuit transitions to half-open.

**3. HALF_OPEN**

- A limited number of test requests are allowed.
- If these requests succeed, the circuit closes.
- If they fail, the circuit opens again.

### State transition

```text
             Failure threshold reached
        CLOSED --------------------------> OPEN
          ^                                  |
          |                                  |
          | Success                          | Wait duration expires
          |                                  |
          +------------- HALF_OPEN <---------+
                         |
                         |
                  Test requests fail
                         |
                         v
                        OPEN
```

### Spring Boot example using Resilience4j

```java
@Service
public class PaymentService {

    private final PaymentClient paymentClient;

    public PaymentService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }

    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "paymentFallback"
    )
    public PaymentResponse processPayment(
            PaymentRequest request) {

        return paymentClient.processPayment(request);
    }

    public PaymentResponse paymentFallback(
            PaymentRequest request,
            Throwable exception) {

        return PaymentResponse.pending(
            "Payment service temporarily unavailable"
        );
    }
}
```

### Configuration example

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

In this example:

- The circuit monitors a window of 10 calls.
- At least 5 calls are required before calculating the failure rate.
- If the failure rate reaches 50%, the circuit opens.
- After 10 seconds, it allows 3 test calls in half-open state.

### Circuit breaker vs retry

| Retry | Circuit Breaker |
|---|---|
| Repeats a failed request | Stops requests to an unhealthy service |
| Useful for temporary failures | Useful for sustained failures |
| Can increase traffic | Reduces traffic |
| Waits and tries again | Rejects calls while open |

**Important:** Retry and circuit breaker can be combined, but their order and configuration matter. Avoid retrying repeatedly while the circuit is open.

---

## 5. Timeout Management

A timeout defines the maximum time an application waits for an operation to complete.

Without proper timeout configuration, application threads and connections may remain blocked while waiting for an unavailable service.

### Types of timeouts

**1. Connection Timeout**

Maximum time allowed to establish a connection.

**2. Read Timeout**

Maximum time allowed to wait for a response after establishing a connection.

**3. Write Timeout**

Maximum time allowed to send request data.

**4. Request Timeout**

Maximum time allowed for the complete request operation.

**5. Database Query Timeout**

Maximum time allowed for a database query to execute.

**6. Transaction Timeout**

Maximum allowed duration for a transaction.

### Example

Suppose an API calls three downstream services:

```text
Order Service
    |
    +----> Payment Service
    |
    +----> Inventory Service
    |
    +----> Notification Service
```

If each service can wait indefinitely, the Order Service may exhaust its request threads.

A timeout ensures that waiting ends within a predictable time budget.

### RestClient example

```java
@Bean
public RestClient restClient() {

    HttpClient httpClient = HttpClient.create()
        .option(
            ChannelOption.CONNECT_TIMEOUT_MILLIS,
            2000
        )
        .responseTimeout(Duration.ofSeconds(3));

    return RestClient.builder()
        .requestFactory(
            new ReactorClientHttpRequestFactory(httpClient)
        )
        .build();
}
```

The exact request-factory configuration depends on the Spring and HTTP client versions. Configure connection, response, and request timeouts explicitly for the chosen client.

### Database query timeout

```java
@Transactional(timeout = 5)
public void processOrder() {

    // Database operations
}
```

### Timeout budget

Consider an API with a total response-time budget of 5 seconds.

```text
API Gateway          : 500 ms
Order Service        : 1000 ms
Payment Service      : 2000 ms
Database             : 1000 ms
Other processing     : 500 ms
--------------------------------
Total                : 5000 ms
```

The timeout configuration must account for the total request budget, including network overhead, retries, and processing time.

### Best practices

- Configure timeouts for every external dependency.
- Avoid unlimited connection and read timeouts.
- Keep downstream timeouts within the upstream deadline.
- Propagate request deadlines where supported.
- Reserve time for response processing and cleanup.
- Monitor timeout rates and latency percentiles.

---

## 6. Fallback Strategies

A fallback is an alternative behavior executed when the primary operation cannot complete successfully.

It helps maintain partial application functionality during downstream failures.

### Example

Suppose a product page retrieves:

- Product details from Product Service.
- Product recommendations from Recommendation Service.
- Product reviews from Review Service.

If Recommendation Service is unavailable, the product page can still display product details and reviews.

### Common fallback strategies

**1. Default Value**

Return a predefined response.

```java
public List<Product> getRecommendations() {

    try {
        return recommendationClient.getRecommendations();
    } catch (ServiceUnavailableException ex) {
        return Collections.emptyList();
    }
}
```

**2. Cached Response**

Return previously cached data.

```java
public Product getProduct(Long productId) {

    try {
        Product product = productClient.getProduct(productId);

        cache.put(productId, product);

        return product;

    } catch (ServiceUnavailableException ex) {

        return cache.get(productId);
    }
}
```

**3. Degraded Functionality**

Disable noncritical features while preserving essential functionality.

Example: Display product information without recommendations.

**4. Alternative Service**

Use another provider when the primary provider is unavailable.

Example: Switch to an alternative SMS provider.

**5. Asynchronous Processing**

Accept the request and process it later.

Example: Store a notification event in a queue when the notification provider is unavailable.

### Important considerations

- Fallback responses must be clearly identified.
- Avoid returning misleading success responses.
- Do not use stale cached data for critical financial decisions without validation.
- Fallbacks should not hide serious application failures.
- Monitor fallback execution frequency.

**Interview point:** A fallback is not always a successful completion. For example, a payment service should not return a successful payment response simply because the real payment provider is unavailable. It may return a pending or unknown status instead.

---

## 7. Bulkhead Isolation

Bulkhead is a resilience pattern that isolates resources so that failure in one component does not affect the entire application.

The name comes from ship compartments. If one compartment floods, the remaining compartments can still function.

### Problem without bulkhead

Suppose an application has:

```text
Application
    |
    +----> Payment Service
    |
    +----> Notification Service
    |
    +----> Reporting Service
```

If Reporting Service becomes slow and consumes all available threads, requests to Payment and Notification services may also fail.

### Solution with bulkhead

Allocate separate resource pools:

```text
Application
    |
    +----> Payment Pool
    |          |
    |          +----> Payment Service
    |
    +----> Notification Pool
    |          |
    |          +----> Notification Service
    |
    +----> Reporting Pool
               |
               +----> Reporting Service
```

A failure in Reporting Service cannot consume all resources allocated to Payment Service.

### Resilience4j example

```java
@Service
public class ReportingService {

    @Bulkhead(
        name = "reportingService",
        type = Bulkhead.Type.THREADPOOL
    )
    public Report generateReport() {

        return reportingClient.generate();
    }
}
```

### Configuration

```yaml
resilience4j:
  bulkhead:
    instances:
      reportingService:
        maxConcurrentCalls: 10
        maxWaitDuration: 100ms

  thread-pool-bulkhead:
    instances:
      reportingService:
        coreThreadPoolSize: 5
        maxThreadPoolSize: 10
        queueCapacity: 20
```

### Bulkhead types

**1. Semaphore Bulkhead**

- Limits the number of concurrent executions.
- Does not create a dedicated thread pool.
- Useful for controlling concurrency.

**2. Thread Pool Bulkhead**

- Uses a separate thread pool.
- Isolates execution resources.
- Useful when blocking operations must be isolated.

### Bulkhead vs Circuit Breaker

| Bulkhead | Circuit Breaker |
|---|---|
| Isolates resources | Controls calls based on failure behavior |
| Limits concurrent execution | Stops calls when the dependency is unhealthy |
| Prevents resource exhaustion | Prevents repeated calls to failing services |
| Protects independent workloads | Protects against cascading failures |

---

## 8. Idempotency

An operation is idempotent if executing it multiple times produces the same final effect as executing it once.

Idempotency is especially important in distributed systems because requests can be repeated due to:

- Client retries.
- Network timeouts.
- Message broker redelivery.
- Duplicate events.
- Gateway retries.
- Application restarts.

### Example: Payment processing

A client sends a payment request.

```text
POST /payments
Idempotency-Key: payment-12345
```

The payment service processes the request, but the response gets lost due to a network timeout.

The client retries the same request.

Without idempotency, the customer might be charged twice.

With idempotency, the service recognizes the existing request and returns its previous result.

### Implementation approach

1. Client generates a unique idempotency key.
2. Client sends the key with the request.
3. Server checks whether the key already exists.
4. If it exists and the operation is complete, return the stored result.
5. If it does not exist, process the operation.
6. Store the key, request identity, and result.
7. Return the response.

### Database table example

```sql
CREATE TABLE idempotency_records (
    id BIGINT PRIMARY KEY,
    idempotency_key VARCHAR(100) UNIQUE NOT NULL,
    request_hash VARCHAR(255) NOT NULL,
    response_body TEXT,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMP NOT NULL
);
```

### Spring Boot example

```java
@Service
public class PaymentService {

    private final IdempotencyRepository repository;

    public PaymentService(IdempotencyRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public PaymentResponse processPayment(
            String idempotencyKey,
            PaymentRequest request) {

        var existing = repository
            .findByIdempotencyKey(idempotencyKey);

        if (existing.isPresent()) {

            IdempotencyRecord record = existing.get();

            if (!record.getRequestHash()
                    .equals(hashRequest(request))) {

                throw new IllegalArgumentException(
                    "Idempotency key reused with different request"
                );
            }

            if (record.isCompleted()) {
                return record.getResponse();
            }

            throw new PaymentProcessingException(
                "Payment request is already processing"
            );
        }

        // Create a durable processing record and execute
        // the payment with appropriate concurrency protection.

        return executeAndStorePayment(
            idempotencyKey,
            request
        );
    }
}
```

This is an illustrative example. A production implementation must handle concurrent requests using database uniqueness constraints, atomic inserts or locking, transaction boundaries, and a defined recovery policy for records left in the PROCESSING state.

### Important considerations

- Idempotency keys must be unique within the appropriate scope.
- Store request identity or a request hash.
- Reject reuse of a key with a different request.
- Use database constraints to prevent concurrent duplicate processing.
- Define an expiration or retention policy.
- Ensure the actual side effect is protected, not just the API response.

### Idempotent HTTP methods

| HTTP Method | Typical Semantics |
|---|---|
| GET | Idempotent |
| PUT | Idempotent |
| DELETE | Idempotent |
| POST | Not necessarily idempotent |
| PATCH | Depends on the operation |

**Interview point:** Idempotency does not mean that the same request is executed only once. It means repeated executions produce the same intended final effect.

---

## 9. Dead-Letter Queues (DLQ)

A Dead-Letter Queue stores messages that cannot be successfully processed after configured retry attempts or due to permanent processing errors.

It prevents problematic messages from blocking normal message processing.

### Example using Kafka

Suppose an Order Service publishes order events to Kafka.

```text
Order Service
      |
      v
orders-topic
      |
      v
Order Consumer
      |
      +----> Processing Successful
      |
      +----> Processing Failed
                   |
                   v
              Retry Topic
                   |
                   v
              Retry Consumer
                   |
                   +----> Success
                   |
                   +----> Failure
                                |
                                v
                         Dead-Letter Topic
```

### Why DLQ is important

- Preserves failed messages.
- Prevents repeated processing of permanently invalid messages.
- Supports investigation and debugging.
- Allows controlled replay after fixing the issue.
- Improves visibility into message-processing failures.

### Spring Kafka example

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler(
        KafkaTemplate<Object, Object> kafkaTemplate) {

    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(
            kafkaTemplate,
            (record, exception) ->
                new TopicPartition(
                    record.topic() + ".DLT",
                    record.partition()
                )
        );

    FixedBackOff backOff = new FixedBackOff(
        1000L,
        3L
    );

    return new DefaultErrorHandler(
        recoverer,
        backOff
    );
}
```

This configuration retries according to the configured backoff and then publishes the failed record to a dead-letter topic.

### DLQ best practices

- Preserve the original message and relevant headers.
- Include exception details and failure metadata.
- Monitor DLQ message count.
- Define ownership and investigation procedures.
- Implement controlled replay.
- Protect sensitive data in failed messages.
- Avoid infinite replay loops.

### DLQ vs Retry Queue

| Retry Queue | Dead-Letter Queue |
|---|---|
| Stores messages waiting for another processing attempt | Stores messages that exhausted retry handling or cannot be processed |
| Intended for temporary failures | Intended for investigation and controlled recovery |
| Messages are expected to be retried | Messages require diagnosis or an explicit replay decision |

---

## 10. Poison Messages

A poison message is a message that repeatedly fails during processing and is unlikely to succeed without intervention or a change in processing logic.

### Common causes

- Invalid JSON or malformed payload.
- Missing mandatory fields.
- Unsupported message version.
- Invalid business data.
- Schema incompatibility.
- Unexpected null values.
- Application bugs.
- Messages exceeding configured size limits.

### Example

A consumer expects:

```json
{
  "orderId": 101,
  "amount": 500
}
```

But receives:

```json
{
  "orderId": "INVALID",
  "amount": "UNKNOWN"
}
```

The consumer cannot deserialize or validate the message.

If the broker repeatedly redelivers this message, it may waste resources or block progress.

### Handling strategy

1. Validate the message before business processing.
2. Classify the failure as retryable or non-retryable.
3. Retry only temporary failures.
4. Move permanently invalid messages to a DLQ.
5. Capture the original payload and failure reason.
6. Investigate and correct the data or processing issue.
7. Replay only after the underlying problem is resolved.

### Poison message vs transient failure

| Poison Message | Transient Failure |
|---|---|
| Usually caused by invalid data or incompatible processing | Usually caused by temporary infrastructure problems |
| Repeated retries are unlikely to help | Retry may succeed |
| Often routed to DLQ | Usually handled through retry |
| Requires investigation or correction | Requires recovery of the dependent system |

---

## 11. Partial Failure Handling

A partial failure occurs when some operations in a distributed workflow succeed while others fail.

In distributed systems, a single business operation may involve multiple services, databases, and external providers.

There is no guarantee that all operations will succeed or fail together.

### Example: E-commerce order

```text
Create Order          SUCCESS
Reserve Inventory     SUCCESS
Process Payment       FAILURE
Send Notification     NOT EXECUTED
```

The order has been created and inventory reserved, but payment failed.

The system must decide how to recover the already completed operations.

### Common strategies

**1. Continue with Partial Results**

Use when individual operations are independent.

Example: A dashboard retrieves data from five services. If one service fails, the dashboard displays available data and marks the missing section as unavailable.

**2. Compensate Successful Operations**

Reverse or logically undo completed business operations.

Example: Release reserved inventory when payment fails.

**3. Retry Failed Operations**

Retry only the failed step if it is safe and appropriate.

**4. Mark Workflow as Pending**

Store the workflow state and continue processing asynchronously.

**5. Manual Intervention**

Use when automated recovery is unsafe or impossible.

### Example workflow states

```text
CREATED
   |
   v
INVENTORY_RESERVED
   |
   v
PAYMENT_PENDING
   |
   +----> PAYMENT_SUCCESS
   |            |
   |            v
   |         CONFIRMED
   |
   +----> PAYMENT_FAILED
                |
                v
        RELEASE_INVENTORY
                |
                v
            CANCELLED
```

### Important considerations

- Track the state of every business step.
- Persist workflow progress.
- Avoid assuming that a failed response means the operation did not happen.
- Make recovery operations idempotent.
- Record correlation IDs across services.
- Support reconciliation of inconsistent states.

---

## 12. Error Recovery

Error recovery is the process of restoring an application or business workflow to a consistent and operational state after a failure.

Recovery may involve retrying, restarting, replaying events, restoring state, or executing compensation logic.

### Common recovery techniques

**1. Automatic Retry**

Retry temporary failures using controlled backoff and jitter.

**2. Circuit Recovery**

Allow test requests after the circuit breaker wait duration and close the circuit when the service recovers.

**3. Message Replay**

Replay failed or unprocessed events from a retry topic or DLQ after correcting the underlying problem.

**4. Database Recovery**

Use database backups, transaction logs, replication, or point-in-time recovery according to the recovery plan.

**5. Service Restart**

Restart unhealthy application instances when appropriate, while ensuring that in-flight operations are handled safely.

**6. Reconciliation**

Compare the state of related systems and repair inconsistencies.

Example: Compare payment records with order records to identify payments that succeeded but were not reflected in the Order Service.

**7. Graceful Degradation**

Continue providing critical functionality while temporarily disabling nonessential features.

### Recovery objectives

**Recovery Time Objective (RTO)**

The maximum acceptable time to restore a service after a disruption.

Example: A payment service must recover within 30 minutes.

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

Example: An RPO of 5 minutes means the recovery plan aims to limit data loss to the most recent 5 minutes of changes.

### Monitoring during recovery

Monitor:

- Error rate.
- Request latency.
- Retry count.
- Circuit breaker state.
- DLQ size.
- Message processing lag.
- Database connection pool usage.
- Service health.
- Recovery duration.

---

## 13. Compensation Transactions

A compensation transaction is a business operation that counteracts the effect of a previously completed operation.

It is commonly used in distributed systems when a workflow spans multiple services and cannot use a single ACID database transaction.

Compensation is a key concept in the Saga pattern.

### Example: Travel booking

A travel booking workflow involves:

1. Flight Service books a flight.
2. Hotel Service reserves a room.
3. Payment Service charges the customer.

Suppose flight booking and hotel reservation succeed, but payment fails.

The system may execute compensation operations:

- Cancel hotel reservation.
- Cancel flight booking.

These operations attempt to restore a valid business state.

### Saga workflow

```text
             Start Booking
                   |
                   v
           Book Flight
                   |
                   v
           Reserve Hotel
                   |
                   v
           Process Payment
                   |
             +-----+-----+
             |           |
          SUCCESS      FAILURE
             |           |
             v           v
       Booking Done   Cancel Hotel
                         |
                         v
                     Cancel Flight
                         |
                         v
                   Booking Cancelled
```

### Compensation mapping

| Forward Transaction | Compensation Transaction |
|---|---|
| Reserve inventory | Release inventory |
| Book flight | Cancel flight |
| Reserve hotel | Cancel reservation |
| Charge payment | Refund payment |
| Create shipment | Cancel shipment, if possible |
| Allocate resource | Release resource |

### Compensation is not a database rollback

A database rollback reverses uncommitted changes within a transaction.

A compensation transaction is a new business operation that counteracts an already committed operation.

For example:

```text
Payment Service:
    Charge customer: SUCCESS

Inventory Service:
    Reserve stock: SUCCESS

Order Service:
    Final confirmation: FAILURE

Recovery:
    Refund payment
    Release reserved stock
```

The refund is not a rollback of the original payment transaction. It is a separate transaction with its own outcome and audit record.

### Important characteristics

- Compensation may not restore the exact original state.
- Compensation can fail and may need retries.
- Compensation operations should be idempotent.
- The workflow must track forward and compensation states.
- Some actions cannot be fully reversed.
- Business rules determine the correct compensation behavior.

### Spring Boot-style compensation example

```java
@Service
public class OrderSagaService {

    private final InventoryService inventoryService;
    private final PaymentService paymentService;

    public OrderSagaService(
            InventoryService inventoryService,
            PaymentService paymentService) {

        this.inventoryService = inventoryService;
        this.paymentService = paymentService;
    }

    public void placeOrder(OrderRequest request) {

        boolean inventoryReserved = false;

        try {

            inventoryService.reserve(
                request.getProductId(),
                request.getQuantity()
            );

            inventoryReserved = true;

            paymentService.charge(
                request.getCustomerId(),
                request.getAmount()
            );

        } catch (Exception exception) {

            if (inventoryReserved) {
                inventoryService.release(
                    request.getProductId(),
                    request.getQuantity()
                );
            }

            throw new OrderProcessingException(
                "Order processing failed",
                exception
            );
        }
    }
}
```

This example demonstrates the compensation concept. Production Saga implementations should persist workflow state, use durable events or orchestration, make compensation idempotent, and handle compensation failures independently. An in-memory boolean is not sufficient for crash recovery.

---

# 14. Saga Pattern: Orchestration vs Choreography

The Saga pattern manages a long-running distributed transaction by dividing it into smaller local transactions.

Each service commits its own transaction. If a later step fails, compensating transactions are executed where necessary.

### 1. Saga Orchestration

A central orchestrator controls the workflow.

```text
              Saga Orchestrator
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Order      Inventory   Payment
       Service     Service    Service
```

The orchestrator:

- Starts the workflow.
- Invokes participating services.
- Tracks execution state.
- Handles failures.
- Triggers compensation operations.

**Advantages**

- Centralized workflow visibility.
- Easier to understand complex business processes.
- Explicit failure and compensation handling.
- Easier workflow monitoring.

**Disadvantages**

- Orchestrator can become complex.
- Services depend on the orchestration contract.
- Requires reliable persistence and recovery.

### 2. Saga Choreography

Services communicate through events without a central orchestrator.

```text
Order Created
      |
      v
Inventory Service
      |
      v
Inventory Reserved Event
      |
      v
Payment Service
      |
      v
Payment Completed Event
      |
      v
Order Service
```

Each service reacts to events and publishes its own events.

**Advantages**

- Loose coupling between services.
- No central workflow controller.
- Suitable for event-driven systems.

**Disadvantages**

- Workflow visibility can be difficult.
- Event dependencies become complex.
- Failure handling and compensation are harder to coordinate.
- Debugging requires distributed tracing and event correlation.

### Orchestration vs Choreography

| Feature | Orchestration | Choreography |
|---|---|---|
| Workflow control | Central orchestrator | Distributed across services |
| Communication | Commands and responses/events | Primarily events |
| Coupling | Services depend on workflow commands | Services react to event contracts |
| Monitoring | Centralized workflow state | Requires event correlation |
| Complexity | Centralized complexity | Distributed complexity |
| Best suited for | Complex workflows | Simpler event-driven workflows |

---

# 15. Combining Distributed Resilience Patterns

In production systems, these patterns are often combined.

Consider a Spring Boot Order Service calling Payment Service.

```text
                Order Service
                     |
                     v
               Timeout Check
                     |
                     v
                Circuit Breaker
                     |
                     v
                  Retry
               +-----+-----+
               |           |
            Success      Failure
               |           |
               v           v
          Return Result  Fallback
                           |
                           v
                    Mark Payment
                       Pending
                           |
                           v
                    Persist Event
                           |
                           v
                       Kafka
                           |
                           v
                    Retry Consumer
                           |
                    +------+------+
                    |             |
                 Success        Failure
                    |             |
                    v             v
               Update Order      DLQ
                    |
                    v
               Reconciliation
```

### Responsibility of each pattern

| Pattern | Responsibility |
|---|---|
| Timeout | Limits waiting time |
| Retry | Repeats temporary failures |
| Exponential backoff | Increases waiting time between retries |
| Jitter | Randomizes retry intervals |
| Circuit breaker | Stops calls to unhealthy dependencies |
| Fallback | Provides alternative behavior |
| Bulkhead | Isolates resources |
| Idempotency | Prevents duplicate business effects |
| Retry queue | Supports delayed message retries |
| DLQ | Stores messages that cannot be processed |
| Poison message handling | Isolates permanently problematic messages |
| Saga | Coordinates distributed business transactions |
| Compensation | Counteracts completed business operations |
| Reconciliation | Detects and repairs inconsistent business state |

---

# 16. Production Best Practices

1. **Define failure categories:** Separate transient, permanent, business, infrastructure, and unknown failures.

2. **Set timeouts:** Never allow external service calls to wait indefinitely.

3. **Use bounded retries:** Configure maximum attempts and an overall deadline.

4. **Apply exponential backoff and jitter:** Prevent aggressive and synchronized retries.

5. **Use circuit breakers:** Protect the application from unhealthy downstream services.

6. **Isolate resources:** Use bulkheads to protect critical operations from unrelated failures.

7. **Implement idempotency:** Protect payment, order, inventory, and message-processing operations against duplicates.

8. **Use DLQs:** Preserve failed messages for investigation and controlled replay.

9. **Handle poison messages:** Do not repeatedly retry messages that cannot succeed without correction.

10. **Persist workflow state:** Ensure distributed workflows can recover after application restarts.

11. **Make compensation reliable:** Compensation operations must be retryable, idempotent, and observable.

12. **Implement reconciliation:** Periodically compare related systems to identify inconsistent states.

13. **Use distributed tracing:** Propagate correlation IDs and trace IDs across service boundaries.

14. **Monitor resilience metrics:** Track retry rates, circuit states, timeout rates, DLQ size, and recovery duration.

15. **Test failure scenarios:** Simulate network outages, slow services, duplicate messages, database failures, and application restarts.

---

# 17. Important Interview Questions and Answers

### Q1. Why do we need distributed error management?

Distributed systems depend on multiple independent services. A failure in one service can affect other services and cause cascading failures. Distributed error management provides controlled retries, timeouts, circuit breakers, fallbacks, and recovery mechanisms to maintain system reliability.

### Q2. What is the difference between retry and circuit breaker?

Retry repeats an operation after a temporary failure. Circuit breaker stops requests to a dependency when its failure rate becomes high. Retry attempts recovery, whereas a circuit breaker prevents repeated calls to an unhealthy service.

### Q3. Why should we use exponential backoff with jitter?

Exponential backoff increases the delay between retries. Jitter adds randomness to those delays. Together, they reduce unnecessary traffic and prevent multiple clients from retrying simultaneously.

### Q4. What happens if we retry a payment request without idempotency?

The payment may be processed multiple times if the first request succeeds but its response is lost. An idempotency key allows the payment service to identify duplicate requests and return the existing result rather than creating another payment.

### Q5. What is the difference between a timeout and a circuit breaker?

A timeout limits how long an individual operation can wait. A circuit breaker tracks dependency health and blocks requests when failures cross a threshold. A timeout handles slow operations, while a circuit breaker protects against repeated failures.

### Q6. What is the difference between bulkhead and circuit breaker?

Bulkhead isolates resources such as threads and concurrent execution slots. Circuit breaker prevents calls to an unhealthy dependency. Bulkhead protects resource availability, while circuit breaker controls failure propagation.

### Q7. What is a Dead-Letter Queue?

A DLQ stores messages that cannot be processed successfully after configured retry handling or because of permanent errors. It helps preserve failed messages for investigation, correction, and controlled replay.

### Q8. What is a poison message?

A poison message is a message that repeatedly fails processing due to invalid data, incompatible schemas, or processing errors. Such messages should be isolated rather than retried indefinitely.

### Q9. What is partial failure in a distributed system?

Partial failure occurs when some steps in a distributed workflow succeed while other steps fail. For example, inventory reservation may succeed while payment fails. The system must retry, compensate, or maintain a pending workflow state to recover safely.

### Q10. What is a compensation transaction?

A compensation transaction is a new business operation that counteracts the effect of a previously completed transaction. For example, if payment succeeds but order processing fails, the application may issue a refund.

### Q11. What is the Saga pattern?

Saga is a distributed transaction management pattern in which a business workflow consists of multiple local transactions. If a step fails, compensating transactions are executed to restore an acceptable business state.

### Q12. What is the difference between Saga and two-phase commit?

Two-phase commit coordinates a distributed transaction through prepare and commit phases, requiring transactional coordination across participants. Saga uses independently committed local transactions and compensation logic. Saga is often more suitable for loosely coupled microservices but does not provide automatic atomic rollback.

### Q13. Can a circuit breaker replace retry?

No. Retry and circuit breaker solve different problems. Retry handles temporary failures, while circuit breaker prevents repeated requests when a service is unhealthy. They are complementary patterns.

### Q14. How do you handle a downstream service that is slow but not completely unavailable?

Configure connection and response timeouts, monitor latency, limit concurrency through bulkheads, and use circuit breakers when failure thresholds are reached. Retry only when appropriate and within the remaining request deadline.

### Q15. How do you handle duplicate Kafka messages?

Kafka consumers should be designed for idempotent processing. A consumer can maintain a unique event ID or business transaction ID in a database and enforce uniqueness constraints. If the event was already processed, the consumer skips the duplicate business effect.

### Q16. What happens if compensation itself fails?

Compensation should be tracked as an independent workflow step. The application can retry it with backoff, persist its state, raise alerts, and send the workflow for manual intervention if automated recovery is exhausted. Reconciliation can later identify unresolved inconsistencies.

### Q17. How do you prevent cascading failures?

Use bounded timeouts, controlled retries, exponential backoff, jitter, circuit breakers, bulkheads, rate limiting, graceful degradation, and resource isolation. Monitor dependency health and avoid unlimited waiting or retries.

### Q18. How do you recover after a service restart during a Saga?

Persist the Saga state and transaction progress in durable storage. After restarting, the orchestrator or workflow processor reads the saved state and resumes the pending step or compensation. Do not rely only on in-memory variables.

---

# 18. Practical Scenario: Payment Service Failure

**Scenario:** An Order Service calls a Payment Service. The Payment Service becomes unavailable after receiving a payment request.

### Problem

- The Order Service sends a payment request.
- Payment Service may process the payment but the response is lost.
- Order Service experiences a timeout.
- A retry could create a duplicate payment.
- The order workflow remains incomplete.

### Recommended solution

1. Configure connection and response timeouts.
2. Use an idempotency key for every payment operation.
3. Retry only eligible transient failures.
4. Use exponential backoff with jitter.
5. Use a circuit breaker to stop calls during sustained failures.
6. Return a payment status such as `PENDING` or `UNKNOWN` when the outcome is uncertain.
7. Persist the payment workflow state.
8. Publish an event for asynchronous reconciliation.
9. Use Kafka retry handling and a DLQ for failed event processing.
10. Reconcile payment status with the payment provider.
11. If payment succeeded but the order cannot be completed, initiate a refund when business rules require it.

### Example state transitions

```text
PAYMENT_INITIATED
       |
       v
PAYMENT_PROCESSING
       |
       +------> PAYMENT_SUCCESS
       |
       +------> PAYMENT_FAILED
       |
       +------> PAYMENT_UNKNOWN
                     |
                     v
               RECONCILIATION
                     |
             +-------+-------+
             |               |
             v               v
       PAYMENT_SUCCESS   PAYMENT_FAILED
             |               |
             v               v
       CONFIRM ORDER     CANCEL ORDER
```

**Important:** A timeout does not prove that a payment failed. The provider may have completed the payment even though the response never reached the caller. Reconciliation and idempotency are essential for handling this uncertainty.

---

# 19. Quick Revision Cheat Sheet

| Concept | One-Line Explanation |
|---|---|
| Retry | Repeat an operation after a failure |
| Exponential Backoff | Increase the waiting time between retries |
| Jitter | Add randomness to retry delays |
| Circuit Breaker | Stop calling an unhealthy service temporarily |
| Timeout | Limit how long an operation can wait |
| Fallback | Execute alternative behavior when the primary operation fails |
| Bulkhead | Isolate resources to prevent failure spreading |
| Idempotency | Ensure repeated requests do not create duplicate business effects |
| Dead-Letter Queue | Store messages that cannot be processed successfully |
| Poison Message | A message that repeatedly fails processing |
| Partial Failure | Some workflow operations succeed while others fail |
| Error Recovery | Restore application or workflow operation after failure |
| Compensation | Counteract a previously completed business operation |
| Saga | Coordinate distributed transactions using local transactions and compensation |
| Reconciliation | Compare systems and correct inconsistent business states |

## Key Interview Takeaways

- Retry is useful for temporary failures, not permanent business errors.
- Exponential backoff reduces retry pressure; jitter prevents synchronized retries.
- Circuit breakers prevent cascading failures.
- Timeouts protect threads, connections, and request latency.
- Fallbacks provide graceful degradation but must not report false success.
- Bulkheads isolate resource consumption.
- Idempotency is essential for safe retries and duplicate message delivery.
- DLQs preserve messages that cannot be processed.
- Poison messages should not be retried indefinitely.
- Partial failures require persistent workflow state and recovery logic.
- Saga manages distributed transactions through local transactions.
- Compensation is a new business operation, not a database rollback.
- A timeout does not necessarily mean the downstream operation failed.
- Production systems need observability, reconciliation, and failure testing.