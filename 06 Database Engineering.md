# 6.1 Relational Database Fundamentals

## 1. Introduction to Relational Database Management Systems (RDBMS)

A **Relational Database Management System (RDBMS)** is software used to store, organize, manage, retrieve, and manipulate structured data using tables and relationships.

An RDBMS organizes data into tables containing rows and columns. Relationships between tables are established using keys such as primary keys and foreign keys.

### 1.1 Popular RDBMS Platforms

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- MariaDB
- IBM Db2

### 1.2 Characteristics of RDBMS

1. **Structured data:** Data is organized into tables with predefined schemas.
2. **Relationships:** Tables are connected through primary keys and foreign keys.
3. **SQL support:** SQL is used to retrieve and manipulate data.
4. **Data integrity:** Constraints maintain data accuracy and consistency.
5. **Transaction management:** Supports ACID properties.
6. **Concurrency control:** Multiple users can access data safely.
7. **Security:** Supports authentication, authorization, roles, and permissions.
8. **Backup and recovery:** Provides mechanisms to recover data after failures.
9. **Indexing:** Improves data retrieval performance.
10. **Scalability:** Supports growing data volumes and concurrent workloads.

### 1.3 RDBMS Architecture

A typical RDBMS processes SQL queries through multiple internal components.

```text
              Application Layer
          (Java / Spring Boot / React)
                      |
                      v
                 JDBC Driver
                      |
                      v
                SQL Interface
                      |
                      v
             +-------------------+
             |   Query Processor |
             +-------------------+
                      |
          +-----------+-----------+
          |                       |
          v                       v
      SQL Parser             Query Optimizer
          |                       |
          +-----------+-----------+
                      |
                      v
                Execution Engine
                      |
                      v
             +-------------------+
             |   Storage Engine  |
             +-------------------+
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Data Files  Index Files  Transaction Logs
                      |
                      v
                  Disk / SSD
```

**Major components:**

| Component | Responsibility |
|---|---|
| SQL Parser | Validates SQL syntax and creates an internal representation of the query. |
| Query Optimizer | Selects an efficient execution plan. |
| Execution Engine | Executes the selected query plan. |
| Storage Engine | Manages physical data storage and retrieval. |
| Buffer Pool | Caches database pages in memory. |
| Transaction Manager | Coordinates transaction execution and consistency. |
| Lock Manager | Coordinates concurrent access to data. |
| Log Manager | Maintains transaction logs for recovery and durability. |
| Data Dictionary | Stores metadata about tables, columns, indexes, and constraints. |

**Note:** Architecture differs across database products. MySQL supports multiple storage engines, whereas PostgreSQL uses its own integrated storage architecture.

### 1.4 SQL Query Execution Lifecycle

Consider:

```sql
SELECT name
FROM employees
WHERE department_id = 10;
```

The database generally performs these steps:

1. Receives the SQL statement.
2. Parses and validates SQL syntax.
3. Checks table and column references.
4. Checks user permissions.
5. Generates possible execution plans.
6. Selects an efficient execution plan.
7. Retrieves data using indexes or table scans.
8. Applies filtering and other operations.
9. Returns the result set to the application.

**Important:** SQL clauses are not necessarily executed in the order in which they are written. The optimizer selects an execution strategy based on statistics, indexes, estimated costs, and database-specific rules.

---

## 2. Tables, Rows and Columns

A relational database stores structured data in tables.

Consider an `employees` table:

| employee_id | name | email | department_id | salary |
|---|---|---|---|---:|
| 101 | Amit | amit@example.com | 10 | 70000 |
| 102 | Rahul | rahul@example.com | 20 | 80000 |
| 103 | Priya | priya@example.com | 10 | 90000 |

### 2.1 Table

A table represents an entity or collection of related records.

Examples:

- employees
- departments
- customers
- orders
- products
- transactions

### 2.2 Row

A row represents one record in a table.

Example:

```text
101, Amit, amit@example.com, 10, 70000
```

A row is also called a tuple or record.

### 2.3 Column

A column represents an attribute of an entity.

Examples:

- employee_id
- name
- email
- salary

Each column has a defined data type.

```sql
CREATE TABLE employees (
    employee_id BIGINT,
    name VARCHAR(100),
    email VARCHAR(150),
    salary DECIMAL(12, 2),
    joining_date DATE
);
```

### 2.4 Common SQL Data Types

| Category | Data Types | Purpose |
|---|---|---|
| Integer | INT, BIGINT, SMALLINT | Whole numbers |
| Decimal | DECIMAL, NUMERIC | Exact numeric values |
| Floating point | FLOAT, DOUBLE | Approximate numeric values |
| Character | CHAR, VARCHAR, TEXT | Text |
| Date and time | DATE, TIME, TIMESTAMP | Date and time values |
| Boolean | BOOLEAN | True/false values |
| Binary | BLOB, BYTEA | Binary data |

**Important:** Prefer `DECIMAL` or `NUMERIC` for financial values because floating-point types can introduce precision errors.

### 2.5 Schema

A database schema defines the structure and organization of database objects.

It can contain:

- Tables
- Columns
- Data types
- Constraints
- Indexes
- Views
- Stored procedures
- Functions

Example:

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);
```

---

## 3. Primary Keys and Foreign Keys

Keys identify records and establish relationships between tables.

### 3.1 Primary Key

A **primary key** uniquely identifies every row in a table.

Characteristics:

- Must contain unique values.
- Cannot contain NULL values.
- A table has one primary key constraint.
- A primary key can consist of one or multiple columns.
- A primary key is typically backed by a unique index.

Example:

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(12, 2)
);
```

Here, `employee_id` uniquely identifies each employee.

### 3.2 Composite Primary Key

A composite primary key consists of multiple columns.

Example:

```sql
CREATE TABLE student_courses (
    student_id BIGINT,
    course_id BIGINT,
    enrollment_date DATE,

    PRIMARY KEY (student_id, course_id)
);
```

The combination of `student_id` and `course_id` uniquely identifies an enrollment.

### 3.3 Natural Key vs Surrogate Key

| Natural Key | Surrogate Key |
|---|---|
| Derived from real-world business data. | Artificially generated identifier. |
| Has business meaning. | Usually has no business meaning. |
| May change over time. | Generally remains stable. |
| Example: email or passport number. | Example: employee_id or UUID. |

Example:

```sql
CREATE TABLE customers (
    customer_id BIGINT PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    name VARCHAR(100)
);
```

Here:

- `customer_id` is a surrogate key.
- `email` is a candidate natural key.

### 3.4 Foreign Key

A **foreign key** establishes a relationship between two tables by referencing a candidate key, typically the primary key, in another table.

Example:

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    department_id BIGINT,

    CONSTRAINT fk_employee_department
        FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

The `department_id` column in `employees` references the `departments` table.

This prevents an employee from referencing a nonexistent department.

### 3.5 Referential Integrity

Referential integrity ensures that relationships between tables remain valid.

Example:

```text
departments
+---------------+------------------+
| department_id | department_name  |
+---------------+------------------+
| 10            | Engineering      |
| 20            | Finance          |
+---------------+------------------+

employees
+-------------+-------+---------------+
| employee_id | name  | department_id |
+-------------+-------+---------------+
| 101         | Amit  | 10            |
| 102         | Rahul | 20            |
+-------------+-------+---------------+
```

An employee cannot reference department `99` unless that department exists.

### 3.6 Foreign Key Actions

Databases support different actions when a referenced parent record is updated or deleted.

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    department_id BIGINT,

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

Common actions:

| Action | Behavior |
|---|---|
| RESTRICT | Prevents deletion or update when dependent records exist. |
| NO ACTION | Enforces referential integrity; checking timing depends on database support. |
| CASCADE | Automatically propagates the operation to referencing rows. |
| SET NULL | Sets the foreign key column to NULL. |
| SET DEFAULT | Sets the foreign key column to its default value, where supported. |

### 3.7 Primary Key vs Foreign Key

| Primary Key | Foreign Key |
|---|---|
| Uniquely identifies a row. | References a key in another or the same table. |
| Cannot be NULL. | Can be NULL if the column permits it. |
| Must be unique. | Does not have to be unique. |
| One primary key constraint per table. | Multiple foreign key constraints are possible. |
| Enforces entity integrity. | Enforces referential integrity. |

---

## 4. Database Constraints

Constraints enforce rules on table data and help maintain data integrity.

### 4.1 PRIMARY KEY

Ensures unique, non-NULL row identification.

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(100)
);
```

### 4.2 FOREIGN KEY

Ensures valid references between tables.

```sql
FOREIGN KEY (department_id)
REFERENCES departments(department_id)
```

### 4.3 UNIQUE

Ensures that values in a column or column combination are unique.

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    email VARCHAR(150) UNIQUE
);
```

NULL handling for UNIQUE constraints varies by database.

### 4.4 NOT NULL

Prevents a column from storing NULL.

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

### 4.5 CHECK

Ensures that inserted or updated values satisfy a condition.

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    salary DECIMAL(12, 2),

    CHECK (salary >= 0)
);
```

### 4.6 DEFAULT

Provides a default value when an insert statement omits a column.

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    status VARCHAR(20) DEFAULT 'ACTIVE'
);
```

### 4.7 Adding Constraints to Existing Tables

```sql
ALTER TABLE employees
ADD CONSTRAINT chk_salary
CHECK (salary >= 0);
```

```sql
ALTER TABLE employees
ADD CONSTRAINT uq_employee_email
UNIQUE (email);
```

**Interview point:** Constraints protect data integrity at the database level. Application-level validation is still necessary to provide meaningful errors and enforce complex business rules.

---

## 5. Database Normalization

Normalization is the process of organizing relational data to reduce unnecessary duplication and prevent data anomalies.

Its primary goals are:

1. Reduce data redundancy.
2. Prevent insertion anomalies.
3. Prevent update anomalies.
4. Prevent deletion anomalies.
5. Improve data consistency.
6. Make relationships between entities clearer.

### 5.1 Why Normalization Is Required

Consider this unnormalized table:

| student_id | student_name | course_id | course_name | instructor |
|---|---|---|---|---|
| 1 | Amit | C101 | Java | Raj |
| 1 | Amit | C102 | SQL | Priya |
| 2 | Rahul | C101 | Java | Raj |

Problems:

- Student names are repeated.
- Course names are repeated.
- Changing an instructor may require updating multiple rows.
- Deleting the last enrollment for a course may remove course information.
- Adding a course without a student may be difficult.

These problems are called data anomalies.

### 5.2 Types of Data Anomalies

**Insertion anomaly**

A course cannot be stored unless a student enrolls in it.

**Update anomaly**

If the instructor for Java changes, multiple rows must be updated.

**Deletion anomaly**

Deleting the last student enrolled in a course may unintentionally remove course information.

Normalization addresses these problems by separating independent entities.

---

## 6. First Normal Form (1NF)

A table is in **First Normal Form (1NF)** when:

1. Each column contains atomic values.
2. Each cell contains a single value.
3. There are no repeating groups or multi-valued columns.
4. Rows can be uniquely identified.

### 6.1 Example: Violating 1NF

| student_id | student_name | courses |
|---|---|---|
| 1 | Amit | Java, SQL |
| 2 | Rahul | Python, Java |

The `courses` column contains multiple values.

### 6.2 Convert to 1NF

| student_id | student_name | course |
|---|---|---|
| 1 | Amit | Java |
| 1 | Amit | SQL |
| 2 | Rahul | Python |
| 2 | Rahul | Java |

Each cell now contains a single value.

**Important:** Atomicity depends on the data model. A value should be treated as atomic when it is not intended to be independently decomposed and queried as separate attributes.

---

## 7. Second Normal Form (2NF)

A table is in **Second Normal Form (2NF)** when:

1. It is already in 1NF.
2. Every non-prime attribute is fully functionally dependent on every candidate key.
3. There are no partial dependencies on a proper subset of a candidate key.

A partial dependency typically occurs when a table has a composite candidate key.

### 7.1 Example: Violating 2NF

Consider:

| student_id | course_id | student_name | course_name | marks |
|---|---|---|---|---|
| 1 | C101 | Amit | Java | 85 |
| 1 | C102 | Amit | SQL | 90 |
| 2 | C101 | Rahul | Java | 80 |

Assume the composite primary key is:

```text
(student_id, course_id)
```

Functional dependencies:

```text
student_id -> student_name

course_id -> course_name

(student_id, course_id) -> marks
```

Problems:

- `student_name` depends only on `student_id`.
- `course_name` depends only on `course_id`.
- These attributes depend on only part of the composite key.

Therefore, the table violates 2NF.

### 7.2 Convert to 2NF

**Students**

| student_id | student_name |
|---|---|
| 1 | Amit |
| 2 | Rahul |

**Courses**

| course_id | course_name |
|---|---|
| C101 | Java |
| C102 | SQL |

**Enrollments**

| student_id | course_id | marks |
|---|---|---|
| 1 | C101 | 85 |
| 1 | C102 | 90 |
| 2 | C101 | 80 |

Now:

- Student details depend on `student_id`.
- Course details depend on `course_id`.
- Marks depend on the complete enrollment key.

The tables satisfy 2NF, assuming the stated functional dependencies.

---

## 8. Third Normal Form (3NF)

A table is in **Third Normal Form (3NF)** when:

1. It is already in 2NF.
2. It has no transitive dependency of non-prime attributes on candidate keys.

More formally, for every non-trivial functional dependency `X -> A`, at least one condition must hold:

- X is a superkey, or
- A is a prime attribute (part of at least one candidate key).

### 8.1 Example: Violating 3NF

Consider:

| employee_id | employee_name | department_id | department_name |
|---|---|---|---|
| 101 | Amit | 10 | Engineering |
| 102 | Rahul | 20 | Finance |
| 103 | Priya | 10 | Engineering |

Functional dependencies:

```text
employee_id -> employee_name, department_id

department_id -> department_name
```

Therefore:

```text
employee_id -> department_id -> department_name
```

`department_name` depends on `employee_id` indirectly through `department_id`.

This is a transitive dependency.

### 8.2 Convert to 3NF

**Employees**

| employee_id | employee_name | department_id |
|---|---|---|
| 101 | Amit | 10 |
| 102 | Rahul | 20 |
| 103 | Priya | 10 |

**Departments**

| department_id | department_name |
|---|---|
| 10 | Engineering |
| 20 | Finance |

Now department details are stored independently.

### 8.3 3NF SQL Implementation

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    department_id BIGINT,

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

---

## 9. Boyce-Codd Normal Form (BCNF)

**BCNF** is a stronger version of 3NF.

A table is in BCNF when, for every non-trivial functional dependency:

```text
X -> Y
```

X must be a superkey.

### 9.1 Difference Between 3NF and BCNF

- 3NF permits a dependency where the determinant is not a superkey if the dependent attribute is prime.
- BCNF requires every determinant to be a superkey.

Therefore:

```text
BCNF is stricter than 3NF.
```

### 9.2 Example of 3NF but Not BCNF

Consider a relation:

```text
StudentInstructorCourse(student, instructor, course)
```

Assume these business rules:

1. A student can enroll with multiple instructors.
2. Each instructor teaches exactly one course.
3. A course can be taught by multiple instructors.

Functional dependencies:

```text
(student, instructor) -> course

instructor -> course
```

Candidate keys:

```text
(student, instructor)
(student, course)
```

The dependency:

```text
instructor -> course
```

violates BCNF because `instructor` is not a superkey.

However, `course` is a prime attribute because it belongs to the candidate key `(student, course)`. Therefore, the relation satisfies 3NF but violates BCNF.

Decompose into:

**Instructor_Course**

| instructor | course |
|---|---|
| Raj | Java |
| Priya | SQL |

**Student_Instructor**

| student | instructor |
|---|---|
| Amit | Raj |
| Rahul | Raj |
| Amit | Priya |

The decomposition removes the BCNF violation.

### 9.3 Normal Forms Comparison

| Normal Form | Main Requirement |
|---|---|
| 1NF | Atomic values; no repeating groups. |
| 2NF | 1NF + no partial dependency of non-prime attributes on candidate keys. |
| 3NF | 2NF + no transitive dependency of non-prime attributes on candidate keys. |
| BCNF | Every determinant in a non-trivial functional dependency must be a superkey. |

**Interview point:** 3NF decomposition can generally preserve dependencies, whereas BCNF decomposition may not preserve every functional dependency.

---

## 10. Denormalization

Denormalization is the process of intentionally introducing controlled redundancy into a database to improve read performance or simplify query execution.

It is often used in reporting systems, analytics platforms, and read-heavy applications.

### 10.1 Normalization vs Denormalization

| Normalization | Denormalization |
|---|---|
| Reduces data duplication. | Introduces controlled duplication. |
| Improves data consistency. | Can improve read performance. |
| Often requires more joins. | May reduce joins. |
| Common in transactional systems. | Common in reporting and analytical systems. |
| Simplifies updates to shared information. | Requires synchronization of duplicated data. |

### 10.2 Example

Normalized design:

**Orders**

| order_id | customer_id | total |
|---|---|---:|
| 1001 | 10 | 500 |

**Customers**

| customer_id | customer_name |
|---|---|
| 10 | Amit |

To retrieve an order with the customer name, a JOIN is required.

Denormalized design:

**Orders**

| order_id | customer_id | customer_name | total |
|---|---|---|---:|
| 1001 | 10 | Amit | 500 |

Now the customer name can be retrieved directly from the orders table.

### 10.3 When to Use Denormalization

- Frequently executed reporting queries.
- Read-heavy applications.
- Analytical dashboards.
- Data warehouses.
- Precomputed aggregates.
- Performance optimization after query analysis.

### 10.4 Risks

- Duplicate data can become inconsistent.
- Updates become more complex.
- Additional storage is required.
- Write operations may become slower.
- Synchronization logic becomes necessary.

**Enterprise example:** A compliance dashboard may display aggregated control status across thousands of records. Instead of calculating every aggregate through complex joins on every request, the system may maintain summary tables updated periodically or through events.

**Important:** Denormalization should be driven by measured performance requirements, not applied automatically.

---

## 11. Relationships in Relational Databases

Relationships define how records in different tables are associated.

### 11.1 One-to-One Relationship (1:1)

One record in table A is associated with at most one record in table B, and vice versa.

Example:

```text
users
-----
user_id (PK)
name

user_profiles
-------------
profile_id (PK)
user_id (FK, UNIQUE)
address
date_of_birth
```

SQL:

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE user_profiles (
    profile_id BIGINT PRIMARY KEY,
    user_id BIGINT UNIQUE NOT NULL,
    address VARCHAR(255),

    FOREIGN KEY (user_id)
        REFERENCES users(user_id)
);
```

### 11.2 One-to-Many Relationship (1:N)

One record in table A can be associated with multiple records in table B.

Example:

```text
departments (1) -------- (N) employees
```

One department can have multiple employees.

The foreign key is placed in the many-side table.

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    department_id BIGINT,

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

### 11.3 Many-to-Many Relationship (M:N)

Multiple records in table A can be associated with multiple records in table B.

Example:

```text
students (M) -------- (N) courses
```

A student can enroll in multiple courses, and a course can contain multiple students.

A junction table resolves the many-to-many relationship.

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE courses (
    course_id BIGINT PRIMARY KEY,
    course_name VARCHAR(100)
);

CREATE TABLE student_courses (
    student_id BIGINT,
    course_id BIGINT,
    enrollment_date DATE,

    PRIMARY KEY (student_id, course_id),

    FOREIGN KEY (student_id)
        REFERENCES students(student_id),

    FOREIGN KEY (course_id)
        REFERENCES courses(course_id)
);
```

### 11.4 Self-Referencing Relationship

A table can reference itself.

Example: Employees reporting to managers.

```sql
CREATE TABLE employees (
    employee_id BIGINT PRIMARY KEY,
    employee_name VARCHAR(100),
    manager_id BIGINT,

    FOREIGN KEY (manager_id)
        REFERENCES employees(employee_id)
);
```

Here, `manager_id` references another employee record in the same table.

### 11.5 Relationship Comparison

| Relationship | Meaning | Implementation |
|---|---|---|
| One-to-One | One record maps to at most one record. | Foreign key with UNIQUE constraint. |
| One-to-Many | One parent has multiple children. | Foreign key on child table. |
| Many-to-Many | Multiple records relate to multiple records. | Junction table. |
| Self-Referencing | A table references itself. | Foreign key referencing the same table. |

---

## 12. SQL Joins

A JOIN combines rows from two or more tables based on a related column or join condition.

Assume these tables:

**employees**

| employee_id | name | department_id |
|---|---|---|
| 101 | Amit | 10 |
| 102 | Rahul | 20 |
| 103 | Priya | 10 |
| 104 | Neha | NULL |

**departments**

| department_id | department_name |
|---|---|
| 10 | Engineering |
| 20 | Finance |
| 30 | HR |

### 12.1 INNER JOIN

Returns only rows that have matching records in both tables.

```sql
SELECT
    e.employee_id,
    e.name,
    d.department_name
FROM employees e
INNER JOIN departments d
    ON e.department_id = d.department_id;
```

Result:

| employee_id | name | department_name |
|---|---|---|
| 101 | Amit | Engineering |
| 102 | Rahul | Finance |
| 103 | Priya | Engineering |

Neha is excluded because she has no matching department.

### 12.2 LEFT JOIN (LEFT OUTER JOIN)

Returns all rows from the left table and matching rows from the right table.

If no match exists, right-side columns contain NULL.

```sql
SELECT
    e.name,
    d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id;
```

Result:

| name | department_name |
|---|---|
| Amit | Engineering |
| Rahul | Finance |
| Priya | Engineering |
| Neha | NULL |

### 12.3 RIGHT JOIN (RIGHT OUTER JOIN)

Returns all rows from the right table and matching rows from the left table.

```sql
SELECT
    e.name,
    d.department_name
FROM employees e
RIGHT JOIN departments d
    ON e.department_id = d.department_id;
```

Result includes all departments, including HR, even when no employee belongs to it.

### 12.4 FULL OUTER JOIN

Returns all matching and non-matching rows from both tables.

```sql
SELECT
    e.name,
    d.department_name
FROM employees e
FULL OUTER JOIN departments d
    ON e.department_id = d.department_id;
```

Some databases, including MySQL, do not directly support `FULL OUTER JOIN`. It can be emulated using a `LEFT JOIN`, a `RIGHT JOIN`, and `UNION`.

### 12.5 CROSS JOIN

Returns the Cartesian product of both tables.

```sql
SELECT
    e.name,
    d.department_name
FROM employees e
CROSS JOIN departments d;
```

If the first table has 4 rows and the second has 3 rows:

```text
Result rows = 4 * 3 = 12
```

### 12.6 SELF JOIN

A table is joined with itself.

Example:

```sql
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employees e
LEFT JOIN employees m
    ON e.manager_id = m.employee_id;
```

This retrieves employee-manager relationships.

### 12.7 JOIN Comparison

| JOIN | Result |
|---|---|
| INNER JOIN | Only matching rows. |
| LEFT JOIN | All left rows and matching right rows. |
| RIGHT JOIN | All right rows and matching left rows. |
| FULL OUTER JOIN | All rows from both sides, matched where possible. |
| CROSS JOIN | Cartesian product. |
| SELF JOIN | Joins a table with itself. |

### 12.8 Important JOIN Pitfall: WHERE vs ON

Consider:

```sql
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_name = 'Engineering';
```

The WHERE condition removes rows where the department is NULL. This effectively eliminates unmatched employees from the result.

If the intention is to preserve every employee while matching only Engineering departments, use:

```sql
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
   AND d.department_name = 'Engineering';
```

**Interview point:** A condition in `ON` controls matching. A condition in `WHERE` filters the resulting rows.

---

## 13. Subqueries

A subquery is a SQL query nested inside another SQL statement.

Subqueries can be used in:

- SELECT
- FROM
- WHERE
- HAVING
- INSERT
- UPDATE
- DELETE

### 13.1 Single-Row Subquery

Returns a single value.

Example: Find employees earning more than the average salary.

```sql
SELECT employee_id, name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

The inner query calculates the average salary. The outer query retrieves employees earning above that value.

### 13.2 Multi-Row Subquery

Returns multiple values.

Use operators such as `IN`, `ANY`, or `ALL`.

```sql
SELECT name
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_name IN ('Engineering', 'Finance')
);
```

### 13.3 Correlated Subquery

A correlated subquery references columns from the outer query.

Example: Find employees earning more than the average salary of their own department.

```sql
SELECT
    e.employee_id,
    e.name,
    e.salary,
    e.department_id
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

The inner query depends on the current outer employee's department.

### 13.4 EXISTS

Checks whether a subquery returns at least one row.

```sql
SELECT d.department_id, d.department_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.department_id
);
```

This retrieves departments that have at least one employee.

### 13.5 NOT EXISTS

Finds records without matching records.

```sql
SELECT d.department_id, d.department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.department_id
);
```

This retrieves departments without employees.

### 13.6 ANY and ALL

**ANY:** The condition is true if it matches at least one value returned by the subquery.

```sql
SELECT *
FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE department_id = 20
);
```

**ALL:** The condition must be true for every value returned by the subquery.

```sql
SELECT *
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department_id = 20
);
```

### 13.7 Subquery vs JOIN

| Subquery | JOIN |
|---|---|
| Nested query inside another query. | Combines rows from multiple tables. |
| Useful for existence checks and scalar calculations. | Useful for retrieving related columns. |
| Can express correlated conditions clearly. | Often convenient for multi-table retrieval. |
| Performance depends on optimizer and query structure. | Performance depends on join strategy and indexes. |

**Important:** A JOIN is not automatically faster than a subquery. Modern database optimizers can transform many subqueries into equivalent join or semi-join execution plans. Always inspect execution plans for performance-sensitive queries.

### 13.8 Important NULL Pitfall: NOT IN vs NOT EXISTS

`NOT IN` can produce unexpected results if the subquery returns NULL.

Example:

```sql
SELECT *
FROM employees
WHERE department_id NOT IN (
    SELECT department_id
    FROM departments
);
```

If the subquery contains NULL, comparisons can evaluate to UNKNOWN.

A safer alternative in many cases is:

```sql
SELECT e.*
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM departments d
    WHERE d.department_id = e.department_id
);
```

---

## 14. Common Table Expressions (CTEs)

A **Common Table Expression (CTE)** is a named temporary result set defined using the `WITH` clause.

It improves query readability and helps organize complex SQL.

A CTE exists only for the duration of the SQL statement in which it is defined.

### 14.1 Basic CTE

```sql
WITH high_salary_employees AS (
    SELECT employee_id, name, salary
    FROM employees
    WHERE salary > 80000
)
SELECT *
FROM high_salary_employees;
```

The CTE is defined first and referenced by the main query.

### 14.2 Multiple CTEs

```sql
WITH department_counts AS (
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
),
high_count_departments AS (
    SELECT *
    FROM department_counts
    WHERE employee_count > 5
)
SELECT *
FROM high_count_departments;
```

### 14.3 Recursive CTE

A recursive CTE references itself and is useful for hierarchical data.

Examples:

- Employee-manager hierarchies.
- Organization structures.
- Category trees.
- Parent-child relationships.

Example:

```sql
WITH RECURSIVE employee_hierarchy AS (
    -- Anchor query
    SELECT
        employee_id,
        employee_name,
        manager_id,
        1 AS hierarchy_level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive query
    SELECT
        e.employee_id,
        e.employee_name,
        e.manager_id,
        eh.hierarchy_level + 1
    FROM employees e
    INNER JOIN employee_hierarchy eh
        ON e.manager_id = eh.employee_id
)
SELECT *
FROM employee_hierarchy;
```

The anchor query identifies top-level employees. The recursive query finds employees reporting to previously identified employees.

**Note:** Recursive CTE syntax and limits vary by database. A recursion-depth limit or cycle-prevention strategy may be needed for hierarchical data containing cycles.

### 14.4 CTE vs Subquery

| CTE | Subquery |
|---|---|
| Defined using WITH. | Nested directly inside a statement. |
| Can improve readability. | Can become difficult to read when deeply nested. |
| Can be referenced multiple times in a statement. | Usually written at each required location. |
| Supports recursive queries in capable databases. | Not directly recursive in ordinary SQL. |
| May be inlined or materialized depending on the database and query. | Optimizer determines execution strategy. |

**Interview point:** A CTE is primarily a query-organization feature. It does not guarantee better performance than a subquery or temporary table.

---

## 15. Window Functions

A **window function** performs calculations across a set of related rows without collapsing those rows into a single result.

Unlike `GROUP BY`, window functions preserve individual rows.

### 15.1 Basic Syntax

```sql
SELECT
    column_name,
    window_function() OVER (
        PARTITION BY column_name
        ORDER BY column_name
    )
FROM table_name;
```

Main components:

- `OVER`: Defines the window.
- `PARTITION BY`: Divides rows into groups.
- `ORDER BY`: Defines row ordering within a window.
- Frame clause: Defines which rows around the current row participate in the calculation.

### 15.2 ROW_NUMBER()

Assigns a unique sequential number to each row within a partition.

```sql
SELECT
    employee_id,
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC, employee_id
    ) AS row_num
FROM employees;
```

This assigns a row number to employees in each department, ordered by salary.

### 15.3 RANK()

Assigns the same rank to tied values but leaves gaps in subsequent rankings.

```sql
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Example:

| salary | RANK |
|---:|---:|
| 90000 | 1 |
| 80000 | 2 |
| 80000 | 2 |
| 70000 | 4 |

### 15.4 DENSE_RANK()

Assigns the same rank to tied values without leaving gaps.

```sql
SELECT
    name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Example:

| salary | DENSE_RANK |
|---:|---:|
| 90000 | 1 |
| 80000 | 2 |
| 80000 | 2 |
| 70000 | 3 |

### 15.5 ROW_NUMBER vs RANK vs DENSE_RANK

| Function | Tie Handling | Ranking Gaps |
|---|---|---|
| ROW_NUMBER | Assigns different numbers to every row. | No |
| RANK | Same rank for ties. | Yes |
| DENSE_RANK | Same rank for ties. | No |

### 15.6 Aggregate Window Functions

Window functions can calculate aggregates without grouping rows together.

```sql
SELECT
    employee_id,
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_avg_salary
FROM employees;
```

This displays each employee alongside their department's average salary.

### 15.7 Running Total

```sql
SELECT
    order_id,
    order_date,
    amount,
    SUM(amount) OVER (
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders;
```

Calculates a cumulative total in order-date sequence.

### 15.8 LAG()

Retrieves a value from a preceding row.

```sql
SELECT
    employee_id,
    salary,
    LAG(salary) OVER (
        ORDER BY employee_id
    ) AS previous_salary
FROM employees;
```

### 15.9 LEAD()

Retrieves a value from a following row.

```sql
SELECT
    employee_id,
    salary,
    LEAD(salary) OVER (
        ORDER BY employee_id
    ) AS next_salary
FROM employees;
```

### 15.10 FIRST_VALUE() and LAST_VALUE()

Retrieve the first or last value in a window frame.

```sql
SELECT
    employee_id,
    department_id,
    salary,
    FIRST_VALUE(salary) OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS highest_salary
FROM employees;
```

For `LAST_VALUE()`, explicitly define the frame when the intended result is the last row in the complete partition:

```sql
SELECT
    employee_id,
    department_id,
    salary,
    LAST_VALUE(salary) OVER (
        PARTITION BY department_id
        ORDER BY salary
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND UNBOUNDED FOLLOWING
    ) AS highest_salary
FROM employees;
```

### 15.11 Find the Top Three Employees in Each Department

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        name,
        department_id,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
)
SELECT *
FROM ranked_employees
WHERE salary_rank <= 3;
```

This retrieves employees whose salary rank is among the top three in their department. Ties can result in more than three employees per department.

### 15.12 GROUP BY vs Window Functions

| GROUP BY | Window Function |
|---|---|
| Combines rows into groups. | Preserves individual rows. |
| Returns one result per group, subject to selected grouping columns. | Returns a calculated value for each row. |
| Used for aggregation. | Used for ranking, running totals, comparisons, and analytics. |
| Example: department-wise average salary. | Example: employee salary with department-wise average. |

---

## 16. Stored Procedures

A **stored procedure** is a named collection of SQL statements stored in the database and executed when called.

Stored procedures can contain:

- SQL statements.
- Variables.
- Conditional logic.
- Loops.
- Exception handling.
- Transaction management.
- Input and output parameters.

### 16.1 Why Stored Procedures Are Used

1. Encapsulate database operations.
2. Reuse business-related database logic.
3. Reduce repeated SQL sent by applications.
4. Support complex database workflows.
5. Control database permissions.
6. Perform batch processing close to the data.

### 16.2 MySQL Stored Procedure Example

```sql
DELIMITER //

CREATE PROCEDURE GetEmployeesByDepartment(
    IN p_department_id BIGINT
)
BEGIN
    SELECT
        employee_id,
        name,
        salary
    FROM employees
    WHERE department_id = p_department_id;
END //

DELIMITER ;
```

Execute the procedure:

```sql
CALL GetEmployeesByDepartment(10);
```

### 16.3 Input, Output and Input/Output Parameters

**IN:** Receives a value from the caller.

```sql
CREATE PROCEDURE GetEmployeeCount(
    IN p_department_id BIGINT
)
```

**OUT:** Returns a value to the caller.

```sql
DELIMITER //

CREATE PROCEDURE GetEmployeeCount(
    IN p_department_id BIGINT,
    OUT p_count INT
)
BEGIN
    SELECT COUNT(*)
    INTO p_count
    FROM employees
    WHERE department_id = p_department_id;
END //

