

# 9.1 API Fundamentals

## 1. What is an API?

API stands for **Application Programming Interface**.

An API defines how two or more software applications communicate with each other.

It provides a standard way for one application to request data or functionality from another application without needing to understand its internal implementation.

### 1.1 Real-World Example

Consider an e-commerce application.

When a user places an order:

1. The frontend sends an API request to the backend.
2. The backend validates the request.
3. The Order Service processes the order.
4. The Payment Service processes payment.
5. The backend returns a response to the frontend.

```text
          React Frontend
                |
                | HTTP Request
                v
          API Gateway
                |
                v
          Spring Boot API
                |
          +-----+------+
          |            |
          v            v
      Order Service  Payment Service
          |            |
          v            v
       Database    Payment Provider
          |
          v
      HTTP Response
          |
          v
      React Frontend
```

### 1.2 Why APIs Are Important

- Enable communication between frontend and backend.
- Connect independent microservices.
- Integrate third-party systems.
- Support mobile and web applications.
- Enable automation.
- Separate application implementation from its consumers.
- Allow different programming languages and technologies to communicate.

### 1.3 Common API Types

| API Type | Communication Style | Common Use Case |
|---|---|---|
| REST | HTTP resources | Web and mobile applications |
| SOAP | XML-based messaging | Enterprise integrations |
| GraphQL | Query-based API | Flexible frontend data fetching |
| gRPC | Protocol Buffers over HTTP/2 | Internal microservice communication |
| WebSocket | Full-duplex communication | Real-time applications |

---

## 2. REST API

REST stands for **Representational State Transfer**.

It is an architectural style for designing network-based applications.

REST APIs commonly use HTTP to expose resources through URLs and standard HTTP methods.

### 2.1 REST Principles

**1. Client-Server Architecture**

The client and server have separate responsibilities.

- Client handles the user interface.
- Server handles business logic and data processing.

**2. Statelessness**

Every request must contain the information required to process it.

The server does not depend on conversational client session state stored between requests.

For example, authentication information can be sent using a token.

**3. Cacheability**

Responses should indicate whether they can be cached.

HTTP cache headers help control caching behavior.

**4. Uniform Interface**

Resources are accessed through consistent URLs and standard HTTP methods.

**5. Layered System**

A client does not need to know whether it communicates directly with the application server or through intermediaries such as gateways and proxies.

**6. Code on Demand (Optional)**

A server can optionally provide executable code to clients.

This constraint is rarely central to typical REST API design.

### 2.2 REST Resource Design

REST APIs organize functionality around resources.

Example: Employee management API.

```text
GET     /api/employees
GET     /api/employees/101
POST    /api/employees
PUT     /api/employees/101
PATCH   /api/employees/101
DELETE  /api/employees/101
```

Here:

- `/employees` represents the employee collection.
- `/employees/101` represents a specific employee.

Use nouns for resource names rather than action-oriented URLs.

Prefer:

```text
POST /api/orders
```

Instead of:

```text
POST /api/createOrder
```

### 2.3 REST Request Example

Request:

```http
GET /api/employees/101 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer <access-token>
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "Rahul",
  "department": "Engineering",
  "active": true
}
```

### 2.4 REST Advantages

- Simple and widely supported.
- Uses standard HTTP.
- Easy integration with browsers and mobile applications.
- Supports HTTP caching.
- Supports stateless communication.
- Works well with microservices.
- Easy to document using OpenAPI.

### 2.5 REST Limitations

- Multiple API calls may be required to retrieve related data.
- Clients may receive more data than they need.
- HTTP/JSON overhead can be significant in high-volume internal communication.
- API versioning and backward compatibility require careful management.

---

## 3. SOAP API

SOAP stands for **Simple Object Access Protocol**.

It is a messaging protocol used for communication between applications.

SOAP commonly uses XML-based messages and provides standardized structures for exchanging information.

It is frequently used in enterprise systems, banking, payment integrations, and legacy applications.

### 3.1 SOAP Message Structure

A SOAP message contains four major components:

**1. Envelope**

Defines the beginning and end of the SOAP message.

**2. Header**

Contains optional metadata such as authentication, routing, and transaction information.

**3. Body**

Contains the actual request or response data.

**4. Fault**

Contains error information when message processing fails.

### 3.2 SOAP Request Example

```xml
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope
    xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">

    <soap:Header>
        <!-- Authentication or metadata -->
    </soap:Header>

    <soap:Body>
        <GetEmployeeRequest>
            <EmployeeId>101</EmployeeId>
        </GetEmployeeRequest>
    </soap:Body>

</soap:Envelope>
```

### 3.3 SOAP Response Example

```xml
<soap:Envelope
    xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">

    <soap:Body>
        <GetEmployeeResponse>
            <EmployeeId>101</EmployeeId>
            <Name>Rahul</Name>
            <Department>Engineering</Department>
        </GetEmployeeResponse>
    </soap:Body>

</soap:Envelope>
```

### 3.4 WSDL

WSDL stands for **Web Services Description Language**.

It is an XML-based document that describes a SOAP web service.

It defines:

- Available operations.
- Request and response message structures.
- Data types.
- Service endpoints.
- Communication bindings.

Example:

```text
EmployeeService.wsdl
```

A client can use the WSDL to generate service interfaces and client code.

### 3.5 SOAP Fault

SOAP uses a standardized Fault structure to communicate errors.

Example:

```xml
<soap:Fault>
    <faultcode>soap:Server</faultcode>
    <faultstring>Internal processing error</faultstring>
</soap:Fault>
```

### 3.6 WS-* Standards

SOAP ecosystems commonly use additional WS-* standards.

Examples:

- WS-Security: Message-level security.
- WS-ReliableMessaging: Reliable message delivery.
- WS-Addressing: Message addressing information.
- WS-AtomicTransaction: Transaction coordination.

These capabilities are particularly relevant in enterprise integrations.

### 3.7 SOAP Advantages

- Strongly defined message contracts.
- XML-based standardized messaging.
- Supports enterprise security standards.
- Supports message-level security.
- Supports reliable messaging extensions.
- Suitable for complex enterprise integrations.

### 3.8 SOAP Limitations

- XML messages are verbose.
- More complex than typical REST APIs.
- Higher processing overhead in many use cases.
- Requires SOAP-specific tooling and standards.
- Less convenient for lightweight frontend integrations.

---

## 4. GraphQL

GraphQL is a query language and runtime for APIs.

It allows clients to request exactly the data they need.

Unlike traditional REST APIs, GraphQL commonly exposes multiple resource operations through a single endpoint.

It was developed by Facebook and is now maintained as an open-source specification and ecosystem.

### 4.1 REST vs GraphQL Example

Suppose a frontend needs:

- Employee name.
- Department name.
- Manager name.

With REST, the client may need multiple requests:

```http
GET /api/employees/101
GET /api/departments/10
GET /api/employees/manager/101
```

With GraphQL, the client can request the required information in one query:

```graphql
query {
  employee(id: 101) {
    name
    department {
      name
    }
    manager {
      name
    }
  }
}
```

Possible response:

```json
{
  "data": {
    "employee": {
      "name": "Rahul",
      "department": {
        "name": "Engineering"
      },
      "manager": {
        "name": "Amit"
      }
    }
  }
}
```

### 4.2 GraphQL Core Concepts

**1. Schema**

Defines available data types and operations.

**2. Query**

Reads data.

**3. Mutation**

Creates, updates, or deletes data.

**4. Subscription**

Provides a mechanism for receiving real-time updates, commonly over WebSockets.

**5. Resolver**

A function responsible for retrieving or modifying data for a particular field.

### 4.3 GraphQL Schema Example

```graphql
type Employee {
    id: ID!
    name: String!
    department: Department
}

type Department {
    id: ID!
    name: String!
}

type Query {
    employee(id: ID!): Employee
}

type Mutation {
    createEmployee(name: String!): Employee
}
```

### 4.4 GraphQL Query Example

```graphql
query {
    employee(id: "101") {
        id
        name
        department {
            name
        }
    }
}
```

### 4.5 GraphQL Mutation Example

```graphql
mutation {
    createEmployee(name: "Rahul") {
        id
        name
    }
}
```

### 4.6 GraphQL Resolver

A resolver provides the implementation for a schema field.

Conceptual Java example using Spring GraphQL:

```java
@Controller
public class EmployeeController {

    private final EmployeeService employeeService;

    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }

    @QueryMapping
    public Employee employee(@Argument Long id) {
        return employeeService.findById(id);
    }
}
```

The GraphQL schema and resolver together define how the query is executed.

### 4.7 GraphQL Advantages

- Clients request only required fields.
- Reduces over-fetching.
- Can reduce multiple frontend API calls.
- Strong schema and type system.
- Supports queries, mutations, and subscriptions.
- Useful for complex frontend data requirements.

### 4.8 GraphQL Limitations

- Query complexity can create performance problems.
- N+1 database query issues can occur.
- HTTP caching is less straightforward than resource-oriented REST caching.
- Requires careful authorization at field and resolver levels.
- Requires query depth and complexity limits.
- Can be more complex to operate and monitor.

---

## 5. gRPC

gRPC is a high-performance Remote Procedure Call (RPC) framework originally developed by Google.

It allows one application to invoke methods on another application as though they were local method calls.

It commonly uses:

- HTTP/2 for transport.
- Protocol Buffers for serialization.
- Generated client and server code.

It is widely used for internal microservice communication.

### 5.1 How gRPC Works

```text
        Client Service
              |
              v
       Generated Client
              |
              v
       Protocol Buffers
              |
              v
            HTTP/2
              |
              v
        gRPC Server
              |
              v
        Business Logic
```

### 5.2 Protocol Buffers

Protocol Buffers (Protobuf) is a language-neutral, platform-neutral serialization format.

It defines structured messages using `.proto` files.

Example:

```protobuf
syntax = "proto3";

service EmployeeService {

    rpc GetEmployee(EmployeeRequest)
        returns (EmployeeResponse);
}

message EmployeeRequest {
    int64 employee_id = 1;
}

message EmployeeResponse {
    int64 employee_id = 1;
    string name = 2;
    string department = 3;
}
```

The `.proto` definition can generate client and server code for supported programming languages.

### 5.3 gRPC Communication Types

gRPC supports four communication patterns.

**1. Unary RPC**

One request and one response.

```text
Client ---- Request ----> Server
Client <--- Response ---- Server
```

**2. Server Streaming**

One request followed by multiple responses.

```text
Client ---- Request ----> Server

Client <--- Response 1 -- Server
Client <--- Response 2 -- Server
Client <--- Response 3 -- Server
```

**3. Client Streaming**

Multiple requests followed by one response.

```text
Client ---- Request 1 --> Server
Client ---- Request 2 --> Server
Client ---- Request 3 --> Server

Client <--- Response ---- Server
```

**4. Bidirectional Streaming**

Both client and server can send multiple messages independently over a stream.

```text
Client <---- Multiple Messages ----> Server
```

### 5.4 gRPC Advantages

- Efficient binary serialization.
- HTTP/2 transport.
- Strongly typed service contracts.
- Generated client and server code.
- Streaming support.
- Suitable for internal service-to-service communication.
- Supports multiple programming languages.

### 5.5 gRPC Limitations

- Browser integration generally requires gRPC-Web or a compatible gateway.
- Debugging binary payloads is less convenient than JSON.
- HTTP/2 infrastructure support is important.
- Requires schema and code generation.
- Public API adoption may be less convenient for simple browser clients.

---

## 6. WebSockets

WebSocket is a communication protocol that enables persistent, full-duplex communication between a client and a server over a single connection.

Unlike typical HTTP request-response communication, both parties can send messages independently after the connection is established.

### 6.1 HTTP vs WebSocket

**HTTP**

```text
Client ---- Request ----> Server
Client <--- Response ---- Server

Client ---- Request ----> Server
Client <--- Response ---- Server
```

**WebSocket**

```text
Client <=================> Server

Client ---- Message ----> Server
Client <--- Message ----- Server
Client ---- Message ----> Server
```

### 6.2 WebSocket Handshake

A WebSocket connection generally starts with an HTTP request that asks the server to upgrade the connection.

Example:

```http
GET /ws HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: example-key
Sec-WebSocket-Version: 13
```

The server responds:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: server-generated-value
```

After a successful handshake, communication continues using the WebSocket protocol.

Secure WebSockets use `wss://`, while non-secure WebSockets use `ws://`.

### 6.3 WebSocket Use Cases

- Live notifications.
- Chat applications.
- Real-time dashboards.
- Multiplayer games.
- Stock price updates.
- Live GPS tracking.
- Collaborative applications.
- Monitoring systems.

### 6.4 WebSocket Advantages

- Persistent connection.
- Full-duplex communication.
- Low-latency message exchange.
- Server can push updates without waiting for another client request.
- Useful for real-time applications.

### 6.5 WebSocket Limitations

- Connection management is more complex.
- Requires heartbeat and reconnect mechanisms.
- Scaling may require a message broker or shared messaging layer.
- Load balancers and proxies must support WebSocket connections.
- Authorization and connection lifecycle management require careful implementation.

### 6.6 WebSocket vs Server-Sent Events

| WebSocket | Server-Sent Events (SSE) |
|---|---|
| Full-duplex communication | Server-to-client communication |
| Client and server can send messages | Server pushes events to client |
| Uses WebSocket protocol | Uses HTTP |
| Supports binary and text frames | Text-based event stream |
| Useful for chat and interactive systems | Useful for notifications and live updates |

---

## 7. HTTP Methods

HTTP methods define the operation a client wants to perform on a resource.

The most common methods are:

### 7.1 GET

Retrieves a resource.

Example:

```http
GET /api/employees/101
```

Response:

```json
{
  "id": 101,
  "name": "Rahul"
}
```

Characteristics:

- Safe: should not change server state.
- Idempotent: repeating the request has the same intended effect.
- Commonly cacheable when response rules allow.

### 7.2 POST

Creates a resource or performs an operation that is not defined as a simple replacement or modification.

Example:

```http
POST /api/employees
Content-Type: application/json
```

Request:

```json
{
  "name": "Rahul",
  "department": "Engineering"
}
```

Response:

```http
HTTP/1.1 201 Created
```

Characteristics:

- Not generally idempotent.
- Commonly used for resource creation.
- Can be used for business operations.

### 7.3 PUT

Replaces the state of a resource with the supplied representation.

Example:

```http
PUT /api/employees/101
Content-Type: application/json
```

Request:

```json
{
  "name": "Rahul Kumar",
  "department": "Technology"
}
```

Characteristics:

- Idempotent by HTTP semantics.
- Usually represents a complete replacement of the target resource.
- Repeating the same request should produce the same intended resource state.

### 7.4 PATCH

Applies a partial modification to a resource.

Example:

```http
PATCH /api/employees/101
Content-Type: application/json
```

Request:

```json
{
  "department": "Technology"
}
```

Characteristics:

- Used for partial updates.
- Idempotency depends on the patch operation.
- Can update only selected fields.

### 7.5 DELETE

Deletes a resource.

Example:

```http
DELETE /api/employees/101
```

Characteristics:

- Idempotent by HTTP semantics.
- Repeating a deletion should leave the resource in the same deleted state.
- The response may differ between the first and subsequent requests.

### 7.6 HEAD

Similar to GET, but the server returns headers without the response body.

Example:

```http
HEAD /api/employees/101
```

Useful for checking resource metadata.

### 7.7 OPTIONS

Returns communication options supported by a resource.

It is commonly used during CORS preflight requests.

Example:

```http
OPTIONS /api/employees
```

### 7.8 HTTP Method Comparison

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Read resource | Yes | Yes |
| POST | Create or process | No | Not generally |
| PUT | Replace resource | No | Yes |
| PATCH | Partially update | No | Depends on operation |
| DELETE | Delete resource | No | Yes |
| HEAD | Read headers | Yes | Yes |
| OPTIONS | Discover options | Yes | Yes |

**Interview point:**

Safe means the method is intended not to change server state.

Idempotent means repeating the same request has the same intended effect as performing it once.

---

## 8. HTTP Headers

HTTP headers carry additional metadata about requests and responses.

They help communicate content formats, authentication information, caching policies, and other request-processing details.

### 8.1 Common Request Headers

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| Accept | Specifies acceptable response media types |
| Content-Type | Specifies request body format |
| Authorization | Carries authentication credentials |
| User-Agent | Identifies the client |
| Cookie | Sends stored cookies |
| Accept-Language | Specifies preferred languages |
| Cache-Control | Defines caching directives |
| Origin | Identifies the request origin |
| If-None-Match | Supports conditional requests using ETags |

Example:

```http
POST /api/orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer <access-token>
```

### 8.2 Common Response Headers

| Header | Purpose |
|---|---|
| Content-Type | Response body format |
| Content-Length | Response body length |
| Cache-Control | Caching policy |
| Set-Cookie | Sets a cookie |
| Location | Identifies a resource location |
| ETag | Resource version identifier |
| Access-Control-Allow-Origin | CORS origin policy |
| Retry-After | Indicates when a retry may be appropriate |
| WWW-Authenticate | Authentication challenge |

### 8.3 Content-Type vs Accept

This is a common interview question.

**Content-Type**

Defines the format of the body being sent.

Example:

```http
Content-Type: application/json
```

**Accept**

Defines the response format the client can accept.

Example:

```http
Accept: application/json
```

Easy way to remember:

- Content-Type: What am I sending?
- Accept: What response do I want?

### 8.4 Authorization Header

Example:

```http
Authorization: Bearer eyJhbGciOi...
```

The client sends an access token to authenticate the request.

The backend validates the token and checks the user's permissions before allowing access to protected resources.

### 8.5 Cache-Control Header

Example:

```http
Cache-Control: no-store
```

This instructs caches not to store the response.

Another example:

```http
Cache-Control: public, max-age=3600
```

This allows the response to be cached by shared caches for the specified duration, subject to HTTP caching rules.

---

## 9. HTTP Status Codes

HTTP status codes indicate the result of processing an HTTP request.

They are divided into five major categories.

### 9.1 1xx – Informational

The request has been received and processing continues.

Example:

| Code | Meaning |
|---|---|
| 100 | Continue |
| 101 | Switching Protocols |

### 9.2 2xx – Success

The request was successfully received, understood, and processed.

| Code | Meaning | Use Case |
|---|---|---|
| 200 | OK | Successful GET |
| 201 | Created | Resource created |
| 202 | Accepted | Request accepted for asynchronous processing |
| 204 | No Content | Successful operation without response body |

### 9.3 3xx – Redirection

Additional action is required to complete the request.

| Code | Meaning | Use Case |
|---|---|---|
| 301 | Moved Permanently | Permanent resource redirection |
| 302 | Found | Temporary redirection |
| 304 | Not Modified | Cached resource remains valid |
| 307 | Temporary Redirect | Temporary redirect preserving method |
| 308 | Permanent Redirect | Permanent redirect preserving method |

### 9.4 4xx – Client Errors

The request contains an issue or cannot be fulfilled due to client-side conditions.

| Code | Meaning | Use Case |
|---|---|---|
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource does not exist |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 406 | Not Acceptable | No acceptable response representation |
| 408 | Request Timeout | Request timed out |
| 409 | Conflict | Resource state conflict |
| 410 | Gone | Resource is no longer available |
| 413 | Content Too Large | Request body exceeds allowed size |
| 415 | Unsupported Media Type | Unsupported request content type |
| 422 | Unprocessable Content | Request content cannot be processed semantically |
| 429 | Too Many Requests | Rate limit exceeded |

### 9.5 5xx – Server Errors

The server failed to fulfill a valid request.

| Code | Meaning | Use Case |
|---|---|---|
| 500 | Internal Server Error | Unexpected server failure |
| 501 | Not Implemented | Server does not support functionality |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream server timed out |

### 9.6 Important Interview Differences

**401 vs 403**

- 401: Authentication is missing or invalid.
- 403: The request is understood, but the client is not allowed to perform the operation.

**400 vs 422**

- 400: The request is malformed or invalid.
- 422: The request content is syntactically understood but cannot be processed semantically.

**500 vs 503**

- 500: Unexpected internal server error.
- 503: Service is temporarily unable to handle requests.

**502 vs 504**

- 502: Gateway received an invalid response from an upstream service.
- 504: Gateway did not receive a timely response from an upstream service.

---

## 10. HTTP Request Lifecycle

The HTTP request lifecycle describes how a request travels from a client to the server and how the response returns.

### 10.1 High-Level Request Lifecycle

```text
              Client
                 |
                 v
          DNS Resolution
                 |
                 v
        TCP Connection Setup
                 |
                 v
        TLS Handshake (HTTPS)
                 |
                 v
          HTTP Request
                 |
                 v
          Load Balancer
                 |
                 v
           API Gateway
                 |
                 v
         Spring Security
                 |
                 v
       DispatcherServlet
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
                 |
                 v
          HTTP Response
                 |
                 v
             Client
```

This is a simplified flow. Actual infrastructure may include reverse proxies, service meshes, caches, and other intermediaries.

### 10.2 Step-by-Step Request Lifecycle

**Step 1: DNS Resolution**

The client resolves the API hostname into an IP address.

Example:

```text
api.example.com -> 192.0.2.10
```

