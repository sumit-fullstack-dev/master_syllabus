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

4.3 REST API Development
- REST principles.
- Resource-oriented design.
- HTTP methods.
- HTTP status codes.
- Request and response lifecycle.
- DTO vs Entity.
- Request validation.
- Pagination.
- Sorting and filtering.
- API versioning.
- Error response design.
- Content negotiation.
- HATEOAS fundamentals.
- OpenAPI and Swagger.
- API backward compatibility.
4.4 Spring Data and Persistence
- Spring Data JPA.
- Hibernate internals.
- Entity lifecycle.
- Entity states.
- Persistence context.
- First-level cache.
- Second-level cache.
- Dirty checking.
- Lazy vs eager loading.
- N+1 query problem.
- Fetch joins.
- Entity relationships.
- Cascade operations.
- Orphan removal.
- JPQL and Criteria API.
- Native SQL queries.
- Specifications.
- Auditing.
4.5 Spring Transaction Management
- ACID.
- @Transactional.
- Transaction boundaries.
- Propagation types.
- Isolation levels.
- Rollback rules.
- Read-only transactions.
- Optimistic locking.
- Pessimistic locking.
- Distributed transaction limitations.
- Transaction synchronization.
- Outbox pattern.
4.6 Backend Architecture
- Layered architecture.
- Controller-service-repository.
- Clean architecture.
- Hexagonal architecture.
- Domain-driven design.
- Modular monolith.
- Repository pattern.
- Specification pattern.
- Strategy pattern.
- Factory pattern.
- Dependency injection.
- Separation of concerns.
4.7 Asynchronous Backend Engineering
- @Async.
- CompletableFuture.
- Executor configuration.
- Scheduling.
- @Scheduled.
- Event listeners.
- Application events.
- Async processing.
- Background jobs.
- Thread pool management.
- Request timeout management.
4.8 Backend Testing
- JUnit 5.
- Mockito.
- Mock vs Spy.
- Unit testing.
- Integration testing.
- @SpringBootTest.
- @WebMvcTest.
- @DataJpaTest.
- Testcontainers.
- Contract testing.
- Test coverage.
- Test-driven development.
- Performance testing.