DELIMITER ;
```

Call:

```sql
CALL GetEmployeeCount(10, @employee_count);

SELECT @employee_count;
```

**INOUT:** Receives an input value and can return a modified value.

Syntax and implementation details vary between database platforms.

### 16.4 Stored Procedures vs Application Logic

| Stored Procedure | Application Logic |
|---|---|
| Executes inside the database. | Executes in the application runtime. |
| Useful for database-intensive operations. | Useful for business workflows and service orchestration. |
| Can reduce application-database communication. | Easier to integrate with external services. |
| Database-specific syntax can reduce portability. | Often easier to version and test with application code. |
| Requires database deployment and permission management. | Requires application deployment. |

**Spring Boot example:** A Java application can call a stored procedure using `JdbcTemplate`, `SimpleJdbcCall`, or JPA stored procedure support.

```java
@Repository
public class EmployeeRepository {

    private final JdbcTemplate jdbcTemplate;

    public EmployeeRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public Integer getEmployeeCount(Long departmentId) {
        return jdbcTemplate.queryForObject(
            "SELECT COUNT(*) FROM employees WHERE department_id = ?",
            Integer.class,
            departmentId
        );
    }
}
```

This example executes a parameterized SQL query rather than calling a stored procedure.

**Best practice:** Do not put all application business logic into stored procedures by default. Choose the right location for logic based on performance, maintainability, security, and architectural requirements.

---

## 17. Database Triggers

A **trigger** is a database object that automatically executes in response to a specified database event.

Common trigger events:

- INSERT
- UPDATE
- DELETE

Triggers can execute before or after the triggering operation, depending on database support.

### 17.1 Types of Triggers

| Trigger | Description |
|---|---|
| BEFORE INSERT | Executes before inserting a row. |
| AFTER INSERT | Executes after inserting a row. |
| BEFORE UPDATE | Executes before updating a row. |
| AFTER UPDATE | Executes after updating a row. |
| BEFORE DELETE | Executes before deleting a row. |
| AFTER DELETE | Executes after deleting a row. |

Some database systems also support statement-level triggers, while others primarily support row-level triggers.

### 17.2 MySQL Trigger Example

Suppose we need to maintain an audit table whenever an employee's salary changes.

Create audit table:

```sql
CREATE TABLE employee_salary_audit (
    audit_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    employee_id BIGINT,
    old_salary DECIMAL(12, 2),
    new_salary DECIMAL(12, 2),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Create trigger:

```sql
DELIMITER //

CREATE TRIGGER trg_employee_salary_update
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary <> NEW.salary THEN
        INSERT INTO employee_salary_audit (
            employee_id,
            old_salary,
            new_salary
        )
        VALUES (
            OLD.employee_id,
            OLD.salary,
            NEW.salary
        );
    END IF;
END //

DELIMITER ;
```

Now update salary:

```sql
UPDATE employees
SET salary = 95000
WHERE employee_id = 101;
```

The trigger automatically inserts the old and new salary into the audit table.

### 17.3 OLD and NEW

In row-level triggers:

- `OLD` represents the previous row values.
- `NEW` represents the new row values.

Availability and exact syntax depend on the database and trigger event.

### 17.4 Advantages of Triggers

- Automatically enforce certain database rules.
- Maintain audit records.
- Track data changes.
- Perform database-side actions.
- Help maintain derived values.

### 17.5 Disadvantages of Triggers

- Business logic can become hidden.
- Debugging becomes more difficult.
- Unexpected side effects can occur.
- Complex trigger chains can affect performance.
- Application behavior becomes harder to understand.

**Interview point:** Triggers are useful for database-level automation and auditing, but critical business workflows should generally remain explicit and observable in application code or well-defined database procedures.

---

## 18. Views

A **view** is a virtual table based on the result of a SQL query.

A standard view stores the query definition rather than storing a separate copy of its result data.

### 18.1 Create a View

```sql
CREATE VIEW employee_details AS
SELECT
    e.employee_id,
    e.name,
    e.salary,
    d.department_name
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

Query the view:

```sql
SELECT *
FROM employee_details;
```

The database executes the underlying query when the view is accessed, subject to its optimization and caching behavior.

### 18.2 Why Views Are Used

1. Simplify complex SQL queries.
2. Hide sensitive columns.
3. Provide controlled access to data.
4. Create reusable query definitions.
5. Abstract underlying table structures.
6. Support reporting and analytics.

### 18.3 View for Sensitive Data

Suppose an employee table contains sensitive salary information.

Create a view exposing only non-sensitive columns:

```sql
CREATE VIEW public_employee_details AS
SELECT
    employee_id,
    name,
    department_id
FROM employees;
```

Users granted access to this view do not need direct access to the salary column.

### 18.4 Update a View

Some simple views are updatable.

Example:

```sql
CREATE VIEW engineering_employees AS
SELECT
    employee_id,
    name,
    department_id
FROM employees
WHERE department_id = 10;
```

Depending on database rules, an update through this view may update the underlying table.

Complex views involving joins, aggregates, grouping, or computed columns are often not directly updatable.

### 18.5 Materialized View

A **materialized view** stores the result of a query physically.

Unlike an ordinary view, its result must be refreshed to reflect changes in underlying tables.

Example in PostgreSQL:

```sql
CREATE MATERIALIZED VIEW department_salary_summary AS
SELECT
    department_id,
    AVG(salary) AS average_salary,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```

Refresh:

```sql
REFRESH MATERIALIZED VIEW department_salary_summary;
```

### 18.6 View vs Materialized View

| View | Materialized View |
|---|---|
| Stores query definition. | Stores query results physically. |
| Reads underlying data when queried. | Reads stored results until refreshed. |
| Usually reflects current underlying data. | May contain stale data. |
| Usually consumes less additional storage. | Requires additional storage. |
| Useful for abstraction and access control. | Useful for expensive analytical queries. |

**Note:** Materialized view support and refresh behavior vary by database. MySQL, for example, does not provide native materialized views in the same way PostgreSQL does.

---

## 19. Important SQL Concepts and Comparisons

### 19.1 DELETE vs TRUNCATE vs DROP

| DELETE | TRUNCATE | DROP |
|---|---|---|
| Removes selected rows. | Removes all rows. | Removes the database object itself. |
| Supports WHERE. | Does not support WHERE. | Does not apply to individual rows. |
| Usually logs row-level changes, depending on engine. | Often uses a more efficient deallocation approach. | Removes table definition and associated data. |
| Table structure remains. | Table structure remains. | Table structure is removed. |
| Transaction behavior varies by database. | Transaction behavior varies by database. | Transaction behavior varies by database. |

Examples:

```sql
DELETE FROM employees
WHERE employee_id = 101;
```

```sql
TRUNCATE TABLE employees;
```

```sql
DROP TABLE employees;
```

### 19.2 WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows. | Filters grouped or aggregated results. |
| Applied before grouping in logical query processing. | Applied after grouping. |
| Cannot normally use aggregate functions directly. | Can use aggregate functions. |

Example:

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
WHERE salary > 50000
GROUP BY department_id
HAVING COUNT(*) > 5;
```

### 19.3 UNION vs UNION ALL

| UNION | UNION ALL |
|---|---|
| Combines query results and removes duplicates. | Combines query results without removing duplicates. |
| May require additional duplicate-elimination work. | Usually avoids duplicate-elimination work. |
| Both queries must have compatible column counts and types. | Same requirement. |

Example:

```sql
SELECT name FROM employees
UNION
SELECT name FROM contractors;
```

```sql
SELECT name FROM employees
UNION ALL
SELECT name FROM contractors;
```

### 19.4 COUNT(*) vs COUNT(column)

```sql
SELECT COUNT(*) FROM employees;
```

Counts rows.

```sql
SELECT COUNT(department_id) FROM employees;
```

Counts non-NULL values in `department_id`.

```sql
SELECT COUNT(DISTINCT department_id)
FROM employees;
```

Counts distinct non-NULL department IDs.

### 19.5 NULL Handling

NULL represents missing or unknown data. It is not equivalent to zero or an empty string.

Incorrect:

```sql
SELECT *
FROM employees
WHERE department_id = NULL;
```

Correct:

```sql
SELECT *
FROM employees
WHERE department_id IS NULL;
```

Use:

```sql
WHERE department_id IS NOT NULL;
```

to retrieve rows with non-NULL department IDs.

SQL uses three-valued logic:

- TRUE
- FALSE
- UNKNOWN

Comparisons involving NULL generally evaluate to UNKNOWN.

---

## 20. Real-World Enterprise Database Design Example

Consider a banking transaction management system.

The database may contain:

### Customers

```sql
CREATE TABLE customers (
    customer_id BIGINT PRIMARY KEY,
    customer_name VARCHAR(150) NOT NULL,
    email VARCHAR(150) UNIQUE
);
```

### Accounts

```sql
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    account_number VARCHAR(30) UNIQUE NOT NULL,
    balance DECIMAL(15, 2) NOT NULL DEFAULT 0,

    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id),

    CHECK (balance >= 0)
);
```

### Transactions

```sql
CREATE TABLE transactions (
    transaction_id BIGINT PRIMARY KEY,
    account_id BIGINT NOT NULL,
    transaction_type VARCHAR(20) NOT NULL,
    amount DECIMAL(15, 2) NOT NULL,
    transaction_status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (account_id)
        REFERENCES accounts(account_id),

    CHECK (amount > 0)
);
```

### Relationships

```text
Customers
    |
    | 1:N
    |
 Accounts
    |
    | 1:N
    |
Transactions
```

### Example Query: Transaction History

```sql
SELECT
    c.customer_name,
    a.account_number,
    t.transaction_id,
    t.transaction_type,
    t.amount,
    t.transaction_status,
    t.created_at
FROM customers c
JOIN accounts a
    ON c.customer_id = a.customer_id
JOIN transactions t
    ON a.account_id = t.account_id
WHERE c.customer_id = 101
ORDER BY t.created_at DESC;
```

### Example Query: Total Successful Transactions

```sql
SELECT
    account_id,
    COUNT(*) AS total_transactions,
    SUM(amount) AS total_amount
FROM transactions
WHERE transaction_status = 'SUCCESS'
GROUP BY account_id;
```

### Example Query: Rank Accounts by Transaction Volume

```sql
SELECT
    account_id,
    SUM(amount) AS total_transaction_amount,
    DENSE_RANK() OVER (
        ORDER BY SUM(amount) DESC
    ) AS transaction_rank
FROM transactions
WHERE transaction_status = 'SUCCESS'
GROUP BY account_id;
```

**Enterprise considerations:**

- Use primary and foreign keys to maintain relationships.
- Use constraints to prevent invalid data.
- Use transactions to ensure atomic business operations.
- Use indexes for frequently queried columns.
- Use appropriate isolation levels for concurrent updates.
- Use audit tables or event-driven auditing for traceability.
- Use partitioning and archival strategies for very large transaction tables.
- Avoid unnecessary joins and unbounded queries.
- Use query plans to investigate slow queries.

---

## 21. Common Database Interview Questions

### Q1. What is an RDBMS?

An RDBMS is a database management system that organizes structured data into related tables and uses SQL to manage and retrieve the data.

### Q2. What is the difference between DBMS and RDBMS?

A DBMS is a general database management system. An RDBMS follows the relational model, organizing data into tables with relationships and supporting relational constraints.

### Q3. What is a primary key?

A primary key uniquely identifies each row in a table. It cannot contain NULL values.

### Q4. Can a table have multiple primary keys?

A table can have only one primary key constraint, but that primary key can consist of multiple columns.

### Q5. What is a candidate key?

A candidate key is a minimal set of attributes that uniquely identifies a row. A table may have multiple candidate keys.

### Q6. What is a foreign key?

A foreign key is a column or combination of columns that references a candidate key in another or the same table.

### Q7. What is normalization?

Normalization organizes database tables to reduce redundancy and prevent insertion, update, and deletion anomalies.

### Q8. What is the difference between 2NF and 3NF?

2NF removes partial dependencies of non-prime attributes on candidate keys. 3NF additionally removes transitive dependencies of non-prime attributes on candidate keys.

### Q9. What is BCNF?

BCNF is a stronger form of 3NF in which every determinant in a non-trivial functional dependency must be a superkey.

### Q10. What is denormalization?

Denormalization intentionally introduces controlled redundancy to improve read performance or simplify queries.

### Q11. What is the difference between INNER JOIN and LEFT JOIN?

INNER JOIN returns only matching rows. LEFT JOIN returns all rows from the left table and matching rows from the right table.

### Q12. What is a correlated subquery?

A correlated subquery references a column from the outer query and depends on the current outer row.

### Q13. What is a CTE?

A CTE is a named temporary result set defined using the WITH clause. It improves query readability and supports recursive queries in capable databases.

### Q14. What is a window function?

A window function performs calculations across related rows while preserving individual rows in the result.

### Q15. What is the difference between RANK and DENSE_RANK?

RANK leaves gaps after tied ranks, whereas DENSE_RANK does not leave gaps.

### Q16. What is a stored procedure?

A stored procedure is a named collection of SQL statements stored in the database and executed when called.

### Q17. What is a trigger?

A trigger is a database object that automatically executes in response to events such as INSERT, UPDATE, or DELETE.

### Q18. What is a view?

A view is a virtual table based on a SQL query. It provides query abstraction and can help restrict access to sensitive columns.

### Q19. What is the difference between a view and a materialized view?

A standard view stores a query definition, while a materialized view physically stores query results that need refreshing.

### Q20. When should normalization and denormalization be used?

Normalization is useful for reducing redundancy and maintaining consistency in transactional systems. Denormalization is useful when measured read-performance requirements justify controlled redundancy.

---

## 22. Quick Revision Cheat Sheet

| Topic | Key Concept |
|---|---|
| RDBMS | Stores structured data in related tables. |
| Table | Collection of related records. |
| Row | Individual record. |
| Column | Attribute of an entity. |
| Primary Key | Uniquely identifies a row. |
| Foreign Key | Establishes relationships between tables. |
| UNIQUE | Prevents duplicate values. |
| NOT NULL | Prevents NULL values. |
| CHECK | Enforces a condition. |
| DEFAULT | Provides a default value. |
| 1NF | Atomic values and no repeating groups. |
| 2NF | No partial dependency of non-prime attributes on candidate keys. |
| 3NF | No transitive dependency of non-prime attributes on candidate keys. |
| BCNF | Every determinant must be a superkey. |
| Denormalization | Controlled redundancy for performance. |
| One-to-One | One record relates to at most one record. |
| One-to-Many | One parent relates to multiple children. |
| Many-to-Many | Implemented through a junction table. |
| INNER JOIN | Only matching rows. |
| LEFT JOIN | All left rows and matching right rows. |
| RIGHT JOIN | All right rows and matching left rows. |
| FULL OUTER JOIN | All rows from both tables. |
| CROSS JOIN | Cartesian product. |
| SELF JOIN | Table joined with itself. |
| Subquery | Query inside another query. |
| Correlated Subquery | Inner query depends on the outer query. |
| EXISTS | Checks whether matching rows exist. |
| CTE | Named query result using WITH. |
| Recursive CTE | Processes hierarchical or recursive data. |
| ROW_NUMBER | Unique sequential row numbering. |
| RANK | Ranking with gaps after ties. |
| DENSE_RANK | Ranking without gaps after ties. |
| LAG | Reads a previous row's value. |
| LEAD | Reads a following row's value. |
| Stored Procedure | Reusable SQL program stored in the database. |
| Trigger | Automatically executes on a database event. |
| View | Virtual table based on a query. |
| Materialized View | Physically stores query results. |

## 23. SDE-2 Interview Preparation Checklist

- [ ] Explain RDBMS architecture and SQL query execution.
- [ ] Understand tables, rows, columns, schemas, and data types.
- [ ] Explain primary keys, candidate keys, composite keys, and foreign keys.
- [ ] Understand referential integrity and foreign key actions.
- [ ] Explain all major database constraints.
- [ ] Understand functional dependencies and normalization.
- [ ] Solve practical 1NF, 2NF, 3NF, and BCNF examples.
- [ ] Explain normalization vs denormalization.
- [ ] Design one-to-one, one-to-many, and many-to-many relationships.
- [ ] Write INNER, LEFT, RIGHT, FULL OUTER, CROSS, and SELF JOIN queries.
- [ ] Solve single-row, multi-row, and correlated subquery problems.
- [ ] Understand EXISTS, NOT EXISTS, ANY, ALL, and NULL pitfalls.
- [ ] Write basic and recursive CTEs.
- [ ] Solve ranking problems using ROW_NUMBER, RANK, and DENSE_RANK.
- [ ] Use LAG, LEAD, running totals, and aggregate window functions.
- [ ] Understand stored procedures, parameters, and triggers.
- [ ] Explain views and materialized views.
- [ ] Understand differences between database platforms, especially MySQL and PostgreSQL.

**Final takeaway:** Relational database fundamentals are essential for designing reliable enterprise applications. For a Java Spring Boot developer, strong knowledge of keys, constraints, normalization, joins, subqueries, CTEs, and window functions is particularly important for database design, JPA/Hibernate integration, query optimization, and SDE-2 interviews.


# 6.2 Advanced SQL

## 1. Query Execution Lifecycle

The query execution lifecycle describes how an RDBMS processes an SQL statement, determines an execution strategy, accesses data, and returns results.

Consider:

```sql
SELECT employee_id, name, salary
FROM employees
WHERE department_id = 10
  AND salary > 50000
ORDER BY salary DESC;
```

The database does not simply execute this statement line by line. It processes the query through several internal stages.

### 1.1 Query Execution Flow

```text
             Application
                  |
                  v
             SQL Query
                  |
                  v
           SQL Parser
                  |
                  v
       Syntax and Semantic Check
                  |
                  v
          Query Rewriter
                  |
                  v
          Query Optimizer
                  |
                  v
         Execution Plan
                  |
                  v
          Execution Engine
                  |
                  v
         Storage Engine
                  |
          +-------+-------+
          |               |
          v               v
       Indexes         Data Pages
          |               |
          +-------+-------+
                  |
                  v
            Result Set
                  |
                  v
             Application
```

### 1.2 Execution Stages

**1. SQL Parsing**

The database validates SQL syntax and converts the statement into an internal representation, often an abstract syntax tree or query structure.

Example:

```sql
SELECT * FROM employees;
```

The parser checks whether the statement follows valid SQL syntax.

**2. Semantic Validation**

The database verifies:

- Whether the referenced table exists.
- Whether the referenced columns exist.
- Whether data types are compatible.
- Whether the user has the required permissions.
- Whether referenced database objects are valid.

**3. Query Rewriting**

The database may transform the query into an equivalent form that is easier to optimize.

Examples:

- Expanding views.
- Simplifying expressions.
- Rewriting certain subqueries.
- Applying predicate transformations.

**4. Query Optimization**

The optimizer evaluates possible execution strategies.

It considers:

- Available indexes.
- Table statistics.
- Estimated number of matching rows.
- Join order.
- Join algorithms.
- Sorting requirements.
- Estimated I/O and CPU costs.

**5. Execution Plan Generation**

The optimizer selects an execution plan describing how the database should retrieve and process the data.

**6. Query Execution**

The execution engine runs the selected plan.

It may:

- Scan an index.
- Read table pages.
- Apply filters.
- Join tables.
- Sort records.
- Aggregate results.

**7. Result Generation**

The database returns the resulting rows to the application through the database driver.

### 1.3 Logical SQL Processing Order

Although SQL is written in a particular order, its logical processing order is generally:

```text
1. FROM
2. JOIN / ON
3. WHERE
4. GROUP BY
5. HAVING
6. SELECT
7. DISTINCT
8. ORDER BY
9. LIMIT / OFFSET
```

Example:

```sql
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
WHERE salary > 30000
GROUP BY department_id
HAVING AVG(salary) > 60000
ORDER BY avg_salary DESC
LIMIT 5;
```

Logical processing:

1. FROM identifies the source table.
2. WHERE filters employees.
3. GROUP BY groups employees by department.
4. HAVING filters groups.
5. SELECT calculates and returns the requested columns.
6. ORDER BY sorts the result.
7. LIMIT returns the first five rows.

**Important:** Logical processing order is a conceptual model. The optimizer can use a different physical execution strategy as long as the query's required semantics are preserved.

---

## 2. Query Optimizer

A query optimizer is a database component responsible for selecting an efficient execution strategy for an SQL query.

The same SQL statement can have multiple possible execution plans. The optimizer estimates their costs and chooses a suitable plan.

### 2.1 Why Query Optimization Is Required

Consider:

```sql
SELECT *
FROM employees
WHERE department_id = 10;
```

Possible approaches:

**Approach 1: Full Table Scan**

Read all table records and check whether `department_id = 10`.

**Approach 2: Index Scan**

Use an index on `department_id` to locate matching records.

The optimizer decides which approach is likely to be more efficient.

### 2.2 Cost-Based Optimization

Most modern relational databases use cost-based optimization.

The optimizer estimates the cost of different plans using statistics and database-specific cost models.

Common factors:

- Number of table rows.
- Number of distinct column values.
- Data distribution.
- Index availability.
- Estimated rows returned.
- Data page reads.
- CPU operations.
- Sorting and hashing costs.
- Join algorithms.
- Memory availability.

The optimizer may choose a full table scan even when an index exists.

This is not necessarily a problem. If a query returns a large percentage of a table, scanning the table sequentially may be cheaper than reading index entries and then fetching many scattered table rows.

### 2.3 Database Statistics

Statistics help the optimizer estimate how much data a query will process.

Important statistics include:

- Table row count.
- Column cardinality.
- Value distribution.
- Minimum and maximum values.
- Histograms.
- Index statistics.
- Data page information.

Example in PostgreSQL:

```sql
ANALYZE employees;
```

Example in MySQL:

```sql
ANALYZE TABLE employees;
```

These commands collect or update statistics used by the optimizer.

### 2.4 Rule-Based vs Cost-Based Optimization

| Rule-Based Optimization | Cost-Based Optimization |
|---|---|
| Uses predefined transformation rules and priorities. | Estimates the cost of alternative execution plans. |
| Does not primarily depend on estimated execution cost. | Uses statistics and cost models. |
| Less adaptive to data distribution. | Adapts plans to available statistics and data characteristics. |
| Mostly associated with older optimization approaches. | Used by modern relational database systems. |

### 2.5 Why an Optimizer May Ignore an Index

An index is not always the fastest option.

Possible reasons:

1. The query returns a large percentage of the table.
2. The table is small.
3. The indexed column has low selectivity.
4. Statistics are outdated.
5. A function or expression prevents ordinary index matching.
6. An implicit data type conversion affects index usage.
7. The index does not support the required filtering or ordering.
8. A sequential scan has a lower estimated cost.

Example:

```sql
SELECT *
FROM employees
WHERE salary * 12 > 600000;
```

A normal index on `salary` may not be usable efficiently for this expression.

Rewrite where appropriate:

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

Or consider a database-supported expression/function-based index if the original expression is required.

---

## 3. Execution Plans

An execution plan describes how a database intends to execute an SQL statement.

It helps developers understand:

- Whether an index is being used.
- Whether a table scan is occurring.
- How tables are joined.
- How many rows are estimated or processed.
- Whether sorting or aggregation is expensive.
- Where query performance problems may exist.

### 3.1 EXPLAIN

`EXPLAIN` displays the execution plan without normally executing the query itself.

PostgreSQL:

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department_id = 10;
```

MySQL:

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department_id = 10;
```

### 3.2 EXPLAIN ANALYZE

`EXPLAIN ANALYZE` executes the query and reports actual execution information in addition to the plan.

PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id = 10;
```

MySQL 8.0.18 and later:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id = 10;
```

**Important:** `EXPLAIN ANALYZE` actually runs the statement. Use caution with statements that modify data, and understand database-specific behavior before running it in production.

### 3.3 Common Execution Plan Information

| Plan Information | Meaning |
|---|---|
| Table Scan | Reads table data to find matching rows. |
| Index Scan | Uses an index to locate matching rows. |
| Index Only Scan | Retrieves required data from the index without needing ordinary table-row access, where supported and eligible. |
| Estimated Rows | Optimizer's estimate of rows returned by an operation. |
| Actual Rows | Number of rows actually processed or returned. |
| Cost | Optimizer's estimated relative cost. |
| Actual Time | Measured execution time in an analyzed plan. |
| Loops | Number of times a plan operation executed. |
| Filter | Condition applied to rows. |
| Sort | Sorting operation. |
| Hash Join | Join implemented using a hash table. |
| Nested Loop | Join implemented by repeatedly searching the inner input for each outer row. |
| Merge Join | Join based on sorted inputs. |

### 3.4 Example PostgreSQL Execution Plan

A simplified example:

```text
Index Scan using idx_employee_department
on employees
(cost=0.42..15.20 rows=10 width=80)
Index Cond: (department_id = 10)
```

Interpretation:

- `Index Scan`: Database accesses the table through an index.
- `idx_employee_department`: Name of the index.
- `rows=10`: Estimated matching rows.
- `Index Cond`: Condition used to navigate the index.

### 3.5 Estimated Rows vs Actual Rows

Consider:

```text
Index Scan
(cost=0.42..15.20 rows=10)
(actual time=0.05..2.50 rows=5000 loops=1)
```

The optimizer estimated 10 rows, but the actual result contained 5,000 rows.

This large estimation difference can indicate:

- Outdated statistics.
- Skewed data distribution.
- Correlated columns.
- An unsuitable selectivity estimate.
- Parameter-sensitive query behavior.

Large estimation errors can lead to poor join orders and inappropriate execution strategies.

### 3.6 Important PostgreSQL Plan Operators

| Operator | Description |
|---|---|
| Seq Scan | Sequentially scans a table. |
| Index Scan | Uses an index and accesses table rows. |
| Index Only Scan | Retrieves eligible data from an index alone. |
| Bitmap Index Scan | Builds a bitmap of matching row locations using an index. |
| Bitmap Heap Scan | Fetches table pages identified by a bitmap. |
| Nested Loop | Executes an inner lookup for outer rows. |
| Hash Join | Builds a hash table for matching rows. |
| Merge Join | Joins sorted inputs. |
| Sort | Sorts rows. |
| Aggregate | Performs aggregation. |

**Interview point:** Do not judge query performance from the presence of an index alone. Read the entire execution plan and compare estimated versus actual rows, timing, loops, and expensive operations.

---

## 4. Index Scan vs Table Scan

An index is a database data structure that helps locate rows without scanning every row in a table.

### 4.1 Table Scan / Full Table Scan

A table scan reads table data and checks records against the query condition.

Example:

```sql
SELECT *
FROM employees
WHERE department_id = 10;
```

If no useful index exists, the database may scan the entire table.

Suppose:

```text
Total employees = 1,000,000
Matching employees = 10
```

A full table scan may examine a large amount of data to retrieve only 10 records.

### 4.2 Index Scan

If an index exists:

```sql
CREATE INDEX idx_employee_department
ON employees(department_id);
```

The database can use the index to locate matching employee records.

Conceptually:

```text
Without index:

Table
  |
  +--> Read row 1
  +--> Read row 2
  +--> Read row 3
  ...
  +--> Read row 1,000,000
```

```text
With index:

Index
  |
  +--> Locate department_id = 10
           |
           v
       Matching row locations
           |
           v
       Fetch table records
```

### 4.3 Index Scan vs Table Scan

| Index Scan | Table Scan |
|---|---|
| Uses an index to locate rows. | Reads table data directly. |
| Often useful for selective queries. | Often useful when many rows are required. |
| May involve additional random page access. | Can benefit from sequential I/O. |
| Requires index storage and maintenance. | Does not require an index. |
| Can be slower for queries returning a large percentage of rows. | Can be faster for large result sets. |

### 4.4 When Is a Table Scan Better?

Example:

```sql
SELECT *
FROM employees;
```

An index does not provide much benefit because the query needs every employee row.

Another example:

```sql
SELECT *
FROM employees
WHERE status = 'ACTIVE';
```

If 95% of employees are active, a table scan may be cheaper than using an index to retrieve almost every row.

**Important:** A table scan is not automatically a performance problem. It depends on the table size, query requirements, and execution cost.

---

## 5. Clustered vs Non-Clustered Indexes

Indexes determine how database records can be located efficiently.

The exact meaning and implementation of clustered indexes vary by database platform.

### 5.1 Clustered Index

In databases that support clustered indexes, the table's data rows are organized according to the clustered index key.

For example, SQL Server stores table rows in the order defined by its clustered index.

Example:

```sql
CREATE CLUSTERED INDEX idx_employee_id
ON employees(employee_id);
```

Conceptual structure:

```text
             Clustered Index
                    |
                    v
             Ordered Leaf Pages
                    |
                    v
              Actual Data Rows
```

Characteristics:

- Determines the physical organization of table rows in systems such as SQL Server.
- Leaf-level entries contain the actual table rows.
- Efficient for suitable range queries.
- Only one clustered index per table in SQL Server because the table can have only one clustered row organization.

### 5.2 Non-Clustered Index

A non-clustered index is a separate index structure containing indexed key values and row locators.

Example:

```sql
CREATE NONCLUSTERED INDEX idx_employee_department
ON employees(department_id);
```

Conceptual structure:

```text
          Non-Clustered Index
                   |
                   v
             Index Entries
                   |
                   v
              Row Locators
                   |
                   v
               Table Rows
```

Characteristics:

- Stored separately from the table's row data.
- Can have multiple non-clustered indexes.
- Helps retrieve rows using frequently queried columns.
- May require additional lookups to retrieve columns not present in the index.

### 5.3 Comparison

| Clustered Index | Non-Clustered Index |
|---|---|
| Organizes table rows according to its key in systems such as SQL Server. | Separate structure containing key values and row locators. |
| Leaf level contains actual data rows. | Leaf level contains index entries and row locators or included data. |
| Generally one per table in SQL Server. | Multiple can exist per table. |
| Useful for range access and ordered retrieval. | Useful for selective searches and covering queries. |
| Changing its key can be expensive. | Index maintenance adds overhead to writes. |

### 5.4 Important Database Differences

Do not assume that every RDBMS implements clustered indexes identically.

**SQL Server:**
- Explicitly supports clustered and non-clustered indexes.
- A table can have one clustered index or be a heap.

**MySQL InnoDB:**
- Organizes table data using a clustered index.
- The primary key is normally the clustered index.
- If no primary key exists, InnoDB selects an appropriate unique non-NULL index or creates an internal row identifier.
- Secondary indexes contain the primary key as the row locator.

**PostgreSQL:**
- Ordinary indexes are separate from table storage.
- `CLUSTER` can physically reorder a table according to an index, but subsequent writes do not automatically maintain that ordering.

**Interview point:** Clustered versus non-clustered index questions are often SQL Server-oriented. Always clarify the database engine before discussing physical storage behavior.

---

## 6. B-Tree Indexes

A B-Tree is a balanced tree data structure commonly used by relational databases for indexing.

It allows efficient searching, insertion, deletion, and range retrieval.

Many database implementations use B-Tree variants such as B+ Trees.

### 6.1 Why B-Tree Indexes Are Used

Without an index, a database may need to inspect every row.

A B-Tree organizes indexed keys in a sorted structure, allowing the database to navigate toward the required values.

Example:

```sql
CREATE INDEX idx_employee_salary
ON employees(salary);
```

Query:

```sql
SELECT *
FROM employees
WHERE salary = 80000;
```

The database can navigate the index rather than scanning the complete table.

### 6.2 Simplified B-Tree Structure

```text
                   [50]
                  /    \
                 /      \
           [20, 35]    [70, 90]
           /  |  \      /  |  \
          v   v   v    v   v   v
       Leaf Leaf Leaf Leaf Leaf Leaf
```

This is a simplified conceptual representation, not a complete database-specific B+ Tree implementation.

### 6.3 How Searching Works

Suppose we search for salary `80,000`.

1. Start at the root node.
2. Compare the search key with the current node's keys.
3. Follow the appropriate child pointer.
4. Continue until the matching leaf entry is reached.
5. Retrieve the associated row or row locator.

A balanced tree keeps the height relatively small as the number of entries increases.

### 6.4 Time Complexity

For a balanced tree:

| Operation | Typical Complexity |
|---|---|
| Search | O(log N) |
| Insert | O(log N) |
| Delete | O(log N) |
| Range scan | O(log N + K), approximately |

Where:

- N = number of indexed entries.
- K = number of matching entries.

Actual database performance also depends on page size, caching, storage, and the number of table-row lookups.

### 6.5 Queries Supported by B-Tree Indexes

B-Tree indexes are commonly useful for:

**Equality searches**

```sql
SELECT *
FROM employees
WHERE employee_id = 101;
```

**Range searches**

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 50000 AND 100000;
```

**Sorting**

```sql
SELECT *
FROM employees
ORDER BY salary;
```

**Prefix matching**

```sql
SELECT *
FROM employees
WHERE name LIKE 'Ami%';
```

A conventional B-Tree index generally cannot efficiently support an arbitrary leading-wildcard search such as:

```sql
WHERE name LIKE '%mit';
```

Database-specific collations, operator classes, and specialized indexes can change these capabilities.

### 6.6 Index Maintenance

Indexes improve reads but add overhead to write operations.

When a row is inserted, updated, or deleted, relevant indexes may also need modification.

Therefore, creating an index on every column is not a good strategy.

---

## 7. Composite Indexes

A composite index is an index created on multiple columns.

It is useful when queries frequently filter, sort, or search using a combination of columns.

### 7.1 Creating a Composite Index

```sql
CREATE INDEX idx_employee_department_salary
ON employees(department_id, salary);
```

This creates an index with:

1. `department_id` as the first indexed column.
2. `salary` as the second indexed column.

### 7.2 Leftmost Prefix Principle

For a conventional B-Tree composite index on:

```text
(department_id, salary)
```

The index is generally useful for queries that constrain the leading column or a leading sequence of columns.

Example:

**Query 1: Uses leading column**

```sql
SELECT *
FROM employees
WHERE department_id = 10;
```

**Query 2: Uses both columns**

```sql
SELECT *
FROM employees
WHERE department_id = 10
  AND salary > 50000;
```

**Query 3: May not efficiently use the index for direct lookup**

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

Because the leading column `department_id` is not constrained.

Actual optimizer behavior can vary with database version, statistics, index features, and query shape.

### 7.3 Column Order Matters

Compare:

```sql
CREATE INDEX idx_dept_salary
ON employees(department_id, salary);
```

and:

```sql
CREATE INDEX idx_salary_dept
ON employees(salary, department_id);
```

They are different indexes and support different query patterns.

For example:

```sql
WHERE department_id = 10
  AND salary > 50000
```

The first ordering is often a natural fit because it begins with the equality condition and then the salary range condition.

### 7.4 Equality and Range Conditions

A common design guideline is:

1. Put frequently used equality-filter columns first.
2. Put range-filter columns after equality columns.
3. Consider ordering requirements.
4. Consider how other queries use the same index.
5. Validate with execution plans.

This is a guideline, not a universal rule. The optimal order depends on query patterns and data distribution.

### 7.5 Composite Index Example

Suppose an application frequently executes:

```sql
SELECT employee_id, name, salary
FROM employees
WHERE department_id = 10
  AND salary BETWEEN 50000 AND 100000;
```

A suitable index candidate is:

```sql
CREATE INDEX idx_employee_dept_salary
ON employees(department_id, salary);
```

This can help locate rows for department 10 and restrict the salary range.

### 7.6 Composite Index vs Multiple Single-Column Indexes

| Composite Index | Separate Single-Column Indexes |
|---|---|
| Stores multiple indexed columns together. | Maintains separate indexes for each column. |
| Can efficiently support combined predicates. | Database may combine indexes in some cases. |
| Column order matters. | Each index has its own search key. |
| Can support certain ORDER BY patterns. | May require additional sorting. |
| Can reduce the need for multiple index structures. | May increase storage and maintenance overhead. |

**Interview point:** Do not create separate indexes on every column automatically. First examine the application's common query patterns.

---

## 8. Covering Indexes

A covering index contains all columns required by a particular query.

If the database can retrieve all required information directly from the index, it may avoid accessing the base table.

### 8.1 Example

Query:

```sql
SELECT employee_id, name, salary
FROM employees
WHERE department_id = 10;
```

An index on only `department_id` may locate the rows, but the database still needs to fetch `name` and `salary` from the table.

A covering index candidate:

```sql
CREATE INDEX idx_employee_covering
ON employees(department_id, employee_id, name, salary);
```

Now the index contains the filtering and selected columns.

### 8.2 Included Columns

Some databases support included, non-key columns.

SQL Server example:

```sql
CREATE NONCLUSTERED INDEX idx_employee_department
ON employees(department_id)
INCLUDE (employee_id, name, salary);
```

Here:

- `department_id` is the index key.
- `employee_id`, `name`, and `salary` are included columns.

Included columns are stored at the leaf level and do not participate in the index's key ordering.

PostgreSQL supports a similar feature:

```sql
CREATE INDEX idx_employee_department
ON employees(department_id)
INCLUDE (employee_id, name, salary);
```

MySQL InnoDB does not use the same `INCLUDE` syntax. A covering index can be created by adding the required columns to the index key.

### 8.3 Benefits

- Reduces base-table lookups.
- Can reduce I/O.
- Improves read performance for suitable queries.
- Useful for frequently executed reporting queries.

### 8.4 Disadvantages

- Consumes additional storage.
- Increases write overhead.
- Can increase index maintenance cost.
- Large indexes can reduce cache efficiency.

**Important:** A covering index does not guarantee that every query will use an index-only access path. Database visibility rules, storage-engine implementation, and optimizer decisions matter.

---

## 9. Partial Indexes

A partial index indexes only rows that satisfy a specified condition.

It is useful when queries frequently access a subset of a large table.

### 9.1 Example

Suppose an orders table contains:

| order_id | customer_id | status |
|---|---|---|
| 1 | 101 | COMPLETED |
| 2 | 102 | PENDING |
| 3 | 103 | COMPLETED |
| 4 | 104 | FAILED |

If the application frequently retrieves pending orders, indexing every row may be unnecessary.

PostgreSQL:

```sql
CREATE INDEX idx_pending_orders
ON orders(customer_id)
WHERE status = 'PENDING';
```

Query:

```sql
SELECT *
FROM orders
WHERE status = 'PENDING'
  AND customer_id = 102;
```

The database can use the partial index when the query predicate is compatible with the index predicate.

### 9.2 Advantages

- Smaller index size.
- Reduced index maintenance for excluded rows.
- Efficient access to frequently queried subsets.
- Can improve cache utilization.

### 9.3 Limitations

- Not supported with identical syntax across all database systems.
- The query must imply the partial-index condition for the index to be applicable.
- Queries outside the indexed subset cannot use it as a general-purpose index.

**Database note:** PostgreSQL supports partial indexes. SQL Server has filtered indexes. MySQL does not provide the same general-purpose partial-index syntax.

---

## 10. Index Selectivity

Index selectivity describes how effectively an indexed column distinguishes between rows.

A highly selective column has many distinct values relative to the number of rows.

### 10.1 High Selectivity

Example:

```text
Total rows = 1,000,000
Distinct employee IDs = 1,000,000
```

Each employee ID identifies one row.

An index on `employee_id` is highly selective.

### 10.2 Low Selectivity

Example:

```text
Total rows = 1,000,000
Distinct status values = 3
```

Possible values:

- ACTIVE
- INACTIVE
- PENDING

An index on `status` may be less useful for queries returning a large percentage of the table.

### 10.3 Selectivity Calculation

A commonly used selectivity measure for an equality predicate is:

\[
\text{Selectivity} =
\frac{\text{Matching Rows}}{\text{Total Rows}}
\]

Example:

```text
Total rows = 1,000,000
Matching rows = 100

Selectivity = 100 / 1,000,000
            = 0.0001
            = 0.01%
```

A lower matching-row fraction means the predicate is more selective.

Some database documentation uses the reciprocal convention or defines selectivity differently. Always clarify the convention.

### 10.4 Selectivity Comparison

| Column | Example Distinct Values | Typical Selectivity |
|---|---:|---|
| employee_id | 1,000,000 | Very high |
| email | 900,000 | High |
| department_id | 20 | Low to moderate |
| status | 3 | Low |

**Interview point:** A low-selectivity index is not automatically useless. It may still help when combined with other columns in a composite index or when the query retrieves a small subset of values.

---

## 11. Index Cardinality

Cardinality describes the number of distinct values in a column or index.

Example:

| employee_id | department_id | status |
|---|---|---|
| 101 | 10 | ACTIVE |
| 102 | 10 | ACTIVE |
| 103 | 20 | INACTIVE |
| 104 | 10 | ACTIVE |
| 105 | 30 | PENDING |

Approximate cardinality:

| Column | Distinct Values |
|---|---:|
| employee_id | 5 |
| department_id | 3 |
| status | 3 |

In this example, `employee_id` has higher cardinality than `department_id` or `status`.

### 11.1 Cardinality vs Selectivity

| Cardinality | Selectivity |
|---|---|
| Number of distinct values. | Fraction of rows matching a predicate, under a stated convention. |
| Describes data uniqueness. | Describes filtering effectiveness. |
| Example: 100 distinct departments. | Example: 2% of rows match department 10. |

### 11.2 Why Cardinality Matters

The query optimizer uses cardinality estimates to determine:

- Whether an index is beneficial.
- Which index to use.
- Join order.
- Join strategy.
- Expected number of rows.
- Whether a table scan is cheaper.

**Important:** High cardinality does not guarantee a good index. Data distribution and the actual query predicates also matter.

---

## 12. Query Optimization

Query optimization is the process of improving SQL execution performance by reducing unnecessary data access, CPU usage, memory usage, and I/O.

The goal is to retrieve the required results efficiently without changing query semantics.

### 12.1 Use Appropriate Indexes

Without an index:

```sql
SELECT *
FROM employees
WHERE employee_id = 101;
```

The database may scan the complete table.

Create an index:

```sql
CREATE INDEX idx_employee_id
ON employees(employee_id);
```

If `employee_id` is already a primary key, a database normally creates a supporting unique index automatically. Do not create a duplicate index unnecessarily.

### 12.2 Avoid SELECT *

Instead of:

```sql
SELECT *
FROM employees;
```

Prefer:

```sql
SELECT employee_id, name, salary
FROM employees;
```

Benefits:

- Retrieves only required columns.
- Reduces data transfer.
- May enable covering-index access.
- Makes application dependencies clearer.

### 12.3 Use Index-Friendly Predicates

Less index-friendly:

```sql
SELECT *
FROM employees
WHERE YEAR(joining_date) = 2025;
```

Potentially more index-friendly:

```sql
SELECT *
FROM employees
WHERE joining_date >= '2025-01-01'
  AND joining_date < '2026-01-01';
```

The second query can use a conventional B-Tree index on `joining_date` more effectively.

### 12.4 Avoid Leading Wildcards When Possible

Potentially expensive:

```sql
SELECT *
FROM employees
WHERE name LIKE '%amit%';
```

A conventional B-Tree index usually cannot efficiently support this arbitrary substring search.

Possible solutions:

- Full-text indexing.
- Trigram indexes in PostgreSQL.
- Search engines such as Elasticsearch or OpenSearch.
- A different search requirement using prefix matching.

### 12.5 Use LIMIT and Pagination

Avoid retrieving an unnecessarily large result set.

```sql
SELECT employee_id, name
FROM employees
ORDER BY employee_id
LIMIT 100;
```

For large datasets, consider keyset pagination.

Example:

```sql
SELECT employee_id, name
FROM employees
WHERE employee_id > 1000
ORDER BY employee_id
LIMIT 100;
```

This can avoid the increasing cost of large OFFSET values when the ordering key is indexed and suitable for pagination.

### 12.6 Avoid Unnecessary DISTINCT

```sql
SELECT DISTINCT department_id
FROM employees;
```

`DISTINCT` may require sorting or hashing.

Use it only when duplicate elimination is required.

### 12.7 Optimize JOIN Conditions

Ensure join columns have compatible data types and appropriate indexes.

Example:

```sql
SELECT e.name, d.department_name
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

The database may benefit from indexes on the relevant join columns, depending on table size and execution plan.

### 12.8 Avoid N+1 Query Problems

A common application-level performance issue occurs when the application executes one query to retrieve parent records and then another query for each parent.

Example:

```text
1 query: Fetch 100 departments
100 queries: Fetch employees for each department

Total: 101 queries
```

Possible solutions:

- Fetch joins in JPA.
- Batch fetching.
- Explicit JOIN queries.
- DTO projections.
- Appropriate entity graph usage.

### 12.9 Use Proper Data Types

Avoid unnecessarily large or incompatible data types.

Examples:

- Use BIGINT only when the value range requires it.
- Use DECIMAL for financial data.
- Use DATE or TIMESTAMP for date/time values.
- Use compatible types for foreign keys and join columns.

Implicit conversions can prevent efficient index access in some database systems.

### 12.10 Maintain Statistics

Outdated statistics can lead to poor execution plans.

PostgreSQL:

```sql
ANALYZE employees;
```

MySQL:

```sql
ANALYZE TABLE employees;
```

### 12.11 Avoid Over-Indexing

Every additional index has a cost.

Indexes can increase:

- Disk usage.
- INSERT latency.
- UPDATE latency.
- DELETE latency.
- Maintenance overhead.
- Backup size.

Create indexes based on actual query patterns and execution-plan evidence.

### 12.12 Query Optimization Checklist

1. Identify the slow SQL statement.
2. Capture the execution plan.
3. Compare estimated and actual row counts.
4. Check table scans and index scans.
5. Inspect join operations.
6. Check sorting and aggregation.
7. Review indexes and composite index column order.
8. Avoid unnecessary columns and rows.
9. Check statistics.
10. Benchmark the revised query.
11. Test with production-like data volumes.
12. Monitor after deployment.

---

## 13. Slow Query Analysis

Slow query analysis is the process of identifying SQL statements that consume excessive time or resources.

It is an important part of production database performance engineering.

### 13.1 Common Causes of Slow Queries

- Missing indexes.
- Incorrect composite index order.
- Full table scans on large tables.
- Poor join conditions.
- Large result sets.
- Expensive sorting.
- Correlated subqueries.
- Outdated statistics.
- Lock contention.
- Deadlocks and transaction waits.
- N+1 queries.
- Inefficient pagination.
- Network latency.
- Disk I/O bottlenecks.
- Too many concurrent queries.

### 13.2 Slow Query Analysis Workflow

```text
        Application Performance Issue
                    |
                    v
          Identify Slow Endpoint
                    |
                    v
          Capture SQL Statements
                    |
                    v
          Find Slowest Query
                    |
                    v
             EXPLAIN ANALYZE
                    |
                    v
          Inspect Execution Plan
                    |
          +---------+---------+
          |                   |
          v                   v
     Missing Index       Poor Query Shape
          |                   |
          v                   v
      Add / Adjust        Rewrite Query
         Index                 |
          |                   |
          +---------+---------+
                    |
                    v
             Benchmark Query
                    |
                    v
          Validate Correctness
                    |
                    v
           Monitor in Production
```

### 13.3 MySQL Slow Query Log

MySQL provides a slow query log to capture statements that exceed a configured execution-time threshold.

Example configuration:

```sql
SET GLOBAL slow_query_log = 'ON';

SET GLOBAL long_query_time = 2;
```

This sets a threshold of two seconds for new statements, subject to MySQL's configuration and logging behavior.

Check configuration:

```sql
SHOW VARIABLES LIKE 'slow_query_log';

SHOW VARIABLES LIKE 'long_query_time';
```

For persistent production configuration, configure the appropriate settings in the MySQL configuration file or supported server configuration mechanism.

### 13.4 PostgreSQL Slow Query Analysis

PostgreSQL provides useful settings and extensions for query analysis.

Example:

```sql
SHOW log_min_duration_statement;
```

To log statements taking longer than one second, a suitable configuration is:

```text
log_min_duration_statement = 1000
```

`pg_stat_statements` is a commonly used extension for collecting aggregated query statistics.

Example:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Retrieve frequently expensive queries:

```sql
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

Availability and exact configuration depend on the PostgreSQL installation.

### 13.5 Example: Investigating a Slow Query

Original query:

```sql
SELECT *
FROM employees
WHERE department_id = 10
  AND salary > 50000;
```

Suppose:

```text
Total rows: 5,000,000
Matching rows: 250
Execution time: 4 seconds
```

Initial investigation:

1. Check whether an index exists on `department_id`.
2. Check whether salary filtering is selective.
3. Inspect the execution plan.
4. Compare estimated and actual rows.
5. Check whether the query performs a full table scan.
6. Test a composite index.

Candidate index:

```sql
CREATE INDEX idx_employee_department_salary
ON employees(department_id, salary);
```

Run again:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id = 10
  AND salary > 50000;
```

Compare:

- Execution time.
- Actual rows.
- Buffer reads.
- Index usage.
- Table lookups.
- Estimated versus actual rows.

**Important:** The index is only a candidate optimization. Validate it using actual data and query plans. A covering index or different index order may be more appropriate for a different workload.

### 13.6 Database Performance Monitoring Metrics

| Metric | Meaning |
|---|---|
| Query execution time | Time required to execute a query. |
| Query throughput | Number of queries executed per unit of time. |
| Rows examined | Number of rows inspected. |
| Rows returned | Number of rows returned. |
| Buffer cache hit ratio | How often requested pages are found in memory, subject to database-specific metric definitions. |
| Disk I/O | Physical data reads and writes. |
| Lock wait time | Time spent waiting for locks. |
| Active connections | Current database connections. |
| Transaction duration | Time a transaction remains open. |
| Deadlock count | Number of deadlocks detected. |

---

## 14. Database Locking

Locking is a concurrency-control mechanism used by relational databases to coordinate simultaneous access to shared data.

It helps prevent conflicting operations from corrupting data or violating transaction isolation.

### 14.1 Why Locking Is Required

Suppose two bank transactions attempt to update the same account balance.

Initial balance:

```text
10,000
```

Transaction A withdraws:

```text
2,000
```

Transaction B withdraws:

```text
3,000
```

Without appropriate concurrency control, both transactions could read the same initial balance and overwrite each other's updates.

This can result in a lost update.

Locking and other concurrency-control mechanisms help prevent such anomalies.

### 14.2 Types of Locks

**Shared Lock (S Lock)**

- Allows multiple transactions to read the same data.
- Prevents conflicting exclusive modifications while held.
- Exact behavior depends on isolation level and database engine.

**Exclusive Lock (X Lock)**

- Used for modifications.
- Prevents conflicting reads or writes according to the database's locking rules.

**Update Lock**

- Used in systems such as SQL Server to reduce certain conversion deadlocks when a transaction intends to update data.
- Not a universal SQL lock type across all databases.

### 14.3 Shared vs Exclusive Lock

| Shared Lock | Exclusive Lock |
|---|---|
| Primarily supports reading. | Supports modification. |
| Multiple compatible shared locks may coexist. | Conflicts with other incompatible locks. |
| Prevents conflicting modifications while held. | Prevents conflicting access based on lock compatibility rules. |
| Commonly represented as S. | Commonly represented as X. |

### 14.4 Row-Level Locking

A row-level lock protects a specific row.

Example in PostgreSQL and MySQL InnoDB:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 101;

COMMIT;
```

`FOR UPDATE` requests row locks for the selected rows, subject to database-specific locking behavior.

This is useful when a transaction needs to read and then safely modify the same records.

### 14.5 Table-Level Locking

A table-level lock protects a complete table or a large portion of its operations.

Example in MySQL:

```sql
LOCK TABLES employees WRITE;

UPDATE employees
SET salary = salary + 1000
WHERE department_id = 10;

UNLOCK TABLES;
```

Table locking can restrict concurrency and should be used carefully.

Table-locking behavior varies significantly between database systems and storage engines.

### 14.6 Optimistic vs Pessimistic Locking

**Pessimistic Locking**

Assumes that conflicts are likely and locks records before modifying them.

Example:

```sql
SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;
```

Useful when:

- Concurrent updates are frequent.
- Conflicting changes must be serialized.
- A transaction must read and then update the same record safely.

**Optimistic Locking**

Assumes conflicts are relatively uncommon and detects them when updating.

A common approach uses a version column.

Table:

```sql
CREATE TABLE products (
    product_id BIGINT PRIMARY KEY,
    product_name VARCHAR(100),
    price DECIMAL(12, 2),
    version BIGINT NOT NULL DEFAULT 0
);
```

Update:

```sql
UPDATE products
SET
    price = 1500,
    version = version + 1
WHERE product_id = 101
  AND version = 5;
```

If one row is updated, the expected version was current.

If zero rows are updated, another transaction may have modified the record or the record may no longer exist.

The application should detect the conflict and decide whether to retry or return a conflict response.

### 14.7 Optimistic vs Pessimistic Locking

| Optimistic Locking | Pessimistic Locking |
|---|---|
| Detects conflicts during update. | Prevents conflicting operations using locks. |
| Often uses a version column. | Uses database locks. |
| Suitable for relatively low-conflict workloads. | Suitable for high-conflict or carefully serialized workloads. |
| Can require retry handling. | Can cause lock waits and deadlocks. |
| Does not require holding a database lock during the entire application-level read period. | Holds locks during the relevant database transaction. |

### 14.8 Spring Boot JPA Locking

Optimistic locking:

```java
@Entity
public class Product {

    @Id
    private Long productId;

    private BigDecimal price;

    @Version
    private Long version;
}
```

Hibernate uses the version field to detect conflicting updates.

A stale update can result in an optimistic locking exception, such as `OptimisticLockException` or a Spring-translated exception.

Pessimistic locking:

```java
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT p
        FROM Product p
        WHERE p.productId = :id
    """)
    Optional<Product> findByIdForUpdate(
        @Param("id") Long id
    );
}
```

Service:

```java
@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void updatePrice(Long id, BigDecimal price) {

        Product product = repository.findByIdForUpdate(id)
            .orElseThrow();

        product.setPrice(price);
    }
}
```

The transaction boundary is important because the database lock must remain effective while the protected operation is performed.

---

## 15. Deadlocks

A deadlock occurs when two or more transactions wait indefinitely for locks held by one another, creating a circular dependency.

Most relational databases detect deadlocks and abort one of the participating transactions so the others can continue.

### 15.1 Deadlock Example

Suppose two accounts exist:

```text
Account A
Account B
```

Transaction T1:

1. Locks Account A.
2. Attempts to lock Account B.

Transaction T2:

1. Locks Account B.
2. Attempts to lock Account A.

Both transactions are waiting for each other.

```text
        Transaction T1
              |
              | Holds lock on A
              v
        Account A
              |
              | Requested by T2
              |
              v
        Transaction T2
              |
              | Holds lock on B
              v
        Account B
              |
              | Requested by T1
              |
              +--------------------+
                                   |
                                   v
                           Deadlock Cycle
```

### 15.2 SQL Example

Transaction T1:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 1;

-- Later
UPDATE accounts
SET balance = balance + 100
WHERE account_id = 2;

COMMIT;
```

Transaction T2:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 200
WHERE account_id = 2;

-- Later
UPDATE accounts
SET balance = balance + 200
WHERE account_id = 1;

COMMIT;
```

If both transactions acquire the first lock before requesting the second, they can create a deadlock.

### 15.3 Necessary Conditions for Deadlock

Four classic conditions are associated with deadlock:

**1. Mutual Exclusion**

A resource can be held by one transaction in an incompatible lock mode.

**2. Hold and Wait**

A transaction holds one resource while waiting for another.

**3. No Preemption**

A resource cannot simply be taken away from the transaction holding it.

**4. Circular Wait**

Transactions form a circular chain of dependencies.

When these conditions coexist, deadlock becomes possible.

### 15.4 How Databases Handle Deadlocks

Databases commonly use deadlock detection mechanisms.

A simplified process:

1. Transactions request locks.
2. The lock manager tracks waiting transactions.
3. A wait-for graph represents dependencies.
4. The database detects a cycle.
5. It chooses a transaction as the victim.
6. The victim transaction is rolled back.
7. Other transactions can continue.

The exact victim-selection policy varies by database.

### 15.5 How to Prevent Deadlocks

**1. Acquire locks in a consistent order**

Always update accounts in ascending account ID order.

For example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE account_id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE account_id = 2;

COMMIT;
```

Other transactions should follow the same order.

**2. Keep transactions short**

Avoid holding database locks longer than necessary.

**3. Avoid unnecessary queries inside transactions**

Do not call external services while holding database locks.

**4. Create appropriate indexes**

Indexes can reduce the number of rows and duration of some locking operations.

However, indexes do not eliminate all deadlocks, and query plans can affect lock acquisition patterns.

**5. Update rows in a consistent order**

For batch updates, process records in a deterministic order.

**6. Use appropriate isolation levels**

Choose an isolation level that meets consistency requirements without introducing unnecessary contention.

**7. Implement retry handling**

A deadlock victim may be retried when the operation is safe to retry.

### 15.6 Deadlock vs Lock Timeout

| Deadlock | Lock Timeout |
|---|---|
| Circular dependency between transactions. | A transaction waits longer than an allowed duration. |
| Database detects a cycle. | Database or application timeout is reached. |
| One transaction is typically selected as the victim. | Waiting statement or transaction fails according to database behavior. |
| Often resolved by changing lock order or transaction design. | Often addressed through shorter transactions, better concurrency, or timeout configuration. |

### 15.7 Deadlock Handling in Spring Boot

A Spring application may receive translated exceptions when a database reports a deadlock.

Example:

```java
@Service
public class AccountService {

    private final AccountRepository repository;

    public AccountService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void transfer(
            Long sourceId,
            Long destinationId,
            BigDecimal amount) {

        Account source = repository.findById(sourceId)
            .orElseThrow();

        Account destination = repository.findById(destinationId)
            .orElseThrow();

        source.setBalance(
            source.getBalance().subtract(amount)
        );

        destination.setBalance(
            destination.getBalance().add(amount)
        );
    }
}
```

In production, this implementation should also address:

- Locking or concurrency control.
- Consistent account lock ordering.
- Sufficient balance validation.
- Transaction isolation.
- Deadlock detection and safe retries.
- Idempotency where requests can be repeated.

**Important:** Retry the complete transaction, not merely the failed SQL statement, because the database may have rolled back the transaction.

A retry should be bounded and should use backoff. It must not repeat non-idempotent external side effects.

---

## 16. Advanced SQL Performance: Practical Enterprise Scenario

Consider a telecom governance application that manages:

- Thousands of network devices.
- Millions of operational metrics.
- Compliance controls.
- Device health records.
- Audit events.
- Dashboard reports.

Suppose the dashboard executes:

```sql
SELECT *
FROM device_metrics
WHERE device_id = 1001
  AND metric_timestamp >= '2026-12-01'
ORDER BY metric_timestamp DESC
LIMIT 100;
```

### 16.1 Identify the Query Pattern

The query:

- Filters by `device_id`.
- Filters by timestamp range.
- Sorts by timestamp.
- Returns a limited number of rows.

### 16.2 Candidate Composite Index

```sql
CREATE INDEX idx_device_metrics_device_timestamp
ON device_metrics(device_id, metric_timestamp);
```

This index is a natural candidate because it follows the equality filter with the range and ordering column.

### 16.3 Inspect the Execution Plan

```sql
EXPLAIN ANALYZE
SELECT *
FROM device_metrics
WHERE device_id = 1001
  AND metric_timestamp >= '2026-12-01'
ORDER BY metric_timestamp DESC
LIMIT 100;
```

### 16.4 Evaluate

Check:

- Whether the composite index is used.
- Whether the database performs an avoidable sort.
- How many rows are scanned.
- How many rows are returned.
- Whether the query performs expensive table lookups.
- Whether the result is limited early.
- Whether actual execution time meets the service-level objective.

### 16.5 Further Improvements

- Select only required columns instead of `SELECT *`.
- Consider a covering index if the selected columns are small and frequently requested.
- Use partitioning for very large time-series datasets when appropriate.
- Archive old metric records.
- Use pagination for historical data.
- Cache frequently accessed dashboard summaries.
- Precompute expensive aggregates when justified.
- Monitor query execution time and lock waits.

**Architectural point:** For high-volume operational metrics, database indexing should be combined with retention policies, partitioning, caching, asynchronous aggregation, and observability.

---

## 17. Important Advanced SQL Interview Questions

### Q1. What happens internally when an SQL query executes?

The database parses the SQL, validates it, rewrites it where appropriate, optimizes possible execution strategies, generates an execution plan, executes the plan, and returns the result.

### Q2. What is a query optimizer?

A query optimizer selects an efficient execution plan based on statistics, available indexes, estimated costs, and query structure.

### Q3. What is an execution plan?

An execution plan describes how the database intends to retrieve and process data for a SQL statement.

### Q4. What is the difference between EXPLAIN and EXPLAIN ANALYZE?

EXPLAIN displays the planned execution strategy. EXPLAIN ANALYZE executes the query and reports actual runtime information along with the plan.

### Q5. Why does a database perform a table scan even when an index exists?

Possible reasons include low selectivity, a small table, outdated statistics, a query returning many rows, or a predicate that does not match the index structure.

### Q6. What is the difference between clustered and non-clustered indexes?

A clustered index organizes table rows according to its key in systems such as SQL Server. A non-clustered index is a separate structure containing key values and row locators.

### Q7. What is a B-Tree index?

A B-Tree index is a balanced tree structure that supports efficient equality searches, range queries, and ordered retrieval.

### Q8. What is a composite index?

A composite index is an index built on multiple columns. Its column order matters because the index is organized according to the specified key sequence.

### Q9. What is the leftmost prefix principle?

A composite B-Tree index can generally support lookups using its leading column or a leading sequence of columns. Queries that skip the leading column may not benefit from it for direct lookup.

### Q10. What is a covering index?

A covering index contains all columns required by a query, potentially allowing the database to answer the query without accessing the base table.

### Q11. What is a partial index?

A partial index contains only rows satisfying a specified condition. It can reduce index size and improve performance for queries targeting that subset.

### Q12. What is index selectivity?

Selectivity describes the fraction of rows matching a predicate. A highly selective predicate returns a relatively small percentage of the table.

### Q13. What is index cardinality?

Cardinality describes the number of distinct values in a column or index.

### Q14. Why should we not create indexes on every column?

Indexes consume storage and add overhead to INSERT, UPDATE, and DELETE operations. Unnecessary indexes can also increase maintenance and reduce write performance.

### Q15. How do you analyze a slow query in production?

Identify the slow SQL statement, capture its execution plan, compare estimated and actual rows, inspect scans and joins, check indexes and statistics, optimize the query, benchmark it, and monitor the result.

### Q16. What is locking?

Locking is a concurrency-control mechanism that coordinates simultaneous database operations and protects data consistency.

### Q17. What is the difference between optimistic and pessimistic locking?

Optimistic locking detects conflicting updates, often through a version column. Pessimistic locking acquires database locks to prevent conflicting modifications while the transaction is active.

### Q18. What is a deadlock?

A deadlock occurs when transactions wait for resources held by one another, forming a circular dependency.

### Q19. How do you prevent deadlocks?

Use consistent lock ordering, keep transactions short, avoid unnecessary queries inside transactions, use suitable indexes, and implement safe bounded retry handling.

### Q20. Can an index reduce UPDATE performance?

Yes. When indexed columns are modified, the database may need to update the corresponding index entries. Additional indexes also increase insert and delete overhead.

### Q21. Is an index always faster than a table scan?

No. A table scan can be more efficient when the query needs a large percentage of the table or when the table is small.

### Q22. What is the difference between a lock and a deadlock?

A lock is a normal concurrency-control mechanism. A deadlock is a situation where transactions form a circular dependency while waiting for locks.

---

## 18. Quick Revision Cheat Sheet

| Topic | Key Concept |
|---|---|
| Query Execution Lifecycle | Parsing, validation, rewriting, optimization, planning, execution. |
| Query Optimizer | Selects an efficient execution strategy. |
| Cost-Based Optimization | Uses statistics and cost estimates. |
| Execution Plan | Describes how a query will be executed. |
| EXPLAIN | Displays the execution plan. |
| EXPLAIN ANALYZE | Executes the query and reports actual runtime details. |
| Table Scan | Reads table data to find matching rows. |
| Index Scan | Uses an index to locate matching rows. |
| Clustered Index | Organizes table rows according to the index key in supporting systems. |
| Non-Clustered Index | Separate index containing keys and row locators. |
| B-Tree | Balanced tree index structure. |
| Composite Index | Index built on multiple columns. |
| Leftmost Prefix | Leading columns of a composite index are important for lookup. |
| Covering Index | Contains all columns needed by a query. |
| Partial Index | Indexes only rows matching a condition. |
| Selectivity | Fraction of rows matching a predicate. |
| Cardinality | Number of distinct values. |
| Query Optimization | Reduces unnecessary data access and processing. |
| Slow Query Log | Records queries exceeding configured thresholds. |
| Locking | Coordinates concurrent database access. |
| Shared Lock | Allows compatible reads. |
| Exclusive Lock | Protects modifications. |
| Optimistic Locking | Detects conflicts during updates. |
| Pessimistic Locking | Acquires locks before conflicting operations. |
| Deadlock | Circular dependency between transactions. |
| Deadlock Prevention | Consistent lock ordering and short transactions. |
| Lock Timeout | Failure caused by exceeding a lock-wait threshold. |

## 19. SDE-2 Interview Preparation Checklist

- [ ] Explain the complete SQL query execution lifecycle.
- [ ] Understand query parsing, rewriting, optimization, and execution.
- [ ] Explain cost-based optimization and database statistics.
- [ ] Read and interpret EXPLAIN and EXPLAIN ANALYZE output.
- [ ] Identify table scans, index scans, and index-only scans.
- [ ] Understand clustered and non-clustered index differences across database engines.
- [ ] Explain B-Tree indexing and its complexity.
- [ ] Design composite indexes based on actual query patterns.
- [ ] Understand the leftmost prefix principle.
- [ ] Explain covering and partial indexes.
- [ ] Differentiate selectivity and cardinality.
- [ ] Optimize WHERE, JOIN, ORDER BY, and pagination queries.
- [ ] Analyze slow query logs.
- [ ] Compare estimated rows with actual rows.
- [ ] Understand shared, exclusive, row-level, and table-level locks.
- [ ] Implement optimistic locking using JPA `@Version`.
- [ ] Implement pessimistic locking using `FOR UPDATE` or JPA lock modes.
- [ ] Explain deadlock scenarios and the four necessary conditions.
- [ ] Understand database deadlock detection and victim rollback.
- [ ] Implement safe retry handling for deadlock failures.
- [ ] Explain how indexes affect both read and write performance.
- [ ] Practice analyzing queries using MySQL or PostgreSQL.

**Final takeaway:** Advanced SQL is not just about writing correct queries. An SDE-2 developer should understand how the database executes those queries, how indexes influence execution plans, how to diagnose production performance issues, and how locking and deadlock handling protect data consistency under concurrent workloads.

# 6.3 Transaction and Concurrency

## 1. Introduction to Database Transactions

A **database transaction** is a logical unit of work containing one or more database operations that must be executed as a single unit.

A transaction either:
- Completes successfully, and all its changes are committed.
- Fails, and its changes are rolled back.

### Example: Bank Transfer

Suppose ₹5,000 is transferred from Account A to Account B.

The transaction contains two operations:

1. Deduct ₹5,000 from Account A.
2. Add ₹5,000 to Account B.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 5000
WHERE account_id = 102;

COMMIT;
```

If the second operation fails, the first operation must also be rolled back.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 5000
WHERE account_id = 101;

-- If an error occurs:
ROLLBACK;
```

Without transactions, money could be deducted from one account without being credited to another.

### Transaction Lifecycle

```text
       BEGIN
          |
          v
    Execute SQL
          |
          v
   All operations
      successful?
       /       \
     Yes        No
      |          |
      v          v
   COMMIT     ROLLBACK
      |          |
      v          v
   Changes    Changes
   persisted  discarded
```

---

## 2. ACID Properties

ACID represents the four fundamental properties of database transactions:

- Atomicity
- Consistency
- Isolation
- Durability

These properties help maintain data correctness, especially when multiple users access the database simultaneously.

### 2.1 Atomicity

**Atomicity means all operations within a transaction succeed together or fail together.**

There is no partial transaction.

Example:

A bank transfer contains:
- Debit Account A.
- Credit Account B.

If the credit operation fails, the debit operation must be rolled back.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE account_id = 101;

UPDATE accounts
SET balance = balance + 1000
WHERE account_id = 102;

COMMIT;
```

If an error occurs before the commit, the transaction is rolled back.

**How is atomicity achieved?**

Databases use transaction management and recovery mechanisms, including transaction logs, to undo or recover incomplete transactions.

### 2.2 Consistency

**Consistency means a transaction must move the database from one valid state to another valid state.**

All defined constraints and business rules must remain satisfied.

Example:

Suppose an account balance cannot be negative.

```sql
CREATE TABLE accounts (
    account_id BIGINT PRIMARY KEY,
    balance DECIMAL(12, 2) NOT NULL,
    CONSTRAINT chk_balance CHECK (balance >= 0)
);
```

The following operation must not violate the constraint:

```sql
UPDATE accounts
SET balance = balance - 10000
WHERE account_id = 101;
```

If the resulting balance is negative, the database rejects the operation.

Consistency can be maintained through:
- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- Check constraints.
- NOT NULL constraints.
- Application-level business rules.
- Transaction boundaries.

**Important:** The database enforces database constraints, while application code must also enforce business rules that cannot be represented by database constraints alone.

### 2.3 Isolation

**Isolation means concurrent transactions should not interfere with each other in ways that violate the selected isolation guarantees.**

Example:

Two users attempt to update the same account balance simultaneously.

Without proper concurrency control, one transaction might overwrite another transaction's changes.

Isolation is achieved through mechanisms such as:
- Locking.
- MVCC.
- Transaction isolation levels.
- Concurrency control protocols.

Isolation levels determine which concurrency anomalies are permitted.

### 2.4 Durability

**Durability means that once a transaction is successfully committed, its changes survive a database crash or restart, subject to the database's configured durability guarantees.**

Example:

A payment transaction is committed successfully.

Even if the database server crashes immediately afterward, the committed payment should be recoverable after restart.

Databases use:
- Transaction logs.
- Write-ahead logging (WAL).
- Persistent storage.
- Recovery mechanisms.
- Replication and backups for additional protection against certain failures.

**Important:** A successful local database commit does not automatically guarantee that every replica or remote system has received the change. That depends on replication and durability configuration.

### ACID Summary

| Property | Meaning | Example |
|---|---|---|
| Atomicity | All or nothing | Debit and credit both succeed |
| Consistency | Valid state to valid state | Balance cannot become negative |
| Isolation | Concurrent transactions are controlled | Two users update the same account safely |
| Durability | Committed data survives recovery | Payment remains after restart |

---

## 3. Transaction Isolation Levels

When multiple transactions execute simultaneously, their operations may overlap.

Isolation levels control how much one transaction can observe changes made by another transaction.

The SQL standard defines four commonly discussed isolation levels:

1. Read Uncommitted
2. Read Committed
3. Repeatable Read
4. Serializable

Higher isolation generally provides stronger protection against concurrency anomalies, but can reduce concurrency or increase contention.

### 3.1 Read Uncommitted

Read Uncommitted is the weakest standard isolation level.

A transaction may read changes made by another transaction even before those changes are committed.

This can cause dirty reads.

Example:

Transaction T1:

```sql
BEGIN;

UPDATE accounts
SET balance = 5000
WHERE account_id = 101;

-- Do not commit yet.
```

Transaction T2:

```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

SELECT balance
FROM accounts
WHERE account_id = 101;
```

T2 might read the uncommitted balance of 5000.

Now suppose T1 rolls back.

```sql
ROLLBACK;
```

The value read by T2 was never permanently committed.

This is called a dirty read.

**Use case:** Rarely suitable for business-critical transactions. Some databases do not provide true dirty reads even when this isolation level is requested.

### 3.2 Read Committed

Read Committed ensures that a transaction reads only committed data.

It prevents dirty reads.

However, if the same query executes twice within one transaction, the result may change because another transaction committed an update between the two reads.

This is called a non-repeatable read.

Example:

Transaction T1:

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE account_id = 101;

-- Suppose balance = 5000.
```

Transaction T2:

```sql
BEGIN;

UPDATE accounts
SET balance = 7000
WHERE account_id = 101;

COMMIT;
```

Transaction T1 executes the same query again:

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;

-- Result may now be 7000.

COMMIT;
```

T1 observed two different values within the same transaction.

**Use case:** Common default isolation level in PostgreSQL and Oracle. It is also commonly used in SQL Server when read-committed snapshot behavior is enabled or when using its locking-based Read Committed mode.

### 3.3 Repeatable Read

Repeatable Read guarantees that if a transaction reads a row, subsequent reads of that row within the transaction return the same value, according to the database's isolation implementation.

It prevents:
- Dirty reads.
- Non-repeatable reads.

However, phantom behavior depends on the database implementation.

Example:

Transaction T1:

```sql
BEGIN;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT *
FROM employees
WHERE department = 'Engineering';
```

Transaction T2:

```sql
BEGIN;

INSERT INTO employees (employee_id, name, department)
VALUES (501, 'Rahul', 'Engineering');

COMMIT;
```

Transaction T1 executes the query again.

Depending on the database and its implementation, the newly inserted row may or may not be visible.

**Important database differences:**
- MySQL InnoDB uses MVCC and next-key locking in relevant situations. Its Repeatable Read implementation provides strong protection against many phantom scenarios.
- PostgreSQL Repeatable Read uses snapshot isolation. A transaction generally continues to see its original snapshot, so newly committed rows from other transactions are not visible to its subsequent reads.
- SQL Server's Repeatable Read uses locking and does not prevent all phantom inserts. Serializable is required for stronger range protection.

### 3.4 Serializable

Serializable is the strongest standard isolation level.

It aims to make concurrent transactions behave as if they executed one after another in some serial order.

It prevents:
- Dirty reads.
- Non-repeatable reads.
- Phantom reads.
- Other serialization anomalies, including certain write-skew scenarios.

Example:

Transaction T1:

```sql
BEGIN;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT COUNT(*)
FROM employees
WHERE department = 'Engineering';
```

Transaction T2 attempts to insert another Engineering employee.

Depending on the database implementation, T2 may wait, be blocked, or be aborted with a serialization error.

The database ensures that the resulting execution is equivalent to a valid serial execution.

**Trade-off:**
- Stronger consistency.
- More locking or transaction conflicts, depending on implementation.
- Higher chance of blocking, retries, or transaction aborts.
- Potentially lower throughput.

**Use case:** Critical business operations where concurrent changes must preserve complex invariants.

### Isolation Level Comparison

| Isolation level | Dirty reads | Non-repeatable reads | Phantom reads |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Implementation-dependent |
| Serializable | Prevented | Prevented | Prevented |

This table summarizes the traditional SQL standard model. Actual behavior varies by database engine and implementation.

---

## 4. Common Concurrency Problems

Concurrency problems occur when multiple transactions access or modify the same data simultaneously.

### 4.1 Dirty Read

A dirty read occurs when one transaction reads data written by another transaction that has not yet committed.

Example:

Initial balance = 1000.

Transaction T1:

```sql
BEGIN;

UPDATE accounts
SET balance = 500
WHERE account_id = 101;

-- Not committed.
```

Transaction T2:

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;

-- Reads 500.
```

Transaction T1:

```sql
ROLLBACK;
```

The actual balance returns to 1000.

But T2 already read an uncommitted value of 500.

**Problem:** T2 used data that was later rolled back.

**Prevention:** Use Read Committed or a stronger isolation level.

### 4.2 Non-Repeatable Read

A non-repeatable read occurs when the same transaction reads the same row twice and gets different values because another transaction committed an update between the reads.

Example:

Initial balance = 1000.

Transaction T1:

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE account_id = 101;

-- 1000
```

Transaction T2:

```sql
BEGIN;

UPDATE accounts
SET balance = 1500
WHERE account_id = 101;

COMMIT;
```

Transaction T1:

```sql
SELECT balance
FROM accounts
WHERE account_id = 101;

-- 1500

COMMIT;
```

**Problem:** The same row returned different values within one transaction.

**Prevention:** Repeatable Read or Serializable.

### 4.3 Phantom Read

A phantom read occurs when a transaction repeats a query that searches for a set of rows and finds a different set because another transaction inserted or deleted matching rows.

Example:

Transaction T1:

```sql
BEGIN;

SELECT *
FROM employees
WHERE salary > 50000;

-- Returns 10 rows.
```

Transaction T2:

```sql
BEGIN;

INSERT INTO employees (employee_id, name, salary)
VALUES (601, 'Amit', 70000);

COMMIT;
```

Transaction T1:

```sql
SELECT *
FROM employees
WHERE salary > 50000;

-- May now return 11 rows.

COMMIT;
```

The newly matching row is called a phantom row.

**Difference between non-repeatable and phantom reads:**

- Non-repeatable read: An existing row changes.
- Phantom read: The set of rows matching a query changes.

**Prevention:** Serializable isolation or database-specific range-locking mechanisms. Snapshot-based implementations can prevent visibility of phantoms within a transaction without necessarily using range locks.

### 4.4 Lost Update

A lost update occurs when two transactions read the same initial value, calculate new values independently, and one update overwrites the other.

Example:

Initial balance = 1000.

Transaction T1:

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE account_id = 101;

-- Reads 1000.
```

Transaction T2:

```sql
BEGIN;

SELECT balance
FROM accounts
WHERE account_id = 101;

-- Also reads 1000.
```

T1 calculates 1000 + 500 = 1500.

T2 calculates 1000 + 300 = 1300.

Transaction T1:

```sql
UPDATE accounts
SET balance = 1500
WHERE account_id = 101;

COMMIT;
```

Transaction T2:

```sql
UPDATE accounts
SET balance = 1300
WHERE account_id = 101;

COMMIT;
```

Final balance = 1300.

The update from T1 was overwritten.

Expected balance = 1800.

**Solutions:**

1. Atomic SQL updates.
2. Optimistic locking.
3. Pessimistic locking.
4. Suitable transaction isolation and conflict detection.

Prefer an atomic update when the operation can be expressed directly in SQL:

```sql
UPDATE accounts
SET balance = balance + 500
WHERE account_id = 101;
```

This avoids the application-side read-modify-write pattern.

### Concurrency Problems Summary

| Problem | Meaning | Common protection |
|---|---|---|
| Dirty read | Reads uncommitted data | Read Committed or stronger |
| Non-repeatable read | Same row returns different values | Repeatable Read or stronger |
| Phantom read | Matching row set changes | Serializable or range protection |
| Lost update | One update overwrites another | Atomic update, locking, versioning |

---

## 5. Multi-Version Concurrency Control (MVCC)

**MVCC stands for Multi-Version Concurrency Control.**

It is a database concurrency-control technique that maintains multiple versions of rows so readers and writers can work with less blocking.

Instead of requiring every reader to wait for a writer, the database can provide readers with an appropriate committed version of the data.

### 5.1 How MVCC Works

Suppose an account has the following balance:

```text
Account ID: 101
Balance: 1000
```

Transaction T1 begins and reads the account.

Transaction T2 updates the balance to 1500 and commits.

Conceptually, the database maintains versions:

```text
Version 1:
Balance = 1000

Version 2:
Balance = 1500
```

T1 may continue reading the version visible to its transaction snapshot, while new transactions can see the committed version of 1500.

The exact version visibility rules depend on the database and isolation level.

### 5.2 MVCC Architecture

```text
             Transaction T1
                   |
                   v
             Read Account
                   |
                   v
           Visible Row Version
              Balance = 1000


             Transaction T2
                   |
                   v
             Update Account
                   |
                   v
           Create New Version
              Balance = 1500
                   |
                   v
                 COMMIT


      T1 can continue reading its
      visible version, while newer
      transactions can see 1500.
```

### 5.3 Important MVCC Concepts

**Snapshot**

A snapshot represents the database state visible to a transaction at a particular point or according to a database-specific visibility rule.

**Row Versions**

The database maintains information that allows it to determine which version of a row is visible to a transaction.

**Transaction ID**

Some databases use transaction identifiers to determine whether a row version was created or modified by a transaction visible to the current snapshot.

**Version Cleanup**

Old row versions cannot be removed until they are no longer required by active transactions.

For example:
- PostgreSQL uses VACUUM to reclaim space occupied by obsolete row versions.
- MySQL InnoDB uses undo logs and purge processing to clean up old versions when they are no longer needed.

### 5.4 MVCC Advantages

- Readers generally do not block writers.
- Writers generally do not block ordinary snapshot readers.
- Better concurrency for read-heavy applications.
- Consistent reads.
- Reduced read/write contention.

### 5.5 MVCC Disadvantages

- Additional storage for old row versions.
- Cleanup overhead.
- Long-running transactions can prevent old versions from being removed.
- Version management consumes database resources.
- Conflicts can still occur between concurrent writers.

**Important:** MVCC does not eliminate locking. Databases still use locks for write operations, constraints, explicit locking, and other concurrency-control requirements.

### 5.6 MVCC in PostgreSQL and MySQL

| Feature | PostgreSQL | MySQL InnoDB |
|---|---|---|
| MVCC mechanism | Tuple versions | Undo-log-based row versions |
| Version cleanup | VACUUM | Purge process |
| Snapshot reads | Supported | Supported |
| Row-level locking | Supported | Supported |
| Long transactions | Can delay vacuum cleanup | Can delay purge of old versions |

---

## 6. Row-Level Locking

Row-level locking locks specific rows rather than the entire table.

It allows multiple transactions to modify different rows of the same table concurrently.

### Example

Suppose two users update different bank accounts.

Transaction T1:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;

COMMIT;
```

Transaction T2:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 102
FOR UPDATE;

UPDATE accounts
SET balance = balance - 300
WHERE account_id = 102;

COMMIT;
```

Because the transactions access different rows, they can generally proceed concurrently.

If both transactions attempt to lock the same row for update, one may have to wait.

### Important Points

- Locks are generally held until transaction completion.
- A conflicting update may wait for the existing lock to be released.
- Lock behavior depends on the database engine.
- Indexes can help databases locate rows efficiently, but the exact locking behavior also depends on the query and execution plan.
- Long-running transactions can cause lock contention.

**Note:** `SELECT ... FOR UPDATE` is supported by PostgreSQL and MySQL InnoDB. Syntax and behavior differ across database engines.

---

## 7. Table-Level Locking

Table-level locking locks an entire table or applies a lock mode that conflicts with operations on the table.

This can prevent or restrict concurrent operations on otherwise unrelated rows.

### Example

PostgreSQL:

```sql
BEGIN;

LOCK TABLE employees
IN ACCESS EXCLUSIVE MODE;

UPDATE employees
SET salary = salary * 1.05;

COMMIT;
```

The `ACCESS EXCLUSIVE` lock conflicts with ordinary reads and writes on the table.

### When Table-Level Locking Is Useful

- Large bulk operations.
- Schema changes.
- Maintenance operations.
- Operations requiring broad coordination.

### Disadvantages

- Reduces concurrency.
- Can block unrelated operations.
- May increase request latency.
- Can create application-level bottlenecks.

### Row-Level vs Table-Level Locking

| Feature | Row-level locking | Table-level locking |
|---|---|---|
| Lock scope | Specific rows | Entire table or table-level resource |
| Concurrency | Generally higher | Generally lower |
| Blocking | Conflicting row operations | Potentially many table operations |
| Use case | Account updates | Maintenance or bulk operations |
| Overhead | Can require more lock management | Often fewer individual locks |

**Important:** Databases may use different lock modes and can escalate or acquire additional locks. Do not assume every database uses only one locking granularity.

---

## 8. Optimistic Locking

Optimistic locking assumes that transaction conflicts are relatively uncommon.

Instead of locking a row before modifying it, the application checks whether the row has changed since it was read.

A common implementation uses a version column.

### 8.1 How Optimistic Locking Works

Suppose an account row contains:

```text
account_id = 101
balance = 1000
version = 1
```

Transaction T1 reads version 1.

Transaction T2 also reads version 1.

T1 updates the row and increments the version:

```sql
UPDATE accounts
SET balance = 1500,
    version = version + 1
WHERE account_id = 101
  AND version = 1;
```

One row is updated successfully.

The database now contains:

```text
account_id = 101
balance = 1500
version = 2
```

T2 attempts its update using the old version:

```sql
UPDATE accounts
SET balance = 1300,
    version = version + 1
WHERE account_id = 101
  AND version = 1;
```

Zero rows are updated because the current version is 2.

T2 detects that another transaction modified the row.

It must reload the latest value and retry or return a conflict to the caller.

### 8.2 Optimistic Locking in Spring Boot and JPA

JPA provides the `@Version` annotation.

Entity:

```java
@Entity
@Table(name = "accounts")
public class Account {

    @Id
    private Long accountId;

    private BigDecimal balance;

    @Version
    private Long version;

    // Getters and setters
}
```

Service:

```java
@Service
public class AccountService {

    private final AccountRepository repository;

    public AccountService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void updateBalance(
            Long accountId,
            BigDecimal newBalance) {

        Account account = repository.findById(accountId)
                .orElseThrow(() ->
                    new IllegalArgumentException("Account not found"));

        account.setBalance(newBalance);

        // JPA detects the change and checks the version
        // during flush or transaction commit.
    }
}
```

Spring Data JPA and Hibernate manage the version check during the update.

If another transaction has already updated the row, an optimistic locking exception can occur.

Typical exception:

```java
jakarta.persistence.OptimisticLockException
```

With Spring's persistence exception translation, applications may encounter:

```java
org.springframework.orm.ObjectOptimisticLockingFailureException
```

The exact exception depends on the persistence provider and execution path.

### 8.3 Handling Optimistic Locking Conflicts

Possible strategies:

1. Return HTTP 409 Conflict to the client.
2. Ask the user to reload the latest data.
3. Retry the operation with the latest version when safe.
4. Apply a business-specific merge strategy.

Example:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ObjectOptimisticLockingFailureException.class
    )
    public ResponseEntity<String> handleOptimisticLocking(
            ObjectOptimisticLockingFailureException ex) {

        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body("Record was modified by another user. Please refresh.");
    }
}
```

### 8.4 Advantages

- No long-running lock is required for ordinary reads.
- Good performance when conflicts are rare.
- Supports high read concurrency.
- Useful for web applications and user-editable records.

### 8.5 Disadvantages

- Updates can fail during high contention.
- Retry logic may be required.
- Clients may need to reload data.
- Not ideal when the same records are frequently modified concurrently.

**Use case:** Employee profile updates, configuration management, product details, and enterprise governance records.

---

## 9. Pessimistic Locking

Pessimistic locking assumes that concurrent modification conflicts are likely.

The transaction acquires a lock before modifying the data.

Other conflicting transactions must wait until the lock is released or the operation fails due to a timeout or deadlock.

### 9.1 How Pessimistic Locking Works

Transaction T1:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE accounts
SET balance = balance - 500
WHERE account_id = 101;

COMMIT;
```

Transaction T2:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE account_id = 101
FOR UPDATE;

-- May wait until T1 commits or rolls back.

COMMIT;
```

The first transaction obtains a row lock. The second transaction cannot acquire the conflicting lock until the first transaction releases it.

### 9.2 Pessimistic Locking in Spring Data JPA

Repository:

```java
@Repository
public interface AccountRepository
        extends JpaRepository<Account, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT a
        FROM Account a
        WHERE a.accountId = :accountId
    """)
    Optional<Account> findByIdForUpdate(
            @Param("accountId") Long accountId
    );
}
```

Service:

```java
@Service
public class AccountService {