**Step 2: Connection Establishment**

For HTTP/1.1 or HTTP/2 over TCP, a TCP connection is established.

For HTTPS, TLS negotiation follows or is integrated into the connection setup depending on the protocol.

**Step 3: TLS Handshake**

The client and server establish encryption parameters and authenticate the server using its certificate.

With mutual TLS, the client also presents a certificate.

**Step 4: HTTP Request**

The client sends:

- HTTP method.
- URL.
- Headers.
- Optional request body.

**Step 5: Load Balancer**

The load balancer distributes traffic across available application instances.

**Step 6: API Gateway**

The gateway may perform:

- Routing.
- Authentication.
- Rate limiting.
- Request transformation.
- Logging.
- API version routing.

**Step 7: Spring Security Filter Chain**

Security filters perform authentication and authorization-related processing.

For example:

- Extract JWT.
- Validate token signature and claims.
- Check authentication.
- Enforce configured access rules.

**Step 8: DispatcherServlet**

Spring MVC's DispatcherServlet acts as the front controller.

It receives the request and coordinates handler selection and execution.

**Step 9: Controller**

The controller handles the HTTP endpoint and maps request data into application-level inputs.

**Step 10: Service Layer**

The service layer executes business logic.

**Step 11: Repository Layer**

The repository communicates with the database through technologies such as Spring Data JPA and Hibernate.

**Step 12: Database**

The database executes queries and returns results.

**Step 13: Response Processing**

The service returns the result to the controller.

Spring MVC converts the response into the appropriate representation, often JSON through an HTTP message converter.

**Step 14: HTTP Response**

The server returns:

- Status code.
- Response headers.
- Response body, if applicable.

**Step 15: Client Processing**

The frontend receives the response and updates the UI.

### 10.3 Spring Boot Request Lifecycle

A simplified Spring MVC request flow:

```text
HTTP Request
     |
     v
Servlet Container
     |
     v
Filters
     |
     v
DispatcherServlet
     |
     v
HandlerMapping
     |
     v
HandlerAdapter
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
     |
     v
HttpMessageConverter
     |
     v
HTTP Response
```

Important Spring components:

| Component | Responsibility |
|---|---|
| Servlet Container | Manages servlet execution |
| Filter | Processes requests before or after servlet handling |
| DispatcherServlet | Front controller |
| HandlerMapping | Finds the appropriate handler |
| HandlerAdapter | Invokes the selected handler |
| Controller | Handles API endpoint |
| Service | Implements business logic |
| Repository | Handles persistence |
| HttpMessageConverter | Converts request and response bodies |

---

## 11. API Contracts

An API contract defines how a client and server communicate.

It specifies the expected structure and behavior of an API.

A contract establishes a shared understanding between frontend developers, backend developers, testers, and external consumers.

### 11.1 What Does an API Contract Contain?

A typical API contract defines:

- Endpoint URL.
- HTTP method.
- Request headers.
- Path parameters.
- Query parameters.
- Request body.
- Response body.
- HTTP status codes.
- Validation rules.
- Authentication requirements.
- Authorization requirements.
- Error response format.
- Pagination rules.
- API versioning.
- Rate limits, where applicable.

### 11.2 Example API Contract

Endpoint:

```http
POST /api/v1/employees
```

Request headers:

```http
Content-Type: application/json
Authorization: Bearer <access-token>
```

Request body:

```json
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "department": "Engineering"
}
```

Successful response:

```http
HTTP/1.1 201 Created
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

Validation error:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Invalid request",
  "details": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ]
}
```

### 11.3 OpenAPI Specification

OpenAPI is a standard specification for describing HTTP APIs.

It allows teams to define API contracts in a machine-readable format.

It can be used to:

- Generate API documentation.
- Generate client SDKs.
- Validate API definitions.
- Support contract testing.
- Enable frontend and backend parallel development.

Example OpenAPI definition:

```yaml
openapi: 3.0.3

info:
  title: Employee API
  version: 1.0.0

paths:
  /api/v1/employees:
    post:
      summary: Create employee
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - name
                - email
              properties:
                name:
                  type: string
                email:
                  type: string
                  format: email

      responses:
        '201':
          description: Employee created successfully

        '400':
          description: Invalid request
```

### 11.4 Swagger

Swagger is a collection of tools commonly used to work with OpenAPI definitions.

Examples:

- Swagger UI: Interactive API documentation.
- Swagger Editor: Design and edit API specifications.
- Swagger Codegen: Generate client SDKs and server stubs.

In Spring Boot, Springdoc OpenAPI is commonly used to generate OpenAPI documentation.

### 11.5 API Contract Testing

Contract testing verifies that a service follows its agreed API contract.

Example:

Suppose the frontend expects:

```json
{
  "id": 101,
  "name": "Rahul"
}
```

But a backend deployment changes the response to:

```json
{
  "employeeId": 101,
  "fullName": "Rahul"
}
```

The frontend may break because the contract has changed.

Contract testing helps detect such incompatibilities before deployment.

Common approaches include:

- Consumer-driven contract testing.
- Provider contract verification.
- OpenAPI-based schema validation.
- Pact.

### 11.6 API Contract Best Practices

- Define contracts before implementation.
- Use consistent naming conventions.
- Maintain standard error responses.
- Validate request and response schemas.
- Document status codes.
- Define authentication requirements.
- Maintain backward compatibility.
- Avoid unnecessary breaking changes.
- Automate contract validation.
- Publish versioned API documentation.

---

## 12. REST vs SOAP vs GraphQL vs gRPC vs WebSockets

This is an important SDE-2 interview comparison.

| Feature | REST | SOAP | GraphQL | gRPC | WebSocket |
|---|---|---|---|---|---|
| Type | Architectural style | Messaging protocol | Query language and runtime | RPC framework | Communication protocol |
| Typical data format | JSON | XML | JSON responses commonly | Protocol Buffers | Text or binary frames |
| Transport | Commonly HTTP | HTTP and other supported transports | Commonly HTTP | HTTP/2 | Starts with HTTP upgrade |
| Communication | Request-response | Request-response or messaging patterns | Request-response and subscriptions | Unary and streaming RPC | Full-duplex |
| Contract | OpenAPI commonly | WSDL | GraphQL schema | `.proto` | Application-defined message contract |
| Main use | Public and web APIs | Enterprise integrations | Flexible data fetching | Internal microservices | Real-time communication |

### When to Use Each

**REST**

Use when building standard web APIs, mobile APIs, and resource-oriented services.

**SOAP**

Use when integrating with legacy enterprise systems or systems that depend on SOAP and WS-* standards.

**GraphQL**

Use when frontend applications need flexible data selection across related resources.

**gRPC**

Use for efficient, strongly typed communication between internal services, especially when streaming is useful.

**WebSockets**

Use when both client and server need to exchange messages in real time.

---

## 13. API Design Best Practices

### 13.1 Resource Naming

Prefer resource-oriented URLs.

Good:

```text
GET /api/v1/employees
GET /api/v1/employees/101
```

Avoid:

```text
GET /api/getAllEmployees
GET /api/getEmployeeById/101
```

### 13.2 Use Correct HTTP Methods

- GET for reading.
- POST for creating or processing.
- PUT for replacing.
- PATCH for partial updates.
- DELETE for deleting.

### 13.3 Use Correct Status Codes

Return meaningful HTTP status codes.

Examples:

- 200 for successful retrieval.
- 201 for resource creation.
- 204 for successful operation without a response body.
- 400 for invalid requests.
- 401 for authentication failure.
- 403 for authorization failure.
- 404 for missing resources.
- 409 for conflicts.
- 500 for unexpected server failures.

### 13.4 Input Validation

Validate incoming requests at the API boundary.

Spring Boot example:

```java
public class EmployeeRequest {

    @NotBlank
    private String name;

    @Email
    @NotBlank
    private String email;

    // Getters and setters
}
```

Controller:

```java
@PostMapping("/employees")
public ResponseEntity<EmployeeResponse> createEmployee(
        @Valid @RequestBody EmployeeRequest request) {

    EmployeeResponse response =
            employeeService.createEmployee(request);

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .body(response);
}
```

### 13.5 Pagination

Avoid returning thousands of records in a single API response.

Example:

```http
GET /api/v1/employees?page=0&size=20
```

### 13.6 Filtering and Sorting

Example:

```http
GET /api/v1/employees?department=Engineering&sort=name,asc
```

### 13.7 API Versioning

Versioning helps evolve APIs while maintaining compatibility.

Example:

```text
/api/v1/employees
/api/v2/employees
```

### 13.8 Security

- Use HTTPS.
- Authenticate requests.
- Enforce authorization.
- Validate input.
- Apply rate limiting.
- Avoid exposing sensitive information.
- Use appropriate CORS policies.
- Protect against injection and other API vulnerabilities.

---

## 14. Common API Interview Questions and Answers

### Q1. What is an API?

An API is an interface that allows different software applications to communicate.

It defines how requests are made, what data is exchanged, and how responses are returned.

### Q2. What is REST?

REST is an architectural style for designing network-based applications.

It uses resource-oriented URLs, standard HTTP methods, stateless communication, and a uniform interface.

### Q3. What is the difference between REST and SOAP?

REST is an architectural style commonly implemented using HTTP and JSON.

SOAP is a messaging protocol that uses structured XML messages and supports enterprise standards such as WS-Security.

REST is generally simpler for web APIs, while SOAP is often found in enterprise and legacy integrations.

### Q4. What is GraphQL?

GraphQL is a query language and runtime for APIs.

It allows clients to request specific fields and related data through a defined schema.

### Q5. What is gRPC?

gRPC is a remote procedure call framework that commonly uses HTTP/2 and Protocol Buffers.

It supports strongly typed service contracts and unary or streaming communication.

### Q6. What is WebSocket?

WebSocket is a protocol that provides persistent, full-duplex communication between a client and a server.

It is useful for chat applications, live notifications, and real-time dashboards.

### Q7. What is the difference between PUT and PATCH?

PUT replaces the target resource representation.

PATCH applies partial modifications to the resource.

PUT is idempotent by HTTP semantics, while PATCH idempotency depends on the specific operation.

### Q8. What is the difference between POST and PUT?

POST is commonly used to create resources or execute operations where the server determines the result or resource identifier.

PUT is used to create or replace a resource at a known target URI.

PUT is idempotent, while POST is not generally idempotent.

### Q9. What is idempotency in HTTP?

An operation is idempotent if repeating the same request has the same intended effect as performing it once.

GET, PUT, and DELETE are defined as idempotent methods.

POST is not generally idempotent.

### Q10. What is the difference between 401 and 403?

401 means valid authentication credentials are missing or not accepted.

403 means the server understands the request but refuses authorization.

### Q11. What is the difference between 502 and 504?

502 indicates that a gateway received an invalid response from an upstream server.

504 indicates that the gateway did not receive a timely response from an upstream server.

### Q12. What is an API contract?

An API contract defines how a client and server communicate.

It specifies endpoints, methods, request and response schemas, status codes, validation rules, and security requirements.

### Q13. What is OpenAPI?

OpenAPI is a standard specification for describing HTTP APIs in a machine-readable format.

It supports documentation, API tooling, client generation, and contract validation.

### Q14. What is the difference between Content-Type and Accept?

Content-Type describes the format of the request or response body.

Accept describes the response media types that the client can accept.

### Q15. Explain the Spring Boot request lifecycle.

A request enters the servlet container and passes through configured filters.

DispatcherServlet identifies the controller using HandlerMapping and invokes it through HandlerAdapter.

The controller calls the service layer, which interacts with repositories and databases.

The response is converted into the required format, usually JSON, and returned to the client.

### Q16. Why should APIs be stateless?

Stateless APIs do not depend on server-side conversational session state between requests.

This makes horizontal scaling, load balancing, and service recovery easier.

Each request carries the information needed for processing, such as authentication credentials and request parameters.

### Q17. How do you handle backward compatibility in APIs?

I avoid removing or renaming existing fields, preserve existing behavior, introduce optional fields carefully, and use versioning for breaking changes.

I also maintain API contracts and perform contract testing before releasing changes.

### Q18. When would you choose gRPC over REST?

I would consider gRPC for internal service-to-service communication when efficient serialization, strongly typed contracts, streaming, and HTTP/2 support are important.

For public browser-facing APIs, REST is often simpler and more widely compatible.

---

## 15. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| API | Interface for application communication |
| REST | Resource-oriented architectural style |
| SOAP | XML-based messaging protocol |
| GraphQL | Query language and API runtime |
| gRPC | High-performance RPC framework |
| WebSocket | Full-duplex communication protocol |
| GET | Retrieve resource |
| POST | Create or process |
| PUT | Replace resource |
| PATCH | Partially modify resource |
| DELETE | Delete resource |
| HEAD | Retrieve headers |
| OPTIONS | Discover communication options |
| Content-Type | Format of body being sent |
| Accept | Acceptable response format |
| Authorization | Authentication credentials |
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |
| WSDL | SOAP service description |
| Protobuf | Binary serialization format |
| OpenAPI | HTTP API specification |
| Swagger UI | Interactive API documentation |
| API Contract | Agreement between API consumer and provider |
| Idempotency | Repeated request has same intended effect |

---

## 16. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] What is an API and why is it needed?
- [ ] REST architectural principles.
- [ ] REST vs SOAP.
- [ ] REST vs GraphQL.
- [ ] REST vs gRPC.
- [ ] WebSocket vs HTTP.
- [ ] WebSocket vs SSE.
- [ ] HTTP methods and their semantics.
- [ ] Safe vs idempotent methods.
- [ ] HTTP request and response headers.
- [ ] Content-Type vs Accept.
- [ ] Important HTTP status codes.
- [ ] 401 vs 403.
- [ ] 400 vs 422.
- [ ] 500 vs 503.
- [ ] 502 vs 504.
- [ ] Complete HTTP request lifecycle.
- [ ] Spring Boot DispatcherServlet lifecycle.
- [ ] API contract design.
- [ ] OpenAPI and Swagger.
- [ ] Request validation.
- [ ] Pagination, filtering, and sorting.
- [ ] API versioning.
- [ ] Backward compatibility.
- [ ] API security fundamentals.
- [ ] Contract testing.

**Practical implementation goal:** Build an Employee Management API using Spring Boot. Implement GET, POST, PUT, PATCH, and DELETE endpoints, add request validation and standardized error responses, document the API using OpenAPI/Swagger, and write integration tests that verify the API contract.


# 9.2 API Design

API design is the process of defining how clients and backend services communicate. A well-designed API should be consistent, predictable, secure, scalable, easy to understand, and backward-compatible.

In enterprise applications, APIs are consumed by multiple clients, including React applications, mobile applications, external partners, and other microservices. Poor API design creates tight coupling, integration problems, performance bottlenecks, and maintenance difficulties.

## 1. Resource Modeling

Resource modeling is the process of identifying the business entities exposed through an API and representing them as resources.

In REST APIs, resources are usually represented using nouns rather than verbs.

### 1.1 Resource-oriented design

Consider an enterprise compliance application with the following entities:

- Users
- Compliance controls
- Audits
- Reports
- Departments

Each entity can be represented as a resource.

```http
GET    /api/v1/users
GET    /api/v1/users/101
POST   /api/v1/users
PUT    /api/v1/users/101
DELETE /api/v1/users/101

GET    /api/v1/controls
GET    /api/v1/controls/501
POST   /api/v1/controls
```

### 1.2 Resource relationships

Resources can have relationships with other resources.

For example:

- A department has multiple employees.
- An audit contains multiple audit findings.
- A user can own multiple compliance controls.

Possible URI structures:

```http
GET /api/v1/departments/10/employees
GET /api/v1/audits/200/findings
GET /api/v1/users/101/controls
```

Nested resources should represent meaningful relationships. Avoid deeply nested URIs because they become difficult to maintain.

For example, instead of:

```http
GET /api/v1/departments/10/employees/101/projects/501/tasks/1001
```

Consider exposing the task directly:

```http
GET /api/v1/tasks/1001
```

### 1.3 Avoid RPC-style resource naming

Avoid designing REST endpoints around actions when the operation can be represented through HTTP methods and resources.

Bad:

```http
GET  /api/v1/getUsers
POST /api/v1/createUser
POST /api/v1/deleteUser/101
```

Better:

```http
GET    /api/v1/users
POST   /api/v1/users
DELETE /api/v1/users/101
```

Some business operations do not map naturally to CRUD. For those cases, an action-oriented subresource can be reasonable.

```http
POST /api/v1/payments/1001/cancellations
POST /api/v1/audits/200/approvals
```

### 1.4 Resource modeling best practices

- Model APIs around business resources.
- Use nouns for resource names.
- Represent relationships clearly.
- Avoid exposing internal database table structures.
- Keep resource boundaries consistent with business ownership.
- Avoid unnecessarily deep nesting.
- Use DTOs rather than exposing persistence entities directly.

## 2. URI Conventions

A URI identifies a resource exposed by an API.

Consistent URI naming makes APIs easier to understand and integrate.

### 2.1 URI naming rules

Recommended conventions:

1. Use lowercase letters.
2. Use plural nouns for resource collections.
3. Separate multiple words using hyphens.
4. Avoid spaces and special characters.
5. Avoid file extensions such as `.json` unless required by a specific contract.
6. Use path parameters to identify individual resources.
7. Use query parameters for filtering, sorting, and pagination.
8. Maintain a consistent API prefix.

Examples:

```http
GET /api/v1/users
GET /api/v1/compliance-controls
GET /api/v1/compliance-controls/501
GET /api/v1/audit-reports
```

Avoid inconsistent naming:

```http
/api/v1/getUser
/api/v1/UserDetails
/api/v1/compliance_control
/api/v1/auditReports
```

### 2.2 Path parameters vs query parameters

**Path parameters** identify a particular resource.

```http
GET /api/v1/users/101
```

Here, `101` identifies the user.

**Query parameters** modify or narrow down a collection response.

```http
GET /api/v1/users?department=engineering&status=active
```

Here, the endpoint retrieves users matching the supplied conditions.

### 2.3 Path vs query parameter comparison

| Feature | Path parameter | Query parameter |
|---|---|---|
| Purpose | Identify a resource | Filter or modify results |
| Example | `/users/101` | `/users?status=active` |
| Usually required | Yes, for the identified resource | No |
| Common use | Resource identity | Filtering, sorting, pagination |

### 2.4 URI design example

```http
GET    /api/v1/controls
GET    /api/v1/controls/501
POST   /api/v1/controls
PUT    /api/v1/controls/501
PATCH  /api/v1/controls/501
DELETE /api/v1/controls/501

GET    /api/v1/controls?status=ACTIVE
GET    /api/v1/controls?department=FINANCE
```

## 3. API Versioning

API versioning allows an API to evolve without unexpectedly breaking existing clients.

Suppose a React application consumes an API that returns:

```json
{
  "id": 101,
  "name": "John"
}
```

A new version introduces a different response structure:

```json
{
  "userId": 101,
  "firstName": "John",
  "lastName": "Smith"
}
```

Existing clients expecting the `id` and `name` fields may stop working.

Versioning allows old and new clients to coexist during migration.

### 3.1 URI versioning

The version is included in the URL.

```http
GET /api/v1/users/101
GET /api/v2/users/101
```

Advantages:
- Easy to understand.
- Easy to test.
- Simple routing and monitoring.
- Explicit version visible in API requests.

Disadvantages:
- Multiple URI versions must be maintained.
- Can increase API maintenance effort.

This is a common and straightforward approach for enterprise REST APIs.

### 3.2 Query parameter versioning

The version is passed as a query parameter.

```http
GET /api/users/101?version=1
GET /api/users/101?version=2
```

Advantages:
- Version is configurable through query parameters.

Disadvantages:
- Less commonly used.
- Can complicate routing and API caching.

### 3.3 Header-based versioning

The version is supplied through a custom request header.

```http
GET /api/users/101
Accept-Version: v2
```

Advantages:
- Keeps the URI clean.
- Separates version information from resource identity.

Disadvantages:
- Version is less visible in the URL.
- Requires additional header configuration and testing.

### 3.4 Media type versioning

The version is represented using a custom media type in the `Accept` header.

```http
GET /api/users/101
Accept: application/vnd.company.user-v2+json
```

This approach uses content negotiation to select the API representation.

### 3.5 Versioning comparison

| Strategy | Example | Main characteristic |
|---|---|---|
| URI | `/api/v1/users` | Simple and explicit |
| Query parameter | `/api/users?version=1` | Version in query string |
| Header | `Accept-Version: v1` | Version in request header |
| Media type | `application/vnd.company.v1+json` | Version through content negotiation |

### 3.6 When should an API be versioned?

Consider introducing a new API version when making breaking changes, such as:

- Removing an existing response field.
- Renaming a field.
- Changing a field's data type.
- Changing the meaning of an existing field.
- Changing mandatory request fields.
- Changing response structure incompatibly.
- Modifying existing endpoint behavior in a way that breaks clients.

Not every change requires a new version.

Generally backward-compatible changes include:

- Adding an optional response field.
- Adding a new endpoint.
- Adding an optional request parameter.
- Adding a new optional capability.

However, even additive changes should be assessed against strict clients, generated SDKs, and consumers that reject unknown fields.

