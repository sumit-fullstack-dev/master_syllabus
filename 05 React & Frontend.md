# 5.1 JavaScript Fundamentals

## 1. Introduction to JavaScript

JavaScript is a high-level, dynamically typed, single-threaded programming language primarily used to build interactive web applications.

It runs in different environments:

- Browser: Chrome, Firefox, Edge, Safari.
- Server: Node.js.
- Mobile: React Native and other frameworks.
- Desktop: Electron and similar platforms.

JavaScript is commonly used in frontend development with React, Angular, and Vue, and in backend development with Node.js.

### Key Characteristics

1. Dynamically typed language.
2. Supports object-oriented and functional programming.
3. Prototype-based inheritance.
4. Single-threaded execution model.
5. Supports asynchronous programming.
6. First-class functions.
7. Supports closures and higher-order functions.
8. Event-driven programming model.
9. Automatic memory management through garbage collection.

### JavaScript Execution Model

JavaScript execution involves:

- Execution context.
- Call stack.
- Heap memory.
- Web APIs or runtime APIs.
- Event loop.
- Task queues.

Understanding these concepts is important for writing efficient asynchronous applications.

---

## 2. Execution Context

An execution context is an environment in which JavaScript code is evaluated and executed.

Whenever JavaScript executes code, it creates an execution context.

There are three main types:

1. Global Execution Context.
2. Function Execution Context.
3. Eval Execution Context.

### 2.1 Global Execution Context

The global execution context is created when a JavaScript program starts.

It provides the environment for executing global-level code.

In a browser:

- Global `this` refers to the global object (`window`) in classic scripts.
- Global `var` declarations become properties of the global object in classic scripts.
- Top-level `let` and `const` declarations do not become properties of `window`.

In Node.js, the global execution environment differs from the browser. Top-level variables in CommonJS modules, for example, are module-scoped rather than global properties.

### 2.2 Function Execution Context

A new function execution context is created whenever a function is invoked.

It contains information such as:

- Function arguments.
- Local variables.
- Lexical environment.
- Scope chain.
- `this` binding, depending on how the function is called.

Example:

```javascript
let name = "John";

function greet() {
    let message = "Hello";

    console.log(message);
    console.log(name);
}

greet();
```

When `greet()` executes, JavaScript creates a function execution context containing the local variable `message`.

The function can also access `name` from its outer lexical environment.

### 2.3 Creation Phase and Execution Phase

JavaScript execution contexts are commonly explained using two conceptual phases.

**Creation Phase:**

- Creates the environment for variables and functions.
- Establishes lexical environments.
- Determines the `this` binding.
- Sets up the scope chain.
- Creates bindings for declarations.

**Execution Phase:**

- Executes statements line by line.
- Assigns values to variables.
- Invokes functions.
- Evaluates expressions.

Example:

```javascript
console.log(name);

var name = "JavaScript";
```

Output:

```text
undefined
```

During the creation phase, the `var` binding is initialized with `undefined`. The assignment happens during the execution phase.

For `let` and `const`, bindings are created but remain uninitialized until their declarations are evaluated.

---

## 3. Call Stack

The call stack is a Last-In, First-Out (LIFO) data structure used by JavaScript to manage function execution.

Whenever a function is called, its execution context is pushed onto the call stack.

When the function completes, its execution context is popped from the stack.

### Example

```javascript
function first() {
    console.log("First");

    second();
}

function second() {
    console.log("Second");

    third();
}

function third() {
    console.log("Third");
}

first();
```

Output:

```text
First
Second
Third
```

### Call Stack Execution

```text
Initial:
|        |
|________|

first() called:
| first  |
|________|

second() called:
| second |
| first  |
|________|

third() called:
| third  |
| second |
| first  |
|________|

third() completes:
| second |
| first  |
|________|

second() completes:
| first  |
|________|

first() completes:
|________|
```

### Stack Overflow

A stack overflow occurs when function calls exceed the available call stack capacity.

A common cause is uncontrolled recursion.

```javascript
function calculate() {
    calculate();
}

calculate();
```

This eventually throws:

```text
RangeError: Maximum call stack size exceeded
```

### Important Points

- JavaScript executes synchronous code using the call stack.
- Function calls are pushed onto the stack.
- Completed function calls are removed from the stack.
- Long-running synchronous operations block the main thread.
- Asynchronous callbacks are scheduled for execution when the call stack is available.

---

## 4. Hoisting

Hoisting is JavaScript's behavior of creating declaration bindings before executing the code in a scope.

It does not mean that JavaScript physically moves declarations to the top of the source code.

Different declarations behave differently.

### 4.1 var Hoisting

Variables declared with `var` are initialized with `undefined` during the creation phase.

```javascript
console.log(name);

var name = "John";
```

Output:

```text
undefined
```

Conceptually, this behaves like:

```javascript
var name;

console.log(name);

name = "John";
```

### 4.2 let and const Hoisting

`let` and `const` declarations are also created when their scope is instantiated, but they are not initialized until execution reaches their declarations.

Accessing them before initialization causes a ReferenceError.

```javascript
console.log(name);

let name = "John";
```

Output:

```text
ReferenceError
```

### 4.3 Function Declaration Hoisting

Function declarations are available before their position in the source code.

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

Output:

```text
Hello
```

### 4.4 Function Expression Hoisting

A function expression assigned to a `var` variable behaves differently.

```javascript
greet();

var greet = function () {
    console.log("Hello");
};
```

Output:

```text
TypeError: greet is not a function
```

The variable `greet` exists but contains `undefined` when the first line executes.

### Hoisting Comparison

| Declaration | Hoisted | Initialized Before Declaration | Scope |
|---|---|---|---|
| `var` | Yes | `undefined` | Function or global scope |
| `let` | Yes | No | Block scope |
| `const` | Yes | No | Block scope |
| Function declaration | Yes | Function object | Enclosing scope |
| Function expression | Depends on variable declaration | Depends on `var`, `let`, or `const` | Variable scope |

---

## 5. Scope and Closures

### 5.1 Scope

Scope determines where a variable or function can be accessed in a JavaScript program.

JavaScript mainly supports the following types of scope.

#### Global Scope

A variable declared outside functions and blocks may be accessible throughout the relevant global script or module environment.

```javascript
let globalName = "John";

function greet() {
    console.log(globalName);
}

greet();
```

#### Function Scope

Variables declared with `var` inside a function are accessible throughout that function.

```javascript
function example() {

    var message = "Hello";

    console.log(message);
}

example();
```

Accessing `message` outside the function results in a ReferenceError.

#### Block Scope

Variables declared using `let` and `const` are restricted to their enclosing block.

```javascript
if (true) {

    let name = "John";

    const age = 25;

    console.log(name);
}

console.log(name); // ReferenceError
```

#### Lexical Scope

Lexical scope means variable accessibility is determined by where functions and blocks are written in the source code, not where functions are called.

```javascript
const name = "John";

function outer() {

    function inner() {
        console.log(name);
    }

    inner();
}

outer();
```

The `inner()` function can access `name` from its outer lexical environment.

### 5.2 Closures

A closure occurs when a function retains access to variables from its outer lexical environment, even after the outer function has finished executing.

Example:

```javascript
function counter() {

    let count = 0;

    return function () {
        count++;

        return count;
    };
}

const increment = counter();

console.log(increment()); // 1
console.log(increment()); // 2
console.log(increment()); // 3
```

Explanation:

1. `counter()` executes.
2. A local variable `count` is created.
3. An inner function is returned.
4. The outer function finishes execution.
5. The returned function still has access to `count`.
6. The variable remains available while the closure is reachable.

### Practical Use Cases of Closures

- Data privacy.
- Encapsulation.
- Function factories.
- Event handlers.
- Callbacks.
- Maintaining state.
- Memoization.
- Debouncing and throttling.

### Closure for Data Privacy

```javascript
function createBankAccount(initialBalance) {

    let balance = initialBalance;

    return {

        deposit(amount) {
            balance += amount;
            return balance;
        },

        getBalance() {
            return balance;
        }
    };
}

const account = createBankAccount(1000);

account.deposit(500);

console.log(account.getBalance()); // 1500

console.log(account.balance); // undefined
```

The `balance` variable cannot be accessed directly from outside the function.

### Closure and var vs let in Loops

Using `var`:

```javascript
for (var i = 0; i < 3; i++) {

    setTimeout(() => {
        console.log(i);
    }, 1000);
}
```

Output:

```text
3
3
3
```

Reason:

- `var` has function scope.
- All callbacks share the same `i` binding.
- By the time callbacks execute, the loop has finished and `i` is 3.

Using `let`:

```javascript
for (let i = 0; i < 3; i++) {

    setTimeout(() => {
        console.log(i);
    }, 1000);
}
```

Output:

```text
0
1
2
```

`let` creates a separate binding for each loop iteration.

---

## 6. Lexical Environment

A lexical environment is an internal JavaScript mechanism that stores identifier bindings and maintains a reference to an outer lexical environment.

It helps JavaScript determine where variables should be resolved.

A lexical environment consists conceptually of:

1. Environment Record.
2. Reference to the outer lexical environment.

### Example

```javascript
let company = "BT";

function department() {

    let team = "Engineering";

    function employee() {

        let name = "John";

        console.log(name);
        console.log(team);
        console.log(company);
    }

    employee();
}

department();
```

When `employee()` accesses a variable:

1. JavaScript checks the local environment.
2. If the variable is not found, it checks the outer environment.
3. It continues searching through the outer lexical environment chain.
4. If no binding is found, a ReferenceError occurs for an unresolved identifier.

### Scope Chain

```text
Global Lexical Environment
       |
       | company
       v
department() Environment
       |
       | team
       v
employee() Environment
       |
       | name
       v
Variable Resolution
```

### Lexical Environment vs Execution Context

| Lexical Environment | Execution Context |
|---|---|
| Stores identifier bindings and outer environment references. | Represents the environment in which code executes. |
| Supports scope resolution. | Manages execution of global, function, and eval code. |
| Important for closures. | Includes execution-related state such as lexical environment and `this` binding. |
| Forms the scope chain. | Uses lexical environments during execution. |

---

## 7. var, let and const

JavaScript provides three main ways to declare variables.

### var

- Function-scoped or globally scoped.
- Can be redeclared in the same scope.
- Can be reassigned.
- Hoisted and initialized with `undefined`.

```javascript
var name = "John";

var name = "David";

name = "Alex";

console.log(name); // Alex
```

### let

- Block-scoped.
- Cannot be redeclared in the same scope.
- Can be reassigned.
- Hoisted but remains in the Temporal Dead Zone before initialization.

```javascript
let age = 25;

age = 30;

console.log(age); // 30
```

### const

- Block-scoped.
- Cannot be redeclared in the same scope.
- Cannot be reassigned.
- Must be initialized during declaration.
- Hoisted but remains in the Temporal Dead Zone before initialization.

```javascript
const company = "BT";

console.log(company);
```

### Comparison

| Feature | var | let | const |
|---|---|---|---|
| Scope | Function/global | Block | Block |
| Redeclaration | Allowed in same scope | Not allowed in same scope | Not allowed in same scope |
| Reassignment | Allowed | Allowed | Not allowed |
| Hoisted | Yes | Yes | Yes |
| Initial value before declaration | `undefined` | Uninitialized | Uninitialized |
| Must initialize immediately | No | No | Yes |

### Temporal Dead Zone (TDZ)

The Temporal Dead Zone is the period between entering a scope and executing the declaration that initializes a `let` or `const` variable.

```javascript
{
    console.log(value); // ReferenceError

    let value = 100;
}
```

### const with Objects

`const` prevents reassignment of the variable binding. It does not make an object immutable.

```javascript
const user = {
    name: "John"
};

user.name = "David"; // Allowed

console.log(user.name); // David
```

But this is not allowed:

```javascript
user = {
    name: "Alex"
};
```

### Best Practice

- Prefer `const` when the variable binding should not change.
- Use `let` when reassignment is required.
- Avoid `var` in modern JavaScript unless maintaining legacy code.

---

## 8. this Keyword

The `this` keyword refers to a value determined primarily by how a function is called.

It is not always the object in which the function is defined.

### 8.1 Global this

In a browser's classic script:

```javascript
console.log(this === window); // true
```

In ES modules, top-level `this` is `undefined`.

Node.js also has different top-level behavior depending on whether CommonJS or ES modules are used.

### 8.2 Object Method

When a function is called as an object method, `this` generally refers to the object before the dot.

```javascript
const user = {

    name: "John",

    greet() {
        console.log(this.name);
    }
};

user.greet(); // John
```

### 8.3 Regular Function

In a regular function, `this` depends on the call site.

```javascript
function show() {
    console.log(this);
}

show();
```

In non-strict classic browser scripts, a plain function call generally substitutes the global object for `this`.

In strict mode and ES modules, `this` is `undefined` for a plain function call.

### 8.4 Arrow Function

Arrow functions do not create their own `this`.

They capture `this` lexically from their surrounding scope.

```javascript
const user = {

    name: "John",

    greet() {

        const printName = () => {
            console.log(this.name);
        };

        printName();
    }
};

user.greet(); // John
```

### 8.5 call(), apply() and bind()

These methods allow explicit control over `this` for regular functions.

#### call()

Invokes a function immediately with a specified `this` value and arguments supplied individually.

```javascript
function greet(city) {
    console.log(this.name + " from " + city);
}

const user = {
    name: "John"
};

greet.call(user, "Bengaluru");
```

Output:

```text
John from Bengaluru
```

#### apply()

Similar to `call()`, but arguments are passed as an array or array-like object.

```javascript
greet.apply(user, ["Bengaluru"]);
```

#### bind()

Returns a new function with a permanently configured `this` value.

```javascript
const boundGreet = greet.bind(user, "Bengaluru");

boundGreet();
```

### Comparison

| Method | Behavior |
|---|---|
| `call()` | Executes immediately with individual arguments. |
| `apply()` | Executes immediately with arguments in an array-like object. |
| `bind()` | Returns a new function with bound `this`. |

Arrow functions cannot have their `this` changed using `call()`, `apply()`, or `bind()`.

### 8.6 this in Constructors and Classes

```javascript
class User {

    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log(this.name);
    }
}

const user = new User("John");

user.greet();
```

When a constructor is called with `new`, `this` refers to the newly created object.

---

## 9. Prototype and Inheritance

JavaScript uses prototype-based inheritance.

Every ordinary JavaScript object has an internal prototype reference, accessible through standard APIs such as `Object.getPrototypeOf()`.

When a property is not found directly on an object, JavaScript searches its prototype chain.

### Prototype Example

```javascript
const user = {
    greet() {
        console.log("Hello");
    }
};

const employee = Object.create(user);

employee.name = "John";

employee.greet(); // Hello
```

Explanation:

- `employee` is created with `user` as its prototype.
- `employee` does not have its own `greet()` method.
- JavaScript searches its prototype.
- It finds and executes `user.greet()`.

### Prototype Chain

```text
employee Object
      |
      v
user Object
      |
      v
Object.prototype
      |
      v
null
```

### Constructor Functions

Before ES6 classes, constructor functions were commonly used to create objects with shared methods.

```javascript
function User(name) {
    this.name = name;
}

User.prototype.greet = function () {
    console.log("Hello " + this.name);
};

const user1 = new User("John");

user1.greet();
```

The `greet()` method is shared through the prototype instead of being created separately for every instance.

### ES6 Classes

ES6 introduced class syntax as a cleaner way to work with JavaScript's prototype-based inheritance.

```javascript
class User {

    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log("Hello " + this.name);
    }
}

class Employee extends User {

    constructor(name, department) {
        super(name);
        this.department = department;
    }

    showDepartment() {
        console.log(this.department);
    }
}

const employee = new Employee(
    "John",
    "Engineering"
);

employee.greet();
employee.showDepartment();
```

### Important Concepts

| Concept | Description |
|---|---|
| `prototype` | Property of constructor functions used as the prototype for instances created with `new`. |
| `__proto__` | Legacy accessor for an object's internal prototype. |
| `Object.getPrototypeOf()` | Returns an object's prototype. |
| `Object.create()` | Creates an object with a specified prototype. |
| `extends` | Establishes class inheritance. |
| `super` | Calls the parent constructor or accesses parent methods. |

### Important Interview Point

JavaScript classes do not introduce a classical inheritance model internally. They provide syntax over JavaScript's prototype-based inheritance system.

---

## 10. Event Bubbling and Capturing

JavaScript DOM events propagate through the DOM tree.

Event propagation has three phases:

1. Capturing phase.
2. Target phase.
3. Bubbling phase.

Consider this HTML:

```html
<div id="parent">
    <button id="child">Click Me</button>
</div>
```

### 10.1 Event Capturing

During capturing, the event travels from the outermost relevant ancestor toward the target element.

```javascript
document.getElementById("parent")
    .addEventListener(
        "click",
        () => console.log("Parent Capturing"),
        true
    );
```

The third argument `true` enables capture mode.

### 10.2 Event Bubbling

During bubbling, the event travels from the target element toward its ancestors.

```javascript
document.getElementById("parent")
    .addEventListener(
        "click",
        () => console.log("Parent Bubbling")
    );
```

Bubbling is the default behavior for many common DOM events.

### Complete Example

```javascript
const parent = document.getElementById("parent");
const child = document.getElementById("child");

parent.addEventListener(
    "click",
    () => console.log("Parent Capturing"),
    true
);

child.addEventListener(
    "click",
    () => console.log("Child")
);

parent.addEventListener(
    "click",
    () => console.log("Parent Bubbling")
);
```

Clicking the button typically produces:

```text
Parent Capturing
Child
Parent Bubbling
```

### stopPropagation()

Stops the event from propagating further through the DOM.

```javascript
child.addEventListener("click", (event) => {

    event.stopPropagation();

    console.log("Child clicked");
});
```

### stopImmediatePropagation()

Stops propagation and prevents other listeners on the same element from being invoked after the current listener.

### preventDefault()

Prevents the browser's default action for an event, if that event is cancelable.

```javascript
document.querySelector("a").addEventListener(
    "click",
    (event) => {
        event.preventDefault();
    }
);
```

### Bubbling vs Capturing

| Feature | Capturing | Bubbling |
|---|---|---|
| Direction | Parent to child | Child to parent |
| Execution | Before target phase | After target phase |
| Listener configuration | Capture option set to true | Default capture option is false |
| Common usage | Specialized event handling | Event delegation |

Not every DOM event bubbles. Always check the event's behavior when designing event handlers.

---

## 11. Event Delegation

Event delegation is a technique where a single event listener is attached to a parent element to handle events from multiple child elements.

It works because many DOM events bubble from child elements to their ancestors.

### Without Event Delegation

```javascript
const buttons = document.querySelectorAll(".item");

buttons.forEach(button => {

    button.addEventListener("click", () => {
        console.log(button.textContent);
    });

});
```

Every button receives an individual event listener.

### With Event Delegation

```javascript
document.getElementById("list")
    .addEventListener("click", (event) => {

        if (event.target.matches(".item")) {
            console.log(event.target.textContent);
        }

    });
```

HTML:

```html
<ul id="list">
    <li class="item">Java</li>
    <li class="item">JavaScript</li>
    <li class="item">Spring Boot</li>
</ul>
```

One listener handles events from multiple list items.

### Why Use Event Delegation?

1. Reduces the number of event listeners.
2. Improves event handling for large lists.
3. Handles dynamically added elements.
4. Simplifies event management.
5. Reduces repeated listener registration.

### event.target vs event.currentTarget

| Property | Meaning |
|---|---|
| `event.target` | The element where the event originated. |
| `event.currentTarget` | The element whose listener is currently executing. |

Example:

```javascript
document.getElementById("list")
    .addEventListener("click", (event) => {

        console.log(event.target);
        console.log(event.currentTarget);

    });
```

**Important:** If the clickable content contains nested elements, `event.target` may be a child such as an icon or span. Use `closest()` to locate the intended parent element.

```javascript
document.getElementById("list")
    .addEventListener("click", (event) => {

        const item = event.target.closest(".item");

        if (item) {
            console.log(item.textContent);
        }

    });
```

---

## 12. Promises

A Promise is a JavaScript object that represents the eventual completion or failure of an asynchronous operation.

Promises help manage asynchronous operations without deeply nested callbacks.

### Promise States

A Promise has three states:

1. Pending.
2. Fulfilled.
3. Rejected.

```text
        Pending
        /     \
       /       \
      v         v
 Fulfilled   Rejected
```

A settled Promise cannot transition to another state.

### Creating a Promise

```javascript
const promise = new Promise((resolve, reject) => {

    const success = true;

    if (success) {
        resolve("Operation successful");
    } else {
        reject("Operation failed");
    }

});
```

### Consuming a Promise

```javascript
promise
    .then(result => {
        console.log(result);
    })
    .catch(error => {
        console.error(error);
    })
    .finally(() => {
        console.log("Operation completed");
    });
```

### Promise Methods

| Method | Purpose |
|---|---|
| `then()` | Handles fulfillment and returns a new Promise. |
| `catch()` | Handles rejection and returns a new Promise. |
| `finally()` | Executes after settlement, regardless of outcome. |
| `Promise.all()` | Fulfills when all inputs fulfill; rejects when an input rejects. |
| `Promise.allSettled()` | Waits for every input to settle. |
| `Promise.race()` | Settles with the first input that settles. |
| `Promise.any()` | Fulfills with the first fulfilled input; rejects if all inputs reject. |
| `Promise.resolve()` | Creates a fulfilled Promise or adopts the given value's Promise state. |
| `Promise.reject()` | Creates a rejected Promise. |

### Promise.all()

Runs multiple asynchronous operations concurrently and waits for all to fulfill.

```javascript
const userPromise = fetch("/api/users");
const orderPromise = fetch("/api/orders");

Promise.all([
    userPromise,
    orderPromise
])
.then(([users, orders]) => {
    console.log(users);
    console.log(orders);
})
.catch(error => {
    console.error(error);
});
```

If one Promise rejects, `Promise.all()` rejects immediately with that rejection reason. Other operations are not automatically cancelled.

### Promise.allSettled()

Useful when every operation should be evaluated regardless of individual failures.

```javascript
Promise.allSettled([
    fetch("/api/users"),
    fetch("/api/orders"),
    fetch("/api/payments")
])
.then(results => {

    results.forEach(result => {
        console.log(result.status);
    });

});
```

### Promise.race()

Returns a Promise that settles according to the first input Promise to settle.

```javascript
Promise.race([
    fetch("/api/data"),
    new Promise((_, reject) =>
        setTimeout(
            () => reject(new Error("Timeout")),
            5000
        )
    )
])
.then(response => console.log(response))
.catch(error => console.error(error));
```

Note that racing against a timeout does not automatically cancel the original request.

### Promise.any()

Returns the first fulfilled result.

```javascript
Promise.any([
    fetch("/server-1"),
    fetch("/server-2"),
    fetch("/server-3")
])
.then(response => console.log(response))
.catch(error => console.error(error));
```

If every input rejects, it rejects with an `AggregateError`.

### Promise Chaining

```javascript
fetch("/api/users")
    .then(response => {

        if (!response.ok) {
            throw new Error("Request failed");
        }

        return response.json();
    })
    .then(users => {
        console.log(users);
        return users.length;
    })
    .then(count => {
        console.log("Total users:", count);
    })
    .catch(error => {
        console.error(error);
    });
```

Each `then()` returns a new Promise, allowing asynchronous operations to be chained.

---

## 13. async/await

`async` and `await` provide a cleaner syntax for working with Promises.

They make asynchronous code easier to read and maintain.

### async Function

An `async` function always returns a Promise.

```javascript
async function getData() {

    return "Hello";
}

getData().then(result => {
    console.log(result);
});
```

The returned value is automatically wrapped in a fulfilled Promise.

### await Keyword

`await` pauses the execution of the surrounding async function until the Promise settles.

It does not block the JavaScript main thread.

```javascript
async function getUsers() {

    const response = await fetch("/api/users");

    const users = await response.json();

    console.log(users);
}

getUsers();
```

### Error Handling with try/catch

```javascript
async function getUsers() {

    try {

        const response = await fetch("/api/users");

        if (!response.ok) {
            throw new Error("Failed to fetch users");
        }

        const users = await response.json();

        return users;

    } catch (error) {

        console.error(error);

        throw error;
    }
}
```

### Sequential vs Parallel Execution

#### Sequential Execution

```javascript
async function loadData() {

    const users = await fetch("/api/users");

    const orders = await fetch("/api/orders");

    return {
        users,
        orders
    };
}
```

The second request starts only after the first `await` completes.

#### Parallel Execution

```javascript
async function loadData() {

    const [users, orders] = await Promise.all([
        fetch("/api/users"),
        fetch("/api/orders")
    ]);

    return {
        users,
        orders
    };
}
```

Both requests start without waiting for each other.

### When to Use Promise.all()

Use `Promise.all()` when:

- Operations are independent.
- All results are required.
- Failure of any operation should fail the combined operation.

Use sequential `await` when:

- One operation depends on the previous result.
- Operations must execute in order.

Use `Promise.allSettled()` when:

- All operations should finish.
- Individual failures should not prevent collecting other results.

### Important Interview Point

`await` does not make JavaScript multithreaded. It provides a convenient way to suspend an async function while the underlying asynchronous operation completes.

---

## 14. Event Loop

The event loop is the mechanism that coordinates synchronous execution and asynchronous callbacks in JavaScript.

JavaScript generally executes application code on a single main thread, while the runtime can perform certain operations through browser APIs, Node.js APIs, or underlying system facilities.

### Main Components

1. Call Stack.
2. Heap.
3. Runtime APIs.
4. Task queues.
5. Microtask queue.
6. Event Loop.

### How the Event Loop Works

1. Synchronous code executes on the call stack.
2. Asynchronous operations are handled by the runtime.
3. When an asynchronous operation completes, its callback is scheduled.
4. Promise reactions and other microtasks are placed in the microtask queue.
5. Timer and many event callbacks are scheduled as tasks.
6. When the call stack is empty, the event loop processes queued work according to the runtime's scheduling rules.

In browsers, microtasks are generally processed after the current task completes and before the browser proceeds to the next task. The browser may then perform rendering at an appropriate rendering opportunity.

### Event Loop Diagram

```text
             JavaScript Code
                    |
                    v
               Call Stack
                    |
                    v
             Runtime APIs
                    |
          +---------+---------+
          |                   |
          v                   v
    Microtask Queue       Task Queue
    (Promise callbacks)   (Timers, events)
          |                   |
          +---------+---------+
                    |
                    v
                Event Loop
                    |
                    v
              Call Stack
```

### Example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

Output:

```text
Start
End
Promise
Timeout
```

Explanation:

1. `"Start"` executes synchronously.
2. `setTimeout()` schedules a timer callback.
3. The Promise callback is queued as a microtask.
4. `"End"` executes synchronously.
5. The microtask executes.
6. The timer callback executes in a later task.

A zero-millisecond timer does not mean immediate execution. It means the callback becomes eligible to run after the timer delay and when the runtime can schedule it.

---

## 15. Microtask and Macrotask Queues

JavaScript runtimes schedule asynchronous callbacks using different queues and scheduling mechanisms.

A useful distinction is between microtasks and tasks, commonly called macrotasks.

### Microtasks

Microtasks are high-priority queued callbacks processed at microtask checkpoints.

Common examples:

- Promise `.then()`, `.catch()`, and `.finally()` callbacks.
- `queueMicrotask()`.
- MutationObserver callbacks in browsers.

### Macrotasks / Tasks

Tasks represent scheduled units of work handled by the runtime.

Common examples:

- `setTimeout()`.
- `setInterval()`.
- DOM events.
- Message events.
- Some I/O callbacks, depending on the runtime.

The exact task sources and scheduling behavior differ between browsers and Node.js.

### Example

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

queueMicrotask(() => {
    console.log("D");
});

console.log("E");
```

Output:

```text
A
E
C
D
B
```

Explanation:

1. `A` executes synchronously.
2. Timer callback is scheduled as a task.
3. Promise callback is queued as a microtask.
4. `queueMicrotask()` queues another microtask.
5. `E` executes synchronously.
6. Microtasks execute in FIFO order: `C`, then `D`.
7. Timer callback executes later: `B`.

### Comparison

| Feature | Microtask | Macrotask / Task |
|---|---|---|
| Priority | Processed at microtask checkpoints before the next task | Runs as a scheduled task |
| Examples | Promise callbacks, `queueMicrotask()` | Timers, DOM events |
| Execution | After the current stack completes | When selected by the event loop |
| Queue behavior | Drained until empty at a microtask checkpoint | One task is selected at a time |
| Common use | Promise continuation | Timer and event callbacks |

### Microtask Starvation

If microtasks continuously schedule more microtasks, the event loop may not get an opportunity to process other tasks or perform rendering.

Example:

```javascript
function repeat() {

    queueMicrotask(repeat);
}

repeat();
```

This can prevent timers and other tasks from getting an opportunity to execute.

---

## 16. Debouncing and Throttling

Debouncing and throttling are techniques used to control how frequently a function executes in response to repeated events.

They are commonly used for:

- Search inputs.
- Window resizing.
- Scroll events.
- Mouse movement.
- API calls.
- Auto-save functionality.

### 16.1 Debouncing

Debouncing delays function execution until a specified period has passed without another event.

If a new event occurs before the timer expires, the previous timer is cancelled and restarted.

Example: Search suggestions.

When a user types quickly, the API should execute after the user stops typing for a short period.

```javascript
function debounce(callback, delay) {

    let timer;

    return function (...args) {

        clearTimeout(timer);

        timer = setTimeout(() => {
            callback.apply(this, args);
        }, delay);

    };
}
```

Usage:

```javascript
const searchInput = document.getElementById("search");

const search = debounce((event) => {

    console.log("Searching:", event.target.value);

}, 500);

searchInput.addEventListener("input", search);
```

The search function executes after 500 milliseconds of inactivity.

### 16.2 Throttling

Throttling ensures that a function executes at most once within a specified time interval.

Example: Scroll tracking.

```javascript
function throttle(callback, delay) {

    let lastExecution = 0;

    return function (...args) {

        const now = Date.now();

        if (now - lastExecution >= delay) {

            lastExecution = now;

            callback.apply(this, args);
        }
    };
}
```

Usage:

```javascript
window.addEventListener(
    "scroll",
    throttle(() => {
        console.log("Scroll event");
    }, 500)
);
```

### Debouncing vs Throttling

| Feature | Debouncing | Throttling |
|---|---|---|
| Execution | After events stop for a delay | At most once per interval |
| Repeated events | Restarts the timer | Limits execution frequency |
| Best use case | Search input | Scroll and resize events |
| API calls | After user stops typing | Periodic updates during continuous activity |
| Main objective | Avoid unnecessary repeated execution | Control execution rate |

### Real-World Examples

| Scenario | Technique |
|---|---|
| Search suggestions | Debouncing |
| Form validation while typing | Debouncing |
| Auto-save after inactivity | Debouncing |
| Scroll position tracking | Throttling |
| Window resize handling | Throttling or debouncing, depending on requirements |
| Mouse movement tracking | Throttling |

---

## 17. Shallow Copy vs Deep Copy

Copying an object in JavaScript can be shallow or deep.

The difference is how nested objects and arrays are handled.

### 17.1 Shallow Copy

A shallow copy creates a new top-level object but copies references to nested objects.

Example:

```javascript
const original = {
    name: "John",
    address: {
        city: "Bengaluru"
    }
};

const copy = { ...original };

copy.name = "David";

copy.address.city = "Patna";

console.log(original.name); // John

console.log(original.address.city); // Patna
```

Explanation:

- `copy` is a new object.
- `name` is a primitive property and is copied by value.
- `address` is a reference to the same nested object.
- Modifying `copy.address.city` also affects the original.

### Common Shallow Copy Methods

```javascript
const copy1 = { ...original };

const copy2 = Object.assign({}, original);

const arrayCopy = [...originalArray];

const anotherArrayCopy = originalArray.slice();
```

### 17.2 Deep Copy

A deep copy creates a separate copy of nested objects and arrays.

Changes to the copied nested data do not affect the original.

```javascript
const original = {
    name: "John",
    address: {
        city: "Bengaluru"
    }
};

const copy = structuredClone(original);

copy.address.city = "Patna";

console.log(original.address.city); // Bengaluru

console.log(copy.address.city); // Patna
```

### structuredClone()

`structuredClone()` is a built-in JavaScript API for deep cloning supported structured-cloneable values.

It supports many built-in types, including:

- Objects.
- Arrays.
- Date.
- Map.
- Set.
- Typed arrays.
- Circular references.

It does not clone every JavaScript value. Functions and certain other values cannot be structured-cloned.

### JSON Deep Copy Technique

```javascript
const copy = JSON.parse(
    JSON.stringify(original)
);
```

Limitations:

- Functions are lost.
- `undefined` properties are omitted in objects.
- Special values such as `Date`, `Map`, and `Set` are not preserved as their original types.
- Circular references cause an error.
- `BigInt` is not supported by default.

### Comparison

| Feature | Shallow Copy | Deep Copy |
|---|---|---|
| Top-level object | New object | New object |
| Nested objects | References are shared | Nested structures are copied |
| Memory usage | Usually lower | Usually higher |
| Performance | Usually faster | Usually slower |
| Nested mutation | Can affect original | Does not affect original for copied data |
| Examples | Spread, `Object.assign()` | `structuredClone()` |

### Important Interview Point

A shallow copy does not duplicate nested object references. It only creates a new outer container.

---

## 18. Immutability

Immutability means that an existing value or data structure is not modified after creation.

Instead of changing existing data, a new object or array is created with the required changes.

It is particularly important in React and Redux because predictable state updates make rendering and debugging easier.

### Mutable Example

```javascript
const user = {
    name: "John",
    age: 25
};

user.age = 30;
```

The existing object is modified.

### Immutable Update

```javascript
const user = {
    name: "John",
    age: 25
};

const updatedUser = {
    ...user,
    age: 30
};
```

The original object remains unchanged.

### Immutable Array Operations

Instead of:

```javascript
const numbers = [1, 2, 3];

numbers.push(4);
```

Use:

```javascript
const numbers = [1, 2, 3];

const updatedNumbers = [
    ...numbers,
    4
];
```

### Common Immutable Operations

| Mutable Operation | Immutable Alternative |
|---|---|
| `push()` | `[...array, value]` |
| `pop()` | `array.slice(0, -1)` |
| `splice()` | `toSpliced()` or suitable `slice()` and spread operations |
| `sort()` | `toSorted()` or `[...array].sort()` |
| `reverse()` | `toReversed()` or `[...array].reverse()` |
| Direct object assignment | Object spread |
| Direct property deletion | Object rest destructuring |

### Object.freeze()

`Object.freeze()` prevents changes to an object's own properties.

```javascript
const user = Object.freeze({
    name: "John",
    age: 25
});

user.age = 30;

console.log(user.age); // 25
```

Important:

- `Object.freeze()` is shallow.
- Nested objects are not automatically frozen.
- In strict mode, attempts to modify frozen properties may throw a TypeError.

### Deep Immutability

For nested objects, shallow freezing is insufficient.

```javascript
const user = Object.freeze({
    name: "John",
    address: {
        city: "Bengaluru"
    }
});

user.address.city = "Patna";

console.log(user.address.city); // Patna
```

A deep-freeze utility or an immutable data library may be needed when nested immutability is required.

### Benefits of Immutability

1. Predictable state management.
2. Easier debugging.
3. Reduced accidental side effects.
4. Easier change detection.
5. Safer state sharing.
6. Better support for functional programming.
7. Easier testing.

### Immutability in React

Incorrect approach:

```javascript
const [user, setUser] = useState({
    name: "John",
    age: 25
});

user.age = 30;

setUser(user);
```

This mutates the existing state object and passes the same reference back to React.

Correct approach:

```javascript
setUser(previousUser => ({
    ...previousUser,
    age: 30
}));
```

For nested state:

```javascript
setUser(previousUser => ({
    ...previousUser,
    address: {
        ...previousUser.address,
        city: "Patna"
    }
}));
```

---

## 19. ES6+ Features

ECMAScript 2015 (ES6) introduced major improvements to JavaScript.

Subsequent ECMAScript versions added additional features.

### 19.1 let and const

Block-scoped variable declarations.

```javascript
let age = 25;

const company = "BT";
```

### 19.2 Arrow Functions

Shorter function syntax with lexical `this`.

```javascript
const add = (a, b) => a + b;

console.log(add(10, 20));
```

### 19.3 Template Literals

Support string interpolation and multiline strings.

```javascript
const name = "John";

const message = `Hello ${name}`;

console.log(message);
```

### 19.4 Destructuring

Extracts values from objects and arrays.

Object destructuring:

```javascript
const user = {
    name: "John",
    age: 25
};

const { name, age } = user;
```

Array destructuring:

```javascript
const numbers = [10, 20, 30];

const [first, second] = numbers;
```

### 19.5 Default Parameters

```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}`);
}

greet();
```

Output:

```text
Hello Guest
```

### 19.6 Rest Parameters

Collect multiple arguments into an array.

```javascript
function sum(...numbers) {

    return numbers.reduce(
        (total, number) => total + number,
        0
    );
}

console.log(sum(10, 20, 30));
```

### 19.7 Spread Operator

Expands iterable values or enumerable object properties.

```javascript
const first = [1, 2];

const second = [...first, 3, 4];

console.log(second);
```

Object example:

```javascript
const user = {
    name: "John"
};

const updatedUser = {
    ...user,
    age: 25
};
```

### 19.8 Classes

Provides cleaner syntax for constructor functions and prototype-based inheritance.

```javascript
class Employee {

    constructor(name) {
        this.name = name;
    }

    display() {
        console.log(this.name);
    }
}
```

### 19.9 Modules

JavaScript supports importing and exporting functionality between modules.

Export:

```javascript
export function add(a, b) {
    return a + b;
}
```

Import:

```javascript
import { add } from "./calculator.js";

console.log(add(10, 20));
```

Default export:

```javascript
export default class UserService {

}
```

Import:

```javascript
import UserService from "./UserService.js";
```

### 19.10 Promises

Introduced in ES2015 to improve asynchronous programming.

```javascript
const promise = Promise.resolve("Success");

promise.then(console.log);
```

### 19.11 Map

A collection of key-value pairs where keys can be values of any type.

```javascript
const map = new Map();

map.set("name", "John");
map.set(1, "Employee ID");

console.log(map.get("name"));
```

### 19.12 Set

Stores unique values.

```javascript
const numbers = new Set([1, 2, 2, 3]);

console.log(numbers); // Set {1, 2, 3}
```

### 19.13 Optional Chaining

Allows safe access to nested properties.

```javascript
const user = {
    address: {
        city: "Bengaluru"
    }
};

console.log(user.address?.city);
console.log(user.profile?.email);
```

If an optional-chain segment is `null` or `undefined`, the expression short-circuits to `undefined`.

### 19.14 Nullish Coalescing

Uses a fallback value only when the left-hand side is `null` or `undefined`.

```javascript
const username = null;

const result = username ?? "Guest";

console.log(result);
```

Output:

```text
Guest
```

Difference between `||` and `??`:

```javascript
console.log(0 || 100); // 100

console.log(0 ?? 100); // 0
```

`||` uses the fallback for any falsy value, while `??` uses it only for `null` and `undefined`.

### 19.15 for...of

Iterates over iterable values.

```javascript
const numbers = [10, 20, 30];

for (const number of numbers) {
    console.log(number);
}
```

### 19.16 for...in

Iterates over enumerable property keys.

```javascript
const user = {
    name: "John",
    age: 25
};

for (const key in user) {
    console.log(key, user[key]);
}
```

Use `for...of` for iterable values and `for...in` when iterating over enumerable object keys. For objects, `Object.keys()`, `Object.values()`, and `Object.entries()` are often clearer.

### 19.17 Array Methods

Modern JavaScript provides useful array methods.

```javascript
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);

const even = numbers.filter(n => n % 2 === 0);

const total = numbers.reduce(
    (sum, n) => sum + n,
    0
);

const found = numbers.find(n => n > 3);

const exists = numbers.some(n => n > 4);

const allPositive = numbers.every(n => n > 0);
```

| Method | Purpose |
|---|---|
| `map()` | Transforms each element. |
| `filter()` | Returns elements matching a condition. |
| `reduce()` | Accumulates values into a single result. |
| `find()` | Returns the first matching element. |
| `findIndex()` | Returns the index of the first matching element. |
| `some()` | Checks whether at least one element matches. |
| `every()` | Checks whether all elements match. |
| `includes()` | Checks whether an array contains a value. |
| `flat()` | Flattens nested arrays. |
| `flatMap()` | Maps and flattens one level. |

### 19.18 Object Enhancements

Property shorthand:

```javascript
const name = "John";
const age = 25;

const user = {
    name,
    age
};
```

Computed property names:

```javascript
const property = "email";

const user = {
    [property]: "john@example.com"
};
```

### 19.19 Symbol

A Symbol creates a unique primitive value, commonly used as an object property key.

```javascript
const id = Symbol("id");

const user = {
    [id]: 101,
    name: "John"
};
```

### 19.20 BigInt

BigInt represents integers larger than the safe integer range of the Number type.

```javascript
const bigNumber = 123456789012345678901234567890n;

console.log(bigNumber);
```

BigInt and Number cannot generally be mixed directly in arithmetic operations.

### 19.21 Generators

Generator functions can pause and resume execution using `yield`.

```javascript
function* generateNumbers() {

    yield 1;
    yield 2;
    yield 3;
}

const generator = generateNumbers();

console.log(generator.next());
console.log(generator.next());
```

### 19.22 Async Iteration

JavaScript supports asynchronous iteration using `for await...of`.

```javascript
async function processItems(asyncItems) {

    for await (const item of asyncItems) {
        console.log(item);
    }
}
```

### 19.23 Dynamic Import

Modules can be loaded dynamically when needed.

```javascript
async function loadModule() {

    const module = await import("./calculator.js");

    console.log(module.add(10, 20));
}
```

This is useful for lazy loading and reducing initial application bundle size.

### 19.24 Newer Array Methods

Modern JavaScript includes non-mutating array methods:

```javascript
const numbers = [3, 1, 2];

const sorted = numbers.toSorted();

const reversed = numbers.toReversed();

const updated = numbers.toSpliced(1, 1, 10);

console.log(numbers); // Original array remains unchanged
```

These methods are useful when working with immutable state.

### Important ES6+ Feature Summary

| Feature | Purpose |
|---|---|
| `let` and `const` | Block-scoped variables |
| Arrow functions | Concise functions and lexical `this` |
| Template literals | String interpolation |
| Destructuring | Extract values from objects and arrays |
| Spread operator | Expand iterable or object properties |
| Rest parameters | Collect function arguments |
| Default parameters | Provide default argument values |
| Classes | Constructor and inheritance syntax |
| Modules | Organize code with import/export |
| Promises | Asynchronous programming |
| Map | Key-value collection |
| Set | Unique values |
| Symbol | Unique primitive identifiers |
| BigInt | Large integer values |
| Optional chaining | Safe nested property access |
| Nullish coalescing | Fallback for null/undefined |
| Generators | Pausable function execution |
| Dynamic import | Load modules on demand |
| Async iteration | Iterate over asynchronous data |
| `toSorted()` | Non-mutating array sorting |
| `structuredClone()` | Deep cloning supported values |

---

## 20. Practical JavaScript Example: Fetching Backend API Data

In frontend applications, JavaScript frequently communicates with Spring Boot REST APIs.

Example:

```javascript
async function loadUsers() {

    try {

        const response = await fetch(
            "http://localhost:8080/api/users"
        );

        if (!response.ok) {
            throw new Error(
                `HTTP Error: ${response.status}`
            );
        }

        const users = await response.json();

        users.forEach(user => {

            console.log({
                id: user.id,
                name: user.name,
                email: user.email
            });

        });

    } catch (error) {

        console.error(
            "Unable to load users:",
            error.message
        );

    }
}

loadUsers();
```

### Execution Flow

```text
Frontend JavaScript
        |
        v
fetch() API
        |
        v
HTTP Request
        |
        v
Spring Boot REST Controller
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
HTTP Response
        |
        v
Promise Fulfilled
        |
        v
response.json()
        |
        v
Update UI
```

Important points:

- `fetch()` returns a Promise.
- `await` waits for the response Promise.
- `response.json()` also returns a Promise.
- HTTP error responses such as 404 and 500 do not automatically reject the `fetch()` Promise.
- Check `response.ok` to handle unsuccessful HTTP status codes.
- Network failures generally reject the Promise.

---

## 21. Common JavaScript Interview Questions

### Q1. Is JavaScript single-threaded?

JavaScript execution on the main thread is generally single-threaded. However, the runtime provides asynchronous APIs and mechanisms such as Web Workers and Node.js worker threads for parallel work.

### Q2. What is an execution context?

An execution context is the environment in which JavaScript code executes. It contains the information required to execute code, including lexical environments and the `this` binding.

### Q3. What is the call stack?

The call stack is a LIFO structure that tracks function execution. When a function is called, its execution context is pushed onto the stack and removed when execution completes.

### Q4. What is hoisting?

Hoisting describes how declaration bindings are created before code execution in a scope. `var` is initialized with `undefined`, while `let` and `const` remain uninitialized until their declarations execute.

### Q5. What is the Temporal Dead Zone?

The Temporal Dead Zone is the period between entering a scope and initializing a `let` or `const` declaration. Accessing the variable during this period throws a ReferenceError.

### Q6. What is a closure?

A closure is a function together with access to its surrounding lexical environment. It allows a function to retain access to outer variables even after the outer function has returned.

### Q7. What is lexical scope?

Lexical scope means variable accessibility is determined by where code is defined in the source, rather than where a function is invoked.

### Q8. What is the difference between var, let, and const?

`var` is function-scoped and can be redeclared. `let` and `const` are block-scoped. `let` allows reassignment, while `const` does not allow reassignment of its binding.

### Q9. Does const make an object immutable?

No. `const` prevents reassignment of the variable binding, but properties of the referenced object can still be modified unless the object is separately protected.

### Q10. What is the difference between regular functions and arrow functions?

Arrow functions have lexical `this` and do not have their own `arguments` binding. Regular functions determine `this` based on how they are called and can be used as constructors.

### Q11. What is prototype-based inheritance?

It is JavaScript's inheritance mechanism where objects can inherit properties and methods from other objects through their prototype chain.

### Q12. What is the difference between call, apply, and bind?

`call()` invokes a function with individual arguments. `apply()` invokes it with arguments in an array-like object. `bind()` returns a new function with a configured `this` value.

### Q13. What is event bubbling?

Event bubbling is the propagation of an event from the target element toward its ancestors.

### Q14. What is event capturing?

Event capturing is the propagation of an event from outer ancestors toward the target element.

### Q15. What is event delegation?

Event delegation attaches a single event listener to a parent element and handles events from its children using event bubbling.

### Q16. What is a Promise?

A Promise represents the eventual result of an asynchronous operation. It can be pending, fulfilled, or rejected.

### Q17. What is the difference between Promise.all and Promise.allSettled?

`Promise.all()` rejects when an input rejects and otherwise returns all fulfilled results. `Promise.allSettled()` waits for every input to settle and returns the status and outcome of each.

### Q18. What is the difference between Promise.race and Promise.any?

`Promise.race()` settles with the first input to settle, whether fulfilled or rejected. `Promise.any()` fulfills with the first fulfilled input and rejects only when all inputs reject.

### Q19. What is async/await?

It is syntax for working with Promises. An async function returns a Promise, and `await` suspends the surrounding async function until the awaited Promise settles.

### Q20. Does await block the main thread?

No. It suspends the execution of the surrounding async function without blocking the JavaScript main thread.

### Q21. What is the event loop?

The event loop coordinates execution between the call stack and scheduled asynchronous work. It allows JavaScript to process asynchronous callbacks when the call stack is available.

### Q22. What is the difference between microtasks and macrotasks?

Microtasks include Promise callbacks and `queueMicrotask()`. Tasks include timer callbacks and many event callbacks. In browsers, microtasks are processed at checkpoints before the next task is selected.

### Q23. Why does Promise.then execute before setTimeout?

Promise callbacks are queued as microtasks, whereas timer callbacks are scheduled as tasks. After the current synchronous execution finishes, microtasks are processed before the next task.

### Q24. What is debouncing?

Debouncing delays function execution until a specified period of inactivity has passed. It is useful for search suggestions and input validation.

### Q25. What is throttling?

Throttling limits how frequently a function can execute during continuous events. It is useful for scroll tracking and mouse movement.

### Q26. What is the difference between shallow copy and deep copy?

A shallow copy creates a new top-level object but shares references to nested objects. A deep copy duplicates supported nested structures so modifications do not affect the original.

### Q27. What is immutability?

Immutability means existing data is not modified. Instead, new objects or arrays are created when updates are needed.

### Q28. What is the difference between == and ===?

`==` performs type coercion when comparing values, while `===` compares without coercing types.

```javascript
console.log(5 == "5");  // true

console.log(5 === "5"); // false
```

Prefer `===` in most application code.

### Q29. What is the difference between null and undefined?

`undefined` usually indicates that a value has not been assigned or is absent. `null` is an explicitly assigned value representing the absence of an object or value.

### Q30. What is the difference between map() and forEach()?

`map()` creates and returns a new array containing transformed values. `forEach()` executes a callback for each element and returns `undefined`.

---

## 22. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| Execution Context | Environment where JavaScript executes code |
| Global Context | Created for the global script environment |
| Function Context | Created when a function is invoked |
| Call Stack | LIFO function execution structure |
| Hoisting | Declaration bindings are created before execution |
| `var` | Function-scoped |
| `let` | Block-scoped and reassignable |
| `const` | Block-scoped and non-reassignable |
| TDZ | Period before let/const initialization |
| Scope | Determines variable accessibility |
| Closure | Function retains access to outer lexical variables |
| Lexical Environment | Stores bindings and outer environment reference |
| `this` | Determined by invocation context, except lexical arrow-function behavior |
| `call()` | Immediate invocation with explicit `this` |
| `apply()` | Immediate invocation with array-like arguments |
| `bind()` | Returns a function with bound `this` |
| Prototype | Object used for inherited property lookup |
| `extends` | Class inheritance syntax |
| Event Capturing | Parent to target |
| Event Bubbling | Target to parent |
| Event Delegation | Parent listener handles child events |
| Promise | Represents an asynchronous result |
| `async` | Declares an async function returning a Promise |
| `await` | Suspends an async function until settlement |
| Event Loop | Coordinates synchronous and asynchronous execution |
| Microtask | Promise callbacks and `queueMicrotask()` |
| Task | Timer and event callbacks |
| Debouncing | Executes after inactivity |
| Throttling | Limits execution frequency |
| Shallow Copy | Copies top-level properties, shares nested references |
| Deep Copy | Copies supported nested structures |
| Immutability | Avoids modifying existing data |
| Spread Operator | Expands iterable values or object properties |
| Destructuring | Extracts object or array values |
| Optional Chaining | Safely accesses nested properties |
| Nullish Coalescing | Fallback for null or undefined |
| Map | Key-value collection |
| Set | Collection of unique values |
| Modules | Import and export reusable code |

### Final Interview Takeaway

For a Java Full Stack Developer working with React and Spring Boot, JavaScript fundamentals are essential for understanding frontend execution, asynchronous API communication, state management, and browser event handling.

The most important interview topics to master are:

1. Execution context, call stack, and hoisting.
2. Scope, lexical environments, and closures.
3. `var`, `let`, `const`, and the Temporal Dead Zone.
4. `this`, prototypes, and inheritance.
5. Event bubbling, capturing, and delegation.
6. Promises, async/await, and the event loop.
7. Microtask and task scheduling.
8. Debouncing and throttling.
9. Shallow copy, deep copy, and immutability.
10. ES6+ features and modern JavaScript syntax.


# 5.2 TypeScript

## 1. Introduction to TypeScript

TypeScript is a strongly typed programming language built on top of JavaScript and developed by Microsoft.

It extends JavaScript by adding static type checking, interfaces, generics, type aliases, and other type-system features.

TypeScript code is compiled or transpiled into JavaScript before execution.

### Key Characteristics

1. Superset of JavaScript.
2. Supports static type checking.
3. Supports type annotations and inference.
4. Supports interfaces and type aliases.
5. Supports generics and reusable types.
6. Supports object-oriented programming.
7. Supports modern JavaScript features.
8. Detects many errors during development.
9. Improves code maintainability and readability.
10. Provides excellent IDE support and autocomplete.

### JavaScript vs TypeScript

| Feature | JavaScript | TypeScript |
|---|---|---|
| Typing | Dynamically typed | Static type checking |
| Compilation | Executes directly in supported runtimes | Requires transpilation for JavaScript execution |
| Type annotations | Not supported natively | Supported |
| Interfaces | Not supported as a type-system feature | Supported |
| Generics | Not supported as a type-system feature | Supported |
| Error detection | Many errors appear at runtime | Many type errors detected during development |
| IDE support | Good | Enhanced autocomplete and type checking |
| Learning curve | Easier initially | Requires understanding of types |
| File extension | `.js` | `.ts` |
| React components | `.jsx` | `.tsx` |

### TypeScript Compilation Flow

```text
TypeScript Source Code
        |
        v
TypeScript Compiler (tsc)
        |
        v
Type Checking
        |
        v
JavaScript Output
        |
        v
Browser / Node.js Runtime
```

Example:

```typescript
function add(a: number, b: number): number {
    return a + b;
}

console.log(add(10, 20));
```

Compiled JavaScript:

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(10, 20));
```

Important: TypeScript types are generally erased during compilation. TypeScript does not automatically validate external API responses or user input at runtime.

---

## 2. Type Annotations

Type annotations explicitly specify the type of a variable, function parameter, return value, object property, or other expression.

### 2.1 Variable Type Annotations

```typescript
let username: string = "John";

let age: number = 25;

let isActive: boolean = true;

let userId: number | string = 101;
```

TypeScript reports an error if an incompatible value is assigned.

```typescript
let age: number = 25;

age = "Thirty"; // Type error
```

### 2.2 Basic Data Types

| Type | Description | Example |
|---|---|---|
| `string` | Text values | `"John"` |
| `number` | Integer and floating-point values | `100`, `10.5` |
| `boolean` | True or false | `true` |
| `null` | Intentional absence of a value | `null` |
| `undefined` | Uninitialized or missing value | `undefined` |
| `any` | Disables most type checking | `any` |
| `unknown` | Unknown value requiring type checking before use | `unknown` |
| `void` | Function returns no meaningful value | `void` |
| `never` | Represents values that never occur | `never` |
| `bigint` | Arbitrary-precision integers | `100n` |
| `symbol` | Unique primitive values | `Symbol("id")` |

### 2.3 Array Type Annotations

```typescript
let numbers: number[] = [10, 20, 30];

let names: string[] = [
    "John",
    "David",
    "Alex"
];
```

Alternative syntax:

```typescript
let numbers: Array<number> = [10, 20, 30];
```

### 2.4 Tuple

A tuple represents an array with a fixed structure and known types at specific positions.

```typescript
let user: [number, string, boolean] = [
    101,
    "John",
    true
];
```

Accessing tuple values:

```typescript
console.log(user[0]); // 101
console.log(user[1]); // John
```

### 2.5 Object Type Annotations

```typescript
let employee: {
    id: number;
    name: string;
    department: string;
};

employee = {
    id: 101,
    name: "John",
    department: "Engineering"
};
```

### 2.6 Function Type Annotations

```typescript
function add(
    a: number,
    b: number
): number {
    return a + b;
}
```

Arrow function:

```typescript
const multiply = (
    a: number,
    b: number
): number => {
    return a * b;
};
```

### 2.7 Function Parameter and Return Types

```typescript
function greet(name: string): string {
    return `Hello ${name}`;
}

function printMessage(message: string): void {
    console.log(message);
}
```

### 2.8 Type Inference

TypeScript can automatically determine a variable's type from its assigned value.

```typescript
let name = "John";

let age = 25;

let active = true;
```

TypeScript infers:

- `name` as `string`.
- `age` as `number`.
- `active` as `boolean`.

Explicit annotations are useful when they improve clarity or define a contract, but they are not required everywhere.

### any vs unknown

`any` disables most type checking for the value.

```typescript
let data: any = "Hello";

data.toUpperCase();

data = 100;

data.toFixed();
```

`unknown` is safer because the value must be checked before using operations that require a specific type.

```typescript
let data: unknown = "Hello";

if (typeof data === "string") {
    console.log(data.toUpperCase());
}
```

| Feature | any | unknown |
|---|---|---|
| Accepts any value | Yes | Yes |
| Type checking | Mostly disabled | Required before unsafe operations |
| Safe default for external data | No | Better choice |
| Direct method access | Allowed | Not allowed without narrowing |

Best practice: Avoid unnecessary `any`. Prefer precise types or `unknown` for values whose types are not yet known.

---

## 3. Interfaces vs Types

TypeScript provides both `interface` and `type` to define the structure of data.

Both can describe object shapes, but they have different capabilities.

### 3.1 Interface

An interface defines a contract for an object's properties and methods.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

const user: User = {
    id: 101,
    name: "John",
    email: "john@example.com"
};
```

### Interface with Methods

```typescript
interface Employee {
    id: number;
    name: string;

    display(): void;
}
```

Implementation:

```typescript
const employee: Employee = {
    id: 101,
    name: "John",

    display() {
        console.log(this.name);
    }
};
```

### 3.2 Interface Extension

An interface can extend another interface.

```typescript
interface User {
    id: number;
    name: string;
}

interface Employee extends User {
    department: string;
    salary: number;
}
```

Usage:

```typescript
const employee: Employee = {
    id: 101,
    name: "John",
    department: "Engineering",
    salary: 80000
};
```

### 3.3 Type Alias

A type alias creates a name for any valid TypeScript type.

```typescript
type User = {
    id: number;
    name: string;
    email: string;
};
```

### Type Alias with Primitive Types

```typescript
type UserId = number;

type Username = string;

type Status = boolean;
```

### Type Alias with Union

```typescript
type Status =
    | "PENDING"
    | "APPROVED"
    | "REJECTED";
```

### Type Alias with Function

```typescript
type Calculator = (
    a: number,
    b: number
) => number;

const add: Calculator = (a, b) => a + b;
```

### 3.4 Declaration Merging

Interfaces support declaration merging.

```typescript
interface User {
    id: number;
}

interface User {
    name: string;
}
```

Both declarations merge into one interface:

```typescript
interface User {
    id: number;
    name: string;
}
```

Type aliases cannot be redeclared and merged in the same way.

### 3.5 Type vs Interface Comparison

| Feature | Interface | Type Alias |
|---|---|---|
| Object structure | Yes | Yes |
| Primitive aliases | No | Yes |
| Union types | No, not directly | Yes |
| Intersection types | Can extend interfaces; no direct `&` declaration syntax | Yes |
| Function types | Yes | Yes |
| Extending another type | `extends` for interfaces | Intersection with `&` |
| Declaration merging | Yes | No |
| Tuple definitions | Not generally used directly | Yes |
| Class implementation | Yes | Yes, for compatible object shapes |

### When to Use Interface

Use interfaces when:

- Defining object contracts.
- Defining API models.
- Defining class contracts.
- Extending object structures.
- Supporting declaration merging.

### When to Use Type

Use type aliases when:

- Defining union types.
- Defining intersection types.
- Creating primitive aliases.
- Defining tuples.
- Creating complex type expressions.
- Combining multiple types.

### Enterprise Example

```typescript
interface Employee {
    id: number;
    name: string;
    department: string;
}

type EmployeeStatus =
    | "ACTIVE"
    | "INACTIVE"
    | "ON_LEAVE";

type EmployeeResponse = Employee & {
    status: EmployeeStatus;
};
```

---

## 4. Union and Intersection Types

### 4.1 Union Types

A union type allows a variable to contain one of several specified types.

The union operator is `|`.

```typescript
let userId: number | string;

userId = 101;

userId = "EMP101";
```

But this is invalid:

```typescript
userId = true;
```

### Union with Literal Types

```typescript
type Status =
    | "PENDING"
    | "APPROVED"
    | "REJECTED";

let paymentStatus: Status = "PENDING";
```

Only the specified values are allowed.

### Union in Function Parameters

```typescript
function printId(id: number | string): void {
    console.log(id);
}

printId(101);

printId("EMP101");
```

### 4.2 Intersection Types

An intersection type combines multiple types into one type.

The intersection operator is `&`.

```typescript
type User = {
    id: number;
    name: string;
};

type Employee = {
    department: string;
    salary: number;
};

type EmployeeDetails = User & Employee;
```

Usage:

```typescript
const employee: EmployeeDetails = {
    id: 101,
    name: "John",
    department: "Engineering",
    salary: 80000
};
```

The object must satisfy both types.

### Union vs Intersection

| Feature | Union (`\|`) | Intersection (`&`) |
|---|---|---|
| Meaning | One of the specified types | All specified types together |
| Requirement | Must satisfy at least one member type | Must satisfy all member types |
| Common use | Multiple allowed values or shapes | Combining object contracts |
| Example | `string \| number` | `User & Employee` |

### Practical Example

```typescript
type Admin = {
    role: "ADMIN";
    permissions: string[];
};

type User = {
    role: "USER";
    userId: number;
};

type Account = Admin | User;
```

Handling the union:

```typescript
function displayAccount(account: Account) {

    if (account.role === "ADMIN") {
        console.log(account.permissions);
    } else {
        console.log(account.userId);
    }
}
```

---

## 5. Generics

Generics allow reusable components, functions, classes, and interfaces to work with multiple data types while maintaining type safety.

Instead of using `any`, generics preserve the relationship between input and output types.

### 5.1 Generic Function

Without generics:

```typescript
function identity(value: any): any {
    return value;
}
```

This loses type information.

Using generics:

```typescript
function identity<T>(value: T): T {
    return value;
}
```

Usage:

```typescript
const name = identity<string>("John");

const age = identity<number>(25);
```

TypeScript can also infer the generic type:

```typescript
const result = identity("Hello");
```

Here, `T` is inferred as `string`.

### 5.2 Generic Function with Arrays

```typescript
function getFirstElement<T>(
    items: T[]
): T | undefined {

    return items[0];
}
```

Usage:

```typescript
const firstNumber = getFirstElement([10, 20, 30]);

const firstName = getFirstElement([
    "John",
    "David"
]);
```

The return type depends on the input array.

### 5.3 Multiple Generic Parameters

```typescript
function pair<T, U>(
    first: T,
    second: U
): [T, U] {

    return [first, second];
}
```

Usage:

```typescript
const result = pair<number, string>(
    101,
    "John"
);
```

### 5.4 Generic Interface

```typescript
interface ApiResponse<T> {
    data: T;
    message: string;
    success: boolean;
}
```

Usage:

```typescript
interface User {
    id: number;
    name: string;
}

const response: ApiResponse<User> = {
    data: {
        id: 101,
        name: "John"
    },
    message: "User fetched successfully",
    success: true
};
```

The same interface can support different response types.

```typescript
const countResponse: ApiResponse<number> = {
    data: 100,
    message: "Count fetched",
    success: true
};
```

### 5.5 Generic Constraints

Generic constraints restrict the types that can be passed to a generic parameter.

The `extends` keyword is used.

```typescript
function getLength<T extends { length: number }>(
    value: T
): number {

    return value.length;
}
```

Usage:

```typescript
getLength("Hello");

getLength([10, 20, 30]);
```

This is invalid:

```typescript
getLength(100);
```

A number does not have a `length` property.

### 5.6 Generic Classes

```typescript
class DataStorage<T> {

    private items: T[] = [];

    add(item: T): void {
        this.items.push(item);
    }

    getAll(): T[] {
        return this.items;
    }
}
```

Usage:

```typescript
const userStorage = new DataStorage<string>();

userStorage.add("John");

userStorage.add("David");

console.log(userStorage.getAll());
```

### 5.7 Generic Repository Pattern

Generics are useful for building reusable repository abstractions.

```typescript
interface Repository<T, ID> {

    findById(id: ID): Promise<T | null>;

    findAll(): Promise<T[]>;

    save(entity: T): Promise<T>;

    deleteById(id: ID): Promise<void>;
}
```

Example implementation:

```typescript
interface Employee {
    id: number;
    name: string;
}

class EmployeeRepository
    implements Repository<Employee, number> {

    async findById(id: number): Promise<Employee | null> {
        return {
            id,
            name: "John"
        };
    }

    async findAll(): Promise<Employee[]> {
        return [];
    }

    async save(employee: Employee): Promise<Employee> {
        return employee;
    }

    async deleteById(id: number): Promise<void> {
        console.log("Deleted:", id);
    }
}
```

### Benefits of Generics

1. Reusable code.
2. Type safety.
3. Reduced duplication.
4. Better autocomplete.
5. Compile-time error detection.
6. Reusable API clients and components.
7. Strong contracts between input and output types.

---

## 6. Utility Types

TypeScript provides built-in utility types to transform existing types into new types.

They reduce duplication and help maintain consistent type definitions.

### 6.1 Partial<T>

Makes all properties optional.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

type UpdateUser = Partial<User>;
```

Usage:

```typescript
const update: UpdateUser = {
    name: "David"
};
```

Useful for update operations where only selected fields are changed.

### 6.2 Required<T>

Makes all properties required.

```typescript
interface User {
    id?: number;
    name?: string;
}

type RequiredUser = Required<User>;
```

Now both properties are required.

### 6.3 Readonly<T>

Makes all properties readonly.

```typescript
interface User {
    id: number;
    name: string;
}

type ReadonlyUser = Readonly<User>;
```

Usage:

```typescript
const user: ReadonlyUser = {
    id: 101,
    name: "John"
};

// user.name = "David"; // Type error
```

This is a compile-time restriction, not runtime object freezing.

### 6.4 Pick<T, K>

Selects specific properties from an existing type.

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type UserSummary = Pick<User, "id" | "name">;
```

Result:

```typescript
type UserSummary = {
    id: number;
    name: string;
};
```

### 6.5 Omit<T, K>

Removes selected properties from an existing type.

```typescript
type PublicUser = Omit<User, "password">;
```

Useful for excluding sensitive fields from public response models.

### 6.6 Record<K, T>

Creates an object type with keys of type `K` and values of type `T`.

```typescript
type UserRoles =
    Record<string, string[]>;
```

Usage:

```typescript
const roles: UserRoles = {
    admin: ["READ", "WRITE"],
    user: ["READ"]
};
```

### 6.7 Exclude<T, U>

Removes types from a union that are assignable to another type.

```typescript
type Status =
    | "PENDING"
    | "APPROVED"
    | "REJECTED";

type ActiveStatus = Exclude<
    Status,
    "REJECTED"
>;
```

Result:

```typescript
type ActiveStatus =
    | "PENDING"
    | "APPROVED";
```

### 6.8 Extract<T, U>

Extracts types from a union that are assignable to another type.

```typescript
type Status =
    | "PENDING"
    | "APPROVED"
    | "REJECTED";

type SelectedStatus = Extract<
    Status,
    "APPROVED" | "REJECTED"
>;
```

### 6.9 NonNullable<T>

Removes `null` and `undefined` from a type.

```typescript
type UserName = string | null | undefined;

type ValidUserName = NonNullable<UserName>;
```

Result:

```typescript
type ValidUserName = string;
```

### 6.10 ReturnType<T>

Extracts the return type of a function.

```typescript
function getUser() {
    return {
        id: 101,
        name: "John"
    };
}

type User = ReturnType<typeof getUser>;
```

### 6.11 Parameters<T>

Extracts function parameter types as a tuple.

```typescript
function createUser(
    name: string,
    age: number
) {
    return {
        name,
        age
    };
}

type CreateUserParams =
    Parameters<typeof createUser>;
```

Result:

```typescript
type CreateUserParams = [string, number];
```

### 6.12 Awaited<T>

Extracts the type that an awaited Promise-like value resolves to.

```typescript
type User = {
    id: number;
    name: string;
};

type UserPromise = Promise<User>;

type Result = Awaited<UserPromise>;
```

Result:

```typescript
type Result = User;
```

### Utility Types Summary

| Utility Type | Purpose |
|---|---|
| `Partial<T>` | Makes all properties optional |
| `Required<T>` | Makes all properties required |
| `Readonly<T>` | Makes all properties readonly |
| `Pick<T, K>` | Selects specified properties |
| `Omit<T, K>` | Excludes specified properties |
| `Record<K, T>` | Creates a key-value object type |
| `Exclude<T, U>` | Removes matching union members |
| `Extract<T, U>` | Selects matching union members |
| `NonNullable<T>` | Removes null and undefined |
| `ReturnType<T>` | Extracts function return type |
| `Parameters<T>` | Extracts function parameter tuple |
| `Awaited<T>` | Resolves Promise-like type recursively |

---

## 7. Type Narrowing

Type narrowing is the process of refining a variable from a broader type into a more specific type based on checks performed in the code.

It allows TypeScript to understand which operations are safe.

### 7.1 typeof Narrowing

```typescript
function printValue(value: string | number) {

    if (typeof value === "string") {

        console.log(value.toUpperCase());

    } else {

        console.log(value.toFixed(2));
    }
}
```

TypeScript understands:

- Inside the first branch, `value` is a string.
- Inside the second branch, `value` is a number.

### 7.2 Equality Narrowing

```typescript
function checkStatus(
    status: "ACTIVE" | "INACTIVE"
) {

    if (status === "ACTIVE") {
        console.log("User is active");
    }
}
```

### 7.3 in Operator Narrowing

The `in` operator checks whether a property exists on an object or its prototype chain.

```typescript
type Admin = {
    name: string;
    permissions: string[];
};

type User = {
    name: string;
    email: string;
};

function display(value: Admin | User) {

    if ("permissions" in value) {
        console.log(value.permissions);
    } else {
        console.log(value.email);
    }
}
```

### 7.4 instanceof Narrowing

Useful when working with class instances and built-in objects.

```typescript
function process(value: Date | string) {

    if (value instanceof Date) {

        console.log(value.toISOString());

    } else {

        console.log(value.toUpperCase());
    }
}
```

### 7.5 Discriminated Union Narrowing

A discriminated union uses a common property with literal types to distinguish between different object structures.

```typescript
type Payment =
    | {
        type: "CARD";
        cardNumber: string;
    }
    | {
        type: "UPI";
        upiId: string;
    }
    | {
        type: "NET_BANKING";
        bankName: string;
    };
```

Handling:

```typescript
function processPayment(payment: Payment) {

    switch (payment.type) {

        case "CARD":
            console.log(payment.cardNumber);
            break;

        case "UPI":
            console.log(payment.upiId);
            break;

        case "NET_BANKING":
            console.log(payment.bankName);
            break;
    }
}
```

TypeScript narrows the payment type based on the `type` property.

### 7.6 Truthiness Narrowing

```typescript
function printName(name?: string) {

    if (name) {
        console.log(name.toUpperCase());
    }
}
```

Be careful: truthiness checks also exclude valid falsy values such as `0`, `false`, and an empty string.

### Why Type Narrowing Matters

1. Prevents invalid operations.
2. Reduces unnecessary type assertions.
3. Improves code readability.
4. Supports safer API response processing.
5. Helps handle union types correctly.

---

## 8. Enums

An enum defines a set of named constants.

Enums are useful when a fixed set of related values is required.

### 8.1 Numeric Enum

```typescript
enum Status {
    PENDING,
    APPROVED,
    REJECTED
}
```

By default:

```typescript
console.log(Status.PENDING);  // 0
console.log(Status.APPROVED); // 1
console.log(Status.REJECTED); // 2
```

### 8.2 Custom Numeric Enum

```typescript
enum HttpStatus {
    OK = 200,
    CREATED = 201,
    BAD_REQUEST = 400,
    NOT_FOUND = 404,
    SERVER_ERROR = 500
}
```

### 8.3 String Enum

```typescript
enum UserRole {
    ADMIN = "ADMIN",
    MANAGER = "MANAGER",
    USER = "USER"
}
```

Usage:

```typescript
const role: UserRole = UserRole.ADMIN;
```

### 8.4 Const Enum

```typescript
const enum Direction {
    UP,
    DOWN,
    LEFT,
    RIGHT
}
```

Const enums are generally inlined during compilation, subject to compiler configuration and tooling constraints.

### 8.5 Enum vs Union Literal Types

For many application-level states, a string union is a lightweight alternative.

```typescript
type UserRole =
    | "ADMIN"
    | "MANAGER"
    | "USER";
```

Comparison:

| Feature | Enum | Union Literal Type |
|---|---|---|
| Runtime representation | Generally exists at runtime | Erased during compilation |
| Named constants | Yes | String literals |
| Type checking | Yes | Yes |
| Reverse mapping | Numeric enums support it | No |
| JavaScript output | May generate runtime code | No runtime type representation |
| Common use | Named constant sets | API status and role values |

### When to Use

Use enums when runtime enum objects or named constants are useful.

Use string unions when you want lightweight, compile-time-only value restrictions, especially for API contracts.

---

## 9. Optional Properties

Optional properties allow an object to omit certain fields.

The `?` operator marks a property as optional.

### 9.1 Optional Object Property

```typescript
interface User {
    id: number;
    name: string;
    email?: string;
}
```

Both objects are valid:

```typescript
const user1: User = {
    id: 101,
    name: "John"
};

const user2: User = {
    id: 102,
    name: "David",
    email: "david@example.com"
};
```

### 9.2 Optional Function Parameters

```typescript
function greet(
    name: string,
    message?: string
): void {

    console.log(
        message ?? `Hello ${name}`
    );
}
```

Usage:

```typescript
greet("John");

greet("David", "Good morning");
```

### 9.3 Optional Chaining

Optional chaining prevents errors when accessing properties on `null` or `undefined`.

```typescript
interface User {
    name: string;
    address?: {
        city: string;
    };
}

const user: User = {
    name: "John"
};

console.log(user.address?.city);
```

Output:

```text
undefined
```

### 9.4 Nullish Coalescing with Optional Properties

```typescript
const city = user.address?.city ?? "Unknown";

console.log(city);
```

### 9.5 Optional Property vs Undefined Union

These are related but not identical in all contexts.

```typescript
interface User {
    email?: string;
}

interface Employee {
    email: string | undefined;
}
```

- `email?: string` means the property may be absent.
- `email: string | undefined` means the property must exist, but its value may be `undefined`.

With `exactOptionalPropertyTypes` enabled, TypeScript also distinguishes more strictly between omitting an optional property and explicitly assigning `undefined`.

---

## 10. Strict Mode

TypeScript strict mode enables a collection of stronger type-checking rules.

It helps identify potential errors during development.

Enable it in `tsconfig.json`:

```json
{
    "compilerOptions": {
        "target": "ES2022",
        "module": "ESNext",
        "strict": true,
        "esModuleInterop": true,
        "skipLibCheck": true
    }
}
```

### Important Strict Options

#### 10.1 strictNullChecks

Requires explicit handling of `null` and `undefined`.

```typescript
let name: string = "John";

// name = null; // Type error
```

To allow null:

```typescript
let name: string | null = null;
```

#### 10.2 noImplicitAny

Prevents parameters and variables from silently receiving an implicit `any` type in contexts where TypeScript would otherwise infer `any`.

```typescript
function add(a, b) {
    return a + b;
}
```

With `noImplicitAny`, TypeScript reports errors for these untyped parameters when no type can be inferred.

Correct:

```typescript
function add(
    a: number,
    b: number
): number {
    return a + b;
}
```

#### 10.3 strictFunctionTypes

Enforces stricter checking of function parameter types in relevant function type assignments.

#### 10.4 strictPropertyInitialization

Checks that class properties are initialized or otherwise accounted for in the constructor or through definite assignment declarations.

```typescript
class User {

    name: string;

    constructor(name: string) {
        this.name = name;
    }
}
```

#### 10.5 noImplicitThis

Reports errors when `this` has an implicit `any` type.

#### 10.6 alwaysStrict

Parses files in strict mode and emits the appropriate strict-mode directive for JavaScript output where applicable.

### Additional Useful Compiler Options

| Option | Purpose |
|---|---|
| `strict` | Enables the main strict type-checking options |
| `strictNullChecks` | Checks null and undefined |
| `noImplicitAny` | Prevents implicit any |
| `strictFunctionTypes` | Stricter function parameter checking |
| `strictPropertyInitialization` | Checks class property initialization |
| `noImplicitThis` | Checks implicit this types |
| `exactOptionalPropertyTypes` | Distinguishes omitted optional properties from explicit undefined assignments |
| `noUncheckedIndexedAccess` | Adds undefined to types for potentially missing indexed properties |
| `noUnusedLocals` | Reports unused local declarations |
| `noUnusedParameters` | Reports unused parameters |

### Benefits of Strict Mode

1. Better type safety.
2. Fewer runtime errors caused by incorrect assumptions.
3. Safer refactoring.
4. Better API contract enforcement.
5. More predictable application behavior.
6. Improved maintainability in large projects.

For enterprise applications, enabling strict mode is generally recommended.

---

## 11. Type Guards

A type guard is a condition or function that helps TypeScript determine the specific type of a value.

Type guards are used for safe type narrowing.

### 11.1 typeof Type Guard

```typescript
function display(value: string | number) {

    if (typeof value === "string") {
        console.log(value.toUpperCase());
    } else {
        console.log(value.toFixed(2));
    }
}
```

### 11.2 instanceof Type Guard

```typescript
function process(value: Date | string) {

    if (value instanceof Date) {
        console.log(value.getFullYear());
    } else {
        console.log(value.toUpperCase());
    }
}
```

### 11.3 in Operator Type Guard

```typescript
interface Admin {
    permissions: string[];
}

interface User {
    email: string;
}

function checkAccess(
    account: Admin | User
) {

    if ("permissions" in account) {
        console.log(account.permissions);
    } else {
        console.log(account.email);
    }
}
```

### 11.4 Custom Type Guard

Custom type guards use a type predicate with the `is` keyword.

```typescript
interface User {
    id: number;
    name: string;
}

function isUser(value: unknown): value is User {

    return (
        typeof value === "object" &&
        value !== null &&
        "id" in value &&
        typeof value.id === "number" &&
        "name" in value &&
        typeof value.name === "string"
    );
}
```

Usage:

```typescript
const data: unknown = {
    id: 101,
    name: "John"
};

if (isUser(data)) {
    console.log(data.name);
}
```

TypeScript understands that `data` is a `User` inside the `if` block.

### 11.5 Assertion Function

Assertion functions can validate conditions and tell TypeScript that a condition must hold after the function returns successfully.

```typescript
function assertIsString(
    value: unknown
): asserts value is string {

    if (typeof value !== "string") {
        throw new Error("Value must be a string");
    }
}
```

Usage:

```typescript
let value: unknown = "Hello";

assertIsString(value);

console.log(value.toUpperCase());
```

### Type Guard vs Type Assertion

| Feature | Type Guard | Type Assertion |
|---|---|---|
| Purpose | Narrows type based on a check | Tells compiler to treat a value as a specific type |
| Runtime check | Usually yes | No |
| Safety | Can verify actual value | Does not validate actual value |
| Example | `typeof value === "string"` | `value as string` |

Example of type assertion:

```typescript
const input = document.getElementById(
    "username"
) as HTMLInputElement;
```

The assertion does not verify that the element is actually an input. The developer is responsible for that assumption.

---

## 12. API Response Typing

API response typing defines the expected structure of data exchanged between the frontend and backend.

It is particularly important when integrating React applications with Spring Boot REST APIs.

### 12.1 Define an API Response Interface

Suppose the Spring Boot backend returns:

```json
{
    "success": true,
    "message": "Users fetched successfully",
    "data": [
        {
            "id": 101,
            "name": "John",
            "email": "john@example.com"
        }
    ]
}
```

Define corresponding TypeScript types:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}

interface ApiResponse<T> {
    success: boolean;
    message: string;
    data: T;
}
```

The response type becomes:

```typescript
ApiResponse<User[]>
```

### 12.2 Typing an API Function

```typescript
async function getUsers(): Promise<
    ApiResponse<User[]>
> {

    const response = await fetch(
        "/api/users"
    );

    if (!response.ok) {
        throw new Error("Failed to fetch users");
    }

    return response.json();
}
```

The return type describes the expected response structure.

Important: `response.json()` does not validate the received data at runtime. The generic return annotation is a compile-time assumption.

### 12.3 Consuming API Response

```typescript
async function loadUsers() {

    try {

        const result = await getUsers();

        if (result.success) {

            result.data.forEach(user => {

                console.log(user.name);
                console.log(user.email);

            });
        }

    } catch (error) {

        if (error instanceof Error) {
            console.error(error.message);
        }

    }
}
```

### 12.4 Typing API Error Responses

A backend might return:

```json
{
    "success": false,
    "message": "User not found",
    "errorCode": "USER_NOT_FOUND",
    "timestamp": "2026-12-13T10:00:00Z"
}
```

Define:

```typescript
interface ApiError {
    success: false;
    message: string;
    errorCode: string;
    timestamp: string;
}
```

### 12.5 Union Type for API Results

```typescript
type ApiResult<T> =
    | {
        success: true;
        data: T;
        message: string;
    }
    | {
        success: false;
        error: ApiError;
    };
```

Handling:

```typescript
function processResult<T>(
    result: ApiResult<T>
) {

    if (result.success) {

        console.log(result.data);

    } else {

        console.error(
            result.error.message
        );
    }
}
```

TypeScript narrows the result based on the `success` property.

### 12.6 Axios API Typing

Axios supports generic response types.

```typescript
import axios from "axios";

interface User {
    id: number;
    name: string;
    email: string;
}

interface ApiResponse<T> {
    success: boolean;
    message: string;
    data: T;
}

async function getUsers(): Promise<
    ApiResponse<User[]>
> {

    const response = await axios.get<
        ApiResponse<User[]>
    >("/api/users");

    return response.data;
}
```

The generic tells TypeScript what response shape the application expects. It does not perform runtime validation.

### 12.7 Runtime Validation of API Responses

External API data should be treated as untrusted until validated.

A response may not match the TypeScript interface because:

- Backend fields changed.
- Data is incomplete.
- A third-party service returned unexpected values.
- A proxy or server returned an error payload.
- API version compatibility changed.

A validation library such as Zod can validate data at runtime.

Example:

```typescript
import { z } from "zod";

const UserSchema = z.object({
    id: z.number(),
    name: z.string(),
    email: z.string().email()
});

type User = z.infer<typeof UserSchema>;
```

Validate an API response:

```typescript
async function getUser(): Promise<User> {

    const response = await fetch("/api/users/101");

    if (!response.ok) {
        throw new Error("Failed to fetch user");
    }

    const data: unknown = await response.json();

    return UserSchema.parse(data);
}
```

This provides both runtime validation and compile-time type information.

### API Typing Best Practices

1. Define reusable interfaces for API contracts.
2. Use generics for common response wrappers.
3. Use union types for success and error responses.
4. Avoid `any` for external data.
5. Treat unvalidated API responses as `unknown`.
6. Validate critical external data at runtime.
7. Keep frontend DTOs aligned with backend DTOs.
8. Handle nullable and optional fields explicitly.
9. Use consistent date and identifier representations.
10. Generate types from OpenAPI specifications when appropriate.

---

## 13. Generic Reusable Components

Generics allow frontend developers to build reusable React components that work with different data types while maintaining type safety.

This is especially useful for tables, dropdowns, forms, lists, and reusable data grids.

### 13.1 Generic React Component

Consider a reusable list component.

```tsx
interface ListProps<T> {
    items: T[];
    renderItem: (item: T) => React.ReactNode;
}

function List<T>({
    items,
    renderItem
}: ListProps<T>) {

    return (
        <ul>
            {items.map((item, index) => (
                <li key={index}>
                    {renderItem(item)}
                </li>
            ))}
        </ul>
    );
}
```

Usage with strings:

```tsx
const names = [
    "John",
    "David",
    "Alex"
];

<List
    items={names}
    renderItem={(name) => <span>{name}</span>}
/>
```

Usage with objects:

```tsx
interface Employee {
    id: number;
    name: string;
    department: string;
}

const employees: Employee[] = [
    {
        id: 101,
        name: "John",
        department: "Engineering"
    },
    {
        id: 102,
        name: "David",
        department: "Finance"
    }
];

<List
    items={employees}
    renderItem={(employee) => (
        <span>
            {employee.name} - {employee.department}
        </span>
    )}
/>
```

The same component works with multiple data types.

### 13.2 Generic Reusable Table Component

```tsx
interface Column<T> {
    key: keyof T;
    title: string;
}

interface TableProps<T extends { id: string | number }> {
    data: T[];
    columns: Column<T>[];
}

function Table<T extends { id: string | number }>({
    data,
    columns
}: TableProps<T>) {

    return (
        <table>
            <thead>
                <tr>
                    {columns.map(column => (
                        <th key={String(column.key)}>
                            {column.title}
                        </th>
                    ))}
                </tr>
            </thead>

            <tbody>
                {data.map(row => (
                    <tr key={row.id}>
                        {columns.map(column => (
                            <td key={String(column.key)}>
                                {String(row[column.key] ?? "")}
                            </td>
                        ))}
                    </tr>
                ))}
            </tbody>
        </table>
    );
}
```

Usage:

```tsx
interface Employee {
    id: number;
    name: string;
    department: string;
    salary: number;
}

const employees: Employee[] = [
    {
        id: 101,
        name: "John",
        department: "Engineering",
        salary: 80000
    },
    {
        id: 102,
        name: "David",
        department: "Finance",
        salary: 75000
    }
];

const columns: Column<Employee>[] = [
    {
        key: "id",
        title: "ID"
    },
    {
        key: "name",
        title: "Name"
    },
    {
        key: "department",
        title: "Department"
    },
    {
        key: "salary",
        title: "Salary"
    }
];

<Table
    data={employees}
    columns={columns}
/>
```

Benefits:

- One table implementation supports multiple entity types.
- Column definitions are type-checked.
- Invalid property names are detected during development.
- Components are reusable and maintainable.

### 13.3 Generic Dropdown Component

```tsx
interface DropdownProps<T> {
    options: T[];
    getLabel: (item: T) => string;
    getValue: (item: T) => string | number;
    onSelect: (item: T) => void;
}

function Dropdown<T>({
    options,
    getLabel,
    getValue,
    onSelect
}: DropdownProps<T>) {

    return (
        <select
            onChange={(event) => {

                const selected = options.find(
                    item =>
                        String(getValue(item)) === event.target.value
                );

                if (selected !== undefined) {
                    onSelect(selected);
                }
            }}
        >
            <option value="">Select</option>

            {options.map(item => (
                <option
                    key={getValue(item)}
                    value={getValue(item)}
                >
                    {getLabel(item)}
                </option>
            ))}
        </select>
    );
}
```

Usage:

```tsx
interface Department {
    id: number;
    name: string;
}

const departments: Department[] = [
    {
        id: 1,
        name: "Engineering"
    },
    {
        id: 2,
        name: "Finance"
    }
];

<Dropdown
    options={departments}
    getLabel={(department) => department.name}
    getValue={(department) => department.id}
    onSelect={(department) => {
        console.log(department.id);
    }}
/>
```

### 13.4 Generic React Hook

Custom hooks can also use generics.

```tsx
import { useState } from "react";

function useApiData<T>(initialData: T) {

    const [data, setData] = useState<T>(initialData);

    return {
        data,
        setData
    };
}
```

Usage:

```tsx
interface User {
    id: number;
    name: string;
}

function UserComponent() {

    const {
        data,
        setData
    } = useApiData<User | null>(null);

    return (
        <button
            onClick={() => {
                setData({
                    id: 101,
                    name: "John"
                });
            }}
        >
            {data?.name ?? "Load User"}
        </button>
    );
}
```

### Generic Component Best Practices

1. Use meaningful generic names such as `T`, `TData`, and `TItem`.
2. Define constraints when a component requires specific properties.
3. Avoid using `any` inside reusable components.
4. Keep generic component APIs simple.
5. Use `keyof` to restrict property names.
6. Use callback props to allow flexible rendering.
7. Infer generic types where possible.
8. Avoid unnecessary generic parameters.

---

## 14. TypeScript Integration with React and Spring Boot

In enterprise full-stack applications, TypeScript is commonly used to define frontend contracts that align with Spring Boot backend DTOs.

### Example Spring Boot DTO

```java
public class EmployeeResponse {

    private Long id;

    private String name;

    private String department;

    private String email;

    // Getters and setters
}
```

### Corresponding TypeScript Interface

```typescript
interface EmployeeResponse {
    id: number;
    name: string;
    department: string;
    email: string;
}
```

### API Service

```typescript
async function getEmployees(): Promise<EmployeeResponse[]> {

    const response = await fetch("/api/employees");

    if (!response.ok) {
        throw new Error("Unable to fetch employees");
    }

    return response.json();
}
```

### React Component

```tsx
import { useEffect, useState } from "react";

function EmployeeList() {

    const [employees, setEmployees] =
        useState<EmployeeResponse[]>([]);

    const [loading, setLoading] =
        useState<boolean>(true);

    const [error, setError] =
        useState<string | null>(null);

    useEffect(() => {

        async function loadEmployees() {

            try {

                const data = await getEmployees();

                setEmployees(data);

            } catch (error) {

                setError(
                    error instanceof Error
                        ? error.message
                        : "Unexpected error"
                );

            } finally {

                setLoading(false);

            }
        }

        loadEmployees();

    }, []);

    if (loading) {
        return <p>Loading...</p>;
    }

    if (error) {
        return <p>{error}</p>;
    }

    return (
        <ul>
            {employees.map(employee => (
                <li key={employee.id}>
                    {employee.name} - {employee.department}
                </li>
            ))}
        </ul>
    );
}
```

### Architecture

```text
React Component
      |
      v
TypeScript Interface
      |
      v
API Service
      |
      v
HTTP Request
      |
      v
Spring Boot REST Controller
      |
      v
Service Layer
      |
      v
Repository Layer
      |
      v
Database
```

The TypeScript interface describes the expected frontend representation of the backend response.

For larger applications, OpenAPI-based code generation can reduce duplicated DTO definitions and help keep frontend and backend contracts synchronized.

---

## 15. Common TypeScript Interview Questions

### Q1. What is TypeScript?

TypeScript is a superset of JavaScript that adds static type checking, interfaces, generics, and other type-system features. It is compiled into JavaScript for execution.

### Q2. What is the difference between JavaScript and TypeScript?

JavaScript is dynamically typed, whereas TypeScript provides static type checking. TypeScript detects many type-related errors during development and improves maintainability.

### Q3. What is type inference?

Type inference is TypeScript's ability to determine a variable's type automatically from its assigned value or surrounding context.

### Q4. What is the difference between any and unknown?

`any` disables most type checking. `unknown` accepts any value but requires type checking before performing operations that depend on a specific type.

### Q5. What is the difference between interface and type?

Both can define object structures. Interfaces support declaration merging and extension, while type aliases can represent unions, intersections, primitives, tuples, and other type expressions.

### Q6. What is a union type?

A union type allows a value to belong to one of several specified types using the `|` operator.

### Q7. What is an intersection type?

An intersection type combines multiple types using the `&` operator. A value must satisfy all the combined type requirements.

### Q8. What are generics?

Generics allow reusable functions, classes, interfaces, and components to work with different data types while preserving type safety.

### Q9. What is a generic constraint?

A generic constraint restricts the types that can be supplied to a generic parameter, commonly using `extends`.

### Q10. What are utility types?

Utility types are built-in TypeScript types that transform existing types. Examples include `Partial`, `Required`, `Pick`, `Omit`, and `Readonly`.

### Q11. What is Partial<T>?

`Partial<T>` creates a type where all properties of `T` are optional.

### Q12. What is Pick<T, K>?

`Pick<T, K>` creates a type containing only the selected properties of an existing type.

### Q13. What is Omit<T, K>?

`Omit<T, K>` creates a type by excluding specified properties from an existing type.

### Q14. What is type narrowing?

Type narrowing refines a broad type into a more specific type based on conditions such as `typeof`, `instanceof`, equality checks, and property checks.

### Q15. What is a type guard?

A type guard is a check or function that helps TypeScript determine the specific type of a value.

### Q16. What is the difference between type guard and type assertion?

A type guard performs a check that supports narrowing. A type assertion tells the compiler to treat a value as a particular type without performing runtime validation.

### Q17. What is a discriminated union?

A discriminated union combines multiple object types using a common property with distinct literal values, allowing TypeScript to identify the specific object type.

### Q18. What is an enum?

An enum defines a named set of constants, such as user roles, payment statuses, or application states.

### Q19. What is the difference between enum and union literal types?

Enums generally generate a runtime representation. Union literal types are compile-time-only types and are erased during compilation.

### Q20. What are optional properties?

Optional properties use the `?` operator and allow an object to omit specified properties.

### Q21. What is strict mode in TypeScript?

Strict mode enables stronger type-checking rules through the `strict` compiler option, helping detect errors involving null values, implicit any, function types, and property initialization.

### Q22. What is strictNullChecks?

It requires explicit handling of `null` and `undefined` instead of allowing them to be assigned freely to other types.

### Q23. What is the difference between void and never?

`void` indicates that a function does not return a meaningful value. `never` indicates that a function cannot complete normally or that a value is impossible.

### Q24. What is keyof?

`keyof` creates a union of the property keys of a type.

```typescript
interface User {
    id: number;
    name: string;
}

type UserKeys = keyof User;

// "id" | "name"
```

### Q25. What is typeof in TypeScript?

`typeof` can be used in value expressions to determine a runtime type and in type positions to derive a type from an existing variable or value.

```typescript
const user = {
    id: 101,
    name: "John"
};

type User = typeof user;
```

### Q26. How do you type an API response?

Define an interface for the response structure and use generics for reusable response wrappers.

```typescript
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message: string;
}
```

### Q27. Does TypeScript validate API responses at runtime?

No. TypeScript performs compile-time type checking. Runtime validation requires explicit checks or a validation library such as Zod.

### Q28. How do you create a reusable generic React component?

Define a generic props interface and use a generic parameter in the component so that its data and callback types remain connected.

### Q29. What is the difference between readonly and const?

`const` prevents reassignment of a variable binding. `readonly` prevents reassignment of a property through the relevant TypeScript type. Neither automatically freezes an object at runtime.

### Q30. Why use TypeScript in large enterprise applications?

TypeScript improves maintainability, type safety, IDE support, refactoring, reusable component design, and consistency between frontend and backend API contracts.

---

## 16. Quick Revision Cheat Sheet

| Concept | Key Point |
|---|---|
| TypeScript | JavaScript superset with static type checking |
| Type Annotation | Explicitly specifies a type |
| Type Inference | TypeScript automatically determines a type |
| `string` | Text values |
| `number` | Numeric values |
| `boolean` | True or false |
| `any` | Disables most type checking |
| `unknown` | Requires checking before unsafe operations |
| `void` | No meaningful return value |
| `never` | Represents impossible values or non-returning execution |
| Interface | Defines object contracts |
| Type Alias | Names any valid type expression |
| Declaration Merging | Supported by interfaces |
| Union (`\|`) | One of multiple possible types |
| Intersection (`&`) | Combines multiple types |
| Generics | Reusable type-safe components |
| Generic Constraint | Restricts allowed generic types |
| `Partial<T>` | Makes properties optional |
| `Required<T>` | Makes properties required |
| `Readonly<T>` | Makes properties readonly |
| `Pick<T, K>` | Selects properties |
| `Omit<T, K>` | Removes properties |
| `Record<K, T>` | Creates key-value object types |
| `Exclude<T, U>` | Removes union members |
| `Extract<T, U>` | Selects union members |
| `NonNullable<T>` | Removes null and undefined |
| `ReturnType<T>` | Extracts function return type |
| `Parameters<T>` | Extracts function parameter types |
| `Awaited<T>` | Extracts awaited Promise result type |
| Type Narrowing | Refines a broad type |
| Type Guard | Checks and narrows a value's type |
| Type Assertion | Tells compiler to assume a type |
| Enum | Named set of constants |
| Optional Property | Property marked with `?` |
| Strict Mode | Enables stronger type checking |
| `strictNullChecks` | Explicit null/undefined handling |
| `keyof` | Produces property key union |
| `typeof` | Derives a type from a value or checks runtime type |
| API Response Typing | Defines expected backend response structure |
| Runtime Validation | Verifies actual external data |
| Generic React Component | Reusable component supporting multiple data types |

### Final Interview Takeaway

For a Java Full Stack Developer working with React, TypeScript is particularly important for building maintainable frontend applications that communicate with Spring Boot REST APIs.

Focus on mastering:

1. Type annotations and type inference.
2. Interfaces vs type aliases.
3. Union and intersection types.
4. Generics and generic constraints.
5. Utility types such as `Partial`, `Pick`, and `Omit`.
6. Type narrowing and custom type guards.
7. Enums and literal union types.
8. Optional properties and strict mode.
9. API response typing and runtime validation.
10. Generic reusable React components.

These concepts are frequently used in enterprise React applications, reusable component libraries, API integration layers, and large-scale frontend architectures.



# 5.3 React Fundamentals

## 1. Introduction to React

React is a JavaScript library used to build interactive user interfaces, especially single-page applications (SPAs).

It follows a component-based architecture, where the UI is divided into small, reusable components.

### Key Features

- **Component-based architecture:** Build UI using independent, reusable components.
- **Declarative UI:** Describe what the UI should look like; React updates the DOM when data changes.
- **Virtual DOM:** React uses an in-memory representation of the UI to calculate and apply necessary DOM updates.
- **One-way data flow:** Data generally flows from parent components to child components through props.
- **Hooks:** Functions that allow functional components to use state and other React features.
- **Reusability:** Components and custom hooks can be reused across the application.

### React Rendering Flow

1. A component receives props and reads its state.
2. React executes the component function.
3. The component returns JSX.
4. React creates or updates its internal representation of the UI.
5. React reconciles the new UI with the previous one.
6. React commits the necessary changes to the DOM.

React does not necessarily update the entire DOM whenever a component renders. It calculates which changes are necessary.

---

## 2. JSX (JavaScript XML)

JSX is a syntax extension for JavaScript that allows developers to write HTML-like markup inside JavaScript code.

Browsers do not understand JSX directly. Build tools such as Vite use a compiler such as Babel or an equivalent transformation to convert JSX into JavaScript.

### Example

```jsx
function Welcome() {
    const name = "Sumit";

    return (
        <div>
            <h1>Welcome, {name}</h1>
            <p>Learning React Fundamentals</p>
        </div>
    );
}

export default Welcome;
```

The expression inside `{}` is evaluated as JavaScript.

### JSX Transformation

Modern JSX transformation conceptually converts:

```jsx
const element = <h1>Hello React</h1>;
```

Into a JavaScript element creation call similar to:

```javascript
import { jsx } from "react/jsx-runtime";

const element = jsx("h1", {
    children: "Hello React"
});
```

The exact generated output depends on the JSX compiler and configuration.

### JSX Rules

**1. Return a single parent element**

Incorrect:

```jsx
function App() {
    return (
        <h1>Hello</h1>
        <p>Welcome</p>
    );
}
```

Correct:

```jsx
function App() {
    return (
        <div>
            <h1>Hello</h1>
            <p>Welcome</p>
        </div>
    );
}
```

Alternatively, use a React Fragment:

```jsx
function App() {
    return (
        <>
            <h1>Hello</h1>
            <p>Welcome</p>
        </>
    );
}
```

**2. Use `className` instead of `class`**

```jsx
<div className="container">
    Welcome
</div>
```

**3. Use camelCase for most DOM event and property names**

```jsx
<button onClick={handleClick}>
    Submit
</button>
```

**4. Close all elements**

```jsx
<img src="/logo.png" alt="Logo" />
<input type="text" />
```

**5. Embed JavaScript expressions using `{}`**

```jsx
const age = 25;

return <p>Age: {age}</p>;
```

**6. Use expressions, not statements, inside JSX braces**

Correct:

```jsx
<p>{isLoggedIn ? "Welcome" : "Please log in"}</p>
```

Incorrect:

```jsx
<p>{if (isLoggedIn) { "Welcome" }}</p>
```

### JSX vs HTML

| JSX | HTML |
|---|---|
| Uses `className` | Uses `class` |
| Uses `htmlFor` | Uses `for` |
| Event names are generally camelCase | Event attributes are commonly lowercase |
| Supports JavaScript expressions using `{}` | Does not directly support JavaScript expressions |
| Elements must be properly closed | Some HTML elements can be written without closing tags |

### Important Interview Point

JSX is not HTML. It is a JavaScript syntax extension that describes React elements.

---

## 3. Functional Components

A React functional component is a JavaScript function that returns React elements, usually written using JSX.

Functional components are the standard approach for developing modern React applications.

### Example

```jsx
function UserProfile() {
    return (
        <div>
            <h2>User Profile</h2>
            <p>Name: Sumit</p>
            <p>Role: Java Full Stack Developer</p>
        </div>
    );
}

export default UserProfile;
```

Using an arrow function:

```jsx
const UserProfile = () => {
    return <h2>User Profile</h2>;
};

export default UserProfile;
```

### Component Naming Rules

- Component names should start with an uppercase letter.
- Components should return valid React content.
- Components should generally be small and focused.
- Components can be composed together to build larger interfaces.

### Reusing Components

```jsx
function Header() {
    return <h1>Employee Management</h1>;
}

function EmployeeList() {
    return <p>Employee records</p>;
}

function App() {
    return (
        <>
            <Header />
            <EmployeeList />
        </>
    );
}
```

### Functional Components vs Class Components

| Functional Components | Class Components |
|---|---|
| JavaScript functions | JavaScript classes |
| Use Hooks for state and lifecycle-related behavior | Use `this.state` and lifecycle methods |
| No `this` binding problem | Requires understanding of `this` |
| Less boilerplate | More boilerplate |
| Preferred for modern React development | Mainly encountered in legacy applications and some existing codebases |

---

## 4. Props and State

Props and state are two fundamental concepts used to manage data in React components.

### 4.1 Props

Props (properties) are read-only inputs passed from a parent component to a child component.

They allow components to be reusable and configurable.

Example:

```jsx
function UserCard({ name, role }) {
    return (
        <div>
            <h2>{name}</h2>
            <p>{role}</p>
        </div>
    );
}

function App() {
    return (
        <>
            <UserCard
                name="Sumit"
                role="Java Developer"
            />

            <UserCard
                name="Rahul"
                role="Frontend Developer"
            />
        </>
    );
}
```

Here:

- `App` is the parent component.
- `UserCard` is the child component.
- `name` and `role` are props.

Props should not be modified directly by the child component.

### 4.2 State

State represents data managed by a component that can change over time.

When state changes through its setter function, React schedules a re-render.

Example:

```jsx
import { useState } from "react";

function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Count: {count}</h2>

            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>
        </div>
    );
}
```

### Props vs State

| Props | State |
|---|---|
| Passed from parent to child | Managed by a component or its owner |
| Read-only to the receiving component | Updated through state setter functions |
| Used for component configuration and data sharing | Used for dynamic data |
| Changes when parent provides new props | Changes when its setter is called |
| Supports one-way data flow | Triggers re-render when updated |

### State Update Using Previous State

When the next state depends on the previous state, use a functional state update.

```jsx
const [count, setCount] = useState(0);

function increment() {
    setCount(previous => previous + 1);
}
```

This is safer than relying on a potentially outdated state value.

### Updating Objects in State

React state should be treated as immutable.

Incorrect:

```jsx
user.name = "Rahul";
setUser(user);
```

Correct:

```jsx
setUser(previous => ({
    ...previous,
    name: "Rahul"
}));
```

### Updating Arrays in State

```jsx
const [users, setUsers] = useState([]);

function addUser(newUser) {
    setUsers(previous => [
        ...previous,
        newUser
    ]);
}
```

Removing an item:

```jsx
function removeUser(id) {
    setUsers(previous =>
        previous.filter(user => user.id !== id)
    );
}
```

### Important Interview Point

Props and state are both inputs to rendering. A component should not directly mutate either. State updates should use the setter function, while props are controlled by the parent.

---

## 5. Component Lifecycle

Component lifecycle describes the stages a component goes through during its existence.

In functional components, lifecycle-related behavior is primarily handled using Hooks such as `useEffect`.

### Three Main Lifecycle Phases

#### 1. Mounting

Mounting occurs when a component is rendered for the first time and inserted into the DOM.

Example use cases:

- Initial API calls.
- Registering event listeners.
- Initializing subscriptions.

#### 2. Updating

Updating occurs when a component re-renders because of changes in its props, state, or relevant context.

Example use cases:

- Refreshing data when a search parameter changes.
- Updating a subscription when its configuration changes.

#### 3. Unmounting

Unmounting occurs when a component is removed from the DOM.

Example use cases:

- Removing event listeners.
- Clearing timers.
- Closing subscriptions.
- Aborting unnecessary network requests.

### Lifecycle in Class Components

| Phase | Lifecycle Method |
|---|---|
| Mounting | `constructor()` |
| Mounting | `render()` |
| Mounting | `componentDidMount()` |
| Updating | `shouldComponentUpdate()` |
| Updating | `render()` |
| Updating | `componentDidUpdate()` |
| Unmounting | `componentWillUnmount()` |

These methods are mainly relevant when working with existing class components.

### Lifecycle Using useEffect

```jsx
import { useEffect } from "react";

function UserComponent() {

    useEffect(() => {
        console.log("Component mounted");

        return () => {
            console.log("Component cleanup");
        };
    }, []);

    return <h2>User Component</h2>;
}
```

The empty dependency array means the Effect does not re-run because of ordinary component updates. Its setup runs after mounting, and cleanup runs when the component unmounts. In development Strict Mode, React may perform an additional setup-and-cleanup cycle to help identify bugs.

### Important Interview Point

`useEffect` is not a direct one-to-one replacement for every class lifecycle method. It synchronizes a component with external systems based on its reactive dependencies.

---

## 6. React Hooks

Hooks are special React functions that allow functional components to use React features such as state, context, refs, and Effects.

Hooks were introduced in React 16.8.

### Common React Hooks

| Hook | Purpose |
|---|---|
| `useState` | Manage component state |
| `useEffect` | Synchronize with external systems |
| `useMemo` | Cache calculated values |
| `useCallback` | Cache function definitions |
| `useRef` | Store mutable values or DOM references |
| `useContext` | Access context values |
| `useReducer` | Manage complex state transitions |
| Custom Hooks | Reuse stateful logic |

### Rules of Hooks

**Rule 1: Call Hooks only at the top level**

Do not call Hooks inside loops, conditions, or nested functions.

Incorrect:

```jsx
if (isLoggedIn) {
    const [user, setUser] = useState(null);
}
```

Correct:

```jsx
const [user, setUser] = useState(null);

if (isLoggedIn) {
    // Use user here.
}
```

**Rule 2: Call Hooks only from React functions**

Hooks can be called from:

- React functional components.
- Custom Hooks.

They should not be called from ordinary JavaScript functions.

**Rule 3: Keep Hook call order consistent**

React relies on the order of Hook calls to associate state and other Hook data with the correct component.

---

## 7. useState

`useState` is a React Hook used to add and manage state inside functional components.

### Syntax

```jsx
const [state, setState] = useState(initialValue);
```

Where:

- `state`: Current state value.
- `setState`: Function used to update state.
- `initialValue`: Initial state value.

### Example: Counter

```jsx
import { useState } from "react";

function Counter() {

    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>{count}</h2>

            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>

            <button onClick={() => setCount(count - 1)}>
                Decrement
            </button>
        </div>
    );
}
```

### Multiple State Variables

```jsx
function UserForm() {

    const [name, setName] = useState("");
    const [age, setAge] = useState(0);

    return (
        <div>
            <input
                value={name}
                onChange={event => setName(event.target.value)}
            />

            <input
                type="number"
                value={age}
                onChange={event => setAge(Number(event.target.value))}
            />

            <p>{name}</p>
            <p>{age}</p>
        </div>
    );
}
```

### Lazy Initialization

When calculating the initial state is expensive, pass an initializer function.

```jsx
const [users, setUsers] = useState(() => {
    return JSON.parse(localStorage.getItem("users") || "[]");
});
```

React calls the initializer to obtain the initial state. In development Strict Mode, React may call it twice to check for unintended side effects, so it should be pure.

### Functional State Update

```jsx
const [count, setCount] = useState(0);

setCount(previous => previous + 1);
```

Functional updates are useful when multiple updates depend on the previous state.

### Important Points

- State updates are scheduled; they do not immediately change the current render's state variable.
- React may batch multiple state updates.
- Updating state with the same value may allow React to skip rendering work.
- Never mutate state directly.
- State is associated with a component's position and identity in the React tree.

---

## 8. useEffect

`useEffect` is a React Hook used to synchronize a component with external systems.

Common use cases:

- Fetching data from APIs.
- Setting up subscriptions.
- Registering event listeners.
- Managing timers.
- Synchronizing with browser APIs.

### Syntax

```jsx
useEffect(() => {
    // Effect setup logic.

    return () => {
        // Cleanup logic.
    };
}, [dependencies]);
```

### 8.1 useEffect Without Dependency Array

```jsx
useEffect(() => {
    console.log("Effect executed");
});
```

Runs after every committed render.

### 8.2 useEffect With Empty Dependency Array

```jsx
useEffect(() => {
    console.log("Effect setup");

    return () => {
        console.log("Effect cleanup");
    };
}, []);
```

The Effect does not re-run because of ordinary prop or state updates. It runs its setup after mounting and cleanup when unmounting. Development Strict Mode may perform an additional setup-and-cleanup cycle.

### 8.3 useEffect With Dependencies

```jsx
const [userId, setUserId] = useState(1);

useEffect(() => {
    console.log("User ID changed:", userId);
}, [userId]);
```

The Effect re-runs when `userId` changes according to React's dependency comparison.

### Example: API Call

```jsx
import { useEffect, useState } from "react";

function Users() {

    const [users, setUsers] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {

        const controller = new AbortController();

        async function fetchUsers() {

            try {
                setLoading(true);
                setError(null);

                const response = await fetch(
                    "https://api.example.com/users",
                    { signal: controller.signal }
                );

                if (!response.ok) {
                    throw new Error("Failed to fetch users");
                }

                const data = await response.json();
                setUsers(data);

            } catch (err) {
                if (err.name !== "AbortError") {
                    setError(err.message);
                }
            } finally {
                if (!controller.signal.aborted) {
                    setLoading(false);
                }
            }
        }

        fetchUsers();

        return () => {
            controller.abort();
        };

    }, []);

    if (loading) return <p>Loading...</p>;
    if (error) return <p>{error}</p>;

    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

### Cleanup Function

Cleanup is used to release resources created by an Effect.

Example: Event listener.

```jsx
useEffect(() => {

    function handleResize() {
        console.log(window.innerWidth);
    }

    window.addEventListener("resize", handleResize);

    return () => {
        window.removeEventListener("resize", handleResize);
    };

}, []);
```

### Common useEffect Mistakes

**1. Missing dependencies**

```jsx
useEffect(() => {
    console.log(userId);
}, []);
```

If `userId` is reactive and the Effect needs its latest value, it should be included in the dependency array.

**2. Infinite rendering loop**

```jsx
useEffect(() => {
    setCount(count + 1);
}, [count]);
```

The Effect updates `count`, which changes its dependency and triggers the Effect again.

**3. Missing cleanup**

Forgetting to remove event listeners or clear timers can cause resource leaks and unexpected behavior.

**4. Using useEffect for derived state unnecessarily**

Instead of:

```jsx
const [firstName, setFirstName] = useState("Sumit");
const [lastName, setLastName] = useState("Kumar");
const [fullName, setFullName] = useState("");

useEffect(() => {
    setFullName(firstName + " " + lastName);
}, [firstName, lastName]);
```

Prefer:

```jsx
const fullName = firstName + " " + lastName;
```

Derived values generally should be calculated during rendering rather than stored in separate state.

### Important Interview Point

Use `useEffect` for synchronization with external systems, not as a default mechanism for every calculation or state update.

---

## 9. useMemo

`useMemo` is a React Hook used to cache the result of a calculation between renders.

It is useful when a calculation is expensive and its inputs do not change frequently.

### Syntax

```jsx
const cachedValue = useMemo(() => {
    return expensiveCalculation(value);
}, [value]);
```

React recalculates the value when a dependency changes.

### Example

```jsx
import { useMemo, useState } from "react";

function ProductList({ products }) {

    const [search, setSearch] = useState("");

    const filteredProducts = useMemo(() => {

        console.log("Filtering products");

        return products.filter(product =>
            product.name
                .toLowerCase()
                .includes(search.toLowerCase())
        );

    }, [products, search]);

    return (
        <div>
            <input
                value={search}
                onChange={event => setSearch(event.target.value)}
                placeholder="Search products"
            />

            {filteredProducts.map(product => (
                <p key={product.id}>{product.name}</p>
            ))}
        </div>
    );
}
```

The filtering calculation is reused when neither `products` nor `search` has changed.

### When to Use useMemo

- Expensive filtering or sorting operations.
- Complex calculations.
- Maintaining a stable object reference when it benefits a memoized child or another Hook.

### When Not to Use useMemo

- Simple calculations.
- Every variable by default.
- As a replacement for state.
- To make incorrect dependency logic work.

### Important Interview Point

`useMemo` caches a computed value. It is a performance optimization, not a correctness requirement. React may discard cached values in certain situations.

---

## 10. useCallback

`useCallback` is a React Hook used to cache a function definition between renders.

It is useful when function identity matters, such as when passing callbacks to memoized child components or using a function as a dependency of another Hook.

### Syntax

```jsx
const cachedFunction = useCallback(() => {
    // Function logic.
}, [dependencies]);
```

### Example

```jsx
import { useCallback, useState } from "react";

function Parent() {

    const [count, setCount] = useState(0);

    const handleClick = useCallback(() => {
        console.log("Button clicked");
    }, []);

    return (
        <div>
            <h2>{count}</h2>

            <button onClick={() => setCount(count + 1)}>
                Increment
            </button>

            <Child onClick={handleClick} />
        </div>
    );
}

const Child = React.memo(function Child({ onClick }) {

    console.log("Child rendered");

    return (
        <button onClick={onClick}>
            Child Button
        </button>
    );
});
```

Here:

- `useCallback` preserves the callback reference while its dependencies remain unchanged.
- `React.memo` can skip rendering the child when its props are unchanged.
- Without a stable callback reference, a newly created function could cause the memoized child to render again.

### useMemo vs useCallback

| useMemo | useCallback |
|---|---|
| Caches a calculated value | Caches a function definition |
| Returns the result of a calculation | Returns the function |
| Used for expensive calculations | Used when function identity matters |
| `useMemo(() => calculate(), [x])` | `useCallback(() => doSomething(), [x])` |

Conceptually:

```jsx
const value = useMemo(() => calculate(x), [x]);

const callback = useCallback(() => doSomething(x), [x]);
```

`useCallback(fn, dependencies)` is conceptually similar to `useMemo(() => fn, dependencies)`.

### Important Interview Point

Do not use `useCallback` for every event handler. It is useful when stable function identity provides a measurable benefit.

---

## 11. useRef

`useRef` is a React Hook used to store a mutable value that persists across renders without triggering a re-render when changed.

It is commonly used for:

- Accessing DOM elements.
- Storing timer IDs.
- Keeping previous values.
- Managing mutable values that do not affect rendering.

### Syntax

```jsx
const ref = useRef(initialValue);
```

The mutable value is stored in `ref.current`.

### Example 1: Accessing DOM Element

```jsx
import { useRef } from "react";

function SearchBox() {

    const inputRef = useRef(null);

    function focusInput() {
        inputRef.current.focus();
    }

    return (
        <div>
            <input ref={inputRef} type="text" />

            <button onClick={focusInput}>
                Focus Input
            </button>
        </div>
    );
}
```

### Example 2: Storing Previous Value

```jsx
import { useEffect, useRef, useState } from "react";

function Counter() {

    const [count, setCount] = useState(0);

    const previousCount = useRef();

    useEffect(() => {
        previousCount.current = count;
    }, [count]);

    return (
        <div>
            <h2>Current: {count}</h2>

            <h2>Previous: {previousCount.current}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>
        </div>
    );
}
```

### Example 3: Storing Timer ID

```jsx
import { useRef } from "react";

function Timer() {

    const timerRef = useRef(null);

    function startTimer() {
        timerRef.current = setInterval(() => {
            console.log("Timer running");
        }, 1000);
    }

    function stopTimer() {
        clearInterval(timerRef.current);
    }

    return (
        <>
            <button onClick={startTimer}>Start</button>
            <button onClick={stopTimer}>Stop</button>
        </>
    );
}
```

In production code, clean up the timer when the component unmounts.

### useRef vs useState

| useRef | useState |
|---|---|
| Stores mutable values | Stores component state |
| Changing `.current` does not trigger a re-render | Updating state schedules a re-render |
| Useful for DOM references and timer IDs | Useful for data displayed in UI |
| Value persists across renders | State persists across renders |

### Important Interview Point

Use `useRef` when a value must persist between renders but changing it should not update the UI. Use state when a change must be reflected in the UI.

---

## 12. useContext

`useContext` is a React Hook used to access values provided by a Context.

Context helps share data across multiple components without passing props through every intermediate component.

This problem is commonly known as prop drilling.

### Example Without Context: Prop Drilling

```jsx
function App() {
    const user = {
        name: "Sumit"
    };

    return <Dashboard user={user} />;
}

function Dashboard({ user }) {
    return <Profile user={user} />;
}

function Profile({ user }) {
    return <h2>{user.name}</h2>;
}
```

The `Dashboard` component only forwards the user data.

### Example With Context

```jsx
import {
    createContext,
    useContext
} from "react";

const UserContext = createContext(null);

function App() {

    const user = {
        name: "Sumit",
        role: "Developer"
    };

    return (
        <UserContext.Provider value={user}>
            <Dashboard />
        </UserContext.Provider>
    );
}

function Dashboard() {
    return <Profile />;
}

function Profile() {

    const user = useContext(UserContext);

    return (
        <div>
            <h2>{user.name}</h2>
            <p>{user.role}</p>
        </div>
    );
}
```

### Context with State

Context can be combined with state to share data and update functions.

```jsx
import {
    createContext,
    useContext,
    useState
} from "react";

const ThemeContext = createContext(null);

function ThemeProvider({ children }) {

    const [theme, setTheme] = useState("light");

    const value = {
        theme,
        setTheme
    };

    return (
        <ThemeContext.Provider value={value}>
            {children}
        </ThemeContext.Provider>
    );
}

function Header() {

    const { theme, setTheme } = useContext(ThemeContext);

    return (
        <div>
            <h2>Current Theme: {theme}</h2>

            <button
                onClick={() =>
                    setTheme(previous =>
                        previous === "light" ? "dark" : "light"
                    )
                }
            >
                Toggle Theme
            </button>
        </div>
    );
}
```

### Common Context Use Cases

- Authentication information.
- Current user details.
- Application theme.
- Language preferences.
- Shared configuration.
- Feature flags.

### Context Limitations

- Context is not automatically a complete state management solution.
- Components consuming a context can re-render when its provided value changes.
- Large, frequently changing context values can cause unnecessary rendering.
- Splitting contexts by responsibility can improve performance.
- `useMemo` can help stabilize a provider value when appropriate, but it does not eliminate all context-driven re-renders.

### Context vs Redux

| Context API | Redux |
|---|---|
| Built into React | External state management library |
| Suitable for sharing relatively simple application data | Suitable for complex shared state and workflows |
| No built-in middleware architecture | Supports middleware and structured side effects |
| Provider-based data sharing | Centralized store and reducers |
| Less setup for simple cases | More structure and tooling |

---

## 13. Custom Hooks

A Custom Hook is a JavaScript function whose name starts with `use` and which can call other React Hooks.

Custom Hooks allow developers to reuse stateful logic across components.

They do not share the same state instance automatically. Each component calling a custom Hook gets its own Hook state unless the Hook uses a shared external store or context.

### Example: useCounter

```jsx
import { useState } from "react";

function useCounter(initialValue = 0) {

    const [count, setCount] = useState(initialValue);

    const increment = () => {
        setCount(previous => previous + 1);
    };

    const decrement = () => {
        setCount(previous => previous - 1);
    };

    const reset = () => {
        setCount(initialValue);
    };

    return {
        count,
        increment,
        decrement,
        reset
    };
}
```

Using the Custom Hook:

```jsx
function Counter() {

    const {
        count,
        increment,
        decrement,
        reset
    } = useCounter(0);

    return (
        <div>
            <h2>{count}</h2>

            <button onClick={increment}>Increment</button>
            <button onClick={decrement}>Decrement</button>
            <button onClick={reset}>Reset</button>
        </div>
    );
}
```

### Example: useFetch

```jsx
import { useEffect, useState } from "react";

function useFetch(url) {

    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {

        const controller = new AbortController();

        async function fetchData() {

            try {
                setLoading(true);
                setError(null);

                const response = await fetch(url, {
                    signal: controller.signal
                });

                if (!response.ok) {
                    throw new Error("API request failed");
                }

                const result = await response.json();

                setData(result);

            } catch (err) {

                if (err.name !== "AbortError") {
                    setError(err.message);
                }

            } finally {

                if (!controller.signal.aborted) {
                    setLoading(false);
                }
            }
        }

        fetchData();

        return () => controller.abort();

    }, [url]);

    return {
        data,
        loading,
        error
    };
}
```

Usage:

```jsx
function Users() {

    const {
        data,
        loading,
        error
    } = useFetch("/api/users");

    if (loading) return <p>Loading...</p>;

    if (error) return <p>{error}</p>;

    return (
        <ul>
            {data?.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

### Benefits of Custom Hooks

- Reuse stateful logic.
- Reduce code duplication.
- Separate business logic from UI.
- Improve maintainability.
- Make components easier to test and understand.

### Important Interview Point

Custom Hooks share logic, not automatically shared state. For shared state, use Context, an external store, or another suitable state management mechanism.

---

## 14. Controlled vs Uncontrolled Components

This concept is especially important when working with forms in React.

### 14.1 Controlled Components

A controlled component is a form element whose value is managed by React state.

React state is the source of truth.

Example:

```jsx
import { useState } from "react";

function LoginForm() {

    const [email, setEmail] = useState("");

    function handleSubmit(event) {
        event.preventDefault();

        console.log(email);
    }

    return (
        <form onSubmit={handleSubmit}>

            <input
                type="email"
                value={email}
                onChange={event => setEmail(event.target.value)}
            />

            <button type="submit">
                Login
            </button>

        </form>
    );
}
```

Here, every input change updates React state.

### 14.2 Uncontrolled Components

An uncontrolled component stores its current value in the DOM rather than React state.

React can access the value using a ref.

Example:

```jsx
import { useRef } from "react";

function LoginForm() {

    const emailRef = useRef(null);

    function handleSubmit(event) {

        event.preventDefault();

        console.log(emailRef.current.value);
    }

    return (
        <form onSubmit={handleSubmit}>

            <input
                type="email"
                ref={emailRef}
                defaultValue=""
            />

            <button type="submit">
                Login
            </button>

        </form>
    );
}
```

### Controlled vs Uncontrolled

| Controlled | Uncontrolled |
|---|---|
| Value managed by React state | Value managed by DOM |
| Uses `value` or `checked` | Commonly uses `defaultValue` or `defaultChecked` |
| Uses `onChange` to update state | Uses refs to read the current value |
| Easy to implement validation while typing | Useful for simple forms |
| React controls the input value | DOM controls the input value |

### When to Use Controlled Components

- Login and registration forms.
- Dynamic validation.
- Conditional form fields.
- Search filters.
- Multi-step forms.
- Forms where UI changes based on input.

### When to Use Uncontrolled Components

- Simple forms.
- Integrating with non-React libraries.
- Reading values only when submitting.
- File inputs, which are generally accessed through refs because browsers restrict programmatic setting of their values.

### Important Interview Point

For controlled inputs, use `value` and `onChange`. For uncontrolled inputs, use `defaultValue` and refs when you need to read the DOM value.

---

## 15. Conditional Rendering

Conditional rendering means displaying different UI elements based on conditions.

React supports normal JavaScript conditional expressions inside JSX.

### 15.1 Using if-else

```jsx
function Dashboard({ isLoggedIn }) {

    if (isLoggedIn) {
        return <h2>Welcome User</h2>;
    }

    return <h2>Please Login</h2>;
}
```

### 15.2 Using Ternary Operator

```jsx
function Dashboard({ isLoggedIn }) {

    return (
        <div>
            {isLoggedIn
                ? <h2>Welcome User</h2>
                : <h2>Please Login</h2>
            }
        </div>
    );
}
```

### 15.3 Using Logical AND

```jsx
function Notifications({ count }) {

    return (
        <div>
            {count > 0 && (
                <p>You have {count} notifications</p>
            )}
        </div>
    );
}
```

Be careful with numeric conditions:

```jsx
{count && <p>Notifications available</p>}
```

If `count` is `0`, React may render the number `0`.

Safer:

```jsx
{count > 0 && <p>Notifications available</p>}
```

### 15.4 Using Switch Statement

```jsx
function OrderStatus({ status }) {

    switch (status) {

        case "PENDING":
            return <p>Order is pending</p>;

        case "PROCESSING":
            return <p>Order is processing</p>;

        case "COMPLETED":
            return <p>Order completed</p>;

        default:
            return <p>Unknown status</p>;
    }
}
```

### Real-World Use Cases

- Show login or logout screens.
- Display loading indicators.
- Show API error messages.
- Render role-based UI.
- Display different order statuses.
- Conditionally enable buttons.

---

## 16. List Rendering and Keys

React uses JavaScript array methods such as `map()` to render lists of components or elements.

### Example

```jsx
function Users() {

    const users = [
        { id: 1, name: "Sumit" },
        { id: 2, name: "Rahul" },
        { id: 3, name: "Amit" }
    ];

    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>
                    {user.name}
                </li>
            ))}
        </ul>
    );
}
```

### Why Are Keys Important?

Keys help React identify which list items:

- Were added.
- Were removed.
- Were updated.
- Changed their position.

React uses keys during reconciliation to match items between renders.

### Correct Key

```jsx
{users.map(user => (
    <UserCard
        key={user.id}
        user={user}
    />
))}
```

### Incorrect Key: Array Index

```jsx
{users.map((user, index) => (
    <UserCard
        key={index}
        user={user}
    />
))}
```

Using array indexes can cause incorrect component state to be associated with an item when items are inserted, removed, or reordered.

### Best Practices for Keys

- Prefer stable and unique IDs.
- Keys should be unique among siblings.
- Do not generate random keys during rendering.
- Avoid array indexes for dynamic lists.
- Keys are special React attributes and are not passed to the component as ordinary props.

If the child needs the ID, pass it separately:

```jsx
<UserCard
    key={user.id}
    id={user.id}
    user={user}
/>
```

### Rendering Empty Lists

```jsx
function Users({ users }) {

    if (users.length === 0) {
        return <p>No users found</p>;
    }

    return (
        <ul>
            {users.map(user => (
                <li key={user.id}>{user.name}</li>
            ))}
        </ul>
    );
}
```

### Important Interview Point

Keys are essential for efficient and correct reconciliation of dynamic lists. They help React preserve component identity across updates.

---

## 17. Component Composition

Component composition means building complex user interfaces by combining smaller, reusable components.

Instead of creating one large component, divide the UI into logical components.

### Example

```jsx
function Header() {
    return <h1>Employee Management System</h1>;
}

function Sidebar() {
    return <aside>Navigation Menu</aside>;
}

function EmployeeList() {
    return <main>Employee Records</main>;
}

function Footer() {
    return <footer>Copyright 2026</footer>;
}

function App() {

    return (
        <div>
            <Header />

            <div className="layout">
                <Sidebar />
                <EmployeeList />
            </div>

            <Footer />
        </div>
    );
}
```

### Composition Using props.children

`props.children` allows a component to receive and render content placed between its opening and closing tags.

Example:

```jsx
function Card({ title, children }) {

    return (
        <div className="card">
            <h2>{title}</h2>

            <div className="card-content">
                {children}
            </div>
        </div>
    );
}
```

Usage:

```jsx
function App() {

    return (
        <Card title="Employee Details">
            <p>Name: Sumit</p>
            <p>Role: Developer</p>
            <button>View Profile</button>
        </Card>
    );
}
```

### Composition with Multiple Slots

A component can receive different UI sections through props.

```jsx
function DashboardLayout({
    header,
    sidebar,
    content
}) {

    return (
        <div>
            <header>{header}</header>

            <div className="layout">
                <aside>{sidebar}</aside>
                <main>{content}</main>
            </div>
        </div>
    );
}
```

Usage:

```jsx
function App() {

    return (
        <DashboardLayout
            header={<h1>Dashboard</h1>}
            sidebar={<p>Navigation</p>}
            content={<p>Dashboard Content</p>}
        />
    );
}
```

### Benefits of Component Composition

- Improves reusability.
- Reduces code duplication.
- Makes components easier to maintain.
- Separates UI responsibilities.
- Supports flexible layouts.
- Improves readability and testing.

### Composition vs Inheritance

React recommends composition over inheritance for reusing component behavior and UI structure.

| Composition | Inheritance |
|---|---|
| Combines smaller components | Extends a parent class |
| Uses props and children | Uses class inheritance |
| Flexible UI reuse | Can create tightly coupled hierarchies |
| Common React design approach | Rarely needed for React component reuse |

---

## 18. React Rendering and Re-rendering

Understanding re-rendering is important for React performance and interviews.

A component may render again when:

1. Its state changes.
2. Its parent renders and React renders the child as part of the update.
3. A context value it consumes changes.
4. An external store subscription it uses reports an update.

### Example

```jsx
import { useState } from "react";

function Parent() {

    const [count, setCount] = useState(0);

    console.log("Parent rendered");

    return (
        <div>
            <h2>{count}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>

            <Child />
        </div>
    );
}

function Child() {

    console.log("Child rendered");

    return <p>Child Component</p>;
}
```

When `count` changes, the parent renders again. The child can also render as part of the parent's update.

### Preventing Unnecessary Rendering

React provides:

- `React.memo()` for memoizing components based on props.
- `useMemo()` for caching calculated values.
- `useCallback()` for caching function definitions.

Example:

```jsx
const UserCard = React.memo(function UserCard({ user }) {

    console.log("UserCard rendered");

    return <h2>{user.name}</h2>;
});
```

`React.memo` can skip rendering when the props are unchanged according to its comparison. It does not prevent rendering when the component's own state or consumed context changes.

### Important Interview Point

A re-render does not necessarily mean the browser DOM is fully updated. React reconciles the rendered result and commits the necessary changes.

---

## 19. Practical React Example: Employee Management Component

This example combines several React fundamentals.

```jsx
import {
    useState,
    useMemo
} from "react";

function EmployeeManagement() {

    const [employees, setEmployees] = useState([
        {
            id: 1,
            name: "Sumit",
            role: "Java Developer"
        },
        {
            id: 2,
            name: "Rahul",
            role: "Frontend Developer"
        },
        {
            id: 3,
            name: "Amit",
            role: "Backend Developer"
        }
    ]);

    const [search, setSearch] = useState("");

    const [newName, setNewName] = useState("");

    const filteredEmployees = useMemo(() => {

        return employees.filter(employee =>
            employee.name
                .toLowerCase()
                .includes(search.toLowerCase())
        );

    }, [employees, search]);

    function addEmployee() {

        if (!newName.trim()) {
            return;
        }

        const employee = {
            id: crypto.randomUUID(),
            name: newName,
            role: "New Employee"
        };

        setEmployees(previous => [
            ...previous,
            employee
        ]);

        setNewName("");
    }

    function deleteEmployee(id) {

        setEmployees(previous =>
            previous.filter(employee => employee.id !== id)
        );
    }

    return (
        <div>

            <h1>Employee Management</h1>

            <input
                placeholder="Search employee"
                value={search}
                onChange={event => setSearch(event.target.value)}
            />

            <input
                placeholder="Employee name"
                value={newName}
                onChange={event => setNewName(event.target.value)}
            />

            <button onClick={addEmployee}>
                Add Employee
            </button>

            {filteredEmployees.length === 0 ? (

                <p>No employees found</p>

            ) : (

                <ul>
                    {filteredEmployees.map(employee => (

                        <li key={employee.id}>

                            <strong>{employee.name}</strong>

                            <span> - {employee.role}</span>

                            <button
                                onClick={() => deleteEmployee(employee.id)}
                            >
                                Delete
                            </button>

                        </li>

                    ))}
                </ul>
            )}

        </div>
    );
}

export default EmployeeManagement;
```

### Concepts Used

| Concept | Implementation |
|---|---|
| Functional component | `EmployeeManagement` |
| JSX | UI markup |
| State | `useState` |
| Controlled components | Search and employee name inputs |
| Event handling | `onClick`, `onChange` |
| List rendering | `map()` |
| Keys | `employee.id` |
| Conditional rendering | Ternary operator |
| Immutable updates | Spread operator and `filter()` |
| Performance optimization | `useMemo` |
| Props | Can be used to extract reusable employee components |

---

## 20. React Integration with Spring Boot Backend

In a Java Full Stack application, React commonly communicates with Spring Boot through REST APIs.

### Architecture

```text
React Frontend
      |
      | HTTP Request (Axios / Fetch)
      |
      v
Spring Boot REST Controller
      |
      v
Service Layer
      |
      v
Repository Layer
      |
      v
Database
```

### Spring Boot API

```java
@RestController
@RequestMapping("/api/employees")
public class EmployeeController {

    private final EmployeeService employeeService;

    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }

    @GetMapping
    public List<EmployeeDto> getEmployees() {
        return employeeService.getAllEmployees();
    }
}
```

### React API Integration

```jsx
import { useEffect, useState } from "react";

function Employees() {

    const [employees, setEmployees] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);

    useEffect(() => {

        const controller = new AbortController();

        async function loadEmployees() {

            try {

                const response = await fetch(
                    "http://localhost:8080/api/employees",
                    {
                        signal: controller.signal
                    }
                );

                if (!response.ok) {
                    throw new Error("Unable to fetch employees");
                }

                const data = await response.json();

                setEmployees(data);

            } catch (err) {

                if (err.name !== "AbortError") {
                    setError(err.message);
                }

            } finally {

                if (!controller.signal.aborted) {
                    setLoading(false);
                }
            }
        }

        loadEmployees();

        return () => controller.abort();

    }, []);

    if (loading) return <p>Loading...</p>;

    if (error) return <p>{error}</p>;

    return (
        <div>
            <h2>Employees</h2>

            {employees.map(employee => (
                <p key={employee.id}>
                    {employee.name}
                </p>
            ))}
        </div>
    );
}
```

### Important Integration Concepts

- React communicates with Spring Boot using HTTP.
- Spring Boot exposes REST endpoints.
- React handles UI rendering and client-side interactions.
- Spring Boot handles business logic and persistence.
- Authentication can use access tokens and refresh-token workflows.
- Authorization must be enforced on the backend, even when React hides restricted UI elements.
- Configure CORS appropriately when frontend and backend run on different origins.
- Use environment-specific configuration for API base URLs.
- Validate data on both frontend and backend.

---

## 21. Common React Interview Questions and Answers

### Q1. What is React?

React is a JavaScript library for building user interfaces using reusable, component-based architecture.

### Q2. What is JSX?

JSX is a JavaScript syntax extension that allows developers to write HTML-like markup inside JavaScript.

### Q3. What is the difference between props and state?

Props are read-only data passed from a parent to a child component, whereas state is data managed by a component and updated through state setter functions.

### Q4. What are React Hooks?

Hooks are functions that allow functional components to use React features such as state, Effects, refs, and context.

### Q5. What is useState?

`useState` is a Hook used to manage component state. It returns the current state and a setter function.

### Q6. What is useEffect?

`useEffect` synchronizes a component with external systems, such as APIs, subscriptions, event listeners, and timers.

### Q7. What is the difference between useEffect and useMemo?

`useEffect` is used for synchronization with external systems. `useMemo` caches the result of a calculation to avoid unnecessary recalculation.

### Q8. What is the difference between useMemo and useCallback?

`useMemo` caches a calculated value, while `useCallback` caches a function definition.

### Q9. What is useRef?

`useRef` stores a mutable value that persists across renders without triggering a re-render when changed.

### Q10. What is useContext?

`useContext` allows a component to consume a value provided by a Context, helping avoid prop drilling.

### Q11. What is prop drilling?

Prop drilling occurs when data is passed through multiple intermediate components that do not need the data themselves.

Context or a state management solution can help avoid excessive prop drilling.

### Q12. What is a Custom Hook?

A Custom Hook is a JavaScript function starting with `use` that combines React Hooks to reuse stateful logic.

### Q13. What is the difference between controlled and uncontrolled components?

Controlled components use React state to manage form values. Uncontrolled components keep values in the DOM and are generally accessed through refs.

### Q14. Why are keys required in React lists?

Keys help React identify list items across renders, allowing it to reconcile insertions, removals, and reordering correctly.

### Q15. Why should we avoid using array indexes as keys?

When list items are inserted, deleted, or reordered, indexes can change. This can cause React to associate component state with the wrong item.

### Q16. What is component composition?

Component composition is the process of combining smaller components to build larger and more complex interfaces.

### Q17. What happens when state changes?

React schedules a re-render. It executes the component again, reconciles the result with the previous render, and commits the necessary changes.

### Q18. Does changing useRef trigger a re-render?

No. Changing `ref.current` does not itself trigger a re-render.

### Q19. Can we call Hooks inside conditions?

No. Hooks must be called at the top level of React components or custom Hooks to preserve their call order.

### Q20. Does useEffect run before or after rendering?

The component renders and React commits the update first. A normal `useEffect` generally runs after the commit, with exact timing depending on the type of update and browser scheduling.

### Q21. What is React.memo?

`React.memo` is a higher-order component that can skip re-rendering a component when its props are unchanged according to its comparison.

### Q22. What is the difference between React.memo and useMemo?

`React.memo` memoizes a component's rendering based on props, while `useMemo` caches a calculated value inside a component.

### Q23. Is React Context a replacement for Redux?

Not always. Context is useful for sharing values across a component tree. Redux provides a more structured state management approach with reducers, middleware, and development tools.

### Q24. What is the Virtual DOM?

The Virtual DOM is a conceptual in-memory representation of the UI. React uses rendering and reconciliation to determine which DOM changes need to be committed.

### Q25. What is reconciliation?

Reconciliation is the process React uses to compare the new rendered tree with the previous one and determine the necessary updates.

---

## 22. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| React | JavaScript library for building user interfaces |
| JSX | JavaScript syntax extension for UI markup |
| Functional Component | Function returning React elements |
| Props | Read-only inputs from parent |
| State | Component-managed data |
| Lifecycle | Mounting, updating, unmounting |
| Hooks | Functions for using React features |
| useState | Manages state |
| useEffect | Synchronizes with external systems |
| useMemo | Caches calculated values |
| useCallback | Caches function definitions |
| useRef | Stores mutable values without re-rendering |
| useContext | Consumes context values |
| Custom Hook | Reusable stateful logic |
| Controlled Component | Form value managed by React |
| Uncontrolled Component | Form value managed by DOM |
| Conditional Rendering | Displays UI based on conditions |
| List Rendering | Uses methods such as `map()` |
| Keys | Identify list items across renders |
| Composition | Combines smaller components |
| React.memo | Can skip rendering when props are unchanged |

## 23. Important Topics to Master for SDE-2 Interviews

1. Explain how React renders and re-renders components.
2. Understand state batching and functional state updates.
3. Explain `useEffect` dependency arrays and cleanup.
4. Understand stale closures and missing dependencies.
5. Differentiate `useMemo`, `useCallback`, and `React.memo`.
6. Understand controlled forms and validation.
7. Explain Context API and prop drilling.
8. Design reusable Custom Hooks.
9. Understand list keys and reconciliation.
10. Integrate React with Spring Boot REST APIs.
11. Handle loading, error, and empty states.
12. Understand frontend authentication and backend authorization.





# 5.4 Advanced React

## 1. Virtual DOM

The Virtual DOM (VDOM) is an in-memory representation of the UI that React uses to describe what should appear on the screen.

Instead of directly manipulating the browser DOM for every state change, React renders components, calculates the required updates, and commits the necessary changes to the actual DOM.

### How Virtual DOM Works

1. A React component renders and produces a React element tree.
2. React creates or updates its internal representation of the UI.
3. When state or props change, React renders the component again.
4. React compares the new output with the previous output through reconciliation.
5. React commits the necessary DOM changes.

### Example

```jsx
import { useState } from "react";

function Counter() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Counter: {count}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>
        </div>
    );
}
```

When the button is clicked:

- React schedules a state update.
- The component renders with the new count.
- React determines which parts of the UI need updating.
- The DOM is updated with the necessary changes.

React does not recreate the entire browser DOM for every update.

### Virtual DOM vs Real DOM

| Virtual DOM | Real DOM |
|---|---|
| In-memory representation of UI | Actual browser document structure |
| Managed by React | Managed by the browser |
| Used during React rendering and reconciliation | Displays the actual webpage |
| Updates are calculated before committing DOM changes | DOM mutations directly affect the document |
| Represents UI elements and their properties | Contains actual DOM nodes |

### Advantages

- Provides a declarative approach to UI development.
- Helps React calculate necessary DOM updates.
- Supports component-based rendering.
- Makes UI updates easier to reason about.

### Important Interview Point

The Virtual DOM is not automatically faster than every direct DOM operation. Its main benefit is providing React with a consistent abstraction for rendering and updating complex user interfaces.

---

## 2. Reconciliation

Reconciliation is the process React uses to determine how the new rendered UI differs from the previous rendered UI.

React uses reconciliation to identify which parts of the component tree need updating.

### Reconciliation Process

```text
State / Props Change
        |
        v
Component Re-render
        |
        v
New React Element Tree
        |
        v
Reconciliation
        |
        v
Determine Required Changes
        |
        v
Commit Phase
        |
        v
Update Browser DOM
```

### React's Reconciliation Heuristics

React uses practical heuristics rather than comparing every possible tree structure exhaustively.

#### 1. Different Element Types

If the element type changes, React generally replaces the old subtree with a new one.

Example:

```jsx
function App({ isAdmin }) {

    return isAdmin
        ? <AdminDashboard />
        : <UserDashboard />;
}
```

Switching between these component types causes React to replace the corresponding subtree.

#### 2. Same Element Type

If the element type remains the same, React generally updates its changed properties.

Example:

```jsx
function App({ color }) {

    return (
        <h1 className={color}>
            Welcome
        </h1>
    );
}
```

When `color` changes, React can update the relevant DOM property without replacing the entire element.

#### 3. Keys in Lists

Keys help React identify which list items remain the same between renders.

```jsx
function EmployeeList({ employees }) {

    return (
        <ul>
            {employees.map(employee => (
                <li key={employee.id}>
                    {employee.name}
                </li>
            ))}
        </ul>
    );
}
```

When an employee is inserted, removed, or reordered, stable keys help React match the correct items.

### Why Keys Matter

Consider:

```jsx
const users = [
    { id: 1, name: "Amit" },
    { id: 2, name: "Rahul" },
    { id: 3, name: "Sumit" }
];
```

If the first item is removed, array indexes change. Using indexes as keys may cause component-local state to be associated with the wrong user.

Using stable IDs avoids this problem.

### Reconciliation vs Rendering

| Rendering | Reconciliation |
|---|---|
| Executes component logic to produce React elements | Determines how the new output differs from the previous output |
| Produces a description of the UI | Calculates the necessary updates |
| Can occur without DOM mutations | Helps determine what needs to be committed |

### Important Interview Point

Reconciliation is not the same as updating the DOM. React first calculates the required changes and then commits the necessary updates.

---

## 3. Fiber Architecture

React Fiber is React's internal architecture for managing rendering work.

It was introduced in React 16 to make rendering more flexible and support capabilities such as prioritizing, pausing, resuming, and abandoning rendering work.

Fiber is fundamental to modern React rendering.

### Why Fiber Was Introduced

Earlier React rendering used a largely synchronous recursive reconciliation approach.

For large component trees, extensive rendering work could occupy the main thread and make the interface less responsive.

Fiber introduced a model where React can break rendering work into smaller units and schedule that work according to priority.

### What Is a Fiber?

A Fiber represents a unit of work associated with a React component or other React element.

React maintains internal Fiber nodes that contain information such as:

- Component or element type.
- Pending and memoized props.
- State and Hook information.
- Parent, child, and sibling relationships.
- Effects and flags describing required work.
- References to alternate Fiber nodes.

### Fiber Tree

A simplified Fiber tree:

```text
App
 |
 +---- Header
 |
 +---- Dashboard
 |       |
 |       +---- Sidebar
 |       |
 |       +---- EmployeeList
 |                 |
 |                 +---- EmployeeCard
 |
 +---- Footer
```

React uses internal relationships to traverse and process the tree.

### Current and Work-in-Progress Trees

React conceptually maintains two versions of the Fiber tree:

1. **Current tree:** Represents the UI currently committed to the screen.
2. **Work-in-progress tree:** Represents the next version React is preparing.

When rendering work completes successfully, React commits the appropriate changes and the work-in-progress tree becomes the current tree.

### Fiber Rendering Process

```text
Update Scheduled
       |
       v
Create Work-in-Progress Tree
       |
       v
Render / Reconciliation Work
       |
       v
Calculate Changes
       |
       v
Commit Phase
       |
       v
Browser DOM Updated
```

### Important Fiber Capabilities

- Interruptible rendering work.
- Scheduling based on update priority.
- Reusing completed rendering work where appropriate.
- Supporting concurrent rendering.
- Separating render work from commit work.

### Fiber vs Virtual DOM

| Fiber | Virtual DOM |
|---|---|
| Internal React architecture | Conceptual representation of UI |
| Manages rendering work and scheduling | Describes the rendered UI |
| Supports prioritization and interruptible rendering | Helps determine UI differences |
| Uses Fiber nodes and internal tree structures | Commonly refers to React element representations |

### Important Interview Point

Fiber is not another name for the Virtual DOM. It is React's internal reconciliation and scheduling architecture.

---

## 4. React Rendering Lifecycle

React rendering involves several important stages.

For modern React applications, understanding the render phase, commit phase, and post-commit Effects is essential.

### 4.1 Trigger Phase

Rendering work can be triggered by:

- Initial mounting.
- State updates.
- Parent component rendering.
- Context changes.
- External store updates.

Example:

```jsx
const [count, setCount] = useState(0);

setCount(count + 1);
```

The state update schedules React to render the component again.

### 4.2 Render Phase

During the render phase:

- React executes component functions.
- React calculates the next UI tree.
- React performs reconciliation.
- React determines the necessary changes.

The render phase should remain pure.

React may restart, interrupt, or abandon rendering work before committing it.

Do not perform side effects directly during rendering.

Incorrect:

```jsx
function Counter() {

    const [count, setCount] = useState(0);

    // Incorrect: side effect during rendering.
    localStorage.setItem("count", count);

    return <h2>{count}</h2>;
}
```

Correct:

```jsx
function Counter() {

    const [count, setCount] = useState(0);

    useEffect(() => {
        localStorage.setItem("count", count);
    }, [count]);

    return <h2>{count}</h2>;
}
```

### 4.3 Commit Phase

During the commit phase, React applies the necessary changes to the host environment, such as the browser DOM.

It also handles relevant ref updates and layout-related lifecycle work.

### 4.4 Effects Phase

After the DOM commit, React handles Effects.

- `useLayoutEffect` runs synchronously after DOM mutations and before the browser repaints.
- `useEffect` generally runs after the browser has had an opportunity to paint, although timing can vary depending on the update.

### Rendering Lifecycle Diagram

```text
Initial Render / Update
          |
          v
     Render Phase
          |
          v
   Reconciliation
          |
          v
     Commit Phase
          |
          +--------------------+
          |                    |
          v                    v
   DOM Mutations          Ref Updates
          |
          v
      Browser Paint
          |
          v
      useEffect
```

This is a simplified model. `useLayoutEffect` runs after DOM mutations but before repaint, and React may perform additional work depending on the update.

### Important Interview Point

The render phase calculates what should change. The commit phase applies the changes. Rendering should be pure because React may execute rendering work more than once.

---

## 5. React.memo

`React.memo` is a higher-order component used to memoize a functional component.

It can skip rendering a component when its props are unchanged according to a comparison function.

### Syntax

```jsx
const MemoizedComponent = React.memo(Component);
```

### Example Without React.memo

```jsx
import { useState } from "react";

function Child({ name }) {

    console.log("Child rendered");

    return <h2>{name}</h2>;
}

function Parent() {

    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Count: {count}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>

            <Child name="Sumit" />
        </div>
    );
}
```

When the parent state changes, the child is also rendered as part of the parent update.

### Example With React.memo

```jsx
import React, { useState } from "react";

const Child = React.memo(function Child({ name }) {

    console.log("Child rendered");

    return <h2>{name}</h2>;
});

function Parent() {

    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Count: {count}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>

            <Child name="Sumit" />
        </div>
    );
}
```

Since the `name` prop remains unchanged, React can skip rendering the child.

### Custom Comparison Function

React.memo supports a custom comparison function.

```jsx
const EmployeeCard = React.memo(
    function EmployeeCard({ employee }) {
        return <h2>{employee.name}</h2>;
    },

    (previousProps, nextProps) => {
        return previousProps.employee.id === nextProps.employee.id
            && previousProps.employee.name === nextProps.employee.name;
    }
);
```

The comparison function returns:

- `true`: Props are considered equal, so React can skip rendering.
- `false`: Props are considered different, so React renders the component.

Be careful: the comparison must account for every prop that affects the rendered output.

### When React.memo May Not Help

1. When props change on every render.
2. When the component is very inexpensive to render.
3. When object or function references are recreated unnecessarily.
4. When the component consumes changing context.
5. When its own state changes.

### Important Interview Point

`React.memo` is a performance optimization, not a guarantee that a component will never render again.

---

## 6. State Management

State management is the process of storing, updating, and sharing application data.

React applications typically use multiple levels of state management depending on the requirements.

### Types of State

#### 1. Local Component State

State used by an individual component.

Examples:

- Modal visibility.
- Input values.
- Selected tab.
- Dropdown state.

```jsx
const [isOpen, setIsOpen] = useState(false);
```

#### 2. Shared or Global Client State

State needed by multiple components across an application.

Examples:

- Logged-in user information.
- Shopping cart.
- Theme.
- Permissions.
- Application preferences.

Possible solutions:

- Context API.
- Redux Toolkit.
- Zustand.
- Other external state management libraries.

#### 3. Server State

Data that originates from a backend and must be fetched, cached, synchronized, or invalidated.

Examples:

- Employee records.
- Product information.
- Order history.
- Compliance reports.

Common solutions:

- TanStack Query.
- RTK Query.
- SWR.

### Choosing a State Management Solution

| Requirement | Suitable Approach |
|---|---|
| Simple component state | useState |
| Complex local state transitions | useReducer |
| Share data across components | Context API |
| Complex global client state | Redux Toolkit |
| API fetching and caching | TanStack Query |
| Redux-based API caching | RTK Query |

### State Management Best Practices

- Keep state as close as possible to the components that use it.
- Avoid unnecessary global state.
- Avoid duplicating the same data in multiple stores.
- Keep state updates predictable.
- Use immutable updates.
- Separate server state from client state.
- Choose tools based on actual application complexity.

---

## 7. Context API

Context API allows React components to share data without passing props through every intermediate component.

It is useful for application-wide or subtree-wide data.

### Creating Context

```jsx
import {
    createContext,
    useContext,
    useState
} from "react";

const AuthContext = createContext(null);
```

### Creating Provider

```jsx
function AuthProvider({ children }) {

    const [user, setUser] = useState(null);

    const login = (userData) => {
        setUser(userData);
    };

    const logout = () => {
        setUser(null);
    };

    const value = {
        user,
        login,
        logout
    };

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
}
```

### Consuming Context

```jsx
function Profile() {

    const { user, logout } = useContext(AuthContext);

    if (!user) {
        return <p>Please log in</p>;
    }

    return (
        <div>
            <h2>{user.name}</h2>

            <button onClick={logout}>
                Logout
            </button>
        </div>
    );
}
```

### Wrapping Application

```jsx
function App() {

    return (
        <AuthProvider>
            <Profile />
        </AuthProvider>
    );
}
```

### Context Performance Considerations

When a provider's value changes, components consuming that context are notified and may re-render.

Example of stabilizing a provider value:

```jsx
import {
    createContext,
    useCallback,
    useMemo,
    useState
} from "react";

const AuthContext = createContext(null);

function AuthProvider({ children }) {

    const [user, setUser] = useState(null);

    const logout = useCallback(() => {
        setUser(null);
    }, []);

    const value = useMemo(() => ({
        user,
        setUser,
        logout
    }), [user, logout]);

    return (
        <AuthContext.Provider value={value}>
            {children}
        </AuthContext.Provider>
    );
}
```

### Context API Advantages

- Built into React.
- Reduces prop drilling.
- Easy to implement.
- Useful for shared configuration.
- No additional state management dependency is required.

### Context API Limitations

- Not designed as a complete server-state management solution.
- Context changes can trigger many consumer re-renders.
- Complex update logic may become difficult to maintain.
- Large applications may benefit from dedicated state management tools.

---

## 8. Redux Toolkit

Redux Toolkit (RTK) is the official recommended approach for writing Redux logic.

It simplifies Redux development by reducing boilerplate and providing utilities for predictable state management.

### Why Redux Toolkit?

Traditional Redux often requires:

- Action type constants.
- Action creator functions.
- Reducer switch statements.
- Manual immutable state updates.
- Additional configuration.

Redux Toolkit simplifies these responsibilities.

### Core Redux Concepts

| Concept | Description |
|---|---|
| Store | Holds the application state |
| Action | Describes an event or state change |
| Reducer | Calculates the next state |
| Dispatch | Sends an action to the store |
| Selector | Reads data from the store |
| Middleware | Intercepts or extends dispatch processing |
| Slice | Contains reducer logic and generated actions |

### Redux Data Flow

```text
React Component
       |
       | dispatch(action)
       v
Redux Store
       |
       v
Middleware
       |
       v
Reducer
       |
       v
New State
       |
       v
React Component Re-render
```

### Installing Redux Toolkit

```bash
npm install @reduxjs/toolkit react-redux
```

### Step 1: Create a Slice

A slice contains:

- A name.
- Initial state.
- Reducer functions.
- Generated action creators.

```javascript
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({

    name: "counter",

    initialState: {
        value: 0
    },

    reducers: {

        increment: (state) => {
            state.value += 1;
        },

        decrement: (state) => {
            state.value -= 1;
        },

        incrementByAmount: (state, action) => {
            state.value += action.payload;
        }
    }
});

export const {
    increment,
    decrement,
    incrementByAmount
} = counterSlice.actions;

export default counterSlice.reducer;
```

Redux Toolkit uses Immer internally, allowing reducer code to use mutation-like syntax while producing immutable state updates.

This does not mean that directly mutating ordinary React state is safe.

### Step 2: Configure Store

```javascript
import { configureStore } from "@reduxjs/toolkit";

import counterReducer from "./counterSlice";

export const store = configureStore({

    reducer: {
        counter: counterReducer
    }
});
```

`configureStore` also provides useful default middleware and development configuration.

### Step 3: Provide Store to React

```jsx
import { Provider } from "react-redux";

import { store } from "./store";

function App() {

    return (
        <Provider store={store}>
            <Counter />
        </Provider>
    );
}

export default App;
```

### Step 4: Use Redux State in Components

```jsx
import {
    useSelector,
    useDispatch
} from "react-redux";

import {
    increment,
    decrement,
    incrementByAmount
} from "./counterSlice";

function Counter() {

    const count = useSelector(
        state => state.counter.value
    );

    const dispatch = useDispatch();

    return (
        <div>
            <h2>Count: {count}</h2>

            <button onClick={() => dispatch(increment())}>
                Increment
            </button>

            <button onClick={() => dispatch(decrement())}>
                Decrement
            </button>

            <button
                onClick={() =>
                    dispatch(incrementByAmount(5))
                }
            >
                Increment by 5
            </button>
        </div>
    );
}
```

### Redux Toolkit Advantages

- Less boilerplate.
- Predictable state updates.
- Centralized state management.
- Built-in Redux DevTools integration.
- Simplified immutable updates through Immer.
- Built-in middleware configuration.
- Supports asynchronous operations.
- Supports RTK Query for server-state management.

---

## 9. Redux Middleware

Middleware is a function that extends Redux dispatch behavior.

It executes between dispatching an action and the reducer processing that action.

### Redux Middleware Flow

```text
Component
    |
    v
dispatch(action)
    |
    v
Middleware 1
    |
    v
Middleware 2
    |
    v
Reducer
    |
    v
Store Updated
```

Middleware can be used for:

- Logging.
- API calls.
- Analytics.
- Error reporting.
- Authentication-related workflows.
- Asynchronous operations.

### Example: Custom Logging Middleware

```javascript
const loggerMiddleware = store => next => action => {

    console.log("Previous State:", store.getState());

    console.log("Action:", action);

    const result = next(action);

    console.log("Next State:", store.getState());

    return result;
};
```

### Register Middleware

```javascript
import { configureStore } from "@reduxjs/toolkit";

export const store = configureStore({

    reducer: {
        counter: counterReducer
    },

    middleware: getDefaultMiddleware =>
        getDefaultMiddleware().concat(loggerMiddleware)
});
```

### Common Redux Middleware

| Middleware | Purpose |
|---|---|
| Redux Thunk | Handles asynchronous logic |
| Redux Saga | Handles complex asynchronous workflows |
| Redux Logger | Logs dispatched actions and state |
| Custom Middleware | Implements application-specific logic |

Redux Toolkit includes thunk middleware by default through `configureStore`.

### Important Interview Point

Middleware is useful for handling side effects and extending Redux behavior without placing those responsibilities inside reducers.

Reducers should remain pure functions.

---

## 10. Async Thunks

`createAsyncThunk` is a Redux Toolkit utility used to handle asynchronous operations such as API requests.

It automatically generates lifecycle actions:

- `pending`
- `fulfilled`
- `rejected`

### Async Thunk Flow

```text
Component
    |
    v
dispatch(fetchEmployees())
    |
    v
Pending Action
    |
    v
API Request
    |
    +----------------------+
    |                      |
    v                      v
Fulfilled               Rejected
    |                      |
    v                      v
Update Data           Update Error
```

### Step 1: Create Async Thunk

```javascript
import { createAsyncThunk } from "@reduxjs/toolkit";

export const fetchEmployees = createAsyncThunk(
    "employees/fetchEmployees",

    async (_, thunkAPI) => {

        const response = await fetch("/api/employees", {
            signal: thunkAPI.signal
        });

        if (!response.ok) {
            throw new Error("Failed to fetch employees");
        }

        return await response.json();
    }
);
```

### Step 2: Create Slice with Extra Reducers

```javascript
import {
    createSlice
} from "@reduxjs/toolkit";

import {
    fetchEmployees
} from "./employeeThunk";

const employeeSlice = createSlice({

    name: "employees",

    initialState: {
        data: [],
        loading: false,
        error: null
    },

    reducers: {},

    extraReducers: builder => {

        builder

            .addCase(fetchEmployees.pending, state => {
                state.loading = true;
                state.error = null;
            })

            .addCase(fetchEmployees.fulfilled, (state, action) => {
                state.loading = false;
                state.data = action.payload;
            })

            .addCase(fetchEmployees.rejected, (state, action) => {
                state.loading = false;
                state.error =
                    action.error.message || "Request failed";
            });
    }
});

export default employeeSlice.reducer;
```

### Step 3: Dispatch Async Thunk

```jsx
import {
    useDispatch,
    useSelector
} from "react-redux";

import { useEffect } from "react";

import { fetchEmployees } from "./employeeThunk";

function EmployeeList() {

    const dispatch = useDispatch();

    const {
        data,
        loading,
        error
    } = useSelector(state => state.employees);

    useEffect(() => {
        dispatch(fetchEmployees());
    }, [dispatch]);

    if (loading) return <p>Loading...</p>;

    if (error) return <p>{error}</p>;

    return (
        <ul>
            {data.map(employee => (
                <li key={employee.id}>
                    {employee.name}
                </li>
            ))}
        </ul>
    );
}
```

### Handling Success and Failure Explicitly

```javascript
const result = await dispatch(fetchEmployees());

if (fetchEmployees.fulfilled.match(result)) {
    console.log("Success:", result.payload);
} else {
    console.log("Failed:", result.error);
}
```

Alternatively, use `.unwrap()`:

```javascript
try {

    const employees = await dispatch(
        fetchEmployees()
    ).unwrap();

    console.log(employees);

} catch (error) {

    console.error(error);
}
```

### When to Use Async Thunks

- API calls that update Redux state.
- Multi-step asynchronous operations.
- Operations that need access to the current Redux state.
- Operations requiring Redux lifecycle actions.
- Business workflows involving multiple state updates.

### Async Thunk vs RTK Query

| Async Thunk | RTK Query |
|---|---|
| General asynchronous operation handling | Specialized server-state and API management |
| Manually manage loading and error state | Automatically manages request status |
| Manually manage caching | Provides caching and cache invalidation |
| Useful for custom workflows | Useful for standard API fetching and mutations |
| Built on Redux Toolkit | Part of Redux Toolkit |

---

## 11. Server State vs Client State

Understanding the difference between server state and client state is important when designing modern React applications.

### 11.1 Client State

Client state is data owned and managed by the frontend application.

Examples:

- Current theme.
- Open modal.
- Selected tab.
- Form input values.
- Temporary UI preferences.
- Client-side filters.

Characteristics:

- Usually controlled by frontend interactions.
- Does not necessarily originate from a backend.
- Can be updated immediately by the UI.
- Often managed using `useState`, `useReducer`, Context, or Redux.

### 11.2 Server State

Server state is data that originates from an external backend or database.

Examples:

- Employee records.
- Order history.
- Product inventory.
- Customer information.
- Compliance reports.

Characteristics:

- Exists outside the frontend application.
- Is fetched over a network.
- May become stale.
- Can be changed by other users or services.
- Requires caching, synchronization, and invalidation strategies.

### Comparison

| Client State | Server State |
|---|---|
| Owned by frontend | Owned by backend |
| Usually updated locally | Updated through API operations |
| Examples: modal, theme, selected tab | Examples: employees, orders, products |
| Often managed with Redux or Context | Often managed with TanStack Query or RTK Query |
| Does not inherently require network requests | Usually requires network communication |
| No automatic server synchronization | Needs refetching or invalidation strategies |

### Why Separate Server and Client State?

Suppose an employee management application has:

- Theme selection.
- Selected employee tab.
- Employee records.
- Department information.

The theme and selected tab are client state.

Employee and department records are server state.

Using a server-state library prevents developers from manually implementing common concerns such as:

- Request caching.
- Loading state.
- Error state.
- Refetching.
- Cache invalidation.
- Background synchronization.

### Recommended Architecture

```text
React Application
       |
       +----------------------+
       |                      |
       v                      v
  Client State           Server State
       |                      |
       v                      v
Redux / Context       TanStack Query
       |                      |
       |                      v
       |                  REST API
       |                      |
       |                      v
       |                 Spring Boot
       |                      |
       |                      v
       |                  Database
       |
       v
UI Preferences
```

---

## 12. React Query / TanStack Query

TanStack Query, previously known as React Query, is a library for managing asynchronous server state in React applications.

It simplifies API data fetching, caching, synchronization, background updates, and mutations.

### Why TanStack Query?

Without a server-state library, developers often manually manage:

- Loading states.
- Error states.
- API responses.
- Cache storage.
- Refetching.
- Request deduplication.
- Cache invalidation.
- Background synchronization.

TanStack Query provides built-in mechanisms for these concerns.

### Installing TanStack Query

```bash
npm install @tanstack/react-query
```

### Step 1: Configure QueryClient

```jsx
import {
    QueryClient,
    QueryClientProvider
} from "@tanstack/react-query";

const queryClient = new QueryClient();

function App() {

    return (
        <QueryClientProvider client={queryClient}>
            <EmployeeList />
        </QueryClientProvider>
    );
}
```

### Step 2: Fetch Data Using useQuery

```jsx
import { useQuery } from "@tanstack/react-query";

async function fetchEmployees() {

    const response = await fetch("/api/employees");

    if (!response.ok) {
        throw new Error("Failed to fetch employees");
    }

    return response.json();
}

function EmployeeList() {

    const {
        data,
        isLoading,
        isError,
        error
    } = useQuery({
        queryKey: ["employees"],
        queryFn: fetchEmployees
    });

    if (isLoading) return <p>Loading...</p>;

    if (isError) return <p>{error.message}</p>;

    return (
        <ul>
            {data.map(employee => (
                <li key={employee.id}>
                    {employee.name}
                </li>
            ))}
        </ul>
    );
}
```

### Important useQuery Properties

| Property | Description |
|---|---|
| `queryKey` | Unique identifier for cached data |
| `queryFn` | Function that fetches data |
| `data` | Successful query result |
| `isLoading` | Initial loading status |
| `isFetching` | Indicates a fetch is in progress |
| `isError` | Indicates an error |
| `error` | Error information |
| `refetch` | Manually triggers a refetch |

### Query Keys

Query keys identify cached queries.

```jsx
useQuery({
    queryKey: ["employees"],
    queryFn: fetchEmployees
});
```

For employee-specific data:

```jsx
useQuery({
    queryKey: ["employees", employeeId],
    queryFn: () => fetchEmployee(employeeId)
});
```

When `employeeId` changes, TanStack Query treats it as a different query.

### Query Caching

Suppose two components need the same employee data.

```jsx
useQuery({
    queryKey: ["employees"],
    queryFn: fetchEmployees
});
```

If both components use the same query key and compatible query configuration, TanStack Query can share cached data and coordinate requests.

This avoids unnecessary duplicate API calls in many situations.

### Mutations Using useMutation

Mutations are used for operations that create, update, or delete server data.

Example: Adding an employee.

```jsx
import {
    useMutation,
    useQueryClient
} from "@tanstack/react-query";

async function addEmployee(employee) {

    const response = await fetch("/api/employees", {
        method: "POST",

        headers: {
            "Content-Type": "application/json"
        },

        body: JSON.stringify(employee)
    });

    if (!response.ok) {
        throw new Error("Failed to add employee");
    }

    return response.json();
}

function AddEmployee() {

    const queryClient = useQueryClient();

    const mutation = useMutation({

        mutationFn: addEmployee,

        onSuccess: () => {

            queryClient.invalidateQueries({
                queryKey: ["employees"]
            });
        }
    });

    function handleAdd() {

        mutation.mutate({
            name: "Sumit",
            role: "Java Developer"
        });
    }

    return (
        <button
            onClick={handleAdd}
            disabled={mutation.isPending}
        >
            {mutation.isPending ? "Saving..." : "Add Employee"}
        </button>
    );
}
```

### Query Invalidation

After updating backend data, the existing cached data may no longer be accurate.

```javascript
queryClient.invalidateQueries({
    queryKey: ["employees"]
});
```

Invalidation marks matching queries as stale and normally triggers refetching for active queries.

### Important TanStack Query Concepts

**1. Query caching**

Stores previously fetched server data.

**2. Stale time**

Determines how long data is considered fresh.

```jsx
useQuery({
    queryKey: ["employees"],
    queryFn: fetchEmployees,
    staleTime: 60 * 1000
});
```

This example considers data fresh for one minute.

**3. Garbage collection time**

Controls how long inactive cached queries remain in memory before being removed.

In current TanStack Query versions, the option is named `gcTime`.

**4. Background refetching**

Allows stale data to be refreshed while the user continues interacting with the application.

**5. Query invalidation**

Marks cached data as stale so it can be refreshed.

**6. Optimistic updates**

Updates the UI before the server confirms the operation, with rollback logic if the operation fails.

### TanStack Query vs Redux Toolkit

| TanStack Query | Redux Toolkit |
|---|---|
| Focuses on server state | General client-state management |
| Handles API caching | Can manage any application state |
| Provides query and mutation APIs | Provides slices, reducers, actions, and middleware |
| Supports automatic refetching | Requires explicit API or state update logic unless using RTK Query |
| Handles server-state synchronization | Provides centralized predictable state management |

### Important Interview Point

TanStack Query is not a replacement for every use case of Redux. It primarily solves server-state management, while Redux Toolkit is useful for managing shared client state and application workflows.

---

## 13. Code Splitting

Code splitting is the technique of dividing a large JavaScript application into smaller bundles.

Instead of downloading all application code during initial loading, the browser downloads only the code required for the current route or feature.

### Why Code Splitting?

Consider an enterprise application with:

- Dashboard.
- Employee management.
- Reports.
- Audit logs.
- Administration.
- Analytics.

If all features are bundled into one large JavaScript file, the initial download may be unnecessarily large.

Code splitting helps reduce the initial JavaScript payload.

### Without Code Splitting

```text
Application
    |
    v
Single Large JavaScript Bundle
    |
    v
Browser Downloads Everything
```

### With Code Splitting

```text
Application
    |
    +---- Main Bundle
    |
    +---- Dashboard Bundle
    |
    +---- Employee Bundle
    |
    +---- Reports Bundle
    |
    +---- Admin Bundle
```

Only required bundles need to be loaded initially. Other bundles can be loaded later.

### Dynamic Imports

JavaScript supports dynamic imports:

```javascript
const module = await import("./reports.js");
```

Bundlers such as Vite and Webpack can use dynamic imports as code-splitting boundaries.

### React Lazy Loading

React provides `lazy()` to load components dynamically.

```jsx
import {
    lazy,
    Suspense
} from "react";

const Reports = lazy(() => import("./Reports"));

function App() {

    return (
        <Suspense fallback={<p>Loading Reports...</p>}>
            <Reports />
        </Suspense>
    );
}
```

When React needs to render `Reports`, it loads the component module.

### Route-Based Code Splitting

```jsx
import {
    lazy,
    Suspense
} from "react";

import {
    BrowserRouter,
    Routes,
    Route
} from "react-router-dom";

const Dashboard = lazy(() => import("./pages/Dashboard"));

const Employees = lazy(() => import("./pages/Employees"));

const Reports = lazy(() => import("./pages/Reports"));

function App() {

    return (
        <BrowserRouter>

            <Suspense fallback={<p>Loading page...</p>}>

                <Routes>

                    <Route
                        path="/"
                        element={<Dashboard />}
                    />

                    <Route
                        path="/employees"
                        element={<Employees />}
                    />

                    <Route
                        path="/reports"
                        element={<Reports />}
                    />

                </Routes>

            </Suspense>

        </BrowserRouter>
    );
}
```

### Benefits

- Smaller initial bundle.
- Faster initial loading in many applications.
- Better resource utilization.
- Improved loading performance for large applications.
- Independent loading of application features.

### Important Interview Point

Code splitting divides application code into separate bundles. Lazy loading determines when those bundles or components are loaded.

---

## 14. Lazy Loading

Lazy loading means loading a resource only when it is needed.

In React, lazy loading is commonly used for:

- Route components.
- Large feature modules.
- Heavy UI components.
- Images and other resources.

### React.lazy

```jsx
import { lazy } from "react";

const EmployeeDashboard = lazy(
    () => import("./EmployeeDashboard")
);
```

React expects the dynamically imported module to provide a default export for this form of `lazy()`.

Example:

```jsx
function EmployeeDashboard() {

    return <h2>Employee Dashboard</h2>;
}

export default EmployeeDashboard;
```

### Rendering Lazy Components

A lazy component should be rendered inside a Suspense boundary.

```jsx
import {
    lazy,
    Suspense
} from "react";

const Dashboard = lazy(
    () => import("./Dashboard")
);

function App() {

    return (
        <Suspense fallback={<p>Loading...</p>}>
            <Dashboard />
        </Suspense>
    );
}
```

### Lazy Loading vs Eager Loading

| Lazy Loading | Eager Loading |
|---|---|
| Loads resources when required | Loads resources upfront |
| Reduces initial loading work | May increase initial loading work |
| Useful for large or rarely used features | Useful for critical content |
| Can introduce loading delays when a feature is first opened | Resources are already available |

### Important Interview Point

Lazy loading can improve initial performance, but excessive splitting may introduce too many network requests or delays during navigation. Bundle boundaries should be designed carefully.

---

## 15. Suspense

Suspense is a React component that displays fallback UI while its child content is not ready.

It is commonly used with:

- `React.lazy`.
- Suspense-enabled data fetching.
- Frameworks that integrate with React Suspense.

### Basic Syntax

```jsx
import { Suspense } from "react";

<Suspense fallback={<p>Loading...</p>}>
    <Dashboard />
</Suspense>
```

While the child suspends, React displays the fallback.

### Example with Lazy Component

```jsx
import {
    lazy,
    Suspense
} from "react";

const Reports = lazy(
    () => import("./Reports")
);

function App() {

    return (
        <div>
            <h1>Analytics Application</h1>

            <Suspense fallback={<p>Loading Reports...</p>}>
                <Reports />
            </Suspense>
        </div>
    );
}
```

### Nested Suspense Boundaries

Different parts of an application can have separate loading boundaries.

```jsx
function Dashboard() {

    return (
        <div>

            <h1>Dashboard</h1>

            <Suspense fallback={<p>Loading Employees...</p>}>
                <EmployeeSection />
            </Suspense>

            <Suspense fallback={<p>Loading Analytics...</p>}>
                <AnalyticsSection />
            </Suspense>

        </div>
    );
}
```

This allows independent sections to display their fallback UI.

### Suspense vs useEffect Data Fetching

| Suspense | useEffect |
|---|---|
| Displays fallback when child content suspends | Runs an Effect after commit |
| Works with Suspense-enabled data sources | Can perform manual API requests |
| Integrates with React's rendering model | Commonly requires manual loading and error state |
| Can coordinate loading boundaries | Does not automatically provide Suspense behavior |

Important: Ordinary data fetching inside `useEffect` does not automatically activate Suspense. The data source must explicitly support Suspense.

### Suspense and Error Handling

Suspense handles loading states, not general errors.

Use an Error Boundary to handle rendering errors and failed lazy imports.

---

## 16. Error Boundaries

Error Boundaries are React components that catch JavaScript errors in their child component tree during rendering and certain lifecycle operations.

They display fallback UI instead of allowing the entire affected UI section to crash.

### Common Use Cases

- Dashboard widgets.
- Lazy-loaded pages.
- Complex data visualization components.
- Independent application modules.
- Feature-level error handling.

### Important Limitation

Error Boundaries generally do not catch:

- Errors in event handlers.
- Errors in asynchronous callbacks such as `setTimeout`.
- Errors in ordinary Promise callbacks.
- Errors thrown inside the Error Boundary itself.
- Server-side rendering errors.

These cases require appropriate error handling.

### Creating an Error Boundary

Error Boundaries are traditionally implemented using class components.

```jsx
import React from "react";

class ErrorBoundary extends React.Component {

    constructor(props) {
        super(props);

        this.state = {
            hasError: false
        };
    }

    static getDerivedStateFromError(error) {

        return {
            hasError: true
        };
    }

    componentDidCatch(error, errorInfo) {

        console.error("Application Error:", error);

        console.error("Error Info:", errorInfo);

        // Send error details to monitoring service.
    }

    render() {

        if (this.state.hasError) {

            return (
                <h2>
                    Something went wrong.
                </h2>
            );
        }

        return this.props.children;
    }
}

export default ErrorBoundary;
```

### Using Error Boundary

```jsx
function App() {

    return (
        <ErrorBoundary>

            <Dashboard />

        </ErrorBoundary>
    );
}
```

### Multiple Error Boundaries

```jsx
function Dashboard() {

    return (
        <div>

            <h1>Dashboard</h1>

            <ErrorBoundary>
                <EmployeeWidget />
            </ErrorBoundary>

            <ErrorBoundary>
                <AnalyticsWidget />
            </ErrorBoundary>

        </div>
    );
}
```

If one widget fails during rendering, its fallback can appear without replacing the other widget.

### Error Boundary with Suspense

```jsx
function ReportsPage() {

    return (
        <ErrorBoundary>

            <Suspense fallback={<p>Loading Reports...</p>}>

                <Reports />

            </Suspense>

        </ErrorBoundary>
    );
}
```

Here:

- Suspense handles loading.
- Error Boundary handles errors during rendering and lazy component loading.

### Important Interview Point

React does not currently provide a built-in function-component Hook equivalent to the class Error Boundary lifecycle methods. Libraries such as `react-error-boundary` provide a convenient reusable API.

---

## 17. Concurrent Rendering Concepts

Concurrent rendering is a React capability that allows rendering work to be scheduled, prioritized, interrupted, and resumed.

It helps React keep the interface responsive when some updates require significant rendering work.

Concurrent rendering became available with React 18's modern root API and related features.

### Why Concurrent Rendering?

Consider a large employee table with thousands of records.

When the user types into a search box, filtering and rendering a large result set may take significant time.

Without appropriate scheduling, expensive rendering work can make the UI feel less responsive.

Concurrent features allow React to prioritize urgent interactions over less urgent rendering updates.

### Traditional Synchronous Rendering vs Concurrent Rendering

| Traditional Synchronous Rendering | Concurrent Rendering |
|---|---|
| Rendering work is generally completed without yielding within that render | React can yield between units of rendering work |
| Long rendering work can block other main-thread tasks | React can prioritize more urgent work |
| Less flexible scheduling | More flexible scheduling |
| Does not provide the same interruptible rendering model | Supports interruptible and restartable rendering |

Concurrent rendering does not mean React automatically renders components on multiple CPU threads.

React rendering still runs on the JavaScript execution thread in the browser. Concurrency refers to scheduling and interruptible rendering work.

### React 18 createRoot

Modern React applications use `createRoot`.

```jsx
import React from "react";
import { createRoot } from "react-dom/client";

import App from "./App";

const root = createRoot(
    document.getElementById("root")
);

root.render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);
```

The modern root enables React's concurrent rendering capabilities.

### 17.1 Urgent and Non-Urgent Updates

Urgent updates include:

- Typing into input fields.
- Clicking buttons.
- Opening menus.
- Updating immediate interaction feedback.

Non-urgent updates include:

- Rendering large search results.
- Updating complex visualizations.
- Displaying large filtered datasets.

React provides APIs such as `useTransition` and `useDeferredValue` to help manage these scenarios.

### 17.2 useTransition

`useTransition` allows certain state updates to be marked as non-urgent transitions.

### Example

```jsx
import {
    useState,
    useTransition
} from "react";

function SearchProducts({ products }) {

    const [search, setSearch] = useState("");

    const [filteredSearch, setFilteredSearch] = useState("");

    const [isPending, startTransition] = useTransition();

    function handleChange(event) {

        const value = event.target.value;

        // Urgent update: keep the input responsive.
        setSearch(value);

        // Non-urgent update: update the results.
        startTransition(() => {
            setFilteredSearch(value);
        });
    }

    const filteredProducts = products.filter(product =>
        product.name
            .toLowerCase()
            .includes(filteredSearch.toLowerCase())
    );

    return (
        <div>

            <input
                value={search}
                onChange={handleChange}
                placeholder="Search products"
            />

            {isPending && <p>Updating results...</p>}

            <ul>
                {filteredProducts.map(product => (
                    <li key={product.id}>
                        {product.name}
                    </li>
                ))}
            </ul>

        </div>
    );
}
```

### Important Points

- `startTransition` marks updates scheduled inside it as non-urgent.
- The urgent input update remains independent.
- `isPending` indicates that the transition is pending.
- Transitions can be interrupted by more urgent updates.

Do not use transitions to control text inputs directly. Input updates should remain urgent.

### 17.3 useDeferredValue

`useDeferredValue` allows a part of the UI to use a deferred version of a changing value.

Example:

```jsx
import {
    useState,
    useDeferredValue,
    memo
} from "react";

function SearchPage({ products }) {

    const [search, setSearch] = useState("");

    const deferredSearch = useDeferredValue(search);

    return (
        <div>

            <input
                value={search}
                onChange={event => setSearch(event.target.value)}
            />

            <ProductList
                products={products}
                search={deferredSearch}
            />

        </div>
    );
}

const ProductList = memo(function ProductList({
    products,
    search
}) {

    const filteredProducts = products.filter(product =>
        product.name
            .toLowerCase()
            .includes(search.toLowerCase())
    );

    return (
        <ul>
            {filteredProducts.map(product => (
                <li key={product.id}>
                    {product.name}
                </li>
            ))}
        </ul>
    );
});
```

The deferred value allows the expensive result section to lag behind the urgent input update when necessary.

### useTransition vs useDeferredValue

| useTransition | useDeferredValue |
|---|---|
| Marks state updates as non-urgent | Defers the value used by part of the UI |
| Uses `startTransition` | Uses a deferred value |
| Gives an `isPending` indicator | Does not directly provide an `isPending` flag |
| Useful when controlling state updates | Useful when receiving a changing value |

### 17.4 Automatic Batching

React 18 introduced automatic batching with modern roots.

Multiple state updates can be grouped into a single render.

Example:

```jsx
function Counter() {

    const [count, setCount] = useState(0);
    const [active, setActive] = useState(false);

    function handleClick() {

        setCount(c => c + 1);

        setActive(a => !a);
    }

    return (
        <button onClick={handleClick}>
            Update
        </button>
    );
}
```

React can batch these updates and avoid separate renders for each setter call.

With React 18's modern root, batching also applies to updates in many asynchronous callbacks, such as Promise callbacks and timers.

### 17.5 Concurrent Rendering and Suspense

Suspense works with React's rendering model to coordinate loading states.

For example, when a lazy component is not yet loaded, React can display a fallback while waiting for the component module.

### Important Interview Point

Concurrent rendering is not multi-threaded rendering. It is a scheduling model that allows React to prioritize, interrupt, and resume rendering work to improve responsiveness.

---

## 18. Practical Architecture: React + Redux Toolkit + TanStack Query

Consider a large enterprise application such as an employee management or governance platform.

The application contains:

- Authentication.
- Employee management.
- Compliance dashboards.
- Reports.
- Audit logs.
- User preferences.

A suitable architecture separates responsibilities.

### Suggested State Architecture

```text
React Application
       |
       +--------------------------------+
       |                                |
       v                                v
 Client State                     Server State
       |                                |
       v                                v
 Redux Toolkit                  TanStack Query
       |                                |
       |                                v
       |                           REST APIs
       |                                |
       |                                v
       |                          Spring Boot
       |                                |
       |                                v
       |                             Database
       |
       v
 Authentication UI
 Theme
 Selected Dashboard
 UI Preferences
```

### Responsibility Separation

| Feature | Suggested Tool |
|---|---|
| Login form input | useState |
| Modal visibility | useState |
| Theme preferences | Context or Redux Toolkit |
| Shared client filters | Redux Toolkit or URL state |
| Employee API data | TanStack Query |
| Compliance dashboard data | TanStack Query |
| API mutations | TanStack Query |
| API request caching | TanStack Query |
| Large route components | React.lazy |
| Loading fallback | Suspense |
| Rendering error handling | Error Boundary |

### Enterprise Best Practices

1. Separate API communication from UI components.
2. Use reusable custom Hooks.
3. Avoid putting all application data into Redux.
4. Use query keys consistently.
5. Invalidate or update cached data after mutations.
6. Use route-based code splitting.
7. Use Suspense boundaries around independently loaded features.
8. Use Error Boundaries for isolated UI failures.
9. Use memoization only when profiling identifies a performance problem.
10. Keep authentication and authorization enforcement on the backend.

---

## 19. Common React Performance Problems

| Problem | Possible Solution |
|---|---|
| Unnecessary child renders | React.memo where beneficial |
| Expensive calculations | useMemo where beneficial |
| Unstable callback references | useCallback where beneficial |
| Large initial JavaScript bundle | Code splitting |
| Large list rendering | Virtualization using libraries such as TanStack Virtual |
| Repeated API requests | TanStack Query caching |
| Stale API data | Refetching and cache invalidation |
| Excessive Context updates | Split contexts or use an appropriate state management solution |
| Slow UI during expensive updates | useTransition or useDeferredValue |
| Large images | Responsive images and lazy loading |
| Unnecessary state duplication | Normalize or derive state |

### Performance Optimization Strategy

1. Measure performance before optimizing.
2. Identify expensive components and calculations.
3. Reduce unnecessary rendering.
4. Split large bundles.
5. Optimize API calls and caching.
6. Virtualize large lists.
7. Keep component state local where possible.
8. Avoid premature memoization.

---

## 20. Common Advanced React Interview Questions

### Q1. What is the Virtual DOM?

The Virtual DOM is an in-memory representation of the UI that React uses to calculate changes before committing necessary updates to the browser DOM.

### Q2. What is reconciliation?

Reconciliation is the process React uses to compare the previous and new rendered UI trees and determine which updates are necessary.

### Q3. What is React Fiber?

Fiber is React's internal architecture for managing rendering work, scheduling, prioritization, and reconciliation.

### Q4. What is the difference between Fiber and Virtual DOM?

Virtual DOM describes the UI representation, whereas Fiber manages the internal rendering and scheduling process.

### Q5. What are the phases of React rendering?

React rendering can be understood through the render phase and commit phase, followed by Effects. The render phase calculates changes, while the commit phase applies them.

### Q6. What is React.memo?

`React.memo` is a higher-order component that can skip rendering when a component's props are unchanged.

### Q7. Does React.memo prevent all re-renders?

No. A component can still render when its own state changes, consumed context changes, or other relevant updates occur.

### Q8. What is Redux Toolkit?

Redux Toolkit is the official recommended approach for Redux development. It simplifies store configuration, reducer creation, immutable updates, and asynchronous workflows.

### Q9. What is a Redux slice?

A slice is a collection of Redux reducer logic and generated action creators for a particular feature or state domain.

### Q10. What is Redux middleware?

Middleware extends Redux dispatch behavior and can handle logging, API requests, analytics, and other side effects.

### Q11. What is createAsyncThunk?

`createAsyncThunk` is a Redux Toolkit utility that handles asynchronous operations and generates pending, fulfilled, and rejected actions.

### Q12. What is the difference between Redux Thunk and Redux Saga?

Redux Thunk allows action creators to return functions and is suitable for many asynchronous operations. Redux Saga uses generator functions to manage more complex asynchronous workflows and side effects.

### Q13. What is the difference between client state and server state?

Client state is owned by the frontend, while server state originates from a backend and requires fetching, caching, and synchronization.

### Q14. What is TanStack Query?

TanStack Query is a server-state management library that handles data fetching, caching, background synchronization, mutations, and cache invalidation.

### Q15. What is query invalidation?

Query invalidation marks cached data as stale so that it can be refreshed when appropriate.

### Q16. What is the difference between Redux Toolkit and TanStack Query?

Redux Toolkit manages general application state, while TanStack Query specializes in server-state fetching, caching, and synchronization.

### Q17. What is code splitting?

Code splitting divides a large application bundle into smaller bundles that can be loaded independently.

### Q18. What is lazy loading?

Lazy loading means loading a component or resource only when it is needed.

### Q19. What is React.lazy?

`React.lazy` allows a component to be loaded dynamically using a Promise-based import.

### Q20. What is Suspense?

Suspense displays fallback UI while a child component is waiting for a Suspense-enabled resource.

### Q21. What is an Error Boundary?

An Error Boundary is a React component that catches rendering errors in its child component tree and displays fallback UI.

### Q22. Can Error Boundaries catch API errors?

Not automatically. API errors in asynchronous operations should be handled using `try/catch`, query error states, or another appropriate mechanism.

### Q23. What is concurrent rendering?

Concurrent rendering allows React to schedule, prioritize, interrupt, and resume rendering work to keep applications responsive.

### Q24. Does concurrent rendering use multiple JavaScript threads?

No. React's concurrent rendering is based on scheduling and interruptible work, not automatic multi-threaded rendering.

### Q25. What is useTransition?

`useTransition` marks state updates as non-urgent and provides a pending indicator.

### Q26. What is useDeferredValue?

`useDeferredValue` allows a value used by part of the UI to lag behind an urgent update.

### Q27. What is automatic batching?

Automatic batching groups multiple state updates into fewer renders, including updates from many asynchronous callbacks when using React 18's modern root.

### Q28. What is the difference between Suspense and Error Boundary?

Suspense handles loading states for Suspense-enabled resources, while Error Boundaries handle errors in their child rendering tree.

---

## 21. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| Virtual DOM | In-memory UI representation |
| Reconciliation | Determines necessary UI updates |
| Fiber | React's rendering and scheduling architecture |
| Render Phase | Calculates the next UI |
| Commit Phase | Applies necessary changes |
| React.memo | Memoizes component rendering based on props |
| State Management | Stores and updates application data |
| Context API | Shares values across component trees |
| Redux Toolkit | Structured global client-state management |
| Redux Slice | Feature-specific reducers and actions |
| Middleware | Extends dispatch and handles side effects |
| Async Thunk | Handles asynchronous Redux operations |
| Pending | Async operation started |
| Fulfilled | Async operation succeeded |
| Rejected | Async operation failed |
| Client State | Frontend-owned data |
| Server State | Backend-owned data |
| TanStack Query | Fetching and caching server state |
| useQuery | Fetch server data |
| useMutation | Create, update, or delete server data |
| Query Invalidation | Marks cached data stale |
| Code Splitting | Divides application into smaller bundles |
| Lazy Loading | Loads resources when needed |
| React.lazy | Dynamically loads components |
| Suspense | Displays fallback while content suspends |
| Error Boundary | Handles errors in child rendering |
| Concurrent Rendering | Supports interruptible and prioritized rendering |
| useTransition | Marks updates as non-urgent |
| useDeferredValue | Defers a changing value |
| Automatic Batching | Groups multiple state updates |

## 22. SDE-2 Interview Preparation Checklist

Focus on being able to explain and implement the following:

1. Virtual DOM, reconciliation, and Fiber architecture.
2. React render and commit phases.
3. Why rendering must be pure.
4. React.memo, useMemo, and useCallback differences.
5. Context API versus Redux Toolkit.
6. Redux store, slices, reducers, actions, and middleware.
7. Implementing API calls using `createAsyncThunk`.
8. Server state versus client state.
9. Implementing API caching with TanStack Query.
10. Query keys, stale time, cache invalidation, and mutations.
11. Code splitting and route-based lazy loading.
12. Suspense and Error Boundary differences.
13. Concurrent rendering and automatic batching.
14. `useTransition` and `useDeferredValue`.
15. Optimizing large tables, dashboards, and data-heavy applications.



# 5.5 Frontend Performance

Frontend performance optimization focuses on improving application loading speed, rendering efficiency, responsiveness, and overall user experience.

For large React applications, performance optimization is especially important when handling:

- Large dashboards.
- Thousands of table records.
- Complex forms.
- Multiple API requests.
- Large JavaScript bundles.
- Real-time data updates.
- Data visualization and reporting.
- Slow network connections and low-end devices.

## 1. Re-render Optimization

A re-render occurs when React executes a component again to calculate its next UI output.

Re-rendering is a normal part of React. However, unnecessary or expensive re-renders can affect application performance.

### Common Reasons for Re-rendering

1. Component state changes.
2. Parent component re-renders.
3. Context value changes.
4. Props change.
5. External store subscriptions notify the component.
6. A component's subscribed data changes.

### Example: Unnecessary Child Re-render

```jsx
import { useState } from "react";

function Child({ name }) {

    console.log("Child rendered");

    return <h2>{name}</h2>;
}

function Parent() {

    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Count: {count}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>

            <Child name="Sumit" />
        </div>
    );
}
```

Whenever the parent renders, React also executes the child component.

### Optimization Using React.memo

```jsx
import React, { useState } from "react";

const Child = React.memo(function Child({ name }) {

    console.log("Child rendered");

    return <h2>{name}</h2>;
});

function Parent() {

    const [count, setCount] = useState(0);

    return (
        <div>
            <h2>Count: {count}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>

            <Child name="Sumit" />
        </div>
    );
}
```

Now the child can skip rendering when its props remain unchanged.

### Other Re-render Optimization Techniques

**1. Keep state local**

Avoid storing every state variable in a global store.

```jsx
function EmployeeSearch() {

    const [search, setSearch] = useState("");

    return (
        <input
            value={search}
            onChange={e => setSearch(e.target.value)}
        />
    );
}
```

Keeping search state inside the component avoids unnecessarily notifying unrelated parts of the application.

**2. Split large components**

Instead of maintaining one large dashboard component, divide it into smaller components.

```jsx
function Dashboard() {

    return (
        <>
            <DashboardHeader />
            <EmployeeSummary />
            <ComplianceChart />
            <RecentActivities />
        </>
    );
}
```

**3. Avoid unnecessary object and function creation**

```jsx
// Potentially creates a new object on every render.
<Child options={{ theme: "dark" }} />
```

When passing such values to memoized components, consider stabilizing references using `useMemo` or `useCallback` when profiling shows a benefit.

**4. Avoid unnecessary Context updates**

Split frequently changing context from relatively stable context when appropriate.

**5. Avoid unnecessary state duplication**

Store the minimum required state and derive other values when possible.

### Important Interview Point

Not every re-render is a performance problem. Optimize expensive or unnecessary rendering after measuring the actual application behavior.

---

## 2. Memoization

Memoization is a technique that stores the result of a calculation or a reusable reference so that it can be reused when its dependencies have not changed.

React provides three commonly discussed memoization mechanisms:

- `React.memo`
- `useMemo`
- `useCallback`

### 2.1 React.memo

Memoizes a component based on its props.

```jsx
import React from "react";

const Employee = React.memo(function Employee({ name }) {

    console.log("Employee rendered");

    return <h2>{name}</h2>;
});
```

If props remain equal according to React's comparison, React can skip rendering the component.

### 2.2 useMemo

`useMemo` memoizes the result of a calculation.

Syntax:

```jsx
const memoizedValue = useMemo(() => {
    return expensiveCalculation();
}, [dependencies]);
```

Example:

```jsx
import { useMemo, useState } from "react";

function EmployeeList({ employees }) {

    const [search, setSearch] = useState("");

    const filteredEmployees = useMemo(() => {

        console.log("Filtering employees");

        return employees.filter(employee =>
            employee.name
                .toLowerCase()
                .includes(search.toLowerCase())
        );

    }, [employees, search]);

    return (
        <div>

            <input
                value={search}
                onChange={e => setSearch(e.target.value)}
            />

            {filteredEmployees.map(employee => (
                <p key={employee.id}>
                    {employee.name}
                </p>
            ))}

        </div>
    );
}
```

The filtering calculation is reused when its dependencies have not changed.

### 2.3 useCallback

`useCallback` memoizes a function reference.

Syntax:

```jsx
const memoizedFunction = useCallback(() => {
    // Function logic
}, [dependencies]);
```

Example:

```jsx
import {
    useState,
    useCallback,
    memo
} from "react";

const EmployeeButton = memo(function EmployeeButton({ onAdd }) {

    console.log("Button rendered");

    return (
        <button onClick={onAdd}>
            Add Employee
        </button>
    );
});

function EmployeePage() {

    const [count, setCount] = useState(0);

    const handleAdd = useCallback(() => {

        console.log("Employee added");

    }, []);

    return (
        <div>

            <h2>{count}</h2>

            <button onClick={() => setCount(c => c + 1)}>
                Increment
            </button>

            <EmployeeButton onAdd={handleAdd} />

        </div>
    );
}
```

Without `useCallback`, a new function reference would be created during every parent render. This could cause the memoized child to render again.

### Comparison

| Feature | Purpose | Memoizes |
|---|---|---|
| React.memo | Avoid unnecessary component rendering | Component |
| useMemo | Avoid repeating expensive calculations | Calculated value |
| useCallback | Preserve function references | Function |

### Important Considerations

- Memoization has its own memory and comparison costs.
- Do not memoize every variable or function unnecessarily.
- Dependencies must be correct.
- React may discard memoization caches in certain situations.
- Memoization is a performance optimization, not a correctness guarantee.

### Important Interview Point

`useMemo` memoizes a calculated value, whereas `useCallback` memoizes a function reference. `React.memo` memoizes component rendering based on props.

---

## 3. Bundle Optimization

Bundle optimization is the process of reducing the size and complexity of JavaScript and CSS files delivered to the browser.

Modern React applications use bundlers such as:

- Vite.
- Webpack.
- Rollup.
- esbuild.

These tools process source files and generate optimized production assets.

### Why Bundle Optimization Matters

A large JavaScript bundle can cause:

- Longer download time.
- Increased parsing time.
- Increased JavaScript compilation time.
- Delayed application interactivity.
- Higher memory consumption.
- Poor performance on mobile devices.

### Bundle Optimization Techniques

#### 1. Code Splitting

Divide a large application into smaller bundles.

```jsx
import { lazy } from "react";

const Reports = lazy(() => import("./Reports"));
```

#### 2. Tree Shaking

Remove unused code from production bundles when it can be safely identified.

#### 3. Minification

Remove unnecessary characters from JavaScript and CSS.

Example:

Before:

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}
```

After minification:

```javascript
function calculateTotal(e,t){return e*t}
```

#### 4. Compression

Use Brotli or Gzip to reduce transfer size.

#### 5. Dependency Optimization

- Remove unused packages.
- Avoid importing entire large libraries unnecessarily.
- Prefer lightweight alternatives when appropriate.
- Check whether a package supports tree shaking.

#### 6. Dynamic Imports

Load features only when required.

### Analyzing Bundle Size

Useful tools include:

- `rollup-plugin-visualizer` for Vite/Rollup builds.
- `webpack-bundle-analyzer` for Webpack.
- Source Map Explorer.

Example Vite configuration:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({

    plugins: [
        react(),

        visualizer({
            open: true,
            filename: "bundle-report.html"
        })
    ]

});
```

### Important Interview Point

Bundle optimization is not just about reducing file size. It also reduces download, parsing, compilation, and execution costs.

---

## 4. Tree Shaking

Tree shaking is a build-time optimization technique that removes unused code from the final production bundle.

It is commonly supported by modern JavaScript bundlers using static ES module imports and exports.

### Example

Suppose a utility module exports three functions.

```javascript
// utils.js

export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}

export function multiply(a, b) {
    return a * b;
}
```

The application imports only one function:

```javascript
import { add } from "./utils.js";

console.log(add(10, 20));
```

A bundler may remove the unused `subtract` and `multiply` functions from the production bundle.

### How Tree Shaking Works

1. Bundler analyzes module imports and exports.
2. It determines which exports are used.
3. It identifies unused code.
4. It removes safely removable code.
5. It generates an optimized bundle.

### Tree Shaking Requirements

- Prefer ES module syntax (`import` and `export`).
- Use a production build.
- Avoid side-effect-heavy module structures.
- Ensure package metadata correctly describes side effects.
- Use bundler configurations that support tree shaking.

### Side Effects

A side effect is an operation that changes something outside the module's exported values.

Examples:

- Modifying global variables.
- Registering event listeners.
- Applying global CSS.
- Modifying prototypes.

Example:

```javascript
// analytics.js

window.analyticsInitialized = true;

export function trackEvent(name) {
    console.log(name);
}
```

The module has a side effect even if `trackEvent` is never imported.

### Important Interview Point

Tree shaking works best with statically analyzable ES modules. CommonJS modules and side-effect-heavy code can make unused-code elimination more difficult.

---

## 5. Dynamic Imports

Dynamic imports allow JavaScript modules to be loaded at runtime when required.

They return a Promise that resolves to the imported module.

### Static Import

```javascript
import { generateReport } from "./report.js";
```

The dependency is known during module loading.

### Dynamic Import

```javascript
async function loadReport() {

    const reportModule = await import("./report.js");

    reportModule.generateReport();
}
```

The module is loaded when `loadReport()` executes.

### React Example

```jsx
import {
    lazy,
    Suspense
} from "react";

const Analytics = lazy(
    () => import("./Analytics")
);

function App() {

    return (
        <Suspense fallback={<p>Loading Analytics...</p>}>
            <Analytics />
        </Suspense>
    );
}
```

### Conditional Dynamic Import

```javascript
async function openEditor() {

    const editor = await import("./editor.js");

    editor.initializeEditor();
}
```

This is useful when a feature is needed only after a particular user action.

### Dynamic Import Advantages

- Enables code splitting.
- Reduces initial bundle size.
- Loads features on demand.
- Supports route-based lazy loading.
- Helps isolate rarely used functionality.

### Dynamic Import vs Static Import

| Static Import | Dynamic Import |
|---|---|
| Declared at module level | Executed when needed |
| Dependency known during module loading | Loads module asynchronously |
| Commonly included in initial dependency graph | Can create a separate bundle |
| Suitable for core dependencies | Suitable for optional features |

---

## 6. Debouncing and Throttling

Debouncing and throttling are techniques used to control how frequently a function executes.

They are useful for handling frequent browser events such as:

- Search input.
- Window resizing.
- Scrolling.
- Mouse movement.
- API-triggering interactions.

### 6.1 Debouncing

Debouncing delays function execution until a specified period has passed without another event.

If another event occurs before the delay expires, the previous timer is reset.

### Example: Search API

Without debouncing, typing "React" could trigger multiple API requests.

```text
R      -> API Request
Re     -> API Request
Rea    -> API Request
Reac   -> API Request
React  -> API Request
```

With debouncing:

```text
R
Re
Rea
Reac
React
   |
   v
Wait 500 ms
   |
   v
API Request
```

### Debounce Implementation

```javascript
function debounce(callback, delay) {

    let timer;

    return function (...args) {

        clearTimeout(timer);

        timer = setTimeout(() => {
            callback.apply(this, args);
        }, delay);
    };
}
```

### React Debounce Example

```jsx
import { useEffect, useState } from "react";

function EmployeeSearch() {

    const [search, setSearch] = useState("");

    const [results, setResults] = useState([]);

    useEffect(() => {

        if (!search.trim()) {
            setResults([]);
            return;
        }

        const timer = setTimeout(async () => {

            try {

                const response = await fetch(
                    `/api/employees?search=${encodeURIComponent(search)}`
                );

                if (!response.ok) {
                    throw new Error("Search failed");
                }

                const data = await response.json();

                setResults(data);

            } catch (error) {

                console.error(error);
            }

        }, 500);

        return () => clearTimeout(timer);

    }, [search]);

    return (
        <div>

            <input
                value={search}
                onChange={e => setSearch(e.target.value)}
                placeholder="Search employees"
            />

            {results.map(employee => (
                <p key={employee.id}>
                    {employee.name}
                </p>
            ))}

        </div>
    );
}
```

The Effect cleanup cancels the previous timer when the search value changes.

For production search requests, also consider request cancellation or stale-response protection to prevent an older request from overwriting newer results.

### 6.2 Throttling

Throttling limits how frequently a function can execute.

For example, a function may execute at most once every 200 milliseconds, regardless of how many events occur.

### Throttle Implementation

```javascript
function throttle(callback, delay) {

    let lastExecution = 0;

    return function (...args) {

        const now = Date.now();

        if (now - lastExecution >= delay) {

            lastExecution = now;

            callback.apply(this, args);
        }
    };
}
```

### Example: Scroll Event

```javascript
const handleScroll = throttle(() => {

    console.log("Scroll position:", window.scrollY);

}, 200);

window.addEventListener("scroll", handleScroll);
```

Remember to remove event listeners when they are no longer needed.

### Debouncing vs Throttling

| Debouncing | Throttling |
|---|---|
| Executes after events stop for a specified period | Limits execution frequency |
| Resets the timer on each new event | Controls execution intervals |
| Useful for search inputs | Useful for scroll and resize handlers |
| Executes after inactivity | Can execute repeatedly during continuous activity |

### Important Interview Point

Use debouncing when you want to wait until user activity stops. Use throttling when you want periodic execution during continuous activity.

---

## 7. Virtualization

Virtualization, also called windowing, is a technique that renders only the visible portion of a large list instead of rendering every item.

It improves performance when displaying thousands of records.

### Problem Without Virtualization

Consider an employee management application with 50,000 employee records.

```jsx
function EmployeeList({ employees }) {

    return (
        <div>
            {employees.map(employee => (
                <EmployeeCard
                    key={employee.id}
                    employee={employee}
                />
            ))}
        </div>
    );
}
```

This creates 50,000 employee components and corresponding DOM elements.

Potential problems:

- High memory usage.
- Large DOM tree.
- Slower rendering.
- Expensive layout and painting.
- Poor scrolling performance.

### Virtualization Approach

Instead of rendering all 50,000 records, render only:

- Currently visible records.
- A small number of records above the viewport.
- A small number of records below the viewport.

```text
Total Records: 50,000

+----------------------+
| Employee 1           |
| Employee 2           |
| Employee 3           |
| Employee 4           |
|----------------------|
| Visible Window       |
| Employee 5           |
| Employee 6           |
| Employee 7           |
| Employee 8           |
|----------------------|
| Employee 9           |
| Employee 10          |
+----------------------+

Only the required window is rendered.
```

### Popular Libraries

- TanStack Virtual.
- React Virtuoso.
- react-window (older, widely known library).

### Example Using TanStack Virtual

Install:

```bash
npm install @tanstack/react-virtual
```

Implementation:

```jsx
import { useRef } from "react";

import {
    useVirtualizer
} from "@tanstack/react-virtual";

function EmployeeList({ employees }) {

    const parentRef = useRef(null);

    const rowVirtualizer = useVirtualizer({

        count: employees.length,

        getScrollElement: () => parentRef.current,

        estimateSize: () => 50,

        overscan: 5
    });

    return (
        <div
            ref={parentRef}
            style={{
                height: "500px",
                overflow: "auto"
            }}
        >

            <div
                style={{
                    height: `${rowVirtualizer.getTotalSize()}px`,
                    position: "relative"
                }}
            >

                {rowVirtualizer.getVirtualItems().map(virtualRow => {

                    const employee = employees[virtualRow.index];

                    return (
                        <div
                            key={employee.id}
                            style={{
                                position: "absolute",
                                top: 0,
                                left: 0,
                                width: "100%",
                                height: `${virtualRow.size}px`,
                                transform: `translateY(${virtualRow.start}px)`
                            }}
                        >
                            {employee.name}
                        </div>
                    );

                })}

            </div>

        </div>
    );
}
```

### Important Virtualization Concepts

| Concept | Description |
|---|---|
| Viewport | Visible scrolling area |
| Windowing | Rendering only a subset of records |
| Overscan | Extra rows rendered outside the visible viewport |
| Estimated size | Expected item height |
| Virtual items | Items currently selected for rendering |

### When to Use Virtualization

- Large employee tables.
- Transaction history.
- Log viewers.
- Large dropdowns.
- Search result lists.
- Monitoring dashboards.

### Important Interview Point

Pagination reduces the amount of data retrieved or displayed at once. Virtualization reduces the number of DOM elements rendered at a time. They solve different performance problems and can be combined.

---

## 8. Infinite Scrolling

Infinite scrolling is a UI technique where additional data is loaded automatically as the user approaches the bottom of a list.

It is commonly used in:

- Social media feeds.
- Product catalogs.
- Activity timelines.
- Transaction histories.
- News feeds.

### How Infinite Scrolling Works

1. Load the initial dataset.
2. Display the available records.
3. Detect when the user approaches the bottom.
4. Request the next page.
5. Append the new records.
6. Repeat until no more records are available.

### Implementation Using IntersectionObserver

`IntersectionObserver` detects when an element enters or leaves the viewport.

```jsx
import {
    useEffect,
    useRef,
    useState
} from "react";

function EmployeeList() {

    const [employees, setEmployees] = useState([]);

    const [page, setPage] = useState(0);

    const [hasMore, setHasMore] = useState(true);

    const [loading, setLoading] = useState(false);

    const observerRef = useRef(null);

    useEffect(() => {

        async function loadEmployees() {

            if (!hasMore || loading) return;

            setLoading(true);

            try {

                const response = await fetch(
                    `/api/employees?page=${page}&size=20`
                );

                if (!response.ok) {
                    throw new Error("Failed to load employees");
                }

                const data = await response.json();

                setEmployees(previous => [
                    ...previous,
                    ...data.content
                ]);

                setHasMore(!data.last);

            } catch (error) {

                console.error(error);

            } finally {

                setLoading(false);
            }
        }

        loadEmployees();

    }, [page]);

    useEffect(() => {

        const observer = new IntersectionObserver(
            entries => {

                if (entries[0].isIntersecting && hasMore && !loading) {

                    setPage(previous => previous + 1);
                }

            },
            {
                threshold: 1
            }
        );

        const currentElement = observerRef.current;

        if (currentElement) {
            observer.observe(currentElement);
        }

        return () => observer.disconnect();

    }, [hasMore, loading]);

    return (
        <div>

            {employees.map(employee => (
                <p key={employee.id}>
                    {employee.name}
                </p>
            ))}

            {loading && <p>Loading more...</p>}

            {hasMore && <div ref={observerRef} />}

            {!hasMore && <p>No more employees</p>}

        </div>
    );
}
```

This is an illustrative implementation. A production implementation should also handle duplicate requests, request cancellation, retry behavior, and stale responses. For an application using TanStack Query, `useInfiniteQuery` is usually a more maintainable approach.

### Infinite Scrolling Using TanStack Query

```jsx
import {
    useInfiniteQuery
} from "@tanstack/react-query";

async function fetchEmployees({ pageParam }) {

    const response = await fetch(
        `/api/employees?page=${pageParam}&size=20`
    );

    if (!response.ok) {
        throw new Error("Failed to fetch employees");
    }

    return response.json();
}

function EmployeeList() {

    const {
        data,
        fetchNextPage,
        hasNextPage,
        isFetchingNextPage,
        status
    } = useInfiniteQuery({

        queryKey: ["employees"],

        queryFn: fetchEmployees,

        initialPageParam: 0,

        getNextPageParam: lastPage => {
            return lastPage.last
                ? undefined
                : lastPage.number + 1;
        }
    });

    if (status === "pending") {
        return <p>Loading...</p>;
    }

    if (status === "error") {
        return <p>Failed to load employees.</p>;
    }

    return (
        <div>

            {data.pages.flatMap(page => page.content).map(employee => (
                <p key={employee.id}>
                    {employee.name}
                </p>
            ))}

            {hasNextPage && (
                <button
                    onClick={() => fetchNextPage()}
                    disabled={isFetchingNextPage}
                >
                    {isFetchingNextPage ? "Loading..." : "Load More"}
                </button>
            )}

        </div>
    );
}
```

This example uses a button to trigger the next page. An IntersectionObserver can be added to make the loading automatic.

### Infinite Scrolling Advantages

- Continuous browsing experience.
- Loads data on demand.
- Avoids loading the entire dataset initially.
- Useful for content feeds.

### Limitations

- Difficult navigation to specific records.
- Can make footer access difficult.
- May create a large accumulated DOM.
- Can complicate browser history and accessibility.
- Requires careful handling of duplicate requests.

### Important Interview Point

Infinite scrolling should often be combined with virtualization for very large datasets because continuously appending records can still produce an enormous DOM tree.

---

## 9. Pagination

Pagination divides a large dataset into smaller pages.

Instead of retrieving thousands of records in one API request, the frontend requests a limited number of records at a time.

### Example

Suppose a database contains 10,000 employees.

Instead of retrieving everything:

```http
GET /api/employees
```

Request one page:

```http
GET /api/employees?page=0&size=20
```

Request another page:

```http
GET /api/employees?page=1&size=20
```

### Types of Pagination

#### 9.1 Offset-Based Pagination

Uses page number and page size or offset and limit.

Example:

```sql
SELECT *
FROM employees
ORDER BY id
LIMIT 20 OFFSET 40;
```

This retrieves 20 records after skipping the first 40.

Advantages:

- Easy to implement.
- Supports direct page navigation.
- Useful for administrative tables.

Disadvantages:

- Large offsets can become expensive.
- Concurrent inserts and deletes can cause records to shift between pages.
- Performance may degrade for very large datasets.

#### 9.2 Cursor-Based Pagination

Uses a cursor representing the last record or position in the previous page.

Example:

```sql
SELECT *
FROM employees
WHERE id > 100
ORDER BY id
LIMIT 20;
```

The next request uses the last returned ID as the cursor.

Advantages:

- Often more efficient for large datasets.
- Suitable for feeds and event streams.
- Avoids increasingly large offsets.
- Can provide more stable navigation with appropriate ordering.

Disadvantages:

- Direct navigation to arbitrary page numbers is more difficult.
- Cursor handling is more complex.
- Requires a stable, deterministic ordering.

### Pagination Comparison

| Offset Pagination | Cursor Pagination |
|---|---|
| Uses page/offset | Uses cursor |
| Easy page navigation | Better suited to sequential navigation |
| Large offsets can be expensive | Often efficient for large datasets |
| Records can shift between pages | More stable with suitable cursor design |
| Useful for admin tables | Useful for feeds and large datasets |

### Spring Boot Pagination Example

Backend:

```java
@GetMapping("/employees")
public Page<EmployeeDto> getEmployees(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size) {

    Pageable pageable = PageRequest.of(
        page,
        size,
        Sort.by("id").ascending()
    );

    return employeeService.getEmployees(pageable);
}
```

Repository:

```java
public interface EmployeeRepository
        extends JpaRepository<Employee, Long> {
}
```

Service:

```java
public Page<EmployeeDto> getEmployees(Pageable pageable) {

    return employeeRepository.findAll(pageable)
            .map(employeeMapper::toDto);
}
```

### React Pagination Example

```jsx
import { useState } from "react";

function EmployeeList() {

    const [page, setPage] = useState(0);

    const [employees, setEmployees] = useState([]);

    async function loadPage(pageNumber) {

        const response = await fetch(
            `/api/employees?page=${pageNumber}&size=20`
        );

        if (!response.ok) {
            throw new Error("Failed to load employees");
        }

        const data = await response.json();

        setEmployees(data.content);

        setPage(pageNumber);
    }

    return (
        <div>

            <button
                disabled={page === 0}
                onClick={() => loadPage(page - 1)}
            >
                Previous
            </button>

            <button onClick={() => loadPage(page + 1)}>
                Next
            </button>

            {employees.map(employee => (
                <p key={employee.id}>
                    {employee.name}
                </p>
            ))}

        </div>
    );
}
```

### Important Interview Point

Pagination controls how much data is fetched. Virtualization controls how much data is rendered in the DOM. For enterprise tables, using server-side pagination with frontend virtualization can be effective.

---

## 10. Browser Rendering

Browser rendering is the process through which a browser converts HTML, CSS, and JavaScript into visible pixels on the screen.

Understanding browser rendering helps identify frontend performance bottlenecks.

### Browser Rendering Pipeline

```text
HTML
 |
 v
DOM Construction
 |
 v
CSS
 |
 v
CSSOM Construction
 |
 v
Render Tree
 |
 v
Layout
 |
 v
Paint
 |
 v
Compositing
 |
 v
Screen Display
```

### 10.1 DOM Construction

The browser parses HTML and creates the Document Object Model.

Example:

```html
<div>
    <h1>Employee Dashboard</h1>
    <p>Welcome</p>
</div>
```

The browser creates a tree representation of these elements.

### 10.2 CSSOM Construction

The browser parses CSS and creates the CSS Object Model.

Example:

```css
h1 {
    color: blue;
    font-size: 24px;
}
```

CSSOM represents the styles used to render elements.

### 10.3 Render Tree

The browser combines relevant DOM and CSSOM information to determine which elements should be rendered and how they should appear.

Some elements, such as those with `display: none`, are not included in the render tree.

### 10.4 Layout

Layout calculates the position and dimensions of elements.

It determines:

- Width.
- Height.
- Position.
- Margins.
- Padding.
- Element relationships.

Layout is also called reflow.

### 10.5 Paint

The browser converts visual elements into drawing instructions.

Examples:

- Text.
- Background colors.
- Borders.
- Shadows.
- Images.

### 10.6 Compositing

The browser combines layers into the final displayed image.

Compositing can use the GPU, depending on the browser and rendering operation.

### Reflow vs Repaint

| Reflow / Layout | Repaint |
|---|---|
| Recalculates element geometry | Redraws visual appearance |
| Can affect surrounding elements | May not affect layout |
| Often more expensive | Usually less expensive than layout |
| Triggered by geometry changes | Triggered by visual changes |

Example of a layout-affecting update:

```javascript
element.style.width = "500px";
```

Example of a repaint-oriented update:

```javascript
element.style.backgroundColor = "blue";
```

The exact rendering work depends on the browser and the affected styles.

### Layout Thrashing

Layout thrashing occurs when JavaScript repeatedly reads layout information and then writes style changes, forcing repeated synchronous layout calculations.

Problematic example:

```javascript
elements.forEach(element => {

    const height = element.offsetHeight;

    element.style.height = `${height + 10}px`;

});
```

A better approach is to separate layout reads from writes:

```javascript
const heights = elements.map(element =>
    element.offsetHeight
);

elements.forEach((element, index) => {

    element.style.height =
        `${heights[index] + 10}px`;

});
```

This reduces repeated read/write interleaving.

### Browser Performance Best Practices

- Avoid unnecessary DOM manipulation.
- Batch DOM updates.
- Avoid layout thrashing.
- Use CSS transforms for suitable animations.
- Avoid expensive selectors and overly complex layouts.
- Reduce large DOM trees.
- Optimize images.
- Use lazy loading for non-critical resources.

---

## 11. Critical Rendering Path

The Critical Rendering Path (CRP) is the sequence of browser operations required to convert HTML, CSS, and JavaScript resources into the initial visible page.

Optimizing the CRP improves initial page loading and rendering performance.

### Critical Rendering Path

```text
HTML Download
      |
      v
DOM Construction
      |
      +------------------+
      |                  |
      v                  v
CSS Download        JavaScript
      |                  |
      v                  v
CSSOM Construction  Parse / Execute
      |                  |
      +--------+---------+
               |
               v
         Render Tree
               |
               v
            Layout
               |
               v
             Paint
               |
               v
          Compositing
               |
               v
        First Visible Page
```

This is a conceptual diagram. The browser can perform several operations in parallel, and JavaScript can affect parsing and rendering depending on how resources are loaded.

### Render-Blocking Resources

Some resources can delay initial rendering.

Examples:

- CSS files needed for initial styling.
- Synchronous JavaScript in the document head.
- Large scripts that require parsing and execution.

### Ways to Optimize CRP

#### 1. Minimize Critical Resources

Reduce the number and size of resources required for initial rendering.

#### 2. Use defer for Scripts

```html
<script src="/assets/app.js" defer></script>
```

`defer` downloads the script without blocking HTML parsing and executes it after HTML parsing completes, before `DOMContentLoaded`.

#### 3. Use async When Appropriate

```html
<script src="/assets/analytics.js" async></script>
```

`async` downloads the script in parallel and executes it as soon as it is available. Execution can interrupt HTML parsing.

Use it for independent scripts that do not depend on execution order.

#### 4. Minify and Compress Assets

Reduce CSS and JavaScript transfer size.

#### 5. Inline Critical CSS Carefully

Critical styles can be placed directly in HTML to reduce the delay before the initial content is styled.

Avoid inlining excessive CSS because it increases HTML size.

#### 6. Preload Important Resources

```html
<link
    rel="preload"
    href="/fonts/inter.woff2"
    as="font"
    type="font/woff2"
    crossorigin
/>
```

Preloading tells the browser to prioritize a resource needed soon.

#### 7. Lazy Load Non-Critical Images

```html
<img
    src="/images/report.png"
    loading="lazy"
    alt="Report"
/>
```

Do not lazy-load an important above-the-fold image that is a likely Largest Contentful Paint element.

### Important Interview Point

Critical Rendering Path optimization focuses on minimizing the time required for the browser to render meaningful initial content.

---

## 12. Core Web Vitals

Core Web Vitals are Google's user experience metrics used to evaluate loading performance, interactivity, and visual stability.

The three primary Core Web Vitals are:

1. Largest Contentful Paint (LCP).
2. Interaction to Next Paint (INP).
3. Cumulative Layout Shift (CLS).

### 12.1 Largest Contentful Paint (LCP)

LCP measures how quickly the largest visible content element is rendered within the viewport.

Common LCP elements include:

- Large images.
- Hero sections.
- Large text blocks.
- Poster images.

**Good LCP:** 2.5 seconds or less.

**Needs Improvement:** More than 2.5 seconds and up to 4 seconds.

**Poor LCP:** More than 4 seconds.

#### Common Causes of Poor LCP

- Slow server response.
- Large images.
- Render-blocking CSS or JavaScript.
- Slow font loading.
- Unoptimized frontend bundles.
- Late discovery of important resources.

#### Optimization Techniques

- Optimize images using suitable modern formats.
- Compress assets.
- Improve server response time.
- Use CDN caching.
- Preload important images and fonts when appropriate.
- Reduce render-blocking resources.
- Avoid lazy-loading the LCP image.

### 12.2 Interaction to Next Paint (INP)

INP measures the responsiveness of a webpage by observing the latency of interactions throughout a user's visit.

Examples:

- Clicking a button.
- Typing in a search box.
- Selecting a dropdown.
- Interacting with navigation.

**Good INP:** 200 milliseconds or less.

**Needs Improvement:** More than 200 milliseconds and up to 500 milliseconds.

**Poor INP:** More than 500 milliseconds.

#### Common Causes of Poor INP

- Long-running JavaScript tasks.
- Expensive event handlers.
- Large component re-renders.
- Heavy synchronous computations.
- Excessive DOM updates.

#### Optimization Techniques

- Break up long JavaScript tasks.
- Reduce unnecessary re-renders.
- Use Web Workers for suitable CPU-intensive calculations.
- Debounce or throttle frequent event handlers.
- Use `useTransition` for appropriate non-urgent updates.
- Reduce expensive synchronous operations.

### 12.3 Cumulative Layout Shift (CLS)

CLS measures unexpected visual layout shifts during a page's lifetime.

Example:

A user tries to click a button, but an image loads above it and pushes the button downward.

This is a layout shift.

**Good CLS:** 0.1 or less.

**Needs Improvement:** More than 0.1 and up to 0.25.

**Poor CLS:** More than 0.25.

#### Common Causes

- Images without dimensions.
- Advertisements inserted dynamically.
- Web fonts causing layout changes.
- Content injected above existing content.
- Dynamically loaded banners.

#### Optimization Techniques

Reserve image dimensions:

```html
<img
    src="/images/employee.png"
    width="400"
    height="300"
    alt="Employee"
/>
```

Reserve space for dynamic content:

```css
.banner-container {
    min-height: 120px;
}
```

Use appropriate font-loading strategies and avoid inserting unexpected content above existing content.

### Core Web Vitals Comparison

| Metric | Measures | Good Score |
|---|---|---|
| LCP | Loading performance | <= 2.5 seconds |
| INP | Interaction responsiveness | <= 200 ms |
| CLS | Visual stability | <= 0.1 |

These thresholds are evaluated at the 75th percentile of page visits, separately for mobile and desktop.

### Other Important Performance Metrics

| Metric | Description |
|---|---|
| FCP | First Contentful Paint |
| TTFB | Time to First Byte |
| TBT | Total Blocking Time |
| Speed Index | How quickly visible content is populated |
| TTI | Time to Interactive; a legacy Lighthouse metric |

Important: First Input Delay (FID) was replaced by INP as a Core Web Vital in March 2024.

---

## 13. Network Waterfall Analysis

Network waterfall analysis is the process of examining how browser resources are requested, downloaded, and processed over time.

It helps identify network-related performance bottlenecks.

### Where to Find It

In Chrome DevTools:

1. Open the application.
2. Press `F12`.
3. Select the Network tab.
4. Reload the page.
5. Examine the requests and timing information.

### Example Network Waterfall

```text
Resource             Start       Duration

index.html            0 ms        100 ms
styles.css           50 ms        150 ms
app.js               60 ms        300 ms
vendor.js            70 ms        400 ms
dashboard.js        450 ms        200 ms
employees API       500 ms        350 ms
profile.png         550 ms        100 ms
```

This is illustrative timing data, not an actual browser measurement.

### Important Network Timing Phases

| Phase | Meaning |
|---|---|
| Queueing | Waiting before request processing |
| Stalled | Waiting for connection or other browser constraints |
| DNS Lookup | Resolving the domain name |
| Initial Connection | Establishing the connection |
| SSL | TLS handshake |
| Request Sent | Sending the HTTP request |
| Waiting / TTFB | Waiting for the first response byte |
| Content Download | Receiving response data |

### What to Analyze

#### 1. Large JavaScript Files

Identify unnecessarily large bundles.

Possible solutions:

- Code splitting.
- Tree shaking.
- Minification.
- Compression.
- Dependency optimization.

#### 2. Slow API Requests

Identify requests with high response times.

Possible causes:

- Slow database queries.
- Backend processing delays.
- Network latency.
- Excessive payload size.
- Missing indexes.

Possible solutions:

- Backend query optimization.
- Pagination.
- Caching.
- Response compression.
- Reducing unnecessary API calls.

#### 3. Duplicate API Requests

Check whether multiple components request the same resource.

Possible solutions:

- TanStack Query caching.
- Shared data fetching.
- Correct query keys.
- Avoiding unnecessary Effects.

#### 4. Render-Blocking Resources

Identify CSS or JavaScript that delays initial rendering.

Possible solutions:

- Defer non-critical scripts.
- Optimize CSS delivery.
- Remove unused CSS.
- Use code splitting.

#### 5. Large Images

Inspect image transfer size and format.

Possible solutions:

- WebP or AVIF.
- Responsive image sizes.
- Compression.
- Lazy loading for non-critical images.
- CDN delivery.

### Useful Chrome DevTools Features

- Network tab.
- Disable cache.
- Preserve log.
- Throttling profiles.
- Initiator column.
- Timing tab.
- Performance panel.
- Coverage tab.

### Important Interview Point

Network waterfall analysis helps distinguish frontend execution delays from backend response delays and network transfer bottlenecks.

---

## 14. Lighthouse

Lighthouse is an automated tool for auditing web application quality and performance.

It evaluates several aspects of a webpage and generates a report with metrics and improvement suggestions.

### Lighthouse Audit Categories

1. Performance.
2. Accessibility.
3. Best Practices.
4. SEO.

Progressive Web App (PWA) audits are no longer a standard Lighthouse category in modern versions.

### How to Run Lighthouse

Using Chrome DevTools:

1. Open the application in Chrome.
2. Press `F12`.
3. Select Lighthouse.
4. Choose the required device mode.
5. Select audit categories.
6. Click Analyze page load.

Alternatively, use Lighthouse from the command line.

### Installing Lighthouse

```bash
npm install -g lighthouse
```

### Running Lighthouse

```bash
lighthouse https://example.com --view
```

For mobile emulation:

```bash
lighthouse https://example.com --preset=perf --view
```

### Lighthouse Performance Metrics

Lighthouse uses lab measurements to estimate performance.

Important metrics include:

- First Contentful Paint.
- Largest Contentful Paint.
- Total Blocking Time.
- Cumulative Layout Shift.
- Speed Index.

INP is an important field Core Web Vital, but it is not directly measured by a normal Lighthouse lab run because it requires real user interaction data.

### Lighthouse Performance Score

The Performance score is calculated using weighted lab metrics.

Current Lighthouse scoring gives the following approximate weights:

| Metric | Weight |
|---|---:|
| First Contentful Paint | 10% |
| Speed Index | 10% |
| Largest Contentful Paint | 25% |
| Total Blocking Time | 30% |
| Cumulative Layout Shift | 25% |

### Lighthouse Score Interpretation

| Score | Rating |
|---|---|
| 90–100 | Good |
| 50–89 | Needs Improvement |
| 0–49 | Poor |

### Lighthouse vs PageSpeed Insights

| Lighthouse | PageSpeed Insights |
|---|---|
| Auditing engine and tool | Google performance analysis service |
| Provides lab measurements | Provides lab data and field data when available |
| Can run locally | Analyzes a publicly accessible URL |
| Useful during development | Useful for production performance monitoring |

### Lighthouse Limitations

- Results vary based on device and network conditions.
- Lab results may differ from real user experiences.
- A high score does not guarantee a good experience for every user.
- Backend and network conditions affect measurements.
- Repeated tests may produce different scores.

### Best Practices

- Run audits in production-like conditions.
- Test both mobile and desktop.
- Fix the largest performance bottlenecks first.
- Compare results before and after optimization.
- Monitor field metrics in production.
- Avoid optimizing only for a Lighthouse score.

---

## 15. Practical Frontend Performance Optimization: React + Spring Boot

Consider an enterprise compliance dashboard containing:

- 10,000+ operational metrics.
- Employee and department records.
- Compliance control information.
- Audit logs.
- Data visualization.
- Multiple REST APIs.

Loading and rendering everything at once can cause performance problems.

### Problem 1: Large Initial Bundle

**Problem:** Dashboard, reports, administration, and analytics modules are loaded together.

**Solution:**

- Route-based code splitting.
- React.lazy.
- Dynamic imports.
- Tree shaking.
- Bundle analysis.

### Problem 2: Large Employee Table

**Problem:** Thousands of records are rendered simultaneously.

**Solution:**

- Server-side pagination.
- Virtualization.
- API filtering.
- Sorting at the backend.

### Problem 3: Repeated API Requests

**Problem:** Multiple components request the same employee information.

**Solution:**

- TanStack Query.
- Shared query keys.
- Appropriate stale times.
- Query invalidation after mutations.

### Problem 4: Search Triggers Too Many Requests

**Problem:** Every character typed triggers a backend API call.

**Solution:**

- Debouncing.
- Request cancellation.
- Backend pagination.
- Search indexing where appropriate.

### Problem 5: Slow Dashboard Rendering

**Problem:** Large calculations and unnecessary component renders make the UI unresponsive.

**Solution:**

- React.memo where beneficial.
- useMemo for expensive calculations.
- useCallback when stable callback references matter.
- useTransition for suitable non-urgent updates.
- Web Workers for expensive CPU-bound calculations.

### Problem 6: Slow Initial Page Load

**Problem:** Large JavaScript and image resources delay initial rendering.

**Solution:**

- Image optimization.
- Brotli or Gzip compression.
- CDN caching.
- Critical CSS optimization.
- Preloading important resources.
- Lazy loading non-critical resources.

### Recommended Architecture

```text
                 React Frontend
                       |
          +------------+------------+
          |                         |
          v                         v
    Client State              Server State
    Redux Toolkit             TanStack Query
          |                         |
          +------------+------------+
                       |
                       v
                 REST API Calls
                       |
                       v
                 Spring Boot
                       |
          +------------+------------+
          |                         |
          v                         v
    Business Logic             Redis Cache
          |
          v
      PostgreSQL
```

### Performance Monitoring Workflow

```text
Identify Performance Problem
           |
           v
Chrome DevTools / Lighthouse
           |
           v
Analyze Rendering and Network
           |
           v
Identify Root Cause
           |
           v
Apply Optimization
           |
           v
Measure Again
           |
           v
Monitor Production Metrics
```

---

## 16. Common Frontend Performance Interview Questions

### Q1. What is frontend performance optimization?

It is the process of improving loading speed, responsiveness, rendering efficiency, and resource utilization in a web application.

### Q2. What causes unnecessary React re-renders?

Common causes include parent rendering, state updates, context changes, prop changes, and external store updates.

### Q3. What is memoization?

Memoization stores calculated results or reusable references to avoid unnecessary repeated work.

### Q4. What is the difference between useMemo and useCallback?

`useMemo` memoizes a calculated value, while `useCallback` memoizes a function reference.

### Q5. What is React.memo?

It is a higher-order component that can skip rendering when props are unchanged.

### Q6. What is bundle optimization?

It reduces JavaScript and CSS bundle size and execution cost to improve application loading performance.

### Q7. What is tree shaking?

Tree shaking removes unused code from production bundles using static module analysis.

### Q8. What is code splitting?

Code splitting divides a large application into smaller independently loadable bundles.

### Q9. What is a dynamic import?

A dynamic import loads a JavaScript module at runtime and returns a Promise.

### Q10. What is the difference between debouncing and throttling?

Debouncing executes after a period of inactivity. Throttling limits how frequently a function can execute during continuous events.

### Q11. What is virtualization?

Virtualization renders only visible items from a large collection instead of creating DOM elements for every item.

### Q12. What is infinite scrolling?

Infinite scrolling loads additional records automatically as the user approaches the bottom of a list.

### Q13. What is the difference between pagination and virtualization?

Pagination limits how much data is fetched or displayed per page. Virtualization limits how many elements are rendered in the DOM.

### Q14. What is the browser rendering pipeline?

It is the process of constructing DOM and CSSOM, creating the render tree, calculating layout, painting, and compositing the final page.

### Q15. What is reflow?

Reflow is the browser's recalculation of element geometry and layout.

### Q16. What is repaint?

Repaint is the process of redrawing visual changes without necessarily recalculating layout.

### Q17. What is layout thrashing?

Layout thrashing occurs when repeated DOM reads and writes force the browser to perform expensive synchronous layout calculations.

### Q18. What is the Critical Rendering Path?

It is the sequence of operations needed to render the initial visible content of a webpage.

### Q19. What are Core Web Vitals?

They are Google's user experience metrics for loading performance, interactivity, and visual stability.

The three primary metrics are LCP, INP, and CLS.

### Q20. What is LCP?

Largest Contentful Paint measures how quickly the largest visible content element is rendered.

### Q21. What is INP?

Interaction to Next Paint measures responsiveness across user interactions throughout a page visit.

### Q22. What is CLS?

Cumulative Layout Shift measures unexpected visual movement of page content.

### Q23. What is network waterfall analysis?

It analyzes browser resource requests and their timing to identify slow API calls, large files, connection delays, and render-blocking resources.

### Q24. What is Lighthouse?

Lighthouse is an automated auditing tool that measures performance, accessibility, best practices, and SEO.

### Q25. What is the difference between Lighthouse and PageSpeed Insights?

Lighthouse is an auditing engine that provides lab measurements. PageSpeed Insights combines Lighthouse lab data with field data from real users when available.

### Q26. How would you optimize a React application with thousands of records?

I would use server-side pagination or cursor-based fetching, virtualization for large rendered lists, TanStack Query for caching, and React performance profiling to identify expensive components.

### Q27. How would you reduce initial page load time?

I would analyze the bundle, remove unused dependencies, apply tree shaking, split routes, compress assets, optimize images, and prioritize critical resources.

### Q28. How would you identify whether a slow page is caused by the frontend or backend?

I would inspect the Chrome Network waterfall, API response timings, JavaScript execution, and rendering performance. Slow API response times suggest backend or network issues, while long scripting and rendering tasks suggest frontend bottlenecks.

---

## 17. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| Re-render Optimization | Avoid unnecessary expensive rendering |
| React.memo | Memoizes component rendering based on props |
| useMemo | Memoizes calculated values |
| useCallback | Memoizes function references |
| Bundle Optimization | Reduces bundle size and execution cost |
| Tree Shaking | Removes unused code |
| Dynamic Import | Loads modules at runtime |
| Code Splitting | Creates smaller independently loadable bundles |
| Debouncing | Executes after inactivity |
| Throttling | Limits execution frequency |
| Virtualization | Renders only visible list items |
| Infinite Scrolling | Loads more data while scrolling |
| Pagination | Divides data into pages |
| DOM | Represents document structure |
| CSSOM | Represents parsed CSS |
| Render Tree | Combines relevant DOM and CSS information |
| Layout | Calculates element geometry |
| Paint | Draws visual elements |
| Compositing | Combines rendering layers |
| Reflow | Recalculates layout |
| Repaint | Redraws visual appearance |
| Critical Rendering Path | Steps required for initial rendering |
| LCP | Loading performance |
| INP | Interaction responsiveness |
| CLS | Visual stability |
| Network Waterfall | Shows resource request timings |
| Lighthouse | Automated web performance audit |

## 18. SDE-2 Interview Preparation Checklist

Be prepared to explain and implement:

1. Why React components re-render and how to optimize rendering.
2. React.memo vs useMemo vs useCallback.
3. Bundle analysis and optimization techniques.
4. Tree shaking and ES module behavior.
5. Dynamic imports and route-based code splitting.
6. Debouncing and throttling with JavaScript.
7. Virtualization using TanStack Virtual.
8. Infinite scrolling using IntersectionObserver.
9. Offset-based vs cursor-based pagination.
10. Browser rendering pipeline.
11. Reflow, repaint, and layout thrashing.
12. Critical Rendering Path optimization.
13. LCP, INP, and CLS with their thresholds.
14. Chrome DevTools Network waterfall analysis.
15. Lighthouse lab metrics vs real-user field metrics.
16. Optimizing a large React dashboard connected to Spring Boot APIs.


# 5.6 Frontend Architecture

## 1. Component-Driven Development

Component-driven development is an approach in which a user interface is built using small, independent, reusable components.

Instead of creating an entire page as one large component, the application is divided into smaller components, each responsible for a specific UI feature or behavior.

### 1.1 What Is a Component?

A component is an independent and reusable piece of UI.

Examples:
- Button.
- Input field.
- Navigation bar.
- Header.
- Sidebar.
- Data table.
- Modal.
- Dashboard card.
- Pagination.

Example using React:

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;
}

function Button({
  label,
  onClick,
  disabled = false
}: ButtonProps) {
  return (
    <button
      onClick={onClick}
      disabled={disabled}
    >
      {label}
    </button>
  );
}

export default Button;
```

Usage:

```tsx
<Button
  label="Save"
  onClick={() => console.log("Saved")}
/>
```

### 1.2 Component Hierarchy

A React application commonly follows a component hierarchy.

```text
Application
 ├── Header
 ├── Sidebar
 ├── MainContent
 │    ├── Dashboard
 │    │    ├── SummaryCard
 │    │    ├── Chart
 │    │    └── DataTable
 │    └── UserManagement
 └── Footer
```

Parent components pass data to child components through props.

### 1.3 Benefits

- Reusability: Build once and reuse across multiple pages.
- Maintainability: Changes remain localized.
- Testability: Components can be tested independently.
- Consistency: Common UI elements behave consistently.
- Scalability: New features can be developed without modifying the entire application.
- Collaboration: Multiple developers can work on different components.

### 1.4 Best Practices

- Keep components focused on a single responsibility.
- Avoid unnecessarily large components.
- Separate business logic from presentation where appropriate.
- Use TypeScript interfaces for component props.
- Avoid excessive prop drilling.
- Extract repeated UI into reusable components.
- Avoid creating abstractions for components that are unlikely to be reused.

**Enterprise example:** A governance dashboard can use reusable `DataTable`, `StatusBadge`, `FilterPanel`, `Pagination`, and `SummaryCard` components across compliance, audit, and risk-management modules.

---

## 2. Feature-Based Folder Structure

A folder structure defines how frontend source code is organized.

There are two common approaches:

1. Layer-based structure.
2. Feature-based structure.

### 2.1 Layer-Based Structure

Code is grouped according to technical responsibility.

```text
src/
 ├── components/
 ├── pages/
 ├── hooks/
 ├── services/
 ├── contexts/
 ├── utils/
 ├── types/
 └── App.tsx
```

Advantages:
- Simple for small applications.
- Easy to identify technical responsibilities.

Disadvantages:
- Related feature files are spread across multiple folders.
- Large applications become difficult to maintain.
- Feature ownership becomes less clear.

### 2.2 Feature-Based Structure

Code is grouped according to business functionality.

Example:

```text
src/
 ├── app/
 │    ├── App.tsx
 │    ├── router.tsx
 │    └── providers.tsx
 │
 ├── features/
 │    ├── authentication/
 │    │    ├── components/
 │    │    ├── hooks/
 │    │    ├── services/
 │    │    ├── types/
 │    │    └── pages/
 │    │
 │    ├── dashboard/
 │    │    ├── components/
 │    │    ├── hooks/
 │    │    ├── services/
 │    │    └── pages/
 │    │
 │    ├── users/
 │    │    ├── components/
 │    │    ├── hooks/
 │    │    ├── services/
 │    │    ├── types/
 │    │    └── pages/
 │    │
 │    └── compliance/
 │         ├── components/
 │         ├── hooks/
 │         ├── services/
 │         ├── types/
 │         └── pages/
 │
 ├── shared/
 │    ├── components/
 │    ├── hooks/
 │    ├── utils/
 │    ├── constants/
 │    └── types/
 │
 ├── layouts/
 ├── services/
 └── main.tsx
```

### 2.3 Feature-Based vs Layer-Based

| Feature-based | Layer-based |
|---|---|
| Organized by business feature | Organized by technical responsibility |
| Related files stay together | Related files may be distributed |
| Suitable for large applications | Suitable for small applications |
| Supports feature ownership | Can create centralized dependencies |
| Easier to isolate features | Easier to locate files by technical type |

### 2.4 What Belongs in Shared?

The `shared` directory contains functionality used by multiple features.

Examples:
- Common buttons and inputs.
- Date formatting utilities.
- Generic API response types.
- Reusable hooks.
- Common constants.
- Design-system components.

Avoid placing feature-specific business logic in shared folders.

**Best practice:** Prefer feature-based organization for large enterprise applications while keeping genuinely reusable code in shared modules.

---

## 3. Design Systems

A design system is a collection of reusable UI components, design guidelines, tokens, and standards used to create consistent user experiences.

It provides a common visual language across an application or multiple applications.

### 3.1 Main Elements

**1. Design tokens**

Tokens define reusable design values.

Examples:

```css
:root {
  --color-primary: #2563eb;
  --color-danger: #dc2626;
  --color-success: #16a34a;

  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;

  --radius-md: 8px;

  --font-size-sm: 14px;
  --font-size-md: 16px;
  --font-size-lg: 20px;
}
```

**2. UI components**

- Buttons.
- Inputs.
- Dropdowns.
- Modals.
- Tables.
- Cards.
- Navigation components.

**3. Design guidelines**

- Typography.
- Colors.
- Spacing.
- Layout.
- Accessibility.
- Responsive behavior.
- Interaction patterns.

**4. Component documentation**

Documentation explains:
- Component purpose.
- Available properties.
- Usage examples.
- Variants.
- Accessibility requirements.

Tools commonly used:
- Storybook.
- Figma.
- Material UI.
- Ant Design.
- Tailwind CSS.

### 3.2 Example: Design System Button

```tsx
type ButtonVariant =
  | "primary"
  | "secondary"
  | "danger";

interface ButtonProps {
  children: React.ReactNode;
  variant?: ButtonVariant;
  onClick?: () => void;
}

function Button({
  children,
  variant = "primary",
  onClick
}: ButtonProps) {
  return (
    <button
      className={`btn btn-${variant}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
}
```

Usage:

```tsx
<Button variant="primary">
  Save
</Button>

<Button variant="danger">
  Delete
</Button>
```

### 3.3 Benefits

- Consistent UI across applications.
- Faster development.
- Reduced duplicated code.
- Centralized styling and behavior.
- Easier accessibility improvements.
- Simplified design-to-development collaboration.

**Enterprise example:** Multiple applications such as user management, compliance monitoring, and reporting can use the same design-system components.

---

## 4. Reusable Components

Reusable components are UI components designed to work in multiple places without duplicating implementation.

### 4.1 Characteristics

- Accept configurable props.
- Have clearly defined responsibilities.
- Avoid feature-specific assumptions.
- Support different data and use cases.
- Provide consistent behavior.

### 4.2 Generic Data Table Example

```tsx
interface Column<T> {
  key: keyof T;
  title: string;
}

interface DataTableProps<T> {
  data: T[];
  columns: Column<T>[];
}

function DataTable<T>({
  data,
  columns
}: DataTableProps<T>) {
  return (
    <table>
      <thead>
        <tr>
          {columns.map(column => (
            <th key={String(column.key)}>
              {column.title}
            </th>
          ))}
        </tr>
      </thead>

      <tbody>
        {data.map((row, index) => (
          <tr key={index}>
            {columns.map(column => (
              <td key={String(column.key)}>
                {String(row[column.key] ?? "")}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

Usage:

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

const users: User[] = [
  {
    id: 1,
    name: "John",
    email: "john@example.com"
  }
];

const columns: Column<User>[] = [
  { key: "id", title: "ID" },
  { key: "name", title: "Name" },
  { key: "email", title: "Email" }
];

<DataTable
  data={users}
  columns={columns}
/>
```

In a production implementation, use a stable unique identifier such as `row.id` instead of an array index when available.

### 4.3 Types of Reusable Components

| Type | Examples |
|---|---|
| Basic components | Button, Input, Label |
| Layout components | Container, Grid, Sidebar |
| Data components | Table, Pagination, Chart |
| Feedback components | Toast, Alert, Modal |
| Form components | Select, Checkbox, DatePicker |
| Navigation components | Breadcrumb, Tabs, Menu |

### 4.4 Reusable Component vs Feature Component

| Reusable component | Feature component |
|---|---|
| Used across features | Used for a specific business feature |
| Generic behavior | Business-specific behavior |
| Configured through props | Often uses feature-specific services |
| Example: DataTable | Example: ComplianceControlTable |

**Best practice:** Do not make every component generic. A component should become reusable when there is a real need for reuse or consistency.

---

## 5. Micro-Frontends

Micro-frontends are an architectural approach in which a large frontend application is divided into smaller, independently developed and deployed frontend applications.

The concept is similar to microservices in backend architecture.

### 5.1 Traditional Frontend vs Micro-Frontend

**Traditional frontend:**

```text
Single Frontend Application
       |
       ├── Authentication
       ├── Dashboard
       ├── User Management
       ├── Reporting
       └── Compliance
```

All modules are generally built and deployed together.

**Micro-frontend architecture:**

```text
                 Main Shell
                     |
          ┌──────────┼──────────┐
          |          |          |
       Dashboard   Users     Reporting
       Frontend    Frontend   Frontend
          |          |          |
       Team A      Team B     Team C
```

Each frontend module can have its own:
- Source code.
- Development team.
- Build pipeline.
- Deployment lifecycle.
- Testing strategy.

### 5.2 Common Integration Approaches

**1. Build-time integration**

Frontend modules are packaged together during the build process.

Advantages:
- Simple runtime behavior.
- Integration issues can be detected during builds.

Disadvantages:
- Independent deployment is limited.
- Changes may require rebuilding the complete application.

**2. Runtime integration**

Frontend modules are loaded dynamically when the application runs.

Examples:
- Webpack Module Federation.
- Import maps.
- Runtime module loading.

**3. Route-based integration**

Different frontend applications are loaded based on URL paths.

Example:

```text
/company/dashboard/*
    -> Dashboard Application

/company/users/*
    -> User Management Application

/company/reports/*
    -> Reporting Application
```

### 5.3 Webpack Module Federation

Module Federation allows independently built JavaScript applications to expose and consume modules at runtime.

Example configuration concept:

```javascript
new ModuleFederationPlugin({
  name: "dashboard",
  filename: "remoteEntry.js",

  exposes: {
    "./Dashboard": "./src/Dashboard"
  },

  shared: {
    react: {
      singleton: true
    },
    "react-dom": {
      singleton: true
    }
  }
});
```

A host application can consume the remote module:

```tsx
const Dashboard = React.lazy(
  () => import("dashboard/Dashboard")
);
```

This is a simplified example; production configurations also need remote URL configuration, TypeScript declarations where applicable, shared dependency version management, and failure handling.

### 5.4 Challenges

- Shared dependency management.
- Authentication consistency.
- Routing coordination.
- Cross-application communication.
- CSS conflicts.
- Duplicate libraries.
- Independent deployment compatibility.
- Monitoring and debugging.
- Version management.

### 5.5 Communication Between Micro-Frontends

Common approaches:

- Custom browser events.
- Shared state libraries.
- URL and query parameters.
- Shared authentication/session mechanisms.
- Explicit APIs exposed by the host application.

Prefer loosely coupled communication instead of direct dependencies between frontend modules.

### 5.6 When to Use Micro-Frontends

Use them when:
- Multiple teams own different business domains.
- Teams require independent deployments.
- The application has a large and evolving codebase.
- Different modules have different release schedules.

Avoid them for small applications because they introduce additional operational and architectural complexity.

---

## 6. Routing

Routing determines which page or component should be displayed for a particular URL.

React applications commonly use React Router.

### 6.1 Installing React Router

```bash
npm install react-router-dom
```

### 6.2 Basic Routing

```tsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route
          path="/"
          element={<Home />}
        />

        <Route
          path="/dashboard"
          element={<Dashboard />}
        />

        <Route
          path="/users"
          element={<Users />}
        />
      </Routes>
    </BrowserRouter>
  );
}
```

### 6.3 Navigation

Use `Link` or `NavLink` for navigation without a full page reload.

```tsx
import { Link } from "react-router-dom";

function Navigation() {
  return (
    <nav>
      <Link to="/dashboard">
        Dashboard
      </Link>

      <Link to="/users">
        Users
      </Link>
    </nav>
  );
}
```

### 6.4 Dynamic Routes

Dynamic routes accept values through URL parameters.

```tsx
<Route
  path="/users/:userId"
  element={<UserDetails />}
/>
```

Access the parameter:

```tsx
import { useParams } from "react-router-dom";

function UserDetails() {
  const { userId } = useParams();

  return <h2>User ID: {userId}</h2>;
}
```

URL:

```text
/users/101
```

The `userId` value is `101`.

### 6.5 Nested Routes

Nested routes allow multiple pages to share a common layout.

```tsx
import { Outlet } from "react-router-dom";

function DashboardLayout() {
  return (
    <div>
      <Sidebar />

      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

Configuration:

```tsx
<Route
  path="/dashboard"
  element={<DashboardLayout />}
>
  <Route
    index
    element={<Dashboard />}
  />

  <Route
    path="users"
    element={<Users />}
  />

  <Route
    path="reports"
    element={<Reports />}
  />
</Route>
```

The `Outlet` renders the matched child route.

### 6.6 Programmatic Navigation

```tsx
import { useNavigate } from "react-router-dom";

function Login() {
  const navigate = useNavigate();

  function handleLogin() {
    navigate("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}
```

Use programmatic navigation when navigation depends on an action, such as successful login or form submission.

---

## 7. Protected Routes

Protected routes restrict access to specific frontend pages based on authentication status.

For example:
- Dashboard requires login.
- User management requires login.
- Login page is accessible without authentication.

### 7.1 Authentication Context

```tsx
import {
  createContext,
  useContext
} from "react";

interface AuthContextType {
  isAuthenticated: boolean;
}

const AuthContext =
  createContext<AuthContextType | null>(null);

export function useAuth() {
  const context = useContext(AuthContext);

  if (!context) {
    throw new Error(
      "useAuth must be used within AuthProvider"
    );
  }

  return context;
}
```

### 7.2 Protected Route Implementation

```tsx
import {
  Navigate,
  Outlet
} from "react-router-dom";

function ProtectedRoute() {
  const { isAuthenticated } = useAuth();

  if (!isAuthenticated) {
    return (
      <Navigate
        to="/login"
        replace
      />
    );
  }

  return <Outlet />;
}
```

### 7.3 Route Configuration

```tsx
<Routes>
  <Route
    path="/login"
    element={<Login />}
  />

  <Route element={<ProtectedRoute />}>
    <Route
      path="/dashboard"
      element={<Dashboard />}
    />

    <Route
      path="/users"
      element={<Users />}
    />
  </Route>
</Routes>
```

### 7.4 Important Security Considerations

Frontend route protection is not sufficient for application security.

A user can:
- Modify JavaScript.
- Change local storage.
- Call APIs directly.
- Modify requests through browser developer tools.

Therefore, the backend must independently validate authentication and authorization for every protected operation.

**Recommended approach:**
- Authenticate users through a trusted backend.
- Use secure session cookies or an appropriate token-based mechanism.
- Prefer `HttpOnly`, `Secure`, and suitable `SameSite` cookie settings when using cookie-based authentication.
- Validate permissions on the backend.
- Never trust frontend authentication flags.

---

## 8. Role-Based UI

Role-based UI means displaying or hiding frontend elements according to the user's roles and permissions.

Example roles:
- ADMIN.
- MANAGER.
- AUDITOR.
- USER.

### 8.1 Role-Based Rendering

```tsx
type Role =
  | "ADMIN"
  | "MANAGER"
  | "AUDITOR"
  | "USER";

interface User {
  id: number;
  name: string;
  roles: Role[];
}

function UserManagement({
  user
}: {
  user: User;
}) {
  const canManageUsers =
    user.roles.includes("ADMIN");

  return (
    <div>
      <h2>User Management</h2>

      {canManageUsers && (
        <button>
          Create User
        </button>
      )}
    </div>
  );
}
```

### 8.2 Permission-Based UI

For enterprise applications, permissions are often more flexible than hardcoded roles.

Example permissions:

```text
USER_READ
USER_CREATE
USER_UPDATE
USER_DELETE
REPORT_VIEW
REPORT_EXPORT
AUDIT_VIEW
```

A user may have multiple roles, and each role can contain multiple permissions.

```tsx
interface User {
  id: number;
  permissions: string[];
}

function hasPermission(
  user: User,
  permission: string
): boolean {
  return user.permissions.includes(permission);
}
```

Usage:

```tsx
{hasPermission(user, "USER_DELETE") && (
  <button>
    Delete User
  </button>
)}
```

### 8.3 Role-Based Route Protection

```tsx
import {
  Navigate,
  Outlet
} from "react-router-dom";

function RoleProtectedRoute({
  allowedRoles
}: {
  allowedRoles: string[];
}) {
  const { user, isAuthenticated } = useAuth();

  if (!isAuthenticated || !user) {
    return <Navigate to="/login" replace />;
  }

  const hasAccess = user.roles.some(
    role => allowedRoles.includes(role)
  );

  if (!hasAccess) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <Outlet />;
}
```

Usage:

```tsx
<Route
  element={
    <RoleProtectedRoute
      allowedRoles={["ADMIN", "MANAGER"]}
    />
  }
>
  <Route
    path="/users"
    element={<Users />}
  />
</Route>
```

The backend must enforce the same permissions independently. Hiding a button does not prevent a user from calling the corresponding API.

### 8.4 RBAC vs ABAC

| RBAC | ABAC |
|---|---|
| Role-Based Access Control | Attribute-Based Access Control |
| Access depends on assigned roles | Access depends on attributes and policies |
| Simpler to implement | More flexible |
| Example: ADMIN can delete users | Example: Manager can edit records belonging to their department |
| Suitable for many enterprise systems | Useful for complex access policies |

---

## 9. API Integration

API integration allows frontend applications to communicate with backend services.

A React application commonly communicates with Spring Boot through REST APIs.

### 9.1 Typical API Request Flow

```text
React Component
      |
      v
Custom Hook / Query Layer
      |
      v
API Service
      |
      v
HTTP Client (fetch / Axios)
      |
      v
Spring Boot REST Controller
      |
      v
Service Layer
      |
      v
Repository
      |
      v
Database
```

### 9.2 Using Fetch API

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

async function getUsers(): Promise<User[]> {
  const response = await fetch(
    "/api/users"
  );

  if (!response.ok) {
    throw new Error(
      `Request failed: ${response.status}`
    );
  }

  return response.json();
}
```

### 9.3 API Integration Using useEffect

```tsx
import {
  useEffect,
  useState
} from "react";

function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          "/api/users",
          {
            signal: controller.signal
          }
        );

        if (!response.ok) {
          throw new Error(
            "Unable to fetch users"
          );
        }

        const data: User[] =
          await response.json();

        setUsers(data);
      } catch (err) {
        if (
          err instanceof Error &&
          err.name !== "AbortError"
        ) {
          setError(err.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    loadUsers();

    return () => {
      controller.abort();
    };
  }, []);

  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

### 9.4 API Integration Using Axios

Installation:

```bash
npm install axios
```

Create a reusable Axios instance:

```tsx
import axios from "axios";

export const apiClient = axios.create({
  baseURL: "/api",
  timeout: 10000,
  headers: {
    "Content-Type": "application/json"
  }
});
```

Create an API service:

```tsx
export async function getUsers(): Promise<User[]> {
  const response =
    await apiClient.get<User[]>("/users");

  return response.data;
}
```

Advantages of Axios:
- Centralized configuration.
- Request and response interceptors.
- Automatic JSON transformation for common JSON responses.
- Convenient timeout configuration.
- Simplified request handling.

### 9.5 Request and Response Interceptors

Interceptors can centralize common request and response behavior.

Example:

```tsx
apiClient.interceptors.request.use(
  config => {
    // Add request metadata or authentication
    // according to the application's auth design.
    return config;
  }
);
```

Response interceptor:

```tsx
apiClient.interceptors.response.use(
  response => response,
  error => {
    if (error.response?.status === 401) {
      // Handle expired or invalid authentication.
    }

    return Promise.reject(error);
  }
);
```

Avoid automatically retrying every failed request. Retries should account for idempotency, authentication, network failures, and server responses.

### 9.6 Server State vs Client State

**Server state:**
- Data fetched from APIs.
- User records.
- Dashboard metrics.
- Compliance controls.
- Reports.

**Client state:**
- Modal visibility.
- Selected tab.
- Temporary form input.
- Sidebar visibility.
- Local UI preferences.

Libraries:
- Redux Toolkit.
- TanStack Query.
- Zustand.
- React Context.

TanStack Query is particularly useful for server state because it provides caching, request deduplication, refetching, retries, and mutation handling.

---

## 10. Error Boundaries

Error boundaries are React components that catch JavaScript errors occurring during rendering, in lifecycle methods, and in constructors of their descendant component trees.

They prevent a component rendering failure from crashing the entire application UI.

### 10.1 Why Error Boundaries Are Needed

Consider a dashboard with multiple sections:

```text
Dashboard
 ├── UserSummary
 ├── ComplianceChart
 ├── RiskMetrics
 └── RecentActivities
```

If `ComplianceChart` throws an error during rendering, an error boundary around that section can display a fallback instead of allowing the error to take down the entire dashboard.

### 10.2 Class-Based Error Boundary

React's traditional error boundary API uses class components.

```tsx
import React from "react";

interface Props {
  children: React.ReactNode;
}

interface State {
  hasError: boolean;
}

class ErrorBoundary extends React.Component<
  Props,
  State
> {
  state: State = {
    hasError: false
  };

  static getDerivedStateFromError(): State {
    return {
      hasError: true
    };
  }

  componentDidCatch(
    error: Error,
    info: React.ErrorInfo
  ) {
    console.error(
      "Component error:",
      error,
      info.componentStack
    );

    // Send sanitized diagnostic information
    // to an application monitoring service.
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          Something went wrong.
        </div>
      );
    }

    return this.props.children;
  }
}
```

Usage:

```tsx
<ErrorBoundary>
  <Dashboard />
</ErrorBoundary>
```

### 10.3 Error Boundary Limitations

Error boundaries do not automatically catch:
- Errors in event handlers.
- Errors in asynchronous callbacks.
- Errors in timers.
- Errors in server-side rendering.
- Errors thrown inside the boundary itself.

Use `try/catch` for event handlers and asynchronous operations.

### 10.4 API Errors vs Rendering Errors

| API errors | Rendering errors |
|---|---|
| Occur during network operations | Occur while rendering components |
| Handle with try/catch or query error states | Handle with error boundaries |
| Examples: 401, 404, 500, timeout | Examples: invalid property access, rendering exception |
| Often display inline error messages | Display fallback UI |

**Best practice:** Use error boundaries at application, route, and important feature boundaries. Combine them with API-level error handling and centralized logging.

---

## 11. Form Validation

Form validation ensures that user input meets business and technical requirements before submission.

### 11.1 Types of Validation

**Client-side validation:**
- Required fields.
- Email format.
- Password length.
- Numeric ranges.
- Date constraints.
- Input patterns.

**Server-side validation:**
- Business rules.
- Database constraints.
- Authorization.
- Duplicate records.
- Domain-specific rules.

Client-side validation improves user experience but must never replace backend validation.

### 11.2 Basic HTML Validation

```tsx
function RegistrationForm() {
  return (
    <form>
      <input
        type="email"
        required
        placeholder="Email"
      />

      <input
        type="password"
        minLength={8}
        required
        placeholder="Password"
      />

      <button type="submit">
        Register
      </button>
    </form>
  );
}
```

### 11.3 Controlled Form Example

```tsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    if (!email.includes("@")) {
      setError("Enter a valid email address");
      return;
    }

    setError("");

    // Submit login request.
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">
        Email
      </label>

      <input
        id="email"
        value={email}
        onChange={event =>
          setEmail(event.target.value)
        }
      />

      {error && <p role="alert">{error}</p>}

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

### 11.4 React Hook Form

React Hook Form is a library for managing form state and validation efficiently.

Installation:

```bash
npm install react-hook-form
```

Example:

```tsx
import { useForm } from "react-hook-form";

interface LoginFormData {
  email: string;
  password: string;
}

function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors }
  } = useForm<LoginFormData>();

  function onSubmit(data: LoginFormData) {
    console.log(data);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("email", {
          required: "Email is required",
          pattern: {
            value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
            message: "Invalid email"
          }
        })}
      />

      {errors.email && (
        <p role="alert">
          {errors.email.message}
        </p>
      )}

      <input
        type="password"
        {...register("password", {
          required: "Password is required",
          minLength: {
            value: 8,
            message: "Minimum 8 characters"
          }
        })}
      />

      {errors.password && (
        <p role="alert">
          {errors.password.message}
        </p>
      )}

      <button type="submit">
        Login
      </button>
    </form>
  );
}
```

### 11.5 Schema-Based Validation with Zod

Zod provides runtime validation and TypeScript type inference.

Installation:

```bash
npm install zod @hookform/resolvers
```

Example:

```tsx
import { z } from "zod";

const loginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8)
});

type LoginFormData =
  z.infer<typeof loginSchema>;
```

Integration:

```tsx
import { zodResolver } from "@hookform/resolvers/zod";
import { useForm } from "react-hook-form";

const form = useForm<LoginFormData>({
  resolver: zodResolver(loginSchema)
});
```

### 11.6 Form Validation Best Practices

- Validate on the client for immediate feedback.
- Validate again on the backend.
- Show clear and actionable error messages.
- Associate labels with input fields.
- Avoid losing form data after failed submissions.
- Prevent duplicate submissions.
- Handle loading and submission states.
- Use schema-based validation for complex forms.
- Do not expose sensitive backend details in validation messages.

---

## 12. Accessibility (WCAG)

Accessibility means designing applications so that people with different abilities can use them.

WCAG stands for Web Content Accessibility Guidelines.

WCAG is published by the W3C.

### 12.1 Four Core Principles: POUR

| Principle | Meaning |
|---|---|
| Perceivable | Information must be available to users through their senses |
| Operable | UI must be usable through different interaction methods |
| Understandable | Content and behavior must be understandable |
| Robust | Content must work with assistive technologies |

### 12.2 Perceivable

Examples:
- Provide alternative text for meaningful images.
- Use sufficient color contrast.
- Provide captions for relevant video content.
- Do not communicate information through color alone.

```tsx
<img
  src="/profile.png"
  alt="User profile"
/>
```

Decorative images should generally use empty alternative text:

```tsx
<img
  src="/decoration.svg"
  alt=""
/>
```

### 12.3 Operable

Examples:
- Support keyboard navigation.
- Ensure visible focus indicators.
- Provide accessible controls.
- Avoid keyboard traps.
- Allow users sufficient time to interact.

A button should be keyboard accessible by default:

```tsx
<button onClick={handleSave}>
  Save
</button>
```

Avoid using a clickable `div` as a replacement for a button when a native button provides the required behavior.

### 12.4 Understandable

Examples:
- Use clear labels.
- Provide meaningful error messages.
- Maintain consistent navigation.
- Use predictable interaction patterns.
- Explain required input formats.

```tsx
<label htmlFor="email">
  Email Address
</label>

<input
  id="email"
  type="email"
  required
/>
```

### 12.5 Robust

Examples:
- Use semantic HTML.
- Ensure compatibility with screen readers.
- Use ARIA attributes when native HTML semantics are insufficient.
- Follow correct document structure.

### 12.6 ARIA

ARIA stands for Accessible Rich Internet Applications.

It provides attributes that help assistive technologies understand custom UI elements.

Example:

```tsx
<button
  aria-label="Close dialog"
  onClick={closeDialog}
>
  X
</button>
```

Use semantic HTML first. ARIA should supplement correct HTML semantics rather than replace them.

### 12.7 WCAG Conformance Levels

| Level | Description |
|---|---|
| A | Minimum accessibility requirements |
| AA | Commonly targeted conformance level |
| AAA | More demanding accessibility requirements |

WCAG 2.2 is a current W3C Recommendation. Accessibility requirements should be selected according to applicable laws, organizational policies, and product needs.

### 12.8 Accessibility Testing Tools

- Lighthouse.
- axe DevTools.
- WAVE.
- NVDA.
- VoiceOver.
- Keyboard-only testing.

### 12.9 Accessibility Best Practices

- Use semantic HTML.
- Provide keyboard navigation.
- Maintain visible focus states.
- Use meaningful labels and alt text.
- Ensure sufficient contrast.
- Support screen readers.
- Associate validation errors with fields.
- Test dialogs, menus, and custom controls with keyboard and assistive technologies.

---

## 13. Responsive Design

Responsive design ensures that an application adapts to different screen sizes and devices.

Examples:
- Desktop.
- Laptop.
- Tablet.
- Mobile.

### 13.1 Responsive Design Techniques

- CSS media queries.
- Flexible layouts.
- CSS Grid.
- Flexbox.
- Relative units.
- Responsive images.
- Mobile-first design.

### 13.2 Media Query Example

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

@media (max-width: 1024px) {
  .container {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

### 13.3 Mobile-First Design

Mobile-first design starts with smaller screens and progressively enhances the layout for larger screens.

```css
.card {
  padding: 12px;
  width: 100%;
}

@media (min-width: 768px) {
  .card {
    padding: 20px;
  }
}

@media (min-width: 1200px) {
  .card {
    max-width: 400px;
  }
}
```

### 13.4 CSS Grid vs Flexbox

| CSS Grid | Flexbox |
|---|---|
| Two-dimensional layout | Primarily one-dimensional layout |
| Controls rows and columns | Controls items along a main axis |
| Suitable for dashboards | Suitable for navigation bars |
| Useful for complex page layouts | Useful for component alignment |

### 13.5 Responsive Images

```html
<img
  src="small-image.jpg"
  srcset="
    small-image.jpg 480w,
    medium-image.jpg 800w,
    large-image.jpg 1200w
  "
  sizes="
    (max-width: 600px) 100vw,
    50vw
  "
  alt="Dashboard preview"
/>
```

### 13.6 Responsive Design Best Practices

- Start with mobile layouts.
- Avoid fixed widths where flexibility is needed.
- Use relative sizing.
- Test on different viewport sizes.
- Ensure tables work on smaller screens.
- Make buttons and interactive targets easy to operate.
- Avoid horizontal scrolling unless appropriate for the content.
- Test text scaling and browser zoom.

---

## 14. SSR, CSR and Hydration

These are different techniques for rendering frontend applications.

### 14.1 Client-Side Rendering (CSR)

In CSR, the browser downloads JavaScript and renders the application on the client.

Flow:

```text
Browser Request
      |
      v
Server Returns HTML
      |
      v
Browser Downloads JavaScript
      |
      v
JavaScript Executes
      |
      v
React Renders UI
```

Example:

```tsx
import { createRoot } from "react-dom/client";

createRoot(
  document.getElementById("root")!
).render(<App />);
```

Advantages:
- Rich interactive applications.
- Smooth navigation after initial loading.
- Backend can focus on APIs.
- Good fit for authenticated internal dashboards.

Disadvantages:
- Initial rendering may depend heavily on JavaScript.
- Search engine indexing can be more challenging if content is not rendered or indexed appropriately.
- Initial loading can be slower on weak devices or networks.

### 14.2 Server-Side Rendering (SSR)

In SSR, HTML is generated on the server for each request or through an appropriate server rendering strategy.

Flow:

```text
Browser Request
      |
      v
Application Server
      |
      v
React Generates HTML
      |
      v
Browser Receives HTML
      |
      v
User Sees Initial Content
      |
      v
JavaScript Loads
      |
      v
Hydration Makes UI Interactive
```

Advantages:
- Faster initial content visibility in many scenarios.
- Useful for SEO-sensitive pages.
- Content can be rendered before client JavaScript executes.
- Useful for dynamic, publicly accessible pages.

Disadvantages:
- Server infrastructure becomes more complex.
- Rendering can consume server resources.
- Data fetching and caching require careful design.
- Browser-only APIs cannot be used during server rendering.

### 14.3 Hydration

Hydration is the process of attaching React's event handlers and interactive behavior to HTML that was already rendered on the server.

Example:

```tsx
import {
  hydrateRoot
} from "react-dom/client";

hydrateRoot(
  document.getElementById("root")!,
  <App />
);
```

In hydration, React expects the client-rendered structure to match the server-generated HTML.

### 14.4 Hydration Mismatch

A hydration mismatch occurs when server-rendered HTML differs from what React expects during client rendering.

Common causes:
- Using `Date.now()` during rendering.
- Using random values.
- Reading `window` or `localStorage` during server rendering.
- Different server and client data.
- Invalid HTML nesting.
- Locale-dependent formatting differences.

Problematic example:

```tsx
function CurrentTime() {
  return (
    <p>{Date.now()}</p>
  );
}
```

The server and browser may produce different values.

A safer approach is to render browser-dependent values after the component mounts:

```tsx
import {
  useEffect,
  useState
} from "react";

function CurrentTime() {
  const [time, setTime] = useState<number | null>(
    null
  );

  useEffect(() => {
    setTime(Date.now());
  }, []);

  return (
    <p>
      {time ?? "Loading time..."}
    </p>
  );
}
```

### 14.5 SSR vs CSR

| Feature | CSR | SSR |
|---|---|---|
| HTML generation | Primarily browser | Server |
| Initial content | Depends on client rendering | Can arrive as rendered HTML |
| Interactivity | After JavaScript executes | After hydration |
| SEO | Depends on rendering and indexing strategy | Often easier for content-heavy pages |
| Server workload | Usually lower for rendering | Higher rendering workload |
| Use cases | Internal dashboards, SPAs | Public websites, content platforms |

### 14.6 Static Site Generation (SSG)

Static Site Generation generates HTML during the build process instead of rendering it for every request.

Useful for:
- Documentation.
- Blogs.
- Marketing pages.
- Product information pages.

### 14.7 Incremental Static Regeneration (ISR)

ISR allows statically generated pages to be regenerated after deployment based on a configured revalidation strategy.

It combines the performance benefits of static pages with the ability to update content without rebuilding the entire site.

---

## 15. Next.js Fundamentals

Next.js is a React framework that provides routing, rendering strategies, data fetching capabilities, and other application-level features.

It supports:
- Server-side rendering.
- Static site generation.
- Client-side rendering.
- Server Components.
- API route handlers.
- File-system routing.
- Image optimization.
- Metadata management.

### 15.1 React vs Next.js

| React | Next.js |
|---|---|
| UI library | React-based framework |
| Routing requires an additional library or solution | Built-in file-system routing |
| CSR is common in traditional SPA setups | Supports SSR, SSG, CSR and other rendering approaches |
| Requires additional setup for many application features | Provides integrated application features |
| UI-focused | Full application framework |

React is a library. Next.js builds on React and provides an application framework.

### 15.2 Creating a Next.js Application

```bash
npx create-next-app@latest my-app
```

Start development server:

```bash
cd my-app
npm run dev
```

### 15.3 App Router Folder Structure

Modern Next.js applications commonly use the App Router.

```text
src/
 ├── app/
 │    ├── layout.tsx
 │    ├── page.tsx
 │    ├── globals.css
 │    │
 │    ├── dashboard/
 │    │    └── page.tsx
 │    │
 │    ├── users/
 │    │    ├── page.tsx
 │    │    └── [id]/
 │    │         └── page.tsx
 │    │
 │    └── api/
 │         └── users/
 │              └── route.ts
 │
 ├── components/
 ├── features/
 ├── hooks/
 └── lib/
```

### 15.4 File-Based Routing

Next.js uses folders and special files to define routes.

| File | URL |
|---|---|
| `app/page.tsx` | `/` |
| `app/dashboard/page.tsx` | `/dashboard` |
| `app/users/page.tsx` | `/users` |
| `app/users/[id]/page.tsx` | `/users/:id` |

Example:

```tsx
export default function DashboardPage() {
  return (
    <h1>Dashboard</h1>
  );
}
```

The file `app/dashboard/page.tsx` automatically creates the `/dashboard` route.

### 15.5 Layouts

Layouts provide shared UI across multiple routes.

```tsx
export default function RootLayout({
  children
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body>
        <header>
          Application Header
        </header>

        <main>{children}</main>
      </body>
    </html>
  );
}
```

Nested layouts allow different application sections to have their own navigation and structure.

### 15.6 Server Components

In the Next.js App Router, components are Server Components by default.

Server Components:
- Execute on the server.
- Can fetch data directly from server-side sources.
- Can access server-only resources.
- Reduce the amount of JavaScript sent to the browser.
- Cannot use client-only React hooks such as `useState` and `useEffect`.

Example:

```tsx
interface User {
  id: number;
  name: string;
}

async function getUsers(): Promise<User[]> {
  const response = await fetch(
    "https://api.example.com/users",
    {
      cache: "no-store"
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

`cache: "no-store"` requests fresh data rather than using the persistent Next.js fetch cache for that request.

### 15.7 Client Components

Client Components are required when a component needs:
- React state.
- React effects.
- Event handlers.
- Browser APIs.
- Client-side interactivity.

Add the `"use client"` directive at the top of the file.

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button
        onClick={() => setCount(count + 1)}
      >
        Increment
      </button>
    </div>
  );
}
```

### 15.8 Server Components vs Client Components

| Server Components | Client Components |
|---|---|
| Execute on the server | Execute in the browser after delivery and may also be pre-rendered |
| Cannot use `useState` and `useEffect` | Can use state and effects |
| Cannot directly use browser APIs | Can use browser APIs after appropriate client execution |
| Good for data fetching and static content | Good for interactive UI |
| Do not add their own client-side JavaScript bundle | Their client-side JavaScript is included in the bundle |

**Best practice:** Keep components as Server Components by default and introduce Client Components only where interactivity is needed.

### 15.9 Client-Side Navigation

Next.js provides the `Link` component.

```tsx
import Link from "next/link";

export default function Navigation() {
  return (
    <nav>
      <Link href="/dashboard">
        Dashboard
      </Link>

      <Link href="/users">
        Users
      </Link>
    </nav>
  );
}
```

### 15.10 Dynamic Routes

Folder:

```text
app/
 └── users/
      └── [id]/
           └── page.tsx
```

Example for current Next.js App Router versions:

```tsx
interface Props {
  params: Promise<{
    id: string;
  }>;
}

export default async function UserPage({
  params
}: Props) {
  const { id } = await params;

  return (
    <h1>User ID: {id}</h1>
  );
}
```

In some older Next.js versions, `params` is provided as a synchronous object. Follow the API for the version used by the project.

### 15.11 API Route Handlers

Next.js supports backend endpoints through Route Handlers.

File:

```text
app/api/users/route.ts
```

Example:

```tsx
import {
  NextResponse
} from "next/server";

export async function GET() {
  const users = [
    {
      id: 1,
      name: "John"
    }
  ];

  return NextResponse.json(users);
}
```

POST example:

```tsx
export async function POST(request: Request) {
  const body = await request.json();

  return NextResponse.json(
    {
      message: "User created",
      user: body
    },
    {
      status: 201
    }
  );
}
```

Route Handlers can be used for backend-for-frontend functionality, lightweight endpoints, or integration with external services.

For a large Spring Boot enterprise backend, Next.js can remain the frontend framework while Spring Boot owns core business logic, domain services, and persistence.

### 15.12 Next.js and Spring Boot Integration

Typical architecture:

```text
                Browser
                   |
                   v
             Next.js App
                   |
          ┌────────┴────────┐
          |                 |
     Server Components   Client Components
          |                 |
          └────────┬────────┘
                   |
                   v
             Spring Boot APIs
                   |
                   v
              Microservices
                   |
                   v
                Database
```

Example:

```tsx
async function getDashboardData() {
  const response = await fetch(
    `${process.env.API_BASE_URL}/dashboard`,
    {
      cache: "no-store"
    }
  );

  if (!response.ok) {
    throw new Error(
      "Unable to fetch dashboard data"
    );
  }

  return response.json();
}
```

Environment variable:

```env
API_BASE_URL=https://api.example.com
```

Do not prefix server-only secrets with `NEXT_PUBLIC_`. Variables with that prefix can be exposed to browser-side code.

### 15.13 Next.js Authentication and Authorization

Authentication can be implemented using:
- Secure session cookies.
- Authentication libraries.
- OAuth 2.0 / OpenID Connect.
- A trusted backend authentication service.

Important considerations:
- Validate sessions on the server.
- Protect server-rendered routes and data access.
- Do not rely only on middleware or client-side redirects.
- Enforce authorization in Spring Boot APIs.
- Keep secrets on the server.
- Prevent unauthorized access to server-side data.

### 15.14 When to Use Next.js

Use Next.js when:
- SEO matters.
- Public pages need fast initial content.
- Server rendering is useful.
- The application needs integrated routing and rendering strategies.
- You want server-side data fetching and React interactivity.

A traditional React SPA may be sufficient for internal dashboards and authenticated enterprise applications where SEO is not important.

---

## 16. Enterprise Frontend Architecture Example

Consider an enterprise governance, risk, and compliance platform.

The application contains:
- Authentication.
- Dashboard.
- User management.
- Compliance controls.
- Audit management.
- Reporting.
- Role-based access.

### 16.1 Suggested Architecture

```text
                  React Application
                          |
                          v
                    Application
                          |
             ┌────────────┼────────────┐
             |            |            |
          Routing     Auth Provider  Query Provider
             |            |            |
             v            v            v
          Layouts      User Context  TanStack Query
             |
     ┌───────┼──────────────┐
     |       |              |
 Dashboard  Users       Compliance
     |       |              |
     v       v              v
 Components Components   Components
     |       |              |
     └───────┼──────────────┘
             |
             v
        API Service Layer
             |
             v
        Spring Boot APIs
             |
             v
       Backend Microservices
             |
             v
          Database
```

### 16.2 Suggested Folder Structure

```text
src/
 ├── app/
 │    ├── App.tsx
 │    ├── router.tsx
 │    └── providers.tsx
 │
 ├── features/
 │    ├── auth/
 │    │    ├── components/
 │    │    ├── hooks/
 │    │    ├── services/
 │    │    └── types/
 │    │
 │    ├── dashboard/
 │    │    ├── components/
 │    │    ├── hooks/
 │    │    ├── services/
 │    │    └── pages/
 │    │
 │    ├── compliance/
 │    │    ├── components/
 │    │    ├── hooks/
 │    │    ├── services/
 │    │    └── types/
 │    │
 │    ├── users/
 │    │    ├── components/
 │    │    ├── hooks/
 │    │    ├── services/
 │    │    └── pages/
 │    │
 │    └── reports/
 │         ├── components/
 │         ├── hooks/
 │         ├── services/
 │         └── pages/
 │
 ├── shared/
 │    ├── components/
 │    ├── hooks/
 │    ├── utils/
 │    ├── constants/
 │    └── types/
 │
 ├── layouts/
 ├── services/
 └── styles/
```

### 16.3 Architectural Responsibilities

| Layer | Responsibility |
|---|---|
| App | Application initialization and providers |
| Routing | URL-to-page mapping and route configuration |
| Layouts | Shared page structure |
| Features | Business-specific frontend modules |
| Shared | Reusable UI and utilities |
| Services | API communication |
| Hooks | Reusable React behavior |
| State management | Client state and server state coordination |
| Backend APIs | Business rules, validation, authorization, and persistence |

### 16.4 Important Design Decisions

1. Use feature-based folder organization.
2. Keep common UI in a shared component library.
3. Use a centralized API client.
4. Use TanStack Query for server state where appropriate.
5. Use Context or Redux Toolkit for suitable client state.
6. Implement route-level authentication checks.
7. Apply permission-based rendering.
8. Enforce all authorization rules in Spring Boot.
9. Use error boundaries and API error handling.
10. Follow WCAG accessibility practices.
11. Make dashboards responsive.
12. Use lazy loading and code splitting for large modules.
13. Monitor frontend errors and performance.
14. Consider micro-frontends only when independent ownership and deployment justify the complexity.

---

## 17. Common Frontend Architecture Mistakes

| Mistake | Better approach |
|---|---|
| One very large component | Split by responsibility |
| Duplicating UI code | Build reusable components |
| Putting everything in shared | Keep business code inside features |
| Mixing API calls into every component | Use API services and query hooks |
| Storing all state globally | Separate local, global, and server state |
| Relying only on protected routes | Enforce authorization on backend APIs |
| Building unnecessary micro-frontends | Start with a modular frontend |
| Ignoring accessibility | Include accessibility in component design |
| Using fixed layouts | Use responsive CSS |
| Ignoring API failure states | Handle loading, errors, and empty states |
| Using excessive Client Components in Next.js | Prefer Server Components when appropriate |
| Exposing secrets in frontend code | Keep secrets on the server |
| Using error boundaries for API errors | Handle API failures through query or request state |

---

## 18. Interview Questions and Answers

### Q1. What is component-driven development?

Component-driven development is an approach where the UI is divided into small, reusable components. Each component has a clear responsibility and communicates with other components through props, state, and composition.

### Q2. What is the difference between feature-based and layer-based folder structures?

Feature-based architecture groups files by business functionality, while layer-based architecture groups files by technical responsibility.

Feature-based structures are generally easier to scale in large enterprise applications because related components, hooks, services, and types remain together.

### Q3. What is a design system?

A design system is a collection of reusable UI components, design tokens, guidelines, and documentation that ensures consistent design and behavior across applications.

### Q4. What are micro-frontends?

Micro-frontends divide a large frontend application into smaller independently developed and deployed applications.

They are useful when multiple teams need independent ownership and deployment of different business modules.

### Q5. What is Module Federation?

Module Federation is a Webpack feature that allows separately built applications to expose and consume JavaScript modules at runtime.

It is commonly used to integrate micro-frontends.

### Q6. What is the difference between authentication and authorization?

Authentication verifies who the user is.

Authorization determines what the authenticated user is allowed to do.

### Q7. Why is frontend route protection insufficient?

Frontend route protection only controls the user interface. Users can still call backend APIs directly or modify browser-side state.

The backend must independently validate authentication and authorization.

### Q8. What is RBAC?

Role-Based Access Control is an authorization model in which permissions are assigned to roles, and users receive permissions through their assigned roles.

Example: An ADMIN can manage users, while an AUDITOR can view audit records.

### Q9. What is the difference between role-based and permission-based UI?

Role-based UI checks a user's assigned roles. Permission-based UI checks specific actions the user is allowed to perform.

Permission-based checks provide more flexibility when users can have multiple roles or customized permissions.

### Q10. What is an API service layer?

An API service layer centralizes HTTP communication and separates API-related logic from UI components.

It improves reusability, testability, and maintainability.

### Q11. What is an error boundary?

An error boundary is a React component that catches rendering errors in its descendant component tree and displays fallback UI instead of allowing the entire application section to crash.

### Q12. Can error boundaries catch errors in asynchronous API calls?

No. Errors in asynchronous operations and event handlers must be handled separately using `try/catch` or query error states.

### Q13. What is the difference between client-side and server-side validation?

Client-side validation provides immediate feedback to users. Server-side validation enforces security and business rules.

Both are required for reliable applications.

### Q14. What is WCAG?

WCAG stands for Web Content Accessibility Guidelines. It defines standards for making web content accessible.

Its four principles are Perceivable, Operable, Understandable, and Robust (POUR).

### Q15. What is responsive design?

Responsive design allows a website to adapt its layout and behavior to different screen sizes using media queries, flexible layouts, CSS Grid, Flexbox, and responsive images.

### Q16. What is the difference between CSR and SSR?

CSR primarily renders UI in the browser using JavaScript, while SSR generates HTML on the server before sending it to the browser.

SSR can improve initial content delivery and SEO for appropriate pages. CSR is commonly used for highly interactive applications.

### Q17. What is hydration?

Hydration is the process of attaching React's event handlers and interactive behavior to HTML generated on the server.

### Q18. What is a hydration mismatch?

It occurs when the HTML rendered on the server differs from the markup React expects during client-side hydration.

Common causes include random values, timestamps, browser-only APIs, and inconsistent data.

### Q19. What is the difference between React and Next.js?

React is a UI library. Next.js is a React-based framework that provides routing, rendering strategies, data fetching capabilities, and other application-level features.

### Q20. What are Server Components in Next.js?

Server Components execute on the server and can fetch data or access server-side resources without sending their own component JavaScript to the browser.

They cannot use client-side hooks such as `useState` and `useEffect`.

### Q21. When should you use Client Components in Next.js?

Use Client Components when you need:
- React state.
- Event handlers.
- Effects.
- Browser APIs.
- Interactive UI.

### Q22. What is the difference between Server Components and SSR?

Server Components describe where and how a component executes. SSR describes a rendering strategy that generates HTML on the server.

They are related but not interchangeable concepts. Next.js can use Server Components as part of its rendering architecture.

### Q23. How would you structure a large enterprise React application?

I would use a feature-based folder structure, a shared design system, centralized API services, reusable hooks, clear routing, and appropriate state management.

I would also enforce permissions on the backend, introduce error boundaries, and establish accessibility and performance standards.

### Q24. When would you choose micro-frontends over a modular React application?

I would choose micro-frontends when different teams need independent ownership, technology choices, and deployment schedules.

If one team can manage the application through clear feature modules, a modular monolith frontend is usually simpler and more cost-effective.

### Q25. How would you optimize a large enterprise dashboard?

I would:
- Split code by route and feature.
- Lazy-load large components.
- Use server-side pagination.
- Virtualize large tables.
- Cache API data.
- Avoid unnecessary re-renders.
- Use appropriate state management.
- Optimize images and assets.
- Monitor Core Web Vitals and frontend errors.

---

## 19. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| Component-driven development | Build UI using reusable components |
| Feature-based structure | Organize code by business functionality |
| Design system | Shared components, tokens, and guidelines |
| Reusable components | Generic components configured through props |
| Micro-frontends | Independently developed and deployed frontend modules |
| Routing | Maps URLs to UI components |
| Protected routes | Restrict page access based on authentication |
| Role-based UI | Display features based on roles or permissions |
| API integration | Connect frontend with backend services |
| Error boundaries | Catch descendant rendering errors |
| Form validation | Validate user input on client and server |
| WCAG | Web accessibility guidelines |
| Responsive design | Adapt UI to different screen sizes |
| CSR | Rendering primarily in the browser |
| SSR | Generate HTML on the server |
| Hydration | Attach interactivity to server-rendered HTML |
| SSG | Generate HTML during build time |
| ISR | Regenerate static pages based on a revalidation strategy |
| Next.js | React framework with routing and rendering capabilities |
| Server Components | Execute on the server |
| Client Components | Support browser interactivity and React hooks |

## 20. SDE-2 Frontend Architecture Preparation Checklist

- [ ] Explain component-driven development.
- [ ] Design a feature-based React folder structure.
- [ ] Explain reusable components and design systems.
- [ ] Compare micro-frontends with modular frontend architecture.
- [ ] Implement nested and dynamic routes.
- [ ] Implement protected routes.
- [ ] Implement role- and permission-based UI.
- [ ] Explain why backend authorization is mandatory.
- [ ] Build centralized API integration.
- [ ] Handle API loading, error, and empty states.
- [ ] Implement React error boundaries.
- [ ] Implement form validation using React Hook Form and Zod.
- [ ] Explain WCAG and the POUR principles.
- [ ] Build responsive layouts using CSS Grid and Flexbox.
- [ ] Explain CSR, SSR, SSG, ISR, and hydration.
- [ ] Explain hydration mismatch scenarios.
- [ ] Understand Next.js App Router.
- [ ] Explain Server Components vs Client Components.
- [ ] Integrate Next.js with Spring Boot APIs.
- [ ] Discuss frontend security, performance, and scalability.

**Most important SDE-2 discussion areas:** Feature-based architecture, state management, API integration, authentication vs authorization, micro-frontends, SSR vs CSR, Next.js Server Components, accessibility, and frontend performance.

# 5.7 Frontend Security and Testing

## 1. Cross-Site Scripting (XSS)

Cross-Site Scripting (XSS) is a security vulnerability in which an attacker injects malicious JavaScript or HTML into a web application, causing it to execute in another user's browser.

XSS can be used to:
- Steal sensitive information accessible to JavaScript.
- Perform unauthorized actions as the victim.
- Modify page content.
- Redirect users to malicious websites.
- Capture user input.
- Abuse an authenticated session.

### 1.1 How XSS Works

Consider an application that displays user comments.

An attacker submits:

```html
<script>
  alert("Malicious JavaScript executed");
</script>
```

If the application inserts this input into the page as executable HTML, the browser may execute the script.

### 1.2 Types of XSS

**1. Stored XSS**

Malicious content is stored in the application database and executed whenever another user views the affected page.

Example:

```text
Attacker submits malicious comment
             |
             v
Backend stores comment
             |
             v
Victim opens comments page
             |
             v
Browser renders unsafe content
             |
             v
Malicious script executes
```

Common locations:
- Comments.
- User profiles.
- Product descriptions.
- Messages.
- Support tickets.

**2. Reflected XSS**

Malicious input is included in an HTTP request and reflected in the server's response without proper encoding.

Example:

```text
Attacker creates malicious URL
             |
             v
Victim opens URL
             |
             v
Server reflects unsafe input
             |
             v
Browser executes injected script
```

**3. DOM-Based XSS**

DOM-based XSS occurs when client-side JavaScript processes untrusted data and inserts it into the DOM using an unsafe operation.

Example of unsafe code:

```javascript
const params = new URLSearchParams(
  window.location.search
);

const message = params.get("message");

document.getElementById("output").innerHTML =
  message;
```

If `message` contains malicious HTML, the browser may interpret it as markup.

Safer approach:

```javascript
const output = document.getElementById("output");

output.textContent = message ?? "";
```

`textContent` treats the value as text instead of parsing it as HTML.

### 1.3 React and XSS Prevention

React escapes text interpolated through JSX by default.

Safer example:

```tsx
function UserComment({
  comment
}: {
  comment: string;
}) {
  return <p>{comment}</p>;
}
```

React treats `comment` as text instead of executable HTML.

Avoid:

```tsx
function UserComment({
  comment
}: {
  comment: string;
}) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: comment
      }}
    />
  );
}
```

`dangerouslySetInnerHTML` bypasses React's normal text escaping and can introduce XSS if the HTML is untrusted.

If HTML rendering is genuinely required, sanitize it with a well-maintained HTML sanitizer such as DOMPurify and use an appropriate security policy.

Example:

```tsx
import DOMPurify from "dompurify";

function RichText({
  html
}: {
  html: string;
}) {
  const cleanHTML = DOMPurify.sanitize(html);

  return (
    <div
      dangerouslySetInnerHTML={{
        __html: cleanHTML
      }}
    />
  );
}
```

Additional precautions:
- Avoid unsafe DOM APIs such as `innerHTML` with untrusted input.
- Use context-appropriate output encoding.
- Validate URL schemes before rendering user-controlled links.
- Keep dependencies updated.
- Apply a restrictive Content Security Policy.
- Avoid evaluating untrusted JavaScript.

### 1.4 XSS Prevention Summary

| Prevention | Purpose |
|---|---|
| Output encoding | Prevent untrusted text from becoming executable markup |
| HTML sanitization | Remove unsafe HTML when rich HTML is required |
| React JSX escaping | Safely render ordinary text |
| Content Security Policy | Restrict script execution sources and behavior |
| Safe DOM APIs | Avoid interpreting untrusted input as HTML |
| Dependency security | Reduce vulnerabilities from third-party libraries |

**Important:** Input validation alone does not prevent XSS. Data must be handled safely in the context where it is rendered.

---

## 2. Cross-Site Request Forgery (CSRF)

Cross-Site Request Forgery (CSRF) is an attack in which an attacker tricks an authenticated user's browser into sending an unintended request to a trusted application.

It commonly targets applications that use automatically attached browser credentials, such as session cookies.

### 2.1 How CSRF Works

Suppose a user is logged into a banking application.

The browser stores an authenticated session cookie.

The user then visits a malicious website while still logged in.

The malicious website attempts to trigger a request to the banking application.

```text
User logs into Banking Application
              |
              v
Browser stores session cookie
              |
              v
User visits malicious website
              |
              v
Malicious website triggers request
              |
              v
Browser may attach banking cookie
              |
              v
Banking application receives request
```

If the application does not implement appropriate CSRF protections, an unintended action may be performed.

### 2.2 CSRF Example

Consider a state-changing endpoint:

```http
POST /api/account/change-email
```

If authentication relies on a session cookie, the browser may automatically attach that cookie to a cross-site request, depending on cookie settings and browser behavior.

The application must verify that the request is legitimate.

### 2.3 CSRF Prevention Techniques

**1. CSRF Token**

The server generates a unique, unpredictable token and associates it with the user's session or request context.

The frontend includes the token in a request header or form field.

Example:

```tsx
async function updateProfile(
  data: ProfileData,
  csrfToken: string
) {
  const response = await fetch(
    "/api/profile",
    {
      method: "POST",
      credentials: "include",
      headers: {
        "Content-Type": "application/json",
        "X-CSRF-TOKEN": csrfToken
      },
      body: JSON.stringify(data)
    }
  );

  if (!response.ok) {
    throw new Error("Profile update failed");
  }

  return response.json();
}
```

The backend validates the token before processing the request.

**2. SameSite Cookies**

Cookie attributes can reduce cross-site cookie transmission.

```http
Set-Cookie: SESSION=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

Common values:

| SameSite | Behavior |
|---|---|
| Strict | Cookie is generally not sent in cross-site contexts |
| Lax | Allows certain top-level cross-site navigations |
| None | Allows cross-site cookie use; requires Secure |

SameSite behavior has browser-specific details. It is an important defense but should not automatically replace CSRF tokens where the application's authentication model requires them.

**3. Origin and Referer Validation**

The backend can validate the `Origin` header and, where appropriate, the `Referer` header to confirm that a request comes from an expected origin.

These checks are additional defenses, not universal replacements for CSRF tokens.

**4. Avoid State-Changing GET Requests**

GET requests should not perform operations such as:
- Deleting users.
- Changing passwords.
- Updating account details.
- Transferring funds.

Use appropriate state-changing HTTP methods and implement CSRF protection when required.

### 2.4 CSRF in Spring Security

Spring Security supports CSRF protection.

For a cookie-based application, one approach is to use `CookieCsrfTokenRepository` and expose the CSRF token to the frontend through a carefully designed integration.

Example configuration:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .csrf(csrf -> csrf
                .csrfTokenRepository(
                    CookieCsrfTokenRepository.withHttpOnlyFalse()
                )
            )
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            );

        return http.build();
    }
}
```

`withHttpOnlyFalse()` permits frontend JavaScript to read the CSRF cookie in the cookie-to-header pattern. This is not suitable for every architecture; the cookie must contain only a CSRF token, never the authentication credential.

The application must also account for Spring Security's CSRF token request handling and ensure that the frontend sends the expected token header.

### 2.5 CSRF vs XSS

| XSS | CSRF |
|---|---|
| Injects malicious script into an application context | Tricks a browser into sending unintended requests |
| Targets the integrity of rendered content and script execution | Targets authenticated request behavior |
| Can steal data accessible to JavaScript | Abuses credentials automatically attached by the browser |
| Prevent with escaping, sanitization, and CSP | Prevent with CSRF tokens, SameSite cookies, and origin checks |

**Important:** XSS can undermine many CSRF protections because malicious same-origin JavaScript may be able to obtain or use CSRF tokens.

---

## 3. Secure Token Storage

Token storage determines where authentication credentials are stored in the browser.

Common authentication tokens include:
- Access token.
- Refresh token.
- ID token.

### 3.1 Access Token

An access token is a credential used to access protected APIs.

Example:

```http
Authorization: Bearer eyJhbGciOi...
```

Access tokens should:
- Have an appropriate expiration time.
- Be transmitted only over HTTPS.
- Be validated by the backend.
- Have appropriate scopes and permissions.
- Be protected against unnecessary exposure.

### 3.2 Refresh Token

A refresh token is used to obtain a new access token without requiring the user to authenticate again.

Refresh tokens are generally more sensitive because they can provide longer-lived access.

Best practices:
- Use rotation where supported.
- Revoke tokens on logout or compromise.
- Detect reuse when using refresh-token rotation.
- Store them in appropriately protected locations.
- Use secure expiration and revocation policies.

### 3.3 Common Browser Storage Options

| Storage | Accessible to JavaScript | Persists after refresh | XSS exposure |
|---|---|---|---|
| localStorage | Yes | Yes | High |
| sessionStorage | Yes | Usually until tab/session ends | High |
| In-memory state | Yes, while application runs | No | Accessible to injected scripts |
| HttpOnly cookie | No | Depends on cookie expiry | Not directly readable by JavaScript |

### 3.4 localStorage

Example:

```javascript
localStorage.setItem(
  "accessToken",
  token
);
```

Reading:

```javascript
const token = localStorage.getItem(
  "accessToken"
);
```

Advantages:
- Easy to implement.
- Persists across browser refreshes.
- Convenient for client-side applications.

Disadvantages:
- Accessible to JavaScript.
- XSS can expose stored credentials.
- Tokens remain until removed or expired.

Avoid storing long-lived sensitive credentials in localStorage when a safer architecture is available.

### 3.5 sessionStorage

Example:

```javascript
sessionStorage.setItem(
  "accessToken",
  token
);
```

Advantages:
- Isolated to a browser tab's session.
- Cleared when the tab's session ends.

Disadvantages:
- Accessible to JavaScript.
- Vulnerable to token theft through XSS.
- Does not eliminate the security risks of browser-side token storage.

### 3.6 In-Memory Token Storage

The application keeps the access token in JavaScript memory.

Example:

```tsx
import { useState } from "react";

function AuthExample() {
  const [accessToken, setAccessToken] =
    useState<string | null>(null);

  return null;
}
```

Advantages:
- Token is not persisted in localStorage.
- Token is generally lost on full page reload.

Disadvantages:
- Still accessible to malicious JavaScript running in the application.
- Requires a refresh or session restoration strategy.
- Application state management becomes more complex.

### 3.7 HttpOnly Secure Cookies

An authentication cookie can be configured with:

```http
Set-Cookie: refreshToken=xyz;
HttpOnly;
Secure;
SameSite=Strict;
Path=/api/auth/refresh
```

Advantages:
- JavaScript cannot read an HttpOnly cookie.
- Browser manages cookie transmission.
- Secure and SameSite attributes provide additional protection.

Disadvantages:
- Cookie-based authentication requires careful CSRF protection.
- Cross-origin deployments require appropriate credential and cookie configuration.
- Cookie scope and domain settings must be designed carefully.

### 3.8 Recommended Authentication Architecture

For many browser-based enterprise applications, a Backend-for-Frontend (BFF) architecture is a strong option.

```text
             Browser
                |
                v
          Frontend Application
                |
                v
        Backend-for-Frontend
                |
                v
        Authentication Provider
                |
                v
          Spring Boot APIs
```

Typical behavior:
1. User authenticates through a trusted identity provider.
2. BFF manages the server-side token lifecycle.
3. Browser receives a secure session cookie.
4. Browser sends requests to the BFF.
5. BFF communicates with backend services using server-managed credentials.
6. Backend services validate identity and permissions.

This reduces the need to expose OAuth tokens directly to browser JavaScript.

### 3.9 Important Security Rules

- Never store passwords in browser storage.
- Never expose refresh tokens unnecessarily to JavaScript.
- Use HTTPS.
- Set appropriate cookie attributes.
- Keep token lifetimes limited.
- Implement logout and revocation.
- Avoid logging access tokens.
- Protect cookie-based authentication against CSRF.
- Never trust a token merely because it exists in browser storage.

**Interview point:** HttpOnly cookies reduce direct JavaScript access to credentials, but they do not prevent XSS from performing actions through the victim's browser.

---

## 4. Content Security Policy (CSP)

Content Security Policy is a browser security mechanism that restricts which resources a webpage is allowed to load or execute.

It helps reduce the impact of XSS and certain content-injection attacks.

### 4.1 Why CSP Is Needed

A browser normally loads resources based on the HTML and JavaScript it receives.

Without appropriate restrictions, an injected script may execute or external malicious resources may load.

CSP allows the application to define trusted sources.

### 4.2 CSP Header Example

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self';
  style-src 'self';
  img-src 'self' data: https:;
  connect-src 'self' https://api.example.com;
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
```

### 4.3 Important CSP Directives

| Directive | Purpose |
|---|---|
| `default-src` | Fallback source for resource types |
| `script-src` | Controls JavaScript sources |
| `style-src` | Controls CSS sources |
| `img-src` | Controls image sources |
| `font-src` | Controls font sources |
| `connect-src` | Controls fetch, XHR, WebSocket, and similar connections |
| `object-src` | Controls plugins such as object/embed |
| `frame-src` | Controls content loaded in frames |
| `frame-ancestors` | Controls which sites can embed the application |
| `base-uri` | Restricts document base URLs |
| `form-action` | Restricts form submission destinations |

### 4.4 Nonce-Based CSP

A nonce is a cryptographically random value generated for a response and associated with authorized script elements.

Example response header:

```http
Content-Security-Policy:
  script-src 'self' 'nonce-randomValue';
```

HTML:

```html
<script nonce="randomValue">
  console.log("Trusted script");
</script>
```

The nonce must be unpredictable and generated securely for each response.

Do not use a hardcoded nonce.

### 4.5 CSP Report-Only Mode

Applications can test a policy without enforcing it.

```http
Content-Security-Policy-Report-Only:
  default-src 'self';
  report-uri /csp-report;
```

This helps identify resources that would be blocked before enabling enforcement.

The modern reporting mechanisms also include the `report-to` directive with a Reporting API endpoint configuration.

### 4.6 CSP Best Practices

- Start with a restrictive policy.
- Avoid `unsafe-inline` and `unsafe-eval` where possible.
- Prefer nonce- or hash-based script authorization when needed.
- Restrict external script sources.
- Use report-only mode during rollout.
- Monitor CSP violations.
- Test the policy with production application dependencies.
- Use CSP together with output encoding and sanitization.

**Important:** CSP is a defense-in-depth mechanism. It does not replace fixing XSS vulnerabilities.

---

## 5. Cross-Origin Resource Sharing (CORS)

CORS stands for Cross-Origin Resource Sharing.

It is a browser security mechanism that controls whether frontend JavaScript from one origin can access resources from another origin.

### 5.1 What Is an Origin?

An origin consists of:

```text
Scheme + Host + Port
```

Example:

```text
Frontend:
https://app.example.com:443

Backend:
https://api.example.com:443
```

These are different origins because their hostnames differ.

Other examples of different origins:

```text
http://localhost:3000
http://localhost:8080

https://app.example.com
http://app.example.com

https://app.example.com
https://api.example.com
```

### 5.2 Same-Origin Policy

The Same-Origin Policy is a browser security mechanism that restricts how documents and scripts from one origin interact with resources from another origin.

CORS allows servers to selectively permit cross-origin access.

### 5.3 How CORS Works

```text
React Application
https://app.example.com
          |
          | HTTP Request
          v
Spring Boot API
https://api.example.com
          |
          v
Server Returns CORS Headers
          |
          v
Browser Checks Allowed Origin
          |
          v
Response Available to JavaScript
```

### 5.4 CORS Headers

Common response headers:

```http
Access-Control-Allow-Origin: https://app.example.com

Access-Control-Allow-Methods:
GET, POST, PUT, DELETE

Access-Control-Allow-Headers:
Content-Type, Authorization

Access-Control-Allow-Credentials: true
```

### 5.5 Preflight Request

For certain cross-origin requests, the browser sends an OPTIONS request before the actual request.

This is called a preflight request.

Example:

```http
OPTIONS /api/users HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type,authorization
```

The server responds with the permitted origins, methods, and headers.

If the preflight succeeds, the browser can send the actual request.

Not every cross-origin request triggers preflight. The browser uses request method, headers, and content type to determine whether it is required.

### 5.6 CORS Configuration in Spring Boot

Example using Spring MVC:

```java
@Configuration
public class CorsConfig {

    @Bean
    WebMvcConfigurer corsConfigurer() {

        return new WebMvcConfigurer() {

            @Override
            public void addCorsMappings(
                    CorsRegistry registry) {

                registry
                    .addMapping("/api/**")
                    .allowedOrigins(
                        "https://app.example.com"
                    )
                    .allowedMethods(
                        "GET",
                        "POST",
                        "PUT",
                        "DELETE"
                    )
                    .allowedHeaders(
                        "Content-Type",
                        "Authorization"
                    );
            }
        };
    }
}
```

For Spring Security applications, configure CORS in the security filter chain as well, so preflight requests are handled correctly before authentication where appropriate.

Example:

```java
@Bean
SecurityFilterChain securityFilterChain(
        HttpSecurity http) throws Exception {

    http
        .cors(Customizer.withDefaults())
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );

    return http.build();
}
```

The CORS configuration must be registered with Spring Security through an appropriate `CorsConfigurationSource` or MVC integration.

### 5.7 CORS with Credentials

If browser requests need cookies:

```javascript
fetch("https://api.example.com/users", {
  credentials: "include"
});
```

The server must return:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

When credentials are allowed, the server cannot use `*` as the allowed origin.

### 5.8 CORS vs CSRF

| CORS | CSRF |
|---|---|
| Controls cross-origin access to responses | Prevents unintended authenticated actions |
| Enforced by browsers | Requires server-side protection |
| Uses allowed-origin and method policies | Uses CSRF tokens, cookie controls, and origin checks |
| Does not authenticate users | Does not authenticate users |

**Important:** CORS is not an authentication or authorization mechanism. It does not prevent all cross-origin requests, and it should not be treated as CSRF protection.

---

## 6. Input Sanitization

Input sanitization is the process of removing or neutralizing unsafe content from input before it is used in a particular context.

It is especially important when applications accept:
- Rich-text content.
- User comments.
- HTML.
- File names.
- URLs.
- Search input.
- User-generated content.

### 6.1 Validation vs Sanitization vs Encoding

| Concept | Purpose | Example |
|---|---|---|
| Validation | Determines whether input meets requirements | Email format validation |
| Sanitization | Removes or transforms unwanted content | Removing unsafe HTML tags |
| Encoding | Represents data safely for a specific output context | HTML entity encoding |

These are different security controls and should not be used interchangeably.

### 6.2 Input Validation Example

```tsx
function validateUsername(
  username: string
): boolean {
  return /^[a-zA-Z0-9_]{3,20}$/.test(username);
}
```

This allows usernames containing:
- Letters.
- Numbers.
- Underscores.
- Between 3 and 20 characters.

Validation must also be performed by the backend.

### 6.3 HTML Sanitization Example

Using DOMPurify:

```tsx
import DOMPurify from "dompurify";

function sanitizeHTML(input: string): string {
  return DOMPurify.sanitize(input);
}
```

Usage:

```tsx
const safeHTML = sanitizeHTML(userProvidedHTML);
```

Sanitization rules should match the application's permitted HTML features.

### 6.4 URL Validation

Avoid blindly rendering user-provided URLs.

Example:

```tsx
function getSafeURL(value: string): string | null {
  try {
    const url = new URL(value);

    if (
      url.protocol !== "https:" &&
      url.protocol !== "http:"
    ) {
      return null;
    }

    return url.toString();
  } catch {
    return null;
  }
}
```

The allowed protocols and destinations should be restricted according to the application's requirements.

### 6.5 File Upload Validation

Frontend checks can improve user experience:

```tsx
function validateFile(file: File): boolean {
  const allowedTypes = [
    "image/png",
    "image/jpeg",
    "application/pdf"
  ];

  const maxSize = 5 * 1024 * 1024;

  return (
    allowedTypes.includes(file.type) &&
    file.size <= maxSize
  );
}
```

However, MIME type and file name checks in the browser are not security guarantees.

The backend must independently validate:
- Actual file content and file signature.
- Allowed formats.
- File size.
- Storage location.
- File name handling.
- Malware scanning where appropriate.
- Access permissions.

### 6.6 Security Best Practices

- Validate input on both frontend and backend.
- Use context-appropriate output encoding.
- Sanitize HTML when rich-text rendering is required.
- Avoid unsafe DOM APIs.
- Validate URLs and protocols.
- Restrict file uploads.
- Never trust browser-side validation.
- Avoid constructing SQL or shell commands from user input on the backend.

---

# Frontend Testing

## 7. Frontend Testing Fundamentals

Frontend testing verifies that components, pages, user interactions, and application workflows behave correctly.

Testing helps identify:
- Functional defects.
- UI rendering issues.
- Regression bugs.
- API integration problems.
- Accessibility issues.
- Browser compatibility problems.

### 7.1 Testing Pyramid

```text
                  /\
                 /  \
                / E2E\
               /------\
              /Integr. \
             /----------\
            / Unit and   \
           / Component    \
          /----------------\
```

A common testing strategy uses:

| Testing level | Purpose | Typical tools |
|---|---|---|
| Unit testing | Test individual functions | Jest, Vitest |
| Component testing | Test UI components and interactions | React Testing Library |
| Integration testing | Test interactions between modules | Vitest/Jest + RTL |
| E2E testing | Test complete user workflows | Playwright, Cypress |

Unit and component tests are generally faster and more numerous. E2E tests are typically fewer because they are slower and involve more dependencies.

### 7.2 Unit Testing

Unit testing verifies a small, isolated unit of code.

Example:

```tsx
export function add(
  a: number,
  b: number
): number {
  return a + b;
}
```

Test:

```tsx
import { describe, it, expect } from "vitest";
import { add } from "./math";

describe("add", () => {
  it("adds two numbers", () => {
    expect(add(2, 3)).toBe(5);
  });
});
```

### 7.3 Component Testing

Component testing verifies:
- Rendering.
- Props.
- User interactions.
- State changes.
- Validation messages.
- Loading and error states.

Example: Testing a button.

### 7.4 Integration Testing

Integration testing verifies that multiple units work together correctly.

Example:

```text
Login Form
    |
    v
Validation
    |
    v
Authentication Service
    |
    v
API Response
    |
    v
Navigation
```

The test checks that these connected parts work together as expected.

### 7.5 End-to-End Testing

E2E testing verifies complete workflows from the user's perspective.

Example:

```text
User opens application
          |
          v
Enters login credentials
          |
          v
Clicks Login
          |
          v
Dashboard appears
          |
          v
Opens User Management
          |
          v
Creates a user
          |
          v
Success message appears
```

---

## 8. React Testing Library

React Testing Library (RTL) is a testing library for React components.

It encourages testing components in a way that resembles how users interact with the application.

### 8.1 Core Principles

- Test observable behavior.
- Query elements using accessible roles and labels.
- Avoid testing internal implementation details.
- Simulate realistic user interactions.
- Verify visible output and user-facing behavior.

### 8.2 Installation

For a Vitest-based setup:

```bash
npm install -D \
  @testing-library/react \
  @testing-library/user-event \
  @testing-library/jest-dom \
  jsdom
```

### 8.3 Example React Component

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
}

function Button({
  label,
  onClick
}: ButtonProps) {
  return (
    <button onClick={onClick}>
      {label}
    </button>
  );
}
```

### 8.4 Component Test

```tsx
import {
  render,
  screen
} from "@testing-library/react";

import userEvent from "@testing-library/user-event";
import { vi, expect, it } from "vitest";

import Button from "./Button";

it("calls onClick when clicked", async () => {
  const user = userEvent.setup();

  const handleClick = vi.fn();

  render(
    <Button
      label="Save"
      onClick={handleClick}
    />
  );

  const button = screen.getByRole(
    "button",
    {
      name: "Save"
    }
  );

  await user.click(button);

  expect(handleClick).toHaveBeenCalledOnce();
});
```

### 8.5 Important RTL Queries

| Query | Purpose |
|---|---|
| `getByRole` | Finds elements by accessible role |
| `getByLabelText` | Finds form controls by label |
| `getByText` | Finds elements by visible text |
| `getByPlaceholderText` | Finds inputs by placeholder |
| `getByTestId` | Finds elements by test ID |
| `queryByText` | Returns null when no match exists |
| `findByText` | Waits for an element to appear |

Prefer queries in this general order:
1. Accessible role and name.
2. Label text.
3. Placeholder text.
4. Visible text.
5. Test ID when other queries are unsuitable.

### 8.6 Testing Form Validation

```tsx
function RegistrationForm() {
  const [email, setEmail] = React.useState("");
  const [error, setError] = React.useState("");

  function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    if (!email.includes("@")) {
      setError("Invalid email");
      return;
    }

    setError("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">
        Email
      </label>

      <input
        id="email"
        value={email}
        onChange={event =>
          setEmail(event.target.value)
        }
      />

      {error && <p role="alert">{error}</p>}

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

Test:

```tsx
import {
  render,
  screen
} from "@testing-library/react";

import userEvent from "@testing-library/user-event";
import { it, expect } from "vitest";

it("shows an error for invalid email", async () => {
  const user = userEvent.setup();

  render(<RegistrationForm />);

  await user.type(
    screen.getByLabelText("Email"),
    "invalid-email"
  );

  await user.click(
    screen.getByRole("button", {
      name: "Submit"
    })
  );

  expect(
    screen.getByRole("alert")
  ).toHaveTextContent("Invalid email");
});
```

### 8.7 Testing Asynchronous UI

Use `findBy...` or `waitFor` when UI changes asynchronously.

```tsx
expect(
  await screen.findByText("User loaded")
).toBeInTheDocument();
```

For conditions that need repeated checking:

```tsx
import { waitFor } from "@testing-library/react";

await waitFor(() => {
  expect(
    screen.getByText("Success")
  ).toBeInTheDocument();
});
```

### 8.8 Testing Best Practices

- Test user-visible behavior.
- Prefer `getByRole`.
- Use `userEvent` for realistic interactions.
- Avoid testing React internal state.
- Avoid unnecessary snapshots.
- Test success, failure, and loading states.
- Mock external dependencies carefully.
- Keep tests independent.

---

## 9. Jest and Vitest

Jest and Vitest are JavaScript testing frameworks used for unit, integration, and component testing.

### 9.1 Jest

Jest provides:
- Test execution.
- Assertions.
- Mock functions.
- Module mocking.
- Snapshot testing.
- Coverage reports.
- Setup and teardown hooks.

Installation:

```bash
npm install -D jest
```

For TypeScript and React, additional configuration and tooling may be needed, such as Babel, `ts-jest`, or a suitable transformer.

Example:

```tsx
function multiply(
  a: number,
  b: number
): number {
  return a * b;
}
```

Test:

```tsx
describe("multiply", () => {
  test("multiplies two values", () => {
    expect(multiply(3, 4)).toBe(12);
  });
});
```

### 9.2 Vitest

Vitest is a testing framework designed to integrate closely with Vite projects.

Features:
- Fast test execution.
- Native ESM support.
- TypeScript-friendly workflows.
- Jest-compatible APIs.
- Mocking.
- Coverage reporting.
- Watch mode.

Installation:

```bash
npm install -D vitest
```

Example:

```tsx
import {
  describe,
  it,
  expect
} from "vitest";

function multiply(
  a: number,
  b: number
): number {
  return a * b;
}

describe("multiply", () => {
  it("multiplies two numbers", () => {
    expect(multiply(3, 4)).toBe(12);
  });
});
```

### 9.3 Jest vs Vitest

| Feature | Jest | Vitest |
|---|---|---|
| Main ecosystem | General JavaScript testing | Vite-oriented testing |
| Vite integration | Requires integration/configuration | Native integration |
| API | Jest testing APIs | Jest-compatible APIs |
| TypeScript | Requires appropriate tooling/configuration | Integrates with Vite's transformation pipeline |
| Mocking | Supported | Supported |
| Coverage | Supported | Supported |
| Watch mode | Supported | Supported |

### 9.4 Mocking Functions

Vitest:

```tsx
import {
  vi,
  expect,
  it
} from "vitest";

it("tests a mock function", () => {
  const saveUser = vi.fn();

  saveUser("John");

  expect(saveUser).toHaveBeenCalledWith(
    "John"
  );
});
```

Jest:

```tsx
const saveUser = jest.fn();

saveUser("John");

expect(saveUser).toHaveBeenCalledWith(
  "John"
);
```

### 9.5 Mocking API Calls

Example using Vitest:

```tsx
import {
  vi,
  it,
  expect
} from "vitest";

import { getUsers } from "./userService";
import { apiClient } from "./apiClient";

vi.mock("./apiClient", () => ({
  apiClient: {
    get: vi.fn()
  }
}));

it("returns users from API", async () => {
  vi.mocked(apiClient.get).mockResolvedValue({
    data: [
      {
        id: 1,
        name: "John"
      }
    ]
  });

  const users = await getUsers();

  expect(users).toHaveLength(1);
  expect(users[0].name).toBe("John");
});
```

### 9.6 Code Coverage

Code coverage measures which parts of the code were executed during tests.

Common metrics:

| Metric | Meaning |
|---|---|
| Statement coverage | Percentage of executed statements |
| Branch coverage | Percentage of executed decision branches |
| Function coverage | Percentage of called functions |
| Line coverage | Percentage of executed lines |

Coverage command:

```bash
npx vitest run --coverage
```

Coverage is useful, but high coverage does not guarantee good tests. Test quality and meaningful assertions matter more than simply reaching a percentage.

---

## 10. Playwright

Playwright is an end-to-end testing framework that automates browsers to test complete application workflows.

It supports:
- Chromium.
- Firefox.
- WebKit.
- Desktop and mobile browser configurations.
- Parallel test execution.
- Screenshots and videos.
- Network interception.
- Browser contexts.
- Automatic waiting.

### 10.1 Installation

```bash
npm init playwright@latest
```

### 10.2 Basic E2E Test

```tsx
import {
  test,
  expect
} from "@playwright/test";

test("user can open dashboard", async ({ page }) => {
  await page.goto(
    "http://localhost:3000"
  );

  await page.getByLabel("Email").fill(
    "user@example.com"
  );

  await page.getByLabel("Password").fill(
    "password123"
  );

  await page.getByRole("button", {
    name: "Login"
  }).click();

  await expect(
    page.getByRole("heading", {
      name: "Dashboard"
    })
  ).toBeVisible();
});
```

### 10.3 Important Playwright APIs

| API | Purpose |
|---|---|
| `page.goto()` | Navigate to a URL |
| `getByRole()` | Locate elements by accessible role |
| `getByLabel()` | Locate form controls by label |
| `locator()` | Locate DOM elements |
| `fill()` | Fill input fields |
| `click()` | Click elements |
| `expect()` | Verify conditions |
| `waitForURL()` | Wait for navigation |
| `route()` | Intercept network requests |
| `screenshot()` | Capture screenshots |

### 10.4 API Mocking

Playwright can intercept and mock API requests.

```tsx
test("displays users from API", async ({ page }) => {
  await page.route(
    "**/api/users",
    async route => {
      await route.fulfill({
        status: 200,
        contentType: "application/json",
        body: JSON.stringify([
          {
            id: 1,
            name: "John"
          }
        ])
      });
    }
  );

  await page.goto(
    "http://localhost:3000/users"
  );

  await expect(
    page.getByText("John")
  ).toBeVisible();
});
```

### 10.5 Browser Testing

Playwright supports cross-browser testing through project configuration.

Example:

```tsx
import {
  defineConfig,
  devices
} from "@playwright/test";

export default defineConfig({
  projects: [
    {
      name: "chromium",
      use: {
        ...devices["Desktop Chrome"]
      }
    },
    {
      name: "firefox",
      use: {
        ...devices["Desktop Firefox"]
      }
    },
    {
      name: "webkit",
      use: {
        ...devices["Desktop Safari"]
      }
    }
  ]
});
```

### 10.6 Advantages

- Strong cross-browser support.
- Reliable auto-waiting.
- Powerful network interception.
- Parallel execution.
- Good debugging tools.
- Suitable for CI/CD pipelines.

---

## 11. Cypress

Cypress is a frontend testing framework commonly used for component testing and end-to-end testing.

It provides a browser-based test runner and tools for debugging application behavior.

### 11.1 Installation

```bash
npm install -D cypress
```

Open Cypress:

```bash
npx cypress open
```

Run tests in headless mode:

```bash
npx cypress run
```

### 11.2 Basic E2E Test

```javascript
describe("Login", () => {
  it("allows user to log in", () => {
    cy.visit("http://localhost:3000");

    cy.get('[name="email"]')
      .type("user@example.com");

    cy.get('[name="password"]')
      .type("password123");

    cy.contains("button", "Login")
      .click();

    cy.contains("Dashboard")
      .should("be.visible");
  });
});
```

### 11.3 API Mocking

Cypress provides `cy.intercept()` to intercept network requests.

```javascript
describe("Users page", () => {
  it("displays users from API", () => {
    cy.intercept(
      "GET",
      "/api/users",
      {
        statusCode: 200,
        body: [
          {
            id: 1,
            name: "John"
          }
        ]
      }
    ).as("getUsers");

    cy.visit("/users");

    cy.wait("@getUsers");

    cy.contains("John")
      .should("be.visible");
  });
});
```

### 11.4 Important Cypress Commands

| Command | Purpose |
|---|---|
| `cy.visit()` | Open a page |
| `cy.get()` | Find an element |
| `cy.contains()` | Find an element by text |
| `cy.click()` | Click an element |
| `cy.type()` | Enter text |
| `cy.intercept()` | Intercept network requests |
| `cy.wait()` | Wait for an aliased request or condition |
| `cy.should()` | Assert a condition |
| `cy.screenshot()` | Capture a screenshot |

### 11.5 Cypress Advantages

- Interactive test runner.
- Time-travel debugging.
- Network interception.
- Automatic waiting and retries for many commands and assertions.
- Component and E2E testing support.
- Good developer experience.

---

## 12. Playwright vs Cypress

| Feature | Playwright | Cypress |
|---|---|---|
| Primary use | E2E and browser automation | E2E and component testing |
| Browser support | Chromium, Firefox, WebKit | Electron, Chrome-family browsers, Firefox, and other supported configurations |
| Multiple browser tabs | Supported | More limited and different in architecture |
| Parallel execution | Supported | Supported with appropriate configuration and execution setup |
| Network mocking | `page.route()` | `cy.intercept()` |
| Debugging | Inspector, trace viewer, screenshots, videos | Interactive runner, command log, time-travel debugging |
| Language | JavaScript/TypeScript | JavaScript/TypeScript |
| Component testing | Supported | Supported |
| Cross-browser testing | Strong multi-engine support | Browser support depends on Cypress version and configuration |

### 12.1 When to Choose Playwright

Choose Playwright when:
- Cross-browser testing is important.
- You need Chromium, Firefox, and WebKit coverage.
- Multiple browser contexts are required.
- You need advanced network and browser automation.
- You want detailed trace-based debugging.

### 12.2 When to Choose Cypress

Choose Cypress when:
- The team prefers its interactive debugging experience.
- The application already uses Cypress.
- You need convenient component and E2E testing.
- The existing testing ecosystem is built around Cypress.

Both are capable testing tools. Selection should depend on project requirements, team experience, and browser coverage.

---

## 13. Component Testing

Component testing verifies a UI component independently or within a controlled environment.

It focuses on:
- Rendering.
- Props.
- State changes.
- User interactions.
- Accessibility.
- Validation.
- Error states.

### 13.1 Example Component

```tsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button
        onClick={() =>
          setCount(previous => previous + 1)
        }
      >
        Increment
      </button>
    </div>
  );
}
```

### 13.2 Component Test Using RTL

```tsx
import {
  render,
  screen
} from "@testing-library/react";

import userEvent from "@testing-library/user-event";
import { expect, it } from "vitest";

import Counter from "./Counter";

it("increments the counter", async () => {
  const user = userEvent.setup();

  render(<Counter />);

  await user.click(
    screen.getByRole("button", {
      name: "Increment"
    })
  );

  expect(
    screen.getByText("Count: 1")
  ).toBeInTheDocument();
});
```

### 13.3 What Should Be Tested?

For a login component:

- Email input is visible.
- Password input is visible.
- Required-field validation works.
- Invalid email displays an error.
- Login button triggers the expected action.
- Loading state is displayed.
- API failure is handled.
- Successful login updates the expected UI.
- Keyboard navigation works.

### 13.4 Component Testing vs Unit Testing

| Component testing | Unit testing |
|---|---|
| Tests UI components | Tests individual units of code |
| Includes rendering and interactions | Usually focuses on isolated logic |
| Uses React Testing Library or browser component runners | Uses Jest or Vitest |
| Tests observable UI behavior | Tests function outputs and behavior |

Component tests are a type of focused test, and they may also involve integration with hooks, providers, and mocked services.

---

## 14. End-to-End (E2E) Testing

E2E testing verifies the complete application flow from the user's perspective.

It tests interactions across frontend, backend, APIs, authentication, and sometimes databases or external services.

### 14.1 Example Enterprise Workflow

Consider a user-management module.

```text
Open Application
       |
       v
Login
       |
       v
Open Dashboard
       |
       v
Navigate to Users
       |
       v
Click Create User
       |
       v
Fill Registration Form
       |
       v
Submit Request
       |
       v
Spring Boot API
       |
       v
Database Persists User
       |
       v
Frontend Displays Success
```

### 14.2 Example Playwright E2E Test

```tsx
import {
  test,
  expect
} from "@playwright/test";

test("admin creates a user", async ({ page }) => {
  await page.goto(
    "http://localhost:3000/login"
  );

  await page.getByLabel("Email").fill(
    "admin@example.com"
  );

  await page.getByLabel("Password").fill(
    "adminPassword"
  );

  await page.getByRole("button", {
    name: "Login"
  }).click();

  await page.getByRole("link", {
    name: "Users"
  }).click();

  await page.getByRole("button", {
    name: "Create User"
  }).click();

  await page.getByLabel("Name").fill(
    "John"
  );

  await page.getByLabel("Email").fill(
    "john@example.com"
  );

  await page.getByRole("button", {
    name: "Save"
  }).click();

  await expect(
    page.getByText("User created successfully")
  ).toBeVisible();
});
```

This example assumes the application provides the corresponding labels, routes, and success message.

### 14.3 What Should Be Covered?

- Login and logout.
- Protected route behavior.
- Role-based access.
- User registration.
- Form validation.
- API failure handling.
- Search and filtering.
- Pagination.
- File uploads.
- Dashboard navigation.
- Critical business workflows.

### 14.4 E2E Testing Best Practices

- Focus on critical user journeys.
- Use stable selectors.
- Avoid arbitrary sleep statements.
- Use deterministic test data.
- Isolate test environments.
- Mock external dependencies when appropriate.
- Test against real backend services for selected integration scenarios.
- Avoid making every test depend on a shared mutable database.
- Capture screenshots, videos, and traces for failures.
- Run tests in CI/CD.

---

## 15. Frontend Testing Strategy for Enterprise Applications

A large React application should use multiple testing levels.

### 15.1 Suggested Testing Architecture

```text
                 Frontend Testing
                         |
          ┌──────────────┼──────────────┐
          |              |              |
       Unit Tests   Component Tests   E2E Tests
          |              |              |
        Vitest       React Testing    Playwright
        Jest         Library         Cypress
          |              |              |
          v              v              v
      Business       UI Behavior    User Workflows
       Logic          and State      and Integration
```

### 15.2 Example Test Distribution

An illustrative strategy might be:

| Test type | Relative quantity | Execution speed |
|---|---:|---|
| Unit | High | Very fast |
| Component | High | Fast |
| Integration | Medium | Moderate |
| E2E | Lower | Slower |

The correct distribution depends on application complexity, risk, and architecture. There is no universally correct test percentage.

### 15.3 Example Enterprise Folder Structure

```text
src/
 ├── features/
 │    ├── users/
 │    │    ├── components/
 │    │    │    ├── UserForm.tsx
 │    │    │    └── UserTable.tsx
 │    │    │
 │    │    ├── services/
 │    │    │    └── userService.ts
 │    │    │
 │    │    ├── hooks/
 │    │    └── __tests__/
 │    │         ├── UserForm.test.tsx
 │    │         └── UserTable.test.tsx
 │    │
 │    └── auth/
 │         ├── components/
 │         ├── services/
 │         └── __tests__/
 │
 └── shared/
      └── components/

tests/
 ├── e2e/
 │    ├── login.spec.ts
 │    ├── users.spec.ts
 │    └── dashboard.spec.ts
 │
 └── fixtures/
```

### 15.4 CI/CD Testing Flow

```text
Developer Pushes Code
          |
          v
       CI Pipeline
          |
          v
    Install Dependencies
          |
          v
       Lint Checks
          |
          v
      Type Checking
          |
          v
       Unit Tests
          |
          v
    Component Tests
          |
          v
    Build Application
          |
          v
      E2E Tests
          |
          v
    Quality Validation
          |
          v
        Deploy
```

In practice, pipelines may split tests into parallel jobs and run different test suites at different stages.

### 15.5 Recommended Commands

Example package scripts for a Vite, Vitest, and Playwright application:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui"
  }
}
```

---

## 16. Common Frontend Security Mistakes

| Mistake | Risk | Better approach |
|---|---|---|
| Rendering untrusted HTML | XSS | Escape text and sanitize required HTML |
| Storing sensitive tokens in localStorage | Token exposure through XSS | Consider BFF and secure HttpOnly cookies |
| Disabling CSRF without reviewing authentication design | Unauthorized state-changing requests | Apply appropriate CSRF protection |
| Allowing every origin in CORS | Unnecessary cross-origin access | Allow only trusted origins |
| Exposing secrets in frontend environment variables | Credential leakage | Keep secrets on the server |
| Trusting frontend role checks | Unauthorized API access | Enforce authorization in backend |
| Accepting arbitrary uploaded files | Malicious or unsafe uploads | Validate files on backend |
| Using weak CSP | Increased script-injection impact | Apply restrictive CSP |
| Relying only on input validation | Unsafe output handling | Validate, encode, and sanitize by context |
| Logging authentication tokens | Credential exposure | Redact sensitive data |

---

## 17. Interview Questions and Answers

### Q1. What is XSS?

XSS is a security vulnerability in which attackers inject malicious scripts into a web application, causing those scripts to execute in another user's browser.

### Q2. What are the three types of XSS?

- Stored XSS: Malicious content is stored and later rendered.
- Reflected XSS: Malicious input is reflected in a server response.
- DOM-based XSS: Client-side JavaScript processes untrusted data unsafely.

### Q3. Does React prevent XSS?

React escapes values rendered through normal JSX text interpolation by default. However, unsafe APIs such as `dangerouslySetInnerHTML` can introduce XSS vulnerabilities.

### Q4. What is the difference between XSS and CSRF?

XSS involves executing malicious scripts in an application context. CSRF tricks a user's browser into making unintended authenticated requests.

### Q5. How do you prevent XSS?

- Use React's normal JSX escaping.
- Avoid unsafe DOM APIs.
- Sanitize HTML when rich HTML is required.
- Validate URLs.
- Apply CSP.
- Keep dependencies updated.

### Q6. What is CSRF?

CSRF is an attack in which an attacker tricks an authenticated user's browser into submitting an unintended request to a trusted application.

### Q7. How do you prevent CSRF?

Use CSRF tokens, appropriate SameSite cookie settings, origin validation, and safe HTTP method design. The exact controls depend on the authentication architecture.

### Q8. Why are HttpOnly cookies useful?

HttpOnly cookies cannot be read directly by JavaScript. This reduces the risk of authentication credentials being stolen through JavaScript-based token extraction.

### Q9. Does HttpOnly prevent XSS?

No. It prevents JavaScript from reading the cookie, but malicious scripts may still perform actions through the user's authenticated browser session.

### Q10. Where should access and refresh tokens be stored?

There is no single solution for every application. A BFF with secure HttpOnly cookies is often a strong browser architecture. In other designs, short-lived access tokens may be kept in memory while refresh credentials are protected separately.

### Q11. What is CSP?

Content Security Policy is a browser security mechanism that restricts the sources from which a page can load scripts, styles, images, and other resources.

### Q12. What is CORS?

CORS is a browser-enforced mechanism that allows a server to specify which origins can access its cross-origin responses.

### Q13. Is CORS a security replacement for authentication?

No. CORS does not authenticate users or authorize API operations. Backend authentication and authorization remain necessary.

### Q14. What is a preflight request?

A preflight request is an OPTIONS request sent by the browser before certain cross-origin requests to verify whether the server permits the requested method and headers.

### Q15. What is the difference between validation and sanitization?

Validation checks whether input meets expected rules. Sanitization removes or transforms unwanted content. Output encoding ensures data is safely represented in a particular output context.

### Q16. What is React Testing Library?

React Testing Library is a library for testing React components from the user's perspective. It encourages testing accessible UI behavior instead of internal implementation details.

### Q17. What is the difference between Jest and Vitest?

Jest is a general-purpose JavaScript testing framework. Vitest is designed to integrate closely with Vite and provides a Jest-compatible testing API.

### Q18. What is the difference between Playwright and Cypress?

Both support browser-based E2E testing. Playwright provides strong multi-browser-engine automation, while Cypress is known for its interactive debugging and browser-based test runner.

### Q19. What is component testing?

Component testing verifies a UI component's rendering, props, interactions, validation, and visible behavior in isolation or a controlled environment.

### Q20. What is E2E testing?

E2E testing validates complete user workflows across the application, including navigation, authentication, API communication, and business operations.

### Q21. What is the difference between unit, component, and E2E testing?

- Unit testing verifies isolated functions or logic.
- Component testing verifies UI behavior.
- E2E testing verifies complete user workflows.

### Q22. How do you test API failure scenarios in React?

Mock the API response using tools such as Vitest, Jest, Playwright, or Cypress. Verify that the UI displays the expected error message and handles loading and retry behavior correctly.

### Q23. How do you test a protected route?

Test both authenticated and unauthenticated scenarios. Verify that unauthenticated users are redirected and authorized users can access the page. Also verify that backend APIs independently enforce access control.

### Q24. How would you implement frontend security in an enterprise application?

I would use secure authentication, appropriate token storage, CSRF protection for cookie-based authentication, XSS prevention, restrictive CSP, controlled CORS configuration, input validation, secure file handling, and backend authorization.

### Q25. How would you design a frontend testing strategy for a large enterprise application?

I would use Vitest or Jest for unit tests, React Testing Library for component and integration tests, and Playwright or Cypress for critical E2E workflows. I would run automated checks through CI/CD and prioritize security-sensitive and business-critical functionality.

---

## 18. Quick Revision Cheat Sheet

| Topic | Key Point |
|---|---|
| XSS | Attacker injects executable content into a webpage |
| Stored XSS | Malicious content is stored and later rendered |
| Reflected XSS | Malicious input is reflected in a response |
| DOM-based XSS | Unsafe client-side DOM manipulation |
| CSRF | Tricks an authenticated browser into sending unintended requests |
| CSRF token | Unpredictable token validated by the server |
| HttpOnly cookie | Prevents JavaScript from directly reading the cookie |
| Secure cookie | Cookie is transmitted only over secure connections |
| SameSite | Controls cross-site cookie behavior |
| CSP | Restricts permitted resource sources and script execution |
| CORS | Controls browser access to cross-origin responses |
| Preflight | Browser OPTIONS request before certain cross-origin requests |
| Input validation | Checks whether input meets expected rules |
| Sanitization | Removes or transforms unsafe content |
| Jest | JavaScript testing framework |
| Vitest | Vite-oriented testing framework |
| React Testing Library | Tests React UI from the user's perspective |
| Playwright | Cross-browser automation and E2E testing |
| Cypress | Browser-based component and E2E testing |
| Component testing | Verifies individual UI component behavior |
| E2E testing | Verifies complete user workflows |
| Code coverage | Measures which code paths tests execute |

## 19. SDE-2 Frontend Security and Testing Checklist

- [ ] Explain stored, reflected, and DOM-based XSS.
- [ ] Explain how React handles JSX escaping.
- [ ] Understand the risks of `dangerouslySetInnerHTML`.
- [ ] Implement HTML sanitization with DOMPurify.
- [ ] Explain CSRF and CSRF token validation.
- [ ] Understand SameSite, Secure, and HttpOnly cookie attributes.
- [ ] Compare localStorage, sessionStorage, in-memory storage, and cookies.
- [ ] Explain access token and refresh token handling.
- [ ] Understand BFF authentication architecture.
- [ ] Configure Content Security Policy.
- [ ] Explain CORS and the Same-Origin Policy.
- [ ] Explain browser preflight requests.
- [ ] Configure CORS in Spring Security.
- [ ] Differentiate validation, sanitization, and output encoding.
- [ ] Write React Testing Library component tests.
- [ ] Understand Jest and Vitest.
- [ ] Mock functions and API responses.
- [ ] Understand test coverage.
- [ ] Write Playwright E2E tests.
- [ ] Write Cypress E2E tests.
- [ ] Compare Playwright and Cypress.
- [ ] Design component, integration, and E2E test strategies.
- [ ] Integrate frontend tests into CI/CD.

**Most important SDE-2 discussion areas:** XSS vs CSRF, secure token storage, HttpOnly cookies, CSP, CORS vs CSRF, React Testing Library, Jest vs Vitest, Playwright vs Cypress, and designing a reliable enterprise frontend testing strategy.