    private final AccountRepository repository;

    public AccountService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void debit(Long accountId, BigDecimal amount) {

        Account account = repository.findByIdForUpdate(accountId)
                .orElseThrow(() ->
                    new IllegalArgumentException("Account not found"));

        if (account.getBalance().compareTo(amount) < 0) {
            throw new IllegalArgumentException("Insufficient balance");
        }

        account.setBalance(account.getBalance().subtract(amount));
    }
}
```

The database lock is generally held until the transaction completes.

### 9.3 Lock Modes

JPA defines several lock modes, including:

| Lock mode | Purpose |
|---|---|
| `OPTIMISTIC` | Optimistic version checking |
| `OPTIMISTIC_FORCE_INCREMENT` | Optimistic locking with version increment |
| `PESSIMISTIC_READ` | Requests a pessimistic read lock |
| `PESSIMISTIC_WRITE` | Requests a pessimistic write lock |
| `PESSIMISTIC_FORCE_INCREMENT` | Pessimistic locking with version increment |

Actual SQL and lock behavior depend on the JPA provider and database.

### 9.4 Advantages

- Prevents conflicting updates while the lock is held.
- Useful for highly contested records.
- Allows safe read-modify-write operations when correctly implemented.
- Can protect critical business operations.

### 9.5 Disadvantages

- Transactions may wait for locks.
- Increased response latency.
- Deadlock risk.
- Lower throughput under high contention.
- Long transactions can block other users.

**Use case:** Inventory reservation, financial operations, and limited-resource allocation.

---

## 10. Optimistic vs Pessimistic Locking

| Feature | Optimistic locking | Pessimistic locking |
|---|---|---|
| Assumption | Conflicts are rare | Conflicts are likely |
| Lock acquisition | No long-lived lock for normal reads | Acquires lock before modification |
| Conflict handling | Detects conflict during update or commit | Blocks conflicting operations |
| Performance | Good for low contention | Useful for high contention |
| Deadlock risk | Lower, but not impossible for other operations | Higher |
| Retry requirement | Often needed | May be needed after timeout or deadlock |
| JPA support | `@Version` | `@Lock` |
| Example | Profile updates | Inventory reservation |

### Which One Should We Use?

Use optimistic locking when:
- Many users read the same records.
- Updates are relatively infrequent.
- Conflicts are uncommon.
- The application can handle version conflicts.

Use pessimistic locking when:
- Many transactions modify the same record.
- Conflicts are frequent.
- A critical read-modify-write operation must be coordinated.
- Waiting for a lock is acceptable.

**Interview point:** Optimistic locking detects conflicts; pessimistic locking prevents conflicting operations from proceeding simultaneously by acquiring locks.

---

## 11. Transaction Logs

A transaction log is a record of database changes and transaction activity.

Databases use logs to support:
- Transaction recovery.
- Atomicity.
- Durability.
- Rollback.
- Crash recovery.
- Replication and point-in-time recovery in supported configurations.

### 11.1 Example

Suppose the database contains:

```text
Account A = 1000
Account B = 2000
```

A transaction transfers 500 from A to B.

Conceptually, the database records information similar to:

```text
Transaction T1: BEGIN