### 3.7 API deprecation strategy

A practical enterprise versioning strategy:

1. Introduce the new API version.
2. Keep the previous version operational.
3. Notify consumers about the migration.
4. Provide migration documentation.
5. Monitor usage of the old version.
6. Agree on a deprecation timeline.
7. Remove the old version only after the migration policy is satisfied.

HTTP responses may communicate deprecation through documented headers such as `Deprecation` and `Sunset`.

## 4. Pagination

Pagination divides a large collection into smaller results instead of returning every record in one response.

Without pagination, an API might return 100,000 compliance controls in a single request.

Problems include:

- High memory consumption.
- Large network payloads.
- Slow response times.
- Increased database load.
- Poor frontend performance.

Pagination improves API scalability and response efficiency.

### 4.1 Offset-based pagination

Offset pagination uses `page` and `size`, or `offset` and `limit`.

Example:

```http
GET /api/v1/controls?page=0&size=20
GET /api/v1/controls?page=1&size=20
GET /api/v1/controls?offset=40&limit=20
```

If the page size is 20:

| Page | Offset | Returned records |
|---|---:|---|
| 0 | 0 | 1–20 |
| 1 | 20 | 21–40 |
| 2 | 40 | 41–60 |

Formula:

```text
offset = pageNumber * pageSize
```

Example:

```text
pageNumber = 2
pageSize   = 20

offset = 2 * 20
offset = 40
```

### 4.2 Spring Boot implementation

Repository:

```java
public interface ControlRepository
        extends JpaRepository<Control, Long> {
}
```

Service:

```java
@Service
public class ControlService {

    private final ControlRepository repository;

    public ControlService(ControlRepository repository) {
        this.repository = repository;
    }

    public Page<Control> getControls(int page, int size) {

        Pageable pageable = PageRequest.of(
            page,
            size,
            Sort.by("id").ascending()
        );

        return repository.findAll(pageable);
    }
}
```

Controller:

```java
@RestController
@RequestMapping("/api/v1/controls")
public class ControlController {

    private final ControlService service;

    public ControlController(ControlService service) {
        this.service = service;
    }

    @GetMapping
    public Page<Control> getControls(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {

        if (page < 0 || size < 1 || size > 100) {
            throw new IllegalArgumentException(
                "Invalid pagination parameters"
            );
        }

        return service.getControls(page, size);
    }
}
```

In production, return DTOs rather than JPA entities and handle invalid parameters through standardized API error responses.

### 4.3 Pagination response structure

A typical response can include data and pagination metadata.

```json
{
  "content": [
    {
      "id": 501,
      "name": "Access Control",
      "status": "ACTIVE"
    },
    {
      "id": 502,
      "name": "Data Protection",
      "status": "ACTIVE"
    }
  ],
  "page": 0,
  "size": 20,
  "totalElements": 150,
  "totalPages": 8,
  "first": true,
  "last": false
}
```

### 4.4 Cursor-based pagination

Cursor pagination uses a reference to the last retrieved record instead of an offset.

Example:

```http
GET /api/v1/controls?limit=20
GET /api/v1/controls?limit=20&cursor=eyJpZCI6NTIw...
```

The server uses the cursor to find the next set of records.

A simplified SQL example:

```sql
SELECT *
FROM controls
WHERE id > 520
ORDER BY id
LIMIT 20;
```

The cursor may encode an identifier or a composite ordering position. In production, it should be opaque to clients and validated by the server.

Advantages:
- Efficient for large datasets when backed by suitable indexes.
- More stable when new records are inserted before the current position.
- Avoids increasingly expensive large offsets.

Disadvantages:
- Clients cannot directly jump to an arbitrary page.
- Cursor generation and validation require additional logic.
- Ordering must be deterministic.

### 4.5 Offset vs cursor pagination

| Feature | Offset pagination | Cursor pagination |
|---|---|---|
| Parameters | Page/offset and limit | Cursor and limit |
| Page jumping | Supported | Usually not supported |
| Large datasets | Large offsets can be expensive | Often more efficient |
| Concurrent inserts | Can cause duplicates or skipped rows | More stable with deterministic ordering |
| Implementation | Simpler | More complex |
| Best use | Admin screens and smaller datasets | Feeds and large datasets |

### 4.6 Pagination best practices

- Always define a deterministic sort order.
- Set a maximum page size.
- Validate page and size parameters.
- Avoid loading all records into application memory.
- Use database indexes for pagination and sorting columns.
- Prefer cursor pagination for large, continuously changing datasets.
- Avoid exposing unnecessary total counts for very large datasets if counting is expensive.
- Use DTO projections to reduce unnecessary database data retrieval.

## 5. Filtering

Filtering allows clients to retrieve records matching specific conditions.

Example:

```http
GET /api/v1/controls?status=ACTIVE
GET /api/v1/controls?department=FINANCE
GET /api/v1/controls?status=ACTIVE&department=FINANCE
```

The API should return only the matching records.

### 5.1 Common filtering approaches

**Exact match**

```http
GET /api/v1/users?status=ACTIVE
```

**Multiple filters**

```http
GET /api/v1/controls?status=ACTIVE&department=FINANCE
```

**Date range**

```http
GET /api/v1/audits?startDate=2026-01-01&endDate=2026-12-31
```

**Search**

```http
GET /api/v1/users?search=john
```

**Range filtering**

```http
GET /api/v1/transactions?minAmount=1000&maxAmount=5000
```

For more advanced filters, a consistent query language can be introduced:

```http
GET /api/v1/controls?status=in=(ACTIVE,PENDING)
GET /api/v1/controls?createdAt=ge=2026-01-01
```

The syntax must be documented and validated.

### 5.2 Spring Data JPA filtering

For simple filters, use repository query methods.

```java
List<Control> findByStatusAndDepartment(
    String status,
    String department
);
```

For dynamic filtering, use JPA Specifications.

```java
public class ControlSpecification {

    public static Specification<Control> hasStatus(
            String status) {

        return (root, query, builder) ->
            status == null
                ? builder.conjunction()
                : builder.equal(root.get("status"), status);
    }

    public static Specification<Control> hasDepartment(
            String department) {

        return (root, query, builder) ->
            department == null
                ? builder.conjunction()
                : builder.equal(
                    root.get("department"),
                    department
                );
    }
}
```

Combining specifications:

```java
Specification<Control> specification =
    Specification.where(
        ControlSpecification.hasStatus(status)
    ).and(
        ControlSpecification.hasDepartment(department)
    );

Page<Control> result = repository.findAll(
    specification,
    pageable
);
```

This supports dynamic filters without creating a separate repository method for every combination.

### 5.3 Filtering best practices

- Validate filter values.
- Whitelist filterable fields.
- Avoid exposing arbitrary database column names.
- Use parameterized queries to prevent SQL injection.
- Add indexes for frequently filtered columns where justified.
- Define how multiple filters combine, usually with AND semantics.
- Document date formats, time zones, operators, and case sensitivity.

## 6. Sorting

Sorting allows clients to control the order of API results.

Example:

```http
GET /api/v1/users?sort=name,asc
GET /api/v1/users?sort=createdAt,desc
GET /api/v1/controls?sort=status,asc&sort=createdAt,desc
```

### 6.1 Sorting types

**Ascending order**

```sql
SELECT *
FROM controls
ORDER BY created_at ASC;
```

**Descending order**

```sql
SELECT *
FROM controls
ORDER BY created_at DESC;
```

**Multiple-column sorting**

```sql
SELECT *
FROM controls
ORDER BY status ASC, created_at DESC;
```

The database sorts by status first and then uses creation time to order records with the same status.

### 6.2 Spring Boot sorting

```java
@GetMapping
public Page<Control> getControls(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size,
        @RequestParam(defaultValue = "createdAt,desc") String sort) {

    String[] parts = sort.split(",");

    String field = parts[0];

    Sort.Direction direction =
        parts.length > 1 && parts[1].equalsIgnoreCase("asc")
            ? Sort.Direction.ASC
            : Sort.Direction.DESC;

    Set<String> allowedFields = Set.of(
        "id",
        "name",
        "status",
        "createdAt"
    );

    if (!allowedFields.contains(field)) {
        throw new IllegalArgumentException(
            "Unsupported sort field"
        );
    }

    Pageable pageable = PageRequest.of(
        page,
        size,
        Sort.by(direction, field)
    );

    return service.getControls(pageable);
}
```

In a production application, centralize parameter validation and return a consistent `400 Bad Request` response for unsupported sorting fields.

### 6.3 Sorting best practices

- Use a whitelist of sortable fields.
- Validate ascending and descending directions.
- Define a default sort order.
- Use stable sorting by adding a unique tie-breaker such as `id`.
- Add indexes when frequent sorting justifies them.
- Avoid sorting huge datasets in application memory.

## 7. Rate Limiting

Rate limiting controls how many requests a client can make within a defined period.

It protects APIs from excessive traffic, accidental request loops, abuse, and resource exhaustion.

Example policy:

```text
Maximum 100 requests per minute per API client.
```

If the client exceeds the limit, the API may return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

### 7.1 Why rate limiting is needed

- Protect backend services from overload.
- Prevent abusive clients from consuming resources.
- Protect databases and downstream services.
- Enforce API subscription plans.
- Provide fair usage across clients.
- Reduce the impact of automated attacks.

### 7.2 Rate-limiting strategies

**Fixed window**

Counts requests within fixed time intervals.

Example:

```text
10:00:00 - 10:00:59 -> Maximum 100 requests
10:01:00 - 10:01:59 -> Maximum 100 requests
```

Disadvantage: A client may send many requests immediately before and after a window boundary.

**Sliding window**

Tracks requests over a moving time period.

Example:

```text
At 10:00:30, evaluate requests from 09:59:30 to 10:00:30.
```

It provides smoother enforcement than a fixed window, but may require more state or computation.

**Token bucket**

- A bucket holds a limited number of tokens.
- Each request consumes one token.
- Tokens are replenished at a configured rate.
- Requests are rejected or delayed when no token is available.
- A bucket capacity allows controlled bursts.

Example:

```text
Bucket capacity: 100 tokens
Refill rate: 10 tokens/second
Request cost: 1 token
```

**Leaky bucket**

Requests enter a queue and are processed at a controlled rate.

It smooths incoming traffic, although queue limits and overload behavior must be defined.

### 7.3 Rate-limiting comparison

| Algorithm | Behavior | Main characteristic |
|---|---|---|
| Fixed window | Counts requests in fixed intervals | Simple |
| Sliding window | Evaluates a moving interval | Smoother enforcement |
| Token bucket | Uses replenished tokens | Allows controlled bursts |
| Leaky bucket | Processes queued requests at a fixed rate | Smooths traffic |

### 7.4 Distributed rate limiting

In a microservices environment, an API may run on multiple instances behind a load balancer.

A local in-memory counter is not sufficient because each instance maintains a different count.

Example:

```text
Client sends 100 requests.

API Instance 1 -> 50 requests
API Instance 2 -> 50 requests
```

If each instance independently permits 100 requests, the client may effectively make 200 requests.

A distributed rate limiter uses shared state, commonly Redis, to coordinate request counts.

Typical architecture:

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
  v
Backend Services
```

Redis scripts or atomic operations can enforce limits consistently across instances.

### 7.5 Rate-limiting best practices

- Define limits per client, user, tenant, or API key.
- Consider different limits for different endpoints.
- Use shared state in distributed deployments.
- Return `429 Too Many Requests` when limits are exceeded.
- Provide useful retry information.
- Monitor rejected requests.
- Apply stricter limits to expensive operations.
- Consider trusted internal service traffic separately.

## 8. Throttling

Throttling controls or reduces the request-processing rate when a service approaches capacity or exceeds a configured threshold.

Rate limiting is commonly used to enforce a maximum request allowance. Throttling can additionally control traffic flow by delaying, queuing, or temporarily restricting requests.

Example:

```text
Normal traffic:
100 requests/second

Service capacity:
80 requests/second

Traffic control:
Queue or delay excess requests, reject requests when limits are reached.
```

### 8.1 Rate limiting vs throttling

| Feature | Rate limiting | Throttling |
|---|---|---|
| Main purpose | Enforce request quotas | Control request-processing speed |
| Typical behavior | Allow or reject requests | Delay, queue, or reject requests |
| Example | 100 requests per minute | Process at 50 requests per second |
| Common use | API usage policies | Traffic and capacity management |

The terms are sometimes used interchangeably by API gateways and cloud providers. Always check the specific platform's definition.

### 8.2 Throttling approaches

- Request queuing.
- Concurrency limits.
- Controlled processing rates.
- Backpressure.
- Adaptive load shedding.
- Per-client traffic controls.

### 8.3 Backpressure

Backpressure prevents an overloaded downstream component from receiving more work than it can process.

Example:

```text
API Gateway
     |
     v
Service A
     |
     v
Message Queue
     |
     v
Service B
```

If Service B becomes overloaded, the system can limit how quickly messages are delivered or accepted.

In reactive systems, backpressure allows consumers to signal how much data they can process.

### 8.4 Production example

Suppose an enterprise dashboard sends 500 requests per second, but the reporting service can safely process only 200 requests per second.

Possible controls:

1. Limit concurrent requests.
2. Queue asynchronous reporting jobs.
3. Reject excess requests with a retryable response.
4. Apply per-tenant limits.
5. Scale the service if the increased demand is sustained.

## 9. Idempotency Keys

Idempotency means that executing the same operation multiple times produces the same intended result as executing it once.

This is especially important for operations such as:

- Payment processing.
- Order creation.
- Booking reservations.
- Account transfers.
- Creating audit records.
- Submitting expensive background jobs.

### 9.1 Why idempotency is important

Consider a payment request:

```http
POST /api/v1/payments
```

The client sends a request, but the server processes the payment and the response is lost due to a network timeout.

The client cannot determine whether the payment succeeded.

If the client retries the request, the server may process the payment again.

This can cause duplicate transactions.

An idempotency key prevents duplicate processing of the same logical operation.

### 9.2 Idempotency key example

Client sends:

```http
POST /api/v1/payments
Idempotency-Key: payment-request-abc123
Content-Type: application/json
```

Request:

```json
{
  "accountId": 101,
  "amount": 5000,
  "currency": "INR"
}
```

The server stores the key and the result of the first successful operation.

If the same request is submitted again with the same key, the server returns the previously stored result instead of creating another payment.

### 9.3 Idempotency processing flow

```text
Client
  |
  | POST /payments
  | Idempotency-Key: abc123
  v
API Service
  |
  v
Check Idempotency Store
  |
  +---- Key exists and request matches
  |         |
  |         v
  |    Return stored result
  |
  +---- Key does not exist
            |
            v
       Process payment
            |
            v
       Store result
            |
            v
       Return response
```

### 9.4 Database design

A possible idempotency table:

```sql
CREATE TABLE idempotency_records (
    id BIGINT PRIMARY KEY,
    idempotency_key VARCHAR(255) NOT NULL,
    request_hash VARCHAR(128) NOT NULL,
    status VARCHAR(30) NOT NULL,
    response_body TEXT,
    created_at TIMESTAMP NOT NULL,
    expires_at TIMESTAMP,
    UNIQUE (idempotency_key)
);
```

In a multi-tenant system, uniqueness may need to be scoped by tenant and operation:

```sql
UNIQUE (tenant_id, operation_type, idempotency_key)
```

The request hash helps ensure that a key is not reused for a different payload.

### 9.5 Java implementation concept

```java
@Service
public class PaymentService {

    private final IdempotencyRepository repository;

    public PaymentService(IdempotencyRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public PaymentResponse createPayment(
            String idempotencyKey,
            PaymentRequest request) {

        Optional<IdempotencyRecord> existing =
            repository.findByIdempotencyKey(idempotencyKey);

        if (existing.isPresent()) {
            IdempotencyRecord record = existing.get();

            validateSameRequest(record, request);

            if ("COMPLETED".equals(record.getStatus())) {
                return deserialize(record.getResponseBody());
            }

            throw new IllegalStateException(
                "Request is already being processed"
            );
        }

        // Conceptual flow:
        // 1. Reserve the idempotency key.
        // 2. Execute the payment operation.
        // 3. Persist the result.
        // 4. Mark the key as completed.
        // 5. Return the response.

        return processPayment(request);
    }

    private void validateSameRequest(
            IdempotencyRecord record,
            PaymentRequest request) {
        // Compare the stored request hash with
        // the hash of the incoming request.
    }

    private PaymentResponse deserialize(String body) {
        // Deserialize the previously stored response.
        throw new UnsupportedOperationException();
    }

    private PaymentResponse processPayment(
            PaymentRequest request) {
        // Business processing.
        throw new UnsupportedOperationException();
    }
}
```

This is an illustrative flow, not a complete production implementation. A production implementation must handle concurrent requests atomically.

### 9.6 Important implementation considerations

**Concurrency**

Two requests with the same key may arrive simultaneously.

Use a unique database constraint, atomic reservation, or equivalent coordination mechanism to ensure only one request performs the operation.

**Request fingerprint**

Store a hash of the request payload or relevant business fields. Reject reuse of the same key with a different request.

**In-progress requests**

Represent states such as:

```text
IN_PROGRESS
COMPLETED
FAILED
```

Define how retries behave when the original request is still processing.

**Retention**

Keep idempotency records for a documented period. The retention duration should match the business retry window.

**External services**

If payment processing or another external side effect is involved, coordinate the idempotency mechanism with the downstream provider's idempotency support. A database transaction alone cannot make an external network call atomic.

### 9.7 HTTP method idempotency

HTTP methods have different idempotency semantics.

| HTTP method | Idempotent? | Explanation |
|---|---|---|
| GET | Yes | Repeating retrieval does not change server state |
| HEAD | Yes | Same intended effect as GET without response body |
| PUT | Yes | Replacing a resource with the same representation produces the same intended state |
| DELETE | Yes | Repeating deletion leaves the resource deleted |
| POST | Not necessarily | Repeated requests may create multiple resources or operations |
| PATCH | Not necessarily | Depends on the patch operation |

An important distinction: idempotency does not mean every repeated request must return exactly the same HTTP status code. For example, the first DELETE may return `204`, while a later DELETE may return `404`. The intended resource state remains unchanged.

## 10. Backward Compatibility

Backward compatibility means that changes to an API do not break existing consumers.

In enterprise microservices, APIs may be consumed by:

- Web applications.
- Mobile applications.
- External integrations.
- Partner systems.
- Other backend services.
- Batch jobs and scheduled processes.

A breaking change can affect multiple independent teams.

### 10.1 Backward-compatible changes

Generally safe changes include:

- Adding an optional response field.
- Adding a new API endpoint.
- Adding an optional request parameter.
- Adding a new optional capability.
- Introducing a new enum value, provided consumers tolerate unknown values.

Example:

Old response:

```json
{
  "id": 101,
  "name": "John"
}
```

New response:

```json
{
  "id": 101,
  "name": "John",
  "department": "Engineering"
}
```

Existing clients that ignore unknown fields can continue working.

### 10.2 Breaking changes

Examples include:

- Removing a response field.
- Renaming a field.
- Changing a field type.
- Making an optional field mandatory.
- Changing the meaning of an existing field.
- Removing an endpoint.
- Changing an existing status code or error contract unexpectedly.
- Introducing incompatible authentication requirements.

Example:

Old:

```json
{
  "id": 101,
  "name": "John"
}
```

Breaking change:

```json
{
  "userId": "101",
  "fullName": "John"
}
```

Existing clients may fail because both the field names and data types changed.

### 10.3 Expand-and-contract migration

This technique allows APIs and databases to evolve gradually.

Suppose the old field is `name`, and the new field is `fullName`.

**Step 1: Expand**

Introduce the new field while keeping the old field.

```json
{
  "name": "John",
  "fullName": "John"
}
```

**Step 2: Migrate consumers**

Update frontend and backend consumers to use `fullName`.

**Step 3: Monitor**

Verify that old consumers no longer depend on `name`.

**Step 4: Contract**

Remove the old field in a new API version or after the agreed deprecation period.

This approach is particularly useful for microservices where deployments are independent.

### 10.4 Compatibility best practices

- Treat published API contracts as stable.
- Prefer additive changes.
- Avoid changing existing field meanings.
- Use explicit versioning for breaking changes.
- Communicate deprecations.
- Maintain contract tests.
- Test older clients against new API versions.
- Avoid exposing internal database entities directly.
- Monitor API usage to identify outdated consumers.

## 11. API Documentation

API documentation explains how consumers interact with an API.

It should provide enough information for developers to integrate without needing to inspect backend source code.

### 11.1 What API documentation should include

1. API overview and purpose.
2. Base URL.
3. Authentication requirements.
4. Available endpoints.
5. HTTP methods.
6. Path and query parameters.
7. Request headers.
8. Request body schemas.
9. Response schemas.
10. HTTP status codes.
11. Error response structure.
12. Pagination and sorting rules.
13. Rate limits.
14. Idempotency behavior.
15. Versioning and deprecation policy.
16. Example requests and responses.

### 11.2 Example API documentation

Endpoint:

```http
POST /api/v1/users
```

Purpose:

Creates a new user.

Headers:

```http
Authorization: Bearer <access-token>
Content-Type: application/json
```

Request:

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "department": "ENGINEERING"
}
```

Successful response:

```http
HTTP/1.1 201 Created
```

```json
{
  "id": 101,
  "name": "John Smith",
  "email": "john@example.com",
  "department": "ENGINEERING"
}
```

Possible error responses:

| Status | Meaning |
|---|---|
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Insufficient permission |
| 409 | Resource conflict |
| 422 | Semantically invalid request, when used by the API contract |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

### 11.3 API documentation tools

Common tools include:

- Swagger UI.
- OpenAPI Specification.
- Springdoc OpenAPI.
- Postman.
- Redoc.

Documentation should be version-controlled and updated whenever the API contract changes.

## 12. OpenAPI Specification

OpenAPI is a language-independent specification for describing HTTP APIs.

It defines API structure in a machine-readable format, usually YAML or JSON.

It allows developers and tools to understand:

- Available endpoints.
- HTTP methods.
- Request parameters.
- Request and response schemas.
- Authentication mechanisms.
- Status codes.
- Reusable components.

OpenAPI is a specification, not a runtime API framework.

### 12.1 Why OpenAPI is important

- Generates interactive API documentation.
- Supports client SDK generation.
- Helps frontend and backend teams agree on contracts.
- Supports automated API testing.
- Enables contract validation.
- Improves API consistency.
- Makes integration easier for external consumers.

### 12.2 OpenAPI YAML example

```yaml
openapi: 3.0.3

info:
  title: User Management API
  description: API for managing enterprise users
  version: 1.0.0

servers:
  - url: https://api.example.com/api/v1

paths:
  /users:
    get:
      summary: Get all users
      operationId: getUsers

      parameters:
        - name: page
          in: query
          required: false
          schema:
            type: integer
            default: 0

        - name: size
          in: query
          required: false
          schema:
            type: integer
            default: 20
            maximum: 100

      responses:
        "200":
          description: Users retrieved successfully
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/User"

    post:
      summary: Create a user
      operationId: createUser

      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateUserRequest"

      responses:
        "201":
          description: User created successfully
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"

        "400":
          description: Invalid request

  /users/{userId}:
    get:
      summary: Get user by ID
      operationId: getUserById

      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: integer
            format: int64

      responses:
        "200":
          description: User found
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"

        "404":
          description: User not found

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
          format: int64
        name:
          type: string
        email:
          type: string
          format: email

    CreateUserRequest:
      type: object
      required:
        - name
        - email
      properties:
        name:
          type: string
        email:
          type: string
          format: email
```

### 12.3 OpenAPI structure

| Section | Purpose |
|---|---|
| `openapi` | OpenAPI specification version |
| `info` | API title, description, and version |
| `servers` | Base URLs |
| `paths` | API endpoints and operations |
| `parameters` | Path, query, header, or cookie parameters |
| `requestBody` | Request payload definition |
| `responses` | Possible API responses |
| `components` | Reusable schemas, parameters, and security definitions |
| `security` | Authentication and authorization requirements |
| `tags` | Groups related operations |

### 12.4 OpenAPI and Swagger

These terms are related but different.

| Term | Meaning |
|---|---|
| OpenAPI | Specification for describing HTTP APIs |
| Swagger | Tooling ecosystem associated with OpenAPI |
| Swagger UI | Interactive API documentation interface |
| Swagger Editor | Tool for editing and validating API definitions |
| OpenAPI Generator | Generates client SDKs and server stubs |

### 12.5 Spring Boot integration using Springdoc

Add the dependency:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.8.15</version>
</dependency>
```

Use a version compatible with the project's Spring Boot version.

Example controller:

```java
@RestController
@RequestMapping("/api/v1/users")
@Tag(name = "User Management", description = "User APIs")
public class UserController {

