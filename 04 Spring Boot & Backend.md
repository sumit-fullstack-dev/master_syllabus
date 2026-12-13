# 4.1 Spring Framework Fundamentals

The Spring Framework is a Java application framework that simplifies enterprise application development by providing features such as Dependency Injection (DI), Inversion of Control (IoC), Aspect-Oriented Programming (AOP), transaction management, and integration with databases and external systems.

Spring Boot builds on top of Spring Framework and simplifies application configuration through auto-configuration, starter dependencies, and embedded servers.

Understanding Spring fundamentals is essential for developing scalable, maintainable, and loosely coupled applications.

---

## 1. Inversion of Control (IoC)

Inversion of Control is a design principle in which the responsibility for creating objects, managing dependencies, and controlling object lifecycles is transferred from application code to an external container or framework.

In traditional Java development, developers manually create and manage objects using the `new` keyword.

With Spring, the Spring IoC container manages object creation and dependency relationships.

### Without IoC

```java
public class OrderService {

    private PaymentService paymentService;

    public OrderService() {
        this.paymentService = new PaymentService();
    }

    public void placeOrder() {
        paymentService.processPayment();
    }
}
```

Problems:

- `OrderService` directly creates `PaymentService`.
- Classes are tightly coupled.
- Replacing the payment implementation requires code changes.
- Unit testing becomes difficult.
- Object lifecycle management is handled manually.

### With IoC

```java
@Service
public class PaymentService {

    public void processPayment() {
        System.out.println("Payment processed");
    }
}
```

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    public void placeOrder() {
        paymentService.processPayment();
    }
}
```

Spring creates both objects and injects `PaymentService` into `OrderService`.

### IoC flow

```text
        Spring Application
                |
                v
        Spring IoC Container
                |
        +-------+-------+
        |               |
        v               v
  PaymentService   OrderService
                         |
                         v
                 PaymentService
                    Injected
```

### Benefits

- Loose coupling.
- Better testability.
- Centralized object management.
- Easier implementation replacement.
- Improved maintainability.
- Centralized lifecycle management.

**Interview point:** IoC is the principle of transferring object creation and dependency management from application code to a container. Dependency Injection is one of the primary ways Spring implements IoC.

---

## 2. Dependency Injection (DI)

Dependency Injection is a design pattern in which an object's dependencies are supplied by an external component rather than being created by the object itself.

Spring supports three commonly discussed injection approaches:

1. Constructor Injection.
2. Setter Injection.
3. Field Injection.

### 1. Constructor Injection

Dependencies are provided through the class constructor.

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }

    public void placeOrder() {
        paymentService.processPayment();
    }
}
```

Advantages:

- Supports immutable dependencies using `final`.
- Makes mandatory dependencies explicit.
- Easier unit testing.
- Prevents creating an object without required dependencies.
- Helps identify circular dependencies.

When a class has only one constructor, Spring can use it without requiring `@Autowired`.

### 2. Setter Injection

Dependencies are supplied through setter methods.

```java
@Service
public class OrderService {

    private PaymentService paymentService;

    @Autowired
    public void setPaymentService(
            PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}
```

Useful when:

- A dependency is optional.
- A dependency may need to be changed after object construction.
- Setter-based configuration is required.

### 3. Field Injection

Dependencies are injected directly into fields.

```java
@Service
public class OrderService {

    @Autowired
    private PaymentService paymentService;
}
```

Disadvantages:

- Dependencies are not explicit in the constructor.
- Difficult to create the class independently in unit tests.
- Cannot use `final` for ordinary field injection.
- Hides dependency requirements.
- Encourages tightly coupled design.

### Constructor vs Setter vs Field Injection

| Feature | Constructor | Setter | Field |
|---|---|---|---|
| Dependency supplied | During construction | After construction | Directly into field |
| Supports final fields | Yes | No | No |
| Mandatory dependencies | Best choice | Less suitable | Less suitable |
| Optional dependencies | Possible, but less convenient | Suitable | Possible |
| Unit testing | Easy | Easy | More difficult |
| Recommended | Yes | For optional dependencies | Generally avoid |

**Best practice:** Prefer constructor injection for mandatory dependencies.

---

## 3. Spring IoC Container

The Spring IoC container is responsible for managing application objects, called beans.

Its responsibilities include:

- Creating beans.
- Injecting dependencies.
- Managing bean lifecycle.
- Applying bean scopes.
- Processing configuration metadata.
- Managing bean initialization and destruction.
- Supporting application infrastructure such as AOP proxies.

Spring provides two major container interfaces:

1. `BeanFactory`
2. `ApplicationContext`

---

## 4. BeanFactory

`BeanFactory` is the basic IoC container interface in Spring.

It provides fundamental functionality for creating, configuring, and retrieving beans.

### Example

```java
Resource resource =
    new ClassPathResource("beans.xml");

BeanFactory factory =
    new XmlBeanFactory(resource);

OrderService orderService =
    factory.getBean(OrderService.class);
```

`XmlBeanFactory` is deprecated and should not be used in modern applications. The example illustrates the historical API.

### Characteristics

- Basic dependency injection container.
- Supports bean creation and retrieval.
- Traditionally uses lazy initialization for singleton beans.
- Provides core container functionality.
- Suitable as the foundational container abstraction.

### When is BeanFactory used?

It is useful when only basic bean management is needed, although most modern Spring applications use `ApplicationContext`.

---

## 5. ApplicationContext

`ApplicationContext` is an advanced Spring IoC container that extends `BeanFactory`.

It provides additional enterprise application features.

### Responsibilities

- Bean creation and management.
- Dependency injection.
- Internationalization through `MessageSource`.
- Event publication and event listening.
- Resource loading.
- Integration with Spring AOP.
- Support for application infrastructure.
- Automatic registration of several bean post-processors in standard application contexts.

### Example

```java
@Configuration
@ComponentScan("com.example")
public class AppConfig {
}
```

```java
public class Main {

    public static void main(String[] args) {

        ApplicationContext context =
            new AnnotationConfigApplicationContext(
                AppConfig.class
            );

        OrderService service =
            context.getBean(OrderService.class);

        service.placeOrder();
    }
}
```

### BeanFactory vs ApplicationContext

| Feature | BeanFactory | ApplicationContext |
|---|---|---|
| Basic IoC functionality | Yes | Yes |
| Dependency Injection | Yes | Yes |
| Bean lifecycle management | Yes | Yes |
| Event publishing | Not built into the basic interface | Yes |
| Internationalization | Not built into the basic interface | Yes |
| Resource loading | Basic integration | Rich resource support |
| Bean post-processors | Can be registered manually | Automatically registers standard infrastructure processors |
| Typical usage | Basic container scenarios | Most enterprise applications |

**Interview point:** `ApplicationContext` extends `BeanFactory` and provides additional enterprise-oriented capabilities. It is the preferred container in most Spring applications.

---

## 6. Bean Lifecycle

A Spring bean goes through several stages from creation to destruction.

The Spring container manages this lifecycle.

### Bean lifecycle sequence

```text
        Bean Definition
               |
               v
         Instantiate Bean
               |
               v
       Populate Dependencies
               |
               v
     Aware Interface Callbacks
               |
               v
    BeanPostProcessor Before Init
               |
               v
       Initialization Callbacks
               |
               v
     BeanPostProcessor After Init
               |
               v
         Bean Ready for Use
               |
               v
        Application Shutdown
               |
               v
        Destruction Callbacks
```

### Important lifecycle methods

**1. Constructor**

Spring creates the bean instance.

**2. Dependency Injection**

Spring injects the required dependencies.

**3. Aware interfaces**

Spring can provide container-related information through interfaces such as:

- `BeanNameAware`
- `BeanFactoryAware`
- `ApplicationContextAware`

**4. BeanPostProcessor**

Allows custom processing before and after initialization.

**5. Initialization callbacks**

Spring invokes initialization methods.

Common approaches:

- `@PostConstruct`
- `InitializingBean.afterPropertiesSet()`
- Custom `initMethod`

**6. Destruction callbacks**

Spring invokes cleanup methods during container shutdown.

Common approaches:

- `@PreDestroy`
- `DisposableBean.destroy()`
- Custom `destroyMethod`

### Example

```java
@Component
public class DatabaseConnectionManager {

    public DatabaseConnectionManager() {
        System.out.println("1. Constructor called");
    }

    @PostConstruct
    public void initialize() {
        System.out.println("2. Initialization completed");
    }

    @PreDestroy
    public void cleanup() {
        System.out.println("3. Cleanup completed");
    }
}
```

### Custom initialization and destruction methods

```java
@Configuration
public class AppConfig {

    @Bean(
        initMethod = "initialize",
        destroyMethod = "cleanup"
    )
    public DatabaseConnectionManager connectionManager() {
        return new DatabaseConnectionManager();
    }
}
```

### BeanPostProcessor example

```java
@Component
public class CustomBeanPostProcessor
        implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
            Object bean,
            String beanName) {

        System.out.println(
            "Before initialization: " + beanName
        );

        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(
            Object bean,
            String beanName) {

        System.out.println(
            "After initialization: " + beanName
        );

        return bean;
    }
}
```

### Important points

- `@PostConstruct` runs after dependency injection.
- `@PreDestroy` runs during managed bean destruction.
- `BeanPostProcessor` can modify or wrap bean instances.
- AOP proxies may be created during bean post-processing.
- Prototype bean destruction is not automatically managed by the container in the same way as singleton destruction.
- For normal singleton beans, destruction callbacks are invoked when the application context closes gracefully.

---

## 7. Bean Scopes

Bean scope determines how many instances of a bean Spring creates and how long those instances are managed.

### Common Spring bean scopes

**1. Singleton**

- Default scope.
- One bean instance per Spring IoC container and bean definition.
- Shared across multiple injection points.

```java
@Component
@Scope("singleton")
public class UserService {
}
```

**2. Prototype**

- A new instance is created each time the bean is requested from the container.
- Spring manages creation and initialization.
- Spring does not automatically manage its complete destruction lifecycle.

```java
@Component
@Scope("prototype")
public class ReportGenerator {
}
```

**3. Request**

- One instance per HTTP request.
- Available in web-aware Spring application contexts.

```java
@Component
@RequestScope
public class RequestContext {
}
```

**4. Session**

- One instance per HTTP session.

```java
@Component
@SessionScope
public class UserSession {
}
```

**5. Application**

- One instance per ServletContext.

```java
@Component
@ApplicationScope
public class ApplicationSettings {
}
```

**6. WebSocket**

- One instance per WebSocket session.

### Bean scope comparison

| Scope | Instance Creation |
|---|---|
| Singleton | One per container and bean definition |
| Prototype | New instance for each container request |
| Request | One per HTTP request |
| Session | One per HTTP session |
| Application | One per ServletContext |
| WebSocket | One per WebSocket session |

### Important singleton consideration

A singleton bean is shared across requests.

Therefore, singleton services should generally be stateless or designed for thread safety.

Incorrect example:

```java
@Service
public class OrderService {

    private String currentUser;

    public void processOrder(String username) {
        this.currentUser = username;
    }
}
```

If multiple requests execute simultaneously, one request may overwrite another request's `currentUser`.

Better approach:

```java
@Service
public class OrderService {

    public void processOrder(String username) {

        // Request-specific data stays in local variables.
        String currentUser = username;

        // Process order.
    }
}
```

### Prototype bean injected into a singleton

A prototype bean injected directly into a singleton is normally resolved only once when the singleton is created.

It does not automatically produce a new prototype instance for every method invocation.

Use `ObjectProvider` when a fresh instance is required.

```java
@Component
@Scope("prototype")
public class TaskProcessor {
}
```

```java
@Service
public class TaskService {

    private final ObjectProvider<TaskProcessor> provider;

    public TaskService(ObjectProvider<TaskProcessor> provider) {
        this.provider = provider;
    }

    public void execute() {

        TaskProcessor processor =
            provider.getObject();

        // Use the new processor instance.
    }
}
```

---

## 8. Component Scanning

Component scanning allows Spring to automatically discover classes annotated with component stereotype annotations and register them as beans.

Instead of manually defining every bean, Spring scans specified packages.

### Example

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {

        SpringApplication.run(
            Application.class,
            args
        );
    }
}
```

`@SpringBootApplication` includes:

- `@SpringBootConfiguration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

By default, component scanning starts from the package containing the application class and scans its subpackages.

### Custom component scanning

```java
@Configuration
@ComponentScan(
    basePackages = {
        "com.example.service",
        "com.example.repository",
        "com.example.controller"
    }
)
public class AppConfig {
}
```

### How component scanning works

1. Spring identifies the packages to scan.
2. It discovers eligible component classes.
3. It registers bean definitions.
4. The container creates and manages the beans.
5. Dependencies are injected into those beans.

### Best practices

- Keep the main Spring Boot application class in a root package.
- Organize components into meaningful packages.
- Avoid unnecessarily scanning the entire classpath.
- Avoid duplicate bean definitions with conflicting names.

---

## 9. @Component, @Service, @Repository

These annotations are Spring stereotype annotations used to identify classes as Spring-managed components.

### 1. @Component

A generic annotation for a Spring-managed bean.

```java
@Component
public class EmailUtility {

    public void sendEmail() {
        System.out.println("Email sent");
    }
}
```

Use it for general-purpose components that do not clearly belong to a more specific layer.

### 2. @Service

Represents the service or business logic layer.

```java
@Service
public class OrderService {

    public void createOrder() {
        System.out.println("Order created");
    }
}
```

Common responsibilities:

- Business logic.
- Workflow coordination.
- Transaction boundaries.
- Calling repositories and external services.

### 3. @Repository

Represents the data access layer.

```java
@Repository
public class OrderRepository {

    public Order findById(Long id) {
        // Database access logic
        return new Order();
    }
}
```

Important feature:

`@Repository` participates in Spring's persistence exception translation infrastructure when the relevant post-processor and persistence integration are configured.

For example, persistence-specific exceptions can be translated into Spring's `DataAccessException` hierarchy.

### Comparison

| Annotation | Purpose |
|---|---|
| `@Component` | Generic Spring-managed component |
| `@Service` | Business logic layer |
| `@Repository` | Data access layer |
| `@Controller` | MVC web controller |
| `@RestController` | REST API controller |

`@Service` and `@Repository` are specialized forms of `@Component`.

**Interview point:** All three can register beans, but `@Service` and `@Repository` communicate architectural intent. `@Repository` also supports persistence exception translation.

---

## 10. @Configuration and @Bean

`@Configuration` identifies a class that declares bean definitions.

`@Bean` identifies a method whose returned object should be registered as a Spring bean.

These annotations are useful when configuring third-party libraries or creating objects that cannot be annotated with `@Component`.

### Example

```java
@Configuration
public class ApplicationConfig {

    @Bean
    public RestClient restClient() {

        return RestClient.builder()
            .build();
    }

    @Bean
    public ObjectMapper objectMapper() {

        return new ObjectMapper();
    }
}
```

Spring creates and manages the returned objects.

### Using configured beans

```java
@Service
public class ExternalApiService {

    private final RestClient restClient;

    public ExternalApiService(RestClient restClient) {
        this.restClient = restClient;
    }
}
```

### @Configuration vs @Component

A full `@Configuration` class is enhanced by Spring using a proxy mechanism.

This ensures that calls between its `@Bean` methods can respect container-managed bean semantics.

Example:

```java
@Configuration
public class AppConfig {

    @Bean
    public PaymentService paymentService() {
        return new PaymentService();
    }

    @Bean
    public OrderService orderService() {

        return new OrderService(paymentService());
    }
}
```

With full configuration mode, the call to `paymentService()` is intercepted so that the container-managed bean is returned.

### Lite mode

When `@Bean` methods are declared in a regular `@Component` class or another non-full configuration class, they generally operate in lite mode.

Direct Java calls between `@Bean` methods behave like normal method calls and do not receive the same full configuration method interception.

### Best practices

- Use `@Configuration` for application configuration classes.
- Use `@Bean` for third-party objects and explicit configuration.
- Use component scanning for application-owned components.
- Avoid manually creating new instances of objects that should be managed by Spring.

---

## 11. @Primary and @Qualifier

When multiple beans implement the same interface, Spring needs to determine which bean should be injected.

`@Primary` and `@Qualifier` help resolve such ambiguity.

### Example problem

```java
public interface PaymentService {

    void pay();
}
```

```java
@Service
public class UpiPaymentService implements PaymentService {

    @Override
    public void pay() {
        System.out.println("UPI payment");
    }
}
```

```java
@Service
public class CardPaymentService implements PaymentService {

    @Override
    public void pay() {
        System.out.println("Card payment");
    }
}
```

Now Spring finds two candidates for `PaymentService`.

### Solution 1: @Primary

```java
@Service
@Primary
public class UpiPaymentService implements PaymentService {

    @Override
    public void pay() {
        System.out.println("UPI payment");
    }
}
```

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

Spring selects the primary bean when resolving this injection point, unless a more specific qualifier or other resolution rule applies.

### Solution 2: @Qualifier

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
            @Qualifier("cardPaymentService")
            PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}
```

### @Primary vs @Qualifier

| Feature | @Primary | @Qualifier |
|---|---|---|
| Purpose | Default preferred bean | Select a specific bean |
| Applied to | Bean definition | Injection point or bean candidate |
| Selection | Preferred when multiple candidates exist | Narrows the candidate selection |
| Use case | Default implementation | Explicit implementation selection |

**Interview point:** Use `@Primary` when one implementation should be the default. Use `@Qualifier` when a specific implementation is required at a particular injection point.

---

## 12. Circular Dependencies

A circular dependency occurs when two or more beans depend on each other directly or indirectly.

### Example

```text
OrderService
     |
     v
PaymentService
     |
     v
OrderService
```

### Code example

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

```java
@Service
public class PaymentService {

    private final OrderService orderService;

    public PaymentService(OrderService orderService) {
        this.orderService = orderService;
    }
}
```

Both beans require each other during construction.

Spring cannot construct either bean first, so constructor-based circular dependencies result in a bean creation failure.

### Why circular dependencies are problematic

- Strong coupling between services.
- Difficult unit testing.
- Complicated initialization.
- Difficult maintenance.
- Violates separation of responsibilities.
- Can indicate poor application design.

### Solutions

**1. Refactor the design**

Extract shared functionality into a third service.

```text
OrderService ----+
                 |
                 v
            CommonService
                 ^
                 |
PaymentService --+
```

**2. Use events**

Instead of directly calling another service, publish an application event.

```java
public record OrderCreatedEvent(Long orderId) {
}
```

```java
@Service
public class OrderService {

    private final ApplicationEventPublisher publisher;

    public OrderService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    public void createOrder(Long orderId) {

        // Create order.

        publisher.publishEvent(
            new OrderCreatedEvent(orderId)
        );
    }
}
```

```java
@Component
public class PaymentEventListener {

    @EventListener
    public void handle(OrderCreatedEvent event) {

        // Initiate payment.
    }
}
```

**3. Use setter or field injection**

Setter injection can sometimes allow certain singleton circular dependencies to be resolved, but behavior depends on bean type and container configuration.

It should not be the preferred architectural solution.

**4. Use @Lazy**

`@Lazy` can defer creation of a dependency and sometimes break a circular initialization chain.

```java
@Service
public class PaymentService {

    private final OrderService orderService;

    public PaymentService(
            @Lazy OrderService orderService) {

        this.orderService = orderService;
    }
}
```

`@Lazy` is a workaround, not a substitute for proper dependency design.

### Important Spring Boot point

Spring Boot disables circular bean references by default in modern versions. Constructor-based circular dependencies are not automatically resolved.

---

## 13. AOP Fundamentals

AOP stands for Aspect-Oriented Programming.

It is a programming paradigm that separates cross-cutting concerns from the main business logic.

Cross-cutting concerns are functionalities used across multiple application layers.

### Common cross-cutting concerns

- Logging.
- Authentication and authorization.
- Transaction management.
- Performance monitoring.
- Auditing.
- Exception handling.
- Security checks.

### Without AOP

Imagine multiple services requiring logging:

```java
@Service
public class OrderService {

    public void createOrder() {

        System.out.println("Method started");

        // Business logic

        System.out.println("Method completed");
    }
}
```

The same logging code may be repeated across multiple classes.

This creates code duplication and makes maintenance difficult.

### With AOP

The cross-cutting functionality is implemented separately and applied to selected methods.

```text
             Application
                  |
        +---------+---------+
        |         |         |
        v         v         v
      Order    Payment   Inventory
      Service  Service   Service
        |         |         |
        +---------+---------+
                  |
                  v
               Aspect
                  |
        +---------+---------+
        |         |         |
        v         v         v
      Logging  Security  Monitoring
```

### Important AOP terminology

**1. Aspect**

A module containing cross-cutting logic.

Example: LoggingAspect.

**2. Join Point**

A point during program execution where an aspect can be applied.

In Spring's proxy-based AOP, join points are method executions on Spring-managed beans.

**3. Pointcut**

An expression that selects which join points should be intercepted.

**4. Advice**

The action executed by an aspect.

Types of advice:

- `@Before`
- `@After`
- `@AfterReturning`
- `@AfterThrowing`
- `@Around`

**5. Target Object**

The original object whose method is being intercepted.

**6. Proxy**

An object that intercepts method calls and applies additional behavior before or after delegating to the target.

**7. Weaving**

The process of connecting aspects with target objects. Spring proxy-based AOP performs this at runtime through proxies.

### Spring AOP example

```java
@Aspect
@Component
public class LoggingAspect {

    @Before(
        "execution(* com.example.service.*.*(..))"
    )
    public void beforeMethod() {

        System.out.println("Method execution started");
    }

    @AfterReturning(
        "execution(* com.example.service.*.*(..))"
    )
    public void afterMethod() {

        System.out.println("Method executed successfully");
    }

    @AfterThrowing(
        pointcut = "execution(* com.example.service.*.*(..))",
        throwing = "exception"
    )
    public void afterThrowing(Exception exception) {

        System.out.println(
            "Method failed: " + exception.getMessage()
        );
    }
}
```

Enable AspectJ auto-proxy support when not already enabled by application configuration:

```java
@Configuration
@EnableAspectJAutoProxy
public class AopConfig {
}
```

Spring Boot applications with the appropriate AOP starter commonly configure proxy-based AOP automatically.

### Advice types

| Advice | Execution |
|---|---|
| `@Before` | Before target method execution |
| `@After` | After method execution, whether successful or exceptional |
| `@AfterReturning` | After successful method completion |
| `@AfterThrowing` | When target method throws an exception |
| `@Around` | Wraps method execution and controls whether it proceeds |

### @Around example

```java
@Aspect
@Component
public class PerformanceAspect {

    @Around(
        "execution(* com.example.service.*.*(..))"
    )
    public Object measureExecutionTime(
            ProceedingJoinPoint joinPoint)
            throws Throwable {

        long start = System.currentTimeMillis();

        try {

            return joinPoint.proceed();

        } finally {

            long end = System.currentTimeMillis();

            System.out.println(
                "Execution time: " + (end - start) + " ms"
            );
        }
    }
}
```

`ProceedingJoinPoint.proceed()` executes the original target method.

---

## 14. Proxies and Interceptors

A proxy is an object that acts as an intermediary between a caller and the actual target object.

Spring uses proxies to implement several features, including:

- AOP.
- Declarative transaction management.
- Method security.
- Caching.
- Asynchronous method execution.

### Proxy execution flow

```text
        Client
           |
           v
      Spring Proxy
           |
     +-----+-----+
     |           |
     v           v
   Advice    Interceptor
     |           |
     +-----+-----+
           |
           v
      Target Object
           |
           v
       Method Result
```

### Types of Spring AOP proxies

**1. JDK Dynamic Proxy**

- Uses Java's dynamic proxy mechanism.
- Proxies interfaces implemented by the target.
- The proxy implements the target's interfaces.

Example:

```java
public interface PaymentService {

    void pay();
}
```

```java
@Service
public class PaymentServiceImpl
        implements PaymentService {

    @Override
    public void pay() {
        System.out.println("Payment processed");
    }
}
```

Spring can create a JDK dynamic proxy implementing `PaymentService`.

**2. CGLIB Proxy**

- Uses subclassing to create a proxy.
- Can proxy classes without interfaces.
- Cannot override final methods.
- Cannot subclass final classes.

### JDK Proxy vs CGLIB Proxy

| Feature | JDK Dynamic Proxy | CGLIB Proxy |
|---|---|---|
| Mechanism | Java interface proxy | Class subclassing |
| Requires interface | Yes | No |
| Can proxy classes without interfaces | No | Yes |
| Final class support | Not applicable to target subclassing | Cannot subclass final classes |
| Final method interception | Depends on interface invocation and proxy behavior | Cannot override final methods |
| Common use | Interface-based services | Class-based proxies |

The proxy strategy used by Spring depends on configuration and framework defaults.

### What is an interceptor?

An interceptor is a component that executes additional logic around a method invocation.

Spring uses method interceptors to implement behaviors such as transaction management and AOP advice.

Example concept:

```java
public class LoggingInterceptor
        implements MethodInterceptor {

    @Override
    public Object invoke(
            MethodInvocation invocation)
            throws Throwable {

        System.out.println("Before method");

        try {

            return invocation.proceed();

        } finally {

            System.out.println("After method");
        }
    }
}
```

The `proceed()` method continues the invocation chain and eventually invokes the target method.

### Important limitation: Self-invocation

Spring's default proxy-based AOP intercepts calls that pass through the proxy.

Consider:

```java
@Service
public class OrderService {

    public void createOrder() {

        processPayment();
    }

    @Transactional
    public void processPayment() {

        // Payment processing
    }
}
```

Calling `processPayment()` from `createOrder()` through `this` does not pass through the Spring proxy.

Therefore, the `@Transactional` annotation on `processPayment()` may not be applied as expected.

### Solutions

- Move the transactional method to another Spring-managed service.
- Call the method through another bean's injected proxy.
- Use AspectJ weaving when its capabilities are genuinely required.

**Interview point:** Spring proxy-based AOP intercepts calls made through the proxy. Internal self-invocation normally bypasses the proxy.

---

# 15. Real-World Spring Boot Architecture Example

Consider an enterprise Order Management System.

```text
                  Client
                    |
                    v
              REST Controller
                    |
                    v
               OrderService
                    |
          +---------+---------+
          |                   |
          v                   v
    PaymentService      OrderRepository
          |                   |
          v                   v
    Payment Provider       Database
```

### Responsibility of each component

| Component | Responsibility |
|---|---|
| Spring IoC Container | Manages application objects |
| ApplicationContext | Provides the application container |
| OrderController | Handles HTTP requests |
| OrderService | Implements business logic |
| PaymentService | Handles payment operations |
| OrderRepository | Handles persistence |
| Configuration Class | Creates and configures infrastructure beans |
| AOP Aspect | Handles logging and monitoring |
| Transaction Proxy | Manages transaction boundaries |

### Example package structure

```text
com.example.order
    |
    +-- OrderApplication.java
    |
    +-- controller
    |      +-- OrderController.java
    |
    +-- service
    |      +-- OrderService.java
    |      +-- PaymentService.java
    |
    +-- repository
    |      +-- OrderRepository.java
    |
    +-- entity
    |      +-- Order.java
    |
    +-- config
    |      +-- AppConfig.java
    |
    +-- aspect
           +-- LoggingAspect.java
```

### Example service implementation

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final PaymentService paymentService;

    public OrderService(
            OrderRepository orderRepository,
            PaymentService paymentService) {

        this.orderRepository = orderRepository;
        this.paymentService = paymentService;
    }

    @Transactional
    public Order createOrder(OrderRequest request) {

        Order order = new Order();

        order.setCustomerId(request.getCustomerId());
        order.setAmount(request.getAmount());

        Order savedOrder = orderRepository.save(order);

        paymentService.processPayment(savedOrder);

        return savedOrder;
    }
}
```

In this architecture:

- Spring creates the service and repository beans.
- Constructor injection supplies dependencies.
- Component scanning discovers application components.
- `@Transactional` is implemented through Spring transaction infrastructure, commonly using AOP proxies.
- Repository abstractions handle database operations.
- The IoC container manages bean lifecycle and scope.

Note: A database transaction does not automatically make a remote payment API call part of the same atomic transaction. Distributed payment workflows require appropriate consistency and compensation strategies.

---

# 16. Common Interview Questions and Answers

### Q1. What is IoC in Spring?

IoC is a design principle in which object creation and dependency management are delegated to the Spring container instead of being handled manually by application classes.

### Q2. What is Dependency Injection?

Dependency Injection is a design pattern in which an object's required dependencies are provided externally. Spring uses DI to create loosely coupled and testable applications.

### Q3. What is the difference between IoC and DI?

IoC is the broader principle of transferring control to a framework or container. DI is one technique used to implement IoC by supplying dependencies to objects.

### Q4. What is the difference between BeanFactory and ApplicationContext?

BeanFactory provides basic IoC and bean management functionality. ApplicationContext extends BeanFactory and provides additional capabilities such as event publishing, internationalization, and resource loading.

### Q5. What is a Spring bean?

A Spring bean is an object that is instantiated, configured, and managed by the Spring IoC container.

### Q6. What is the default bean scope in Spring?

The default scope is singleton. One instance is created per bean definition within a Spring IoC container.

### Q7. Is a singleton bean thread-safe?

No. Singleton scope only means that the container shares one bean instance. Thread safety depends on how the bean is implemented. Stateless singleton services are generally easier to make thread-safe.

### Q8. What is the difference between singleton and prototype scope?

Singleton creates one shared instance per container and bean definition. Prototype creates a new instance each time the container is asked for that bean.

### Q9. What happens when a prototype bean is injected into a singleton?

The prototype bean is normally created once when the singleton is initialized and injected into it. It is not automatically recreated on every method call. `ObjectProvider` or another lookup mechanism can request a fresh instance.

### Q10. What is the difference between @Component, @Service, and @Repository?

All three register Spring-managed components. `@Component` is generic, `@Service` represents business logic, and `@Repository` represents persistence logic and supports exception translation.

### Q11. What is the difference between @Bean and @Component?

`@Component` marks a class for component scanning. `@Bean` marks a method that explicitly creates and registers a bean, usually inside a configuration class.

### Q12. What is the difference between @Configuration and @Component?

Both can be Spring-managed classes. A full `@Configuration` class receives special enhancement so calls between its `@Bean` methods respect container-managed bean semantics. A regular `@Component` containing `@Bean` methods generally operates in lite mode.

### Q13. What is the difference between @Primary and @Qualifier?

`@Primary` identifies a preferred bean when multiple candidates exist. `@Qualifier` narrows the candidate selection at a particular injection point.

### Q14. Why is constructor injection recommended?

Constructor injection makes dependencies explicit, supports final fields, ensures required dependencies are available during object creation, and simplifies unit testing.

### Q15. What is a circular dependency?

A circular dependency occurs when two or more beans depend on each other directly or indirectly. Constructor-based circular dependencies prevent Spring from constructing the beans and cause bean creation failures.

### Q16. How can circular dependencies be resolved?

Prefer refactoring the design, extracting common functionality, or using application events. `@Lazy` and setter injection may help in some situations, but they should not replace proper dependency design.

### Q17. What is the Spring bean lifecycle?

It includes bean instantiation, dependency injection, aware callbacks, BeanPostProcessor callbacks, initialization, normal usage, and destruction callbacks.

### Q18. What is BeanPostProcessor?

BeanPostProcessor is a Spring extension point that allows custom processing of bean instances before and after initialization. It is also used by Spring infrastructure to create proxies.

### Q19. What is AOP?

AOP separates cross-cutting concerns such as logging, security, transaction management, and monitoring from business logic.

### Q20. What is a proxy in Spring?

A proxy is an intermediary object that intercepts method calls and applies additional behavior before or after delegating to the target object.

### Q21. What is the difference between JDK dynamic proxy and CGLIB?

JDK dynamic proxies use interfaces. CGLIB creates subclasses of target classes and can proxy classes that do not implement interfaces, subject to subclassing restrictions.

### Q22. Why does @Transactional sometimes not work during self-invocation?

Spring's default transaction management uses proxies. An internal method call through `this` bypasses the proxy, so transaction advice is not applied to that invocation.

### Q23. What is the difference between @Before and @Around advice?

`@Before` executes logic before the target method. `@Around` wraps the complete method invocation and can control whether the target method executes by using `ProceedingJoinPoint.proceed()`.

### Q24. Does Spring AOP intercept private methods?

Standard proxy-based Spring AOP intercepts method calls through proxies and is designed primarily for method execution on Spring-managed beans. Private methods cannot be intercepted through ordinary JDK or CGLIB proxy method overriding.

### Q25. What is the role of ApplicationContext in Spring Boot?

Spring Boot creates and configures an ApplicationContext during application startup. It manages beans, dependencies, application events, configuration, and integration with Spring infrastructure.

---

# 17. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| IoC | Transfers object management responsibility to the container |
| DI | Supplies dependencies externally |
| Bean | Object managed by Spring |
| BeanFactory | Basic IoC container |
| ApplicationContext | Advanced IoC container |
| Bean Lifecycle | Creation, injection, initialization, usage, destruction |
| Singleton | One instance per container and bean definition |
| Prototype | New instance per container request |
| Request Scope | One instance per HTTP request |
| Session Scope | One instance per HTTP session |
| Component Scanning | Automatically discovers components |
| @Component | Generic Spring component |
| @Service | Business logic component |
| @Repository | Persistence component |
| @Configuration | Declares configuration and bean definitions |
| @Bean | Registers a method's returned object as a bean |
| @Primary | Preferred bean candidate |
| @Qualifier | Selects a specific bean |
| Circular Dependency | Beans depend on each other |
| Constructor Injection | Recommended for mandatory dependencies |
| AOP | Separates cross-cutting concerns |
| Aspect | Contains cross-cutting logic |
| Join Point | Interceptable execution point |
| Pointcut | Selects join points |
| Advice | Logic executed at selected join points |
| Proxy | Intermediary that intercepts method calls |
| JDK Proxy | Interface-based proxy |
| CGLIB | Subclass-based proxy |
| Interceptor | Executes logic around a method invocation |

## Key Interview Takeaways

- IoC is a principle; DI is a way to implement it.
- Spring's IoC container manages beans and their dependencies.
- ApplicationContext extends BeanFactory.
- Singleton is the default bean scope, but singleton does not mean thread-safe.
- Prefer constructor injection for mandatory dependencies.
- Use `@Service` for business logic and `@Repository` for data access.
- Use `@Bean` for explicit object creation, especially third-party classes.
- Use `@Primary` for a default candidate and `@Qualifier` for explicit selection.
- Avoid circular dependencies through better service design.
- Understand the lifecycle callbacks and BeanPostProcessor.
- Spring AOP commonly works through runtime proxies.
- Self-invocation normally bypasses proxy-based AOP.
- `@Transactional`, caching, and method security commonly rely on Spring proxy infrastructure.

# 4.2 Spring Boot Internals

Spring Boot is built on top of the Spring Framework and simplifies the development of production-ready Java applications.

It reduces manual configuration by providing:

- Auto-configuration.
- Starter dependencies.
- Embedded web servers.
- Externalized configuration.
- Production monitoring through Actuator.
- Opinionated defaults.
- Integration with databases, messaging systems, security, and other technologies.

Spring Boot allows developers to focus on business logic instead of spending significant time configuring infrastructure.

---

## 1. Spring Boot Architecture

Spring Boot architecture consists of multiple layers that work together to simplify application development.

### Major architectural components

**1. Spring Boot Application**

The entry point of a Spring Boot application, generally containing the `main()` method and `@SpringBootApplication`.

**2. Spring Boot Starters**

Predefined dependency collections that simplify dependency management.

**3. Auto-Configuration**

Automatically configures application components based on the classpath, existing beans, and configuration properties.

**4. Spring Framework**

Provides core functionality such as:

- IoC container.
- Dependency Injection.
- AOP.
- Transaction management.
- Spring MVC.
- Spring Data integration.

**5. Embedded Server**

Provides an embedded web server such as Tomcat, Jetty, or Undertow.

**6. Spring Boot Actuator**

Provides production monitoring, health checks, metrics, and application information.

### Architecture diagram

```text
                 Client / Browser
                        |
                        v
                  HTTP Request
                        |
                        v
               Embedded Web Server
                 (Tomcat / Jetty)
                        |
                        v
                 Spring MVC Layer
                 (DispatcherServlet)
                        |
                        v
                Controller Layer
                        |
                        v
                 Service Layer
                        |
              +---------+---------+
              |                   |
              v                   v
         Repository          External APIs
              |
              v
          Database
              |
              v
       Spring Boot Runtime
              |
     +--------+---------+
     |        |         |
     v        v         v
  IoC/DI   Auto-Config  Actuator
     |
     v
 ApplicationContext
```

### Spring Boot startup responsibilities

When a Spring Boot application starts:

1. JVM executes the `main()` method.
2. `SpringApplication.run()` is invoked.
3. Spring Boot prepares the application environment.
4. Configuration properties are loaded.
5. The appropriate ApplicationContext is created.
6. Bean definitions are registered.
7. Auto-configuration classes are evaluated.
8. Beans are created and dependencies are injected.
9. Embedded web server starts when applicable.
10. Application startup events are published.
11. The application becomes ready to accept requests.

---

## 2. Auto-Configuration

Auto-configuration is one of the most important features of Spring Boot.

It automatically configures Spring application components based on:

- Dependencies available on the classpath.
- Existing beans in the ApplicationContext.
- Configuration properties.
- Application type.
- Conditional annotations.

Without auto-configuration, developers would need to manually configure many infrastructure components.

### Example without auto-configuration

For a Spring MVC application, manual configuration could require:

- DispatcherServlet configuration.
- Request mapping infrastructure.
- JSON message converters.
- Validation infrastructure.
- Embedded server configuration.
- Error handling infrastructure.

Spring Boot automatically configures much of this when the relevant dependencies are available.

### Example with auto-configuration

Add the dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Spring Boot detects the relevant web dependencies and configures the web application infrastructure.

### How auto-configuration works

```text
       SpringApplication.run()
                  |
                  v
       Application Environment
                  |
                  v
       Load Auto-Configuration
             Candidates
                  |
                  v
       Evaluate Conditions
                  |
          +-------+-------+
          |               |
          v               v
      Condition        Condition
       Matches          Fails
          |               |
          v               v
    Register Beans    Skip Config
          |
          v
      ApplicationContext
```

### Important internal classes

**1. AutoConfigurationImportSelector**

An important class involved in selecting auto-configuration candidates.

It works with Spring's configuration processing infrastructure to determine which auto-configuration classes should be considered.

**2. AutoConfigurationPackages**

Helps determine base packages used by certain auto-configuration and repository scanning mechanisms.

**3. AutoConfigurationMetadata**

Provides metadata used to optimize auto-configuration condition evaluation.

**4. AutoConfiguration.imports**

In modern Spring Boot, auto-configuration candidates are registered through:

```text
META-INF/spring/
org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

### Example

Suppose an application includes:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

Spring Boot can configure:

- JPA infrastructure.
- Hibernate integration.
- EntityManagerFactory.
- Transaction manager.
- Repository infrastructure.

Actual database connectivity still requires valid database configuration and a suitable JDBC driver.

### Important point

Auto-configuration is not magic. It is based on configuration classes, bean definitions, conditional annotations, and application properties.

---

## 3. Starter Dependencies

Spring Boot starters are predefined dependency descriptors that group commonly used libraries for a particular functionality.

Instead of manually adding multiple dependencies, developers can add one starter.

### Example: Spring Web

Without a starter, developers may need to manage dependencies for:

- Spring MVC.
- Embedded Tomcat.
- JSON serialization.
- Validation integration.
- Related web infrastructure.

Using the starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

The starter brings in the dependencies needed for a typical Spring MVC application.

### Common Spring Boot starters

| Starter | Purpose |
|---|---|
| `spring-boot-starter-web` | Spring MVC and REST APIs |
| `spring-boot-starter-webflux` | Reactive web applications |
| `spring-boot-starter-data-jpa` | JPA and Hibernate integration |
| `spring-boot-starter-jdbc` | JDBC database access |
| `spring-boot-starter-security` | Authentication and authorization |
| `spring-boot-starter-validation` | Bean validation |
| `spring-boot-starter-test` | Testing infrastructure |
| `spring-boot-starter-actuator` | Monitoring and management |
| `spring-boot-starter-cache` | Caching abstraction |
| `spring-boot-starter-aop` | Aspect-oriented programming |
| `spring-boot-starter-amqp` | RabbitMQ integration |
| `spring-boot-starter-data-redis` | Redis integration |

### Dependency management

Spring Boot provides dependency management through its BOM (Bill of Materials).

The BOM manages compatible versions of commonly used libraries.

Example:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.0</version>
    <relativePath/>
</parent>
```

The version above is illustrative. Use a currently supported version compatible with the project's Java version.

With Spring Boot dependency management, developers generally do not need to specify individual versions for managed dependencies.

### Starter vs regular dependency

| Starter | Regular Dependency |
|---|---|
| Groups related dependencies | Usually represents one library |
| Simplifies dependency configuration | Requires more manual dependency selection |
| Integrates with Spring Boot conventions | May require manual configuration |
| Uses dependency management | Version may need explicit management |

---

## 4. Conditional Annotations

Spring Boot uses conditional annotations to decide whether a configuration class or bean should be registered.

These annotations are fundamental to auto-configuration.

### 1. @ConditionalOnClass

Creates configuration when a specified class is available on the classpath.

```java
@Configuration
@ConditionalOnClass(name = "com.fasterxml.jackson.databind.ObjectMapper")
public class JsonConfiguration {

    @Bean
    public JsonProcessor jsonProcessor() {
        return new JsonProcessor();
    }
}
```

Useful when an optional library is available.

### 2. @ConditionalOnMissingBean

Creates a bean only when a matching bean is not already present.

```java
@Configuration
public class PaymentConfiguration {

    @Bean
    @ConditionalOnMissingBean(PaymentService.class)
    public PaymentService paymentService() {

        return new DefaultPaymentService();
    }
}
```

This allows developers to override the default implementation by providing their own bean.

### 3. @ConditionalOnBean

Creates a bean only when another specified bean exists.

```java
@Bean
@ConditionalOnBean(DataSource.class)
public DatabaseHealthService databaseHealthService() {

    return new DatabaseHealthService();
}
```

### 4. @ConditionalOnProperty

Creates a bean based on a configuration property.

```java
@Configuration
public class NotificationConfiguration {

    @Bean
    @ConditionalOnProperty(
        name = "notification.enabled",
        havingValue = "true"
    )
    public NotificationService notificationService() {

        return new EmailNotificationService();
    }
}
```

Configuration:

```yaml
notification:
  enabled: true
```

### 5. @ConditionalOnWebApplication

Applies configuration only when the application is a web application.

```java
@Configuration
@ConditionalOnWebApplication
public class WebConfiguration {
}
```

### 6. @ConditionalOnNotWebApplication

Applies configuration when the application is not a web application.

### 7. @ConditionalOnResource

Applies configuration when a specified resource exists.

```java
@Configuration
@ConditionalOnResource(
    resources = "classpath:custom-config.properties"
)
public class CustomConfiguration {
}
```

### 8. @ConditionalOnExpression

Applies configuration when a SpEL expression evaluates to true.

```java
@Bean
@ConditionalOnExpression(
    "'${feature.mode:disabled}' == 'enabled'"
)
public FeatureService featureService() {

    return new FeatureService();
}
```

### Conditional annotation summary

| Annotation | Condition |
|---|---|
| `@ConditionalOnClass` | Class exists on classpath |
| `@ConditionalOnMissingClass` | Class does not exist |
| `@ConditionalOnBean` | Required bean exists |
| `@ConditionalOnMissingBean` | Required bean does not exist |
| `@ConditionalOnProperty` | Property matches expected value |
| `@ConditionalOnResource` | Resource exists |
| `@ConditionalOnWebApplication` | Application is a web application |
| `@ConditionalOnNotWebApplication` | Application is not a web application |
| `@ConditionalOnExpression` | SpEL expression evaluates to true |

### Why are conditional annotations important?

- Support automatic configuration.
- Allow developers to override default beans.
- Enable optional integrations.
- Prevent unnecessary bean creation.
- Make libraries reusable across applications.

---

## 5. @SpringBootApplication

`@SpringBootApplication` is the main annotation used to bootstrap a Spring Boot application.

It combines three important annotations:

1. `@SpringBootConfiguration`
2. `@EnableAutoConfiguration`
3. `@ComponentScan`

### Example

```java
@SpringBootApplication
public class OrderApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            OrderApplication.class,
            args
        );
    }
}
```

### 1. @SpringBootConfiguration

Indicates that the class provides Spring Boot application configuration.

It is a specialized form of `@Configuration`.

### 2. @EnableAutoConfiguration

Enables Spring Boot's auto-configuration mechanism.

Spring Boot evaluates available classes, beans, and configuration properties to configure appropriate application infrastructure.

### 3. @ComponentScan

Scans the package containing the application class and its subpackages for Spring components.

### Custom component scanning

```java
@SpringBootApplication(
    scanBasePackages = {
        "com.example.order",
        "com.example.payment"
    }
)
public class OrderApplication {
}
```

### Disabling specific auto-configurations

```java
@SpringBootApplication(
    exclude = {
        DataSourceAutoConfiguration.class
    }
)
public class OrderApplication {
}
```

This is useful when the application does not need the corresponding auto-configuration.

**Interview point:** `@SpringBootApplication` is a convenience annotation that combines application configuration, auto-configuration, and component scanning.

---

## 6. Application Startup Lifecycle

Understanding Spring Boot startup is important for debugging application initialization issues and understanding framework internals.

### Startup sequence

```text
        JVM Starts
             |
             v
       main() Method
             |
             v
    SpringApplication.run()
             |
             v
    Prepare SpringApplication
             |
             v
    Create Environment
             |
             v
    Load Application Properties
             |
             v
    Publish Environment Events
             |
             v
    Create ApplicationContext
             |
             v
    Register Bean Definitions
             |
             v
    Process Configuration Classes
             |
             v
    Evaluate Auto-Configuration
             |
             v
    Instantiate Singleton Beans
             |
             v
    Inject Dependencies
             |
             v
    Initialize Bean Lifecycle
             |
             v
    Start Embedded Web Server
             |
             v
    ApplicationReadyEvent
             |
             v
    Application Ready
```

The exact internal event and initialization ordering depends on the application type and Spring Boot version. For a servlet application, the embedded server is started as part of ApplicationContext refresh.

### Important startup events

Spring Boot publishes lifecycle events that allow application components to react to startup stages.

| Event | Purpose |
|---|---|
| `ApplicationStartingEvent` | Application startup has begun |
| `ApplicationEnvironmentPreparedEvent` | Environment is prepared |
| `ApplicationContextInitializedEvent` | ApplicationContext has been initialized |
| `ApplicationPreparedEvent` | Context prepared but not yet refreshed |
| `ContextRefreshedEvent` | ApplicationContext refresh completed |
| `ApplicationStartedEvent` | Application started after context refresh |
| `ApplicationReadyEvent` | Application is ready to serve requests |
| `ApplicationFailedEvent` | Startup failed |

### Listening to startup events

```java
@Component
public class StartupListener {

    @EventListener
    public void onApplicationReady(
            ApplicationReadyEvent event) {

        System.out.println(
            "Application is ready to serve requests"
        );
    }
}
```

### CommandLineRunner

Executes application logic after the ApplicationContext has been initialized and refreshed.

```java
@Component
public class StartupRunner implements CommandLineRunner {

    @Override
    public void run(String... args) {

        System.out.println(
            "Executing startup initialization"
        );
    }
}
```

### ApplicationRunner

Similar to `CommandLineRunner`, but provides parsed application arguments through `ApplicationArguments`.

```java
@Component
public class ApplicationStartupRunner
        implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) {

        System.out.println(
            "Application startup completed"
        );
    }
}
```

### CommandLineRunner vs ApplicationRunner

| Feature | CommandLineRunner | ApplicationRunner |
|---|---|---|
| Argument type | String array | ApplicationArguments |
| Execution | After context refresh | After context refresh |
| Named argument support | Manual parsing | Built-in parsing |
| Common usage | Simple startup tasks | Structured argument processing |

---

## 7. Configuration Properties

Spring Boot supports external configuration using application properties or YAML files.

Configuration properties allow application settings to be maintained separately from business logic.

### application.properties

```properties
server.port=8081

spring.application.name=order-service

database.connection-timeout=3000

payment.gateway-url=https://payment.example.com
```

### application.yml

```yaml
server:
  port: 8081

spring:
  application:
    name: order-service

database:
  connection-timeout: 3000

payment:
  gateway-url: https://payment.example.com
```

Both formats represent application configuration.

### Using @Value

`@Value` injects individual property values.

```java
@Component
public class PaymentConfiguration {

    @Value("${payment.gateway-url}")
    private String gatewayUrl;

    public String getGatewayUrl() {
        return gatewayUrl;
    }
}
```

Default values can be specified:

```java
@Value("${payment.timeout:5000}")
private int timeout;
```

If `payment.timeout` is missing, Spring uses `5000`.

### Using @ConfigurationProperties

`@ConfigurationProperties` binds a group of related properties to a Java object.

Configuration:

```yaml
payment:
  gateway-url: https://payment.example.com
  timeout: 5000
  retry-count: 3
```

Java class:

```java
@ConfigurationProperties(prefix = "payment")
public class PaymentProperties {

    private String gatewayUrl;

    private int timeout;

    private int retryCount;

    public String getGatewayUrl() {
        return gatewayUrl;
    }

    public void setGatewayUrl(String gatewayUrl) {
        this.gatewayUrl = gatewayUrl;
    }

    public int getTimeout() {
        return timeout;
    }

    public void setTimeout(int timeout) {
        this.timeout = timeout;
    }

    public int getRetryCount() {
        return retryCount;
    }

    public void setRetryCount(int retryCount) {
        this.retryCount = retryCount;
    }
}
```

Register the properties class:

```java
@Configuration
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentConfiguration {
}
```

Alternatively, use `@ConfigurationPropertiesScan` on an application configuration class.

### Using the properties class

```java
@Service
public class PaymentService {

    private final PaymentProperties properties;

    public PaymentService(PaymentProperties properties) {
        this.properties = properties;
    }

    public void processPayment() {

        System.out.println(
            properties.getGatewayUrl()
        );
    }
}
```

### Benefits of @ConfigurationProperties

- Groups related configuration.
- Supports relaxed binding.
- Supports validation.
- Improves maintainability.
- Avoids scattered `@Value` annotations.
- Supports structured configuration.

### Validation example

```java
@ConfigurationProperties(prefix = "payment")
@Validated
public class PaymentProperties {

    @NotBlank
    private String gatewayUrl;

    @Min(100)
    @Max(30000)
    private int timeout;

    // Getters and setters
}
```

Include a compatible validation dependency, such as `spring-boot-starter-validation`, when using Jakarta Bean Validation.

### @Value vs @ConfigurationProperties

| Feature | @Value | @ConfigurationProperties |
|---|---|---|
| Binding | Individual properties | Groups of properties |
| Complex objects | Less convenient | Well suited |
| Type-safe configuration | Basic conversion | Structured binding |
| Validation | Requires additional mechanisms | Integrates with validation |
| Recommended use | Small isolated values | Application configuration groups |

---

## 8. Profiles

Spring Profiles allow different configurations to be activated for different environments.

Typical environments include:

- Development.
- Testing.
- Staging.
- Production.

Instead of maintaining separate application code, developers can use environment-specific configuration.

### Profile-specific configuration files

```text
src/main/resources/
    |
    +-- application.yml
    |
    +-- application-dev.yml
    |
    +-- application-test.yml
    |
    +-- application-prod.yml
```

### application.yml

```yaml
spring:
  application:
    name: order-service

  profiles:
    active: dev
```

### application-dev.yml

```yaml
server:
  port: 8081

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/order_dev
```

### application-prod.yml

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://prod-db:3306/order_prod
```

In production, secrets and environment-specific values should normally come from environment variables or a secrets management system rather than being committed to source control.

### Activating a profile

Using properties:

```properties
spring.profiles.active=dev
```

Using command-line arguments:

```bash
java -jar order-service.jar --spring.profiles.active=prod
```

Using environment variables:

```bash
SPRING_PROFILES_ACTIVE=prod
```

### @Profile annotation

A bean can be registered only for a particular profile.

```java
@Configuration
@Profile("dev")
public class DevelopmentConfiguration {

    @Bean
    public PaymentClient paymentClient() {

        return new MockPaymentClient();
    }
}
```

Production implementation:

```java
@Configuration
@Profile("prod")
public class ProductionConfiguration {

    @Bean
    public PaymentClient paymentClient() {

        return new RealPaymentClient();
    }
}
```

### Multiple profiles

```properties
spring.profiles.active=dev,monitoring
```

### Profile groups

Profile groups allow multiple profiles to be activated through one logical profile.

```yaml
spring:
  profiles:
    group:
      production:
        - prod-database
        - prod-monitoring
        - prod-security
```

Activating `production` activates the associated profiles.

### Profiles vs externalized configuration

Profiles select environment-specific configuration and beans.

Externalized configuration allows values to be supplied from external sources such as environment variables, command-line arguments, configuration files, and secret stores.

---

## 9. Externalized Configuration

Externalized configuration means keeping environment-specific settings outside application code and deploying the same application artifact across different environments.

### Why is it important?

Consider a Spring Boot application deployed to:

- Local development.
- QA.
- UAT.
- Production.

Each environment may have different:

- Database URLs.
- Credentials.
- API endpoints.
- Kafka brokers.
- Redis hosts.
- Logging levels.
- Feature flags.

Hardcoding these values creates deployment and security problems.

### Configuration sources

Spring Boot supports multiple property sources, including:

1. Default application properties.
2. Profile-specific configuration files.
3. Environment variables.
4. Java system properties.
5. Command-line arguments.
6. External configuration files.
7. Configuration imported from supported external sources.

The exact precedence depends on the property source and configuration-loading mechanism. In common Spring Boot deployments, command-line arguments and environment variables can override packaged configuration values.

### Environment variable example

```bash
export SERVER_PORT=9090
export SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/orders
export SPRING_PROFILES_ACTIVE=prod
```

### Docker example

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/order-service.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Run with external configuration:

```bash
docker run \
  -e SERVER_PORT=9090 \
  -e SPRING_PROFILES_ACTIVE=prod \
  order-service:latest
```

### External configuration file

```bash
java -jar order-service.jar \
  --spring.config.additional-location=file:/etc/order-service/
```

This allows configuration files outside the packaged application to be loaded.

### Secrets management

Never hardcode sensitive values such as:

- Database passwords.
- API keys.
- JWT signing secrets.
- Cloud credentials.
- Payment provider credentials.

Use appropriate solutions such as:

- Environment variables supplied securely.
- Kubernetes Secrets.
- AWS Secrets Manager.
- HashiCorp Vault.
- Cloud provider secret-management services.

### Best practices

- Keep configuration separate from application code.
- Use environment-specific profiles.
- Never commit production secrets to Git.
- Validate mandatory configuration at startup.
- Use centralized configuration management when required.
- Maintain consistent configuration naming conventions.

---

## 10. Spring Boot Actuator

Spring Boot Actuator provides production-ready features for monitoring and managing Spring Boot applications.

It exposes operational information through management endpoints.

### Add dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Important Actuator endpoints

| Endpoint | Purpose |
|---|---|
| `/actuator/health` | Application health |
| `/actuator/info` | Application information |
| `/actuator/metrics` | Application metrics |
| `/actuator/prometheus` | Prometheus metrics, with the required registry |
| `/actuator/env` | Environment properties |
| `/actuator/beans` | Registered Spring beans |
| `/actuator/mappings` | Request mappings |
| `/actuator/loggers` | Logger configuration |
| `/actuator/threaddump` | Thread dump |
| `/actuator/heapdump` | Heap dump |
| `/actuator/conditions` | Auto-configuration condition evaluation |

Availability depends on the relevant dependencies, endpoint exposure configuration, and security settings.

### Enable endpoint exposure

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
```

By default, only a limited set of endpoints is exposed over HTTP.

### Health endpoint

Request:

```http
GET /actuator/health
```

Example response:

```json
{
  "status": "UP"
}
```

Health indicators can provide information about:

- Database connectivity.
- Disk space.
- Redis connectivity.
- External services.
- Custom application components.

### Readiness and liveness

Spring Boot supports health groups useful for container orchestration.

**Liveness**

Indicates whether the application process is alive and should continue running.

**Readiness**

Indicates whether the application is ready to receive traffic.

Example configuration:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
```

Kubernetes can use these probes to decide whether to restart a container or route traffic to it.

### Metrics

Actuator integrates with Micrometer to collect application metrics.

Examples:

- HTTP request count.
- Request duration.
- JVM memory usage.
- Garbage collection statistics.
- Thread count.
- Database connection pool metrics.
- Cache statistics.

### Prometheus integration

Add the Micrometer Prometheus registry dependency:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Prometheus can scrape:

```text
/actuator/prometheus
```

Metrics can then be visualized through Grafana.

### Security considerations

Actuator endpoints may expose sensitive information.

Best practices:

- Expose only required endpoints.
- Secure management endpoints.
- Avoid publicly exposing environment and configuration details.
- Restrict heap dump and thread dump access.
- Consider a separate management port or network interface.
- Apply authentication and authorization.

---

## 11. Custom Auto-Configuration

Spring Boot allows developers to create their own auto-configuration modules.

This is useful when building reusable internal libraries or shared platform components.

Example: A company wants every microservice to have a standard audit service.

Instead of manually configuring the audit service in every application, developers can create a reusable auto-configuration library.

### Step 1: Create a configuration class

```java
@AutoConfiguration
@ConditionalOnClass(AuditService.class)
public class AuditAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public AuditService auditService() {

        return new DefaultAuditService();
    }
}
```

### Step 2: Register the auto-configuration

Create this file:

```text
src/main/resources/META-INF/spring/
org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Add the fully qualified class name:

```text
com.example.audit.AuditAutoConfiguration
```

### Step 3: Package the library

Build the library JAR and publish it to an internal Maven repository.

### Step 4: Add the dependency to another application

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>audit-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

The application can now receive the default audit bean automatically.

### Step 5: Allow customization

The application can provide its own bean:

```java
@Configuration
public class CustomAuditConfiguration {

    @Bean
    public AuditService auditService() {

        return new CustomAuditService();
    }
}
```

Because the auto-configuration uses `@ConditionalOnMissingBean`, the application's bean can replace the default implementation.

### Custom auto-configuration best practices

- Use `@AutoConfiguration`.
- Register candidates using `AutoConfiguration.imports`.
- Use conditional annotations.
- Provide sensible defaults.
- Allow application-level overrides.
- Avoid component-scanning the entire application from an auto-configuration library.
- Use `@ConfigurationProperties` for configurable behavior.
- Add tests using `ApplicationContextRunner`.

### Auto-configuration vs component scanning

| Auto-Configuration | Component Scanning |
|---|---|
| Configures beans based on conditions | Discovers annotated classes |
| Commonly used by reusable libraries | Commonly used by application code |
| Can depend on classpath and properties | Depends mainly on scanned packages and filters |
| Supports conditional bean creation | Registers eligible components |
| Uses auto-configuration imports | Uses package scanning |

---

## 12. Embedded Tomcat

Spring Boot supports embedded web servers, allowing applications to run without separately deploying a WAR file to an external application server.

For a typical Spring MVC application, Spring Boot uses embedded Tomcat by default when the relevant web starter is present.

### Traditional deployment

```text
        External Tomcat Server
                 |
                 v
           WAR Application
                 |
                 v
          Spring Application
```

The developer must install and configure the application server separately.

### Spring Boot embedded deployment

```text
             Executable JAR
                  |
        +---------+---------+
        |                   |
        v                   v
   Spring Boot          Embedded Tomcat
        |                   |
        +---------+---------+
                  |
                  v
             Application
```

The embedded server runs inside the application process.

### Basic application example

```java
@SpringBootApplication
public class OrderApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            OrderApplication.class,
            args
        );
    }
}
```

Run:

```bash
mvn clean package

java -jar target/order-service.jar
```

The embedded server starts automatically for a servlet web application.

### Configure Tomcat port

```yaml
server:
  port: 8081
```

### Configure Tomcat thread settings

```yaml
server:
  tomcat:
    threads:
      max: 200
      min-spare: 10
    max-connections: 8192
    accept-count: 100
```

These are example values. Production tuning should consider CPU, memory, request duration, connection pool sizes, and workload characteristics.

### Switching embedded servers

Spring Boot supports alternative embedded servers, depending on the application type and dependency configuration.

Common choices:

- Tomcat.
- Jetty.
- Undertow, where supported by the selected Spring Boot version and integration.

For example, replacing Tomcat with Jetty requires excluding the Tomcat starter dependency and adding the corresponding Jetty starter.

### Benefits of embedded Tomcat

- Simplified deployment.
- Executable JAR packaging.
- Easier containerization.
- Consistent runtime configuration.
- Suitable for microservices.
- No separate application server installation required.

---

## 13. Spring Boot 3 and Jakarta Migration

Spring Boot 3 introduced major platform changes and requires attention when upgrading applications from Spring Boot 2.

One of the most important changes is migration from Java EE `javax.*` APIs to Jakarta EE `jakarta.*` APIs.

### Major changes in Spring Boot 3

1. Requires Java 17 or later.
2. Migrates to Spring Framework 6.
3. Uses Jakarta EE 9+ APIs.
4. Changes many `javax.*` imports to `jakarta.*`.
5. Introduces support for newer Java language and runtime capabilities.
6. Improves native image support.
7. Updates dependency baselines.
8. Uses the Jakarta Servlet namespace.
9. Updates Hibernate integration, including the Hibernate 6 generation in Spring Boot 3.
10. Updates observability integration and Micrometer capabilities.

### javax vs jakarta

Before migration:

```java
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.validation.Valid;
import javax.servlet.http.HttpServletRequest;
```

After migration:

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.validation.Valid;
import jakarta.servlet.http.HttpServletRequest;
```

### Common package migrations

| Old Package | New Package |
|---|---|
| `javax.persistence` | `jakarta.persistence` |
| `javax.validation` | `jakarta.validation` |
| `javax.servlet` | `jakarta.servlet` |
| `javax.annotation` | `jakarta.annotation` |
| `javax.transaction` | `jakarta.transaction` |
| `javax.websocket` | `jakarta.websocket` |
| `javax.inject` | `jakarta.inject` |

**Important:** Not every `javax.*` package migrated to Jakarta. Java SE APIs such as `javax.sql`, `javax.crypto`, and `javax.net` remain under their existing namespaces.

### Spring Boot 2 vs Spring Boot 3

| Feature | Spring Boot 2 | Spring Boot 3 |
|---|---|---|
| Minimum Java version | Depends on minor release; older releases support Java 8 | Java 17 |
| Spring Framework | Spring Framework 5.x | Spring Framework 6.x |
| Enterprise APIs | Primarily Java EE `javax.*` APIs | Jakarta EE `jakarta.*` APIs |
| Hibernate | Hibernate 5 generation in many releases | Hibernate 6 generation |
| Servlet namespace | `javax.servlet` | `jakarta.servlet` |
| Validation namespace | `javax.validation` | `jakarta.validation` |
| Persistence namespace | `javax.persistence` | `jakarta.persistence` |
| Observability | Earlier Micrometer integration | Updated Micrometer and observation capabilities |
| Native image support | More limited integration | Improved GraalVM native image support |

### Migration example: Entity

Spring Boot 2 style:

```java
import javax.persistence.Entity;
import javax.persistence.Id;

@Entity
public class Order {

    @Id
    private Long id;
}
```

Spring Boot 3 style:

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Id;

@Entity
public class Order {

    @Id
    private Long id;
}
```

### Important migration considerations

**1. Update Java version**

Ensure the application builds and runs using Java 17 or later.

**2. Update Spring Boot dependencies**

Use a supported Spring Boot 3 release and compatible dependency versions.

**3. Replace Jakarta-related imports**

Update relevant persistence, validation, servlet, and annotation imports.

**4. Upgrade Hibernate**

Review Hibernate 6 changes, especially:

- Query behavior.
- SQL generation.
- Type mappings.
- Custom dialects.
- Custom user types.
- Identifier generation.

**5. Upgrade third-party libraries**

Ensure libraries support Spring Framework 6 and Jakarta namespaces.

**6. Review Spring Security**

Spring Security 6 introduces configuration changes, including the move away from the older `WebSecurityConfigurerAdapter` approach.

**7. Test integrations**

Verify:

- Database connectivity.
- JPA queries.
- REST APIs.
- Validation.
- Security filters.
- Servlet filters.
- Messaging integrations.
- Third-party APIs.

### Spring Security 6 configuration example

Older style:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig
        extends WebSecurityConfigurerAdapter {
}
```

Modern style:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }
}
```

### Jakarta migration interview point

Spring Boot 3 migrated from the older Java EE-based `javax.*` enterprise APIs to Jakarta EE `jakarta.*` APIs because the enterprise Java specifications moved to the Eclipse Foundation and adopted the Jakarta namespace.

---

# 14. Important Spring Boot Internal Classes

Understanding a few internal classes helps explain what happens during application startup and auto-configuration.

| Class | Responsibility |
|---|---|
| `SpringApplication` | Bootstraps the Spring Boot application |
| `SpringApplicationRunListeners` | Coordinates startup lifecycle listeners |
| `ConfigurableEnvironment` | Manages application properties and profiles |
| `ApplicationContext` | Manages application beans |
| `ConfigurationClassPostProcessor` | Processes configuration classes and bean definitions |
| `AutoConfigurationImportSelector` | Selects auto-configuration candidates |
| `AutoConfigurationPackages` | Maintains base packages for auto-configuration |
| `ConditionEvaluator` | Evaluates configuration conditions |
| `BeanFactory` | Provides bean creation and retrieval infrastructure |
| `BeanDefinitionRegistry` | Registers bean definitions |
| `DispatcherServlet` | Front controller for Spring MVC |
| `TomcatWebServer` | Integrates embedded Tomcat with Spring Boot |

These classes are useful starting points when debugging startup, bean registration, and auto-configuration behavior.

---

# 15. Debugging Auto-Configuration

Sometimes a Spring Boot application does not create an expected bean or configures an unexpected implementation.

Spring Boot provides tools to investigate auto-configuration decisions.

### 1. Debug startup

Run the application with:

```bash
java -jar order-service.jar --debug
```

This displays the auto-configuration condition evaluation report.

### 2. Actuator conditions endpoint

When Actuator is installed and the endpoint is exposed:

```text
/actuator/conditions
```

It provides information about which auto-configuration conditions matched or did not match.

### 3. Common problems

| Problem | Possible Cause |
|---|---|
| Bean not created | Conditional annotation did not match |
| Multiple bean candidates | Missing qualifier or primary selection |
| Database configuration missing | Required dependency or properties missing |
| Auto-configuration skipped | Required class not on classpath |
| Custom bean not used | Existing bean or configuration condition |
| Application startup failure | Invalid configuration or bean initialization error |

---

# 16. Practical Enterprise Example

Consider a large-scale Spring Boot microservices application such as an enterprise governance and compliance platform.

The application contains:

- User Service.
- Authentication Service.
- Compliance Service.
- Audit Service.
- Notification Service.
- Reporting Service.

### Example architecture

```text
                   API Gateway
                        |
                        v
                 Spring Boot Services
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
  User Service   Compliance Service  Audit Service
       |                |                |
       v                v                v
    Database         Database          Database
       |
       +----------------+----------------+
                        |
                        v
                     Kafka
                        |
                        v
                Notification Service
```

### Where Spring Boot fundamentals are used

| Feature | Enterprise Usage |
|---|---|
| IoC and DI | Inject repositories, clients, and services |
| Auto-configuration | Configure web, database, and messaging infrastructure |
| Starters | Simplify dependency management |
| Conditional annotations | Enable optional modules |
| Component scanning | Discover controllers, services, and repositories |
| Configuration properties | Configure Kafka, Redis, and external APIs |
| Profiles | Separate development, QA, and production configurations |
| Externalized configuration | Supply database and service endpoints |
| Actuator | Monitor health, metrics, and application status |
| Embedded Tomcat | Run each service as an executable application |
| Custom auto-configuration | Provide reusable enterprise logging and auditing |
| AOP | Apply common logging, security, and monitoring logic |

---

# 17. Common Interview Questions and Answers

### Q1. What is Spring Boot?

Spring Boot is built on Spring Framework and simplifies application development through auto-configuration, starter dependencies, embedded servers, and production-ready monitoring features.

### Q2. What is auto-configuration?

Auto-configuration automatically configures application infrastructure based on classpath dependencies, existing beans, application properties, and conditional annotations.

### Q3. How does Spring Boot auto-configuration work internally?

Spring Boot discovers auto-configuration candidates, processes their configuration classes, evaluates conditions, and registers matching bean definitions in the ApplicationContext.

### Q4. What is the role of AutoConfigurationImportSelector?

It participates in selecting auto-configuration classes that should be considered during configuration processing.

### Q5. What is the difference between starter dependencies and auto-configuration?

Starters provide convenient dependency groupings. Auto-configuration uses available dependencies and application conditions to configure the application infrastructure.

### Q6. What is @SpringBootApplication?

It combines `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`.

### Q7. What happens when SpringApplication.run() is executed?

Spring Boot prepares the environment, creates the ApplicationContext, loads and processes bean definitions, evaluates auto-configuration, initializes beans, refreshes the context, and starts the embedded server for web applications.

### Q8. What is the difference between @Value and @ConfigurationProperties?

`@Value` injects individual property values. `@ConfigurationProperties` binds related properties into structured Java objects and supports validation.

### Q9. What is the difference between profiles and externalized configuration?

Profiles select environment-specific configuration and beans. Externalized configuration allows settings to be supplied from outside the application artifact.

### Q10. What is Spring Boot Actuator?

Actuator provides operational endpoints for monitoring application health, metrics, environment information, mappings, and other management data.

### Q11. What is the difference between liveness and readiness?

Liveness indicates whether an application should continue running. Readiness indicates whether it is ready to receive traffic.

### Q12. What is custom auto-configuration?

Custom auto-configuration allows developers to package reusable configuration classes that automatically register beans when specific conditions are satisfied.

### Q13. How do you register custom auto-configuration in Spring Boot 3?

Create an auto-configuration class, annotate it with `@AutoConfiguration`, and register its fully qualified class name in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`.

### Q14. What is the purpose of @ConditionalOnMissingBean?

It creates a bean only when a matching bean is not already registered. This allows application developers to override default auto-configured implementations.

### Q15. What is embedded Tomcat?

Embedded Tomcat is a web server packaged with the Spring Boot application. It allows the application to run as an executable JAR without deploying it to a separately installed Tomcat server.

### Q16. Can we replace embedded Tomcat?

Yes. Depending on the Spring Boot version and application type, embedded Tomcat can be replaced with Jetty or another supported server by adjusting dependencies.

### Q17. What is the difference between Spring Boot 2 and Spring Boot 3?

Spring Boot 3 requires Java 17 or later, uses Spring Framework 6, migrates to Jakarta EE namespaces, and updates important integrations such as Hibernate and Spring Security.

### Q18. Why did javax change to jakarta?

Enterprise Java specifications moved to the Eclipse Foundation and adopted the Jakarta namespace. Spring Boot 3 aligns with the newer Jakarta EE APIs.

### Q19. Does every javax package need to be replaced with jakarta?

No. Only packages that migrated to Jakarta EE need to be updated. Java SE packages such as `javax.sql` and `javax.crypto` remain unchanged.

### Q20. How do you debug a bean that is not created during Spring Boot startup?

Use the `--debug` option, inspect the auto-configuration condition evaluation report, check `@Conditional` annotations, verify classpath dependencies, and inspect the ApplicationContext bean definitions.

### Q21. What is the difference between CommandLineRunner and ApplicationRunner?

Both execute after ApplicationContext refresh. `CommandLineRunner` receives raw string arguments, whereas `ApplicationRunner` receives structured `ApplicationArguments`.

### Q22. How can you prevent production configuration from being committed to Git?

Keep sensitive values outside source control and inject them using secure environment variables, Kubernetes Secrets, cloud secret managers, or Vault.

---

# 18. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Spring Boot | Simplifies Spring application development |
| Architecture | Integrates Spring, auto-configuration, starters, and embedded servers |
| Auto-Configuration | Configures beans based on application conditions |
| Starter Dependencies | Predefined dependency groups |
| Conditional Annotations | Control bean and configuration registration |
| @SpringBootApplication | Combines three major annotations |
| @SpringBootConfiguration | Specialized configuration annotation |
| @EnableAutoConfiguration | Enables automatic configuration |
| @ComponentScan | Discovers application components |
| SpringApplication.run() | Starts the Spring Boot application |
| ApplicationContext | Manages application beans |
| @ConfigurationProperties | Binds structured configuration |
| @Value | Injects individual property values |
| Profiles | Select environment-specific configurations |
| Externalized Configuration | Keeps settings outside application code |
| Actuator | Provides monitoring and management endpoints |
| @AutoConfiguration | Declares reusable auto-configuration |
| AutoConfiguration.imports | Registers auto-configuration candidates |
| Embedded Tomcat | Runs inside the Spring Boot application |
| Liveness | Indicates whether the process should continue running |
| Readiness | Indicates whether the application can receive traffic |
| Jakarta Migration | Migrates enterprise APIs from javax to jakarta |
| Spring Boot 3 | Requires Java 17+ and Spring Framework 6 |

## Key Interview Takeaways

- Spring Boot reduces manual configuration through auto-configuration and starter dependencies.
- Auto-configuration depends on classpath availability, bean definitions, properties, and conditions.
- `@SpringBootApplication` combines three important annotations.
- `@ConditionalOnMissingBean` allows custom beans to override default implementations.
- `@ConfigurationProperties` is generally preferable for groups of related configuration values.
- Profiles support environment-specific behavior.
- Externalized configuration allows the same artifact to run in multiple environments.
- Actuator provides health checks, metrics, and operational endpoints.
- Custom auto-configuration is useful for reusable enterprise libraries.
- Embedded Tomcat allows Spring Boot applications to run as executable JARs.
- Spring Boot 3 requires Java 17 or later and uses Spring Framework 6.
- Jakarta migration requires updating relevant enterprise API imports from `javax.*` to `jakarta.*`.
- Protect Actuator endpoints and never expose sensitive configuration publicly.

# 4.3 REST API Development

## 1. Introduction to REST API Development

REST (Representational State Transfer) is an architectural style used to design network-based applications. REST APIs allow different applications to communicate over HTTP using standardized methods, status codes, headers, and resource representations.

In a Java Spring Boot application, REST APIs are commonly developed using:

- Spring Web (`@RestController`, `@RequestMapping`).
- Spring Data JPA.
- Bean Validation.
- Jackson for JSON serialization and deserialization.
- Spring Security for authentication and authorization.
- OpenAPI/Swagger for API documentation.

### Example

Consider an enterprise employee management application.

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Create employee | POST | `/api/v1/employees` |
| Get all employees | GET | `/api/v1/employees` |
| Get employee by ID | GET | `/api/v1/employees/101` |
| Update employee | PUT | `/api/v1/employees/101` |
| Partially update employee | PATCH | `/api/v1/employees/101` |
| Delete employee | DELETE | `/api/v1/employees/101` |

A REST API exposes resources rather than application-specific operations.

---

## 2. REST Principles

REST defines architectural constraints that help build scalable, maintainable, and loosely coupled distributed systems.

### 2.1 Client-Server Architecture

Client and server responsibilities are separated.

- Client handles user interaction and presentation.
- Server handles business logic, data processing, and persistence.
- Communication happens through a defined interface, typically HTTP.

Example:

```text
React Application
       |
       | HTTP Request
       v
Spring Boot REST API
       |
       v
Service Layer
       |
       v
Repository Layer
       |
       v
PostgreSQL Database
```

Benefits:

- Frontend and backend can evolve independently.
- Multiple clients can consume the same API.
- Backend implementation can change without modifying the client contract.

### 2.2 Statelessness

Each client request must contain all information necessary for the server to process it.

The server should not depend on conversational or session state stored from previous requests.

Example:

```http
GET /api/v1/employees/101 HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOi...
Accept: application/json
```

The authentication token is supplied with the request so the server can authenticate the client independently.

Benefits:

- Easier horizontal scaling.
- No dependency on a particular application server instance.
- Improved fault tolerance.
- Simpler load balancing.

Important: Statelessness does not mean the application cannot store persistent business data. It means the server does not rely on client-specific session state to understand an individual request.

### 2.3 Cacheability

Responses should indicate whether they can be cached.

HTTP provides headers such as:

- `Cache-Control`
- `ETag`
- `Last-Modified`
- `Expires`

Example:

```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=300
ETag: "employee-v12"
```

The client can reuse a cached response while it remains valid.

Conditional request:

```http
GET /api/v1/employees/101
If-None-Match: "employee-v12"
```

If the resource has not changed:

```http
HTTP/1.1 304 Not Modified
```

This avoids transferring the complete response again.

### 2.4 Uniform Interface

REST uses a consistent interface for interacting with resources.

It generally involves:

- Resource identification through URIs.
- Resource manipulation through representations.
- Self-descriptive messages using HTTP methods and headers.
- Hypermedia links where applicable.

Example:

```http
GET /api/v1/employees/101
```

The client understands that it is retrieving employee resource `101`.

### 2.5 Layered System

A client does not need to know whether it communicates directly with the application or through intermediate layers.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
Load Balancer
  |
  v
Spring Boot Service
  |
  v
Database
```

Intermediate layers may provide:

- Authentication.
- Rate limiting.
- Logging.
- Load balancing.
- Caching.
- Request routing.

### 2.6 Code on Demand (Optional)

A server can optionally send executable code to a client.

For example, a browser may download JavaScript from a server.

This is an optional REST constraint and is not commonly used in typical enterprise REST API designs.

### REST Constraints Summary

| Constraint | Purpose |
|---|---|
| Client-Server | Separate presentation and business responsibilities |
| Statelessness | Process each request independently |
| Cacheability | Improve performance using cached responses |
| Uniform Interface | Maintain consistent resource interactions |
| Layered System | Support gateways, proxies, and intermediaries |
| Code on Demand | Optionally extend client functionality |

---

## 3. Resource-Oriented Design

Resource-oriented design means APIs should be modeled around business resources rather than actions or database implementation details.

A resource represents an entity or concept that the API exposes.

Examples:

- Employees
- Departments
- Orders
- Payments
- Customers
- Transactions
- Compliance controls

### 3.1 Use Nouns Instead of Verbs

Prefer resource-oriented URLs.

Bad design:

```http
GET /getEmployees
POST /createEmployee
POST /updateEmployee
GET /deleteEmployee/101
```

Better design:

```http
GET    /api/v1/employees
POST   /api/v1/employees
GET    /api/v1/employees/101
PUT    /api/v1/employees/101
PATCH  /api/v1/employees/101
DELETE /api/v1/employees/101
```

HTTP methods describe the operation, while URLs identify resources.

### 3.2 Use Hierarchical Resources

Related resources can be represented using nested paths.

Example:

```http
GET /api/v1/departments/10/employees
GET /api/v1/employees/101/addresses
GET /api/v1/orders/5001/items
```

Avoid excessive nesting because it creates complex URLs.

A practical guideline is to keep nesting shallow and expose independent resource endpoints where appropriate.

### 3.3 Use Query Parameters for Filtering

Example:

```http
GET /api/v1/employees?department=IT&status=ACTIVE
```

Query parameters are useful for:

- Filtering.
- Sorting.
- Pagination.
- Searching.
- Optional field selection.

### 3.4 Model Relationships Carefully

Suppose an employee belongs to a department.

Employee response:

```json
{
  "id": 101,
  "name": "Rahul",
  "department": {
    "id": 10,
    "name": "Engineering"
  }
}
```

Avoid returning unnecessarily large nested objects. Excessive nesting can create large payloads, circular references, and performance problems.

### 3.5 Design Resources Around Business Concepts

Do not expose database table names or internal implementation details directly.

For example, instead of exposing:

```http
GET /api/v1/tbl_emp_master
```

Use:

```http
GET /api/v1/employees
```

This allows the database schema to evolve independently of the API contract.

---

## 4. HTTP Methods

HTTP methods define the intended operation on a resource.

### 4.1 GET

Retrieves a resource or collection.

```http
GET /api/v1/employees/101
```

Characteristics:

- Safe: should not modify server state.
- Idempotent: repeating the request has the same intended effect.
- Can be cached when appropriate.
- Should not contain a request body for normal resource retrieval.

Example Spring Boot controller:

```java
@GetMapping("/{id}")
public ResponseEntity<EmployeeResponse> getEmployee(
        @PathVariable Long id) {

    EmployeeResponse response = employeeService.getById(id);

    return ResponseEntity.ok(response);
}
```

### 4.2 POST

Creates a resource or performs an operation that is not necessarily idempotent.

```http
POST /api/v1/employees
Content-Type: application/json
```

Request:

```json
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "departmentId": 10
}
```

Response:

```http
HTTP/1.1 201 Created
Location: /api/v1/employees/101
```

Characteristics:

- Not generally idempotent.
- Commonly used for resource creation.
- Can also be used for operations that do not fit naturally into other HTTP methods.

### 4.3 PUT

Replaces the state of a resource with the supplied representation.

```http
PUT /api/v1/employees/101
```

Request:

```json
{
  "name": "Rahul Kumar",
  "email": "rahul.kumar@example.com",
  "departmentId": 20
}
```

Characteristics:

- Idempotent by HTTP semantics.
- Generally represents complete replacement of the target resource.
- Repeating the same request should result in the same intended resource state.

If partial updates are intended, PATCH is usually more appropriate.

### 4.4 PATCH

Partially updates a resource.

```http
PATCH /api/v1/employees/101
Content-Type: application/merge-patch+json
```

Request:

```json
{
  "email": "new.email@example.com"
}
```

Characteristics:

- Intended for partial modifications.
- Idempotency depends on the patch operation and implementation.
- The server should clearly document its patch format and behavior.

### 4.5 DELETE

Deletes a resource.

```http
DELETE /api/v1/employees/101
```

Characteristics:

- Idempotent by HTTP semantics.
- Repeating the deletion should leave the resource deleted.
- The response may be `204 No Content`, `200 OK`, or another suitable status depending on the API contract.

### 4.6 HEAD

Similar to GET, but returns headers without the response body.

```http
HEAD /api/v1/employees/101
```

Useful for checking resource availability and metadata.

### 4.7 OPTIONS

Returns communication options for a resource.

```http
OPTIONS /api/v1/employees
```

Commonly used in CORS preflight requests by browsers.

### HTTP Method Comparison

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Retrieve resource | Yes | Yes |
| POST | Create/process | No | No, generally |
| PUT | Replace resource | No | Yes |
| PATCH | Partially modify | No | Depends on operation |
| DELETE | Delete resource | No | Yes |
| HEAD | Retrieve headers | Yes | Yes |
| OPTIONS | Discover supported methods | Yes | Yes |

**Important interview point:**

Safe and idempotent are different concepts.

- Safe means the method is not intended to change server state.
- Idempotent means repeating the same request has the same intended effect as performing it once.

For example, DELETE is not safe, but it is idempotent.

---

## 5. HTTP Status Codes

HTTP status codes communicate the outcome of a request.

They are divided into five categories.

### 5.1 1xx – Informational

Indicates that the request has been received and processing is continuing.

Examples:

- `100 Continue`
- `101 Switching Protocols`

### 5.2 2xx – Success

Indicates successful request processing.

| Status | Meaning | Use Case |
|---|---|---|
| 200 OK | Request successful | GET, successful update |
| 201 Created | Resource created | Successful POST |
| 202 Accepted | Accepted for processing | Asynchronous job submission |
| 204 No Content | Successful with no response body | Successful DELETE |

Example:

```java
return ResponseEntity.status(HttpStatus.CREATED)
        .body(employeeResponse);
```

### 5.3 3xx – Redirection

Indicates that additional action may be required.

| Status | Meaning |
|---|---|
| 301 Moved Permanently | Resource permanently moved |
| 302 Found | Temporary redirection |
| 304 Not Modified | Cached resource is still valid |
| 307 Temporary Redirect | Temporary redirect preserving method |
| 308 Permanent Redirect | Permanent redirect preserving method |

### 5.4 4xx – Client Errors

Indicates that the request has an issue.

| Status | Meaning | Use Case |
|---|---|---|
| 400 Bad Request | Invalid request | Malformed JSON |
| 401 Unauthorized | Authentication required or failed | Missing/invalid token |
| 403 Forbidden | Authenticated but not permitted | Insufficient permissions |
| 404 Not Found | Resource not found | Employee does not exist |
| 405 Method Not Allowed | HTTP method unsupported | POST on a GET-only endpoint |
| 406 Not Acceptable | Unsupported response representation | No acceptable media type |
| 409 Conflict | Conflict with current resource state | Duplicate business identifier |
| 415 Unsupported Media Type | Unsupported request format | Unsupported Content-Type |
| 422 Unprocessable Content | Semantically invalid content | Valid JSON with business validation failure |
| 429 Too Many Requests | Rate limit exceeded | Too many API calls |

### 5.5 5xx – Server Errors

Indicates that the server failed to process a valid request.

| Status | Meaning | Use Case |
|---|---|---|
| 500 Internal Server Error | Unexpected server failure | Unhandled exception |
| 501 Not Implemented | Functionality unsupported | Unsupported server capability |
| 502 Bad Gateway | Invalid upstream response | Gateway receives invalid response |
| 503 Service Unavailable | Service temporarily unavailable | Maintenance or overload |
| 504 Gateway Timeout | Upstream timeout | Backend does not respond in time |

### Important Interview Distinctions

**401 vs 403**

- `401`: The request lacks valid authentication credentials.
- `403`: The request is understood, but the authenticated caller is not allowed to perform the operation.

**400 vs 422**

- `400`: The request is malformed or cannot be interpreted.
- `422`: The request syntax is valid, but its content cannot be processed according to the API's validation rules.

An API may consistently use `400` for validation failures instead. The important point is to define and document a consistent contract.

**502 vs 503 vs 504**

- `502`: An intermediary received an invalid response from an upstream server.
- `503`: The service is temporarily unavailable.
- `504`: An intermediary did not receive an upstream response within its timeout.

---

## 6. Request and Response Lifecycle

A REST API request passes through multiple layers before the response reaches the client.

### 6.1 Request Lifecycle Architecture

```text
Client (React / Mobile / External System)
                 |
                 v
             HTTP Request
                 |
                 v
          API Gateway / Load Balancer
                 |
                 v
       Servlet Container (Tomcat)
                 |
                 v
        Servlet Filters / Security
                 |
                 v
        DispatcherServlet
                 |
                 v
       Handler Mapping / Interceptors
                 |
                 v
          Controller Layer
                 |
                 v
           Service Layer
                 |
                 v
        Repository Layer (JPA)
                 |
                 v
              Database
                 |
                 v
          Response Processing
                 |
                 v
          JSON Serialization
                 |
                 v
             HTTP Response
                 |
                 v
               Client
```

### 6.2 Step-by-Step Request Processing

**Step 1: Client sends request**

```http
POST /api/v1/employees
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json
```

**Step 2: Gateway and load balancer**

May perform:

- Routing.
- Rate limiting.
- TLS termination.
- Authentication checks.
- Request size validation.

**Step 3: Servlet filters**

Filters execute before the request reaches the DispatcherServlet.

Examples:

- Authentication filters.
- CORS filters.
- Request logging filters.
- Security filters.

**Step 4: DispatcherServlet**

Spring MVC's front controller receives the request and coordinates request processing.

**Step 5: HandlerMapping**

Identifies the controller method matching the HTTP method and URL.

**Step 6: Argument resolution and deserialization**

Spring converts incoming JSON into a Java object using message converters such as Jackson.

Example:

```java
@PostMapping
public ResponseEntity<EmployeeResponse> create(
        @RequestBody EmployeeRequest request) {
    // ...
}
```

**Step 7: Validation**

Bean Validation checks the incoming request when `@Valid` or `@Validated` is used appropriately.

**Step 8: Controller**

Receives validated input and delegates business operations to the service layer.

**Step 9: Service**

Executes business rules and transaction management.

**Step 10: Repository**

Uses Spring Data JPA or another persistence mechanism to access the database.

**Step 11: Response serialization**

Spring converts the returned Java object into JSON.

**Step 12: HTTP response**

The client receives the response status, headers, and body.

### 6.3 Spring Boot Controller Example

```java
@RestController
@RequestMapping("/api/v1/employees")
@RequiredArgsConstructor
public class EmployeeController {

    private final EmployeeService employeeService;

    @PostMapping
    public ResponseEntity<EmployeeResponse> createEmployee(
            @Valid @RequestBody EmployeeRequest request) {

        EmployeeResponse response =
                employeeService.createEmployee(request);

        URI location = URI.create(
                "/api/v1/employees/" + response.id()
        );

        return ResponseEntity.created(location).body(response);
    }

    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> getEmployee(
            @PathVariable Long id) {

        return ResponseEntity.ok(
                employeeService.getEmployee(id)
        );
    }
}
```

### 6.4 Important Spring MVC Components

| Component | Responsibility |
|---|---|
| DispatcherServlet | Front controller |
| HandlerMapping | Maps requests to controller methods |
| HandlerAdapter | Invokes selected handler |
| HttpMessageConverter | Converts HTTP bodies to/from Java objects |
| Jackson | JSON serialization/deserialization |
| HandlerInterceptor | Executes logic around controller handling |
| Filter | Processes requests before servlet dispatch |
| ControllerAdvice | Centralized exception handling |

**Interview point:** A servlet Filter and Spring MVC HandlerInterceptor are not the same.

- A Filter operates at the servlet level and can wrap or modify request/response processing.
- A HandlerInterceptor operates within Spring MVC around handler execution.

---

## 7. DTO vs Entity

DTO stands for Data Transfer Object.

An Entity represents persistent domain data, while a DTO represents data exchanged between application boundaries.

### 7.1 Entity

A JPA entity maps to a database table.

```java
@Entity
@Table(name = "employees")
@Getter
@Setter
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(unique = true)
    private String email;

    private String password;

    private String internalStatus;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;
}
```

### 7.2 Request DTO

Represents client input.

```java
public record EmployeeRequest(

        @NotBlank(message = "Name is required")
        @Size(max = 100)
        String name,

        @NotBlank
        @Email
        String email,

        @NotNull
        Long departmentId

) {}
```

### 7.3 Response DTO

Represents data returned to the client.

```java
public record EmployeeResponse(
        Long id,
        String name,
        String email,
        String departmentName
) {}
```

### 7.4 Why Should We Not Return Entities Directly?

Returning entities directly can cause several problems:

1. Sensitive information may be exposed.
2. Database schema becomes coupled to the API contract.
3. Lazy-loading exceptions may occur during serialization.
4. Bidirectional relationships may cause infinite JSON recursion.
5. Large nested object graphs can increase response size.
6. Clients become dependent on internal persistence structures.

Example of a security problem:

```json
{
  "id": 101,
  "name": "Rahul",
  "email": "rahul@example.com",
  "password": "hashed-password",
  "internalStatus": "PENDING_REVIEW"
}
```

The password and internal fields should not be exposed.

### 7.5 Mapping DTOs and Entities

Manual mapping:

```java
public EmployeeResponse toResponse(Employee employee) {

    return new EmployeeResponse(
            employee.getId(),
            employee.getName(),
            employee.getEmail(),
            employee.getDepartment().getName()
    );
}
```

For larger applications, mapping can be handled using MapStruct.

Example:

```java
@Mapper(componentModel = "spring")
public interface EmployeeMapper {

    EmployeeResponse toResponse(Employee employee);
}
```

### DTO vs Entity Comparison

| Feature | DTO | Entity |
|---|---|---|
| Purpose | Data transfer | Persistence/domain representation |
| Database mapping | No | Yes |
| JPA annotations | Usually no | Yes |
| API exposure | Yes | Normally no direct exposure |
| Validation | Request validation | Domain/persistence constraints |
| Security | Controls exposed fields | May contain sensitive fields |
| Lifecycle | Request/response scope | Persistence context |

**Best practice:** Use separate request DTOs and response DTOs rather than using one DTO for every operation.

---

## 8. Request Validation

Request validation ensures that incoming data satisfies structural and business requirements before processing.

Spring Boot commonly uses Jakarta Bean Validation.

### 8.1 Common Validation Annotations

| Annotation | Purpose |
|---|---|
| `@NotNull` | Value cannot be null |
| `@NotBlank` | String cannot be null, empty, or whitespace-only |
| `@NotEmpty` | Collection or string cannot be empty |
| `@Size` | Validates length or collection size |
| `@Min` | Minimum numeric value |
| `@Max` | Maximum numeric value |
| `@Positive` | Number must be positive |
| `@Email` | Validates email format |
| `@Pattern` | Validates regular expression |
| `@Past` | Date must be in the past |
| `@Future` | Date must be in the future |
| `@Valid` | Triggers nested validation |
| `@Validated` | Enables Spring validation, including method-level validation scenarios |

### 8.2 Request DTO with Validation

```java
public record EmployeeRequest(

        @NotBlank(message = "Name is required")
        @Size(min = 2, max = 100)
        String name,

        @NotBlank(message = "Email is required")
        @Email(message = "Invalid email format")
        String email,

        @NotNull(message = "Age is required")
        @Min(18)
        @Max(65)
        Integer age,

        @NotNull(message = "Department ID is required")
        @Positive
        Long departmentId

) {}
```

### 8.3 Controller Validation

```java
@PostMapping
public ResponseEntity<EmployeeResponse> createEmployee(
        @Valid @RequestBody EmployeeRequest request) {

    EmployeeResponse response =
            employeeService.createEmployee(request);

    return ResponseEntity.status(HttpStatus.CREATED)
            .body(response);
}
```

When validation fails, Spring MVC normally raises `MethodArgumentNotValidException` for an invalid `@Valid @RequestBody`.

### 8.4 Nested Object Validation

```java
public record AddressRequest(

        @NotBlank
        String city,

        @NotBlank
        String country

) {}
```

```java
public record EmployeeRequest(

        @NotBlank
        String name,

        @Valid
        @NotNull
        AddressRequest address

) {}
```

`@Valid` on the nested property triggers validation of the nested object.

### 8.5 Custom Validation

Suppose an employee email must belong to the company domain.

Custom annotation:

```java
@Target({
        ElementType.FIELD,
        ElementType.PARAMETER
})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = CompanyEmailValidator.class)
public @interface CompanyEmail {

    String message() default "Invalid company email";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

Validator:

```java
public class CompanyEmailValidator
        implements ConstraintValidator<CompanyEmail, String> {

    @Override
    public boolean isValid(
            String email,
            ConstraintValidatorContext context) {

        if (email == null || email.isBlank()) {
            return true;
        }

        return email.endsWith("@company.com");
    }
}
```

Usage:

```java
public record EmployeeRequest(

        @NotBlank
        @Email
        @CompanyEmail
        String email

) {}
```

The `@NotBlank` annotation handles null and blank values separately.

### 8.6 Validation vs Business Rules

Validation:

- Email must be valid.
- Name cannot be blank.
- Age must be within an allowed range.

Business rules:

- Employee cannot be assigned to an inactive department.
- An employee cannot approve their own expense.
- A transaction cannot exceed the customer's permitted limit.

Bean Validation handles input constraints, while business rules generally belong in the service or domain layer.

---

## 9. Pagination

Pagination divides a large collection into smaller result sets.

Without pagination, returning thousands or millions of records can cause:

- High memory consumption.
- Large network payloads.
- Slow database queries.
- Poor frontend performance.
- Increased application latency.

### 9.1 Offset-Based Pagination

Example:

```http
GET /api/v1/employees?page=0&size=20
```

Parameters:

- `page`: zero-based page number.
- `size`: number of records per page.

Spring Data JPA:

```java
public Page<Employee> getEmployees(Pageable pageable) {

    return employeeRepository.findAll(pageable);
}
```

Repository:

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

Controller:

```java
@GetMapping
public ResponseEntity<Page<EmployeeResponse>> getEmployees(
        @PageableDefault(size = 20, sort = "id")
        Pageable pageable) {

    Page<EmployeeResponse> result =
            employeeService.getEmployees(pageable);

    return ResponseEntity.ok(result);
}
```

### 9.2 Service Layer with DTO Mapping

```java
public Page<EmployeeResponse> getEmployees(
        Pageable pageable) {

    return employeeRepository.findAll(pageable)
            .map(employeeMapper::toResponse);
}
```

Spring Data JPA can generate pagination queries using `Pageable`.

A database query may conceptually look like:

```sql
SELECT *
FROM employees
ORDER BY id
LIMIT 20 OFFSET 40;
```

### 9.3 Page vs Slice

Spring Data provides both `Page` and `Slice`.

| Feature | Page | Slice |
|---|---|---|
| Records | Current page | Current slice |
| Total elements | Yes | No |
| Total pages | Yes | No |
| Total count query | Usually required | Usually avoided |
| Performance | Additional count-query cost | Often more efficient |

Use `Page` when total counts and page numbers are required.

Use `Slice` when the client only needs to know whether more results exist.

### 9.4 Cursor-Based Pagination

Cursor pagination uses a position marker rather than a page number.

Example:

```http
GET /api/v1/employees?limit=20&afterId=120
```

Conceptual SQL:

```sql
SELECT *
FROM employees
WHERE id > 120
ORDER BY id
LIMIT 20;
```

Advantages:

- More efficient for large datasets in many use cases.
- Avoids scanning large offsets.
- More stable when new records are inserted before the current position.

Disadvantages:

- More complex implementation.
- Does not naturally support jumping directly to page 50.
- Requires a stable ordering key or cursor.

### 9.5 Offset vs Cursor Pagination

| Feature | Offset | Cursor |
|---|---|---|
| Navigation | Page number | Next/previous cursor |
| Large dataset performance | Can degrade with large offsets | Often better |
| Random page access | Supported | Not naturally supported |
| Concurrent inserts | Can cause shifting/duplicates | More stable with proper cursor design |
| Complexity | Simple | More complex |

**Interview point:** For a large transaction history or audit-log API, cursor-based pagination can be a better choice than offset pagination.

---

## 10. Sorting and Filtering

Sorting and filtering allow clients to retrieve relevant records without downloading the complete dataset.

### 10.1 Sorting

Example:

```http
GET /api/v1/employees?sort=name,asc
```

Multiple sorting fields:

```http
GET /api/v1/employees?sort=department,asc&sort=name,desc
```

Spring Data JPA:

```java
Sort sort = Sort.by(
        Sort.Order.asc("department"),
        Sort.Order.desc("name")
);

List<Employee> employees =
        employeeRepository.findAll(sort);
```

### 10.2 Pagination with Sorting

```http
GET /api/v1/employees?page=0&size=20&sort=name,asc
```

Controller:

```java
@GetMapping
public Page<EmployeeResponse> getEmployees(
        @PageableDefault(size = 20) Pageable pageable) {

    return employeeService.getEmployees(pageable);
}
```

### 10.3 Filtering

Example:

```http
GET /api/v1/employees?department=IT&status=ACTIVE
```

Repository derived query:

```java
List<Employee> findByDepartmentNameAndStatus(
        String departmentName,
        EmployeeStatus status
);
```

Controller:

```java
@GetMapping("/search")
public List<EmployeeResponse> search(
        @RequestParam String department,
        @RequestParam EmployeeStatus status) {

    return employeeService.search(department, status);
}
```

### 10.4 Dynamic Filtering

For flexible enterprise search APIs, filtering may involve optional fields.

Example:

```http
GET /api/v1/employees?name=Rahul&department=IT&status=ACTIVE
```

Possible implementation approaches:

- Spring Data JPA Specifications.
- Criteria API.
- QueryDSL.
- Custom repository queries.

Example using `JpaSpecificationExecutor`:

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long>,
                JpaSpecificationExecutor<Employee> {
}
```

Specification:

```java
public static Specification<Employee> hasStatus(
        EmployeeStatus status) {

    return (root, query, builder) ->
            status == null
                    ? builder.conjunction()
                    : builder.equal(root.get("status"), status);
}
```

Combining filters:

```java
Specification<Employee> specification =
        Specification.where(hasStatus(status))
                .and(hasDepartment(department));

Page<Employee> result =
        employeeRepository.findAll(specification, pageable);
```

### 10.5 Validate Sorting Fields

Never blindly accept arbitrary client-supplied database fields for sorting.

Use an allowlist:

```java
private static final Set<String> ALLOWED_SORT_FIELDS =
        Set.of("id", "name", "email", "createdAt");
```

Reject unsupported sort fields.

This prevents unintended exposure of internal fields and reduces query abuse.

---

## 11. API Versioning

API versioning allows an API to evolve without unexpectedly breaking existing consumers.

Suppose an existing API returns:

```json
{
  "id": 101,
  "name": "Rahul"
}
```

A new version may introduce additional fields or change response structure.

Instead of changing the existing contract in a breaking way, the application can expose a new API version.

### 11.1 URI Versioning

Version is included in the URL.

```http
GET /api/v1/employees
GET /api/v2/employees
```

Spring Boot:

```java
@RestController
@RequestMapping("/api/v1/employees")
public class EmployeeV1Controller {
}
```

```java
@RestController
@RequestMapping("/api/v2/employees")
public class EmployeeV2Controller {
}
```

Advantages:

- Simple to understand.
- Easy to route.
- Easy to document and test.
- Common in enterprise APIs.

Disadvantage:

- Version becomes part of the URL.

### 11.2 Query Parameter Versioning

```http
GET /api/employees?version=1
GET /api/employees?version=2
```

Advantages:

- URL path remains unchanged.

Disadvantages:

- Version is less visible.
- Routing and caching may become more complicated.

### 11.3 Header-Based Versioning

Version is supplied through a custom header.

```http
GET /api/employees
X-API-Version: 2
```

Advantages:

- Clean resource URL.
- Versioning is separated from resource identification.

Disadvantages:

- Less visible when testing manually.
- Requires consistent header handling.

### 11.4 Media Type Versioning

Version is included in the Accept header.

```http
GET /api/employees
Accept: application/vnd.company.employee-v2+json
```

Advantages:

- Version is associated with the resource representation.
- Supports content negotiation.

Disadvantages:

- More complex for some clients and gateways.

### Versioning Strategy Comparison

| Strategy | Example | Advantage | Disadvantage |
|---|---|---|---|
| URI | `/api/v1/employees` | Simple and visible | Version in URL |
| Query parameter | `?version=1` | Same path | Less conventional |
| Custom header | `X-API-Version: 1` | Clean URL | Requires header handling |
| Media type | `application/vnd.company.v1+json` | Representation-based | More complex |

**Practical choice:** URI versioning is often the simplest approach for enterprise REST APIs.

### 11.5 Version Lifecycle

A mature API versioning strategy should include:

1. Introduce a new version.
2. Maintain compatibility with the previous version.
3. Communicate deprecation.
4. Provide a migration period.
5. Monitor old-version usage.
6. Retire the old version after an agreed deadline.

---

## 12. Error Response Design

A consistent error response helps clients understand and handle failures.

Avoid returning raw exception messages or stack traces to clients.

### 12.1 Poor Error Response

```json
{
  "error": "Exception occurred"
}
```

Problems:

- No useful error code.
- No clear field-level validation details.
- No request tracking information.
- Difficult for clients to implement consistent error handling.

### 12.2 Standardized Error Response

Example:

```json
{
  "timestamp": "2026-12-13T10:30:00Z",
  "status": 404,
  "error": "Not Found",
  "code": "EMPLOYEE_NOT_FOUND",
  "message": "Employee was not found",
  "path": "/api/v1/employees/101",
  "traceId": "a91c7e4d"
}
```

Recommended fields:

| Field | Purpose |
|---|---|
| timestamp | Time of failure |
| status | HTTP status code |
| error | HTTP status description |
| code | Stable application-specific error code |
| message | Human-readable explanation |
| path | Request path |
| traceId | Correlation identifier |
| details | Optional validation or field-level errors |

### 12.3 Custom Error DTO

```java
public record ApiErrorResponse(
        Instant timestamp,
        int status,
        String error,
        String code,
        String message,
        String path,
        String traceId
) {}
```

### 12.4 Custom Business Exception

```java
public class EmployeeNotFoundException
        extends RuntimeException {

    public EmployeeNotFoundException(Long id) {
        super("Employee not found with id: " + id);
    }
}
```

### 12.5 Centralized Exception Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(EmployeeNotFoundException.class)
    public ResponseEntity<ApiErrorResponse> handleNotFound(
            EmployeeNotFoundException exception,
            HttpServletRequest request) {

        ApiErrorResponse response = new ApiErrorResponse(
                Instant.now(),
                HttpStatus.NOT_FOUND.value(),
                HttpStatus.NOT_FOUND.getReasonPhrase(),
                "EMPLOYEE_NOT_FOUND",
                exception.getMessage(),
                request.getRequestURI(),
                MDC.get("traceId")
        );

        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(response);
    }
}
```

### 12.6 Validation Error Handling

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<Map<String, Object>> handleValidation(
        MethodArgumentNotValidException exception) {

    Map<String, String> errors =
            exception.getBindingResult()
                    .getFieldErrors()
                    .stream()
                    .collect(Collectors.toMap(
                            FieldError::getField,
                            error -> Objects.requireNonNullElse(
                                    error.getDefaultMessage(),
                                    "Invalid value"
                            ),
                            (first, second) -> first
                    ));

    Map<String, Object> response = new HashMap<>();
    response.put("status", 400);
    response.put("message", "Validation failed");
    response.put("errors", errors);

    return ResponseEntity.badRequest().body(response);
}
```

### 12.7 Problem Details

Spring Framework 6 supports the standardized Problem Details representation defined by RFC 9457.

Example:

```json
{
  "type": "https://api.example.com/problems/employee-not-found",
  "title": "Employee Not Found",
  "status": 404,
  "detail": "Employee with ID 101 does not exist",
  "instance": "/api/v1/employees/101"
}
```

Spring Boot:

```java
@ExceptionHandler(EmployeeNotFoundException.class)
public ProblemDetail handleNotFound(
        EmployeeNotFoundException exception) {

    ProblemDetail problem =
            ProblemDetail.forStatusAndDetail(
                    HttpStatus.NOT_FOUND,
                    exception.getMessage()
            );

    problem.setTitle("Employee Not Found");
    problem.setType(URI.create(
            "https://api.example.com/problems/employee-not-found"
    ));

    return problem;
}
```

### 12.8 Error Response Best Practices

- Use correct HTTP status codes.
- Maintain stable application error codes.
- Never expose stack traces or internal SQL details.
- Do not expose passwords, tokens, or sensitive data.
- Return field-level validation errors.
- Include a trace ID for troubleshooting.
- Log detailed technical exceptions internally.
- Keep error response structures consistent across services.

---

## 13. Content Negotiation

Content negotiation allows the client and server to agree on the representation format used for communication.

The most common format is JSON, but HTTP also supports XML, plain text, and other media types.

### 13.1 Accept Header

The client specifies which response formats it can accept.

```http
GET /api/v1/employees/101
Accept: application/json
```

The server returns:

```http
Content-Type: application/json
```

### 13.2 Content-Type Header

The client specifies the format of the request body.

```http
POST /api/v1/employees
Content-Type: application/json
Accept: application/json
```

Meaning:

- `Content-Type`: Format being sent.
- `Accept`: Format the client wants to receive.

### 13.3 Spring Boot Example

JSON endpoint:

```java
@GetMapping(
        value = "/employees/{id}",
        produces = MediaType.APPLICATION_JSON_VALUE
)
public EmployeeResponse getEmployee(@PathVariable Long id) {
    return employeeService.getEmployee(id);
}
```

XML endpoint, if the application has an appropriate XML message converter configured:

```java
@GetMapping(
        value = "/employees/{id}",
        produces = MediaType.APPLICATION_XML_VALUE
)
public EmployeeXmlResponse getEmployeeXml(
        @PathVariable Long id) {

    return employeeService.getEmployeeXml(id);
}
```

Request content type:

```java
@PostMapping(
        value = "/employees",
        consumes = MediaType.APPLICATION_JSON_VALUE
)
public ResponseEntity<EmployeeResponse> create(
        @RequestBody EmployeeRequest request) {

    return ResponseEntity.status(HttpStatus.CREATED)
            .body(employeeService.createEmployee(request));
}
```

### 13.4 Common Media Types

| Media Type | Purpose |
|---|---|
| `application/json` | JSON |
| `application/xml` | XML |
| `text/plain` | Plain text |
| `text/html` | HTML |
| `multipart/form-data` | File uploads and form fields |
| `application/pdf` | PDF |
| `application/octet-stream` | Binary data |

### 13.5 Related HTTP Errors

- `406 Not Acceptable`: Server cannot produce a representation acceptable to the client.
- `415 Unsupported Media Type`: Server does not support the request body's media type.

---

## 14. HATEOAS Fundamentals

HATEOAS stands for Hypermedia as the Engine of Application State.

It is a REST constraint in which API responses include links that guide clients toward related resources and available actions.

Instead of requiring clients to construct every URL themselves, the server provides relevant navigation links.

### 14.1 Without HATEOAS

Response:

```json
{
  "id": 101,
  "name": "Rahul",
  "departmentId": 10
}
```

The client must know the URL structure to retrieve the department.

### 14.2 With HATEOAS

Response:

```json
{
  "id": 101,
  "name": "Rahul",
  "_links": {
    "self": {
      "href": "/api/v1/employees/101"
    },
    "department": {
      "href": "/api/v1/departments/10"
    },
    "update": {
      "href": "/api/v1/employees/101"
    }
  }
}
```

The response provides navigation links.

### 14.3 Spring HATEOAS Example

Dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-hateoas</artifactId>
</dependency>
```

Controller:

```java
@GetMapping("/{id}")
public EntityModel<EmployeeResponse> getEmployee(
        @PathVariable Long id) {

    EmployeeResponse employee =
            employeeService.getEmployee(id);

    return EntityModel.of(
            employee,
            linkTo(methodOn(EmployeeController.class)
                    .getEmployee(id))
                    .withSelfRel()
    );
}
```

### 14.4 Benefits

- Reduces hardcoded URL assumptions in clients.
- Supports discoverability.
- Helps clients navigate related resources.
- Allows server-controlled navigation links.

### 14.5 Limitations

- Increases response complexity.
- Requires clients to understand link relations.
- Adds implementation and maintenance overhead.
- Not necessary for every internal CRUD API.

HATEOAS is part of the REST architectural model, but many practical REST APIs implement only some REST constraints.

---

## 15. OpenAPI and Swagger

OpenAPI is a specification for describing HTTP APIs in a machine-readable format.

Swagger is a collection of tools that work with OpenAPI documents.

They help developers understand, test, document, and integrate APIs.

### 15.1 OpenAPI

An OpenAPI document describes:

- API endpoints.
- HTTP methods.
- Request parameters.
- Request body schemas.
- Response schemas.
- Authentication mechanisms.
- Status codes.
- API metadata.

It can be written in YAML or JSON.

### 15.2 Swagger Tools

| Tool | Purpose |
|---|---|
| Swagger UI | Interactive API documentation |
| Swagger Editor | Create and edit OpenAPI documents |
| Swagger Codegen | Generate client/server code |
| OpenAPI Generator | Generate code and documentation from OpenAPI |

### 15.3 Spring Boot Integration

For Spring Boot 3, a commonly used library is springdoc-openapi.

Maven dependency:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.x-compatible-version</version>
</dependency>
```

Use a release compatible with the Spring Boot version in the project.

After configuration, typical endpoints include:

```text
/swagger-ui/index.html
/v3/api-docs
```

### 15.4 API Documentation Annotations

```java
@RestController
@RequestMapping("/api/v1/employees")
@Tag(
    name = "Employee APIs",
    description = "Operations related to employee management"
)
public class EmployeeController {

    @Operation(
        summary = "Get employee by ID",
        description = "Retrieves an employee using the employee ID"
    )
    @ApiResponses({
        @ApiResponse(
            responseCode = "200",
            description = "Employee retrieved successfully"
        ),
        @ApiResponse(
            responseCode = "404",
            description = "Employee not found"
        )
    })
    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> getEmployee(
            @PathVariable Long id) {

        return ResponseEntity.ok(
                employeeService.getEmployee(id)
        );
    }
}
```

### 15.5 OpenAPI Example

```yaml
openapi: 3.1.0

info:
  title: Employee Management API
  version: 1.0.0
  description: REST API for employee management

paths:
  /api/v1/employees/{id}:
    get:
      summary: Get employee by ID

      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
            format: int64

      responses:
        "200":
          description: Employee found
        "404":
          description: Employee not found
```

### 15.6 Benefits

- Reduces integration misunderstandings.
- Provides interactive API testing.
- Enables client SDK generation.
- Supports contract-first development.
- Makes API changes easier to review.
- Helps frontend and backend teams work independently.

### 15.7 Contract-First vs Code-First

**Code-first:**

1. Develop Spring Boot controllers and DTOs.
2. Generate the OpenAPI specification.
3. Publish API documentation.

**Contract-first:**

1. Design the OpenAPI specification.
2. Review the API contract.
3. Generate interfaces or client models.
4. Implement the API.
5. Validate implementation against the contract.

Contract-first is useful when multiple teams need to agree on an API before implementation.

---

## 16. API Backward Compatibility

Backward compatibility means introducing API changes without breaking existing clients.

Suppose a frontend application depends on:

```json
{
  "id": 101,
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

If the backend renames `name` to `fullName`, older clients may stop working.

A compatible API evolution strategy avoids such unexpected failures.

### 16.1 Backward-Compatible Changes

Generally safe changes include:

- Adding an optional response field.
- Adding a new endpoint.
- Adding an optional request field with a safe default.
- Adding a new optional query parameter.
- Improving internal implementation without changing the contract.
- Adding new error information without removing existing fields.

Example:

Old response:

```json
{
  "id": 101,
  "name": "Rahul"
}
```

New response:

```json
{
  "id": 101,
  "name": "Rahul",
  "department": "Engineering"
}
```

Older clients can generally ignore the additional field.

### 16.2 Breaking Changes

Common breaking changes include:

- Removing an existing endpoint.
- Renaming a response field.
- Changing a field's data type.
- Changing a required request field.
- Removing a supported query parameter.
- Changing the meaning of an existing field.
- Changing authentication requirements unexpectedly.
- Changing response structure or error semantics in an incompatible way.

Example:

Old:

```json
{
  "id": 101,
  "name": "Rahul"
}
```

Breaking change:

```json
{
  "id": 101,
  "fullName": "Rahul"
}
```

Clients expecting `name` may fail.

### 16.3 Expand-and-Contract Migration

A safe strategy for evolving APIs and distributed services is expand-and-contract.

Example: Renaming `name` to `fullName`.

**Phase 1: Expand**

Add `fullName` while preserving `name`.

```json
{
  "id": 101,
  "name": "Rahul",
  "fullName": "Rahul"
}
```

**Phase 2: Migrate**

- Update consumers to use `fullName`.
- Monitor old-field usage.
- Communicate the migration deadline.

**Phase 3: Contract**

After all supported clients have migrated, remove the old field in a new API version or according to the documented compatibility policy.

### 16.4 API Deprecation

Deprecation indicates that an API feature is still available but should no longer be used.

A deprecation strategy should include:

- Clear communication.
- Replacement endpoint or field.
- Migration documentation.
- Deprecation timeline.
- Consumer usage monitoring.
- Planned retirement date.

HTTP may communicate deprecation through headers such as `Deprecation` and `Sunset`, according to the API's policy.

### 16.5 Contract Testing

Contract testing verifies that the API provider and its consumers agree on the API contract.

Useful tools include:

- Spring Cloud Contract.
- Pact.
- OpenAPI schema validation.
- Consumer-driven contract testing.

Example:

```text
Frontend Consumer
       |
       | Defines expected API contract
       v
Contract Verification
       |
       v
Spring Boot Provider
       |
       | Verifies response against contract
       v
Automated Test
```

### 16.6 Backward Compatibility Best Practices

1. Treat the API contract as a product.
2. Avoid unnecessary breaking changes.
3. Use explicit versioning when a breaking change is unavoidable.
4. Add optional fields instead of renaming existing fields.
5. Maintain stable error codes.
6. Document deprecation timelines.
7. Test old consumer contracts.
8. Monitor API usage before retiring versions.
9. Avoid exposing internal database structures.
10. Coordinate API changes across distributed services.

---

## 17. Complete Spring Boot REST API Example

The following example demonstrates a simple employee creation and retrieval API using layered architecture.

### 17.1 Entity

```java
@Entity
@Table(name = "employees")
@Getter
@Setter
@NoArgsConstructor
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Column(unique = true, nullable = false)
    private String email;

    private String department;
}
```

### 17.2 Request DTO

```java
public record EmployeeRequest(

        @NotBlank(message = "Name is required")
        @Size(max = 100)
        String name,

        @NotBlank
        @Email
        String email,

        @NotBlank
        String department

) {}
```

### 17.3 Response DTO

```java
public record EmployeeResponse(
        Long id,
        String name,
        String email,
        String department
) {}
```

### 17.4 Repository

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    boolean existsByEmail(String email);
}
```

### 17.5 Service

```java
@Service
@RequiredArgsConstructor
@Transactional
public class EmployeeService {

    private final EmployeeRepository employeeRepository;

    public EmployeeResponse createEmployee(
            EmployeeRequest request) {

        if (employeeRepository.existsByEmail(request.email())) {
            throw new IllegalArgumentException(
                    "Email already exists"
            );
        }

        Employee employee = new Employee();
        employee.setName(request.name());
        employee.setEmail(request.email());
        employee.setDepartment(request.department());

        Employee saved =
                employeeRepository.save(employee);

        return toResponse(saved);
    }

    @Transactional(readOnly = true)
    public EmployeeResponse getEmployee(Long id) {

        Employee employee = employeeRepository.findById(id)
                .orElseThrow(() ->
                        new EmployeeNotFoundException(id)
                );

        return toResponse(employee);
    }

    private EmployeeResponse toResponse(Employee employee) {

        return new EmployeeResponse(
                employee.getId(),
                employee.getName(),
                employee.getEmail(),
                employee.getDepartment()
        );
    }
}
```

In a production application, use a dedicated business exception for duplicate email rather than `IllegalArgumentException`, and translate database uniqueness violations into a consistent conflict response.

### 17.6 Controller

```java
@RestController
@RequestMapping("/api/v1/employees")
@RequiredArgsConstructor
public class EmployeeController {

    private final EmployeeService employeeService;

    @PostMapping
    public ResponseEntity<EmployeeResponse> createEmployee(
            @Valid @RequestBody EmployeeRequest request) {

        EmployeeResponse response =
                employeeService.createEmployee(request);

        URI location = URI.create(
                "/api/v1/employees/" + response.id()
        );

        return ResponseEntity.created(location).body(response);
    }

    @GetMapping("/{id}")
    public ResponseEntity<EmployeeResponse> getEmployee(
            @PathVariable Long id) {

        return ResponseEntity.ok(
                employeeService.getEmployee(id)
        );
    }
}
```

### 17.7 Example Request

```http
POST /api/v1/employees HTTP/1.1
Content-Type: application/json
Accept: application/json
```

```json
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "department": "Engineering"
}
```

### 17.8 Example Response

```http
HTTP/1.1 201 Created
Location: /api/v1/employees/101
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "Rahul",
  "email": "rahul@example.com",
  "department": "Engineering"
}
```

### 17.9 Architecture

```text
HTTP Client
    |
    v
EmployeeController
    |
    | EmployeeRequest DTO
    v
EmployeeService
    |
    | Business Validation
    | Transaction Management
    v
EmployeeRepository
    |
    v
PostgreSQL
    |
    v
Employee Entity
    |
    v
EmployeeResponse DTO
    |
    v
HTTP 201 / 200 Response
```

---

## 18. Enterprise REST API Design Considerations

In enterprise applications, REST API development involves more than implementing CRUD operations.

### 18.1 Authentication and Authorization

Use Spring Security with mechanisms such as JWT or OAuth 2.0.

Example:

```http
Authorization: Bearer <access-token>
```

The API should validate the token and verify that the caller has the required permissions.

### 18.2 Rate Limiting

Protect services against excessive traffic.

Example:

```text
Client
  |
  v
API Gateway
  |
  | Rate Limit: 100 requests/minute
  v
Spring Boot Service
```

Return `429 Too Many Requests` when the applicable limit is exceeded.

### 18.3 Idempotency for Critical Operations

For operations such as payment creation, clients may retry requests after network failures.

An idempotency key can prevent duplicate processing.

Example:

```http
POST /api/v1/payments
Idempotency-Key: 8c2f4d9a-1234
```

The server stores the key and associated result so repeated submissions can return the original result instead of creating another payment.

Idempotency requires server-side enforcement; merely accepting the header does not provide the guarantee.

### 18.4 Timeouts and Resilience

For APIs calling other microservices:

- Configure connection and response timeouts.
- Use circuit breakers where appropriate.
- Apply bounded retries with backoff.
- Avoid retrying non-idempotent operations without protection.
- Provide controlled fallback behavior.

### 18.5 Observability

Every API should support operational monitoring.

Useful practices:

- Structured logging.
- Correlation IDs.
- Distributed tracing.
- Metrics for latency and error rates.
- Request counts.
- Dependency health checks.

Example:

```text
Request ID: req-12345
Trace ID: trace-abc123
Endpoint: GET /api/v1/employees/101
Status: 200
Latency: 85ms
```

### 18.6 Security Best Practices

- Validate all incoming data.
- Enforce authentication and authorization.
- Use HTTPS.
- Avoid exposing internal exception details.
- Apply request size limits.
- Prevent mass assignment by using request DTOs.
- Validate pagination and sorting inputs.
- Avoid logging access tokens or sensitive personal data.
- Apply appropriate CORS policies.
- Protect sensitive endpoints with rate limits.

---

## 19. Frequently Asked Interview Questions

### Q1. What is REST?

REST is an architectural style for designing distributed systems. It uses resources, representations, standard HTTP methods, stateless communication, cacheability, and a uniform interface.

### Q2. What are the six REST constraints?

1. Client-Server.
2. Statelessness.
3. Cacheability.
4. Uniform Interface.
5. Layered System.
6. Code on Demand (optional).

### Q3. What is the difference between PUT and PATCH?

PUT generally replaces the complete resource representation, while PATCH applies partial modifications.

PUT is idempotent. PATCH is not guaranteed to be idempotent; it depends on the patch operation.

### Q4. Is POST idempotent?

POST is not generally idempotent. Repeating a POST request can create multiple resources or trigger an operation multiple times.

However, an API can implement idempotency using an idempotency key.

### Q5. Why should we not expose JPA entities directly?

Because entities contain persistence-specific details and may expose sensitive information, cause lazy-loading problems, produce circular JSON references, and tightly couple the API contract to the database schema.

DTOs provide a controlled API representation.

### Q6. What is the difference between 401 and 403?

401 means authentication is missing or invalid. 403 means the caller is authenticated but does not have permission to perform the operation.

### Q7. What is the difference between 200 and 201?

200 means the request succeeded. 201 means a resource was successfully created. A 201 response commonly includes a `Location` header identifying the created resource.

### Q8. What is the difference between Page and Slice in Spring Data?

Page provides total record and page counts, usually requiring a count query. Slice provides the current subset and information about whether more data exists, without requiring total counts.

### Q9. What is cursor-based pagination?

It uses a cursor representing the last retrieved position to fetch the next set of records. It is often more efficient than large offsets for high-volume datasets.

### Q10. What is API versioning?

API versioning allows an API to evolve while preserving older contracts for existing clients.

Common strategies include URI, query parameter, custom header, and media type versioning.

### Q11. What is content negotiation?

Content negotiation allows the client and server to agree on the representation format using headers such as `Accept` and `Content-Type`.

### Q12. What is HATEOAS?

HATEOAS is a REST constraint in which responses contain hypermedia links that guide clients toward related resources and available actions.

### Q13. What is OpenAPI?

OpenAPI is a machine-readable specification that describes API endpoints, request parameters, schemas, responses, and security requirements.

### Q14. What is Swagger?

Swagger is a set of tools that work with OpenAPI specifications, including Swagger UI for interactive API documentation.

### Q15. How do you maintain backward compatibility?

Avoid removing or renaming existing fields, add optional fields, introduce new endpoints when needed, document deprecations, monitor consumer usage, and use a new API version for breaking changes.

### Q16. What happens when `@Valid` fails?

For an invalid `@Valid @RequestBody`, Spring MVC normally raises `MethodArgumentNotValidException`. A centralized exception handler can convert it into a structured validation error response.

### Q17. What is the difference between a Filter and an Interceptor?

A Filter belongs to the servlet layer and executes around servlet processing. A Spring MVC HandlerInterceptor executes around controller handler processing.

### Q18. How do you handle duplicate POST requests?

Use an idempotency key, persistent request tracking, and appropriate database constraints. Ensure that retries return the previously recorded result rather than repeating the business operation.

### Q19. How do you design REST APIs for millions of records?

Use pagination, stable sorting, cursor-based pagination where suitable, indexed database queries, selective response fields, caching where appropriate, and query limits.

### Q20. What makes a REST API production-ready?

A production-ready API should provide:

- Consistent resource-oriented endpoints.
- Correct HTTP methods and status codes.
- DTO-based request and response models.
- Input validation.
- Centralized error handling.
- Authentication and authorization.
- Pagination, filtering, and sorting.
- API documentation.
- Backward compatibility.
- Monitoring, tracing, and structured logging.
- Timeouts, rate limiting, and resilience.

---

## 20. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| REST | Architectural style for distributed applications |
| Resource | Business object identified through URI |
| GET | Retrieve resource |
| POST | Create or process |
| PUT | Replace resource |
| PATCH | Partially update resource |
| DELETE | Delete resource |
| Safe | Does not intend to modify server state |
| Idempotent | Repeating request has the same intended effect |
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthenticated |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |
| DTO | API data representation |
| Entity | Database/domain persistence representation |
| `@Valid` | Triggers Bean Validation |
| `Page` | Pagination with total counts |
| `Slice` | Pagination without total counts |
| Cursor Pagination | Uses a continuation marker |
| URI Versioning | `/api/v1/employees` |
| `Accept` | Desired response media type |
| `Content-Type` | Request/response body media type |
| HATEOAS | Hypermedia links in responses |
| OpenAPI | API description specification |
| Swagger UI | Interactive API documentation |
| Backward Compatibility | Preserve existing consumer contracts |
| `@RestControllerAdvice` | Centralized REST exception handling |

### Important Spring Boot REST Annotations

| Annotation | Purpose |
|---|---|
| `@RestController` | Defines REST controller |
| `@RequestMapping` | Maps request paths |
| `@GetMapping` | Maps GET requests |
| `@PostMapping` | Maps POST requests |
| `@PutMapping` | Maps PUT requests |
| `@PatchMapping` | Maps PATCH requests |
| `@DeleteMapping` | Maps DELETE requests |
| `@PathVariable` | Reads URI path variables |
| `@RequestParam` | Reads query parameters |
| `@RequestBody` | Converts request body into Java object |
| `@ResponseStatus` | Defines HTTP response status |
| `@Valid` | Triggers request validation |
| `@Validated` | Enables validation in supported Spring scenarios |
| `@RestControllerAdvice` | Global REST exception handling |
| `@ExceptionHandler` | Handles specific exceptions |
| `@RequestHeader` | Reads HTTP headers |
| `@CookieValue` | Reads cookie values |

### Final Interview Takeaways

For an SDE-2 Java Full Stack interview, be prepared to explain these areas in depth:

1. How a request travels from Tomcat through filters, DispatcherServlet, controller, service, repository, and database.
2. Why DTOs should be used instead of exposing JPA entities.
3. How to implement centralized validation and exception handling.
4. How pagination, sorting, and filtering work in Spring Data JPA.
5. Why PUT and DELETE are idempotent while POST is generally not.
6. How to design consistent HTTP status codes and error responses.
7. How to version APIs without breaking existing frontend and microservice consumers.
8. How to document and test APIs using OpenAPI and Swagger.
9. How to protect REST APIs using Spring Security, JWT, rate limiting, and input validation.
10. How to design reliable APIs for high-volume enterprise systems using caching, timeouts, retries, idempotency, and observability.


# 4.4 Spring Data and Persistence

## 1. Introduction to Spring Data and Persistence

Persistence is the process of storing application data permanently so that it remains available even after the application stops or restarts.

In Java enterprise applications, persistence is commonly implemented using:

- JDBC (Java Database Connectivity).
- JPA (Jakarta Persistence API).
- Hibernate ORM.
- Spring Data JPA.
- Relational databases such as PostgreSQL, MySQL, and Oracle.

### 1.1 Persistence Architecture

```text
Spring Boot Application
        |
        v
   Controller Layer
        |
        v
    Service Layer
        |
        v
  Repository Layer
   (Spring Data JPA)
        |
        v
    JPA Provider
     (Hibernate)
        |
        v
       JDBC
        |
        v
   Database Driver
        |
        v
    PostgreSQL
```

### 1.2 JPA vs Hibernate vs Spring Data JPA

These three technologies have different responsibilities.

| Technology | Responsibility |
|---|---|
| JPA | Standard specification for ORM and persistence |
| Hibernate | Implementation of the JPA specification |
| Spring Data JPA | Spring abstraction that simplifies repository development |

**JPA (Jakarta Persistence API)**

JPA defines standard interfaces and annotations for mapping Java objects to relational database tables.

Examples:

- `@Entity`
- `@Id`
- `@GeneratedValue`
- `@OneToMany`
- `EntityManager`
- `TypedQuery`

**Hibernate**

Hibernate is an ORM framework that implements JPA and handles:

- Object-relational mapping.
- SQL generation.
- Entity lifecycle.
- Persistence context.
- Dirty checking.
- Caching.
- Relationship management.

**Spring Data JPA**

Spring Data JPA simplifies database access by providing repository interfaces and query-generation mechanisms.

Example:

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    Optional<Employee> findByEmail(String email);

    List<Employee> findByDepartment(String department);

    boolean existsByEmail(String email);
}
```

Spring Data JPA automatically provides implementations for common repository operations.

---

## 2. Spring Data JPA

Spring Data JPA is a Spring project that simplifies database operations using JPA.

Instead of writing repetitive JDBC or EntityManager code, developers can use repository interfaces.

### 2.1 Common Repository Interfaces

| Interface | Responsibility |
|---|---|
| `Repository` | Marker interface |
| `CrudRepository` | Basic CRUD operations |
| `PagingAndSortingRepository` | Pagination and sorting operations |
| `JpaRepository` | JPA-specific operations and common CRUD capabilities |
| `JpaSpecificationExecutor` | Dynamic queries using Specifications |

In modern Spring Data versions, repository interfaces are composed differently from older versions. `JpaRepository` provides the common CRUD, paging, sorting, and JPA-specific repository operations.

### 2.2 Entity Example

```java
@Entity
@Table(name = "employees")
@Getter
@Setter
@NoArgsConstructor
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(unique = true)
    private String email;

    private String department;
}
```

### 2.3 Repository Example

```java
@Repository
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {

    Optional<Employee> findByEmail(String email);

    List<Employee> findByDepartment(String department);

    List<Employee> findByNameContainingIgnoreCase(String name);

    boolean existsByEmail(String email);

    long countByDepartment(String department);
}
```

Spring Data JPA derives queries from method names.

For example:

```java
findByEmail(String email);
```

Conceptually generates:

```sql
SELECT *
FROM employees
WHERE email = ?;
```

### 2.4 Common JpaRepository Methods

| Method | Purpose |
|---|---|
| `save(entity)` | Saves or updates an entity |
| `saveAll(entities)` | Saves multiple entities |
| `findById(id)` | Finds entity by primary key |
| `findAll()` | Retrieves all entities |
| `findAll(Pageable)` | Retrieves paginated entities |
| `deleteById(id)` | Deletes entity by ID |
| `delete(entity)` | Deletes entity |
| `existsById(id)` | Checks whether entity exists |
| `count()` | Counts records |
| `flush()` | Synchronizes persistence context with database |
| `saveAndFlush(entity)` | Saves and flushes changes |

**Important:** `save()` does not always mean an immediate SQL INSERT or UPDATE. The persistence context and transaction determine when SQL is executed.

### 2.5 Service Layer Example

```java
@Service
@RequiredArgsConstructor
@Transactional
public class EmployeeService {

    private final EmployeeRepository employeeRepository;

    public Employee createEmployee(Employee employee) {
        return employeeRepository.save(employee);
    }

    @Transactional(readOnly = true)
    public Employee getEmployee(Long id) {
        return employeeRepository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("Employee not found")
                );
    }

    public void deleteEmployee(Long id) {
        employeeRepository.deleteById(id);
    }
}
```

### 2.6 Derived Query Methods

Spring Data JPA supports several query keywords.

| Keyword | Example |
|---|---|
| `And` | `findByNameAndDepartment()` |
| `Or` | `findByNameOrEmail()` |
| `Between` | `findBySalaryBetween()` |
| `LessThan` | `findBySalaryLessThan()` |
| `GreaterThan` | `findBySalaryGreaterThan()` |
| `Like` | `findByNameLike()` |
| `Containing` | `findByNameContaining()` |
| `StartingWith` | `findByNameStartingWith()` |
| `EndingWith` | `findByNameEndingWith()` |
| `In` | `findByDepartmentIn()` |
| `OrderBy` | `findByDepartmentOrderByNameAsc()` |
| `IgnoreCase` | `findByNameIgnoreCase()` |
| `IsNull` | `findByDepartmentIsNull()` |
| `IsNotNull` | `findByDepartmentIsNotNull()` |
| `Distinct` | `findDistinctByDepartment()` |
| `Top` / `First` | `findTop10ByOrderBySalaryDesc()` |

Example:

```java
List<Employee> findBySalaryBetween(
        BigDecimal minSalary,
        BigDecimal maxSalary
);

List<Employee> findByDepartmentIn(
        List<String> departments
);

List<Employee> findTop5ByOrderBySalaryDesc();
```

### 2.7 @Query Annotation

For more complex queries, use `@Query`.

JPQL example:

```java
@Query("""
       SELECT e
       FROM Employee e
       WHERE e.department = :department
       """)
List<Employee> findEmployeesByDepartment(
        @Param("department") String department
);
```

Native SQL example:

```java
@Query(
    value = "SELECT * FROM employees WHERE department = :department",
    nativeQuery = true
)
List<Employee> findEmployeesUsingNativeQuery(
        @Param("department") String department
);
```

### 2.8 @Modifying Annotation

Used with `@Query` for update or delete statements.

```java
@Modifying
@Query("""
       UPDATE Employee e
       SET e.department = :department
       WHERE e.id = :id
       """)
int updateDepartment(
        @Param("id") Long id,
        @Param("department") String department
);
```

The method should be executed within a transaction.

Important considerations:

- Bulk updates bypass normal entity dirty checking.
- Already managed entities may become stale.
- Use `clearAutomatically = true` or explicitly clear/refresh the persistence context when appropriate.
- `flushAutomatically = true` can flush pending changes before executing the bulk query.

---

## 3. Hibernate Internals

Hibernate is an ORM framework that maps Java objects to relational database tables.

It hides much of the low-level JDBC complexity and manages entity state, SQL generation, transactions, and caching.

### 3.1 Hibernate Architecture

```text
Java Application
       |
       v
 Hibernate API
       |
       v
 SessionFactory
       |
       v
    Session
       |
       v
 Persistence Context
       |
       v
 Transaction Management
       |
       v
 JDBC
       |
       v
 Database
```

### 3.2 Important Hibernate Components

**1. SessionFactory**

- Heavyweight and thread-safe object.
- Usually created once per database configuration.
- Creates Hibernate Sessions.
- Holds configuration and mapping metadata.
- May also manage second-level cache integration.

In JPA applications, the equivalent high-level abstraction is `EntityManagerFactory`.

**2. Session**

- Represents a unit of interaction with the database.
- Manages a persistence context.
- Tracks entity state changes.
- Executes database operations.
- Not thread-safe.

In JPA, the equivalent abstraction is `EntityManager`.

**3. Persistence Context**

- Maintains managed entities.
- Tracks changes to entities.
- Provides first-level caching.
- Ensures identity consistency within the context.

**4. Transaction**

A transaction groups database operations into a single logical unit.

Example:

```java
@Transactional
public void transferMoney(
        Long fromAccountId,
        Long toAccountId,
        BigDecimal amount) {

    Account from = accountRepository.findById(fromAccountId)
            .orElseThrow();

    Account to = accountRepository.findById(toAccountId)
            .orElseThrow();

    from.setBalance(from.getBalance().subtract(amount));
    to.setBalance(to.getBalance().add(amount));
}
```

If an unchecked exception causes the transaction to roll back, both balance updates are rolled back together, assuming they participate in the same transaction and transactional resource.

### 3.3 How Hibernate Executes a Query

Example:

```java
Employee employee =
        entityManager.find(Employee.class, 101L);
```

Conceptual processing:

1. Check the persistence context for the entity.
2. If found, return the managed instance.
3. Otherwise, check the configured second-level cache where applicable.
4. If not found, execute SQL through JDBC.
5. Map the database row to a Java entity.
6. Register the entity in the persistence context.
7. Return the managed entity.

The exact cache and database lookup behavior depends on the cache configuration and query type.

### 3.4 Hibernate SQL Generation

Entity:

```java
@Entity
@Table(name = "employees")
public class Employee {

    @Id
    private Long id;

    private String name;

    private String department;
}
```

Java operation:

```java
Employee employee = new Employee();
employee.setName("Rahul");
employee.setDepartment("Engineering");

entityManager.persist(employee);
```

Hibernate generates an INSERT statement conceptually similar to:

```sql
INSERT INTO employees (name, department)
VALUES ('Rahul', 'Engineering');
```

The actual SQL depends on the database dialect, identifier generation strategy, and Hibernate configuration.

### 3.5 Hibernate Flush Mechanism

Flush synchronizes changes in the persistence context with the database.

It may execute:

- INSERT statements.
- UPDATE statements.
- DELETE statements.

Flush does not necessarily commit the transaction.

Example:

```java
@Transactional
public void updateEmployee(Long id) {

    Employee employee =
            entityManager.find(Employee.class, id);

    employee.setDepartment("Finance");

    entityManager.flush();
}
```

The UPDATE SQL may execute during `flush()`, but the transaction can still roll back afterward.

**Important distinction:**

| Operation | Meaning |
|---|---|
| Persist | Make a new entity managed |
| Flush | Synchronize pending changes with database |
| Commit | Successfully complete the transaction |
| Rollback | Undo transactional database changes |

---

## 4. Entity Lifecycle

Entity lifecycle describes how an entity moves between different persistence states.

JPA defines four primary entity states:

1. Transient (New).
2. Managed (Persistent).
3. Detached.
4. Removed.

### 4.1 Entity Lifecycle Diagram

```text
       New Object
           |
           | persist()
           v
        Managed
           |
           | detach() / clear() /
           | close() / commit()
           v
        Detached
           |
           | merge()
           v
        Managed
           |
           | remove()
           v
        Removed
           |
           | flush + commit
           v
   Deleted from Database
```

An entity can also be removed directly from the managed state.

### 4.2 Transient State

An entity is transient when it is created using `new` but is not associated with a persistence context.

Example:

```java
Employee employee = new Employee();

employee.setName("Rahul");
employee.setEmail("rahul@example.com");
```

At this point, Hibernate does not manage the object.

### 4.3 Managed State

An entity becomes managed when it is associated with a persistence context.

Example:

```java
Employee employee = new Employee();

employee.setName("Rahul");

entityManager.persist(employee);
```

Hibernate tracks the entity.

Changes can be detected automatically through dirty checking.

### 4.4 Detached State

An entity becomes detached when it is no longer associated with the persistence context.

Example:

```java
Employee employee =
        entityManager.find(Employee.class, 101L);

entityManager.detach(employee);

employee.setName("Updated Name");
```

Changing a detached object does not automatically cause Hibernate to update the database.

### 4.5 Removed State

An entity becomes removed when it is scheduled for deletion.

Example:

```java
Employee employee =
        entityManager.find(Employee.class, 101L);

entityManager.remove(employee);
```

The DELETE statement is generally executed during flush, and the deletion becomes durable when the transaction commits.

---

## 5. Entity States

Entity state determines whether Hibernate tracks changes to an object and how those changes interact with the database.

### 5.1 State Comparison

| State | Associated with Persistence Context? | Database Row |
|---|---|---|
| Transient | No | Usually not yet present |
| Managed | Yes | May exist or be scheduled for insertion |
| Detached | No | May exist |
| Removed | Yes, scheduled for deletion | Exists until deletion is flushed and committed |

### 5.2 persist()

Makes a new entity managed.

```java
Employee employee = new Employee();
employee.setName("Rahul");

entityManager.persist(employee);
```

### 5.3 merge()

Copies the state of a detached entity into a managed instance.

```java
Employee detachedEmployee = getDetachedEmployee();

Employee managedEmployee =
        entityManager.merge(detachedEmployee);
```

Important:

- `merge()` does not reattach the original detached object.
- It returns a managed instance.
- Changes should be made to the returned managed instance when further modification is needed.

Example:

```java
Employee managed =
        entityManager.merge(detachedEmployee);

managed.setDepartment("IT");
```

### 5.4 remove()

Schedules a managed entity for deletion.

```java
Employee employee =
        entityManager.find(Employee.class, 101L);

entityManager.remove(employee);
```

### 5.5 detach()

Removes one entity from the persistence context.

```java
entityManager.detach(employee);
```

### 5.6 clear()

Detaches all managed entities from the persistence context.

```java
entityManager.clear();
```

### 5.7 refresh()

Reloads the entity state from the database, overwriting unflushed changes in that managed instance.

```java
entityManager.refresh(employee);
```

### 5.8 Common EntityManager Operations

| Method | Purpose |
|---|---|
| `persist()` | Makes a new entity managed |
| `find()` | Finds an entity by primary key |
| `merge()` | Copies state into a managed instance |
| `remove()` | Schedules deletion |
| `detach()` | Detaches one entity |
| `clear()` | Detaches all entities |
| `refresh()` | Reloads entity from database |
| `flush()` | Synchronizes persistence context |

---

## 6. Persistence Context

A persistence context is a set of managed entity instances associated with an EntityManager.

It acts as an identity map and tracks entity changes.

### 6.1 Responsibilities

- Maintains managed entity instances.
- Ensures identity consistency.
- Tracks changes to entities.
- Performs dirty checking.
- Provides first-level caching.
- Coordinates entity operations with the database.
- Manages relationships between entities.

### 6.2 Identity Guarantee

Within one persistence context, loading the same entity by its primary key generally returns the same managed Java object.

Example:

```java
Employee employee1 =
        entityManager.find(Employee.class, 101L);

Employee employee2 =
        entityManager.find(Employee.class, 101L);

System.out.println(employee1 == employee2);
```

Output:

```text
true
```

Both references point to the same managed instance.

### 6.3 Persistence Context Example

```java
@Transactional
public void updateEmployee(Long id) {

    Employee employee =
            entityManager.find(Employee.class, id);

    employee.setName("Rahul Kumar");

    // No explicit save() is necessary.
    // Hibernate detects the modification.
}
```

The managed entity is automatically tracked. Hibernate synchronizes the change during flush.

### 6.4 Persistence Context Scope

In Spring applications, a transaction-scoped EntityManager is commonly used.

With Spring Data JPA:

- A transaction usually provides a persistence context.
- Repository operations participate in the applicable transaction.
- The persistence context is commonly associated with the transaction.
- Spring manages EntityManager lifecycle through its infrastructure.

Open EntityManager in View (OSIV) is another configuration that can keep an EntityManager open during web request processing. It can allow lazy loading during response serialization, but it may also cause unexpected database queries outside the service transaction boundary.

For predictable performance, many enterprise applications prefer loading required data explicitly in the service layer and returning DTOs.

---

## 7. First-Level Cache

First-level cache is the cache maintained by the persistence context.

It is enabled by default and cannot normally be disabled independently of the persistence context.

### 7.1 How It Works

First query:

```java
Employee employee1 =
        entityManager.find(Employee.class, 101L);
```

Hibernate executes SQL:

```sql
SELECT *
FROM employees
WHERE id = 101;
```

Second query within the same persistence context:

```java
Employee employee2 =
        entityManager.find(Employee.class, 101L);
```

Hibernate returns the already managed entity without another database SELECT.

### 7.2 First-Level Cache Characteristics

- Enabled by default.
- Associated with an EntityManager or Hibernate Session.
- Exists within the persistence context.
- Maintains entity identity.
- Helps avoid repeated entity loading.
- Tracks changes for dirty checking.
- Not shared between independent persistence contexts.

### 7.3 Example

```java
@Transactional
public void testFirstLevelCache(Long id) {

    Employee employee1 =
            entityManager.find(Employee.class, id);

    Employee employee2 =
            entityManager.find(Employee.class, id);

    System.out.println(employee1 == employee2);
}
```

Output:

```text
true
```

### 7.4 Clearing the First-Level Cache

```java
entityManager.clear();
```

After clearing, a subsequent `find()` may execute another SELECT because the entity is no longer managed by that persistence context.

**Interview point:** First-level cache is not a separate Redis or distributed cache. It is part of the persistence context maintained by JPA/Hibernate.

---

## 8. Second-Level Cache

Second-level cache is an optional cache shared across multiple persistence contexts within a SessionFactory or EntityManagerFactory.

It can reduce repeated database reads across transactions.

### 8.1 First-Level vs Second-Level Cache

| Feature | First-Level Cache | Second-Level Cache |
|---|---|---|
| Scope | Persistence context | SessionFactory / EntityManagerFactory |
| Default | Enabled | Disabled unless configured |
| Shared across transactions | No, generally | Yes |
| Configuration | Built-in | Requires configuration/provider |
| Stores | Managed entity instances | Cached entity state and related data |
| Main purpose | Avoid repeated loads in one context | Reduce repeated loads across contexts |

### 8.2 Example

Without second-level cache:

```text
Transaction 1
     |
     v
Persistence Context 1
     |
     v
Database SELECT
     |
     v
Transaction Ends

Transaction 2
     |
     v
Persistence Context 2
     |
     v
Database SELECT Again
```

With second-level cache:

```text
Transaction 1
     |
     v
Persistence Context 1
     |
     v
Database SELECT
     |
     v
Second-Level Cache Updated

Transaction 2
     |
     v
Persistence Context 2
     |
     v
Second-Level Cache Lookup
     |
     v
Cached Entity State Returned
```

### 8.3 Enabling Second-Level Cache

Example Hibernate configuration:

```properties
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
spring.jpa.properties.hibernate.cache.region.factory_class=org.hibernate.cache.jcache.internal.JCacheRegionFactory
```

A compatible JCache provider and Hibernate cache integration dependency must also be configured.

### 8.4 Entity Cache Configuration

```java
@Entity
@Cacheable
@org.hibernate.annotations.Cache(
        usage = CacheConcurrencyStrategy.READ_WRITE
)
public class Department {

    @Id
    private Long id;

    private String name;
}
```

### 8.5 Cache Concurrency Strategies

| Strategy | Usage |
|---|---|
| READ_ONLY | Data rarely or never changes |
| NONSTRICT_READ_WRITE | Infrequently updated data where temporary inconsistency is acceptable |
| READ_WRITE | Frequently read and updated data with stronger cache coordination |
| TRANSACTIONAL | Transaction-aware cache integration |

### 8.6 Query Cache

Hibernate also supports an optional query cache.

It can cache query result information, generally including entity identifiers or scalar results, depending on the query.

The query cache is distinct from the second-level entity cache and usually works best when the relevant entity data is also appropriately cached.

**Important:** Caching introduces consistency concerns. Frequently changing data, distributed transactions, and cache invalidation must be considered before enabling it.

---

## 9. Dirty Checking

Dirty checking is the mechanism through which Hibernate detects modifications to managed entities and generates UPDATE statements.

Developers generally do not need to call `save()` after modifying an already managed entity within a transaction.

### 9.1 Example

```java
@Transactional
public void updateEmployee(Long id) {

    Employee employee =
            employeeRepository.findById(id)
                    .orElseThrow();

    employee.setDepartment("Finance");

    // No save() required for this managed entity.
}
```

Hibernate detects that the entity changed and generates an UPDATE during flush.

Conceptual SQL:

```sql
UPDATE employees
SET department = 'Finance'
WHERE id = 101;
```

### 9.2 How Dirty Checking Works

1. Hibernate loads an entity.
2. The entity becomes managed.
3. Hibernate tracks its original state.
4. Application code modifies the entity.
5. During flush, Hibernate compares current state with the tracked state.
6. If changes are detected, Hibernate generates UPDATE SQL.
7. The SQL is executed within the current transaction.

### 9.3 Snapshot-Based Dirty Checking

Hibernate commonly uses snapshots or other internal tracking mechanisms to detect changes.

Conceptually:

```text
Original State
    |
    | Entity loaded
    v
Hibernate Snapshot
    |
    | Application modifies entity
    v
Current Entity State
    |
    | Flush
    v
Compare Original vs Current
    |
    v
Generate UPDATE if changed
```

### 9.4 Dirty Checking and Transaction

Dirty checking does not mean every setter immediately executes SQL.

The UPDATE is usually issued during flush, which may occur:

- Explicitly through `flush()`.
- Before transaction commit.
- Before certain queries under automatic flush behavior.

### 9.5 Performance Considerations

For large persistence contexts:

- Dirty checking can consume CPU and memory.
- Avoid loading unnecessary entities.
- Use DTO projections for read-only queries.
- Use batch processing carefully.
- Flush and clear periodically for large inserts or updates.

Example:

```java
@Transactional
public void processEmployees(List<Employee> employees) {

    int count = 0;

    for (Employee employee : employees) {

        entityManager.persist(employee);

        count++;

        if (count % 50 == 0) {
            entityManager.flush();
            entityManager.clear();
        }
    }
}
```

The actual JDBC batch size and identifier generation strategy also affect batching performance.

---

## 10. Lazy vs Eager Loading

Fetch strategy determines when related entities are loaded from the database.

JPA supports two primary fetch strategies:

- LAZY
- EAGER

### 10.1 Lazy Loading

Related data is loaded only when it is accessed, subject to provider behavior and the persistence context being available.

Example:

```java
@Entity
public class Department {

    @Id
    private Long id;

    @OneToMany(mappedBy = "department",
               fetch = FetchType.LAZY)
    private List<Employee> employees;
}
```

Loading department:

```java
Department department =
        entityManager.find(Department.class, 10L);
```

The employees collection may not be initialized immediately.

When accessed:

```java
List<Employee> employees =
        department.getEmployees();
```

Hibernate may execute another SQL query.

### 10.2 Eager Loading

Related data is required to be fetched eagerly as part of loading the entity, though the provider can choose how to fetch it.

Example:

```java
@ManyToOne(fetch = FetchType.EAGER)
private Department department;
```

EAGER does not guarantee one SQL JOIN. Hibernate may use a join or additional SELECT statements.

### 10.3 Default Fetch Strategies

| Relationship | Default Fetch Type |
|---|---|
| `@OneToOne` | EAGER |
| `@ManyToOne` | EAGER |
| `@OneToMany` | LAZY |
| `@ManyToMany` | LAZY |

### 10.4 Lazy vs Eager Comparison

| Feature | LAZY | EAGER |
|---|---|---|
| Loading | On access | Required to be loaded eagerly |
| Initial query cost | Usually lower | Can be higher |
| Additional SQL | Possible | Also possible |
| Risk | LazyInitializationException | Unnecessary data loading |
| Control | More flexible | Less flexible |

### 10.5 LazyInitializationException

This exception can occur when application code accesses an uninitialized lazy association after the persistence context has been closed.

Example:

```java
@Transactional(readOnly = true)
public Department getDepartment(Long id) {

    return departmentRepository.findById(id)
            .orElseThrow();
}
```

If the entity is returned to the controller and the controller later accesses `department.getEmployees()` after the persistence context has closed, lazy loading may fail.

Solutions:

1. Fetch required data inside the transaction.
2. Use fetch joins.
3. Use DTO projections.
4. Use EntityGraph.
5. Avoid relying on OSIV as a substitute for deliberate data fetching.

**Best practice:** Prefer LAZY loading for associations and explicitly fetch the data required by each use case. This is a design guideline, not a guarantee that every association should always be lazy.

---

## 11. N+1 Query Problem

The N+1 query problem occurs when an application executes one query to retrieve a collection of parent entities and then executes an additional query for each parent to load related data.

### 11.1 Example

Suppose we have:

- One Department.
- Multiple Employees.
- Each employee has a Department.

Query:

```java
List<Employee> employees =
        employeeRepository.findAll();
```

Then:

```java
for (Employee employee : employees) {
    System.out.println(
            employee.getDepartment().getName()
    );
}
```

Possible SQL execution:

```sql
SELECT * FROM employees;
```

Then one query for every employee's department:

```sql
SELECT * FROM departments WHERE id = 10;
SELECT * FROM departments WHERE id = 20;
SELECT * FROM departments WHERE id = 30;
SELECT * FROM departments WHERE id = 40;
```

If there are 100 employees, the application may execute:

- 1 query to retrieve employees.
- Up to 100 additional queries for departments.

Total: up to 101 queries.

The exact number can be lower because of first-level caching, repeated foreign keys, or batch fetching.

### 11.2 Why N+1 Is a Problem

- Increases database round trips.
- Increases application latency.
- Consumes database resources.
- Reduces throughput under concurrent traffic.
- Can become expensive with large collections.

### 11.3 Solution 1: Fetch Join

Use JPQL `JOIN FETCH` to retrieve related entities together.

```java
@Query("""
       SELECT e
       FROM Employee e
       JOIN FETCH e.department
       """)
List<Employee> findAllWithDepartment();
```

Conceptual SQL:

```sql
SELECT e.*, d.*
FROM employees e
JOIN departments d
    ON e.department_id = d.id;
```

### 11.4 Solution 2: EntityGraph

```java
@EntityGraph(attributePaths = {"department"})
@Query("SELECT e FROM Employee e")
List<Employee> findAllWithDepartment();
```

EntityGraph tells the provider which associations should be fetched for the query.

### 11.5 Solution 3: Batch Fetching

Hibernate can load multiple associations in a batch.

```java
@OneToMany(mappedBy = "department")
@BatchSize(size = 20)
private List<Employee> employees;
```

Or configure:

```properties
spring.jpa.properties.hibernate.default_batch_fetch_size=20
```

Batch fetching reduces the number of queries, but it does not necessarily reduce them to one.

### 11.6 Solution 4: DTO Projection

For read-only APIs, retrieve only the required fields.

```java
public record EmployeeDepartmentDTO(
        Long employeeId,
        String employeeName,
        String departmentName
) {}
```

Repository:

```java
@Query("""
       SELECT new com.example.dto.EmployeeDepartmentDTO(
           e.id,
           e.name,
           d.name
       )
       FROM Employee e
       JOIN e.department d
       """)
List<EmployeeDepartmentDTO> findEmployeeDepartmentDetails();
```

This avoids loading complete entity graphs.

### 11.7 N+1 Solution Comparison

| Approach | Advantage | Consideration |
|---|---|---|
| Fetch Join | Retrieves related data in a query | Collection pagination needs care |
| EntityGraph | Declarative fetch control | Provider decides SQL strategy |
| Batch Fetching | Reduces repeated SELECTs | May still execute multiple queries |
| DTO Projection | Loads only required data | Not intended for modifying managed entities |

**Interview point:** Always inspect generated SQL. An application can look efficient at the Java level but still execute hundreds of database queries.

---

## 12. Fetch Joins

A fetch join loads an association as part of the same query.

It is commonly used to solve N+1 query problems.

### 12.1 JPQL Fetch Join

```java
@Query("""
       SELECT e
       FROM Employee e
       JOIN FETCH e.department
       WHERE e.id = :id
       """)
Optional<Employee> findByIdWithDepartment(
        @Param("id") Long id
);
```

### 12.2 LEFT JOIN FETCH

Use `LEFT JOIN FETCH` when the relationship is optional and parent records should still be returned when the association is missing.

```java
@Query("""
       SELECT e
       FROM Employee e
       LEFT JOIN FETCH e.department
       """)
List<Employee> findAllWithOptionalDepartment();
```

### 12.3 Fetching Collections

```java
@Query("""
       SELECT DISTINCT d
       FROM Department d
       LEFT JOIN FETCH d.employees
       """)
List<Department> findAllWithEmployees();
```

`DISTINCT` helps remove duplicate root entities from the returned result when a join produces multiple rows for one department.

### 12.4 Fetch Join vs Normal Join

| Normal JOIN | JOIN FETCH |
|---|---|
| Used to filter or combine query data | Used to initialize an association |
| Does not necessarily initialize the relationship | Fetches the associated entity or collection |
| Can return projections or selected fields | Typically returns the root entity |

Example:

```java
SELECT e
FROM Employee e
JOIN e.department d
WHERE d.name = 'Engineering'
```

This filters employees based on department but does not necessarily fetch the department association.

Fetch join:

```java
SELECT e
FROM Employee e
JOIN FETCH e.department
WHERE e.department.name = 'Engineering'
```

This fetches the department association as well.

### 12.5 Fetch Join and Pagination

Be careful when using collection fetch joins with pagination.

A collection join can produce multiple database rows for a single parent entity. Applying SQL pagination to those rows may lead to incorrect or inefficient results.

For paginated parent records, consider:

1. Fetch the parent IDs using pagination.
2. Fetch the required associations for those IDs in a second query.
3. Reconstruct the result in the original page order.

Alternatively, use DTO projections designed for the required response.

---

## 13. Entity Relationships

JPA supports four major relationship types:

1. One-to-One.
2. One-to-Many.
3. Many-to-One.
4. Many-to-Many.

### 13.1 One-to-One

One entity is associated with exactly one related entity.

Example:

- One employee has one employee profile.
- One profile belongs to one employee.

```java
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToOne(
        mappedBy = "employee",
        cascade = CascadeType.ALL,
        orphanRemoval = true
    )
    private EmployeeProfile profile;
}
```

Owning side:

```java
@Entity
public class EmployeeProfile {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String address;

    @OneToOne
    @JoinColumn(name = "employee_id", unique = true)
    private Employee employee;
}
```

The owning side contains the foreign key.

### 13.2 One-to-Many

One parent entity is associated with multiple child entities.

Example:

- One department has multiple employees.

```java
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(mappedBy = "department")
    private List<Employee> employees = new ArrayList<>();
}
```

### 13.3 Many-to-One

Multiple child entities belong to one parent.

```java
@Entity
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;
}
```

The employee table contains the department foreign key.

### 13.4 Many-to-Many

Multiple entities are associated with multiple other entities.

Example:

- Employees can participate in multiple projects.
- Projects can contain multiple employees.

```java
@Entity
public class Employee {

    @Id
    private Long id;

    @ManyToMany
    @JoinTable(
        name = "employee_projects",
        joinColumns = @JoinColumn(name = "employee_id"),
        inverseJoinColumns = @JoinColumn(name = "project_id")
    )
    private Set<Project> projects = new HashSet<>();
}
```

```java
@Entity
public class Project {

    @Id
    private Long id;

    @ManyToMany(mappedBy = "projects")
    private Set<Employee> employees = new HashSet<>();
}
```

Database structure:

```text
employees
---------
id
name

projects
--------
id
name

employee_projects
-----------------
employee_id
project_id
```

### 13.5 Owning Side and Inverse Side

In bidirectional relationships, one side owns the relationship.

- Owning side defines the foreign key or join table mapping.
- Inverse side uses `mappedBy`.
- Database relationship changes are controlled by the owning side.

Example:

```java
@ManyToOne
@JoinColumn(name = "department_id")
private Department department;
```

This is the owning side.

```java
@OneToMany(mappedBy = "department")
private List<Employee> employees;
```

This is the inverse side.

### 13.6 Relationship Best Practices

- Use LAZY fetching where appropriate.
- Avoid unnecessary bidirectional relationships.
- Keep both sides synchronized in Java code.
- Avoid cascading operations without understanding their impact.
- Use a join entity when a many-to-many relationship has additional attributes.
- Avoid exposing bidirectional entities directly through JSON.
- Use DTOs to control response structure.

---

## 14. Cascade Operations

Cascade operations propagate persistence operations from a parent entity to related child entities.

JPA supports several cascade types.

### 14.1 Cascade Types

| Cascade Type | Behavior |
|---|---|
| PERSIST | Propagates persist |
| MERGE | Propagates merge |
| REMOVE | Propagates remove |
| REFRESH | Propagates refresh |
| DETACH | Propagates detach |
| ALL | Includes all cascade types |

### 14.2 Cascade PERSIST Example

```java
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(
        mappedBy = "department",
        cascade = CascadeType.PERSIST
    )
    private List<Employee> employees = new ArrayList<>();
}
```

Creating a department and employees:

```java
Department department = new Department();
department.setName("Engineering");

Employee employee = new Employee();
employee.setName("Rahul");

employee.setDepartment(department);

department.getEmployees().add(employee);

entityManager.persist(department);
```

Because of `CascadeType.PERSIST`, persisting the department also persists the associated employee.

### 14.3 CascadeType.ALL

```java
@OneToMany(
    mappedBy = "department",
    cascade = CascadeType.ALL
)
private List<Employee> employees = new ArrayList<>();
```

This propagates all supported operations.

**Warning:** `CascadeType.ALL` should not be used automatically for every relationship.

For example, deleting a department should not necessarily delete all employees if employees are business records that can be reassigned or retained.

### 14.4 Cascade vs Database Foreign Key

Cascade in JPA is an object lifecycle operation.

Database-level `ON DELETE CASCADE` is a database constraint behavior.

They are not the same.

| JPA Cascade | Database Cascade |
|---|---|
| Managed by ORM | Managed by database |
| Propagates entity operations | Propagates foreign key actions |
| Depends on entity operation and persistence context | Depends on database constraints |
| Can execute entity lifecycle callbacks | Direct database actions may bypass ORM callbacks |

---

## 15. Orphan Removal

Orphan removal automatically deletes a child entity when it is removed from its parent relationship.

It is useful for privately owned child entities.

### 15.1 Example

```java
@Entity
public class Department {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @OneToMany(
        mappedBy = "department",
        cascade = CascadeType.ALL,
        orphanRemoval = true
    )
    private List<Employee> employees = new ArrayList<>();

    public void removeEmployee(Employee employee) {
        employees.remove(employee);
        employee.setDepartment(null);
    }
}
```

When a managed employee is removed from the department's collection, Hibernate schedules it for deletion because `orphanRemoval = true`.

### 15.2 Cascade REMOVE vs Orphan Removal

| Cascade REMOVE | Orphan Removal |
|---|---|
| Deletes children when parent is removed | Deletes child when removed from parent relationship |
| Triggered by parent removal | Triggered by relationship removal |
| Used for cascading delete | Used for privately owned child lifecycle |

### 15.3 When to Use Orphan Removal

Good use cases:

- Order and order items.
- Invoice and invoice lines.
- Employee and privately owned profile details.

Avoid using it when the child entity:

- Is shared by multiple parents.
- Has an independent lifecycle.
- Must remain after the relationship is removed.

---

## 16. JPQL and Criteria API

JPA provides multiple ways to query entities.

Two important approaches are:

- JPQL (Java Persistence Query Language).
- Criteria API.

### 16.1 JPQL

JPQL is an object-oriented query language that works with entity names and Java entity attributes rather than database table and column names.

Example:

```java
@Query("""
       SELECT e
       FROM Employee e
       WHERE e.department = :department
       """)
List<Employee> findByDepartment(
        @Param("department") String department
);
```

Here:

- `Employee` is the entity name.
- `department` is a Java entity property.
- Hibernate translates JPQL into SQL.

### 16.2 JPQL with JOIN

```java
@Query("""
       SELECT e
       FROM Employee e
       JOIN e.department d
       WHERE d.name = :departmentName
       """)
List<Employee> findByDepartmentName(
        @Param("departmentName") String departmentName
);
```

### 16.3 JPQL with Aggregation

```java
@Query("""
       SELECT e.department, COUNT(e)
       FROM Employee e
       GROUP BY e.department
       """)
List<Object[]> countEmployeesByDepartment();
```

### 16.4 JPQL Update

```java
@Modifying
@Query("""
       UPDATE Employee e
       SET e.department = :department
       WHERE e.id = :id
       """)
int updateEmployeeDepartment(
        @Param("id") Long id,
        @Param("department") String department
);
```

Bulk update operations bypass normal dirty checking and entity lifecycle callbacks.

### 16.5 Criteria API

Criteria API is a programmatic way to build queries.

It is useful when query conditions are dynamic and depend on optional filters.

Example:

```java
CriteriaBuilder cb =
        entityManager.getCriteriaBuilder();

CriteriaQuery<Employee> query =
        cb.createQuery(Employee.class);

Root<Employee> employee =
        query.from(Employee.class);

query.select(employee)
     .where(
         cb.equal(
             employee.get("department"),
             "Engineering"
         )
     );

List<Employee> result =
        entityManager.createQuery(query)
                .getResultList();
```

### 16.6 Dynamic Criteria Query

```java
public List<Employee> searchEmployees(
        String department,
        String name) {

    CriteriaBuilder cb =
            entityManager.getCriteriaBuilder();

    CriteriaQuery<Employee> query =
            cb.createQuery(Employee.class);

    Root<Employee> root =
            query.from(Employee.class);

    List<Predicate> predicates = new ArrayList<>();

    if (department != null && !department.isBlank()) {
        predicates.add(
                cb.equal(root.get("department"), department)
        );
    }

    if (name != null && !name.isBlank()) {
        predicates.add(
                cb.like(
                        cb.lower(root.get("name")),
                        "%" + name.toLowerCase() + "%"
                )
        );
    }

    query.select(root)
         .where(predicates.toArray(new Predicate[0]));

    return entityManager.createQuery(query)
            .getResultList();
}
```

### JPQL vs Criteria API

| Feature | JPQL | Criteria API |
|---|---|---|
| Query style | String-based | Programmatic |
| Readability | Usually easier for fixed queries | More verbose |
| Dynamic queries | Possible but less convenient | Strong support |
| Type safety | Limited for string-based attributes | Better with static metamodel |
| Use case | Fixed and moderately complex queries | Dynamic search conditions |

---

## 17. Native SQL Queries

Native SQL queries allow developers to execute database-specific SQL directly.

They are useful when JPQL is insufficient or when database-specific functionality is needed.

### 17.1 Native Query Example

```java
@Query(
    value = """
            SELECT *
            FROM employees
            WHERE department = :department
            """,
    nativeQuery = true
)
List<Employee> findByDepartmentNative(
        @Param("department") String department
);
```

### 17.2 Native Query with Pagination

For complex native queries, especially those involving joins or grouping, provide an explicit count query when necessary.

```java
@Query(
    value = """
            SELECT *
            FROM employees
            WHERE department = :department
            """,
    countQuery = """
            SELECT COUNT(*)
            FROM employees
            WHERE department = :department
            """,
    nativeQuery = true
)
Page<Employee> findByDepartmentNative(
        @Param("department") String department,
        Pageable pageable
);
```

### 17.3 Native Query Returning Projection

```java
public interface EmployeeSummary {

    Long getId();

    String getName();

    String getEmail();
}
```

```java
@Query(
    value = """
            SELECT
                id AS id,
                name AS name,
                email AS email
            FROM employees
            WHERE department = :department
            """,
    nativeQuery = true
)
List<EmployeeSummary> findEmployeeSummary(
        @Param("department") String department
);
```

### 17.4 JPQL vs Native SQL

| Feature | JPQL | Native SQL |
|---|---|---|
| Works with | Entities and attributes | Tables and columns |
| Database independence | Generally higher | Database-specific |
| SQL control | Limited | Full SQL control |
| Complex database features | May be limited | Direct access |
| Portability | Better | Can be lower |
| Maintenance | ORM-oriented | Requires SQL expertise |

### 17.5 When to Use Native SQL

Use native SQL when:

- Complex database-specific queries are required.
- Window functions are needed.
- Common Table Expressions are needed.
- Vendor-specific functions are required.
- Query optimization requires precise SQL control.
- Existing database queries must be reused.

Avoid using native SQL for every operation because it can reduce portability and make entity mapping more complex.

---

## 18. Specifications

Spring Data JPA Specifications provide a reusable mechanism for building dynamic queries.

They are based on the JPA Criteria API.

They are especially useful when an API supports multiple optional filters.

### 18.1 Repository Configuration

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long>,
                JpaSpecificationExecutor<Employee> {
}
```

### 18.2 Specification for Department

```java
public class EmployeeSpecifications {

    public static Specification<Employee> hasDepartment(
            String department) {

        return (root, query, cb) -> {

            if (department == null || department.isBlank()) {
                return cb.conjunction();
            }

            return cb.equal(
                    root.get("department"),
                    department
            );
        };
    }
}
```

### 18.3 Specification for Name

```java
public static Specification<Employee> hasName(
        String name) {

    return (root, query, cb) -> {

        if (name == null || name.isBlank()) {
            return cb.conjunction();
        }

        return cb.like(
                cb.lower(root.get("name")),
                "%" + name.toLowerCase() + "%"
        );
    };
}
```

### 18.4 Combining Specifications

```java
Specification<Employee> specification =
        Specification
                .where(hasDepartment(department))
                .and(hasName(name));

Page<Employee> employees =
        employeeRepository.findAll(
                specification,
                pageable
        );
```

The generated query contains only the applicable conditions.

### 18.5 API Example

```http
GET /api/v1/employees?department=Engineering&name=Rahul&page=0&size=20
```

The service can build a specification from the provided filters.

### 18.6 Benefits

- Supports optional search criteria.
- Reduces duplicate repository methods.
- Supports combining conditions with AND and OR.
- Works with pagination and sorting.
- Improves maintainability of complex search APIs.

### 18.7 Specifications vs Derived Queries

| Feature | Derived Queries | Specifications |
|---|---|---|
| Simple filters | Excellent | Possible |
| Dynamic optional filters | Less flexible | Excellent |
| Reusable conditions | Limited | Strong |
| Complex combinations | Can become difficult | More manageable |
| Implementation | Method naming | Predicate composition |

---

## 19. Auditing

Auditing tracks who created or modified a record and when the operation occurred.

It is important in enterprise applications for:

- Compliance.
- Accountability.
- Troubleshooting.
- Change history.
- Security monitoring.
- Business traceability.

### 19.1 Common Auditing Fields

| Field | Purpose |
|---|---|
| `createdAt` | Creation timestamp |
| `createdBy` | User who created the record |
| `updatedAt` | Last modification timestamp |
| `updatedBy` | User who modified the record |

### 19.2 Enable JPA Auditing

```java
@Configuration
@EnableJpaAuditing
public class JpaAuditingConfig {
}
```

### 19.3 Create Auditing Base Entity

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
@Getter
@Setter
public abstract class AuditableEntity {

    @CreatedDate
    @Column(updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String updatedBy;
}
```

### 19.4 Extend Base Entity

```java
@Entity
@Table(name = "employees")
public class Employee extends AuditableEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;
}
```

Now employee records automatically receive auditing metadata when persisted or updated through the configured JPA auditing mechanism.

### 19.5 AuditorAware

To populate `createdBy` and `updatedBy`, provide an `AuditorAware` implementation.

```java
@Component
public class SpringSecurityAuditorAware
        implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {

        Authentication authentication =
                SecurityContextHolder.getContext()
                        .getAuthentication();

        if (authentication == null
                || !authentication.isAuthenticated()
                || authentication instanceof AnonymousAuthenticationToken) {

            return Optional.of("SYSTEM");
        }

        return Optional.of(authentication.getName());
    }
}
```

Register it:

```java
@Configuration
@EnableJpaAuditing(
    auditorAwareRef = "springSecurityAuditorAware"
)
public class JpaAuditingConfig {
}
```

The bean name referenced by `auditorAwareRef` must match the actual bean name.

### 19.6 Timestamp Auditing vs Full Audit History

Spring Data JPA auditing records the latest creator and modifier metadata.

It does not automatically maintain a complete historical record of every modification.

For full audit history, consider:

- Hibernate Envers.
- Dedicated audit tables.
- Application-level audit events.
- Event sourcing, where appropriate.

### 19.7 Hibernate Envers

Hibernate Envers provides entity revision history.

It can record previous entity versions and allow historical data retrieval.

Example:

```java
@Entity
@Audited
public class Employee {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String department;
}
```

Envers creates revision history tables and stores changes according to its configuration.

---

## 20. Transaction Management and Persistence

Transactions ensure that related database operations are executed as one logical unit.

Spring provides declarative transaction management using `@Transactional`.

### 20.1 Example

```java
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public void transfer(
            Long fromId,
            Long toId,
            BigDecimal amount) {

        Account from = accountRepository.findById(fromId)
                .orElseThrow();

        Account to = accountRepository.findById(toId)
                .orElseThrow();

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));
    }
}
```

Both changes participate in the same transaction.

### 20.2 ACID Properties

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or fail together |
| Consistency | Transaction preserves defined data constraints |
| Isolation | Concurrent transactions are controlled |
| Durability | Committed changes persist |

### 20.3 Transaction Propagation

| Propagation | Behavior |
|---|---|
| REQUIRED | Join existing transaction or create one |
| REQUIRES_NEW | Suspend existing transaction and create a new one |
| SUPPORTS | Join existing transaction if available |
| MANDATORY | Require an existing transaction |
| NOT_SUPPORTED | Execute without a transaction, suspending existing one |
| NEVER | Fail if a transaction exists |
| NESTED | Execute within a nested transaction when supported |

### 20.4 Read-Only Transactions

```java
@Transactional(readOnly = true)
public Employee getEmployee(Long id) {
    return employeeRepository.findById(id)
            .orElseThrow();
}
```

Read-only transactions communicate intent and may allow optimizations depending on the transaction manager and persistence provider.

They are not a universal guarantee that writes will be rejected.

### 20.5 Rollback Rules

By default, Spring rolls back on unchecked exceptions (`RuntimeException` and `Error`), but not on checked exceptions.

Example:

```java
@Transactional(rollbackFor = Exception.class)
public void processPayment() throws Exception {
    // Business operations
}
```

### 20.6 Important @Transactional Considerations

- Spring commonly implements transaction management through AOP proxies.
- Self-invocation can bypass proxy-based transaction interception.
- Transaction boundaries should generally be placed at service-layer methods.
- Avoid holding database transactions open during slow external API calls.
- Be careful with lazy loading outside transaction boundaries.
- Understand propagation and isolation before designing complex workflows.

---

## 21. Performance Optimization in Spring Data JPA

Database performance is a critical part of enterprise application development.

### 21.1 Avoid N+1 Queries

Use:

- Fetch joins.
- EntityGraph.
- Batch fetching.
- DTO projections.

### 21.2 Use Pagination

Avoid loading huge collections:

```java
Pageable pageable =
        PageRequest.of(0, 50, Sort.by("id").ascending());

Page<Employee> employees =
        employeeRepository.findAll(pageable);
```

### 21.3 Use DTO Projections

Instead of loading complete entities, retrieve only required columns.

```java
public interface EmployeeProjection {

    Long getId();

    String getName();
}
```

```java
List<EmployeeProjection> findByDepartment(
        String department
);
```

### 21.4 JDBC Batch Processing

Hibernate can batch INSERT and UPDATE statements.

Example configuration:

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

The actual batch behavior depends on the JDBC driver, database, identifier generation strategy, and Hibernate configuration.

### 21.5 Avoid Unnecessary Flushing

Calling `flush()` after every entity operation can reduce batching efficiency.

Flush at appropriate boundaries, especially in bulk processing.

### 21.6 Database Indexing

Index frequently queried columns.

Example:

```sql
CREATE INDEX idx_employee_email
ON employees(email);
```

Composite indexes may help queries involving multiple columns.

```sql
CREATE INDEX idx_employee_department_status
ON employees(department, status);
```

Index selection should be based on actual query patterns and query plans.

### 21.7 Monitor Generated SQL

Enable SQL logging in development:

```properties
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
logging.level.org.hibernate.SQL=DEBUG
```

For bind parameter logging, Hibernate 6 uses:

```properties
logging.level.org.hibernate.orm.jdbc.bind=TRACE
```

Use bind parameter logging carefully because it may expose sensitive information.

---

## 22. Common Persistence Problems and Solutions

| Problem | Cause | Solution |
|---|---|---|
| N+1 queries | Repeated association loading | Fetch join, EntityGraph, batch fetching |
| LazyInitializationException | Lazy association accessed after persistence context closes | Fetch required data within transaction or use DTOs |
| Duplicate INSERT | Incorrect entity state or repeated request processing | Understand persist/merge and add database constraints |
| Stale entity state | Bulk SQL updates bypass persistence context synchronization | Clear or refresh persistence context |
| Slow bulk inserts | Individual database round trips | JDBC batching and controlled flush/clear |
| Unexpected UPDATE | Dirty checking detects modifications | Review managed entity changes |
| Excessive memory use | Large persistence context | Batch processing and periodic clear |
| Slow query | Missing indexes or inefficient joins | Analyze execution plan and optimize SQL |
| Circular JSON serialization | Bidirectional entity relationships | DTO mapping or controlled serialization |
| Unexpected cascade deletion | Incorrect cascade configuration | Review ownership and cascade semantics |
| Duplicate business records | Application-only uniqueness checks | Enforce database unique constraints |

---

## 23. Frequently Asked Interview Questions

### Q1. What is Spring Data JPA?

Spring Data JPA is a Spring abstraction that simplifies database access through repository interfaces, derived query methods, JPQL, native SQL, pagination, sorting, and Specifications.

### Q2. What is the difference between JPA and Hibernate?

JPA is a persistence specification. Hibernate is an ORM framework that implements the JPA specification and provides additional functionality.

### Q3. What is the difference between Hibernate Session and EntityManager?

EntityManager is the standard JPA interface for persistence operations. Hibernate Session is Hibernate's native API and provides additional Hibernate-specific functionality.

### Q4. What is a persistence context?

A persistence context is a collection of managed entities associated with an EntityManager. It maintains entity identity, tracks changes, and provides first-level caching.

### Q5. What are the four entity states?

- Transient.
- Managed.
- Detached.
- Removed.

### Q6. What is the difference between persist() and merge()?

`persist()` makes a new entity managed.

`merge()` copies the state of an existing detached entity into a managed instance and returns that managed instance.

### Q7. What is the first-level cache?

It is the persistence-context cache maintained by an EntityManager or Hibernate Session. It is enabled by default and scoped to that persistence context.

### Q8. What is the second-level cache?

It is an optional shared cache associated with the SessionFactory or EntityManagerFactory that can be used across multiple persistence contexts.

### Q9. What is dirty checking?

Dirty checking is Hibernate's mechanism for detecting changes to managed entities and generating UPDATE statements during flush.

### Q10. What is the difference between flush() and commit()?

Flush synchronizes persistence-context changes with the database. Commit completes the transaction. A flushed transaction can still be rolled back.

### Q11. What is the difference between lazy and eager loading?

Lazy loading initializes an association when accessed, while eager loading requires the association to be loaded as part of entity loading. Eager does not necessarily mean one SQL JOIN.

### Q12. What is the N+1 query problem?

It occurs when one query loads parent entities and additional queries are executed for each parent to retrieve related entities.

### Q13. How do you solve N+1?

Use fetch joins, EntityGraph, batch fetching, or DTO projections depending on the use case.

### Q14. What is the difference between JOIN and JOIN FETCH?

JOIN combines entities for query conditions and results. JOIN FETCH additionally initializes the specified association as part of loading the root entity.

### Q15. What is the owning side of a relationship?

The owning side controls the database relationship mapping, typically through the foreign key or join table. The inverse side uses `mappedBy`.

### Q16. What is the difference between CascadeType.ALL and orphanRemoval?

CascadeType.ALL propagates all supported persistence operations from parent to child. Orphan removal deletes a child when it is removed from a privately owned parent relationship.

### Q17. What is JPQL?

JPQL is an object-oriented query language that works with entity names and Java attributes rather than database table and column names.

### Q18. What is the difference between JPQL and native SQL?

JPQL works with entities and is generally database-independent. Native SQL executes database SQL directly and provides greater control over database-specific features.

### Q19. What are JPA Specifications?

Specifications are reusable predicates used to build dynamic queries through the Criteria API.

### Q20. What is Spring Data JPA auditing?

It automatically captures metadata such as creation time, modification time, creator, and last modifier using annotations such as `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, and `@LastModifiedBy`.

### Q21. Does save() always execute an INSERT or UPDATE immediately?

No. `save()` delegates to persistence operations such as persist or merge. SQL execution can be delayed until flush or transaction commit.

### Q22. Why should we avoid returning JPA entities directly from REST APIs?

It can expose internal or sensitive fields, trigger lazy-loading problems, cause circular serialization, and tightly couple API contracts to persistence models.

### Q23. Why is @Transactional generally placed in the service layer?

The service layer represents business operations that often involve multiple repository calls. A transaction at this level helps maintain consistency across those operations.

### Q24. What happens when a bulk JPQL update is executed?

It directly updates matching database rows and bypasses normal entity dirty checking. Managed entities already in the persistence context may become stale.

### Q25. How do you optimize a high-volume Spring Data JPA application?

Use pagination, projections, indexes, fetch planning, batch processing, controlled persistence contexts, query optimization, caching where appropriate, and database monitoring.

---

## 24. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| JPA | Persistence specification |
| Hibernate | ORM implementation |
| Spring Data JPA | Repository abstraction |
| EntityManager | JPA persistence interface |
| Session | Hibernate persistence interface |
| SessionFactory | Creates Hibernate Sessions |
| Persistence Context | Tracks managed entities |
| Transient | Not managed |
| Managed | Associated with persistence context |
| Detached | No longer managed |
| Removed | Scheduled for deletion |
| persist() | Makes new entity managed |
| merge() | Copies state into managed instance |
| remove() | Schedules deletion |
| detach() | Detaches one entity |
| clear() | Detaches all entities |
| refresh() | Reloads entity state |
| flush() | Synchronizes changes with database |
| First-Level Cache | Persistence-context cache |
| Second-Level Cache | Shared optional cache |
| Dirty Checking | Detects managed entity modifications |
| LAZY | Load association on access |
| EAGER | Association must be loaded eagerly |
| N+1 | One parent query plus repeated association queries |
| JOIN FETCH | Loads association with root entity |
| EntityGraph | Defines fetch plan |
| Cascade | Propagates entity operations |
| Orphan Removal | Deletes removed child association |
| JPQL | Query language for entities |
| Criteria API | Programmatic query construction |
| Native SQL | Direct database SQL |
| Specification | Reusable dynamic query predicate |
| Auditing | Tracks creator and modification metadata |
| `@Transactional` | Defines transaction boundary |

### Important JPA and Hibernate Annotations

| Annotation | Purpose |
|---|---|
| `@Entity` | Defines persistent entity |
| `@Table` | Maps entity to database table |
| `@Id` | Defines primary key |
| `@GeneratedValue` | Configures identifier generation |
| `@Column` | Configures column mapping |
| `@JoinColumn` | Defines foreign key column |
| `@OneToOne` | One-to-one relationship |
| `@OneToMany` | One-to-many relationship |
| `@ManyToOne` | Many-to-one relationship |
| `@ManyToMany` | Many-to-many relationship |
| `@JoinTable` | Defines join table |
| `@MappedSuperclass` | Shares mapped fields with entity subclasses |
| `@Transient` | Excludes a field from persistence |
| `@Version` | Enables optimistic locking |
| `@Enumerated` | Maps enum values |
| `@Embedded` | Maps embeddable value object |
| `@Embeddable` | Defines embeddable class |
| `@CreatedDate` | Records creation timestamp |
| `@LastModifiedDate` | Records modification timestamp |
| `@CreatedBy` | Records creator |
| `@LastModifiedBy` | Records last modifier |
| `@EntityGraph` | Specifies association fetch plan |
| `@Query` | Defines repository query |
| `@Modifying` | Marks modifying query |
| `@Transactional` | Defines transaction boundary |

### Final Interview Takeaways

For an SDE-2 Java Full Stack interview, focus especially on:

1. Difference between JPA, Hibernate, and Spring Data JPA.
2. Hibernate Session, EntityManager, and persistence context internals.
3. Entity lifecycle and differences between persist, merge, detach, and remove.
4. First-level vs second-level caching.
5. Dirty checking and flush vs commit.
6. Lazy vs eager loading and LazyInitializationException.
7. N+1 query problem and practical solutions.
8. Fetch joins, EntityGraph, and pagination limitations.
9. Owning side, cascade operations, and orphan removal.
10. JPQL, Criteria API, native queries, and Specifications.
11. Transaction management and rollback behavior.
12. Auditing, query optimization, and JDBC batch processing.

**Real-world design principle:** In enterprise applications, do not focus only on writing repository methods. Understand the SQL Hibernate generates, the lifecycle of managed entities, transaction boundaries, fetching strategy, database indexes, and the actual number of database round trips. These factors determine whether a Spring Data JPA application performs well under production traffic.


# 4.5 Spring Transaction Management

## 1. Introduction to Transaction Management

Transaction management ensures that a group of database operations executes as a single logical unit of work.

A transaction either:
- Commits all its operations successfully.
- Rolls back its operations when a failure occurs.

For example, consider a banking application transferring ₹5,000 from Account A to Account B.

The transaction must perform two operations:

1. Deduct ₹5,000 from Account A.
2. Add ₹5,000 to Account B.

Both operations must succeed together. If the credit operation fails, the debit operation must be rolled back.

Without transaction management, the application could deduct money from one account without crediting the other.

Spring provides declarative transaction management through `@Transactional` and programmatic transaction management through `TransactionTemplate` and `PlatformTransactionManager`.

---

## 2. ACID Properties

ACID represents four fundamental properties of database transactions.

### 2.1 Atomicity

Atomicity means all operations within a transaction succeed together or fail together.

Example:

```java
@Transactional
public void transferMoney(
        Long fromAccountId,
        Long toAccountId,
        BigDecimal amount) {

    Account from = accountRepository.findById(fromAccountId)
            .orElseThrow();

    Account to = accountRepository.findById(toAccountId)
            .orElseThrow();

    from.setBalance(from.getBalance().subtract(amount));
    to.setBalance(to.getBalance().add(amount));

    accountRepository.save(from);
    accountRepository.save(to);
}
```

If an exception causes rollback, both account updates are rolled back.

### 2.2 Consistency

Consistency ensures that a transaction moves the database from one valid state to another valid state.

Example:

- Account balance cannot become negative if the business rule prohibits it.
- An order must reference an existing customer.
- A product quantity cannot violate inventory constraints.

Consistency is maintained through:
- Database constraints.
- Foreign keys.
- Unique constraints.
- Application-level business validations.
- Transactional operations.

### 2.3 Isolation

Isolation ensures that concurrent transactions do not interfere with each other in ways prohibited by the configured isolation level.

Example:

Two users attempt to purchase the last available product simultaneously.

Without appropriate concurrency control, both requests might read stock as `1` and complete a purchase, resulting in overselling.

Isolation levels and locking mechanisms help prevent such problems.

### 2.4 Durability

Durability means committed transaction changes survive system failures, subject to the database's durability guarantees and configuration.

Example:

After a payment transaction commits successfully, the payment record should remain persisted even if the application server restarts.

### ACID Summary

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or fail together |
| Consistency | Database remains in a valid state |
| Isolation | Concurrent transactions are controlled |
| Durability | Committed changes are persisted |

---

## 3. Spring Transaction Management Architecture

Spring supports transaction management through a transaction abstraction.

Important components:

| Component | Responsibility |
|---|---|
| `@Transactional` | Declares transactional behavior |
| `TransactionManager` | Common transaction manager abstraction |
| `PlatformTransactionManager` | Imperative transaction management interface |
| `JpaTransactionManager` | Manages JPA transactions |
| `DataSourceTransactionManager` | Manages JDBC transactions |
| `TransactionTemplate` | Provides programmatic transaction management |
| `TransactionSynchronizationManager` | Manages transaction-bound resources and synchronization |
| `TransactionInterceptor` | Applies transactional behavior through Spring AOP |

### How `@Transactional` works

Spring generally implements declarative transaction management using AOP proxies.

Execution flow:

```text
Client
   |
   v
Spring Transaction Proxy
   |
   v
TransactionInterceptor
   |
   v
Begin Transaction
   |
   v
Target Service Method
   |
   +---- Database Operations
   |
   v
Method Execution Result
   |
   +---- Success ----> Commit Transaction
   |
   +---- Failure ----> Rollback Transaction
   |
   v
Return Result / Propagate Exception
```

The transaction interceptor obtains a transaction from the configured transaction manager, invokes the target method, and commits or rolls back based on the outcome and rollback rules.

Important points:

- Spring transactions are usually thread-bound in imperative applications.
- The transaction manager coordinates the database transaction.
- The database performs the actual commit or rollback.
- A Spring proxy intercepts method calls to apply declarative transaction behavior.

---

## 4. @Transactional

`@Transactional` is a Spring annotation used to define transaction boundaries around methods or classes.

It can be applied to:
- Service methods.
- Service classes.
- Repository methods, although service-layer boundaries are generally preferred for business operations.

### 4.1 Basic Example

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final PaymentRepository paymentRepository;

    @Transactional
    public void placeOrder(Order order, Payment payment) {

        orderRepository.save(order);

        paymentRepository.save(payment);
    }
}
```

Both database operations participate in the same transaction when they use the same transaction manager and compatible transaction configuration.

If an eligible exception occurs, both operations are rolled back.

### 4.2 Method-Level Annotation

```java
@Service
public class OrderService {

    @Transactional
    public void createOrder() {
        // Transactional operation
    }

    public void fetchOrders() {
        // No transaction declared here
    }
}
```

### 4.3 Class-Level Annotation

```java
@Service
@Transactional
public class OrderService {

    public void createOrder() {
        // Transactional
    }

    public void updateOrder() {
        // Transactional
    }
}
```

A class-level annotation provides default transactional settings for eligible methods.

A method-level annotation overrides the class-level settings for that method.

### 4.4 Common Attributes

```java
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    timeout = 30,
    readOnly = false,
    rollbackFor = Exception.class
)
public void processOrder() {
    // Business logic
}
```

| Attribute | Purpose |
|---|---|
| `propagation` | Defines how the method joins or creates a transaction |
| `isolation` | Controls transaction isolation |
| `timeout` | Defines the transaction timeout |
| `readOnly` | Declares a read-only transaction hint |
| `rollbackFor` | Specifies exceptions that trigger rollback |
| `noRollbackFor` | Specifies exceptions that should not trigger rollback |

### 4.5 Important Proxy Limitation: Self-Invocation

Spring's default proxy-based transaction management intercepts calls that pass through the proxy.

Consider:

```java
@Service
public class OrderService {

    public void processOrder() {
        saveOrder();
    }

    @Transactional
    public void saveOrder() {
        // Database operation
    }
}
```

Calling `saveOrder()` from `processOrder()` uses `this.saveOrder()` internally.

The call does not pass through the Spring proxy, so the `@Transactional` annotation on `saveOrder()` is not applied independently.

Possible solutions:

- Move the transactional method into another Spring-managed service.
- Invoke the method through an injected proxy when appropriate.
- Use AspectJ-based transaction weaving when its additional complexity is justified.

**Interview point:** `@Transactional` is not simply a database annotation. It relies on Spring transaction infrastructure, commonly implemented using AOP proxies.

---

## 5. Transaction Boundaries

A transaction boundary defines where a transaction starts and where it finishes.

In a typical Spring Boot application, transaction boundaries are placed at the service layer because service methods represent business operations.

### Example

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final InventoryRepository inventoryRepository;

    @Transactional
    public void placeOrder(Order order) {

        inventoryRepository.reduceStock(
                order.getProductId(),
                order.getQuantity()
        );

        orderRepository.save(order);
    }
}
```

The complete business operation is handled within one transaction.

### Recommended Transaction Boundary

```text
Controller
    |
    v
Service Layer
    |
    |---- Begin Transaction
    |
    |---- Validate Business Rules
    |
    |---- Update Inventory
    |
    |---- Save Order
    |
    |---- Save Payment Record
    |
    |---- Commit / Rollback
    |
    v
Repository Layer
    |
    v
Database
```

### Best Practices

- Define transaction boundaries around complete business operations.
- Keep transactions as short as possible.
- Avoid unnecessary network calls inside database transactions.
- Avoid long-running operations inside transactions.
- Avoid user interaction while a transaction remains open.
- Do not assume multiple databases automatically share one transaction.

**Example of a poor design:**

```java
@Transactional
public void placeOrder(Order order) {

    orderRepository.save(order);

    // External HTTP call while database transaction is open
    paymentClient.processPayment(order);

    inventoryRepository.reduceStock(order.getProductId());
}
```

The external API call may take several seconds or fail. Meanwhile, database locks and connections may remain occupied.

A better design uses a short database transaction and handles external communication through an appropriate distributed workflow.

---

## 6. Transaction Propagation Types

Transaction propagation defines how a transactional method behaves when another transaction already exists.

Spring provides several propagation types through `Propagation`.

### 6.1 REQUIRED

```java
@Transactional(propagation = Propagation.REQUIRED)
public void processOrder() {
}
```

Behavior:

- If a transaction already exists, join it.
- If no transaction exists, create a new one.

This is the default propagation behavior.

Example:

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final PaymentService paymentService;

    @Transactional
    public void placeOrder() {

        // Transaction T1 starts

        paymentService.processPayment();

        // processPayment joins T1
    }
}
```

```java
@Service
public class PaymentService {

    @Transactional(propagation = Propagation.REQUIRED)
    public void processPayment() {
        // Participates in T1
    }
}
```

Both methods participate in the same physical transaction when managed by the same transaction manager.

### 6.2 REQUIRES_NEW

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void saveAuditLog() {
}
```

Behavior:

- Always starts an independent physical transaction.
- Suspends the existing transaction if one exists.
- Commits or rolls back independently.

Example:

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final AuditService auditService;

    @Transactional
    public void placeOrder() {

        // Main transaction T1

        auditService.saveAuditLog();

        // T1 continues
    }
}
```

```java
@Service
public class AuditService {

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveAuditLog() {
        // Independent transaction T2
    }
}
```

Execution:

```text
Start T1
   |
   v
Call Audit Service
   |
   v
Suspend T1
   |
   v
Start T2
   |
   v
Commit T2
   |
   v
Resume T1
   |
   v
Commit / Rollback T1
```

If T1 later rolls back, T2 can remain committed.

Important considerations:

- The independent transaction may require an additional database connection.
- Connection pool capacity must be considered.
- If the outer transaction holds a connection while the inner transaction requests another, insufficient pool capacity can cause connection starvation or deadlock-like waiting.
- `REQUIRES_NEW` should not be used casually to solve every rollback problem.

### 6.3 NESTED

```java
@Transactional(propagation = Propagation.NESTED)
public void updateInventory() {
}
```

Behavior:

- If an existing transaction exists, creates a nested transaction using a savepoint when supported.
- If no transaction exists, behaves similarly to `REQUIRED`.
- A nested rollback can roll back to the savepoint without necessarily rolling back the entire outer transaction.

Example:

```text
Outer Transaction T1
   |
   v
Savepoint S1
   |
   v
Nested Operation
   |
   +---- Failure ----> Rollback to S1
   |
   v
Outer Transaction Continues
   |
   v
Commit T1
```

Important:

- Support depends on the transaction manager and underlying resource.
- JDBC savepoints are commonly used.
- JPA providers and transaction managers may have limitations.
- It is not equivalent to `REQUIRES_NEW`.

### 6.4 SUPPORTS

```java
@Transactional(propagation = Propagation.SUPPORTS)
public void readOrder() {
}
```

Behavior:

- Joins an existing transaction if one exists.
- Executes without a transaction if none exists.

Useful for operations that can participate in an existing transaction but do not require one independently.

### 6.5 NOT_SUPPORTED

```java
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public void generateReport() {
}
```

Behavior:

- Executes without a transaction.
- Suspends an existing transaction if one exists.

Useful for operations that should not hold database transaction resources during long-running work.

### 6.6 MANDATORY

```java
@Transactional(propagation = Propagation.MANDATORY)
public void updateAccount() {
}
```

Behavior:

- Requires an existing transaction.
- Throws an exception if no transaction exists.

Useful when a method must only be called as part of a larger transactional operation.

### 6.7 NEVER

```java
@Transactional(propagation = Propagation.NEVER)
public void executeExternalOperation() {
}
```

Behavior:

- Must execute without an existing transaction.
- Throws an exception if a transaction already exists.

### Propagation Comparison

| Propagation | Existing Transaction | No Existing Transaction |
|---|---|---|
| REQUIRED | Joins existing | Creates new |
| REQUIRES_NEW | Suspends existing and creates new | Creates new |
| NESTED | Creates savepoint-based nested scope when supported | Creates new |
| SUPPORTS | Joins existing | Executes without transaction |
| NOT_SUPPORTED | Suspends existing | Executes without transaction |
| MANDATORY | Joins existing | Throws exception |
| NEVER | Throws exception | Executes without transaction |

**Most commonly used:**

- `REQUIRED`: Default for most business operations.
- `REQUIRES_NEW`: Independent operations such as certain audit or notification records.
- `NESTED`: Savepoint-based partial rollback where supported.

---

## 7. Transaction Isolation Levels

Isolation levels control how concurrent transactions interact with each other's data.

Spring provides isolation levels through `Isolation`.

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void processPayment() {
}
```

The actual behavior depends on the database engine and its implementation.

### 7.1 Common Concurrency Problems

#### Dirty Read

A transaction reads uncommitted data written by another transaction.

Example:

```text
Transaction T1:
Update account balance = 500
(Not committed)

Transaction T2:
Reads balance = 500

Transaction T1:
ROLLBACK
```

T2 read a value that was never committed.

#### Non-Repeatable Read

A transaction reads the same row twice and gets different values because another transaction committed an update between the reads.

```text
T1: Read balance = 1000

T2: Update balance = 800
T2: COMMIT

T1: Read balance = 800
```

The same row returned different values within T1.

#### Phantom Read

A transaction executes the same range query twice and sees additional or missing rows because another transaction inserted or deleted matching records.

```text
T1: SELECT * FROM orders WHERE amount > 1000
    Returns 5 rows

T2: INSERT a matching order
T2: COMMIT

T1: Execute the same query
    Returns 6 rows
```

#### Lost Update

Two transactions read the same value and independently update it. One update overwrites the other.

```text
Initial balance = 1000

T1 reads 1000
T2 reads 1000

T1 calculates 1000 - 100 = 900
T2 calculates 1000 - 200 = 800

T1 writes 900
T2 writes 800

Final balance = 800
```

The update from T1 is lost.

Optimistic locking, pessimistic locking, atomic SQL updates, or suitable isolation strategies can prevent this.

### 7.2 Isolation Levels

#### READ_UNCOMMITTED

```java
@Transactional(isolation = Isolation.READ_UNCOMMITTED)
public void readData() {
}
```

Characteristics:

- Allows dirty reads.
- Non-repeatable reads may occur.
- Phantom reads may occur.
- Offers relatively weak isolation.

#### READ_COMMITTED

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void readData() {
}
```

Characteristics:

- Prevents dirty reads.
- Non-repeatable reads may occur.
- Phantom reads may occur.

This is a common default in databases such as PostgreSQL and Oracle.

#### REPEATABLE_READ

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void readData() {
}
```

Characteristics:

- Prevents dirty reads.
- Prevents non-repeatable reads.
- Phantom behavior depends on the database implementation and isolation model.

For example, InnoDB in MySQL uses MVCC and next-key locking for many repeatable-read operations.

#### SERIALIZABLE

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void processCriticalOperation() {
}
```

Characteristics:

- Provides the strongest standard isolation level.
- Transactions behave as though executed in a serial order.
- May cause blocking, transaction retries, or serialization failures.
- Can reduce throughput under high concurrency.

### Isolation Comparison

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| READ_UNCOMMITTED | Possible | Possible | Possible |
| READ_COMMITTED | Prevented | Possible | Possible |
| REPEATABLE_READ | Prevented | Prevented | Database-dependent |
| SERIALIZABLE | Prevented | Prevented | Prevented |

### Important Notes

- Database implementations can differ from the simplified SQL isolation model.
- PostgreSQL implements `READ UNCOMMITTED` as `READ COMMITTED`.
- MySQL InnoDB commonly defaults to `REPEATABLE READ`.
- Spring's `@Transactional` isolation setting does not necessarily change an already-existing transaction's isolation level.
- Isolation settings are most meaningful when starting a new transaction.

**Interview point:** Higher isolation can improve consistency but may reduce concurrency and throughput.

---

## 8. Rollback Rules

Spring determines whether a transaction should roll back based on the exception and configured rollback rules.

### 8.1 Default Rollback Behavior

By default, Spring rolls back transactions for:

- `RuntimeException`
- `Error`

By default, Spring does not automatically roll back for checked exceptions.

Example:

```java
@Transactional
public void createOrder() throws IOException {

    orderRepository.save(new Order());

    throw new IOException("File processing failed");
}
```

By default, the checked `IOException` does not trigger rollback. If it escapes the transactional method, Spring normally commits the transaction unless another rollback rule applies.

### 8.2 rollbackFor

Use `rollbackFor` to roll back for checked exceptions.

```java
@Transactional(rollbackFor = Exception.class)
public void createOrder() throws Exception {

    orderRepository.save(new Order());

    throw new Exception("Order processing failed");
}
```

This configuration requests rollback for exceptions matching `Exception` and its subclasses.

### 8.3 noRollbackFor

Use `noRollbackFor` when a particular exception should not trigger rollback.

```java
@Transactional(noRollbackFor = BusinessWarningException.class)
public void processOrder() {

    orderRepository.save(new Order());

    throw new BusinessWarningException(
            "Order saved with warning"
    );
}
```

The transaction is not rolled back solely because of this exception. If it escapes the method, it may still propagate to the caller after the transaction completes.

### 8.4 Rollback-Only Scenario

A transaction may be marked rollback-only even when an exception is caught.

```java
@Transactional
public void processOrder() {

    try {
        paymentService.processPayment();
    } catch (RuntimeException ex) {
        log.error("Payment failed", ex);
    }

    orderRepository.save(new Order());
}
```

If `paymentService` participates in the same transaction and its transactional interceptor marks the shared transaction rollback-only, catching the exception does not clear that status.

The outer method may finish normally, but commit can fail with `UnexpectedRollbackException`.

### 8.5 Programmatic Rollback

```java
@Service
public class OrderService {

    public void processOrder() {

        TransactionStatus status =
                transactionManager.getTransaction(
                        new DefaultTransactionDefinition()
                );

        try {
            // Database operations

            transactionManager.commit(status);

        } catch (Exception ex) {

            transactionManager.rollback(status);

            throw ex;
        }
    }
}
```

For ordinary programmatic transaction management, `TransactionTemplate` is usually cleaner.

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final TransactionTemplate transactionTemplate;

    public void processOrder() {

        transactionTemplate.execute(status -> {

            // Database operations

            return null;
        });
    }
}
```

The callback's normal completion commits the transaction. An exception causes rollback according to the transaction infrastructure's rules, and explicit rollback-only marking is also possible.

---

## 9. Read-Only Transactions

A read-only transaction declares that the transaction is intended for reading rather than modifying data.

Example:

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;

    @Transactional(readOnly = true)
    public List<Order> getOrders() {
        return orderRepository.findAll();
    }
}
```

### Benefits

Depending on the database, transaction manager, and ORM provider, read-only transactions may:

- Reduce unnecessary persistence-context work.
- Allow Hibernate to use a read-only or manual-flush-oriented mode.
- Communicate read-only intent to the JDBC connection or database.
- Help optimize database access.

### Important Considerations

`readOnly = true` is generally a hint, not a universal guarantee that writes are impossible.

Behavior depends on the configured infrastructure.

For example:

```java
@Transactional(readOnly = true)
public void updateOrder() {

    Order order = orderRepository.findById(1L)
            .orElseThrow();

    order.setStatus("COMPLETED");
}
```

Do not rely on `readOnly = true` as a security or data-integrity mechanism. Enforce write restrictions through database permissions and application design.

### Recommended Usage

```java
@Transactional(readOnly = true)
public Order getOrder(Long id) {
    return orderRepository.findById(id).orElseThrow();
}
```

```java
@Transactional
public void updateOrder(Long id) {

    Order order = orderRepository.findById(id).orElseThrow();

    order.setStatus("COMPLETED");
}
```

Use read-only transactions for query-oriented service methods and regular transactions for operations that modify data.

---

## 10. Optimistic Locking

Optimistic locking assumes that concurrent conflicts are relatively uncommon.

It allows multiple transactions to read the same entity but checks whether another transaction modified it before an update is committed.

JPA supports optimistic locking using `@Version`.

### 10.1 Entity Example

```java
@Entity
@Table(name = "products")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private Integer quantity;

    @Version
    private Long version;
}
```

The `@Version` field is managed by the JPA provider.

### 10.2 How It Works

Assume a product has:

```text
Product ID = 101
Quantity = 10
Version = 1
```

Two users read the product simultaneously.

```text
Transaction T1:
Reads quantity = 10, version = 1

Transaction T2:
Reads quantity = 10, version = 1

T1:
Updates quantity = 9
Version becomes 2
COMMIT

T2:
Attempts update using version = 1
```

Conceptually, the generated SQL resembles:

```sql
UPDATE products
SET quantity = 8,
    version = 2
WHERE id = 101
  AND version = 1;
```

Because the current version is already `2`, the update affects zero rows.

The persistence provider detects the version conflict and raises an optimistic locking exception, commonly `OptimisticLockException` or a Spring-translated exception such as `ObjectOptimisticLockingFailureException`.

### 10.3 Handling Optimistic Locking Failure

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository productRepository;

    @Transactional
    public void updateQuantity(Long id, int quantity) {

        Product product = productRepository.findById(id)
                .orElseThrow();

        product.setQuantity(quantity);
    }
}
```

The conflict is detected during the flush or commit, depending on when the SQL update executes.

A retry should generally happen in a new transaction after reloading the latest state and re-evaluating the business operation.

### Advantages

- No long-held database locks during ordinary reads.
- Good performance when conflicts are uncommon.
- Suitable for read-heavy applications.
- Works well for many CRUD operations.

### Disadvantages

- Concurrent updates can fail.
- Applications need conflict handling or retry logic.
- High-contention records may cause repeated retries.

### Suitable Use Cases

- Product catalog updates.
- User profile management.
- Document editing.
- Inventory updates with relatively low contention.
- Configuration management.

---

## 11. Pessimistic Locking

Pessimistic locking assumes that conflicts are likely and locks database rows to prevent conflicting operations.

JPA supports pessimistic locking through `@Lock`.

### 11.1 Repository Example

```java
@Repository
public interface AccountRepository
        extends JpaRepository<Account, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT a FROM Account a WHERE a.id = :id")
    Optional<Account> findByIdForUpdate(@Param("id") Long id);
}
```

### 11.2 Service Example

```java
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public void withdraw(Long accountId, BigDecimal amount) {

        Account account = accountRepository
                .findByIdForUpdate(accountId)
                .orElseThrow();

        if (account.getBalance().compareTo(amount) < 0) {
            throw new IllegalStateException(
                    "Insufficient balance"
            );
        }

        account.setBalance(
                account.getBalance().subtract(amount)
        );
    }
}
```

### 11.3 Lock Modes

| Lock Mode | Purpose |
|---|---|
| `PESSIMISTIC_READ` | Requests a shared/read lock where supported |
| `PESSIMISTIC_WRITE` | Requests an exclusive/write lock |
| `PESSIMISTIC_FORCE_INCREMENT` | Requests a write lock and increments the version of a versioned entity |

Exact lock behavior depends on the database and JPA provider.

### How It Works

```text
Transaction T1:
   |
   v
SELECT ... FOR UPDATE
   |
   v
Acquire row lock
   |
   v
Update account
   |
   v
Commit
   |
   v
Release lock

Transaction T2:
   |
   v
Attempts conflicting update
   |
   v
Waits for T1 or fails due to timeout/deadlock
```

### Advantages

- Prevents certain concurrent modification conflicts.
- Useful for highly contested records.
- Makes critical read-modify-write operations easier to coordinate.

### Disadvantages

- Can reduce throughput.
- Can increase lock contention.
- May cause deadlocks.
- Transactions may block while waiting for locks.
- Requires careful timeout and transaction-duration management.

### Suitable Use Cases

- High-contention inventory records.
- Financial account operations.
- Seat reservation.
- Critical resource allocation.

### Optimistic vs Pessimistic Locking

| Feature | Optimistic Locking | Pessimistic Locking |
|---|---|---|
| Strategy | Detect conflicts at update time | Lock resources to prevent conflicts |
| Typical mechanism | `@Version` | Database row locks |
| Blocking | Usually minimal | Can block competing transactions |
| Performance | Good with low contention | Useful when conflicts are frequent |
| Conflict handling | Retry or reject update | Wait, timeout, or fail |
| Risk | Repeated update conflicts | Deadlocks and lock contention |
| Best use case | Read-heavy workloads | Highly contested records |

**Interview point:** Use optimistic locking when conflicts are uncommon. Consider pessimistic locking when conflicts are frequent and a competing operation must wait for exclusive access.

---

## 12. Distributed Transaction Limitations

A local database transaction normally controls operations within one transactional resource.

Modern microservices often interact with multiple independent resources:

- Service databases.
- Payment gateways.
- Message brokers.
- External REST APIs.
- Cloud storage.
- Third-party systems.

A Spring `@Transactional` annotation does not automatically make all these operations atomic.

### Example: Order and Payment Services

```text
Order Service
    |
    v
Order Database

Payment Service
    |
    v
Payment Database

Inventory Service
    |
    v
Inventory Database
```

Suppose an order workflow performs:

1. Save order.
2. Charge payment.
3. Reduce inventory.
4. Publish order-created event.

If payment succeeds but inventory fails, the system enters a partially completed state.

A local transaction cannot automatically roll back the payment gateway's completed operation.

### Why Distributed Transactions Are Difficult

- Different services own different databases.
- Network calls can fail or time out.
- A timeout does not always reveal whether a remote operation succeeded.
- Services may commit independently.
- External systems may not support transaction protocols.
- Distributed locking and coordination add complexity.
- Two-phase commit can reduce availability and increase coordination overhead.

### Two-Phase Commit (2PC)

Two-phase commit is a distributed transaction protocol involving a coordinator and participating resources.

**Phase 1: Prepare**

The coordinator asks participants whether they can commit.

**Phase 2: Commit or Abort**

- If all participants vote to commit, the coordinator requests commit.
- If any participant cannot commit, the coordinator requests abort.

Simplified flow:

```text
Coordinator
    |
    +---- Prepare ----> Database A
    |
    +---- Prepare ----> Database B
    |
    +---- Prepare ----> Database C
    |
    v
Collect Votes
    |
    +---- All Ready ----> Commit
    |
    +---- Failure ------> Abort
```

Limitations:

- Requires compatible transaction participants.
- Adds coordination overhead.
- Participants may hold resources while waiting.
- Coordinator failures can complicate recovery.
- It can reduce availability and scalability.

JTA/XA-based transaction managers can coordinate supported XA resources, but this is not a universal solution for microservices or external APIs.

### Better Approach: Saga Pattern

Saga manages a distributed business transaction as a sequence of local transactions.

Each local transaction commits independently.

If a later step fails, the workflow executes compensating actions to reverse the business effect where possible.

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
```

If payment fails:

```text
Payment Failed
    |
    v
Release Reserved Inventory
    |
    v
Cancel Order
```

Compensation is a new business operation, not a database rollback. It may not perfectly reverse the original action.

### Saga Implementation Styles

**Choreography**

Services communicate through events without a central coordinator.

```text
Order Service
    |
    | OrderCreated
    v
Inventory Service
    |
    | InventoryReserved
    v
Payment Service
    |
    | PaymentCompleted
    v
Order Service
```

**Orchestration**

A central orchestrator controls the workflow.

```text
Order Orchestrator
    |
    +---- Reserve Inventory
    |
    +---- Process Payment
    |
    +---- Confirm Order
    |
    +---- Execute Compensation if required
```

### When to Use What?

| Scenario | Approach |
|---|---|
| One database transaction | `@Transactional` |
| Multiple supported XA resources requiring atomic coordination | JTA/XA, where justified |
| Multiple microservices with independent databases | Saga |
| Reliable database-to-message publishing | Transactional Outbox |
| External payment or third-party API | Saga, idempotency, and reconciliation |

---

## 13. Transaction Synchronization

Transaction synchronization allows application code to register callbacks that execute at particular transaction lifecycle events.

Spring provides `TransactionSynchronizationManager` and `TransactionSynchronization`.

### Common Lifecycle Events

- Before commit.
- Before transaction completion.
- After commit.
- After transaction completion.

### Example

```java
@Service
public class OrderService {

    @Transactional
    public void createOrder() {

        // Save order in database

        TransactionSynchronizationManager
                .registerSynchronization(
                        new TransactionSynchronization() {

            @Override
            public void afterCommit() {

                System.out.println(
                        "Transaction committed successfully"
                );
            }

            @Override
            public void afterCompletion(int status) {

                System.out.println(
                        "Transaction completed: " + status
                );
            }
        });
    }
}
```

The callback is associated with the current transaction.

### Transaction Lifecycle

```text
Transaction Begins
       |
       v
Database Operations
       |
       v
beforeCommit()
       |
       v
beforeCompletion()
       |
       v
Database Commit / Rollback
       |
       v
afterCommit() [Only after successful commit]
       |
       v
afterCompletion()
```

`afterCompletion()` receives a status indicating whether the transaction committed, rolled back, or completed with an unknown status.

### Important Considerations

- `afterCommit()` runs only after a successful commit.
- An exception from an `afterCommit()` callback cannot undo an already committed transaction.
- `afterCompletion()` runs after transaction completion.
- Do not assume callbacks provide reliable durable message delivery.
- A process crash after database commit but before an external action can still lose that action.

### @TransactionalEventListener

Spring also supports transaction-aware application event listeners.

```java
public record OrderCreatedEvent(Long orderId) {
}
```

Publish the event:

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final ApplicationEventPublisher eventPublisher;
    private final OrderRepository orderRepository;

    @Transactional
    public void createOrder(Order order) {

        Order savedOrder = orderRepository.save(order);

        eventPublisher.publishEvent(
                new OrderCreatedEvent(savedOrder.getId())
        );
    }
}
```

Listen after commit:

```java
@Component
public class OrderEventListener {

    @TransactionalEventListener(
            phase = TransactionPhase.AFTER_COMMIT
    )
    public void handleOrderCreated(OrderCreatedEvent event) {

        System.out.println(
                "Order created: " + event.orderId()
        );
    }
}
```

### Transaction Phases

| Phase | Description |
|---|---|
| `BEFORE_COMMIT` | Executes before commit |
| `AFTER_COMMIT` | Executes after successful commit |
| `AFTER_ROLLBACK` | Executes after rollback |
| `AFTER_COMPLETION` | Executes after transaction completion |

By default, transaction-bound event listeners require an active transaction. The `fallbackExecution` option can allow execution without one, but then the configured transaction phase cannot be guaranteed.

**Important limitation:** `@TransactionalEventListener(AFTER_COMMIT)` is useful for in-process coordination, but it does not guarantee delivery if the application crashes immediately after committing the database transaction.

For reliable event publication, use the Transactional Outbox pattern.

---

## 14. Transactional Outbox Pattern

The Transactional Outbox pattern solves the dual-write problem when an application must update a database and publish an event.

### 14.1 The Dual-Write Problem

Consider an order service:

```java
@Transactional
public void createOrder(Order order) {

    orderRepository.save(order);

    kafkaTemplate.send(
            "order-created",
            order.getId().toString()
    );
}
```

Two independent operations occur:

1. Database transaction.
2. Kafka message publication.

They do not automatically share one atomic transaction.

Possible failure scenarios:

**Scenario 1: Database commits, Kafka publication fails**

```text
Save Order
    |
    v
Database Commit
    |
    v
Kafka Publication Fails
```

The order exists, but downstream services never receive the event.

**Scenario 2: Kafka publication succeeds, database transaction rolls back**

```text
Save Order
    |
    v
Publish Kafka Event
    |
    v
Database Rollback
```

Downstream services receive an event for an order that does not exist.

This is called the dual-write problem.

### 14.2 Solution: Outbox Table

Instead of publishing directly to Kafka inside the business transaction, save the event in an outbox table within the same database transaction as the business data.

```text
Order Service
    |
    v
Single Database Transaction
    |
    +---- Insert Order
    |
    +---- Insert Outbox Event
    |
    v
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

Both the order and outbox event are committed atomically in the same database transaction.

### 14.3 Outbox Table Structure

```sql
CREATE TABLE outbox_events (
    id BIGINT PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    aggregate_id VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSON NOT NULL,
    created_at TIMESTAMP NOT NULL,
    published_at TIMESTAMP NULL,
    status VARCHAR(20) NOT NULL
);
```

The exact SQL types and identity strategy depend on the database.

### 14.4 Entity Example

```java
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String aggregateType;

    private String aggregateId;

    private String eventType;

    @Column(columnDefinition = "TEXT")
    private String payload;

    private LocalDateTime createdAt;

    private LocalDateTime publishedAt;

    private String status;
}
```

### 14.5 Saving Order and Event

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    @Transactional
    public void createOrder(Order order) throws JsonProcessingException {

        Order savedOrder = orderRepository.save(order);

        OrderCreatedEvent event = new OrderCreatedEvent(
                savedOrder.getId(),
                savedOrder.getCustomerId(),
                savedOrder.getTotalAmount()
        );

        OutboxEvent outbox = new OutboxEvent();

        outbox.setAggregateType("ORDER");
        outbox.setAggregateId(savedOrder.getId().toString());
        outbox.setEventType("ORDER_CREATED");
        outbox.setPayload(objectMapper.writeValueAsString(event));
        outbox.setCreatedAt(LocalDateTime.now());
        outbox.setStatus("PENDING");

        outboxRepository.save(outbox);
    }
}
```

Both inserts belong to the same transaction.

If either insert fails, both are rolled back.

### 14.6 Publishing Pending Events

A background publisher periodically retrieves unpublished events and publishes them to Kafka.

Simplified example:

```java
@Component
@RequiredArgsConstructor
public class OutboxPublisher {

    private final OutboxRepository outboxRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    @Scheduled(fixedDelay = 5000)
    public void publishEvents() {

        List<OutboxEvent> events =
                outboxRepository.findByStatus("PENDING");

        for (OutboxEvent event : events) {

            try {

                kafkaTemplate.send(
                        "order-events",
                        event.getAggregateId(),
                        event.getPayload()
                ).get();

                markPublished(event.getId());

            } catch (Exception ex) {

                // Keep the event pending for retry.
                // Record the failure and retry later.
            }
        }
    }

    @Transactional
    public void markPublished(Long eventId) {

        OutboxEvent event = outboxRepository
                .findById(eventId)
                .orElseThrow();

        event.setStatus("PUBLISHED");
        event.setPublishedAt(LocalDateTime.now());
    }
}
```

This is an educational example, not a complete production implementation.

### 14.7 Important Production Challenges

#### Duplicate Publication

Consider:

1. Publisher sends the event successfully.
2. Kafka acknowledges it.
3. Application crashes before marking the event as published.
4. Publisher restarts and sends the same event again.

Therefore, duplicate publication is possible.

Consumers should be idempotent.

#### Idempotent Consumer

An event ID can be stored in a consumer-side processed-events table.

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

The consumer should atomically record the event ID and apply its business update in the same local transaction.

Conceptual flow:

```java
@Transactional
public void handleEvent(OrderCreatedEvent event) {

    if (processedEventRepository.existsById(event.eventId())) {
        return;
    }

    // Apply business operation.

    processedEventRepository.save(
            new ProcessedEvent(
                    event.eventId(),
                    LocalDateTime.now()
            )
    );
}
```

A unique database constraint on `event_id` is essential for protecting against concurrent duplicate processing.

#### Multiple Publisher Instances

If multiple application instances publish events, they must coordinate which records each instance owns.

Possible approaches:

- Database row locking.
- `SELECT ... FOR UPDATE SKIP LOCKED`, where supported.
- Claiming records using status and lease timestamps.
- Change Data Capture (CDC).

#### Event Ordering

Events for the same aggregate may need ordering.

Possible strategies:

- Use the aggregate ID as the Kafka partition key.
- Maintain aggregate sequence numbers.
- Ensure the publisher does not publish later events before earlier events for the same aggregate.

#### Outbox Cleanup

Published records should be archived or deleted according to retention requirements.

#### Failure Monitoring

Monitor:

- Number of pending events.
- Oldest unpublished event age.
- Publication retry count.
- Failed publication count.
- Consumer processing failures.

### 14.8 Outbox Implementation Approaches

| Approach | Description |
|---|---|
| Polling publisher | Periodically queries pending outbox rows |
| CDC | Captures committed database changes from the transaction log |
| Debezium | Common CDC platform that can capture outbox events and publish them to Kafka |

CDC reduces the need for application-level polling, but it introduces infrastructure and operational complexity.

### 14.9 Outbox Advantages

- Prevents losing the event between database commit and event recording.
- Business data and event records are committed atomically.
- Supports asynchronous communication.
- Improves reliability in event-driven microservices.
- Enables retries and operational recovery.

### 14.10 Outbox Limitations

- Adds another table and publishing component.
- Requires duplicate handling.
- Requires retry and monitoring mechanisms.
- Event ordering requires deliberate design.
- Does not provide automatic exactly-once business processing.

**Interview point:** The Outbox pattern provides reliable event recording with the business transaction. Publication and consumption are generally at-least-once, so consumers must be idempotent.

---

## 15. Common Transaction Management Problems

### 15.1 Long-Running Transactions

Problem:

- Database connections remain occupied.
- Locks are held longer.
- Transaction contention increases.
- Connection pool exhaustion becomes more likely.

Solution:

- Keep transactions short.
- Avoid external API calls inside transactions.
- Move long-running processing to asynchronous workflows where appropriate.

### 15.2 UnexpectedRollbackException

Problem:

An inner transactional method marks a shared transaction rollback-only. The outer method catches the original exception and continues, but the transaction cannot commit.

Solution:

- Understand propagation behavior.
- Avoid swallowing transactional failures.
- Use `REQUIRES_NEW` only when an independent transaction is genuinely required.
- Design clear error propagation.

### 15.3 Self-Invocation

Problem:

An internal method call bypasses the Spring proxy.

Solution:

- Move the method to another Spring bean.
- Call through a Spring-managed proxy where appropriate.
- Consider AspectJ weaving when justified.

### 15.4 LazyInitializationException

Problem:

An application accesses a lazily loaded relationship after the persistence context is closed.

Solution:

- Fetch required relationships within the transaction.
- Use DTO projections.
- Use fetch joins or entity graphs.
- Avoid relying on Open Session in View as a substitute for proper data access design.

### 15.5 Deadlocks

Problem:

Two transactions acquire locks in different orders and wait for each other.

Example:

```text
Transaction T1:
Locks Account A
Waits for Account B

Transaction T2:
Locks Account B
Waits for Account A
```

Solution:

- Acquire locks in a consistent order.
- Keep transactions short.
- Add appropriate indexes.
- Use sensible lock timeouts.
- Retry transient deadlock failures when the operation is safe and idempotent.

### 15.6 Transaction Timeout

Problem:

A transaction takes longer than the configured timeout.

```java
@Transactional(timeout = 10)
public void processOrder() {
    // Transaction has a configured timeout of 10 seconds.
}
```

The transaction manager and resource determine how timeout enforcement occurs. Do not assume every blocking operation is immediately interrupted at the exact timeout boundary.

### 15.7 Connection Pool Exhaustion

Problem:

Transactions hold database connections for too long or nested transactions require more connections than the pool can provide.

Solution:

- Reduce transaction duration.
- Review connection pool sizing.
- Avoid unnecessary `REQUIRES_NEW`.
- Investigate blocked queries and lock waits.
- Monitor active, idle, and pending connections.

---

## 16. Best Practices for Enterprise Applications

1. Place business transaction boundaries in the service layer.
2. Keep transactions short and focused.
3. Prefer `REQUIRED` for normal business operations.
4. Use `REQUIRES_NEW` only when independent commit behavior is required.
5. Understand the difference between `NESTED` and `REQUIRES_NEW`.
6. Choose isolation levels based on actual consistency requirements.
7. Use optimistic locking for low-contention updates.
8. Use pessimistic locking for critical, highly contested records.
9. Handle rollback rules explicitly when checked exceptions matter.
10. Use read-only transactions for query-oriented operations where appropriate.
11. Never assume `@Transactional` makes remote API calls atomic.
12. Use Saga for distributed business workflows.
13. Use Outbox for reliable database-to-event publication.
14. Make message consumers idempotent.
15. Avoid long-running external calls inside database transactions.
16. Monitor transaction duration, deadlocks, lock waits, and connection pool usage.
17. Test rollback behavior using integration tests against the actual database engine where possible.
18. Do not depend on transaction synchronization callbacks for durable event delivery.

---

## 17. Enterprise Scenario: Order Processing

Consider an e-commerce application with Order, Inventory, Payment, and Notification services.

### Step 1: Create Order

The Order Service performs one local transaction:

```text
BEGIN TRANSACTION

INSERT INTO orders
INSERT INTO outbox_events

COMMIT
```

The order and event record are committed together.

### Step 2: Publish Order Event

The outbox publisher sends `ORDER_CREATED` to Kafka.

### Step 3: Reserve Inventory

The Inventory Service consumes the event and reserves stock in its own local transaction.

It records the processed event ID to prevent duplicate business processing.

### Step 4: Process Payment

The Payment Service processes the payment using an idempotency key.

It records the result in its own database transaction.

### Step 5: Confirm Order

The Order Service receives the payment result and updates the order status.

### Step 6: Handle Failure

If payment fails:

- Inventory reservation is released.
- The order is marked as failed or cancelled.
- Compensation actions are recorded and retried if necessary.

This architecture combines:

- Local Spring transactions.
- Optimistic or pessimistic locking.
- Kafka event communication.
- Transactional Outbox.
- Idempotent consumers.
- Saga compensation.

The important principle is that each service manages its own local transaction instead of trying to hold one database transaction across the entire microservice workflow.

---

## 18. Interview Questions and Answers

### Q1. What is transaction management?

Transaction management ensures that a group of database operations executes as one logical unit. It provides commit and rollback behavior to maintain data consistency.

### Q2. What are ACID properties?

ACID stands for Atomicity, Consistency, Isolation, and Durability. These properties define the fundamental guarantees of database transactions.

### Q3. How does `@Transactional` work internally?

Spring generally uses AOP proxies and a `TransactionInterceptor`. The interceptor starts or joins a transaction, invokes the target method, and commits or rolls back depending on the method outcome and configured rollback rules.

### Q4. Why should `@Transactional` generally be placed on service methods?

A service method usually represents a complete business operation involving multiple repository calls. Placing the transaction boundary there allows those operations to participate in one transaction.

### Q5. What is the default propagation type?

`Propagation.REQUIRED`. It joins an existing transaction or creates a new transaction if none exists.

### Q6. What is the difference between REQUIRED and REQUIRES_NEW?

`REQUIRED` joins the existing transaction. `REQUIRES_NEW` suspends the existing transaction and starts an independent transaction.

### Q7. What is the difference between NESTED and REQUIRES_NEW?

`NESTED` generally uses a savepoint within the existing physical transaction when supported. `REQUIRES_NEW` starts an independent physical transaction.

### Q8. What happens if an inner REQUIRED method throws a RuntimeException?

If the exception escapes the inner transactional boundary, the shared transaction is generally marked for rollback. Catching the exception in the outer method does not necessarily restore the transaction's ability to commit.

### Q9. What is the default rollback behavior?

Spring rolls back by default for `RuntimeException` and `Error`. Checked exceptions do not trigger rollback by default.

### Q10. How do you roll back for checked exceptions?

Use `rollbackFor`.

```java
@Transactional(rollbackFor = Exception.class)
public void process() throws Exception {
}
```

### Q11. What is transaction isolation?

Isolation controls how concurrent transactions observe and modify database data.

### Q12. What is a dirty read?

A dirty read occurs when a transaction reads data that another transaction has modified but not yet committed.

### Q13. What is the difference between optimistic and pessimistic locking?

Optimistic locking detects conflicts using version checks. Pessimistic locking acquires database locks to prevent conflicting operations while the lock is held.

### Q14. How does `@Version` work?

JPA uses the version field to detect concurrent modifications. The update succeeds only if the version still matches the value originally read. A mismatch results in an optimistic locking failure.

### Q15. Does `readOnly = true` prevent database writes?

Not universally. It is generally a hint to the transaction manager, JDBC driver, or ORM provider. It should not be treated as a guaranteed write-prevention mechanism.

### Q16. Why should external API calls be avoided inside transactions?

External calls may be slow or fail unpredictably. Keeping a database transaction open during network communication can hold locks and database connections unnecessarily.

### Q17. Does `@Transactional` work for private methods?

In Spring's standard proxy-based transaction management, private methods are not intercepted as transactional proxy entry points. Transactional behavior should be designed around externally invoked methods that pass through the proxy.

### Q18. What is self-invocation in Spring transactions?

Self-invocation occurs when one method in a bean calls another method in the same bean directly. The call bypasses the Spring proxy, so the inner method's transactional settings are not independently applied.

### Q19. What is the difference between local and distributed transactions?

A local transaction manages operations within one transactional resource. A distributed transaction coordinates operations across multiple resources or services.

### Q20. What is the Saga pattern?

Saga is a distributed transaction pattern that breaks a business workflow into independent local transactions. If a step fails, compensating actions are executed to address earlier completed steps.

### Q21. What is the Transactional Outbox pattern?

It stores the business data and the event to be published in the same database transaction. A separate publisher sends the event to a message broker after commit.

### Q22. Does the Outbox pattern guarantee exactly-once message delivery?

No. A publisher can send a message successfully and crash before marking it as published. The event may be sent again. Consumers must handle duplicates idempotently.

### Q23. What is transaction synchronization?

It allows callbacks to run at transaction lifecycle phases such as before commit, after commit, after rollback, and after completion.

### Q24. What is `@TransactionalEventListener`?

It is a Spring annotation that binds an application event listener to a transaction phase, such as `AFTER_COMMIT`.

### Q25. How would you prevent overselling in an inventory system?

Depending on contention and requirements, use optimistic locking with `@Version`, pessimistic locking, or an atomic conditional database update such as:

```sql
UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 101
  AND quantity >= 1;
```

Check the affected row count to determine whether stock was successfully reserved.

---

## 19. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| ACID | Atomicity, Consistency, Isolation, Durability |
| `@Transactional` | Declarative transaction management |
| Transaction boundary | Usually defined at the service layer |
| REQUIRED | Joins existing transaction or creates one |
| REQUIRES_NEW | Suspends existing transaction and creates an independent one |
| NESTED | Uses savepoint-based nested behavior when supported |
| SUPPORTS | Joins if available; otherwise no transaction |
| NOT_SUPPORTED | Suspends existing transaction |
| MANDATORY | Requires an existing transaction |
| NEVER | Rejects an existing transaction |
| READ_UNCOMMITTED | Allows dirty reads |
| READ_COMMITTED | Prevents dirty reads |
| REPEATABLE_READ | Prevents non-repeatable reads |
| SERIALIZABLE | Strongest standard isolation level |
| Default rollback | RuntimeException and Error |
| `rollbackFor` | Adds rollback rules |
| `noRollbackFor` | Excludes specified exceptions from rollback |
| Read-only | Transaction optimization hint |
| Optimistic locking | Uses `@Version` |
| Pessimistic locking | Uses database locks |
| Distributed transaction | Coordinates multiple resources |
| Saga | Sequence of local transactions and compensations |
| Transaction synchronization | Registers transaction lifecycle callbacks |
| Transactional Outbox | Atomically saves business data and event record |
| Idempotent consumer | Prevents duplicate business processing |

## 20. Key Takeaways

- Spring transaction management provides declarative and programmatic ways to manage database transactions.
- `@Transactional` is commonly implemented through Spring AOP proxies.
- The service layer is generally the right place for business transaction boundaries.
- `REQUIRED` is the default propagation type.
- `REQUIRES_NEW` creates an independent transaction, while `NESTED` uses savepoint-based behavior when supported.
- Isolation levels control concurrency anomalies such as dirty reads and non-repeatable reads.
- Spring rolls back by default for unchecked exceptions, not checked exceptions.
- Optimistic locking uses version checks; pessimistic locking uses database locks.
- A local transaction cannot automatically roll back operations performed by external services.
- Saga handles distributed workflows using local transactions and compensating actions.
- Transaction synchronization supports lifecycle callbacks but does not guarantee durable external delivery.
- Transactional Outbox solves the database-and-message dual-write problem.
- Outbox publishers and consumers must be designed for retries, duplicate events, ordering, and failure recovery.

**Most important SDE-2 interview topics:** `@Transactional` internals, propagation differences, rollback rules, isolation anomalies, optimistic vs pessimistic locking, self-invocation, distributed transaction limitations, Saga, and Transactional Outbox.


# 4.6 Backend Architecture

## 1. Introduction to Backend Architecture

Backend architecture defines how an application's components are organized, how they communicate, how business logic is implemented, and how dependencies are managed.

A well-designed backend architecture should provide:

- Maintainability.
- Scalability.
- Testability.
- Reusability.
- Separation of concerns.
- Low coupling.
- High cohesion.
- Flexibility for future changes.

For example, consider an enterprise banking application containing:

- Customer management.
- Account management.
- Fund transfers.
- Payment processing.
- Transaction history.
- Fraud detection.
- Notifications.

If all business logic, database operations, validations, and API handling are placed inside one large class, the application becomes difficult to maintain.

Backend architecture organizes these responsibilities into separate layers, modules, and components.

### Important Architectural Concepts

| Concept | Meaning |
|---|---|
| High cohesion | Related responsibilities are grouped together |
| Low coupling | Components have minimal dependency on each other |
| Separation of concerns | Each component has a clearly defined responsibility |
| Abstraction | Exposes essential behavior while hiding implementation details |
| Encapsulation | Protects internal state and implementation |
| Dependency inversion | High-level business logic does not depend directly on low-level implementation details |
| Modularity | Application is divided into independent logical modules |

---

## 2. Layered Architecture

Layered architecture organizes an application into logical layers, where each layer has a specific responsibility.

It is one of the most common architectural styles used in Java Spring Boot applications.

### 2.1 Typical Layers

```text
+-----------------------------------+
|         Presentation Layer        |
|          Controller / API         |
+-----------------------------------+
                 |
                 v
+-----------------------------------+
|          Business Layer           |
|             Services              |
+-----------------------------------+
                 |
                 v
+-----------------------------------+
|          Persistence Layer        |
|       Repository / DAO             |
+-----------------------------------+
                 |
                 v
+-----------------------------------+
|            Database               |
+-----------------------------------+
```

### Presentation Layer

Responsibilities:

- Accept HTTP requests.
- Validate request structure.
- Convert requests into application inputs.
- Invoke service methods.
- Return HTTP responses.
- Handle API-level exceptions.

Example:

```java
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {

        OrderResponse response = orderService.createOrder(request);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }
}
```

The controller should not contain complex business rules or direct database operations.

### Business Layer

Responsibilities:

- Implement business rules.
- Coordinate application workflows.
- Validate business conditions.
- Coordinate repository operations.
- Manage transaction boundaries.
- Invoke external services when required.

Example:

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;

    @Transactional
    public OrderResponse createOrder(CreateOrderRequest request) {

        Order order = new Order();

        order.setCustomerId(request.customerId());
        order.setStatus("CREATED");

        Order savedOrder = orderRepository.save(order);

        return new OrderResponse(
                savedOrder.getId(),
                savedOrder.getStatus()
        );
    }
}
```

### Persistence Layer

Responsibilities:

- Communicate with the database.
- Execute queries.
- Save and update entities.
- Retrieve records.
- Handle persistence-specific operations.

Example:

```java
@Repository
public interface OrderRepository
        extends JpaRepository<Order, Long> {

    List<Order> findByCustomerId(Long customerId);
}
```

### Database Layer

Stores application data.

Examples:

- MySQL.
- PostgreSQL.
- Oracle.
- MongoDB.
- Neo4j.

### Advantages

- Simple to understand.
- Easy to implement in Spring Boot.
- Clear separation of responsibilities.
- Suitable for CRUD-based applications.
- Easy for developers to onboard.

### Disadvantages

- Business logic may become tightly coupled to persistence.
- Services can become large and difficult to maintain.
- Controllers may gradually contain business logic if responsibilities are not enforced.
- Domain models may become simple database representations rather than rich business models.
- Dependencies often flow from the presentation layer toward the database.

### When to Use

- Small and medium-sized applications.
- Traditional enterprise applications.
- CRUD-based applications.
- Applications where development simplicity is important.

---

## 3. Controller-Service-Repository Architecture

Controller-Service-Repository is a common implementation of layered architecture in Spring Boot.

It separates HTTP handling, business logic, and data access.

### 3.1 Request Flow

```text
Client
   |
   v
OrderController
   |
   v
OrderService
   |
   v
OrderRepository
   |
   v
Database
```

### 3.2 Project Structure

```text
com.example.order
|
+-- controller
|   +-- OrderController.java
|
+-- service
|   +-- OrderService.java
|
+-- repository
|   +-- OrderRepository.java
|
+-- entity
|   +-- Order.java
|
+-- dto
|   +-- CreateOrderRequest.java
|   +-- OrderResponse.java
|
+-- exception
|   +-- GlobalExceptionHandler.java
|
+-- config
    +-- ApplicationConfig.java
```

### 3.3 Entity

```java
@Entity
@Table(name = "orders")
@Getter
@Setter
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long customerId;

    private BigDecimal amount;

    private String status;
}
```

### 3.4 DTO

```java
public record CreateOrderRequest(
        Long customerId,
        BigDecimal amount
) {
}
```

```java
public record OrderResponse(
        Long orderId,
        String status
) {
}
```

### 3.5 Repository

```java
@Repository
public interface OrderRepository
        extends JpaRepository<Order, Long> {
}
```

### 3.6 Service

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;

    @Transactional
    public OrderResponse createOrder(CreateOrderRequest request) {

        Order order = new Order();

        order.setCustomerId(request.customerId());
        order.setAmount(request.amount());
        order.setStatus("CREATED");

        Order savedOrder = orderRepository.save(order);

        return new OrderResponse(
                savedOrder.getId(),
                savedOrder.getStatus()
        );
    }
}
```

### 3.7 Controller

```java
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(orderService.createOrder(request));
    }
}
```

### Important Design Rules

**Controller**
- Should handle HTTP-specific responsibilities.
- Should not contain database queries.
- Should not implement complex business logic.
- Should use DTOs instead of exposing JPA entities directly.

**Service**
- Should implement business workflows.
- Should coordinate multiple repositories when needed.
- Should define appropriate transaction boundaries.
- Should not depend on HTTP-specific objects unnecessarily.

**Repository**
- Should handle persistence operations.
- Should not contain controller logic.
- Should not become the location for complex business workflows.

### Common Problem: Fat Service

A service can become too large when it handles:

- Validation.
- Payment processing.
- Inventory management.
- Notification delivery.
- Report generation.
- Database operations.
- External API communication.

Solution:

Split responsibilities into focused services, domain components, or application use cases.

For example:

```text
OrderService
    |
    +---- OrderValidator
    |
    +---- InventoryService
    |
    +---- PaymentService
    |
    +---- NotificationService
```

The goal is not to create a separate class for every small operation. Classes should represent meaningful responsibilities.

---

## 4. Clean Architecture

Clean Architecture is an architectural approach that separates business rules from external technologies and frameworks.

Its central principle is the Dependency Rule:

**Source code dependencies should point inward toward business logic, not outward toward infrastructure.**

The business domain should not depend directly on:

- Spring Boot.
- JPA.
- Hibernate.
- MySQL.
- REST controllers.
- Kafka.
- External API clients.

### 4.1 Architecture Diagram

```text
+---------------------------------------------+
|              Frameworks & Drivers           |
|       Spring Boot / JPA / Kafka / REST      |
|                                             |
|   +-------------------------------------+   |
|   |         Interface Adapters          |   |
|   |                                     |   |
|   |  Controllers / Presenters /         |   |
|   |  Repository Implementations         |   |
|   |                                     |   |
|   |   +-----------------------------+   |   |
|   |   |       Application Layer     |   |   |
|   |   |                             |   |   |
|   |   |   Use Cases / Interactors   |   |   |
|   |   |                             |   |   |
|   |   |   +---------------------+   |   |   |
|   |   |   |    Domain Layer     |   |   |   |
|   |   |   |                     |   |   |   |
|   |   |   | Entities / Rules    |   |   |   |
|   |   |   +---------------------+   |   |   |
|   |   +-----------------------------+   |   |
|   +-------------------------------------+   |
+---------------------------------------------+
```

### 4.2 Main Layers

#### Domain Layer

Contains enterprise business rules.

Examples:

- Order.
- Customer.
- Payment.
- Account.
- Domain services.
- Business invariants.

This layer should not depend on Spring or database frameworks.

```java
public class Order {

    private final Long id;
    private OrderStatus status;

    public Order(Long id) {
        this.id = id;
        this.status = OrderStatus.CREATED;
    }

    public void confirm() {

        if (status != OrderStatus.CREATED) {
            throw new IllegalStateException(
                    "Only created orders can be confirmed"
            );
        }

        this.status = OrderStatus.CONFIRMED;
    }

    public OrderStatus getStatus() {
        return status;
    }
}
```

#### Application Layer

Contains application-specific business workflows or use cases.

Examples:

- CreateOrderUseCase.
- CancelOrderUseCase.
- ProcessPaymentUseCase.
- GetOrderDetailsUseCase.

```java
public interface CreateOrderUseCase {

    Long execute(CreateOrderCommand command);
}
```

Implementation:

```java
public class CreateOrderService implements CreateOrderUseCase {

    private final OrderRepository orderRepository;

    public CreateOrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Override
    public Long execute(CreateOrderCommand command) {

        Order order = new Order(command.orderId());

        orderRepository.save(order);

        return command.orderId();
    }
}
```

Notice that the application service depends on an abstraction rather than a specific JPA repository implementation.

#### Interface Adapters

Convert external data into the format expected by application and domain layers.

Examples:

- REST controllers.
- Request and response DTO mappers.
- Repository implementations.
- Database entity mappers.
- Message consumers.

#### Frameworks and Drivers

Contains external technologies.

Examples:

- Spring Boot.
- Spring Data JPA.
- Hibernate.
- MySQL.
- Kafka.
- REST infrastructure.

### 4.3 Dependency Inversion Example

Define the repository abstraction inside the application or domain-facing layer:

```java
public interface OrderRepository {

    void save(Order order);

    Optional<Order> findById(Long id);
}
```

Implement it in the infrastructure layer:

```java
@Repository
@RequiredArgsConstructor
public class JpaOrderRepository implements OrderRepository {

    private final SpringDataOrderRepository repository;

    private final OrderMapper mapper;

    @Override
    public void save(Order order) {

        OrderEntity entity = mapper.toEntity(order);

        repository.save(entity);
    }

    @Override
    public Optional<Order> findById(Long id) {

        return repository.findById(id)
                .map(mapper::toDomain);
    }
}
```

The application layer depends on `OrderRepository`, not on `JpaOrderRepository`.

### Advantages

- Business logic is independent of infrastructure.
- Easier unit testing.
- Database technology can be replaced with less impact on business logic.
- Framework dependencies are isolated.
- Suitable for complex business domains.

### Disadvantages

- More interfaces and mapping code.
- Additional architectural complexity.
- More difficult for small CRUD applications.
- Requires discipline to maintain dependency direction.

### When to Use

- Complex enterprise systems.
- Long-lived applications.
- Applications with significant business rules.
- Systems requiring independent testing of business logic.
- Applications where infrastructure may change.

---

## 5. Hexagonal Architecture

Hexagonal Architecture, also known as Ports and Adapters Architecture, isolates business logic from external systems.

It was introduced by Alistair Cockburn.

The central idea is that the application communicates with the outside world through ports, while adapters implement those ports.

The hexagon is conceptual. It does not require six components.

### 5.1 Architecture Diagram

```text
                REST API
                   |
             REST Adapter
                   |
              Input Port
                   |
+------------------------------------+
|                                    |
|           Application Core         |
|                                    |
|        Domain + Use Cases          |
|                                    |
+------------------------------------+
                   |
              Output Port
                   |
             JPA Adapter
                   |
                Database

Other adapters:
- Kafka Adapter
- Payment API Adapter
- Email Adapter
- File Storage Adapter
```

### 5.2 Ports

Ports define interfaces through which the application communicates with external systems.

Two major categories:

**Inbound Ports**

Define operations that external actors can request from the application.

Examples:

- CreateOrderUseCase.
- CancelOrderUseCase.
- GetOrderUseCase.

**Outbound Ports**

Define external capabilities that the application needs.

Examples:

- OrderRepository.
- PaymentGateway.
- NotificationSender.
- EventPublisher.

### 5.3 Inbound Port

```java
public interface CreateOrderUseCase {

    Long createOrder(CreateOrderCommand command);
}
```

### 5.4 Outbound Port

```java
public interface PaymentGateway {

    PaymentResult charge(
            Long customerId,
            BigDecimal amount
    );
}
```

### 5.5 Application Core

```java
public class CreateOrderService implements CreateOrderUseCase {

    private final OrderRepository orderRepository;
    private final PaymentGateway paymentGateway;

    public CreateOrderService(
            OrderRepository orderRepository,
            PaymentGateway paymentGateway) {

        this.orderRepository = orderRepository;
        this.paymentGateway = paymentGateway;
    }

    @Override
    public Long createOrder(CreateOrderCommand command) {

        PaymentResult result = paymentGateway.charge(
                command.customerId(),
                command.amount()
        );

        if (!result.success()) {
            throw new IllegalStateException("Payment failed");
        }

        Order order = new Order(command.orderId());

        orderRepository.save(order);

        return order.getId();
    }
}
```

### 5.6 Outbound Adapter

```java
@Component
@RequiredArgsConstructor
public class StripePaymentAdapter implements PaymentGateway {

    private final StripeClient stripeClient;

    @Override
    public PaymentResult charge(
            Long customerId,
            BigDecimal amount) {

        // Convert application request into Stripe API request.
        // Invoke external payment service.
        // Convert external response into PaymentResult.

        return stripeClient.charge(customerId, amount);
    }
}
```

### 5.7 Inbound Adapter

```java
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderController {

    private final CreateOrderUseCase createOrderUseCase;

    @PostMapping
    public ResponseEntity<Long> createOrder(
            @RequestBody CreateOrderRequest request) {

        Long orderId = createOrderUseCase.createOrder(
                new CreateOrderCommand(
                        request.orderId(),
                        request.customerId(),
                        request.amount()
                )
        );

        return ResponseEntity.status(201).body(orderId);
    }
}
```

### Advantages

- Business logic is isolated from external systems.
- External adapters can be replaced.
- Easier testing with mock adapters.
- Supports multiple input and output mechanisms.
- Helps prevent infrastructure dependencies from spreading into business logic.

### Disadvantages

- Requires additional interfaces and adapters.
- Can introduce unnecessary complexity for simple applications.
- Developers must understand dependency direction.

### When to Use

- Applications integrating multiple external systems.
- Systems using REST, Kafka, and scheduled jobs to trigger the same business workflows.
- Applications requiring replaceable infrastructure.
- Complex enterprise applications.

---

## 6. Clean Architecture vs Hexagonal Architecture

Both approaches aim to protect the application core from external infrastructure.

| Feature | Clean Architecture | Hexagonal Architecture |
|---|---|---|
| Main focus | Dependency direction and concentric layers | Ports and adapters |
| Core concept | Domain and use cases | Application core and ports |
| External systems | Outer layers | Adapters |
| Communication | Through inward-facing abstractions | Through ports |
| Dependency rule | Dependencies point inward | Adapters depend on ports and core contracts |
| Main benefit | Business logic independence | Replaceable external integrations |

They are closely related and can be combined in the same application.

---

## 7. Domain-Driven Design (DDD)

Domain-Driven Design is an approach to software development that focuses on modeling software around the business domain.

It was popularized by Eric Evans.

DDD is particularly useful when business rules are complex and domain knowledge is central to the application.

### 7.1 Core DDD Concepts

#### Domain

The business area the application solves.

Examples:

- Banking.
- Insurance.
- Telecom.
- Healthcare.
- E-commerce.

#### Subdomain

A smaller area within a larger business domain.

Example: Banking system.

- Customer Management.
- Account Management.
- Payments.
- Fraud Detection.
- Loan Processing.

Subdomains may be categorized as:

| Type | Description |
|---|---|
| Core Domain | Main business capability that provides competitive advantage |
| Supporting Subdomain | Supports the core business |
| Generic Subdomain | Common capability that can often use standard solutions |

#### Ubiquitous Language

A shared vocabulary used by developers, business analysts, domain experts, and stakeholders.

For example, a banking application may use terms such as:

- Account.
- Ledger.
- Debit.
- Credit.
- Settlement.
- Reconciliation.

The same business terms should be reflected consistently in code, documentation, and discussions.

#### Entity

An object identified by its identity rather than only its attributes.

Example:

```java
public class Customer {

    private final CustomerId id;

    private String name;

    public Customer(CustomerId id, String name) {
        this.id = id;
        this.name = name;
    }
}
```

Two customers with the same name are not necessarily the same customer because their identities differ.

#### Value Object

An object defined by its attributes rather than identity.

Example:

```java
public record Money(
        BigDecimal amount,
        Currency currency
) {
}
```

Two `Money` objects with equal amounts and currencies can be considered equal by value.

Value objects should generally be immutable.

#### Aggregate

An aggregate is a consistency boundary containing one or more domain objects.

An aggregate has an aggregate root through which external code accesses and modifies the aggregate.

Example:

```text
Order Aggregate
    |
    +---- Order (Aggregate Root)
    |
    +---- OrderItem
    |
    +---- ShippingAddress
```

The `Order` aggregate root controls changes to its internal objects.

#### Aggregate Root

The main entity responsible for maintaining aggregate invariants.

Example:

```java
public class Order {

    private final List<OrderItem> items = new ArrayList<>();

    public void addItem(OrderItem item) {

        if (item.quantity() <= 0) {
            throw new IllegalArgumentException(
                    "Quantity must be positive"
            );
        }

        items.add(item);
    }

    public List<OrderItem> getItems() {
        return Collections.unmodifiableList(items);
    }
}
```

External code should use the aggregate root instead of modifying internal aggregate state directly.

#### Repository

A domain-oriented abstraction for retrieving and persisting aggregate roots.

Example:

```java
public interface OrderRepository {

    Optional<Order> findById(OrderId id);

    void save(Order order);
}
```

#### Domain Service

Contains domain logic that does not naturally belong to one entity or value object.

Example:

```java
public class FundTransferDomainService {

    public void transfer(
            Account source,
            Account destination,
            Money amount) {

        source.debit(amount);
        destination.credit(amount);
    }
}
```

The domain service should contain meaningful domain behavior, not merely duplicate application-service coordination.

#### Domain Event

Represents something meaningful that happened in the domain.

Examples:

- OrderPlaced.
- PaymentCompleted.
- AccountDebited.
- InventoryReserved.

```java
public record OrderPlaced(
        OrderId orderId,
        LocalDateTime occurredAt
) {
}
```

#### Bounded Context

A bounded context defines the boundary within which a particular domain model and its language have a consistent meaning.

Example:

A telecom enterprise may have:

```text
Customer Context
    |
    +---- Customer Profile
    +---- Customer Address

Billing Context
    |
    +---- Customer Account
    +---- Invoice
    +---- Payment

Network Context
    |
    +---- Network Element
    +---- Network Alarm
    +---- Network Service
```

The term "Customer" may have different models in Customer Management and Billing.

Bounded contexts help prevent one giant shared model from becoming tightly coupled across the entire enterprise.

### 7.2 DDD Strategic vs Tactical Design

| Strategic Design | Tactical Design |
|---|---|
| Domain and subdomain identification | Entity |
| Bounded contexts | Value object |
| Context mapping | Aggregate |
| Ubiquitous language | Domain service |
| Core domain identification | Repository |
| Team and system boundaries | Domain events |

### 7.3 DDD Project Structure

```text
com.example.order
|
+-- domain
|   +-- model
|   |   +-- Order.java
|   |   +-- OrderItem.java
|   |   +-- Money.java
|   |
|   +-- event
|   |   +-- OrderPlaced.java
|   |
|   +-- repository
|       +-- OrderRepository.java
|
+-- application
|   +-- usecase
|   |   +-- CreateOrderUseCase.java
|   |
|   +-- service
|       +-- CreateOrderService.java
|
+-- infrastructure
|   +-- persistence
|   |   +-- JpaOrderRepository.java
|   |
|   +-- messaging
|       +-- KafkaEventPublisher.java
|
+-- presentation
    +-- controller
        +-- OrderController.java
```

### Advantages

- Business concepts are represented clearly.
- Complex business rules are centralized in the domain model.
- Helps align software with business requirements.
- Bounded contexts reduce coupling between business areas.
- Improves long-term maintainability of complex systems.

### Disadvantages

- Requires strong domain understanding.
- Introduces modeling and design complexity.
- Can be excessive for simple CRUD applications.
- Requires continuous collaboration with domain experts.

---

## 8. Modular Monolith

A modular monolith is a single deployable application internally divided into well-defined business modules.

Unlike a traditional monolith, it enforces boundaries between modules.

Unlike microservices, its modules generally run within one application deployment and may share a process and infrastructure.

### 8.1 Architecture

```text
                 Single Application
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
+-------------+   +-------------+   +-------------+
|   Customer  |   |    Order    |   |   Payment   |
|   Module    |   |   Module    |   |   Module    |
+-------------+   +-------------+   +-------------+
       |                 |                 |
       v                 v                 v
 Customer Data       Order Data        Payment Data
       |                 |                 |
       +-----------------+-----------------+
                         |
                      Database
```

The modules have separate responsibilities and controlled communication.

### 8.2 Example Project Structure

```text
com.example.application
|
+-- customer
|   +-- api
|   +-- application
|   +-- domain
|   +-- infrastructure
|
+-- order
|   +-- api
|   +-- application
|   +-- domain
|   +-- infrastructure
|
+-- payment
|   +-- api
|   +-- application
|   +-- domain
|   +-- infrastructure
|
+-- inventory
|   +-- api
|   +-- application
|   +-- domain
|   +-- infrastructure
|
+-- shared
```

### 8.3 Module Communication

Modules should communicate through well-defined interfaces rather than accessing each other's internal classes or repositories directly.

Example:

```java
public interface PaymentModuleApi {

    PaymentResult processPayment(
            PaymentRequest request
    );
}
```

The Order module depends on the Payment module's exposed API instead of its internal repository.

### 8.4 Enforcing Module Boundaries

Possible approaches:

- Java package visibility.
- Separate module-specific APIs.
- Maven or Gradle multi-module builds.
- Spring Modulith.
- Architecture tests using ArchUnit.
- Avoiding direct access to another module's internal repositories.

### 8.5 Modular Monolith vs Microservices

| Feature | Modular Monolith | Microservices |
|---|---|---|
| Deployment | Single application | Independent services |
| Runtime | Usually one process | Multiple independent processes |
| Communication | In-process module APIs | Network APIs or messaging |
| Database | May share one database with module ownership rules | Typically independently owned databases |
| Scaling | Usually scales the whole application | Services can scale independently |
| Transactions | Local transactions are simpler | Distributed workflows are common |
| Operational complexity | Lower | Higher |
| Independent deployment | No | Yes |
| Development complexity | Moderate | Higher |

### Advantages

- Simpler deployment than microservices.
- Easier local transactions.
- Lower infrastructure overhead.
- Clear module ownership.
- Can evolve toward microservices when needed.

### Disadvantages

- Modules can become tightly coupled if boundaries are ignored.
- Entire application is usually deployed together.
- Independent scaling is limited.
- A single process failure can affect all modules.

### When to Use

- New enterprise applications.
- Applications with multiple business domains but manageable deployment needs.
- Teams that want modularity without distributed-system complexity.
- Systems that may eventually evolve into microservices.

---

## 9. Repository Pattern

The Repository pattern provides an abstraction between business or application logic and data persistence.

It allows application code to work with domain objects without depending directly on database implementation details.

### Without Repository Abstraction

```java
public class OrderService {

    private final EntityManager entityManager;

    public OrderService(EntityManager entityManager) {
        this.entityManager = entityManager;
    }

    public void createOrder(Order order) {

        entityManager.persist(order);
    }
}
```

The service is directly coupled to JPA.

### With Repository Pattern

Define an abstraction:

```java
public interface OrderRepository {

    void save(Order order);

    Optional<Order> findById(Long id);
}
```

Implement it:

```java
@Repository
@RequiredArgsConstructor
public class JpaOrderRepository implements OrderRepository {

    private final SpringDataOrderRepository repository;

    @Override
    public void save(Order order) {

        OrderEntity entity = new OrderEntity();

        entity.setId(order.getId());
        entity.setStatus(order.getStatus());

        repository.save(entity);
    }

    @Override
    public Optional<Order> findById(Long id) {

        return repository.findById(id)
                .map(entity -> new Order(
                        entity.getId()
                ));
    }
}
```

Service:

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;

    public void createOrder(Order order) {

        orderRepository.save(order);
    }
}
```

### Spring Data Repository

Spring Data JPA provides repository interfaces that reduce boilerplate.

```java
@Repository
public interface SpringDataOrderRepository
        extends JpaRepository<OrderEntity, Long> {

    List<OrderEntity> findByStatus(String status);
}
```

### Repository Pattern vs DAO Pattern

| Feature | Repository | DAO |
|---|---|---|
| Main purpose | Provides domain-oriented persistence abstraction | Provides data access abstraction |
| Focus | Domain objects and aggregate roots | Database operations |
| Common usage | DDD and application architecture | Data access layer |
| Abstraction | Often hides persistence details behind domain-oriented methods | Often exposes CRUD and query-oriented operations |

The patterns overlap, and many Spring Data repositories also perform DAO-like responsibilities.

### Advantages

- Reduces direct database dependency.
- Improves testability.
- Centralizes persistence access.
- Supports database implementation changes.
- Works well with Clean and Hexagonal Architecture.

### Important Design Consideration

Do not create unnecessary repository interfaces that simply duplicate every Spring Data method without adding meaningful architectural value.

Use abstractions where they protect a meaningful boundary, particularly between the domain/application layers and infrastructure.

---

## 10. Specification Pattern

The Specification pattern encapsulates business rules or query criteria into reusable objects.

In Spring Data JPA, `Specification<T>` is commonly used to construct dynamic database queries.

### Problem: Dynamic Filtering

Suppose an order search API supports:

- Customer ID.
- Order status.
- Minimum amount.
- Maximum amount.
- Creation date.

A naive implementation may require many repository methods:

```java
findByCustomerId(...)
findByStatus(...)
findByCustomerIdAndStatus(...)
findByStatusAndAmountGreaterThan(...)
```

As the number of filter combinations grows, repository methods become difficult to manage.

The Specification pattern solves this through reusable query conditions.

### 10.1 Entity

```java
@Entity
@Table(name = "orders")
@Getter
@Setter
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private Long customerId;

    private String status;

    private BigDecimal amount;
}
```

### 10.2 Repository

```java
@Repository
public interface OrderRepository
        extends JpaRepository<Order, Long>,
                JpaSpecificationExecutor<Order> {
}
```

### 10.3 Specifications

```java
public class OrderSpecifications {

    public static Specification<Order> hasCustomerId(Long customerId) {

        return (root, query, cb) ->
                customerId == null
                        ? cb.conjunction()
                        : cb.equal(root.get("customerId"), customerId);
    }

    public static Specification<Order> hasStatus(String status) {

        return (root, query, cb) ->
                status == null
                        ? cb.conjunction()
                        : cb.equal(root.get("status"), status);
    }

    public static Specification<Order> minimumAmount(
            BigDecimal minAmount) {

        return (root, query, cb) ->
                minAmount == null
                        ? cb.conjunction()
                        : cb.greaterThanOrEqualTo(
                                root.get("amount"),
                                minAmount
                        );
    }
}
```

### 10.4 Combining Specifications

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;

    public List<Order> searchOrders(
            Long customerId,
            String status,
            BigDecimal minAmount) {

        Specification<Order> specification =
                Specification
                        .where(OrderSpecifications.hasCustomerId(customerId))
                        .and(OrderSpecifications.hasStatus(status))
                        .and(OrderSpecifications.minimumAmount(minAmount));

        return orderRepository.findAll(specification);
    }
}
```

This produces a dynamic query based on the supplied filters.

### Common Specification Operations

| Method | Purpose |
|---|---|
| `and()` | Combines conditions using AND |
| `or()` | Combines conditions using OR |
| `not()` | Negates a condition |
| `where()` | Starts a specification |
| `allOf()` | Combines multiple specifications with AND |
| `anyOf()` | Combines multiple specifications with OR |

### Advantages

- Reusable query conditions.
- Supports dynamic filtering.
- Reduces repository method explosion.
- Improves query composition.
- Useful for search APIs and reporting.

### Disadvantages

- Complex specifications can become difficult to read.
- Joins and fetch behavior require careful handling.
- Specifications can become tightly coupled to JPA entity structure.
- They are primarily a persistence-query technique, not a replacement for domain business rules.

### When to Use

- Dynamic search screens.
- Filtering APIs.
- Enterprise dashboards.
- Advanced reporting queries.
- Multiple optional query parameters.

---

## 11. Strategy Pattern

The Strategy pattern defines a family of algorithms, encapsulates each algorithm, and makes them interchangeable.

It allows behavior to change without large conditional statements.

### Problem Without Strategy

Consider a payment application supporting:

- Credit card.
- UPI.
- Net banking.
- Wallet.

A service implemented using multiple `if-else` conditions can become difficult to maintain.

```java
public void processPayment(
        String paymentType,
        BigDecimal amount) {

    if (paymentType.equals("UPI")) {

        // UPI logic

    } else if (paymentType.equals("CARD")) {

        // Card logic

    } else if (paymentType.equals("NET_BANKING")) {

        // Net banking logic
    }
}
```

Every new payment method requires modifying the existing service.

### 11.1 Strategy Interface

```java
public interface PaymentStrategy {

    PaymentResult pay(BigDecimal amount);
}
```

### 11.2 Concrete Strategies

```java
@Component("UPI")
public class UpiPaymentStrategy implements PaymentStrategy {

    @Override
    public PaymentResult pay(BigDecimal amount) {

        System.out.println("Processing UPI payment");

        return PaymentResult.success();
    }
}
```

```java
@Component("CARD")
public class CardPaymentStrategy implements PaymentStrategy {

    @Override
    public PaymentResult pay(BigDecimal amount) {

        System.out.println("Processing card payment");

        return PaymentResult.success();
    }
}
```

### 11.3 Strategy Selection

```java
@Service
public class PaymentService {

    private final Map<String, PaymentStrategy> strategies;

    public PaymentService(
            Map<String, PaymentStrategy> strategies) {

        this.strategies = strategies;
    }

    public PaymentResult processPayment(
            String paymentType,
            BigDecimal amount) {

        PaymentStrategy strategy = strategies.get(paymentType);

        if (strategy == null) {
            throw new IllegalArgumentException(
                    "Unsupported payment type"
            );
        }

        return strategy.pay(amount);
    }
}
```

Spring can inject beans into a map using their bean names as keys.

### Strategy Execution

```text
PaymentService
      |
      v
Select Strategy
      |
      +---- UPI Strategy
      |
      +---- Card Strategy
      |
      +---- Net Banking Strategy
      |
      v
Execute Selected Algorithm
```

### Advantages

- Removes large conditional blocks.
- Follows Open/Closed Principle.
- Supports independent algorithm implementations.
- Improves testability.
- Makes new strategies easier to introduce.

### When to Use

- Payment processing.
- Authentication methods.
- Discount calculation.
- Pricing rules.
- Notification channels.
- File format processing.
- Different business calculation algorithms.

---

## 12. Factory Pattern

The Factory pattern centralizes object creation and hides the creation logic from the client.

It is useful when object creation depends on input, configuration, or business conditions.

### Problem Without Factory

```java
public class NotificationService {

    public void sendNotification(
            String type,
            String message) {

        if (type.equals("EMAIL")) {

            EmailNotification notification =
                    new EmailNotification();

            notification.send(message);

        } else if (type.equals("SMS")) {

            SmsNotification notification =
                    new SmsNotification();

            notification.send(message);
        }
    }
}
```

Object creation and business execution are mixed together.

### 12.1 Common Interface

```java
public interface Notification {

    void send(String message);
}
```

### 12.2 Implementations

```java
@Component("EMAIL")
public class EmailNotification implements Notification {

    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}
```

```java
@Component("SMS")
public class SmsNotification implements Notification {

    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}
```

### 12.3 Factory

```java
@Component
public class NotificationFactory {

    private final Map<String, Notification> notifications;

    public NotificationFactory(
            Map<String, Notification> notifications) {

        this.notifications = notifications;
    }

    public Notification getNotification(String type) {

        Notification notification = notifications.get(type);

        if (notification == null) {
            throw new IllegalArgumentException(
                    "Unsupported notification type"
            );
        }

        return notification;
    }
}
```

### 12.4 Service

```java
@Service
@RequiredArgsConstructor
public class NotificationService {

    private final NotificationFactory notificationFactory;

    public void send(
            String type,
            String message) {

        Notification notification =
                notificationFactory.getNotification(type);

        notification.send(message);
    }
}
```

### Factory vs Strategy

| Feature | Factory Pattern | Strategy Pattern |
|---|---|---|
| Main purpose | Object creation | Interchangeable behavior |
| Focus | Which object should be created? | Which algorithm should execute? |
| Responsibility | Encapsulates creation logic | Encapsulates behavior |
| Example | Create UPI or card processor | Execute UPI or card payment algorithm |

They can be used together.

A factory can select the appropriate strategy implementation, while the strategy performs the actual operation.

### Factory Types

- Simple Factory: Uses a centralized method to select and create objects. It is a common idiom, not a formal GoF pattern.
- Factory Method: Defines an interface for object creation and lets subclasses decide which concrete type to instantiate.
- Abstract Factory: Provides an interface for creating families of related objects.

### When to Use

- Notification providers.
- Payment processors.
- Document generators.
- Storage providers.
- External integration clients.
- Environment-specific implementations.

---

## 13. Dependency Injection (DI)

Dependency Injection is a design technique in which an object receives its dependencies from an external source instead of creating them directly.

Spring implements DI through its IoC container.

### Without Dependency Injection

```java
public class OrderService {

    private final OrderRepository repository =
            new JpaOrderRepository();

    public void createOrder() {
        repository.save();
    }
}
```

Problems:

- Service is tightly coupled to a concrete repository.
- Difficult to replace the implementation.
- Unit testing becomes harder.
- Object creation is mixed with business logic.

### With Dependency Injection

```java
@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }

    public void createOrder() {
        repository.save();
    }
}
```

Spring creates and injects the required dependency.

### 13.1 Types of Dependency Injection

#### Constructor Injection

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
}
```

Advantages:

- Dependencies are explicit.
- Supports immutable fields.
- Makes unit testing easier.
- Required dependencies cannot be omitted during construction.
- Helps identify classes with too many dependencies.

This is generally the recommended approach for required dependencies.

#### Setter Injection

```java
@Service
public class OrderService {

    private NotificationService notificationService;

    @Autowired
    public void setNotificationService(
            NotificationService notificationService) {

        this.notificationService = notificationService;
    }
}
```

Useful for optional or replaceable dependencies.

#### Field Injection

```java
@Service
public class OrderService {

    @Autowired
    private OrderRepository orderRepository;
}
```

This is generally discouraged because:

- Dependencies are hidden.
- Unit testing is harder without Spring.
- Fields cannot be declared final.
- Object construction does not clearly express required dependencies.

### 13.2 Spring IoC Container

Spring manages application objects called beans.

Important concepts:

- `ApplicationContext`.
- Bean creation.
- Dependency resolution.
- Bean lifecycle.
- Component scanning.
- Configuration classes.
- Bean scopes.

Example:

```java
@Configuration
public class ApplicationConfig {

    @Bean
    public PaymentGateway paymentGateway() {
        return new StripePaymentAdapter();
    }
}
```

Spring registers the returned object as a bean.

### 13.3 Dependency Inversion vs Dependency Injection

These concepts are related but different.

| Dependency Inversion Principle | Dependency Injection |
|---|---|
| Design principle | Implementation technique |
| High-level modules depend on abstractions | Dependencies are supplied externally |
| Reduces coupling | Helps implement loose coupling |
| Guides architecture | Manages object dependencies |

Example:

The `OrderService` depends on an `OrderRepository` interface. Spring injects a concrete implementation at runtime.

### Advantages

- Loose coupling.
- Easier testing.
- Replaceable implementations.
- Centralized object lifecycle management.
- Better modularity.

---

## 14. Separation of Concerns (SoC)

Separation of Concerns is a design principle that divides software into distinct responsibilities.

Each component should focus on a clearly defined concern.

### Example

In an order application:

| Component | Concern |
|---|---|
| Controller | HTTP request and response |
| Service | Application workflow |
| Domain Model | Business rules and invariants |
| Repository | Persistence |
| Mapper | Object conversion |
| Validator | Input or business validation |
| Security Component | Authentication and authorization |
| Event Publisher | Event communication |

### Poor Design

```java
@RestController
public class OrderController {

    @Autowired
    private EntityManager entityManager;

    @PostMapping("/orders")
    public String createOrder(
            @RequestBody Order order) {

        // Validate order

        // Check customer

        // Calculate discount

        // Process payment

        // Save to database

        // Send notification

        // Return HTTP response

        return "Created";
    }
}
```

This controller has too many responsibilities.

### Better Design

```text
OrderController
      |
      v
OrderApplicationService
      |
      +---- OrderValidator
      |
      +---- PricingService
      |
      +---- PaymentService
      |
      +---- OrderRepository
      |
      +---- OrderEventPublisher
```

Each component owns a specific responsibility.

### Benefits

- Easier maintenance.
- Better readability.
- Independent testing.
- Reduced coupling.
- Better reusability.
- Easier debugging.
- Parallel development by multiple teams.

### Separation of Concerns vs Single Responsibility Principle

These concepts are closely related but not identical.

| Separation of Concerns | Single Responsibility Principle |
|---|---|
| Broad architectural principle | Class/module design principle |
| Divides a system into distinct concerns | Gives a class one reason to change |
| Applies across layers and modules | Commonly applied to classes and components |

---

## 15. How These Architecture Concepts Work Together

These architectural styles and design patterns are not mutually exclusive.

A large Spring Boot application may combine them.

Example:

```text
                 Spring Boot Application
                          |
                  Presentation Layer
                          |
                    REST Controller
                          |
                   Inbound Adapter
                          |
                   CreateOrderUseCase
                          |
                   Application Service
                          |
             +------------+------------+
             |            |            |
             v            v            v
       Order Domain   Payment Port   Inventory Port
             |            |            |
             v            v            v
       Order Rules   Payment Adapter  Inventory Adapter
                          |
                    External Systems
                          |
             +------------+------------+
             |                         |
             v                         v
        JPA Repository             Kafka Adapter
             |
             v
          Database
```

Possible mapping:

| Architecture / Pattern | Role in the Application |
|---|---|
| Layered Architecture | Organizes controllers, services, and repositories |
| Clean Architecture | Keeps business logic independent of frameworks |
| Hexagonal Architecture | Uses ports and adapters for external communication |
| DDD | Models complex business concepts and rules |
| Modular Monolith | Organizes business capabilities into modules |
| Repository Pattern | Abstracts persistence |
| Specification Pattern | Builds reusable dynamic query conditions |
| Strategy Pattern | Selects interchangeable business algorithms |
| Factory Pattern | Centralizes object creation |
| Dependency Injection | Supplies dependencies through Spring |
| Separation of Concerns | Keeps responsibilities focused |

---

## 16. Choosing the Right Architecture

Architecture should be selected based on business complexity, team size, deployment requirements, and long-term maintenance needs.

| Application Type | Suggested Approach |
|---|---|
| Simple CRUD application | Layered Architecture |
| Standard Spring Boot enterprise application | Controller-Service-Repository |
| Complex business logic | Clean Architecture or DDD |
| Multiple external integrations | Hexagonal Architecture |
| Large application with multiple business modules | Modular Monolith |
| Independently deployable business capabilities | Microservices, when justified |
| Dynamic filtering and search | Specification Pattern |
| Multiple interchangeable algorithms | Strategy Pattern |
| Conditional object creation | Factory Pattern |

### Practical Recommendation

Start with a simple architecture that solves the current problem.

Introduce additional abstractions when they provide measurable benefits:

- Use layered architecture for straightforward applications.
- Use modular boundaries when business capabilities grow.
- Use Clean or Hexagonal Architecture when business logic must remain independent of infrastructure.
- Use DDD when domain complexity justifies it.
- Use microservices only when independent deployment, scaling, or ownership requirements justify distributed-system complexity.

Avoid applying every design pattern to every project.

---

## 17. Common Architecture Anti-Patterns

### 17.1 God Class

One class contains too many responsibilities.

**Problem:** Difficult to test, maintain, and modify.

**Solution:** Split responsibilities into focused components.

### 17.2 Fat Controller

Controllers contain business logic and database operations.

**Problem:** HTTP concerns become mixed with business rules.

**Solution:** Move business workflows into services or use cases.

### 17.3 Fat Service

One service manages unrelated business capabilities.

**Problem:** High coupling and poor cohesion.

**Solution:** Split the service based on business responsibility.

### 17.4 Anemic Domain Model

Domain entities contain only fields and getters/setters, while all business rules exist in service classes.

**Problem:** Business invariants are scattered and domain behavior is not encapsulated.

**Solution:** For complex domains, move appropriate business rules into entities, value objects, and domain services.

**Note:** An anemic model is not automatically wrong for simple CRUD applications.

### 17.5 Shared Database Coupling

Multiple modules or services directly modify each other's tables.

**Problem:** Schema changes become risky and module boundaries are weakened.

**Solution:** Establish data ownership and communicate through defined interfaces or events.

### 17.6 Overengineering

Creating excessive interfaces, factories, wrappers, and abstractions without meaningful variation or business need.

**Problem:** More complexity without proportional benefits.

**Solution:** Introduce abstractions when they protect boundaries, support variation, or improve testability.

### 17.7 Circular Dependencies

Two or more components depend on each other directly or indirectly.

Example:

```text
OrderService
    |
    v
PaymentService
    |
    v
OrderService
```

**Problem:** Difficult object creation, testing, and maintenance.

**Solution:** Extract a shared abstraction, introduce domain events, or redesign responsibilities.

### 17.8 Big Ball of Mud

The application has no meaningful architectural boundaries.

**Problem:** Every module can access and modify everything else.

**Solution:** Introduce modular boundaries, ownership rules, and architecture tests.

---

## 18. Interview Questions and Answers

### Q1. What is layered architecture?

Layered architecture organizes an application into logical layers such as presentation, business, persistence, and database. Each layer has a defined responsibility.

### Q2. What is the responsibility of the controller layer?

The controller handles HTTP requests, request validation, service invocation, and HTTP responses. It should not contain complex business logic.

### Q3. Why should business logic be placed in the service layer?

The service layer coordinates business operations independently of HTTP request handling and database-specific implementation details.

### Q4. What is Clean Architecture?

Clean Architecture separates domain and application business rules from external frameworks, databases, and delivery mechanisms. Dependencies point inward toward business logic.

### Q5. What is the Dependency Rule in Clean Architecture?

Inner layers must not depend on outer layers. Infrastructure details should implement interfaces defined by inner layers rather than being directly depended upon by business logic.

### Q6. What is Hexagonal Architecture?

Hexagonal Architecture uses ports and adapters to isolate the application core from external systems. Ports define communication contracts, and adapters implement them.

### Q7. What is the difference between Clean and Hexagonal Architecture?

Clean Architecture emphasizes dependency direction and concentric layers. Hexagonal Architecture emphasizes ports and adapters. Both protect business logic from infrastructure dependencies.

### Q8. What is Domain-Driven Design?

DDD is an approach that models software around business concepts, language, rules, and boundaries. It is particularly useful for complex business domains.

### Q9. What is a bounded context?

A bounded context defines the boundary within which a particular domain model and its terminology have a consistent meaning.

### Q10. What is an aggregate in DDD?

An aggregate is a group of related domain objects treated as a consistency boundary. External access is controlled through its aggregate root.

### Q11. What is the difference between an entity and a value object?

An entity is identified by its identity, while a value object is defined by its attributes and is generally immutable.

### Q12. What is a domain event?

A domain event represents an important business fact that has occurred, such as `OrderPlaced` or `PaymentCompleted`.

### Q13. What is a modular monolith?

A modular monolith is a single deployable application divided into well-defined modules with controlled dependencies and responsibilities.

### Q14. What is the difference between a modular monolith and microservices?

A modular monolith has internally separated modules deployed together. Microservices are independently deployable services that communicate through network or messaging mechanisms.

### Q15. What is the Repository pattern?

The Repository pattern abstracts persistence operations behind an interface so that business or application logic does not directly depend on database implementation details.

### Q16. What is the Specification pattern?

The Specification pattern encapsulates reusable conditions. In Spring Data JPA, it is often used to compose dynamic queries from optional filters.

### Q17. What is the Strategy pattern?

The Strategy pattern encapsulates interchangeable algorithms behind a common interface. It helps replace large conditional blocks with independently implemented behaviors.

### Q18. What is the Factory pattern?

The Factory pattern encapsulates object creation and hides concrete object selection from the client.

### Q19. What is the difference between Factory and Strategy?

Factory focuses on creating or selecting an object. Strategy focuses on selecting and executing interchangeable behavior.

### Q20. What is Dependency Injection?

Dependency Injection supplies an object's dependencies externally instead of making the object create those dependencies itself.

### Q21. What is the difference between IoC and DI?

Inversion of Control is the broader principle of transferring control of object creation and lifecycle to a container or framework. Dependency Injection is one way of implementing it.

### Q22. Why is constructor injection preferred in Spring?

Constructor injection makes required dependencies explicit, supports final fields, improves unit testing, and ensures dependencies are supplied during object creation.

### Q23. What is the Dependency Inversion Principle?

High-level modules should not depend directly on low-level modules. Both should depend on abstractions.

### Q24. What is Separation of Concerns?

It is the principle of dividing software into components with distinct responsibilities so that each component focuses on a particular concern.

### Q25. Can Clean Architecture and DDD be used together?

Yes. DDD helps model the business domain, while Clean Architecture organizes dependencies so that business logic remains independent of infrastructure.

### Q26. Can Hexagonal Architecture be implemented in Spring Boot?

Yes. Define application ports as interfaces, implement them through Spring-managed adapters, and use dependency injection to connect the components.

### Q27. Is Controller-Service-Repository architecture enough for every enterprise application?

Not necessarily. It works well for many applications, but complex domains may benefit from explicit use cases, domain models, modular boundaries, and ports and adapters.

### Q28. How would you design a large enterprise backend?

I would first identify business capabilities and domain boundaries. I would establish clear module ownership, define application use cases, isolate infrastructure behind interfaces where necessary, and use appropriate patterns for persistence, integrations, and business-rule variation. I would start with a modular monolith unless independent deployment or scaling requirements justify microservices.

---

## 19. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Layered Architecture | Organizes the application into logical layers |
| Controller | Handles HTTP requests and responses |
| Service | Coordinates business workflows |
| Repository | Handles persistence |
| Clean Architecture | Dependencies point toward the business core |
| Dependency Rule | Inner layers do not depend on outer layers |
| Hexagonal Architecture | Uses ports and adapters |
| Inbound Port | Defines operations offered by the application |
| Outbound Port | Defines external capabilities required by the application |
| Adapter | Connects an external technology to a port |
| DDD | Models software around the business domain |
| Entity | Object with identity |
| Value Object | Object defined by attributes |
| Aggregate | Consistency boundary for related domain objects |
| Aggregate Root | Controls access to an aggregate |
| Domain Event | Represents an important business occurrence |
| Bounded Context | Boundary of a consistent domain model |
| Modular Monolith | One deployment with independent logical modules |
| Repository Pattern | Abstracts data persistence |
| Specification Pattern | Encapsulates reusable query conditions |
| Strategy Pattern | Encapsulates interchangeable algorithms |
| Factory Pattern | Encapsulates object creation |
| Dependency Injection | Supplies dependencies externally |
| IoC | Transfers control to a framework or container |
| Separation of Concerns | Keeps responsibilities distinct |
| High Cohesion | Groups related responsibilities |
| Low Coupling | Minimizes dependencies between components |

## 20. Key Takeaways

- Layered architecture is a practical starting point for most Spring Boot applications.
- Controller-Service-Repository separates HTTP handling, business logic, and persistence.
- Clean Architecture protects business logic by enforcing inward dependency direction.
- Hexagonal Architecture isolates the application core through ports and adapters.
- DDD helps model complex business domains using entities, value objects, aggregates, domain events, and bounded contexts.
- A modular monolith provides strong internal boundaries without introducing distributed-system complexity.
- The Repository pattern abstracts persistence.
- The Specification pattern supports reusable dynamic query construction.
- The Strategy pattern makes algorithms interchangeable.
- The Factory pattern centralizes object creation.
- Dependency Injection reduces coupling and improves testability.
- Separation of Concerns improves maintainability and makes systems easier to evolve.
- Architecture and design patterns should solve actual problems rather than introduce unnecessary complexity.

**Most important SDE-2 interview topics:** Layered vs Clean vs Hexagonal Architecture, Dependency Inversion, DDD aggregates and bounded contexts, Modular Monolith vs Microservices, Repository vs DAO, Specification, Strategy vs Factory, and Constructor Injection.


# 4.7 Asynchronous Backend Engineering

## 1. Introduction to Asynchronous Backend Engineering

Asynchronous backend engineering is the practice of executing operations independently without forcing the calling thread to wait until every operation completes.

In a synchronous application, a request generally waits for each operation to finish before continuing.

In an asynchronous application, long-running or independent operations can execute in separate threads or through background processing mechanisms.

### Synchronous Processing

Example: An API receives an order request and performs multiple operations sequentially.

```text
Client
  |
  v
Order API
  |
  v
Save Order
  |
  v
Process Payment
  |
  v
Send Email
  |
  v
Return Response
```

The API response waits for all operations to complete.

### Asynchronous Processing

```text
Client
  |
  v
Order API
  |
  +------> Save Order
  |
  +------> Submit Payment Task
  |
  +------> Submit Email Task
  |
  v
Return Response

Background Workers
  |
  +------> Process Payment
  |
  +------> Send Email
```

The API can return after accepting the background work, depending on the business requirements.

### Why Asynchronous Processing Is Needed

- Improve API response time.
- Handle long-running operations.
- Process independent tasks concurrently.
- Improve throughput for I/O-bound workloads.
- Prevent request threads from waiting unnecessarily.
- Handle background jobs.
- Integrate with external services.
- Process events independently.

### Common Use Cases

| Use Case | Asynchronous Operation |
|---|---|
| E-commerce | Send order confirmation email |
| Banking | Generate transaction reports |
| Telecom | Process network alarms |
| Healthcare | Process uploaded documents |
| Notification system | Send SMS, email, and push notifications |
| Analytics | Generate dashboards and reports |
| File processing | Convert large files |
| Enterprise integration | Publish and consume events |

**Important:** Asynchronous execution does not automatically make an operation faster. It changes how work is scheduled and how the calling thread waits. It introduces concurrency, resource-management, and failure-handling responsibilities.

---

## 2. Synchronous vs Asynchronous Processing

### Synchronous Execution

The caller waits until the operation completes.

```java
public String processOrder() {

    saveOrder();

    sendEmail();

    generateInvoice();

    return "Order processed";
}
```

Execution:

```text
Thread-1:
Save Order ---- Send Email ---- Generate Invoice ---- Return
```

### Asynchronous Execution

The caller submits work to another execution mechanism and continues without waiting for that work to finish.

```java
public String processOrder() {

    saveOrder();

    sendEmailAsync();

    generateInvoice();

    return "Order processing started";
}
```

Execution:

```text
Request Thread:
Save Order -------- Generate Invoice -------- Return
       |
       +----> Background Thread: Send Email
```

### Comparison

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Caller waits | Yes | Not necessarily |
| Execution | Usually sequential | May execute independently |
| Thread usage | Caller thread performs work | Work may execute on another thread |
| Response time | May increase with operation duration | Can be reduced if work is deferred |
| Complexity | Usually simpler | Higher |
| Error handling | Direct exception propagation | Requires asynchronous error handling |
| Use case | Operations requiring immediate results | Independent or deferred operations |

### Important Distinction

Asynchronous and parallel processing are different concepts.

- Asynchronous execution means the caller does not have to wait for an operation to complete.
- Concurrent execution means multiple tasks can make progress during overlapping periods.
- Parallel execution means multiple tasks execute simultaneously on different processing resources.

An asynchronous task may execute later on a single worker thread without parallel execution.

---

## 3. Spring @Async

Spring provides the `@Async` annotation to execute methods asynchronously using a Spring-managed task executor.

Instead of executing the annotated method directly on the calling thread, Spring submits the invocation to an executor.

### 3.1 Enable Asynchronous Processing

```java
@Configuration
@EnableAsync
public class AsyncConfig {
}
```

`@EnableAsync` enables Spring's asynchronous method execution support.

### 3.2 Create an Asynchronous Service

```java
@Service
public class NotificationService {

    @Async
    public void sendEmail(String email) {

        System.out.println(
                "Executing on: " +
                Thread.currentThread().getName()
        );

        // Send email using an external provider.
    }
}
```

### 3.3 Invoke the Async Method

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final NotificationService notificationService;

    public void createOrder() {

        // Save order synchronously.

        notificationService.sendEmail(
                "customer@example.com"
        );

        // Continue without waiting for email processing.
    }
}
```

The email task is submitted to the configured executor.

### 3.4 How @Async Works Internally

Spring commonly implements `@Async` using proxies.

```text
Caller
  |
  v
Spring Proxy
  |
  v
Task Executor
  |
  v
Worker Thread
  |
  v
Actual Async Method
```

The proxy intercepts the method invocation and submits the task to an executor.

### 3.5 Important Limitations of @Async

#### Self-Invocation Problem

Calling an asynchronous method from another method in the same class generally bypasses the Spring proxy.

Incorrect:

```java
@Service
public class ReportService {

    public void generateReports() {

        generateReportAsync();
    }

    @Async
    public void generateReportAsync() {

        // Background processing
    }
}
```

The call to `generateReportAsync()` is a direct internal method call. It does not pass through the Spring proxy.

Correct:

```java
@Service
public class ReportService {

    private final AsyncReportService asyncReportService;

    public ReportService(
            AsyncReportService asyncReportService) {

        this.asyncReportService = asyncReportService;
    }

    public void generateReports() {

        asyncReportService.generateReportAsync();
    }
}
```

```java
@Service
public class AsyncReportService {

    @Async
    public void generateReportAsync() {

        // Background processing
    }
}
```

#### Method Visibility

In the default proxy-based configuration, `@Async` is intended for externally invoked methods that can be intercepted by the Spring proxy. Public methods on Spring-managed beans are the safest conventional choice.

#### Return Types

Supported return types include:

- `void`.
- `Future<T>`.
- `CompletableFuture<T>`.

For new application code, `CompletableFuture<T>` is often more flexible than `Future<T>`.

#### Exception Handling

Exceptions thrown from a `void` asynchronous method cannot be returned to the original caller.

Use `AsyncUncaughtExceptionHandler` or handle exceptions inside the asynchronous method.

#### Transaction Context

An asynchronous task executes on a different thread. The caller's thread-bound transaction context is not automatically propagated.

If the asynchronous method requires a database transaction, define an appropriate transaction boundary inside that method.

---

## 4. CompletableFuture

`CompletableFuture` is a Java concurrency API introduced in Java 8.

It represents a result that may become available in the future and supports asynchronous task execution, composition, combination, and exception handling.

It is more flexible than the traditional `Future` interface.

### 4.1 Future vs CompletableFuture

| Feature | Future | CompletableFuture |
|---|---|---|
| Retrieve result | `get()` | `get()` / `join()` |
| Asynchronous execution | Supported through executor submission | Supported |
| Callback handling | Limited | Rich callback methods |
| Task chaining | Not directly supported | Supported |
| Combining tasks | Limited | Supported |
| Exception handling | Limited | `exceptionally()`, `handle()` |
| Manual completion | Not generally supported | Supported |

### 4.2 Basic CompletableFuture

```java
import java.util.concurrent.CompletableFuture;

public class AsyncExample {

    public static void main(String[] args) {

        CompletableFuture<String> future =
                CompletableFuture.supplyAsync(() -> {

                    return "Order processed";

                });

        System.out.println(future.join());
    }
}
```

`supplyAsync()` executes a task asynchronously and returns a `CompletableFuture`.

If no executor is supplied, it generally uses the common `ForkJoinPool`.

### 4.3 runAsync vs supplyAsync

**runAsync()**

Used when the task does not return a result.

```java
CompletableFuture<Void> future =
        CompletableFuture.runAsync(() -> {

            System.out.println("Sending notification");

        });
```

**supplyAsync()**

Used when the task returns a result.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            return "Payment successful";

        });
```

### 4.4 thenApply()

Transforms the result of a completed stage.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "order-101")
                .thenApply(orderId ->
                        "Processed: " + orderId
                );

System.out.println(future.join());
```

Conceptually:

```text
Task A
  |
  v
Transform Result
  |
  v
Final Result
```

### 4.5 thenAccept()

Consumes a result without returning another value.

```java
CompletableFuture.supplyAsync(() -> "Order created")
        .thenAccept(result -> {

            System.out.println(result);

        });
```

### 4.6 thenRun()

Executes another action after the previous stage completes, without receiving its result.

```java
CompletableFuture.supplyAsync(() -> "Order created")
        .thenRun(() -> {

            System.out.println("Processing completed");

        });
```

### 4.7 thenCompose()

Combines dependent asynchronous operations.

Use it when the next operation itself returns a `CompletableFuture`.

Example:

```java
public CompletableFuture<String> getOrder(Long orderId) {

    return CompletableFuture.supplyAsync(() -> {

        return "Order-" + orderId;

    });
}

public CompletableFuture<String> getPayment(String orderId) {

    return CompletableFuture.supplyAsync(() -> {

        return "Payment for " + orderId;

    });
}
```

Compose:

```java
CompletableFuture<String> result =
        getOrder(101L)
                .thenCompose(this::getPayment);
```

Without `thenCompose()`, using `thenApply()` would produce a nested future:

```java
CompletableFuture<CompletableFuture<String>>
```

With `thenCompose()`, the nested future is flattened:

```java
CompletableFuture<String>
```

### 4.8 thenCombine()

Combines the results of two independent asynchronous operations.

```java
CompletableFuture<String> orderFuture =
        CompletableFuture.supplyAsync(() -> "Order-101");

CompletableFuture<String> paymentFuture =
        CompletableFuture.supplyAsync(() -> "Payment-Completed");

CompletableFuture<String> result =
        orderFuture.thenCombine(
                paymentFuture,
                (order, payment) ->
                        order + " : " + payment
        );

System.out.println(result.join());
```

Both tasks can execute independently.

```text
              Start
                |
       +--------+--------+
       |                 |
       v                 v
   Order Task       Payment Task
       |                 |
       +--------+--------+
                |
                v
          thenCombine()
                |
                v
          Combined Result
```

### 4.9 allOf()

Waits for multiple futures to complete.

```java
CompletableFuture<Void> future1 =
        CompletableFuture.runAsync(() -> processOrder());

CompletableFuture<Void> future2 =
        CompletableFuture.runAsync(() -> processPayment());

CompletableFuture<Void> future3 =
        CompletableFuture.runAsync(() -> sendNotification());

CompletableFuture<Void> all =
        CompletableFuture.allOf(
                future1,
                future2,
                future3
        );

all.join();
```

`allOf()` returns `CompletableFuture<Void>`. It does not automatically return a collection of the individual results.

For result collection:

```java
CompletableFuture<String> f1 =
        CompletableFuture.supplyAsync(() -> "A");

CompletableFuture<String> f2 =
        CompletableFuture.supplyAsync(() -> "B");

CompletableFuture<String> f3 =
        CompletableFuture.supplyAsync(() -> "C");

List<CompletableFuture<String>> futures =
        List.of(f1, f2, f3);

CompletableFuture<List<String>> results =
        CompletableFuture.allOf(
                futures.toArray(new CompletableFuture[0])
        ).thenApply(ignored ->
                futures.stream()
                        .map(CompletableFuture::join)
                        .toList()
        );
```

### 4.10 anyOf()

Completes when any one of the supplied futures completes.

```java
CompletableFuture<Object> fastest =
        CompletableFuture.anyOf(
                future1,
                future2,
                future3
        );
```

This is useful when multiple independent providers can return an acceptable result.

It does not automatically cancel the remaining tasks.

### 4.11 Exception Handling

#### exceptionally()

Provides a fallback result if the previous stage completes exceptionally.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            if (true) {
                throw new RuntimeException("Payment failed");
            }

            return "SUCCESS";

        }).exceptionally(ex -> {

            return "FAILED";

        });
```

#### handle()

Processes both successful and exceptional completion.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "SUCCESS")
                .handle((result, exception) -> {

                    if (exception != null) {
                        return "FAILED";
                    }

                    return result;
                });
```

#### whenComplete()

Observes completion without replacing the result under normal execution.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "SUCCESS")
                .whenComplete((result, exception) -> {

                    if (exception != null) {
                        System.out.println(exception.getMessage());
                    } else {
                        System.out.println(result);
                    }
                });
```

### 4.12 get() vs join()

| Method | Behavior |
|---|---|
| `get()` | Blocks and throws checked exceptions such as `ExecutionException` and `InterruptedException` |
| `join()` | Blocks and throws unchecked `CompletionException` when the task fails |

Both methods block the calling thread until completion.

### 4.13 Async vs Non-Async Continuations

```java
future.thenApply(result -> transform(result));
```

The continuation may execute on the thread completing the previous stage.

```java
future.thenApplyAsync(result -> transform(result));
```

The continuation is submitted to an asynchronous execution facility.

An explicit executor can be supplied:

```java
future.thenApplyAsync(
        result -> transform(result),
        executor
);
```

This is important when separating workloads or avoiding unwanted use of the common pool.

---

## 5. Executor Configuration

An Executor controls how submitted tasks are executed.

In Java, the `Executor` and `ExecutorService` APIs provide abstractions for managing asynchronous task execution.

Spring provides `ThreadPoolTaskExecutor` as a convenient integration with its task execution infrastructure.

### 5.1 Why Executor Configuration Matters

Without proper configuration, asynchronous workloads may:

- Create too many threads.
- Exhaust memory.
- Increase context-switching overhead.
- Saturate CPU resources.
- Reject tasks unexpectedly.
- Increase request latency.

A bounded and appropriately sized executor helps control concurrency.

### 5.2 ThreadPoolTaskExecutor Configuration

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "taskExecutor")
    public ThreadPoolTaskExecutor taskExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);

        executor.setMaxPoolSize(10);

        executor.setQueueCapacity(100);

        executor.setKeepAliveSeconds(60);

        executor.setThreadNamePrefix("async-");

        executor.setRejectedExecutionHandler(
                new ThreadPoolExecutor.AbortPolicy()
        );

        executor.setWaitForTasksToCompleteOnShutdown(true);

        executor.setAwaitTerminationSeconds(30);

        executor.initialize();

        return executor;
    }
}
```

### 5.3 Executor Parameters

| Parameter | Meaning |
|---|---|
| Core pool size | Number of core worker threads maintained by the pool |
| Maximum pool size | Maximum number of worker threads |
| Queue capacity | Maximum number of tasks waiting in the queue |
| Keep-alive time | Idle time after which excess threads may be removed |
| Thread name prefix | Prefix used for worker thread names |
| Rejection policy | Defines what happens when tasks cannot be accepted |
| Shutdown wait | Allows submitted tasks time to complete during shutdown |

### 5.4 How ThreadPoolTaskExecutor Works

For the standard Java `ThreadPoolExecutor` behavior used by Spring's executor:

1. If the number of workers is below the core pool size, a new worker is created.
2. Otherwise, the task is placed in the queue if capacity is available.
3. If the queue is full and the worker count is below the maximum, another worker is created.
4. If the queue is full and the maximum worker count is reached, the rejection policy is applied.

Example:

```text
Core Pool Size: 5
Maximum Pool Size: 10
Queue Capacity: 100

Incoming Tasks
      |
      v
5 Core Workers Available?
      |
      +---- Yes ---> Create Core Worker
      |
      +---- No
             |
             v
       Queue Has Space?
             |
             +---- Yes ---> Add to Queue
             |
             +---- No
                    |
                    v
          Worker Count < 10?
                    |
                    +---- Yes ---> Create Extra Worker
                    |
                    +---- No
                           |
                           v
                    Reject Task
```

### 5.5 Using a Named Executor with @Async

```java
@Service
public class ReportService {

    @Async("taskExecutor")
    public CompletableFuture<String> generateReport() {

        String result = "Report generated";

        return CompletableFuture.completedFuture(result);
    }
}
```

Named executors allow different workloads to use different thread pools.

Example:

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("emailExecutor")
    public Executor emailExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(3);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("email-");

        executor.initialize();

        return executor;
    }

    @Bean("reportExecutor")
    public Executor reportExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(4);
        executor.setQueueCapacity(20);
        executor.setThreadNamePrefix("report-");

        executor.initialize();

        return executor;
    }
}
```

Usage:

```java
@Async("emailExecutor")
public void sendEmail() {
    // Email processing
}

@Async("reportExecutor")
public void generateReport() {
    // Report processing
}
```

### 5.6 Rejection Policies

Java provides several rejection policies:

| Policy | Behavior |
|---|---|
| AbortPolicy | Throws `RejectedExecutionException` |
| CallerRunsPolicy | Runs the task on the submitting thread |
| DiscardPolicy | Silently discards the task |
| DiscardOldestPolicy | Removes the oldest queued task and retries submission |

For business-critical tasks, silently discarding work is generally unsafe.

Choose a policy based on whether the caller can safely absorb work, whether the task can be retried, and whether task loss is acceptable.

---

## 6. Scheduling

Scheduling is the mechanism of executing tasks at a particular time or at regular intervals.

Examples:

- Generate daily reports.
- Delete expired sessions.
- Synchronize external data.
- Process pending records.
- Clean temporary files.
- Check service health.
- Trigger recurring billing.

### 6.1 Enable Scheduling

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {
}
```

`@EnableScheduling` enables Spring's scheduled method processing.

### 6.2 @Scheduled

Spring provides the `@Scheduled` annotation for recurring or delayed task execution.

#### Fixed Rate

Runs at a fixed interval measured from the start time of one execution to the start time of the next.

```java
@Component
public class ReportScheduler {

    @Scheduled(fixedRate = 5000)
    public void generateReport() {

        System.out.println("Generating report");
    }
}
```

The configured interval is 5 seconds.

#### Fixed Delay

Waits for the previous execution to complete before measuring the delay to the next execution.

```java
@Scheduled(fixedDelay = 5000)
public void cleanup() {

    System.out.println("Cleaning temporary data");
}
```

#### Initial Delay

Delays the first execution after scheduling begins.

```java
@Scheduled(
        fixedDelay = 5000,
        initialDelay = 10000
)
public void synchronizeData() {

    System.out.println("Synchronizing data");
}
```

#### Cron Expression

Runs at specified calendar times.

```java
@Scheduled(cron = "0 0 2 * * *")
public void dailyReport() {

    System.out.println("Daily report generation");
}
```

This runs daily at 2:00 AM according to the configured time zone.

### 6.3 Cron Expression Format

Spring cron expressions generally contain six fields:

```text
Second Minute Hour Day-of-Month Month Day-of-Week
```

Example:

```text
0 30 9 * * MON-FRI
```

Meaning: Run at 9:30 AM every weekday.

Common examples:

| Cron Expression | Meaning |
|---|---|
| `0 0 2 * * *` | Every day at 2 AM |
| `0 0 * * * *` | Every hour |
| `0 */5 * * * *` | Every five minutes |
| `0 30 9 * * MON-FRI` | Weekdays at 9:30 AM |
| `0 0 0 1 * *` | First day of every month at midnight |

### 6.4 Configure Time Zone

```java
@Scheduled(
        cron = "0 0 2 * * *",
        zone = "Asia/Kolkata"
)
public void dailyReport() {

    // Execute at 2 AM Indian Standard Time.
}
```

### 6.5 Fixed Rate vs Fixed Delay vs Cron

| Feature | fixedRate | fixedDelay | cron |
|---|---|---|---|
| Scheduling basis | Start-to-start interval | Completion-to-next-start delay | Calendar expression |
| Typical use | Periodic polling | Cleanup after completion | Specific scheduled times |
| Calendar control | No | No | Yes |

### 6.6 Important Scheduling Considerations

- Scheduled methods should not perform excessively long operations on a limited scheduler thread.
- Configure an appropriate scheduler pool when tasks may overlap or execute independently.
- Protect critical jobs against duplicate execution across multiple application instances.
- Handle exceptions explicitly.
- Use the correct time zone.
- Consider missed executions during application downtime.
- Avoid relying on an in-memory scheduler for durable job execution.

---

## 7. Event Listeners

An event listener is a component that receives and processes an event when it is published.

Spring supports event-driven communication within an application using its application event mechanism.

### 7.1 Basic Event Listener

```java
@Component
public class OrderEventListener {

    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {

        System.out.println(
                "Order created: " + event.orderId()
        );
    }
}
```

The listener executes when a matching event is published.

### 7.2 Multiple Listeners

A single event can be consumed by multiple listeners.

```text
                 OrderCreatedEvent
                         |
           +-------------+-------------+
           |             |             |
           v             v             v
      Email Listener  Audit Listener  Analytics Listener
```

Each listener handles a different responsibility.

### 7.3 Asynchronous Event Listener

By default, Spring application event listeners execute synchronously in the publishing thread.

To execute a listener asynchronously, use `@Async` and enable asynchronous processing.

```java
@Component
public class OrderEventListener {

    @Async("taskExecutor")
    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {

        // Send notification asynchronously.
    }
}
```

Important considerations:

- The event publisher does not wait for the asynchronous listener to finish.
- Exceptions are not propagated normally to the publisher.
- The listener's transaction behavior must be designed separately.
- The event is not automatically persisted for recovery.
- An in-memory application event is not a durable message.

---

## 8. Application Events

Spring application events allow different components inside the same application to communicate without directly depending on each other.

### 8.1 Define an Event

A Java record is suitable for representing an immutable event.

```java
public record OrderCreatedEvent(
        Long orderId,
        Long customerId,
        LocalDateTime createdAt
) {
}
```

### 8.2 Publish an Event

Spring provides `ApplicationEventPublisher`.

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final ApplicationEventPublisher eventPublisher;

    public void createOrder() {

        // Save order to database.

        OrderCreatedEvent event =
                new OrderCreatedEvent(
                        101L,
                        501L,
                        LocalDateTime.now()
                );

        eventPublisher.publishEvent(event);
    }
}
```

### 8.3 Listen to an Event

```java
@Component
public class OrderAuditListener {

    @EventListener
    public void handle(OrderCreatedEvent event) {

        System.out.println(
                "Audit order: " + event.orderId()
        );
    }
}
```

### 8.4 Transaction-Bound Events

A common problem occurs when an event is published before the database transaction commits.

For example:

1. Order service saves an order.
2. Order service publishes an event.
3. A listener sends a notification.
4. The database transaction fails and rolls back.

The notification may have been sent even though the order was not committed.

Spring provides `@TransactionalEventListener` to bind listener execution to transaction phases.

```java
@Component
public class OrderEventListener {

    @TransactionalEventListener(
            phase = TransactionPhase.AFTER_COMMIT
    )
    public void handleOrderCreated(OrderCreatedEvent event) {

        // Execute after successful transaction commit.
    }
}
```

Common transaction phases:

| Phase | Meaning |
|---|---|
| `BEFORE_COMMIT` | Before the transaction commits |
| `AFTER_COMMIT` | After successful commit |
| `AFTER_ROLLBACK` | After rollback |
| `AFTER_COMPLETION` | After transaction completion, regardless of outcome |

### Important Limitation

`@TransactionalEventListener(AFTER_COMMIT)` is not a durable messaging solution.

If the process crashes after the database commit but before the listener completes, the event may be lost.

For critical business events that must survive process failures, consider the Transactional Outbox pattern or a durable messaging mechanism.

---

## 9. Async Processing

Async processing allows a system to submit work to an independent execution mechanism.

There are several common approaches in Java and Spring Boot.

### 9.1 Spring @Async

Suitable for in-process asynchronous execution.

```java
@Async("taskExecutor")
public CompletableFuture<String> processOrder(Long orderId) {

    return CompletableFuture.completedFuture(
            "Processed " + orderId
    );
}
```

### 9.2 CompletableFuture

Suitable for composing multiple asynchronous operations.

```java
public CompletableFuture<String> loadOrderDetails(
        Long orderId) {

    CompletableFuture<String> orderFuture =
            CompletableFuture.supplyAsync(
                    () -> loadOrder(orderId)
            );

    CompletableFuture<String> paymentFuture =
            CompletableFuture.supplyAsync(
                    () -> loadPayment(orderId)
            );

    return orderFuture.thenCombine(
            paymentFuture,
            (order, payment) -> order + " | " + payment
    );
}
```

For production applications, provide a dedicated executor rather than relying on the common pool by default.

### 9.3 Message Queue-Based Processing

Suitable for distributed and durable background processing.

Example using Kafka:

```text
Order Service
     |
     v
Publish Order Event
     |
     v
Kafka Topic
     |
     v
Notification Consumer
     |
     v
Send Email
```

Advantages:

- Producers and consumers are decoupled.
- Events can be retained according to topic configuration.
- Consumers can process messages independently.
- Work can be retried or replayed subject to consumer design.
- Multiple consumer instances can scale processing.

However, Kafka introduces additional operational and distributed-system complexity.

### Comparison

| Approach | Execution | Durability | Best Use |
|---|---|---|---|
| `@Async` | In-process thread pool | No built-in persistence | Simple background tasks |
| `CompletableFuture` | In-process async stages | No built-in persistence | Composing concurrent operations |
| Spring Events | In-process event dispatch | No built-in persistence | Decoupling application components |
| Kafka | Distributed message processing | Persistent topic storage, subject to configuration | High-volume event-driven systems |
| External Job Scheduler | Scheduled job execution | Depends on scheduler | Recurring and managed background jobs |

---

## 10. Background Jobs

Background jobs are operations executed independently of an active HTTP request.

They are useful for tasks that may take a long time or do not need to finish before an API response is returned.

### Examples

- Generate monthly invoices.
- Process uploaded documents.
- Clean expired sessions.
- Recalculate analytics.
- Send bulk notifications.
- Synchronize external systems.
- Reconcile financial transactions.

### 10.1 Simple Background Job with @Async

```java
@Service
public class InvoiceService {

    @Async("taskExecutor")
    public void generateInvoice(Long customerId) {

        // Fetch customer data.

        // Calculate invoice.

        // Generate PDF.

        // Store invoice.
    }
}
```

### 10.2 Scheduled Background Job

```java
@Component
@RequiredArgsConstructor
public class InvoiceScheduler {

    private final InvoiceService invoiceService;

    @Scheduled(cron = "0 0 1 * * *")
    public void generateMonthlyInvoices() {

        // Find customers requiring invoices.

        // Submit invoice generation tasks.
    }
}
```

### 10.3 Batch Processing

For large datasets, processing everything in one task may create memory and performance problems.

Instead, divide work into batches.

Example:

```java
public void processCustomers() {

    int page = 0;

    int batchSize = 500;

    Page<Customer> customers;

    do {

        customers = customerRepository.findAll(
                PageRequest.of(page, batchSize)
        );

        customers.getContent().forEach(
                customer -> processCustomer(customer)
        );

        page++;

    } while (customers.hasNext());
}
```

For large production workloads, consider Spring Batch.

### 10.4 Spring Batch

Spring Batch is a framework for reliable batch processing.

Important concepts:

| Concept | Meaning |
|---|---|
| Job | Entire batch process |
| Step | Individual phase of a job |
| ItemReader | Reads input records |
| ItemProcessor | Processes records |
| ItemWriter | Writes processed records |
| JobRepository | Stores job execution metadata |
| Chunk Processing | Processes and commits records in groups |
| JobLauncher | Starts a job |

Example:

```text
Invoice Generation Job
        |
        v
Read Customer Records
        |
        v
Process Invoice Data
        |
        v
Write Invoice Records
        |
        v
Job Completed
```

Spring Batch supports features such as chunk processing, restartability, and job execution tracking.

### 10.5 Important Background Job Design Considerations

- Jobs should be idempotent when retries are possible.
- Long-running jobs should expose execution status.
- Failures should be logged with useful identifiers.
- Large workloads should be processed in batches.
- Duplicate job execution should be controlled.
- Critical job state should be persisted.
- Retry and recovery policies should be defined.
- Jobs should support graceful shutdown.

---

## 11. Thread Pool Management

A thread pool is a collection of reusable worker threads that execute submitted tasks.

Creating a new thread for every task can cause significant overhead and resource exhaustion.

A thread pool limits the number of concurrently executing tasks and manages task queuing.

### 11.1 ThreadPoolExecutor

Java provides `ThreadPoolExecutor` for advanced thread pool management.

```java
ExecutorService executor =
        new ThreadPoolExecutor(
                5,
                10,
                60,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(100),
                new ThreadPoolExecutor.AbortPolicy()
        );
```

Parameters:

1. Core pool size: 5.
2. Maximum pool size: 10.
3. Keep-alive time: 60 seconds.
4. Work queue capacity: 100.
5. Rejection policy: AbortPolicy.

### 11.2 Submitting Tasks

```java
executor.submit(() -> {

    System.out.println(
            Thread.currentThread().getName()
    );

    processOrder();

});
```

### 11.3 Shutdown

```java
executor.shutdown();

try {

    if (!executor.awaitTermination(
            30,
            TimeUnit.SECONDS
    )) {

        executor.shutdownNow();
    }

} catch (InterruptedException ex) {

    executor.shutdownNow();

    Thread.currentThread().interrupt();
}
```

Important:

- `shutdown()` stops accepting new tasks while allowing submitted tasks to complete.
- `shutdownNow()` attempts to interrupt running tasks and returns tasks that never started.
- Interruption is cooperative; tasks must respond appropriately.
- Always manage executor lifecycle.

### 11.4 Thread Pool Sizing

The correct thread pool size depends on the workload.

#### CPU-Bound Workloads

Examples:

- Image processing.
- Encryption.
- Complex calculations.
- Data transformation.

These workloads spend most of their time using the CPU.

A starting estimate is:

```text
Thread Pool Size ≈ Number of Available CPU Cores
```

Depending on workload characteristics, a small amount of oversubscription may be useful.

#### I/O-Bound Workloads

Examples:

- Database calls.
- External API calls.
- File operations.
- Network communication.

These tasks spend time waiting for external resources.

A larger thread pool may improve throughput, but only until downstream resources such as database connections or external APIs become saturated.

A commonly used estimation model is:

```text
Threads ≈ Number of CPU Cores
          × (1 + Wait Time / Compute Time)
```

This is only a starting estimate. Actual sizing must be validated through load testing and production metrics.

### 11.5 Thread Pool Metrics

Monitor:

- Active thread count.
- Current pool size.
- Core pool size.
- Maximum pool size.
- Queue size.
- Completed task count.
- Rejected task count.
- Task execution duration.
- Task waiting time.

### 11.6 Thread Pool Exhaustion

Thread pool exhaustion occurs when all workers are busy and queued tasks accumulate.

Symptoms:

- Increasing API latency.
- Tasks waiting for a long time.
- Rejected execution exceptions.
- High memory usage.
- Downstream timeouts.
- Reduced throughput.

Solutions:

- Identify slow operations.
- Set connection and request timeouts.
- Use bounded queues.
- Separate different workload types.
- Optimize database queries.
- Apply backpressure.
- Increase capacity only after checking resource limits.

### 11.7 Avoid Shared Pool Contention

Do not allow unrelated workloads to compete unnecessarily for the same limited thread pool.

Example:

```text
Application
    |
    +---- Email Executor
    |
    +---- Report Executor
    |
    +---- External API Executor
    |
    +---- Data Processing Executor
```

This is known as workload isolation.

---

## 12. Request Timeout Management

A timeout defines the maximum amount of time an operation is allowed to take before the application stops waiting or treats it as failed.

Timeouts are essential for reliable backend systems.

### 12.1 Why Timeouts Are Important

Consider an API that calls an external payment provider.

```text
Client
  |
  v
Order Service
  |
  v
Payment Provider
  |
  v
Response
```

If the payment provider stops responding, the order service may keep waiting.

Without a timeout:

- Request threads remain occupied.
- Thread pools may become exhausted.
- Client requests may remain pending.
- Overall system latency increases.

With a timeout, the service can stop waiting and apply a fallback or error-handling strategy.

### 12.2 Types of Timeouts

| Timeout | Meaning |
|---|---|
| Connection timeout | Maximum time to establish a connection |
| Read timeout | Maximum wait for response data |
| Request timeout | Maximum allowed duration for a request |
| Database query timeout | Maximum time allowed for a database query |
| Transaction timeout | Maximum duration of a transaction |
| Future timeout | Maximum time the caller waits for an asynchronous result |
| Socket timeout | Maximum wait for socket operations, depending on the client configuration |

### 12.3 CompletableFuture Timeout

#### orTimeout()

Completes the future exceptionally if it does not complete within the specified time.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
                () -> callExternalService()
        );

future.orTimeout(
        3,
        TimeUnit.SECONDS
);
```

The future completes exceptionally with a timeout exception if the deadline is exceeded.

#### completeOnTimeout()

Completes the future with a fallback value if the timeout expires.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
                () -> callExternalService()
        );

future.completeOnTimeout(
        "DEFAULT_RESPONSE",
        3,
        TimeUnit.SECONDS
);
```

### Important Limitation

Completing a `CompletableFuture` exceptionally due to timeout does not guarantee that the underlying operation is cancelled.

The external HTTP call or database operation may continue unless the underlying client supports and receives cancellation.

### 12.4 Spring Transaction Timeout

```java
@Transactional(timeout = 5)
public void processPayment() {

    // Database transaction operations.
}
```

This configures a transaction timeout in seconds.

It is not a general-purpose timeout for every operation executed inside the method. It also does not automatically cancel arbitrary external HTTP calls.

### 12.5 HTTP Client Timeout

For production applications, configure timeouts in the HTTP client itself.

Example using Java's built-in `HttpClient`:

```java
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(3))
        .build();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://api.example.com/payments"))
        .timeout(Duration.ofSeconds(5))
        .GET()
        .build();

CompletableFuture<HttpResponse<String>> response =
        client.sendAsync(
                request,
                HttpResponse.BodyHandlers.ofString()
        );
```

The connection timeout controls connection establishment. The request timeout controls the request operation according to the client's semantics.

### 12.6 Timeout Propagation

A backend system often contains multiple downstream calls.

```text
Client Timeout: 10 seconds
        |
        v
API Gateway
        |
        v
Order Service: 8 seconds
        |
        +---- Payment Service: 5 seconds
        |
        +---- Inventory Service: 3 seconds
```

Timeouts should be coordinated across service boundaries.

A downstream operation should generally have less remaining time than the overall request deadline.

Avoid configuring every downstream call with a timeout longer than the caller's remaining deadline.

### 12.7 Timeout vs Retry

Timeout and retry solve different problems.

- Timeout limits how long an operation can take.
- Retry attempts the operation again after a failure.

Combining retries without considering deadlines can make request latency worse.

For example:

```text
Request Deadline: 5 seconds

Attempt 1: 2 seconds
Wait:      500 ms
Attempt 2: 2 seconds
```

The total time already exceeds the original deadline.

Use an overall deadline and ensure retries fit within the remaining time.

---

## 13. Async Processing and Database Transactions

Asynchronous execution introduces important transaction-management considerations.

### 13.1 Transaction Context Is Thread-Bound

Spring's traditional imperative transaction management commonly binds transaction resources to the current thread.

When an asynchronous task runs on another thread, it does not automatically share the caller's transaction.

Example:

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final NotificationService notificationService;

    @Transactional
    public void createOrder() {

        // Save order.

        notificationService.sendNotification();
    }
}
```

```java
@Service
public class NotificationService {

    @Async
    public void sendNotification() {

        // Runs on a separate thread.
    }
}
```

The notification task does not automatically participate in the caller's transaction.

If the async method needs its own database transaction:

```java
@Service
public class NotificationService {

    @Async
    @Transactional
    public void saveNotification() {

        // Executes in the async thread with its own transaction.
    }
}
```

The asynchronous invocation must pass through the relevant Spring proxies for both annotations to apply.

### 13.2 Common Failure Scenario

```text
Order Transaction
       |
       v
Save Order
       |
       v
Submit Async Notification
       |
       v
Order Transaction Rolls Back

Async Thread
       |
       v
Notification Already Sent
```

The notification may have been sent even though the order was rolled back.

### Solutions

- Use `@TransactionalEventListener(AFTER_COMMIT)` for simple transaction-bound in-process notifications.
- Use the Transactional Outbox pattern for critical durable events.
- Use idempotent consumers.
- Avoid performing irreversible external operations inside a database transaction.

---

## 14. Event-Driven Asynchronous Architecture

In an event-driven architecture, components communicate by publishing and consuming events.

Example: An order processing system.

```text
              Order Service
                   |
                   v
             Save Order
                   |
                   v
             Publish Event
                   |
                   v
               Kafka Topic
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
  Payment      Inventory   Notification
  Consumer      Consumer     Consumer
       |           |           |
       v           v           v
 Process       Reserve      Send Email
 Payment       Stock
```

### Benefits

- Loose coupling.
- Independent consumers.
- Better workload isolation.
- Scalable message processing.
- Improved integration between services.

### Challenges

- Duplicate message delivery.
- Message ordering.
- Retry handling.
- Dead-letter queues.
- Eventual consistency.
- Consumer idempotency.
- Distributed tracing.
- Schema evolution.

### Important Principle

Asynchronous messaging usually requires designing for at-least-once delivery and possible duplicate processing, unless the complete system provides stronger guarantees.

Consumers should therefore be idempotent wherever possible.

---

## 15. Java Virtual Threads and Asynchronous Backend Engineering

Java 21 introduced virtual threads as a production feature.

Virtual threads are lightweight threads managed by the Java runtime rather than being directly mapped one-to-one to operating-system threads.

They are particularly useful for applications with many concurrent blocking I/O operations.

### 15.1 Traditional Platform Threads

```java
ExecutorService executor =
        Executors.newFixedThreadPool(20);
```

A limited number of platform threads execute tasks.

### 15.2 Virtual Threads

```java
try (ExecutorService executor =
        Executors.newVirtualThreadPerTaskExecutor()) {

    Future<String> future = executor.submit(() -> {

        return callExternalService();

    });

    System.out.println(future.get());
}
```

Each submitted task can run on a virtual thread.

### 15.3 Spring Boot Virtual Threads

In supported Spring Boot versions and configurations, virtual threads can be enabled using:

```properties
spring.threads.virtual.enabled=true
```

Verify the Spring Boot version and the relevant auto-configuration behavior before relying on this setting.

### Advantages

- Lower memory overhead than large numbers of platform threads.
- Useful for high-concurrency blocking I/O workloads.
- Simplifies thread-per-request programming.
- Reduces the need for complex callback chains in some applications.

### Limitations

- Does not make CPU-intensive operations faster.
- Does not increase database connection capacity.
- Does not remove the need for timeouts.
- Does not remove the need for concurrency limits on downstream resources.
- Does not automatically make code non-blocking.
- Requires attention to blocking libraries and runtime pinning considerations.

### Platform Threads vs Virtual Threads

| Feature | Platform Threads | Virtual Threads |
|---|---|---|
| Management | Operating-system-backed threads | JVM-managed lightweight threads |
| Memory overhead | Generally higher | Generally lower |
| High concurrency | Requires careful pool sizing | Supports many concurrent tasks |
| CPU-intensive workloads | Appropriate | No inherent speed advantage |
| Blocking I/O | Occupies platform thread | Can often unmount from carrier thread |
| Resource limits | Thread pool and OS resources | Downstream resources still need limits |

---

## 16. Production Best Practices

### 16.1 Use Dedicated Executors

Separate unrelated workloads.

Example:

- Email processing.
- Report generation.
- External API calls.
- Data processing.

### 16.2 Use Bounded Queues

Avoid unlimited task queues.

Unbounded queues can cause memory exhaustion when producers submit work faster than workers process it.

### 16.3 Configure Timeouts

Configure:

- HTTP connection timeout.
- HTTP response timeout.
- Database query timeout.
- Transaction timeout.
- Async result timeout.
- Overall request deadline.

### 16.4 Handle Exceptions

Do not silently ignore exceptions in background jobs.

Log failures with:

- Task ID.
- Business entity ID.
- Correlation ID.
- Exception details.
- Retry count.

### 16.5 Use Idempotency

A background task may be executed more than once because of retries or duplicate messages.

Ensure repeated execution does not produce unintended side effects.

### 16.6 Avoid Blocking the Common ForkJoinPool

Use a dedicated executor for blocking operations.

This prevents unrelated asynchronous work from competing for common-pool resources.

### 16.7 Use Durable Queues for Critical Work

If a task must survive application restarts, in-memory `@Async` execution is insufficient by itself.

Use a durable queue or job-processing mechanism.

### 16.8 Monitor Thread Pools

Monitor queue depth, active workers, execution time, and rejected tasks.

### 16.9 Graceful Shutdown

Allow running work to complete within a configured shutdown window.

For critical jobs, persist task state so unfinished work can be recovered.

### 16.10 Do Not Overuse Asynchronous Execution

Do not make every service method asynchronous.

Use asynchronous processing when it improves responsiveness, throughput, resource utilization, or system decoupling.

---

## 17. Common Async Backend Problems

| Problem | Cause | Possible Solution |
|---|---|---|
| Thread pool exhaustion | Too many tasks or slow operations | Tune pools, timeouts, and workload isolation |
| RejectedExecutionException | Queue and worker capacity exhausted | Apply backpressure or increase capacity carefully |
| Lost background task | Application crashes before task completes | Use durable messaging or persistent jobs |
| Duplicate processing | Retries or duplicate event delivery | Implement idempotency |
| Self-invocation issue | Async method called inside the same proxied bean | Move method to another Spring bean |
| Unexpected transaction behavior | Async execution uses another thread | Define a separate transaction boundary |
| Common pool contention | Blocking tasks use ForkJoinPool | Use a dedicated executor |
| High API latency | Downstream operations are slow | Configure timeouts and optimize dependencies |
| Missed scheduled job | Application was unavailable | Use durable job scheduling where required |
| Duplicate scheduled execution | Multiple application instances run the same job | Use distributed locking or centralized scheduling |
| Unhandled async exception | Exception occurs outside the request thread | Handle exceptions in the task or configure async error handling |
| Memory exhaustion | Excessive queued tasks | Use bounded queues and backpressure |

---

## 18. Interview Questions and Answers

### Q1. What is asynchronous processing?

Asynchronous processing allows an operation to execute independently of the calling thread, so the caller does not need to wait for its completion.

### Q2. What is the difference between synchronous and asynchronous execution?

In synchronous execution, the caller waits for the operation to complete. In asynchronous execution, the caller can continue while the operation executes independently.

### Q3. What is @Async in Spring?

`@Async` tells Spring to execute a method through a task executor rather than directly on the calling thread.

### Q4. What is the purpose of @EnableAsync?

It enables Spring's asynchronous method execution infrastructure.

### Q5. How does @Async work internally?

In the standard proxy-based configuration, Spring creates a proxy that intercepts method invocations and submits the task to an executor.

### Q6. Why does @Async not work when a method calls another async method in the same class?

Because the internal call bypasses the Spring proxy. The call must pass through the proxy for asynchronous interception.

### Q7. What is CompletableFuture?

`CompletableFuture` is a Java API representing a future result. It supports asynchronous execution, callbacks, chaining, composition, combining, and exception handling.

### Q8. What is the difference between runAsync() and supplyAsync()?

`runAsync()` executes a task without returning a result. `supplyAsync()` executes a task that returns a result.

### Q9. What is the difference between thenApply() and thenCompose()?

`thenApply()` transforms a result. `thenCompose()` chains another asynchronous operation and flattens the nested future.

### Q10. What is the difference between thenApply() and thenApplyAsync()?

`thenApply()` may execute on the thread completing the previous stage. `thenApplyAsync()` schedules the continuation through an asynchronous execution facility.

### Q11. What is thenCombine()?

It combines the results of two independent futures after both complete.

### Q12. What is the difference between allOf() and anyOf()?

`allOf()` completes when all supplied futures complete. `anyOf()` completes when any one supplied future completes.

### Q13. What is the difference between get() and join()?

`get()` throws checked exceptions such as `ExecutionException` and `InterruptedException`. `join()` throws unchecked `CompletionException` for exceptional completion.

### Q14. What is a thread pool?

A thread pool is a collection of reusable worker threads that execute submitted tasks, reducing thread creation overhead and controlling concurrency.

### Q15. What is the difference between corePoolSize and maximumPoolSize?

Core pool size defines the baseline number of worker threads. Maximum pool size defines the upper limit of worker threads under the standard thread-pool queueing behavior.

### Q16. Why should thread pool queues be bounded?

An unbounded queue can grow indefinitely when tasks arrive faster than workers can process them, potentially causing memory exhaustion and increasing latency.

### Q17. What is a rejected execution policy?

It defines what happens when an executor cannot accept a new task because its capacity is exhausted or it has been shut down.

### Q18. What is the difference between fixedRate and fixedDelay?

Fixed rate schedules executions based on start-to-start intervals. Fixed delay waits for the previous execution to finish before measuring the delay to the next execution.

### Q19. What is @Scheduled?

`@Scheduled` is a Spring annotation used to execute methods periodically or at specific times using fixed-rate, fixed-delay, or cron scheduling.

### Q20. What is a cron expression?

A cron expression defines a schedule using time-related fields. Spring's common cron format contains six fields: second, minute, hour, day of month, month, and day of week.

### Q21. What is a Spring application event?

It is an in-process event published through Spring's application event mechanism and consumed by matching event listeners.

### Q22. Are Spring event listeners asynchronous by default?

No. Spring application event listeners normally execute synchronously in the publisher's thread unless asynchronous execution is configured.

### Q23. What is @TransactionalEventListener?

It is an event-listener annotation that binds listener execution to a transaction phase such as `AFTER_COMMIT` or `AFTER_ROLLBACK`.

### Q24. What is the difference between Spring application events and Kafka events?

Spring application events are in-process and do not provide durable messaging by default. Kafka provides distributed message storage and independent consumers, subject to topic and consumer configuration.

### Q25. Does @Async share the caller's transaction?

No. Traditional Spring imperative transactions are thread-bound, and asynchronous execution uses another thread. A separate transaction can be created for the asynchronous operation.

### Q26. What is background processing?

Background processing executes tasks independently of an active request, such as report generation, email delivery, or batch processing.

### Q27. What is Spring Batch?

Spring Batch is a framework for reliable batch processing. It supports jobs, steps, chunk processing, restartability, and execution metadata.

### Q28. How do you prevent thread pool exhaustion?

Use bounded queues, dedicated executors, appropriate thread pool sizes, timeouts, workload isolation, monitoring, and backpressure.

### Q29. How do you handle exceptions in @Async void methods?

Exceptions cannot be returned to the original caller. Handle them inside the method or configure an `AsyncUncaughtExceptionHandler`.

### Q30. What is the difference between timeout and retry?

A timeout limits how long an operation can take. A retry attempts the operation again after a failure. They should be designed together using an overall deadline.

### Q31. Does CompletableFuture timeout automatically stop the underlying task?

No. A timeout can complete the future exceptionally without necessarily cancelling the underlying operation. The underlying client or task must support cancellation.

### Q32. What are virtual threads?

Virtual threads are lightweight JVM-managed threads introduced as a production feature in Java 21. They are useful for applications with many concurrent blocking I/O tasks.

### Q33. Are virtual threads faster than platform threads?

Not inherently. They reduce the cost of supporting large numbers of concurrent blocking tasks, but they do not make CPU-intensive work execute faster.

### Q34. How would you design asynchronous order processing?

I would persist the order first, publish a reliable order-created event, and let independent consumers handle payment, inventory, and notifications. I would use idempotent consumers, retry policies, dead-letter handling, observability, and durable messaging for critical work.

### Q35. How would you prevent duplicate scheduled jobs in multiple application instances?

Use a distributed lock, a centralized scheduler, or a job framework that supports coordinated execution. A simple in-memory `@Scheduled` method runs independently in every application instance.

---

## 19. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Asynchronous Processing | Caller need not wait for task completion |
| `@Async` | Executes Spring-managed methods through an executor |
| `@EnableAsync` | Enables asynchronous method processing |
| `CompletableFuture` | Composable asynchronous result |
| `runAsync()` | Executes a task without returning a result |
| `supplyAsync()` | Executes a task returning a result |
| `thenApply()` | Transforms a completed result |
| `thenAccept()` | Consumes a result |
| `thenRun()` | Executes an action after completion |
| `thenCompose()` | Chains dependent asynchronous operations |
| `thenCombine()` | Combines independent future results |
| `allOf()` | Waits for all futures |
| `anyOf()` | Completes when any future completes |
| `exceptionally()` | Handles exceptional completion with a fallback |
| `handle()` | Handles both success and failure |
| `ThreadPoolTaskExecutor` | Spring-managed thread pool |
| Core Pool Size | Baseline worker count |
| Maximum Pool Size | Maximum worker count |
| Queue Capacity | Maximum queued tasks |
| Rejection Policy | Defines behavior when tasks cannot be accepted |
| `@Scheduled` | Runs recurring tasks |
| Fixed Rate | Start-to-start scheduling interval |
| Fixed Delay | Delay after previous completion |
| Cron | Calendar-based scheduling |
| `ApplicationEventPublisher` | Publishes in-process application events |
| `@EventListener` | Handles application events |
| `@Async @EventListener` | Processes application events asynchronously |
| `@TransactionalEventListener` | Binds event handling to transaction phases |
| Background Job | Work executed independently of HTTP requests |
| Spring Batch | Framework for reliable batch processing |
| Timeout | Limits waiting or execution duration |
| Virtual Threads | Lightweight JVM-managed threads |
| Idempotency | Repeated execution produces no unintended duplicate effects |

## 20. Key Takeaways

- Asynchronous processing improves responsiveness by allowing independent work to execute without blocking the caller.
- Spring `@Async` uses a task executor and typically relies on proxy-based interception.
- `CompletableFuture` provides powerful composition and exception-handling capabilities.
- Use dedicated, bounded executors for different workload types.
- Understand core pool size, maximum pool size, queue capacity, and rejection policies.
- Use `@Scheduled` for simple recurring tasks and durable job infrastructure for critical scheduling requirements.
- Spring application events provide in-process decoupling but are not durable messages.
- Use `@TransactionalEventListener(AFTER_COMMIT)` when an event listener should execute only after a successful transaction commit.
- Use durable messaging such as Kafka when critical asynchronous work must survive application restarts and support independent consumers.
- Background jobs should be observable, restartable where necessary, and idempotent.
- Configure timeouts at every important dependency boundary.
- Monitor thread pool utilization, queue depth, task latency, and rejected tasks.
- Virtual threads are useful for high-concurrency blocking I/O workloads, but they do not eliminate downstream resource limits.
- Design asynchronous workflows for failures, duplicate execution, retries, and graceful shutdown.

**Most important SDE-2 interview topics:** `@Async` proxy behavior, CompletableFuture chaining, `thenApply()` vs `thenCompose()`, executor configuration, thread pool exhaustion, `@Scheduled` fixed rate vs fixed delay, Spring application events, transaction-bound listeners, async transaction boundaries, timeout management, Kafka-based background processing, and virtual threads.

# 4.8 Backend Testing

## 1. Introduction to Backend Testing

Backend testing verifies that the server-side application behaves correctly, reliably, securely, and efficiently.

It validates different layers of a backend application:

- Business logic.
- REST controllers and APIs.
- Service and repository layers.
- Database interactions.
- External service integrations.
- Messaging systems.
- Application performance.
- Error handling and edge cases.

In a Spring Boot microservices application, testing helps identify defects before they reach production.

### Testing Objectives

1. Verify that application functionality works as expected.
2. Detect defects early in the development lifecycle.
3. Prevent regressions when existing code changes.
4. Validate interactions between application components.
5. Verify database queries and transaction behavior.
6. Ensure APIs follow their expected contracts.
7. Validate performance under different workloads.

### Testing Pyramid

The testing pyramid describes how different types of tests should be distributed.

```text
                 /\
                /  \
               / UI \
              /------\
             / E2E    \
            /----------\
           /Integration \
          /--------------\
         /   Unit Tests   \
        /------------------\
```

A typical backend application should have:

| Test Type | Purpose | Typical Quantity |
|---|---|---|
| Unit testing | Test individual methods and classes | High |
| Integration testing | Test interactions between components | Medium |
| End-to-end testing | Test complete business workflows | Low |
| Performance testing | Validate throughput and latency | Based on requirements |

Unit tests are generally fast and isolated. Integration and end-to-end tests provide broader confidence but require more setup and execution time.

---

## 2. JUnit 5

JUnit 5 is a popular Java testing framework used to write and execute automated tests.

JUnit 5 consists of three major components:

1. **JUnit Platform:** Provides the foundation for launching testing frameworks.
2. **JUnit Jupiter:** Provides the programming model and annotations for writing JUnit 5 tests.
3. **JUnit Vintage:** Supports running older JUnit 3 and JUnit 4 tests.

### Important JUnit 5 Annotations

| Annotation | Purpose |
|---|---|
| `@Test` | Identifies a test method. |
| `@BeforeEach` | Executes before every test method. |
| `@AfterEach` | Executes after every test method. |
| `@BeforeAll` | Executes once before all test methods in the class. |
| `@AfterAll` | Executes once after all test methods in the class. |
| `@DisplayName` | Provides a readable test name. |
| `@Disabled` | Disables a test. |
| `@Nested` | Groups related test cases. |
| `@ParameterizedTest` | Executes a test with multiple input values. |
| `@RepeatedTest` | Executes a test multiple times. |
| `@Tag` | Categorizes tests. |
| `@TestFactory` | Creates dynamic tests. |

### Basic JUnit 5 Example

Production code:

```java
public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int divide(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException(
                "Divisor cannot be zero"
            );
        }

        return a / b;
    }
}
```

Test code:

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    private final Calculator calculator = new Calculator();

    @Test
    void shouldAddTwoNumbers() {

        int result = calculator.add(10, 20);

        assertEquals(30, result);
    }

    @Test
    void shouldThrowExceptionWhenDivisorIsZero() {

        assertThrows(
            IllegalArgumentException.class,
            () -> calculator.divide(10, 0)
        );
    }
}
```

### Important Assertions

| Assertion | Purpose |
|---|---|
| `assertEquals()` | Checks whether two values are equal. |
| `assertNotEquals()` | Checks whether two values are different. |
| `assertTrue()` | Verifies a condition is true. |
| `assertFalse()` | Verifies a condition is false. |
| `assertNull()` | Verifies that a value is null. |
| `assertNotNull()` | Verifies that a value is not null. |
| `assertThrows()` | Verifies that an expected exception is thrown. |
| `assertDoesNotThrow()` | Verifies that an operation completes without throwing an exception. |
| `assertAll()` | Executes multiple assertions together. |
| `assertIterableEquals()` | Compares iterable contents. |
| `assertTimeout()` | Verifies that execution completes within a specified duration. |

Example:

```java
@Test
void shouldValidateUser() {

    User user = new User("John", "john@example.com");

    assertAll(
        () -> assertNotNull(user),
        () -> assertEquals("John", user.getName()),
        () -> assertEquals(
            "john@example.com",
            user.getEmail()
        )
    );
}
```

### Parameterized Testing

Parameterized tests execute the same test logic with multiple input values.

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import static org.junit.jupiter.api.Assertions.assertEquals;

class CalculatorTest {

    @ParameterizedTest
    @CsvSource({
        "10, 20, 30",
        "5, 5, 10",
        "100, 200, 300"
    })
    void shouldAddMultipleValues(
            int a,
            int b,
            int expected) {

        Calculator calculator = new Calculator();

        assertEquals(expected, calculator.add(a, b));
    }
}
```

Other parameter sources include:

- `@ValueSource`
- `@CsvSource`
- `@CsvFileSource`
- `@MethodSource`
- `@EnumSource`
- `@NullSource`
- `@EmptySource`
- `@NullAndEmptySource`

### Test Lifecycle

```text
@BeforeAll
    |
    v
@BeforeEach
    |
    v
@Test
    |
    v
@AfterEach
    |
    v
@BeforeEach
    |
    v
@Test
    |
    v
@AfterEach
    |
    v
@AfterAll
```

By default, JUnit 5 creates a new test class instance for each test method. Static methods are normally required for `@BeforeAll` and `@AfterAll`, unless the test class uses `@TestInstance(TestInstance.Lifecycle.PER_CLASS)`.

---

## 3. Mockito

Mockito is a Java mocking framework used to create and configure test doubles for dependencies.

It is commonly used with JUnit 5 to test service classes without requiring actual databases, external APIs, or messaging systems.

### Why Mockito?

Consider a service that depends on a repository:

```java
@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public User getUser(Long id) {

        return userRepository.findById(id)
            .orElseThrow(() ->
                new RuntimeException("User not found")
            );
    }
}
```

When testing `UserService`, we usually do not want to connect to a real database.

Mockito allows us to simulate repository behavior.

### Important Mockito Annotations

| Annotation | Purpose |
|---|---|
| `@Mock` | Creates a mock object. |
| `@Spy` | Creates a spy around a real object. |
| `@InjectMocks` | Creates an object and injects its mock dependencies. |
| `@Captor` | Creates an argument captor. |
| `@ExtendWith(MockitoExtension.class)` | Integrates Mockito with JUnit 5. |

### Mockito Stubbing

Stubbing means defining how a mock should behave when a method is called.

```java
when(userRepository.findById(1L))
    .thenReturn(Optional.of(user));
```

Other common methods:

- `thenReturn()` - Returns a predefined value.
- `thenThrow()` - Throws an exception.
- `thenAnswer()` - Provides dynamic behavior.
- `doReturn()` - Configures behavior, often useful with spies.
- `doThrow()` - Configures an exception.

### Mockito Verification

Verification checks whether a mock method was called as expected.

```java
verify(userRepository).findById(1L);
```

Other examples:

```java
verify(userRepository, times(1)).findById(1L);

verify(userRepository, never()).deleteById(1L);

verify(userRepository, atLeastOnce()).findById(1L);

verify(userRepository, atMost(2)).findById(1L);
```

### Complete Mockito and JUnit 5 Example

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void shouldReturnUserWhenUserExists() {

        User user = new User(1L, "John");

        when(userRepository.findById(1L))
            .thenReturn(Optional.of(user));

        User result = userService.getUser(1L);

        assertNotNull(result);
        assertEquals("John", result.getName());

        verify(userRepository, times(1))
            .findById(1L);
    }

    @Test
    void shouldThrowExceptionWhenUserDoesNotExist() {

        when(userRepository.findById(10L))
            .thenReturn(Optional.empty());

        assertThrows(
            RuntimeException.class,
            () -> userService.getUser(10L)
        );

        verify(userRepository).findById(10L);
    }
}
```

### Mockito Argument Matchers

Argument matchers allow tests to configure behavior without specifying exact argument values.

```java
when(userRepository.findById(anyLong()))
    .thenReturn(Optional.of(user));
```

Common matchers:

| Matcher | Purpose |
|---|---|
| `any()` | Matches any object. |
| `anyString()` | Matches any string. |
| `anyLong()` | Matches any long value. |
| `anyInt()` | Matches any integer. |
| `eq(value)` | Matches an exact value. |
| `isNull()` | Matches null. |
| `notNull()` | Matches non-null values. |

Important: When using argument matchers for a method call, all arguments should use matchers.

```java
verify(userRepository).findByNameAndStatus(
    eq("John"),
    anyString()
);
```

---

## 4. Mock vs Spy

Both mocks and spies are used to isolate dependencies during testing, but their behavior is different.

### Mock

A mock is a simulated object. Its methods do not execute the real implementation unless behavior is explicitly configured.

```java
UserRepository repository = mock(UserRepository.class);

when(repository.findById(1L))
    .thenReturn(Optional.of(new User(1L, "John")));
```

If a mock method has not been stubbed, Mockito generally returns a default value, such as null, false, zero, or an empty optional.

### Spy

A spy wraps a real object and calls its actual methods by default.

```java
List<String> list = new ArrayList<>();

List<String> spyList = spy(list);

spyList.add("Java");

assertEquals(1, spyList.size());
```

A spy can selectively override method behavior.

```java
doReturn(100)
    .when(spyList)
    .size();
```

### Comparison

| Feature | Mock | Spy |
|---|---|---|
| Object type | Simulated object | Wrapped real object |
| Real methods | Not executed by default | Executed by default |
| Method behavior | Configured explicitly | Real behavior unless overridden |
| State | Usually controlled through stubbing | Maintains real object state |
| Common usage | Isolating dependencies | Testing selected behavior of an existing implementation |
| Risk | Over-mocking | Accidentally executing real logic |

### Important Difference: `when()` vs `doReturn()`

With a spy, this statement can execute the real method during stubbing:

```java
when(spyList.size()).thenReturn(100);
```

To avoid executing the real method during stubbing, use:

```java
doReturn(100).when(spyList).size();
```

**Best practice:** Prefer mocks for external dependencies and use spies only when there is a clear reason to retain real object behavior. Excessive spying can indicate that the class is difficult to test or has too many responsibilities.

---

## 5. Unit Testing

Unit testing verifies the smallest independently testable unit of application code, usually a method or class.

In Spring Boot applications, service-layer business logic is a common target for unit tests.

### Characteristics

- Tests one unit of functionality.
- Runs independently of infrastructure.
- Uses mocks for external dependencies.
- Executes quickly.
- Covers positive, negative, and boundary scenarios.
- Does not require a real database or application server.

### Example

Production service:

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public Order createOrder(Order order) {

        if (order.getAmount() <= 0) {
            throw new IllegalArgumentException(
                "Order amount must be positive"
            );
        }

        return orderRepository.save(order);
    }
}
```

Unit test:

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderService orderService;

    @Test
    void shouldCreateOrderSuccessfully() {

        Order order = new Order();
        order.setAmount(1000);

        when(orderRepository.save(order))
            .thenReturn(order);

        Order result = orderService.createOrder(order);

        assertEquals(1000, result.getAmount());

        verify(orderRepository).save(order);
    }

    @Test
    void shouldRejectInvalidOrderAmount() {

        Order order = new Order();
        order.setAmount(0);

        assertThrows(
            IllegalArgumentException.class,
            () -> orderService.createOrder(order)
        );

        verify(orderRepository, never()).save(any());
    }
}
```

### Unit Testing Best Practices

1. Follow the Arrange-Act-Assert pattern.
2. Test one behavior per test.
3. Use meaningful test names.
4. Avoid dependencies on external infrastructure.
5. Mock external dependencies, not every internal method.
6. Cover edge cases and failure scenarios.
7. Avoid unnecessary assertions about internal implementation details.
8. Keep tests deterministic and independent.

### Arrange-Act-Assert Pattern

```java
@Test
void shouldCalculateOrderTotal() {

    // Arrange
    OrderCalculator calculator = new OrderCalculator();

    // Act
    double result = calculator.calculate(100, 10);

    // Assert
    assertEquals(110, result);
}
```

---

## 6. Integration Testing

Integration testing verifies whether multiple application components work together correctly.

Unlike unit testing, integration testing may involve real Spring beans, databases, HTTP components, or messaging infrastructure.

### What Should Be Tested?

- Service and repository interaction.
- Database persistence.
- Transaction behavior.
- REST controller integration.
- Spring Security configuration.
- External service integration.
- Kafka message publishing and consumption.
- Application configuration.

### Example

Suppose an order application contains:

```text
OrderController
      |
      v
OrderService
      |
      v
OrderRepository
      |
      v
PostgreSQL
```

An integration test can verify that creating an order through the application results in the expected database record.

### Unit Testing vs Integration Testing

| Feature | Unit Testing | Integration Testing |
|---|---|---|
| Scope | Individual unit | Multiple components |
| Dependencies | Usually mocked | Often real or containerized |
| Spring context | Usually not required | May be required |
| Database | Usually mocked | May use a real test database |
| Execution speed | Fast | Slower |
| Main objective | Verify business logic | Verify component interaction |
| Failure diagnosis | Usually straightforward | May involve multiple layers |

Integration tests are particularly important in microservices because failures frequently occur at service boundaries, database boundaries, and messaging boundaries.

---

## 7. @SpringBootTest

`@SpringBootTest` is a Spring Boot testing annotation that loads the application context for testing.

It is commonly used for full integration testing.

### Example

```java
@SpringBootTest
class OrderServiceIntegrationTest {

    @Autowired
    private OrderService orderService;

    @Autowired
    private OrderRepository orderRepository;

    @Test
    void shouldCreateOrder() {

        Order order = new Order();
        order.setAmount(1000);

        Order savedOrder = orderService.createOrder(order);

        assertNotNull(savedOrder.getId());

        assertTrue(
            orderRepository.findById(savedOrder.getId())
                .isPresent()
        );
    }
}
```

### Web Environment Options

`@SpringBootTest` supports different web environment configurations.

```java
@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.MOCK
)
```

Available options:

| Option | Description |
|---|---|
| `MOCK` | Loads a web application context with mock web infrastructure; does not start an embedded server. |
| `RANDOM_PORT` | Starts an embedded server on a random port. |
| `DEFINED_PORT` | Starts an embedded server on the configured port. |
| `NONE` | Loads an application context without a web environment. |

### Testing Through a Real HTTP Port

```java
@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT
)
class OrderApiIntegrationTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void shouldCreateOrder() {

        Order order = new Order();
        order.setAmount(1000);

        ResponseEntity<Order> response =
            restTemplate.postForEntity(
                "/api/orders",
                order,
                Order.class
            );

        assertEquals(
            HttpStatus.OK,
            response.getStatusCode()
        );
    }
}
```

The exact expected HTTP status should match the API contract. For example, an API that creates a new resource may return `201 Created`.

### When to Use @SpringBootTest

Use it when you need to verify:

- Application context startup.
- Multiple Spring-managed components working together.
- Complete service and repository workflows.
- Security and configuration integration.
- Real HTTP communication with the application.

**Important:** `@SpringBootTest` can be slower because it loads a large part or all of the application context. Use narrower test slices when full application startup is unnecessary.

---

## 8. @WebMvcTest

`@WebMvcTest` is a Spring Boot test slice used to test the MVC layer, especially REST controllers.

It loads selected web components instead of the complete application context.

It is useful for testing:

- Request mapping.
- HTTP status codes.
- Request validation.
- JSON serialization and deserialization.
- Exception handling.
- Controller behavior.
- Spring MVC security integration.

### Example Controller

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(
            @PathVariable Long id) {

        return ResponseEntity.ok(userService.getUser(id));
    }
}
```

### Controller Test

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private UserService userService;

    @Test
    void shouldReturnUser() throws Exception {

        User user = new User(1L, "John");

        when(userService.getUser(1L))
            .thenReturn(user);

        mockMvc.perform(
                get("/api/users/1")
                    .accept(MediaType.APPLICATION_JSON)
            )
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.name").value("John"));
    }
}
```

`@MockitoBean` is the Spring Framework annotation used to replace a bean in the test application context with a Mockito mock. In older Spring Boot projects, `@MockBean` is commonly used.

### What Is MockMvc?

MockMvc allows tests to execute Spring MVC request handling without starting an actual HTTP server.

Common operations:

```java
mockMvc.perform(get("/api/users/1"))
       .andExpect(status().isOk());
```

Other request methods include:

- `get()`
- `post()`
- `put()`
- `patch()`
- `delete()`

Additional assertions:

```java
.andExpect(content().contentTypeCompatibleWith(
    MediaType.APPLICATION_JSON
))
.andExpect(jsonPath("$.name").value("John"));
```

### When to Use @WebMvcTest

Use it when you want to test controller behavior without loading the complete application.

It is not intended to verify actual database persistence or the complete service-repository workflow.

---

## 9. @DataJpaTest

`@DataJpaTest` is a Spring Boot test slice designed for testing JPA repositories and persistence behavior.

It generally configures:

- JPA entities.
- Spring Data repositories.
- EntityManager.
- Hibernate.
- Transaction management.
- An embedded database when available and configured appropriately.

Tests are transactional by default and are normally rolled back after execution.

### Example

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired
    private UserRepository userRepository;

    @Test
    void shouldFindUserByEmail() {

        User user = new User();
        user.setName("John");
        user.setEmail("john@example.com");

        userRepository.save(user);

        Optional<User> result =
            userRepository.findByEmail(
                "john@example.com"
            );

        assertTrue(result.isPresent());

        assertEquals(
            "John",
            result.get().getName()
        );
    }
}
```

### Testing with an Explicit Database

If the application uses PostgreSQL but the test uses an embedded database, behavior can differ because of:

- SQL dialect differences.
- Data type differences.
- Index behavior.
- Constraints.
- Database-specific functions.
- Query compatibility.

For database-specific behavior, use Testcontainers with PostgreSQL.

### Important Features

```java
@DataJpaTest
@AutoConfigureTestDatabase(
    replace = AutoConfigureTestDatabase.Replace.NONE
)
```

`Replace.NONE` prevents Spring Boot from replacing the configured database with an embedded test database.

This is useful when the test uses a real PostgreSQL Testcontainer.

### When to Use @DataJpaTest

Use it for:

- Repository query testing.
- JPQL and native query validation.
- Entity mapping verification.
- Relationship and cascade testing.
- Auditing verification.
- Database constraint testing.

---

## 10. Testcontainers

Testcontainers is a Java library that allows developers to run real infrastructure dependencies inside disposable containers during automated tests.

It is particularly useful for testing applications that depend on:

- PostgreSQL.
- MySQL.
- MongoDB.
- Redis.
- Kafka.
- RabbitMQ.
- Elasticsearch.

Instead of mocking infrastructure or relying on an in-memory substitute, tests can use the actual technology in a controlled environment.

### Why Testcontainers?

Consider a production Spring Boot application using PostgreSQL.

An H2 in-memory database may behave differently from PostgreSQL in areas such as SQL syntax, data types, locking, indexes, and query execution.

Testcontainers allows integration tests to use a real PostgreSQL instance without requiring developers to install and maintain a local database.

### Maven Dependencies

Example dependencies for JUnit 5 and PostgreSQL:

```xml
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>

<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
```

Use a compatible Testcontainers version, preferably managed through its BOM.

### PostgreSQL Testcontainer Example

```java
@Testcontainers
@DataJpaTest
@AutoConfigureTestDatabase(
    replace = AutoConfigureTestDatabase.Replace.NONE
)
class UserRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16-alpine")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(
            DynamicPropertyRegistry registry) {

        registry.add(
            "spring.datasource.url",
            postgres::getJdbcUrl
        );

        registry.add(
            "spring.datasource.username",
            postgres::getUsername
        );

        registry.add(
            "spring.datasource.password",
            postgres::getPassword
        );
    }

    @Autowired
    private UserRepository userRepository;

    @Test
    void shouldPersistUser() {

        User user = new User();
        user.setName("John");
        user.setEmail("john@example.com");

        User savedUser = userRepository.save(user);

        assertNotNull(savedUser.getId());

        assertTrue(
            userRepository.findById(savedUser.getId())
                .isPresent()
        );
    }
}
```

The example assumes a compatible Spring Boot and Testcontainers setup and a Docker-compatible container runtime.

### Testcontainers Lifecycle

```text
Test Execution Starts
        |
        v
Testcontainers Starts Container
        |
        v
Spring Configures Connection
        |
        v
Application Connects to Database
        |
        v
Integration Tests Execute
        |
        v
Tests Complete
        |
        v
Container Is Stopped
```

### Static vs Instance Containers

| Container Declaration | Lifecycle |
|---|---|
| Static `@Container` | Shared across test methods in the test class. |
| Instance `@Container` | Started and stopped for each test method. |

### Benefits

1. Tests against real infrastructure.
2. Reduces differences between test and production environments.
3. Supports repeatable test environments.
4. Reduces dependence on manually managed test servers.
5. Useful for microservices and distributed systems.

### Limitations

- Requires Docker or a compatible container runtime.
- Container startup increases test execution time.
- Image downloads can affect the first test run.
- Resource consumption can be significant.
- CI pipelines must support container execution.

---

## 11. Contract Testing

Contract testing verifies whether two independently developed services communicate according to an agreed API or messaging contract.

It is especially important in microservice architectures.

### Why Contract Testing?

Consider two services:

```text
Order Service
      |
      | HTTP Request
      v
Payment Service
```

The Order Service expects the Payment Service to accept:

```json
{
  "orderId": 101,
  "amount": 1500
}
```

But the Payment Service changes its API to require:

```json
{
  "orderReference": 101,
  "paymentAmount": 1500
}
```

The Order Service may fail even though both services work independently.

Contract testing helps detect such compatibility problems before deployment.

### Consumer-Driven Contract Testing

Consumer-driven contract testing is an approach where the consumer defines its expectations about the provider's API.

Example:

1. Order Service defines the expected payment API request and response.
2. A contract is generated.
3. Payment Service verifies that its implementation satisfies the contract.
4. The contract can be checked in the CI/CD pipeline.
5. Incompatible changes are detected before deployment.

### Common Contract Testing Tools

- Pact.
- Spring Cloud Contract.
- OpenAPI-based contract validation.
- AsyncAPI-based contract validation.

### Spring Cloud Contract

Spring Cloud Contract supports contract-based testing for HTTP and messaging interactions.

A simplified Groovy contract example:

```groovy
Contract.make {
    description "Should return payment details"

    request {
        method GET()
        url "/api/payments/101"
    }

    response {
        status OK()

        headers {
            contentType(applicationJson())
        }

        body(
            paymentId: 101,
            status: "SUCCESS"
        )
    }
}
```

The contract describes the expected request and response.

### Types of Contract Testing

| Type | Description |
|---|---|
| Consumer-driven contract | Consumer defines expectations for provider behavior. |
| Provider contract verification | Provider verifies that it satisfies consumer expectations. |
| API contract testing | Validates API structure and behavior against a specification. |
| Message contract testing | Validates message structure and compatibility between producers and consumers. |

### Contract Testing vs Integration Testing

| Feature | Contract Testing | Integration Testing |
|---|---|---|
| Focus | Compatibility between service boundaries | Interaction between components |
| Main objective | Verify agreed communication format | Verify integrated behavior |
| Dependencies | Often uses generated contracts or controlled test doubles | Often uses real components |
| Scope | API or messaging boundary | Multiple components |
| Typical use | Microservice compatibility | Database, service, and infrastructure integration |

Contract tests do not replace end-to-end tests. They provide faster feedback about compatibility at service boundaries.

---

## 12. Test Coverage

Test coverage measures how much of the application code is executed by automated tests.

It helps identify untested areas, but high coverage does not automatically mean high-quality testing.

### Types of Coverage

#### 1. Line Coverage

Measures the percentage of executable source lines executed during tests.

```java
public int calculate(int amount) {

    if (amount > 100) {
        return amount * 2;
    }

    return amount;
}
```

If tests execute only the first branch, the line containing `return amount` may remain uncovered.

#### 2. Branch Coverage

Measures whether both outcomes of conditional statements have been executed.

For example:

```java
if (amount > 100) {
    return amount * 2;
} else {
    return amount;
}
```

Branch coverage requires testing:

- `amount > 100`
- `amount <= 100`

#### 3. Method Coverage

Measures how many methods are executed by tests.

#### 4. Instruction Coverage

Measures the proportion of bytecode instructions executed during tests.

#### 5. Condition Coverage

Measures whether individual Boolean conditions evaluate to both true and false.

### Coverage Formula

\[
\text{Coverage Percentage} =
\frac{\text{Covered Items}}{\text{Total Items}}
\times 100
\]

Example:

If 80 out of 100 executable lines are covered:

\[
\frac{80}{100} \times 100 = 80\%
\]

### JaCoCo

JaCoCo is a popular Java code coverage tool.

It integrates with Maven and Gradle and generates coverage reports.

Example Maven plugin:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.13</version>

    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>

        <execution>
            <id>report</id>
            <phase>verify</phase>

            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Run:

```bash
mvn clean verify
```

The HTML report is typically generated under:

```text
target/site/jacoco/index.html
```

### Coverage Best Practices

1. Measure line and branch coverage.
2. Focus on critical business logic.
3. Test exception and failure scenarios.
4. Cover boundary conditions.
5. Avoid writing tests only to increase coverage.
6. Use coverage reports to identify gaps.
7. Combine coverage with code reviews and mutation testing where appropriate.

### Why 100% Coverage Is Not Always Enough

A test can execute every line without validating whether the output is correct.

For example:

```java
@Test
void testCalculation() {

    calculator.calculate(100);
}
```

This may execute the method but does not verify the result.

A meaningful test should contain assertions:

```java
@Test
void shouldCalculateCorrectAmount() {

    int result = calculator.calculate(100);

    assertEquals(200, result);
}
```

Coverage indicates execution, not correctness.

---

## 13. Test-Driven Development (TDD)

Test-driven development is a software development approach where tests are written before the production implementation.

It follows the Red-Green-Refactor cycle.

### TDD Cycle

```text
       RED
        |
        v
Write a failing test
        |
        v
       GREEN
        |
        v
Write minimum code
to pass the test
        |
        v
     REFACTOR
        |
        v
Improve implementation
without breaking tests
        |
        +----------> Repeat
```

### Step 1: Red

Write a test for functionality that does not exist yet.

```java
@Test
void shouldCalculateDiscount() {

    DiscountService service = new DiscountService();

    double discount = service.calculateDiscount(1000);

    assertEquals(100, discount);
}
```

Initially, the test fails because the implementation is missing or incorrect.

### Step 2: Green

Write the minimum implementation required to pass the test.

```java
public class DiscountService {

    public double calculateDiscount(double amount) {
        return amount * 0.10;
    }
}
```

Now the test passes.

### Step 3: Refactor

Improve the implementation while keeping all tests passing.

```java
public class DiscountService {

    private static final double DISCOUNT_RATE = 0.10;

    public double calculateDiscount(double amount) {

        if (amount < 0) {
            throw new IllegalArgumentException(
                "Amount cannot be negative"
            );
        }

        return amount * DISCOUNT_RATE;
    }
}
```

Additional tests should cover negative amounts and boundary cases.

### Benefits of TDD

1. Encourages testable code design.
2. Helps clarify requirements.
3. Detects defects early.
4. Reduces regression risk.
5. Encourages small, incremental changes.
6. Improves confidence during refactoring.
7. Can lead to better separation of concerns.

### Limitations of TDD

- Requires discipline and practice.
- Initial development may feel slower.
- Poorly designed tests can make refactoring difficult.
- Some exploratory work is difficult to specify in advance.
- UI, infrastructure, and distributed-system behavior may require additional testing approaches.

### TDD vs Traditional Testing

| TDD | Traditional Testing |
|---|---|
| Tests are written before implementation. | Tests are often written after implementation. |
| Follows Red-Green-Refactor. | Follows implementation followed by validation. |
| Guides development incrementally. | Primarily validates completed functionality. |
| Encourages testability from the beginning. | Testability may be considered later. |

---

## 14. Performance Testing

Performance testing evaluates how an application behaves under different workloads.

It helps determine whether a backend application can meet expected throughput, response-time, concurrency, and resource-utilization requirements.

### Important Performance Metrics

| Metric | Description |
|---|---|
| Response time | Time taken to complete a request. |
| Latency | Delay experienced before a response or operation completes. |
| Throughput | Number of requests or transactions processed per unit of time. |
| Requests per second (RPS) | Number of HTTP requests processed per second. |
| Concurrent users | Number of users or sessions active at the same time. |
| CPU utilization | Percentage of CPU capacity being used. |
| Memory utilization | Amount of memory consumed. |
| Error rate | Percentage of failed requests. |
| p50 latency | Latency below which 50% of requests complete. |
| p95 latency | Latency below which 95% of requests complete. |
| p99 latency | Latency below which 99% of requests complete. |

### Types of Performance Testing

#### 1. Load Testing

Evaluates application behavior under expected or normal workload conditions.

Example:

- 500 concurrent users.
- 100 requests per second.
- Validate response time and error rate.

#### 2. Stress Testing

Pushes the application beyond expected capacity to identify its breaking point and failure behavior.

Example:

- Gradually increase traffic from 100 to 5,000 requests per second.
- Identify when latency or errors increase sharply.

#### 3. Spike Testing

Evaluates application behavior when traffic suddenly increases or decreases.

Example:

- Traffic suddenly increases from 100 to 2,000 requests per second.

#### 4. Endurance Testing

Runs the application under sustained load for an extended period.

It helps identify:

- Memory leaks.
- Resource exhaustion.
- Connection leaks.
- Gradual performance degradation.

#### 5. Scalability Testing

Evaluates whether application performance improves when additional resources are provided.

Example:

- Increase application instances from 2 to 4.
- Measure throughput and latency changes.

#### 6. Volume Testing

Evaluates application performance when handling large volumes of data.

Example:

- Process millions of database records.
- Validate query performance and memory consumption.

### Common Performance Testing Tools

| Tool | Purpose |
|---|---|
| JMeter | Load and performance testing for APIs and applications. |
| Gatling | High-performance load testing with code-based scenarios. |
| k6 | Scriptable performance testing, commonly used in CI/CD. |
| Locust | Python-based load testing. |
| Apache Bench | Simple HTTP benchmarking. |
| JMH | Microbenchmarking Java methods and operations. |

### JMeter Example Scenario

Suppose an Order Service exposes:

```http
POST /api/orders
```

A performance test can simulate:

- 500 virtual users.
- 100 requests per second as a target workload.
- A defined test duration.
- Realistic request payloads.
- Response-time and error-rate monitoring.

Important: Virtual users, request rate, and throughput are different concepts. A target RPS depends on user behavior, think time, and request response time.

### k6 Example

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    vus: 100,
    duration: '1m',
};

export default function () {

    const response = http.get(
        'http://localhost:8080/api/orders'
    );

    check(response, {
        'status is 200': (r) => r.status === 200,
    });

    sleep(1);
}
```

This script simulates 100 virtual users for one minute, with each virtual user pausing between iterations.

### Performance Testing in Spring Boot

Spring Boot applications can be monitored using:

- Spring Boot Actuator.
- Micrometer.
- Prometheus.
- Grafana.
- Java Flight Recorder (JFR).
- Java Mission Control (JMC).
- Application Performance Monitoring (APM) tools.

Important areas to monitor:

1. API response time.
2. Database query execution time.
3. Connection pool utilization.
4. JVM heap usage.
5. Garbage collection pauses.
6. Thread pool utilization.
7. CPU and memory usage.
8. Kafka consumer lag.
9. External API latency.
10. Error and timeout rates.

### Performance Testing vs Load Testing

Performance testing is the broader discipline of evaluating system performance.

Load testing is one specific type of performance testing that evaluates behavior under an expected workload.

---

## 15. Testing Strategy in Spring Boot Microservices

A production-grade microservice should use multiple testing levels.

Consider an Order Management application:

```text
              Order API
                  |
                  v
             OrderService
                  |
          +-------+-------+
          |               |
          v               v
    OrderRepository   PaymentClient
          |               |
          v               v
      PostgreSQL      Payment Service
```

A suitable testing strategy would be:

| Layer | Testing Approach | Tools |
|---|---|---|
| Utility classes | Unit testing | JUnit 5 |
| Service layer | Unit testing | JUnit 5 + Mockito |
| Controller layer | MVC slice testing | `@WebMvcTest`, MockMvc |
| Repository layer | Persistence testing | `@DataJpaTest` |
| Database integration | Integration testing | Testcontainers + PostgreSQL |
| REST integration | API integration testing | `@SpringBootTest`, MockMvc or TestRestTemplate |
| Service communication | Contract testing | Pact or Spring Cloud Contract |
| Full business workflow | End-to-end testing | API automation and deployed test environments |
| Application capacity | Performance testing | JMeter, Gatling, or k6 |

### Example CI/CD Testing Pipeline

```text
Developer Pushes Code
        |
        v
Compile Application
        |
        v
Run Unit Tests
        |
        v
Generate Coverage Report
        |
        v
Run Integration Tests
        |
        v
Run Contract Tests
        |
        v
Build Docker Image
        |
        v
Deploy to Test Environment
        |
        v
Run API / E2E Tests
        |
        v
Run Performance Tests
        |
        v
Quality Gate
        |
        v
Deploy to Production
```

Not every performance test needs to run on every commit. A practical pipeline may run fast unit tests on every change, integration and contract tests during CI, and heavier load or endurance tests on scheduled runs or before major releases.

---

## 16. Common Backend Testing Problems

### 1. Flaky Tests

A flaky test sometimes passes and sometimes fails without relevant code changes.

Common causes:

- Thread timing issues.
- Shared mutable state.
- Tests depending on execution order.
- External service instability.
- Hardcoded delays.
- Resource contention.

Solutions:

- Avoid arbitrary `Thread.sleep()`.
- Use synchronization mechanisms.
- Isolate test data.
- Mock unstable external dependencies where appropriate.
- Use deterministic test setup and cleanup.

### 2. Tests Pass Locally but Fail in CI

Possible reasons:

- Different Java versions.
- Different database versions.
- Environment-specific configuration.
- Timezone differences.
- Missing environment variables.
- Container runtime limitations.
- Parallel test execution.

Solutions:

- Use consistent Java versions.
- Use Testcontainers for infrastructure consistency.
- Externalize test configuration.
- Avoid environment-dependent assumptions.
- Run tests in CI-like environments locally.

### 3. Slow Test Execution

Common reasons:

- Excessive use of `@SpringBootTest`.
- Repeated application context startup.
- Unnecessary database setup.
- Large numbers of external service calls.
- Poor test isolation.

Solutions:

- Use test slices.
- Reuse Spring application contexts when appropriate.
- Use unit tests for isolated business logic.
- Parallelize independent tests carefully.
- Use containers efficiently.

### 4. Excessive Mocking

Mocking every class can produce tests that validate mock interactions rather than real business behavior.

Solutions:

- Mock external boundaries.
- Test important business logic using real objects.
- Use integration tests for critical component interactions.
- Avoid testing private methods directly.

### 5. Test Data Conflicts

Parallel tests can fail because they share database records or mutable resources.

Solutions:

- Generate unique test data.
- Use transaction rollback where appropriate.
- Isolate test schemas or containers.
- Clean up data reliably.
- Avoid depending on test execution order.

---

## 17. Best Practices for Backend Testing

1. Use JUnit 5 as the primary Java testing framework.
2. Use Mockito to isolate dependencies in unit tests.
3. Follow Arrange-Act-Assert.
4. Use descriptive test names.
5. Test successful, failure, and boundary scenarios.
6. Prefer constructor injection in production code.
7. Avoid excessive mocking and spying.
8. Use `@WebMvcTest` for controller-focused tests.
9. Use `@DataJpaTest` for repository-focused tests.
10. Use `@SpringBootTest` for broader application integration tests.
11. Use Testcontainers when real infrastructure behavior matters.
12. Use contract testing to validate microservice compatibility.
13. Measure both line and branch coverage.
14. Focus on meaningful assertions rather than coverage percentages alone.
15. Use TDD where it improves design and development feedback.
16. Include performance tests for critical APIs and workflows.
17. Keep tests independent and repeatable.
18. Integrate automated tests into CI/CD pipelines.
19. Monitor test execution time and flaky test frequency.
20. Ensure test configuration does not accidentally connect to production infrastructure.

---

## 18. Interview Questions and Answers

### Q1. What is JUnit 5?

JUnit 5 is a Java testing framework used to write, organize, and execute automated tests. It provides annotations, assertions, parameterized testing, and lifecycle management through JUnit Jupiter.

### Q2. What is Mockito?

Mockito is a mocking framework used to create mock and spy objects. It allows us to isolate a class from its dependencies and verify interactions during unit testing.

### Q3. What is the difference between Mock and Spy?

A mock simulates an object and does not execute real methods by default. A spy wraps a real object and executes actual methods by default, unless behavior is overridden.

### Q4. What is the difference between unit testing and integration testing?

Unit testing verifies an individual class or method in isolation. Integration testing verifies whether multiple components work together correctly, potentially involving databases, Spring beans, or external infrastructure.

### Q5. What is @SpringBootTest?

`@SpringBootTest` loads the Spring Boot application context and is used for broader integration testing. It can also start an embedded web server when configured with `RANDOM_PORT` or `DEFINED_PORT`.

### Q6. What is the difference between @SpringBootTest and @WebMvcTest?

`@SpringBootTest` loads a broad application context and can test multiple application layers together. `@WebMvcTest` loads a limited MVC test slice and focuses on controllers, request mapping, validation, and HTTP responses.

### Q7. What is the difference between @WebMvcTest and MockMvc?

`@WebMvcTest` is an annotation that configures a Spring MVC test slice. `MockMvc` is an API used inside tests to execute and verify HTTP requests through Spring MVC without starting a real HTTP server.

### Q8. What is @DataJpaTest?

`@DataJpaTest` is a Spring Boot test slice for testing JPA entities and repositories. It generally runs tests transactionally and rolls back changes after each test.

### Q9. Why do we use Testcontainers?

Testcontainers provides disposable containers for real infrastructure dependencies such as PostgreSQL, Kafka, and Redis. It helps integration tests behave more like the actual production environment.

### Q10. What is contract testing?

Contract testing verifies that a service follows the communication contract expected by another service. It helps detect breaking API or message changes before deployment.

### Q11. What is consumer-driven contract testing?

It is an approach in which the consumer defines its expectations about a provider's API. The provider then verifies that its implementation satisfies those expectations.

### Q12. What is code coverage?

Code coverage measures how much of the application code is executed during automated tests. Common metrics include line, branch, method, and instruction coverage.

### Q13. Does 100% code coverage guarantee bug-free software?

No. Coverage only indicates which code was executed. It does not guarantee that assertions are meaningful, requirements are correct, or all possible input combinations have been tested.

### Q14. What is TDD?

Test-driven development is a development methodology where tests are written before production code. It follows the Red-Green-Refactor cycle.

### Q15. Explain the Red-Green-Refactor cycle.

- Red: Write a test that initially fails.
- Green: Write the minimum code required to pass the test.
- Refactor: Improve the implementation without breaking existing tests.

### Q16. What is performance testing?

Performance testing evaluates application behavior under different workloads by measuring response time, throughput, latency, resource utilization, and error rate.

### Q17. What is the difference between load testing and stress testing?

Load testing evaluates behavior under expected workload conditions. Stress testing pushes the system beyond its expected capacity to identify performance limits and failure behavior.

### Q18. What is the difference between @Mock and @MockitoBean?

`@Mock` creates a Mockito mock object, generally used in standalone unit tests. `@MockitoBean` creates or replaces a bean with a Mockito mock inside the Spring application context.

### Q19. What is the difference between @MockBean and @MockitoBean?

`@MockBean` is the older Spring Boot testing annotation. `@MockitoBean` is the newer Spring Framework annotation for overriding beans with Mockito mocks. For newer Spring Boot and Spring Framework versions, prefer the supported `@MockitoBean` API.

### Q20. How do you test a Spring Boot microservice that uses PostgreSQL and Kafka?

I would use different testing levels:

1. JUnit 5 and Mockito for service-layer unit tests.
2. `@WebMvcTest` for REST controller tests.
3. `@DataJpaTest` with PostgreSQL Testcontainers for repository tests.
4. Kafka Testcontainers for producer and consumer integration tests.
5. Contract testing for communication between services.
6. `@SpringBootTest` for critical end-to-end application workflows.
7. JMeter or k6 for performance testing.

This provides confidence at individual component, infrastructure, and service communication boundaries.

### Q21. How do you test exception scenarios?

I use JUnit's `assertThrows()` to validate expected exceptions in unit tests. For REST APIs, I use MockMvc to verify HTTP status codes and standardized error response bodies. Integration tests can verify exception translation and transaction rollback behavior.

### Q22. How do you avoid flaky integration tests?

I avoid shared mutable state, hardcoded sleeps, and dependencies on test execution order. I use deterministic test data, reliable synchronization, isolated infrastructure, and controlled external dependencies.

### Q23. How do you test a Kafka consumer?

I test message processing logic independently using unit tests, then use a Kafka Testcontainer for integration testing. I verify message deserialization, successful processing, retry behavior, duplicate-message handling, and dead-letter queue behavior.

### Q24. How do you decide what to mock?

I generally mock external dependencies such as repositories, HTTP clients, or messaging clients in isolated unit tests. For integration tests, I use real components when their interaction is what I need to verify. The decision depends on the behavior under test.

---

## 19. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| JUnit 5 | Java testing framework |
| Mockito | Mocking framework |
| `@Mock` | Creates a mock object |
| `@Spy` | Wraps a real object |
| `@InjectMocks` | Injects mocks into the test subject |
| `when()` | Configures mock behavior |
| `verify()` | Verifies method interactions |
| Unit Testing | Tests an isolated unit |
| Integration Testing | Tests interactions between components |
| `@SpringBootTest` | Loads broad Spring Boot application context |
| `@WebMvcTest` | Tests the MVC layer |
| `MockMvc` | Executes simulated MVC HTTP requests |
| `@DataJpaTest` | Tests JPA repositories and entities |
| Testcontainers | Runs real infrastructure in disposable containers |
| Contract Testing | Verifies compatibility between service boundaries |
| JaCoCo | Java code coverage tool |
| Line Coverage | Measures executed lines |
| Branch Coverage | Measures executed conditional branches |
| TDD | Red-Green-Refactor |
| Load Testing | Tests expected workload |
| Stress Testing | Tests beyond expected capacity |
| Spike Testing | Tests sudden traffic changes |
| Endurance Testing | Tests sustained workload |
| JMeter | Load and performance testing |
| k6 | Scriptable performance testing |
| JMH | Java microbenchmarking |

### Final Interview Takeaway

For a production-grade Spring Boot microservice, I would combine JUnit 5 and Mockito for fast unit tests, `@WebMvcTest` for controller validation, `@DataJpaTest` for persistence testing, Testcontainers for real infrastructure integration, contract testing for microservice compatibility, and performance testing with JMeter or k6.

The objective is not simply to achieve high code coverage. It is to verify business correctness, component integration, service compatibility, reliability, and production performance.