T1: Account A
    Old value = 1000
    New value = 500

T1: Account B
    Old value = 2000
    New value = 2500

T1: COMMIT
```

This is a simplified illustration. Real transaction logs use database-specific records and formats.

### 11.2 Why Transaction Logs Are Important

Suppose a database crashes after modifying data but before completing the transaction.

During recovery, the database examines its log records to determine which transactions committed and which were incomplete.

Depending on the database's recovery design, it may:
- Redo changes from committed transactions.
- Undo or roll back incomplete transactions.
- Restore a consistent database state.

### 11.3 Undo and Redo

**Undo**

Reverses changes made by an incomplete or rolled-back transaction.

Example:

```text
Before transaction: Balance = 1000
Transaction update: Balance = 500
Transaction rolls back.
Undo restores: Balance = 1000
```

**Redo**

Reapplies changes that must be reflected in the recovered database.

Example:

```text
Transaction commits: Balance = 1500
Database crashes before all data pages are persisted.
Recovery replays the required committed change.
```

**Important:** Not every database implements recovery using identical log structures. Some use undo and redo records, while others use WAL combined with separate undo information or other recovery mechanisms.

---

## 12. Write-Ahead Logging (WAL)

**Write-Ahead Logging means the database must persist the relevant log records before the corresponding modified data pages are written to their final database files.**

This ordering allows the database to recover from crashes.

### 12.1 Why WAL Is Required

Suppose a transaction updates an account balance from 1000 to 1500.

The database modifies a data page in memory.

Before that page is safely written to disk, the server crashes.

Without a durable recovery record, the database might lose the committed change.

WAL ensures that the required log records are written to durable storage before the corresponding data page is written.

### 12.2 WAL Execution Flow

```text
          Application
               |
               v
         Execute UPDATE
               |
               v
       Modify Data Page
        in Memory Buffer
               |
               v
       Generate WAL Record
               |
               v
       Flush Required WAL
         Records to Disk
               |
               v
            COMMIT
               |
               v
       Acknowledge Commit
               |
               v
     Data Page Written Later
       to Database Storage
```

This is a simplified view. Actual commit acknowledgment, log flushing, and storage synchronization depend on database configuration.

### 12.3 WAL Rules

1. A database creates log records for relevant changes.
2. The required log records must be flushed before modified data pages are written.
3. A transaction's commit record must be made durable before a fully durable commit is acknowledged, subject to configured durability settings.
4. During recovery, the database uses its log to reconstruct the required committed state.

### 12.4 WAL in PostgreSQL

PostgreSQL uses WAL for crash recovery and replication-related functionality.

Important concepts:

- WAL records: Describe database changes.
- WAL segments: Files that store WAL records.
- Checkpoints: Establish recovery points and coordinate writing dirty pages.
- WAL archiving: Allows log files to be retained for point-in-time recovery.
- Streaming replication: Sends WAL changes to standby servers.

Useful PostgreSQL query:

```sql
SELECT *
FROM pg_stat_wal;
```

This provides statistics about WAL activity in supported PostgreSQL versions.

### 12.5 WAL in MySQL InnoDB

InnoDB uses redo logging as part of its crash-recovery mechanism.

Important concepts:

- Redo log: Supports reapplying changes during recovery.
- Undo log: Supports rollback and consistent reads.
- Buffer pool: Caches database pages in memory.
- Checkpointing: Coordinates persistence of dirty pages and recovery progress.

**Important:** PostgreSQL WAL and InnoDB redo logs are related concepts but are not identical implementations.

---

## 13. Transaction Logs vs WAL

| Feature | Transaction logs | Write-ahead logging |
|---|---|---|
| Meaning | Records transaction activity and changes | A logging protocol that enforces log-before-data ordering |
| Purpose | Recovery, rollback, durability | Crash recovery and durability |
| Scope | General concept | Specific logging strategy |
| Recovery | May support undo and redo | Supports recovery using durable log records |
| Example | Database transaction log | PostgreSQL WAL, InnoDB redo logging |

WAL is not a synonym for every transaction log. It describes an ordering guarantee used by a database's recovery system.

---

## 14. Spring Boot Transaction Management

Spring Boot applications commonly use Spring's declarative transaction management.

The `@Transactional` annotation defines a transaction boundary.

### Example

```java
@Service
public class TransferService {

    private final AccountRepository repository;

    public TransferService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void transfer(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {

        Account from = repository.findById(fromAccountId)
                .orElseThrow();

        Account to = repository.findById(toAccountId)
                .orElseThrow();

        if (from.getBalance().compareTo(amount) < 0) {
            throw new IllegalArgumentException(
                    "Insufficient balance"
            );
        }

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));
    }
}
```

Both entity updates participate in the same transaction when they use the same transaction manager and transactional resource.

If the transaction rolls back, both changes are rolled back.

### 14.1 Isolation Configuration

```java
@Transactional(
    isolation = Isolation.READ_COMMITTED
)
public void updateAccount() {
    // Database operations
}
```

Other supported Spring isolation constants include:

```java
Isolation.READ_UNCOMMITTED
Isolation.READ_COMMITTED
Isolation.REPEATABLE_READ
Isolation.SERIALIZABLE
Isolation.DEFAULT
```

`Isolation.DEFAULT` uses the underlying database's configured default.

### 14.2 Read-Only Transaction

```java
@Transactional(readOnly = true)
public Account getAccount(Long accountId) {
    return repository.findById(accountId)
            .orElseThrow();
}
```

A read-only transaction can help the persistence provider or database optimize read operations.

It is generally a hint, not a universal guarantee that writes will be rejected.

### 14.3 Important Spring Transaction Pitfalls

**Self-invocation**

Spring commonly implements declarative transactions using proxies.

Calling another `@Transactional` method through `this` does not normally pass through the proxy, so the inner method's transaction configuration may not be applied.

**Rollback rules**

By default, Spring rolls back on unchecked exceptions (`RuntimeException` and `Error`). Checked exceptions do not trigger rollback by default.

Use explicit rules when needed:

```java
@Transactional(rollbackFor = Exception.class)
public void processPayment() throws Exception {
    // Operations
}
```

**Long-running transactions**

Avoid making external HTTP calls or waiting on slow services while holding database locks unnecessarily.

**Transaction boundaries**

Keep the transaction around the smallest logical unit of database work that must succeed or fail together.

---

## 15. Handling Deadlocks and Lock Timeouts

A deadlock occurs when two or more transactions wait indefinitely for locks held by each other.

Example:

```text
Transaction T1:
  Locks Account A
  Waits for Account B

Transaction T2:
  Locks Account B
  Waits for Account A
```

Neither transaction can continue.

The database detects the deadlock and normally aborts one transaction to break the cycle.

### Prevention Techniques

1. Access records in a consistent order.
2. Keep transactions short.
3. Avoid unnecessary locks.
4. Create suitable indexes.
5. Avoid user interaction inside transactions.
6. Configure reasonable lock timeouts.
7. Retry deadlock failures only when the operation is safe to retry.

Example: Always lock Account A before Account B when transferring between two accounts, regardless of transfer direction. In practice, sort account IDs before acquiring locks.

**Important:** Deadlocks are not necessarily database defects. They can occur naturally when concurrent transactions acquire conflicting locks in different orders.

---

## 16. Real-World Enterprise Scenario: Telecom Governance Platform

Consider a telecom governance application with multiple users updating compliance controls.

Suppose two compliance officers open the same control record.

Initial record:

```text
Control ID = 501
Status = PENDING
Version = 1
```

Officer A changes the status to `APPROVED`.

Officer B changes the status to `REJECTED`.

### Using Optimistic Locking

Both users read version 1.

Officer A saves first:

```text
Status = APPROVED
Version = 2
```

Officer B attempts to save using version 1.

The update fails because the current version is 2.

The application returns:

```text
HTTP 409 Conflict