    @Operation(
        summary = "Get user by ID",
        description = "Retrieves an enterprise user"
    )
    @ApiResponses({
        @ApiResponse(
            responseCode = "200",
            description = "User retrieved successfully"
        ),
        @ApiResponse(
            responseCode = "404",
            description = "User not found"
        )
    })
    @GetMapping("/{id}")
    public UserResponse getUser(
            @Parameter(description = "User ID")
            @PathVariable Long id) {

        return userService.getUser(id);
    }
}
```

Typical endpoints:

```http
GET /v3/api-docs
GET /swagger-ui/index.html
```

The OpenAPI document is generated from application metadata and annotations. Exact paths can be customized.

### 12.6 OpenAPI security definition example

For JWT bearer authentication:

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []
```

This documents the authentication requirement. Actual JWT validation and authorization must still be implemented in the backend.

### 12.7 Contract-first vs code-first API development

**Code-first approach**

Developers implement controllers and DTOs first, then generate the OpenAPI specification.

```text
Controller + DTO
       |
       v
Springdoc
       |
       v
OpenAPI Document
       |
       v
Swagger UI
```

Advantages:
- Easy to introduce into existing Spring Boot applications.
- Documentation can be generated from code.
- Less initial specification work.

Disadvantages:
- API contract may be considered only after implementation.
- Frontend teams may need to wait for backend development.

**Contract-first approach**

Developers define the OpenAPI specification first, then implement the API based on the agreed contract.

```text
OpenAPI Specification
       |
       +------> Frontend development
       |
       +------> Backend implementation
       |
       +------> Mock server / SDK generation
```

Advantages:
- Frontend and backend can work in parallel.
- Contract is agreed upon before implementation.
- Easier to review and validate API changes.

Disadvantages:
- Requires discipline to keep implementation and specification synchronized.
- Additional contract design and validation effort.

For large enterprise systems, contract-first development is especially useful when multiple teams or external partners consume the same APIs.

## 13. API Design in a Spring Boot Microservices Architecture

Consider a compliance management platform with:

- React frontend.
- API Gateway.
- User Service.
- Control Service.
- Audit Service.
- Reporting Service.
- PostgreSQL database.
- Redis for caching and distributed rate limiting.

A possible API structure:

```text
                         React Application
                                |
                                v
                          API Gateway
                                |
                    Authentication / Rate Limit
                                |
             +------------------+------------------+
             |                  |                  |
             v                  v                  v
        User Service      Control Service     Audit Service
             |                  |                  |
             v                  v                  v
          Database           Database           Database
```

Example endpoints:

```http
GET    /api/v1/users
GET    /api/v1/users/101

GET    /api/v1/controls
GET    /api/v1/controls?status=ACTIVE
GET    /api/v1/controls?page=0&size=20&sort=createdAt,desc

POST   /api/v1/controls
GET    /api/v1/audits/200
POST   /api/v1/audits/200/approvals
```

Important design decisions:

| Requirement | Design |
|---|---|
| Resource identification | REST resource URIs |
| API evolution | URI versioning |
| Large datasets | Pagination |
| Dynamic queries | Filtering and sorting |
| Traffic protection | Gateway rate limiting |
| Overloaded services | Throttling and backpressure |
| Duplicate operations | Idempotency keys |
| Safe API evolution | Backward-compatible changes |
| API documentation | OpenAPI and Swagger UI |
| Multiple consumers | Contract testing |

### 13.1 Example production scenario

Suppose the Control Tower dashboard displays thousands of compliance controls.

A poorly designed API returns all controls in one request.

This creates:
- High database load.
- Large response payloads.
- Slow dashboard rendering.
- Increased memory consumption.

A better API:

```http
GET /api/v1/controls
    ?status=ACTIVE
    &department=FINANCE
    &page=0
    &size=20
    &sort=createdAt,desc
```

The backend:

1. Validates the access token and permissions.
2. Validates the query parameters.
3. Applies tenant and role-based data restrictions.
4. Builds dynamic database filters.
5. Applies sorting and pagination.
6. Retrieves only the required records.
7. Maps entities to response DTOs.
8. Returns pagination metadata.
9. Records metrics and traces for monitoring.

For an expensive report-generation endpoint, the API may also apply a rate limit and use an idempotency key to prevent duplicate report jobs.

This design improves scalability, security, usability, and reliability.

## 14. API Design Best Practices

1. Design APIs around business resources.
2. Follow consistent URI naming conventions.
3. Use HTTP methods according to their intended semantics.
4. Return appropriate HTTP status codes.
5. Use DTOs instead of exposing JPA entities.
6. Validate request payloads.
7. Use centralized exception handling.
8. Implement pagination for large collections.
9. Support filtering and sorting where required.
10. Apply rate limits to protect backend services.
11. Use throttling and backpressure for overloaded systems.
12. Use idempotency keys for operations vulnerable to duplicate execution.
13. Maintain backward compatibility.
14. Version APIs when introducing breaking changes.
15. Publish OpenAPI documentation.
16. Secure APIs using authentication and authorization.
17. Use contract tests to detect incompatible changes.
18. Monitor latency, throughput, error rates, and API usage.
19. Avoid leaking internal implementation details in error responses.
20. Define API deprecation and migration policies.

## 15. Common API Design Interview Questions

### Q1. What is resource modeling in REST?

Resource modeling identifies business entities and exposes them through resource-oriented URIs. For example, `/users/101` represents a particular user, and HTTP methods define operations on that resource.

### Q2. Why should REST APIs use nouns instead of verbs?

REST APIs represent resources rather than actions. HTTP methods already describe the operation.

For example:

```http
GET /users
POST /users
DELETE /users/101
```

This provides consistency and makes APIs easier to understand.

### Q3. What is the difference between path parameters and query parameters?

Path parameters identify a resource, whereas query parameters filter, sort, paginate, or otherwise modify collection retrieval.

```http
GET /users/101
GET /users?status=ACTIVE
```

### Q4. What are the different API versioning strategies?

Common approaches include URI versioning, query parameter versioning, header-based versioning, and media type versioning.

URI versioning is straightforward because the version is explicit in the endpoint.

### Q5. What is the difference between offset and cursor pagination?

Offset pagination uses page numbers or offsets to skip records. Cursor pagination uses a reference to the last retrieved record to retrieve the next set.

Cursor pagination is often more efficient for large, continuously changing datasets.

### Q6. Why is sorting important in pagination?

Without a deterministic ordering, records may appear on multiple pages or be skipped between requests, especially when data changes. A stable sort with a unique tie-breaker helps maintain predictable pagination.

### Q7. What is rate limiting?

Rate limiting restricts how many requests a client can make within a configured time period. It protects backend services from excessive traffic and abuse.

### Q8. What is the difference between rate limiting and throttling?

Rate limiting enforces request quotas. Throttling controls the rate at which requests are processed, potentially by delaying, queuing, or rejecting excess traffic.

The terms may overlap depending on the platform.

### Q9. What is the token bucket algorithm?

Token bucket is a rate-limiting algorithm in which tokens are replenished at a configured rate. Each request consumes a token. Requests can proceed while tokens are available, allowing controlled bursts.

### Q10. Why use Redis for distributed rate limiting?

Redis provides shared state across multiple API instances. Atomic operations or Lua scripts can coordinate request counters and token-bucket state so that instances enforce a common limit.

### Q11. What is an idempotency key?

An idempotency key uniquely identifies a logical request. If a client retries the same operation with the same key, the server can return the original result rather than executing the operation again.

It is particularly useful for payment and order creation APIs.

### Q12. Is POST idempotent?

POST is not inherently idempotent. Repeating a POST request may create multiple resources. An application can implement idempotency using an idempotency key.

### Q13. Is DELETE idempotent?

DELETE is defined as idempotent in HTTP semantics. Repeating the operation leaves the resource deleted, although the HTTP response may differ between attempts.

### Q14. What is backward compatibility in API design?

Backward compatibility means that existing API consumers continue to work after an API change. Additive changes are generally safer than removing or changing existing fields.

### Q15. What is the expand-and-contract pattern?

It is a migration approach where a new field or behavior is introduced alongside the old one, consumers migrate gradually, and the old contract is removed only after migration is complete.

### Q16. What is OpenAPI?

OpenAPI is a machine-readable specification for describing HTTP APIs, including endpoints, parameters, request bodies, responses, schemas, and security requirements.

### Q17. What is the difference between OpenAPI and Swagger?

OpenAPI is the specification. Swagger is a tooling ecosystem that includes tools such as Swagger UI and Swagger Editor.

### Q18. What is the difference between code-first and contract-first API development?

Code-first starts with implementation and generates API documentation from code. Contract-first defines the API specification before implementation, allowing frontend and backend teams to work against a shared contract.

### Q19. How do you prevent duplicate payment requests?

Use an idempotency key, persist its processing status and result, validate that repeated keys have the same request fingerprint, and use atomic coordination to prevent concurrent duplicate execution.

Also coordinate with downstream payment providers when they support their own idempotency mechanism.

### Q20. How would you design a scalable API for 10,000+ compliance controls?

I would use resource-oriented REST endpoints with pagination, filtering, and sorting. I would enforce tenant-level authorization, optimize database queries with appropriate indexes, use caching for frequently accessed reference data, apply rate limiting at the gateway, and document the contract through OpenAPI.

For large datasets, I would consider cursor pagination. I would also monitor API latency, throughput, and error rates to identify bottlenecks.

## 16. Quick Revision Cheat Sheet

| Topic | Key point |
|---|---|
| Resource modeling | Design APIs around business resources |
| URI convention | Use consistent, lowercase, noun-based paths |
| Path parameter | Identifies a resource |
| Query parameter | Filters, sorts, or paginates results |
| API versioning | Supports API evolution |
| URI versioning | `/api/v1/users` |
| Offset pagination | Uses page number or offset |
| Cursor pagination | Uses a continuation cursor |
| Filtering | Retrieves matching records |
| Sorting | Controls result order |
| Rate limiting | Enforces request quotas |
| Throttling | Controls processing rate |
| Token bucket | Allows controlled request bursts |
| Redis rate limiting | Shares rate-limit state across instances |
| Idempotency | Repeated execution has the same intended effect |
| Idempotency key | Identifies a logical request |
| Backward compatibility | Protects existing consumers |
| Expand-and-contract | Gradual contract migration |
| OpenAPI | Machine-readable API specification |
| Swagger UI | Interactive API documentation |
| Contract-first | Define the API contract before implementation |
| Code-first | Generate the API contract from implementation |

## 17. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] Design REST resource models for a business domain.
- [ ] Choose between path parameters and query parameters.
- [ ] Explain different API versioning approaches.
- [ ] Implement pagination using Spring Data JPA.
- [ ] Explain offset vs cursor pagination and their trade-offs.
- [ ] Implement dynamic filtering using JPA Specifications.
- [ ] Implement validated multi-column sorting.
- [ ] Explain fixed-window, sliding-window, token-bucket, and leaky-bucket algorithms.
- [ ] Design distributed rate limiting using Redis.
- [ ] Explain throttling, backpressure, and load shedding.
- [ ] Implement idempotency-key handling for POST requests.
- [ ] Handle concurrent requests using database constraints or atomic operations.
- [ ] Explain backward-compatible and breaking API changes.
- [ ] Describe expand-and-contract migration.
- [ ] Generate OpenAPI documentation using Springdoc.
- [ ] Explain contract-first vs code-first API development.
- [ ] Design scalable APIs for enterprise microservices.
- [ ] Explain API security, monitoring, and error-handling considerations.

# 9.3 API Gateway

An API Gateway is a centralized entry point through which clients access backend services in a distributed system or microservices architecture.

Instead of allowing clients to communicate directly with multiple backend services, an API Gateway receives client requests, applies common policies, and forwards requests to the appropriate services.

It can handle routing, authentication, authorization, rate limiting, request transformation, response transformation, load balancing, circuit breaking, and API aggregation.

## 1. API Gateway Architecture

In a microservices architecture, different business capabilities are implemented as independent services.

For example, an enterprise application may contain:

- User Service.
- Authentication Service.
- Control Service.
- Audit Service.
- Reporting Service.
- Notification Service.

Without an API Gateway, the frontend must know the address of every backend service and communicate with each one independently.

This creates several problems:

- Frontend applications become tightly coupled to backend infrastructure.
- Authentication logic may be duplicated.
- Each service may implement rate limiting independently.
- Backend service URLs become exposed to clients.
- Cross-cutting concerns become difficult to manage.
- Changing service locations can require frontend changes.

An API Gateway solves these problems by providing a unified entry point.

### 1.1 Architecture without API Gateway

```text
                  React Application
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      User Service  Control Service  Audit Service
          |              |              |
          v              v              v
       Database       Database       Database
```

Problems:

- Frontend manages multiple service endpoints.
- Authentication and error handling may be repeated.
- Service discovery and routing become frontend concerns.
- Backend topology is exposed to clients.

### 1.2 Architecture with API Gateway

```text
                    Web / Mobile Client
                            |
                            v
                       API Gateway
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
        User Service  Control Service  Audit Service
             |              |              |
             v              v              v
          Database       Database       Database
```

The client communicates with one gateway endpoint.

Example:

```http
GET https://api.example.com/api/v1/users
GET https://api.example.com/api/v1/controls
GET https://api.example.com/api/v1/audits
```

The gateway determines which backend service should receive each request.

### 1.3 Responsibilities of an API Gateway

| Responsibility | Description |
|---|---|
| Routing | Sends requests to the correct backend service |
| Authentication | Verifies the identity of the caller |
| Authorization | Enforces access policies when configured |
| Rate limiting | Restricts excessive requests |
| Request transformation | Modifies incoming requests |
| Response transformation | Modifies backend responses |
| Load balancing | Distributes traffic across service instances |
| Circuit breaking | Prevents repeated calls to failing services |
| API aggregation | Combines responses from multiple services |
| Logging | Records request and response metadata |
| Monitoring | Tracks latency, errors, and throughput |
| TLS termination | Handles HTTPS connections at the gateway |

Not every gateway supports every capability natively. Some features require plugins, extensions, external identity providers, or integration with service infrastructure.

## 2. Routing

Routing is the process of forwarding incoming requests to the appropriate backend service based on configured rules.

The gateway examines information such as:

- Request path.
- HTTP method.
- Hostname.
- Headers.
- Query parameters.
- Other configured predicates.

### 2.1 Path-based routing

Example:

```text
/api/v1/users/**      -> User Service
/api/v1/controls/**   -> Control Service
/api/v1/audits/**     -> Audit Service
/api/v1/reports/**    -> Reporting Service
```

Incoming request:

```http
GET /api/v1/controls/501
```

Gateway forwards it to:

```http
http://control-service:8080/api/v1/controls/501
```

### 2.2 Host-based routing

Different hostnames can route traffic to different services.

```text
users.example.com     -> User Service
reports.example.com   -> Reporting Service
admin.example.com     -> Admin Service
```

### 2.3 Header-based routing

The gateway can route requests based on headers.

Example:

```http
GET /api/v1/users
X-API-Version: v2
```

Possible routing:

```text
X-API-Version: v1 -> User Service V1
X-API-Version: v2 -> User Service V2
```

This can support gradual migrations and canary deployments.

### 2.4 Routing best practices

- Use explicit routing rules.
- Avoid ambiguous route definitions.
- Apply authentication and authorization before forwarding protected requests.
- Configure appropriate connection and response timeouts.
- Avoid exposing internal service hostnames.
- Monitor routing failures.
- Support service discovery in dynamic environments.

## 3. Authentication

Authentication verifies the identity of a user, application, or service making an API request.

An API Gateway can authenticate requests before forwarding them to backend services.

Common authentication approaches include:

- JWT bearer tokens.
- OAuth 2.0 access tokens.
- OpenID Connect (OIDC).
- API keys.
- Mutual TLS (mTLS).
- Integration with an identity provider.

### 3.1 JWT authentication at the gateway

Suppose a React application sends:

```http
GET /api/v1/controls
Authorization: Bearer eyJhbGciOi...
```

The gateway can:

1. Extract the bearer token.
2. Validate the token signature.
3. Validate its expiration.
4. Validate issuer and audience.
5. Check required claims.
6. Forward the request if authentication succeeds.
7. Return `401 Unauthorized` if authentication fails.

Architecture:

```text
             React Application
                     |
                     | JWT
                     v
                API Gateway
                     |
              Validate JWT
                     |
             +-------+-------+
             |               |
          Invalid          Valid
             |               |
             v               v
         HTTP 401       Backend Service
```

### 3.2 OAuth 2.0 and OpenID Connect

OAuth 2.0 is an authorization framework that allows clients to obtain access tokens for protected resources.

OpenID Connect builds on OAuth 2.0 and adds an identity layer.

In enterprise applications:

- An identity provider authenticates users.
- The client obtains an access token.
- The gateway validates the access token.
- The gateway forwards authenticated requests.
- Backend services enforce business-level authorization.

### 3.3 API key authentication

An API key identifies a client application or subscription.

Example:

```http
GET /api/v1/reports
X-API-Key: abc123
```

API keys are commonly used for identifying API consumers and applying subscription quotas.

An API key alone should not be treated as sufficient authentication for sensitive user operations.

### 3.4 Important JWT security considerations

- Validate signatures using trusted keys.
- Validate issuer and audience.
- Validate expiration and other relevant time claims.
- Support key rotation.
- Do not trust unsigned or improperly validated tokens.
- Avoid logging complete access tokens.
- Use HTTPS.
- Handle revocation or short token lifetimes according to the security design.

## 4. Authorization

Authorization determines whether an authenticated identity has permission to perform a particular operation or access a resource.

Authentication answers:

**Who are you?**

Authorization answers:

**What are you allowed to do?**

### 4.1 Role-Based Access Control (RBAC)

Example roles:

| Role | Permissions |
|---|---|
| ADMIN | Manage users and system configuration |
| AUDITOR | View controls and audit records |
| MANAGER | Review and approve assigned controls |
| USER | View permitted application data |

A JWT may contain:

```json
{
  "sub": "user101",
  "roles": [
    "AUDITOR"
  ],
  "permissions": [
    "CONTROL_READ",
    "AUDIT_READ"
  ]
}
```

The gateway can enforce coarse-grained permissions.

Example:

```text
GET /api/v1/controls/**  -> CONTROL_READ required
POST /api/v1/controls    -> CONTROL_CREATE required
DELETE /api/v1/users/**  -> USER_DELETE required
```

### 4.2 Gateway authorization vs service authorization

A gateway can enforce common access policies, but backend services should also protect business resources.

For example:

A user may have permission to read controls but should only access controls belonging to their assigned department.

The gateway might verify:

```text
Permission: CONTROL_READ
```

The Control Service must verify:

```text
Does this user have access to control 501?
Does the control belong to an authorized department?
Does the user satisfy the business access policy?
```

This is important because:

- Internal service calls may bypass the public gateway.
- Service-to-service communication has its own trust boundaries.
- Resource ownership and business rules belong close to the relevant service.

### 4.3 Authentication vs authorization

| Feature | Authentication | Authorization |
|---|---|---|
| Purpose | Verify identity | Verify permissions |
| Question | Who are you? | What can you access? |
| Example | Validate JWT | Check CONTROL_READ |
| Typical failure | 401 | 403 |
| Happens conceptually | Before access is granted | After identity is established |

## 5. Rate Limiting

Rate limiting restricts the number of requests a client can make within a configured period.

An API Gateway can apply centralized rate limits before requests reach backend services.

Example policy:

```text
Maximum 100 requests per minute per client.
```

When the client exceeds the limit:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

### 5.1 Why implement rate limiting at the gateway?

- Protect backend services from excessive traffic.
- Prevent individual clients from consuming all resources.
- Apply consistent limits across multiple services.
- Enforce subscription-based API quotas.
- Reduce the impact of abusive traffic.
- Protect expensive database and reporting operations.

### 5.2 Rate-limiting algorithms

**Fixed Window**

Counts requests within a fixed interval.

```text
10:00:00 - 10:00:59 -> 100 requests allowed
10:01:00 - 10:01:59 -> 100 requests allowed
```

Simple, but allows traffic bursts around window boundaries.

**Sliding Window**

Counts requests within a moving time interval.

Provides smoother enforcement but may require more tracking.

**Token Bucket**

- Tokens are added at a configured rate.
- Each request consumes a token.
- A request is accepted if a token is available.
- Bucket capacity controls the maximum burst size.

**Leaky Bucket**

Requests are queued and processed at a controlled rate.

### 5.3 Distributed rate limiting

In a distributed gateway deployment, multiple gateway instances may receive traffic.

A shared store such as Redis can coordinate rate-limit state.

```text
             Client Requests
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Gateway  Gateway   Gateway
          |         |         |
          +---------+---------+
                    |
                    v
                  Redis
              Shared Counters
```

Atomic Redis operations or Lua scripts help maintain consistent limits across gateway instances.

### 5.4 Rate-limiting dimensions

Limits can be applied based on:

- API key.
- User ID.
- Tenant ID.
- IP address.
- Subscription plan.
- Endpoint.
- HTTP method.

For enterprise systems, tenant-level and client-level limits are especially useful.

## 6. Request Transformation

Request transformation modifies an incoming request before forwarding it to a backend service.

An API Gateway can transform:

- Request headers.
- URL paths.
- Query parameters.
- Request body.
- Protocol details.
- Authentication metadata.

### 6.1 Header transformation

Client sends:

```http
GET /api/v1/controls
Authorization: Bearer <token>
```

The gateway validates the token and may forward trusted identity information:

```http
GET /api/v1/controls
X-Authenticated-User: user101
X-User-Roles: AUDITOR
```

Important: The gateway must remove or overwrite untrusted client-supplied identity headers before forwarding trusted values. Backend services should accept such headers only from authenticated gateway or trusted service connections.

### 6.2 Path transformation

External endpoint:

```http
GET /public/users/101
```

Internal endpoint:

```http
GET /internal/user-service/users/101
```

The gateway rewrites the path before forwarding the request.

### 6.3 Query parameter transformation

The gateway can add, remove, or rename query parameters.

Example:

```text
External:
GET /api/users?page=1

Internal:
GET /users?offset=20&limit=20
```

### 6.4 Request body transformation

A gateway may modify request payloads to support compatibility between different API contracts.

However, complex business transformations are generally better implemented in backend services or dedicated integration services.

### 6.5 Request transformation use cases

- Add correlation IDs.
- Propagate authenticated identity.
- Rewrite legacy URLs.
- Normalize headers.
- Remove sensitive headers.
- Adapt external and internal API formats.

## 7. Response Transformation

Response transformation modifies the response returned by a backend service before sending it to the client.

It may include:

- Renaming response headers.
- Removing internal headers.
- Rewriting response paths.
- Modifying response formats.
- Adding gateway-generated metadata.
- Combining backend responses.

### 7.1 Example

Backend response:

```json
{
  "userId": 101,
  "firstName": "John",
  "lastName": "Smith",
  "internalReference": "DB-123"
}
```

External response:

```json
{
  "id": 101,
  "name": "John Smith"
}
```

The gateway can perform this transformation if the gateway technology and configuration support it.

### 7.2 Why response transformation is useful

- Hide internal implementation details.
- Maintain compatibility with legacy clients.
- Normalize response headers.
- Remove unnecessary internal metadata.
- Support external API contracts.

### 7.3 Important consideration

Avoid placing complex business logic inside the gateway.

The gateway should primarily handle cross-cutting concerns. Business-specific response mapping should generally belong to backend services or a dedicated Backend-for-Frontend (BFF) layer.

## 8. Load Balancing

Load balancing distributes incoming requests across multiple instances of a backend service.

It improves:

- Availability.
- Scalability.
- Resource utilization.
- Fault tolerance.
- Request distribution.

### 8.1 Example architecture

Suppose Control Service has three instances:

```text
                   API Gateway
                        |
                  Load Balancer
                        |
            +-----------+-----------+
            |           |           |
            v           v           v
        Control-1   Control-2   Control-3
```

The gateway or its underlying load-balancing component distributes requests among available instances.

### 8.2 Load-balancing algorithms

**Round Robin**

Distributes requests sequentially.

```text
Request 1 -> Instance 1
Request 2 -> Instance 2
Request 3 -> Instance 3
Request 4 -> Instance 1
```

**Weighted Round Robin**

Distributes traffic according to configured instance weights.

```text
Instance 1 -> Weight 5
Instance 2 -> Weight 3
Instance 3 -> Weight 2
```

**Least Connections**

Routes requests to the instance with the fewest active connections.

**IP Hash**

Uses the client IP address to select an instance. This can provide affinity but may create uneven distribution and should not be confused with guaranteed session persistence.

**Random**

Selects an instance randomly.

### 8.3 Health checks

A load balancer should avoid routing requests to unhealthy instances.

Example:

```http
GET /actuator/health
```

Spring Boot Actuator can expose health information for monitoring and infrastructure integration.

Liveness and readiness checks serve different purposes:

- Liveness: determines whether an application should be restarted.
- Readiness: determines whether an instance should receive traffic.

### 8.4 Load balancing vs service discovery

Service discovery identifies available service instances and their network locations.

Load balancing selects an instance to handle a particular request.

Example:

```text
Service Discovery:
Control Service
  -> 10.0.0.10:8080
  -> 10.0.0.11:8080
  -> 10.0.0.12:8080

Load Balancer:
Selects one available instance.
```

Service discovery and load balancing are complementary concepts.

## 9. Circuit Breaking

Circuit breaking prevents an application from repeatedly calling a failing or unresponsive downstream service.

It protects systems from cascading failures.

Suppose Reporting Service depends on Audit Service.

If Audit Service becomes unavailable, repeated calls may cause:

- Increased request latency.
- Thread exhaustion.
- Connection pool exhaustion.
- Increased resource consumption.
- Failure propagation to other services.

A circuit breaker temporarily stops calls to the failing service.

### 9.1 Circuit breaker states

**Closed**

Requests are allowed.

The circuit breaker monitors failures.

**Open**

Requests are blocked or fail fast.

The downstream service is temporarily not called.

**Half-Open**

After a configured wait period, a limited number of test requests are allowed.

If they succeed, the circuit closes. If failures continue, it opens again.

### 9.2 Circuit breaker flow

```text
              Request
                 |
                 v
          Circuit Breaker
                 |
          +------+------+
          |             |
        Closed         Open
          |             |
          v             v
    Call Service    Fail Fast
          |
          v
       Monitor
       Results
          |
     +----+----+
     |         |
   Success   Failure
     |         |
     v         v
   Closed   Failure Count
               |
               v
         Threshold Reached
               |
               v
             Open
```

### 9.3 Circuit breaker vs retry

| Feature | Retry | Circuit breaker |
|---|---|---|
| Purpose | Recover from temporary failures | Stop repeated calls to failing services |
| Behavior | Attempts the operation again | Blocks calls when open |
| Best use | Transient failures | Persistent downstream failures |
| Risk | Can increase traffic during failure | Can temporarily reject otherwise recoverable requests |

Retries should use bounded attempts, timeouts, exponential backoff, and jitter.

Avoid retrying non-idempotent operations unless duplicate execution is prevented.

### 9.4 Circuit breaker using Resilience4j

Dependency:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

A simplified service-level example:

```java
@Service
public class AuditClientService {

    private final RestClient restClient;

    public AuditClientService(RestClient restClient) {
        this.restClient = restClient;
    }

    @CircuitBreaker(
        name = "auditService",
        fallbackMethod = "fallback"
    )
    public AuditResponse getAudit(Long id) {

        return restClient.get()
            .uri("http://audit-service/api/audits/{id}", id)
            .retrieve()
            .body(AuditResponse.class);
    }

    public AuditResponse fallback(
            Long id,
            Throwable exception) {

        return new AuditResponse(
            id,
            "TEMPORARILY_UNAVAILABLE"
        );
    }
}
```

The example applies the circuit breaker in the application service layer. It is not automatically configured at the API Gateway merely because Resilience4j is on the classpath.

### 9.5 Gateway-level circuit breaking

Some gateways and gateway plugins can apply circuit-breaking policies to routes.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
Circuit Breaker
  |
  +---- Closed ----> Backend Service
  |
  +---- Open ------> Fast failure / configured fallback
```

### 9.6 Important considerations

- Configure connection and response timeouts.
- Define failure-rate thresholds.
- Use minimum call counts.
- Configure open-state wait duration.
- Limit half-open test requests.
- Monitor circuit state transitions.
- Avoid returning misleading successful responses for failed operations.
- Use retries carefully with circuit breakers.

## 10. API Aggregation

API aggregation combines data from multiple backend services and returns a consolidated response to the client.

Without aggregation, the frontend may need to make multiple independent requests.

For example, a Control Tower dashboard requires:

- User information.
- Compliance control information.
- Audit information.
- Notification counts.

Without aggregation:

```text
                 React Application
                    |   |   |
          +---------+   |   +---------+
          |             |             |
          v             v             v
      User Service  Control Service  Audit Service
```

With aggregation:

```text
                 React Application
                        |
                        v
                   API Gateway
                        |
               Aggregation Layer
                  /    |    \
                 /     |     \
                v      v      v
             User   Control   Audit
            Service Service  Service
                 \     |     /
                  \    |    /
                     Result
                        |
                        v
                 React Application
```

### 10.1 Example aggregated response

Request:

```http
GET /api/v1/dashboard
```

Response:

```json
{
  "user": {
    "id": 101,
    "name": "John"
  },
  "controls": {
    "total": 5000,
    "active": 4200
  },
  "audits": {
    "pending": 35,
    "completed": 120
  },
  "notifications": {
    "unread": 5
  }
}
```

The aggregation layer obtains information from multiple services and combines it.

### 10.2 Benefits of API aggregation

- Reduces frontend network requests.
- Simplifies client-side integration.
- Reduces communication overhead between client and backend.
- Provides a unified response structure.
- Can improve dashboard loading performance.

### 10.3 Challenges

- Aggregation introduces dependencies on multiple services.
- One slow downstream service may delay the entire response.
- Partial failures need explicit handling.
- Large aggregated responses can increase memory consumption.
- Aggregation logic can become complex.
- It may create an additional bottleneck.

### 10.4 API Gateway aggregation vs BFF

A Backend-for-Frontend (BFF) is a backend layer designed around the needs of a particular frontend client.

For example:

```text
Web Client    -> Web BFF
Mobile Client -> Mobile BFF
                       |
              Multiple Microservices
```

A gateway can provide basic aggregation, but complex client-specific composition is often better implemented in a BFF or dedicated aggregation service.

## 11. Gateway vs Reverse Proxy

A reverse proxy receives client requests and forwards them to backend servers.

An API Gateway is a specialized gateway commonly used to manage APIs and apply policies such as authentication, rate limiting, API versioning, and transformations.

An API Gateway often uses reverse-proxy functionality internally.

### 11.1 Reverse proxy architecture

```text
             Client
                |
                v
           Reverse Proxy
                |
        +-------+-------+
        |               |
        v               v
    Server A         Server B
```

### 11.2 API Gateway architecture

```text
             Client
                |
                v
           API Gateway
                |
       +--------+--------+
       |        |        |
       v        v        v
     Auth    Rate      Routing
             Limit
                |
       +--------+--------+
       |        |        |
       v        v        v
    User     Control   Audit
   Service   Service   Service
```

### 11.3 Comparison

| Feature | Reverse Proxy | API Gateway |
|---|---|---|
| Request forwarding | Yes | Yes |
| Load balancing | Common | Common |
| TLS termination | Common | Common |
| API authentication | Possible | Common capability |
| API authorization | Possible | Common capability |
| Rate limiting | Possible | Common capability |
| Request transformation | Possible | Common capability |
| API aggregation | Not typically its primary purpose | Common capability or extension |
| API analytics | Limited or implementation-dependent | Often supported |
| API subscription management | Not typically built in | Often supported |

The distinction is architectural rather than absolute. Modern reverse proxies such as NGINX can perform many API Gateway functions through configuration and extensions.

### 11.4 When to use each?

Use a reverse proxy when the primary requirements are:

- Routing.
- TLS termination.
- Static content delivery.
- Load balancing.
- Basic traffic management.

Use an API Gateway when the requirements include:

- Centralized API authentication.
- API consumer management.
- Rate limiting and quotas.
- API versioning and policies.
- Request and response transformation.
- API analytics.
- Integration across multiple backend services.

## 12. AWS API Gateway

Amazon API Gateway is a managed AWS service used to create, publish, secure, monitor, and manage APIs.

It allows developers to expose backend services without building and managing the entire gateway infrastructure.

### 12.1 Architecture

```text
               Web / Mobile Client
                       |
                       v
                 AWS API Gateway
                       |
             +---------+---------+
             |         |         |
             v         v         v
          Lambda      ALB      HTTP API
             |         |         |
             v         v         v
          Lambda    ECS/EKS   Backend Service
          Function  Services
```

### 12.2 Main capabilities

- HTTP APIs and REST APIs.
- WebSocket APIs.
- Request routing.
- Authentication and authorization integration.
- Throttling and quotas.
- Request validation.
- API keys and usage plans, where supported by the API type.
- Request and response mapping.
- CloudWatch monitoring and logging.
- Integration with AWS Lambda and HTTP backends.

### 12.3 API types

**HTTP API**

A relatively lightweight option for HTTP-based API workloads.

Common use cases:
- Proxying requests to backend HTTP services.
- Integrating with Lambda.
- Building cost-conscious API endpoints.

**REST API**

Provides a broader set of API management features.

Common use cases:
- More advanced request and response transformations.
- Usage plans and API keys.
- Request validation.
- Features requiring the REST API product's broader configuration options.

**WebSocket API**

Supports persistent, bidirectional communication between clients and backend services.

Common use cases:
- Real-time dashboards.
- Notifications.
- Chat applications.
- Live status updates.

### 12.4 AWS API Gateway authentication options

Depending on API type and configuration, authentication can use:

- AWS IAM authorization.
- Lambda authorizers.
- Amazon Cognito integration.
- JWT authorizers for supported HTTP API configurations.
- Backend custom authorization.

### 12.5 AWS API Gateway with Lambda

Example request flow:

```text
Client
  |
  v
AWS API Gateway
  |
  v
Lambda Authorizer
  |
  v
Lambda Function
  |
  v
DynamoDB / RDS
```

When a request arrives:

1. API Gateway receives the request.
2. Authentication and authorization are evaluated.
3. The request is validated and transformed if configured.
4. API Gateway invokes the Lambda function.
5. Lambda processes the request.
6. The response is returned through API Gateway.

### 12.6 AWS API Gateway with Spring Boot

A Spring Boot microservice can run on ECS, EKS, EC2, or another supported backend environment.

Example:

```text
React Application
       |
       v
AWS API Gateway
       |
       v
Application Load Balancer
       |
       v
ECS / EKS
       |
       v
Spring Boot Microservices
```

This architecture provides managed API exposure while Spring Boot services handle business logic.

### 12.7 AWS API Gateway vs ALB

| Feature | AWS API Gateway | Application Load Balancer |
|---|---|---|
| Primary purpose | API management and exposure | Layer 7 traffic distribution |
| HTTP routing | Yes | Yes |
| Authentication integration | Rich API authorization options | Limited compared with API Gateway |
| API quotas and usage plans | Supported for relevant API types | Not a native API management feature |
| API keys | Supported for relevant API types | Not a native API key management feature |
| Lambda integration | Direct integration | Supports Lambda targets |
| WebSocket | WebSocket APIs | WebSocket connections can be handled through supported routing |
| API transformations | Supports API mapping and transformation features | More limited |
| Load balancing | Not a replacement for a dedicated backend load balancer in every architecture | Core capability |

Use API Gateway for API management. Use ALB for distributing traffic to application targets. They can be used together.

## 13. Kong API Gateway

Kong is an API Gateway and API connectivity platform built around NGINX-based proxying technology.

It is commonly deployed to manage APIs in microservices and cloud-native environments.

### 13.1 Kong architecture

```text
                API Consumers
                      |
                      v
                  Kong Gateway
                      |
             +--------+--------+
             |        |        |
             v        v        v
          Service A Service B Service C
```

Kong can manage routes, services, plugins, authentication, and traffic policies.

### 13.2 Important Kong concepts

**Service**

Represents an upstream backend service.

Example:

```text
Service: control-service
URL: http://control-service:8080
```

**Route**

Defines how incoming requests are matched and forwarded to a service.

Example:

```text
Route:
  /api/v1/controls/**
       |
       v
  control-service
```

**Consumer**

Represents an API client or identity that consumes the API.

**Plugin**

Adds functionality such as authentication, rate limiting, logging, and request transformation.

### 13.3 Kong plugins

Common plugin categories include:

| Plugin category | Purpose |
|---|---|
| Key Authentication | API key authentication |
| JWT | JWT-based authentication |
| OAuth 2.0-related integrations | Authentication and token-related workflows, depending on configuration |
| Rate Limiting | Restrict request frequency |
| ACL | Control access to routes |
| Request Transformer | Modify incoming requests |
| Response Transformer | Modify outgoing responses |
| Prometheus | Export metrics |
| OpenTelemetry | Support telemetry integration |

Plugin availability and exact capabilities depend on the Kong edition and deployment configuration.

### 13.4 Kong example

Conceptual declarative configuration:

```yaml
_format_version: "3.0"

services:
  - name: control-service
    url: http://control-service:8080

    routes:
      - name: control-route
        paths:
          - /api/v1/controls

plugins:
  - name: rate-limiting
    config:
      minute: 100
      policy: local
```

This example illustrates service, route, and plugin configuration. A local rate-limit policy is instance-local; a distributed deployment should use a suitable shared policy and storage configuration.

### 13.5 Why use Kong?

- Plugin-based extensibility.
- Microservices API management.
- Authentication and rate-limiting integrations.
- Kubernetes and cloud-native deployment options.
- Centralized API routing and policy management.
- Observability integrations.

## 14. NGINX

NGINX is a high-performance web server, reverse proxy, load balancer, and HTTP traffic management platform.

It can also perform many API Gateway functions through configuration and additional modules or products.

### 14.1 NGINX architecture

```text
               Client
                  |
                  v
                NGINX
                  |
          +-------+-------+
          |               |
          v               v
       Service A       Service B
```

### 14.2 NGINX routing example

```nginx
upstream control_service {
    server 10.0.0.10:8080;
    server 10.0.0.11:8080;
}

server {
    listen 80;

    location /api/v1/controls/ {
        proxy_pass http://control_service/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For
                         $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

This configuration:

1. Defines backend service instances.
2. Configures a reverse proxy route.
3. Forwards incoming requests.
4. Preserves useful client and protocol metadata.

The trailing slash in `proxy_pass` affects URI rewriting behavior, so it should be configured deliberately.

### 14.3 NGINX load balancing

```nginx
upstream user_service {
    least_conn;

    server 10.0.0.10:8080;
    server 10.0.0.11:8080;
    server 10.0.0.12:8080;
}

server {
    listen 80;

    location /api/v1/users/ {
        proxy_pass http://user_service;
    }
}
```

`least_conn` distributes requests based on active connections.

Other commonly used balancing methods include round robin, weighted distribution, and IP hash.

### 14.4 NGINX use cases

- Reverse proxy.
- Load balancing.
- TLS termination.
- HTTP routing.
- Caching.
- Request buffering.
- Traffic control.
- Web server hosting.

NGINX Open Source, NGINX Plus, and related commercial products have different feature sets. Verify the product and edition before assuming a particular API management capability is available.

## 15. Spring Cloud Gateway

Spring Cloud Gateway is a Spring-based API Gateway framework designed for routing and cross-cutting concerns in microservices architectures.

It is commonly used in Java and Spring Boot applications.

It provides:

- Dynamic routing.
- Route predicates.
- Filters.
- Request and response transformation.
- Load-balancing integration.
- Circuit-breaking integration.
- Rate-limiting integration.
- Security integration.
- Observability integration.

### 15.1 Spring Cloud Gateway architecture

```text
                 React Client
                      |
                      v
              Spring Cloud Gateway
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      User Route  Control Route  Audit Route
          |           |           |
          v           v           v
      User Service Control Service Audit Service
```

### 15.2 Important Spring Cloud Gateway components

**Route**

Defines where a request should be forwarded.

A route typically contains:

- Route ID.
- Destination URI.
- Predicates.
- Filters.

**Predicate**

Determines whether a request matches a route.

Examples:

- Path.
- Method.
- Header.
- Host.
- Query.
- Cookie.

**Filter**

Modifies or processes requests and responses before or after forwarding.

Examples:

- Adding headers.
- Removing headers.
- Rewriting paths.
- Applying rate limiting.
- Implementing circuit-breaking behavior.

### 15.3 Spring Cloud Gateway request lifecycle

```text
Incoming Request
       |
       v
Route Predicate Matching
       |
       v
Global / Route Filters
       |
       v
Load Balancer / Routing
       |
       v
Backend Service
       |
       v
Response Filters
       |
       v
Client Response
```

### 15.4 Dependencies

For a reactive Spring Cloud Gateway application, a typical Maven dependency is:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webflux</artifactId>
</dependency>
```

Use a Spring Cloud release train compatible with the project's Spring Boot version. For older Spring Cloud versions, the starter artifact name may differ.

Spring Cloud Gateway Server WebFlux uses the reactive WebFlux stack. It should not be treated as a traditional Spring MVC application with blocking request handling.

### 15.5 Basic route configuration

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: user-service
              uri: http://localhost:8081
              predicates:
                - Path=/api/v1/users/**

            - id: control-service
              uri: http://localhost:8082
              predicates:
                - Path=/api/v1/controls/**

            - id: audit-service
              uri: http://localhost:8083
              predicates:
                - Path=/api/v1/audits/**
```

This illustrates static route configuration for a current Gateway Server WebFlux configuration style. Check the documentation for the exact configuration structure of the Spring Cloud Gateway version used by the project.

### 15.6 Route configuration with service discovery

When using a compatible service discovery and load-balancing setup, routes can use the `lb://` scheme.

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: control-service
              uri: lb://CONTROL-SERVICE
              predicates:
                - Path=/api/v1/controls/**
```

Here:

- `lb://` indicates load-balanced service resolution.
- `CONTROL-SERVICE` is the service identifier registered with service discovery.
- The gateway resolves an available service instance before forwarding the request.

### 15.7 Route predicates

Path predicate:

```yaml
predicates:
  - Path=/api/v1/users/**
```

Method predicate:

```yaml
predicates:
  - Method=GET,POST
```

Header predicate:

```yaml
predicates:
  - Header=X-API-Version,v2
```

Query predicate:

```yaml
predicates:
  - Query,version,v2
```

Predicates determine whether a route matches the incoming request.

### 15.8 Gateway filters

A filter processes the request or response as it passes through the gateway.

Add request header:

```yaml
filters:
  - AddRequestHeader=X-Gateway,SpringCloudGateway
```

Remove request header:

```yaml
filters:
  - RemoveRequestHeader=Cookie
```

Rewrite path:

```yaml
filters:
  - RewritePath=/api/v1/(?<segment>.*), /${segment}
```

The exact effect of a filter depends on its configuration and filter order.

### 15.9 Custom Global Filter

A global filter can apply logic across multiple routes.

Example:

```java
@Component
public class CorrelationIdFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(
            ServerWebExchange exchange,
            GatewayFilterChain chain) {

        String correlationId =
            UUID.randomUUID().toString();

        ServerHttpRequest request = exchange
            .getRequest()
            .mutate()
            .header("X-Correlation-ID", correlationId)
            .build();

        ServerWebExchange updatedExchange = exchange
            .mutate()
            .request(request)
            .build();

        updatedExchange.getResponse()
            .getHeaders()
            .add("X-Correlation-ID", correlationId);

        return chain.filter(updatedExchange);
    }

    @Override
    public int getOrder() {
        return -1;
    }
}
```

This filter generates a correlation ID and propagates it to the downstream service.

In production, consider preserving and validating an incoming correlation ID rather than always generating a new one. Also ensure response headers are set before the response is committed.

### 15.10 Rate limiting with Redis

Spring Cloud Gateway supports a Redis-backed request-rate-limiting filter.

A conceptual route configuration:

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: control-service
              uri: http://localhost:8082
              predicates:
                - Path=/api/v1/controls/**
              filters:
                - name: RequestRateLimiter
                  args:
                    key-resolver: "#{@userKeyResolver}"
                    redis-rate-limiter.replenishRate: 10
                    redis-rate-limiter.burstCapacity: 20
```

A key resolver can identify the user or client:

```java
@Bean
public KeyResolver userKeyResolver() {

    return exchange -> Mono.justOrEmpty(
        exchange.getRequest()
            .getHeaders()
            .getFirst("X-Authenticated-User")
    );
}
```

This is an illustrative configuration. The identity header must be injected by a trusted authentication layer, not accepted blindly from public clients. Configure Redis connectivity and a compatible Spring Cloud Gateway Redis rate-limiter dependency.

The token-bucket configuration represents a refill rate and burst capacity.

### 15.11 Circuit breaker integration

Spring Cloud Gateway can integrate with Spring Cloud CircuitBreaker and a supported implementation such as Resilience4j.

Conceptual route configuration:

```yaml
filters:
  - name: CircuitBreaker
    args:
      name: controlCircuitBreaker
      fallbackUri: forward:/fallback/controls
```

A fallback endpoint can return a controlled response:

```java
@RestController
public class FallbackController {

    @GetMapping("/fallback/controls")
    public ResponseEntity<Map<String, String>> fallback() {

        return ResponseEntity
            .status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(Map.of(
                "message",
                "Control service is temporarily unavailable"
            ));
    }
}
```

The required circuit-breaker integration dependency and configuration must also be present.

### 15.12 Spring Cloud Gateway vs Spring MVC

Spring Cloud Gateway Server WebFlux is built on the reactive WebFlux stack.

| Feature | Spring MVC | Gateway Server WebFlux |
|---|---|---|
| Programming model | Servlet-based | Reactive |
| Typical server | Tomcat | Reactor Netty |
| Request processing | Servlet request/response | Reactive streams |
| API style | Blocking or asynchronous MVC | Non-blocking reactive processing |
| Common use | Business REST APIs | Reactive API gateway |

Do not use blocking operations carelessly inside gateway filters. Blocking database calls or synchronous network calls can reduce the benefits of its reactive execution model.

## 16. API Gateway Technology Comparison

| Feature | AWS API Gateway | Kong | NGINX | Spring Cloud Gateway |
|---|---|---|---|---|
| Type | Managed cloud service | API Gateway platform | Web server/reverse proxy | Java gateway framework |
| Routing | Yes | Yes | Yes | Yes |
| Authentication | Built-in integrations | Plugins/integrations | Configuration/modules | Spring Security/integrations |
| Rate limiting | Yes | Plugins | Available through supported configurations/products | Redis integration |
| Request transformation | Yes | Plugins | Configuration/modules | Filters |
| Load balancing | Integration-based | Supported | Yes | Integration-based |
| Circuit breaking | Integration/design-dependent | Plugins or external components | External integration or product-specific capabilities | Circuit-breaker integration |
| API aggregation | Through integrations or backend design | Plugins/custom services | Not its primary role | Custom routes/filters or separate aggregation |
| Deployment | AWS-managed | Self-managed or supported managed options | Self-managed or commercial options | Self-managed |
| Best fit | AWS API management | Centralized API management | Reverse proxy and traffic management | Spring-based microservices |

There is no universal best choice. Selection depends on infrastructure, operational skills, API management requirements, cloud strategy, performance, and cost.

## 17. API Gateway Security Best Practices

An API Gateway is an important security boundary, but it should not be the only security layer.

Recommended practices:

1. Enforce HTTPS.
2. Validate authentication tokens.
3. Validate token issuer and audience.
4. Apply authorization policies.
5. Use rate limiting.
6. Validate incoming request sizes.
7. Apply request validation where supported.
8. Remove untrusted identity headers.
9. Avoid logging access tokens and sensitive payloads.
10. Restrict direct public access to internal services.
11. Use mTLS or workload identity for service-to-service communication where appropriate.
12. Keep gateway plugins and dependencies updated.
13. Apply network-level restrictions.
14. Monitor authentication failures and suspicious traffic.
15. Avoid exposing internal service details in error messages.

### 17.1 Defense in depth

A secure architecture may use:

```text
Internet
   |
   v
WAF
   |
   v
API Gateway
   |
   +---- Authentication
   |
   +---- Rate Limiting
   |
   +---- Request Validation
   |
   v
Internal Microservices
   |
   +---- Service Authentication
   |
   +---- Authorization
   |
   +---- Business Validation
   |
   v
Database
```

Security controls should exist at the appropriate layers.

## 18. API Gateway Observability

An API Gateway should expose useful operational information.

Important metrics include:

| Metric | Purpose |
|---|---|
| Request count | Measures incoming traffic |
| Request latency | Measures response time |
| Error rate | Identifies failed requests |
| 4xx count | Tracks client-side errors |
| 5xx count | Tracks gateway and upstream failures |
| Upstream latency | Measures backend response time |
| Rate-limit rejections | Measures rejected requests |
| Active connections | Tracks concurrent connections |
| Circuit breaker state | Identifies unhealthy downstream dependencies |

### 18.1 Correlation IDs and distributed tracing

A correlation ID helps associate logs across multiple services.

Example:

```http
X-Correlation-ID: 8e17a5c1-...
```

A distributed trace provides a more detailed view of the request across services.

```text
Client
  |
  v
API Gateway
  |
  v
Control Service
  |
  v
Audit Service
  |
  v
Database
```

Each component contributes spans to the trace.

For distributed tracing, prefer standard context propagation such as W3C Trace Context (`traceparent`) and OpenTelemetry instrumentation.

The gateway should propagate trace context rather than generating unrelated trace identifiers at every hop.

## 19. Common API Gateway Production Problems

### Problem 1: Gateway becomes a single point of failure

If all traffic passes through one gateway instance, its failure can affect the entire application.

Solution:

- Deploy multiple gateway instances.
- Use load balancing.
- Configure health checks.
- Use multiple availability zones where appropriate.
- Monitor gateway availability.

### Problem 2: Gateway becomes a performance bottleneck

All client requests pass through the gateway.

Solution:

- Keep filters lightweight.
- Avoid unnecessary synchronous calls.
- Use efficient connection management.
- Scale horizontally.
- Monitor gateway processing latency separately from upstream latency.

### Problem 3: Duplicate authentication logic

If authentication is implemented independently in multiple places, inconsistent behavior may occur.

Solution:

- Centralize common authentication at the gateway.
- Maintain service-level security for internal trust boundaries.
- Use a consistent identity and authorization model.

### Problem 4: Gateway becomes too complex

Putting business logic, data aggregation, and complex transformations into the gateway creates a difficult-to-maintain system.

Solution:

- Keep the gateway focused on cross-cutting concerns.
- Move business logic into microservices.
- Use a BFF or dedicated aggregation service when required.

### Problem 5: Gateway retries create duplicate operations

If the gateway retries a POST request after a timeout, the backend may execute the operation more than once.

Solution:

- Configure retries selectively.
- Use idempotency keys.
- Avoid retrying non-idempotent operations without duplicate protection.
- Apply bounded retry policies with backoff and jitter.

## 20. Common API Gateway Interview Questions

### Q1. What is an API Gateway?

An API Gateway is a centralized entry point for client requests in a microservices architecture. It handles routing and cross-cutting concerns such as authentication, authorization, rate limiting, logging, and request transformation.

### Q2. Why do we need an API Gateway in microservices?

Without a gateway, clients need to know multiple backend service addresses and may duplicate authentication, routing, and error-handling logic.

A gateway provides a unified entry point and centralizes common API policies.

### Q3. What is the difference between an API Gateway and a load balancer?

A load balancer distributes traffic across multiple instances.

An API Gateway provides broader API management functionality, including authentication, authorization, routing, rate limiting, transformation, and API policies.

An API Gateway may use a load balancer internally or integrate with one.

### Q4. What is the difference between an API Gateway and a reverse proxy?

A reverse proxy forwards client requests to backend servers.

An API Gateway builds on proxy functionality with API-specific capabilities such as consumer management, authentication policies, quotas, API versioning, and analytics.

The distinction is not absolute because modern reverse proxies can implement many gateway capabilities.

### Q5. Does an API Gateway replace service discovery?

No. Service discovery identifies available service instances and their addresses.

The gateway can integrate with service discovery to route requests to available instances.

### Q6. Where should JWT validation happen?

JWT validation can happen at the API Gateway to reject unauthenticated requests early.

Backend services should also enforce their own trust and authorization requirements, particularly for internal calls and resource-level access.

### Q7. What is the difference between authentication and authorization?

Authentication verifies identity. Authorization determines whether that identity has permission to perform an operation.

### Q8. What happens if the API Gateway goes down?

If the gateway is a single instance, client access may fail.

To prevent this, deploy multiple instances behind a load balancer, configure health checks, and use resilient infrastructure.

### Q9. What is API aggregation?

API aggregation combines responses from multiple backend services into one response.

It reduces the number of requests the frontend needs to make.

### Q10. What is a Backend-for-Frontend?

A BFF is a backend layer designed around the requirements of a particular frontend, such as a web or mobile application.

It can aggregate and transform backend data into a client-specific response.

### Q11. What is circuit breaking in an API Gateway?

Circuit breaking temporarily prevents requests from being forwarded to an unhealthy downstream service. It helps prevent cascading failures.

### Q12. What is the difference between retry and circuit breaker?

Retry attempts an operation again after a failure.

Circuit breaker stops repeated calls when failure thresholds are reached.

They can be combined carefully to improve resilience.

### Q13. What is request transformation?

Request transformation modifies incoming requests before forwarding them, such as adding headers, rewriting paths, or changing query parameters.

### Q14. What is response transformation?

Response transformation modifies backend responses before returning them to clients, such as removing internal headers or adapting response formats.

### Q15. What is Spring Cloud Gateway?

Spring Cloud Gateway is a Spring-based gateway framework used in microservices architectures. It provides route predicates, filters, routing, security integrations, rate limiting, and resilience integrations.

### Q16. What are routes, predicates, and filters in Spring Cloud Gateway?

- Route: Defines where a request should be forwarded.
- Predicate: Determines whether the request matches a route.
- Filter: Modifies or processes the request or response.

### Q17. What is the difference between NGINX and Spring Cloud Gateway?

NGINX is a high-performance web server and reverse proxy that also supports traffic management and API gateway use cases.

Spring Cloud Gateway is a Java/Spring-based gateway framework designed for microservices and Spring ecosystem integration.

### Q18. What is Kong?

Kong is an API Gateway platform that provides routing, plugins, authentication, rate limiting, traffic management, and observability integrations.

### Q19. What is AWS API Gateway?

AWS API Gateway is a managed AWS service for creating, securing, publishing, and monitoring HTTP, REST, and WebSocket APIs.

It integrates with services such as Lambda and HTTP-based backends.

### Q20. Should all business logic be implemented in the API Gateway?

No. The gateway should primarily handle cross-cutting concerns such as routing, authentication, rate limiting, and request processing.

Business logic should generally remain in the responsible microservice. Client-specific aggregation may belong in a BFF.

### Q21. How would you design an API Gateway for a large enterprise application?

I would deploy multiple gateway instances behind a load balancer, use centralized authentication, apply route-level authorization and tenant-aware rate limiting, integrate with service discovery, and use timeouts and circuit breakers for downstream resilience.

I would also propagate distributed tracing context, standardize error responses, monitor gateway and upstream latency, and keep business logic inside the microservices.

### Q22. How do you prevent the API Gateway from becoming a bottleneck?

- Scale gateway instances horizontally.
- Use efficient, non-blocking processing where appropriate.
- Keep filters lightweight.
- Avoid unnecessary backend calls.
- Configure connection pools and timeouts.
- Monitor CPU, memory, latency, and throughput.
- Cache suitable responses carefully.
- Use dedicated aggregation services for complex workflows.

## 21. Quick Revision Cheat Sheet

| Topic | Key point |
|---|---|
| API Gateway | Centralized entry point for API requests |
| Routing | Forwards requests to backend services |
| Authentication | Verifies caller identity |
| Authorization | Checks permissions |
| Rate limiting | Restricts request frequency |
| Request transformation | Modifies incoming requests |
| Response transformation | Modifies backend responses |
| Load balancing | Distributes traffic across instances |
| Service discovery | Finds available service instances |
| Circuit breaker | Stops repeated calls to failing services |
| Retry | Attempts an operation again |
| API aggregation | Combines multiple backend responses |
| BFF | Backend designed for a particular frontend |
| Reverse proxy | Forwards requests to backend servers |
| AWS API Gateway | Managed AWS API management service |
| Kong | Plugin-based API Gateway platform |
| NGINX | Web server and reverse proxy |
| Spring Cloud Gateway | Spring-based microservices gateway |
| Route | Defines destination and matching rules |
| Predicate | Determines whether a route matches |
| Filter | Processes requests and responses |
| Redis rate limiter | Coordinates distributed request limits |
| Correlation ID | Associates logs across services |
| Distributed tracing | Tracks requests across service boundaries |

## 22. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] Design an API Gateway architecture for multiple microservices.
- [ ] Explain the difference between an API Gateway, reverse proxy, and load balancer.
- [ ] Implement path-based and header-based routing.
- [ ] Explain JWT authentication at the gateway.
- [ ] Differentiate gateway-level and service-level authorization.
- [ ] Explain tenant-aware and user-aware rate limiting.
- [ ] Explain distributed rate limiting using Redis.
- [ ] Implement request and response transformations.
- [ ] Explain load-balancing algorithms and service discovery.
- [ ] Configure health checks and readiness.
- [ ] Explain circuit breaker states and failure thresholds.
- [ ] Differentiate retries, timeouts, and circuit breakers.
- [ ] Explain API aggregation and BFF architecture.
- [ ] Configure routes, predicates, and filters in Spring Cloud Gateway.
- [ ] Implement a custom GlobalFilter.
- [ ] Configure Redis-backed rate limiting.
- [ ] Integrate circuit breakers with Resilience4j.
- [ ] Explain AWS API Gateway, Kong, and NGINX.
- [ ] Explain reactive processing in Spring Cloud Gateway.
- [ ] Design a highly available and observable gateway deployment.
- [ ] Explain how to prevent the gateway from becoming a single point of failure or performance bottleneck.


# 9.4 Third-Party Integrations

Third-party integration is the process of connecting an application with external systems, services, platforms, or APIs to exchange data and execute business operations.

In enterprise applications, a Java Spring Boot application may integrate with:

- Payment gateways.
- Banking APIs.
- Authentication providers.
- Email and SMS providers.
- CRM platforms.
- ERP systems.
- Telecom network management systems.
- Cloud storage services.
- External reporting and analytics platforms.

For example, a compliance application may integrate with an external governance platform to retrieve compliance controls, send audit information, and synchronize data.

Third-party integrations introduce additional challenges because external systems have independent availability, performance, security policies, rate limits, and API contracts.

A reliable integration must handle failures, timeouts, duplicate requests, data transformation, security, and monitoring.

## 1. Synchronous Integration

Synchronous integration is a communication model in which the calling application sends a request to an external system and waits for its response before continuing.

The caller and external service participate in the same request-response interaction.

### 1.1 Architecture

```text
Spring Boot Application
          |
          | HTTP Request
          v
   External API
          |
          | HTTP Response
          v
Spring Boot Application
          |
          v
Continue Processing
```

Example:

A payment service calls an external payment provider to initiate a transaction and waits for the provider's response.

```http
POST /api/payments
Content-Type: application/json
```

Request:

```json
{
  "orderId": 101,
  "amount": 5000,
  "currency": "INR"
}
```

Response:

```json
{
  "transactionId": "TXN12345",
  "status": "SUCCESS"
}
```

### 1.2 Spring Boot implementation using RestClient

`RestClient` provides a synchronous HTTP client API in Spring Framework.

```java
@Service
public class PaymentIntegrationService {

    private final RestClient restClient;

    public PaymentIntegrationService(RestClient restClient) {
        this.restClient = restClient;
    }

    public PaymentResponse initiatePayment(
            PaymentRequest request) {

        return restClient.post()
            .uri("/payments")
            .body(request)
            .retrieve()
            .body(PaymentResponse.class);
    }
}
```

Configure the client:

```java
@Configuration
public class IntegrationConfig {

    @Bean
    public RestClient paymentRestClient(
            RestClient.Builder builder) {

        return builder
            .baseUrl("https://payment-provider.example.com")
            .build();
    }
}
```

Production configuration should also define appropriate connection and response timeouts, authentication, error handling, and connection management.

### 1.3 Advantages

- Simple request-response programming model.
- Immediate response is available.
- Easy to understand and debug.
- Suitable for operations requiring immediate results.
- Straightforward integration with REST APIs.

### 1.4 Disadvantages

- Caller depends on external service availability.
- Slow external APIs increase application latency.
- Network failures can interrupt processing.
- Long-running requests consume resources.
- Cascading failures can affect multiple services.

### 1.5 Common use cases

- Retrieving customer information.
- Validating account details.
- Fetching exchange rates.
- Checking payment status.
- Retrieving external reference data.

## 2. Asynchronous Integration

Asynchronous integration allows an application to send a message or event without waiting for the external system to finish processing it.

The sender and receiver operate independently.

A message broker or event platform commonly sits between the systems.

### 2.1 Architecture

```text
Spring Boot Application
          |
          | Publish Event
          v
     Message Broker
          |
          | Consume Event
          v
   Integration Service
          |
          v
    External System
```

Example:

An application generates a compliance report.

Instead of waiting for the report-generation process to finish, it publishes an event.

```json
{
  "eventId": "EVT1001",
  "eventType": "REPORT_GENERATION_REQUESTED",
  "reportId": 501,
  "requestedBy": "user101"
}
```

A background consumer processes the event and generates the report.

The application can return immediately:

```http
HTTP/1.1 202 Accepted
```

```json
{
  "requestId": "REQ1001",
  "status": "PROCESSING"
}
```

The client can later retrieve the processing status or receive a notification.

### 2.2 Technologies used

- Apache Kafka.
- RabbitMQ.
- AWS SQS.
- AWS SNS.
- Google Pub/Sub.
- Azure Service Bus.
- JMS.

### 2.3 Spring Boot asynchronous integration using Kafka

Producer:

```java
@Service
public class ReportEventProducer {

    private final KafkaTemplate<String, ReportEvent> kafkaTemplate;

    public ReportEventProducer(
            KafkaTemplate<String, ReportEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishReportEvent(ReportEvent event) {

        kafkaTemplate.send(
            "report-events",
            event.getReportId().toString(),
            event
        );
    }
}
```

Consumer:

```java
@Service
public class ReportEventConsumer {

    @KafkaListener(
        topics = "report-events",
        groupId = "report-service"
    )
    public void consume(ReportEvent event) {

        // Process the report-generation request.
        System.out.println(
            "Generating report: " + event.getReportId()
        );
    }
}
```

In production, configure serialization, error handling, retries, dead-letter topics, idempotent processing, and observability.

### 2.4 Advantages

- Caller does not wait for long-running processing.
- Reduces direct runtime dependency between systems.
- Supports high-throughput processing.
- Allows independent scaling.
- Helps absorb temporary traffic spikes.
- Supports event-driven architectures.

### 2.5 Disadvantages

- More complex architecture.
- Processing may be delayed.
- Requires message monitoring.
- Duplicate message delivery must be handled.
- Eventual consistency must be considered.
- Debugging distributed workflows can be more difficult.

### 2.6 Common use cases

- Sending email and SMS notifications.
- Generating large reports.
- Synchronizing external data.
- Processing payment events.
- Publishing audit events.
- Bulk data imports and exports.

## 3. Synchronous vs Asynchronous Integration

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Communication | Request-response | Message or event-based |
| Caller waits | Yes | Usually no |
| Coupling | Higher runtime coupling | Lower runtime coupling |
| Response | Immediate response | Often eventual result |
| Failure handling | Timeouts, retries, fallbacks | Retries, queues, DLQs |
| Scalability | Depends on request processing capacity | Supports independent consumer scaling |
| Complexity | Usually simpler | Usually more complex |
| Common technologies | REST, SOAP, gRPC | Kafka, RabbitMQ, SQS |
| Best use case | Immediate response required | Background or long-running processing |

### 3.1 When should you choose synchronous integration?

Choose synchronous communication when:

- The caller needs an immediate result.
- The operation is short-lived.
- The external service provides a request-response contract.
- The business process cannot continue without the result.

Example: Checking whether a customer account is valid before proceeding.

### 3.2 When should you choose asynchronous integration?

Choose asynchronous communication when:

- The operation takes significant time.
- The caller does not need an immediate result.
- High-throughput processing is required.
- Temporary downstream unavailability should not block the caller.
- Multiple systems need to consume the same event.

Example: Publishing a transaction event for audit, notification, and analytics processing.

## 4. Webhooks

A webhook is an HTTP callback mechanism in which an external system sends an HTTP request to a registered endpoint when a particular event occurs.

Instead of continuously polling an external system, the application receives notifications when relevant events happen.

### 4.1 Polling vs webhooks

**Polling**

The application periodically asks the external service whether something has changed.

```text
Application
    |
    | GET /payment-status
    v
Payment Provider

Application repeats the request every few seconds.
```

Problems:

- Unnecessary requests.
- Increased API consumption.
- Delayed event detection.
- Higher infrastructure cost.

**Webhooks**

The external provider sends an event directly to the application's endpoint.

```text
Payment Provider
       |
       | POST /webhooks/payment
       v
Spring Boot Application
       |
       v
Process Payment Event
```

Advantages:

- Faster event notification.
- Fewer unnecessary API requests.
- Event-driven processing.
- Reduced polling overhead.

### 4.2 Webhook example

Suppose a payment provider completes a transaction.

It sends:

```http
POST /api/v1/webhooks/payments
Content-Type: application/json
X-Webhook-Signature: <signature>
```

Payload:

```json
{
  "eventId": "EVT12345",
  "eventType": "PAYMENT_SUCCESS",
  "paymentId": "PAY1001",
  "orderId": 501,
  "amount": 5000,
  "currency": "INR",
  "timestamp": "2026-12-13T10:30:00Z"
}
```

The application validates the webhook and processes the event.

### 4.3 Spring Boot webhook endpoint

```java
@RestController
@RequestMapping("/api/v1/webhooks")
public class PaymentWebhookController {

    private final PaymentWebhookService webhookService;

    public PaymentWebhookController(
            PaymentWebhookService webhookService) {
        this.webhookService = webhookService;
    }

    @PostMapping("/payments")
    public ResponseEntity<Void> handlePaymentWebhook(
            @RequestHeader("X-Webhook-Signature") String signature,
            @RequestBody String payload) {

        webhookService.processWebhook(signature, payload);

        return ResponseEntity.ok().build();
    }
}
```

The service should verify the signature before trusting the payload.

### 4.4 Webhook processing best practices

- Verify the provider's signature.
- Use HTTPS.
- Validate the event schema.
- Check event timestamps where appropriate.
- Prevent duplicate event processing.
- Store event IDs.
- Process events asynchronously when appropriate.
- Return successful acknowledgements promptly after durable acceptance.
- Handle out-of-order events.
- Maintain an audit trail.

### 4.5 Important webhook consideration

A webhook provider may retry delivery if it does not receive a successful response.

Therefore, webhook processing must be idempotent.

If the provider sends the same payment-success event multiple times, the application must not credit the account multiple times.

## 5. Callback Handling

A callback is a mechanism through which an external system notifies the original application about the completion or result of an operation.

Callbacks can be implemented using:

- HTTP webhooks.
- Callback URLs.
- Asynchronous message consumers.
- SDK callback interfaces.

Webhooks are a common HTTP-based form of callback.

### 5.1 Callback flow

Consider an external document verification service.

The application submits a document for verification.

The external service processes the document in the background and sends the result later.

```text
Application
    |
    | Submit document
    v
Verification Provider
    |
    | Process asynchronously
    |
    | POST callback
    v
Application Callback Endpoint
    |
    v
Update Verification Status
```

### 5.2 Example request

```http
POST /api/v1/document-verification
```

Request:

```json
{
  "documentId": "DOC1001",
  "callbackUrl": "https://api.example.com/callbacks/verification"
}
```

The external service accepts the request and returns:

```json
{
  "requestId": "REQ1001",
  "status": "PROCESSING"
}
```

Later, it sends:

```http
POST /api/v1/callbacks/verification
```

Payload:

```json
{
  "requestId": "REQ1001",
  "documentId": "DOC1001",
  "status": "VERIFIED"
}
```

### 5.3 Correlating callbacks with original requests

The application must associate a callback with the original operation.

A common approach is to maintain a unique correlation identifier.

Example database record:

| request_id | document_id | status |
|---|---|---|
| REQ1001 | DOC1001 | PROCESSING |

When the callback arrives:

1. Extract `requestId`.
2. Find the original request.
3. Verify the callback.
4. Check the current processing state.
5. Apply the valid state transition.
6. Store the result.
7. Publish any required downstream events.

### 5.4 Callback security

Never trust a callback merely because it arrives at a known URL.

Use appropriate controls:

- HMAC signatures.
- Mutual TLS when supported.
- OAuth-based authentication where supported.
- IP allowlisting as an additional control, not the only control.
- Timestamp validation.
- Replay protection.
- Payload validation.

Also avoid allowing arbitrary callback URLs without validation, because this can introduce server-side request forgery (SSRF) risks.

## 6. Retry Strategy

A retry strategy determines how an application handles temporary failures when communicating with an external service.

External APIs can fail because of:

- Network interruptions.
- Temporary service unavailability.
- Connection resets.
- Rate-limit restrictions.
- Gateway errors.
- Database failures in the provider.
- Temporary infrastructure problems.

Retrying can recover from transient failures without requiring manual intervention.

### 6.1 Why retries are needed

Consider:

```text
Application
    |
    | Request
    v
External API
    |
    | Temporary failure
    v
Application
```

Instead of immediately failing the business operation, the application may retry the request after a delay.

### 6.2 Retry strategies

**Fixed delay**

Waits for a constant period between attempts.

```text
Attempt 1 -> Failure
Wait 2 seconds
Attempt 2 -> Failure
Wait 2 seconds
Attempt 3
```

Simple but can cause repeated traffic spikes.

**Exponential backoff**

The waiting period increases after each failure.

Formula:

\[
delay_n = \min(initialDelay \times multiplier^n,\ maxDelay)
\]

Example:

```text
Initial delay: 1 second
Multiplier: 2

Attempt 1 -> Failure
Wait 1 second

Attempt 2 -> Failure
Wait 2 seconds

Attempt 3 -> Failure
Wait 4 seconds

Attempt 4 -> Failure
Wait 8 seconds
```

**Exponential backoff with jitter**

Adds randomness to the delay.

This prevents multiple application instances from retrying simultaneously.

A simplified approach:

\[
delay = random(0,\ exponentialDelay)
\]

### 6.3 Spring Boot retry using Spring Retry

Add the Spring Retry dependency and enable retry support.

```java
@Configuration
@EnableRetry
public class RetryConfig {
}
```

Example:

```java
@Service
public class ExternalApiService {

    private final RestClient restClient;

    public ExternalApiService(RestClient restClient) {
        this.restClient = restClient;
    }

    @Retryable(
        retryFor = {
            ResourceAccessException.class,
            HttpServerErrorException.class
        },
        maxAttempts = 3,
        backoff = @Backoff(
            delay = 1000,
            multiplier = 2,
            maxDelay = 5000,
            random = true
        )
    )
    public ExternalResponse callExternalApi() {

        return restClient.get()
            .uri("/external-data")
            .retrieve()
            .body(ExternalResponse.class);
    }

    @Recover
    public ExternalResponse recover(
            Exception exception) {

        throw new ExternalIntegrationException(
            "External API is unavailable",
            exception
        );
    }
}
```

This is an illustrative configuration. The retry policy should be customized for the provider's status codes, rate limits, idempotency requirements, and overall deadline.

Spring Retry and Spring Framework resilience capabilities vary by version. For Spring Boot applications, another common choice is Resilience4j.

### 6.4 Which errors should be retried?

| Failure | Retry? | Reason |
|---|---|---|
| Connection timeout | Usually yes | May be temporary |
| Connection reset | Usually yes | May be transient |
| HTTP 500 | Sometimes | Depends on provider behavior |
| HTTP 502 | Usually possible | Gateway failure may be temporary |
| HTTP 503 | Usually possible | Service temporarily unavailable |
| HTTP 504 | Usually possible | Upstream timeout |
| HTTP 429 | Usually, respecting `Retry-After` | Rate limit exceeded |
| HTTP 400 | Usually no | Request is invalid |
| HTTP 401 | Usually no | Authentication problem; refresh credentials if appropriate |
| HTTP 403 | Usually no | Permission problem |
| HTTP 404 | Usually no | Resource may not exist |

The correct policy depends on the external provider's contract.

### 6.5 Retry best practices

- Retry only transient failures.
- Limit the number of attempts.
- Use exponential backoff.
- Add jitter.
- Respect `Retry-After`.
- Avoid retrying indefinitely.
- Ensure the operation is idempotent or protected by an idempotency key.
- Avoid retry storms.
- Record retry attempts.
- Use a dead-letter or recovery workflow for operations that repeatedly fail.

## 7. Timeout Management

Timeout management defines how long an application waits for an external service to respond.

Without timeouts, application threads and connections may remain occupied while waiting for an unresponsive service.

This can lead to:

- Thread exhaustion.
- Connection pool exhaustion.
- Increased response latency.
- Cascading failures.
- Poor application availability.

### 7.1 Types of timeouts

**Connection timeout**

Maximum time allowed to establish a connection.

**Response/read timeout**

Maximum time allowed to wait for response data after a connection has been established.

**Connection acquisition timeout**

Maximum time allowed to obtain a connection from a connection pool.

**Overall request deadline**

Maximum total time allowed for the complete operation, including connection establishment, response processing, and retries.

### 7.2 Example timeout configuration

Conceptual configuration:

```yaml
integration:
  payment:
    connect-timeout: 2s
    response-timeout: 5s
    overall-deadline: 10s
```

These are application-specific settings, not automatic Spring Boot properties.

### 7.3 RestClient with timeout configuration

For a synchronous Spring `RestClient`, configure the underlying HTTP client.

Example using Apache HttpComponents:

```java
@Configuration
public class HttpClientConfig {

    @Bean
    public RestClient paymentRestClient() {

        RequestConfig requestConfig =
            RequestConfig.custom()
                .setConnectionRequestTimeout(
                    Timeout.ofSeconds(2)
                )
                .setResponseTimeout(
                    Timeout.ofSeconds(5)
                )
                .build();

        CloseableHttpClient httpClient =
            HttpClients.custom()
                .setDefaultRequestConfig(requestConfig)
                .build();

        HttpComponentsClientHttpRequestFactory factory =
            new HttpComponentsClientHttpRequestFactory(
                httpClient
            );

        factory.setConnectTimeout(Duration.ofSeconds(2));

        return RestClient.builder()
            .baseUrl("https://payment-provider.example.com")
            .requestFactory(factory)
            .build();
    }
}
```

The exact APIs depend on the Apache HttpClient version. Manage connection pooling and client lifecycle in production.

### 7.4 Timeout vs retry

| Feature | Timeout | Retry |
|---|---|---|
| Purpose | Limits waiting time | Attempts recovery after failure |
| Behavior | Stops waiting after a deadline | Executes another attempt |
| Benefit | Prevents resource exhaustion | Recovers from temporary failures |
| Risk | May fail a slow but successful operation | Can increase downstream load |

They should be designed together.

For example:

```text
Overall deadline: 10 seconds

Attempt 1:
  Timeout after 3 seconds

Backoff:
  1 second

Attempt 2:
  Timeout after 3 seconds

Backoff:
  1 second

Attempt 3:
  Remaining time is insufficient
  Stop and return controlled failure
```

Do not configure retries so that the total execution time exceeds the caller's overall deadline.

### 7.5 Timeout best practices

- Always configure connection and response timeouts.
- Define an overall operation deadline.
- Use shorter timeouts for noncritical dependencies.
- Align downstream timeouts with upstream deadlines.
- Avoid unbounded retries.
- Monitor timeout frequency.
- Use circuit breakers for persistent downstream failures.

## 8. Idempotency

Idempotency ensures that repeating the same logical operation does not produce unintended duplicate effects.

It is particularly important when communicating with external services because a network timeout does not tell the caller whether the external system completed the operation.

### 8.1 Example: duplicate payment

```text
Application
    |
    | Payment Request
    v
Payment Provider
    |
    | Payment succeeds
    |
    X Network response lost
    |
Application receives timeout
    |
    | Retry
    v
Payment Provider
```

Without duplicate protection, the payment provider may process the payment twice.

### 8.2 Idempotency key

The application sends a unique key:

```http
POST /payments
Idempotency-Key: ORDER-101-PAYMENT-1
```

Request:

```json
{
  "orderId": 101,
  "amount": 5000
}
```

The external provider stores the result associated with the key.

When the same key is reused for the same logical operation, the provider returns the original result instead of performing the operation again.

### 8.3 Application-side idempotency

For webhook and callback processing, store processed event IDs.

Example:

```sql
CREATE TABLE processed_events (
    id BIGINT PRIMARY KEY,
    provider_event_id VARCHAR(255) NOT NULL UNIQUE,
    event_type VARCHAR(100) NOT NULL,
    processed_at TIMESTAMP NOT NULL
);
```

Processing flow:

```text
Receive Webhook
       |
       v
Validate Signature
       |
       v
Check Event ID
       |
       +---- Already processed
       |          |
       |          v
       |      Return Success
       |
       +---- New event
                  |
                  v
             Process Event
                  |
                  v
             Store Event ID
                  |
                  v
             Return Success
```

In production, the event reservation, business state change, and processed-event record should be coordinated transactionally where possible.

### 8.4 Idempotency best practices

- Generate unique keys for logical operations.
- Persist request identifiers.
- Use database uniqueness constraints.
- Handle concurrent duplicate requests.
- Store request fingerprints where appropriate.
- Define key retention periods.
- Make webhook consumers idempotent.
- Coordinate idempotency across external providers and internal systems.

## 9. Data Transformation

Data transformation converts data from one system's format into another system's expected format.

Different systems may use different:

- Field names.
- Data types.
- Date formats.
- Currency formats.
- Enumerations.
- Address structures.
- Identifier formats.
- Serialization formats.

### 9.1 Example

Internal application model:

```json
{
  "customerId": 101,
  "firstName": "John",
  "lastName": "Smith",
  "amount": 5000,
  "currency": "INR"
}
```

External provider expects:

```json
{
  "customer_reference": "101",
  "customer_name": "John Smith",
  "transaction_amount": 5000,
  "currency_code": "INR"
}
```

The integration layer transforms the internal DTO into the provider's request format.

### 9.2 Java DTO transformation

Internal DTO:

```java
public record PaymentRequest(
    Long customerId,
    String firstName,
    String lastName,
    BigDecimal amount,
    String currency
) {
}
```

External DTO:

```java
public record ExternalPaymentRequest(
    String customerReference,
    String customerName,
    BigDecimal transactionAmount,
    String currencyCode
) {
}
```

Mapper:

```java
@Component
public class PaymentMapper {

    public ExternalPaymentRequest toExternalRequest(
            PaymentRequest request) {

        return new ExternalPaymentRequest(
            request.customerId().toString(),
            request.firstName() + " " + request.lastName(),
            request.amount(),
            request.currency()
        );
    }
}
```

### 9.3 Common transformation types

**Field mapping**

Converting one field name to another.

**Data type conversion**

Converting an integer identifier to a string identifier.

**Date and time conversion**

Converting between date formats and time zones.

**Enum mapping**

Mapping internal statuses to provider-specific statuses.

**Structural transformation**

Converting nested JSON structures into flat structures or vice versa.

**Protocol transformation**

Converting between REST, SOAP, XML, JSON, or messaging formats.

### 9.4 Example status mapping

Internal status:

```text
SUCCESS
FAILED
PENDING
```

External provider status:

```text
COMPLETED
DECLINED
PROCESSING
```

Mapping:

```java
public enum InternalPaymentStatus {
    SUCCESS,
    FAILED,
    PENDING
}
```

```java
public InternalPaymentStatus mapStatus(String status) {

    return switch (status) {
        case "COMPLETED" -> InternalPaymentStatus.SUCCESS;
        case "DECLINED" -> InternalPaymentStatus.FAILED;
        case "PROCESSING" -> InternalPaymentStatus.PENDING;
        default -> throw new IllegalArgumentException(
            "Unsupported payment status: " + status
        );
    };
}
```

Unknown values should be handled deliberately rather than silently converted to an incorrect business status.

### 9.5 Data transformation best practices

- Keep external DTOs separate from internal domain models.
- Validate incoming data.
- Handle null and optional fields.
- Define date and time zone conventions.
- Use `BigDecimal` for financial amounts.
- Handle unknown enum values safely.
- Avoid leaking provider-specific structures into domain logic.
- Version transformation logic when provider contracts change.

## 10. Contract Testing

Contract testing verifies that two systems agree on the structure and behavior of their communication contract.

It helps detect integration problems before deployment.

Suppose a Spring Boot application consumes an external payment API.

The application expects:

```json
{
  "transactionId": "TXN123",
  "status": "SUCCESS"
}
```

But the provider changes the response to:

```json
{
  "paymentReference": "TXN123",
  "paymentStatus": "COMPLETED"
}
```

The integration may fail even if the external API itself is functioning correctly.

Contract testing helps detect such incompatibilities.

### 10.1 What should be tested?

- Endpoint and HTTP method.
- Request headers.
- Authentication requirements.
- Request body schema.
- Response body schema.
- HTTP status codes.
- Error response formats.
- Optional and mandatory fields.
- Data types.
- Compatibility with previous contract versions.

### 10.2 Types of contract testing

**Consumer-driven contract testing**

The consumer defines the expectations it has of the provider.

Example:

```text
Payment Application
        |
        | Defines expected contract
        v
     Contract
        |
        v
Payment Provider
        |
        | Verifies compatibility
        v
     Contract Test
```

**Provider contract testing**

The provider verifies that its implementation satisfies the published API contract.

**Schema-based testing**

Validates requests and responses against schemas such as OpenAPI or JSON Schema.

### 10.3 Spring Cloud Contract

Spring Cloud Contract supports contract testing in Spring applications.

A simplified contract example:

```groovy
Contract.make {
    request {
        method 'GET'
        url '/payments/101'
    }

    response {
        status 200
        headers {
            contentType(applicationJson())
        }
        body(
            transactionId: "TXN101",
            status: "SUCCESS"
        )
    }
}
```

The contract can be used to generate tests and stubs, depending on the configured workflow.

### 10.4 Pact

Pact is a consumer-driven contract testing framework.

Typical workflow:

1. Consumer defines interactions.
2. Pact generates a contract.
3. Contract is published to a broker.
4. Provider verifies the contract.
5. Deployment pipelines check compatibility.

### 10.5 Contract testing vs integration testing

| Feature | Contract testing | Integration testing |
|---|---|---|
| Main purpose | Validate communication agreement | Validate combined component behavior |
| Focus | Request/response expectations | Actual component interaction |
| External dependency | Can use mocks or stubs | Often uses real or controlled dependencies |
| Speed | Usually faster | Can be slower |
| Detects | Contract incompatibility | Integration and runtime interaction issues |

Both are important. Contract tests do not replace integration or end-to-end testing.

## 11. External API Failure Handling

External systems are outside the direct control of the application.

An application must be designed to continue operating safely when an external API is unavailable, slow, or returning unexpected responses.

### 11.1 Common external API failures

| Failure | Example | Possible handling |
|---|---|---|
| Connection timeout | Provider does not respond | Retry within deadline |
| HTTP 400 | Invalid request | Correct request; do not retry unchanged |
| HTTP 401 | Invalid token | Refresh credentials if supported |
| HTTP 403 | Insufficient permission | Alert and investigate |
| HTTP 404 | Resource not found | Handle according to business meaning |
| HTTP 429 | Rate limit exceeded | Respect `Retry-After` |
| HTTP 500 | Provider internal failure | Bounded retry if appropriate |
| HTTP 503 | Provider unavailable | Retry with backoff |
| Invalid JSON | Unexpected response format | Reject and record integration error |
| DNS failure | Provider hostname cannot resolve | Investigate infrastructure and retry only within policy |

### 11.2 Retry and circuit breaker

Retries help recover from transient failures.

Circuit breakers prevent repeated calls to a persistently failing service.

```text
Application
     |
     v
Timeout + Retry
     |
     v
Circuit Breaker
     |
     v
External API
```

These mechanisms should be combined carefully.

### 11.3 Fallback strategies

A fallback defines what the application should do when an external dependency is unavailable.

Common approaches:

**Cached response**

Return previously retrieved data when stale data is acceptable.

**Default response**

Return a safe default for noncritical functionality.

**Graceful degradation**

Allow core application functionality to continue without optional external features.

**Queue for later processing**

Store the operation and retry asynchronously.

**Controlled failure**

Return a clear error when the external dependency is essential to the business operation.

Example:

A dashboard may display the last synchronized compliance data if the external provider is temporarily unavailable, while clearly indicating the data's last synchronization time.

For payment processing, the system must not report a transaction as successful merely because the provider is unavailable.

### 11.4 Dead-letter queue (DLQ)

A dead-letter queue stores messages that cannot be successfully processed after the configured retry policy.

Example:

```text
Message Queue
      |
      v
Integration Consumer
      |
      v
External API
      |
      +---- Success
      |       |
      |       v
      |    Complete
      |
      +---- Failure
              |
              v
          Retry Policy
              |
       +------+------+
       |             |
   Retry Limit    Retry Available
    Reached           |
       |              v
       v           Retry Later
      DLQ
```

A DLQ supports investigation, replay, and controlled recovery.

Messages should not be replayed blindly. Fix the underlying issue and ensure the operation is idempotent before replaying.

### 11.5 Failure-handling best practices

- Set timeouts.
- Retry only transient failures.
- Use exponential backoff and jitter.
- Apply circuit breakers.
- Make operations idempotent.
- Handle HTTP status codes appropriately.
- Validate external responses.
- Use DLQs for asynchronous processing.
- Log failure context without exposing secrets.
- Alert on sustained integration failures.
- Define manual recovery procedures for critical operations.

## 12. API Security

Third-party integration introduces security risks because requests and data move across system boundaries.

The application must protect credentials, validate external responses, and ensure that only trusted systems can access integration endpoints.

### 12.1 Authentication mechanisms

Common approaches include:

**API keys**

A static or rotated key identifies the consuming application.

```http
X-API-Key: <api-key>
```

**OAuth 2.0 client credentials**

A backend service obtains an access token using its client credentials.

Typical flow:

```text
Spring Boot Service
        |
        | Client ID + Secret
        v
   Identity Provider
        |
        | Access Token
        v
Spring Boot Service
        |
        | Bearer Token
        v
   External API
```

**JWT bearer authentication**

The client sends a signed token that the receiving system validates.

**Mutual TLS**

Both systems authenticate each other using certificates.

### 12.2 Credential management

Do not hardcode credentials in source code.

Avoid:

```java
String apiKey = "my-secret-key";
```

Use a secure secret-management solution such as:

- AWS Secrets Manager.
- HashiCorp Vault.
- Azure Key Vault.
- Kubernetes Secrets with appropriate encryption and access controls.

Apply:

- Least privilege.
- Secret rotation.
- Environment-specific credentials.
- Access auditing.
- Secure transport.
- Credential revocation procedures.

### 12.3 Webhook security

Webhook endpoints must verify that incoming events actually originate from the expected provider.

A common approach is HMAC signature validation.

Conceptual process:

1. Provider signs the request payload using a shared secret.
2. Provider sends the signature in a header.
3. Application calculates the expected signature.
4. Application compares signatures using constant-time comparison.
5. Application rejects invalid requests.

Example Java concept:

```java
public boolean verifySignature(
        String payload,
        String receivedSignature,
        SecretKey secretKey) throws Exception {

    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(secretKey);

    byte[] expectedBytes = mac.doFinal(
        payload.getBytes(StandardCharsets.UTF_8)
    );

    String expectedSignature = HexFormat.of()
        .formatHex(expectedBytes);

    return MessageDigest.isEqual(
        expectedSignature.getBytes(StandardCharsets.UTF_8),
        receivedSignature.getBytes(StandardCharsets.UTF_8)
    );
}
```

This is a simplified example. The real implementation must follow the provider's exact signature format, encoding, canonicalization, timestamp, and replay-protection rules.

### 12.4 Additional security controls

- Always use HTTPS.
- Validate certificates.
- Use mTLS where required.
- Restrict outbound destinations.
- Validate external response payloads.
- Protect against SSRF.
- Avoid logging secrets and personal data.
- Apply request and response size limits.
- Validate webhook signatures.
- Prevent replay attacks.
- Use least-privilege permissions.
- Monitor suspicious integration activity.

## 13. Integration Monitoring

Integration monitoring tracks the health, performance, reliability, and business outcomes of external API communication.

A third-party API may be unavailable even when the internal application is healthy.

Therefore, monitoring must cover both the application and its external dependencies.

### 13.1 Important integration metrics

| Metric | Purpose |
|---|---|
| Request count | Number of external API calls |
| Success rate | Percentage of successful requests |
| Failure rate | Percentage of failed requests |
| Latency | Time taken by external API calls |
| P95/P99 latency | Measures high-percentile response time |
| Timeout count | Tracks request timeouts |
| Retry count | Tracks retry activity |
| HTTP 429 count | Tracks provider rate limiting |
| Circuit breaker state | Shows downstream health |
| Queue depth | Tracks pending asynchronous messages |
| DLQ count | Tracks failed messages |
| Webhook delivery failures | Tracks incoming event delivery issues |
| Data synchronization lag | Measures delay in external data updates |

### 13.2 Integration logging

Logs should contain enough context to investigate a failed request.

Example:

```json
{
  "timestamp": "2026-12-13T10:30:00Z",
  "integration": "PAYMENT_PROVIDER",
  "correlationId": "CORR-1001",
  "operation": "CREATE_PAYMENT",
  "httpStatus": 503,
  "durationMs": 3200,
  "retryAttempt": 2,
  "result": "FAILED"
}
```

Do not log:

- Access tokens.
- API keys.
- Client secrets.
- Passwords.
- Complete payment card details.
- Sensitive personal data.

### 13.3 Distributed tracing

Distributed tracing tracks a request across internal and external service boundaries.

Example:

```text
Spring Boot Application
       |
       | Span 1
       v
API Gateway
       |
       | Span 2
       v
Integration Service
       |
       | Span 3
       v
External API
```

OpenTelemetry can be used to instrument HTTP clients and propagate trace context.

A trace helps identify whether latency originates from:

- Internal application processing.
- DNS resolution.
- Connection establishment.
- External API execution.
- Response processing.

Not all external providers preserve trace context, but the application can still record the outbound HTTP span.

### 13.4 Tools for monitoring

Common tools include:

- Micrometer.
- Prometheus.
- Grafana.
- OpenTelemetry.
- Jaeger.
- Zipkin.
- AWS CloudWatch.
- ELK / OpenSearch.
- Splunk.

### 13.5 Alerting examples

Example operational alerts:

```text
Payment API failure rate > 5% for 5 minutes.

External API P95 latency > 3 seconds.

Webhook processing backlog > 10,000 events.

DLQ message count > 100.

Circuit breaker remains OPEN for 2 minutes.
```

Thresholds should be based on service objectives, traffic patterns, and provider contracts rather than arbitrary values.

## 14. Building a Reliable Third-Party Integration Architecture

Consider an enterprise compliance platform that integrates with an external governance and risk management system.

Requirements:

- Retrieve external compliance controls.
- Synchronize audit information.
- Receive external status updates.
- Notify users when synchronization completes.
- Handle external service outages.

### 14.1 Architecture

```text
                   React Application
                          |
                          v
                    API Gateway
                          |
                          v
                  Spring Boot Backend
                          |
                          v
                 Integration Service
                          |
             +------------+------------+
             |                         |
             v                         v
       Synchronous API          Kafka Producer
             |                         |
             v                         v
      External Provider            Kafka
                                       |
                                       v
                               Background Consumer
                                       |
                                       v
                               External Provider

External Provider
       |
       | Webhook
       v
Webhook Controller
       |
       v
Signature Validation
       |
       v
Idempotency Check
       |
       v
Kafka / Database
       |
       v
Business Processing
```

### 14.2 Component responsibilities

**Integration Service**

- Communicates with external APIs.
- Handles authentication.
- Maps internal DTOs to external DTOs.
- Applies timeouts and retries.
- Handles provider-specific errors.

**Message Broker**

- Buffers asynchronous operations.
- Decouples business processing from external availability.
- Supports retry and dead-letter workflows.

**Webhook Controller**

- Receives external events.
- Validates signatures.
- Checks duplicate event IDs.
- Acknowledges accepted events.

**Monitoring Layer**

- Collects latency and failure metrics.
- Tracks retry attempts.
- Monitors queue depth and DLQs.
- Generates alerts.

### 14.3 Example end-to-end synchronization flow

Suppose the application needs to synchronize 5,000 compliance controls.

1. User triggers synchronization.
2. Backend creates a synchronization job.
3. Backend publishes a synchronization event to Kafka.
4. Consumer reads the event.
5. Integration service retrieves data from the external provider in batches.
6. The service validates and transforms the response.
7. Data is saved using appropriate transaction boundaries.
8. Retry logic handles transient failures.
9. Failed records are sent to a DLQ or reconciliation workflow.
10. External callbacks or webhooks update the synchronization status.
11. Monitoring records completion time, success rate, and failures.
12. Frontend retrieves the latest job status.

This design avoids keeping the user's HTTP request open during a potentially long-running synchronization.

## 15. Common Third-Party Integration Problems and Solutions

| Problem | Possible solution |
|---|---|
| External API is slow | Timeouts, deadlines, circuit breakers |
| External API is unavailable | Bounded retries, fallback, asynchronous processing |
| Duplicate payment requests | Idempotency keys |
| Duplicate webhook delivery | Event ID deduplication |
| Provider rate limit exceeded | Respect `Retry-After`, use rate limiting |
| Different data formats | DTO mapping and transformation |
| Provider changes API contract | Contract testing and version management |
| Webhook signature invalid | Reject request and log security event |
| Events arrive out of order | State validation and event sequencing |
| Message processing repeatedly fails | DLQ and controlled replay |
| Credentials exposed | Secret manager and rotation |
| Difficult production debugging | Correlation IDs, structured logs, distributed tracing |

## 16. Common Interview Questions

### Q1. What is third-party integration?

Third-party integration connects an application with external services or platforms through APIs, webhooks, or messaging systems to exchange data and execute operations.

### Q2. What is the difference between synchronous and asynchronous integration?

Synchronous integration waits for the external system's response before continuing.

Asynchronous integration publishes a message or event and allows processing to happen independently, usually through a message broker.

### Q3. When would you use Kafka instead of REST?

I would use Kafka when processing can happen asynchronously, when high-throughput event handling is required, or when multiple consumers need the same event.

I would use REST when the caller needs an immediate response from the external system.

### Q4. What is a webhook?

A webhook is an HTTP callback through which an external system sends a notification to a registered application endpoint when an event occurs.

### Q5. What is the difference between webhook and polling?

Polling repeatedly asks an external service whether data has changed.

A webhook allows the external service to notify the application when an event occurs.

Webhooks reduce unnecessary requests and can provide faster event notifications.

### Q6. How do you secure webhook endpoints?

I validate provider signatures, use HTTPS, validate timestamps, implement replay protection, check event IDs, validate payloads, and avoid trusting arbitrary headers or request data.

### Q7. How do you handle duplicate webhook events?

I use the provider's unique event ID and persist processed event records with a unique database constraint. Duplicate deliveries are acknowledged without repeating the business operation.

### Q8. What is exponential backoff?

Exponential backoff increases the waiting time between retries after repeated failures.

For example, delays may increase from 1 to 2 to 4 to 8 seconds. Jitter is added to avoid simultaneous retries from multiple instances.

### Q9. Should every failed external API request be retried?

No. I retry only transient failures, such as temporary connection failures or selected server errors. I do not repeatedly retry invalid requests such as HTTP 400 or permission errors such as HTTP 403.

### Q10. How do you handle HTTP 429?

I respect the provider's `Retry-After` header when available, reduce request frequency, and apply rate limiting or backoff to avoid repeatedly exceeding the provider's quota.

### Q11. Why are timeouts important?

Timeouts prevent application threads and connections from waiting indefinitely for an external service. They help protect resource availability and prevent cascading failures.

### Q12. What is the difference between connection timeout and response timeout?

Connection timeout limits the time required to establish a connection.

Response timeout limits how long the client waits for response data after the connection is established.

### Q13. What is idempotency in third-party integration?

Idempotency ensures that repeating the same logical operation does not create duplicate business effects. It is important when network failures cause clients to retry requests whose original outcome is unknown.

### Q14. How do you transform data between internal and external APIs?

I create separate internal and external DTOs and use mapper classes to convert field names, data types, date formats, enums, and nested structures. This keeps provider-specific details outside the domain model.

### Q15. What is contract testing?

Contract testing verifies that the consumer and provider agree on the API request and response structure and behavior. Tools such as Pact and Spring Cloud Contract support this approach.

### Q16. How do you handle external API downtime?

I configure timeouts, bounded retries with exponential backoff, circuit breakers, and appropriate fallback behavior.

For noncritical or long-running operations, I use asynchronous queues and retry processing. Critical operations fail safely rather than reporting false success.

### Q17. What is a dead-letter queue?

A DLQ stores messages that cannot be processed successfully after the configured retry policy. It allows investigation and controlled recovery without repeatedly blocking the main processing queue.

### Q18. How do you monitor third-party integrations?

I monitor request volume, success rate, failure rate, P95/P99 latency, timeouts, retries, HTTP 429 responses, circuit breaker state, queue depth, and DLQ count.

I use structured logs, correlation IDs, distributed tracing, and alerts.

### Q19. How do you prevent an external API failure from affecting the entire application?

I isolate external calls in an integration layer, configure timeouts, use circuit breakers and bounded retries, and move noncritical long-running operations to asynchronous processing.

I also define graceful degradation for nonessential functionality.

### Q20. How would you synchronize thousands of records from an external system?

I would create an asynchronous synchronization job, retrieve records in batches, apply pagination, validate and transform data, and persist results in controlled transactions.

I would use retries for transient failures, idempotent processing for duplicate records, and a DLQ or reconciliation process for failed records. I would monitor synchronization progress and lag.

### Q21. How do you handle an external API schema change?

I use contract testing, schema validation, versioned DTOs, and a dedicated mapping layer. I coordinate changes with the provider and deploy compatible changes before removing old mappings.

### Q22. How do you handle an external API that succeeds but your application times out?

I treat the result as potentially unknown rather than assuming failure. I query the operation status or retry using the same idempotency key, depending on the provider's contract. I do not create a new logical operation blindly.

## 17. Quick Revision Cheat Sheet

| Topic | Key point |
|---|---|
| Third-party integration | Connecting applications with external systems |
| Synchronous integration | Caller waits for response |
| Asynchronous integration | Processing happens independently |
| REST | Common synchronous HTTP integration |
| Kafka | Event-driven asynchronous integration |
| Webhook | External system pushes an event |
| Callback | Notification of operation completion |
| Polling | Application repeatedly checks for updates |
| Retry | Attempts recovery after transient failures |
| Exponential backoff | Increases delay between attempts |
| Jitter | Randomizes retry delay |
| Timeout | Limits waiting time |
| Connection timeout | Time to establish a connection |
| Response timeout | Time waiting for response data |
| Idempotency | Prevents duplicate business effects |
| Data transformation | Converts external and internal formats |
| Contract testing | Verifies API compatibility |
| Circuit breaker | Stops repeated calls to failing services |
| Fallback | Defines behavior during dependency failure |
| DLQ | Stores repeatedly failed messages |
| OAuth 2.0 | Authorization framework for delegated access |
| HMAC | Message integrity and authenticity using a shared secret |
| mTLS | Mutual certificate-based authentication |
| Integration monitoring | Tracks latency, errors, retries, and throughput |

## 18. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] Design synchronous REST integrations using Spring Boot.
- [ ] Design asynchronous integrations using Kafka or RabbitMQ.
- [ ] Explain when to choose synchronous vs asynchronous communication.
- [ ] Implement webhook endpoints.
- [ ] Validate webhook signatures using HMAC.
- [ ] Handle duplicate and out-of-order webhook events.
- [ ] Correlate callbacks with original requests.
- [ ] Implement retries with exponential backoff and jitter.
- [ ] Configure connection, response, and overall request deadlines.
- [ ] Explain timeout vs retry vs circuit breaker.
- [ ] Implement idempotency using database constraints.
- [ ] Transform internal DTOs into external provider DTOs.
- [ ] Explain contract testing using Pact or Spring Cloud Contract.
- [ ] Handle HTTP 400, 401, 403, 404, 429, 500, 502, 503, and 504.
- [ ] Design fallback and graceful degradation strategies.
- [ ] Implement asynchronous recovery using a DLQ.
- [ ] Secure external API credentials using a secrets manager.
- [ ] Explain OAuth 2.0, API keys, JWT, HMAC, and mTLS.
- [ ] Monitor external API latency, success rate, retries, and failures.
- [ ] Trace requests across internal and external service boundaries.
- [ ] Design a reliable, scalable third-party integration architecture for enterprise microservices.