This record was modified by another user.
Please refresh and try again.
```

This prevents Officer B from silently overwriting Officer A's update.

### Using Pessimistic Locking

For a highly sensitive workflow, the application may lock the control record while a critical operation is executing.

Other conflicting operations must wait until the transaction completes.

### Using Transactions

Suppose approval requires:
1. Updating the control status.
2. Inserting an audit-log record.
3. Updating the compliance summary.

All database changes should happen in one transaction if they must succeed or fail together.

```java
@Transactional
public void approveControl(Long controlId) {

    Control control = controlRepository.findById(controlId)
            .orElseThrow();

    control.setStatus("APPROVED");

    auditRepository.save(
        new AuditLog(controlId, "APPROVED")
    );

    summaryRepository.updateApprovedCount();
}
```

If the audit insertion fails, the control update and summary update should also roll back.

If the system additionally publishes a Kafka event, remember that a normal database transaction does not automatically make the Kafka publication atomic with the database commit. A transactional outbox pattern can help coordinate reliable event publication.

---

## 17. Common Interview Questions and Answers

### Q1. What are ACID properties?

ACID represents Atomicity, Consistency, Isolation, and Durability. These properties ensure that transactions execute reliably and preserve database correctness.

### Q2. What is the difference between Atomicity and Consistency?

Atomicity ensures that all operations succeed or fail together. Consistency ensures that a transaction preserves database constraints and business invariants.

### Q3. What is transaction isolation?

Transaction isolation controls how concurrent transactions interact and what changes they can observe from each other.

### Q4. What are the four isolation levels?

Read Uncommitted, Read Committed, Repeatable Read, and Serializable.

### Q5. What is a dirty read?

Reading uncommitted changes made by another transaction is called a dirty read.

### Q6. What is a non-repeatable read?

Reading the same row twice in one transaction and getting different values because another transaction committed an update.

### Q7. What is a phantom read?

Repeating a query that returns a set of rows and getting a different set because another transaction inserted or deleted matching rows.

### Q8. What is a lost update?

A lost update happens when one transaction overwrites another transaction's update because both worked from the same old value.

### Q9. What is MVCC?

MVCC is a concurrency-control technique that maintains multiple row versions so transactions can read consistent snapshots while other transactions modify data.

### Q10. Does MVCC eliminate locks?

No. MVCC reduces read/write blocking, but databases still use locks for writes, explicit locking, constraints, and other operations.

### Q11. What is row-level locking?

It locks specific rows so conflicting transactions cannot modify those rows simultaneously, while unrelated rows can generally be accessed concurrently.

### Q12. What is table-level locking?

It locks a table or acquires a table-level lock mode that may restrict operations across the table.

### Q13. What is optimistic locking?

Optimistic locking detects conflicting updates using a version or timestamp column rather than holding a lock during ordinary reads.

### Q14. What is pessimistic locking?

Pessimistic locking acquires a database lock before modifying a record so conflicting transactions must wait or fail.

### Q15. What is `@Version` in JPA?

`@Version` enables optimistic locking. Hibernate uses the version value to detect whether another transaction modified the entity.

### Q16. What is `SELECT FOR UPDATE`?

It requests a lock on selected rows so other conflicting transactions cannot modify them until the lock is released.

### Q17. What is a transaction log?

A transaction log records database transaction activity and changes so the database can support recovery, rollback, and durability.

### Q18. What is WAL?

Write-Ahead Logging is a logging protocol that requires relevant log records to be persisted before the corresponding modified database pages are written.

### Q19. What happens if a database crashes after a transaction commits?

The database uses its recovery mechanism and durable log records to restore committed changes, subject to configured durability guarantees.

### Q20. Which isolation level should we use in production?

There is no universal answer. Read Committed is a common default. Stronger isolation should be selected when required by business invariants, with attention to performance and retry behavior.

### Q21. When would you use optimistic locking instead of pessimistic locking?

I use optimistic locking when conflicts are rare and the application has many reads. I use pessimistic locking when records are frequently contested and conflicting operations must be coordinated.

### Q22. How do you prevent lost updates in a Spring Boot application?

I can use atomic SQL updates, JPA's `@Version`, or pessimistic locking through `@Lock`. The correct choice depends on contention and business requirements.

### Q23. What is the difference between Repeatable Read and Serializable?

Repeatable Read protects the consistency of repeated reads according to the database's implementation. Serializable provides stronger guarantees that concurrent transactions behave like a serial execution.

### Q24. Can two transactions update different rows concurrently?

Generally, yes, with row-level locking and suitable database concurrency control. Other constraints, indexes, foreign keys, or table-level locks can still create contention.

---

## 18. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Transaction | Logical unit of database work |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Atomicity | All or nothing |
| Consistency | Valid state to valid state |
| Isolation | Controls concurrent transaction interaction |
| Durability | Committed changes survive recovery |
| Read Uncommitted | May allow dirty reads |
| Read Committed | Prevents dirty reads |
| Repeatable Read | Prevents non-repeatable reads |
| Serializable | Strongest standard isolation guarantee |
| Dirty read | Reads uncommitted data |
| Non-repeatable read | Same row returns different values |
| Phantom read | Matching row set changes |
| Lost update | One update overwrites another |
| MVCC | Maintains multiple row versions |
| Row-level lock | Locks specific rows |
| Table-level lock | Locks a table or table-level resource |
| Optimistic locking | Detects conflicts using versions |
| Pessimistic locking | Locks before modification |
| `@Version` | JPA optimistic locking |
| `@Lock` | JPA lock configuration |
| `FOR UPDATE` | Requests row locks |
| Transaction log | Records transaction activity |
| Undo | Reverses changes |
| Redo | Reapplies required changes |
| WAL | Log records before modified data pages |

---

## 19. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] ACID properties with a bank-transfer example.
- [ ] All four isolation levels.
- [ ] Dirty reads, non-repeatable reads, and phantom reads.
- [ ] Lost updates with a practical SQL example.
- [ ] Difference between non-repeatable reads and phantom reads.
- [ ] MVCC and how it improves read/write concurrency.
- [ ] PostgreSQL MVCC versus MySQL InnoDB MVCC at a high level.
- [ ] Row-level versus table-level locking.
- [ ] Optimistic locking using JPA `@Version`.
- [ ] Pessimistic locking using `@Lock` and `PESSIMISTIC_WRITE`.
- [ ] When to choose optimistic versus pessimistic locking.
- [ ] Transaction logs, undo, and redo.
- [ ] WAL and its role in crash recovery.
- [ ] Deadlock causes and prevention.
- [ ] Spring Boot `@Transactional` boundaries and rollback behavior.
- [ ] How to prevent lost updates in a concurrent enterprise application.
- [ ] Why database transactions do not automatically make Kafka publishing atomic.

**Most important SDE-2 scenario:** Explain how you would safely handle two users updating the same record simultaneously, prevent lost updates, maintain audit history, and ensure that related database operations either all succeed or all roll back.


# 6.4 Database Architecture

## 1. Introduction to Database Architecture

Database architecture defines how a database is deployed, accessed, scaled, replicated, secured, and maintained.

In enterprise applications, a single database server may initially handle all application requests. As traffic and data volume increase, the database can become a bottleneck.

Database architecture helps solve challenges such as:

- High read and write traffic.
- Large data volume.
- High availability.
- Fault tolerance.
- Disaster recovery.
- Low query latency.
- Connection management.
- Horizontal scalability.

### Basic Database Architecture

```text
             Users / Clients
                    |
                    v
             Spring Boot APIs
                    |
                    v
              Service Layer
                    |
                    v
             Repository Layer
                    |
                    v
              Database Server
                    |
                    v
               Data Storage
```

For a small application, one database server may be sufficient.

For a large enterprise application, the architecture may include:
- Primary database.
- Read replicas.
- Database connection pools.
- Replication.
- Sharding or partitioning.
- Automated failover.
- Backup and recovery infrastructure.

---

## 2. Primary-Replica Architecture

Primary-replica architecture is a database deployment model in which one database node handles writes and one or more replica nodes maintain copies of the data.

It is also commonly called primary-secondary architecture.

### 2.1 How It Works

The primary database handles:
- INSERT operations.
- UPDATE operations.
- DELETE operations.
- Write transactions.

Replica databases receive changes from the primary and maintain replicated copies.

Applications can use replicas for read operations when the consistency requirements allow it.

### Architecture

```text
                 Spring Boot Application
                           |
                           v
                  Database Routing
                     /         \
                    /           \
                   v             v
             Write Requests   Read Requests
                   |             |
                   v             v
             +-----------+  +-----------+
             |  PRIMARY  |  |  REPLICA  |
             |  Database |  |  Database |
             +-----------+  +-----------+
                   |
                   | Replication
                   |
                   v
             +-----------+
             |  REPLICA  |
             |  Database |
             +-----------+
```

### 2.2 Write Flow

Suppose a user updates an employee record.

```sql
UPDATE employees
SET salary = 90000
WHERE employee_id = 101;
```

Execution:

1. Application sends the update to the primary.
2. Primary executes the transaction.
3. Primary commits the transaction.
4. Database replication mechanism sends the required changes to replicas.
5. Replicas apply the changes.

### 2.3 Read Flow

Suppose the application displays employee information.

```sql
SELECT *
FROM employees
WHERE employee_id = 101;
```

The application may route this query to a read replica.

This reduces read traffic on the primary.

### 2.4 Advantages

- Distributes read traffic.
- Reduces primary database read workload.
- Improves read scalability.
- Provides additional database copies.
- Can support disaster recovery, depending on replica configuration.
- Can improve availability when automated failover is configured.

### 2.5 Disadvantages

- Replication lag can cause stale reads.
- Additional infrastructure and maintenance costs.
- Application-level read/write routing is required.
- Replica promotion and failover need careful handling.
- Replication does not automatically replace backups.

**Important:** A replica is not necessarily a backup. Accidental deletion or corruption may also be replicated.

### 2.6 Real-World Example

Consider a telecom governance platform with:
- 400+ active business users.
- Thousands of compliance controls.
- Operational dashboards.
- Audit reports.
- Frequent control updates.

A suitable architecture could route:
- Control updates to the primary database.
- Dashboard queries to read replicas.
- Audit and reporting queries to separate reporting infrastructure when necessary.

This reduces pressure on the primary database.

---

## 3. Read Replicas

A read replica is a database instance that receives replicated data from a primary database and is used primarily to serve read requests.

Read replicas are commonly used in read-heavy applications.

### 3.1 Why Read Replicas Are Needed

Suppose an application receives:

```text
Total requests per second = 10,000

Read requests  = 8,000
Write requests = 2,000
```

If all requests go to the primary database, it must handle both reads and writes.

Instead, we can distribute reads:

```text
                  Application
                       |
                       v
                Database Router
                  /         \
                 /           \
                v             v
             Writes         Reads
                |             |
                v             v
             Primary      Read Router
                            /     \
                           v       v
                       Replica 1 Replica 2
```

This allows the primary to focus more on write operations.

### 3.2 Spring Boot Read/Write Routing

A Spring Boot application can route database connections based on whether a transaction is read-only or writable.

Conceptually:

```java
@Transactional
public void updateEmployee() {
    // Route to primary database.
}
```

```java
@Transactional(readOnly = true)
public List<Employee> getEmployees() {
    // Can be routed to a read replica.
}
```

However, `readOnly = true` does not automatically route queries to a replica.

You need an explicit routing mechanism, such as:
- `AbstractRoutingDataSource`.
- A custom transaction-aware datasource.
- Database proxy or managed database routing.
- Separate read and write repositories/data sources.

### 3.3 Example Using AbstractRoutingDataSource

Define a routing context:

```java
public class DatabaseContext {

    private static final ThreadLocal<String> CONTEXT =
            new ThreadLocal<>();

    public static void set(String database) {
        CONTEXT.set(database);
    }

    public static String get() {
        return CONTEXT.get();
    }

    public static void clear() {
        CONTEXT.remove();
    }
}
```

Create a routing datasource:

```java
public class ReadWriteRoutingDataSource
        extends AbstractRoutingDataSource {

    @Override
    protected Object determineCurrentLookupKey() {
        return DatabaseContext.get();
    }
}
```

Configure targets:

```java
@Bean
public DataSource routingDataSource(
        DataSource primaryDataSource,
        DataSource replicaDataSource) {

    ReadWriteRoutingDataSource routing =
            new ReadWriteRoutingDataSource();

    Map<Object, Object> targets = new HashMap<>();

    targets.put("PRIMARY", primaryDataSource);
    targets.put("REPLICA", replicaDataSource);

    routing.setTargetDataSources(targets);
    routing.setDefaultTargetDataSource(primaryDataSource);

    return routing;
}
```

A production implementation needs careful integration with transaction boundaries.

For example:
- Determine the route before obtaining the transactional connection.
- Ensure the routing context is always cleared.
- Do not change the route halfway through a transaction.
- Account for asynchronous execution and thread changes.
- Route consistency-sensitive reads to the primary.

**Interview point:** Read/write routing is an application or infrastructure responsibility. The `readOnly` annotation alone does not guarantee replica routing.

---

## 4. Replication Lag

Replication lag is the delay between a transaction being committed on the primary database and the corresponding change becoming visible on a replica.

### 4.1 Example

Initial employee salary:

```text
Salary = 50000
```

The application updates it:

```sql
UPDATE employees
SET salary = 70000
WHERE employee_id = 101;
```

The primary commits the transaction.

However, the replica has not applied the change yet.

```text
Primary:
Salary = 70000

Replica:
Salary = 50000
```

If the application immediately reads from the replica, it may receive the old salary.

This is called a stale read.

### 4.2 Replication Lag Architecture

```text
             Application
                  |
                  v
             PRIMARY DB
                  |
                  | Commit
                  |
                  v
           Replication Stream
                  |
                  | Delay
                  |
                  v
              REPLICA DB
                  |
                  v
           Eventually Updated
```

### 4.3 Causes of Replication Lag

- High write traffic.
- Network latency.
- Slow replica storage.
- Replica CPU or memory pressure.
- Long-running transactions.
- Large bulk updates.
- Replication queue backlog.
- Insufficient replication bandwidth.
- Replica maintenance or recovery.

### 4.4 Problems Caused by Replication Lag

**Read-after-write inconsistency**

A user updates a profile and immediately reads the same profile but receives old data.

**Incorrect dashboard information**

A reporting screen may display outdated operational metrics.

**Business decision errors**

An application may make a decision using stale inventory or account information.

### 4.5 Solutions to Replication Lag

1. Route critical reads to the primary.
2. Use session-level read-after-write consistency.
3. Wait until a replica has replayed a required replication position.
4. Monitor replication lag.
5. Scale replicas and replication resources.
6. Avoid unnecessarily large transactions.
7. Use synchronous replication where the latency and availability trade-offs are acceptable.

### 4.6 Read-After-Write Strategy

Suppose a user updates an account.

A safe approach is:

```text
User Update
    |
    v
Write to Primary
    |
    v
Commit Successful
    |
    v
Read from Primary
    |
    v
Return Latest Data
```

For later reads, the application may use replicas when eventual consistency is acceptable.

**Important:** Sending a read to the primary immediately after a successful commit is a straightforward way to avoid replica lag for that read.

---

## 5. Synchronous vs Asynchronous Replication

Replication can be synchronous or asynchronous.

The main difference is when the primary acknowledges a committed transaction relative to replica acknowledgment.

### 5.1 Synchronous Replication

In synchronous replication, the primary waits for the required replica acknowledgment before acknowledging the transaction, according to the configured synchronization policy.

Simplified flow:

```text
             Application
                  |
                  v
              PRIMARY
                  |
                  v
          Send Replication Data
                  |
                  v
              REPLICA
                  |
                  v
          Acknowledge Receipt
                  |
                  v
              PRIMARY
                  |
                  v
          Commit Acknowledged
                  |
                  v
             Application
```

Depending on the database, the acknowledgment may mean the replica received the log, flushed it to durable storage, or replayed it. These are different guarantees.

**Advantages:**
- Can reduce the risk of losing acknowledged transactions during certain primary failures.
- Can provide stronger durability guarantees.
- Useful for high-value transactional systems.

**Disadvantages:**
- Higher write latency.
- Network failures can affect write availability.
- A slow replica may slow down commits.
- Requires careful quorum and failover design.

### 5.2 Asynchronous Replication

In asynchronous replication, the primary acknowledges the transaction without waiting for replica acknowledgment.

The replica receives and applies the changes later.

```text
             Application
                  |
                  v
              PRIMARY
                  |
                  v
              COMMIT
                  |
                  v
          Acknowledge Application
                  |
                  v
          Send Replication Data
                  |
                  v
              REPLICA
```

**Advantages:**
- Lower write latency.
- Primary is less dependent on replica availability.
- Suitable for geographically distributed read replicas.
- Supports high read scalability.

**Disadvantages:**
- Replication lag can occur.
- A primary failure may result in losing transactions that were not replicated.
- Reads from replicas may be stale.

### 5.3 Comparison

| Feature | Synchronous replication | Asynchronous replication |
|---|---|---|
| Commit acknowledgment | Waits for configured replica acknowledgment | Does not wait for replica acknowledgment |
| Write latency | Generally higher | Generally lower |
| Data-loss risk during failover | Lower with appropriate durable acknowledgment and promotion rules | Can lose transactions not yet replicated |
| Availability | Can be affected by replica or network failures | Primary can often continue without replicas |
| Replication lag | Acknowledged synchronization target is met | Lag can accumulate |
| Common use | Strong durability requirements | Read scaling and geographically distributed replicas |

### Important Interview Point

Synchronous replication does not always mean the replica has applied the transaction and can immediately serve the latest read.

You must distinguish:
- Received the replication record.
- Flushed the record to durable storage.
- Replayed or applied the record.

The exact guarantee depends on the database configuration.

---

## 6. Sharding

Sharding is a database scaling technique in which data is horizontally distributed across multiple independent database instances called shards.

Each shard stores a subset of the overall dataset.

Instead of storing all records on one database server, the application distributes records across multiple databases.

### 6.1 Why Sharding Is Needed

Suppose an application stores 500 million customer records.

A single database may face:
- Storage limitations.
- High CPU usage.
- Memory pressure.
- High query latency.
- Excessive write traffic.

Sharding distributes the data across multiple database servers.

### 6.2 Sharding Architecture

```text
                Application
                     |
                     v
                Shard Router
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Shard 1    Shard 2    Shard 3
       DB Node    DB Node    DB Node
          |          |          |
          v          v          v
       Users      Users      Users
       1-1000     1001-2000  2001-3000
```

### 6.3 Sharding Strategies

#### A. Range-Based Sharding

Data is distributed based on a range of shard-key values.

Example:

```text
Customer ID 1 - 1,000,000
    -> Shard 1

Customer ID 1,000,001 - 2,000,000
    -> Shard 2

Customer ID 2,000,001 - 3,000,000
    -> Shard 3
```

Advantages:
- Easy to understand.
- Range queries can be efficient when data is localized.

Disadvantages:
- Uneven distribution is possible.
- Newer ranges can receive more traffic.
- Hotspots may occur.

#### B. Hash-Based Sharding

A hash function determines which shard stores a record.

Example:

```java
int shardNumber =
        Math.abs(customerId.hashCode()) % 4;
```

Conceptually:

```text
Customer ID
     |
     v
 Hash Function
     |
     v
Shard Number
     |
     +------> Shard 0
     +------> Shard 1
     +------> Shard 2
     +------> Shard 3
```

Advantages:
- Often distributes data more evenly.
- Reduces range-based hotspots.

Disadvantages:
- Range queries may need to access multiple shards.
- Changing the shard count can require substantial data movement with simple modulo hashing.

#### C. Directory-Based Sharding

A lookup service maintains a mapping between keys and shards.

Example:

```text
Customer 101 -> Shard A
Customer 102 -> Shard C
Customer 103 -> Shard B
```

Advantages:
- Flexible shard placement.
- Supports custom distribution rules.

Disadvantages:
- Mapping infrastructure must be highly available.
- Lookup service can become a bottleneck.
- Mapping consistency must be maintained.

### 6.4 Choosing a Shard Key

A shard key determines where a record is stored.

A good shard key should:
- Distribute data evenly.
- Distribute traffic evenly.
- Avoid hotspots.
- Support common query patterns.
- Minimize cross-shard queries.

Example:

For a customer management application, `customer_id` may be a suitable shard key.

However, if one customer generates a very large amount of traffic, sharding only by customer ID can create a hotspot.

### 6.5 Challenges of Sharding

**Cross-shard queries**

A query may need to access multiple shards.

**Distributed joins**

Joining data stored on different database instances can be expensive.

**Distributed transactions**

A transaction affecting multiple shards requires coordination.

**Rebalancing**

Adding or removing shards may require data movement.

**Hotspots**

Uneven traffic can overload one shard.

**Global uniqueness**

Generating unique identifiers across independent shards requires a coordinated strategy or globally unique ID generation.

### 6.6 When Should We Use Sharding?

Use sharding when:
- A single database cannot handle the required data volume or workload.
- Vertical scaling and ordinary read replicas are insufficient.
- Data can be partitioned using a suitable shard key.
- The application can manage the operational complexity.

**Important:** Sharding is not the first solution for every performance problem. Query optimization, indexing, connection pooling, caching, and read replicas should be evaluated first.

---

## 7. Partitioning

Partitioning divides a large logical database table into smaller physical or logical pieces called partitions.

The application can continue querying the logical table without necessarily knowing which partition stores each row.

### 7.1 Why Partitioning Is Needed

Suppose a telecom application stores 500 million operational events in one table.

Queries frequently retrieve only the latest month's data.

Without partitioning, the database may need to inspect a large amount of data.

Partitioning can organize the table by date so the database can skip irrelevant partitions.

### 7.2 Partitioning Architecture

```text
                Logical Table
                EVENTS
                   |
        +----------+----------+
        |          |          |
        v          v          v
    Partition 1 Partition 2 Partition 3
      January    February     March
```

The table remains logically one table, but data is distributed across partitions.

### 7.3 Types of Partitioning

#### A. Range Partitioning

Rows are assigned based on a range of values.

Example:

```sql
CREATE TABLE events (
    event_id BIGINT,
    event_date DATE,
    event_type VARCHAR(100)
)
PARTITION BY RANGE (event_date);
```

PostgreSQL partition definitions:

```sql
CREATE TABLE events_jan
PARTITION OF events
FOR VALUES FROM ('2026-01-01')
TO ('2026-02-01');

CREATE TABLE events_feb
PARTITION OF events
FOR VALUES FROM ('2026-02-01')
TO ('2026-03-01');
```

Queries filtering by date can benefit from partition pruning.

#### B. List Partitioning

Rows are assigned based on specific values.

Example:

```sql
CREATE TABLE customers (
    customer_id BIGINT,
    region VARCHAR(50)
)
PARTITION BY LIST (region);
```

```sql
CREATE TABLE customers_india
PARTITION OF customers
FOR VALUES IN ('INDIA');

CREATE TABLE customers_us
PARTITION OF customers
FOR VALUES IN ('USA');
```

#### C. Hash Partitioning

Rows are distributed based on a hash function.

Example:

```sql
CREATE TABLE orders (
    order_id BIGINT,
    customer_id BIGINT
)
PARTITION BY HASH (customer_id);
```

```sql
CREATE TABLE orders_p0
PARTITION OF orders
FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE orders_p1
PARTITION OF orders
FOR VALUES WITH (MODULUS 4, REMAINDER 1);

CREATE TABLE orders_p2
PARTITION OF orders
FOR VALUES WITH (MODULUS 4, REMAINDER 2);

CREATE TABLE orders_p3
PARTITION OF orders
FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

These examples use PostgreSQL declarative partitioning syntax.

### 7.4 Advantages of Partitioning

- Better management of large tables.
- Partition pruning can reduce query work.
- Easier archival and retention management.
- Maintenance can be performed on individual partitions.
- Large datasets can be organized by date, region, or another key.

### 7.5 Disadvantages

- Partition design adds complexity.
- Poor partition keys can cause uneven distribution.
- Queries that touch many partitions may not improve.
- Index and constraint behavior varies by database.
- Too many partitions can increase planning and maintenance overhead.

### 7.6 Partition Pruning

Partition pruning means the database skips partitions that cannot contain rows matching the query condition.

Example:

```sql
SELECT *
FROM events
WHERE event_date >= '2026-03-01'
  AND event_date < '2026-04-01';
```

If the table is partitioned monthly, the database can scan only the March partition.

### 7.7 When Should We Use Partitioning?

Use partitioning when:
- A table contains a very large number of rows.
- Queries frequently filter by a partition key.
- Old data must be archived or deleted efficiently.
- Maintenance operations on large tables are becoming expensive.

---

## 8. Sharding vs Partitioning

Both divide data, but their architectural purpose and deployment model are different.

| Feature | Partitioning | Sharding |
|---|---|---|
| Meaning | Divides a logical table into partitions | Distributes data across independent database nodes |
| Database location | Often within one database deployment | Across multiple database instances |
| Primary goal | Data organization and query/maintenance efficiency | Horizontal scaling of storage and workload |
| Routing | Usually handled by database engine | Often requires shard routing |
| Cross-partition query | Usually transparent to application | May require cross-shard coordination |
| Complexity | Moderate | Higher |
| Example | Monthly event partitions | Customers distributed across four database servers |

**Important:** Sharding can be implemented using partitioning across multiple database nodes. The concepts are related, not mutually exclusive.

---

## 9. Horizontal vs Vertical Scaling

Database scaling means increasing the system's ability to handle more traffic, data, or concurrent operations.

There are two major approaches.

### 9.1 Vertical Scaling

Vertical scaling means increasing the resources of an existing database server.

Examples:
- More CPU cores.
- More RAM.
- Faster storage.
- Higher IOPS.
- More network bandwidth.

Architecture:

```text
          Application
               |
               v
        +--------------+
        |   Database   |
        |              |
        |  8 CPU Cores |
        |  32 GB RAM   |
        +--------------+

                  |
                  v
          Scale Up Resources

        +--------------+
        |   Database   |
        |              |
        |  32 CPU Cores|
        |  128 GB RAM  |
        +--------------+
```

**Advantages:**
- Simple architecture.
- No application-level shard routing.
- Easier operational management.
- Existing SQL queries may continue working unchanged.

**Disadvantages:**
- Hardware capacity has limits.
- Larger instances can become expensive.
- A single database may remain a single point of failure.
- Scaling may require downtime or a migration, depending on the platform.

### 9.2 Horizontal Scaling

Horizontal scaling means adding more servers or database nodes to distribute workload.

Examples:
- Adding read replicas.
- Adding shards.
- Distributing workloads across database clusters.

Architecture:

```text
                Application
                     |
                     v
              Database Router
               /     |     \
              v      v      v
           Node 1  Node 2  Node 3
```

**Advantages:**
- More total capacity.
- Can distribute traffic.
- Supports larger workloads.
- Can improve availability when designed correctly.

**Disadvantages:**
- More infrastructure complexity.
- Data consistency becomes more challenging.
- Distributed transactions may be required.
- Operational monitoring becomes more difficult.

### 9.3 Comparison

| Feature | Vertical scaling | Horizontal scaling |
|---|---|---|
| Approach | Increase resources of one node | Add more nodes |
| Complexity | Lower | Higher |
| Capacity | Limited by machine size | Can grow by adding nodes |
| Data distribution | Usually unchanged | May require replication or sharding |
| Cost | Larger machines can be expensive | Additional nodes and coordination costs |
| Example | Increase RAM from 32 GB to 128 GB | Add three read replicas |

### 9.4 When to Choose Which?

Start with vertical scaling when:
- The database is relatively small.
- The workload fits on one server.
- Simplicity is important.

Use horizontal scaling when:
- Read traffic is high.
- Data volume exceeds one server's practical capacity.
- Availability and workload distribution are required.
- The application can manage distributed data.

**Interview point:** Read replicas are a form of horizontal read scaling. Sharding is a form of horizontal data scaling.

---

## 10. Connection Pooling

Connection pooling is a technique that maintains a reusable collection of database connections.

Instead of creating a new database connection for every request, the application borrows an existing connection from the pool and returns it after use.

### 10.1 Why Connection Pooling Is Needed

Creating a database connection is expensive because it involves:
- Network communication.
- Authentication.
- Session initialization.
- Database resource allocation.
- TCP connection establishment.

If every HTTP request creates a new connection, the database and application can become overloaded.

### 10.2 Without Connection Pooling

```text
Request 1 -> Create DB Connection -> Execute Query -> Close
Request 2 -> Create DB Connection -> Execute Query -> Close
Request 3 -> Create DB Connection -> Execute Query -> Close
```

This introduces unnecessary connection creation overhead.

### 10.3 With Connection Pooling

```text
              Spring Boot
                   |
                   v
             Connection Pool
              /    |    \
             v     v     v
          Conn 1 Conn 2 Conn 3
             |     |     |
             +-----+-----+
                   |
                   v
               Database
```

Execution:

1. Application requests a connection.
2. Pool provides an available connection.
3. Application executes SQL.
4. Transaction completes.
5. Connection is returned to the pool.
6. Another request reuses it.

### 10.4 HikariCP in Spring Boot

HikariCP is a commonly used JDBC connection pool and is the default pool in many Spring Boot JDBC/JPA configurations when available.

Example configuration:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/company_db
    username: app_user
    password: secret

    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

Important properties:

| Property | Meaning |
|---|---|
| `maximum-pool-size` | Maximum total connections in the pool |
| `minimum-idle` | Minimum number of idle connections maintained |
| `connection-timeout` | Maximum time to wait for a connection |
| `idle-timeout` | Maximum idle time before an eligible connection is removed |
| `max-lifetime` | Maximum lifetime of a pooled connection |

The exact defaults and behavior depend on the HikariCP version and configuration.

### 10.5 What Happens When the Pool Is Exhausted?

Suppose:
- Maximum pool size = 20.
- All 20 connections are busy.
- Another request needs a database connection.

The request waits until:
- A connection becomes available.
- The connection timeout expires.

If no connection becomes available before the timeout, the application receives a connection acquisition failure.

### 10.6 How to Choose Pool Size

Do not simply set the pool size equal to the number of HTTP requests.

Consider:
- Database maximum connections.
- Number of application instances.
- Query execution time.
- Transaction duration.
- CPU and I/O capacity.
- Other applications sharing the database.

Example:

```text
Application instances = 5
Pool size per instance = 20

Maximum application connections = 100
```

The database must be able to handle these connections plus administrative, monitoring, and other application connections.

A larger pool does not always mean better performance. Too many concurrent database connections can increase context switching, memory usage, lock contention, and CPU pressure.

### 10.7 Connection Pool Troubleshooting

Common symptoms:
- Connection timeout.
- Pool exhaustion.
- Long-running queries.
- Too many active connections.
- Connections not returned promptly.
- Long-running transactions.

Useful metrics:
- Active connections.
- Idle connections.
- Pending connection requests.
- Connection acquisition time.
- Connection usage duration.

**Important:** A connection leak often occurs when application code fails to close a manually acquired JDBC connection. Framework-managed connections should be used through proper transaction and resource management.

---

## 11. Database Failover

Database failover is the process of switching database operations from a failed or unavailable database node to another healthy node.

It is an important part of high-availability architecture.

### 11.1 Why Failover Is Needed

Suppose the primary database server crashes because of:
- Hardware failure.
- Network failure.
- Operating system failure.
- Database process crash.
- Storage failure.
- Infrastructure maintenance.

The application cannot continue normal writes to the failed primary.

A healthy replica may be promoted to become the new primary.

### 11.2 Failover Architecture

```text
             Application
                  |
                  v
             DB Endpoint
                  |
                  v
              PRIMARY
                  |
                  | Replication
                  |
                  v
              REPLICA


        Primary Failure Detected
                  |
                  v
          Failover Coordinator
                  |
                  v
          Promote Healthy Replica
                  |
                  v
             NEW PRIMARY
                  |
                  v
        Application Reconnects
```

### 11.3 Failover Steps

1. Detect primary database failure.
2. Confirm that the primary is unavailable.
3. Select an eligible replica.
4. Promote the replica to primary.
5. Update the database endpoint or routing configuration.
6. Applications reconnect.
7. Validate application operations.
8. Reconfigure the old primary before allowing it to rejoin.

### 11.4 Automatic vs Manual Failover

**Automatic failover**

A database cluster manager or managed database service detects failures and promotes a replica automatically.

Advantages:
- Faster recovery.
- Less manual intervention.
- Useful for production systems.

Disadvantages:
- Incorrect failure detection can cause unnecessary failovers.
- Split-brain scenarios must be prevented.
- Application connection handling must be reliable.

**Manual failover**

An administrator performs the promotion and connection changes.

Advantages:
- Greater operational control.
- Useful for planned maintenance and controlled recovery.

Disadvantages:
- Slower recovery.
- Requires human intervention.
- Human error is possible.

### 11.5 Important Failover Concepts

**RTO — Recovery Time Objective**

The maximum acceptable time required to restore service after a failure.

Example:

```text
RTO = 5 minutes
```

The system should restore the service within the defined five-minute recovery target.

**RPO — Recovery Point Objective**

The maximum acceptable amount of data loss measured in time.

Example:

```text
RPO = 1 minute
```

The business accepts a recovery point that may be up to one minute behind the failure.

An RPO of zero means the architecture must meet a zero-data-loss recovery requirement for the failure scenarios being considered.

### 11.6 Split-Brain Problem

Split brain occurs when two database nodes both believe they are the active primary.

This can lead to conflicting writes and data divergence.

Prevention mechanisms include:
- Quorum-based coordination.
- Fencing.
- Consensus protocols.
- Single-writer enforcement.
- Reliable cluster membership and failure detection.

**Interview point:** Failover is not just promoting a replica. The system must also prevent the old primary from accepting conflicting writes.

### 11.7 Failover vs Load Balancing

| Feature | Failover | Load balancing |
|---|---|---|
| Purpose | Maintain service after failure | Distribute normal workload |
| Trigger | Node failure or planned switchover | Incoming traffic |
| Example | Promote replica to primary | Route reads across replicas |
| Main concern | Recovery and consistency | Performance and capacity |

---

## 12. Backup and Recovery

A database backup is a copy of database data that can be used to restore the database after data loss, corruption, or infrastructure failure.

Backups are essential for disaster recovery.

### 12.1 Why Backups Are Needed

Database replicas cannot protect against every type of data loss.

For example:

```sql
DELETE FROM employees;
```

If this accidental deletion is committed, replication may copy the deletion to every replica.

A backup allows the organization to restore data from an earlier recovery point.

### 12.2 Types of Database Backups

#### A. Full Backup

A full backup contains a complete backup of the database or the defined backup scope.

Advantages:
- Simple recovery process.
- Provides a complete base for restoration.

Disadvantages:
- Requires more storage.
- Can take more time.

#### B. Incremental Backup

An incremental backup contains changes made since the previous backup in the backup chain.

Example:

```text
Sunday    -> Full Backup
Monday    -> Incremental Backup
Tuesday   -> Incremental Backup
Wednesday -> Incremental Backup
```

Recovery requires the full backup and all necessary incremental backups in the correct sequence.

Advantages:
- Smaller backup size.
- Reduced backup time.

Disadvantages:
- More complex restoration.
- A broken backup chain can affect recovery.

#### C. Differential Backup

A differential backup contains changes made since the last full backup.

Example:

```text
Sunday    -> Full Backup
Monday    -> Changes since Sunday
Tuesday   -> All changes since Sunday
Wednesday -> All changes since Sunday
```

Recovery generally requires the full backup and the latest differential backup.

Advantages:
- Simpler restore chain than many incremental schemes.
- Recovery can be faster than restoring a long incremental chain.

Disadvantages:
- Differential backup size grows over time until the next full backup.

### 12.3 Backup Comparison

| Feature | Full | Incremental | Differential |
|---|---|---|---|
| Data included | Entire backup scope | Changes since previous backup | Changes since last full backup |
| Backup size | Large | Usually small | Grows over time |
| Backup time | Usually higher | Usually lower | Increases as changes accumulate |
| Recovery | Full backup | Full plus required incremental chain | Full plus latest differential |

### 12.4 Logical vs Physical Backup

**Logical backup**

Exports database objects and data as logical statements or structured records.

Examples:
- SQL dump.
- Schema export.
- Table export.

PostgreSQL example:

```bash
pg_dump -U postgres -d company_db -F c -f company_backup.dump
```

Restore:

```bash
pg_restore -U postgres -d company_db company_backup.dump
```

**Physical backup**

Copies database files or storage-level representations of the database.

Examples:
- Database data files.
- Database storage snapshots.
- Physical base backups.

Physical backups are often useful for large databases and recovery workflows.

The backup method must be compatible with the database engine and version.

### 12.5 Backup Best Practices

1. Schedule automated backups.
2. Store backups outside the primary database server.
3. Use encrypted storage.
4. Restrict backup access.
5. Retain backups according to business requirements.
6. Monitor backup completion.
7. Test restore procedures regularly.
8. Maintain off-site or geographically separate copies.
9. Protect backups from accidental deletion and ransomware.
10. Document recovery procedures.

**Important:** A backup is useful only if it can be restored successfully. Regular restoration testing is essential.

---

## 13. Point-in-Time Recovery (PITR)

Point-in-Time Recovery allows a database to be restored to a specific time or recovery position instead of restoring only the latest available backup.

It is useful when:
- A user accidentally deletes important data.
- A bad deployment corrupts records.
- An application executes an incorrect update.
- Data corruption occurs at a known time.

### 13.1 Example

Suppose:

```text
10:00 AM -> Database backup completed
10:15 AM -> Employee records updated
10:30 AM -> Accidental DELETE executed
10:45 AM -> Problem discovered
```

The business wants to restore the database to:

```text
10:29 AM
```

PITR uses:
- A base backup.
- Archived transaction logs or equivalent recovery records.
- A target timestamp or recovery position.

The database restores the base backup and replays the required logs until the selected recovery point.

### 13.2 PITR Architecture

```text
            Base Backup
                 |
                 v
          Restore Database
                 |
                 v
          Archived WAL Logs
                 |
                 v
          Replay Transactions
                 |
                 v
          Target Recovery Time
                 |
                 v
          Recovered Database
```

### 13.3 PostgreSQL PITR

PostgreSQL supports point-in-time recovery using base backups and archived WAL files.

Example configuration concepts:

```conf
wal_level = replica
archive_mode = on
archive_command = '...'
```

The `archive_command` must be configured with a real, reliable archive destination and appropriate error handling.

A simplified recovery configuration can specify a target time:

```conf
recovery_target_time = '2026-12-13 10:29:00+05:30'
```

The actual restore procedure requires:
1. A valid base backup.
2. All required WAL files.
3. A recovery configuration appropriate to the PostgreSQL version.
4. A target time or recovery position.
5. A controlled restore and validation process.

### 13.4 PITR vs Normal Backup

| Feature | Normal backup restore | Point-in-time recovery |
|---|---|---|
| Recovery target | Backup creation point | Specific time or log position |
| Required data | Backup | Base backup plus required logs |
| Recovery precision | Limited to backup point | More precise |
| Use case | Server or storage loss | Accidental update or deletion |
| Complexity | Usually lower | Higher |

### 13.5 Important PITR Considerations

- WAL archiving must be configured before the incident.
- Required log files must be available.
- Recovery target must be selected carefully.
- Recovery should usually happen on a separate instance before switching production traffic.
- Validate recovered data before accepting traffic.
- PITR does not replace regular backups.

---

## 14. Database High Availability vs Disaster Recovery

These concepts are related but solve different problems.

### High Availability (HA)

High availability focuses on keeping the database service operational despite individual component failures.

Common techniques:
- Primary-replica architecture.
- Automated failover.
- Health monitoring.
- Cluster management.
- Redundant infrastructure.

### Disaster Recovery (DR)

Disaster recovery focuses on restoring service and data after a major failure.

Examples:
- Complete data-center failure.
- Regional cloud outage.
- Data corruption.
- Accidental deletion.
- Ransomware attack.

Common techniques:
- Backups.
- Off-site storage.
- Cross-region replication.
- Point-in-time recovery.
- Recovery runbooks.

### HA vs DR

| Feature | High Availability | Disaster Recovery |
|---|---|---|
| Goal | Minimize service interruption | Restore service after major incidents |
| Scope | Usually individual components or systems | Larger infrastructure or data-loss events |
| Techniques | Replication, failover, redundancy | Backup, restore, PITR, DR sites |
| RTO | Usually very low | Depends on business requirements |
| RPO | Depends on replication design | Depends on backup and log frequency |

A robust enterprise database architecture usually needs both HA and DR.

---

## 15. Real-World Enterprise Architecture Example

Consider a telecom governance platform with:
- Thousands of operational users.
- Millions of audit and event records.
- Frequently updated compliance controls.
- Heavy dashboard and reporting queries.
- Strict recovery requirements.

A possible architecture:

```text
                  Users
                    |
                    v
             Spring Boot APIs
                    |
                    v
              Service Layer
                    |
                    v
             Database Router
                /       \
               /         \
              v           v
          WRITE          READ
              |           |
              v           v
          PRIMARY      REPLICA 1
              |           |
              |           +------> Dashboard Queries
              |
              | Replication
              |
              +-----------------> REPLICA 2
              |
              v
         Transaction Logs
              |
              v
         Backup Storage
              |
              v
         Disaster Recovery
```

### Architecture Decisions

**1. Primary database**

All writes and consistency-sensitive reads go to the primary.

**2. Read replicas**

Dashboard and reporting queries use replicas where stale reads are acceptable.

**3. Replication monitoring**

Monitor replication delay and route critical reads away from stale replicas.

**4. Partitioning**

Partition high-volume event tables by event date to improve data management and retention.

**5. Sharding**

Consider sharding only if one database deployment cannot meet storage or throughput requirements.

**6. Connection pooling**

Use HikariCP to manage reusable database connections.

**7. Failover**

Promote a healthy replica when the primary becomes unavailable, with split-brain protection.

**8. Backup and recovery**

Maintain full backups and required transaction logs in protected storage.

**9. PITR**

Support recovery to a specific point before an accidental destructive operation.

---

## 16. Common Interview Questions and Answers

### Q1. What is primary-replica architecture?

It is a database architecture where the primary handles writes and replicas receive copies of the primary's data. Replicas can serve read traffic and may support failover.

### Q2. Why do we use read replicas?

To distribute read traffic across multiple database instances, reduce primary workload, and improve read scalability.

### Q3. What is replication lag?

It is the delay between a transaction being committed on the primary and the corresponding change becoming visible on a replica.

### Q4. How do you handle replication lag?

I route consistency-sensitive reads to the primary, monitor replication delay, and use replica-position or session-consistency mechanisms when supported.

### Q5. What is the difference between synchronous and asynchronous replication?

Synchronous replication waits for the configured replica acknowledgment before acknowledging a commit. Asynchronous replication acknowledges the primary commit without waiting for the replica.

### Q6. Which replication method is better?

There is no universal answer. Synchronous replication offers stronger acknowledgment guarantees but may increase latency and reduce availability. Asynchronous replication offers lower latency but can lose unreplicated transactions during failover.

### Q7. What is sharding?

Sharding distributes data across multiple independent database instances. Each instance stores a subset of the overall dataset.

### Q8. What is a shard key?

A shard key is the field or combination of fields used to determine which shard stores a record.

### Q9. What makes a good shard key?

It should distribute data and traffic evenly, avoid hotspots, and support common query patterns.

### Q10. What is partitioning?

Partitioning divides a logical table into smaller partitions, often based on range, list, or hash values.

### Q11. What is the difference between partitioning and sharding?

Partitioning generally organizes a table into smaller pieces managed by a database deployment. Sharding distributes data across independent database nodes for horizontal scaling.

### Q12. What is horizontal scaling?

Horizontal scaling means adding more nodes to distribute workload or data.

### Q13. What is vertical scaling?

Vertical scaling means increasing the CPU, memory, storage, or other resources of an existing server.

### Q14. What is connection pooling?

Connection pooling reuses database connections instead of repeatedly creating new connections for every request.

### Q15. What is HikariCP?

HikariCP is a high-performance JDBC connection pool commonly used by Spring Boot applications.

### Q16. What happens when a connection pool is exhausted?

New requests wait for a connection until one becomes available or the configured connection timeout expires.

### Q17. What is database failover?

Failover switches database operations from a failed primary node to a healthy replacement, often by promoting a replica.

### Q18. What is split brain?

Split brain occurs when multiple database nodes incorrectly believe they are the active primary, potentially accepting conflicting writes.

### Q19. What is RTO?

Recovery Time Objective is the maximum acceptable time required to restore service after a failure.

### Q20. What is RPO?

Recovery Point Objective is the maximum acceptable amount of data loss, expressed as a time interval.

### Q21. What is the difference between HA and DR?

High availability minimizes interruptions during component failures. Disaster recovery restores systems and data after major incidents.

### Q22. What are the main types of database backups?

Full, incremental, and differential backups are common backup strategies.

### Q23. What is the difference between logical and physical backups?

Logical backups export database objects and data in a logical format. Physical backups capture database storage files or physical representations.

### Q24. What is point-in-time recovery?

PITR restores a database to a specific timestamp or recovery position using a base backup and the required transaction logs.

### Q25. Is replication a replacement for backups?

No. Replication copies changes, including accidental deletions or corruption. Backups provide independent recovery points.

### Q26. When would you introduce sharding?

When one database deployment cannot meet required storage or workload capacity and simpler solutions such as indexing, query optimization, vertical scaling, and read replicas are insufficient.

### Q27. How would you design a highly available database for a Spring Boot application?

I would use a primary database with appropriately configured replicas, monitor replication and health, configure automated failover with split-brain protection, use connection pooling, and maintain tested backups and PITR.

### Q28. How would you prevent stale reads after an update?

I would route read-after-write requests to the primary or wait until the required replication position is available on a replica.

---

## 17. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| Database architecture | How databases are deployed and managed |
| Primary | Main write database |
| Replica | Receives replicated data |
| Read replica | Handles eligible read requests |
| Replication lag | Delay in replica visibility |
| Synchronous replication | Waits for configured replica acknowledgment |
| Asynchronous replication | Primary does not wait for replica acknowledgment |
| Sharding | Distributes data across database nodes |
| Partitioning | Divides a logical table into partitions |
| Range partitioning | Distributes by value ranges |
| List partitioning | Distributes by specific values |
| Hash partitioning | Distributes using a hash function |
| Horizontal scaling | Add more nodes |
| Vertical scaling | Increase resources of one node |
| Connection pooling | Reuse database connections |
| HikariCP | Common Spring Boot connection pool |
| Failover | Switch to a healthy database node |
| Split brain | Multiple nodes act as primary |
| Backup | Independent copy for recovery |
| Full backup | Entire backup scope |
| Incremental backup | Changes since previous backup |
| Differential backup | Changes since last full backup |
| Logical backup | Export database objects and data |
| Physical backup | Copy database storage representation |
| RTO | Maximum acceptable recovery time |
| RPO | Maximum acceptable data-loss window |
| PITR | Restore to a specific time or position |
| HA | Keep service available |
| DR | Recover after major incidents |

---

## 18. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] Primary-replica database architecture.
- [ ] How read replicas improve read scalability.
- [ ] How Spring Boot can route reads and writes.
- [ ] Why `@Transactional(readOnly = true)` does not automatically select a replica.
- [ ] Replication lag and stale-read problems.
- [ ] Synchronous vs asynchronous replication.
- [ ] Sharding strategies: range, hash, and directory-based.
- [ ] How to select a shard key.
- [ ] Partitioning strategies: range, list, and hash.
- [ ] Partition pruning.
- [ ] Sharding vs partitioning.
- [ ] Horizontal vs vertical scaling.
- [ ] HikariCP connection-pool configuration.
- [ ] Connection-pool exhaustion and troubleshooting.
- [ ] Database failover and replica promotion.
- [ ] Split-brain prevention.
- [ ] RTO and RPO.
- [ ] Full, incremental, and differential backups.
- [ ] Logical vs physical backups.
- [ ] PostgreSQL WAL archiving and PITR fundamentals.
- [ ] Difference between high availability and disaster recovery.
- [ ] Why replication is not a replacement for backups.

**Most important SDE-2 scenario:** Design a database for a high-traffic Spring Boot application that supports thousands of concurrent users, read-heavy dashboards, reliable writes, minimal downtime, and recovery after accidental data deletion. Explain how you would combine primary-replica architecture, connection pooling, partitioning, monitoring, failover, backups, and point-in-time recovery.

# 6.5 NoSQL Databases

## 1. Introduction to NoSQL Databases

NoSQL stands for **Not Only SQL**. It refers to a category of databases designed to store and manage data using models other than the traditional relational table model.

NoSQL databases are commonly used in applications that require:
- Large-scale data storage.
- High read/write throughput.
- Flexible data structures.
- Horizontal scalability.
- Distributed data storage.
- Low-latency access.
- Handling of semi-structured or unstructured data.

Traditional relational databases organize data into tables containing rows and columns. NoSQL databases may organize data as documents, key-value pairs, column families, or graphs.

### Why Do We Need NoSQL?

Consider an enterprise application that stores:
- Customer profiles.
- User sessions.
- Real-time device metrics.
- Telecom network events.
- Product recommendations.
- Social relationships.

Different data types have different access patterns.

A relational database can handle many of these requirements, but a specialized NoSQL database may provide a better data model or scaling strategy for particular workloads.

### NoSQL Database Categories

| Database type | Data model | Examples |
|---|---|---|
| Document | JSON-like documents | MongoDB |
| Key-value | Key and value | Redis |
| Column-family | Rows with flexible column families | Cassandra |
| Graph | Nodes and relationships | Neo4j |

---

## 2. SQL vs NoSQL

SQL and NoSQL databases solve data-storage problems using different data models and architectural approaches.

### 2.1 SQL Databases

SQL databases are relational databases that store data in structured tables.

Examples:
- PostgreSQL.
- MySQL.
- Oracle Database.
- Microsoft SQL Server.

Example:

**Employees table**

| employee_id | name | department_id |
|---|---|---|
| 101 | Rahul | 10 |
| 102 | Amit | 20 |

**Departments table**

| department_id | department_name |
|---|---|
| 10 | Engineering |
| 20 | Finance |

The tables are connected using primary and foreign keys.

Query:

```sql
SELECT e.name, d.department_name
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

### 2.2 NoSQL Databases

NoSQL databases use different data models depending on the database type.

For example, a document database can store employee details as:

```json
{
  "employeeId": 101,
  "name": "Rahul",
  "department": {
    "id": 10,
    "name": "Engineering"
  },
  "skills": [
    "Java",
    "Spring Boot",
    "Kafka"
  ]
}
```

The document can contain nested objects and arrays without requiring separate relational tables for every nested structure.

### 2.3 SQL vs NoSQL Comparison

| Feature | SQL | NoSQL |
|---|---|---|
| Data model | Relational tables | Document, key-value, column-family, graph |
| Schema | Usually predefined | Often flexible or schema-optional |
| Relationships | Foreign keys and joins | Embedded data, references, or graph edges |
| Query language | SQL | Database-specific APIs and query languages |
| Transactions | Strong relational transaction support | Varies by database |
| Scaling | Often vertical; horizontal options also exist | Often designed with distributed scaling in mind |
| Consistency | Commonly strong transactional consistency | Depends on database and configuration |
| Data structure | Structured | Structured, semi-structured, or specialized models |
| Typical use | Banking, orders, transactions | Caching, events, profiles, graphs, distributed workloads |

### 2.4 When Should We Use SQL?

Use a relational database when:
- Data has well-defined relationships.
- Complex joins are required.
- Referential integrity is important.
- Multi-row transactions are important.
- Strong consistency is required.
- The application has structured business data.

Examples:
- Banking transactions.
- Payment processing.
- Order management.
- Employee management.
- Financial accounting.

### 2.5 When Should We Use NoSQL?

Use NoSQL when:
- The data model fits a specialized NoSQL database.
- Flexible document structures are useful.
- Very high throughput is required.
- Data is naturally represented as key-value pairs.
- Graph traversal is a primary workload.
- Distributed storage and horizontal scaling are important.

Examples:
- User sessions.
- Product catalogs.
- Real-time device metrics.
- Event storage.
- Social network relationships.
- Caching.

**Important:** NoSQL does not automatically mean faster, more scalable, or less consistent than SQL. The correct choice depends on access patterns, consistency requirements, data model, and operational constraints.

---

## 3. Document Databases

A document database stores data as documents, commonly using JSON-like structures.

A document can contain:
- Key-value fields.
- Nested objects.
- Arrays.
- Strings.
- Numbers.
- Boolean values.
- Dates.
- Other supported data types.

Documents are grouped into collections.

### 3.1 Document Database Structure

```text
Database
   |
   +---- Collection: employees
   |          |
   |          +---- Document 1
   |          |
   |          +---- Document 2
   |
   +---- Collection: departments
              |
              +---- Document 1
              |
              +---- Document 2
```

### 3.2 Example Document

```json
{
  "_id": 101,
  "name": "Rahul",
  "age": 28,
  "department": "Engineering",
  "address": {
    "city": "Bengaluru",
    "country": "India"
  },
  "skills": [
    "Java",
    "Spring Boot",
    "Kafka"
  ]
}
```

Unlike a relational table, the document can contain nested objects and arrays.

### 3.3 Advantages

- Flexible document structure.
- Natural mapping to application objects.
- Supports nested data.
- Reduces the need for joins when related data is embedded.
- Suitable for evolving application schemas.
- Supports indexing and aggregation in many implementations.

### 3.4 Disadvantages

- Data duplication can occur.
- Updating duplicated data may be difficult.
- Complex relationships can become difficult to manage.
- Large documents can create performance problems.
- Schema flexibility requires application-level validation and governance.

### 3.5 Common Use Cases

- Customer profiles.
- Product catalogs.
- Content management.
- Application configuration.
- User preferences.
- Order details with embedded line items.

---

## 4. Key-Value Stores

A key-value database stores data as a collection of unique keys associated with values.

It is conceptually similar to a distributed dictionary or HashMap.

### 4.1 Basic Structure

```text
Key             Value

user:101   ->   Rahul
user:102   ->   Amit
user:103   ->   Priya
```

The application uses the key to retrieve, insert, update, or delete the associated value.

### 4.2 Example

```text
Key: session:abc123

Value:
{
  "userId": 101,
  "role": "ADMIN",
  "loginTime": "2026-12-13T10:00:00"
}
```

Retrieve the value:

```text
GET session:abc123
```

Update the value:

```text
SET session:abc123 "{...}"
```

Delete the value:

```text
DEL session:abc123
```

### 4.3 Advantages

- Very fast key-based access.
- Simple data model.
- Suitable for caching.
- Supports high request throughput.
- Useful for temporary data and session management.

### 4.4 Disadvantages

- Limited querying by arbitrary value fields in basic key-value models.
- Data modeling depends heavily on key design.
- Complex relationships are difficult to represent.
- Cache invalidation and expiration require careful handling.

### 4.5 Common Use Cases

- User sessions.
- Authentication tokens.
- Caching.
- Shopping carts.
- Rate limiting.
- Temporary application state.
- Distributed counters.

**Example:** Redis is a popular in-memory data store that supports key-value access and additional data structures.

---

## 5. Column-Family Databases

Column-family databases, also called wide-column databases, store data using rows and groups of columns called column families.

They are designed for distributed data storage and high-throughput workloads.

Examples:
- Apache Cassandra.
- Apache HBase.

### 5.1 Basic Structure

A simplified representation:

```text
Table: device_metrics

Partition Key: device_id
Clustering Key: event_time

device_id | event_time | temperature | status
----------|------------|-------------|--------
101       | 10:00      | 35           | ACTIVE
101       | 10:05      | 36           | ACTIVE
102       | 10:00      | 32           | IDLE
```

The database distributes partitions across nodes.

A column-family model can support flexible columns, but the exact structure and storage design vary by database.

### 5.2 Characteristics

- Distributed data storage.
- Partition-based data distribution.
- High write throughput.
- Designed for large datasets.
- Query patterns influence table design.
- Often optimized for predictable access patterns.

### 5.3 Advantages

- Horizontal scalability.
- High write throughput.
- Fault tolerance through replication.
- Suitable for large distributed workloads.
- Efficient access when partition keys match query patterns.

### 5.4 Disadvantages

- Data modeling can be query-specific.
- Arbitrary joins are generally not supported.
- Cross-partition queries can be expensive.
- Data duplication is common.
- Consistency and transaction behavior differ from relational databases.

### 5.5 Common Use Cases

- IoT telemetry.
- Network device metrics.
- Event ingestion.
- Time-series workloads.
- Large-scale activity records.
- Distributed logging.

---

## 6. Graph Databases

A graph database stores data as nodes, relationships, and properties.

It is designed for applications where relationships between entities are important.

### 6.1 Main Components

**Node**

Represents an entity.

Examples:
- User.
- Employee.
- Product.
- Network device.

**Relationship**

Represents a connection between nodes.

Examples:
- FOLLOWS.
- WORKS_FOR.
- CONNECTED_TO.
- PURCHASED.

**Properties**

Store information about nodes and relationships.

### 6.2 Graph Database Example

Suppose a telecom network contains routers and switches connected to each other.

```text
       Router A
           |
        CONNECTED_TO
           |
        Switch B
           |
        CONNECTED_TO
           |
        Router C
```

The graph database stores both entities and their relationships.

### 6.3 Graph Database Structure

```text
              NODE
          +-----------+
          |  Person   |
          | name      |
          +-----------+
                |
                | WORKS_FOR
                |
                v
          +-----------+
          | Company   |
          | name      |
          +-----------+
```

### 6.4 Advantages

- Efficient relationship traversal.
- Natural representation of connected data.
- Useful for multi-hop queries.
- Supports complex relationship analysis.
- Avoids many expensive relational join patterns for graph-oriented workloads.

### 6.5 Disadvantages

- Not ideal for every type of transactional workload.
- Distributed graph traversal can be challenging.
- Requires graph-oriented modeling.
- Operational complexity may increase for large distributed deployments.

### 6.6 Common Use Cases

- Social networks.
- Fraud detection.
- Recommendation engines.
- Network topology.
- Identity and access relationships.
- Knowledge graphs.
- Dependency analysis.

---

## 7. MongoDB

MongoDB is a document-oriented NoSQL database.

It stores records as BSON documents, a binary representation of JSON-like data.

### 7.1 MongoDB Architecture

```text
              Application
                   |
                   v
              MongoDB Driver
                   |
                   v
                MongoDB
                   |
          +--------+--------+
          |                 |
          v                 v
      Database           Database
          |
          v
       Collection
          |
          v
       Documents
```

### 7.2 Database, Collection, and Document

| MongoDB concept | Relational equivalent |
|---|---|
| Database | Database |
| Collection | Table |
| Document | Row |
| Field | Column |
| `_id` | Primary-key-like identifier |
| Embedded document | Nested object |

These are conceptual comparisons, not exact equivalences.

### 7.3 Example Document

```json
{
  "_id": 101,
  "name": "Rahul",
  "department": "Engineering",
  "salary": 85000,
  "skills": [
    "Java",
    "Spring Boot",
    "Kafka"
  ],
  "address": {
    "city": "Bengaluru",
    "country": "India"
  }
}
```

### 7.4 Basic MongoDB Operations

**Insert**

```javascript
db.employees.insertOne({
    _id: 101,
    name: "Rahul",
    department: "Engineering",
    salary: 85000
});
```

**Find**

```javascript
db.employees.find({
    department: "Engineering"
});
```

**Find by ID**

```javascript
db.employees.findOne({
    _id: 101
});
```

**Update**

```javascript
db.employees.updateOne(
    { _id: 101 },
    {
        $set: {
            salary: 95000
        }
    }
);
```

**Delete**

```javascript
db.employees.deleteOne({
    _id: 101
});
```

### 7.5 MongoDB Indexing

Indexes improve query performance by allowing MongoDB to locate documents without scanning the entire collection.

Create an index:

```javascript
db.employees.createIndex({
    department: 1
});
```

Compound index:

```javascript
db.employees.createIndex({
    department: 1,
    salary: -1
});
```

The field order matters because compound indexes support particular query and sort patterns.

### 7.6 MongoDB Aggregation Pipeline

MongoDB aggregation processes documents through a sequence of stages.

Example: Calculate average salary by department.

```javascript
db.employees.aggregate([
    {
        $group: {
            _id: "$department",
            averageSalary: {
                $avg: "$salary"
            }
        }
    }
]);
```

Common aggregation stages:

| Stage | Purpose |
|---|---|
| `$match` | Filter documents |
| `$group` | Group documents |
| `$project` | Select or transform fields |
| `$sort` | Sort documents |
| `$limit` | Limit results |
| `$lookup` | Join with another collection |
| `$unwind` | Expand array elements |

### 7.7 Embedded vs Referenced Documents

**Embedding**

Store related information inside one document.

```json
{
  "_id": 101,
  "name": "Rahul",
  "address": {
    "city": "Bengaluru",
    "country": "India"
  }
}
```

Advantages:
- Related data can be retrieved together.
- Fewer separate queries.
- Useful when related data is read together.

Disadvantages:
- Document growth.
- Duplication.
- Updating shared information may be difficult.

**Referencing**

Store related data separately and connect documents using identifiers.

Employee:

```json
{
  "_id": 101,
  "name": "Rahul",
  "departmentId": 10
}
```

Department:

```json
{
  "_id": 10,
  "departmentName": "Engineering"
}
```

Advantages:
- Reduces duplicated data.
- Better for independently managed entities.
- Useful for large or frequently changing related data.

Disadvantages:
- Additional queries may be required.
- Relationships require application-level coordination or aggregation operations.

### 7.8 MongoDB Transactions

MongoDB supports ACID transactions, including multi-document transactions, on supported deployment configurations.

Example:

```javascript
const session = db.getMongo().startSession();

session.startTransaction();

try {
    const employees = session.getDatabase("company")
                             .employees;

    employees.updateOne(
        { _id: 101 },
        { $set: { salary: 95000 } }
    );

    session.commitTransaction();

} catch (error) {
    session.abortTransaction();
    throw error;

} finally {
    session.endSession();
}
```

Transactions introduce additional coordination and performance costs. Good document modeling can often reduce the need for multi-document transactions.

### 7.9 MongoDB Replication and Sharding

**Replica set**

A group of MongoDB nodes that maintain the same dataset.

It typically contains:
- Primary.
- Secondary members.
- Optional voting-only or other configured members.

**Sharding**

Distributes data across multiple shards to support horizontal scaling.

MongoDB commonly uses a shard key to determine data placement.

### 7.10 When to Use MongoDB

- Product catalogs.
- Customer profiles.
- Content management.
- Configuration management.
- Flexible application documents.
- Data with nested objects and arrays.

---

## 8. Redis

Redis is an in-memory data store that supports key-value access and multiple data structures.

It is commonly used for caching, session storage, counters, queues, and real-time application features.

Redis is not limited to simple string key-value pairs.

### 8.1 Redis Data Structures

| Data structure | Example use |
|---|---|
| String | Cache values, counters |
| Hash | User profiles |
| List | Simple queues |
| Set | Unique values |
| Sorted Set | Leaderboards |
| Stream | Event processing |
| Bitmap | Activity tracking |
| HyperLogLog | Approximate unique counts |

### 8.2 Redis Architecture

```text
              Spring Boot
                   |
                   v
              Redis Client
                   |
                   v
                 Redis
                   |
          +--------+--------+
          |        |        |
          v        v        v
        String    Hash    Sorted Set
```

### 8.3 Basic Redis Commands

**String**

```text
SET user:101 Rahul

GET user:101
```

**Expiration**

```text
SET session:101 token123 EX 1800
```

The key expires after 1800 seconds.

**Hash**

```text
HSET user:101 name Rahul age 28

HGET user:101 name
```

**List**

```text
LPUSH notifications "Welcome"
RPUSH notifications "Profile Updated"

LRANGE notifications 0 -1
```

**Set**

```text
SADD roles ADMIN USER

SMEMBERS roles
```

**Sorted Set**

```text
ZADD leaderboard 100 Rahul
ZADD leaderboard 150 Amit

ZREVRANGE leaderboard 0 -1 WITHSCORES
```

### 8.4 Redis Caching

Caching stores frequently accessed data in Redis so the application does not need to query the primary database every time.

Without caching:

```text
Request
   |
   v
Spring Boot
   |
   v
Database
   |
   v
Response
```

With caching:

```text
              Request
                 |
                 v
            Spring Boot
                 |
                 v
             Redis Cache
              /       \
           Hit         Miss
            |            |
            v            v
         Return       Database
         Cached          |
         Data            v
                      Redis
                      Cache
                         |
                         v
                      Response
```

### 8.5 Spring Boot Redis Integration

Dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

Configuration:

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
```

Service example:

```java
@Service
public class EmployeeCacheService {

    private final RedisTemplate<String, Employee> redisTemplate;

    public EmployeeCacheService(
            RedisTemplate<String, Employee> redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public void cacheEmployee(Employee employee) {

        String key = "employee:" + employee.getId();

        redisTemplate.opsForValue()
                .set(key, employee, Duration.ofMinutes(10));
    }

    public Employee getEmployee(Long id) {

        return redisTemplate.opsForValue()
                .get("employee:" + id);
    }
}
```

In a real application, configure serializers carefully. Avoid unsafe Java native deserialization for untrusted data.

### 8.6 Cache-Aside Pattern

Cache-aside is a common caching strategy.

1. Application checks Redis.
2. If the value exists, return it.
3. If the value is missing, query the database.
4. Store the result in Redis.
5. Return the result.

Example:

```java
public Employee getEmployee(Long id) {

    String key = "employee:" + id;

    Employee cached = redisTemplate.opsForValue()
            .get(key);

    if (cached != null) {
        return cached;
    }

    Employee employee = repository.findById(id)
            .orElseThrow();

    redisTemplate.opsForValue()
            .set(key, employee, Duration.ofMinutes(10));

    return employee;
}
```

### 8.7 Cache Invalidation

Suppose an employee salary changes.

The old employee data may still exist in Redis.

Possible approaches:
- Delete the cache entry after a successful database update.
- Update the cached value.
- Use a short TTL.
- Publish an invalidation event.
- Use versioned cache keys.

Example:

```java
@Transactional
public void updateSalary(Long employeeId, BigDecimal salary) {

    Employee employee = repository.findById(employeeId)
            .orElseThrow();

    employee.setSalary(salary);

    repository.save(employee);

    // A production implementation should coordinate
    // invalidation with successful transaction commit.
    redisTemplate.delete("employee:" + employeeId);
}
```

For stronger reliability, perform cache invalidation after transaction commit or use an event/outbox mechanism when missed invalidation would be costly.

### 8.8 Redis Persistence

Redis supports persistence mechanisms, including:

**RDB snapshots**

Creates point-in-time snapshots of the dataset.

**AOF (Append Only File)**

Records write operations so the dataset can be reconstructed by replaying commands.

Depending on configuration, Redis can use one or both mechanisms.

### 8.9 Redis Replication and High Availability

Redis supports replication, where replicas maintain copies of primary data.

Redis Sentinel provides monitoring and automatic failover for supported primary-replica deployments.

Redis Cluster provides a distributed Redis architecture using hash slots and multiple nodes.

### 8.10 When to Use Redis

- Application caching.
- Session storage.
- API rate limiting.
- Distributed counters.
- Leaderboards.
- Real-time state.
- Temporary tokens.
- Fast lookup operations.

**Important:** Redis is often used as a cache, but it can also be configured as a persistent data store. Its durability guarantees depend on persistence, replication, and failover configuration.

---

## 9. Neo4j

Neo4j is a graph database designed to store and query highly connected data.

It represents information using:
- Nodes.
- Relationships.
- Properties.
- Labels.

### 9.1 Neo4j Data Model

Example:

```text
          (Rahul)
              |
           WORKS_FOR
              |
              v
          (Company)
              |
          LOCATED_IN
              |
              v
          (Bengaluru)
```

A node represents an entity.

A relationship connects nodes and can contain properties.

### 9.2 Neo4j Cypher Query Language

Neo4j uses Cypher, a declarative graph query language.

Create nodes:

```cypher
CREATE (u:User {
    userId: 101,
    name: 'Rahul'
});

CREATE (c:Company {
    companyId: 10,
    name: 'BT'
});
```

Create relationship:

```cypher
MATCH (u:User {userId: 101}),
      (c:Company {companyId: 10})

CREATE (u)-[:WORKS_FOR]->(c);
```

Retrieve connected data:

```cypher
MATCH (u:User)-[:WORKS_FOR]->(c:Company)
RETURN u.name, c.name;
```

Find friends of friends:

```cypher
MATCH (u:User {name: 'Rahul'})
      -[:FRIEND_OF]->
      ()-[:FRIEND_OF]->
      (friendOfFriend)

RETURN DISTINCT friendOfFriend.name;
```

### 9.3 Advantages

- Efficient graph traversal.
- Natural relationship representation.
- Useful for multi-hop queries.
- Supports relationship properties.
- Useful for discovering indirect connections.

### 9.4 Disadvantages

- Requires graph-oriented data modeling.
- Not always suitable for simple key-value or tabular workloads.
- Distributed graph traversal can be challenging.
- Large-scale deployment requires careful architecture.

### 9.5 Common Use Cases

- Fraud detection.
- Social networks.
- Recommendation engines.
- Network topology.
- Dependency graphs.
- Identity relationships.
- Knowledge graphs.

### 9.6 Enterprise Telecom Example

Suppose a telecom network has:
- Routers.
- Switches.
- Network services.
- Connections.
- Dependencies.

Neo4j can model these relationships.

Example:

```text
Router A
   |
CONNECTED_TO
   |
Switch B
   |
CONNECTED_TO
   |
Router C
   |
SUPPORTS
   |
Service X
```

If Router A fails, graph traversal can help identify dependent services and connected devices.

This is a strong use case for graph databases because relationships are central to the problem.

---

## 10. Cassandra

Apache Cassandra is a distributed wide-column NoSQL database designed for high availability, horizontal scalability, and large-scale write workloads.

It is designed to distribute data across multiple nodes rather than depending on one database server.

### 10.1 Cassandra Architecture

```text
                 Application
                      |
                      v
                Cassandra Cluster
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Node 1      Node 2      Node 3
          |           |           |
          v           v           v
       Partition   Partition   Partition
        Data        Data        Data
```

Cassandra uses a peer-to-peer architecture.

Nodes communicate with each other without requiring one permanent central primary node for all writes.

### 10.2 Important Cassandra Concepts

**Node**

An individual Cassandra server.

**Cluster**

A collection of Cassandra nodes.

**Keyspace**

A namespace containing tables and replication configuration.

**Partition Key**

Determines the partition to which a row belongs.

**Clustering Columns**

Determine the ordering of rows within a partition.

**Replication Factor**

Defines how many replicas of data should be maintained.

**Consistency Level**

Defines how many replica acknowledgments are required for an operation.

### 10.3 Cassandra Data Modeling

Cassandra data modeling is query-driven.

You should design tables based on the queries the application needs to execute.

Example:

```sql
CREATE KEYSPACE telecom
WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'datacenter1': 3
};
```

Create a table:

```sql
CREATE TABLE telecom.device_metrics (
    device_id UUID,
    event_date DATE,
    event_time TIMESTAMP,
    temperature DOUBLE,
    status TEXT,
    PRIMARY KEY (
        (device_id, event_date),
        event_time
    )
) WITH CLUSTERING ORDER BY (
    event_time DESC
);
```

Here:
- `device_id` and `event_date` form the partition key.
- `event_time` is the clustering column.
- Data for a device and date is grouped into a partition.
- Rows are ordered by event time within that partition.

Query:

```sql
SELECT *
FROM telecom.device_metrics
WHERE device_id = ?
  AND event_date = ?;
```

This matches the partition-key design.

### 10.4 Cassandra Advantages

- Horizontal scalability.
- High write throughput.
- Peer-to-peer architecture.
- Replication across nodes and data centers.
- Fault tolerance.
- Suitable for large distributed datasets.

### 10.5 Cassandra Disadvantages

- Query-driven data modeling.
- Limited support for arbitrary joins.
- Data duplication is common.
- Cross-partition queries can be expensive.
- Consistency configuration requires understanding.
- Multi-partition transactions are not equivalent to traditional relational transactions.

### 10.6 Cassandra Consistency Levels

Cassandra allows consistency levels to control how many replicas must acknowledge an operation.

Common levels include:

| Consistency level | Meaning |
|---|---|
| `ONE` | One replica must respond |
| `QUORUM` | A majority of replicas must respond |
| `ALL` | All replicas must respond |
| `LOCAL_QUORUM` | A majority of replicas in the local data center must respond |
| `ANY` | Write can be acknowledged after a replica or hinted handoff condition, with specific limitations |

For a replication factor of 3:

```text
QUORUM = 2 acknowledgments
```

A write at QUORUM generally requires two replica acknowledgments.

**Important:** Cassandra consistency levels and replica placement determine the consistency and availability trade-offs. They are not simply interchangeable with SQL transaction isolation levels.

### 10.7 When to Use Cassandra

- IoT data ingestion.
- Telecom metrics.
- Large event streams.
- Distributed activity logs.
- High-volume time-series workloads.
- Applications requiring multi-data-center distribution.

---

## 11. Data Modeling in NoSQL

Data modeling means designing how application data is organized, stored, retrieved, and updated.

In relational databases, normalization and relationships are central design considerations.

In NoSQL databases, data modeling is strongly influenced by access patterns and the database's data model.

### 11.1 Query-Driven Data Modeling

In many NoSQL databases, first identify the queries the application needs to support.

Then design the data structure around those queries.

Example requirements:

1. Get employee details by employee ID.
2. Get all employees in a department.
3. Get employee skills.
4. Get employee activity history.

The best document or partition structure depends on how frequently these operations occur and how much data each returns.

### 11.2 Embedding vs Referencing

**Embedding**

Store related information inside the same document.

```json
{
  "employeeId": 101,
  "name": "Rahul",
  "address": {
    "city": "Bengaluru",
    "country": "India"
  }
}
```

Use embedding when:
- Data is usually read together.
- Related data has a suitable size.
- Child data does not need independent lifecycle management.
- Atomic updates within a document are useful.

**Referencing**

Store related information separately and use identifiers to connect records.

```json
{
  "employeeId": 101,
  "name": "Rahul",
  "departmentId": 10
}
```

Use referencing when:
- Data is shared by multiple entities.
- Related data changes independently.
- Embedded data may grow significantly.
- Independent access is important.

### 11.3 Denormalization

Denormalization means storing duplicated or precomputed data to improve read performance.

Example:

Instead of joining employee and department data every time, a document may contain:

```json
{
  "employeeId": 101,
  "name": "Rahul",
  "departmentId": 10,
  "departmentName": "Engineering"
}
```

Advantages:
- Faster reads for common access patterns.
- Fewer joins or lookup operations.
- Data can be retrieved in one request.

Disadvantages:
- Duplicated data.
- Update complexity.
- Risk of inconsistent copies.

### 11.4 Choosing the Right Partition Key

For distributed databases such as Cassandra, the partition key determines where data is stored.

A good partition key should:
- Distribute data evenly.
- Avoid hotspots.
- Support important queries.
- Avoid excessively large partitions.

Bad example:

```text
Partition key = status
```

If most records have status `ACTIVE`, one partition or a limited number of partitions may receive disproportionate traffic.

Better example:

```text
Partition key = device_id
```

However, if a single device produces enormous amounts of data, additional bucketing such as event date may be required.

### 11.5 Data Modeling by Database Type

| Database | Main modeling consideration |
|---|---|
| MongoDB | Document structure, embedding, references, indexes |
| Redis | Key design, expiration, data structures |
| Cassandra | Partition key, clustering columns, query patterns |
| Neo4j | Nodes, relationships, labels, traversal patterns |

### 11.6 Common NoSQL Data Modeling Mistakes

- Choosing a partition key with poor distribution.
- Storing unbounded arrays inside documents.
- Duplicating data without an update strategy.
- Designing tables without considering queries.
- Performing expensive cross-partition queries.
- Treating a cache as the permanent source of truth without planning durability.
- Using a graph database when relationships are not the main workload.

---

## 12. Eventual Consistency

Eventual consistency is a consistency model in which replicas may temporarily contain different values, but if no new updates occur and replication succeeds, they are expected to converge to the same value.

It is commonly associated with distributed systems.

### 12.1 Example

Suppose a customer updates their profile.

The data is replicated across three nodes.

Immediately after the update:

```text
Node A: Name = Rahul Kumar
Node B: Name = Rahul
Node C: Name = Rahul
```

After replication completes:

```text
Node A: Name = Rahul Kumar
Node B: Name = Rahul Kumar
Node C: Name = Rahul Kumar
```

All replicas eventually converge.

### 12.2 Eventual Consistency Flow

```text
             Application
                  |
                  v
               Node A
                  |
                  | Update
                  |
          +-------+-------+
          |               |
          v               v
        Node B          Node C
          |               |
          v               v
      Old Value        Old Value
          |               |
          +-------+-------+
                  |
                  v
            Replication
                  |
                  v
          Updated Values
          on All Replicas
```

### 12.3 Advantages

- Supports distributed availability.
- Can reduce write latency.
- Allows replicas to process updates independently in some architectures.
- Useful for geographically distributed applications.
- Can improve scalability.

### 12.4 Disadvantages

- Reads may return stale data.
- Concurrent updates require conflict handling.
- Application logic may need to tolerate temporary inconsistency.
- Debugging distributed consistency issues can be difficult.

### 12.5 Common Use Cases

- Social media feeds.
- Product recommendations.
- View counters.
- Analytics dashboards.
- Distributed caches.
- User activity information.

### 12.6 Eventual Consistency vs Strong Consistency

| Feature | Strong consistency | Eventual consistency |
|---|---|---|
| Read behavior | Provides a current value according to the defined consistency guarantee | May return an older value |
| Replication | Stronger coordination may be required | Replicas can converge asynchronously |
| Latency | Can be higher in distributed deployments | Can be lower in some configurations |
| Availability | May be reduced during certain network failures | May allow more operations during partitions |
| Example | Strongly consistent account update | Eventually updated activity feed |

**Important:** Eventual consistency does not mean data is permanently inconsistent. It means replicas may temporarily disagree before converging.

---

## 13. CAP Theorem

The CAP theorem describes a trade-off in distributed data systems when a network partition occurs.

CAP stands for:

- Consistency.
- Availability.
- Partition Tolerance.

### 13.1 Consistency (C)

In CAP, consistency generally means that every successful read receives the latest successful write, or an error if that guarantee cannot be provided.

This is often described as linearizable consistency.

It is different from the C in ACID, which refers to preserving database constraints and invariants.

### 13.2 Availability (A)

Availability means every request received by a non-failing node receives a non-error response.

A response may not contain the latest data if the system chooses availability over consistency during a partition.

### 13.3 Partition Tolerance (P)

Partition tolerance means the distributed system continues to operate despite communication failures between nodes.

Example:

```text
          Node A
             |
             X
       Network Failure
             X
             |
          Node B
```

The nodes cannot communicate because of a network partition.

### 13.4 CAP Trade-off

When a network partition occurs, a distributed system cannot guarantee both:
- Strong consistency.
- Availability for every request.

It must choose how to behave during the partition.

**CP system**

Prioritizes consistency during a partition.

Some requests may be rejected or blocked if the system cannot safely serve them.

**AP system**

Prioritizes availability during a partition.

Some requests may return stale or conflicting values, which may require reconciliation.

### 13.5 CAP Architecture

```text
              Distributed System
                     |
                     v
               Network Partition
                     |
             +-------+-------+
             |               |
             v               v
          CP Choice        AP Choice
             |               |
             v               v
       Preserve Strong   Continue Serving
        Consistency       Requests
             |               |
             v               v
       Some Requests     Temporary
        May Fail         Inconsistency
```

### 13.6 CAP Example

Suppose two data centers store the same account balance.

A network partition prevents them from communicating.

A user requests an account update through Data Center A, while another user requests an update through Data Center B.

If both centers accept independent writes, they may produce conflicting results.

A consistency-prioritizing system may reject or delay some operations until coordination is possible.

An availability-prioritizing system may continue accepting requests and reconcile conflicting changes later.

### 13.7 Important CAP Interview Points

- CAP is about behavior during a network partition.
- Distributed systems cannot guarantee both strong consistency and full availability during a partition.
- Partition tolerance is generally necessary in a distributed system because network failures are unavoidable.
- CP and AP describe trade-offs, not permanent labels for every behavior of a database.
- A database can offer different consistency guarantees for different operations or configurations.

**Common misconception:** CAP does not say that a database can choose only two properties under normal conditions. The trade-off becomes important when a network partition occurs.

---

## 14. PACELC Theorem

PACELC extends the CAP theorem by considering the trade-off between latency and consistency even when there is no network partition.

PACELC stands for:

- P: If there is a Partition.
- A: Choose between Availability and Consistency.
- E: Else, when the system is operating normally.
- L: Choose between Latency and Consistency.
- C: Consistency.

### 14.1 PACELC Explanation

PACELC describes two situations.

**During a network partition:**

The system chooses between:
- Availability.
- Consistency.

**When there is no network partition:**

The system may still choose between:
- Lower latency.
- Stronger consistency.

This is because stronger consistency may require coordination between replicas, which adds network round trips and latency.

### 14.2 PACELC Example

Suppose an application operates across two geographic regions.

A write occurs in Region A.

To provide stronger consistency, the system may wait for acknowledgment or coordination from Region B.

This increases latency.

Alternatively, the system may acknowledge the write locally and replicate it asynchronously.

This can reduce latency but allow temporarily stale reads in Region B.

### 14.3 PACELC Architecture

```text
               Distributed Database
                         |
                         v
                  Network Status
                    /       \
                   /         \
              Partition     Normal
                  |            |
                  v            v
              A or C        L or C
                  |            |
                  v            v
           Availability    Lower Latency
                vs             vs
           Consistency     Consistency
```

### 14.4 CAP vs PACELC

| Feature | CAP | PACELC |
|---|---|---|
| Focus | Network partition behavior | Partition and normal operation |
| Main trade-off | Availability vs Consistency | Availability vs Consistency during partition; Latency vs Consistency otherwise |
| Normal operation | Does not describe the normal-operation trade-off in detail | Explicitly considers latency vs consistency |
| Scope | Distributed systems | More detailed distributed consistency trade-off |

### 14.5 Why PACELC Matters

It helps explain why distributed database architecture involves trade-offs even when the network is healthy.

For example:
- Strong cross-region coordination can increase write latency.
- Asynchronous replication can reduce latency but permit stale reads.
- Local reads can be faster but may not always reflect the latest remote write.

**Interview point:** CAP explains the consistency/availability trade-off during partitions. PACELC additionally explains the latency/consistency trade-off during normal operation.

---

## 15. Choosing the Right NoSQL Database

Different NoSQL databases solve different problems.

| Requirement | Suitable database type | Example |
|---|---|---|
| Flexible customer profiles | Document | MongoDB |
| Fast application cache | Key-value | Redis |
| User session storage | Key-value | Redis |
| Large-scale device metrics | Column-family | Cassandra |
| Network topology | Graph | Neo4j |
| Social relationships | Graph | Neo4j |
| Product catalog | Document | MongoDB |
| Real-time leaderboard | Key-value / Sorted Set | Redis |
| Large distributed event storage | Column-family | Cassandra |

### Selection Questions

Before choosing a NoSQL database, ask:

1. What is the data structure?
2. How will the application query the data?
3. Is the workload read-heavy or write-heavy?
4. What consistency guarantee is required?
5. How much data will be stored?
6. Is horizontal scaling required?
7. Are relationships important?
8. Does the application need multi-record transactions?
9. What are the backup and recovery requirements?
10. What operational skills and infrastructure are available?

---

## 16. SQL and NoSQL Together: Polyglot Persistence

Polyglot persistence means using multiple database technologies in the same application or system, selecting each database based on the workload it handles best.

An enterprise application does not have to use only one database.

### Example Architecture

Consider a telecom governance platform.

```text
                    Spring Boot Services
                             |
            +----------------+----------------+
            |                |                |
            v                v                v
       PostgreSQL          MongoDB          Redis
            |                |                |
            v                v                v
       Transactions      Flexible Docs      Cache
       Compliance        Configuration      Sessions
       Audit Records     User Profiles      Fast Lookup

                             |
                             v
                           Neo4j
                             |
                             v
                      Network Relationships

                             |
                             v
                          Cassandra
                             |
                             v
                      Device Metrics
```

### Responsibilities

**PostgreSQL**
- Compliance transactions.
- Relational business records.
- Referential integrity.
- Audit data requiring relational queries.

**MongoDB**
- Flexible configuration documents.
- Complex nested application documents.
- User preference structures.

**Redis**
- Frequently accessed reference data.
- User sessions.
- API rate limiting.
- Distributed counters.

**Neo4j**
- Telecom network topology.
- Device relationships.
- Service dependency traversal.

**Cassandra**
- High-volume device metrics.
- Time-series event storage.
- Distributed write workloads.

### Benefits

- Select the right data model for each workload.
- Optimize performance by access pattern.
- Reduce pressure on a single database.
- Support different consistency and scaling requirements.

### Challenges

- Multiple technologies to operate.
- More monitoring and maintenance.
- Data synchronization.
- Distributed transaction complexity.
- Different backup and recovery strategies.
- Increased developer learning curve.

**Important:** Polyglot persistence should solve real workload requirements. Introducing multiple databases without a clear need increases operational complexity.

---

## 17. Common Interview Questions and Answers

### Q1. What is NoSQL?

NoSQL refers to non-relational database technologies that support data models such as documents, key-value pairs, column families, and graphs.

### Q2. What is the difference between SQL and NoSQL?

SQL databases use relational tables and structured relationships. NoSQL databases use different data models and are often designed for flexible schemas or specialized distributed workloads.

### Q3. What are the four types of NoSQL databases?

Document databases, key-value stores, column-family databases, and graph databases.

### Q4. What is a document database?

A document database stores data as JSON-like documents containing fields, nested objects, and arrays. MongoDB is a popular example.

### Q5. What is a key-value database?

It stores values against unique keys and supports efficient key-based access. Redis is a common example.

### Q6. What is a column-family database?

It stores data in rows and groups of columns and is designed for distributed, large-scale workloads. Cassandra is an example.

### Q7. What is a graph database?

It stores entities as nodes and their connections as relationships. Neo4j is a popular example.

### Q8. What is MongoDB?

MongoDB is a document-oriented NoSQL database that stores records as BSON documents.

### Q9. What is the difference between a MongoDB collection and a document?

A collection groups documents. A document is an individual BSON record containing fields and values.

### Q10. What is the difference between embedding and referencing in MongoDB?

Embedding stores related data inside the same document. Referencing stores related data separately and connects it using identifiers.

### Q11. When should we use MongoDB instead of PostgreSQL?

MongoDB can be a good choice when the application naturally works with flexible nested documents and its query patterns fit document access. PostgreSQL may be preferable when relational constraints, complex joins, and transactional relationships are central.

### Q12. What is Redis?

Redis is an in-memory data store that supports strings, hashes, lists, sets, sorted sets, streams, and other data structures.

### Q13. Why is Redis fast?

Redis keeps actively accessed data in memory and uses efficient data structures and execution mechanisms. Actual performance depends on workload, network, configuration, and hardware.

### Q14. What is cache-aside?

The application checks the cache first. If the data is missing, it queries the database, stores the result in the cache, and returns it.

### Q15. What is cache invalidation?

Cache invalidation removes or updates cached data when the underlying source data changes so that stale values are not served indefinitely.

### Q16. What is Neo4j?

Neo4j is a graph database that stores entities as nodes and connections as relationships.

### Q17. What is Cypher?

Cypher is Neo4j's declarative query language for creating, matching, and traversing graph data.

### Q18. What is Cassandra?

Apache Cassandra is a distributed wide-column database designed for high availability, scalability, and high-throughput workloads.

### Q19. What is a partition key in Cassandra?

A partition key determines how data is distributed across Cassandra nodes.

### Q20. What is a clustering column in Cassandra?

A clustering column controls the ordering of rows within a partition and helps support queries on that partition.

### Q21. What is eventual consistency?

Eventual consistency means replicas may temporarily contain different values but are expected to converge if updates stop and replication completes.

### Q22. What is the CAP theorem?

CAP explains that during a network partition, a distributed system cannot guarantee both strong consistency and full availability for every request.

### Q23. What is the difference between CP and AP?

CP prioritizes consistency during a partition and may reject some requests. AP prioritizes availability and may serve temporarily stale or conflicting data.

### Q24. What is PACELC?

PACELC extends CAP by explaining that when there is no network partition, distributed systems still trade off latency against consistency.

### Q25. What is the difference between CAP and PACELC?

CAP focuses on consistency versus availability during network partitions. PACELC also considers latency versus consistency during normal operation.

### Q26. Can NoSQL databases support transactions?

Yes. Transaction support depends on the database. MongoDB supports multi-document ACID transactions on supported deployments, while other NoSQL databases provide different transaction and consistency models.

### Q27. Is NoSQL always faster than SQL?

No. Performance depends on the workload, data model, indexing, query design, hardware, and consistency requirements.

### Q28. Can we use SQL and NoSQL in the same microservices architecture?

Yes. This is called polyglot persistence. Different services or workloads can use different databases based on their data and access patterns.

### Q29. Why is Cassandra suitable for telecom metrics?

Cassandra is designed for distributed storage and high write throughput. It can be suitable for large volumes of device telemetry when queries and partition keys are designed correctly.

### Q30. Why would you use Neo4j for network topology?

Network topology contains many connected devices and services. Graph databases make it natural to traverse relationships and identify connected or dependent entities.

---

## 18. Quick Revision Cheat Sheet

| Concept | Remember |
|---|---|
| NoSQL | Not Only SQL |
| Document database | Stores JSON-like documents |
| Key-value database | Stores values against keys |
| Column-family database | Stores distributed rows and column families |
| Graph database | Stores nodes and relationships |
| MongoDB | Document database |
| Redis | In-memory data store |
| Neo4j | Graph database |
| Cassandra | Distributed wide-column database |
| SQL | Relational tables |
| NoSQL | Multiple non-relational data models |
| Embedding | Store related data together |
| Referencing | Connect separately stored records |
| Denormalization | Duplicate or precompute data for read efficiency |
| Partition key | Determines data distribution |
| Clustering column | Orders rows within a Cassandra partition |
| Eventual consistency | Replicas converge over time |
| CAP | Consistency, Availability, Partition Tolerance |
| CP | Prioritizes consistency during partition |
| AP | Prioritizes availability during partition |
| PACELC | Partition: A/C; Else: L/C |
| Cache-aside | Cache lookup, database fallback, cache population |
| Polyglot persistence | Multiple database technologies in one system |

---

## 19. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] SQL vs NoSQL with real-world examples.
- [ ] Four major NoSQL database categories.
- [ ] Document database architecture.
- [ ] Key-value database architecture.
- [ ] Column-family database architecture.
- [ ] Graph database architecture.
- [ ] MongoDB CRUD operations.
- [ ] MongoDB indexes and aggregation pipeline.
- [ ] MongoDB embedding vs referencing.
- [ ] MongoDB replica sets and sharding.
- [ ] Redis strings, hashes, lists, sets, and sorted sets.
- [ ] Redis cache-aside pattern.
- [ ] Cache invalidation strategies.
- [ ] Redis persistence and replication basics.
- [ ] Neo4j nodes, relationships, properties, and Cypher.
- [ ] Cassandra partition keys and clustering columns.
- [ ] Cassandra consistency levels.
- [ ] Query-driven NoSQL data modeling.
- [ ] Eventual consistency and stale reads.
- [ ] CAP theorem with a network partition example.
- [ ] PACELC theorem and latency-consistency trade-offs.
- [ ] SQL and NoSQL together using polyglot persistence.
- [ ] How to select the right database for a business requirement.

**Most important SDE-2 scenario:** Design a telecom platform that stores compliance records, flexible configuration documents, user sessions, network topology, and millions of device metrics. Explain why you would choose PostgreSQL, MongoDB, Redis, Neo4j, or Cassandra for each workload, how you would model the data, and how you would handle consistency, replication, and scaling.


# 6.6 Redis and Caching

## 1. Introduction to Caching

Caching is a technique used to temporarily store frequently accessed data in a faster storage layer so that future requests can retrieve it without repeatedly accessing the original data source.

A cache is generally faster than a relational database because it often stores data in memory.

### Why Do We Need Caching?

Consider an application where 10,000 users frequently request the same product information.

Without caching:

1. Every request reaches the application.
2. The application queries the database.
3. The database repeatedly executes the same query.
4. Database CPU, memory, and connection usage increase.
5. Response time increases under heavy traffic.

With caching:

1. The first request retrieves data from the database.
2. The application stores the result in Redis.
3. Subsequent requests retrieve the result from Redis.
4. Database load decreases.
5. Response time improves.

### Cache Architecture

```text
             Client
                |
                v
         Spring Boot API
                |
                v
          Check Redis
                |
          +-----+-----+
          |           |
       Cache Hit   Cache Miss
          |           |
          v           v
       Return      Query Database
        Data           |
                       v
                 Store in Redis
                       |
                       v
                    Return
```

### Benefits of Caching

- Reduces database load.
- Improves API response time.
- Increases application throughput.
- Reduces repeated computation.
- Helps applications handle traffic spikes.
- Improves scalability.

### Limitations

- Cached data can become stale.
- Cache introduces additional infrastructure.
- Cache invalidation can be difficult.
- Memory is more expensive than disk storage.
- Cache failures require a fallback strategy.

---

## 2. Redis Fundamentals

Redis is an in-memory data structure store commonly used as:

- Distributed cache.
- Session store.
- Distributed lock manager.
- Message broker for specific messaging patterns.
- Real-time counter store.
- Leaderboard and ranking system.

Redis supports multiple data structures.

| Data structure | Common use case |
|---|---|
| String | Cache values, counters, tokens |
| Hash | User profiles, object attributes |
| List | Queues and ordered collections |
| Set | Unique values and membership checks |
| Sorted Set | Leaderboards and rankings |
| Stream | Event processing |
| Bitmap | Activity tracking |
| HyperLogLog | Approximate unique counting |

### Redis vs Relational Database

| Feature | Redis | Relational Database |
|---|---|---|
| Primary storage | Memory-oriented | Disk-oriented |
| Data model | Key-value and data structures | Tables and relations |
| Query capability | Data structure operations | SQL |
| Joins | Not designed for joins | Supported |
| Typical use | Cache, counters, sessions | Transactional business data |
| Persistence | Optional/configurable | Durable database storage |
| Transactions | Limited transaction model | Full ACID transaction support |

Redis should not automatically replace a relational database. It is commonly used alongside databases.

---

## 3. Cache-Aside Pattern

Cache-aside is one of the most commonly used caching strategies.

The application itself manages cache reads, database reads, and cache updates.

### How It Works

1. Application checks Redis.
2. If data exists, Redis returns it.
3. If data does not exist, the application queries the database.
4. Application stores the result in Redis.
5. Application returns the result.

```text
             Client
                |
                v
         Spring Boot Service
                |
                v
          Redis GET key
                |
         +------+------+
         |             |
       Found         Not Found
         |             |
         v             v
    Return Data    Query Database
                       |
                       v
                  Redis SET
                       |
                       v
                   Return Data
```

### Example

Suppose an application frequently retrieves employee details.

Redis key:

```text
employee:101
```

Redis value:

```json
{
  "id": 101,
  "name": "Rahul",
  "department": "Engineering"
}
```

### Spring Boot Example

Using Spring Data Redis:

```java
@Service
@RequiredArgsConstructor
public class EmployeeService {

    private final EmployeeRepository employeeRepository;
    private final StringRedisTemplate redisTemplate;
    private final ObjectMapper objectMapper;

    public Employee getEmployee(Long id) throws JsonProcessingException {

        String key = "employee:" + id;

        String cachedData = redisTemplate.opsForValue().get(key);

        if (cachedData != null) {
            return objectMapper.readValue(cachedData, Employee.class);
        }

        Employee employee = employeeRepository.findById(id)
                .orElseThrow(() ->
                    new RuntimeException("Employee not found"));

        String json = objectMapper.writeValueAsString(employee);

        redisTemplate.opsForValue()
                .set(key, json, Duration.ofMinutes(10));

        return employee;
    }
}
```

Production code should also define serialization, exception handling, cache timeouts, and behavior when Redis is unavailable.

### Advantages

- Simple to implement.
- Application controls cache behavior.
- Only requested data is loaded into the cache.
- Suitable for read-heavy applications.

### Disadvantages

- Every cache miss requires application logic.
- First request is slower.
- Cached data can become stale.
- Application must handle cache invalidation.

### Real-World Example

In a telecom governance platform:

- Control metadata is frequently requested.
- First request retrieves control details from PostgreSQL.
- Application stores the result in Redis.
- Subsequent requests retrieve it from Redis.

---

## 4. Read-Through Caching

In read-through caching, the cache layer is responsible for loading missing data from the underlying database.

The application communicates with the cache as though it were the primary read interface.

### How It Works

1. Application requests data from the cache.
2. Cache checks whether the data exists.
3. If data exists, cache returns it.
4. If data does not exist, the cache loader retrieves it from the database.
5. Cache stores the result.
6. Cache returns the result to the application.

```text
          Application
                |
                v
           Cache Layer
                |
         +------+------+
         |             |
       Hit           Miss
         |             |
         v             v
      Return       Data Loader
                       |
                       v
                    Database
                       |
                       v
                 Update Cache
                       |
                       v
                 Return Data
```

### Example

An application requests:

```text
GET /products/101
```

The cache automatically loads product 101 from the database if it is missing.

### Advantages

- Application code becomes simpler.
- Cache loading logic is centralized.
- Consistent caching behavior across services.

### Disadvantages

- Requires a cache implementation supporting read-through loading.
- Cache loader failures need handling.
- Cache and database consistency still require a strategy.

### Cache-Aside vs Read-Through

| Feature | Cache-Aside | Read-Through |
|---|---|---|
| Cache miss handling | Application | Cache layer |
| Database access | Application | Cache loader |
| Application complexity | Higher | Lower |
| Cache abstraction | Application manages it | Cache manages it |
| Common usage | Redis with application logic | Cache libraries or managed caching layers |

Important: Redis itself does not automatically implement database read-through loading. The application or an additional caching layer must provide the loader.

---

## 5. Write-Through Caching

In write-through caching, every write operation updates both the cache and the database as part of the write workflow.

The goal is to keep the cache synchronized with the database.

### How It Works

1. Application receives an update request.
2. Application writes data to the database.
3. Application updates the cache.
4. Application confirms the operation.

```text
           Application
                 |
                 v
           Update Request
                 |
          +------+------+
          |             |
          v             v
       Database       Cache
          |             |
          +------+------+
                 |
                 v
              Response
```

The exact order and failure handling depend on the implementation. Updating two independent systems is not automatically an atomic operation.

### Example

An administrator updates a compliance control:

```text
control:101
```

The application updates PostgreSQL and then refreshes the corresponding Redis entry.

### Advantages

- Cached data is updated immediately after successful writes.
- Reduces stale reads when both updates succeed.
- Suitable for frequently read and updated data.

### Disadvantages

- Write latency increases.
- Two systems must be updated.
- Partial failures can cause inconsistency.
- Requires retry, reconciliation, or invalidation strategies.

### Important Failure Scenario

Suppose:

1. Database update succeeds.
2. Redis update fails.

Now the database contains the latest value, but Redis contains stale data.

Possible solutions:

- Delete the cache entry after database commit.
- Retry cache updates.
- Use an outbox event to trigger cache refresh or invalidation.
- Use TTL as an additional safety mechanism.

---

## 6. Write-Behind Caching (Write-Back)

In write-behind caching, the application writes data to the cache first, and the cache system persists it to the database asynchronously.

### How It Works

1. Application writes data to the cache.
2. Cache acknowledges the write.
3. Cache asynchronously sends the update to the database.
4. Database is updated later.

```text
          Application
                |
                v
             Cache
                |
           Acknowledge
                |
                v
         Background Worker
                |
                v
             Database
```

### Example

An application receives millions of user activity updates.

Instead of immediately updating the database for every event, it accumulates updates in a cache or write buffer and periodically persists them.

### Advantages

- Very fast write acknowledgment.
- Reduces database write pressure.
- Supports high-volume write workloads.
- Can batch database operations.

### Disadvantages

- Database can temporarily contain stale data.
- Data may be lost if pending writes are not durably recorded.
- Requires background processing and recovery.
- More complex consistency management.

### Important Consideration

A Redis `SET` command alone does not provide a reliable write-behind mechanism.

A production implementation needs durable write tracking, retries, monitoring, and recovery. For critical business events, a durable queue or transactional outbox is generally safer than relying only on an in-memory cache.

### Comparison of Write Strategies

| Pattern | Write behavior | Main advantage | Main risk |
|---|---|---|---|
| Write-through | Cache and database updated in write workflow | Better read consistency | Higher write latency |
| Write-behind | Cache updated first, database later | Fast writes | Delayed persistence and data loss risk |
| Cache-aside | Application usually updates DB and invalidates cache | Simple and flexible | Stale cache if invalidation fails |

---

## 7. Cache Invalidation

Cache invalidation means removing or updating cached data when the original data changes.

It is one of the most difficult parts of caching.

### Why Is It Important?

Suppose employee details are stored in Redis:

```text
employee:101 = Rahul
```

An administrator changes the employee name to Amit in PostgreSQL.

If Redis is not updated or invalidated, the application may continue returning Rahul.

This is called stale cache data.

### Common Cache Invalidation Strategies

#### 1. TTL-Based Expiration

Set an expiration time on cache entries.

```bash
SET employee:101 "Rahul" EX 600
```

The key expires after 600 seconds.

Advantages:

- Simple.
- Automatically removes old entries.
- Limits the maximum lifetime of cached data.

Disadvantage:

- Data may remain stale until expiration.

#### 2. Explicit Invalidation

Delete the cache key after updating the database.

```bash
DEL employee:101
```

The next request retrieves fresh data from the database.

Spring Boot example:

```java
@Transactional
public void updateEmployee(Employee employee) {

    employeeRepository.save(employee);

    // In production, ensure invalidation happens
    // after the database transaction commits.
    redisTemplate.delete("employee:" + employee.getId());
}
```

For transaction-safe invalidation, use an after-commit mechanism or transactional event listener.

#### 3. Cache Update

Update the cache with the latest database value.

```bash
SET employee:101 "{\"id\":101,\"name\":\"Amit\"}" EX 600
```

#### 4. Event-Driven Invalidation

When a database update succeeds:

1. Application publishes an event.
2. Kafka delivers the event.
3. Consumer invalidates the relevant Redis key.
4. Future reads load fresh data.

```text
Employee Service
       |
       v
 PostgreSQL
       |
       v
 Outbox Event
       |
       v
    Kafka
       |
       v
 Cache Consumer
       |
       v
 Redis DEL employee:101
```

An outbox pattern helps avoid losing the event between a successful database transaction and event publication.

### Cache Invalidation Challenges

- Multiple services may cache the same entity.
- Events can arrive more than once.
- Events can arrive out of order.
- Redis may be unavailable during invalidation.
- Cache keys may be difficult to identify.
- A failed invalidation may leave stale data.

A robust design uses idempotent consumers, retries, monitoring, and TTL as a backup.

---

## 8. TTL (Time To Live)

TTL defines how long a cache entry remains valid before Redis automatically expires it.

### Example

```bash
SET user:101 "Rahul" EX 300
```

The entry expires after 300 seconds.

### Redis TTL Commands

```bash
TTL user:101
```

Returns the remaining lifetime in seconds.

```bash
EXPIRE user:101 600
```

Sets expiration to 600 seconds.

```bash
PERSIST user:101
```

Removes the expiration.

```bash
PTTL user:101
```

Returns the remaining lifetime in milliseconds.

### Spring Boot Example

```java
redisTemplate.opsForValue().set(
    "user:101",
    "Rahul",
    Duration.ofMinutes(5)
);
```

### Choosing TTL

| Data | Example TTL |
|---|---|
| Product catalog | 10–30 minutes |
| User session | Depends on session policy |
| Dashboard metrics | 1–5 minutes |
| Reference/master data | 30 minutes or longer |
| OTP | Usually a few minutes |
| Real-time stock price | Very short or event-driven |

These are illustrative values. Actual TTL depends on freshness requirements and business rules.

### TTL Jitter

If many keys are created at the same time with identical TTLs, they may expire together.

To reduce this risk, add a small random variation.

```java
long ttlSeconds = 300 + ThreadLocalRandom.current()
        .nextLong(0, 60);
```

This helps distribute expiration times.

---

## 9. Cache Eviction Policies

Cache eviction is the process of removing cached entries when Redis needs memory.

Redis supports different eviction policies.

### Important Redis Eviction Policies

| Policy | Behavior |
|---|---|
| noeviction | Rejects writes that require additional memory |
| allkeys-lru | Evicts least recently used keys from all keys |
| allkeys-lfu | Evicts least frequently used keys from all keys |
| allkeys-random | Evicts random keys from all keys |
| volatile-lru | Evicts least recently used keys with expiration |
| volatile-lfu | Evicts least frequently used keys with expiration |
| volatile-random | Evicts random keys with expiration |
| volatile-ttl | Evicts keys with the shortest remaining TTL |

### Configure Eviction Policy

In Redis configuration:

```conf
maxmemory 2gb
maxmemory-policy allkeys-lru
```

Check configuration:

```bash
CONFIG GET maxmemory
CONFIG GET maxmemory-policy
```

### LRU (Least Recently Used)

LRU removes the key that has not been accessed for the longest time.

Example:

```text
Cache:
A -> accessed 1 minute ago
B -> accessed 10 minutes ago
C -> accessed 30 minutes ago
```

If Redis needs to evict an entry, C is a likely candidate.

Use cases:

- Recently accessed product details.
- User profile caches.
- Frequently accessed API responses.

### LFU (Least Frequently Used)

LFU removes keys that are accessed least frequently.

Example:

```text
A -> accessed 100 times
B -> accessed 20 times
C -> accessed 2 times
```

C is a likely candidate.

Use cases:

- Applications with a small set of consistently popular records.
- Frequently accessed reference data.
- Product catalog caching.

### LRU vs LFU

| Feature | LRU | LFU |
|---|---|---|
| Full form | Least Recently Used | Least Frequently Used |
| Based on | Recency | Frequency |
| Evicts | Oldest recent access | Lowest access frequency |
| Best for | Recently accessed data | Consistently popular data |
| Limitation | May retain one-time bursts | May retain formerly popular keys |

Redis uses approximate eviction algorithms rather than maintaining a perfectly sorted global LRU or LFU list. This reduces overhead.

### Important Point

Redis eviction is different from TTL expiration.

- TTL: Key expires after a configured time.
- Eviction: Redis removes keys to free memory under memory pressure.

---

## 10. Cache Stampede

A cache stampede occurs when a popular cache entry expires and many concurrent requests try to reload the same data from the database.

### Example

Suppose a dashboard cache entry expires.

At the same time, 5,000 users request the dashboard.

All requests observe a cache miss and query PostgreSQL.

```text
             5,000 Requests
                    |
                    v
                 Redis
                    |
                Cache Miss
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Request   Request   Request
          1         2         3
          |         |         |
          v         v         v
       Database  Database  Database
```

This can overload the database.

### Solutions

#### 1. Distributed Lock

Allow only one request to refresh the cache.

Other requests wait briefly or receive stale data if permitted.

```text
Request 1 -> Acquires lock -> Loads DB -> Updates Redis
Request 2 -> Lock unavailable -> Waits or uses stale data
Request 3 -> Lock unavailable -> Waits or uses stale data
```

#### 2. TTL Jitter

Add random variation to TTL to avoid simultaneous expiration.

#### 3. Background Refresh

Refresh frequently accessed cache entries before they expire.

#### 4. Stale-While-Revalidate

Return slightly stale data while one process refreshes the cache.

This is appropriate only when the business can tolerate temporary staleness.

#### 5. Request Coalescing

Combine concurrent requests for the same cache key into one database operation.

---

## 11. Cache Penetration

Cache penetration occurs when requests repeatedly query data that does not exist in the database.

Since the key is never successfully cached, every request reaches the database.

### Example

An attacker repeatedly requests:

```text
GET /employees/999999
```

Employee 999999 does not exist.

```text
Client
  |
  v
Application
  |
  v
Redis -> Cache Miss
  |
  v
Database -> Record Not Found
```

Repeated requests can increase database load.

### Solutions

#### 1. Cache Negative Results

Store a marker indicating that the record does not exist.

```text
employee:999999 = NOT_FOUND
```

Use a short TTL.

```bash
SET employee:999999 NOT_FOUND EX 60
```

The application must distinguish this marker from a real employee record.

#### 2. Bloom Filter

A Bloom filter is a probabilistic data structure used to test whether an element may exist in a set.

- If it says definitely absent, the application can avoid the database query.
- If it says possibly present, the application checks the database.
- False positives are possible.
- Standard Bloom filters do not produce false negatives when correctly maintained.

#### 3. Input Validation

Reject malformed or invalid identifiers before querying the database.

#### 4. Rate Limiting

Limit excessive requests from a client or identity.

---

## 12. Cache Avalanche

A cache avalanche occurs when a large number of cached keys expire or become unavailable around the same time.

This can cause a sudden increase in database traffic.

### Example

Suppose an application caches 100,000 product records with the same TTL.

If these records expire together, a large number of requests may reach the database simultaneously.

Another possible cause is a Redis outage.

```text
          Application
                |
                v
              Redis
                |
          Redis Unavailable
                |
                v
       Requests Reach Database
                |
                v
        Database Overloaded
```

### Solutions

1. Use TTL jitter.
2. Use different expiration times for different keys.
3. Implement cache warming for critical datasets.
4. Use Redis replication and high availability.
5. Apply request throttling.
6. Use circuit breakers and bulkheads.
7. Avoid sending unlimited cache misses directly to the database.

### Stampede vs Penetration vs Avalanche

| Problem | Root cause | Example | Main solution |
|---|---|---|---|
| Stampede | Many requests reload the same expired key | Popular dashboard key expires | Lock, request coalescing |
| Penetration | Repeated requests for nonexistent data | Invalid employee IDs | Negative caching, Bloom filter |
| Avalanche | Many keys expire together or cache becomes unavailable | Large cache expiration or Redis outage | TTL jitter, HA, throttling |

---

## 13. Distributed Caching

Distributed caching means storing cached data in a cache system shared by multiple application instances.

Instead of every application instance maintaining an independent local cache, multiple instances access a common cache infrastructure.

### Without Distributed Cache

```text
              Load Balancer
                    |
             +------+------+
             |             |
             v             v
          App-1          App-2
             |             |
             v             v
         Local Cache    Local Cache
             |             |
             v             v
          Database      Database
```

Problem:

- App-1 may have updated data.
- App-2 may have stale data.
- Cache entries are duplicated.
- Cache synchronization becomes difficult.

### With Distributed Cache

```text
              Load Balancer
                    |
             +------+------+
             |             |
             v             v
          App-1          App-2
             |             |
             +------+------+
                    |
                    v
              Redis Cluster
                    |
                    v
                Database
```

Both application instances use the same Redis infrastructure.

### Advantages

- Shared cache across application instances.
- Reduces duplicate cache storage.
- Supports horizontally scaled applications.
- Improves session sharing.
- Reduces database load.

### Disadvantages

- Network latency is introduced.
- Redis becomes an important infrastructure dependency.
- Cache availability and consistency must be managed.
- Requires monitoring and capacity planning.

### Local Cache vs Distributed Cache

| Feature | Local Cache | Distributed Cache |
|---|---|---|
| Storage | Application memory | Shared cache infrastructure |
| Network access | Not required | Required |
| Access speed | Very fast | Fast, but network-dependent |
| Sharing | Usually limited to one instance | Shared across instances |
| Consistency | Difficult across instances | Centralized cache updates help |
| Example | Caffeine | Redis |

### Two-Level Caching

A system can use both local and distributed caching.

```text
Application
    |
    v
Local Cache (L1)
    |
 Cache Miss
    |
    v
Redis (L2)
    |
 Cache Miss
    |
    v
Database
```

- L1 cache: Application-local cache, such as Caffeine.
- L2 cache: Distributed Redis cache.
- Database: Source of truth.

The design must account for invalidating or refreshing L1 entries across application instances.

---

## 14. Redis Persistence

Redis primarily operates using memory, but it supports persistence mechanisms to preserve data across restarts.

Two important persistence approaches are:

1. RDB snapshots.
2. AOF (Append Only File).

### 14.1 RDB (Redis Database Snapshot)

RDB creates point-in-time snapshots of the Redis dataset.

The snapshot is stored as a binary file, typically named:

```text
dump.rdb
```

Example configuration:

```conf
save 900 1
save 300 10
save 60 10000
```

Meaning:

- Save after 900 seconds if at least one key changed.
- Save after 300 seconds if at least 10 keys changed.
- Save after 60 seconds if at least 10,000 keys changed.

### Advantages

- Compact backup files.
- Faster recovery in many scenarios.
- Good for backups and disaster recovery.
- Can be convenient for transferring datasets.

### Disadvantages

- Changes since the last snapshot can be lost.
- Snapshot creation may use additional memory and CPU.
- Snapshot intervals affect recovery point objectives.

### 14.2 AOF (Append Only File)

AOF records write operations so Redis can reconstruct the dataset by replaying commands.

Example configuration:

```conf
appendonly yes
appendfsync everysec
```

Common fsync policies:

| Policy | Behavior |
|---|---|
| always | Fsync after every write operation |
| everysec | Fsync approximately every second |
| no | Let the operating system decide when to flush |

### Advantages

- Better durability options than periodic snapshots alone.
- Can reduce data loss after a crash.
- Supports AOF rewrite to reduce file size.

### Disadvantages

- File can become large.
- Recovery may take longer.
- More disk I/O can affect performance.

### RDB vs AOF

| Feature | RDB | AOF |
|---|---|---|
| Storage | Point-in-time snapshot | Write-operation log |
| File | dump.rdb | appendonly.aof |
| Recovery | Loads snapshot | Replays operations |
| Data loss risk | Changes after last snapshot | Depends on fsync policy |
| File size | Usually compact | Can be larger |
| Common purpose | Backups | Better write durability |

Redis can use both RDB and AOF.

### Important Production Point

Redis persistence is not a replacement for a properly designed database backup and recovery strategy when Redis is being used only as a cache.

If Redis contains the only copy of important business data, durability and recovery requirements must be explicitly designed.

---

## 15. Redis Replication

Redis replication allows data to be copied from a primary node to one or more replica nodes.

### Architecture

```text
                Primary Redis
                      |
             +--------+--------+
             |                 |
             v                 v
         Replica-1         Replica-2
```

### How It Works

1. Application writes to the primary.
2. Primary processes the write.
3. Changes are propagated to replicas.
4. Replicas maintain copies of the primary dataset.
5. Read traffic may be directed to replicas.

Redis replication is generally asynchronous.

Therefore, a replica may temporarily lag behind the primary.

### Advantages

- Provides additional data copies.
- Supports read scaling.
- Helps with failover architectures.
- Reduces read pressure on the primary.

### Disadvantages

- Replication lag can produce stale reads.
- Replicas do not automatically provide application-level consistency.
- Replication does not replace backups.
- A replica can be promoted with data that is behind the primary.

### Replication Lag Example

```text
Primary:
employee:101 = Amit

Replica:
employee:101 = Rahul
```

The replica has not yet received the latest update.

If the application reads from the replica, it may return stale data.

### Read and Write Strategy

A common approach:

- Write operations go to the primary.
- Read operations may go to replicas.
- Consistency-sensitive reads go to the primary.

---

## 16. Redis Sentinel

Redis Sentinel provides monitoring, automatic failover, and configuration discovery for Redis primary-replica deployments.

It helps maintain Redis availability when the primary node fails.

### Architecture

```text
              Sentinel-1
                  |
       +----------+----------+
       |                     |
       v                     v
   Sentinel-2             Sentinel-3
       |                     |
       +----------+----------+
                  |
                  v
             Primary Redis
                  |
             +----+----+
             |         |
             v         v
         Replica-1  Replica-2
```

The diagram represents Sentinel monitoring a primary and its replicas. In production, Sentinel processes are normally deployed independently from the Redis data nodes.

### Responsibilities

1. Monitor Redis nodes.
2. Detect primary failure.
3. Coordinate failover.
4. Promote an eligible replica.
5. Notify clients about the new primary.

### Failover Flow

Suppose the primary Redis server becomes unavailable.

1. Sentinels detect the failure.
2. Sentinels agree that the primary is objectively down.
3. A Sentinel is authorized to coordinate failover.
4. An eligible replica is promoted.
5. Other replicas are reconfigured to follow the new primary.
6. Clients discover the new primary.

### Advantages

- Automatic failover.
- Monitoring.
- Primary discovery.
- Improved availability.

### Limitations

- Does not distribute data across shards.
- Does not guarantee zero data loss.
- Replication is asynchronous.
- Clients must support Sentinel discovery.

### Sentinel vs Replication

Replication copies data.

Sentinel monitors the deployment and coordinates failover.

They are complementary, not competing features.

---

## 17. Redis Cluster

Redis Cluster provides horizontal scaling through data sharding and supports node-level availability through replicas and automatic failover.

Instead of storing the complete dataset on one primary, Redis distributes keys across multiple primary nodes.

### Architecture

```text
                 Redis Cluster
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Master-1     Master-2     Master-3
          |            |            |
          v            v            v
       Replica-1    Replica-2    Replica-3
```

Each primary node owns a portion of the keyspace.

### Hash Slots

Redis Cluster divides the keyspace into 16,384 hash slots.

A key is mapped to a slot using a hash function.

Conceptually:

```text
slot = CRC16(key) mod 16384
```

The cluster assigns different slot ranges to different primary nodes.

### Example

```text
Master-1 -> Slots 0 to 5000
Master-2 -> Slots 5001 to 11000
Master-3 -> Slots 11001 to 16383
```

This is an illustrative distribution.

### How a Request Works

1. Client sends a command for a key.
2. Redis Cluster determines which node owns the key's hash slot.
3. If the request reaches the wrong node, Redis returns a redirection.
4. The client retries against the correct node.

Redis clients should support cluster-aware routing.

### Hash Tags

Hash tags allow related keys to be placed in the same hash slot.

Example:

```text
employee:{101}:profile
employee:{101}:permissions
employee:{101}:settings
```

The text inside `{}` is used to calculate the hash slot.

This is useful when a multi-key operation requires related keys to reside on the same cluster node.

### Advantages

- Horizontal data distribution.
- Increased storage capacity.
- Supports high throughput.
- Replica-based failover.
- Avoids depending on one primary for the entire dataset.

### Limitations

- More complex deployment and operations.
- Multi-key operations have slot restrictions.
- Client must support cluster routing.
- Resharding and rebalancing require planning.
- Failover does not guarantee zero data loss.

### Redis Sentinel vs Redis Cluster

| Feature | Sentinel | Redis Cluster |
|---|---|---|
| Primary purpose | High availability | Sharding and high availability |
| Data distribution | Entire dataset on each primary | Dataset distributed across primaries |
| Horizontal data scaling | No | Yes |
| Automatic failover | Yes | Yes |
| Replication | Primary-replica | Primary-replica per shard |
| Typical use | Dataset fits on one primary | Large dataset or high throughput |

---

## 18. Distributed Locks

A distributed lock ensures that only one process or application instance can execute a particular critical operation at a time across multiple machines.

A Java `synchronized` block or local `ReentrantLock` works only within the relevant JVM. It does not coordinate multiple application instances.

### Why Do We Need Distributed Locks?

Consider an application deployed with three Spring Boot instances.

All three instances receive a request to generate the same monthly report.

Without distributed locking:

- All three instances may start report generation.
- Duplicate processing may happen.
- Database load increases.
- The same business operation may execute multiple times.

A distributed lock can coordinate these instances.

### Architecture

```text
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
                  Redis
                    |
             Distributed Lock
```

### Redis SET NX EX

Redis provides an atomic way to acquire a lock using `SET` with `NX` and an expiration.

```bash
SET lock:report:2026 random-token NX EX 30
```

Meaning:

- `lock:report:2026`: Lock key.
- `random-token`: Unique ownership token.
- `NX`: Set only if the key does not exist.
- `EX 30`: Lock expires after 30 seconds.

If Redis returns `OK`, the lock was acquired.

If the key already exists, the lock was not acquired.

### Why Is a Unique Token Required?

Suppose:

1. App-1 acquires a lock.
2. App-1 pauses for a long time.
3. Its lock expires.
4. App-2 acquires the same lock.
5. App-1 resumes.

If App-1 simply deletes the lock, it may delete App-2's lock.

Therefore, a process must delete the lock only if the stored token still matches its own token.

### Safe Lock Release with Lua

Redis Lua scripts execute atomically.

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

The application passes:

- `KEYS[1]`: Lock key.
- `ARGV[1]`: Unique token owned by the process.

This prevents one process from releasing another process's lock.

### Java Conceptual Example

```java
String lockKey = "lock:report:2026";
String token = UUID.randomUUID().toString();

Boolean acquired = redisTemplate.opsForValue()
        .setIfAbsent(
            lockKey,
            token,
            Duration.ofSeconds(30)
        );

if (Boolean.TRUE.equals(acquired)) {
    try {
        generateReport();
    } finally {
        releaseLockUsingLua(lockKey, token);
    }
}
```

`releaseLockUsingLua` represents an application method that executes the atomic Lua script shown above.

### Important Distributed Lock Problems

#### 1. Lock Expiration

If processing takes longer than the lock TTL, the lock may expire while the original process is still running.

Another process can then acquire the lock.

Possible solutions:

- Choose an appropriate TTL.
- Renew the lease while processing.
- Keep critical operations bounded.
- Use fencing tokens for protected resources.

#### 2. Application Crash

If the application crashes after acquiring the lock, the lock may remain until it expires.

TTL helps prevent permanent locks.

#### 3. Network Failure

An application may not know whether Redis successfully acquired or released a lock when the network connection fails.

The application must handle uncertain outcomes safely.

#### 4. Fencing Tokens

A fencing token is a monotonically increasing number assigned to each lock owner.

The protected resource rejects operations with an older token.

This helps prevent an expired lock holder from performing stale writes after a newer owner has acquired the lock.

### Important Production Consideration

A Redis lock is not automatically a guarantee of strong distributed mutual exclusion under every network partition and failover scenario.

For critical financial or irreversible operations, also use:

- Database constraints.
- Idempotency keys.
- Optimistic version checks.
- Fencing tokens where supported.
- Transactional business rules.

A distributed lock should not be the only protection against duplicate business operations.

### Distributed Lock vs Local Lock

| Feature | Local Lock | Distributed Lock |
|---|---|---|
| Scope | One JVM | Multiple application instances |
| Example | synchronized, ReentrantLock | Redis-based lock |
| Network dependency | No | Yes |
| Coordination | Local threads | Distributed processes |
| Failure complexity | Lower | Higher |

---

## 19. Redis with Spring Boot

Spring Boot commonly integrates Redis through Spring Data Redis.

### Maven Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

Use a dependency version managed by the Spring Boot BOM.

### Configuration

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 2s
```

Credentials and TLS settings should be configured securely when required.

### RedisTemplate

`RedisTemplate` provides operations for Redis data structures.

```java
@Service
@RequiredArgsConstructor
public class RedisService {

    private final StringRedisTemplate redisTemplate;

    public void save(String key, String value) {

        redisTemplate.opsForValue()
                .set(key, value, Duration.ofMinutes(10));
    }

    public String get(String key) {

        return redisTemplate.opsForValue().get(key);
    }

    public void delete(String key) {

        redisTemplate.delete(key);
    }
}
```

### Common Redis Operations

```java
// String
redisTemplate.opsForValue().set("name", "Rahul");

// Read
String name = redisTemplate.opsForValue().get("name");

// Hash
redisTemplate.opsForHash().put(
    "employee:101",
    "department",
    "Engineering"
);

// Set
redisTemplate.opsForSet().add(
    "active-users",
    "user-101"
);

// Sorted Set
redisTemplate.opsForZSet().add(
    "leaderboard",
    "user-101",
    100
);

// Delete
redisTemplate.delete("name");
```

### Spring Cache Abstraction

Spring provides annotations to simplify caching.

Enable caching:

```java
@Configuration
@EnableCaching
public class CacheConfig {
}
```

Use `@Cacheable`:

```java
@Service
public class EmployeeService {

    @Cacheable(
        value = "employees",
        key = "#id"
    )
    public Employee getEmployee(Long id) {

        return employeeRepository.findById(id)
                .orElseThrow();
    }
}
```

Behavior:

1. Spring checks the cache.
2. If the entry exists, the method is skipped.
3. If it does not exist, the method executes.
4. The returned result is cached.

Use `@CachePut`:

```java
@CachePut(
    value = "employees",
    key = "#employee.id"
)
public Employee updateEmployee(Employee employee) {

    return employeeRepository.save(employee);
}
```

`@CachePut` always executes the method and updates the cache with the result.

Use `@CacheEvict`:

```java
@CacheEvict(
    value = "employees",
    key = "#id"
)
public void deleteEmployee(Long id) {

    employeeRepository.deleteById(id);
}
```

It removes the corresponding cached entry.

### Cache Annotations Comparison

| Annotation | Behavior |
|---|---|
| `@Cacheable` | Uses cached value or executes and caches method result |
| `@CachePut` | Always executes method and updates cache |
| `@CacheEvict` | Removes cache entry |
| `@Caching` | Combines multiple cache operations |
| `@CacheConfig` | Defines common cache configuration |

### Important Spring Caching Pitfalls

1. Spring cache annotations commonly use proxies.
2. Self-invocation may bypass cache interception.
3. Cache keys must be designed carefully.
4. Mutable cached objects can cause unexpected behavior.
5. Serialization must be compatible across application versions.
6. Cache exceptions should not unintentionally break critical business operations.
7. Invalidation should respect database transaction boundaries.

---

## 20. Production Cache Design Best Practices

### 20.1 Choose the Correct Data

Cache data that is:

- Frequently accessed.
- Expensive to retrieve or calculate.
- Relatively stable.
- Safe to serve within the required freshness window.

Avoid caching every database response without understanding access patterns.

### 20.2 Design Cache Keys Carefully

Use clear namespaces.

```text
employee:101
employee:101:permissions
product:501
control:1001
dashboard:department:finance
```

Avoid ambiguous keys.

### 20.3 Set Appropriate TTL

Every cache entry should have a deliberate expiration strategy unless there is a strong reason otherwise.

### 20.4 Handle Redis Failure

A Redis outage should not automatically bring down the entire application.

For noncritical cached reads:

1. Detect Redis failure.
2. Apply a short timeout.
3. Fall back to the database when safe.
4. Protect the database with concurrency limits and circuit breakers.
5. Monitor cache recovery.

Do not allow unlimited database fallback traffic during a Redis outage.

### 20.5 Monitor Cache Metrics

Important metrics include:

- Cache hit ratio.
- Cache miss ratio.
- Redis memory usage.
- Evicted keys.
- Expired keys.
- Connected clients.
- Command latency.
- Network throughput.
- Replication lag.
- Rejected connections.
- Cache availability.

### Cache Hit Ratio

\[
\text{Hit Ratio} =
\frac{\text{Cache Hits}}
{\text{Cache Hits}+\text{Cache Misses}}
\times 100
\]

Example:

- Cache hits = 8,000.
- Cache misses = 2,000.

\[
\text{Hit Ratio} = \frac{8000}{10000}\times100=80\%
\]

A high hit ratio is useful, but it does not automatically mean the caching design is correct. Freshness, latency, memory consumption, and database load also matter.

### 20.6 Security

- Do not expose Redis publicly.
- Use authentication and TLS where appropriate.
- Restrict network access.
- Apply least-privilege access.
- Avoid storing sensitive information unnecessarily.
- Protect against untrusted cache key and value injection.
- Do not treat cached authorization data as permanently valid.

---

## 21. Enterprise Telecom Example: Redis in a Governance Platform

Consider a telecom governance platform containing:

- 5,000+ compliance controls.
- 10,000+ operational metrics.
- Multiple Spring Boot microservices.
- PostgreSQL as the primary database.
- Kafka for event-driven communication.
- Redis for distributed caching.

### Architecture

```text
                 Web Application
                        |
                        v
                   API Gateway
                        |
             +----------+----------+
             |          |          |
             v          v          v
        Control      Metrics    Dashboard
        Service      Service    Service
             |          |          |
             +----------+----------+
                        |
                        v
                  Redis Cluster
                        |
                        v
                    PostgreSQL
                        |
                        v
                      Kafka
                        |
                        v
               Cache Invalidation
```

### Example: Control Details API

```text
GET /api/controls/1001
```

Execution:

1. Control Service checks Redis.
2. If control 1001 exists, return cached details.
3. Otherwise, retrieve it from PostgreSQL.
4. Store the result in Redis with a TTL.
5. Return the response.

### Example: Control Update

```text
PUT /api/controls/1001
```

Execution:

1. Validate the request.
2. Update PostgreSQL.
3. Commit the transaction.
4. Publish an invalidation event using an outbox-based mechanism.
5. Kafka consumer receives the event.
6. Consumer deletes the Redis key.
7. Next read loads the latest control details.

### Benefits

- Frequently accessed control data is served quickly.
- Database query volume decreases.
- Multiple application instances share cached data.
- Cache invalidation is coordinated through events.
- Redis Cluster can support horizontal scaling.

### Important Design Decision

Not every piece of data should be cached for the same duration.

For example:

- Static control descriptions can have longer TTLs.
- Frequently changing operational metrics need shorter TTLs.
- User permissions require careful invalidation.
- Critical authorization decisions should not rely on stale cached permissions.

---

## 22. Common Redis Interview Questions and Answers

### Q1. What is Redis?

Redis is an in-memory data structure store used for distributed caching, session management, counters, real-time data, and other low-latency workloads.

### Q2. Why is Redis faster than a traditional database?

Redis primarily serves operations from memory and uses efficient data structures. It also avoids much of the disk I/O and query-processing overhead associated with typical relational database operations.

### Q3. What is cache-aside?

In cache-aside, the application checks the cache first. On a miss, it queries the database, stores the result in the cache, and returns the result.

### Q4. What is the difference between cache-aside and read-through?

In cache-aside, the application handles cache misses. In read-through, the cache layer or its loader handles missing-data retrieval.

### Q5. What is cache invalidation?

Cache invalidation means deleting or refreshing cached data when the original data changes to prevent stale reads.

### Q6. What is TTL?

TTL stands for Time To Live. It specifies how long a Redis key remains valid before automatic expiration.

### Q7. What is the difference between expiration and eviction?

Expiration removes a key because its TTL has elapsed. Eviction removes keys to free memory according to Redis memory policies.

### Q8. What is the difference between LRU and LFU?

LRU evicts data based on how recently it was accessed. LFU evicts data based on how frequently it was accessed.

### Q9. What is a cache stampede?

A cache stampede occurs when many concurrent requests try to reload the same expired cache entry, creating a sudden load on the database.

### Q10. How do you prevent a cache stampede?

Use distributed locks, request coalescing, TTL jitter, background refresh, and stale-while-revalidate where acceptable.

### Q11. What is cache penetration?

Cache penetration happens when repeated requests for nonexistent records bypass the cache and repeatedly hit the database.

### Q12. How do you prevent cache penetration?

Use negative caching, Bloom filters, input validation, and rate limiting.

### Q13. What is cache avalanche?

A cache avalanche occurs when many cache entries expire together or the cache becomes unavailable, causing a large number of requests to reach the database.

### Q14. What is distributed caching?

Distributed caching stores cached data in a shared cache infrastructure accessible by multiple application instances.

### Q15. What is Redis persistence?

Redis persistence stores data on disk using mechanisms such as RDB snapshots and AOF logs.

### Q16. What is Redis replication?

Replication copies data from a primary Redis node to replica nodes, helping with read scaling and availability.

### Q17. What is Redis Sentinel?

Redis Sentinel monitors a primary-replica deployment and coordinates automatic failover when the primary fails.

### Q18. What is Redis Cluster?

Redis Cluster distributes data across multiple primary nodes using 16,384 hash slots and supports replica-based failover.

### Q19. What is the difference between Sentinel and Cluster?

Sentinel provides monitoring and failover without sharding the dataset. Cluster provides horizontal sharding along with replica-based failover.

### Q20. What is a distributed lock?

A distributed lock coordinates access to a shared resource across multiple application instances.

### Q21. How do you implement a distributed lock using Redis?

Use an atomic `SET key token NX EX seconds` command. Release the lock using a Lua script that checks the ownership token before deleting it.

### Q22. Why should a Redis lock have an expiration time?

If an application crashes while holding a lock, expiration prevents the lock from remaining indefinitely.

### Q23. Does Redis replication guarantee zero data loss?

No. Redis replication is generally asynchronous, so a promoted replica may not contain the latest writes.

### Q24. What happens when Redis becomes unavailable?

The application should use short timeouts and a controlled fallback strategy. Database fallback must be protected against excessive traffic.

### Q25. Can Redis replace PostgreSQL?

Not generally. Redis is excellent for low-latency key-based access and data structures, while PostgreSQL provides relational modeling, SQL queries, and transactional capabilities.

---

## 23. Quick Revision Cheat Sheet

| Topic | Key point |
|---|---|
| Cache-aside | Application handles cache misses |
| Read-through | Cache layer loads missing data |
| Write-through | Cache and database updated in write workflow |
| Write-behind | Database update happens asynchronously |
| Cache invalidation | Delete or refresh stale cache |
| TTL | Automatic expiration time |
| Eviction | Remove keys to free memory |
| LRU | Least recently used |
| LFU | Least frequently used |
| Stampede | Many requests reload the same expired key |
| Penetration | Requests for nonexistent data bypass cache |
| Avalanche | Many keys expire or cache becomes unavailable |
| Distributed cache | Shared cache across application instances |
| RDB | Point-in-time snapshot |
| AOF | Write-operation log |
| Replication | Primary copies data to replicas |
| Sentinel | Monitoring and failover |
| Cluster | Sharding and high availability |
| Distributed lock | Coordination across application instances |

---

## 24. SDE-2 Interview Preparation Checklist

You should be able to explain and implement:

- [ ] Why caching is required in distributed applications.
- [ ] Cache-aside with Spring Boot and Redis.
- [ ] Read-through vs cache-aside.
- [ ] Write-through vs write-behind.
- [ ] Cache invalidation after database commit.
- [ ] TTL selection and TTL jitter.
- [ ] Redis eviction policies.
- [ ] LRU vs LFU.
- [ ] Cache stampede prevention.
- [ ] Cache penetration and Bloom filters.
- [ ] Cache avalanche prevention.
- [ ] Local cache vs distributed cache.
- [ ] Two-level caching using Caffeine and Redis.
- [ ] Redis RDB vs AOF.
- [ ] Redis replication and replication lag.
- [ ] Redis Sentinel architecture and failover.
- [ ] Redis Cluster and hash slots.
- [ ] Redis distributed lock implementation.
- [ ] Lock expiration and ownership-token validation.
- [ ] Fencing tokens and idempotency.
- [ ] Redis failure handling and monitoring.
- [ ] Designing a caching strategy for Spring Boot microservices.

**Most important interview scenario:** Explain how you would design a Redis caching layer for a read-heavy Spring Boot microservices application, including cache misses, TTL, invalidation, Redis failure, concurrent requests, and high availability.